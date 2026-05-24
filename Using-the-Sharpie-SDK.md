# Using the Sharpie SDK

The Sharpie SDK is the bridge between your source code and a playable cartridge. It consists of an Assembler, a C Compiler, and an Exporter — plus a PNG-to-sprite converter.

## Supported Inputs

| Extension | Pipeline |
|---|---|
| `.asm` | Assembled directly into a ROM. |
| `.c` | Compiled to Sharpie assembly, then assembled into a ROM. |
| `.png` | Converted to Sharpie sprite data (assembly or C output). |

Multiple `.c` or `.png` files can be processed in a single invocation.

## Build Process

1. **Compilation** (C only): The C compiler translates `.c` source into Sharpie assembly.
2. **Assembly**: The Assembler reads `.asm` (or the C compiler's output), translates mnemonics into machine code, resolves labels and scopes, and calculates region offsets.
3. **Metadata Injection**: The Exporter attaches the header (Magic Number `SHRP`, Title, Author).
4. **Checksum Calculation**: A 32-bit checksum is generated from the ROM data and written to the header.

## CLI Reference

```
sharpie <inputs...> [options]
```

| Flag | Long Form | Description |
|---|---|---|
| (positional) | | One or more `.asm`, `.c`, or `.png` input files. |
| `-o` | `--output` | Output file path. Automatically appends `.shr` or `.bin`. |
| `-O` | `--optimize` | Enable C compiler optimizations. |
| `-S` | `--asm-only` | Stop after C compilation; emit `.asm` text instead of a ROM. |
| | `--allow-long` | Enable support for 32-bit integers in C. |
| `-f` | `--firmware` | Skip the SHRP header and export as a raw `.bin`. |
| `-t` | `--title` | ROM title (default: "Untitled"). |
| `-a` | `--author` | ROM author (default: "Anonymous"). |
| `-h` | `--help` | Show help. |

### Notes

- `-f` cannot be used with `-t` or `-a`.
- `-O` and `-S` only apply to `.c` input; they are rejected for `.asm`.
- `-S` and `-O` can be combined (`-OS` or `-SO`).
- PNG conversion ignores `-t`, `-a`, and `-f`.

**Examples:**

```sh
sharpie project/main.asm -o builds/my_game
sharpie src/main.c -O -o game.shr
sharpie sprites/*.png -o assets/
sharpie src/main.c -S --allow-long -o output.asm
```

## Error Handling

The SDK is designed to be loud when things go wrong. Common errors include:

- **Format Errors**: Input file does not end in `.asm`, `.c`, or `.png`.
- **Instruction Errors**: Mnemonics or registers the ISA does not recognise.
- **Collision Errors**: The assembler tries to write to the same address within a bank more than once.

### Why is `long` disallowed by default?

Because of how Sharpie is forced to handle 32-bit operations (as a result of being a 16-bit architecture), the compiler will emit huge amounts of code for even the simplest `long` operations.
This results in even a 20-line C program to compile to >900 lines of assembly. Thus, usage of `long` was locked behind a compiler flag.

Furthermore, `long` is a "break glass in case of emergency" feature. 99% of programs will never need it. If you believe yours does, make sure there are no alternatives before
you reach for `long` to avoid issues with ROM capacity.

## Future Tooling

- **Visual Sprite Editor**: For managing 4-bit indexed colour tiles, YY-CHR style.
- **Music Tracker**: For composing sequences compatible with the APU's 4-byte packet format.

