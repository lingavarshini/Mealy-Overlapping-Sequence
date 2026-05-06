
# Mealy Overlapping Sequence Detector (Verilog)

## Overview
This project implements a Mealy Finite State Machine (FSM) in Verilog to detect a specific binary sequence in a serial input stream. The design supports overlapping sequence detection, allowing continuous detection without resetting the state machine.

The project was developed and simulated using Xilinx Vivado.

##  Features
- Mealy FSM design  
- Overlapping sequence detection  
- Real-time output generation (output depends on current state and input)  
- Efficient state transitions  
- Simulation and verification using testbench  

---

## How It Works
- The FSM reads one bit at a time from the input stream  
- State transitions occur based on the current state and input  
- When the target sequence is detected, the output is asserted (`1`)  
- Overlapping allows reuse of previous bits to detect consecutive patterns  

---

## Tools & Technologies
- Verilog HDL  
- Xilinx Vivado  
- Digital Design (FSM concepts)  

---

## Project Structure
- `mealy_seq_detector.v` → Main Verilog module  
- `testbench.v` → Testbench for simulation  
- `simulation_results` → Waveforms/screenshots 

---

##  How to Run
1. Open project in Vivado  
2. Add Verilog design file and testbench  
3. Run simulation  
4. Observe waveform to verify sequence detection  

---

## Example
For an input sequence:
If the target sequence is `1011`, the detector will identify overlapping occurrences without resetting.

---

## What I Learned
- Difference between Mealy and Moore FSM  
- State transition design  
- Handling overlapping sequences  
- Writing and testing Verilog modules  

---

## Future Improvements
- Implement Moore FSM version for comparison  
- Extend design for configurable sequence detection  
- Synthesize on FPGA hardware  

---

## Author
Linga
