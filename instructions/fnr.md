# Function Return

This is a "Stack Previous" (function return) instruction

The stack process is a complicated multi-step process:

1. Value of [Stack Register](Stack-Register) is decremented by **one** and written to the [Memory Address Register](Memory-Address-Register)
   * mem_add_reg = stack - 1
2. Value of [Memory Data Register](Memory-Data-Register) is written to the [Program Counter (PC) Register](Program-Counter-Register)
   * pc_reg = mem_data_reg
3. Value of [Stack Register](Stack-Register) is decremented by **two** and written to the [Memory Address Register](Memory-Address-Register) (Stack - 2)
   * mem_add_reg = stack - 2
4. Value of [Memory Data Register](Memory-Data-Register) is written to the [Stack Register](Stack-Register)
   * stack_reg = mem_data_reg
5. Execution continues after previous function call.

NOTE: Because this handles it's own jump, any jump instruction that is tacked on is ignored.

# Function Return Example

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

[Stack Register](Stack-Register) is pointing to address 0x0013 for start of stack for function pong.
[PC Register](Program-Counter-Register) is pointing to the pong function call instruction.

```
STACK_REG: 0x0018
PC_REG: 0x3219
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

** After return from function pong():

[Stack Register](Stack-Register) is pointing to address 0x0013 for start of stack for function ping.
[PC Register](Program-Counter-Register) is pointing to the next instruction in function ping after the function call instruction.

```
STACK_REG: 0x0013
PC_REG: 0x3215
```
Memory:

| Address | Value | Description |
|---------|-------|-------------|
| 0x0013 | 0x0016 | **ping Stack Start**, value is the end of stack for function ping |
| 0x0014 | 0x0003 | Value of variable **foo** |
| 0x0015 | 0x0001 | Value of variable **bar** |
| 0x0016 | 0x0013 | Junk data |
| 0x0017 | 0x3215 | Junk data |
| 0x0018 | 0x001A | Junk data |
| 0x0019 | 0x0009 | Junk data |
| 0x001A | 0x0000 | Junk data |



