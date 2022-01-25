# Program Counter (PC) Register

The PC Register is updated _between_ operation cycles, and by the function instructions, and by the Jump instructions.

The PC Register is a read-only register, the value is only updated by the background systems, though it can be set by setting the [Jump Register](Jump-Register) and executing a jump instruction.

If the PC Register is updated to a value outside of ROM address space (Either OS ROM or User ROM) the [Error Flag](FLAGS-Register) will be set, the [Reset Flag](FLAGS-Register) will be set, and the CPU will reset and restart operation from address 0.

# Address
| bits | Use |
|------|-----|
| 1010 | Used as an **A** or Source in an instruction |
| NA | Not usable as a **B** or Destination in an instruction |