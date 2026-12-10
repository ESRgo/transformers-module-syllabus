---
type: shop-floor-card
audience:
  - student
  - technician
nec_refs:
  - NEC 450.3(B)
  - NEC 240.4
  - NEC 240.6
  - NEC 240.21(B)(3)
  - NEC 240.21(C)
  - NEC 310.16
  - NEC 250.66
  - NEC 250.102(C)
parent_unit: "[[Unit_05_Conductors_and_OCPD_Sizing]]"
tags:
  - shop-floor
  - sizing
  - formulas
  - nec-450
  - nec-240
  - nec-310
---

# 📐 Sizing Formulas & NEC Quick Tables

Back to [[Shop_Floor_Hub|⚡ Shop-Floor Hub]] · Theory: [[Unit_05_Conductors_and_OCPD_Sizing|Unit 5]] · Worksheet: [[Assessment_05_Sizing_Worksheet|Assessment 5]]

> [!note] Classroom Verification Notice
> Always verify final selections directly inside your adopted edition of **NFPA 70 (NEC 2023)** and apply ambient temperature (**Table 310.15(B)(1)**) and conduit bundling (**Table 310.15(C)(1)**) corrections where applicable.

---

## 1. Core Formulas

| Calculation | Formula |
| --- | --- |
| **1Φ Full-Load Amps** | $I = \dfrac{\text{kVA} \times 1000}{V}$ |
| **3Φ Full-Load Amps** | $I = \dfrac{\text{kVA} \times 1000}{V \times 1.732}$ |
| **Turns / Voltage / Current Ratio** | $\dfrac{V_p}{V_s} = \dfrac{N_p}{N_s} = \dfrac{I_s}{I_p}$ |
| **Approx. Bolted Fault Current** | $I_{\text{sc}} \approx \dfrac{\text{FLA}}{\%Z / 100}$ |
| **Open-Delta (V–V) 3Φ Capacity** | $\text{kVA}_{\text{open}} = 0.577 \times \text{kVA}_{\text{full 3-unit bank}}$ |

---

## 2. Standard OCPD Ratings — NEC 240.6(A)

> `15, 20, 25, 30, 35, 40, 45, 50, 60, 70, 80, 90, 100, 110, 125, 150, 175, 200, 225, 250, 300, 350, 400, 450, 500, 600, 700, 800, 1000, 1200` A

---

## 3. Transformer OCPD — NEC Table 450.3(B) (≤ 1000 V)

| Scheme | Rated Current | Max % | Next Standard Size Up Allowed? |
| --- | --- | :---: | :---: |
| **Primary Only** | `≥ 9 A` | **125%** | **YES** (NEC 240.6) |
| **Primary Only** | `2 A to < 9 A` | **167%** | NO |
| **Primary Only** | `< 2 A` | **300%** | NO |
| **Primary + Secondary** *(Primary side)* | Any | **250%** | **NO** *(must stay ≤ 250%)* |
| **Primary + Secondary** *(Secondary side)* | `≥ 9 A` | **125%** | **YES** (NEC 240.6) |
| **Primary + Secondary** *(Secondary side)* | `< 9 A` | **167%** | NO |

---

## 4. Copper Ampacity Reference — NEC Table 310.16 (75 °C Column, ≤ 3 CCC, 30 °C Ambient)

| Size (Cu) | 75 °C Ampacity | Size (Cu) | 75 °C Ampacity |
| :---: | :---: | :---: | :---: |
| `12 AWG` | 25 A *(20 A max OCPD — 240.4(D))* | `1/0 AWG` | 150 A |
| `10 AWG` | 35 A *(30 A max OCPD — 240.4(D))* | `2/0 AWG` | 175 A |
| `8 AWG` | 50 A | `3/0 AWG` | 200 A |
| `6 AWG` | 65 A | `4/0 AWG` | 230 A |
| `4 AWG` | 85 A | `250 kcmil` | 255 A |
| `3 AWG` | 100 A | `300 kcmil` | 285 A |
| `2 AWG` | 115 A | **`350 kcmil`** | **310 A** |
| **`1 AWG`** | **130 A** | `400 kcmil` | 335 A |
| | | `500 kcmil` | 380 A |

---

## 5. Secondary Conductor Tap Rules — NEC 240.21(C)

- **Delta–Wye Reminder:** Primary OCPD **CANNOT** protect 3Φ 4-wire secondary conductors (**240.21(C)(1)**). Always install secondary OCPD!
- **No Next-Size-Up Rule:** **240.4(B)** does **NOT** apply to secondary tap conductors — conductor ampacity MUST be **≥ secondary OCPD rating**!
- **10 ft Rule (`240.21(C)(2)`):** Ampacity ≥ calculated load AND ≥ OCPD/device rating; enclosed in raceway; does not leave the panel/switchboard/disconnect.
- **25 ft Rule (`240.21(C)(6)`):** Ampacity ≥ 1/3 reflected primary OCPD; terminates in a **single** CB or set of fuses limiting load to ampacity; protected from physical damage.
- **Combined 25 ft (`240.21(B)(3)`):** Primary tap + secondary conductors ≤ 25 ft total.

---

## 6. Common 3Φ Dry-Type Sizing Cheat Sheet (`480 V Δ → 208Y/120 V`, 75 °C Cu, 125% Baseline)

| kVA | Pri FLA | Sec FLA | Pri OCPD (125%) | Sec OCPD (125%) | Sec Conductors (≥ Sec OCPD) | GEC / SBJ (Cu) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **15 kVA** | 18.0 A | 41.6 A | 25 A | 60 A | 6 AWG (65 A) | 8 AWG |
| **30 kVA** | 36.1 A | 83.3 A | 50 A | 110 A | 2 AWG (115 A) | 8 AWG |
| **45 kVA** | 54.1 A | 124.9 A | 70 A | 175 A | 2/0 AWG (175 A) | 4 AWG |
| **75 kVA** | **90.2 A** | **208.2 A** | **125 A** | **300 A** | **350 kcmil (310 A)** | **2 AWG** |
| **112.5 kVA** | 135.3 A | 312.3 A | 175 A | 400 A | 600 kcmil (420 A) or 2× 3/0 (400 A) | 1/0 AWG |
| **150 kVA** | 180.4 A | 416.4 A | 225 A | 600 A | 2× 350 kcmil (620 A) | 2/0 AWG |

*Verify all values against NEC 2023 Tables 450.3(B), 310.16, 250.66, and 250.102(C)(1); check ambient/conduit derating and equipment lug limits.*
