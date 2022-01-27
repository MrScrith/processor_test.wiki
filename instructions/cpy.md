# Copy instruction

Copies value from source register to destination register

This is not an ALU instruction, therefore the [FLAGS Register](Flags-Register) is not cleared, and no flags are set as the result of this operation.

This is a direct copy, no change to the value is made.

As this does not effect the ALU [Flags](Flags-Register), it is possible to do an ALU operation, then do a copy operation with a jump instruction and have the jump act on the result of the ALU operation.