# `Chunk_2A`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `49779` files, ids `1300..109399` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 49779 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00`<br>`0x1002D7F0`<br>`0x1002D8F0`<br>`0x10022470` |
<!-- xidats:generated:end info -->

## Description

Type `0x2A` is a resource chunk in a DAT file's chunk chain. Each chunk has a 16-byte header and a payload whose first 80 bytes are the `Chunk2APrefix` below; the rest of the payload varies in length. The full catalogue contains 64,750 type `0x2A` chunks across 49,779 files.

When a resource id is requested and has no cached resource, `0x100731B0` reads its DAT file and passes the bytes to `0x10073430`. That function walks the chunk chain and dispatches each chunk by the low seven bits of its packed word. `0x10071270` allocates the type `0x2A` resource, and `0x10071E00` copies the declared chunk bytes into that resource. The type-specific routine `0x1002D7F0` checks the prefix version and selector and calls the matching offset processor. Which game feature requests the files in this format and when remains unverified.

## Layout

Each chunk begins with `ResourceChunkHeader`. Its packed word gives the total chunk length, including this header. The chunk payload begins immediately after the header, with one 80-byte `Chunk2APrefix`. Any remaining payload bytes are not represented in this layout; the client code checked for this page does not establish their structure.

| Field | Value |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `80` |

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct ResourceChunkHeader {
    char resourceTag[4];
    uint32_t packedTypeLength;
    uint8_t headerTailBytes[8];
};

struct Chunk2APrefix {
    uint8_t version;                       // +0x00
    uint8_t processingLatch;                // +0x01
    uint8_t rowSelectorRaw;                 // +0x02
    uint8_t byte03;                         // +0x03
    uint8_t vertexBufferFlags;              // +0x04
    uint8_t byte05;                         // +0x05
    uint32_t relativeOffset0;               // +0x06, 16-bit units
    uint8_t bytes0A0B[2];                   // +0x0A
    uint32_t relativeOffset1;               // +0x0C, 16-bit units
    uint8_t bytes1011[2];                   // +0x10
    uint32_t relativeOffset2;               // +0x12, 16-bit units
    uint8_t bytes1617[2];                   // +0x16
    uint32_t relativeOffset3;               // +0x18, 16-bit units
    uint8_t bytes1C1D[2];                   // +0x1C
    uint32_t relativeOffset4;               // +0x1E, 16-bit units
    uint8_t bytes2223[2];                   // +0x22
    uint32_t relativeOffset5;               // +0x24, 16-bit units
    uint8_t bytes282D[6];                   // +0x28
    uint32_t offset6OrVertexBufferPtr;      // +0x2E
    uint8_t bytes324B[26];                  // +0x32
    uint32_t row1Offset7;                   // +0x4C, 16-bit units when selector is 1
};
#pragma pack(pop)
```

`packedTypeLength` is little-endian. The low seven bits identify the chunk type, and bits 7 through 25 encode the total chunk size in 16-byte units: `((word >> 7) & 0x7FFFF) * 16`, including the 16-byte header. The six highest bits are not interpreted in the readers listed here. The offset slots are 32-bit values measured in 16-bit units; the offset processors multiply a value by two and add it to the resource payload base. The data structures reached by those pointers are not established by these readers.

## Fields

The census values in these descriptions cover every record of every file in this page. The never-read statements refer to these seven checked readers: `0x100731B0`, `0x10073430`, `0x10071270`, `0x10071E00`, `0x1002D7F0`, `0x1002D8F0`, and `0x10022470`.

### resourceTag

Four tag bytes copied with the chunk. `0x10071E00` copies the complete chunk, but the client never reads `resourceTag` in the checked readers listed above. Its asset-naming meaning is unverified. The census finds 84 distinct tags; element bytes range from 32 to 121, and the most common tags are `wep1`, `wep0`, and `hh_b`.

### packedTypeLength

Little-endian type and size word. `0x10073430` uses its low seven bits to dispatch the chunk and its size bits to advance through the chain; `0x10071E00` uses the size bits to copy the full chunk. Every value selects type `0x2A`, is even, and equals eight times the total chunk length in bytes plus 42. Census values range from 1,322 to 1,563,690, with 2,711 distinct words. The purpose of the six highest bits is unverified; the listed readers do not interpret them.

### headerTailBytes

Eight bytes after the packed word. `0x10071E00` copies them with the chunk, but the client never reads `headerTailBytes` in the checked readers listed above, so their purpose is unverified. Every byte is zero in the full census.

### version

`0x1002D7F0` accepts version 0 or 1 and sends other values to its version-error path. The census contains 1,867 zero values and 62,883 one values.

### processingLatch

`0x1002D7F0` returns from this one-time processing path when the byte is nonzero; otherwise it processes the selector and writes 1 after the selected path. The on-disk value is zero in all 64,750 records; the later value is runtime state.

### rowSelectorRaw

`0x1002D7F0` masks this byte with `0x7F`: zero calls the six-offset path at `0x1002D8F0`, and one calls the eight-offset path at `0x10022470`. Other masked values take neither path. The census contains raw values 0 (6,122 records), 1 (38 records), and 128 (58,590 records); 128 masks to zero, so the high bit does not change this selection. Any other purpose of that bit is unverified.

ffximain's model notes describe two kinds of mesh node, chosen by a value masked to its low seven bits:

- **Kind 0** is a skinned mesh. Its packed counts split the vertices into those bound to one matrix and those bound to a pair of matrices. A one-matrix vertex is 24 bytes and a two-matrix vertex is 56 bytes. Matrix indices are 7 bits wide and can pass through an optional remap before the client looks up the 64-byte palette matrix.
- **Kind 1** is a stream of 16-bit tags and counts. The renderer expands it three vertices at a time into triangles in a dynamic vertex buffer.

*Unverified:* that this kind is `rowSelectorRaw & 0x7F`. The ffximain doc says the low seven bits of "the resource type" pick the node kind and does not name this byte. The mapping fits, because selector 0 takes the path that builds a vertex buffer (`0x1002D8F0`) and selector 1 takes the eight-offset path at `0x10022470`, close to ffximain's kind-1 renderer at `0x100224D0`, but no reader on this page has been traced from the selector to either renderer.

### byte03

Byte at payload offset `+0x03`. The client never reads this byte in the checked readers listed above, so its meaning is unverified. Census values range from 0 to 254, with 23 distinct values.

### vertexBufferFlags

`0x1002D8F0` tests bit `0x02`; when clear, it attempts to create a vertex buffer and sets that bit if creation succeeds. On disk the field is 0 in 31,323 records and 1 in 33,427, so bit `0x02` is clear throughout the census.

### byte05

Byte at payload offset `+0x05`. When `0x100731B0` finds a cached resource, it ORs `0x80` into this byte in the copied chunk. Its on-disk value is zero in all 64,750 records; the purpose of this runtime marker is unverified.

### relativeOffset0

32-bit offset at payload `+0x06`, in 16-bit units. `0x1002D8F0` and `0x10022470` multiply it by two, add the payload base, and replace the offset with the resulting pointer. Census values are 26 (1,829 records), 32 (62,883), and 41 (38).

### bytes0A0B

Two bytes at payload `+0x0A`. The client never reads these bytes in the checked readers listed above, so their meaning is unverified. The census contains 3,473 distinct two-byte sequences; element values range from 0 to 255.

### relativeOffset1

32-bit offset at payload `+0x0C`, in 16-bit units. `0x1002D8F0` and `0x10022470` multiply it by two, add the payload base, and replace the offset with the resulting pointer. Census values range from 27 to 56,278, with 3,486 distinct values.

### bytes1011

Two bytes at payload `+0x10`. The client never reads these bytes in the checked readers listed above, so their meaning is unverified. The census contains 97 distinct two-byte sequences; element values range from 0 to 113.

### relativeOffset2

32-bit offset at payload `+0x12`, in 16-bit units. `0x1002D8F0` and `0x10022470` multiply it by two, add the payload base, and replace the offset with the resulting pointer. Census values range from 28 to 56,279, with 4,587 distinct values.

### bytes1617

Two bytes at payload `+0x16`. The client never reads these bytes in the checked readers listed above, so their meaning is unverified. Every record contains the sequence `0200`.

### relativeOffset3

32-bit offset at payload `+0x18`, in 16-bit units. `0x1002D8F0` and `0x10022470` multiply it by two, add the payload base, and replace the offset with the resulting pointer. Census values range from 30 to 56,281, with 4,587 distinct values.

### bytes1C1D

Two bytes at payload `+0x1C`. The client never reads these bytes in the checked readers listed above, so their meaning is unverified. The census contains 862 distinct two-byte sequences; element values range from 0 to 254.

### relativeOffset4

32-bit offset at payload `+0x1E`, in 16-bit units. `0x1002D8F0` and `0x10022470` multiply it by two, add the payload base, and replace the offset with the resulting pointer. Census values range from 36 to 60,715, with 5,049 distinct values.

### bytes2223

Two bytes at payload `+0x22`. The client never reads these bytes in the checked readers listed above, so their meaning is unverified. The census contains 2,445 distinct two-byte sequences; element values range from 0 to 252.

### relativeOffset5

32-bit offset at payload `+0x24`, in 16-bit units. `0x1002D8F0` and `0x10022470` multiply it by two, add the payload base, and replace the offset with the resulting pointer. Census values range from 72 to 97,713, with 6,461 distinct values.

### bytes282D

Six bytes at payload `+0x28`. The client never reads these bytes in the checked readers listed above, so their meaning is unverified. The full census has 16 distinct sequences: `000000000000` occurs 64,711 times; the other sequences are `000003000400`, `000003000800`, `000005000400`, `000007000000`, `000008000200`, `000009000400`, `00000A000000`, `00000A000600`, `00000D000000`, `000011001300`, `000013001800`, `000023000000`, `000032000000`, `000038000000`, and `9D117B004F00`. Their counts are shown in the Census block.

### offset6OrVertexBufferPtr

At payload `+0x2E`, this dword is the seventh 16-bit-unit offset when `rowSelectorRaw & 0x7F` is 1; `0x10022470` rebases it like the other slots. When the selector is zero, `0x1002D7F0` clears the storage and `0x1002D8F0` writes a vertex-buffer pointer here if creation succeeds. Census values range from 72 to 97,713, with 6,462 distinct values.

### bytes324B

Twenty-six bytes at payload `+0x32`. The client never reads these bytes in the checked readers listed above, so their meaning is unverified. The census contains 156 distinct 26-byte sequences; element values range from 0 to 255.

### row1Offset7

At payload `+0x4C`, this is the eighth 16-bit-unit offset when `rowSelectorRaw & 0x7F` is 1. `0x10022470` multiplies it by two, adds the payload base, and replaces it with the resulting pointer. Census values range from 0 to 4,294,934,783, with 186 distinct values.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`49,779` of `49,779` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x2A chunk header | 64,750 | 49,779 |
| `Chunk2APrefix` | once per type-0x2A chunk payload | 64,750 | 49,779 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `resourceTag` | `char[4]` | +0x00 | widely variable | 84 distinct; element values 32 (0x20) .. 121 (0x79); most common `"wep1"` ×11,115, `"wep0"` ×8,590, `"hh_b"` ×6,498 |
| `packedTypeLength` | `uint32_t` | +0x04 | bounded range | 1322 (0x52A) .. 1563690 (0x17DC2A), 2,711 distinct; every value a multiple of 2; most common `1450 (0x5AA)` ×11,048, `51754 (0xCA2A)` ×1,605, `1322 (0x52A)` ×1,063, `49450 (0xC12A)` ×958, `64042 (0xFA2A)` ×779 |
| `headerTailBytes` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `version` | `uint8_t` | +0x00 | small set (2 values) | `0` ×1,867, `1` ×62,883 |
| `processingLatch` | `uint8_t` | +0x01 | always zero | `0` |
| `rowSelectorRaw` | `uint8_t` | +0x02 | small set (3 values) | `0` ×6,122, `1` ×38, `128 (0x80)` ×58,590; bits set: 0, 7 |
| `byte03` | `uint8_t` | +0x03 | widely variable | 0 .. 254 (0xFE), 23 distinct; most common `0` ×46,040, `33 (0x21)` ×4,464, `17 (0x11)` ×4,163, `50 (0x32)` ×2,906, `49 (0x31)` ×2,102 |
| `vertexBufferFlags` | `uint8_t` | +0x04 | small set (2 values) | `0` ×31,323, `1` ×33,427 |
| `byte05` | `uint8_t` | +0x05 | always zero | `0` |
| `relativeOffset0` | `uint32_t` | +0x06 | small set (3 values) | `26 (0x1A)` ×1,829, `32 (0x20)` ×62,883, `41 (0x29)` ×38; bits set: 0, 1, 3, 4, 5 |
| `bytes0A0B` | `uint8_t[2]` | +0x0A | widely variable | 3,473 distinct; element values 0 .. 255 (0xFF); most common `0100` ×12,111, `1D06` ×1,772, `3B0C` ×1,468 |
| `relativeOffset1` | `uint32_t` | +0x0C | widely variable | 27 (0x1B) .. 56278 (0xDBD6), 3,486 distinct; most common `33 (0x21)` ×11,048, `1597 (0x63D)` ×1,772, `3163 (0xC5B)` ×1,468, `2066 (0x812)` ×1,077, `27 (0x1B)` ×1,063 |
| `bytes1011` | `uint8_t[2]` | +0x10 | widely variable | 97 distinct; element values 0 .. 113 (0x71); most common `0100` ×24,766, `0200` ×7,991, `0A00` ×6,845 |
| `relativeOffset2` | `uint32_t` | +0x12 | widely variable | 28 (0x1C) .. 56279 (0xDBD7), 4,587 distinct; most common `35 (0x23)` ×6,359, `34 (0x22)` ×4,689, `1598 (0x63E)` ×1,724, `3173 (0xC65)` ×1,483, `28 (0x1C)` ×1,063 |
| `bytes1617` | `uint8_t[2]` | +0x16 | constant | `0200` |
| `relativeOffset3` | `uint32_t` | +0x18 | widely variable | 30 (0x1E) .. 56281 (0xDBD9), 4,587 distinct; most common `37 (0x25)` ×6,359, `36 (0x24)` ×4,689, `1600 (0x640)` ×1,724, `3175 (0xC67)` ×1,483, `30 (0x1E)` ×1,063 |
| `bytes1C1D` | `uint8_t[2]` | +0x1C | widely variable | 862 distinct; element values 0 .. 254 (0xFE); most common `0600` ×12,327, `E800` ×2,711, `EA00` ×2,059 |
| `relativeOffset4` | `uint32_t` | +0x1E | widely variable | 36 (0x24) .. 60715 (0xED2B), 5,049 distinct; most common `43 (0x2B)` ×6,359, `42 (0x2A)` ×4,689, `1832 (0x728)` ×1,562, `3409 (0xD51)` ×1,427, `36 (0x24)` ×1,063 |
| `bytes2223` | `uint8_t[2]` | +0x22 | widely variable | 2,445 distinct; element values 0 .. 252 (0xFC); most common `2400` ×12,325, `7005` ×2,421, `8C0A` ×759 |
| `relativeOffset5` | `uint32_t` | +0x24 | widely variable | 72 (0x48) .. 97713 (0x17DB1), 6,461 distinct; most common `79 (0x4F)` ×6,359, `78 (0x4E)` ×4,689, `3224 (0xC98)` ×1,559, `72 (0x48)` ×1,063, `3074 (0xC02)` ×790 |
| `bytes282D` | `uint8_t[6]` | +0x28 | small set (16 values) | `000000000000` ×64,711, `000003000400` ×1, `000003000800` ×1, `000005000400` ×2, `000007000000` ×1, `000008000200` ×6, `000009000400` ×1, `00000A000000` ×14, `00000A000600` ×1, `00000D000000` ×1, `000011001300` ×1, `000013001800` ×1, `000023000000` ×1, `000032000000` ×4, `000038000000` ×3, `9D117B004F00` ×1 |
| `offset6OrVertexBufferPtr` | `uint32_t` | +0x2E | widely variable | 72 (0x48) .. 97713 (0x17DB1), 6,462 distinct; most common `79 (0x4F)` ×6,359, `78 (0x4E)` ×4,689, `3224 (0xC98)` ×1,559, `72 (0x48)` ×1,063, `3074 (0xC02)` ×790 |
| `bytes324B` | `uint8_t[26]` | +0x32 | widely variable | 156 distinct; element values 0 .. 255 (0xFF); most common `0000000000000000000000000000108080808080000080450000` ×30,190, `0000000000000000000000000000108080808000000080450000` ×20,767, `0000000000000000000000000000FFFF00000300000000000000` ×2,354 |
| `row1Offset7` | `uint32_t` | +0x4C | widely variable | 0 .. 4294934783 (0xFFFF80FF), 186 distinct; most common `16256 (0x3F80)` ×41,093, `1082130432 (0x40800000)` ×5,855, `83902336 (0x5003F80)` ×3,474, `0` ×3,103, `100679552 (0x6003F80)` ×2,983 |

Relations found in every record:

- `packedTypeLength` = 8 × the chunk length in bytes (header included) + 42 in every record.
- `packedTypeLength` = 8 × the chunk payload length in bytes + 170 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `resourceTag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `packedTypeLength` | `ResourceChunkHeader` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `headerTailBytes` | `ResourceChunkHeader` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `version` | `Chunk2APrefix` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE) |
| `processingLatch` | `Chunk2APrefix` | none |
| `rowSelectorRaw` | `Chunk2APrefix` | none |
| `byte03` | `Chunk2APrefix` | none |
| `vertexBufferFlags` | `Chunk2APrefix` | `0x1002D8F0` (+0x14 from the chunk start at 0x1002D95C); `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08); `0x100731B0` (+0x14 from the chunk start at 0x100731D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10073430` (+0x14 from the chunk start at 0x10073508, 0x10073606) |
| `byte05` | `Chunk2APrefix` | `0x10071270` (+0x15 from the chunk start at 0x100718BB); `0x100731B0` (+0x15 from the chunk start at 0x1007328C) |
| `relativeOffset0` | `Chunk2APrefix` | `0x10071270` (+0x16 from the chunk start at 0x100718A3, 0x1007190B) |
| `bytes0A0B` | `Chunk2APrefix` | `0x10071270` (+0x1A from the chunk start at 0x10071880); `0x10073430` (+0x1A from the chunk start at 0x100735A8, 0x100735EC) |
| `relativeOffset1` | `Chunk2APrefix` | `0x10071270` (+0x1C from the chunk start at 0x1007186F) |
| `bytes1011` | `Chunk2APrefix` | `0x100731B0` (+0x10 at 0x100731EE); `0x10073430` (+0x20 from the chunk start at 0x1007358E) |
| `relativeOffset2` | `Chunk2APrefix` | none |
| `bytes1617` | `Chunk2APrefix` | `0x10071270` (+0x16 at 0x100718A3, 0x1007190B) |
| `relativeOffset3` | `Chunk2APrefix` | none |
| `bytes1C1D` | `Chunk2APrefix` | `0x10071270` (+0x1C at 0x1007186F) |
| `relativeOffset4` | `Chunk2APrefix` | none |
| `bytes2223` | `Chunk2APrefix` | `0x1002D7F0` (+0x32 from the chunk start at 0x1002D822) |
| `relativeOffset5` | `Chunk2APrefix` | `0x1002D8F0` (+0x34 from the chunk start at 0x1002D929, 0x1002D96B); `0x10071270` (+0x24 at 0x10071319, 0x1007132B, 0x10071361, 0x10071374); `0x100731B0` (+0x34 from the chunk start at 0x100731E5); `0x10073430` (+0x24 at 0x100734F9, 0x10073573, 0x100735E9) |
| `bytes282D` | `Chunk2APrefix` | none |
| `offset6OrVertexBufferPtr` | `Chunk2APrefix` | none |
| `bytes324B` | `Chunk2APrefix` | `0x10022470` (+0x42 from the chunk start at 0x10022481); `0x1002D7F0` (+0x32 at 0x1002D822); `0x1002D8F0` (+0x42 from the chunk start at 0x1002D905) |
| `row1Offset7` | `Chunk2APrefix` | none |

Readers decoded: `0x10022470`, `0x1002D7F0`, `0x1002D8F0`, `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

`0x10071E00` copies the full chunk into a resource object without a decompression or decryption step in this path. `0x1002D7F0` checks the version byte and selector, then calls the six- or eight-offset processor. When the selector is 0, `0x1002D8F0` may also construct a vertex buffer if bit `0x02` of `vertexBufferFlags` is clear. The rest of the chunk is retained as bytes; this page does not assign a schema to those bytes or to the offset targets.

This C# sample walks a real DAT file and prints the verified prefix of every type `0x2A` chunk:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;
using System.Text;

byte[] file = File.ReadAllBytes("ROM/3/2.DAT");
int at = 0;
while (at < file.Length)
{
    if (file.Length - at < 16) throw new InvalidDataException("short chunk header");
    ReadOnlySpan<byte> header = file.AsSpan(at, 16);
    uint word = BinaryPrimitives.ReadUInt32LittleEndian(header.Slice(4, 4));
    int length = checked((int)(((word >> 7) & 0x7FFFF) * 16));
    if (length < 16 || length > file.Length - at)
        throw new InvalidDataException("chunk length is outside the file");

    if ((word & 0x7F) == 0x2A)
    {
        ReadOnlySpan<byte> body = file.AsSpan(at + 16, length - 16);
        if (body.Length < 80) throw new InvalidDataException("short type 0x2A prefix");
        byte version = body[0];
        byte rawSelector = body[2];
        int[] offsetBytes = { 6, 12, 18, 24, 30, 36, 46, 76 };
        uint[] offsets = new uint[offsetBytes.Length];
        for (int i = 0; i < offsets.Length; i++)
            offsets[i] = BinaryPrimitives.ReadUInt32LittleEndian(body.Slice(offsetBytes[i], 4));
        string tag = Encoding.ASCII.GetString(header.Slice(0, 4));
        Console.WriteLine($"{at}: {tag}, {length} bytes, version {version}, " +
                          $"selector {rawSelector & 0x7F}, offsets [{string.Join(", ", offsets)}] halfwords");
    }
    at += length;
}
if (at != file.Length) throw new InvalidDataException("chunk chain does not end at EOF");
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10071E00`
- `0x1002D7F0`
- `0x1002D8F0`
- `0x10022470`
<!-- xidats:generated:end readers -->

- `0x100731B0` reads a DAT file on the first request for a resource id; a cached resource is reused.
- `0x10073430` walks the chunk chain, dispatches each chunk, and links the resulting resource objects.
- `0x10071270` dispatches on the packed word's low seven bits; type `0x2A` allocates this resource type.
- `0x10071E00` copies the declared chunk length from the chunk header through its payload.
- `0x1002D7F0` checks version and selector, then records that its one-time processing has run.
- `0x1002D8F0` rebases six offset slots and may create the auxiliary vertex buffer.
- `0x10022470` rebases all eight offset slots by adding twice each value to the payload base.

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/models.md` (the two mesh-node kinds).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 1300 | `ROM/3/2.DAT` | 543424 | unknown |
| 1301 | `ROM/3/3.DAT` | 315888 | unknown |
| 1302 | `ROM/3/4.DAT` | 315888 | unknown |
| 1303 | `ROM/3/5.DAT` | 315888 | unknown |
| 1304 | `ROM/3/2.DAT` | 543424 | unknown |
| 1305 | `ROM/3/3.DAT` | 315888 | unknown |
| 1306 | `ROM/3/4.DAT` | 315888 | unknown |
| 1307 | `ROM/3/5.DAT` | 315888 | unknown |
| 1308 | `ROM/97/58.DAT` | 101888 | unknown |
| 1309 | `ROM/97/59.DAT` | 76720 | unknown |
| 1310 | `ROM/97/60.DAT` | 80320 | unknown |
| 1311 | `ROM/97/61.DAT` | 219536 | unknown |
| 1312 | `ROM/97/62.DAT` | 80224 | unknown |
| 1313 | `ROM/97/63.DAT` | 108192 | unknown |
| 1314 | `ROM/97/64.DAT` | 95760 | unknown |
| 1315 | `ROM/97/65.DAT` | 78640 | unknown |
| 1316 | `ROM/97/66.DAT` | 513472 | unknown |
| 1317 | `ROM/97/67.DAT` | 562160 | unknown |
| 1318 | `ROM/97/68.DAT` | 511456 | unknown |
| 1319 | `ROM/97/69.DAT` | 668320 | unknown |
| 1320 | `ROM/97/70.DAT` | 924768 | unknown |
| 1321 | `ROM/97/71.DAT` | 648480 | unknown |
| 1322 | `ROM/97/72.DAT` | 772496 | unknown |
| 1323 | `ROM/97/73.DAT` | 782416 | unknown |
| 1324 | `ROM/97/74.DAT` | 609168 | unknown |
| 1325 | `ROM/159/51.DAT` | 1294336 | unknown |
| 1326 | `ROM/238/46.DAT` | 1494672 | unknown |
| 1327 | `ROM/238/47.DAT` | 765088 | unknown |
| 1328 | `ROM/313/64.DAT` | 670272 | unknown |
| 1329 | `ROM/317/121.DAT` | 363632 | unknown |
| 1330 | `ROM/363/22.DAT` | 1059344 | unknown |
| 1331 | `ROM/4/127.DAT` | 245680 | unknown |
| 1332 | `ROM/3/6.DAT` | 234064 | unknown |
| 1336 | `ROM/3/10.DAT` | 225136 | unknown |
| 1337 | `ROM/3/11.DAT` | 251104 | unknown |
| 1342 | `ROM/3/16.DAT` | 254416 | unknown |
| 1345 | `ROM/3/19.DAT` | 225136 | unknown |
| 1346 | `ROM/3/20.DAT` | 225136 | unknown |
| 1347 | `ROM/3/21.DAT` | 276880 | unknown |
| 1350 | `ROM/3/24.DAT` | 5376 | unknown |
| 1351 | `ROM/3/25.DAT` | 77120 | unknown |
| 1352 | `ROM/3/26.DAT` | 5264 | unknown |
| 1353 | `ROM/3/27.DAT` | 94576 | unknown |
| 1354 | `ROM/3/28.DAT` | 34624 | unknown |
| 1355 | `ROM/3/29.DAT` | 95936 | unknown |
| 1356 | `ROM/3/30.DAT` | 12768 | unknown |
| 1357 | `ROM/142/100.DAT` | 134928 | unknown |
| 1360 | `ROM/3/34.DAT` | 241872 | unknown |
| 1361 | `ROM/3/35.DAT` | 277728 | unknown |
| 1362 | `ROM/3/36.DAT` | 256896 | unknown |

49729 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
