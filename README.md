# 10-bit SAR ADC in GF180MCU

A fully differential 10-bit, 1 MS/s SAR ADC in the open-source GF180MCU process (`gf180mcuD` PDK), built for **slot 7 of the Chipalooza shuttle** (`gf180mcu_ocd_chipalooza`).

It uses a redundant split-capacitor DAC with 13 comparisons and a digital decoder whose weights can be calibrated. The coefficients are fitted off chip and written to registers in the controller.

**Status:** layout is complete. The final slot GDS, [`final/gds/slot_7.gds`](final/gds/slot_7.gds), uses the **case A pin mapping** (inputs on the dedicated pads, VREFP tied to `vdd_3v3`; see [Slot 7 pin mapping](#slot-7-pin-mapping)) and is DRC and LVS clean. The standalone ADC macro passed its full signoff on the extracted layout. The complete slot (package, supply bounce, the shuttle's analog switches and the measured digital supply current) passes at typical conditions. Its corner simulations (ss, ff, sf, fs) are still running.

![Final slot 7 layout](docs/images/slot_7_layout.png)

## Team

| Name | Role |
|---|---|
| Arjun Ananth | Lead designer, design and layout |
| Man Yu | Design and layout |

## Results at a glance

All numbers are from transistor-level simulation of the extracted layout (ngspice), after calibration. Unless marked "slot", they are for the standalone ADC macro with ideal references and supplies. The slot-level results are in [Full-slot results](#full-slot-results-case-a).

| Parameter | Result | Target |
|---|---|---|
| Resolution | 10 bits, offset binary, saturating | 10 bits |
| Sample rate | 1 MS/s (50 MHz clock, 50 clocks per conversion) | 1 MS/s |
| Latency | 45 clocks (900 ns), fixed | fixed |
| SNDR, -0.5 dBFS near Nyquist, slot (tt) | 60.61 dB (ENOB 9.78) in the complete slot | ≥ 59 dB |
| SNDR, -0.5 dBFS near Nyquist | 60.81 dB (ENOB 9.81) at tt; 60.05 dB at ss 125 °C 3.0 V; 60.83 dB at ff -40 °C 3.6 V | ≥ 59 dB |
| SFDR | 73.4 dB (tt) | |
| DNL / INL, full range (tt) | max \|DNL\| 0.24 LSB, max \|INL\| 0.23 LSB; no missing codes, monotonic | ≤ 0.5 LSB |
| DNL / INL, critical transitions | ≤ 0.40 LSB including measurement resolution, at all five PVT corners and on three Monte Carlo dies | ≤ 0.5 LSB |
| Power | 328 µW typical (266 µW ss, 408 µW ff) | |
| ADC macro size | 889 x 399 µm | ≤ 1270 x 410 µm |
| Slot size | 1274.27 x 412.71 µm (official slot 7 frame) | |

The SNDR runs include injected kT/C and comparator noise, because ngspice cannot simulate transient device noise. The comparator noise level comes from a model, not from a noise simulation of the extracted comparator.

## Architecture

The ADC has five parts:

- **Sampler:** differential transmission-gate input switches with separate reset switches for the fine-array nodes.
- **Split CDAC:** a redundant bridge-split array. The main array is 16, 8, 4, 2, 1 Cu, and a 2 Cu bridge connects it to the fine array (60r, 30, 16, 8, 4, 2, 1 Cu plus a 1 Cu dummy). The unit capacitor is a 5 x 5 µm MIM cap. The redundancy lets the decoder correct capacitor mismatch, and early decision errors are recovered by later comparisons.
- **Bottom-plate switch bank:** 24 transmission-gate switches that connect each bottom plate to VCM or VREFP.
- **StrongARM comparator** with 3.3 V devices.
- **Digital controller:** the SAR state machine, a pipelined interval-midpoint decoder and the calibration registers (`gf180mcu_fd_sc_mcu7t5v0` standard cells, 3.3 V). A small slot-interface block sits between the controller and the Chipalooza pins.

### Conversion timing

At 50 MHz each conversion takes 50 clocks:

1. Track the input for 24 clocks (480 ns).
2. Do 13 comparisons, two clocks each (one to settle the DAC, one to compare).
3. Decode the 13 raw decisions into a 10-bit code while the next sample is being taken.

The code is ready 45 clocks (900 ns) after the sampling instant. With RUN set, the ADC converts continuously at 1 MS/s.

### Decoder and calibration

The decoder treats the 13 decisions as an interval and outputs its midpoint:

```text
T_i  = B + sum_{j<i} (d_j - 1/2) * C_j,     B = C_off + sum(C)/2
L    = max T over d = 1,   U = min T over d = 0
code = sat( floor((L + U) / 2) )
```

The 13 weights `C_0..C_12` and the offset `C_off` are programmable, in Q.6 fixed point. They absorb capacitor mismatch, the bridge ratio, parasitic loading and comparator offset. Calibration does not fix dynamic errors such as settling, kickback or reference droop; those were designed to be small enough not to need it.

Calibration is done in the foreground, off chip:

1. Apply a slow ramp (or a staircase of known DC levels) over about ±1.6 V and record the raw decisions.
2. Fit the weights and offset with linear least squares.
3. Write the 14 words with `CAL_EN = 0`, read them back, then set `CAL_EN = 1`.

After reset the decoder uses a built-in set of nominal coefficients, so the ADC works without calibration, just less accurately.

| Address | Content | Width | Nominal value (Q.6) |
|---|---|---|---|
| 0x0 - 0xC | `C_0` .. `C_12`, unsigned | 16 16 15 14 13 12 11 11 10 9 8 7 7 bits | 33763 16881 8441 4220 2110 2042 1021 545 272 136 68 34 32 |
| 0xD | `C_off`, two's complement | 15 bits (±256 LSB) | -2015 |

## Slot 7 pin mapping

The slot uses the official Chipalooza slot 7 frame (52 ports) with the **case A** mapping. The differential input comes in on the two dedicated right-edge pads, `s7_an[0]` and `s7_an[1]`. VREFP is tied to the slot supply `vdd_3v3` inside the slot, and VCM comes in on `analog_bus3`.

### Analog and supply

| Slot port | ADC signal | Notes |
|---|---|---|
| `s7_an[0]` | AINP | Positive input, direct from the pad (no analog switch) |
| `s7_an[1]` | AINN | Negative input, direct from the pad (no analog switch) |
| `analog_bus3` | VCM | Common-mode reference, 1.65 V, from the board, through the slot's analog switch |
| `analog_bus0`, `analog_bus1`, `analog_bus2` | not used | |
| `vdd_3v3` | VDDA, VDDD and VREFP | Analog and digital supplies are routed separately inside the slot and only join at this port. VREFP is tied to this port inside the slot |
| `vss_3v3` | VSS (analog and digital) | Same star connection at the port |
| `vdd_5v0`, `vss_5v0` | not used | |
| `vbias`, `ibias0`, `ibias1` | not used | |

**VREFP is fixed and cannot be adjusted.** It equals the slot's switched 3.3 V supply (the chip's 3.3 V rail after the slot power switch). The conversion is therefore ratiometric to that supply. Supply noise and droop appear directly as reference error. There is no separate reference pin.

Input range is ±1.554 V differential around VCM at VREFP = 3.3 V and VCM = 1.65 V (1 LSB = 3.036 mV). The bottom plates switch between VCM and VREFP, so the full scale scales with VREFP - VCM; keep VCM at half of `vdd_3v3`. VCM needs a low-impedance 1.65 V source on the board; there are no reference buffers on chip.

An earlier mapping (case B: VREFP and VCM from the dedicated pads, inputs on `analog_bus0/1`) was rejected. In full-slot simulation it showed missing codes at the major carries (codes 257-258 and 767-768), consistent with reference settling through the package.

### Digital

| Slot port | Function |
|---|---|
| `clk` | 50 MHz conversion clock (duty cycle 45-52 %, jitter ≤ 50 ps rms) |
| `enable` | Slot select. Low holds the ADC in reset |
| `reset` | Synchronous-release reset. Restores the nominal coefficients, CONFIG = register mode, CAL_EN = 0 |
| `dig_in[15:0]` | WDATA: write data. For reads, bit 0 selects the byte and bits 3:1 the page |
| `dig_in[19:16]` | ADDR: register address |
| `dig_in[20]` | RW: 1 = write, 0 = read |
| `dig_in[21]` | REQ: request toggle, set last |
| `dig_in[22]` | Reserved, keep at 0 |
| `dig_in[23]` | EXT_START: optional real-time start (synchronised) |
| `dig_out[11:0]` | Output word, meaning set by OUT_MODE (below) |

### Registers

| Address | Write | Read |
|---|---|---|
| 0x0 - 0xD | Calibration words (table above). Rejected while CAL_EN = 1 | Read back |
| 0xE | CONFIG: bit 0 CAL_EN, bits 2:1 OUT_MODE, bit 3 RUN | CONFIG |
| 0xF | COMMAND, self-clearing: bit 0 SINGLE_SHOT, bit 1 SNAP_ARM, bit 2 CLEAR_ERR, bit 3 CLEAR_COUNT | Page selected by WDATA[3:1]: 0 STATUS, 1 snapshot code + sat, 2 snapshot raw, 3 snapshot count, 4 conversion count, 5 ID (0xA4F2) |

Each 16-bit read takes two transactions: byte 0 latches the whole value, byte 1 returns the high byte.

### `dig_out` modes

| OUT_MODE | `[11]` | `[10]` | `[9:0]` |
|---|---|---|---|
| 0: code stream | TGL (flips every word) | SAT or ERR | CODE |
| 1: raw stream, beat A | TGL | 0 | RAW[12:3] |
| 1: raw stream, beat B (25 clocks later) | TGL | 1 | {RAW[2:0], SAT, CNT[5:0]} |
| 2, 3: register mode (reset default) | ACK | ERR | {SNAP_VALID, BYTE, RDATA[7:0]} |

### Using it

1. Select slot 7, enable the analog switch for `analog_bus3` (VCM), drive VCM = 1.65 V on that bus, apply the input to the `s7_an[0]/[1]` pads, and start the 50 MHz clock.
2. Release `reset`. Read ACK on `dig_out[11]` and use REQ = ~ACK for the first transaction.
3. For each transaction: set WDATA, ADDR and RW, then toggle REQ. The transaction is done when ACK equals REQ (5 clocks).
4. Program the calibration: write CONFIG with CAL_EN = 0, write addresses 0x0 to 0xD, read them back, then write CONFIG with CAL_EN = 1.
5. Set OUT_MODE = 0 and RUN = 1 for a continuous code stream, and capture `dig_out` on the board, synchronous to the clock or at ≥ 10 MS/s using the TGL edges.

For single conversions, use SNAP_ARM and SINGLE_SHOT and read the snapshot pages. The calibration ramp is collected the same way, over SPI.

## Layout

| | |
|---|---|
| ![ADC macro](docs/images/adc_macro.png) | **ADC macro (`sar_adc_top`), 889 x 399 µm.** Analog section on the left (comparator and sampler at the top, CDAC, switch bank below), digital controller on the right. Analog and digital have separate supply and ground nets inside the macro. In the slot the macro is mirrored, so the analog side faces the right-edge input pads. |
| ![Split CDAC](docs/images/cdac.png) | **Split CDAC**, 289 x 161 µm. P and N halves side by side, built from 5 x 5 µm MIM unit cells. |
| ![Comparator](docs/images/comparator.png) | **StrongARM comparator**, 48 x 39 µm, with an output latch. |
| ![Switch bank](docs/images/switch_bank.png) | **Bottom-plate switch bank**, 246 x 110 µm. 24 transmission-gate 2:1 switches (VCM / VREFP). |
| ![Controller](docs/images/controller.png) | **Digital controller (`sar_adc_ctrl`)**, 525 x 384 µm, placed and routed with OpenROAD. SAR FSM, decoder and calibration registers. |
| ![Slot interface](docs/images/slot_interface.png) | **Slot interface (`sar_adc_slot_if`)**, 300 x 384 µm. Converts the Chipalooza request/acknowledge protocol to the controller's calibration port and multiplexes the outputs onto 12 pins. |

## Verification

### Physical

| Check | Tool | Result |
|---|---|---|
| DRC on `slot_7.gds` | KLayout, GF180MCU-D deck, deep mode | 0 violations (only die-level density flags, covered by chip fill) |
| LVS on `slot_7.gds` | magic 8.3 + netgen 1.5 | circuits match uniquely, all 52 ports |
| LVS negative tests | swapped pins in the reference | fail as expected |
| Pin audit | script | all 52 ports at their official positions |
| STA, ADC controller + slot interface | OpenSTA with extracted parasitics, ss/tt/ff | worst setup +0.94 ns, worst hold +0.28 ns at 50 MHz |
| Gate-level test through the slot pins | Icarus Verilog | 16/16 checks (register access, write protection, calibration, code and raw streams) |
| Mixed-signal smoke test through the slot pins | ngspice, extracted slot, case A | ID 0xA4F2 and calibration readback correct; 19/19 conversions on `dig_out` equal the controller codes |

### Full-slot results (case A)

The complete slot at typical conditions (tt, 27 °C, 3.3 V): the ADC macro plus the extracted slot wiring, the package and bond wires, the shuttle's analog switch on `analog_bus3`, the slot power switch, and the simulated supply current of the digital controller and slot interface. The ADC was calibrated in this setup from a slow ramp.

| Check | Result | Limit |
|---|---|---|
| Calibration fit | full rank (13 of 13 parameters), training error 0.31 LSB rms, 0.92 LSB max | full rank |
| DNL, 49 checks on the 32 critical transitions | 49/49 pass, max \|DNL\| 0.100 LSB (≤ 0.200 including measurement resolution) | ≤ 0.5 LSB |
| INL, same transitions | max \|INL\| 0.205 LSB (≤ 0.305 including measurement resolution) | ≤ 0.5 LSB |
| -0.51 dBFS sine near Nyquist, noise injected | SNDR 60.61 dB, SNR 60.80 dB, THD -74.5 dB, SFDR 74.3 dB, ENOB 9.78 | SNDR ≥ 59 dB with 0.6 dB margin |

Two of the 16 ramp segments stopped early with an ngspice convergence error, so the fit used 553 of the 560 ramp points. One interior point and six points above +1.57 V (already at code 1023) are missing. The linearity and sine runs completed without errors.

### Standalone macro: static linearity

Every one of the 1023 code transitions was located on the extracted layout at typical conditions. These results are for the standalone macro with ideal references. Max |DNL| is 0.24 LSB and max |INL| 0.23 LSB (0.48 / 0.47 LSB including the measurement resolution):

![DNL and INL](docs/images/dnl_inl.png)

The transitions where errors are most likely (carries in the main array and the redundant steps) were checked at all PVT corners and on three Monte Carlo dies (capacitor mismatch plus MOS mismatch), each with its own calibration. All 49 DNL/INL checks on these 32 transitions pass in every case:

![Linearity across corners](docs/images/corners_linearity.png)

### Standalone macro: dynamic performance

Full-scale sine near Nyquist at typical conditions, with noise injected, standalone macro with ideal references:

![Output spectrum](docs/images/spectrum.png)

| Corner | Input | SNDR | ENOB |
|---|---|---|---|
| tt 27 °C 3.3 V | 19.5 kHz, -0.5 dBFS | 60.50 dB | 9.76 |
| tt 27 °C 3.3 V | 496 kHz, -0.5 dBFS | 60.81 dB | 9.81 |
| ss 125 °C 3.0 V | 496 kHz, -0.5 dBFS | 60.05 dB | 9.68 |
| ff -40 °C 3.6 V | 496 kHz, -0.5 dBFS | 60.83 dB | 9.81 |

### What is still open

- The full-slot simulations at the corners (ss 125 °C 3.0 V, ff -40 °C 3.6 V, sf, fs) are running. The full slot is verified at typical conditions only; the corner results above are for the standalone macro.
- In short full-slot runs, VREFP (= `vdd_3v3`) varies by up to 0.95 mV between the late decisions of a conversion.
- SNDR was not simulated at the sf/fs corners or on the Monte Carlo dies. Those are covered by the static linearity checks.
- The Monte Carlo set is three dies, which is not a yield estimate.
- The MIM mismatch is an assumption (σ = 0.5 % per unit), since the PDK has no MIM mismatch model.

## Repository structure

```text
final/gds/slot_7.gds   final layout submitted to the shuttle (top cell slot_7)
circuit_files/
  layout/              block layouts (CDAC, comparator, switch bank, front end, top) and their DRC/LVS reports
  src/                 controller RTL, synthesis scripts and gate-level netlists
  xschem/              schematics
  tb/                  testbenches
results/               block-level simulation results
docs/images/           figures used in this README
src/, tb/              earlier SAR FSM and testbenches
```

## Tools

- xschem, ngspice 47
- KLayout 0.30, magic 8.3, netgen 1.5
- Yosys, OpenROAD, OpenSTA
- Icarus Verilog
- GF180MCU PDK (`gf180mcuD`)
