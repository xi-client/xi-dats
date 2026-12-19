# `Misc_3C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `9` files, ids `6331..56463` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 9 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These nine files share the offset-table container that the [Dialog](Dialog.md) page describes. The page key is byte 0: it is `0x3C` in all nine files, and it is also the low byte of a stored 24-bit length. In every file the little-endian value formed by bytes `0..2` equals the file length minus four, and byte `3` is `0x10`.

The body is an offset table followed by record bytes. The descrambler at `0x1008A980` checks byte `3`: when it is `0x10`, it XORs every byte from offset `4` to the end of the buffer with `0x80` and clears the marker. The routine at `0x10096340` computes the greatest record index from the first table entry, and `0x10096310` converts a signed 16-bit record index into the address of that record.

The records contain localized text with embedded control bytes, including Japanese, German and French text. The listed readers return a pointer to a record without decoding its contents. No observed load path ties these nine ids to the container routines, so which zone or event requests them, the meaning of the records and the load timing are unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6331 | ROM2/13/87.DAT | 715072 | 715068 | 7741 | 7740 | 0 | 0 |
| 55893 | ROM/177/24.DAT | 1156416 | 1156412 | 7339 | 7338 | 0 | 0 |
| 55907 | ROM/177/38.DAT | 1155392 | 1155388 | 7344 | 7343 | 0 | 0 |
| 55925 | ROM/177/56.DAT | 1169728 | 1169724 | 7582 | 7581 | 0 | 0 |
| 55997 | ROM/167/21.DAT | 1259840 | 1259836 | 8077 | 8076 | 0 | 0 |
| 56024 | ROM/177/109.DAT | 1424960 | 1424956 | 11548 | 11547 | 0 | 0 |
| 56040 | ROM/167/53.DAT | 1327680 | 1327676 | 8898 | 8897 | 0 | 0 |
| 56371 | ROM/179/21.DAT | 942144 | 942140 | 7392 | 7391 | 0 | 0 |
| 56463 | ROM/179/113.DAT | 1217344 | 1217340 | 11403 | 11402 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

The fixed prefix is four bytes. A variable-length table of little-endian record-start offsets follows at offset `4`, then the concatenated record bytes. The first table entry is the table's byte length. All offsets are relative to file offset `4`. The table is variable-length, so the generated census describes only the fixed prefix and the parsing section describes the tail.

```cpp
struct Misc3CFilePrefix {
    uint8_t storedLengthLow;
    uint8_t storedLengthMiddle;
    uint8_t storedLengthHigh;
    uint8_t descrambleMarker;
    // Variable tail: uint32_t recordStartOffsets[storedLength / 4];
    // Followed by the concatenated record bytes.
};
```

## Fields

### storedLengthLow

Byte `0` of the prefix and the low byte of the stored 24-bit length. Together with the other two length bytes it gives the file length minus four in all nine files. Its value is `0x3C` in all nine files, which is the page key. No listed reader reads this byte; the client never reads it in the listed readers, and any other access is unverified.

### storedLengthMiddle

Byte `1` of the prefix and the middle byte of the stored 24-bit length. Combined with bytes `0` and `2` it gives the file length minus four in all nine files. The census reports 9 distinct values, one per file: `57 (0x39)`, `66 (0x42)`, `96 (0x60)`, `147 (0x93)`, `161 (0xA1)`, `165 (0xA5)`, `190 (0xBE)`, `217 (0xD9)` and `233 (0xE9)`. No listed reader reads this byte; the client never reads it in the listed readers, and any other access is unverified.

### storedLengthHigh

Byte `2` of the prefix and the high byte of the stored 24-bit length. Combined with bytes `0` and `1` it gives the file length minus four in all nine files. The census reports 7 distinct values: `10 (0xA)` once, `14 (0xE)` once, `17 (0x11)` 3 times, `18 (0x12)` once, `19 (0x13)` once, `20 (0x14)` once and `21 (0x15)` once. No listed reader reads this byte; the client never reads it in the listed readers, and any other access is unverified.

### descrambleMarker

Byte `3` of the prefix. It is `0x10` in all nine files. `0x1008A980` reads this byte and branches on it: when it equals `0x10`, the routine XORs every byte from offset `4` to the received buffer length with `0x80` and sets this byte to zero. When the byte is zero or any other value, the routine returns without changing the buffer. All nine files take the descramble path.

### recordStartOffsets

After descrambling, the `uint32_t` at file offset `4` is the first table entry and the byte length of the whole table. The table holds `storedLength / 4` little-endian entries; entry `i` is the start of record `i` relative to file offset `4`, so record `i` begins at `4 + recordStartOffsets[i]`. Entry `0` equals the table length, so record `0` begins immediately after the table. In all nine files the table length is a multiple of four, the first entry equals the table length, every entry lies within the file, and the entries increase strictly. Across the nine files the tables hold 7,339 to 11,548 entries each, 77,324 entries in total. Before descrambling, the upper two bytes of every entry are `0x80 0x80`, so the table appears as four-byte values whose upper `80 80` halves repeat.

### recordBytes

The concatenated bytes after the offset table. Record `i` begins at `file + 4 + recordStartOffsets[i]`; record `i + 1` begins at the next entry, and the last record runs to the end of the file. `0x10096310` returns a pointer to the selected record's bytes without decoding them. The text encoding, the control bytes inside each record and the record meanings are unverified. The generated census covers only the fixed prefix; it does not classify these variable-length bytes as scalar fields.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`9` of `9` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc3CFilePrefix` | once at file offset 0 | 9 | 9 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `storedLengthLow` | `uint8_t` | +0x00 | constant | `60 (0x3C)` |
| `storedLengthMiddle` | `uint8_t` | +0x01 | small set (9 values) | `57 (0x39)` ×1, `66 (0x42)` ×1, `96 (0x60)` ×1, `147 (0x93)` ×1, `161 (0xA1)` ×1, `165 (0xA5)` ×1, `190 (0xBE)` ×1, `217 (0xD9)` ×1, `233 (0xE9)` ×1 |
| `storedLengthHigh` | `uint8_t` | +0x02 | small set (7 values) | `10 (0xA)` ×1, `14 (0xE)` ×1, `17 (0x11)` ×3, `18 (0x12)` ×1, `19 (0x13)` ×1, `20 (0x14)` ×1, `21 (0x15)` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `storedLengthLow` | `Misc3CFilePrefix` | offset 0: not matched (every plain register read would match) |
| `storedLengthMiddle` | `Misc3CFilePrefix` | none |
| `storedLengthHigh` | `Misc3CFilePrefix` | none |
| `descrambleMarker` | `Misc3CFilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x10096310`, `0x10096340`, `0x10096410`, `0x100AE2D0`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All fixed-width values are little-endian. The first four bytes are not descrambled. If byte `3` is `0x10`, XOR every byte from offset `4` through the end of the buffer with `0x80`, matching `0x1008A980`; then treat byte `3` as cleared. A zero pointer to `0x10096340` returns `-1`; otherwise `0x10096340` returns `(firstEntry - 4) / 4`, the greatest valid record index. The first table entry is at byte `4` and is also the table's byte length. There are `firstEntry / 4` entries and therefore that many records. `0x10096310` takes a signed 16-bit record index; a negative index or one greater than the greatest valid index returns zero, otherwise it returns `file + 4 + recordStartOffsets[index]`. The final record runs from its start to the end of the file.

This C# sample parses records from `ROM2/13/87.DAT` after reading it from the game data directory:

```csharp
using System.Buffers.Binary;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> ReadMisc3CRecords(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 4 || bytes[0] != 0x3C)
        throw new InvalidDataException("not a Misc_3C file");
    var storedLength = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (storedLength != bytes.Length - 4)
        throw new InvalidDataException("stored length does not match the file");

    if (bytes[3] == 0x10)
    {
        for (var at = 4; at < bytes.Length; at++)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }

    var firstEntry = ReadU32(bytes, 4);
    if (firstEntry == 0 || firstEntry % 4 != 0 || firstEntry > bytes.Length - 4)
        throw new InvalidDataException("invalid table length");
    var recordCount = checked((int)(firstEntry / 4));
    var records = new List<ReadOnlyMemory<byte>>(recordCount);
    for (var index = 0; index < recordCount; index++)
    {
        var start = checked(4 + (int)ReadU32(bytes, 4 + index * 4));
        var end = index == recordCount - 1
            ? bytes.Length
            : checked(4 + (int)ReadU32(bytes, 4 + (index + 1) * 4));
        if (start < 0 || end < start || end > bytes.Length)
            throw new InvalidDataException("record offset out of range");
        records.Add(bytes.AsMemory(start, end - start));
    }
    return records;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x1008A980`
- `0x10096310`
- `0x10096340`
- `0x10096410`
- `0x100AE2D0`
<!-- xidats:generated:end readers -->

- `0x1008A8C0` maps a zone/event pair to a localized resource id, reads that resource, and passes its buffer and length to `0x1008A980`.
- `0x1008A980` applies the marker-controlled XOR to bytes after the four-byte prefix and clears the marker.
- `0x10096310` bounds-checks a signed 16-bit record index and returns the corresponding record pointer.
- `0x10096340` derives the greatest valid record index from the first table entry.
- `0x10096410` supplies the current localized event-message buffer to the record lookup.
- `0x100AE2D0` maps an event-message file number to a localized resource id and either reuses the current buffer or queues the resource read.

No observed load path ties these nine ids to these routines; they document the container operations and the page does not claim the client calls them for these files.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6331 | `ROM2/13/87.DAT` | 715072 | unknown |
| 55893 | `ROM/177/24.DAT` | 1156416 | unknown |
| 55907 | `ROM/177/38.DAT` | 1155392 | unknown |
| 55925 | `ROM/177/56.DAT` | 1169728 | unknown |
| 55997 | `ROM/167/21.DAT` | 1259840 | unknown |
| 56024 | `ROM/177/109.DAT` | 1424960 | unknown |
| 56040 | `ROM/167/53.DAT` | 1327680 | unknown |
| 56371 | `ROM/179/21.DAT` | 942144 | unknown |
| 56463 | `ROM/179/113.DAT` | 1217344 | unknown |
<!-- xidats:generated:end files -->
