# Enhanced DOS BASIC — Native High-Resolution and Raster High-Colour Graphics Engine

**Technical architecture and capabilities report**  
**Platform:** Enhanced DOS BASIC v15 / Tandy Color Computer 3 / VCC-EDB  
**Design target:** 125.28 MHz Hitachi 6309 native mode, 8 MiB expanded RAM  
**Originally published:** December 4, 2026  
**Updated:** December 12, 2026 — EDB v15 / VCC-EDB 2.1.9.39

## 1. Overview

The native graphics architecture developed under Enhanced DOS BASIC combines high-resolution four-colour bitmap consoles, raster-controlled high-colour imagery, expanded-memory animation caching, hardware video-address page flipping and interrupt-driven audiovisual playback.

The central technique is to treat the GIME as a programmable raster display controller. Instead of selecting one BASIC graphics mode and a static palette for the entire application, native code controls the display mode, physical video address and palette registers at appropriate synchronization boundaries.

Star Bridge combines this renderer with a native PCM mixer and SYSALLOC-managed resources.

| Property | Demonstrated configuration |
| --- | --- |
| High-resolution console | 640 × 192, 4 indexed colours |
| Raster high-colour display | 320 × 225, 16 palette entries per scanline |
| GIME master palette | 64 hardware colour codes |
| Console artwork grid | 80 × 24 cells, 8 × 8 pixels per cell |
| Cached animation | 24 complete frames |
| Animation advancement | Nominal 10–60 FPS, dynamically controlled |
| Output refresh | Nominal 60 Hz (NTSC target) |
| Frame advancement | Hardware video-address selection |
| Raster palette updates | Native precompiled machine-language routines |
| Concurrent audio | Four software PCM voices, nominal 11,040 Hz |
| Additional graphics hardware | None beyond the GIME architecture and supported memory expansion |

The implementation targets the accelerated, expanded-memory VCC-EDB environment. Equivalent performance on a stock-speed physical CoCo 3 has not been demonstrated.

## 2. Architecture

```text
                         EDB application
                Foreground BASIC / native control
                               |
                  Display and animation requests
                               |
             +-----------------+------------------+
             |                                    |
      640 × 192 console                    320 × 225 imagery
       BESCII artwork                     Indexed pixel frames
      Dynamic glyph output                 Raster palette data
             |                                    |
             +-------- Expanded RAM cache --------+
                               |
                     Native display controller
             +-----------------+------------------+
             |                                    |
       Vertical sync                       Horizontal sync
       Mode / frame selection              Palette programs
       Fractional frame pacing             Scanline deadlines
             |                                    |
             +-----------------+------------------+
                               |
                           GIME video
                               |
                            Display

       Concurrent PCM mixer --> PIA --> six-bit audio DAC
```

Foreground application logic selects content and monitors state. Native routines manage video setup, cached frames and the timing-critical raster operations. The GIME itself fetches and displays the selected video memory.

The graphics and audio paths share a CPU but have distinct timing requirements.

## 3. Two complementary GIME bitmap modes

| Property | High-resolution console | Raster high-colour viewscreen |
| --- | ---: | ---: |
| Width | 640 pixels | 320 pixels |
| Height | 192 scanlines | 225 scanlines |
| Bits per pixel | 2 | 4 |
| Pixels per byte | 4 | 2 |
| Palette indices | 4 | 16 |
| Bytes per scanline | 160 | 160 |
| Active pixel bytes per frame | 30,720 | 36,000 |
| Demonstrated $FF99 mode value | $1D | $7E |

The two modes have the same 160-byte active scanline width:

```text
640 × 2 bits / 8 = 160 bytes
320 × 4 bits / 8 = 160 bytes
```

In the four-colour mode, each byte contains four two-bit pixel indices. In the sixteen-colour mode, each byte contains two four-bit indices. The pixels reference palette entries, not unrestricted RGB values.

Using the same byte stride for both modes is convenient for preparing assets and designing native display routines, but the different heights, pixel formats and display geometry still require distinct mode setup.

## 4. High-resolution BESCII console graphics

The 640 × 192 console uses a bitmap rather than a hardware text plane. An 80-column by 24-row logical grid of 8 × 8 glyph cells fits the bitmap exactly.

```text
80 cells × 8 pixels = 640 pixels
24 cells × 8 pixels = 192 pixels
```

The BESCII glyph set provides text, semigraphic symbols, borders and interface elements. Static console artwork can be retained as bitmap assets, while native glyph drawing updates designated areas with live application data.

This arrangement allows fine alignment of buttons, meters, numeric values, labels and symbols. Dynamic drawing does not require regenerating the complete console bitmap for each change.

An 8 × 8 cell occupies 16 pixel bytes in the two-bit format, distributed across eight scanlines. The renderer must respect the destination stride and the selected foreground/background palette indices.

This bitmap artwork approach is distinct from EDB's .X32/.X40/.X80 native text-screen interchange formats.

## 5. Raster high colour: beyond a static sixteen-colour palette

The GIME has sixteen palette registers at $FFB0–$FFBF. Each contains a six-bit hardware colour code selected from a 64-code master palette.

Under a static palette, a four-bit bitmap can display at most sixteen palette selections across its image. The raster technique changes what those indices mean as the display progresses vertically.

```text
Scanline 0    pixel indices ---> palette P0 ---> display colours
Scanline 1    pixel indices ---> palette P1 ---> display colours
Scanline 2    pixel indices ---> palette P2 ---> display colours
...
Scanline 224  pixel indices ---> palette P224 -> display colours
```

An index such as 5 may select a different hardware colour on different scanlines. The image can therefore contain more than sixteen distinct hardware colour codes across the complete frame, even though any one scanline remains limited to sixteen palette entries.

Conceptually:

```text
display_colour(x,y) = palette[y][pixel_index(x,y)]
```

This is scanline palette multiplexing. It is not an increase in the physical palette size, a 15-bit RGB framebuffer, or a claim of 64 independently selectable colours on every scanline.

The theoretical upper bound is all 64 hardware colour codes across a frame, provided the image content, palette selection and raster deadlines permit it. Spatial dithering can produce apparent intermediate shades without adding physical colour codes.

## 6. Offline image and animation preparation

Raster-aware conversion produces two coordinated data sets:

- Indexed pixel data compatible with the selected GIME bitmap mode.
- Palette selections appropriate to the scanlines displaying those pixels.

Source images may be quantized against the available hardware colour codes. Palette optimization can select a useful subset for each row, while dithering and consistent index assignments can help preserve visual detail and avoid excessive register traffic.

For animation, consistent palettes across frames simplify presentation and reduce unnecessary palette changes. The demonstrated 24-frame sequence uses a shared 225-row palette program. It contains 19–20 distinct displayed hardware colour codes in each frame, with 21 distinct codes across the full sequence, as verified by decoding the cached pixel data and reconstructing the native palette program.

Those counts describe one demonstrated asset, not a maximum supported by the technique.

The native engine does not perform expensive image quantization during animation playback. Asset preparation happens ahead of time; runtime work concentrates on display selection and deterministic register updates.

## 7. Precompiled raster palette programs

A complete sixteen-entry palette can be written as eight paired byte stores. Rewriting every entry on every one of 225 rows would require:

```text
225 × 8 = 1,800 paired palette writes per frame
```

The demonstrated implementation instead compiles differences between successive scanline palettes into small native routines. The first row establishes a complete palette. Later rows write only pairs containing changed entries. Identical routines can be shared through a row-pointer table.

Illustrative 6809/6309 machine-language routine:

```asm
        LDD #$0010
        STD $FFB0

        LDD #$0319
        STD $FFB4

        RTS
```

Each STD writes two adjacent palette registers. This example illustrates the code-generation principle, not a specific required palette. An unchanged row can reference a routine containing only RTS.

The compiled representation trades a modest amount of memory for reduced computation and register traffic at display time.

| Metric | Demonstrated 225-row palette |
| --- | ---: |
| Full rewriting | 1,800 paired stores/frame |
| Compiled palette differences | 435 paired stores/frame |
| Reduction in paired register stores | 75.83% |
| Distinct reusable row routines | 95 |
| Reconstructed palette rows | 225 of 225, exact |

The reduction measures palette-register store operations, not total CPU utilization or overall renderer execution time. The actual count depends on the palette data. All required palette values must still be established before their associated scanline is rendered.

## 8. Expanded-memory caching

The 6809/6309 has a 64 KiB logical address space. The GIME MMU maps 8 KiB physical pages into logical windows. VCC-EDB's NoCan3-compatible expansion extends addressable physical RAM to 8 MiB and supplies independent video-bank selection through the expansion register.

This makes it possible to retain console graphics, animation frames, palette programs, native routines and PCM audio outside conventional BASIC workspace.

The demonstrated animation cache contains 24 full 320 × 225 four-bit pixel frames:

```text
36,000 active pixel bytes × 24 = 864,000 bytes
```

The actual cached frame files are 36,096 bytes each, including storage beyond the active pixel payload, or 866,304 bytes in total on disk. Resident allocation and alignment can require additional space.

Prepare and load each required asset once during the approved startup/loading animation, then consume cached content. SYSALLOC allocates the 960 KiB warp cache with full 10-bit video-page rebasing. Do not assume fixed physical frame banks.

The [8 MiB expanded-memory addressing reference](vcc_edb_8mib_memory_addressing.md) describes the CPU and video addressing model in greater detail.

## 9. Hardware page flipping

The GIME fetches pixel data from the configured physical video address. A new frame can therefore be displayed by changing the video address rather than copying all its pixel data into a single fixed framebuffer.

```text
Expanded RAM

Frame 00  [ indexed pixels ]
Frame 01  [ indexed pixels ]
Frame 02  [ indexed pixels ] <--- active GIME video address
...
Frame 23  [ indexed pixels ]

Vertical sync:
    choose next frame
    select its physical video address
    establish matching raster state
    render next field
```

The video-address selection uses the GIME vertical-offset registers $FF9D/$FF9E together with the video-bank field of $FF9B in the expanded configuration. The CPU MMU prefix and unrelated register state must be preserved where applicable.

At 60 frame advances per second, copying 36,000 active pixel bytes for each frame would require 2,160,000 bytes/sec of pixel copying alone. Selecting the cached physical page avoids that recurring application-side copy. The GIME still reads the selected framebuffer normally to produce the display.

Frame and palette state are coordinated at vertical synchronization, so the active display does not change halfway through a visible frame.

## 10. Fractional frame pacing and audio synchronization

The display refresh and the animation advancement rate are separate. A 60 Hz display can show an animation at 60, 30 or 10 FPS by advancing on every first, second or sixth refresh respectively.

For arbitrary intermediate rates, a fractional accumulator can distribute advances over refresh boundaries.

```text
On each vertical sync:

    phase = phase + requested_fps

    if phase >= refresh_hz:
        phase = phase - refresh_hz
        select next cached frame
```

This is conceptual pseudocode for a requested rate not exceeding the refresh rate. It preserves whole-frame transitions and allows gradual rate changes without partially replacing the displayed image.

The demonstrated sequence derives the requested rate from the audio playback position, using a smooth entry-to-cruise-to-exit profile:

```text
Animation FPS

60  +---+
         \\
30        +--------------------+
                               \\
10                              +---+
    Entry      Cruise          Exit
```

The sequence starts at nominal 60 FPS, settles at 30 FPS, and decelerates to 10 FPS. This is an animation cadence change, not a change to the physical refresh frequency or PCM sample rate. The same cached frames can be reused at different rates.

The audio and visual lifetimes remain independent, allowing a visual sequence to finish while a sound continues through its natural tail.

### Current application rendering lifecycle

Station assets are loaded once behind the original animated starfield using bounded native sector staging and verified bank transfers. Cached station panels are reused on transitions. The original warp animation retains its fractional frame cadence, with animation completion coordinated with audio completion. During warp, ordinary Engineering redraws and cursor updates are deferred; otherwise cursor updates use a bounded EDB timer synchronization path. On preload abort, further starfield calls are bypassed and the palette is blanked before clearing and revealing the text diagnostic. These are application lifecycle and resource-ownership controls, not a new GIME graphics mode.

## 11. Horizontal raster deadlines and concurrent audio

The nominal NTSC-target timing relationships are:

| Timing source | Nominal rate | Approximate interval |
| --- | ---: | ---: |
| Horizontal sync (262 lines × 60 Hz) | 15,720 Hz | 63.61 µs |
| Vertical sync | 60 Hz | 16.67 ms |
| PCM audio timer | 11,040 Hz | 90.58 µs |

The horizontal raster interval is not the entire available palette-update window. In the VCC-EDB render path, the emulator executes a nominal 5 µs horizontal-sync portion before rendering the corresponding scanline. Native register updates must meet the actual display deadline.

At the target 125.28 MHz CPU rate, 5 µs represents approximately 626 theoretical CPU clock cycles. This is a useful indication of the tight timing budget, not a measured worst-case interrupt-service time.

The native interrupt architecture gives time-critical raster work priority over the PCM mixer. A raster interrupt can be serviced while the audio routine is active, with explicit protection against recursive audio-mixer entry. The design preserves the state needed by the interrupted routine and coordinates coincident timing events.

The resulting responsibilities are:

- Vertical synchronization selects display state and animation frames.
- Horizontal synchronization applies the required precompiled palette changes.
- Timer-driven audio mixing continues to supply the original six-bit DAC.
- Foreground application processing runs outside these time-critical operations.

These are interleaved activities on one emulated CPU. There is no independent GPU, audio DSP or hardware DMA mixer.

See the companion [Native Real-Time Polyphonic PCM Audio Engine](star_bridge_audio_engine.md) for the sound architecture.

## 12. High-resolution consoles and high-colour viewscreens in one application

The GIME provides a single display path. The demonstrated console and animated viewscreen modes coexist in the same application and can be cached in memory at the same time.

The application switches the physical display mode at a synchronized vertical boundary, presents the high-colour animation, then restores the console's display configuration. The viewscreen's surrounding frame is included in the high-colour bitmap, preserving the console's visual design while the animation is displayed.

```text
640 × 192 console  --> synchronized mode change
                    --> 320 × 225 framed high-colour animation
                    --> synchronized mode restoration
                    --> 640 × 192 console
```

This distinction is important: the current implementation does not claim two independent hardware graphics planes, nor native 640-mode and 320-mode pixels side by side on the same scanline. Mixed-resolution vertical raster regions would be a separate technique requiring its own register-timing design and verification.

High-resolution interface artwork and raster high-colour media are complementary display capabilities, coordinated by the same native application rather than by additional graphics hardware.

## 13. Demonstrated capabilities

| Capability | Evidence |
| --- | --- |
| 640 × 192 four-colour BESCII console | Interactive application demonstration |
| 320 × 225 raster high-colour animation | Interactive application demonstration |
| 24 cached frames | Accepted media inspected; frame files verified |
| More than 16 hardware colour codes per image | Pixel/palette decoding of all 24 frames |
| Shared compiled palette program | Exact reconstruction of 225 rows from native driver |
| Hardware video-address advancement | Native driver architecture |
| 60 → 30 → 10 FPS scheduling | Recorded native runtime verification |
| Concurrent audio and raster servicing | Recorded native runtime verification |
| Visual consistency | 60 sampled viewscreen frames across two recorded runs matched reference pixels for known palette colours within the compared region |
| Application integration | Owner runtime acceptance |

The measured figures for palette stores, colour counts and cache payload are derived from the accepted application media, not theoretical marketing figures. The captured-frame results are sample-based; they do not constitute continuous verification of every possible rendered frame or an independent acoustic certification.

The architecture uses cached audiovisual playback.

The 60 FPS figure is the nominal maximum requested animation cadence in the target environment. Actual host presentation depends on emulator timing, display settings and system performance.

### Current emulator timing

[VCC-EDB 2.1.9.39](https://github.com/neuroviewalex/VCC-EDB/releases/tag/v2.1.9.39) provides the exact 125,284,075 Hz accelerated CPU target, integer raster/timer/audio budgets with rational carry, and host pacing independent of DirectSound. The [dual-architecture qualification](https://github.com/neuroviewalex/VCC-EDB/actions/runs/49056627548) verifies guest timing, FIRQ and memory behavior; it does not establish full cross-platform raster parity, scanout-phase-locked cursor drawing or a measured worst-case raster deadline under every Star Bridge workload.

## 14. Comparison with a dedicated multimedia subsystem

| Function | Typical dedicated multimedia system | Native EDB architecture |
| --- | --- | --- |
| Interface graphics | GPU / graphics controller | GIME high-resolution bitmap |
| Richer image colour | Larger colour framebuffer | Raster palette multiplexing |
| Frame storage | Dedicated video memory | Expanded system RAM |
| Frame presentation | Page flipping / display controller | GIME video-address selection |
| Palette preparation | GPU or media pipeline | Offline conversion and native code generation |
| Animation cadence | Presentation scheduler | Vertical-sync fractional accumulator |
| Audio | Audio DSP / sound chip | Native four-voice PCM software mixer |
| Timing coordination | Hardware queues / interrupts | Native interrupt scheduling |

The result is a software-driven multimedia architecture using the existing CoCo 3 graphics and sound interfaces. The accelerated processor and expanded memory are central to its demonstrated performance; they do not change the underlying GIME pixel formats or physical DAC resolution.

## 15. Conclusion

Enhanced DOS BASIC provides the application environment for a native multimedia engine that combines detailed BESCII consoles, high-colour raster imagery, cached animation, hardware page flipping, variable frame cadence and concurrent polyphonic PCM audio.

The design exploits the GIME's programmable palette and physical video addressing while carefully coordinating the CPU's raster and audio deadlines.

**The graphics hardware remains the GIME. The software architecture controls how it is used, scanline by scanline and frame by frame.**

## Related documentation

- [EDB repository README](../readme.md)
- [EDB v15 user manual](user_manual.md)
- [Native Real-Time Polyphonic PCM Audio Engine](star_bridge_audio_engine.md)
- [8 MiB expanded-memory addressing](vcc_edb_8mib_memory_addressing.md)
- [VCC-EDB emulator](https://github.com/neuroviewalex/VCC-EDB)
- [VCC-EDB raster timing implementation](https://github.com/neuroviewalex/VCC-EDB/blob/main/coco3.cpp)

This is an architectural report for the native companion multimedia subsystem, not a new BASIC graphics command, a complete driver API specification, or a claim that the engine is included on the three core EDB release disks.

Star Bridge is a single-player companion application for VCC-EDB, targeting an 8 MiB memory expansion and a 125.28 MHz Hitachi 6309 in native mode. Its architecture uses one authoritative shared game-state core, separately loaded station programs, autonomous crew control, background scheduling, and SYSALLOC-managed resources. The player commands the Captain's station. The multimedia design combines a resident four-voice PCM mixer, cached raster high-colour animation, BESCII consoles and station artwork. Application media are selected by volume label. Star Bridge is in development and is not included in the core EDB distribution. See [Star Bridge architecture](star_bridge_development.md).

For the current coordinated application and its qualification scope, see [Star Bridge application architecture](star_bridge_development.md).
