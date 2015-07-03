Below is my attempt to map [TIS-100 instructions](https://github.com/jdryg/tis100cpu/wiki/TIS-100-Basic-Execution-Node-architecture) into something which will be easier to implement as a single cycle processor.

Unfortunately, I cannot figure out a way to implement instructions involving ports, as well as the `SWP` instruction, without breaking them into multiple operations. One possible solution would be to use extra HW, but I'm not really sure if that'll help. So, the CPU won't match TIS-100's cycle count. 

```
TODO: Cycle accurate implementation.
TODO: Check if `SWP` can be implemented in the ALU using internal signals.
```

The 3 operand format for arithmetic instructions was chosen because (I think) it keeps the instruction set simpler. Coincidentally it matches the MIPS instruction format, which is described in the book I mentioned in the intro. I don't really have any concrete argument in favor or against it.

All the above instructions can be implemented using the following (not-so-)micro ops, and the introduction of an additional (hidden)
register `TMP`.

1. `ADD rD, rA, rB`
2. `ADD rD, rA, imm`
3. `SUB rD, rA, rB`
4. `SUB rD, rA, imm`
5. `NEG rD, rA`
6. `RDP rD, pA`
7. `WRP pD, rA`
8. `WRP pD, imm`
9. `JMP condition, imm`
10. `JMP condition, rA`

The mapping is the following:

TIS-100 Instruction | μops
--------------------|-----
NOP | ADD NIL, NIL, NIL
MOV imm, rD | ADD rD, NIL, imm
MOV imm, pA | WRP pA, imm
MOV pA, rD | RDP rD, pA
MOV pA, pD | RDP TMP, pA; WRP pD, TMP
MOV rA, pD | WRP pD, rA
ADD imm | ADD ACC, ACC, imm
ADD rA | ADD ACC, ACC, rA
ADD pA | RDP TMP, pA; ADD ACC, ACC, TMP
SUB imm | SUB ACC, ACC, imm
SUB rA | SUB ACC, ACC, rA
SUB pA | RDP TMP, pA; SUB ACC, ACC, TMP
SWP | ADD TMP, NIL, ACC; ADD ACC, NIL, BAK; ADD BAK, NIL, TMP
SAV | ADD BAK, NIL, ACC
NEG | NEG ACC, ACC
Jxx label* | JMP xx, imm 
JRO rA* | JMP 000, rA
JRO pA* | RDP TEMP, pA; JMP 000, TMP;

##### Jxx NOTES: 
* `imm` is the number of instructions we should jump, either forward (positive) or backwards (negative)
* The register is implied and it's always `ACC`.
* xx is the condition (values have been selected arbitrarly, the decoder and the ALU will be responsible for selecting the correct flag):
 - 000 = unconditional jump (used by `JMP` and `JRO`)
 - 001 = jump if greater than 0
 - 010 = jump if less than 0
 - 011 = jump if equal to 0
 - 100 = jump if not equal to 0

> TODO: Thinking about the [Port Controller](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-implementation#port-controller) and how BENs can communicate, I have a feeling that separate port instructions might not be needed afterall. Should come back and recheck once the actual communication logic is completed.

Next: [Instruction Encoding](https://github.com/jdryg/tis100cpu/wiki/Instruction-Encoding)