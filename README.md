# Transformers Module — Course Syllabus

A practical module on dry-type and distribution transformers for electrical students and apprentices: identifying terminals (H/X, X0, X1…), grounding and bonding the secondary, setting taps, and sizing conductors and overcurrent protection for common transformer configurations.

> **Code references** are to the NFPA 70, *National Electrical Code* (NEC), 2023 edition. Always check the edition adopted locally and the requirements of the Authority Having Jurisdiction (AHJ).

---

## Learning Objectives

By the end of this module, students will be able to:

1. Identify primary (H) and secondary (X) terminals, including the **X0** neutral and the **X1–X4** secondary leads, from a nameplate and wiring diagram.
2. Explain why a transformer secondary is a **separately derived system**, and correctly install the system bonding jumper, the grounding electrode conductor, and the supply-side bonding jumper.
3. Select and change **primary taps** to correct for high or low supply voltage.
4. Calculate primary and secondary full-load current and size the **conductors and overcurrent protection** on both sides.
5. Wire and troubleshoot common configurations: single-phase, delta–wye, wye–wye, delta–delta, open-delta, buck-boost and autotransformers.

---

## Module Outline

### Unit 1 — Transformer Fundamentals
- Electromagnetic induction, turns ratio, voltage and current ratios
- kVA ratings, losses, efficiency and temperature rise
- Reading a nameplate: kVA, voltages, impedance (%Z), connection diagram, taps
- Polarity: additive versus subtractive

### Unit 2 — Terminal Markings: H, X, X0, X1…
- H1, H2, H3: the primary (high-voltage) terminals
- X1, X2, X3: the secondary (low-voltage) terminals
- **X0**: the secondary neutral (the wye point, or the center tap of a single-phase 120/240 V winding)
- Single-phase secondary leads X1–X4: series versus parallel connections for 120/240 V or 120 V
- Phase rotation and keeping the markings consistent in the field

### Unit 3 — Grounding and Bonding the Secondary (X0)
- Separately derived systems — NEC 250.30
- System bonding jumper (SBJ): bonding X0 to the enclosure or equipment grounding conductor at a **single point**
- Grounding electrode conductor (GEC) sizing — NEC 250.66
- Supply-side bonding jumper sizing — NEC 250.102(C)
- Common mistakes: bonding the neutral at both the transformer and the panel, which creates parallel neutral current paths (objectionable current, NEC 250.6)
- Ungrounded and impedance-grounded systems (overview)

### Unit 4 — Taps
- Purpose of taps: correcting for supply voltage above or below nominal
- Full-capacity taps, for example ±2 × 2.5% (FCAN/FCBN)
- How changing the primary tap raises or lowers the secondary voltage
- Procedure: de-energize, lock out/tag out, move the tap links identically on all phases, verify
- Lab: measure the secondary voltage at different tap settings

### Unit 5 — Sizing Conductors and Overcurrent Protection
- Full-load current:
  - Single-phase: `I = kVA × 1000 / V`
  - Three-phase: `I = kVA × 1000 / (V × 1.732)`
- Transformer overcurrent protection — NEC 450.3(B), Table 450.3(B)
  - Primary-only protection versus primary-and-secondary protection
  - The 125% rule and "next higher standard size" (NEC 240.6)
- Primary conductors — NEC 240.4 and 310.16
- Secondary conductors and the tap rules — NEC 240.21(C)
  - 10 ft rule — 240.21(C)(2)
  - 25 ft rule — 240.21(C)(6)
  - Primary-plus-secondary not over 25 ft — 240.21(B)(3)
- Voltage drop and adjusting for ambient temperature and conductor count

#### Worked Example — 75 kVA, 480 V Delta Primary to 208Y/120 V Secondary

| Item | Calculation | Result |
|---|---|---|
| Primary FLA | 75,000 ÷ (480 × 1.732) | **90.2 A** |
| Secondary FLA | 75,000 ÷ (208 × 1.732) | **208.2 A** |
| Primary OCPD (primary + secondary protection, 125%) | 90.2 × 1.25 = 112.8 A, next standard size up | **125 A** |
| Secondary OCPD (125%) | 208.2 × 1.25 = 260.3 A, next standard size up | **300 A** |
| Secondary conductors | Ampacity ≥ the OCPD, per 240.4 and Table 310.16 | e.g. 350 kcmil Cu (75 °C) |
| X0 bonding | SBJ and GEC sized per 250.30 and 250.66 | per Table 250.66 |

*Students verify each step against the current code tables in class; the example is for teaching and is not a design.*

### Unit 6 — Transformer Configurations
| Configuration | Typical use | Key points |
|---|---|---|
| Single-phase (H1–H2 / X1–X4) | 120/240 V loads | Series or parallel secondaries; X0 center tap |
| Delta–wye (Δ–Y) | 480 V → 208Y/120 V building distribution | 30° phase shift; X0 grounded; the most common dry-type |
| Wye–wye (Y–Y) | Utility distribution | Third-harmonic issues; the neutral must be grounded |
| Delta–delta (Δ–Δ) | Industrial power | No neutral unless center-tapped (high-leg delta) |
| High-leg (wild-leg) delta | 240/120 V four-wire | Orange marking for the high leg — NEC 110.15 |
| Open-delta (V–V) | Two transformers serving a three-phase load | About 57.7% of the capacity of a full three-transformer bank |
| Buck-boost | Small voltage corrections | Wired as an autotransformer; kVA sizing differs |
| Autotransformer | Voltage conversion without isolation | NEC 210.9, 215.11, 450.4 |

### Unit 7 — Installation, Testing and Safety
- Location, ventilation and clearances — NEC 450.9, 450.13, 110.26
- Lock out/tag out (LOTO) and NFPA 70E basics
- Insulation resistance testing, turns-ratio testing and polarity checks
- Commissioning checklist and troubleshooting worksheet

---

## Labs and Assessments

| # | Activity | Weight |
|---|---|---|
| 1 | Nameplate and terminal identification quiz | 10% |
| 2 | Lab: single-phase series and parallel connections | 15% |
| 3 | Lab: delta–wye connection and X0 bonding | 15% |
| 4 | Lab: changing taps and measuring the voltage | 10% |
| 5 | Sizing worksheet: conductors, OCPD, SBJ and GEC | 20% |
| 6 | Final practical and written exam | 30% |

---

## Required Materials
- NFPA 70 (NEC), the adopted edition
- Personal protective equipment as required by NFPA 70E
- A CAT III/IV multimeter and insulation tester (provided in the lab)
- A calculator

## Safety Notice
All lab work on energized equipment is performed only under instructor supervision with proper lock out/tag out and PPE. Never change taps or connections on an energized transformer.

## Contributing
Suggestions and corrections are welcome. Please open an issue or a pull request.
