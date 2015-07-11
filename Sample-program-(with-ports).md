Simple program which reads a value from the `UP` port, doubles it and writes the result to the `DOWN` port. High level version is written as a function to imply that the arguments come from a different node and the result is written to a different node.

### High level version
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
