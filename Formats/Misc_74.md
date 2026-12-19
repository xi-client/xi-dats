# `Misc_74`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `13` files, ids `6149..86208` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 13 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 13 files share a four-byte prefix and an XOR-obscured offset-table container also described under [Dialog](Dialog.md). The page name is one catalogue group whose key begins with `0x74`; in the December files the leading byte is `0x74` in 11 files and `0x70` in the other two (`ROM2/13/64.DAT` and `ROM/281/89.DAT`). In every file that byte is the low byte of the three-byte payload length, not a format identifier. The cached catalogue lists those two files four bytes larger than the December files (`828,536` against `828,532` and `868,728` against `868,724`), and their stored counts match their December lengths. Every file has the same four-byte header and decoding: byte 3 is the `0x10` marker, and `0x1008A980` XORs every byte from offset 4 to the end of the supplied buffer with `0x80` before the offset table is read. The decoded records contain localized message text in Japanese, English, German and French with inline control bytes; the control-byte grammar and the meaning of the records are unverified.

The loader at `0x1008A8C0` maps a 16-bit zone number and a 16-bit override to a resource id through the active language table returned by `0x1025CC90`. For the Japanese table, entry `0x6B` is `6120`; when the override is outside `1000..1299` and the zone is below `256`, the formula returns `6120 + zone`, which selects ids `6149`, `6174`, `6254`, `6280`, `6306` and `6307` for zone numbers `29`, `54`, `134`, `160`, `186` and `187`. The event-message loader `0x100AE2D0` uses the same entry for message numbers below `256`, so the same six ids are what it computes for message numbers `29`, `54`, `134`, `160`, `186` and `187`. For the English table, entry `0x6D` is `68511`; override `1010` in `0x1008A8C0` and message number `2010` in `0x100AE2D0` would both produce id `68521`. For the French table, entry `0x6D` is `86191`; override `1017` in `0x1008A8C0` and message number `2017` in `0x100AE2D0` would both produce id `86208`. No recorded request confirms either path. The selector for ids `55889`, `55916`, `56300`, `56378` and `56396` is **unverified**. The catalogue marks none of the 13 files as seen loaded; that does not show they are never loaded.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6149 | ROM3/1/67.DAT | 722040 | 722036 | 7805 | 7804 | 0 | 0 |
| 6174 | ROM4/0/93.DAT | 856440 | 856436 | 10181 | 10180 | 0 | 0 |
| 6254 | ROM2/13/59.DAT | 693112 | 693108 | 7398 | 7397 | 0 | 0 |
| 6280 | ROM2/13/64.DAT | 828532 | 828528 | 10642 | 10641 | 0 | 0 |
| 6306 | ROM2/13/77.DAT | 693112 | 693108 | 7398 | 7397 | 0 | 0 |
| 6307 | ROM2/13/78.DAT | 693112 | 693108 | 7398 | 7397 | 0 | 0 |
| 55889 | ROM/177/20.DAT | 1251704 | 1251700 | 8713 | 8712 | 0 | 0 |
| 55916 | ROM/177/47.DAT | 1323640 | 1323636 | 9599 | 9598 | 0 | 0 |
| 56300 | ROM/178/78.DAT | 1024632 | 1024628 | 8092 | 8091 | 0 | 0 |
| 56378 | ROM/179/28.DAT | 950136 | 950132 | 7515 | 7514 | 0 | 0 |
| 56396 | ROM/179/46.DAT | 1344120 | 1344116 | 12713 | 12712 | 0 | 0 |
| 68521 | ROM/281/89.DAT | 868724 | 868720 | 7446 | 7445 | 0 | 0 |
| 86208 | ROM9/6/38.DAT | 1027448 | 1027444 | 7783 | 7782 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
struct Misc74FileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit payload byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 on disk, cleared after XOR decode
};
```

The four-byte prefix is followed by a variable-length table of little-endian record-start offsets and then the concatenated record bytes. The table is variable-length, so the generated census below describes only the fixed prefix; the parsing section describes the tail. Let `B` be file offset `4`. After decoding, the first little-endian `uint32_t` at `B` is both the byte length of the offset table and the first record's relative offset, so the table holds `firstOffset / 4` entries. Entry `i` sits at `B + 4 * i` and its value is relative to `B`, so record `i` begins at `B + recordStartOffsets[i]`. The final record has no following entry and its span runs to the end of the payload.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, read as an unsigned little-endian 24-bit value, give the number of bytes after the four-byte prefix. The equality `payloadByteCountLe = fileBytes - 4` holds in all 13 files. The leading byte is therefore a length residue, not a record size or type code. The listed December readers never read these three bytes as a count: `0x1008A8C0` and `0x100AE2D0` obtain the length from the file service, `0x1008A980` uses the supplied length as its loop bound and reads only byte `3`, `0x10096340` and `0x10096310` start at offset `4`, `0x10096500` passes the current buffer pointer without reading the prefix, `0x100AE3C0` copies the completion byte count into a new buffer, and `0x1025CC20` and `0x1025CC90` read only the language resource-id tables. Whether another client path consults the stored value is unverified.

### descrambleMarker

The byte at offset `3` is `0x10` in all 13 files. `0x1008A980` reads this byte at `0x1008A985`; when it is `0x10`, the routine XORs every byte from offset `4` up to the supplied buffer length minus one with `0x80`, calls the no-operation routine `0x1008A9C0`, and writes zero back to offset `3`. Any other marker value leaves the buffer unchanged. This is reversible byte obfuscation, not compression. The table routines `0x10096340` and `0x10096310` use the decoded buffer and do not inspect this byte; `0x1008A8C0` and `0x100AE270` pass the buffer to `0x1008A980`, and `0x100AE3C0` copies the read bytes before decoding.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`13` of `13` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc74FileHeader` | once at file offset 0 | 13 | 13 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (11 values) | `70410D` ×1, `70A40C` ×1, `74040B` ×1, `74110D` ×1, `741913` ×1, `743214` ×1, `747F0E` ×1, `748214` ×1, `74930A` ×3, `74A20F` ×1, `74AD0F` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc74FileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc74FileHeader` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10096310`, `0x10096340`, `0x10096500`, `0x100AE270`, `0x100AE2D0`, `0x100AE3C0`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x100AE3C0` at 0x100AE409, 0x100AE411.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the whole file and decode the four-byte prefix. The little-endian 24-bit count in bytes 0 to 2 must equal the file length minus four, and byte 3 must be `0x10` (or zero in an already-decoded buffer). When byte 3 is `0x10`, XOR every byte from offset 4 to the end of the file with `0x80` and set byte 3 to zero, matching `0x1008A980`. Read the first decoded little-endian `uint32_t` at offset 4 as `firstOffset`: it is both the byte length of the offset table and the first record's offset relative to offset 4. The table holds `firstOffset / 4` entries at file offsets `4 + 4 * i`; entry `i` is relative to offset 4, so record `i` starts at file offset `4 + entry[i]`. The accessor at `0x10096310` returns that start pointer without computing a record length or checking offset order, and `0x10096340` returns `(firstOffset - 4) >> 2`, the greatest valid zero-based index.

In these 13 files every table entry lies at or after the table and inside the payload, and the entries increase strictly. The byte spans from each entry to the next entry, with the last running to end-of-file, range from 2 to 1,470 bytes and none is empty. The decoded record bytes contain localized Japanese, English, German and French text with inline control bytes; the text consumer and control-byte grammar are outside this container and unverified.

The C# program below parses `ROM3/1/67.DAT`, applies the descramble, validates the table bounds, and reports the table entry count and record-0 start.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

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
        throw new InvalidDataException("unsupported descramble marker");

    uint firstOffset = ReadU32(bytes, 4);
    if (firstOffset < 4 || (firstOffset & 3) != 0 || firstOffset > declaredBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(firstOffset / 4));
    var offsets = new uint[count];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < firstOffset || relative >= declaredBytes)
            throw new InvalidDataException("record start is outside the payload");
        offsets[index] = relative;
    }
    return offsets;
}

var offsets = ReadRecordOffsets("ROM3/1/67.DAT");
Console.WriteLine(offsets.Length);   // 7805
Console.WriteLine(4 + offsets[0]);  // 31224
```

For `ROM3/1/67.DAT` the file is 722,040 bytes, the prefix's payload count is 722,036, the decoded first offset is 31,220, the table holds 7,805 entries, and record 0 begins at file offset 31,224. Across all 13 files the tables hold 112,683 entries in total.

## Readers

The routines below implement the container operations and the localized resource-id path, as read from the December instructions:

- `0x1008A8C0` takes a 16-bit zone number and a 16-bit override. An override in `1000..1299` selects language-table entry `0x6D` plus `override - 1000`; otherwise a zone below `256` selects entry `0x6B` plus the zone, and a zone of `256` or more selects entry `0x6E` plus `zone - 256`. It resolves the id through `0x1025CC90`, queries the file size, allocates `size + 0x5DC` bytes, reads the DAT file, calls `0x1008A980`, records the resource id, and returns the buffer, or null when the resource is absent.
- `0x1008A980` reads byte 3 of the buffer. When it is `0x10`, it XORs bytes from offset 4 up to, but not including, the supplied buffer length with `0x80`, calls `0x1008A9C0`, and clears byte 3; any other value leaves the buffer unchanged.
- `0x1008A9C0` returns immediately without accessing the buffer.
- `0x10096340` takes a buffer pointer; for a null pointer it returns `-1`, otherwise it returns `(word at offset 4 - 4) >> 2`, the greatest valid record index.
- `0x10096310` takes a buffer pointer and a signed 16-bit index. It returns null for a negative index or an index greater than the value from `0x10096340`; otherwise it returns the table entry at `buffer + 4 + 4 * index` added to `buffer + 4`, the selected record start.
- `0x10096500` takes an index and calls `0x10096310` with the client's stored current zone-message buffer and that index, returning the selected record pointer.
- `0x100AE2D0` takes a 16-bit event-message number. A number of `2000` or more selects entry `0x6D` plus `number - 2000`; `1000..1999` selects entry `0x6C` plus `number - 1000`; `256..999` selects entry `0x6E` plus `number - 256`; and a number below `256` selects entry `0x6B` plus the number. If the computed id matches the current zone-message id, it reuses that buffer; otherwise it queues an asynchronous read of the id whose completion callback is `0x100AE3C0`.
- `0x100AE3C0` is that completion callback. On a non-negative read length it allocates `length + 0x5DC` bytes, copies the completed read into the new buffer, sets the completion status to `1`, and stores the new buffer; on error it sets the status to `0xFF`. It does not decode the bytes.
- `0x100AE270` requests the event-message file through `0x100AE2D0`, polls the read status, and when the status is `1` calls `0x1008A980` with the event-message buffer and its completion length; it returns true for status `1` or `2` and false when the request fails.
- `0x1025CC20` selects one of four language resource-id tables according to its argument and stores the table address in a global pointer.
- `0x1025CC90` derives the active language mode, calls `0x1025CC20` to select the table, and returns the 32-bit resource id at the requested index.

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
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6149 | `ROM3/1/67.DAT` | 722040 | unknown |
| 6174 | `ROM4/0/93.DAT` | 856440 | unknown |
| 6254 | `ROM2/13/59.DAT` | 693112 | unknown |
| 6280 | `ROM2/13/64.DAT` | 828536 | unknown |
| 6306 | `ROM2/13/77.DAT` | 693112 | unknown |
| 6307 | `ROM2/13/78.DAT` | 693112 | unknown |
| 55889 | `ROM/177/20.DAT` | 1251704 | unknown |
| 55916 | `ROM/177/47.DAT` | 1323640 | unknown |
| 56300 | `ROM/178/78.DAT` | 1024632 | unknown |
| 56378 | `ROM/179/28.DAT` | 950136 | unknown |
| 56396 | `ROM/179/46.DAT` | 1344120 | unknown |
| 68521 | `ROM/281/89.DAT` | 868728 | unknown |
| 86208 | `ROM9/6/38.DAT` | 1027448 | unknown |
<!-- xidats:generated:end files -->
