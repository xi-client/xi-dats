# `Chunk_4F`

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

Type `0x4F` is a resource chunk found inside Resource DAT files. Both catalogued files (`ROM/118/113.DAT` and `ROM/118/115.DAT`) are chunk chains that each contain seven type-`0x4F` chunks, alongside types `0x00`, `0x01`, `0x4D` and `0x51`. The chunk chain is loaded by `0x100732A0`, which reads the requested DAT and passes its bytes to `0x10073520`; that function walks the chain and passes each chunk to `0x10071360`. The type dispatch in `0x10071360` has no dedicated case for `0x4F`; it falls to the default generic branch, which allocates a generic resource object and lets `0x10071EF0` copy the whole chunk unchanged. The generic object's slot-8 handler `0x10071EA0` consists of a single return instruction, so no type-specific reader was found that interprets the payload.

Each payload begins with a 16-byte name: the ASCII tag `menu`, four spaces, and an eight-character identifier (listed below). This looks like a menu-related asset name, but the game role, the caller that requests these files, and the loading time are unverified. The catalogue marks both files `unknown`; neither was seen loaded during the recorded boot runs, which does not show they are never loaded.

The fields inside the payload are copied unchanged and are not read by any listed reader. The payload header and entry table below are measured from the files themselves; the remaining payload bytes are reached through the offsets in each entry, and the encoding and meaning of those blocks are unverified.

## Layout

| Setting | Bytes |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `24` |
| **record-size** | `20` |
| **record-count-field** | `entryCount` |

```cpp
#pragma pack(push, 1)
struct Chunk4FHeader {
    char chunkName[4];
    uint32_t typeAndLength;
    uint8_t extension[8];
};

struct Chunk4FPayloadHeader {
    char prefixTag[4];
    char prefixPadding[4];
    char payloadName[8];
    uint32_t headerWord;
    uint32_t entryCount;
};

struct Chunk4FEntry {
    uint32_t key;
    uint32_t firstBlockOffset;
    uint32_t secondBlockOffset;
    uint32_t firstBlockListOffset;
    uint32_t secondBlockListOffset;
};
#pragma pack(pop)
```

Every chunk starts with the common 16-byte header (`Chunk4FHeader`). Its payload starts at chunk offset `0x10` and begins with the 24-byte `Chunk4FPayloadHeader`; `entryCount` 20-byte `Chunk4FEntry` records follow at payload offset `0x18` (`24`). The rest of the payload is variable and is reached through the four offsets stored in each entry.

## Fields

### chunkName

Four bytes at chunk offset `0x00`: the chunk name, such as `ws_m`, `sd_m` or `pr_1`. The chunk header is copied unchanged into the resource object by `0x10071EF0`; no listed reader reads this field as a typed value. The census finds eight distinct values, listed in the Census table.

### typeAndLength

The little-endian word at chunk offset `0x04`. `0x10071360` masks bits `0..6` to select the resource type and extracts bits `7..25` as the size in 16-byte units. `0x10073520` uses the same length bits to step to the next chunk, and `0x10071EF0` uses them as the copy length. For this page the low seven bits are `79 (0x4F)`, and the census records 14 distinct words, one per chunk, all with bits `26..31` clear.

### extension

Eight bytes at chunk offset `0x08`. They are all zero in every chunk in the census. `0x10071EF0` copies them with the header; no listed reader reads them as a typed value.

### prefixTag

Four bytes at payload offset `0x00`, always the ASCII string `"menu"`. `0x10071EF0` copies the payload unchanged; no listed reader reads this field. Its meaning beyond the literal tag is unverified.

### prefixPadding

Four bytes at payload offset `0x04`, always four ASCII spaces (`0x20202020`). `0x10071EF0` copies it with the payload; no listed reader reads this field.

### payloadName

Eight bytes at payload offset `0x08`: a space-padded ASCII identifier such as `ws_ms   ` or `pr_sc   `. The census finds 14 distinct names, one per chunk, listed in the Census table. `0x10071EF0` copies it unchanged; no listed reader reads this field, and the meaning of the names is unverified.

### headerWord

The little-endian `uint32_t` at payload offset `0x10`. The census classifies it as always zero. `0x10071EF0` copies it with the payload; no listed reader reads this field.

### entryCount

The little-endian `uint32_t` at payload offset `0x14`: the number of 20-byte entries that follow the 24-byte payload header. The census records `24` once, `64` eleven times and `128` twice, and the measured count matches the number of entry records that fit in the payload. `0x10071EF0` copies it unchanged; no listed reader reads this field.

### key

The little-endian `uint32_t` at entry offset `0x00`. The census classifies it as widely variable, reporting the bounded range `0..850` with 189 distinct values. In the ordinary chunks keys start at `0` and run to `entryCount - 1`; the two `pr_sc   ` and `pr_sc_e ` chunks use values from `101` through `850`, and the value `341` occurs twice in one of them. `0x10071EF0` copies the entry table unchanged; no listed reader reads this field.

### firstBlockOffset

The little-endian `uint32_t` at entry offset `0x04`, a payload-relative byte offset. The census reports values from `1216` to `33904`, every one a multiple of four; the measured offsets all point inside the payload and to a data block whose encoding is unverified. `0x10071EF0` copies it unchanged; no listed reader reads this field.

### secondBlockOffset

The little-endian `uint32_t` at entry offset `0x08`, a payload-relative byte offset. The census reports values from `1240` to `33920`, every one a multiple of four; the measured offsets all point inside the payload and to a data block whose encoding is unverified. `0x10071EF0` copies it unchanged; no listed reader reads this field.

### firstBlockListOffset

The little-endian `uint32_t` at entry offset `0x0C`, a payload-relative byte offset. In every entry it points to a counted array: a little-endian `uint32_t` count followed by that many payload-relative `uint32_t` offsets to data blocks. The measured counts are from `1` through `11`, and every element points inside the payload. The census reports offsets from `504` to `9156`, every one a multiple of four. `0x10071EF0` copies it unchanged; no listed reader reads this field.

### secondBlockListOffset

The little-endian `uint32_t` at entry offset `0x10`, a payload-relative byte offset. Like `firstBlockListOffset`, in every entry it points to a counted array of payload-relative offsets to data blocks; the measured counts are from `1` through `11`, and every element points inside the payload. The census reports offsets from `520` to `9200`, every one a multiple of four. `0x10071EF0` copies it unchanged; no listed reader reads this field.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2` of `2` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk4FHeader` | once per type-0x4F chunk header | 14 | 2 |
| `Chunk4FPayloadHeader` | once per type-0x4F chunk payload | 14 | 2 |
| `Chunk4FEntry` | repeated after the 24-byte payload prefix (`entryCount` records) | 984 | 2 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunkName` | `char[4]` | +0x00 | small set (8 values) | `"as_m"` ×2, `"at_m"` ×2, `"bs_m"` ×2, `"pr_1"` ×1, `"pr_s"` ×1, `"sd_m"` ×2, `"ws_m"` ×2, `"zl_m"` ×2 |
| `typeAndLength` | `uint32_t` | +0x04 | small set (14 values) | `42447 (0xA5CF)` ×1, `65999 (0x101CF)` ×1, `69967 (0x1114F)` ×1, `71503 (0x1174F)` ×1, `76879 (0x12C4F)` ×1, `80847 (0x13BCF)` ×1, `80975 (0x13C4F)` ×1, `81615 (0x13ECF)` ×1, `84431 (0x149CF)` ×1, `96847 (0x17A4F)` ×1, `121295 (0x1D9CF)` ×1, `129359 (0x1F94F)` ×1, `262095 (0x3FFCF)` ×1, `272463 (0x4284F)` ×1 |
| `extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `prefixTag` | `char[4]` | +0x00 | constant | `"menu"` |
| `prefixPadding` | `char[4]` | +0x04 | constant | `"    "` |
| `payloadName` | `char[8]` | +0x08 | small set (14 values) | `"as_ms   "` ×1, `"as_ms_e "` ×1, `"at_ms   "` ×1, `"at_ms_e "` ×1, `"bs_ms   "` ×1, `"bs_ms_e "` ×1, `"pr_sc   "` ×1, `"pr_sc_e "` ×1, `"sd_ms   "` ×1, `"sd_ms_e "` ×1, `"ws_ms   "` ×1, `"ws_ms_e "` ×1, `"zl_ms   "` ×1, `"zl_ms_e "` ×1 |
| `headerWord` | `uint32_t` | +0x10 | always zero | `0` |
| `entryCount` | `uint32_t` | +0x14 | small set (3 values) | `24 (0x18)` ×1, `64 (0x40)` ×11, `128 (0x80)` ×2; every value a multiple of 8; bits set: 3, 4, 6, 7 |
| `key` | `uint32_t` | +0x00 | widely variable | 0 .. 850 (0x352), 189 distinct; most common `0` ×12, `1` ×12, `2` ×12, `3` ×12, `4` ×12 |
| `firstBlockOffset` | `uint32_t` | +0x04 | bounded range | 1216 (0x4C0) .. 33904 (0x8470), 895 distinct; every value a multiple of 4; most common `3524 (0xDC4)` ×3, `8272 (0x2050)` ×3, `8552 (0x2168)` ×3, `9952 (0x26E0)` ×3, `2916 (0xB64)` ×2 |
| `secondBlockOffset` | `uint32_t` | +0x08 | bounded range | 1240 (0x4D8) .. 33920 (0x8480), 901 distinct; every value a multiple of 4; most common `8008 (0x1F48)` ×3, `8288 (0x2060)` ×3, `8344 (0x2098)` ×3, `9968 (0x26F0)` ×3, `10024 (0x2728)` ×3 |
| `firstBlockListOffset` | `uint32_t` | +0x0C | bounded range | 504 (0x1F8) .. 9156 (0x23C4), 625 distinct; every value a multiple of 4; bits set: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13; most common `1304 (0x518)` ×11, `2528 (0x9E0)` ×6, `2604 (0xA2C)` ×6, `1676 (0x68C)` ×5, `1712 (0x6B0)` ×5 |
| `secondBlockListOffset` | `uint32_t` | +0x10 | bounded range | 520 (0x208) .. 9200 (0x23F0), 632 distinct; every value a multiple of 4; bits set: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13; most common `2520 (0x9D8)` ×6, `2596 (0xA24)` ×6, `2780 (0xADC)` ×6, `1668 (0x684)` ×5, `1704 (0x6A8)` ×5 |

Relations found in every record:

- `typeAndLength` = 8 × the chunk length in bytes (header included) + 79 in every record.
- `typeAndLength` = 8 × the chunk payload length in bytes + 207 in every record.
- `entryCount` = the record count in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunkName` | `Chunk4FHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `Chunk4FHeader` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `extension` | `Chunk4FHeader` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `prefixTag` | `Chunk4FPayloadHeader` | `0x100732A0` (+0x10 from the chunk start at 0x100732DE) |
| `prefixPadding` | `Chunk4FPayloadHeader` | `0x10071360` (+0x14 from the chunk start at 0x1007196A); `0x10071EF0` (+0x4 at 0x10071EF8); `0x100732A0` (+0x14 from the chunk start at 0x100732C1); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713); `0x10073520` (+0x14 from the chunk start at 0x100735F8, 0x100736F6) |
| `payloadName` | `Chunk4FPayloadHeader` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `headerWord` | `Chunk4FPayloadHeader` | `0x100732A0` (+0x10 at 0x100732DE); `0x10073520` (+0x20 from the chunk start at 0x1007367E) |
| `entryCount` | `Chunk4FPayloadHeader` | `0x10071360` (+0x14 at 0x1007196A); `0x10071360` (+0x24 from the chunk start at 0x10071409, 0x1007141B, 0x10071451, 0x10071464); `0x100732A0` (+0x14 at 0x100732C1); `0x10073520` (+0x14 at 0x100735F8, 0x100736F6); `0x10073520` (+0x24 from the chunk start at 0x100735E9, 0x10073663, 0x100736D9) |
| `key` | `Chunk4FEntry` | offset 0: not matched (every plain register read would match) |
| `firstBlockOffset` | `Chunk4FEntry` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `secondBlockOffset` | `Chunk4FEntry` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `firstBlockListOffset` | `Chunk4FEntry` | none |
| `secondBlockListOffset` | `Chunk4FEntry` | `0x100732A0` (+0x10 at 0x100732DE) |

Readers decoded: `0x10071360`, `0x10071EA0`, `0x10071EF0`, `0x100732A0`, `0x10073520`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 80 | `ws_m` | 193,824 | 10,096 | 64 entries, 228 first-list pointers, 64 second-list pointers |
| 80 | `sd_m` | 203,936 | 8,912 | 64 entries, 179 first-list pointers, 64 second-list pointers |
| 80 | `bs_m` | 212,864 | 9,584 | 64 entries, 203 first-list pointers, 64 second-list pointers |
| 80 | `zl_m` | 222,464 | 8,224 | 64 entries, 171 first-list pointers, 64 second-list pointers |
| 80 | `pr_1` | 230,704 | 15,136 | 64 entries, 363 first-list pointers, 64 second-list pointers |
| 80 | `as_m` | 245,856 | 34,032 | 128 entries, 1272 first-list pointers, 128 second-list pointers |
| 80 | `at_m` | 279,904 | 10,080 | 64 entries, 204 first-list pointers, 64 second-list pointers |
| 82 | `zl_m` | 193,456 | 8,720 | 64 entries, 181 first-list pointers, 64 second-list pointers |
| 82 | `sd_m` | 202,192 | 5,280 | 24 entries, 106 first-list pointers, 24 second-list pointers |
| 82 | `ws_m` | 207,488 | 12,080 | 64 entries, 279 first-list pointers, 64 second-list pointers |
| 82 | `bs_m` | 219,584 | 10,176 | 64 entries, 232 first-list pointers, 64 second-list pointers |
| 82 | `pr_s` | 229,776 | 16,144 | 64 entries, 376 first-list pointers, 64 second-list pointers |
| 82 | `at_m` | 245,936 | 10,528 | 64 entries, 219 first-list pointers, 64 second-list pointers |
| 82 | `as_m` | 256,480 | 32,736 | 128 entries, 1247 first-list pointers, 128 second-list pointers |

Both lists start with a little-endian 32-bit count followed by that many 32-bit payload-relative offsets. In every entry the second list immediately follows the first. Except in the last entry, the next entry's first list begins immediately after this second list.

Walk the file as a chain of 16-byte-header chunks using the common container rule: type is `word & 0x7F` and length is `((word >> 7) & 0x7FFFF) * 16` bytes, header included. For each chunk whose type is `0x4F`:

1. Set `payload` to the chunk start plus `16` and `payloadLength` to the chunk length minus `16`.
2. Read the 24-byte payload header: the tag `menu` at `+0`, four spaces at `+4`, the 8-byte name at `+8`, the zero word at `+0x10`, and `entryCount` at `+0x14`.
3. Read `entryCount` entries of 20 bytes starting at `payload + 24`. Each entry is `key`, `firstBlockOffset`, `secondBlockOffset`, `firstBlockListOffset`, `secondBlockListOffset`.
4. Each offset is relative to `payload` and 4-byte aligned. `firstBlockOffset` and `secondBlockOffset` point to data blocks. The two list offsets point to a `uint32_t` count followed by that many `uint32_t` payload-relative offsets, each pointing to a data block.
5. Check that the entry table, every list, and every block offset stay within `payloadLength`. The block encoding is unverified.

This C# example walks a resource file and reads the payload header and entry table of each type-`0x4F` chunk.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;
using System.Text;

static class Chunk4FReader
{
    public static void Read(string path, Action<string, uint, uint[]> onEntry)
    {
        byte[] file = File.ReadAllBytes(path);
        for (int offset = 0; offset < file.Length;)
        {
            uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(offset + 4, 4));
            int length = (int)(((word >> 7) & 0x7FFFF) * 16);
            if (length < 16 || length > file.Length - offset)
                throw new InvalidDataException("invalid chunk length");

            if ((word & 0x7F) == 0x4F)
            {
                int payload = offset + 16;
                int payloadLength = length - 16;
                if (payloadLength < 24)
                    throw new InvalidDataException("short type-0x4F payload header");

                string name = Encoding.ASCII.GetString(file, payload + 8, 8);
                uint count = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(payload + 20, 4));
                if (24L + (long)count * 20 > payloadLength)
                    throw new InvalidDataException("entry table exceeds payload");

                for (int i = 0; i < count; i++)
                {
                    int e = payload + 24 + i * 20;
                    uint key = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(e, 4));
                    uint firstBlock = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(e + 4, 4));
                    uint secondBlock = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(e + 8, 4));
                    uint firstList = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(e + 12, 4));
                    uint secondList = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(e + 16, 4));

                    foreach (uint block in new[] { firstBlock, secondBlock })
                        if (block >= payloadLength || (block & 3) != 0)
                            throw new InvalidDataException("bad block offset");

                    foreach (uint list in new[] { firstList, secondList })
                    {
                        if (list + 4 > payloadLength || (list & 3) != 0)
                            throw new InvalidDataException("bad list offset");
                        uint n = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(payload + (int)list, 4));
                        if (list + 4L + (long)n * 4 > payloadLength)
                            throw new InvalidDataException("offset list exceeds payload");
                        for (int j = 0; j < n; j++)
                        {
                            uint block = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(payload + (int)list + 4 + j * 4, 4));
                            if (block >= payloadLength || (block & 3) != 0)
                                throw new InvalidDataException("bad list element");
                        }
                    }

                    onEntry(name, key, new[] { firstBlock, secondBlock, firstList, secondList });
                }
            }

            offset += length;
        }
    }
}
```

## Readers

The verified generic path is:

- `0x100732A0` reads the requested DAT file and passes the loaded bytes to `0x10073520`.
- `0x10073520` walks the chunk chain by the 16-byte-header length and routes each chunk to `0x10071360`.
- `0x10071360` switches on the low seven bits of the type word. Type `0x4F` is not a special case, so it takes the default branch: it allocates and initializes a generic resource and invokes that object's slot-7 loader.
- `0x10071EF0` is the generic loader: it reads the length word, computes the chunk length in bytes, and copies the entire chunk, including its 16-byte header, into the resource.
- `0x10071EA0` is the generic resource's slot-8 handler; it is a single return instruction and reads nothing.

<!-- xidats:generated:begin readers -->
- `0x100732A0`
- `0x10073520`
- `0x10071360`
- `0x10071EF0`
- `0x10071EA0`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 80 | `ROM/118/113.DAT` | 472272 | unknown |
| 82 | `ROM/118/115.DAT` | 481392 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
