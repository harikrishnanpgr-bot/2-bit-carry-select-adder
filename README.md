# 2-bit-carry-select-adder
Design and Simulation of a 2-Bit Carry Select Adder using Verilog HDL.

## Project Overview
A Carry Select Adder (CSLA) is a high-speed adder that calculates the sum in advance for both possible carry inputs (Cin = 0 and Cin = 1).

This project implements a 2-Bit Carry Select Adder using Verilog HDL.

## Working Principle
1. Two sets of Full Adders calculate the sum for Cin = 0 and Cin = 1 in parallel.
2. A Multiplexer selects the correct sum based on the actual carry input.
3. The selected carry output is passed to the next stage.
4. This reduces carry propagation delay and increases addition speed.

## Circuit Diagram

<p align="center">
  <img src="carry_select_adder_image.png" width="800">
</p>

## Tools Used
- Verilog HDL
- Xilinx Vivado / EDA Playground

## Project Files
- Design Code
- Testbench Code
- Circuit Diagram
- Simulation Waveform

## Advantages
- High Speed
- Reduced Delay
- Parallel Operation

## Disadvantages
- Higher Hardware Area
- More Power Consumption
- More Circuit Complexity

## Applications
- High-Speed Processors
- Digital Signal Processing
- VLSI Design

## Author
HARIKRISHNAN R
ECE 
