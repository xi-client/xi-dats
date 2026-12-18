# `ZoneData`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `301` files, ids `100..83936` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 299 / never-used 0 / unknown 2 / seen-unexplained 0` |
| **Readers** | `0x10178DF0`<br>`0x10072FD0`<br>`0x10073430`<br>`0x10071270`<br>`0x10072030` |
<!-- xidats:generated:end info -->

## Description

These files are resource containers used by the zone map. During zone-map setup,
`0x10178DF0` requests a resource using the zone ID: it uses `zoneId + 100` below
600, and `zoneId + 0x144F7` from 600 onward. The resulting DAT resource is
looked up or loaded by `0x10072FD0`; its file bytes are passed to
`0x10073430`, which walks the descriptors and sends each descriptor to
`0x10071270` for type dispatch.

Each descriptor begins with a 16-byte header. Its packed word at offset `4`
holds the low-seven-bit resource type and a length in 16-byte units. The length
counts the complete chunk, including its header. Payload structure depends on
the type; see [ResourceContainer](../Basics/ResourceContainer.md) for the
chunk-page index and the individual pages for payload details. The catalogue
marks none of these files as seen loaded; that does not show they are never
loaded.

ffximain's zone and environment notes add what the client does with a zone
file once it is loaded:

- The zone-map task has a fixed common resource, file `7052`
  (`ROM/27/81.DAT`, file ID `0x1B8C`). The zone load stores it in the task,
  and the zone reset releases it, so it is loaded with every zone.
- After the zone file is parsed, the client rebuilds the zone's animated path
  from the chunk tagged `c000`. Layers of type 3 ride that path; see
  [Chunk_1C](Chunk_1C.md#layertypeminusone).
- The first type-`0x2F` child of the zone's room is the zone's default
  environment record; a `weat` group holds one child per weather key with its
  own time-of-day keyframes. See [Chunk_2F](Chunk_2F.md#description).

Across all 301 files in this group, a walk from offset zero using the packed
length reaches the end of each file. The following counts are files containing
each type; a file may contain several types.

| Type | Files | Payload page |
|---|---:|---|
| `0x00` | 301 | [Chunk_00](Chunk_00.md) |
| `0x01` | 301 | [Chunk_01](Chunk_01.md) |
| `0x05` | 301 | [Chunk_05](Chunk_05.md) |
| `0x06` | 31 | [Chunk_06](Chunk_06.md) |
| `0x07` | 246 | [Chunk_07](Chunk_07.md) |
| `0x19` | 300 | [Chunk_19](Chunk_19.md) |
| `0x1C` | 301 | [Chunk_1C](Chunk_1C.md) |
| `0x1F` | 156 | [Chunk_1F](Chunk_1F.md) |
| `0x20` | 301 | [Chunk_20](Chunk_20.md) |
| `0x21` | 255 | [Chunk_21](Chunk_21.md) |
| `0x25` | 107 | [Chunk_25](Chunk_25.md) |
| `0x2E` | 301 | [Chunk_2E](Chunk_2E.md) |
| `0x2F` | 301 | [Chunk_2F](Chunk_2F.md) |
| `0x36` | 257 | [Chunk_36](Chunk_36.md) |
| `0x3D` | 300 | [Chunk_3D](Chunk_3D.md) |
| `0x3E` | 75 | [Chunk_3E](Chunk_3E.md) |
| `0x4A` | 123 | [Chunk_4A](Chunk_4A.md) |

## Layout

All header integers are little endian. The structure below is the first chunk
header in a file; subsequent chunk headers occur after the preceding chunk's
encoded length.

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `16` |

```cpp
#pragma pack(push, 1)
struct ZoneDataChunkHeader {
    char tag[4];                   // +0x00 four bytes carried with the chunk
    uint32_t typeAndLength;        // +0x04 type bits and complete chunk length
    uint8_t headerExtension[8];   // +0x08 bytes passed with the descriptor
};
#pragma pack(pop)
```

## Fields

### tag

Four bytes at the start of each chunk. The container path in `0x10073430` and
`0x10071270` selects the handler from `typeAndLength`, not these bytes. The tag
is carried as part of the descriptor passed to that handler; any type-specific
interpretation depends on the chunk type and is unverified here. In the
first header of the 301 files, the census finds 127 distinct tags; the most
common are `d_at` (10), `d_ct` (9) and `d_zv` (9). The type dispatch at
`0x10071270` branches on `typeAndLength`, not on `tag`.

### typeAndLength

A little-endian 32-bit word at chunk offset `0x04`. `0x10073430` advances from
one descriptor to the next using `((word >> 7) & 0x7FFFF) * 16` bytes, and
`0x10071270` selects the resource handler using `word & 0x7F`. The length is
the whole chunk, including this 16-byte header; the payload therefore has
`chunkBytes - 16` bytes. `0x10072030` also checks bit 27 in a resource node's
word before registering it and sets that bit after registration. The role of
the other high bits in this file header is unverified. In the first header of
each of the 301 files, the word is `0x101`: type `1`, two length units, or 32
bytes for the complete chunk and 16 bytes for its payload.

### headerExtension

The eight bytes at offsets `0x08..0x0F`. `0x10071270` passes the descriptor to
the selected type handler, but a type-independent meaning for these bytes is
unverified. `0x10073430` has reads at displacement `+0x08` after it has
created the root resource object; those accesses are to that object, not to the
on-disk header. In the first header of all 301 files, these eight bytes are
zero.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`301` of `301` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ZoneDataChunkHeader` | once at file offset 0 | 301 | 301 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `tag` | `char[4]` | +0x00 | widely variable | 127 distinct; element values 95 (0x5F) .. 122 (0x7A); most common `"d_at"` ×10, `"d_ct"` ×9, `"d_zv"` ×9 |
| `typeAndLength` | `uint32_t` | +0x04 | constant | `257 (0x101)` |
| `headerExtension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `tag` | `ZoneDataChunkHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ZoneDataChunkHeader` | `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `headerExtension` | `ZoneDataChunkHeader` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |

Readers decoded: `0x10071270`, `0x10072030`, `0x10072FD0`, `0x10073430`, `0x10178DF0`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

There is no additional file-level prefix to remove. Starting at offset zero,
read the 16-byte header, derive the complete chunk length from its packed word,
and advance by that many bytes. Dispatch the payload by the low seven type bits;
type-specific decoding is covered by the corresponding chunk page. The retail
dispatcher uses the same type and length fields. This C routine shows the
container walk for a byte buffer read from one of these DAT files. It checks
the buffer's bounds, and its arithmetic and dispatch fields follow the client's
reader.

```c
#include <stddef.h>
#include <stdint.h>

static uint32_t readU32LE(const uint8_t *p) {
    return (uint32_t)p[0] | ((uint32_t)p[1] << 8) |
           ((uint32_t)p[2] << 16) | ((uint32_t)p[3] << 24);
}

static int walkZoneData(const uint8_t *data, size_t size) {
    size_t offset = 0;
    while (offset < size) {
        if (size - offset < 16) return 0;
        uint32_t packed = readU32LE(data + offset + 4);
        size_t chunkBytes = (size_t)((packed >> 7) & 0x7FFFF) * 16;
        if (chunkBytes < 16 || chunkBytes > size - offset) return 0;

        uint8_t type = (uint8_t)(packed & 0x7F);
        const uint8_t *payload = data + offset + 16;
        size_t payloadBytes = chunkBytes - 16;
        /* Decode payload using the format selected by type. */
        (void)type;
        (void)payload;
        (void)payloadBytes;
        offset += chunkBytes;
    }
    return offset == size;
}
```
## Readers

<!-- xidats:generated:begin readers -->
- `0x10178DF0`
- `0x10072FD0`
- `0x10073430`
- `0x10071270`
- `0x10072030`
<!-- xidats:generated:end readers -->
- `0x10178DF0` requests the zone resource ID derived from the zone ID.
- `0x10072FD0` reuses a cached DAT resource or reads its file and passes the
  data buffer to `0x10073430`.
- `0x10073430` builds the resource tree by stepping through descriptor lengths
  and dispatching each descriptor.
- `0x10071270` decodes type and length from the packed word and invokes the
  handler selected for that resource type.
- `0x10072030` checks and sets bit 27 in the resource node's type-and-length
  word to track registry insertion.

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/world.md` (the common resource and the `c000` path) and `docs/systems/environment.md` (the default environment record and the `weat` group).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 100 | `ROM/0/28.DAT` | 9789456 | mapped |
| 101 | `ROM3/0/0.DAT` | 6384496 | mapped |
| 102 | `ROM3/0/1.DAT` | 11350576 | mapped |
| 103 | `ROM3/0/2.DAT` | 8606624 | mapped |
| 104 | `ROM3/0/3.DAT` | 11620496 | mapped |
| 105 | `ROM3/0/4.DAT` | 12421904 | mapped |
| 106 | `ROM3/0/5.DAT` | 7482976 | mapped |
| 107 | `ROM3/0/6.DAT` | 14650688 | mapped |
| 108 | `ROM3/0/7.DAT` | 8681120 | mapped |
| 109 | `ROM3/0/8.DAT` | 8620784 | mapped |
| 110 | `ROM3/0/9.DAT` | 4369456 | mapped |
| 111 | `ROM3/0/10.DAT` | 10980896 | mapped |
| 112 | `ROM3/0/11.DAT` | 11400768 | mapped |
| 113 | `ROM3/0/12.DAT` | 5489424 | mapped |
| 114 | `ROM3/0/13.DAT` | 3643104 | mapped |
| 115 | `ROM/240/106.DAT` | 11248032 | mapped |
| 116 | `ROM3/0/15.DAT` | 10567280 | mapped |
| 117 | `ROM3/0/16.DAT` | 4804512 | mapped |
| 118 | `ROM3/0/17.DAT` | 10787632 | mapped |
| 119 | `ROM3/0/18.DAT` | 4812352 | mapped |
| 120 | `ROM3/0/19.DAT` | 10262368 | mapped |
| 121 | `ROM3/0/20.DAT` | 4812960 | mapped |
| 122 | `ROM3/0/21.DAT` | 10447824 | mapped |
| 123 | `ROM3/0/22.DAT` | 4974928 | mapped |
| 124 | `ROM3/0/23.DAT` | 12561088 | mapped |
| 125 | `ROM3/0/24.DAT` | 13564048 | mapped |
| 126 | `ROM3/0/25.DAT` | 6785072 | mapped |
| 127 | `ROM3/0/26.DAT` | 7500608 | mapped |
| 128 | `ROM3/0/27.DAT` | 7619872 | mapped |
| 129 | `ROM3/0/28.DAT` | 12924064 | mapped |
| 130 | `ROM3/0/29.DAT` | 13765248 | mapped |
| 131 | `ROM3/0/30.DAT` | 7358208 | mapped |
| 132 | `ROM3/0/31.DAT` | 10898864 | mapped |
| 133 | `ROM3/0/32.DAT` | 11566528 | mapped |
| 134 | `ROM3/0/33.DAT` | 8537664 | mapped |
| 135 | `ROM3/0/34.DAT` | 11392896 | mapped |
| 136 | `ROM3/0/35.DAT` | 5577936 | mapped |
| 137 | `ROM3/3/82.DAT` | 6646656 | mapped |
| 138 | `ROM3/5/1.DAT` | 14180448 | mapped |
| 139 | `ROM3/5/2.DAT` | 10311280 | mapped |
| 140 | `ROM3/5/3.DAT` | 10347104 | mapped |
| 141 | `ROM3/5/4.DAT` | 11162240 | mapped |
| 142 | `ROM3/5/5.DAT` | 5613248 | mapped |
| 143 | `ROM3/5/6.DAT` | 10248176 | mapped |
| 144 | `ROM3/5/7.DAT` | 7624048 | mapped |
| 145 | `ROM/240/107.DAT` | 7901584 | mapped |
| 146 | `ROM4/0/0.DAT` | 7400752 | mapped |
| 147 | `ROM4/0/1.DAT` | 7350544 | mapped |
| 148 | `ROM4/0/2.DAT` | 10603376 | mapped |
| 149 | `ROM/0/40.DAT` | 1299696 | mapped |

251 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
