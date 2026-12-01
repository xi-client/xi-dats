# `Unclassified_00000000`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `66` files, ids `4..100437` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 66 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

This page groups 66 DAT files by their shared four-byte value at offset 0. That value identifies the `00000000` group, but the files' purpose and the meaning of their remaining contents are unverified. No September reader or loader has been identified for this group, and no client load was observed for these files; whether and when the client uses them is unknown.

## Layout

| Property | Value |
|---|---|
| **header-size** | `4` |

```cpp
// The only verified structure is the four-byte group value at file offset 0.
struct FileGroupHeader {
    uint32_t groupValue;
};
```

## Fields

### `groupValue`

Unit: one little-endian 32-bit value at file offset 0. It is the value used to place a file in this page's `00000000` group; no further meaning is established. The file census reports `0` in all 66 headers. The client never reads this word through an identified September reader: the reader list for this group is empty. Use through any unidentified client path remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`66` of `66` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `FileGroupHeader` | once at file offset 0 | 66 | 66 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `groupValue` | `uint32_t` | +0x00 | always zero | `0` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first four bytes as a little-endian `uint32_t`; a value of zero places the file in this group. No September reader has been identified, so decoding, compression, encryption, and the structure of the bytes after this value are unverified. The following sample classifies the real file `ROM/0/4.DAT`; it preserves the rest as uninterpreted bytes rather than assigning it a format.

```csharp
using var reader = new BinaryReader(File.OpenRead("ROM/0/4.DAT"));
uint groupValue = reader.ReadUInt32();
if (groupValue != 0)
    throw new InvalidDataException("not in the 00000000 group");

int remainingLength = checked((int)(reader.BaseStream.Length - reader.BaseStream.Position));
byte[] uninterpretedBytes = reader.ReadBytes(remainingLength);
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader function has been identified for this group. The files' client use and load timing remain unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 4 | `ROM/0/4.DAT` | 20971520 | unknown |
| 11 | `ROM/0/11.DAT` | 786432 | unknown |
| 22 | `ROM/0/22.DAT` | 32768 | unknown |
| 84 | `ROM/119/54.DAT` | 32768 | unknown |
| 86 | `ROM/119/56.DAT` | 786432 | unknown |
| 88 | `ROM/147/118.DAT` | 36864 | unknown |
| 89 | `ROM/169/83.DAT` | 1152 | unknown |
| 93 | `ROM/314/59.DAT` | 3072 | unknown |
| 94 | `ROM/314/60.DAT` | 2176 | unknown |
| 97 | `ROM/384/118.DAT` | 512 | unknown |
| 98 | `ROM/384/119.DAT` | 288 | unknown |
| 6120 | `ROM3/1/38.DAT` | 4 | unknown |
| 6169 | `ROM4/0/88.DAT` | 4 | unknown |
| 6319 | `ROM/23/8.DAT` | 4 | unknown |
| 33184 | `ROM/76/22.DAT` | 560272 | unknown |
| 33186 | `ROM/76/24.DAT` | 51008 | unknown |
| 55815 | `ROM/176/101.DAT` | 12582912 | unknown |
| 55865 | `ROM/176/124.DAT` | 4 | unknown |
| 55914 | `ROM/177/45.DAT` | 4 | unknown |
| 55998 | `ROM/167/22.DAT` | 4 | unknown |
| 56054 | `ROM/167/57.DAT` | 4 | unknown |
| 56064 | `ROM/167/67.DAT` | 4 | unknown |
| 56079 | `ROM/167/72.DAT` | 4 | unknown |
| 56084 | `ROM/167/77.DAT` | 4 | unknown |
| 56094 | `ROM/167/86.DAT` | 4 | unknown |
| 56235 | `ROM/178/40.DAT` | 12582912 | unknown |
| 56285 | `ROM/178/63.DAT` | 4 | unknown |
| 56334 | `ROM/178/112.DAT` | 4 | unknown |
| 56418 | `ROM/179/68.DAT` | 4 | unknown |
| 56474 | `ROM/179/124.DAT` | 4 | unknown |
| 56484 | `ROM/180/6.DAT` | 4 | unknown |
| 56499 | `ROM/180/21.DAT` | 4 | unknown |
| 56504 | `ROM/180/26.DAT` | 4 | unknown |
| 56514 | `ROM/180/36.DAT` | 4 | unknown |
| 85923 | `ROM/332/107.DAT` | 4 | unknown |
| 85924 | `ROM/337/64.DAT` | 4 | unknown |
| 85925 | `ROM/342/87.DAT` | 4 | unknown |
| 85926 | `ROM/342/88.DAT` | 4 | unknown |
| 85927 | `ROM/353/59.DAT` | 4 | unknown |
| 85928 | `ROM/342/89.DAT` | 4 | unknown |
| 85929 | `ROM/354/114.DAT` | 4 | unknown |
| 85930 | `ROM/355/9.DAT` | 4 | unknown |
| 85931 | `ROM/355/37.DAT` | 4 | unknown |
| 85932 | `ROM/355/52.DAT` | 4 | unknown |
| 85933 | `ROM/361/90.DAT` | 4 | unknown |
| 85934 | `ROM/378/104.DAT` | 4 | unknown |
| 86223 | `ROM/332/108.DAT` | 4 | unknown |
| 86224 | `ROM/337/65.DAT` | 4 | unknown |
| 86225 | `ROM/342/90.DAT` | 4 | unknown |
| 86226 | `ROM/342/91.DAT` | 4 | unknown |

16 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 2160664aea3132611319203ac84bb8381a7c8aa67bb39ff94c1fb1618f0ec413 -->
