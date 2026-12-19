# `ItemInfo`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `11` files, ids `73..55671` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 11 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

ItemInfo files store the client's item database, one fixed-size record per item id. The item-data cache at `0x1015D0A0` looks up an item id in a 20-byte-row category table (`0x1015B570`) and queues a `0x1400`-byte read at offset `0x1400 * (itemId + resourceOffset - firstItemId)` into the record's payload, using the localized resource id stored in that row. The read completion at `0x1015D240` calls `0x1015CA80`, which first rotates every byte of the payload left by three bits (`0x1015EEB0`) and then invokes the category callback stored in the row that `0x1015B570` found. Category callbacks therefore receive the decoded payload. An item-id request of zero returns early at `0x1015D0A0`.

The category table is filled by `0x1015CDE0`, which writes one localized resource id per row from `0x1025CC90` (selecting the language table at `0x1025CC20`). Each row gives an inclusive `firstItemId` and an exclusive `endItemId`; the rows and callbacks that cover the eleven files in this catalogue are:

| Item id range (`first <= id < end`) | Callback | Resource index | File on this page |
|---|---|---|---|
| `0x0000..0x1000` | `0x1015D760` (element item) | 40 | 73 |
| `0x1000..0x2000` | `0x1015D8D0` (preferred history) | 43 | 74 |
| `0x2000..0x2200` | `0x1015DA40` (element load) | 55 | 77 |
| `0x2200..0x2800` | `0x1015D760` (element item) | 41 | 55671 |
| `0x2800..0x4000` | `0x1015DBA0` (armor) | 53 | 76 |
| `0x4000..0x5A00` | `0x1015DD50` (weapon) | 44 | 75 |
| `0x5A00..0x7000` | `0x1015DBA0` (armor) | 54 | 55668 |
| `0x7000..0x7400` | `0x1015DF20` (grid placement) | 45 | 55667 |
| `0x7400..0x7800` | `0x1015E090` (charged equipment) | 46 | 55670 |
| `0xF000..0xF200` | `0x1015E470` (single text) | 60 | 55669 |
| `0xFFFF..0x1000F` | `0x1015EB20` (normal item) | 39 | 91 |

The same table has rows for `0x7800..0x7C00` (index 42), `0xE000..0xEFF8` (index 48), `0xEFF8..0xF000` (index 47), `0xF200..0xF600` (index 49), `0xF600..0xF614` (index 52), `0xF620..0xF630` (index 51) and `0xF630..0xF720` (index 50). Those rows name resources outside this catalogue's eleven files, and their record views are **unverified** here. An item id outside every row makes `0x1015B570` return null; `0x1015CA80` has already decoded the payload at that point, so it skips the callback and does not set the initialized flag.

Every record occupies `0x1400` bytes. The files in this page all contain an exact multiple of that stride. The first four bytes of a decoded record are the item id; the remaining bytes are one of the category views described under `categoryData`. The record's last region is an icon: a 32-bit availability word at `0x280` and image bytes from `0x284`.

### Storage slips

File 55667 (`ROM/217/21.DAT`) contains 1,024 records with consecutive ids `0x7000..0x73FF`. The December 2026 files contain Storage Slip 01 through 33 (ids 29312 through 29344), all with item kind 27 and all 64 placement bytes zero. The lists of items each slip holds were decoded separately from Porter Moogle zone event files in September 2026. See [ZoneEvents](ZoneEvents.md#storage-slip-table) and [Storage slips](../Tables/StorageSlips.md).

## Layout

| Layout parameter | Bytes / field |
|---|---|
| **record-size** | `5120` |

```cpp
struct ItemInfoRecord {
    uint32_t itemId;               // +0x00
    uint16_t recordKind;           // +0x04, low property word
    uint16_t recordDetail;         // +0x06, high property word
    uint8_t categoryData[632];     // +0x08 .. +0x27F, interpreted by the item-id range view
    uint32_t iconDataAvailability; // +0x280
    uint8_t iconImageData[4476];   // +0x284 .. +0x13FF
};
```

The 632-byte region from `+0x08` to `+0x27F` is a union of category views because the same storage has different fixed fields in each item-id range. Each C structure below begins at record offset `+0x08`, covers exactly 632 bytes and excludes the common eight-byte prefix and icon region. Offsets in comments are relative to the entire decoded record. The generated census scans the common envelope fields; because the views overlap the category region, it does not classify their per-view fields.

```c
// 0x0000 <= id < 0x1000 (file 73) and 0x2200 <= id < 0x2800 (file 55671): callback 0x1015D760
struct ElementItemView {
    uint16_t stackCount;            // +0x08
    uint16_t itemKind;              // +0x0A
    uint16_t itemCategory;          // +0x0C
    uint16_t itemHistoryValue;      // +0x0E
    uint16_t elementIndex;          // +0x10
    uint16_t elementDetailValue;    // +0x12
    uint16_t itemHistoryMetadata;   // +0x14
    uint8_t  unused16;              // +0x16
    uint8_t  learnedResourceKind;   // +0x17
    uint16_t learnedResourceId;     // +0x18
    uint8_t  padding1A[2];          // +0x1A
    uint8_t  packedText[612];       // +0x1C .. +0x27F
};

// 0x1000 <= id < 0x2000 (file 74): callback 0x1015D8D0
struct PreferredHistoryView {
    uint16_t stackCount;            // +0x08
    uint16_t itemKind;              // +0x0A
    uint16_t itemCategory;          // +0x0C
    uint16_t itemHistoryValue;      // +0x0E
    uint16_t preferredHistoryValue; // +0x10
    uint16_t itemHistoryMetadata;   // +0x12
    uint8_t  unused14;              // +0x14
    uint8_t  learnedResourceKind;   // +0x15
    uint16_t learnedResourceId;     // +0x16
    uint8_t  historyTrailingBytes[3]; // +0x18
    uint8_t  padding1B;             // +0x1B
    uint8_t  packedText[612];       // +0x1C .. +0x27F
};

// 0x2000 <= id < 0x2200 (file 77): callback 0x1015DA40
struct ElementLoadView {
    uint16_t stackCount;            // +0x08
    uint16_t itemKind;              // +0x0A
    uint16_t itemCategory;          // +0x0C
    uint16_t itemHistoryValue;      // +0x0E
    uint16_t equipSlotMask;         // +0x10
    uint8_t  padding12[2];          // +0x12
    uint32_t jobMask;               // +0x14
    uint16_t equipLevel;            // +0x18
    uint16_t itemHistoryMetadata;   // +0x1A
    uint8_t  packedText[612];       // +0x1C .. +0x27F
};

// 0x2800 <= id < 0x4000 (file 76) and 0x5A00 <= id < 0x7000 (file 55668): callback 0x1015DBA0
struct ArmorView {
    uint16_t stackCount;            // +0x08
    uint16_t itemKind;              // +0x0A
    uint16_t itemCategory;          // +0x0C
    uint16_t itemHistoryValue;      // +0x0E
    uint16_t equipLevel;            // +0x10
    uint16_t equipSlotMask;         // +0x12
    uint16_t raceMask;              // +0x14
    uint8_t  padding16[2];          // +0x16
    uint32_t jobMask;               // +0x18
    uint8_t  secondaryLevelLimit;   // +0x1C
    uint8_t  padding1D;             // +0x1D
    uint16_t equipmentDefense;      // +0x1E
    uint8_t  maxCharges;            // +0x20
    uint8_t  castingTime;           // +0x21
    uint16_t baseDuration;          // +0x22
    uint32_t intervalDuration;      // +0x24
    uint16_t itemHistoryMetadata;   // +0x28
    uint8_t  labelValue;            // +0x2A
    uint8_t  detailLayoutMarker;    // +0x2B
    uint8_t  itemMode;              // +0x2C
    uint8_t  historyTrailingBytes[3]; // +0x2D
    uint8_t  packedText[592];       // +0x30 .. +0x27F
};

// 0x4000 <= id < 0x5A00 (file 75): callback 0x1015DD50
struct WeaponView {
    uint16_t stackCount;            // +0x08
    uint16_t itemKind;              // +0x0A
    uint16_t itemCategory;          // +0x0C
    uint16_t itemHistoryValue;      // +0x0E
    uint16_t equipLevel;            // +0x10
    uint16_t equipSlotMask;         // +0x12
    uint16_t raceMask;              // +0x14
    uint8_t  padding16[2];          // +0x16
    uint32_t jobMask;               // +0x18
    uint8_t  secondaryLevelLimit;   // +0x1C
    uint8_t  unused1D[3];           // +0x1D
    uint16_t weaponDamage;          // +0x20
    uint16_t weaponDelay;           // +0x22
    uint16_t weaponDamageRate;      // +0x24
    int16_t  weaponSkill;           // +0x26
    uint8_t  motionStateIndex;      // +0x28
    uint8_t  unused29[3];           // +0x29
    uint8_t  maxCharges;            // +0x2C
    uint8_t  castingTime;           // +0x2D
    uint16_t baseDuration;          // +0x2E
    uint32_t intervalDuration;      // +0x30
    uint16_t itemHistoryMetadata;   // +0x34
    uint8_t  labelValue;            // +0x36
    uint8_t  detailLayoutMarker;    // +0x37
    uint8_t  itemMode;              // +0x38
    uint8_t  historyTrailingBytes[3]; // +0x39
    uint8_t  packedText[580];       // +0x3C .. +0x27F
};

// 0x7000 <= id < 0x7400 (file 55667): callback 0x1015DF20
struct GridPlacementView {
    uint16_t stackCount;            // +0x08
    uint16_t itemKind;              // +0x0A
    uint16_t itemCategory;          // +0x0C
    uint16_t itemHistoryValue;      // +0x0E
    uint16_t preferredHistoryValue; // +0x10
    uint16_t itemHistoryMetadata;   // +0x12
    int8_t   placementCells[64];    // +0x14
    uint8_t  packedText[556];       // +0x54 .. +0x27F
};

// 0x7400 <= id < 0x7800 (file 55670): callback 0x1015E090
struct ChargedEquipmentView {
    uint16_t stackCount;            // +0x08
    uint16_t itemKind;              // +0x0A
    uint16_t itemCategory;          // +0x0C
    uint16_t itemHistoryValue;      // +0x0E
    uint16_t equipLevel;            // +0x10
    uint16_t equipSlotMask;         // +0x12
    uint16_t raceMask;              // +0x14
    uint8_t  padding16[2];          // +0x16
    uint32_t jobMask;               // +0x18
    uint16_t instinctCost;          // +0x1C
    uint8_t  maxCharges;            // +0x1E
    uint8_t  castingTime;           // +0x1F
    uint16_t baseDuration;          // +0x20
    uint8_t  padding22[2];          // +0x22
    uint32_t intervalDuration;      // +0x24
    uint16_t itemHistoryMetadata;   // +0x28
    uint8_t  padding2A[2];          // +0x2A
    uint8_t  packedText[596];       // +0x2C .. +0x27F
};

// 0xF000 <= id < 0xF200 (file 55669): callback 0x1015E470
struct SingleTextView {
    char     displayText[32];       // +0x08
    uint16_t itemKind;              // +0x28
    uint16_t levelIndex;            // +0x2A
    uint16_t itemCategory;          // +0x2C
    uint16_t historyCopiedWords[2]; // +0x2E
    uint8_t  padding32[2];          // +0x32
    uint32_t abilityRecords[16];    // +0x34
    uint8_t  packedText[524];       // +0x74 .. +0x27F
};

// 0xFFFF <= id < 0x1000F (file 91): callback 0x1015EB20
struct NormalItemView {
    uint16_t stackCount;            // +0x08
    uint16_t itemKind;              // +0x0A
    uint16_t itemCategory;          // +0x0C
    uint16_t itemHistoryValue;      // +0x0E
    uint16_t itemHistoryMetadata;   // +0x10
    uint8_t  padding12[2];          // +0x12
    uint8_t  packedItemData[620];   // +0x14 .. +0x27F
};
```

## Fields

### itemId

Unsigned 32-bit item id at record `+0x00`. The requested item id is supplied separately to `0x1015D0A0`, which uses it to form the file read offset and caches it outside the payload at object offset `+0x14B0`. `0x1015CA80` uses that cached id through `0x1015B570` to select the callback. `0x1015CC40` also passes it to the icon constructor and compares it with `0xFFFF`. The census finds 31,233 distinct ids from 0 to 65,535; id 0 occurs 16 times (once as the first record of file 73 and in the 15 empty records of file 91) and every other present id occurs once.

### recordKind

Low 16 bits of the four-byte property value at record `+0x04`. `0x1013D9F0` tests this word; `0x1015B6B0` copies the whole four-byte property value into the item history entry and `0x1021E9E0` reads the two words separately as record kind and detail. The census has 713 distinct values from 0 to 64,632; the most common are `63552 (0xF840)` (5,474 records), `61506 (0xF042)` (2,229 records) and `63572 (0xF854)` (2,035 records).

### recordDetail

High 16 bits of the four-byte property value at record `+0x04`. `0x1015B6B0` copies it with `recordKind`; `0x1021E9E0` reads it as the record's detail value. It is `0` in every record; the census class is always zero.

### categoryData

The common fields `stackCount` (`+0x08`), `itemKind` (`+0x0A`), `itemCategory` (`+0x0C`) and `itemHistoryValue` (`+0x0E`) occur in every view except the single-text view. The normal-item table below gives their uses.

Opaque 632-byte region from `+0x08` through `+0x27F` in the fixed record scan; `0x1015CA80` selects one category callback by the item id, and that callback binds the view's fields to record slots without changing the bytes. The census finds 24,877 distinct byte sequences, with element values from 0 to 255. Common fields in ten of the eleven views are `stackCount` (`+0x08`, read as the stack count by `0x101F6280` case `0x1B` and tested by `0x1015CC40`), `itemKind` (`+0x0A`, selects item behavior in `0x1013D9F0`), `itemCategory` (`+0x0C`, published at record `+0x14F4` by `0x1015EB20` / tested by `0x1020A4A0`) and `itemHistoryValue` (`+0x0E`, copied by `0x1015B6B0`). The single-text view instead starts with `displayText` at `+0x08` and places `itemKind` at `+0x28`. Each view's fields and their `+0x08`-region offsets are as follows.

#### Element item view (`0x1015D760`, files 73 and 55671)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x10` | `uint16_t` | `elementIndex` | Element index; item kinds `0xA`, `0xC` and `0xE` draw element glyph `0xEF`, `0x1F + index` when the value is at most 7 (`0x1013EC80`). |
| `+0x12` | `uint16_t` | `elementDetailValue` | Element detail formatted after the glyph with string `(10, 0x38)` (`0x1013EC80`). |
| `+0x14` | `uint16_t` | `itemHistoryMetadata` | Copied to the history entry by `0x1015B6B0`. |
| `+0x16` | `uint8_t` | `unused16` | No record slot reaches it in `0x1015D760`, `0x1015B6B0`, `0x1013EC80` or `0x101F6280`. |
| `+0x17` | `uint8_t` | `learnedResourceKind` | Item kind `0x1A` branches on it (`0x101F6280`); history writer copies it (`0x1015B6B0`). |
| `+0x18` | `uint16_t` | `learnedResourceId` | Item kind `0x1A` reads this resource word (`0x101F6280`). |
| `+0x1C` | `uint8_t[612]` | `packedText` | Passed to the packed-text initializer `0x1015D4C0` with one parser span. |

#### Preferred history view (`0x1015D8D0`, file 74)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x10` | `uint16_t` | `preferredHistoryValue` | Preferred history word; `0x1015B6B0` copies it to the history entry. |
| `+0x12` | `uint16_t` | `itemHistoryMetadata` | Copied by `0x1015B6B0`. |
| `+0x14` | `uint8_t` | `unused14` | No record slot reaches it in `0x1015D8D0`, `0x1015B6B0`, `0x1013EC80` or `0x101F6280`. |
| `+0x15` | `uint8_t` | `learnedResourceKind` | Item kind `0x1A` branches on it (`0x101F6280`); copied by `0x1015B6B0`. |
| `+0x16` | `uint16_t` | `learnedResourceId` | Item kind `0x1A` reads this word (`0x101F6280`). |
| `+0x18` | `uint8_t[3]` | `historyTrailingBytes` | Only `0x1015B6B0` reads them, as the three trailing entry bytes at entry `+0x1B0..+0x1B2`. |
| `+0x1C` | `uint8_t[612]` | `packedText` | Passed to `0x1015D4C0` with one parser span. |

#### Element load view (`0x1015DA40`, file 77)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x10` | `uint16_t` | `equipSlotMask` | Equipment slots the item fits (PS2 `m_EquipPos`); `0x10132BB4` copies it into the slot selection, `0x10133540` tests it against blocked slots, and `0x1013D9F0` tests it for kind 5. |
| `+0x12` | `uint8_t[2]` | `padding12` | Alignment bytes before `jobMask`; the callback stores no pointer to them and no listed reader reads them. |
| `+0x14` | `uint32_t` | `jobMask` | Job bitmask; item kinds 4 and 5 pass it to the job-name formatter `0x1013C320`, `0x10133540` tests the current job's bit, and puppet attachment rows read it as eight 4-bit element loads (`0x1013EDFB`). |
| `+0x18` | `uint16_t` | `equipLevel` | Equipment level; `0x10133540` compares it with the player's superior level, and `0x101F6280` reads it for equipment coloring. |
| `+0x1A` | `uint16_t` | `itemHistoryMetadata` | Copied by `0x1015B6B0`. |
| `+0x1C` | `uint8_t[612]` | `packedText` | Passed to `0x1015D4C0` with one parser span. |

#### Armor view (`0x1015DBA0`, files 76 and 55668)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x10` | `uint16_t` | `equipLevel` | Equipment level; compared with the player's superior level by `0x10133540` and read for equipment coloring by `0x101F6280`. |
| `+0x12` | `uint16_t` | `equipSlotMask` | Equipment slots the item fits; `0x10132BB4`, `0x10133540` and `0x1013D9F0` use it as for the element-load view. |
| `+0x14` | `uint16_t` | `raceMask` | Race bitmask; `0x10133540` tests the bit selected by the entity record's race byte at `+0xEF`. |
| `+0x16` | `uint8_t[2]` | `padding16` | Alignment bytes before `jobMask`; the callback stores no pointer and the listed readers do not read them. |
| `+0x18` | `uint32_t` | `jobMask` | Job bitmask; same uses as in the element-load view (`0x1013C320`, `0x10133540`, `0x1013EDFB`). |
| `+0x1C` | `uint8_t` | `secondaryLevelLimit` | Compared with the player's superior level by `0x10133540`. |
| `+0x1D` | `uint8_t` | `padding1D` | Alignment byte before `equipmentDefense`; not bound and not read. |
| `+0x1E` | `uint16_t` | `equipmentDefense` | Armor value (PS2 `m_EquipAC`); the history writer `0x1015B6B0` saves it and `0x1013C5B0` uses it for kind 5. |
| `+0x20` | `uint8_t` | `maxCharges` | Maximum charge count; `0x1013D0E0` displays it and `0x1015B6B0` copies it. |
| `+0x21` | `uint8_t` | `castingTime` | Widened into the entry's item-use duration word by `0x1015B6B0`; insn `0x101F1ABB` scales it for the item-use cast-time menu. |
| `+0x22` | `uint16_t` | `baseDuration` | Base use or recast duration; bound to the record and copied by `0x1015B6B0`. |
| `+0x24` | `uint32_t` | `intervalDuration` | Interval duration; bound and copied by `0x1015B6B0`. |
| `+0x28` | `uint16_t` | `itemHistoryMetadata` | Copied by `0x1015B6B0`. |
| `+0x2A` | `uint8_t` | `labelValue` | Detail-line value passed by item kinds 4 and 5 to the detail-label formatter (`0x1013EC80`, insn `0x1013EE35`). |
| `+0x2B` | `uint8_t` | `detailLayoutMarker` | When 1, `0x1013D780` moves augmentation text out of the inline item-info rows; copied by `0x1015B6B0`. |
| `+0x2C` | `uint8_t` | `itemMode` | Kept as the entry's mode by `0x1015B6B0`; `0x101319C0` reads it there. |
| `+0x2D` | `uint8_t[3]` | `historyTrailingBytes` | Only `0x1015B6B0` reads them, as entry `+0x1B0..+0x1B2`. |
| `+0x30` | `uint8_t[592]` | `packedText` | Passed to `0x1015D4C0` with one parser span. |

#### Weapon view (`0x1015DD50`, file 75)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x10` | `uint16_t` | `equipLevel` | Equipment level; compared by `0x10133540` and read for coloring by `0x101F6280`. |
| `+0x12` | `uint16_t` | `equipSlotMask` | Equipment slots the item fits; same uses as the armor view. |
| `+0x14` | `uint16_t` | `raceMask` | Race bitmask; `0x10133540` tests it against the entity race byte. |
| `+0x16` | `uint8_t[2]` | `padding16` | Alignment bytes before `jobMask`; not bound and not read. |
| `+0x18` | `uint32_t` | `jobMask` | Job bitmask; same uses as the armor view. |
| `+0x1C` | `uint8_t` | `secondaryLevelLimit` | Compared with the player's superior level by `0x10133540`. |
| `+0x1D` | `uint8_t[3]` | `unused1D` | No record slot reaches these bytes in `0x1015DD50`, `0x1015B6B0`, `0x1013EC80` or `0x101F6280`. |
| `+0x20` | `uint16_t` | `weaponDamage` | Weapon damage (PS2 `m_Damage`); bound separately and copied by `0x1015B6B0`. |
| `+0x22` | `uint16_t` | `weaponDelay` | Weapon delay (PS2 `m_AttackDilay`); bound separately and copied by `0x1015B6B0`. |
| `+0x24` | `uint16_t` | `weaponDamageRate` | Weapon damage rate (PS2 `m_Dmage60`); bound separately and copied by `0x1015B6B0`. |
| `+0x26` | `int16_t` | `weaponSkill` | Weapon-skill word (PS2 `m_pUseSkill`); item kinds 4 and 5 blank the level/job line when it is `0xFF` or `0x30` (`0x1013EC80`). |
| `+0x28` | `uint8_t` | `motionStateIndex` | Bound at insn `0x1015DF11`; the history writer keeps it as the entry state byte, which the entity motion resolver `0x100A0E90` adds to its motion base. |
| `+0x29` | `uint8_t[3]` | `unused29` | No record slot reaches these bytes in `0x1015DD50`, `0x1015B6B0`, `0x1013EC80` or `0x101F6280`. |
| `+0x2C` | `uint8_t` | `maxCharges` | Maximum charge count; displayed by `0x1013D0E0` and copied by `0x1015B6B0`. |
| `+0x2D` | `uint8_t` | `castingTime` | Widened into item-use duration by `0x1015B6B0`; scaled by insn `0x101F1ABB`. |
| `+0x2E` | `uint16_t` | `baseDuration` | Base duration; copied by `0x1015B6B0`. |
| `+0x30` | `uint32_t` | `intervalDuration` | Interval duration; copied by `0x1015B6B0`. |
| `+0x34` | `uint16_t` | `itemHistoryMetadata` | Copied by `0x1015B6B0`. |
| `+0x36` | `uint8_t` | `labelValue` | Detail-line value for kinds 4 and 5 (`0x1013EC80`, insn `0x1013EE35`). |
| `+0x37` | `uint8_t` | `detailLayoutMarker` | Marker moving augmentation text out of inline rows when 1 (`0x1013D780`); copied by `0x1015B6B0`. |
| `+0x38` | `uint8_t` | `itemMode` | Entry mode byte; copied by `0x1015B6B0`, read by `0x101319C0`. |
| `+0x39` | `uint8_t[3]` | `historyTrailingBytes` | Only `0x1015B6B0` reads them, as entry `+0x1B0..+0x1B2`. |
| `+0x3C` | `uint8_t[580]` | `packedText` | Passed to `0x1015D4C0` with one parser span. |

#### Grid placement view (`0x1015DF20`, file 55667)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x10` | `uint16_t` | `preferredHistoryValue` | Preferred history word; copied by `0x1015B6B0`. |
| `+0x12` | `uint16_t` | `itemHistoryMetadata` | Copied by `0x1015B6B0`. |
| `+0x14` | `int8_t[64]` | `placementCells` | Signed placement cells; the grid-placement menu reads the first 25 as cells (`0x101FF0C4`, `0x101FF73E`, `0x101FF8CE`), its update reads bytes 0 and 1 as entry state, and the location filter tests them as 512 location bits (`0x101FFBFF`). |
| `+0x54` | `uint8_t[556]` | `packedText` | Passed to `0x1015D4C0` with one parser span. |

#### Charged equipment view (`0x1015E090`, file 55670)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x10` | `uint16_t` | `equipLevel` | Equipment level; compared by `0x10133540` and read for coloring by `0x101F6280`. |
| `+0x12` | `uint16_t` | `equipSlotMask` | Equipment slots the item fits; same uses as the armor view. |
| `+0x14` | `uint16_t` | `raceMask` | Race bitmask tested by `0x10133540`. |
| `+0x16` | `uint8_t[2]` | `padding16` | Alignment bytes before `jobMask`; not bound and not read. |
| `+0x18` | `uint32_t` | `jobMask` | Job bitmask; same uses as the armor view. |
| `+0x1C` | `uint16_t` | `instinctCost` | Cost word dereferenced by `0x101433C0`; the pending-record initializer `0x1015E380` clears this slot. |
| `+0x1E` | `uint8_t` | `maxCharges` | Maximum charge count; displayed by `0x1013D0E0` and copied by `0x1015B6B0`. |
| `+0x1F` | `uint8_t` | `castingTime` | Widened into item-use duration by `0x1015B6B0`. |
| `+0x20` | `uint16_t` | `baseDuration` | Base duration; copied by `0x1015B6B0`. |
| `+0x22` | `uint8_t[2]` | `padding22` | Alignment bytes before `intervalDuration`; not bound and not read. |
| `+0x24` | `uint32_t` | `intervalDuration` | Interval duration; copied by `0x1015B6B0`. |
| `+0x28` | `uint16_t` | `itemHistoryMetadata` | Copied by `0x1015B6B0`. |
| `+0x2A` | `uint8_t[2]` | `padding2A` | Alignment bytes before `packedText`; not bound and not read. |
| `+0x2C` | `uint8_t[596]` | `packedText` | Passed to `0x1015D4C0` with one parser span. |

#### Single-text view (`0x1015E470`, file 55669)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x08` | `char[32]` | `displayText` | Inline text pointer bound at record `+0x1538`; case `0x2A` of `0x101F6280` sends it to the row text slot. |
| `+0x28` | `uint16_t` | `itemKind` | Item kind; chooses item behavior in `0x1013D9F0`. |
| `+0x2A` | `uint16_t` | `levelIndex` | Lookup index; case `0x2B` of `0x101F6280` dereferences it before drawing its level. |
| `+0x2C` | `uint16_t` | `itemCategory` | Category word; read by `0x1020A4A0` through the record slot. |
| `+0x2E` | `uint16_t[2]` | `historyCopiedWords` | Two words that only `0x1015B6B0` copies to the history entry. |
| `+0x32` | `uint8_t[2]` | `padding32` | Alignment bytes before `abilityRecords`; not bound and not read. |
| `+0x34` | `uint32_t[16]` | `abilityRecords` | Sixteen ability dwords copied by `0x1015B6B0`; the player ability-flag refresh (`0x100998A0`, insn `0x10099922`) walks them. |
| `+0x74` | `uint8_t[524]` | `packedText` | Passed to the single-text initializer `0x1015D710`. |

#### Normal item view (`0x1015EB20`, file 91)

| Offset | Type | Field | Meaning and use |
|---|---|---|---|
| `+0x08` | `uint16_t` | `stackCount` | Stack count; tested by `0x1015CC40` and read for case `0x1B` by `0x101F6280`. |
| `+0x0A` | `uint16_t` | `itemKind` | Item kind; selects item behavior in `0x1013D9F0`. |
| `+0x0C` | `uint16_t` | `itemCategory` | Category word; read by `0x1020A4A0`. |
| `+0x0E` | `uint16_t` | `itemHistoryValue` | Copied by `0x1015B6B0`. |
| `+0x10` | `uint16_t` | `itemHistoryMetadata` | Copied by `0x1015B6B0`. |
| `+0x14` | `uint8_t[620]` | `packedItemData` | Passed to `0x1015D4C0` with one parser span. |

### iconDataAvailability

32-bit word at record `+0x280`; `0x1015CC67` tests it before creating an icon, and `0x1015CC40` passes it as the third argument to the icon constructor `0x10026890`, which ignores that argument and reads `iconImageData[0]` as the format byte. In the census it is `2105 (0x839)` in 31,233 records and `0` in the 15 all-zero records of file 91.

### iconImageData

Bytes from record `+0x284` through `+0x13FF`, passed to `0x10026890`; the constructor reads the first byte as the image format (high bit selects one branch, bits 4 to 6 choose the DXT format passed to the texture-format selector together with the remaining bytes). The census finds 13,653 distinct byte sequences, with element values from 0 to 255; the stored icon bytes are opaque image data to this parser.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`11` of `11` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ItemInfoRecord` | repeated from file offset 0 (as many as fit) | 31,248 | 11 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `itemId` | `uint32_t` | +0x00 | widely variable | 0 .. 65535 (0xFFFF), 31,233 distinct; most common `0` ×16, `1` ×1, `2` ×1, `3` ×1, `4` ×1 |
| `recordKind` | `uint16_t` | +0x04 | widely variable | 0 .. 64632 (0xFC78), 713 distinct; most common `63552 (0xF840)` ×5,474, `61506 (0xF042)` ×2,229, `63572 (0xF854)` ×2,035, `2080 (0x820)` ×2,002, `2084 (0x824)` ×1,801 |
| `recordDetail` | `uint16_t` | +0x06 | always zero | `0` |
| `categoryData` | `uint8_t[632]` | +0x08 | widely variable | 24,877 distinct; element values 0 .. 255 (0xFF); most common `01000100C8000100040000000000000000000100050000002C000000000000004C00000001000000500000000000000070000000000000009000000000000000010000000000000000000000000000000000000000000000000000002E00000000000000010000000000000000000000000000000000000000000000000000002E000000010000000000000000000000000000000000000000000000000000002E000000010000000000000000000000000000000000000000000000000000002E00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000` ×1,595, `01000500000000007F0020002A010000FEFF1F000000000000000000000000000000000000000000050000002C000000000000004C00000001000000500000000000000070000000000000009000000000000000010000000000000000000000000000000000000000000000000000002E00000000000000010000000000000000000000000000000000000000000000000000002E000000010000000000000000000000000000000000000000000000000000002E000000010000000000000000000000000000000000000000000000000000002E0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000` ×1,449, `0100000073270000010003000000000000000000000000000300F0004B000100FF00000000000000000000000000000000000001050000002C000000000000004C00000001000000500000000000000070000000000000009000000000000000010000000000000000000000000000000000000000000000000000002E00000000000000010000000000000000000000000000000000000000000000000000002E000000010000000000000000000000000000000000000000000000000000002E000000010000000000000000000000000000000000000000000000000000002E0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000` ×914 |
| `iconDataAvailability` | `uint32_t` | +0x280 | small set (2 values) | `0` ×15, `2105 (0x839)` ×31,233; every value a multiple of 2105; bits set: 0, 3, 4, 5, 11 |
| `iconImageData` | `uint8_t[4476]` | +0x284 | widely variable | 13,653 distinct; element values 0 .. 255 (0xFF); most common `9169636F6E202020206E6F696D61676520280000002000000020000000010008000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000FF` ×6,430, `917265636570692020303030302020202028000000200000002000000001000800000000000000000000000000000000000000000020000000000000000000000118181820191919011A1A1A201D1D1D201D1D1D202121210221212120232323012323230123232302232323202323232023232320242424012424240524242420242424202525252026262611262626202626262027272720272727202828281F2828281F282828202828282029292902292929172929291F292929202A2A2A012A2A2A1F2A2A2A202A2A2A202A2A2A202B2B2B072B2B2B0A2B2B2B102B2B2B172B2B2B182B2B2B1F2B2B2B202B2B2B202C2C2C012C2C2C0E2C2C2C0E2C2C2C162C2C2C202C2C2C202D2D2D062D2D2D0E2D2D2D1D2D2D2D202D2D2D202E2E2E012E2E2E032E2E2E072E2E2E072E2E2E162E2E2E192E2E2E202E2E2E202F2F2F012F2F2F062F2F2F112F2F2F1C2F2F2F1E2F2F2F1F2F2F2F202F2F2F202F2F2F202F2F2F203230302030303001303030013030301C3030301F30303020303030203030302030303020303030203331312031313101313131023131310B313131193131311E3131311F313131203131312034323220323232013232320E323232153232321B3232321F32323220323232203232322035333320333333013333331F33333320333333203333332036343420343434143434341F3434341F3434342035353501353535013535351F353535203535352038363620363636083636361A363636203636362036363620393737203737371F3737372037373720373737203A3838203838381F3838382039393901393939203C3A3A203A3A3A013A3A3A0D3A3A3A203D3B3B203B3B3B023B3B3B183B3B3B203B3B3B203E3C3C203C3C3C183C3C3C203D3D3D013D3D3D013D3D3D0E3D3D3D163D3D3D20403D3D203E3E3E1F3E3E3E203F3F3F0F3F3F3F113F3F3F143F3F3F20424040204040400240404020404040204141412041414120444242204242421F4242422042424220434242204543432043434302434343204443432044444420454545014545451F454545204646462047464620464646204747470247474714474747204747472048474720474747204848482048484820484848204848482049494920494949204A4A4A024A4A4A204B4B4B014B4B4B014B4B4B204C4C4C1F4C4C4C204D4D4D204D4D4D204E4E4E0B4E4E4E204F4F4F154F4F4F1F4F4F4F204F4F4F20505050205050502051515120525252205252522054545414545454205555552058585820595959205B5B5B205D5D5D015D5D5D205F5F5F206060602061616120616161206262620163626207626262206563632063636320656565206968682068686820696969206A6A6A206D6D6D206F6E6E206E6E6E206F6F6F2071717120727272207373732075757520797979207B7A7A207A7A7A20827F7F208181810186818220878484208984852086858520888888208E898A20929191200000002000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000F707000000000000000000000000000000000000000000000000000000000060A7022A0B0000000000000000000000000000000000000000000000000000898490041B1A27000000000000000000000000000000000000000000000000959767A51306241729090000000000000000000000000000000000000000009B819A828B24202324381926000000000000000000000000000000000000009C81826D87F9FEFB40231153153100000000000000000000000000000000009D81776D90FAFDFAF3F3C84A7F6B331F3400000000000000000000000000009686766DADF8F2EEF0EFEEF2DF926A493F163D00000000000000000000000091667676B3F6E4E5E5EAEAEDE9EBECD05D7A5225223B0000000000000000C38D5D5E67A9E7DDD8DDDDE6DEDCDDDCDAE0D381752C370E2F0000000000007279665E55B9CFD1C9D8D9DADAD6D1D9E3D9D8D2D1B7381B050C00000000009362665E55AAC5BA92A4BED4D1D4D2CFD4D8D7D6CBCFD6CE760D085F000000944E66664B9FB1927C818FACC2BEC2C2C7C9C9D1D1CBCBC5C2D28E253900008C4454664B7DA2715D546C8497ACB1BEC2C9C5CBCBCFC7C5C2C9C2B2CC8800A036405455846C2D252D3866768692A8B4C0C2BEC7C5C7C7C2C0B4BFCAC400E13E204A558A4A181C20252D4A667C8697A8AEB1C0C2C2BABEBEB8CDB5000000DB714A5E6D4A161218202525335471848FA2ACB4C0C0BEBEBDBFD5AF00000000C15C6777551212161818252D335471868F97A4AEBEBEBAB2C6E2010000000000A06A985D1818182016252D38405D717684929EACBABBB0B60F01000000000000001450242525252520253333385D6C7681929AA3A6A1420000000000000000000000101E2B32382D2525253838405D71768199A16E1D000000000000000000000000006821434647384A404A40546C767174743C0000000000000000000000000000000000560A304F5A485D66717C806A612E0000000000000000000000000000000000000000003935455B656A6F697800000000000000000000000000000000000000000000000000032863705957000000000000000000000000000000000000000000000000000000003A58410000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000FF` ×383, `916D6F6E705F69636F626C75652020202028000000200000002000000001000800000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000008080880080808800808088008080880080808800808088008080880080808800808088010081080101010801010108010101080101010801010108010101080101010801010108010101080101010801818188018181880181818801818188018181880181818802018208020202080202020802020208020202080282020802828288028282880282828802828288030282880282828803028308030283080302830803030308030303080303030803830308038303080383030803830388038303880383838803838388038383880383838804038388040383880403838804040388040384080403840804038408040384080404040804040408040404080404040804840408048404080404040804840408048404880484048804848408048484880504848805048488050484880505048805048508050485080504850805050488050484880504850805848508050485080505048805050488058505080505050805850508058505080585050805850508058585080505858805858508058585080585850805850588058585080585850805858508050585880585850805858508058585080585858805860508060585080605858806058588060585880605858805860508058605080605858806058588058605080606058806058588060585880606058806060588060605880606058806058588060605880606058806060588060586080606058806060588060605880686060806060588060605880686060806860588068606080686060806860608068606880686858806860608068606880686060806060608068606080686860806868608068686080686060806868608068686080706068806868608068686080686860806868688068686080686860807060688068686080686868807068688070686080706860807068688070686880706870807068688070706080707068807068688070686880707068807070688070686880707068807070688078687080707068807870708078687080707068807868708078707080787068807870708078707080787070807870688078706880787070807870708078707080787870807870708080707880787070808070788068787880807878808070788080787880807878808078788080787880807878808078788088788080887880808878788088788080887880808880808088788080888080808880888088808080908080809080888090808880908088809080888090808880908088809088888090888880908890809888908098889080988890809888908098889080988890809888908098889080A0889880A0909880A0909880A0909880A0909880A8909880A09098800000000000000000182E4B4D462500000023464D4B2E18000000000000000000000000000000144B8CCBAD5E88B3240023B38B5EA7CD904F1A00000000000000000000000C38BBB6776A746C7ABA660863BD7F68776A77B1C03B1300000000000000001B56A4816AC5E4E6D8578D5624569157D2E7E4C86A81A156140000000000001F79AA6BBEEFD0C2F1F2B26F562C5674A8F2F3C7D0EFCC6BAA8320000000000DA9946ED7F2340606AFF59A8A5725568E8FF2B4070433F0DC6E91B20B0000003ACA6BDCA21900000379F78599750C679F78F67906000014A2E06AC33E0000045672A48B1400000034F8D2747B3500317B77CEF8390000000F8BAE785D06000A7B85BE9800000020F6F068A3A8140011A2AA6AECF8230000007EC88D8B0C000656AA7FEE1C0022ECEEA177B5490000003DB57D9AEBF1260015ED899FB90900003A9A6FBEA52A64FAAB76A0520600000004509A7CA0F9642A98CC6F9A490000000A56A6784797EEB36FB5630900000000000654B774AFEB974C78A6560800000000106349D9F9BC74B04604000000000000000342B076B3F9DE4963120000000000001E7BF2AE6F9C5A62280900000000000626625AA074A6EF832300000000000007ACFBC86BBA4F3FC5F3565F403C405F56F4C8434ABA6FC1FB5605000000000033FCDC6FA3754AAA8084A6D0E9DFE9D2AB847CAA5075A76FD7FC3900000000007EF68D8EC6201C75BE99A08A8074808AA395BB82211CC09287F59B00000000005AFDB876BD3900021635759394CF949075371A020034BD7CAFFC7E000000000023FAEA6E92AE54120000020C1B1F1B0C0300001853A8926CE8FC2500000000000039FAE4A17CB6A23A1300000000000000133797BA80A4E2FA40010000000000000025C4FEC88480C3A23104000000032D56CA8181C5FDC929000000000000000000000A45F1F8BE6F787B420100003E838774B9F7F34C0C000000000000000000000000001058F7E77D94CD1C0015CB9F7AE4F75F1200000000000000000000032F140200000027EDD06CAB320031AB6EC8F02A0000000211340400000000000456ED562A02000041F684613200326584F54C0000012756EC560900000000000005084CFE6D1B0E98DA6FAB31002FA66FD5AC101862FE530D05000000000000070000005AFFF5F0EC85A0CB170014C69F7DEAF0F4FF670000000500000000093201040858F6BCA16C847B480100004983896C9EBCF56D080400320C00000039622F56E0D778618AADBB52050000000752B7B18E6173D8E05639584100000B56959D7B7A8494B68B963906000000000004349394B794847F839D8F560F004E8A89D471B79A93782F0D0000000000000000000C2E7396A4C369D48A8A5200174E63362C291D18090000000000000000000000000009181D292C36634E1E00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000FF` ×352 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `itemId` | `ItemInfoRecord` | offset 0: not matched (every plain register read would match) |
| `recordKind` | `ItemInfoRecord` | `0x1015B570` (+0x4 at 0x1015B57D); `0x1015D0A0` (+0x4 at 0x1015D158); `0x1015D4C0` (+0x4 at 0x1015D594) |
| `recordDetail` | `ItemInfoRecord` | none |
| `categoryData` | `ItemInfoRecord` | `0x1015B570` (+0x8 at 0x1015B593); `0x1015D4C0` (+0x8 at 0x1015D4FB); `0x1025CC90` (+0x8 at 0x1025CC99) |
| `iconDataAvailability` | `ItemInfoRecord` | none |
| `iconImageData` | `ItemInfoRecord` | none |

Readers decoded: `0x1015B570`, `0x1015CA80`, `0x1015CDE0`, `0x1015D0A0`, `0x1015D240`, `0x1015D4C0`, `0x1015D760`, `0x1015D8D0`, `0x1015DA40`, `0x1015DBA0`, `0x1015DD50`, `0x1015DF20`, `0x1015E090`, `0x1015E470`, `0x1015EB20`, `0x1015EEB0`, `0x1025CC20`, `0x1025CC90`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Per-view values (decoded December 11, 2026 files)

The following ranges include every stored record in the files assigned to each view, including the empty currency records. Array ranges refer to elements, and the distinct count refers to whole arrays.

### ElementItemView

5,632 records, files 73, 55671.

| Field | Values | Distinct |
|---|---:|---:|
| `stackCount` | 1 .. 99 | 3 |
| `itemKind` | 1 .. 31 | 19 |
| `itemCategory` | 100 .. 65000 | 3 |
| `itemHistoryValue` | 0 .. 96 | 2 |
| `elementIndex` | 0 .. 65535 | 9 |
| `elementDetailValue` | 0 .. 80 | 26 |
| `itemHistoryMetadata` | 0 .. 2312 | 8 |
| `unused16` | 0 | 1 |
| `learnedResourceKind` | 0 .. 3 | 2 |
| `learnedResourceId` | 0 .. 235 | 118 |
| `padding1A` | 0 | 1 |
| `packedText` | 0 .. 244 | 5,225 |

### PreferredHistoryView

4,096 records, files 74.

| Field | Values | Distinct |
|---|---:|---:|
| `stackCount` | 1 .. 99 | 3 |
| `itemKind` | 1 .. 15 | 6 |
| `itemCategory` | 0 .. 65000 | 4 |
| `itemHistoryValue` | 0 .. 96 | 5 |
| `preferredHistoryValue` | 0 .. 40 | 13 |
| `itemHistoryMetadata` | 0 .. 5475 | 33 |
| `unused14` | 0 | 1 |
| `learnedResourceKind` | 0 .. 2 | 3 |
| `learnedResourceId` | 0 .. 879 | 517 |
| `historyTrailingBytes` | 0 .. 14 | 6 |
| `padding1B` | 0 | 1 |
| `packedText` | 0 .. 239 | 2,463 |

### ElementLoadView

512 records, files 77.

| Field | Values | Distinct |
|---|---:|---:|
| `stackCount` | 0 | 1 |
| `itemKind` | 0 | 1 |
| `itemCategory` | 0 .. 9 | 10 |
| `itemHistoryValue` | 0 | 1 |
| `equipSlotMask` | 0 .. 3 | 4 |
| `padding12` | 0 | 1 |
| `jobMask` | 0 .. 1342177280 | 51 |
| `equipLevel` | 0 | 1 |
| `itemHistoryMetadata` | 0 | 1 |
| `packedText` | 0 .. 239 | 128 |

### ArmorView

11,776 records, files 76, 55668.

| Field | Values | Distinct |
|---|---:|---:|
| `stackCount` | 1 | 1 |
| `itemKind` | 5 | 1 |
| `itemCategory` | 0 .. 51099 | 797 |
| `itemHistoryValue` | 0 .. 157 | 5 |
| `equipLevel` | 1 .. 127 | 99 |
| `equipSlotMask` | 2 .. 32768 | 11 |
| `raceMask` | 0 .. 510 | 15 |
| `padding16` | 0 | 1 |
| `jobMask` | 0 .. 8388606 | 201 |
| `secondaryLevelLimit` | 0 .. 5 | 6 |
| `padding1D` | 0 | 1 |
| `equipmentDefense` | 0 .. 6 | 7 |
| `maxCharges` | 0 .. 250 | 20 |
| `castingTime` | 0 .. 64 | 14 |
| `baseDuration` | 0 .. 30 | 6 |
| `intervalDuration` | 0 .. 604800 | 25 |
| `itemHistoryMetadata` | 0 .. 28241 | 16 |
| `labelValue` | 0 .. 119 | 14 |
| `detailLayoutMarker` | 0 .. 1 | 2 |
| `itemMode` | 0 .. 3 | 2 |
| `historyTrailingBytes` | 0 .. 15 | 8 |
| `packedText` | 0 .. 239 | 10,279 |

### WeaponView

6,656 records, files 75.

| Field | Values | Distinct |
|---|---:|---:|
| `stackCount` | 1 .. 99 | 3 |
| `itemKind` | 0 .. 4 | 3 |
| `itemCategory` | 9845 .. 65099 | 1,003 |
| `itemHistoryValue` | 0 .. 157 | 6 |
| `equipLevel` | 1 .. 255 | 98 |
| `equipSlotMask` | 1 .. 8 | 5 |
| `raceMask` | 0 .. 510 | 9 |
| `padding16` | 0 | 1 |
| `jobMask` | 0 .. 8388606 | 178 |
| `secondaryLevelLimit` | 0 .. 5 | 6 |
| `unused1D` | 0 | 1 |
| `weaponDamage` | 0 .. 10851 | 459 |
| `weaponDelay` | 0 .. 65506 | 362 |
| `weaponDamageRate` | 0 .. 63529 | 1,978 |
| `weaponSkill` | 0 .. 255 | 21 |
| `motionStateIndex` | 0 .. 255 | 7 |
| `unused29` | 0 | 1 |
| `maxCharges` | 0 .. 100 | 14 |
| `castingTime` | 0 .. 60 | 10 |
| `baseDuration` | 0 .. 30 | 5 |
| `intervalDuration` | 0 .. 604800 | 17 |
| `itemHistoryMetadata` | 0 .. 22117 | 57 |
| `labelValue` | 0 .. 119 | 14 |
| `detailLayoutMarker` | 0 .. 1 | 2 |
| `itemMode` | 0 .. 5 | 5 |
| `historyTrailingBytes` | 0 .. 15 | 5 |
| `packedText` | 0 .. 239 | 5,229 |

### GridPlacementView

1,024 records, files 55667.

| Field | Values | Distinct |
|---|---:|---:|
| `stackCount` | 1 | 1 |
| `itemKind` | 1 .. 32 | 7 |
| `itemCategory` | 7000 .. 64675 | 786 |
| `itemHistoryValue` | 0 .. 1 | 2 |
| `preferredHistoryValue` | 0 .. 4 | 2 |
| `itemHistoryMetadata` | 0 | 1 |
| `placementCells` | -64 .. 123 | 133 |
| `packedText` | 0 .. 228 | 195 |

### ChargedEquipmentView

1,024 records, files 55670.

| Field | Values | Distinct |
|---|---:|---:|
| `stackCount` | 1 | 1 |
| `itemKind` | 30 | 1 |
| `itemCategory` | 4 .. 999 | 231 |
| `itemHistoryValue` | 0 | 1 |
| `equipLevel` | 1 | 1 |
| `equipSlotMask` | 0 | 1 |
| `raceMask` | 510 | 1 |
| `padding16` | 0 | 1 |
| `jobMask` | 0 | 1 |
| `instinctCost` | 1 .. 255 | 17 |
| `maxCharges` | 0 | 1 |
| `castingTime` | 0 | 1 |
| `baseDuration` | 0 | 1 |
| `padding22` | 0 | 1 |
| `intervalDuration` | 0 | 1 |
| `itemHistoryMetadata` | 0 | 1 |
| `padding2A` | 0 | 1 |
| `packedText` | 0 .. 239 | 228 |

### SingleTextView

512 records, files 55669.

| Field | Values | Distinct |
|---|---:|---:|
| `displayText` | 0 .. 122 | 127 |
| `itemKind` | 0 .. 19 | 20 |
| `levelIndex` | 0 .. 255 | 256 |
| `itemCategory` | 0 .. 190 | 161 |
| `historyCopiedWords` | 0 .. 2 | 6 |
| `padding32` | 0 | 1 |
| `abilityRecords` | 0 .. 4294905477 | 269 |
| `packedText` | 0 .. 122 | 183 |

### NormalItemView

16 records, files 91.

| Field | Values | Distinct |
|---|---:|---:|
| `stackCount` | 0 .. 57599 | 2 |
| `itemKind` | 0 .. 9 | 2 |
| `itemCategory` | 0 | 1 |
| `itemHistoryValue` | 0 | 1 |
| `itemHistoryMetadata` | 0 | 1 |
| `padding12` | 0 | 1 |
| `packedItemData` | 0 .. 148 | 2 |

## Reading / Unpacking

Each file is a sequence of `0x1400`-byte stored records. Read the file bytes and, for each record, rotate every byte left by three bits: `(b << 3) | (b >> 5)`. That is `0x1015EEB0` applied in place to the whole `0x1400`-byte payload. After decoding, the record's item id is the little-endian 32-bit word at `+0x00`; select the view from the item-id range table above, then read the view's fields and the shared icon header at `+0x280`. The tag at `+0x04` is `recordKind` in its low 16 bits and `recordDetail` in its high 16 bits; `+0x08` onwards is the selected view. The packed text block uses the DMSG row format handled by the text parser reached from `0x1015D4C0`. The detailed string and icon encodings require their own parser.

This C# sample decodes every record of a real file and prints the common fields plus a few view fields:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;
using System.Linq;

static byte RotateLeft3(byte b) => (byte)((b << 3) | (b >> 5));

static void ReadItemInfo(string path)
{
    var data = File.ReadAllBytes(path);
    if (data.Length % 0x1400 != 0)
        throw new InvalidDataException("Truncated item record");
    for (var offset = 0; offset + 0x1400 <= data.Length; offset += 0x1400)
    {
        var record = new byte[0x1400];
        for (var i = 0; i < record.Length; i++)
            record[i] = RotateLeft3(data[offset + i]);

        if (record.All(b => b == 0))
            continue; // Empty currency slot.

        var itemId = BinaryPrimitives.ReadUInt32LittleEndian(record.AsSpan(0x00));
        var recordKind = BinaryPrimitives.ReadUInt16LittleEndian(record.AsSpan(0x04));
        var recordDetail = BinaryPrimitives.ReadUInt16LittleEndian(record.AsSpan(0x06));
        var iconAvailability = BinaryPrimitives.ReadUInt32LittleEndian(record.AsSpan(0x280));

        string summary;
        if (itemId is >= 0x2800 and < 0x4000 || itemId is >= 0x5A00 and < 0x7000)
            summary = $"armor lv {BinaryPrimitives.ReadUInt16LittleEndian(record.AsSpan(0x10))} " +
                      $"def {BinaryPrimitives.ReadUInt16LittleEndian(record.AsSpan(0x1E))}";
        else if (itemId is >= 0x4000 and < 0x5A00)
            summary = $"weapon dmg {BinaryPrimitives.ReadUInt16LittleEndian(record.AsSpan(0x20))} " +
                      $"delay {BinaryPrimitives.ReadUInt16LittleEndian(record.AsSpan(0x22))}";
        else if (itemId is >= 0xF000 and < 0xF200)
            summary = $"kind {BinaryPrimitives.ReadUInt16LittleEndian(record.AsSpan(0x28))}";
        else
            summary = $"stack {BinaryPrimitives.ReadUInt16LittleEndian(record.AsSpan(0x08))}";

        // +0x284..+0x13FF is the icon image passed to the icon constructor.
        Console.WriteLine($"{itemId:X4} kind={recordKind} detail={recordDetail} icon={iconAvailability} {summary}");
    }
}
```

Run it on `ROM/118/106.DAT`: the first record decodes to item id `0`, stack count `1`, kind `1`, `recordKind = 61506` (`0xF042`) and `recordDetail = 0`; the armor file `ROM/118/109.DAT` starts with item id `10240` (`0x2800`). The 15 records after the first record of `ROM/174/48.DAT` decode to all-zero bytes.

## Readers

<!-- xidats:generated:begin readers -->
- `0x1015D0A0`
- `0x1015D240`
- `0x1015CA80`
- `0x1015EEB0`
- `0x1015B570`
- `0x1015CDE0`
- `0x1025CC90`
- `0x1025CC20`
- `0x1015D4C0`
- `0x1015D760`
- `0x1015D8D0`
- `0x1015DA40`
- `0x1015DBA0`
- `0x1015DD50`
- `0x1015DF20`
- `0x1015E090`
- `0x1015E470`
- `0x1015EB20`
<!-- xidats:generated:end readers -->

- `0x1015D0A0` looks up an item id in the item-cache category table and queues the `0x1400`-byte record read at the computed file offset.
- `0x1015D240` completes that read, calls `0x1015CA80` and updates history on a full `0x1400`-byte record, and resets the record on a short read.
- `0x1015CA80` decodes the payload, finds the category row, calls its callback, and fills the text line lengths.
- `0x1015EEB0` rotates each of the `0x1400` payload bytes left by three bits in place.
- `0x1015B570` searches the 20-byte category rows for the item-id range that contains the requested id.
- `0x1015CDE0` initializes the item-cache list and publishes the 18-row category table, filling each row's localized resource id.
- `0x1025CC90` resolves a localized resource id from the language table selected by `0x1025CC20`.
- `0x1025CC20` selects the Japanese, English, German or French resource-id table.
- `0x1015D4C0` seeds the record's name descriptor and text sources from a packed-text block.
- `0x1015D760` binds the element-item view and initializes its text.
- `0x1015D8D0` binds the preferred-history view and initializes its text.
- `0x1015DA40` binds the element-load view and initializes its text.
- `0x1015DBA0` binds the armor view and initializes its text.
- `0x1015DD50` binds the weapon view and initializes its text.
- `0x1015DF20` binds the grid-placement view and initializes its text.
- `0x1015E090` binds the charged-equipment view and initializes its text.
- `0x1015E470` binds the single-text view and initializes its text.
- `0x1015EB20` binds the normal-item view and initializes its packed item text.

## Sources

Earlier documentation used the category and ID tables and field terminology from [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This revision checks the December retail code and DATs directly. See the earlier source files [`item_info.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/item_info.rs), [`id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs), [`enums.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/enums.rs) and [`flags.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/flags.rs).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 73 | `ROM/118/106.DAT` | 20971520 | unknown |
| 74 | `ROM/118/107.DAT` | 20971520 | unknown |
| 75 | `ROM/118/108.DAT` | 34078720 | unknown |
| 76 | `ROM/118/109.DAT` | 31457280 | unknown |
| 77 | `ROM/118/110.DAT` | 2621440 | unknown |
| 91 | `ROM/174/48.DAT` | 81920 | unknown |
| 55667 | `ROM/217/21.DAT` | 5242880 | unknown |
| 55668 | `ROM/286/73.DAT` | 28835840 | unknown |
| 55669 | `ROM/288/67.DAT` | 2621440 | unknown |
| 55670 | `ROM/288/80.DAT` | 5242880 | unknown |
| 55671 | `ROM/301/115.DAT` | 7864320 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990) and the December 11, 2026 DAT snapshot._
