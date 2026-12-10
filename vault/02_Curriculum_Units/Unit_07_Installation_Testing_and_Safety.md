---
type: unit
unit: 7
title: Installation, Testing and Safety
audience:
  - student
  - instructor
nec_refs:
  - NEC 450.9
  - NEC 450.13
  - NEC 110.26
  - NFPA 70E
shop_floor_companion: "[[Testing_Commissioning_and_Troubleshooting]]"
linked_assessment: "[[Assessment_06_Final_Practical_and_Written_Exam]]"
safety_critical: true
tags:
  - unit-7
  - installation
  - testing
  - commissioning
  - safety-critical
  - loto
  - megger
  - nec-450
---

# Unit 7 — Installation, Testing & Safety

[[Unit_06_Transformer_Configurations|← Unit 6]] · [[00_Home|🏠 Home]] · Shop Floor: [[Testing_Commissioning_and_Troubleshooting|Commissioning & Troubleshooting]]

> [!danger] Energized Work & LOTO Policy (NFPA 70E)
> Establish an **Electrically Safe Work Condition (ESWC)** before any physical work: Identify all sources → Open disconnects → Apply personal LOTO → Verify zero energy via **Live–Dead–Live** with a rated CAT III/IV meter → Ground if required. Live voltage checks require **appropriate NFPA 70E PPE** and **direct instructor supervision**.

---

## Learning Objectives

- Verify code-compliant transformer location, ventilation (**NEC 450.9**), accessibility (**NEC 450.13**), and working space clearances (**NEC 110.26**).
- Apply **Lock Out / Tag Out (LOTO)** and **NFPA 70E** fundamentals during installation and maintenance.
- Perform and interpret **insulation resistance (Megger)**, **turns-ratio (TTR)**, and **polarity** tests.
- Execute a complete **commissioning checklist** and systematically troubleshoot abnormal voltage, noise, or thermal symptoms.

---

## 1. Location, Ventilation & Clearances (NEC 450.9, 450.13, 110.26)

| Code Section | Requirement | Shop-Floor Verification Check |
| --- | --- | --- |
| **NEC 450.9 — Ventilation** | Adequate airflow to dispose of transformer heat losses without exceeding temperature rating; ventilating openings must **not be blocked** by walls or obstructions | Check nameplate minimum clearance (typically **6 in.** from walls/obstructions on ventilated sides — verify manufacturer label!) |
| **NEC 450.13 — Accessibility** | Transformers must be **readily accessible** to qualified personnel for inspection and maintenance (exceptions for dry-type ≤ 50 kVA in hollow spaces or > 1000 V / special vaults) | Verify cover panels can be opened and nameplate can be read without tearing down ceilings or moving permanent equipment |
| **NEC 110.26 — Working Space** | Safe working clearance in front of equipment likely to require examination/adjustment while energized (typically **30 in. wide**, **6.5 ft high**, and **3 ft – 4 ft deep** per Table 110.26(A)(1) Condition 1/2/3) | Confirm dedicated clearance in front of transformer access panel and disconnects — **never use transformer room as storage!** |

---

## 2. LOTO & NFPA 70E Essentials

### 6-Step Electrically Safe Work Condition (ESWC)
1. **Determine** all possible electrical supply sources (don't forget **backfeed** from a secondary generator, tie breaker, or UPS!).
2. **Interrupt** load current, then open disconnecting device(s) for each source.
3. **Visually verify** (where possible) all blades are fully open or draw-out breakers are withdrawn.
4. **Apply LOTO** devices (personal lock + danger tag) in accordance with documented procedure.
5. **Test for absence of voltage** using **Live–Dead–Live** (test meter on known live source → test phase-to-phase and phase-to-ground on target → re-test meter on known live source).
6. **Verify** stored energy is discharged (critical after Megger testing — discharge windings to ground!).

---

## 3. Core Pre-Energization Tests

### A. Insulation Resistance Test ("Megger")
- **Purpose:** Verify winding insulation integrity (no moisture, carbon tracking, or pinched leads against core/enclosure) **before** energizing.
- **Test Points (De-energized, leads disconnected, X0 SBJ temporarily lifted!):**
  1. Primary (`H`) shorted together → **Ground** (enclosure/core)
  2. Secondary (`X`) shorted together → **Ground** (enclosure/core)
  3. Primary (`H`) shorted together → **Secondary (`X`) shorted together**
- **Typical Test Voltage:** `500 V DC` or `1000 V DC` (per manufacturer/NETA guidelines for ≤ 600 V windings).
- **Acceptance Rule of Thumb:** Look for high, steady readings (typically **≥ 100 MΩ** for new dry-type 600 V class; follow manufacturer/NETA ATS Table 100.5 specs). **Always discharge windings to ground after testing!**

> [!warning] Lift `X0` SBJ Before Meggering!
> If you leave the **System Bonding Jumper** connected while meggering Secondary-to-Ground, your Megger will read **0 Ω** (dead short to ground) because `X0` is intentionally bolted to the ground bus! Reinstall and torque the SBJ immediately after testing!

### B. Transformer Turns Ratio (TTR) Test
- **Purpose:** Confirm actual voltage ratio matches nameplate within **±0.5%** across all phases and selected tap positions; detects shorted turns or mismatched taps.
- **Shop-Floor Method:** Dedicated TTR meter OR controlled low-voltage AC excitation on primary (`H`) while measuring exact ratio $V_p / V_s$ on secondary (`X`).

### C. Polarity Check (Additive vs. Subtractive)
- Jumper `H1` to the adjacent secondary terminal (`X1` or `X2`), apply low-voltage AC across `H1–H2`, and measure voltage across the remaining two terminals (`H2` to opposite `X`):
  - Reading **< $V_p$** → **Subtractive** polarity (`X1` adjacent to `H1`).
  - Reading **> $V_p$** → **Additive** polarity (`X1` diagonal to `H1`).

---

## 4. Commissioning & Troubleshooting Overview

Use [[Testing_Commissioning_and_Troubleshooting|Testing, Commissioning & Troubleshooting]] directly on the shop floor. Core commissioning checks before closing secondary loads:
- [ ] Nameplate matches job specs; shipping bolts loosened on vibration isolation pads (dry-type hum!).
- [ ] All lugs, tap links, and ground/bonding jumpers properly torqued and paint-marked.
- [ ] Single-point `X0` SBJ verified; GEC & SSBJ landed and continuous.
- [ ] Insulation resistance & continuity checks passed.
- [ ] No-load secondary voltages (`L–L`, `L–N`, `L–G`, `N–G`) verified within tolerance and balanced across all 3 phases.
- [ ] Phase rotation verified before energizing 3Φ motors.

---

## Self-Check Questions

1. Why must you temporarily disconnect the `X0` System Bonding Jumper before running a Secondary-to-Ground Megger test, and what critical step must immediately follow?
2. What is the **Live–Dead–Live** verification sequence, and why is the second "Live" test mandatory?
3. A newly installed 75 kVA dry-type transformer produces loud metallic buzzing and vibration. What physical installation step is commonly missed during commissioning?
4. Name the three NEC sections governing transformer ventilation, accessibility, and working space clearances.

> [!info]- Instructor Teaching Notes
> - **Practical Demo:** Demonstrate the **Live–Dead–Live** sequence with a proving unit, then intentionally simulate a blown meter fuse or dead lead to show why skipping the second "Live" test can be fatal.
> - **Shipping Bolt Tip:** Show students the rubber vibration-isolation pads and shipping hold-down bolts inside a real dry-type transformer base — forgetting to loosen shipping bolts is one of the #1 real-world callbacks!
> - **Capstone:** This unit feeds directly into [[Assessment_06_Final_Practical_and_Written_Exam|Assessment 6 — Final Practical & Written Exam (30%)]].
