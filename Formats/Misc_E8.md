# `Misc_E8`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `10` files, ids `6218..85334` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 10 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

The ten files on this page are the catalogue's `Misc_E8` group: unclassified files whose stored first byte in the catalogue is `0xE8`. Each is a four-byte prefix followed by a table of little-endian offsets and variable-length records. The first three bytes are a little-endian 24-bit count equal to the file length minus four, so the first byte is the low byte of that count and not a type tag. In this install copy two of the ten files are four bytes shorter, giving a first byte of `0xE4`; the layout is otherwise the same.

The byte at offset 3 is `0x10` in every file. December `0x1008A980` reads that byte and, when it is `0x10`, XORs every byte from offset 4 through the supplied buffer length with `0x80`, calls `0x1008A9C0` (which returns without touching the buffer), and clears the marker to zero. December `0x10096310` indexes the decoded offset table to return the selected record pointer, and December `0x10096340` derives the greatest valid index from the first table word. The record bytes hold encoded localized text; the listed readers only return pointers and do not decode the record contents, so the record encoding is unverified.

The catalogue marks none of the ten files as seen loaded. The localized opener at `0x1008A8C0` and the event-message request at `0x100AE2D0` map a 16-bit file number to a resource id through `0x1025CC90`. With the Japanese resource table (entry `0x6B` = 6120), file number 98 selects 6218. With the English table (entry `0x6D` = 68511), event-message file number 2005 (or localized id 1005) selects 68516. With the Japanese table (entry `0x6E` = 85291), file number 299 selects 85334. These are possible selections, not observed loads. No selector is established for the remaining seven ids.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6218 | ROM/22/35.DAT | 907496 | 907492 | 10223 | 10222 | 0 | 0 |
| 55930 | ROM/177/61.DAT | 1321708 | 1321704 | 9493 | 9492 | 0 | 0 |
| 55939 | ROM/177/70.DAT | 1162220 | 1162216 | 7439 | 7438 | 0 | 0 |
| 56008 | ROM/167/30.DAT | 1158892 | 1158888 | 7417 | 7416 | 0 | 0 |
| 56107 | ROM/167/99.DAT | 1394924 | 1394920 | 9240 | 9239 | 0 | 0 |
| 56364 | ROM/179/14.DAT | 1046508 | 1046504 | 8951 | 8950 | 0 | 0 |
| 56397 | ROM/179/47.DAT | 1256172 | 1256168 | 11387 | 11386 | 0 | 0 |
| 56483 | ROM/180/5.DAT | 1212908 | 1212904 | 11388 | 11387 | 0 | 0 |
| 68516 | ROM/216/66.DAT | 828904 | 828900 | 7306 | 7305 | 0 | 0 |
| 85334 | ROM/378/102.DAT | 686060 | 686056 | 7264 | 7263 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct MiscE8FileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 in all ten files
};
#pragma pack(pop)
// Variable tail from +0x04: uint32_t recordStartOffsets[firstOffset / 4],
// followed by uint8_t recordBytes[] through EOF. Offsets are relative to +0x04.
```

Let B be file offset 4. After decoding, the first little-endian uint32 at B is both the byte length of the offset table and the start offset of record 0, so the table contains that value divided by four entries. Each entry is a byte offset relative to B and is the start of one record; a record ends where the next entry begins, and the last record ends at end of file. The table and records are variable-length, not fixed-size repeated structures.

## Fields

### payloadByteCountLe

Three bytes at offsets `0..2`, read as a little-endian 24-bit unsigned number. The unit is bytes, and the value equals the file length minus four in every one of the ten files. The leading byte is part of this count, not a type identifier. The listed December readers do not read these three bytes: `0x1008A980` uses the separate buffer length argument as its XOR bound, `0x10096340` and `0x10096310` read from offset 4, and `0x1008A8C0` obtains the size from the file manager. No listed reader interprets the stored count.

### descrambleMarker

Byte 3 selects the tail transform. The census records `16 (0x10)` in all ten files. December `0x1008A980` reads this byte; when it is `0x10`, it XORs every byte from offset 4 while the offset is below the supplied buffer length with `0x80`, calls `0x1008A9C0`, and writes zero back to this byte. Any other value leaves the buffer and marker unchanged. The routine does not read offsets `0..2`.

### recordStartOffsets

This variable-length array begins at file offset 4 after any transform. It consists of little-endian 32-bit offsets relative to offset 4. Its first entry is the table byte length, so the entry count is that value divided by four. Across the ten files the table holds 90,108 entries in total (7,264 to 11,388 per file); the first value equals the table size in every file, every table size is a multiple of four, and all offsets increase strictly and remain before end of file. December `0x10096340` reads the first word and returns `(firstOffset - 4) >> 2`, the greatest valid zero-based index, or `-1` for a null header. December `0x10096310` rejects a negative signed 16-bit index or an index above that value, then reads the entry at `+4 + index * 4` and returns the header plus 4 plus that offset. The table is not part of the declared header struct, so the census below covers only the four-byte prefix.

### recordBytes

The byte spans between successive offsets are the stored records; the last record runs from its offset to end of file. The offsets define 90,108 records across the ten files with spans from 2 to 1,264 bytes. December `0x1008A980` XORs these bytes when the marker is `0x10`, and December `0x10096310` returns a pointer to the selected record. The record contents are not interpreted by the listed readers; what the individual bytes encode is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`10` of `10` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscE8FileHeader` | once at file offset 0 | 10 | 10 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (10 values) | `E4A50C` ×1, `E4D80D` ×1, `E82A13` ×1, `E82A14` ×1, `E84815` ×1, `E8770A` ×1, `E88112` ×1, `E8AE11` ×1, `E8BB11` ×1, `E8F70F` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `MiscE8FileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscE8FileHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Check that the 24-bit little-endian value in bytes `0..2` equals the file length minus four and that byte 3 is `0x10`. XOR every byte from offset 4 through the end of the file with `0x80`, then treat byte 3 as cleared. Read the first little-endian 32-bit word at offset 4; it is the table size in bytes and the number of entries is that value divided by four. Each table entry is a byte offset relative to offset 4, so its absolute file position is `4 + entry`. The next entry gives the end of the current record, and the final record ends at end of file.

This parser reads `ROM/179/47.DAT`. It validates the prefix, decodes the table, and returns each record as a byte span; the record contents are left uninterpreted.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var records = ParseMiscE8(File.ReadAllBytes("ROM/179/47.DAT"));
Console.WriteLine(records.Count); // 11387

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ParseMiscE8(byte[] bytes)
{
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    int payloadBytes = bytes.Length - 4;
    int declaredBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (declaredBytes != payloadBytes)
        throw new InvalidDataException("payload byte count does not match file");
    if (bytes[3] != 0x10)
        throw new InvalidDataException("unexpected descramble marker");

    for (int offset = 4; offset < bytes.Length; ++offset)
        bytes[offset] ^= 0x80;
    bytes[3] = 0;

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int recordCount = checked((int)(tableBytes / 4));
    var records = new List<ReadOnlyMemory<byte>>(recordCount);
    for (int index = 0; index < recordCount; ++index)
    {
        uint start = ReadU32(bytes, 4 + index * 4);
        uint end = index + 1 < recordCount
            ? ReadU32(bytes, 4 + (index + 1) * 4)
            : (uint)payloadBytes;
        if (index == 0 && start != tableBytes)
            throw new InvalidDataException("first record does not follow the table");
        if (start < tableBytes || start >= payloadBytes || end <= start || end > payloadBytes)
            throw new InvalidDataException("record offset outside file or out of order");

        int fileStart = checked(4 + (int)start);
        int fileEnd = checked(4 + (int)end);
        records.Add(bytes.AsMemory(fileStart, fileEnd - fileStart));
    }
    return records;
}
```

The parser returns 11,387 records from that file. An audit of all ten files checked every table entry and record span and counted 90,108 records with spans from 2 through 1,264 bytes.

## Readers

- 0x1008A8C0 chooses a localized resource id through `0x1025CC90`, queries its size, reads the whole file, and descrambles the buffer.
- 0x1008A980 reads the marker byte, XORs bytes from offset 4 through the supplied length with `0x80` when the marker is `0x10`, calls `0x1008A9C0`, and clears the marker.
- 0x1008A9C0 returns without reading or changing the buffer.
- 0x10096340 reads the first offset word at +4 and returns `(value - 4) >> 2`, or `-1` for a null header.
- 0x10096310 checks a signed 16-bit index against the count and returns the record pointer selected by the offset table entry at `+4 + index * 4`.
- 0x10096500 passes the localized event-message buffer to `0x10096310` for the requested index.
- 0x100AE2D0 maps an event-message file number to a localized resource, reuses a matching cached buffer, or queues a file read.
- 0x100AE3C0 copies a completed event-message read into a new buffer, sets status 1, or reports failure with status -1.
- 0x100AE270 releases the old buffer, requests the file, and polls read status until done.
- 0x1025CC20 selects the language resource-id table for the requested language mode.
- 0x1025CC90 reads the active language's resource-id table entry for one localized string slot.

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x1008A980`
- `0x1008A9C0`
- `0x10096340`
- `0x10096310`
- `0x10096500`
- `0x100AE2D0`
- `0x100AE3C0`
- `0x100AE270`
- `0x1025CC20`
- `0x1025CC90`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6218 | `ROM/22/35.DAT` | 907500 | unknown |
| 55930 | `ROM/177/61.DAT` | 1321708 | unknown |
| 55939 | `ROM/177/70.DAT` | 1162220 | unknown |
| 56008 | `ROM/167/30.DAT` | 1158892 | unknown |
| 56107 | `ROM/167/99.DAT` | 1394924 | unknown |
| 56364 | `ROM/179/14.DAT` | 1046508 | unknown |
| 56397 | `ROM/179/47.DAT` | 1256172 | unknown |
| 56483 | `ROM/180/5.DAT` | 1212908 | unknown |
| 68516 | `ROM/216/66.DAT` | 828908 | unknown |
| 85334 | `ROM/378/102.DAT` | 686060 | unknown |
<!-- xidats:generated:end files -->
