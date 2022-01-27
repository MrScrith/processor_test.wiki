# Decrement

Decrement the value in the source register by 1 and sets the [ALU Output register](Alu-Output-Register) to the result

The Decrement instruction clears the ALU portion of the [FLAGS register](FLAGS-Register) and updates the [FLAGS register](FLAGS-Register) for the resulting value.

The Decrement operation result can set the following [FLAGS](Flags-Register):
* **Borrow Flag** when result of **A** - 1 is less than 0 for unsigned operation, or less than -32,768 (signed short minimum) when the operation is signed.
* **Zero Flag** when the result of **A** - 1 results in 0.
* **Negative Flag** when the result of **A** - 1 results in a negative number in signed operation.