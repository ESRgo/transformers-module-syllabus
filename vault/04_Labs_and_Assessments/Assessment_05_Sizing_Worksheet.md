---
type: assessment
assessment_number: 5
weight: 20%
audience:
  - student
  - instructor
linked_units:
  - "[[Unit_05_Conductors_and_OCPD_Sizing]]"
  - "[[Unit_03_Grounding_and_Bonding_X0]]"
shop_floor_companion: "[[Sizing_Formulas_and_NEC_Tables]]"
nec_refs:
  - NEC 450.3(B)
  - NEC 240.4
  - NEC 240.6
  - NEC 240.21(C)
  - NEC 310.16
  - NEC 250.30
  - NEC 250.66
  - NEC 250.102(C)
tags:
  - assessment
  - sizing
  - unit-5
  - nec-450
  - nec-240
  - nec-250
---

# Assessment 5 — Sizing Worksheet: Conductors, OCPD, SBJ & GEC (20%)

Back to [[Labs_and_Assessments_Hub|🧪 Labs & Assessments Hub]] · Theory: [[Unit_05_Conductors_and_OCPD_Sizing|Unit 5]] · Field Card: [[Sizing_Formulas_and_NEC_Tables|Sizing & NEC Tables]]

**Weight:** 20% of module grade · **Allowed Aids:** NFPA 70 (NEC 2023), calculator. Show **all calculations, assumptions, and exact NEC article/table citations** for full credit. Use [[Sizing_Calculation_Worksheet_Template|Sizing Calculation Worksheet Template]] to write up your submission.

---

## Problem 1 — Standard Commercial Dry-Type (`45 kVA`, `480 V Δ → 208Y/120 V`)

**Given:** 45 kVA, 3-phase dry-type transformer, 480 V Delta primary, 208Y/120 V Wye secondary, 75 °C copper THHN/THWN-2 conductors in EMT, 30 °C ambient, secondary panelboard located **8 ft** from transformer (10 ft secondary tap rule, **NEC 240.21(C)(2)**). Primary & secondary OCPD both sized at 125% baseline.

Determine and cite the exact NEC 2023 section/table for:
1. Primary Full-Load Current (FLA)
2. Secondary Full-Load Current (FLA)
3. Primary OCPD rating (NEC Table 450.3(B) & 240.6(A))
4. Minimum Primary Conductor size (75 °C Cu, Table 310.16)
5. Secondary OCPD rating (NEC Table 450.3(B) & 240.6(A))
6. Minimum Secondary Conductor size (75 °C Cu, NEC 240.21(C)(2) & Table 310.16)
7. Grounding Electrode Conductor (GEC) size (NEC 250.30(A)(5) & Table 250.66)
8. System Bonding Jumper (SBJ) & SSBJ size (NEC 250.30(A)(1)–(2) & Table 250.102(C)(1))

---

## Problem 2 — Verification & Edge-Case Analysis (`75 kVA`, `480 V Δ → 208Y/120 V`)

Using the 75 kVA worked example from [[Unit_05_Conductors_and_OCPD_Sizing|Unit 5]]:
1. Explain why a **300 kcmil Cu** (285 A @ 75 °C) secondary conductor is **code-noncompliant** on the **300 A** secondary breaker, even though NEC 240.4(B) allows next-size-up on normal feeders.
2. Suppose magnetizing inrush trips the **125 A** primary breaker during startup. What is the **maximum** primary OCPD permitted by **NEC Table 450.3(B)** when the secondary is protected at 300 A (≤ 125%)? Does **Table 450.3(B)** let you round up to the next standard breaker size at 250%?
3. If the transformer is installed in a **40 °C (104 °F)** mechanical room, look up the ambient temperature correction factor in **NEC Table 310.15(B)(1)** for 75 °C vs. 90 °C insulation (THHN) and state whether **350 kcmil Cu** still meets the 300 A secondary requirement.

---

## Problem 3 — Single-Phase Transformer (`25 kVA`, `480 V → 120/240 V`)

**Given:** 25 kVA, 1-phase transformer, 480 V primary, 120/240 V secondary, 75 °C Cu conductors, 15 ft run to secondary main breaker (**NEC 240.21(C)(6)**).
1. Calculate Primary FLA and Secondary FLA (at 240 V).
2. Size Primary OCPD (125%) and Secondary OCPD (125%).
3. Verify the **1/3 reflected primary OCPD** minimum ampacity check required under **NEC 240.21(C)(6)** for a 15 ft secondary tap.
4. Size Secondary Conductors, GEC, and SBJ.

> [!info]- Instructor Notes & Quick Verification Key
> - **Problem 1 (45 kVA):** Pri FLA = `54.1 A` → 125% = `67.6 A` → **70 A** Pri OCPD (`4 AWG Cu` = 85 A, or `6 AWG` = 65 A under 240.4(B) non-tap if load ≤ 65 A; `4 AWG` unambiguous). Sec FLA = `124.9 A` → 125% = `156.1 A` → **175 A** Sec OCPD → Sec Cond = **`2/0 AWG Cu`** (175 A ≥ 175 A). GEC = **`4 AWG Cu`**; SBJ/SSBJ = **`4 AWG Cu`**.
> - **Problem 2 (75 kVA):** (1) NEC 240.21(C) tap rules prohibit applying 240.4(B) next-size-up; ampacity must be ≥ OCPD (`350 kcmil = 310 A`). (2) 250% × 90.2 A = `225.5 A` → max standard breaker = **225 A** (NO rounding up to 250 A!). (3) THHN is 90 °C rated (`350 kcmil = 350 A @ 90 °C`); 40 °C factor for 90 °C column = `0.91` → `350 × 0.91 = 318.5 A` (capped at 75 °C terminal rating `310 A` ≥ `300 A` ✅ — great teaching moment on using 90 °C base ampacity for derating!).
> - **Problem 3 (25 kVA 1Φ):** Pri FLA = `52.1 A` → 125% = `65.1 A` → **70 A** Pri OCPD. Sec FLA = `104.2 A` → 125% = `130.2 A` → **150 A** Sec OCPD → **`1/0 AWG Cu`** (150 A). 1/3 reflected check: `(70 A × 480/240) / 3 = 46.7 A` (easily exceeded by `1/0 AWG` = 150 A). GEC / SBJ = **`6 AWG Cu`**.
