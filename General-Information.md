# Sharpie Fantasy Console
This wiki serves as the documentation for the Sharpie console. Everything from hardware quirks to memory layouts to Assembly reference can be found here.

## Hardware Specification
Below is a detailed list of the Sharpie's hardware specs:
- 32 16-bit general purpose registers (banked into two pages of 16, switched with the `FLIPR` instruction)
- A `65536x65536` internal display with a camera you can manipulate
- One 16-bit register that acts as the program counter. This is not directly addressable by the programmer but its position can be manipulated via instructions like `JMP` or `CALL`.
- A 16-bit register that acts as the stack pointer; this is also not directly addressable (but can be read/written via `GETSP`/`SETSP`).
- 64KB of addressable RAM space (`0x0000`-`0xFFFF`), mapped as follows:
    - 58KB (`0x0000`-`0xE7FF`) reserved for the **Cartridge ROM**. The first 18 KiB (`0x0000`-`0x47FF`) is a fixed region always loaded. The middle 32 KiB (`0x4800`-`0xC7FF`) is switchable via the `BANK` instruction. The last 8 KiB (`0xC800`-`0xE7FF`) is the sprite atlas, growing downward from `0xE7FF`.
    - The Sprite Atlas occupies `0xC800`-`0xE7FF` (8 KiB) and grows downward from `0xE7FF`. There can be up to 256 unique sprites, but be careful because they live in the same space as your code. See the [[Graphics]] page for more information.
    - 8KB reserved for **Object Attribute Memory** in an external bank, for drawing sprites to the screen.
    - 4KB (`0xE800`-`0xF7FF`) reserved for **Work RAM**: Storing game variables and runtime logic should generally happen here.
    - 32 bytes (`0xF800`-`0xF81F`) reserved for control of the audio channels.
    - 512 bytes (`0xF820`-`0xFA1F`) allocated towards **Save RAM** so your games can save persistent data.
    - The rest of the space (`0xFA20`-`0xFFFF`) is allocated towards BIOS calls, system flags, and the colour palette.
- A Picture Processing Unit (PPU) that is equipped with 64KB of its own internal **Video RAM**.
- An Audio Processing Unit (APU) capable of producing four different waveforms: Square, Triangle, Sawtooth and Noise. It is also able to cache the ADSR (**A**ttack, **D**ecay, **S**ustain, **R**elease) values of up to 128 instruments.