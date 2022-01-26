# Function Call

This is a "Stack Next" (function call) instruction

The stack process is a complicated multi-step process:

1. The [Memory Address Register](Memory-Address-Register) is loaded with value in the [Stack Register](Stack-Register)
   * The [Stack Register](Stack-Register) points to the start of stack in memory, the value at that location in memory (stack + 0) is the next available address for variables (aka. the end of the stack).
   * mem_add_reg = stack_reg
2. Current stack address is pushed into [memory](Memory-Data-Register), value in [Memory Address Register](Memory-Address-Register) is incremented.
   * mem_data_reg = stack_reg
   * mem_add_reg = mem_add_reg + 1
3. Next [Program Counter (PC)](Program-Counter-Register) value (next instruction after function return) is pushed to memory, value in [Memory Address Register](Memory-Address-Register) is incremented.
   * mem_data_reg = pc_reg + 1
   * mem_add_reg = mem_add_reg + 1
4. [Stack Register](Stack-Register) is updated with current value in [Memory Address Register](Memory-Address-Register). The [Memory Address Register](Memory-Address-Register) value is incremented and written to the address pointed to by the [Stack Register](Stack-Register).
   * stack_reg = mem_add_reg
   * mem_data_reg = stack_reg + 1
5. Value of the [Jump Register](Jump-Register) is copied to the [PC Register](Program-Counter-Register).
   * pc_reg = jump_reg
6. Execution continues.

NOTE: Because this handles it's own jump, any jump instruction that is tacked on is ignored.

# Function Call Example

NOTE: PC Register values and instruction addresses

[Stack Register](Stack-Register) is pointing to address 0x0013 for start of stack.
[PC Register](Program-Counter-Register) is pointing to the pong function call instruction.

```
STACK_REG: 0x0013
PC_REG: 0x3214
```

The function ping has 2 variables, and two function calls.
The function pong has 1 variable.

```
address: statement (in pseudo-code just for ease of readability)
0x3210 : ping()
       : {
0x3212 :  int foo = 3;
0x3213 :  int bar = 1;
0x3214 :  pong();
0x3215 :  pip();
0x3216 :} (function return)

0x3217 : pong()
       : {
0x3218 :  int var = 9;
0x3219 : } (function return)
```



Memory:

| Address | Value | Description |
|---------|-------|-------------|
| 0x0011 | 0x0004 | [Location of Start of Previous Stack](fnc) |
| 0x0012 | 0x1234 | [PC Value for Next Instruction after Function Return](fnc) |
| 0x0013 | 0x0016 | *ping Stack Start*, points to next available address (end of stack) |
| 0x0014 | 0x0003 | Value of variable **foo** |
| 0x0015 | 0x0001 | Value of variable **bar** |
| 0x0016 | 0x0000 | Next available memory location for a variable, uninitialized value |

** After call to function pong():

[Stack Register](Stack-Register) is pointing to address 0x0018 for start of stack.
[PC Register](Program-Counter-Register) is pointing to the pong function call instruction.

```
STACK_REG: 0018
PC_REG: 0x3217
```
Memory:

| Address | Value | Description |
|---------|-------|-------------|
| 0x0013 | 0x0016 | **ping Stack Start**, value is the end of stack for function ping |
| 0x0014 | 0x0003 | Value of variable **foo** |
| 0x0015 | 0x0001 | Value of variable **bar** |
| 0x0016 | 0x0013 | Address of ping Stack Start |
| 0x0017 | 0x3215 | Address of next instruction after function pong returns |
| 0x0018 | 0x001A | **pong Stack Start**, points to next available address (end of stack) |
| 0x0019 | 0x0009 | Value of variable **var** |
| 0x001A | 0x0000 | Next available memory location for a variable, uninitialized value |

