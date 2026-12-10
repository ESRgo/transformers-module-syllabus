---
type: lab
assessment_number: 2
weight: 15%
audience:
  - student
  - instructor
linked_units:
  - "[[Unit_02_Terminal_Markings]]"
shop_floor_companion: "[[Terminal_Markings_and_Wiring_Cards]]"
safety_critical: true
tags:
  - lab
  - unit-2
  - single-phase
  - series-parallel
  - safety-critical
---

# Lab 2 — Single-Phase Series & Parallel Connections (15%)

Back to [[Labs_and_Assessments_Hub|🧪 Labs & Assessments Hub]] · Theory: [[Unit_02_Terminal_Markings|Unit 2]] · Field Card: [[Terminal_Markings_and_Wiring_Cards|Wiring Cards]]

> [!danger] Mandatory Lab Safety & Instructor Hold Points
> - Apply **LOTO** and verify **zero energy (Live–Dead–Live)** before wiring or re-configuring jumpers.
> - **DO NOT ENERGIZE** until your instructor inspects and signs the **Stage 1 Dead Check** for BOTH Part 1 and Part 2. Reversing a parallel jumper creates a **direct dead short**!

---

## Objective

Wire a single-phase dual-winding (`X1–X4`) transformer trainer in both **Series (120/240 V or trainer-scaled equivalent)** and **Parallel (120 V or trainer-scaled equivalent)** configurations, predict secondary voltages before energizing, and verify measurements under supervision.

## Required Equipment
- Single-phase dual-secondary transformer trainer (`H1–H2` / `X1–X4`)
- Insulated lab jumpers · Personal LOTO lock & tag · NFPA 70E PPE · CAT III/IV DMM

---

## Step 1: De-Energized Winding Identification (Ohmmeter Check)

With trainer **de-energized and locked out**:
1. Record trainer nameplate ratings (use [[Transformer_Nameplate_Log_Template|Nameplate Log Template]]).
2. Measure resistance between every pair of secondary terminals to confirm internal coil pairs:
   - `X1 – X2`: ______ Ω *(expected: low Ω continuity)*
   - `X3 – X4`: ______ Ω *(expected: low Ω continuity)*
   - `X1 – X3`: ______ Ω *(expected: OL / infinite)*
   - `X2 – X4`: ______ Ω *(expected: OL / infinite)*

---

## Step 2: Series Connection (Dual-Voltage w/ Center Tap `X0`)

1. Annotate your connection diagram showing jumper **`X2` to `X3`** (`X0` neutral).
2. Write your **predicted voltages** below BEFORE calling the instructor.
3. Install jumper **`X2–X3`** while de-energized.
4. **🛑 INSTRUCTOR STAGE 1 DEAD CHECK SIGN-OFF:** ______________________
5. Under instructor supervision, remove LOTO, energize primary, and record measurements:

| Test Points | Predicted (V AC) | Measured (V AC) | Pass / Notes |
| --- | :---: | :---: | --- |
| Primary `H1 – H2` | | | |
| Secondary `X1 – X4` (Full Series) | | | |
| Secondary `X1 – X0` (`X2/X3`) | | | |
| Secondary `X4 – X0` (`X2/X3`) | | | |

6. **De-energize, apply LOTO, and verify Live–Dead–Live = 0 V** before moving to Step 3!

---

## Step 3: Parallel Connection (Single-Voltage, Double Current Capacity)

1. Annotate your diagram showing jumpers **`X1` to `X3`** and **`X2` to `X4`**.
2. Confirm with your ohmmeter that `X1–X3` and `X2–X4` match the nameplate parallel diagram.
3. **🛑 INSTRUCTOR STAGE 1 DEAD CHECK SIGN-OFF:** ______________________
4. Under instructor supervision, remove LOTO, energize primary, and record measurements:

| Test Points | Predicted (V AC) | Measured (V AC) | Pass / Notes |
| --- | :---: | :---: | --- |
| Primary `H1 – H2` | | | |
| Secondary `(X1+X3) – (X2+X4)` | | | |

5. De-energize, apply LOTO, remove jumpers, and restore trainer to safe state.

---

## Post-Lab Questions (Submit with [[Student_Lab_Report_Template|Lab Report]])

1. Compare your predicted vs. measured voltages. Account for any minor difference (e.g., actual supply voltage slightly above/below nominal).
2. In the parallel connection, why does available secondary **current** double while voltage stays equal to a single winding?
3. Explain what electrically happens inside the windings if someone connects `X1–X4` and `X2–X3` in parallel.
