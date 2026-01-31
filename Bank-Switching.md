# Bank Switching in Sharpie

Sharpie v0.2 introduces full support for **bank switching**, a mechanism that allows a single ROM to exceed the 58 KiB addressable memory limit by dynamically swapping banks into the CPU's accessible memory space. This is especially useful for larger games or cartridges that require more assets than can fit in a single memory region.

## How Bank Switching Works

- **Banks:** ROM is divided into fixed-size banks (32 KiB each in Sharpie).
- **Fixed Region:** The first 18 KiB of memory is reserved for system-critical code and data, and is always mapped.
- **Sprite atlas:** The sprite atlas is the last 8 KiB of your ROM, and is always mapped as such.
- **Bank Switching:** Only one bank is mapped into the CPU's addressable space at a time. Code or data from other banks is inaccessible until that bank is switched in.
- **Instructions:** Sharpie assembly provides dedicated instructions to switch banks, making it straightforward to load different sections of code, graphics, or audio.

## Bank Layout
At any time in the Sharpie's system memory, only one bank can be mapped, and it resides between the fixed region and the sprite atlas.
The layout is as follows:
|Region|Size|Start Address|End Address|
|---|---|---|---|
|Fixed|18KiB|`0x0000`|`0x47FF`|
|Current Bank|32KiB|`0x4800`|`0xC7FF`|
|Sprite Atlas|8KiB|`0xC800`|`0xE7FF`|

You can switch the currently active bank with the `BANK rX` instruction.

## Defining Regions in Code
To define a region within your code, you enclose it between a `.REGION <region-name>` and a `.ENDREGION` directive. For example:
```asm
.REGION FIXED
; Some of your code
.ENDREGION

.REGION BANK_0 ; Bank names must always have their ID written after
; More code
.ENDREGION

.REGION SPRITE_ATLAS
    .SPRITE 0
        ;Your sprite definition...
.ENDREGION
```
If your ROM is small enough to not need banks or it does not utilize sprites (unlikely, but it might occur), the assembler resolves them for you. However, it is mandatory that all code is enclosed within a region, so, for such a ROM, you should write all your code in the `FIXED` region (the first 18 KiB of the cartridge ROM, originating at `0x0000`).