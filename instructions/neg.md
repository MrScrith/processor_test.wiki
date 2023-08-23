# Logic NEG (signed)

Takes the value in the Source register, negates it (inverts the sign), and sets it to the ALU output register.

Inputting a positive value will result a negative value, if the value is negative it will result in a positive value.

The NOT instruction clears the ALU portion of the [FLAGS Register](FLAGS-Register) and sets the following flags:
* **Zero Flag** when the result of NEG **A** results in 0.
* **Negative Flag** When the result of NEG **A** results in a negative value.