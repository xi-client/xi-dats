# `Misc_58`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `15` files, ids `6162..68515` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 15 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 15 files hold localized event-message text in the four-byte-prefix offset-table container also described under [Dialog](Dialog.md). The page name groups files whose catalogue header begins with `0x58`; that byte is the low byte of a three-byte payload count, not a separate type tag. In the December files the leading byte is `0x58` in ten files and `0x54` in five. All 15 files have the same four-byte prefix, the `0x10` descramble marker, and an XOR-decoded table of little-endian record offsets followed by record bytes. The decoded records show localized text in Japanese, German, French, and English.

During zone entry, `0x1008A8C0` maps the zone and sub-zone numbers to a localized resource id, reads that DAT, and calls `0x1008A980` to decode the buffer; its caller `0x10094280` stores the result as the localized event-message buffer. `0x100AE2D0` maps an event-message file number to a localized resource id through the same boundary rules, reuses the cached zone buffer when the ids match, or queues a read completed by `0x100AE3C0`. For the Japanese resource table at `0x1038BBD0`, entry 107 at `0x1038BD7C` is `6120`; file numbers 42, 58, 59, 70, and 76 select ids `6162`, `6178`, `6179`, `6190`, and `6196` through the number-below-256 rule. For the English table at `0x1038B610`, entry 109 at `0x1038B7C4` is `68511`; event-message numbers 2003 and 2004, or localized numbers 1003 and 1004, select ids `68514` and `68515`. The selector that reaches the five German files and three French files is **unverified**. The catalogue records no seen load for these 15 ids; that does not show they are never loaded. The binary layout and decoding were checked against every file.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6162 | ROM3/1/80.DAT | 693336 | 693332 | 7404 | 7403 | 0 | 0 |
| 6178 | ROM4/0/97.DAT | 690264 | 690260 | 7360 | 7359 | 0 | 0 |
| 6179 | ROM4/0/98.DAT | 690264 | 690260 | 7360 | 7359 | 0 | 0 |
| 6190 | ROM4/0/109.DAT | 952412 | 952408 | 10446 | 10445 | 0 | 0 |
| 6196 | ROM4/0/115.DAT | 696412 | 696408 | 7453 | 7452 | 0 | 0 |
| 55981 | ROM/167/12.DAT | 1474396 | 1474392 | 11924 | 11923 | 0 | 0 |
| 56009 | ROM/167/31.DAT | 1184604 | 1184600 | 7688 | 7687 | 0 | 0 |
| 56019 | ROM/177/108.DAT | 1164892 | 1164888 | 7461 | 7460 | 0 | 0 |
| 56077 | ROM/178/6.DAT | 1356124 | 1356120 | 10606 | 10605 | 0 | 0 |
| 56101 | ROM/167/93.DAT | 1842524 | 1842520 | 13328 | 13327 | 2 | 0 |
| 56327 | ROM/178/105.DAT | 940636 | 940632 | 7344 | 7343 | 0 | 0 |
| 56360 | ROM/179/10.DAT | 947036 | 947032 | 7404 | 7403 | 0 | 0 |
| 56540 | ROM/180/62.DAT | 1015900 | 1015896 | 8114 | 8113 | 0 | 0 |
| 68514 | ROM/216/64.DAT | 830552 | 830548 | 7335 | 7334 | 0 | 0 |
| 68515 | ROM/216/65.DAT | 844888 | 844884 | 7430 | 7429 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

The fixed prefix is four bytes. It is followed by a variable-length table of little-endian record-start offsets and then the concatenated record bytes. Offsets are relative to the address at byte `4`. The first table word is also the table's byte length. Because the table is variable-length, the generated census describes only the fixed prefix; the parsing section describes the tail.

```cpp
struct Misc58FileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit payload byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 on disk, cleared after XOR decode
    // Variable tail from +0x04, after decoding:
    // uint32_t recordStartOffsets[firstOffset / 4]; // little-endian; entry 0 is firstOffset
    // uint8_t recordBytes[fileBytes - 4 - firstOffset];
};
```

There is no fixed-size record struct. Let `B` be the file address plus `4`, and let `firstOffset` be the decoded little-endian word at `B`. The offset table occupies `firstOffset` bytes from `B` and holds `firstOffset / 4` entries. Entry `0` equals `firstOffset`, the first record's relative offset; entry `i` sits at `B + 4 * i`. Record `i` begins at `B + entry[i]`; the next entry normally bounds its stored byte span, and the final span ends at EOF.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as an unsigned little-endian 24-bit value, give the number of bytes after the four-byte prefix. The value equals the file length minus four in all 15 files. The leading byte is therefore a length residue: `0x58` in ten files and `0x54` in five, which is why the catalogue grouped them under this page name. The census reports 14 distinct three-byte values; `54880A` is shared by two files and each of the other thirteen patterns occurs once.

The listed readers never read these three bytes as a count. `0x1008A8C0` and `0x100AE2D0` obtain the size from the file manager; `0x1008A980` uses the supplied length as its loop bound and reads only byte `3`; `0x10096340` and `0x10096310` start at offset `4`; `0x10096500` passes the buffer pointer without inspecting its prefix; and `0x100AE3C0` copies the complete buffer using the read-completion length. Whether another client path uses the stored value is unverified.

### descrambleMarker

The byte at offset `3` is `0x10` in all 15 files. `0x1008A980` reads this byte: when the value is `0x10`, the routine XORs every byte from offset `4` through the supplied buffer length with `0x80`, calls `0x1008A9C0` (which returns immediately without touching the buffer), and writes zero back to this byte. Any other marker value leaves the buffer unchanged. This is reversible byte obfuscation, not compression. The table routines `0x10096340` and `0x10096310` use the buffer after decoding and do not inspect the marker; `0x1008A8C0` and `0x100AE270` pass the buffer to `0x1008A980`, and `0x100AE3C0` copies the read bytes into a new buffer before decoding.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`15` of `15` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc58FileHeader` | once at file offset 0 | 15 | 15 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (14 values) | `54880A` ×2, `54940A` ×1, `54AC0C` ×1, `54E40C` ×1, `581312` ×1, `581D1C` ×1, `585A0E` ×1, `58730E` ×1, `587F16` ×1, `58800F` ×1, `58880E` ×1, `58A00A` ×1, `58B114` ×1, `58C611` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc58FileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc58FileHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The first four bytes stay intact. If byte `3` equals `0x10`, XOR every byte from offset `4` through end-of-file with `0x80`, matching `0x1008A980`; then clear byte `3`. Read the little-endian 32-bit word at offset `4` as `firstOffset`. It is both the byte length of the offset table and the first record's offset relative to byte `4`. The greatest valid record index is `(firstOffset - 4) / 4`, so the table holds `lastIndex + 1` start offsets, each at file offset `4 + 4 * index`. Record `i` begins at file offset `4 + offset[i]`; record `i + 1` starts at the next offset, and the final record runs to end-of-file.

Decoding all 15 files yields 128,657 table entries in total. Every first table word is a positive multiple of four, and every entry lies at or after the table and before end-of-file. Successive entries increase in every file except `ROM/167/93.DAT`, where entries 12585 and 12600 each descend; as in the client, no per-record length is stored and the reader returns only a start pointer. The stored spans contain localized text and inline control bytes; their text-control meaning is outside this container.

This C# parser reads `ROM3/1/80.DAT`, verifies the prefix and table, and returns each record as a byte span. It uses the same boundary arithmetic as the client and treats the final span as ending at EOF.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> DecodeMisc58(string path)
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
        throw new InvalidDataException("unsupported descramble marker");

    uint firstOffset = ReadU32(bytes, 4);
    if (firstOffset < 4 || (firstOffset & 3) != 0 || firstOffset > bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    int lastIndex = checked((int)((firstOffset - 4) / 4));
    var records = new List<ReadOnlyMemory<byte>>(lastIndex + 1);
    for (int index = 0; index <= lastIndex; ++index)
    {
        uint start = ReadU32(bytes, 4 + index * 4);
        uint end = index == lastIndex
            ? (uint)(bytes.Length - 4)
            : ReadU32(bytes, 4 + (index + 1) * 4);
        if (start < firstOffset || start >= bytes.Length - 4 ||
            end > bytes.Length - 4)
            throw new InvalidDataException("record offset outside file");
        int length = checked((int)(end - start));
        if (length < 0)
            throw new InvalidDataException("descending record offset");
        records.Add(bytes.AsMemory(checked(4 + (int)start), length));
    }
    return records;
}

Console.WriteLine(DecodeMisc58("ROM3/1/80.DAT").Count); // 7404
```

The parser returns all 7404 records from `ROM3/1/80.DAT`. Its descending-offset guard intentionally rejects the two descending entries in `ROM/167/93.DAT`; the retail accessor `0x10096310` performs no ordering check and returns the start pointer directly.

## Readers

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

- `0x1008A8C0` maps the supplied zone/sub-zone or localized number to a resource id through `0x1025CC90`, queries its size, allocates 1500 extra bytes, reads the DAT, calls `0x1008A980`, and records the resource id. Its caller `0x10094280` stores the returned buffer as the localized event-message buffer during zone entry.
- `0x1008A980` tests byte `3`; when it is `0x10`, it XORs bytes from offset `4` to the supplied length with `0x80`, calls `0x1008A9C0`, and clears byte `3`.
- `0x1008A9C0` returns without reading or changing the buffer; it preserves the retail no-op call inside the descramble path.
- `0x10096340` returns `(firstRecordOffset - 4) >> 2` from the word at offset `4`, or `-1` for a null header.
- `0x10096310` rejects a negative signed 16-bit index or one above the count, reads the selected offset, and returns the record address at offset `4` plus that offset.
- `0x10096500` is the category-8 message-record accessor; it passes the localized event-message buffer to `0x10096310`.
- `0x100AE2D0` maps an event-message file number to a localized resource id, reuses the cached zone buffer when the ids match, or queries its size and queues a read with callback `0x100AE3C0`.
- `0x100AE3C0` completes a read: on success it allocates `resultLen + 1500` bytes, copies the `resultLen` bytes, writes zero at `resultLen + 1`, frees the read buffer, sets the status byte to `1`, and stores the new buffer; on failure it reports an error, frees the buffer, and sets the status to `-1`.
- `0x100AE270` requests an event-message file, polls for completion, and calls `0x1008A980` when the status becomes `1`; the retail image contains no call, jump, or data pointer to it.
- `0x1025CC20` selects the localized resource-id table for language mode `0` through `3`.
- `0x1025CC90` selects the language table and returns its 32-bit resource id at the requested index.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6162 | `ROM3/1/80.DAT` | 693340 | unknown |
| 6178 | `ROM4/0/97.DAT` | 690268 | unknown |
| 6179 | `ROM4/0/98.DAT` | 690268 | unknown |
| 6190 | `ROM4/0/109.DAT` | 952412 | unknown |
| 6196 | `ROM4/0/115.DAT` | 696412 | unknown |
| 55981 | `ROM/167/12.DAT` | 1474396 | unknown |
| 56009 | `ROM/167/31.DAT` | 1184604 | unknown |
| 56019 | `ROM/177/108.DAT` | 1164892 | unknown |
| 56077 | `ROM/178/6.DAT` | 1356124 | unknown |
| 56101 | `ROM/167/93.DAT` | 1842524 | unknown |
| 56327 | `ROM/178/105.DAT` | 940636 | unknown |
| 56360 | `ROM/179/10.DAT` | 947036 | unknown |
| 56540 | `ROM/180/62.DAT` | 1015900 | unknown |
| 68514 | `ROM/216/64.DAT` | 830556 | unknown |
| 68515 | `ROM/216/65.DAT` | 844892 | unknown |
<!-- xidats:generated:end files -->
