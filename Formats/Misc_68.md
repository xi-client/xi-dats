# `Misc_68`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `12` files, ids `6258..68523` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 12 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 11 files store variable-length records behind a four-byte prefix and a decoded little-endian 32-bit offset table. Byte 0 is `0x68` in every file because it is the low byte of the stored 24-bit payload byte count; the page name comes from that first byte, not from a record type. The marker at byte 3 is `0x10` in every file, telling the load path to XOR bytes from offset 4 through the end of the file with `0x80` before use.

The container matches the offset-record table routines `0x1008A980` (descramble), `0x10096340` (record index limit) and `0x10096310` (record pointer). The localized-resource loader `0x1008A8C0` reads one of these files, allocates 1500 extra bytes, and calls `0x1008A980`. Using the resource-id table selected by `0x1025CC20` and indexed by `0x1025CC90`, its formula selects file `6337` for datId 217 and file `85317` for datId 282 when the localized argument is outside 1000 through 1299. The route that selects the other nine files is **unverified**. Their binary layout and decoding were checked against every file, independently of load coverage.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6337 | ROM/23/26.DAT | 780652 | 780648 | 8553 | 8552 | 0 | 0 |
| 55888 | ROM/177/19.DAT | 1178732 | 1178728 | 7676 | 7675 | 0 | 0 |
| 55908 | ROM/177/39.DAT | 1236332 | 1236328 | 7897 | 7896 | 0 | 0 |
| 55948 | ROM/177/79.DAT | 1321324 | 1321320 | 8982 | 8981 | 0 | 0 |
| 55977 | ROM/167/10.DAT | 1455468 | 1455464 | 11387 | 11386 | 0 | 0 |
| 55988 | ROM/177/100.DAT | 1467500 | 1467496 | 11995 | 11994 | 0 | 0 |
| 56013 | ROM/167/35.DAT | 1172076 | 1172072 | 7529 | 7528 | 0 | 0 |
| 56290 | ROM/178/68.DAT | 1001580 | 1001576 | 8194 | 8193 | 0 | 0 |
| 56361 | ROM/179/11.DAT | 947052 | 947048 | 7404 | 7403 | 0 | 0 |
| 56428 | ROM/179/78.DAT | 943724 | 943720 | 7417 | 7416 | 0 | 0 |
| 85317 | ROM/315/107.DAT | 723820 | 723816 | 7781 | 7780 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc68Header {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 on disk, cleared after XOR
};
#pragma pack(pop)
// Variable tail at +0x04, after XOR decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

There is no fixed-size record struct. Let `B` be the file address plus 4, and let `firstOffset` be the decoded little-endian word at `B`. The offset table occupies `firstOffset` bytes and holds `firstOffset / 4` entries. Entry zero is both record zero's offset and the table byte length. Every entry is relative to `B`. Record `i` begins at `B + recordStartOffsets[i]`; the next entry bounds its stored span, and the final span ends at the file length.

## Fields

### payloadByteCountLe

The three bytes at offsets 0 through 2 form an unsigned 24-bit little-endian value. In all 11 files it equals the file length minus four. Byte 0 is `0x68` in every file; the other two bytes vary with file size (the census lists 11 distinct three-byte values). No listed reader reads these bytes as a length: `0x1008A8C0` queries the size through the file service, `0x1008A980` reads only byte 3 and uses the supplied byte count as its loop bound, and `0x10096340` and `0x10096310` start at offset 4. The parser uses this equality as an input consistency check.

### descrambleMarker

Byte 3 is `0x10` in every file. `0x1008A980` reads it at offset 3; when it equals `0x10`, the routine XORs every byte from offset 4 while the offset is below the supplied byte length, calls `0x1008A9C0`, which changes nothing, and writes zero back to byte 3. Other marker values leave the buffer unchanged. `0x10096340` and `0x10096310` read the decoded table at offset 4 and do not read the marker.

### recordStartOffsets

A variable-length array of little-endian 32-bit offsets begins at file offset 4 after descrambling. The first entry is the table byte length, so the table holds `firstOffset / 4` entries. `0x10096340` reads the first entry and returns `(firstOffset - 4) >> 2`, the largest valid record index; a null header returns `-1`. `0x10096310` rejects a negative signed 16-bit index or an index greater than that result, reads the selected entry at `file + 4 + 4 * index`, and returns `file + 4 + entry`.

Every first offset is a positive multiple of four. Across all 11 files there are 94,815 entries total, from 7,404 through 11,995 per file, and table lengths range from 29,616 to 47,980 bytes. Every entry lies inside its decoded record area, and every entry after the first increases strictly.

### recordBytes

The record bytes follow the offset table. Each offset marks a record start, the next offset marks its end, and the final record ends at end of file. `0x10096310` returns a pointer to the selected record, and `0x1008A980` decodes these bytes together with the table.

Across all 94,815 records, lengths range from 4 to 1,303 bytes, with 510 distinct lengths and no empty record. The record contents have not been semantically identified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`11` of `11` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc68Header` | once at file offset 0 | 11 | 11 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (11 values) | `680B0B` ×1, `682914` ×1, `683516` ×1, `68480F` ×1, `686416` ×1, `68660E` ×1, `68730E` ×1, `68DD12` ×1, `68E211` ×1, `68E90B` ×1, `68FC11` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc68Header` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc68Header` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10095620`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix unchanged. When byte 3 is `0x10`, XOR every byte from offset 4 through the end of the file with `0x80` and clear the marker in memory, matching `0x1008A980`. Read `firstOffset` from decoded offset 4, then read `firstOffset / 4` little-endian offset entries. Add 4 to each entry for its absolute file position; each span ends at the next position, and the last span ends at the file length.

For `ROM/23/26.DAT`, the file has 780,652 bytes, the prefix's payload count is 780,648, and the decoded first offset is 34,212. That gives 8,553 records, with the first record starting at file offset 34,216.

This C# program parses a real file such as `ROM/23/26.DAT`. It checks the payload byte count, the offset table length, and that the record offsets stay inside the record area and increase.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> ReadRecords(byte[] source)
{
    if (source.Length < 8)
        throw new InvalidDataException("file has no offset table");

    int payloadBytes = source[0] | (source[1] << 8) | (source[2] << 16);
    if (payloadBytes != source.Length - 4)
        throw new InvalidDataException("payload byte count does not match file");

    var bytes = (byte[])source.Clone();
    if (bytes[3] == 0x10)
    {
        for (int at = 4; at < bytes.Length; at++)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var starts = new int[count];
    for (int index = 0; index < count; index++)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= bytes.Length - 4)
            throw new InvalidDataException("record offset outside record area");
        starts[index] = checked(4 + (int)relative);
        if (index > 0 && starts[index] <= starts[index - 1])
            throw new InvalidDataException("record offsets are not increasing");
    }

    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int index = 0; index < count; index++)
    {
        int end = index + 1 < count ? starts[index + 1] : bytes.Length;
        records.Add(bytes.AsMemory(starts[index], end - starts[index]));
    }
    return records;
}

var records = ReadRecords(File.ReadAllBytes("ROM/23/26.DAT"));
Console.WriteLine(records.Count); // 8553
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x1008A980`
- `0x1008A9C0`
- `0x10095620`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

These routines establish the container transform and record lookup. They do not establish which code selects the other nine files.

- `0x1008A8C0` maps its arguments to a localized resource id through `0x1025CC90`, queries the size, allocates size plus 1500 bytes, reads the file, calls `0x1008A980` to descramble it, and records the resource id.
- `0x1008A980` reads byte 3, and for value `0x10` XORs bytes from offset 4 while below the supplied byte length, calls `0x1008A9C0`, then clears byte 3.
- `0x1008A9C0` returns without accessing the buffer.
- `0x10095620` reads the file id from its second argument into the buffer from its first argument and calls `0x1008A980` when its third argument equals 1. Its caller `0x10095520` supplies localized resource slots 99 through 106 and fixed ids 7032 and 7036.
- `0x10096340` returns `-1` for a null header; otherwise it reads the first offset word and computes `(word - 4) >> 2`.
- `0x10096310` rejects a negative signed 16-bit index or an index above that limit, reads the selected offset word, and returns the header address plus 4 plus the offset.

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 6337 | `ROM/23/26.DAT` | 780652 | mapped |
| 55888 | `ROM/177/19.DAT` | 1178732 | unknown |
| 55908 | `ROM/177/39.DAT` | 1236332 | unknown |
| 55948 | `ROM/177/79.DAT` | 1321324 | unknown |
| 55977 | `ROM/167/10.DAT` | 1455468 | unknown |
| 55988 | `ROM/177/100.DAT` | 1467500 | unknown |
| 56013 | `ROM/167/35.DAT` | 1172076 | unknown |
| 56290 | `ROM/178/68.DAT` | 1001580 | unknown |
| 56361 | `ROM/179/11.DAT` | 947052 | unknown |
| 56428 | `ROM/179/78.DAT` | 943724 | unknown |
| 85317 | `ROM/315/107.DAT` | 723820 | mapped |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6258 | `ROM/22/75.DAT` | 760172 | unknown |
| 6337 | `ROM/23/26.DAT` | 780652 | unknown |
| 55888 | `ROM/177/19.DAT` | 1178732 | unknown |
| 55908 | `ROM/177/39.DAT` | 1236332 | unknown |
| 55948 | `ROM/177/79.DAT` | 1321324 | unknown |
| 55977 | `ROM/167/10.DAT` | 1455468 | unknown |
| 55988 | `ROM/177/100.DAT` | 1467500 | unknown |
| 56013 | `ROM/167/35.DAT` | 1172076 | unknown |
| 56290 | `ROM/178/68.DAT` | 1001580 | unknown |
| 56361 | `ROM/179/11.DAT` | 947052 | unknown |
| 56428 | `ROM/179/78.DAT` | 943724 | unknown |
| 68523 | `ROM/281/91.DAT` | 875116 | unknown |
<!-- xidats:generated:end files -->
