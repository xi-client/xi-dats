# `Misc_48`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `16` files, ids `6214..85294` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 4 / never-used 0 / unknown 12 / seen-unexplained 0` |
| **Readers** | `0x10095530`<br>`0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

This page groups 16 otherwise unclassified DAT files whose first byte is `0x48`. That byte is the low byte of a three-byte little-endian count of the bytes after the four-byte prefix, so it identifies a length residue, not a format tag. After the prefix each file holds a table of record-start offsets and variable-length records.

September `0x1008A7D0` maps a zone or event-message file number to a localized resource id, reads that DAT, and decodes the buffer with `0x1008A890`; `0x100AE1E0` requests an event-message file by number through the same kind of selector. Four of the files, ids `6214`, `6240`, `6351` and `85294`, are selected by the Japanese form of that selector in the observed catalogue. The other twelve hold the same container and readable text in English, German and French. Formula routes reach three of them without an observed load: 68532 and 68533 (English event override keys 1021 and 1022 through `0x1008A7D0`, English table entry `0x6D`) and 69121 (French event message 1010 through `0x100AE1E0`, French table entry `0x6C`). No route from the ids of the other nine is established, and which subsystem requests any of them and when is unverified.

## Layout

| **header-size** | `4` |

The four-byte prefix is followed by a variable-length table of little-endian record-start offsets and then the concatenated record bytes. The table is variable-length, so the generated census below describes only the fixed prefix; the parsing section describes the tail.

```cpp
struct OffsetRecordTableHeader {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
    // Variable tail from +0x04: uint32_t recordStartOffsets[...]; then the record bytes.
};
```

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as an unsigned little-endian 24-bit value, are the count of bytes after the four-byte prefix. The value equals the file length minus four in all 16 files; the census reports 15 distinct values because two files share one. The listed readers never read these three bytes as a count: `0x1008A890` tests only byte `3` and receives the buffer length as an argument, while `0x10096250` and `0x10096220` begin at offset `4`. Whether another client path uses the stored value is unverified.

### descrambleMarker

The byte at offset `3` is `16 (0x10)` in all 16 files. `0x1008A890` reads it at `0x1008A895`: when the value is `0x10`, the routine XORs every byte from offset `4` to the supplied buffer length with `0x80`, then writes zero back to this byte. The two offset-table routines use the buffer after that transform and do not inspect the marker. This is reversible byte obfuscation, not compression.

### recordStartOffsets

A variable-length array of little-endian `uint32_t` values in the decoded tail, beginning at file offset `4`. The first entry is the byte length of the table, so the table holds `firstEntry / 4` entries; entry `i` sits at `4 + 4*i` and is relative to the address at file offset `4`, making record `i` start at `file + 4 + entry`. `0x10096250` reads the first entry and returns `(firstEntry - 4) >> 2`, the greatest valid record index; a null buffer returns `-1`. `0x10096220` rejects a negative signed 16-bit index or one above that result, reads the selected entry, and returns `file + 4 + entry`. Decoding all 16 files yields 156,658 entries, 7,254 to 19,411 per file; every entry lies inside its file. Successive entries increase in 15 files, but `ROM/180/54.DAT` has two descending transitions, so the next entry is not a generic record length.

### recordBytes

The byte spans after the decoded offset table. `0x1008A890` decodes this area together with the table when the marker is `0x10`. `0x10096220` returns only the span's start pointer; it returns no length and does not parse the bytes. The decoded spans contain text in the client's localized encoding plus inline control bytes. The text consumer and the control-byte meanings are outside this container and are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`16` of `16` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `OffsetRecordTableHeader` | once at file offset 0 | 16 | 16 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (15 values) | `480412` ×1, `481014` ×1, `481A13` ×1, `485912` ×1, `485B14` ×1, `486A0E` ×1, `487813` ×1, `487818` ×1, `487D0E` ×1, `48890C` ×2, `489211` ×1, `48B016` ×1, `48BD0A` ×1, `48F80E` ×1, `48FD0E` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `OffsetRecordTableHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `OffsetRecordTableHeader` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10095530`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix without decoding it. Bytes `0..2` are an unsigned little-endian 24-bit count of the bytes after the prefix; verify it equals the file length minus four. When byte `3` is `0x10`, XOR every byte from offset `4` to the end of the file with `0x80` and clear the marker in memory, matching `0x1008A890`. A zero marker leaves the tail unchanged.

Read `firstEntry` as a little-endian 32-bit value at offset `4` after decoding. The table holds `firstEntry / 4` entries, and entry `i` at offset `4 + 4*i` is relative to the address at file offset `4`, so it starts record `i` at absolute file position `4 + entry`. The greatest valid index is `(firstEntry - 4) / 4`; `0x10096220` returns zero for an index below zero or above it. Do not assume entries are monotone: `ROM/180/54.DAT` contains two descending transitions, so a following entry is not a reliable record length and the accessor returns only a start pointer.

For `ROM/363/105.DAT`, the prefix's byte count is `821,576` and the file is `821,580` bytes. After XOR decoding the first table entry is `29,016`, so the table has `7,254` entries, the greatest index is `7,253`, and record `0` starts at absolute file offset `29,020`. The two files `ROM/363/105.DAT` and `ROM/363/106.DAT` are byte-identical.

This C# program decodes and validates a real file, then returns the table offsets:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static (byte[] Data, uint[] Offsets) Parse(string path)
{
    var source = File.ReadAllBytes(path);
    if (source.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    var data = (byte[])source.Clone();
    int payloadBytes = data[0] | (data[1] << 8) | (data[2] << 16);
    if (payloadBytes != data.Length - 4)
        throw new InvalidDataException("payload byte count does not match file");

    if (data[3] == 0x10)
    {
        for (int at = 4; at < data.Length; ++at)
            data[at] ^= 0x80;
        data[3] = 0;
    }
    else if (data[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(data, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > data.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var offsets = new uint[count];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(data, 4 + index * 4);
        if (relative < tableBytes || relative > data.Length - 4)
            throw new InvalidDataException("record start outside the file");
        offsets[index] = relative;
    }
    return (data, offsets);
}

var (_, offsets) = Parse("ROM/363/105.DAT");
Console.WriteLine($"{offsets.Length} entries; index 0 starts at file offset 0x{4 + offsets[0]:X}");
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x10095530`
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

- `0x1008A7D0` maps a zone or event-message file number to a localized resource id, reads that DAT, and decodes the buffer with `0x1008A890`.
- `0x10095530` reads a DAT into a newly allocated buffer and, when its third argument is `1`, decodes the buffer with `0x1008A890`.
- `0x1008A890` checks the descramble marker, XORs every byte after the four-byte prefix with `0x80` when it is `0x10`, and clears the marker.
- `0x10096250` derives the greatest valid record index from the first decoded table entry; a null buffer returns `-1`.
- `0x10096220` bounds-checks a signed 16-bit record index and returns the start pointer of that record, or zero.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6214 | `ROM/22/31.DAT` | 1202508 | mapped |
| 6240 | `ROM/22/57.DAT` | 981068 | mapped |
| 6351 | `ROM/23/40.DAT` | 1603660 | mapped |
| 55879 | `ROM/177/10.DAT` | 1151564 | unknown |
| 55919 | `ROM/177/50.DAT` | 1334092 | unknown |
| 55957 | `ROM/177/88.DAT` | 1251916 | unknown |
| 55986 | `ROM/177/98.DAT` | 1486924 | unknown |
| 56002 | `ROM/167/24.DAT` | 1314892 | unknown |
| 56076 | `ROM/178/5.DAT` | 1180748 | unknown |
| 56435 | `ROM/179/85.DAT` | 944716 | unknown |
| 56439 | `ROM/179/89.DAT` | 949580 | unknown |
| 56532 | `ROM/180/54.DAT` | 1275980 | unknown |
| 68532 | `ROM/363/105.DAT` | 821580 | unknown |
| 68533 | `ROM/363/106.DAT` | 821580 | unknown |
| 69121 | `ROM/281/97.DAT` | 982348 | unknown |
| 85294 | `ROM9/5/80.DAT` | 703820 | mapped |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
