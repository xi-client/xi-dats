# `Misc_28`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `12` files, ids `6127..69118` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 12 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 12 files use the four-byte prefix and XOR-decoded offset-table container described under [Dialog](Dialog.md). The page name groups files whose catalogue header starts with `0x28`; that byte is the low byte of a three-byte payload byte count, not a type tag. In the current December files the leading byte is `0x28` in ten files and `0x24` in two (`ROM3/1/45.DAT` and `ROM4/0/111.DAT`). All 12 files have the same four-byte prefix, the `0x10` descramble marker, and an XOR-decoded table of little-endian record offsets followed by record bytes. Decoded records contain localized text and inline control bytes.

During zone entry, `0x1008A8C0` receives the player's zone number and zone sub-number. It chooses a resource id as follows: when the sub-number is in the inclusive range 1000..1299 it uses entry `0x6D` of the active resource table plus the sub-number minus 1000; otherwise when the zone number is at least 256 it uses entry `0x6E` plus the zone number minus 256; otherwise it uses entry `0x6B` plus the zone number. `0x1025CC90` returns a table entry and `0x1025CC20` selects the table. `0x1008A8C0` then reads the resulting DAT, passes the buffer and byte count to `0x1008A980`, and returns the decoded buffer.

The event-message request path at `0x100AE2D0` maps a 16-bit file number to the same resource tables: numbers 2000 and above use entry `0x6D` plus the number minus 2000; 1000..1999 use entry `0x6C` plus the number minus 1000; 256..999 use entry `0x6E` plus the number minus 256; numbers below 256 use entry `0x6B` plus the number. If the resulting id equals the last zone buffer id, `0x100AE2D0` reuses that buffer; otherwise it queues a file read whose callback `0x100AE3C0` copies the completed buffer and sets the request state. `0x100AE270` requests the file, waits for completion, and descrambles a newly loaded buffer through `0x1008A980`.

The table at `0x1038BBD0`, selected by `0x1025CC20` for argument 0, has entries `0x6B` = `6120`, `0x6C` = `57913`, `0x6D` = `68211`, and `0x6E` = `85291`. Its zone branch selects ids `6127`, `6192`, and `6368` for zone numbers 7, 72, and 248 (with a sub-number outside 1000..1299); its event-message branch selects those same ids for file numbers 7, 72, and 248, and selects `68816` and `69118` for file numbers 2605 and 2907. The other selectable tables also reach `68816` or `69118` through event-message numbers, while the selector for the remaining seven files (`55845`, `55915`, `56034`, `56376`, `56431`, `56459`, `56480`) remains **unverified**. The catalogue marks none of these files as seen loaded; the formulas are selection paths, not observed loads.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6127 | ROM3/1/45.DAT | 744744 | 744740 | 8339 | 8338 | 0 | 0 |
| 6192 | ROM4/0/111.DAT | 729896 | 729892 | 7969 | 7968 | 0 | 0 |
| 6368 | ROM/23/57.DAT | 773164 | 773160 | 8116 | 8115 | 0 | 0 |
| 55845 | ROM/167/109.DAT | 1580 | 1576 | 128 | 127 | 0 | 0 |
| 55915 | ROM/177/46.DAT | 1239340 | 1239336 | 14196 | 14195 | 0 | 0 |
| 56034 | ROM/167/50.DAT | 1355308 | 1355304 | 10630 | 10629 | 0 | 0 |
| 56376 | ROM/179/26.DAT | 1141804 | 1141800 | 9209 | 9208 | 0 | 0 |
| 56431 | ROM/179/81.DAT | 963628 | 963624 | 7642 | 7641 | 0 | 0 |
| 56459 | ROM/179/109.DAT | 1212972 | 1212968 | 11384 | 11383 | 0 | 0 |
| 56480 | ROM/180/2.DAT | 1229100 | 1229096 | 11587 | 11586 | 0 | 0 |
| 68816 | ROM/216/72.DAT | 1151532 | 1151528 | 7251 | 7250 | 0 | 0 |
| 69118 | ROM/224/121.DAT | 940332 | 940328 | 7300 | 7299 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc28FileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit payload byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 on disk, cleared after XOR decode
};
#pragma pack(pop)
// Variable tail from +0x04, after decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian, relative to +0x04
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

There is no fixed-size record struct. Let `B` be the file address plus `4`, and let `firstOffset` be the decoded little-endian word at `B`. The offset table occupies `firstOffset` bytes from `B` and holds `firstOffset / 4` entries. Entry `0` equals `firstOffset`, the first record's relative offset; entry `i` sits at `B + 4 * i`. Record `i` begins at `B + entry[i]`; the next entry normally bounds its stored byte span, and the final span ends at EOF. Declaring the variable tail as a fixed-size field would count record bytes as table census values, so the census below describes the fixed prefix and the parser checks the complete tail.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as an unsigned little-endian 24-bit value, give the number of bytes after the four-byte prefix. The value equals the file length minus four in all 12 files. The leading byte is therefore a length residue: `0x28` in ten files and `0x24` in two, which is why the catalogue groups these files under this page name. The generated census block lists the 12 stored three-byte patterns.

The listed December readers do not interpret these three bytes as a count. `0x1008A8C0` and `0x100AE2D0` obtain the byte count from the file service; `0x1008A980` uses the supplied buffer length as its loop bound and reads only byte `3`; `0x10096340` and `0x10096310` read the table starting at offset `4`; `0x10096500` passes the buffer pointer without inspecting the prefix; and `0x100AE3C0` copies the whole completed buffer using the completion byte count. The parser below uses the equality as an input consistency check.

### descrambleMarker

The byte at offset `3` is `16 (0x10)` in all 12 files. December `0x1008A980` reads this byte at `0x1008A985`; only value `0x10` enters its XOR loop, which XORs each byte from offset `4` up to the supplied buffer length with `0x80`. It then calls the no-operation routine `0x1008A9C0` and writes zero back to offset `3`. Other marker values leave the buffer unchanged. This is reversible byte obfuscation; it does not compress the data. The table routines `0x10096340` and `0x10096310` use the buffer after decoding and do not inspect the marker.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`12` of `12` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc28FileHeader` | once at file offset 0 | 12 | 12 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (12 values) | `24230B` ×1, `245D0B` ×1, `280600` ×1, `28590E` ×1, `286C11` ×1, `288212` ×1, `289211` ×1, `28AE14` ×1, `28B40E` ×1, `28C112` ×1, `28CC0B` ×1, `28E912` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc28FileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc28FileHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix unchanged. When byte `3` is `0x10`, XOR every remaining byte from offset `4` through end-of-file with `0x80` and clear the marker in memory, matching `0x1008A980`. Read the first little-endian 32-bit word at offset `4` as the table byte length. The table contains that value divided by four little-endian 32-bit offsets, each relative to offset `4`. Record `i` begins at file offset `4 + offset[i]`; the next entry marks the following record start, and the final record ends at end-of-file. The client accessor `0x10096310` returns only the selected record start and performs no ordering check.

The C# parser below reads a DAT path given as its argument, validates the prefix and every offset, and returns the decoded buffer and record starts.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static (byte[] Bytes, uint[] Offsets) ReadMisc28(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    int declaredBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (declaredBytes != bytes.Length - 4)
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
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= declaredBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var offsets = new uint[count];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= declaredBytes)
            throw new InvalidDataException("record offset outside record area");
        offsets[index] = relative;
    }
    if (offsets[0] != tableBytes)
        throw new InvalidDataException("first record does not follow the table");
    return (bytes, offsets);
}

Console.WriteLine(ReadMisc28(args[0]).Offsets.Length);
```

For `ROM/23/57.DAT`, the file is `773,164` bytes, the prefix count is `773,160`, and the decoded first offset is `32,464`. There are `8,116` table entries, so the first record starts at absolute file offset `32,468`. Decoding all 12 files yields `103,751` entries in total; every first offset is a positive multiple of four, every entry is inside the record area, and successive offsets increase within a file. Record spans range from 3 to 1,479 bytes, and the final span of each file ranges from 20 to 92 bytes. The decoded records contain localized text and inline control bytes; their text encoding and control-byte semantics are **unverified** here, so the parser leaves the decoded buffer and offsets unchanged.

## Readers

- `0x1008A8C0` selects a localized resource id from the active resource table, reads the DAT, passes the buffer and byte count to `0x1008A980`, and records the resource id used.
- `0x1008A980` checks byte `3`, XORs bytes from offset `4` with `0x80` when it is `0x10`, calls `0x1008A9C0`, and clears the marker.
- `0x1008A9C0` returns without accessing the buffer.
- `0x10096340` returns `-1` for a null buffer; otherwise it returns `(word_at_offset_4 - 4) >> 2`, the greatest record index.
- `0x10096310` checks a signed 16-bit record index against `0x10096340` and returns the record address `B + entry`, or zero for an invalid index.
- `0x10096500` reads the current localized message buffer pointer and passes it with the index to `0x10096310`.
- `0x100AE2D0` maps an event-message file number to a resource id, reuses the matching zone buffer, or queues a file read completed by `0x100AE3C0`.
- `0x100AE3C0` copies a completed event-message file read into an allocated buffer and publishes it.
- `0x100AE270` requests the event-message file, waits for completion, and descrambles a newly loaded buffer through `0x1008A980`.
- `0x1025CC20` selects the active resource-id table pointer.
- `0x1025CC90` selects the table and returns the requested resource-id entry.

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
| 6127 | `ROM3/1/45.DAT` | 744748 | unknown |
| 6192 | `ROM4/0/111.DAT` | 729900 | unknown |
| 6368 | `ROM/23/57.DAT` | 773164 | unknown |
| 55845 | `ROM/167/109.DAT` | 1580 | unknown |
| 55915 | `ROM/177/46.DAT` | 1239340 | unknown |
| 56034 | `ROM/167/50.DAT` | 1355308 | unknown |
| 56376 | `ROM/179/26.DAT` | 1141804 | unknown |
| 56431 | `ROM/179/81.DAT` | 963628 | unknown |
| 56459 | `ROM/179/109.DAT` | 1212972 | unknown |
| 56480 | `ROM/180/2.DAT` | 1229100 | unknown |
| 68816 | `ROM/216/72.DAT` | 1151532 | unknown |
| 69118 | `ROM/224/121.DAT` | 940332 | unknown |
<!-- xidats:generated:end files -->
