# Sharpie Assembler Tricks
The Sharpie Assembler isn't just a hex-converter; it’s a full-featured pre-processor designed to make 16-bit development humane.

## 1. Organizing Your Code

### .INCLUDE "file.asm"
Break your project into manageable chunks. The Assembler supports **Recursive Includes**, meaning your `player.asm` can include `input_defs.asm` without issue.
- **Tip**: Create a `sprites.asm` file and include it at the top of every script that handles sprite logic.

### .ORG [Address]
Forces the following code to be placed at a specific memory address. 
- **Usage**: Use higher addresses to "jump over" gaps or reserve space for data. Note that you can only set the address relative to the size of your current bank, so trying to jump to `$E000` within the fixed region will throw an exception.

### .ENUM [Name]
Defines an enum. Note that, in Sharpie assembly, enums are not "true" types, but rather a way to assign names to numbers like you'd do with constants. Enums, however, let you bunch related numbers together for semantic reasons. For example:
```asm
.ENUM PlayerState
    Idle ; Starts at 0
    Moving ; Every element is incremented by 1, so Moving would be 1
    Jumping ; 2
    Attacking ; 3
    Dead = 0xFF ; You can also manually assign values to enum members
.ENDENUM

; Later, to reference your enum:
LDI r0, PlayerState::Idle ; Loads 0 into r0
```

### .DEF [Name] [Value]
Defines a constant. The Assembler performs a search-and-replace during lexing.
- **Example**: `.DEF PLAYER_SPEED 5`
- **NOTE**: If you try to redefine a constant or label, the Assembler will throw a fit.

## 2. Working with Data

### .DB, .DW
Inject raw bytes or words directly into the ROM.
- `.DB 1, 2, 3` : Inserts 8-bit values. Aliases: `.DATA`, `.BYTES`
- `.DW $F000, $A123` : Inserts 16-bit words (automatically handled as Little-Endian).

### .PAD
You may also insert a large amount of zeroes into the ROM (such as to make space for a lookup table) using `.PAD <n>`
as such:
```asm
.PAD 128 ; Inserts 128 zeroes
```

### .STR [X] [Y] "Message" [Registers...]
The String directive. This is a macro that expands into:
1. A `SETCRS` instruction to move the cursor to (X, Y).
2. A sequence of `TEXT` instructions for every character in the string.
3. **Dynamic Printing**: If you list registers after the string, the Assembler automatically adds `ALT TEXT` instructions to print the values of those registers immediately after the message. This makes printing player scores and dynamic data a breeze.

## 3. The Sprite Atlas (.SPRITE)
Because the Sharpie Atlas grows **downward** from `$E7FF`, calculating addresses manually is a nightmare.
- **Directive**: `.SPRITE [Index]`
- **How it works**: This sets the `CurrentAddress` to the exact start of the 32-byte block for that sprite ID.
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
- `LDI R2, #D#3` : Loads D-Sharp in the 3rd octave.
- **Supported**: A-G, # (Sharp), B (Flat), and Octaves.
Combined with the `.DB` directive, this makes writing songs a breeze even by hand:
```asm
Ding: ; Format: Channel, Note, Duration (in frames), Instrument
    .DB 0, #C6, 2, 0
    .DB 0, #G6, 12, 0
    .DW 0xFF, 0 ; End the song
```
The sequencer is also programmable using certain values for the channel:
- 0xFF ends the song
- 0xFE moves back `(duration | (instrument << 8)` notes (so `.DW 0xFE, 4 moves back four notes)
- 0xFD sets the tempo to `duration`: `0xFD, 0, 4, 0` sets it to 400%, for example.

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

## 6. Scopes and global symbols
By default, all symbols are scoped within the region they are placed in. For example, a label declared in the `fixed` region can be used anywhere within it but not within `bank 0`. You can control that in a few ways:
- **Declaring symbols outside of regions:** Any symbol (enums and constants, mostly) that is declared outside of all regions is considered global and can be used from within any region.
- **The .GLOBAL directive:** You can encase symbols and code blocks in a `.GLOBAL`/`.ENDGLOBAL` block to make any labels, constants and enums within it able to be referenced from anywhere within your code.
- **The .SCOPE directive:** You can also do the oppposite and restrict access to symbols: A `.SCOPE`/`.ENDSCOPE` block makes labels, constants and enums only able to be referenced within that very same block.