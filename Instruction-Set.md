
Instructions are 16 bit words with the following segmentation:
IIII SSSS DDDT JJJP

| Key  | Size   | Description                                                  |
|------|--------|--------------------------------------------------------------|
| IIII | 4 bits | Instruction bits, allows for up to 16 instructions           |
| P    | 1 bit  | Positive/Negative (modifier for the instruction)             |
| DDD  | 3 bits | Destination (for instructions with a destination) Also used for second part of instruction |
| SSSS | 4 bits | Source, or first part of instruction                         |
| JJJ  | 3 bits | Jump, acts on the flags register                             |
| T    | 1 bit  | Signed/Unsigned operation                                    |

Instructions:
| Bits | Mod | Action |
|------|-----|--------|
| 0000 |  1  | [Set Destination to value in Source](instructions/cpy) |
| 0000 |  0  | [Set Destination to 0](instructions/st0) |
| 0001 |  1  | [Set Dest to 1](instructions/st1) |
| 0001 | 0 | [Set Dest to -1](instructions/stn) (signed value) | 
| 0010 | 1 | [Increment Source and set to ALU Out register](instructions/inc) |
| 0010 | 0 | [Decrement Source and set to ALU Out register](instructions/dec) |
| 0011 | 1 | [Add Source to Dest and set to ALU Out register](instructions/add) |
| 0011 | 0 | [Subtract Source to Dest and set to ALU Out register](instructions/sub) |
| 0100 | 1 | [Multiply Source with Dest and set to ALU Out register](instructions/mul) |
| 0100 | 0 | [Divide Source with Dest and set to ALU Out register](instructions/div) |
| 0101 | 1 | [AND Source with Dest and set to ALU Out register](instructions/and) |
| 0101 | 0 | [OR Source with Dest and set to ALU Out register](instructions/orr) |
| 0110 | 1 | [NOT Source with Dest and set to ALU Out register](instructions/not) |
| 0110 | 0 | [Negate Source with Dest and set to ALU Out register](instructions/neg) |
| 0111 | 1 | [bit shift Source Left (<<) and set to ALU Out register](instructions/bsl) |
| 0111 | 0 | [bit shift Source Right (>>) and set to ALU Out register](instructions/bsr) |
| 1000 | 1 | [Set Destination to value in next 2 bytes](instructions/set) |
| 1001 | 1 | [Function Call (stack increment)](instructions/fnc) |
| 1001 | 0 | [Function Return (stack decrement)](instructions/fnr) |

Jump modifiers

| Bits | Jumps |
|------|-------|
| 000 | No Jump |
| 001 | If Comp > 0 jump |
| 010 | If Comp = 0 jump |
| 011 | If Comp >= 0 jump |
| 100 | if comp < 0 jump |
| 101 | if comp <= 0 jump |
| 110 | if comp != 0 jump |
| 111 | jump |

Source / Destination modifiers:
NOTE: Read only registers all have the Most Significant Bit set to 1, so they require 4 bits to access, as Destination is only 3 bits they are protected from being written to. 

| Bits | Read/Write | Use |
|------|------------|-----|
| SSSS | R  | Source addressing, 4 bits long, used for read only registers |
|  DDD | RW | Destination addressing, 3 bits long, used for read/write registers |
| 0000 | RW | Jump Register (if jump instruction set this is the address to jump to). |
| 0001 | RW | Memory Address Register |
| 0010 | RW | Memory Data Register (value to write to or read from memory) |
| 0011 | RW | General Purpose registers |
| 0100 | RW | GP |
| 0101 | RW | GP |
| 0110 | RW | GP |
| 0111 | RW | General Purpose registers |
| 1000 | R  | Instruction Register |
| 1001 | R  | PC |
| 1010 | R  | Stack Register |
| 1011 | R  | ALU Output Register (Holds copy of last ALU operation result) |
