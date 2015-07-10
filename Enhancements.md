Instead of changing the rest of the wiki to include the following enhancements, I decided to leave the initial description as is and only describe the required changes here.

#### Single cycle SWP

As mentioned in issue [#2](https://github.com/jdryg/tis100cpu/issues/2), `SWP` can be implemented inside the `Register File`. What's needed is 4 element LUT and a new input signal, added to the `Register File`.

Currently, `SWP` is implemented by the assembler as 3 ADD instructions. The new `SWP` instruction will have the following encoding.

Opcode   | destination | source A | source B
---------|-------------|----------|-----------------------
`000100` | `000`       | `000`    | `00000000000000000000`

In other words, the instruction: 

1. Does not contain an immediate operand.
2. Is an arithmetic instruction
3. The operation part of the opcode has a value of `100` (see below)
4. The destination register is `NIL`
5. Both source registers point to `NIL`

Regarding point 3. Operation `100` is currently an invalid value for an arithmetic instruction and doesn't map to an `ALU` operation. Fortunately, the current `Instruction Decoder` [implementation](https://github.com/jdryg/tis100cpu/blob/master/instruction_decoder.vhd) takes care of all unknown operations by selecting `ADD` as the `aluOp` output signal. As a result, the existing outputs of the `Instruction Decoder` will match those of a `NOP` instruction (`ADD NIL, NIL, NIL`).

The only required change in the `Instruction Decoder` is an additional output signal indicating that the swap should be performed in the `Register File`.

Inside the `Register File`, a new input should be added, as well as a LUT for indexing the register array. The LUT is a 4-element array, with initial values (0, 1, 2, 3). In other words, initially, `ACC` maps to the register #1 and `BAK` maps to register #2 (the order is `NIL, ACC, BAK, TMP`). 

On the rising edge of the clock, if the swap input is set to 1, LUT(1) and LUT(2) swap places. On the next clock cycle, reading `ACC` will produce `BAK`'s value, and vice versa.

[Related changes](https://github.com/jdryg/tis100cpu/commit/351189af2329917b0544ecbe56165c8ac2171c3e?diff=split)

#### Zero-cycle jump to top

The [first release](https://github.com/jdryg/tis100cpu/releases/tag/v0.1) of the code requires an extra hidden unconditional jump at the end of the program, in order to continue execution from the top. [@holmak](https://github.com/holmak) proposed in [issue #1](https://github.com/jdryg/tis100cpu/issues/1#issuecomment-120248034) to use an extra bit in the instruction code to indicate that this is the last program instruction, and set the `PC` register accordingly.

The current [Instruction Encoding](https://github.com/jdryg/tis100cpu/wiki/Instruction-Encoding) has 2 spare bits (bits 16 and 17). I choose to use bit 16 for this flag.

Two changes are needed. 

1. The `Instruction Decoder` should output the new bit. 
2. The `PC` register's reset signal should be made synchronous. 

This way, the new decoder output can be hardwired to the `PC`'s reset input, and when the last instruction is executed, the `PC` will be reset to 0. 

[Related changes](https://github.com/jdryg/tis100cpu/commit/69a4edb23fa5b51f6e13ba73fd7e0af46904a0c2)