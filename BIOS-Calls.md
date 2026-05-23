# BIOS Calls

The Sharpie BIOS loads a set of machine code subroutines on boot that you can use to speed up development. The source for these lives in `assets/bios/bios_calls.asm`. You can call them at runtime using their assigned label (e.g., `CALL SYS_IDX_READ_VAL`).

All BIOS calls use a **register-based calling convention**. Parameters are passed in R1 through R4 (with anything extra going to the stack aligned at 2 bytes), and certain registers are clobbered (always save anything important before calling). The assembler pre-defines every label, so you don't need to worry about addresses.

## `SYS_IDX_READ_VAL`

**Address:** `$FA2A`
**Label:** `SYS_IDX_READ_VAL`

Loads an element from an indexed lookup table (or struct) and copies it into a destination buffer. Calculates `address = start + (index × stride)` and reads `stride` consecutive bytes.

| Register | Purpose |
|---|---|
| R1 | Start address of the LUT/struct |
| R2 | Zero-based index |
| R3 | Stride (element size in bytes) |
| R4 | Destination address |

**Clobbers:** R0, R1, R2, R3, R4

## `SYS_STACKALLOC`

**Address:** `$FA41`
**Label:** `SYS_STACKALLOC`

Copies `byteAmount` bytes from the given address onto the stack (in reverse order so structs remain accessible correctly). The return address is preserved internally. After the call, values can be popped off the stack normally.

| Register | Purpose |
|---|---|
| R1 | Source address of the block to copy |
| R2 | Number of bytes to copy to stack |

**Clobbers:** R0, R1, R2, R3, R4

## `SYS_FRAME_DELAY`

**Address:** `$FA67`
**Label:** `SYS_FRAME_DELAY`

Halts execution for the specified number of frames by repeatedly yielding for V-Blank.

| Register | Purpose |
|---|---|
| R1 | Number of frames to wait |

**Clobbers:** R15

## `SYS_IDX_WRITE_VAL`

**Address:** `$FA6E`
**Label:** `SYS_IDX_WRITE_VAL`

Writes data from a source buffer into a specific indexed element of a lookup table. Calculates `address = start + (index × size)` and copies `size` bytes from the source.

| Register | Purpose |
|---|---|
| R1 | Start address of the LUT/struct |
| R2 | Zero-based index |
| R3 | Element size in bytes |
| R4 | Source address of data to copy |

**Clobbers:** R0, R1, R2, R3, R4

## `SYS_IDX_READ_REF`

**Address:** `$FA85`
**Label:** `SYS_IDX_READ_REF`

Calculates a pointer to an element within a LUT without dereferencing it (reference-type semantics). Equivalent to `&lut[index]`. The result is returned in R0.

| Register | Purpose |
|---|---|
| R1 | Start address of the LUT/struct |
| R2 | Zero-based index |
| R3 | Stride (element size in bytes) |
| **R0** | **Returns:** calculated pointer |

**Clobbers:** R0, R1, R2, R3

## `SYS_MEM_COPY`

**Address:** `$FA8C`
**Label:** `SYS_MEM_COPY`

Copies `byteAmount` bytes from source to destination. Does **not** handle overlapping regions safely — use `SYS_MEM_MOVE` for that.

| Register | Purpose |
|---|---|
| R1 | Destination start address |
| R2 | Source start address |
| R3 | Number of bytes to copy |

**Clobbers:** R0, R1, R2, R3

## `SYS_PAL_RESET`

**Address:** `$FAA4`
**Label:** `SYS_PAL_RESET`

Resets the colour palette to its default identity mapping (each active colour entry N points to master colour value N for all 32 entries).

**Parameters:** None

**Clobbers:** None (R4 is saved and restored internally)

## `SYS_ALLOC_STACKFRAME`

**Address:** `$FAB6`
**Label:** `SYS_ALLOC_STACKFRAME`

Allocates N bytes on the stack (downward-growing). The allocated space is **uninitialised**. Primarily intended for C compiler stack frames.

| Register | Purpose |
|---|---|
| R1 | Number of bytes to allocate |
| **R0** | **Returns:** new stack pointer (pointer to allocated space) |

**Clobbers:** R0, R1, R2

## `SYS_FREE_STACKFRAME`

**Address:** `$FACC`
**Label:** `SYS_FREE_STACKFRAME`

Frees N bytes from the stack (the inverse of `SYS_ALLOC_STACKFRAME`).

| Register | Purpose |
|---|---|
| R1 | Number of bytes to free |
| **R0** | **Returns:** new stack pointer |

**Clobbers:** R1, R2

## `SYS_MEM_SET`

**Address:** `$FAE2`
**Label:** `SYS_MEM_SET`

Fills `count` bytes starting at `address` with the given 8-bit value.

| Register | Purpose |
|---|---|
| R1 | Start address |
| R2 | Value to write (byte) |
| R3 | Number of bytes to set |

**Clobbers:** R0, R1, R2, R3

## `SYS_MEM_CMP`

**Address:** `$FAF3`
**Label:** `SYS_MEM_CMP`

Compares two memory regions byte-by-byte. Returns zero if they match, or the signed difference `byte1 - byte2` of the first mismatching pair.

| Register | Purpose |
|---|---|
| R1 | First memory region |
| R2 | Second memory region |
| R3 | Number of bytes to compare |
| **R0** | **Returns:** 0 if equal, or difference of mismatching bytes |

**Clobbers:** R0, R4, R5

## `SYS_PRINT`

**Address:** `$FB18`
**Label:** `SYS_PRINT`

Prints a null-terminated (zero-terminated) string to the screen at the specified grid coordinates using the `PRNT` instruction.

| Register | Purpose |
|---|---|
| R1 | Address of null-terminated string |
| R2 | Grid column (X coordinate) |
| R3 | Grid row (Y coordinate) |

**Clobbers:** R4

## `SYS_MEM_MOVE`

**Address:** `$FB2B`
**Label:** `SYS_MEM_MOVE`

Safely copies a memory region even when source and destination overlap. Automatically chooses forward or backward copy direction.

| Register | Purpose |
|---|---|
| R1 | Destination start address |
| R2 | Source start address |
| R3 | Number of bytes to move |

**Clobbers:** R0, R1, R2, R3, R4

## `SYS_FAR_CALL`

**Address:** `$FB4E`
**Label:** `SYS_FAR_CALL`

Calls a function located in another ROM bank without clobbering any registers. Saves the current bank, switches to the target bank, calls the function, then restores the original bank.

| Register | Purpose |
|---|---|
| R13 | Function address to call |
| R14 | Target bank ID |

**Clobbers:** R12 (saved and restored internally)

## `SYS_DIV_32`

**Address:** `$FB62`
**Label:** `SYS_DIV_32`

Performs a full 32-bit signed division. Primarily used by the C compiler when `--allow-long` is enabled, but can be called directly from assembly.

| Parameter | Purpose |
| --- | --- |
| R1:R2 | The first 32-bit integer to divide by, formatted as (R1 = High Word):(R2 = Low Word). |
| R3:R4 | The second 32-bit integer to divide by, formatted as (R3 = High Word):(R4 = Low Word). |
| [SP + 0] | The memory address to emit the result to. Make sure there at at least four bytes free. |
| [SP + 2] | Mode flag: passing in 0 returns the DIV, anything else returns the MOD of the two integers. |

**Clobbers:** R0, R1, R2, R3, R4, R5

> [!NOTE]
> The stack grows downwards, so arguments must be pushed to it in reverse order: push the mode flag first, then the return pointer.

