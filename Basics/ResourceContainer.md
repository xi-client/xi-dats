# Resource containers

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

The client extracts `typeAndLength & 0x7F`, which accepts type numbers 0 to 127.
Types without a dedicated class keep a generic byte payload; their users choose its interpretation by type and tag.
The files contain the types below. The client also creates the two absent dedicated types listed with zero records:

| Value | Meaning | Records |
|---|---|---|
| `0x00` | Group end | 97,963 |
| `0x01` | Resource group | 97,961 |
| `0x04` | [Augment, Monstrosity, and skill tables](../Formats/Chunk_04.md) | 3 |
| `0x05` | [Effect generators and particle operations](../Formats/Chunk_05.md) | 335,702 |
| `0x06` | [Camera keys and paths](../Formats/Chunk_06.md) | 82,915 |
| `0x07` | [Effect timelines and commands](../Formats/Chunk_07.md) | 304,571 |
| `0x19` | [Scalar keyframe curves](../Formats/Chunk_19.md) | 232,318 |
| `0x1B` | [Bitmap images](../Formats/Chunk_1B.md) | 4 |
| `0x1C` | [Zone layout and terrain collision](../Formats/Chunk_1C.md) | 667 |
| `0x1F` | [Effect geometry](../Formats/Chunk_1F.md) | 72,254 |
| `0x20` | [Textures](../Formats/Chunk_20.md) | 118,852 |
| `0x21` | [Textured effect animation](../Formats/Chunk_21.md) | 12,577 |
| `0x25` | [Morph-target mesh](../Formats/Chunk_25.md) | 678 |
| `0x29` | [Skeleton and model points](../Formats/Chunk_29.md) | 3,367 |
| `0x2A` | [Skinned mesh](../Formats/Chunk_2A.md) | 41,267 |
| `0x2B` | [Skeletal motion](../Formats/Chunk_2B.md) | 130,983 |
| `0x2E` | [Zone scenery models](../Formats/Chunk_2E.md) | 72,370 |
| `0x2F` | [Weather and lighting](../Formats/Chunk_2F.md) | 11,979 |
| `0x30` | [Menu forms](../Formats/Chunk_30.md) | 2,609 |
| `0x31` | [Image sets](../Formats/Chunk_31.md) | 1,667 |
| `0x36` | [Zone boxes and interaction regions](../Formats/Chunk_36.md) | 476 |
| `0x3D` | [Sound effect references](../Formats/Chunk_3D.md) | 374,382 |
| `0x3E` | [Vector control points](../Formats/Chunk_3E.md) | 776 |
| `0x45` | [Character appearance attributes](../Formats/Chunk_45.md) | 20,102 |
| `0x49` | [Spell records](../Formats/Chunk_49.md) | 2 |
| `0x4A` | [Ambient sound paths](../Formats/Chunk_4A.md) | 246 |
| `0x4D` | [Quest text](../Formats/Chunk_4D.md) | 14 |
| `0x4F` | [Mission text](../Formats/Chunk_4F.md) | 14 |
| `0x51` | [Event-item menu strings](../Formats/Chunk_51.md) | 2 |
| `0x53` | [Ability parameters and names](../Formats/Chunk_53.md) | 2 |
| `0x54` | [Afterimage edge motion](../Formats/Chunk_54.md) | 4,857 |
| `0x59` | [Furniture properties](../Formats/Chunk_59.md) | 1 |
| `0x5B` | [Plant model table](../Formats/Chunk_5B.md) | 1 |
| `0x5D` | [Height maps](../Formats/Chunk_5D.md) | 6,666 |
| `0x5E` | [Radial actor blur](../Formats/Chunk_5E.md) | 68 |
| `0x58` | Sound resource; same playback class as type 0x3D | 0 |
| `0x5F` | Menu-help resource; preparation and disposal call menu-manager handlers that immediately return. | 0 |
| 0x02–0x03, 0x08–0x18, 0x1A, 0x1D–0x1E, 0x22–0x24, 0x26–0x28, 0x2C–0x2D, 0x32–0x35, 0x37–0x3C, 0x3F–0x44, 0x46–0x48, 0x4B–0x4C, 0x4E, 0x50, 0x52, 0x55–0x57, 0x5A, 0x5C, 0x60–0x7F | Generic byte payload; no dedicated resource class | 0 |

### Version and flags

The version is `(typeAndLength >> 28) & 7`.
Its stored values are:

| Value | Meaning | Records |
|---|---|---|
| 0 | PS2 YmResourceHeader names this ver_num: resource version 0. | 2,014,745 |
| 1 | PS2 YmResourceHeader names this ver_num: resource version 1. | 12,269 |
| 2 | PS2 YmResourceHeader names this ver_num: resource version 2. | 59 |
| 3 | PS2 YmResourceHeader names this ver_num: resource version 3. | 604 |
| 4 | PS2 YmResourceHeader names this ver_num: resource version 4. | 104 |
| 5 | PS2 YmResourceHeader names this ver_num: resource version 5. | 35 |
| 6 | PS2 YmResourceHeader names this ver_num: resource version 6. | 363 |
| 7 | PS2 YmResourceHeader names this ver_num: resource version 7. | 137 |

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 26 | `0x04000000` | Generator clone; the client sets this on a copied effect generator | 0 |
| 27 | `0x08000000` | Registered resource; the client sets this while linking a resource into its registry | 0 |
| 31 | `0x80000000` | Disables effect attachment updates under this ancestor | 516 |

Bits 26..27 are never set in the files; both are used in loaded resources.
These are bit flags: each number is the sum of the masks of the bits that are on.
For example, the group word `0x80000101` combines type `0x01`, two 16-byte units (`0x00000100`), version 0, and flag `0x80000000`.
Bits 28..30 belong to the version value, rather than independent flags.

### nextResourceCell

| Value | Meaning | Records |
|---|---|---|
| `0x00000000` | No initial registry link | 2,028,313 |
| `0x00EB9974` | Initial registry handle-cell value; resource registration replaces it with a new link. | 1 |
| `0x00EC52C8` | Initial registry handle-cell value; resource registration replaces it with a new link. | 1 |
| `0x00EC6DC4` | Initial registry handle-cell value; resource registration replaces it with a new link. | 1 |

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

PS2 YmResourceHeader calls bits 28..30 ver_num, the resource version number. These are numbered revisions, not names for eight resource classes. A version number alone does not describe the payload.
Going by the values, three headers retain old memory links. They occur in two bitmap test containers. Loading installs new parent and registry links; the saved numbers are not DAT offsets.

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
