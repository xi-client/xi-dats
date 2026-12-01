# `Chunk_5E`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `68` files, ids `1316..102714` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 68 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00` |
<!-- xidats:generated:end info -->

## Description

`Chunk_5E` is a resource-container chunk, not a standalone DAT format. When a DAT is requested, `0x100731B0` obtains its bytes and passes them to `0x10073430`, which walks the chunk chain. `0x10071270` selects the resource handler from the low seven bits of each chunk's type-and-length word; for type `0x5E`, the selected loader copies the descriptor with `0x10071E00`.

The catalogue contains 68 files with this chunk. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. What requests these files is unverified.

## Layout

| **chunk-header-size** | `16` |

```cpp
struct ResourceChunk5EHeader {
    uint8_t copiedHeaderBytes0To3[4];
    uint32_t typeAndLength;
    uint8_t copiedHeaderBytes8To15[8];
};

struct ResourceChunk5EPayloadByte {
    uint8_t payloadByte;
};
```

The variable payload begins at offset `0x10`; the second struct models it as raw bytes without claiming record boundaries.

## Fields

### copiedHeaderBytes0To3

These four bytes are copied with the complete descriptor by `0x10071E00`; the type-`0x5E` loading path does not compare or decode them. Across all 68 headers, the census finds 36 distinct four-byte sequences. Each byte is between `0x20` and `0x7A`; the most frequent sequences decode as `prom` (5 headers), `samo` (4), and `sel2` (4). What the sequences identify is unverified.

### typeAndLength

This little-endian 32-bit word stores the type in bits 0–6 and the total chunk length in 16-byte units in bits 7–25. `0x10073430` uses those parts to dispatch and advance through the chunk chain; `0x10071270` selects the type-`0x5E` resource handler and calculates its allocation size; `0x10071E00` uses the length bits to copy the descriptor. Across all 68 chunks, the census records `0x35E` twice and `0x3DE` 66 times. They encode total lengths of 96 and 112 bytes, respectively, including the 16-byte header.

### copiedHeaderBytes8To15

These eight bytes are copied with the complete descriptor by `0x10071E00`; the type-`0x5E` loading path does not decode them. All eight bytes are zero in all 68 chunk headers. The `+8` accesses in `0x10073430` are to in-memory resource nodes while it links the resource tree, not to these input header bytes. Their purpose is unverified.

### payloadByte

This field represents one byte of the variable payload, which starts at chunk offset `0x10`. `0x10071E00` copies the complete chunk, including this payload, to runtime storage at offset `0x20` without transforming it. Across the 68 chunks, the census counts 6,496 payload bytes with 180 distinct values from `0` through `255`; the most frequent are `0` (2,454), `128` (807), `66` (506), `255` (395), and `140` (100). No meaning or later use for individual payload bytes is established.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`68` of `68` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunk5EHeader` | once per type-0x5E chunk header | 68 | 68 |
| `ResourceChunk5EPayloadByte` | repeated after the 0-byte payload prefix (as many as fit) | 6,496 | 68 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `copiedHeaderBytes0To3` | `uint8_t[4]` | +0x00 | widely variable | 36 distinct; element values 32 (0x20) .. 122 (0x7A); most common `70726F6D` ×5, `73616D6F` ×4, `73656C32` ×4 |
| `typeAndLength` | `uint32_t` | +0x04 | small set (2 values) | `862 (0x35E)` ×2, `990 (0x3DE)` ×66; every value a multiple of 2; bits set: 1, 2, 3, 4, 6, 7, 8, 9 (always set: 1, 2, 3, 4, 6, 8, 9) |
| `copiedHeaderBytes8To15` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `payloadByte` | `uint8_t` | +0x00 | widely variable | 0 .. 255 (0xFF), 180 distinct; most common `0` ×2,454, `128 (0x80)` ×807, `66 (0x42)` ×506, `255 (0xFF)` ×395, `140 (0x8C)` ×100 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `copiedHeaderBytes0To3` | `ResourceChunk5EHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunk5EHeader` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `copiedHeaderBytes8To15` | `ResourceChunk5EHeader` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `payloadByte` | `ResourceChunk5EPayloadByte` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Walk the DAT from offset zero. Each chunk begins with the 16-byte header declared above. Read the little-endian word at offset `+4`; bits 0–6 identify the chunk type, and bits 7–25 give the total chunk length as a count of 16-byte units, including the header. A type-`0x5E` payload begins at `+0x10` and continues to the end of that chunk. The verified type-`0x5E` load path copies these bytes unchanged; it applies no decompression or decryption. The following example extracts type-`0x5E` payloads from `ROM/97/66.DAT`, a file listed on this page:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static void ReadType5E(string path, Action<byte[], byte[]> onChunk)
{
    using var file = File.OpenRead(path);
    var header = new byte[16];
    while (file.Position < file.Length)
    {
        long start = file.Position;
        if (file.Length - start < header.Length)
            throw new InvalidDataException("truncated chunk header");

        file.ReadExactly(header);
        uint word = BinaryPrimitives.ReadUInt32LittleEndian(header.AsSpan(4, 4));
        long chunkBytes = (long)((word >> 7) & 0x7FFFF) * 16;
        if (chunkBytes < 16 || chunkBytes > file.Length - start)
            throw new InvalidDataException("invalid chunk length");

        if ((word & 0x7F) == 0x5E)
        {
            var payload = new byte[checked((int)(chunkBytes - 16))];
            file.ReadExactly(payload);
            onChunk((byte[])header.Clone(), payload);
        }
        else
        {
            file.Position = start + chunkBytes;
        }
    }
}

ReadType5E("ROM/97/66.DAT", (header, payload) =>
    Console.WriteLine($"header={Convert.ToHexString(header)} payloadBytes={payload.Length}"));
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10071E00`
<!-- xidats:generated:end readers -->

- `0x100731B0` reads a requested DAT and passes its bytes to the resource-tree reader.
- `0x10073430` walks the chunk chain using the encoded lengths and calls the resource dispatcher for each descriptor.
- `0x10071270` selects the type-`0x5E` resource handler using the low seven type bits.
- `0x10071E00` copies the full encoded chunk length from the descriptor into runtime storage, beginning at offset `0x20`.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 1316 | `ROM/97/66.DAT` | 513472 | unknown |
| 1317 | `ROM/97/67.DAT` | 562160 | unknown |
| 1318 | `ROM/97/68.DAT` | 511456 | unknown |
| 1319 | `ROM/97/69.DAT` | 668320 | unknown |
| 1320 | `ROM/97/70.DAT` | 924768 | unknown |
| 1321 | `ROM/97/71.DAT` | 648480 | unknown |
| 1322 | `ROM/97/72.DAT` | 772496 | unknown |
| 1323 | `ROM/97/73.DAT` | 782416 | unknown |
| 1325 | `ROM/159/51.DAT` | 1294336 | unknown |
| 1328 | `ROM/313/64.DAT` | 670272 | unknown |
| 1330 | `ROM/363/22.DAT` | 1059344 | unknown |
| 2072 | `ROM/125/73.DAT` | 1130880 | unknown |
| 2079 | `ROM/123/10.DAT` | 874704 | unknown |
| 2080 | `ROM/119/76.DAT` | 567312 | unknown |
| 2091 | `ROM/97/86.DAT` | 514432 | unknown |
| 2092 | `ROM/159/41.DAT` | 562160 | unknown |
| 2093 | `ROM/119/58.DAT` | 511456 | unknown |
| 2094 | `ROM/119/59.DAT` | 675456 | unknown |
| 2095 | `ROM/119/60.DAT` | 924768 | unknown |
| 2096 | `ROM/119/61.DAT` | 648640 | unknown |
| 2097 | `ROM/119/62.DAT` | 772656 | unknown |
| 2098 | `ROM/119/63.DAT` | 718976 | unknown |
| 2278 | `ROM/142/99.DAT` | 166288 | unknown |
| 2295 | `ROM/156/50.DAT` | 393040 | unknown |
| 2371 | `ROM3/10/30.DAT` | 325632 | unknown |
| 2372 | `ROM3/10/31.DAT` | 1194176 | unknown |
| 2373 | `ROM3/10/32.DAT` | 3695280 | unknown |
| 2445 | `ROM/259/14.DAT` | 1294384 | unknown |
| 2460 | `ROM3/10/45.DAT` | 3115120 | unknown |
| 2506 | `ROM/152/61.DAT` | 343952 | unknown |
| 2566 | `ROM/156/32.DAT` | 2390096 | unknown |
| 2608 | `ROM/159/82.DAT` | 848016 | unknown |
| 2777 | `ROM3/8/29.DAT` | 179488 | unknown |
| 51817 | `ROM4/1/122.DAT` | 371536 | unknown |
| 52500 | `ROM/258/48.DAT` | 1187648 | unknown |
| 52521 | `ROM/207/10.DAT` | 1187584 | unknown |
| 52522 | `ROM/213/28.DAT` | 1189152 | unknown |
| 52620 | `ROM/250/54.DAT` | 232784 | unknown |
| 52696 | `ROM/239/65.DAT` | 276464 | unknown |
| 52700 | `ROM/257/71.DAT` | 276464 | unknown |
| 52701 | `ROM/259/0.DAT` | 276464 | unknown |
| 52714 | `ROM/302/65.DAT` | 209168 | unknown |
| 52749 | `ROM/335/77.DAT` | 452464 | unknown |
| 52752 | `ROM/343/3.DAT` | 528016 | unknown |
| 52761 | `ROM/343/12.DAT` | 404384 | unknown |
| 52762 | `ROM/343/13.DAT` | 374800 | unknown |
| 52763 | `ROM/343/14.DAT` | 698144 | unknown |
| 52906 | `ROM/363/59.DAT` | 1247472 | unknown |
| 52916 | `ROM9/1/21.DAT` | 1836096 | unknown |
| 52922 | `ROM9/1/27.DAT` | 1123536 | unknown |

18 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 817d1107dee918b875d33026a4614fed362f24ccdc417d87b17b1ea57a1f2e40 -->
