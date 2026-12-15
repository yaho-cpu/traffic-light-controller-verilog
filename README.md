# Traffic Light Controller (Verilog)

Verilog implementation of a traffic light controller using a finite state machine (FSM).

## Overview

This project implements a traffic light controller for a 4-way (or 2-way) intersection
using a synchronous FSM. The controller cycles through Red, Green, and Yellow states
for each direction based on timed delays, using clock and reset signals.

## Features

- FSM-based design (clean state transitions: Red → Green → Yellow → Red)
- Configurable timing using counters/parameters
- Testbench included for simulation
- Synthesizable RTL (can be targeted to FPGA)

## Project Structure

```
traffic-light-controller-verilog/
├── src/
│   └── traffic_light_controller.v   # Main FSM module
├── tb/
│   └── traffic_light_tb.v           # Testbench
├── README.md
└── .gitignore
```

## States

| State  | Description          |
|--------|-----------------------|
| S0     | Direction A: Green, Direction B: Red |
| S1     | Direction A: Yellow, Direction B: Red |
| S2     | Direction A: Red, Direction B: Green |
| S3     | Direction A: Red, Direction B: Yellow |

## How to Simulate

Using Icarus Verilog:

```bash
iverilog -o sim tb/traffic_light_tb.v src/traffic_light_controller.v
vvp sim
gtkwave dump.vcd
```

## Tools Used

- Verilog HDL
- Icarus Verilog / ModelSim / Vivado (whichever you used)
- GTKWave (for waveform viewing)

## Author

Your Name
