# Command help index and text

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 4 files under 4 file IDs, from 33188 to 33191 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 1020 to 24814 bytes |
<!-- xidats:generated:end info -->

## What it is

These paired files hold command identifiers and their help text.
The descriptions explain chat commands and show usage lines.
The client reads command-help text from [DMsg tables](DMsg.md).

## Layout

An index is an array of six-byte little-endian entries.
The paired file is a sequence of variable-length, NUL-terminated help records.
NUL means a zero byte marking the end of a string.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct CommandHelpEntry {
    uint16_t commandId; // +0x00
    uint16_t offset;    // +0x02; paired-text-file relative
    uint16_t length;    // +0x04; includes final NUL
};
#pragma pack(pop)
// Variable-length notation for the paired text record:
struct HelpRecord {
    char text[length - 1]; // +0x00
    uint8_t terminator;    // +(length - 1)
};
```

The index has no header. Stop its entries at the first all-zero slot and preserve the remaining zero slots.
Text records follow index order without gaps, overlaps, or trailing bytes.

## Fields

The values cover both index/text pairs: 340 index slots and 266 help records.

### CommandHelpEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `commandId` | `uint16_t` | Command identifier associated with the paired usage text; zero in padding slots. | 0 to 315 ID units; multiples of 1. |
| 0x02 | `offset` | `uint16_t` | Byte offset from the start of the paired text file. | 0 to 24728 bytes; multiples of 1. |
| 0x04 | `length` | `uint16_t` | Complete record length, including final NUL. | 0 to 460 bytes; multiples of 1. |

Each index is 1,020 bytes: 133 populated entries, then 37 all-zero slots.
The two indexes contain the same identifier sequence.
Going by the values, ID 1 describes `/say`, ID 138 describes `/?`, and ID 293 describes `/ver`.
These are command identifiers rather than text-record indices: the first record has ID 138.
A zero offset means the start of the text file; zero length occurs only in unused index slots.
Identifiers 61, 80, 100, 102, and 119 each occur twice in each index.
Each first offset is zero; later offsets equal the previous offset plus length.
The final populated entry ends exactly at the paired text file’s end.

### HelpRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `text` | `char[]` | Help text with line controls. | Shift-JIS; 18 to 459 bytes; 265 distinct values. NUL-terminated; no padding. |
| variable | `terminator` | `uint8_t` | End of this help record. | 0 in all 266 records. |

Every record starts with byte `0x07`, and each additional line starts with another `0x07`.
This byte is a line-break control, not a file header.
14 values: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 lines per record; multiples of 1.
The records contain command usage and explanations for commands such as `/?`, `/servmes`, and `/ver`.

The active command-help path reads the localized DMsg selector 36.
That selector points to files 55567, 55687, 55807, and 56227 for Japanese, English, German, and French.
Those files use [DMsg](DMsg.md); they do not use this paired layout.

## Reading it

1. Read the index in six-byte slots.
2. Use each populated slot to slice `length` bytes at `offset` in the text file.
3. Split the text on `0x07` and drop the final NUL for display.
4. Preserve duplicate identifiers and index order.

Pass the index path, then its paired text path, to this sample.

```python
import struct
import sys

def read_help(index_path, text_path):
    index = open(index_path, 'rb').read()
    text = open(text_path, 'rb').read()
    assert len(index) % 6 == 0
    end = 0
    padding = False
    for ident, offset, length in struct.iter_unpack('<HHH', index):
        if not (ident or offset or length):
            padding = True
            continue
        assert not padding and offset == end
        raw = text[offset:offset + length]
        assert len(raw) == length and raw[0] == 7 and raw[-1] == 0
        end += length
        yield ident, [x.decode('shift_jis') for x in raw[1:-1].split(b'\x07')]
    assert end == len(text)

if __name__ == '__main__':
    for row in read_help(sys.argv[1], sys.argv[2]):
        print(row)
```

## Not known yet

- Client loader, load timing, and direct consumers of files 33188–33191.
Duplicate IDs are command aliases: /supportdesk and /helpdesk; /mailbox and /deliverybox; /nod and /yes; /farewell and /goodbye; /disgusted and /upset.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x1011E730` | Interprets byte 0x07 as the line-break glyph in encoded text. |
| `0x1011E400` | Decodes one-byte and two-byte text characters. |
| `0x1025D550` | Recognizes line-break controls. |
| `0x100A3330` | Splits chat text at line-break controls. |
| `0x10080090` | Handles chat help requests using the DMsg path. |
| `0x10080300` | Reads command-help rows from localized DMsg selector 36. |

## Files

| File ID | DAT path | Contents | Language |
|---|---|---|---|
| 33188 | `ROM/76/26.DAT` | Index for 33189 | Japanese |
| 33189 | `ROM/76/27.DAT` | Command usage and explanations | Japanese |
| 33190 | `ROM/119/64.DAT` | Index for 33191 | English |
| 33191 | `ROM/119/65.DAT` | Command usage and explanations | English |

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 33188 | `ROM/76/26.DAT` | 1020 |
| 33189 | `ROM/76/27.DAT` | 19075 |
| 33190 | `ROM/119/64.DAT` | 1020 |
| 33191 | `ROM/119/65.DAT` | 24814 |
<!-- xidats:generated:end files -->
