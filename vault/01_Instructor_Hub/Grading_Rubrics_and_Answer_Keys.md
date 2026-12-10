---
type: instructor-guide
audience:
  - instructor
module: ESRgo Transformers Module
nec_edition: "2023"
tags:
  - instructor
  - grading
  - rubric
  - answer-key
---

# Grading Rubrics & Answer Keys

Back to [[Instructor_Dashboard|Instructor Dashboard]] · [[Labs_and_Assessments_Hub|Labs & Assessments Hub]]

---

## Assessment Weight Breakdown

| # | Assessment | Weight | Type | Link |
| :---: | --- | :---: | --- | --- |
| 1 | Nameplate & Terminal Identification Quiz | **10%** | Written / Practical ID | [[Assessment_01_Nameplate_and_Terminals_Quiz\|Quiz 1]] |
| 2 | Lab: Single-Phase Series & Parallel Connections | **15%** | Hands-On Lab | [[Lab_02_Single_Phase_Series_Parallel\|Lab 2]] |
| 3 | Lab: Delta–Wye Connection & X0 Bonding | **15%** | Hands-On Lab | [[Lab_03_Delta_Wye_and_X0_Bonding\|Lab 3]] |
| 4 | Lab: Changing Taps & Measuring Voltage | **10%** | Hands-On Lab | [[Lab_04_Primary_Taps_and_Voltage_Measurement\|Lab 4]] |
| 5 | Sizing Worksheet: Conductors, OCPD, SBJ & GEC | **20%** | Code & Calculation | [[Assessment_05_Sizing_Worksheet\|Worksheet 5]] |
| 6 | Final Practical & Written Exam | **30%** | Capstone Assessment | [[Assessment_06_Final_Practical_and_Written_Exam\|Final Exam]] |
| | **Total** | **100%** | | |

---

## Universal Hands-On Lab Rubric (Labs 2, 3, 4 & Final Practical)

> [!danger] Automatic Safety Gate (Pass/Fail)
> Any violation of LOTO, attempting to alter a connection or tap while energized, bypassing instructor Dead Check, or unsafe meter usage (e.g., testing voltage with leads in the Amps jack) results in **immediate lab stop and 0% on the safety criterion** until re-demonstrated safely.

| Criterion | Weight | Exemplary (90–100%) | Competent (75–89%) | Needs Remediation (<75%) |
| --- | :---: | --- | --- | --- |
| **Safety, LOTO & PPE** | 25% | Flawless LOTO, Live–Dead–Live meter check, PPE worn, clean workspace | Minor prompt needed on meter check or housekeeping; no unsafe act | Any LOTO/energized-work lapse (triggers safety stop) |
| **Wiring / Tap Accuracy** | 30% | Connections match diagram cleanly on first inspection; torque & polarity verified | One minor non-hazardous correction caught during Dead Check | Incorrect winding/tap configuration or unbonded/double-bonded X0 |
| **Predictions & Measurements** | 25% | Written predictions match measured voltages within expected tolerance; units accurate | Minor math slip; accurate measurements recorded | Missing predictions or inability to explain discrepancies |
| **Code & Theory Explanation** | 20% | Accurately cites NEC articles and explains *why* each step matters | Understands procedure with minor prompting on NEC section | Cannot explain purpose of X0 bond, tap direction, or winding layout |

---

## Worked Reference Key — 75 kVA Transformer Sizing (Unit 5 / Worksheet 5)

**Scenario:** 75 kVA, 3-phase dry-type transformer, **480 V Delta Primary** → **208Y/120 V Secondary**, 75 °C copper conductors, primary + secondary overcurrent protection.

| Step | Formula / NEC 2023 Reference | Calculation | Verified Result |
| --- | --- | --- | --- |
| 1. Primary FLA | $I_p = \frac{\text{kVA} \times 1000}{V_p \times 1.732}$ | $\frac{75{,}000}{480 \times 1.732} = \frac{75{,}000}{831.36}$ | **90.2 A** |
| 2. Secondary FLA | $I_s = \frac{\text{kVA} \times 1000}{V_s \times 1.732}$ | $\frac{75{,}000}{208 \times 1.732} = \frac{75{,}000}{360.26}$ | **208.2 A** |
| 3. Primary OCPD | NEC Table 450.3(B) (125% baseline; up to 250% max w/ secondary protection) & NEC 240.6(A) | $90.2 \times 1.25 = 112.8\text{ A}$ → next standard size up | **125 A** *(up to 225 A max at 250% if inrush requires, no round-up above 225.5 A)* |
| 4. Primary Conductors | NEC 240.4 & Table 310.16 (75 °C Cu) | Must be protected by 125 A OCPD (1 AWG Cu = 130 A @ 75 °C; or 2 AWG Cu = 115 A permitted under 240.4(B) if load ≤ 115 A and not a tap) | **1 AWG Cu** (130 A @ 75 °C, conservative & unambiguous) |
| 5. Secondary OCPD | NEC Table 450.3(B) (125%, ≥ 9 A → next standard size up per 240.6(A)) | $208.2 \times 1.25 = 260.3\text{ A}$ → next standard size up | **300 A** |
| 6. Secondary Conductors | NEC 240.21(C) & Table 310.16 (75 °C Cu) — tap rules require ampacity ≥ OCPD rating | Need ≥ 300 A (300 kcmil = 285 A ❌; 350 kcmil = 310 A ✅) | **350 kcmil Cu** (310 A @ 75 °C) |
| 7. GEC (to electrode) | NEC 250.30(A)(5) & Table 250.66 (based on 350 kcmil Cu derived phase conductors) | Over 3/0 through 350 kcmil Cu → **2 AWG Cu** | **2 AWG Cu** |
| 8. SBJ / SSBJ | NEC 250.30(A)(1)–(2) & Table 250.102(C)(1) (based on 350 kcmil Cu) | Over 3/0 through 350 kcmil Cu → **2 AWG Cu** | **2 AWG Cu** |

> [!note] Teaching Note on NEC 2023 Table 250.66 vs. Table 250.102(C)(1)
> For 350 kcmil Cu derived phase conductors, both Table 250.66 (GEC) and Table 250.102(C)(1) (SBJ/SSBJ) yield **2 AWG Cu**. Remind students that above 1100 kcmil Cu (parallel conductors), GEC caps at 3/0 AWG Cu in Table 250.66, whereas SBJ/SSBJ must scale at **12.5%** of the total derived phase conductor area per Table 250.102(C)(1) — so citing the *right* table still matters!

---

## Quick Key — Quiz 1 Concept Checks

1. **Primary vs. Secondary Markings:** `H` = High-voltage (typically primary); `X` = Low-voltage (typically secondary); `X0` = Secondary neutral (wye star point or single-phase 120/240 V center tap).
2. **Additive vs. Subtractive Polarity:** Looking at the high-voltage side (`H1` on left): if `X1` is directly across from `H1` → **Subtractive** (standard for >200 kVA or >8,660 V). If `X1` is diagonally opposite `H1` → **Additive**.
3. **Impedance (%Z):** Percentage of rated primary voltage needed to circulate rated full-load current with the secondary bolted short. Lower %Z = higher available fault current ($I_{\text{sc}} \approx \frac{\text{FLA}}{\%Z / 100}$).
4. **Tap Direction Rule:** Supply voltage high → select higher-voltage primary tap (+2.5% / +5% FCAN) → adds primary turns → lowers secondary voltage.
5. **Double-Bonding Fault:** Bonding neutral at both the transformer X0 and the downstream panel creates parallel neutral return paths through the EGC/raceway/building steel, violating **NEC 250.30(A)(1)** and **NEC 250.6** (objectionable current).
