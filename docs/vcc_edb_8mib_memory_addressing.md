# VCC-EDB — 8 MiB Expanded Memory Addressing

**Technical reference for Enhanced DOS BASIC v15 and Star Bridge**  
**Architecture:** CoCo 3 GIME MMU, NoCan3-compatible memory expansion  
**Star Bridge target:** VCC-EDB, Hitachi 6309 native mode at 125.28 MHz, 8192 KiB RAM  
**Updated:** December 12, 2026 — EDB v15 / VCC-EDB 2.1.9.39

## 1. Logical and physical memory

The Motorola 6809 and Hitachi 6309 have a 16-bit logical address space of 64 KiB. The CoCo 3 GIME memory management unit (MMU) divides this space into eight 8 KiB windows, each of which can be mapped to a physical memory page.

| Installed RAM | 8 KiB pages | Effective page address bits |
| --- | ---: | ---: |
| 128 KiB | 16 | 4 |
| 512 KiB | 64 | 6 |
| 2 MiB | 256 | 8 |
| 4 MiB (theoretical intermediate capacity) | 512 | 9 |
| 8 MiB | 1024 | 10 |

A stock 512 KiB CoCo 3 requires six page bits. An eight-bit MMU page value can select 256 pages, or 2 MiB. Addressing 8 MiB requires two additional page bits.

VCC-EDB supports the 128 KiB, 512 KiB, 2 MiB and 8 MiB configurations. The 4 MiB row illustrates the addressing arithmetic; it is not a selectable configuration in the audited implementation.

## 2. NoCan3 extension register: $FF9B

In the 8 MiB configuration, VCC-EDB implements the NoCan3 expansion scheme. Register $FF9B supplies the two upper CPU MMU page bits and a separate video-bank selection.

```text
Bit:     7    6    5    4    3    2    1    0
       +----+----+----+----+----+----+----+----+
$FF9B  | -- | -- | P9 | P8 | V3 | V2 | V1 | V0 |
       +----+----+----+----+----+----+----+----+
                   CPU       Video bank
                  prefix

Effective physical page:
        P9 P8 | P7 P6 P5 P4 P3 P2 P1 P0
        $FF9B | value written to $FFA0–$FFAF
```

| Bits | Function in 8 MiB mode |
| --- | --- |
| 7–6 | Ignored by the expansion handler |
| 5–4 | Upper two bits of the CPU MMU page number |
| 3–0 | Independent four-bit video-bank selection |

The CPU prefix selects one of four 2 MiB regions:

| CPU prefix field | Effective pages | Physical RAM byte addresses |
| --- | --- | --- |
| $00 | $000–$0FF (0–255) | $000000–$1FFFFF |
| $10 | $100–$1FF (256–511) | $200000–$3FFFFF |
| $20 | $200–$2FF (512–767) | $400000–$5FFFFF |
| $30 | $300–$3FF (768–1023) | $600000–$7FFFFF |

The values in the first column represent only the CPU prefix field, not necessarily the entire byte written to $FF9B. Preserve the active video-bank field when changing the CPU prefix.

In 2 MiB mode, the handler uses the low two bits for video-bank selection and clears the CPU prefix. In 128 KiB and 512 KiB modes, this expansion handler ignores the write.

## 3. MMU windows and tasks

The GIME provides two sets of eight mapping registers. The MMU must be enabled ($FF90 bit 6), and $FF91 bit 0 selects the active task.

| CPU logical window | Task 0 | Task 1 |
| --- | --- | --- |
| $0000–$1FFF | $FFA0 | $FFA8 |
| $2000–$3FFF | $FFA1 | $FFA9 |
| $4000–$5FFF | $FFA2 | $FFAA |
| $6000–$7FFF | $FFA3 | $FFAB |
| $8000–$9FFF | $FFA4 | $FFAC |
| $A000–$BFFF | $FFA5 | $FFAD |
| $C000–$DFFF | $FFA6 | $FFAE |
| $E000–$FFFF | $FFA7 | $FFAF |

The final window is not an unrestricted 8 KiB RAM aperture: I/O, vector handling and ROM/cartridge overlays must be respected. The ordinary address-translation formula applies to RAM accesses, subject to these special mappings.

## 4. Address translation

```text
CPU window        = logical_address >> 13
Page offset       = logical_address & $1FFF
CPU prefix        = (FF9B_value & $30) << 4
Physical page     = CPU_prefix | MMU_register_write_value
Physical address  = (physical_page << 13) | page_offset

For a desired physical page P:
FF9B prefix field = (P >> 4) & $30
MMU register byte = P & $FF
```

Ten page bits plus thirteen offset bits produce a 23-bit physical RAM address space, from $000000 through $7FFFFF. The CPU instruction set and its logical addresses remain 16-bit.

## 5. Worked assembly example

Map physical page 773 ($305) into the $6000–$7FFF window of task 0:

```asm
        LDA   #$30
        STA   $FF9B
        LDA   #$05
        STA   $FFA3
```

The resulting physical page is $305. Its start address is $60A000 and its last byte is $60BFFF.

| Logical address | Physical address |
| --- | --- |
| $6000 | $60A000 |
| $6001 | $60A001 |
| $7000 | $60B000 |
| $7FFF | $60BFFF |

This minimal illustration assumes an enabled MMU, task 0, video bank zero, an available mapping window and execution from unaffected memory. It is not a standalone callable routine and must not be executed blindly from BASIC or an active game.

A production mapping operation must preserve the current video selection, protect the prefix/register write pair from competing interrupt handlers, maintain the prior full mapping and restore the mapping as appropriate.

## 6. Upper bits are latched separately for each MMU register

The prefix is sampled when an individual MMU register is written. It is not a global CPU bank switch that retroactively alters all eight windows.

The relevant VCC-EDB implementation stores the combined value in a 16-bit internal MMU entry. Consequently, windows in the same task can address entirely different 2 MiB regions at the same time.

Illustrative simultaneous mapping:

| CPU logical window | Task 0 register | Physical page | Physical RAM start |
| --- | --- | --- | --- |
| $0000–$1FFF | $FFA0 | $038 | $070000 |
| $2000–$3FFF | $FFA1 | $039 | $072000 |
| $4000–$5FFF | $FFA2 | $120 | $240000 |
| $6000–$7FFF | $FFA3 | $305 | $60A000 |
| $8000–$9FFF | $FFA4 | $240 | $480000 |

This table demonstrates the hardware model; it is not an allocation table for Star Bridge.

Changing $FF9B changes the prefix for subsequent MMU writes and updates the independent video-bank selection. Previously mapped CPU pages retain their latched upper bits until their individual MMU entries are rewritten.

## 7. Implementation and preservation considerations

- Maintain a software shadow of $FF9B and the full 10-bit page values for any MMU registers owned by the application. The audited GIME read handler returns $1B for $FF9B, rather than returning the stored expansion setting. Reading the standard MMU register returns its last written byte, not the latched upper two bits.
- Coordinate MMU ownership between foreground BASIC, native services, animation routines, and IRQ/FIRQ audio handlers. A competing write between the prefix and the MMU register write can map an unintended page.
- Where necessary, use a short interrupt-protected critical section, preserving and restoring the original interrupt-mask state. Do not disable audio interrupts across long transfers.
- Preserve the video-bank field on CPU remapping, and preserve the CPU prefix when deliberately changing the video bank.
- Restore each changed MMU entry using its original upper and lower page bits. Restoring $FF9B alone does not restore previously changed mappings.
- Keep executing code, stack, interrupt handlers and essential system data outside any window being temporarily remapped, and respect EDB SYSALLOC ownership and explicit handles. Raw mappings do not allocate pages.
- Confirm the configured RAM capacity before using extended pages. Never assume the extension exists on an unexpanded physical CoCo 3.

## 8. Application to Star Bridge

Expanded memory provides the addressing foundation for keeping substantial game resources resident while the 6309 executes within its ordinary logical address space. Relevant uses include:

- Persistent animation caches and viewscreen frame data.
- Memory-resident PCM audio sprites and sample banks.
- Buffered disk-streaming audio.
- Station artwork and graphical assets.
- Resident native engines and shared game-state data.

An engine can temporarily map a needed page into an available window, operate on the data in place, then restore the previous mapping. Bank switching does not require relocating the underlying physical data. The 8 MiB is a shared resource, not 8 MiB of simultaneously visible linear BASIC workspace.

Star Bridge's target is VCC-EDB with an 8 MiB expansion and a 125.28 MHz native Hitachi 6309. This document describes the memory architecture that makes these uses possible; it does not certify a particular game-build page allocation or imply stock-speed physical hardware compatibility.

Star Bridge uses SYSALLOC for shared state, PCM, animation and station caches. Preserve full 10-bit mappings, video bank, CPU prefix and interrupt state. See [current development architecture](star_bridge_development.md).

See also [Star Bridge — Real-Time Digital Audio Engine](star_bridge_audio_engine.md).

## 9. Source verification and attribution

The expansion mechanism is existing VCC functionality, not a new EDB-specific MMU design.

The original addressing audit was performed December 3, 2026. Current release source references are pinned to [VCC-EDB 2.1.9.39](https://github.com/neuroviewalex/VCC-EDB/releases/tag/v2.1.9.39):

- [tcc1014mmu.cpp](https://github.com/neuroviewalex/VCC-EDB/blob/v2.1.9.39/tcc1014mmu.cpp): RAM configurations and masks; `SetMmuRegister`; `SetDistoRamBank`; `SetMmuPrefix`; logical-to-physical memory access. Current release blob: `bf3175ec13a73ae5dfa344f0700f0be3379864f9`.
- [tcc1014registers.cpp](https://github.com/neuroviewalex/VCC-EDB/blob/v2.1.9.39/tcc1014registers.cpp): GIME write dispatch for $FF9B, MMU register access, task selection and readback behavior. Current release blob: `e236a8f3f88f60429533a7759c000bc2bd2dee5f`.
- [Upstream VCC project](https://github.com/VCCE/VCC).

Verification scope: the original reference is based on static inspection and address arithmetic. The current .39 [dual-architecture qualification](https://github.com/neuroviewalex/VCC-EDB/actions/runs/49056627548) also passes emulator guest MMU tests. Separate development tests verified all 747 station-cache transfers and 190,051 cached payload bytes against disk files, including the full 8 KiB Helm H2 panel in physical bank 344. This does not certify arbitrary-bank allocation, exhaustive application concurrency or physical hardware.

BOOT contains `SYSABANK.BIN`, `SYSABINS.BIN` and `SYSAGUAR.BIN`. DOS.DRV, BOOT.DRV and RAMBOOT.DRV integrate native SYSALLOC initialization and RAM-disk protection. This is system-wide expanded-memory ownership infrastructure, separate from BASIC workspace and XMM diagnostics. Allocate through the matching inspected ABI, retain and release handles, and restore native CPU/MMU state; raw MMU mappings do not allocate physical pages or confer ownership. Do not infer available pages from installed RAM size. The binaries are present; this manual is not a full callable-ABI specification or a distribution of Star Bridge.
