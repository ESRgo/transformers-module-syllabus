---
type: shop-floor-card
audience:
  - student
  - technician
nec_refs:
  - NEC 450.9
  - NEC 450.13
  - NEC 110.26
  - NFPA 70E
parent_unit: "[[Unit_07_Installation_Testing_and_Safety]]"
safety_critical: true
tags:
  - shop-floor
  - commissioning
  - troubleshooting
  - megger
  - testing
  - safety-critical
---

# 🔍 Testing, Commissioning & Troubleshooting

Back to [[Shop_Floor_Hub|⚡ Shop-Floor Hub]] · Theory: [[Unit_07_Installation_Testing_and_Safety|Unit 7]] · Safety Protocol: [[Lab_Prep_and_Safety_Protocol|Lab Prep & Safety]]

> [!danger] Pre-Test Safety Gate
> Never attach an ohmmeter, TTR, or Megger to an energized winding! Apply **LOTO** + **Live–Dead–Live** check first. After any **Megger** test, discharge windings safely to ground before touching leads.

---

## 1. Pre-Energization Commissioning Checklist

### Mechanical & Clearances
- [ ] Nameplate kVA, primary/secondary voltages, and configuration match project/lab specification.
- [ ] Ventilation clearances unobstructed per manufacturer label (**NEC 450.9**); working space clear (**NEC 110.26**); readily accessible (**NEC 450.13**).
- [ ] Internal **shipping hold-down bolts loosened** so core rests freely on vibration-isolation pads.
- [ ] Enclosure vacuumed/clean — zero metal shavings, dropped nuts, or tools inside.

### Electrical & Bonding (De-Energized)
- [ ] Primary (`H1–H3`) and secondary (`X1–X3`, `X0`) terminations tight, torqued, and witness-marked.
- [ ] All primary **tap links** set to the **exact same tap position** on Phases A, B, and C, and torqued.
- [ ] **Insulation Resistance (Megger)** passed *(with `X0` SBJ temporarily lifted)*:
  - [ ] `H` to Ground ≥ 100 MΩ
  - [ ] `X` to Ground ≥ 100 MΩ
  - [ ] `H` to `X` ≥ 100 MΩ
  - [ ] Windings discharged to ground after test.
- [ ] **`X0` System Bonding Jumper (SBJ) re-installed and torqued** at ONE single point (**NEC 250.30(A)(1)**); downstream panel neutral bus confirmed **isolated**.
- [ ] GEC (**Table 250.66**), SSBJ (**Table 250.102(C)(1)**), and primary EGC landed and continuous.

### Supervised Energization & Load Readiness
- [ ] Secondary main breaker OPEN before energizing primary.
- [ ] Primary energized under instructor supervision — listen for normal smooth 60 Hz hum (no metallic rattle or arcing).
- [ ] Record all no-load voltages: `H1–H2`, `H2–H3`, `H3–H1`, `X1–X2`, `X2–X3`, `X3–X1`, `X1–X0`, `X2–X0`, `X3–X0`, `X0–G`.
- [ ] Verify **phase rotation** (`A–B–C`) with rotation meter before energizing 3Φ motors.

---

## 2. Troubleshooting Decision Tree

```mermaid
flowchart TD
    S["Abnormal Secondary Voltage<br/>or Commissioning Fault"] --> Q1{"All 3 Phases High or Low<br/>by Uniform %?"}
    Q1 -- "Yes" --> T1["Check incoming primary Vp<br/>and primary tap positions (FCAN/FCBN)<br/>-> See Tap Field Guide"]
    Q1 -- "No" --> Q2{"L-L Normal, but L-G / N-G<br/>Floating or Unbalanced?"}
    Q2 -- "Yes" --> T2["UNBONDED X0 (Floating Neutral)!<br/>De-energize -> Verify X0 SBJ & GEC"]
    Q2 -- "No" --> Q3{"One Phase L-L & L-N Off<br/>from Other Two?"}
    Q3 -- "Yes" --> T3["Check for:<br/>1. Mismatched tap on one phase<br/>2. Blown primary fuse / single-phasing<br/>3. Loose lug or open winding"]
    Q3 -- "No" --> Q4{"Current Flowing on EGC / Conduit<br/>with No Fault?"}
    Q4 -- "Yes" --> T4["DOUBLE-BONDED NEUTRAL (NEC 250.6)!<br/>Remove green bonding screw in downstream panel"]
    Q4 -- "No" --> T5["De-energize & Run Megger + TTR +<br/>Winding Resistance Tests"]
```

---

## 3. Symptom-to-Cause Rapid Table

| Symptom | Most Likely Causes | First Verification Step |
| --- | --- | --- |
| **All secondary voltages ~2.5–5% too high or too low** | Incoming primary off nominal OR taps set wrong | Measure primary `H1–H2/H2–H3/H3–H1`; compare against nameplate tap chart ([[Tap_Setting_Field_Guide\|Tap Guide]]) |
| **Secondary `L–L` normal, `L–G` erratic, `X0–G` > 5 V** | Missing/loose `X0` System Bonding Jumper (floating neutral) | De-energize & verify `X0` SBJ continuity to enclosure ground bus ([[Grounding_and_Bonding_X0_Guide\|X0 Guide]]) |
| **One secondary phase off by ~2.5–5% while other two match** | One primary phase tap set on a different tap number | De-energize, LOTO, visually inspect all 3 tap boards side by side |
| **Normal voltages, but clamp meter reads current on EGC/conduit** | Neutral bonded at BOTH transformer `X0` AND downstream panel (**NEC 250.6**) | Check & remove bonding screw in downstream panelboard |
| **Primary breaker trips instantly on energization (no load)** | (1) Shorted secondary jumpers (e.g., `X1–X4` parallel error), (2) Winding fault, or (3) High magnetizing inrush on undersized primary OCPD | De-energize! Check secondary continuity & Megger windings before blaming inrush |
| **Excessive buzzing / mechanical rattle** | Shipping bolts not loosened, loose enclosure panels, or high primary voltage saturating core | Measure primary voltage; de-energize & inspect shipping bolts/isolation pads |
| **Transformer running abnormally hot** | Blocked ventilation (**NEC 450.9**), overload, high harmonics (nonlinear load), or circulating current from mismatched taps | Measure phase & neutral currents with true-RMS clamp meter; inspect airflow clearances |
