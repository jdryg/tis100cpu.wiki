Below is a flow graph of the BEM. 

![BEM flow](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/BEM-HighLevel.svg)

At each clock cycle:

1. The current program counter (`PC`) is passed to the `Instruction Memory`. 
2. The output is the current instruction, which is passed to the `Instruction Decoder`. 
3. The decoder breaks up the instruction and outputs all available information, such as the destination and source ports/registers, flags indicating of the destination or the first source operand are registers or ports, etc. 
4. The decoder's output is forwarded to the `Register File`, the `Port Controller` and the `ALU operand logic`. All those modules are responsible to feed the `ALU` with the correct data. `ALU operand logic` is just a bunch of multiplexers, and it will not be implemented as a separate entity. I grouped all that logic into one box in order to simplify the graph.
5. The `ALU` calculates the new value and feeds it to the `Register File` and the `Port Controller` (TODO: this bit isn't visible in the graph). Deciding which one is the true receiver of the result (reg or port) is performed through a bunch of multiplexer, as with the `ALU operand logic`.
6. The `Next PC logic` module is responsible for deciding the next program counter. Depending on the current instruction, it might be the next instruction (normal flow), it might be any other instruction in the current program (jump), it might be the first program instruction (end of program has been reached), or it might be the same as before (`NewPC = PC`) in case the CPU should stall waiting for a port to be ready.

