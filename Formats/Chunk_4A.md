# `Chunk_4A`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `4` files, ids `643..83791` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 4 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

Type `0x4A` is a Resource chunk that carries a packed path: a 32-byte path header followed by a node block and a rail block. In the six type-0x4A chunks in the four catalogued files, the first payload word is `RAB\0`, the node block follows at payload offset `0x30`, and the rail block begins immediately after the node records. The client creates a type-0x4A resource object through `0x10071360` and copies the whole chunk into it with `0x10071EF0`; the path header then sits at resource offset `+0x30`. `0x100563B0` rebases four stored offsets through `0x10056320`. `0x10055FA0` applies node transforms and draws rails, and `0x10056260` measures a point against the rails. The catalogue marks all four files as unknown reachability and none as seen loaded; which game subsystem requests them is unverified.

## Layout

Every type-0x4A chunk has a 16-byte common header and a fixed 64-byte payload prefix. The prefix contains the 32-byte path header, 16 zero bytes, and the node-block header at payload offset `0x30`. In all six catalogued chunks `nodeBlockOffset` is `0x30`, so this prefix ends exactly at the first node record. Node records are 32 bytes each and `nodeCount` gives their number. At `railBlockOffset` (which equals the end of the node records in all six chunks) is a 16-byte rail-block header followed by 8-byte rail records; that block is shown under Reading / Unpacking. Bytes after the rail records up to the end of the chunk are zero and not read.

| Layout parameter | Bytes / field |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `64` |
| **record-count-field** | `nodeCount` |
| **record-size** | `32` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    char headerTag[4];               // chunk +0x00
    uint32_t typeAndLength;          // chunk +0x04
    uint8_t headerExtension[8];      // chunk +0x08
};

struct Chunk4APayloadPrefix {
    char pathTag[4];                 // payload +0x00
    uint32_t copiedWord04;           // payload +0x04
    uint32_t copiedWord08;           // payload +0x08
    uint32_t copiedWord0C;           // payload +0x0C
    uint32_t nodeBlockOffset;        // payload +0x10, relative to payload start
    uint32_t railBlockOffset;        // payload +0x14, relative to payload start
    uint32_t groupBlockOffset;       // payload +0x18, relative to payload start
    uint32_t pathGroupBlockOffset;   // payload +0x1C, relative to payload start
    uint8_t reserved20[16];          // payload +0x20
    int32_t nodeCount;               // payload +0x30, node-block header count
    uint32_t nodeHeaderReserved[3];  // payload +0x34
};

struct PathNodeRecord {
    float translationX;              // node record +0x00
    float translationY;              // node record +0x04
    float translationZ;              // node record +0x08
    float scale;                     // node record +0x0C
    uint32_t unusedTail[4];          // node record +0x10
};
#pragma pack(pop)
```

## Fields

The generated Census reads every declared struct over all four catalogued files and all six type-0x4A chunks; the node records are counted by `nodeCount`. The rail-block fields below are verified against the same six chunks from the loader and consumer instructions.

### headerTag

Four bytes at chunk offset `+0x00`, part of the enclosing common header. `0x10071EF0` copies them with the whole chunk into the resource object at offset `+0x20`; no listed reader dispatches on or interprets them. Their gameplay meaning is unverified. The census classifies the four bytes as a small set of 6 values: `"gake"` ×1, `"sbse"` ×1, `"seap"` ×1, `"umi0"` ×1, `"umi1"` ×1, `"wase"` ×1.

### typeAndLength

Little-endian 32-bit word at chunk offset `+0x04`. Bits `0..6` hold the chunk type (`0x4A` selects this resource kind in `0x10071360`); bits `7..25` hold the total chunk length in 16-byte units, including the 16-byte header. `0x10073520` advances to the next chunk by `((word >> 7) & 0x7FFFF) * 16`; `0x10071360` allocates `payloadLength + 0x50` bytes, where `payloadLength` is that length minus 16; `0x10071EF0` uses the same length bits to copy the complete chunk. Bits `26..31` are ignored by these operations. The census classifies the word as a small set of 6 values: `1610 (0x64A)` ×1, `1738 (0x6CA)` ×1, `2378 (0x94A)` ×1, `2634 (0xA4A)` ×1, `4682 (0x124A)` ×1, `6218 (0x184A)` ×1; every value is a multiple of 2, and bits 1, 3 and 6 are always set.

### headerExtension

Eight bytes at chunk offset `+0x08`, copied with the whole chunk by `0x10071EF0`. No listed reader interprets these bytes; their meaning is unverified. The census reports all 8 bytes are 0 in every record.

### pathTag

Four bytes at payload offset `+0x00`. `0x10071EF0` copies them with the chunk into the resource object; no listed reader reads this word (the path operations start at payload offset `+0x10`). The census reports it as constant: `"RAB" (NUL-padded)` in every record.

### copiedWord04

Little-endian 32-bit word at payload offset `+0x04`. `0x10071EF0` copies it with the chunk; no listed reader reads it. Its meaning is unverified. The census reports it as constant: `7` in every record.

### copiedWord08

Little-endian 32-bit word at payload offset `+0x08`. `0x10071EF0` copies it with the chunk; no listed reader reads it. Its meaning is unverified. The census classifies it as a small set of 6 values: `0` ×1, `1028174977 (0x3D48B481)` ×1, `1351581827 (0x508F8083)` ×1, `1351581971 (0x508F8113)` ×1, `1368762978 (0x5195AA62)` ×1, `1418737026 (0x54903582)` ×1.

### copiedWord0C

Little-endian 32-bit word at payload offset `+0x0C`. `0x10071EF0` copies it with the chunk; no listed reader reads it. Its meaning is unverified. The census reports it as always zero: `0` in every record.

### nodeBlockOffset

Little-endian 32-bit payload-relative offset at payload offset `+0x10`. On disk it points to the node block from the payload start. `0x10056320` adds the path header address to it, turning it into the absolute `nodes` pointer at resource `+0x40`; `0x10055FA0` and `0x10056260` then load that pointer from the path header at `+0x10`. The census reports it as constant: `48 (0x30)` in every record.

### railBlockOffset

Little-endian 32-bit payload-relative offset at payload offset `+0x14`. `0x10056320` adds the path header address to it; `0x10055FA0` and `0x10056260` load the rebased pointer from path header offset `+0x14` and use it as the rail block. In every catalogued chunk it equals the end of the node records. The census classifies it as a small set of 5 values: `128 (0x80)` ×2, `192 (0xC0)` ×1, `224 (0xE0)` ×1, `448 (0x1C0)` ×1, `576 (0x240)` ×1; every value is a multiple of 32, and bits 5, 6, 7, 8 and 9 are set.

### groupBlockOffset

Little-endian 32-bit payload-relative offset at payload offset `+0x18`. `0x10056320` adds the path header address to it; no listed reader dereferences or otherwise consumes the rebased value. The census reports it as always zero: `0` in every record.

### pathGroupBlockOffset

Little-endian 32-bit payload-relative offset at payload offset `+0x1C`. `0x10056320` adds the path header address to it and leaves that rebased value in EAX; `0x100563B0` passes it through as the slot-8 return value, and no listed caller consumes that value. The census reports it as always zero: `0` in every record.

### reserved20

Sixteen bytes at payload offsets `+0x20..+0x2F`, between the path header and the node-block header. `0x10071EF0` copies them with the chunk; no listed reader reads them. The census reports all 16 bytes are 0 in every record.

### nodeCount

Signed 32-bit node-block header count at payload offset `+0x30` (node-block offset `+0x00`). `0x10055FA0` reads it as the number of node records to transform, starting at node-block `+0x10` and advancing 32 bytes per record. `0x10056260` indexes node records using rail indices without reading this count. The census classifies it as a small set of 5 values: `2` ×2, `4` ×1, `5` ×1, `12 (0xC)` ×1, `16 (0x10)` ×1. The census proves `nodeCount` equals the number of counted 32-byte node records in every chunk.

### nodeHeaderReserved

Three 32-bit words after `nodeCount` in the 16-byte node-block header, at payload offsets `+0x34..+0x3F`. Both readers that walk nodes start their record pointer at node-block `+0x10`, so `0x10055FA0` and `0x10056260` skip these words; `0x10071EF0` copies them with the chunk. The census reports all 12 bytes are 0 in every record.

### translationX

Little-endian float at node record `+0x00`. `0x10055CF0` copies it into the transform matrix; `0x10055D90` uses it as the first endpoint of a rail; `0x10056060` subtracts it from the query point in the capsule distance calculation. The census classifies it as widely variable: `-56.5 .. 423.819336`, 34 distinct; most common `-56.5` ×2, `-56` ×2, `-54.5` ×2, `-43.5` ×2, `-36.5` ×2.

### translationY

Little-endian float at node record `+0x04`. `0x10055CF0` copies it into the transform matrix; `0x10055D90` uses it as the first endpoint of a rail; `0x10056060` subtracts it from the query point in the capsule distance calculation. The census classifies it as a small set of 9 values: `-10.234629` ×6, `-10.234628` ×6, `-4` ×2, `-0` ×1, `-0` ×1, `0` ×18, `0` ×1, `0` ×1, `1.5` ×5.

### translationZ

Little-endian float at node record `+0x08`. `0x10055CF0` copies it into the transform matrix; `0x10055D90` uses it as the first endpoint of a rail; `0x10056060` subtracts it from the query point in the capsule distance calculation. The census classifies it as widely variable: `-623.109802 .. 79.829948`, 34 distinct; most common `23` ×2, `30.5` ×2, `36.5` ×2, `43` ×2, `49.5` ×2.

### scale

Little-endian float at node record `+0x0C`. `0x10055CF0` writes it into the transform matrix's scale entries; `0x10055D90` multiplies the rail offset by it at both endpoints; `0x10056060` uses it as the endpoint radius of the capsule segment. Its physical unit and visual meaning are unverified. The census classifies it as a small set of 5 values: `1` ×30, `5` ×5, `10.949999` ×4, `53.324997` ×1, `58.899979` ×1.

### unusedTail

Sixteen bytes at node record offsets `+0x10..+0x1F`, after the transform. `0x10055FA0` advances node records by 32 bytes without reading these words; no listed reader reads them. The census reports all 16 bytes are 0 in every record.

### railCount

Signed 32-bit rail-block header count at the rail block's first word. `0x10055FA0` reads it as the number of rail records to draw, starting at rail-block `+0x10` and advancing 8 bytes per record; `0x10056260` reads it as the number of rails tested for nearest distance. `0x10055D90` does not read the rail record or count.

### railHeaderReserved

Three 32-bit words after `railCount` in the 16-byte rail-block header. Both `0x10055FA0` and `0x10056260` start rail records at rail-block `+0x10`, so they skip these words; `0x10071EF0` copies them with the chunk. They are zero in every rail block.

### firstNodeAndFlags

Little-endian 32-bit word at rail record `+0x00`. `0x10055FA0` and `0x10056260` mask it with `0x00FFFFFF`, shift the result left five (32-byte stride), and add it to the node record array at node block `+0x10` to select the first endpoint node. The upper eight bits are ignored by both readers.

### secondNodeAndFlags

Little-endian 32-bit word at rail record `+0x04`. `0x10055FA0` and `0x10056260` mask it with `0x00FFFFFF`, shift the result left five, and add it to the node record array at node block `+0x10` to select the second endpoint node. The upper eight bits are ignored by both readers.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`4` of `4` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x4A chunk header | 6 | 4 |
| `Chunk4APayloadPrefix` | once per type-0x4A chunk payload | 6 | 4 |
| `PathNodeRecord` | repeated after the 64-byte payload prefix (`nodeCount` records) | 41 | 4 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `headerTag` | `char[4]` | +0x00 | small set (6 values) | `"gake"` ×1, `"sbse"` ×1, `"seap"` ×1, `"umi0"` ×1, `"umi1"` ×1, `"wase"` ×1 |
| `typeAndLength` | `uint32_t` | +0x04 | small set (6 values) | `1610 (0x64A)` ×1, `1738 (0x6CA)` ×1, `2378 (0x94A)` ×1, `2634 (0xA4A)` ×1, `4682 (0x124A)` ×1, `6218 (0x184A)` ×1; every value a multiple of 2; bits set: 1, 3, 6, 7, 8, 9, 10, 11, 12 (always set: 1, 3, 6) |
| `headerExtension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `pathTag` | `char[4]` | +0x00 | constant | `"RAB" (NUL-padded)` |
| `copiedWord04` | `uint32_t` | +0x04 | constant | `7` |
| `copiedWord08` | `uint32_t` | +0x08 | small set (6 values) | `0` ×1, `1028174977 (0x3D48B481)` ×1, `1351581827 (0x508F8083)` ×1, `1351581971 (0x508F8113)` ×1, `1368762978 (0x5195AA62)` ×1, `1418737026 (0x54903582)` ×1 |
| `copiedWord0C` | `uint32_t` | +0x0C | always zero | `0` |
| `nodeBlockOffset` | `uint32_t` | +0x10 | constant | `48 (0x30)` |
| `railBlockOffset` | `uint32_t` | +0x14 | small set (5 values) | `128 (0x80)` ×2, `192 (0xC0)` ×1, `224 (0xE0)` ×1, `448 (0x1C0)` ×1, `576 (0x240)` ×1; every value a multiple of 32; bits set: 5, 6, 7, 8, 9 |
| `groupBlockOffset` | `uint32_t` | +0x18 | always zero | `0` |
| `pathGroupBlockOffset` | `uint32_t` | +0x1C | always zero | `0` |
| `reserved20` | `uint8_t[16]` | +0x20 | always zero | all 16 bytes are 0 |
| `nodeCount` | `int32_t` | +0x30 | small set (5 values) | `2` ×2, `4` ×1, `5` ×1, `12 (0xC)` ×1, `16 (0x10)` ×1 |
| `nodeHeaderReserved` | `uint32_t[3]` | +0x34 | always zero | all 12 bytes are 0 |
| `translationX` | `float` | +0x00 | widely variable | -56.5 .. 423.819336, 34 distinct; most common `-56.5` ×2, `-56` ×2, `-54.5` ×2, `-43.5` ×2, `-36.5` ×2 |
| `translationY` | `float` | +0x04 | small set (9 values) | `-10.234629` ×6, `-10.234628` ×6, `-4` ×2, `-0` ×1, `-0` ×1, `0` ×18, `0` ×1, `0` ×1, `1.5` ×5 |
| `translationZ` | `float` | +0x08 | widely variable | -623.109802 .. 79.829948, 34 distinct; most common `23` ×2, `30.5` ×2, `36.5` ×2, `43` ×2, `49.5` ×2 |
| `scale` | `float` | +0x0C | small set (5 values) | `1` ×30, `5` ×5, `10.949999` ×4, `53.324997` ×1, `58.899979` ×1 |
| `unusedTail` | `uint32_t[4]` | +0x10 | always zero | all 16 bytes are 0 |

Relations found in every record:

- `typeAndLength` = 8 × the chunk length in bytes (header included) + 74 in every record.
- `typeAndLength` = 8 × the chunk payload length in bytes + 202 in every record.
- `railBlockOffset` = 32 × the record count + 64 in every record.
- `nodeCount` = the record count in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `headerTag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunkHeader` | `0x10055CF0` (+0x4 at 0x10055D03); `0x10055D90` (+0x4 at 0x10055DE8, 0x10055DEB, 0x10055E91, 0x10055EB7 and 2 more); `0x10055FA0` (+0x4 at 0x10056001); `0x10056060` (+0x4 at 0x1005607C, 0x100560C4, 0x100560C7, 0x1005619D and 3 more); `0x10056260` (+0x4 at 0x10056287); `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `headerExtension` | `ResourceChunkHeader` | `0x10055CF0` (+0x8 at 0x10055D0A); `0x10055D90` (+0x8 at 0x10055DFA, 0x10055DFD, 0x10055E98, 0x10055EBE and 2 more); `0x10056060` (+0x8 at 0x1005608E, 0x100560CF, 0x100560D2, 0x100561A8 and 3 more); `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `pathTag` | `Chunk4APayloadPrefix` | `0x10055FA0` (+0x10 from the chunk start at 0x10055FC6, 0x10056004); `0x10056260` (+0x10 from the chunk start at 0x1005628A); `0x10056320` (+0x10 from the chunk start at 0x10056320); `0x100730C0` (+0x10 from the chunk start at 0x100730FE) |
| `copiedWord04` | `Chunk4APayloadPrefix` | `0x10055CF0` (+0x4 at 0x10055D03); `0x10055D90` (+0x4 at 0x10055DE8, 0x10055DEB, 0x10055E91, 0x10055EB7 and 2 more); `0x10055FA0` (+0x4 at 0x10056001); `0x10055FA0` (+0x14 from the chunk start at 0x10055FF1); `0x10056060` (+0x4 at 0x1005607C, 0x100560C4, 0x100560C7, 0x1005619D and 3 more); `0x10056260` (+0x4 at 0x10056287); `0x10056260` (+0x14 from the chunk start at 0x1005626F); `0x10056320` (+0x14 from the chunk start at 0x10056328); `0x10071360` (+0x14 from the chunk start at 0x1007196A); `0x10071EF0` (+0x4 at 0x10071EF8); `0x100730C0` (+0x14 from the chunk start at 0x100730E1); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713); `0x10073520` (+0x14 from the chunk start at 0x100735F8, 0x100736F6) |
| `copiedWord08` | `Chunk4APayloadPrefix` | `0x10055CF0` (+0x8 at 0x10055D0A); `0x10055D90` (+0x8 at 0x10055DFA, 0x10055DFD, 0x10055E98, 0x10055EBE and 2 more); `0x10056060` (+0x8 at 0x1005608E, 0x100560CF, 0x100560D2, 0x100561A8 and 3 more); `0x10056320` (+0x18 from the chunk start at 0x10056330); `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `copiedWord0C` | `Chunk4APayloadPrefix` | `0x10055CF0` (+0xC at 0x10055CF5); `0x10055D90` (+0xC at 0x10055E41, 0x10055E64); `0x10056060` (+0xC at 0x100561FE); `0x10056320` (+0x1C from the chunk start at 0x10056338); `0x10071360` (+0x1C from the chunk start at 0x1007195F) |
| `nodeBlockOffset` | `Chunk4APayloadPrefix` | `0x10055FA0` (+0x10 at 0x10055FC6, 0x10056004); `0x10056260` (+0x10 at 0x1005628A); `0x10056320` (+0x10 at 0x10056320); `0x100730C0` (+0x10 at 0x100730FE); `0x10073520` (+0x20 from the chunk start at 0x1007367E) |
| `railBlockOffset` | `Chunk4APayloadPrefix` | `0x10055FA0` (+0x14 at 0x10055FF1); `0x10056260` (+0x14 at 0x1005626F); `0x10056320` (+0x14 at 0x10056328); `0x10071360` (+0x14 at 0x1007196A); `0x10071360` (+0x24 from the chunk start at 0x10071409, 0x1007141B, 0x10071451, 0x10071464); `0x100730C0` (+0x14 at 0x100730E1); `0x10073520` (+0x14 at 0x100735F8, 0x100736F6); `0x10073520` (+0x24 from the chunk start at 0x100735E9, 0x10073663, 0x100736D9) |
| `groupBlockOffset` | `Chunk4APayloadPrefix` | `0x10056320` (+0x18 at 0x10056330) |
| `pathGroupBlockOffset` | `Chunk4APayloadPrefix` | `0x10056320` (+0x1C at 0x10056338); `0x10071360` (+0x1C at 0x1007195F) |
| `reserved20` | `Chunk4APayloadPrefix` | `0x10073520` (+0x20 at 0x1007367E) |
| `nodeCount` | `Chunk4APayloadPrefix` | none |
| `nodeHeaderReserved` | `Chunk4APayloadPrefix` | `0x100730C0` (+0x34 at 0x100730F5) |
| `translationX` | `PathNodeRecord` | offset 0: not matched (every plain register read would match) |
| `translationY` | `PathNodeRecord` | `0x10055CF0` (+0x4 at 0x10055D03); `0x10055D90` (+0x4 at 0x10055DE8, 0x10055DEB, 0x10055E91, 0x10055EB7 and 2 more); `0x10055FA0` (+0x4 at 0x10056001); `0x10056060` (+0x4 at 0x1005607C, 0x100560C4, 0x100560C7, 0x1005619D and 3 more); `0x10056260` (+0x4 at 0x10056287); `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `translationZ` | `PathNodeRecord` | `0x10055CF0` (+0x8 at 0x10055D0A); `0x10055D90` (+0x8 at 0x10055DFA, 0x10055DFD, 0x10055E98, 0x10055EBE and 2 more); `0x10056060` (+0x8 at 0x1005608E, 0x100560CF, 0x100560D2, 0x100561A8 and 3 more); `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `scale` | `PathNodeRecord` | `0x10055CF0` (+0xC at 0x10055CF5); `0x10055D90` (+0xC at 0x10055E41, 0x10055E64); `0x10056060` (+0xC at 0x100561FE) |
| `unusedTail` | `PathNodeRecord` | `0x10055FA0` (+0x10 at 0x10055FC6, 0x10056004); `0x10056260` (+0x10 at 0x1005628A); `0x10056320` (+0x10 at 0x10056320); `0x100730C0` (+0x10 at 0x100730FE) |

Readers decoded: `0x10055C90`, `0x10055CF0`, `0x10055D90`, `0x10055FA0`, `0x10056060`, `0x10056260`, `0x10056320`, `0x100563B0`, `0x10071360`, `0x10071EF0`, `0x100730C0`, `0x10073520`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 643 | `seap` | 5,759,792 | 560 | 12 nodes, rail block at payload +448 |
| 646 | `gake` | 10,596,464 | 176 | 2 nodes, rail block at payload +128 |
| 684 | `wase` | 5,285,008 | 752 | 16 nodes, rail block at payload +576 |
| 684 | `sbse` | 5,285,776 | 192 | 2 nodes, rail block at payload +128 |
| 83791 | `umi0` | 6,422,240 | 304 | 5 nodes, rail block at payload +224 |
| 83791 | `umi1` | 6,941,344 | 272 | 4 nodes, rail block at payload +192 |

A Resource DAT is a chain of 16-byte-aligned chunks. Read the little-endian word at chunk offset `+0x04`: `type = word & 0x7F` and `length = ((word >> 7) & 0x7FFFF) * 16`, where `length` includes the 16-byte header. Advance by `length` to the next chunk.

For type `0x4A`, the payload starts at chunk offset `+0x10` and is `length - 16` bytes long. The loader allocates `payloadLength + 0x50` bytes, copies the complete chunk (header included) to resource offset `+0x20`, and treats resource offset `+0x30` (payload offset `+0x00`) as the 32-byte path header. The four words at path-header offsets `+0x10`, `+0x14`, `+0x18`, `+0x1C` are stored as unsigned offsets from the path-header start; add the payload's address (or, in a file parser, the payload's byte position) to each to obtain absolute pointers or payload offsets. The code does not check the first 16 bytes of the path header.

The node block is at payload offset `nodeBlockOffset` (`0x30` in every catalogued chunk). Its 16-byte header is a signed 32-bit count followed by three skipped words. `nodeCount` records of 32 bytes follow at node-block `+0x10`: three float translation components, one float `scale`, and four skipped 32-bit words. The rail block is at payload offset `railBlockOffset` and has the same 16-byte header shape: a signed 32-bit `railCount` followed by three skipped words. `railCount` records of 8 bytes follow at rail-block `+0x10`. In each rail record, `firstNodeAndFlags & 0x00FFFFFF` and `secondNodeAndFlags & 0x00FFFFFF` are zero-based indices into the node records; the upper eight bits are ignored. In every catalogued chunk the rail block starts immediately after the node records, and the remaining bytes of the chunk after the rail records are zero and ignored. The census proves `railBlockOffset = 64 + 32 * nodeCount` in every chunk.

```cpp
#pragma pack(push, 1)
struct PathRailBlockHeader {
    int32_t railCount;               // rail block +0x00
    uint32_t reserved[3];            // rail block +0x04
};

struct PathRailRecord {
    uint32_t firstNodeAndFlags;      // rail record +0x00
    uint32_t secondNodeAndFlags;     // rail record +0x04
};
#pragma pack(pop)
```

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] dat = File.ReadAllBytes(args.Length == 0 ? "ROM3/0/50.DAT" : args[0]);
for (int at = 0; at < dat.Length;)
{
    if (dat.Length - at < 16)
        throw new InvalidDataException("truncated chunk header");
    uint word = BinaryPrimitives.ReadUInt32LittleEndian(dat.AsSpan(at + 4, 4));
    int length = checked((int)(((word >> 7) & 0x7FFFF) * 16));
    if (length < 16 || length > dat.Length - at)
        throw new InvalidDataException("invalid chunk length");

    if ((word & 0x7F) == 0x4A)
    {
        int payloadAt = at + 16;
        int payloadLength = length - 16;
        if (payloadLength < 0x40)
            throw new InvalidDataException("type 0x4A payload shorter than fixed prefix");
        ReadOnlySpan<byte> payload = dat.AsSpan(payloadAt, payloadLength);
        uint nodeBlockOffset = BinaryPrimitives.ReadUInt32LittleEndian(payload.Slice(0x10));
        uint railBlockOffset = BinaryPrimitives.ReadUInt32LittleEndian(payload.Slice(0x14));
        if (nodeBlockOffset > (uint)payloadLength - 16 || railBlockOffset > (uint)payloadLength - 16)
            throw new InvalidDataException("type 0x4A block offset outside payload");

        int nodeAt = payloadAt + checked((int)nodeBlockOffset);
        int railAt = payloadAt + checked((int)railBlockOffset);
        int nodeCount = BinaryPrimitives.ReadInt32LittleEndian(dat.AsSpan(nodeAt));
        int railCount = BinaryPrimitives.ReadInt32LittleEndian(dat.AsSpan(railAt));
        if (nodeCount < 0 || railAt - (nodeAt + 16) < checked(nodeCount * 32) ||
            railCount < 0 || (payloadAt + payloadLength) - (railAt + 16) < checked(railCount * 8))
            throw new InvalidDataException("type 0x4A record array exceeds payload");

        Console.WriteLine($"0x4A at {at}: nodes={nodeCount} rails={railCount}");
        for (int i = 0; i < railCount; i++)
        {
            int rec = railAt + 16 + i * 8;
            uint first = BinaryPrimitives.ReadUInt32LittleEndian(dat.AsSpan(rec));
            uint second = BinaryPrimitives.ReadUInt32LittleEndian(dat.AsSpan(rec + 4));
            int firstIndex = (int)(first & 0x00FFFFFF);
            int secondIndex = (int)(second & 0x00FFFFFF);
            if (firstIndex >= nodeCount || secondIndex >= nodeCount)
                throw new InvalidDataException("type 0x4A rail index out of range");
            Console.WriteLine($"  rail {i}: node {firstIndex} -> node {secondIndex}");
        }
    }
    at += length;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100730C0`
- `0x10073520`
- `0x10071360`
- `0x10071EF0`
- `0x100563B0`
- `0x10056320`
- `0x10055C90`
- `0x10055FA0`
- `0x10055CF0`
- `0x10055D90`
- `0x10056260`
- `0x10056060`
<!-- xidats:generated:end readers -->

`0x100730C0` resolves a requested resource; on a cache miss it reads the DAT bytes and passes them to `0x10073520`.

`0x10073520` walks the Resource chunk chain by type and length, calls `0x10071360` for each chunk, and links the resulting resource objects.

`0x10071360` dispatches the low seven type bits; for type `0x4A` it allocates `payloadLength + 0x50` bytes, initializes the base resource, installs the type-0x4A vtable, and invokes the load slot at vtable offset `+0x1C`.

`0x10071EF0` (vtable slot 7) copies `16 * ((word >> 7) & 0x7FFFF)` bytes from the chunk start into the resource object at `+0x20`, so the path header lands at resource `+0x30`.

`0x100563B0` (vtable slot 8) adds `0x30` to the resource pointer and tail-calls `0x10056320` on the path header.

`0x10056320` adds the path header's address to the four stored words at path-header offsets `+0x10`, `+0x14`, `+0x18`, `+0x1C` and returns the rebased `+0x1C` value; it does not check the header's first 16 bytes.

`0x10055C90` walks category-74 resources and calls `0x10055FA0` on each resource's path header at `+0x30`.

`0x10055FA0` reads the node and rail block pointers, applies each node transform through `0x10055CF0`, and for each rail masks both node indices to 24 bits and calls `0x10055D90` on the two selected node transforms.

`0x10055CF0` reads a node's translation and scale words and writes them into the transform processor's matrix entry.

`0x10055D90` builds a rail from two node transforms, using their translation and scale words.

`0x10056260` tests each rail against a point: it masks both node indices to 24 bits, calls `0x10056060` on the selected node transforms, keeps the smallest distance, and writes the closest offset with `w = 1.0`.

`0x10056060` computes the point-to-capsule distance using both endpoint translations and both endpoint scale words as radii.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 643 | `ROM3/0/50.DAT` | 5953232 | unknown |
| 646 | `ROM3/3/83.DAT` | 10780304 | unknown |
| 684 | `ROM9/5/48.DAT` | 6255408 | unknown |
| 83791 | `ROM/309/10.DAT` | 7957280 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
