#### Assembly

```
# Calculate res = 5 * 3
1.  MOV 5, ACC   # iteration_counter = 5;
2.  SAV          # BAK = iteration_counter;
3.  MOV 0, ACC   # sum = 0;
4.  LOOP: ADD 3  # sum += 3;
5.  SWP          # ACC = iteration_counter; BAK = sum;
6.  SUB 1        # iteration_counter -= 1;
7.  JEZ END      # if (iteration_counter == 0) goto END;
8.  SWP          # ACC = sum; BAK = iteration_counter;
9.  JMP LOOP     # goto LOOP;
10. END: SWP     # ACC = sum = 5 * 3
```

#### Machine language

The above TIS-100 program translates to the following machine instructions

```
1.  ADD ACC, ACC, 5   ; 0x80900005
2.  ADD BAK, ACC, NIL ; 0x01100000
3.  ADD ACC, ACC, 0   ; 0x80900000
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