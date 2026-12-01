# `Misc_2C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `22` files, ids `6130..86219` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 22 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

The 22 files on this page share a four-byte envelope. The first three bytes encode the number of bytes after the header as a little-endian value, and byte 3 is `0x10`; that length matches every listed file. The payload contents, game purpose, and load timing are unverified. No September reader function has been identified for these files.

## Layout

| **header-size** | `4` |

```cpp
struct FileHeader {
    uint8_t payloadLengthLow;
    uint8_t payloadLengthMiddle;
    uint8_t payloadLengthHigh;
    uint8_t formatMarker;
};
```

Bytes 4 through the end of each file are the payload. Its internal structure and any decoding applied to it are unverified.

## Fields

### payloadLengthLow

The least-significant byte of the three-byte little-endian payload length; its unit is bytes. The census reports `44 (0x2C)` in all 22 headers. The combined value equals the file length minus the four-byte header in all 22 files. The client never reads this field in an identified reader; none is listed for this format, so other client access is unverified.

### payloadLengthMiddle

The middle byte of the three-byte little-endian payload length; its unit is bytes. The census reports 20 distinct values from `6` through `253 (0xFD)` across the 22 headers. Combine it with `payloadLengthLow` and `payloadLengthHigh`; the combined value equals the file length minus the four-byte header in all 22 files. The client never reads this field in an identified reader; none is listed for this format, so other client access is unverified.

### payloadLengthHigh

The most-significant byte of the three-byte little-endian payload length; its unit is bytes. The census reports nine values across the 22 headers: `10 (0xA)` ×4, `11 (0xB)` ×4, `12 (0xC)` ×6, `13 (0xD)` ×1, `15 (0xF)` ×2, `18 (0x12)` ×2, `19 (0x13)` ×1, `20 (0x14)` ×1, and `24 (0x18)` ×1. Combine it with `payloadLengthLow` and `payloadLengthMiddle`; the combined value equals the file length minus the four-byte header in all 22 files. The client never reads this field in an identified reader; none is listed for this format, so other client access is unverified.

### formatMarker

The fourth header byte. The census reports `16 (0x10)` in all 22 headers. Its meaning is unverified. The client never reads this field in an identified reader; none is listed for this format, so other client access is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`22` of `22` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `FileHeader` | once at file offset 0 | 22 | 22 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadLengthLow` | `uint8_t` | +0x00 | constant | `44 (0x2C)` |
| `payloadLengthMiddle` | `uint8_t` | +0x01 | widely variable | 6 .. 253 (0xFD), 20 distinct; most common `137 (0x89)` ×2, `244 (0xF4)` ×2, `6` ×1, `18 (0x12)` ×1, `27 (0x1B)` ×1 |
| `payloadLengthHigh` | `uint8_t` | +0x02 | small set (9 values) | `10 (0xA)` ×4, `11 (0xB)` ×4, `12 (0xC)` ×6, `13 (0xD)` ×1, `15 (0xF)` ×2, `18 (0x12)` ×2, `19 (0x13)` ×1, `20 (0x14)` ×1, `24 (0x18)` ×1 |
| `formatMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first four bytes directly. Decode bytes 0–2 as an unsigned little-endian 24-bit payload length, check that byte 3 is `0x10`, then read that many bytes as the opaque payload. These files show no verified compression or encryption scheme; payload decoding is unverified.

Run this C example from the install's content directory to read a real file:

```c
#include <stdint.h>
#include <stdio.h>

int main(void) {
    FILE *file = fopen("ROM3/1/48.DAT", "rb");
    if (!file || fseek(file, 0, SEEK_END) != 0) return 1;
    long fileLength = ftell(file);
    if (fileLength < 4 || fseek(file, 0, SEEK_SET) != 0) return 1;

    uint8_t header[4];
    if (fread(header, 1, sizeof header, file) != sizeof header) return 1;
    uint32_t payloadLength = (uint32_t)header[0]
        | ((uint32_t)header[1] << 8)
        | ((uint32_t)header[2] << 16);
    if (header[3] != 0x10 || payloadLength != (uint32_t)(fileLength - 4)) return 1;

    /* The remaining payload bytes have no verified inner schema. */
    fclose(file);
    return 0;
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader function has been identified for these files. The payload's runtime use and load timing are unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6130 | `ROM3/1/48.DAT` | 714800 | unknown |
| 6156 | `ROM3/1/74.DAT` | 727856 | unknown |
| 6260 | `ROM/22/77.DAT` | 729136 | unknown |
| 6282 | `ROM/22/99.DAT` | 725552 | unknown |
| 6321 | `ROM2/13/80.DAT` | 718128 | unknown |
| 6332 | `ROM2/13/88.DAT` | 833328 | unknown |
| 6360 | `ROM/23/49.DAT` | 1375536 | unknown |
| 6374 | `ROM/23/63.DAT` | 861744 | unknown |
| 55927 | `ROM/177/58.DAT` | 1212464 | unknown |
| 56021 | `ROM/167/41.DAT` | 1259824 | unknown |
| 56074 | `ROM/178/4.DAT` | 1181232 | unknown |
| 56102 | `ROM/167/94.DAT` | 1589808 | unknown |
| 56436 | `ROM/179/86.DAT` | 1031472 | unknown |
| 68220 | `ROM/281/84.DAT` | 717872 | unknown |
| 68222 | `ROM/281/86.DAT` | 717872 | unknown |
| 68517 | `ROM/216/67.DAT` | 825136 | unknown |
| 68534 | `ROM/363/107.DAT` | 821552 | unknown |
| 68535 | `ROM/363/108.DAT` | 821552 | unknown |
| 85296 | `ROM9/5/82.DAT` | 795696 | unknown |
| 85311 | `ROM9/5/97.DAT` | 763952 | unknown |
| 85326 | `ROM/342/82.DAT` | 800560 | unknown |
| 86219 | `ROM/303/35.DAT` | 1031728 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked ae4e15bad77b97606d3b86cdd5d7193e05956f19ccfa96d21e30a2bf0c6f1fe8 -->
