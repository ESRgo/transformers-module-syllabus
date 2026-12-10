---
type: unit
unit: 5
title: Sizing Conductors and Overcurrent Protection
audience:
  - student
  - instructor
nec_refs:
  - NEC 450.3(B)
  - NEC 240.4
  - NEC 240.6
  - NEC 240.21(B)(3)
  - NEC 240.21(C)
  - NEC 310.16
  - NEC 250.30
  - NEC 250.66
  - NEC 250.102(C)
shop_floor_companion: "[[Sizing_Formulas_and_NEC_Tables]]"
linked_assessment: "[[Assessment_05_Sizing_Worksheet]]"
tags:
  - unit-5
  - sizing
  - ocpd
  - nec-450
  - nec-240
  - nec-310
---

# Unit 5 — Sizing Conductors & Overcurrent Protection

[[Unit_04_Primary_Taps|← Unit 4]] · [[00_Home|🏠 Home]] · [[Unit_06_Transformer_Configurations|Unit 6 →]] · Shop Floor: [[Sizing_Formulas_and_NEC_Tables|Sizing & NEC Tables]]

> [!note] Code Basis
> All code citations reference **NEC 2023**. Worked examples are for instruction and classroom verification against current code tables — never substitute classroom examples for an engineered installation design.

---

## Learning Objectives

- Calculate primary and secondary Full-Load Current (FLA) for single-phase and three-phase transformers.
- Apply **NEC 450.3(B)** and **Table 450.3(B)** for primary-only vs. primary-and-secondary transformer protection, including the **125% rule** and **NEC 240.6(A)** standard sizes.
- Size primary conductors (**NEC 240.4**, **Table 310.16**) and secondary conductors under the **transformer secondary tap rules** (**NEC 240.21(C)(2)** 10 ft, **240.21(C)(6)** 25 ft, and **240.21(B)(3)** combined 25 ft).
- Account for ambient temperature correction, conductor-count adjustment, and voltage drop.

---

## 1. Full-Load Current (FLA) Formulas

| System | Formula |
| --- | --- |
| **Single-Phase (1Φ)** | $I = \dfrac{\text{kVA} \times 1000}{V}$ |
| **Three-Phase (3Φ)** | $I = \dfrac{\text{kVA} \times 1000}{V \times 1.732}$ |

Always use **line-to-line voltage** ($V$) in three-phase FLA calculations (e.g., `480 V` or `208 V`, **never** `120 V` for a 208Y/120 V 3Φ calculation!).

---

## 2. Transformer Overcurrent Protection — NEC Table 450.3(B) (≤ 1000 V)

| Protection Method | Primary Current | Max Primary OCPD | Max Secondary OCPD |
| --- | --- | --- | --- |
| **Primary Only** | `≥ 9 A` | **125%** *(next higher standard size per 240.6 allowed)* | Not required by 450.3(B) *(see 240.21(C) for conductor protection!)* |
| **Primary Only** | `2 A to < 9 A` | **167%** *(no round up)* | — |
| **Primary Only** | `< 2 A` | **300%** *(no round up)* | — |
| **Primary & Secondary** | Any | **250%** *(no round up)* | `≥ 9 A`: **125%** *(next higher standard size allowed)*; `< 9 A`: **167%** *(no round up)* |

> [!important] Crucial Distinction: Transformer Protection vs. Conductor Protection!
> **NEC Article 450** protects the **transformer windings**. **NEC Article 240** protects the **conductors**!
> Even if 450.3(B) permits primary-only protection for the transformer, **NEC 240.21(C)(1)** does **NOT** allow a primary OCPD to protect **3-phase, 4-wire delta–wye secondary conductors**! Therefore, **every 480 V Δ → 208Y/120 V transformer requires secondary overcurrent protection.**

---

## 3. Primary & Secondary Conductor Sizing + Tap Rules

### Primary Conductors (NEC 240.4 & Table 310.16)
- Primary conductors must be protected in accordance with **NEC 240.4** at their ampacity (using **75 °C** column for terminals ≥ 100 A or listed 75 °C lugs per **NEC 110.14(C)**).
- If you size primary OCPD up to 250% (to ride through magnetizing inrush), remember primary conductors must still be protected by that OCPD (up to 800 A, **240.4(B)** allows next-size-up for non-tap conductors, but never size a 100 A wire on a 225 A breaker!).

### Secondary Conductors — NEC 240.21(C) Tap Rules
Because secondary conductors leave the transformer before reaching the first secondary OCPD, they are governed by **NEC 240.21(C)** — **NO next-size-up rule (240.4(B) does NOT apply to taps!)**:

| Rule | NEC 2023 Ref | Length Limit | Key Requirements |
| --- | --- | :---: | --- |
| **10-Foot Secondary Tap** | **240.21(C)(2)** | **≤ 10 ft** | Ampacity **≥ calculated load** AND **≥ rating of OCPD / device supplied**; enclosed in raceway; does not extend beyond panelboard/switchboard/disconnect |
| **25-Foot Secondary Tap** | **240.21(C)(6)** | **≤ 25 ft** | Ampacity **≥ 1/3 of primary OCPD** reflected by secondary-to-primary voltage ratio; terminates in **one single CB or set of fuses** limiting load to conductor ampacity; protected from physical damage |
| **Primary + Secondary Tap** | **240.21(B)(3)** | **≤ 25 ft total** *(primary tap + secondary)* | Primary tap ≥ 1/3 feeder OCPD; secondary ≥ 1/3 reflected primary OCPD; terminates in single OCPD limiting load |

### Ambient Temperature, Conduit Fill & Voltage Drop
- **Ambient Temp Correction:** Apply **NEC Table 310.15(B)(1)** if operating above 30 °C (86 °F) — common in hot electrical rooms!
- **Conductor Bundling Adjustment:** Apply **NEC Table 310.15(C)(1)** when > 3 current-carrying conductors share a raceway (note: check **310.15(E)** for neutral count on nonlinear / harmonic loads!).
- **Voltage Drop (Informational Note 210.19 / 215.2):** Keep feeder drop ≤ 3% and total feeder + branch ≤ 5%.

---

## 4. Worked Example — 75 kVA, 480 V Δ → 208Y/120 V (75 °C Copper)

| Item | Calculation | Result |
| --- | --- | --- |
| **Primary FLA** | `75,000 ÷ (480 × 1.732)` | **90.2 A** |
| **Secondary FLA** | `75,000 ÷ (208 × 1.732)` | **208.2 A** |
| **Primary OCPD** *(primary + secondary protection, 125% baseline)* | `90.2 × 1.25 = 112.8 A` → next standard size up (NEC 240.6) | **125 A** |
| **Primary Conductors** *(Table 310.16, 75 °C Cu)* | Ampacity ≥ 125 A (1 AWG Cu = 130 A) | **1 AWG Cu** |
| **Secondary OCPD** *(125%, NEC 450.3(B) & 240.6)* | `208.2 × 1.25 = 260.3 A` → next standard size up | **300 A** |
| **Secondary Conductors** *(NEC 240.21(C) & Table 310.16, 75 °C Cu)* | Ampacity **≥ OCPD** (300 kcmil = 285 A ❌; **350 kcmil = 310 A ✅**) | **350 kcmil Cu** |
| **X0 Bonding — GEC** *(NEC 250.30(A)(5) & Table 250.66)* | Based on 350 kcmil Cu derived phase conductors | **2 AWG Cu** |
| **X0 Bonding — SBJ / SSBJ** *(NEC 250.30(A)(1)–(2) & Table 250.102(C)(1))* | Based on 350 kcmil Cu derived phase conductors | **2 AWG Cu** |

*Verify every step against your current NEC tables in class; use [[Sizing_Calculation_Worksheet_Template|Sizing Calculation Worksheet Template]] for practice.*

---

## Self-Check Questions

1. Calculate primary and secondary FLA for a **45 kVA**, 480 V Δ → 208Y/120 V transformer.
2. Why can't you use **300 kcmil Cu (285 A @ 75 °C)** for the secondary conductors of the 75 kVA worked example above when the secondary breaker is **300 A**?
3. Why does a 3-phase delta–wye transformer **always** need secondary overcurrent protection even though Table 450.3(B) has a "Primary Only" row?
4. When sizing a 75 kVA transformer's GEC and SBJ, why do we look up **350 kcmil** in Table 250.66 / 250.102(C)(1) instead of `1 AWG`?

> [!info]- Instructor Teaching Notes
> - **Key Teaching Point on 240.4(B) vs. 240.21(C):** Students almost always try to pick `300 kcmil Cu (285 A)` for a `300 A` secondary OCPD using the "next size up" rule. Emphasize that **240.21(C)** explicitly prohibits using 240.4(B) on tap conductors — ampacity MUST be ≥ the OCPD rating (`350 kcmil Cu = 310 A ≥ 300 A`).
> - **Inrush Discussion:** Note that while 125% primary OCPD (`125 A`) works cleanly on the 75 kVA example, high-efficiency DOE-2016 transformers can have steep inrush currents; Table 450.3(B) permits up to 250% primary (`225 A`, no round-up from 225.5 A) provided secondary is protected at ≤ 125% and primary conductors are protected.
> - **Assessment:** Assign [[Assessment_05_Sizing_Worksheet|Assessment 5 — Sizing Worksheet (20%)]].
