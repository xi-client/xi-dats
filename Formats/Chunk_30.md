# `Chunk_30`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `20` files, ids `1..56166` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 20 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00` |
<!-- xidats:generated:end info -->

## Description

This page covers Resource chunks whose low seven type bits are `0x30` (48). The September client recognizes this type and creates a resource object for it. The catalogue lists 20 files with this type. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The game feature that requests these files and its load time are unverified. In the inspected client path, the chunk is copied as raw bytes; its body has no verified application-level meaning.

## Layout

```cpp
#pragma pack(push, 1)
struct Chunk30Header {
    uint8_t copiedHeaderPrefix[4];    // +0x00
    uint32_t typeAndLength;           // +0x04
    uint8_t copiedHeaderSuffix[8];    // +0x08
};                                   // 16 bytes
struct Chunk30BodyByte {
    uint8_t bodyByte;                 // repeated from payload offset +0x00
};
#pragma pack(pop)
```

The body begins at chunk offset `0x10` and continues to the encoded chunk end. It is variable-length data, represented above as a sequence of raw bytes because no inner field boundaries are read by the type-`0x30` path.

<!-- | chunk-header-size | 16 | -->

## Fields

### copiedHeaderPrefix

Four bytes at chunk offset `0x00`. The client never interprets these as separate fields in `0x10071270` or `0x10073430`; `0x10071E00` copies them with the complete chunk. Across all 2,603 chunks in the 20 files, these bytes form 466 distinct values; individual bytes range from 32 (`0x20`) to 122 (`0x7A`). The most common values are `70746335` ×12, `72616365` ×12, and `63687333` ×8. Their meaning is unverified.

### typeAndLength

Little-endian unsigned 32-bit word at chunk offset `0x04`. `0x10071270` masks bits `0..6` to select the resource type and dispatches the value `48` (`0x30`) to this resource path. Bits `7..25` encode the complete chunk size in 16-byte units, including the 16-byte header; `0x10073430` uses that size to advance to the next chunk, and `0x10071E00` uses it to copy the chunk. Across all 2,603 chunks, the census found 80 distinct words from 944 (`0x3B0`) to 45,616 (`0xB230`); every word is a multiple of 16, bits `4` and `5` are always set, bits `7..15` also occur, and bits `26..31` are zero. The most common words are `944 (0x3B0)` ×506, `1072 (0x430)` ×226, `2608 (0xA30)` ×174, `6192 (0x1830)` ×174, and `2096 (0x830)` ×162. The upper six bits have no verified meaning.

### copiedHeaderSuffix

Eight bytes at chunk offsets `0x08..0x0F`. The type-`0x30` factory at `0x10071270` does not interpret these bytes; `0x10071E00` copies them with the full chunk. All eight bytes are zero in all 2,603 chunk headers. Their meaning is unverified.

### bodyByte

One raw byte at a time from the variable body beginning at chunk offset `0x10`; the sequence ends at the total chunk length. `0x10071E00` copies every body byte with the complete chunk, and the listed type-`0x30` path does not decode this sequence. Across all 1,163,840 body bytes in the 20 files, every byte value from 0 to 255 occurs (256 distinct values); the most common are `0` ×482,593, `32 (0x20)` ×110,787, `2` ×43,970, `1` ×37,799, and `110 (0x6E)` ×35,102. Its application-level meaning is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`20` of `20` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk30Header` | once per type-0x30 chunk header | 2,603 | 20 |
| `Chunk30BodyByte` | repeated after the 0-byte payload prefix (as many as fit) | 1,163,840 | 20 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `copiedHeaderPrefix` | `uint8_t[4]` | +0x00 | widely variable | 466 distinct; element values 32 (0x20) .. 122 (0x7A); most common `70746335` ×12, `72616365` ×12, `63687333` ×8 |
| `typeAndLength` | `uint32_t` | +0x04 | bounded range | 944 (0x3B0) .. 45616 (0xB230), 80 distinct; every value a multiple of 16; bits set: 4, 5, 7, 8, 9, 10, 11, 12, 13, 14, 15 (always set: 4, 5); most common `944 (0x3B0)` ×506, `1072 (0x430)` ×226, `2608 (0xA30)` ×174, `6192 (0x1830)` ×174, `2096 (0x830)` ×162 |
| `copiedHeaderSuffix` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `bodyByte` | `uint8_t` | +0x00 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `0` ×482,593, `32 (0x20)` ×110,787, `2` ×43,970, `1` ×37,799, `110 (0x6E)` ×35,102 |

Relations found in every record:

- `typeAndLength` = 8 × the chunk length in bytes (header included) + 48 in every record.
- `typeAndLength` = 8 × the chunk payload length in bytes + 176 in every record.
- `typeAndLength` = 8 × the record count + 176 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `copiedHeaderPrefix` | `Chunk30Header` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `Chunk30Header` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `copiedHeaderSuffix` | `Chunk30Header` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `bodyByte` | `Chunk30BodyByte` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the 16-byte header first. Interpret the 32-bit word at offset `0x04` as little-endian, take the type from its low seven bits, and compute the total chunk size as `((word >> 7) & 0x7FFFF) * 16`. That size includes the header. For type `0x30`, retain bytes `0x10` through the end as opaque body data. The inspected client path does not decrypt, decompress, or decode that body.

This example walks a real catalogued file and yields each type-`0x30` chunk unchanged:

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static IEnumerable<byte[]> ReadType30Chunks(Stream input)
{
    byte[] header = new byte[16];
    while (input.Position < input.Length)
    {
        input.ReadExactly(header);
        uint word = BinaryPrimitives.ReadUInt32LittleEndian(header.AsSpan(4, 4));
        int chunkBytes = checked((int)(((word >> 7) & 0x7FFFF) * 16));
        if (chunkBytes < 16)
            throw new InvalidDataException("Invalid resource chunk length.");

        byte[] chunk = new byte[chunkBytes];
        header.CopyTo(chunk, 0);
        input.ReadExactly(chunk.AsSpan(16));
        if ((word & 0x7F) == 0x30)
            yield return chunk;
    }
}

string datRoot = args[0];
using var file = File.OpenRead(Path.Combine(datRoot, "ROM", "108", "93.DAT"));
foreach (byte[] chunk in ReadType30Chunks(file))
{
    ReadOnlySpan<byte> body = chunk.AsSpan(16);
    Console.WriteLine($"type 0x30 body bytes: {body.Length}");
}
```

## Readers

All addresses below refer to the September image (SHA-256 `471011C89E65DB0FC3E9AD21C9A8BF6E086E0E7C5C86DDDEC0B37BA3C5E28A7F`).

- `0x100731B0`: reads a requested DAT resource and passes its bytes to the chunk walker.
- `0x10073430`: walks the chunk chain using the encoded lengths and dispatches each chunk.
- `0x10071270`: selects the resource handler from the low seven type bits; case 48 selects the type-`0x30` resource object.
- `0x10071E00`: copies the entire encoded chunk, including its header, into the resource object's data area.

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
| 1 | `ROM/0/1.DAT` | 3753968 | unknown |
| 2 | `ROM/0/2.DAT` | 339696 | unknown |
| 78 | `ROM/118/111.DAT` | 4060608 | unknown |
| 79 | `ROM/118/112.DAT` | 416016 | unknown |
| 92 | `ROM/216/123.DAT` | 94160 | unknown |
| 39532 | `ROM/91/15.DAT` | 3941456 | unknown |
| 39533 | `ROM/91/16.DAT` | 1342800 | unknown |
| 39534 | `ROM/108/93.DAT` | 131552 | unknown |
| 39535 | `ROM/108/94.DAT` | 131552 | unknown |
| 39536 | `ROM/108/95.DAT` | 131552 | unknown |
| 39537 | `ROM/108/96.DAT` | 131552 | unknown |
| 39538 | `ROM/108/97.DAT` | 131552 | unknown |
| 39539 | `ROM/108/98.DAT` | 131552 | unknown |
| 39540 | `ROM/108/99.DAT` | 262624 | unknown |
| 39541 | `ROM/119/50.DAT` | 1358496 | unknown |
| 39542 | `ROM/119/51.DAT` | 4286240 | unknown |
| 55745 | `ROM/176/74.DAT` | 1350432 | unknown |
| 55746 | `ROM/176/75.DAT` | 4045984 | unknown |
| 56165 | `ROM/178/13.DAT` | 1344736 | unknown |
| 56166 | `ROM/178/14.DAT` | 4017008 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
