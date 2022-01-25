# Memory Data Register

The Memory Data Register is used in conjunction with the [Memory Address Register](Memory-Address-Register) to read and write to the RAM and User ROM, and to peripherals, writes to the OS ROM will fail though reads will work.

When the [Memory Address Register](Memory-Address-Register) is updated this register will update with the value of the RAM/ROM/Peripheral at that address. Writes to this register immediately attempts to write to the device (RAM/ROM/Peripheral). Failures to write (for read-only addresses) will result in an error bit being set in the [FLAGS Register](FLAGS-Register).

The Memory Data Register is Read and Write accessible by any instruction.

# Address
| bits | Use |
|------|-----|
|  000 | Used as a **B** or Destination in an instruction |
| 0000 | Used as an **A** or Source in an instruction |

The Error Flag will be set when an attempt is made to write to a memory location in OS ROM memory range.