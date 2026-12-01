# `Misc_24`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `18` files, ids `6148..85330` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 18 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

The 18 files on this page start with byte `0x24`. In each file, the first three bytes together encode the number of bytes after the four-byte prefix, so the first byte groups files by a length residue rather than identifying their game purpose. No load of these file ids was observed; their owning subsystem, loader and load timing are unverified.

The files contain a four-byte prefix, a variable table of little-endian offsets, and variable-length byte spans. Sixteen files mark the tail for XOR decoding; two small files have no transform marker. The table routines at `0x10096250` and `0x10096220` show how a supplied buffer with this layout is indexed, but no route from these 18 ids to those routines is established. The meaning of the returned record bytes is unverified.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc24Header {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
};
#pragma pack(pop)
// Variable tail from +0x04: uint32_t recordStartOffsets[firstOffset / 4],
// followed by recordBytes through EOF. Offsets are relative to +0x04.
```

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as an unsigned little-endian 24-bit number, give the count of bytes after the four-byte prefix. The unit is bytes. This equals the file length minus four in all 18 files; for `ROM3/1/66.DAT`, `24 A4 0A` decodes to `697,380`, and the file is `697,384` bytes long. The all-file census lists `240000` ×2, `240A0B` ×1, `243E0E` ×1, `24450E` ×1, `244713` ×1, `24740F` ×1, `247A11` ×2, `24840A` ×1, `24900A` ×1, `24980C` ×1, `24A40A` ×1, `24A41E` ×1, `24B50E` ×1, `24B80A` ×1, `24C110` ×1 and `24E413` ×1.

None of the listed readers reads offsets `0..2`. `0x1008A890` takes the buffer length as a separate argument and uses that argument as the end of its XOR loop; it does not decode this stored count. Whether another client path consults these bytes is unverified.

### descrambleMarker

The byte at offset `3` selects the tail transform. Its unit is a marker value: the all-file census records `0` in 2 files and `16 (0x10)` in 16 files. At `0x1008A890`, value `0x10` selects a loop that XORs bytes from offset `4` up to the supplied buffer length with `0x80`, then writes zero to this byte. A zero or any other value returns without changing the buffer. No file-specific caller path for these ids is established.

### recordStartOffsets

After any transform, the variable table begins at offset `4` and contains little-endian 32-bit byte offsets relative to offset `4`. Its first value is the table's byte length, so the number of entries is that value divided by four. Across all 18 files, the table contains `139,339` entries; the first value equals the table size in every file, and all offsets increase strictly and remain within the decoded payload.

`0x10096250` reads the first table value and returns `(value - 4) >> 2`, the largest valid zero-based index, or `-1` for a null buffer. `0x10096220` reads a signed 16-bit index, returns null for a negative or too-large index, and otherwise uses that entry to locate the record at `buffer + 4 + offset`. Whether these routines receive any of this page's files is unverified.

### recordBytes

The variable byte spans after the table are the records. Entry `i` marks a record's start; the next entry marks its end, and the last record ends at the file end. The unit is bytes per record. Across all `139,339` records in the 18 files, lengths are `2..1,479` bytes with `566` distinct lengths and no empty spans.

When passed a matching buffer with marker `0x10`, `0x1008A890` XORs these bytes with `0x80`. `0x10096220` returns a pointer to the selected record start but does not inspect its contents. The record encoding and meaning are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`18` of `18` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc24Header` | once at file offset 0 | 18 | 18 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (16 values) | `240000` ×2, `240A0B` ×1, `243E0E` ×1, `24450E` ×1, `244713` ×1, `24740F` ×1, `247A11` ×2, `24840A` ×1, `24900A` ×1, `24980C` ×1, `24A40A` ×1, `24A41E` ×1, `24B50E` ×1, `24B80A` ×1, `24C110` ×1, `24E413` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | small set (2 values) | `0` ×2, `16 (0x10)` ×16; every value a multiple of 16; bits set: 4 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc24Header` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc24Header` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The prefix stays at bytes `0..3`. Check that its 24-bit count equals the file length minus four. If byte `3` is `0x10`, XOR every byte from offset `4` through EOF with `0x80`; byte `3` is then zero, matching `0x1008A890`. A zero marker leaves the bytes unchanged. Other marker values do not occur in these files.

Read the first little-endian 32-bit word at offset `4`; it is the table byte length and the first record's relative start. Divide it by four to get the number of table entries. Each entry is relative to byte `4`; add four to get its absolute file position. The next entry ends a record, and the final record ends at EOF. The checks in the example validate the file data before returning spans.

For `ROM/23/23.DAT`, the decoded table byte length is `4`, giving one offset and one record from absolute offset `8` to the 40-byte file's end.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var records = ParseRecords(File.ReadAllBytes("ROM/23/23.DAT"));
Console.WriteLine(records.Count); // 1

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ParseRecords(byte[] bytes)
{
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("payload length does not match the file");

    if (bytes[3] == 0x10)
    {
        for (int offset = 4; offset < bytes.Length; ++offset)
            bytes[offset] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported marker for these files");

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var starts = new int[count + 1];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= payloadBytes ||
            (index == 0 && relative != tableBytes))
            throw new InvalidDataException("record offset outside the data area");

        starts[index] = checked(4 + (int)relative);
        if (index > 0 && starts[index] <= starts[index - 1])
            throw new InvalidDataException("record offsets are not increasing");
    }
    starts[count] = bytes.Length;

    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int index = 0; index < count; ++index)
        records.Add(bytes.AsMemory(starts[index], starts[index + 1] - starts[index]));
    return records;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

These routines describe the transform and generic offset-table access for buffers with this layout. No load of the 18 file ids on this page was observed, so their connection to these routines is unverified.

- `0x1008A890` reads the byte at offset `3`; for `0x10`, it XORs bytes from offset `4` to the supplied length with `0x80` and then clears the marker.
- `0x10096250` reads the first word at offset `4` and returns the largest valid record index, or `-1` for a null buffer.
- `0x10096220` rejects a negative or out-of-range signed index; otherwise it returns the pointer at offset `4` plus the selected table offset.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6148 | `ROM3/1/66.DAT` | 697384 | unknown |
| 6157 | `ROM3/1/75.DAT` | 692264 | unknown |
| 6334 | `ROM/23/23.DAT` | 40 | unknown |
| 6339 | `ROM/23/28.DAT` | 40 | unknown |
| 6372 | `ROM2/13/94.DAT` | 1012776 | unknown |
| 56082 | `ROM/167/75.DAT` | 1303592 | unknown |
| 56089 | `ROM/167/82.DAT` | 1145384 | unknown |
| 56091 | `ROM/178/8.DAT` | 1145384 | unknown |
| 56105 | `ROM/167/97.DAT` | 2008104 | unknown |
| 56315 | `ROM/178/93.DAT` | 963880 | unknown |
| 56331 | `ROM/178/109.DAT` | 935208 | unknown |
| 56366 | `ROM/179/16.DAT` | 1098024 | unknown |
| 56402 | `ROM/179/52.DAT` | 1263400 | unknown |
| 68223 | `ROM/281/87.DAT` | 723496 | unknown |
| 68513 | `ROM/216/63.DAT` | 825384 | unknown |
| 69117 | `ROM/216/79.DAT` | 933416 | unknown |
| 85299 | `ROM9/5/85.DAT` | 702504 | unknown |
| 85330 | `ROM/355/7.DAT` | 689192 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 047c464ca37bd8d08f27795a2472650fbee5461ebf3760408666357f9de1ac8e -->
