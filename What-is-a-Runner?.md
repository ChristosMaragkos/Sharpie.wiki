# What is a Runner?
The Sharpie "Core" is a purely logical entity. It has no window, no speakers, and no keyboard. It simply processes data. A **Runner** is a host application that wraps around the Core, providing it with the physical interfaces it needs to interact with the real world.

Think of the Runner as the "Console Hardware" (the plastic shell, the ports, and the video out) and the Core as the "Silicon."

## The Architecture of a Runner
To create a Runner, you must provide the Sharpie with four essential drivers that implement the system's core interfaces:

### 1. Display Output (`IDisplayOutput`)
The PPU generates a raw frame, but the Runner decides how to show it.
- **Internal Resolution**: The Sharpie renders at a fixed $256 \times 256$.
- **Framebuffer**: The Core provides a `byte[]` of 262,144 bytes ($256 \times 256 \times 4$ bytes for RGBA).
- **Transparency**: The PPU automatically sets the Alpha channel to `0` for any pixel using Color 0, freeing the Runner of the responsibility to handle transparency.

### 2. Audio Output (`IAudioOutput`)
The APU generates a stream of 32-bit floating-point samples. The Runner is responsible for:
- **Sample Rate**: Usually initialized to 44,100Hz.
- **Buffering**: Shoveling the `float[]` buffer from the APU into the host's sound device (e.g., RayLib, SDL, anything). Keep in mind audio is not frame-bound and samples are consumed in real time; this means you should configure an audio callback to avoid choppy audio.

### 3. Input Handler (`InputHandler`)
The Runner maps real-world inputs into the Sharpie's 8-button controller format. This is handled via a bitmask:
- **Bits 0-3**: Up, Down, Left, Right.
- **Bits 4-7**: Button A, Button B, Start, Option.

### 4. Debug Output (`DebugOutput`)
A specialized channel for the console to send log messages back to the host. This is vital for the **Development Runner** to display stack traces or memory warnings without interfering with the game screen. This is done with specific assembly instructions and printing to the console occurs at the end of every frame so performance is not thrown out the window.

## The Lifecycle of a Runner
A typical Runner follows this execution flow:

1. **Initialization**: Initialize the Graphics and Audio devices on the host machine.
2. **Setup**: Instantiate the `SharpieConsole` and load the **BIOS** binary.
3. **Cartridge Loading**: Load a `.shr` file (a raw byte array) into the Core.
4. **The Main Loop**: 
    - Call `Step()` at 60Hz.
    - Fetch the video buffer using `GetVideoBuffer()` and draw it to the window.
    - Handle any debug messages with `LogAll()`.
5. **Cleanup**: Close the host windows and release audio devices.

## Why Build Your Own Runner?
While the official SDK includes a RayLib-based runner, the interface-driven design allows for:
- **Mobile Runners**: Build a Sharpie runner for Android/iOS using native touch controls.
- **Headless Runners**: Run Sharpie ROMs on a server for automated testing.
- **Nostalgia Runners**: Build a runner that adds CRT scanlines and audio distortion for that authentic 1980s experience.