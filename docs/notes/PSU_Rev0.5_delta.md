# MAMS Board 1 (PSU+MCU) — Rev 0.5 delta so với Rev 0.4 (02/12/2026, hiệu chính 15/12/2026, đồng bộ artifact và sơ đồ 20/12/2026)

Tính lại độc lập từ datasheet + BOM_MAMS_Khoi.csv. Netlist, pinout J5, trình tự khởi động giữ nguyên Rev 0.4. Bản đầy đủ (công thức, số thay vào, sổ giả định A1–A10): artifact "MAMS Board 1 PSU Rev 0.5". Từ 20/12/2026 artifact và file này khớp nhau (artifact đã có mục "Hiệu chính 15/12", EN1 = 2.42 V, XO 48 MHz, hàng BOM ASDMB-48, sổ giả định A10, và mục 12 "Sơ đồ mạch" dạng SVG). Cuối file này có bản chữ của cùng các sơ đồ.

## Thay đổi số liệu
| # | Mục | Rev 0.4 | Rev 0.5 |
|---|---|---|---|
| 1 | Dòng ESP32 để chọn nguồn | 356 mA | 500 mA (datasheet: nguồn ngoài ≥ 0.5 A) → 5V_SYS 0.93–0.99 A (η_dc 0.80–0.70), không phải 0.79 A |
| 2 | Dòng pin @ 8.52 V | 0.60 A | 0.64–0.68 A (η_buck 0.85); 0.83 A cận dưới (η 0.70) |
| 3 | V_D diode | 0.4 V (giả định) | SK54A ≤ 0.55 V @ 5 A; DFLS240 ≤ 0.7 V @ 2 A (listing nhà phân phối, chưa đối chiếu PDF); không đổi quyết định |
| 4 | UVLO ADP2303 (R1 1 %, R2 0.1 %) | tắt min 7.25 V | bật 7.88–9.17 V, tắt 7.18–8.46 V; dư bootstrap 80 mV (V_OUT danh định), ≈ 5 mV ở góc xấu nhất |
| 5 | Ổn định vòng ADP5070 | C_OUT hiệu dụng "12–18 µF" (giả định) | điều kiện C_eff ≥ 6.5 µF (+), ≥ 8.3 µF (−), tức 3×10 µF phải giữ ≥ 22 % / 28 % sau DC-bias |

## Hiệu chính 15/12/2026 (rà soát lần 2)
| # | Mục | Trước | Sau |
|---|---|---|---|
| 6 | EN1 ADP5070 @ 5 V | 2.45 V (Rev 0.4 F21) | **2.42 V** = 5·(100k‖1.48M)/(100k + 100k‖1.48M). Datasheet: REN = 1.48 MΩ, ngưỡng bật 1.125–1.175 V. @ USB 4.6 V = 2.22 V (Rev 0.4 đúng). Kết luận không đổi |
| 7 | XO AD9834 | "🔴 bo dùng XO 75 MHz" và "ASDMB-48 MHz không dùng" | Đã chốt thay bằng **ASDMB-48.000MHZ-XY-T**: 48 MHz ≤ 50 MHz của AD9834BRUZ (Ordering Guide, Rev. D); t1 = 20.83 ns ≥ 20 ns (Table 2); FTW 3 MHz = 2²⁸/16 = 0x1000000. Mục 🔴 cũ đóng. Còn 🟠: đọc datasheet ASDMB (dải VDD, VOH LVCMOS ≥ 2.0 V ở 3.3 V — ngưỡng VINH AD9834, dòng cấp). Ngân sách +3.3 V giữ 16 mA của bản 75 MHz làm cận trên (artifact A10) |

## Kết quả rà soát lần 2
- Pin đối chiếu datasheet, khớp: ADP2303 SOIC-8 (Table 4), ADP5070 TSSOP-20 (Table 5, Fig. 3), ADP7142 TSOT, ADP7182 TSOT, ADP7118 TSOT, TPS7A2033 SOT-23-5. FB2 nối VREF, SEQ nối VREG, SLEW nối AGND đúng bảng chân ADP5070.
- Tính lại: UVLO bật 7.96 / 8.52 / 9.08 V, tắt 7.25 / 7.82 / 8.38 V; VPOS 6.504 V; VNEG −6.502 V; D1 0.276, D2 0.580; f_RHP 573 / 193 kHz; tSS 19.2 ms; LC f0 23.2 kHz, −68.5 dB @ 1.2 MHz (linh kiện lý tưởng).
- Chưa kiểm: pinout LDL1117 SOT-223 (datasheet ST DS12022, trang bị chặn 403); chỉ dựa Rev 0.4.

## Việc còn mở
- Artifact đã sửa; **chưa sửa** `MAMS_Board1_Schematic_Rev0.4.md` (F21 vẫn ghi EN1 = 2.45 V) — chờ người dùng đồng ý.
- 🟠 Dòng trung bình ESP32 (đo); DC-bias các tụ gốm (SimSurfing/LCR); đường PPTC theo biến thể AF2E; SMBJ15A V_C 24.4 V > abs max V_IN ADP2303 24 V; datasheet ASDMB-48 MHz (artifact mục 0 và A10).
- 🟠 BOM: 22 µF/25 V 1210 chỉ đủ 2 bo (4/bo); C14 22 µF/10 V không có; "10 µF/25 V 0805" không có (có 16 V 0805 và 25 V 0603); module ESP32-S3-WROOM-1 không có trong BOM (BOM có STM32F411RET6).
- ⚪ ADS1115 qty 3 giới hạn 3 bo; ASDMB-48 qty 4 giới hạn 4 bo; TLV75533 không dùng.

## Sơ đồ mạch (Rev 0.5, vẽ lại 20/12/2026)
Bản đồ họa SVG nằm ở artifact "MAMS Board 1 PSU Rev 0.5", mục 12. Dưới đây là bản chữ của cùng 7 sheet + sơ đồ khối. Số trong [ ] là số chân theo datasheet. DNP = không hàn. Giá trị là tính toán, chưa mô phỏng hay đo. Đây không phải netlist KiCad. Tụ song song đã gộp. ESP32-S3, ADS1115, USB-C chỉ ghi là cờ net.

### Sơ đồ khối (từ pin xuống)
```
J1 XT30 (3S, 9–12.6 V)  BAT+ → F1 → D1 → VIN_PROT ;  BAT− → GND
        │
 VIN_PROT ── U1 ADP2303-5.0 (buck 700 kHz) ── 5V_SYS (0.93–0.99 A) ◄── D4 ◄── VBUS USB-C
                                                 │
        ┌───────────────────────┬────────────────┴───────────────────────┐
        ▼                       ▼                                        ▼
 U3 LDL1117S33R          U4 ADP7118-3.3                         U5 ADP5070AREZ (1.2 MHz)
 → +3V3_MCU (≤0.5 A)     → +3.3V (23 mA) → J5-4                  ├─ +6.5 V → L4+R23+C33 → U6 ADP7142-5.0 → +5VA → J5-18 (≈140 mA)
   ESP32-S3, ADS1115       AD9834 DVDD + XO 48 MHz                │                          └→ U8 TPS7A2033 → +3.3AV → J5-1 (≈8.3 mA)
                                                                  └─ −6.5 V → L5+R24+C36 → U7 ADP7182-5.0 → −5VA → J5-28 (≈105 mA)
```

### Sheet 1: bảo vệ đầu vào và ngưỡng bật
```
BAT+ ─ F1 PPTC 0ZCH0110AF2E (Ih 1.1 A) ─ D1 SS24 ─┬──────┬──────┬──────┬──────┬────► VIN_PROT → U1[2] VIN
                                                  │      │      │      │      │
                                             D2 SMBJ15A C1 47µF C2 22µF C3 22µF C4 0.1µF (sát U1[2])
                                             (TVS)    (DNP)  25V 1210 25V 1210
                                                  │      │      │      │      │
BAT− ─────────────────────────────────────────── GND ────┴──────┴──────┴──────┘

VIN_PROT ── R1 60.4k ──┬── EN → U1[3]
                       ├── R2 10k ── GND
                       ├── SW1 JS102011SAQN ── GND   (đóng = EN 0 V = tắt)
                       └── C9 10nF (DNP) ── GND
V_START ≈ 8.52 V (typ), V_STOP ≈ 7.82 V (typ)
```

### Sheet 2: buck ADP2303ARDZ-5.0 (SOIC-8 EP)
```
U1 [1] BST ── C5 0.1µF ── [8] SW
U1 [2] VIN ◄ VIN_PROT   (C2+C3 2×22µF 25V, C4 0.1µF sát chân)
U1 [3] EN  ◄ nút EN sheet 1
U1 [4] PGOOD ── R3 100k ── +3V3_MCU ;  PG_5V → ESP32 IO39
U1 [5] FB  ◄ 5V_SYS (Kelvin tại C6)
U1 [6] NC  → GND
U1 [7] GND + EPAD → GND plane (≥ 6 via)
U1 [8] SW ──┬── L1 SRR1260-4R7Y 4.7µH ──┬── 5V_SYS ── C6+C7 2×22µF 25V 1210, C8 0.1µF
            └── D3 SK54A  (K = SW, A = GND)
VBUS (USB-C) ── D4 DFLS240 ──► 5V_SYS
```

### Sheet 3: hai LDO 3.3 V
```
5V_SYS ─┬─ C11 10µF 25V ─ GND ; C12 0.1µF ─ GND
        └─► U3 LDL1117S33R (SOT-223): [3] VIN, [1] GND, [2] VOUT, TAB = VOUT (đồng ≥ 3 cm², KHÔNG nối GND)
            VOUT → +3V3_MCU ─ C13 10µF, C14 22µF 10V X5R, C15 0.1µF ─ GND   (pinout chưa đối chiếu datasheet ST)

5V_SYS ─┬─ C16 10µF 25V ─ GND
        └─► U4 ADP7118AUJZ-3.3 (TSOT-5): [1] VIN, [3] EN = VIN, [2] GND, [5] VOUT, [4] SENSE = VOUT
            VOUT → +3.3V → J5-4 ─ C17 10µF 25V, C18 0.1µF ─ GND
```

### Sheet 4: ADP5070AREZ, nguồn vào và chân điều khiển
```
[17] PVIN1 ─┐
[18] PVINSYS├─ 5V_SYS ; C26 2×10µF (17), C27 10µF (18), C28 2×10µF (19), mỗi tụ sát chân của nó
[19] PVIN2 ─┘
[16] VREG ── C29 1µF ── GND ;  VREG → [5] SEQ
[14] VREF ── C30 1µF ── GND
[6]  SLEW → AGND                [15] AGND, EPAD → GND (9 via)
[4]  SYNC ── R16 10k ── AGND ;  R17 0Ω (DNP) nối SYNC với IO40
[9]  EN1  ── R18 100k (5V_SYS) / R19 100k (GND) → 2.42 V @ 5 V ; 2.22 V @ 4.6 V (USB)
[11] EN2  ◄ R20 1k ◄ IO38 (EIM_PWR_EN) ; R21 100k → GND ; R22 0Ω (DNP) nối EN2 với EN1
[10] SS   ── R15 150k ── AGND → tSS = 19.2 ms
```

### Sheet 5: kênh dương (boost, +6.5 V)
```
5V_SYS ─► [3] INBK ── L2 NRS5030T6R8 6.8µH ── [2] SW1 ── D6 DFLS240 (A = SW1) ──► VPOS_RAW
VPOS_RAW ── C20–C22 3×10µF 25V ── GND
VPOS_RAW ── R9 820k ──┬── [7] FB1 ── R10 115k ── GND      → VPOS = 0.8·(1 + 820k/115k) = 6.504 V
[8] COMP1 ── R13 12k ── C31 47nF ── GND ;  [1] PGND → GND
D1 = 0.276 · IIN = 194 mA · I_PK ≈ 0.28–0.30 A < I_LIM 1.0 A · f_RHP1 = 573 kHz · C_eff ≥ 6.5 µF
```

### Sheet 6: kênh âm (inverting, −6.5 V)
```
[20] SW2 ──┬── L3 Würth 74404054150 15µH ── PGND/GND
           └── D7 DFLS240 : K = SW2, A = VNEG_RAW   (đảo cực = cháy)
VNEG_RAW ── C23–C25 3×10µF 25V ── GND
VNEG_RAW ── R11 1.15M ──┬── [13] FB2 ── R12 126k ── [14] VREF   (KHÔNG nối GND)
                        → VNEG = 1.6 − (1 + 1150/126)·0.8 = −6.502 V
[12] COMP2 ── R14 15k ── C32 47nF ── GND
D2 = 0.580 · IL2 ≈ 0.25 A · I_PK ≈ 0.34 A < I_LIM 0.60 A · f_RHP2 = 193 kHz · C_eff ≥ 8.3 µF
```

### Sheet 7: lọc LC, LDO analog và ngõ ra J5
```
VPOS_RAW ─ L4 4.7µH (DFE322520FD) ─ R23 1Ω ─┬─ C33 10µF ─ GND
                                             └─► U6 ADP7142-5.0: [1] VIN, [3] EN = VIN, [2] GND, [5] VOUT, [4] SENSE = VOUT
U6 VOUT → +5VA ─ C34 10µF, C35 0.1µF (sát J5-18) → J5-18 (≈140 mA)
+5VA ─ C39 10µF ─► U8 TPS7A2033 (SOT-23-5): [1] IN, [3] EN = IN, [2] GND, [4] N/C, [5] OUT
U8 OUT → +3.3AV ─ C40 10µF, C41 0.1µF (sát J5-1) → J5-1 (≈8.3 mA).  U8 KHÔNG được cấp từ ±6.5 V (abs-max 6.5 V)

VNEG_RAW ─ L5 4.7µH ─ R24 1Ω ─┬─ C36 10µF ─ GND
                              └─► U7 ADP7182-5.0: [2] VIN, [3] EN = VIN, [1] GND, [5] VOUT, [4] NC (không nối)
U7 VOUT → −5VA ─ C37 10µF, C38 0.1µF (sát J5-28) → J5-28 (≈105 mA)
LC: f0 = 23.2 kHz, Q 0.62–0.69, −68.5 dB @ 1.2 MHz (linh kiện lý tưởng)
```
