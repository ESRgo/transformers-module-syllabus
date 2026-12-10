---
type: shop-floor-hub
audience:
  - student
  - technician
module: ESRgo Transformers Module
nec_edition: "2023"
safety_critical: true
tags:
  - shop-floor
  - hub
  - quick-reference
  - safety-critical
---

# ⚡ Shop-Floor Quick Reference Hub

Back to [[00_Home|🏠 Home]] · Visual Workflow: [[Shop_Floor_Workflow.canvas|🔧 Shop-Floor Workflow Canvas]]

> [!danger] Stop & Verify Before Touching Any Terminal
> 1. **LOTO applied** (personal lock & tag on primary & any backfeed source)
> 2. **Live–Dead–Live** verified on CAT III/IV meter (leads in **V / COM**, never **A**)
> 3. **Instructor Dead Check** signed off before energizing any lab trainer

---

## Rapid Field Cards (Tap to Jump)

| Card | When You Need To… |
| --- | --- |
| [[Terminal_Markings_and_Wiring_Cards\|🔌 Terminal Markings & Wiring Cards]] | Identify `H1–H3`, `X1–X3`, `X0`, wire `X1–X4` series vs. parallel, check Δ–Y / High-Leg Δ / Open-Δ |
| [[Grounding_and_Bonding_X0_Guide\|⏚ X0 Grounding & Bonding Guide]] | Bond `X0` at a single point (SBJ), route GEC & SSBJ, avoid NEC 250.6 double-bonding |
| [[Tap_Setting_Field_Guide\|🎛️ Tap Setting Field Guide]] | Pick the right FCAN/FCBN primary tap without guessing backwards; run LOTO tap procedure |
| [[Sizing_Formulas_and_NEC_Tables\|📐 Sizing Formulas & NEC Tables]] | Calculate 1Φ/3Φ FLA, apply 125% / 250% OCPD rules (450.3(B)), check 240.21(C) tap rules & Table 310.16 / 250.66 / 250.102(C)(1) |
| [[Testing_Commissioning_and_Troubleshooting\|🔍 Testing, Commissioning & Troubleshooting]] | Megger windings, check TTR/polarity, run pre-energization checklist, diagnose abnormal voltages |
| [[NEC_2023_Quick_Index\|📘 NEC 2023 Quick Index]] | Look up any transformer-related NEC 2023 article or table in 5 seconds |

---

## 30-Second Pocket Rules

- **Turns Ratio:** $\frac{V_p}{V_s} = \frac{N_p}{N_s} = \frac{I_s}{I_p}$ *(voltage & current move opposite)*
- **1Φ FLA:** $I = \frac{\text{kVA} \times 1000}{V}$ · **3Φ FLA:** $I = \frac{\text{kVA} \times 1000}{V \times 1.732}$
- **Tap Direction:** **Match the tap to the incoming primary voltage.** *(High supply → +2.5%/+5% FCAN tap → lowers secondary!)*
- **X0 Bonding:** Bond `X0` to enclosure/EGC at **ONE point only** (transformer OR first disconnect — **NEVER BOTH**).
- **Delta–Wye OCPD:** **Always** requires secondary OCPD (NEC 240.21(C)(1)); secondary tap conductors do **NOT** get the 240.4(B) next-size-up rule!
- **High-Leg Delta:** Orange conductor (**NEC 110.15**), `~208 V` to neutral — **NO 120 V loads on the high leg!**
- **Megger Rule:** Lift `X0` SBJ before testing Secondary-to-Ground; discharge windings after test; **re-install & torque SBJ!**
