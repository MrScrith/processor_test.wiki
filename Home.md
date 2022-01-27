# Welcome

The CPU under test here is designed with the intention of making a Minecraft MOD with this design as the cpu/computer, so this is designed for an environment where there are limited clock cycles handled per call (to be called in the 'tick' event in MC). It is also designed to have user-created objects for the ROM (will have some pre-defined but will leave the design simple so others can create their own), and for peripherals.

# Memory Map
The Memory structure is as follows (note word-size is 16 bits, size units are in kilo-words).

| Address range   | Size  | Purpose            |
|-----------------|-------|--------------------|
| 0x0000 - 0x1FFF | 8kw   | OS ROM             |
| 0x2000 - 0x3FFF | 8kw   | Peripherals        |
| 0x4000 - 0x7FFF | 16kw  | User RAM           |
| 0x8000 - 0xFFFF | 32kw  | User ROM           |

# Instructions

Instructions are 16 bit words with the following segmentation:
**IIII AAAA BBBT JJJP**

## Instruction Map
| Key  | Size   | Description                                                  |
|------|--------|--------------------------------------------------------------|
| IIII | 4 bits | Instruction bits, allows for up to 16 instructions           |
| AAAA | 4 bits | **A** part of instruction, also used for Source      |
| BBB | 3 bits | **B** part of instruction, also used for Destination |
| T    | 1 bit  | Signed/Unsigned operation                                    |
| JJJ  | 3 bits | Jump, acts on the flags register                             |
| P    | 1 bit  | Positive/Negative (modifier for the instruction)             |

## Instruction List
| Bits | Mod | Type | Action |
|------|-----|------|--------|
| 0000 |  1  | Other | [Set Destination to value in Source](cpy) |
| 0000 |  0  | Set | [Set Destination to 0](st0) |
| 0001 |  1  | Set | [Set Dest to 1](st1) |
| 0001 | 0 | Set | [Set Dest to -1](stn) (signed value) | 
| 0010 | 1 | ALU | [Increment Source and set to ALU Out register](inc) |
| 0010 | 0 | ALU | [Decrement Source and set to ALU Out register](dec) |
| 0011 | 1 | ALU | [Add Source to Dest and set to ALU Out register](add) |
| 0011 | 0 | ALU | [Subtract Source to Dest and set to ALU Out register](sub) |
| 0100 | 1 | ALU | [Multiply Source with Dest and set to ALU Out register](mul) |
| 0100 | 0 | ALU | [Divide Source with Dest and set to ALU Out register](div) |
| 0101 | 1 | ALU | [AND Source with Dest and set to ALU Out register](and) |
| 0101 | 0 | ALU | [OR Source with Dest and set to ALU Out register](orr) |
| 0110 | 1 | ALU | [NOT Source with Dest and set to ALU Out register](not) |
| 0110 | 0 | ALU | [Negate Source with Dest and set to ALU Out register](neg) |
| 0111 | 1 | ALU | [bit shift Source Left (<<) and set to ALU Out register](bsl) |
| 0111 | 0 | ALU | [bit shift Source Right (>>) and set to ALU Out register](bsr) |
| 1000 | 1 | Set | [Set Destination to value in next 2 bytes](set) |
| 1001 | 1 | Other | [Function Call (stack increment)](fnc) |
| 1001 | 0 | Other | [Function Return (stack decrement)](fnr) |

* **ALU** operations are non-destructive, the results of those operations are stored in the ALU Out Register.
* **Set** operations are destructive to the destination register, any value there will be overwritten by the result of the instruction.
* **Other** operations are their own beasts, read each to understand what they do.

## Jump List

Jumps are based off of the flags register, not the instruction result. As a result instructions that don't clear the ALU [Flags](FLAGS-Register) (like [SET](set)) can be run after the ALU operation and contain the jump instruction.

| Bits | Jumps | [Flags](FLAGS-Register) |
|------|-------|-------|
| 000 | No Jump | |
| 001 | If Comp > 0 jump | [!N, !Z](FLAGS-Register) |
| 010 | If Comp = 0 jump | [Z](FLAGS-Register) |
| 011 | If Comp >= 0 jump | [!N](FLAGS-Register) |
| 100 | if comp < 0 jump | [N](FLAGS-Register) |
| 101 | if comp <= 0 jump | [N Z](FLAGS-Register) |
| 110 | if comp != 0 jump | [!Z](FLAGS-Register) |
| 111 | jump | |

# Registers
The PyBox CPU has two different sizes for register addressing bits, 3 or 4 depending on if it's a read/write or read-only register, read/write registers are 3 bit long addresses, read-only are 4 bit long addresses. This applies to "Source" (A) or Destination (B) addressing.

| 3 bit | 4 bit | Read/Write | Name |
|-------|-------|------------|------|
| 000 | 0000 | RW | [Jump Register](Jump-Register) |
| 001 | 0001 | RW | [Memory Address Register](Memory-Address-Register) |
| 010 | 0010 | RW | [Memory Data Register](Memory-Data-Register) |
| 011 | 0011 | RW | [General Purpose Register 1](General-Purpose-Registers) |
| 100 | 0100 | RW | [General Purpose Register 2](General-Purpose-Registers) |
| 101 | 0101 | RW | [General Purpose Register 3](General-Purpose-Registers) |
| 110 | 0110 | RW | [General Purpose Register 4](General-Purpose-Registers) |
| 111 | 0111 | RW | [General Purpose Register 5](General-Purpose-Registers) |
| NA | 1000 | R | [Instruction Register](Instruction-Register) |
| NA | 1001 | R | [Program Counter (PC)](Program-Counter-Register) |
| NA | 1010 | R | [Stack Register](Stack-Register) |
| NA | 1011 | R | [ALU Output Register](ALU-Output-Register) |
| NA | 1100 | NA | Unused |
| NA | 1101 | NA | Unused |
| NA | 1110 | NA | Unused |
| NA | 1111 | R | [FLAGS Register](FLAGS-Register) |