# Logic AND

This instruction ANDs the value in the source register with the value in the Destination (second part) register and sets the ALU Output register to the result.

The AND instruction clears the ALU portion of the [FLAGS Register](FLAGS-Register) and sets the following flags:
* **Zero Flag** when the result of **A** AND **B** results in 0.
* **Negative Flag** when the result of **A** AND **B** results in a negative number.