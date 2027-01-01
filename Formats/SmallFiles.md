# One-off and placeholder files

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 112 files under 119 file IDs, from 10 to 100498 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 4 to 3932160 bytes |
<!-- xidats:generated:end info -->

## What it is

These files hold small menu tables, weather patterns, staff credits, text configuration, and placeholders.
Weather patterns feed event scripts; menu tables supply upgrade rules and emote commands.
Status icon resources share the record layout on [Status icons](StatusInfo.md).
A placeholder is a file containing a fixed marker or zeros instead of a normal payload.

## Layout

Choose the layout by file ID; there is no shared header. All multi-byte integers below are little-endian.
Offsets in each struct start at its first byte. Arrays extend only as described in the table below.

```cpp
#pragma pack(push, 1)
struct ZeroFile { uint8_t zeros[N]; };                         // +0x00, N = file size
struct DummyFile { char marker[5]; };                         // +0x00
struct NameRecord {
    uint32_t id;                                              // +0x00
    char name[59];                                            // +0x04
    uint8_t endMarker;                                        // +0x3F
};
// MeritRecord, 12 bytes: see MeritTable.md
struct BlueMagicRecord {
    uint8_t entryId;                                          // +0x00
    uint8_t pointCost;                                        // +0x01
    uint8_t helpTextIndex;                                    // +0x02
    uint8_t spellFilterId;                                    // +0x03
    uint8_t unused;                                           // +0x04
    uint8_t secondaryLabelIndex;                              // +0x05
};
struct JobPointRecord {
    int16_t recordId;                                         // +0x00
    uint8_t unused;                                           // +0x02
    uint8_t maximumRank;                                      // +0x03
};
struct JobPointGroup {
    uint8_t unusedPrefix[2];                                  // +0x00
    uint8_t jobId;                                            // +0x02
    uint8_t unusedTail;                                       // +0x03
    uint16_t upgradeIds[32];                                  // +0x04
};
struct EmoteHeader { uint32_t recordCount; };                  // +0x00
struct EmoteRecord {
    uint16_t key;                                             // +0x00
    uint16_t primaryTextId;                                   // +0x02
    uint16_t secondaryTextId;                                 // +0x04
    uint16_t groupKey;                                        // +0x06
    char command[16];                                         // +0x08
    char arguments[8];                                        // +0x18
};
struct AlterEgoRecord {
    uint16_t recordId;                                        // +0x00
    uint8_t unused;                                           // +0x02
    uint8_t maximumRank;                                      // +0x03
};
struct AlterEgoGroup {
    uint16_t groupRecordId;                                   // +0x00
    uint16_t unused;                                          // +0x02
    uint16_t entryIds[16];                                    // +0x04
};
struct RequirementRecord { uint16_t requiredPointsSpent; };   // +0x00
struct WeatherLookup { uint8_t patternId[256]; };              // +0x00
struct WeatherSlot { uint8_t value[3]; };                      // +0x00
struct StatusRecord {
    uint8_t encodedPrefix[0x1FC];                              // +0x000
    uint8_t textTail[0x84];                                    // +0x1FC
    uint32_t iconImageLength;                                 // +0x280
    uint8_t iconImage[0x157C];                                 // +0x284
};
struct EmptyDialog { uint32_t payloadBytes; };                 // +0x00
struct TinyDialog {
    uint32_t payloadBytes;                                    // +0x00
    uint32_t recordOffset;                                    // +0x04
    uint8_t text[32];                                         // +0x08
};
struct TextByte { uint8_t value; };                            // current file offset
struct OpaqueFile { uint8_t bytes[N]; };                       // +0x00, N = file size
#pragma pack(pop)
```

| File IDs | Whole-file layout |
|---|---|
| 6120, 6169, 6319, 55865, 55914, 55998, 56054, 56064, 56079, 56084, 56094, 56285, 56334, 56418, 56474, 56484, 56499, 56504, 56514, 85923–85934, 86223–86234 | One `EmptyDialog`, four zero bytes. |
| 100430–100437 | One 512-byte `ZeroFile`; all eight IDs address `ROM/324/83.DAT`. |
| 39621–39630 | One `DummyFile`, exactly `dummy` without a NUL terminator. |
| 22, 84 | 512 `NameRecord` entries, 64 bytes each. |
| 88, 89 | 3,072 and 96 `MeritRecord` entries respectively. |
| 90 | 256 `BlueMagicRecord` entries; client loads groups of 16 rows, 96 bytes each. |
| 93 | 768 `JobPointRecord` entries. |
| 94 | 32 `JobPointGroup` entries, 68 bytes each. |
| 96 | One `EmoteHeader`, followed by 112 `EmoteRecord` entries, 32 bytes each. |
| 97 | 128 `AlterEgoRecord` entries. |
| 98 | Eight `AlterEgoGroup` entries, 36 bytes each. |
| 100407–100429 | 256 `RequirementRecord` entries per file; all 23 files have identical bytes. |
| 7032, 7036 | One `WeatherLookup` each. |
| 7033, 7037 | 38 and 52 patterns respectively; each pattern contains 2,160 `WeatherSlot` entries, 6,480 bytes. |
| 12, 87, 39556–39559, 55823, 56243 | 640 `StatusRecord` entries per file; each record is 6,144 bytes. |
| 6334, 6339 | One `TinyDialog` each; offset table and text are plain bytes. |
| 2686, 5812, 5814, 5815, 100498 | `TextByte` entries from start to EOF; line formats appear below. |
| 10, 85, 33183, 33184, 33186, 33187 | One `OpaqueFile` each; retain every byte. |

## Fields

Numbers cover all 119 file IDs and 112 distinct paths. Counts include each ID, including aliases.

### Empty and placeholder files

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | zeros | uint8_t[N] | Zero-filled placeholder | Always 0; 512 bytes per file. |
| 0 | marker | char[5] | Literal placeholder | ASCII `dummy`, five bytes, in ten files. |
| 0 | payloadBytes | uint32_t | Dialog bytes following this field | 0 in all 43 four-byte files; no records follow. |

### NameRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | id | uint32_t | Record identifier | 0 to 511, step 1; equals record index in each file. |
| 4 | name | char[59] | Name text | CP932, NUL terminated and zero padded; ID 22: 495 distinct names, 1 to 36 bytes; ID 84: 495 distinct names, 1 to 42 bytes. |
| 63 | endMarker | uint8_t | End marker | 255 in all 1,024 records. |

### MeritRecord

Files 88 and 89 hold merit definitions and category limits. [Merit definitions and category limits](MeritTable.md) describes every field.

### BlueMagicRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | entryId | uint8_t | Blue Magic spell index: add 512 for its [spell-table ID](Chunk_49.md). | 0 to 255, each once; equals record index; index 1 selects spell 513 (Venom Shell). |
| 1 | pointCost | uint8_t | Points used by the equipped spell; 0 excludes the row from the equipment list. | 0 (18), 1 (17), 2 (41), 3 (60), 4 (46), 5 (26), 6 (14), 7 (4), 8 (8), 255 (22) points. 255 is also an ordinary point cost. |
| 2 | helpTextIndex | uint8_t | One-based index into the Blue Magic help text; the client subtracts one. | 0 to 255, each once; 0 requests index -1 and supplies no help text. |
| 3 | spellFilterId | uint8_t | Spell filter category; label is menu text table 12, row 0x3E + spellFilterId. | 18 values, 1 to 19. |
| 4 | unused | uint8_t | Going by the values, this is a copied Blue Mage learning level. It matches the spell table in 255 of 256 rows, using 255 for unavailable spells. Row 179 still stores 94 although its spell is now unavailable. | 67 distinct values, 1 to 255. |
| 5 | secondaryLabelIndex | uint8_t | Spell damage category, read from [DMsg](DMsg.md) menu table 12 at row 0x52 + index | 0 = Magical (193); 1 = Physical (63) |

### BlueMagicRecord.spellFilterId

| Value | Meaning | Records |
|---|---|---|
| `0` | No category filter when selected in the menu | 0 |
| `1` | Aquans family | 12 |
| `2` | Amorphs family | 13 |
| `3` | Arcana family | 15 |
| `4` | Undead family | 13 |
| `5` | Vermin family | 25 |
| `6` | Demons family | 14 |
| `7` | Dragons family | 10 |
| `8` | Birds family | 14 |
| `9` | Beasts family | 24 |
| `10` | Plantoids family | 17 |
| `11` | Lizards family | 12 |
| `12` | Luminians family | 6 |
| `13` | Luminions family | 2 |
| `14` | Beastmen family | 56 |
| `15` | Elementals family | 0 |
| `16` | Empty family | 6 |
| `17` | Vorageans family | 4 |
| `18` | Archaics family | 3 |
| `19` | Elementals family | 10 |

### JobPointRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | recordId | int16_t | Identifier compared during cache lookup | 0 (24), 1 (24), 2 (24), 3 (24), 4 (24), 5 (24), 6 (24), 7 (24), 8 (24), 9 (24), 10 (24), 11 (24), 12 (24), 13 (24), 14 (24), 15 (24), 16 (24), 17 (24), 18 (24), 19 (24), 20 (24), 21 (24), 22 (24), 23 (24), 24 (24), 25 (24), 26 (24), 27 (24), 28 (24), 29 (24), 30 (24), 31 (24) |
| 2 | unused | uint8_t | Stored byte; the client never reads it. Values are 0 in 64 rows and 1 in 704 rows. | 0 (64), 1 (704) |
| 3 | maximumRank | uint8_t | Maximum upgrade rank | 0 (548), 20 (220) |

### AlterEgoRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | recordId | uint16_t | Identifier compared during cache lookup | 0 (113), 1 (4), 2 (2), 3 (2), 4 (2), 5 (2), 6 (2), 7 (1) |
| 2 | unused | uint8_t | Stored byte; the client never reads it. Values are 0 in 117 rows and 1 in 11 rows. | 0 (117), 1 (11) |
| 3 | maximumRank | uint8_t | Maximum upgrade rank | 0 (117), 60 (11) |

### JobPointGroup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | unusedPrefix | uint8_t[2] | Stored row number; the client never reads it. The 32 rows contain 0 through 31 in order. | Little-endian row numbers 0 to 31, each once. |
| 2 | jobId | uint8_t | Job used for the category row | 0 (10), 1 (1), 2 (1), 3 (1), 4 (1), 5 (1), 6 (1), 7 (1), 8 (1), 9 (1), 10 (1), 11 (1), 12 (1), 13 (1), 14 (1), 15 (1), 16 (1), 17 (1), 18 (1), 19 (1), 20 (1), 21 (1), 22 (1) |
| 3 | unusedTail | uint8_t | Stored byte; the client never reads it. Always 0 in all 32 rows. | Always 0. |
| 4 | upgradeIds | uint16_t[32] | Upgrade record IDs for this job | 221 distinct values, 0 to 713; 0 fills unused slots. |

`JobPointGroup.jobId` uses the [job-name table](DMsg.md). Values in the files:

| Value | Meaning | Records |
|---|---|---|
| 0 | No job category | 10 |
| 1 | Warrior | 1 |
| 2 | Monk | 1 |
| 3 | White Mage | 1 |
| 4 | Black Mage | 1 |
| 5 | Red Mage | 1 |
| 6 | Thief | 1 |
| 7 | Paladin | 1 |
| 8 | Dark Knight | 1 |
| 9 | Beastmaster | 1 |
| 10 | Bard | 1 |
| 11 | Ranger | 1 |
| 12 | Samurai | 1 |
| 13 | Ninja | 1 |
| 14 | Dragoon | 1 |
| 15 | Summoner | 1 |
| 16 | Blue Mage | 1 |
| 17 | Corsair | 1 |
| 18 | Puppetmaster | 1 |
| 19 | Dancer | 1 |
| 20 | Scholar | 1 |
| 21 | Geomancer | 1 |
| 22 | Rune Fencer | 1 |

### AlterEgoGroup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | groupRecordId | uint16_t | Category record identifier | 0 to 7, each once; equals row index. |
| 2 | unused | uint16_t | Stored word; the client never reads it. Always 0 in all eight rows. | Always 0. |
| 4 | entryIds | uint16_t[16] | Child upgrade record IDs | 0 to 18; only 0 and 8 through 18 occur. Zero fills unused slots; counts follow. |

### AlterEgoGroup.entryIds

| Value | Meaning | Records |
|---|---|---|
| 0 | Unused slot; no child upgrade | 117 |
| `8` | Max HP | 1 |
| `9` | Max MP | 1 |
| `10` | STR | 1 |
| `11` | DEX | 1 |
| `12` | VIT | 1 |
| `13` | AGI | 1 |
| `14` | INT | 1 |
| `15` | MND | 1 |
| `16` | CHR | 1 |
| `17` | Combat Skills | 1 |
| `18` | Magic Skills | 1 |

### RequirementRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | requiredPointsSpent | uint16_t | Job points already spent before this entry becomes available | 0 (6533), 5 (46), 10 (23), 20 (23), 25 (23), 30 (23), 45 (23), 50 (23), 55 (23), 60 (23), 80 (23), 95 (23), 100 (46), 125 (23), 145 (23), 150 (23), 180 (23), 205 (23), 210 (23), 245 (23), 275 (23), 280 (23), 320 (23), 355 (23), 360 (23), 405 (23), 445 (23), 450 (23), 500 (46), 545 (23), 550 (23), 605 (23), 655 (23), 660 (23), 720 (23), 775 (23), 780 (23), 845 (23), 905 (23), 910 (23), 980 (23), 1045 (23), 1050 (23), 1125 (23), 1195 (23), 1200 (46), 1280 (23), 1355 (23), 1360 (23), 1445 (23), 1530 (23), 1620 (23), 1710 (23), 1805 (23), 1900 (23), 2000 (23), 2100 (46); units: job points. |

DAT = 100407 + job ID. The client reads 512 bytes for 256 entry indices when opening the job requirement list.
IDs 100407–100429 contain the same table. IDs 100430–100437 contain zeros; each resolves to the same path.

### EmoteHeader and EmoteRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | recordCount | uint32_t | Number of following records | 112; 4 + 112 × 32 = 3588 file bytes. |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | key | uint16_t | Entry key used for search and grouping | 0 to 111, each once; equals row index. |
| 2 | primaryTextId | uint16_t | Localized row label | 0 to 222, step 2; equals 2 × key. |
| 4 | secondaryTextId | uint16_t | Localized help label | 1 to 223, step 2; equals 2 × key + 1. |
| 6 | groupKey | uint16_t | Parent group key: zero is a top-level emote. | 0 = top level (52); 4 = bell notes (25); 23 = job emotes (22); 38 = chair poses (13). These keys select rows in this same file. |
| 8 | command | char[16] | Slash command without leading slash | ASCII, NUL terminated, zero padded; 52 distinct values, 0 to 9 bytes. |
| 24 | arguments | char[8] | Text appended after command | ASCII, NUL terminated, zero padded; 60 distinct values, 0 to 3 bytes. |

### EmoteRecord.command

| Value | Meaning | Records |
|---|---|---|
| `(empty)` | No command; opens a group | 4 |
| `aim` | Run `/aim` with this row’s argument | 1 |
| `amazed` | Run `/amazed` with this row’s argument | 1 |
| `angry` | Run `/angry` with this row’s argument | 1 |
| `bell` | Run `/bell` with this row’s argument | 25 |
| `blush` | Run `/blush` with this row’s argument | 1 |
| `bow` | Run `/bow` with this row’s argument | 1 |
| `cheer` | Run `/cheer` with this row’s argument | 1 |
| `clap` | Run `/clap` with this row’s argument | 1 |
| `comfort` | Run `/comfort` with this row’s argument | 1 |
| `cry` | Run `/cry` with this row’s argument | 1 |
| `dance` | Run `/dance` with this row’s argument | 1 |
| `dance1` | Run `/dance1` with this row’s argument | 1 |
| `dance2` | Run `/dance2` with this row’s argument | 1 |
| `dance3` | Run `/dance3` with this row’s argument | 1 |
| `dance4` | Run `/dance4` with this row’s argument | 1 |
| `doubt` | Run `/doubt` with this row’s argument | 1 |
| `doze` | Run `/doze` with this row’s argument | 1 |
| `fume` | Run `/fume` with this row’s argument | 1 |
| `goodbye` | Run `/goodbye` with this row’s argument | 1 |
| `grin` | Run `/grin` with this row’s argument | 1 |
| `huh` | Run `/huh` with this row’s argument | 1 |
| `hurray` | Run `/hurray` with this row’s argument | 1 |
| `jobemote` | Run `/jobemote` with this row’s argument | 22 |
| `joy` | Run `/joy` with this row’s argument | 1 |
| `jump` | Run `/jump` with this row’s argument | 1 |
| `kneel` | Run `/kneel` with this row’s argument | 1 |
| `laugh` | Run `/laugh` with this row’s argument | 1 |
| `muted` | Run `/muted` with this row’s argument | 1 |
| `no` | Run `/no` with this row’s argument | 1 |
| `panic` | Run `/panic` with this row’s argument | 1 |
| `point` | Run `/point` with this row’s argument | 1 |
| `poke` | Run `/poke` with this row’s argument | 1 |
| `praise` | Run `/praise` with this row’s argument | 1 |
| `psych` | Run `/psych` with this row’s argument | 1 |
| `salute` | Run `/salute` with this row’s argument | 1 |
| `shocked` | Run `/shocked` with this row’s argument | 1 |
| `sigh` | Run `/sigh` with this row’s argument | 1 |
| `sit` | Run `/sit` with this row’s argument | 1 |
| `sitchair` | Run `/sitchair` with this row’s argument | 13 |
| `slap` | Run `/slap` with this row’s argument | 1 |
| `smile` | Run `/smile` with this row’s argument | 1 |
| `stagger` | Run `/stagger` with this row’s argument | 1 |
| `stare` | Run `/stare` with this row’s argument | 1 |
| `sulk` | Run `/sulk` with this row’s argument | 1 |
| `surprised` | Run `/surprised` with this row’s argument | 1 |
| `think` | Run `/think` with this row’s argument | 1 |
| `toss` | Run `/toss` with this row’s argument | 1 |
| `upset` | Run `/upset` with this row’s argument | 1 |
| `wave` | Run `/wave` with this row’s argument | 1 |
| `welcome` | Run `/welcome` with this row’s argument | 1 |
| `yes` | Run `/yes` with this row’s argument | 1 |

### EmoteRecord.arguments

| Value | Meaning | Records |
|---|---|---|
| `(empty)` | No extra command argument | 53 |
| `1` | Chair pose 1 for `/sitchair` | 1 |
| `10` | Chair pose 10 for `/sitchair` | 1 |
| `11` | Chair pose 11 for `/sitchair` | 1 |
| `12` | Chair pose 12 for `/sitchair` | 1 |
| `2` | Chair pose 2 for `/sitchair` | 1 |
| `3` | Chair pose 3 for `/sitchair` | 1 |
| `4` | Chair pose 4 for `/sitchair` | 1 |
| `5` | Chair pose 5 for `/sitchair` | 1 |
| `6` | Chair pose 6 for `/sitchair` | 1 |
| `7` | Chair pose 7 for `/sitchair` | 1 |
| `8` | Chair pose 8 for `/sitchair` | 1 |
| `9` | Chair pose 9 for `/sitchair` | 1 |
| `A3` | Bell pitch A3 for `/bell`; digit names the octave | 1 |
| `A3+` | Bell pitch A3 sharp for `/bell`; digit names the octave | 1 |
| `A4` | Bell pitch A4 for `/bell`; digit names the octave | 1 |
| `A4+` | Bell pitch A4 sharp for `/bell`; digit names the octave | 1 |
| `B3` | Bell pitch B3 for `/bell`; digit names the octave | 1 |
| `B4` | Bell pitch B4 for `/bell`; digit names the octave | 1 |
| `C3` | Bell pitch C3 for `/bell`; digit names the octave | 1 |
| `C3+` | Bell pitch C3 sharp for `/bell`; digit names the octave | 1 |
| `C4` | Bell pitch C4 for `/bell`; digit names the octave | 1 |
| `C4+` | Bell pitch C4 sharp for `/bell`; digit names the octave | 1 |
| `C5` | Bell pitch C5 for `/bell`; digit names the octave | 1 |
| `D3` | Bell pitch D3 for `/bell`; digit names the octave | 1 |
| `D3+` | Bell pitch D3 sharp for `/bell`; digit names the octave | 1 |
| `D4` | Bell pitch D4 for `/bell`; digit names the octave | 1 |
| `D4+` | Bell pitch D4 sharp for `/bell`; digit names the octave | 1 |
| `E3` | Bell pitch E3 for `/bell`; digit names the octave | 1 |
| `E4` | Bell pitch E4 for `/bell`; digit names the octave | 1 |
| `F3` | Bell pitch F3 for `/bell`; digit names the octave | 1 |
| `F3+` | Bell pitch F3 sharp for `/bell`; digit names the octave | 1 |
| `F4` | Bell pitch F4 for `/bell`; digit names the octave | 1 |
| `F4+` | Bell pitch F4 sharp for `/bell`; digit names the octave | 1 |
| `G3` | Bell pitch G3 for `/bell`; digit names the octave | 1 |
| `G3+` | Bell pitch G3 sharp for `/bell`; digit names the octave | 1 |
| `G4` | Bell pitch G4 for `/bell`; digit names the octave | 1 |
| `G4+` | Bell pitch G4 sharp for `/bell`; digit names the octave | 1 |
| `blm` | Black Mage animation for `/jobemote` | 1 |
| `blu` | Blue Mage animation for `/jobemote` | 1 |
| `brd` | Bard animation for `/jobemote` | 1 |
| `bst` | Beastmaster animation for `/jobemote` | 1 |
| `cor` | Corsair animation for `/jobemote` | 1 |
| `dnc` | Dancer animation for `/jobemote` | 1 |
| `drg` | Dragoon animation for `/jobemote` | 1 |
| `drk` | Dark Knight animation for `/jobemote` | 1 |
| `geo` | Geomancer animation for `/jobemote` | 1 |
| `mnk` | Monk animation for `/jobemote` | 1 |
| `nin` | Ninja animation for `/jobemote` | 1 |
| `pld` | Paladin animation for `/jobemote` | 1 |
| `pup` | Puppetmaster animation for `/jobemote` | 1 |
| `rdm` | Red Mage animation for `/jobemote` | 1 |
| `rng` | Ranger animation for `/jobemote` | 1 |
| `run` | Rune Fencer animation for `/jobemote` | 1 |
| `sam` | Samurai animation for `/jobemote` | 1 |
| `sch` | Scholar animation for `/jobemote` | 1 |
| `smn` | Summoner animation for `/jobemote` | 1 |
| `thf` | Thief animation for `/jobemote` | 1 |
| `war` | Warrior animation for `/jobemote` | 1 |
| `whm` | White Mage animation for `/jobemote` | 1 |

### WeatherLookup and WeatherSlot

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | patternId | uint8_t[256] | Pattern selected by zone number | 7032 uses zone as index; 7036 uses zone − 100. Values and counts below. |

Pattern byte offset = 6480 × patternId. Slot byte offset = pattern byte offset + 3 × (event work value 4 modulo 2160).
Event opcode 0x72 copies the three stored bytes into work values 2, 3, and 4, in order.
In file 7032, bytes 100–255 are 0. In file 7036, bytes 200–255 are 0.

The pattern number only picks a row: file 7032 uses 0 to 37 and file 7036 uses 0 to 51.

| Value | Meaning | Records in 7032 | Records in 7036 |
|---|---|---|---|
| 0 | Weather schedule at byte 0 in the matching pattern file | 158 | 75 |
| 1 | Weather schedule at byte 6,480 in the matching pattern file | 2 | 2 |
| 2 | Weather schedule at byte 12,960 in the matching pattern file | 2 | 3 |
| 3 | Weather schedule at byte 19,440 in the matching pattern file | 1 | 3 |
| 4 | Weather schedule at byte 25,920 in the matching pattern file | 1 | 2 |
| 5 | Weather schedule at byte 32,400 in the matching pattern file | 2 | 10 |
| 6 | Weather schedule at byte 38,880 in the matching pattern file | 2 | 2 |
| 7 | Weather schedule at byte 45,360 in the matching pattern file | 3 | 3 |
| 8 | Weather schedule at byte 51,840 in the matching pattern file | 1 | 2 |
| 9 | Weather schedule at byte 58,320 in the matching pattern file | 4 | 4 |
| 10 | Weather schedule at byte 64,800 in the matching pattern file | 8 | 4 |
| 11 | Weather schedule at byte 71,280 in the matching pattern file | 6 | 3 |
| 12 | Weather schedule at byte 77,760 in the matching pattern file | 3 | 5 |
| 13 | Weather schedule at byte 84,240 in the matching pattern file | 4 | 14 |
| 14 | Weather schedule at byte 90,720 in the matching pattern file | 1 | 2 |
| 15 | Weather schedule at byte 97,200 in the matching pattern file | 7 | 3 |
| 16 | Weather schedule at byte 103,680 in the matching pattern file | 2 | 3 |
| 17 | Weather schedule at byte 110,160 in the matching pattern file | 10 | 2 |
| 18 | Weather schedule at byte 116,640 in the matching pattern file | 1 | 3 |
| 19 | Weather schedule at byte 123,120 in the matching pattern file | 3 | 2 |
| 20 | Weather schedule at byte 129,600 in the matching pattern file | 5 | 6 |
| 21 | Weather schedule at byte 136,080 in the matching pattern file | 2 | 6 |
| 22 | Weather schedule at byte 142,560 in the matching pattern file | 5 | 1 |
| 23 | Weather schedule at byte 149,040 in the matching pattern file | 1 | 5 |
| 24 | Weather schedule at byte 155,520 in the matching pattern file | 1 | 19 |
| 25 | Weather schedule at byte 162,000 in the matching pattern file | 1 | 6 |
| 26 | Weather schedule at byte 168,480 in the matching pattern file | 3 | 13 |
| 27 | Weather schedule at byte 174,960 in the matching pattern file | 2 | 1 |
| 28 | Weather schedule at byte 181,440 in the matching pattern file | 1 | 5 |
| 29 | Weather schedule at byte 187,920 in the matching pattern file | 1 | 1 |
| 30 | Weather schedule at byte 194,400 in the matching pattern file | 3 | 1 |
| 31 | Weather schedule at byte 200,880 in the matching pattern file | 1 | 5 |
| 32 | Weather schedule at byte 207,360 in the matching pattern file | 2 | 1 |
| 33 | Weather schedule at byte 213,840 in the matching pattern file | 1 | 1 |
| 34 | Weather schedule at byte 220,320 in the matching pattern file | 2 | 1 |
| 35 | Weather schedule at byte 226,800 in the matching pattern file | 1 | 1 |
| 36 | Weather schedule at byte 233,280 in the matching pattern file | 2 | 1 |
| 37 | Weather schedule at byte 239,760 in the matching pattern file | 1 | 1 |
| 38 | Weather schedule at byte 246,240 in the matching pattern file | 0 | 1 |
| 39 | Weather schedule at byte 252,720 in the matching pattern file | 0 | 4 |
| 40 | Weather schedule at byte 259,200 in the matching pattern file | 0 | 6 |
| 41 | Weather schedule at byte 265,680 in the matching pattern file | 0 | 3 |
| 42 | Weather schedule at byte 272,160 in the matching pattern file | 0 | 1 |
| 43 | Weather schedule at byte 278,640 in the matching pattern file | 0 | 4 |
| 44 | Weather schedule at byte 285,120 in the matching pattern file | 0 | 1 |
| 45 | Weather schedule at byte 291,600 in the matching pattern file | 0 | 1 |
| 46 | Weather schedule at byte 298,080 in the matching pattern file | 0 | 2 |
| 47 | Weather schedule at byte 304,560 in the matching pattern file | 0 | 1 |
| 48 | Weather schedule at byte 311,040 in the matching pattern file | 0 | 1 |
| 49 | Weather schedule at byte 317,520 in the matching pattern file | 0 | 6 |
| 50 | Weather schedule at byte 324,000 in the matching pattern file | 0 | 2 |
| 51 | Weather schedule at byte 330,480 in the matching pattern file | 0 | 1 |

Going by the values, schedule 0 starts with Sunshine/Clouds/none in file 7033 and Sunshine/Clouds/none in file 7037. Zero selects this first schedule; it does not mean “no weather”.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | value | uint8_t[3] | Three [weather numbers](Chunk_2F.md#weather-numbers), copied to event work. Going by the values, they are the usual, the less common and the rare weather of one day: the third is only ever a strong form, such as Thunderstorms | Values and counts below; 194,400 slots across both files. |

| Value | Meaning | Byte 0 records | Byte 1 records | Byte 2 records |
|---|---|---|---|---|
| 1 | Sunshine | 92314 | 27333 | 0 |
| 2 | Clouds | 34759 | 37394 | 0 |
| 4 | Hot spell | 2959 | 543 | 0 |
| 5 | Heat wave | 0 | 0 | 2312 |
| 6 | Rain | 11250 | 7348 | 0 |
| 7 | Squall | 0 | 0 | 5702 |
| 8 | Dust storm | 6669 | 9075 | 0 |
| 9 | Sandstorm | 0 | 0 | 2726 |
| 10 | Wind | 7937 | 7077 | 0 |
| 11 | Gales | 0 | 0 | 2663 |
| 12 | Snow | 16793 | 2051 | 0 |
| 13 | Blizzards | 0 | 0 | 10885 |
| 14 | Thunder | 9012 | 7300 | 0 |
| 15 | Thunderstorms | 0 | 0 | 5864 |
| 16 | Auroras | 4493 | 165 | 0 |
| 17 | Stellar glare | 0 | 0 | 2229 |
| 18 | Gloom | 8214 | 4798 | 0 |
| 19 | Darkness | 0 | 0 | 4454 |
| 255 | No weather given | 0 | 91316 | 157565 |

### StatusRecord

These records hold status icons and text. See [Status icons](StatusInfo.md) for the decoded text fields.
| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | encodedPrefix | uint8_t[508] | Encoded status metadata and text | 508 bytes per record; preserve as stored. |
| 508 | textTail | uint8_t[132] | Remaining text storage | 132 bytes per record. |
| 640 | iconImageLength | uint32_t | Stored icon image byte length | 1081 bytes (1812 records), 1337 bytes (748 records), 2105 bytes (110 records), 4153 bytes (2450 records) |
| 644 | iconImage | uint8_t[5500] | Icon data and remaining record storage | 5500 bytes per record; image occupies its leading iconImageLength bytes. |

### TinyDialog

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | payloadBytes | uint32_t | Bytes after the first word | 36 in both files; file size is 40 bytes. |
| 4 | recordOffset | uint32_t | Record start relative to file byte 4 | 4 in both files; text begins at file byte 8. |
| 8 | text | uint8_t[32] | Dialog text with control bytes | CP932 text and control bytes, 32 bytes per file; preserve control bytes. See [Dialog](Dialog.md). |

### TextByte

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| Current byte | value | uint8_t | One byte of line-oriented text | Text and separator rules below; no binary header. |

| ID | Purpose | Bytes | Lines | Empty | Longest line, bytes | Line ending |
|---|---|---|---|---|---|---|
| 2686 | Resource path directives | 310 | 9 | 0 | 56 | LF |
| 5812 | Host list | 566 | 34 | 10 | 43 | CRLF |
| 5814 | Network configuration | 658 | 41 | 12 | 43 | CRLF |
| 5815 | Comment-only host example | 148 | 8 | 2 | 38 | CRLF |
| 100498 | Staff credits | 15369 | 1754 | 1003 | 32 | CRLF |
File 2686 is ASCII: three semicolon comment lines, then three pairs of tab-separated `#resourcefile` and `#file` directives.
Each resource directive names type `Rmp` and a resource name. Each file directive gives a project path.
File 5812 has 14 active lines, each an IPv4 address followed by a host name. `#` begins comments.
File 5814 has five active `key : value` lines: `Interface : ETHER`, `UseDHCP : ON`, `UseHostsFile : ON`, `Hosts_common : /image/ffxi/net/hosts_common`, and `Hosts_local : /image/ffxi/local/hosts_local`.
Files 5812 and 5814 are ASCII. File 5815 has six high-bit bytes in one comment; the remaining bytes are ASCII.
Staff credits use printable ASCII and CRLF, plus one `0xA9` byte at file offset 15305. There is no NUL terminator.
Event text number 0 loads file 100498. The text reader accepts CRLF, CR, and LF as line endings.

### OpaqueFile

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | bytes | uint8_t[N] | Whole stored file | Byte values 0 to 255, step 1. IDs 10/85: 1048576 bytes each; 33183: 26024; 33184: 560272; 33186: 51008; 33187: 1123. |

Files 33183, 33184, and 33186 contain the `MobileWnn` signature and an OMRON copyright notice.
File 33183 places the signature at byte 32; files 33184 and 33186 place it at byte 28.

## Reading it

1. Resolve the file ID to its DAT path. Select its layout from the table above.
2. Read complete fixed-size records. Use the emote count only for file 96.
3. Keep unknown and encoded spans intact when writing a file.
4. For weather, select the lookup byte, then the pattern and three-byte slot.

This complete sample prints an emote table and checks its record extent. Run it with the game directory as its argument.
```python
from pathlib import Path
import struct
import sys

data = (Path(sys.argv[1]) / "ROM/327/122.DAT").read_bytes()
count, = struct.unpack_from("<I", data)
assert len(data) == 4 + count * 32
for key, label, help_id, parent, command, arguments in struct.iter_unpack("<4H16s8s", data[4:]):
    command = command.split(b"\0", 1)[0].decode("ascii")
    arguments = arguments.split(b"\0", 1)[0].decode("ascii")
    print(key, label, help_id, parent, command, arguments)
```

## Not known yet

- What are the layouts and client readers of files 10, 85, 33183, 33184, 33186, and 33187?
- Which client path reads the names in files 22 and 84?
Weather-forecast event scripts read the three values. The first names the main forecast; the next two name possible additional weather. A value of 255 means that additional forecast is absent. The script chooses one of four forecast sentences and supplies the weather names to its message. This does not change the zone’s actual weather.
- Which client paths use the host/configuration text and resource path directives?
File 5815 uses CP932, the Windows Shift-JIS encoding. Its six high-bit comment bytes spell 田中晋一; the rest is ASCII. These bytes belong to a comment, not a host entry.
Event 9 in event file 85026, ROM/342/79.DAT, requests script 6 on actor 0x011232FF. That script opens staff-credits text 0. Its caller waits for the credits and then requests script 7 to close them.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10095520` | Loads weather lookups 7032 and 7036 during zone entry. |
| `0x100B85A0` | Loads 7033 or 7037, selects a weather pattern and copies one three-byte slot. |
| `0x10162360` | Reads 96 resident merit rows from 89 and selects 88 for cached merit records. |
| `0x10162490` | Computes merit record byte offset as 12 × entry ID. |
| `0x10162420` | Uses merit rankLimit to decide whether a loaded row is available. |
| `0x101625F0` | Finds resident merit rows by entryId and nonzero rankLimit. |
| `0x10162730` | Uses twice the merit ID for localized name lookup. |
| `0x10162780` | Uses twice the merit ID plus one for localized help lookup. |
| `0x101E0B60` | Selects Blue Magic DAT 90. |
| `0x101E0B70` | Selects a 96-byte group using entry ID divided by 16. |
| `0x101D8430` | Searches sixteen six-byte Blue Magic rows for an entry ID. |
| `0x101E0860` | Uses the Blue Magic point cost. |
| `0x101E1870` | Uses the Blue Magic help index minus one. |
| `0x101E14F0` | Tests the Blue Magic spell filter. |
| `0x101E1340` | Uses the Blue Magic secondary label index plus 0x52. |
| `0x10162820` | Reads the 32 job-point groups from 94. |
| `0x10162860` | Selects job-point record DAT 93. |
| `0x1014BC60` | Reads the group job ID for a visible job-point category. |
| `0x1014C630` | Reads the group upgrade IDs. |
| `0x10162A90` | Loads 256 point requirements from DAT 100407 plus selected job ID. |
| `0x10162C00` | Returns the required spent points for an entry. |
| `0x10227070` | Reads the emote count and table from DAT 96. |
| `0x10226DD0` | Tests emote key and parent group when listing a group. |
| `0x102272A0` | Builds and submits an emote slash command from both text fields. |
| `0x10162CF0` | Reads eight Alter Ego category groups from DAT 98. |
| `0x10162D30` | Selects Alter Ego record DAT 97. |
| `0x1014D500` | Reads Alter Ego child IDs and maximum ranks. |
| `0x102288E0` | Selects the localized status record resource. |
| `0x102289C0` | Reads a 6144-byte status record at 6144 × selection ID. |
| `0x10228850` | Passes the status icon length and image bytes to the icon constructor. |
| `0x101647F0` | Loads event text resource 100498 plus message number. |
| `0x101A0000` | Reads the complete event text DAT and initializes scrolling. |
| `0x101A0430` | Finds the next event text line using CRLF, CR, or LF. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 10 | `ROM/0/10.DAT` | 1048576 |
| 12 | `ROM/0/12.DAT` | 3932160 |
| 22 | `ROM/0/22.DAT` | 32768 |
| 84–85 (2 files) | `ROM/119/54.DAT` to `ROM/119/55.DAT` | 32768 to 1048576 |
| 87–90 (4 files) | `ROM/119/57.DAT` to `ROM/165/113.DAT` | 1152 to 3932160 |
| 93–94 (2 files) | `ROM/314/59.DAT` to `ROM/314/60.DAT` | 2176 to 3072 |
| 96–98 (3 files) | `ROM/327/122.DAT` to `ROM/384/119.DAT` | 288 to 3588 |
| 2686 | `ROM/187/12.DAT` | 310 |
| 5812 | `ROM/19/61.DAT` | 566 |
| 5814–5815 (2 files) | `ROM/19/63.DAT` to `ROM/19/64.DAT` | 148 to 658 |
| 6120 | `ROM3/1/38.DAT` | 4 |
| 6169 | `ROM4/0/88.DAT` | 4 |
| 6319 | `ROM/23/8.DAT` | 4 |
| 6334 | `ROM/23/23.DAT` | 40 |
| 6339 | `ROM/23/28.DAT` | 40 |
| 7032–7033 (2 files) | `ROM/27/77.DAT` to `ROM/27/78.DAT` | 256 to 246240 |
| 7036–7037 (2 files) | `ROM/188/66.DAT` to `ROM/188/67.DAT` | 256 to 336960 |
| 33183–33184 (2 files) | `ROM/76/21.DAT` to `ROM/76/22.DAT` | 26024 to 560272 |
| 33186–33187 (2 files) | `ROM/76/24.DAT` to `ROM/76/25.DAT` | 1123 to 51008 |
| 39556–39559 (4 files) | `ROM/287/80.DAT` to `ROM/287/83.DAT` | 3932160 to 3932160 |
| 39621–39630 (10 files) | `ROM2/24/9.DAT` to `ROM2/24/18.DAT` | 5 to 5 |
| 55823 | `ROM/176/107.DAT` | 3932160 |
| 55865 | `ROM/176/124.DAT` | 4 |
| 55914 | `ROM/177/45.DAT` | 4 |
| 55998 | `ROM/167/22.DAT` | 4 |
| 56054 | `ROM/167/57.DAT` | 4 |
| 56064 | `ROM/167/67.DAT` | 4 |
| 56079 | `ROM/167/72.DAT` | 4 |
| 56084 | `ROM/167/77.DAT` | 4 |
| 56094 | `ROM/167/86.DAT` | 4 |
| 56243 | `ROM/178/46.DAT` | 3932160 |
| 56285 | `ROM/178/63.DAT` | 4 |
| 56334 | `ROM/178/112.DAT` | 4 |
| 56418 | `ROM/179/68.DAT` | 4 |
| 56474 | `ROM/179/124.DAT` | 4 |
| 56484 | `ROM/180/6.DAT` | 4 |
| 56499 | `ROM/180/21.DAT` | 4 |
| 56504 | `ROM/180/26.DAT` | 4 |
| 56514 | `ROM/180/36.DAT` | 4 |
| 85923–85934 (12 files) | `ROM/332/107.DAT` to `ROM/378/104.DAT` | 4 to 4 |
| 86223–86234 (12 files) | `ROM/332/108.DAT` to `ROM/378/105.DAT` | 4 to 4 |
| 100407–100437 (31 files) | `ROM/324/60.DAT` to `ROM/324/83.DAT` | 512 to 512 |
| 100498 | `ROM/342/14.DAT` | 15369 |

</details>
<!-- xidats:generated:end files -->
