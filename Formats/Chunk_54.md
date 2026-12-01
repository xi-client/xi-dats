# `Chunk_54`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1526` files, ids `2089..97285` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1526 / seen-unexplained 0` |
| **Readers** | `0x10071270`<br>`0x10071E00`<br>`0x10071A20`<br>`0x1001CFA0`<br>`0x1001BC80`<br>`0x1001D000`<br>`0x1001D050`<br>`0x1001CFE0` |
<!-- xidats:generated:end info -->

## Description

These files contain resource chunks of type `0x54`. The September client has an explicit route for this type: while loading a resource container it selects a type-specific resource object and copies the chunk into it. In that object's copy of the payload, the 32-byte prefix holds two dwords used as payload-relative offsets, a state byte that records whether the client has already converted those offsets to absolute pointers, and a byte that the client tests as a version. The catalogue lists 1,526 files containing this type. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The gameplay feature that produces these files is unverified. The consumer at `0x1001BC80` uses the two offset tables to obtain pairs of scaled three-component positions.

## Layout

Each chunk begins with a 16-byte header. The little-endian word at `+4` stores the type in bits `0..6` and the chunk length in 16-byte units in bits `7..25`; the length includes the header. The type `0x54` payload begins at `+16`. Its known prefix is 32 bytes: an index bound, a time divisor, two unverified bytes, three scale floats, a time addend, three more unverified bytes, two payload-relative offsets, the state byte for those offsets, two unverified bytes, and a version byte. The tail contains two tables of eight-byte entries; the first three signed 16-bit values of each entry encode a scaled position.

The client copies the header and payload as a single block. In the layout below, `header-size` is the type `0x54` payload prefix, after the enclosing 16-byte header, and `record-size` is the eight-byte table entry. The census finds that `payloadOffsetB` splits the tail into two halves of equal length in every chunk. The decoders read no table length, so the table boundaries rest on that census relation.

| Layout parameter | Bytes / field |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `32` |
| **record-size** | `8` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    uint8_t chunkTag[4];         // +0x00
    uint32_t typeAndLength;      // +0x04
    uint8_t headerTail[8];       // +0x08
};
struct Type54PayloadPrefix {
    uint8_t indexBound;          // +0x00
    uint8_t timeDivisor;         // +0x01
    uint8_t unknown02[2];        // +0x02
    float positionScaleX;        // +0x04
    float positionScaleY;        // +0x08
    float positionScaleZ;        // +0x0C
    uint8_t timeAddend;          // +0x10
    uint8_t unknown11[3];        // +0x11
    uint32_t payloadOffsetA;     // +0x14
    uint32_t payloadOffsetB;     // +0x18
    uint8_t offsetsRebased;      // +0x1C
    uint8_t unknown1D[2];        // +0x1D
    uint8_t versionByte;         // +0x1F
};
struct PositionTableEntry {
    int16_t positionX;           // +0x00
    int16_t positionY;           // +0x02
    int16_t positionZ;           // +0x04
    uint8_t unknown06[2];        // +0x06
};
#pragma pack(pop)
```

## Fields

The census covers 5,054 chunks in all 1,526 files. Values below describe those files.

### chunkTag

Four raw bytes at chunk offset `+0`. `0x10071E00` copies them with the entire chunk; `0x10071270` selects the type from the separate word at `+4`. The census finds 114 distinct sequences, with byte values 48..122. Their meaning is unverified.

### typeAndLength

Little-endian 32-bit word at chunk offset `+4`. `0x10071270` masks bits `0..6` to select type `0x54` and uses bits `7..25` for allocation size. `0x10071E00` uses those length bits, multiplied by 16, as the byte count for the copy. The census finds 46 distinct raw values from `980` to `12116`, corresponding to chunk lengths of 112..1504 bytes.

### headerTail

Eight bytes at chunk offset `+8`, all zero in the census. `0x10071E00` copies these bytes with the chunk; their meaning is unverified.

### indexBound

Byte at payload offset `+0x00`. `0x1001BC80` reads it as the exclusive limit of the owner's index: it leaves the advance path when the index is not below this byte, both before the advance and after each step. `0x10071E00` copies it with the chunk. The census finds 4 to 91 (0x5B), 46 distinct values; most common `7` ×1,252, `10` ×758, `9` ×715, `6` ×714, `5` ×473. The census also finds this byte equal to half the number of entries in the payload's tail in every chunk, which is the number of entries in each table.

### timeDivisor

Byte at payload offset `+0x01`. `0x1001BC80` converts it to a float and divides the float constant at `0x10329FD8` by it; the quotient is the time step per index in the advance test. `0x10071E00` copies it with the chunk. The census finds four values, all multiples of 15: `15` ×89, `30` ×4,856, `60` ×94 and `120` ×15.

### unknown02

Two bytes at payload offsets `+0x02..+0x03`. The client never reads them as values among the listed readers: `0x10071E00` moves them with the chunk, and the payload reads of `0x1001BC80`, `0x1001CFA0` and `0x1001CFE0` never touch these offsets. The decoders `0x1001D000` and `0x1001D050` read `+0x02` only inside a table entry (its Y component), not in the prefix, which is why the census lists them as displacement matches for this field. The census finds 27 distinct values; element values 29 (0x1D) .. 93 (0x5D); most common `4B40` ×637, `4D4E` ×602, `4540` ×591. Their meaning is unverified.

### positionScaleX

Little-endian float at payload offset `+0x04`. `0x1001D000` (first table) and `0x1001D050` (second table) multiply each entry's signed `positionX` component by it and store the product as the first component of the position they return. `0x1001BC80` passes the payload to both decoders. The census finds the same value, `0.007813`, in every chunk.

### positionScaleY

Little-endian float at payload offset `+0x08`. `0x1001D000` and `0x1001D050` multiply each entry's signed `positionY` component by it and store the product as the second component of the position. The census finds the same value, `0.007813`, in every chunk.

### positionScaleZ

Little-endian float at payload offset `+0x0C`. `0x1001D000` and `0x1001D050` multiply each entry's signed `positionZ` component by it and store the product as the third component of the position. The census finds the same value, `0.007813`, in every chunk.

### timeAddend

Byte at payload offset `+0x10`. `0x1001BC80` converts it to a float and adds it to the product of the owner's index and the time step; that sum is the threshold compared with the accumulated time in the advance test. `0x10071E00` copies it with the chunk. The census finds 0 to 55 (0x37), 40 distinct values; most common `4` ×1,509, `5` ×977, `3` ×770, `2` ×483, `14` ×390.

### unknown11

Three bytes at payload offsets `+0x11..+0x13`. The client never reads them as values among the listed readers: `0x10071E00` moves them with the chunk, and the census lists no listed-reader read at these offsets. The census finds 214 distinct values; element values 5 .. 205 (0xCD); most common `0C26CD` ×454, `122DCD` ×323, `0B28CD` ×319. Their meaning is unverified.

### payloadOffsetA

Little-endian four-byte payload-relative byte offset at `+0x14`; it is `32` in all 5,054 chunks. `0x1001CFA0` adds the payload base once, and `0x1001CFE0` reverses that operation. `0x1001D000` indexes the resolved table in eight-byte steps and converts its first three signed 16-bit values to scaled position components.

### payloadOffsetB

Little-endian four-byte payload-relative byte offset at `+0x18`. The census finds 46 distinct values from `64` to `760`, all multiples of eight. `0x1001CFA0` adds the payload base once, and `0x1001CFE0` reverses that operation. `0x1001D050` indexes this second table in eight-byte steps and converts its first three signed 16-bit values to scaled position components.

### offsetsRebased

Byte at payload offset `+0x1C`, zero in all 5,054 chunks. `0x1001CFA0` tests it, adds the payload base to both offsets when it is zero, and sets it to `1`. `0x1001CFE0` tests it, subtracts the base when nonzero, and clears it.

### unknown1D

Two bytes at payload offsets `+0x1D..+0x1E`, `CD CD` in every chunk. `0x10071E00` copies them with the chunk; their meaning is unverified.

### versionByte

Byte at payload offset `+0x1F`, zero in all 5,054 chunks. `0x1001CFA0` tests it and, when nonzero, passes it zero-extended with the message `Afb Version Error(%d)` to `0x10017D20` and passes the payload to `0x10017D50`. Both functions immediately return, after which offset resolution continues.

### positionX

The census finds -504 to 881 (0x371), 1,026 distinct values; most common `0` ×401, `81` ×401, `58` ×400, `39` ×398, `118` ×394. Signed little-endian 16-bit value at offset `+0x00` of each eight-byte table entry. `0x1001D000` (table A, from `payloadOffsetA`) and `0x1001D050` (table B, from `payloadOffsetB`) read it at the current index, convert it to a float and multiply it by `positionScaleX`. `0x10071E00` copies the tail with the chunk.

### positionY

The census finds -1019 to 177 (0xB1), 735 distinct values; most common `-129` ×841, `-141` ×808, `-139` ×756, `-127` ×709, `-130` ×702. Signed little-endian 16-bit value at offset `+0x02` of each entry. `0x1001D000` and `0x1001D050` read it at the current index, convert it to a float and multiply it by `positionScaleY`.

### positionZ

The census finds -588 to 615 (0x267), 729 distinct values; most common `0` ×1,059, `-9` ×888, `-24` ×711, `-18` ×658, `-8` ×655. Signed little-endian 16-bit value at offset `+0x04` of each entry. `0x1001D000` and `0x1001D050` read it at the current index, convert it to a float and multiply it by `positionScaleZ`.

### unknown06

Two bytes at offsets `+0x06..+0x07` of each entry. The client never reads them among the listed readers: `0x1001D000` and `0x1001D050` read only the first six bytes of an entry, and `0x10071E00` moves the tail with the chunk. The census finds the same two bytes in every entry (hex `8000`). Their meaning is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1,526` of `1,526` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x54 chunk header | 5,054 | 1,526 |
| `Type54PayloadPrefix` | once per type-0x54 chunk payload | 5,054 | 1,526 |
| `PositionTableEntry` | repeated after the 32-byte payload prefix (as many as fit) | 88,204 | 1,526 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunkTag` | `uint8_t[4]` | +0x00 | widely variable | 114 distinct; element values 48 (0x30) .. 122 (0x7A); most common `62306130` ×372, `62336130` ×336, `62316130` ×335 |
| `typeAndLength` | `uint32_t` | +0x04 | bounded range | 980 (0x3D4) .. 12116 (0x2F54), 46 distinct; every value a multiple of 4; bits set: 2, 4, 6, 7, 8, 9, 10, 11, 12, 13 (always set: 2, 4, 6); most common `1364 (0x554)` ×1,252, `1748 (0x6D4)` ×758, `1620 (0x654)` ×715, `1236 (0x4D4)` ×714, `1108 (0x454)` ×473 |
| `headerTail` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `indexBound` | `uint8_t` | +0x00 | widely variable | 4 .. 91 (0x5B), 46 distinct; most common `7` ×1,252, `10 (0xA)` ×758, `9` ×715, `6` ×714, `5` ×473 |
| `timeDivisor` | `uint8_t` | +0x01 | small set (4 values) | `15 (0xF)` ×89, `30 (0x1E)` ×4,856, `60 (0x3C)` ×94, `120 (0x78)` ×15; every value a multiple of 15 |
| `unknown02` | `uint8_t[2]` | +0x02 | widely variable | 27 distinct; element values 29 (0x1D) .. 93 (0x5D); most common `4B40` ×637, `4D4E` ×602, `4540` ×591 |
| `positionScaleX` | `float` | +0x04 | constant | `0.007813` |
| `positionScaleY` | `float` | +0x08 | constant | `0.007813` |
| `positionScaleZ` | `float` | +0x0C | constant | `0.007813` |
| `timeAddend` | `uint8_t` | +0x10 | widely variable | 0 .. 55 (0x37), 40 distinct; most common `4` ×1,509, `5` ×977, `3` ×770, `2` ×483, `14 (0xE)` ×390 |
| `unknown11` | `uint8_t[3]` | +0x11 | widely variable | 214 distinct; element values 5 .. 205 (0xCD); most common `0C26CD` ×454, `122DCD` ×323, `0B28CD` ×319 |
| `payloadOffsetA` | `uint32_t` | +0x14 | constant | `32 (0x20)` |
| `payloadOffsetB` | `uint32_t` | +0x18 | bounded range | 64 (0x40) .. 760 (0x2F8), 46 distinct; every value a multiple of 8; bits set: 3, 4, 5, 6, 7, 8, 9; most common `88 (0x58)` ×1,252, `112 (0x70)` ×758, `104 (0x68)` ×715, `80 (0x50)` ×714, `72 (0x48)` ×473 |
| `offsetsRebased` | `uint8_t` | +0x1C | always zero | `0` |
| `unknown1D` | `uint8_t[2]` | +0x1D | constant | `CDCD` |
| `versionByte` | `uint8_t` | +0x1F | always zero | `0` |
| `positionX` | `int16_t` | +0x00 | widely variable | -504 .. 881 (0x371), 1,026 distinct; most common `0` ×401, `81 (0x51)` ×401, `58 (0x3A)` ×400, `39 (0x27)` ×398, `118 (0x76)` ×394 |
| `positionY` | `int16_t` | +0x02 | widely variable | -1019 .. 177 (0xB1), 735 distinct; most common `-129` ×841, `-141` ×808, `-139` ×756, `-127` ×709, `-130` ×702 |
| `positionZ` | `int16_t` | +0x04 | widely variable | -588 .. 615 (0x267), 729 distinct; most common `0` ×1,059, `-9` ×888, `-24` ×711, `-18` ×658, `-8` ×655 |
| `unknown06` | `uint8_t[2]` | +0x06 | constant | `8000` |

Relations found in every record:

- `typeAndLength` = 8 × the chunk length in bytes (header included) + 84 in every record.
- `typeAndLength` = 8 × the chunk payload length in bytes + 212 in every record.
- `typeAndLength` = 64 × the record count + 468 in every record.
- `indexBound` = 1/16 × the chunk length in bytes (header included) − 3 in every record.
- `indexBound` = 1/16 × the chunk payload length in bytes − 2 in every record.
- `indexBound` = 1/2 × the record count in every record.
- `payloadOffsetB` = 1/2 × the chunk length in bytes (header included) + 8 in every record.
- `payloadOffsetB` = 1/2 × the chunk payload length in bytes + 16 in every record.
- `payloadOffsetB` = 4 × the record count + 32 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunkTag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunkHeader` | `0x1001D000` (+0x4 at 0x1001D019, 0x1001D032); `0x1001D050` (+0x4 at 0x1001D069, 0x1001D082); `0x10071E00` (+0x4 at 0x10071E08) |
| `headerTail` | `ResourceChunkHeader` | `0x1001D000` (+0x8 at 0x1001D02C); `0x1001D050` (+0x8 at 0x1001D07C) |
| `indexBound` | `Type54PayloadPrefix` | none |
| `timeDivisor` | `Type54PayloadPrefix` | none |
| `unknown02` | `Type54PayloadPrefix` | `0x1001D000` (+0x2 at 0x1001D01E); `0x1001D050` (+0x2 at 0x1001D06E) |
| `positionScaleX` | `Type54PayloadPrefix` | `0x1001CFA0` (+0x14 from the chunk start at 0x1001CFCA); `0x1001CFE0` (+0x14 from the chunk start at 0x1001CFE7); `0x1001D000` (+0x4 at 0x1001D019, 0x1001D032); `0x1001D000` (+0x14 from the chunk start at 0x1001D000); `0x1001D050` (+0x4 at 0x1001D069, 0x1001D082); `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08) |
| `positionScaleY` | `Type54PayloadPrefix` | `0x1001CFA0` (+0x18 from the chunk start at 0x1001CFCD); `0x1001CFE0` (+0x18 from the chunk start at 0x1001CFF3); `0x1001D000` (+0x8 at 0x1001D02C); `0x1001D050` (+0x8 at 0x1001D07C); `0x1001D050` (+0x18 from the chunk start at 0x1001D050) |
| `positionScaleZ` | `Type54PayloadPrefix` | `0x1001CFA0` (+0x1C from the chunk start at 0x1001CFC3); `0x1001CFE0` (+0x1C from the chunk start at 0x1001CFE0); `0x1001D000` (+0xC at 0x1001D040); `0x1001D050` (+0xC at 0x1001D090); `0x10071270` (+0x1C from the chunk start at 0x1007186F) |
| `timeAddend` | `Type54PayloadPrefix` | none |
| `unknown11` | `Type54PayloadPrefix` | none |
| `payloadOffsetA` | `Type54PayloadPrefix` | `0x1001CFA0` (+0x14 at 0x1001CFCA); `0x1001CFE0` (+0x14 at 0x1001CFE7); `0x1001D000` (+0x14 at 0x1001D000); `0x10071270` (+0x14 at 0x1007187A); `0x10071270` (+0x24 from the chunk start at 0x10071319, 0x1007132B, 0x10071361, 0x10071374) |
| `payloadOffsetB` | `Type54PayloadPrefix` | `0x1001CFA0` (+0x18 at 0x1001CFCD); `0x1001CFE0` (+0x18 at 0x1001CFF3); `0x1001D050` (+0x18 at 0x1001D050) |
| `offsetsRebased` | `Type54PayloadPrefix` | `0x1001CFA0` (+0x1C at 0x1001CFC3); `0x1001CFE0` (+0x1C at 0x1001CFE0); `0x10071270` (+0x1C at 0x1007186F) |
| `unknown1D` | `Type54PayloadPrefix` | none |
| `versionByte` | `Type54PayloadPrefix` | `0x1001CFA0` (+0x1F at 0x1001CFA3, 0x1001CFB2) |
| `positionX` | `PositionTableEntry` | offset 0: not matched (every plain register read would match) |
| `positionY` | `PositionTableEntry` | `0x1001D000` (+0x2 at 0x1001D01E); `0x1001D050` (+0x2 at 0x1001D06E) |
| `positionZ` | `PositionTableEntry` | `0x1001D000` (+0x4 at 0x1001D019, 0x1001D032); `0x1001D050` (+0x4 at 0x1001D069, 0x1001D082); `0x10071E00` (+0x4 at 0x10071E08) |
| `unknown06` | `PositionTableEntry` | none |

Readers decoded: `0x1001BC80`, `0x1001CFA0`, `0x1001CFE0`, `0x1001D000`, `0x1001D050`, `0x10071270`, `0x10071A20`, `0x10071E00`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Walk chunks from file offset zero. For each header, reject a truncated 16-byte header, a zero length, or a length extending beyond the remaining file. For type `0x54`, require at least 32 payload bytes to read the known prefix, then read the dwords at payload offsets `+0x14` and `+0x18` and the bytes at `+0x1C` and `+0x1F`.

The two dwords are payload-relative byte offsets while the byte at `+0x1C` is zero. The client resolves them by adding the payload base to both and then sets the byte at `+0x1C` to `1`, so the conversion happens only once; the release path (`0x1001CFE0`) subtracts the base again and clears the byte. A parser reading a file therefore resolves each dword as `payload + offset` and should reject an offset that does not lie inside the payload. When the byte at `+0x1F` is nonzero the client formats the message `Afb Version Error(%d)` with it; both functions on that branch are a single return in this client, so nothing is displayed.

`0x10071E00` copies the full chunk using the length bits from the word at `+4`; no compression or encryption step appears in this identified copy path. The type-specific path accesses the fields above; the two offset tables contain eight-byte entries, of which the first six bytes are decoded as three signed 16-bit position components by `0x1001D000` and `0x1001D050`. Their last two bytes are unverified.

This C function parses a real resource file already loaded into `file`. It checks the file's bounds.

```c
#include <stddef.h>
#include <stdint.h>

static uint32_t read_u32le(const uint8_t *p) {
    return (uint32_t)p[0] | ((uint32_t)p[1] << 8) |
           ((uint32_t)p[2] << 16) | ((uint32_t)p[3] << 24);
}

int parse_resource(const uint8_t *file, size_t file_size) {
    size_t at = 0;
    while (at < file_size) {
        if (file_size - at < 16) return -1;
        uint32_t word = read_u32le(file + at + 4);
        size_t length = (size_t)((word >> 7) & 0x7FFFFu) * 16u;
        if (length < 16 || length > file_size - at) return -1;

        if ((word & 0x7Fu) == 0x54u) {
            size_t payload_size = length - 16;
            if (payload_size < 32) return -1;
            const uint8_t *payload = file + at + 16;
            uint8_t offsets_rebased = payload[0x1C];
            uint8_t version = payload[0x1F];
            if (offsets_rebased == 0) {
                /* File form: both dwords are offsets from the payload start.
                   In memory the client adds the payload base and sets the flag;
                   a value seen with the flag set is already an absolute pointer. */
                uint32_t offset_a = read_u32le(payload + 0x14);
                uint32_t offset_b = read_u32le(payload + 0x18);
                if (offset_a >= payload_size || offset_b >= payload_size) return -1;
                const uint8_t *interior_a = payload + offset_a;
                const uint8_t *interior_b = payload + offset_b;
                (void)interior_a;
                (void)interior_b;
            }
            (void)version; /* nonzero is passed to diagnostics with
                              "Afb Version Error(%d)" and then still resolved. */
            /* Preserve the tail, including both eight-byte-entry tables. */
        }
        at += length;
    }
    return 0;
}
```

## Readers

The September functions on the type `0x54` path:

- `0x10071270` — resource chunk dispatcher. It switches on the chunk type (the word at chunk `+4`, bits `0..6`); for type `0x54` it allocates an object sized payload length plus `0x50`, sets the object's function-table pointer, and calls the object's copy slot with the chunk.
- `0x10071E00` — the copy method (object slot `+0x1C`). It copies the whole chunk, header included, from the source to object offset `+0x20`, using the length in bits `7..25` of the word at `+4`; the payload therefore lands at object offset `+0x30`.
- `0x10071A20` — the payload check entry (object slot `+0x20`). It adds `0x30` to the receiver so the check reads the object's payload member, then jumps to `0x1001CFA0`.
- `0x1001CFA0` — the field-reading body. It tests the version byte at payload `+0x1F` and, when it is nonzero, calls `0x10017D50` with the payload and `0x10017D20` with the message `Afb Version Error(%d)` and the zero-extended byte; then, while the byte at `+0x1C` is zero, it adds the payload base to the dwords at `+0x14` and `+0x18` and sets the byte at `+0x1C` to `1`.
- `0x1001BC80` — reads the index bound (`+0x00`), time divisor (`+0x01`) and time addend (`+0x10`) of the payload to advance the owner's index against its accumulated time, then calls both position decoders with the payload and that index and transforms their results.
- `0x1001D000` and `0x1001D050` — decode the three signed 16-bit components of the entry at the index in table A (`payloadOffsetA`) and table B (`payloadOffsetB`) respectively, multiplying them by the three payload scale floats and writing `1.0` as the fourth component.
- `0x1001CFE0` — the reverse of that conversion. While the byte at `+0x1C` is nonzero it subtracts the payload base from the two dwords and clears the byte to `0`.
- `0x10017D20` and `0x10017D50` — the two functions called from the version branch; each body is a single return in this client, so they produce no output.

<!-- xidats:generated:begin readers -->
- `0x10071270`
- `0x10071E00`
- `0x10071A20`
- `0x1001CFA0`
- `0x1001BC80`
- `0x1001D000`
- `0x1001D050`
- `0x1001CFE0`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 2089 | `ROM/7/80.DAT` | 764816 | unknown |
| 2090 | `ROM/7/81.DAT` | 769680 | unknown |
| 2099 | `ROM/97/75.DAT` | 929104 | unknown |
| 2609 | `ROM/159/83.DAT` | 908256 | unknown |
| 4223 | `ROM/136/70.DAT` | 99712 | unknown |
| 4224 | `ROM/136/71.DAT` | 104144 | unknown |
| 4316 | `ROM/15/65.DAT` | 133728 | unknown |
| 33228 | `ROM/76/30.DAT` | 120560 | unknown |
| 33229 | `ROM/76/31.DAT` | 175984 | unknown |
| 33230 | `ROM/76/32.DAT` | 179744 | unknown |
| 33231 | `ROM/76/33.DAT` | 202912 | unknown |
| 33232 | `ROM/76/34.DAT` | 204096 | unknown |
| 33233 | `ROM/76/35.DAT` | 154768 | unknown |
| 33234 | `ROM/76/36.DAT` | 134448 | unknown |
| 33235 | `ROM/76/37.DAT` | 125792 | unknown |
| 33236 | `ROM/76/38.DAT` | 371856 | unknown |
| 33237 | `ROM/100/18.DAT` | 133296 | unknown |
| 33238 | `ROM/100/19.DAT` | 145968 | unknown |
| 33239 | `ROM/139/73.DAT` | 154608 | unknown |
| 33240 | `ROM/207/55.DAT` | 387984 | unknown |
| 33241 | `ROM/207/56.DAT` | 307152 | unknown |
| 33250 | `ROM/100/20.DAT` | 145232 | unknown |
| 33255 | `ROM/242/67.DAT` | 233552 | unknown |
| 33258 | `ROM/76/46.DAT` | 130416 | unknown |
| 33259 | `ROM/76/47.DAT` | 183776 | unknown |
| 33260 | `ROM/76/48.DAT` | 149056 | unknown |
| 33261 | `ROM/76/49.DAT` | 154784 | unknown |
| 33262 | `ROM/76/50.DAT` | 213584 | unknown |
| 33263 | `ROM/76/51.DAT` | 127232 | unknown |
| 33264 | `ROM/76/52.DAT` | 129936 | unknown |
| 33265 | `ROM/76/53.DAT` | 290496 | unknown |
| 33266 | `ROM/100/22.DAT` | 135632 | unknown |
| 33267 | `ROM/100/23.DAT` | 135968 | unknown |
| 33268 | `ROM/139/75.DAT` | 278080 | unknown |
| 33269 | `ROM/207/58.DAT` | 215024 | unknown |
| 33270 | `ROM/206/32.DAT` | 348144 | unknown |
| 33271 | `ROM/207/59.DAT` | 318512 | unknown |
| 33272 | `ROM/242/68.DAT` | 282784 | unknown |
| 33273 | `ROM/76/54.DAT` | 165296 | unknown |
| 33274 | `ROM/76/55.DAT` | 132768 | unknown |
| 33275 | `ROM/76/56.DAT` | 134656 | unknown |
| 33276 | `ROM/76/57.DAT` | 147888 | unknown |
| 33277 | `ROM/76/58.DAT` | 203456 | unknown |
| 33278 | `ROM/76/59.DAT` | 265920 | unknown |
| 33279 | `ROM/76/60.DAT` | 160160 | unknown |
| 33280 | `ROM/100/24.DAT` | 134320 | unknown |
| 33281 | `ROM/100/25.DAT` | 177136 | unknown |
| 33282 | `ROM/139/76.DAT` | 319456 | unknown |
| 33283 | `ROM/206/33.DAT` | 367712 | unknown |
| 33284 | `ROM/244/58.DAT` | 227328 | unknown |

1476 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 93e520cb8b961359010020375505291bee12da2c94bf5d165b10b7bd3c593b7e -->
