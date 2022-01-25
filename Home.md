Welcome to the PyBox CPU wiki!

The CPU under test here is designed with the intention of making a Minecraft MOD with this design as the cpu/computer, so this is designed for an environment where there are limited clock cycles handled per call (to be called in the 'tick' event in MC). It is also designed to have user-created objects for the ROM (will have some pre-defined but will leave the design simple so others can create their own), and for peripherals.

The Memory structure is as follows (note word-size is 16 bits, size units are in kilo-words.

| Address range   | Size  | Purpose            |
|-----------------|-------|--------------------|
| 0x0000 - 0x1FFF | 8kw   | OS ROM             |
| 0x2000 - 0x3FFF | 8kw   | Peripherals        |
| 0x4000 - 0x7FFF | 16kw  | User RAM           |
| 0x8000 - 0xFFFF | 32kw  | User ROM           |

The [Instruction Set](Instruction-Set) is small but should be turing complete.

The PyBox CPU has two different sizes for register addressing bits, 3 or 4 depending on if it's a read/write or read-only register, read/write registers are 3 bits long address, read-only are 4 bit long addressing. This applies to "Source" (A) or Destination (B) addressing.

| 3 bit | 4 bit | Read/Write | Name |
|-------|-------|------------|------|
| 000 | 0000 | RW | [Jump Register](Jump Register) |
| 001 | 0001 | RW | [Memory Address Register](med_address_reg) |
| 010 | 0010 | RW | [Memory Data Register](mem_data_reg) |
| 011 | 0011 | RW | [General Purpose Register 1](gen_purpose_reg) |
| 100 | 0100 | RW | [General Purpose Register 2](gen_purpose_reg) |
| 101 | 0101 | RW | [General Purpose Register 3](gen_purpose_reg) |
| 110 | 0110 | RW | [General Purpose Register 4](gen_purpose_reg) |
| 111 | 0111 | RW | [General Purpose Register 5](gen_purpose_reg) |
| NA | 1000 | R | [Instruction Register](ins_reg) |
| NA | 1001 | R | [Program Counter (PC)](pc_reg) |
| NA | 1010 | R | [Stack Register](stack_reg) |
| NA | 1011 | R | [ALU Output Register](alu_out_reg) |
| NA | 1100 | NA | Unused |
| NA | 1101 | NA | Unused |
| NA | 1110 | NA | Unused |
| NA | 1111 | R | [FLAGS register](flags_reg) |