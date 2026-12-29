# 4×4 Keypad Decoder

A digital logic design project that interfaces with a 4×4 matrix keypad and decodes key presses using VHDL.

## Project Overview

The project implements a keypad decoder for an FPGA-based system. It uses clock-driven column scanning to detect pressed keys and produce the corresponding decoded output.

## Implementation

- Designed the decoder module in **VHDL**.
- Implemented sequential column scanning for the 4×4 keypad.
- Created a VHDL testbench to simulate and verify the decoder logic.
- Prepared FPGA pin assignments and electrical constraints.

## Project Files

| File | Description |
|---|---|
| `Decoder.vhd` | Main keypad decoder logic |
| `Decoder_TB.vhd` | Testbench for simulation |
| `Decoder.xdc` | FPGA pin and I/O constraints |

## Tools & Technologies

- VHDL
- FPGA digital design
- Xilinx ISE
- Testbench simulation
- XDC constraints

## Hardware Configuration

The constraints file specifies the clock input (125 MHz), keypad connections through the Pmod JC interface, LED outputs, and LVCMOS33 I/O standard.

## Key Concepts

- Matrix keypad interfacing
- Clocked scanning logic
- Combinational and sequential digital design
- Functional simulation and verification
- FPGA pin mapping

---

An academic hardware-design project demonstrating digital logic implementation and FPGA interfacing.
