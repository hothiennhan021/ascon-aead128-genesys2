# Ascon-AEAD128 APB IP Core

Hardware IP core implementing **Ascon-AEAD128** per **NIST SP 800-232**, equipped with an **AMBA APB** slave interface and targeting Xilinx 7-series FPGAs (Artix-7, Kintex-7, Virtex-7, plus a Genesys 2 UART demo wrapper).

![Verilog-2001](https://img.shields.io/badge/HDL-Verilog--2001-blue)
![Vivado 2022.2](https://img.shields.io/badge/Toolchain-Vivado%202022.2-orange)
![NIST SP 800-232](https://img.shields.io/badge/Spec-NIST%20SP%20800--232-green)
![KAT Tests](https://img.shields.io/badge/KAT%20Tests-1089%2F1089%20passing-brightgreen)
[![Regress](https://github.com/hothiennhan021/ascon-aead128-genesys2/actions/workflows/regress.yml/badge.svg)](https://github.com/hothiennhan021/ascon-aead128-genesys2/actions/workflows/regress.yml)

---

## Key Results

| Metric | Result |
| :--- | :--- |
| **Correctness** | 1,089/1,089 NIST LWC KAT vectors pass (encrypt & decrypt) at both the FSM level **and through the APB bus**, plus negative tests (ciphertext/tag/AD corruption → `tag_fail` asserted, final block withheld, no tag disclosed) and 60 random messages up to 255 bytes against the Python golden model |
| **Protocol Compliance** | Pure-Verilog APB protocol checker (bus-master + slave-side rules) reports 0 violations across encrypt, decrypt, and command-error runs |
| **PPA (Artix-7, `xc7a35tcpg236-1`, `-1`)** | **RPC=1:** 1,555 LUT, 182.25 MHz, 1.667 Mbps/LUT · **RPC=2:** 2,313 LUT, 170.74 MHz, 1.890 Mbps/LUT · **RPC=4:** 3,565 LUT, 89.77 MHz, 1.074 Mbps/LUT |
| **Fmax Across Families (RPC=1)** | **Artix-7 (`-1`):** 182.25 MHz · **Kintex-7 (`-2`):** 304.04 MHz · **Virtex-7 (`-2`):** 273.45 MHz |
| **Power (RPC=1, Artix-7, SAIF)** | 91 mW total on-chip (23 mW dynamic), measured from post-route gate-level simulation |
| **Memory / DSP Usage** | 0 BRAM, 0 DSP across all configurations |

*`RPC` = `ROUNDS_PER_CYCLE`, the unroll factor of the permutation datapath (see [Design Space Exploration](#design-space-exploration)).*

> [!NOTE]
> PPA, Fmax, and power figures in this README, [docs/uarch.md](docs/uarch.md), and [reports/ppa.csv](reports/ppa.csv) / [reports/ppa_multidevice.csv](reports/ppa_multidevice.csv) were measured on the RTL **before** the v0.2 security fixes of 2026-09-27 ([docs/BUGS.md](docs/BUGS.md)). Those fixes add lightweight control logic (session tracker, `DOUT` byte mask, write locks) and no FSM states, so cycle counts are unchanged; LUT/FF/Fmax figures can be refreshed with `make synth impl report gatesim`.

---

## Architecture

![Block diagram](docs/figures/block_diagram.png)

![Datapath](docs/figures/datapath.png)

The core is structured bottom-up:

```text
ascon_sbox + ascon_linear ──► ascon_round ──► ascon_perm ──► ascon_aead_fsm ──► ascon_apb
```

- [`rtl/core/`](rtl/core/) implements the standalone Ascon-AEAD128 datapath and FSM with zero dependency on the bus wrapper.
- [`rtl/ip/ascon_apb.v`](rtl/ip/ascon_apb.v) is the synthesizable top-level AMBA APB slave wrapper exposing a 32-bit register interface (`CMD`, `STATUS`, `KEY0–3`, `NONCE0–3`, `DIN0–3`, `DOUT0–3`, `TAG0–3`, `TAGIN0–3`) to drive 128-bit key, nonce, and block operations four words at a time.

Full register map, bitfields, and command sequencing are documented in [docs/spec.md](docs/spec.md).

---

## Design Space Exploration

![Pareto: area vs. throughput](docs/figures/pareto_area_throughput.png)

### Unroll Factor Sweep (`xc7a35tcpg236-1`, Artix-7 `-1`)

Three configurations were evaluated by unrolling the permutation datapath (`ROUNDS_PER_CYCLE` = 1, 2, and 4 combinational `ascon_round` stages per clock cycle):

| Metric | RPC = 1 | RPC = 2 | RPC = 4 |
| :--- | ---: | ---: | ---: |
| **Fmax (MHz)** | 182.25 | 170.74 | 89.77 |
| **LUT (Core / Total)** | 1,437 / 1,555 | 2,195 / 2,313 | 3,447 / 3,565 |
| **FF (Core / Total)** | 732 / 1,517 | 731 / 1,516 | 730 / 1,515 |
| **Cycles / 128-bit Block** | 9 | 5 | 3 |
| **Throughput (Asymptotic, Mbps)** | 2,592.00 | 4,370.94 | 3,830.19 |
| **Throughput (16 B Packet, Mbps)** | 613.89 | 993.40 | 820.75 |
| **Area Efficiency (Mbps / LUT)** | 1.667 | **1.890** | 1.074 |

**RPC = 2 is the Pareto-optimal design point.** Moving from `RPC = 1` to `RPC = 2` reduces Fmax by only 6.3% while cutting cycles/block by 44%, improving both throughput (+68.6%) and area efficiency (+13.4% Mbps/LUT). Unrolling further to `RPC = 4` reverses the gain: four chained combinational rounds deepen the critical path faster than cycle count shrinks, causing Fmax to drop by 47.4% and leaving `RPC = 4` worse than `RPC = 1` in area efficiency (−35.5% Mbps/LUT). Full cycle accounting and critical-path analysis are in [docs/uarch.md](docs/uarch.md) (§6–7).

### Multi-Device Scaling (`RPC = 1`)

| FPGA Part | Family | Speed Grade | LUT (Total) | FF (Total) | Fmax (MHz) | Throughput (Mbps) | Mbps / LUT |
| :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: |
| `xc7a35tcpg236-1` | Artix-7 | `-1` | 1,555 | 1,517 | 182.25 | 2,592.00 | 1.667 |
| `xc7k325tffg900-2` | Kintex-7 | `-2` | 1,557 | 1,517 | 304.04 | 4,324.12 | 2.777 |
| `xc7vx485tffg1761-2` | Virtex-7 | `-2` | 1,558 | 1,517 | 273.45 | 3,889.07 | 2.496 |

---

## Verification

| Layer | Tool | Coverage & Checks |
| :--- | :--- | :--- |
| **Reference model** | Python ([`model/ascon_model.py`](model/ascon_model.py)) | Golden software model validated against official NIST KAT vectors (encrypt, decrypt, and flipped-tag rejection) |
| **Unit tests** | Icarus Verilog | `ascon_sbox`, `ascon_linear`, `ascon_round`, and `ascon_perm` checked round-by-round against the Python model |
| **Directed / KAT tests** | Icarus Verilog | Full AEAD FSM against all 1,089 `LWC_AEAD_KAT_128_128.txt` vectors, encrypt and decrypt ([`tb_aead.v`](tb/directed/tb_aead.v)); `kat_128_128.hex` integrity verified via `make hexcheck` |
| **APB-level tests** | Icarus Verilog | Encrypt KAT through APB ([`tb_apb.v`](tb/directed/tb_apb.v)); decrypt KAT, negative tests, command validation, write locks, `SOFT_RESET`, and `DOUT` byte masking ([`tb_apb_session.v`](tb/directed/tb_apb_session.v)) |
| **Long messages** | Icarus Verilog | 60 random vectors with AD/PT up to 255 bytes (16 blocks), encrypt + decrypt vs. golden model ([`tb_long.v`](tb/directed/tb_long.v)) |
| **Protocol checker** | Pure Verilog ([`tb/sva/apb_checker.v`](tb/sva/apb_checker.v)) | Rules 1–3 verify bus-master BFM; Rules 4–8 verify DUT (`tag_fail` ⇒ no `dout_valid`, `KEY` reads return `0`, `pslverr` only in `ACCESS`, no `X` on `prdata`/`pready`) |
| **Negative tests** | Icarus Verilog | Single-bit flips on ciphertext, tag, or AD → `tag_fail` must assert and the final plaintext block must be withheld |
| **Gate-level** | Vivado `xsim` (post-route netlist) | Zero-delay functional equivalence + SAIF-based power analysis on 20 selected KAT vectors |
| **Static timing** | Vivado `report_timing_summary` | Non-negative WNS verified on the post-route checkpoint |

Every testbench prints `PASS`/`FAIL`, and [`scripts/run_sim.py`](scripts/run_sim.py) converts any `FAIL` line into a non-zero exit code so `make regress` halts on the first failure. GitHub Actions ([`.github/workflows/regress.yml`](.github/workflows/regress.yml)) runs the golden model, `hexcheck`, `regress` across `RPC = 1, 2, 4`, and `demo_sim` on every push. The requirement-to-test matrix is in [docs/test_plan.md](docs/test_plan.md).

### Security Findings & Hardening

1. **Plaintext release before tag verification:** Ascon-AEAD128 is an online cipher, so the authentication tag is only known after the final block is processed. An initial version of `ascon_aead_fsm` asserted `dout_valid` unconditionally on every `PROC_TEXT` command during decryption—including the final block—which passed all 1,089 KAT vectors because none exercise a corrupted tag. A dedicated negative test caught the flaw. The fix buffers the **final** plaintext block and releases it only after `FINAL` completes with `tag_fail == 0`. Earlier blocks in multi-block messages are still streamed before verification (inherent to a bufferless streaming core), so drivers must discard all output when `tag_fail = 1` ([docs/spec.md](docs/spec.md), §9.5).
2. **Bus-level session & tag-oracle hardening (2026-09-27):** A bus-level audit revealed three bypass/leakage vectors: (i) sending the last block and `FINAL` with `mode = 0` mid-decryption bypassed final-block holding and cleared `tag_fail`; (ii) the computed tag remained readable from `TAG0..3` after a failed decryption (acting as a tag oracle for forged messages); and (iii) `tag_fail` persisted across sessions. All three are fixed—`mode` is latched at `INIT`, computed tags are never exposed during decryption, commands are checked for sequence/mode/length—and verified in [`tb/directed/tb_apb_session.v`](tb/directed/tb_apb_session.v). Detailed root-cause writeups are in [docs/BUGS.md](docs/BUGS.md).

---

## Repository Structure

```text
.
├── docs/          spec.md, uarch.md, test_plan.md, BUGS.md, comparison.md, figures/, ref/, reports
├── model/         Python golden reference model (validated against NIST KAT)
├── rtl/
│   ├── core/      ascon_sbox, ascon_linear, ascon_round, ascon_perm, ascon_aead_fsm
│   ├── ip/        ascon_apb.v — synthesizable top-level APB slave IP core
│   └── demo/      Genesys 2 UART demo wrapper (not part of the core IP)
├── tb/
│   ├── unit/      Per-module unit tests against the Python golden model
│   ├── directed/  NIST KAT tests, APB session tests, negative tests, gate-level TB
│   └── sva/       Pure-Verilog APB protocol checker
├── constraints/   XDC timing & pin constraints (OOC + Genesys 2)
├── scripts/       Tcl/Python build, synthesis, Fmax sweep, and analysis scripts
├── reports/       Tool-generated PPA CSVs (ppa.csv, ppa_multidevice.csv)
├── vectors/       Official NIST KAT file (LWC_AEAD_KAT_128_128.txt)
└── Makefile       Cross-platform build & verification entry point (Windows + Linux/macOS)
```

---

## Getting Started

### Prerequisites

- **Icarus Verilog** (`iverilog` / `vvp`) for RTL simulation
- **Python 3** for the golden model and testbench vector/runner scripts
- **Xilinx Vivado 2022.2** (Windows or Linux) for OOC synthesis, implementation, gate-level simulation, and bitstream generation

### Common Commands

```bash
make model        # Run Python golden reference model against NIST KAT
make hexcheck     # Verify tb/directed/kat_128_128.hex matches the NIST KAT file
make regress      # Run all unit + directed testbenches (Icarus Verilog), stops on FAIL
make regress_all  # Run full regression for RPC = 1, 2, and 4
make demo_sim     # Simulate the Genesys 2 UART demo wrapper in Icarus Verilog
make synth        # Out-of-Context synthesis in Vivado
make impl         # Implementation + Fmax sweep
make report       # Post-route hierarchical PPA report
make gatesim      # Gate-level functional sim + SAIF power + static timing evidence
make bitstream    # Full synthesis + implementation + bitstream for Genesys 2 demo
```

The `Makefile` works natively in both Windows (`cmd.exe`) and Linux/macOS (`sh`). Override `RPC` and `PART` on the command line for `unit`, `kat`, `regress`, `synth`, `impl`, or `report`:

```bash
make impl RPC=2 PART=xc7vx485tffg1761-2
```

---

## Comparison with Published Work

All figures for this project below are measured on `xc7a35tcpg236-1`, speed grade **`-1`** (the slowest speed bin in the Artix-7 family—a conservative baseline; `-2`/`-3` silicon clocks higher).

| Work | Ascon Variant | FPGA | Speed Grade | LUT | Fmax (MHz) | Throughput (Mbps) | Mbps / LUT | Power (mW) |
| :--- | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: |
| **This project (RPC=1)** | Ascon-AEAD128 (SP 800-232, rate 128, p8) | `xc7a35tcpg236-1` | `-1` | 1,555 | 182.25 | 2,592.00 | 1.667 | 91 |
| Alharbi et al. 2024 [4] | Ascon-128 v1.2 (rate 64, p6) | `xc7a100tcsg324-3` | `-3` | 1,756 | 317.00 | 376.00 | 0.214 | 222 |
| Malal (n.d.) [5] | ASCON-128 v1.2 (rate 64, p6) | `xc7a200tfbg676-2` | `-2` | 2,957 | 55.25 | 3,535.91 | 1.190 | — |
| Malal (n.d.) [5] | ASCON-128a v1.2 (rate 128, p8) | `xc7a200tfbg676-2` | `-2` | 2,183 | 83.33 | 5,333.30 | 2.440 | — |

> [!NOTE]
> **Comparability:** The published works implement Ascon-128/128a v1.2 (big-endian) rather than NIST SP 800-232 Ascon-AEAD128 (rate 128-bit, p8, little-endian). Rate-64 and rate-128 variants have inherently different throughput ceilings, so absolute Mbps and Mbps/LUT values are included for relative positioning within the Ascon family rather than as a direct head-to-head claim. ASCON-128a (Malal) is the closest structural match (rate 128) but unrolls 4 rounds/cycle versus the `RPC = 1` baseline above. Full comparisons—including Kintex-7/Virtex-7 tables and a serialized reference point (Mohamed et al. [6])—are in [docs/comparison.md](docs/comparison.md).

---

## Limitations

- **Hardware validation:** Not yet tested on physical silicon; the Genesys 2 UART demo (`rtl/demo/`) is verified in Icarus Verilog simulation only.
- **Gate-level timing simulation (SDF):** Back-annotated SDF simulation could not run because the installed Vivado 2022.2 `unisims_ver` library lacks complete specify blocks for `FDCE`, preventing `xsim` SDF annotation. Timing closure is instead evidenced by static timing analysis (`report_timing_summary` on the post-route checkpoint) plus zero-delay gate-level functional simulation (see [docs/BUGS.md](docs/BUGS.md)).
- **Power coverage:** Power is measured only for `RPC = 1` on Artix-7; `RPC = 2/4` and other device families do not yet have SAIF power figures.
- **RPC = 1 critical path:** The critical path runs through the 128-bit tag comparator (synthesized as an 11-`CARRY4` chain) feeding the `dout_r` clock enable so the held final block can be released on the same cycle. Registering `tag_fail` and releasing one cycle later removes it from the critical path ([docs/BUGS.md](docs/BUGS.md)) but changes the `FINAL` cycle count and requires a fresh Vivado sweep.
- **APB throughput ceiling:** Over APB, each 16-byte block requires at least 4 `DIN` writes, 1 `CMD` write, 1 `STATUS` read, and 4 `DOUT` reads (~20 bus cycles vs. 9 core cycles at `RPC = 1` or 5 at `RPC = 2`), capping bus-level throughput at roughly `128 × f / 20` (~1.17 Gbps at 182 MHz for `RPC = 1`). Saturating the unrolled core requires a streaming interface (AXI-Stream or DMA).
- **Online decryption streaming:** Only the final plaintext block is held until tag verification; earlier blocks are released before `FINAL` (see [Security Findings & Hardening](#security-findings--hardening)).

---

## References

1. NIST SP 800-232, *Ascon-Based Lightweight Cryptography Standards for Constrained Devices*, Aug. 2025.
2. ARM IHI 0024, *AMBA APB Protocol Specification*.
3. NIST Lightweight Cryptography Project, `LWC_AEAD_KAT_128_128.txt` known-answer-test vectors.
4. A. R. Alharbi, A. Aljaedi, A. Aljuhni, M. K. Alghuson, H. Aldawood, and S. S. Jamal, "Evaluating Ascon Hardware on 7-Series FPGA Devices," *IEEE Access*, vol. 12, pp. 149076–149089, 2024, doi: `10.1109/ACCESS.2024.3471694`.
5. A. Malal, "High-Performance FPGA Implementations of Lightweight ASCON-128 and ASCON-128a with Enhanced Throughput-to-Area Efficiency," ASELSAN Inc. & Middle East Technical University ([GitHub](https://github.com/AhmetMALAL/ascon-vhdl)).
6. H. A. Mohamed, M. Taher, H. M. Shousha, Z. Mohsen, M. M. Abdelrazik, Y. Ismail, and A. Saeed, "An efficient serialized hardware implementation of the ASCON algorithm," *Scientific Reports*, vol. 16, art. no. 23197, 2026, doi: `10.1038/s41598-026-63223-6`.
