# RISCV_from_scratch
Building my own RISC-V processor in 2027: design in Verilog, verification in SystemVerilog, running on a DE1-SoC FPGA board.

## Goals
- [ ] Learn the RV32I instruction set
- [ ] Single-cycle RV32I core
- [ ] Five-stage pipelined core, verified with UVM
- [ ] Running on the DE1-SoC
- [ ] Cache, bus and peripherals
- [ ] Chip-ready RTL

## Daily log

### 2027-01-01
- Set my goal for the year and planned the roadmap.
- Learned that RV32I is the 32-bit base integer instruction set of RISC-V.
- Next: encode `add x3, x1, x2` by hand.
