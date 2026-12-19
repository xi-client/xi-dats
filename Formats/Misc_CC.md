# `Misc_CC`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `15` files, ids `6137..86205` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 15 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This group contains 16 DAT files whose first byte is 0xCC. In every file, bytes 0 through 2 form an unsigned little-endian 24-bit value equal to the file length minus four, and byte 3 is 0x10. The shared first byte is the low byte of that length value. After the client applies its marker-controlled XOR, the tail begins with an indexed table of 32-bit offsets. Six of these file ids are mapped by an id lookup and ten are unknown; none has an observed client load, which does not prove the client never loads them. The routines listed below implement the transform and offset-table operations, but no observed path ties these specific ids to them; the payload meaning and use remain unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6137 | ROM3/1/55.DAT | 711120 | 711116 | 7699 | 7698 | 0 | 0 |
| 6176 | ROM4/0/95.DAT | 709584 | 709580 | 7680 | 7679 | 0 | 0 |
| 6183 | ROM4/0/102.DAT | 700880 | 700876 | 7514 | 7513 | 0 | 0 |
| 6300 | ROM2/13/74.DAT | 710352 | 710348 | 7653 | 7652 | 0 | 0 |
| 55964 | ROM/177/95.DAT | 1273808 | 1273804 | 8337 | 8336 | 0 | 0 |
| 56014 | ROM/167/36.DAT | 1231824 | 1231820 | 7933 | 7932 | 0 | 0 |
| 56342 | ROM/178/120.DAT | 977104 | 977100 | 7908 | 7907 | 0 | 0 |
| 56358 | ROM/179/8.DAT | 947152 | 947148 | 7408 | 7407 | 0 | 0 |
| 56392 | ROM/179/42.DAT | 1291472 | 1291468 | 12055 | 12054 | 0 | 0 |
| 56404 | ROM/179/54.DAT | 1352912 | 1352908 | 12560 | 12559 | 0 | 0 |
| 56433 | ROM/179/83.DAT | 957392 | 957388 | 7529 | 7528 | 0 | 0 |
| 56469 | ROM/179/119.DAT | 1242064 | 1242060 | 11727 | 11726 | 0 | 0 |
| 56517 | ROM/180/39.DAT | 1408208 | 1408204 | 11595 | 11594 | 0 | 0 |
| 85291 | ROM9/5/77.DAT | 1183952 | 1183948 | 13248 | 13247 | 0 | 0 |
| 85302 | ROM9/5/88.DAT | 824272 | 824268 | 8849 | 8848 | 0 | 0 |
| 86205 | ROM9/6/35.DAT | 1035728 | 1035724 | 7873 | 7872 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | 4 |

```cpp
struct MiscCcOffsetTableHeader {
    uint8_t storedFileLengthMinus4[3];
    uint8_t descrambleMarker;
    // Decoded tail: uint32_t recordStartOffsets[tableByteLength / 4].
    // Entry 0 is both tableByteLength and the offset of record 0.
    // Each selected payload begins at file offset 4 + recordStartOffsets[index].
};
```

## Fields

### storedFileLengthMinus4

Bytes 0 through 2, interpreted as an unsigned little-endian 24-bit value. The value equals the on-disk file length minus four in all 16 files; the values range from 700,876 through 1,408,204, with 16 distinct values. The client never reads these bytes in the three listed readers (`0x1008A980`, `0x10096340`, `0x10096310`); use by another path is unverified.

### descrambleMarker

Byte 3. It is 0x10 in all 16 files. `0x1008A980` reads this byte; when it is 0x10, the routine XORs each byte from offset 4 through the supplied buffer length minus one with 0x80, then clears byte 3. The decoded table values described below are present after that transform.

### recordStartOffsets

After the 0x80 XOR, the tail is a little-endian `uint32_t` table starting at file offset 4. The first entry is both the table's byte length and the offset of record 0; dividing it by four gives the number of entries. `0x10096340` receives the header pointer, returns -1 when that pointer is null, and otherwise reads the first entry and returns `(value - 4) >> 2`, the largest valid table index. `0x10096310` receives the header pointer and a signed 16-bit index, rejects a negative index or one greater than the count from `0x10096340`, reads the selected entry, and returns the address at file offset `4 + entry`. Across all 16 files the table contains 147,568 entries, 7,408 through 13,248 per file; offsets range from 29,632 through 1,408,013 and all point within their file. In every file the offsets increase strictly from the first entry, which equals the table byte length.

### indexedPayload

The bytes at the address returned for an index. `0x10096310` returns a starting pointer but does not return a length or parse the payload. The consumer and payload meaning for these 16 file ids are unverified; no generic record boundary beyond the indexed start is claimed.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`16` of `16` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscCcOffsetTableHeader` | once at file offset 0 | 16 | 16 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `storedFileLengthMinus4` | `uint8_t[3]` | +0x00 | small set (16 values) | `CC1012` ×1, `CC6F13` ×1, `CC730E` ×1, `CC7C15` ×1, `CC930C` ×1, `CC9B0E` ×1, `CCA414` ×1, `CCB10A` ×1, `CCB413` ×1, `CCCB12` ×1, `CCCD0F` ×1, `CCD30A` ×1, `CCD60A` ×1, `CCD90A` ×1, `CCE80E` ×1, `CCF312` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `storedFileLengthMinus4` | `MiscCcOffsetTableHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscCcOffsetTableHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The first four bytes are left unchanged. For this group, byte 3 is 0x10, so `0x1008A980` XORs every later byte with 0x80 and clears byte 3. Read the first decoded little-endian `uint32_t` at offset 4 as the table byte length. It is also offset-table entry 0. The full table has `tableBytes / 4` entries; each entry is relative to byte 4, and the selected pointer is therefore `file + 4 + offsets[index]`. The listed index routine returns only that pointer; no record length or payload format is claimed here.

This sample decodes and validates the table in `ROM3/1/55.DAT`, then reports the first indexed start. It does not guess a payload length or format.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

var (data, offsets) = Parse(File.ReadAllBytes("ROM3/1/55.DAT"));
Console.WriteLine($"{offsets.Length} entries; index 0 starts at file offset 0x{4 + offsets[0]:X}");

static (byte[] Data, uint[] Offsets) Parse(byte[] source)
{
    if (source.Length < 8)
        throw new InvalidDataException("file is shorter than its prefix and first table entry");

    var data = (byte[])source.Clone();
    if (data[3] == 0x10)
    {
        for (var at = 4; at < data.Length; at++)
            data[at] ^= 0x80;
        data[3] = 0;
    }

    var tableBytes = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4, 4));
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > data.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    var count = checked((int)(tableBytes / 4));
    var offsets = new uint[count];
    for (var index = 0; index < count; index++)
    {
        var offset = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4 + index * 4, 4));
        if (offset < tableBytes || offset > data.Length - 4)
            throw new InvalidDataException("record start is outside the file payload");
        offsets[index] = offset;
    }
    return (data, offsets);
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->
The listed routines expose the operations seen in the file layout. They do not establish that these 16 file ids are passed to them.

- `0x1008A980` checks byte 3 and, for marker 0x10, XORs bytes 4 through the supplied buffer length minus one with 0x80, calls a no-op helper, and clears byte 3.
- `0x10096340` returns -1 for a null header pointer and otherwise computes the largest table index as `(firstEntry - 4) >> 2`.
- `0x10096310` rejects a negative or out-of-range signed 16-bit index, then returns the file-relative address selected by its offset-table entry.

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 6137 | `ROM3/1/55.DAT` | 711120 | mapped |
| 6176 | `ROM4/0/95.DAT` | 709584 | mapped |
| 6183 | `ROM4/0/102.DAT` | 700880 | mapped |
| 6300 | `ROM2/13/74.DAT` | 710352 | mapped |
| 55964 | `ROM/177/95.DAT` | 1273808 | unknown |
| 56014 | `ROM/167/36.DAT` | 1231824 | unknown |
| 56342 | `ROM/178/120.DAT` | 977104 | unknown |
| 56358 | `ROM/179/8.DAT` | 947152 | unknown |
| 56392 | `ROM/179/42.DAT` | 1291472 | unknown |
| 56404 | `ROM/179/54.DAT` | 1352912 | unknown |
| 56433 | `ROM/179/83.DAT` | 957392 | unknown |
| 56469 | `ROM/179/119.DAT` | 1242064 | unknown |
| 56517 | `ROM/180/39.DAT` | 1408208 | unknown |
| 85291 | `ROM9/5/77.DAT` | 1183952 | mapped |
| 85302 | `ROM9/5/88.DAT` | 824272 | mapped |
| 86205 | `ROM9/6/35.DAT` | 1035728 | unknown |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6137 | `ROM3/1/55.DAT` | 711120 | unknown |
| 6183 | `ROM4/0/102.DAT` | 700880 | unknown |
| 6285 | `ROM/22/102.DAT` | 729040 | unknown |
| 6300 | `ROM2/13/74.DAT` | 710352 | unknown |
| 6343 | `ROM/23/32.DAT` | 685520 | unknown |
| 55964 | `ROM/177/95.DAT` | 1273808 | unknown |
| 56014 | `ROM/167/36.DAT` | 1231824 | unknown |
| 56342 | `ROM/178/120.DAT` | 977104 | unknown |
| 56358 | `ROM/179/8.DAT` | 947152 | unknown |
| 56392 | `ROM/179/42.DAT` | 1291472 | unknown |
| 56404 | `ROM/179/54.DAT` | 1352912 | unknown |
| 56433 | `ROM/179/83.DAT` | 957392 | unknown |
| 56469 | `ROM/179/119.DAT` | 1242064 | unknown |
| 56517 | `ROM/180/39.DAT` | 1408208 | unknown |
| 86205 | `ROM9/6/35.DAT` | 1035728 | unknown |
<!-- xidats:generated:end files -->
