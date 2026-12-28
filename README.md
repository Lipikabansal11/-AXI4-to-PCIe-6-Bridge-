# SARCathon 2026 – AXI4 to PCIe 6 Bridge

**Semiconductor Challenge | RTL Design | Verilog**

## Overview
A Verilog-based AXI4-to-PCIe bridge designed to translate AXI4 read/write transactions into abstract PCIe TLP requests and handle completion responses.

## Features
- AXI4 read/write transaction handling
- FIXED and INCR burst support
- FSM-based transaction control
- PCIe MemWr and MemRd request generation
- Completion handling and response generation

## Verification
- Self-checking Verilog testbench
- 10 test scenarios
- **69/69 checks passed**
- Simulation using Icarus Verilog
- Waveform analysis using GTKWave

## Tools & Technologies
`Verilog` `Icarus Verilog` `GTKWave`

## Implementation Scope
The current implementation focuses on AXI4 memory-mapped transaction handling and an abstract PCIe TLP interface. Full PCIe 6 PHY and link-layer implementation are outside the current scope.
