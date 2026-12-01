# `EntityNames`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `299` files, ids `6720..86534` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 299 / never-used 0 / unknown 0 / seen-unexplained 0` |
| **Readers** | `0x10095380`<br>`0x1008A8E0`<br>`0x1008A930` |
<!-- xidats:generated:end info -->

## Description

During zone-resource setup, `0x10095380` selects a DAT file ID from the zone number and zone subnumber and sets the loaded row count to the file size divided by 32. For zone numbers below 256, it uses `zoneNumber + 6720`; for other zone numbers, it uses `zoneNumber + 86235`. When the zone subnumber is 1000 through 1299, it instead uses `zoneSubNumber + 66911`.

Each complete row has a 24-byte name area, a four-byte tail that the loader clears, and a 32-bit entity number. Every catalogued file with at least one complete row begins with a `none` row whose entity number is zero; the client counts this row along with the others. Five catalogued files are 28 bytes long and contain no complete row. `0x1008A8E0` finds rows by the low ten bits of the entity number, while `0x1008A930` finds rows by the full number. Both return the matching row address, with the name at offset zero.

## Layout

```cpp
struct EntityNameRecord {
    char name[24];
    uint32_t nameTail;
    uint32_t entityUniqueNumber;
};
```

## Fields

### name

The first 24 bytes of each row hold its name. At `0x1008A8E0` and `0x1008A930`, a match returns the row address, so the name begins at that pointer. The loader clears the following dword, providing a zero terminator when all 24 name bytes are occupied. Across all 122,481 rows in 294 files, the census finds 14,227 distinct 24-byte values; each byte is in the range 0 through 122. The most common values are an empty NUL-padded name (5,571 rows), `Moogle` (2,611), and `???` (1,775).

### nameTail

This is the four-byte area at row offset `+0x18`, immediately after `name`. `0x10095380` overwrites it with zero after reading each complete row. The client never reads this dword in the listed readers; checked at `0x10095380`, `0x1008A8E0`, and `0x1008A930`. The census finds zero for all 122,481 on-disk rows.

### entityUniqueNumber

This is the little-endian 32-bit entity number at row offset `+0x1C`. `0x1008A8E0` compares its low ten bits with the requested entity index's low ten bits. `0x1008A930` compares all 32 bits with the requested number. A match makes either function return the row address; no match returns zero. Across all 122,481 rows, the census range is 0 through 18,001,962, with more than 65,536 distinct values. Zero occurs 294 times; the next most common values are 16,794,048 through 16,794,051, each occurring twice.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`299` of `299` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `EntityNameRecord` | repeated from file offset 0 (as many as fit) | 122,481 | 294 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `name` | `char[24]` | +0x00 | widely variable | 14,227 distinct; element values 0 .. 122 (0x7A); most common `"" (NUL-padded)` ×5,571, `"Moogle" (NUL-padded)` ×2,611, `"???" (NUL-padded)` ×1,775 |
| `nameTail` | `uint32_t` | +0x18 | always zero | `0` |
| `entityUniqueNumber` | `uint32_t` | +0x1C | widely variable | 0 .. 18001962 (0x112B02A), more than 65,536 distinct; most common `0` ×294, `16794048 (0x10041C0)` ×2, `16794049 (0x10041C1)` ×2, `16794050 (0x10041C2)` ×2, `16794051 (0x10041C3)` ×2 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `name` | `EntityNameRecord` | offset 0: not matched (every plain register read would match) |
| `nameTail` | `EntityNameRecord` | none |
| `entityUniqueNumber` | `EntityNameRecord` | none |

Readers decoded: `0x1008A8E0`, `0x1008A930`, `0x10095380`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

There is no separate file header to skip. The client reads complete `0x20`-byte rows from offset zero and ignores any trailing bytes that do not make a full row; its row count is `file_size >> 5`. It clears bytes `+0x18..+0x1B` of each complete row after reading. The bytes are otherwise passed through without a format-specific transform.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.Text;

static List<(string Name, uint EntityUniqueNumber)> ReadEntityNames(byte[] data)
{
    var rows = new List<(string, uint)>();
    for (int offset = 0; offset + 0x20 <= data.Length; offset += 0x20)
    {
        byte[] row = data.AsSpan(offset, 0x20).ToArray();
        row.AsSpan(0x18, 4).Clear();

        int terminator = Array.IndexOf(row, (byte)0, 0, 24);
        if (terminator < 0) terminator = 24;
        string name = Encoding.ASCII.GetString(row, 0, terminator);
        uint entityUniqueNumber =
            BinaryPrimitives.ReadUInt32LittleEndian(row.AsSpan(0x1C, 4));
        rows.Add((name, entityUniqueNumber));
    }
    return rows;
}
```

The first complete row begins with `none` and is included in the result. A file shorter than `0x20` bytes produces no rows.

## Readers

- `0x10095380` selects the zone DAT ID, reads the file into the row table, counts complete rows, and clears each `nameTail`.
- `0x1008A8E0` scans row entity numbers by their low ten bits and returns the matching row address or zero.
- `0x1008A930` scans row entity numbers for a full 32-bit match and returns the matching row address or zero.

<!-- xidats:generated:begin readers -->
- `0x10095380`
- `0x1008A8E0`
- `0x1008A930`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6720 | `ROM3/2/110.DAT` | 28 | mapped |
| 6721 | `ROM3/2/111.DAT` | 1120 | mapped |
| 6722 | `ROM3/2/112.DAT` | 11904 | mapped |
| 6723 | `ROM3/2/113.DAT` | 960 | mapped |
| 6724 | `ROM3/2/114.DAT` | 14528 | mapped |
| 6725 | `ROM3/2/115.DAT` | 14240 | mapped |
| 6726 | `ROM3/2/116.DAT` | 3936 | mapped |
| 6727 | `ROM3/2/117.DAT` | 14272 | mapped |
| 6728 | `ROM3/2/118.DAT` | 7488 | mapped |
| 6729 | `ROM3/2/119.DAT` | 15072 | mapped |
| 6730 | `ROM3/2/120.DAT` | 3776 | mapped |
| 6731 | `ROM3/2/121.DAT` | 8736 | mapped |
| 6732 | `ROM3/2/122.DAT` | 8320 | mapped |
| 6733 | `ROM3/2/123.DAT` | 6688 | mapped |
| 6734 | `ROM3/2/124.DAT` | 1440 | mapped |
| 6735 | `ROM/25/80.DAT` | 19680 | mapped |
| 6736 | `ROM3/2/126.DAT` | 10464 | mapped |
| 6737 | `ROM3/2/127.DAT` | 3872 | mapped |
| 6738 | `ROM3/3/0.DAT` | 11488 | mapped |
| 6739 | `ROM3/3/1.DAT` | 4352 | mapped |
| 6740 | `ROM3/3/2.DAT` | 11904 | mapped |
| 6741 | `ROM3/3/3.DAT` | 3488 | mapped |
| 6742 | `ROM3/3/4.DAT` | 13696 | mapped |
| 6743 | `ROM3/3/5.DAT` | 5856 | mapped |
| 6744 | `ROM3/3/6.DAT` | 12512 | mapped |
| 6745 | `ROM3/3/7.DAT` | 12512 | mapped |
| 6746 | `ROM3/3/8.DAT` | 5824 | mapped |
| 6747 | `ROM3/3/9.DAT` | 9984 | mapped |
| 6748 | `ROM3/3/10.DAT` | 8800 | mapped |
| 6749 | `ROM3/3/11.DAT` | 7968 | mapped |
| 6750 | `ROM3/3/12.DAT` | 9568 | mapped |
| 6751 | `ROM3/3/13.DAT` | 6080 | mapped |
| 6752 | `ROM3/3/14.DAT` | 5824 | mapped |
| 6753 | `ROM3/3/15.DAT` | 19520 | mapped |
| 6754 | `ROM3/3/16.DAT` | 14656 | mapped |
| 6755 | `ROM3/3/17.DAT` | 17856 | mapped |
| 6756 | `ROM3/3/18.DAT` | 4160 | mapped |
| 6757 | `ROM3/3/19.DAT` | 17600 | mapped |
| 6758 | `ROM3/3/20.DAT` | 22272 | mapped |
| 6759 | `ROM3/3/21.DAT` | 20224 | mapped |
| 6760 | `ROM3/3/22.DAT` | 20096 | mapped |
| 6761 | `ROM3/3/23.DAT` | 15808 | mapped |
| 6762 | `ROM3/3/24.DAT` | 4992 | mapped |
| 6763 | `ROM3/3/25.DAT` | 832 | mapped |
| 6764 | `ROM3/3/26.DAT` | 992 | mapped |
| 6765 | `ROM/25/110.DAT` | 20064 | mapped |
| 6766 | `ROM4/1/45.DAT` | 1216 | mapped |
| 6767 | `ROM4/1/46.DAT` | 1216 | mapped |
| 6768 | `ROM4/1/47.DAT` | 17760 | mapped |
| 6769 | `ROM4/1/48.DAT` | 28 | mapped |

249 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked ea8876d1768b78250ec6ba455df4360ca376d1591313efa10882484512a66814 -->
