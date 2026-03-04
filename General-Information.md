# Sharpie Fantasy Console
This wiki serves as the documentation for the Sharpie console. Everything from hardware quirks to memory layouts to Assembly reference can be found here.

## Hardware Specification
Below is a detailed list of the Sharpie's hardware specs:
- 32 16-bit general purpose registers
- a `65536x65536` internal display with a camera you can manipulate
- One 16-bit register that acts as the program counter. This is not directly addressable by the programmer but its position can be manipulated via instructions like `JMP` or `CALL`.
- A 16-bit register that acts as the stack pointer; this is also not directly addressable.
- 64KB of addressable RAM space (`0x0000`-`0xFFFF`), mapped as follows:
    - 58KB (`0x0000`-`0xE7FF`) reserved for the **Cartridge ROM**. Game code, music and the sprite atlas all live here. The last 8 KiB of this space is reserved for the sprite atlas, while the first 18 KiB is dedicated to a static region that is always loaded, and the middle 32 KiB are dedicated to the switchable region (you swap banks with the BANK instruction).
    - The Sprite Atlas begins at `0xE7FF` and grows down. There can be up to 256 unique sprites, but be careful because they live in the same space as your code. See the [[Graphics]] page for more information.
    - 8KB reserved for **Object Attribute Memory** in an external bank, for drawing sprites to the screen.
    - 4KB (`0xE800`-`0xF7FF`) reserved for **Work RAM**: Storing game variables and runtime logic should generally happen here.
    - 32 bytes reserved for control of the audio channels
    - 512 bytes allocated towards **Save RAM** so your games can save persistent data
    - The rest of the space is allocated towards BIOS calls that are available to all cartridges at runtime.
- A Picture Processing Unit (PPU) that is equipped with 64KB of its own internal **Video RAM**.
- An Audio Processing Unit (APU) capable of producing four different waveforms: Square, Triangle, Sawtooth and Noise. It is also able to cache the ADSR (**A**ttack, **D**ecay, **S**ustain, **R**elease) values of up to 128 instruments.