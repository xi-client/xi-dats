# `Misc_EC`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `10` files, ids `6141..85313` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 10 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These ten files share a four-byte prefix and a variable tail containing little-endian record offsets and record bytes. The first three bytes are an unsigned little-endian 24-bit count equal to the file size minus four in every installed file, and byte `3` is `0x10` in all ten. Because the page name comes from the catalogue's first-byte grouping, it reflects the low byte of that payload count rather than a separate type tag: nine prefixes begin with `0xEC` and the prefix of id `6141` begins with `0xE8`. When byte `3` is `0x10`, the bytes from offset `4` through the end of the file are stored XORed with `0x80`.

The layout matches the offset-record container read by `0x1008A980` (descramble), `0x10096340` (record count), and `0x10096310` (record lookup), which localized message loaders call. No route from these ten file ids to a loader is established in the catalogue or the client code checked, and the catalogue marks none of them as seen loaded; their game purpose and load timing remain unverified. The encoding and meaning of the record bytes are also unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6141 | ROM3/1/59.DAT | 711148 | 711144 | 7699 | 7698 | 0 | 0 |
| 6369 | ROM/23/58.DAT | 807408 | 807404 | 8444 | 8443 | 0 | 0 |
| 55922 | ROM/177/53.DAT | 1194992 | 1194988 | 7908 | 7907 | 0 | 0 |
| 55942 | ROM/177/73.DAT | 1182192 | 1182188 | 7662 | 7661 | 0 | 0 |
| 55987 | ROM/177/99.DAT | 1428976 | 1428972 | 11564 | 11563 | 0 | 0 |
| 56336 | ROM/178/114.DAT | 1095920 | 1095916 | 9599 | 9598 | 0 | 0 |
| 56429 | ROM/179/79.DAT | 968688 | 968684 | 7688 | 7687 | 0 | 0 |
| 56488 | ROM/180/10.DAT | 969200 | 969196 | 7728 | 7727 | 0 | 0 |
| 68826 | ROM/288/57.DAT | 1201904 | 1201900 | 7492 | 7491 | 0 | 0 |
| 85313 | ROM/375/126.DAT | 684784 | 684780 | 7241 | 7240 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct MiscEcFilePrefix {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
};
#pragma pack(pop)
// Variable tail from +0x04 after XOR decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // offsets are relative to +0x04
// uint8_t recordBytes[...];                    // ends at EOF
```

The fixed prefix is four bytes. After decoding, the tail starts at offset `4` with a variable table of little-endian 32-bit offsets relative to byte `4`, followed by the record bytes. The first table word is both the table's byte length and the first record's relative offset, so the table holds that value divided by four entries.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as an unsigned little-endian 24-bit number, give the number of bytes after the four-byte prefix. The unit is bytes. In all 10 installed files this equals the file length minus four. The first byte is therefore the payload count modulo 256: `0xEC` in nine files and `0xE8` in id `6141`.

The client never reads these three bytes in the listed readers. `0x1008A980` reads only byte `3` of the prefix and uses the caller-supplied byte length as its loop bound; `0x10096340` reads the four-byte value at offset `4`; `0x10096310` selects entries from offset `4`; and the loaders that call `0x1008A980` obtain the file size from a separate size query. Whether another client path consults these bytes is unverified.

The all-file census classifies the field as a small set of 10 values, each occurring once: `E8D90A` ×1, `EC0912` ×1, `EC3B12` ×1, `EC510C` ×1, `EC5612` ×1, `EC720A` ×1, `ECB810` ×1, `ECC70E` ×1, `ECC90E` ×1, `ECCD15` ×1.

### descrambleMarker

The byte at offset `3` selects the tail transform. Its unit is a marker value; the all-file census gives a constant `16 (0x10)` in all 10 files. At `0x1008A985`, `0x1008A980` loads this byte. When it is `0x10`, the routine XORs each byte from offset `4` up to, but not including, the caller-supplied byte length with `0x80`, calls a no-op helper, and writes zero to this byte; the routine returns the loop's final offset. A zero or any other value returns without changing the buffer or the marker. No file-specific caller path for these ids is established.

### recordStartOffsets

After any transform, the variable table begins at offset `4` and contains little-endian 32-bit byte offsets relative to offset `4`. Its first value is the table's byte length, so the number of entries is that value divided by four. Across all 10 files the table contains 83,025 entries in total, with 7,241 to 11,564 entries per file; the first value equals the table size in every file, and all offsets increase strictly and remain within the decoded payload.

`0x10096340` reads the first word at offset `4`, subtracts four, and shifts right by two, returning the greatest valid zero-based record index; for a null header it returns `-1`. `0x10096310` reads a signed 16-bit index, returns null for a negative index or one greater than that value, and otherwise returns the buffer address plus four plus the selected 32-bit table entry. No listed reader uses an entry as the end of a record.

### recordBytes

The variable byte spans after the table are the records. Entry `i` marks record `i`'s start; the next entry marks its end, and the last record ends at the end of the file. The unit is bytes per record. Across all 83,025 records in the 10 files, lengths range from 2 to 1,473 bytes with 451 distinct lengths and no empty spans.

When the marker is `0x10`, `0x1008A980` XORs these bytes with `0x80`. `0x10096310` returns a pointer to the selected record start and does not inspect its contents. The record encoding and meaning are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`10` of `10` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscEcFilePrefix` | once at file offset 0 | 10 | 10 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (10 values) | `E8D90A` ×1, `EC0912` ×1, `EC3B12` ×1, `EC510C` ×1, `EC5612` ×1, `EC720A` ×1, `ECB810` ×1, `ECC70E` ×1, `ECC90E` ×1, `ECCD15` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `MiscEcFilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscEcFilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first four bytes unchanged and check that the little-endian 24-bit value at bytes `0..2` equals the file length minus four. If byte `3` is `0x10`, XOR every byte from offset `4` through EOF with `0x80` and clear byte `3` in memory; any other marker leaves the bytes unchanged. Read the first little-endian 32-bit word at offset `4` as the table's byte length. Divide it by four to get the number of table entries; each entry is relative to byte `4`, so add four to get its absolute file position. The next entry ends a record, and the final record ends at EOF.

For `ROM/23/58.DAT`, the file is 807,408 bytes, the prefix's payload count is 807,404, and the decoded first table word is 33,776. That gives 8,444 entries and places the first record at absolute offset 33,780. The same parse over all 10 files returns 83,025 records, with every offset increasing and inside its file.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ParseRecords(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or offset table");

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
    var starts = new int[count];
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

    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int index = 0; index < count; ++index)
    {
        int end = index + 1 < count ? starts[index + 1] : bytes.Length;
        records.Add(bytes.AsMemory(starts[index], end - starts[index]));
    }
    return records;
}

Console.WriteLine(ParseRecords("ROM/23/58.DAT").Count); // 8444
```

## Readers

These routines implement the transform and generic offset-table access for buffers with this prefix layout. No load of the ten file ids on this page was observed, so their connection to these routines is unverified.

- `0x1008A980` reads the byte at offset `3`; for `0x10` it XORs bytes from offset `4` up to but not including the supplied byte length with `0x80`, calls a no-op helper, clears the marker, and returns the final offset.
- `0x10096340` reads the first table word at offset `4` and returns `(word - 4) >> 2`, the greatest valid record index, or `-1` for a null header.
- `0x10096310` rejects a negative signed 16-bit index or one greater than that count; otherwise it returns the buffer address plus four plus the selected table entry.

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6141 | `ROM3/1/59.DAT` | 711152 | unknown |
| 6369 | `ROM/23/58.DAT` | 807408 | unknown |
| 55922 | `ROM/177/53.DAT` | 1194992 | unknown |
| 55942 | `ROM/177/73.DAT` | 1182192 | unknown |
| 55987 | `ROM/177/99.DAT` | 1428976 | unknown |
| 56336 | `ROM/178/114.DAT` | 1095920 | unknown |
| 56429 | `ROM/179/79.DAT` | 968688 | unknown |
| 56488 | `ROM/180/10.DAT` | 969200 | unknown |
| 68826 | `ROM/288/57.DAT` | 1201904 | unknown |
| 85313 | `ROM/375/126.DAT` | 684784 | unknown |
<!-- xidats:generated:end files -->
