# `Chunk_06`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1357` files, ids `23..109443` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1357 / seen-unexplained 0` |
| **Readers** | `0x10073430`<br>`0x10071270`<br>`0x1003CB30` |
<!-- xidats:generated:end info -->

## Description

`Chunk_06` is a type-`0x06` entry in the Resource chunk chain. The client function `0x10073430` walks chunks by their encoded total length, and `0x10071270` dispatches this type to `0x1003CB30`. That handler copies the 16-byte common header, the following 16-byte prefix, and the remaining bytes into runtime storage. The purpose of those copied bytes is unverified. The catalogue lists 1,357 files containing this chunk. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. When the client loads them is unverified.

## Layout

The common header is 16 bytes. The type-`0x06` handler copies another 16 bytes after it, then copies the remaining chunk bytes in four-byte units. The four-byte grouping describes the copy loop; it does not establish record semantics for the tail.

| Property | Bytes |
|---|---|
| chunk-header-size | 16 |
| header-size | 16 |
| record-size | 4 |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
  uint32_t copied_tag_word;            // chunk +0
  uint32_t type_and_length;            // chunk +4
  uint32_t copied_common_word_0;       // chunk +8
  uint32_t copied_common_word_1;       // chunk +12
};

struct Chunk06Prefix {
  uint32_t copied_prefix_word_0;       // chunk +16
  uint32_t copied_prefix_word_1;       // chunk +20
  uint32_t copied_prefix_word_2;       // chunk +24
  uint32_t copied_prefix_word_3;       // chunk +28
};

struct Chunk06CopiedWord {
  uint32_t copied_tail_word;           // repeated from chunk +32 to the encoded end
};
#pragma pack(pop)
```

## Fields

The census below covers every type-`0x06` chunk in all 1,357 catalogued files of this page: 82,466 chunk headers and prefixes, and 2,203,280 tail words. Numeric words are shown as little-endian values. Except for `type_and_length`, the listed readers copy these words without interpreting them.

### copied_tag_word

The four bytes at chunk offset `+0x00`, copied with the common header as one 32-bit word. The census over all 82,466 headers spans `385946633` (`0x17011409`) to `2054847098` (`0x7A7A7A7A`), with 17,617 distinct values; the most common are `808464483` (`0x30303063`, 1,012 headers), `825241699` (`0x31303063`, 699), `842018915` (`0x32303063`, 604), `858796131` (`0x33303063`, 553) and `875573347` (`0x34303063`, 526). `0x1003CB30` copies it to runtime offset `+0x20`; the listed readers do not branch on or interpret it, so its purpose is unverified.

### type_and_length

A 32-bit little-endian word. Bits 0-6 contain the chunk type (`6` on this page); bits 7-25 contain the complete chunk length in 16-byte units, including the 16-byte common header and the 16-byte prefix. `0x10073430` advances to the next chunk with `((word >> 7) & 0x7FFFF) * 16`, `0x10071270` selects the type-`0x06` handler from `word & 0x7F`, and `0x1003CB30` subtracts the 32 header-and-prefix bytes and copies the remaining length. The census over all 82,466 headers spans `774` (`0x306`) to `1879049350` (`0x70000486`), with 30 distinct values, every one a multiple of two; the most common are `1158` (`0x486`, 67,919 headers), `774` (`0x306`, 12,148), `1542` (`0x606`, 1,364), `1926` (`0x786`, 358) and `805307526` (`0x30000486`, 125). Bits 1 and 2 are always set; bits 26-31 lie outside both readers' masks and do not affect them.

### copied_common_word_0

The four bytes at chunk offset `+0x08`, copied as one 32-bit word in the common header. The census finds `0` in all 82,466 headers (one distinct value). `0x1003CB30` copies it to runtime offset `+0x28`; the listed readers do not branch on or interpret it, so no meaning is established.

### copied_common_word_1

The four bytes at chunk offset `+0x0C`, copied as one 32-bit word in the common header. The census finds `0` in all 82,466 headers (one distinct value). `0x1003CB30` copies it to runtime offset `+0x2C`; the listed readers do not branch on or interpret it, so no meaning is established.

### copied_prefix_word_0

The four bytes at chunk offset `+0x10`, the first word of the 16-byte prefix. The census over all 82,466 prefixes spans `0` to `3126` (`0xC36`), with 23 distinct values; the most common are `0` (82,297 prefixes), `337` (`0x151`, 50), `1` (29), `2081` (`0x821`, 18) and `16` (`0x10`, 13). `0x1003CB30` copies it to runtime offset `+0x34`; the listed readers do not interpret it, so its meaning is unverified.

### copied_prefix_word_1

The four bytes at chunk offset `+0x14`, the second word of the 16-byte prefix. The census finds `0` in all 82,466 prefixes (one distinct value). `0x1003CB30` copies it to runtime offset `+0x38`; the listed readers do not branch on or interpret it, so no meaning is established.

### copied_prefix_word_2

The four bytes at chunk offset `+0x18`, the third word of the 16-byte prefix. The census finds `0` in all 82,466 prefixes (one distinct value). `0x1003CB30` copies it to runtime offset `+0x3C`, and its callee `0x1003B640` then writes zero to that slot during initialization; the listed readers never interpret the copied value.

### copied_prefix_word_3

The four bytes at chunk offset `+0x1C`, the fourth word of the 16-byte prefix. The census finds `0` in all 82,466 prefixes (one distinct value). `0x1003CB30` copies it to runtime offset `+0x40`, and its callee `0x1003B640` then writes zero to that slot during initialization; the listed readers never interpret the copied value.

### copied_tail_word

Each four-byte word from chunk offset `+0x20` to the encoded chunk end is copied in order to runtime offset `+0x70`. Its unit is one 32-bit copy word; the grouping is not a verified record format. `0x1003CB30` derives the tail byte length as `(((word >> 7) & 0x7FFFF) - 2) * 16` and copies it in four-byte units. The census covers 2,203,280 tail words across the 82,466 chunks; values span `0` to `3304456818` (`0xC4F60272`), with more than 65,536 distinct values, most often `0` (872,421 words), `1065353216` (`0x3F800000`, 70,299), `2` (69,072), `1` (65,623) and `4` (5,486). The listed readers do not interpret the words; their meaning is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1,357` of `1,357` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x06 chunk header | 82,466 | 1,357 |
| `Chunk06Prefix` | once per type-0x06 chunk payload | 82,466 | 1,357 |
| `Chunk06CopiedWord` | repeated after the 16-byte payload prefix (as many as fit) | 2,203,280 | 1,357 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `copied_tag_word` | `uint32_t` | +0x00 | widely variable | 385946633 (0x17011409) .. 2054847098 (0x7A7A7A7A), 17,617 distinct; most common `808464483 (0x30303063)` ×1,012, `825241699 (0x31303063)` ×699, `842018915 (0x32303063)` ×604, `858796131 (0x33303063)` ×553, `875573347 (0x34303063)` ×526 |
| `type_and_length` | `uint32_t` | +0x04 | bounded range | 774 (0x306) .. 1879049350 (0x70000486), 30 distinct; every value a multiple of 2; bits set: 1, 2, 7, 8, 9, 10, 11, 12, 28, 29, 30 (always set: 1, 2); most common `1158 (0x486)` ×67,919, `774 (0x306)` ×12,148, `1542 (0x606)` ×1,364, `1926 (0x786)` ×358, `805307526 (0x30000486)` ×125 |
| `copied_common_word_0` | `uint32_t` | +0x08 | always zero | `0` |
| `copied_common_word_1` | `uint32_t` | +0x0C | always zero | `0` |
| `copied_prefix_word_0` | `uint32_t` | +0x00 | bounded range | 0 .. 3126 (0xC36), 23 distinct; bits set: 0, 1, 2, 3, 4, 5, 6, 7, 8, 10, 11; most common `0` ×82,297, `337 (0x151)` ×50, `1` ×29, `2081 (0x821)` ×18, `16 (0x10)` ×13 |
| `copied_prefix_word_1` | `uint32_t` | +0x04 | always zero | `0` |
| `copied_prefix_word_2` | `uint32_t` | +0x08 | always zero | `0` |
| `copied_prefix_word_3` | `uint32_t` | +0x0C | always zero | `0` |
| `copied_tail_word` | `uint32_t` | +0x00 | widely variable | 0 .. 3304456818 (0xC4F60272), more than 65,536 distinct; most common `0` ×872,421, `1065353216 (0x3F800000)` ×70,299, `2` ×69,072, `1` ×65,623, `4` ×5,486 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `copied_tag_word` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `ResourceChunkHeader` | `0x1003CB30` (+0x4 at 0x1003CB42, 0x1003CB5E, 0x1003CB73); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `copied_common_word_0` | `ResourceChunkHeader` | `0x1003CB30` (+0x8 at 0x1003CB48, 0x1003CB64); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `copied_common_word_1` | `ResourceChunkHeader` | `0x1003CB30` (+0xC at 0x1003CB4E, 0x1003CB6D) |
| `copied_prefix_word_0` | `Chunk06Prefix` | none |
| `copied_prefix_word_1` | `Chunk06Prefix` | `0x1003CB30` (+0x4 at 0x1003CB42, 0x1003CB5E, 0x1003CB73); `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10073430` (+0x14 from the chunk start at 0x10073508, 0x10073606) |
| `copied_prefix_word_2` | `Chunk06Prefix` | `0x1003CB30` (+0x8 at 0x1003CB48, 0x1003CB64); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `copied_prefix_word_3` | `Chunk06Prefix` | `0x1003CB30` (+0xC at 0x1003CB4E, 0x1003CB6D); `0x10071270` (+0x1C from the chunk start at 0x1007186F) |
| `copied_tail_word` | `Chunk06CopiedWord` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x1003CB30`, `0x10071270`, `0x10073430`. Block copies (a field may move without a displacement read): `0x1003CB30` at 0x1003CB8D, 0x1003CB94.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Walk the Resource file from offset zero. At each chunk, read the little-endian word at `+4`; the low seven bits identify the type and bits 7–25 give the total byte length in 16-byte units. For type `0x06`, bytes `+0..+15` are the common header, bytes `+16..+31` are the copied prefix, and bytes `+32..+length-1` are the copied tail. The reader at `0x1003CB30` copies these ranges without interpreting the prefix or tail and applies no decryption or decompression in this path. Only a type-`0x06` chunk needs at least 32 bytes: chunks of other types may be as short as the 16-byte header, such as the final 16-byte type-`0x00` chunk of `ROM/0/23.DAT`. The sample below adds bounds checks while extracting a real file such as `ROM/0/23.DAT`.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] data = File.ReadAllBytes(args.Length == 0 ? "ROM/0/23.DAT" : args[0]);
for (int pos = 0; pos < data.Length;)
{
    if (data.Length - pos < 16) throw new InvalidDataException("short chunk header");
    uint word = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(pos + 4, 4));
    int length = checked((int)(((word >> 7) & 0x7ffffu) * 16));
    if (length < 16 || length > data.Length - pos)
        throw new InvalidDataException("invalid chunk length");

    if ((word & 0x7fu) == 0x06)
    {
        if (length < 32)
            throw new InvalidDataException("invalid type 0x06 chunk length");
        byte[] commonHeader = data.AsSpan(pos, 16).ToArray();
        byte[] copiedPrefix = data.AsSpan(pos + 16, 16).ToArray();
        byte[] copiedTail = data.AsSpan(pos + 32, length - 32).ToArray();
        string tagBytes = Convert.ToHexString(commonHeader.AsSpan(0, 4));
        Console.WriteLine($"type 0x06 at {pos}: tag bytes {tagBytes}, prefix {copiedPrefix.Length} bytes, " +
                          $"tail {copiedTail.Length} bytes");
    }
    pos += length;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x10073430`
- `0x10071270`
- `0x1003CB30`
<!-- xidats:generated:end readers -->

- `0x10073430` walks the Resource chunk chain using each encoded total length.
- `0x10071270` dispatches the low-seven-bit chunk type and invokes the type-`0x06` handler.
- `0x1003CB30` copies the common header, 16-byte type prefix, and encoded tail into runtime storage.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 23 | `ROM/0/23.DAT` | 73872 | unknown |
| 24 | `ROM/0/24.DAT` | 3392 | unknown |
| 25 | `ROM/0/25.DAT` | 3808 | unknown |
| 26 | `ROM/0/26.DAT` | 4448 | unknown |
| 616 | `ROM2/15/122.DAT` | 5357184 | unknown |
| 617 | `ROM2/15/123.DAT` | 5832000 | unknown |
| 619 | `ROM2/16/2.DAT` | 7184656 | unknown |
| 13929 | `ROM/263/84.DAT` | 82176 | unknown |
| 30704 | `ROM/61/111.DAT` | 1872 | unknown |
| 30705 | `ROM/123/85.DAT` | 19984 | unknown |
| 30706 | `ROM/123/86.DAT` | 13248 | unknown |
| 30707 | `ROM/123/87.DAT` | 16848 | unknown |
| 30708 | `ROM/123/88.DAT` | 21200 | unknown |
| 30709 | `ROM/123/89.DAT` | 29472 | unknown |
| 30710 | `ROM/61/117.DAT` | 624 | unknown |
| 30711 | `ROM/123/90.DAT` | 21120 | unknown |
| 30712 | `ROM/123/91.DAT` | 16800 | unknown |
| 30713 | `ROM/61/120.DAT` | 1392 | unknown |
| 30714 | `ROM/123/92.DAT` | 10656 | unknown |
| 30715 | `ROM/61/122.DAT` | 1968 | unknown |
| 30716 | `ROM/61/123.DAT` | 5712 | unknown |
| 30717 | `ROM/123/93.DAT` | 13376 | unknown |
| 30718 | `ROM/123/94.DAT` | 12272 | unknown |
| 30719 | `ROM/61/126.DAT` | 49616 | unknown |
| 30720 | `ROM/61/127.DAT` | 38512 | unknown |
| 30721 | `ROM/123/95.DAT` | 12208 | unknown |
| 30722 | `ROM/123/96.DAT` | 6336 | unknown |
| 30723 | `ROM/123/97.DAT` | 11376 | unknown |
| 30724 | `ROM/123/98.DAT` | 11808 | unknown |
| 30725 | `ROM/123/99.DAT` | 13296 | unknown |
| 30726 | `ROM/123/100.DAT` | 16128 | unknown |
| 30727 | `ROM/123/101.DAT` | 58032 | unknown |
| 30728 | `ROM/123/102.DAT` | 22128 | unknown |
| 30729 | `ROM/123/103.DAT` | 28752 | unknown |
| 30730 | `ROM/62/9.DAT` | 1440 | unknown |
| 30731 | `ROM/123/104.DAT` | 28960 | unknown |
| 30732 | `ROM/123/105.DAT` | 55808 | unknown |
| 30733 | `ROM/123/106.DAT` | 94096 | unknown |
| 30734 | `ROM/123/107.DAT` | 58560 | unknown |
| 30736 | `ROM/149/97.DAT` | 22448 | unknown |
| 30737 | `ROM/149/98.DAT` | 19712 | unknown |
| 30738 | `ROM/149/99.DAT` | 22032 | unknown |
| 30739 | `ROM/149/100.DAT` | 70176 | unknown |
| 30740 | `ROM/157/52.DAT` | 21488 | unknown |
| 30741 | `ROM/157/53.DAT` | 19488 | unknown |
| 30742 | `ROM/157/54.DAT` | 6288 | unknown |
| 30743 | `ROM/62/14.DAT` | 20192 | unknown |
| 30744 | `ROM/62/15.DAT` | 11872 | unknown |
| 30745 | `ROM/62/16.DAT` | 15040 | unknown |
| 30748 | `ROM/62/19.DAT` | 10496 | unknown |

1307 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked c0d39e285df1ed0b6771ff8fd832690a8057e7bed0ecbba035e97bcb648bde56 -->
