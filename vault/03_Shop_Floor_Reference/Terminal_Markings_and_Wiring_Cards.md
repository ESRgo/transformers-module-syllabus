---
type: shop-floor-card
audience:
  - student
  - technician
nec_refs:
  - NEC 110.15
  - NEC 408.3(E)
  - NEC 450.11
parent_unit: "[[Unit_02_Terminal_Markings]]"
tags:
  - shop-floor
  - terminals
  - wiring-card
  - x0
  - configurations
---

# 🔌 Terminal Markings & Wiring Cards

Back to [[Shop_Floor_Hub|⚡ Shop-Floor Hub]] · Theory: [[Unit_02_Terminal_Markings|Unit 2]] & [[Unit_06_Transformer_Configurations|Unit 6]]

> [!warning] Always Read the Nameplate Diagram First!
> Physical terminal block order can differ from numerical order (e.g., `X1 – X3 – X2 – X4`). Always verify labels and continuity with an ohmmeter while de-energized.

---

## Card 1: Standard Terminal Legend

| Label | Meaning |
| --- | --- |
| `H1, H2, H3` | High-voltage (primary) line terminals |
| `H0` | High-voltage neutral (wye primary only) |
| `X1, X2, X3` | Low-voltage (secondary) line terminals |
| `X0` | Secondary neutral (wye star point or 1Φ center tap) |

---

## Card 2: Single-Phase Dual Secondary (`X1–X4`)

Two internal 120 V windings: **`X1–X2`** and **`X3–X4`**.

### Option A: **Series — `120/240 V`, 3-Wire**
- **Jumper:** `X2` to `X3` (this tied node = **`X0` Neutral**)
- **Outputs:** `X1` = Hot L1 · `X4` = Hot L2 · `(X2–X3)` = `X0` Neutral
- **Expected Volts:** `X1–X4 = 240 V` · `X1–X0 = 120 V` · `X4–X0 = 120 V`

```text
  L1 (X1) o---[ Coil A: 120V ]---o X2
                                  |=== X0 (Neutral)
  L2 (X4) o---[ Coil B: 120V ]---o X3
```

### Option B: **Parallel — `120 V`, 2-Wire (Double Current)**
- **Jumpers:** `X1` to `X3` (Hot) AND `X2` to `X4` (Neutral)
- **Expected Volts:** `(X1+X3)` to `(X2+X4)` = `120 V`
- **NEVER** tie `X1–X4` with `X2–X3` (**bolted short!**)

```text
  Hot (L1) o--+--[ X1 -> 120V -> X2 ]--+--o Neutral
              +--[ X3 -> 120V -> X4 ]--+
```

---

## Card 3: Three-Phase Delta–Wye (`480 V Δ → 208Y/120 V`)

```mermaid
flowchart LR
    subgraph PRI["Primary: 480 V Delta (3-Wire)"]
        H1["H1 (Phase A)"]
        H2["H2 (Phase B)"]
        H3["H3 (Phase C)"]
        H1 --- H2 --- H3 --- H1
    end
    subgraph SEC["Secondary: 208Y/120 V Wye (4-Wire)"]
        X0["X0 (Neutral — Bond Single Point!)"]
        X1["X1 (Phase A)"]
        X2["X2 (Phase B)"]
        X3["X3 (Phase C)"]
        X0 --- X1
        X0 --- X2
        X0 --- X3
    end
    PRI == "Magnetic Core (30° Phase Shift)" ==> SEC
```

| Measurement | Expected Reading (208Y/120 V) | Expected Reading (480Y/277 V) |
| --- | :---: | :---: |
| `X1–X2`, `X2–X3`, `X3–X1` (L–L) | **208 V** | **480 V** |
| `X1–X0`, `X2–X0`, `X3–X0` (L–N) | **120 V** | **277 V** |
| `X1–G`, `X2–G`, `X3–G` (L–G) | **120 V** | **277 V** |
| `X0–G` (N–G, with SBJ installed) | **~0 V** | **~0 V** |

---

## Card 4: High-Leg Delta (`240/120 V`, 4-Wire — NEC 110.15)

- **Orange Conductor = High Leg** (normally B-phase per NEC 408.3(E))
- `A–B = B–C = C–A = 240 V`
- `A–N = 120 V` · `C–N = 120 V` · **`B–N = 208 V`**
- **Rule:** Never land 120 V single-pole loads on the orange high leg!

---

## Card 5: Polarity Quick Check (Facing Secondary, `H1` on Left)

| Polarity | `X1` Position | Test (`H1` tied to adjacent `X`) |
| --- | --- | --- |
| **Subtractive** | Directly across from `H1` (left) | $V_{\text{measured}} = V_p - V_s$ |
| **Additive** | Diagonally across from `H1` (right) | $V_{\text{measured}} = V_p + V_s$ |
