# Logic Bit Shift Right

Shifts the value in the source register right 1 bit, and sets the [ALU Output Register](ALU-Output-Register) to the result.

The shift is 0 filled.

If multiple shifts are needed (code needs to shift 6 bits) multiple calls will have to be made, in order to save some clock cycles and operations it is recommended to use the [ALU Output Register](ALU-Output-Register) as the source after the first call.

| step | value | Location |
|------|-------|----------|
| Start  | 0101 0000 1111 1010 | Source Register |
| Result | 0010 1000 0111 1101 | [ALU Output Register](ALU-Output-Register) |

The BSR operation result can set the following [FLAGS](Flags-Register):
* **Zero Flag** when the result of **A** >> 1 results in 0.
* **Negative Flag** when the result of **A** >> 1 results in a negative number.