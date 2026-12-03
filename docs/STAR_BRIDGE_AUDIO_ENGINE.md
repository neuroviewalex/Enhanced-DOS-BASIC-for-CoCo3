# Star Bridge — Real-Time Digital Audio Engine

**Technical architecture and capabilities report**  
**Platform:** Enhanced DOS BASIC v15 / Tandy Color Computer 3 / VCC-EDB  
**Target configuration:** Hitachi 6309 native mode, 125.28 MHz, 8 MiB expanded RAM  
**Application reference:** owner-approved Star Bridge GATE8B baseline, December 3, 2026

## 1. Executive summary

Star Bridge implements a persistent, non-blocking, four-channel software PCM audio engine. It can mix three memory-resident audio voices with one buffered disk-streamed voice, or play four resident voices, while foreground BASIC continues executing. The application controls the native sound engine rather than calculating samples itself.

The entire output path uses the original CoCo 3 six-bit DAC. No additional sound card, Orchestra-90 cartridge, sound coprocessor, hardware mixer, additional DAC or audio DMA engine is required. The enhanced CPU and expanded RAM of VCC-EDB are essential resources for this particular implementation; the complete engine and game are not claimed to run equivalently on a stock-speed physical CoCo 3.

| Property | Value |
| --- | --- |
| Independent software voices | 4 |
| Target output rate | 11,040 samples/sec |
| Physical output | 6-bit mono, 64 amplitude levels |
| Maximum source sample processing | 44,160 samples/sec |
| Audio driver | SBAUDIO.DRV |
| Timing | GIME timer / FIRQ |
| Media | FX02 packed PCM, resident audio sprites, buffered disk stream |
| Target CPU | 125.28 MHz Hitachi 6309, native mode |
| Target RAM | 8 MiB |
| Additional sound hardware | None |

## 2. System architecture

```text
                    STAR BRIDGE / EDB v15
           Game state / graphics / mouse / animation
                            |
                   Native audio control
                            |
           +----------------+----------------+
           |                                 |
   Resident audio sprites              Disk FX02 source
   Expanded-memory cache               Read / decode / refill
           |                                 |
           |                          Ping-pong buffers
           +----------------+----------------+
                            |
                Four independent PCM voices
                  CH0   CH1   CH2   CH3
                            |
                   Native 6309 FIRQ mixer
              Center / attenuate / sum / clamp
                            |
                       PIA $FF20
                            |
                   Original 6-bit DAC
                            |
                       Mono output
```

The architecture separates three different kinds of work:

- **Foreground control:** BASIC issues playback requests, handles the game state, and monitors completion.
- **Producer work:** file reading, FX02 decoding, sample caching and buffer replenishment prepare the audio data.
- **Real-time consumer:** the interrupt-driven native mixer consumes ready samples and drives the DAC at a consistent rate.

These are concurrent responsibilities on one emulated CPU, not parallel hardware threads. Non-blocking playback does not mean that every disk operation or asset preload is instantaneous.

## 3. Driving the original DAC

The CoCo does not possess a dedicated multi-voice PCM sound chip. Its CPU must explicitly supply each DAC value through the peripheral interface adapter (PIA). The six DAC data bits are bits 7 through 2 of register `$FF20`.

```text
PIA $FF20
Bit:    7   6   5   4   3   2   1   0
        D5  D4  D3  D2  D1  D0  -   -
        |___________________|
                6-bit DAC
```

A sample in the range 0–63 is shifted left by two bits for the DAC data field. The final hardware operation is conceptually:

```asm
; A contains the prepared PIA output value.
STA $FF20
```

This is illustrative, not the complete driver routine: the PIA must be configured for DAC output, audio routing must be correct, and non-DAC PIA functions must be respected. The six bits are written in parallel in a byte store, not transmitted serially.

The engine does not replace the DAC or bypass it. It calculates a new mixed amplitude and explicitly writes that amplitude to the original audio interface approximately 11,040 times per second.

## 4. GIME-timed FIRQ playback

Instead of monopolizing the CPU with a cycle-counted playback loop, the engine uses the GIME timer to generate Fast Interrupt Requests (FIRQ). The nominal sampling interval is 90.58 microseconds.

A mixer interrupt conceptually performs these steps:

1. Interrupt foreground execution and preserve the necessary CPU state.
2. Obtain the next PCM sample from each active voice.
3. Center each unsigned sample around the silence level and apply its volume attenuation.
4. Accumulate all active voices in a sufficiently wide signed representation.
5. Saturate the result to the six-bit DAC range and prepare the PIA output.
6. Write the mixed value to the DAC.
7. Update voice positions, lengths, loop/completion state and buffer handoff as required.
8. Restore the required CPU and mapping state, and resume foreground execution.

The GIME timer supplies the sample clock; the CPU speed supplies the available calculation budget. The audio rate is not deliberately increased when CPU execution is accelerated.

FIRQ must remain bounded. In particular, file reads and decoding are not performed for every output sample in the time-critical mixing path. Foreground services prepare the samples before their deadlines.

An earlier EDB verification record documents the fast GIME clock, a timer value of $0143 and a nominal 11,047.983 Hz under +1 timer behavior. This explains the approximately 11,048 Hz class of observed playback; it is not a fresh register-level audit of SBAUDIO.DRV.

## 5. Four independent digital PCM voices

Each virtual channel has its own playback position and lifecycle. Conceptually its state includes a source location or bank, remaining sample count, active flag, volume, and loop/completion control. One voice can finish or restart without forcing the other voices to stop.

The mixing principle, with unsigned six-bit source samples S and linear gain V, is:

```text
M = sum(V[i] * (S[i] - 32))  for each active voice i
DAC = clamp(M + 32, 0, 63)
```

This describes the mathematical intent, not the driver's exact fixed-point implementation or attenuation table.

Centering before addition is important: simply adding unsigned samples would add their DC offsets and rapidly exhaust the DAC range. Saturation prevents wraparound; appropriate per-voice attenuation provides headroom and reduces audible clipping when several sounds overlap.

At full utilization, four source samples are processed for each DAC update: 44,160 source samples/sec at the nominal sampling rate. The DAC still outputs only 11,040 mixed samples/sec, in mono. Four virtual voices do not imply four physical audio outputs or an increase in DAC bit depth.

An illustrative voice allocation is:

| Voice | Possible assignment |
| --- | --- |
| CH0 | Looping engine ambience |
| CH1 | Computer/interface effects |
| CH2 | Alarms or weapons effects |
| CH3 | Streamed dialogue or cinematic soundtrack |

These are example assignments, not a mandatory mapping or a claim that all these sounds are present in the GATE8B demo.

## 6. FX02 digital audio format

FX02 stores mono unsigned six-bit PCM at a nominal 11,040 Hz. Its packed payload uses four six-bit samples in three bytes.

```text
4 samples x 6 bits = 24 bits = 3 bytes
```

| Property | Value |
| --- | --- |
| Typical extension | .FX |
| Source channels | Mono |
| Target rate | 11,040 Hz |
| Resolution | 6 bits |
| Unpacked PCM data rate | 11,040 bytes/sec (one byte per sample) |
| Packed payload rate | 8,280 bytes/sec |
| Payload size reduction | 25% |
| Nominal Nyquist frequency | 5,520 Hz |
| EDB random-record convention | 255 bytes where applicable |

A full 255-byte packed payload record can contain 340 samples. Header, indexing, padding and final-record handling are separate from the raw payload calculation; asset containers need not all have the same overhead.

Native decoding expands packed samples before real-time consumption. This reduces disk storage without imposing a full file decoder on every DAC interrupt.

### Offline conversion and sound quality

The original source may be high-resolution PCM. Conversion can include mono downmix, anti-alias filtering, resampling, level compensation and six-bit quantization before FX02 packing.

For speech, our documented special processing pipeline additionally uses a steep elliptic low-pass (flat through 5 kHz, stopband target by 5.4 kHz), gentle 1.45:1 downward expansion, STFT spectral subtraction, a 150 Hz high-pass and a broad +2 dB presence boost near 2 kHz. This improves intelligibility within a limited sample rate and bit depth. These are documented voice-processing settings, not a claim that every current game asset uses identical filtering.

Expensive signal processing is carried out offline; the runtime focuses on decoding, mixing and timely output.

## 7. Audio sprites and persistent expanded-memory caching

An audio sprite is a discrete, predecoded sound identified by its memory location and sample count. Frequently used effects are loaded and decoded once, then retained in expanded memory for rapid triggering.

```text
FX02 on disk -> native decode -> resident sample bank
                                       |
                          trigger a voice on demand
                                       |
                                    mixer
```

Playback of an already resident sprite does not require reopening or rereading its file. This reduces trigger latency and disk contention. A looping ambience can persist while other voices play independent short effects.

An earlier documented indexed effects bank contains 37,060 decoded samples, approximately 36.2 KiB of sample bytes, with a 40 KiB allocation reported in development records. It illustrates the technique; it is not an inventory of every current GATE8B sound.

The CoCo MMU and expanded-memory services make it possible to retain substantial audio assets outside conventional BASIC program memory. The driver must manage bank access without corrupting the foreground application's memory mappings.

## 8. Double-buffered disk streaming

Longer sounds need not be resident in their entirety. The demonstrated streaming path reads packed FX02 data from disk, decodes it and deposits samples into two alternating 8 KiB buffers in expanded RAM (16 KiB total).

```text
Phase A: Disk -> refill B     A -> mixer
Phase B: Disk -> refill A     B -> mixer
                         repeat until EOF
```

At one decoded byte per sample and the nominal rate, a full 8 KiB buffer represents about 742 ms of playback; both full buffers together represent 1.484 seconds of audio capacity. Actual refill margin depends on when the refill is scheduled, the remaining valid samples and disk latency.

The consumer reads the active buffer while the producer replenishes the other. A buffer is handed over only when its valid data is ready. End-of-file handling must distinguish the valid final samples from unused buffer space. Buffer underruns occur when the next samples are not ready in time.

In the documented STREAM FIX4 configuration, the two buffer banks were 141 and 142. That is a configuration detail of that streaming test, not a guarantee of permanent bank assignments in every application build.

This avoids requiring a disk sector read at each 90.58-microsecond audio deadline. It does not eliminate disk throughput or scheduling constraints.

## 9. Mixing streamed and resident audio simultaneously

A disk stream is another source for the same four-voice mixer, not an independent driver fighting for the DAC.

```text
Time ---------------------------------------------------->

Resident engine   =======================================
Resident UI             ==           ==         ==
Resident alarm                 ========             ====
Disk audio         =====================================

Mixed DAC output  =======================================
Foreground BASIC  ---------------------------------------
```

A resident engine loop, interface sound, alarm and streamed dialogue can overlap. The mixer consumes the next available sample from each active source and combines all of them before output. BASIC can continue processing events between interrupts; the producer service must still meet its refill deadlines.

The demonstrated configuration is **one disk stream mixed with resident audio voices**, not four separately streamed files. More simultaneous disk sources would require further scheduling, buffering and validation.

## 10. Why the 125.28 MHz 6309 matters

| Configuration | Nominal CPU cycles per 11,040 Hz sample |
| --- | ---: |
| Original CoCo 3, 0.895 MHz | 81 |
| Original CoCo 3, 1.79 MHz | 162 |
| VCC-EDB, 125.28 MHz | 11,348 |

The accelerated configuration has approximately 70 times the theoretical cycle budget of a stock high-speed CoCo 3. Native-mode 6309 execution, this additional processing budget and expanded RAM make the architecture practical alongside BASIC, mouse handling and animated viewscreens.

These are theoretical cycles available between sample deadlines, not measured mixer instruction costs or a guarantee of host real-time performance. A stock system might support a smaller or slower software mixer, but equivalent full-game operation has not been demonstrated there.

The important distinction is that the original sound interface remains unchanged: increased computation, rather than a new sound chip, supplies the virtual voices.

## 11. Audio and mouse contention

The original CoCo DAC also participates in analog joystick measurement. Mouse/joystick routines can contend with sound output or introduce interrupt latency, depending on the input path.

At this sampling frequency a delay of only a fraction of a millisecond can cause missed DAC updates. When an update is delayed, the previous DAC voltage may be held too long, producing waveform distortion even when the streaming buffers contain sufficient samples.

Thus two separate failure classes must be considered:

| Failure | Cause |
| --- | --- |
| Streaming underrun | Next valid PCM samples are not available at the buffer handoff |
| Extended sample hold | DAC output update is late, despite data potentially being available |

The STREAM FIX5 development report records correction of the mouse-related timing distortion while retaining high-resolution mouse operation. The exact register/instruction-level correction has not been independently re-audited for this document.

## 12. What happens in the Star Bridge GATE8B demo

The current owner-approved baseline uses cached warp audio with cached animation in the Engineering station. Its behavior illustrates the native audio engine operating concurrently with a real graphical application.

| WARPIN.FX property | Recorded value |
| --- | --- |
| File size | 33,146 bytes |
| Decoded sample count | 44,184 |
| Nominal sample rate | 11,040 Hz |
| Resolution | 6-bit PCM |
| Nominal duration | 4.002 seconds |
| Playback | Cached, non-blocking, one-shot |

The audio sequence works as follows:

1. Star Bridge maintains the Engineering interface, mouse interaction and ship game state.
2. On warp engagement, the game initiates the animated viewscreen and triggers the cached WARPIN.FX asset.
3. The interrupt-driven mixer continues sample playback while foreground code advances the visual sequence.
4. The foreground application monitors actual audio completion rather than relying solely on an arbitrary four-second delay.
5. When the sound finishes, the viewscreen returns to Engineering, equivalent to the manual N return action. The ship remains at warp.

```text
                   Warp engagement        Audio completion
                         |                       |
Warp state               ==================================>
Viewscreen               [ cached warp animation ] -> ENG
WARPIN.FX                [ 44,184 PCM samples    ] -> done
Application/game state   ---------------------------------->
                         0                       ~4.002 s
```

The actual elapsed time depends on the hardware timer behavior, scheduling and completion observation; 4.002 seconds is the nominal sample-count duration.

A concurrent STARLOAD.FX playback test was also recorded. This is a test case, not a claim that STARLOAD.FX must always play during normal warp engagement.

**Important:** GATE8B's warp demonstration uses cached audio and cached animation. The engine's ability to mix disk-streamed audio with resident audio has been demonstrated separately. Simultaneous continuous disk streaming of both animation and audio is a distinct integration workload and is not claimed to be verified by the current warp demo.

## 13. Verification and reported results

The following results are from the recorded Star Bridge development tests and owner acceptance, not a new emulator run or source disassembly performed for this publication.

| STREAM FIX5 test/property | Recorded result |
| --- | --- |
| Four-channel concurrency | PASS |
| Measured sample rate | Approximately 11,048 Hz |
| Deviation from 11,040 Hz nominal | Approximately +0.073% |
| Streaming underruns | 0 |
| Extended sample holds | 0 |
| High-resolution mouse retained | PASS |
| Repair progression during playback | PASS |
| Repeated streaming, cancellation and clean exit | PASS |

| GATE8B integration test | Recorded result |
| --- | --- |
| Complete WARPIN.FX playback, all 44,184 samples | PASS |
| Concurrent warp animation and audio | PASS |
| Concurrent STARLOAD.FX playback test | PASS |
| Audio-driven automatic viewscreen return | PASS |
| Manual N return | PASS |
| Warp state preservation | PASS |
| Mouse restoration | PASS |
| Recorded audio underruns | 0 |

The zero-error results apply to the particular tested workloads, not every possible combination of streams, graphics, disk access or CPU configurations. They establish a useful verification target for future regression tests.

### Reference baseline identity

The following hashes identify the owner-approved application and Engineering media and their complete nine-disk test package. They are recorded baseline identities, not new hashes calculated during this documentation update.

| Artifact | SHA-256 |
| --- | --- |
| STARBRIDGE_GATE8B_WARP_SOUND_CANDIDATE.dsk | `2ee37872e82bd5a4da85440af97051f4d83adf8cd529682231a3ec56e1349d5b` |
| STARBRIDGE_GATE8_ENGINEERING.dsk | `ab19d4b76b9783e2e5e64716d80a72863c7486d09e2e62156f983c6e30d61b0c` |
| STARBRIDGE_GATE8B_WARP_SOUND_TEST.zip | `1b8a62553ceaad2df28ddacb4b49ea62aa2721395e16f5f64c185d619f453b77` |

These Star Bridge application artifacts are distinct from the three official EDB v15 core release images. This report neither replaces those images nor publishes new Star Bridge media.

## 14. What the engine enables in Star Bridge

| Sound category | Suitable playback |
| --- | --- |
| Warp-core or impulse ambience | Looping resident sprite |
| Interface and confirmation sounds | Triggered resident sprite |
| Phaser, torpedo and shield effects | Triggered resident sprite |
| Alerts and alarms | Resident loop or one-shot |
| Bridge officer or computer speech | Cached or streamed voice |
| Mission briefings | Disk-streamed audio |
| Music and cinematic soundtracks | Cached or disk-streamed audio |

These are design capabilities, not a claim that every listed gameplay sound has already been implemented.

A persistent engine can be shared among stations rather than duplicated. The common game-state machine can trigger audio in response to simulation events, retain appropriate sounds across station changes and monitor completion to coordinate visual or narrative events. Specific cross-station behavior remains subject to future integration tests.

## 15. Comparison with dedicated sound hardware

| Function | Dedicated digital audio subsystem | Star Bridge |
| --- | --- | --- |
| Sample timing | Audio clock | GIME timer |
| Voice processing | Sound processor | Native 6309 software |
| Mixing | Hardware or DSP mixer | Software mixer |
| Volume control | Hardware/DSP controls | Software attenuation |
| Sample storage | Sound RAM | Expanded system RAM |
| Streaming | DMA and/or hardware buffers | Software-managed ping-pong buffers |
| Output | DAC | Original CoCo 3 six-bit DAC |
| Application control | Driver API | EDB / native driver |

Star Bridge supplies in software several capabilities commonly delegated to hardware, while retaining the original DAC as the physical output stage.

## 16. Limits and engineering conclusions

- Four software voices share one six-bit mono DAC; no additional physical output channels are created.
- The demonstrated streaming design supports one disk-streamed voice alongside resident audio.
- Buffer replenishment must keep up with consumption, and FIRQ latency must remain bounded.
- The complete implementation requires the accelerated native 6309 and expanded memory target; stock-speed equivalence is not established.
- The GATE8B demo is cached audiovisual playback, not proof of simultaneous disk-streamed video and audio.
- Exact implementation details (driver API addresses, register preservation, gain tables, interrupt timing measurements and memory mappings) should be taken from the matching driver/source and verification artifacts, not from the illustrative pseudocode and diagrams in this report.

The central achievement is that digital sound is no longer a blocking operation performed by BASIC. It is a persistent native subsystem that the application controls. Optimized offline conversion, predecoded audio sprites, buffered streaming, independent voice state, signed saturating mixing and GIME-timed output combine to deliver polyphonic PCM audio alongside an interactive graphical game, using the original CoCo 3 sound circuitry.

**The DAC remains unchanged. The software architecture driving it is what has changed.**

## Related documentation

- [EDB repository README](../README.md)
- [EDB v15 official user manual](USER_MANUAL.md)
- [VCC-EDB emulator](https://github.com/neuroviewalex/VCC-EDB)

**Evidence scope:** earlier EDB FX02/FIRQ and voice-conversion verification records (EDB v10 P2F FIX5, P2G FIX6 and EDB v14 StarBridge voice FX special-algorithm verification), Star Bridge STREAM FIX4/FIX5 and GATE8B recorded development results, and the owner's GATE8B acceptance. This is an architectural report, not an API specification or fresh independent certification.
