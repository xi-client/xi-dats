# `Misc_F8`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `18` files, ids `6245..85316` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 18 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

This page groups 18 files whose first byte is `0xF8`. That byte is the low byte of a three-byte
little-endian count of the payload after the four-byte prefix, not a separate format identifier:
the count equals the file length minus four in all 18 files. Every file then holds the same
offset-table container documented for the localized message resources: a four-byte prefix, an
XOR-encoded table of little-endian record-start offsets, and XOR-encoded record bytes. After
decoding, the records contain Shift-JIS text with inline control bytes.

No September loader that selects these file ids is established, and no client load of them is
recorded; their game purpose, the request that reads them, and the meaning of the inline control
bytes remain unverified. The container transform and accessors below are documented from the
September routines that implement them, independently of that missing load path.

## Layout

| Layout parameter | Bytes |
|---|---:|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct MiscF8Header {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian byte count of everything after the prefix
    uint8_t descrambleMarker;      // +0x03: 0x10 on disk, cleared after XOR decoding
};
#pragma pack(pop)
// Variable tail at +0x04, after XOR decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian, relative to the address at file offset 4
// uint8_t recordBytes[...];
```

## Fields

### `payloadByteCountLe`

The three bytes at offsets `0..2`, read little-endian, equal the number of bytes after the
four-byte prefix; this equality holds in all 18 files. Because the first byte is always the low
byte of that count, the page name's `0xF8` identifies a length residue, not a type code. The census
finds 18 distinct three-byte values and element values from `0` to `253` (`0xFD`).

No listed reader reads these three bytes as a count: `0x1008A890` tests only byte 3 and receives
the buffer length from its caller, while `0x10096250` and `0x10096220` start at offset `4`. The
parser uses the equality as an input consistency check.

### `descrambleMarker`

The byte at offset `3` is `16 (0x10)` in all 18 files. September `0x1008A890` reads it at
`0x1008A895`: when it is `0x10`, the routine XORs every byte from offset `4` to the supplied length
with `0x80`, then writes zero back to offset `3`. Any other value leaves the buffer unchanged. This
is reversible byte obfuscation, not compression.

### `recordStartOffsets`

A variable-length array of little-endian `uint32_t` values in the decoded tail, beginning at file
offset `4`. The first entry is the byte length of the table, so the table holds `firstOffset / 4`
entries and describes that many records. Every entry is a byte offset relative to the address at
file offset `4`. `0x10096250` reads the first entry and returns `(firstOffset - 4) / 4`, the
greatest valid record index; a null buffer returns `-1`. `0x10096220` rejects a negative signed
16-bit index or an index above that result, reads the selected entry, and returns `file + 4 + entry`.

Decoding all 18 files yields `171,537` entries. Every table length is a positive multiple of four,
every entry lies inside its file's record area, and every successive entry is strictly greater than
its predecessor; the first offsets range from `29,188` to `50,404`. These checks cover the complete
variable tail, in addition to the fixed-prefix census.

### `recordBytes`

The byte spans after the decoded offset table. Record `i` begins at
`file + 4 + recordStartOffsets[i]`; the next entry gives its end, and the last record runs to the
end of the file. Two files contain a record of `2` bytes; the longest record is `1,479` bytes.
`0x10096220` returns a pointer to the selected record bytes, and `0x1008A890` descrambles them
together with the table when the marker is `0x10`.

The decoded spans in these files contain Shift-JIS text plus inline control bytes. The client code
that consumes these records and the meaning of the control bytes are unverified here; the container
parser below returns the byte spans without interpreting them.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`18` of `18` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscF8Header` | once at file offset 0 | 18 | 18 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | widely variable | 18 distinct; element values 0 .. 253 (0xFD); most common `F80012` ×1, `F80313` ×1, `F80517` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `MiscF8Header` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscF8Header` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix without descrambling it. When byte `3` is `0x10`, XOR every byte from
offset `4` to the end of the file with `0x80` and clear the marker in memory, matching
`0x1008A890`. Read `firstOffset` as a little-endian 32-bit value at offset `4` after decoding; the
table has `firstOffset / 4` entries. Entry `i` at offset `4 + 4*i` is relative to the address at
offset `4`, so record `i` starts at absolute file position `4 + entry`. The next entry bounds it,
and the final record ends at the file length.

For `ROM2/13/56.DAT`, the prefix's payload byte count is `897,784` and the file is `897,788`
bytes. After XOR decoding, the first table entry is `47,416`, so there are `11,854` offset entries
and the first record starts at absolute file offset `47,420`. The file yields `11,854` non-empty
records.

This C# program parses the container and returns the record spans:

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> ReadMiscF8(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("payload byte count does not match file");

    if (bytes[3] == 0x10)
    {
        for (int at = 4; at < bytes.Length; ++at)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= bytes.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var starts = new int[count + 1];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= bytes.Length - 4)
            throw new InvalidDataException("record offset outside record area");
        starts[index] = checked(4 + (int)relative);
        if (index > 0 && starts[index] <= starts[index - 1])
            throw new InvalidDataException("record offsets are not increasing");
    }
    starts[count] = bytes.Length;

    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int index = 0; index < count; ++index)
        records.Add(bytes.AsMemory(starts[index], starts[index + 1] - starts[index]));
    return records;
}

Console.WriteLine(ReadMiscF8(args[0]).Count);
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

- `0x1008A890` checks the descramble marker, XORs bytes after the four-byte prefix, and clears the
  marker.
- `0x10096250` derives the greatest valid record index from the first decoded offset; a null buffer
  returns `-1`.
- `0x10096220` bounds-checks a signed 16-bit record index and returns the corresponding record
  pointer.

These are the generic container routines. No listed reader is tied to a load of these 18 file ids,
so the loader and load timing remain unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6245 | `ROM2/13/56.DAT` | 897788 | unknown |
| 6281 | `ROM/22/98.DAT` | 727036 | unknown |
| 6325 | `ROM2/13/83.DAT` | 884476 | unknown |
| 55890 | `ROM/177/21.DAT` | 1246204 | unknown |
| 55895 | `ROM/177/26.DAT` | 1179900 | unknown |
| 55899 | `ROM/177/30.DAT` | 1164796 | unknown |
| 55913 | `ROM/177/44.DAT` | 1244668 | unknown |
| 55983 | `ROM/167/14.DAT` | 1508860 | unknown |
| 56032 | `ROM/167/49.DAT` | 1357820 | unknown |
| 56081 | `ROM/167/74.DAT` | 1296380 | unknown |
| 56086 | `ROM/167/79.DAT` | 1152508 | unknown |
| 56293 | `ROM/178/71.DAT` | 970492 | unknown |
| 56310 | `ROM/178/88.DAT` | 1026300 | unknown |
| 56403 | `ROM/179/53.DAT` | 1308924 | unknown |
| 56411 | `ROM/179/61.DAT` | 1355516 | unknown |
| 56415 | `ROM/179/65.DAT` | 1237244 | unknown |
| 56421 | `ROM/179/71.DAT` | 1073148 | unknown |
| 85316 | `ROM/315/106.DAT` | 760828 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 37f4afd35d0c4b185fc922bd6794dd6e9bee28879900724b85600b577da892f2 -->
