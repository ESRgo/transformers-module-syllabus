---
type: unit
unit: 1
title: Transformer Fundamentals
audience:
  - student
  - instructor
nec_refs:
  - NEC 450.11
shop_floor_companion: "[[NEC_2023_Quick_Index]]"
linked_assessment: "[[Assessment_01_Nameplate_and_Terminals_Quiz]]"
tags:
  - unit-1
  - fundamentals
  - nameplate
  - polarity
  - transformers
---

# Unit 1 — Transformer Fundamentals

[[00_Home|🏠 Home]] · Next: [[Unit_02_Terminal_Markings|Unit 2 — Terminal Markings →]] · Assessment: [[Assessment_01_Nameplate_and_Terminals_Quiz|Quiz 1 (10%)]]

---

## Learning Objectives

- Explain electromagnetic induction, turns ratio ($a$), voltage ratio, and current ratio.
- Interpret kVA ratings, core/copper losses, efficiency, and temperature rise ratings on dry-type transformers.
- Read every key field on a transformer nameplate (kVA, voltages, phase, frequency, `%Z`, connection diagram, tap chart, insulation class).
- Distinguish **additive** versus **subtractive** polarity and explain why polarity matters when paralleling or interconnecting windings.

---

## 1. Electromagnetic Induction & Turns Ratio

A transformer transfers AC electrical power between magnetically coupled windings with **no moving parts** and **galvanic isolation** (except autotransformers). Alternating current in the primary creates an alternating magnetic flux in the laminated silicon-steel core, inducing a voltage in the secondary proportional to the turns ratio:

$$\frac{V_p}{V_s} = \frac{N_p}{N_s} = \frac{I_s}{I_p} = a$$

- **Step-down ($N_p > N_s$):** Voltage goes **down**, current goes **up**.
- **Step-up ($N_p < N_s$):** Voltage goes **up**, current goes **down**.
- **Power conservation (ideal):** $V_p \times I_p \approx V_s \times I_s$ (Apparent Power in **VA** or **kVA**).

```mermaid
flowchart LR
    P["Primary Winding (H)<br/>Vp, Ip, Np turns"] -- "Alternating Magnetic Flux (Φ)<br/>through Laminated Core" --> S["Secondary Winding (X)<br/>Vs, Is, Ns turns"]
```

> [!tip] Quick Ratio Sanity Check
> If a 480 V → 120 V single-phase transformer has a turns ratio of **4:1**, then **480 V** in gives **120 V** out — and **10 A** on the primary supplies **40 A** on the secondary. Voltage and current always move in **opposite** directions.

---

## 2. kVA Ratings, Losses, Efficiency & Temperature Rise

Transformers are rated in **kVA** (apparent power), not kW, because heat losses depend on voltage (core loss) and current (winding $I^2R$ loss) regardless of load power factor.

| Property | What It Means on the Shop Floor |
| --- | --- |
| **Core (No-Load) Losses** | Hysteresis + eddy-current losses in the laminated steel core. Present whenever energized, even with zero load. |
| **Copper (Load) Losses** | $I^2R$ heating in primary and secondary windings. Scales with the square of load current. |
| **Efficiency ($\eta$)** | $\eta = \frac{P_{\text{out}}}{P_{\text{out}} + P_{\text{core}} + P_{\text{copper}}} \times 100\%$ (typically 97–99% on modern DOE-compliant dry-type units). |
| **Temperature Rise** | Allowable winding temp rise above 40 °C ambient (commonly **150 °C**, **115 °C**, or **80 °C** rise using 220 °C insulation class). Lower rise (80 °C / 115 °C) = cooler operation, longer insulation life, higher overload headroom. |

---

## 3. Reading a Transformer Nameplate (NEC 450.11)

Before wiring, sizing, or energizing **any** transformer, log its nameplate (use [[Transformer_Nameplate_Log_Template|Nameplate Log Template]]):

| Nameplate Field | Example Value | Why You Need It |
| --- | --- | --- |
| **kVA Rating** | `75 kVA` | Calculates primary & secondary FLA ([[Unit_05_Conductors_and_OCPD_Sizing\|Unit 5]]) |
| **Phase & Frequency** | `3 Phase, 60 Hz` | Determines `× 1.732` vs. single-phase math |
| **Primary / Secondary Voltage** | `480 V Δ` → `208Y/120 V` | Determines wiring configuration and neutral (`X0`) presence |
| **Impedance (`%Z`)** | `4.5%` | Limits available short-circuit current ($I_{\text{sc}} \approx \frac{\text{FLA}}{\%Z/100}$) and sets voltage regulation |
| **Tap Schedule** | `2 FCAN / 4 FCBN @ 2.5%` | Maps physical tap links to incoming supply voltages ([[Unit_04_Primary_Taps\|Unit 4]]) |
| **Insulation / Temp Rise** | `220 °C / 150 °C Rise` | Thermal limits and ventilation requirements (NEC 450.9) |
| **Connection Diagram** | Winding schematic | Definitive map of `H1–H3`, `X1–X3`, `X0`, and tap jumpers |

---

## 4. Polarity: Additive vs. Subtractive

Polarity indicates the **instantaneous relative voltage direction** between `H1` and `X1`. When standing facing the low-voltage (`X`) side with `H1` on the **left**:

| Polarity Type | Terminal Layout | Test Result (`H1` jumpered to adjacent `X`, voltage applied to `H1–H2`) | Typical Application |
| --- | --- | --- | --- |
| **Subtractive** | `X1` directly opposite `H1` (left) | $V_{\text{test}} = V_{\text{primary}} - V_{\text{secondary}}$ | Transformers **> 200 kVA** or high-voltage **> 8,660 V** |
| **Additive** | `X1` diagonally opposite `H1` (right) | $V_{\text{test}} = V_{\text{primary}} + V_{\text{secondary}}$ | Single-phase distribution transformers **≤ 200 kVA** and **≤ 8,660 V** |

```text
   SUBTRACTIVE                ADDITIVE
  H1 -------- H2            H1 -------- H2
  |            |            |            |
  X1 -------- X2            X2 -------- X1
  (X1 aligns H1)            (X1 diagonal H1)
```

> [!warning] Shop-Floor Mistake: Ignoring Polarity
> Mixing additive and subtractive transformers in a three-phase bank or paralleling secondary windings with reversed polarity creates a **bolted short circuit** through the windings! Always verify polarity markings (`H1`/`X1`) before paralleling or interconnecting.

---

## Self-Check Questions

1. A 480 V → 240 V single-phase transformer carries 25 A on its primary. What is the ideal secondary current?
2. Why are transformers rated in **kVA** instead of **kW**?
3. If a 75 kVA transformer has `%Z = 3.0%` instead of `%Z = 5.0%`, which unit delivers **higher** bolted fault current?
4. When facing the secondary terminals with `H1` on the left, where is `X1` located on a **subtractive** polarity transformer?

> [!info]- Instructor Teaching Notes
> - **Demo Idea:** Have students physically read two different dry-type transformer nameplates in the lab and fill out [[Transformer_Nameplate_Log_Template|Transformer_Nameplate_Log_Template]].
> - **Common Misconception:** Students often confuse **kVA** with **kW** or assume a transformer can transform DC. Briefly explain why steady DC produces zero changing flux ($\frac{d\Phi}{dt} = 0$) and burns up the primary winding due to low DC resistance.
> - **Formative Check:** Before leaving Unit 1, every student should correctly predict secondary voltage given primary voltage and turns ratio (aligned with [[Assessment_01_Nameplate_and_Terminals_Quiz|Quiz 1]]).
