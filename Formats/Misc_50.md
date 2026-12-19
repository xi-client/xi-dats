# `Misc_50`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `12` files, ids `6184..68529` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 12 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This page groups 12 otherwise unclassified DAT files that the catalogue places together because the first header byte was `0x50`. That byte is the low byte of a three-byte little-endian count of the bytes after the four-byte prefix, so it identifies a length residue, not a format tag; in the installed files six headers begin with `0x50` and six begin with `0x4C`, matching their current sizes. After the four-byte prefix each file holds an offset table followed by variable-length records of localized message text.

`0x1008A8C0` maps a zone or localized-resource number to a file id through `0x1025CC90`, reads that DAT, and decodes the buffer with `0x1008A980`; `0x10094280` calls it during zone entry. `0x10095620` loads a file by resource id and, when its third argument is `1`, decodes the buffer with `0x1008A980`; `0x100AE270` also decodes an event-message buffer with `0x1008A980` after requesting the file. The offset-table accessors `0x10096340` and `0x10096310` expose the record count and a record start pointer. The catalogue marks none of these files as seen loaded; that does not show they are never loaded.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6184 | ROM4/0/103.DAT | 715348 | 715344 | 7797 | 7796 | 0 | 0 |
| 6338 | ROM/23/27.DAT | 867152 | 867148 | 10498 | 10497 | 0 | 0 |
| 55954 | ROM/177/85.DAT | 1358420 | 1358416 | 9256 | 9255 | 0 | 0 |
| 56057 | ROM/167/60.DAT | 1348180 | 1348176 | 10505 | 10504 | 0 | 0 |
| 56088 | ROM/167/81.DAT | 1145428 | 1145424 | 7198 | 7197 | 0 | 0 |
| 56359 | ROM/179/9.DAT | 949588 | 949584 | 7439 | 7438 | 0 | 0 |
| 56508 | ROM/180/30.DAT | 931156 | 931152 | 7198 | 7197 | 0 | 0 |
| 68236 | ROM/364/112.DAT | 690768 | 690764 | 7313 | 7312 | 0 | 0 |
| 68237 | ROM/364/113.DAT | 690768 | 690764 | 7313 | 7312 | 0 | 0 |
| 68524 | ROM/288/0.DAT | 873552 | 873548 | 7539 | 7538 | 0 | 0 |
| 68525 | ROM/288/51.DAT | 873552 | 873548 | 7539 | 7538 | 0 | 0 |
| 68529 | ROM/288/55.DAT | 873552 | 873548 | 7539 | 7538 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

The four-byte prefix is followed by a variable-length table of little-endian record-start offsets and then the concatenated record bytes. The table is variable-length, so the generated census below describes only the fixed prefix; the parsing section describes the tail.

```cpp
struct OffsetRecordTableHeader {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
    // Variable tail from +0x04: uint32_t recordStartOffsets[...]; then the record bytes.
};
```

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as an unsigned little-endian 24-bit value, are the count of bytes after the four-byte prefix. The value equals the file length minus four in all 12 files; the census reports 9 distinct values because duplicate files share a count. No listed reader reads these three bytes as a count: `0x1008A980` tests only byte `3` and receives the buffer length as an argument, while `0x10096340` and `0x10096310` begin at offset `4`; `0x1008A8C0` and `0x10095620` obtain the length from `0x101C61B0`. Whether another client path uses the stored value is unverified.

### descrambleMarker

The byte at offset `3` is `16 (0x10)` in all 12 files. `0x1008A980` reads it at `0x1008A985`: when the value is `0x10`, the routine XORs every byte from offset `4` to the supplied buffer length with `0x80`, calls the no-op helper at `0x1008A9C0`, then writes zero back to this byte. A zero or any other marker leaves the buffer unchanged. The two offset-table routines use the buffer after that transform and do not inspect the marker. This is reversible byte obfuscation, not compression.

### recordStartOffsets

A variable-length array of little-endian `uint32_t` values in the decoded tail, beginning at file offset `4`. The first entry is the byte length of the table, so the table holds `firstEntry / 4` entries; entry `i` sits at `4 + 4*i` and is relative to the address at file offset `4`, making record `i` start at `file + 4 + entry`. `0x10096340` reads the first entry and returns `(firstEntry - 4) >> 2`, the greatest valid record index; a null buffer returns `-1`. `0x10096310` rejects a negative signed 16-bit index or one above that result, reads the selected entry, and returns `file + 4 + entry`, or zero on failure. Decoding all 12 files yields 97,134 entries, 7,198 to 10,505 per file; every entry lies inside its file and successive entries strictly increase in all 12 files, so the next entry is not a generic record length.

### recordBytes

The byte spans after the decoded offset table. `0x1008A980` decodes this area together with the table when the marker is `0x10`. `0x10096310` returns only the span's start pointer; it returns no length and does not parse the bytes. `0x100963B0` forwards an index to `0x10096310` against the buffer referenced by the global at `0x1048AAB8` and returns the resulting pointer. The decoded spans contain localized text in the client's character encoding plus inline control bytes. The text consumer and the control-byte meanings are outside this container and are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`12` of `12` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `OffsetRecordTableHeader` | once at file offset 0 | 12 | 12 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (9 values) | `4C3B0D` ×1, `4C540D` ×3, `4C8A0A` ×2, `50350E` ×1, `507A11` ×1, `507D0E` ×1, `509214` ×1, `50BA14` ×1, `50EA0A` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `OffsetRecordTableHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `OffsetRecordTableHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x10095620`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix without decoding it. Bytes `0..2` are an unsigned little-endian 24-bit count of the bytes after the prefix; verify it equals the file length minus four. When byte `3` is `0x10`, XOR every byte from offset `4` to the end of the file with `0x80` and clear the marker in memory, matching `0x1008A980`. A zero or other marker leaves the tail unchanged.

Read `firstEntry` as a little-endian 32-bit value at offset `4` after decoding. The table holds `firstEntry / 4` entries, and entry `i` at offset `4 + 4*i` is relative to the address at file offset `4`, so record `i` starts at absolute file position `4 + entry`. The greatest valid record index is `(firstEntry - 4) / 4`; `0x10096310` returns zero for an index below zero or above it. Successive entries strictly increase in all 12 files, so an entry is a start offset and the following entry is the next start.

For `ROM/177/85.DAT`, the prefix's byte count is `1,358,416` and the file is `1,358,420` bytes. After XOR decoding the first table entry is `37,024`, so the table has `9,256` entries, the greatest index is `9,255`, and record `0` starts at absolute file offset `37,028`. The files `ROM/364/112.DAT` and `ROM/364/113.DAT` are byte-identical, as are `ROM/288/0.DAT`, `ROM/288/51.DAT` and `ROM/288/55.DAT`.

This C# program decodes and validates a real file, then returns the table offsets:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static (byte[] Data, uint[] Offsets) Parse(string path)
{
    var source = File.ReadAllBytes(path);
    if (source.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    var data = (byte[])source.Clone();
    int payloadBytes = data[0] | (data[1] << 8) | (data[2] << 16);
    if (payloadBytes != data.Length - 4)
        throw new InvalidDataException("payload byte count does not match file");

    if (data[3] == 0x10)
    {
        for (int at = 4; at < data.Length; ++at)
            data[at] ^= 0x80;
        data[3] = 0;
    }
    else if (data[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(data, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > data.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var offsets = new uint[count];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(data, 4 + index * 4);
        if (relative < tableBytes || relative > data.Length - 4)
            throw new InvalidDataException("record start outside the file");
        offsets[index] = relative;
    }
    return (data, offsets);
}

var (_, offsets) = Parse("ROM/177/85.DAT");
Console.WriteLine($"{offsets.Length} entries; index 0 starts at file offset 0x{4 + offsets[0]:X}");
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x10095620`
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

- `0x1008A8C0` resolves a localized resource id from its two 16-bit arguments through `0x1025CC90`, queries the file size with `0x101C61B0`, allocates the buffer, reads the file, decodes it with `0x1008A980`, and stores the resolved file id in a global.
- `0x10095620` reads a file id into a caller-supplied pointer and, when its third argument is `1`, decodes the buffer with `0x1008A980`.
- `0x1008A980` checks the marker at offset `3`, XORs every byte from offset `4` to the supplied buffer length with `0x80` when it is `0x10`, calls the no-op helper at `0x1008A9C0`, and clears the marker.
- `0x10096340` derives the greatest valid record index from the first decoded table entry; a null buffer returns `-1`.
- `0x10096310` bounds-checks a signed 16-bit record index and returns the start pointer of that record, or zero.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6184 | `ROM4/0/103.DAT` | 715348 | unknown |
| 6338 | `ROM/23/27.DAT` | 867156 | unknown |
| 55954 | `ROM/177/85.DAT` | 1358420 | unknown |
| 56057 | `ROM/167/60.DAT` | 1348180 | unknown |
| 56088 | `ROM/167/81.DAT` | 1145428 | unknown |
| 56359 | `ROM/179/9.DAT` | 949588 | unknown |
| 56508 | `ROM/180/30.DAT` | 931156 | unknown |
| 68236 | `ROM/364/112.DAT` | 690772 | unknown |
| 68237 | `ROM/364/113.DAT` | 690772 | unknown |
| 68524 | `ROM/288/0.DAT` | 873556 | unknown |
| 68525 | `ROM/288/51.DAT` | 873556 | unknown |
| 68529 | `ROM/288/55.DAT` | 873556 | unknown |
<!-- xidats:generated:end files -->
