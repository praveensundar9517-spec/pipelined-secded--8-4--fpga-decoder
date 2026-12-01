# Area-Aware Two-Stage Pipelined SECDED (8,4) Extended Hamming Decoder

A synthesizable, low-footprint **Two-Stage Pipelined SECDED (Single-Error Correction, Double-Error Detection)** extended Hamming `(8,4)` decoder written in **Verilog HDL** and implemented on the **Xilinx Artix-7 FPGA (`xc7a35tcpg236-1`)** using **Vivado 2026.1**.

By placing a synchronous pipeline barrier between syndrome/parity generation and error correction—combined with shared XOR sub-terms, MUX input folding, and synthesis register pruning—this architecture achieves a **7.34× clock speed improvement (`651.46 MHz` estimated $F_{\max}$)** over an unpipelined baseline with **zero additional LUT overhead (`9 LUTs`)**.

---

## Key Highlights & Post-Implementation Results

Targeted at **Artix-7 `xc7a35tcpg236-1`** with a **100 MHz (`10.0 ns`)** clock constraint:

| Metric | Unpipelined Baseline | Proposed 2-Stage Pipelined | Improvement / Impact |
| :--- | :---: | :---: | :--- |
| **Slice LUTs** | `9` (`0.04%`) | **`9` (`0.04%`)** | **0 LUT overhead** |
| **Slice Registers (FFs)** | `5` | **`13` (`0.03%`)** | `+8` FFs (3 unused parity bits pruned) |
| **Slices Used** | `3` | **`3` (`0.04%`)** | Packed within the same 3 Slices |
| **Worst Negative Slack (WNS)** | `−1.274 ns` (Fail) | **`+8.465 ns` (Pass)** | **`+9.739 ns`** slack gain (`0` failing endpoints) |
| **Estimated $F_{\max}$** | `88.70 MHz` | **`651.46 MHz`** | **`7.34×` speedup** |
| **Latency / Throughput** | `1` cycle / `1` word/clk | **`2` cycles / `1` word/clk** | Full single-cycle steady-state throughput |
| **Total On-Chip Power** | — | **`0.074 W`** (`25.4 °C`) | `0.070 W` static, `0.004 W` dynamic (**High** SAIF confidence) |
| **Exhaustive Verification** | — | **`592 / 592` passed** | **`0` errors** (16 clean, 128 1-bit, 448 2-bit faults) |

---

## Architecture Overview

### 1. Codeword & Syndrome Equations
The 8-bit received codeword is ordered as `{p, d6, d5, d4, d3, d2, d1, d0}`, where `p` is the overall parity bit, `{d0, d1, d3}` are Hamming parity bits, and `{d2, d4, d5, d6}` are the 4 message bits:

```text
S0 = d6 ^ d4 ^ d2 ^ d0
S1 = d6 ^ d5 ^ d2 ^ d1
S2 = d6 ^ d5 ^ d4 ^ d3
P  = p ^ d6 ^ d5 ^ d4 ^ d3 ^ d2 ^ d1 ^ d0
```

| Overall Parity (`P`) | Syndrome (`S = {S2, S1, S0}`) | Condition | Decoder Action | `double_err` |
| :---: | :---: | :--- | :--- | :---: |
| `0` | `000` | Error-free codeword | Pass data unchanged | `0` |
| `1` | `≠ 000` | Single-bit error | Invert faulty bit if `S ∈ {011, 101, 110, 111}`; else pass unchanged | `0` |
| `1` | `000` | Overall parity (`p`) flip | Pass data unchanged | `0` |
| `0` | `≠ 000` | Double-bit error | Bypass correction (prevent silent corruption) & flag error | `1` |

### 2. Two-Stage Pipeline & Area-Aware Optimizations
```text
data_in[7:0] ──► [ Stage 1: Shared XOR Tree (S[2:0]) + Reduction XOR (P) ]
                                            │
                                            ▼  (Clock Edge 1)
                 [ Pipeline Barrier: syndrome_reg[2:0], par_reg, data_in_reg ]
                   * Synthesis prunes unused parity bits (keeps d6, d5, d4, d2)
                                            │
                                            ▼
                 [ Stage 2: 4 Inverters + 5-Input MUX + Parity Gate + DED Logic ]
                                            │
                                            ▼  (Clock Edge 2)
                 [ Output Registers: data_out[3:0], double_err ]
```

* **Common Sub-Expression Sharing:** Reuses shared input pairs across $S_0, S_1, S_2$, reducing the syndrome tree from 9 to **8 two-input XOR gates**.
* **Multiplexer Input Folding:** Merges the no-error and parity-bit-error cases into the `default` branch, shrinking the correction MUX from 6 inputs to **5 inputs**.
* **Synthesis Register Pruning:** Although `data_in_reg` captures the incoming word, Stage 2 only reads the 4 message bits (`d6, d5, d4, d2`), allowing Vivado to trim the 3 parity flip-flops (`13 FFs` total instead of `16`).
* **Zero Silent Data Corruption:** The correction MUX output is gated by `par_reg`, ensuring double-bit errors (`P = 0, S ≠ 0`) never trigger bit inversion while asserting `double_err = 1`.

---

## Verification & SoC Integration

1. **Exhaustive Self-Checking XSIM Testbench (`tb_decoder_84.v`):**
   * Tests all **16** possible 4-bit messages across **1** clean codeword, **8** single-bit error patterns, and **28** double-bit error pairs: `16 × (1 + 8 + 28) = 592` vectors (`0` errors over `5,500 ns`).
2. **SAIF-Verified Power Sign-Off:**
   * Exported `secded_activity.saif` from post-implementation gate-level timing simulation into Vivado Power Analyzer, elevating confidence from *Low* (`0.073 W` vectorless) to **High (`0.074 W`)**.
3. **Closed-Loop Vivado IP Integrator SoC (`secded_memory_system`):**
   * Integrated `pipelined_decoder_84_0` with a **100 MHz Clocking Wizard (`clk_wiz`)**, **Processor System Reset (`rst_clk_wiz_100M`)**, and **Virtual Input/Output (`vio_0`)** core (`probe_out0[7:0] -> data_in[7:0]`, `double_err -> probe_in0[0:0]`) for real-time fault injection.
4. **Interactive Gate-Level Visualization:**
   * Synthesized into a live gate-level netlist in **DigitalJS (Yosys)** to verify cycle-by-cycle latching across the pipeline barrier.

---

## Repository Structure

```text
├── rtl/
│   └── pipelined_decoder_84.v      # Synthesizable 2-stage pipelined SECDED (8,4) RTL
├── tb/
│   └── tb_decoder_84.v             # Self-checking 592-vector Verilog testbench
├── constraints/
│   └── artix7_100mhz.xdc           # 10.0 ns (100 MHz) clock constraint for xc7a35tcpg236-1
├── docs/
│   ├── rtl_schematic.png           # Vivado elaborated RTL schematic (33 cells, 47 nets)
│   ├── timing_summary.png          # Post-implementation STA report (WNS = +8.465 ns)
│   ├── utilization_report.png      # Artix-7 resource utilization (9 LUTs, 13 FFs)
│   ├── power_saif_report.png       # High-confidence SAIF power report (0.074 W)
│   ├── xsim_592_waveform.png       # Full 592-vector simulation waveform
│   └── soc_block_design.png        # Vivado IP Integrator closed-loop VIO SoC diagram
└── README.md
```

---

## How to Run in Xilinx Vivado

1. Create a new RTL project in **Xilinx Vivado (2026.1 or later)** targeting **`xc7a35tcpg236-1`** (Artix-7).
2. Add `rtl/pipelined_decoder_84.v` as a Design Source, `tb/tb_decoder_84.v` as a Simulation Source, and `constraints/artix7_100mhz.xdc` as a Constraints file.
3. Run **Behavioral Simulation** in XSIM and execute `run all` in the Tcl Console to verify all **592** test vectors pass (`errors = 0`).
4. Run **Synthesis** and **Implementation** to inspect the post-implementation **Design Timing Summary (`+8.465 ns` WNS)** and **Utilization Report (`9 LUTs, 13 FFs`)**.

---

## Author 

* **Author:** Praveen Sundar M — Dept. of Electronics and Communication Engineering, Kalasalingam Academy of Research and Education
