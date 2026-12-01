# `Chunk_45`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `33959` files, ids `1300..109399` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 33959 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00` |
<!-- xidats:generated:end info -->

## Description

Type `0x45` chunks occur inside Resource DAT files. The load path at `0x100731B0` reads a requested DAT and passes it to `0x10073430`, which walks the chunk chain and sends each chunk to `0x10071270`. The dispatcher has no dedicated case for `0x45`, so it creates a generic resource entry and passes the chunk to `0x10071E00`, which copies the declared bytes unchanged. The catalogue lists 33,959 files containing this type. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Which game subsystem requests them and when is unverified.

## Layout

| Setting | Bytes |
|---|---|
| chunk-header-size | 16 |

```cpp
struct Chunk45Header {
    char header_tag[4];
    uint32_t type_and_length;
    uint8_t header_extension[8];
};

struct Chunk45Body {
    uint8_t body_bytes[16];
};
```

The header is 16 bytes. The chunk body immediately follows it and occupies `chunk_length - 16` bytes, where `chunk_length = ((type_and_length >> 7) & 0x7FFFF) * 16`. Its internal structure is unverified.

## Fields

The census covers all 34,749 type-`0x45` chunks in the 33,959 catalogued files.

### header_tag

Four bytes at chunk offset `0x00`. The census found `inf1` 32 times, `inf2` 6 times, `inf3` 3 times, `info` 34,669 times and `moun` 39 times. `0x10071E00` copies these bytes with the chunk; their meaning and any later use are unverified.

### type_and_length

The little-endian word at offset `0x04` is `325 (0x145)` in every chunk. `0x10071270` masks bits `0..6` to select the resource type and uses bits `7..25` to size its allocation. `0x10073430` uses the same length bits to advance to the next chunk, and `0x10071E00` uses them to determine the copy length. The value selects type `0x45` and a total size of 32 bytes, in units of 16 bytes. The meaning of bits `26..31` is unverified.

### header_extension

Eight bytes at offset `0x08`, all zero in the census. `0x10071E00` copies them with the chunk; their meaning and any later use are unverified.

### body_bytes

The 16 bytes following the header are copied unchanged by `0x10071E00`. The census found 434 distinct byte sequences, with individual bytes ranging from 0 to 255. The three most common sequences are `FFFFFFFFFF007DFFFFFFFFFFFFFFFFFF` (8,132), `FF0101FFFFFFFFFFFFFFFFFFFFFFFFFF` (3,131), and `FFFFFFFFFFFFFFFFFF02FFFFFFFFFFFF` (2,509). Their internal structure, meaning and any later use are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`33,959` of `33,959` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk45Header` | once per type-0x45 chunk header | 34,749 | 33,959 |
| `Chunk45Body` | repeated after the 0-byte payload prefix (as many as fit) | 34,749 | 33,959 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `header_tag` | `char[4]` | +0x00 | small set (5 values) | `"inf1"` ×32, `"inf2"` ×6, `"inf3"` ×3, `"info"` ×34,669, `"moun"` ×39 |
| `type_and_length` | `uint32_t` | +0x04 | constant | `325 (0x145)` |
| `header_extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `body_bytes` | `uint8_t[16]` | +0x00 | widely variable | 434 distinct; element values 0 .. 255 (0xFF); most common `FFFFFFFFFF007DFFFFFFFFFFFFFFFFFF` ×8,132, `FF0101FFFFFFFFFFFFFFFFFFFFFFFFFF` ×3,131, `FFFFFFFFFFFFFFFFFF02FFFFFFFFFFFF` ×2,509 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `header_tag` | `Chunk45Header` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `Chunk45Header` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `header_extension` | `Chunk45Header` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `body_bytes` | `Chunk45Body` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the 32-bit word at offset `4`, take its low seven bits as the type, and compute the full chunk length from bits `7..25` in 16-byte units. The resource walker advances by that length. For type `0x45`, the dispatcher uses its generic path; `0x10071E00` copies the full chunk, including the header, without changing its bytes. No type-specific decompression or decryption occurs in this path. Any later interpretation of the copied body is unverified.

This C# example walks a resource file and returns each type-`0x45` chunk as raw bytes. It leaves the body's meaning open.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static class Chunk45Reader
{
    public static void ReadResource(byte[] file, Action<byte[]> onChunk45)
    {
        for (int offset = 0; offset < file.Length;)
        {
            if (file.Length - offset < 16)
                throw new InvalidDataException("short chunk header");

            uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(offset + 4, 4));
            int length = (int)(((word >> 7) & 0x7FFFF) * 16);
            if (length < 16 || length > file.Length - offset)
                throw new InvalidDataException("invalid chunk length");

            if ((word & 0x7F) == 0x45)
                onChunk45(file.AsSpan(offset, length).ToArray());

            offset += length;
        }
    }
}
```

## Readers

The verified path is:

- `0x100731B0` reads a requested DAT and sends its bytes to the resource walker.
- `0x10073430` walks the chunk chain and dispatches each chunk.
- `0x10071270` routes type `0x45` through the generic resource path.
- `0x10071E00` copies the declared chunk bytes, including the header, unchanged.

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10071E00`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 1300 | `ROM/3/2.DAT` | 543424 | unknown |
| 1304 | `ROM/3/2.DAT` | 543424 | unknown |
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
| 1360 | `ROM/3/34.DAT` | 241872 | unknown |
| 1361 | `ROM/3/35.DAT` | 277728 | unknown |
| 1362 | `ROM/3/36.DAT` | 256896 | unknown |
| 1363 | `ROM/3/37.DAT` | 265024 | unknown |
| 1364 | `ROM/3/38.DAT` | 325024 | unknown |
| 1365 | `ROM/3/39.DAT` | 231856 | unknown |
| 1366 | `ROM/3/40.DAT` | 226128 | unknown |
| 1367 | `ROM/3/41.DAT` | 307376 | unknown |
| 1368 | `ROM/3/42.DAT` | 263600 | unknown |
| 1369 | `ROM/3/43.DAT` | 283936 | unknown |
| 1370 | `ROM/3/44.DAT` | 270288 | unknown |
| 1371 | `ROM/3/45.DAT` | 218592 | unknown |
| 1372 | `ROM/3/46.DAT` | 184544 | unknown |
| 1373 | `ROM/3/47.DAT` | 191712 | unknown |
| 1374 | `ROM/3/48.DAT` | 352080 | unknown |
| 1375 | `ROM/3/49.DAT` | 147936 | unknown |
| 1376 | `ROM/3/50.DAT` | 189408 | unknown |

33909 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 284ffc1b32d58ac289392ae7b370c0fbf3450c6ba1840cc13c51d741884686c0 -->
