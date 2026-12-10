---
type: assessment
assessment_number: 6
weight: 30%
audience:
  - student
  - instructor
linked_units:
  - "[[Unit_01_Transformer_Fundamentals]]"
  - "[[Unit_02_Terminal_Markings]]"
  - "[[Unit_03_Grounding_and_Bonding_X0]]"
  - "[[Unit_04_Primary_Taps]]"
  - "[[Unit_05_Conductors_and_OCPD_Sizing]]"
  - "[[Unit_06_Transformer_Configurations]]"
  - "[[Unit_07_Installation_Testing_and_Safety]]"
shop_floor_companion: "[[Testing_Commissioning_and_Troubleshooting]]"
safety_critical: true
tags:
  - assessment
  - final-exam
  - practical
  - commissioning
  - troubleshooting
  - safety-critical
---

# Assessment 6 — Final Practical & Written Exam (30%)

Back to [[Labs_and_Assessments_Hub|🧪 Labs & Assessments Hub]] · Rubric: [[Grading_Rubrics_and_Answer_Keys|Grading Rubrics]] · Field Card: [[Testing_Commissioning_and_Troubleshooting|Commissioning & Troubleshooting]]

**Weight:** 30% of module grade (split **50% Written / 50% Shop-Floor Practical**, subject to the mandatory LOTO/NFPA 70E safety gate).

---

## Part 1 — Written Exam Blueprint (50% of Final)

| Domain | Unit Coverage | What You Must Demonstrate |
| --- | :---: | --- |
| **Fundamentals, Nameplates & Polarity** | Unit 1 | Turns/voltage/current ratio calculations, kVA vs. kW, `%Z` fault impact, additive vs. subtractive polarity |
| **Terminal Markings & Single-Phase Wiring** | Unit 2 | `H/X/X0` identification, `X1–X4` series vs. parallel diagrams, phase sequence |
| **Grounding & Bonding (`X0`)** | Unit 3 | NEC 250.30 SDS rules, SBJ vs. GEC vs. SSBJ, single-point rule, NEC 250.6 objectionable current |
| **Primary Taps (`FCAN` / `FCBN`)** | Unit 4 | Selecting correct tap for high/low supply voltage; predicting secondary voltage mathematically |
| **Conductors & OCPD Sizing** | Unit 5 | Full sizing sequence using NEC 450.3(B), 240.6, 240.21(C), Table 310.16, Table 250.66, Table 250.102(C)(1) |
| **Transformer Configurations** | Unit 6 | Comparing Δ–Y, Y–Y, Δ–Δ, High-Leg Δ (NEC 110.15), Open-Δ (57.7%), Buck-Boost, Autotransformers (210.9/215.11/450.4) |
| **Installation, Clearances & Testing** | Unit 7 | NEC 450.9, 450.13, 110.26, NFPA 70E ESWC, Megger (lifting `X0` SBJ!), TTR, commissioning steps |

---

## Part 2 — Shop-Floor Practical Exam Checklist (50% of Final)

> [!danger] Automatic Fail Safety Gate
> Any unsafe act — skipping LOTO, skipping **Live–Dead–Live**, attempting a tap/wiring change while energized, or energizing without instructor sign-off — immediately halts the practical exam.

### Practical Stations (Individual Demonstration)
1. **Station A — Safe Isolation & Pre-Test Verification (25%):**
   - [ ] Identify all energy sources, apply personal LOTO, and demonstrate **Live–Dead–Live** on a CAT III/IV meter.
   - [ ] Demonstrate how to safely prepare for a **Megger** test (verify dead, lift `X0` SBJ, explain `H–G`, `X–G`, `H–X` checks, discharge windings, **reinstall & torque SBJ**).
2. **Station B — Wiring, `X0` Bonding & Tap Setup (35%):**
   - [ ] Read assigned trainer nameplate and wire primary/secondary + single-point `X0` SBJ to specification.
   - [ ] Set primary tap links identically across all phases to match instructor-given incoming voltage scenario.
   - [ ] Pass **Instructor Stage 1 Dead Check** on first inspection.
3. **Station C — Supervised Commissioning & Live Measurements (20%):**
   - [ ] Energize under instructor supervision with proper PPE.
   - [ ] Measure & log `L–L`, `L–N`, `L–G`, and `X0–G` voltages; verify against written predictions and check phase rotation.
4. **Station D — Diagnostic Troubleshooting (20%):**
   - [ ] Diagnose one instructor-assigned fault (e.g., mismatched single-phase tap, unbonded floating `X0`, double-bonded neutral, or miswired diagram) using [[Testing_Commissioning_and_Troubleshooting|Commissioning & Troubleshooting]] logic and state the exact corrective action + NEC reference.
