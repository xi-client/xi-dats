# Merit definitions and category limits

## What it is

The merit menu uses these two tables to list upgrades and limit their ranks.
File 88 supplies individual merit definitions; file 89 supplies category limits.
The menu loads all category records when opened and reads individual definitions as needed.
Names and descriptions come from the localized merit [DMsg](DMsg.md) table, rather than these records.

## Layout

Neither file has a header. Both contain little-endian 12-byte records.
```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct MeritRecord {
    int16_t id; // +0x00
    uint8_t category; // +0x02
    int8_t entryIndex; // +0x03
    uint8_t rankLimit; // +0x04
    uint8_t stored5; // +0x05
    uint8_t stored6; // +0x06
    uint8_t stored7; // +0x07
    uint32_t jobs; // +0x08
};
#pragma pack(pop)
```

File 88 has 3,072 records and occupies 36,864 bytes. File 89 has 96 records and occupies 1,152 bytes.

## Fields

Values cover every record in both files. The two tables have separate values below.
### Individual merits (file 88)

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `id` | `int16_t` | Signed lookup key; it equals the record index in file 88. File 89 stores category keys in display order. | 0 to 3071; step 1; 3072 distinct values. |
| 0x02 | `category` | `uint8_t` | Stored category byte; the client derives the category from the requested merit ID instead. It never reads this byte. | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 53, 54. |
| 0x03 | `entryIndex` | `int8_t` | Stored signed entry byte; the client never reads it in individual merit definitions. It selects those records by ID. | -128 to 127; step 1; 256 distinct values. |
| 0x04 | `rankLimit` | `uint8_t` | Individual rank cap in file 88; total category rank cap in file 89. 0 marks an inactive record. | 0, 5, 8, 15, 45 ranks. |
| 0x05 | `stored5` | `uint8_t` | Stored merit metadata; the client never reads bytes 5–7. The purchase menu takes its next upgrade cost from the server’s merit state. | 0, 1, 3. |
| 0x06 | `stored6` | `uint8_t` | Stored merit metadata; the client never reads bytes 5–7. The purchase menu takes its next upgrade cost from the server’s merit state. | 0, 1, 3. |
| 0x07 | `stored7` | `uint8_t` | Stored merit metadata; the client never reads bytes 5–7. The purchase menu takes its next upgrade cost from the server’s merit state. | 0, 3, 5, 9. |
| 0x08 | `jobs` | `uint32_t` | Eligible jobs; bit number equals job number. | Bit flags: each number is the sum of the masks of the bits that are on. See jobs bits below. |

category values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No category | 2,792 |
| 1 | HP/MP | 3 |
| 2 | Attributes | 7 |
| 3 | Combat skills | 19 |
| 4 | Magic skills | 14 |
| 5 | Other | 5 |
| 6 | Warrior group 1 | 5 |
| 7 | Monk group 1 | 5 |
| 8 | White Mage group 1 | 5 |
| 9 | Black Mage group 1 | 7 |
| 10 | Red Mage group 1 | 7 |
| 11 | Thief group 1 | 5 |
| 12 | Paladin group 1 | 5 |
| 13 | Dark Knight group 1 | 5 |
| 14 | Beastmaster group 1 | 5 |
| 15 | Bard group 1 | 5 |
| 16 | Ranger group 1 | 5 |
| 17 | Samurai group 1 | 5 |
| 18 | Ninja group 1 | 7 |
| 19 | Dragoon group 1 | 5 |
| 20 | Summoner group 1 | 5 |
| 21 | Blue Mage group 1 | 5 |
| 22 | Corsair group 1 | 5 |
| 23 | Puppetmaster group 1 | 5 |
| 24 | Dancer group 1 | 4 |
| 25 | Scholar group 1 | 4 |
| 26 | Weapon skills | 14 |
| 27 | Geomancer group 1 | 5 |
| 28 | Rune Fencer group 1 | 5 |
| 32 | Warrior group 2 | 4 |
| 33 | Monk group 2 | 4 |
| 34 | White Mage group 2 | 4 |
| 35 | Black Mage group 2 | 6 |
| 36 | Red Mage group 2 | 12 |
| 37 | Thief group 2 | 4 |
| 38 | Paladin group 2 | 4 |
| 39 | Dark Knight group 2 | 4 |
| 40 | Beastmaster group 2 | 4 |
| 41 | Bard group 2 | 4 |
| 42 | Ranger group 2 | 4 |
| 43 | Samurai group 2 | 4 |
| 44 | Ninja group 2 | 6 |
| 45 | Dragoon group 2 | 4 |
| 46 | Summoner group 2 | 6 |
| 47 | Blue Mage group 2 | 4 |
| 48 | Corsair group 2 | 4 |
| 49 | Puppetmaster group 2 | 4 |
| 50 | Dancer group 2 | 4 |
| 51 | Scholar group 2 | 6 |
| 53 | Geomancer group 2 | 4 |
| 54 | Rune Fencer group 2 | 4 |

stored5 values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Going by the values, HP/MP; other jobs, group 2; Geomancer and Rune Fencer group 2; Weapon skills; blank records | 2,911 |
| 1 | Going by the values, HP/MP; Other; other jobs, group 1; Geomancer and Rune Fencer group 1 | 121 |
| 3 | Going by the values, Attributes; Combat skills; Magic skills | 40 |

stored6 values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Going by the values, HP/MP; other jobs, group 2; Geomancer and Rune Fencer group 2; Weapon skills; blank records | 2,911 |
| 1 | Going by the values, HP/MP; Attributes; Other; other jobs, group 1; Geomancer and Rune Fencer group 1 | 128 |
| 3 | Going by the values, Combat skills; Magic skills | 33 |

stored7 values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Going by the values, HP/MP; Geomancer and Rune Fencer group 1; other jobs, group 2; Geomancer and Rune Fencer group 2; Weapon skills; blank records | 2,831 |
| 3 | Going by the values, Combat skills; Magic skills | 33 |
| 5 | Going by the values, HP/MP; Other; other jobs, group 1; other jobs, group 2 | 201 |
| 9 | Going by the values, Attributes | 7 |

`jobs` bits; counts include every record in this struct. For example, `6144 = 0x800 + 0x1000` permits Ranger or Samurai; `0` permits no job.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Warrior | 49 |
| 2 | `0x4` | Monk | 34 |
| 3 | `0x8` | White Mage | 35 |
| 4 | `0x10` | Black Mage | 40 |
| 5 | `0x20` | Red Mage | 44 |
| 6 | `0x40` | Thief | 36 |
| 7 | `0x80` | Paladin | 40 |
| 8 | `0x100` | Dark Knight | 42 |
| 9 | `0x200` | Beastmaster | 35 |
| 10 | `0x400` | Bard | 36 |
| 11 | `0x800` | Ranger | 36 |
| 12 | `0x1000` | Samurai | 37 |
| 13 | `0x2000` | Ninja | 42 |
| 14 | `0x4000` | Dragoon | 33 |
| 15 | `0x8000` | Summoner | 33 |
| 16 | `0x10000` | Blue Mage | 31 |
| 17 | `0x20000` | Corsair | 33 |
| 18 | `0x40000` | Puppetmaster | 32 |
| 19 | `0x80000` | Dancer | 30 |
| 20 | `0x100000` | Scholar | 39 |
| 21 | `0x200000` | Geomancer | 36 |
| 22 | `0x400000` | Rune Fencer | 37 |
| 23 | `0x800000` | Monstrosity job; permits the job-mask test when selected as main job | 0 |
| 0, 24–31 | `0xFF000001` | Bits without an assigned playable job in this mask; always clear in both files. Only the defined job bits participate in merit eligibility. | 0 |

### Category limits (file 89)

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `id` | `int16_t` | Signed lookup key; it equals the record index in file 88. File 89 stores category keys in display order. | 0 to 95; step 1; 96 distinct values. |
| 0x02 | `category` | `uint8_t` | Stored category byte; the client never reads it in category-limit rows. Always 0. | 0. |
| 0x03 | `entryIndex` | `int8_t` | Category lookup key. Searches compare this signed byte and reject a zero rank limit; its value is not the physical row position. | 0 to 95; step 1; 96 distinct values. |
| 0x04 | `rankLimit` | `uint8_t` | Individual rank cap in file 88; total category rank cap in file 89. 0 marks an inactive record. | 0, 10, 15, 75, 105, 112, 152 ranks. |
| 0x05 | `stored5` | `uint8_t` | Stored merit metadata; the client never reads bytes 5–7. The purchase menu takes its next upgrade cost from the server’s merit state. | 0. |
| 0x06 | `stored6` | `uint8_t` | Stored merit metadata; the client never reads bytes 5–7. The purchase menu takes its next upgrade cost from the server’s merit state. | 0. |
| 0x07 | `stored7` | `uint8_t` | Stored merit metadata; the client never reads bytes 5–7. The purchase menu takes its next upgrade cost from the server’s merit state. | 0. |
| 0x08 | `jobs` | `uint32_t` | Eligible jobs; bit number equals job number. | Bit flags: each number is the sum of the masks of the bits that are on. See jobs bits below. |

category values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No category | 96 |

`jobs` bits; counts include every record in this struct. For example, `2 = 0x2` permits Warrior; `0` permits no job.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Warrior | 8 |
| 2 | `0x4` | Monk | 8 |
| 3 | `0x8` | White Mage | 8 |
| 4 | `0x10` | Black Mage | 8 |
| 5 | `0x20` | Red Mage | 8 |
| 6 | `0x40` | Thief | 8 |
| 7 | `0x80` | Paladin | 8 |
| 8 | `0x100` | Dark Knight | 8 |
| 9 | `0x200` | Beastmaster | 8 |
| 10 | `0x400` | Bard | 8 |
| 11 | `0x800` | Ranger | 8 |
| 12 | `0x1000` | Samurai | 8 |
| 13 | `0x2000` | Ninja | 8 |
| 14 | `0x4000` | Dragoon | 8 |
| 15 | `0x8000` | Summoner | 8 |
| 16 | `0x10000` | Blue Mage | 8 |
| 17 | `0x20000` | Corsair | 8 |
| 18 | `0x40000` | Puppetmaster | 8 |
| 19 | `0x80000` | Dancer | 8 |
| 20 | `0x100000` | Scholar | 8 |
| 21 | `0x200000` | Geomancer | 8 |
| 22 | `0x400000` | Rune Fencer | 8 |
| 23 | `0x800000` | Monstrosity job; permits the job-mask test when selected as main job | 0 |
| 0, 24–31 | `0xFF000001` | Bits without an assigned playable job in this mask; always clear in both files. Only the defined job bits participate in merit eligibility. | 0 |

A merit number belongs to category id // 32; the menu scans 32 possible merits per category.
The localized name is row 2 × id; its description is row 2 × id + 1.
A category lookup searches file 89 by entryIndex, rather than assuming category number equals array position.
The client compares entryIndex as signed. Inactive file-88 rows therefore include negative byte values.
The weapon-skill category limit can gain five ranks for each of key items 3224 and 3225, capped at 100.

## Reading it

1. Read the file without decoding or rotating bytes.
2. Split it into 12-byte records.
3. Read id and entryIndex as signed numbers.
4. Use nonzero rankLimit to identify active definitions.
5. Load names and descriptions separately, using twice the stored id.

```python
import struct
from pathlib import Path

def read_merits(path):
    data = Path(path).read_bytes()
    assert len(data) % 12 == 0
    yield from struct.iter_unpack('<hBbB3BI', data)

if __name__ == '__main__':
    import sys
    for record in read_merits(sys.argv[1]):
        print(record)
```

## Not known yet

Stored merit metadata; the client never reads bytes 5–7. The purchase menu takes its next upgrade cost from the server’s merit state.
Inactive rows have rank limit 0, so the menu rejects them before use. Rows 2016–3071 continue a byte counter from 0 through 255 repeatedly. All 896 out-of-range signed entry bytes belong to inactive rows.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10162360` | Reads 0x480 bytes from file 89 and selects file 88 for individual records. |
| `0x10162500` | Loads localized resource 29 for merit names and descriptions. |
| `0x101623B0` | Selects file 88 for a merit definition. |
| `0x10162490` | Computes byte offset 12 × entryId. |
| `0x101624A0` | Supplies the 12-byte record size. |
| `0x10162400` | Matches the signed stored id to the requested merit number. |
| `0x10162420` | Uses rankLimit to recognize an active merit. |
| `0x101625B0` | Retrieves an individual definition through the record cache. |
| `0x101625F0` | Searches resident category entries by signed entryIndex and nonzero rankLimit. |
| `0x101625C0` | Retrieves a resident category definition by array index. |
| `0x10162730` | Reads id to select the even localized name row. |
| `0x10162780` | Reads id to select the odd localized description row. |
| `0x1014A700` | Uses category limits, individual limits and job masks to build menu entries. |
| `0x1014B2A0` | Displays the category limit and applies weapon-skill key-item bonuses. |
| `0x101C9590` | Loads and validates a fixed-size record through the record-source interface. |

## Sources

[xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This page takes its ID table, entry
layout and field names, category list and name lookup from it:

- [`crates/dats/src/formats/merit_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/merit_table.rs)
- [`crates/dats/src/formats/merit_category_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/merit_category_table.rs)
- [`crates/dats/src/id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs)
