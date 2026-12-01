# `Misc_A8`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `16` files, ids `6217..86200` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 16 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

These 16 files share a four-byte prefix, an XOR-encoded offset table, and variable-length records. Bytes 0 through 2 form a little-endian 24-bit value equal to the file length minus four, and byte 3 is `0x10`. The page groups files whose first byte happens to be `0xA8`; that byte is the low byte of the 24-bit length, not a separate format identifier. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Their game purpose, lookup, and load timing remain unverified. The routines below establish how a matching buffer is transformed and indexed, but they do not establish which feature requests these ids.

## Layout

| **header-size** | `4` |

After the prefix are little-endian 32-bit record offsets followed by the record bytes. When the marker is `0x10`, both the table and the records are XORed byte-by-byte with `0x80`. Offsets are relative to the address at byte 4.

```cpp
struct MiscA8FilePrefix {
    uint8_t fileSizeMinusFour[3];
    uint8_t descrambleMarker;
    // Variable tail at +0x04 after decoding:
    // uint32_t recordStartOffsets[recordCount]; // little-endian, relative to +0x04
    // uint8_t recordBytes[];
};
```

## Fields

### fileSizeMinusFour

Bytes 0 through 2 form an unsigned 24-bit little-endian value. In all 16 files it equals the file length minus four. The client never reads this field in the three listed readers: `0x1008A890` reads byte 3 and transforms bytes from offset 4, `0x10096250` reads the first table word at offset 4, and `0x10096220` reads a selected table word. Whether another client path uses the size value is unverified.

### descrambleMarker

Byte 3 is `0x10` in all 16 files. September `0x1008A890` checks it at `0x1008A895`; when it is `0x10`, the routine XORs every byte from offset 4 up to, but not including, the supplied length with `0x80`, then clears byte 3. `0x10096250` and `0x10096220` read the decoded table but do not read the marker.

### recordStartOffsets

This variable-length array begins at offset 4 after decoding. Its little-endian 32-bit values are byte offsets relative to the address at offset 4. The first value equals the table length in bytes, so the entry count is that value divided by four. September `0x10096250` reads the first value and computes the highest valid index as `(value - 4) >> 2`; `0x10096220` rejects a negative or out-of-range signed index, then returns the address at offset 4 plus the selected value. Each file holds between 7,297 and 11,403 entries, and its table is between 29,188 and 45,612 bytes long.

### recordBytes

The records follow the offset table. Each offset marks a record start; the next offset marks its end, and the final record ends at EOF. September `0x10096220` returns a pointer to the selected record. Record lengths range from 4 to 1,479 bytes, and no record is empty. The internal structure, text encoding, and game meaning of the record bytes are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`16` of `16` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscA8FilePrefix` | once at file offset 0 | 16 | 16 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `fileSizeMinusFour` | `uint8_t[3]` | +0x00 | small set (14 values) | `A82210` ×1, `A82A0B` ×1, `A84E0E` ×2, `A8620E` ×1, `A86A0E` ×1, `A86B0C` ×1, `A86F0E` ×1, `A88915` ×1, `A8A311` ×1, `A8C90F` ×1, `A8CA11` ×1, `A8D012` ×2, `A8EE11` ×1, `A8FF0E` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `fileSizeMinusFour` | `MiscA8FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscA8FilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read bytes 0 through 2 as an unsigned 24-bit little-endian value and leave the four-byte prefix intact. If byte 3 is `0x10`, XOR each byte from offset 4 through EOF with `0x80`, then clear the marker. Read the first decoded 32-bit word at offset 4; it is the offset-table length in bytes. Divide it by four to get the entry count. Each entry is relative to byte 4. A record starts at `4 + offset[i]` and ends at `4 + offset[i + 1]`; the final record ends at EOF.

This sample reads `ROM/22/34.DAT` and prints how many records its decoded table holds.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var records = ReadRecords(File.ReadAllBytes("ROM/22/34.DAT"));
Console.WriteLine(records.Count);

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

These routines match the transform and offset-table operations in the files. No link from these routines to the 16 file ids or to a game feature is established.

- `0x1008A890` applies the marker-controlled XOR to bytes after the prefix and clears the marker.
- `0x10096250` derives the highest valid record index from the first offset-table word.
- `0x10096220` rejects negative or out-of-range signed indices; otherwise it returns the selected record address.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6217 | `ROM/22/34.DAT` | 813996 | unknown |
| 6259 | `ROM/22/76.DAT` | 731820 | unknown |
| 55885 | `ROM/177/16.DAT` | 1156012 | unknown |
| 55920 | `ROM/177/51.DAT` | 1175212 | unknown |
| 56043 | `ROM/177/118.DAT` | 1411500 | unknown |
| 56286 | `ROM/178/64.DAT` | 944812 | unknown |
| 56312 | `ROM/178/90.DAT` | 942764 | unknown |
| 56377 | `ROM/179/27.DAT` | 1034668 | unknown |
| 56427 | `ROM/179/77.DAT` | 946092 | unknown |
| 56452 | `ROM/179/102.DAT` | 1165996 | unknown |
| 56491 | `ROM/180/13.DAT` | 982956 | unknown |
| 56505 | `ROM/180/27.DAT` | 937644 | unknown |
| 56512 | `ROM/180/34.DAT` | 937644 | unknown |
| 85911 | `ROM9/6/17.DAT` | 1233068 | unknown |
| 85912 | `ROM9/6/18.DAT` | 1233068 | unknown |
| 86200 | `ROM9/6/30.DAT` | 1057452 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 84669c0a3051d7bde93497d39be879ceb3e3c92eb54525974c844b798f2cee1c -->
