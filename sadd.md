# Addition Instruction (Signed)

Adds the value in the **A** Register to the value in the **B** Register and sets the [ALU Output Register](ALU-Out-Register) to the result.

This instruction clears the ALU portion of the [FLAGS register](FLAGS-Register) and updates the [FLAGS register](FLAGS-Register) for the resulting value.

The Add operation result can set the following [FLAGS](FLAGS-Register):
* **Carry Flag** when result of **A** + **B** is greater than an unsigned short, or greater than a signed short when the operation is signed.
* **Zero Flag** when the result of **A** + **B** rolls over to 0 for unsigned, or results in 0 for signed operation.
* **Negative Flag** when the result of **A** + **B** results in a negative number.
