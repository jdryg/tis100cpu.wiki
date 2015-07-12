The following program reads 4 inputs (a, b, c, d) from the `UP` port and writes `a + b - c` to the `LEFT` port, and `d` to the `DOWN` port.

#### TIS-100 Assembly

```
1. MOV UP, ACC   # ACC = a = readPort(UP);
2. ADD UP        # ACC += b = readPort(UP);
3. SUB UP        # ACC -= c = readPort(UP);
4. MOV ACC, LEFT # writePort(LEFT, ACC);
5. MOV UP, DOWN  # writePort(DOWN, d = readPort(UP));
```

#### Machine language (with RDP/WRP)

```
1. RDP ACC, UP       ; 0x20800000
2. RDP TMP, UP       ; 0x21800000
   ADD ACC, ACC, TMP ; 0x009C0000
3. RDP TMP, UP       ; 0x21800000
   SUB ACC, ACC, TMP ; 0x049C0000
4. WRP LEFT, ACC     ; 0x25100000
5. RDP TMP, UP       ; 0x21800000
   WRP DOWN, TMP     ; 0x24B10000
```

#### Machine language (without RDP/WRP)

```
1. ADD ACC, UP, NIL  ; 0x20800000
2. ACC ACC, UP, ACC  ; 0x20840000
3. ISUB ACC, UP, ACC ; 0x2C840000
4. ADD LEFT, ACC, NIL; 0x25100000
5. ADD DOWN, UP, NIL ; 0x28810000
```