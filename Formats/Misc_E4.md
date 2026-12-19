# `Misc_E4`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `14` files, ids `6221..85909` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 14 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 14 files share a four-byte prefix, a little-endian offset table, and variable-length records. Bytes 0 through 2 hold the file length minus four as an unsigned 24-bit little-endian value, and byte 3 is `0x10` in all 14 files. When byte 3 is `0x10`, the bytes from offset 4 through EOF are stored XORed with `0x80`. The decoded table at offset 4 starts with its own byte length followed by offsets relative to offset 4; the records follow the table. The catalogue marks none of these files as seen loaded, and no loader is linked to their ids. Their game purpose, lookup, and load timing remain unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6221 | ROM/22/38.DAT | 912640 | 912636 | 11993 | 11992 | 0 | 0 |
| 6264 | ROM/22/81.DAT | 719332 | 719328 | 7776 | 7775 | 0 | 0 |
| 6352 | ROM/23/41.DAT | 1125604 | 1125600 | 12265 | 12264 | 0 | 0 |
| 7027 | ROM/27/72.DAT | 59880 | 59876 | 1024 | 1023 | 0 | 0 |
| 56056 | ROM/167/59.DAT | 1410280 | 1410276 | 11487 | 11486 | 0 | 0 |
| 56291 | ROM/178/69.DAT | 960232 | 960228 | 7634 | 7633 | 0 | 0 |
| 56426 | ROM/179/76.DAT | 937192 | 937188 | 7328 | 7327 | 0 | 0 |
| 56515 | ROM/180/37.DAT | 1820648 | 1820644 | 15291 | 15290 | 2 | 0 |
| 56537 | ROM/180/59.DAT | 1340136 | 1340132 | 12239 | 12238 | 0 | 0 |
| 69124 | ROM/287/18.DAT | 986856 | 986852 | 7484 | 7483 | 0 | 0 |
| 69125 | ROM/288/61.DAT | 986856 | 986852 | 7484 | 7483 | 0 | 0 |
| 69129 | ROM/288/65.DAT | 986856 | 986852 | 7484 | 7483 | 0 | 0 |
| 85295 | ROM9/5/81.DAT | 762340 | 762336 | 7897 | 7896 | 0 | 0 |
| 85909 | ROM9/6/15.DAT | 1253608 | 1253604 | 7836 | 7835 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | 4 |

The fixed prefix is followed by little-endian 32-bit record offsets and the record bytes. Offsets are relative to the address at byte 4. When byte 3 is `0x10`, bytes from offset 4 through EOF are XORed with `0x80`.

```cpp
struct MiscE4FilePrefix {
    uint8_t fileSizeMinusFour[3];
    uint8_t descrambleMarker;
    // Variable tail after decoding: uint32_t recordStartOffsets[entryCount];
    // followed by recordBytes.
};
```

## Fields

### fileSizeMinusFour

Bytes 0 through 2 form an unsigned 24-bit little-endian value. In all 14 files it equals the file length minus four. The client never reads this field in the routines checked (`0x1008A980`, `0x1008A8C0`, `0x10096340`, `0x10096310`, `0x100963E0`, and `0x10096410`): `0x1008A980` reads byte 3 and bytes from offset 4, the table routines read from offset 4, and `0x1008A8C0` passes the buffer and caller-supplied length to `0x1008A980` without reading the prefix. Whether another client path uses the size value is unverified. Census: 12 distinct values across the 14 files; `E40E0F` occurs 3 times and each of the other 11 values occurs once. Byte 0 is `E4` in 10 files, `E0` in 3 files, and `FC` in 1 file.

### descrambleMarker

Byte 3 is `0x10` in all 14 files. `0x1008A980` reads this byte, returns when it is zero or not `0x10`, and otherwise XORs every byte from offset 4 through the supplied buffer length minus one with `0x80`, calls a no-op helper, and clears the byte to zero. Census: constant `16 (0x10)`.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`14` of `14` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscE4FilePrefix` | once at file offset 0 | 14 | 14 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `fileSizeMinusFour` | `uint8_t[3]` | +0x00 | small set (12 values) | `E02C11` ×1, `E0A10B` ×1, `E0F90A` ×1, `E40E0F` ×3, `E42013` ×1, `E44C0E` ×1, `E47214` ×1, `E48415` ×1, `E4A60E` ×1, `E4C71B` ×1, `E4E900` ×1, `FCEC0D` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `fileSizeMinusFour` | `MiscE4FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscE4FilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x100963E0`, `0x10096410`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All 14 files use marker `0x10`, so their table and record bytes are XOR-encoded. Leave the four-byte prefix untouched, XOR every byte from offset 4 through EOF with `0x80`, then read little-endian 32-bit entries starting at offset 4. The first entry is the table byte length, so dividing it by four gives the entry count; the reader computes the highest valid index as `(first entry - 4) >> 2`. Each entry is a byte offset relative to byte 4 and points to a record start. In 13 of the 14 files the entries are nondecreasing and record `i` spans from entry `i` to entry `i + 1`, with the last record ending at EOF. `ROM/180/37.DAT` has two decreasing steps: the entries at zero-based indices 13,361 and 13,376 are greater than the entries that follow them, so a parser should not require strictly increasing offsets.

For `ROM/27/72.DAT`, the stored first table word `0x80809080` decodes to `0x1000`, or 4,096 bytes. That gives 1,024 entries and places the first record at file offset 4,100.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

var offsets = ReadOffsets(File.ReadAllBytes("ROM/27/72.DAT"));
Console.WriteLine(offsets.Length); // 1024

static uint[] ReadOffsets(byte[] source)
{
    if (source.Length < 8)
        throw new InvalidDataException("file has no offset table");
    var storedSize = source[0] | (source[1] << 8) | (source[2] << 16);
    if (storedSize != source.Length - 4)
        throw new InvalidDataException("prefix length does not match file size");

    var bytes = (byte[])source.Clone();
    if (bytes[3] == 0x10)
    {
        for (var at = 4; at < bytes.Length; at++)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }

    var tableBytes = BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(4, 4));
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");
    var count = checked((int)(tableBytes / 4));
    var offsets = new uint[count];
    for (var index = 0; index < count; index++)
    {
        var value = BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(4 + index * 4, 4));
        if (value > bytes.Length - 4)
            throw new InvalidDataException("record offset outside the file");
        offsets[index] = value;
    }
    return offsets;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096410`
- `0x100963E0`
<!-- xidats:generated:end readers -->

These routines match the transform and offset-table operations in the files. No link from these routines to the 14 file ids or to a game feature is established.

- `0x1008A980` applies the marker-controlled XOR to bytes after the prefix and clears the marker.
- `0x10096410` passes its stored header pointer and the signed 16-bit index to the read helper.
- `0x100963E0` does the same with a second stored header pointer (the two wrappers read different globals).

The read helper rejects a negative index or one greater than `(first entry - 4) >> 2`, then returns the address at byte 4 plus the selected offset.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6221 | `ROM/22/38.DAT` | 912616 | unknown |
| 6264 | `ROM/22/81.DAT` | 719336 | unknown |
| 6352 | `ROM/23/41.DAT` | 1125608 | unknown |
| 7027 | `ROM/27/72.DAT` | 59880 | unknown |
| 56056 | `ROM/167/59.DAT` | 1410280 | unknown |
| 56291 | `ROM/178/69.DAT` | 960232 | unknown |
| 56426 | `ROM/179/76.DAT` | 937192 | unknown |
| 56515 | `ROM/180/37.DAT` | 1820648 | unknown |
| 56537 | `ROM/180/59.DAT` | 1340136 | unknown |
| 69124 | `ROM/287/18.DAT` | 986856 | unknown |
| 69125 | `ROM/288/61.DAT` | 986856 | unknown |
| 69129 | `ROM/288/65.DAT` | 986856 | unknown |
| 85295 | `ROM9/5/81.DAT` | 762344 | unknown |
| 85909 | `ROM9/6/15.DAT` | 1253608 | unknown |
<!-- xidats:generated:end files -->
