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
| 0 | entryId | uint8_t | Blue Magic entry identifier | 0 to 255, each once; equals record index. |
| 1 | pointCost | uint8_t | Points used by the equipped spell | 0 (18), 1 (17), 2 (41), 3 (60), 4 (46), 5 (26), 6 (14), 7 (4), 8 (8), 255 (22) |
| 2 | helpTextIndex | uint8_t | Help text index; client subtracts one | 0 to 255, each once. |
| 3 | spellFilterId | uint8_t | Spell filter category; label is menu text table 12, row 0x3E + spellFilterId. | 18 values, 1 to 19. |
| 4 | unused | uint8_t | Stored, not used by the client | 67 distinct values, 1 to 255. |
| 5 | secondaryLabelIndex | uint8_t | Secondary label index; client adds 0x52 | 0 (193), 1 (63) |

### BlueMagicRecord.spellFilterId

| Value | Meaning | Records |
|---|---|---|
| `1` | Filter category | 12 |
| `2` | Filter category | 13 |
| `3` | Filter category | 15 |
| `4` | Filter category | 13 |
| `5` | Filter category | 25 |
| `6` | Filter category | 14 |
| `7` | Filter category | 10 |
| `8` | Filter category | 14 |
| `9` | Filter category | 24 |
| `10` | Filter category | 17 |
| `11` | Filter category | 12 |
| `12` | Filter category | 6 |
| `13` | Filter category | 2 |
| `14` | Filter category | 56 |
| `16` | Filter category | 6 |
| `17` | Filter category | 4 |
| `18` | Filter category | 3 |
| `19` | Filter category | 10 |

### JobPointRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | recordId | int16_t | Identifier compared during cache lookup | 0 (24), 1 (24), 2 (24), 3 (24), 4 (24), 5 (24), 6 (24), 7 (24), 8 (24), 9 (24), 10 (24), 11 (24), 12 (24), 13 (24), 14 (24), 15 (24), 16 (24), 17 (24), 18 (24), 19 (24), 20 (24), 21 (24), 22 (24), 23 (24), 24 (24), 25 (24), 26 (24), 27 (24), 28 (24), 29 (24), 30 (24), 31 (24) |
| 2 | unused | uint8_t | Stored, not used by the client | 0 (64), 1 (704) |
| 3 | maximumRank | uint8_t | Maximum upgrade rank | 0 (548), 20 (220) |

### AlterEgoRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | recordId | uint16_t | Identifier compared during cache lookup | 0 (113), 1 (4), 2 (2), 3 (2), 4 (2), 5 (2), 6 (2), 7 (1) |
| 2 | unused | uint8_t | Stored, not used by the client | 0 (117), 1 (11) |
| 3 | maximumRank | uint8_t | Maximum upgrade rank | 0 (117), 60 (11) |

### JobPointGroup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | unusedPrefix | uint8_t[2] | Stored, not used by the client | Little-endian row numbers 0 to 31, each once. |
| 2 | jobId | uint8_t | Job used for the category row | 0 (10), 1 (1), 2 (1), 3 (1), 4 (1), 5 (1), 6 (1), 7 (1), 8 (1), 9 (1), 10 (1), 11 (1), 12 (1), 13 (1), 14 (1), 15 (1), 16 (1), 17 (1), 18 (1), 19 (1), 20 (1), 21 (1), 22 (1) |
| 3 | unusedTail | uint8_t | Stored, not used by the client | Always 0. |
| 4 | upgradeIds | uint16_t[32] | Upgrade record IDs for this job | 221 distinct values, 0 to 713; 0 fills unused slots. |

### AlterEgoGroup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | groupRecordId | uint16_t | Category record identifier | 0 to 7, each once; equals row index. |
| 2 | unused | uint16_t | Stored, not used by the client | Always 0. |
| 4 | entryIds | uint16_t[16] | Child upgrade record IDs | 0 to 18; only 0 and 8 through 18 occur. Zero fills unused slots; counts follow. |

### AlterEgoGroup.entryIds

| Value | Meaning | Records |
|---|---|---|
| `0` | Child record index; 0 also fills unused slots | 117 |
| `8` | Child record index; 0 also fills unused slots | 1 |
| `9` | Child record index; 0 also fills unused slots | 1 |
| `10` | Child record index; 0 also fills unused slots | 1 |
| `11` | Child record index; 0 also fills unused slots | 1 |
| `12` | Child record index; 0 also fills unused slots | 1 |
| `13` | Child record index; 0 also fills unused slots | 1 |
| `14` | Child record index; 0 also fills unused slots | 1 |
| `15` | Child record index; 0 also fills unused slots | 1 |
| `16` | Child record index; 0 also fills unused slots | 1 |
| `17` | Child record index; 0 also fills unused slots | 1 |
| `18` | Child record index; 0 also fills unused slots | 1 |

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
| 6 | groupKey | uint16_t | Parent group key | 0 (52), 4 (25), 23 (22), 38 (13) |
| 8 | command | char[16] | Slash command without leading slash | ASCII, NUL terminated, zero padded; 52 distinct values, 0 to 9 bytes. |
| 24 | arguments | char[8] | Text appended after command | ASCII, NUL terminated, zero padded; 60 distinct values, 0 to 3 bytes. |

### EmoteRecord.command

| Value | Meaning | Records |
|---|---|---|
| `(empty)` | Slash command | 4 |
| `aim` | Slash command | 1 |
| `amazed` | Slash command | 1 |
| `angry` | Slash command | 1 |
| `bell` | Slash command | 25 |
| `blush` | Slash command | 1 |
| `bow` | Slash command | 1 |
| `cheer` | Slash command | 1 |
| `clap` | Slash command | 1 |
| `comfort` | Slash command | 1 |
| `cry` | Slash command | 1 |
| `dance` | Slash command | 1 |
| `dance1` | Slash command | 1 |
| `dance2` | Slash command | 1 |
| `dance3` | Slash command | 1 |
| `dance4` | Slash command | 1 |
| `doubt` | Slash command | 1 |
| `doze` | Slash command | 1 |
| `fume` | Slash command | 1 |
| `goodbye` | Slash command | 1 |
| `grin` | Slash command | 1 |
| `huh` | Slash command | 1 |
| `hurray` | Slash command | 1 |
| `jobemote` | Slash command | 22 |
| `joy` | Slash command | 1 |
| `jump` | Slash command | 1 |
| `kneel` | Slash command | 1 |
| `laugh` | Slash command | 1 |
| `muted` | Slash command | 1 |
| `no` | Slash command | 1 |
| `panic` | Slash command | 1 |
| `point` | Slash command | 1 |
| `poke` | Slash command | 1 |
| `praise` | Slash command | 1 |
| `psych` | Slash command | 1 |
| `salute` | Slash command | 1 |
| `shocked` | Slash command | 1 |
| `sigh` | Slash command | 1 |
| `sit` | Slash command | 1 |
| `sitchair` | Slash command | 13 |
| `slap` | Slash command | 1 |
| `smile` | Slash command | 1 |
| `stagger` | Slash command | 1 |
| `stare` | Slash command | 1 |
| `sulk` | Slash command | 1 |
| `surprised` | Slash command | 1 |
| `think` | Slash command | 1 |
| `toss` | Slash command | 1 |
| `upset` | Slash command | 1 |
| `wave` | Slash command | 1 |
| `welcome` | Slash command | 1 |
| `yes` | Slash command | 1 |

### EmoteRecord.arguments

| Value | Meaning | Records |
|---|---|---|
| `(empty)` | Command argument | 53 |
| `1` | Command argument | 1 |
| `10` | Command argument | 1 |
| `11` | Command argument | 1 |
| `12` | Command argument | 1 |
| `2` | Command argument | 1 |
| `3` | Command argument | 1 |
| `4` | Command argument | 1 |
| `5` | Command argument | 1 |
| `6` | Command argument | 1 |
| `7` | Command argument | 1 |
| `8` | Command argument | 1 |
| `9` | Command argument | 1 |
| `A3` | Command argument | 1 |
| `A3+` | Command argument | 1 |
| `A4` | Command argument | 1 |
| `A4+` | Command argument | 1 |
| `B3` | Command argument | 1 |
| `B4` | Command argument | 1 |
| `C3` | Command argument | 1 |
| `C3+` | Command argument | 1 |
| `C4` | Command argument | 1 |
| `C4+` | Command argument | 1 |
| `C5` | Command argument | 1 |
| `D3` | Command argument | 1 |
| `D3+` | Command argument | 1 |
| `D4` | Command argument | 1 |
| `D4+` | Command argument | 1 |
| `E3` | Command argument | 1 |
| `E4` | Command argument | 1 |
| `F3` | Command argument | 1 |
| `F3+` | Command argument | 1 |
| `F4` | Command argument | 1 |
| `F4+` | Command argument | 1 |
| `G3` | Command argument | 1 |
| `G3+` | Command argument | 1 |
| `G4` | Command argument | 1 |
| `G4+` | Command argument | 1 |
| `blm` | Command argument | 1 |
| `blu` | Command argument | 1 |
| `brd` | Command argument | 1 |
| `bst` | Command argument | 1 |
| `cor` | Command argument | 1 |
| `dnc` | Command argument | 1 |
| `drg` | Command argument | 1 |
| `drk` | Command argument | 1 |
| `geo` | Command argument | 1 |
| `mnk` | Command argument | 1 |
| `nin` | Command argument | 1 |
| `pld` | Command argument | 1 |
| `pup` | Command argument | 1 |
| `rdm` | Command argument | 1 |
| `rng` | Command argument | 1 |
| `run` | Command argument | 1 |
| `sam` | Command argument | 1 |
| `sch` | Command argument | 1 |
| `smn` | Command argument | 1 |
| `thf` | Command argument | 1 |
| `war` | Command argument | 1 |
| `whm` | Command argument | 1 |

### WeatherLookup and WeatherSlot

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0 | patternId | uint8_t[256] | Pattern selected by zone number | 7032 uses zone as index; 7036 uses zone − 100. Values and counts below. |

Pattern byte offset = 6480 × patternId. Slot byte offset = pattern byte offset + 3 × (event work value 4 modulo 2160).
Event opcode 0x72 copies the three stored bytes into work values 2, 3, and 4, in order.
In file 7032, bytes 100–255 are 0. In file 7036, bytes 200–255 are 0.

The pattern number only picks a row: file 7032 uses 0 to 37 and file 7036 uses 0 to 51.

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
- Who uses the three weather values after the event has copied them?
- Which client paths use the host/configuration text and resource path directives?
- What character encoding covers the high-bit comment bytes in file 5815?
- Which event selects staff credits text number 0?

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
