Logic Bit Shift Left

Shifts the value in the source register left 1 bit, and sets the ALU Output register to the result.

This could also be considered a bit inversion:

| step | value | Location |
|------|-------|----------|
| Start  | 0101 0000 1111 1010 | Source Register |
| Result | 1010 0001 1111 0100 | ALU Output Register |

This instruction updates the FLAGS register