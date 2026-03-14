# Sharpie Graphics
In the Sharpie, drawing sprites to the screen is not done by directly manipulating pixels. Instead, the programmer defines sprite entries in memory (consisting of X, Y, Tile ID, Attributes - 7 bytes per entry. X and Y can be no larger than the display limit). The PPU then handles the rendering during the hardware interrupt (V-Blank).

More specifically, to make a sprite appear on your screen, you use the `DRAW` instruction to write a 7-byte OAM entry to the (now non-addressable) OAM bank:
|Byte|Name|Description|
|---|---|---|
|0-1|X Position|The horizontal screen coordinate (0-255)|
|2-3|Y Position|The vertical screen coordinate (0-255)|
|4|Tile ID|The ID of the 8x8 sprite to be drawn from the sprite atlas (0-255)|
|5|Attributes|Special flags (see below)|
|6|Type|The sprite "type" you can use to know whether a sprite is terrain, an enemy, etc.|

The **Attribute** byte consists of this info:
- Bit 0: Horizontal flip
- Bit 1: Vertical flip
- Bit 2: HUD toggle - HUD sprites ignore camera movement and collision and are drawn on top of other sprites
- Bit 3: Background toggle - background sprites ignore collision
- Bit 4: Alternate pallette - all colors in this sprite are offset by 16 (color 1 becomes color 17, etc.)

Note: As of `v0.2`, the `ALT DRAW` instruction has been removed since it was obsolete. You can now use the `GETOAM` and `SETOAM` instructions to manipulate the cursor directly.

## The Sprite Atlas
The Sprite Atlas is a collection of up to 256 (indexed 0-255) 8x8 pixel tiles. Due to limited ROM space, there were efforts to reduce the memory footprint of sprites as much as possible. Currently, each sprite takes up 32 bytes of memory at 4 bits per pixel, due to how color indexing works in the Sharpie (see below).

## Text
You can also use the built-in font to draw text on the screen at no cost to your own addressable space, though with some limitations. Text is drawn on a 32x32 grid on the display, meaning there is a hard cap of 1024 characters that can simultaneously be on the screen at any given time. Text is blitted after every sprite in **OAM** is processed, so it will always be drawn over anything else. However, you can not write two characters in the same grid slot. You can also not offset text by any amount of pixels from the grid.

The font is comprised of 8x8 characters that align perfectly with the display, making UI alignment a breeze.

The default font color is **white**, but you are able to change it via the `ATTR` instruction (more on that in the Assembly Reference).

## Color Palette
The sharpie comes with this palette baked in, and indexed 0-31:
<img width="256" height="32" alt="palette_display" src="https://github.com/user-attachments/assets/2d8b4cfc-e3ea-4345-b333-26143f33708d" />

There are two active palettes: The normal and the alternative color palette. The normal color palette uses colors 0-15 and the alternative palette uses colors 16-31. You can `SWC` any of these colors at any time you want, and make sprites use the alternative palette by flipping the relevant flag in their OAM entry. However, it is important to know that **active** colors 0 and 16 are always transparent (however, color 16 on the master palette can still be used with a palette swap).