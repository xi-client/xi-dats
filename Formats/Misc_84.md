# `Misc_84`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `22` files, ids `6136..86204` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 22 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

`Misc_84` groups 22 DAT files whose first byte is `0x84`. Their lengths are 136 bytes plus an integer number of 256-byte units. The intended data, the client component that may load these files, and the load conditions are unverified: no September reader is associated with this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded.

## Layout

The byte decomposition below fits all 22 files. The 256-byte body units are a measured size grouping; no reader establishes that the client treats them as semantic records.

| Setting | Value |
|---|---:|
| **header-size** | `136` |
| **record-size** | `256` |

```cpp
#pragma pack(push, 1)
struct Misc84Header {
    uint8_t marker;
    uint16_t bodyUnitCount;
    uint8_t headerByte3;
    uint8_t headerTail[132];
};

struct Misc84Unit {
    uint8_t unitBytes[256];
};
#pragma pack(pop)
```

## Fields

### marker

The byte at offset 0. It is `0x84` in all 22 files, which is why they are grouped together here. No listed reader reads this byte; its client-side use is unverified.

### bodyUnitCount

The little-endian 16-bit value at offsets 1–2. For every file, its numeric value equals `(file size - 136) / 256`. The census finds 16 values across the 22 files: `244 (0xF4) ×1`, `2710 (0xA96) ×3`, `2750 (0xABE) ×1`, `3647 (0xE3F) ×2`, `3673 (0xE59) ×3`, `3740 (0xE9C) ×1`, `3787 (0xECB) ×1`, `3977 (0xF89) ×1`, `4004 (0xFA4) ×2`, `4483 (0x1183) ×1`, `4485 (0x1185) ×1`, `4497 (0x1191) ×1`, `4720 (0x1270) ×1`, `4772 (0x12A4) ×1`, `4903 (0x1327) ×1`, and `5318 (0x14C6) ×1`. No listed reader reads this word, so whether the client treats it as a body-unit count is unverified.

### headerByte3

The byte at offset 3. It is `16 (0x10)` in all 22 files. No listed reader reads this byte; its purpose is unverified.

### headerTail

The 132 bytes at offsets 4–135. The census finds 18 distinct full-range patterns, with element values ranging from `0` to `255 (0xFF)`. This range is kept as bytes because no reader establishes internal fields or types. No listed reader reads this range; its client-side meaning is unverified.

### unitBytes

The 256 bytes in each measured body unit, beginning at offset 136. Across `82,127` units, the census finds `42,303` distinct full-range patterns and element values from `0` to `255 (0xFF)`. This is only a size grouping; no reader establishes subfields or confirms that the client treats these units as records. No listed reader reads these bytes; their client-side meaning is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`22` of `22` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc84Header` | once at file offset 0 | 22 | 22 |
| `Misc84Unit` | repeated from file offset 136 (as many as fit) | 82,127 | 22 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `marker` | `uint8_t` | +0x00 | constant | `132 (0x84)` |
| `bodyUnitCount` | `uint16_t` | +0x01 | small set (16 values) | `244 (0xF4)` ×1, `2710 (0xA96)` ×3, `2750 (0xABE)` ×1, `3647 (0xE3F)` ×2, `3673 (0xE59)` ×3, `3740 (0xE9C)` ×1, `3787 (0xECB)` ×1, `3977 (0xF89)` ×1, `4004 (0xFA4)` ×2, `4483 (0x1183)` ×1, `4485 (0x1185)` ×1, `4497 (0x1191)` ×1, `4720 (0x1270)` ×1, `4772 (0x12A4)` ×1, `4903 (0x1327)` ×1, `5318 (0x14C6)` ×1 |
| `headerByte3` | `uint8_t` | +0x03 | constant | `16 (0x10)` |
| `headerTail` | `uint8_t[132]` | +0x04 | widely variable | 18 distinct; element values 0 .. 255 (0xFF); most common `2CF280804BF58080F9F6808096F78080CCF780800DF7808054F780808CF88080C0F8808002F8808038F880807BF88080B0F98080ECF9808022F98080B4FA808044FD808087FE8080BBFE808000FE8080BAFF80800FFF80807AFF8080B1008080E80080801F008080560080808D018080FB0180806F018080D20280801D02808068028080` ×3, `B8F380807FF4808007F58080B0F68080E6F6808016F6808050F6808082F78080BAF78080F0F7808022F780805AF7808090F88080C8F8808002F880806CF8808051FB808073FB80809AFC8080CDFC808034FC808083FD8080C8FD8080EDFD808012FD808037FD80805CFD808081FE8080ABFE808015FE808057FE8080A3FF8080EFFF8080` ×3, `0026808009268080492680806D268080A0278080D12780801D27808065278080AF2880802E28808055288080A3298080E729808046298080A52A8080F32A8080372A8080962B8080F52B8080432B8080872C8080E62C8080452C8080932D8080D72D8080362D8080952E8080E32E80804E2E8080AD2F80800C2F80805A2F80809E308080` ×1 |
| `unitBytes` | `uint8_t[256]` | +0x00 | widely variable | 42,303 distinct; element values 0 .. 255 (0xFF); most common `E3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5` ×113, `E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9` ×112, `A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2` ×111 |

Relations found in every record:

- `bodyUnitCount` = the record count in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the file as little-endian bytes. The 16-bit value at offset 1 matches the number of 256-byte units after the 136-byte prefix in every listed file. No verified client-side unpacking, compression, or encryption step is known for this group. This C sample opens a file, checks its prefix, and verifies the measured length; it leaves the body uninterpreted:

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

int check_misc84_file(const char *path) {
    FILE *file = fopen(path, "rb");
    if (file == NULL) return 0;
    if (fseek(file, 0, SEEK_END) != 0) { fclose(file); return 0; }
    long length = ftell(file);
    if (length < 136 || fseek(file, 0, SEEK_SET) != 0) { fclose(file); return 0; }
    uint8_t header[136];
    if (fread(header, 1, sizeof(header), file) != sizeof(header)) { fclose(file); return 0; }
    fclose(file);
    if (header[0] != 0x84 || header[3] != 0x10) return 0;
    uint16_t count = (uint16_t)header[1] | ((uint16_t)header[2] << 8);
    return (size_t)length == 136u + (size_t)count * 256u;
}
```

## Readers

No September reader has been tied to this file group. Its client-side use and load conditions remain unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6136 | `ROM3/1/54.DAT` | 693896 | unknown |
| 6138 | `ROM3/1/56.DAT` | 693896 | unknown |
| 6140 | `ROM3/1/58.DAT` | 693896 | unknown |
| 6154 | `ROM3/1/72.DAT` | 704136 | unknown |
| 6222 | `ROM/22/39.DAT` | 969608 | unknown |
| 55848 | `ROM/167/112.DAT` | 62600 | unknown |
| 55872 | `ROM/177/3.DAT` | 1208456 | unknown |
| 55924 | `ROM/177/55.DAT` | 1151368 | unknown |
| 56069 | `ROM/167/69.DAT` | 1361544 | unknown |
| 56090 | `ROM/167/83.DAT` | 1147784 | unknown |
| 56289 | `ROM/178/67.DAT` | 1025160 | unknown |
| 56297 | `ROM/178/75.DAT` | 933768 | unknown |
| 56324 | `ROM/178/102.DAT` | 940424 | unknown |
| 56325 | `ROM/178/103.DAT` | 940424 | unknown |
| 56326 | `ROM/178/104.DAT` | 940424 | unknown |
| 56333 | `ROM/178/111.DAT` | 1025160 | unknown |
| 56465 | `ROM/179/115.DAT` | 957576 | unknown |
| 56490 | `ROM/180/12.DAT` | 1221768 | unknown |
| 68813 | `ROM/216/69.DAT` | 1148296 | unknown |
| 69113 | `ROM/216/75.DAT` | 933768 | unknown |
| 85919 | `ROM/303/34.DAT` | 1255304 | unknown |
| 86204 | `ROM9/6/34.DAT` | 1018248 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked cce09e4215e40acf792d7b2d3e38c3fce279dc5893db6f346fd2a425eb569312 -->
