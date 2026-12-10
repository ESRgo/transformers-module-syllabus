---
type: unit
unit: 3
title: Grounding and Bonding the Secondary (X0)
audience:
  - student
  - instructor
nec_refs:
  - NEC 250.30
  - NEC 250.30(A)(1)
  - NEC 250.30(A)(2)
  - NEC 250.30(A)(5)
  - NEC 250.6
  - NEC 250.66
  - NEC 250.102(C)
shop_floor_companion: "[[Grounding_and_Bonding_X0_Guide]]"
linked_assessment: "[[Lab_03_Delta_Wye_and_X0_Bonding]]"
safety_critical: true
tags:
  - unit-3
  - grounding
  - bonding
  - x0
  - nec-250
  - safety-critical
---

# Unit 3 — Grounding & Bonding the Secondary (`X0`)

[[Unit_02_Terminal_Markings|← Unit 2]] · [[00_Home|🏠 Home]] · [[Unit_04_Primary_Taps|Unit 4 →]] · Shop Floor: [[Grounding_and_Bonding_X0_Guide|X0 Bonding Guide]]

> [!danger] Life-Safety Core Topic
> Improperly grounded or unbonded transformer secondaries will **fail to clear ground faults** (leaving enclosures energized at full phase voltage!). Double-bonded secondaries create **objectionable neutral current** on metal conduits, enclosures, and building steel (**NEC 250.6**). Master this unit completely.

---

## Learning Objectives

- Define a **separately derived system (SDS)** under **NEC 250.30** and explain why a standard dry-type transformer secondary qualifies.
- Correctly install and size the **System Bonding Jumper (SBJ)**, **Grounding Electrode Conductor (GEC)**, and **Supply-Side Bonding Jumper (SSBJ)**.
- Enforce the **single-point bonding rule** and explain how double-bonding creates objectionable current (**NEC 250.6**).
- Contrast grounded systems with ungrounded and impedance-grounded systems.

---

## 1. Why a Transformer Secondary Is a Separately Derived System (NEC 250.30)

A standard two-winding transformer transfers power strictly via a magnetic field — there is **no direct electrical connection** (no shared neutral conductor) between the primary and secondary windings. Because the secondary creates a brand-new electrical source, it is a **Separately Derived System (SDS)**.

Without bonding `X0` to the Equipment Grounding Conductor (EGC) and enclosure:
- A phase-to-enclosure ground fault has **no low-impedance return path back to `X0`**.
- The secondary overcurrent device **will not trip**!
- The secondary voltage floats unpredictably above earth ground.

---

## 2. The Three Key Grounding & Bonding Conductors

```mermaid
flowchart TB
    subgraph XFMR["Dry-Type Transformer Enclosure"]
        X0["X0 (Secondary Neutral)"]
        GB["Enclosure Ground Bus"]
        X0 -- "SBJ (Single Point!)<br/>NEC 250.30(A)(1)<br/>Table 250.102(C)(1)" --> GB
    end
    subgraph ELECTRODE["Grounding Electrode System"]
        GE["Building Steel / Water Pipe / Rod<br/>NEC 250.30(A)(4)"]
    end
    subgraph PANEL["First Secondary Panelboard"]
        NB["Isolated Neutral Bus<br/>(DO NOT BOND HERE!)"]
        EGB["Equipment Ground Bus<br/>(Bonded to Panel Can)"]
    end

    X0 -- "Grounded Conductor (Neutral)" --> NB
    GB -- "SSBJ (if nonmetallic raceway)<br/>NEC 250.30(A)(2) / Table 250.102(C)(1)" --> EGB
    GB -- "GEC<br/>NEC 250.30(A)(5)<br/>Table 250.66" --> GE
```

| Conductor | Acronym | Function | NEC 2023 Rule & Sizing Table |
| --- | :---: | --- | --- |
| **System Bonding Jumper** | **SBJ** | Bonds `X0` (neutral) to the EGC/enclosure at **ONE single point** (either at the transformer OR at the first disconnecting means — never both!) | **NEC 250.30(A)(1)** · Sized per **Table 250.102(C)(1)** |
| **Grounding Electrode Conductor** | **GEC** | Connects the bonded `X0`/ground bus to the nearest effectively grounded building structural metal, metal water pipe, or grounding electrode | **NEC 250.30(A)(5)** · Sized per **Table 250.66** |
| **Supply-Side Bonding Jumper** | **SSBJ** | Bonds non-current-carrying metal enclosures between the transformer and the first secondary OCPD (required in PVC/nonmetallic raceways or with concentric knockouts) | **NEC 250.30(A)(2)** · Sized per **Table 250.102(C)(1)** |

> [!note] Sizing Basis
> All three conductors (SBJ, GEC, SSBJ) are sized from the **derived ungrounded phase conductors** (the secondary phase conductors `X1–X3`), **NOT** the primary conductors! If secondary conductors are run in parallel, use the **total equivalent cross-sectional area** per phase.

---

## 3. The Single-Point Rule & Objectionable Current (NEC 250.6)

> [!warning] Most Common Field Mistake: Double Bonding
> If you install the **SBJ at the transformer `X0`** *and* leave the green **main bonding screw installed** in the downstream panelboard neutral bar:
> - Returning neutral current splits between the **white neutral wire** AND the **green EGC / metal conduit / building steel**.
> - This creates **objectionable current** on non-current-carrying metal parts (**NEC 250.6**), causing shock hazards, EMI/noise on electronics, heated conduits, and nuisance GFCI/GFP trips.
> - **Rule:** Bond `X0` at **the transformer** OR at **the first disconnect** — **NEVER BOTH**. If bonded at the transformer, the downstream panel neutral bar MUST be **isolated** from the panel enclosure!

---

## 4. Ungrounded & Impedance-Grounded Systems (Overview)

| System Type | Key Characteristics | Typical Use |
| --- | --- | --- |
| **Solidly Grounded** *(standard)* | `X0` solidly bonded to ground via SBJ & GEC. First ground fault draws high current and immediately trips OCPD. | Almost all commercial/institutional 208Y/120 V & 480Y/277 V systems |
| **Ungrounded** (NEC 250.21) | No intentional ground connection; **requires ground-fault detectors** to alarm on first fault (second fault = phase-to-phase short!). | Specialized industrial continuous processes |
| **High-Impedance Grounded** (NEC 250.36) | Resistor connected between `X0` and ground limits first ground-fault current (often 5–10 A) so process continues safely while maintenance locates the fault. Only allowed where **no line-to-neutral loads** are served and qualified personnel maintain the facility. | Critical industrial plants, data/process continuity |

---

## Self-Check Questions

1. Why is a standard 480 V Δ → 208Y/120 V transformer secondary classified as a separately derived system?
2. Which conductors determine the size of the GEC and SBJ — primary or secondary phase conductors?
3. What happens if you leave the bonding screw installed in a panel fed by a transformer that already has an SBJ on `X0`? Which NEC section does this violate?
4. What two places are allowed for installing the SBJ on a separately derived system?

> [!info]- Instructor Teaching Notes
> - **Whiteboard Exercise:** Draw a transformer + panel with **both** bonds installed. Ask students to trace current flowing back from a 120 V load on Phase A. Show visually how current splits across the conduit/EGC (Kirchhoff's Current Law).
> - **Lab Link:** In [[Lab_03_Delta_Wye_and_X0_Bonding|Lab 3]], have students measure `X1–G`, `X2–G`, `X3–G`, and `X0–G` **before** (instructor demo or predicted) vs. **after** installing the SBJ, and verify `X0–G ≈ 0 V` and `X1/X2/X3–G ≈ 120 V` (scaled to trainer voltage).
> - **Code Update Note:** Clarify NEC 2023 table distinction: **Table 250.66** governs GEC; **Table 250.102(C)(1)** governs SBJ and SSBJ.
