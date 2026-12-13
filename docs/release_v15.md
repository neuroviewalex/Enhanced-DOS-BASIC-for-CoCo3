# EDB v15 — December 10, 2026 release

Enhanced DOS BASIC v15 for the CoCo 3, December 10, 2026 distribution.

- FD-502 AutoSequence compatibility detection.
- RAM-cached VCC command.
- Automatic cache routing when returning to the boot drive, coordinated with manual FLIP/JUMP routing.
- SYSALLOC expanded-memory bank service, installer and RAM-disk guard.
- 120 extracted files and comprehensive documentation.

**Credit — Brian Holman (VCC Plus for Mac):** AutoSequence-based emulator detection, compatibility testing on Apple Silicon, and playlist cache-routing analysis.

| Disk | Direct download | Files | Free granules | SHA-256 |
| --- | --- | ---: | ---: | --- |
| BOOT | [EDB_v15_512k_boot.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_boot.dsk) | 57 | 1 | `3802ba78fa57a9939bb75f5d1d87f6c84a02ed86dd69e4b2a5e9327e63a6f2a6` |
| TOOLS | [EDB_v15_512k_tools.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_tools.dsk) | 17 | 46 | `28f1fdc5ac24bd7227666545381facce2e50a0f8aded441d48ba90f1a4c75f60` |
| BENCH | [EDB_v15_512k_bench.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_bench.dsk) | 46 | 5 | `8998a5f1a5d6560fe52de27a998052eb3fd373c8fd42f36aa448a663812caa13` |

All three disks are 184,320 bytes. All three disk images and 120 extracted files match the current distribution. Disk sizes, checksums and allocation chains are recorded in the extraction manifest. Star Bridge is a separate application. [Manual](user_manual.md) · [Synchronization](release_sync.md) · [Manifest](../extracted/manifest.json).

## Coordinated compatibility

The December 12, 2026 owner-approved coordinated Star Bridge development baseline uses these unchanged December 10 EDB v15 disks. Its emulator source is the approved VCC-EDB timing/AutoSequence integration at `aa3010d8b8cf127ad8c050fa47eef27c19aedeca`. VCC-EDB 2.1.9.39 is the designated next release; use the [official releases](https://github.com/neuroviewalex/VCC-EDB/releases) for published binaries. Star Bridge remains a separate development application, not part of the EDB release.

All three disk images and all 120 extracted payloads were independently matched to the approved package on December 12. The original disk bytes, extracted payloads and historical release remain unchanged.
