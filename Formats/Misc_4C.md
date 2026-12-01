# `Misc_4C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `34` files, ids `6145..85325` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 34 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

This page groups 34 DAT files whose byte at file offset 0 is `0x4C`. That shared byte is the only common structure established for this group; the purpose and layout of the remaining bytes are unverified. No September reader or loader has been identified for these files. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Whether or when the client uses them is unknown.

## Layout

| Property | Value |
|---|---|
| **header-size** | `1` |

```cpp
// Only the one-byte group prefix is established for these files.
struct Misc4CFilePrefix {
    uint8_t groupByte;
};
```

## Fields

### `groupByte`

Unit: one unsigned byte at file offset 0. It is the byte used to collect files on this page. The census reports `76` (`0x4C`) in all 34 files. The client never reads this byte through an identified September reader; no reader functions are listed for this group. Use through an unidentified path remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`34` of `34` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc4CFilePrefix` | once at file offset 0 | 34 | 34 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `groupByte` | `uint8_t` | +0x00 | constant | `76 (0x4C)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first byte to identify a file in this group; its value is `0x4C`. This grouping does not establish how to decode the remaining bytes. Their structure, packing, compression, and encryption are unverified. The sample below identifies `ROM/167/110.DAT` by its first byte and preserves the rest without assigning it a format.

```csharp
using var reader = new BinaryReader(File.OpenRead("ROM/167/110.DAT"));
byte groupByte = reader.ReadByte();
if (groupByte != 0x4C)
    throw new InvalidDataException("not in the 4C group");

int remainingLength = checked((int)(reader.BaseStream.Length - reader.BaseStream.Position));
byte[] unclassifiedBytes = reader.ReadBytes(remainingLength);
if (unclassifiedBytes.Length != remainingLength)
    throw new EndOfStreamException();
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader function has been identified for this group. Its client use and load timing remain unknown.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6145 | `ROM3/1/63.DAT` | 781136 | unknown |
| 6181 | `ROM4/0/100.DAT` | 780880 | unknown |
| 6292 | `ROM/22/109.DAT` | 834384 | unknown |
| 6294 | `ROM2/13/69.DAT` | 874576 | unknown |
| 6315 | `ROM/23/4.DAT` | 884816 | unknown |
| 6318 | `ROM/23/7.DAT` | 869456 | unknown |
| 6340 | `ROM/23/29.DAT` | 692304 | unknown |
| 6347 | `ROM/23/36.DAT` | 692304 | unknown |
| 6373 | `ROM/23/62.DAT` | 855888 | unknown |
| 55846 | `ROM/167/110.DAT` | 1104 | unknown |
| 55849 | `ROM/167/113.DAT` | 11600 | unknown |
| 55886 | `ROM/177/17.DAT` | 1175120 | unknown |
| 55904 | `ROM/177/35.DAT` | 1155152 | unknown |
| 55905 | `ROM/177/36.DAT` | 1155152 | unknown |
| 55906 | `ROM/177/37.DAT` | 1155152 | unknown |
| 55917 | `ROM/177/48.DAT` | 1187408 | unknown |
| 55947 | `ROM/177/78.DAT` | 1356880 | unknown |
| 55949 | `ROM/177/80.DAT` | 1390672 | unknown |
| 55976 | `ROM/167/9.DAT` | 1545552 | unknown |
| 56118 | `ROM/167/106.DAT` | 1427792 | unknown |
| 56119 | `ROM/167/107.DAT` | 1422416 | unknown |
| 56288 | `ROM/178/66.DAT` | 943952 | unknown |
| 56294 | `ROM/178/72.DAT` | 951632 | unknown |
| 56348 | `ROM/178/126.DAT` | 952656 | unknown |
| 56419 | `ROM/179/69.DAT` | 940368 | unknown |
| 56423 | `ROM/179/73.DAT` | 1025616 | unknown |
| 56471 | `ROM/179/121.DAT` | 940368 | unknown |
| 56472 | `ROM/179/122.DAT` | 940368 | unknown |
| 58009 | `ROM/186/101.DAT` | 1565520 | unknown |
| 58010 | `ROM/186/102.DAT` | 815440 | unknown |
| 68530 | `ROM/363/103.DAT` | 821584 | unknown |
| 68531 | `ROM/363/104.DAT` | 821584 | unknown |
| 68817 | `ROM/216/73.DAT` | 1147984 | unknown |
| 85325 | `ROM/342/81.DAT` | 716624 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 063ee3b7391b3f803a405d91c000c519cdb1f953a3c8c7d203686002bdcafdef -->
