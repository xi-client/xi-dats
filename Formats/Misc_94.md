# `Misc_94`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `15` files, ids `6122..69126` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 15 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 15 files are the unclassified group whose first byte is `0x94`. That byte is the low byte of the three-byte payload length stored at offsets `0..2`, not a separate type tag. The files share the offset-record-table container layout: a four-byte prefix followed by a decoded table of 32-bit record offsets and variable-length record bytes. The listed client routines transform the tail and resolve records from that table, but no lookup ties these file ids to a game feature, the catalogue marks none of them as seen loaded, and the meaning of the record contents is unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6122 | ROM3/1/40.DAT | 711832 | 711828 | 7608 | 7607 | 0 | 0 |
| 6147 | ROM3/1/65.DAT | 697752 | 697748 | 7459 | 7458 | 0 | 0 |
| 6153 | ROM3/1/71.DAT | 707992 | 707988 | 7609 | 7608 | 0 | 0 |
| 6182 | ROM4/0/101.DAT | 746644 | 746640 | 8170 | 8169 | 0 | 0 |
| 6236 | ROM/22/53.DAT | 916144 | 916140 | 12061 | 12060 | 0 | 0 |
| 55918 | ROM/177/49.DAT | 1464984 | 1464980 | 11870 | 11869 | 0 | 0 |
| 55932 | ROM/177/63.DAT | 1194392 | 1194388 | 7994 | 7993 | 0 | 0 |
| 55944 | ROM/177/75.DAT | 1269144 | 1269140 | 8951 | 8950 | 0 | 0 |
| 55968 | ROM/167/1.DAT | 1510552 | 1510548 | 12260 | 12259 | 0 | 0 |
| 56454 | ROM/179/104.DAT | 1163416 | 1163412 | 10630 | 10629 | 0 | 0 |
| 57946 | ROM/186/98.DAT | 775832 | 775828 | 10268 | 10267 | 6 | 7 |
| 68815 | ROM/216/71.DAT | 1162136 | 1162132 | 7375 | 7374 | 0 | 0 |
| 69120 | ROM/281/96.DAT | 981912 | 981908 | 7389 | 7388 | 0 | 0 |
| 69122 | ROM/281/98.DAT | 981912 | 981908 | 7389 | 7388 | 0 | 0 |
| 69126 | ROM/288/62.DAT | 987288 | 987284 | 7492 | 7491 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

The prefix is followed by little-endian 32-bit record offsets and then the record bytes. When byte `3` is `0x10`, bytes from offset `4` onward are XORed with `0x80`. Every offset is relative to byte `4`.

```cpp
struct Misc94FilePrefix {
    uint8_t fileSizeMinusFour[3];
    uint8_t descrambleMarker;
    // Variable tail: uint32_t recordStartOffsets[recordCount];
    // Followed by recordBytes.
};
```

## Fields

### fileSizeMinusFour

Offsets `0..2` form an unsigned 24-bit little-endian value. In all 15 files it equals the file length minus four. The listed readers never read these three bytes: `0x1008A980` reads only byte `3` and takes the buffer length as a separate argument, while `0x10096340` and `0x10096310` read the offset table starting at offset `4`. Whether another client path uses the stored size is unverified.

### descrambleMarker

Byte `3` is `0x10` in all 15 files. `0x1008A980` reads this byte; when it is `0x10`, the routine XORs every byte from offset `4` up to, but not including, the supplied buffer length with `0x80`, calls `0x1008A9C0` (which returns without changing the buffer), clears this byte to zero, and returns the final offset. For any other value it leaves the buffer and marker unchanged. `0x10096340` and `0x10096310` read the decoded offset table but not the marker.

### recordStartOffsets

This variable-length array begins at offset `4` after decoding. The first little-endian 32-bit value is the byte offset of record 0 relative to byte `4`, and it also gives the table length in bytes; the record area begins at file offset `4 + firstRecordOffset`. Further values at file offsets `8`, `12` and so on are the offsets of records `1`, `2` and so on relative to byte `4`, so the whole table is the contiguous dword array that starts at file offset `4`. `0x10096340` reads the first value and returns `(value - 4) >> 2`, the highest valid record index (or unsigned -1 for a null header). `0x10096310` rejects a negative index or an index above that result, then reads the selected offset: for index 0 the first table value, otherwise the entry at index minus one in the following array. It adds that offset to byte `4` and returns the resulting record address; it does not check the order or bounds of the offset. Across all 15 files there are 134,525 entries total, with 7,375 to 12,260 entries per file; the table length ranges from 29,500 to 49,040 bytes. In 14 files the offsets strictly increase. In id 57946 (`ROM/186/98.DAT`), seven entries after the first repeat the first-record offset (`41072`), so those indices resolve to record 0.

### recordBytes

The record data follows the offset table. `0x10096310` returns a pointer to the start of the selected record and does not inspect its bytes. `0x1008A980` XORs these bytes with `0x80` along with the table when the marker is `0x10`. In the 14 files whose offsets strictly increase, the successive offsets and the end of the file define 124,257 record spans of 2 to 1,474 bytes (463 distinct lengths). The listed routines do not decode the record bytes themselves; their contents are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`15` of `15` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc94FilePrefix` | once at file offset 0 | 15 | 15 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `fileSizeMinusFour` | `uint8_t[3]` | +0x00 | small set (14 values) | `90640B` ×1, `940C17` ×1, `94100F` ×1, `943912` ×1, `945A16` ×1, `945D13` ×1, `94A50A` ×1, `94BB11` ×1, `94C011` ×1, `94CD0A` ×1, `94D60B` ×1, `94DC0A` ×1, `94FB0E` ×2, `ACFA0D` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `fileSizeMinusFour` | `Misc94FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc94FilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Check that the 24-bit little-endian value at offsets `0..2` equals the file length minus four. Leave the four-byte prefix in place. If byte `3` is `0x10`, XOR every byte from offset `4` through the end of the file with `0x80` and clear byte `3`. Read the 32-bit little-endian dword at offset `4`: it is both the offset of record 0 and the byte length of the offset table relative to byte `4`. The entry count is that value divided by four. Entry `i` sits at file offset `4 + 4 * i`; add its value to byte `4` to locate record `i`.

This sample reads `ROM3/1/40.DAT`, whose decoded table contains 7,608 entries.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var offsets = ReadRecordOffsets(File.ReadAllBytes("ROM3/1/40.DAT"));
Console.WriteLine(offsets.Count); // 7608

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<uint> ReadRecordOffsets(byte[] source)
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
    var offsets = new List<uint>(count);
    for (var index = 0; index < count; index++)
    {
        var offset = ReadU32(bytes, 4 + index * 4);
        if (offset < tableBytes || offset > bytes.Length - 4)
            throw new InvalidDataException("record offset outside the payload");
        offsets.Add(offset);
    }
    return offsets;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

These routines match the marker transform and offset-table operations in the files. No link from these routines to the 15 file ids or to a game feature is established.

- `0x1008A980` checks byte `3`; when it is `0x10`, XORs every byte from offset `4` to the supplied buffer length with `0x80`, calls `0x1008A9C0`, clears the marker, and returns the final offset.
- `0x10096340` returns unsigned -1 for a null header; otherwise it computes `(firstRecordOffset - 4) >> 2`, the highest valid record index.
- `0x10096310` rejects negative or out-of-range indices and otherwise returns byte `4` plus the selected record offset.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6122 | `ROM3/1/40.DAT` | 711832 | unknown |
| 6147 | `ROM3/1/65.DAT` | 697752 | unknown |
| 6153 | `ROM3/1/71.DAT` | 707992 | unknown |
| 6182 | `ROM4/0/101.DAT` | 746648 | unknown |
| 6236 | `ROM/22/53.DAT` | 916120 | unknown |
| 55918 | `ROM/177/49.DAT` | 1464984 | unknown |
| 55932 | `ROM/177/63.DAT` | 1194392 | unknown |
| 55944 | `ROM/177/75.DAT` | 1269144 | unknown |
| 55968 | `ROM/167/1.DAT` | 1510552 | unknown |
| 56454 | `ROM/179/104.DAT` | 1163416 | unknown |
| 57946 | `ROM/186/98.DAT` | 775832 | unknown |
| 68815 | `ROM/216/71.DAT` | 1162136 | unknown |
| 69120 | `ROM/281/96.DAT` | 981912 | unknown |
| 69122 | `ROM/281/98.DAT` | 981912 | unknown |
| 69126 | `ROM/288/62.DAT` | 987288 | unknown |
<!-- xidats:generated:end files -->
