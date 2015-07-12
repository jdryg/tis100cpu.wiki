Simple program which reads a value from the `UP` port, doubles it and writes the result to the `DOWN` port. High level version is written as a function to imply that the arguments come from a different node and the result is written to a different node.

#### High level version
```
int mult2(int a) {
  return a * 2;
}
```

#### TIS-100 Assembly

```
# Double the value read from the UP port and write it to the DOWN port
1. MOV UP, ACC   # ACC = a = readPort(UP);
2. ADD ACC       # ACC += ACC;
3. MOV ACC, DOWN # writePort(DOWN, ACC);
```

#### Machine language (with dedicated port instructions)

The above TIS-100 program translates to the following machine instructions

```
1. RDP ACC, UP      ; 0x20800000
2. ADD ACC, ACC, ACC; 0x00940000
3. WRP DOWN, ACC    ; 0x24910000
```

#### Simulation snapshot

[![Simulation snapshot](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/ProgWithPortsSim.png)](https://cdn.rawgit.com/jdryg/tis100cpu/master/images/ProgWithPortsSim.png)

Click to enlarge

The above image shows the first clock cycles from the simulation. The only noteworthy observation is that `O_pdw_data` output port changes twice between writes. This is because, the `dst` part of each instruction is used both as input to the `Register File` and as input to the `Port Writer`. During instructions 1 and 2, the destination register is `ACC` which has the same index as the `DOWN` port (`001`).

Either way, the node behaves correctly, because `O_pdw_writeEnable` switches to 1 when the 3rd instruction is executed.