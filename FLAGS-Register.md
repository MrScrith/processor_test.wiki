This register has a set of bits that are set and cleared in ALU operations and a set of bits that are set in CPU operations.

# Bit Description
| System | Unused | ALU |
|--------|--------|-----|
| RE | 00 0000 000 | NZBC |

The ALU flags are cleared at the start of an ALU operation and are set as the result of an ALU operation. Instructions that don't utilize the ALU ([CPY](cpy), [SET](set), [FNC](fnc), [FNR](fnr)) do not clear or set the ALU Flags. Reading the Flags register clears the System flags but not the ALU flags.

# ALU Flags
| Letter | Name | Description | Instructions |
|--------|------|-------------|--------------|
| C | Carry | Set when an add, multiply, or Bit-Shift operation produces a carry or overflow | [ADD](add), [MUL](mul), [BSL](bsl) |
| B | Borrow | Set when a subtract, divide, or Bit-Shift operation produces a borrow or underflow | [SUB](sub), [DIV](div), [BSR](bsr) |
| Z | Zero | Set when any ALU operation results in a value of 0 | all |
| N | Negative | Set when any signed ALU operation results in a negative value | all |

# System Flags

System Flags are only Reset on Read of the register, they will not be effected by ALU operations.
| Letter | Name | Description |
|--------|------|-------------|
| R | Reset | Only set when a hardware or software (warm) reset happens. |
| E | Error | Set when an error condition happens |

Actions/situations that will cause the Error Flag being set include
* Writing to OS ROM (permanently read-only)
* Dividing by 0
* Invalid address (RAM/Peripheral) in the [Jump Register](Jump-Register)
* Invalid Source (**A**) or Destination (**B**) register (one of the Unused Registers)

# Address
| bits | Use |
|------|-----|
| 1111v| Used as an **A** or Source in an instruction |
| NA | Not usable as a **B** or Destination in an instruction |