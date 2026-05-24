# Bank Switching in Sharpie

## Memory Map

The Sharpie cartridge ROM is divided into three logical regions:

| Region    | Size  | Address Range  | Description                                      |
|-----------|-------|----------------|--------------------------------------------------|
| FIXED     | 18 KB | `0x0000-0x47FF` | Always mapped; entry point, interrupt handlers, core logic |
| BANK      | 32 KB | `0x4800-0xC7FF` | Switched via `BANK r1`; up to 256 banks          |
| SPRITES   | 8 KB  | `0xC800-0xE7FF` | Sprite atlas, always mapped                      |

The fixed region and sprite atlas are permanently visible. The bank region can be switched at runtime.

## Hardware Bank Switching

### `BANK r1` Instruction

Switches the active bank in the `0x4800-0xC7FF` window. Takes a register containing the bank index (0-255).

```asm
LDI r1, 3    ; switch to BANK_3
BANK r1
```

### `SYS_FAR_CALL` BIOS Call

A BIOS service at `0xFB62` that performs a complete cross-bank function call:

| Register | Purpose                     |
|----------|-----------------------------|
| `r13`    | Target function address     |
| `r14`    | Target bank number          |

The call saves/restores the current bank transparently:

```asm
PUSH r13
PUSH r14
LDI r14, 2         ; target bank
LDI r13, _func_foo ; target address
CALL SYS_FAR_CALL
POP r14
POP r13
```

## Assembler Bank Support

### Regions

The assembler provides three region types via directives:

```asm
.REGION FIXED
    ; code and data in the fixed region
.ENDREGION

.REGION BANK_0
    ; code and data in bank 0
.ENDREGION

.REGION BANK_1
    ; code and data in bank 1
.ENDREGION

.REGION SPRITE_ATLAS
    ; sprite data
.ENDREGION
```

### Output Order

The assembler emits ROM contents in this order:

1. FIXED (18 KB)
2. BANK_0 (32 KB)
3. BANK_1 (32 KB)
4. ... (additional banks)
5. SPRITE_ATLAS (8 KB)

### Label Resolution

Labels defined in banks are stored with ROM-absolute addresses (bank-local address + 18 KB fixed region offset). The assembler's label resolution automatically adds the appropriate offset based on the current region.

### Cross-Bank Reference Warnings

When the assembler detects a label reference that crosses bank boundaries (a label defined in BANK_N is referenced from BANK_M where N ≠ M), it emits a warning:

```
Warning (line 42): Label '_func_foo' is defined in BANK_1 but referenced from
BANK_0. Ensure this cross-bank reference is intentional.
```

This helps catch unintentional cross-bank calls that would fail at runtime because the target bank isn't mapped.

## C Compiler Bank Support

### Per-File Bank Assignment

Use `#pragma bank N` at the top of a `.c` file to place all code in that file into `BANK_N`:

```c
#pragma bank 1

int my_banked_function(void) {
    return 42;
}
```

This is the traditional approach — each file maps to exactly one bank.

### Per-Function Bank Assignment (Multi-Bank Per File)

Use `__attribute__((annotate("bank_N")))` on individual function **definitions** to place them in specific banks. Functions without annotation go in the default bank (FIXED or `#pragma bank` default):

```c
// This function goes in BANK_1
__attribute__((annotate("bank_1"))) int bank1_func(int x) {
    return x + 100;
}

// This function goes in BANK_2
__attribute__((annotate("bank_2"))) int bank2_func(int y) {
    return y * 2;
}

// This function stays in FIXED (default)
int fixed_func(int z) {
    return z - 5;
}

int main(void) {
    int a = bank1_func(10);  // → SYS_FAR_CALL to BANK_1
    int b = bank2_func(a);   // → SYS_FAR_CALL to BANK_2
    return fixed_func(b);    // → regular CALL (same region)
}
```

This produces multiple `.REGION` blocks in the output:

```asm
.REGION FIXED
    ...
    _func_fixed_func:
    ...
.ENDREGION
.REGION BANK_1
    _func_bank1_func:
    ...
.ENDREGION
.REGION BANK_2
    _func_bank2_func:
    ...
.ENDREGION
```

### Cross-Bank Call Declaration

When calling a banked function from another file, use `__attribute__((annotate("bank_N")))` on the **declaration** (prototype) so the compiler knows to emit `SYS_FAR_CALL`:

```c
// Declaration: tells callers this function lives in BANK_1
__attribute__((annotate("bank_1"))) int fetch_enemy_sprite(int enemy_id);

// Definition in another file (with #pragma bank 1 or annotation on definition)
__attribute__((annotate("bank_1"))) int fetch_enemy_sprite(int enemy_id) {
    return enemy_id * 3;
}

// you can also use the BANK(b) macro in the header file.
BANK(1) int fetch_enemy_sprite(int enemy_id) {
  return enemy_id * 3;
}
```

When both the declaration and definition are in the same file with the annotation, the compiler automatically detects the cross-bank requirement and emits `SYS_FAR_CALL` at every call site.

### Call Mechanism Selection

The compiler selects the call mechanism based on the callee's bank:

| Caller Bank | Callee Bank | Mechanism         |
|-------------|-------------|-------------------|
| FIXED       | FIXED       | `CALL _func`      |
| FIXED       | BANK_N      | `SYS_FAR_CALL`    |
| BANK_N      | FIXED       | `CALL _func` (FIXED is always mapped) |
| BANK_N      | BANK_N      | `CALL _func` (same bank) |
| BANK_N      | BANK_M (N≠M)| `SYS_FAR_CALL`    |

### Data Placement

- **Global variables** and **read-only data** (string pools, jump tables) follow the bank context of the code that defines them.
- Globals at file scope go in the default bank (FIXED or `#pragma bank`).
- Read-only data generated for a function (switch jump tables, string literals) goes in the same bank as the function.
- Cross-bank data access from different banks works because FIXED is always mapped and can hold shared data.

