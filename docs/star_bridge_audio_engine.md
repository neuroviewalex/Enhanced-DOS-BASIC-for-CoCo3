# Enhanced DOS BASIC — Native Real-Time Polyphonic PCM Audio Engine

**Technical architecture and capabilities report**  
**Platform:** Enhanced DOS BASIC v15 / Tandy Color Computer 3 / VCC-EDB  
**Design target:** 125.28 MHz Hitachi 6309 native mode, 8 MiB expanded RAM  
**Originally published:** December 4, 2026  
**Updated:** December 12, 2026 — EDB v15 / VCC-EDB 2.1.9.39

## 1. Overview

A native, persistent four-voice digital sound engine has been developed for applications running under Enhanced DOS BASIC. It provides concurrent PCM playback, resident audio sprites, looping sounds, independent voice control, dynamic software gain, and priority mixing while foreground BASIC continues executing.

The engine performs mixing in software and sends the result through the original Color Computer 3 six-bit DAC. No additional sound card, hardware mixer, sound coprocessor, audio DMA engine, or additional DAC is required.

The accelerated 6309 and expanded memory of the VCC-EDB environment make the demonstrated configuration practical. Star Bridge uses this engine architecture with SYSALLOC-managed resources.

| Specification | Value |
| --- | --- |
| Independent software voices | 4 |
| Resident sample precision | Unsigned 8-bit mono PCM |
| Mixer accumulation | Signed 16-bit |
| Final output | 6-bit mono DAC, 64 levels |
| Nominal output sample rate | 11,040 Hz |
| Maximum simultaneous source-sample throughput | 44,160 samples/sec |
| Timing | GIME timer / FIRQ |
| Native driver | SBAUDIO.DRV |
| Demonstrated resident PCM cache | 409,600 bytes (400 KiB) |
| Audio sources | Cached PCM sprites; earlier demonstrated buffered FX02 streaming |
| Target processor | Accelerated Hitachi 6309 |
| Target memory | 8 MiB expanded RAM |
| Additional sound hardware | None |

The current application uses the resident PCM cache and a shared multimedia lifecycle. Buffered FX02 streaming is an earlier demonstrated capability, not a claim that current warp playback reads audio from disk. The emulator's 44.1 kHz sampling cadence is distinct from the guest mixer's nominal 11,040 Hz rate and the six-bit DAC.

The eight-bit sample path is an application-level native audio subsystem, not a new physical DAC and not a new built-in BASIC command in the official EDB BOOT/TOOLS/BENCH release.

## 2. Architecture

```text
                         EDB application
                 BASIC / native application logic
                               |
                    Playback requests and state
                               |
            +------------------+------------------+
            |                                     |
      Resident PCM assets                  Disk audio source
      Expanded-memory cache                FX02 read / decode
            |                               Ping-pong buffers
            +------------------+------------------+
                               |
                     Four virtual PCM voices
                   CH0    CH1    CH2    CH3
                    |      |      |      |
                    +-- independent gain-+
                               |
                    Signed 16-bit accumulation
                               |
                       Final DAC quantization
                               |
                           PIA $FF20
                               |
                       Original six-bit DAC
                               |
                           Mono output
```

There are three distinct responsibilities:

- **Foreground control:** BASIC or native application code requests sounds, changes voice state and responds to completion.
- **Producer:** asset loading, decoding, caching and stream-buffer replenishment prepare PCM for consumption.
- **Real-time consumer:** a native interrupt-driven mixer retrieves samples, applies gain, combines voices and updates the DAC.

These activities share one CPU; they are not parallel hardware threads. Cached playback is non-blocking from the application's perspective, but media loading and buffer servicing still require CPU time and timely scheduling.

The diagram includes buffered disk streaming and resident PCM playback. Cached playback is designed to coexist with foreground BASIC.

## 3. Original CoCo audio hardware

The CoCo DAC does not independently mix voices or play PCM from memory. Software must supply each output sample through the peripheral interface adapter (PIA).

```text
PIA $FF20

Bit:    7   6   5   4   3   2   1   0
        D5  D4  D3  D2  D1  D0  -   -
        |___________________|
               Six-bit DAC
```

An output sample in the range 0–63 occupies bits 7–2. A prepared output byte can conceptually be written with:

```asm
STA $FF20
```

This is illustrative rather than a complete hardware initialization routine. The PIA must be configured correctly, the audio routing selected appropriately, and unrelated register functions respected.

All four virtual voices are combined into one amplitude before this store. The output remains mono, with 64 physical amplitude levels. Higher internal precision improves the calculation of the final value; it does not create additional physical DAC bits.

## 4. GIME-timed interrupt playback

The GIME timer generates Fast Interrupt Requests (FIRQ) at approximately the audio sample rate. At 11,040 Hz, the nominal interval between samples is 90.58 microseconds.

A mixer interrupt conceptually:

1. Preserves the required CPU and memory-mapping state.
2. Fetches the next sample from each active voice.
3. Centers unsigned PCM around its silence value.
4. Applies independent fixed-point gain.
5. Accumulates the signed contributions in a 16-bit representation.
6. Limits and quantizes the result for the six-bit DAC.
7. Updates voice position, length and loop/completion state.
8. Restores the required machine state and returns to foreground execution.

The GIME timer determines the playback cadence; the accelerated CPU provides the calculation budget. File reads and expensive signal processing are not performed for every sample in the interrupt handler.

The demonstrated timer configuration uses the fast GIME clock and timer value $0143, corresponding to approximately 11,048 Hz with +1 timer behavior. The 11,040 Hz figure used throughout this report is the nominal asset and design rate. Actual timing is subject to the timer implementation and interrupt servicing.

### Guest and emulator timing domains

[VCC-EDB 2.1.9.39](https://github.com/neuroviewalex/VCC-EDB/releases/tag/v2.1.9.39) uses the exact NTSC-derived accelerated CPU target of 125,284,075 Hz. Integer raster, GIME timer and emulator audio deadlines retain fractional timing remainders and account for whole-instruction overshoot. Host pacing uses QPC deadlines independently of DirectSound. The emulator produces a 44.1 kHz audio stream (735 samples per 60 Hz field), representing the guest hardware output; this is not a change to the guest PCM asset rate or six-bit DAC. Host buffering protects the hardware write region, tracks absolute byte counters and provides bounded recovery.

## 5. Eight-bit PCM and signed 16-bit mixing

The resident engine retains one unsigned eight-bit sample per byte. Its silence midpoint is 128. Each voice is centered and scaled before summation.

Conceptually, for source samples S and linear gains G:

```text
x[i] = S[i] - 128
m    = sum(G[i] * x[i])       for each active voice
y    = clamp(m, -128, 127)
DAC  = clamp(round((y + 128) / 4), 0, 63)
```

This is an explanatory model of the signal path, not the exact fixed-point instruction sequence or rounding convention of SBAUDIO.DRV.

The benefit of wider intermediate precision is particularly important at low volume. If audio is reduced to six bits before attenuation, some useful amplitude information has already been discarded. Keeping eight-bit samples through gain processing and accumulating in sixteen bits allows the mixer to choose the final six-bit output after combining all active contributions.

Four full-scale centered eight-bit samples can sum to a range of -512 through +508 before attenuation; a signed 16-bit accumulator provides sufficient numerical range for that sum. This does not remove the need for output headroom.

| Stage | Representation |
| --- | --- |
| Resident source | 8-bit unsigned |
| Centering and gain | Signed fixed-point processing |
| Combination | 16-bit signed accumulation |
| Final output | Saturated and quantized to 6-bit DAC |

Output limiting prevents arithmetic wraparound. Sensible voice gain and offline level preparation remain essential: arbitrary full-scale combinations can still saturate, and saturation is not equivalent to distortion-free mixing.

At maximum four-voice utilization, the mixer processes 44,160 source samples per second and emits 11,040 combined samples per second. Those are source-processing and output-rate figures respectively, not four physical sound channels.

## 6. Independent software voices and dynamic gain

Each virtual voice has an independent playback lifecycle. Its state includes a source location, sample position, remaining length, active state, gain, and loop or completion behavior as applicable.

A resident sound can be triggered without restarting other voices. A continuous loop can remain active while short effects begin and finish independently.

Typical assignments include:

| Voice | Example function |
| --- | --- |
| CH0 | Persistent background ambience |
| CH1 | Interface and interaction sounds |
| CH2 | High-priority effects |
| CH3 | Secondary effects or other audio |

These are application choices rather than mandatory channel assignments for all EDB software.

### Priority mixing and automatic ducking

The engine can adjust the gain of a lower-priority voice while a high-priority voice is active. This is commonly called audio ducking.

```text
Time ---------------------------------------------------->

Priority effect        [========== playback ==========]

Normal ambience  ======\                              /======
                        \____________________________/

DAC output       -------- combined continuous signal --------
```

The ambience voice continues advancing during attenuation; it need not be stopped and restarted. The demonstrated implementation smoothly reduces its gain, maintains the reduced level through the high-priority sound, and restores the original level afterward.

In the demonstrated configuration, the background gain changes from 128 to 32 during the priority effect: a factor of one quarter, approximately -12.04 dB in amplitude. The gain transitions are ramped rather than applied as abrupt discontinuities. Different applications may choose different gain policies.

Priority ducking improves the relative prominence of important sounds and preserves headroom. It is separate from limiting at the final output stage.

## 7. Expanded-memory caching and audio sprites

Frequently used sounds are predecoded into expanded-memory banks. An audio sprite is an independently addressable region of that PCM data, described by its source location and sample length.

```text
Original recording
       |
Offline conversion / disk storage
       |
Load into expanded RAM
       |
Resident PCM sprite bank
       |
Trigger, loop, stop or monitor an individual voice
       |
Real-time mixer
```

Once an asset is cached, triggering it does not require reopening its file. This reduces latency and competition for disk access. It also allows persistent background audio, effects and visual assets to coexist.

The demonstrated eight-bit resident configuration contains 409,600 bytes of PCM across three cache regions. At one byte per sample and 11,040 samples/sec, that capacity is equivalent to about 37.10 seconds of distinct mono sample data if entirely occupied by audio. It does not limit the total playback duration: looping and repeated triggering reuse samples.

The expanded-memory architecture avoids placing the entire audio library inside conventional BASIC program space. SYSALLOC owns the 400 KiB PCM banks, rebases the effect table, and manages 16 KiB of animation/audio infrastructure through the application lease. These are ownership/lifecycle changes, not changes to DAC precision or proof of arbitrary-bank relocatability. Native bank access must preserve the foreground memory mappings and the protected execution workspace.

## 8. FX02 packed audio format

FX02 is an established six-bit mono PCM disk format used in the earlier EDB audio work. It packs four six-bit samples into three bytes.

```text
4 samples × 6 bits = 24 bits = 3 bytes
```

| Property | Value |
| --- | --- |
| Typical extension | .FX |
| Nominal sample rate | 11,040 Hz |
| Encoded precision | 6-bit unsigned mono |
| Unpacked sample rate | 11,040 bytes/sec |
| Packed payload rate | 8,280 bytes/sec |
| Payload reduction | 25% |
| Nominal Nyquist frequency | 5,520 Hz |

A 255-byte packed payload record holds 340 samples. Headers, indexing, record padding and final-record handling are additional format concerns.

Packed samples are decoded before real-time consumption. FX02's original six-bit storage remains distinct from the newer eight-bit resident PCM path: expanding a six-bit sample into a byte does not recreate the two bits lost during the original quantization. The higher-precision resident assets are therefore best prepared directly from original higher-resolution recordings.

## 9. Double-buffered streaming

Earlier native streaming development demonstrated long-form FX02 audio playback without requiring the complete recording to be resident at once.

Two alternating 8 KiB decoded PCM buffers were used in expanded RAM:

```text
Phase A:    Disk / decoder ---> Buffer B
            Buffer A ---------> Mixer / DAC

Phase B:    Disk / decoder ---> Buffer A
            Buffer B ---------> Mixer / DAC

Repeat until the final valid sample is consumed.
```

At one decoded byte per sample, an 8 KiB buffer represents approximately 742 ms at the nominal sample rate. Two full buffers hold approximately 1.484 seconds of samples. The effective refill deadline depends on the remaining active samples and when replenishment starts.

A producer fills the inactive buffer while the consumer reads the active one. The handoff must account for valid sample count, end-of-file, and readiness. The interrupt handler consumes prepared PCM rather than reading disk sectors.

### Mixed streaming and resident playback

The demonstrated streaming arrangement used one disk-streamed voice alongside resident PCM voices, combined through the same DAC mixer. It did not require a separate hardware output path.

This supports a useful architecture for long speech, briefings, music or other continuous material together with cached effects. Four independently streamed disk files have not been established as a supported configuration. 

## 10. Offline signal preparation

The final physical DAC has only 64 possible output levels, so asset preparation is important. High-resolution source recordings can be processed before conversion to the runtime sample format.

A typical offline pipeline is:

```text
Source WAV
   |
Mono downmix and DC-offset management
   |
Anti-alias filtering and resampling to 11,040 Hz
   |
Source-specific noise reduction / equalization
   |
Gain preparation and peak limiting
   |
Loop or endpoint conditioning
   |
Quantization to the target asset format
```

The nominal Nyquist frequency is 5,520 Hz. Resampling requires suitable anti-alias filtering. Further bandwidth shaping can reduce unwanted high-frequency content, but should be selected according to the sound rather than indiscriminately applied.

Different asset types benefit from different processing:

| Asset type | Typical preparation |
| --- | --- |
| Background hum or ambience | Low-pass filtering, stable loop boundaries, suitable level |
| Interface tones | Preserve intentional tone frequencies and transients |
| Speech | Noise reduction, presence shaping and intelligibility-oriented filtering |
| High-energy effects | Controlled peaks, preserved envelope and appropriate mix level |

The balanced ambience demonstration uses a 1 kHz low-pass and feedback-based quantization preparation. Offline quantization optimization can reduce selected noise components, but cannot eliminate the fundamental limitations of the six-bit output. It is also important to distinguish noise in source material from quantization error and runtime timing artifacts.

An earlier voice-conversion pipeline used steep elliptic low-pass filtering, gentle downward expansion, STFT spectral subtraction, a 150 Hz high-pass and a broad presence boost near 2 kHz. These are examples of source-specific offline processing, not universal settings for every sound.

Expensive signal analysis is done offline. The live engine concentrates on timely sample retrieval, gain calculation and output.

## 11. Audio and visual synchronization

Audio lifetimes are independent of visual lifetimes. Foreground code can monitor audio progress or completion and schedule display events without forcing a sound to end when the display changes.

For example:

```text
Audio     [=====================================]
Visual           [====================]
App       ---------------------------------------->
          0      start              end    audio done
```

An application can start a sound immediately, initiate an animation later, restore its normal display before the sound finishes and allow the remaining audio tail to play. Persistent ambience can continue underneath, with dynamic gain applied as appropriate.

This separates visual rendering from the sound engine's playback state. Sample-count timing expresses a nominal audio timeline; host scheduling and foreground observation can affect exact wall-clock transition times.

### Current Star Bridge warp playback policy

The current application starts the warp sound on activation and coordinates the animation lifetime with audio completion. The cached warp animation and resident PCM operate without reopening assets during playback. While warp owns the foreground multimedia sequence, ordinary transient effects and repair alerts are gated, outstanding transient effects are stopped at entry, and Engineering panel redraws and cursor updates are deferred. Persistent ambience and background scheduling are retained; the existing priority and gain policy remains distinct from exclusive foreground visual ownership.

The application stages station assets once during the original animated starfield using bounded native sector staging, so panel transitions reuse the caches. Expanded-memory allocations are lease-managed; recovery uses transactional rollback and interrupt-protected hook restoration. Engineering's compact BASIC workspace leaves room for foreground control while the native mixer remains resident. These application controls do not add physical voices or increase DAC precision.

## 12. Performance considerations

| CPU configuration | Theoretical cycles per 11,040 Hz sample |
| --- | ---: |
| 0.895 MHz CoCo | 81 |
| 1.79 MHz CoCo | 162 |
| 125.28 MHz VCC-EDB | 11,348 |

The accelerated design target offers approximately 70 times the theoretical instruction-cycle budget of a stock high-speed CoCo 3. The 6309 and expanded RAM allow the software engine to coexist with demanding foreground applications.

These figures express available theoretical cycles, not measured interrupt-handler execution cost or a guarantee of host real-time performance. Stock-speed hardware equivalence is not claimed.

The architecture depends on:

- Bounded interrupt latency and predictable sample consumption.
- Correct preservation of CPU, MMU and application state.
- Sufficient producer throughput for streamed material.
- Coordination with other hardware users, including analog mouse/joystick measurement through the shared DAC.
- Appropriate source gain and output headroom.

The DAC remains the common output resource. An audio buffer can be full while a delayed DAC update still causes a timing artifact; buffer availability and interrupt latency are distinct engineering concerns.

## 13. Demonstrated capabilities

Star Bridge demonstrates the native subsystem operating alongside an interactive graphical EDB application.

| Capability | Evidence scope |
| --- | --- |
| Four-voice software PCM mixing | Demonstrated in native audio development |
| One buffered FX02 stream mixed with resident audio | Earlier streaming verification |
| Eight-bit cached PCM and 16-bit mixing | Accepted resident demonstration |
| Persistent looping ambience and independent effects | Accepted application demonstration |
| Dynamic priority attenuation and gain recovery | Accepted application demonstration |
| Concurrent cached animation and PCM playback | Accepted application demonstration |
| Audio continuing after display restoration | Accepted application demonstration |
| Expanded-memory resident data integrity | Recorded verification of 409,600 cached PCM bytes |
| Original six-bit DAC interface | Native driver output path |


The engine supports resident PCM mixing, looping, gain transitions, completion monitoring and foreground interaction. Actual throughput and timing depend on the emulator and workload.

The architecture uses cached audio and cached animation with a resident mixer.

### VCC-EDB 2.1.9.39 verification

The December 12 release's [dual-architecture qualification](https://github.com/neuroviewalex/VCC-EDB/actions/runs/49056627548) passed on Windows x32 and x64: exact 44.1 kHz emulator sample deadlines, 735 buffered samples per field, ten-second GIME FIRQ delivery/acknowledgement and ten-second PCM cadence without missing or duplicate samples, plus host-paced guest time and sample count. These tests execute real guest handlers on both emulated CPU cores. The owner also accepted the coordinated Star Bridge development build after gameplay testing. Physical DirectSound output was unavailable in CI and explicitly skipped. These results do not constitute a fresh acoustic measurement, exhaustive application interrupt-latency bound, or complete Star Bridge gameplay qualification under the newly rebuilt .39 binaries.

## 14. Comparison with dedicated audio hardware

| Function | Dedicated digital audio system | Native EDB audio subsystem |
| --- | --- | --- |
| Sample clock | Audio clock | GIME timer |
| Voice processing | Audio processor | 6309 software |
| Mixing | Hardware mixer / DSP | Signed software mixer |
| Dynamic gain | Hardware/DSP controls | Per-voice software gain |
| Priority mixing | Mixer/DSP routing | Software attenuation and recovery |
| Sample storage | Dedicated audio RAM | Expanded system RAM |
| Streaming | DMA or dedicated buffering | Software-managed ping-pong buffers |
| Output conversion | DAC | Original CoCo 3 six-bit DAC |
| Application control | Audio API | BASIC / native driver control |

The native subsystem implements in software a number of functions commonly associated with a dedicated digital audio engine. It uses existing CoCo hardware for timing and output, with the accelerated processor and expanded system memory supplying the required computational resources.

## 15. Conclusion

Enhanced DOS BASIC provides an environment in which native machine-language audio services can operate alongside foreground BASIC applications. The demonstrated architecture combines persistent four-voice PCM playback, expanded-memory caching, buffered streaming techniques, higher-precision mixing, independent volume control, priority ducking, and asynchronous application control.

The important distinction is that the original sound hardware has not been replaced.

**The DAC remains six-bit. The software architecture driving it has evolved into a real-time polyphonic PCM audio subsystem.**

## Related documentation

- [VCC-EDB 2.1.9.39 timing and device architecture](https://github.com/neuroviewalex/VCC-EDB/blob/main/docs/edb-timing-candidate.md)

- [EDB repository README](../readme.md)
- [EDB v15 user manual](user_manual.md)
- [VCC-EDB emulator](https://github.com/neuroviewalex/VCC-EDB)

This report describes the architecture demonstrated under EDB, not a complete callable driver API specification or a claim that all companion audio components are included in the three core EDB release disks.

Star Bridge is a single-player companion application for VCC-EDB, targeting an 8 MiB memory expansion and a 125.28 MHz Hitachi 6309 in native mode. Its architecture uses one authoritative shared game-state core, separately loaded station programs, autonomous crew control, background scheduling, and SYSALLOC-managed resources. The player commands the Captain's station. The multimedia design combines a resident four-voice PCM mixer, cached raster high-colour animation, BESCII consoles and station artwork. Application media are selected by volume label. Star Bridge is in development and is not included in the core EDB distribution. See [Star Bridge architecture](star_bridge_development.md).
