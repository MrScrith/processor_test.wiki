Function Call

This is a "Stack Next" (function call) instruction

The stack process is a complicated multi-step process:

1. The [Memory Address Register](Memory-Address-Register) is loaded with value in the [Stack Register](Stack-Register)
   * The [Stack Register](Stack-Register) points to the start of stack in memory, the value at that location in memory (stack + 0) is the next available address for variables (aka. the end of the stack).
2. Current stack address is pushed into [memory](Memory-Data-Register), value in [Memory Address Register](Memory-Address-Register) is incremented.
3. Next [Program Counter (PC)](Program-Counter-Register) value (next instruction after function return) is pushed to memory, value in [Memory Address Register](Memory-Address-Register) is incremented.
4. [Stack Register](Stack-Register) is updated with current value in [Memory Address Register](Memory-Address-Register). The [Memory Address Register](Memory-Address-Register) value is incremented and written to the address pointed to by the [Stack Register](Stack-Register).
5. Value of the [Jump Register](Jump-Register) is copied to the [PC Register](Program-Counter-Register).
6. Execution continues.

NOTE: Because this handles it's own jump, any jump instruction that is tacked on is ignored.