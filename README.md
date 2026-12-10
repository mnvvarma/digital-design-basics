# Digital Design Basics (Verilog)

Core digital building blocks written in Verilog, each with its own testbench and waveform capture.

**Status:** in progress (December 2026)

## Modules
| Module | What it does | Testbench | Waveform |
|---|---|---|---|
| `alu` | 8-bit ALU: add, subtract, AND, OR, XOR, shifts | planned | planned |
| `counter` | Up/down counter with synchronous reset and enable | planned | planned |
| `traffic_fsm` | Traffic-light controller as a Moore FSM | planned | planned |
| `sync_fifo` | Synchronous FIFO with full/empty flags | planned | planned |

## Folder layout
```
rtl/   design files (.v)
tb/    testbenches (.v / .sv)
docs/  block diagrams and waveform screenshots
```

## How to run
```bash
iverilog -o sim rtl/alu.v tb/alu_tb.v
vvp sim
gtkwave alu.vcd
```
Tools: Icarus Verilog and GTKWave (both free and open source).

## What I learned
Written as each module is finished.
