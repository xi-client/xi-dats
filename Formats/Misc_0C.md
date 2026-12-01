# `Misc_0C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `28` files, ids `6175..86220` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 28 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

These files share a first byte of `0x0C`. This is the catalog's small unclassified-prefix group; it does not establish that the remaining bytes share one format. No September reader is listed for the group, and no client load is recorded for any of its 28 files. Their purpose, loader, and load timing are unverified.

## Layout

| Property | Value |
|---|---:|
| **header-size** | `1` |

```cpp
// The verified group prefix; no payload structure is established.
struct Misc0CPrefix {
    uint8_t firstByte;
};
```

## Fields

### `firstByte`

Unit: one byte at file offset 0. The census reads the prefix once in each of the 28 files. Observed values are `12 (0xC)`. This byte is the shared prefix used to group these files; no further meaning is established. The client never reads this byte through an identified September reader; the reader list for this group is empty. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Use through an unidentified path remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`28` of `28` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc0CPrefix` | once at file offset 0 | 28 | 28 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `firstByte` | `uint8_t` | +0x00 | constant | `12 (0xC)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No packing, encryption, compression, or payload structure is verified for this group. The sample checks the first byte of the real file `ROM4/0/94.DAT` and preserves all bytes unchanged; it does not decode the payload.

```csharp
static byte[] ReadMisc0CFile(string installRoot) {
    string path = Path.Combine(installRoot, "ROM4", "0", "94.DAT");
    byte[] bytes = File.ReadAllBytes(path);
    if (bytes.Length == 0 || bytes[0] != 0x0C)
        throw new InvalidDataException("not in the Misc_0C prefix group");
    return bytes;
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader has been tied to this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Whether an unidentified path uses these files remains unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6175 | `ROM4/0/94.DAT` | 709392 | unknown |
| 6199 | `ROM4/0/118.DAT` | 797712 | unknown |
| 6213 | `ROM/22/30.DAT` | 700432 | unknown |
| 6241 | `ROM2/13/52.DAT` | 928272 | unknown |
| 6284 | `ROM/22/101.DAT` | 812560 | unknown |
| 6303 | `ROM/22/120.DAT` | 688912 | unknown |
| 6355 | `ROM/23/44.DAT` | 1369872 | unknown |
| 7034 | `ROM/27/79.DAT` | 82704 | unknown |
| 55847 | `ROM/167/111.DAT` | 7952 | unknown |
| 55882 | `ROM/177/13.DAT` | 1175056 | unknown |
| 56020 | `ROM/167/40.DAT` | 1245200 | unknown |
| 56060 | `ROM/167/63.DAT` | 1422608 | unknown |
| 56066 | `ROM/177/126.DAT` | 1184784 | unknown |
| 56299 | `ROM/178/77.DAT` | 936976 | unknown |
| 56304 | `ROM/178/82.DAT` | 959760 | unknown |
| 56345 | `ROM/178/123.DAT` | 956688 | unknown |
| 56417 | `ROM/179/67.DAT` | 1022736 | unknown |
| 56447 | `ROM/179/97.DAT` | 939280 | unknown |
| 56464 | `ROM/179/114.DAT` | 979216 | unknown |
| 56489 | `ROM/180/11.DAT` | 1169168 | unknown |
| 56500 | `ROM/180/22.DAT` | 1065232 | unknown |
| 57945 | `ROM/186/97.DAT` | 1513232 | unknown |
| 68824 | `ROM/287/17.DAT` | 1201424 | unknown |
| 68825 | `ROM/288/56.DAT` | 1201424 | unknown |
| 68829 | `ROM/288/60.DAT` | 1201424 | unknown |
| 85322 | `ROM/362/21.DAT` | 688912 | unknown |
| 86217 | `ROM/315/113.DAT` | 969232 | unknown |
| 86220 | `ROM/306/60.DAT` | 957456 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 9cc40542aba87a6297f3bfed08a3b774f30e50a74d4939b36ba4b7117d602a5e -->
