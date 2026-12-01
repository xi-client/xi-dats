# `Misc_38`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `17` files, ids `6188..85304` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 17 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

The 17 files on this page are unclassified DAT files whose first byte is `0x38`. The page key is that byte, and it is also the low byte of a stored length, so the key groups files without naming a format. Every file begins with the four-byte prefix used by the offset-table container that the [Dialog](Dialog.md) page describes: bytes 0 to 2 are a little-endian 24-bit length equal to the file length minus four, and byte 3 is `0x10`. In all 17 files that length matches exactly.

When byte 3 is `0x10`, the descramble routine at `0x1008A890` XORs the bytes after the prefix with `0x80` and clears byte 3. The decoded body is a table of 32-bit record starts followed by message records. The records hold message text: 47.35% of them decode in full as Shift-JIS, and the rest contain bytes that Shift-JIS does not decode. The three routines under Readers implement this container's operations. No observed load path ties these 17 ids to them, so this page does not claim that the client calls them for these files. Which zone or event requests these ids, the meaning of the text, and the load timing are unverified.

## Layout

| **header-size** | `4` |

```cpp
struct Misc38FilePrefix {
    uint8_t storedLengthLow;
    uint8_t storedLengthMiddle;
    uint8_t storedLengthHigh;
    uint8_t descrambleMarker;
    // After the prefix, once descrambled: uint32_t recordStartOffsets[tableByteLength / 4];
    // Then the concatenated record bytes. Table entries are relative to file offset 4.
};
```

The stored length is the number of bytes after the prefix. The table and the records are described under Fields and Reading / Unpacking.

## Fields

### storedLengthLow

Byte 0 of the prefix and the low byte of the 24-bit stored length. The stored length equals the file length minus four in all 17 files. The census reports `56 (0x38)` in every header, because this byte is the page key. The client never reads this field in the three listed readers, which are the only readers this page names; any other client access is unverified.

### storedLengthMiddle

Byte 1 of the prefix and the middle byte of the stored length. Combined with the other two length bytes, it equals the file length minus four in all 17 files. The census reports 17 distinct values from `2` through `247 (0xF7)`. The client never reads this field in the three listed readers; any other client access is unverified.

### storedLengthHigh

Byte 2 of the prefix and the high byte of the stored length. The census reports 12 distinct values from `10 (0xA)` through `23 (0x17)`; the values `10`, `11`, `12`, `18` and `21` each appear in two files. The client never reads this field in the three listed readers; any other client access is unverified.

### descrambleMarker

Byte 3 of the prefix. It is `0x10` in all 17 files. The routine at `0x1008A890` reads this byte and branches on it. When the byte is `0x10`, the routine XORs each byte from offset 4 up to the buffer length it receives with `0x80`, calls an empty routine, and sets byte 3 to zero. When the byte is zero or any other value, the routine returns without changing the buffer. The census shows this routine's read of byte 3 as the only read of the prefix in the listed readers, so all 17 files take the descramble path.

### recordStartOffsets

After descrambling, the `uint32_t` at file offset 4 is the table length in bytes. The table has `tableByteLength / 4` little-endian entries. Entry `i` is the start of record `i`, relative to file offset 4, so record `i` begins at file offset `4 + recordStartOffsets[i]`. Entry 0 equals the table length, so record 0 begins immediately after the table. In all 17 files the table length is a multiple of four, every entry lies between the table length and the end of the payload, and no entry is smaller than the entry before it. Tables hold 7,355 to 12,421 entries per file, 163,688 entries in total.

Before descrambling, the upper two bytes of every entry below 65,536 are `0x80 0x80`, so each file starts with a run of four-byte entries ending in `80 80`. In every file that run ends at the first entry of 65,536 or more.

### recordBytes

The concatenated record bytes follow the table. The routines under Readers return only the start address of a selected record and no length, so the end of each record is not set by them; this is unverified. Taking each record to end where the next one starts, and the last record to end at the end of the file, gives 163,688 records with none empty. Their sizes run from 2 to 1,473 bytes. Of those records, 77,503 (47.35%) decode in full as Shift-JIS. The others contain bytes outside that encoding; for example, record 19 of `ROM4/0/107.DAT` begins `01 05 16` before its text. The control-byte grammar, the text encoding of each file, and the language are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`17` of `17` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc38FilePrefix` | once at file offset 0 | 17 | 17 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `storedLengthLow` | `uint8_t` | +0x00 | constant | `56 (0x38)` |
| `storedLengthMiddle` | `uint8_t` | +0x01 | widely variable | 2 .. 247 (0xF7), 17 distinct; most common `2` ×1, `4` ×1, `5` ×1, `37 (0x25)` ×1, `80 (0x50)` ×1 |
| `storedLengthHigh` | `uint8_t` | +0x02 | small set (12 values) | `10 (0xA)` ×2, `11 (0xB)` ×2, `12 (0xC)` ×2, `13 (0xD)` ×1, `14 (0xE)` ×1, `16 (0x10)` ×1, `17 (0x11)` ×1, `18 (0x12)` ×2, `19 (0x13)` ×1, `20 (0x14)` ×1, `21 (0x15)` ×2, `23 (0x17)` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `storedLengthLow` | `Misc38FilePrefix` | offset 0: not matched (every plain register read would match) |
| `storedLengthMiddle` | `Misc38FilePrefix` | none |
| `storedLengthHigh` | `Misc38FilePrefix` | none |
| `descrambleMarker` | `Misc38FilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the whole file. Decode the four-byte prefix: the little-endian 24-bit stored length must equal the file length minus four, and byte 3 selects the descramble step. When byte 3 is `0x10`, XOR every byte from offset 4 to the end of the buffer (the whole file, when the file is loaded whole) with `0x80` and set byte 3 to zero. The September routine applies the XOR only when the length it receives is greater than four; every file on this page is far longer than that. Read the first decoded `uint32_t` at offset 4 as the table length. It must be a multiple of four, at least four, and no larger than the stored length. Entry `i` is the `uint32_t` at offset `4 + 4 * i`. Record `i` starts at `4 + entry[i]`. The rule that each record ends where the next one starts, with the last record ending at the end of the file, is this page's convention; the client routines do not return an end.

The C sample below reads `ROM/22/80.DAT` from the game data directory, applies the descramble, validates the table and reports the record count and the start of record 0. It does not decode the text.

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

static uint32_t readU32(const uint8_t *bytes, size_t at) {
    return (uint32_t)bytes[at] | ((uint32_t)bytes[at + 1] << 8) |
           ((uint32_t)bytes[at + 2] << 16) | ((uint32_t)bytes[at + 3] << 24);
}

int main(void) {
    FILE *file = fopen("ROM/22/80.DAT", "rb");
    if (!file || fseek(file, 0, SEEK_END) != 0) return 1;
    long length = ftell(file);
    if (length < 8 || fseek(file, 0, SEEK_SET) != 0) return 1;

    uint8_t *bytes = malloc((size_t)length);
    if (!bytes || fread(bytes, 1, (size_t)length, file) != (size_t)length) return 1;
    fclose(file);

    uint32_t storedLength = (uint32_t)bytes[0] | ((uint32_t)bytes[1] << 8) | ((uint32_t)bytes[2] << 16);
    if (storedLength != (uint32_t)(length - 4)) return 1;
    if (bytes[3] == 0x10) {
        for (size_t at = 4; at < (size_t)length; at++) bytes[at] ^= 0x80;
        bytes[3] = 0;
    }

    uint32_t tableLength = readU32(bytes, 4);
    if (tableLength < 4 || (tableLength & 3) != 0 || tableLength > storedLength) return 1;
    uint32_t count = tableLength / 4;

    uint32_t previous = 0;
    for (uint32_t i = 0; i < count; i++) {
        uint32_t start = readU32(bytes, 4 + 4 * (size_t)i);
        if (start < tableLength || start > storedLength || start < previous) return 1;
        previous = start;
    }

    printf("%u records; record 0 starts at file offset 0x%X\n", (unsigned)count, (unsigned)(4 + tableLength));
    free(bytes);
    return 0;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

The three routines below implement this container's operations. Their behaviour, read from the September instructions:

- `0x1008A890` takes a buffer and a length. If byte 3 is `0x10`, it XORs the bytes from offset 4 up to, but not including, the length with `0x80`, calls an empty routine, and clears byte 3. Any other value of byte 3 leaves the buffer unchanged.
- `0x10096250` takes a buffer pointer. For a null pointer it returns -1; otherwise it returns `(first table entry - 4) / 4`, the largest valid record index.
- `0x10096220` takes a buffer pointer and a signed 16-bit index. It returns null for a negative index or an index above the largest valid index. Otherwise it returns the buffer address plus 4 plus the table entry for that index, which is the record's start.

No observed load path ties these 17 file ids to these routines, so the page does not claim that the client calls them for these files.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6188 | `ROM4/0/107.DAT` | 787772 | unknown |
| 6263 | `ROM/22/80.DAT` | 709180 | unknown |
| 6267 | `ROM/22/84.DAT` | 741436 | unknown |
| 6323 | `ROM2/13/82.DAT` | 718652 | unknown |
| 6330 | `ROM/23/19.DAT` | 861500 | unknown |
| 6357 | `ROM/23/46.DAT` | 1049148 | unknown |
| 55985 | `ROM/167/16.DAT` | 1555772 | unknown |
| 56037 | `ROM/167/52.DAT` | 1348156 | unknown |
| 56039 | `ROM/177/115.DAT` | 1406012 | unknown |
| 56063 | `ROM/167/66.DAT` | 1405500 | unknown |
| 56072 | `ROM/178/2.DAT` | 1180732 | unknown |
| 56408 | `ROM/179/58.DAT` | 1270588 | unknown |
| 56413 | `ROM/179/63.DAT` | 1174076 | unknown |
| 56478 | `ROM/180/0.DAT` | 1219900 | unknown |
| 56492 | `ROM/180/14.DAT` | 964924 | unknown |
| 68518 | `ROM/224/119.DAT` | 834108 | unknown |
| 85304 | `ROM9/5/90.DAT` | 749628 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 984d30cca1928a8fa9a01cd7f3fd5ced02e659c607ef7e4ad4ac3c988a396aa9 -->
