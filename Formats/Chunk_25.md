# `Chunk_25`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `302` files, ids `512..102487` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 302 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00` |
<!-- xidats:generated:end info -->

## Description

Type `0x25` chunks occur inside Resource DAT files. When a resource DAT is requested, `0x100731B0` obtains its bytes and passes them to `0x10073430`, which walks the chunk chain and dispatches each chunk through `0x10071270`. The dispatcher has a dedicated type-`0x25` case; the object's copy slot at `0x10071E00` preserves the complete chunk unchanged.

The catalogue contains 302 files with this chunk type. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Which game subsystem requests them and when is unverified. The payload's purpose is also unverified because the identified reader copies it without interpreting it.

## Layout

| Setting | Value |
|---|---|
| **chunk-header-size** | `16` |
| **record-size** | `1` |

```cpp
struct Chunk25Header {
    uint8_t headerTag[4];
    uint32_t typeAndLength;
    uint8_t headerExtension[8];
};

struct Chunk25PayloadByte {
    uint8_t payloadByte;
};
```

The on-disk header is 16 bytes. `typeAndLength` is a little-endian word: `type = word & 0x7F`, and `chunkLength = ((word >> 7) & 0x7FFFF) * 16`. The length includes the header. The payload starts at offset `0x10` and occupies `chunkLength - 16` bytes. `Chunk25PayloadByte` describes those bytes one at a time for the census; the client does not treat them as logical records.

## Fields

### headerTag

Four bytes at chunk offset `0x00`. The type-`0x25` reader does not inspect these bytes; `0x10071E00` copies them with the complete chunk. Across all 355 type-`0x25` chunks in the catalogue, the census found 117 distinct four-byte values, with element values from `0x20` to `0x7A`. The most common values were `6D703120` (26 chunks), `6D6F7270` (22), and `726E6720` (21). Their meaning is unverified.

### typeAndLength

Little-endian 32-bit word at chunk offset `0x04`. `0x10071270` uses its low seven bits to select type `0x25` and its bits `7..25` to size the resource object; `0x10073430` uses those same bits to advance through the chunk chain; `0x10071E00` uses them as the number of bytes to copy. The encoded length includes the 16-byte header. The high six bits are copied but are not used by these readers. Across all 355 chunks the word had 101 values, from `2213` (`0x8A5`) to `1204901` (`0x1262A5`); the most common were `4773` (`0x12A5`, 22 chunks), `66981` (`0x105A5`, 21), and `76069` (`0x12925`, 18).

### headerExtension

Eight bytes at chunk offset `0x08`. `0x10071E00` copies them with the chunk; the type-`0x25` path does not interpret the source bytes. The `+8` accesses in `0x10073430` are to linked resource nodes, not this on-disk header. All eight bytes were zero in each of the 355 chunks. Any meaning beyond these copied zero bytes is unverified.

### payloadByte

One byte at a time from chunk offset `0x10` through `chunkLength - 1`. `0x10071E00` copies these bytes with the full chunk, and the listed readers do not parse individual payload bytes. The census unit is a byte, not a client record: it covered 3,637,328 bytes from all 355 chunks, found all 256 byte values (`0..255`), and most often found `0` (1,122,332 bytes), `0x80` (329,242), and `0x3F` (213,154). The payload's internal structure and meaning are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`302` of `302` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk25Header` | once per type-0x25 chunk header | 355 | 302 |
| `Chunk25PayloadByte` | repeated after the 0-byte payload prefix (as many as fit) | 3,637,328 | 302 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `headerTag` | `uint8_t[4]` | +0x00 | widely variable | 117 distinct; element values 32 (0x20) .. 122 (0x7A); most common `6D703120` ×26, `6D6F7270` ×22, `726E6720` ×21 |
| `typeAndLength` | `uint32_t` | +0x04 | widely variable | 2213 (0x8A5) .. 1204901 (0x1262A5), 101 distinct; most common `4773 (0x12A5)` ×22, `66981 (0x105A5)` ×21, `76069 (0x12925)` ×18, `31141 (0x79A5)` ×16, `26533 (0x67A5)` ×12 |
| `headerExtension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `payloadByte` | `uint8_t` | +0x00 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `0` ×1,122,332, `128 (0x80)` ×329,242, `63 (0x3F)` ×213,154, `64 (0x40)` ×120,864, `62 (0x3E)` ×109,590 |

Relations found in every record:

- `typeAndLength` = 8 × the chunk length in bytes (header included) + 37 in every record.
- `typeAndLength` = 8 × the chunk payload length in bytes + 165 in every record.
- `typeAndLength` = 8 × the record count + 165 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `headerTag` | `Chunk25Header` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `Chunk25Header` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `headerExtension` | `Chunk25Header` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `payloadByte` | `Chunk25PayloadByte` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All integer fields are little-endian. Starting at file offset zero, read the word at chunk offset `+4`; take `word & 0x7F` as the type and decode the complete chunk length as `((word >> 7) & 0x7FFFF) * 16`. Advance by that length. For type `0x25`, the reader copies the entire chunk, including its header, without changing it. This path applies no type-specific decompression or decryption. The bytes after the 16-byte header have no further verified interpretation.

This C# example walks a Resource DAT file and returns each type-`0x25` chunk as raw bytes:

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static class Chunk25Reader
{
    public static byte[][] Read(byte[] file)
    {
        var chunks = new List<byte[]>();
        for (int offset = 0; offset < file.Length;)
        {
            if (file.Length - offset < 16)
                throw new InvalidDataException("short chunk header");

            uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(offset + 4, 4));
            int length = (int)(((word >> 7) & 0x7FFFF) * 16);
            if (length < 16 || length > file.Length - offset)
                throw new InvalidDataException("invalid chunk length");

            if ((word & 0x7F) == 0x25)
                chunks.Add(file.AsSpan(offset, length).ToArray());

            offset += length;
        }
        return chunks.ToArray();
    }
}
```

## Readers

The verified resource path is:

- `0x100731B0` obtains the bytes of a requested DAT and passes them to the resource parser.
- `0x10073430` walks the chunk chain and dispatches each chunk by its type.
- `0x10071270` selects the type-`0x25` resource object.
- `0x10071E00` copies the declared chunk length, including the header, unchanged.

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
| 512 | `ROM/2/50.DAT` | 1046064 | unknown |
| 1690 | `ROM/97/12.DAT` | 771200 | unknown |
| 2802 | `ROM/10/10.DAT` | 40944 | unknown |
| 2811 | `ROM/10/19.DAT` | 130832 | unknown |
| 2843 | `ROM/10/51.DAT` | 35536 | unknown |
| 2844 | `ROM/10/52.DAT` | 38128 | unknown |
| 2845 | `ROM/10/53.DAT` | 37984 | unknown |
| 2846 | `ROM/10/54.DAT` | 44784 | unknown |
| 2856 | `ROM/10/64.DAT` | 58992 | unknown |
| 2860 | `ROM/10/68.DAT` | 46240 | unknown |
| 2861 | `ROM/10/69.DAT` | 44448 | unknown |
| 2862 | `ROM/10/70.DAT` | 48672 | unknown |
| 2863 | `ROM/10/71.DAT` | 42720 | unknown |
| 2864 | `ROM/10/72.DAT` | 49856 | unknown |
| 2865 | `ROM/10/73.DAT` | 53648 | unknown |
| 2913 | `ROM/10/121.DAT` | 50592 | unknown |
| 2927 | `ROM/11/5.DAT` | 37824 | unknown |
| 2928 | `ROM/11/6.DAT` | 40752 | unknown |
| 2929 | `ROM/11/7.DAT` | 40672 | unknown |
| 2930 | `ROM/11/8.DAT` | 47936 | unknown |
| 2962 | `ROM/11/35.DAT` | 52240 | unknown |
| 2963 | `ROM/11/36.DAT` | 68096 | unknown |
| 2965 | `ROM/172/76.DAT` | 39072 | unknown |
| 2966 | `ROM/172/77.DAT` | 44432 | unknown |
| 2967 | `ROM/172/78.DAT` | 53584 | unknown |
| 2968 | `ROM/172/79.DAT` | 55440 | unknown |
| 2984 | `ROM/11/57.DAT` | 36432 | unknown |
| 2985 | `ROM/11/58.DAT` | 38384 | unknown |
| 2986 | `ROM/11/59.DAT` | 41040 | unknown |
| 2987 | `ROM/11/60.DAT` | 43664 | unknown |
| 2988 | `ROM/11/61.DAT` | 59872 | unknown |
| 2990 | `ROM/11/63.DAT` | 37856 | unknown |
| 2991 | `ROM/11/64.DAT` | 47744 | unknown |
| 2992 | `ROM/11/65.DAT` | 81552 | unknown |
| 2993 | `ROM/11/66.DAT` | 52400 | unknown |
| 3002 | `ROM/11/75.DAT` | 56864 | unknown |
| 3017 | `ROM/11/90.DAT` | 52464 | unknown |
| 3030 | `ROM/11/103.DAT` | 34688 | unknown |
| 3031 | `ROM/11/104.DAT` | 39056 | unknown |
| 3032 | `ROM/11/105.DAT` | 44864 | unknown |
| 3033 | `ROM/11/106.DAT` | 64528 | unknown |
| 3034 | `ROM/11/107.DAT` | 65600 | unknown |
| 3055 | `ROM/12/0.DAT` | 50080 | unknown |
| 3058 | `ROM/12/3.DAT` | 46416 | unknown |
| 3068 | `ROM/95/71.DAT` | 45920 | unknown |
| 3071 | `ROM/95/74.DAT` | 50016 | unknown |
| 3083 | `ROM/168/2.DAT` | 56560 | unknown |
| 3129 | `ROM/12/19.DAT` | 74624 | unknown |
| 3130 | `ROM/12/20.DAT` | 95168 | unknown |
| 3144 | `ROM/12/31.DAT` | 54224 | unknown |

252 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
