# Saving and Loading Data
As of 0.2, the 512-byte instrument table starting at `$F820` has been moved to its own memory bank to make way for Save RAM, or SRAM.
Historically, cartridges came with their own battery-backed SRAM chips to store save data. This is a first-class feature for Sharpie, if limited in size.

## Saving
In order to save data, you need to copy everything you want to save to disk to the `$F820`-`$FA1F` space. That includes values like scores, levels beaten, items acquired and the like. You can do this easily by defining your save data within work RAM and then calling the `SYS_MEM_COPY` BIOS call with the proper arguments. After you've copied the data. you use the `SAVE` instruction and, if your runner allows it (for example, the Web runner does not), the bytes are saved as-are to disk at the same location as your ROM file, with the same name, and with the `.sav` extension.

## Loading
You don't need to do much to load saved data: When you load a cartridge, runner handles finding and loading it for you. For example, the Raylib runner looks for a `.sav` file of the same name at the same directory as the ROM you load. You can then validate and utilize it at runtime.