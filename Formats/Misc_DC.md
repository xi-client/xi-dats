# `Misc_DC`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `9` files, ids `6185..68218` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 9 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

The nine catalogued files on this page are grouped by the catalogue as an unclassified-prefix bucket named for the byte `0xDC`; in the current install the two files `ROM/22/44.DAT` and `ROM/22/45.DAT` begin with `0xF4` instead, because the first byte is the low byte of the stored length. No load of these file ids was observed; their game purpose, loader and load timing are unverified.

All nine files share a four-byte prefix and a decoded offset-table container. Bytes 0 through 2 hold an unsigned little-endian 24-bit count equal to the file length minus four, byte 3 is the `0x10` transform marker, and the remaining bytes hold little-endian record offsets followed by variable-length records. `0x1008A980` applies the XOR-0x80 transform when byte 3 is `0x10`; `0x10096340` derives the greatest valid record index from the first table word; `0x10096310` returns a pointer to the selected record. The record contents have not been semantically identified, and no route from these nine file ids to these routines is established.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6185 | ROM4/0/104.DAT | 825312 | 825308 | 9606 | 9605 | 0 | 0 |
| 6227 | ROM/22/44.DAT | 918008 | 918004 | 12059 | 12058 | 0 | 0 |
| 6228 | ROM/22/45.DAT | 918008 | 918004 | 12112 | 12111 | 0 | 0 |
| 55887 | ROM/177/18.DAT | 1151200 | 1151196 | 7272 | 7271 | 0 | 0 |
| 56367 | ROM/179/17.DAT | 1133280 | 1133276 | 9463 | 9462 | 0 | 0 |
| 56443 | ROM/179/93.DAT | 1153248 | 1153244 | 10493 | 10492 | 0 | 0 |
| 56525 | ROM/180/47.DAT | 1779936 | 1779932 | 16103 | 16102 | 0 | 0 |
| 68214 | ROM/216/58.DAT | 691424 | 691420 | 7335 | 7334 | 0 | 0 |
| 68218 | ROM/224/118.DAT | 691936 | 691932 | 7355 | 7354 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---:|
| **header-size** | 4 |

```cpp
#pragma pack(push, 1)
struct MiscDcFileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count of the tail
    uint8_t descrambleMarker;      // +0x03: 0x10 in every file
};
#pragma pack(pop)
// Variable tail from +0x04, after decoding:
// uint32_t recordStartOffsets[firstRecordOffset / 4]; // relative to +0x04
// uint8_t recordBytes[...]; // through the end of the file
```

Let B be file offset 4. After decoding, the first little-endian uint32 at B is both the byte length of the offset table and the relative offset of record 0, so the table holds that value divided by four entries. Each entry is the start of one record relative to B; the next entry ends its span, and the final span ends at EOF. The first three bytes at offset 0 do not affect this parsing except as a stored length; the listed client readers begin at offset 3 or 4.

## Fields

### payloadByteCountLe

The three bytes at offsets 0 through 2 form an unsigned little-endian 24-bit count of the bytes after the four-byte header; it equals the file length minus four in all nine files. Its low byte is why seven files begin with `0xDC` and two begin with `0xF4`; the value is a length, not a type tag. The census records 8 distinct values: `DC281B` A-1, `DC4A11` A-1, `DC8C0A` A-1, `DC8E0A` A-1, `DC9011` A-1, `DC970C` A-1, `DC9811` A-1, `F4010E` A-2. The listed December readers never read these three bytes: `0x1008A980` reads only byte 3 and uses its caller-supplied length, while `0x10096340` and `0x10096310` access the table from offset 4. Whether another client path uses the stored count is unverified.

### descrambleMarker

The byte at offset 3; the census records `16 (0x10)` in all 9 files. `0x1008A980` reads it: when it is `0x10`, the routine XORs every byte from offset 4 up to, but not including, the caller-supplied buffer length with `0x80`, calls a helper that returns without modifying the buffer, and stores `0` back into byte 3. A zero or any other marker makes the routine return without changing the buffer. `0x10096340` and `0x10096310` do not read this byte.

### recordStartOffsets

After the marker transform, this variable-length array starts at file offset 4. Its entries are little-endian 32-bit byte offsets relative to offset 4; the first entry also equals the table's byte length, so the entry count is that value divided by four. Across the 9 files the tables hold 91,798 entries in total, 7,272 to 16,103 per file, and their byte lengths range from 29,088 to 64,412. `0x10096340` reads the first word at offset 4 and returns `(value - 4) >> 2`, the greatest valid zero-based index, or -1 for a null buffer. `0x10096310` rejects a negative signed 16-bit index or an index greater than that value; otherwise it reads the entry at offset 4 plus four times the index and returns offset 4 plus that value. Every entry is a record start, including the last entry.

### recordBytes

The variable byte spans that follow the offset table. Entry i marks a record start; the next entry marks its end, and the final record ends at the file end. Across the 9 files there are 91,798 records with spans from 2 through 1,479 bytes and 502 distinct lengths; no span is empty. `0x1008A980` XORs these bytes with `0x80` together with the table when the marker is `0x10`. `0x10096310` returns a pointer to the selected record start; apart from that pointer and the transform, the listed readers do not inspect the record contents. The record encoding and meaning are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`9` of `9` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscDcFileHeader` | once at file offset 0 | 9 | 9 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (8 values) | `DC281B` ×1, `DC4A11` ×1, `DC8C0A` ×1, `DC8E0A` ×1, `DC9011` ×1, `DC970C` ×1, `DC9811` ×1, `F4010E` ×2 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `MiscDcFileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscDcFileHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

On disk, keep bytes 0..3 intact. Check that the 24-bit little-endian value in bytes 0..2 equals the file length minus four. If byte 3 is `0x10`, XOR every byte from offset 4 through EOF with `0x80`, then set byte 3 to zero; a zero marker is left as it is, and no other marker occurs in these nine files. Read the first little-endian uint32 at offset 4 as the table byte length; divide it by four to get the entry count. Read that many little-endian uint32 offsets starting at offset 4, each relative to offset 4: record i begins at `4 + offset[i]`. The next offset ends a record, and the final record ends at EOF.

This program parses `ROM4/0/104.DAT`, whose table holds 9,606 entries and is 38,424 bytes long.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var records = ReadRecords(File.ReadAllBytes("ROM4/0/104.DAT"));
Console.WriteLine(records.Count); // 9606

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> ReadRecords(byte[] source)
{
    if (source.Length < 8)
        throw new InvalidDataException("file has no offset table");

    int declaredBytes = source[0] | (source[1] << 8) | (source[2] << 16);
    if (declaredBytes != source.Length - 4)
        throw new InvalidDataException("prefix length does not match file size");

    var bytes = (byte[])source.Clone();
    if (bytes[3] == 0x10)
    {
        for (int at = 4; at < bytes.Length; ++at)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int index = 0; index < count; ++index)
    {
        uint start = ReadU32(bytes, 4 + index * 4);
        uint end = index + 1 < count
            ? ReadU32(bytes, 8 + index * 4)
            : checked((uint)(bytes.Length - 4));
        if (index == 0 && start != tableBytes)
            throw new InvalidDataException("first record does not follow the table");
        if (start < tableBytes || start >= bytes.Length - 4 ||
            end <= start || end > bytes.Length - 4)
            throw new InvalidDataException("record offset outside the file or out of order");
        int fileStart = checked(4 + (int)start);
        int fileEnd = checked(4 + (int)end);
        records.Add(bytes.AsMemory(fileStart, fileEnd - fileStart));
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

These routines implement the container transform and offset-table access; no link from the nine file ids to them or to a game feature is established.

- `0x1008A980` checks byte 3 and, for `0x10`, XORs bytes from offset 4 up to the supplied buffer length with `0x80`, calls a helper that returns without changing the buffer, and clears the marker.
- `0x10096340` returns `(first table word - 4) >> 2`, the greatest valid record index, or -1 for a null buffer.
- `0x10096310` rejects a negative signed 16-bit index or one above that greatest index; otherwise it returns offset 4 plus the selected table entry's offset.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6185 | `ROM4/0/104.DAT` | 825312 | unknown |
| 6227 | `ROM/22/44.DAT` | 917984 | unknown |
| 6228 | `ROM/22/45.DAT` | 917984 | unknown |
| 55887 | `ROM/177/18.DAT` | 1151200 | unknown |
| 56367 | `ROM/179/17.DAT` | 1133280 | unknown |
| 56443 | `ROM/179/93.DAT` | 1153248 | unknown |
| 56525 | `ROM/180/47.DAT` | 1779936 | unknown |
| 68214 | `ROM/216/58.DAT` | 691424 | unknown |
| 68218 | `ROM/224/118.DAT` | 691936 | unknown |
<!-- xidats:generated:end files -->
