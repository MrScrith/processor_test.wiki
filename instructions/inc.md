# Increment Instruction

Increments the value in the source register by 1 and sets the [ALU Output register](Alu-Output-Register) to the result

The Increment instruction clears the ALU portion of the [FLAGS register](FLAGS-Register) and updates the [FLAGS register](FLAGS-Register) for the resulting value.

The Increment operation result can set the following [FLAGS](Flags-Register):
* **Carry Flag** when result of **A** + 1 is greater than 65,535 for unsigned operation, or greater than 32,767 (signed short maximum) when the operation is signed.
* **Zero Flag** when the result of **A** + 1 results in 0.
* **Negative Flag** when the result of **A** + 1 results in a negative number in signed operation.