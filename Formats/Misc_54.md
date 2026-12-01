# `Misc_54`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `19` files, ids `6194..85332` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 19 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

`Misc_54` is a catalogue bucket for 19 DAT files whose first byte is `0x54`. That shared byte is the only common classification established here. The files have different lengths and visibly different bytes after offset zero; two of them are 17,388 bytes and begin `54 00 00 00`, while the others begin with different values after `54`. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Their purpose, internal structures, and any client readers are unverified.

## Layout

The files are documented as byte sequences because no common record layout or client interpretation has been established. `FileByte` describes one stored byte; repeating it preserves the input exactly and does not claim that individual bytes are semantic records.

```cpp
struct FileByte {
    uint8_t value; // one byte at the current file offset
};
```

## Fields

### value

One stored byte at the current file offset, with no unit beyond a byte. No listed reader reads or uses this byte. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The client's interpretation of the contents is unverified. The generated census measures every byte in all 19 files. The shared first byte is `0x54`; other byte values are not interpreted as fields.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`19` of `19` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `FileByte` | repeated from file offset 0 (as many as fit) | 16,762,032 | 19 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `value` | `uint8_t` | +0x00 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `160 (0xA0)` ×1,261,410, `229 (0xE5)` ×1,009,972, `2` ×710,303, `238 (0xEE)` ×600,916, `242 (0xF2)` ×516,437 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No decoding, decompression, or encryption step is established for these files. The following C example reads the files as byte sequences without assigning meaning to the contents:

```c
#include <stdint.h>
#include <stdio.h>

int read_bytes(const char *path) {
    FILE *file = fopen(path, "rb");
    if (file == NULL) return -1;
    uint8_t bytes[4096];
    size_t count;
    while ((count = fread(bytes, 1, sizeof bytes, file)) != 0) {
        /* Preserve or inspect count bytes; no field decoding is established. */
    }
    int failed = ferror(file);
    fclose(file);
    return failed ? -1 : 0;
}
```

## Readers

No September reader is documented for this classification. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. No reader VA has been tied to the 19 files.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6194 | `ROM4/0/113.DAT` | 698456 | unknown |
| 6195 | `ROM4/0/114.DAT` | 696408 | unknown |
| 6201 | `ROM/22/18.DAT` | 817496 | unknown |
| 6262 | `ROM/22/79.DAT` | 699224 | unknown |
| 55910 | `ROM/177/41.DAT` | 1253976 | unknown |
| 56044 | `ROM/177/119.DAT` | 1195864 | unknown |
| 56321 | `ROM/178/99.DAT` | 967768 | unknown |
| 56356 | `ROM/179/6.DAT` | 1107800 | unknown |
| 56368 | `ROM/179/18.DAT` | 1100632 | unknown |
| 56372 | `ROM/179/22.DAT` | 1625176 | unknown |
| 56389 | `ROM/179/39.DAT` | 1391960 | unknown |
| 56520 | `ROM/180/42.DAT` | 1679448 | unknown |
| 67630 | `ROM/363/61.DAT` | 17388 | unknown |
| 67631 | `ROM/363/62.DAT` | 17388 | unknown |
| 68227 | `ROM/288/48.DAT` | 719192 | unknown |
| 68228 | `ROM/288/49.DAT` | 719192 | unknown |
| 85329 | `ROM/354/112.DAT` | 684888 | unknown |
| 85331 | `ROM/355/35.DAT` | 684888 | unknown |
| 85332 | `ROM/355/50.DAT` | 684888 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 40c9d4fb05134dccdeb99864f65942126b666766bf9fe9d20f2ac10ad3d7a11a -->
