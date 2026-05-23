# The Sharpie Execution Loop

The Sharpie operates on a fixed-frequency heartbeat. Understanding the logic behind it is vital for ensuring your game logic fits within the frame budget.

## The Hardware Step

Every 1/60th of a second (approx. every 16.6ms), the Motherboard performs a "Step". The internal logic follows this exact sequence:

1. **CPU Burst**: The CPU is granted a window of **16,000 cycles** per frame.
    - Because every Sharpie instruction is **single-cycle**, you can execute exactly 16,000 instructions per frame.
    - If the CPU hits a `VBLNK` instruction, it yields the remainder of its cycles and waits for the next frame.
    - If the CPU hits a `HALT` instruction, it stops execution entirely until a hard reset.
2. **V-Blank Interrupt**: Once the CPU yields or runs out of cycles, the **V-Blank** process begins.
    - The PPU reads the OAM and constructs the frame.
    - The APU Sequencer processes the next music packet if the timer has elapsed.
3. **Buffer Flip**: The PPU swaps the internal VRAM buffers, pushing the newly rendered frame to the display.
4. **State Reset**: The CPU is primed to start the next 16,000-cycle burst.

## Flow Control Instructions

To keep your game running at a consistent 60FPS, you must manage your cycle budget using these flow instructions:

- `VBLNK`: Tells the CPU to stop executing and wait for the PPU to finish the current frame. This is essential for syncing game logic to the display.
- `ALT VBLNK`: Yields the CPU and immediately proceeds to the next frame, but the PPU does **not** blit (useful for headless logic or frames where rendering is not needed).
Be careful with using this, as it may make your game look slow to react to player input.
- `HALT`: Hard-stops the processor. Useful for "Game Over" states or fatal errors where no further logic should execute.
- `BLITMODE`: Controls which layers the PPU renders during V-Blank (see the [[Graphics]] page for details).

## Cycle Budgeting

With 16,000 cycles available, you have plenty of room for complex logic. However, if your code exceeds 16,000 cycles without hitting a `VBLNK`, the Motherboard will force a yield to ensure the PPU can still draw at 60FPS. This will result in "slow-motion" gameplay as your logic spills over into subsequent frames.

