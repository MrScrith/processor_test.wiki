# Multiply (Signed)

Multiplies the value in the source register by the value in the Destination (second part) register and sets the [ALU Output register](Alu-Output-Register) to the result

The Multiply instruction clears the ALU portion of the [FLAGS register](FLAGS-Register) and updates the [FLAGS register](FLAGS-Register) for the resulting value.

The Multiply operation result can set the following [FLAGS](Flags-Register):
* **Carry Flag** when the result of **A** * **B** results in an overflow
* **Zero Flag** when the result of **A** * **B** results in 0.
* **Negative Flag** when the result of **A** * **B** results in a negative number.