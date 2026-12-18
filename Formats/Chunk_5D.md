# `Chunk_5D`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `287` files, ids `39833..84734` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 287 / seen-unexplained 0` |
| **Readers** | `0x10073430`<br>`0x10071270`<br>`0x10071E00`<br>`0x1001DF60`<br>`0x1001E070`<br>`0x1001E0A0` |
<!-- xidats:generated:end info -->

## Description

`Chunk_5D` stores a two-dimensional grid of byte height samples used to produce texture normal pixels. The Resource-chain reader at `0x10073430` sends each chunk to `0x10071270`; its type-`0x5D` case at `0x10071E00` copies the complete chunk. The type-specific reader at `0x1001DF60` copies the 16-bit width and height from payload offsets `+4` and `+6`, builds a registry key from two payload words, and points the texture at the first byte after the 32-byte payload prefix. During texture decode, `0x10039E50` checks texture flag bit 3 and calls `0x1001E0A0` for flagged data. That reader indexes the tail as height samples and writes one four-byte normal pixel for each grid position. The catalogue records 287 files containing this chunk. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The condition that loads these particular files is unverified.

## Layout

```cpp
#pragma pack(push, 1)
struct ResourceChunk5DHeader {
  uint8_t chunk_tag_bytes[4];
  uint32_t type_and_length;
  uint32_t copied_header_word_08;
  uint32_t copied_header_word_0C;
};

struct Chunk5DPayloadPrefix {
  uint32_t copied_payload_word_00;
  int16_t width;
  int16_t height;
  uint32_t copied_payload_word_08;
  uint32_t copied_payload_word_0C;
  uint32_t copied_payload_word_10;
  uint32_t copied_payload_word_14;
  uint32_t registry_key_word_18;
  uint32_t registry_key_word_1C;
};

struct Chunk5DPayloadTailByte {
  uint8_t payload_tail_byte;
};
#pragma pack(pop)
```

| Property | Bytes |
|---|---|
| chunk-header-size | 16 |
| header-size | 32 |
| record-size | 1 |

## Fields

### chunk_tag_bytes

Four raw bytes at chunk offset `+0`. The dispatcher chooses the resource type from `type_and_length`, not these bytes; `0x10071E00` copies them with the complete chunk. The listed readers do not interpret the tag. Across all 6,737 chunks in 287 files, the census finds 2,373 distinct four-byte tags; the byte elements range from 32 (0x20) through 122 (0x7A). The most common four-byte values are `6B616265` (49), `646F6F72` (38), and `79756B61` (37).

### type_and_length

A 32-bit little-endian word at chunk offset `+4`. `0x10071270` uses bits 0–6 as the chunk type and bits 7–25 as the total chunk length in 16-byte units; `0x10073430` uses the encoded length to advance to the next chunk. `0x10071E00` copies this word with the complete chunk. The generated displacement matches at `0x1001DFE8` and `0x1001E0BC` are runtime accesses: the first increments a texture reference count at `+4`, and the second reads an output descriptor pointer at `+4`; neither reads this file word. Across all 6,737 chunks, the census finds 12 values: `2525` (1), `4573` (7), `8669` (13), `16861` (23), `33245` (286), `66013` (388), `131549` (1,693), `262621` (1,483), `524765` (1,894), `1049053` (629), `2097629` (251), and `4194781` (69).

### copied_header_word_08

A 32-bit word at chunk offset `+8`. The file value is not interpreted by the type-`0x5D` reader; `0x10071E00` copies it as part of the complete chunk. The generated access list also reports `+8` reads in `0x10073430`, at `0x1007365C`, `0x1007368C`, and `0x100736BF`; those instructions follow in-memory list links, rather than reading this file word. The census finds `0` in all 6,737 chunks.

### copied_header_word_0C

A 32-bit word at chunk offset `+12`. The type-specific reader does not interpret it; `0x10071E00` copies it as part of the complete chunk. The census finds `0` in all 6,737 chunks.

### copied_payload_word_00

A 32-bit word at payload offset `+0`. `0x10071E00` copies it with the complete chunk; `0x1001DF60` and its helper `0x1001E070` do not interpret it. The generated access list's numeric `+0x10` match at `0x1001DFDB` is unrelated to this word: that instruction compares a byte at `+0x10` from a runtime pointer, not from the file data. The tail pointer is formed by the separate `lea` at `0x1001DF9F`. The census finds `28770` (`0x7062`) in all 6,737 payloads. Its purpose is unverified.

### width

A signed 16-bit little-endian width in height samples at payload offset `+4`. `0x1001DF60` copies it to texture metadata at `+0x24`; `0x1001E0A0` sign-extends the resource width at `+0x34` and uses it as the row width and horizontal wrap mask while indexing the height samples. The generated `+0x4` matches at `0x1001DFE8` and `0x1001E0BC` are runtime accesses (a reference-count increment and an output descriptor pointer), not width loads; the width load is at `0x1001E0A3`. Across all 6,737 payloads, the census finds `16` (1), `32` (20), `64` (309), `128` (3,122), `256` (2,396), `512` (869), and `1024` (20); every value is positive and a power of two.

### height

A signed 16-bit little-endian height in height samples at payload offset `+6`. `0x1001DF60` copies it to texture metadata at `+0x26`; `0x1001E0A0` sign-extends the resource height at `+0x36` and uses it as the number of grid rows. Across all 6,737 payloads, the census finds `16` (8), `32` (36), `64` (689), `128` (2,141), `256` (3,447), `512` (367), and `1024` (49); every value is positive and a power of two.

### copied_payload_word_08

A 32-bit word at payload offset `+8`. `0x10071E00` copies it with the complete chunk; `0x1001DF60` and `0x1001E070` do not interpret it. The generated `+8` matches in `0x10073430` are reads of in-memory list links at `0x1007365C`, `0x1007368C`, and `0x100736BF`; they do not read this payload word. The census finds `0` in all 6,737 payloads. Its purpose is unverified.

### copied_payload_word_0C

A 32-bit word at payload offset `+12`. `0x10071E00` copies it with the complete chunk; `0x1001DF60` and `0x1001E070` do not interpret it. The generated `+0x1C` match at `0x1007186F` is a virtual call through a runtime object's vtable in `0x10071270`, not a read of this file word. The census finds `0` in all 6,737 payloads. Its purpose is unverified.

### copied_payload_word_10

A 32-bit word at payload offset `+16`. `0x10071E00` copies it with the complete chunk; `0x1001DF60` and `0x1001E070` do not interpret it. The generated `+0x10` match at `0x1001DFDB` is a runtime-byte comparison, not a read of this file word. The `+0x20` match at `0x1001E0B9` reads the texture's runtime pointer to the tail bytes; it does not read this on-disk word. The census finds `1886221666` (`0x706D7562`) in all 6,737 payloads. Its purpose is unverified.

### copied_payload_word_14

A 32-bit word at payload offset `+20`. `0x10071E00` copies it with the complete chunk; `0x1001DF60` and `0x1001E070` do not interpret it. The census finds `538976288` (`0x20202020`) in all 6,737 payloads. Its purpose is unverified.

### registry_key_word_18

A 32-bit little-endian word at payload offset `+24`. `0x1001E070` copies it into the third word of a 16-byte key buffer, which `0x1001DF60` passes with the resource to `0x100398E0`. The first eight bytes of that key are the constant `.bumptex`, so the full texture key is `.bumptex` followed by this word and `registry_key_word_1C` (ffximain texture notes). `0x1001DF60` does not look the key up first; it always registers a new texture entry under it. The client uses the word as part of that key; its meaning beyond that role is unverified. Across all 6,737 payloads, the census finds 830 distinct values ranging from `538976353` (`0x20202061`) to `2054319976` (`0x7A726F68`). The most common values are `1769430900` (153), `1601335144` (136), `1700946283` (127), `1600939364` (123), and `1634754404` (101).

### registry_key_word_1C

A 32-bit little-endian word at payload offset `+28`. `0x1001E070` copies it into the fourth word of a 16-byte key buffer, which `0x1001DF60` passes with the resource to `0x100398E0`. It is the last four bytes of the key `.bumptex` + `registry_key_word_18` + this word. The generated `+0x1C` match at `0x1007186F` is a virtual call through a runtime object's vtable in `0x10071270`, not a read of this key word. The client uses the word as part of that key; its meaning beyond that role is unverified. Across all 6,737 payloads, the census finds 1,794 distinct values ranging from `538976288` (`0x20202020`) to `2050371694` (`0x7A36306E`). The most common values are `538976288` (501), `538976306` (86), `1664168055` (79), `538976305` (63), and `540094559` (58).

### payload_tail_byte

Each byte from payload offset `+32` through the chunk end. `0x1001DF60` points the texture at the first tail byte with the `lea` at `0x1001DF9F`. In `0x10039E50`, texture flag bit 3 selects the call to `0x1001E0A0`. That reader indexes the height bytes using the width and height, wraps neighboring rows and columns with size masks, derives gradients from adjacent byte values, normalizes the resulting vector, and writes a four-byte normal pixel per grid position. It reads the tail bytes directly; these readers apply no decompression or decryption. Any bytes beyond the width-by-height grid, if present, are not used by this normal-generation path and their role is unverified. Across all 389,290,752 tail bytes, the census finds all 256 possible byte values from `0` through `255`; the most common are `255` (12,486,442), `200` (11,440,412), `201` (11,198,866), `199` (11,097,827), and `202` (11,023,499).

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`287` of `287` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunk5DHeader` | once per type-0x5D chunk header | 6,737 | 287 |
| `Chunk5DPayloadPrefix` | once per type-0x5D chunk payload | 6,737 | 287 |
| `Chunk5DPayloadTailByte` | repeated after the 32-byte payload prefix (as many as fit) | 389,290,752 | 287 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunk_tag_bytes` | `uint8_t[4]` | +0x00 | widely variable | 2,373 distinct; element values 32 (0x20) .. 122 (0x7A); most common `6B616265` ×49, `646F6F72` ×38, `79756B61` ×37 |
| `type_and_length` | `uint32_t` | +0x04 | small set (12 values) | `2525 (0x9DD)` ×1, `4573 (0x11DD)` ×7, `8669 (0x21DD)` ×13, `16861 (0x41DD)` ×23, `33245 (0x81DD)` ×286, `66013 (0x101DD)` ×388, `131549 (0x201DD)` ×1,693, `262621 (0x401DD)` ×1,483, `524765 (0x801DD)` ×1,894, `1049053 (0x1001DD)` ×629, `2097629 (0x2001DD)` ×251, `4194781 (0x4001DD)` ×69 |
| `copied_header_word_08` | `uint32_t` | +0x08 | always zero | `0` |
| `copied_header_word_0C` | `uint32_t` | +0x0C | always zero | `0` |
| `copied_payload_word_00` | `uint32_t` | +0x00 | constant | `28770 (0x7062)` |
| `width` | `int16_t` | +0x04 | small set (7 values) | `16 (0x10)` ×1, `32 (0x20)` ×20, `64 (0x40)` ×309, `128 (0x80)` ×3,122, `256 (0x100)` ×2,396, `512 (0x200)` ×869, `1024 (0x400)` ×20; every value a power of two |
| `height` | `int16_t` | +0x06 | small set (7 values) | `16 (0x10)` ×8, `32 (0x20)` ×36, `64 (0x40)` ×689, `128 (0x80)` ×2,141, `256 (0x100)` ×3,447, `512 (0x200)` ×367, `1024 (0x400)` ×49; every value a power of two |
| `copied_payload_word_08` | `uint32_t` | +0x08 | always zero | `0` |
| `copied_payload_word_0C` | `uint32_t` | +0x0C | always zero | `0` |
| `copied_payload_word_10` | `uint32_t` | +0x10 | constant | `1886221666 (0x706D7562)` |
| `copied_payload_word_14` | `uint32_t` | +0x14 | constant | `538976288 (0x20202020)` |
| `registry_key_word_18` | `uint32_t` | +0x18 | widely variable | 538976353 (0x20202061) .. 2054319976 (0x7A726F68), 830 distinct; most common `1769430900 (0x69775F74)` ×153, `1601335144 (0x5F726F68)` ×136, `1700946283 (0x6562616B)` ×127, `1600939364 (0x5F6C6564)` ×123, `1634754404 (0x61705F64)` ×101 |
| `registry_key_word_1C` | `uint32_t` | +0x1C | widely variable | 538976288 (0x20202020) .. 2050371694 (0x7A36306E), 1,794 distinct; most common `538976288 (0x20202020)` ×501, `538976306 (0x20202032)` ×86, `1664168055 (0x63313077)` ×79, `538976305 (0x20202031)` ×63, `540094559 (0x2031305F)` ×58 |
| `payload_tail_byte` | `uint8_t` | +0x00 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `255 (0xFF)` ×12,486,442, `200 (0xC8)` ×11,440,412, `201 (0xC9)` ×11,198,866, `199 (0xC7)` ×11,097,827, `202 (0xCA)` ×11,023,499 |

Relations found in every record:

- `type_and_length` = 8 × the chunk length in bytes (header included) + 93 in every record.
- `type_and_length` = 8 × the chunk payload length in bytes + 221 in every record.
- `type_and_length` = 8 × the record count + 477 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunk_tag_bytes` | `ResourceChunk5DHeader` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `ResourceChunk5DHeader` | `0x1001DF60` (+0x4 at 0x1001DFE8); `0x1001E0A0` (+0x4 at 0x1001E0BC); `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `copied_header_word_08` | `ResourceChunk5DHeader` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `copied_header_word_0C` | `ResourceChunk5DHeader` | none |
| `copied_payload_word_00` | `Chunk5DPayloadPrefix` | `0x1001DF60` (+0x10 from the chunk start at 0x1001DFDB) |
| `width` | `Chunk5DPayloadPrefix` | `0x1001DF60` (+0x4 at 0x1001DFE8); `0x1001E0A0` (+0x4 at 0x1001E0BC); `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10073430` (+0x14 from the chunk start at 0x10073508, 0x10073606) |
| `height` | `Chunk5DPayloadPrefix` | `0x10071270` (+0x16 from the chunk start at 0x100718A3, 0x1007190B) |
| `copied_payload_word_08` | `Chunk5DPayloadPrefix` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `copied_payload_word_0C` | `Chunk5DPayloadPrefix` | `0x10071270` (+0x1C from the chunk start at 0x1007186F) |
| `copied_payload_word_10` | `Chunk5DPayloadPrefix` | `0x1001DF60` (+0x10 at 0x1001DFDB); `0x1001E0A0` (+0x20 from the chunk start at 0x1001E0B9); `0x10073430` (+0x20 from the chunk start at 0x1007358E) |
| `copied_payload_word_14` | `Chunk5DPayloadPrefix` | `0x10071270` (+0x14 at 0x1007187A); `0x10071270` (+0x24 from the chunk start at 0x10071319, 0x1007132B, 0x10071361, 0x10071374); `0x10073430` (+0x14 at 0x10073508, 0x10073606); `0x10073430` (+0x24 from the chunk start at 0x100734F9, 0x10073573, 0x100735E9) |
| `registry_key_word_18` | `Chunk5DPayloadPrefix` | none |
| `registry_key_word_1C` | `Chunk5DPayloadPrefix` | `0x1001DF60` (+0x2C from the chunk start at 0x1001DFAA); `0x10071270` (+0x1C at 0x1007186F) |
| `payload_tail_byte` | `Chunk5DPayloadTailByte` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x1001DF60`, `0x1001E070`, `0x1001E0A0`, `0x10071270`, `0x10071E00`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Walk the Resource file from offset zero. At each chunk, read the little-endian word at `+4`; its low seven bits are the type and bits 7–25 give the total chunk length in 16-byte units, including the 16-byte header. For type `0x5D`, the 32-byte payload prefix follows the common header. The signed 16-bit values at payload offsets `+4` and `+6` are width and height; the words at `+24` and `+28` form the last two words of the lookup key; the height-sample bytes start at payload offset `+32`. At `0x1001DF9F`, the reader points the texture at the start of those bytes. On the flagged path in `0x10039E50`, `0x1001E0A0` indexes the grid, derives gradients from neighboring byte samples, normalizes each normal, and writes four output bytes per grid location. The client reads the tail directly; these readers apply no decompression or decryption. The sample extracts the dimensions and raw height bytes from the type-`0x5D` chunk in `ROM3/5/125.DAT`.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] file = File.ReadAllBytes("ROM3/5/125.DAT");
for (int offset = 0; offset < file.Length;)
{
    if (file.Length - offset < 16)
        throw new InvalidDataException("short resource chunk header");

    uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(offset + 4, 4));
    int length = checked((int)(((word >> 7) & 0x7ffffu) * 16));
    if (length < 16 || length > file.Length - offset)
        throw new InvalidDataException("invalid resource chunk length");

    if ((word & 0x7fu) == 0x5D)
    {
        int payload = offset + 16;
        int payloadLength = length - 16;
        if (payloadLength < 32)
            throw new InvalidDataException("short type 0x5D payload prefix");

        short width = BinaryPrimitives.ReadInt16LittleEndian(file.AsSpan(payload + 4, 2));
        short height = BinaryPrimitives.ReadInt16LittleEndian(file.AsSpan(payload + 6, 2));
        uint keyWord18 = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(payload + 24, 4));
        uint keyWord1C = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(payload + 28, 4));
        int tailLength = payloadLength - 32;
        if (width <= 0 || height <= 0)
            throw new InvalidDataException("invalid type 0x5D dimensions");
        int sampleCount = checked(width * height);
        if (sampleCount > tailLength)
            throw new InvalidDataException("short type 0x5D height grid");

        ReadOnlySpan<byte> heightSamples = file.AsSpan(payload + 32, sampleCount);
        Console.WriteLine($"type 0x5D at {offset}: {width} x {height}; " +
                          $"first height sample {heightSamples[0]}; " +
                          $"key words 0x{keyWord18:X8}, 0x{keyWord1C:X8}; " +
                          $"tail {tailLength} bytes");
    }

    offset += length;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x10073430`
- `0x10071270`
- `0x10071E00`
- `0x1001DF60`
- `0x1001E070`
- `0x1001E0A0`
<!-- xidats:generated:end readers -->

- `0x10073430` walks a Resource file's chunk chain and advances by the encoded chunk length.
- `0x10071270` selects the type-`0x5D` resource handler and calls its copy slot.
- `0x10071E00` copies the complete chunk from its file buffer to runtime storage.
- `0x1001DF60` copies the width and height into texture metadata, builds its key and points the texture at the tail bytes.
- `0x1001E070` copies the payload words at offsets `+24` and `+28` into the last two words of the key buffer.
- `0x1001E0A0` reads the dimensions and height samples, then writes one four-byte normal pixel per grid location.

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/textures.md` (the `.bumptex` texture key).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 39833 | `ROM3/5/125.DAT` | 1286768 | unknown |
| 39835 | `ROM3/5/126.DAT` | 1475952 | unknown |
| 39836 | `ROM3/5/127.DAT` | 1364784 | unknown |
| 39837 | `ROM3/6/0.DAT` | 1020528 | unknown |
| 39838 | `ROM3/6/1.DAT` | 1458848 | unknown |
| 39839 | `ROM3/6/2.DAT` | 1508000 | unknown |
| 39840 | `ROM3/6/3.DAT` | 678992 | unknown |
| 39841 | `ROM3/6/4.DAT` | 646080 | unknown |
| 39842 | `ROM3/6/5.DAT` | 1525104 | unknown |
| 39843 | `ROM3/6/6.DAT` | 1516816 | unknown |
| 39844 | `ROM3/6/7.DAT` | 1652176 | unknown |
| 39845 | `ROM3/6/8.DAT` | 1327968 | unknown |
| 39846 | `ROM/254/10.DAT` | 1221520 | unknown |
| 39847 | `ROM3/6/9.DAT` | 1328496 | unknown |
| 39848 | `ROM3/6/10.DAT` | 983856 | unknown |
| 39849 | `ROM3/6/11.DAT` | 1336784 | unknown |
| 39850 | `ROM3/6/12.DAT` | 983856 | unknown |
| 39851 | `ROM3/6/13.DAT` | 1410464 | unknown |
| 39852 | `ROM3/6/14.DAT` | 983856 | unknown |
| 39853 | `ROM3/6/15.DAT` | 1344880 | unknown |
| 39854 | `ROM3/6/16.DAT` | 983856 | unknown |
| 39855 | `ROM3/6/17.DAT` | 1109024 | unknown |
| 39856 | `ROM3/6/18.DAT` | 1629456 | unknown |
| 39857 | `ROM3/6/19.DAT` | 1672320 | unknown |
| 39858 | `ROM3/6/20.DAT` | 1357168 | unknown |
| 39859 | `ROM3/6/21.DAT` | 1594832 | unknown |
| 39860 | `ROM3/6/22.DAT` | 1416368 | unknown |
| 39861 | `ROM3/6/23.DAT` | 1416368 | unknown |
| 39862 | `ROM3/6/24.DAT` | 885648 | unknown |
| 39863 | `ROM3/6/25.DAT` | 1713024 | unknown |
| 39864 | `ROM3/6/26.DAT` | 1270768 | unknown |
| 39865 | `ROM3/6/27.DAT` | 1114832 | unknown |
| 39866 | `ROM3/6/28.DAT` | 1213232 | unknown |
| 39867 | `ROM3/6/29.DAT` | 1655600 | unknown |
| 39868 | `ROM3/6/30.DAT` | 1016432 | unknown |
| 39869 | `ROM3/6/31.DAT` | 2304448 | unknown |
| 39870 | `ROM3/6/32.DAT` | 1680944 | unknown |
| 39871 | `ROM3/6/33.DAT` | 1525008 | unknown |
| 39872 | `ROM3/6/34.DAT` | 1766432 | unknown |
| 39873 | `ROM3/6/35.DAT` | 1672320 | unknown |
| 39874 | `ROM3/6/36.DAT` | 1738144 | unknown |
| 39875 | `ROM3/6/37.DAT` | 713712 | unknown |
| 39876 | `ROM/254/11.DAT` | 1131264 | unknown |
| 39877 | `ROM4/7/79.DAT` | 810816 | unknown |
| 39878 | `ROM4/7/80.DAT` | 810816 | unknown |
| 39879 | `ROM4/7/81.DAT` | 1268464 | unknown |
| 39881 | `ROM4/7/82.DAT` | 832688 | unknown |
| 39882 | `ROM4/7/83.DAT` | 1976944 | unknown |
| 39883 | `ROM4/7/84.DAT` | 1755472 | unknown |
| 39884 | `ROM4/7/85.DAT` | 1111552 | unknown |

237 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
