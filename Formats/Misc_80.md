# `Misc_80`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `15` files, ids `6124..85914` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 15 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This page is a catalogue group rather than a single format. It collects unclassified files whose catalogue classification key begins with byte `0x80`; that byte is the low byte of a stored 24-bit length in the fourteen offset-table files described below, not a type tag. In the December files the leading byte is `0x80` in thirteen files, `0x7C` in one and `0x98` in one.

Fourteen of the fifteen files use the four-byte-prefix offset-table container also described on the [Dialog](Dialog.md) page: bytes 0 to 2 are a little-endian 24-bit byte count equal to the file length minus four, byte 3 is `0x10`, and the XOR-decoded tail is a table of little-endian record-start offsets relative to byte 4 followed by variable-length record bytes. The decoded record bytes contain localized text in Japanese, English, German and French with inline control bytes; the control-byte grammar and meaning of the records are unverified. The routine at `0x1008A980` decodes the tail, and the routines at `0x10096340` and `0x10096310` return the greatest valid record index and a record start pointer.

During zone entry the caller at `0x10094280` calls `0x1008A8C0` and stores the returned buffer at `0x10489034`. When its first unsigned 16-bit argument is below 256, `0x1008A8C0` adds that argument to entry 107 of the resource-id table at `0x1038BBD0`, which is `6120`; first-argument values 4 and 112 therefore select ids `6124` and `6232`. No established loader connects the other twelve offset-table ids to these routines, and the catalogue marks none of the fifteen files as seen loaded; that does not show they are never loaded.

The fifteenth file, id `33183` (`ROM/76/21.DAT`, 26,024 bytes), has a catalogue key beginning with `0x80` but does not use the offset-table layout. Its first four bytes are `80 00 00 00`, and shortly after them it carries the ASCII signature `MobileWnn` and the copyright string `(C)Copyright OMRON SOFTWARE Co.,Ltd. 1999,2000,2001 All Rights Reserved`. Its layout, caller and purpose beyond that signature are unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6124 | ROM3/1/42.DAT | 767104 | 767100 | 8688 | 8687 | 0 | 0 |
| 6232 | ROM/22/49.DAT | 930716 | 930712 | 11916 | 11915 | 0 | 0 |
| 7031 | ROM/27/76.DAT | 19076 | 19072 | 326 | 325 | 0 | 0 |
| 55923 | ROM/177/54.DAT | 1151364 | 1151360 | 7297 | 7296 | 0 | 0 |
| 56068 | ROM/178/0.DAT | 1185156 | 1185152 | 7728 | 7727 | 0 | 0 |
| 56073 | ROM/178/3.DAT | 1410948 | 1410944 | 11401 | 11400 | 0 | 0 |
| 56096 | ROM/167/88.DAT | 2268292 | 2268288 | 18342 | 18341 | 2 | 0 |
| 56112 | ROM/178/9.DAT | 1472644 | 1472640 | 11632 | 11631 | 2 | 0 |
| 56319 | ROM/178/97.DAT | 949380 | 949376 | 7422 | 7421 | 0 | 0 |
| 56349 | ROM/178/127.DAT | 964228 | 964224 | 7732 | 7731 | 0 | 0 |
| 56450 | ROM/179/100.DAT | 976004 | 976000 | 7818 | 7817 | 0 | 0 |
| 56516 | ROM/180/38.DAT | 2044804 | 2044800 | 18342 | 18341 | 2 | 0 |
| 85910 | ROM9/6/16.DAT | 1154948 | 1154944 | 7343 | 7342 | 0 | 0 |
| 85914 | ROM9/6/20.DAT | 1154948 | 1154944 | 7343 | 7342 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

```cpp
struct Misc80FilePrefix {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit payload byte count in the offset-table files
    uint8_t descrambleMarker;      // +0x03: 0x10 in the offset-table files, 0 in ROM/76/21.DAT
    // After the prefix in the fourteen offset-table files, once decoded:
    // uint32_t recordStartOffsets[firstOffset / 4]; // relative to file offset 4
    // uint8_t recordBytes[...];                     // from file offset 4 + firstOffset to EOF
};
```

The fixed prefix is four bytes. The tail is variable-length, so the generated census describes only the prefix; the offset table and record bytes are described under Fields and Reading / Unpacking.

## Fields

### payloadByteCountLe

The three bytes at offsets 0 to 2, read as an unsigned little-endian 24-bit number, give the count of bytes after the four-byte prefix in the fourteen offset-table files; the count equals the file length minus four in all fourteen. The unit is bytes. The leading byte is therefore a length residue: it is `0x80` in twelve of these fourteen files, `0x7C` in `ROM3/1/42.DAT` and `0x98` in `ROM/22/49.DAT`. In `ROM/76/21.DAT` the same three bytes are `80 00 00` and belong to its separate MobileWnn header, not to a length.

The listed December readers never read these three bytes as a count: `0x1008A8C0` obtains the file size through the file manager, `0x1008A980` uses the supplied buffer length as its loop bound and reads only byte 3, `0x10096340` and `0x10096310` begin at offset 4, and `0x1025CC20` and `0x1025CC90` read only the resource-id tables. Whether another client path consults the stored value is unverified.

### descrambleMarker

Byte 3 of the prefix. The all-file census records `16 (0x10)` in the fourteen offset-table files and `0` in `ROM/76/21.DAT`. The routine at `0x1008A980` reads this byte: when it is `0x10`, it XORs each byte from offset 4 up to, but not including, the supplied buffer length with `0x80`, calls `0x1008A9C0`, and writes zero to this byte. If the supplied length is four or less, it skips the XOR loop but still calls `0x1008A9C0` and clears the byte. Any other marker value leaves the buffer unchanged. The table routines `0x10096340` and `0x10096310` operate on the decoded buffer and do not read this byte.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`15` of `15` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc80FilePrefix` | once at file offset 0 | 15 | 15 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (14 values) | `7CB40B` ×1, `800000` ×1, `801512` ×1, `80331F` ×1, `804A00` ×1, `807816` ×1, `807C0E` ×1, `808715` ×1, `809111` ×1, `809C22` ×1, `809F11` ×2, `80B60E` ×1, `80E40E` ×1, `98330E` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | small set (2 values) | `0` ×1, `16 (0x10)` ×14; every value a multiple of 16; bits set: 4 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc80FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc80FilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x1025CC20`, `0x1025CC90`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The following steps apply to the fourteen offset-table files; `ROM/76/21.DAT` is a separate MobileWnn file and is not an offset table.

Read the whole file and decode the four-byte prefix. The little-endian 24-bit count in bytes 0 to 2 must equal the file length minus four, and byte 3 must be `0x10` (or zero in an already-decoded buffer). When byte 3 is `0x10`, XOR every byte from offset 4 to the end of the file with `0x80` and set byte 3 to zero, matching `0x1008A980`. Read the first decoded little-endian `uint32_t` at offset 4 as `firstOffset`: it is both the byte length of the offset table and the first record's offset relative to offset 4. It is a multiple of four and at least four. Entry `i` is the `uint32_t` at file offset `4 + 4 * i`, and the table holds `firstOffset / 4` entries. Record `i` starts at file offset `4 + entry[i]`, which is what `0x10096310` returns; `0x10096340` returns `(firstOffset - 4) / 4`, the greatest valid zero-based index, or `-1` for a null buffer.

Across the fourteen files the table holds 326 to 18,342 entries, 133,330 entries in total. Every first entry equals the table length, and every entry lies at or after the table and inside the payload. In eleven files the entries increase strictly; under the convention that each record ends where the next entry starts, their spans run from 4 to 1,079 bytes and none is empty. In three files (`56096` `ROM/167/88.DAT`, `56112` `ROM/178/9.DAT`, `56516` `ROM/180/38.DAT`) two entries each are lower than their predecessors, at zero-based entry positions 17355 and 17494 in the two large files and 6743 and 6745 in `56112`; the retail accessor performs no ordering check and returns the selected start pointer directly, so a parser should not reject those files.

The C# example below parses `ROM/27/76.DAT`, applies the descramble, validates the table bounds and prints both the table entry count and the start offset of record 0.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static uint[] ReadRecordOffsets(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or offset table");

    uint declaredBytes = (uint)(bytes[0] | (bytes[1] << 8) | (bytes[2] << 16));
    if (declaredBytes != bytes.Length - 4)
        throw new InvalidDataException("payload byte count does not match file");

    if (bytes[3] == 0x10)
    {
        for (int offset = 4; offset < bytes.Length; ++offset)
            bytes[offset] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("not an offset-table file");

    uint firstOffset = ReadU32(bytes, 4);
    if (firstOffset < 4 || (firstOffset & 3) != 0 || firstOffset > declaredBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(firstOffset / 4));
    var offsets = new uint[count];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < firstOffset || relative > declaredBytes)
            throw new InvalidDataException("record offset outside payload");
        offsets[index] = relative;
    }
    return offsets;
}

var offsets = ReadRecordOffsets("ROM/27/76.DAT");
Console.WriteLine($"{offsets.Length} entries; record 0 at offset 0x{4 + offsets[0]:X}");
// 326 entries; record 0 at offset 0x51C
```

The parser reports 326 entries for `ROM/27/76.DAT`; its record 0 begins at file offset `0x51C`.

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

The routines below are the container operations and the localized resource-id path, read from the December instructions:

- `0x1008A8C0` takes two unsigned 16-bit arguments. It resolves a resource id through `0x1025CC90`: a second argument in 1000 to 1299 selects table entry `109` plus `(second - 1000)`; otherwise a first argument of at least 256 selects table entry `110` plus `(first - 256)`; otherwise it selects table entry `107` plus the first argument. It queries the file size, allocates `size + 0x5DC` bytes, reads the DAT file into the buffer, calls `0x1008A980`, records the resource id, and returns the buffer.
- `0x1008A980` reads byte 3. When it is `0x10`, it XORs bytes from offset 4 up to, but not including, the supplied length with `0x80`, calls `0x1008A9C0`, and clears byte 3; any other value leaves the buffer unchanged.
- `0x1008A9C0` returns immediately without reading or changing the buffer.
- `0x10096340` takes a buffer pointer. For a null pointer it returns `-1`; otherwise it returns `(word at offset 4 - 4) >> 2`, the greatest valid record index.
- `0x10096310` takes a buffer pointer and a signed 16-bit index. It returns null for a negative index or an index greater than the value `0x10096340` returns; otherwise it returns the word at `buffer + 4 + 4 * index` added to `buffer + 4`, the selected record start.
- `0x1025CC20` selects one of four resource-id tables according to the language-mode argument and stores its address in a global pointer.
- `0x1025CC90` selects the language table through `0x1025CC20` and returns the 32-bit resource id at the requested index.

The zone-entry caller `0x10094280` invokes `0x1008A8C0` and stores the returned buffer in a global; `0x1008A8C0` also calls `0x101C61B0` to query the file size, `0x101C5E00` to read the DAT, and `0x103132FB` to allocate the buffer. No observed load path ties the other twelve offset-table file ids or `ROM/76/21.DAT` to these routines.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6124 | `ROM3/1/42.DAT` | 767108 | unknown |
| 6232 | `ROM/22/49.DAT` | 930692 | unknown |
| 7031 | `ROM/27/76.DAT` | 19076 | unknown |
| 33183 | `ROM/76/21.DAT` | 26024 | unknown |
| 55923 | `ROM/177/54.DAT` | 1151364 | unknown |
| 56068 | `ROM/178/0.DAT` | 1185156 | unknown |
| 56073 | `ROM/178/3.DAT` | 1410948 | unknown |
| 56096 | `ROM/167/88.DAT` | 2268292 | unknown |
| 56112 | `ROM/178/9.DAT` | 1472644 | unknown |
| 56319 | `ROM/178/97.DAT` | 949380 | unknown |
| 56349 | `ROM/178/127.DAT` | 964228 | unknown |
| 56450 | `ROM/179/100.DAT` | 976004 | unknown |
| 56516 | `ROM/180/38.DAT` | 2044804 | unknown |
| 85910 | `ROM9/6/16.DAT` | 1154948 | unknown |
| 85914 | `ROM9/6/20.DAT` | 1154948 | unknown |
<!-- xidats:generated:end files -->
