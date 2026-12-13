# EDB v15 — Sockmaster Classic BASIC benchmark

**Release synchronization (2026-12-12; EDB v15):** BOOT, TOOLS and BENCH form the verified [December 12 distribution](https://github.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/releases/tag/v15-20261212). All 120 extracted payloads match the approved disk images. See [release synchronization](release_sync.md).

**Status:** Four-trial Sockmaster benchmark with independent CPU score records.

**Attribution:** Original three-line BASIC loop credited to Sockmaster.

## Disk image and verification

The benchmark uses four trials, independently persisted CPU-tagged scores with dynamic cached clocks, clean transitions and inherited display restoration.

[Download the official BENCH disk](https://raw.githubusercontent.com/neuroviewalex/Enhanced-DOS-BASIC-for-CoCo3/main/EDB_v15_512k_bench.dsk)

| Property | Value |
| --- | --- |
| Image size | 184,320 bytes |
| SHA-256 | `8998a5f1a5d6560fe52de27a998052eb3fd373c8fd42f36aa448a663812caa13` |
| Git blob SHA | `9c03b736d6efe139880f0a531b4ea7c88cea6004` |
| Contents | 46 files; 73 allocated and 5 free granules |

These hashes identify the current BENCH distribution. See [manifest](../extracted/manifest.json).

## Using the benchmark

Sockmaster's original 60-tick interpreted BASIC loop runs four times without printing or disk I/O inside the timed loop. `SMBENCH.BAS` calculates a rounded mean per 60 ticks, not the sum, and saves independent CPU score/clock pairs in `SMBSCORE.DAT` using the `SMBSCORE2` format after a successful run. At 60 TIMER ticks/sec each trial lasts one second; the benchmark interface displays only basic test/score information, not sample count or duration. In the full suite the viewer opens at page 1; press S or navigate to page 5. Direct aliases `XMM CLASSIC`, `XMM SOCK` and `XMM SOCKMASTER` launch just this test and open page 5 after successful saving.

Page 5 displays independent measured 6809 and 6309 scores and their cached clock speeds, with no fixed-clock gate. SMBENCH reads the CPU name and MHz from the BOOT disk's cached SYSINFO.INF (not live CPU detection); after changing processor or clock, refresh the cache through the normal EDB startup path before benchmarking. The latest run updates only that CPU's pair; the other pair survives. Unmeasured CPU rows show --. The multiplier columns compare the most recently measured score to the historical 6809 bases 100 and 200. The historical 13,544-point result remains a documentation reference, not a substitute for a measured row.

SMBSCORE.DAT uses the SMBSCORE2 marker after the first successful new save, followed by last CPU index (0=6809, 1=6309), 6809 score, 6809 MHz, 6309 score, 6309 MHz, each on its own BASIC sequential-file record. A zero score/clock pair indicates unmeasured. The older SMBSCORE15 record has no CPU tag and must not be assigned to either CPU row. The current uploaded BENCH already contains SMBSCORE2. The viewer can still use its untagged score for the multiplier columns. The first successful benchmark migrates it without assigning its old value to a processor. SMBENCH reopens the new record and checks the CPU index and both score/clock pairs before continuing. A valid cache and a writable BENCH working disk are required. Back up score records; the overwrite is not transactional.

Higher scores mean greater interpreted BASIC loop throughput, not pure native CPU speed.

### Original Sockmaster loop

```basic
10 A=0:TIMER=0
20 IF TIMER<60 THEN A=A+1:GOTO20
30 PRINT A:RUN
```

EDB preserves the timed workload from lines 10 and 20, but performs four trials and collects one final average instead of continually restarting.

## Saved result and comparison viewer

Navigate using mouse PREV/NEXT or keyboard N/P. S jumps to page 5, and the centered `<exit>` button or Q returns to the main menu. Both viewers use native GIME colors: yellow labels and delimiters, white/black flashing hover, green PASS and scores/values, white separators and white lowercase x. The cursor remains visible during hover and blinks elsewhere. A writable BENCH working disk is required; if saving fails the program prints a warning and the score must not be treated as verified persisted data. A new run replaces only the measured CPU's score/clock pair, retaining the other pair; retain copies for comparisons.

## Comparison references

| Sockmaster historical configuration | Score |
| --- | ---: |
| Motorola 6809 at 1 MHz | 100 |
| Hitachi 6309 native at 1 MHz | 114 |
| Motorola 6809 at 2 MHz | 200 |
| Hitachi 6309 native at 2 MHz | 228 |
| Motorola 6809 with doubled-clock accelerator | 268 |
| Hitachi 6309 native with doubled-clock accelerator | 275 |

**Separate EDB reference:** 13,544 — the project author's recorded EDB v15 result with a 6309 native CPU at 125.28 MHz in VCC-EDB. This is a historical reference only; page 5 displays independently measured scores or --.

The reported four-sample average is directly comparable as a **one-second-equivalent** interpreted BASIC loop count. No reference score is generated or changed by the upgrade.

## Preservation and verification

**XMM interface:** Normal button labels and angle-bracket delimiters are yellow on black. Hover flashes the label white/black while delimiters remain yellow. The white lowercase x cursor is steady over buttons and blinks elsewhere. PASS results and score/value fields are green; separators are white. CPU identification and clock information are read from the cached system profile.

## Current release data

The owner-uploaded BENCH contains 46 files and five free granules. SMBSCORE2 stores 6809: 13,112 and 6309: 13,001, both at 125.28 MHz. XMSCORE.DAT and XBSCORE.DAT contain saved results. The included autorun.inf sets XMM, WIDTH 32, COLOR YELLOW ON BLACK, XMM.BAS.  These are stored measurements, not a new runtime test.
