# `Misc_1C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `12` files, ids `6164..85318` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 12 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 13 files use a four-byte header and a decoded offset-table container. The page name collects files that once shared first byte `0x1C`; the first byte is the low byte of the three-byte payload length, not a type code, and it is `0x18`, `0x34`, or `0x14` in several of the current files.

The localized-resource loader at `0x1008A8C0` chooses a resource id from the active language's resource-id table through `0x1025CC90`. For a zone argument below `256` it adds the zone to entry `0x6B`; for a zone of `256` or more it adds the zone minus `256` to entry `0x6E`; and for a second argument in `1000..1299` it adds that argument minus `1000` to entry `0x6D`. In the table at `0x1038BBD0` (selected by `0x1025CC20` for the language state that uses it), entry `0x6B` at `0x1038BD7C` is `6120`, entry `0x6E` at `0x1038BD88` is `85291`, entry `0x6D` at `0x1038BD84` is `68211`, and entry `0x6C` at `0x1038BD80` is `57913`. That formula selects ids `6164`, `6168`, `6235`, `6271`, `6274`, `6358`, and `85318` for zone numbers `44`, `48`, `115`, `151`, `154`, `238`, and `283` respectively. The loader obtains the file size, reads the complete file, and calls `0x1008A980` to decode it.

The event-message request at `0x100AE2D0` maps a 16-bit message number to a resource id: below `256` it uses entry `0x6B` plus the number; from `256` to `999` it uses entry `0x6E` plus the number minus `256`; from `1000` to `1999` it uses entry `0x6C` plus the number minus `1000`; and from `2000` up it uses entry `0x6D` plus the number minus `2000`. Message number `1000` therefore selects file `57913` in the table above. `0x100AE270` waits for such a read and calls `0x1008A980` on a newly loaded buffer, while `0x100AE3C0` copies a completed read buffer using the completion count without interpreting its contents.

The selector for the remaining files (`55972`, `56306`, `56332`, `56369`, and `56477`) is unverified. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The binary layout and decoding below were checked against every one of the 13 files.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6164 | ROM3/1/82.DAT | 711712 | 711708 | 7604 | 7603 | 0 | 0 |
| 6168 | ROM4/0/87.DAT | 762140 | 762136 | 8259 | 8258 | 0 | 0 |
| 6235 | ROM/22/52.DAT | 947768 | 947764 | 12533 | 12532 | 0 | 0 |
| 6271 | ROM/22/88.DAT | 770332 | 770328 | 8349 | 8348 | 0 | 0 |
| 6274 | ROM2/13/62.DAT | 704544 | 704540 | 7548 | 7547 | 0 | 0 |
| 6358 | ROM/23/47.DAT | 1560344 | 1560340 | 17732 | 17731 | 0 | 0 |
| 55972 | ROM/167/5.DAT | 1490208 | 1490204 | 12055 | 12054 | 0 | 0 |
| 56306 | ROM/178/84.DAT | 959776 | 959772 | 7634 | 7633 | 0 | 0 |
| 56332 | ROM/178/110.DAT | 935200 | 935196 | 7280 | 7279 | 0 | 0 |
| 56369 | ROM/179/19.DAT | 1165344 | 1165340 | 9542 | 9541 | 0 | 0 |
| 56477 | ROM/179/127.DAT | 1156896 | 1156892 | 10505 | 10504 | 0 | 0 |
| 57913 | ROM/186/103.DAT | 1279520 | 1279516 | 16331 | 16330 | 0 | 0 |
| 85318 | ROM/374/97.DAT | 703772 | 703768 | 7484 | 7483 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc1CFileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 in the stored files
};
#pragma pack(pop)
// Variable tail at +0x04, after decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, interpreted little-endian, give the number of bytes after the four-byte prefix; this equals file length minus four in all 13 files. The leading `0x1C` that named the page is only the low byte of this count, not a record size or type code; the census below contains 13 distinct three-byte patterns, each occurring once.

None of the listed readers interprets these three bytes as a length: `0x1008A8C0` obtains the byte count from the file service and passes it to `0x1008A980`, which uses only the supplied count as its XOR loop bound; `0x10096340` and `0x10096310` start at offset `4`; `0x100AE2D0` obtains the size from the file service; and `0x100AE3C0` copies the whole buffer using the completion count. The parser below uses the length equality only as an input consistency check.

### descrambleMarker

The byte at offset `3` is `0x10` in all 13 files. `0x1008A980` reads this byte at `+0x3`; only value `0x10` enters its XOR loop, which XORs every byte from offset `4` to the supplied file length with `0x80`, calls the no-operation routine at `0x1008A9C0`, and writes zero back to offset `3`. Other marker values leave the buffer unchanged. This is reversible byte obfuscation, not compression.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`13` of `13` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc1CFileHeader` | once at file offset 0 | 13 | 13 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (13 values) | `14CF17` ×1, `18A10B` ×1, `18BD0A` ×1, `18C10B` ×1, `1C450E` ×1, `1C8613` ×1, `1CA50E` ×1, `1CA711` ×1, `1CBD16` ×1, `1CC00A` ×1, `1CC811` ×1, `1CDC0A` ×1, `34760E` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc1CFileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc1CFileHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read bytes `0..3` unchanged. If byte `3` is `0x10`, XOR every remaining byte with `0x80` and clear that marker in memory, matching `0x1008A980`. Read the first little-endian 32-bit word at offset `4` as `firstOffset`; it is both the offset-table byte length and the first record's relative offset from offset `4`. Read `firstOffset / 4` little-endian 32-bit offsets from offset `4`. Record `i` begins at `4 + entry_i`; the next entry ends its byte span, and the final span ends at the file length. Entry `0` is relative offset `firstOffset` and starts the first record just after the table.

This C# program parses a real file such as `ROM3/1/82.DAT`. It validates the prefix, decodes the table, and returns each record as a byte span without assigning meaning to its contents.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> DecodeMisc1C(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or offset table");

    uint payloadBytes = checked((uint)(bytes.Length - 4));
    uint declaredBytes = (uint)(bytes[0] | (bytes[1] << 8) | (bytes[2] << 16));
    if (declaredBytes != payloadBytes)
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
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int recordCount = checked((int)(tableBytes / 4));
    var records = new List<ReadOnlyMemory<byte>>(recordCount);
    for (int index = 0; index < recordCount; ++index)
    {
        uint start = ReadU32(bytes, 4 + index * 4);
        uint end = index + 1 < recordCount
            ? ReadU32(bytes, 4 + (index + 1) * 4)
            : payloadBytes;
        if (index == 0 && start != tableBytes)
            throw new InvalidDataException("first record does not follow the table");
        if (start < tableBytes || start >= payloadBytes ||
            end <= start || end > payloadBytes)
            throw new InvalidDataException("record offset outside file or out of order");

        int fileStart = checked(4 + (int)start);
        int fileEnd = checked(4 + (int)end);
        records.Add(bytes.AsMemory(fileStart, fileEnd - fileStart));
    }
    return records;
}

Console.WriteLine(DecodeMisc1C(args[0]).Count); // 7604 for ROM3/1/82.DAT
```

For `ROM3/1/82.DAT`, the file is `711,712` bytes, the declared payload count is `711,708`, the decoded first offset is `30,416`, and there are `7,604` offset entries; the first record starts at absolute file offset `30,420`. The parser was exercised over all 13 files, yielding `132,856` records with no size or offset validation failures; record spans range from `4` to `1,479` bytes.

## Readers

- `0x1008A8C0` selects a localized resource id from the active language table, obtains the file size, reads the complete file, and calls the descrambler.
- `0x1008A980` checks the marker, XORs the tail when it is `0x10`, calls `0x1008A9C0`, and clears the marker.
- `0x1008A9C0` returns without accessing the buffer.
- `0x10096340` returns the greatest valid record index from the decoded first offset, or `-1` for a null buffer.
- `0x10096310` checks a signed 16-bit record index and returns the pointer selected by the offset table.
- `0x10096500` resolves a record index through the current localized buffer using `0x10096310`.
- `0x100AE2D0` maps an event-message number to a localized resource and reuses a matching buffer or queues a file read.
- `0x100AE3C0` copies a completed event-message read into its allocated buffer without interpreting fields.
- `0x100AE270` waits for that read and descrambles a newly loaded buffer; an already cached buffer is reused.
- `0x1025CC20` selects the active language's resource-id table.
- `0x1025CC90` selects that table and reads the requested resource-id entry.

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
| 6164 | `ROM3/1/82.DAT` | 711712 | mapped |
| 6168 | `ROM4/0/87.DAT` | 762140 | mapped |
| 6235 | `ROM/22/52.DAT` | 947768 | mapped |
| 6271 | `ROM/22/88.DAT` | 770332 | mapped |
| 6274 | `ROM2/13/62.DAT` | 704544 | mapped |
| 6358 | `ROM/23/47.DAT` | 1560344 | mapped |
| 55972 | `ROM/167/5.DAT` | 1490208 | unknown |
| 56306 | `ROM/178/84.DAT` | 959776 | unknown |
| 56332 | `ROM/178/110.DAT` | 935200 | unknown |
| 56369 | `ROM/179/19.DAT` | 1165344 | unknown |
| 56477 | `ROM/179/127.DAT` | 1156896 | unknown |
| 57913 | `ROM/186/103.DAT` | 1279520 | fixed |
| 85318 | `ROM/374/97.DAT` | 703772 | mapped |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6164 | `ROM3/1/82.DAT` | 711712 | unknown |
| 6168 | `ROM4/0/87.DAT` | 762144 | unknown |
| 6235 | `ROM/22/52.DAT` | 947744 | unknown |
| 6271 | `ROM/22/88.DAT` | 770336 | unknown |
| 6358 | `ROM/23/47.DAT` | 1560352 | unknown |
| 55972 | `ROM/167/5.DAT` | 1490208 | unknown |
| 56306 | `ROM/178/84.DAT` | 959776 | unknown |
| 56332 | `ROM/178/110.DAT` | 935200 | unknown |
| 56369 | `ROM/179/19.DAT` | 1165344 | unknown |
| 56477 | `ROM/179/127.DAT` | 1156896 | unknown |
| 57913 | `ROM/186/103.DAT` | 1279520 | unknown |
| 85318 | `ROM/374/97.DAT` | 703776 | unknown |
<!-- xidats:generated:end files -->
