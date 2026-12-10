---
type: unit
unit: 4
title: Primary Taps (FCAN / FCBN)
audience:
  - student
  - instructor
nec_refs:
  - NEC 450.11
  - NFPA 70E
shop_floor_companion: "[[Tap_Setting_Field_Guide]]"
linked_assessment: "[[Lab_04_Primary_Taps_and_Voltage_Measurement]]"
safety_critical: true
tags:
  - unit-4
  - taps
  - fcan
  - fcbn
  - loto
  - safety-critical
---

# Unit 4 — Primary Taps (`FCAN` / `FCBN`)

[[Unit_03_Grounding_and_Bonding_X0|← Unit 3]] · [[00_Home|🏠 Home]] · [[Unit_05_Conductors_and_OCPD_Sizing|Unit 5 →]] · Shop Floor: [[Tap_Setting_Field_Guide|Tap Field Guide]]

> [!danger] Never Change Taps Energized!
> Dry-type distribution transformers have **de-energized tap changers (DETC)** — physical bolted links or jumper wires on the primary coils. **Always de-energize, apply LOTO, and verify zero voltage (Live–Dead–Live)** before touching any tap link.

---

## Learning Objectives

- Explain the purpose of primary taps for correcting chronically high or low incoming utility voltage.
- Decode **FCAN** (Full Capacity Above Normal) and **FCBN** (Full Capacity Below Normal) tap schedules (e.g., `±2 × 2.5%` or `2 FCAN / 4 FCBN @ 2.5%`).
- Predict accurately whether moving a primary tap **raises** or **lowers** secondary voltage.
- Execute a safe, repeatable LOTO tap-change procedure identically across all three phases.

---

## 1. Why Taps Exist & What `FCAN` / `FCBN` Mean

Utility voltage at a facility is rarely an exact textbook 480.0 V — long feeders or lightly loaded grid sections often deliver 465 V or 495 V. **Primary taps** let you adjust the active number of primary turns ($N_p$) so the secondary still outputs nominal voltage (e.g., 208Y/120 V).

- **FCAN — Full Capacity Above Normal:** Taps rated for incoming supply voltage **above** nominal (e.g., `+2.5%`, `+5%`) while still carrying 100% of rated kVA.
- **FCBN — Full Capacity Below Normal:** Taps rated for incoming supply voltage **below** nominal (e.g., `-2.5%`, `-5%`, `-7.5%`, `-10%`) while still carrying 100% of rated kVA.

### Example Tap Schedule — 480 V Nominal Primary (`±2 × 2.5%`)

| Tap Position | Percent of Nominal | Rated Incoming Primary Voltage | Active Primary Turns ($N_p$) | Effect on Secondary Voltage (for fixed incoming $V_p$) |
| :---: | :---: | :---: | :---: | --- |
| **Tap 1** | `+5.0%` (2 FCAN) | **504 V** | Most turns | **Lowers** secondary by ~5% |
| **Tap 2** | `+2.5%` (1 FCAN) | **492 V** | More turns | **Lowers** secondary by ~2.5% |
| **Tap 3** | **`0%` (Nominal)** | **480 V** | Nominal turns | Nominal output |
| **Tap 4** | `-2.5%` (1 FCBN) | **468 V** | Fewer turns | **Raises** secondary by ~2.5% |
| **Tap 5** | `-5.0%` (2 FCBN) | **456 V** | Fewest turns | **Raises** secondary by ~5% |

---

## 2. The Golden Shop-Floor Rule (Never Get It Backward!)

Because $V_s = V_p \times \frac{N_s}{N_p}$, primary turns ($N_p$) are in the **denominator**:

- **Adding primary turns** (+2.5% / +5% tap) → **LOWERS** secondary voltage.
- **Removing primary turns** (-2.5% / -5% tap) → **RAISES** secondary voltage.

> [!tip] Easiest Mnemonic in the Trade
> **"Match the tap to the incoming primary voltage!"**
> - Incoming primary reads **492 V** (+2.5% high) → Set tap to **492 V (+2.5% / Tap 2)** → Secondary drops back to **208 V**!
> - Incoming primary reads **468 V** (-2.5% low) → Set tap to **468 V (-2.5% / Tap 4)** → Secondary rises back to **208 V**!

```mermaid
flowchart TD
    M["Measure Actual Primary Voltage (Vp)<br/>and Secondary Voltage (Vs)"] --> Q{"Is Secondary Voltage<br/>Too High or Too Low?"}
    Q -- "Too HIGH<br/>(Supply Vp is High)" --> H["Move to HIGHER-voltage tap<br/>(FCAN: +2.5% or +5%)<br/>Adds primary turns -> Lowers Vs"]
    Q -- "Too LOW<br/>(Supply Vp is Low)" --> L["Move to LOWER-voltage tap<br/>(FCBN: -2.5% or -5%)<br/>Removes primary turns -> Raises Vs"]
    H --> V["De-energize -> LOTO -> Move ALL 3 Phases Identically -> Verify!"]
    L --> V
```

---

## 3. Step-by-Step Safe Tap-Change Procedure

1. **Measure & Record Baseline:** Measure primary (`H1–H2`, `H2–H3`, `H3–H1`) and secondary (`X1–X2`, `X2–X3`, `X3–X1`, `X1–X0`, etc.) voltages under normal conditions.
2. **Calculate Target Tap:** Match the measured primary voltage to the closest nameplate tap rating (see [[Tap_Setting_Field_Guide|Tap Setting Field Guide]]).
3. **De-Energize & Apply LOTO:** Open primary disconnect (and secondary load disconnect), apply personal padlock + tag.
4. **Verify Zero Energy (Live–Dead–Live):** Test meter on known live source → verify 0 V phase-to-phase and phase-to-ground on both primary and secondary → re-test meter on known live source.
5. **Move Tap Links Identically on All Phases:** Move jumper/link on **Phase A, Phase B, and Phase C** to the **exact same tap number** per the nameplate chart. Torque hardware cleanly; confirm no dropped washers or tools inside the enclosure.
6. **Verify & Re-Energize:** Replace enclosure cover, clear personnel, remove LOTO, energize under supervision, and measure new secondary voltages to confirm prediction.

> [!warning] Critical Shop-Floor Trap: Mismatched Phase Taps
> Leaving Phase B on Tap 3 while Phases A and C are on Tap 4 creates **unbalanced secondary voltages**, circulating currents in delta windings, and motor overheating. Always double-check all three coils side-by-side before closing the cover!

---

## Self-Check Questions

1. A 480 V → 208Y/120 V transformer is currently on Tap 3 (nominal 480 V), and you measure 494 V incoming primary and 214 V secondary. Which tap brings the secondary closest to 208 V?
2. If you move primary tap links from Tap 3 (0%) to Tap 5 (-5% FCBN) with a steady 480 V supply, what happens to the secondary voltage?
3. Why does a transformer nameplate list taps as `2 FCAN, 4 FCBN` rather than simply "increase/decrease"?
4. What happens if only two of the three phases on a 3Φ transformer are moved to the new tap?

> [!info]- Instructor Teaching Notes
> - **Mental Model Check:** Students frequently think "+2.5% tap means +2.5% secondary voltage." Force them to calculate $V_s = V_{\text{actual}} \times \frac{V_{s,\text{rated}}}{V_{\text{tap}}}$ before touching the trainer in [[Lab_04_Primary_Taps_and_Voltage_Measurement|Lab 4]].
> - **Calculation Check:** Example with steady 480 V supply on Tap 4 (468 V rated): $V_s = 480 \times \frac{208}{468} = 213.3\text{ V}$ (~2.56% higher).
> - **Safety Emphasis:** Treat every tap change in Lab 4 as a full graded LOTO cycle.
