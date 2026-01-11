# Sharpie Audio
The Sharpie APU utilizes its 544(!) whole bytes for caching instrument metadata and channel info. The memory layout is as follows:

| Address Range | Use |
|---|---|
| `0xF800`-`0xF81F` | Channel Data |
| `0xF820`-`0xFA1F` | Instrument Data |

# Channels
The APU is capable of producing four different waveforms across 8 simultaneous channels. Each channel is controlled by 4 bytes of memory, totaling 32 bytes of the Audio RAM.

| Byte | Name | Description |
|---|---|---|
| 0 | Pitch Low | The lower 8 bits of the frequency. |
| 1 | Pitch High | The upper 8 bits of the frequency. |
| 2 | Max Volume | The maximum amplitude for this channel (0-255). |
| 3 | Control | Bit 0 is the **Gate** (1: On / 0: Off). Bits 1-7 define the **Instrument ID**. |

### Audio Processing Logic
- **Channels 0-5**: Continuous waveforms (Square, Triangle, and Sawtooth).
- **Channels 6-7**: Noise generators. The "Pitch" value on these channels determines the "period" or "crunchiness" of the noise, allowing for everything from high-pitched static to low-frequency thumps.
- **The Gate**: Setting the Gate bit to 1 triggers the **Attack** phase of the ADSR envelope. Setting it to 0 triggers the **Release** phase.

# Instruments
The APU can cache 128 unique instrument profiles in its 512-byte instrument table. Each instrument is a 4-byte ADSR (**A**ttack, **D**ecay, **S**ustain, **R**elease) envelope.

| Byte | Phase | Description |
|---|---|---|
| 0 | Attack | The speed at which volume climbs to 1.0. |
| 1 | Decay | The speed at which volume falls toward the Sustain level. |
| 2 | Sustain | The volume level (0-255) held as long as the Gate bit is 1. |
| 3 | Release | The speed at which volume falls to 0.0 after the Gate is closed. |

On boot, the Sharpie loads 4 default instruments into the first 16 bytes of Instrument Data, giving you a set of basic leads, pads, and percussive envelopes immediately.

Again, while you theoretically *can* write to these memory addresses, it is discouraged as there are specific instructions that handle them for you: `INSTR` allows you to define an instrument (duh) and `PLAY` allows you to play a single note.

While you can use `PLAY` for simple sound effects, its frame-bound nature makes it unsuitable for playing background audio. For that, you should use **the Sequencer**.

# The Sequencer
The Sequencer is an internal driver that reads "Music Packets" from your ROM and automatically updates the Audio RAM. It operates on a 4-byte packet system:

| Byte | Data |
|---|---|
| 0 | **Channel ID** |
| 1 | **Note** |
| 2 | **Duration** (Delay in frames before the next packet) |
| 3 | **Instrument ID** |

### Chords
Reading a packet with a duration of `0` frames immediately advances the sequencer to the next packet **in the same frame**. This allows you to play chords and compose notes together to give your songs life.

### Special Commands
The Sequencer supports special control bytes in the **Channel ID** slot:
- `0xFF`: **END** - Stops the sequencer and silences all channels.
- `0xFE`: **GOTO** - Loops the sequencer back by a specific number of steps (defined by the Duration and Instrument bytes acting as a 16-bit offset).

By using the Sequencer, you can play complex multi-channel music without using a single cycle of your CPU's logic after the initial load. You can start the sequencer and set it to a specific song by pointing it to the song's memory address using `SONG`, and you can pause/resume it with `MUTE`. But, again, more on that in the [[Assembly Reference]].