# `Misc_08`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `17` files, ids `6200..85894` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 3 / never-used 0 / unknown 14 / seen-unexplained 0` |
| **Readers** | `0x1008A7D0`<br>`0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

This group collects unclassified files whose first byte is `0x08`. Fourteen of the seventeen files use a four-byte prefix and a decoded offset table for variable-length records. In those fourteen files the first three bytes form a little-endian 24-bit count equal to the file length minus four, and byte 3 is `0x10`; the page name is the low byte of that count, not a separate type tag. September `0x1008A890` transforms the tail, and `0x10096250` and `0x10096220` index the table. What the record bytes encode is unverified.

The localized loader at `0x1008A7D0` selects a resource id from the active language table, reads that file, and calls `0x1008A890` with the buffer and its length. Its Japanese branch maps zone numbers 80, 118 and 166 to files 6200, 6238 and 6286. No other lookup is tied to this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded.

Three files (ids 67611, 67612 and 67617, each 3,636 bytes) share the `0x08` first byte but not this layout. Their four-byte prefix is `08 00 00 00` and their bytes do not form the offset table described here. Their structure, caller and purpose are unverified.

## Layout

| Layout parameter | Bytes |
|---|---:|
| **header-size** | 4 |

```cpp
#pragma pack(push, 1)
struct Misc08FilePrefix {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count (table files)
    uint8_t descrambleMarker;      // +0x03: 0x10 in the table files
};
#pragma pack(pop)
// The fourteen table files carry a variable tail after decoding:
// uint32_t recordOffsets[recordCount]; // starts at +0x04, relative to +0x04; recordCount = recordOffsets[0] / 4
// uint8_t recordBytes[...];            // the records, from +0x04 + recordOffsets[0] to the end of the file
```

Let B be file offset 4. After decoding, the first little-endian uint32 at B is both the byte length of the offset table and the offset of record 0, so the table holds that value divided by four entries, and every entry is the start of one record relative to B. September `0x10096250` returns (first value - 4) / 4, the greatest valid record index, one less than the entry count. Record i starts at B plus entry i. The table stores no lengths: a record other than the last runs up to the next entry, and the last record runs from its entry to the end of the file.

## Fields

### payloadByteCountLe

Three little-endian bytes at file offset 0. In the fourteen files whose byte 3 is `0x10` they equal the file length minus four; the census gives the classified values. The listed September readers never read these three bytes: `0x1008A890` reads byte 3 and uses the caller-supplied buffer length as its bound, and `0x10096250` reads the first table word at offset 4. In the three files whose marker is 0 the stored value is 8, which does not match the payload length.

### descrambleMarker

Byte 3 selects the transform. September `0x1008A890` reads this byte; when it is `0x10`, the routine XORs each byte from offset 4 up to, but not including, the supplied buffer length with `0x80` (no byte when that length is 4 or less), calls a routine that returns at once, and clears the marker. Any other value, zero included, skips the transform and leaves the marker as it is. The census records `0x10` in fourteen files and `0` in the three files that carry no offset table.

### recordOffsets

The variable-length array of little-endian uint32 record offsets at B, decoded in the fourteen table files. Each entry is the start of one record, relative to B. Entry 0 also equals the table's byte length, so record 0 starts right after the table. September `0x10096250` reads entry 0 and returns (entry 0 - 4) / 4, the greatest valid record index, or -1 for a null buffer. `0x10096220` returns null for a negative signed 16-bit index or for one greater than that value; otherwise it returns B plus the selected entry. It handles every entry the same way, the last one included, so each entry is a record start; none of the listed readers uses an entry as the end of a record. Across the fourteen files the table holds 3,072 to 15,875 entries, so each file holds 3,072 to 15,875 records and the fourteen files hold 127,234 records in total. The entries of each file increase strictly.

### recordBytes

The record area after the table in the fourteen table files. Record i begins at B plus entry i. A record other than the last ends where the next entry begins, and the last record ends at the end of the file. Apart from the XOR that `0x1008A890` applies to the whole tail, the listed readers never read the record bytes: `0x10096220` returns only a pointer to the start of the selected record. Across the fourteen files the spans between successive entries run from 2 to 1,303 bytes with 551 distinct lengths, and each file's last record, from its entry to the end of the file, holds 9 to 289 bytes, so every record spans 2 to 1,303 bytes. What the record bytes encode is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`17` of `17` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc08FilePrefix` | once at file offset 0 | 17 | 17 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (13 values) | `080000` ×3, `080313` ×1, `082514` ×1, `086C0F` ×1, `08700E` ×1, `088615` ×1, `089711` ×1, `08A011` ×3, `08AA11` ×1, `08CD0C` ×1, `08D000` ×1, `08D713` ×1, `08EB11` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | small set (2 values) | `0` ×3, `16 (0x10)` ×14; every value a multiple of 16; bits set: 4 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc08FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc08FilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A7D0`, `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

On disk, leave bytes 0 through 3 intact. If byte 3 is `0x10`, XOR each byte from offset 4 up to the end of the file with `0x80`, then clear byte 3 in memory. Read the first little-endian uint32 at offset 4 as the table byte length. Read that many bytes as little-endian uint32 record offsets relative to offset 4, one entry per record: record i starts at 4 plus entry i. The table stores no lengths, so take each record up to the next entry and the last record up to the end of the file.

This program reads `ROM/22/17.DAT`, whose table holds 15,875 records.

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

    // Every entry is a record start; the greatest valid index is recordCount - 1.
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

Console.WriteLine(ReadRecords("ROM/22/17.DAT").Count); // 15875
```

The parser returns 15,875 records from that file, the last one running from its entry to the end of the file. Over all fourteen table files it returns 127,234 records.

## Readers

The localized loader is tied to three of these ids through the zone lookup. The other routines implement the matching byte transform and the indexed table lookup, but no caller is tied to the remaining table files.

- `0x1008A7D0` selects a resource id from the active language table, reads the file, and calls `0x1008A890` with the buffer and its byte length.
- `0x1008A890` checks byte 3; when it is `0x10`, it XORs each byte from offset 4 up to, but not including, the supplied buffer length with `0x80` (no byte when that length is 4 or less), calls a routine that returns at once, and clears the marker.
- `0x10096250` returns (first table word - 4) / 4, the greatest valid record index, for a non-null buffer, and -1 for a null buffer.
- `0x10096220` returns null for a negative signed 16-bit index or for one greater than the value `0x10096250` returns; otherwise it returns the buffer address plus 4 plus the selected entry, the start of that record.

<!-- xidats:generated:begin readers -->
- `0x1008A7D0`
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6200 | `ROM/22/17.DAT` | 1245964 | mapped |
| 6238 | `ROM/22/55.DAT` | 946188 | mapped |
| 6286 | `ROM/22/103.DAT` | 838924 | mapped |
| 55851 | `ROM/167/115.DAT` | 53260 | unknown |
| 55921 | `ROM/177/52.DAT` | 1174284 | unknown |
| 55999 | `ROM/177/105.DAT` | 1155084 | unknown |
| 56001 | `ROM/167/23.DAT` | 1300236 | unknown |
| 56018 | `ROM/177/107.DAT` | 1410572 | unknown |
| 56051 | `ROM/177/123.DAT` | 1155084 | unknown |
| 56052 | `ROM/177/124.DAT` | 1155084 | unknown |
| 56391 | `ROM/179/41.DAT` | 1320204 | unknown |
| 56507 | `ROM/180/29.DAT` | 1010700 | unknown |
| 67611 | `ROM/214/61.DAT` | 3636 | unknown |
| 67612 | `ROM/216/44.DAT` | 3636 | unknown |
| 67617 | `ROM/216/49.DAT` | 3636 | unknown |
| 68814 | `ROM/216/70.DAT` | 1152780 | unknown |
| 85894 | `ROM9/6/0.DAT` | 1157644 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 9fbf4175a289b36e0337e59c122039beebdd5077137d8742ea25004ccc9ca752 -->
