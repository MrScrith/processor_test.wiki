# Logic NOT

NOTs the value in the **A** register and sets the ALU Output register to the result.

This could also be considered a bit inversion:

| step | value | Location |
|------|-------|----------|
| Start  | 0101 0000 1111 1010 | **A** (Source) Register |
| Result | 1010 1111 0000 0101 | ALU Output Register |

The ORR instruction clears the ALU portion of the [FLAGS Register](FLAGS-Register) and sets the following flags:
* **Zero Flag** when the result of NOT **A** results in 0.