# `Misc_B0`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `13` files, ids `6212..85922` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 13 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 13 files use the four-byte prefix and offset-table container also described under [Dialog](Dialog.md). The page groups unclassified files whose catalogue classification began with `0xB0`; that first byte is the low byte of the three-byte payload length, not a separate format identifier. Across the current files the value at offsets `0..2` equals the file length minus four in all 13 files, and byte `3` is `0x10` in all 13.

After the marker-controlled XOR, the files hold a table of little-endian record offsets followed by variable-length records containing localized message text with inline control bytes. English, German, French, and Japanese passages all occur in the set. The client's routines for this container load a localized resource, descramble it, and resolve a signed record index through the offset table; the generated reachability marks none of these ids as loaded, and the selector for individual ids is otherwise unverified. The table lookup at `0x1008A8C0` maps zone numbers and event overrides to resource ids in one language set, but whether it selects these ids is not recorded by the catalogue.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6212 | ROM/22/29.DAT | 766896 | 766892 | 8086 | 8085 | 0 | 0 |
| 6277 | ROM/22/94.DAT | 818612 | 818608 | 10527 | 10526 | 0 | 0 |
| 6288 | ROM2/13/66.DAT | 716212 | 716208 | 7750 | 7749 | 0 | 0 |
| 6299 | ROM2/13/73.DAT | 726960 | 726956 | 7952 | 7951 | 0 | 0 |
| 6344 | ROM/23/33.DAT | 685492 | 685488 | 7250 | 7249 | 0 | 0 |
| 7039 | ROM/337/68.DAT | 58292 | 58288 | 551 | 550 | 0 | 0 |
| 55965 | ROM/166/126.DAT | 1537972 | 1537968 | 12549 | 12548 | 0 | 0 |
| 56030 | ROM/167/47.DAT | 1194164 | 1194160 | 7818 | 7817 | 0 | 0 |
| 56041 | ROM/177/116.DAT | 1363892 | 1363888 | 10707 | 10706 | 0 | 0 |
| 56381 | ROM/179/31.DAT | 1117108 | 1117104 | 9153 | 9152 | 0 | 0 |
| 56398 | ROM/179/48.DAT | 1219508 | 1219504 | 11180 | 11179 | 0 | 0 |
| 85905 | ROM9/6/11.DAT | 1254068 | 1254064 | 7873 | 7872 | 0 | 0 |
| 85922 | ROM/362/23.DAT | 1149364 | 1149360 | 7274 | 7273 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct MiscB0FileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 in the stored files
};
#pragma pack(pop)
// Variable tail at +0x04, after decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

There is no fixed-size record struct. Let `B` be the file address plus `4`, and let `firstOffset` be the decoded little-endian word at `B`. The offset table occupies `firstOffset` bytes and has `firstOffset / 4` entries. Entry zero is both the first record's offset and the table byte length. Every table entry is relative to `B`, not to the file address or to the end of the table. Record `i` begins at `B + recordStartOffsets[i]`; the next offset bounds its stored byte span. The final span ends at the file length. The generated census covers the fixed prefix; the variable table and record spans are checked by the parser below.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, interpreted little-endian, give the number of bytes after the four-byte prefix. This value equals the file length minus four in all 13 files. The listed readers never interpret these bytes as a count: `0x1008A8C0` obtains the length from the file manager, `0x1008A980` tests only byte `3`, `0x10096340` reads the first offset-table word at offset `4`, and `0x10096310` reads a selected offset-table entry; `0x100AE3C0` copies the complete completed buffer without reading the prefix bytes individually. The census below lists the stored values.

### descrambleMarker

The byte at offset `3` is `0x10` in all 13 files. `0x1008A980` reads this byte; when it is nonzero and equals `0x10`, the function XORs every byte from offset `4` through the supplied file length with `0x80`, calls `0x1008A9C0`, and writes zero back to offset `3`. Other marker values leave the buffer unchanged. `0x1008A9C0` returns without accessing the buffer. This is reversible byte obfuscation; it does not compress the data.

### recordStartOffsets

A variable-length array of little-endian 32-bit byte offsets in the decoded tail, starting at offset `4`. The first entry gives the byte length of the table, so the entry count is that value divided by four. `0x10096340` reads the first entry and returns `(firstOffset - 4) >> 2`, the greatest valid record index; a null buffer returns `-1`. `0x10096310` rejects a negative signed 16-bit index or an index greater than that result, reads the requested entry at `buffer + 4 + 4 * index`, and returns `buffer + 4 + entry`; an invalid index returns zero. `0x10096500` passes the current localized message buffer and a requested index to `0x10096310`. Across the 13 files, every first offset is a positive multiple of four, every entry lies inside its file, and every successive entry is strictly greater than its predecessor. Table lengths are 2,204 to 50,196 bytes and the entry counts are 551 to 12,549.

### recordBytes

The byte spans after the decoded offset table hold localized message text and inline control bytes. `0x10096310` returns a pointer into this area; `0x10096500` supplies the current localized message buffer to that accessor; and `0x1008A980` decodes these bytes together with the offset table. `0x1008A8C0` reads the complete resource and hands the buffer to that descrambler, and `0x100AE270` also finishes a newly read event-message buffer through it. The client hands the record pointer to the requesting text path, whose interpretation of the control bytes is outside this container. Use successive offsets to separate stored records; zero bytes can occur inside a span. Across the 13 files there are 108,670 records with spans of 2 to 1,479 bytes.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`13` of `13` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscB0FileHeader` | once at file offset 0 | 13 | 13 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (13 values) | `AC170B` ×1, `ACB30B` ×1, `B00B11` ×1, `B02213` ×1, `B03812` ×1, `B0750A` ×1, `B07717` ×1, `B07D0C` ×1, `B08911` ×1, `B09B12` ×1, `B0CF14` ×1, `B0E300` ×1, `B0ED0A` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `MiscB0FileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscB0FileHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Keep the four-byte prefix unchanged. When byte `3` is `0x10`, XOR every remaining byte with `0x80` and clear that marker in memory, matching `0x1008A980`. Read `firstOffset` from decoded offset `4`, then read exactly `firstOffset / 4` little-endian offset entries. For each entry, add `4` to obtain the absolute file position. Use the next position as the end, or the file length for the final span.

This C# program parses a real file such as `ROM/22/94.DAT`. It checks the complete table before exposing records, and returns each record as a byte span without assigning meaning to its contents:

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadMiscB0Records(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("payload byte count does not match file");

    if (bytes[3] == 0x10)
    {
        for (int offset = 4; offset < bytes.Length; ++offset)
            bytes[offset] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var starts = new int[count + 1];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= payloadBytes)
            throw new InvalidDataException("record offset outside record area");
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

Console.WriteLine(ReadMiscB0Records(args[0]).Count);
```

For `ROM/22/94.DAT` the file is `818,612` bytes, the prefix declares `818,608` payload bytes, and the decoded first offset is `42,108`. There are `10,527` offsets; the first record starts at absolute file offset `42,112`. The same code was exercised over all 13 files, returning `108,670` records with record spans of `2` to `1,479` bytes and no size or ordering failure.

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x1008A980`
- `0x1008A9C0`
- `0x10096340`
- `0x10096310`
- `0x10096500`
- `0x100AE2D0`
- `0x100AE3C0`
- `0x100AE270`
- `0x1025CC20`
- `0x1025CC90`
<!-- xidats:generated:end readers -->

- `0x1008A8C0` maps an event override in the range 1000 to 1299 or a zone number to a localized resource id, reads the complete file, passes it to the descrambler at `0x1008A980`, and stores the selected id.
- `0x1008A980` checks the marker at offset 3, XORs the bytes after the prefix with `0x80` when it is `0x10`, calls `0x1008A9C0`, and clears the marker.
- `0x1008A9C0` returns without accessing the buffer.
- `0x10096340` derives the greatest valid record index from the first decoded offset; a null buffer returns `-1`.
- `0x10096310` checks a signed 16-bit record index and resolves it through the decoded offset table.
- `0x10096500` supplies the current localized message buffer and a requested index to `0x10096310`.
- `0x100AE2D0` maps an event-message number to a localized resource id and either reuses the current buffer or queues a file read.
- `0x100AE3C0` copies a completed event-message file into an allocated buffer, writes a terminator byte, and sets the completion status.
- `0x100AE270` requests an event-message file and waits for completion; it descrambles a newly read buffer through `0x1008A980`.
- `0x1025CC20` selects the active language's resource-id table.
- `0x1025CC90` reads the requested resource-id entry from that table.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6212 | `ROM/22/29.DAT` | 766900 | unknown |
| 6277 | `ROM/22/94.DAT` | 818612 | unknown |
| 6288 | `ROM2/13/66.DAT` | 716212 | unknown |
| 6299 | `ROM2/13/73.DAT` | 726964 | unknown |
| 6344 | `ROM/23/33.DAT` | 685492 | unknown |
| 7039 | `ROM/337/68.DAT` | 58292 | unknown |
| 55965 | `ROM/166/126.DAT` | 1537972 | unknown |
| 56030 | `ROM/167/47.DAT` | 1194164 | unknown |
| 56041 | `ROM/177/116.DAT` | 1363892 | unknown |
| 56381 | `ROM/179/31.DAT` | 1117108 | unknown |
| 56398 | `ROM/179/48.DAT` | 1219508 | unknown |
| 85905 | `ROM9/6/11.DAT` | 1254068 | unknown |
| 85922 | `ROM/362/23.DAT` | 1149364 | unknown |
<!-- xidats:generated:end files -->
