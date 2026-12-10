---
type: lab
assessment_number: 3
weight: 15%
audience:
  - student
  - instructor
linked_units:
  - "[[Unit_03_Grounding_and_Bonding_X0]]"
shop_floor_companion: "[[Grounding_and_Bonding_X0_Guide]]"
nec_refs:
  - NEC 250.30
  - NEC 250.30(A)(1)
  - NEC 250.30(A)(2)
  - NEC 250.30(A)(5)
  - NEC 250.6
safety_critical: true
tags:
  - lab
  - unit-3
  - delta-wye
  - x0
  - grounding
  - bonding
  - safety-critical
---

# Lab 3 — Delta–Wye Connection & `X0` Bonding (15%)

Back to [[Labs_and_Assessments_Hub|🧪 Labs & Assessments Hub]] · Theory: [[Unit_03_Grounding_and_Bonding_X0|Unit 3]] · Field Card: [[Grounding_and_Bonding_X0_Guide|X0 Bonding Guide]]

> [!danger] Mandatory Safety & Grounding Gate
> - Perform all primary, secondary, and grounding/bonding terminations with the trainer **de-energized, locked out, and verified zero voltage (Live–Dead–Live)**.
> - Verify **single-point bonding** before calling the instructor for the Stage 1 Dead Check.

---

## Objective

Wire a three-phase **Delta–Wye (`Δ–Y`)** transformer trainer, establish a code-compliant **separately derived system** (**NEC 250.30**) by installing the **System Bonding Jumper (SBJ)** on `X0`, GEC, and SSBJ, and verify balanced line-to-line, line-to-neutral, line-to-ground, and neutral-to-ground voltages.

## Required Equipment
- Three-phase dry-type `Δ–Y` transformer trainer + downstream simulated panelboard
- Conductors & green/bare bonding jumpers · Personal LOTO kit · NFPA 70E PPE · CAT III/IV DMM

---

## Procedure

### Part 1 — Marked-Up Diagram & Dead Wiring
1. Draw/annotate the complete `Δ–Y` wiring diagram showing:
   - Primary `H1, H2, H3` (Delta) + Primary EGC to enclosure ground bus
   - Secondary `X1, X2, X3` + **`X0`** (Wye neutral)
   - **SBJ** connecting `X0` to transformer enclosure ground bus (**single point!**)
   - **GEC** from bonded ground bus to simulated grounding electrode
   - **SSBJ** to downstream panelboard ground bus
   - **Downstream panelboard neutral bus ISOLATED** (green bonding screw REMOVED!)
2. With trainer **locked out & verified dead**, wire primary, secondary, SBJ, GEC, and SSBJ.
3. Run **De-Energized Continuity Checks** with DMM (Ohms):
   - `X0` to Transformer Ground Bus: ______ Ω *(expected: ~0 Ω)*
   - Transformer Ground Bus to Panel EGC Bus: ______ Ω *(expected: ~0 Ω)*
   - Lift secondary neutral temporarily at panel (or verify visually): confirm **no secondary bond** exists at the downstream panel!

**🛑 INSTRUCTOR STAGE 1 DEAD CHECK SIGN-OFF:** ______________________

### Part 2 — Supervised Energization & Voltage Verification
4. Under instructor supervision, remove LOTO, energize primary, and record all no-load voltages:

| Measurement | Predicted (V AC) | Measured (V AC) | Expected Relationship |
| --- | :---: | :---: | --- |
| `X1 – X2` (L–L) | | | $V_{LL} = \sqrt{3} \times V_{LN}$ |
| `X2 – X3` (L–L) | | | Balanced across phases |
| `X3 – X1` (L–L) | | | Balanced across phases |
| `X1 – X0` (L–N) | | | $V_{LN} = V_{LL} / 1.732$ |
| `X2 – X0` (L–N) | | | Balanced |
| `X3 – X0` (L–N) | | | Balanced |
| `X1 – G` (L–G) | | | Equals `X1 – X0` |
| `X2 – G` (L–G) | | | Equals `X2 – X0` |
| `X3 – G` (L–G) | | | Equals `X3 – X0` |
| **`X0 – G` (N–G)** | **0 V** | | **Must be ~0 V with SBJ installed!** |

5. De-energize, apply LOTO, verify zero voltage, and restore trainer as directed.

---

## Post-Lab Questions (Submit with Marked-Up Diagram)

1. Why did `X1–G`, `X2–G`, and `X3–G` match `X1–X0`, `X2–X0`, and `X3–X0`? What would you expect to read if the `X0` SBJ were missing?
2. Why did we ensure the downstream panelboard neutral bus was **isolated** from the panel enclosure? Cite the exact NEC 2023 section that prohibits parallel neutral current paths.
3. Which conductors (primary or derived secondary) determine the size of the GEC (**Table 250.66**) and SBJ/SSBJ (**Table 250.102(C)(1)**)?
