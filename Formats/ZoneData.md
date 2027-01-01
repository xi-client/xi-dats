# Zone resource files

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 297 files under 301 file IDs, from 100 to 83936 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 1299696 to 15495456 bytes |
<!-- xidats:generated:end info -->

## What it is

A zone resource file supplies scenery models, their placements, terrain collision, textures, weather, and interaction regions. The zone map loads it when selecting a zone. It uses the ordinary [resource-container format](../Basics/ResourceContainer.md): a stream of typed chunks arranged into groups. The chunk header gives the size of one chunk, not the total size of its group’s descendants.

## Layout

Integers are little-endian; `float` means IEEE 754 binary32.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct ChunkHeader { // 16 bytes
    char name[4]; // +0x00
    uint32_t typeLengthFlags; // +0x04
    uint32_t parentSlot; // +0x08
    uint32_t nextSlot; // +0x0C
};
#pragma pack(pop)
```

Start at file offset zero. Each chunk has `ChunkHeader` followed by its type-specific payload. Advance by `((typeLengthFlags >> 7) & 0x7FFFF) * 16` bytes, including the header. Type 0x01 opens a group; type 0x00 closes a group. Type 0x00 chunks have no payload in these files. Type 0x01 chunks have a 16-byte payload; its definition is on the [group page](Chunk_01.md).

The client finishes the resource tree at the first root group’s closing marker. A byte-level walk can continue through the remaining chunks to the file end.

## Fields

The numbers cover all 531,342 chunks in 296 physical zone DATs, represented by 301 file IDs. All walks reach the exact file end. File-ID aliases of a physical path count once. File byte sizes: 1342112 to 15495456 bytes.

### ChunkHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `name` | `char[4]` | Resource identifier; group names select directories and payload names identify resources. | ASCII; 56,525 distinct; byte range 0 to 127; 4 bytes; spaces and NUL bytes remain significant. |
| 0x04 | `typeLengthFlags` | `uint32_t` | Packed type, complete chunk length, and resource flags; bit layout below. The [shared type list](../Basics/ResourceContainer.md#chunk-type) also gives types accepted outside zone files. | 128 to 2147487109; decoded chunk byte lengths: 16 to 8269536; multiples of 16. |
| 0x08 | `parentSlot` | `uint32_t` | Runtime parent-handle slot. | Always 0 on disk. |
| 0x0C | `nextSlot` | `uint32_t` | Runtime registry-link slot. | Always 0 on disk. |

### typeLengthFlags

| Bits | Mask | Meaning | Values |
|---|---|---|---|
| 0..6 | 0x0000007F | Resource type. | Types and counts below. |
| 7..25 | 0x03FFFF80 | Whole-chunk length in 16-byte units. | Multiply by 16; includes the 16-byte header. |
| 26..31 | 0xFC000000 | Resource flags. | Bit flags: each number is the sum of the masks of the bits that are on. See resource flag bits below. |

| Bit | Mask | Meaning | Chunks set |
|---|---|---|---|
| 26 | 0x04000000 | Runtime generator-clone marker. | 0 |
| 27 | 0x08000000 | Runtime registration latch. | 0 |
| 31 | 0x80000000 | Disable ordinary generator attachment updates beneath this ancestor. | 183 |

Bits 28..30 form a three-bit descriptor version, mask `0x70000000`. The files use 0 in 521,828 chunks and 1 in 9,514 chunks; bits 29..30 are never set. The version meanings are Unknown.

| Version | Meaning | Chunks |
|---|---|---|
| 0 | Unknown | 521,828 |
| 1 | Unknown | 9,514 |
| 2–7 | Unknown | 0 |

For example, `0x80000101` means a type-1 group with 32 total bytes, version 0, and flag 31 set.

| Type | Contents | Chunks | Files |
|---|---|---|---|
| 0x00 | [Group end](Chunk_00.md) | 14768 | 296 |
| 0x01 | [Group](Chunk_01.md) | 14767 | 296 |
| 0x05 | [Effect generators and particle operations](Chunk_05.md) | 128886 | 296 |
| 0x06 | [Camera keys and paths](Chunk_06.md) | 86 | 31 |
| 0x07 | [Effect timelines and commands](Chunk_07.md) | 18622 | 243 |
| 0x19 | [Scalar keyframe curves](Chunk_19.md) | 31704 | 295 |
| 0x1C | [Zone layout and terrain collision](Chunk_1C.md) | 312 | 296 |
| 0x1F | [Effect geometry](Chunk_1F.md) | 2863 | 153 |
| 0x20 | [Textures](Chunk_20.md) | 14359 | 296 |
| 0x21 | [Textured effect animation](Chunk_21.md) | 2253 | 252 |
| 0x25 | [Morph-target mesh](Chunk_25.md) | 334 | 107 |
| 0x2E | [Zone models](Chunk_2E.md) | 55430 | 296 |
| 0x2F | [Weather and lighting](Chunk_2F.md) | 9514 | 296 |
| 0x36 | [Interaction regions and box collision](Chunk_36.md) | 452 | 254 |
| 0x3D | [Sound effect references](Chunk_3D.md) | 236319 | 295 |
| 0x3E | [Vector control points](Chunk_3E.md) | 431 | 75 |
| 0x4A | [Ambient sound paths](Chunk_4A.md) | 242 | 123 |

### Zone selection

For a zone ID below 600, the requested DAT file ID is `zoneId + 100`. For a zone ID at least 600, it is `zoneId + 0x144F7`. The zone task also loads shadow textures from file ID 7052. With zone shaders enabled, it loads an additional resource: `zoneId + 39831` below 600, or `zoneId + 83991` from 600 onward. The four-byte group name `weat` identifies weather directories. A room’s first type-0x2F child is its default environment. A type-0x1C chunk named `fune` skips ordinary layout preparation.

## Reading it

1. Read a complete DAT as a byte buffer; there is no extra zone-file prefix.

2. Maintain group nesting with types 0x01 and 0x00. The sample stops at the first root group’s end, as the client does.

3. Parse each payload with its type page.

Save the sample as `reader.py` and run `python reader.py path/to/file.DAT`.

```python
import pathlib
import struct
import sys

def chunks(data):
    at = 0
    while at < len(data):
        if at + 16 > len(data):
            raise ValueError("short header")
        word = struct.unpack_from("<I", data, at + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        if size < 16 or at + size > len(data):
            raise ValueError("bad chunk size")
        yield data[at:at+4], word & 127, memoryview(data)[at+16:at+size]
        at += size

data = pathlib.Path(sys.argv[1]).read_bytes()
depth = 0
for name, kind, payload in chunks(data):
    if kind == 0:
        depth -= 1
        if depth < 0:
            raise ValueError("group nesting")
    print(depth, name, hex(kind), len(payload))
    if kind == 1:
        depth += 1
    if depth == 0 and kind == 0:
        break
if depth:
    raise ValueError("unclosed group")
```

## Not known yet

- Purpose of the shared descriptor version values; payload-specific gaps are listed on their individual pages.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x1017A4B0` | Selects the zone DAT ID and requests its resource tree. |
| `0x100730C0` | Reuses a cached tree or requests the DAT file. |
| `0x100732A0` | Reads the requested DAT and passes its bytes to the stream reader. |
| `0x10073520` | Walks chunk lengths and builds the group hierarchy. |
| `0x10071360` | Dispatches each chunk by its seven-bit type. |
| `0x10071EF0` | Copies serialized descriptors into resource storage. |
| `0x10072120` | Registers a runtime resource and sets its registration latch. |
| `0x10047CE0` | Stops ordinary generator attachment updates under an ancestor with header bit 31 set. |
| `0x100537C0` | Marks cloned generators with header bit 26. |
| `0x10178670` | Prepares zone scenery placements and terrain collision. |
| `0x10178590` | Prepares a zone model. |
| `0x101786F0` | Prepares interaction regions and box collision. |
| `0x1018CD60` | Selects the room’s default weather record. |
| `0x1018BE60` | Selects the named weather directory and its effects. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 100–355 (256 files) | `ROM/0/28.DAT` to `ROM/258/113.DAT` | 1299696 to 15495456 |
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
<!-- xidats:generated:end files -->
