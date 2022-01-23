Welcome to the processor_test wiki!

The Processor under test here is designed with the intention of making a Minecraft MOD with this design as the cpu/computer, so this is designed for an environment where there are limited clock cycles handled per call (to be called in the 'tick' event in MC). It is also designed to have user-created objects for the ROM (will have some pre-defined but will leave the design simple so others can create their own), and for peripherals.

The Memory structure is as follows (note word-size is 16 bits, size units are in kilo-words.
+-----------------+-------+--------------------+
| Address range   | Size  | Purpose            |
+-----------------+-------+--------------------+
| 0x0000 - 0x1FFF | 8kw   | OS ROM             |
+-----------------+-------+--------------------+
| 0x2000 - 0x3FFF | 8kw   | Peripherals        |
+-----------------+-------+--------------------+
| 0x4000 - 0x7FFF | 16kw  | User RAM           |
+-----------------+-------+--------------------+
| 0x8000 - 0xFFFF | 32kw  | User ROM           |
+-----------------+-------+--------------------+

The [Instruction Set] is small but should be turing complete.