# 5-Stage Pipelined RISC-V Processor

A 32-bit RISC-V core written in SystemVerilog with a five-stage pipeline, operand forwarding, load-use stalls, and wrong-path instruction flushing. A self-checking testbench compares register writes and memory stores against an independent reference model.

## Datapath

<p align="center">
  <img src="diagramdatapath.jpg" width="600" alt="Five-stage RISC-V processor datapath">
</p>

[`topprocessor.sv`](topprocessor.sv) connects the five stages:

| Stage | Responsibility |
| --- | --- |
| IF | Fetch an instruction and select the next PC |
| ID | Decode the instruction, read the register file, and generate the immediate |
| EX | Forward operands, run ALU operations, and resolve branches and jumps |
| MEM | Read or write data memory |
| WB | Write the result back to the register file |

## Why Pipeline the Core?

Think of it like a factory assembly line. Instead of finishing one instruction before starting the next, the core splits the work across five stations: fetch, decode, execute, memory, and writeback. Once the line fills, each station can work on a different instruction at the same time. With no stalls or redirects, the core can complete one instruction per cycle, even though each instruction still moves through all five stages.

The tradeoff is coordinating the stations when an instruction depends on earlier work or when a branch changes which instruction should come next:

- **Forwarding:** Pass a result directly from MEM or WB to the EX stage instead of waiting for it to go through the register file. If both stages have a result for the same register, use the newer MEM result.
- **Load-use stall:** If the next instruction needs a value that hasn't come back from memory yet, hold fetch and decode for a cycle and insert a bubble into EX.
- **Branch and jump redirects:** If EX redirects the PC, discard the younger instructions that entered the pipeline from the wrong path and start fetching from the correct address.

## Verification

[`pipeline_tb.sv`](pipeline_tb.sv) checks register writes and memory stores against an independent reference model and compares the final register file and data memory contents. It also checks that the PC holds during stalls, redirects land at the expected address, flushed instructions lose their valid bits, and reset suppresses pending writes.

The suite includes directed tests for ALU operations, forwarding priority, loads and stores, branches, JAL/JALR, and reset, plus four deterministic mixed-program runs.

### Run the Simulation in Vivado XSim

1. Under **Design Sources**, add `topprocessor.sv` and the RTL modules under `ALU/`, `CU/`, `DM/`, `HU/`, `IG/`, `IM/`, `PC/`, `PREG/`, and `registerfile/`.
2. Under **Simulation Sources**, add `pipeline_tb.sv` and [`IM/program.mem`](IM/program.mem). Set `pipeline_tb` as the simulation top. The instruction memory looks for `program.mem` in XSim's working directory, so copy the file there if XSim reports it missing. The testbench loads its own programs after initialization.
3. Select **Run Simulation → Run Behavioral Simulation**. In the Tcl Console, enter `run all` to run the testbench to completion. A successful run ends with an `ALL PASS` summary.

## FPGA Implementation

The Vivado run targeted the **original Digilent Zybo** using the 8.000 ns clock constraint in [`constraints.xdc`](constraints.xdc). The pipelined core met its **125 MHz** timing constraint.

| Metric | Result |
| --- | ---: |
| Clock constraint | 125 MHz |
| Worst setup slack | +1.963 ns |
| Worst hold slack | +0.040 ns |
| Estimated critical path | 6.037 ns |
| LUTs | 236 |
| LUTRAM | 64 |
| Flip-flops | 263 |

Pipelining increased the estimated maximum clock frequency from **139 MHz** on the original single-cycle core to **166 MHz** on the five-stage core, an improvement of approximately **19%**. These are Vivado timing estimates, not measured board clock speeds.