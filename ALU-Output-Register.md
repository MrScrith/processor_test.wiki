# ALU Output Register

The ALU register is updated with the result of the current ALU instruction ([UINC](uinc), [SINC](sinc), [UDEC](udec), [SDEC](sdec), [UADD](uadd), [SADD](sadd), [USUB](usub), [SSUB](ssub), [UMUL](umul), [SMUL](smul), [UDIV](udiv), [SDIV](sdiv), [AND](and), [ORR](orr), [NOT](not), [NEG](neg), [BSL](bsl), [BSR](bsr)), this value is latched and does not update or change until the next ALU operation, so multiple non-ALU instructions can happen, including a Jump or Function Call/Return without changing the value.

The ALU register is considered a 'read only' register, the value only changes as a result of an ALU instruction, it cannot be directly modified.

The ALU register can be an input to an ALU operation, the values of the ALU input are latched as the first step in the operation, and the ALU output is latched as the last step in the operation.

# Address
| bits | Use |
|------|-----|
| 1110 | Used as an **A** or Source in an instruction |