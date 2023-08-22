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
**IIIII JJJ AAAA BBBB**

## Instruction Map
| Key   | Size   | Description                                                  |
|-------|--------|--------------------------------------------------------------|
| IIIII | 5 bits | Instruction bits, allows for up to 32 instructions           |
| JJJ   | 3 bits | Jump, acts on the flags register                             |
| AAAA  | 4 bits | **A** part of instruction, also used for Source              |
| BBBB  | 4 bits | **B** part of instruction, also used for Destination         |

## Instruction List
| Bits | Type | Action |
|------|------|--------|
| 00000 | Other | [Set Destination to value in Source](cpy) |
| 00001 | Set | [Set Destination to 0](st0) |
| 00010 | Set | [Set Dest to 1](st1) |
| 00011 | Set | [Set Dest to -1](stn) (signed value) | 
| 00100 | ALU | [Increment Source and set to ALU Out register (Unsigned)](uinc) |
| 00101 | ALU | [Increment Source and set to ALU Out register (Signed)](sinc) |
| 00110 | ALU | [Decrement Source and set to ALU Out register (Unsigned)](udec) |
| 00111 | ALU | [Decrement Source and set to ALU Out register (Signed)](sdec) |
| 01000 | ALU | [Add Source to Dest and set to ALU Out register (Unsigned)](uadd) |
| 01001 | ALU | [Add Source to Dest and set to ALU Out register (Signed)](sadd) |
| 01010 | ALU | [Subtract Source to Dest and set to ALU Out register (Unsigned)](usub) |
| 01011 | ALU | [Subtract Source to Dest and set to ALU Out register (Signed)](ssub) |
| 01100 | ALU | [Multiply Source with Dest and set to ALU Out register (Unsigned)](umul) |
| 01101 | ALU | [Multiply Source with Dest and set to ALU Out register (Signed)](smul) |
| 01110 | ALU | [Divide Source with Dest and set to ALU Out register (Unsigned)](udiv) |
| 01111 | ALU | [Divide Source with Dest and set to ALU Out register (Signed)](sdiv) |
| 10000 | ALU | [AND Source with Dest and set to ALU Out register](and) |
| 10001 | ALU | [OR Source with Dest and set to ALU Out register](orr) |
| 10010 | ALU | [NOT Source with Dest and set to ALU Out register](not) |
| 10011 | ALU | [Negate Source with Dest and set to ALU Out register](neg) |
| 10100 | ALU | [bit shift Source Left (<<) and set to ALU Out register](bsl) |
| 10101 | ALU | [bit shift Source Right (>>) and set to ALU Out register](bsr) |
| 10110 | Set | [Set Destination to value in next 2 bytes](set) |
| 10111 | Other | [Function Call (stack increment)](fnc) |
| 11000 | Other | [Function Return (stack decrement)](fnr) |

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
The PyBox CPU has two registers for "Source" (A) or Destination (B) addressing.

| bits | Read/Write | Name |
|------|-------|------------|------|
| 0000 | RW | [Jump Offset Register](Jump-Offset-Register) |
| 0001 | RW | [Jump Register](Jump-Register) |
| 0010 | RW | [Memory Address Register](Memory-Address-Register) |
| 0011 | RW | [Memory Data Register](Memory-Data-Register) |
| 0100 | RW | [General Purpose Register 0](General-Purpose-Registers) |
| 0101 | RW | [General Purpose Register 1](General-Purpose-Registers) |
| 0110 | RW | [General Purpose Register 2](General-Purpose-Registers) |
| 0111 | RW | [General Purpose Register 3](General-Purpose-Registers) |
| 1000 | RW | [General Purpose Register 4](General-Purpose-Registers) |
| 1001 | RW | [General Purpose Register 5](General-Purpose-Registers) |
| 1010 | RW | [General Purpose Register 6](General-Purpose-Registers) |
| 1011 | RW | [General Purpose Register 7](General-Purpose-Registers) |
| 1100 | R | [Program Counter (PC)](Program-Counter-Register) |
| 1101 | R | [Stack Register](Stack-Register) |
| 1110 | R | [ALU Output Register](ALU-Output-Register) |
| 1111 | R | [FLAGS Register](FLAGS-Register) |