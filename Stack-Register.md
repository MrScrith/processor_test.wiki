# Stack Register

The Stack Register is only updated by the Function instructions ([FNC](fnc), [FNR](fnr)), on reset or bootup it is set to address 0.

The Stack Register points to the start of the stack address space.

The First value in the Stack (address Stack + 0) is the last used address of the stack (aka, the end of the stack)

It is the responsibility of the Assembler to update that value in memory whenever a variable is added to the stack.

For example, the following function has 2 variables:

```
buff()
{
  int var = 3;
  int foo = 1;
}
```

Stack Register is pointing to address 0x0013 for start of stack.

```
STACK_REG: 0013
```

Memory:

| Address | Value | Description |
|---------|-------|-------------|
| 0x0011 | 0x0004 | [Location of Start of Previous Stack](fnc) |
| 0x0012 | 0x0000 | [PC Value for Next Instruction after Function Return](fnc) |
| 0x0013 | 0x0016 | *Stack Start*, points to next available address (end of stack) |
| 0x0014 | 0x0003 | Value of variable **var** |
| 0x0015 | 0x0001 | Value of variable **foo** |
| 0x0016 | 0x0000 | Next available memory location for a variable, uninitialized value |


# Address
| bits | Use |
|------|-----|
| 1010 | Used as an **A** or Source in an instruction |
| NA | Not usable as a **B** or Destination in an instruction |