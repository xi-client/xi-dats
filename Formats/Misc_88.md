# `Misc_88`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `13` files, ids `6191..86199` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 13 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 12 files share the four-byte prefix and XOR-decoded offset-table container used by the localized event-message files described under [Dialog](Dialog.md). The page name comes from the classifier grouping by the first byte of the stored prefix: here that byte is `0x88`, but it is the low byte of a little-endian 24-bit byte count, not a type tag. In all 12 files the three bytes at offsets `0..2` equal the file length minus four, and the byte at offset `3` is `0x10`.

December `0x1008A980` checks byte `3`; when it is `0x10`, it XORs every byte from offset `4` up to the supplied buffer length with `0x80`, calls `0x1008A9C0` (which returns immediately), and clears the marker. The localized loader `0x1008A8C0` selects a resource id from the active language's resource-id table, reads the DAT, and passes the buffer and its size to that descrambler. The accessors `0x10096340` and `0x10096310` derive the record count from the first decoded table word and resolve a record index to a record address. The language table is selected through `0x1025CC20` and read entry by entry through `0x1025CC90`.

For the Japanese resource-id table, entry `0x6B` gives the base `6120` and entry `0x6E` gives `85291`. The zone branch of `0x1008A8C0` therefore selects files `6191`, `6224`, `6291`, and `6336` for zone numbers 71, 104, 171, and 216, and file `85307` for zone number 272. The selector for the other seven files (`55891`, `55996`, `56006`, `56313`, `56521`, `56528`, and `86199`) is unverified. The catalogue marks none of these files as seen loaded, so these formulas are selection paths, not observed loads.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6191 | ROM4/0/110.DAT | 848780 | 848776 | 11713 | 11712 | 0 | 0 |
| 6224 | ROM/22/41.DAT | 1005708 | 1005704 | 13132 | 13131 | 0 | 0 |
| 6291 | ROM/22/108.DAT | 801420 | 801416 | 8690 | 8689 | 0 | 0 |
| 6336 | ROM/23/25.DAT | 779404 | 779400 | 8569 | 8568 | 0 | 0 |
| 55891 | ROM/177/22.DAT | 1664396 | 1664392 | 13194 | 13193 | 0 | 0 |
| 55996 | ROM/167/20.DAT | 1145996 | 1145992 | 7198 | 7197 | 0 | 0 |
| 56006 | ROM/167/28.DAT | 1151884 | 1151880 | 7328 | 7327 | 0 | 0 |
| 56313 | ROM/178/91.DAT | 941196 | 941192 | 7339 | 7338 | 0 | 0 |
| 56521 | ROM/180/43.DAT | 1614476 | 1614472 | 13328 | 13327 | 2 | 0 |
| 56528 | ROM/180/50.DAT | 1731980 | 1731976 | 15435 | 15434 | 0 | 0 |
| 85307 | ROM9/5/93.DAT | 759948 | 759944 | 7893 | 7892 | 0 | 0 |
| 86199 | ROM9/6/29.DAT | 941708 | 941704 | 7363 | 7362 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc88FileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 in every file
};
#pragma pack(pop)
// Variable tail at +0x04 after decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian, relative to +0x04
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

Let `B` be file offset `4`. After decoding, the first little-endian `uint32_t` at `B` is both the byte length of the offset table and the first record's relative offset; the table therefore holds `firstOffset / 4` entries. Each entry is relative to `B`, so record `i` starts at `B + recordStartOffsets[i]`. The client returns only that start pointer; no record length is stored or computed. The table and record bytes are variable-length data, so the generated census below describes the four-byte header and the parser in [Reading / Unpacking](#reading--unpacking) checks the complete tail.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as a little-endian unsigned value, count the bytes after the four-byte prefix. In all 12 files this value equals the file length minus four, and its low byte is `0x88`, which is why the classifier groups these files on this page. The census block below records 12 distinct values, one per file. The listed December readers do not interpret these three bytes as a length: `0x1008A8C0` obtains the byte count from the file service, `0x1008A980` uses the caller-supplied buffer length as its loop bound and reads only byte `3`, and `0x10096340` and `0x10096310` read the offset table starting at offset `4`. `0x100AE3C0` copies the whole completed buffer, including these bytes, using the completion byte count without interpreting this field. The parser below uses the equality as an input consistency check.

### descrambleMarker

The byte at offset `3` is `16 (0x10)` in all 12 files. December `0x1008A980` reads this byte at `0x1008A985`; only value `0x10` enters its XOR loop, which XORs each byte from offset `4` up to, but not including, the supplied buffer length with `0x80`. It then calls the no-operation routine `0x1008A9C0` and writes zero back to offset `3`. Other marker values leave the buffer unchanged. This is reversible byte obfuscation; it does not compress the data.

### recordStartOffsets

A variable-length array of little-endian 32-bit byte offsets at `B` in the decoded tail. Entry `0` also equals the table's byte length, so record `0` begins right after the table. December `0x10096340` reads entry `0` and returns `(entry - 4) >> 2`, the greatest valid record index, or `-1` for a null buffer. `0x10096310` rejects a negative signed 16-bit record index or an index greater than that result, reads the selected entry, and returns `B + entry`; invalid indices return zero. `0x10096500` supplies the current localized message buffer from a global pointer to that accessor. The table length varies by file, so its entries are checked by the parser below rather than as a fixed-size field in the generated census.

Across the 12 files the table holds 121,170 entries in total; a file has 7,197 to 15,434 entries, with table lengths from 28,792 to 61,740 bytes. Every entry is inside the decoded record area, and entry `0` equals the table length in every file. Most entries increase, but the entries at indices 12585 and 12601 of `ROM/180/43.DAT` are larger than the entries that follow them, so a parser must not require strictly increasing offsets.

### recordBytes

The byte spans after the decoded offset table. Record `i` starts at `B + recordStartOffsets[i]`; the next entry marks the following record start when it is greater, and the final span runs from its entry to the file length, retaining any trailing bytes. December `0x10096310` returns a pointer to the selected record start; `0x1008A980` XOR-decodes these bytes together with the table when the marker is `0x10`. The listed readers do not copy a fixed-size record or compute a record length, and `0x10096500` routes a message index through the current localized message buffer. Positive spans between successive offsets range from 2 to 1,438 bytes; the final span of each file ranges from 66 to 409 bytes. Record contents include localized message text and inline control bytes; the text encoding and control-byte semantics are unverified here, so the parser returns the decoded buffer and start offsets unchanged.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`12` of `12` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc88FileHeader` | once at file offset 0 | 12 | 12 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (12 values) | `883A0C` ×1, `88580F` ×1, `885C0E` ×1, `885E0E` ×1, `886519` ×1, `886D1A` ×1, `887C11` ×1, `889311` ×1, `88980B` ×1, `88A218` ×1, `88E40B` ×1, `88F30C` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc88FileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc88FileHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix unchanged. If byte `3` is `0x10`, XOR every remaining byte from offset `4` through the end of the file with `0x80` and clear byte `3` in memory, matching `0x1008A980`. Read the first little-endian `uint32_t` at offset `4` as the table byte length. The table contains that value divided by four little-endian 32-bit offsets, each relative to offset `4`. Record `i` starts at offset `4 + recordStartOffsets[i]`; the client reads that pointer directly and does not derive a length from the next entry. Do not reject entries that decrease.

This C# program parses a real file such as `ROM4/0/110.DAT`. It validates the declared payload byte count, the marker, the table length, and every record offset, then returns the decoded buffer and table offsets.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static (byte[] Bytes, uint[] Offsets) ReadMisc88(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing header or first offset");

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
```

For `ROM4/0/110.DAT`, the file is `848,780` bytes, the prefix's count is `848,776`, and the decoded first offset is `46,852`. There are `11,712` table entries; the first record starts at absolute file offset `46,856`. Running the parser over all 12 files yields `121,170` entries with no validation failures.

## Readers

- `0x1008A8C0` selects a localized resource id from the active language's table, reads the DAT, and calls `0x1008A980` on the buffer.
- `0x1008A980` checks byte `3`, XORs bytes from offset `4` with `0x80` when it is `0x10`, calls `0x1008A9C0`, and clears the marker.
- `0x1008A9C0` returns without accessing the buffer.
- `0x10096340` reads the first table word at offset `4` and returns `(word - 4) >> 2`, or `-1` for a null buffer.
- `0x10096310` validates a signed 16-bit record index against `0x10096340` and returns the record address `B + entry`, or zero for an invalid index.
- `0x10096500` passes the current localized message buffer and a message index to `0x10096310`.
- `0x100AE2D0` maps an event-message file number to a localized resource id, reuses the matching zone buffer, or queues a file read.
- `0x100AE3C0` copies a completed event-message file read into an allocated buffer and publishes it.
- `0x100AE270` requests the event-message file, waits for completion, and descrambles a newly loaded buffer.
- `0x1025CC20` selects the active language's resource-id table pointer.
- `0x1025CC90` selects that table and returns the requested resource-id entry.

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

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 6191 | `ROM4/0/110.DAT` | 848780 | mapped |
| 6224 | `ROM/22/41.DAT` | 1005708 | mapped |
| 6291 | `ROM/22/108.DAT` | 801420 | mapped |
| 6336 | `ROM/23/25.DAT` | 779404 | mapped |
| 55891 | `ROM/177/22.DAT` | 1664396 | unknown |
| 55996 | `ROM/167/20.DAT` | 1145996 | unknown |
| 56006 | `ROM/167/28.DAT` | 1151884 | unknown |
| 56313 | `ROM/178/91.DAT` | 941196 | unknown |
| 56521 | `ROM/180/43.DAT` | 1614476 | unknown |
| 56528 | `ROM/180/50.DAT` | 1731980 | unknown |
| 85307 | `ROM9/5/93.DAT` | 759948 | mapped |
| 86199 | `ROM9/6/29.DAT` | 941708 | unknown |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6191 | `ROM4/0/110.DAT` | 848780 | unknown |
| 6237 | `ROM/22/54.DAT` | 921228 | unknown |
| 6336 | `ROM/23/25.DAT` | 779404 | unknown |
| 6356 | `ROM/23/45.DAT` | 1289356 | unknown |
| 55891 | `ROM/177/22.DAT` | 1664396 | unknown |
| 55996 | `ROM/167/20.DAT` | 1145996 | unknown |
| 56006 | `ROM/167/28.DAT` | 1151884 | unknown |
| 56313 | `ROM/178/91.DAT` | 941196 | unknown |
| 56521 | `ROM/180/43.DAT` | 1614476 | unknown |
| 56528 | `ROM/180/50.DAT` | 1731980 | unknown |
| 85297 | `ROM9/5/83.DAT` | 778892 | unknown |
| 85307 | `ROM9/5/93.DAT` | 759948 | unknown |
| 86199 | `ROM9/6/29.DAT` | 941708 | unknown |
<!-- xidats:generated:end files -->
