# Sharpie Console

Sharpie is a 16-bit fantasy console implemented in C#. It mimics the feel of programming NES- and SNES-era games with its own custom Assembly language (with C support via the SDK), sprite-based graphics, a hardware camera system, and a dedicated audio sequencer.

## Getting Started

1. **Download** the latest `sharpie-cli` and `sharpie-runner` from the [Releases](https://github.com/ChristosMaragkos/Sharpie/releases) page.
2. **Write a game** in assembly or C.
3. **Build it** with `sharpie mygame.asm` or `sharpie mygame.c -O`.
4. **Run it** by dragging the `.shr` onto the runner, or passing it as a command-line argument.

## Wiki Sections

| Section | Description |
|---|---|
| **Architecture** | [[General Information]], [[Graphics]], [[Audio]], [[Execution Loop]], [[Saving and Loading Data]] |
| **Runners** | [[What is a Runner?]] |
| **Game Development** | [[Sharpie ROM Format]], [[Bank Switching]], [[Using the Sharpie SDK]], [[Assembly Reference]], [[BIOS Calls]], [[Assembler Tricks & Directives]] |

## Quick Links

- [Try the web runner](https://christosmaragkos.github.io/Sharpie/)
- [Join the Discord](https://discord.gg/M7X58TCV6M)
- [GitHub Repository](https://github.com/ChristosMaragkos/Sharpie)
