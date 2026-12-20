# SystemOverview – Muscular Atrophy Measurement System (MAMS)

> **Project type:** Research prototype — portable, non-invasive, multi-parameter muscle assessment device.
> **Status (20-Dec-2026):** EIM module = KiCad schematic Rev 1.0 + 4-layer PCB drawn, LTSpice validation running. Board 1 (PSU + MCU) = Rev 0.4 netlist + Rev 0.5 power design on paper, **not yet in KiCad**. Final component order placed Sep 2026. NIRS and Ultrasound are TBD/planned.
> **⚠️ Disclaimer:** This is **not yet a certified medical device**. Any human-subject testing must follow IEC 60601-style safety review, current limiting, electrical isolation, and supervisor approval. **No human test while the device is connected to a PC/USB** (no patient isolation, see §4.5).

Status tags: ✅ confirmed (schematic / datasheet / simulation) · 🟠 to verify · 🔴 forbidden/wrong.

> [!note] What changed in v2.0
> v1.0 (2026-05-01) still described an undecided MCU (STM32F411 vs ESP32, hybrid, Ethernet/PoE, display), an external SPI ADC and a 75 MHz DDS clock. All of that is replaced: **ESP32-S3 is the sole MCU, ADC = ADS1115 over I²C, two-board stack (Board 1 ↔ Board 2) via J5, DDS clock 48 MHz**, and the power tree follows Rev 0.5. The safety section is also corrected (§3.1 / §4.3: the 30 mA figure is dropped, the ceiling is 10 mA rms).

---
## 1. Project Scope & Mission

MAMS is a handheld/portable device that combines three complementary sensing modalities to assess **skeletal muscle health**, **muscle atrophy**, **fibrosis/tissue integrity**, and **neuromuscular disease progression**.

The three modalities are designed to be **complementary**, each capturing a different physical aspect:

| Modality | Physical principle | What it measures |
|---|---|---|
| **EIM** (Electrical Impedance Myography) | AC current/voltage in tissue at MHz | Resistance R, Reactance X, Phase θ, |Z| → cell membrane integrity, anisotropy, fibrosis |
| **NIRS** (Near-Infrared Spectroscopy) | Optical absorption at 700–900 nm | Hemoglobin/deoxyhemoglobin → SmO₂ (muscle oxygen saturation), tissue composition |
| **Ultrasound** | Acoustic pulse-echo | Muscle thickness, cross-section, fat layer, structural geometry |

### Clinical rationale
- EIM phase angle and reactance correlate with muscle cell membrane integrity (decreases in ALS, DMD, sarcopenia)
- NIRS provides functional info on oxygen delivery/consumption (active vs atrophic muscle)
- Ultrasound gives geometric ground truth (skin-fat thickness affects EIM, must be corrected)

> [!important] Combined value
> Skin-fat thickness (from US) is needed to **normalize EIM readings** because subcutaneous fat thickness has been shown to significantly affect EIM parameters. NIRS and EIM together give both **structural** (membrane) and **functional** (perfusion) muscle information.

---
## 2. High-Level System Architecture

### 2.1 Current hardware (EIM-first)

```
 3S Li-ion pack 9–12.6 V ──► Board 1 : PSU + MCU                         Board 2 : EIM module
                              │  XT30 → PPTC → SS24 → ADP2303 buck       │  (KiCad Rev 1.0)
                              │  5V_SYS ─► LDL1117 → +3V3_MCU (ESP32-S3,  │  AD9834 → AD8130 → AD8014 → LPF
                              │            ADS1115)                       │  → VCCS → tetrapolar electrodes
                              │         ─► ADP7118 → +3.3V ───────────────┤  → V/I sense → AD8302
                              │         ─► ADP5070 → ADP7142 → +5VA ──────┤
                              │                   → ADP7182 → −5VA ───────┤     J5 : 28-pin 2×14, 2 mm,
                              │                   → TPS7A2033 → +3.3AV ───┤     boards stacked directly
                              │  ESP32-S3-WROOM-1-N8R2 ── SPI/GPIO ───────► AD9834 (7 control lines, 33 Ω)
                              │  ADS1115 (I²C 0x48) ◄── VMAG / VPHS ◄──────  AD8302 (J5-25 / J5-21)
                              │  USB-C (native USB D±, VBUS → 5V_SYS via diode)
                              └─► WiFi / BLE 5.0 ─► Server / Mobile app / PC
```

- Board 1 is the only place with a battery input, MCU and ADC; Board 2 is a pure analog/DDS board.
- Ethernet, PoE and display are **not** in the design (the ESP32-S3 has no Ethernet MAC; the earlier "Ethernet/PoE/Display" boxes are dropped).
- Future NIRS and Ultrasound modules would add further boards on the same ESP32-S3 (pins are still free: see §6.3).

### 2.2 Planned multi-modal architecture

```
        ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
        │ EIM (Board 2)│  │  NIRS (TBD)  │  │ Ultrasound   │
        │   active     │  │              │  │    (TBD)     │
        └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
               └─────────────────┼─────────────────┘
                     ┌───────────▼────────────┐
                     │ ESP32-S3 (Board 1)     │──► WiFi / BLE / USB
                     └────────────────────────┘
```

---
## 3. Target Specifications
### 3.1 EIM Module (confirmed targets)

| Parameter | Target | Source / rationale |
|---|---|---|
| Operating frequency | **3 MHz** design point; a multi-frequency sweep is acceptable to the advisor | β-dispersion region; deep cellular info |
| Injection current range | 100 µA – 1 mA | Medical safety; SNR optimization |
| **Design point** | **500 µA peak** (= 353.6 µA rms) at 3 MHz | Trade-off SNR vs safety margin |
| Current command (VCCS input) | 1.0 V peak across R40 = 2 kΩ | Gm = 500 µS ✅ |
| DDS (AD9834BRUZ) | MCLK **48 MHz** (BRUZ max 50 MHz), FTW 0x1000000 for 3 MHz | datasheet Rev. D ✅ |
| Tissue impedance range | ~50 Ω – 5 kΩ (simulated load 156.5 Ω) | Typical skin/muscle; localized measurement |
| Phase resolution | < 0.5° | AD8302 + ADS1115: 0.006°/LSB, accuracy limited by detector slope + calibration |
| Magnitude accuracy | < 1 % | needs three-reference calibration (§9) |
| Detector / ADC | AD8302 (VMAG, VPHS) → ADS1115 16-bit | §5 |
| Calibration | Three known RC loads (TRC) + open / short check | §9 |
| Electrode configuration | **Tetrapolar (4-electrode)** | Eliminates electrode-skin impedance error |

**Safety check (corrected):**
- Ceiling used in this project: **10 mA rms** patient leakage / auxiliary current at > 100 kHz (see table in §4.3).
- Design current 353.6 µA rms = **3.5 %** of 10 mA ✅. (The 1.18 % in v1.0 came from a 30 mA "f × 10 µA" figure that is **not** the ceiling used elsewhere in this document; the LTSpice report quoting 1.09 % used the same 30 mA.)
- 🟠 Re-check the exact clause and table of the edition of IEC 60601-1 actually applied before any formal claim.
- 🟠 The limit is a patient-current limit under **normal and single-fault** conditions; the single-fault analysis is not done yet (§4.4).

### 3.2 NIRS Module (TBD — proposed targets)

| Parameter | Proposed | Status |
|---|---|---|
| Wavelengths | 740 nm + 850 nm (min); 760/810/850 nm (better) | TBD |
| Geometry | Reflectance, source-detector distance 2–4 cm | TBD |
| Modulation frequency | 1–10 kHz (lock-in detection) | TBD |
| ADC resolution | ≥ 16-bit | TBD |
| Output | SmO₂ (%), HbO₂ trend, HHb trend | TBD |

### 3.3 Ultrasound Module (TBD — proposed targets)

| Parameter | Proposed | Status |
|---|---|---|
| Mode | A-mode (single-element) for thickness, or B-mode (linear array) for imaging | TBD |
| Frequency | 5–10 MHz (skin/fat/muscle layer resolution) | TBD |
| Transducer | Single-element 7.5 MHz (simple) or 64–128 element linear array (B-mode) | TBD |
| Pulse voltage | 50–200 V (high-voltage pulser) | TBD |
| Depth range | 0–5 cm (sufficient for limb muscles) | TBD |
| Output | Skin/fat thickness (mm), muscle thickness (mm), echogenicity index | TBD |
## 4. Medical Safety Standards

### 4.1 Primary applicable standard

**IEC 60601-1: Medical Electrical Equipment – Part 1: General Requirements for Basic Safety and Essential Performance**
- Defines patient leakage current, dielectric isolation, mechanical safety, software lifecycle (in conjunction with IEC 62304)
- **Type BF (Body Floating) classification** is the standard target for surface-electrode bioimpedance devices. Type BF requires patient circuit isolation from earth ground.

### 4.2 Relevant collateral & particular standards

| Standard | Topic | Relevance to MAMS |
|---|---|---|
| **IEC 60601-1** | General safety + essential performance | All modules (mandatory) |
| **IEC 60601-1-2** | EMC (electromagnetic compatibility) | All modules (3 MHz EIM is sensitive to EMI) |
| **IEC 60601-1-6** | Usability engineering | Handheld UX |
| **IEC 60601-2-40** | Electromyographs and evoked-response equipment | EIM (closest particular standard) |
| **IEC 60601-2-37** | Ultrasonic medical diagnostic and monitoring equipment | Ultrasound module |
| **IEC 62304** | Medical device software lifecycle | MCU firmware |
| **ISO 10993-1, -5, -10** | Biocompatibility (electrodes contact skin) | Electrodes (skin contact materials) |
| **ISO 14971** | Risk management | Whole device |
| **FCC Part 15 / CE radio** | Wireless emissions | BLE/WiFi |

### 4.3 Patient leakage current limits (IEC 60601-1, Type BF, Normal Condition)

| Frequency | Patient leakage (rms) | Patient auxiliary (rms) |
|---|---|---|
| DC – 1 kHz | 100 µA | 100 µA |
| 1 kHz – 100 kHz | f(kHz) × 100 µA, max 10 mA | f(kHz) × 100 µA, max 10 mA |
| > 100 kHz | 10 mA fixed | 10 mA fixed |

**For MAMS at 3 MHz:** The 10 mA rms ceiling applies. Design current (353.6 µA rms) is well below this.

### 4.4 Single-fault condition
The device must remain safe under single-fault conditions (e.g. one capacitor short, one op-amp output stuck). For VCCS, this typically means **AC-coupling to the patient electrodes** (DC-blocking capacitors on the current path) so a single op-amp DC failure cannot inject DC current into the body.

> [!warning] Implementation note
> The current MAMS VCCS design uses C_coupling = 47 nF in series with the current-injecting electrodes — this is the DC-blocking safety capacitor. Make sure this cap has high voltage rating (≥ 50 V) and **C0G/NP0** dielectric (not X7R), and that there is **no DC path bypassing it**.

### 4.5 Isolation status of the current hardware (read before any human test)

| Item | State |
|---|---|
| Patient isolation (Type BF / isolated supply + isolated data) | 🔴 **Not implemented** |
| GND of Board 1 and Board 2 | single shared GND, tied to USB-C GND |
| Battery operation, nothing connected | no connection to mains-referenced equipment → lower risk, still not certified |
| Connected to PC via USB | 🔴 **forbidden for human measurements** (earth/mains leakage path) |
| C56 (47 nF) DC block in the patient path | present (single capacitor); single-fault (C56 short) analysis open 🟠 |
| R44 100 Ω / R30 47 Ω in series with each current electrode | present; their value as a fault-current limiter is not analysed yet 🟠 |

**Rule:** until isolation, single-fault review and supervisor approval exist, MAMS is measured only on resistor/RC dummy loads and phantoms.

---

## 5. MCU and ADC (decided)

### 5.1 Decision: ESP32-S3 is the only MCU ✅

**ESP32-S3-WROOM-1-N8R2** (8 MB flash, 2 MB PSRAM, WiFi 802.11 b/g/n, BLE 5.0, native USB). The STM32F411 option, the "STM32 + ESP32 hybrid" and every Ethernet path from v1.0 are **dropped**.

| Reason | Detail |
|---|---|
| One chip for control + connectivity | EIM sweep + WiFi/BLE in one firmware, lower BOM |
| Analog-noise worry (WiFi RF) | handled by sequencing: WiFi and EIM acquisition do **not** run at the same time |
| Internal ADC quality | ESP32-S3 SAR ADC is noisy/non-linear → **not used** for measurements (only a bring-up fallback) |
| Ethernet | ESP32-S3 has no MAC; Ethernet is not a requirement of the design |

### 5.2 ADC: external ADS1115 ✅

| Item | Value |
|---|---|
| Part / bus | ADS1115, 16-bit ΔΣ, I²C 0x48, SDA IO17, SCL IO18 (4.7 kΩ pull-ups), ALERT/RDY IO21 |
| Channels | AIN0 = VMAG, AIN1 = VPHS, AIN2 = VBAT_SNS, AIN3 = GND |
| Resolution (±2.048 V) | 62.5 µV/LSB → 0.006° (phase), 0.002 dB (gain) |
| Speed | up to 860 SPS; AD8302 outputs are slow DC levels, so averaging is used |
| Input filter | 1 kΩ + 10 nF C0G on AIN0 and AIN1 |
| Fallback | R32/R33 = 0 Ω DNP → VMAG→IO1, VPHS→IO2 (internal ADC) for bring-up only |

The earlier candidates ADS8881, ADS8688 (SPI) and ADS131M04 are **not** used.

> [!note] Phase sign
> AD8302 returns |θ| only (0–180°). For capacitive tissue the sign is known (negative); IQ demodulation / ADC + FFT is the future path if a signed phase is needed.

---

## 6. Pin Assignment (ESP32-S3, Board 1 Rev 0.4)

### 6.1 EIM interface (Board 1 ↔ Board 2 via J5)

| Function | ESP32-S3 pin | Series R | J5 pin | Notes |
|---|---|---|---|---|
| AD9834 FSYNC | IO10 | 33 Ω | 13 | SPI-like (software or SPI peripheral) |
| AD9834 SDATA | IO11 | 33 Ω | 5 | |
| AD9834 SCLK | IO12 | 33 Ω | 9 | |
| AD9834 FSELECT | IO13 | 33 Ω | 10 | |
| AD9834 PSELECT | IO14 | 33 Ω | 8 | |
| AD9834 SLEEP | IO15 | 33 Ω | 12 | |
| AD9834 RESET | IO16 | 33 Ω | 14 | active HIGH |
| ADS1115 SDA / SCL | IO17 / IO18 | — | — | on Board 1 |
| ADS1115 ALERT/RDY | IO21 | — | — | |
| VMAG / VPHS | via ADS1115 AIN0 / AIN1 (J5-25 / J5-21) | 1 kΩ + 10 nF | | |
| EIM rail enable | IO38 (EIM_PWR_EN) → ADP5070 EN2 | R20 | — | switches ±5VA rails |
| ADP2303 PGOOD | IO39 (PG_5V) | — | — | |
| ADP5070 SYNC | IO40 | R17 (DNP) | — | optional sync |
| Fallback ADC | IO1 / IO2 | R32/R33 DNP | — | bring-up only |
| USB D− / D+ | IO19 / IO20 | — | — | native USB |
| UART0 | TXD0 / RXD0 | — | J3 header (DNP) | debug |
| Unused | IO3, IO45, IO46 (strapping pins) | — | — | leave as is |

### 6.2 J5 master pinout (from the EIM KiCad schematic)

| J5 pin | Net | Dir (Board 1 → 2) |
|---|---|---|
| 1 | +3.3AV | power |
| 2, 3, 6, 7, 11, 15–17, 19, 20, 22–24, 26, 27 | GND | return / shielding between signals |
| 4 | +3.3V | power |
| 5 | SDATA | → |
| 8 | PSELECT_uC | → |
| 9 | SCLK | → |
| 10 | FSELECT_uC | → |
| 12 | SLEEP_uC | → |
| 13 | FSYNC | → |
| 14 | RESET_uC | → |
| 18 | +5VA | power |
| 21 | VPHS | ← (AD8302 → ADS1115) |
| 25 | VMAG | ← (AD8302 → ADS1115) |
| 28 | −5VA | power |

### 6.3 NIRS module pin count (estimate)

| Block | Interface | Pins required |
|---|---|---|
| LED drivers (2× wavelengths) | PWM or DAC + enable | 4 |
| Photodiode → TIA → ADC | SPI to 16-bit ADC | 4 (shared SPI) |
| Sync/timing | Timer trigger | 1 |
| **NIRS total** | | **~6–8 pins** |

### 6.4 Ultrasound module pin count (estimate, A-mode single element)

| Block | Interface | Pins required |
|---|---|---|
| HV pulser trigger | PWM or GPIO | 2 |
| T/R switch control | GPIO | 1 |
| LNA + VGA control | I²C or GPIO | 2 |
| Fast ADC (≥ 40 MSPS) | LVDS or parallel + clock | 8–16 |
| **Ultrasound total** | | **~12–18 pins** (A-mode) |
| **B-mode (array)** | | **far more — typically requires AFE chip like AFE5808A** |

> [!note] Pins left on the ESP32-S3
> After the EIM, ADS1115, power-control and USB assignments, a limited number of free GPIOs remains for NIRS/Ultrasound. A fast ultrasound ADC (parallel/LVDS, ≥ 40 MSPS) will **not** fit on the same module; it needs its own board and a different interface (a new decision, not made yet).

---

## 7. Power Architecture Overview (Rev 0.5)

```
3S Li-ion 9–12.6 V ► J1 XT30 ► F1 PPTC 1.1 A ► D1 SS24 ► VIN_PROT (D2 SMBJ15A)
        │
        ▼
 U1 ADP2303-5.0 buck (700 kHz; UVLO R1 60.4k / R2 10k: start 8.52 V, stop 7.82 V)
        │  5V_SYS  (≈ 0.93–0.99 A max;  USB-C VBUS joins through D4 DFLS240)
        ├─► U3 LDL1117S33R ─► +3V3_MCU  (ESP32-S3 + ADS1115)
        ├─► U4 ADP7118-3.3  ─► +3.3V    (J5-4: AD9834 DVDD, 48 MHz XO)
        └─► U5 ADP5070 (1.2 MHz, ±6.5 V raw)
                 ├─► L4/R23/C33 ► U6 ADP7142-5.0 ─► +5VA (J5-18, ≈ 140 mA)
                 │                                   └─► U8 TPS7A2033 ─► +3.3AV (J5-1, ≈ 8 mA)
                 └─► L5/R24/C36 ► U7 ADP7182-5.0 ─► −5VA (J5-28, ≈ 105 mA)
```

| Item | Value / note |
|---|---|
| Feedback dividers | boost 820k/115k → +6.504 V; inverter 1.15M/126k to VREF → −6.502 V |
| ±5VA only | the VCCS runs from ±5VA; the earlier ±12 V rail idea is dropped (headroom must be confirmed on the bench 🟠) |
| EN1 threshold | 2.42 V (the older "2.45 V" statement in the Rev 0.4 netlist doc is a known stale line) |
| Spurs to avoid | ADP5070 1.2 MHz and 2.4 MHz, ADP2303 595–805 kHz band (±20 kHz around each at the DDS sweep points) |
| ADP7182 PSRR | only ≈ 32 dB at 1 MHz → local RC/ferrite filtering, measure |
| Full details | Board 1 Rev 0.4 netlist doc, `PSU_Rev0.5_delta.md`, artifact "MAMS Board 1 PSU Rev 0.5" |

**Decoupling rules (for MHz-range analog):**
- Each IC supply pin: 100 nF C0G/X7R close (< 2 mm) + 10 µF bulk where the schematic has it; C0G/NP0 for anything in the signal path.
- **Ground:** a single GND plane, with the star/bridge point (0 Ω `R_GND_BRIDGE` on Board 2). v1.0 asked for separate DGND/AGND pours joined near the ADC; the current board does **not** split grounds (boards share GND through J5).

---
## 8. Module Independence & Inter-module Coupling

> [!tip] Design principle
> Each module (EIM, NIRS, US) should be **electrically independent** at the analog level — they share only:
> - Power supply (well-decoupled per module)
> - MCU SPI/I²C/UART (isolated by IC's chip-select)
> - Common ground reference (single GND plane with a star/bridge point; see §7)

Specifically avoid:
- EIM 3 MHz coupling into NIRS photodiode (use shielded photodiode head)
- Ultrasound HV pulse coupling into EIM front-end (separate ground returns)
- WiFi 2.4 GHz coupling into 3 MHz EIM (shield the analog section under a copper can if needed)

---

Timing rule adopted for the single-MCU design: **WiFi/BLE bursts and EIM acquisition are sequential, never concurrent** — acquire (sweep + average ADS1115), then transmit.

---
## 9. Calibration & Verification Strategy

### 9.1 Bench calibration (mandatory before any human testing)

| Test | Reference load | What it validates |
|---|---|---|
| Open circuit | No load | Verifies VCCS does not oscillate / saturate |
| Short circuit | 0 Ω wire | Verifies offset / minimum |
| Pure R | 100 Ω, 1 kΩ, 4.7 kΩ ±0.1% | Magnitude accuracy |
| Series RC | 1 kΩ + 1 nF, 1 kΩ + 10 nF | Phase accuracy at known impedance |
| Cole-Cole phantom | Banana, beef, agar phantom | Realistic biological-like load |

### 9.2 Calibration procedure (Three-Reference Calibration, TRC)
1. Measure three known RC loads spanning the expected range → record raw VMAG, VPHS (ADS1115, averaged)
2. Build a quadratic (Lagrange) mapping for gain and for phase from raw to true values, per frequency point
3. Store coefficients in ESP32-S3 non-volatile memory
4. Apply the correction in firmware before reporting |Z|, θ, R, X
5. Re-check with a fourth load not used in the fit

---
## 10. Development Roadmap & Status

| Phase | Status | Description |
|---|---|---|
| 1. EIM signal chain — schematic | ✅ Done (Rev 1.0, 19-Apr-2026) | AD9834 → AD8130 → AD8014 → LPF → VCCS → V/I sense → AD8302; open review items listed in [[ModuleEIM]] |
| 2. EIM PCB v1 | 🟡 Drawn (4-layer) | final order placed Sep 2026 (JLCPCB / Digikey); changes since then (48 MHz XO) are BOM-only |
| 3. Board 1 (PSU + MCU) design | 🟡 Documented (Rev 0.4 netlist, Rev 0.5 power design) | not yet drawn in KiCad |
| 4. LTSpice validation | 🟡 VCCS + sense chain validated (< 1 % current error); upstream gains and full-chain `.ac` still open | |
| 5. EIM bench bring-up and calibration | ⏳ Next | dummy RC loads, TRC |
| 6. EIM phantom test | ⏳ Planned | agar/banana phantoms |
| 7. NIRS module — schematic | ⏳ Not started | wavelength selection, TIA design |
| 8. Ultrasound module — schematic | ⏳ Not started | A-mode vs B-mode |
| 9. MCU firmware integration | ⏳ Not started | AD9834 control, ADS1115, sweep, TRC, BLE/WiFi pipeline |
| 10. Mechanical / handheld housing | ⏳ Not started | probe ergonomics |
| 11. Pre-clinical safety validation | ⏳ Future | IEC 60601 review, isolation, single-fault analysis |
| 12. Human pilot testing | ⏳ Future | only after supervisor + safety approval |

Milestone: thesis **defense June 2027**.

---

## 11. Risks & Open Issues

| Risk | Impact | Mitigation / status |
|---|---|---|
| 3 MHz EIM is sensitive to PCB parasitics | accuracy at high frequency | tight layout, solid GND, short loops, bench calibration |
| Cable & electrode parasitic capacitance | phase error at 3 MHz | shielded/short cables, calibrate with electrodes attached |
| Skin-fat layer variability | EIM varies per subject | Ultrasound to normalize fat thickness |
| AD8302 gives |θ| only | sign ambiguity | sign assumed negative (capacitive), IQ/FFT later |
| **Patient safety / no isolation** | critical | no human test on USB, add isolation + single-fault analysis, supervisor approval 🔴 |
| ±5VA headroom for the VCCS | clipped peaks at low load impedance | bench test 50 Ω – 5 kΩ 🟠 |
| ADP5070 compensation and ripple on the ±5VA rails | spurs into VMAG/VPHS | measure, avoid ±20 kHz around 1.2/2.4 MHz, tune if needed 🟠 |
| ADP7182 PSRR ≈ 32 dB at 1 MHz | ripple on −5VA | RC/ferrite filter, measure 🟠 |
| +5VA current budget (≈ 140 mA) | LDO dissipation | confirm in bench |
| LDL1117 thermal | heating at 5V → 3.3V | check power dissipation after layout 🟠 |
| AD8130 gain/PD mismatches on the DDS sheet (RF/RG ≈ 3 vs "2", PD pull-up rail) | wrong amplitude / enable | check schematic 🟠 |
| 48 MHz XO (ASDMB) not yet datasheet-checked | clock level/current | read the datasheet 🟠 |
| BOM gaps (22 µF/25 V 1210 enough for 2 boards, ESP32 module not in BOM file, AD8066/AD8130 quantities) | build delay | review the BOM against Rev 0.4 🟠 |
| AD8014/AD8066 stability at 3 MHz | oscillation | decoupling, datasheet feedback R, probe test points |
| ESP32 RF noise into EIM analog | SNR | sequential WiFi/EIM operation, antenna away from analog |

---

## 12. Related Documents

- [[ModuleEIM]] — Detailed EIM hardware design (v2.0)
- [[ModuleNIRS]] — Detailed NIRS hardware design
- [[ModuleUltrasound]] — Detailed Ultrasound hardware design
- Board 1 documents: `MAMS_Board1_Schematic_Rev0.4.md`, `PSU_Rev0.5_delta.md`, artifact "MAMS Board 1 PSU Rev 0.5"
- EIM KiCad schematic Rev 1.0: `EIM_Module.pdf`
- IEC 60601-1 (general safety standard)
- IEC 60601-2-40 (EMG/evoked response — closest particular standard for EIM)
- IEC 60601-2-37 (medical ultrasound)
- Project files referenced:
  - `EIM_Architecture_and_Calibration_of_a_Multichannel_Electrical_Impedance_Myographer.pdf`
  - `EIMA3MHzLowErrorAdaptive_Howland_Current_Source_for_high_frequency_bioimpedence_applications.pdf`
  - `EIM__Compar_Arms.pdf`
  - `Potential_Utility_of_Electrical_Impedance_Myography_in_Evaluating_AgeRelated_Skeletal_Muscle_Function_Deficits.pdf`
  - `NIRNearinfrared_spectroscopyderived_muscle_oxygen_saturation.pdf`

---

**Document version:** 2.0 — rewritten to the current architecture (ESP32-S3 + ADS1115, two-board stack)
**Last updated:** 2026-12-20
