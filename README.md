# 4-Bit Microprocessor

A 4-bit microprocessor designed in Digital and verified in Verilog (Icarus Verilog + GTKWave).
Built from basic logic gates up, with a ROM-based microcoded controller.

## Architecture
- **Datapath:** ALU, accumulator, program RAM, built from adders, muxes, and registers
- **Address generator:** program counter + memory address register (MAR)
- **Controller:** instruction register + step register + 64x14 microcode ROM
  (up to 4 micro-ops per instruction, 10 control signals)

## Instruction Set
| Opcode | Instruction | Operation |
|---|---|---|
| 0 | LOAD ACC | ACC <- operand |
| 1 | ADD ACC | ACC <- ACC + operand |
| 2 | STOP | halt |
| 3 | AND | ACC <- ACC AND operand |
| 4 | ZERO | ACC <- ACC - ACC |
| 5 | SUB | ACC <- ACC - operand |
| 6 | STORE ACC | RAM[operand] <- ACC |
| 7 | DOUBLE | ACC <- ACC + ACC |

Adding an instruction only requires new microcode words in `rom_vals.hex`.

## Run
**Digital:** open `microprocessor.dig`, run, toggle `reset`, then `clk`.

**Verilog:**
    iverilog -o microprocessor.exe microprocessor.v micro_top.v micro_stim.v
    ./microprocessor.exe
    gtkwave micro_waves.vcd

The program loaded into RAM comes from `ram_vals.txt`; expected accumulator
values are set in `micro_stim.v`.

## Waveforms
![STORE ACC](docs/waveform_store.png)
![DOUBLE](docs/waveform_double.png)
