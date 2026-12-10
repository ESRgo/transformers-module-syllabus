---
type: shop-floor-card
audience:
  - student
  - technician
nec_refs:
  - NEC 250.30
  - NEC 250.30(A)(1)
  - NEC 250.30(A)(2)
  - NEC 250.30(A)(5)
  - NEC 250.6
  - NEC 250.66
  - NEC 250.102(C)
parent_unit: "[[Unit_03_Grounding_and_Bonding_X0]]"
safety_critical: true
tags:
  - shop-floor
  - grounding
  - bonding
  - x0
  - nec-250
  - safety-critical
---

# ⏚ `X0` Grounding & Bonding Field Guide (NEC 250.30)

Back to [[Shop_Floor_Hub|⚡ Shop-Floor Hub]] · Theory: [[Unit_03_Grounding_and_Bonding_X0|Unit 3]] · Lab: [[Lab_03_Delta_Wye_and_X0_Bonding|Lab 3]]

> [!danger] The Single-Point Rule (Non-Negotiable!)
> Bond `X0` (secondary neutral) to the enclosure/EGC at **ONE point only** — either inside the **transformer** OR inside the **first secondary disconnecting means**. **NEVER BOTH!**

---

## Decision Flowchart: Where Does the SBJ Go?

```mermaid
flowchart TD
    S["Separately Derived System<br/>(Dry-Type 2-Winding Transformer)"] --> Q{"Where will you install the<br/>System Bonding Jumper (SBJ)?"}
    Q -- "Option A (Most Common):<br/>At the Transformer" --> A1["1. Bond X0 to Transformer Ground Bus (SBJ)<br/>2. Land GEC at Transformer (same point)<br/>3. Run SSBJ (or metallic raceway) to First Panel<br/>4. REMOVE green bonding screw in First Panel!"]
    Q -- "Option B:<br/>At the First Disconnect/Panel" --> B1["1. Keep X0 ISOLATED inside Transformer<br/>2. Run SSBJ from Transformer Can to First Disconnect<br/>3. Install SBJ & Land GEC at First Disconnect<br/>4. Keep all downstream subpanels isolated!"]
```

---

## Quick Verification Checklist (Before Energizing!)

- [ ] **SBJ installed at ONE single point** (sized from *secondary* phase conductors per **NEC Table 250.102(C)(1)**).
- [ ] **Downstream panel neutral bus isolated** from panel can if SBJ is at the transformer (remove factory green bonding screw!).
- [ ] **GEC landed** at the same point as the SBJ and connected to nearest effectively grounded structural steel, metal water pipe, or electrode (**NEC 250.30(A)(4)–(5)**, sized per **Table 250.66**).
- [ ] **SSBJ installed** between transformer enclosure and first secondary OCPD if using PVC/nonmetallic raceway or concentric knockouts (**NEC 250.30(A)(2)**, sized per **Table 250.102(C)(1)**).
- [ ] **Primary EGC landed** on the transformer enclosure ground bus (clears primary-to-case faults!).
- [ ] **Dead Continuity Test:** With primary & secondary de-energized, confirm `~0 Ω` between `X0` and transformer enclosure; confirm zero unintended parallel bond once secondary neutral is lifted at the panel!

---

## Live Voltage Sanity Check (After Supervised Energization)

| Meter Check | Good Reading (208Y/120 V) | Bad Reading — What It Means |
| --- | :---: | --- |
| `X0` to Ground | **`0 V`** *(or < 2 V under load)* | **> 5–50 V floating** → Missing/broken `X0` SBJ! |
| `X1 / X2 / X3` to Ground | **`120 V`** each (balanced) | **Unequal / drifting** (e.g., 70 V / 150 V) → Floating neutral (unbonded `X0`)! |
| Clamp Ammeter on EGC / Conduit (under load) | **`0 A`** | **Steady amps matching neutral load** → **Double-bonded neutral (NEC 250.6 violation)!** |

---

## Quick Sizing Reference (Copper — Common Secondary Sizes)

| Largest Derived Secondary Phase Conductor (Cu) | **GEC** (Table 250.66) | **SBJ / SSBJ** (Table 250.102(C)(1)) |
| --- | :---: | :---: |
| `2 AWG` or smaller | `8 AWG Cu` | `8 AWG Cu` |
| `1 AWG` or `1/0 AWG` | `6 AWG Cu` | `6 AWG Cu` |
| `2/0 AWG` or `3/0 AWG` | `4 AWG Cu` | `4 AWG Cu` |
| `Over 3/0` through `350 kcmil` | **`2 AWG Cu`** | **`2 AWG Cu`** |
| `Over 350` through `600 kcmil` | `1/0 AWG Cu` | `1/0 AWG Cu` |
| `Over 600` through `1100 kcmil` | `2/0 AWG Cu` | `2/0 AWG Cu` |
| `Over 1100 kcmil` *(parallel sets)* | `3/0 AWG Cu` *(max)* | **12.5%** of total phase circular mil area |

*Always verify final sizing against the adopted NEC edition and AHJ rules.*
