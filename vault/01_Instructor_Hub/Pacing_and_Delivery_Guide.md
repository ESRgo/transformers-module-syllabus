---
type: instructor-guide
audience:
  - instructor
module: ESRgo Transformers Module
nec_edition: "2023"
tags:
  - instructor
  - pacing
  - curriculum
---

# Pacing & Delivery Guide

Back to [[Instructor_Dashboard|Instructor Dashboard]] · [[00_Home|Home]]

> [!note] Flexible Delivery Model
> This module is structured as **7 progressive blocks** (~28–35 total instructional hours depending on cohort experience and trainer availability). Split each block into roughly **40% theory/code walkthrough** and **60% shop-floor bench work**.

---

## Recommended Module Schedule

| Session / Block | Units Covered | Classroom Focus (Theory & NEC) | Shop-Floor Focus (Bench & Trainer) | Deliverable / Check |
| :---: | --- | --- | --- | --- |
| **Block 1** (3–4 hrs) | [[Unit_01_Transformer_Fundamentals\|Unit 1]] | Induction, turns/voltage/current ratios, kVA, %Z, losses, additive vs. subtractive polarity | Nameplate decoding walk-around on real dry-type units | Nameplate prediction exercise |
| **Block 2** (4–5 hrs) | [[Unit_02_Terminal_Markings\|Unit 2]] | H1–H3 vs. X1–X3, X0 center tap, X1–X4 series vs. parallel, phase rotation | [[Lab_02_Single_Phase_Series_Parallel\|Lab 2]]: Wire 1Φ secondary parallel (120 V) and series (120/240 V) | [[Assessment_01_Nameplate_and_Terminals_Quiz\|Quiz 1]] (10%) + Lab 2 (15%) |
| **Block 3** (4–5 hrs) | [[Unit_03_Grounding_and_Bonding_X0\|Unit 3]] | NEC 250.30 SDS rules, SBJ vs. GEC vs. SSBJ, single-point bond, NEC 250.6 objectionable current | [[Lab_03_Delta_Wye_and_X0_Bonding\|Lab 3]]: Wire Δ–Y trainer, install X0 SBJ, verify line-to-neutral & line-to-ground | Lab 3 (15%) |
| **Block 4** (3–4 hrs) | [[Unit_04_Primary_Taps\|Unit 4]] | FCAN / FCBN tap schedules, turns-ratio direction logic, LOTO tap-change procedure | [[Lab_04_Primary_Taps_and_Voltage_Measurement\|Lab 4]]: Predict & measure secondary voltages across tap positions | Lab 4 (10%) |
| **Block 5** (4–5 hrs) | [[Unit_05_Conductors_and_OCPD_Sizing\|Unit 5]] | FLA math, NEC 450.3(B), 240.6, 240.21(C) tap rules, Table 310.16, 250.66 & 250.102(C)(1) | Guided walkthrough of 75 kVA worked example + independent code lookups | [[Assessment_05_Sizing_Worksheet\|Sizing Worksheet]] (20%) |
| **Block 6** (4–5 hrs) | [[Unit_06_Transformer_Configurations\|Unit 6]] | Δ–Y, Y–Y, Δ–Δ, High-Leg Δ (NEC 110.15), Open-Δ (57.7%), Buck-Boost, Autotransformers | Diagram interpretation lab & trainer comparison of voltage vectors | Diagram justification check |
| **Block 7** (6–7 hrs) | [[Unit_07_Installation_Testing_and_Safety\|Unit 7]] + Review | Clearances (450.9, 450.13, 110.26), NFPA 70E, Megger/TTR/polarity, troubleshooting | Commissioning walkthrough + fault-finding drills + [[Assessment_06_Final_Practical_and_Written_Exam\|Final Exam]] | Written & Practical Final (30%) |

---

## Teaching Strategy by Audience Level

### First-Time Electrical Trainees
- Spend extra bench time on **Unit 2** (drawing out X1–X2 and X3–X4 coils with polarity dots before touching a jumper) — prevents 90% of dead-short mistakes.
- Reinforce the **single-point bonding** visual in **Unit 3** by tracing neutral return paths with colored whiteboard markers (normal path vs. parallel EGC path when double-bonded).
- In **Unit 4**, ban guessing on tap direction: make students state *"Supply is high → select higher-voltage tap → adds primary turns → lowers secondary voltage"* aloud before moving any link.

### Experienced Apprentices / Upskilling Technicians
- Accelerate Units 1–2 into a rapid diagnostic warm-up.
- Push deeper on **Unit 5** edge cases: 240.21(C)(2) vs. (C)(6) secondary tap limits, why 240.4(B) next-size-up does **not** apply to tap conductors, and 450.3(B) 250% primary OCPD when inrush trips 125%.
- Add fault-insertion troubleshooting stations in **Unit 7** (see [[Lab_Prep_and_Safety_Protocol|Lab Prep & Safety Protocol]]).

---

## Cross-Links
- [[Instructor_Dashboard|Instructor Dashboard]]
- [[Lab_Prep_and_Safety_Protocol|Lab Prep & Safety Protocol]]
- [[Grading_Rubrics_and_Answer_Keys|Grading Rubrics & Answer Keys]]
- [[Labs_and_Assessments_Hub|Labs & Assessments Hub]]
