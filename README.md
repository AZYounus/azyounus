# A. Zohra Younus

Computer Science student at the University of Michigan, minor in Electrical Engineering. I like making stuff.

## Finished Projects

### [Raptor Feeder](https://github.com/bowlsosoup/LSNC_raptor_feeder)
A remote feeding system in use at the Leslie Science and Nature Center (team project, MDP)

`Arduino` `FreeRTOS` `LoRa`
- Fault-tolerant pairing between one remote and up to four feeders over LoRa
- Scheduled feedings through Google Calendar
- Dual core utilization via FreeRTOS

### Out-of-Order LC2K Processor
A dual-issue, 4-stage processor that synthesizes at 292 MHz with an average CPI of 1.38 (team project, EECS 470)

`SystemVerilog` `Verdi` `Verilator`
- GShare branch predictor policy with dual-banked branch target buffers
- 3 window issuing of 2 instructions from micro-op queue
- Data cache in EX stage to reduce memory latency

### LC2K Processor Simulator
`React Flow` `C++` `Verilator`
- Supports animated walkthrough of any lc2k program (JSON trace output) on the ooo LC2K processor
- Translated verilog testbench and memory module into C++ harness

### Games
`Unity` `C#`
- **[Gloop](https://flamingpineapple.itch.io/gloop):** a 2D slime puzzle platformer (team project, EECS 494). I built the checkpoints and dynamic lighting, and designed most levels.
- **File Not Found:** an RPG adventure with Wolverine Soft Studio. I built some weapons, upgrades, and an in-editor debugger window.

## In Progress

### RISC-Y: RISC-V Processor
`SystemVerilog` `RV32I` `Verilator`
- **Now:** building and testing single-cycle processor
- **Planned:** dual-issue, out-of-order execution with register renaming, a load/store queue, and checkpoint/rollback for mispredicted branches

### VeriNetCatcher: Verilog Linter Extension
`TypeScript` `VSCode Extension`
- Catches implicit nets before they become hard-to-find bugs

## Soon to be

### RISC-Z: Multicore RISC-V Processor
`SystemVerilog` `RV32I` `Formal Verification`
- **Planned:** in-order, dual-issue cores with private L1 caches, MESI coherence over a shared bus, and memory consistency checks
