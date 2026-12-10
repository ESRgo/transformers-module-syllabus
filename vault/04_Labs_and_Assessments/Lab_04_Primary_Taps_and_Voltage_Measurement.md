---
type: lab
assessment_number: 4
weight: 10%
audience:
  - student
  - instructor
linked_units:
  - "[[Unit_04_Primary_Taps]]"
shop_floor_companion: "[[Tap_Setting_Field_Guide]]"
safety_critical: true
tags:
  - lab
  - unit-4
  - taps
  - fcan
  - fcbn
  - loto
  - safety-critical
---

# Lab 4 — Changing Primary Taps & Measuring Voltage (10%)

Back to [[Labs_and_Assessments_Hub|🧪 Labs & Assessments Hub]] · Theory: [[Unit_04_Primary_Taps|Unit 4]] · Field Card: [[Tap_Setting_Field_Guide|Tap Field Guide]]

> [!danger] Zero-Tolerance LOTO Rule
> **NEVER** open the tap cover or touch a tap link while energized! Every single tap change in this lab requires a **full LOTO + Live–Dead–Live cycle** and **Instructor Stage 1 Dead Check** before re-energizing.

---

## Objective

Use a transformer's tap schedule to **predict** secondary output voltage across nominal, FCAN (+%), and FCBN (-%) primary tap settings, safely execute LOTO tap changes identically on all phases, and compare measured results against predictions.

---

## Procedure

### Step 1 — Baseline Measurement (Nominal `0%` Tap)
1. Confirm tap links are on the **Nominal (`0%`)** tap across all phases (de-energized check).
2. Under instructor supervision, energize and record baseline primary ($V_{p,\text{actual}}$) and secondary ($V_{s,\text{baseline}}$) voltages.

### Step 2 — Predict Before Touching Any Link!
Using the nameplate tap ratings and $V_{s,\text{pred}} = V_{p,\text{actual}} \times \frac{V_{s,\text{rated}}}{V_{\text{tap}}}$, complete the **Predicted** column for all three tap trials:

| Trial | Tap Setting | Rated Primary Tap Voltage | Predicted Secondary $V_{s}$ | Measured `X1–X2` | Measured `X2–X3` | Measured `X3–X1` | Measured `X1–X0` | % Diff |
| :---: | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **Nominal (`0%`)** | | | | | | | |
| **2** | **FCAN (`+2.5%` or `+5%`)** | | | | | | | |
| **3** | **FCBN (`-2.5%` or `-5%`)** | | | | | | | |

### Step 3 — Execute Trial 2 (FCAN) & Trial 3 (FCBN)
For **each** tap change:
1. [ ] De-energize primary disconnect; apply personal LOTO lock & tag.
2. [ ] Perform **Live–Dead–Live** check on CAT III/IV meter → confirm **0 V** across all terminals.
3. [ ] Move tap links to the target tap **identically on Phase A, Phase B, and Phase C**; torque cleanly.
4. [ ] **🛑 INSTRUCTOR STAGE 1 DEAD CHECK SIGN-OFF:** Trial 2: ___________ · Trial 3: ___________
5. [ ] Replace cover, remove LOTO, energize under instructor supervision, and log measured voltages.
6. [ ] After final trial, de-energize, LOTO, and **restore all 3 phases to Nominal (`0%`) tap** (or instructor-designated tap).

---

## Post-Lab Analysis Questions

1. When you moved from the **Nominal** tap to the **FCAN (+%)** tap, did the secondary voltage go **up** or **down**? Explain why using the turns-ratio formula $V_s = V_p \times \frac{N_s}{N_p}$.
2. On a jobsite with a 480 V nominal transformer, you measure **466 V** incoming on the primary and **202 V** on the 208 V secondary. Which tap (`FCAN` or `FCBN`, and what %) should you select to bring the secondary closest to 208 V?
3. What symptoms would appear on your voltmeter if you moved Phases A and C to the `-2.5%` tap but accidentally left Phase B on Nominal (`0%`)?
