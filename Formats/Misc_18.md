# `Misc_18`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `15` files, ids `6170..86192` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 15 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These 15 files are unclassified DAT files grouped on this page because their catalogue classification key starts with `0x18`. The key is not a type field: it is the low byte of a stored length, and the two ROM4 files begin with `0x14` in the files themselves. Every file uses the four-byte prefix of the offset-table container described on the [Dialog](Dialog.md) page: bytes 0 to 2 are a little-endian 24-bit length equal to the file length minus four, and byte 3 is `0x10`. That stored length matches the file in all 15 files.

When byte 3 is `0x10`, the routine at `0x1008A980` XORs every byte after the prefix with `0x80`, calls a routine that does nothing, and clears byte 3. The decoded body is an offset table followed by variable-length records. The records contain message-like text in several scripts together with embedded control bytes; the text encoding and control-byte grammar are unverified. Routines at `0x10096340` and `0x10096310` implement the last-index calculation and indexed record lookup for this container.

The catalogue marks none of these 15 files as seen loaded, and no observed load path ties them to the container routines. The loader that selects these ids and the meaning of the records are unverified.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 6170 | ROM4/0/89.DAT | 931864 | 931860 | 14391 | 14390 | 0 | 0 |
| 6197 | ROM4/0/116.DAT | 712984 | 712980 | 7712 | 7711 | 0 | 0 |
| 6208 | ROM/22/25.DAT | 824604 | 824600 | 9125 | 9124 | 0 | 0 |
| 6261 | ROM/22/78.DAT | 694044 | 694040 | 7414 | 7413 | 0 | 0 |
| 7023 | ROM/27/68.DAT | 1052 | 1048 | 96 | 95 | 0 | 0 |
| 55869 | ROM/177/0.DAT | 1242652 | 1242648 | 8543 | 8542 | 0 | 0 |
| 55961 | ROM/177/92.DAT | 1339420 | 1339416 | 9153 | 9152 | 0 | 0 |
| 56007 | ROM/167/29.DAT | 1162780 | 1162776 | 7419 | 7418 | 0 | 0 |
| 56010 | ROM/167/32.DAT | 1160476 | 1160472 | 7401 | 7400 | 0 | 0 |
| 56109 | ROM/167/101.DAT | 1841948 | 1841944 | 13473 | 13472 | 0 | 0 |
| 56116 | ROM/178/11.DAT | 1183004 | 1183000 | 7554 | 7553 | 0 | 0 |
| 56379 | ROM/179/29.DAT | 1637660 | 1637656 | 14927 | 14926 | 0 | 0 |
| 56494 | ROM/180/16.DAT | 965404 | 965400 | 7681 | 7680 | 0 | 0 |
| 56536 | ROM/180/58.DAT | 964636 | 964632 | 7554 | 7553 | 0 | 0 |
| 86192 | ROM9/6/22.DAT | 1480220 | 1480216 | 11783 | 11782 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| **header-size** | `4` |

```cpp
struct Misc18FilePrefix {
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

Byte 0 of the prefix and the low byte of the 24-bit stored length. Combined with the other two length bytes, it equals the file length minus four in all 15 files. The census reports two values, `20 (0x14)` and `24 (0x18)`, and it is constant per top-level folder: ROM uses `24 (0x18)`, ROM4 uses `20 (0x14)` and ROM9 uses `24 (0x18)`. The page key comes from the catalogue classification rather than from a type byte. The three listed routines `0x1008A980`, `0x10096340` and `0x10096310` never read this byte; the census marks offset 0 as not matched because any plain register read would match it.

### storedLengthMiddle

Byte 1 of the prefix and the middle byte of the stored length. Combined with the other two length bytes, it equals the file length minus four in all 15 files. The census reports a small set of 15 distinct values. The three listed routines `0x1008A980`, `0x10096340` and `0x10096310` never read this byte; the census reports no read at offset `+0x1`.

### storedLengthHigh

Byte 2 of the prefix and the high byte of the stored length. Combined with the other two length bytes, it equals the file length minus four in all 15 files. The census reports a small set of 10 distinct values. The three listed routines `0x1008A980`, `0x10096340` and `0x10096310` never read this byte; the census reports no read at offset `+0x2`.

### descrambleMarker

Byte 3 of the prefix. It is `0x10` in all 15 files. The routine at `0x1008A980` reads this byte at offset `+0x3` and branches on it. When the byte is `0x10`, the routine walks the buffer from offset 4 while the offset is below the length it receives, XORing each byte with `0x80`, then calls a routine that returns without accessing the buffer and sets byte 3 to zero. If the received length is at most four, it skips the XOR loop but still calls the empty routine and clears the marker. Any marker value other than `0x10` leaves the buffer unchanged and returns. For files longer than four bytes, all 15 files take the XOR path.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`15` of `15` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc18FilePrefix` | once at file offset 0 | 15 | 15 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `storedLengthLow` | `uint8_t` | +0x00 | small set (2 values) | `20 (0x14)` ×2, `24 (0x18)` ×13; every value a multiple of 4; bits set: 2, 3, 4 (always set: 4) |
| `storedLengthMiddle` | `uint8_t` | +0x01 | small set (15 values) | `4` ×1, `13 (0xD)` ×1, `27 (0x1B)` ×1, `56 (0x38)` ×1, `112 (0x70)` ×1, `149 (0x95)` ×1, `150 (0x96)` ×1, `151 (0x97)` ×1, `181 (0xB5)` ×1, `184 (0xB8)` ×1, `187 (0xBB)` ×1, `190 (0xBE)` ×1, `225 (0xE1)` ×1, `246 (0xF6)` ×1, `253 (0xFD)` ×1 |
| `storedLengthHigh` | `uint8_t` | +0x02 | small set (10 values) | `0` ×1, `10 (0xA)` ×2, `12 (0xC)` ×1, `14 (0xE)` ×3, `17 (0x11)` ×2, `18 (0x12)` ×2, `20 (0x14)` ×1, `22 (0x16)` ×1, `24 (0x18)` ×1, `28 (0x1C)` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations found in every record:

- `storedLengthLow` is constant within each top-level folder: ROM `24 (0x18)`, ROM4 `20 (0x14)`, ROM9 `24 (0x18)`.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `storedLengthLow` | `Misc18FilePrefix` | offset 0: not matched (every plain register read would match) |
| `storedLengthMiddle` | `Misc18FilePrefix` | none |
| `storedLengthHigh` | `Misc18FilePrefix` | none |
| `descrambleMarker` | `Misc18FilePrefix` | `0x1008A980` (+0x3 at 0x1008A985) |

Readers decoded: `0x1008A980`, `0x10096310`, `0x10096340`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the whole file. Decode the four-byte prefix: the little-endian 24-bit stored length must equal the file length minus four, and byte 3 selects the descramble step. When byte 3 is `0x10`, XOR every byte from offset 4 to the end of the buffer with `0x80` and set byte 3 to zero. The December routine applies the XOR only when the length it receives is greater than four; every file on this page is far longer than that. Read the first decoded `uint32_t` at offset 4 as the table length in bytes. It is a multiple of four, at least four, and no larger than the stored length. Entry `i` is the `uint32_t` at file offset `4 + 4 * i`, the start of record `i` relative to file offset 4, so record `i` begins at file offset `4 + entry[i]`. The client routines return only the record start and no end; this page's convention is that each record ends where the next one starts, and the last record ends at the end of the payload.

Across all 15 files the table holds 96 to 14,927 entries, 134,226 entries in total. Every table is sorted, its first entry equals the table length, and every entry lies between the table length and the end of the payload. Under the end convention above, record spans run from 2 to 1,479 bytes and no record is empty.

The C sample below reads `ROM/22/25.DAT` from the game data directory, applies the descramble, validates the table and reports the record count and the start of record 0.

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

static uint32_t readU32(const uint8_t *bytes, size_t at) {
    return (uint32_t)bytes[at] | ((uint32_t)bytes[at + 1] << 8) |
           ((uint32_t)bytes[at + 2] << 16) | ((uint32_t)bytes[at + 3] << 24);
}

int main(void) {
    FILE *file = fopen("ROM/22/25.DAT", "rb");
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

For `ROM/22/25.DAT` the parser reports 9,125 records.

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A980`
- `0x10096340`
- `0x10096310`
<!-- xidats:generated:end readers -->

The three routines below implement this container's operations. Their behaviour, read from the December instructions:

- `0x1008A980` takes a buffer and a byte length. It reads byte 3; when that byte is `0x10`, it XORs the bytes from offset 4 up to, but not including, the received length with `0x80`, calls a routine that returns without accessing the buffer, and clears byte 3. Any other marker leaves the buffer unchanged. It returns the marker it read.
- `0x10096340` takes a buffer pointer. For a null pointer it returns `-1`; otherwise it returns `(first table entry - 4) / 4`, the largest valid record index.
- `0x10096310` takes a buffer pointer and a signed 16-bit index. It returns null for a negative index or an index above the largest valid index. Otherwise it returns the buffer address plus 4 plus the table entry for that index, which is the record's start.

No observed load path ties these 15 file ids to these routines, so this page does not claim that the client calls them for these files.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6170 | `ROM4/0/89.DAT` | 931868 | unknown |
| 6197 | `ROM4/0/116.DAT` | 712988 | unknown |
| 6208 | `ROM/22/25.DAT` | 824604 | unknown |
| 6261 | `ROM/22/78.DAT` | 694044 | unknown |
| 7023 | `ROM/27/68.DAT` | 1052 | unknown |
| 55869 | `ROM/177/0.DAT` | 1242652 | unknown |
| 55961 | `ROM/177/92.DAT` | 1339420 | unknown |
| 56007 | `ROM/167/29.DAT` | 1162780 | unknown |
| 56010 | `ROM/167/32.DAT` | 1160476 | unknown |
| 56109 | `ROM/167/101.DAT` | 1841948 | unknown |
| 56116 | `ROM/178/11.DAT` | 1183004 | unknown |
| 56379 | `ROM/179/29.DAT` | 1637660 | unknown |
| 56494 | `ROM/180/16.DAT` | 965404 | unknown |
| 56536 | `ROM/180/58.DAT` | 964636 | unknown |
| 86192 | `ROM9/6/22.DAT` | 1480220 | unknown |
<!-- xidats:generated:end files -->
