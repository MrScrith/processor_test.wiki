# Jump Register

The Jump Register is the address to jump to for the Jump part of an instruction. The [Jump Offset](jump-offset-register) is applied to this value to find the correct address to jump to, allowing functions and calls to be programmed to be offset to its location and not have to be hard coded.

The Jump Register is Read and Write accessible by any instruction.

# Address
| bits | Use |
|------|-----|
| 0001 | Used as an **A** (Source) or **B** (Destination) in an instruction |
