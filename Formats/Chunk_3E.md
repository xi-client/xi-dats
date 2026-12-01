# `Chunk_3E`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `270` files, ids `0..102469` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 270 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00`<br>`0x10063C50` |
<!-- xidats:generated:end info -->

## Description

Type `0x3E` is one chunk kind in a resource DAT stream. A request handled by `0x100731B0` reads the DAT entry and passes uncached bytes to `0x10073430`, which walks the chunk chain and dispatches each descriptor through `0x10071270`. The `0x3E` case creates a type-specific resource and copies its descriptor into the resource object. The client recognizes this chunk type, but no load was observed for the 270 catalogued files; which game subsystem requests them and when is unverified.

## Layout

```cpp
struct ResourceChunkHeader {
    uint8_t header_tag[4];
    uint32_t type_and_length;
    uint8_t header_extension[8];
};

struct Chunk3EPayloadPrefix {
    uint32_t copied_payload_word;
    uint32_t cached_file_id;
};
```

| Setting | Bytes |
|---|---:|
| **chunk-header-size** | `16` |
| **header-size** | `8` |

## Fields

`ResourceChunkHeader` is the 16-byte chunk header. Its `type_and_length` word stores the low-seven-bit type and the total chunk size in 16-byte units. The 8-byte `Chunk3EPayloadPrefix` follows the header; the remaining variable-length payload is copied unchanged, and its internal meaning is unverified.

### header_tag

The four bytes at chunk offset `0x00`. `0x10071E00` copies these bytes as part of the descriptor; the `0x3E` path does not interpret them, so their meaning is unverified. Across all 346 catalogued chunks, the census reports 90 distinct values, with byte values from 32 through 121.

### type_and_length

The little-endian 32-bit word at chunk offset `0x04`. `0x10073430` uses its low seven bits to distinguish the root descriptor and uses bits `7..25` to advance to the next chunk. `0x10071270` dispatches on the same low-seven-bit type; `0x3E` selects this resource kind. `0x10071E00` copies `16 * ((word >> 7) & 0x7FFFF)` bytes from the chunk into the resource object at offset `+0x20`. Bits `26..31` are ignored by these operations. The census finds 16 distinct words, from 446 through 5,566; the complete values and counts appear in the generated table.

### header_extension

The eight bytes at chunk offset `0x08`. `0x10071E00` copies them as part of the descriptor. The `0x3E` path does not interpret these bytes, so their meaning is unverified. The census finds all eight bytes zero in every one of the 346 chunks.

### copied_payload_word

The first little-endian 32-bit word after the 16-byte chunk header. `0x10071E00` copies it with the rest of the descriptor; the `0x3E` path does not otherwise interpret it. Across all 346 chunks, the census finds 16 values from 1 through 41; each equals the number of 16-byte payload units minus one. Its purpose is unverified.

### cached_file_id

The second little-endian 32-bit word after the chunk header. It is zero in every on-disk chunk in the census. `0x10071E00` copies it into the resource object at offset `+0x34`, and the type-specific slot at `0x10063C50` also writes zero there. When `0x100731B0` searches its cached resources, it compares this word with the requested DAT file ID; after loading, it stores that ID in the word. The census records the source files before the client stores a runtime ID.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`270` of `270` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x3E chunk header | 346 | 270 |
| `Chunk3EPayloadPrefix` | once per type-0x3E chunk payload | 346 | 270 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `header_tag` | `uint8_t[4]` | +0x00 | widely variable | 90 distinct; element values 32 (0x20) .. 121 (0x79); most common `73656E6E` ×30, `33706F69` ×25, `62732020` ×20 |
| `type_and_length` | `uint32_t` | +0x04 | small set (16 values) | `446 (0x1BE)` ×20, `574 (0x23E)` ×89, `702 (0x2BE)` ×72, `830 (0x33E)` ×54, `958 (0x3BE)` ×18, `1086 (0x43E)` ×19, `1214 (0x4BE)` ×10, `1342 (0x53E)` ×15, `1470 (0x5BE)` ×18, `1598 (0x63E)` ×9, `1854 (0x73E)` ×5, `1982 (0x7BE)` ×10, `2750 (0xABE)` ×1, `3006 (0xBBE)` ×2, `4414 (0x113E)` ×1, `5566 (0x15BE)` ×3; every value a multiple of 2; bits set: 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 12 (always set: 1, 2, 3, 4, 5) |
| `header_extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `copied_payload_word` | `uint32_t` | +0x00 | small set (16 values) | `1` ×20, `2` ×89, `3` ×72, `4` ×54, `5` ×18, `6` ×19, `7` ×10, `8` ×15, `9` ×18, `10 (0xA)` ×9, `12 (0xC)` ×5, `13 (0xD)` ×10, `19 (0x13)` ×1, `21 (0x15)` ×2, `32 (0x20)` ×1, `41 (0x29)` ×3 |
| `cached_file_id` | `uint32_t` | +0x04 | always zero | `0` |

Relations found in every record:

- `type_and_length` = 8 × the chunk length in bytes (header included) + 62 in every record.
- `type_and_length` = 8 × the chunk payload length in bytes + 190 in every record.
- `copied_payload_word` = 1/16 × the chunk length in bytes (header included) − 2 in every record.
- `copied_payload_word` = 1/16 × the chunk payload length in bytes − 1 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `header_tag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `ResourceChunkHeader` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `header_extension` | `ResourceChunkHeader` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `copied_payload_word` | `Chunk3EPayloadPrefix` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE) |
| `cached_file_id` | `Chunk3EPayloadPrefix` | `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08); `0x100731B0` (+0x14 from the chunk start at 0x100731D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10073430` (+0x14 from the chunk start at 0x10073508, 0x10073606) |

Readers decoded: `0x10063C50`, `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Chunks are concatenated in one stream. Each 16-byte header's word at offset `0x04` gives the total chunk length in 16-byte units; advance by that length to reach the next header. For type `0x3E`, the bytes after the header begin with the 8-byte prefix above and continue as a variable-length payload. The listed routines apply no decompression or other payload transform: `0x10071E00` copies the full descriptor bytes unchanged into the resource object at `+0x20`; `0x10063C50` then writes zero to the runtime word corresponding to payload offset `4`.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] file = File.ReadAllBytes(args[0]);
for (int at = 0; at < file.Length;)
{
    if (file.Length - at < 16)
        throw new InvalidDataException("truncated resource chunk header");
    uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(at + 4, 4));
    int length = checked((int)(((word >> 7) & 0x7FFFF) * 16));
    if (length < 16 || length > file.Length - at)
        throw new InvalidDataException("invalid resource chunk length");

    if ((word & 0x7F) == 0x3E)
    {
        ReadOnlySpan<byte> payload = file.AsSpan(at + 16, length - 16);
        if (payload.Length < 8)
            throw new InvalidDataException("truncated type 0x3E payload prefix");
        uint copiedWord = BinaryPrimitives.ReadUInt32LittleEndian(payload);
        uint cachedFileId = BinaryPrimitives.ReadUInt32LittleEndian(payload.Slice(4, 4));
        Console.WriteLine($"0x3E: {payload.Length} payload bytes, prefix {copiedWord:X8} {cachedFileId:X8}");
    }
    at += length;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10071E00`
- `0x10063C50`
<!-- xidats:generated:end readers -->

`0x100731B0` checks the cached resource by requested file ID; on a miss it loads the DAT entry and sends its bytes to `0x10073430`.

`0x10073430` walks resource descriptors, advances through the chunk chain by the encoded lengths, and dispatches each descriptor through `0x10071270`.

`0x10071270` dispatches by the low seven type bits; type `0x3E` constructs its resource and invokes the descriptor-loading slot.

`0x10071E00` copies the encoded number of descriptor bytes from the chunk start into the resource object at offset `+0x20`.

`0x10063C50` writes zero to the type-`0x3E` resource word at offset `+0x34`.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 495 | `ROM/2/34.DAT` | 711952 | unknown |
| 1308 | `ROM/97/58.DAT` | 101888 | unknown |
| 1314 | `ROM/97/64.DAT` | 95760 | unknown |
| 1690 | `ROM/97/12.DAT` | 771200 | unknown |
| 1736 | `ROM/5/71.DAT` | 102848 | unknown |
| 1742 | `ROM/5/77.DAT` | 96176 | unknown |
| 2507 | `ROM/156/25.DAT` | 1180800 | unknown |
| 2848 | `ROM/10/56.DAT` | 61440 | unknown |
| 2849 | `ROM/10/57.DAT` | 64224 | unknown |
| 2850 | `ROM/10/58.DAT` | 67296 | unknown |
| 2851 | `ROM/10/59.DAT` | 70544 | unknown |
| 2852 | `ROM/10/60.DAT` | 77696 | unknown |
| 2932 | `ROM/11/10.DAT` | 65296 | unknown |
| 2933 | `ROM/11/11.DAT` | 67968 | unknown |
| 2934 | `ROM/11/12.DAT` | 70416 | unknown |
| 2935 | `ROM/11/13.DAT` | 74496 | unknown |
| 2936 | `ROM/11/14.DAT` | 81680 | unknown |
| 3073 | `ROM/97/89.DAT` | 71984 | unknown |
| 3074 | `ROM/97/90.DAT` | 63984 | unknown |
| 3075 | `ROM/97/91.DAT` | 64768 | unknown |
| 3076 | `ROM/97/92.DAT` | 54400 | unknown |
| 3077 | `ROM/97/93.DAT` | 53152 | unknown |
| 3078 | `ROM/97/94.DAT` | 67200 | unknown |
| 3079 | `ROM/97/95.DAT` | 48176 | unknown |
| 3085 | `ROM/199/40.DAT` | 85072 | unknown |
| 3086 | `ROM/199/41.DAT` | 55968 | unknown |
| 3096 | `ROM/268/31.DAT` | 96304 | unknown |
| 3120 | `ROM/172/81.DAT` | 43200 | unknown |
| 3121 | `ROM/172/82.DAT` | 67152 | unknown |
| 3122 | `ROM/172/83.DAT` | 78832 | unknown |
| 3123 | `ROM/12/13.DAT` | 59840 | unknown |
| 3124 | `ROM/12/14.DAT` | 76608 | unknown |
| 3125 | `ROM/12/15.DAT` | 105696 | unknown |
| 3126 | `ROM/12/16.DAT` | 91504 | unknown |
| 3127 | `ROM/12/17.DAT` | 97920 | unknown |
| 3128 | `ROM/12/18.DAT` | 122912 | unknown |
| 3129 | `ROM/12/19.DAT` | 74624 | unknown |
| 3130 | `ROM/12/20.DAT` | 95168 | unknown |
| 3131 | `ROM/12/21.DAT` | 117696 | unknown |
| 3132 | `ROM/12/22.DAT` | 63408 | unknown |
| 3133 | `ROM/12/23.DAT` | 64896 | unknown |
| 3134 | `ROM/12/24.DAT` | 71216 | unknown |
| 3135 | `ROM/12/25.DAT` | 65904 | unknown |
| 3136 | `ROM/12/26.DAT` | 80816 | unknown |
| 3137 | `ROM/12/27.DAT` | 143920 | unknown |
| 3141 | `ROM/97/13.DAT` | 62064 | unknown |
| 3142 | `ROM/97/14.DAT` | 64256 | unknown |
| 3143 | `ROM/97/15.DAT` | 78992 | unknown |
| 3178 | `ROM/12/53.DAT` | 31584 | unknown |

220 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked f6ef90a5e3c14b06e5a13e49182706796d015e1cbfcb42c5a3c467e23947419a -->
