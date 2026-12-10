---
type: unit
unit: 2
title: "Terminal Markings: H, X, X0, X1–X4"
audience:
  - student
  - instructor
nec_refs:
  - NEC 450.11
shop_floor_companion: "[[Terminal_Markings_and_Wiring_Cards]]"
linked_assessment: "[[Lab_02_Single_Phase_Series_Parallel]]"
tags:
  - unit-2
  - terminals
  - x0
  - series-parallel
  - phase-rotation
---

# Unit 2 — Terminal Markings: H, X, X0, X1–X4

[[Unit_01_Transformer_Fundamentals|← Unit 1]] · [[00_Home|🏠 Home]] · [[Unit_03_Grounding_and_Bonding_X0|Unit 3 →]] · Shop Floor: [[Terminal_Markings_and_Wiring_Cards|Wiring Cards]]

---

## Learning Objectives

- Identify primary (`H1`, `H2`, `H3`) and secondary (`X1`, `X2`, `X3`) terminals from a nameplate and terminal block.
- Identify **X0** as the secondary neutral (wye star point or single-phase 120/240 V center tap).
- Wire single-phase dual-secondary leads (`X1–X4`) in **series (120/240 V)** and **parallel (120 V)** without shorting a winding.
- Maintain consistent terminal markings and **phase rotation** (`A–B–C` / `X1–X2–X3`) in the field.

---

## 1. Standard ANSI / NEMA Terminal Conventions

| Marking | Meaning | Notes |
| --- | --- | --- |
| **`H1, H2, H3`** | High-voltage (primary) terminals | `H1, H2` for 1Φ (or `H1–H4` dual-voltage primary); `H1, H2, H3` for 3Φ |
| **`X1, X2, X3`** | Low-voltage (secondary) terminals | `X1, X2` for 1Φ single winding; `X1–X4` for 1Φ dual secondary; `X1, X2, X3` for 3Φ |
| **`X0`** | Secondary **neutral** terminal | Center tap of 120/240 V 1Φ secondary, OR the common star point of a 3Φ wye (`208Y/120 V` or `480Y/277 V`) secondary |
| **`H0`** | Primary neutral terminal *(when present)* | Found on wye-primary transformers (e.g., Y–Y or Y–Δ) |

> [!important] High vs. Low — Not Always Input vs. Output!
> **`H`** always means **High-Voltage winding** and **`X`** always means **Low-Voltage winding**. In a standard step-down transformer, `H` is primary and `X` is secondary. In a step-up application (if listed/approved for reverse feed), `X` becomes the supply side — but the physical labels `H` and `X` never change.

---

## 2. Single-Phase Dual Secondary: `X1–X4` Series vs. Parallel

A standard single-phase dual-voltage secondary has **two 120 V windings**:
- Winding A: **`X1` — `X2`** (120 V)
- Winding B: **`X3` — `X4`** (120 V)

*(Always confirm the exact numbering on your transformer's nameplate — some manufacturers arrange terminals `X1–X3–X2–X4` physically on the block to make jumper bars simpler!)*

### Series Connection — **120/240 V, 3-Wire** (Double Voltage, Rated Current)
- Jumper **`X2` to `X3`** → this tied midpoint becomes **`X0` (Neutral)**.
- Line 1 (Hot A) = **`X1`**, Line 2 (Hot B) = **`X4`**.
- Measurements:
  - `X1` to `X4` = **240 V**
  - `X1` to `X0` = **120 V**
  - `X4` to `X0` = **120 V**

```text
  X1 (L1) o----[ 120V Coil ]----o X2
                                  |   <-- Jumper X2 to X3 = X0 (Neutral)
  X4 (L2) o----[ 120V Coil ]----o X3
```

### Parallel Connection — **120 V, 2-Wire** (Single Voltage, Double Current)
- Jumper **`X1` to `X3`** → Line (Hot).
- Jumper **`X2` to `X4`** → Neutral (`X0` / Grounded Conductor).
- Measurements:
  - `(X1+X3)` to `(X2+X4)` = **120 V** at **2× single-winding ampacity**.

```text
  L1 (Hot)     o---+---[ X1 -> 120V -> X2 ]---+---o Neutral
                   +---[ X3 -> 120V -> X4 ]---+
```

> [!danger] Deadly Parallel Mistake (Shorted Coils!)
> Connecting **`X1` to `X4`** and **`X2` to `X3`** puts the two 120 V coils in **parallel with opposite polarity** — driving 240 V directly into a zero-ohm closed loop! Always verify **odd-to-odd (`X1–X3`)** and **even-to-even (`X2–X4`)** for parallel, and **middle-to-middle (`X2–X3`)** for series — and **always verify against the nameplate diagram**.

---

## 3. Three-Phase Markings & Phase Rotation

- Standard phase sequence:
  - Primary: **Phase A → `H1`**, **Phase B → `H2`**, **Phase C → `H3`**
  - Secondary: **`X1` → Phase A**, **`X2` → Phase B**, **`X3` → Phase C**, **`X0` → Neutral**
- Keeping terminal markings consistent across panels and disconnects preserves **motor rotation** and makes future troubleshooting predictable.
- Verify phase rotation with a **phase rotation meter** before energizing three-phase motors, pumps, or compressors on a newly commissioned transformer.

---

## Self-Check Questions

1. What are the two windings on a standard single-phase `X1–X4` secondary?
2. Which jumper creates a 120/240 V center-tapped secondary, and where is `X0` located?
3. What happens if you connect `X1–X4` and `X2–X3` together on a dual 120 V secondary and energize the primary?
4. Why must phase sequence (`H1–H2–H3` / `X1–X2–X3`) be verified before turning over a three-phase transformer serving motor loads?

> [!info]- Instructor Teaching Notes
> - **Bench Drill:** Before handing out jumpers for [[Lab_02_Single_Phase_Series_Parallel|Lab 2]], have students use an ohmmeter on the dead trainer to prove which pairs are continuous coils (`X1–X2` and `X3–X4`) and verify infinite resistance between coils.
> - **Physical Layout Trap:** Point out how some terminal blocks physically order terminals `X1, X3, X2, X4` so parallel jumpers sit side-by-side. Teach students to read the **labels**, never assume left-to-right order.
> - **Companion Reference:** Point students to [[Terminal_Markings_and_Wiring_Cards|Terminal Markings & Wiring Cards]] for shop-floor use.
