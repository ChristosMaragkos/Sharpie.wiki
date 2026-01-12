# Sharpie Assembly Reference
The Sharpie Instruction Set Architecture (ISA) is a 16-bit, Little-Endian, RISC-inspired language. It is designed for simplicity, with every instruction executing in a single clock cycle. 

> [!WARNING]
> The ISA is currently in version 0.1 (Alpha). Mnemonics, opcodes, and timings are subject to change in future versions.

## Registers
The Sharpie features 16 general-purpose 16-bit registers, labeled `R0` through `R15`.
- **R0 - R15**: General purpose.
- **Flags**: A specialized internal register used for conditional branching (Zero, Negative, Carry, Overflow).
- **PC**: The Program Counter (not directly addressable, manipulated via JMP/CALL).

## Instruction Encoding & Families
Sharpie uses a variable-length instruction set (1 to 4 bytes).
- **Family Opcodes**: For certain instructions (like `LDI` or `SONG`), the first register argument is encoded directly into the lower nibble of the opcode byte. For example, `LDI R0` is `0x20`, while `LDI R1` is `0x21`.
- **Little-Endian**: Multi-byte values (Words) are stored and read with the Least Significant Byte first.

## Instruction Set Table
The below table contains all of the instructions and their function as a quick reference. If you're planning on writing Sharpie games, I strongly suggest you keep it somewhere locally. If it's not included with your SDK binary, a copy of it will be in `/tools/Sharpie.Sdk/docs/` folder of the repository.

| Opcode | Mnemonic | Arguments | Length | Description | **ALT Prefix Function** |
| :---: | :---: | :---: | :---: | :--- | :--- |
| `0x00` | **NOP** | - | 1 | No operation. | - |
| `0x01` | **MOV** | R, R | 2 | Copy value from R2 to R1. | - |
| `0x10` | **LDM** | R, W | 4 | Load 16-bit word from address W to R. | **Load 8-bit byte** from address W. |
| `0x11` | **LDP** | R, R | 2 | Load word from [R2] into R1. | **Load 8-bit byte** from [R2]. |
| `0x20-0x2F` | **LDI** | R, W | 3 | **Family.** Load immediate word W into Rn. | - |
| `0x30-0x3F` | **STM** | R, W | 3 | **Family.** Store word from Rn to address W. | **Store 8-bit byte** from Rn to W. |
| `0x40` | **ADD** | R, R | 2 | R1 = R1 + R2. Updates Z, N, C, V. | - |
| `0x41` | **SUB** | R, R | 2 | R1 = R1 - R2. Updates Z, N, C, V. | - |
| `0x42` | **MUL** | R, R | 2 | R1 = R1 * R2. Sets C/V if result > 65535. | - |
| `0x43` | **DIV** | R, R | 2 | R1 = R1 / R2. (Div by 0 sets Overflow/Zero). | - |
| `0x44` | **MOD** | R, R | 2 | R1 = R1 % R2. | - |
| `0x45` | **AND** | R, R | 2 | Bitwise AND. | - |
| `0x46` | **OR** | R, R | 2 | Bitwise OR. | - |
| `0x47` | **XOR** | R, R | 2 | Bitwise XOR. | - |
| `0x48` | **SHL** | R, R | 2 | Logical shift left R1 by (R2 & 0xF). | - |
| `0x49` | **SHR** | R, R | 2 | Logical shift right R1 by (R2 & 0xF). | - |
| `0x4A` | **CMP** | R, R | 2 | Internal subtraction to set flags. | - |
| `0x4B` | **ADC** | R, R | 2 | Add with Carry: R1 + R2 + C. | - |
| `0x50` | **INC** | R | 2 | Increment register R by 1. | - |
| `0x51` | **DEC** | R | 2 | Decrement register R by 1. | - |
| `0x52` | **NOT** | R | 2 | Bitwise NOT (Invert all bits). | - |
| `0x53` | **NEG** | R | 2 | Two's complement negation (0 - R). | - |
| `0x60` | **IADD** | R, B | 3 | Add immediate byte B to R. | **Add byte B to word at [R]**. |
| `0x61` | **ISUB** | R, B | 3 | Subtract immediate byte B from R. | **Sub byte B from word at [R]**. |
| `0x62` | **IMUL** | R, B | 3 | Multiply R by immediate byte B. | **Mul word at [R] by B**. |
| `0x63` | **IDIV** | R, B | 3 | Divide R by immediate byte B. | **Div word at [R] by B**. |
| `0x64` | **IMOD** | R, B | 3 | Modulo R by immediate byte B. | **Mod word at [R] by B**. |
| `0x65` | **IAND** | R, B | 3 | Bitwise AND R with byte B. | **And word at [R] with B**. |
| `0x66` | **IOR** | R, B | 3 | Bitwise OR R with byte B. | **Or word at [R] with B**. |
| `0x67` | **IXOR** | R, B | 3 | Bitwise XOR R with byte B. | **Xor word at [R] with B**. |
| `0x68` | **ICMP** | R, B | 3 | Compare R with immediate byte B. | **Compare word at [R] with B**. |
| `0x69` | **DINC** | R | 2 | Increment word at memory address [R]. | - |
| `0x6A` | **DDEC** | R | 2 | Decrement word at memory address [R]. | - |
| `0x70` | **JMP** | W | 3 | Unconditional jump to address W. | - |
| `0x71` | **JEQ** | W | 3 | Jump if Zero (equal). | - |
| `0x72` | **JNE** | W | 3 | Jump if Not Zero (not equal). | - |
| `0x73` | **JGT** | W | 3 | Jump if Greater Than. | - |
| `0x74` | **JLT** | W | 3 | Jump if Less Than. | - |
| `0x75` | **JGE** | W | 3 | Jump if Greater or Equal. | - |
| `0x76` | **JLE** | W | 3 | Jump if Less or Equal. | - |
| `0x77` | **CALL** | W | 3 | Push PC+3 to stack and jump to W. | - |
| `0x78` | **RET** | - | 1 | Pop address from stack and jump back. | - |
| `0x79` | **PUSH** | R | 2 | Push value in R onto call stack. | - |
| `0x7A` | **POP** | R | 2 | Pop from call stack into R. | - |
| `0x7B` | **OUT_R** | R | 2 | Log register R to debug console. | - |
| `0x7C` | **OUT_B** | B | 2 | Log immediate byte B to debug console. | - |
| `0x7D** | **OUT_W** | W | 3 | Log immediate word W to debug console. | - |
| `0x80-0x8F` | **RND** | R, W | 3 | **Family.** Random (0 to W-1) into Rn. | - |
| `0xA0-0xAF` | **SONG** | R | 1 | **Family.** Start music from address in Rn. | - |
| `0xC0` | **SETCRS** | B, B | 3 | Set text cursor to (X, Y). | **Relative Move** cursor by (X,Y). |
| `0xD0-0xDF` | **DRAW** | R,R,R,R,R | 3 | **Family.** Draw: X, Y, ID, Attr, SlotOut. | **Manual Slot**: Use Rn as Slot. |
| `0xE0-0xEF` | **INSTR** | R, B, B | 3 | **Family.** Define ADSR for instrument Rn. | - |
| `0xF0` | **TAG** | R, R | 2 | Read Attribute of OAM[R1] into R2. | - |
| `0xF1` | **CLS** | R | 2 | Clear screen with color in R. | **Hard Clear**: Wipe screen + OAM. |
| `0xF2` | **VBLNK** | - | 1 | Yield CPU until next V-Blank. | - |
| `0xF3` | **PLAY** | R, R, R | 3 | Play note: Channel, Note, Instrument. | - |
| `0xF4` | **STOP** | R | 2 | Stop sound on channel in R. | - |
| `0xF5` | **INPUT** | R, R | 2 | Read Controller [R1] into R2. | - |
| `0xF7` | **TEXT** | B | 2 | Draw ASCII char B at cursor. | **Print Register**: Interpret the argument as a register index and write the value in it as text. |
| `0xF8` | **ATTR** | B | 2 | Set global text color/attributes. | - |
| `0xF9` | **SWC** | R, R | 2 | Swap Palette: Active[R1] = Master[R2]. | - |
| `0xFC` | **MUTE** | - | 1 | Toggle music sequencer. | **Hard Silence**: Stop all sound. |
| `0xFD` | **COL** | R, R | 2 | Check Collision for OAM[R1], store in R2. | - |
| `0xFE` | **ALT** | - | 1 | **Prefix.** Modifies next opcode logic. | - |
| `0xFF` | **HALT** | - | 1 | Terminate CPU (hard-stop). | - |

## Hardware Opcodes Deep-Dive

### DRAW (0xD0 - 0xDF)
The `DRAW` instruction is the primary way to interface with the PPU. Because it is a family opcode, the **X-Coordinate** register is encoded into the opcode itself. 
- **Arguments**: `DRAW Rx [Ry] [R_Id] [R_Attr] [R_Slot]`
- **Side Effect**: Automatically increments the internal OAM counter by 4.
- **R_Slot**: This register will be populated with the index of the OAM slot used, allowing you to track that sprite for future updates.

### TEXT (0xF7)
Draws a single character code to the screen at the current hardware cursor position.
- **Note**: This auto-increments the horizontal cursor position.

### SETCRS (0xC0)
Sets the 32x32 text grid cursor position.
- **Standard**: Sets absolute X and Y coordinates.
- **ALT SETCRS**: Performs a **relative** move (adds signed offsets to the current cursor position).

### COL (0xFD)
Check Collision. Checks if a sprite at a specific OAM slot is colliding with any other active sprite. Returns the index of the first collider found into the destination register.

### The Architecture of the ALT Prefix
The `ALT` instruction (`0xFE`) is a modifier. It tells the CPU to branch into specialized logic for the following instruction. If the CPU encounters an `ALT` followed by an opcode that doesn't have an alternate implementation (like `ADC`), it will log a debug error and `HALT` to prevent undefined behavior.

### Common ALT Modifications:
- **ALT LDM/LDP**: Performs an 8-bit (Byte) load instead of a 16-bit (Word) load.
- **ALT STM**: Performs an 8-bit store (lowest byte of the register) to memory.
- **ALT CLS**: Performs a standard Clear Screen, but additionally **wipes OAM memory** and resets the OAM register to zero.
- **ALT DRAW**: Allows for "OAM Slot Injection" - instead of auto-incrementing OAM, it draws a sprite to a specific, manually selected OAM slot index stored in a register.
- **ALT Arithmetic (IADD, etc.)**: Direct-to-Memory arithmetic. Performs the operation on a value stored at the address pointed to by the register, rather than the register itself.

## Further Reading
Before writing even a single line of code, I would suggest that you read the next page: [[Assembler Tricks & Directives]]. It provides much-needed info on things that will make your life easier when writing Assembly code (which, let's be honest, you'll need), such as labels and macros.