# `Misc_8C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `10` files, ids `6165..86212` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 10 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 16 files are localized message-like resources that use the same offset-table container as several other localized text groups. The page name comes from the first byte of each file: it is the low byte of the stored 24-bit count of bytes after the four-byte prefix, not a separate format identifier. Every file has a four-byte prefix holding that count and a marker byte of `0x10`.

When the marker is `0x10`, `0x1008A980` XORs every byte from offset 4 through index `length - 1` of the supplied file length with `0x80`, calls the no-operation routine `0x1008A9C0`, and clears the marker in memory. The decoded tail then starts with a table of little-endian 32-bit offsets measured from file offset 4. The first table entry is both the table's byte length and the offset of the first record; `0x10096340` derives the greatest valid index from it, and `0x10096310` returns the address selected by a signed 16-bit index.

Eight file ids are reached by the Japanese zone-dialog resource lookup. For a zone number below 256, resource-table entry `0x6B` (6120) plus the zone number selects the file; for a zone number of 256 or more, entry `0x6E` (85291) plus the zone number minus 256 selects it. The lookup records zone numbers 6, 45, 213, 222, 273, 294, 296 and 297, giving ids 6126, 6165, 6333, 6342, 85308, 85329, 85331 and 85332. `0x1008A8C0` receives a zone number and an event-message override: an override in 1000 through 1299 uses resource-table entry `0x6D` (68211) plus the override minus 1000; otherwise it applies the zone rule. It resolves the id through `0x1025CC90` (which selects the current language's table with `0x1025CC20`), queries the file size, allocates a buffer, reads the complete DAT file, and passes the buffer and size to `0x1008A980`. The other eight file ids have no documented selector and no observed load; the meaning of the record bytes and the consumer of those eight files remain unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6126 | ROM3/1/44.DAT | 711056 | 711052 | 7699 | 7698 | 0 | 0 |
| 6165 | ROM/21/110.DAT | 755344 | 755340 | 8197 | 8196 | 0 | 0 |
| 6333 | ROM2/13/89.DAT | 824464 | 824460 | 10583 | 10582 | 0 | 0 |
| 6342 | ROM/23/31.DAT | 747920 | 747916 | 8417 | 8416 | 0 | 0 |
| 7030 | ROM/27/75.DAT | 16784 | 16780 | 326 | 325 | 0 | 0 |
| 56048 | ROM/167/55.DAT | 1147536 | 1147532 | 7225 | 7224 | 0 | 0 |
| 56305 | ROM/178/83.DAT | 940944 | 940940 | 7321 | 7320 | 0 | 0 |
| 56351 | ROM/179/1.DAT | 962448 | 962444 | 7620 | 7619 | 0 | 0 |
| 56355 | ROM/179/5.DAT | 1258640 | 1258636 | 10292 | 10291 | 0 | 0 |
| 56461 | ROM/179/111.DAT | 1171856 | 1171852 | 10707 | 10706 | 0 | 0 |
| 85308 | ROM9/5/94.DAT | 757392 | 757388 | 7855 | 7854 | 0 | 0 |
| 85329 | ROM/354/112.DAT | 684944 | 684940 | 7242 | 7241 | 0 | 0 |
| 85331 | ROM/355/35.DAT | 684944 | 684940 | 7242 | 7241 | 0 | 0 |
| 85332 | ROM/355/50.DAT | 684944 | 684940 | 7242 | 7241 | 0 | 0 |
| 86211 | ROM9/6/41.DAT | 1013904 | 1013900 | 7641 | 7640 | 0 | 0 |
| 86212 | ROM9/6/42.DAT | 1013904 | 1013900 | 7641 | 7640 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |
|---|---|

```cpp
struct Misc8CHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian stored byte count (file length minus four)
    uint8_t descrambleMarker;     // +0x03: 0x10 on disk, cleared in memory after decode
};
// Decoded tail at +0x04:
// uint32_t recordStartOffsets[firstOffset / 4]; // entry 0 is also firstOffset (table byte length)
// uint8_t recordBytes[];                        // each record starts at file + 4 + recordStartOffsets[i]
```

This declares only the shared four-byte prefix. The variable offset table and record bytes follow it; they are described in the field sections below.

## Fields

### payloadByteCountLe

The three bytes at offsets `0` through `2`, interpreted as an unsigned little-endian 24-bit value, give the number of bytes after the four-byte prefix. The equality `payloadByteCountLe = fileLength - 4` holds in all 16 files. The census records 13 distinct three-byte patterns: `8C730A` occurs in three files, `8C780F` occurs in two files, and each of the other 11 patterns occurs in one file. The `0x8C` first byte that names this group is therefore only the low byte of the stored count.

The listed readers do not interpret these three bytes: `0x1008A8C0` obtains the file size from the file service and passes the loaded buffer and supplied size to `0x1008A980`; `0x1008A980` reads only byte 3; `0x10096340` and `0x10096310` read from offset 4 onward. The client never reads this field in the listed readers; use by another path is unverified.

### descrambleMarker

Byte 3 is `0x10` in all 16 files. `0x1008A980` reads this byte at offset 3. When it is nonzero and equals `0x10`, the routine XORs every byte from offset 4 through index `length - 1` of the supplied length with `0x80`, calls `0x1008A9C0`, and writes zero back to byte 3. If the byte is zero or any other value, the routine returns without changing the buffer. The removal of `0x80` from every following byte is a reversible byte transform, not compression, and the cleared marker exists only in memory.

### recordStartOffsets

After decoding, the tail begins at file offset 4 with a variable-length table of little-endian 32-bit offsets measured from file offset 4. `0x10096340` returns `-1` for a null buffer; otherwise it reads the first entry at offset 4 and returns `(firstEntry - 4) >> 2`, the greatest index accepted by `0x10096310`. `0x10096310` takes a signed 16-bit index, rejects a negative index or one greater than that result, reads the entry at `4 + 4 * index`, and returns the address `file + 4 + entry` (or null when rejected). It returns only a starting address, never a length.

All 16 files decode to a complete table: 123,250 entries in total, 326 through 10,707 entries per file. The first entry (also the table byte length) ranges from 1,304 through 42,828 bytes, and every table offset ranges from 1,304 through 1,258,534. In every one of these 16 files every entry is at least the table length, lies inside the file, and is strictly greater than the previous entry. That increasing order is a measured property of these files, not a check performed by `0x10096310`.

### recordBytes

The bytes between successive table entries hold the record data. Record `i` starts at file offset `4 + recordStartOffsets[i]`; the next entry bounds it, or the file length for the last record, so no separate record length is stored. In all 16 files the first record starts at `4 + firstOffset` (1,308 in `ROM/27/75.DAT`, the smallest file) and the last record ends at the file's end.

`0x10096310` only returns the selected record's starting address; none of the listed readers reads a record body, computes its length, or interprets its bytes. Zeros can occur inside a record span, so splitting the tail on zero bytes would lose part of a record. The payload meaning and the consumer of the eight file ids with no documented selector remain unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`16` of `16` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc8CHeader` | once at file offset 0 | 16 | 16 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (13 values) | `8C3413` ×1, `8C4100` ×1, `8C5B0E` ×1, `8C690B` ×1, `8C730A` ×3, `8C780F` ×2, `8C8211` ×1, `8C860B` ×1, `8C8E0B` ×1, `8C940C` ×1, `8CAF0E` ×1, `8CD90A` ×1, `8CE111` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc8CHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc8CHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x1025CC20`, `0x1025CC90`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The first four bytes are left as stored for the prefix check. For all 16 files byte 3 is `0x10`; XOR every byte from offset 4 through the end of the file with `0x80` and clear byte 3. Read the decoded little-endian `uint32_t` at offset 4 as `firstOffset`. The table occupies `firstOffset` bytes and has `firstOffset / 4` entries; entry `i` is at offset `4 + 4 * i`. Record `i` begins at file offset `4 + entry[i]` and ends at the next record's start, or at the file end for the last record.

The listed lookup routine does not require the entries to be sorted, but they are strictly increasing in all 16 files, and the sample below checks that. It parses a real file and returns the decoded record spans without assigning a meaning to their bytes.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadMisc8C(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first table entry");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("prefix count does not match file length");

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
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= payloadBytes)
            throw new InvalidDataException("record offset outside payload");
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

Console.WriteLine(ReadMisc8C(args[0]).Count);
```

For `ROM/27/75.DAT` the file is 16,784 bytes, the prefix count is 16,780, the decoded table is 1,304 bytes (326 entries), and record 0 starts at absolute file offset 1,308. Applied to all 16 files, these checks return 123,250 records with no prefix, table or ordering failures.

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x1008A980`
- `0x1008A9C0`
- `0x10096340`
- `0x10096310`
- `0x1025CC20`
- `0x1025CC90`
<!-- xidats:generated:end readers -->

- `0x1008A8C0` maps a zone number or event-message override to a localized resource id through `0x1025CC90`, queries the file size, allocates a buffer, reads the complete DAT file, passes the buffer and size to `0x1008A980`, and returns the buffer.
- `0x1008A980` reads byte 3 and, when it is `0x10`, XORs the bytes from offset 4 through index `length - 1` with `0x80`, calls `0x1008A9C0`, and clears byte 3 in memory.
- `0x1008A9C0` returns to its caller without accessing the decoded buffer.
- `0x10096340` returns `-1` for a null buffer and otherwise `(firstEntry - 4) >> 2`, the greatest valid table index.
- `0x10096310` rejects a negative or out-of-range signed 16-bit index and otherwise returns the address selected by the offset table without reading the record body.
- `0x1025CC20` selects the localized resource-id table used by `0x1025CC90`.
- `0x1025CC90` returns the resource id for a resource-table selector; `0x1008A8C0` calls it for the zone and override bases.

The two table accessors `0x10096340` and `0x10096310` operate on any decoded offset-table buffer. No listed routine was tied to the eight file ids whose selector is unknown, and the meaning of the record bytes remains unverified.

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 6126 | `ROM3/1/44.DAT` | 711056 | mapped |
| 6165 | `ROM/21/110.DAT` | 755344 | mapped |
| 6333 | `ROM2/13/89.DAT` | 824464 | mapped |
| 6342 | `ROM/23/31.DAT` | 747920 | mapped |
| 7030 | `ROM/27/75.DAT` | 16784 | unknown |
| 56048 | `ROM/167/55.DAT` | 1147536 | unknown |
| 56305 | `ROM/178/83.DAT` | 940944 | unknown |
| 56351 | `ROM/179/1.DAT` | 962448 | unknown |
| 56355 | `ROM/179/5.DAT` | 1258640 | unknown |
| 56461 | `ROM/179/111.DAT` | 1171856 | unknown |
| 85308 | `ROM9/5/94.DAT` | 757392 | mapped |
| 85329 | `ROM/354/112.DAT` | 684944 | mapped |
| 85331 | `ROM/355/35.DAT` | 684944 | mapped |
| 85332 | `ROM/355/50.DAT` | 684944 | mapped |
| 86211 | `ROM9/6/41.DAT` | 1013904 | unknown |
| 86212 | `ROM9/6/42.DAT` | 1013904 | unknown |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6165 | `ROM/21/110.DAT` | 755344 | unknown |
| 6291 | `ROM/22/108.DAT` | 801424 | unknown |
| 7030 | `ROM/27/75.DAT` | 16784 | unknown |
| 56048 | `ROM/167/55.DAT` | 1147536 | unknown |
| 56305 | `ROM/178/83.DAT` | 940944 | unknown |
| 56351 | `ROM/179/1.DAT` | 962448 | unknown |
| 56355 | `ROM/179/5.DAT` | 1258640 | unknown |
| 56461 | `ROM/179/111.DAT` | 1171856 | unknown |
| 86211 | `ROM9/6/41.DAT` | 1013904 | unknown |
| 86212 | `ROM9/6/42.DAT` | 1013904 | unknown |
<!-- xidats:generated:end files -->
