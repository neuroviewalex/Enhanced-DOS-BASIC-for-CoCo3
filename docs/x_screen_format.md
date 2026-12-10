# EDB X-screen file format specification (.X32, .X40, .X80)

**Specification revision:** 1.0 — 2026-12-02 (reviewed December 10, 2026; layout unchanged)  
**Origin:** Enhanced DOS BASIC (EDB) for the Tandy Color Computer 3  
**Status:** Published project interoperability specification for the existing EDB v15 X-screen family; not a claim of an adopted industry-wide standard.

## 1. Purpose and scope

X-screen files preserve editable native CoCo text screens in the standard Radio Shack Disk Extended Color BASIC (RS-DOS/DECB) machine-language binary container. They are not ASCII documents, ANSI escape streams, graphics bitmaps, or raw full-frame VRAM dumps. Each file contains a screen image followed by a mode-specific executable display loader.

The objective is lossless interchange of native character and attribute bytes between CoCo applications and host-side editors, while retaining direct display through LOADM and EXEC on a compatible CoCo 3 environment. This document describes the existing on-disk layout, not a new incompatible format or a change to EDB.

In this specification, MUST denotes an interoperability requirement; SHOULD denotes a recommendation. Hexadecimal values use the $ prefix. File offsets, row numbers, and column numbers are zero-based. All sizes are in bytes.

## 2. Screen profiles

| Extension | Columns | Stored rows | Bytes per cell | Screen-data bytes | Bytes per stored row |
|---|---:|---:|---:|---:|---:|
| .X32 | 32 | 15 | 1 | 480 | 32 |
| .X40 | 40 | 23 | 2 | 1840 | 80 |
| .X80 | 80 | 23 | 2 | 3680 | 160 |

The extensions are case-insensitive. Use ordinary RS-DOS 8.3 filenames. The stored image excludes the last physical text row (row 15 in 32-column mode, row 23 in 40/80-column mode), reserved by EDB for command/status/interface use. The following one-row staging area is part of the loader template, not editable document content.

X32 contains one native display byte per cell, including the native semigraphics representation where applicable; there is no separate attribute byte. X40 and X80 contain two bytes per cell, in the order character, attribute. Native character bytes MUST be preserved without ASCII conversion, case normalization, stripping high bits, or substituting spaces for zero bytes. Rows are contiguous in row-major order, with no delimiters or line endings.

## 3. GIME attribute byte (X40/X80)

| Bits | Mask | Meaning |
|---|---|---|
| 7 | $80 | Blink |
| 6 | $40 | Underline |
| 5–3 | $38 | Foreground selector 0–7 (GIME palette slots 8–15) |
| 2–0 | $07 | Background selector 0–7 (GIME palette slots 0–7) |

The physical GIME foreground palette register is $FFB8 + foreground selector; the background register is $FFB0 + background selector. The selector is not a fixed RGB color.

An editor MUST retain all eight bits unless the user explicitly modifies them. A text-only edit changes the character byte, not its attribute. An attribute-only edit changes the attribute byte, not its character. A foreground-only edit replaces bits 5–3; a background-only edit replaces bits 2–0. Copying a complete cell copies both bytes.

Example (hexadecimal): character $41 with attribute $D3 has blink and underline enabled, foreground selector 2 (palette slot 10), and background selector 3. The serialized cell is `41 D3`.

**Palette limitation:** The existing display loader includes palette setup logic and may rely on the active environment's palette. The cell attributes are preserved losslessly, but the format has no independent, mandatory snapshot of all sixteen live GIME palette registers, RGB/composite mode, border color, or blink phase. Identical bytes do not guarantee identical visible colors under different palette configurations. Arbitrary palette snapshot support would require a separately specified extension; it is not part of revision 1.0.

## 4. RS-DOS binary container

The documented EDB profiles use one data block and one execution record. Integers are unsigned, big-endian.

| File offset | Length | Field |
|---|---:|---|
| 0 | 1 | Data-block marker: $00 |
| 1 | 2 | Payload length N (excludes header and trailer) |
| 3 | 2 | Load address: $4000 |
| 5 | S | Native screen data (S from profile table) |
| 5 + S | R | One staging row (R from profile table) |
| 5 + S + R | N − S − R | Mode-specific executable loader/template |
| 5 + N | 1 | Execution-record marker: $FF |
| 6 + N | 2 | Zero length: $0000 |
| 8 + N | 2 | Mode-specific execution address |

The file length MUST be N + 10. The staging row and loader are opaque template bytes, not part of the user-editable image. The loader begins at the execution address shown below. The bytes of a trusted reference template after the screen-data region SHOULD be retained verbatim when editing.

### 4.1 Auto-wait loader profile (later EDB v15 layout)

| Field | X32 | X40 | X80 |
|---|---:|---:|---:|
| Screen data S | 480 | 1840 | 3680 |
| Staging row R | 32 | 80 | 160 |
| Load address | $4000 | $4000 | $4000 |
| Inclusive payload end | $42C8 | $487C | $4FDF |
| Execution address | $4200 | $4780 | $4F00 |
| Payload N | 713 ($02C9) | 2173 ($087D) | 4064 ($0FE0) |
| Complete file length | 723 | 2183 | 4074 |
| First byte after screen data | 485 | 1845 | 3685 |
| Execution record offset | 718 | 2178 | 4069 |

Exact header and trailer examples:

| Profile | First five bytes (hex) | Last five bytes (hex) |
|---|---|---|
| X32 | 00 02 C9 40 00 | FF 00 00 42 00 |
| X40 | 00 08 7D 40 00 | FF 00 00 47 80 |
| X80 | 00 0F E0 40 00 | FF 00 00 4F 00 |

### 4.2 Earlier loader profile

The earlier audited EDB variant is 27 bytes shorter and uses the same image region, staging row, load address and execution address.

| Field | X32 | X40 | X80 |
|---|---:|---:|---:|
| Inclusive payload end | $42AD | $4861 | $4FC4 |
| Payload N | 686 ($02AE) | 2146 ($0862) | 4037 ($0FC5) |
| Complete file length | 696 | 2156 | 4047 |

Readers SHOULD support both documented profiles for data import. Writers SHOULD use a known-good matching reference template. A compatible loader revision can change code without changing its length, so length alone does not authenticate executable code. Other historical or future layouts are outside the scope of these two documented profiles; do not silently interpret unknown layouts as either profile.

## 5. Random access and editing

For a cell at column x and row y, let W be the profile width and B be bytes per cell:

```text
cell_index = y * W + x
file_offset = 5 + B * cell_index
payload_offset = B * cell_index
```

Validate 0 <= x < W and 0 <= y < stored_rows before calculating the offset. X32 stores its native cell at file_offset. X40/X80 store the native character at file_offset and the attribute at file_offset + 1.

For example, X80 at x=10, y=5 has cell index 410 and file offsets 825 (character) and 826 (attribute). The corresponding staging-buffer addresses are $4334 and $4335 when loaded at $4000.

An implementation may edit an in-memory image or directly map the file's screen-data region. Selection, copy/paste, insertion, deletion, fill, and scrolling SHOULD operate on whole cells where appropriate. Temporary cursor and interface overlays MUST NOT contaminate saved document bytes.

## 6. Loading and displaying

For a trusted X-screen file and a compatible CoCo 3/EDB loader environment, select the matching width before executing the file:

```basic
WIDTH 80
LOADM "DEMO.X80"
EXEC
```

For 32/40-column files select WIDTH 32/40 and use the matching extension. These are separate BASIC commands. Reserve the template load region and avoid clobbering a resident program, drivers, or BASIC workspace. Some loader revisions include an automatic keypress wait. The exact display setup and return behavior belong to the embedded loader.

The RS-DOS binary container itself is standard, but embedded display code and video-memory assumptions are environment-specific. Direct execution on arbitrary unmodified ROMs, alternate memory configurations, and operating systems is not guaranteed by this specification. The portable interchange contract is the stored cell representation and binary layout.

**Editor import:** Do not execute unknown embedded machine code to open a screen for editing. Parse the file as binary data, validate its header, mode-specific length and execution record, then copy only the screen region into the editor's buffer or suitably mapped video RAM. When reading a DSK image, use the logical file length from its directory and allocation chain, not the padded sector/granule length. Reject truncated, cross-linked, cyclic, or otherwise invalid allocation chains.

## 7. Saving

A compatible editor can save without generating any 6809 instructions:

1. Obtain a trusted matching-mode reference template (for example the corresponding EDB DEMO.X32, DEMO.X40 or DEMO.X80 from a compatible screen-tools distribution).
2. Capture the screen-data region, excluding cursor, editor overlay and reserved final physical row.
3. Replace exactly S bytes starting at file offset 5 in a copy of the template.
4. Preserve the header, staging row, loader and execution trailer.
5. Write the resulting binary file under the matching extension, with the correct machine-language binary directory type (DECB type 2, binary flag $00) if writing to RS-DOS media.
6. Reopen the logical file and verify all bytes, including header/trailer, edited cell data and trusted template tail. Prefer a new output filename or a safe replacement procedure with a backup.

EDB native code can perform the same operation by staging the trusted template payload at $4000, copying captured screen bytes into the payload prefix, then calling SAVEM with the matching inclusive range and execution address:

```basic
SAVEM "NEW.X32",&H4000,&H42C8,&H4200
SAVEM "NEW.X40",&H4000,&H487C,&H4780
SAVEM "NEW.X80",&H4000,&H4FDF,&H4F00
```

These are alternative examples for the later auto-wait template, not three sequential commands to run against the same buffer. SAVEM is only valid after the complete corresponding payload is correctly staged and protected in memory. Use the shorter inclusive end addresses for the earlier template.

In the audited EDB memory arrangement, 32-column screen capture uses $0400 and high-resolution screen capture uses physical $6C000 (442368 decimal) through EDB extended-memory access. These are implementation details, **not universal VRAM addresses**. Other editors must obtain their own active screen base, stride and MMU mapping. Do not assume ordinary 16-bit PEEK can access a 19-bit physical address. EDB's XSAVE and screen-editor implementations provide examples of the capture/reconstruction approach.

## 8. Host-side reference implementation (Python 3)

This example parses both documented loader profiles, exposes the native cells as a mutable byte array, and builds output using a separately trusted template. It requires no emulator and does not execute CoCo code. It operates on extracted logical files, not entire DSK images.

```python
from pathlib import Path
import struct

# width: (rows, bytes_per_cell, exec_address, allowed_payload_sizes)
PROFILES = {
    32: (15, 1, 0x4200, (686, 713)),
    40: (23, 2, 0x4780, (2146, 2173)),
    80: (23, 2, 0x4F00, (4037, 4064)),
}

def parse_xscreen(raw, width):
    rows, bpc, entry, sizes = PROFILES[width]
    if len(raw) < 10:
        raise ValueError("Truncated binary")
    marker, n, load = struct.unpack_from(">BHH", raw)
    if (marker != 0 or load != 0x4000
            or n not in sizes or len(raw) != n + 10):
        raise ValueError("Invalid X-screen header or length")
    if raw[-5:] != struct.pack(">BHH", 0xFF, 0, entry):
        raise ValueError("Invalid execution record")
    return bytearray(raw[5:5 + width * rows * bpc])

def cell_offset(width, x, y):
    rows, bpc, _, _ = PROFILES[width]
    if not (0 <= x < width and 0 <= y < rows):
        raise IndexError("Cell outside stored screen")
    return (y * width + x) * bpc

def build_xscreen(trusted_template, width, screen):
    original = parse_xscreen(trusted_template, width)
    if len(screen) != len(original):
        raise ValueError("Incorrect screen data length")
    return (trusted_template[:5] + bytes(screen)
            + trusted_template[5 + len(screen):])

# Example: edit an X80 screen, using a known-good X80 template.
source = Path("INPUT.X80").read_bytes()
template = Path("DEMO.X80").read_bytes()
screen = parse_xscreen(source, 80)

i = cell_offset(80, 10, 5)
screen[i] = 0x41  # Native character code; attribute unchanged.
# Example of an explicit foreground-selector change (2):
screen[i + 1] = (screen[i + 1] & 0xC7) | (2 << 3)

output = build_xscreen(template, 80, screen)
with Path("OUTPUT.X80").open("xb") as f:
    f.write(output)
assert Path("OUTPUT.X80").read_bytes() == output
assert parse_xscreen(output, 80) == screen
```

Template trust must be established independently. Structural validation is not a code-signature check. This illustrative reference does not itself locate templates or implement a DSK filesystem.

## 9. Interoperability checks

Implementers SHOULD verify:

- Exact round-trip of every native screen-data byte, including high-bit and zero-valued character codes.
- Independent changes to character, foreground, background, underline and blink.
- First and last stored cells, row boundaries, and rectangular copy/paste.
- Import of both documented loader-length profiles and rejection of malformed/truncated files.
- Unchanged trusted template bytes outside the editable screen-data range.
- Removal of temporary cursors and UI overlays before save.
- Correct logical length, binary directory metadata and readback on RS-DOS disks.
- Display of a trusted exported file in the matching target environment, including palette behavior.

For a no-edit round trip using the input itself as an independently trusted template, the reconstructed logical file should be byte-for-byte identical. When an older screen is exported through a later template, the loader bytes and total file length may differ, but its screen-data region must remain identical.

## 10. EDB relationship and references

EDB developed the XSAVE, XEDIT/XCOLOR/X32ED and mouse-based screen-tool families around this representation. Availability and command syntax depend on the particular EDB utility/media revision; the format is independent of a specific editor UI. This publication documents the audited X-screen layouts and does not add utilities or templates to the core BOOT/TOOLS/BENCH disks. Obtain compatible screen-tool media separately if not included. The v15.39 BENCH screen templates are byte-identical to the prior distribution; BOOT routing and SYSALLOC changes do not change X-screen layout.

Implementation basis: EDB v15 X-screen/XSAVE format audit (2026-11-24), auto-wait integration audit, and lossless-screen and screen-editor UI audits (2026-11-24/25). The profile lengths and addresses were checked against development artifacts. This document does not establish a new tested binary baseline or certify every loader on every CoCo configuration.

Hardware references:
- [CoCo 3 GIME chip reference](https://www.cococommunity.net/socks-gime-register-reference/)
- [Programming in C on the CoCo 3 — color and palette reference](https://vccplus.brianholman.com/manuals/programming-in-c/colors/)
- [Super Extended BASIC hardware/ROM reference (Unravelled series)](https://os9projects.com/CD_Archive/TUTORIAL/COCO/UNRAVELLED/SuperExtendedBasic.pdf)

Project: [Enhanced DOS BASIC for CoCo 3](../readme.md). See also the [EDB v15 user manual](user_manual.md).

Contributions from other CoCo developers are welcome through the project repository. Changes to stored dimensions, byte order, header semantics or palette representation should be discussed explicitly rather than introduced silently under existing extensions.
