* Instructions are defined in text file, which should be set as `set(ISA_SRC, "your_ISA_file.txt")` in ISA `CMakeLists.txt`
* Instruction definition begins with it's hex opcode followed by a colon. After a colon comes the mnemonic name of instruction with it's argument types. Arguments are separated by comma and may be of `reg` or `num` type. Argument type is followed by it's index; arguments are enumerated sequentially: <br>
`3F: bg reg1, num2, reg3`
* `reg` type contains an index of register in register table. To read it or write it, use `READ_REG` or `WRITE_REG` macros (see later).
* `num` type contains a constant number.
* After mnemonic & arguments definition you may leave a commentary beginning with `-`: <br>
`3F: bg reg1, num2, reg3 - branch at reg3 if reg1 > num2`
* The next lines till the new instruction definition or EOF are the C code executed by machine when this command is processed. For your convenience, you may use designated macro "language" [VLLM](https://github.com/trexxe* **Don't forget to check the [example arch](https://github.com/trexxet/virtaxy-vm/blob/master/isa/virtaxy)**
t/virtaxy-vm/blob/master/machine/vllm.h) (Virtaxy Low-Level Macros), which gives you easy access to internal machine structure. Actually, instruction code is just inserted in machine code as-is, so you may try using some complex C constructions. A few examples: <br>
```
3F: bg reg1, num2, reg3 - branch at reg3 if reg1 > num2
    IF (READ_REG(arg1) > arg2) WRITE_REG(IP, READ_REG(arg3));
    ELSE WRITE_REG(IP, READ_REG(IP) + 4);
```
```
51: out reg1 - print reg1 to terminal
    printf("%lld\n", READ_REG(arg1));
    WRITE_REG(IP, READ_REG(IP) + 4);
```
* Inside the code, you can address the arguments by `arg` and index: `arg1` will refer to `reg1` or `num1`.
* There are 3 registers with macro-ed index: `IP` (instruction pointer)`, `BP` (base stack pointer) and `SP` (top stack pointer)`. E.g., to tell machine to advance to the next command, do `WRITE_REG(IP, READ_REG(IP) + 4)`.
* **Don't forget to check the [example arch](https://github.com/trexxet/virtaxy-vm/blob/master/isa/virtaxy)**
