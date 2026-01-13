# Sharpie Assembler Tricks
The Sharpie Assembler isn't just a hex-converter; it’s a full-featured pre-processor designed to make 16-bit development humane.

## 1. Organizing Your Code

### .INCLUDE "file.asm"
Break your project into manageable chunks. The Assembler supports **Recursive Includes**, meaning your `player.asm` can include `input_defs.asm` without issue.
- **Tip**: Create a `sprites.asm` file and include it at the top of every script that handles sprite logic.

### .ORG [Address]
Forces the following code to be placed at a specific memory address. 
- **Usage**: Use higher addresses to "jump over" gaps or reserve space for data.

### .DEF [Name] [Value]
Defines a constant. The Assembler performs a search-and-replace during lexing.
- **Example**: `.DEF PLAYER_SPEED 5`
- **NOTE**: If you try to redefine a constant or label, the Assembler will throw a fit (and an Exception).

## 2. Working with Data

### .DB, .DW
Inject raw bytes or words directly into the ROM.
- `.DB 1, 2, 3` : Inserts 8-bit values. Aliases: `.DATA`, `.BYTES`
- `.DW $F000, $A123` : Inserts 16-bit words (automatically handled as Little-Endian).

### .STR [X] [Y] "Message" [Registers...]
The String directive. This is a macro that expands into:
1. A `SETCRS` instruction to move the cursor to (X, Y).
2. A sequence of `TEXT` instructions for every character in the string.
3. **Dynamic Printing**: If you list registers after the string, the Assembler automatically adds `ALT TEXT` instructions to print the values of those registers immediately after the message. This makes printing player scores and dynamic data a breeze.

## 3. The Sprite Atlas (.SPRITE)
Because the Sharpie Atlas grows **downward** from `$E7FF`, calculating addresses manually is a nightmare.
- **Directive**: `.SPRITE [Index]`
- **How it works**: This sets the `CurrentAddress` to the exact start of the 32-byte block for that sprite ID. The Assembler tracks "Touched Bytes" to ensure your game code never accidentally overwrites your art.
As an example, here is a sprite definition for a copyright symbol (©) sprite:
```asm
.SPRITE 0
    .DB 0x55, 0x55, 0x55, 0x50
    .DB 0x50, 0x00, 0x00, 0x50
    .DB 0x50, 0x55, 0x50, 0x50
    .DB 0x50, 0x50, 0x00, 0x50
    .DB 0x50, 0x50, 0x00, 0x50
    .DB 0x50, 0x55, 0x50, 0x50
    .DB 0x50, 0x00, 0x00, 0x50
    .DB 0x55, 0x55, 0x55, 0x50
```

## 4. Music and Note Parsing
Don't memorize MIDI hex codes. Use the **Hash Prefix** to write music like a human (until the music editor is ready, that is):
- `LDI R1, #C4` : Loads the MIDI index for Middle C.
- `LDI R2, #DS3` : Loads D-Sharp in the 3rd octave.
- **Supported**: A-G, # (Sharp), B (Flat), and Octaves.
Combined with the `.DB` directive, this makes writing songs a breeze even by hand:
```asm
Ding: ; Format: Channel, Note, Duration (in frames), Instrument
    .DB 0, #C6, 2, 0
    .DB 0, #G6, 12, 0
    .DW 0xFF, 0 ; End the song
```
### Different Numeric Formats
The assembler supports multiple representations for numeric literals:
```asm
LDI r15, 10 ; Decimal
LDI r15, 0xABCD ; Hexadecimal
LDI r15, $ABCD ; Hexadecimal (used to denote an address)
LDI r15, 0b00001111 ; Binary
```

## 5. Labels and Branching
Any word followed by a colon (`my_label:`) captures the **Current Address**. 
- **Local Branching**: Use labels for `JMP` and `CALL` instead of hardcoded addresses.
- **Pointer Reference**: You can use `LDI R1, my_label` to load the memory address of a data block into a register for use with `LDP`.

## The Overlap Guardian
The Sharpie SDK features **overlap error detection** system. If you attempt to use `.ORG` to write code over an area already occupied by sprites or previously defined data, the build will fail. 
> "Overlap error: Attempted to write to address 0xXXXX twice."

This ensures your ROM is always "tight" and valid before it ever reaches the Runner.