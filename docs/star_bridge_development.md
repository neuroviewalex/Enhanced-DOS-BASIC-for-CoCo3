# Star Bridge — current application architecture and development status

**Star Bridge — development status, December 10, 2026:** A separate single-player companion application, with the Captain controlled by the player and other bridge stations intended for autonomous crew AI. Target: VCC-EDB, 8 MiB RAM, 125.28 MHz native 6309. A9A.2 is the accepted limited autonomous-crew development baseline; later A9B/A9C and FIX7/FIX7B graphical integration builds remain candidates. The architecture uses one authoritative shared core, separate station/media disks, SYSALLOC-owned panel, PCM, warp-frame and infrastructure caches and a persistent four-channel PCM mixer. Latest station-cache development uses ten handles and a 28-bank cache containing 24 payloads. FIX7 transferred eight Engineering panels (61,440 bytes) from the existing cache without discrepancies, eliminating 302 redundant reads in the tested startup path. Preserve the existing starfield animation; preload once, consume cached assets and report diagnostics only on failure. An earlier FIX5 recovery case restored 33,104 protected bytes and released ten handles, not a guarantee for later builds. FIX7B restored the writer and passed cold boot/launch; full multimedia initialization, station transitions, mixer-active gameplay and SHIFT+BREAK/restart regression remain open. Prior accepted demonstrations establish audiovisual engine capabilities, not qualification of the latest integrated game.

## Resource ownership

The accepted audiovisual demonstrations use a four-channel 8-bit PCM mixer, 16-bit accumulation, six-bit physical DAC, cached warp frames and raster palette programming. The A6D development proof accounted for 1,472 KiB (184 pages) across nine handles: 32 KiB shared core, 64 KiB panels, 400 KiB PCM, 960 KiB warp and 16 KiB infrastructure. This is a historical allocation proof, not the final ten-handle station-cache size. Later 28-bank cache work uses 24 station payloads. Allocate via the matching inspected SYSALLOC ABI and full 10-bit physical mappings, not fixed-page assumptions.

Shared core owns persistent game state, background repairs, mission branching, communications, arbitration and crew AI. Separate station programs exchange state through the core rather than duplicate authority. Startup and teardown must be transactional: restore protected conventional bytes, release all handles and restore MMU/stack/hook state before restarting without reboot.

## References

- [PCM engine](star_bridge_audio_engine.md)
- [Raster graphics](edb_raster_graphics_engine.md)
- [8 MiB addressing](vcc_edb_8mib_memory_addressing.md)
- [EDB v15.39 manual](user_manual.md)

The application is separate from the three core EDB disks. Its approved baselines and original media are not modified by this repository synchronization.
