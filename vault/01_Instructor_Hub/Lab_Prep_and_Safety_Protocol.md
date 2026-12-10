---
type: instructor-guide
audience:
  - instructor
module: ESRgo Transformers Module
nec_edition: "2023"
safety_critical: true
tags:
  - instructor
  - safety-critical
  - loto
  - nfpa-70e
  - lab-prep
---

# Lab Prep & Safety Protocol

Back to [[Instructor_Dashboard|Instructor Dashboard]] · [[Unit_07_Installation_Testing_and_Safety|Unit 7 — Installation, Testing & Safety]]

> [!danger] Non-Negotiable Lab Safety Rules
> 1. **Zero-Energy First:** Every wiring change, jumper placement, X0 bond, or tap move happens ONLY on a verified de-energized, locked-out, tagged-out trainer.
> 2. **Instructor Sign-Off Before Energization:** No student closes a disconnect or breaker without a signed **Dead Check** from the instructor.
> 3. **Meter Discipline:** Verify CAT III/IV rating, inspect test leads for damaged insulation, confirm leads are in **V / COM** (never **A** jacks!), and perform **Live–Dead–Live** verification.
> 4. **Immediate Stop-Work Authority:** Any student or instructor may halt a lab immediately if an unsafe condition, miswired jumper, or PPE lapse is observed.

---

## Pre-Lab Instructor Setup Checklist

### Before Class Starts
- [ ] Inspect all transformer trainers for loose lugs, damaged barrier guards, cracked terminal blocks, and legible nameplates.
- [ ] Confirm primary supply disconnect and branch OCPD operate smoothly and accept student LOTO hasps.
- [ ] Verify DMM fuses (both mA and 10 A fuses) and battery levels; verify insulation resistance tester (Megger) batteries and lead integrity.
- [ ] Stage known-voltage test source (proving unit or verified receptacle) for **Live–Dead–Live** meter verification.
- [ ] Post the lab's target diagram and emergency shut-off (E-stop) location clearly on the shop floor.

### Trainer-Specific Prep
| Lab | Equipment Required | Pre-Check Items |
| --- | --- | --- |
| [[Lab_02_Single_Phase_Series_Parallel\|Lab 2]] | 1Φ dual-winding transformer trainer (X1–X4), insulated jumpers, DMM | Confirm winding continuity (X1–X2, X3–X4) and zero short between windings before students start |
| [[Lab_03_Delta_Wye_and_X0_Bonding\|Lab 3]] | 3Φ Δ–Y trainer, green/bare bonding jumper, simulated GEC bus, DMM | Confirm X0 is **unbonded** at start of lab so students perform and verify the bond themselves |
| [[Lab_04_Primary_Taps_and_Voltage_Measurement\|Lab 4]] | Transformer with accessible ±2×2.5% primary taps (or tap-board trainer), LOTO kit, DMM | Verify all tap links are present, hardware threads are clean, and tap chart matches physical terminals |
| [[Assessment_06_Final_Practical_and_Written_Exam\|Final Practical]] | Full 3Φ trainer, Megger, DMM, phase-rotation meter, commissioning sheet | Reset trainer to clean baseline or load designated troubleshooting fault (de-energized) |

---

## Instructor Two-Stage Sign-Off Protocol

### Stage 1: Dead Check (De-Energized, LOTO Applied)
1. Visually trace primary terminations (`H1`, `H2`, `H3` or `H1–H4`) against the nameplate.
2. Visually trace secondary terminations (`X1`, `X2`, `X3`, `X0` or `X1–X4`) — **specifically verify series/parallel jumpers cannot short a winding** (e.g., X1–X4 shorted against X2–X3).
3. Verify primary tap links are set to the **exact same tap number** on all three phases.
4. Verify **single-point X0 bonding** (SBJ installed cleanly, no accidental double bond at downstream panel).
5. Perform ohmmeter continuity/resistance sanity check across primary and secondary terminals.
6. Confirm enclosure covers/barriers are closed or clear of tools and stray wire clippings.

### Stage 2: Supervised Energization
1. Confirm students are wearing required NFPA 70E PPE and standing clear of the enclosure face when closing the disconnect.
2. Remove LOTO locks cleanly in order; energize primary disconnect.
3. Observe student taking line-to-line, line-to-neutral, and neutral-to-ground voltage measurements.
4. Compare measured voltages against student's written prediction table before authorizing de-energization.

---

## Safe Fault-Insertion Ideas (Unit 7 / Final Practical)

> [!tip] Controlled Troubleshooting Drills
> Introduce **one** fault at a time on a de-energized trainer with current-limited lab supply where possible:
> 1. **Mismatched Tap on One Phase:** Put Phase B primary tap one step off from A and C → produces unbalanced secondary phase-to-neutral and phase-to-phase voltages.
> 2. **Floating Neutral (Unbonded X0):** Leave SBJ disconnected → line-to-line reads normal, line-to-ground floats erratically; teaches why X0 bonding stabilizes ground reference.
> 3. **Open Secondary Winding / Loose Lug (Simulated via open switch/disconnected lead):** One secondary phase reads collapsed or phantom voltage.
> 4. **Reversed Polarity on Single-Phase Parallel/Series Attempt (De-energized Identification Only!):** Have students detect a swapped X3/X4 lead via **dead continuity / polarity test** before energization — *never energize a dead short*.
