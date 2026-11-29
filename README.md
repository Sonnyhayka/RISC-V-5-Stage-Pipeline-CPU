# RISC-V 5-Stage Pipeline CPU

A 32-bit RISC-V CPU in Verilog. It runs the RV32I base instruction set on a classic
5-stage pipeline (fetch, decode, execute, memory, writeback) with forwarding,
load-use stalls and branch flushing.

FENCE, ECALL and EBREAK do nothing. There are no CSRs, interrupts or extensions.

## Run the tests

You need Icarus Verilog (`iverilog` and `vvp`) and Python 3.

```
cd sim
bash run.sh
```

This runs four testbenches and stops with an error if any of them fail:

- `tb_alu` checks every ALU operation
- `tb_baseline` runs a small arithmetic program
- `tb_full` runs a program that uses every instruction type and compares all 32 registers with a reference model
- `tb_riscv_pipeline_cpu` a short smoke test that also prints the PC each cycle

To run one testbench with make:

```
cd sim
make test TB=../tb/tb_full.v TOP=tb_full
```

## Write your own test program

Write RV32I assembly, then build the hex image and the expected register values:

```
cd sim
python3 assemble.py ../tb/programs/full.s ../tb/programs/full.hex
python3 rv32i_ref.py ../tb/programs/full.s ../tb/programs/full_expected.hex
```

Point a testbench at the new files with `$readmemh`.

## Vivado

`scripts/create_project.tcl` makes a Vivado project. `scripts/build_and_test.tcl` runs the
simulation and synthesis (implementation is turned off in the script by default).
`scripts/constraints.xdc` sets a 100 MHz clock. The default part is `xc7a35tcpg236-1`.

```
vivado -mode batch -source scripts/build_and_test.tcl
```

## Layout

```
riscv_pipeline_cpu.v   top module
rtl/                   one folder per pipeline stage, plus the hazard unit
tb/                    testbenches and test programs
sim/                   run script, Makefile, assembler, reference model
scripts/               Vivado scripts and constraints
```

Memories: 1024 words of instruction memory and 256 words of data memory.
