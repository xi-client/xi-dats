# `Misc_BC`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `11` files, ids `6121..85896` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 11 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This page collects 14 DAT files that the catalogue groups together because their first byte is `0xBC`. In every file that byte is the low byte of an unsigned 24-bit little-endian value stored at offsets 0 to 2, which equals the file length minus four; it is a length residue rather than a format tag. Byte 3 is `0x10` in every file. After the client's transform, the tail beginning at file offset 4 is a table of little-endian 32-bit record-start offsets relative to file offset 4, followed by variable-length records containing localized message text with inline control bytes.

Four of the 14 ids are selected by the localized dialog resource loader at `0x1008A8C0`. When its second unsigned 16-bit argument is in `1000..1299`, the routine adds that argument minus `1000` to the resource id returned for table index `0x6D`; otherwise, when its first unsigned 16-bit argument is below `256` it adds that argument to the resource id for index `0x6B`, and when the first argument is `256` or above it adds the argument minus `256` to the resource id for index `0x6E`. In the default table at `0x1038BBD0`, entries `0x6B`, `0x6D` and `0x6E` hold `6120`, `68211` and `85291`. Arguments `73`, `87`, `169` and `258` therefore select ids `6193`, `6207`, `6289` and `85293`. The routine reads the file, decodes the buffer with `0x1008A980`, stores the resolved file id in a global, and returns the buffer. The lookup for the other 10 ids is unverified. The catalogue marks none of the 14 files as seen loaded; that does not prove the client never loads them. The record text encoding, control-byte grammar and game meaning are unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6193 | ROM4/0/112.DAT | 696512 | 696508 | 7457 | 7456 | 0 | 0 |
| 6207 | ROM/22/24.DAT | 1193664 | 1193660 | 14879 | 14878 | 0 | 0 |
| 6289 | ROM/22/106.DAT | 835008 | 835004 | 10738 | 10737 | 0 | 0 |
| 7028 | ROM/27/73.DAT | 6592 | 6588 | 512 | 511 | 0 | 0 |
| 55878 | ROM/177/9.DAT | 1191872 | 1191868 | 7891 | 7890 | 0 | 0 |
| 55900 | ROM/177/31.DAT | 1181376 | 1181372 | 7722 | 7721 | 0 | 0 |
| 56070 | ROM/178/1.DAT | 1414592 | 1414588 | 11476 | 11475 | 0 | 0 |
| 56320 | ROM/178/98.DAT | 965824 | 965820 | 7722 | 7721 | 0 | 0 |
| 68511 | ROM/214/64.DAT | 825024 | 825020 | 7249 | 7248 | 0 | 0 |
| 68512 | ROM/216/62.DAT | 825024 | 825020 | 7249 | 7248 | 0 | 0 |
| 68811 | ROM/214/65.DAT | 1147840 | 1147836 | 7194 | 7193 | 0 | 0 |
| 85293 | ROM9/5/79.DAT | 844224 | 844220 | 9013 | 9012 | 0 | 0 |
| 85891 | ROM9/5/125.DAT | 1703616 | 1703612 | 11478 | 11477 | 0 | 0 |
| 85896 | ROM9/6/2.DAT | 1275328 | 1275324 | 8034 | 8033 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

The four-byte prefix is followed by a variable-length table of little-endian record-start offsets and then the concatenated record bytes. When byte 3 is `0x10`, both the table and the records are XORed byte-by-byte with `0x80`. Offsets are relative to the address at file offset 4.

```cpp
struct MiscBcFilePrefix {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
    // Variable tail at +0x04 after decoding:
    // uint32_t recordStartOffsets[tableByteLength / 4]; // little-endian, relative to offset 4
    // uint8_t recordBytes[];                             // record i starts at file offset 4 + recordStartOffsets[i]
};
```

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2` form an unsigned little-endian 24-bit value equal to the bytes after the four-byte prefix; in all 14 files it equals the file length minus four. Byte 0 is `0xBC` in every file because it is the low byte of this count. The census lists 13 distinct three-byte values; `BC960C` occurs in two files and each other value in one. The listed readers never read these three bytes as a length: `0x1008A980` reads only byte 3 and takes the buffer length as an argument, `0x10096340` reads the first table word at offset 4, and `0x10096310` reads a table word at `4 + 4 * index`; whether another client path uses the stored value is unverified.

### descrambleMarker

Byte 3 is `16 (0x10)` in all 14 files. `0x1008A980` reads it at `0x1008A985`: when it is `0x10`, the routine XORs every byte from offset 4 up to, but not including, the supplied buffer length with `0x80`, calls the empty helper at `0x1008A9C0`, and then writes zero to byte 3. Any other value, zero included, returns without changing the buffer or the marker. `0x10096340` and `0x10096310` operate on the decoded buffer and never read the marker. This is reversible byte obfuscation, not compression.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`14` of `14` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscBcFilePrefix` | once at file offset 0 | 14 | 14 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (13 values) | `BC0612` ×1, `BC1900` ×1, `BC2F12` ×1, `BC3612` ×1, `BC7513` ×1, `BC8311` ×1, `BC9515` ×1, `BC960C` ×2, `BCA00A` ×1, `BCBC0E` ×1, `BCBD0C` ×1, `BCE10C` ×1, `BCFE19` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `MiscBcFilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscBcFilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x1025CC20`, `0x1025CC90`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Leave the four-byte prefix in place. Check that the unsigned little-endian 24-bit value at offsets 0 to 2 equals the file length minus four. When byte 3 is `0x10`, XOR every byte from offset 4 through the end of the file with `0x80` and clear byte 3 in memory, matching `0x1008A980`; any other marker leaves the buffer unchanged. Then read the little-endian `uint32_t` at offset 4 as the table's byte length; the table holds that value divided by four entries. Entry `i` at file offset `4 + 4 * i` is a byte offset relative to file offset 4, so record `i` starts at file offset `4 + entry[i]`.

In all 14 files the first entry equals the table byte length, all entries lie inside the file, and successive entries strictly increase. Across the 14 files the table holds 118,614 entries, from 512 to 14,879 per file, with table lengths from 2,048 to 59,516 bytes. Treating each record as ending where the next entry starts and the final record as ending at the file end, the spans run from 3 to 1,470 bytes (598 distinct lengths), and each file's final record runs from 5 to 169 bytes. The greatest valid record index returned by `0x10096340` is `(firstEntry - 4) / 4`; `0x10096310` returns zero for a negative signed 16-bit index or an index above that value.

The C# sample below decodes `ROM/27/73.DAT` (file id `7028`, 6,592 bytes; 512 entries) and validates that every table offset fits the payload.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

var data = (byte[])File.ReadAllBytes("ROM/27/73.DAT").Clone();
if (data.Length < 8)
    throw new InvalidDataException("file too short");

int payloadBytes = data[0] | (data[1] << 8) | (data[2] << 16);
if (payloadBytes != data.Length - 4)
    throw new InvalidDataException("prefix length does not match file size");

if (data[3] == 0x10)
{
    for (int at = 4; at < data.Length; ++at)
        data[at] ^= 0x80;
    data[3] = 0;
}

uint tableBytes = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4, 4));
if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > data.Length - 4)
    throw new InvalidDataException("invalid offset table length");

int count = checked((int)(tableBytes / 4));
uint[] offsets = new uint[count];
for (int index = 0; index < count; ++index)
{
    uint offset = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4 + index * 4, 4));
    if (index == 0 && offset != tableBytes)
        throw new InvalidDataException("first entry is not the table byte length");
    if (offset < tableBytes || offset > data.Length - 4 || (index > 0 && offset <= offsets[index - 1]))
        throw new InvalidDataException("record offset outside payload or not increasing");
    offsets[index] = offset;
}
Console.WriteLine($"{count} entries; record 0 starts at file offset 0x{4 + offsets[0]:X}");
```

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

- `0x1008A8C0` resolves a localized resource id through `0x1025CC20` and `0x1025CC90`, reads the file, decodes the buffer with `0x1008A980`, stores the resolved id in a global, and returns the buffer.
- `0x1008A980` checks the marker at byte 3, XORs every byte from offset 4 to the supplied buffer length with `0x80` when the marker is `0x10`, calls `0x1008A9C0`, and clears the marker.
- `0x1008A9C0` returns without touching the buffer.
- `0x10096340` returns the greatest valid record index from the first table word, and `-1` for a null pointer.
- `0x10096310` rejects a negative signed 16-bit index or an index above that count, reads the selected table entry, and returns the record start address, or zero.
- `0x1025CC20` selects one of four resource-id tables and stores its address in a global.
- `0x1025CC90` calls `0x1025CC20` with a selector derived from the language state and returns the indexed dword of the selected table.

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 6193 | `ROM4/0/112.DAT` | 696512 | mapped |
| 6207 | `ROM/22/24.DAT` | 1193664 | mapped |
| 6289 | `ROM/22/106.DAT` | 835008 | mapped |
| 7028 | `ROM/27/73.DAT` | 6592 | unknown |
| 55878 | `ROM/177/9.DAT` | 1191872 | unknown |
| 55900 | `ROM/177/31.DAT` | 1181376 | unknown |
| 56070 | `ROM/178/1.DAT` | 1414592 | unknown |
| 56320 | `ROM/178/98.DAT` | 965824 | unknown |
| 68511 | `ROM/214/64.DAT` | 825024 | unknown |
| 68512 | `ROM/216/62.DAT` | 825024 | unknown |
| 68811 | `ROM/214/65.DAT` | 1147840 | unknown |
| 85293 | `ROM9/5/79.DAT` | 844224 | mapped |
| 85891 | `ROM9/5/125.DAT` | 1703616 | unknown |
| 85896 | `ROM9/6/2.DAT` | 1275328 | unknown |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6121 | `ROM3/1/39.DAT` | 696512 | unknown |
| 6207 | `ROM/22/24.DAT` | 1193664 | unknown |
| 6289 | `ROM/22/106.DAT` | 835008 | unknown |
| 7028 | `ROM/27/73.DAT` | 6592 | unknown |
| 55878 | `ROM/177/9.DAT` | 1191872 | unknown |
| 55900 | `ROM/177/31.DAT` | 1181376 | unknown |
| 56070 | `ROM/178/1.DAT` | 1414592 | unknown |
| 56320 | `ROM/178/98.DAT` | 965824 | unknown |
| 68811 | `ROM/214/65.DAT` | 1147840 | unknown |
| 85891 | `ROM9/5/125.DAT` | 1703616 | unknown |
| 85896 | `ROM9/6/2.DAT` | 1275328 | unknown |
<!-- xidats:generated:end files -->
