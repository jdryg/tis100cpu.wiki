# TIS-100 CPU in VHDL

Table of Contents

1. [Intro](https://github.com/jdryg/tis100cpu/wiki/Intro)
2. [TIS-100 Basic Execution Node architecture](https://github.com/jdryg/tis100cpu/wiki/TIS-100-Basic-Execution-Node-architecture)
3. [Reduced Instruction Set](https://github.com/jdryg/tis100cpu/wiki/Reduced-Instruction-Set)
4. [Instruction Encoding](https://github.com/jdryg/tis100cpu/wiki/Instruction-Encoding)
5. [Ports](https://github.com/jdryg/tis100cpu/wiki/Ports)
6. [Basic Execution Node internals](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals)
  0. [High level view](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#high-level-view)
  1. [Instruction Decoder](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#instruction-decoder)
  2. [Register File](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#register-file)
  3. [Instruction Decoder to Register File connection](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#instruction-decoder-to-register-file-connection)
  4. [Arithmetic Logic Unit input wiring](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#arithmetic-logic-unit-input-wiring)
  5. [Port Controller](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#port-controller)
  6. [Arithmetic Logic Unit output wiring](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#arithmetic-logic-unit-output-wiring)
  7. [Next PC logic](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#next-pc-logic)
  8. [Truth table](https://github.com/jdryg/tis100cpu/wiki/Basic-Execution-Node-internals#truth-table)
7. [Enhancements](https://github.com/jdryg/tis100cpu/wiki/Enhancements)
  1. [Single cycle SWP](https://github.com/jdryg/tis100cpu/wiki/Enhancements#single-cycle-swp)
  2. [Zero-cycle jump to top](https://github.com/jdryg/tis100cpu/wiki/Enhancements#zero-cycle-jump-to-top)
