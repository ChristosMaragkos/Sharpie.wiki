# Using the Sharpie SDK
The Sharpie SDK is the bridge between your raw source code and a playable cartridge. It consists of an Assembler to handle logic, an Exporter to package the metadata, and a validation layer to ensure your game doesn't violate the laws of the Sharpie hardware.

## The Build Process
When you run the SDK, it performs several operations in a specific sequence to ensure the integrity of the resulting `.shr` file:

1. **Assembly**: The `Assembler` reads your `.asm` file, translates mnemonics into machine code, and maps labels to their respective memory addresses. At this stage, scopes are resolved, symbols (like enums, constants and labels) are inlined and regions get their address offsets calculated.
2. **Metadata Injection**: The `Exporter` attaches the header containing the Magic Number (`SHRP`), your Title, and Author name.
4. **Checksum Calculation**: A 32-bit checksum is generated from the ROM data and written to the header.

## Command Line Interface (CLI)
The SDK can also be used in CLI mode with these arguments:

| Flag | Long Form | Description |
|---|---|---|
| `-i` | `--input` | **Required.** The path to your `.asm` source file. |
| `-o` | `--output` | The output filename. Automatically appends `.shr` or `.bin`. |
| `-f` | `--firmware` | Skips the SHRP header and exports as a raw binary. |
| `-a`| `--author`| Defines the author's name|
| `-t| `--title`| Defines the ROM title|
| `-h` | `--help` | Displays the help cheat-sheet. |

**Example:**
`Sharpie.Sdk.exe -i project/main.asm -o builds/my_game`

### Initial Palette Configuration
The `InitialPalette` array in the SDK allows you to override the first 16 slots of the Master Palette. For example, setting the first index to `0x02` will make the first active color reference the Master Palette's red index upon boot (though that's still color 0 which will always be transparent).

## Error Handling
The SDK is designed to be loud when things go wrong. Common fatal errors include:
- **Format Errors**: Attempting to load a file that does not end in `.asm`.
- **Instruction Errors**: Using mnemonics or registers that the ISA does not recognize.
- **Collision Errors**: Occurs when the assembler tries to write to the same address within a bank more than once.

## Future Tooling
- **Visual Sprite Editor**: For managing 4-bit indexed color tiles, YY-CHR style.
- **Music Tracker**: For composing sequences compatible with the APU's 4-byte packet format.