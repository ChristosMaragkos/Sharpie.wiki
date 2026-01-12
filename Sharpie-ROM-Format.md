# Sharpie ROM Format (.shr)
A Sharpie ROM (`.shr`) is a structured binary container that includes a specific header for metadata and hardware initialization, followed by the raw Program ROM data.

## File Structure
The exporter generates a headered file (unless exported as firmware). The header is used by the BIOS to identify the game, verify its integrity, and set up the initial color environment.

| Offset | Size | Name | Description |
|---|---|---|---|
| `0x00` | 4 bytes | **Magic** | The ASCII string `SHRP`. |
| `0x04` | 24 bytes | **Title** | The game title, padded with null bytes. |
| `0x1C` | 14 bytes | **Author** | The author's name, padded with null bytes. |
| `0x2A` | 2 bytes | **Version** | The expected BIOS/Binary format version (`ushort`). |
| `0x2C` | 4 bytes | **Checksum** | A 32-bit bitwise NOT of the sum of all words in the ROM. |
| `0x30` | 16 bytes | **Palette** | 16 bytes defining the initial Active Palette (values 0-31). |
| `0x40` | 58KB | **ROM Data** | The actual binary code and sprite atlas. |

## Header Details

### 1. Magic Number
Every valid Sharpie ROM must start with the bytes `53 48 52 50` (`SHRP`). If the runner or BIOS doesn't see this, it will treat the file as invalid.

### 2. The Checksum
The SDK calculates a 32-bit checksum by summing the 16-bit words of your code and performing a bitwise `NOT` on the result. While the current hardware core doesn't enforce this for execution, it's there for the sake of "authenticity" and you, the developer, can use it to make sure your ROM hasn't been corrupted.

### 3. Initial Palette Override
The 16 bytes starting at `0x30` allow you to define which Master Palette colors the console should use immediately upon boot. 
- **Valid values**: 0 through 31.
- **Boot Behavior**: Any value above 31 is ignored by the bootloader.
- **Transparency**: Note that while you can map index 0 to any color, the hardware will still render it as transparent.

## Firmware Mode (.bin)
When the SDK is used with the `-f` or `--firmware` flag, it skips the `SHRP` header entirely and outputs a raw `.bin` file. This is intended for the console's actual BIOS or low-level system testing where the "Cartridge" logic is bypassed.

## Memory Mapping
When a `.shr` file is loaded, the **ROM Data** (starting from file offset `0x40`) is mapped to memory address `$0000`. The header itself does not occupy space in the Sharpie's 64KB addressable memory; it is consumed by the Runner/BIOS during the loading process.

## Runtime ROM validation
The Sharpie BIOS is responsible for validating ROMs on load. This is done in a two-step process:
1. The first four bytes of the ROM header are checked to ensure they form the ASCII string "SHRP".
2. Then, the minimum BIOS version the ROM targets is checked against the current BIOS version. Should the ROM target a newer version, the ROM is considered invalid.

> [!Note]
> While I will try my absolute earnest to maintain backwards compatibility between BIOS versions, do keep in mind this is by definition a **pre-release** piece of software. Breaking changes are bound to occur as the Sharpie exits its early development phase. However, *forwards* compatibility is and will remain off the table.

## Important Note
The current SDK defines the metadata (like the author name and title) of your ROM as hardcoded values, which means that you'd need to recompile the SDK if you'd like to change them. However, there are plans for a GUI tool to mitigate this, as well as provide tools for editing sprites and music.