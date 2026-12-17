# FSM Math Game — Arduino Dual-Board Speed Math Challenge

A speed-math quiz game built with **two Arduino Uno boards** using **Finite State Machine (FSM)** design. Players select arithmetic modes (`+`, `-`, `×`, `÷`) via pushbuttons, answer generated questions in the **Serial Monitor** against a live **7-segment countdown timer**, and progress through escalating difficulty levels.

## Key Features
- **4 Arithmetic Modes:** Switch between Addition, Subtraction, Multiplication, and Division using 4 dedicated pushbuttons:
  - Button 1: Addition (`+`)
  - Button 2: Subtraction (`-`)
  - Button 3: Multiplication (`×`)
  - Button 4: Division (`÷`)
- **5 Difficulty Levels per Mode:** Uses C `struct` definitions to configure time limits, random number ranges, and next-level state transitions. Higher levels shorten the countdown and increase operand complexity.
- **Level Progression & Mode Switching:** Answer 5 questions correctly to advance to the next level. After clearing a 5-question round, players can press a button to switch modes while keeping the difficulty progression moving upward.
- **Game Over & Score:** Giving a wrong answer or running out of time ends the run and displays the final score.
- **Dual-Board Communication (`SoftwareSerial`):** Separates game logic from display timing so the countdown remains responsive.

## System Architecture
- **Input / Game Logic Board (`senderv2.ino`):** Reads pushbutton inputs, manages FSM states and question generation, handles Serial Monitor I/O, and transmits state commands via `SoftwareSerial`.
- **Output / Timer Board (`output.ino`):** Listens on `mySerial` (`SoftwareSerial`) and drives the countdown pattern on the 7-segment display.

## Hardware Components
- 2× Arduino Uno boards
- 1× 7-Segment display
- 4× Pushbutton switches
- 1× 220 Ω resistor
- 2× USB Type-A to Type-B cables
- 24× jumper wires

## Files
- `senderv2.ino` — Game logic, FSM, and Serial Monitor interface (Board 1)
- `output.ino` — 7-Segment countdown timer controller (Board 2)
- `FSM_Math_Game_Report.pdf` — Course report with circuit diagram, state diagram, and software design notes

## Getting Started
1. Wire both Arduino Uno boards, the 4 pushbuttons, the 7-segment display, the 220 Ω resistor, and the `SoftwareSerial` link according to the circuit diagram in `FSM_Math_Game_Report.pdf`.
2. Open `senderv2.ino` in **Arduino IDE**, select **Arduino Uno** and the first board's COM port, then upload.
3. Open `output.ino` in **Arduino IDE**, select **Arduino Uno** and the second board's COM port, then upload.
4. Open the **Serial Monitor** connected to the `senderv2.ino` board to view questions and type your answers.

---
*Note: Developed as a collaborative team project (4 members) for Introduction to Computer Engineering at King Mongkut's Institute of Technology Ladkrabang (KMITL), Semester 1 / 2024.*
