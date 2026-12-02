# Ascon-AEAD128 APB IP Core

Hardware IP core implementing Ascon-AEAD128 (NIST SP 800-232) with an AMBA APB slave interface, targeting Xilinx 7-series FPGAs.

## Key Results

| Metric | Result |
| :--- | :--- |
| Correctness | 1,089/1,089 NIST LWC KAT vectors pass (encrypt & decrypt) at FSM and APB levels; negative tests assert `tag_fail` and withhold the final block; 60 random messages up to 255 B match the Python model |
| Protocol | 0 violations from pure-Verilog APB checker across encrypt, decrypt, and error runs |
| Artix-7 (`xc7a35tcpg236-1`, `-1`) | RPC=1: 1,555 LUT, 182.25 MHz, 1.667 Mbps/LUT · RPC=2: 2,313 LUT, 170.74 MHz, 1.890 Mbps/LUT · RPC=4: 3,565 LUT, 89.77 MHz, 1.074 Mbps/LUT |
| Fmax across families (RPC=1) | Artix-7 (`-1`): 182.25 MHz · Kintex-7 (`-2`): 304.04 MHz · Virtex-7 (`-2`): 273.45 MHz |
| Power (RPC=1, Artix-7, SAIF) | 91 mW total on-chip (23 mW dynamic) |
| BRAM / DSP | 0 / 0 in all configurations |

*Note: PPA, Fmax, and power figures in this README, [docs/uarch.md](docs/uarch.md), and [reports/](reports/) were measured prior to the v0.2 security fixes ([docs/BUGS.md](docs/BUGS.md)). Cycle counts are unchanged; refresh post-route metrics with `make synth impl report gatesim`.*

## Architecture

![Block diagram](docs/figures/block_diagram.png)

![Datapath](docs/figures/datapath.png)

Hierarchy: `ascon_sbox` + `ascon_linear` → `ascon_round` → `ascon_perm` → `ascon_aead_fsm` → `ascon_apb`.

- [`rtl/core/`](rtl/core/): standalone Ascon-AEAD128 datapath and FSM (no dependency on `rtl/ip/`).
- [`rtl/ip/ascon_apb.v`](rtl/ip/ascon_apb.v): synthesizable top-level APB slave exposing 32-bit registers (`CMD`, `STATUS`, `KEY0–3`, `NONCE0–3`, `DIN0–3`, `DOUT0–3`, `TAG0–3`, `TAGIN0–3`). See [docs/spec.md](docs/spec.md) for the register map and command sequence.

## Design Space Exploration

![Pareto: area vs. throughput](docs/figures/pareto_area_throughput.png)

Unroll sweep (`ROUNDS_PER_CYCLE` = 1, 2, 4) on `xc7a35tcpg236-1` (`-1`):

| Metric | RPC = 1 | RPC = 2 | RPC = 4 |
| :--- | ---: | ---: | ---: |
| Fmax (MHz) | 182.25 | 170.74 | 89.77 |
| LUT (Core / Total) | 1,437 / 1,555 | 2,195 / 2,313 | 3,447 / 3,565 |
| FF (Core / Total) | 732 / 1,517 | 731 / 1,516 | 730 / 1,515 |
| Cycles / 128-bit block | 9 | 5 | 3 |
| Throughput, asymptotic (Mbps) | 2,592.00 | 4,370.94 | 3,830.19 |
| Throughput, 16 B packet (Mbps) | 613.89 | 993.40 | 820.75 |
| Area efficiency (Mbps / LUT) | 1.667 | 1.890 | 1.074 |

`RPC = 2` is Pareto-optimal (+68.6% throughput, +13.4% Mbps/LUT vs. `RPC = 1`). At `RPC = 4`, four chained rounds drop Fmax by 47.4% and degrade efficiency (−35.5% Mbps/LUT vs. `RPC = 1`). Details in [docs/uarch.md](docs/uarch.md) (§6–7).

Multi-device scaling (`RPC = 1`):

| Part | Family | Grade | LUT | FF | Fmax (MHz) | Throughput (Mbps) | Mbps / LUT |
| :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: |
| `xc7a35tcpg236-1` | Artix-7 | `-1` | 1,555 | 1,517 | 182.25 | 2,592.00 | 1.667 |
| `xc7k325tffg900-2` | Kintex-7 | `-2` | 1,557 | 1,517 | 304.04 | 4,324.12 | 2.777 |
| `xc7vx485tffg1761-2` | Virtex-7 | `-2` | 1,558 | 1,517 | 273.45 | 3,889.07 | 2.496 |

## Verification

| Layer | Tool | Coverage |
| :--- | :--- | :--- |
| Reference model | Python ([`model/ascon_model.py`](model/ascon_model.py)) | Validated against NIST KAT (encrypt, decrypt, flipped tag) |
| Unit tests | Icarus Verilog | `ascon_sbox`, `ascon_linear`, `ascon_round`, `ascon_perm` vs. model |
| Directed / KAT | Icarus Verilog | 1,089 NIST KAT encrypt/decrypt ([`tb_aead.v`](tb/directed/tb_aead.v)); hex checked via `make hexcheck` |
| APB tests | Icarus Verilog | Encrypt/decrypt KAT, negative tests, command checks, write locks, `SOFT_RESET`, `DOUT` masking ([`tb_apb.v`](tb/directed/tb_apb.v), [`tb_apb_session.v`](tb/directed/tb_apb_session.v)) |
| Long messages | Icarus Verilog | 60 random vectors up to 255 B ([`tb_long.v`](tb/directed/tb_long.v)) |
| Protocol checker | Pure Verilog ([`tb/sva/apb_checker.v`](tb/sva/apb_checker.v)) | Bus-master rules (1–3) and DUT rules (4–8: `tag_fail` gating, `KEY` reads 0, `pslverr`, X-checks) |
| Gate-level & STA | Vivado `xsim` + `report_timing_summary` | Zero-delay functional sim + SAIF power (20 KAT vectors) + non-negative post-route WNS |

CI ([`.github/workflows/regress.yml`](.github/workflows/regress.yml)) runs `model`, `hexcheck`, `regress` for `RPC = 1, 2, 4`, and `demo_sim` on every push. Requirement map: [docs/test_plan.md](docs/test_plan.md).

### Security Fixes

- **Final-block withholding:** The final decrypted block is held in a register and released only when `FINAL` completes with `tag_fail == 0`. Earlier blocks stream out before `FINAL` (bufferless core); software must discard all plaintext if `tag_fail = 1` ([docs/spec.md](docs/spec.md), §9.5).
- **Bus-level hardening:** `mode` is latched at `INIT`, computed tags are never exposed to `TAG0..3` on decrypt, `tag_fail` is cleared per session, and commands are checked for sequence/mode/length ([`tb_apb_session.v`](tb/directed/tb_apb_session.v), [docs/BUGS.md](docs/BUGS.md)).

## Repository Structure

```text
docs/          spec.md, uarch.md, test_plan.md, BUGS.md, comparison.md, figures/, ref/
model/         Python golden reference model
rtl/core/      ascon_sbox, ascon_linear, ascon_round, ascon_perm, ascon_aead_fsm
rtl/ip/        ascon_apb.v (top-level APB slave IP)
rtl/demo/      Genesys 2 UART demo wrapper
tb/unit/       Per-module unit tests
tb/directed/   KAT, APB session, long-message, negative, and gate-level testbenches
tb/sva/        APB protocol checker
constraints/   OOC and Genesys 2 XDC files
scripts/       Vivado Tcl and Python helper scripts
reports/       ppa.csv, ppa_multidevice.csv
vectors/       LWC_AEAD_KAT_128_128.txt
```

## Getting Started

Requires Icarus Verilog, Python 3, and Vivado 2022.2 (for synthesis/implementation).

```bash
make model        # Python golden model vs. NIST KAT
make hexcheck     # Verify kat_128_128.hex against NIST KAT
make regress      # Run all unit + directed testbenches (stops on FAIL)
make regress_all  # Regression for RPC = 1, 2, 4
make demo_sim     # Genesys 2 UART demo simulation (Icarus)
make synth        # Out-of-Context synthesis (Vivado)
make impl         # Implementation + Fmax sweep
make report       # Post-route hierarchical PPA report
make gatesim      # Gate-level functional sim + SAIF power + STA
make bitstream    # Genesys 2 demo bitstream
```

Override `RPC` or `PART` on the command line, e.g. `make impl RPC=2 PART=xc7vx485tffg1761-2`.

## Comparison with Published Work

| Work | Variant | FPGA | Grade | LUT | Fmax (MHz) | Throughput (Mbps) | Mbps / LUT | Power (mW) |
| :--- | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: |
| **This project (RPC=1)** | Ascon-AEAD128 (SP 800-232, r=128, p8) | `xc7a35tcpg236-1` | `-1` | 1,555 | 182.25 | 2,592.00 | 1.667 | 91 |
| Alharbi et al. 2024 [4] | Ascon-128 v1.2 (r=64, p6) | `xc7a100tcsg324-3` | `-3` | 1,756 | 317.00 | 376.00 | 0.214 | 222 |
| Malal [5] | ASCON-128 v1.2 (r=64, p6) | `xc7a200tfbg676-2` | `-2` | 2,957 | 55.25 | 3,535.91 | 1.190 | — |
| Malal [5] | ASCON-128a v1.2 (r=128, p8) | `xc7a200tfbg676-2` | `-2` | 2,183 | 83.33 | 5,333.30 | 2.440 | — |

*Published works implement Ascon-128/128a v1.2 rather than SP 800-232; rate-64 vs. rate-128 and 4-round-unrolled vs. RPC=1 figures are for relative positioning only. Full tables in [docs/comparison.md](docs/comparison.md).*

## Limitations

- Verified in simulation only; the Genesys 2 UART demo has not been tested on physical hardware.
- SDF timing simulation is blocked by missing `FDCE` specify blocks in Vivado 2022.2 `unisims_ver`; timing is verified via post-route STA + zero-delay gate-level functional sim ([docs/BUGS.md](docs/BUGS.md)).
- SAIF power is measured only for `RPC = 1` on Artix-7.
- `RPC = 1` critical path is the 128-bit tag comparator feeding `dout_r` enable; registering `tag_fail` would break this path at the cost of +1 `FINAL` cycle.
- APB throughput is bus-bound (~20 cycles per 16 B block → ~1.17 Gbps at 182 MHz); saturating the core requires AXI-Stream or DMA.
- Only the final plaintext block is withheld before tag verification during decryption.

## References

1. NIST SP 800-232, *Ascon-Based Lightweight Cryptography Standards for Constrained Devices*, Aug. 2025.
2. ARM IHI 0024, *AMBA APB Protocol Specification*.
3. NIST LWC Project, `LWC_AEAD_KAT_128_128.txt`.
4. A. R. Alharbi et al., "Evaluating Ascon Hardware on 7-Series FPGA Devices," *IEEE Access*, vol. 12, pp. 149076–149089, 2024, doi: `10.1109/ACCESS.2024.3471694`.
5. A. Malal, "High-Performance FPGA Implementations of Lightweight ASCON-128 and ASCON-128a," ([GitHub](https://github.com/AhmetMALAL/ascon-vhdl)).
6. H. A. Mohamed et al., "An efficient serialized hardware implementation of the ASCON algorithm," *Scientific Reports*, vol. 16, 23197, 2026, doi: `10.1038/s41598-026-63223-6`.
