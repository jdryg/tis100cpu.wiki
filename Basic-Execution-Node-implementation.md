Below is a flow graph of the BEN. 

![BEM flow](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/BEM-HighLevel.svg)

At each clock cycle:

1. The current program counter (`PC`) is passed to the `Instruction Memory`. 
2. The output of the `Instruction Memory` module is the current instruction, which is passed to the `Instruction Decoder`. 
3. The decoder breaks up the instruction and outputs all available information, such as the destination and source ports/registers, flags indicating which of the destination and the first source operand are registers or ports, etc. More details about the various outputs on the `Instruction Decoder` below.
4. The decoder's output is forwarded to the `Register File`, the `Port Controller` and the `ALU operand logic`. All those modules are responsible to feed the `ALU` with the correct data. `ALU operand logic` is just a bunch of multiplexers, and it will not be implemented as a separate entity. I grouped all that logic into one box in order to simplify the graph.
5. The `ALU` calculates the new value and feeds it to the `Register File` and the `Port Controller` (TODO: this bit isn't visible in the graph). Deciding which one is the true receiver of the result (reg or port) is performed through a bunch of multiplexer, as with the `ALU operand logic`.
6. The `Next PC logic` module is responsible for deciding the next program counter. Depending on the current instruction, it might be the next instruction (normal flow), it might be any other instruction in the current program (jump), it might be the first program instruction (end of program has been reached), or it might be the same as before (`NewPC = PC`) in case the CPU should stall waiting for a port to be ready.

#### Instruction Decoder

![Instruction Decoder](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/InstructionDecoder.svg)

VHDL Testbench

```
TODO: Links to sources
```

As mentioned above, the `Instruction Decoder` gets as input the current instruction from the `Instruction Memory` and outputs several signals. 

1. `dst`: 3-bit port or register index, used as the destination of the current instruction
2. `srcA`: 3-bit port or register index, used as the 1st operand
3. `srcB`: 2-bit register index, used as the 2nd operand
4. `imm`: The lower 16 bits of the instruction
5. `aluOp`: 2-bit signal used to select the correct operation in the `ALU`
6. `srcA_isPort`: flag indicating if `srcA` is a port (1) or a register (0)
7. `dst_isPort`: flag indicating if `dst` is a port (1) or a register (0)
8. `regWrite`: flag used as input to the `Register File`/`Port Controller` to enable writebacks from the `ALU` to the specified destination register/port.
9. `containsIMM`: flag indicating whether the 2nd source operand should be read from `srcB` (0) or `imm` (1)

#### Register File

![Register File](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/RegisterFile.svg)

[VHDL](https://github.com/jdryg/tis100cpu/blob/master/register_file.vhd)
[Testbench](https://github.com/jdryg/tis100cpu/blob/master/register_file_tb.vhd)

The `Register File` is a simple clocked process, holding 4 registers (`NIL`, `ACC`, `BAK` and `TMP`). Reads are performed asynchronously (whenever `rA` or `rB` change, `dA` and `dB` change), but the write is performed on the rising edge of the clock.

#### Instruction Decoder to Register File connection

![IDtoRF](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/IDtoRF_2.svg)

The image above shows the connections between the `Instruction Decoder` and the `Register File`. `dst`, `srcA` and `srcB` are wired to the corresponding ports of the `Register File` even though some of them might be invalid (e.g. if `srcA` is a port index, reading the corresponding register doesn't make much sense; this will be taken care by the `ALU operand logic` module).

The `writeEnable` bit of the `Register File` is enabled only if `regWrite` is 1 and the `dst_isPort` is 0. Otherwise, the multiplexer will output 0, meaning that the `ALU` result will not be written to the `Register File`. 

#### Arithmetic Logic Unit wiring

![IDtoRFtoALU](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/IDtoRFtoALU.svg)

> Sorry about the wiring. I hope it makes sense.

The `ALU` is simple. It gets 2 input operands and a 2-bit signal indicating the operation to be performed, and outputs the result of the operation. ([VHDL](https://github.com/jdryg/tis100cpu/blob/master/alu.vhd), [Testbench](https://github.com/jdryg/tis100cpu/blob/master/alu_tb.vhd))

The image above shows the wiring to the `ALU`. 
* Operand A is selected based on the value of the `srcA_isPort` bit. If the bit is 0, operand A is the value read from the `Register File`. If the bit is 1, operand A is the value read from the corresponding port (schematic of the port controller will be shown later; once I figure out how to implement it). 
* Operand B is selected based on the value of the `containsIMM` bit. If the bit is 0, operand B is the value read from the `Register File`. If the bit is 1, operand B is the immediate value extracted from the instruction.

To keep the schematic clean, wiring back from the `ALU` to the `Register File` is not included. I'll come up to it again later. Also, the wiring from the `Instruction Decoder` to the `Register File`, which has been described in the previous section, has been removed. 

Note that the `ALU operand logic` from the flow graph at the start of this page is assumed to contain the 2 multiplexers used in this diagram. That's why I said it will not be implemented as a separate module.

#### Port Controller

> CAUTION: This part might (and probably will) change once I get the chance to try an implement this in VHDL. Something feels wrong in the description below, but I cannot figure it out at the moment. 

##### 1st approach

![Port controller](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/PortController.svg)

The image above shows the inputs and outputs of the `Port Controller`. Each BEN has one of these in it. Each `Port Controller` includes the 4 ports which are writable by the current BEN, and it's wired to the corresponding ports of the neighbor BENs. 

Inputs:
* `portID`: The port index the current instruction is referencing.
* `dataOut`: The data that should be written to the specified port, if `writeEnable` is 1.
* `writeEnable`, `readEnable`: Flags indicating whether the current instruction wants to write or read to/from the specified port.
* `dataInXXX`, `dataInValidXXX`: These are the outputs of the corresponding ports from the specified neighbor.
* `dataOutXXXConsumed`: Flag indicating whether the data has been consumed by the corresponding BEN.

Outputs: 
* `dataOutConsumed`: Combined 1-bit flag indicating whether the data has been consumed by the specified port.
* `dataIn`, `dataInValid`: The data and the valid flag from the specified port.

```
TODO: dataOutXXConsumed and dataInValidXXX seem to be conflicting. Do I need a separate flag to see if the data has been consumed by the neighbor? 
```

##### 2nd approach

A different design can be implemented, by breaking the controller into 3 different parts. The first part will be responsible for selecting the correct port, and forwarding the enable bits and data to it. The second part will include the 8 ports surrounding the current node. The last part will take all the signals from the 8 ports, select the correct one based on the specified port index, and forward them to the BEN. 

Part 1 and 3 will probably be included inside the BEN. Part 2 (the 8 ports) will not be part of a BEN, but they will be part of the top module (the CPU). This way, the CPU will be responsible for making the connections between the nodes and the various ports, in order to create the grid.

This approach seems more reasonable, but I haven't tried to implement either of them at the moment. Will come back later for corrections.

#### Next PC logic

`TODO`