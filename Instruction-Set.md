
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
