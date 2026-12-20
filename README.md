# MAMS: Muscular Atrophy Measurement System

**Multi-modal Assessment of Muscle Status.** A portable, non-invasive device for assessing skeletal-muscle condition (atrophy, fibrosis, stiffness, neuromuscular disease progression) by combining three sensing modalities. The EIM (bioimpedance) module is the active development focus.

![MAMS system overview](images/01_system_overview.svg)

> **Status: research prototype (Master's thesis hardware).** Not a certified medical device. No clinical-validity claim is made without validated data. Human-subject measurement requires current limiting, isolation, safety review and supervisor approval (see [Safety](#safety-and-limitations)).

**Contents:** [Goal](#1-goal) · [Targets](#2-design-targets) · [How EIM works](#3-how-eim-works) · [Architecture](#4-system-architecture) · [Hardware](#5-hardware-two-stacked-boards) · [Design decisions](#6-key-design-decisions) · [Status](#7-status-and-roadmap) · [Bring-up](#8-bench-bring-up-checklist) · [Safety](#safety-and-limitations) · [Repo layout](#9-suggested-repository-layout) · [References](#10-references)

---

## 1. Goal

Skeletal muscle changes with disease, ageing and disuse. Today, assessing it usually means imaging (MRI, ultrasound), biopsy or a clinical exam. MAMS aims at a **handheld, low-cost, repeatable** alternative that reports several complementary muscle parameters in one sitting.

| Modality | What it senses | Muscle information it gives | Status |
|---|---|---|---|
| **EIM**, Electrical Impedance Myography | Tissue impedance, tetrapolar, kHz to MHz | \|Z\|, phase θ, resistance R, reactance X; cell-membrane integrity, fibrosis, anisotropy | Hardware designed, in verification |
| **NIRS**, Near-Infrared Spectroscopy | Light absorption in tissue | Muscle oxygenation (SmO₂), tissue composition | Planned |
| **Ultrasound (A-mode)** | Echo timing | Muscle thickness, structure | Planned |

**Thesis objective:** build a functional EIM prototype, validate it by LTspice simulation and bench measurement on known loads, then extend the platform to NIRS and ultrasound.

---

## 2. Design targets

| Parameter | Target | Basis / status |
|---|---|---|
| Measurement method | Tetrapolar EIM, `Z = V / I` | Baseline architecture |
| Frequency range | Up to about **3 MHz**; single point or multi-frequency sweep (advisor allows sweep) | DDS MCLK 48 MHz gives a step of 48 MHz / 2²⁸ ≈ **0.18 Hz** (28-bit accumulator, AD9834 datasheet) |
| Injected current | about **354 µA rms** | LTspice: **352 µA rms**, error under 1 % (verified) |
| Current-sense gain (I-sense) | 1.00 | LTspice: **G = 1.003** (verified) |
| Outputs | \|Z\|, \|θ\| (R, X derived) | AD8302 → VMAG / VPHS |
| Phase resolution of the ADC chain | about 0.006° per LSB | ADS1115: 62.5 µV/LSB at ±2.048 V, and AD8302 phase slope about 10 mV/° |
| Expected tissue phase | about 5° to 20°, capacitive | Design assumption (AD8302 reports \|θ\| only, which is enough while tissue stays capacitive) |
| Calibration | 3-reference calibration (TRC) on known RC loads | Firmware, to be implemented |
| Power | 3S Li-ion (9.0 to 12.6 V), portable | Board 1 designed |
| Connectivity | Wi-Fi / BLE through ESP32-S3 | Wi-Fi used only after the measurement |

---

## 3. How EIM works

A weak high-frequency AC current is injected through the **outer** electrodes; the **inner** pair senses the resulting voltage. Because the sense pair carries almost no current, electrode–skin contact impedance largely drops out. Muscle membranes behave like capacitors, so **phase and reactance** carry structural information that a plain resistance would miss.

![Tetrapolar EIM principle](images/03_tetrapolar_eim_principle.svg)

At MHz frequencies the result is very sensitive to layout, cables, connectors, parasitics, electrode placement and fibre orientation. An LTspice result alone is not enough; **bench calibration on known loads is mandatory.**

---

## 4. System architecture

The baseline signal chain is a DDS source, anti-imaging filter, buffer, voltage-controlled current source (VCCS), tetrapolar electrodes, differential sensing, gain/phase detection, ADC and MCU.

![EIM signal chain](images/02_eim_signal_chain.svg)

| Block | Part(s) | Role |
|---|---|---|
| DDS | AD9834, 48 MHz oscillator | Sine source, SPI-controlled frequency |
| Diff → single-ended | AD8130 | Converts DDS current outputs to a voltage |
| Buffer | AD8014 | Drives the filter |
| Anti-imaging LPF | 7th-order elliptic, 4.5 MHz cutoff | Removes DDS images and DAC artefacts (cutoff sits above the signal band on purpose) |
| VCCS | AD8130 + AD8066, bipolar | Constant current into electrodes plus tissue |
| V-sense | AD8066 buffers, AD8130 | High-impedance differential voltage sensing |
| I-sense | Shunt resistor, AD8130 | Measures the injected current |
| Detector | AD8302 | Gain ratio and phase difference between V and I |
| ADC / MCU | ADS1115 (I²C) + ESP32-S3-WROOM-1 | Digitise VMAG / VPHS, calibrate, communicate |

---

## 5. Hardware: two stacked boards

![Hardware stack and power tree](images/04_hardware_stack_power_tree.svg)

| Board | Content | State |
|---|---|---|
| **Board 2: EIM module** | Full analog chain above | Schematic done, 4-layer PCB layout drawn (KiCad, JLCPCB rules); AGND/DGND joined at one star point |
| **Board 1: PSU + MCU** | 3S input protection, ADP2303 buck, ADP5070 ±6.5 V, low-noise LDOs, ESP32-S3, ADS1115, USB-C | Design documented (Rev 0.4 / 0.5), parts ordered; KiCad drawing and bring-up pending |
| **J5** | 28-pin, 2×14, 2.00 mm stacking connector | Pinout is defined by the EIM schematic (master) |

**Power tree summary** (Board 1, from the Rev 0.4 reference doc):

| Rail | Source | Feeds |
|---|---|---|
| 5V_SYS | ADP2303-5.0 buck, UVLO start about 8.5 V | All other regulators |
| +3V3_MCU | LDL1117S33R | ESP32-S3, ADS1115 |
| +3.3V | ADP7118-3.3 | AD9834 DVDD, oscillator |
| ±6.5 V raw → ±5 V | ADP5070 → LC filter → ADP7142 / ADP7182 | Analog chain (+5VA / −5VA) |
| +3.3AV | TPS7A2033 from +5VA | AD9834 AVDD |

The +5VA budget is estimated at about 139 mA of 200 mA. That is an estimate and **must be measured** on the built board.

---

## 6. Key design decisions

| Decision | Reason |
|---|---|
| AD9834 DDS, not AD5933 | AD5933 is too limited for the MHz-range target |
| ESP32-S3 + external ADS1115, not the internal ADC | Internal ADC INL (±8 LSB, about ±0.57° phase equivalent) is too coarse for 1° to 3° phase changes |
| AD8302 \|θ\| output now, ADC + FFT later | Simple and adequate while tissue is capacitive; FFT gives full complex Z as an upgrade path |
| ±6.5 V raw rails ahead of the LDOs | Keeps LDO headroom above about 1.2 V worst case, where datasheet PSRR holds |
| LC pre-filter on the switcher outputs | ADP7182 PSRR is only about 32 dB at 1 MHz |
| Avoid sweep points near the switching frequencies (1.2 MHz, 2.4 MHz, plus ADP2303 spurs) | Switcher spurs fall inside the measurement band; exclude about ±20 kHz around measured spurs |
| Tissue load modelled as a Cole-type RC network in simulation, not a plain resistor | A resistor hides the phase behaviour of the current source |
| Advisor-designed blocks (AD8065/66 voltage-sense buffers with 1 pF feedback capacitors) kept as designed | Intentional design choice |

---

## 7. Status and roadmap

![Status and roadmap](images/05_roadmap_status.svg)

**Open technical risks (verify, do not assume):**

- ADP5070 compensation values need bench tuning for the ±6.5 V operating points.
- Negative-rail headroom is tight because of ADP7182 PSRR at 1 MHz.
- AD8302 is characterised in the datasheet at RF frequencies; its phase slope and accuracy at the 1 to 3 MHz EIM band must be confirmed from the datasheet curves and on the bench.
- LTspice: the V-sense buffer (AD8066) needs initial conditions or a substitute model to converge. AD8302 has no LTspice model, so use `.meas` on the detector inputs.
- BOM: AD8066 quantity covers one board while AD8130 covers two; reconcile before any reorder.
- Startup sequencing between digital and analog rails needs review.

---

## 8. Bench bring-up checklist

Board 1 first, **with the EIM board unplugged**:

- [ ] Continuity check before first power: D7 orientation (cathode on SW2), L2 between INBK and SW1, FB2 divider returned to VREF (not GND)
- [ ] Continuity check on J5 pins 4 / 18 / 28 versus GND: no shorts, and the pin-1 marking matches on both boards
- [ ] First power from a lab supply at 12 V with a **200 mA current limit**, then raise gradually
- [ ] Verify rails, ripple and switching frequency at the test points (5V_SYS, ±6.5 V raw, ±5 V, +3.3 V rails)
- [ ] Load-step the ADP5070 and tune compensation
- [ ] Only then plug in Board 2; calibrate on known resistors and RC networks (open / short / load) before any tissue or subject
- [ ] Sweep, compare against LTspice, check for spurs near switcher frequencies

---

## Safety and limitations

- Research prototype only; not a medical device and not clinically validated.
- Before any human-subject measurement: current limiting, galvanic isolation, an IEC 60601-style safety review, and supervisor / lab approval. Typical research injection currents are weak (hundreds of µA up to about 1 mA), but check the applicable standard for your frequency and electrode configuration.
- Treat all component values here as design intent; datasheets remain the authority for exact specifications.

---

## 9. Suggested repository layout

*Adjust to the actual repository; this is a proposal.*

```
MAMS/
├── README.md
├── images/                 # figures used in this README
├── hardware/
│   ├── eim_board/          # KiCad project, Board 2
│   ├── psu_mcu_board/      # KiCad project, Board 1
│   └── bom/                # BOM_MAMS.xlsx, order lists
├── simulation/             # LTspice (.asc, models, .meas scripts)
├── firmware/               # ESP32-S3: DDS, ADS1115, TRC calibration
├── docs/                   # design references (Board 1 Rev 0.4 / 0.5, decisions)
└── literature/             # papers and datasheets
```

**Toolchain:** KiCad 9, LTspice, JLCPCB (4-layer), Digikey, Obsidian notes.

---

## 10. References

**Project literature** (titles as filed in the project folder)

- Electrical impedance myography at frequencies up to 2 MHz
- A 3 MHz low-error adaptive Howland current source for high-frequency bioimpedance applications
- Design of current sources for load common-mode optimization
- A comparison of front-end amplifiers for tetrapolar bioimpedance measurements
- A parallel impedance measurement system for EIT using AD9834
- Architecture and calibration of a multichannel electrical impedance myographer
- A handheld electrical impedance myography probe for the assessment of neuromuscular disease
- Design and preliminary evaluation of a portable device for the measurement of bioimpedance spectroscopy
- Guideline to electrode positioning for human EIM
- Near-infrared spectroscopy derived muscle oxygen saturation
- Vela / Kassanos (2020, IEEE TIM): primary VCCS topology reference; Analog Devices CN0304: elliptic LPF reference

**Datasheets:** AD9834, AD8129 / AD8130, AD8014, AD8065 / AD8066, AD8302, ADP2302 / ADP2303, ADP5070, ADP7142, ADP7182, ADP7118, TPS7A2033, LDL1117, ADS1115, ESP32-S3-WROOM-1.

---

**Author:** Khôi Võ, Master's thesis (Electronics, HCMUS). **Advisor:** _add name_. **License:** _add license_. **Thesis defense:** June 2027.
