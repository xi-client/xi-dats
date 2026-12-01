# `DMsg`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `311` files, ids `55465..56282` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 7 / mapped 0 / never-used 0 / unknown 304 / seen-unexplained 0` |
| **Readers** | `0x10153C10`<br>`0x10153B70`<br>`0x10153EF0`<br>`0x10154570`<br>`0x10257980`<br>`0x102579B0`<br>`0x10257310`<br>`0x102572E0`<br>`0x102573C0`<br>`0x102573E0`<br>`0x10257C80`<br>`0x10257CE0`<br>`0x10257870`<br>`0x102578B0`<br>`0x102577C0`<br>`0x102574F0`<br>`0x102575D0`<br>`0x10257550`<br>`0x102575E0` |
<!-- xidats:generated:end info -->

## Description

DMsg is a DAT table containing entry rows with typed fields. Startup code at `0x10153C10` first calls `0x10153B70`; that routine asks the DAT loader for resources `55497`, `55498`, `55465`, `55466`, `55471`, `55472`, and `55468`. The broader startup path also requests additional localized resources through `0x10153EF0`. `0x10154570` separately reads another DMsg-backed localized text table and uses the same parser.

For one resource, `0x10153EF0` queries its byte length, reads the resource into a buffer, compares the leading C string with `d_msg`, and passes a matching buffer to `0x10257980`. That routine calls `0x102579B0`, which selects the table layout and prepares entry pointers. Later lookups use an entry index and field index; the text accessor at `0x102574F0` returns a pointer only for a text field whose payload begins with the marker word `1`.

## Layout

| **header-size** | `64` |

```cpp
struct DMsgHeader {
    char signature[8];                 // 0x00
    uint16_t version;                  // 0x08
    uint16_t complementFlag;            // 0x0A
    uint16_t formatKind;                // 0x0C
    uint16_t formatHigh;                // 0x0E
    uint32_t headerWord10;              // 0x10
    uint32_t fileSize;                  // 0x14
    uint32_t headerSize;                // 0x18
    uint32_t indexSize;                 // 0x1C
    uint32_t rowStride;                 // 0x20
    uint32_t dataSize;                  // 0x24
    uint32_t rowCount;                  // 0x28
    uint32_t headerWord2c;              // 0x2C
    uint8_t unusedHeaderBytes30[2];     // 0x30
    uint16_t headerWord32;              // 0x32
    uint8_t unusedHeaderBytes34[10];    // 0x34
    uint16_t packedSubentryStride;       // 0x3E
};
```

The body begins at byte `0x40`. For the indexed layout, an array of `rowCount` eight-byte directory entries follows the header. Each entry has a row-relative offset and a byte size; the row-data area follows the directory. For the fixed-stride layout, there is no directory and row `i` starts at `0x40 + i * rowStride`. The indexed offset helper also forms a file offset from `headerSize + indexSize + row-relative offset`.

## Fields

### signature

Eight bytes at the file start. `0x10153EF0` and `0x102579B0` compare the bytes as the C string `d_msg`; comparison stops at its NUL. Census: constant `"d_msg" (NUL-padded)` in all 311 headers.

### version

A 16-bit layout selector. `0x102579B0` returns early for value `16`; value `1` uses the standard row path; other values trigger header and row byte-order conversion. `0x102578B0` selects the packed lookup when this field is `16`. Census: `1` in all 311 headers. The version-16 branch exists in the reader, but none of these 311 files uses it.

### complementFlag

A 16-bit argument passed by `0x102579B0` to `0x102572E0` for the directory and each row. The helper complements bytes only when this value is `1`. `0x10257310` byte-swaps this field when it normalizes a non-`1`, non-`16` header. Census: `0` ×24 and `1` ×287 (2 values across 311 headers).

### formatKind

The 16-bit word at `0x0C`. After header normalization, `0x102579B0` accepts only value `3`. Census: `3` in all 311 headers.

### formatHigh

The 16-bit word at `0x0E`. After header normalization, `0x102579B0` accepts only zero. Census: `0` in all 311 headers.

### headerWord10

The 32-bit word at `0x10`. `0x10257310` byte-swaps it during header normalization; the listed DMsg readers do not use its value to select a row or size a read, so its purpose is unverified. Census: `3` in all 311 headers. Its purpose remains unverified because the reader only byte-swaps it.

### fileSize

The 32-bit word at `0x14`. `0x10257310` byte-swaps it during header normalization. The load path obtains the read length separately before reading the file, and the listed parser does not use this header word as its bound. Census: 480 (0x1E0) .. 2,271,564 (0x22A94C), 166 distinct values; each is a multiple of 4. It equals the file length in all 311 headers.

### headerSize

The 32-bit word at `0x18`. `0x10257C80` adds it to `indexSize` and a directory entry's relative offset when returning an indexed row's file offset. `0x102579B0` uses the fixed body start `0x40` while opening a normal table. Census: `64 (0x40)` in all 311 headers.

### indexSize

The 32-bit directory-size word at `0x1C`. `0x102579B0` branches on whether it is zero: a nonzero value selects the indexed layout, while zero selects fixed-stride rows. `0x10257C80` uses it in the indexed row file-offset calculation. Census: 0 .. 262,144 (0x40000), 50 distinct values; each is a multiple of 8. The most common values are `0` ×162, `5120 (0x1400)` ×10, `8192 (0x2000)` ×8, `1792 (0x700)` ×6, and `256 (0x100)` ×5.

### rowStride

The 32-bit fixed row size at `0x20`. When `indexSize` is zero, `0x102579B0` multiplies it by the row index to find a row; `0x10257C80` uses the same stride to return a row's file offset and size. Census: 8 values—`0` ×149, `80 (0x50)` ×6, `140 (0x8C)` ×4, `160 (0xA0)` ×6, `256 (0x100)` ×16, `640 (0x280)` ×104, `700 (0x2BC)` ×22, and `768 (0x300)` ×4; each is a multiple of 4.

### dataSize

The 32-bit word at `0x24`. `0x10257310` byte-swaps it during header normalization. The listed DMsg readers do not otherwise use it to choose or bound rows, so its role beyond conversion is unverified. Census: 352 (0x160) .. 2,271,500 (0x22A90C), 164 distinct values; each is a multiple of 4. The reader only byte-swaps this word, so its role beyond conversion is unverified.

### rowCount

The 32-bit number of rows at `0x28`. `0x102579B0` uses it to size and walk the directory and to bound row preparation; `0x10257870` and `0x102578B0` reject entry indices at or above it. Census: 8 .. 32,768 (0x8000), 84 distinct values; the most common are `64 (0x40)` ×19, `1024 (0x400)` ×16, `128 (0x80)` ×12, `100 (0x64)` ×10, and `640 (0x280)` ×10.

### headerWord2c

The 32-bit word at `0x2C`. `0x10257310` byte-swaps it during header normalization; the listed DMsg readers do not otherwise use it, so its purpose is unverified. Census: `1` in all 311 headers. Its purpose remains unverified because the reader only byte-swaps it.

### unusedHeaderBytes30

Two bytes at `0x30`. The client never reads these two bytes in any of the listed DMsg readers (see Readers). Census: both bytes are zero in all 311 headers.

### headerWord32

The 16-bit word at `0x32`. `0x10257310` byte-swaps it during header normalization; the listed DMsg readers do not otherwise use it, so its purpose is unverified. Census: `0` in all 311 headers. The byte-order helper swaps it; no listed reader uses its value afterward, so its purpose is unverified.

### unusedHeaderBytes34

Ten bytes at `0x34`. The client never reads these ten bytes in any of the listed DMsg readers (see Readers). Census: all 10 bytes are zero in all 311 headers.

### packedSubentryStride

The 16-bit word at `0x3E`. On the version-16 path, `0x102577C0` multiplies an entry index by this value before selecting a packed text reference. Census: `0` in all 311 headers. The version-16 lookup would use this field as a stride, but these files all use version `1`.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`311` of `311` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `DMsgHeader` | once at file offset 0 | 311 | 311 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `signature` | `char[8]` | +0x00 | constant | `"d_msg" (NUL-padded)` |
| `version` | `uint16_t` | +0x08 | constant | `1` |
| `complementFlag` | `uint16_t` | +0x0A | small set (2 values) | `0` ×24, `1` ×287 |
| `formatKind` | `uint16_t` | +0x0C | constant | `3` |
| `formatHigh` | `uint16_t` | +0x0E | always zero | `0` |
| `headerWord10` | `uint32_t` | +0x10 | constant | `3` |
| `fileSize` | `uint32_t` | +0x14 | bounded range | 480 (0x1E0) .. 2271564 (0x22A94C), 166 distinct; every value a multiple of 4; most common `41024 (0xA040)` ×19, `81984 (0x14040)` ×15, `2270864 (0x22A690)` ×9, `2271564 (0x22A94C)` ×9, `40088 (0x9C98)` ×8 |
| `headerSize` | `uint32_t` | +0x18 | constant | `64 (0x40)` |
| `indexSize` | `uint32_t` | +0x1C | bounded range | 0 .. 262144 (0x40000), 50 distinct; every value a multiple of 8; most common `0` ×162, `5120 (0x1400)` ×10, `8192 (0x2000)` ×8, `1792 (0x700)` ×6, `256 (0x100)` ×5 |
| `rowStride` | `uint32_t` | +0x20 | small set (8 values) | `0` ×149, `80 (0x50)` ×6, `140 (0x8C)` ×4, `160 (0xA0)` ×6, `256 (0x100)` ×16, `640 (0x280)` ×104, `700 (0x2BC)` ×22, `768 (0x300)` ×4; every value a multiple of 4; bits set: 2, 3, 4, 5, 6, 7, 8, 9 |
| `dataSize` | `uint32_t` | +0x24 | bounded range | 352 (0x160) .. 2271500 (0x22A90C), 164 distinct; every value a multiple of 4; most common `40960 (0xA000)` ×19, `81920 (0x14000)` ×15, `2270800 (0x22A650)` ×9, `2271500 (0x22A90C)` ×9, `34904 (0x8858)` ×8 |
| `rowCount` | `uint32_t` | +0x28 | widely variable | 8 .. 32768 (0x8000), 84 distinct; most common `64 (0x40)` ×19, `1024 (0x400)` ×16, `128 (0x80)` ×12, `100 (0x64)` ×10, `640 (0x280)` ×10 |
| `headerWord2c` | `uint32_t` | +0x2C | constant | `1` |
| `unusedHeaderBytes30` | `uint8_t[2]` | +0x30 | always zero | all 2 bytes are 0 |
| `headerWord32` | `uint16_t` | +0x32 | always zero | `0` |
| `unusedHeaderBytes34` | `uint8_t[10]` | +0x34 | always zero | all 10 bytes are 0 |
| `packedSubentryStride` | `uint16_t` | +0x3E | always zero | `0` |

Relations found in every record:

- `fileSize` = the file length in bytes in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `signature` | `DMsgHeader` | offset 0: not matched (every plain register read would match) |
| `version` | `DMsgHeader` | `0x10153C10` (+0x8 at 0x10153C23); `0x102573E0` (+0x8 at 0x10257460); `0x102574F0` (+0x8 at 0x1025750B); `0x10257550` (+0x8 at 0x10257572); `0x10257870` (+0x8 at 0x1025788A); `0x102578B0` (+0x8 at 0x102578C5); `0x102579B0` (+0x8 at 0x10257A7B, 0x10257A82, 0x10257A91, 0x10257AC4); `0x10257CE0` (+0x8 at 0x10257D03) |
| `complementFlag` | `DMsgHeader` | `0x10257310` (+0xA at 0x10257315); `0x102573E0` (+0xA at 0x1025746B); `0x102579B0` (+0xA at 0x10257A57, 0x10257AB1); `0x10257CE0` (+0xA at 0x10257CF3) |
| `formatKind` | `DMsgHeader` | `0x10257310` (+0xC at 0x1025731F); `0x10257870` (+0xC at 0x10257891, 0x102578A0); `0x102578B0` (+0xC at 0x102578D0); `0x102579B0` (+0xC at 0x10257A24, 0x10257AA8); `0x10257C80` (+0xC at 0x10257CA1, 0x10257CC8) |
| `formatHigh` | `DMsgHeader` | `0x10257310` (+0xE at 0x1025732D); `0x102579B0` (+0xE at 0x10257A2F) |
| `headerWord10` | `DMsgHeader` | `0x10257310` (+0x10 at 0x1025733F) |
| `fileSize` | `DMsgHeader` | `0x10257310` (+0x14 at 0x10257363) |
| `headerSize` | `DMsgHeader` | `0x10153C10` (+0x18 at 0x10153C26); `0x10257310` (+0x18 at 0x1025736C); `0x102573E0` (+0x18 at 0x1025747B); `0x10257C80` (+0x18 at 0x10257CBC) |
| `indexSize` | `DMsgHeader` | `0x10257310` (+0x1C at 0x10257378); `0x10257870` (+0x1C at 0x10257883); `0x102579B0` (+0x1C at 0x10257A39, 0x10257A74); `0x10257C80` (+0x1C at 0x10257CB4) |
| `rowStride` | `DMsgHeader` | `0x10257310` (+0x20 at 0x10257387); `0x10257550` (+0x20 at 0x10257556); `0x10257870` (+0x20 at 0x10257899); `0x102579B0` (+0x20 at 0x10257AA0); `0x10257C80` (+0x20 at 0x10257C83, 0x10257C9B) |
| `dataSize` | `DMsgHeader` | `0x10257310` (+0x24 at 0x10257390) |
| `rowCount` | `DMsgHeader` | `0x10257310` (+0x28 at 0x10257348); `0x102575E0` (+0x28 at 0x102575F8); `0x10257870` (+0x28 at 0x10257878); `0x102578B0` (+0x28 at 0x102578B8); `0x102579B0` (+0x28 at 0x10257A44, 0x10257A4D, 0x10257A6F, 0x10257AD8) |
| `headerWord2c` | `DMsgHeader` | `0x10257310` (+0x2C at 0x10257354) |
| `unusedHeaderBytes30` | `DMsgHeader` | none |
| `headerWord32` | `DMsgHeader` | `0x10257310` (+0x32 at 0x1025739C) |
| `unusedHeaderBytes34` | `DMsgHeader` | none |
| `packedSubentryStride` | `DMsgHeader` | `0x102578B0` (+0x3E at 0x102578CC) |

Readers decoded: `0x10153B70`, `0x10153C10`, `0x10153EF0`, `0x10154570`, `0x102572E0`, `0x10257310`, `0x102573C0`, `0x102573E0`, `0x102574F0`, `0x10257550`, `0x102575D0`, `0x102575E0`, `0x102577C0`, `0x10257870`, `0x102578B0`, `0x10257980`, `0x102579B0`, `0x10257C80`, `0x10257CE0`. Block copies (a field may move without a displacement read): `0x10154570` at 0x10154636.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All fixed-width values are little-endian when `version` is `1`. If `version` is neither `1` nor `16`, `0x10257310` byte-swaps the header's numeric fields, `0x102573C0` swaps both words of each directory entry, and `0x102573E0` converts each row. `0x102572E0` complements a byte range only when `complementFlag == 1`; the loader applies it to the directory and rows, not the 64-byte header.

For a normal table, each row begins with a 16-bit field count. Its eight-byte field descriptors begin at row offset `4`; the two bytes between the count and descriptors are skipped by the readers. A descriptor stores a 32-bit payload offset relative to the row and a 32-bit field type. Type `0` is a text field: `0x102574F0` checks that the payload's first 16-bit word is `1` and returns the address 28 bytes after the payload start. `0x102575E0` measures returned text through a NUL byte. The text encoding is unverified by these readers. Type `1` has a 32-bit payload that `0x102573E0` byte-swaps when it converts a row. Other type codes are not decoded by these operations and remain unverified.

When `version == 16`, `0x102579B0` sets the entry-data base to `0x40` and returns without the normal directory, complement, or row-conversion path. The packed lookup at `0x102577C0` uses `entryIndex * packedSubentryStride + fieldIndex` to select an eight-byte reference. Its first word is added to the entry-data base when the second word is nonzero; otherwise the lookup returns its empty-text result.

This C# sample opens a version-1 resource, applies the complement flag to the directory and rows, walks indexed or fixed-stride entries, and extracts text fields as byte arrays without assigning an encoding.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static ushort U16(byte[] b, int p) => BinaryPrimitives.ReadUInt16LittleEndian(b.AsSpan(p, 2));
static uint U32(byte[] b, int p) => BinaryPrimitives.ReadUInt32LittleEndian(b.AsSpan(p, 4));

static void CheckRange(byte[] b, int start, int length)
{
    if (start < 0 || length < 0 || start > b.Length - length)
        throw new InvalidDataException("DMsg range exceeds the file");
}

static void Complement(byte[] b, int start, int length)
{
    for (int i = 0; i < length; i++) b[start + i] = (byte)~b[start + i];
}

static IEnumerable<byte[]> ReadVersion1TextFields(byte[] source)
{
    byte[] b = (byte[])source.Clone();
    if (b.Length < 0x40 || b[0] != 0x64 || b[1] != 0x5F || b[2] != 0x6D ||
        b[3] != 0x73 || b[4] != 0x67 || b[5] != 0)
        throw new InvalidDataException("not a DMsg resource");
    if (U16(b, 8) != 1 || U16(b, 0x0C) != 3 || U16(b, 0x0E) != 0)
        throw new InvalidDataException("sample expects the version-1 layout");
    if (U32(b, 0x14) != (uint)b.Length)
        throw new InvalidDataException("header file size does not match input length");

    ushort complementFlag = U16(b, 0x0A);
    uint rowCount = U32(b, 0x28);
    uint indexSize = U32(b, 0x1C);
    uint rowStride = U32(b, 0x20);
    int directoryBytes = indexSize != 0 ? checked((int)rowCount * 8) : 0;
    int dataStart = checked(0x40 + directoryBytes);
    CheckRange(b, 0x40, directoryBytes);
    if (complementFlag == 1 && directoryBytes != 0)
        Complement(b, 0x40, directoryBytes);

    for (uint rowIndex = 0; rowIndex < rowCount; rowIndex++)
    {
        int rowStart;
        int rowBytes;
        if (indexSize != 0)
        {
            int entry = checked(0x40 + checked((int)rowIndex * 8));
            uint relativeOffset = U32(b, entry);
            rowBytes = checked((int)U32(b, entry + 4));
            rowStart = checked(dataStart + (int)relativeOffset);
        }
        else
        {
            rowBytes = checked((int)rowStride);
            rowStart = checked(0x40 + checked((int)rowIndex * rowBytes));
        }
        CheckRange(b, rowStart, rowBytes);
        if (complementFlag == 1) Complement(b, rowStart, rowBytes);
        if (rowBytes < 4) throw new InvalidDataException("short DMsg row");

        ushort fieldCount = U16(b, rowStart);
        if (4 + fieldCount * 8 > rowBytes) throw new InvalidDataException("field table exceeds row");
        for (int fieldIndex = 0; fieldIndex < fieldCount; fieldIndex++)
        {
            int spec = checked(rowStart + 4 + fieldIndex * 8);
            uint payloadOffset = U32(b, spec);
            uint fieldType = U32(b, spec + 4);
            if (fieldType != 0) continue;
            int payload = checked(rowStart + (int)payloadOffset);
            CheckRange(b, payload, 0x1C);
            if (U16(b, payload) != 1) continue;
            int textStart = checked(payload + 0x1C);
            int rowEnd = checked(rowStart + rowBytes);
            if (textStart > rowEnd) throw new InvalidDataException("text prefix exceeds row");
            int terminator = Array.IndexOf(b, (byte)0, textStart, rowEnd - textStart);
            if (terminator < 0) throw new InvalidDataException("unterminated text field");
            var textBytes = new byte[terminator - textStart];
            Array.Copy(b, textStart, textBytes, 0, textBytes.Length);
            yield return textBytes;
        }
    }
}
```

The sample handles version `1` only. A parser for version `16` must follow the packed-reference path above; other versions require the reader's byte-order conversion before interpreting directory entries and rows.

## Readers

The September loader and parser path uses the following routines:

- `0x10153C10` gates additional resource loads during startup after the language-table setup succeeds.
- `0x10153B70` requests the seven resource IDs listed in the Description.
- `0x10153EF0` reads one resource, checks its leading signature, then forwards the buffer.
- `0x10154570` reads a DMsg-backed localized text resource and consumes its rows.
- `0x10257980` associates a buffer with a reader and calls the parser.
- `0x102579B0` selects the header version and prepares the directory or row pointers.
- `0x10257310` converts selected header words to host byte order.
- `0x102572E0` complements a byte range when the flag is `1`.
- `0x102573C0` converts both words of one directory entry.
- `0x102573E0` converts a row count, field descriptors, and typed payload words.
- `0x10257C80` calculates a row's file offset and byte size.
- `0x10257CE0` complements and converts a requested row.
- `0x10257870` locates an entry row using the directory or fixed stride.
- `0x102578B0` bounds an entry index and selects the standard or packed field path.
- `0x102577C0` resolves a packed version-16 text reference.
- `0x102574F0` checks a text descriptor and returns its string address.
- `0x102575D0` reads the first row's field count at body offset zero.
- `0x10257550` finds a variant text field while sizing decoded output.
- `0x102575E0` computes the decoded text buffer size.

<!-- xidats:generated:begin readers -->
- `0x10153C10`
- `0x10153B70`
- `0x10153EF0`
- `0x10154570`
- `0x10257980`
- `0x102579B0`
- `0x10257310`
- `0x102572E0`
- `0x102573C0`
- `0x102573E0`
- `0x10257C80`
- `0x10257CE0`
- `0x10257870`
- `0x102578B0`
- `0x102577C0`
- `0x102574F0`
- `0x102575D0`
- `0x10257550`
- `0x102575E0`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 55465 | `ROM/165/84.DAT` | 19984 | fixed |
| 55466 | `ROM/165/85.DAT` | 17800 | fixed |
| 55467 | `ROM/165/86.DAT` | 1864 | unknown |
| 55468 | `ROM/165/87.DAT` | 1728 | fixed |
| 55469 | `ROM/171/5.DAT` | 616 | unknown |
| 55470 | `ROM/171/6.DAT` | 780 | unknown |
| 55471 | `ROM/175/31.DAT` | 1180 | fixed |
| 55472 | `ROM/185/78.DAT` | 720 | fixed |
| 55473 | `ROM/187/95.DAT` | 7404 | unknown |
| 55474 | `ROM/202/48.DAT` | 46968 | unknown |
| 55497 | `ROM/171/7.DAT` | 2452 | fixed |
| 55498 | `ROM/171/8.DAT` | 1404 | fixed |
| 55525 | `ROM/165/53.DAT` | 1356 | unknown |
| 55526 | `ROM/165/54.DAT` | 19652 | unknown |
| 55528 | `ROM/165/56.DAT` | 27492 | unknown |
| 55530 | `ROM/165/58.DAT` | 14344 | unknown |
| 55531 | `ROM/165/59.DAT` | 106828 | unknown |
| 55532 | `ROM/165/60.DAT` | 12672 | unknown |
| 55533 | `ROM/165/61.DAT` | 33116 | unknown |
| 55534 | `ROM/165/62.DAT` | 3580 | unknown |
| 55535 | `ROM/165/63.DAT` | 19484 | unknown |
| 55536 | `ROM/165/64.DAT` | 1852 | unknown |
| 55537 | `ROM/165/65.DAT` | 2288 | unknown |
| 55538 | `ROM/165/66.DAT` | 480 | unknown |
| 55539 | `ROM/165/67.DAT` | 1328 | unknown |
| 55540 | `ROM/165/68.DAT` | 752 | unknown |
| 55546 | `ROM/175/32.DAT` | 972 | unknown |
| 55554 | `ROM/324/58.DAT` | 661812 | unknown |
| 55556 | `ROM/327/123.DAT` | 13684 | unknown |
| 55559 | `ROM/333/15.DAT` | 5352 | unknown |
| 55560 | `ROM/333/33.DAT` | 10656 | unknown |
| 55561 | `ROM/351/82.DAT` | 3184 | unknown |
| 55562 | `ROM/351/83.DAT` | 10048 | unknown |
| 55563 | `ROM/384/120.DAT` | 39840 | unknown |
| 55565 | `ROM/166/115.DAT` | 24760 | unknown |
| 55566 | `ROM/169/74.DAT` | 311460 | unknown |
| 55567 | `ROM/173/88.DAT` | 175168 | unknown |
| 55568 | `ROM/187/66.DAT` | 6412 | unknown |
| 55569 | `ROM/187/67.DAT` | 248300 | unknown |
| 55570 | `ROM/188/37.DAT` | 81984 | unknown |
| 55571 | `ROM/219/85.DAT` | 1734536 | unknown |
| 55572 | `ROM/220/57.DAT` | 122636 | unknown |
| 55573 | `ROM/311/73.DAT` | 666800 | unknown |
| 55574 | `ROM/314/61.DAT` | 149224 | unknown |
| 55575 | `ROM/175/34.DAT` | 2271564 | unknown |
| 55576 | `ROM/175/34.DAT` | 2271564 | unknown |
| 55577 | `ROM/175/34.DAT` | 2271564 | unknown |
| 55578 | `ROM/175/34.DAT` | 2271564 | unknown |
| 55579 | `ROM/175/34.DAT` | 2271564 | unknown |
| 55580 | `ROM/175/34.DAT` | 2271564 | unknown |

261 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 9b8b2891232d2272bd1cd4bdaf19f63e9c29b403172aaf33bcf259defbad3d2c -->
