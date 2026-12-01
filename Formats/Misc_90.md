# `Misc_90`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `21` files, ids `6126..86196` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 21 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

This page groups 21 files whose first byte is 0x90. They share a four-byte prefix followed by a decoded offset table and variable-length record bytes. The byte pattern and matching parser structure describe the data; they do not show that the client loads these file ids. Their game purpose, loader, load timing, and connection between these ids and the generic readers below remain unverified.

## Layout

| **header-size** | 4 |

The fixed prefix is followed by little-endian record offsets and then concatenated record bytes. Offsets are relative to the address at byte 4.

```cpp
struct Misc90FilePrefix {
    uint8_t prefixBytes[3];
    uint8_t descrambleMarker;
    // Variable tail: uint32_t recordStartOffsets[recordCount];
    // Followed by the concatenated recordBytes.
};
```

## Fields

### prefixBytes

The three bytes at offsets 0 through 2. Their meaning is unverified. None of the listed transform and table routines reads them: 0x1008A890 reads offset 3, while 0x10096250 and 0x10096220 access the table at offset 4. Across these files, the prefixes have 21 distinct values and element bytes range from 5 through 251; byte 0 is 0x90 in every file.

### descrambleMarker

The byte at offset 3. It is 0x10 in all 21 files. 0x1008A890 checks this byte; when it equals 0x10, the routine XORs every byte from offset 4 to EOF with 0x80, then clears the marker.

### recordStartOffsets

A variable-length array of little-endian uint32 values beginning at offset 4 after descrambling. Each value is a byte offset relative to the address at offset 4. The first entry equals the byte length of this table. 0x10096250 reads that entry and returns (entry - 4) >> 2, the largest valid index; 0x10096220 checks a signed index and returns the address at offset 4 plus the selected value. Across all files there are 199,873 offset entries, from 30,060 through 1,387,859.

### recordBytes

Variable-length payloads after the offset table. An entry in recordStartOffsets marks each record start; the next entry marks its end, and the final record ends at EOF. 0x10096220 returns a pointer to the selected record, and 0x1008A890 transforms these bytes along with the table when the marker is 0x10. Across the 199,873 records, lengths range from 2 through 1,479 bytes, with 621 distinct lengths and no empty record. The record contents have not been semantically identified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`21` of `21` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc90FilePrefix` | once at file offset 0 | 21 | 21 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `prefixBytes` | `uint8_t[3]` | +0x00 | widely variable | 21 distinct; element values 5 .. 251 (0xFB); most common `900510` ×1, `900B14` ×1, `90130D` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `prefixBytes` | `Misc90FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc90FilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The files store the table and record bytes XOR-encoded when byte 3 is 0x10. Leave the four-byte prefix untouched; XOR bytes from offset 4 through EOF with 0x80, then read little-endian uint32 table entries. Offsets are relative to byte 4. The first entry is the table byte length, so the number of starts is that length divided by four. The last record ends at EOF.

For ROM3/1/44.DAT, the stored first table word 0x8080F8CC decodes to 0x784C. That gives 7,699 entries and puts the first record at file offset 0x7850.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var records = DecodeRecords(File.ReadAllBytes("ROM3/1/44.DAT"));
Console.WriteLine(records.Count); // 7699

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> DecodeRecords(byte[] source)
{
    var bytes = (byte[])source.Clone();
    if (bytes.Length < 8)
        throw new InvalidDataException("file has no offset table");

    if (bytes[3] == 0x10)
    {
        for (var at = 4; at < bytes.Length; at++)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }

    var tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    var recordCount = checked((int)(tableBytes / 4));
    var records = new List<ReadOnlyMemory<byte>>(recordCount);
    for (var index = 0; index < recordCount; index++)
    {
        var start = ReadU32(bytes, 4 + index * 4);
        var end = index + 1 < recordCount
            ? ReadU32(bytes, 4 + (index + 1) * 4)
            : checked((uint)(bytes.Length - 4));
        if (start < tableBytes || end < start || end > bytes.Length - 4)
            throw new InvalidDataException("invalid record offset");

        var fileStart = checked(4 + (int)start);
        var fileEnd = checked(4 + (int)end);
        records.Add(bytes.AsMemory(fileStart, fileEnd - fileStart));
    }
    return records;
}
```


## Readers

The listed routines establish the transformation and table access for this layout. They do not establish whether any of the 21 file ids are passed to these routines or when that might happen.

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

- 0x1008A890 applies the marker-controlled XOR after the four-byte prefix and clears the marker.
- 0x10096250 derives the largest valid record index from the first table entry.
- 0x10096220 rejects negative or out-of-range signed indices; otherwise it returns a pointer to the selected record.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6126 | `ROM3/1/44.DAT` | 711060 | unknown |
| 6172 | `ROM4/0/91.DAT` | 715412 | unknown |
| 6296 | `ROM2/13/70.DAT` | 844436 | unknown |
| 6297 | `ROM2/13/71.DAT` | 856980 | unknown |
| 6333 | `ROM2/13/89.DAT` | 824468 | unknown |
| 6342 | `ROM/23/31.DAT` | 747924 | unknown |
| 6364 | `ROM/23/53.DAT` | 1292436 | unknown |
| 55958 | `ROM/177/89.DAT` | 1165204 | unknown |
| 56004 | `ROM/167/26.DAT` | 1199508 | unknown |
| 56309 | `ROM/178/87.DAT` | 1033620 | unknown |
| 56322 | `ROM/178/100.DAT` | 952724 | unknown |
| 56354 | `ROM/179/4.DAT` | 963476 | unknown |
| 56370 | `ROM/179/20.DAT` | 1050004 | unknown |
| 56387 | `ROM/179/37.DAT` | 1303700 | unknown |
| 56390 | `ROM/179/40.DAT` | 1387924 | unknown |
| 56394 | `ROM/179/44.DAT` | 1375124 | unknown |
| 56448 | `ROM/179/98.DAT` | 974996 | unknown |
| 56485 | `ROM/180/7.DAT` | 1222548 | unknown |
| 85308 | `ROM9/5/94.DAT` | 757396 | unknown |
| 85893 | `ROM9/5/127.DAT` | 1313684 | unknown |
| 86196 | `ROM9/6/26.DAT` | 1053844 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked b9035dbbb01860f0bc1c091d3894ca6999e7fb56d7ccdd8b725e83ae6b3a67d4 -->
