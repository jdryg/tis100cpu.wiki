In TIS-100, nodes communicate through ports. Each node is connected to its immediate neighbors (`UP, DOWN, LEFT and RIGHT`). Once a node executes a `WRP` (write port) or `RDP` (read port) instruction, it stalls its execution until the neighbor node executes the opposite instruction. 

A port is implemented as a simple FSM with 3 states, `EMPTY, WAITING_READ, WAITING_WRITE`.

Each port connects 2 nodes. One node can write to the port, the other can read from it. The actual implementation resembles a simple register (clocked process), with an extra output indicating whether the outgoing data is valid. This is needed in order for the nodes to tell when they should continue execution or stall at the port instruction (until the data is ready).

Initially the port is in the `EMPTY` state, meaning that its contents are undefined. From this state, there are 2 possible transitions.

1. One of the nodes executes an RDP instruction. 

    In this case, the FSM transitions to the `WAITING_WRITE` state. Since the port was idle, the node reading the port should wait for the corresponding write from the other node. If the other node executes a write instruction, the data output is set, the flag indicating that the data is valid is set to `true` and the port transitions to the `EMPTY` state (transition actually occurs on the next clock cycle, so both nodes have 1 cycle to digest the new output). Both nodes see that the valid flag is true and unblock execution by changing their program counters (`PC`) to point to the next instruction. 

2. One of the nodes executes a WRP instruction.

    In this case, the input data is stored in the port's register (internal signal), and the FSM transitions to `WAITING_READ` state. At this state, the port waits until the other node executes an `RDP` instruction. Once such instruction is executed, the data is transfered from the internal signal to the output, the valid flag is set to true and the FSM transitions to the `EMPTY` state. Both nodes see that the valid flag is true and unblock execution by changing their program counters (`PC`) to point to the next instruction. Until then, the node writing to the port should be stalled.

There is a chance that both nodes read and write to the same port at the same time (both `readEnable` and `writeEnable` signals turn 1 in the same clock cycle). In this case, the port favors the write over the read, and the FSM should behave the same as in case 2 above.

```
TODO: FSM drawing (either image or ASCII)
```

In order to avoid signal conflicts when both nodes try to read from a port, or write to it, at the same time, each node connects to its neighbors using 2 ports in each direction. This simplifies the design of the port entity, but it might complicate things on the higher-level module (the actual CPU which will be responsible for coordinating signals). 

Below is a simplified ASCII drawing showing the connections between a central node and its neighbors, through ports.

```
              *---*
              |   |
              | U |
              |   |
              *---*
               ^ |
               | ˇ
               P P
               ^ |
               | ˇ
*---*         *---*         *---*
|   |<-- P <--|   |<-- P <--|   |
| L |         | C |         | R |
|   |--> P -->|   |--> P -->|   |
*---*         *---*         *---*
               ^ |
               | ˇ
               P P
               ^ |
               | ˇ
              *---*
              |   |
              | D |
              |   |
              *---*
```

[VHDL](https://github.com/jdryg/tis100cpu/blob/master/node_port.vhd) [Testbench](https://github.com/jdryg/tis100cpu/blob/master/node_port_tb.vhd)

Next: [Basic Execution Node implementation](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-implementation)