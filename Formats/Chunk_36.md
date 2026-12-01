# `Chunk_36`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `22` files, ids `356..83809` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 22 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00` |
<!-- xidats:generated:end info -->

## Description

Type `0x36` is a chunk in the resource-container stream. The client loader at `0x100731B0` reads requested DAT files and passes the bytes to `0x10073430`, which walks the stream and sends each chunk to `0x10071270`. That routine sends type `0x36` through its generic default path and the descriptor loader at `0x10071E00` copies the encoded chunk bytes into the resource object. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. What requests the 22 files with this chunk and when is unknown.

## Layout

```cpp
struct Chunk36Header {
    uint8_t name[4];
    uint32_t type_and_length;
    uint8_t header_extension[8];
};

struct Chunk36PayloadUnit {
    uint8_t bytes[16];
};
```

| Setting | Bytes |
|---|---:|
| **chunk-header-size** | `16` |

The first structure is the 16-byte resource-container header. The payload is a variable-length sequence of 16-byte units because the encoded chunk length uses 16-byte units. This segmentation describes the stored bytes; it does not establish a separate record meaning. The client copies the complete descriptor without a type-specific decode.

## Fields

### `name`

Four bytes at chunk offset `0x00`. `0x10071E00` copies them with the full descriptor; the type `0x36` path does not interpret them, so their meaning is unverified. Across all 22 headers, the census finds 12 byte sequences: `5F323830` ×1, `5F353430` ×1, `5F353431` ×1, `5F353434` ×1, `5F353539` ×1, `5F353933` ×1, `5F373230` ×4, `6D5F6164` ×1, `6D5F6261` ×6, `6D5F6A75` ×1, `6D5F7361` ×2, and `6D5F7769` ×2.

### `type_and_length`

The little-endian 32-bit word at offset `0x04`. `0x10073430` uses its encoded length to advance through the chunk chain, while `0x10071270` dispatches on its low seven type bits; `0x36` takes the generic default path. `0x10071E00` uses the encoded length when copying the descriptor. The census finds `0x4B6` ×19, `0x6B6` ×1, `0x12B6` ×1, and `0x2AB6` ×1, encoding total chunk lengths of 144 bytes ×19, 208 bytes ×1, 592 bytes ×1, and 1,360 bytes ×1.

### `header_extension`

Eight bytes at chunk offset `0x08`. `0x10071E00` copies them with the descriptor; the type `0x36` path does not interpret them. Every one of the 22 headers has eight zero bytes here. The `+8` reads attributed to `0x10073430` in the generated census are linked-list node accesses after descriptor dispatch, not reads of this header field.

### `bytes`

Sixteen uninterpreted bytes per payload unit. `0x10071E00` copies the complete encoded descriptor; no listed reader interprets these bytes individually, so their meaning is unverified. Across all 284 units, the census finds 102 sequences; the most common are 16 zero bytes ×53, `30000000000000000000000000000000` ×22, and `52494400060000000000000000000000` ×22. Byte values range from 0 through 255.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`22` of `22` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk36Header` | once per type-0x36 chunk header | 22 | 22 |
| `Chunk36PayloadUnit` | repeated after the 0-byte payload prefix (as many as fit) | 284 | 22 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `name` | `uint8_t[4]` | +0x00 | small set (12 values) | `5F323830` ×1, `5F353430` ×1, `5F353431` ×1, `5F353434` ×1, `5F353539` ×1, `5F353933` ×1, `5F373230` ×4, `6D5F6164` ×1, `6D5F6261` ×6, `6D5F6A75` ×1, `6D5F7361` ×2, `6D5F7769` ×2 |
| `type_and_length` | `uint32_t` | +0x04 | small set (4 values) | `1206 (0x4B6)` ×19, `1718 (0x6B6)` ×1, `4790 (0x12B6)` ×1, `10934 (0x2AB6)` ×1; every value a multiple of 2; bits set: 1, 2, 4, 5, 7, 9, 10, 11, 12, 13 (always set: 1, 2, 4, 5, 7) |
| `header_extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `bytes` | `uint8_t[16]` | +0x00 | widely variable | 102 distinct; element values 0 .. 255 (0xFF); most common `00000000000000000000000000000000` ×53, `30000000000000000000000000000000` ×22, `52494400060000000000000000000000` ×22 |

Relations found in every record:

- `type_and_length` = 8 × the chunk length in bytes (header included) + 54 in every record.
- `type_and_length` = 8 × the chunk payload length in bytes + 182 in every record.
- `type_and_length` = 128 × the record count + 182 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `name` | `Chunk36Header` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `Chunk36Header` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `header_extension` | `Chunk36Header` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `bytes` | `Chunk36PayloadUnit` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Chunks are concatenated in a resource stream. The little-endian word at byte offset `4` encodes the total chunk length in 16-byte units in bits 7 through 25. For type `0x36`, the client takes the generic descriptor path and copies the encoded chunk unchanged; no type-specific unpacking is applied. This example reports each type `0x36` chunk while treating its body as opaque bytes.

```c
#include <stdint.h>
#include <stdio.h>

static uint32_t read_le32(const unsigned char *p) {
    return (uint32_t)p[0] | ((uint32_t)p[1] << 8) |
           ((uint32_t)p[2] << 16) | ((uint32_t)p[3] << 24);
}

int main(int argc, char **argv) {
    FILE *file = argc == 2 ? fopen(argv[1], "rb") : NULL;
    unsigned char header[16];
    long end, at = 0;
    if (!file || fseek(file, 0, SEEK_END) || (end = ftell(file)) < 0 ||
        fseek(file, 0, SEEK_SET)) return 1;
    while (at < end) {
        if (end - at < 16 || fread(header, 1, 16, file) != 16) return 2;
        uint32_t word = read_le32(header + 4);
        long length = (long)((word >> 7) & 0x7FFFFu) * 16;
        if (length < 16 || length > end - at) return 3;
        if ((word & 0x7Fu) == 0x36u)
            printf("type 0x36 at %ld: %ld opaque body bytes\n", at, length - 16);
        if (fseek(file, length - 16, SEEK_CUR)) return 4;
        at += length;
    }
    fclose(file);
    return at == end ? 0 : 5;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10071E00`
<!-- xidats:generated:end readers -->

`0x100731B0` obtains a DAT entry and passes its bytes to the resource-stream reader.

`0x10073430` walks the stream using the encoded chunk lengths and dispatches each descriptor.

`0x10071270` dispatches on the low seven type bits; type `0x36` takes the generic default path.

`0x10071E00` copies the encoded number of bytes from the chunk start into the resource object.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 388 | `ROM/1/23.DAT` | 1002272 | unknown |
| 389 | `ROM/1/45.DAT` | 696896 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 392 | `ROM9/0/2.DAT` | 2091648 | unknown |
| 640 | `ROM3/0/47.DAT` | 6518448 | unknown |
| 641 | `ROM3/0/48.DAT` | 5991504 | unknown |
| 644 | `ROM3/0/51.DAT` | 4754352 | unknown |
| 659 | `ROM4/5/7.DAT` | 5253200 | unknown |
| 693 | `ROM9/6/116.DAT` | 1801616 | unknown |
| 33176 | `ROM/76/14.DAT` | 79264 | unknown |
| 33180 | `ROM/76/18.DAT` | 54240 | unknown |
| 51687 | `ROM/76/14.DAT` | 79264 | unknown |
| 51691 | `ROM/76/18.DAT` | 54240 | unknown |
| 83791 | `ROM/309/10.DAT` | 7957280 | unknown |
| 83806 | `ROM/332/96.DAT` | 284000 | unknown |
| 83807 | `ROM/332/97.DAT` | 294656 | unknown |
| 83808 | `ROM/332/98.DAT` | 254544 | unknown |
| 83809 | `ROM/351/57.DAT` | 1208992 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
