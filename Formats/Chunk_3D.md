# `Chunk_3D`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `37224` files, ids `0..109443` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 37224 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00`<br>`0x10036B90`<br>`0x10038330`<br>`0x10246030`<br>`0x10036770`<br>`0x1005E640`<br>`0x1005E650` |
<!-- xidats:generated:end info -->

## Description

A `Chunk_3D` entry is a sound-effect resource, identified by type `0x3D` in the resource-container files. The chunk dispatcher `0x10071270` reads the type bits, allocates a resource sized for this payload and installs the type's handler table; `0x10071E00` then copies the complete chunk, header included, into that resource. In every recorded chunk the payload begins with the five bytes `SeSep`. The playback path `0x10038330` reads the sound number at payload `+8`, treats `2239` and `2063` specially, and forwards the payload to `0x10246030`, which tests the `SeSep` prefix and queues the sound; `0x10036B90` reads the same sound number to clear a global flag. The census covers 37,224 catalogue files that contain 185,707 type-`0x3D` chunks. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Which game events request these sounds remains unverified.

## Layout

All integers are little endian. The first structure is the common 16-byte resource-chunk header; the second is the fixed 16-byte prefix of the type-`0x3D` payload, which begins 16 bytes after the chunk start.

| Layout parameter | Bytes / field |
|---|---:|
| **chunk-header-size** | `16` |
| **header-size** | `16` |

```cpp
struct ResourceChunkHeader {
    char name[4];
    uint32_t type_length_word;
    uint8_t header_extension[8];
};
struct Chunk3DPayloadHeader {
    char signature[8];
    uint32_t soundId;
    uint32_t playbackFlags;
};
```

The fixed 16-byte payload prefix is followed by the rest of the chunk, which continues to the boundary given by the length field. `0x10071E00` copies the complete chunk (header and payload) into its resource object with a plain dword/byte copy sized by the encoded length, so the payload prefix sits at object offset `0x30`. No listed reader decodes the bytes after the prefix: when the first five bytes are `SeSep`, `0x10246030` passes only `soundId` to the sound manager, and otherwise it queues the payload pointer; the content, role and any encoding of those bytes are **unverified**.

## Fields

### `name`

Four bytes at chunk offset 0, a chunk tag. The census records 2,902 distinct values; its element values span 45 (`0x2D`) .. 122 (`0x7A`), and the most common are `skaz` (17,259 chunks), `shit` (17,248) and `sinr` (8,308). The client selects the resource by the chunk type alone; `0x10071E00` copies this tag with the rest of the chunk, and no listed reader interprets it. Its meaning is **unverified**.

### `type_length_word`

Little-endian 32-bit word at chunk offset 4. Bits 0–6 hold the chunk type (`0x3D`); bits 7–25 hold the complete chunk length in 16-byte units, header included: `((word >> 7) & 0x7FFFF) * 16`. The census proves the relation `type_length_word = 8 × chunk length in bytes + 61` and `= 8 × payload length in bytes + 189` in every record. Its 111 distinct values span 573 (`0x23D`) .. 23,869 (`0x5D3D`); the most common are 1,213 (`0x4BD`, 26,288 chunks) and 1,341 (`0x53D`, 25,099). Bits 26–31 are zero in every record. `0x10071270` masks the low seven bits to select the type handler and computes the resource size from the length; `0x10071E00` shifts the word right by 7 and multiplies by 16 to obtain the byte count it copies; `0x10073430` reads the same word at each chunk and adds the encoded length to the chunk pointer to reach the next chunk.

### `header_extension`

Eight bytes at chunk offset 8. The census classifies all eight bytes as always zero across the 185,707 type-`0x3D` chunk headers. `0x10071E00` copies them with the complete chunk; no listed reader interprets them, so their meaning is **unverified**.

### `signature`

Eight bytes at payload offset 0. The first five spell `SeSep` and bytes 5 and 6 are spaces; byte 7 takes five census values: `0x00` (185,209 chunks, shown as `SeSep  ` NUL-padded), `0x14` (467), `0x28` (24, shown as `SeSep  (`), `0x0A` (5) and `0x1E` (2). `0x10246030` compares the first five bytes with the string `SeSep`; on a match it passes the sound number from `soundId` with command value 2, otherwise it passes the payload pointer with command value 1. No listed reader examines bytes 5–7, so their meaning is **unverified**.

### `soundId`

Little-endian 32-bit sound number at payload offset 8 (object offset `0x38`). The census records 10,037 distinct values spanning 1 .. 564,016 (`0x89B30`); the most common are 6,029 (`0x178D`, 7,807 chunks) and 6,028 (`0x178C`, 7,774). `0x10038330` reads it, compares it with `2239` (`0x8BF`) and `2063` (`0x80F`), and special-cases those two; `0x10036B90` compares the same two values and clears a global flag; `0x1005E640` returns it unchanged; `0x10246030` reads it again when the signature matches.

### `playbackFlags`

Little-endian 32-bit flag word at payload offset 12 (object offset `0x3C`). The census records 444 distinct values spanning 44 (`0x2C`) .. 2,147,486,068 (`0x80000974`); every value is a multiple of 4, and bits 2–11 and 31 are the bits that occur. The most common are 112 (`0x70`, 13,028 chunks) and 188 (`0xBC`, 9,806). `0x1005E650` shifts the word right by 31 and returns bit 31, and `0x10057FB0` calls it and branches on the returned bit in its sound-update logic. `0x10036770` returns true when a predicate on the object at `+0xFC` holds, or when bit 31 of `+0x3C` on the object at `+0x104` is set. These instructions show that bit 31 is tested as a boolean predicate; they do not establish what runtime state it records, so its meaning is **unverified**. The meaning of the remaining bits of this word is also **unverified**.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`37,224` of `37,224` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x3D chunk header | 185,707 | 37,224 |
| `Chunk3DPayloadHeader` | once per type-0x3D chunk payload | 185,707 | 37,224 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `name` | `char[4]` | +0x00 | widely variable | 2,902 distinct; element values 45 (0x2D) .. 122 (0x7A); most common `"skaz"` ×17,259, `"shit"` ×17,248, `"sinr"` ×8,308 |
| `type_length_word` | `uint32_t` | +0x04 | widely variable | 573 (0x23D) .. 23869 (0x5D3D), 111 distinct; most common `1213 (0x4BD)` ×26,288, `1341 (0x53D)` ×25,099, `1085 (0x43D)` ×24,566, `1469 (0x5BD)` ×23,582, `1725 (0x6BD)` ×17,427 |
| `header_extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `signature` | `char[8]` | +0x00 | small set (5 values) | `"SeSep  " (NUL-padded)` ×185,209, `"SeSep  ("` ×24, `536553657020200A` ×5, `5365536570202014` ×467, `536553657020201E` ×2 |
| `soundId` | `uint32_t` | +0x08 | widely variable | 1 .. 564016 (0x89B30), 10,037 distinct; most common `6029 (0x178D)` ×7,807, `6028 (0x178C)` ×7,774, `6065 (0x17B1)` ×3,920, `6066 (0x17B2)` ×3,902, `6042 (0x179A)` ×3,306 |
| `playbackFlags` | `uint32_t` | +0x0C | bounded range | 44 (0x2C) .. 2147486068 (0x80000974), 444 distinct; every value a multiple of 4; bits set: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 31; most common `112 (0x70)` ×13,028, `188 (0xBC)` ×9,806, `136 (0x88)` ×8,884, `120 (0x78)` ×8,648, `148 (0x94)` ×7,800 |

Relations found in every record:

- `type_length_word` = 8 × the chunk length in bytes (header included) + 61 in every record.
- `type_length_word` = 8 × the chunk payload length in bytes + 189 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `name` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `type_length_word` | `ResourceChunkHeader` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `header_extension` | `ResourceChunkHeader` | `0x10038330` (+0x8 at 0x1003838B); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF); `0x10246030` (+0x8 at 0x10246067) |
| `signature` | `Chunk3DPayloadHeader` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE) |
| `soundId` | `Chunk3DPayloadHeader` | `0x10038330` (+0x8 at 0x1003838B); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF); `0x10246030` (+0x8 at 0x10246067) |
| `playbackFlags` | `Chunk3DPayloadHeader` | `0x10071270` (+0x1C from the chunk start at 0x1007186F) |

Readers decoded: `0x10036770`, `0x10036B90`, `0x10038330`, `0x1005E640`, `0x1005E650`, `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`, `0x10246030`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The chunk header and payload prefix are stored plainly: `0x10071E00` copies a chunk with a straight dword/byte copy sized by the encoded length, with no unpacking step. Read the file from offset 0 as a chunk chain: each 16-byte header holds a word at `+4` that gives `type = word & 0x7F` and `length = ((word >> 7) & 0x7FFFF) * 16`; advance by `length` to the next chunk. In a type-`0x3D` chunk the 16-byte payload prefix follows immediately, holding `signature`, `soundId` and `playbackFlags`; the remaining bytes run to the chunk boundary. No listed reader decodes those remaining bytes: the `SeSep` path queues only the sound id and the other path queues the payload pointer, so their content and any encoding are **unverified**. The sample below reads every type-`0x3D` header in `ROM/0/0.DAT`:

```c
#include <stdint.h>
#include <stdio.h>

static uint32_t read_le32(const unsigned char *p) {
    return (uint32_t)p[0] | ((uint32_t)p[1] << 8) |
           ((uint32_t)p[2] << 16) | ((uint32_t)p[3] << 24);
}

int main(int argc, char **argv) {
    FILE *f = argc == 2 ? fopen(argv[1], "rb") : NULL;
    unsigned char header[16], prefix[16];
    long end, pos = 0;
    if (!f || fseek(f, 0, SEEK_END) || (end = ftell(f)) < 0 || fseek(f, 0, SEEK_SET)) return 1;
    while (pos < end) {
        if (end - pos < 16 || fread(header, 1, 16, f) != 16) return 2;
        uint32_t word = read_le32(header + 4);
        long length = (long)((word >> 7) & 0x7FFFFu) * 16;
        if (length < 16 || length > end - pos) return 3;
        if ((word & 0x7Fu) == 0x3Du) {
            if (length - 16 < 16 || fread(prefix, 1, 16, f) != 16) return 4;
            printf("tag %.4s length %ld signature %.5s sound %u flags 0x%08X\n",
                   (const char *)header, length, (const char *)prefix,
                   read_le32(prefix + 8), read_le32(prefix + 12));
            if (fseek(f, length - 32, SEEK_CUR)) return 5;
        } else if (fseek(f, length - 16, SEEK_CUR)) {
            return 6;
        }
        pos += length;
    }
    fclose(f);
    return pos == end ? 0 : 7;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10071E00`
- `0x10036B90`
- `0x10038330`
- `0x10246030`
- `0x10036770`
- `0x1005E640`
- `0x1005E650`
<!-- xidats:generated:end readers -->

- `0x100731B0` opens the resource file and passes its bytes to the chunk walker.
- `0x10073430` walks the chunks that follow a type-1 record header: it reads each chunk's type and length bits at `+4`, creates the matching resource through `0x10071270`, links it under the active record (a type-1 chunk opens a nested record and a type-0 chunk closes one), and advances by the encoded length.
- `0x10071270` reads the type and length bits and, for type `0x3D`, allocates the resource and installs its handler table.
- `0x10071E00` copies the complete chunk, header and payload, into the resource object.
- `0x10038330` reads the sound number at payload `+8`, special-cases `2239` and `2063`, and forwards the payload to `0x10246030`.
- `0x10246030` compares the first five payload bytes with `SeSep` and queues the sound.
- `0x10036B90` reads the sound number and clears a global flag for the same two special ids.
- `0x10036770` returns true when a predicate on the object at `+0xFC` holds or when bit 31 of `+0x3C` on the object at `+0x104` is set.
- `0x1005E640` returns the sound number from object `+0x38`.
- `0x1005E650` returns bit 31 of the flags from object `+0x3C`.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 361 | `ROM/1/50.DAT` | 933280 | unknown |
| 362 | `ROM/1/51.DAT` | 1402336 | unknown |
| 363 | `ROM/1/52.DAT` | 730304 | unknown |
| 364 | `ROM/1/53.DAT` | 1390288 | unknown |
| 365 | `ROM/1/54.DAT` | 1384576 | unknown |
| 366 | `ROM/1/55.DAT` | 1375664 | unknown |
| 367 | `ROM/1/56.DAT` | 908432 | unknown |
| 368 | `ROM/1/57.DAT` | 1140640 | unknown |
| 369 | `ROM/1/58.DAT` | 1097312 | unknown |
| 372 | `ROM/0/40.DAT` | 1299696 | unknown |
| 373 | `ROM/0/40.DAT` | 1299696 | unknown |
| 381 | `ROM/1/68.DAT` | 1450608 | unknown |
| 382 | `ROM/1/69.DAT` | 1451728 | unknown |
| 383 | `ROM/1/70.DAT` | 1506016 | unknown |
| 384 | `ROM/1/71.DAT` | 1386160 | unknown |
| 385 | `ROM/1/72.DAT` | 1239360 | unknown |
| 386 | `ROM/1/73.DAT` | 1290592 | unknown |
| 387 | `ROM/1/74.DAT` | 1256944 | unknown |
| 388 | `ROM/1/23.DAT` | 1002272 | unknown |
| 389 | `ROM/1/45.DAT` | 696896 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 392 | `ROM9/0/2.DAT` | 2091648 | unknown |
| 399 | `ROM/1/81.DAT` | 1142944 | unknown |
| 400 | `ROM/1/82.DAT` | 1263024 | unknown |
| 401 | `ROM/1/83.DAT` | 1395712 | unknown |
| 402 | `ROM/1/84.DAT` | 1133792 | unknown |
| 404 | `ROM/1/86.DAT` | 703296 | unknown |
| 409 | `ROM/1/91.DAT` | 785040 | unknown |
| 412 | `ROM/0/40.DAT` | 1299696 | unknown |
| 413 | `ROM/0/40.DAT` | 1299696 | unknown |
| 414 | `ROM/0/40.DAT` | 1299696 | unknown |
| 424 | `ROM/0/40.DAT` | 1299696 | unknown |
| 425 | `ROM/0/40.DAT` | 1299696 | unknown |
| 429 | `ROM/1/106.DAT` | 1569184 | unknown |
| 434 | `ROM/0/40.DAT` | 1299696 | unknown |
| 435 | `ROM/1/111.DAT` | 1511968 | unknown |
| 436 | `ROM/1/112.DAT` | 1475232 | unknown |
| 437 | `ROM/1/113.DAT` | 1580624 | unknown |
| 438 | `ROM/1/114.DAT` | 1356064 | unknown |
| 439 | `ROM/1/115.DAT` | 1473360 | unknown |
| 440 | `ROM/1/116.DAT` | 1471488 | unknown |
| 441 | `ROM/1/117.DAT` | 1448368 | unknown |
| 442 | `ROM/1/118.DAT` | 1445824 | unknown |
| 443 | `ROM/1/119.DAT` | 1458832 | unknown |
| 444 | `ROM/1/120.DAT` | 1558288 | unknown |

37174 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked c6c08f4914d36659fd1ead2a689cc4332faf4d8e19329104832c71863dc074c5 -->
