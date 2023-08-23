# Memory Address Register

This register is used in conjunction with the [Memory Data Register](Memory-Data-Register) to read and write to RAM and user ROM. Attempts to write to OS ROM will fail, though reads will work.

When this register is updated, the value in the [Memory Data Register](Memory-Data-Register) is updated to reflect the value of RAM/ROM at that address.

The Memory Address Register is Read and Write accessible by any instruction.

# Address
| bits | Use |
|------|-----|
| 0010 | Used as an **A** (Source) or **B** (Destination) in an instruction |
