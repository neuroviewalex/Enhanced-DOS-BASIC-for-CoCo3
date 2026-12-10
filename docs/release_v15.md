# EDB v15 — December 10, 2026 release

The on-disk EDB v15 identity is retained. The exact approved BOOT/TOOLS pair and unchanged BENCH constitute this distribution.

- AutoSequence-based VCC detection without reliance on the legacy GIME signature.
- VCC.BAS added to the RAM cache.
- Guarded automatic cache restoration on explicit boot-drive return; matched manual FLIP/JUMP relinquish ownership.
- SYSALLOC bank service, installer and guard from the approved BOOT.
- 120 exact extracted files and updated documentation. Lowercase host filenames/extensions; uppercase EDB prefix permitted.

**Credit — Brian Holman (VCC Plus for Mac):** AutoSequence-based emulator detection, compatibility testing on Apple Silicon, and identification of the playlist cache-routing issue.

| Disk | Direct download | Files | Free granules | SHA-256 |
| --- | --- | ---: | ---: | --- |
| BOOT | [EDB_v15_512k_boot.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_boot.dsk) | 57 | 1 | `3802ba78fa57a9939bb75f5d1d87f6c84a02ed86dd69e4b2a5e9327e63a6f2a6` |
| TOOLS | [EDB_v15_512k_tools.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_tools.dsk) | 17 | 46 | `28f1fdc5ac24bd7227666545381facce2e50a0f8aded441d48ba90f1a4c75f60` |
| BENCH | [EDB_v15_512k_bench.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_bench.dsk) | 46 | 5 | `8998a5f1a5d6560fe52de27a998052eb3fd373c8fd42f36aa448a663812caa13` |

All three disks are 184,320 bytes. All three disk images and 120 extracted files match the current distribution. Disk sizes, checksums and allocation chains are recorded in the extraction manifest. Star Bridge is a separate application. [Manual](user_manual.md) · [Synchronization](release_sync.md) · [Manifest](../extracted/manifest.json).
