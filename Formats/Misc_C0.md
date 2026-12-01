# `Misc_C0`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `18` files, ids `6193..86214` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 18 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

The 18 files in this group share a four-byte prefix and an offset table for variable-length records. Their in-game role and the event that requests these file ids are unverified. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The routines listed under Readers implement the matching byte transform and indexed-offset operations, but the available evidence does not tie these ids to a specific client caller.

## Layout

| **header-size** | 4 |

```cpp
#pragma pack(push, 1)
struct MiscC0FilePrefix {
  uint8_t leadingByte;
  uint16_t payloadBlockCount;
  uint8_t descrambleMarker;
  // Variable tail: uint32_t recordBoundaries[recordCount] (one start offset per record);
  // followed by the record bytes. The last record has no closing entry and runs to the buffer end.
};
#pragma pack(pop)
```

The offset table begins at file offset 4. Its little-endian uint32 entries are relative to byte 4. The first entry is both the table byte length and the first record start. The table holds one entry per record, so the record count is the first entry divided by 4. Record i starts at entry i and ends where entry i + 1 starts. The last entry has no following entry, so the table gives no end for that record; in all 18 files the bytes from that entry to the end of the buffer form the last record.

## Fields

### leadingByte

Byte 0 groups these files under the C0 heading and is 0xC0 in all 18 files. The bodies at 0x1008A890, 0x10096250, and 0x10096220 do not read this byte. No client load or lookup path has been tied to these ids, so its in-game meaning is unverified.

### payloadBlockCount

The little-endian uint16 at byte 1. Across the 18 files it equals (file length - 0xC4) / 256; the census below gives the values. The listed September readers do not read bytes 1 or 2, so the client's use of this count for these ids is unverified.

### descrambleMarker

Byte 3 controls the transform. At 0x1008A890, the client checks this byte; when it is 0x10, the routine XORs every byte from offset 4 to the buffer end with 0x80, then clears the marker in memory. The marker is 0x10 in all 18 files.

### recordBoundaries

The variable-length little-endian uint32 table at offset 4. It contains one start offset per record; the first value is also the table byte length and equals four times the record count. At 0x10096250, the client computes (first value - 4) / 4, the greatest valid record index, which is one less than the record count. At 0x10096220, it accepts a signed 16-bit index from zero through that greatest index inclusive and returns the record start at byte 4 plus the selected entry's offset. Across all 18 files the greatest valid index ranges from 7,248 to 13,247, so the record count ranges from 7,249 to 13,248.

### recordBytes

The variable-length byte spans that start at each entry of recordBoundaries and end where the next entry starts. The last span is not closed by the table and runs to the end of the buffer in all 18 files. At 0x10096220, the client returns the selected span's starting address only; the listed readers do not read the span's contents. The meaning of the record contents is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`18` of `18` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscC0FilePrefix` | once at file offset 0 | 18 | 18 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `leadingByte` | `uint8_t` | +0x00 | constant | `192 (0xC0)` |
| `payloadBlockCount` | `uint16_t` | +0x01 | small set (16 values) | `2720 (0xAA0)` ×1, `3072 (0xC00)` ×1, `3222 (0xC96)` ×2, `3297 (0xCE1)` ×1, `3657 (0xE49)` ×1, `3673 (0xE59)` ×2, `3736 (0xE98)` ×1, `3799 (0xED7)` ×1, `3991 (0xF97)` ×1, `4050 (0xFD2)` ×1, `4515 (0x11A3)` ×1, `4528 (0x11B0)` ×1, `4624 (0x1210)` ×1, `4730 (0x127A)` ×1, `5231 (0x146F)` ×1, `6005 (0x1775)` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `leadingByte` | `MiscC0FilePrefix` | offset 0: not matched (every plain register read would match) |
| `payloadBlockCount` | `MiscC0FilePrefix` | none |
| `descrambleMarker` | `MiscC0FilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The files are stored with bytes 4 through EOF XORed by 0x80. The September routine at 0x1008A890 applies that transform when byte 3 is 0x10 and clears byte 3 in the loaded buffer. The first decoded uint32 at offset 4 gives the offset-table byte length. At 0x10096250, the client derives (first entry - 4) / 4, the greatest valid record index; the record count is that value plus one, or the first entry divided by 4. At 0x10096220, a signed 16-bit index from zero through that greatest index selects the corresponding table entry, and the function returns the record start at byte 4 plus the entry's offset. Offsets are relative to byte 4. In all 18 files they increase strictly and stay within the buffer; the last entry leaves 20 to 162 bytes to the end of the buffer, the only extent available for the last record.

This sample parses ROM4/0/112.DAT. It returns every indexed record; the last record extends to the end of the file because the table gives it no closing offset.

~~~csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> Decode(byte[] stored)
{
    if (stored.Length < 8 || stored[0] != 0xC0 || stored[3] != 0x10)
        throw new InvalidDataException("not a C0 indexed file");

    var bytes = (byte[])stored.Clone();
    for (var at = 4; at < bytes.Length; at++)
        bytes[at] ^= 0x80;
    bytes[3] = 0;

    var blockCount = BinaryPrimitives.ReadUInt16LittleEndian(bytes.AsSpan(1, 2));
    if (bytes.Length != 0xC4 + blockCount * 256)
        throw new InvalidDataException("file length does not match the stored block count");

    var tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    var recordCount = checked((int)(tableBytes / 4));
    var offsets = new uint[recordCount];
    for (var i = 0; i < recordCount; i++)
    {
        var offset = ReadU32(bytes, 4 + i * 4);
        if ((i == 0 && offset != tableBytes) || offset < tableBytes || offset > bytes.Length - 4 ||
            (i > 0 && offset <= offsets[i - 1]))
            throw new InvalidDataException("invalid record offset");
        offsets[i] = offset;
    }

    var records = new List<ReadOnlyMemory<byte>>(recordCount);
    for (var i = 0; i < recordCount; i++)
    {
        var start = checked(4 + (int)offsets[i]);
        var end = i + 1 < recordCount ? checked(4 + (int)offsets[i + 1]) : bytes.Length;
        records.Add(bytes.AsMemory(start, end - start));
    }

    return records;
}

var parsed = Decode(File.ReadAllBytes("ROM4/0/112.DAT"));
Console.WriteLine(parsed.Count); // 7457
~~~

## Readers

These routines show the shared transform and table operations. No caller that passes one of the 18 file ids to them has been identified.

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

- 0x1008A890 checks byte 3, XORs bytes 4 through the buffer end with 0x80 when the marker is 0x10, and clears the marker.
- 0x10096250 returns -1 for a null pointer; otherwise it returns (the first table entry - 4) / 4, the greatest valid record index.
- 0x10096220 checks a signed 16-bit index from zero through the greatest valid index, then returns the buffer address plus 4 and that entry's offset; an invalid index returns null.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6193 | `ROM4/0/112.DAT` | 696516 | unknown |
| 6230 | `ROM/22/47.DAT` | 956612 | unknown |
| 6365 | `ROM/23/54.DAT` | 1036996 | unknown |
| 55881 | `ROM/177/12.DAT` | 1156036 | unknown |
| 55941 | `ROM/177/72.DAT` | 1159364 | unknown |
| 55943 | `ROM/177/74.DAT` | 1211076 | unknown |
| 56078 | `ROM/178/7.DAT` | 1339332 | unknown |
| 56110 | `ROM/167/102.DAT` | 1537476 | unknown |
| 56307 | `ROM/178/85.DAT` | 936388 | unknown |
| 56357 | `ROM/179/7.DAT` | 972740 | unknown |
| 56534 | `ROM/180/56.DAT` | 1021892 | unknown |
| 68511 | `ROM/214/64.DAT` | 825028 | unknown |
| 68512 | `ROM/216/62.DAT` | 825028 | unknown |
| 85291 | `ROM9/5/77.DAT` | 1183940 | unknown |
| 85293 | `ROM9/5/79.DAT` | 844228 | unknown |
| 85312 | `ROM9/5/98.DAT` | 786628 | unknown |
| 86210 | `ROM9/6/40.DAT` | 940484 | unknown |
| 86214 | `ROM9/6/44.DAT` | 940484 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked e0034c00d7924c6e0239758a83eb3806fdef95b6d6eeec8872cc3daef3e7e291 -->
