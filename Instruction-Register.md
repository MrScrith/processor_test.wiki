# Instruction Register

The Instruction Register is updated _between_ operation cycles, the Program Counter Register (PC) is updated to the next location in ROM, and the instruction at that address is loaded into memory and latched for the duration of that operation cycle.

The Instruction Register is a read-only register, the value is only updated by the background system from the location pointed at by the PC.

# Address
| bits | Use |
|------|-----|
| 1000 | Used as an **A** or Source in an instruction |
| NA | Not usable as a **B** or Destination in an instruction |