# `Misc_A4`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `11` files, ids `6305..86197` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 11 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This page collects 11 DAT files that the catalogue groups together because their classification key begins with byte `0xA4`. In all 11 installed files that byte is the low byte of a 24-bit little-endian value stored at offsets 0 to 2, which equals the file length minus four; it is a length residue rather than a type tag. Byte 3 is `0x10` in every file. After the client's transform, the tail beginning at file offset 4 is a table of little-endian 32-bit record-start offsets relative to file offset 4, followed by variable-length records holding localized message text with inline control bytes.

Three of the 11 ids, `6237`, `6259` and `6346`, lie in the range selected by the localized dialog resource loader at `0x1008A8C0`. When its first unsigned 16-bit argument is below 256, `0x1008A8C0` resolves resource-table entry `0x6B` through `0x1025CC90`; in the default table at `0x1038BBD0` that entry holds `6120`, and the routine adds the argument. Arguments `117`, `139` and `226` therefore select ids `6237`, `6259` and `6346`. The routine reads the file, decodes the buffer with `0x1008A980`, stores the resolved file id at `0x10489038`, and returns the buffer; `0x10094280` calls it at `0x100951BB` and stores the result at `0x10489034`. The other eight ids have no established lookup, and the catalogue marks none of the 11 as seen loaded; that does not prove the client never loads them. The records' exact text encoding, control-byte grammar and game meaning are unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6237 | ROM/22/54.DAT | 921256 | 921252 | 12141 | 12140 | 0 | 0 |
| 6259 | ROM/22/76.DAT | 731816 | 731812 | 8008 | 8007 | 0 | 0 |
| 6346 | ROM2/13/90.DAT | 685480 | 685476 | 7250 | 7249 | 0 | 0 |
| 55931 | ROM/177/62.DAT | 1174440 | 1174436 | 7620 | 7619 | 0 | 0 |
| 55974 | ROM/167/7.DAT | 1573288 | 1573284 | 12768 | 12767 | 0 | 0 |
| 56301 | ROM/178/79.DAT | 940968 | 940964 | 7321 | 7320 | 0 | 0 |
| 56383 | ROM/179/33.DAT | 1205928 | 1205924 | 9920 | 9919 | 0 | 0 |
| 56481 | ROM/180/3.DAT | 1214632 | 1214628 | 11427 | 11426 | 0 | 0 |
| 56513 | ROM/180/35.DAT | 937640 | 937636 | 7297 | 7296 | 0 | 0 |
| 56535 | ROM/180/57.DAT | 1287080 | 1287076 | 11806 | 11805 | 0 | 0 |
| 86197 | ROM9/6/27.DAT | 1048232 | 1048228 | 7987 | 7986 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

The four-byte prefix is followed by a variable-length offset table and then the record bytes. When byte 3 is `0x10`, both the table and the records are XORed byte-by-byte with `0x80`. Offsets are relative to the address at file offset 4.

```cpp
struct MiscA4FilePrefix {
    uint8_t storedFileLengthMinus4[3];
    uint8_t descrambleMarker;
    // Variable tail at +0x04 after decoding:
    // uint32_t recordStartOffsets[tableByteLength / 4]; // little-endian, relative to offset 4
    // uint8_t recordBytes[];                             // record i starts at file offset 4 + recordStartOffsets[i]
};
```

## Fields

### storedFileLengthMinus4

Bytes 0 to 2 form an unsigned little-endian 24-bit count of the bytes after the four-byte prefix; in all 11 files it equals the file length minus four. Byte 0 is `0xA4` in all 11 files because it is the low byte of this count. The listed readers never read these three bytes as a size: `0x1008A980` reads only byte 3 and takes the buffer length as an argument, `0x10096340` reads the first table word at offset 4, and `0x10096310` reads a table word at `4 + 4 * index`; whether another client path uses the stored value is unverified.

### descrambleMarker

Byte 3 is `0x10` in all 11 files. `0x1008A980` reads it at `0x1008A985`: when it is `0x10`, the routine XORs every byte from offset 4 up to, but not including, the supplied buffer length with `0x80`, calls the empty helper at `0x1008A9C0`, and then writes zero to byte 3. Any other value, zero included, returns without changing the buffer or the marker. `0x10096340` and `0x10096310` operate on the decoded buffer and never read the marker.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`11` of `11` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscA4FilePrefix` | once at file offset 0 | 11 | 11 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `storedFileLengthMinus4` | `uint8_t[3]` | +0x00 | small set (11 values) | `A40118` ×1, `A40E0E` ×1, `A42A0B` ×1, `A44E0E` ×1, `A45B0E` ×1, `A46612` ×1, `A4750A` ×1, `A48812` ×1, `A4A313` ×1, `A4EB11` ×1, `A4FE0F` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `storedFileLengthMinus4` | `MiscA4FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscA4FilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x1025CC20`, `0x1025CC90`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Leave the four-byte prefix in place. Check that the unsigned little-endian 24-bit value at offsets 0 to 2 equals the file length minus four. When byte 3 is `0x10`, XOR every byte from offset 4 through the end of the file with `0x80` and clear byte 3 in memory, matching `0x1008A980`. Then read the little-endian `uint32_t` at offset 4 as the table's byte length; the table holds that value divided by four entries. Entry `i` at file offset `4 + 4 * i` is a byte offset relative to file offset 4, so record `i` starts at file offset `4 + entry[i]`.

Across all 11 files the table holds 103,545 entries, between 7,250 and 12,768 per file, with table lengths from 29,000 to 51,072 bytes. In every file the first entry equals the table byte length and the entries increase strictly; under the convention that each record ends where the next one starts, the spans run from 4 to 1,479 bytes (567 distinct lengths), and each file's final record runs from 10 to 118 bytes.

The C# sample below decodes `ROM/22/54.DAT` (12,141 entries; record 0 starts at file offset `0xBDB8`, which is 4 plus offset 48,564) and validates that every table offset fits the payload.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

var data = (byte[])File.ReadAllBytes("ROM/22/54.DAT").Clone();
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
else if (data[3] != 0)
{
    throw new InvalidDataException("unsupported descramble marker");
}

uint tableBytes = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4, 4));
if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > data.Length - 4)
    throw new InvalidDataException("invalid offset table length");

int count = checked((int)(tableBytes / 4));
uint[] offsets = new uint[count];
for (int index = 0; index < count; ++index)
{
    uint offset = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4 + index * 4, 4));
    if (offset < tableBytes || offset > data.Length - 4)
        throw new InvalidDataException("record offset outside payload");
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
| 6237 | `ROM/22/54.DAT` | 921256 | mapped |
| 6259 | `ROM/22/76.DAT` | 731816 | mapped |
| 6346 | `ROM2/13/90.DAT` | 685480 | mapped |
| 55931 | `ROM/177/62.DAT` | 1174440 | unknown |
| 55974 | `ROM/167/7.DAT` | 1573288 | unknown |
| 56301 | `ROM/178/79.DAT` | 940968 | unknown |
| 56383 | `ROM/179/33.DAT` | 1205928 | unknown |
| 56481 | `ROM/180/3.DAT` | 1214632 | unknown |
| 56513 | `ROM/180/35.DAT` | 937640 | unknown |
| 56535 | `ROM/180/57.DAT` | 1287080 | unknown |
| 86197 | `ROM9/6/27.DAT` | 1048232 | unknown |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6305 | `ROM2/13/76.DAT` | 688808 | unknown |
| 6308 | `ROM2/13/79.DAT` | 688808 | unknown |
| 6346 | `ROM2/13/90.DAT` | 685480 | unknown |
| 55931 | `ROM/177/62.DAT` | 1174440 | unknown |
| 55974 | `ROM/167/7.DAT` | 1573288 | unknown |
| 56301 | `ROM/178/79.DAT` | 940968 | unknown |
| 56383 | `ROM/179/33.DAT` | 1205928 | unknown |
| 56481 | `ROM/180/3.DAT` | 1214632 | unknown |
| 56513 | `ROM/180/35.DAT` | 937640 | unknown |
| 56535 | `ROM/180/57.DAT` | 1287080 | unknown |
| 86197 | `ROM9/6/27.DAT` | 1048232 | unknown |
<!-- xidats:generated:end files -->
