# `XiString`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `91` files, ids `28..56204` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 91 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

Each file has a fixed header, a counted table of 12-byte entries, and a byte-data area. The entry offsets and lengths select successive byte ranges from that area. The catalogue has 91 XiString IDs across 53 physical paths; each of the 91 catalog rows has the same signature and version.

No September client reader or load path is identified for this format. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The game purpose, loader, and load timing are unverified. The byte ranges can be extracted from the file, but their text encoding and client interpretation are not established here.

## Layout

The fixed header is 56 bytes. Its numeric fields are little-endian. It is followed by `entryCount` 12-byte metadata entries at file offset `0x38`, then `dataBytes` bytes. For every catalog row, `metadataBytes` equals `entryCount * 12`, and `fileSize` equals `0x38 + metadataBytes + dataBytes`.

| **header-size** | `56` |

```cpp
struct XiStringHeader {
    char signature[10];          // 0x00
    uint16_t version;            // 0x0A
    uint8_t padding[20];         // 0x0C
    uint32_t fileSize;           // 0x20
    uint32_t entryCount;         // 0x24
    uint32_t metadataBytes;      // 0x28
    uint32_t dataBytes;          // 0x2C
    uint32_t headerWord30;       // 0x30
    uint32_t headerWord34;       // 0x34
};
```

Each metadata entry is 12 bytes:

| Entry offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `uint32_t` | `stringOffset` |
| `0x04` | 2 | `uint16_t` | `stringLength` |
| `0x06` | 2 | `uint16_t` | `entryWord06` |
| `0x08` | 2 | `uint16_t` | `entryWord08` |
| `0x0A` | 2 | `uint16_t` | `entryWord0A` |

`stringOffset` is relative to the start of the data area at file offset `0x38 + metadataBytes`. Across every catalog row, the entries advance in metadata order without gaps or overlaps and cover the data area.

## Fields

### signature

Ten bytes: `XISTRING` followed by two zero bytes in all 91 catalog rows. It identifies this file layout in the data; no listed reader reads this field, so client use remains unverified.

### version

The 16-bit version field is `2` in all 91 catalog rows. No listed reader reads it, so client use remains unverified.

### padding

Twenty bytes at header offsets `0x0C` through `0x1F`; all are zero in all 91 catalog rows. No listed reader reads them, so client use remains unverified.

### fileSize

The total stored file length in bytes. It matches the actual byte length in all 91 catalog rows and ranges from 74 to 33,414 bytes with 50 distinct values. No listed reader reads this field, so client use remains unverified.

### entryCount

The number of 12-byte metadata entries. Across all 91 catalog rows it ranges from 1 to 653, with 25 distinct values. No listed reader reads this field, so client use remains unverified.

### metadataBytes

The metadata table length in bytes. It equals `entryCount * 12` in all 91 catalog rows and ranges from 12 to 7,836 bytes. No listed reader reads this field, so client use remains unverified.

### dataBytes

The byte-data area length. It ranges from 6 to 25,522 bytes across all 91 catalog rows, with 51 distinct values. No listed reader reads this field, so client use remains unverified.

### headerWord30

The 32-bit value at header offset `0x30`; it is zero in all 91 catalog rows. Its meaning is unverified, and no listed reader reads it.

### headerWord34

The 32-bit value at header offset `0x34`; the eight catalog values and counts are `302181700` (60), `302181740` (2), `302201600` (6), `303251630` (4), `303271600` (1), `304091210` (10), `304231515` (6), and `307021408` (2). Its meaning is unverified, and no listed reader reads it.

### stringOffset

The byte offset of an entry's range from the beginning of the data area. Across all 16,226 metadata entries in the catalog rows, values range from 0 to 25,489 with 4,667 distinct values. In every file the ranges are contiguous in metadata order and end at `dataBytes`. No listed reader reads this field, so client use remains unverified.

### stringLength

The byte length of an entry's range. Across all 16,226 metadata entries it ranges from 1 to 583 bytes with 184 distinct values. In each file, the lengths sum to `dataBytes`. No listed reader reads this field, so client use remains unverified.

### entryWord06

The 16-bit value at entry offset `0x06`; its interpretation is unverified. Across all 16,226 entries, values are 0 (16,048 entries), 1 (75), 2 (41), 3 (44), and 4 (18). No listed reader reads this field.

### entryWord08

The 16-bit value at entry offset `0x08`; it is zero in all 16,226 entries. Its meaning is unverified, and no listed reader reads it.

### entryWord0A

The 16-bit value at entry offset `0x0A`; its interpretation is unverified. Across all 16,226 entries it ranges from 0 to 59,022 with 203 distinct values. No listed reader reads this field.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`91` of `91` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `XiStringHeader` | once at file offset 0 | 91 | 91 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `signature` | `char[10]` | +0x00 | constant | `"XISTRING" (NUL-padded)` |
| `version` | `uint16_t` | +0x0A | constant | `2` |
| `padding` | `uint8_t[20]` | +0x0C | always zero | all 20 bytes are 0 |
| `fileSize` | `uint32_t` | +0x20 | widely variable | 74 (0x4A) .. 33414 (0x8286), 50 distinct; most common `6271 (0x187F)` ×39, `74 (0x4A)` ×2, `75 (0x4B)` ×2, `275 (0x113)` ×2, `176 (0xB0)` ×1 |
| `entryCount` | `uint32_t` | +0x24 | widely variable | 1 .. 653 (0x28D), 25 distinct; most common `256 (0x100)` ×42, `1` ×4, `32 (0x20)` ×3, `7` ×2, `8` ×2 |
| `metadataBytes` | `uint32_t` | +0x28 | bounded range | 12 (0xC) .. 7836 (0x1E9C), 25 distinct; every value a multiple of 12; bits set: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12; most common `3072 (0xC00)` ×42, `12 (0xC)` ×4, `384 (0x180)` ×3, `84 (0x54)` ×2, `96 (0x60)` ×2 |
| `dataBytes` | `uint32_t` | +0x2C | widely variable | 6 .. 25522 (0x63B2), 51 distinct; most common `3143 (0xC47)` ×39, `6` ×2, `7` ×2, `24 (0x18)` ×1, `63 (0x3F)` ×1 |
| `headerWord30` | `uint32_t` | +0x30 | always zero | `0` |
| `headerWord34` | `uint32_t` | +0x34 | small set (8 values) | `302181700 (0x1202ED44)` ×60, `302181740 (0x1202ED6C)` ×2, `302201600 (0x12033B00)` ×6, `303251630 (0x121340AE)` ×4, `303271600 (0x12138EB0)` ×1, `304091210 (0x1220104A)` ×10, `304231515 (0x1222345B)` ×6, `307021408 (0x124CC660)` ×2 |

Relations found in every record:

- `fileSize` = the file length in bytes in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the fixed-width integers as little-endian values. The metadata table starts at `0x38`; the data area starts at `0x38 + metadataBytes`. Entry `i` starts at `0x38 + 12 * i`. Its `stringOffset` and `stringLength` select bytes relative to the start of the data area. The file has no separate compressed section; the selected bytes are stored in place. Their text encoding is unverified, so the example returns raw bytes and does not decode them.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

string path = "ROM/97/18.DAT";
byte[] bytes = File.ReadAllBytes(path);
ReadOnlySpan<byte> file = bytes;
byte[] expectedSignature = { 0x58, 0x49, 0x53, 0x54, 0x52, 0x49, 0x4E, 0x47, 0, 0 };
if (file.Length < 0x38 || !file[..10].SequenceEqual(expectedSignature))
    throw new InvalidDataException("Not a XiString file");

ushort version = BinaryPrimitives.ReadUInt16LittleEndian(file.Slice(0x0A, 2));
byte[] padding = file.Slice(0x0C, 20).ToArray();
uint fileSize = BinaryPrimitives.ReadUInt32LittleEndian(file.Slice(0x20, 4));
uint entryCount = BinaryPrimitives.ReadUInt32LittleEndian(file.Slice(0x24, 4));
uint metadataBytes = BinaryPrimitives.ReadUInt32LittleEndian(file.Slice(0x28, 4));
uint dataBytes = BinaryPrimitives.ReadUInt32LittleEndian(file.Slice(0x2C, 4));
uint headerWord30 = BinaryPrimitives.ReadUInt32LittleEndian(file.Slice(0x30, 4));
uint headerWord34 = BinaryPrimitives.ReadUInt32LittleEndian(file.Slice(0x34, 4));
if (version != 2 || fileSize != (uint)file.Length ||
    (ulong)metadataBytes != (ulong)entryCount * 12 ||
    0x38UL + metadataBytes + dataBytes != (ulong)file.Length)
    throw new InvalidDataException("Invalid XiString lengths or version");

int dataStart = checked(0x38 + (int)metadataBytes);
for (uint i = 0; i < entryCount; i++)
{
    int entryAt = checked(0x38 + (int)i * 12);
    uint stringOffset = BinaryPrimitives.ReadUInt32LittleEndian(file.Slice(entryAt, 4));
    ushort stringLength = BinaryPrimitives.ReadUInt16LittleEndian(file.Slice(entryAt + 4, 2));
    ushort entryWord06 = BinaryPrimitives.ReadUInt16LittleEndian(file.Slice(entryAt + 6, 2));
    ushort entryWord08 = BinaryPrimitives.ReadUInt16LittleEndian(file.Slice(entryAt + 8, 2));
    ushort entryWord0A = BinaryPrimitives.ReadUInt16LittleEndian(file.Slice(entryAt + 10, 2));
    if ((ulong)stringOffset + stringLength > dataBytes)
        throw new InvalidDataException("Entry range exceeds the data area");
    ReadOnlySpan<byte> valueBytes = file.Slice(checked(dataStart + (int)stringOffset), stringLength);
    // Keep valueBytes as bytes until its text encoding is established.
}
```

## Readers

No September reader function has been identified for XiString. The client-side field uses and load timing remain unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 28 | `ROM/159/60.DAT` | 818 | unknown |
| 29 | `ROM/97/18.DAT` | 10958 | unknown |
| 30 | `ROM/97/8.DAT` | 13909 | unknown |
| 31 | `ROM/97/19.DAT` | 8582 | unknown |
| 32 | `ROM/97/20.DAT` | 5279 | unknown |
| 33 | `ROM/97/21.DAT` | 5383 | unknown |
| 34 | `ROM/97/22.DAT` | 2012 | unknown |
| 35 | `ROM/97/23.DAT` | 3481 | unknown |
| 36 | `ROM/97/24.DAT` | 31777 | unknown |
| 37 | `ROM/97/25.DAT` | 312 | unknown |
| 38 | `ROM/97/26.DAT` | 736 | unknown |
| 39 | `ROM/97/27.DAT` | 176 | unknown |
| 40 | `ROM/97/28.DAT` | 290 | unknown |
| 41 | `ROM/97/30.DAT` | 920 | unknown |
| 42 | `ROM/97/31.DAT` | 700 | unknown |
| 43 | `ROM/97/32.DAT` | 75 | unknown |
| 44 | `ROM/97/33.DAT` | 75 | unknown |
| 45 | `ROM/118/102.DAT` | 213 | unknown |
| 46 | `ROM/159/61.DAT` | 1236 | unknown |
| 47 | `ROM/97/35.DAT` | 11607 | unknown |
| 48 | `ROM/97/36.DAT` | 14244 | unknown |
| 49 | `ROM/97/37.DAT` | 9390 | unknown |
| 50 | `ROM/97/38.DAT` | 6146 | unknown |
| 51 | `ROM/97/39.DAT` | 5582 | unknown |
| 52 | `ROM/97/40.DAT` | 1920 | unknown |
| 53 | `ROM/97/41.DAT` | 3425 | unknown |
| 54 | `ROM/97/42.DAT` | 33414 | unknown |
| 55 | `ROM/97/43.DAT` | 372 | unknown |
| 56 | `ROM/97/44.DAT` | 870 | unknown |
| 57 | `ROM/97/45.DAT` | 229 | unknown |
| 58 | `ROM/97/46.DAT` | 380 | unknown |
| 59 | `ROM/97/48.DAT` | 867 | unknown |
| 60 | `ROM/97/49.DAT` | 591 | unknown |
| 61 | `ROM/97/50.DAT` | 74 | unknown |
| 62 | `ROM/97/51.DAT` | 74 | unknown |
| 63 | `ROM/118/103.DAT` | 465 | unknown |
| 64 | `ROM/97/52.DAT` | 275 | unknown |
| 65 | `ROM/97/53.DAT` | 6873 | unknown |
| 66 | `ROM/97/54.DAT` | 5342 | unknown |
| 67 | `ROM/118/104.DAT` | 568 | unknown |
| 68 | `ROM/97/55.DAT` | 644 | unknown |
| 69 | `ROM/118/105.DAT` | 275 | unknown |
| 70 | `ROM/97/29.DAT` | 624 | unknown |
| 71 | `ROM/97/56.DAT` | 6271 | unknown |
| 72 | `ROM/97/57.DAT` | 6402 | unknown |
| 55475 | `ROM/97/56.DAT` | 6271 | unknown |
| 55476 | `ROM/97/56.DAT` | 6271 | unknown |
| 55477 | `ROM/97/56.DAT` | 6271 | unknown |
| 55478 | `ROM/97/56.DAT` | 6271 | unknown |
| 55479 | `ROM/97/56.DAT` | 6271 | unknown |

41 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 6465d8cb2a4cc747760312c37fda52b8878cb77944ab178a1641e35929e63885 -->
