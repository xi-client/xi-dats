# `Misc_6C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `10` files, ids `6151..85324` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 10 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

`Misc_6C` groups 10 unclassified files whose first byte is `0x6C` in nine of them (the tenth begins with `0x68`). Each file is a container with a four-byte prefix: a three-byte little-endian byte count and a descramble marker, followed by an XOR-obfuscated table of 32-bit record offsets and variable-length records. Record payloads contain text-like bytes. The catalogue marks all 10 files with unknown reachability and none as seen loaded. No route from these file ids to the container readers or to a loader is verified, so the files' game purpose, owning subsystem, and load timing are unverified. The decoder `0x1008A980` is called in December code from `0x1008A8C0`, `0x10095620`, `0x100AE270`, and `0x100AEB30`.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6151 | ROM3/1/69.DAT | 716656 | 716652 | 7771 | 7770 | 0 | 0 |
| 6203 | ROM/22/20.DAT | 819056 | 819052 | 9067 | 9066 | 0 | 0 |
| 55871 | ROM/177/2.DAT | 1175920 | 1175916 | 7634 | 7633 | 0 | 0 |
| 56120 | ROM/167/108.DAT | 1241968 | 1241964 | 8114 | 8113 | 0 | 0 |
| 56388 | ROM/179/38.DAT | 1310832 | 1310828 | 12260 | 12259 | 0 | 0 |
| 56441 | ROM/179/91.DAT | 1041520 | 1041516 | 8180 | 8179 | 0 | 0 |
| 56479 | ROM/180/1.DAT | 1214576 | 1214572 | 11388 | 11387 | 0 | 0 |
| 56529 | ROM/180/51.DAT | 1597296 | 1597292 | 13473 | 13472 | 0 | 0 |
| 85317 | ROM/315/107.DAT | 723820 | 723816 | 7781 | 7780 | 0 | 0 |
| 85324 | ROM/337/62.DAT | 728688 | 728684 | 7875 | 7874 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

```cpp
struct Misc6CFilePrefix {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
    // From offset 0x04: variable-length recordStartOffsets, then recordBytes.
};
```

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as an unsigned little-endian 24-bit value. Unit: one byte count. In all 10 files this value equals the file size minus four. The client never reads this field through the listed readers: `0x1008A980` receives the buffer length as an argument, and `0x10096340` and `0x10096310` begin at offset `4`. Whether another client path uses the stored value is unverified.

### descrambleMarker

The byte at offset `3`. It is `16` (`0x10`) in all 10 files. `0x1008A980` reads it; when it is `0x10` and the supplied buffer length is greater than four, that routine XORs every byte from offset `4` to the supplied length minus one with `0x80`, calls `0x1008A9C0`, then writes zero to offset `3`. Any other marker value leaves the buffer and the marker unchanged.

### recordStartOffsets

This variable-length array of little-endian `uint32_t` values begins at offset `4`, after decoding. Entry `0` is the table's byte length, which is four times the number of entries, and also the offset of the first record from the address at offset `4`. `0x10096340` reads the first value at offset `4` and returns `(value - 4) >> 2`, the greatest valid record index, or `-1` for a null header. `0x10096310` sign-extends a 16-bit index, rejects a negative index or one greater than that maximum, reads the entry at `4 + 4 * index`, and returns the address `4 + entry` from the buffer start. Across all 10 files, the tables hold 93,543 entries in total: 7,634 to 13,473 entries and 30,536 to 53,892 table bytes per file. Every entry is at or beyond the table length and inside the file, and entries increase strictly in every file.

### recordBytes

The variable-length byte spans follow the offset table. Record `i` starts at file offset `4 + entry[i]`; its end is the next entry's start, and the final record ends at end of file. The client routines return a start pointer and do not expose record lengths. `0x1008A980` XOR-decodes these bytes together with the offset table; `0x10096310` returns the selected record pointer without interpreting its contents. Across all 10 files the 93,543 records range from 2 to 1,479 bytes long, have 556 distinct lengths, and are never empty. The records include text-like bytes; their meaning is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`10` of `10` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc6CFilePrefix` | once at file offset 0 | 10 | 10 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (10 values) | `680B0B` ×1, `6C0014` ×1, `6C1E0B` ×1, `6C5F18` ×1, `6C7F0C` ×1, `6C8812` ×1, `6CE40F` ×1, `6CEF0A` ×1, `6CF111` ×1, `6CF312` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc6CFilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc6CFilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

For each file, read the whole buffer. The three-byte little-endian value at offset `0` must equal the file size minus four; the byte at offset `3` is the descramble marker. In all 10 files the marker is `0x10`, matching `0x1008A980`: XOR every byte from offset `4` to end of file with `0x80`, then clear the marker. Other marker values leave the buffer unchanged. Read the first decoded `uint32_t` at offset `4` as the offset-table byte length, which is also the first entry. The entry count is that value divided by four, and the greatest valid index is `(value - 4) >> 2`. Read each entry as a little-endian `uint32_t`; record `i` begins at file offset `4 + entry[i]`, ends where record `i + 1` begins, and the last record ends at end of file.

This C# parser reads a real file such as `ROM/177/2.DAT` and validates the header and complete offset table before returning the record spans.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadMisc6C(string path)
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

Console.WriteLine(ReadMisc6C("ROM/177/2.DAT").Count); // 7634 records
```

## Readers

The routines below implement this container's operations. Their association with the 10 file ids on this page is unverified: the catalogue shows none of these files loaded.

- `0x1008A980` reads the marker at offset `3` and, when it is `0x10` and the supplied length exceeds four, XOR-decodes the tail with `0x80`, calls `0x1008A9C0`, and clears the marker.
- `0x10096340` returns the greatest valid record index `(firstValue - 4) >> 2`, or `-1` for a null header.
- `0x10096310` bounds-checks a signed 16-bit record index and returns the address selected by the offset table.

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6151 | `ROM3/1/69.DAT` | 716656 | unknown |
| 6203 | `ROM/22/20.DAT` | 819056 | unknown |
| 55871 | `ROM/177/2.DAT` | 1175920 | unknown |
| 56120 | `ROM/167/108.DAT` | 1241968 | unknown |
| 56388 | `ROM/179/38.DAT` | 1310832 | unknown |
| 56441 | `ROM/179/91.DAT` | 1041520 | unknown |
| 56479 | `ROM/180/1.DAT` | 1214576 | unknown |
| 56529 | `ROM/180/51.DAT` | 1597296 | unknown |
| 85317 | `ROM/315/107.DAT` | 723824 | unknown |
| 85324 | `ROM/337/62.DAT` | 728688 | unknown |
<!-- xidats:generated:end files -->
