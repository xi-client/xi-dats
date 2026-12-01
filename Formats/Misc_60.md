# `Misc_60`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `19` files, ids `6177..68537` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 19 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

This page groups 19 otherwise unclassified files whose first byte is `0x60`. In these files that byte is the low byte of a three-byte length value, so it does not identify a semantic file type by itself. Each file has a four-byte prefix, then an XOR-obfuscated offset table and variable-length record bytes. The current catalogue reports no loads for these 19 file ids. The generic September readers below handle buffers with this structure, but no route from these ids to those readers is verified; the files' game purpose, owning subsystem, loader, and load timing are unverified.

## Layout

| **header-size** | 4 |

```cpp
struct Misc60FilePrefix {
    uint8_t payloadByteCountLe[3];
    uint8_t descrambleMarker;
    // From offset 0x04: variable-length recordStartOffsets, then recordBytes.
};
```

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, interpreted as a little-endian integer, equal the file size minus four in all 19 files. The client never reads this field in `0x1008A890`, `0x10096250`, or `0x10096220`: `0x1008A890` receives the buffer length as an argument, and the table routines begin at offset `4`. Whether other code uses the stored value is unverified.

### descrambleMarker

The byte at offset `3` is `0x10` in all 19 files. `0x1008A890` reads it; when it is `0x10`, that routine XORs every byte from offset `4` to the supplied buffer length with `0x80`, then writes zero to offset `3`. `0x10096250` and `0x10096220` use the buffer after this transformation but do not inspect the marker.

### recordStartOffsets

This variable-length array of little-endian `uint32_t` values begins at offset `4`, after descrambling. Its first value is the table's byte length, which is four times the number of entries. `0x10096250` reads the first value and computes the greatest valid index as `(firstValue - 4) >> 2` (returning `-1` for a null buffer). `0x10096220` checks the requested signed 16-bit index against that maximum, reads the selected value at `4 + 4 * index`, and returns the address `4 + value` from the buffer start. These generic readers' association with this group of file ids is unverified.

Parsing every file gives 178,881 offsets in total. Per-file tables are 512 to 50,660 bytes long and hold 128 to 12,665 entries. After XOR decoding, all entries begin at or after the table end, remain within the file, and increase strictly.

### recordBytes

These variable-length byte spans follow the offset table. Each offset is relative to the address at file offset `4`; the next offset gives the span end, and the final span ends at EOF. `0x1008A890` XOR-decodes this area together with the offset table. `0x10096220` returns a pointer to the selected span but does not interpret its contents. Across all 178,881 spans, lengths range from 2 to 1,303 bytes with 571 distinct lengths. The record contents' meaning is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`19` of `19` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc60FilePrefix` | once at file offset 0 | 19 | 19 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | widely variable | 18 distinct; element values 0 .. 246 (0xF6); most common `60A20C` ×2, `600700` ×1, `60120B` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc60FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc60FilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

For each file, read the four-byte prefix and verify its three-byte little-endian length equals the file size minus four. The marker is `0x10` in all 19 files; matching `0x1008A890`, XOR every byte from offset `4` to EOF with `0x80`, then clear the marker. The first decoded `uint32_t` at offset `4` is the offset-table byte length. Read that many bytes as little-endian `uint32_t` entries. Each entry is relative to the address at file offset `4`; add four to get its absolute file position. Use the next entry as each span's end, and EOF for the last span.

This C# parser reads a real file such as `ROM/27/65.DAT`. It validates the complete offset table before returning the record spans.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadMisc60(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("payload length does not match file size");
    if (bytes[3] != 0x10)
        throw new InvalidDataException("unexpected descramble marker");

    for (int offset = 4; offset < bytes.Length; ++offset)
        bytes[offset] ^= 0x80;
    bytes[3] = 0;

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var starts = new int[count + 1];
    uint previous = 0;
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= payloadBytes ||
            (index > 0 && relative <= previous))
            throw new InvalidDataException("record offset outside file or not increasing");
        starts[index] = checked(4 + (int)relative);
        previous = relative;
    }
    starts[count] = bytes.Length;

    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int index = 0; index < count; ++index)
        records.Add(bytes.AsMemory(starts[index], starts[index + 1] - starts[index]));
    return records;
}

Console.WriteLine(ReadMisc60("ROM/27/65.DAT").Count); // 128 records
```

## Readers

These generic buffer readers match the decoded layout. The current catalogue does not show any of the 19 file ids reaching them.

- `0x1008A890` applies the XOR transform when the marker at offset `3` is `0x10`, then clears the marker.
- `0x10096250` derives the greatest record index from the first offset-table value.
- `0x10096220` checks a signed record index and returns the address selected by its offset-table entry.

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6177 | `ROM4/0/96.DAT` | 725604 | unknown |
| 6205 | `ROM/22/22.DAT` | 779876 | unknown |
| 6239 | `ROM/22/56.DAT` | 974180 | unknown |
| 6279 | `ROM2/13/63.DAT` | 891236 | unknown |
| 6353 | `ROM/23/42.DAT` | 872036 | unknown |
| 6371 | `ROM2/13/93.DAT` | 716132 | unknown |
| 7020 | `ROM/27/65.DAT` | 1892 | unknown |
| 55866 | `ROM/176/125.DAT` | 1160548 | unknown |
| 55933 | `ROM/177/64.DAT` | 1257572 | unknown |
| 55962 | `ROM/177/93.DAT` | 1308260 | unknown |
| 55980 | `ROM/167/11.DAT` | 1524580 | unknown |
| 55982 | `ROM/167/13.DAT` | 1462116 | unknown |
| 55984 | `ROM/167/15.DAT` | 1551716 | unknown |
| 56016 | `ROM/167/38.DAT` | 1250148 | unknown |
| 56400 | `ROM/179/50.DAT` | 1324132 | unknown |
| 56406 | `ROM/179/56.DAT` | 1288804 | unknown |
| 56476 | `ROM/179/126.DAT` | 1217124 | unknown |
| 68536 | `ROM/364/114.DAT` | 828004 | unknown |
| 68537 | `ROM/364/115.DAT` | 828004 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 37b12ed5d38bf75daf14e219988f8990f8330c09a1775be8cfa2c04a0053ea90 -->
