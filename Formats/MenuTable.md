# Menu tables

## What it is

These four resource containers hold spell and ability settings, augment tables, and menu text.
The client opens the shared data file during boot and builds a directory for the localized text file during menu setup.
A directory maps a category name to its file offset.
The root tag `menu` also occurs in six menu-graphics containers; those contain images and shapes instead of these tables.

## Layout

Each section has the shared 16-byte [resource header](../Basics/ResourceContainer.md).
The four table files start with a 32-byte type-1 `menu` section, then table sections,
and finish with a 16-byte type-0 `end\0` section.
The opening section has this payload; its offsets start after the resource header.

```cpp
#include <stdint.h>
struct MenuRootPayload {
    uint8_t padding[16]; // +0x00
};
```

Sections follow consecutively. Their encoded length includes the resource header and is a multiple of 16 bytes.
Table payloads have different layouts:

| Section type | Tags | Payload layout |
|---|---|---|
| `0x04` | `mnc2`, `mon_`, `levc` | [Augment, species, and song tables](Chunk_04.md) |
| `0x49` | `mgc_` | [Spell records](Chunk_49.md) |
| `0x4D` | `bs_q`, `fr_q`, `jn_q`, `ot_q`, `sd_q`, `ws_q`, `at_q` | [Quest text](Chunk_4D.md) |
| `0x4F` | `ws_m`, `sd_m`, `bs_m`, `zl_m`, `pr_1`, `pr_s`, `as_m`, `at_m` | [Mission text](Chunk_4F.md) |
| `0x51` | `sc_i` | [Key-item text](Chunk_51.md) |
| `0x53` | `comm` | [Ability records](Chunk_53.md) |

## Fields

Values cover all 45 sections in four table files: four opening sections, 37 table sections, and four closing sections.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `padding` | `uint8_t[16]` | Padding | always 0 |

The section types occur this many times across the four files:

| Value | Meaning | Records |
|---|---|---|
| `0x00` | End section | 4 |
| `0x01` | Opening menu section | 4 |
| `0x04` | Shared data table | 3 |
| `0x49` | Spell table | 2 |
| `0x4D` | Quest text category | 14 |
| `0x4F` | Mission text category | 14 |
| `0x51` | Key-item text category | 2 |
| `0x53` | Ability table | 2 |

File 81 stores the same shared data for every language. Localized resource row 91 selects file 81.
Row 90 selects file 80 for Japanese and file 82 for English, German, and French.
The boot reader selects tables by type and tag instead of their file position.

### File 81 section order

| File offset | Tag | Payload bytes | Contents |
|---|---|---|---|
| 0 | `menu` | 16 | Opening padding |
| 32 | `mnc2` | 164,112 | Augment rank tables |
| 164,160 | `mon_` | 1,024 | Monstrosity species order |
| 165,200 | `levc` | 512 | Song-area skill table |
| 165,728 | `mgc_` | 102,400 | 1,024 spell records of 100 bytes |
| 268,144 | `comm` | 135,168 | 2,816 ability records of 48 bytes |
| 403,328 | `end\0` | 0 | End section |

The two text files each contain seven quest categories, seven mission categories, and one key-item category.
Their category order differs, so use the tags or payload keys to select them.
File 83 contains only a shorter spell table and a shorter ability table between its opening and closing sections.

## Reading it

1. Read a section header and compute its length from the encoded resource length.
2. Advance by that section length to reach the next header.
3. Select the payload parser by section type and tag using the links above.
4. Stop at the end section.

The client directory reader fetches 512-byte prefixes, but advances by each section's encoded length.
It saves the 16-byte payload key and the payload's file offset for up to 32 text sections.
The directory's key and offset lookup functions have no callers in the client.

Run this example from the install directory. It prints every section in all four table files.

```python
from pathlib import Path
from struct import unpack_from

for number in (113, 114, 115, 116):
    path = Path(f"ROM/118/{number}.DAT")
    data = path.read_bytes()
    pos = 0
    while pos < len(data):
        tag, word = unpack_from("<4sI", data, pos)
        size = ((word >> 7) & 0x7FFFF) * 16
        assert 16 <= size <= len(data) - pos
        print(path, pos, tag, word & 127, size - 16)
        pos += size
    assert pos == len(data)
```

## Not known yet

- Which client reader uses the short tables in file 83?

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10168890` | Finds and decodes the shared spell and ability tables; saves augment, species, and song-table pointers. |
| `0x10230360` | Builds the localized text category directory. |
| `0x10230950` | Reads each 512-byte prefix through localized resource row 90. |
| `0x10230990` | Returns the stored file offset for a directory row. |
| `0x102309A0` | Finds a directory row by its 16-byte key. |
| `0x1025CC20` | Chooses the resource-id table for the selected language. |

## Sources

- [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0): section parser, record walks, text
  entry layout, string rotation, enum values and test facts
  ([`crates/dats/src/formats/menu_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/menu_table.rs),
  [`crates/dats/src/utils.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/utils.rs),
  [`crates/dats/src/enums.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/enums.rs),
  [`crates/dats/src/id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs)).
- [POLUtils](https://github.com/Windower/POLUtils) (Apache-2.0): older spell and ability readers; field names
  compared.
- [ResourceExtractor](https://github.com/Windower/ResourceExtractor) (no license; facts only): ability id bands.
- [Ashita v4](https://github.com/AshitaXI/Ashita-v4beta) SDK headers (LGPL-3.0): ability field names compared.
- [ShiningFantasia](https://github.com/clanofartisans/ShiningFantasia) (GPL-3.0): other `comm` and `mon_` readings.
- [xi-tools](https://github.com/vekien/xi-tools) (GPL-3.0): section offsets of file 81 and the text category list.
- [HorizonXI wiki](https://horizonffxi.wiki/String_Instrument) (CC BY-SA 4.0): the in-game size of harp song
  areas, used to check the `levc` reading.
- [Square Enix FFXI forum thread on Area Display in Monstrosity](https://forum.square-enix.com/ffxi/threads/63430-Monstrosity-Area-Display-doesn-t-function):
  where the Area Display option sits and that it does not show in Monstrosity.

See [References](../References.md) for the full list of community projects.
