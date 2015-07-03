Nothing really interesting in this page. Just the instructions, registers and ports from the manual. If you are already familiar with the game, you probably already know everything described below.

#### Registers

TIS-100's assembly language has only 3 registers, namely `NIL`, `ACC` and `BAK`. 
* `NIL` is always 0 when read, and writing to it doesn't affect it (think of it as a garbage disposal machine). 
* `ACC` is the only real register you can address directly. 
* `BAK` is the last register, used by the `SWP` and `SAV` instructions to save and restore a previous value from/to the `ACC` register.

#### Ports

Basic Execution Nodes communicate with each other through ports. E.g. a node can write to a specific port and the neighboring node can read the value from that port. There are 4 available ports to each node, `LEFT`, `RIGHT`, `UP` and `DOWN`. There are also 2 pseudo-ports, `ANY` and `LAST`. `ANY` allows to read/write from/to any of the 4 ports, favoring the one which is ready to execute the request. `LAST` holds the last port selected by the `ANY` pseudoport.

#### Instructions

There are 13 instructions with various permutations, depending on the kind of operands.

1. `NOP`
2. `MOV r/p/imm, r/p`
3. `ADD r/p/imm`
4. `SUB r/p/imm`
5. `NEG`
6. `SWP`
7. `SAV`
8. `JMP label`
9. `JEZ label`
10. `JNZ label`
11. `JGZ label`
12. `JLZ label`
13. `JRO r/p/imm`

> `r` stands for register (`ACC` or `NIL`), `p` stands for port (any of the above), `imm` stands for immediate (a hardcoded constant) and `label` is a label inside the current node's program.

> NOTE: TIS-100 programs execute in a loop. When the final instruction is executed, the node continues from the top (1st instruction).

Next: [Reduced Instruction Set](https://github.com/jdryg/tis100cpu/wiki/Reduced-Instruction-Set)