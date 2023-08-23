# Jump Offset Register

The Jump Offset Register is the offset address applied to the Jump part of an instruction. The Jump Offset is applied to the [Jump Register](jump-register) value to find the correct address to jump to, allowing functions and calls to be programmed to be offset to its location and not have to be hard coded.

The Jump Offset Register is Read and Write accessible by any instruction.

# Address
| bits | Use |
|------|-----|
| 0000 | Used as an **A** (Source) or **B** (Destination) in an instruction |
