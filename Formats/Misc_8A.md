# `Misc_8A`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `2` files, ids `33188..33190` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 2 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

These two index files each begin with the byte `0x8A` and are exactly 1,020 bytes. Each file is an array of 170 fixed six-byte slots. The first 133 slots are populated entries; the remaining 37 slots are all zero padding. Each populated entry stores a 16-bit identifier, a 16-bit offset and a 16-bit byte length, all little-endian.

The two files carry the same identifier sequence in the same order, but their offsets and lengths differ. In each file the entries are contiguous: the first offset is 0 and every later offset equals the previous offset plus the previous length. The final offset plus length equals the exact byte size of the next ROM file in the catalogue: file id 33188 covers the 19,075 bytes of file id 33189 (`ROM/76/27.DAT`), and file id 33190 covers the 24,814 bytes of file id 33191 (`ROM/119/65.DAT`). Cutting the paired payload at each entry's offset and length yields 133 zero-terminated byte chunks. In id 33189 the chunks are Japanese text largely made of high-byte double-byte characters; in id 33191 they are English text, mostly ASCII. Every chunk begins with `0x07` and ends with `0x00`; the visible text consists of chat command names and descriptions, for example `/say`, `/shout`, `/ver` and `/?`.

No client reader function has been identified for this group, and the catalogue records no observed client load of either file. The pairing and chunk interpretation above are established from the stored bytes, offsets, lengths and file sizes, not from a client reader; the purpose, loader and load timing remain unverified.

## Layout

| Property | Value |
|---|---:|
| **record-size** | `6` |

```cpp
#pragma pack(push, 1)
struct Misc8AEntry {
    uint16_t entryId;
    uint16_t payloadOffset;
    uint16_t payloadLength;
};
#pragma pack(pop)
```

## Fields

### entryId

Little-endian `uint16_t` at file offset 0 of each six-byte slot. In the 133 populated slots it is a nonzero identifier from 1 through 315, with 128 distinct identifiers per file (five identifiers occur twice in the sequence); the 37 padding slots hold 0. Both files list the same identifier sequence in the same order. The census values column records the full distribution over all slots. No client reader has been identified for this format, so the client never reads this field through an identified reader; its meaning and use remain unverified.

### payloadOffset

Little-endian `uint16_t` at file offset 2 of each six-byte slot, giving the byte offset of the entry's chunk inside the paired payload file (id 33189 for index file 33188, id 33191 for index file 33190). Populated entries start at 0 and each offset equals the sum of the preceding lengths, so they partition the whole paired payload (19,075 bytes for the first pair, 24,814 bytes for the second). Padding slots hold 0. No client reader has been identified for this format, so the client never reads this field through an identified reader; its meaning and use remain unverified.

### payloadLength

Little-endian `uint16_t` at file offset 4 of each six-byte slot, the length in bytes of the entry's chunk in the paired payload file. Every populated entry has a nonzero length, and each offset plus length stays within the paired file; the final one reaches its end exactly. Padding slots hold 0. No client reader has been identified for this format, so the client never reads this field through an identified reader; its meaning and use remain unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2` of `2` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc8AEntry` | repeated from file offset 0 (as many as fit) | 340 | 2 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `entryId` | `uint16_t` | +0x00 | widely variable | 0 .. 315 (0x13B), 129 distinct; most common `0` ×74, `61 (0x3D)` ×4, `80 (0x50)` ×4, `100 (0x64)` ×4, `102 (0x66)` ×4 |
| `payloadOffset` | `uint16_t` | +0x02 | widely variable | 0 .. 24728 (0x6098), 263 distinct; most common `0` ×76, `4268 (0x10AC)` ×2, `14436 (0x3864)` ×2, `212 (0xD4)` ×1, `277 (0x115)` ×1 |
| `payloadLength` | `uint16_t` | +0x04 | widely variable | 0 .. 460 (0x1CC), 174 distinct; most common `0` ×74, `45 (0x2D)` ×4, `66 (0x42)` ×4, `71 (0x47)` ×4, `85 (0x55)` ×4 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Six-byte little-endian entries follow one another from offset 0 to the end of the 1,020-byte file. Stop at the first slot whose three fields are all zero; the remaining slots to the end of the file are padding. Each populated entry slices `payloadLength` bytes at `payloadOffset` from the paired payload file. No compression, encryption or scrambling is verified for either file.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static void ParseMisc8A(string indexFile, string payloadFile)
{
    byte[] index = File.ReadAllBytes(indexFile);
    byte[] payload = File.ReadAllBytes(payloadFile);
    if (index.Length != 1020 || index[0] != 0x8A)
        throw new InvalidDataException("not a Misc_8A index file");
    long nextOffset = 0;
    for (int at = 0; at < index.Length; at += 6)
    {
        ushort id = BinaryPrimitives.ReadUInt16LittleEndian(index.AsSpan(at, 2));
        ushort offset = BinaryPrimitives.ReadUInt16LittleEndian(index.AsSpan(at + 2, 2));
        ushort length = BinaryPrimitives.ReadUInt16LittleEndian(index.AsSpan(at + 4, 2));
        if (id == 0 && offset == 0 && length == 0)
            break;
        if (offset != nextOffset || offset + length > payload.Length)
            throw new InvalidDataException("entry does not continue the payload");
        Console.WriteLine($"id {id}: {length} bytes at {offset}, first byte 0x{payload[offset]:X2}");
        nextOffset = offset + length;
    }
    if (nextOffset != payload.Length)
        throw new InvalidDataException("entries do not cover the payload file");
}
```

## Readers

No client reader function has been identified for this format, and no reader address is listed. Both the index and payload files are documented from their stored bytes only; their loading path remains unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 33188 | `ROM/76/26.DAT` | 1020 | unknown |
| 33190 | `ROM/119/64.DAT` | 1020 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

