---
type: instructor-hub
audience:
  - instructor
module: ESRgo Transformers Module
nec_edition: "2023"
tags:
  - instructor
  - hub
  - curriculum
  - syllabus
---

# 🎓 Instructor Curriculum Hub

Back to [[00_Home|Home]] · Visual Overview: [[Curriculum_Map.canvas|Curriculum Map]]

> [!info] Purpose of This Hub
> Central control plane for delivering the **ESRgo Transformers Module**. Every unit note in `02_Curriculum_Units/` also contains a folded `Instructor Teaching Notes` callout at the bottom so you can teach directly from the same vault students use on the shop floor.

---

## Instructor Operations

| Guide | What It Covers |
| --- | --- |
| [[Pacing_and_Delivery_Guide\|Pacing & Delivery Guide]] | Session-by-session schedule, theory vs. bench-time split, learning outcomes alignment |
| [[Lab_Prep_and_Safety_Protocol\|Lab Prep & Safety Protocol]] | Pre-lab equipment setup, LOTO verification gates, NFPA 70E PPE checks, fault-insertion drills |
| [[Grading_Rubrics_and_Answer_Keys\|Grading Rubrics & Answer Keys]] | Assessment rubrics, pass/fail safety gates, worked 75 kVA sizing key, quiz answer keys |
| [[Lesson_Plan_Template\|Lesson Plan Template]] | Core Obsidian template for individual class sessions |

---

## Curriculum Matrix & Assessment Alignment

| Unit | Core Topic | Assessable Outcome | Linked Activity | Weight |
| --- | --- | --- | --- | :---: |
| [[Unit_01_Transformer_Fundamentals\|Unit 1]] | Fundamentals, kVA, Nameplate, Polarity | Interpret a nameplate and predict secondary voltage from turns ratio | [[Assessment_01_Nameplate_and_Terminals_Quiz\|Quiz 1]] | 10% |
| [[Unit_02_Terminal_Markings\|Unit 2]] | H1–H3, X1–X3, X0, X1–X4 Series/Parallel | Identify winding terminals; annotate & wire series vs. parallel secondary | [[Lab_02_Single_Phase_Series_Parallel\|Lab 2]] | 15% |
| [[Unit_03_Grounding_and_Bonding_X0\|Unit 3]] | Separately Derived Systems (NEC 250.30), X0 | Identify secondary neutral; install single-point SBJ, GEC & SSBJ | [[Lab_03_Delta_Wye_and_X0_Bonding\|Lab 3]] | 15% |
| [[Unit_04_Primary_Taps\|Unit 4]] | FCAN / FCBN Primary Taps | Use a tap schedule to predict and verify secondary voltage changes | [[Lab_04_Primary_Taps_and_Voltage_Measurement\|Lab 4]] | 10% |
| [[Unit_05_Conductors_and_OCPD_Sizing\|Unit 5]] | FLA, NEC 450.3(B), 240.21(C), 310.16, 250.66 | Size primary/secondary conductors, OCPD, SBJ, and GEC with code citations | [[Assessment_05_Sizing_Worksheet\|Worksheet 5]] | 20% |
| [[Unit_06_Transformer_Configurations\|Unit 6]] | 1Φ, Δ–Y, Y–Y, Δ–Δ, High-Leg, Open-Δ, Buck-Boost, Auto | Compare diagrams and justify configuration selection | [[Assessment_06_Final_Practical_and_Written_Exam\|Final Exam]] | 30% *(combined)* |
| [[Unit_07_Installation_Testing_and_Safety\|Unit 7]] | Clearances, LOTO, Megger, TTR, Commissioning | Demonstrate isolation verification, testing, and troubleshooting | [[Assessment_06_Final_Practical_and_Written_Exam\|Final Exam]] | *(included above)* |
| | | | **Total** | **100%** |

---

## Required Materials & Lab Readiness

- [ ] **NFPA 70 (NEC)** — locally adopted edition (reference basis: 2023 NEC)
- [ ] **NFPA 70E PPE** — safety glasses, voltage-rated gloves / leather protectors as required by arc-flash / shock boundary of lab trainers
- [ ] **Personal LOTO Kit** — individual padlock, hasp, and danger tag per student/team
- [ ] **Test Instruments** — CAT III / CAT IV digital multimeter (DMM), insulation resistance tester (Megger), clamp-on ammeter, phase rotation meter
- [ ] **Trainers** — single-phase dual-winding (H1–H4 / X1–X4) trainers and three-phase dry-type Δ–Y trainers with accessible primary taps
- [ ] **Calculators** — non-programmable or standard scientific calculators for sizing exams

---

## Mandatory Instructor Energization Hold Points

> [!warning] No Student Energizes Alone
> Every hands-on lab enforces **two hard instructor sign-off gates** before power is applied:
> 1. **Pre-Energization Dead Check:** Continuity/ohmmeter check across primary and secondary (no bolted short), verified X0 single-point bond, torque/tightness check, all tap links matched across A–B–C phases.
> 2. **Energization & Measurement Supervision:** Instructor verifies area clear, PPE worn, meter rated CAT III/IV and set to Volts AC (never Ohms/Amps!), and observes initial voltage verification.
