# Welcome

The CPU under test here is designed with the intention of making a Minecraft MOD with this design as the cpu/computer, so this is designed for an environment where there are limited clock cycles handled per call (to be called in the 'tick' event in MC). It is also designed to have user-created objects for the ROM (will have some pre-defined but will leave the design simple so others can create their own), and for peripherals.

# Memory Map
The Memory structure is as follows (note word-size is 16 bits, size units are in kilo-words.

| Address range   | Size  | Purpose            |
|-----------------|-------|--------------------|
| 0x0000 - 0x1FFF | 8kw   | OS ROM             |
| 0x2000 - 0x3FFF | 8kw   | Peripherals        |
| 0x4000 - 0x7FFF | 16kw  | User RAM           |
| 0x8000 - 0xFFFF | 32kw  | User ROM           |

# Instructions
The [Instruction Set](Instruction-Set) is small but should be turing complete.

# Registers
The PyBox CPU has two different sizes for register addressing bits, 3 or 4 depending on if it's a read/write or read-only register, read/write registers are 3 bits long address, read-only are 4 bit long addressing. This applies to "Source" (A) or Destination (B) addressing.

| 3 bit | 4 bit | Read/Write | Name |
|-------|-------|------------|------|
| 000 | 0000 | RW | [Jump Register](Jump-Register) |
| 001 | 0001 | RW | [Memory Address Register](Memory-Address-Register) |
| 010 | 0010 | RW | [Memory Data Register](Memory-Data-Register) |
| 011 | 0011 | RW | [General Purpose Register 1](General-Purpose-Register) |
| 100 | 0100 | RW | [General Purpose Register 2](General-Purpose-Register) |
| 101 | 0101 | RW | [General Purpose Register 3](General-Purpose-Register) |
| 110 | 0110 | RW | [General Purpose Register 4](General-Purpose-Register) |
| 111 | 0111 | RW | [General Purpose Register 5](General-Purpose-Register) |
| NA | 1000 | R | [Instruction Register](Instruction-Register) |
| NA | 1001 | R | [Program Counter (PC)](Program-Counter-Register) |
| NA | 1010 | R | [Stack Register](Stack-Register) |
| NA | 1011 | R | [ALU Output Register](ALU-Output-Register) |
| NA | 1100 | NA | Unused |
| NA | 1101 | NA | Unused |
| NA | 1110 | NA | Unused |
| NA | 1111 | R | [FLAGS Register](FLAGS-Register) |