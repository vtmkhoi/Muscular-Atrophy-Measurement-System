# ModuleEIM – Electrical Impedance Myography (Zero to Hero)

> **Module status:** Late-stage design. KiCad schematic Rev 1.0 drawn (19-Apr-2026), 4-layer PCB layout in progress, LTSpice validation of the full chain in progress, bench bring-up not started.
> **Target:** 3 MHz tetrapolar bioimpedance measurement (multi-frequency sweep allowed by the advisor), 100 µA – 1 mA injection current, design point 500 µA peak (353.6 µA rms).
> **Goal of this doc:** End-to-end reference covering theory, the **current** signal chain, component-level engineering and verification.
> **Document version:** 2.0 — rewritten 2026-12-20 to match the current architecture (v1.0 dated 2026-05-01 was obsolete, see changelog).

### Sources of truth (in this order)
1. `EIM_Module.kicad_sch` Rev 1.0 (sheets: dds_signal_generator, buffer_filter_blocks, vccs_load, gain_phase_detect) — **master for topology, pins and J5**.
2. LTSpice simulation (VCCS, sense chain, detector levels) — master for gains and signal levels.
3. Board 1 (PSU+MCU) Rev 0.4 + Rev 0.5 delta — master for rails, ADS1115, ESP32-S3 pins.
4. Datasheets in the project (AD9834 Rev. D, AD8302 Rev. B, AD8014 Rev. C, AD8130, AD8066).

Status tags used below: ✅ confirmed (schematic / datasheet / simulation) · 🟠 must be checked or measured · 🔴 wrong / forbidden.

### Changelog v1.0 → v2.0
| Area | v1.0 (obsolete) | v2.0 (current) |
|---|---|---|
| Signal order | DDS → LPF → AD8130 → AD8014 | DDS → **AD8130 → AD8014 (G=2) → LPF** → VCCS (as drawn in KiCad) |
| DDS clock | 75 MHz, "AD9834 max MCLK 75 MHz" | Owned AD9834**BRUZ** = **50 MHz max** (75 MHz is the CRUZ grade); XO replaced by **48 MHz** ASDMB-48.000MHZ-XY-T |
| MCU / ADC | STM32F411 + external SPI ADC (ADS8881/ADS8688) | **ESP32-S3** sole MCU + **ADS1115** (I²C) on Board 1 |
| VCCS supply | idea of a ±12 V rail | Only **±5VA** exists on Board 1 (headroom to be proven) |
| Sense gains | V-sense G=10, I-sense G=5, 50 mV rms | Simulated chain is **unity gain**: INPA ≈ 17–70 mV rms, INPB ≈ 35 mV rms |
| AD8302 | wrong pin map, 1 nF filter caps, VPOS 3 V | Datasheet pin map, 0.1 µF OFSx, 10 nF MFLT/PFLT, VPOS = +5VA, 52.3 Ω shunts |
| Phase formula | sign error in firmware snippet | Datasheet equation (Section 13) |
| Safety numbers | 30 mA limit in one place, 10 mA in another | 10 mA rms ceiling above 100 kHz used everywhere |

---

## Table of Contents

1. [What is EIM and why it works](#1-what-is-eim-and-why-it-works)
2. [Bioimpedance theory — first principles](#2-bioimpedance-theory--first-principles)
3. [Tetrapolar measurement principle](#3-tetrapolar-measurement-principle)
4. [System block diagram (current)](#4-system-block-diagram-current)
5. [Block 1: DDS signal source (AD9834)](#5-block-1-dds-signal-source-ad9834)
6. [Block 2: Differential-to-single (AD8130) and buffer (AD8014)](#6-block-2-differential-to-single-ad8130-and-buffer-ad8014)
7. [Block 3: Anti-imaging LPF](#7-block-3-anti-imaging-lpf)
8. [AD8130 and AD8066 usage rules](#8-ad8130-and-ad8066-usage-rules)
9. [Block 4: VCCS (Voltage-Controlled Current Source)](#9-block-4-vccs-voltage-controlled-current-source)
10. [Block 5: Tetrapolar electrodes](#10-block-5-tetrapolar-electrodes)
11. [Block 6: Voltage sense path](#11-block-6-voltage-sense-path)
12. [Block 7: Current sense path](#12-block-7-current-sense-path)
13. [Block 8: Gain/phase detector (AD8302)](#13-block-8-gainphase-detector-ad8302)
14. [Block 9: ADC (ADS1115) and firmware math](#14-block-9-adc-ads1115-and-firmware-math)
15. [Signal chain budget — numerical trace](#15-signal-chain-budget--numerical-trace)
16. [Calibration](#16-calibration)
17. [Layout & PCB practices for 3 MHz](#17-layout--pcb-practices-for-3-mhz)
18. [Common pitfalls & risks](#18-common-pitfalls--risks)
19. [Related documents](#19-related-documents)

---

## 1. What is EIM and why it works

**Electrical Impedance Myography (EIM)** is a **non-invasive** technique that injects a weak high-frequency AC current into muscle tissue and measures the resulting voltage to derive complex impedance Z = R + jX.

The technique exploits the fact that **muscle tissue is not purely resistive**:
- Cell membranes act as capacitors (lipid bilayer)
- Intracellular and extracellular fluids act as resistors (ion conductivity)
- The frequency response of |Z|, R, X, θ reveals **cellular structure**

### Clinical utility
- **Phase angle θ** correlates with cell membrane integrity. Healthy muscle has higher phase angle; atrophic / fibrotic muscle has lower.
- **Reactance X** drops as muscle fibers are replaced by fat or connective tissue.
- **Anisotropy** (impedance along vs across fiber direction) is a fingerprint of muscle architecture.
- Used as biomarker in: ALS, Duchenne muscular dystrophy (DMD), spinal muscular atrophy (SMA), sarcopenia, peripheral nerve injury.

> [!warning] Medical claims
> EIM is a **research biomarker**, not a standalone diagnostic. Do not claim clinical diagnostic certainty unless validated against gold-standard methods (MRI, CT, biopsy) in your specific population.

---

## 2. Bioimpedance theory — first principles

### 2.1 Cell-level model

A biological cell can be modeled as:

```
        ┌─── R_e (extracellular fluid) ────┐
        │                                  │
   ●────┤                                  ├────●
        │   ┌── R_i (intracellular) ───┐   │
        │   │                          │   │
        └───┤        C_m (membrane)    ├───┘
            │                          │
            └──────────────────────────┘
```

**Equivalent impedance (single Cole element):**

```
Z(ω) = R_∞ + (R_0 - R_∞) / (1 + (jωτ)^α)
```

Where:
- `R_0` = impedance at DC (current bypasses cells, only extracellular path)
- `R_∞` = impedance at very high frequency (membranes look like short, current goes through both compartments)
- `τ = R·C` time constant of membrane
- `α` = Cole-Cole exponent (0 < α ≤ 1), describing distribution of relaxation times

### 2.2 Frequency dispersion regions

Biological tissue exhibits three classical dispersion regions (Schwan):

| Region | Frequency range | Physical mechanism |
|---|---|---|
| **α-dispersion** | 1 Hz – 10 kHz | Counter-ion polarization at membrane |
| **β-dispersion** | 10 kHz – 100 MHz | Cell membrane charging/discharging |
| **γ-dispersion** | > 100 MHz | Water dipole rotation |

> **MAMS targets 3 MHz → middle of β-dispersion** = best sensitivity to muscle membrane / cellular structure.

### 2.3 Why higher frequency is better (up to a point)

| Frequency | Behavior |
|---|---|
| Low (< 10 kHz) | Current bypasses cells → only extracellular info, dominated by skin-electrode impedance |
| Middle (10 kHz – 1 MHz) | β-dispersion onset, partial cell penetration |
| **High (1–10 MHz)** | Full cellular penetration, phase angle reveals membrane health |
| Very high (> 100 MHz) | Stray capacitance dominates, hard to measure accurately |

### 2.4 Measurement equation

Once injection current `I(ω)` and resulting voltage `V(ω)` are known as phasors:

```
Z(ω) = V(ω) / I(ω) = |Z|·e^(jθ)
|Z| = |V| / |I|       (magnitude)
θ = ∠V − ∠I            (phase)
R = |Z|·cos(θ)         (resistance, real part)
X = |Z|·sin(θ)         (reactance, imaginary part)
```

---

## 3. Tetrapolar measurement principle

### 3.1 Why two-electrode (bipolar) fails at low impedance

In a bipolar setup, the same two electrodes inject current AND measure voltage:

```
V_measured = I × (Z_electrode_1 + Z_tissue + Z_electrode_2)
```

The **electrode-skin contact impedance** can be 10 kΩ to several MΩ at low frequency — far larger than the tissue Z (~50–500 Ω). The measurement is dominated by electrode artifacts.

### 3.2 Tetrapolar (four-electrode) solution

Use **separate electrodes for current injection vs voltage sense**:

```
          ┌── I_inject ───┐                    ┌─── I_return ──┐
          │               │                    │               │
       [HC]            [HP]                 [LP]            [LC]
   (high current)  (high potential)    (low potential) (low current)
          │               │                    │               │
          └─►─────────────●────tissue──────────●──────────────►
                         V_sense+              V_sense−
```

- **HC, LC = current electrodes (outer)** — inject and return I
- **HP, LP = voltage electrodes (inner)** — measure V across tissue
- Voltage measurement uses **high-input-impedance amplifier** → almost zero current flows through HP/LP → electrode-skin Z does NOT cause voltage drop on the sense path

This **eliminates the dominant error source** at low frequencies and is the standard method for accurate bioimpedance.

### 3.3 Standard electrode arrangement (Sanchez et al., 2016)

Order along the muscle: **LC – LP – HP – HC**, equally spaced (typical d = 1–7 cm depending on muscle size).

### 3.4 Effect of electrode displacement
Per Sanchez 2016 (project file `EIM__Guildine_to_electrode_positioning_for_human.pdf`):
- Bringing current electrodes closer to potential electrodes → R and X **increase exponentially**
- Misplacement in the longitudinal axis affects readings far more than transverse
- For ICC ≥ 0.9 reproducibility, electrode placement precision should be ≤ 0.5 cm
- For small muscles (< 5 cm), use a **rigid metal electrode array** with fixed inter-electrode distance

---
## 4. System block diagram (current)

Reference designators below are the **KiCad** ones (`EIM_Module.kicad_sch` Rev 1.0). The LTSpice file numbers the same blocks differently (VSENSE_BUFFER = U5, VSENSE_DIFF = U6, ISENSE_DIFF = U7, DET_BUFFER = U8) — use the KiCad names in documents.

```
                                   EIM SIGNAL CHAIN (Board 2)
                                   ──────────────────────────
 ┌────────────────┐   ┌───────────────┐   ┌───────────────┐   ┌─────────────────────┐
 │ U1 AD9834BRUZ  │──►│ U2 AD8130     │──►│ U3 AD8014     │──►│ 7th-order elliptic  │
 │ MCLK 48 MHz XO │   │ diff → single │   │ buffer, G = 2 │   │ LC LPF, fc ≈ 4.5 MHz│
 │ IOUT/IOUTB     │   │ (DDS sheet)   │   │ 499 Ω / 499 Ω │   │ (CN0304 style)      │
 │ R1,R2 200 Ω    │   └───────────────┘   └───────────────┘   └──────────┬──────────┘
 │ C2,C3 20 pF    │                                                      │ VIN_FILTERED
 └────────────────┘                                                      ▼
                                                        ┌──────────────────────────────┐
                                                        │ VCCS (bipolar, "EDN-type")   │
                                                        │ U4 AD8130 + U7 AD8066        │
                                                        │ R40 2 kΩ, C56 47 nF (DC block)│
                                                        │ R44 100 Ω / R30 47 Ω isolation│
                                                        └───────┬──────────────┬───────┘
                                                CURRENT_PUMP_1  │              │ CURRENT_PUMP_2
                                                      (J8)      ▼              ▼      (J2)
                                         HC ─────────── TETRAPOLAR ELECTRODES ──────────── LC
                                                  HP (J3)  tissue  LP (J4)
                                                    │                │
                                       ┌────────────▼────────────────▼──────────┐
                                       │ U5 AD8066 (2 × unity buffer, 1 pF Cf)  │
                                       └────────────┬────────────────┬──────────┘
                                                    ▼                ▼
                                       ┌─────────────────────────────────┐   ┌──────────────────────┐
                                       │ U8 AD8130 (V-sense diff, G = 1) │   │ U6 AD8130 (I-sense,  │
                                       └────────────┬────────────────────┘   │ G = 1) ◄── shunt     │
                                                    │ V_TISSUE_RAW           └──────────┬───────────┘
                                                    ▼                                   ▼ I_SENSE_RAW
                                       ┌──────────────────────────────────────────────────────────┐
                                       │ U10 AD8066 (DET_BUFFER, 2 ch, G = 1)                      │
                                       │ 0.1 µF C0G coupling + 52.3 Ω shunt at each input          │
                                       └──────────────┬──────────────────────────────┬────────────┘
                                                      ▼ INPA                         ▼ INPB
                                       ┌──────────────────────────────────────────────────────────┐
                                       │ U9 AD8302 (VPOS = +5VA)  VMAG–MSET, VPHS–PSET shorted    │
                                       └──────────────┬──────────────────────────────┬────────────┘
                                                      │ VMAG (J5-25)                 │ VPHS (J5-21)
 ══════════════════════════════════════ J5 (28-pin, 2 mm, boards stacked) ═══════════════════════════
                                                      ▼                              ▼
                                   Board 1: R 1 kΩ + 10 nF C0G each ──► ADS1115 AIN0 / AIN1 (I²C, 0x48)
                                                                          │ SDA IO17 / SCL IO18, ALERT IO21
                                                                          ▼
                                                                   ESP32-S3-WROOM-1-N8R2
                                    (also drives AD9834: FSYNC IO10, SDATA IO11, SCLK IO12,
                                     FSELECT IO13, PSELECT IO14, SLEEP IO15, RESET IO16 → 33 Ω → J5)
```

**Supplies to Board 2 (all from Board 1 through J5):** +5VA (J5-18), −5VA (J5-28), +3.3V (J5-4, AD9834 DVDD + XO), +3.3AV (J5-1, AD9834 AVDD). Loads per Rev 0.4/0.5: +5VA ≈ 139–140 mA, −5VA ≈ 105–108 mA, +3.3V ≈ 23–24 mA, +3.3AV ≈ 6.5–8.3 mA. 🟠 The 15 mA "signal current" allowance on ±5VA is an estimate — measure on the built board.

> [!note] Why the order matters
> v1.0 of this document drew the LPF *before* the AD8130 and AD8014. The KiCad schematic has it the other way round: the AD8014 is the "Buffer/Gain drive to filter" and the LPF sits after it, directly in front of the VCCS. The LPF therefore also cleans up AD8130/AD8014 wideband noise, and the AD8014 must be able to drive the filter's source/load termination.

---

## 5. Block 1: DDS signal source (AD9834)

### 5.1 Why DDS over other generators?

| Method | Pros | Cons |
|---|---|---|
| Crystal oscillator | Low jitter | Fixed frequency, no sweep |
| LC oscillator | Cheap | Drift, hard to tune precisely |
| AD5933 (integrated AFE) | All-in-one | Limited to ~100 kHz, not suitable for 3 MHz |
| AD9833 | Cheap DDS | Lower MCLK (25 MHz), poorer SFDR at high freq |
| **AD9834** | 28-bit phase accumulator, 10-bit DAC, FSK/PSK pins, sweepable | Needs reconstruction filter; MCLK limit depends on grade |

### 5.2 Key AD9834 parameters (datasheet Rev. D — verify numbers you rely on)

| Parameter | Value | Source |
|---|---|---|
| Max MCLK, **AD9834BRUZ** (the part on the board) | **50 MHz** | Ordering Guide, p. 29 ✅ |
| Max MCLK, AD9834CRUZ | 75 MHz | Ordering Guide, p. 29 ✅ |
| MCLK period t1 (50 MHz grade) | ≥ 20 ns | Timing Table 2 ✅ |
| Phase accumulator / DAC | 28-bit / 10-bit | datasheet |
| Output | complementary current outputs IOUT / IOUTB | datasheet |
| Full-scale current | I_FS = 18 × V_REF / R_SET (V_REF ≈ 1.18 V) | datasheet FSADJ section 🟠 re-check page |
| Supplies | DVDD from +3.3V (J5-4), AVDD from +3.3AV (J5-1) | Board 1 Rev 0.4 ✅ |

> [!warning] The old "75 MHz" statements are void
> v1.0 and the April KiCad sheet use a 75 MHz oscillator (Y2). A 75 MHz clock on an AD9834**BRUZ** violates its 50 MHz maximum. Decision (Dec 2026): replace Y2 with **ASDMB-48.000MHZ-XY-T** (48 MHz, same 2.5×2.0 mm footprint/pinout, no PCB change). 48 MHz ≤ 50 MHz and t1 = 20.83 ns ≥ 20 ns ✅. 🟠 The ASDMB datasheet is not read yet: check VDD range, output high level vs the AD9834 MCLK input threshold at 3.3 V, and supply current (Board 1 budget still carries 16 mA from the 75 MHz part as an upper bound).

### 5.3 Frequency tuning equation

```
f_out = (FTW × f_MCLK) / 2^28          FTW = f_out × 2^28 / f_MCLK
```

For f_MCLK = 48 MHz:

| Quantity | Value |
|---|---|
| Frequency resolution | 48e6 / 2^28 = 0.179 Hz |
| FTW for 3 MHz | 3e6 × 2^28 / 48e6 = 16 777 216 = **0x1000000** |
| Nyquist | 24 MHz |
| First image (f_MCLK − f_out) | 45 MHz |
| f_out / f_MCLK | 1/16 |

The 28-bit word is loaded over SPI into FREQ0/FREQ1. **Firmware must use MCLK = 48 MHz** (a leftover 75 MHz constant shifts the output to 1.92 MHz).

Sweep note (advisor allows a multi-frequency sweep): avoid sweep points within ±20 kHz of 1.200 MHz and 2.400 MHz (ADP5070 switching frequency and its 2nd harmonic) and of the ADP2303 buck band (595–805 kHz and harmonics). Measure the real spur frequencies on each board and exclude them in firmware.

### 5.4 Output amplitude (corrected)

KiCad values: R_SET = R7 = 6.8 kΩ on FSADJ, load resistors R1 = R2 = 200 Ω on IOUT/IOUTB, C2 = C3 = 20 pF.

```
I_FS = 18 × 1.18 V / 6.8 kΩ = 3.12 mA
```

The DAC current is unipolar (0 … I_FS), so a full-scale sine has amplitude I_FS/2 around a DC level of I_FS/2:

```
Per output, across 200 Ω : DC = 0.312 V, amplitude = 0.312 V peak = 0.625 V p-p
Differential (IOUT − IOUTB): 0.625 V peak = 1.25 V p-p
```

(v1.0 called 0.625 V the single-ended *peak*, i.e. a factor 2 too high.) The 200 Ω / 20 pF pair also forms a 1/(2π·200·20 pF) ≈ 40 MHz pole — useful against the 45 MHz image, irrelevant at 3 MHz. 🟠 Output compliance is 0.8 V per the old notes; the 0.625 V p-p swing is inside it, but re-check against the datasheet table.

### 5.5 SPI control and J5 pins

| Signal | ESP32-S3 pin | Through | J5 pin |
|---|---|---|---|
| FSYNC | IO10 | 33 Ω | 13 |
| SDATA | IO11 | 33 Ω | 5 |
| SCLK | IO12 | 33 Ω | 9 |
| FSELECT | IO13 | 33 Ω | 10 |
| PSELECT | IO14 | 33 Ω | 8 |
| SLEEP | IO15 | 33 Ω | 12 |
| RESET | IO16 | 33 Ω | 14 |

Defaults on Board 2: RESET is active HIGH, so it idles high (output held until firmware releases it); SLEEP, FSELECT, PSELECT idle low.

Start-up sequence: 1) +3.3V present before the ESP32 drives SPI (the ADP7118 is always-on for this reason); 2) wait ≥ 50 ms after the ±5VA rails come up (EIM_PWR_EN, IO38); 3) pulse RESET high; 4) write the control register for 28-bit writes (B28 = 1); 5) write FREQ0 (14 LSBs, then 14 MSBs); 6) optionally PHASE0; 7) clear RESET.

### 5.6 The DAC output needs reconstruction filtering → Section 7

> [!important] Why AD9834 needs an LPF after it
> The DAC output contains the wanted sine plus **images at k·f_MCLK ± f_out** (45 MHz and 51 MHz first), sin(x)/x droop, and quantisation/DNL harmonics. The LPF must pass 3 MHz flat and reject everything above.

---

## 6. Block 2: Differential-to-single (AD8130) and buffer (AD8014)

### 6.1 U2 AD8130 (DDS sheet)

Receives IOUT/IOUTB (after the 200 Ω/20 pF networks) and converts to single-ended. KiCad annotations: **R20, R22 = R_Feedback (1 kΩ)**, **R3, R8 = R_Gain (499 Ω)**, REF to AGND, PD pulled up through a resistor.

| Parameter | AD8130 (check datasheet before relying on it) |
|---|---|
| Role | high-speed differential receiver, FB pin sets gain |
| Gain formula | G = 1 + R_F / R_G (datasheet) |
| Supplies | ±5 V is within the supported range |

🟠 **Gain check:** with R_F = 1 kΩ and R_G = 499 Ω the formula gives G ≈ 3.0, whereas earlier notes record "G = 2". Confirm on the schematic which resistors really form R_F and R_G, and fix the gain budget (Section 15).

🟠 **PD pin:** the AD8130 logic-high threshold is +V_S − 1.5 V (≈ 3.5 V at +5 V). If U2's PD is pulled to **+3.3 V** it is *below* that threshold. Tie PD to +5VA (as R28/R31/R33 do on the VCCS sheet).

### 6.2 U3 AD8014 (buffer/gain drive to the filter)

Current-feedback amplifier, **G = +2 with 499 Ω / 499 Ω** (R_F = R_G). The AD8014 datasheet (Rev. C) quotes its large-signal bandwidth with R_F = 500 Ω, so 499 Ω is consistent with the characterised point ✅.

| Rule | Why |
|---|---|
| Feedback resistors are **not optional** on a CFA, even at G = +1 | R_F sets stability and bandwidth |
| 100 nF C0G ≤ 2 mm from each supply pin + 10 µF bulk (C34, C39, C33, C40 on the sheet) | missing decoupling = oscillation at MHz |
| Keep the feedback loop < 1 cm, no stray C on the −IN node | CFA is sensitive to capacitance on −IN |
| Supply ±5VA | AD8014 operating range is 4.5–12 V ✅ |

### 6.3 Gain plan (must close to 2.0 V p-p at the VCCS)

```
1.25 V p-p (DDS differential)  ×  G_U2  ×  2 (U3)  ×  A_LPF  =  2.0 V p-p  (1 V peak into the VCCS)
→ G_U2 × A_LPF = 0.80  (−1.9 dB)
```

Two self-consistent ways to get there: single-terminated filter (A_LPF ≈ −1.9 dB incl. loss) with G_U2 ≈ 1, or a double-terminated LC ladder (flat −6 dB plus ~2 dB loss) with G_U2 ≈ 2. 🟠 Decide which one the schematic implements (R14, R15, R27 = 51 Ω on the filter sheet look like terminations) and confirm with an `.ac` run.

---

## 7. Block 3: Anti-imaging LPF

### 7.1 Why we need it

The DDS DAC output is a stair-step approximation of a sine. This produces spectral images at f_MCLK ± f_out and quantisation noise spread up to f_MCLK/2. For a clean current command, suppress everything above the signal band.

### 7.2 Cutoff frequency selection

Common mistake: fc = f_signal. That gives ~3 dB loss and ~45° phase shift at the signal itself.

```
fc = 1.5 … 2 × f_signal  →  4.5 … 6 MHz for 3 MHz.   MAMS: fc ≈ 4.5 MHz
```

With MCLK = 48 MHz the first image sits at 45 MHz, a decade above fc, so even a modest-order elliptic gives large rejection there ✅.

### 7.3 Filter type

| Type | Passband flat? | Stopband sharp? | Phase linear? | Ringing? |
|---|---|---|---|---|
| Butterworth | Flat | Moderate | No | Mild |
| Chebyshev I | Ripple | Sharp | No | Yes |
| **Elliptic (Cauer)** | Ripple | **Very sharp** | No | Yes |
| Bessel | Flat | Slow | **Yes** | None |

MAMS uses the **7th-order elliptic LC ladder**, fc ≈ 4.5 MHz, following ADI's CN0304 circuit note ("Circuits from the Lab") ✅ (`buffer_filter_blocks.kicad_sch`: three inductors L1–L3 = 1.0 / 1.5 / 1.8 µH in 0603, capacitors C19–C32 in the 10 pF – 1 nF range, 0603).

> [!note] Phase is not free
> An elliptic filter has strongly non-linear phase near fc. At 3 MHz the filter adds a fixed phase to the *current command*, but both AD8302 inputs are measured **after** the tissue (V and I), so this phase cancels in the V-vs-I comparison. What matters is that the filter is stable in magnitude, since the current amplitude is derived from it.

### 7.4 Practical tips

- **C0G/NP0 only**, 1 % or better; X7R changes value with bias and temperature and detunes the ladder.
- Use high-Q inductors (Coilcraft 0805CS-type or equivalent) and check SRF ≫ 4.5 MHz 🟠.
- If a capacitor value is unavailable, place two close values in parallel (e.g. 100 pF + 47 pF = 147 pF); mind the extra parasitics.
- Passive LC is preferred here: no GBW limit (an active filter would need GBW ≫ 50 × fc ≈ 225 MHz), no op-amp distortion.

### 7.5 Single-ended vs differential LPF

The AD9834 outputs are a complementary pair. MAMS converts to single-ended **before** the LPF (U2) and filters single-ended. A differential LPF before U2 would improve PSRR/CMRR but doubles the component count; the CN0304-style single-ended filter was kept 🟠 revisit only if the spur measurements demand it.

---

## 8. AD8130 and AD8066 usage rules

Where each part is used (KiCad): AD8130 → U2 (DDS), U4 (VCCS), U6 (I-sense), U8 (V-sense). AD8066 → U5 (V-sense buffer), U7 (VCCS output/return), U10 (detector buffer).

| Rule | Detail |
|---|---|
| **PD pin** | Never floating. Tie to +VS (or a pull-up referenced to +VS), not to a 3.3 V logic rail. VCCS sheet: R28/R31/R33 10 kΩ to +5VA ✅ |
| **REF pin** | Normally AGND. In the VCCS the REF net is part of the bootstrapped feedback ("REF" net on the sheet) — do not "fix" it to GND |
| **Unused AD8066 channel** | +IN to AGND, −IN shorted to OUT (unity follower) — never floating. U10 uses both channels (INPA, INPB) |
| **Unity-gain buffer (VFA)** | OUT → −IN with 0 Ω; R_F has no role at G = +1 for a voltage-feedback part |
| **AD8066 SPICE model** | Fails the DC operating point with AC-coupled inputs and no bias path → `.ic V(N012)=0 V(N015)=0` or substitute LTC6253 in simulation only; keep AD8066 on the PCB |
| **Input bias** | FET inputs need a DC return: 10 MΩ to AGND on the electrode buffer inputs |
| **Decoupling** | Each supply pin 100 nF C0G/X7R ≤ 2 mm + 10 µF bulk; the sheets carry 0.1 µF (0603/1206) and 10 µF (0805) per IC |
| **Capacitor dielectric** | C0G/NP0 for every capacitor in the **signal path** (coupling C56, sense-input coupling, AD8302 coupling, filter). X7R is acceptable for supply bypass |

### 8.1 AC coupling capacitors in the signal path

> [!critical] Capacitor dielectric
> Signal-path capacitors must be **C0G/NP0**. X7R loses 30–50 % of its capacitance under DC bias and drifts with temperature, producing distortion and gain error at MHz. A 10 nF C0G coupling capacitor is 5.3 Ω at 3 MHz (negligible against a 50–200 Ω tissue); 0.1 µF C0G in 0603 is hard to source, so prefer 10 nF where the corner frequency allows.

---
## 9. Block 4: VCCS (Voltage-Controlled Current Source)

### 9.1 Why a current source (not a voltage source)?

- With a fixed `I_inject`, the tissue voltage is directly proportional to Z.
- Current limiting is straightforward, which helps patient safety.
- A voltage source would need the (variable) electrode impedance to know the current.

### 9.2 Required VCCS specifications (MAMS)

| Parameter | Target |
|---|---|
| Output current amplitude | 100 µA – 1 mA, design point 500 µA peak (353.6 µA rms) |
| Frequency range | up to 3 MHz (and the sweep band) |
| Output impedance | as high as practical at 3 MHz (target > 1 MΩ) |
| Amplitude error vs load (50 Ω – 5 kΩ) | < 1 % |
| Common-mode voltage on load | minimised |
| Compliance | enough for max load × max current on **±5VA** |

### 9.3 Topology comparison (theory)

| Topology | Strength | Weakness at 3 MHz |
|---|---|---|
| Basic / enhanced Howland | one op-amp, simple | output impedance collapses above ~100 kHz; needs resistor matching ≪ 0.1 % |
| Mirrored enhanced Howland | symmetric, no common-mode load current | same bandwidth limit |
| Adaptive Howland (Nwokoye 2024, project file) | < 1 % error up to 3 MHz at 100 µA and 1 mA via an AGC loop | more parts, one more loop to stabilise |
| **AD8130 + AD8066 bipolar source (MAMS)** | wide bandwidth, load voltage bootstrapped back to the AD8130 reference input to keep Z_out high; the topology the advisor chose (EDN-style bipolar current source; same part family as Vela/Kassanos 2020) | needs careful layout; headroom on ±5VA |

### 9.4 MAMS VCCS as drawn in `vccs_load.kicad_sch`

```
VIN_FILTERED ──► U4 AD8130 ──► U7 AD8066 (output stage) ──► R40 2 kΩ ──► C56 47 nF ──► R44 100 Ω ──► J8 CURRENT_PUMP_1
                    ▲  FB_VCCS taken inside the loop (after R40)                                           │ tissue
                    └── REF bootstrapped from the load voltage (AD8066 channel)                            │
                                                              J2 CURRENT_PUMP_2 ◄── R30 47 Ω ◄── return buffer ◄┘
```

| Component | Value | Role |
|---|---|---|
| R40 | 2 kΩ | sets I = V_in / R40 (Gm = 500 µS) ✅ |
| R42 | 10 kΩ | feedback network resistor in the loop (🟠 confirm exact role on the sheet) |
| R29 | 0 Ω | link option in the feedback path |
| C56 | 47 nF, 0805 | DC-blocking capacitor in the patient path |
| R44 / R30 | 100 Ω / 47 Ω | series isolation / fault-current limiting, one per electrode |
| R28, R31, R33 | 10 kΩ to +5VA | PD pull-ups of the AD8130s |
| Supplies | ±5VA | the only analog rails Board 1 provides |

Key principles:

- The AD8130 senses the voltage across R40 and corrects until `I_out = V_in / R40`.
- The feedback point is taken **inside** the loop, between R40 and C56, so the loop regulates *current*, not voltage.
- C56 blocks DC for the whole current loop (one series capacitor is enough for DC); R44/R30 limit fault current.
- Required: C56 **C0G/NP0**, rated ≥ 50 V, and **no DC path around it** 🟠 verify rating and dielectric of the fitted part.

### 9.5 Compliance check (±5VA)

```
V_in = 1 V peak  →  I_out = 1 V / 2 kΩ = 500 µA peak (353.6 µA rms)  ✅ design point
V_needed = 500 µA × (R40 2000 + R44 100 + R30 47 + Z_tissue 157) ≈ 1.15 V peak
```

Headroom against ±5 V rails is large on paper (AD8066 output swing at ±5 V: read the datasheet 🟠). History to keep in mind: an early ±5 V simulation clipped the negative peak (−426 µA vs +496 µA), which was the reason a separate ±12 V VCCS rail was once proposed. The latest LTSpice run reports **≈ 352 µA rms (target 354 µA), error < 1 %** with the isolation resistors in place ✅. Board 1 has no ±12 V rail, so confirm the headroom on the bench for loads of 50 Ω – 5 kΩ 🟠.

### 9.6 Parasitics and why the measurement is still ratiometric

A parasitic capacitance across the 2 kΩ sense resistor reduces it: for C_p = 2 pF, X_c(3 MHz) = 26.5 kΩ → |Z| = 1.994 kΩ (−0.3 %), phase −4.3°; for 5 pF, X_c = 10.6 kΩ → |Z| = 1.965 kΩ (−1.7 %), phase −10.7°. (At the old 10 kΩ value the same capacitance would have been far worse, which is why 2 kΩ is used.) Because |Z| and θ come from the **measured** V and I (Sections 11–13), a small amplitude error in the injected current does not corrupt the result; what must stay stable is the output impedance (current vs load) and the noise.

### 9.7 Common-mode voltage minimisation

For a tetrapolar measurement the common-mode voltage at the sense electrodes should be small. In MAMS this relies on the bipolar (return-driven) VCCS, AC coupling (C56), R44/R30, and symmetric layout; a driven-right-leg style CM feedback is not implemented.

### 9.8 Safety link

353.6 µA rms against the 10 mA rms patient-current ceiling above 100 kHz is **3.5 %** (v1.0 quoted 1.18 % against a 30 mA figure that is not used anywhere else). See SystemOverview §4. Single-fault analysis (e.g. C56 shorted → DC from the op-amp stage reaches the electrode) is still open 🟠.

---

## 10. Block 5: Tetrapolar electrodes

### 10.1 Electrode types

| Type | Pros | Cons | Use case |
|---|---|---|---|
| Ag/AgCl gel | Low contact Z, biocompatible | Single-use, dries out | Clinical trials |
| Stainless steel (rigid array) | Reusable, fixed spacing | Higher contact Z, needs gel | Handheld probe |
| Gold-plated (rigid) | Low Z, reusable | Expensive | Premium handheld |
| Microneedle array | Penetrates stratum corneum, low Z | Fragile, biocompatibility unclear | Research |

For the MAMS handheld probe a **rigid stainless-steel or gold-plated array** with conductive paste is standard.

### 10.2 Connectors on Board 2

| Connector | Net | Role |
|---|---|---|
| J8 | CURRENT_PUMP_1 | outer electrode 1 (inject) |
| J2 | CURRENT_PUMP_2 | outer electrode 2 (return) |
| J3 | VOLTAGE_MEASUREMENT_1 (+IN_A_LOAD) | inner electrode (HP) |
| J4 | VOLTAGE_MEASUREMENT_2 (−IN_B_LOAD) | inner electrode (LP) |

🟠 J3/J4 go straight to FET inputs: add series protection resistors / ESD protection if not yet present (open review point).

### 10.3 Spacing for human limbs

From project literature (Sanchez 2016, Briko 2024):

| Application | Inter-electrode distance |
|---|---|
| Forearm muscles (small) | 7 mm between adjacent electrodes |
| Biceps, triceps | 1.5–3 cm |
| Quadriceps, calf | 3–7 cm |
| Whole-segment BIA | 50–100 cm |

For the MAMS handheld probe on localised muscles: **7 mm to 3 cm**.

### 10.4 Skin preparation

1. Clean skin with alcohol.
2. Optionally exfoliate lightly.
3. Apply electrode paste/gel.
4. Apply consistent probe pressure (Briko 2024 used force sensors).

### 10.5 Cable parasitic capacitance

At 3 MHz every pF matters: 100 pF/m coax → 30 pF for 30 cm → |X_c| = 1/(2π·3e6·30e-12) = **1.77 kΩ**, comparable to tissue Z.

Mitigation: driven shield (active guard), cables as short as possible (< 10 cm), or put the amplifier in the probe head.

---

## 11. Block 6: Voltage sense path

### 11.1 Purpose

Measure the voltage between HP and LP with **very high input impedance**, so almost no current flows in the sense electrodes and contact impedance does not enter the result.

### 11.2 Chain (as simulated and drawn)

```
HP (J3) ─► C0G coupling ─► U5 AD8066 ch A (unity, 1 pF feedback) ─┐
                                                                    ├─► U8 AD8130 (G = 1) ─► V_TISSUE_RAW
LP (J4) ─► C0G coupling ─► U5 AD8066 ch B (unity, 1 pF feedback) ─┘
```

- The AD8066 (JFET input, I_b in the pA range) is why the buffer does not load the electrodes; BJT-input parts would turn nA bias currents into large offsets over the high-impedance path.
- The 1 pF feedback capacitors on the U5 buffers are an **advisor design choice** (intentional, not an error).
- DC bias return: 10 MΩ from each non-inverting input to AGND (without it the output saturates); coupling capacitors C0G (10 nF suggested, 5.3 Ω at 3 MHz) 🟠 confirm fitted values.
- U8 is a unity-gain difference stage; the common-mode rejection of the AD8130 at 3 MHz must be read from the datasheet 🟠 (the CMRR figures quoted in v1.0 were not re-verified).

### 11.3 Signal level

At I = 352 µA rms (G = 1 everywhere):

| Z_tissue | V_TISSUE_RAW |
|---|---|
| 50 Ω | 17.6 mV rms |
| 156.5 Ω (simulated load) | ≈ 50.8 mV rms |
| 200 Ω | 70.4 mV rms |

This is exactly why the 750 Ω + 49.9 Ω ÷16 attenuator copied from Yang 2006 was **removed**: it would put 1–4 mV rms on INPA (−47 … −34 dBm), too close to the noise floor.

### 11.4 Known simulation quirks

- 180° phase inversion between V and I paths in LTSpice (swap U8 or U6 inputs, or correct in firmware).
- VSENSE_BUFFER (AD8066) latched to a rail in the DC operating point; see Section 8.
- Load model must be a Cole-type RC network (e.g. 150 Ω ∥ 5–10 nF), not a plain resistor, otherwise the phase result is meaningless.

---

## 12. Block 7: Current sense path

### 12.1 Method

```
VCCS return ─► R_Curr_Sense = 100 Ω (thin film, 0.1 %) ─► ... ─► U6 AD8130 (G = 1) ─► I_SENSE_RAW
```

Voltage across the shunt = I × 100 Ω. At 352 µA rms that is **35.2 mV rms** → I_SENSE_RAW ≈ 35 mV rms (LTSpice: G_ISENSE = 1.003–1.005 ✅).

The shunt's designator must be confirmed in `vccs_load.kicad_sch` 🟠 (two 100 Ω parts exist on the sheet: the shunt and R44, the electrode isolation resistor).

The other method (reading the voltage across the VCCS R40) is **not** used: R40 carries ≈ 0.7 V rms, far above the AD8302 limit, and mixes in command noise.

### 12.2 R_sense requirements

- Non-inductive thin-film SMD (no wire-wound), tolerance 0.1 % or better.
- Power: (353.6 µA)² × 100 Ω = **12.5 µW** (negligible).
- SRF must be well above 3 MHz (> 30 MHz).
- Add test points across it for bench checks.

---
## 13. Block 8: Gain/phase detector (AD8302)

### 13.1 What it does

The AD8302 takes two RF inputs (INPA, INPB) and outputs two DC voltages:

- **VMAG** — proportional to the gain ratio 20·log₁₀(A/B) in dB.
- **VPHS** — proportional to the phase difference |θ| between the inputs (0–180°).

Both are referenced to VREF = 1.8 V (an **output** of the chip, not an input). Datasheet Rev. B; slopes and ranges below must be re-checked in the datasheet if exact accuracy is needed.

### 13.2 Pin map (KiCad `gain_phase_detect.kicad_sch` matches the datasheet)

| Pin | Name | Connection in MAMS |
|---|---|---|
| 1 | COMM | AGND |
| 2 | INPA | V-sense path (after U10 ch A, coupling C60 0.1 µF C0G, 52.3 Ω shunt R38) |
| 3 | OFSA | 0.1 µF to AGND (input HP corner ≈ 20 kHz, per datasheet equation) |
| 4 | VPOS | +5VA (range 2.7–5.5 V), 0.1 µF + 10 µF |
| 5 | OFSB | 0.1 µF to AGND |
| 6 | INPB | I-sense path (after U10 ch B, coupling C63 0.1 µF C0G, 52.3 Ω shunt R39) |
| 7 | COMM | AGND |
| 8 | PFLT | 10 nF to AGND (phase filter) |
| 9 | VPHS | phase out → J5-21 |
| 10 | PSET | strapped to VPHS (pin 9) for 10 mV/° output |
| 11 | VREF | 0.1 µF to AGND (1.8 V output) |
| 12 | MSET | strapped to VMAG (pin 13) for 30 mV/dB output |
| 13 | VMAG | gain out → J5-25 |
| 14 | MFLT | 10 nF to AGND (magnitude filter) |

> [!warning] Old pin table is wrong
> v1.0 listed pins 8–14 in the wrong order and used 1 nF for MFLT/PFLT, which would move the output-filter corner up by 10×. Use the table above. Strap MSET–VMAG and PSET–VPHS with the shortest possible traces.

### 13.3 Input signal levels

| Parameter | Value |
|---|---|
| Valid input range | −60 dBm to 0 dBm referenced to 50 Ω (≈ −73 to −13 dBV) |
| Inputs | **must be AC-coupled** (internal DC bias) |
| Input 17–70 mV rms (INPA) | −22 … −10 dBm-equivalent into the 52.3 Ω shunt — inside range ✅ |
| Input ≈ 35 mV rms (INPB) | ≈ −16 dBm-equivalent ✅ |

The 52.3 Ω shunt resistors establish the 50 Ω-referenced input level; the 0.1 µF C0G coupling gives a corner of 1/(2π × 52.3 × 0.1 µF) ≈ 30 kHz, flat at 3 MHz.

### 13.4 Transfer equations

```
VMAG = 900 mV + 30 mV/dB × 20·log10(A/B)        (center 900 mV at 0 dB; range 0.03 – 1.8 V → ±30 dB)
VPHS = 900 mV − 10 mV/° × (|θ| − 90°)            (1.8 V at 0°, 0.9 V at 90°, 0.03 V at 180°)
→  |θ| = 90° + (900 mV − VPHS) / 10 mV/°
```

Datasheet endpoints (1.8 V at 0°, 0.03 V at 180°) give a slope slightly different from the nominal 10 mV/°, so use calibration at the ends. v1.0 firmware pseudo-code had the sign of the (VPHS − 900 mV) term reversed; the form above follows the datasheet. Typical slopes are quoted as ≈ 30 mV/dB and −10 mV/° ✅ (the datasheet gives min/max spreads — keep calibration in firmware).

**AD8302 gives |θ| only (no sign).** For a capacitive tissue load the sign is known to be negative (current leads / voltage lags) — acceptable; document it in the firmware.

### 13.5 From the AD8302 output to |Z| and phase

```
A = V_TISSUE_RAW (INPA),   B = I_SENSE_RAW (INPB)          (both G ≈ 1, section 15)
20·log10(A/B)  = (VMAG − 900 mV) / 30 mV/dB
|Z_tissue|     = (V_tissue / I) = 10^(gain_dB/20) × R_shunt / (G_V / G_I)      (R_shunt = 100 Ω)
```

Because INPB carries I × 100 Ω, the 0 dB point (VMAG = 900 mV) corresponds to Z_tissue = 100 Ω; a 156.5 Ω load gives 3.9 dB → VMAG ≈ 1.02 V (LTSpice: 3.81 dB, ≈ 1.014 V ✅).

| Z_tissue | A/B | Ratio (dB) | VMAG |
|---|---|---|---|
| 50 Ω | 0.5 | −6.0 | 0.72 V |
| 100 Ω | 1 | 0 | 0.90 V |
| 156.5 Ω | 1.565 | +3.9 | 1.02 V |
| 200 Ω | 2 | +6.0 | 1.08 V |

### 13.6 Known weaknesses / limits

- The outputs are filtered DC (MFLT/PFLT 10 nF ⇒ ms-scale settling), fine for a static measurement, not for fast transients.
- Accuracy depends on the detector's slope spread (use calibration, Section 16) and on VPOS noise: VPOS = +5VA comes from ADP7142 behind a ferrite+RC filter; ADP5070 ripple at 1.2 MHz is the thing to look for on VMAG/VPHS 🟠.
- Phase measurement is non-linear near 0° and 180° — keep the expected phase well inside (tissue ≈ 5–40°).

---

## 14. Block 9: ADC (ADS1115) and firmware math

### 14.1 Architecture decision

The final design uses an **external ADS1115** (16-bit ΔΣ, I²C) on Board 1, read by the ESP32-S3. Reasons: the ESP32-S3 internal SAR ADC is not accurate enough (INL on the order of ±8 LSB of a 12-bit scale ≈ ±0.57° / ±0.19 dB on the AD8302 outputs 🟠 re-derive when needed), and the AD8302 outputs are slow DC levels so conversion speed does not matter. The previously planned SPI SAR ADCs (ADS8881/ADS8688) and the STM32F411 are **not** in the design.

| Item | Value |
|---|---|
| Chip / address | ADS1115, I²C 0x48 (ADDR → GND) |
| AIN0 | VMAG, through R28 1 kΩ + C42 10 nF C0G |
| AIN1 | VPHS, through R29 1 kΩ + C43 10 nF |
| AIN2 | VBAT_SNS = VIN_PROT × 150/754 (R30 604 kΩ / R31 150 kΩ) |
| AIN3 | GND |
| Interface | SDA = IO17, SCL = IO18, 4.7 kΩ pull-ups; ALERT/RDY = IO21 |
| Fallback | R32 / R33 (0 Ω, DNP) route VMAG → IO1 and VPHS → IO2 (internal ADC) for bring-up |
| Supply | +3V3_MCU |

### 14.2 Resolution

With PGA ±2.048 V: LSB = 2.048 V / 2^15 = **62.5 µV** →

```
phase :  62.5 µV / 10 mV/° = 0.00625° per LSB
gain  :  62.5 µV / 30 mV/dB = 0.0021 dB per LSB
```

The AD8302 slope and noise, not the ADC, limit accuracy. Speed: up to 860 SPS; at 128 SPS each conversion takes ≈ 7.8 ms — use averaging of N samples (e.g. N = 16–64) per frequency point. The R–C filter (1 kΩ + 10 nF, fc ≈ 16 kHz) also prevents ΔΣ aliasing of detector ripple.

### 14.3 Firmware flow (single frequency point)

1. Write FTW (AD9834) with MCLK = 48 MHz, wait for settling (≥ several ms, tied to MFLT/PFLT).
2. Read ADS1115 AIN0/AIN1 averaged.
3. Apply calibration (TRC, Section 16): VMAG → gain_dB → |Z|; VPHS → |θ|.
4. Derive `R = |Z| cos θ`, `X = −|Z| sin θ` (capacitive sign assumed).
5. Report; repeat for the next sweep frequency (skip spur-prone frequencies, Section 5.3).

```c
// Pseudo-code (AD8302 datasheet relations; calibrate before trusting)
float vmag = ads_read_mV(AIN0);      // mV
float vphs = ads_read_mV(AIN1);      // mV
float gain_dB   = (vmag - 900.0f) / 30.0f;                // 20*log10(A/B)
float theta_deg = 90.0f + (900.0f - vphs) / 10.0f;        // |theta|, 0..180
float Z = R_SHUNT * powf(10.0f, gain_dB/20.0f);           // ohm, G_V = G_I assumed
float R = Z * cosf(theta_deg * DEG2RAD);
float X = -Z * sinf(theta_deg * DEG2RAD);                 // capacitive
```

Trusted source for the equations: Analog Devices AD8302 datasheet (Rev. B), "Theory of operation", Equations 1–6.

### 14.4 Future upgrade (optional)

ADC + FFT / quadrature demodulation (coherent sampling) gives signed phase and harmonic rejection. Not planned for the first prototype.

---

## 15. Signal chain budget — numerical trace

All values are rms unless stated; the LTSpice figures are what has been **validated**; the upstream stages are **targets that still have to be confirmed**.

| Node | Value | Status |
|---|---|---|
| DDS differential output | 1.25 V p-p (0.625 V peak) before U2 | calculated (5.4) 🟠 |
| After U2 / U3 (G=2) / LPF | must equal 1.0 V peak at VIN_FILTERED | target, unverified 🟠 |
| VCCS command | 1.0 V peak (707 mV rms) | design point |
| Injected current | 500 µA peak = **352–354 µA rms** | LTSpice ✅ (< 1 % error) |
| Z_tissue (sim load) | 156.5 Ω | LTSpice ✅ |
| V_TISSUE_RAW (INPA) | ≈ 50.75 mV rms (G_VSENSE_DIFF = 1.008; consistent with I ≈ 324 µA rms in that run: 324 µA × 156.5 Ω) | LTSpice ✅ |
| I_SENSE_RAW (INPB) | ≈ 32.7 mV rms (= 324 µA × 100 Ω × ≈1.0; at the full 352 µA it scales to ≈ 35.3 mV) | LTSpice ✅ |
| Ratio | 3.81 dB | LTSpice ✅ |
| VMAG | ≈ 1.014 V (estimated from 3.81 dB) | calculated |
| ADS1115 reading | 16-bit code, LSB 62.5 µV | — |

> [!note] What was removed
> The old budget with "G = 10 on V-sense, G = 5 on I-sense, 50 mV rms at the detector" is gone: the validated chain is unity gain (G ≈ 1.00 for VSENSE_DIFF, ISENSE_DIFF and DET_BUFFER), with 17–70 mV rms detector input levels for Z = 50–200 Ω. A 05/06 review suggested G = 2 (R_F = R_G = 1 kΩ) on U8/U6; LTSpice uses G = 1. **KiCad must match the simulation** — confirm the feedback networks of U6/U8 on the sheet 🟠.

---

## 16. Calibration

### 16.1 Why calibrate

Component tolerance, AD8302 slope spread, channel gain mismatch and parasitics add systematic error. Calibrating with known loads removes most of it.

### 16.2 Three-Reference Calibration (TRC) — chosen method

Use three known RC loads (not just resistors) spanning the expected Z/θ range; in firmware map measured (VMAG, VPHS) → true (|Z|, θ) with **quadratic Lagrange interpolation** on each channel. Calibration data is stored per frequency point (or per sweep) in flash.

| Reference | Suggested value | Purpose |
|---|---|---|
| Ref 1 | 50 Ω ∥ small C (≈ 1 nF) | low end |
| Ref 2 | 150 Ω ∥ 5–10 nF | mid, ≈ the simulated Cole load |
| Ref 3 | 300–500 Ω ∥ 10 nF | high end |

Use C0G caps, 0.1 % resistors; measure each reference with an LCR meter / VNA first 🟠.

### 16.3 Verification before any human test

1. Short/open/known-resistor check at DC-free conditions with the pump outputs on a dummy load.
2. Verify I_inj with a scope across a precision 1 kΩ (target 353.6 µA rms).
3. Check phase accuracy against calibrated RC pairs at 3 MHz and across the sweep.
4. Repeatability: ≥ 20 readings, σ target to be defined with the supervisor.
5. Safety checks: measure DC current through the electrode path (must be ≈ 0 µA with C56 in place) and patient-leakage test **before** any human use; USB must be disconnected (Section 18).

---

## 17. Layout & PCB practices for 3 MHz

Board 2 is a 4-layer board (stack-up planned: signal / GND / power / signal).

| Topic | Rule |
|---|---|
| **Ground** | Single solid GND plane on Board 2. A 0 Ω `R_GND_BRIDGE` is used as the star/bridge point between the analog and digital GND regions; keep high-current return paths of digital signals away from the V-sense inputs |
| **Decoupling** | 100 nF C0G/X7R ≤ 2 mm from each IC supply pin, 10 µF bulk close by; ferrite/RC filters only where the schematic has them |
| **AD8302** | VMAG–MSET and VPHS–PSET straps as short as possible; OFSA/OFSB caps at the pins |
| **VCCS loop** | R40, feedback node and AD8130/AD8066 outputs short; no ground cut under the loop; keep it away from the V-sense inputs |
| **V-sense inputs** | FET inputs are high impedance — guard ring or ground pour around J3/J4 traces, keep < 1 cm before the AD8066, no vias on the sensitive nodes if avoidable |
| **Digital vs analog** | SPI to the AD9834 comes through 33 Ω series resistors from Board 1; route over solid GND; keep SCLK away from INPA/INPB |
| **J5** | 2-mm 2×14 board-to-board connector: signals separated by GND pins as in the pinout; don't relocate pins without updating Board 1 |
| **Test points** | DDS output, after U2, after U3, LPF output (VIN_FILTERED), VCCS input/output, shunt, V_TISSUE_RAW, I_SENSE_RAW, INPA, INPB, VMAG, VPHS, VREF, and each rail (+5VA, −5VA, +3.3V, +3.3AV) |

---

## 18. Common pitfalls & risks

| # | Pitfall | Result | Status |
|---|---|---|---|
| 1 | Setting MCLK = 75 MHz on an AD9834BRUZ | exceeds the 50 MHz rating | ✅ fixed: 48 MHz XO |
| 2 | Firmware FTW computed with the wrong MCLK | wrong frequency (1.92 MHz instead of 3 MHz) | use 0x1000000 for 3 MHz @ 48 MHz |
| 3 | AD8130 PD pulled to +3.3 V on U2 | may not enable/disable reliably (VIH ≈ +VS − 1.5 V) | 🟠 check schematic, tie to +5VA |
| 4 | AD8130 gain assumption (G = 2 vs R_F/R_G = 1 kΩ/499 Ω ⇒ ≈ 3) | wrong amplitude into the VCCS | 🟠 confirm |
| 5 | Wrong AD8302 pins / 1 nF filter caps | wrong strapping, wrong bandwidth | ✅ fixed in this doc |
| 6 | VPHS equation sign wrong | phase reported mirrored | ✅ fixed in this doc |
| 7 | X7R in signal path | distortion, gain drift | use C0G only |
| 8 | Floating AD8066 channel / floating PD | oscillation, random state | tie off as in Section 8 |
| 9 | 3 MHz tone near ADP5070 1.2 MHz / 2.4 MHz harmonics | spurs into VMAG/VPHS | avoid ±20 kHz; check on bench |
| 10 | ±5VA headroom for VCCS with a low-impedance load | clipped peaks (seen in an early sim) | 🟠 bench check |
| 11 | ADP7182 PSRR is only ≈ 32 dB at 1 MHz | ripple on −5VA | 🟠 measure; local RC/ferrite filter |
| 12 | LTSpice phase inverted 180° | wrong sign interpretation | handle by swapping inputs or firmware |
| 13 | Testing on a human while Board 1 is on USB | **no patient isolation** | 🔴 forbidden |

---

## 19. Related documents

- [[SystemOverview]] — project architecture, safety, MCU/ADC, power
- [[ModuleNIRS]] — near-infrared module
- [[ModuleUltrasound]] — ultrasound module
- Board 1 (PSU + MCU): `MAMS_Board1_Schematic_Rev0.4.md`, `PSU_Rev0.5_delta.md`, artifact "MAMS Board 1 PSU Rev 0.5"
- KiCad EIM Rev 1.0: `EIM_Module.pdf` (dump of the schematic), `EIM_Module.kicad_sch` + sheets
- Datasheets: `AD9834.pdf`, `ad8014.pdf`, `AD8129_8130.pdf`, `ad8065_8066.pdf`, `AD8302.pdf`, `ADP5070.pdf`, `ADP7142.pdf`, `ADP7182.pdf`
- Reference papers (project files): Yang 2006 (portable BIS), Nwokoye 2024 (3 MHz adaptive Howland), Sanchez 2016 / Briko 2024 (electrode spacing & EIM), "Design of Current Sources for Load Common Mode Optimization", "Comparison of Front-End Amplifiers for Tetrapolar Bioimpedance"
