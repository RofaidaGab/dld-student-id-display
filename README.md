# 🖥️ 5×3 LED Student ID Display — Digital Logic Design Project

A fully hardware-primitive digital system that cycles through student ID digits on a 5×3 LED matrix, built using only basic logic gates and JK flip-flops (no counters, no multiplexers). Simulated in **Proteus**.

> Istanbul Medipol University — School of Engineering and Natural Sciences  
> Digital Logic Design Course

---

## 📌 What It Does

The system continuously scrolls through the digits of two student IDs on a 5×3 LED matrix at 1 Hz, alternating between them:

```
> → 6 → 4 → 2 → 0 → 0 → 8   (ID: 6424008)
> → 6 → 4 → 2 → 0 → 0 → 3   (ID: 6424003)
(repeats)
```

The `>` character acts as a separator between ID cycles.

---

## 🏗️ System Architecture

The project is split into two connected parts:

### Part 1 — 5×3 LED Display Adapter (Combinational Logic)
- Takes a **3-bit binary code** as input
- Drives **15 individual LEDs** arranged in a 5×3 grid
- Each LED has its own Boolean equation derived from K-map simplification
- Displays: `>`, `6`, `4`, `2`, `0`, `8`, `3`

**Design Flow:**
```
Symbol set → Truth tables → K-map simplification → Boolean expressions → Logic gates
```

### Part 2 — ID Code Generator (Sequential Logic / FSM)
- A **Finite State Machine** built from JK flip-flops
- Clocked at **1 Hz** — one new digit per second
- Uses a **control flip-flop (X)** to alternate between the two IDs' final digits (8 vs 3) without extra hardware
- 3-bit state encoding (7 states)

**FSM State Sequence:**
```
S0(>) → S1(6) → S2(4) → S3(2) → S4(0) → S5(0) → S6(8 or 3) → S0
```

---

## 🖼️ Proteus Simulation

![Proteus Circuit Screenshot](circuit_screenshot.png)

*Full circuit in Proteus — FSM (left), JK flip-flops and indicator LEDs (centre), display adapter logic and 5×3 LED matrix (right)*

---

## 🔧 Components Used

| Component | Function |
|---|---|
| 7408 Quad AND Gate | Combinational logic |
| 7432 Quad OR Gate | Combinational logic |
| 7404 Hex NOT Gate | Inversion |
| 7486 Quad XOR Gate | FSM excitation logic |
| 7476 Dual JK Flip-Flop | State memory (FSM) |
| Red LEDs × 19 | 5×3 display + indicators |

All ICs are standard **74xx TTL series** — no microcontrollers, no programmable logic.

---

## 📐 Design Methodology

1. **Symbol Analysis** — Identified which LEDs activate for each character
2. **3-bit Code Assignment** — Mapped 7 symbols to 3-bit codes (only 7 of 8 combinations used; one is don't-care)
3. **Truth Table Construction** — One truth table per LED (15 total)
4. **K-map Simplification** — Minimized each LED's Boolean equation
5. **FSM Design** — Defined states, transitions, JK excitation tables
6. **Proteus Simulation** — Verified both parts before hardware

> ⚠️ **Note on don't-care handling:** Don't-care states in the FSM K-maps were deliberately *not* grouped during simplification. Grouping them caused erratic behavior in Proteus simulation (undefined state transitions). Explicit handling of all states was prioritized over minimal gate count.

---

## 📁 Files

| File | Description |
|---|---|
| `student_id_display.pdsprj` | Proteus project file (simulation) |
| `project_report.docx` | Full project report with truth tables, K-maps, Boolean expressions, and circuit diagrams |

---

## 🚀 How to Open

1. Install **Proteus Design Suite** (v8.x or later recommended)
2. Open `student_id_display.pdsprj`
3. Run the simulation — the LED matrix should begin cycling at 1 Hz

---

## 💡 Key Concepts Demonstrated

- Combinational logic design (truth tables → K-maps → gates)
- Sequential logic design (FSM, JK flip-flops, state encoding)
- Boolean algebra simplification
- Hardware cost analysis (component count, ₺ cost estimation)
- Simulation-driven design verification

---

## 📊 Estimated Hardware Cost

| Component | Qty | Unit (₺) | Total (₺) |
|---|---|---|---|
| 7408 AND Gate IC | 4 | 13 | 52 |
| 7432 OR Gate IC | 3 | 8.5 | 25.5 |
| 7404 NOT Gate IC | 1 | 9 | 9 |
| 7486 XOR Gate IC | 1 | 77 | 77 |
| 7476 JK Flip-Flop IC | 2 | 35 | 70 |
| Red LEDs | 19 | 1 | 19 |
| Jumper Wires | 1 set | 50 | 50 |
| **Total** | | | **≈ 302.5 ₺** |
