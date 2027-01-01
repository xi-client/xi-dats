# Mission text (chunk type 0x4F)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 2 files under 2 file IDs, from 80 to 82 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 472272 to 481392 bytes |
| **Chunks** | 14 |
<!-- xidats:generated:end info -->

## What it is

These tables hold mission titles, descriptions, and notes. Each record has two strings and two lists of more strings. A list stores offsets: byte positions measured from the payload start. These chunks share their files with [other menu tables](MenuTable.md).

## Layout

Offsets start at the payload, after the shared [16-byte chunk header](../Basics/ResourceContainer.md). All integers are little-endian. Array lengths in the layout depend on the record or string slot.

```cpp
struct StringGroupHeader {
    char menuKey[16];       // +0x00
    uint32_t reserved;      // +0x10
    uint32_t entryCount;    // +0x14
};
struct StringGroup {
    uint32_t key;                // +0x00
    uint32_t firstStringOffset;  // +0x04
    uint32_t secondStringOffset; // +0x08
    uint32_t firstListOffset;    // +0x0C
    uint32_t secondListOffset;   // +0x10
};
struct StringList {
    uint32_t count;         // +0x00
    uint32_t offsets[count]; // +0x04, variable length
};
struct StringSlot {
    uint8_t bytes[byteLength]; // +0x00, variable length
    uint8_t terminator;        // +byteLength
    uint8_t padding[paddingLength]; // after terminator, variable length
};
```

The header comes first, then `entryCount` records of 20 bytes. Both counted lists for each record follow. The string pool begins immediately after the final list. Strings start on four-byte boundaries. Zero bytes fill each string slot and the end of the payload.

## Fields

Values cover 14 chunks in two files, 984 records.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | menuKey | char[16] | Menu resource name | ASCII, space-padded, 16 bytes; 14 distinct names |
| +0x10 | reserved | uint32_t | Padding | always 0 |
| +0x14 | entryCount | uint32_t | Number of following records | 3 values: 24, 64, 128 |

| Value | Meaning | Records |
|---|---|---|
| `menu    as_ms   ` | Japanese: Assaults, such as Leujaoam Cleansing | 1 |
| `menu    as_ms_e ` | English: Assaults, such as Leujaoam Cleansing | 1 |
| `menu    at_ms   ` | Japanese: Treasures of Aht Urhgan missions, such as Land of Sacred Serpents | 1 |
| `menu    at_ms_e ` | English: Treasures of Aht Urhgan missions, such as Land of Sacred Serpents | 1 |
| `menu    bs_ms   ` | Japanese: Bastok missions, such as The Zeruhn Report | 1 |
| `menu    bs_ms_e ` | English: Bastok missions, such as The Zeruhn Report | 1 |
| `menu    pr_sc   ` | Japanese: Chains of Promathia missions, such as Ancient Flames Beckon | 1 |
| `menu    pr_sc_e ` | English: Chains of Promathia missions, such as Ancient Flames Beckon | 1 |
| `menu    sd_ms   ` | Japanese: San d'Oria missions, such as Smash the Orcish Scouts | 1 |
| `menu    sd_ms_e ` | English: San d'Oria missions, such as Smash the Orcish Scouts | 1 |
| `menu    ws_ms   ` | Japanese: Windurst missions, such as The Horutoto Ruins Experiment | 1 |
| `menu    ws_ms_e ` | English: Windurst missions, such as The Horutoto Ruins Experiment | 1 |
| `menu    zl_ms   ` | Japanese: Rise of the Zilart missions, such as The New Frontier | 1 |
| `menu    zl_ms_e ` | English: Rise of the Zilart missions, such as The New Frontier | 1 |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | key | uint32_t | Going by the values, key of the title within this category; 0 is The New Frontier in the Zilart category; 101 is Ancient Flames Beckon in Chains of Promathia. Zero can name a real entry. | 0 to 850; 189 distinct values |
| +0x04 | firstStringOffset | uint32_t | Going by the values, title text; payload-relative byte offset. | 1216 to 33904; 895 distinct values; payload-relative bytes, multiple of 4 |
| +0x08 | secondStringOffset | uint32_t | Going by the values, internal label, such as SD Mission 0 or BS Mission 0; payload-relative byte offset. | 1240 to 33920; 901 distinct values; payload-relative bytes, multiple of 4 |
| +0x0C | firstListOffset | uint32_t | Description-line list | 504 to 9156; 625 distinct values; payload-relative bytes, multiple of 4 |
| +0x10 | secondListOffset | uint32_t | Note-line list | 520 to 9200; 632 distinct values; payload-relative bytes, multiple of 4 |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | count | uint32_t | Number of following offsets | First list: 11 values: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11; second list: always 1 |
| +0x04 | offsets | uint32_t[count] | String locations | First list: 1256 to 33996; 3765 distinct values; second list: 1348 to 34024; 894 distinct values; payload-relative bytes, multiple of 4 |

Each string slot has these fields:

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | bytes | uint8_t[byteLength] | Encoded CP932 text bytes | 3027 distinct strings; byte lengths: 46 values: 0, 1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46 |
| +byteLength | terminator | uint8_t | End of string | always 0 |
| After terminator | padding | uint8_t[] | Padding through the next four-byte boundary; final slot continues to payload end | always 0 |

The second list starts at `firstListOffset + 4 + 4 * firstCount`. String rotation scrambles bits without changing string lengths. Each string uses its own rotation:

1. Read its first two stored bytes, including the terminator for a one-byte string.
2. If both bytes are zero, leave the string unchanged.
3. Compute `mode = abs(popcount(second) - popcount(first)) % 5`.
4. Rotate every string byte right by `(1, 7, 2, 6, 3)[mode]` bits.
5. Decode the result as CP932. Keep tabs when editing.

Popcount means the number of set bits in one byte. All strings in these files decode as CP932. No control bytes occur.

## Reading it

1. Walk the shared chunk headers until type `0x4F`.
2. Read the payload header and its record array.
3. Follow both list offsets; read each count and its offsets.
4. Follow each string offset through the first zero byte.

```python
import struct, sys
from pathlib import Path

def decode_string(raw):
    first, second = (raw + b'\0\0')[:2]
    if first == second == 0:
        return raw
    mode = abs(second.bit_count() - first.bit_count()) % 5
    shift = (1, 7, 2, 6, 3)[mode]
    return bytes(((b >> shift) | (b << (8-shift))) & 255 for b in raw)

data = Path(sys.argv[1]).read_bytes()
at = 0
while at < len(data):
    word = struct.unpack_from('<I', data, at + 4)[0]
    size = ((word >> 7) & 0x7ffff) * 16
    assert 16 <= size <= len(data) - at
    if word & 0x7f == 0x4F:
        p = data[at + 16:at + size]
        count = struct.unpack_from('<I', p, 20)[0]
        print(p[:16], count)
        for i in range(count):
            key, first, second, a, b = struct.unpack_from('<5I', p, 24 + 20*i)
            offsets = [first, second]
            for pos in (a, b):
                n = struct.unpack_from('<I', p, pos)[0]
                offsets += struct.unpack_from('<' + 'I'*n, p, pos + 4)
            strings = [p[pos:p.index(0, pos)] for pos in offsets]
            print(key, [decode_string(s).decode('cp932') for s in strings])
    at += size
```

String rotation and the string-group layout: [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0).

## Not known yet

These keys belong to their saved quest or mission category. Current menus read separate localized D-MSG tables, using each row’s first integer as its entry ID. Equal titles provide historical matches, not a universal key conversion.
Startup loads these chunks inside DAT 80 for Japanese or DAT 82 for Western languages. Current quest and mission screens use separate D-MSG category tables instead of these string groups.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource object for this chunk type. |
| `0x10071EF0` | Copies the complete chunk into the resource. |
| `0x100732A0` | Loads the DAT resource bytes. |
| `0x10073520` | Walks the resource chunk chain. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 80 | `ROM/118/113.DAT` | 472272 |
| 82 | `ROM/118/115.DAT` | 481392 |
<!-- xidats:generated:end files -->
