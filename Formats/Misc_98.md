# `Misc_98`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `10` files, ids `6135..85908` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 10 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These ten files belong to the offset-table container also documented under [Dialog](Dialog.md) and [Misc_9C](Misc_9C.md). The catalogue's unclassified grouping places them on this page under the first byte `0x98`, but that byte is the low byte of the 24-bit little-endian payload byte count, not a format identifier: in the current files eight prefixes begin with `0x98` and two begin with `0x94` (`ROM2/13/86.DAT` and `ROM/238/87.DAT`), because their payload lengths end in `...94`. All ten files share the four-byte prefix shape and an XOR-descrambled variable-length tail.

The tail is a little-endian offset table followed by record bytes holding localized event-message text. During zone entry, `0x10094280` calls `0x1008A8C0` with the zone number and zone sub-number; `0x1008A8C0` maps them through the localized resource-id table selected by `0x1025CC90` and `0x1025CC20`, reads the selected DAT file, descrambles the buffer with `0x1008A980`, and caches it. Event-message file numbers are mapped by the same resource table in `0x100AE2D0`; when the mapped id differs from the cached resource it queues a read completed by `0x100AE3C0`, and `0x100AE270` descrambles the completed buffer through `0x1008A980`. The client resolves a record from the cached buffer through `0x10096500`, which calls `0x10096310` using the count from `0x10096340`.

The formulas in `0x1008A8C0` and `0x100AE2D0` can reach some of these ids. For language mode 0, the resource table's entry 107 (`0x6B`) is `6120`, so files `6135`, `6268`, and `6329` equal `6120 + 15`, `6120 + 148`, and `6120 + 209` when the second argument is outside `1000..1299`. Entry 109 (`0x6D`) is `68211`; file `68219` equals `68211 + 8`, reached when the second argument is `1008` or when event-message file number `2008` is requested. For language mode 2, entry 108 (`0x6C`) is `68811`, so event-message file number `1008` maps to `68819`; entry 109 (`0x6D`) is `85891`, so second argument `1017` or event-message file number `2017` maps to `85908`. These are selection formulas, not observations that those requests occurred; the calls and language states that select the remaining four files (`7024`, `55870`, `56028`, and `56303`) remain **unverified**. The binary layout and decoding below were verified against every file regardless of load coverage.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6135 | ROM/21/80.DAT | 751772 | 751768 | 8154 | 8153 | 0 | 0 |
| 6268 | ROM/22/85.DAT | 705692 | 705688 | 7588 | 7587 | 0 | 0 |
| 6329 | ROM2/13/86.DAT | 715416 | 715412 | 7746 | 7745 | 0 | 0 |
| 7024 | ROM/27/69.DAT | 6300 | 6296 | 198 | 197 | 0 | 0 |
| 55870 | ROM/177/1.DAT | 1218204 | 1218200 | 8194 | 8193 | 0 | 0 |
| 56028 | ROM/177/111.DAT | 1191836 | 1191832 | 7773 | 7772 | 0 | 0 |
| 56303 | ROM/178/81.DAT | 940956 | 940952 | 7321 | 7320 | 0 | 0 |
| 68219 | ROM/238/87.DAT | 692376 | 692372 | 7318 | 7317 | 0 | 0 |
| 68819 | ROM/238/89.DAT | 1155740 | 1155736 | 7263 | 7262 | 0 | 0 |
| 85908 | ROM9/6/14.DAT | 1246876 | 1246872 | 7783 | 7782 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc98FilePrefix {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;     // +0x03: 0x10 on disk, cleared after XOR
};
#pragma pack(pop)
// Variable tail at +0x04, after XOR decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

The fixed prefix is four bytes. It is followed by a variable-length table of little-endian record-start offsets and then the concatenated record bytes. Offset entries are relative to the address at byte `4`. The first entry gives the byte length of the offset table; the reader derives the greatest record index from it. The table is variable-length, so the generated census below describes the fixed prefix and the parser below describes the tail.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, interpreted little-endian, equal the number of bytes following the four-byte prefix. The equality `payloadByteCountLe = fileBytes - 4` holds in all 10 files. The census classifies the three-byte values as a small set of 10 distinct patterns; eight begin with `0x98` and two (`94EA0A` and `94900A`) begin with `0x94`. The leading byte reflects the payload length modulo 256, not a file type.

The client never reads these three bytes in the listed readers. `0x1008A8C0` obtains the byte count from the file manager's size query (`0x101C61B0`) and passes it to `0x1008A980`; `0x1008A980` uses the supplied byte length and reads only prefix byte 3. `0x10096340` and `0x10096310` read the first offset at `+4`, `0x10096500` passes the buffer to `0x10096310`, and `0x100AE3C0` copies the completed read using the length supplied by the read callback without interpreting these prefix bytes. The parser uses the length relation as a consistency check.

### descrambleMarker

The byte at offset `3` is 16 in all 10 files (`0x10`). `0x1008A980` reads this byte at `0x1008A985`. When the value is `0x10`, it XORs every byte from offset `4` up to but not including the supplied file length with `0x80`, then calls `0x1008A9C0`, which changes nothing, and writes zero back to offset `3`. Any other value leaves the buffer unchanged. The operation is reversible byte obfuscation; it does not compress or reorder the data.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`10` of `10` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc98FilePrefix` | once at file offset 0 | 10 | 10 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (10 values) | `94900A` ×1, `94EA0A` ×1, `980613` ×1, `981800` ×1, `982F12` ×1, `985B0E` ×1, `98780B` ×1, `989612` ×1, `98A211` ×1, `98C40A` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc98FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc98FilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix unchanged. If byte `3` is `0x10`, XOR every remaining byte from offset `4` to the end of the file with `0x80` and clear the marker in memory, matching `0x1008A980`. Read `firstOffset` as a little-endian 32-bit value at offset `4`. It is the byte length of the offset table; the table has `firstOffset / 4` entries. Each entry is relative to the address at offset `4` (the 4-byte prefix plus the entry gives the absolute record start). For entry `i`, the record runs from `4 + entry(i)` to `4 + entry(i + 1)`, and the last record runs to the end of the file. Record `0` begins after the table at offset `4 + firstOffset`.

This C# program parses a real file such as `ROM/21/80.DAT`. It checks the payload-length prefix, decodes the marker and tail, validates the complete offset table, and returns the record byte spans. The spans remain owned by the decoded byte array through `ReadOnlyMemory<byte>`.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadMisc98(string path)
{
    var bytes = File.ReadAllBytes(path);
    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (bytes.Length < 8 || payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("invalid prefix or payload byte count");

    if (bytes[3] == 0x10)
    {
        for (int offset = 4; offset < bytes.Length; ++offset)
            bytes[offset] ^= 0x80;
        bytes[3] = 0;
    }

    uint firstOffset = ReadU32(bytes, 4);
    if (firstOffset < 4 || (firstOffset & 3) != 0 || firstOffset >= bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    int entryCount = checked((int)(firstOffset / 4));
    var starts = new int[entryCount];
    for (int index = 0; index < entryCount; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < firstOffset || relative >= bytes.Length - 4)
            throw new InvalidDataException("record offset outside record area");
        starts[index] = checked(4 + (int)relative);
        if (index > 0 && starts[index] <= starts[index - 1])
            throw new InvalidDataException("record offsets are not increasing");
    }

    var records = new List<ReadOnlyMemory<byte>>(entryCount);
    for (int index = 0; index < entryCount; ++index)
    {
        int end = index + 1 < entryCount ? starts[index + 1] : bytes.Length;
        records.Add(bytes.AsMemory(starts[index], end - starts[index]));
    }
    return records;
}

Console.WriteLine(ReadMisc98(args[0]).Count);
```

For `ROM/21/80.DAT`, the file is `751,772` bytes, the prefix's payload count is `751,768`, and the decoded first offset is `32,616`. The table has `8,154` entries; the first record starts at absolute file offset `32,620`. The same parse was exercised over all 10 files, yielding `69,338` records with every offset increasing and inside its file.

## Readers

- `0x1008A8C0` maps the zone or localized file numbers through the localized resource table, reads the selected DAT into a buffer with 1500 extra bytes, descrambles it with `0x1008A980`, and records the cached resource id.
- `0x1008A980` reads the marker at offset `3`; for `0x10` it XORs bytes from offset `4` to the supplied length with `0x80`, calls `0x1008A9C0`, clears the marker, and returns the final offset.
- `0x1008A9C0` returns without reading or changing the buffer.
- `0x10096340` returns `(firstRecordOffset - 4) >> 2` for a non-null header and `-1` for a null header.
- `0x10096310` rejects negative indices and indices above the returned count, then returns the buffer address plus the selected offset entry.
- `0x10096500` passes the current localized event-message buffer to `0x10096310` for the requested signed 16-bit index.
- `0x100AE2D0` maps an event-message file number to a localized resource id, reuses the cached buffer when the id matches, or retrieves the size and queues a read.
- `0x100AE3C0` copies a completed event-message read into a buffer allocated with 1500 extra bytes, sets the status byte, and stores the new buffer.
- `0x100AE270` waits for the event-message read and calls `0x1008A980` when the status reports a newly read buffer.
- `0x1025CC20` selects the resource-id table for language modes 0 through 3, with the flag-controlled English fallback for modes 2 and 3.
- `0x1025CC90` applies that language selection and returns the table entry at the requested resource index.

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

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6135 | `ROM/21/80.DAT` | 751772 | unknown |
| 6268 | `ROM/22/85.DAT` | 705692 | unknown |
| 6329 | `ROM2/13/86.DAT` | 715420 | unknown |
| 7024 | `ROM/27/69.DAT` | 6300 | unknown |
| 55870 | `ROM/177/1.DAT` | 1218204 | unknown |
| 56028 | `ROM/177/111.DAT` | 1191836 | unknown |
| 56303 | `ROM/178/81.DAT` | 940956 | unknown |
| 68219 | `ROM/238/87.DAT` | 692380 | unknown |
| 68819 | `ROM/238/89.DAT` | 1155740 | unknown |
| 85908 | `ROM9/6/14.DAT` | 1246876 | unknown |
<!-- xidats:generated:end files -->
