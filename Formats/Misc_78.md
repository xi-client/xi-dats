# `Misc_78`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `18` files, ids `6204..86206` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 18 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

These 18 files have a four-byte prefix, an XOR-encoded offset table, and variable-length records. In this set, bytes 0 through 2 form a little-endian 24-bit value equal to the file length minus four; byte 3 is `0x10`. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Their game purpose, lookup, and load timing remain unverified. The routines below establish how a matching buffer is transformed and indexed, but do not establish which feature requests these ids.

## Layout

| **header-size** | 4 |

After the prefix are little-endian 32-bit record offsets and the record bytes. When the marker is `0x10`, both the table and records are XORed byte-by-byte with `0x80`. Offsets are relative to the address at byte 4.

```cpp
struct Misc78FilePrefix {
    uint8_t fileSizeMinusFour[3];
    uint8_t descrambleMarker;
    // Variable tail: uint32_t recordStartOffsets[recordCount];
    // Followed by recordBytes.
};
```

## Fields

### fileSizeMinusFour

Bytes 0 through 2 form an unsigned 24-bit little-endian value. In all 18 files it equals the file length minus four. The client never reads this field in the three listed readers: `0x1008A890` reads byte 3 and transforms bytes from offset 4, `0x10096250` reads the first table word at offset 4, and `0x10096220` reads a selected table word. Whether another client path uses the size value is unverified.

### descrambleMarker

Byte 3 is `0x10` in all 18 files. `0x1008A890` checks it; when it is `0x10`, the routine XORs every byte from offset 4 through the supplied buffer length with `0x80`, then clears byte 3. `0x10096250` and `0x10096220` read the decoded table but do not read the marker.

### recordStartOffsets

This variable-length array begins at offset 4 after decoding. Its little-endian 32-bit values are byte offsets relative to the address at offset 4. The first value equals the table length in bytes, so the entry count is that value divided by four. `0x10096250` reads the first value and computes the highest valid index as `(value - 4) >> 2`. `0x10096220` rejects a negative or out-of-range signed index, then returns the address at offset 4 plus the selected value. Across all 18 files there are 167,932 entries total, with 7,318 to 15,292 entries per file; table lengths range from 29,272 to 61,168 bytes.

### recordBytes

The records follow the offset table. Each offset marks a record start; the next offset marks its end, and the final record ends at EOF. `0x10096220` returns a pointer to the selected record. Across all 167,932 records, lengths range from 2 to 1,264 bytes, with 551 distinct lengths and no empty records. The meaning of the record contents is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`18` of `18` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc78FilePrefix` | once at file offset 0 | 18 | 18 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `fileSizeMinusFour` | `uint8_t[3]` | +0x00 | widely variable | 17 distinct; element values 10 (0xA) .. 233 (0xE9); most common `78BE11` ×2, `780D12` ×1, `78560D` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `fileSizeMinusFour` | `Misc78FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc78FilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read bytes 0 through 2 as an unsigned 24-bit little-endian value and leave the four-byte prefix intact. If byte 3 is `0x10`, XOR each byte from offset 4 through EOF with `0x80`, then clear the marker. Read the first decoded 32-bit word at offset 4; it is the offset-table length in bytes. Divide it by four to get the entry count. Each entry is relative to byte 4. A record starts at `4 + offset[i]` and ends at `4 + offset[i + 1]`; the final record ends at EOF.

This sample reads `ROM/22/21.DAT`, whose decoded table contains 9,751 records.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var records = ReadRecords(File.ReadAllBytes("ROM/22/21.DAT"));
Console.WriteLine(records.Count); // 9751

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> ReadRecords(byte[] source)
{
    if (source.Length < 8)
        throw new InvalidDataException("file has no offset table");
    var storedLength = source[0] | (source[1] << 8) | (source[2] << 16);
    if (storedLength != source.Length - 4)
        throw new InvalidDataException("prefix length does not match file size");

    var bytes = (byte[])source.Clone();
    if (bytes[3] == 0x10)
    {
        for (var at = 4; at < bytes.Length; at++)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }

    var tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");
    var count = checked((int)(tableBytes / 4));
    var records = new List<ReadOnlyMemory<byte>>(count);
    for (var index = 0; index < count; index++)
    {
        var start = ReadU32(bytes, 4 + index * 4);
        var end = index + 1 < count
            ? ReadU32(bytes, 4 + (index + 1) * 4)
            : checked((uint)(bytes.Length - 4));
        if (start < tableBytes || end < start || end > bytes.Length - 4)
            throw new InvalidDataException("invalid record offset");
        var fileStart = checked(4 + (int)start);
        records.Add(bytes.AsMemory(fileStart, checked((int)(end - start))));
    }
    return records;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

These routines match the transform and offset-table operations in the files. No link from these routines to the 18 file ids or to a game feature is established.

- `0x1008A890` applies the marker-controlled XOR to bytes after the prefix and clears the marker.
- `0x10096250` derives the highest valid record index from the first offset-table word.
- `0x10096220` rejects negative or out-of-range signed indices; otherwise it returns the selected record address.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6204 | `ROM/22/21.DAT` | 874108 | unknown |
| 6242 | `ROM2/13/53.DAT` | 886140 | unknown |
| 6248 | `ROM2/13/57.DAT` | 846204 | unknown |
| 6255 | `ROM2/13/60.DAT` | 713340 | unknown |
| 6265 | `ROM/22/82.DAT` | 703868 | unknown |
| 6273 | `ROM2/13/61.DAT` | 883068 | unknown |
| 6361 | `ROM/23/50.DAT` | 1398396 | unknown |
| 55896 | `ROM/177/27.DAT` | 1183100 | unknown |
| 55978 | `ROM/177/96.DAT` | 1415036 | unknown |
| 56017 | `ROM/167/39.DAT` | 1162876 | unknown |
| 56031 | `ROM/167/48.DAT` | 1356412 | unknown |
| 56295 | `ROM/178/73.DAT` | 963964 | unknown |
| 56328 | `ROM/178/106.DAT` | 1021052 | unknown |
| 56493 | `ROM/180/15.DAT` | 1217916 | unknown |
| 68238 | `ROM/371/65.DAT` | 689020 | unknown |
| 68519 | `ROM/238/88.DAT` | 831868 | unknown |
| 85916 | `ROM/315/110.DAT` | 1162876 | unknown |
| 86206 | `ROM9/6/36.DAT` | 942460 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked ee0c02dce347de0b957a7abe73f13c70e3abdf7c8f1d1298d86a8fd93748fac9 -->
