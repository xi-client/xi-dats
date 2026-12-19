# `Misc_E0`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `15` files, ids `6123..85899` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 15 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These files hold localized game-message records in a four-byte prefix followed by an XOR-obscured offset table and variable-length record data. The page name groups files whose first byte happens to be `0xE0`: that byte is the low byte of the three-byte payload length, not a format identifier. All 17 files have the same four-byte header and decode with the same offset-table container.

The localized file loader at `0x1008A8C0` takes a 16-bit zone number and a 16-bit override value. For an override in `1000..1299`, it reads resource-table entry `0x6D` and adds the override minus `1000`. Otherwise a zone below `256` uses entry `0x6B` plus the zone, and a zone of `256` or more uses entry `0x6E` plus the zone minus `256`. The Japanese table at `0x1038BBD0`, selected through `0x1025CC20` and `0x1025CC90`, holds `6120` at entry `0x6B`, `68211` at entry `0x6D`, and `85291` at entry `0x6E`. This formula selects ids `6123`, `6264`, `6278`, and `6352` for zones `3`, `144`, `158`, and `232`, id `85295` for zone `260`, and id `68215` for override `1004`.

The event-message loader at `0x100AE2D0` applies the same table entries to message numbers: below `256` it adds the number to entry `0x6B`; `256..999` adds the number minus `256` to entry `0x6E`; `1000..1999` adds the number minus `1000` to entry `0x6C` (base `57913` in this table); and `2000` or more adds the number minus `2000` to entry `0x6D`. In the Japanese table this also selects ids `6123`, `6264`, `6278`, `6352`, and `85295` for message numbers `3`, `144`, `158`, `232`, and `260`, and message `2004` selects id `68215`.

The startup loader at `0x10095520` calls `0x10095620` for resource-table entries `0x63` through `0x6A` and two fixed ids; in the Japanese table, entry `0x69` is `7034`. These formulas establish possible selection paths, not recorded observations that a load happened. The selector for the remaining ten ids (`55897`, `56029`, `56103`, `56296`, `56311`, `56414`, `56416`, `56510`, `85898`, and `85899`) is **unverified**. The catalogue marks none of the files as seen loaded; that does not show they are never loaded.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6123 | ROM3/1/41.DAT | 695780 | 695776 | 7424 | 7423 | 0 | 0 |
| 6264 | ROM/22/81.DAT | 719332 | 719328 | 7776 | 7775 | 0 | 0 |
| 6278 | ROM/22/95.DAT | 821988 | 821984 | 10564 | 10563 | 0 | 0 |
| 6352 | ROM/23/41.DAT | 1125604 | 1125600 | 12265 | 12264 | 0 | 0 |
| 7034 | ROM/27/79.DAT | 82660 | 82656 | 5120 | 5119 | 0 | 0 |
| 55897 | ROM/177/28.DAT | 1205220 | 1205216 | 7960 | 7959 | 0 | 0 |
| 56029 | ROM/167/46.DAT | 1312740 | 1312736 | 8846 | 8845 | 0 | 0 |
| 56103 | ROM/167/95.DAT | 2241252 | 2241248 | 16706 | 16705 | 1 | 0 |
| 56296 | ROM/178/74.DAT | 1005796 | 1005792 | 8083 | 8082 | 0 | 0 |
| 56311 | ROM/178/89.DAT | 1451236 | 1451232 | 13194 | 13193 | 0 | 0 |
| 56414 | ROM/179/64.DAT | 941284 | 941280 | 7330 | 7329 | 0 | 0 |
| 56416 | ROM/179/66.DAT | 931812 | 931808 | 7198 | 7197 | 0 | 0 |
| 56510 | ROM/180/32.DAT | 932836 | 932832 | 7214 | 7213 | 0 | 0 |
| 68215 | ROM/216/59.DAT | 699108 | 699104 | 7430 | 7429 | 0 | 0 |
| 85295 | ROM9/5/81.DAT | 762340 | 762336 | 7897 | 7896 | 0 | 0 |
| 85898 | ROM9/6/4.DAT | 1276900 | 1276896 | 8109 | 8108 | 0 | 0 |
| 85899 | ROM9/6/5.DAT | 1156324 | 1156320 | 7363 | 7362 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct MiscE0Header {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 on disk, cleared after XOR
};
#pragma pack(pop)
// Variable tail at +0x04, after XOR decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian, relative to +0x04
// uint8_t recordBytes[payloadByteCountLe - firstOffset];
```

Let `B` be file offset `4`. After decoding, the first little-endian word at `B` is both the byte length of the offset table and the first record's relative offset, so the table contains `firstOffset / 4` entries. Entry `i` sits at file offset `B + 4 * i` and its value is relative to `B`, so record `i` begins at `B + recordStartOffsets[i]`. The table and record bytes are variable-length data, not fixed-size records.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, interpreted little-endian, give the number of bytes following the four-byte prefix. The equality `payloadByteCountLe = fileBytes - 4` holds in all 17 files. The leading `0xE0` is therefore a length residue, not a record size or type code. The listed readers do not interpret these three bytes as the file length: `0x1008A8C0`, `0x10095620`, and `0x100AE2D0` obtain the size from the file manager; `0x1008A980` uses the caller-supplied count as its loop bound and reads only prefix byte `3`; `0x10096310` and `0x10096340` start at offset `4`; and `0x1008A8C0` and `0x10095620` receive the size from the file manager. `0x100AE3C0` copies the complete buffer using the completion byte count, including these bytes. The parser uses the length relation as an input consistency check.

### descrambleMarker

The byte at offset `3` is `16 (0x10)` in all 17 files. `0x1008A980` reads this byte; only value `0x10` enters its XOR loop, which XORs every byte from offset `4` through the supplied file length with `0x80`, calls the no-operation routine at `0x1008A9C0`, and writes zero back to offset `3`. Other marker values leave the buffer unchanged. This is reversible byte obfuscation; it does not compress the data.

### recordStartOffsets

This variable-length array consists of little-endian 32-bit offsets starting at file offset `4`, after the XOR step. Its first value gives the table byte length, so the entry count is that value divided by four. `0x10096340` reads the first word and returns `(firstOffset - 4) >> 2`, the greatest valid index. `0x10096310` rejects a negative signed 16-bit index or one above that limit, reads the selected entry, and returns `buffer + 4 + entry`. Across all 17 files the table holds `150,479` entries; per-file counts range from `5120` to `16706`. Every entry in every file points at or after the table end and inside the payload, and the first entry equals the table length in all 17 files. `0x10096310` does not validate or sort entries: in `ROM/167/95.DAT`, entry `15079` (`2069738`) is followed by entry `15080` (`2069301`), so a parser must not require increasing offsets.

### recordBytes

The byte ranges after the offset table hold stored message data. `0x10096310` returns a pointer to the selected record start and does not copy a fixed-size record or compute a record length. `0x10096500` routes an index through the current zone-message buffer at `0x10489034` to `0x10096310`. `0x1008A980` descrambles these bytes together with the offset table. Zero bytes can occur inside stored data, so splitting the whole payload on zero bytes loses part of a record. Interpret individual record text and control bytes outside this container layout as **unverified** here; the parser exposes the decoded payload and the start-offset table without converting records to text.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`17` of `17` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscE0Header` | once at file offset 0 | 17 | 17 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | widely variable | 17 distinct; element values 1 .. 249 (0xF9); most common `E00714` ×1, `E02416` ×1, `E02C11` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `MiscE0Header` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscE0Header` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10095520`, `0x10095620`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix unchanged. If byte `3` is `0x10`, XOR every byte from offset `4` through the end of the file with `0x80` and clear that marker byte in memory, matching `0x1008A980`. Read `firstOffset` as a little-endian 32-bit word at decoded offset `4`. The offset table occupies `firstOffset` bytes and has `firstOffset / 4` little-endian 32-bit entries, each relative to offset `4`. Add `4` to an entry to obtain the absolute file offset of the record start. Do not assume entries are sorted; the client checks only the index against the count and the first entry.

This C# program parses a real file such as `ROM3/1/41.DAT`. It validates the prefix, decodes the tail, checks every offset is inside the payload, and returns the decoded buffer with its start-offset array.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static (byte[] Decoded, uint[] RecordOffsets) ReadMiscE0(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or offset table");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("payload byte count does not match file");

    if (bytes[3] == 0x10)
    {
        for (int i = 4; i < bytes.Length; ++i)
            bytes[i] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= (uint)payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var offsets = new uint[count];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= (uint)payloadBytes)
            throw new InvalidDataException("record offset outside payload");
        offsets[index] = relative;
    }
    if (offsets[0] != tableBytes)
        throw new InvalidDataException("first record does not follow the table");
    return (bytes, offsets);
}

var (decoded, offsets) = ReadMiscE0("ROM3/1/41.DAT");
Console.WriteLine(offsets.Length);  // 7424
Console.WriteLine(4 + offsets[0]);  // 29700
```

For `ROM3/1/41.DAT`, the file is `695,780` bytes, the prefix's payload count is `695,776`, the decoded first offset is `29,696`, there are `7,424` offsets, and the first record starts at absolute file offset `29,700`. All 17 files pass these header and offset-range checks; together they contain `150,479` entries. `ROM/167/95.DAT` contains one descending pair of consecutive entries (`15079` points to `2069738` and `15080` points to `2069301`), which the parser accepts because the client accesses an entry by index without ordering checks.

## Readers

- `0x1008A8C0` selects a localized resource id from a 16-bit zone number and override, queries its size, reads the file into an allocated buffer, and calls the descrambler; it records the selected id and returns the buffer, or null when the resource is absent.
- `0x1008A980` checks the marker byte at offset 3, XORs bytes after the prefix when it is `0x10`, calls `0x1008A9C0`, and clears the marker.
- `0x1008A9C0` returns without accessing the buffer.
- `0x10096340` returns `-1` for a null buffer and otherwise derives the greatest valid record index from the first table word.
- `0x10096310` checks a signed 16-bit index and resolves it through the offset table.
- `0x10096500` routes an index through the current zone-message buffer to `0x10096310`.
- `0x100AE2D0` maps an event-message number to a localized resource id, reuses the matching buffer, or starts an asynchronous file read.
- `0x100AE3C0` copies a completed event-message read into an allocated buffer using the completion length without decoding it.
- `0x100AE270` waits for that read and descrambles a newly completed buffer.
- `0x1025CC90` resolves a resource-table index to a resource id from the active language table.
- `0x1025CC20` selects the active language resource-table pointer.
- `0x10095520` loads ten localized resource buffers, including resource-table entry `0x69` through `0x10095620`.
- `0x10095620` queries a resource's size, reads it into an allocated buffer, and calls `0x1008A980` when its flag argument is `1`.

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
- `0x1025CC90`
- `0x1025CC20`
- `0x10095520`
- `0x10095620`
<!-- xidats:generated:end readers -->

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 6123 | `ROM3/1/41.DAT` | 695780 | mapped |
| 6264 | `ROM/22/81.DAT` | 719332 | mapped |
| 6278 | `ROM/22/95.DAT` | 821988 | mapped |
| 6352 | `ROM/23/41.DAT` | 1125604 | mapped |
| 7034 | `ROM/27/79.DAT` | 82660 | unknown |
| 55897 | `ROM/177/28.DAT` | 1205220 | unknown |
| 56029 | `ROM/167/46.DAT` | 1312740 | unknown |
| 56103 | `ROM/167/95.DAT` | 2241252 | unknown |
| 56296 | `ROM/178/74.DAT` | 1005796 | unknown |
| 56311 | `ROM/178/89.DAT` | 1451236 | unknown |
| 56414 | `ROM/179/64.DAT` | 941284 | unknown |
| 56416 | `ROM/179/66.DAT` | 931812 | unknown |
| 56510 | `ROM/180/32.DAT` | 932836 | unknown |
| 68215 | `ROM/216/59.DAT` | 699108 | unknown |
| 85295 | `ROM9/5/81.DAT` | 762340 | mapped |
| 85898 | `ROM9/6/4.DAT` | 1276900 | unknown |
| 85899 | `ROM9/6/5.DAT` | 1156324 | unknown |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6123 | `ROM3/1/41.DAT` | 695780 | unknown |
| 6129 | `ROM3/1/47.DAT` | 705252 | unknown |
| 6187 | `ROM4/0/106.DAT` | 733156 | unknown |
| 6278 | `ROM/22/95.DAT` | 821988 | unknown |
| 55897 | `ROM/177/28.DAT` | 1205220 | unknown |
| 56029 | `ROM/167/46.DAT` | 1312740 | unknown |
| 56103 | `ROM/167/95.DAT` | 2241252 | unknown |
| 56296 | `ROM/178/74.DAT` | 1005796 | unknown |
| 56311 | `ROM/178/89.DAT` | 1451236 | unknown |
| 56414 | `ROM/179/64.DAT` | 941284 | unknown |
| 56416 | `ROM/179/66.DAT` | 931812 | unknown |
| 56510 | `ROM/180/32.DAT` | 932836 | unknown |
| 68215 | `ROM/216/59.DAT` | 699108 | unknown |
| 85898 | `ROM9/6/4.DAT` | 1276900 | unknown |
| 85899 | `ROM9/6/5.DAT` | 1156324 | unknown |
<!-- xidats:generated:end files -->
