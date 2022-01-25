Function Call

This is a "Stack Next" (function call) instruction

The stack process is a complicated multi-step process:

1. Memory Address register is loaded with value in the Stack Register
2. Current stack address is pushed into memory, value in Memory Address Register is incremented.
3. Next PC (Program Counter) value is pushed to memory, value in Memory Address Register is incremented.
4. Stack address is updated to current address, next memory address is written to this address.
5. Value of RJP (Jump Register) is copied to the PC register.
6. Execution continues.

NOTE: Because this handles it's own jump, any jump instruction that is tacked on is ignored.