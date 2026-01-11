# Sharpie Graphics
In the Sharpie, drawing sprites to the screen is not done by directly manipulating pixels. Instead, the programmer defines sprite entries in memory (consisting of X, Y, Tile ID, Attributes - 4 bytes per entry. X and Y can be no larger than the display limit). The PPU then handles the rendering during the hardware interrupt (V-Blank).

More specifically, to make a sprite appear on your screen, you must write a 4-byte entry into the OAM table (`0xE800`-`0xEFFF`), consisting of this data:
|Byte|Name|Description|
|---|---|---|
|0|X Position|The horizontal screen coordinate (0-255)|
|1|Y Position|The vertical screen coordinate (0-255)|
|2|Tile ID|The ID of the 8x8 sprite to be drawn from the sprite atlas (0-255)|
|3|Attributes|Special flags (see below)|

The **Attribute** byte consists of this info:
- Bits 0-5: A **"sprite type"** index. Not used by any logic internally, but you can check it with a bitwise AND for all kinds of game logic, like knowing which sprite is an enemy or the ground.
- Bit 6: Vertical flip. If this bit is set to 1, the sprite is mirrored on the Y axis.
- Bit 7: Horizontal flip. If this bit is set to 1, the sprite is mirrored on the X axis.

**However:**
While you technically *can* write directly to the OAM memory range, it is strongly discouraged. Use the `DRAW` instruction to define sprite entries, as it handles slot allocation, attribute caching, and ensures collisions are correctly tracked.

## The Sprite Atlas
The Sprite Atlas is a collection of up to 256 (indexed 0-255) 8x8 pixel tiles. Due to limited ROM space, there were efforts to reduce the memory footprint of sprites as much as possible. Currently, each sprite takes up 32 bytes of memory at 4 bits per pixel, due to how color indexing works in the Sharpie (see below).

## Text
You can also use the built-in font to draw text on the screen at no cost to your own addressable space, though with some limitations. Text is drawn on a 32x32 grid on the display, meaning there is a hard cap of 1024 characters that can simultaneously be on the screen at any given time. Text is blitted after every sprite in **OAM** is processed, so it will always be drawn over anything else. However, you can not write two characters in the same grid slot. You can also not offset text by any amount of pixels from the grid.

The font is comprised of 8x8 characters that align perfectly with the display, making UI alignment a breeze.

The default font color is **white**, but you are able to change it via the `ATTR` instruction (more on that in the Assembly Reference).

## Color Palette
The sharpie comes with this palette baked in, and indexed 0-31:
<img width="128" height="16" alt="palette_display" src="https://github.com/user-attachments/assets/2d8b4cfc-e3ea-4345-b333-26143f33708d" />

It is important to note that color zero is **transparent**. The PPU always ignores color 0 when blitting.
While this **is** the master palette, the Sharpie loads the first 16 colors (0-15) on boot and considers that the active palette. If you wish to use any of the colors on the bottom row, you must do so by means of a palette swap.

A palette swap changes which index of the master palette the specific index of the active palette you just swapped, references. Confused? Don't worry, so am I. For example, when starting up the console, color 1 in the active palette references color 1 in the master palette (both white). If I want color 1 on my screen to be red, I can swap color 1 to color 2, **et voilà!** Every pixel in my sprites that references the color 1 is now red instead of white.

There is one color that is immune to palette swaps: Color 0. Regardless of what internal color the active color 0 points to, it is always treated as transparent.

Since there are only 16 active colors at any time, Sprites only use 4 bits to define a single pixel, effectively taking up half the space they normally would. Thus, a single Sharpie sprite is 32 bytes and a fixed size of 8x8 pixels - no NES Tall Mode tomfoolery going on here.

## Important Note
To avoid collisions with existing code, the sprite atlas begins at the top of the 58KB addressable space of your ROM and grows down per tile. That means that a full sprite atlas will take up approximately 8KB of the 58KB hard limit on ROM size. There is, however, no need to worry about sprites colliding with your code. The Sharpie Assembler (which is part of the SDK) does not allow you to compile a ROM if there would be a collision between data and code.