# `Misc_D4`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `12` files, ids `6180..85907` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 12 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 12 DAT files are grouped on this page because the catalogue classifies them by a leading `0xD4` byte. All 12 share a four-byte prefix: bytes 0 through 2 are an unsigned little-endian 24-bit value equal to the file size in bytes minus four, and byte 3 is `0x10`. In the current file copy nine files begin with `0xD4`; the other three begin with `0xD0`, `0x08` and `0x70`, while the four-byte prefix and the decoded table layout are the same in all 12. The catalogue's listed size differs from the current file copy for file ids `6301`, `6354` and `7035`; the prefix value matches the current file's length minus four in every file.

After the client's transform, the tail beginning at file offset 4 is a table of little-endian 32-bit offsets relative to offset 4. Each table entry points to the start of one variable-length record; entry 0 is also the table's byte length, so the table holds `entry[0] / 4` entries. The client routines `0x1008A980`, `0x10096340` and `0x10096310` implement the transform, the greatest valid record index and the indexed record pointer. The localized DAT loader `0x1008A8C0` allocates a buffer, fills it with a file selected from a localized resource id, and calls `0x1008A980` with the buffer and its byte length; it is called from `0x10094280` at `0x100951BB`. The catalogue records none of these 12 file ids as seen loaded, so which caller loads a particular file id and what the record payloads mean are unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6180 | ROM4/0/99.DAT | 704728 | 704724 | 7639 | 7638 | 0 | 0 |
| 6256 | ROM/22/73.DAT | 798936 | 798932 | 8736 | 8735 | 0 | 0 |
| 6298 | ROM2/13/72.DAT | 871896 | 871892 | 11470 | 11469 | 0 | 0 |
| 6301 | ROM2/13/75.DAT | 712916 | 712912 | 7704 | 7703 | 0 | 0 |
| 6354 | ROM/23/43.DAT | 1437196 | 1437192 | 17451 | 17450 | 0 | 0 |
| 7035 | ROM/27/80.DAT | 73076 | 73072 | 4864 | 4863 | 0 | 0 |
| 55995 | ROM/177/104.DAT | 1430744 | 1430740 | 11637 | 11636 | 0 | 0 |
| 56027 | ROM/167/45.DAT | 1153752 | 1153748 | 7263 | 7262 | 0 | 0 |
| 56033 | ROM/177/112.DAT | 1181144 | 1181140 | 7685 | 7684 | 0 | 0 |
| 56046 | ROM/177/121.DAT | 1177304 | 1177300 | 7638 | 7637 | 0 | 0 |
| 56067 | ROM/177/127.DAT | 1184216 | 1184212 | 7710 | 7709 | 0 | 0 |
| 85907 | ROM9/6/13.DAT | 1251288 | 1251284 | 7819 | 7818 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct MiscD4FilePrefix {
    uint8_t storedFileLengthMinus4[3]; // +0x00: little-endian 24-bit file size minus 4
    uint8_t descrambleMarker;          // +0x03: 0x10 triggers the XOR transform
};
#pragma pack(pop)
// After decoding, the tail at file offset 4 is:
// uint32_t recordOffsets[recordCount]; // recordCount = recordOffsets[0] / 4; each entry is relative to file offset 4
// uint8_t recordBytes[...];            // record i at 4 + recordOffsets[i]; ends at the next entry, last at end of file
```

## Fields

### storedFileLengthMinus4

Three bytes at file offset 0, interpreted as an unsigned little-endian 24-bit integer. In all 12 files the value equals the file length in bytes minus four. The three listed readers never read these bytes: `0x1008A980` reads byte 3 and uses the caller-supplied buffer length, while `0x10096340` and `0x10096310` read the table beginning at offset 4. Their purpose is unverified. The census lists the 12 distinct byte triples, one per file.

### descrambleMarker

Byte 3. `0x1008A980` reads this byte. When the value is `0x10`, the routine XORs every byte from offset 4 up to the supplied buffer length minus one with `0x80` (the loop runs no iterations when the length is four or less), calls a routine that returns immediately, and then sets byte 3 to zero. Any other value, zero included, skips the XOR and leaves byte 3 unchanged. It is `0x10` in all 12 files. The census reports the constant value.

### recordOffsets

The decoded offset table at file offset 4. Entry 0 is a little-endian 32-bit byte length of the table and also the relative offset of record 0; the table has `entry[0] / 4` entries. `0x10096340` returns `(entry[0] - 4) >> 2` for a non-null buffer, the greatest valid index, and -1 for a null buffer. `0x10096310` takes a signed 16-bit index; it returns null for a negative index or one greater than the value from `0x10096340`, and otherwise reads that entry and returns the buffer address plus 4 plus the entry. Across all 12 files the table holds 107,616 entries, 4,864 to 17,451 per file, and the entries increase strictly in every file.

### recordBytes

The bytes after the offset table in the decoded tail. Record `i` begins at file offset `4 + recordOffsets[i]`; every record except the last ends where the next entry begins, and the last ends at the end of the file. Across all 12 files record spans range from 2 to 1,470 bytes with 509 distinct lengths, and each file's last record spans from 5 to 633 bytes. No listed reader reads the record bytes: `0x10096310` returns only a pointer to a record's first byte, and neither `0x10096340` nor `0x1008A980` inspects records. What the record bytes encode is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`12` of `12` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscD4FilePrefix` | once at file offset 0 | 12 | 12 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `storedFileLengthMinus4` | `uint8_t[3]` | +0x00 | small set (12 values) | `08EE15` ×1, `701D01` ×1, `D0E00A` ×1, `D40512` ×1, `D41112` ×1, `D41713` ×1, `D4300C` ×1, `D44D0D` ×1, `D49A11` ×1, `D4C00A` ×1, `D4D415` ×1, `D4F611` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `storedFileLengthMinus4` | `MiscD4FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscD4FilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the file as bytes. For the files on this page byte 3 is `0x10`: XOR every byte from offset 4 through the end of the file with `0x80` and set byte 3 to zero. Then read the first little-endian `uint32_t` at offset 4; it is the table's byte length and also the relative offset of the first record. The number of table entries is that value divided by four. Entry `i` is at offset `4 + 4*i`, and record `i` starts at file offset `4 + entry[i]`. A record ends where the next entry starts; the last record runs to the end of the file. No padding or compression is applied.

The example below decodes `ROM4/0/99.DAT` from the install copy (7,639 records; first record 455 bytes, last record 45 bytes) and checks that the table and offsets fit the file.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] data = File.ReadAllBytes("ROM4/0/99.DAT");
if (data.Length < 8) throw new InvalidDataException("file too short");
if (data[3] == 0x10)
{
    for (int i = 4; i < data.Length; i++) data[i] ^= 0x80;
    data[3] = 0;
}
uint tableBytes = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4, 4));
if (tableBytes == 0 || tableBytes % 4 != 0 || 4L + tableBytes > data.Length)
    throw new InvalidDataException("invalid offset table length");
int count = checked((int)(tableBytes / 4));
var offsets = new uint[count];
for (int i = 0; i < count; i++)
    offsets[i] = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4 + 4 * i, 4));
for (int i = 0; i < count; i++)
{
    long start = offsets[i];
    long limit = i + 1 < count ? offsets[i + 1] : (long)data.Length - 4;
    if (start < tableBytes || start >= limit || limit > data.Length - 4L)
        throw new InvalidDataException("offset table out of order or outside the file");
}
Console.WriteLine($"{count} records; first {offsets[1] - offsets[0]} bytes, last {data.Length - 4L - offsets[count - 1]} bytes");
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

- `0x1008A980` checks byte 3; when it is `0x10`, it XORs each byte from offset 4 up to the supplied buffer length minus one with `0x80`, calls a routine that returns immediately, and clears byte 3; any other value skips the transform and leaves byte 3 unchanged.
- `0x10096340` returns -1 for a null buffer; otherwise it reads the 32-bit little-endian word at offset 4 and returns `(word - 4) >> 2`, the greatest valid index.
- `0x10096310` returns null for a negative signed 16-bit index or one greater than the value from `0x10096340`; otherwise it reads the selected table entry and returns the buffer address plus 4 plus that entry. It returns a pointer only, not a length.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6180 | `ROM4/0/99.DAT` | 704728 | unknown |
| 6256 | `ROM/22/73.DAT` | 798936 | unknown |
| 6298 | `ROM2/13/72.DAT` | 871896 | unknown |
| 6301 | `ROM2/13/75.DAT` | 712920 | unknown |
| 6354 | `ROM/23/43.DAT` | 1437144 | unknown |
| 7035 | `ROM/27/80.DAT` | 73176 | unknown |
| 55995 | `ROM/177/104.DAT` | 1430744 | unknown |
| 56027 | `ROM/167/45.DAT` | 1153752 | unknown |
| 56033 | `ROM/177/112.DAT` | 1181144 | unknown |
| 56046 | `ROM/177/121.DAT` | 1177304 | unknown |
| 56067 | `ROM/177/127.DAT` | 1184216 | unknown |
| 85907 | `ROM9/6/13.DAT` | 1251288 | unknown |
<!-- xidats:generated:end files -->
