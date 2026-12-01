# `Misc_00`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `73` files, ids `5..86194` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 73 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

These files share a zero-valued first byte, but this grouping does not establish one common file
format. No September reader is documented for the set, and no client load is recorded for these
files. Their purpose, loader, and load timing are unverified.

## Layout

| header-size | 1 |
|---|---:|

```cpp
struct Misc00Prefix {
    uint8_t firstByte;
};
```

This describes only the shared first byte. Its role as a client header is unverified; the rest of
each file has no common layout established here.

## Fields

### `firstByte`

Unit: one byte at file offset 0. The census reports `0` in 73 records across 73 files. This byte
establishes membership in this group, but no further meaning is known. No listed reader reads this
byte; client handling remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`73` of `73` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc00Prefix` | once at file offset 0 | 73 | 73 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `firstByte` | `uint8_t` | +0x00 | always zero | `0` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No packing, encryption, compression, or payload structure is verified for this set. The byte below
only checks the shared prefix and preserves the rest of a file unchanged; it is not a payload
decoder.

```csharp
static byte[] ReadMisc00File(string path) {
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length == 0 || bytes[0] != 0)
        throw new InvalidDataException("not a Misc_00 file");
    return bytes;
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader has been tied to these files. The available record shows no observed client
loads, which does not prove the client never loads them. A reader and the point at which it may
load these files remain unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 5 | `ROM/0/5.DAT` | 20971520 | unknown |
| 6 | `ROM/0/6.DAT` | 34078720 | unknown |
| 7 | `ROM/0/7.DAT` | 31457280 | unknown |
| 8 | `ROM/0/8.DAT` | 2621440 | unknown |
| 10 | `ROM/0/10.DAT` | 1048576 | unknown |
| 12 | `ROM/0/12.DAT` | 3932160 | unknown |
| 85 | `ROM/119/55.DAT` | 1048576 | unknown |
| 87 | `ROM/119/57.DAT` | 3932160 | unknown |
| 90 | `ROM/165/113.DAT` | 1536 | unknown |
| 6220 | `ROM/22/37.DAT` | 953860 | unknown |
| 6234 | `ROM2/13/51.DAT` | 865028 | unknown |
| 6326 | `ROM/23/15.DAT` | 731908 | unknown |
| 7032 | `ROM/27/77.DAT` | 256 | unknown |
| 7036 | `ROM/188/66.DAT` | 256 | unknown |
| 39556 | `ROM/287/80.DAT` | 3932160 | unknown |
| 39557 | `ROM/287/81.DAT` | 3932160 | unknown |
| 39558 | `ROM/287/82.DAT` | 3932160 | unknown |
| 39559 | `ROM/287/83.DAT` | 3932160 | unknown |
| 55504 | `ROM/320/26.DAT` | 102400 | unknown |
| 55547 | `ROM/217/20.DAT` | 5242880 | unknown |
| 55548 | `ROM/286/72.DAT` | 28835840 | unknown |
| 55549 | `ROM/288/66.DAT` | 2621440 | unknown |
| 55550 | `ROM/288/79.DAT` | 5242880 | unknown |
| 55551 | `ROM/301/114.DAT` | 7864320 | unknown |
| 55552 | `ROM/307/15.DAT` | 20930560 | unknown |
| 55553 | `ROM/307/23.DAT` | 5242880 | unknown |
| 55555 | `ROM/387/13.DAT` | 5242880 | unknown |
| 55672 | `ROM/307/16.DAT` | 20930560 | unknown |
| 55673 | `ROM/307/24.DAT` | 5242880 | unknown |
| 55675 | `ROM/387/14.DAT` | 5242880 | unknown |
| 55787 | `ROM/217/25.DAT` | 3145728 | unknown |
| 55788 | `ROM/286/74.DAT` | 9437184 | unknown |
| 55789 | `ROM/288/68.DAT` | 1572864 | unknown |
| 55790 | `ROM/288/81.DAT` | 3145728 | unknown |
| 55791 | `ROM/301/116.DAT` | 4718592 | unknown |
| 55792 | `ROM/307/17.DAT` | 12558336 | unknown |
| 55793 | `ROM/307/25.DAT` | 3145728 | unknown |
| 55816 | `ROM/176/102.DAT` | 12582912 | unknown |
| 55817 | `ROM/176/103.DAT` | 15728640 | unknown |
| 55818 | `ROM/176/104.DAT` | 18874368 | unknown |
| 55819 | `ROM/176/105.DAT` | 1572864 | unknown |
| 55823 | `ROM/176/107.DAT` | 3932160 | unknown |
| 55928 | `ROM/177/59.DAT` | 1164548 | unknown |
| 55975 | `ROM/167/8.DAT` | 1516548 | unknown |
| 55993 | `ROM/177/103.DAT` | 1368580 | unknown |
| 56036 | `ROM/167/51.DAT` | 1297924 | unknown |
| 56098 | `ROM/167/90.DAT` | 1318916 | unknown |
| 56207 | `ROM/217/26.DAT` | 3145728 | unknown |
| 56208 | `ROM/286/75.DAT` | 9437184 | unknown |
| 56209 | `ROM/288/69.DAT` | 1572864 | unknown |

23 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 8a7425bddd043ce602ba98509f7f67deec9ed4bd04d8767aac196474f0ce5875 -->
