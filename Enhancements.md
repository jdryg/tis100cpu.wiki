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