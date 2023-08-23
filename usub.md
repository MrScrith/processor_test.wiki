# Subtraction Instruction (Unsigned)

Subtracts the value in the **B** Register from the value in the **A** Register and sets the [ALU Output Register](ALU-Out-Register) to the result. (A - B)

This instruction clears the ALU portion of the [FLAGS register](FLAGS-Register) and updates the [FLAGS register](FLAGS-Register) for the resulting value.

The Subtract operation result can set the following [FLAGS](FLAGS-Register):
* **Zero Flag** when the result of **A** - **B** is 0.
