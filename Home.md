# RAINVM DOCUMENTATION
I decided to put this whole doc on 1 page since it's so simple.

## INSTRUCTIONS
- HALT ``Halts the CPU and terminates the program``
- RESET ``Resets all Registers (besides RI) to 0 and starts the code from the top.``
- NL ``Unused. Does nothing.``
- MOV ``ARGS: <DATA> <REGISTER>`` ``moves data to a register, you can also move one register to another``
- PUSH ``ARGS: <DATA>`` ``Pushes data to the stack.``
- POP ``Pops data from the stack and moves it to the R Register``
- ADD ``ARGS: <A> <B>`` ``Adds 2 values and moves the result to the R Register``
- SUB ``ARGS: <A> <B>`` ``Subtracts 2 values and moves the result to the R Register``
- MUL ``ARGS: <A> <B>`` ``Multiplies 2 values and moves the result to the R Register``
- DIV ``ARGS: <A> <B>`` ``Divides 2 values and moves the result to the R Register``
- PRINT ``ARGS: <A>`` ``Prints a number as a Hex value``
- PRINTASASCII ``ARGS <A>`` ``Prints a number as an ASCII character``
- SLEEP ``ARGS: <MS>`` ``Stops the program for a set time``
- MEMDUMP ``Dumps memory to a file``
- JUMP ``ARGS: <INSTRUCTION>`` ``Jumps to a specific instruction. *NOTE, THIS IS NOT A LINE NUMBER, BUT THE NUMBER OF AN INSTRUCTION! NUMBERS ARE ALSO CONSIDERED INSTRUCTIONS!*``
- JUMPIFEQ ``ARGS: <A> <B> <INSTRUCTION>`` ``Jumps to a specific instruction if A and B are equal.``
- JUMPIFNEQ ``ARGS: <A> <B> <INSTRUCTION>`` ``Jumps to a specific instruction if A and B are not equal.``
- JUMPIFGT ``ARGS: <A> <B> <INSTRUCTION>`` ``Jumps to a specific instruction if A is greater than B.``
- JUMPIFLT ``ARGS: <A> <B> <INSTRUCTION>`` ``Jumps to a specific instruction if A is less than B.``
- JUMPIFGOE ``ARGS: <A> <B> <INSTRUCTION>`` ``Jumps to a specific instruction if A is greater or equal to B.``
- JUMPIFLOE ``ARGS: <A> <B> <INSTRUCTION>`` ``Jumps to a specific instruction if A is less or equal to B.``

## REGISTERS
- REG_A
- REG_B
- REG_C
- REG_R ``Result Register, updated by instructions like POP, or the math instructions.``
- REG_RI ``not reset when calling the RESET instruction``

## FLAGS
flags are called like instructions, but they set values internally.
- SILENT ``Silences everything besides HALT, PRINT, and PRINTASASCII.``
- UNSILENT ``Disables SILENT``