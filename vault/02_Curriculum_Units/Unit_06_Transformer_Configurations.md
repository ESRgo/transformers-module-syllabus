---
type: unit
unit: 6
title: Transformer Configurations
audience:
  - student
  - instructor
nec_refs:
  - NEC 110.15
  - NEC 210.9
  - NEC 215.11
  - NEC 450.4
  - NEC 408.3(E)
shop_floor_companion: "[[Terminal_Markings_and_Wiring_Cards]]"
linked_assessment: "[[Assessment_06_Final_Practical_and_Written_Exam]]"
tags:
  - unit-6
  - configurations
  - delta-wye
  - high-leg
  - open-delta
  - buck-boost
  - autotransformer
---

# Unit 6 — Transformer Configurations

[[Unit_05_Conductors_and_OCPD_Sizing|← Unit 5]] · [[00_Home|🏠 Home]] · [[Unit_07_Installation_Testing_and_Safety|Unit 7 →]] · Shop Floor: [[Terminal_Markings_and_Wiring_Cards|Wiring Cards]]

---

## Learning Objectives

- Compare the electrical behavior, voltage relationships, and ideal applications of 8 common transformer configurations.
- Identify the **30° phase shift** in delta–wye transformers and explain why delta primaries trap third-harmonic currents.
- Identify and safely mark a **high-leg (wild-leg) delta** (**NEC 110.15** — orange marking, ~208 V to ground).
- Explain **open-delta (V–V)** 57.7% capacity derating, **buck-boost** autotransformer sizing, and **NEC 210.9 / 215.11 / 450.4** autotransformer limits.

---

## 1. Master Configuration Comparison Table

| Configuration | Typical Use | Voltage / Math Key | Critical Shop-Floor Points |
| --- | --- | --- | --- |
| **Single-Phase (`H1–H2 / X1–X4`)** | Residential / light commercial `120/240 V` or `120 V` | Series = `240 V` w/ `X0`; Parallel = `120 V` @ 2× current | Verify odd-to-odd / even-to-even for parallel; `X2–X3` for series ([[Unit_02_Terminal_Markings\|Unit 2]]) |
| **Delta–Wye (`Δ–Y`)** | `480 V → 208Y/120 V` commercial building distribution | $V_{LL} = \sqrt{3} \times V_{LN}$ (`208 = 1.732 × 120`) | **Most common dry-type!** `30°` phase shift; `X0` grounded SDS; Δ primary traps 3rd harmonics; **always requires secondary OCPD** |
| **Wye–Wye (`Y–Y`)** | Utility distribution & high-voltage transmission | $V_{LL} = \sqrt{3} \times V_{LN}$ on both sides | `0°` phase shift; third-harmonic voltage distortion & neutral shift if neutrals are floating — **neutrals must be solidly grounded** |
| **Delta–Delta (`Δ–Δ`)** | Industrial 3-wire power & motor loads (`480 V → 240 V`) | $V_{\text{phase}} = V_{\text{line}}$, $I_{\text{line}} = \sqrt{3} \times I_{\text{coil}}$ | `0°` phase shift; **no neutral** unless center-tapped (becomes high-leg Δ); can be corner-grounded or ungrounded |
| **High-Leg (Wild-Leg) Delta** | Older commercial `240/120 V` 4-wire (3Φ motors + 120 V lighting) | `A–N = 120 V`, `C–N = 120 V`, **`B–N = 208 V`** ($120 \times \sqrt{3}$) | **NEC 110.15:** High leg MUST be **orange** (or durable effective marking); normally **B-phase** per NEC 408.3(E). **NEVER connect 120 V loads to the high leg!** |
| **Open-Delta (`V–V`)** | Emergency operation after losing 1 unit of a 3-unit Δ–Δ bank, or light 3Φ loads | Capacity = **57.7%** ($\frac{1}{\sqrt{3}}$) of a full 3-transformer closed Δ–Δ bank (86.6% of the 2 remaining units' sum) | Only **2 transformers** provide 3-phase output; watch for voltage unbalance under heavy load |
| **Buck-Boost** | Small ±5% to ±20% voltage corrections (e.g., `208 V ↔ 230/240 V` for HVAC/machinery) | Wired as an **autotransformer**; effective load kVA can be **5×–10×** nameplate kVA! | **No galvanic isolation**; does **NOT** create a neutral (`X0`); size by boost/buck voltage % — not full load kVA |
| **Autotransformer** | Voltage conversion / reduced-voltage motor starting without isolation | Single shared winding (common + series sections) | **NEC 210.9** (branch circuits must share grounded conductor), **NEC 215.11** (feeders), **NEC 450.4** (OCPD ≤ 125% of rated input current) |

---

## 2. Deep-Dive Highlights

### Delta–Wye (`Δ–Y`): The Workhorse of Commercial Construction
- **Why it dominates:** Supplies both **208 V 3Φ** (equipment/motors) and **120 V 1Φ** (receptacles/lighting) from a single 480 V 3-wire feeder.
- **Harmonic Advantage:** Triplen (3rd, 9th, 15th) harmonic currents from modern LED drivers and computers circulate harmlessly inside the closed delta primary instead of polluting the upstream utility feeder.
- **30° Phase Shift:** Secondary line-to-line voltages are shifted 30° from primary line-to-line voltages → **NEVER parallel a Δ–Y transformer with a Δ–Δ or Y–Y transformer!**

### High-Leg Delta (`240/120 V`, 4-Wire) — NEC 110.15
```text
              B (High Leg — ORANGE!)
             / \
            /   \     B to N = 208 V (DO NOT put 120V loads here!)
           /     \    A to B = B to C = C to A = 240 V
          A---N---C   A to N = 120 V   |   C to N = 120 V
              |
           Grounded
```

> [!danger] High-Leg Equipment Killer
> Plugging a 120 V lighting circuit or receptacle onto the **B-phase (orange high leg)** delivers **208 V** to 120 V equipment and instantly destroys it. Always meter **every phase-to-neutral** before landing single-pole breakers in an unfamiliar 240 V panel!

### Open-Delta (`V–V`) Capacity Math
Suppose three `50 kVA` single-phase transformers form a closed `150 kVA` Δ–Δ bank. If one transformer fails and is removed (leaving two `50 kVA` units wired open-delta):
- Total remaining nameplate sum = $50 + 50 = 100\text{ kVA}$
- Usable 3-phase capacity = $150 \times 0.577 = \mathbf{86.6\text{ kVA}}$ (which is also $100 \times 0.866 = \mathbf{86.6\text{ kVA}}$).

### Buck-Boost & Autotransformers — NEC 210.9, 215.11, 450.4
- Because an autotransformer shares a continuous electrical path between input and output, it is **NOT** a separately derived system — **do NOT install a new SBJ/GEC** on the output!
- **NEC 210.9 & 215.11:** Branch circuits and feeders derived from autotransformers require a **grounded conductor electrically connected to the supply system's grounded conductor** (except listed exceptions like boosting 208 V → 240 V 2-wire without a neutral).

---

## Self-Check Questions

1. Why can you **never** parallel a Δ–Y transformer with a Δ–Δ transformer of the exact same voltage ratio?
2. On a 240/120 V 4-wire high-leg delta system, what voltage do you measure from the orange phase to neutral? Which NEC section requires orange identification?
3. Three 25 kVA transformers operate in a closed Δ–Δ bank (75 kVA total). One unit fails and you rewire as open-delta. What is the maximum 3-phase kVA capacity?
4. Why is a buck-boost transformer **not** treated as a separately derived system under NEC 250.30?

> [!info]- Instructor Teaching Notes
> - **Visual Aid:** Sketch the high-leg delta equilateral triangle on the whiteboard and derive $120 \times \sqrt{3} = 207.8\text{ V}$ using the altitude of a triangle — students remember it forever once they see the geometry.
> - **Practical Question for Class:** Ask *"If a customer has 208 V 3-wire and buys a 230 V single-phase compressor, should we install a full isolation transformer or a buck-boost?"* Walk through cost, size, lack of isolation, and NEC 210.9/215.11 compliance.
> - **Companion Reference:** Point students to [[Terminal_Markings_and_Wiring_Cards|Terminal Markings & Wiring Cards]].
