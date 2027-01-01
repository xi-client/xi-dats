# Typed message tables (DMsg)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 259 files under 311 file IDs, from 55465 to 56282 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 480 to 2339464 bytes |
<!-- xidats:generated:end info -->

## What it is

These tables hold menu labels, names, help, and quest or mission descriptions.
The client loads common tables during startup and reads other rows when their menus or text are needed.
A row can combine text and numbers; [phrase dictionaries](PhraseDictionary.md) also refer to these names.

## Layout

All stored integers are little-endian. A descriptor is a small record giving a field’s offset and type.
Variable-length arrays below describe byte spans, rather than fixed-size C objects.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct DMsgHeader {
    char signature[8];             // +0x00
    uint16_t version;              // +0x08
    uint16_t complement;           // +0x0A
    uint16_t format;               // +0x0C
    uint16_t formatHigh;           // +0x0E
    uint32_t word10;               // +0x10
    uint32_t fileSize;             // +0x14
    uint32_t headerSize;           // +0x18
    uint32_t indexSize;            // +0x1C
    uint32_t rowStride;            // +0x20
    uint32_t dataSize;             // +0x24
    uint32_t rowCount;             // +0x28
    uint32_t word2c;               // +0x2C
    uint8_t reserved[14];          // +0x30
    uint16_t packedSubentryStride; // +0x3E
};
struct DirectoryEntry {
    uint32_t offset;               // +0x00
    uint32_t size;                 // +0x04
};
struct RowHeader {
    uint16_t fieldCount;           // +0x00
    uint16_t reserved;             // +0x02
};
struct FieldEntry {
    uint32_t offset;               // +0x00
    uint32_t type;                 // +0x04
};
struct TextPayload {
    uint16_t kind;                 // +0x00
    uint8_t reserved[26];          // +0x02
    char text[textBytes];          // +0x1C; includes final NUL
    uint8_t padding[paddingBytes]; // +(0x1C + textBytes)
};
struct IntegerPayload {
    uint32_t value;                // +0x00
    uint8_t padding[paddingBytes]; // +0x04; to next payload or row end
};
struct PackedReference {           // runtime version 16 only
    uint32_t offset;               // +0x00
    uint32_t length;               // +0x04
};
#pragma pack(pop)
```

The 64-byte header comes first.
In indexed files, `rowCount` directory entries follow, then the row-data area at `64 + indexSize`.
In fixed files, row `i` starts at `64 + i * rowStride`.
Each row contains its four-byte prefix, `fieldCount` descriptors, then their payloads.
Complementing affects the directory and whole rows, including their padding; the header stays unchanged.

## Fields

The values cover all 311 file IDs, 418,692 rows, and 801,686 field descriptors.
File-ID aliases count separately throughout this page.

All 82,737,608 bytes belong to these parts: header: 19,904, directory: 2,346,048, row prefixes and descriptors: 8,088,256, text prefixes: 17,677,436, text and padding: 53,921,788, integers and padding: 684,176.

### DMsgHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `signature` | `char[8]` | File identifier. | ASCII `d_msg` followed by three zero bytes; 311 headers; one distinct value. |
| 0x08 | `version` | `uint16_t` | Selects byte order or the runtime reference layout. | `1` in all 311 files; client-handled layouts follow. |
| 0x0A | `complement` | `uint16_t` | 0: body bytes stored directly. 1: complement every directory and row byte with XOR 0xFF. | `0` = plain body (24); `1` = XOR 0xFF (287). Other uint16_t values leave the body unchanged (0 files). |
| 0x0C | `format` | `uint16_t` | Standard typed-row format. | `3` (311). |
| 0x0E | `formatHigh` | `uint16_t` | High word of format selector. | `0` (311). |
| 0x10 | `word10` | `uint32_t` | Header metadata, always 3. Header conversion preserves it; row lookup uses other header fields. | `3` (311). |
| 0x14 | `fileSize` | `uint32_t` | Complete file length. | 480 to 2339464 bytes; multiples of 4. |
| 0x18 | `headerSize` | `uint32_t` | Header length; directory starts here. | 64 bytes in all 311 records. |
| 0x1C | `indexSize` | `uint32_t` | Directory length; zero selects fixed rows. | 51 values: 0, 64, 72, 88, 96, 104, 112, 128, 160, 192, 200, 256, 320, 352, 424, 440, 504, 592, 808, 1024, 1376, 1504, 1520, 1560, 1600, 1608, 1616, 1648, 1728, 1792, 2184, 2264, 2280, 2288, 2400, 2784, 4112, 4208, 5120, 6568, 6648, 8192, 8896, 16384, 16912, 32768, 32784, 39208, 90112, 97608, 262144 bytes; multiples of 8. |
| 0x20 | `rowStride` | `uint32_t` | Fixed row length; zero in indexed files. | 8 values: 0, 80, 140, 160, 256, 640, 700, 768 bytes; multiples of 4. |
| 0x24 | `dataSize` | `uint32_t` | Row-data length, excluding header and directory. | 352 to 2339400 bytes; multiples of 4. |
| 0x28 | `rowCount` | `uint32_t` | Number of rows. | 8 to 32768 rows; multiples of 1. |
| 0x2C | `word2c` | `uint32_t` | Header metadata, always 1. Header conversion preserves it; row lookup uses other header fields. | `1` (311). |
| 0x30 | `reserved` | `uint8_t[14]` | Padding. | Always 0. |
| 0x3E | `packedSubentryStride` | `uint16_t` | Number of references per row in the runtime version-16 representation. | 0 in all 311 stored headers. |

| Value | Meaning | Records |
|---|---|---|
| 1 | Little-endian typed rows, as stored in the files. | 311 |
| 16 | Runtime text-reference array; offsets and lengths replace typed rows. | 0 |
| Other uint16_t values | Typed rows with multibyte fields converted from big-endian byte order. | 0 |

The indexed files have `indexSize == rowCount * 8` and `rowStride == 0`.
The fixed files have `indexSize == 0` and `dataSize == rowCount * rowStride`.
Every file has `fileSize == headerSize + indexSize + dataSize`.

### DirectoryEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset` | `uint32_t` | Row start relative to the row-data area. | 0 to 1493484 bytes; multiples of 4. |
| 0x04 | `size` | `uint32_t` | Complete row length. | 44 to 548 bytes; multiples of 4. |

The first row starts at relative offset 0. Rows follow one another with no gaps or overlaps.

### RowHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `fieldCount` | `uint16_t` | Number of descriptors following this prefix. | 9 values: 1, 2, 3, 4, 5, 6, 7, 9, 11 fields; multiples of 1. |
| 0x02 | `reserved` | `uint16_t` | Padding. | Always 0. |

### FieldEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset` | `uint32_t` | Payload start relative to this row. | 12 to 304 bytes; multiples of 4. |
| 0x04 | `type` | `uint32_t` | 0: text payload. 1: unsigned integer payload. | `0` = text (631,337); `1` = unsigned integer (170,349). Other values have no text result and no payload byte-order conversion (0 fields). |

The first payload starts at `4 + 8 * fieldCount`. Payloads follow descriptor order without gaps.
The next descriptor offset bounds a payload; the row end bounds the last payload.

### TextPayload

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `kind` | `uint16_t` | Selects the NUL-terminated text layout. | `1` = text at payload + 28 (631,337 fields); other uint16_t values return no text (0 fields). |
| 0x02 | `reserved` | `uint8_t[26]` | Padding. | Always 0. |
| 0x1C | `text` | `char[]` | Text through its first NUL byte. | Client Shift-JIS based text with formatting controls; 0 to 710 bytes; 98,212 distinct values. One NUL terminator, then zero padding. |
| variable | `padding` | `uint8_t[]` | Padding after the text terminator; always zero. | 0 to 727 bytes; multiples of 1. |

### IntegerPayload

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `value` | `uint32_t` | Numeric field used by the table owning the row; localized dictionary field 0 is an entry ID. | 0 to 3479 integer units; multiples of 1. |
| 0x04 | `padding` | `uint8_t[]` | Padding; always zero. | 5 values: 0, 8, 12, 16, 20 bytes; multiples of 4. |

### PackedReference (in memory)

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset` | `uint32_t` | Text start relative to byte 0x40 of the converted buffer. | 0 for a filtered field; otherwise a byte offset after all references. |
| 0x04 | `length` | `uint32_t` | Text length excluding NUL; zero returns the empty-text fallback. | Runtime byte count; absent from stored files. |

Row and field indexes are zero-based: row 0 is the first entry, and field 0 is its first descriptor.
The table gives the row number its meaning; for example, the skill-name rows described below belong to particular skills.

Version 16 is built in memory for ability and spell text.
It copies the header and stores one eight-byte reference per field, followed by text aligned to four bytes.
The conversion omits strings starting with `#` or `.`.
It sets `packedSubentryStride` to the first row’s field count.
Other non-1, non-16 versions select byte-order conversion in the client.

Text contains formatting controls as well as printable characters.
Preserve its bytes when editing; ordinary Shift-JIS decoders do not interpret the formatting controls or the client’s extended letters.

Two English files hold skill names. In file 55692, row `255 + skill number` is the name for skills 1 to 12, 22 to 27 and 30 to 45. Skills 22, 23 and 24 are the automaton skills Melee, Ranged and Magic. File 55686 has Guarding Skill in row 222 and Evasion Skill in row 224.

### Named English tables

These rows use the same DMsg layout. Field numbers start at zero.

| File ID | Table | Row and fields |
|---|---|---|
| 55686 | Merit labels and help | Row `2 * id` holds the label; row `2 * id + 1` holds help, both in field 0. The [merit definitions](MeritTable.md) distinguish categories from individual merits. |
| 55689 | Pankration display labels | Field 0 holds the text for the requested row index. Row 1 is `Main Job: Warrior`. |
| 55690 | Monster-family text | Going by the values, field 0 is singular and field 1 is plural. Row 1 contains `crab` and `crabs`. |
| 55692 | Augment text | Going by the values, row indexes select formatting templates in field 0. Row 1 contains `{FIR}%+d `. |
| 55695 | Key-item text | Going by the values, numeric field 0 is the item ID and numeric field 1 is its category. Fields 4, 5, and 6 hold its singular name, plural name, and description. |

File 55690 has 512 rows; 428 contain only `.` placeholders.
File 55689 has 4,096 rows; 2,424 contain `.` placeholders.
Keep these slots when using row indexes.
File 55692 has 2,048 rows. Row 0 contains a newline; only row 1022 is empty.
In file 55695, the numeric ID differs from the physical row number in 3,332 of 3,340 rows.

## Reading it

1. Read the header and choose indexed or fixed rows from `indexSize`.
2. Decode the directory and each row with XOR 0xFF when `complement == 1`.
3. Read every descriptor at row offset `4 + 8 * fieldIndex`.
4. For type 0, skip the 28-byte text prefix and read through NUL. For type 1, read one unsigned word.
5. Preserve padding and numeric fields when editing; update sizes and offsets when text grows.

This sample prints raw text bytes and integers from every stored row.

```python
import struct
import sys

def read_dmsg(path):
    b = open(path, 'rb').read()
    assert b[:8] == b'd_msg\0\0\0'
    version, flip, kind, high = struct.unpack_from('<4H', b, 8)
    size, header, index, stride, data, count = struct.unpack_from('<6I', b, 20)
    assert version == 1 and kind == 3 and high == 0
    assert size == len(b) == header + index + data and header == 64
    decode = lambda raw: bytes(x ^ 255 for x in raw) if flip == 1 else raw
    directory = decode(b[64:64 + index])
    assert index == 0 or index == count * 8
    for i in range(count):
        offset, length = (struct.unpack_from('<II', directory, i * 8)
                          if index else (i * stride, stride))
        row = decode(b[64 + index + offset:64 + index + offset + length])
        fields = struct.unpack_from('<H', row)[0]
        result = []
        for j in range(fields):
            p, t = struct.unpack_from('<II', row, 4 + 8 * j)
            if t == 0:
                assert struct.unpack_from('<H', row, p)[0] == 1
                result.append(row[p + 28:row.index(0, p + 28)])
            else:
                assert t == 1
                result.append(struct.unpack_from('<I', row, p)[0])
        yield result

if __name__ == '__main__':
    for row in read_dmsg(sys.argv[1]):
        print(row)
```

## Not known yet

The header stores 3 at +0x10 and 1 at +0x2C. Row lookup does not use either value.
Numeric fields depend on the table. Field numbers start at zero. Quest and mission field 0 is the record’s lookup key. Key-item field 0 is the key-item number. English key-item field 1 selects name grammar. German key-item fields 1, 2, 3 and 6 select name format, suffix mode, noun gender and suffix gender. French key-item fields 1, 3, 4, 7 and 8 select name format, noun gender, elision, suffix gender and suffix elision. French key-item field 2 is fetched but its argument is discarded; it does not change the name. German title fields 0 and 2 give the genders of the two title forms. French title fields 0/1 and 3/4 give gender/elision for the two forms. German monster-family and status-name field 0 gives gender. French field 0 gives gender and field 1 gives elision. Mount field 1 selects the icon beside the mount name.
DMsg stores text bytes and integer fields; it does not define a separate control language. Chat and event messages use the dialog controls. A menu label follows that menu’s text reader. XiString templates use their separate formatter.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10155230` | Loads fixed language and menu tables. |
| `0x101552D0` | Loads startup tables selected by language. |
| `0x101555B0` | Loads a complete table and attaches its buffer. |
| `0x10155C30` | Loads localized dictionary text. |
| `0x10168A00` | Loads localized resource selector 20. |
| `0x10258A10` | Complements directory and row bytes. |
| `0x10258A40` | Converts numeric header fields to host byte order. |
| `0x10258AF0` | Converts directory offsets and sizes to host byte order. |
| `0x10258B10` | Converts a row’s descriptors and numeric payload fields. |
| `0x10258C00` | Returns a row’s field count. |
| `0x10258C20` | Returns text from a type-0 field with payload kind 1. |
| `0x10258C80` | Finds a text field in a fixed-stride source buffer. |
| `0x10258CC0` | Rounds text storage to four bytes. |
| `0x10258CE0` | Filters source strings starting with # or a period. |
| `0x10258D00` | Returns the first source row’s field count. |
| `0x10258D10` | Sizes the version-16 conversion. |
| `0x10258DA0` | Builds the version-16 reference table and strings. |
| `0x10258EF0` | Looks up text through a version-16 reference. |
| `0x10258FA0` | Looks up a row through the directory or fixed stride. |
| `0x10258FE0` | Returns one text subentry. |
| `0x10259080` | Returns text field zero. |
| `0x102590B0` | Attaches a buffer and opens it. |
| `0x102590E0` | Opens the table, decodes directory and rows, and prepares row access. |
| `0x102592D0` | Attaches a header for reading rows separately. |
| `0x10259390` | Returns the row count. |
| `0x102593B0` | Computes a row’s file offset and byte size. |
| `0x10259410` | Decodes a separately loaded row. |
| `0x102594B0` | Creates a reader for a supplied buffer. |
| `0x10258F30` | Returns the unchanged integer in a type-1 field. |
| `0x10259050` | Returns an indexed integer subentry. |
| `0x102592B0` | Attaches a row-reader header and marks owned storage. |
| `0x102592F0` | Computes the directory byte count from the row count. |
| `0x10259300` | Attaches and decodes an owned row directory. |
| `0x10259320` | Complements and converts a separately loaded directory. |
| `0x102593A0` | Returns the fixed row stride. |
| `0x10259450` | Returns a row integer through the directory reader. |
| `0x10259470` | Returns row text through the directory reader. |
| `0x10155760` | Builds names with language-specific articles, number, gender, and suffix fields. |
| `0x101C9780` | Loads the header and directory for cached rows. |
| `0x101C9810` | Reads and decodes a cached row on demand. |
| `0x102250D0` | Loads ability names and help and converts the name table to version 16. |
| `0x102251A0` | Returns an ability command name. |
| `0x10225220` | Returns an ability display name. |
| `0x10225290` | Reads the cached ability-help row. |
| `0x10080300` | Loads and decodes a command-help row. |
| `0x100BDAC0` | Looks up a soul reflector name word. |
| `0x100BDD40` | Inserts cached text into event messages. |
| `0x1025BCD0` | Selects a French article by number and gender. |
| `0x1025BD40` | Selects an article contracted with a preposition. |
| `0x1025BDF0` | Selects a French que or qu’ form. |
| `0x1025BE20` | Selects a preposition string. |
| `0x1025BE60` | Selects a demonstrative form. |
| `0x1025BE90` | Selects a French possessive form. |
| `0x1025BFF0` | Tests text against the stored vowel list. |
| `0x10228830` | Returns a selection-slot row’s primary text. |
| `0x1015ECF0` | Builds a German item-name descriptor from a typed row. |
| `0x1015D4C0` | Reads item-name fields and keeps their text pointers in the item cache. |
| `0x1015D710` | Initializes item text from a typed row. |
| `0x1015EDC0` | Builds a French item name from the row’s grammatical fields. |
| `0x1015ECB0` | Builds an English item-name descriptor from a typed row. |
| `0x1015EC90` | Builds a Japanese item-name descriptor from a typed row. |
| `0x10155B20` | Returns a localized dictionary row’s selected text field. |
| `0x10155970` | Decodes a localized dictionary row into a destination string. |
| `0x1022D690` | Reads a spell-help row’s text. |
| `0x10227B10` | Reads a mount-help row’s text. |
| `0x1015EE10` | Chooses and copies an item’s display-name field. |

## Files

| File ID | DAT path | Contents | Language |
|---|---|---|---|
| 55465 | `ROM/165/84.DAT` | Zone names | English |
| 55466 | `ROM/165/85.DAT` | Short zone names | English |
| 55467 | `ROM/165/86.DAT` | Job names | English |
| 55468 | `ROM/165/87.DAT` | Job abbreviations | English |
| 55469 | `ROM/171/5.DAT` | Race names | English |
| 55470 | `ROM/171/6.DAT` | Character-selection labels | English |
| 55471 | `ROM/175/31.DAT` | Equipment-slot names | English |
| 55472 | `ROM/185/78.DAT` | Einherjar chamber names | English |
| 55473 | `ROM/187/95.DAT` | Soul reflector name words | English |
| 55474 | `ROM/202/48.DAT` | Text fragments including letters and numerals | English |
| 55497 | `ROM/171/7.DAT` | Grammatical articles | German |
| 55498 | `ROM/171/8.DAT` | Grammatical articles and prepositions | French |
| 55525 | `ROM/165/53.DAT` | File-operation and download messages | Japanese |
| 55526 | `ROM/165/54.DAT` | Error messages | Japanese |
| 55528 | `ROM/165/56.DAT` | Game messages | Japanese |
| 55530 | `ROM/165/58.DAT` | Interface labels | Japanese |
| 55531 | `ROM/165/59.DAT` | Menu help | Japanese |
| 55532 | `ROM/165/60.DAT` | Menu titles | Japanese |
| 55533 | `ROM/165/61.DAT` | Character-selection labels | Japanese |
| 55534 | `ROM/165/62.DAT` | Region names | Japanese |
| 55535 | `ROM/165/63.DAT` | Zone names | Japanese |
| 55536 | `ROM/165/64.DAT` | Job names | Japanese |
| 55537 | `ROM/165/65.DAT` | Weather names | Japanese |
| 55538 | `ROM/165/66.DAT` | Day names | Japanese |
| 55539 | `ROM/165/67.DAT` | Direction names | Japanese |
| 55540 | `ROM/165/68.DAT` | Moon-phase names | Japanese |
| 55546 | `ROM/175/32.DAT` | Equipment-slot names | Japanese |
| 55554 | `ROM/324/58.DAT` | Job traits and help | Japanese |
| 55556 | `ROM/327/123.DAT` | Emote names and help | Japanese |
| 55559 | `ROM/333/15.DAT` | Battle objectives | Japanese |
| 55560 | `ROM/333/33.DAT` | Number labels | Japanese |
| 55561 | `ROM/351/82.DAT` | Mount names | Japanese |
| 55562 | `ROM/351/83.DAT` | Mount help | Japanese |
| 55563 | `ROM/384/120.DAT` | HP/MP and parameter labels | Japanese |
| 55565 | `ROM/166/115.DAT` | Blue magic help | Japanese |
| 55566 | `ROM/169/74.DAT` | HP/MP and parameter labels | Japanese |
| 55567 | `ROM/173/88.DAT` | Command help | Japanese |
| 55568 | `ROM/187/66.DAT` | Chocobo-race labels | Japanese |
| 55569 | `ROM/187/67.DAT` | Job and character labels | Japanese |
| 55570 | `ROM/188/37.DAT` | Monster-family names | Japanese |
| 55571 | `ROM/219/85.DAT` | Moblin Maze Mongers rune help | Japanese |
| 55572 | `ROM/220/57.DAT` | Element and augment labels | Japanese |
| 55573 | `ROM/311/73.DAT` | Companion speech | Japanese |
| 55574 | `ROM/314/61.DAT` | Job labels | Japanese |
| 55575 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55576 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55577 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55578 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55579 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55580 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55581 | `ROM/181/68.DAT` | Ability names | Japanese |
| 55582 | `ROM/181/69.DAT` | Spell names | Japanese |
| 55583 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55584 | `ROM/180/77.DAT` | Titles | Japanese |
| 55585 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55586 | `ROM/176/46.DAT` | San d’Oria quests | Japanese |
| 55587 | `ROM/176/47.DAT` | Bastok quests | Japanese |
| 55588 | `ROM/176/48.DAT` | Windurst quests | Japanese |
| 55589 | `ROM/176/49.DAT` | Jeuno quests | Japanese |
| 55590 | `ROM/176/50.DAT` | Other-area quests | Japanese |
| 55591 | `ROM/176/51.DAT` | Quest labels and descriptions | Japanese |
| 55592 | `ROM/176/52.DAT` | Aht Urhgan quests | Japanese |
| 55593 | `ROM/242/63.DAT` | Abyssea quests | Japanese |
| 55594 | `ROM/175/34.DAT` | Key-item names and descriptions | Japanese |
| 55595 | `ROM/176/53.DAT` | San d’Oria missions | Japanese |
| 55596 | `ROM/176/54.DAT` | Bastok missions | Japanese |
| 55597 | `ROM/176/55.DAT` | Windurst missions | Japanese |
| 55598 | `ROM/176/56.DAT` | Rise of the Zilart missions | Japanese |
| 55599 | `ROM/176/57.DAT` | Chains of Promathia missions | Japanese |
| 55600 | `ROM/176/58.DAT` | Assault missions | Japanese |
| 55601 | `ROM/176/59.DAT` | Treasures of Aht Urhgan missions | Japanese |
| 55602 | `ROM/196/3.DAT` | Crystal War quests | Japanese |
| 55603 | `ROM/196/4.DAT` | Wings of the Goddess missions | Japanese |
| 55604 | `ROM/196/5.DAT` | Campaign operations | Japanese |
| 55605 | `ROM/180/101.DAT` | Status-effect names | Japanese |
| 55606 | `ROM/180/101.DAT` | Status-effect names | Japanese |
| 55607 | `ROM/180/101.DAT` | Status-effect names | Japanese |
| 55608 | `ROM/180/101.DAT` | Status-effect names | Japanese |
| 55609 | `ROM/180/101.DAT` | Status-effect names | Japanese |
| 55610 | `ROM/180/101.DAT` | Status-effect names | Japanese |
| 55611 | `ROM/180/101.DAT` | Status-effect names | Japanese |
| 55612 | `ROM/180/101.DAT` | Status-effect names | Japanese |
| 55613 | `ROM/181/70.DAT` | Weapon-skill help | Japanese |
| 55614 | `ROM/181/71.DAT` | Spell help | Japanese |
| 55615 | `ROM/222/17.DAT` | A Crystalline Prophecy missions | Japanese |
| 55616 | `ROM/223/10.DAT` | A Moogle Kupo d’Etat missions | Japanese |
| 55617 | `ROM/223/11.DAT` | A Shantotto Ascension missions | Japanese |
| 55618 | `ROM/293/66.DAT` | Seekers of Adoulin missions | Japanese |
| 55619 | `ROM/293/67.DAT` | Adoulin quests | Japanese |
| 55620 | `ROM/293/68.DAT` | Coalition assignments | Japanese |
| 55621 | `ROM/333/3.DAT` | Rhapsodies of Vana’diel missions | Japanese |
| 55622 | `ROM/364/35.DAT` | The Voracious Resurgence missions | Japanese |
| 55645 | `ROM/165/69.DAT` | File-operation and download messages | English |
| 55646 | `ROM/165/70.DAT` | Error messages | English |
| 55648 | `ROM/165/72.DAT` | Game messages | English |
| 55650 | `ROM/165/74.DAT` | Interface labels | English |
| 55651 | `ROM/165/75.DAT` | Menu help | English |
| 55652 | `ROM/165/76.DAT` | Menu titles | English |
| 55653 | `ROM/165/77.DAT` | Character-selection labels | English |
| 55654 | `ROM/165/78.DAT` | Region names | English |
| 55657 | `ROM/165/79.DAT` | Weather names | English |
| 55658 | `ROM/165/80.DAT` | Day names | English |
| 55659 | `ROM/165/81.DAT` | Direction names | English |
| 55660 | `ROM/165/82.DAT` | Moon-phase names | English |
| 55661 | `ROM/165/83.DAT` | Short zone names | English |
| 55666 | `ROM/175/33.DAT` | Equipment-slot names | English |
| 55674 | `ROM/324/59.DAT` | Job traits and help | English |
| 55676 | `ROM/327/124.DAT` | Emote names and help | English |
| 55679 | `ROM/333/16.DAT` | Battle objectives | English |
| 55680 | `ROM/333/34.DAT` | Number labels | English |
| 55681 | `ROM/351/84.DAT` | Mount names | English |
| 55682 | `ROM/351/85.DAT` | Mount help | English |
| 55683 | `ROM/384/121.DAT` | HP/MP and parameter labels | English |
| 55685 | `ROM/166/116.DAT` | Blue magic help | English |
| 55686 | `ROM/169/75.DAT` | Merit category and merit labels with paired help; includes skill and parameter labels | English |
| 55687 | `ROM/173/89.DAT` | Command help | English |
| 55688 | `ROM/187/69.DAT` | Chocobo-race labels | English |
| 55689 | `ROM/187/70.DAT` | Pankration display labels | English |
| 55690 | `ROM/188/38.DAT` | Monster-family names | English |
| 55691 | `ROM/219/86.DAT` | Moblin Maze Mongers rune help | English |
| 55692 | `ROM/220/58.DAT` | Going by the values, augment text templates and skill labels | English |
| 55693 | `ROM/311/74.DAT` | Companion speech | English |
| 55694 | `ROM/314/62.DAT` | Job labels | English |
| 55695 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55696 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55697 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55698 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55699 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55700 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55701 | `ROM/181/72.DAT` | Ability names | English |
| 55702 | `ROM/181/73.DAT` | Spell names | English |
| 55703 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55704 | `ROM/180/78.DAT` | Titles | English |
| 55705 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55706 | `ROM/176/60.DAT` | San d’Oria quests | English |
| 55707 | `ROM/176/61.DAT` | Bastok quests | English |
| 55708 | `ROM/176/62.DAT` | Windurst quests | English |
| 55709 | `ROM/176/63.DAT` | Jeuno quests | English |
| 55710 | `ROM/176/64.DAT` | Other-area quests | English |
| 55711 | `ROM/176/65.DAT` | Quest labels and descriptions | English |
| 55712 | `ROM/176/66.DAT` | Aht Urhgan quests | English |
| 55713 | `ROM/242/64.DAT` | Abyssea quests | English |
| 55714 | `ROM/175/35.DAT` | Key-item names and descriptions | English |
| 55715 | `ROM/176/67.DAT` | San d’Oria missions | English |
| 55716 | `ROM/176/68.DAT` | Bastok missions | English |
| 55717 | `ROM/176/69.DAT` | Windurst missions | English |
| 55718 | `ROM/176/70.DAT` | Rise of the Zilart missions | English |
| 55719 | `ROM/176/71.DAT` | Chains of Promathia missions | English |
| 55720 | `ROM/176/72.DAT` | Assault missions | Japanese and English |
| 55721 | `ROM/176/73.DAT` | Treasures of Aht Urhgan missions | English |
| 55722 | `ROM/196/6.DAT` | Crystal War quests | English |
| 55723 | `ROM/196/7.DAT` | Wings of the Goddess missions | English |
| 55724 | `ROM/196/8.DAT` | Campaign operations | English |
| 55725 | `ROM/180/102.DAT` | Status-effect names | English |
| 55726 | `ROM/180/102.DAT` | Status-effect names | English |
| 55727 | `ROM/180/102.DAT` | Status-effect names | English |
| 55728 | `ROM/180/102.DAT` | Status-effect names | English |
| 55729 | `ROM/180/102.DAT` | Status-effect names | English |
| 55730 | `ROM/180/102.DAT` | Status-effect names | English |
| 55731 | `ROM/180/102.DAT` | Status-effect names | English |
| 55732 | `ROM/180/102.DAT` | Status-effect names | English |
| 55733 | `ROM/181/74.DAT` | Weapon-skill help | English |
| 55734 | `ROM/181/75.DAT` | Spell help | English |
| 55735 | `ROM/222/18.DAT` | A Crystalline Prophecy missions | English |
| 55736 | `ROM/223/12.DAT` | A Moogle Kupo d’Etat missions | English |
| 55737 | `ROM/223/13.DAT` | A Shantotto Ascension missions | English |
| 55738 | `ROM/293/69.DAT` | Seekers of Adoulin missions | English |
| 55739 | `ROM/293/70.DAT` | Adoulin quests | English |
| 55740 | `ROM/293/71.DAT` | Coalition assignments | English |
| 55741 | `ROM/333/4.DAT` | Rhapsodies of Vana’diel missions | English |
| 55742 | `ROM/364/36.DAT` | The Voracious Resurgence missions | English |
| 55765 | `ROM/176/77.DAT` | File-operation and download messages | German |
| 55766 | `ROM/176/78.DAT` | Error messages | German |
| 55768 | `ROM/176/80.DAT` | Game messages | German |
| 55770 | `ROM/176/82.DAT` | Interface labels | German |
| 55771 | `ROM/176/83.DAT` | Menu help | German |
| 55772 | `ROM/176/84.DAT` | Menu titles | German |
| 55773 | `ROM/176/85.DAT` | Character-selection labels | German |
| 55774 | `ROM/176/86.DAT` | Region names | German |
| 55775 | `ROM/176/87.DAT` | Zone names | German |
| 55776 | `ROM/176/88.DAT` | Job names | German |
| 55777 | `ROM/176/89.DAT` | Weather names | German |
| 55778 | `ROM/176/90.DAT` | Day names | German |
| 55779 | `ROM/176/91.DAT` | Direction names | German |
| 55780 | `ROM/176/92.DAT` | Moon-phase names | German |
| 55781 | `ROM/176/93.DAT` | Short zone names | German |
| 55782 | `ROM/176/94.DAT` | Character-selection labels | German |
| 55783 | `ROM/176/95.DAT` | Race names | German |
| 55786 | `ROM/176/97.DAT` | Equipment-slot names | German |
| 55794 | `ROM/324/59.DAT` | Job traits and help | English |
| 55795 | `ROM/327/124.DAT` | Emote names and help | English |
| 55796 | `ROM/327/124.DAT` | Emote names and help | English |
| 55799 | `ROM/333/16.DAT` | Battle objectives | English |
| 55800 | `ROM/333/34.DAT` | Number labels | English |
| 55801 | `ROM/351/84.DAT` | Mount names | English |
| 55802 | `ROM/351/85.DAT` | Mount help | English |
| 55803 | `ROM/384/121.DAT` | HP/MP and parameter labels | English and numeric labels |
| 55805 | `ROM/176/98.DAT` | Blue magic help | German |
| 55806 | `ROM/176/99.DAT` | HP/MP and parameter labels | English and numeric labels |
| 55807 | `ROM/176/100.DAT` | Command help | German |
| 55808 | `ROM/187/72.DAT` | Chocobo-race labels | German |
| 55809 | `ROM/187/73.DAT` | Job and character labels | German |
| 55810 | `ROM/188/39.DAT` | Monster-family names | German |
| 55811 | `ROM/219/87.DAT` | Moblin Maze Mongers rune help | German |
| 55812 | `ROM/220/59.DAT` | Element and augment labels | English |
| 55813 | `ROM/311/75.DAT` | Companion speech | German |
| 55814 | `ROM/314/63.DAT` | Job labels | German |
| 55821 | `ROM/181/76.DAT` | Ability names | German |
| 55822 | `ROM/181/77.DAT` | Spell names | German |
| 55824 | `ROM/180/79.DAT` | Titles | German |
| 55825 | `ROM/176/109.DAT` | Key-item names and descriptions | German |
| 55826 | `ROM/176/110.DAT` | San d’Oria quests | German |
| 55827 | `ROM/176/111.DAT` | Bastok quests | German |
| 55828 | `ROM/176/112.DAT` | Windurst quests | German |
| 55829 | `ROM/176/113.DAT` | Jeuno quests | German |
| 55830 | `ROM/176/114.DAT` | Other-area quests | German |
| 55831 | `ROM/176/115.DAT` | Quest labels and descriptions | German |
| 55832 | `ROM/176/116.DAT` | Aht Urhgan quests | German |
| 55833 | `ROM/242/65.DAT` | Abyssea quests | German |
| 55834 | `ROM/176/109.DAT` | Key-item names and descriptions | German |
| 55835 | `ROM/176/117.DAT` | San d’Oria missions | German |
| 55836 | `ROM/176/118.DAT` | Bastok missions | German |
| 55837 | `ROM/176/119.DAT` | Windurst missions | German |
| 55838 | `ROM/176/120.DAT` | Rise of the Zilart missions | German |
| 55839 | `ROM/176/121.DAT` | Chains of Promathia missions | German |
| 55840 | `ROM/176/122.DAT` | Assault missions | Japanese and German |
| 55841 | `ROM/176/123.DAT` | Treasures of Aht Urhgan missions | German |
| 55842 | `ROM/196/9.DAT` | Crystal War quests | German |
| 55843 | `ROM/196/10.DAT` | Wings of the Goddess missions | German |
| 55844 | `ROM/196/11.DAT` | Campaign operations | German |
| 55852 | `ROM/180/103.DAT` | Status-effect names | German |
| 55853 | `ROM/181/78.DAT` | Weapon-skill help | German |
| 55854 | `ROM/181/79.DAT` | Spell help | German |
| 55855 | `ROM/222/19.DAT` | A Crystalline Prophecy missions | German |
| 55856 | `ROM/223/14.DAT` | A Moogle Kupo d’Etat missions | German |
| 55857 | `ROM/223/15.DAT` | A Shantotto Ascension missions | German |
| 55858 | `ROM/293/72.DAT` | Seekers of Adoulin missions | German |
| 55859 | `ROM/293/73.DAT` | Adoulin quests | German |
| 55860 | `ROM/293/74.DAT` | Coalition assignments | German |
| 55861 | `ROM/333/4.DAT` | Rhapsodies of Vana’diel missions | English |
| 55862 | `ROM/364/36.DAT` | The Voracious Resurgence missions | English |
| 56185 | `ROM/178/16.DAT` | File-operation and download messages | French |
| 56186 | `ROM/178/17.DAT` | Error messages | French |
| 56188 | `ROM/178/19.DAT` | Game messages | French |
| 56190 | `ROM/178/21.DAT` | Interface labels | French |
| 56191 | `ROM/178/22.DAT` | Menu help | French |
| 56192 | `ROM/178/23.DAT` | Menu titles | French |
| 56193 | `ROM/178/24.DAT` | Character-selection labels | French |
| 56194 | `ROM/178/25.DAT` | Region names | French |
| 56195 | `ROM/178/26.DAT` | Zone names | French |
| 56196 | `ROM/178/27.DAT` | Job names | French |
| 56197 | `ROM/178/28.DAT` | Weather names | French |
| 56198 | `ROM/178/29.DAT` | Day names | French |
| 56199 | `ROM/178/30.DAT` | Direction names | French |
| 56200 | `ROM/178/31.DAT` | Moon-phase names | French |
| 56201 | `ROM/178/32.DAT` | Short zone names | French |
| 56202 | `ROM/178/33.DAT` | Character-selection labels | French |
| 56203 | `ROM/178/34.DAT` | Race names | French |
| 56206 | `ROM/178/36.DAT` | Equipment-slot names | French |
| 56214 | `ROM/324/59.DAT` | Job traits and help | English |
| 56215 | `ROM/327/124.DAT` | Emote names and help | English |
| 56216 | `ROM/327/124.DAT` | Emote names and help | English |
| 56219 | `ROM/333/16.DAT` | Battle objectives | English |
| 56220 | `ROM/333/34.DAT` | Number labels | English |
| 56221 | `ROM/351/84.DAT` | Mount names | English |
| 56222 | `ROM/351/85.DAT` | Mount help | English |
| 56223 | `ROM/384/121.DAT` | HP/MP and parameter labels | English and numeric labels |
| 56225 | `ROM/178/37.DAT` | Blue magic help | French |
| 56226 | `ROM/178/38.DAT` | HP/MP and parameter labels | English and numeric labels |
| 56227 | `ROM/178/39.DAT` | Command help | French |
| 56228 | `ROM/187/75.DAT` | Chocobo-race labels | French |
| 56229 | `ROM/187/76.DAT` | Job and character labels | French |
| 56230 | `ROM/188/40.DAT` | Monster-family names | French |
| 56231 | `ROM/219/88.DAT` | Moblin Maze Mongers rune help | French |
| 56232 | `ROM/220/60.DAT` | Element and augment labels | English |
| 56233 | `ROM/311/76.DAT` | Companion speech | French |
| 56234 | `ROM/314/64.DAT` | Job labels | French |
| 56241 | `ROM/181/80.DAT` | Ability names | French |
| 56242 | `ROM/181/81.DAT` | Spell names | French |
| 56244 | `ROM/180/80.DAT` | Titles | French |
| 56245 | `ROM/178/48.DAT` | Key-item names and descriptions | French |
| 56246 | `ROM/178/49.DAT` | San d’Oria quests | French |
| 56247 | `ROM/178/50.DAT` | Bastok quests | French |
| 56248 | `ROM/178/51.DAT` | Windurst quests | French |
| 56249 | `ROM/178/52.DAT` | Jeuno quests | French |
| 56250 | `ROM/178/53.DAT` | Other-area quests | French |
| 56251 | `ROM/178/54.DAT` | Quest labels and descriptions | French |
| 56252 | `ROM/178/55.DAT` | Aht Urhgan quests | French |
| 56253 | `ROM/242/66.DAT` | Abyssea quests | French |
| 56254 | `ROM/178/48.DAT` | Key-item names and descriptions | French |
| 56255 | `ROM/178/56.DAT` | San d’Oria missions | French |
| 56256 | `ROM/178/57.DAT` | Bastok missions | French |
| 56257 | `ROM/178/58.DAT` | Windurst missions | French |
| 56258 | `ROM/178/59.DAT` | Rise of the Zilart missions | French |
| 56259 | `ROM/178/60.DAT` | Chains of Promathia missions | French |
| 56260 | `ROM/178/61.DAT` | Assault missions | Japanese and French |
| 56261 | `ROM/178/62.DAT` | Treasures of Aht Urhgan missions | French |
| 56262 | `ROM/196/12.DAT` | Crystal War quests | French |
| 56263 | `ROM/196/13.DAT` | Wings of the Goddess missions | French |
| 56264 | `ROM/196/14.DAT` | Campaign operations | French |
| 56272 | `ROM/180/104.DAT` | Status-effect names | French |
| 56273 | `ROM/181/82.DAT` | Weapon-skill help | French |
| 56274 | `ROM/181/83.DAT` | Spell help | French |
| 56275 | `ROM/222/20.DAT` | A Crystalline Prophecy missions | French |
| 56276 | `ROM/223/16.DAT` | A Moogle Kupo d’Etat missions | French |
| 56277 | `ROM/223/17.DAT` | A Shantotto Ascension missions | French |
| 56278 | `ROM/293/75.DAT` | Seekers of Adoulin missions | French |
| 56279 | `ROM/293/76.DAT` | Adoulin quests | French |
| 56280 | `ROM/293/77.DAT` | Coalition assignments | French |
| 56281 | `ROM/333/4.DAT` | Rhapsodies of Vana’diel missions | English |
| 56282 | `ROM/364/36.DAT` | The Voracious Resurgence missions | English |

Language names describe the main text. Tables also retain untranslated Japanese or English placeholders.

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 55465–55474 (10 files) | `ROM/165/84.DAT` to `ROM/202/48.DAT` | 616 to 46968 |
| 55497–55498 (2 files) | `ROM/171/7.DAT` to `ROM/171/8.DAT` | 1404 to 2452 |
| 55525–55526 (2 files) | `ROM/165/53.DAT` to `ROM/165/54.DAT` | 1356 to 19652 |
| 55528 | `ROM/165/56.DAT` | 27492 |
| 55530–55540 (11 files) | `ROM/165/58.DAT` to `ROM/165/68.DAT` | 480 to 108312 |
| 55546 | `ROM/175/32.DAT` | 972 |
| 55554 | `ROM/324/58.DAT` | 661812 |
| 55556 | `ROM/327/123.DAT` | 13684 |
| 55559–55563 (5 files) | `ROM/333/15.DAT` to `ROM/384/120.DAT` | 3184 to 39840 |
| 55565–55622 (58 files) | `ROM/166/115.DAT` to `ROM/364/35.DAT` | 6492 to 2339464 |
| 55645–55646 (2 files) | `ROM/165/69.DAT` to `ROM/165/70.DAT` | 1772 to 20336 |
| 55648 | `ROM/165/72.DAT` | 28424 |
| 55650–55654 (5 files) | `ROM/165/74.DAT` to `ROM/165/78.DAT` | 3556 to 110008 |
| 55657–55661 (5 files) | `ROM/165/79.DAT` to `ROM/165/83.DAT` | 544 to 19556 |
| 55666 | `ROM/175/33.DAT` | 956 |
| 55674 | `ROM/324/59.DAT` | 668800 |
| 55676 | `ROM/327/124.DAT` | 15444 |
| 55679–55683 (5 files) | `ROM/333/16.DAT` to `ROM/384/121.DAT` | 3184 to 40184 |
| 55685–55742 (58 files) | `ROM/166/116.DAT` to `ROM/364/36.DAT` | 6632 to 2338064 |
| 55765–55766 (2 files) | `ROM/176/77.DAT` to `ROM/176/78.DAT` | 1860 to 20928 |
| 55768 | `ROM/176/80.DAT` | 23376 |
| 55770–55783 (14 files) | `ROM/176/82.DAT` to `ROM/176/95.DAT` | 536 to 85960 |
| 55786 | `ROM/176/97.DAT` | 964 |
| 55794–55796 (3 files) | `ROM/324/59.DAT` to `ROM/327/124.DAT` | 15444 to 668800 |
| 55799–55803 (5 files) | `ROM/333/16.DAT` to `ROM/384/121.DAT` | 3184 to 40184 |
| 55805–55814 (10 files) | `ROM/176/98.DAT` to `ROM/314/63.DAT` | 4336 to 1737140 |
| 55821–55822 (2 files) | `ROM/181/76.DAT` to `ROM/181/77.DAT` | 143424 to 450624 |
| 55824–55844 (21 files) | `ROM/180/79.DAT` to `ROM/196/11.DAT` | 15424 to 1749364 |
| 55852–55862 (11 files) | `ROM/180/103.DAT` to `ROM/364/36.DAT` | 7744 to 720960 |
| 56185–56186 (2 files) | `ROM/178/16.DAT` to `ROM/178/17.DAT` | 1948 to 20896 |
| 56188 | `ROM/178/19.DAT` | 23384 |
| 56190–56203 (14 files) | `ROM/178/21.DAT` to `ROM/178/34.DAT` | 592 to 87028 |
| 56206 | `ROM/178/36.DAT` | 968 |
| 56214–56216 (3 files) | `ROM/324/59.DAT` to `ROM/327/124.DAT` | 15444 to 668800 |
| 56219–56223 (5 files) | `ROM/333/16.DAT` to `ROM/384/121.DAT` | 3184 to 40184 |
| 56225–56234 (10 files) | `ROM/178/37.DAT` to `ROM/314/64.DAT` | 4480 to 1755736 |
| 56241–56242 (2 files) | `ROM/181/80.DAT` to `ROM/181/81.DAT` | 143424 to 450624 |
| 56244–56264 (21 files) | `ROM/180/80.DAT` to `ROM/196/14.DAT` | 15424 to 1747964 |
| 56272–56282 (11 files) | `ROM/180/104.DAT` to `ROM/364/36.DAT` | 7744 to 720960 |

</details>
<!-- xidats:generated:end files -->
