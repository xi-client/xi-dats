# `Misc_B4`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `9` files, ids `6219..68217` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 9 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

The page name comes from the first byte of each file, `0xB4`. That byte is the low byte of a 24-bit little-endian byte count stored in bytes 0 through 2, and the count equals the file length minus four; the page therefore separates files by a size residue, not by a format tag. All twelve files in the group use the same prefix and record-offset table layout described below.

Each file begins with a four-byte prefix and, after descrambling, an array of little-endian 32-bit offsets followed by variable-length records. December `0x10096340` returns the greatest valid record index from the first table word, and December `0x10096310` returns a pointer to the record selected by a signed 16-bit index. December `0x1008A980` reverses the byte scrambling on the tail when byte 3 is `0x10`. What the record bytes encode is unverified.

The localized file loader at `0x1008A8C0` derives a resource id from the active language table through `0x1025cc90`, reads that file, and calls `0x1008A980`; the catalogue maps ids 6219 and 6272 through the Japanese zone-dialog lookup at zone keys 99 and 152. No lookup is documented for the other ten ids, and no load is recorded for any of the twelve files; an unrecorded load does not show that the client never loads them.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6219 | ROM/22/36.DAT | 782264 | 782260 | 8408 | 8407 | 0 | 0 |
| 6272 | ROM/22/89.DAT | 697272 | 697268 | 7411 | 7410 | 0 | 0 |
| 55990 | ROM/177/102.DAT | 1441464 | 1441460 | 11737 | 11736 | 0 | 0 |
| 56023 | ROM/167/43.DAT | 1344696 | 1344692 | 10493 | 10492 | 0 | 0 |
| 56055 | ROM/167/58.DAT | 1405624 | 1405620 | 11377 | 11376 | 0 | 0 |
| 56058 | ROM/167/61.DAT | 1413048 | 1413044 | 11501 | 11500 | 0 | 0 |
| 56087 | ROM/167/80.DAT | 1232568 | 1232564 | 8358 | 8357 | 0 | 0 |
| 56338 | ROM/178/116.DAT | 1264056 | 1264052 | 11870 | 11869 | 0 | 0 |
| 56340 | ROM/178/118.DAT | 962744 | 962740 | 7626 | 7625 | 0 | 0 |
| 68541 | ROM/373/44.DAT | 821944 | 821940 | 7258 | 7257 | 0 | 0 |
| 68542 | ROM/373/45.DAT | 821944 | 821940 | 7258 | 7257 | 0 | 0 |
| 68543 | ROM/376/33.DAT | 821944 | 821940 | 7258 | 7257 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---:|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct OffsetRecordTableFilePrefix {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 in files whose tail is descrambled
};
#pragma pack(pop)
// After descrambling, the tail holds the variable-length table and records:
// uint32_t recordOffsets[recordCount]; // starts at +0x04, offsets relative to +0x04; recordCount = recordOffsets[0] / 4
// uint8_t recordBytes[...];            // from +0x04 + recordOffsets[0] to the end of the file
```

Let B be file offset 4. After decoding, the first little-endian uint32 at B is the byte length of the offset table and the offset of record 0 relative to B, so the table holds that value divided by four entries, and every entry is the start of one record relative to B. The table stores no lengths: a record other than the last ends where the next entry begins, and the last record ends at the end of the file. December `0x10096340` returns (first word - 4) / 4, the greatest valid record index, or -1 for a null buffer. December `0x10096310` returns null for a negative signed 16-bit index or for one greater than the value `0x10096340` returns, and otherwise returns B plus the selected entry. In all twelve files the first word is a multiple of four and equals entry 0, and the entries increase strictly.

## Fields

### payloadByteCountLe

Three little-endian bytes at file offset 0. In all twelve files they equal the file length minus four; the census lists the values. The listed December readers never read these three bytes: `0x1008A980` reads byte 3 and uses the caller-supplied buffer length, and `0x10096340` reads the first table word at offset 4. The loader `0x1008A8C0` passes the buffer and byte count to `0x1008A980` without inspecting them.

### descrambleMarker

Byte 3 selects the transform. December `0x1008A980` reads this byte at `0x1008A985`; when it is `0x10`, the routine XORs each byte from offset 4 up to, but not including, the supplied buffer length with `0x80` (no byte when that length is 4 or less), calls `0x1008A9C0` (a routine that returns immediately), and clears byte 3. Any other value, zero included, skips the transform and leaves the byte as it is. The census has a single value, `16 (0x10)`, across the 12 files.

### recordOffsets

The variable-length array of little-endian uint32 record offsets at B, decoded in all twelve files. Each entry is the start of one record relative to B; entry 0 also equals the table's byte length, so record 0 starts right after the table. December `0x10096340` reads entry 0 and returns (entry 0 - 4) / 4 (a logical right shift by two), the greatest valid record index, or -1 for a null buffer. December `0x10096310` accepts a signed 16-bit index; it returns null for a negative index or for one greater than the value `0x10096340` returns, and otherwise returns B plus the selected entry. It handles every entry the same way, the last included, so none of the listed readers uses an entry as the end of a record. Across the twelve files the table holds 7,258 to 11,870 entries: each file holds 7,258 to 11,870 records, 110,555 records in total, and the entries of each file increase strictly.

### recordBytes

The record area after the table in all twelve files. Record i begins at B plus entry i; a record other than the last ends where the next entry begins, and the last record ends at the end of the file. Apart from the XOR that `0x1008A980` applies to the whole tail, the listed readers never read the record bytes: `0x10096310` returns only a pointer to the start of the selected record. Across the twelve files the spans between successive entries run from 4 to 1,438 bytes, and each file's last record, from its entry to the end of the file, holds 5 to 635 bytes. What the record bytes encode is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`12` of `12` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `OffsetRecordTableFilePrefix` | once at file offset 0 | 12 | 12 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (10 values) | `B44913` ×1, `B47215` ×1, `B48414` ×1, `B48A0C` ×3, `B48F15` ×1, `B4A30A` ×1, `B4B00E` ×1, `B4CE12` ×1, `B4EF0B` ×1, `B4FE15` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `OffsetRecordTableFilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `OffsetRecordTableFilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

On disk, leave bytes 0 through 3 intact. If byte 3 is `0x10`, XOR each byte from offset 4 up to the end of the file with `0x80`, then clear byte 3 in memory. Read the first little-endian uint32 at offset 4 as the table byte length. Read that many bytes as little-endian uint32 record offsets relative to offset 4, one entry per record: record i starts at 4 plus entry i. The table stores no lengths, so take each record up to the next entry and the last record up to the end of the file.

This program reads `ROM/22/36.DAT`, whose table holds 8,408 records.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadRecords(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or offset table");

    uint payloadBytes = checked((uint)(bytes.Length - 4));
    uint declaredBytes = (uint)(bytes[0] | (bytes[1] << 8) | (bytes[2] << 16));
    if (declaredBytes != payloadBytes)
        throw new InvalidDataException("payload byte count does not match file");

    if (bytes[3] == 0x10)
    {
        for (int offset = 4; offset < bytes.Length; ++offset)
            bytes[offset] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int recordCount = checked((int)(tableBytes / 4));
    var records = new List<ReadOnlyMemory<byte>>(recordCount);
    for (int index = 0; index < recordCount; ++index)
    {
        uint start = ReadU32(bytes, 4 + index * 4);
        uint end = index + 1 < recordCount ? ReadU32(bytes, 8 + index * 4) : payloadBytes;
        if (start < tableBytes || end <= start || end > payloadBytes)
            throw new InvalidDataException("record offset outside file or out of order");
        records.Add(bytes.AsMemory(checked(4 + (int)start), checked((int)(end - start))));
    }
    return records;
}

Console.WriteLine(ReadRecords("ROM/22/36.DAT").Count); // 8408
```

The parser returns 8,408 records from that file, the last one running from its entry to the end of the file. Over all twelve files it returns 110,555 records.

## Readers

- `0x1008A8C0` calls `0x1025cc90` with one of three base selectors (`0x6b`, `0x6d`, `0x6e`) chosen from two 16-bit arguments, reads the resulting resource, and calls `0x1008A980` with the buffer and byte count.
- `0x1008A980` checks byte 3; when it is `0x10`, it XORs each byte from offset 4 up to, but not including, the supplied length with `0x80`, calls `0x1008A9C0`, and clears byte 3.
- `0x10096340` returns -1 for a null buffer; otherwise it returns ([buffer+4] - 4) / 4, the greatest valid record index.
- `0x10096310` returns null for a negative signed 16-bit index or for one greater than the value `0x10096340` returns; otherwise it returns the buffer address plus 4 plus the selected entry, the start of that record.

The localized loader is tied to two of these ids through the Japanese zone-dialog lookup. The other routines implement the byte transform and the indexed table lookup, and no caller is tied to the remaining ten ids.

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x1008A980`
- `0x10096310`
- `0x10096340`
<!-- xidats:generated:end readers -->

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 6219 | `ROM/22/36.DAT` | 782264 | mapped |
| 6272 | `ROM/22/89.DAT` | 697272 | mapped |
| 55990 | `ROM/177/102.DAT` | 1441464 | unknown |
| 56023 | `ROM/167/43.DAT` | 1344696 | unknown |
| 56055 | `ROM/167/58.DAT` | 1405624 | unknown |
| 56058 | `ROM/167/61.DAT` | 1413048 | unknown |
| 56087 | `ROM/167/80.DAT` | 1232568 | unknown |
| 56338 | `ROM/178/116.DAT` | 1264056 | unknown |
| 56340 | `ROM/178/118.DAT` | 962744 | unknown |
| 68541 | `ROM/373/44.DAT` | 821944 | unknown |
| 68542 | `ROM/373/45.DAT` | 821944 | unknown |
| 68543 | `ROM/376/33.DAT` | 821944 | unknown |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6219 | `ROM/22/36.DAT` | 782264 | unknown |
| 55990 | `ROM/177/102.DAT` | 1441464 | unknown |
| 56023 | `ROM/167/43.DAT` | 1344696 | unknown |
| 56055 | `ROM/167/58.DAT` | 1405624 | unknown |
| 56058 | `ROM/167/61.DAT` | 1413048 | unknown |
| 56087 | `ROM/167/80.DAT` | 1232568 | unknown |
| 56338 | `ROM/178/116.DAT` | 1264056 | unknown |
| 56340 | `ROM/178/118.DAT` | 962744 | unknown |
| 68217 | `ROM/216/61.DAT` | 687032 | unknown |
<!-- xidats:generated:end files -->
