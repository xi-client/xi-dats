# `Misc_C8`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `18` files, ids `6134..86215` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 18 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

This group contains 18 DAT files whose first byte is 0xC8. In every file, bytes 0 through 2 form an unsigned little-endian 24-bit value equal to the file length minus four, and byte 3 is 0x10. After the client applies its marker-controlled XOR, the tail begins with an indexed table of 32-bit offsets. I could not verify which game subsystem opens these file ids or when it does so. The September routines below implement the matching transform and offset-table operations, but no observed path ties these specific ids to those routines; the payload meaning and use remain unverified.

## Layout

| **header-size** | 4 |

```cpp
struct MiscC8FilePrefix {
    uint8_t storedFileLengthMinus4[3];
    uint8_t descrambleMarker;
    // Decoded tail: uint32_t recordStartOffsets[tableByteLength / 4].
    // Entry 0 is both tableByteLength and the offset of record 0.
    // Each selected payload begins at file offset 4 + recordStartOffsets[index].
};
```

## Fields

### storedFileLengthMinus4

Bytes 0 through 2, interpreted as an unsigned little-endian 24-bit value. The value equals the on-disk file length minus four in all 18 files; the values range from 685,768 through 1,699,272, with 17 distinct values. The client never reads this field in the three listed readers (`0x1008A890`, `0x10096250`, `0x10096220`); use by another path is unverified.

### descrambleMarker

Byte 3. It is 0x10 in all 18 files. `0x1008A890` checks this byte; when it is 0x10, the routine XORs each byte from offset 4 up to the supplied buffer length with 0x80, then clears byte 3. The decoded table values described below are present after that transform.

### recordStartOffsets

The decoded table begins at file offset 4 and contains little-endian `uint32_t` entries. Its first entry is both the table byte length and the offset for index 0; dividing that value by four gives the number of entries. `0x10096250` reads the first entry and returns `(value - 4) >> 2`, the largest valid index. `0x10096220` accepts a signed 16-bit index, checks it against that result, reads the selected entry, and returns the address at file offset `4 + offset`. Across all 18 files the table contains 145,828 entries, 7,254 through 11,783 per file; offsets range from 0x7158 through 0x19ED99 and all point within their file. Three descending transitions occur in `ROM/288/113.DAT`, so table order does not define record ends and a following entry must not be used as a generic length.

### indexedPayload

The bytes at the address returned for an index. `0x10096220` returns a starting pointer but does not return a length or parse the payload. The consumer and payload meaning for these 18 file ids are unverified; no generic record boundary beyond the indexed start is claimed.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`18` of `18` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscC8FilePrefix` | once at file offset 0 | 18 | 18 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `storedFileLengthMinus4` | `uint8_t[3]` | +0x00 | widely variable | 17 distinct; element values 0 .. 237 (0xED); most common `C8760A` ×2, `C80015` ×1, `C80B12` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `storedFileLengthMinus4` | `MiscC8FilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscC8FilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The first four bytes are left unchanged. For this group, byte 3 is 0x10, so `0x1008A890` XORs every later byte with 0x80 and clears byte 3. Read the first decoded little-endian `uint32_t` at offset 4 as the table byte length. It is also offset-table entry 0. The full table has `tableBytes / 4` entries; each entry is relative to byte 4. The selected pointer is therefore `file + 4 + offsets[index]`. The listed index routine returns only that pointer. Entries are not always monotone, so this table alone does not give a generic record length.

This sample decodes and validates the table in `ROM3/1/52.DAT`, then reports the first indexed start. It does not guess a payload length or format.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

var (data, offsets) = Parse(File.ReadAllBytes("ROM3/1/52.DAT"));
Console.WriteLine($"{offsets.Length} entries; index 0 starts at file offset 0x{4 + offsets[0]:X}");

static (byte[] Data, uint[] Offsets) Parse(byte[] source)
{
    if (source.Length < 8)
        throw new InvalidDataException("file is shorter than its prefix and first table entry");

    var data = (byte[])source.Clone();
    if (data[3] == 0x10)
    {
        for (var at = 4; at < data.Length; at++)
            data[at] ^= 0x80;
        data[3] = 0;
    }

    var tableBytes = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4, 4));
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > data.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    var count = checked((int)(tableBytes / 4));
    var offsets = new uint[count];
    for (var index = 0; index < count; index++)
    {
        var offset = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4 + index * 4, 4));
        if (offset < tableBytes || offset > data.Length - 4)
            throw new InvalidDataException("record start is outside the file payload");
        offsets[index] = offset;
    }
    return (data, offsets);
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->
The listed routines expose the operations seen in the file layout. They do not establish that these 18 file ids are passed to them.

- `0x1008A890` checks byte 3 and, for marker 0x10, XORs bytes 4 through the supplied buffer length minus one with 0x80, then clears byte 3.
- `0x10096250` reads the dword at offset 4 and computes the largest table index as `(value - 4) >> 2`.
- `0x10096220` rejects a negative or out-of-range signed 16-bit index, then returns the file-relative address selected by its offset-table entry.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6134 | `ROM3/1/52.DAT` | 695244 | unknown |
| 6143 | `ROM3/1/61.DAT` | 713932 | unknown |
| 55898 | `ROM/177/29.DAT` | 1169612 | unknown |
| 56015 | `ROM/167/37.DAT` | 1159884 | unknown |
| 56026 | `ROM/167/44.DAT` | 1197772 | unknown |
| 56035 | `ROM/177/113.DAT` | 1195212 | unknown |
| 56045 | `ROM/177/120.DAT` | 1173196 | unknown |
| 56440 | `ROM/179/90.DAT` | 1023948 | unknown |
| 56522 | `ROM/180/44.DAT` | 1376460 | unknown |
| 56527 | `ROM/180/49.DAT` | 1170636 | unknown |
| 68216 | `ROM/216/60.DAT` | 689868 | unknown |
| 68234 | `ROM/363/101.DAT` | 685772 | unknown |
| 68235 | `ROM/363/102.DAT` | 685772 | unknown |
| 68526 | `ROM/288/52.DAT` | 873932 | unknown |
| 85303 | `ROM9/5/89.DAT` | 757196 | unknown |
| 85892 | `ROM9/5/126.DAT` | 1699276 | unknown |
| 85917 | `ROM/315/111.DAT` | 1182668 | unknown |
| 86215 | `ROM/288/113.DAT` | 1025484 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 09a469c63ab5d7b3e69ab812dc775e1d5b83ad64f24ddd7f80f28c4366820b4f -->
