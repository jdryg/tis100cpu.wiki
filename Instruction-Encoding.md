[All instructions](https://github.com/jdryg/tis100cpu/wiki/Reduced-Instruction-Set) are encoded as 32-bit words. Some of them can fit into 16 bits (those involving only regs and ports). Having variable length instructions will complicate things with the instruction decoder, because it must be able to read an additional 16-bit word in case the instruction contains an immediate operand. To keep things simple, I'll waste some bits, and make all instructions 32 bits in length.

Opcode   | destination | source A | source B
---------|-------------|----------|-----------------------
`xxxxxx` | `yyy`       | `zzz`    | `ww00iiiiiiiiiiiiiiii`

What does the various parts mean:
- `xxxxxx`: opcode (see below)
- `yyy/zzz`: register or port (depending on the opcode) (we have 6 valid port values, so we need 3 bits for those).
- `ww`: register (only have 4 of them so 2 bits are enough).
- `iiiiiiiiiiiiiiii`: 16-bit constant

> NOTE: TIS-100's integer range is [-999, 999]. This means that even 11 bits immediates would suffice [-1024, 1023]. I guess it doesn't really make any difference, since I cannot make them wrap around automatically, either way. If I want to make the calculations accurate (e.g. -999 - 10 = 9 in TIS-100, but -1009 in this CPU), extra hw should be needed inside the ALU, so the actual range of allowed values doesn't make a difference, from the instruction's point of view.

Let's break down the opcode

Bit 0: ContainsIMM
- If '1' then the lower half of the instruction holds a 16-bit immediate operand.
- Otherwise the 2nd source operand (if applicable to the instruction) is a register (ww)

Bits 1-2: Instruction type
- 00 = generic/arithmetic instruction (add, sub, neg, etc.)
- 01 = port instruction (rdp, wrp)
- 10 = jump instruction
- 11 = reserved

Bits 3-5: Operation (depends on the instruction type)
- Generic/arithmetic instructions
 * ADD: 000
 * SUB: 001
 * NEG: 010 (think of it as an ADD with the first operand NOTed)
- Port instructions
 * RDP: 000
 * WRP: 001
- Jump instructions
 * JMP: 000
 * JRO: 000
 * JGZ: 001
 * JLZ: 010
 * JEZ: 011
 * JNZ: 100
 
> NOTE: `JRO` and `JMP` share the same operation (`000`). `JRO imm` and `JMP imm` is the same instruction (unconditionally jump that many instructions as specified by the immediate operand). `JRO reg` is also an unconditional jump (operation = `000`), but the number of instructions to jump is held in a register (`ContainsIMM` = 0).

Constructing an instruction should be straightforward with the above details. One note about `NEG`. `NEG` will be implemented as ADD rD, NOT rA, 1. This means that `NEG` is actually a `ADD` with the first source operand `NOT`ed and the second source operand hardcoded to always be 1 (in other words, `ContainsIMM` is always equal to 1 for `NEG`). Since there aren't others instructions to be implemented, you can think of the 2nd operation bit (for arithmetic instructions) as `NOT 1st operand`.

Next: [Ports](https://github.com/jdryg/tis100cpu/wiki/Ports)