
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
| 0000 |  1  | Set Destination to value in Source |
| 0000 |  0  | Set Destination to 0 |
| 0001 |  1  | Set Dest to 1 |
| 0001 | 0 | Set Dest to -1 (signed value) | 
| 0010 | 1 | Increment Source and set to ALU Out register |
| 0010 | 0 | Decrement Source and set to ALU Out register |
| 0011 | 1 | Add Source to Dest and set to ALU Out register |
| 0011 | 0 | Subtract Source to Dest and set to ALU Out register |
| 0100 | 1 | Multiply Source with Dest and set to ALU Out register |
| 0100 | 0 | Divide Source with Dest and set to ALU Out register |
| 0101 | 1 | AND Source with Dest and set to ALU Out register |
| 0101 | 0 | OR Source with Dest and set to ALU Out register |
| 0110 | 1 | NOT Source with Dest and set to ALU Out register |
| 0110 | 0 | Negate Source with Dest and set to ALU Out register |
| 0111 | 1 | bit shift Source Left (<<) and set to ALU Out register |
| 0111 | 0 | bit shift Source Right (>>) and set to ALU Out register |
| 1000 | 1 | Set Destination to value in next 2 bytes |
| 1001 | 1 | Function Call (stack increment) |
| 1001 | 0 | Function Return (stack decrement) |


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