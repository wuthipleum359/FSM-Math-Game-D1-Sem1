# FSM Math Game — Arduino Dual-Board Speed Math Challenge

A speed-math quiz game built with **two Arduino Uno boards** using **Finite State Machine (FSM)** design. Players choose arithmetic modes (`+`, `-`, `×`, `÷`) via pushbuttons, type answers over USB Serial against a live **7-segment countdown timer**, and progress through 5 escalating difficulty levels per mode.

## Hardware & Diagrams

### Prototype Setup
![Prototype Hardware](docs/hardware.jpg)

### Circuit Diagram (Tinkercad)
![Circuit Diagram](docs/circuit-diagram.png)
*Note: The Tinkercad schematic shows `10 kΩ` pull-down resistors for `S1`–`S4`, while the final `senderv2.ino` uses internal `INPUT_PULLUP` (active-LOW). `SoftwareSerial` pins `10` (RX) and `11` (TX) are cross-connected (`TX` ↔ `RX`) with shared `GND`.*

### State Diagram (20 States)
![State Diagram](docs/state-diagram.jpg)
*Note: In the hand-drawn diagram, the level label inside `×LV5` is written as `4`, while `senderv2.ino` (line 74) sets `LV = 5`.*

## Key Features
- **4 Arithmetic Modes:** Select or switch between Addition (`+`), Subtraction (`-`), Division (`÷`), and Multiplication (`×`) using 4 pushbuttons configured with `INPUT_PULLUP`.
- **20-State FSM (`struct Level`):** 4 operations × 5 difficulty levels defining time limits (`9 s` / `7 s` / `5 s`), random operand ranges, and next-level state transitions.
- **Level Progression & Mode Switching:** Every 5 correct answers advances to the next level; pressing another mode button switches operations on the next correct answer while carrying level progression forward.
- **Dual-Board Architecture (`SoftwareSerial`):** Separates game logic (`senderv2.ino`) from 7-segment display timing (`output.ino`) using `SoftwareSerial` on pins `10` (RX) and `11` (TX) at `4800` baud.

## Pin Mapping

### Board 1 — Game Logic / Input (`senderv2.ino`)
| Component | Function | Arduino Pin |
| :--- | :--- | :--- |
| Pushbutton (`bt[0]`) | Mode `+` (`INPUT_PULLUP`) | `5` |
| Pushbutton (`bt[1]`) | Mode `-` (`INPUT_PULLUP`) | `4` |
| Pushbutton (`bt[2]`) | Mode `×` (`INPUT_PULLUP`, `nextLV[3]`) | `3` |
| Pushbutton (`bt[3]`) | Mode `÷` (`INPUT_PULLUP`, `nextLV[2]`) | `2` |
| `SoftwareSerial` | RX / TX to Board 2 (`4800` baud) | `10` / `11` |
| Floating Analog Pin | `randomSeed(analogRead(A0))` | `A0` |

### Board 2 — Display / Output (`output.ino`)
| Component | Function | Arduino Pin |
| :--- | :--- | :--- |
| 7-Segment Display | Active-LOW segment pins (`bitpin[0..7]`) | `2`–`9` |
| `SoftwareSerial` | RX / TX from Board 1 (`4800` baud) | `10` / `11` |

## Hardware Components
- 2× Arduino Uno boards
- 1× 7-Segment display (common-anode / active-LOW driven)
- 4× Pushbutton switches
- 1× 220 Ω resistor
- 2× USB Type-A to Type-B cables
- 24× jumper wires

## Files
- `senderv2.ino` — FSM game logic, question generation, button handling, and USB answer input (Board 1)
- `output.ino` — `SoftwareSerial` receiver, Serial Monitor output relay, and 7-segment countdown timer (Board 2)
- `FSM_Math_Game_Report.pdf` — Course report with circuit diagram, state diagram, and software design notes
- `docs/` — Extracted images used in this README (`hardware.jpg`, `circuit-diagram.png`, `state-diagram.jpg`)

## Getting Started
1. Wire both Arduino Uno boards, the 4 pushbuttons, the 7-segment display, the 220 Ω resistor, and the `SoftwareSerial` cross-connection (`TX` ↔ `RX` with shared `GND`) according to the circuit diagram above and in `FSM_Math_Game_Report.pdf`.
2. Upload `senderv2.ino` to Board 1 and `output.ino` to Board 2 via **Arduino IDE** (board: **Arduino Uno**).
3. Open **two Serial Monitor windows**, both set to **`4800` baud**:
   - **Board 2 (`output.ino`):** View questions, level switches, `Correct!!` / `Game Over!!`, and final score.
   - **Board 1 (`senderv2.ino`):** Set line ending to **Newline** (`\n`) and type numeric answers.

## Known Limitations
- `senderv2.ino` line 213 currently transmits the expected answer via `mySerial` right after each question (leftover debug output).
- `senderv2.ino` line 57 (`FSM[2]`, Addition Level 3) maps the `×` transition to `MLV3` instead of `TLV3`.
- `output.ino` `setup()` sets `pinMode(..., OUTPUT)` for indices `0..6` (pins `2–8`), skipping pin `9` (`bitpin[7]`).
- `output.ino` sets `current_time` to `8`, `6`, or `4` for `Duration: A`/`B`/`C` (`9 s` / `7 s` / `5 s`) and starts decrementing after the first `1000 ms` tick.

---
*Note: Developed as a collaborative team project (4 members) for Introduction to Computer Engineering at King Mongkut's Institute of Technology Ladkrabang (KMITL), Semester 1 / 2024.*
