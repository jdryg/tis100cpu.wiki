All the schematics have been drawn using [SchemeIt](http://www.digikey.com/schemeit/). 

Note that wires meeting at a T-junction are connected to each other. Wires crossing one another are (usually) not connected. I tried to keep the schematics as clean as possible.

#### High level view

Below is a flow graph of the BEN. 

![BEM flow](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/BEM-HighLevel_2.svg)

At each clock cycle:

1. The current program counter (`PC`) is passed to the `Instruction Memory`. 
2. The output of the `Instruction Memory` is the current instruction, which is passed to the `Instruction Decoder`. 
3. The decoder breaks up the instruction and outputs all available information, such as the destination and source ports/registers, flags indicating which of the destination and the first source operand are registers or ports, etc. More details about the various outputs on the [Instruction Decoder](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#instruction-decoder) below.
4. The decoder's output is forwarded to the `Register File`, the `Port Controller` and the `ALU operand logic`. All those modules are responsible to feed the `ALU` with the correct data. `ALU operand logic` is just a bunch of multiplexers, and it will not be implemented as a separate entity. I grouped all that logic into one box in order to simplify the graph.
5. The `ALU` calculates the new value and feeds it to the `Register File` and the `Port Controller`. Deciding which one is the true receiver of the result (reg or port) is performed through a bunch of multiplexer, as with the `ALU operand logic`.
6. The `Next PC logic` module is responsible for deciding the next program counter. Depending on the current instruction, it might be the next instruction (normal flow), it might be any other instruction in the current program (jump), it might be the first program instruction (end of program has been reached), or it might be the same as before (`NewPC = PC`) in case the CPU should stall waiting for a port to be ready.

#### Instruction Decoder

![Instruction Decoder](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/InstructionDecoder_3.svg)

[VHDL](https://github.com/jdryg/tis100cpu/blob/master/instruction_decoder.vhd)

As mentioned above, the `Instruction Decoder` gets as input the current instruction from the `Instruction Memory` and outputs several signals. 

1. `dst`: 3-bit port or register index, used as the destination of the current instruction
2. `srcA`: 3-bit port or register index, used as the 1st operand
3. `srcB`: 2-bit register index, used as the 2nd operand
4. `imm`: The lower 16 bits of the instruction
5. `aluOp`: 2-bit signal used to select the correct operation in the `ALU`. If the current instruction is a jump instruction, the `ALU` operation is set to `SLT` (Set Less Than). See the [Next PC logic](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#next-pc-logic) section for details.
6. `srcA_isPort`: flag indicating if `srcA` is a port (1) or a register (0)
7. `dst_isPort`: flag indicating if `dst` is a port (1) or a register (0)
8. `enableWrite`: flag used as input to the `Register File`/`Port Controller` to enable writebacks from the `ALU` to the specified destination register/port.
9. `containsIMM`: flag indicating whether the 2nd source operand should be read from `srcB` (0) or `imm` (1)
10. `isJmp`: if the current instruction is a jump instruction, this bit will 1, otherwise it will be 0.
11. `jmpCondition`: If the current instruction is a jump instruction, this 3-bit output holds the jump condition. Otherwise, it will be `111` (special value used by the `Condition Decoder` in the [Next PC logic](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#next-pc-logic) module to indicate that the jump should never be taken). For more info on the various value of `jmpCondition` check the [Instruction Encoding](https://github.com/jdryg/tis100cpu/wiki/Instruction-Encoding) page.

All those outputs are used to configure the rest of the circuit as will be described below. A truth table for various instructions can be found at the [end of the page](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#truth-table)

#### Register File

![Register File](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/RegisterFile.svg)

[VHDL](https://github.com/jdryg/tis100cpu/blob/master/register_file.vhd)
[Testbench](https://github.com/jdryg/tis100cpu/blob/master/register_file_tb.vhd)

The `Register File` is a simple clocked process, holding 4 registers (`NIL`, `ACC`, `BAK` and `TMP`). Reads are performed asynchronously (whenever `rA` or `rB` change, `dA` and `dB` change), but the write is performed on the rising edge of the clock.

#### Instruction Decoder to Register File connection

![IDtoRF](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/IDtoRF_3.svg)

The image above shows the connections between the `Instruction Decoder` and the `Register File`. `dst`, `srcA` and `srcB` are wired to the corresponding ports of the `Register File` even though some of them might be invalid (e.g. if `srcA` is a port index, reading the corresponding register doesn't make much sense; this will be taken care by the `ALU operand logic` module).

The `writeEnable` bit of the `Register File` is enabled only if `enableWrite` is 1 and the `dst_isPort` is 0. Otherwise, the multiplexer will output 0, meaning that the `ALU` result will not be written to the `Register File`. 

#### Arithmetic Logic Unit input wiring

![IDtoRFtoALU](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/IDtoRFtoALU_2.svg)

The `ALU` is simple. It gets 2 input operands and a 2-bit signal indicating the operation to be performed. Outputs include the result of the operation, `Y`, and a 1-bit signal indicating whether the result is 0 or not (`isZero`). ([VHDL](https://github.com/jdryg/tis100cpu/blob/master/alu.vhd), [Testbench](https://github.com/jdryg/tis100cpu/blob/master/alu_tb.vhd))

The image above shows the wiring to the `ALU`. 
* Operand A is selected based on the value of the `srcA_isPort` bit. If the bit is 0, operand A is the value read from the `Register File`. If the bit is 1, operand A is the value read from the corresponding port (see [Port Controller](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#port-controller) for details). 
* Operand B is selected based on the value of the `containsIMM` bit. If the bit is 0, operand B is the value read from the `Register File`. If the bit is 1, operand B is the immediate value extracted from the instruction.

To keep the schematic clean, wiring back from the `ALU` to the `Register File` is not included. I'll describe this part in the [ALU output wiring](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#arithmetic-logic-unit-output-wiring) section. Also, the wiring from the `Instruction Decoder` to the `Register File`, which has been described in the previous section, has been removed. 

Note that the `ALU operand logic` from the flow graph at the start of this page is assumed to contain the 2 multiplexers used in this diagram. That's why I said it will not be implemented as a separate module.

#### Port Controller

The `Port Controller` isn't actually a single entity. In order to make things as clear as possible, I'll break the description into 2 parts. The `Port Reader` which is responsible for feeding the `ALU` in case the current instruction is a port instruction, and the `Port Writer` which will be responsible for feeding the `ALU` result back to a port.

##### Port reader

![Port reader](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/PortReader.svg)

Everything needed for reading a port is included in the schematic above. The decoder is responsible for forwarding the `readEnable` signal to the correct port. 

Each one of the 4 ports is connected to the `Port Multiplexer` which, based on the current port index, selects the correct couple of signals as its output. The `dataOut` output of the multiplexer is used in the place of the `Port Output` shown in the [Arithmetic Logic Unit input wiring](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#arithmetic-logic-unit-input-wiring) section. The `isDataOutValid` bit will be used later in the [Next PC logic](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#next-pc-logic) section, to determine if the `PC` should move on or the BEN has to block until the port is ready.

Keep in mind that the ports shown in the schematic are the ports which will be used as write targets by the neighbors. Also, the `isDataOutValid` bit from each port should also be connected to the `Next PC logic` module of the neighbor BEN, in order to know whether the port output has actually be consumed or not.

The `Port Decoder` and the `Port Multiplexer` are parts of the BEN entity. The ports are part of the top module, responsible for connecting together the nodes.

##### Port writer

![Port writer](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/PortWriter.svg)

The above schematic shows the inputs and outputs of the `Port Decoder` and `Port Multiplexer` for the writing part of the controller. 

The `Port Decoder` takes as input the port index, the `writeEnable` flag and the data which it should forward to the correct port. The data signal is shared between the 4 ports, since there's no need to output it 4 times (the `writeEnable` bits take care of notifying the correct port). 

The `Port Multiplexer` collects all the relevant outputs from the 4 ports, and selects the correct one based on the specified port index. For a write-to-port operation, the BEN is only interested in whether the value written has been consumed by the other side of the port. So, the only singal it's interested in is the `isDataOutValid` flag of each port. When this bit is set to 1, the BEN executing the write can continue its execution to the next instruction.

Similar to the `Port Reader` part of the controller, the decoder and the muxer are parts of the BEN, and the 4 ports are part of the top level module. 

I could have combined both decoders and muxers on the same diagram, but it might have made things complicated, because 8 ports are needed for the complete schematic. Remember, that due to potential signal conflicts, one node always writes to a port and the other always read from it.

#### Arithmetic Logic Unit output wiring

![ALU output](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/ALUWriteback_2.svg)

The schematic above shows the wiring for the `ALU` output `Y`. It's connected to both the `dD` input of the `Register File` and the `dataIn` input of the `Port Writer`. 

The correct enable bit is set based on various signals from the `Instruction Decoder`.
* If `dst_isPort` is 0, then the `writeEnable` input of the `Register File` is set to the value of the `writeEnable` output of the `Instruction Decoder`, and the `writeEnable` input of the `Port Writer` is set to 0 (`X AND 0 = 0`).
* If `dst_isPort` is 1, then the `writeEnable` input of the `Register File` is set to 0, independent of the value of the `writeEnable` output from the `Instruction Decoder`. On the other hand, the `writeEnable` input of the `Port Writer` is set to the value of the `writeEnable` output of the `Instruction Decoder` (`X AND 1 = X`).

#### Next PC logic

Up until now I've tried to explain the part of the circuit responsible for executing a single instruction. The last step is to update the program counter (`PC`) every time the current instruction is executed (e.g. the `ALU` result has been written to the `Register File`, a port has been read successfully, etc.).

There are 3 cases for calculating the next `PC`. 

1. Normal flow: Increment `PC` by 1 to point to the next instruction.
2. Jump: Increment `PC` by the amount specified by the jump operand (either the value of a register in the case of JRO, or a constant value stored in the lower 16 bits of the instruction).
3. Block execution: In case the current instruction involves a port, the BEN should wait until the port is ready in order to move on to the next instruction.

There's also a special case. When the node executes the last instruction, it should continue from the top. At the moment, I think the easiest way is to let the assembler handle this case, by adding an extra, hidden, unconditional jump at the end of the program. As I've mentioned before, this isn't a cycle accurate implementation of the TIS-100 CPU at the moment, so this won't do any harm. 

Below is the schematic of the `Next PC logic` part.

![Next PC logic](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/NextPCLogic.svg)

There are 5 inputs (except from the `PC` register) to the `Next PC logic` module. 

1. `isReadPortReady`: Indicates whether the node has to block execution until an `RDP` instruction is executed. If the current instruction does not involve a port, this input will be 1 (`NOT srcA_isPort`). If the current instruction is a port instruction, then the `isDataOutValid` output of the `Port Reader` will determine if the instruction has been executed.
2. `isWritePortReady`: Similarly to the `isReadPortReady`, this input indicates if the node should block execution until a write instruction is complete. If the current instruction does not involve a port, this input will be 1 (`NOT dst_isPort`). If the current instruction is a port instruction, then the `isDataOutValid` output of the `Port Writer` will determine if the node should continue execution or not.
3. `jmpDelta`: In case the current instruction is a jump, this input determines how many instructions the node should jump (signed). Similarly to the second `ALU` source operand, the value is determined based on the `containsIMM` output of the `Instruction Decoder`. It can be either the value of the second source register (in case of a `JRO reg`), or the value of the constant stored in the lower half of the instruction.
4. `isJump`: This input is connected directly to the `isJmp` output of the `Instruction Decoder`.
5. `takeJump`: In case `isJump` is 1, this input indicates if the node should jump to the specified target, or it should continue to the next instruction (jump condition is false).

The `Condition Decoder` part simply determines if the the jump should be taken or not. The logic is simple enough, but I didn't included it in the schematic, in order to simplify things a bit.

`Condition Decoder` takes 3 inputs. 

1. `jmpCondition`: The output of the `Instruction Decoder`
2. `isZero`: The `ALU` output indicating whether the result is 0 or not.
3. `isLessThan`: The `ALU` output. Note that the `ALUop` during a Jxx instruction is `SLT`, which compares the 1st source operand to 0.

The table below shows the logic for the various jump conditions.

condition | test
----------|-----
JEZ | (isZero & 1) OR (isLessThan & 0)
JNZ | NOT (isZero & 1) OR (isLessThan & 0)
JGZ | NOT ((isZero & 1) OR (isLessThan & 1))
JLZ | (isZero & 0) OR (isLessThan & 1)

With the above inputs, `Next PC logic` can now calculate the new `PC`. 

* If any of the `isReadPortReady` or `isWritePortReady` is 0, then `NewPC = PC`.
* Otherwise, if `isJump` is 0 or `takeJump` is 0, `NewPC = PC + 1`
* Otherwise, `NewPC = PC + jmpDelta`

[VHDL](https://github.com/jdryg/tis100cpu/blob/master/next_pc.vhd)

#### Truth table

Below is the a table with all the `Instruction Decoder` outputs for all valid instructions. Also in [XLS format](https://github.com/jdryg/tis100cpu/blob/master/InstructionDecoderTruthTable.xls) if the table isn't easily readable.

Instr|dst|srcA|srcB|imm|aluOp|srcA_isP|dst_isP|enWrite|containsIMM|isJmp|jmpCond
-----|---|----|----|---|-----|--------|-------|-------|-----------|-----|-------
ADD rD, rA, rB|rD|rA|rB|0|00|0|0|1|0|0|111
ADD rD, rA, imm|rD|rA|NIL|imm|00|0|0|1|1|0|111
SUB rD, rA, rB|rD|rA|rB|0|01|0|0|1|0|0|111
SUB rD, rA, imm|rD|rA|NIL|imm|01|0|0|1|1|0|111
NEG rD, rA|rD|rA|NIL|1|10|0|0|1|1|0|111
RDP rD, pA|rD|pA|NIL|0|00|1|0|1|0|0|111
WRP pD, rA|pD|rA|NIL|0|00|0|1|1|0|0|111
WRP pD, imm|pD|NIL|NIL|imm|00|0|1|1|1|0|111
JMP cond, imm|NIL|ACC|NIL|imm|11|0|0|0|1|1|cond
JMP cond, rA|NIL|ACC|rA|0|11|0|0|0|0|1|cond