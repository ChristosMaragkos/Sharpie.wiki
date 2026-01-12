# Using the Sharpie SDK
The Sharpie SDK is the bridge between your raw source code and a playable cartridge. It consists of an Assembler to handle logic, an Exporter to package the metadata, and a validation layer to ensure your game doesn't violate the laws of the Sharpie hardware.

## The Build Process
When you run the SDK, it performs several operations in a specific sequence to ensure the integrity of the resulting `.shr` file:

1. **Assembly**: The `Assembler` reads your `.asm` file, translates mnemonics into machine code, and maps labels to their respective memory addresses.
2. **Metadata Injection**: The `Exporter` attaches the header containing the Magic Number (`SHRP`), your Title, and Author name.
3. **Palette Initialization**: The 16-color "Active Palette" defined in the SDK is baked into the header so the console boots with your desired colors.
4. **Checksum Calculation**: A 32-bit checksum is generated from the ROM data and written to the header.
5. **Collision Check**: The SDK verifies that your code (starting at `$0000`) has not grown large enough to collide with the Sprite Atlas (starting at `$E7FF` and growing downward) or go past the ROM size limit of 58 kilobytes.

## Command Line Interface (CLI)
The SDK is a CLI-first tool. You can invoke it with the following arguments:

| Flag | Long Form | Description |
|---|---|---|
| `-i` | `--input` | **Required.** The path to your `.asm` source file. |
| `-o` | `--output` | The output filename. Automatically appends `.shr` or `.bin`. |
| `-f` | `--firmware` | Skips the SHRP header and exports as a raw binary. |
| `-h` | `--help` | Displays the help cheat-sheet. |

**Example:**
`Sharpie.Sdk.exe -i project/main.asm -o builds/my_game`

## Metadata and Recompilation
Currently, the Sharpie SDK is in an Alpha state. Metadata is defined as constants within the `Cartridge.cs` file.

> [!IMPORTANT]
> To change the **Game Title**, **Author Name**, or **Initial Palette**, you must modify the constants in the SDK source code and recompile the SDK project.

### Initial Palette Configuration
The `InitialPalette` array in the SDK allows you to override the first 16 slots of the Master Palette. For example, setting the first index to `0x02` will make the first active color reference the Master Palette's red index upon boot (though that's still color 0 which will always be transparent).

## Error Handling
The SDK is designed to be loud when things go wrong. Common fatal errors include:
- **Format Errors**: Attempting to load a file that does not end in `.asm`.
- **Instruction Errors**: Using mnemonics or registers that the ISA does not recognize.
- **Collision Errors**: Occurs when sprite definitions would collide with other data and code.

## Future Tooling
The CLI workflow is temporarily the only means of using the SDK. However, future updates will include:
- **Project Manifests**: A `.json` or `.yaml` file to handle metadata without recompiling the SDK.
- **Rom Exporter GUI**: A graphical interface to quickly export ROMs without needing to hunt down JSON files.
- **Visual Sprite Editor**: For managing 4-bit indexed color tiles.
- **Music Tracker**: For composing sequences compatible with the APU's 4-byte packet format.