**NOTE: Instructions, Flags, and other items are out of date and need to be updated.**

# Welcome

The CPU under test here is designed with the intention of making a Minecraft MOD with this design as the cpu/computer, so this is designed for an environment where there are limited clock cycles handled per call (to be called in the 'tick' event in MC). It is also designed to have user-created objects for the ROM (will have some pre-defined but will leave the design simple so others can create their own), and for peripherals.

# Memory Map
The Memory structure is as follows (note word-size is 16 bits, size units are in kilo-words).

| Address range   | Size  | Size  | Purpose            |
|                 | Bytes | Words |                    |
|-----------------|-------|-------|--------------------|
| 0x0000 - 0x1FFF | 8kb   | 4096  | OS ROM             |
| 0x2000 - 0x3FFF | 8kb   | 4096  | Peripherals        |
| 0x4000 - 0x7FFF | 16kb  | 8192  | User ROM           |
| 0x8000 - 0xFFFF | 32kb  | 16383 | User RAM           |

# Instructions

Instructions are 16 bit words with the following segmentation:
**IIII SSSS DDDD JJJM**

## Instruction Map
| Key   | Size   | Description                                                  |
|-------|--------|--------------------------------------------------------------|
| IIII  | 4 bits | Instruction bits, allows for up to 16 instructions           |
| SSSS  | 4 bits | Source for instruction                                       |
| DDDD  | 4 bits | Destination for instruct                                     |
| JJJ   | 3 bits | Jump, acts on the flags register                             |
| M     | 1 bit  | Modifier / Signed bit                                        |

## Instruction List
| Bits   | Type | Action |
| IIII-M |      |        |
|--------|------|--------|
| 0000-0 | Other | [Set Destination to value in Source](cpy) |
| 0000-1 | Set | [Set Destination to 0](st0) |
| 0001-0 | Set | [Set Dest to 1](st1) |
| 0001-1 | Set | [Set Dest to -1](stn) (signed value) | 
| 0010-0 | Set | [Increment Source and set source to new value (unsigned)](uinc) |
| 0010-1 | Set | [Increment Source and set source to new value (signed)](sinc) |
| 0011-0 | Set | [Decrement Source and set source to new value (unsigned)](udec) |
| 0011-1 | Set | [Decrement Source and set source to new value (signed)](sdec) |
| 0100-0 | ALU | [Add Source to Dest and set to ALU Out register (unsigned)](uadd) |
| 0100-1 | ALU | [Add Source to Dest and set to ALU Out register (signed)](sadd) |
| 0101-0 | ALU | [Subtract Source from Dest and set to ALU Out register (unsigned)](usub) |
| 0101-1 | ALU | [Subtract Source from Dest and set to ALU Out register (signed)](ssub) |
| 0110-0 | ALU | [Multiply Source with Dest and set to ALU Out register (unsigned)](umul) |
| 0110-1 | ALU | [Multiply Source with Dest and set to ALU Out register (signed)](smul) |
| 0111-0 | ALU | [Divide Source by Dest and set to ALU Out register (unsigned)](udiv) |
| 0111-1 | ALU | [Divide Source by Dest and set to ALU Out register (signed)](sdiv) |
| 1000-0 | ALU | [AND Source with Dest and set to ALU Out register](and) |
| 1000-1 | ALU | [OR Source with Dest and set to ALU Out register](orr) |
| 1001-0 | ALU | [NOT Source and set to ALU Out register](not) |
| 1001-1 | ALU | [Negate Source (signed operation) and set to ALU Out register](neg) |
| 1010-0 | ALU | [bit shift Source Left (<<) and set to ALU Out register](bsl) |
| 1010-1 | ALU | [bit shift Source Right (>>) and set to ALU Out register](bsr) |
| 1011-0 | Set | [Set Destination to value in next 2 bytes](set) |
| 1100-0 | Other | [Function Call (stack increment)](fnc) |
| 1100-1 | Other | [Function Return (stack decrement)](fnr) |

* **ALU** operations are non-destructive, the results of those operations are stored in the ALU Out Register.
* **Set** operations are destructive, if there is a destination register the output will overwrite the destination, if there is just a source it will overwrite the source register, any value there will be overwritten by the result of the instruction.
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

## Registers
The PyBox CPU has two registers for "Source" (SSSS) or Destination (DDD) addressing. Registers that have 3rd bit set (1000) can be used as source only (meaning they can't be used for copy or set operations) due to being system registers and can only be updated via system operations.

| bits | Read/Write | Name |
|------|----|------------|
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
| 1101 | RW | [Stack Register](Stack-Register) |
| 1110 | R | [ALU Output Register](ALU-Output-Register) |
| 1111 | R | [FLAGS Register](FLAGS-Register) |


## Flags
**RE00 0000 0000 NZBC**

| Bit | Name | Action |
|-----|--------------|------------------------------------------------------------|
|  C  | Carry bit    | Set to 1 if an add operation produces a carry |
|  B  | Borrow bit   | Set to 1 if a subtraction operation produced a borrow |
|  Z  | Zero bit     | Set to 1 if result of operation is 0 |
|  N  | Negative bit | Set to 1 if result is negative |
|  R  | Reset bit    | Set if a warm-reset happened. |
|  E  | Error bit    | Set if there was an error condition that caused the reset. |