# File IDs and DAT paths

## What it is

The client uses numeric file IDs to find DAT files containing models, textures, text, and other game data.
Two index tables translate each ID into a volume, numbered folder, and numbered file.
An index is a lookup array: its entry position is the file ID.
Several IDs can point to the same DAT path; these tables hold paths, not the DAT contents.

## Layout

All integers are little-endian.
`FTABLE.DAT` and `VTABLE.DAT` sit in the installation root.
Additional pairs sit in `ROM2` through `ROM9`, named `FTABLE2.DAT` / `VTABLE2.DAT`, and so on.
Each FTABLE has 109,701 entries (219,402 bytes); each VTABLE has 109,701 entries (109,701 bytes).
Neither table has a header.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct FileTableEntry {
    uint16_t folderAndFile; // +0x00; entry i starts at file offset i * 2
};
struct VolumeTableEntry {
    uint8_t volume;         // +0x00; entry i starts at file offset i
};
struct CdFileTableEntry {
    uint16_t fileNumber;    // +0x00; entry i starts at file offset i * 2
};
struct NamedPathEntry {     // 8 bytes; entry i starts at file offset i * 8
    uint32_t pathOffset;    // +0x00; bytes from table start
    uint32_t storedWord;    // +0x04
};
#pragma pack(pop)
```

The client loads the root pair first, then considers additional pairs in ascending order from volume 2 through 13.
For a volume `n`, it replaces both arrays' entry `i` only when `VTABLEn[i] == n`.
An additional table's zero marker leaves the earlier entry intact.
If an added volume has no `FTABLEn.DAT`, the client skips that volume and still checks later volumes.
If its FTABLE is present, its VTABLE must supply as many bytes as the root VTABLE.
A missing VTABLE or a shorter read makes table loading fail.

The alternate named-path mode reads separate tables supplied by startup configuration.
Each entry is eight bytes: a 32-bit byte offset from the table start to a null-terminated path,
then a second 32-bit word. A zero offset means the entry has no path.
The client uses the first table with a nonzero offset for the requested ID.
The first offset in table zero gives the exclusive file-ID limit: `limit = (offset / 8) - 1`.
The client accepts file IDs from 0 through `limit - 1`.

## Fields

The values cover all 987,309 entries of each table kind across nine complete pairs.
After merging, 86,124 IDs point to 51,587 distinct existing DAT paths; 23,577 IDs have no file.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | folderAndFile | uint16_t | Folder in bits 7..15; file number in bits 0..6 | 48,850 distinct values, 0 to 49,631; integer steps. Assigned paths use folders 0 to 387 and file numbers 0 to 127 |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | volume | uint8_t | Volume selector; zero means no replacement in an added table, or no file in the merged table | 0 to 9 in the files; counts below |

| Value | Meaning | Records |
|---|---|---|
| 0 | No base file, or no replacement in an added table | 901,185 |
| 1 | Volume `ROM` | 82,890 |
| 2 | Volume `ROM2` | 681 |
| 3 | Volume `ROM3` | 796 |
| 4 | Volume `ROM4` | 666 |
| 5 | Volume `ROM5` | 266 |
| 6 | Volume `ROM6` | 84 |
| 7 | Volume `ROM7` | 66 |
| 8 | Volume `ROM8` | 67 |
| 9 | Volume `ROM9` | 608 |
| 10 | Volume `ROM10`; accepted when that table pair is present | 0 |
| 11 | Volume `ROM11`; accepted when that table pair is present | 0 |
| 12 | Volume `ROM12`; accepted when that table pair is present | 0 |
| 13 | Volume `ROM13`; accepted when that table pair is present | 0 |
| 14–255 | `ROMn` path number in a merged byte; no added-pair merge for these volumes | 0 |

The merged volume byte also permits 14 to 255 as `ROMn` path numbers; none occurs in the files. Added pairs are merged only for volumes 2 to 13.

### Alternate modes

These layouts describe what the client accepts. The installed tables above use FTABLE/VTABLE.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `fileNumber` | `uint16_t` | CD-ROM path number: folder is `fileNumber / 30`, file is `fileNumber % 30`. | The client accepts 0 to 65,535; integer steps; 0 selects `0/0.DAT`. |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `pathOffset` | `uint32_t` | Byte offset from the named table start to a null-terminated path. | The client accepts 0 for no path, or an offset inside the table; integer byte steps. |
| `+0x04` | `storedWord` | `uint32_t` | The second word has no established meaning. Path lookup and ID enumeration read only the first word. No alternate named-path table was found in the installed snapshot. | Unknown |

For normal installed-file mode, the path is `ROM/folder/file.DAT` for volume 1, and `ROMn/folder/file.DAT` otherwise.
The client also has a CD-ROM mode. It loads `CDTABLE.DAT` as little-endian 16-bit words,
then splits each word by division and remainder by 30, producing `\CDROM\quotient\remainder.DAT`.
That mode does not use VTABLE.

Assigned IDs after merging:

| Volume | IDs |
|---|---|
| 1 | 82,890 |
| 2 | 681 |
| 3 | 796 |
| 4 | 666 |
| 5 | 266 |
| 6 | 84 |
| 7 | 66 |
| 8 | 67 |
| 9 | 608 |

## Reading it

1. Read the root FTABLE as little-endian 16-bit words and VTABLE as bytes.
2. Visit additional pairs from volume 2 through 13 and merge matching volume markers.
3. Index both merged arrays by file ID; zero volume means no file.
4. Split the FTABLE word with `folder = word >> 7` and `file = word & 0x7F`.

Run this as `python lookup.py path/to/installation 100`; ID 100 resolves to `ROM/0/28.DAT` in the files.

```python
import struct
import sys
from pathlib import Path

root = Path(sys.argv[1])
file_id = int(sys.argv[2])
raw = (root / "FTABLE.DAT").read_bytes()
files = list(struct.unpack("<" + "H" * (len(raw) // 2), raw))
volumes = bytearray((root / "VTABLE.DAT").read_bytes())
if len(files) != len(volumes):
    raise ValueError("table lengths differ")
for n in range(2, 14):
    ft = root / f"ROM{n}/FTABLE{n}.DAT"
    if not ft.exists():
        continue
    raw = ft.read_bytes()
    extra_files = struct.unpack("<" + "H" * (len(raw) // 2), raw)
    extra_volumes = (root / f"ROM{n}/VTABLE{n}.DAT").read_bytes()
    if len(extra_files) != len(files) or len(extra_volumes) != len(volumes):
        raise ValueError("table lengths differ")
    for i, volume in enumerate(extra_volumes):
        if volume == n:
            files[i], volumes[i] = extra_files[i], n
if not 0 <= file_id < len(files):
    raise ValueError("file ID outside tables")
volume, word = volumes[file_id], files[file_id]
if volume == 0:
    print("No file")
else:
    directory = "ROM" if volume == 1 else f"ROM{volume}"
    print(f"{directory}/{word >> 7}/{word & 127}.DAT")
```

## Credits

xi-tinkerer's DAT path and ID-mapping code, Ashita's `dats.lua` FTABLE/VTABLE lookup, and atom0s's XiEvents per-zone path table gave the original shape of this page; the layout above was then measured on the retail install.

## Not known yet

The second word has no established meaning. Path lookup and ID enumeration read only the first word. No alternate named-path table was found in the installed snapshot.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x101C4AC0` | Loads the root tables and merges additional volume tables. |
| `0x101C4FC0` | Loads the CD-ROM file-number table from `CDTABLE.DAT`. |
| `0x101C5150` | Turns a file ID into an installed-file path, CD-ROM path, or named-table path. |
| `0x101C0940` | Resolves a file ID and reads a requested byte range. |
| `0x101C5A60` | Loads a named-path table and sets its file-ID limit. |
