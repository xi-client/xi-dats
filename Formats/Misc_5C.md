# `Misc_5C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `7` files, ids `6189..85320` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 7 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This page groups 8 otherwise unclassified DAT files whose first byte is `0x5C`. In these files that byte is the low byte of the three-byte little-endian payload length at offsets `0..2` (the file size minus four), so it reflects the file size rather than a file type. Every file has a four-byte prefix followed by a variable-length table of little-endian record-start offsets and then variable-length record bytes.

The data is localized message text. During zone setup, `0x10094280` calls `0x1008A8C0` at `0x100951BB` with two 16-bit ids. `0x1008A8C0` maps them to a localized resource id through `0x1025CC90`, reads that DAT file, calls `0x1008A980` to descramble the buffer, and stores the buffer at `0x10489034`. The accessor `0x10096500` resolves a record index in that buffer through `0x10096310`, and `0x10096520` returns its greatest valid index through `0x10096340`. The 8 files hold Japanese, German and French text with control bytes.

The catalogue marks 5 of the 8 file ids as mapped through the localized resource ranges that `0x1008A8C0` selects; the other 3 are unknown, and the catalogue records no observed loads for these files.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6205 | ROM/22/22.DAT | 779872 | 779868 | 8364 | 8363 | 0 | 0 |
| 6279 | ROM2/13/63.DAT | 891232 | 891228 | 11743 | 11742 | 0 | 0 |
| 6349 | ROM/23/38.DAT | 695136 | 695132 | 7391 | 7390 | 0 | 0 |
| 6353 | ROM/23/42.DAT | 872032 | 872028 | 9322 | 9321 | 0 | 0 |
| 55874 | ROM/177/5.DAT | 1166176 | 1166172 | 7444 | 7443 | 0 | 0 |
| 56495 | ROM/180/17.DAT | 1109088 | 1109084 | 9058 | 9057 | 0 | 0 |
| 56503 | ROM/180/25.DAT | 1215072 | 1215068 | 10436 | 10435 | 0 | 0 |
| 85330 | ROM/355/7.DAT | 689248 | 689244 | 7343 | 7342 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

The fixed prefix is four bytes. It is followed by a variable-length array of little-endian record-start offsets and then the concatenated record bytes. Offset entries are relative to the address at byte `4`; the first entry is also the byte length of the offset table. The generated census below covers the fixed prefix, and the parsing section describes the variable tail.

```cpp
struct Misc5CFilePrefix {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
    // From offset 0x04: uint32_t recordStartOffsets[maxIndex + 1];
    // followed by the concatenated record bytes.
};
```

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, interpreted as a little-endian integer, equal the file size minus four in all 8 files. All 8 files have distinct values, from `689,244` to `1,215,068`; the low byte is the page grouping byte `0x5C`. The client never reads this field in the checked readers `0x1008A8C0`, `0x1008A980`, `0x10096310`, `0x10096340`, `0x10096500`, and `0x10096520`: `0x1008A8C0` obtains the length from the DAT file manager and passes it as the byte-length argument to `0x1008A980`, and the table routines begin at offset `4`. Whether other code uses the stored value is unverified.

### descrambleMarker

The byte at offset `3` is `0x10` in all 8 files. `0x1008A980` reads it at `0x1008A985`: when it is zero, the routine leaves the buffer unchanged; when it is `0x10`, it XORs every byte from offset `4` to the supplied byte length minus one with `0x80`, calls `0x1008A9C0` (which only returns), then writes zero to offset `3`. The other checked readers use the buffer after this transformation and do not inspect the marker.

### recordStartOffsets

This variable-length array of little-endian `uint32_t` values begins at offset `4`, after descrambling. Its first value is the table's byte length, which is four times the number of entries. `0x10096340` reads the first value at offset `4` and returns `(value - 4) >> 2` as the greatest valid index (or `-1` for a null buffer). `0x10096310` rejects a negative signed 16-bit index or an index greater than that greatest index; otherwise it reads the entry at `4 + 4 * index`, adds the address at offset `4`, and returns that record's address. `0x10096500` and `0x10096520` pass the buffer stored at `0x10489034` to these routines.

Across all 8 files, the tables are `29,372` to `46,972` bytes long and hold `7,343` to `11,743` entries. Every entry is at least the table length, remains below the file size minus four, and increases strictly.

### recordBytes

These variable-length byte spans follow the offset table. Each record starts at file offset `4 + recordStartOffsets[index]`; the next entry gives its end, and the last record ends at the file end. `0x1008A980` XOR-decodes this area together with the offset table when the marker is `0x10`. `0x10096310` returns a pointer to the selected record bytes; the checked readers do not interpret the record contents.

Parsing every file gives `71,101` records in total. Record lengths range from `4` to `1,264` bytes with `493` distinct lengths.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`8` of `8` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc5CFilePrefix` | once at file offset 0 | 8 | 8 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (8 values) | `5C4E0D` ×1, `5C840A` ×1, `5C8A12` ×1, `5C990D` ×1, `5C9B0A` ×1, `5CCB11` ×1, `5CE60B` ×1, `5CEC10` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc5CFilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc5CFilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x10096310`, `0x10096340`, `0x10096500`, `0x10096520`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix. The three-byte little-endian value at offsets `0..2` equals the file size minus four in all 8 files, although the client does not check it; the marker at offset `3` is `0x10` in all 8 files. When the marker is `0x10`, XOR every byte from offset `4` through end-of-file with `0x80` and clear the marker, matching `0x1008A980`.

The first decoded `uint32_t` at offset `4` is the offset-table byte length. The greatest valid record index is `(firstValue - 4) / 4`, and there are `firstValue / 4` entries. Entry `index` is at offset `4 + 4 * index` and is relative to the address at offset `4`; add four to get its absolute file position. Each record ends at the next entry's position, and the last record ends at end-of-file.

This C# parser reads a real file such as `ROM/22/22.DAT`. It validates the complete offset table before returning the record spans.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadMisc5C(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("payload length does not match file size");
    if (bytes[3] != 0x10)
        throw new InvalidDataException("unexpected descramble marker");

    for (int offset = 4; offset < bytes.Length; ++offset)
        bytes[offset] ^= 0x80;
    bytes[3] = 0;

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var starts = new int[count + 1];
    uint previous = 0;
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= payloadBytes ||
            (index > 0 && relative <= previous))
            throw new InvalidDataException("record offset outside file or not increasing");
        starts[index] = checked(4 + (int)relative);
        previous = relative;
    }
    starts[count] = bytes.Length;

    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int index = 0; index < count; ++index)
        records.Add(bytes.AsMemory(starts[index], starts[index + 1] - starts[index]));
    return records;
}

Console.WriteLine(ReadMisc5C("ROM/22/22.DAT").Count); // 8364 records
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x1008A980`
- `0x10096340`
- `0x10096310`
- `0x10096500`
- `0x10096520`
<!-- xidats:generated:end readers -->

- `0x1008A8C0` maps the two 16-bit ids to a localized resource id, reads the DAT file, passes the buffer and length to `0x1008A980`, and stores the buffer for the accessors.
- `0x1008A980` applies the marker-controlled XOR to bytes from offset `4` to the supplied length, then clears the marker.
- `0x10096340` derives the greatest valid record index from the first table entry at offset `4`.
- `0x10096310` bounds-checks a signed 16-bit index and returns the address of the selected record.
- `0x10096500` passes the stored localized buffer and the requested index to `0x10096310`.
- `0x10096520` passes the stored localized buffer to `0x10096340`.

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 6205 | `ROM/22/22.DAT` | 779872 | mapped |
| 6279 | `ROM2/13/63.DAT` | 891232 | mapped |
| 6349 | `ROM/23/38.DAT` | 695136 | mapped |
| 6353 | `ROM/23/42.DAT` | 872032 | mapped |
| 55874 | `ROM/177/5.DAT` | 1166176 | unknown |
| 56495 | `ROM/180/17.DAT` | 1109088 | unknown |
| 56503 | `ROM/180/25.DAT` | 1215072 | unknown |
| 85330 | `ROM/355/7.DAT` | 689248 | mapped |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6189 | `ROM4/0/108.DAT` | 712032 | unknown |
| 6229 | `ROM/22/46.DAT` | 988768 | unknown |
| 6349 | `ROM/23/38.DAT` | 695136 | unknown |
| 55874 | `ROM/177/5.DAT` | 1166176 | unknown |
| 56495 | `ROM/180/17.DAT` | 1109088 | unknown |
| 56503 | `ROM/180/25.DAT` | 1215072 | unknown |
| 85320 | `ROM/306/57.DAT` | 699232 | unknown |
<!-- xidats:generated:end files -->
