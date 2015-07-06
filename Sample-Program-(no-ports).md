#### Assembly

```
# Calculate sum = 5 * 3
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

```
TODO: 
```
