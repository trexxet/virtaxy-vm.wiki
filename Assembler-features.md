* Assembler supports labels, constants, variables, reserved memory, expressions, commentaries.
* Assembler is double-pass, so labels can be used before definition.
* Indentation is done by tabs or spaces.
* Syntax is Intel-like - no need in marking registers with special characters.
* Labels, constants, variables and reserved memory are symbols. Correct regexp for symbol name is `[a-zA-Z_\.][a-zA-Z0-9_\.]*`.
* Labels are declared as `name:` and used as `name` as a constant referring to label address.
* Constants are declared as `name equ value`.
* Variables are declared as `name var value`. This reserves one word of memory addressed by `name` and containing `value`.
* Reserved memory is declared as `name res size`. This reserves `size` words of zeroed memory addressed by `name`.
* Commentaries begin with `;` and end at the end of line.
* Expressions may contain other symbols, even that are declared after the expression.
* Expressions support operations `+`, `-` (both binary and unary), `*`, `/` (division by 0 check is performed), parenthesis. Precedence is respected, so 3+2*2 is 7 and (3+2)*2 is 10.
* Numbers may be written in decimal (27), hexadecimal prefix (0x1B), hexadecimal postfix (1Bh), octal (033) or binary (11011b) form. Numbers are case-insensitive, so you can write 0x1B as well as 0x1b or 0X1B.
* Constants, variables and reserved memory use expressions as their values.
* **Don't forget to check the [example arch](https://github.com/trexxet/virtaxy-vm/blob/master/isa/virtaxy)**