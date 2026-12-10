# EDB v15 - Complete BASIC Program and Function Reference

**Release synchronization (2026-12-10; EDB v15):** The December 10 owner-approved BOOT and TOOLS and unchanged BENCH are authoritative. All 120 extracted payloads match the three root disk images. See [release synchronization](release_sync.md).

**Official v15 inventory: BOOT, TOOLS and the full-color XMM BENCH disk**  
**Source baseline:** Current v15 release extraction verified in [manifest.json](../extracted/manifest.json).  
**Documentation coverage:** **49 BASIC entries** (26 BOOT, 15 TOOLS, 8 BENCH), including the literal `*.BAS` file and three HELP entries.  
**Validation:** Exact disk and 120-payload byte-level audit; static source auditing does not replace runtime tests.

## Start here

- [**Official EDB v15 User Manual**](user_manual.md) - all commands, FIND/LOAD/EDIT/SAVE, XMM, and Sockmaster Classic instructions.
- [**BOOT BASIC programs and functions**](basic_programs_boot.md) - **26 entries**. Startup, profiles, disk navigation, display, editor dispatcher, file commands and upgrades.
- [**TOOLS BASIC programs and functions**](basic_programs_tools.md) - **15 entries**. HELP, FIND/TYPE, disk checks, guarded copying, installation and memory reporting.
- [**BENCH BASIC programs and functions**](basic_programs_bench.md) - **8 entries**. XMM diagnostics, service/native benchmarks and results viewer.

Every program section explains its purpose, command syntax where applicable, implementation paths, important GOSUB routine entry points, dependencies, side effects, and known limitations. A `GOSUB` line number is local to its own BASIC file; it is not a command name.

## BOOT disk - 26 BASIC entries

| File | Documentation | Direct source |
| --- | --- | --- |
| `*.BAS` | [Startup stub](basic_programs_boot.md#bas---boot-entry-stub) | [File](../extracted/boot/*.bas) |
| `ADMIN.BAS` | [Administrator profile](basic_programs_boot.md#adminbas---administrator-profile) | [File](../extracted/boot/admin.bas) |
| `AUTORUN.BAS` | [Autorun state, read-only INFO and profile editing](basic_programs_boot.md#autorunbas---per-disk-autorun) | [File](../extracted/boot/autorun.bas) |
| `CD.BAS` | [Drive/volume and playlist navigation](basic_programs_boot.md#cdbas---drive-and-volume-navigation) | [File](../extracted/boot/cd.bas) |
| `COLOR.BAS` | [Foreground/background/palette](basic_programs_boot.md#colorbas---text-colour-and-palette) | [File](../extracted/boot/color.bas) |
| `CPUID.BAS` | [Hardware-identity dispatcher](basic_programs_boot.md#cpuidbas---hardware-identification) | [File](../extracted/boot/cpuid.bas) |
| `CURSOR.BAS` | [Cursor restoration](basic_programs_boot.md#cursorbas---cursor-restoration) | [File](../extracted/boot/cursor.bas) |
| `DEL.BAS` | [Delete file](basic_programs_boot.md#delbas---delete-a-file) | [File](../extracted/boot/del.bas) |
| `DIR.BAS` | [Directory filters and free space](basic_programs_boot.md#dirbas---directory-and-free-space) | [File](../extracted/boot/dir.bas) |
| `EDIT.BAS` | [Filename-based editor dispatcher](basic_programs_boot.md#editbas---edit-filename-dispatcher) | [File](../extracted/boot/edit.bas) |
| `FORMAT.BAS` | [Directory/FAT initialization](basic_programs_boot.md#formatbas---initialize-a-disk-directory) | [File](../extracted/boot/format.bas) |
| `HELP.BAS` | [Help dispatcher](basic_programs_boot.md#helpbas---boot-help-dispatcher) | [File](../extracted/boot/help.bas) |
| `ID.BAS` | [Cached system information](basic_programs_boot.md#idbas---cached-system-information) | [File](../extracted/boot/id.bas) |
| `KEYREP.BAS` | [Key repeat settings](basic_programs_boot.md#keyrepbas---keyboard-repeat) | [File](../extracted/boot/keyrep.bas) |
| `LABEL.BAS` | [Volume label editor](basic_programs_boot.md#labelbas---change-volume-label) | [File](../extracted/boot/label.bas) |
| `LAST.BAS` | [File history](basic_programs_boot.md#lastbas---filename-history) | [File](../extracted/boot/last.bas) |
| `PATH.BAS` | [Disk search order](basic_programs_boot.md#pathbas---drive-search-order) | [File](../extracted/boot/path.bas) |
| `REBOOT.BAS` | [Native reboot](basic_programs_boot.md#rebootbas---restart-edb) | [File](../extracted/boot/reboot.bas) |
| `REN.BAS` | [Verified rename](basic_programs_boot.md#renbas---verified-file-rename) | [File](../extracted/boot/ren.bas) |
| `STARTUP.BAS` | [Startup profile](basic_programs_boot.md#startupbas---active-startup-profile) | [File](../extracted/boot/startup.bas) |
| `UPGRADE.BAS` | [Install and cache refresh](basic_programs_boot.md#upgradebas---install-and-refresh-cache) | [File](../extracted/boot/upgrade.bas) |
| `USER.BAS` | [User profile](basic_programs_boot.md#userbas---user-profile-and-login) | [File](../extracted/boot/user.bas) |
| `VCC.BAS` | [AutoSequence compatibility check](basic_programs_boot.md#vccbas---emulator-check) | [File](../extracted/boot/vcc.bas) |
| `VER.BAS` | [EDB version](basic_programs_boot.md#verbas---version-information) | [File](../extracted/boot/ver.bas) |
| `VOL.BAS` | [Disk volume display](basic_programs_boot.md#volbas---volume-name) | [File](../extracted/boot/vol.bas) |
| `WIDTH.BAS` | [32/40/80 text mode](basic_programs_boot.md#widthbas---text-display-width) | [File](../extracted/boot/width.bas) |

## TOOLS disk - 15 BASIC entries

| File | Documentation | Direct source |
| --- | --- | --- |
| `CHKDSK.BAS` | [Geometry dispatcher](basic_programs_tools.md#chkdskbas---geometry-aware-checker-dispatcher) | [File](../extracted/tools/chkdsk.bas) |
| `CHKDSK35.BAS` | [35-track engine](basic_programs_tools.md#chkdsk35bas---35-track-fat-audit-and-repair) | [File](../extracted/tools/chkdsk35.bas) |
| `CHKDSK40.BAS` | [40-track engine](basic_programs_tools.md#chkdsk40bas---40-track-fat-audit-and-repair) | [File](../extracted/tools/chkdsk40.bas) |
| `COMPARE.BAS` | [File comparison](basic_programs_tools.md#comparebas---byte-for-byte-file-comparison) | [File](../extracted/tools/compare.bas) |
| `DISKCOPY.BAS` | [Verified copy / FULL](basic_programs_tools.md#diskcopybas---verified-file-copy-or-full-disk-backup) | [File](../extracted/tools/diskcopy.bas) |
| `FIND.BAS` | [FIND dispatcher](basic_programs_tools.md#findbas---find-dispatcher) | [File](../extracted/tools/find.bas) |
| `FLIP.BAS` | [RAM and physical drive routing](basic_programs_tools.md#flipbas---ram-and-physical-drive-routing) | [File](../extracted/tools/flip.bas) |
| `HELP.BAS` | [Full help engine](basic_programs_tools.md#helpbas---integrated-topic-reference) | [File](../extracted/tools/help.bas) |
| `INSTALL.BAS` | [Guarded install/backup](basic_programs_tools.md#installbas---guarded-file-install-and-backup) | [File](../extracted/tools/install.bas) |
| `JUMP.BAS` | [Drive/program navigation](basic_programs_tools.md#jumpbas---drive-navigation-with-optional-program) | [File](../extracted/tools/jump.bas) |
| `KEYPEEK.BAS` | Keyboard diagnostic (tokenized source) | [File](../extracted/tools/keypeek.bas) |
| `MEM.BAS` | [Memory status/map](basic_programs_tools.md#membas---basic-memory-status-and-map) | [File](../extracted/tools/mem.bas) |
| `SYSMAP.BAS` | [Memory map explainer](basic_programs_tools.md#sysmapbas---legacy-and-512k-map-overview) | [File](../extracted/tools/sysmap.bas) |
| `T40.BAS` | [Compatibility CHKDSK wrapper](basic_programs_tools.md#t40bas---geometry-checker-compatibility-wrapper) | [File](../extracted/tools/t40.bas) |
| `TYPE.BAS` | [TYPE and FIND engine](basic_programs_tools.md#typebas---disk-file-viewer-and-find-engine) | [File](../extracted/tools/type.bas) |

## BENCH disk - 8 BASIC entries

| File | Documentation | Direct source |
| --- | --- | --- |
| `HELP.BAS` | [Duplicate full help engine](basic_programs_bench.md#helpbas---integrated-help-copy) | [File](../extracted/bench/help.bas) |
| `XBENCH.BAS` | [XMEM/XMATH service benchmark](basic_programs_bench.md#xbenchbas---legacy-xmemxmath-service-benchmark) | [File](../extracted/bench/xbench.bas) |
| `XMBCPU.BAS` | [6809 / 6309 native tests](basic_programs_bench.md#xmbcpubas---6809-and-6309-native-memory-comparison) | [File](../extracted/bench/xmbcpu.bas) |
| `SMBENCH.BAS` | [Sockmaster Classic BASIC loop and CPU-tagged score persistence](basic_programs_bench.md#smbenchbas---sockmaster-classic-basic-benchmark) | [File](../extracted/bench/smbench.bas) |
| `XMM.BAS` | [Diagnostics controller](basic_programs_bench.md#xmmbas---xmm-diagnostics-controller) | [File](../extracted/bench/xmm.bas) |
| `XMSHOW.BAS` | [Saved benchmark viewer](basic_programs_bench.md#xmshowbas---saved-results-viewer) | [File](../extracted/bench/xmshow.bas) |
| `XMENU.BAS` | [Full-color main menu](basic_programs_bench.md#xmenubas---mouse-driven-main-menu) | [File](../extracted/bench/xmenu.bas) |
| `XMALL.BAS` | [System information viewer](basic_programs_bench.md#xmallbas---system-information-viewer) | [File](../extracted/bench/xmall.bas) |

## Key cross-program interactions

### Programming and editing

`EDIT` with no argument opens the first existing line in RAM; if no program is loaded, it reports `No program loaded.` and returns to the prompt. `EDIT filename` (for example, `EDIT VCC` or `EDIT VCC.BAS`) loads the BASIC listing, opens its first existing line, and leaves it in RAM for subsequent editing or SAVE. A missing filename reports failure without replacing the current listing. `EDIT n` edits the requested existing line. SHIFT + Up/Down browses existing line numbers; ENTER commits and exits. BREAK cancellation remains under investigation; do not rely on it to discard edits until verified. Save valuable unsaved work before loading another program.

    FIND.BAS -> TYPE.BAS -> saved disk .BAS
    LOAD "FILE.BAS" -> BASIC RAM program
    EDIT [line] -> native EDIT.DRV; no line = first existing line (or graceful empty exit)
    EDIT filename -> EDIT.BAS wrapper -> load listing -> native editor at first line
    SAVE "FILE.BAS" -> DOSCORE.DRV save hook
    LAST.BAS -> last-load / last-run / next-save records

See the [complete user workflow](user_manual.md#2-the-five-command-programming-workflow). FIND is **file-based**; it is not a live search of edited BASIC RAM.

### Disk and filesystem services

    CD.BAS -> VOL.BAS -> optional AUTORUN profile
    CD.BAS -> CDSEQ.DRV or CDINIT.DRV
    CDSEQ.DRV -> automatic ownership -> explicit CD boot return
    FLIP.BAS / JUMP.BAS -> relinquish automatic ownership
    CHKDSK.BAS -> CHKDSK35.BAS or CHKDSK40.BAS
    DISKCOPY.BAS / INSTALL.BAS -> staged copy + journal + verify
    UPGRADE.BAS -> RAMBOOT.DRV -> cached file refresh
    REN.BAS -> COPY + compare bytes + KILL old file

### Profiles and boot behavior

    *.BAS -> BOOT.DRV
    USER.BAS / ADMIN.BAS -> startup.inf -> REBOOT.BAS
    STARTUP.BAS -> startup.inf (no automatic reboot)
    AUTORUN.BAS -> autorun.inf -> CD.BAS launch policy

### XMM and benchmarks

    XMM.BAS -> XMENU.BAS
      B -> XMBCPU.BAS -> XBENCH.BAS -> SMBENCH.BAS -> XMSHOW.BAS (5 pages)
      S -> native engine + XT*.DRV checks -> XMALL.BAS (10 pages)
      XMENU / XMSHOW / XMALL -> XKEY.DRV + HRTANDY.DRV + XHOVER.BIN + X32 templates
      Viewer EXIT -> XMM menu; menu EXIT -> EDB

## Source, terminology and scope

- The official BOOT, TOOLS and BENCH disks are represented in [`extracted/`](../extracted/) and verified by [`manifest.json`](../extracted/manifest.json). There are **120 extracted files (49 BASIC)**.
- Files are stored in their original tokenized CoCo BASIC format. Text shown in the reference was reconstructed from BASIC tokens and reviewed by program line number; it was **not** substituted into the disks.
- `*.BAS` is a **literal directory filename** on BOOT; do not count it as a wildcard file collection.
- The three `HELP.BAS` directory entries are counted separately. TOOLS and BENCH hold the same full program; BOOT holds a different small dispatcher.
- A **local routine** refers to a numbered BASIC code block, usually called by `GOSUB`, often including return, error and cleanup paths. The disk-specific chapters identify the primary routines and roles rather than claiming every individual BASIC statement is a public API.
- Native `.DRV` and `.BIN` programs are described as dependencies when called. A complete native machine-code API manual would be a separate companion project.
- Behaviors based only on static source inspection are described as such. Hardware-dependent behavior, error recovery and timing require emulator/hardware tests before being presented as runtime guarantees.

## Updating the reference

For each authorized future change to an EDB `.BAS` file:

1. Read the current official source and existing relevant documentation.
2. Update the appropriate disk-specific entry, including syntax, internal routines, dependencies and important cautions.
3. Keep the index and the main user manual consistent; preserve existing content not involved in the update.
4. Commit documentation changes with a clear explanation and verify the Git diff.
5. Never silently modify EDB binaries or declare a new software baseline as part of a manual-only edit.

The authoritative reference lives alongside [`user_manual.md`](user_manual.md). The owner-designated repository images and extracted sources match the approved baselines. The December 10 images are the December 10 approved BOOT/TOOLS and unchanged BENCH.


**Historical BENCH FIX13 implementation (2026-11-28; preceding the 46-file distribution):** Normal button labels and delimiters are yellow on black. During hover, only the label flashes white/black; angle-bracket delimiters stay yellow. The white lowercase x stays visible during hover and blinks elsewhere. The FIX9 fractional timing, green PASS and score/value colors, white separators, cached CPU identification and benchmark handoff are preserved. Compared with FIX11, only 18 disk bytes in XHOVER.BIN changed; 44 other files and all 16 templates are identical. Static verification passed; FIX13 live testing and a full scoring regression remain outstanding. Live legacy-console multicolor rendering remains outstanding. The disk has 45 files and six free granules.

## v15 implementation additions

`VCC` checks the FD-502 AutoSequence signature `$ED` at `$7F05` and a nonzero version at `$7F06` (standard base `$7F00`). It leaves an already active interface active; otherwise it saves `$7F02`, writes `$ED` to activate extended reads and checks the signature. On success it disables the interface and restores the saved byte unless it was `$ED` (which would reactivate it); on failure it restores the saved byte. No disk-switch request is issued. Exact messages: `EDB is running under VCC-EDB.` or `EDB requires VCC-EDB.`. The positive result indicates protocol availability, not uniquely an emulator brand; compatible implementations such as VCC Plus can pass. CDSEQ requires protocol version 1. A positive result is not proof of a populated playlist or full compatibility. Nondefault base addresses and coincidental RAM signatures remain limitations. There is no GIME fallback; VCC.BAS is included in the boot RAM cache.

A successful CDSEQ search may move the RAM cache from logical D3 to the physical boot drive number (0 or 1) to expose physical FD3. CDSEQ records automatic ownership at reserved RAMDISK bytes `$632A–$632B`. An explicit numeric, empty or supported relative CD returning to the boot drive restores D3 cache routing only when ownership, native signatures and routing tuple agree; it probes/selects physical BOOT. Failure or BREAK during guarded restoration rolls back routing and attempts to restore the previous drive. The selected playlist image remains mounted but is masked by the restored RAM cache until a later search re-exposes FD3. Named-volume CD retains existing behavior. Successful manual FLIP/JUMP routing changes clear automatic ownership; use matched BOOT and TOOLS. Direct DRIVE and raw POKEs are not equivalent to restoration. Application media must be selected by unique volume label, never by playlist index or order.

The approved BOOT contains `SYSABANK.BIN`, `SYSABINS.BIN` and `SYSAGUAR.BIN`. Updated DOS.DRV, BOOT.DRV and RAMBOOT.DRV integrate native SYSALLOC initialization and RAM-disk protection. This is system-wide expanded-memory ownership infrastructure, separate from BASIC workspace and XMM diagnostics. Allocate through the matching inspected ABI, retain and release handles, and restore native CPU/MMU state; raw MMU mappings do not allocate physical pages or confer ownership. Do not infer available pages from installed RAM size. The binaries are present; this manual is not a full callable-ABI specification or a distribution of Star Bridge.
