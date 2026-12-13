# EDB v15 release synchronization

**Owner-designated authority — December 10, 2026.** The BOOT, TOOLS and BENCH images constitute the current distribution. Internal disk bytes and labels are preserved. Each image is 184,320 bytes.

| Disk | Direct download | Files | Free granules | SHA-256 |
| --- | --- | ---: | ---: | --- |
| BOOT | [EDB_v15_512k_boot.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_boot.dsk) | 57 | 1 | `3802ba78fa57a9939bb75f5d1d87f6c84a02ed86dd69e4b2a5e9327e63a6f2a6` |
| TOOLS | [EDB_v15_512k_tools.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_tools.dsk) | 17 | 46 | `28f1fdc5ac24bd7227666545381facce2e50a0f8aded441d48ba90f1a4c75f60` |
| BENCH | [EDB_v15_512k_bench.dsk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_bench.dsk) | 46 | 5 | `8998a5f1a5d6560fe52de27a998052eb3fd373c8fd42f36aa448a663812caa13` |

| Disk | Git blob SHA |
| --- | --- |
| EDB_v15_512k_boot.dsk | `74574c4d4a253127641674b7b0eeb1021e70c330` |
| EDB_v15_512k_tools.dsk | `9fe60ee87854430baa4fb7b7bfd589c6e56fff42` |
| EDB_v15_512k_bench.dsk | `9c03b736d6efe139880f0a531b4ea7c88cea6004` |

## Exact extraction

The [manifest](../extracted/manifest.json) records all 120 payloads, internal names, lowercase host paths, lengths, Git blob hashes and allocation chains. All 120 payloads are extracted directly from the distribution disks. All three FATs and directory chains are validated. BOOT has one free granule. Use matching BOOT and TOOLS.

## Features and attribution

**Credit — Brian Holman (VCC Plus for Mac):** AutoSequence-based emulator detection, compatibility testing on Apple Silicon, and playlist cache-routing analysis.

A successful CDSEQ playlist search can relocate the RAM cache from logical drive 3 onto the physical boot drive number (0 or 1), exposing physical FD3. CDSEQ records automatic relocation ownership at reserved RAMDISK bytes `$632A–$632B`. Explicit numeric, empty and supported relative CD forms returning to the boot drive restore the D3 cache only if the ownership record, driver signatures and routing tuple match. CD probes/selects physical BOOT; failure or BREAK during the guarded restore rolls back routing and attempts to restore the previous drive. The selected playlist image stays mounted but is masked by the restored cache until a later search exposes it. Named-volume CD retains its behavior. Successful manual FLIP/JUMP routing transitions relinquish automatic ownership. Use matched BOOT/TOOLS, and select application media by unique volume label, never playlist order or index. Direct DRIVE or external POKEs are not equivalent to this restoration.

`VCC` checks the FD-502 AutoSequence signature `$ED` at `$7F05` and a nonzero version at `$7F06` (standard base `$7F00`). It preserves an already active interface; otherwise it temporarily activates extended reads at `$7F02`, checks the signature, disables on success and restores the saved inactive byte unless that byte was `$ED` (which would reactivate it); failure restores the saved byte. No disk-switch request is issued. The exact outputs are `EDB is running under VCC-EDB.` and `EDB requires VCC-EDB.`. The positive message indicates protocol availability rather than emulator brand; CDSEQ requires protocol version 1. Nondefault bases and coincidental RAM signatures are limitations. No legacy GIME fallback remains. VCC.BAS is included in the RAM cache.

BOOT includes `SYSABANK.BIN`, `SYSABINS.BIN` and `SYSAGUAR.BIN`; DOS.DRV, BOOT.DRV and RAMBOOT.DRV integrate native SYSALLOC initialization and RAM-disk protection. Use the matching inspected allocator ABI and retain/release handles; raw MMU mappings do not allocate pages. This is system-wide ownership infrastructure, separate from BASIC workspace and XMM diagnostics, not a full callable-ABI specification or the Star Bridge game.

## Verification scope

All three disk images and 120 extracted files match the current distribution. Disk sizes, checksums and allocation chains are recorded in the extraction manifest.

BENCH retains its 46 files, five free granules, SMBSCORE2 records (6809: 13,112; 6309: 13,001 at 125.28 MHz) and XMM autorun profile. These are stored results, not fresh measurements. BOOT sysinfo.inf records CoCo3 8192k Hitachi 6309 125.28MHz; it is cached data.

## Distribution

See [release notes](release_v15.md), [GitHub releases](https://github.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/releases) and the [extraction manifest](../extracted/manifest.json).

## Coordinated compatibility

The December 12, 2026 owner-approved coordinated Star Bridge development baseline uses these unchanged December 10 EDB v15 disks. Its emulator source is the approved VCC-EDB timing/AutoSequence integration at `aa3010d8b8cf127ad8c050fa47eef27c19aedeca`. VCC-EDB 2.1.9.39 is the designated next release; use the [official releases](https://github.com/neuroviewalex/VCC-EDB/releases) for published binaries. Star Bridge remains a separate development application, not part of the EDB release.

All three disk images and all 120 extracted payloads were independently matched to the approved package on December 12. The original disk bytes, extracted payloads and historical release remain unchanged.
