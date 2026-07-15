# Sharpie Graphics
In the Sharpie, drawing sprites to the screen is not done by directly manipulating pixels. Instead, the programmer defines sprite entries in memory (consisting of X, Y, Tile ID, Attributes - 7 bytes per entry). The PPU then handles the rendering during the hardware interrupt (V-Blank).

More specifically, to make a sprite appear on your screen, you use the `DRAW` instruction to write a 7-byte OAM entry to the (now non-addressable) OAM bank:
|Byte|Name|Description|
|---|---|---|
|0-1|X Position|The horizontal screen coordinate (0-255)|
|2-3|Y Position|The vertical screen coordinate (0-255)|
|4|Tile ID|The ID of the 8x8 sprite to be drawn from the sprite atlas (0-255)|
|5|Attributes|Special flags (see below)|
|6|Metadata|A single byte of arbitrary metadata you can attach to sprites and use as you wish|

The **Attribute** byte consists of this info:
- Bit 0: Horizontal flip
- Bit 1: Vertical flip
- Bit 2: HUD toggle - HUD sprites ignore camera movement and collision and are drawn on top of other sprites
- Bit 3: Background toggle - background sprites ignore collision
- Bit 4: Alternate pallette - all colors in this sprite are offset by 16 (color 1 becomes color 17, etc.)

### The OAM Cursor
OAM entries are written sequentially using an internal cursor. Each `DRAW` call writes a 7-byte entry and auto-increments the cursor. You can read or set the cursor position directly with `GETOAM` and `SETOAM`.

### OAM Entry Format (7 bytes)
| Byte | Name | Description |
|---|---|---|
| 0-1 | X Position | Horizontal screen coordinate (0-65535, clamped to 0-255 on display) |
| 2-3 | Y Position | Vertical screen coordinate (0-65535, clamped to 0-255 on display) |
| 4 | Tile ID | The 8x8 sprite to draw from the sprite atlas (0-255) |
| 5 | Attributes | Special flags (see below) |
| 6 | Type | Sprite "type" for game logic (terrain, enemy, etc.) |

The **Attribute** byte:
- Bit 0: Horizontal flip
- Bit 1: Vertical flip
- Bit 2: HUD toggle — HUD sprites ignore camera movement and draw on top
- Bit 3: Background toggle — background sprites ignore collision
- Bit 4: Alternate palette — all colours offset by 16

Note that using the `CLS` instruction (`clear_screen` in C) does not also clear all OAM entries. `CLS` invalidates all OAM entries from the current position of the OAM cursor onward, so you can keep sprites that are always drawn at the start of OAM (such as scenery) but erase and redraw sprites that move (like enemies). If you want to wipe OAM completely, use `ALT CLS` (`clear_screen_and_oam`).

## The Sprite Atlas
The Sprite Atlas is a collection of up to 256 (indexed 0-255) 8×8 pixel tiles occupying `0xC800`-`0xE7FF` (8 KiB) in cartridge ROM. It grows **downward** from `0xE7FF` — sprite 0 is at the top, sprite 255 at the bottom. Each sprite takes up 32 bytes at 4 bits per pixel.

### Direct VRAM Access (LDV / STV)
The PPU has its own 64KB **Video RAM** organised as a 256×256 byte-indexed framebuffer (one byte per pixel = a colour index). You can read and write individual pixels with `LDV` and `STV`:
- `LDV Rx, Ry` — reads the colour index at pixel `(low(Ry), high(Ry))` into Rx.
- `STV Rx, Ry` — writes the low byte of Rx to pixel `(low(Ry), high(Ry))`.

### Blitter Modes
The `BLITMODE` instruction controls which layers the PPU renders during V-Blank:
- `0` — **Default**: both OAM (sprites) and the text grid.
- `1` — **OAM-only**: sprites only, text grid skipped.
- `2` — **Text-only**: text grid only, sprites skipped.
- `3` — **None**: neither processed.

## The Camera
The Sharpie's internal coordinate system is 65536×65536. The camera can be moved (relatively with `CAM` or absolutely with `ALT CAM`) and is clamped to `(0,0)`-`(65280,65280)`. Only sprites within the camera's 256×256 viewport are visible on screen.

## Transparency
Colour index `0` (in the default palette) and colour index `16` (the first colour of the alternate palette) are always rendered as fully transparent pixels. The PPU automatically sets the alpha channel to 0 for these indices, regardless of palette swaps.

## Text
You can also use the built-in font to draw text on the screen at no cost to your own addressable space, though with some limitations. Text is drawn on a 32×32 grid on the display, meaning there is a hard cap of 1024 characters that can simultaneously be on the screen at any given time. Text is blitted after every sprite in **OAM** is processed, so it will always be drawn over anything else. However, you can not write two characters in the same grid slot. You can also not offset text by any amount of pixels from the grid.

The font is comprised of 8×8 characters that align perfectly with the display, making UI alignment a breeze.

The default font colour is **white**, but you can change it via the `ATTR` instruction (more on that in the Assembly Reference).

## Colour Palette
The Sharpie comes with this palette baked in, indexed 0-31:
<img width="256" height="32" alt="palette_display" src="https://github.com/user-attachments/assets/2d8b4cfc-e3ea-4345-b333-26143f33708d" />

There are two active palettes: the normal and the alternative colour palette. The normal palette uses colours 0-15 and the alternative palette uses colours 16-31. You can `SWC` any of these colours at any time, and make sprites use the alternative palette by flipping bit 4 in their OAM attribute byte. However, **active** colours 0 and 16 are always transparent.