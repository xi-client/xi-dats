# `Misc_53`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `57881..57881` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

`Misc_53` contains one unclassified DAT file, id `57881` (`ROM/186/95.DAT`, 727,860 bytes). Its first four bytes are a little-endian `339` (`0x00000153`), so its first byte is `0x53`; that first byte is the classification prefix for this page, and the four bytes together are the section count rather than a separate tag.

The file is a section table followed by 339 sections. A 4-byte count at offset `0` gives `339`; next come `339` little-endian 32-bit sizes at offsets `4` through `1359` (`0x54F`); the sections follow at offset `1360` (`0x550`), each as large as its size entry. The 339 sizes run from `24` to `66,680` and sum to `726,500`, and `4 + 4 × 339 + 726,500 = 727,860`, the exact file length. Every section starts with a 4-byte tag and a 4-byte count, followed by a sorted sequence of that many 16-bit values; the bytes after that sequence differ per section and were not decoded.

**Identification.** This is a zone event file with the [ZoneEvents](ZoneEvents.md) layout. The event-file read routine (`0x100AEC70`) maps event file numbers `0x3E8` to `0x7CF` to DAT ids by adding 56,881, so file `57881` is event file `1000`. FFXIDat's `defs.csv` (AGPL-3.0) labels `ROM/186/95` as the Aht Urhgan Whitegate event file, and retail-resources (no license; facts only) lists it as the events file of the second Whitegate zone entry. The section tags have zone field `0x032` = 50, Aht Urhgan Whitegate. Each "section" is an event block, and the "count followed by sorted 16-bit values" is `eventCount` followed by `eventOffsets`. Event files 1000 to 1999 take their messages from localized row 108 plus (event file − 1000); in English that is DAT `57945`, which xi-tinkerer (AGPL-3.0) also maps to zone 50. Which packet values make the server select event file 1000 has not been established. Its companion, event file 1001 (`57882`), is on [Misc_01](Misc_01.md).

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 57881 | 1000 | 339 | 24–66680 | 1–212 | 0–934 | 1–63540 | 1 |

Block offsets are relative to the start of each block. All integers are little-endian.

| Offset | Stored value | Evidence |
|---|---|---|
| 0 | 32-bit actor reference | The first word of each section identifies the actor for resolution. |
| 4 | 32-bit event count E | `0x100BD220` scans E IDs. `0x100BD290` sign-extends the low 16 bits for placement. Every E here fits. |
| 8 | E unsigned 16-bit code offsets | All are below the measured code length. |
| 8 + 2E | E unsigned 16-bit IDs | `0x100BD220` accepts the requested ID or `0xFFFE`. |
| 8 + 4E | 16-bit reference count R, then 16 skipped bits | The skipped word is zero in every block. |
| 12 + 4E | R 32-bit reference values | `0x100BD290` advances past this array and one more word of 32 bits. |
| 12 + 4E + 4R | 32-bit code length L | Measured from the files. The setup routine skips this word. |
| 16 + 4E + 4R | L code bytes | Zero to three `0xFF` bytes complete the four-byte alignment. |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/game/event/session/EventStartState.cpp`, `src/game/event/vm/EventDataState.cpp` and `src/game/event/vm/XiEvent.cpp`.

## Layout

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `4` |

```cpp
struct Misc53Header {
    uint32_t sectionCount;
};
```

The four-byte header is followed by `sectionCount` little-endian 32-bit section sizes and then the sections themselves:

| File offset | Field | Type |
|---|---|---|
| `+0x00` | `sectionCount` | `uint32_t` |
| `+0x04` | section sizes | `uint32_t[sectionCount]`, 339 entries |
| `+0x550` | sections | `sectionCount` variable-sized byte spans |

The size table ends at `4 + 4 × 339 = 1360` (`0x550`). The 339 size values are `151` distinct values, minimum `24` and maximum `66,680`, summing to `726,500`; the sections are stored back to back in table order and the last one ends at byte `727,860`.

Every section starts with a 4-byte tag at section offset `0` and a 4-byte count at section offset `4`; the count is followed at section offset `8` by a sorted sequence of that many little-endian `uint16` values, all smaller than the section size. The section counts run from `1` to `212`. The 339 section tags are unique: section 0 begins with `0x7FFFFFF0`, and the other 338 all have the form `0x0103HHLL`, with `131` tags having `HH` = `0x20`, `108` having `HH` = `0x21`, and `99` having `HH` = `0x22`; `LL` ranges from `0x01` through `0xFD`. The event IDs follow this offset sequence. The block table gives the rest of the layout.

## Fields

### sectionCount

Little-endian `uint32_t` at file offset `0`, whose unit is sections (and matching size entries). The census reports `339` (`0x153`) in the one header. Bytes `1` through `3` are the upper three bytes `01 00 00` of the value, so the first byte `0x53` that places the file in the `Misc_53` group is the low byte of this count. The count equals the number of 32-bit size entries that follow at offset `4` and the number of sections after the size table, and `4 + 4 × 339 + 726,500 = 727,860`, the exact file length.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc53Header` | once at file offset 0 | 1 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `sectionCount` | `uint32_t` | +0x00 | constant | `339 (0x153)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first four bytes as an unsigned little-endian section count (`339`), then read that many unsigned little-endian 32-bit section sizes. The sections begin immediately after the size table and follow one another in table order. For each section, read its 4-byte tag and 4-byte count, validate that the section is at least `8 + 2 × count` bytes long, then skip the remaining section bytes to reach the next one. No compression, encryption or scrambling has been identified for the file, and the bytes after each section's 16-bit sequence remain undecoded.

Run this C example from the install's content directory to read the one real file:

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *file = fopen("ROM/186/95.DAT", "rb");
    if (!file) return 1;
    if (fseek(file, 0, SEEK_END) != 0) return 1;
    long fileLength = ftell(file);
    if (fileLength < 4 || fseek(file, 0, SEEK_SET) != 0) return 1;

    uint8_t countBytes[4];
    if (fread(countBytes, 1, 4, file) != 4) return 1;
    uint32_t sectionCount = (uint32_t)countBytes[0]
        | ((uint32_t)countBytes[1] << 8)
        | ((uint32_t)countBytes[2] << 16)
        | ((uint32_t)countBytes[3] << 24);
    if (sectionCount != 339) return 1;

    uint32_t *sizes = malloc((size_t)sectionCount * sizeof *sizes);
    if (!sizes) return 1;
    if (fread(sizes, 4, sectionCount, file) != sectionCount) {
        free(sizes);
        return 1;
    }

    uint64_t total = 4u + 4ull * sectionCount;
    for (uint32_t i = 0; i < sectionCount; i++) total += sizes[i];
    if (total != (uint64_t)fileLength) {
        free(sizes);
        return 1;
    }

    for (uint32_t i = 0; i < sectionCount; i++) {
        uint8_t head[8];
        if (fread(head, 1, 8, file) != 8) {
            free(sizes);
            return 1;
        }
        uint32_t tag = (uint32_t)head[0] | ((uint32_t)head[1] << 8)
            | ((uint32_t)head[2] << 16) | ((uint32_t)head[3] << 24);
        uint32_t count = (uint32_t)head[4] | ((uint32_t)head[5] << 8)
            | ((uint32_t)head[6] << 16) | ((uint32_t)head[7] << 24);
        if (sizes[i] < 8u + 2ull * count) {
            free(sizes);
            return 1;
        }
        printf("section %u: tag 0x%08X, %u prefix values, %u bytes\n",
            i, tag, count, sizes[i]);
        if (fseek(file, (long)(sizes[i] - 8u), SEEK_CUR) != 0) {
            free(sizes);
            return 1;
        }
    }

    free(sizes);
    fclose(file);
    return 0;
}
```

## Readers

The client reads this file with the event-data readers listed on [ZoneEvents](ZoneEvents.md): `0x100AEC70` queues the read, `0x100AEF90` walks the block table, `0x100AF270` resolves each actor reference, and `0x100BD220`, `0x100BD290`, `0x100BCEC0`, `0x100BC370` and `0x100AF5B0` read the block fields. The catalogue has not recorded a load of this file, so when the server selects it has not been observed.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 57881 | `ROM/186/95.DAT` | 727860 | unknown |
<!-- xidats:generated:end files -->
