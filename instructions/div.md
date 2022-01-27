# Division Instruction

Divides the value in the **A** Register by the value in the **B** Register and sets the [ALU Output Register](ALU-Out-Register) to the result.

This instruction clears the ALU portion of the [FLAGS register](FLAGS-Register) and updates the [FLAGS register](FLAGS-Register) for the resulting value.

The Division operation result can set the following [Flags](Flags-Register):
* **Borrow Flag** when result of **A** / **B** is less than the minimum value of a signed short when the operation is signed.
* **Zero Flag** when the result of **A** / **B** results in a value of 0.
* **Negative Flag** when the result of **A** / **B** results in a negative number.
