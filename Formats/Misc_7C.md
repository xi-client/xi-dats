# `Misc_7C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `11` files, ids `6125..56498` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 11 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 11 files form the catalogue's Misc_7C group. All share one layout: a four-byte prefix carrying a stored length and a transform marker, a decoded table of 32-bit record offsets, and variable-length records. The format is not tied to a game feature in the data available: the catalogue records no load event for any of the 11 ids, and no lookup maps them yet.

The December routines that operate on this layout are listed under Readers: the buffer transform at `0x1008A980`, the record-index bound at `0x10096340`, and the record lookup at `0x10096310`. The callers of `0x1008A980` load localized and event-message DAT buffers, but no link from those call sites to these ids has been established.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6125 | ROM3/1/43.DAT | 752000 | 751996 | 8432 | 8431 | 0 | 0 |
| 6142 | ROM3/1/60.DAT | 690048 | 690044 | 7325 | 7324 | 0 | 0 |
| 6202 | ROM/22/19.DAT | 846716 | 846712 | 9549 | 9548 | 0 | 0 |
| 6345 | ROM/23/34.DAT | 686976 | 686972 | 7267 | 7266 | 0 | 0 |
| 55960 | ROM/177/91.DAT | 1343616 | 1343612 | 9221 | 9220 | 0 | 0 |
| 56314 | ROM/178/92.DAT | 967296 | 967292 | 7672 | 7671 | 0 | 0 |
| 56323 | ROM/178/101.DAT | 951424 | 951420 | 7520 | 7519 | 0 | 0 |
| 56401 | ROM/179/51.DAT | 1273216 | 1273212 | 11924 | 11923 | 0 | 0 |
| 56420 | ROM/179/70.DAT | 962432 | 962428 | 7785 | 7784 | 0 | 0 |
| 56468 | ROM/179/118.DAT | 932992 | 932988 | 7225 | 7224 | 0 | 0 |
| 56498 | ROM/180/20.DAT | 1148288 | 1148284 | 10437 | 10436 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | 4 |

After the prefix are decoded little-endian 32-bit record offsets and the record bytes. When the marker is `0x10`, both the table and the records are XORed byte-by-byte with `0x80`.

```cpp
struct Misc7CFilePrefix {
    uint8_t storedSize[3];
    uint8_t descrambleMarker;
    // Variable tail at offset 4: uint32_t recordOffsets[recordCount];
    // followed by recordBytes.
};
```

## Fields

### storedSize

Bytes 0 through 2 form an unsigned 24-bit little-endian value. In all 11 files it equals the file length minus four. The client never reads this field in the three listed readers: `0x1008A980` tests only byte 3, `0x10096340` reads the 32-bit word at offset 4, and `0x10096310` reads the offset table at offset 4 and the selected entry. Whether another client path checks the size is unverified.

### descrambleMarker

Byte 3 is `16` in all 11 files. `0x1008A980` reads it: when the value equals `0x10`, the routine XORs every byte from offset 4 to the supplied buffer length minus one with `0x80`, calls `0x1008A9C0`, and clears byte 3; when the value is zero or any other value, the routine returns without transforming the buffer. `0x10096340` and `0x10096310` read the decoded table but do not read the marker.

### recordOffsets

After decoding, a table of little-endian 32-bit offsets starts at offset 4 and its values are relative to offset 4. The first entry, at offset 4, is the table length in bytes and also the start of the record data, so the number of entries is that value divided by four. `0x10096340` reads the first entry and returns `(value - 4) >> 2`, the highest valid index. `0x10096310` reads a signed 16-bit index, rejects a negative index or an index above that highest value, and returns the address at offset 4 plus the selected offset; on failure it returns null. Across all 11 files the table length ranges from 28,900 to 47,696 bytes and there are 94,357 entries in total.

### recordBytes

The records follow the offset table. Each entry marks a record start; the next entry marks its end, and the final record runs to the end of the file. `0x10096310` returns only the start address of the selected record and reads no length; `0x10096340` and `0x1008A980` do not read record bytes. Across all 94,357 records the lengths range from 2 to 1,303 bytes, with 498 distinct lengths. The meaning of the record contents is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`11` of `11` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc7CFilePrefix` | once at file offset 0 | 11 | 11 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `storedSize` | `uint8_t[3]` | +0x00 | small set (11 values) | `78EB0C` ×1, `7C3C0E` ×1, `7C6D13` ×1, `7C790B` ×1, `7C7B0A` ×1, `7C8014` ×1, `7C840E` ×1, `7C8511` ×1, `7C870A` ×1, `7CAF0E` ×1, `7CC20E` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `storedSize` | `Misc7CFilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc7CFilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Leave the four-byte prefix in place and read bytes 0 through 2 as an unsigned 24-bit little-endian value. If byte 3 is `0x10`, XOR each byte from offset 4 through the end of the file with `0x80`. Read the first decoded 32-bit word at offset 4; it is the offset-table length in bytes. Divide it by four to get the entry count. Each entry is relative to byte 4. A record starts at `4 + offset[i]` and ends at `4 + offset[i + 1]`; the final record ends at the end of the file.

This sample reads `ROM3/1/43.DAT`, whose decoded table holds 8,432 records.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var records = ReadRecords(File.ReadAllBytes("ROM3/1/43.DAT"));
Console.WriteLine(records.Count); // 8432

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
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

These routines match the transform and offset-table operations in the files. No link from these routines to the 11 file ids or to a game feature is established.

- `0x1008A980` applies the marker-controlled XOR to bytes after the prefix and clears the marker.
- `0x10096340` derives the highest valid record index from the first offset-table word.
- `0x10096310` rejects negative or out-of-range signed indices; otherwise it returns the selected record address.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6125 | `ROM3/1/43.DAT` | 752000 | unknown |
| 6142 | `ROM3/1/60.DAT` | 690048 | unknown |
| 6202 | `ROM/22/19.DAT` | 846720 | unknown |
| 6345 | `ROM/23/34.DAT` | 686976 | unknown |
| 55960 | `ROM/177/91.DAT` | 1343616 | unknown |
| 56314 | `ROM/178/92.DAT` | 967296 | unknown |
| 56323 | `ROM/178/101.DAT` | 951424 | unknown |
| 56401 | `ROM/179/51.DAT` | 1273216 | unknown |
| 56420 | `ROM/179/70.DAT` | 962432 | unknown |
| 56468 | `ROM/179/118.DAT` | 932992 | unknown |
| 56498 | `ROM/180/20.DAT` | 1148288 | unknown |
<!-- xidats:generated:end files -->
