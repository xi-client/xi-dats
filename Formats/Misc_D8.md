# `Misc_D8`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `20` files, ids `6132..85906` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 20 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

The 20 listed files all begin with byte `0xD8`, and every file length is divisible by four. The first little-endian word equals `0x10000000 + file size - 4` in every file. This is an observed byte relationship; whether that word is an address, extent marker, or another value is unverified.

No September reader VA is identified for this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The game purpose, the meaning of the remaining words, and whether an unobserved client path reads them are unverified. The layout below preserves the observed four-byte units without assigning semantic meaning to the data words.

## Layout

| **header-size** | `4` |
| **record-size** | `4` |

```cpp
struct FilePrefix {
    uint32_t leadingWord;
};

struct DataWord {
    uint32_t dataWord;
};
```

## Fields

### leadingWord

One little-endian 32-bit word at file offset `0`. Its value is `0x10000000 + file size - 4` in all 20 files. This arithmetic relation is verified from the files; the word's purpose is unverified. The observed values range from `268448472` to `269653720` and have 19 distinct values. No listed reader reads this field: there are no September reader functions documented for this group, so client use is unverified.

### dataWord

One little-endian 32-bit word in the stream beginning at file offset `4`; the unit is one four-byte word. The census below reports its values across every word of every file. The observed values range from `2` to `4294642496` and include more than 65,536 distinct values. Its semantic meaning is unverified. No listed reader reads this field: there are no September reader functions documented for this group, so client use is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`20` of `20` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `FilePrefix` | once at file offset 0 | 20 | 20 |
| `DataWord` | repeated from file offset 4 (as many as fit) | 4,208,568 | 20 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `leadingWord` | `uint32_t` | +0x00 | bounded range | 268448472 (0x100032D8) .. 269653720 (0x101296D8), 19 distinct; every value a multiple of 8; most common `269124056 (0x100A81D8)` ×2, `268448472 (0x100032D8)` ×1, `269121240 (0x100A76D8)` ×1, `269124568 (0x100A83D8)` ×1, `269126360 (0x100A8AD8)` ×1 |
| `dataWord` | `uint32_t` | +0x00 | widely variable | 2 .. 4294642496 (0xFFFB0B40), more than 65,536 distinct; most common `2273358335 (0x8780B1FF)` ×40,112, `281154183 (0x10C21287)` ×27,678, `208670508 (0xC700F2C)` ×27,671, `254546114 (0xF2C10C2)` ×27,320, `1880042512 (0x700F2C10)` ×26,231 |

Relations found in every record:

- `leadingWord` = the file length in bytes + 268435452 in every record.
- `leadingWord` = 4 × the record count + 268435456 in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first word, then read the remaining bytes as little-endian 32-bit words. This reproduces the observed storage without interpreting the values. The files need no padding in this view because all 20 file lengths are multiples of four. No decryption, decompression, or client-side transformation is verified for this group.

```csharp
using System.Buffers.Binary;
using System.IO;

static (uint LeadingWord, uint[] DataWords) ReadMiscD8(string path)
{
    byte[] bytes = File.ReadAllBytes(path);
    if (bytes.Length < sizeof(uint) || bytes.Length % sizeof(uint) != 0)
        throw new InvalidDataException("File length is not a positive multiple of four.");

    uint leadingWord = BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(0, sizeof(uint)));
    var dataWords = new uint[bytes.Length / sizeof(uint) - 1];
    for (int i = 0; i < dataWords.Length; i++)
        dataWords[i] = BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan((i + 1) * sizeof(uint), sizeof(uint)));
    return (leadingWord, dataWords);
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6132 | `ROM3/1/50.DAT` | 690908 | unknown |
| 6166 | `ROM4/0/85.DAT` | 689116 | unknown |
| 6249 | `ROM/22/66.DAT` | 693212 | unknown |
| 6251 | `ROM/22/68.DAT` | 685788 | unknown |
| 6290 | `ROM2/13/67.DAT` | 725212 | unknown |
| 6304 | `ROM/22/121.DAT` | 899548 | unknown |
| 6311 | `ROM/23/0.DAT` | 874204 | unknown |
| 7029 | `ROM/27/74.DAT` | 13020 | unknown |
| 56011 | `ROM/167/33.DAT` | 1179612 | unknown |
| 56113 | `ROM/167/104.DAT` | 1218268 | unknown |
| 56287 | `ROM/178/65.DAT` | 954332 | unknown |
| 56317 | `ROM/178/95.DAT` | 989404 | unknown |
| 56375 | `ROM/179/25.DAT` | 1108700 | unknown |
| 56434 | `ROM/179/84.DAT` | 1013468 | unknown |
| 56518 | `ROM/180/40.DAT` | 1106908 | unknown |
| 68239 | `ROM/371/66.DAT` | 688604 | unknown |
| 68240 | `ROM/371/67.DAT` | 688604 | unknown |
| 85309 | `ROM9/5/95.DAT` | 766940 | unknown |
| 85327 | `ROM/353/57.DAT` | 691420 | unknown |
| 85906 | `ROM9/6/12.DAT` | 1157084 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 06dbe60390c3c9c620527ed9e9f26fd70b50313903e03330cf927a599ae76c93 -->
