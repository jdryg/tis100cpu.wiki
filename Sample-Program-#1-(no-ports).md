### High level version
```
const int a = 5;
const int b = 3;

int iteration_counter = a;
int sum = 0;
do {
  sum += b;
} while(--iteration_counter != 0)
```

#### TIS-100 Assembly

```
# Calculate res = 5 * 3
1.  MOV 5, ACC   # iteration_counter = 5;
2.  SAV          # BAK = iteration_counter;
3.  MOV 0, ACC   # res = 0;
4.  LOOP: ADD 3  # res += 3;
5.  SWP          # ACC = iteration_counter; BAK = res;
6.  SUB 1        # iteration_counter -= 1;
7.  JEZ END      # if (iteration_counter == 0) goto END;
8.  SWP          # ACC = res; BAK = iteration_counter;
9.  JMP LOOP     # goto LOOP;
10. END: SWP     # ACC = res (= 5 * 3)
```

#### Machine language (w/o dedicated SWP instruction)

The above TIS-100 program translates to the following machine instructions

```
1.  ADD ACC, NIL, 5   ; 0x80800005
2.  ADD BAK, ACC, NIL ; 0x01100000
3.  ADD ACC, NIL, 0   ; 0x80800000
4.  ADD ACC, ACC, 3   ; 0x80900003
5.  ADD TMP, ACC, NIL ; 0x01900000
    ADD ACC, BAK, NIL ; 0x00A00000
    ADD BAK, TMP, NIL ; 0x01300000
6.  SUB ACC, ACC, 1   ; 0x84900001
7.  JMP EQUAL, 5      ; 0xCC100005
8.  ADD TMP, ACC, NIL ; 0x01900000
    ADD ACC, BAK, NIL ; 0x00A00000
    ADD BAK, TMP, NIL ; 0x01300000
9.  JMP ALWAYS, -9    ; 0xC010FFF7
10. ADD TMP, ACC, NIL ; 0x01900000
    ADD ACC, BAK, NIL ; 0x00A00000
    ADD BAK, TMP, NIL ; 0x01300000
```

> NOTE: Some of the instructions above could have been encoded differently. Since a + b = b + a and NIL is always equal to 0, instructions like `ADD ACC, BAK, NIL` could have multiple different encodings. E.g.

> ```
ADD ACC, BAK, NIL; 0x00A00000
ADD ACC, NIL, BAK; 0x00880000
ADD ACC, BAK, 0;   0x80A00000
```

> It's up to the assembler to decide which encoding to use in the end.

#### Machine language (with dedicated SWP instruction)

```
1.  ADD ACC, NIL, 5   ; 0x80800005
2.  ADD BAK, ACC, NIL ; 0x01100000
3.  ADD ACC, NIL, 0   ; 0x80800000
4.  ADD ACC, ACC, 3   ; 0x80900003
5.  SWP               ; 0x10000000
6.  SUB ACC, ACC, 1   ; 0x84900001
7.  JMP EQUAL, 3      ; 0xCC100003
8.  SWP               ; 0x10000000
9.  JMP ALWAYS, -5    ; 0xC010FFFB
10. SWP               ; 0x10000000
```
