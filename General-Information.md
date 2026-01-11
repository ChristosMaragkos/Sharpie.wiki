# Sharpie Fantasy Console
This wiki serves as the documentation for the Sharpie console. Everything from hardware quirks to memory layouts to Assembly reference can be found here.

## Hardware Specification
Below is a detailed list of the Sharpie's hardware specs:
- 16 16-bit general purpose registers
- a `256x256` internal display
- One 16-bit register that acts as the program counter. This is not directly addressable by the programmer but its position can be manipulated via instructions like `JMP` or `CALL`.
- A stack pointer that, for your own convenience and sanity, lives within a raw C# `Stack`.
- 64KB of addressable RAM space (`0x0000`-`0xFFFF`), mapped as follows:
    - 58KB (`0x0000`-`0xE7FF`) reserved for the **Cartridge ROM**. Game code, music and the sprite atlas all live here. Bank switching is not yet supported.
    - The Sprite Atlas begins at `0xE7FF` and grows down. There can be up to 255 unique sprites, but be careful because they live in the same space as your code. See the [[Graphics]] page for more information.
    - 2KB (`0xE800`-`0xEFFF`) reserved for **Object Attribute Memory**; This is the place where sprite entries to be drawn to the screen live. At 4 bytes/entry, this allows for 512 sprites to be drawn to the screen simultaneously, but this is subject to change in future version.
    - 2KB (`0xF000`-`0xF7FF`) reserved for **Work RAM**: Storing game variables and runtime logic should generally happen here.
    - 544 *bytes* (`0xF800` - `0xFA1F`) reserved for **Audio RAM**, which controls the Sharpie's **Audio Processing Unit**. The first 32 bytes are reserved for channel controls and the other 512 house the 128 possible music instruments.
- A Picture Processing Unit (PPU) that is equipped with 64KB of its own internal **Video RAM**, allowing it to render the next frame while the current one is being drawn. <sub>This is actually a lie, but it'll really be the case in future versions!</sub>
- An Audio Processing Unit (APU) capable of producing four different waveforms: Square, Triangle, Sawtooth and Noise. It is also able to cache the ADSR (**A**ttack, **D**ecay, **S**ustain, **R**elease) values of up to 128 instruments.