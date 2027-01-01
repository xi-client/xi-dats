# Item and item-menu records

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 62 files under 66 file IDs, from 4 to 56240 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 40960 to 34078720 bytes |
<!-- xidats:generated:end info -->

## What it is

These files hold item names, descriptions, equipment rules and icons shown by inventory and shop menus.
The same item-number lookup also loads Monstrosity, Records of Eminence, map-marker and guide-menu records.
The client requests one record when a menu or text formatter needs its number.
Embedded text uses the row structure of [DMsg](DMsg.md), without a DMsg file header.

## Layout

Files have no file header. Rotate every stored byte left by three bits before reading any field. All numbers are little-endian.
Japanese and English records occupy 0x1400 bytes. German and French item records occupy 0xC00 bytes.
Guide files shared by English, German and French use the 0x1400-byte layout.
The client item-cache reader uses a 0x1400-byte stride. The shorter stored variants need their own layout.
Client addresses below describe the 0x1400-byte reader. The legacy layouts describe bytes stored in the German and French files.
An icon is a small bitmap-style image. It has a texture key and a pixel header, rather than a BMP file header.

```cpp
#include <stdint.h>

#pragma pack(push, 1)

struct GeneralHeader {
    uint32_t itemId; // +0x00
    uint32_t flags; // +0x04
    uint16_t stack; // +0x08
    uint16_t kind; // +0x0A
    uint16_t sortKey; // +0x0C
    uint16_t targets; // +0x0E
    uint16_t element; // +0x10
    uint16_t storage; // +0x12
    uint16_t firstVersionId; // +0x14
    uint8_t padding16[0x1]; // +0x16
    uint8_t learnedKind; // +0x17
    uint16_t learnedId; // +0x18
    uint8_t padding1A[0x2]; // +0x1A
};

struct UsableHeader {
    uint32_t itemId; // +0x00
    uint32_t flags; // +0x04
    uint16_t stack; // +0x08
    uint16_t kind; // +0x0A
    uint16_t sortKey; // +0x0C
    uint16_t targets; // +0x0E
    uint16_t castTime; // +0x10
    uint16_t firstVersionId; // +0x12
    uint8_t padding14[0x1]; // +0x14
    uint8_t learnedKind; // +0x15
    uint16_t learnedId; // +0x16
    uint8_t targetRange; // +0x18
    uint8_t targetMode; // +0x19
    uint8_t actionType; // +0x1A
    uint8_t padding1B[0x1]; // +0x1B
};

struct WeaponHeader {
    uint32_t itemId; // +0x00
    uint32_t flags; // +0x04
    uint16_t stack; // +0x08
    uint16_t kind; // +0x0A
    uint16_t sortKey; // +0x0C
    uint16_t targets; // +0x0E
    uint16_t level; // +0x10
    uint16_t slots; // +0x12
    uint16_t races; // +0x14
    uint8_t padding16[0x2]; // +0x16
    uint32_t jobs; // +0x18
    uint8_t superior; // +0x1C
    uint8_t padding1D[0x3]; // +0x1D
    uint16_t damage; // +0x20
    uint16_t delay; // +0x22
    uint16_t damagePerSecond; // +0x24
    uint16_t skill; // +0x26
    uint8_t motion; // +0x28
    uint8_t padding29[0x3]; // +0x29
    uint8_t charges; // +0x2C
    uint8_t castTime; // +0x2D
    uint16_t reuseDelay; // +0x2E
    uint32_t reuseInterval; // +0x30
    uint16_t firstVersionId; // +0x34
    uint8_t itemLevel; // +0x36
    uint8_t descriptionMode; // +0x37
    uint8_t itemMode; // +0x38
    uint8_t targetRange; // +0x39
    uint8_t targetMode; // +0x3A
    uint8_t actionType; // +0x3B
};

struct ArmorHeader {
    uint32_t itemId; // +0x00
    uint32_t flags; // +0x04
    uint16_t stack; // +0x08
    uint16_t kind; // +0x0A
    uint16_t sortKey; // +0x0C
    uint16_t targets; // +0x0E
    uint16_t level; // +0x10
    uint16_t slots; // +0x12
    uint16_t races; // +0x14
    uint8_t padding16[0x2]; // +0x16
    uint32_t jobs; // +0x18
    uint8_t superior; // +0x1C
    uint8_t padding1D[0x1]; // +0x1D
    uint16_t shieldSize; // +0x1E
    uint8_t charges; // +0x20
    uint8_t castTime; // +0x21
    uint16_t reuseDelay; // +0x22
    uint32_t reuseInterval; // +0x24
    uint16_t firstVersionId; // +0x28
    uint8_t itemLevel; // +0x2A
    uint8_t descriptionMode; // +0x2B
    uint8_t itemMode; // +0x2C
    uint8_t targetRange; // +0x2D
    uint8_t targetMode; // +0x2E
    uint8_t actionType; // +0x2F
};

struct PuppetHeader {
    uint32_t itemId; // +0x00
    uint32_t flags; // +0x04
    uint16_t stack; // +0x08
    uint16_t kind; // +0x0A
    uint16_t sortKey; // +0x0C
    uint16_t targets; // +0x0E
    uint16_t slots; // +0x10
    uint8_t padding12[0x2]; // +0x12
    uint32_t elementLoads; // +0x14
    uint16_t level; // +0x18
    uint16_t firstVersionId; // +0x1A
};

struct CurrencyHeader {
    uint32_t itemId; // +0x00
    uint32_t flags; // +0x04
    uint16_t stack; // +0x08
    uint16_t kind; // +0x0A
    uint16_t sortKey; // +0x0C
    uint16_t targets; // +0x0E
    uint16_t firstVersionId; // +0x10
    uint8_t padding12[0x2]; // +0x12
};

struct InstinctListHeader {
    uint32_t itemId; // +0x00
    uint16_t entryCount; // +0x04
    uint8_t padding6[0x2]; // +0x06
};

struct MapGroupHeader {
    uint32_t itemId; // +0x00
};

struct GridHeader {
    uint32_t itemId; // +0x00
    uint32_t flags; // +0x04
    uint16_t stack; // +0x08
    uint16_t kind; // +0x0A
    uint16_t sortKey; // +0x0C
    uint16_t targets; // +0x0E
    uint16_t castTime; // +0x10
    uint16_t firstVersionId; // +0x12
    uint8_t placement[64]; // +0x14
};

struct SpeciesHeader {
    uint32_t itemId; // +0x00
    uint32_t speciesNumber; // +0x04
    char displayName[32]; // +0x08
    uint16_t kind; // +0x28
    uint16_t levelIndex; // +0x2A
    uint16_t sortKey; // +0x2C
    uint16_t copiedWords[2]; // +0x2E
    uint8_t padding32[0x2]; // +0x32
    uint32_t abilities[16]; // +0x34
};

struct InstinctHeader {
    uint32_t itemId; // +0x00
    uint32_t flags; // +0x04
    uint16_t stack; // +0x08
    uint16_t kind; // +0x0A
    uint16_t sortKey; // +0x0C
    uint16_t targets; // +0x0E
    uint16_t level; // +0x10
    uint16_t slots; // +0x12
    uint16_t races; // +0x14
    uint8_t padding16[0x2]; // +0x16
    uint32_t jobs; // +0x18
    uint16_t cost; // +0x1C
    uint8_t charges; // +0x1E
    uint8_t castTime; // +0x1F
    uint16_t reuseDelay; // +0x20
    uint8_t padding22[0x2]; // +0x22
    uint32_t reuseInterval; // +0x24
    uint16_t firstVersionId; // +0x28
    uint8_t padding2A[0x2]; // +0x2A
};

struct ObjectiveHeader {
    uint32_t itemId; // +0x00
    uint32_t attributes; // +0x04
    uint32_t repeatable; // +0x08
    int32_t requiredCount; // +0x0C
    int32_t sparks; // +0x10
    int32_t experience; // +0x14
    int32_t capacityPoints; // +0x18
    int32_t accolades; // +0x1C
};

struct ResourceMenuHeader {
    uint32_t itemId; // +0x00
    uint16_t entryCount; // +0x04
    uint8_t padding6[0x2]; // +0x06
};

struct GuideEntryHeader {
    uint32_t itemId; // +0x00
    uint8_t entryCode; // +0x04
    uint8_t pageCount; // +0x05
    uint8_t padding6[0x2]; // +0x06
};

struct GuideListHeader {
    uint32_t itemId; // +0x00
    uint8_t category; // +0x04
    uint8_t padding5[0x1]; // +0x05
    uint16_t characterCount; // +0x06
    uint32_t characters[64]; // +0x08
};

struct GridLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t flags; // +0x04
    uint16_t stack; // +0x06
    uint16_t kind; // +0x08
    uint16_t sortKey; // +0x0A
    uint16_t targets; // +0x0C
    uint16_t castTime; // +0x0E
    uint16_t firstVersionId; // +0x10
    uint8_t padding12[0x2]; // +0x12
    uint8_t placement[64]; // +0x14
};

struct ArmorLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t flags; // +0x04
    uint16_t stack; // +0x06
    uint16_t kind; // +0x08
    uint16_t sortKey; // +0x0A
    uint16_t targets; // +0x0C
    uint16_t level; // +0x0E
    uint16_t slots; // +0x10
    uint16_t races; // +0x12
    uint32_t jobs; // +0x14
    uint16_t shieldSize; // +0x18
    uint8_t charges; // +0x1A
    uint8_t castTime; // +0x1B
    uint16_t reuseDelay; // +0x1C
    uint8_t padding1E[0x2]; // +0x1E
    uint32_t reuseInterval; // +0x20
    uint16_t firstVersionId; // +0x24
    uint8_t itemLevel; // +0x26
    uint8_t descriptionMode; // +0x27
};

struct SpeciesLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t speciesNumber; // +0x04
    char displayName[32]; // +0x06
    uint16_t kind; // +0x26
    uint16_t levelIndex; // +0x28
    uint16_t sortKey; // +0x2A
    uint16_t copiedWords[2]; // +0x2C
    uint32_t abilities[16]; // +0x30
};

struct InstinctLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t flags; // +0x04
    uint16_t stack; // +0x06
    uint16_t kind; // +0x08
    uint16_t sortKey; // +0x0A
    uint16_t targets; // +0x0C
    uint16_t level; // +0x0E
    uint16_t slots; // +0x10
    uint16_t races; // +0x12
    uint32_t jobs; // +0x14
    uint16_t cost; // +0x18
    uint8_t charges; // +0x1A
    uint8_t castTime; // +0x1B
    uint16_t reuseDelay; // +0x1C
    uint8_t padding1E[0x2]; // +0x1E
    uint32_t reuseInterval; // +0x20
    uint16_t firstVersionId; // +0x24
    uint8_t padding26[0x2]; // +0x26
};

struct GeneralLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t flags; // +0x04
    uint16_t stack; // +0x06
    uint16_t kind; // +0x08
    uint16_t sortKey; // +0x0A
    uint16_t targets; // +0x0C
    uint16_t element; // +0x0E
    uint16_t storage; // +0x10
    uint16_t firstVersionId; // +0x12
    uint8_t padding14[0x1]; // +0x14
    uint8_t learnedKind; // +0x15
    uint16_t learnedId; // +0x16
};

struct ObjectiveLegacyHeader {
    uint32_t itemId; // +0x00
    uint32_t attributes; // +0x04
    uint32_t repeatable; // +0x08
    int32_t requiredCount; // +0x0C
    int32_t sparks; // +0x10
    int32_t experience; // +0x14
    int32_t capacityPoints; // +0x18
};

struct ResourceMenuLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t entryCount; // +0x04
    uint8_t padding6[0x2]; // +0x06
};

struct UsableLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t flags; // +0x04
    uint16_t stack; // +0x06
    uint16_t kind; // +0x08
    uint16_t sortKey; // +0x0A
    uint16_t targets; // +0x0C
    uint16_t castTime; // +0x0E
    uint16_t firstVersionId; // +0x10
    uint8_t padding12[0x1]; // +0x12
    uint8_t learnedKind; // +0x13
    uint16_t learnedId; // +0x14
    uint8_t targetRange; // +0x16
    uint8_t targetMode; // +0x17
};

struct WeaponLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t flags; // +0x04
    uint16_t stack; // +0x06
    uint16_t kind; // +0x08
    uint16_t sortKey; // +0x0A
    uint16_t targets; // +0x0C
    uint16_t level; // +0x0E
    uint16_t slots; // +0x10
    uint16_t races; // +0x12
    uint32_t jobs; // +0x14
    uint16_t damage; // +0x18
    uint16_t delay; // +0x1A
    uint16_t damagePerSecond; // +0x1C
    uint16_t skill; // +0x1E
    uint8_t motion; // +0x20
    uint8_t padding21[3]; // +0x21
    uint8_t charges; // +0x24
    uint8_t castTime; // +0x25
    uint16_t reuseDelay; // +0x26
    uint32_t reuseInterval; // +0x28
    uint16_t firstVersionId; // +0x2C
    uint8_t itemLevel; // +0x2E
    uint8_t descriptionMode; // +0x2F
};

struct PuppetLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t flags; // +0x04
    uint16_t stack; // +0x06
    uint16_t kind; // +0x08
    uint16_t sortKey; // +0x0A
    uint16_t targets; // +0x0C
    uint16_t slots; // +0x0E
    uint32_t elementLoads; // +0x10
    uint16_t level; // +0x14
    uint16_t firstVersionId; // +0x16
};

struct CurrencyLegacyHeader {
    uint32_t itemId; // +0x00
    uint16_t flags; // +0x04
    uint16_t stack; // +0x06
    uint16_t kind; // +0x08
    uint16_t sortKey; // +0x0A
    uint16_t targets; // +0x0C
    uint16_t firstVersionId; // +0x0E
};

struct PackedRowHeader {
    uint16_t fieldCount; // +0x00
    uint16_t padding;    // +0x02
};
struct PackedField {
    uint32_t offset;     // +0x00, relative to PackedRowHeader
    uint32_t type;       // +0x04
};
struct TextPayloadHeader {
    uint16_t kind;       // +0x00
    uint8_t padding[26]; // +0x02
};
struct IntegerPayload {
    uint32_t value;      // +0x00
};

struct IconHeader {
    uint8_t format; // +0x00
    char name[16]; // +0x01
    uint32_t headerSize; // +0x11
    uint32_t width; // +0x15
    uint32_t height; // +0x19
    uint16_t planes; // +0x1D
    uint16_t bitCount; // +0x1F
    uint32_t compression; // +0x21
    uint32_t imageSize; // +0x25
    uint32_t xPixelsPerMeter; // +0x29
    uint32_t yPixelsPerMeter; // +0x2D
    uint32_t colorsUsed; // +0x31
    uint32_t outputFormat; // +0x35
};

struct InstinctEntry {
    uint16_t instinctId; // +0x00
    uint16_t level;      // +0x02
};
struct MenuEntry {
    uint16_t selectionKey; // +0x00
    uint16_t rowWord;      // +0x02
    uint32_t conditions[4];// +0x04
};
struct MapEntry {
    uint16_t id;                // +0x00
    uint16_t kind;              // +0x02
    uint16_t zone;              // +0x04
    uint8_t cell;               // +0x06
    uint8_t availabilityIndex;  // +0x07
    int32_t worldX;            // +0x08
    int32_t worldZ;            // +0x0C
    int32_t tail;               // +0x10, marker height, 1/1000 world unit; smaller is higher
};
struct SpeciesAbility {
    uint16_t abilityId; // +0x00
    uint8_t learnLevel;      // +0x02
    uint8_t modeMask;   // +0x03
};
struct IconLength {
    uint32_t bytes; // record +0x280
};
struct RecordEnd {
    uint8_t marker; // record +stride-1
};

#pragma pack(pop)
```

| Record kind | Bytes after its fixed header |
|---|---|
| General | Packed row at +0x1C; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| Usable | Packed row at +0x1C; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| Weapon | Packed row at +0x3C; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| Armor | Packed row at +0x30; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| Puppet | Packed row at +0x1C; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| Currency | Packed row at +0x14; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| InstinctList | 127 InstinctEntry slots at +0x08; first entryCount slots active; zero-fill from +0x204 to RecordEnd. |
| MapGroup | 32 MapEntry slots at +0x04; zero-fill to RecordEnd. |
| Grid | Packed row at +0x54; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| Species | Packed row at +0x74; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| Instinct | Packed row at +0x2C; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| Objective | Packed row at +0x20; zero-fill to RecordEnd. |
| ResourceMenu | 28 MenuEntry slots at +0x08; Packed row at +0x238; zero-fill to RecordEnd. |
| GuideEntry | Packed row at +0x8; zero-fill to RecordEnd. |
| GuideList | Packed row at +0x108; zero-fill to RecordEnd. |
| GridLegacy | Packed row at +0x54; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| ArmorLegacy | Packed row at +0x28; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| SpeciesLegacy | Packed row at +0x70; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| InstinctLegacy | Packed row at +0x28; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| GeneralLegacy | Packed row at +0x18; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| ObjectiveLegacy | Packed row at +0x1C; zero-fill to RecordEnd. |
| ResourceMenuLegacy | 28 MenuEntry slots at +0x08; Packed row at +0x238; zero-fill to RecordEnd. |
| UsableLegacy | Packed row at +0x18; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| WeaponLegacy | Packed row at +0x30; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| PuppetLegacy | Packed row at +0x18; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |
| CurrencyLegacy | Packed row at +0x10; zero-fill to +0x280, IconLength, icon bytes, zero-fill, RecordEnd. |

A packed row contains PackedRowHeader, fieldCount PackedField entries, then the payloads addressed by those entries.
A text payload contains TextPayloadHeader and a NUL-terminated byte string. Integer payloads occupy four bytes.
Currency files hold one record for item 65535, then fifteen entirely zero records. Those empty records have no end marker.

## What the numbers mean

Counts cover 64 file IDs at 60 distinct paths. Shared paths count once. Entirely zero currency slots are left out. Blank named records are included.
Counts are records unless a table says entries. Older-format copies have a column only when their counts differ. A missing column has the same counts as its current-format partner.
Zero means no records. A value defined by the client with zero records is **not used in the files**.
Augmentation means extra properties added to one copy of an item.

For bit flags, each number is the sum of the masks of the bits that are on. Bit numbers start at zero.

### flags bits

Counts are records with the bit set.

| Bit | Mask | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Instinct | GridLegacy | ArmorLegacy | GeneralLegacy | UsableLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | `0x1` | Lets augmented items be sent to your own account when bit 4 is also set | 0 | 0 | 316 | 752 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | `0x2` | Stored flag bit 1; the client never tests it. Set and clear counts are listed here. | 2,800 | 3,192 | 1,844 | 22 | 0 | 0 | 478 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | `0x4` | Stored flag bit 2; the client never tests it. Set and clear counts are listed here. | 7,514 | 3,648 | 5,112 | 9,592 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | `0x8` | May be used inside the Mog House | 0 | 3,578 | 102 | 440 | 0 | 0 | 0 | 0 | 0 | 248 | 0 | 1,972 | 48 |
| 4 | `0x10` | Can use delivery to another character on the same account | 2,266 | 618 | 2,240 | 5,908 | 0 | 0 | 0 | 0 | 0 | 8,484 | 1,950 | 342 | 1,552 |
| 5 | `0x20` | Stored flag bit 5; the client never tests it. Set and clear counts are listed here. | 480 | 474 | 2,952 | 5,026 | 0 | 0 | 0 | 0 | 0 | 4,134 | 410 | 450 | 2,440 |
| 6 | `0x40` | Cannot be sold at the auction house | 7,870 | 4,618 | 8,298 | 15,582 | 0 | 0 | 1,832 | 0 | 1,346 | 11,548 | 7,068 | 830 | 5,884 |
| 7 | `0x80` | Stored flag bit 7; the client never tests it. Set and clear counts are listed here. | 0 | 1,110 | 0 | 0 | 0 | 0 | 1,152 | 0 | 1,152 | 0 | 0 | 1,056 | 0 |
| 8 | `0x100` | Stored flag bit 8; the client never tests it. Set and clear counts are listed here. | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 0 | 0 |
| 9 | `0x200` | Stored flag bit 9; the client never tests it. Set and clear counts are listed here. | 0 | 4,958 | 0 | 0 | 0 | 0 | 1,152 | 0 | 1,152 | 0 | 0 | 8,148 | 0 |
| 10 | `0x400` | Usable from the item menu, except weapon and armor kinds | 142 | 4,936 | 322 | 812 | 0 | 0 | 1,152 | 0 | 1,152 | 630 | 142 | 8,150 | 246 |
| 11 | `0x800` | Suppresses the account-delivery marker on augmented items unless bit 0 is set | 0 | 0 | 12,288 | 23,552 | 0 | 0 | 0 | 2,048 | 0 | 18,432 | 0 | 0 | 9,216 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 8,390 | 4,374 | 8,258 | 15,234 | 0 | 0 | 1,832 | 2,048 | 1,346 | 11,360 | 7,514 | 740 | 5,870 |
| 13 | `0x2000` | Cannot be sent by normal delivery | 7,834 | 4,560 | 8,292 | 15,568 | 0 | 0 | 1,832 | 0 | 1,346 | 11,536 | 7,032 | 788 | 5,878 |
| 14 | `0x4000` | Ex: cannot trade to another player or sell in a bazaar; shows the Ex mark and asks for confirmation before dropping | 7,314 | 4,350 | 8,238 | 15,526 | 0 | 0 | 1,830 | 0 | 1,344 | 11,494 | 6,518 | 596 | 5,832 |
| 15 | `0x8000` | Rare: cannot obtain another copy while one is held; shows the Rare mark and asks for confirmation before dropping | 6,134 | 4,460 | 8,160 | 15,562 | 0 | 0 | 1,830 | 0 | 1,344 | 12,166 | 6,200 | 1,152 | 6,018 |
| 16–31 | `0xFFFF0000` | Stored flag; the client never tests it. It is always clear in these files. | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Same counts: `InstinctLegacy` = `Instinct`, `PuppetLegacy` = `Puppet`, `CurrencyLegacy` = `Currency`.

Example: Timepiece stores `0xF040` = `0x40 + 0x1000 + 0x2000 + 0x4000 + 0x8000`: it is Rare and Ex, cannot use normal delivery, and cannot be sold to NPC shops or at the auction house.

### targets bits

Counts are records with the bit set. Zero permits no target category. Party targeting also includes alliance targeting during Ballista.

| Bit | Mask | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Instinct | ArmorLegacy | GeneralLegacy | UsableLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | `0x1` | Yourself | 0 | 8,116 | 270 | 814 | 0 | 0 | 1,280 | 0 | 632 | 0 | 8,114 | 202 |
| 1 | `0x2` | Pet or charmed creature | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | `0x4` | Party member; also eligible friendly targets | 0 | 4 | 22 | 4 | 0 | 0 | 0 | 0 | 6 | 0 | 4 | 22 |
| 3 | `0x8` | Alliance member | 0 | 4 | 10 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 10 |
| 4 | `0x10` | Player character; also eligible friendly targets | 0 | 4 | 10 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 10 |
| 5 | `0x20` | Enemy or hostile creature | 194 | 70 | 42 | 14 | 0 | 0 | 0 | 0 | 10 | 190 | 70 | 34 |
| 6 | `0x40` | Non-player object or NPC | 194 | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 190 | 12 | 0 |
| 7 | `0x80` | Non-player object or NPC, excluding fellows and Trusts | 0 | 0 | 4 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 |
| 8–15 | `0xFF00` | Never set in these files; the client ignores it when choosing targets | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Same counts: `GridLegacy` = `Grid`, `InstinctLegacy` = `Instinct`, `PuppetLegacy` = `Puppet`, `CurrencyLegacy` = `Currency`.

Example: `0x60` = `0x20 + 0x40`: enemy or NPC/object.

Stored combinations below use bit numbers joined by `+`; `none` means zero. The number after `→` is the record count.

`General`: none → 13,118; `5+6` → 194.

`Usable`: none → 6; `0` → 8,112; `0+2+3+4` → 4; `5` → 58; `5+6` → 12.

`Weapon`: none → 12,988; `0` → 260; `2` → 12; `0+2+3+4` → 6; `5` → 42; `0+2+3+4+7` → 4.

`Armor`: none → 22,724; `0` → 810; `0+2` → 2; `5` → 14; `0+2+3+4+7` → 2.

`Puppet`: none → 1,024.

`Currency`: none → 2.

`Grid`: none → 768; `0` → 1,280.

`Instinct`: none → 2,048.

`ArmorLegacy`: none → 17,786; `0` → 630; `2` → 4; `0+2` → 2; `5` → 10.

`GeneralLegacy`: none → 11,074; `5+6` → 190.

`UsableLegacy`: none → 8; `0` → 8,110; `0+2+3+4` → 4; `5` → 58; `5+6` → 12.

`WeaponLegacy`: none → 9,992; `0` → 192; `2` → 12; `0+2+3+4` → 6; `5` → 34; `0+2+3+4+7` → 4.

### slots bits

For Puppet records, this field shares the ordinary equipment-slot mask storage. Generic inventory filtering reads that mask. Going by the values, 0 marks blank parts, 1 heads, 2 frames and 3 attachments; these values do not assign automaton attachment slots.

| Bit | Mask | Meaning | Weapon | Armor | Puppet | Instinct | ArmorLegacy | WeaponLegacy | PuppetLegacy |
|---|---|---|---|---|---|---|---|---|---|
| 0 | `0x1` | Main weapon | 10,652 | 0 | 250 | 0 | 0 | 8,198 | 144 |
| 1 | `0x2` | Sub weapon or shield | 6,798 | 664 | 246 | 0 | 426 | 5,158 | 140 |
| 2 | `0x4` | Ranged weapon | 1,324 | 0 | 0 | 0 | 0 | 1,064 | 0 |
| 3 | `0x8` | Ammunition | 1,076 | 0 | 0 | 0 | 0 | 810 | 0 |
| 4 | `0x10` | Head | 0 | 3,066 | 0 | 0 | 2,024 | 0 | 0 |
| 5 | `0x20` | Body | 0 | 6,120 | 0 | 0 | 6,324 | 0 | 0 |
| 6 | `0x40` | Hands | 0 | 2,778 | 0 | 0 | 1,846 | 0 | 0 |
| 7 | `0x80` | Legs | 0 | 2,782 | 0 | 0 | 1,836 | 0 | 0 |
| 8 | `0x100` | Feet | 0 | 2,688 | 0 | 0 | 1,776 | 0 | 0 |
| 9 | `0x200` | Neck | 0 | 1,070 | 0 | 0 | 752 | 0 | 0 |
| 10 | `0x400` | Waist | 0 | 912 | 0 | 0 | 738 | 0 | 0 |
| 11 | `0x800` | Left ear | 0 | 1,282 | 0 | 0 | 972 | 0 | 0 |
| 12 | `0x1000` | Right ear | 0 | 1,282 | 0 | 0 | 972 | 0 | 0 |
| 13 | `0x2000` | Left ring | 0 | 1,314 | 0 | 0 | 1,024 | 0 | 0 |
| 14 | `0x4000` | Right ring | 0 | 1,314 | 0 | 0 | 1,024 | 0 | 0 |
| 15 | `0x8000` | Back | 0 | 876 | 0 | 0 | 714 | 0 | 0 |

Same counts: `InstinctLegacy` = `Instinct`.

Example: `0x3` = `0x1 + 0x2`: main or sub slot.

Stored combinations below use bit numbers joined by `+`; `none` means zero. The number after `→` is the record count.

`Weapon`: `0` → 4,114; `1` → 260; `0+1` → 6,538; `2` → 1,324; `3` → 1,076.

`Armor`: `1` → 664; `4` → 3,066; `5` → 6,120; `6` → 2,778; `7` → 2,782; `8` → 2,688; `9` → 1,070; `10` → 912; `11+12` → 1,282; `13+14` → 1,314; `15` → 876.

`Puppet`: none → 766; `0` → 12; `1` → 8; `0+1` → 238.

`Instinct`: none → 2,048.

`ArmorLegacy`: `1` → 426; `4` → 2,024; `5` → 6,324; `6` → 1,846; `7` → 1,836; `8` → 1,776; `9` → 752; `10` → 738; `11+12` → 972; `13+14` → 1,024; `15` → 714.

`WeaponLegacy`: `0` → 3,208; `1` → 168; `0+1` → 4,990; `2` → 1,064; `3` → 810.

`PuppetLegacy`: none → 872; `0` → 12; `1` → 8; `0+1` → 132.

### races bits

Counts are records with the bit set. `0x1FE` allows all playable races; `0x12A` allows males and `0xD4` allows females. `0x18` is Elvaan and `0x60` is Tarutaru.

| Bit | Mask | Meaning | Weapon | Armor | Instinct | ArmorLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|
| 0 | `0x1` | No playable race assigned; never set in these files | 0 | 0 | 0 | 0 | 0 |
| 1 | `0x2` | Hume male | 10,356 | 22,806 | 2,048 | 17,952 | 8,094 |
| 2 | `0x4` | Hume female | 10,356 | 19,920 | 2,048 | 13,754 | 8,094 |
| 3 | `0x8` | Elvaan male | 10,356 | 22,806 | 2,048 | 17,952 | 8,094 |
| 4 | `0x10` | Elvaan female | 10,356 | 19,920 | 2,048 | 13,754 | 8,094 |
| 5 | `0x20` | Tarutaru male | 10,356 | 22,806 | 2,048 | 17,952 | 8,094 |
| 6 | `0x40` | Tarutaru female | 10,356 | 19,920 | 2,048 | 13,754 | 8,094 |
| 7 | `0x80` | Mithra | 10,356 | 19,920 | 2,048 | 13,754 | 8,094 |
| 8 | `0x100` | Galka | 10,356 | 22,806 | 2,048 | 17,952 | 8,094 |
| 9–15 | `0xFE00` | No playable race assigned; never set in these files | 0 | 0 | 0 | 0 | 0 |

Same counts: `InstinctLegacy` = `Instinct`.

Example: `0x6` = `0x2 + 0x4`: Hume male or Hume female.

Stored combinations below use bit numbers joined by `+`; `none` means zero. The number after `→` is the record count.

`Weapon`: none → 2,944; `1` → 2; `2` → 2; `3` → 2; `4` → 2; `5+6` → 2; `7` → 2; `8` → 2; `1+2+3+4+5+6+7+8` → 10,354.

`Armor`: none → 156; `1` → 52; `2` → 52; `1+2` → 16; `3` → 52; `4` → 52; `3+4` → 16; `5` → 28; `6` → 28; `5+6` → 40; `7` → 68; `2+4+6+7` → 186; `8` → 68; `1+3+5+8` → 3,072; `1+2+3+4+5+6+7+8` → 19,666.

`Instinct`: `1+2+3+4+5+6+7+8` → 2,048.

`ArmorLegacy`: `1` → 44; `2` → 44; `1+2` → 16; `3` → 44; `4` → 44; `3+4` → 16; `5` → 28; `6` → 28; `5+6` → 32; `7` → 60; `2+4+6+7` → 124; `8` → 60; `1+3+5+8` → 4,322; `1+2+3+4+5+6+7+8` → 13,570.

`WeaponLegacy`: none → 2,134; `1` → 2; `2` → 2; `3` → 2; `4` → 2; `5+6` → 2; `7` → 2; `8` → 2; `1+2+3+4+5+6+7+8` → 8,092.

### jobs bits

Counts are records with the bit set. `0x7FFFFE` allows all 22 playable jobs. Zero allows no job and hides the level/job line.

| Bit | Mask | Meaning | Weapon | Armor | Instinct | ArmorLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|
| 0 | `0x1` | No playable job assigned | 0 | 0 | 0 | 0 | 0 |
| 1 | `0x2` | Warrior | 4,444 | 12,026 | 0 | 11,088 | 3,478 |
| 2 | `0x4` | Monk | 2,070 | 11,542 | 0 | 10,844 | 1,486 |
| 3 | `0x8` | White Mage | 2,248 | 11,144 | 0 | 10,536 | 1,638 |
| 4 | `0x10` | Black Mage | 2,350 | 10,702 | 0 | 10,120 | 1,684 |
| 5 | `0x20` | Red Mage | 2,866 | 12,798 | 0 | 11,950 | 2,132 |
| 6 | `0x40` | Thief | 2,792 | 11,712 | 0 | 11,066 | 2,134 |
| 7 | `0x80` | Paladin | 3,210 | 12,628 | 0 | 11,758 | 2,480 |
| 8 | `0x100` | Dark Knight | 3,920 | 12,260 | 0 | 11,450 | 3,036 |
| 9 | `0x200` | Beastmaster | 2,804 | 12,028 | 0 | 11,268 | 2,050 |
| 10 | `0x400` | Bard | 2,608 | 12,150 | 0 | 11,446 | 1,944 |
| 11 | `0x800` | Ranger | 3,136 | 11,538 | 0 | 10,836 | 2,386 |
| 12 | `0x1000` | Samurai | 2,472 | 11,654 | 0 | 10,944 | 1,836 |
| 13 | `0x2000` | Ninja | 2,858 | 11,384 | 0 | 10,642 | 2,168 |
| 14 | `0x4000` | Dragoon | 2,384 | 11,370 | 0 | 10,672 | 1,768 |
| 15 | `0x8000` | Summoner | 2,248 | 11,086 | 0 | 10,422 | 1,598 |
| 16 | `0x10000` | Blue Mage | 1,890 | 12,462 | 0 | 11,686 | 1,324 |
| 17 | `0x20000` | Corsair | 2,032 | 11,362 | 0 | 10,746 | 1,452 |
| 18 | `0x40000` | Puppetmaster | 1,894 | 10,952 | 0 | 10,328 | 1,334 |
| 19 | `0x80000` | Dancer | 1,956 | 11,408 | 0 | 10,778 | 1,398 |
| 20 | `0x100000` | Scholar | 2,198 | 10,630 | 0 | 10,004 | 1,566 |
| 21 | `0x200000` | Geomancer | 2,246 | 7,850 | 0 | 5,962 | 1,630 |
| 22 | `0x400000` | Rune Fencer | 2,382 | 9,238 | 0 | 7,202 | 1,692 |
| 23 | `0x800000` | Unnamed job label slot 23; never set in these files | 0 | 0 | 0 | 0 | 0 |
| 24–31 | `0xFF000000` | No playable job assigned; never set in these files | 0 | 0 | 0 | 0 | 0 |

Same counts: `InstinctLegacy` = `Instinct`.

Example: `0x42` = `0x2 + 0x40`: Warrior or Thief.

Stored combinations below use bit numbers joined by `+`; `none` means zero. The number after `→` is the record count.

`Weapon`: none → 2,944; `1+2+3+4+5+6+7+8+9+10+11+12+13+14+15+16+17+18+19+20+21+22` → 1,132.

`Armor`: none → 160; `1+2+3+4+5+6+7+8+9+10+11+12+13+14+15+16+17+18+19+20+21+22` → 5,176.

`Instinct`: none → 2,048.

`ArmorLegacy`: `1+2+3+4+5+6+7+8+9+10+11+12+13+14+15+16+17+18+19+20+21+22` → 3,894.

`WeaponLegacy`: none → 2,134; `1+2+3+4+5+6+7+8+9+10+11+12+13+14+15+16+17+18+19+20+21+22` → 720.

### kind

Kinds choose item-specific details and menu actions. Other values have no kind-specific detail or signature behavior.

| Value | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Instinct | GridLegacy | ArmorLegacy | GeneralLegacy | UsableLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Going by the values, no ordinary item kind; also used for automaton parts | 0 | 0 | 1,828 | 0 | 1,024 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1,108 |
| 1 | Going by the values, general goods | 11,676 | 3,616 | 1,024 | 0 | 0 | 0 | 658 | 0 | 704 | 0 | 10,038 | 4,218 | 1,024 |
| 2 | Going by the values, quest and trade-in goods | 256 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 202 | 2 | 0 |
| 3 | Fish with length and weight | 0 | 176 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 156 | 0 |
| 4 | Weapon | 0 | 0 | 10,460 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8,108 |
| 5 | Armor or shield | 0 | 0 | 0 | 23,552 | 0 | 0 | 0 | 0 | 0 | 18,432 | 0 | 0 | 0 |
| 6 | Linkshell, pearlsack or linkpearl | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 7 | Going by the values, consumable, scroll, key or tool | 144 | 4,332 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 138 | 3,768 | 0 |
| 8 | Synthesis crystal | 0 | 48 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 32 | 0 |
| 9 | Gil | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 10 | Mog House furnishing | 964 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 768 | 0 | 0 |
| 11 | Gardening seed | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16 | 0 | 0 |
| 12 | Flowerpot | 20 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 0 | 0 |
| 13 | Unassigned item-kind value in these files; no record uses it. | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 14 | Mannequin | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16 | 0 | 0 |
| 15 | Battlefield or Ballista book | 4 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 16 | 0 |
| 16 | Going by the values, chocobo raising or registration item | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 22 | 0 | 0 |
| 17 | Chocobo racing ticket or certificate | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 18 | Soul plate | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 19 | Soul reflector | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 20 | Assault log | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10 | 0 | 0 |
| 21 | Mog Bonanza ticket | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 22 | Maze Tabula M | 0 | 0 | 0 | 0 | 0 | 0 | 64 | 0 | 64 | 0 | 0 | 0 | 0 |
| 23 | Maze Tabula R with remaining uses | 0 | 0 | 0 | 0 | 0 | 0 | 64 | 0 | 64 | 0 | 0 | 0 | 0 |
| 24 | Going by the values, maze voucher | 0 | 0 | 0 | 0 | 0 | 0 | 128 | 0 | 128 | 0 | 0 | 0 | 0 |
| 25 | Going by the values, maze rune | 0 | 0 | 0 | 0 | 0 | 0 | 1,024 | 0 | 1,024 | 0 | 0 | 0 | 0 |
| 26 | Evolith | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 27 | Going by the values, porter Moogle storage slip | 0 | 0 | 0 | 0 | 0 | 0 | 72 | 0 | 64 | 0 | 0 | 0 | 0 |
| 28 | Going by the values, legion pass | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 29 | Going by the values, grimoire | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10 | 0 | 0 |
| 30 | Going by the values, monstrosity instinct | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2,048 | 0 | 0 | 0 | 0 | 0 |
| 31 | Crafting set | 144 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 32 | Going by the values, celestite | 0 | 0 | 0 | 0 | 0 | 0 | 38 | 0 | 0 | 0 | 0 | 0 | 0 |

Same counts: `InstinctLegacy` = `Instinct`, `PuppetLegacy` = `Puppet`, `CurrencyLegacy` = `Currency`.

### element

Values 0–7 select an element glyph. Every other value draws no glyph.

| Value | Meaning | General | GeneralLegacy |
|---|---|---|---|
| 0 | Fire | 130 | 112 |
| 1 | Ice | 88 | 84 |
| 2 | Wind | 116 | 82 |
| 3 | Earth | 188 | 148 |
| 4 | Lightning | 82 | 74 |
| 5 | Water | 110 | 80 |
| 6 | Light | 156 | 112 |
| 7 | Darkness | 126 | 104 |
| 65535 | No element glyph | 12,316 | 10,468 |
| 8–65534 | No element glyph | 0 | 0 |

### skill

These are weapon-family labels. Only 1, 4, 6, 7, 8, 10 and 12 prevent a sub-hand weapon. Unlisted values have no family label.

| Value | Meaning | Weapon | WeaponLegacy |
|---|---|---|---|
| 1 | Hand-to-Hand; prevents a sub-hand weapon | 2,524 | 1,668 |
| 2 | Dagger; does not prevent a sub-hand weapon | 872 | 702 |
| 3 | Sword; allows a sub-hand weapon | 2,032 | 1,806 |
| 4 | Great Sword; prevents a sub-hand weapon | 520 | 388 |
| 5 | Axe; does not prevent a sub-hand weapon | 510 | 386 |
| 6 | Great Axe; prevents a sub-hand weapon | 486 | 368 |
| 7 | Scythe; prevents a sub-hand weapon | 486 | 370 |
| 8 | Polearm; prevents a sub-hand weapon | 586 | 466 |
| 9 | Katana; does not prevent a sub-hand weapon | 494 | 388 |
| 10 | Great Katana; prevents a sub-hand weapon | 466 | 356 |
| 11 | Club; does not prevent a sub-hand weapon | 802 | 600 |
| 12 | Staff; prevents a sub-hand weapon | 872 | 698 |
| 25 | Archery; does not prevent a sub-hand weapon | 532 | 410 |
| 26 | Marksmanship; does not prevent a sub-hand weapon | 698 | 566 |
| 27 | Throwing; does not prevent a sub-hand weapon | 196 | 152 |
| 41 | String instruments; does not prevent a sub-hand weapon | 68 | 60 |
| 42 | Wind instruments; does not prevent a sub-hand weapon | 138 | 116 |
| 45 | Handbell; does not prevent a sub-hand weapon | 10 | 10 |
| 48 | Fishing Tackle; does not prevent a sub-hand weapon; hides level/job text | 118 | 112 |
| 0 | No weapon-family label | 898 | 614 |
| 255 | No weapon-family label; hides level/job text | 4 | 4 |
| Other values | No weapon-family label; does not prevent a sub-hand weapon | 0 | 0 |

### actionType

This chooses the target and the actors highlighted around it. The highlighting rules define 0–17. Bit 7 (`0x80`) is ignored by those rules but still affects target selection because the selection rules see the whole byte. Indices 18–127 have no identified meaning.

| Value | Meaning | Usable | Weapon | Armor |
|---|---|---|---|---|
| 0 | Current target; living allies in its party or living enemies, according to target relationship | 0 | 0 | 2,898 |
| 1 | Yourself; living members of your party | 7,984 | 13,254 | 20,616 |
| 2 | Yourself by default; living members of your party | 146 | 2 | 16 |
| 3 | Yourself by default; living members of your party | 0 | 0 | 0 |
| 4 | Yourself by default; living enemies | 0 | 0 | 0 |
| 5 | Yourself by default; living enemies | 0 | 0 | 0 |
| 6 | Current target; living members of its party | 0 | 18 | 6 |
| 7 | Current target preferred; living members of its party | 0 | 0 | 0 |
| 8 | Current target preferred; living members of its party | 0 | 0 | 0 |
| 9 | Yourself; living members of your party | 0 | 0 | 0 |
| 10 | Current target; living members of your party/alliance membership group | 4 | 0 | 0 |
| 11 | Current target; living members of its party | 0 | 0 | 0 |
| 12 | Current target; no actors highlighted | 0 | 0 | 0 |
| 13 | Current target; living enemies | 56 | 34 | 10 |
| 14 | Current target; living enemies (shared resolver also supports a pet target) | 2 | 0 | 4 |
| 15 | Yourself by default; party members including fallen members | 0 | 4 | 2 |
| 16 | Current target; no actors highlighted | 0 | 0 | 0 |
| 17 | Current target; no actors highlighted | 0 | 0 | 0 |
| 18–127 | Outside the 18-entry target-display table. These values index past the table rather than selecting a defined rule. No installed item requests them. | 0 | 0 | 0 |
| 128–255 | High-bit variants; see the bit 7 rule above | 0 | 0 | 0 |

### targetMode

| Value | Meaning | Usable | Weapon | Armor | UsableLegacy |
|---|---|---|---|---|---|
| 0 | Single-target display; no area highlighting | 8,044 | 13,310 | 23,532 | 8,192 |
| 1 | Highlight eligible actors around the target chosen by actionType | 148 | 2 | 20 | 0 |
| 2 | Use selected target, then show the single-target display | 0 | 0 | 0 | 0 |
| 3 | Highlight eligible actors around the target chosen by actionType | 0 | 0 | 0 | 0 |
| 4–255 | No target-area display mode | 0 | 0 | 0 | 0 |

### targetRange

This is the radius shown around a target, in world units. It does not set item-use distance. Item requests use no radius adjustment. The table holds 255 at index 15, but the final radius is limited to 40. Indices 16–255 become zero.

| Value | Meaning | Usable | Weapon | Armor | UsableLegacy |
|---|---|---|---|---|---|
| 0 | 0 world-unit displayed radius | 8,044 | 13,310 | 23,532 | 8,192 |
| 1 | 1 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 2 | 3 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 3 | 4 world-unit displayed radius | 0 | 0 | 2 | 0 |
| 4 | 5 world-unit displayed radius | 128 | 0 | 0 | 0 |
| 5 | 6 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 6 | 7 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 7 | 8 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 8 | 10 world-unit displayed radius | 20 | 2 | 16 | 0 |
| 9 | 12 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 10 | 14 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 11 | 16 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 12 | 20 world-unit displayed radius | 0 | 0 | 2 | 0 |
| 13 | 25 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 14 | 30 world-unit displayed radius | 0 | 0 | 0 | 0 |
| 15 | 40 world-unit displayed radius (table value 255, clamped to 40) | 0 | 0 | 0 | 0 |
| 16–255 | Zero displayed radius | 0 | 0 | 0 | 0 |

### itemMode

An equipped item can change the target-area preview for these spells or abilities. Song scaling is limited to twice the base radius; the final radius is at most 40 world units.

| Value | Meaning | Weapon | Armor |
|---|---|---|---|
| 0 | No equipment change to target-area preview | 13,220 | 23,550 |
| 1 | Show a 10-unit area for Erase and matching White Magic status-removal spells. Going by the values, used by Yagrush. | 20 | 0 |
| 2 | Show a 10-unit area for Liement while this item is equipped. Going by the values, used by Epeolatry. | 4 | 0 |
| 3 | Show a 16-unit area for matching Corsair roll abilities. Going by the values, used by Luzaf's Ring. | 0 | 2 |
| 4 | Scale song-area preview with String Instrument skill, up to twice its base radius | 66 | 0 |
| 5 | Show a 10-unit area for Utsusemi: Ichi, Ni and San. Going by the values, used by Yagyu Darkblade. | 2 | 0 |
| 6–255 | No equipment change to target-area preview | 0 | 0 |

### motion

The number is an animation offset added to base 224, 264 or 72, depending on the animation class. Value 255 still acts as an offset for classes 0x7D/0x7E. Weapon-family examples below come from the stored values. With no item record, class 0x7A uses offset 0 and classes 0x7D/0x7E use offset 6.

| Value | Meaning | Weapon | WeaponLegacy |
|---|---|---|---|
| 0 | Going by the values, motion offset 0; used by swords, daggers, clubs and several ranged/instrument items. Examples: Weapon: Rusty Dagger, Bronze Dagger. Families seen in the files: Sword, Dagger, Club, Great Sword, Great Katana, Archery, String instruments, Wind instruments.  | 3,202 | 2,506 |
| 1 | Going by the values, motion offset 1; used by axes and some clubs/marksmanship items. Examples: Weapon: Bronze Axe, Brass Axe. Families seen in the files: Marksmanship, Axe, Club.  | 1,358 | 1,060 |
| 2 | Going by the values, motion offset 2; used by katanas and throwing items. Examples: Weapon: Kunai, Kageboshi. Families seen in the files: Katana, Throwing.  | 682 | 536 |
| 3 | Going by the values, motion offset 3; used by hand-to-hand items. Examples: Weapon: Cesti, Lizard Cesti. Families seen in the files: Hand-to-Hand, No weapon skill.  | 692 | 562 |
| 4 | Going by the values, motion offset 4; used by great swords. Examples: Weapon: Claymore, Mythril Claymore. Families seen in the files: Great Sword.  | 512 | 386 |
| 5 | Going by the values, motion offset 5; used by great axes, scythes, polearms and staves. Examples: Weapon: Butterfly Axe, Great Axe. Families seen in the files: Staff, Polearm, Great Axe, Scythe.  | 2,406 | 1,902 |
| 255 | No motion for item-driven class 0x7A. Examples: Weapon: Slice of Bluetail, Peeled Crayfish. | 4,460 | 3,288 |
| 6–254 | Animation offset from the base for this animation class | 0 | 0 |

### descriptionMode

This byte changes Japanese descriptions only. Other-language description layouts do not read it.

| Value | Meaning | Weapon | Armor | ArmorLegacy | WeaponLegacy |
|---|---|---|---|---|---|
| 0 | With Japanese text, keep augmentation text with the main description | 12,662 | 22,760 | 18,432 | 10,240 |
| 1 | With Japanese text, put augmentation text on a separate description page | 650 | 792 | 0 | 0 |
| 2–255 | Same Japanese-text layout as 0 | 0 | 0 | 0 | 0 |

### shieldSize

The client passes this word with augmentation data. The shield classes below come from the stored values. Aegis and Ochain name special shield classes.

| Value | Meaning | Armor | ArmorLegacy |
|---|---|---|---|
| 0 | Going by the values, no shield class | 22,894 | 18,006 |
| 1 | Going by the values, buckler shield class | 176 | 130 |
| 2 | Going by the values, round shield class | 178 | 124 |
| 3 | Going by the values, kite shield class | 214 | 126 |
| 4 | Going by the values, tower shield class | 58 | 24 |
| 5 | Going by the values, Aegis shield class | 16 | 14 |
| 6 | Going by the values, Ochain shield class | 16 | 8 |

### superior

A character needs at least this Superior rank. A nonzero value is shown as Su followed by the number.

| Value | Meaning | Weapon | Armor |
|---|---|---|---|
| 0 | No Superior requirement. Examples: Weapon: Cesti, Lizard Cesti; Armor: Hexed Haubert, Hexed Domaru. | 12,722 | 22,960 |
| 1 | Requires Superior rank 1. Examples: Weapon: Divine Arrow, Divine Bolt; Armor: Gefechtschaller, Wildheitschaller. | 70 | 60 |
| 2 | Requires Superior rank 2. Examples: Weapon: Blurred Claws, Blurred Claws +1; Armor: Rav. Breastplate, Rav. Breastplate +1. | 160 | 16 |
| 3 | Requires Superior rank 3. Examples: Weapon: Raetic Arrow, Raetic Baghnakhs; Armor: Oshosi Mask, Oshosi Mask +1. | 46 | 204 |
| 4 | Requires Superior rank 4. Examples: Weapon: Skia Grip, Arctus Grip; Armor: Hope Masque, Perfection Masque. | 208 | 208 |
| 5 | Requires Superior rank 5. Examples: Weapon: Telognophos Grip, Telopanos Grip; Armor: Revelation Masque, Revelation Plate.. | 106 | 104 |
| 6–255 | Required Superior rank; same numerical comparison | 0 | 0 |

### itemLevel

Zero hides the item-level label. Every nonzero byte is printed as its item level. There is no special high-value rule.

| Value | Meaning | Weapon | Armor | ArmorLegacy | WeaponLegacy |
|---|---|---|---|---|---|
| 0 | No item-level label. Examples: Weapon: Cesti, Lizard Cesti; Armor: Hexed Haubert, Hexed Domaru. | 10,700 | 17,976 | 16,990 | 9,296 |
| 100 | Display item level 100. Examples: Weapon: Vineslash Cesti, Akua Sainti; Armor: Orvail Corona, Thurandaut Chapeau. | 74 | 38 | 38 | 74 |
| 101 | Display item level 101. Examples: Weapon: Akua Sainti +1, Nitric Baselard; Armor: Pak Corselet +1, Matamata Shield +1. | 36 | 6 | 6 | 36 |
| 103 | Display item level 103. Examples: Weapon: Mantid Arrow, Damascus Bolt. | 6 | 0 | 0 | 6 |
| 105 | Display item level 105. Examples: Weapon: Ninzas, Leisilonu; Armor: Tema. Headband, Temachtiani Shirt. | 34 | 10 | 10 | 34 |
| 106 | Display item level 106. Examples: Weapon: Forefront Cesti, Tlalpoloani; Armor: Gorney Morion, Shneddick Chapeau. | 50 | 44 | 44 | 50 |
| 107 | Display item level 107. Examples: Weapon: Voay Sword, Voay Staff; Armor: Enedron Glasses, Aiwon Gauntlets. | 12 | 8 | 8 | 10 |
| 108 | Display item level 108. Examples: Weapon: Voay Sword +1, Voay Staff +1. | 6 | 0 | 0 | 4 |
| 109 | Display item level 109. Examples: Weapon: Pinion Cesti, Gnafron's Adargas; Armor: Agoge Mask, Hes. Crown. | 100 | 708 | 488 | 100 |
| 110 | Display item level 110. Examples: Armor: Mikinaak Helm, Manibozho Beret. | 0 | 30 | 30 | 0 |
| 113 | Display item level 113. Examples: Weapon: Ninzas +1, Rigor Baghnakhs; Armor: Cizin Helm, Otronif Mask. | 76 | 54 | 54 | 76 |
| 114 | Display item level 114. Examples: Armor: Aetosaur Helm, Shabti Armet. | 0 | 30 | 30 | 0 |
| 115 | Display item level 115. Examples: Weapon: Maochinoli, Atoyac; Armor: Quiahuiz Helm, Kaabnax Hat. | 48 | 54 | 54 | 40 |
| 117 | Display item level 117. Examples: Weapon: Bhakazi Sainti, Em. Baghnakhs; Armor: Outrider Mask, Espial Cap. | 86 | 34 | 66 | 106 |
| 118 | Display item level 118. Examples: Weapon: Bhakazi Sainti +1, Nanti Knife +1; Armor: Fugacity Beret +1, Pixie Hairpin +1. | 36 | 52 | 2 | 32 |
| 119 | Display item level 119. Examples: Weapon: Crepuscular Scythe, Molybdosis; Armor: Pummeler's Mask +2, Anch. Crown +2. | 2,048 | 4,508 | 612 | 376 |
| Other nonzero bytes | Display the stored item level | 0 | 0 | 0 | 0 |

### learnedKind

The check shows whether the character has learned a spell or command, or owns an automaton attachment.

| Value | Meaning | General | Usable | GeneralLegacy | UsableLegacy |
|---|---|---|---|---|---|
| 0 | No learned-resource check | 13,078 | 7,100 | 11,136 | 7,168 |
| 1 | Spell scroll: show learned or learnable status | 0 | 1,030 | 0 | 966 |
| 2 | Command ability: show learned status | 0 | 62 | 0 | 58 |
| 3 | Automaton attachment: show owned status | 234 | 0 | 128 | 0 |
| 4–255 | No learned-resource check | 0 | 0 | 0 | 0 |

### Species families

This `kind` is a monster family, separate from ordinary item kinds. Families still have names when their species records have blank names.

| Value | Meaning | Species |
|---|---|---|
| 0 | Going by the values, none | 304 |
| 1 | Aquans | 40 |
| 2 | Amorphs | 46 |
| 3 | Arcana | 82 |
| 4 | Archaia | 8 |
| 5 | Undead | 40 |
| 6 | Vermin | 82 |
| 7 | Vorageans | 8 |
| 8 | Elementals | 36 |
| 9 | Empty | 12 |
| 10 | Demons | 42 |
| 11 | Dragons | 36 |
| 12 | Birds | 44 |
| 13 | Beasts | 58 |
| 14 | Plantoids | 62 |
| 15 | Lizards | 38 |
| 16 | Luminians | 14 |
| 17 | Luminions | 4 |
| 18 | Beastmen | 56 |
| 19 | Other | 12 |

Same counts: `SpeciesLegacy` = `Species`.

### Species copiedWords[0]

Stored species metadata; the client never reads it after copying the item history. Values are 0, 1 and 2.

| Value | Meaning | Species |
|---|---|---|
| 0 | Stored species metadata; the client never reads it after copying the item history. Values are 0, 1 and 2. | 1,014 |
| 1 | Stored species metadata; the client never reads it after copying the item history. Values are 0, 1 and 2. | 4 |
| 2 | Stored species metadata; the client never reads it after copying the item history. Values are 0, 1 and 2. | 6 |

Same counts: `SpeciesLegacy` = `Species`.

### Species copiedWords[1]

Stored species metadata; the client never reads it after copying the item history. Values are 0, 1 and 2.

| Value | Meaning | Species |
|---|---|---|
| 0 | Going by the values, small body size (Rabbit) | 836 |
| 1 | Going by the values, medium body size (Tiger) | 102 |
| 2 | Going by the values, large body size (Behemoth) | 86 |

Same counts: `SpeciesLegacy` = `Species`.

### Condition kinds

Counts are condition entries, including unused rows. All four conditions of a menu row must pass. The high byte holds the kind; the low 24 bits hold its values.

| Value | Meaning | ResourceMenu | ResourceMenuLegacy |
|---|---|---|---|
| 0 | No requirement | 225,160 | 228,346 |
| 1 | Required quest/completion flag | 2,478 | 394 |
| 2 | All jobs in mask must be unlocked | 0 | 0 |
| 3 | Named job must reach required level | 0 | 0 |
| 4 | Must have visited the zone | 704 | 636 |
| 5 | Named skill must reach required value | 0 | 0 |
| 6 | Indexed Records of Eminence status must match | 572 | 0 |
| 7 | Must belong to the specified Unity faction | 462 | 0 |
| 8 | At least one job level must be at most the nonzero threshold | 0 | 0 |
| 9–255 | Requirement fails; row is filtered out | 0 | 0 |

### Map marker kinds

Counts are map-marker entries. Kinds 0, 1, 2, 3, 9 and 10 use a visited/unlocked bit. Other kinds display as available.

| Value | Meaning | MapGroup |
|---|---|---|
| 0 | Home Point | 185 |
| 1 | Telepoint | 9 |
| 2 | Survival Guide | 98 |
| 3 | Waypoint | 51 |
| 4 | Beginner | 20 |
| 5 | Zone change | 156 |
| 6 | Atmos | 18 |
| 7 | Up | 29 |
| 8 | Down | 24 |
| 9 | Atmos (S) | 18 |
| 10 | Eschan Portal | 23 |
| 11 | Ethereal Ingress | 9 |
| 12–65535 | Uses Home Point marker image and label | 0 |

### Ability modeMask bits

Counts are species ability entries with each bit set. Each bit allows an ability in one actor resource form. The visible form depends on the monster. Resource form 8 has no bit in this byte.

| Bit | Mask | Meaning | Species |
|---|---|---|---|
| 0 | `0x1` | Base actor form; form meaning depends on the monster | 4,162 |
| 1 | `0x2` | Actor form variant 1; form meaning depends on the monster | 4,166 |
| 2 | `0x4` | Actor form variant 2; form meaning depends on the monster | 4,154 |
| 3 | `0x8` | Actor form variant 3; form meaning depends on the monster | 4,154 |
| 4 | `0x10` | Base actor form in the second four-form group; form meaning depends on the monster | 4,154 |
| 5 | `0x20` | Actor form variant 1 in the second four-form group; form meaning depends on the monster | 4,164 |
| 6 | `0x40` | Actor form variant 2 in the second four-form group; form meaning depends on the monster | 4,154 |
| 7 | `0x80` | Actor form variant 3 in the second four-form group; form meaning depends on the monster | 4,154 |

Same counts: `SpeciesLegacy` = `Species`.

Example: `0xFF` = `0x1 + 0x2 + 0x4 + 0x8 + 0x10 + 0x20 + 0x40 + 0x80`: all eight resource forms.

Stored combinations use bit numbers joined by `+`; `none` means zero. Counts are ability entries. Species: none → 12,200; `0` → 8; `1` → 12; `5` → 10; `0+1+2+3+4+5+6+7` → 4,154. SpeciesLegacy has the same counts.

### Icon format bits

Counts are icon-bearing records with each bit set. Bits 4–6 are one three-bit selection mode, `(format >> 4) & 7`.

| Bit | Mask | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Species | Instinct | ArmorLegacy | GeneralLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | `0x1` | Excluded from icon texture selection; the mode uses bits 4–6 and compression uses bit 7. | 13,312 | 8,192 | 13,312 | 23,552 | 1,024 | 2 | 2,048 | 1,024 | 2,048 | 18,432 | 11,264 | 10,240 |
| 1–3 | `0xE` | Excluded from icon texture selection; all three bits are clear in these files. | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | `0x10` | Bit 0 of the three-bit texture-selection mode | 13,312 | 8,192 | 13,312 | 23,552 | 1,024 | 2 | 2,048 | 1,024 | 2,048 | 18,432 | 11,264 | 10,240 |
| 5 | `0x20` | Bit 1 of the three-bit texture-selection mode | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | `0x40` | Bit 2 of the three-bit texture-selection mode | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 7 | `0x80` | Look for an optional DXT compression tag | 13,312 | 8,192 | 13,312 | 23,552 | 1,024 | 2 | 2,048 | 1,024 | 2,048 | 18,432 | 11,264 | 10,240 |

Same counts: `GridLegacy` = `Grid`, `SpeciesLegacy` = `Species`, `InstinctLegacy` = `Instinct`, `UsableLegacy` = `Usable`, `PuppetLegacy` = `Puppet`, `CurrencyLegacy` = `Currency`.

Example: the stored byte 145 (`0x91`) = `0x1 + 0x10 + 0x80`: ignored low bit, selection mode 1, and optional compression tag.

### Icon selection mode

Counts are icon-bearing records. This is the mode extracted from icon format bits 4–6. Mode 2 needs the compression bit and support for DXT1 or DXT3.

| Value | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Species | Instinct | ArmorLegacy | GeneralLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Raw palette or direct-color pixels, with optional trailing DXT data | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | Same pixel-selection path as 0 | 13,312 | 8,192 | 13,312 | 23,552 | 1,024 | 2 | 2,048 | 1,024 | 2,048 | 18,432 | 11,264 | 10,240 |
| 2 | Explicit DXT tag immediately after the bitmap header | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | Read a four-byte texture kind before palette or pixels | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | No pixel data selected | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 5 | No pixel data selected | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | No pixel data selected | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 7 | No pixel data selected | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Same counts: `GridLegacy` = `Grid`, `SpeciesLegacy` = `Species`, `InstinctLegacy` = `Instinct`, `UsableLegacy` = `Usable`, `PuppetLegacy` = `Puppet`, `CurrencyLegacy` = `Currency`.

### Icon source color depth

Bits per source pixel. Palette sizes are 16 entries for 4-bit pixels and 256 entries for 8-bit pixels.

| Value | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Species | Instinct | ArmorLegacy | GeneralLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 4 | 4-bit palette indices; 16 palette entries | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 8 | 8-bit palette indices; 256 palette entries | 13,312 | 8,192 | 13,312 | 23,552 | 1,024 | 2 | 2,048 | 1,024 | 2,048 | 18,432 | 11,264 | 10,240 |
| 16 | 16-bit direct pixels | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 24 | 24-bit direct pixels | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 32 | 32-bit direct pixels | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Same counts: `GridLegacy` = `Grid`, `SpeciesLegacy` = `Species`, `InstinctLegacy` = `Instinct`, `UsableLegacy` = `Usable`, `PuppetLegacy` = `Puppet`, `CurrencyLegacy` = `Currency`.

### Icon output color depth

Bits per output color. Palette entries occupy outputFormat / 8 bytes.

| Value | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Species | Instinct | ArmorLegacy | GeneralLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 16 | 16-bit output color; 2 bytes per palette entry | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 24 | 24-bit output color; 3 bytes per palette entry | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 32 | 32-bit output color; 4 bytes per palette entry | 13,312 | 8,192 | 13,312 | 23,552 | 1,024 | 2 | 2,048 | 1,024 | 2,048 | 18,432 | 11,264 | 10,240 |

Same counts: `GridLegacy` = `Grid`, `SpeciesLegacy` = `Species`, `InstinctLegacy` = `Instinct`, `UsableLegacy` = `Usable`, `PuppetLegacy` = `Puppet`, `CurrencyLegacy` = `Currency`.

### stack

Maximum items in one stack. Zero shows no stack count and prevents quantity purchases in ordinary and guild shops. One means one item per slot. Every larger number is the maximum stack size. The currency word is stored as 57,599; its purpose is unknown.

| Value | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Instinct | ArmorLegacy | GeneralLegacy | UsableLegacy | WeaponLegacy | PuppetLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | No quantity purchase or stack-count display | 0 | 0 | 0 | 0 | 1,024 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | One item per slot | 7,618 | 5,912 | 12,640 | 23,552 | 0 | 0 | 2,048 | 2,048 | 18,432 | 7,358 | 6,674 | 9,728 | 1,024 |
| 12 | Maximum 12 per stack | 4,464 | 1,624 | 288 | 0 | 0 | 0 | 0 | 0 | 0 | 3,490 | 1,370 | 208 | 0 |
| 99 | Maximum 99 per stack | 1,230 | 656 | 384 | 0 | 0 | 0 | 0 | 0 | 0 | 416 | 148 | 304 | 0 |
| 57599 | Unknown; stored in currency records | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Same counts: `GridLegacy` = `Grid`, `InstinctLegacy` = `Instinct`, `CurrencyLegacy` = `Currency`.

### charges

Zero omits the charged-item line. Values 1–254 give maximum uses. Instinct records carry these bytes as stored data; they are not charged equipment. Value 255 displays an infinity sign instead of the current/maximum count.

| Value | Meaning | Weapon | Armor | Instinct | ArmorLegacy | InstinctLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|
| 0 | No charge line. Examples: Weapon: Cesti, Lizard Cesti; Armor: Hexed Haubert, Hexed Domaru. | 12,990 | 22,740 | 2,048 | 17,802 | 1,816 | 9,994 |
| 1 | Maximum 1 uses. Examples: Weapon: Shell Scepter, Gobbie Gavel; Armor: Moogle Suit, Decennial Coat +1. | 126 | 364 | 0 | 196 | 30 | 50 |
| 2 | Maximum 2 uses | 0 | 0 | 0 | 0 | 18 | 0 |
| 3 | Maximum 3 uses. Examples: Armor: Emperor Band, Caliber Ring. | 0 | 10 | 0 | 2 | 30 | 0 |
| 4 | Maximum 4 uses. Examples: Armor: Elixir Tank. | 0 | 2 | 0 | 4 | 2 | 0 |
| 5 | Maximum 5 uses. Examples: Armor: Gaiardas Ring, Gaubious Ring. | 0 | 34 | 0 | 32 | 24 | 0 |
| 7 | Maximum 7 uses. Examples: Armor: Chariot Band, Empress Band. | 0 | 6 | 0 | 6 | 4 | 0 |
| 8 | Maximum 8 uses. Examples: Weapon: Raphael's Rod, Moggiebag; Armor: Orange Tank, Apple Tank. | 4 | 8 | 0 | 8 | 2 | 4 |
| 9 | Maximum 9 uses. Examples: Weapon: Moogle's Largesse. | 2 | 0 | 0 | 0 | 0 | 2 |
| 10 | Maximum 10 uses. Examples: Weapon: Trick Staff II, Charm Wand; Armor: Decennial Ring, Airmid's Gorget. | 8 | 74 | 0 | 72 | 36 | 8 |
| 11 | Maximum 11 uses. Examples: Weapon: Moogle Moolah; Armor: Potion Tank, Kupofried's Ring. | 2 | 6 | 0 | 6 | 0 | 2 |
| 12 | Maximum 12 uses. Examples: Weapon: Soulgauger SGR-1, Soultrapper; Armor: Bolt Belt, Tathlum Belt. | 10 | 8 | 0 | 8 | 4 | 10 |
| 15 | Maximum 15 uses. Examples: Weapon: Seito, Hushed Dagger; Armor: Dominus Shield, Mist Slacks. | 24 | 16 | 0 | 16 | 6 | 24 |
| 18 | Maximum 18 uses | 0 | 0 | 0 | 0 | 2 | 0 |
| 20 | Maximum 20 uses. Examples: Weapon: Raise Rod, Raise II Rod; Armor: Coated Shield, Absorbing Shield. | 20 | 54 | 0 | 54 | 12 | 20 |
| 24 | Maximum 24 uses. Examples: Armor: Pellet Belt. | 0 | 2 | 0 | 2 | 0 | 0 |
| 25 | Maximum 25 uses. Examples: Weapon: Kgd. Signet Staff, Rep. Signet Staff; Armor: Carpenter's Belt, Blacksmith's Blt.. | 6 | 20 | 0 | 20 | 0 | 6 |
| 30 | Maximum 30 uses. Examples: Weapon: Hallowed Sword, Sacred Lance; Armor: Skeleton Robe, Mana Tunic. | 34 | 94 | 0 | 94 | 24 | 34 |
| 40 | Maximum 40 uses. Examples: Armor: Water Tank. | 0 | 2 | 0 | 2 | 4 | 0 |
| 44 | Maximum 44 uses | 0 | 0 | 0 | 0 | 2 | 0 |
| 48 | Maximum 48 uses. Examples: Weapon: Soultrapper 2000. | 2 | 0 | 0 | 0 | 0 | 2 |
| 50 | Maximum 50 uses. Examples: Weapon: Pealing Nagan, Pealing Buzdygan; Armor: Oscar Scarf, Regen Cuirass. | 60 | 92 | 0 | 90 | 12 | 60 |
| 52 | Maximum 52 uses | 0 | 0 | 0 | 0 | 2 | 0 |
| 64 | Maximum 64 uses | 0 | 0 | 0 | 0 | 2 | 0 |
| 75 | Maximum 75 uses | 0 | 0 | 0 | 0 | 6 | 0 |
| 100 | Maximum 100 uses. Examples: Weapon: Halo Claymore, Spirit Sword; Armor: Reviler's Helm, Ecphoria Ring. | 24 | 12 | 0 | 12 | 4 | 24 |
| 103 | Maximum 103 uses | 0 | 0 | 0 | 0 | 2 | 0 |
| 150 | Maximum 150 uses | 0 | 0 | 0 | 0 | 4 | 0 |
| 180 | Maximum 180 uses. Examples: Armor: Pelican Ring, Albatross Ring. | 0 | 6 | 0 | 6 | 0 | 0 |
| 250 | Maximum 250 uses. Examples: Armor: Wailing Belt. | 0 | 2 | 0 | 0 | 0 | 0 |

### castTime

Thirds of a second: divide by 3. For example, 3 means one second. Zero opens no casting-progress bar.

| Value | Meaning | Usable | Weapon | Armor | Grid | Instinct | ArmorLegacy | InstinctLegacy | UsableLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | No casting-progress bar. Examples: Usable: Fire Crystal, Ice Crystal; Weapon: Cesti, Lizard Cesti; Armor: Hexed Haubert, Hexed Domaru; Grid: Maze Tabula M01, Maze Tabula M02. | 54 | 12,990 | 22,740 | 128 | 2,048 | 17,802 | 1,820 | 40 | 9,994 |
| 1 | 1/3 seconds. Examples: Usable: Perpetual Hrglass., Blackened Siredon; Weapon: Ibushi Shinai. | 6 | 2 | 0 | 0 | 0 | 0 | 32 | 6 | 2 |
| 2 | 2/3 seconds. Examples: Usable: Carnal Incense, Spiritual Incense. | 36 | 0 | 0 | 0 | 0 | 0 | 14 | 8 | 0 |
| 3 | 3/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 34 | 0 | 0 |
| 4 | 4/3 seconds. Examples: Usable: Fire Cluster, Ice Cluster; Weapon: Shell Scepter, Gobbie Gavel; Armor: Janus Guard, Orc Belt; Grid: Maze Voucher 01, Maze Voucher 02. | 7,740 | 72 | 166 | 1,920 | 0 | 98 | 6 | 7,798 | 38 |
| 5 | 5/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 28 | 0 | 0 |
| 6 | 6/3 seconds. Examples: Usable: Hyper Ether, Mistmelt. | 12 | 0 | 0 | 0 | 0 | 0 | 6 | 12 | 0 |
| 7 | 7/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 8 | 8/3 seconds. Examples: Usable: Max-Potion, Max-Potion +1; Weapon: Pealing Nagan, Pealing Buzdygan; Armor: Moogle Suit, Decennial Coat +1. | 72 | 84 | 234 | 0 | 0 | 150 | 2 | 72 | 52 |
| 9 | 9/3 seconds. Examples: Armor: Jester's Hat. | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 | 0 |
| 10 | 10/3 seconds. Examples: Usable: Instant Protect, Instant Shell. | 4 | 0 | 0 | 0 | 0 | 0 | 26 | 4 | 0 |
| 11 | 11/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 12 | 12/3 seconds. Examples: Usable: Pro-Ether, Pro-Ether +1; Weapon: Hallowed Sword, Halo Claymore; Armor: Gaiardas Ring, Gaubious Ring. | 140 | 126 | 172 | 0 | 0 | 184 | 0 | 140 | 122 |
| 15 | 15/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 16 | 16/3 seconds. Examples: Usable: X-Potion, X-Potion +1; Weapon: Carbuncle's Pole; Armor: Mana Tunic, Mana Cloak. | 8 | 2 | 18 | 0 | 0 | 18 | 0 | 8 | 2 |
| 17 | 17/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 20 | 20/3 seconds. Examples: Usable: Dragon Chronicles, Miratete's Mem.; Armor: Talaria, Portafurnace. | 14 | 0 | 14 | 0 | 0 | 14 | 14 | 12 | 0 |
| 24 | 24/3 seconds. Examples: Weapon: Kinkobo, Dispel Couse; Armor: Dream Mittens +1, Decennial Tights +1. | 0 | 8 | 20 | 0 | 0 | 16 | 0 | 0 | 6 |
| 25 | 25/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 28 | 28/3 seconds. Examples: Usable: Instant Stoneskin; Armor: Gargoyle Boots, Earth Greaves. | 2 | 0 | 4 | 0 | 0 | 4 | 0 | 2 | 0 |
| 30 | 30/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 24 | 0 | 0 |
| 32 | 32/3 seconds. Examples: Usable: Hi-Ether, Hi-Ether +1; Weapon: Warp Cudgel, Trick Staff II; Armor: Cumulus Masque +1, Airmid's Gorget. | 8 | 24 | 160 | 0 | 0 | 122 | 0 | 8 | 20 |
| 40 | 40/3 seconds. Examples: Usable: Super Ether, Super Ether +1; Weapon: Raise Rod; Armor: Dominus Shield, Reraise Gorget. | 96 | 2 | 16 | 0 | 0 | 16 | 2 | 82 | 2 |
| 48 | 48/3 seconds. Examples: Armor: Blink Band. | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 | 0 |
| 50 | 50/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 56 | 56/3 seconds. Examples: Armor: Stoneskin Torque. | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 | 0 |
| 60 | 60/3 seconds. Examples: Weapon: Raise II Rod. | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 2 |
| 64 | 64/3 seconds. Examples: Armor: Mamool Ja Earring. | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 | 0 |
| 76 | 76/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 100 | 100/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 102 | 102/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 200 | 200/3 seconds | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |

Same counts: `GridLegacy` = `Grid`.

### reuseDelay

Seconds before charged equipment becomes ready after equipping. Zero means no wait.

| Seconds | Weapon | Armor | Instinct | ArmorLegacy | InstinctLegacy | WeaponLegacy |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 12,990 | 22,740 | 2,048 | 17,802 | 2,036 | 9,994 |
| 2 | 0 | 0 | 0 | 0 | 2 | 0 |
| 3 | 2 | 0 | 0 | 0 | 0 | 0 |
| 5 | 2 | 48 | 0 | 2 | 0 | 0 |
| 8 | 0 | 10 | 0 | 0 | 0 | 0 |
| 10 | 50 | 46 | 0 | 4 | 0 | 24 |
| 15 | 0 | 44 | 0 | 60 | 0 | 0 |
| 20 | 0 | 0 | 0 | 0 | 2 | 0 |
| 30 | 268 | 664 | 0 | 564 | 0 | 222 |
| 100 | 0 | 0 | 0 | 0 | 2 | 0 |
| 7680 | 0 | 0 | 0 | 0 | 2 | 0 |
| 10240 | 0 | 0 | 0 | 0 | 2 | 0 |
| 25600 | 0 | 0 | 0 | 0 | 2 | 0 |

### reuseInterval

Seconds between uses of charged equipment. Zero means no wait.

| Seconds | Weapon | Armor | Instinct | ArmorLegacy | WeaponLegacy |
| --- | --- | --- | --- | --- | --- |
| 0 | 12,990 | 22,740 | 2,048 | 17,802 | 9,994 |
| 10 | 6 | 6 | 0 | 6 | 6 |
| 15 | 2 | 0 | 0 | 0 | 2 |
| 20 | 0 | 6 | 0 | 6 | 0 |
| 30 | 8 | 2 | 0 | 2 | 8 |
| 36 | 0 | 2 | 0 | 2 | 0 |
| 40 | 0 | 2 | 0 | 2 | 0 |
| 60 | 10 | 52 | 0 | 48 | 6 |
| 120 | 2 | 2 | 0 | 2 | 2 |
| 180 | 0 | 22 | 0 | 20 | 0 |
| 300 | 34 | 48 | 0 | 46 | 32 |
| 600 | 84 | 86 | 0 | 76 | 74 |
| 900 | 0 | 38 | 0 | 12 | 0 |
| 1200 | 0 | 6 | 0 | 6 | 0 |
| 1800 | 46 | 88 | 0 | 84 | 44 |
| 2700 | 0 | 2 | 0 | 2 | 0 |
| 3600 | 66 | 206 | 0 | 154 | 26 |
| 7200 | 4 | 12 | 0 | 4 | 4 |
| 21600 | 0 | 2 | 0 | 2 | 0 |
| 28800 | 0 | 2 | 0 | 0 | 0 |
| 43200 | 0 | 2 | 0 | 2 | 0 |
| 57600 | 0 | 4 | 0 | 4 | 0 |
| 72000 | 16 | 108 | 0 | 58 | 6 |
| 86400 | 22 | 94 | 0 | 76 | 18 |
| 129600 | 0 | 0 | 0 | 2 | 0 |
| 216000 | 4 | 4 | 0 | 0 | 0 |
| 259200 | 12 | 0 | 0 | 0 | 12 |
| 432000 | 4 | 0 | 0 | 0 | 4 |
| 604800 | 2 | 16 | 0 | 14 | 2 |

Same counts: `InstinctLegacy` = `Instinct`.

### level

Required character level for equipment. The client compares the number directly with the character level. Values 127 and 255 are plain numbers with no special rule. Zero hides equipment candidates. Puppet and Instinct records carry this word but are not player equipment.

| Value | Meaning | Weapon | Armor | Puppet | Instinct | ArmorLegacy | WeaponLegacy |
|---|---|---|---|---|---|---|---|
| 0 | Hides equipment candidates | 0 | 0 | 1,024 | 0 | 0 | 0 |
| 1–99 | Required character level | 12,288 | 20,648 | 0 | 2,048 | 14,218 | 9,216 |
| 127 | Required character level 127 | 0 | 2,904 | 0 | 0 | 4,214 | 0 |
| 255 | Required character level 255 | 1,024 | 0 | 0 | 0 | 0 | 1,024 |
| Other uint16 values | Required character level; not used in the files | 0 | 0 | 0 | 0 | 0 | 0 |

Same counts: `InstinctLegacy` = `Instinct`, `PuppetLegacy` = `Puppet`.

### learnLevel

Stored species ability byte; the client never tests it after copying it. Values 231 and 255 impose no client learning-level rule. Ability availability uses the separate actor-form mask.

| Value | Meaning | Species |
|---|---|---|
| 0 | Going by the values, empty slots | 12,198 |
| 1 | Going by the values, learning level 1 | 492 |
| 10 | Going by the values, learning level 10 | 406 |
| 20 | Going by the values, learning level 20 | 380 |
| 30 | Going by the values, learning level 30 | 356 |
| 40 | Going by the values, learning level 40 | 300 |
| 50 | Going by the values, learning level 50 | 236 |
| 60 | Going by the values, learning level 60 | 144 |
| 70 | Going by the values, learning level 70 | 58 |
| 80 | Going by the values, learning level 80 | 44 |
| 90 | Going by the values, learning level 90 | 20 |
| 95 | Going by the values, learning level 95 | 4 |
| 99 | Going by the values, learning level 99 | 4 |
| 231 | Stored species ability byte; the client never tests it after copying it. Values 231 and 255 impose no client learning-level rule. Ability availability uses the separate actor-form mask. | 12 |
| 255 | Stored species ability byte; the client never tests it after copying it. Values 231 and 255 impose no client learning-level rule. Ability availability uses the separate actor-form mask. | 1,730 |

Same counts: `SpeciesLegacy` = `Species`.

### Objective attributes

Going by the values, this is date-like update metadata, not an objective deadline. The client copies it into item history without using it to choose text, rewards or availability.

| Value | Meaning | Objective | ObjectiveLegacy |
|---|---|---|---|
| 0 | No date tag is present. Both blank and named objectives store zero; it does not select an objective state. | 4,996 | 7,100 |
| 1 | The legacy German and French copies of objective 470, Conflict: Manaclipper, store 1. Current Japanese and English copies store 0. This word does not change the objective’s display or rewards. | 0 | 2 |
| 20131211 | Going by the values, last changed in the 2013-12-11 update | 322 | 340 |
| 20140121 | Going by the values, last changed in the 2014-01-21 update | 160 | 162 |
| 20140213 | Going by the values, last changed in the 2014-02-13 update | 138 | 138 |
| 20140318 | Going by the values, last changed in the 2014-03-18 update | 92 | 92 |
| 20140408 | Going by the values, last changed in the 2014-04-08 update | 90 | 90 |
| 20140515 | Going by the values, last changed in the 2014-05-15 update | 162 | 162 |
| 20140617 | Going by the values, last changed in the 2014-06-17 update | 48 | 50 |
| 20140708 | Going by the values, last changed in the 2014-07-08 update | 40 | 40 |
| 20140812 | Going by the values, last changed in the 2014-08-12 update | 82 | 0 |
| 20140909 | Going by the values, last changed in the 2014-09-09 update | 32 | 0 |
| 20141007 | Going by the values, last changed in the 2014-10-07 update | 62 | 0 |
| 20141110 | Going by the values, last changed in the 2014-11-10 update | 378 | 0 |
| 20141210 | Going by the values, last changed in the 2014-12-10 update | 40 | 0 |
| 20150115 | Going by the values, last changed in the 2015-01-15 update | 12 | 0 |
| 20150217 | Going by the values, last changed in the 2015-02-17 update | 184 | 0 |
| 20150317 | Going by the values, last changed in the 2015-03-17 update | 78 | 0 |
| 20150514 | Going by the values, last changed in the 2015-05-14 update | 138 | 0 |
| 20150625 | Going by the values, last changed in the 2015-06-25 update | 120 | 0 |
| 20150805 | Going by the values, last changed in the 2015-08-05 update | 136 | 0 |
| 20150915 | Going by the values, last changed in the 2015-09-15 update | 22 | 0 |
| 20151110 | Going by the values, last changed in the 2015-11-10 update | 148 | 0 |
| 20160210 | Going by the values, last changed in the 2016-02-10 update | 6 | 0 |
| 20160405 | Going by the values, last changed in the 2016-04-05 update | 2 | 0 |
| 20160510 | Going by the values, last changed in the 2016-05-10 update | 34 | 0 |
| 20160607 | Going by the values, last changed in the 2016-06-07 update | 8 | 0 |
| 20160803 | Going by the values, last changed in the 2016-08-03 update | 6 | 0 |
| 20160906 | Going by the values, last changed in the 2016-09-06 update | 4 | 0 |
| 20161012 | Going by the values, last changed in the 2016-10-12 update | 4 | 0 |
| 20170210 | Going by the values, last changed in the 2017-02-10 update | 6 | 0 |
| 20170310 | Going by the values, last changed in the 2017-03-10 update | 80 | 0 |
| 20170404 | Going by the values, last changed in the 2017-04-04 update | 190 | 0 |
| 20170510 | Going by the values, last changed in the 2017-05-10 update | 16 | 0 |
| 20170705 | Going by the values, last changed in the 2017-07-05 update | 22 | 0 |
| 20170911 | Going by the values, last changed in the 2017-09-11 update | 18 | 0 |
| 20171011 | Going by the values, last changed in the 2017-10-11 update | 4 | 0 |
| 20171110 | Going by the values, last changed in the 2017-11-10 update | 18 | 0 |
| 20180110 | Going by the values, last changed in the 2018-01-10 update | 18 | 0 |
| 20180312 | Going by the values, last changed in the 2018-03-12 update | 18 | 0 |
| 20180510 | Going by the values, last changed in the 2018-05-10 update | 6 | 0 |
| 20180806 | Going by the values, last changed in the 2018-08-06 update | 44 | 0 |
| 20191111 | Going by the values, last changed in the 2019-11-11 update | 4 | 0 |
| 20200310 | Going by the values, last changed in the 2020-03-10 update | 2 | 0 |
| 20200708 | Going by the values, last changed in the 2020-07-08 update | 2 | 0 |
| 20200910 | Going by the values, last changed in the 2020-09-10 update | 2 | 0 |
| 20201110 | Going by the values, last changed in the 2020-11-10 update | 4 | 0 |
| 20210112 | Going by the values, last changed in the 2021-01-12 update | 2 | 0 |
| 20210610 | Going by the values, last changed in the 2021-06-10 update | 6 | 0 |
| 20210910 | Going by the values, last changed in the 2021-09-10 update | 4 | 0 |
| 20211210 | Going by the values, last changed in the 2021-12-10 update | 4 | 0 |
| 20220310 | Going by the values, last changed in the 2022-03-10 update | 4 | 0 |
| 20220711 | Going by the values, last changed in the 2022-07-11 update | 4 | 0 |
| 20221011 | Going by the values, last changed in the 2022-10-11 update | 4 | 0 |
| 20230210 | Going by the values, last changed in the 2023-02-10 update | 4 | 0 |
| 20240701 | Going by the values, last changed in the 2024-07-01 update | 18 | 0 |
| 20241201 | Going by the values, last changed in the 2024-12-01 update | 16 | 0 |
| 20260511 | Going by the values, last changed in the 2026-05-11 update | 64 | 0 |
| 20261110 | Going by the values, last changed in the 2026-11-10 update | 14 | 0 |
| 20261210 | Going by the values, last changed in the 2026-12-10 update | 34 | 0 |

### Objective repeatable

Zero means a one-time objective. Every nonzero value means repeatable.

| Value | Meaning | Objective | ObjectiveLegacy |
|---|---|---|---|
| 0 | One-time objective | 7,000 | 7,348 |
| 1 | Repeatable objective | 1,176 | 828 |
| Other nonzero values | Repeatable objective; not used in the files | 0 | 0 |

### English grammar kind (field 1)

These integers build English names. Kinds 2 and 3 inspect the singular name for vowel-dependent text while using a consonant article for pair or suit.

| Value | Meaning | General | Usable | Weapon | Armor | Puppet | Currency | Grid | Instinct | Objective | ResourceMenu | GuideEntry | GuideList |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Use a before the singular name | 5,887 | 3,833 | 5,495 | 6,524 | 483 | 1 | 1,024 | 995 | 4,088 | 1,024 | 240 | 16 |
| 1 | Use an before the singular name | 643 | 263 | 822 | 1,183 | 28 | 0 | 0 | 29 | 0 | 0 | 0 | 0 |
| 2 | Add pair of before the singular name; plural uses the stored plural name | 118 | 0 | 339 | 3,940 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | Add suit of before the singular name; plural uses the stored plural name | 8 | 0 | 0 | 129 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Other values | No pair/suit prefix; no defined article hint | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### German combined noun (field 1)

Counts cover this language only.

| Value | Meaning | GridLegacy | ArmorLegacy | InstinctLegacy | GeneralLegacy | ObjectiveLegacy | ResourceMenuLegacy | UsableLegacy | WeaponLegacy | PuppetLegacy | CurrencyLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Use the first noun as the plain name | 1,024 | 9,216 | 1,024 | 5,632 | 4,088 | 1,024 | 4,096 | 5,120 | 512 | 1 |
| 1 | Combine first and second noun groups | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Other values | Same combined-noun path as 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### German first gender (field 2)

Counts cover this language only.

| Value | Meaning | GridLegacy | ArmorLegacy | InstinctLegacy | GeneralLegacy | ObjectiveLegacy | ResourceMenuLegacy | UsableLegacy | WeaponLegacy | PuppetLegacy | CurrencyLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Masculine | 84 | 5,146 | 1,024 | 3,180 | 4,088 | 1,024 | 2,683 | 2,429 | 490 | 1 |
| 1 | Feminine | 940 | 1,269 | 0 | 1,410 | 0 | 0 | 1,108 | 958 | 14 | 0 |
| 2 | Neuter | 0 | 2,801 | 0 | 1,042 | 0 | 0 | 305 | 1,733 | 8 | 0 |
| Other values | No singular gender-specific ending or pronoun | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### German second gender (field 5)

Counts cover this language only.

| Value | Meaning | GridLegacy | ArmorLegacy | InstinctLegacy | GeneralLegacy | ObjectiveLegacy | ResourceMenuLegacy | UsableLegacy | WeaponLegacy | PuppetLegacy | CurrencyLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Masculine | 1,024 | 9,216 | 1,024 | 5,632 | 4,088 | 1,024 | 4,096 | 5,120 | 512 | 1 |
| 1 | Feminine | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | Neuter | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Other values | No singular gender-specific ending or pronoun | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### German first noun endings (field 3)

Counts cover this language only. A grammatical case changes the ending to fit the surrounding sentence.

| Value | Meaning | GridLegacy | ArmorLegacy | InstinctLegacy | GeneralLegacy | ObjectiveLegacy | ResourceMenuLegacy | UsableLegacy | WeaponLegacy | PuppetLegacy | CurrencyLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Singular genitive adds -es | 0 | 2,489 | 0 | 380 | 0 | 0 | 136 | 468 | 15 | 0 |
| 1 | Plural dative adds -n; singular unchanged | 940 | 3,725 | 800 | 3,183 | 4,088 | 1,024 | 3,252 | 3,108 | 453 | 0 |
| 2 | Singular genitive adds -s | 84 | 3,002 | 224 | 2,029 | 0 | 0 | 703 | 1,529 | 44 | 0 |
| 3 | Singular genitive adds -ns; dative/accusative add -n | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 4 | Singular non-nominative adds -en; special adjective endings | 0 | 0 | 0 | 12 | 0 | 0 | 1 | 7 | 0 | 1 |
| 5 | Singular genitive adds -ens; dative adds -en | 0 | 0 | 0 | 7 | 0 | 0 | 2 | 3 | 0 | 0 |
| 6 | Singular non-nominative adds -n | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 7 | Singular genitive adds -ses | 0 | 0 | 0 | 19 | 0 | 0 | 0 | 4 | 0 | 0 |
| Other values | No noun ending added | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### German second noun endings (field 6)

Counts cover this language only. A grammatical case changes the ending to fit the surrounding sentence.

| Value | Meaning | GridLegacy | ArmorLegacy | InstinctLegacy | GeneralLegacy | ObjectiveLegacy | ResourceMenuLegacy | UsableLegacy | WeaponLegacy | PuppetLegacy | CurrencyLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Singular genitive adds -es | 1,004 | 2,334 | 0 | 2,067 | 0 | 0 | 1,446 | 2,188 | 23 | 1 |
| 1 | Plural dative adds -n; singular unchanged | 20 | 6,882 | 1,024 | 3,565 | 4,088 | 1,024 | 2,650 | 2,932 | 489 | 0 |
| 2 | Singular genitive adds -s | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | Singular genitive adds -ns; dative/accusative add -n | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | Singular non-nominative adds -en; special adjective endings | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 5 | Singular genitive adds -ens; dative adds -en | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | Singular non-nominative adds -n | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 7 | Singular genitive adds -ses | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Other values | No noun ending added | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### French gender (field 1)

Counts cover this language only.

| Value | Meaning | GridLegacy | ArmorLegacy | InstinctLegacy | GeneralLegacy | ObjectiveLegacy | ResourceMenuLegacy | UsableLegacy | WeaponLegacy | PuppetLegacy | CurrencyLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Masculine noun | 448 | 4,797 | 1,024 | 3,732 | 4,088 | 1,024 | 2,816 | 3,038 | 491 | 1 |
| 1 | Feminine noun | 576 | 4,419 | 0 | 1,900 | 0 | 0 | 1,280 | 2,082 | 21 | 0 |
| Other values | Feminine article choice; no additional gender name | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### French elision (field 2)

Counts cover this language only. Ordinary vowels still cause elision; this flag changes initial h or y.

| Value | Meaning | GridLegacy | ArmorLegacy | InstinctLegacy | GeneralLegacy | ObjectiveLegacy | ResourceMenuLegacy | UsableLegacy | WeaponLegacy | PuppetLegacy | CurrencyLegacy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Do not elide the article before initial h or y | 1,024 | 8,832 | 794 | 5,146 | 4,088 | 1,024 | 3,803 | 4,474 | 494 | 1 |
| 1 | Allow article elision before initial h or y | 0 | 384 | 230 | 486 | 0 | 0 | 293 | 646 | 18 | 0 |
| Other values | Same initial-h/y elision permission as 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

German case comes from surrounding text: 0 nominative, 1 genitive, 2 dative, 3 accusative. Determiner 0 uses weak adjective endings; −1 uses strong endings with no determiner; other values use mixed endings.
French article choice also comes from surrounding text: 0 no article, 1 indefinite (un, une, des), 2 definite (le, la, les). These context numbers are not stored item fields.

## Fields

Values cover 64 file IDs at 60 distinct paths. Shared paths count once in field totals.
For repeated fields, value counts refer to array entries; scalar flag counts refer to records.
Both stride variants are included. Legacy in a struct name denotes the 0xC00-byte layout.

### General

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 0 to 31,743. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x0A | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 3 values: 100, 200, 65000. See `sortKey` values below. |
| 0x0E | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x10 | `element` | `uint16_t` | Element glyph. | See [element](#element). |
| 0x12 | `storage` | `uint16_t` | Storage spaces supplied by a furnishing. | Number of Mog House storage slots the furnishing adds; 0 = none. Items that are not furnishings store 0 or 1, which has no effect. See `storage` values below. |
| 0x14 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (7 different items). See `firstVersionId` values below. |
| 0x16 | `padding16` | `uint8_t[1]` | Padding | always 0 |
| 0x17 | `learnedKind` | `uint8_t` | Learned spell, command or owned attachment check. | See [learnedKind](#learnedkind). |
| 0x18 | `learnedId` | `uint16_t` | Number of the learned resource. | 0 to 235. 0 with learnedKind 1 finds the spell by item name; otherwise the ID selects the spell, command or attachment. With `learnedKind` 3 it is an automaton attachment number. |
| 0x1A | `padding1A` | `uint8_t[2]` | Padding | always 0 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 100 | Chest, coffer and dungeon keys | 142 |
| 200 | Other usable items | 60 |
| 65000 | Everything else | 13,110 |

`storage` values:

| Slots | Furnishings | Records |
|---|---|---|
| 1 | Chocobo Bedding, Simple Bed | 540 |
| 2 | Royal Bed, Tarutaru Desk | 98 |
| 3 | Chest, Walahra Burner | 28 |
| 4 | Wicker Box, Blue Pitcher | 112 |
| 5 | Armor Box, Coffer | 32 |
| 6 | Chocobo Commode, Commode | 24 |
| 7 | Cabinet, Sky Pot | 14 |
| 8 | Reliquary, Bahut | 20 |
| 9 | Bread Crock | 2 |
| 10 | Royal Bookshelf, Wardrobe | 28 |
| 11 | Mensa Lunata | 2 |
| 12 | Storage Hutch, Alzadaal Table | 4 |
| 14 | Armoire, 3-Drawer Almirah | 14 |
| 15 | Dresser, 6-Drawer Almirah | 12 |
| 16 | 9-Drawer Almirah, Spence | 14 |
| 17 | Galley Kitchen | 2 |
| 20 | Bookshelf, Cartonnier | 24 |
| 28 | H♂ Mannequin, H♀ Mannequin | 16 |
| 30 | Jeunoan Armoire | 2 |
| 35 | Semainier | 2 |
| 40 | Gilded Shelf | 2 |
| 45 | Marbled Drawers | 2 |
| 55 | Jeunoan Dresser | 2 |
| 65 | Panetiere | 2 |
| 80 | Well | 2 |

`firstVersionId` values:

| Item number | First version | Records |
|---|---|---|
| 513 | Linkshell | 22 |
| 1742 | Kiddie Present | 8 |
| 2021 | Amour Choco. R. | 4 |
| 2023 | Roman. Choco. R. | 4 |
| 2025 | Desire Choco. R. | 4 |
| 2027 | Attract. Choco. R. | 4 |
| 2312 | Chocobo Egg | 10 |

### Usable

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 4,096 to 8,191. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x0A | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 4 values: 0, 1, 200, 65000. See `sortKey` values below. |
| 0x0E | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x10 | `castTime` | `uint16_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x12 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (32 different items). See `firstVersionId` values below. |
| 0x14 | `padding14` | `uint8_t[1]` | Padding | always 0 |
| 0x15 | `learnedKind` | `uint8_t` | Learned spell, command or owned attachment check. | See [learnedKind](#learnedkind). |
| 0x16 | `learnedId` | `uint16_t` | Number of the learned resource. | 0 to 879. 0 with learnedKind 1 finds the spell by item name; otherwise the ID selects the spell, command or attachment. With `learnedKind` 1 it is a spell number; with 2 an ability number; with 3 an automaton attachment number. |
| 0x18 | `targetRange` | `uint8_t` | Displayed area-radius index. | See [targetRange](#targetrange). |
| 0x19 | `targetMode` | `uint8_t` | Target-area highlighting. | See [targetMode](#targetmode). |
| 0x1A | `actionType` | `uint8_t` | Target choice and highlighting rule. | See [actionType](#actiontype). |
| 0x1B | `padding1B` | `uint8_t[1]` | Padding | always 0 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Crystals | 48 |
| 1 | Crystal clusters | 16 |
| 200 | Other usable items | 8,116 |
| 65000 | Everything else | 12 |

`firstVersionId` values:

| Item number | First version | Records |
|---|---|---|
| 4176 | New Year's Gift | 18 |
| 4306 | Giant Donko | 4 |
| 4354 | Shining Trout | 4 |
| 4360 | Bastore Sardine | 4 |
| 4383 | Gold Lobster | 4 |
| 4399 | Bluetail | 4 |
| 4401 | Moat Carp | 4 |
| 4428 | Dark Bass | 4 |
| 4429 | Black Eel | 4 |
| 4462 | Monke-Onke | 4 |
| 4464 | Pipira | 4 |
| 4469 | Giant Catfish | 4 |
| 4471 | Bladefish | 4 |
| 4472 | Crayfish | 4 |
| 4478 | Three-eyed Fish | 4 |
| 4479 | Bhefhel Marlin | 4 |
| 4480 | Gugru Tuna | 4 |
| 4481 | Ogre Eel | 4 |
| 4482 | Nosteau Herring | 4 |
| 4483 | Tiger Cod | 4 |
| 4514 | Quus | 4 |
| 4515 | Copper Frog | 4 |
| 4606 | Dia | 4 |
| 4607 | Stone | 4 |
| 4608 | Cure | 4 |
| 5135 | Rhinochimera | 4 |
| 5136 | Istavrit | 4 |
| 5141 | Veydal Wrasse | 4 |
| 5270 | Old Quiver | 16 |
| 5278 | Old Bolt Box | 12 |
| 5284 | Old Bullet Box | 4 |
| 5475 | Gigant Octopus | 4 |

### Weapon

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 16,384 to 23,039. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x0A | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 9,845 to 65,099. Lower numbers come first when the client sorts items. Each kind of item has its own range; see `sortKey` ranges below. |
| 0x0E | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x10 | `level` | `uint16_t` | Required equipment level. | See [level](#level). |
| 0x12 | `slots` | `uint16_t` | Allowed equipment slots. | See [slots](#slots-bits). |
| 0x14 | `races` | `uint16_t` | Allowed playable races and sexes. | See [races](#races-bits). |
| 0x16 | `padding16` | `uint8_t[2]` | Padding | always 0 |
| 0x18 | `jobs` | `uint32_t` | Allowed jobs. Bit number equals job number. | See [jobs](#jobs-bits). |
| 0x1C | `superior` | `uint8_t` | Required Superior rank. | See [superior](#superior). |
| 0x1D | `padding1D` | `uint8_t[3]` | Padding | always 0 |
| 0x20 | `damage` | `uint16_t` | Weapon damage. | 0 to 10,851. 0 = no damage value. Real weapons go up to 403. Pet food, automaton oils and pet broths hold larger numbers, which are not weapon damage. |
| 0x22 | `delay` | `uint16_t` | Weapon attack delay. | 0 to 65,506, in 1/60 second: 240 is 4 seconds between attacks. 0 = no delay value. 999 fills the field on items that never attack, such as animators and sachets. Pet broths hold 2,195 to 2,295, which are not delays. Sword Strap holds 65,506, which is −30 as a signed number; its description says weapon delay −3%. |
| 0x24 | `damagePerSecond` | `uint16_t` | Stored damage-rate metadata; the client never displays or tests it after the item-history copy. The item window displays damage and delay separately. | 0 to 63,529, in hundredths: 1,250 means 12.5 damage per second. 0 = no damage or delay. |
| 0x26 | `skill` | `uint16_t` | Weapon family. | See [skill](#skill). |
| 0x28 | `motion` | `uint8_t` | Offset used to choose an animation. | See [motion](#motion). |
| 0x29 | `padding29` | `uint8_t[3]` | Padding | always 0 |
| 0x2C | `charges` | `uint8_t` | Maximum item charges. | See [charges](#charges). |
| 0x2D | `castTime` | `uint8_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x2E | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | See [reuseDelay](#reusedelay). |
| 0x30 | `reuseInterval` | `uint32_t` | Interval between item uses. | See [reuseInterval](#reuseinterval). |
| 0x34 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (56 different items). See `firstVersionId` values below. |
| 0x36 | `itemLevel` | `uint8_t` | Displayed item level. | See [itemLevel](#itemlevel). |
| 0x37 | `descriptionMode` | `uint8_t` | Japanese augmentation-text layout. | See [descriptionMode](#descriptionmode). |
| 0x38 | `itemMode` | `uint8_t` | Equipment change to a target-area preview. | See [itemMode](#itemmode). |
| 0x39 | `targetRange` | `uint8_t` | Displayed area-radius index. | See [targetRange](#targetrange). |
| 0x3A | `targetMode` | `uint8_t` | Target-area highlighting. | See [targetMode](#targetmode). |
| 0x3B | `actionType` | `uint8_t` | Target choice and highlighting rule. | See [actionType](#actiontype). |

`sortKey` ranges, leaving out blank records:

| Range | Kind of item | First in the range | Records |
|---|---|---|---|
| 10,001 to 10,099 | Hand-to-Hand | Girru, Shara's Fists | 696 |
| 10,099 to 65,099 | No weapon skill | Grapnel, Fullmetal Bullet | 898 |
| 10,101 to 10,199 | Dagger | Aluh Jambiya, Oxossi Facon | 872 |
| 10,201 to 10,299 | Sword | Dhampyr Sword, Sanus Ensis | 1,008 |
| 10,299 to 10,399 | Great Sword | Judge's Sword, Borealis | 520 |
| 10,401 to 10,499 | Axe | Aytanri, Gibbous Axe | 510 |
| 10,501 to 10,599 | Great Axe | Dies Irae, Huskarl Axe | 486 |
| 10,601 to 10,699 | Scythe | Wroth Scythe, Void Scythe | 486 |
| 10,701 to 10,799 | Polearm | Gungnir, Patientia Lance | 586 |
| 10,801 to 10,899 | Katana | Kakesu, Ikarigiri | 494 |
| 10,901 to 10,999 | Great Katana | Heshikiri-hasebe, Kagotsurube | 466 |
| 11,001 to 11,099 | Club | Beaivi's Scepter, Dhyana Rod | 802 |
| 11,101 to 11,199 | Staff | Gerra's Staff, Plenitas Virga | 872 |
| 11,201 to 11,599 | Archery | Yoichinoyumi, Gandiva | 532 |
| 11,301 to 11,799 | Marksmanship | Gastraphetes, Guglielmo's Bow | 698 |
| 11,899 to 11,999 | Fishing tackle | Ebisu Fishing Rod, Judge's Rod | 118 |
| 12,099 | Pet poultices | Pet Roborant, Pet Poultice | 4 |
| 12,201 to 12,299 | Throwing | Halakaala, Narmar Boomerang | 194 |
| 12,301 to 12,399 | Handbells | Dunna, Filiae Bell | 10 |
| 12,401 to 12,499 | Wind instruments | Mass Chalemie, Gjallarhorn | 138 |
| 12,401 to 12,499 | String instruments | Daurdabla, Nibiru Harp | 68 |

`firstVersionId` values:

| Item number | First version | Records |
|---|---|---|
| 18264 | Spharai | 20 |
| 18270 | Mandau | 20 |
| 18276 | Excalibur | 20 |
| 18282 | Ragnarok | 20 |
| 18288 | Guttler | 20 |
| 18294 | Bravura | 20 |
| 18300 | Gungnir | 20 |
| 18306 | Apocalypse | 20 |
| 18312 | Kikoku | 20 |
| 18318 | Amanomurakumo | 20 |
| 18324 | Mjollnir | 20 |
| 18330 | Claustrum | 20 |
| 18336 | Annihilator | 22 |
| 18342 | Gjallarhorn | 14 |
| 18348 | Yoichinoyumi | 22 |
| 18574 | Daurdabla | 10 |
| 18969 | Terpsichore | 22 |
| 18970 | Tupsimati | 22 |
| 18971 | Conqueror | 22 |
| 18972 | Glanzfaust | 22 |
| 18973 | Yagrush | 22 |
| 18974 | Laevateinn | 22 |
| 18975 | Murgleis | 22 |
| 18976 | Vajra | 22 |
| 18977 | Burtgang | 22 |
| 18978 | Liberator | 22 |
| 18979 | Aymur | 22 |
| 18980 | Carnwenhan | 22 |
| 18981 | Gastraphetes | 22 |
| 18982 | Kogarasumaru | 22 |
| 18983 | Nagi | 22 |
| 18984 | Ryunohige | 22 |
| 18985 | Nirvana | 22 |
| 18986 | Tizona | 22 |
| 18987 | Death Penalty | 22 |
| 18988 | Kenkonken | 22 |
| 19001 | Gastraphetes | 2 |
| 19007 | Death Penalty | 2 |
| 19397 | Verethragna | 18 |
| 19398 | Twashtar | 18 |
| 19399 | Almace | 18 |
| 19400 | Caladbolg | 18 |
| 19401 | Farsha | 18 |
| 19402 | Ukonvasara | 18 |
| 19403 | Redemption | 18 |
| 19404 | Rhongomiant | 18 |
| 19405 | Kannagi | 18 |
| 19406 | Masamune | 18 |
| 19407 | Gambanteinn | 18 |
| 19408 | Hvergelmir | 18 |
| 19409 | Gandiva | 20 |
| 19410 | Armageddon | 20 |
| 20753 | Epeolatry | 2 |
| 21070 | Idris | 2 |
| 21485 | Fomalhaut | 2 |
| 22117 | Fail-Not | 2 |

### Armor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 10,240 to 28,671. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x0A | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0 to 51,099. Lower numbers come first when the client sorts items. Each kind of item has its own range; see `sortKey` ranges below. |
| 0x0E | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x10 | `level` | `uint16_t` | Required equipment level. | See [level](#level). |
| 0x12 | `slots` | `uint16_t` | Allowed equipment slots. | See [slots](#slots-bits). |
| 0x14 | `races` | `uint16_t` | Allowed playable races and sexes. | See [races](#races-bits). |
| 0x16 | `padding16` | `uint8_t[2]` | Padding | always 0 |
| 0x18 | `jobs` | `uint32_t` | Allowed jobs. Bit number equals job number. | See [jobs](#jobs-bits). |
| 0x1C | `superior` | `uint8_t` | Required Superior rank. | See [superior](#superior). |
| 0x1D | `padding1D` | `uint8_t[1]` | Padding | always 0 |
| 0x1E | `shieldSize` | `uint16_t` | Going by the values, shield class. | See [shieldSize](#shieldsize). |
| 0x20 | `charges` | `uint8_t` | Maximum item charges. | See [charges](#charges). |
| 0x21 | `castTime` | `uint8_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x22 | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | See [reuseDelay](#reusedelay). |
| 0x24 | `reuseInterval` | `uint32_t` | Interval between item uses. | See [reuseInterval](#reuseinterval). |
| 0x28 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (15 different items). See `firstVersionId` values below. |
| 0x2A | `itemLevel` | `uint8_t` | Displayed item level. | See [itemLevel](#itemlevel). |
| 0x2B | `descriptionMode` | `uint8_t` | Japanese augmentation-text layout. | See [descriptionMode](#descriptionmode). |
| 0x2C | `itemMode` | `uint8_t` | Equipment change to a target-area preview. | See [itemMode](#itemmode). |
| 0x2D | `targetRange` | `uint8_t` | Displayed area-radius index. | See [targetRange](#targetrange). |
| 0x2E | `targetMode` | `uint8_t` | Target-area highlighting. | See [targetMode](#targetmode). |
| 0x2F | `actionType` | `uint8_t` | Target choice and highlighting rule. | See [actionType](#actiontype). |

`sortKey` ranges, leaving out blank records:

| Range | Kind of item | First in the range | Records |
|---|---|---|---|
| 50,001 to 50,099 | Sub | Panzer Shield, Adamas | 658 |
| 50,101 to 50,199 | Head | Hrafn Coronet, Tenryu Somen | 3,064 |
| 50,201 to 50,299 | Body | Hexed Haubert, Hexed Domaru | 3,222 |
| 50,301 to 50,399 | Hands | Myrmex Mittens, Arciten Gauntlets | 2,776 |
| 50,401 to 50,499 | Legs | Enif Cosciales, Adhara Seraweels | 2,780 |
| 50,501 to 50,599 | Feet | Wohpe's Sabots, Ihwa Huaraches | 2,686 |
| 50,601 to 50,699 | Neck | Orunmila's Torque, Lasaia Pendant | 1,070 |
| 50,701 to 50,799 | Waist | Maniacus Sash, Wanion Belt | 912 |
| 50,801 to 50,899 | Back | Engulfer Cape, Zaffre Cape | 876 |
| 50,901 to 50,999 | Left ear + Right ear | Kokou's Earring, Charivari Earring | 1,282 |
| 51,001 to 51,099 | Left ring + Right ring | Lunette Ring, Pernicious Ring | 1,314 |

`firstVersionId` values:

| Item number | First version | Records |
|---|---|---|
| 5768 | Magian Specs. | 2 |
| 14578 | Dancer's Casaque | 4 |
| 15002 | Dancer's Bangles | 4 |
| 15070 | Aegis | 14 |
| 15552 | Albatross Ring | 4 |
| 15553 | Penguin Ring | 4 |
| 15659 | Dancer's Tights | 4 |
| 15746 | Dancer's Toe Shoes | 4 |
| 16138 | Dancer's Tiara | 4 |
| 16192 | Ochain | 10 |
| 27681 | Maxixi Tiara | 4 |
| 27825 | Maxixi Casaque | 4 |
| 27961 | Maxixi Bangles | 4 |
| 28108 | Maxixi Tights | 4 |
| 28241 | Maxixi Toe Shoes | 4 |

### Puppet

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 8,192 to 8,703. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x0A | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 10 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. See `sortKey` values below. |
| 0x0E | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x10 | `slots` | `uint16_t` | Going by the values, automaton part category. | See [slots](#slots-bits). |
| 0x12 | `padding12` | `uint8_t[2]` | Padding | always 0 |
| 0x14 | `elementLoads` | `uint32_t` | Eight 4-bit automaton element loads; low nibble first. | Eight numbers of 0 to 5 packed together, 4 bits each. See the element order below. Example: 0x30 = 3 Ice; 0x500 = 5 Wind. |
| 0x18 | `level` | `uint16_t` | Required equipment level. | See [level](#level). |
| 0x1A | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Head | 64 |
| 1 | Frame | 448 |
| 2 | Fire attachment | 66 |
| 3 | Ice attachment | 64 |
| 4 | Wind attachment | 64 |
| 5 | Earth attachment | 64 |
| 6 | Lightning attachment | 64 |
| 7 | Water attachment | 64 |
| 8 | Light attachment | 64 |
| 9 | Dark attachment | 62 |

Element order: Fire, Ice, Wind, Earth, Lightning, Water, Light, Dark. Each nibble is an integer load.

| Element | Load values |
|---|---|
| Fire | 0, 1, 2, 3, 4, 5 load units. |
| Ice | 0, 1, 2, 3, 4, 5 load units. |
| Wind | 0, 1, 2, 3, 4, 5 load units. |
| Earth | 0, 1, 2, 3, 4, 5 load units. |
| Lightning | 0, 1, 2, 3, 4, 5 load units. |
| Water | 0, 1, 2, 3, 4, 5 load units. |
| Light | 0, 1, 2, 3, 4, 5 load units. |
| Dark | 0, 1, 2, 3, 4, 5 load units. |

These records describe automaton heads, frames and attachments. elementLoads is not a job mask.

### Currency

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 65,535 to 65,535. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x08 | `stack` | `uint16_t` | Stored currency stack word. | See [stack](#stack). |
| 0x0A | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0. See `sortKey` values below. |
| 0x0E | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x10 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x12 | `padding12` | `uint8_t[2]` | Padding | always 0 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Default category value 0. Currency uses the special item number 65535 and bypasses ordinary bag sorting. | 2 |

### InstinctList

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 61,432 to 61,439. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `entryCount` | `uint16_t` | Number of active rows following the table header. | 0 to 127 rows. 0 = empty list. Rows after this count are unused. |
| 0x06 | `padding6` | `uint8_t[2]` | Padding | always 0 |

### MapGroup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 62,976 to 62,995. The number is the item itself; each range belongs to one layout, as in the file list below. |

### Grid

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 28,672 to 29,695. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x0A | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 7,000 to 64,675. Lower numbers come first when the client sorts items. Each kind of item has its own range; see `sortKey` ranges below. |
| 0x0E | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x10 | `castTime` | `uint16_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x12 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x14 | `placement` | `uint8_t[64]` | 64 bytes shared by grid cells, equipment gates and allowed-item bits. | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 14, 15, 16, 17, 18, 20, 21, 22, 24, 28, 31, 32, 33, 34, 35, 58, 63, 66, 74, 96, 99, 111, 120, 123, 192, 199, 206, 210, 218, 224, 226, 238, 240, 248, 249, 252, 254, 255 bytes. |

For tabulas (kinds 22 and 23), cells 0–7 draw Fire, Ice, Wind, Earth, Lightning, Water, Light and Darkness glyphs. Signed −1 is an empty usable cell. Values −128 to −2 block placement. Values 8–127 are usable with no glyph.
For runes (kind 25), byte 0 is the element/class. Negative signed bytes become class 8. Byte 1 selects the shape/category.
For vouchers (kind 24), all 64 bytes form the 512 allowed-rune bits.
For celestites (kind 32), byte 0 is the minimum main-job level. Byte 1 bits 1–6 allow tank, melee, ranged, magic attack, healer and support alter egos. Bits 0 and 7 have no assigned role.

| Bit | Mask | Meaning | Celestite records with bit set |
|---|---|---|---|
| 0 | `0x01` | No assigned role | 0 |
| 1 | `0x02` | Tank alter egos | 38 |
| 2 | `0x04` | Melee alter egos | 38 |
| 3 | `0x08` | Ranged alter egos | 38 |
| 4 | `0x10` | Magic attack alter egos | 38 |
| 5 | `0x20` | Healer alter egos | 38 |
| 6 | `0x40` | Support alter egos | 38 |
| 7 | `0x80` | No assigned role | 38 |

Example: the current-format celestite role byte `0xfe` = `0x2 + 0x4 + 0x8 + 0x10 + 0x20 + 0x40 + 0x80`: tank alter egos, melee alter egos, ranged alter egos, magic attack alter egos, healer alter egos, support alter egos, no assigned role.

Example: voucher bit 0 is byte 0, mask `0x1`, and permits Maze Rune item 28800.

For a grid shape, read the first 25 placement bytes as signed cells in a 5 × 5 grid.
Values below −1 mark blocked cells; cell index i maps to occupied-mask bit 24 − i.
For an allowed-item mask, bit n permits item 28800 + n; byte n/8 holds bit n%8.
Storage-slip contents come from [event scripts](ZoneEvents.md), rather than this 64-byte area.
The following counts cover every placement byte, including records using other layouts. Each listed bit has the stated count. Bit n is byte n/8, mask `1 << (n % 8)`; in a voucher it allows Maze Rune item 28800 + n.

| Bit numbers | Records with each bit set |
|---|---|
| 0 | 1,068 |
| 1 | 1,084 |
| 2 | 1,040 |
| 3–4, 7 | 920 |
| 5–6 | 960 |
| 8 | 312 |
| 9 | 364 |
| 10 | 284 |
| 11 | 246 |
| 12–13 | 166 |
| 14–15 | 170 |
| 16 | 148 |
| 17 | 156 |
| 18 | 150 |
| 19 | 146 |
| 20 | 140 |
| 21, 93, 100, 105 | 136 |
| 22–23, 26, 29–31, 73, 75, 77–78, 98, 108 | 130 |
| 24, 33, 35, 101, 107 | 134 |
| 25, 28, 36, 99 | 132 |
| 27, 74, 76, 81 | 128 |
| 32, 42, 70–72, 79, 82, 89–90, 97, 106, 109–110, 113 | 126 |
| 34, 102–103 | 138 |
| 37–41, 43–45, 80, 83–87, 91–92, 94–95, 111, 114–118 | 122 |
| 46–47, 49, 56, 59–63, 65, 67–69, 119, 122–127, 129, 137–143, 145, 161–170, 177, 179–184, 186–191, 195–199 | 120 |
| 48 | 108 |
| 50, 57–58, 66, 121, 146, 153–159, 178, 185, 193–194 | 124 |
| 51–55, 104, 120, 128, 130–136, 147–152, 160, 171–176, 192 | 116 |
| 64, 144 | 112 |
| 88, 112 | 118 |
| 96 | 114 |
| 200–511 | 0 |

`sortKey` ranges, leaving out blank records:

| Range | Kind of item | First in the range | Records |
|---|---|---|---|
| 7,000 to 7,002 | Tabulas | Maze Tabula M01, Maze Tabula M02 | 6 |
| 7,032 to 7,034 | Rune tabulas | Maze Tabula R01, Maze Tabula R02 | 6 |
| 7,064 to 7,072 | Vouchers | Maze Voucher 01, Maze Voucher 02 | 18 |
| 7,128 to 7,246 | Runes | Maze Rune 001, Maze Rune 002 | 200 |
| 7,753 to 7,780 | Celestite and similar | Celestite (Acc.), Celestite (Evasion) | 38 |
| 8,009 to 8,023 | General items | ▼, ◆ | 54 |
| 64,640 to 64,672 | Storage slips | Storage Slip 01, Storage Slip 02 | 66 |

### Species

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 61,440 to 61,951. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `speciesNumber` | `uint32_t` | Species number: `itemId` - 61440. | 0 to 511; step 1. |
| 0x08 | `displayName` | `char[32]` | Fixed internal species label, NUL-terminated and zero-filled. | 1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14 bytes before NUL. 127 distinct NUL-terminated byte strings; zero-filled. |
| 0x28 | `kind` | `uint16_t` | Species family. | See [kind](#species-families). |
| 0x2A | `levelIndex` | `uint16_t` | Species level-table index. | 0 to 255; step 1; 256 distinct values. |
| 0x2C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0 to 190. Lower numbers come first in the species list; related species are next to each other. 0 = Belladonna, Yztarg and blank records. |
| 0x2E | `copiedWords` | `uint16_t[2]` | Stored species metadata; the client never reads it after copying the item history. Values are 0, 1 and 2. | See [word 0](#species-copiedwords0) and [word 1](#species-copiedwords1). |
| 0x32 | `padding32` | `uint8_t[2]` | Padding | always 0 |
| 0x34 | `abilities` | `uint32_t[16]` | Sixteen packed species ability entries. | 0 to 4294905477; step 1; 1147 distinct values. |

### Instinct

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 29,696 to 30,719. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x0A | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 4 to 999. Lower numbers come first. Each species has three numbers in a row (Rabbit Instinct I, II and III are 4, 5 and 6); job instincts end at 800; 999 = blank record. |
| 0x0E | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x10 | `level` | `uint16_t` | Required equipment level. | See [level](#level). |
| 0x12 | `slots` | `uint16_t` | Allowed equipment slots. | See [slots](#slots-bits). |
| 0x14 | `races` | `uint16_t` | Allowed playable races and sexes. | See [races](#races-bits). |
| 0x16 | `padding16` | `uint8_t[2]` | Padding | always 0 |
| 0x18 | `jobs` | `uint32_t` | Allowed jobs. Bit number equals job number. | See [jobs](#jobs-bits). |
| 0x1C | `cost` | `uint16_t` | Monstrosity instinct cost. | 1 to 30 = points the instinct uses up when equipped: 2 to 8 for most first and second instincts, 15 for job instincts. 255 = blank record. |
| 0x1E | `charges` | `uint8_t` | Maximum item charges. | See [charges](#charges). |
| 0x1F | `castTime` | `uint8_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x20 | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | See [reuseDelay](#reusedelay). |
| 0x22 | `padding22` | `uint8_t[2]` | Padding | always 0 |
| 0x24 | `reuseInterval` | `uint32_t` | Interval between item uses. | See [reuseInterval](#reuseinterval). |
| 0x28 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x2A | `padding2A` | `uint8_t[2]` | Padding | always 0 |

### Objective

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 57,344 to 61,431. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `attributes` | `uint32_t` | Going by the values, this is date-like update metadata, not an objective deadline. The client copies it into item history without using it to choose text, rewards or availability. | See [attributes](#objective-attributes). |
| 0x08 | `repeatable` | `uint32_t` | Repeatability word used by objective menus. | See [repeatable](#objective-repeatable). |
| 0x0C | `requiredCount` | `int32_t` | Progress needed to complete the objective. | 0 to 500,000. How many times to do the task; 0 = blank record, or no count is shown. Most common: 1 (First Step Forward), 5 (Harvesting: East Ronfaure), 10 (Deal 10-20 Damage). All values: 0, 1, 2, 3, 4, 5, 9, 10, 12, 15, 20, 30, 50, 75, 80, 100, 150, 180, 200, 250, 300, 500, 600, 750, 1000, 1200, 1800, 2000, 2500, 2700, 3600, 5000, 5400, 7200, 10000, 20000, 30000, 100000, 200000, 300000, 500000. |
| 0x10 | `sparks` | `int32_t` | Sparks of Eminence reward. | 0 to 9,999. Sparks of Eminence given; 0 = none. Most common: 100 (First Step Forward), 300 (Deal 10-20 Damage), 500 (Weapon Skills I). All values: 0, 1, 3, 10, 11, 12, 13, 14, 15, 16, 17, 50, 60, 70, 80, 100, 110, 120, 130, 150, 160, 170, 180, 200, 250, 300, 400, 500, 750, 1000, 1250, 1500, 1750, 2000, 2250, 3000, 5000, 7388, 9999. |
| 0x14 | `experience` | `int32_t` | Experience reward. | 0 to 37,339. Experience points given; 0 = none. Most common: 300 (First Step Forward), 500 (Vanquish One Enemy), 2,500 (Deal 10-20 Damage). |
| 0x18 | `capacityPoints` | `int32_t` | Capacity point reward. | 0 to 30,000. Capacity points given; 0 = none. Most common: 100 (Conflict: Rala Waterways I), 1,000 (Subjugation: Valkurm Imperator (UC)), 5,000 (Subjugation: Putraxia). All values: 0, 1, 100, 150, 200, 300, 500, 600, 700, 800, 900, 1000, 1100, 1200, 1250, 1300, 1400, 1500, 1600, 1700, 1800, 1900, 2000, 2100, 2200, 2300, 2400, 2500, 2600, 2700, 2800, 2900, 3000, 3100, 3200, 3300, 3400, 3500, 3600, 3700, 3800, 3900, 4000, 4100, 4200, 4300, 4400, 4500, 4600, 4700, 4800, 4900, 5000, 5100, 5200, 10000, 30000. |
| 0x1C | `accolades` | `int32_t` | Unity accolade reward. | 0 to 1,000. Unity accolades given; 0 = none. Most common: 5 (Conflict: West Ronfaure), 30 (Harvesting: Ceizak Battlegrounds II), 500 (Van. Beasts w. Magic A (UC)). All values: 0, 1, 5, 6, 7, 8, 10, 11, 12, 13, 16, 17, 18, 20, 25, 30, 50, 100, 200, 300, 400, 500, 1000. |

### ResourceMenu

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 61,952 to 62,975. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `entryCount` | `uint16_t` | Number of active rows following the table header. | 0 to 27 rows. 0 = empty list. Rows after this count are unused. |
| 0x06 | `padding6` | `uint8_t[2]` | Padding | always 0 |

### GuideEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 63,024 to 63,263. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `entryCode` | `uint8_t` | Guide entry code passed to its child menu. | 0 to 239; equals `itemId` - 63024. |
| 0x05 | `pageCount` | `uint8_t` | Number of pages passed to the guide child menu. | 0 = blank entry; 1 to 3 = number of pages. |
| 0x06 | `padding6` | `uint8_t[2]` | Padding | always 0 |

### GuideList

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 63,008 to 63,023. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `category` | `uint8_t` | Stored guide-category byte; the client never reads it after copying the item history. Values run from 0 through 6. | 7 values: 0, 1, 2, 3, 4, 5, 6. See `category` values below. |
| 0x05 | `padding5` | `uint8_t[1]` | Padding | always 0 |
| 0x06 | `characterCount` | `uint16_t` | Number of valid character IDs in characters. | 0, 4, 7, 11, 14, 56. Number of entries in the list; 0 = empty list. |
| 0x08 | `characters` | `uint32_t[64]` | Guide-entry resource IDs; remaining entries are zero. | 0 to 63208; step 1; 104 distinct values. |

`category` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Going by the values, empty list | 20 |
| 1 | Going by the values, Basics | 2 |
| 2 | Going by the values, Growing Your Character | 2 |
| 3 | Going by the values, Story Content | 2 |
| 4 | Going by the values, Early Content | 2 |
| 5 | Going by the values, Intermediate Content | 2 |
| 6 | Going by the values, Advanced Content | 2 |

### GridLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 28,672 to 29,695. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x08 | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 7,000 to 64,671. Lower numbers come first when the client sorts items. Each kind of item has its own range; see [Grid](#grid). |
| 0x0C | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x0E | `castTime` | `uint16_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x10 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x12 | `padding12` | `uint8_t[2]` | Padding | always 0 |
| 0x14 | `placement` | `uint8_t[64]` | 64 bytes shared by grid cells, equipment gates and allowed-item bits. | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 14, 15, 16, 17, 18, 24, 31, 32, 58, 63, 66, 74, 96, 111, 120, 123, 192, 199, 206, 210, 218, 224, 226, 238, 240, 248, 249, 252, 254, 255 bytes. |

For tabulas (kinds 22 and 23), cells 0–7 draw Fire, Ice, Wind, Earth, Lightning, Water, Light and Darkness glyphs. Signed −1 is an empty usable cell. Values −128 to −2 block placement. Values 8–127 are usable with no glyph.
For runes (kind 25), byte 0 is the element/class. Negative signed bytes become class 8. Byte 1 selects the shape/category.
For vouchers (kind 24), all 64 bytes form the 512 allowed-rune bits.
For celestites (kind 32), byte 0 is the minimum main-job level. Byte 1 bits 1–6 allow tank, melee, ranged, magic attack, healer and support alter egos. Bits 0 and 7 have no assigned role.

| Bit | Mask | Meaning | Celestite records with bit set |
|---|---|---|---|
| 0 | `0x01` | No assigned role | 0 |
| 1 | `0x02` | Tank alter egos | 0 |
| 2 | `0x04` | Melee alter egos | 0 |
| 3 | `0x08` | Ranged alter egos | 0 |
| 4 | `0x10` | Magic attack alter egos | 0 |
| 5 | `0x20` | Healer alter egos | 0 |
| 6 | `0x40` | Support alter egos | 0 |
| 7 | `0x80` | No assigned role | 0 |

Example: the current-format celestite role byte `0xfe` = `0x2 + 0x4 + 0x8 + 0x10 + 0x20 + 0x40 + 0x80`: tank alter egos, melee alter egos, ranged alter egos, magic attack alter egos, healer alter egos, support alter egos, no assigned role.

Example: voucher bit 0 is byte 0, mask `0x1`, and permits Maze Rune item 28800.

For a grid shape, read the first 25 placement bytes as signed cells in a 5 × 5 grid.
Values below −1 mark blocked cells; cell index i maps to occupied-mask bit 24 − i.
For an allowed-item mask, bit n permits item 28800 + n; byte n/8 holds bit n%8.
Storage-slip contents come from [event scripts](ZoneEvents.md), rather than this 64-byte area.
The following counts cover every placement byte, including records using other layouts. Each listed bit has the stated count. Bit n is byte n/8, mask `1 << (n % 8)`; in a voucher it allows Maze Rune item 28800 + n.

| Bit numbers | Records with each bit set |
|---|---|
| 0 | 1,030 |
| 1 | 1,046 |
| 2 | 1,040 |
| 3–4, 7 | 920 |
| 5–6 | 922 |
| 8 | 312 |
| 9 | 326 |
| 10 | 246 |
| 11 | 208 |
| 12–13, 74, 76, 81 | 128 |
| 14–15, 36, 99 | 132 |
| 16, 20–25, 28–31, 73, 75, 77–78, 98, 108 | 130 |
| 17, 34, 102–103 | 138 |
| 18–19, 33, 35, 101, 107 | 134 |
| 26–27, 32, 42, 70–72, 79, 82, 89–90, 97, 106, 109–110, 113 | 126 |
| 37–41, 43–45, 80, 83–87, 91–92, 94–95, 111, 114–118 | 122 |
| 46–47, 49, 56, 59–63, 65, 67–69, 119, 122–127, 129, 137–143, 145, 161–170, 177, 179–184, 186–191, 195–199 | 120 |
| 48 | 108 |
| 50, 57–58, 66, 121, 146, 153–159, 178, 185, 193–194 | 124 |
| 51–55, 104, 120, 128, 130–136, 147–152, 160, 171–176, 192 | 116 |
| 64, 144 | 112 |
| 88, 112 | 118 |
| 93, 100, 105 | 136 |
| 96 | 114 |
| 200–511 | 0 |

### ArmorLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 10,240 to 28,671. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x08 | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0 to 51,099. Lower numbers come first when the client sorts items. Each kind of item has its own range; see [Armor](#armor). |
| 0x0C | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x0E | `level` | `uint16_t` | Required equipment level. | See [level](#level). |
| 0x10 | `slots` | `uint16_t` | Allowed equipment slots. | See [slots](#slots-bits). |
| 0x12 | `races` | `uint16_t` | Allowed playable races and sexes. | See [races](#races-bits). |
| 0x14 | `jobs` | `uint32_t` | Allowed jobs. Bit number equals job number. | See [jobs](#jobs-bits). |
| 0x18 | `shieldSize` | `uint16_t` | Going by the values, shield class. | See [shieldSize](#shieldsize). |
| 0x1A | `charges` | `uint8_t` | Maximum item charges. | See [charges](#charges). |
| 0x1B | `castTime` | `uint8_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x1C | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | See [reuseDelay](#reusedelay). |
| 0x1E | `padding1E` | `uint8_t[2]` | Padding | always 0 |
| 0x20 | `reuseInterval` | `uint32_t` | Interval between item uses. | See [reuseInterval](#reuseinterval). |
| 0x24 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (15 different items). Read it as in [Armor](#armor). |
| 0x26 | `itemLevel` | `uint8_t` | Displayed item level. | See [itemLevel](#itemlevel). |
| 0x27 | `descriptionMode` | `uint8_t` | Japanese augmentation-text layout. | See [descriptionMode](#descriptionmode). |

### SpeciesLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 61,440 to 61,951. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `speciesNumber` | `uint16_t` | Species number: `itemId` - 61440. | 0 to 511; step 1. |
| 0x06 | `displayName` | `char[32]` | Fixed internal species label, NUL-terminated and zero-filled. | 1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14 bytes before NUL. 127 distinct NUL-terminated byte strings; zero-filled. |
| 0x26 | `kind` | `uint16_t` | Species family. | See [kind](#species-families). |
| 0x28 | `levelIndex` | `uint16_t` | Species level-table index. | 0 to 255; step 1; 256 distinct values. |
| 0x2A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0 to 190. Lower numbers come first in the species list; related species are next to each other. 0 = Belladonna, Yztarg and blank records. |
| 0x2C | `copiedWords` | `uint16_t[2]` | Stored species metadata; the client never reads it after copying the item history. Values are 0, 1 and 2. | See [word 0](#species-copiedwords0) and [word 1](#species-copiedwords1). |
| 0x30 | `abilities` | `uint32_t[16]` | Sixteen packed species ability entries. | 0 to 4294905477; step 1; 1162 distinct values. |

### InstinctLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 29,696 to 30,719. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x08 | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 4 to 999. Lower numbers come first. Each species has three numbers in a row (Rabbit Instinct I, II and III are 4, 5 and 6); job instincts end at 800; 999 = blank record. |
| 0x0C | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x0E | `level` | `uint16_t` | Required equipment level. | See [level](#level). |
| 0x10 | `slots` | `uint16_t` | Allowed equipment slots. | See [slots](#slots-bits). |
| 0x12 | `races` | `uint16_t` | Allowed playable races and sexes. | See [races](#races-bits). |
| 0x14 | `jobs` | `uint32_t` | Allowed jobs. Bit number equals job number. | See [jobs](#jobs-bits). |
| 0x18 | `cost` | `uint16_t` | Monstrosity instinct cost. | 1 to 30 = points the instinct uses up when equipped: 2 to 8 for most first and second instincts, 15 for job instincts. 255 = blank record. |
| 0x1A | `charges` | `uint8_t` | Maximum item charges. | See [charges](#charges). |
| 0x1B | `castTime` | `uint8_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x1C | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | See [reuseDelay](#reusedelay). |
| 0x1E | `padding1E` | `uint8_t[2]` | Padding | always 0 |
| 0x20 | `reuseInterval` | `uint32_t` | Interval between item uses. | See [reuseInterval](#reuseinterval). |
| 0x24 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x26 | `padding26` | `uint8_t[2]` | Padding | always 0 |

### GeneralLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 0 to 10,239. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x08 | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 3 values: 100, 200, 65000. See `sortKey` values below. |
| 0x0C | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x0E | `element` | `uint16_t` | Element glyph. | See [element](#element). |
| 0x10 | `storage` | `uint16_t` | Storage spaces supplied by a furnishing. | Number of Mog House storage slots the furnishing adds; 0 = none. Items that are not furnishings store 0 or 1, which has no effect. Read it as in [General](#general). |
| 0x12 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (7 different items). Read it as in [General](#general). |
| 0x14 | `padding14` | `uint8_t[1]` | Padding | always 0 |
| 0x15 | `learnedKind` | `uint8_t` | Learned spell, command or owned attachment check. | See [learnedKind](#learnedkind). |
| 0x16 | `learnedId` | `uint16_t` | Number of the learned resource. | 0 to 232. 0 with learnedKind 1 finds the spell by item name; otherwise the ID selects the spell, command or attachment. With `learnedKind` 3 it is an automaton attachment number. |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 100 | Chest, coffer and dungeon keys | 138 |
| 200 | Other usable items | 48 |
| 65000 | Everything else | 11,078 |

### ObjectiveLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 57,344 to 61,431. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `attributes` | `uint32_t` | Going by the values, this is date-like update metadata, not an objective deadline. The client copies it into item history without using it to choose text, rewards or availability. | See [attributes](#objective-attributes). |
| 0x08 | `repeatable` | `uint32_t` | Repeatability word used by objective menus. | See [repeatable](#objective-repeatable). |
| 0x0C | `requiredCount` | `int32_t` | Progress needed to complete the objective. | 0 to 300,000. How many times to do the task; 0 = blank record, or no count is shown. Most common: 1 (First Step Forward), 5 (Harvesting: East Ronfaure), 10 (Deal 10-20 Damage). All values: 0, 1, 3, 5, 10, 15, 20, 30, 50, 100, 150, 200, 250, 300, 500, 750, 1000, 2000, 5000, 10000, 20000, 30000, 100000, 200000, 300000. |
| 0x10 | `sparks` | `int32_t` | Sparks of Eminence reward. | 0 to 5,000. Sparks of Eminence given; 0 = none. Most common: 100 (First Step Forward), 250 (Subjugation: Jaggedy-Eared Jack), 500 (Weapon Skills I). All values: 0, 3, 10, 11, 12, 13, 14, 15, 16, 17, 50, 60, 70, 80, 100, 110, 120, 130, 150, 160, 170, 200, 250, 300, 500, 1000, 2000, 3000, 5000. |
| 0x14 | `experience` | `int32_t` | Experience reward. | 0 to 10,000. Experience points given; 0 = none. Most common: 300 (First Step Forward), 500 (Vanquish One Enemy), 2,500 (Deal 10-20 Damage). All values: 0, 10, 100, 150, 200, 250, 300, 500, 550, 600, 650, 700, 750, 800, 850, 900, 1000, 1500, 2500, 5000, 6000, 7000, 10000. |
| 0x18 | `capacityPoints` | `int32_t` | Capacity point reward. | 0 to 1,250. Capacity points given; 0 = none. Most common: 100 (Conflict: Rala Waterways I), 1,250 (Lair Reives: Ceizak Battlegrounds). All values: 0, 100, 1250. |

### ResourceMenuLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 61,952 to 62,975. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `entryCount` | `uint16_t` | Number of active rows following the table header. | 0 to 27 rows. 0 = empty list. Rows after this count are unused. |
| 0x06 | `padding6` | `uint8_t[2]` | Padding | always 0 |

### UsableLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 4,096 to 8,191. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x08 | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 4 values: 0, 1, 200, 65000. See `sortKey` values below. |
| 0x0C | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x0E | `castTime` | `uint16_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x10 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (32 different items). Read it as in [Usable](#usable). |
| 0x12 | `padding12` | `uint8_t[1]` | Padding | always 0 |
| 0x13 | `learnedKind` | `uint8_t` | Learned spell, command or owned attachment check. | See [learnedKind](#learnedkind). |
| 0x14 | `learnedId` | `uint16_t` | Number of the learned resource. | 0 to 840. 0 with learnedKind 1 finds the spell by item name; otherwise the ID selects the spell, command or attachment. With `learnedKind` 1 it is a spell number; with 2 an ability number; with 3 an automaton attachment number. |
| 0x16 | `targetRange` | `uint8_t` | Displayed area-radius index. | See [targetRange](#targetrange). |
| 0x17 | `targetMode` | `uint8_t` | Target-area highlighting. | See [targetMode](#targetmode). |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Crystals | 32 |
| 1 | Crystal clusters | 16 |
| 200 | Other usable items | 8,138 |
| 65000 | Everything else | 6 |

### WeaponLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 16,384 to 21,503. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x08 | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 9,845 to 65,099. Lower numbers come first when the client sorts items. Each kind of item has its own range; see [Weapon](#weapon). |
| 0x0C | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x0E | `level` | `uint16_t` | Required equipment level. | See [level](#level). |
| 0x10 | `slots` | `uint16_t` | Allowed equipment slots. | See [slots](#slots-bits). |
| 0x12 | `races` | `uint16_t` | Allowed playable races and sexes. | See [races](#races-bits). |
| 0x14 | `jobs` | `uint32_t` | Allowed jobs. Bit number equals job number. | See [jobs](#jobs-bits). |
| 0x18 | `damage` | `uint16_t` | Weapon damage. | 0 to 7,996. 0 = no damage value. Real weapons go up to 403. Pet food, automaton oils and pet broths hold larger numbers, which are not weapon damage. |
| 0x1A | `delay` | `uint16_t` | Weapon attack delay. | 0 to 65,506, in 1/60 second: 240 is 4 seconds between attacks. 0 = no delay value. 999 fills the field on items that never attack, such as animators and sachets. Pet broths hold 2,195 to 2,295, which are not delays. Sword Strap holds 65,506, which is −30 as a signed number; its description says weapon delay −3%. |
| 0x1C | `damagePerSecond` | `uint16_t` | Stored damage-rate metadata; the client never displays or tests it after the item-history copy. The item window displays damage and delay separately. | 0 to 63,529, in hundredths: 1,250 means 12.5 damage per second. 0 = no damage or delay. |
| 0x1E | `skill` | `uint16_t` | Weapon family. | See [skill](#skill). |
| 0x20 | `motion` | `uint8_t` | Offset used to choose an animation. | See [motion](#motion). |
| 0x21 | `padding21` | `uint8_t[3]` | Padding | always 0 |
| 0x24 | `charges` | `uint8_t` | Maximum item charges. | See [charges](#charges). |
| 0x25 | `castTime` | `uint8_t` | Time used by item casting. | See [castTime](#casttime). |
| 0x26 | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | See [reuseDelay](#reusedelay). |
| 0x28 | `reuseInterval` | `uint32_t` | Interval between item uses. | See [reuseInterval](#reuseinterval). |
| 0x2C | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (50 different items). Read it as in [Weapon](#weapon). |
| 0x2E | `itemLevel` | `uint8_t` | Displayed item level. | See [itemLevel](#itemlevel). |
| 0x2F | `descriptionMode` | `uint8_t` | Japanese augmentation-text layout. | See [descriptionMode](#descriptionmode). |

### PuppetLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 8,192 to 8,703. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | See [stack](#stack). |
| 0x08 | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 10 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. See `sortKey` values below. |
| 0x0C | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x0E | `slots` | `uint16_t` | Going by the values, automaton part category. | See [slots](#slots-bits). |
| 0x10 | `elementLoads` | `uint32_t` | Eight 4-bit automaton element loads; low nibble first. | Eight numbers of 0 to 5 packed together, 4 bits each. See the element order below. Example: 0x30 = 3 Ice; 0x500 = 5 Wind. |
| 0x14 | `level` | `uint16_t` | Required equipment level. | See [level](#level). |
| 0x16 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Head | 64 |
| 1 | Frame | 448 |
| 2 | Fire attachment | 66 |
| 3 | Ice attachment | 64 |
| 4 | Wind attachment | 64 |
| 5 | Earth attachment | 64 |
| 6 | Lightning attachment | 64 |
| 7 | Water attachment | 64 |
| 8 | Light attachment | 64 |
| 9 | Dark attachment | 62 |

Element order: Fire, Ice, Wind, Earth, Lightning, Water, Light, Dark. Each nibble is an integer load.

| Element | Load values |
|---|---|
| Fire | 0, 1, 2, 3, 4 load units. |
| Ice | 0, 1, 2, 3, 4 load units. |
| Wind | 0, 1, 2, 3, 4 load units. |
| Earth | 0, 1, 2, 3, 4 load units. |
| Lightning | 0, 1, 2, 3, 4 load units. |
| Water | 0, 1, 2, 3 load units. |
| Light | 0, 1, 2, 3 load units. |
| Dark | 0, 1, 2, 3, 4 load units. |

These records describe automaton heads, frames and attachments. elementLoads is not a job mask.

### CurrencyLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 65,535 to 65,535. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties. Each bit has its own rule. | See [flags](#flags-bits). |
| 0x06 | `stack` | `uint16_t` | Stored currency stack word. | See [stack](#stack). |
| 0x08 | `kind` | `uint16_t` | Item kind. | See [kind](#kind). |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0. See `sortKey` values below. |
| 0x0C | `targets` | `uint16_t` | Allowed targets. | See [targets](#targets-bits). |
| 0x0E | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Default category value 0. Currency uses the special item number 65535 and bypasses ordinary bag sorting. | 2 |

### PackedRowHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `fieldCount` | `uint16_t` | Number of 8-byte directory entries following this 4-byte header. | 1, 2, 3, 5, 6, 7, 9, 10 fields. |
| 0x02 | `padding` | `uint16_t` | Padding | always 0 |

### PackedField

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset` | `uint32_t` | Byte offset from the start of PackedRowHeader to a payload. | 12 to 596 bytes; step 4; 137 distinct values. |
| 0x04 | `type` | `uint32_t` | Payload representation. | 0, 1. |

| Value | Meaning | Records |
|---|---|---|
| 0 | Text | 494,974 |
| 1 | Integer | 259,272 |

### TextPayloadHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `kind` | `uint16_t` | Text representation accepted by the text accessor. | 1. |
| 0x02 | `padding` | `uint8_t[26]` | Padding | always 0 |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| header + 0x1C | `text` | `char[]` | NUL-terminated game text; Shift-JIS with game control bytes. | 0 to 346 bytes before NUL; step 1; 334 distinct values. 254,140 distinct byte strings; zero-filled unused space. |

### IntegerPayload

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `value` | `uint32_t` | Integer selected by the directory entry. | 0, 1, 2, 3, 4, 5, 6, 7. |

Ordinary Japanese rows use field 0 for the name and field 1 for the description.
English rows use fields 0–4: display name, grammar kind, singular name, plural name and description.
German rows use eight name/grammar fields, then the description. Field 1 selects a combined noun.
German fields 2–4 hold first gender, first category and first text; fields 5–7 hold the second group.
French rows use fields 0–5: display name, noun gender, elision flag, singular name, plural name and description.
Objective records append a second description field. Species records instead contain one text field.

See the grammar tables in [What the numbers mean](#what-the-numbers-mean).

### IconHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `format` | `uint8_t` | Texture mode byte: bit 7 enables the trailing compression-tag path; bits 4–6 select the texture mode. | See [format](#icon-format-bits). |
| 0x01 | `name` | `char[16]` | 16-byte texture-cache key, padded with spaces; not a NUL-terminated filename. | 13,617 distinct 16-byte keys; space-padded ASCII. |
| 0x11 | `headerSize` | `uint32_t` | Size of the bitmap-style header after the key. | 40. |
| 0x15 | `width` | `uint32_t` | Image width. | 32 pixels. |
| 0x19 | `height` | `uint32_t` | Image height. | 32 pixels. |
| 0x1D | `planes` | `uint16_t` | Bitmap plane count. | 1. |
| 0x1F | `bitCount` | `uint16_t` | Bits per source pixel; 8 uses palette indices and 32 stores direct color. | See [bitCount](#icon-source-color-depth). |
| 0x21 | `compression` | `uint32_t` | Bitmap compression word. | 0. |
| 0x25 | `imageSize` | `uint32_t` | Bitmap image-size metadata; always 0 here. The client never reads this word; image dimensions, color depth and output format determine the texture. | 0. |
| 0x29 | `xPixelsPerMeter` | `uint32_t` | Bitmap horizontal print-density metadata; always 0 here. The client never reads this word; image dimensions, color depth and output format determine the texture. | 0. |
| 0x2D | `yPixelsPerMeter` | `uint32_t` | Bitmap vertical print-density metadata; always 0 here. The client never reads this word; image dimensions, color depth and output format determine the texture. | 0. |
| 0x31 | `colorsUsed` | `uint32_t` | Bitmap palette-count metadata; always 0 here. The client never reads this word; image dimensions, color depth and output format determine the texture. | 0. |
| 0x35 | `outputFormat` | `uint32_t` | Output color depth; also sets palette entry size. | See [outputFormat](#icon-output-color-depth). |

Palette entries follow the 57-byte icon header for 8-bit images: 256 entries of four bytes each.
Pixel bytes follow the palette, or immediately follow the header for 32-bit images.
Image length equals 57 + palette bytes + width × height × bitsPerPixel / 8 in every image.
The last bitmap word is output color depth, rather than a count of important colors.
Palette and direct-color bytes range from 0 to 255 in the files. Each palette entry occupies four bytes.

### IconLength and RecordEnd

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x280 | `bytes` | `uint32_t` | Length of the following icon image; only icon-bearing layouts have this field. | 2105 bytes. |
| stride − 1 | `marker` | `uint8_t` | Record-ready marker. | 255. |

### InstinctEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `instinctId` | `uint16_t` | Instinct item number; 0 in inactive slots. | 0 to 30559; step 1; 865 distinct values. |
| 0x02 | `level` | `uint16_t` | Species level required to unlock this instinct; 255 in inactive slots. | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 14, 15, 16, 20, 30, 255. |

### MenuEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `selectionKey` | `uint16_t` | Resource record number returned by selection. | 0 to 62132; step 1; 1637 distinct values. |
| 0x02 | `rowWord` | `uint16_t` | Zero in menu rows. List selection does not test this word. The alternate 25-byte placement-mask view includes these bytes in the first two rows. | Always 0. |
| 0x04 | `conditions` | `uint32_t[4]` | Four conditions; all must pass. High byte is operation; low 24 bits hold operands. | 0 to 117440523; step 1; 517 distinct values. |

See [condition kinds](#condition-kinds).

Condition 1 stores quest flag + 0x2000 in the low word.
Condition 2 uses the low 24 bits as a job mask; bit 0 names Warrior, through bit 21 for Rune Fencer.
Condition 3 stores level in byte 0 and job in byte 1. Condition 4 stores zone in the low word.
Condition 5 stores threshold in the low word and skill index in byte 2.
Condition 6 stores expected state in byte 0 and index in byte 1.
Condition 7 stores a nonzero Unity faction in byte 0.
Condition 8 stores a nonzero level threshold in byte 0; it passes if any job level is at most that threshold.
The client accepts all nine condition kinds above; four have no occurrences in the files.

### MapEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `id` | `uint16_t` | Marker identifier within its kind. | 0 to 639; step 1; 640 distinct values. |
| 0x02 | `kind` | `uint16_t` | Marker image and availability rule. | See [kind](#map-marker-kinds). |
| 0x04 | `zone` | `uint16_t` | Zone containing this marker. | 0 to 291; step 1; 162 distinct values. |
| 0x06 | `cell` | `uint8_t` | Map cell within the zone. | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 15, 16, 18. |
| 0x07 | `availabilityIndex` | `uint8_t` | Index used by marker availability rules. | 0 to 121; step 1; 122 distinct values. |
| 0x08 | `worldX` | `int32_t` | World X coordinate in 1/1000 world units. | -984000 to 1060000; step 1; 442 distinct values. |
| 0x0C | `worldZ` | `int32_t` | World Z coordinate in 1/1000 world units. | -866000 to 827000; step 1; 411 distinct values. |
| 0x10 | `tail` | `int32_t` | Stored marker metadata; the client swaps and copies this word but never uses it to place or draw the marker. Values range from -513000 to 120000. | −513,000 to 120,000; 267 distinct values. |

availabilityIndex selects the visited/unlocked bit for kinds 0, 1, 2, 3, 9 and 10. Other kinds display as available.

### SpeciesAbility

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `abilityId` | `uint16_t` | 0 means no ability; nonzero values become command ID abilityId + 0x600. | 0 to 3717; step 1; 1234 distinct values. |
| 0x02 | `learnLevel` | `uint8_t` | Going by the values, learning-level metadata. | See [learnLevel](#learnlevel). |
| 0x03 | `modeMask` | `uint8_t` | Allowed actor resource forms. | See [modeMask](#ability-modemask-bits). |

Read each abilities word as SpeciesAbility. Values count ability entries, rather than species records.

### Target display fields

See [targetRange](#targetrange), [targetMode](#targetmode), [actionType](#actiontype) and [descriptionMode](#descriptionmode).

### Files by language and item range

| File ID | Language | Layout | Record bytes | Stored IDs, inclusive | Records |
|---|---|---|---|---|---|
| 4 | Japanese | General | 5120 | 0 to 4095 | 4,096 |
| 5 | Japanese | Usable | 5120 | 4096 to 8191 | 4,096 |
| 6 | Japanese | Weapon | 5120 | 16384 to 23039 | 6,656 |
| 7 | Japanese | Armor | 5120 | 10240 to 16383 | 6,144 |
| 8 | Japanese | Puppet | 5120 | 8192 to 8703 | 512 |
| 9 | Japanese | Currency | 5120 | 65535; fifteen empty slots | 16 |
| 73 | English | General | 5120 | 0 to 4095 | 4,096 |
| 74 | English | Usable | 5120 | 4096 to 8191 | 4,096 |
| 75 | English | Weapon | 5120 | 16384 to 23039 | 6,656 |
| 76 | English | Armor | 5120 | 10240 to 16383 | 6,144 |
| 77 | English | Puppet | 5120 | 8192 to 8703 | 512 |
| 91 | English | Currency | 5120 | 65535; fifteen empty slots | 16 |
| 95 | Shared | InstinctList | 5120 | 61432 to 61439 | 8 |
| 55504 | Shared | MapGroup | 5120 | 62976 to 62995 | 20 |
| 55547 | Japanese | Grid | 5120 | 28672 to 29695 | 1,024 |
| 55548 | Japanese | Armor | 5120 | 23040 to 28671 | 5,632 |
| 55549 | Japanese | Species | 5120 | 61440 to 61951 | 512 |
| 55550 | Japanese | Instinct | 5120 | 29696 to 30719 | 1,024 |
| 55551 | Japanese | General | 5120 | 8704 to 10239 | 1,536 |
| 55552 | Japanese | Objective | 5120 | 57344 to 61431 | 4,088 |
| 55553 | Japanese | ResourceMenu | 5120 | 61952 to 62975 | 1,024 |
| 55555 | Japanese | General | 5120 | 30720 to 31743 | 1,024 |
| 55557 | Japanese | GuideEntry | 5120 | 63024 to 63263 | 240 |
| 55558 | Japanese | GuideList | 5120 | 63008 to 63023 | 16 |
| 55667 | English | Grid | 5120 | 28672 to 29695 | 1,024 |
| 55668 | English | Armor | 5120 | 23040 to 28671 | 5,632 |
| 55669 | English | Species | 5120 | 61440 to 61951 | 512 |
| 55670 | English | Instinct | 5120 | 29696 to 30719 | 1,024 |
| 55671 | English | General | 5120 | 8704 to 10239 | 1,536 |
| 55672 | English | Objective | 5120 | 57344 to 61431 | 4,088 |
| 55673 | English | ResourceMenu | 5120 | 61952 to 62975 | 1,024 |
| 55675 | English, German, French | General | 5120 | 30720 to 31743 | 1,024 |
| 55677 | English | GuideEntry | 5120 | 63024 to 63263 | 240 |
| 55678 | English | GuideList | 5120 | 63008 to 63023 | 16 |
| 55787 | German | GridLegacy | 3072 | 28672 to 29695 | 1,024 |
| 55788 | German | ArmorLegacy | 3072 | 25600 to 28671 | 3,072 |
| 55789 | German | SpeciesLegacy | 3072 | 61440 to 61951 | 512 |
| 55790 | German | InstinctLegacy | 3072 | 29696 to 30719 | 1,024 |
| 55791 | German | GeneralLegacy | 3072 | 8704 to 10239 | 1,536 |
| 55792 | German | ObjectiveLegacy | 3072 | 57344 to 61431 | 4,088 |
| 55793 | German | ResourceMenuLegacy | 3072 | 61952 to 62975 | 1,024 |
| 55797 | German; English guide bytes | GuideEntry | 5120 | 63024 to 63263 | 240 |
| 55798 | German; English guide bytes | GuideList | 5120 | 63008 to 63023 | 16 |
| 55815 | German | GeneralLegacy | 3072 | 0 to 4095 | 4,096 |
| 55816 | German | UsableLegacy | 3072 | 4096 to 8191 | 4,096 |
| 55817 | German | WeaponLegacy | 3072 | 16384 to 21503 | 5,120 |
| 55818 | German | ArmorLegacy | 3072 | 10240 to 16383 | 6,144 |
| 55819 | German | PuppetLegacy | 3072 | 8192 to 8703 | 512 |
| 55820 | German | CurrencyLegacy | 3072 | 65535; fifteen empty slots | 16 |
| 56207 | French | GridLegacy | 3072 | 28672 to 29695 | 1,024 |
| 56208 | French | ArmorLegacy | 3072 | 25600 to 28671 | 3,072 |
| 56209 | French | SpeciesLegacy | 3072 | 61440 to 61951 | 512 |
| 56210 | French | InstinctLegacy | 3072 | 29696 to 30719 | 1,024 |
| 56211 | French | GeneralLegacy | 3072 | 8704 to 10239 | 1,536 |
| 56212 | French | ObjectiveLegacy | 3072 | 57344 to 61431 | 4,088 |
| 56213 | French | ResourceMenuLegacy | 3072 | 61952 to 62975 | 1,024 |
| 56217 | French; English guide bytes | GuideEntry | 5120 | 63024 to 63263 | 240 |
| 56218 | French; English guide bytes | GuideList | 5120 | 63008 to 63023 | 16 |
| 56235 | French | GeneralLegacy | 3072 | 0 to 4095 | 4,096 |
| 56236 | French | UsableLegacy | 3072 | 4096 to 8191 | 4,096 |
| 56237 | French | WeaponLegacy | 3072 | 16384 to 21503 | 5,120 |
| 56238 | French | ArmorLegacy | 3072 | 10240 to 16383 | 6,144 |
| 56239 | French | PuppetLegacy | 3072 | 8192 to 8703 | 512 |
| 56240 | French | CurrencyLegacy | 3072 | 65535; fifteen empty slots | 16 |
File IDs 11 and 86 contain 0x400-byte icon records; they are not item records.

## Reading it

1. Select the file and stride from the language table.
2. Decode the whole file with an 8-bit rotate-left by three.
3. Read fixed records. Use each record number to select its category header.
4. Read the packed text directory and, for icon layouts, the image length at 0x280.
5. Keep zero-fill, empty currency slots and the final 0xFF marker when writing a file.

```python
import struct
from pathlib import Path

def read_items(path, stride=0x1400):
    data = Path(path).read_bytes()
    assert stride in (0x1400, 0xC00) and len(data) % stride == 0
    rotate = bytes(((b << 3) | (b >> 5)) & 255 for b in range(256))
    data = data.translate(rotate)
    for offset in range(0, len(data), stride):
        row = data[offset:offset + stride]
        if not any(row):
            continue  # Unused currency slot.
        item_id = struct.unpack_from('<I', row)[0]
        yield item_id, row  # Use the category layout for this item_id.

if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('file')
    parser.add_argument('--stride', type=lambda s: int(s, 0), default=0x1400)
    args = parser.parse_args()
    for item_id, row in read_items(args.file, args.stride):
        print(item_id, len(row))
```

## Not known yet

Stored damage-rate metadata; the client never displays or tests it after the item-history copy. The item window displays damage and delay separately.
- What do the unread item-property bits and species `copiedWords[0]` describe?
Stored species ability byte; the client never tests it after copying it. Values 231 and 255 impose no client learning-level rule. Ability availability uses the separate actor-form mask.
- Why does the currency record store a stack limit of 57,599?
The legacy German and French copies of objective 470, Conflict: Manaclipper, store 1. Current Japanese and English copies store 0. This word does not change the objective’s display or rewards.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x1008E960` | Formats an actor's full and short Monstrosity names from species text. |
| `0x10099820` | Formats Monstrosity names for party and alliance members. |
| `0x100998A0` | Copies species ability IDs, extra bytes and mode masks into player state. |
| `0x100A0E90` | Adds the weapon motion offset when resolving an actor's motion. |
| `0x10118290` | Compares the main job level with placement byte 0. |
| `0x101182C0` | Tests the equipment category bit in placement byte 1. |
| `0x1012F690` | Applies delivery restrictions from item and augment flags. |
| `0x101319C0` | Copies itemMode into pending equipment records. |
| `0x10131A30` | Applies equipment level and race restrictions when coloring inventory rows. |
| `0x10132220` | Compares equipment slots, required level and race masks between candidate items. |
| `0x10132B90` | Chooses an equipment-menu slot from the slots mask. |
| `0x10133540` | Tests level, race, job, slot and Superior requirements before equipping. |
| `0x10133630` | Tests a mannequin's race against the item's races mask. |
| `0x10133670` | Tests whether the slots mask permits a selected equipment slot. |
| `0x10133CC0` | Uses item kind, skill and slots to request an equipment change. |
| `0x10134450` | Uses stack limits while drawing equipped items. |
| `0x10136610` | Colors equipment-set candidates using level and race requirements. |

| `0x1013B0C0` | Uses stack limits when drawing offered trade items. |
| `0x1013C5B0` | Supplies the item kind and its weapon damage and delay, or armor defense, for showing type-3 augments. |
| `0x1013C660` | Supplies the item kind and its weapon damage and delay, or armor defense, for showing type-2 augments. |
| `0x1013D0E0` | Formats charges and reuse timers in the item detail window. |
| `0x1013D780` | Uses descriptionMode to choose inline or separate augmentation text. |
| `0x1013D9F0` | Chooses detail rows using item kind, skill, slots and property flags. |
| `0x1013E140` | Uses item properties and kind when drawing item-status symbols. |
| `0x1013E3B0` | Draws item details using equipment restrictions, kind and stack limit. |
| `0x1013EC50` | Starts detail actions when a ready record has an item-kind field. |
| `0x1013EC80` | Formats kind-specific details, equipment requirements, element and storage capacity. |
| `0x10140300` | Uses stack limits while drawing item-list labels. |
| `0x10140950` | Tests item flags before requesting a treasure lot or pass. |
| `0x10143380` | Retrieves the active Monstrosity record's display text. |
| `0x101433C0` | Reads the selected instinct's point cost. |
| `0x10143C60` | Retrieves the species level-table index. |
| `0x10144370` | Builds the instinct menu from the stored entry count and list. |
| `0x1014DD50` | Tests the no-delivery bit for incoming-delivery row colors. |
| `0x10152520` | Tests trade restrictions when coloring offered inventory items. |
| `0x10152A90` | Uses stack limits when drawing quantities in the trade window. |
| `0x1015B6B0` | Copies available record fields into the item-history cache. |
| `0x1015BD40` | Recreates an item view from cached history fields. |
| `0x1015D760` | Binds the General header, packed text and icon. |
| `0x1015D8D0` | Binds the Usable header, packed text and icon. |
| `0x1015DA40` | Binds Puppet fields, including packed elemental loads, text and icon. |
| `0x1015DBA0` | Binds Armor fields, equipment requirements, text and icon. |
| `0x1015DD50` | Binds Weapon fields, motion, charges, timers, text and icon. |
| `0x1015DF20` | Binds Grid fields and the 64 placement bytes, text and icon. |
| `0x1015E090` | Binds Instinct fields, cost, text and icon. |
| `0x1015E220` | Binds Objective progress and rewards, then initializes two text spans. |
| `0x1015E380` | Binds InstinctList item number, entry count and entries. |
| `0x1015E470` | Binds Species label, level index, ability entries, packed text and icon. |
| `0x1015E5E0` | Binds ResourceMenu entry count, entry table and packed text. |
| `0x1015E740` | Binds MapGroup item number, 32 map entries and end marker. |
| `0x1015E880` | Binds GuideEntry code, page count and packed text. |
| `0x1015E9D0` | Binds GuideList category, character IDs, count and packed text. |
| `0x1015EB20` | Binds Currency item fields, packed text and icon. |
| `0x101CD020` | Passes the item's kind to type-2 augment flag decoding. |
| `0x101CD0E0` | Passes the item's kind to type-3 augment flag decoding. |
| `0x101CEA70` | Uses item kind and storage capacity while creating room furnishings. |
| `0x101DAD50` | Tests auction restrictions when coloring auction-sale candidates. |
| `0x101DAF10` | Uses stack and charge limits when choosing auction-sale quantities. |
| `0x101DC8E0` | Uses equipment restrictions and kind when coloring transfer candidates. |
| `0x101DD470` | Uses item kind to choose sorting-row colors. |
| `0x101DD590` | Uses stack limits when selecting quantities for sorting. |
| `0x101DD930` | Uses stack limits when rebuilding sorting rows. |
| `0x101DF7E0` | Tests equipment level when coloring bazaar purchases. |
| `0x101DFE50` | Tests item properties when coloring bazaar-sale candidates. |
| `0x101DFF20` | Uses stack limits when rebuilding bazaar-sale rows. |
| `0x101E29A0` | Uses stack limits while drawing synthesis ingredient quantities. |
| `0x101E4110` | Highlights synthesis crystals identified by kind 8. |
| `0x101E4130` | Tests kind 8 before starting crystal synthesis selection. |
| `0x101EDED0` | Tests equipment level and learned-resource fields when coloring shop rows. |
| `0x101EE270` | Uses stack limits when choosing a guild-purchase quantity. |
| `0x101EE760` | Tests item properties when validating guild-shop rows. |
| `0x101F1930` | Uses cast time, charges and the My Room flag during item use. |
| `0x101F1DB0` | Colors inventory entries according to item kind. |
| `0x101F1EE0` | Tests usable-item flags and charges when coloring the item-use list. |
| `0x101F20E0` | Dispatches inventory actions using kind and property flags. |
| `0x101F2200` | Uses stack limits during inventory sorting. |
| `0x101F2500` | Uses stack limits while building an inventory row. |
| `0x101F2900` | Uses stack limits while rebuilding inventory lists. |
| `0x101F44B0` | Tests kind, usable-item flags and equipment charges before enabling Use. |
| `0x101F4590` | Updates item actions when the selected item's kind changes. |
| `0x101F4790` | Uses item flags when confirming an item drop. |
| `0x101F4970` | Passes the targets mask to the item-use target selector. |
| `0x101F4A70` | Uses kind and property flags when executing Use or Drop. |
| `0x101F4C70` | Passes targetRange, targetMode and actionType to target-display resolution. |
| `0x101F5940` | Uses item kind when coloring furnishing candidates. |
| `0x101F6280` | Draws item labels using equipment, learned-resource and species fields. |
| `0x101FAB30` | Copies MapGroup records into the map menu's navigation groups. |
| `0x101FF090` | Builds the dungeon placement grid and blocked-cell mask. |
| `0x101FF6F0` | Loads placement bytes and applies pending grid placements. |
| `0x101FF7C0` | Draws and animates the placement grid. |
| `0x101FFBE0` | Tests placement bit itemId minus 28800 to accept a rune. |
| `0x10208840` | Accepts gardening seeds identified by kind 11. |
| `0x10208BF0` | Accepts placed flowerpots identified by kind 12. |
| `0x10209DE0` | Uses the item category to build the automaton head list. |
| `0x10209ED0` | Uses the item category to build the automaton frame list. |
| `0x10209FC0` | Uses item category and packed elemental loads to list automaton attachments. |
| `0x1020A4A0` | Draws automaton help text and elemental load symbols. |
| `0x1020A710` | Uses the cached item category when selecting automaton equipment. |
| `0x10210E50` | Tests equipment and learned-resource requirements when coloring shop rows. |
| `0x10211390` | Uses stack limits to choose shop-purchase quantities. |
| `0x10211650` | Tests item properties to permit an NPC-shop sale. |
| `0x1021DCC0` | Uses the cached item category to sort an inventory entry. |
| `0x1021E9E0` | Copies kind, properties, slots and charge count into a sorted inventory record. |
| `0x10231CF0` | Searches the counted ResourceMenu entries for a selection key. |
| `0x10232040` | Compares current objective progress with requiredCount. |
| `0x102320E0` | Tests whether a nonrepeatable objective is already complete. |
| `0x10232790` | Filters the counted ResourceMenu entries before display. |
| `0x10232850` | Uses requiredCount and completion state to color objective rows. |
| `0x10232A70` | Draws an objective progress bar against requiredCount. |
| `0x10232BB0` | Draws the stored ResourceMenu entry count in brackets. |
| `0x102337A0` | Draws objective progress, repeatability and all four reward types. |
| `0x102352B0` | Opens the guide menu using the zone's character count. |
| `0x10235720` | Counts guide rows using stored character counts. |
| `0x102359D0` | Selects a child guide entry using character IDs, entry code and page count. |
| `0x10235BE0` | Looks up a guide marker's character name. |
| `0x10235C50` | Builds guide rows from stored character IDs and count. |
| `0x10026890` | Creates an icon texture from the embedded image. |
| `0x1001D940` | Reads texture dimensions, source depth, output format and palette/pixel addresses. |
| `0x10258C20` | Resolves a packed-row text field. |
| `0x10258F30` | Resolves a packed-row integer field. |
| `0x1015EEB0` | Rotates all bytes in a 0x1400-byte item record left by three bits. |
| `0x1015D0A0` | Queues the selected record read using item-number range and localized file ID. |
| `0x1015ECB0` | Builds the English name from packed fields 1–3. |
| `0x1015ECF0` | Builds the German noun from packed fields 1–7. |
| `0x1015EDC0` | Builds the French noun from packed fields 1–4. |
| `0x10224900` | Tests a species ability mode bit against actor model type. |
| `0x10232670` | Tests all four conditions of a resource-menu entry. |
| `0x10232630` | Tests condition 8 against all 22 job levels. |
| `0x1009AFB0` | Converts the target display index to a radius in world units. |
| `0x1022E9A0` | Converts stored target mode and radius index into display outputs. |
| `0x1022EA80` | Chooses the target actor from action type and target mode. |
| `0x101D41D0` | Places furnishings, flowerpots and mannequins from item kinds 10, 12 and 14. |
| `0x1008F450` | Highlights eligible actors within the radius when targetMode enables area highlighting. |
| `0x1015C170` | Maps weapon skill numbers to localized weapon-family labels. |
| `0x10157D20` | Sets the English a/an hint and detects pair/suit names. |
| `0x10157E20` | Adds pair of or suit of to an English singular name. |
| `0x10259770` | Chooses German noun endings for categories 0–7. |
| `0x10259880` | Chooses German adjective endings from case, gender and determiner. |
| `0x1025C060` | Applies French article elision, including initial h and y. |

## Sources

Earlier documentation used the category and ID tables and field terminology from [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). See the earlier source files [`item_info.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/item_info.rs), [`id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs), [`enums.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/enums.rs) and [`flags.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/flags.rs).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 4–9 (6 files) | `ROM/0/4.DAT` to `ROM/0/9.DAT` | 81920 to 34078720 |
| 11 | `ROM/0/11.DAT` | 786432 |
| 73–77 (5 files) | `ROM/118/106.DAT` to `ROM/118/110.DAT` | 2621440 to 34078720 |
| 86 | `ROM/119/56.DAT` | 786432 |
| 91 | `ROM/174/48.DAT` | 81920 |
| 95 | `ROM/314/89.DAT` | 40960 |
| 55504 | `ROM/320/26.DAT` | 102400 |
| 55547–55553 (7 files) | `ROM/217/20.DAT` to `ROM/307/23.DAT` | 2621440 to 28835840 |
| 55555 | `ROM/387/13.DAT` | 5242880 |
| 55557–55558 (2 files) | `ROM/332/46.DAT` to `ROM/332/47.DAT` | 81920 to 1228800 |
| 55667–55673 (7 files) | `ROM/217/21.DAT` to `ROM/307/24.DAT` | 2621440 to 28835840 |
| 55675 | `ROM/387/14.DAT` | 5242880 |
| 55677–55678 (2 files) | `ROM/332/48.DAT` to `ROM/332/49.DAT` | 81920 to 1228800 |
| 55787–55793 (7 files) | `ROM/217/25.DAT` to `ROM/307/25.DAT` | 1572864 to 12558336 |
| 55797–55798 (2 files) | `ROM/332/48.DAT` to `ROM/332/49.DAT` | 81920 to 1228800 |
| 55815–55820 (6 files) | `ROM/176/101.DAT` to `ROM/176/106.DAT` | 49152 to 18874368 |
| 56207–56213 (7 files) | `ROM/217/26.DAT` to `ROM/307/26.DAT` | 1572864 to 12558336 |
| 56217–56218 (2 files) | `ROM/332/48.DAT` to `ROM/332/49.DAT` | 81920 to 1228800 |
| 56235–56240 (6 files) | `ROM/178/40.DAT` to `ROM/178/45.DAT` | 49152 to 18874368 |
<!-- xidats:generated:end files -->
