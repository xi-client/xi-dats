# `Misc_70`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `14` files, ids `96..56445` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 14 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

`Misc_70` is a catalogue bucket, not a verified single file format. The catalogue grouped these 14 ids by their first byte at catalogue time; in the installed files byte 0 is `0x70` in 12 files, `0x88` in id 6224 and `0x6C` in id 6314. Thirteen of the 14 files share one layout: a four-byte prefix whose three low bytes form a little-endian 24-bit value equal to the file length minus four and whose fourth byte is `0x10`, followed by an XOR-encoded offset table and variable-length record bytes. In those 13 files byte 0 is simply the low byte of that length value, not a type tag. December `0x1008A980` transforms the tail, and `0x10096340` and `0x10096310` index the table. What the record bytes encode is unverified.

The remaining file, id 96 (`ROM/327/122.DAT`, 3,588 bytes), has a different layout. It begins with the 32-bit count `112` and holds 112 consecutive 32-byte entries whose ASCII labels are action or emote names such as `aim`, `amazed` and `angry`. Its reader, caller and game purpose are unverified, and it does not use the offset-table layout described below.

The catalogue marks none of these 14 files as seen loaded; their reachability is unknown. That does not show they are never loaded. The three December routines above establish how a matching buffer is transformed and indexed, but no route from the 13 table file ids to those routines is verified; their game purpose, owning subsystem, loader and load timing remain unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6224 | ROM/22/41.DAT | 1005708 | 1005704 | 13132 | 13131 | 0 | 0 |
| 6314 | ROM/23/3.DAT | 867440 | 867436 | 11442 | 11441 | 0 | 0 |
| 55875 | ROM/177/6.DAT | 1179508 | 1179504 | 7676 | 7675 | 0 | 0 |
| 55884 | ROM/177/15.DAT | 1175156 | 1175152 | 7634 | 7633 | 0 | 0 |
| 55955 | ROM/177/86.DAT | 1332340 | 1332336 | 9034 | 9033 | 0 | 0 |
| 56059 | ROM/167/62.DAT | 1407092 | 1407088 | 11388 | 11387 | 0 | 0 |
| 56095 | ROM/167/87.DAT | 2066548 | 2066544 | 15291 | 15290 | 2 | 0 |
| 56106 | ROM/167/98.DAT | 1949044 | 1949040 | 13799 | 13798 | 2 | 0 |
| 56108 | ROM/167/100.DAT | 1959028 | 1959024 | 15435 | 15434 | 0 | 0 |
| 56111 | ROM/167/103.DAT | 1347444 | 1347440 | 8821 | 8820 | 0 | 0 |
| 56117 | ROM/178/12.DAT | 1536628 | 1536624 | 12239 | 12238 | 0 | 0 |
| 56337 | ROM/178/115.DAT | 970868 | 970864 | 7709 | 7708 | 0 | 0 |
| 56445 | ROM/179/95.DAT | 1156468 | 1156464 | 10514 | 10513 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---:|
| **header-size** | 4 |

```cpp
struct Misc70FilePrefix {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
};
// In the 13 table files, the variable tail after byte 3 is:
// uint32_t recordStartOffsets[recordCount]; // at offset 4, little-endian, relative to offset 4
// uint8_t recordBytes[...];                 // after the offset table, up to EOF
```

In the 13 table files, bytes 0 through 2 are a little-endian 24-bit byte count equal to the file length minus four, byte 3 is the `0x10` descramble marker, and the tail from offset 4 is XOR-encoded with `0x80`. After decoding, the first little-endian `uint32_t` at offset 4 is the byte length of the offset table, so the number of entries is that value divided by four. Every entry is a byte offset relative to file offset 4, and `0x10096310` returns the record start at `4 + entry[index]`. The table stores starts only; it stores no record lengths.

The census checks the four-byte prefix once at offset 0 in all 14 files. In id 96 the three-byte value is `0x70` (`112`), the record count, and byte 3 is `0`, so that file does not fit the table layout.

## Fields

### payloadByteCountLe

These three bytes at offsets 0 through 2 form a little-endian 24-bit value. In the 13 table files it equals the file length minus four in every file. The listed December routines never read these three bytes: `0x1008A980` reads only byte 3 and uses the caller-supplied buffer length as its loop bound, `0x10096340` reads the first table word at offset 4, and `0x10096310` reads a table entry at offset 4 plus an index. In id 96 the same three bytes hold `0x70` (`112`), the record count, which does not match that file's length minus four. The census lists 14 distinct three-byte values, one per file.

### descrambleMarker

This byte at offset 3 selects the tail transform. `0x1008A980` reads it; when the value is `0x10`, the routine XORs every byte from offset 4 up to, but not including, the caller-supplied buffer length with `0x80`, calls an immediately-returning helper, and clears the byte to zero. Any other value, zero included, skips the transform and leaves the buffer unchanged; `0x10096340` and `0x10096310` use the decoded table and do not read the marker. The census lists two values: `0x10` in 13 files and `0` in id 96.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`14` of `14` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc70FilePrefix` | once at file offset 0 | 14 | 14 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (14 values) | `6C3C0D` ×1, `700000` ×1, `705414` ×1, `707217` ×1, `707815` ×1, `70881F` ×1, `708F14` ×1, `70A511` ×1, `70BD1D` ×1, `70D00E` ×1, `70E41D` ×1, `70EE11` ×1, `70FF11` ×1, `88580F` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | small set (2 values) | `0` ×1, `16 (0x10)` ×13; every value a multiple of 16; bits set: 4 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc70FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc70FilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

For the 13 table files, read the four-byte prefix and check that bytes 0 through 2 equal the file length minus four and byte 3 is `0x10`. XOR every byte from offset 4 through the end of the file with `0x80`, then read the little-endian `uint32_t` at offset 4; it is the offset-table byte length. The table holds that value divided by four entries, each a little-endian `uint32_t` relative to offset 4. Entry 0 equals the table length in every one of the 13 files, so the first record starts immediately after the table. `0x10096340` returns `(entry[0] - 4) >> 2`, which is the greatest valid record index; `0x10096310` checks a signed 16-bit index against that maximum and returns a pointer to `4 + entry[index]`.

Over the 13 table files there are 144,114 entries in total: 7,634 to 15,435 entries per file, with tables of 30,536 to 61,740 bytes. Every entry in a file is distinct, and the final entry lies 46 to 459 bytes before the end of the file. Entries are strictly increasing in 11 of the 13 files. In id 56095 two adjacent entries decrease (at indices 13361 and 13376), and in id 56106 the same occurs at indices 13073 and 13088; a parser must index the table directly rather than reject or reorder it. Each offset marks a record start, and the reader returns the address at `4 + entry[index]` without interpreting the record bytes.

File id 96 does not follow this layout. Its first little-endian `uint32_t` is `112`, and it holds 112 consecutive 32-byte entries starting at offset 4. In each entry the first three little-endian `uint16_t` values are the entry number, `2 * index`, and `2 * index + 1`, followed by a NUL-padded ASCII label beginning at entry offset 8. The client reader for this file is unverified.

This sample decodes the offset table of `ROM/177/6.DAT`, which has 7,676 entries whose first offset is 30,704.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

var bytes = File.ReadAllBytes("ROM/177/6.DAT");
var offsets = ReadOffsetTable(bytes);
Console.WriteLine(offsets.Count);   // 7676
Console.WriteLine(offsets[0]);      // 30704

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<uint> ReadOffsetTable(byte[] bytes)
{
    if (bytes.Length < 8)
        throw new InvalidDataException("file has no offset table");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("payload length does not match file size");
    if (bytes[3] != 0x10)
        throw new InvalidDataException("unexpected descramble marker");

    for (int at = 4; at < bytes.Length; at++)
        bytes[at] ^= 0x80;

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var offsets = new List<uint>(count);
    for (int index = 0; index < count; index++)
    {
        uint offset = ReadU32(bytes, 4 + index * 4);
        if (offset < tableBytes || offset > payloadBytes)
            throw new InvalidDataException("record offset outside the record area");
        offsets.Add(offset);
    }
    return offsets;
}
```

## Readers

The three listed December routines transform and index a buffer with this prefix-and-offset-table layout. No caller ties them to the 13 table file ids, and no December reader is verified for file id 96.

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

- `0x1008A980` checks byte 3; when it is `0x10`, it XORs each byte from offset 4 up to, but not including, the supplied buffer length with `0x80`, calls an immediately-returning helper, and clears byte 3.
- `0x10096340` returns the greatest valid record index from the first table word: `-1` for a null buffer, otherwise `(firstWord - 4) >> 2`.
- `0x10096310` rejects a negative signed 16-bit index or an index above the value from `0x10096340`, then returns the buffer address plus 4 plus the selected table entry.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 96 | `ROM/327/122.DAT` | 3588 | unknown |
| 6224 | `ROM/22/41.DAT` | 1005684 | unknown |
| 6314 | `ROM/23/3.DAT` | 867444 | unknown |
| 55875 | `ROM/177/6.DAT` | 1179508 | unknown |
| 55884 | `ROM/177/15.DAT` | 1175156 | unknown |
| 55955 | `ROM/177/86.DAT` | 1332340 | unknown |
| 56059 | `ROM/167/62.DAT` | 1407092 | unknown |
| 56095 | `ROM/167/87.DAT` | 2066548 | unknown |
| 56106 | `ROM/167/98.DAT` | 1949044 | unknown |
| 56108 | `ROM/167/100.DAT` | 1959028 | unknown |
| 56111 | `ROM/167/103.DAT` | 1347444 | unknown |
| 56117 | `ROM/178/12.DAT` | 1536628 | unknown |
| 56337 | `ROM/178/115.DAT` | 970868 | unknown |
| 56445 | `ROM/179/95.DAT` | 1156468 | unknown |
<!-- xidats:generated:end files -->
