# Chat phrase dictionaries

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 5 files under 5 file IDs, from 33185 to 56205 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 36798 to 68947 bytes |
<!-- xidats:generated:end info -->

## What it is

These dictionaries hold categories and phrases for chat completion and auto-translate text.
The client loads the localized dictionary when it initializes text input and reloads it when completion language changes.
Some phrases refer to spell, job, or ability names in [DMsg tables](DMsg.md).

## Layout

A packed identifier is four bytes that identify a category or a phrase without storing its text in chat.
Multibyte integers in group headers are little-endian.
Variable-length arrays below describe byte spans, rather than fixed-size C objects.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct PhraseId {
    uint8_t type;         // +0x00
    uint8_t language;     // +0x01
    uint8_t groupId;      // +0x02
    uint8_t wordId;       // +0x03
};
struct PhraseGroup {
    uint8_t type;         // +0x00
    uint8_t language;     // +0x01
    uint8_t groupId;      // +0x02
    uint8_t wordId;       // +0x03
    char name[32];        // +0x04
    char reading[32];     // +0x24
    int32_t wordCount;    // +0x44
    int32_t payloadSize;  // +0x48
};
struct PhraseRecord {
    PhraseId id;          // +0x00
    uint8_t primaryLength;// +0x04
    char primary[primaryLength]; // +0x05; includes NUL
    // Present only in a two-field record:
    uint8_t secondaryLength; // +(0x05 + primaryLength)
    char secondary[secondaryLength]; // +(0x06 + primaryLength); includes NUL
};
#pragma pack(pop)
```

The first 76-byte group header starts at file offset zero.
Its payload follows immediately and contains `wordCount` variable-length records.
The next group starts at `groupStart + 76 + payloadSize`; repeat through EOF.

## Fields

The values cover all five files, 244 group headers, and 14,474 phrase records.

### PhraseGroup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `type` | `uint8_t` | Selects a phrase family and how its text is resolved. | Type meanings and both group/phrase counts follow the PhraseId table. |
| 0x01 | `language` | `uint8_t` | 1: Japanese; 2: English; 3: German; 4: French. | `1` (80); `2` (80); `3` (42); `4` (42). |
| 0x02 | `groupId` | `uint8_t` | Category number; matches its phrases. | `1` (6); `2` (6); `3` (6); `4` (6); `5` (6); `6` (6); `7` (6); `8` (6); `9` (6); `10` (6); `11` (6); `12` (6); `13` (6); `14` (6); `15` (6); `16` (6); `17` (6); `18` (6); `19` (6); `20` (6); `21` (6); `22` (6); `23` (6); `24` (6); `25` (6); `26` (6); `27` (6); `28` (6); `29` (6); `30` (6); `31` (6); `32` (6); `33` (6); `34` (6); `35` (6); `36` (6); `37` (6); `38` (6); `39` (4); `40` (4); `41` (4); `42` (4). |
| 0x03 | `wordId` | `uint8_t` | Zero identifies the category itself. | `0` (244). |
| 0x04 | `name` | `char[32]` | Category display text. | Client Shift-JIS based text; 6 to 25 bytes; 162 distinct values. NUL-terminated in a 32-byte field; retain bytes after NUL. |
| 0x24 | `reading` | `char[32]` | Category reading used for text matching. | Client Shift-JIS based text; 4 to 20 bytes; 162 distinct values. NUL-terminated and zero-padded to 32 bytes. |
| 0x44 | `wordCount` | `int32_t` | Number of phrase records in this group. | 47 values: 3, 4, 5, 7, 8, 11, 12, 13, 14, 15, 16, 18, 19, 20, 22, 25, 27, 30, 31, 39, 40, 41, 52, 53, 57, 70, 77, 79, 85, 93, 100, 103, 106, 119, 123, 130, 131, 139, 192, 204, 207, 211, 215, 220, 226, 233, 244 records; multiples of 1. |
| 0x48 | `payloadSize` | `int32_t` | Byte length of all phrase records in this group. | 36 to 6289 bytes; multiples of 1. |

Category-name fields in file 33185 retain nonzero bytes after NUL in 34 of its 76 headers.
The other 210 name fields and all 244 reading fields have zero bytes after NUL.
The client copies the name and reading only through their first NUL.

### Category numbers

| Value | Meaning | Group headers | Phrase records |
|---|---|---|---|
| 1 | Greetings | 6 | 118 |
| 2 | Questions | 6 | 72 |
| 3 | Answers | 6 | 88 |
| 4 | Check | 6 | 48 |
| 5 | Tactics | 6 | 178 |
| 6 | Controller | 6 | 114 |
| 7 | Keyboard | 6 | 120 |
| 8 | Game Terms | 6 | 1,088 |
| 9 | Modes of Transport | 6 | 18 |
| 10 | Races | 6 | 42 |
| 11 | Settings & Setup | 6 | 150 |
| 12 | Titles | 6 | 288 |
| 13 | Text Commands | 6 | 1,122 |
| 14 | Locations | 6 | 114 |
| 15 | Groups | 6 | 56 |
| 16 | Jobs | 6 | 124 |
| 17 | Time | 6 | 312 |
| 18 | Trade | 6 | 66 |
| 19 | Organize | 6 | 96 |
| 20 | Place Names | 6 | 1,344 |
| 21 | Reasons | 6 | 94 |
| 22 | Languages | 6 | 116 |
| 23 | Online Status | 6 | 30 |
| 24 | Skills | 6 | 242 |
| 25 | Shops | 6 | 120 |
| 26 | Fiends | 6 | 150 |
| 27 | Spells | 6 | 1,014 |
| 28 | Songs | 6 | 174 |
| 29 | Equipment | 6 | 462 |
| 30 | General Terms | 6 | 1,268 |
| 31 | Job Abilities | 6 | 1,182 |
| 32 | Job Traits | 6 | 454 |
| 33 | Weapon Skills | 6 | 1,194 |
| 34 | Ninjutsu | 6 | 76 |
| 35 | Avatars | 6 | 82 |
| 36 | Pet Commands | 6 | 558 |
| 37 | Equipment Area | 6 | 96 |
| 38 | Blue Magic | 6 | 688 |
| 39 | Place Names 2 | 4 | 372 |
| 40 | Game Terms 2 | 4 | 280 |
| 41 | Expansions | 4 | 52 |
| 42 | Job Abilities2 | 4 | 212 |

### PhraseId

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `type` | `uint8_t` | Selects a phrase family and how its text is resolved. | Type meanings and counts follow this table. |
| 0x01 | `language` | `uint8_t` | Same language numbering as the group header. | `1` (4,552); `2` (4,552); `3` (2,685); `4` (2,685). |
| 0x02 | `groupId` | `uint8_t` | Category number from the parent group. | `1` (118); `2` (72); `3` (88); `4` (48); `5` (178); `6` (114); `7` (120); `8` (1,088); `9` (18); `10` (42); `11` (150); `12` (288); `13` (1,122); `14` (114); `15` (56); `16` (124); `17` (312); `18` (66); `19` (96); `20` (1,344); `21` (94); `22` (116); `23` (30); `24` (242); `25` (120); `26` (150); `27` (1,014); `28` (174); `29` (462); `30` (1,268); `31` (1,182); `32` (454); `33` (1,194); `34` (76); `35` (82); `36` (558); `37` (96); `38` (688); `39` (372); `40` (280); `41` (52); `42` (212). |
| 0x03 | `wordId` | `uint8_t` | One-based phrase number within its category. | 1 to 244 ID units; multiples of 1. |

For categories loaded from dictionary files, category lookup matches `groupId`; it does not distinguish types 2 and 4.
Type matching is used for extra categories built at runtime.
The type byte is an enum, not a set of flags.

| Value | Meaning | Group headers | Phrase records |
|---|---|---|---|
| 0 | Select a dictionary category; an entirely zero identifier requests all completion categories. | 0 | 0 |
| 1 | Dictionary category loaded regardless of its language byte. | 0 | 0 |
| 2 | Select a stored dictionary category and phrase by category/word number. | 206 | 12,607 |
| 3 | Select a dictionary category; the default category request uses type 3, English, Greetings. | 0 | 0 |
| 4 | Select a stored dictionary category and phrase by category/word number. | 38 | 1,867 |
| 5 | Select a dictionary category by category/word number. | 0 | 0 |
| 6 | Inline text when used in a chat phrase marker; no auto-translate signs or colours are added. | 0 | 0 |
| 7 | Resolve item name at ID `256 * groupId + wordId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 8 | Resolve item name at ID 0. One stored text field, including in Japanese and French. | 0 | 0 |
| 9 | Resolve item name at ID `wordId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 10 | Resolve item name at ID `256 * groupId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 11 | Resolve item name at ID `256 * groupId + wordId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 12 | Resolve item name at ID 0. One stored text field, including in Japanese and French. | 0 | 0 |
| 13 | Resolve item name at ID `wordId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 14 | Resolve item name at ID `256 * groupId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 15 | Resolve item name at ID `256 * groupId + wordId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 16 | Resolve item name at ID 0. One stored text field, including in Japanese and French. | 0 | 0 |
| 17 | Resolve item name at ID `wordId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 18 | Resolve item name at ID `256 * groupId`. One stored text field, including in Japanese and French. | 0 | 0 |
| 19 | Resolve localized dictionary text at ID `256 * groupId + wordId`. Uses the dictionary-name completion family. | 0 | 0 |
| 20 | Resolve localized dictionary text at ID 0. Uses the dictionary-name completion family. | 0 | 0 |
| 21 | Resolve localized dictionary text at ID `wordId`. Uses the dictionary-name completion family. | 0 | 0 |
| 22 | Resolve localized dictionary text at ID `256 * groupId`. Uses the dictionary-name completion family. | 0 | 0 |
| 23 to 255 | Use the localized dictionary family with lookup ID 0; no additional ID-decoding case. | 0 | 0 |

A resolved ID of zero uses the family’s cached category label when available.
For types below 7, `wordId = 0` selects the category label, while 1 selects its first phrase.
For example, category 1 is Greetings and category 27 is Spells, as listed above.
The language byte chooses record parsing as well as localization: 1 is Japanese (two fields),
2 English (one), 3 German (one), and 4 French (two, with optional alternate matches).
Other language bytes use the one-field parser; none occur in the files.

### PhraseRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `id` | `PhraseId` | Completion identifier. | The four bytes described above. |
| 0x04 | `primaryLength` | `uint8_t` | Primary field length, including its final NUL. | 51 values: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 50, 55, 57, 71 bytes; multiples of 1. |
| 0x05 | `primary` | `char[]` | Display text or an inline name reference. | Client Shift-JIS based text or ASCII reference; 1 to 70 bytes; 5,399 distinct values. One final NUL; no padding. |
| variable | `secondaryLength` | `uint8_t` | Secondary field length, including NUL; present under the rule below. | 44 values: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 35, 36, 37, 38, 39, 41, 42, 45, 47, 49, 53 bytes; multiples of 1. |
| variable | `secondary` | `char[]` | Reading or alternate matching text. | Client Shift-JIS based text; 0 to 52 bytes; 1,848 distinct values. One final NUL; no padding. |

Japanese and French records contain both length-prefixed fields. English and German records contain only the primary field.
The client also accepts types 7 through 18 as direct text with only one field, including in Japanese and French.
No stored record uses those types.

Types outside 7 to 18 resolve inline references; unknown kind letters keep the original text.

An inline reference starts with `@`, then a kind letter and a hexadecimal number.
The client resolves `A` through menu name table 20 or 21, `C` through spell names, `J` through table 18, `M` through table 19, and `Y` through ability names.
The number is the entry index; these names come from [DMsg](DMsg.md) and other text tables.
French secondary text can add a second matching variant; Japanese secondary text supplies the reading.
A group’s `payloadSize` equals the sum of all its record lengths.
Group headers and payloads cover each file exactly.

Inline references use the following kind letters:

| Value | Meaning | Records |
|---|---|---|
| `A` | Zone name from menu table 20 for Japanese/English or forced English; short zone name from table 21 for other German/French text. | 1,352 |
| `C` | Spell-name entry. | 1,702 |
| `J` | Job name from menu table 18. | 124 |
| `M` | Region name from menu table 19; accepted by the client. | 0 |
| `Y` | Ability command-name entry. | 3,592 |

For example, `@J1` names job 1, Warrior; its hexadecimal suffix is the job entry number.

Reference indices in the files: 1 to 1633 entry IDs; multiples of 1.

## Reading it

1. Read a 76-byte group header.
2. Use its language and each record’s type to choose one or two text fields.
3. Advance over each length byte and its counted bytes, keeping the final NUL.
4. Start the next group at the end of the current payload.

This sample prints each category and every primary/secondary byte string.

```python
import struct
import sys

def read_phrases(path):
    b = open(path, 'rb').read()
    p = 0
    while p < len(b):
        t, language, group, word = b[p:p + 4]
        name = b[p + 4:p + 36].split(b'\0')[0]
        count, size = struct.unpack_from('<ii', b, p + 68)
        p += 76
        end = p + size
        for _ in range(count):
            ident = tuple(b[p:p + 4])
            p += 4
            texts = []
            fields = 2 if language in (1, 4) and not 7 <= ident[0] <= 18 else 1
            for _ in range(fields):
                length = b[p]
                p += 1
                raw = b[p:p + length]
                assert raw[-1:] == b'\0'
                texts.append(raw[:-1])
                p += length
            yield name, ident, texts
        assert p == end
    assert p == len(b)

if __name__ == '__main__':
    for row in read_phrases(sys.argv[1]):
        print(row)
```

## Not known yet

Types 2 and 4 are separate completion-category keys. Both retrieve their stored phrase text in the same way.
- A client load route for file 33185.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x1025CC20` | Selects the language resource-ID table. |
| `0x1025CC90` | Returns selector 24’s localized file ID. |
| `0x101BCE60` | Loads and walks every group, retains matching languages, and builds categories. |
| `0x101BC710` | Reloads categories after a completion-language change. |
| `0x101BBE00` | Counts French text variants. |
| `0x101BC180` | Builds category and phrase entries and their sorted pointers. |
| `0x101BBEF0` | Reads Japanese/French primary and secondary fields. |
| `0x101BC090` | Reads single-field phrase records. |
| `0x101BBC90` | Resolves inline @ references to display text. |
| `0x101BC500` | Selects a word variant by its packed identifier. |
| `0x101BD150` | Uses category identifiers and readings to select completion results. |
| `0x101BD7C0` | Resolves phrase identifiers to category text, item names, or localized dictionary text. |
| `0x101BC730` | Matches committed category IDs, then runtime category types. |
| `0x101ADCA0` | Expands chat phrase markers; type 6 copies inline text. |

## Files

| File ID | DAT path | Contents | Language |
|---|---|---|---|
| 33185 | `ROM/76/23.DAT` | Chat completion phrases | English then Japanese |
| 55545 | `ROM/168/24.DAT` | Chat completion phrases | Japanese |
| 55665 | `ROM/168/25.DAT` | Chat completion phrases | English |
| 55785 | `ROM/176/96.DAT` | Chat completion phrases | German |
| 56205 | `ROM/178/35.DAT` | Chat completion phrases | French |

File 33185 has 76 groups and 3,734 phrases. Each other file has 42 groups and 2,685 phrases.

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 33185 | `ROM/76/23.DAT` | 68947 |
| 55545 | `ROM/168/24.DAT` | 58360 |
| 55665 | `ROM/168/25.DAT` | 36798 |
| 55785 | `ROM/176/96.DAT` | 37862 |
| 56205 | `ROM/178/35.DAT` | 51707 |
<!-- xidats:generated:end files -->
