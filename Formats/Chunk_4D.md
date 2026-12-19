# `Chunk_4D`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `2` files, ids `80..82` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 2 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

Type `0x4D` is one chunk kind inside Resource DAT files. Two catalogued files contain it: ids `80` (`ROM/118/113.DAT`) and `82` (`ROM/118/115.DAT`). Each contains seven type-`0x4D` chunks after the leading type-`0x01` container, for 14 chunks in total.

When a DAT resource is requested, `0x100732a0` obtains its bytes and calls `0x10073520`. `0x10073520` constructs the type-`0x01` container through `0x10071360`, then walks the following chunk descriptors and constructs each as a child resource through `0x10071360`. The switch in `0x10071360` has no dedicated type-`0x4D` case: type `0x4D` takes the default branch, which allocates the base resource prefix plus the payload bytes and calls the base descriptor loader `0x10071ef0`. That loader copies the complete chunk, header included, into the resource at offset `+0x20`. The base validation slot `0x10071ea0` is a single return instruction and performs no payload work. The identified path therefore copies the payload without parsing it; the game role, loading condition and consumer (if any) of these two files are unverified. The catalogue marks neither file as seen loaded; that does not prove they are never loaded.

The files show a consistent payload layout. Each payload starts with a 16-byte ASCII key beginning `menu`, such as `menu    bs_qs   `, followed by a zero word, a record count and an array of 20-byte records. The records point to a region of pointer lists and to a pool of zero-terminated byte strings. The string bytes are not plain ASCII; their character encoding and meaning are unverified.

## Layout

| Setting | Value |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `24` |
| **record-size** | `20` |
| **record-count-field** | `recordCount` |

```cpp
#pragma pack(push, 1)
struct ResourceChunk4DHeader {
    uint8_t chunkTag[4];
    uint32_t typeAndLength;
    uint8_t headerExtension[8];
};

struct Chunk4DPayloadHeader {
    char menuKey[16];
    uint32_t zeroWord;
    uint32_t recordCount;
};

struct Chunk4DRecord {
    uint32_t recordKey;
    uint32_t firstStringOffset;
    uint32_t secondStringOffset;
    uint32_t stringListOffset;
    uint32_t stringListEnd;
};
#pragma pack(pop)
```

The 16-byte chunk header precedes the payload. `typeAndLength` is a little-endian word: `type = word & 0x7F` and `chunkLength = ((word >> 7) & 0x7FFFF) * 16` bytes including the header. The payload then starts at chunk offset `0x10` with the 24-byte `Chunk4DPayloadHeader`, followed by `recordCount` 20-byte `Chunk4DRecord` entries at payload offset `0x18`. The remaining bytes are pointer lists and zero-terminated pooled strings as described under Reading / Unpacking.

## Fields

### chunkTag

Four bytes at chunk offset `0x00`. `0x10071360` selects the type from `typeAndLength`, not from these bytes, and `0x10071ef0` copies them with the complete chunk. No listed reader interprets the tag. The census finds seven distinct four-byte values, from the chunk header tags (`bs_q`, `fr_q`, `jn_q`, `ot_q`, `sd_q`, `ws_q` and `at_q`), each appearing in both files.

### typeAndLength

Little-endian 32-bit word at chunk offset `0x04`. `0x10071360` masks its low seven bits and dispatches on the result; type `0x4D` falls into the default branch. `0x10073520` uses bits `7..25` to compute the chunk length in 16-byte units and builds the next descriptor address from it. `0x10071ef0` copies `((word >> 7) & 0x7FFFF) * 16` bytes from the chunk into the resource. Bits `26..31` are copied but not used by these operations.

### headerExtension

Eight bytes at chunk offset `0x08`. `0x10071ef0` copies them as part of the complete chunk; no listed reader interprets them as file data. The census finds all eight bytes zero in each of the 14 chunks.

### menuKey

Sixteen bytes at payload offset `0x00`. `0x10071ef0` copies the payload with the chunk. No listed reader interprets these bytes. In all 14 payloads the bytes are ASCII: seven start with `menu    ` and end with a short key padded with spaces, while the seven chunks in file `82` carry an additional `_e` suffix. The census finds 14 distinct 16-byte values; the byte elements range from `0x20` (space) through `0x77` (`w`). The key's meaning and the reason for the two variants are unverified.

### zeroWord

Little-endian 32-bit word at payload offset `0x10`. `0x10071ef0` copies it with the payload; no listed reader interprets it. The census finds `0` in all 14 payloads.

### recordCount

Little-endian 32-bit word at payload offset `0x14`. `0x10071ef0` copies it with the payload; no listed reader uses it. It gives the number of 20-byte `Chunk4DRecord` entries that follow at payload offset `0x18`; one more word before the records is the `zeroWord` at `0x10`. Across all 14 payloads the census finds seven values: `100` (4 chunks), `109` (2), `112` (1), `121` (1), `128` (2), `132` (2) and `219` (2).

### recordKey

Little-endian 32-bit word at payload offset `0x18` of each record. `0x10071ef0` copies it; no listed reader interprets it. It is not a contiguous zero-based index: some values repeat within a payload and some numbers in the range are absent (for example, file `82` tag `sd_q` has 112 records with keys up to 120 and gaps). The census records the distinct values and range in the generated table. Its purpose is unverified.

### firstStringOffset

Little-endian 32-bit byte offset from the start of the payload, at record offset `+0x04`. `0x10071ef0` copies it; no listed reader interprets it. In each record it is 4-byte aligned and points to a zero-terminated byte string; the string's run ends at `secondStringOffset`. The bytes are not plain ASCII and their encoding is unverified.

### secondStringOffset

Little-endian 32-bit byte offset from the start of the payload, at record offset `+0x08`. `0x10071ef0` copies it; no listed reader interprets it. In each record it is 4-byte aligned, is greater than `firstStringOffset`, and starts a second zero-terminated byte string that runs to the next string offset in the record (the first entry of the pointer list at `stringListOffset`). The encoding is unverified.

### stringListOffset

Little-endian 32-bit byte offset from the start of the payload, at record offset `+0x0C`. `0x10071ef0` copies it; no listed reader interprets it. It points to a little-endian 32-bit count followed by that many 32-bit offsets into the payload. Each offset points to a zero-terminated byte string in the same record's string region. The pointed strings are 4-byte aligned and the list count is at least one in every census record.

### stringListEnd

Little-endian 32-bit byte offset from the start of the payload, at record offset `+0x10`. `0x10071ef0` copies it; no listed reader interprets it. In every record it equals `stringListOffset + 4 + 4 * n`, where `n` is the count stored at `stringListOffset`. It is also the start of a second counted list. That list holds one pointer except in file 82, tag `ot_q`, zero-based rows 12, 13, 16 and 17, where it holds two.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2` of `2` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunk4DHeader` | once per type-0x4D chunk header | 14 | 2 |
| `Chunk4DPayloadHeader` | once per type-0x4D chunk payload | 14 | 2 |
| `Chunk4DRecord` | repeated after the 24-byte payload prefix (`recordCount` records) | 1,809 | 2 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunkTag` | `uint8_t[4]` | +0x00 | small set (7 values) | `61745F71` ×2, `62735F71` ×2, `66725F71` ×2, `6A6E5F71` ×2, `6F745F71` ×2, `73645F71` ×2, `77735F71` ×2 |
| `typeAndLength` | `uint32_t` | +0x04 | small set (14 values) | `174669 (0x2AA4D)` ×1, `175693 (0x2AE4D)` ×1, `183373 (0x2CC4D)` ×1, `191437 (0x2EBCD)` ×1, `193997 (0x2F5CD)` ×1, `206413 (0x3264D)` ×1, `221261 (0x3604D)` ×1, `223309 (0x3684D)` ×1, `239949 (0x3A94D)` ×1, `251597 (0x3D6CD)` ×1, `252109 (0x3D8CD)` ×1, `254285 (0x3E14D)` ×1, `256205 (0x3E8CD)` ×1, `274509 (0x4304D)` ×1 |
| `headerExtension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `menuKey` | `char[16]` | +0x00 | small set (14 values) | `"menu    at_qs   "` ×1, `"menu    at_qs_e "` ×1, `"menu    bs_qs   "` ×1, `"menu    bs_qs_e "` ×1, `"menu    fr_qs   "` ×1, `"menu    fr_qs_e "` ×1, `"menu    jn_qs   "` ×1, `"menu    jn_qs_e "` ×1, `"menu    ot_qs   "` ×1, `"menu    ot_qs_e "` ×1, `"menu    sd_qs   "` ×1, `"menu    sd_qs_e "` ×1, `"menu    ws_qs   "` ×1, `"menu    ws_qs_e "` ×1 |
| `zeroWord` | `uint32_t` | +0x10 | always zero | `0` |
| `recordCount` | `uint32_t` | +0x14 | small set (7 values) | `100 (0x64)` ×4, `109 (0x6D)` ×2, `112 (0x70)` ×1, `121 (0x79)` ×1, `128 (0x80)` ×2, `132 (0x84)` ×2, `219 (0xDB)` ×2 |
| `recordKey` | `uint32_t` | +0x00 | widely variable | 0 .. 220 (0xDC), 220 distinct; most common `99 (0x63)` ×19, `0` ×14, `1` ×14, `2` ×14, `3` ×14 |
| `firstStringOffset` | `uint32_t` | +0x04 | bounded range | 5768 (0x1688) .. 34232 (0x85B8), 1,604 distinct; every value a multiple of 4; most common `14652 (0x393C)` ×4, `7704 (0x1E18)` ×3, `9612 (0x258C)` ×3, `12528 (0x30F0)` ×3, `14220 (0x378C)` ×3 |
| `secondStringOffset` | `uint32_t` | +0x08 | bounded range | 5788 (0x169C) .. 34252 (0x85CC), 1,600 distinct; every value a multiple of 4; most common `10988 (0x2AEC)` ×4, `14668 (0x394C)` ×4, `10044 (0x273C)` ×3, `13324 (0x340C)` ×3, `14236 (0x379C)` ×3 |
| `stringListOffset` | `uint32_t` | +0x0C | bounded range | 2024 (0x7E8) .. 9872 (0x2690), 1,075 distinct; every value a multiple of 4; bits set: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13; most common `2880 (0xB40)` ×6, `3156 (0xC54)` ×6, `3048 (0xBE8)` ×5, `3900 (0xF3C)` ×5, `4276 (0x10B4)` ×5 |
| `stringListEnd` | `uint32_t` | +0x10 | bounded range | 2060 (0x80C) .. 9884 (0x269C), 1,077 distinct; every value a multiple of 4; bits set: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13; most common `2872 (0xB38)` ×6, `3148 (0xC4C)` ×6, `3040 (0xBE0)` ×5, `3892 (0xF34)` ×5, `4268 (0x10AC)` ×5 |

Relations found in every record:

- `typeAndLength` = 8 × the chunk length in bytes (header included) + 77 in every record.
- `typeAndLength` = 8 × the chunk payload length in bytes + 205 in every record.
- `recordCount` = the record count in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunkTag` | `ResourceChunk4DHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunk4DHeader` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `headerExtension` | `ResourceChunk4DHeader` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `menuKey` | `Chunk4DPayloadHeader` | `0x100732A0` (+0x10 from the chunk start at 0x100732DE) |
| `zeroWord` | `Chunk4DPayloadHeader` | `0x100732A0` (+0x10 at 0x100732DE); `0x10073520` (+0x20 from the chunk start at 0x1007367E) |
| `recordCount` | `Chunk4DPayloadHeader` | `0x10071360` (+0x14 at 0x1007196A); `0x10071360` (+0x24 from the chunk start at 0x10071409, 0x1007141B, 0x10071451, 0x10071464); `0x100732A0` (+0x14 at 0x100732C1); `0x10073520` (+0x14 at 0x100735F8, 0x100736F6); `0x10073520` (+0x24 from the chunk start at 0x100735E9, 0x10073663, 0x100736D9) |
| `recordKey` | `Chunk4DRecord` | offset 0: not matched (every plain register read would match) |
| `firstStringOffset` | `Chunk4DRecord` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `secondStringOffset` | `Chunk4DRecord` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `stringListOffset` | `Chunk4DRecord` | none |
| `stringListEnd` | `Chunk4DRecord` | `0x100732A0` (+0x10 at 0x100732DE) |

Readers decoded: `0x10071360`, `0x10071EA0`, `0x10071EF0`, `0x100732A0`, `0x10073520`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 80 | `bs_q` | 32 | 27,888 | 100 entries, 692 first-list pointers, 100 second-list pointers |
| 80 | `fr_q` | 27,936 | 31,424 | 219 entries, 715 first-list pointers, 219 second-list pointers |
| 80 | `jn_q` | 59,376 | 32,000 | 132 entries, 843 first-list pointers, 132 second-list pointers |
| 80 | `ot_q` | 91,392 | 22,896 | 109 entries, 564 first-list pointers, 109 second-list pointers |
| 80 | `sd_q` | 114,304 | 25,776 | 121 entries, 626 first-list pointers, 121 second-list pointers |
| 80 | `ws_q` | 140,096 | 31,760 | 100 entries, 811 first-list pointers, 100 second-list pointers |
| 80 | `at_q` | 171,872 | 21,936 | 128 entries, 519 first-list pointers, 128 second-list pointers |
| 82 | `jn_q` | 32 | 29,968 | 132 entries, 703 first-list pointers, 132 second-list pointers |
| 82 | `fr_q` | 30,016 | 31,488 | 219 entries, 705 first-list pointers, 219 second-list pointers |
| 82 | `bs_q` | 61,520 | 27,632 | 100 entries, 675 first-list pointers, 100 second-list pointers |
| 82 | `ot_q` | 89,168 | 24,224 | 109 entries, 600 first-list pointers, 113 second-list pointers |
| 82 | `sd_q` | 113,408 | 23,904 | 112 entries, 562 first-list pointers, 112 second-list pointers |
| 82 | `ws_q` | 137,328 | 34,288 | 100 entries, 871 first-list pointers, 100 second-list pointers |
| 82 | `at_q` | 171,632 | 21,808 | 128 entries, 498 first-list pointers, 128 second-list pointers |

Both lists start with a little-endian 32-bit count followed by that many 32-bit payload-relative offsets. In every entry the second list immediately follows the first. Except in the last entry, the next entry's first list begins immediately after this second list.

All integer fields are little-endian. Starting at file offset zero, read the word at chunk offset `+4`; take `word & 0x7F` as the type and `((word >> 7) & 0x7FFFF) * 16` as the complete chunk length, including the 16-byte header. Advance by that length. For a type-`0x4D` chunk, the payload starts at chunk offset `0x10` and follows this structure:

1. Read the 24-byte payload header: a 16-byte key, a zero word and `recordCount`.
2. Read `recordCount` consecutive 20-byte records. Each record gives a key, two string offsets, and the start and end of an array of string offsets.
3. At `stringListOffset`, read a 32-bit count `n` and then `n` 32-bit offsets; the array ends at `stringListEnd` and `stringListEnd - stringListOffset` is `4 + 4 * n`.
4. At `stringListEnd`, read a second count followed by that many offsets.
5. At each string offset, read bytes until the first zero byte. Each string starts at a 4-byte-aligned payload offset; zero bytes pad the slot to the next 4-byte boundary. The string bytes are returned raw because their character encoding is unverified.

The listed client readers apply no decompression or decryption; `0x10071ef0` copies the complete chunk unchanged.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static class Chunk4DReader
{
    static int ReadChunkLength(byte[] file, int offset)
    {
        uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(offset + 4, 4));
        return checked((int)(((word >> 7) & 0x7FFFF) * 16));
    }

    static byte[] ReadZeroTerminated(byte[] payload, int offset)
    {
        if (offset < 0 || offset >= payload.Length)
            throw new InvalidDataException("string offset outside payload");
        int end = offset;
        while (end < payload.Length && payload[end] != 0)
            end++;
        return payload.AsSpan(offset, end - offset).ToArray();
    }

    public static IEnumerable<string> Read(byte[] file)
    {
        for (int chunkAt = 0; chunkAt < file.Length;)
        {
            if (file.Length - chunkAt < 16)
                throw new InvalidDataException("truncated chunk header");
            byte[] header = file.AsSpan(chunkAt, 16).ToArray();
            uint word = BinaryPrimitives.ReadUInt32LittleEndian(header.AsSpan(4, 4));
            int length = checked((int)(((word >> 7) & 0x7FFFF) * 16));
            if (length < 16 || length > file.Length - chunkAt)
                throw new InvalidDataException("invalid chunk length");

            if ((word & 0x7F) == 0x4D)
            {
                byte[] payload = file.AsSpan(chunkAt + 16, length - 16).ToArray();
                if (payload.Length < 24)
                    throw new InvalidDataException("truncated type 0x4D payload header");
                string key = System.Text.Encoding.ASCII.GetString(payload, 0, 16);
                uint zeroWord = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan(16, 4));
                uint count = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan(20, 4));
                if (zeroWord != 0 || 24L + 20L * count > payload.Length)
                    throw new InvalidDataException("invalid type 0x4D record table");

                yield return $"{key}: {count} records";
                for (int i = 0; i < count; i++)
                {
                    int at = 24 + 20 * i;
                    uint recordKey = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan(at, 4));
                    uint first = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan(at + 4, 4));
                    uint second = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan(at + 8, 4));
                    uint listAt = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan(at + 12, 4));
                    uint listEnd = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan(at + 16, 4));
                    if (listAt + 4L > payload.Length || listAt + 4L > listEnd || listEnd > payload.Length)
                        throw new InvalidDataException("invalid string list range");
                    uint entries = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan((int)listAt, 4));
                    if (listAt + 4L + 4L * entries != listEnd)
                        throw new InvalidDataException("string list count disagrees with its end");

                    var strings = new List<byte[]>
                    {
                        ReadZeroTerminated(payload, (int)first),
                        ReadZeroTerminated(payload, (int)second)
                    };
                    for (uint j = 0; j < entries; j++)
                    {
                        uint stringAt = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan((int)listAt + 4 + (int)j * 4, 4));
                        strings.Add(ReadZeroTerminated(payload, (int)stringAt));
                    }
                    if (listEnd + 4L > payload.Length)
                        throw new InvalidDataException("missing second list");
                    uint n = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan((int)listEnd, 4));
                    if (listEnd + 4L + 4L * n > payload.Length)
                        throw new InvalidDataException("truncated second list");
                    for (int j = 0; j < n; j++)
                    {
                        int pos = (int)listEnd + 4 + 4 * j;
                        uint off = BinaryPrimitives.ReadUInt32LittleEndian(payload.AsSpan(pos, 4));
                        strings.Add(ReadZeroTerminated(payload, checked((int)off)));
                    }
                    yield return $"{recordKey}: {strings.Count} strings";
                }
            }
            chunkAt += length;
        }
    }
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100732a0`
- `0x10073520`
- `0x10071360`
- `0x10071ef0`
- `0x10071ea0`
<!-- xidats:generated:end readers -->

The verified resource path for this chunk type is:

- `0x100732a0` obtains the bytes of a requested DAT and calls the resource-record builder.
- `0x10073520` constructs the leading type-`0x01` container through `0x10071360`, walks the following descriptors by their encoded lengths and constructs each as a child through `0x10071360`.
- `0x10071360` dispatches by the low seven type bits; type `0x4D` has no dedicated case and uses its default base-resource branch.
- `0x10071ef0` copies the complete chunk descriptor, header included, from the chunk into the resource at offset `+0x20`.
- `0x10071ea0` is the base validation slot; it executes a single return and does not read the payload.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 80 | `ROM/118/113.DAT` | 472272 | unknown |
| 82 | `ROM/118/115.DAT` | 481392 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
