# Digital Dice Using Sequential Logic

A digital dice implementation developed for the **Digital Systems and Design (DSD)** course in Semester 3 of the B.Tech Electronics and Communication Engineering programme at VIT Chennai.

The project implements the behaviour of a conventional six-sided dice using sequential digital logic, combinational logic gates, a BCD-to-seven-segment decoder, and a seven-segment display. The project report also documents a Verilog simulation output.

## Project Overview

The circuit uses three D flip-flops configured as a synchronous counter. A push button supplies the clock input, and the counter advances through the six valid dice states. Combinational logic controls the state transitions and handles invalid states. The resulting binary output is decoded and displayed as a numeral on a common-anode seven-segment display.

The documented implementation combines breadboard-level circuit construction with Verilog simulation.

## Functional Objectives

- Generate the six valid dice outcomes (1 through 6).
- Use sequential logic to advance the dice state on a clock input.
- Implement state-transition and invalid-state control using logic gates.
- Decode the binary state for display on a common-anode seven-segment display.
- Demonstrate the design through hardware assembly and Verilog simulation.

## Components and ICs

| Component / IC | Role in the project |
|---|---|
| 7474 | D flip-flops used to construct the counter |
| 7408 | AND gates |
| 7432 | OR gates |
| 7404 | NOT gates |
| 7447 | BCD-to-seven-segment decoder |
| Common-anode seven-segment display | Displays the dice value |
| Push button | Provides the clock input |
| Breadboard and jumper wires | Circuit assembly and interconnection |

## Design and Methodology

1. **Define the required states:** The output must represent dice values 1–6.
2. **Prepare the state table:** Map present states to next states and identify invalid states.
3. **Design the counter:** Configure three D flip-flops as a synchronous counter driven by the push-button clock.
4. **Derive the logic:** Use Karnaugh maps to simplify the D-input and state-control logic.
5. **Decode the output:** Feed the binary outputs to the 7447 decoder and display the corresponding numeral.
6. **Assemble and test:** Connect the components on a breadboard and check the sequence and display.
7. **Simulate:** The project report includes a Verilog output waveform screenshot.

## Implementation and Evidence

The supplied report contains the project logic diagram, Verilog simulation screenshot, breadboard implementation photograph, and handwritten state-transition table and Karnaugh maps.

These materials are preserved in `Report/Digital_Dice_DSD_Project_Report.docx`.

## Behavioural Note

The report describes the design as a digital dice and refers to random-number generation. The documented methodology, however, describes a clocked counter that cycles through six valid states. A counter with a fixed state sequence is deterministic; this repository therefore describes the implementation as a digital dice simulator and does not claim cryptographic or statistically random output.

## Repository Contents

```text
Digital-Dice-DSD/
├── Report/
│   └── Digital_Dice_DSD_Project_Report.docx
└── README.md
```

## Scope and Reproducibility

The original project report is the available project record and is included in this repository. It documents the circuit design, components, implementation photograph, state table/K-maps, and a Verilog simulation screenshot.

Separate Verilog source files, testbenches, simulator project files, and circuit netlists were not available with the supplied materials. They are not recreated or represented as original source files here.

## Team

- Iyer Chinmay Rajgopal — 24BEC1255
- Shah Arham Hardik — 24BEC1188
- Sambuddha Pal — 24BEC1173
- N. V. Rithvik — 24BEC1139

## Course

**BECE102L – Digital Systems and Design**  
VIT Chennai · B.Tech Electronics and Communication Engineering
