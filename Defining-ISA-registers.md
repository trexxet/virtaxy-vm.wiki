* ISA registers are defined in text file, which should be set as `set(REGISTERS_SRC, "your_register_file.txt")` in ISA `CMakeLists.txt`
* Registers may be in groups or groupless; a group is a bigger register containing sub-registers
* Groups are defined by letters, e.g. `a`, `b`, etc.
* All groups are 64 bit length
* Sub-registers are defined by patterns with bitmasks: `pattern (bitmask range)`. Pattern must include the `?` char, in which the group letter is be placed. For example, consider having three patterns `?x (0, 15)`, `?h (8, 15)`, `?l (0, 7)` and two groups `ab`. This would produce registers `ax`, `bx`, `ah`, `bh`, `al`, `bl`, where `al` refers to lower 8 bits of `ax` and `bh` refers to bitmask 0xFF00 of `bx`. Bitmask `(0, 63)` would define the full group register,
* Groupless registers may be public (visible to program) or private (visible only to machine)
* Groupless registers should have the bitmask too
* The following keywords (case-sensitive) are used: <br>
**Groups** - the next word will describe the register groups (letters without delimeters)<br>
**Private** - following registers would be defined private <br>
**Public** - following registers would be defined public
* Three groupless registers must be defined: `bp` - base stack pointer, `sp` - top stack pointer, `ip` - instruction pointer. They are available in ISA commands as `BP`, `SP` and `IP`.
* For your convenience, you may define groupless registers `t0` and `t1` which would be accessible in ISA commands as `T0` and `T1`. They may be used as temporarily registers for some operations.
* Register definitions may have commentaries - everything after bitmask is not parsed
* **Don't forget to check the [example arch](https://github.com/trexxet/virtaxy-vm/blob/master/isa/virtaxy)**

Example of `Registers.txt`:
```
r?x (0, 63)
e?x (0, 31)
?x  (0, 15)
?h  (8, 15)
?l  (0, 7)

Groups: abcd

Public:
bp (0, 63) - stack base pointer
sp (0, 63) - stack top pointer

Private:
t0 (0, 63) - temporary register 0
t1 (0, 63) - temporary register 1
ip (0, 63) - instruction pointer
```
This would define x86-like GPR from RAX to RDX with the bits access as EAX, AX, AH, AL; system registers IP, BP, SP and private temporarily registers T0 and T1.

You may define RISC-like register set without groups and patterns; however, special registers such as MIPS `$zero` are not supported yet:
```
Public:
bp (0, 63) - stack base pointer
sp (0, 63) - stack top pointer
v0 (0, 63)
v1 (0, 63)
a0 (0, 63)
t0 (0, 63)

Private:
ip (0, 63) - instruction pointer