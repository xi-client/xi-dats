# `Misc_64`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `26` files, ids `6266..86195` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 26 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

`Misc_64` is a catalogue bucket, not a verified single file format. All 26 files begin with byte `0x64`, but that shared byte does not establish a common payload layout. Ten files (ids 39621 through 39630) are exactly the five ASCII bytes `dummy`. The other 16 files range from 1,640 to 1,947,496 bytes and have distinct first four-byte values. All 26 have unknown reachability. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. No September client reader is verified for this bucket, so the purpose and full layout of the binary files remain unverified.

## Layout

| **header-size** | `4` |

```cpp
// Prefix view for inventory only; this is not a verified full-file structure.
struct Misc64Prefix {
    uint32_t firstWord;
};
```

This view records only bytes 0 through 3 as a little-endian word. The four-byte boundary is used to census that prefix once per file; it is not a verified semantic header or a record definition for the file contents. No common record size or payload structure is established for the 26-file bucket.

## Fields

### firstWord

The four bytes at offset 0, interpreted as a little-endian `uint32_t` for inspection. Its role in the client format is unverified. The census covers all 26 files: ten contain `0x6D6D7564` (the first four bytes of `dummy`), and the other 16 values are distinct and occur once each. The low byte is `0x64` in every value. No listed reader reads this word; the Readers section lists zero September VAs, so whether the client reads or uses it remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`26` of `26` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc64Prefix` | once at file offset 0 | 26 | 26 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `firstWord` | `uint32_t` | +0x00 | bounded range | 268437092 (0x10000664) .. 1835890020 (0x6D6D7564), 17 distinct; every value a multiple of 4; most common `1835890020 (0x6D6D7564)` ×10, `268437092 (0x10000664)` ×1, `268454500 (0x10004A64)` ×1, `269122660 (0x100A7C64)` ×1, `269150820 (0x100AEA64)` ×1 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No full-file decoder, packing rule, or client unpacking step is verified. The following C# example identifies the ten literal placeholders and otherwise prints the first four bytes for inspection; it does not decode the remaining payload.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;
using System.Text;

byte[] bytes = File.ReadAllBytes(args[0]);
if (bytes.Length == 5 && Encoding.ASCII.GetString(bytes) == "dummy")
{
    Console.WriteLine("five-byte dummy placeholder");
}
else if (bytes.Length >= 4)
{
    uint firstWord = BinaryPrimitives.ReadUInt32LittleEndian(bytes);
    Console.WriteLine($"unverified payload; first word 0x{firstWord:X8}");
}
else
{
    throw new InvalidDataException("file is shorter than the inspected prefix");
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader VA is verified for this bucket. The empty generated list is not evidence that the client never reads these files.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6266 | `ROM/22/83.DAT` | 715368 | unknown |
| 6317 | `ROM/23/6.DAT` | 868712 | unknown |
| 7021 | `ROM/27/66.DAT` | 1640 | unknown |
| 39621 | `ROM2/24/9.DAT` | 5 | unknown |
| 39622 | `ROM2/24/10.DAT` | 5 | unknown |
| 39623 | `ROM2/24/11.DAT` | 5 | unknown |
| 39624 | `ROM2/24/12.DAT` | 5 | unknown |
| 39625 | `ROM2/24/13.DAT` | 5 | unknown |
| 39626 | `ROM2/24/14.DAT` | 5 | unknown |
| 39627 | `ROM2/24/15.DAT` | 5 | unknown |
| 39628 | `ROM2/24/16.DAT` | 5 | unknown |
| 39629 | `ROM2/24/17.DAT` | 5 | unknown |
| 39630 | `ROM2/24/18.DAT` | 5 | unknown |
| 55909 | `ROM/177/40.DAT` | 1181800 | unknown |
| 55937 | `ROM/177/68.DAT` | 1192552 | unknown |
| 55959 | `ROM/177/90.DAT` | 1863784 | unknown |
| 56049 | `ROM/167/56.DAT` | 1435496 | unknown |
| 56270 | `ROM/167/121.DAT` | 19048 | unknown |
| 56363 | `ROM/179/13.DAT` | 991336 | unknown |
| 56382 | `ROM/179/32.DAT` | 1087848 | unknown |
| 56446 | `ROM/179/96.DAT` | 980584 | unknown |
| 56487 | `ROM/180/9.DAT` | 968296 | unknown |
| 56523 | `ROM/180/45.DAT` | 1947496 | unknown |
| 68213 | `ROM/216/57.DAT` | 687208 | unknown |
| 68221 | `ROM/281/85.DAT` | 718184 | unknown |
| 86195 | `ROM9/6/25.DAT` | 1032808 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 37d0546895a566e05bca359de45814df4fabfb3d9d43ecfd4b10e9b25cd8829f -->
