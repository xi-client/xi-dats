# `Chunk_51`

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

Type `0x51` chunks occur inside Resource DAT files. Both catalogued files, `ROM/118/113.DAT` and `ROM/118/115.DAT`, are chunk chains that each contain one type-`0x51` chunk named `sc_i`, alongside chunks of types `0x00`, `0x01`, `0x4D` and `0x4F`. The resource loader `0x100732A0` obtains the bytes of the requested DAT and passes them to `0x10073520`, which walks the chain and routes each chunk to `0x10071360`. The dispatch in `0x10071360` has no dedicated case for `0x51`; it takes the default branch, which allocates and initializes a generic resource object and calls its loader `0x10071EF0` to copy the entire chunk unchanged. The generic object's slot-8 handler `0x10071EA0` is a single return instruction, so no dedicated reader interprets the payload.

The payload begins with a 16-byte menu-style name: the ASCII tag `menu`, four spaces, and an eight-byte identifier (`sc_item ` or `sc_item_`). A 24-byte payload header follows the name, then a table of 958 entries of 20 bytes each. Each entry carries a key and four payload-relative offsets: two offsets to data blocks and two offsets to counted arrays of further offsets. The block contents themselves have no verified interpretation. The menu-like naming suggests a menu asset, but the game subsystem that requests these files, the meaning of the keys, and the load time are unverified. The catalogue marks both files `unknown`; neither was seen loaded during the recorded boot runs, which does not show they are never loaded.

## Layout

| Setting | Value |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `24` |
| **record-size** | `20` |
| **record-count-field** | `entryCount` |

```cpp
#pragma pack(push, 1)
struct Chunk51Header {
    char chunkName[4];              // +0x00
    uint32_t typeAndLength;         // +0x04
    uint8_t extension[8];           // +0x08
};

struct Chunk51PayloadHeader {
    char prefixTag[4];              // +0x00
    char prefixPadding[4];          // +0x04
    char payloadName[8];            // +0x08
    uint32_t headerWord;            // +0x10
    uint32_t entryCount;            // +0x14
};

struct Chunk51Entry {
    uint32_t key;                   // +0x00
    uint32_t firstBlockOffset;      // +0x04
    uint32_t secondBlockOffset;     // +0x08
    uint32_t firstBlockListOffset;  // +0x0C
    uint32_t secondBlockListOffset; // +0x10
};
#pragma pack(pop)
```

Every chunk starts with the common 16-byte header. Its payload starts at chunk offset `0x10` and begins with the 24-byte payload header; `entryCount` 20-byte entries follow at payload offset `0x18`. The entry table ends at payload offset `0x18 + 20 * entryCount` (`0x4AF0` in both files), and the rest of the payload is reached through the offsets in the entries.

## Fields

### chunkName

Four bytes at chunk offset `0x00`: the chunk name, `sc_i` in both catalogued chunks. `0x10071EF0` copies the whole chunk including these bytes; the type dispatch at `0x10071360` does not inspect them. No listed reader reads this field as a typed value, and its meaning beyond the chunk name is unverified.

### typeAndLength

Little-endian unsigned 32-bit word at chunk offset `0x04`. `0x10071360` masks bits `0..6` to select the resource type; `0x51` is not a special case and uses the default branch. `0x10073520` masks bits `7..25` to obtain the chunk length in 16-byte units, including the 16-byte header, and `0x10071EF0` uses the same bits as the byte copy length. For both chunks bits `0..6` are `0x51` and bits `26..31` are zero; the two chunk lengths are 182,256 and 192,144 bytes.

### extension

Eight bytes at chunk offset `0x08`. They are all zero in both chunks. `0x10071EF0` copies them with the complete chunk; no listed reader reads them as typed fields. The `+0x8` reads reported for `0x10073520` at `0x1007374C`, `0x1007377C` and `0x100737AF` are reads of in-memory linked resource nodes, not of this on-disk header. Their meaning is unverified.

### prefixTag

Four bytes at payload offset `0x00`, the ASCII string `menu` in both chunks. `0x10071EF0` copies the payload unchanged; no listed reader reads this field. Its meaning beyond the literal tag is unverified.

### prefixPadding

Four bytes at payload offset `0x04`, four ASCII spaces (`0x20202020`) in both chunks. `0x10071EF0` copies it with the payload; no listed reader reads this field.

### payloadName

Eight bytes at payload offset `0x08`: a space-padded ASCII identifier, `sc_item ` in `ROM/118/113.DAT` and `sc_item_` in `ROM/118/115.DAT`. `0x10071EF0` copies it unchanged; no listed type-`0x51` reader reads it. The `+0x8` reads reported for `0x10073520` at `0x1007374C`, `0x1007377C` and `0x100737AF` read in-memory linked resource nodes, not this on-disk field. The meaning of the identifiers is unverified.

### headerWord

Little-endian `uint32_t` at payload offset `0x10`; it is zero in both chunks. `0x10071EF0` copies it with the payload; no listed reader reads this field. Its meaning is unverified.

### entryCount

Little-endian `uint32_t` at payload offset `0x14`: the number of 20-byte entries following the 24-byte payload header. It is `958` in both chunks, giving 19,160 bytes of entry table from payload offset `0x18` to `0x4AF0`. `0x10071EF0` copies it unchanged; no listed reader reads it as a typed field.

### key

Little-endian `uint32_t` at entry offset `0x00`. The 958 keys are distinct within each file and identical across both files; they range from `0` through `2047`. In each file the first four entries have keys `0`, `811`, `347` and `619`, and the remaining entries continue with `1`, `2`, `3` and so on; 142 values above `957` are present. `0x10071EF0` copies the entry table unchanged; no listed reader reads this field, and the key meaning is unverified.

### firstBlockOffset

Little-endian `uint32_t` at entry offset `0x04`, a payload-relative byte offset. Every value is a multiple of four and points inside the payload: the values span 46,368 through 191,992 across both chunks. In the measured chunks the blocks begin after the entry table and its lists. `0x10071EF0` copies it unchanged; no listed reader reads this field. The pointed-to block encoding is unverified.

### secondBlockOffset

Little-endian `uint32_t` at entry offset `0x08`, a payload-relative byte offset like `firstBlockOffset`. Every value is a multiple of four and points inside the payload; the values span 46,384 through 191,996 across both chunks. `0x10071EF0` copies it unchanged; no listed reader reads this field. The pointed-to block encoding is unverified.

### firstBlockListOffset

Little-endian `uint32_t` at entry offset `0x0C`, a payload-relative byte offset. In the measured chunks each points to a list: a little-endian `uint32_t` count followed by that many payload-relative `uint32_t` offsets to data blocks. The values span 19,184 through 50,052, the lists hold from 1 through 12 entries, and every element offset is a multiple of four and lies inside the payload. `0x10071EF0` copies it unchanged; no listed reader reads this field.

### secondBlockListOffset

Little-endian `uint32_t` at entry offset `0x10`, a payload-relative byte offset with the same measured role as `firstBlockListOffset`: a count followed by that many payload-relative block offsets. The values span 19,192 through 50,076. In every measured entry the count is 1, and its single element offset is a multiple of four and lies inside the payload. `0x10071EF0` copies it unchanged; no listed reader reads this field.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2` of `2` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk51Header` | once per type-0x51 chunk header | 2 | 2 |
| `Chunk51PayloadHeader` | once per type-0x51 chunk payload | 2 | 2 |
| `Chunk51Entry` | repeated after the 24-byte payload prefix (`entryCount` records) | 1,916 | 2 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunkName` | `char[4]` | +0x00 | constant | `"sc_i"` |
| `typeAndLength` | `uint32_t` | +0x04 | small set (2 values) | `1458129 (0x163FD1)` ×1, `1537233 (0x1774D1)` ×1; every value a multiple of 3 |
| `extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `prefixTag` | `char[4]` | +0x00 | constant | `"menu"` |
| `prefixPadding` | `char[4]` | +0x04 | constant | `"    "` |
| `payloadName` | `char[8]` | +0x08 | small set (2 values) | `"sc_item "` ×1, `"sc_item_"` ×1 |
| `headerWord` | `uint32_t` | +0x10 | always zero | `0` |
| `entryCount` | `uint32_t` | +0x14 | constant | `958 (0x3BE)` |
| `key` | `uint32_t` | +0x00 | widely variable | 0 .. 2047 (0x7FF), 958 distinct; most common `0` ×2, `1` ×2, `2` ×2, `3` ×2, `4` ×2 |
| `firstBlockOffset` | `uint32_t` | +0x04 | bounded range | 46368 (0xB520) .. 191992 (0x2EDF8), 1,893 distinct; every value a multiple of 4; most common `50296 (0xC478)` ×2, `51000 (0xC738)` ×2, `65596 (0x1003C)` ×2, `66308 (0x10304)` ×2, `88964 (0x15B84)` ×2 |
| `secondBlockOffset` | `uint32_t` | +0x08 | bounded range | 46384 (0xB530) .. 191996 (0x2EDFC), 1,888 distinct; every value a multiple of 4; most common `63076 (0xF664)` ×2, `68432 (0x10B50)` ×2, `68676 (0x10C44)` ×2, `69456 (0x10F50)` ×2, `74324 (0x12254)` ×2 |
| `firstBlockListOffset` | `uint32_t` | +0x0C | bounded range | 19184 (0x4AF0) .. 50052 (0xC384), 1,803 distinct; every value a multiple of 4; most common `19184 (0x4AF0)` ×2, `19580 (0x4C7C)` ×2, `19752 (0x4D28)` ×2, `19824 (0x4D70)` ×2, `20468 (0x4FF4)` ×2 |
| `secondBlockListOffset` | `uint32_t` | +0x10 | bounded range | 19192 (0x4AF8) .. 50076 (0xC39C), 1,804 distinct; every value a multiple of 4; most common `19572 (0x4C74)` ×2, `19744 (0x4D20)` ×2, `19816 (0x4D68)` ×2, `20460 (0x4FEC)` ×2, `21004 (0x520C)` ×2 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunkName` | `Chunk51Header` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `Chunk51Header` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `extension` | `Chunk51Header` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `prefixTag` | `Chunk51PayloadHeader` | `0x100732A0` (+0x10 from the chunk start at 0x100732DE) |
| `prefixPadding` | `Chunk51PayloadHeader` | `0x10071360` (+0x14 from the chunk start at 0x1007196A); `0x10071EF0` (+0x4 at 0x10071EF8); `0x100732A0` (+0x14 from the chunk start at 0x100732C1); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713); `0x10073520` (+0x14 from the chunk start at 0x100735F8, 0x100736F6) |
| `payloadName` | `Chunk51PayloadHeader` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `headerWord` | `Chunk51PayloadHeader` | `0x100732A0` (+0x10 at 0x100732DE); `0x10073520` (+0x20 from the chunk start at 0x1007367E) |
| `entryCount` | `Chunk51PayloadHeader` | `0x10071360` (+0x14 at 0x1007196A); `0x10071360` (+0x24 from the chunk start at 0x10071409, 0x1007141B, 0x10071451, 0x10071464); `0x100732A0` (+0x14 at 0x100732C1); `0x10073520` (+0x14 at 0x100735F8, 0x100736F6); `0x10073520` (+0x24 from the chunk start at 0x100735E9, 0x10073663, 0x100736D9) |
| `key` | `Chunk51Entry` | offset 0: not matched (every plain register read would match) |
| `firstBlockOffset` | `Chunk51Entry` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `secondBlockOffset` | `Chunk51Entry` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `firstBlockListOffset` | `Chunk51Entry` | none |
| `secondBlockListOffset` | `Chunk51Entry` | `0x100732A0` (+0x10 at 0x100732DE) |

Readers decoded: `0x10071360`, `0x10071E70`, `0x10071EA0`, `0x10071EF0`, `0x100732A0`, `0x10073520`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 80 | `sc_i` | 290,000 | 182,240 | 958 entries, 3922 first-list pointers, 958 second-list pointers |
| 82 | `sc_i` | 289,232 | 192,128 | 958 entries, 4851 first-list pointers, 958 second-list pointers |

Both lists start with a little-endian 32-bit count followed by that many 32-bit payload-relative offsets. In every entry the second list immediately follows the first. Except in the last entry, the next entry's first list begins immediately after this second list.

All integer fields are little-endian. Starting at file offset zero, read the word at chunk offset `+4`; take `word & 0x7F` as the type and decode the complete chunk length as `((word >> 7) & 0x7FFFF) * 16`. Advance by that length. For a type-`0x51` chunk, the payload starts at chunk offset `+0x10`; this path applies no type-specific decompression or encryption.

1. Read the 24-byte payload header: tag at `+0`, four spaces at `+4`, the 8-byte name at `+8`, `headerWord` at `+0x10`, and `entryCount` at `+0x14`.
2. Read `entryCount` entries of 20 bytes starting at `payload + 24`. Each entry holds `key`, `firstBlockOffset`, `secondBlockOffset`, `firstBlockListOffset` and `secondBlockListOffset`.
3. Each offset is relative to the payload and must be 4-byte aligned. `firstBlockOffset` and `secondBlockOffset` point to data blocks. Each list offset points to a `uint32_t` count followed by that many `uint32_t` payload-relative block offsets.
4. Check that the entry table, every list and every block offset stay inside the payload. The internal encoding of the blocks is unverified.

This C# example walks a resource file and prints the payload header and entries of each type-`0x51` chunk:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;
using System.Text;

static class Chunk51Reader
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

            if ((word & 0x7F) == 0x51)
            {
                int payload = offset + 16;
                int payloadLength = length - 16;
                if (payloadLength < 24)
                    throw new InvalidDataException("short type-0x51 payload header");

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

The verified resource path is:

- `0x100732A0` obtains the bytes of the requested DAT file and passes them to `0x10073520`.
- `0x10073520` walks the chunk chain by the 16-byte-header length and routes each chunk to `0x10071360`.
- `0x10071360` switches on the low seven bits of the type word; type `0x51` is not a special case, so it takes the default branch, allocates a generic resource object, calls `0x10071E70` to initialize it, and invokes its slot-7 loader.
- `0x10071E70` installs the generic resource vtable and initializes the resource prefix.
- `0x10071EF0` is the generic slot-7 loader: it reads the length word, computes the chunk length in bytes, and copies the entire chunk, including its 16-byte header, into the resource object.
- `0x10071EA0` is the generic resource's slot-8 handler; it is a single return instruction and reads nothing.

<!-- xidats:generated:begin readers -->
- `0x100732A0`
- `0x10073520`
- `0x10071360`
- `0x10071E70`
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
