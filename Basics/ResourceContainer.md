# Resource containers

<!-- xidats:generated:begin info -->
Most DATs are a chain of chunks that covers the file exactly. Each chunk starts with a 16-byte header:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | `name[4]` |
| 4 | 4 | `v` (u32 little endian) |
| 8 | 8 | chunk-specific |

- type = `v & 0x7F`
- length = `((v >> 7) & 0x7FFFF) * 16` bytes, including the 16-byte header

82489 files in the catalogue parse as such a chain.

Chunk types `0x00`, `0x01` occur in every one of these 82489 files (measured; meaning not yet confirmed).
<!-- xidats:generated:end info -->

## What it is

A resource container puts models, textures, motions, effects, and other resources in one DAT file.
The client loads its records into memory, then prepares their resource types in several passes.
A chunk is one record: a shared header followed by data whose layout depends on the chunk type.
[Groups](../Formats/Chunk_01.md) give related chunks a name and a tree boundary; [end records](../Formats/Chunk_00.md) close them.

## Layout

All integers are little-endian.
Each chunk starts with this 16-byte header; its encoded length includes the header and payload.
Chunks follow immediately after one another, each occupying a whole number of 16-byte units.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct ResourceChunkHeader {
    uint8_t tag[4];              // +0x00
    uint32_t typeAndLength;      // +0x04
    uint32_t parentCell;         // +0x08
    uint32_t nextResourceCell;   // +0x0C
};
#pragma pack(pop)
```

The packed word has these components:

| Bits | Meaning |
|---|---|
| 0..6 | Chunk type |
| 7..25 | Total length in 16-byte units |
| 26 | Generator clone flag |
| 27 | Registered-resource flag |
| 28..30 | Version value |
| 31 | Disable effect attachment updates |

For a group stream, each type `0x01` opens a nesting level and each type `0x00` closes one.
The client tree builder stops at the initial root's end record.
For a complete file inventory, follow chunk lengths to EOF instead.
`ROM/71/31.DAT` has a first root end at byte 154,208, another root, and a final unmatched end at byte 176,192.
`ROM/362/18.DAT` also contains several top-level groups and an extra unmatched end.
The client also accepts an individual non-group record and prepares that resource directly.

## Fields

Values cover 2,028,316 chunk headers in all 49,154 distinct resource-container DAT paths, including paths without a file ID.
Those paths serve 82,790 file IDs; counting aliases again would repeat the same file bytes.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | tag | uint8_t[4] | Four-byte resource identifier, compared by resource searches | 106,422 distinct values; exactly four bytes, no required terminator or padding; byte range 0 to 154. Many identifiers use ASCII, but treat the field as four opaque bytes |
| +0x04 | typeAndLength | uint32_t | Packed type, total length, version, and flags | 17,800 values from `0x00000080` to `0xF0000A85`; lengths 16 to 8,269,536 bytes, aligned to 16 bytes; type values below |
| +0x08 | parentCell | uint32_t | Initial parent handle cell; loading a child replaces it with its parent's handle cell | `0` (2,028,313 records), `0x00EC4F14` (1), `0x00EC527C` (2); not a file offset |
| +0x0C | nextResourceCell | uint32_t | Initial registry link; registration replaces it with the previous registry head | Four values; not a file offset |

### Chunk type

The client extracts `typeAndLength & 0x7F`, which accepts a seven-bit type number.
The files contain these types:

| Value | Meaning | Records |
|---|---|---|
| `0x00` | Group end | 97,963 |
| `0x01` | Resource group | 97,961 |
| `0x04` | [Chunk format](../Formats/Chunk_04.md) | 3 |
| `0x05` | [Chunk format](../Formats/Chunk_05.md) | 335,702 |
| `0x06` | [Chunk format](../Formats/Chunk_06.md) | 82,915 |
| `0x07` | [Chunk format](../Formats/Chunk_07.md) | 304,571 |
| `0x19` | [Chunk format](../Formats/Chunk_19.md) | 232,318 |
| `0x1B` | [Chunk format](../Formats/Chunk_1B.md) | 4 |
| `0x1C` | [Chunk format](../Formats/Chunk_1C.md) | 667 |
| `0x1F` | [Chunk format](../Formats/Chunk_1F.md) | 72,254 |
| `0x20` | [Chunk format](../Formats/Chunk_20.md) | 118,852 |
| `0x21` | [Chunk format](../Formats/Chunk_21.md) | 12,577 |
| `0x25` | [Chunk format](../Formats/Chunk_25.md) | 678 |
| `0x29` | [Chunk format](../Formats/Chunk_29.md) | 3,367 |
| `0x2A` | [Chunk format](../Formats/Chunk_2A.md) | 41,267 |
| `0x2B` | [Chunk format](../Formats/Chunk_2B.md) | 130,983 |
| `0x2E` | [Chunk format](../Formats/Chunk_2E.md) | 72,370 |
| `0x2F` | [Chunk format](../Formats/Chunk_2F.md) | 11,979 |
| `0x30` | [Chunk format](../Formats/Chunk_30.md) | 2,609 |
| `0x31` | [Chunk format](../Formats/Chunk_31.md) | 1,667 |
| `0x36` | [Chunk format](../Formats/Chunk_36.md) | 476 |
| `0x3D` | [Chunk format](../Formats/Chunk_3D.md) | 374,382 |
| `0x3E` | [Chunk format](../Formats/Chunk_3E.md) | 776 |
| `0x45` | [Chunk format](../Formats/Chunk_45.md) | 20,102 |
| `0x49` | [Chunk format](../Formats/Chunk_49.md) | 2 |
| `0x4A` | [Chunk format](../Formats/Chunk_4A.md) | 246 |
| `0x4D` | [Chunk format](../Formats/Chunk_4D.md) | 14 |
| `0x4F` | [Chunk format](../Formats/Chunk_4F.md) | 14 |
| `0x51` | [Chunk format](../Formats/Chunk_51.md) | 2 |
| `0x53` | [Chunk format](../Formats/Chunk_53.md) | 2 |
| `0x54` | [Chunk format](../Formats/Chunk_54.md) | 4,857 |
| `0x59` | [Chunk format](../Formats/Chunk_59.md) | 1 |
| `0x5B` | [Chunk format](../Formats/Chunk_5B.md) | 1 |
| `0x5D` | [Chunk format](../Formats/Chunk_5D.md) | 6,666 |
| `0x5E` | [Chunk format](../Formats/Chunk_5E.md) | 68 |

### Version and flags

The version is `(typeAndLength >> 28) & 7`.
Its stored values are:

The meaning is not known. Values in the files, with the number of records: 0 (2,014,745), 1 (12,269), 2 (59), 3 (604), 4 (104), 5 (35), 6 (363), 7 (137).

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 26 | `0x04000000` | Generator clone; the client sets this on a copied effect generator | 0 |
| 27 | `0x08000000` | Registered resource; the client sets this while linking a resource into its registry | 0 |
| 31 | `0x80000000` | Disables effect attachment updates under this ancestor | 516 |

Bits 26..27 are never set in the files; both are used in loaded resources.
Bits 28..30 belong to the version value, rather than independent flags.

### nextResourceCell

| Value | Meaning | Records |
|---|---|---|
| `0x00000000` | No initial registry link | 2,028,313 |
| `0x00EB9974` | Unknown | 1 |
| `0x00EC52C8` | Unknown | 1 |
| `0x00EC6DC4` | Unknown | 1 |

A handle cell holds a pointer to a loaded resource, so links remain usable when resource storage moves.
The root's parent cell points to the root itself after tree construction.
The tag, type, and length survive the descriptor copy; the link fields become memory state.
Payload bytes are interpreted by their resource type, so the shared header does not imply a shared payload layout.

### Preparation order

The client prepares types `0x58`, `0x3D`, `0x20`, `0x5D`, `0x1B`, and `0x18` in its first pass.
The second pass selects `0x0A`, `0x2E`, `0x36`, `0x2A`, `0x29`, `0x2B`, `0x1F`, `0x21`, `0x25`, `0x39`, `0x31`, `0x30`, `0x13`, `0x49`, `0x44`, and `0x3E`.
The last pass prepares each remaining resource that has not already been prepared.
This makes textures available before resources that refer to them.

## Reading it

1. Read each 16-byte header.
2. Extract `type = word & 0x7F` and `bytes = ((word >> 7) & 0x7FFFF) * 16`.
3. Read the payload using the type's format page.
4. Advance by the total length, including the header.
5. Track group opens and closes separately if a tree is needed; continue to EOF for a full inventory.

Run this as `python read.py path/to/file.DAT`:

```python
import struct
import sys
from pathlib import Path

data = Path(sys.argv[1]).read_bytes()
offset = 0
while offset < len(data):
    if len(data) - offset < 16:
        raise ValueError("short chunk header")
    tag, word, parent, next_cell = struct.unpack_from("<4sIII", data, offset)
    kind = word & 0x7F
    size = ((word >> 7) & 0x7FFFF) * 16
    if size < 16 or offset + size > len(data):
        raise ValueError("invalid chunk length")
    print(f"{offset:08X} {tag!r} type={kind:02X} bytes={size}")
    offset += size
```

## Not known yet

- What do the version values mean for each resource type?
- Why do three stored headers retain nonzero parent and registry links?
- Why do two containers end with an extra unmatched group end?

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource class selected by the header type. |
| `0x10071EF0` | Copies the descriptor and payload into the resource object. |
| `0x10073520` | Builds a resource tree and records each group end. |
| `0x10073840` | Links streamed records and records each group end. |
| `0x10072120` | Registers resources and replaces the registry link and registered flag. |
| `0x100723B0` | Searches resources by type and tag. |
| `0x10073B50` | Selects resource types for each preparation pass. |
| `0x10047CE0` | Tests ancestor tags and bit 31 when setting up effect attachment behavior. |
| `0x100537C0` | Marks copied effect generators with bit 26. |

## Files

<!-- xidats:generated:begin files -->
Generated content goes here.
<!-- xidats:generated:end files -->
