# `Misc_34`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `10` files, ids `6209..85904` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 10 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

The ten files on this page use the offset-table container that carries localized event-message text, also described under [Dialog](Dialog.md) and [Misc_30](Misc_30.md). Each file begins with a three-byte payload length equal to the file length minus four and a marker byte of `0x10`, followed by an offset table and record bytes under an XOR transform. The low byte of the length varies (it is `0x30` in two files and `0x34` in eight), so the page name records a length residue, not a format identifier.

The records contain text with embedded control values. No load of these ten file ids was observed, so the subsystem that requests them and their load timing are unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6209 | ROM/22/26.DAT | 842036 | 842032 | 9341 | 9340 | 0 | 0 |
| 6328 | ROM2/13/85.DAT | 894004 | 894000 | 11807 | 11806 | 0 | 0 |
| 55952 | ROM/177/83.DAT | 1856056 | 1856052 | 14667 | 14666 | 0 | 0 |
| 55953 | ROM/177/84.DAT | 1328696 | 1328692 | 9039 | 9038 | 0 | 0 |
| 55994 | ROM/167/19.DAT | 1157176 | 1157172 | 7330 | 7329 | 0 | 0 |
| 56346 | ROM/178/124.DAT | 1035064 | 1035060 | 8686 | 8685 | 0 | 0 |
| 56462 | ROM/179/112.DAT | 1200952 | 1200948 | 11213 | 11212 | 0 | 0 |
| 68226 | ROM/288/47.DAT | 722488 | 722484 | 7547 | 7546 | 0 | 0 |
| 85319 | ROM/303/31.DAT | 776504 | 776500 | 8267 | 8266 | 0 | 0 |
| 85904 | ROM9/6/10.DAT | 1237816 | 1237812 | 7696 | 7695 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc34Prefix {
    uint8_t unreadPrefix[3];  // +0x00: never read by the listed readers
    uint8_t descrambleMarker; // +0x03: 0x10 selects the XOR transform
};
#pragma pack(pop)
// Variable tail at +0x04, after XOR decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian, relative to +0x04
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

## Fields

### unreadPrefix

The three bytes at offsets `0..2`. The listed readers never read them: `0x1008A980` tests only byte `3`, and `0x10096340` and `0x10096310` work from the offset table at offset `4` and later. Read as an unsigned little-endian value, these bytes equal the file length minus four in every file. The generated census below lists the ten distinct three-byte values.

### descrambleMarker

The byte at offset `3`. `0x1008A980` reads it and branches: when it is `0x10`, the reader XORs every byte from offset `4` to one before the supplied buffer length with `0x80`, then clears the marker to zero. A zero marker, or any value other than `0x10`, leaves the buffer unchanged. The census records `0x10` in all ten files.

### recordStartOffsets

The variable table at offset `4` of the decoded tail. Its first entry is the table's byte length, so the entry count is that value divided by four; entries are little-endian 32-bit offsets relative to offset `4`. `0x10096340` reads the first entry and returns `(entry - 4) >> 2`, the greatest valid record index, or `-1` for a null buffer. `0x10096310` takes a signed 16-bit index, rejects a negative index or one greater than that result, and returns the address at offset `4` plus the selected entry. The table length varies by file, so the generated census does not classify its entries as a fixed-size field.

### recordBytes

The bytes after the offset table. Record `i` starts at `4 + recordStartOffsets[i]`; the next entry bounds it, and the last record ends at the file length. The bytes carry text and embedded control values; their character encoding and the control-code meanings are unverified. `0x10096310` returns a pointer to the selected record start but does not inspect its contents.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`10` of `10` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc34Prefix` | once at file offset 0 | 10 | 10 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `unreadPrefix` | `uint8_t[3]` | +0x00 | small set (10 values) | `30A40D` ×1, `30D90C` ×1, `34060B` ×1, `344614` ×1, `34521C` ×1, `345312` ×1, `34A811` ×1, `34CB0F` ×1, `34D90B` ×1, `34E312` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `unreadPrefix` | `Misc34Prefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc34Prefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All table entries are little-endian. The first four bytes are never transformed. If byte `3` is `0x10`, XOR every byte from offset `4` to the end of the file with `0x80` and clear byte `3`, matching December `0x1008A980`. Then read the first 32-bit word at offset `4`: it is the offset-table byte length. There are `firstOffset / 4` table entries, so the greatest valid record index is `(firstOffset - 4) / 4`. Each entry is relative to offset `4`; record `i` starts at `4 + recordStartOffsets[i]`, and the last record ends at the file length.

This C# example parses `ROM/177/83.DAT` from the game data directory:

```csharp
using System.Buffers.Binary;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> ReadOffsetTableRecords(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    var payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("not the offset-table container");

    if (bytes[3] == 0x10)
    {
        for (var at = 4; at < bytes.Length; at++)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported marker");

    var firstOffset = ReadU32(bytes, 4);
    var lastIndex = checked((int)((firstOffset - 4) / 4));
    var records = new List<ReadOnlyMemory<byte>>(lastIndex + 1);
    for (var index = 0; index <= lastIndex; index++)
    {
        var start = checked(4 + (int)ReadU32(bytes, 4 + index * 4));
        var end = index == lastIndex
            ? bytes.Length
            : checked(4 + (int)ReadU32(bytes, 4 + (index + 1) * 4));
        records.Add(bytes.AsMemory(start, end - start));
    }
    return records;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

These routines read a buffer with this layout. Their connection to the ten file ids is unverified because no load of those ids was observed.

- `0x1008A980` reads the marker at offset `3`. For `0x10`, it XORs bytes from offset `4` to one before the supplied length with `0x80`, then clears the marker; any other value returns without a change.
- `0x10096340` returns the greatest record index of an offset table at offset `4`, or `-1` for a null buffer.
- `0x10096310` rejects a negative or out-of-range signed 16-bit index and otherwise returns a pointer to the selected record.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6209 | `ROM/22/26.DAT` | 842040 | unknown |
| 6328 | `ROM2/13/85.DAT` | 894008 | unknown |
| 55952 | `ROM/177/83.DAT` | 1856056 | unknown |
| 55953 | `ROM/177/84.DAT` | 1328696 | unknown |
| 55994 | `ROM/167/19.DAT` | 1157176 | unknown |
| 56346 | `ROM/178/124.DAT` | 1035064 | unknown |
| 56462 | `ROM/179/112.DAT` | 1200952 | unknown |
| 68226 | `ROM/288/47.DAT` | 722488 | unknown |
| 85319 | `ROM/303/31.DAT` | 776504 | unknown |
| 85904 | `ROM9/6/10.DAT` | 1237816 | unknown |
<!-- xidats:generated:end files -->
