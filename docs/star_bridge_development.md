# Star Bridge — application architecture

Star Bridge is a single-player companion application for VCC-EDB, targeting an 8 MiB memory expansion and a 125.28 MHz Hitachi 6309 in native mode. Its architecture uses one authoritative shared game-state core, separately loaded station programs, autonomous crew control, background scheduling, and SYSALLOC-managed resources. The player commands the Captain's station. The multimedia design combines a resident four-voice PCM mixer, cached raster high-colour animation, BESCII consoles and station artwork. Application media are selected by volume label. Star Bridge is in development and is not included in the core EDB distribution.

**Current development baseline:** December 12, 2026. The coordinated x64 build was accepted by the owner after gameplay testing. [VCC-EDB 2.1.9.39](https://github.com/neuroviewalex/VCC-EDB/releases/tag/v2.1.9.39) is the corresponding published emulator integration; independent full-game qualification of its rebuilt binaries remains outstanding.

## Current coordinated application

The current application loads station programs and panel caches once behind the original animated starfield, using bounded native sector staging and verified 10-bit bank transfers. It uses a persistent BREAK latch and transactional SYSALLOC rollback before EDB restoration. Warp animation and its sound have exclusive foreground multimedia ownership while ordinary transient alerts and panel redraws are gated. Engineering reuses a compact BASIC workspace and synchronizes cursor changes with the EDB timer. The coordinated development build is owner-approved following gameplay testing; exhaustive independent restart, interrupt and audio qualification is not implied.

## Resource ownership

Expanded memory is managed by SYSALLOC. The application maintains resident PCM samples, cached animation frames, station panels and shared state. Native code preserves the full 10-bit physical page mappings, video-bank state and interrupt state. Resource ownership is tracked through allocation handles. Cached content is reused throughout the application.

## Bridge stations

The Captain is player-controlled. Helm, Tactical, Engineering and Operations are designed around shared state and autonomous crew control. Each station has its own program and disk media; media selection uses volume labels. The shared core coordinates repairs, mission state, communications, arbitration and crew actions.

## Technical references

- [PCM audio engine](star_bridge_audio_engine.md)
- [Raster graphics engine](edb_raster_graphics_engine.md)
- [8 MiB addressing](vcc_edb_8mib_memory_addressing.md)
- [EDB user manual](user_manual.md)
