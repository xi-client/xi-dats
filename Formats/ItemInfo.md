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
    uint32_t tail;              // +0x10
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

## Fields

Values cover 64 file IDs at 60 distinct paths. Shared paths count once in field totals.
For repeated fields, value counts refer to array entries; scalar flag counts refer to records.
Both stride variants are included. Legacy in a struct name denotes the 0xC00-byte layout.

### General

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 0 to 31,743. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack; 12 = stacks of 12; 99 = stacks of 99. |
| 0x0A | `kind` | `uint16_t` | Selects item-specific behavior and details. | 19 values: 1, 2, 6, 7, 10, 11, 12, 14, 15, 16, 17, 18, 19, 20, 21, 26, 28, 29, 31. See `kind` values below. |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 3 values: 100, 200, 65000. See `sortKey` values below. |
| 0x0E | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x10 | `element` | `uint16_t` | Element glyph; 65535 means no element. | 9 values: 0, 1, 2, 3, 4, 5, 6, 7, 65535. See `element` values below. |
| 0x12 | `storage` | `uint16_t` | Storage spaces supplied by a furnishing. | Number of Mog House storage slots the furnishing adds; 0 = none. Items that are not furnishings store 0 or 1, which has no effect. See `storage` values below. |
| 0x14 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (7 different items). See `firstVersionId` values below. |
| 0x16 | `padding16` | `uint8_t[1]` | Padding | always 0 |
| 0x17 | `learnedKind` | `uint8_t` | Selects the learned-resource family. | 2 values: 0, 3. See `learnedKind` values below. |
| 0x18 | `learnedId` | `uint16_t` | Number of the learned resource. | 0 to 235. 0 = nothing. With `learnedKind` 3 it is an automaton attachment number. |
| 0x1A | `padding1A` | `uint8_t[2]` | Padding | always 0 |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Going by the values, internal items: game master gear such as Judge's Shield, test items and blank entries. Not read by the client. | 2,800 |
| 2 | `0x4` | Not read by the client. Set on ordinary goods of every kind; FFXIDat calls it “in mystery box”. | 7,514 |
| 4 | `0x10` | Requires account-item delivery permission | 2,266 |
| 5 | `0x20` | Going by the values, crafted items that can carry their maker's signature. Not read by the client; name from FFXIDat. | 480 |
| 6 | `0x40` | Cannot be listed at auction | 7,870 |
| 8 | `0x100` | Linkshell, pearlsack or linkpearl. | 12 |
| 10 | `0x400` | Usable item | 142 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 8,390 |
| 13 | `0x2000` | Cannot be delivered normally | 7,834 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 7,314 |
| 15 | `0x8000` | Rare: cannot hold another copy | 6,134 |
| 0, 3, 7, 9, 11, 16–31 | — | Never set in the files | 0 |

Example: 61,504 is `0x40 + 0x1000 + 0x2000 + 0x4000 + 0x8000`, used by Timepiece.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 1 | General item | 11,676 |
| 2 | Quest item to trade or hand in: testimonies, orbs, chips, invitations | 256 |
| 6 | Linkshell item | 8 |
| 7 | Item used or traded: food, medicine, scrolls, keys, tools | 144 |
| 10 | Furnishing | 964 |
| 11 | Gardening seed | 16 |
| 12 | Flowerpot | 20 |
| 14 | Mannequin | 16 |
| 15 | Battlefield codex | 4 |
| 16 | Chocobo raising and racing items, such as Chocobo Egg and VCS Reg. Card | 22 |
| 17 | Chocobo racing ticket | 4 |
| 18 | Soul plate | 6 |
| 19 | Soul reflector | 4 |
| 20 | Assault log | 10 |
| 21 | Lottery ticket | 4 |
| 26 | Evolith | 2 |
| 28 | Legion Pass | 2 |
| 29 | Grimoire, such as Diligence Grimoire | 10 |
| 31 | Crafting set | 144 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 100 | Chest, coffer and dungeon keys | 142 |
| 200 | Other usable items | 60 |
| 65000 | Everything else | 13,110 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 5 | `0x20` | Enemy | 194 |
| 6 | `0x40` | Object or other non-player target, such as a door, chest or harvesting point | 194 |
| 0–4, 7–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 13,118 |
| 96 | Enemy + Object | 194 |

`element` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Fire | 130 |
| 1 | Ice | 88 |
| 2 | Wind | 116 |
| 3 | Earth | 188 |
| 4 | Lightning | 82 |
| 5 | Water | 110 |
| 6 | Light | 156 |
| 7 | Dark | 126 |
| 65535 | No element | 12,316 |

`learnedKind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 13,078 |
| 3 | Automaton attachment | 234 |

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
| 0x04 | `flags` | `uint32_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack; 12 = stacks of 12; 99 = stacks of 99. |
| 0x0A | `kind` | `uint16_t` | Selects item-specific behavior and details. | 6 values: 1, 2, 3, 7, 8, 15. See `kind` values below. |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 4 values: 0, 1, 200, 65000. See `sortKey` values below. |
| 0x0E | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x10 | `castTime` | `uint16_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. See `castTime` values below. |
| 0x12 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (32 different items). See `firstVersionId` values below. |
| 0x14 | `padding14` | `uint8_t[1]` | Padding | always 0 |
| 0x15 | `learnedKind` | `uint8_t` | Selects the learned-resource family. | 3 values: 0, 1, 2. See `learnedKind` values below. |
| 0x16 | `learnedId` | `uint16_t` | Number of the learned resource. | 0 to 879. 0 = nothing. With `learnedKind` 1 it is a spell number; with 2 an ability number; with 3 an automaton attachment number. |
| 0x18 | `targetRange` | `uint8_t` | Selects the radius of the target display. | 3 values: 0, 4, 8. See `targetRange` values below. |
| 0x19 | `targetMode` | `uint8_t` | Selects the item target query mode. | 2 values: 0, 1. See `targetMode` values below. |
| 0x1A | `actionType` | `uint8_t` | Selects the item target query action type. | 5 values: 1, 2, 10, 13, 14. See `actionType` values below. |
| 0x1B | `padding1B` | `uint8_t[1]` | Padding | always 0 |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Going by the values, internal items: game master gear such as Judge's Shield, test items and blank entries. Not read by the client. | 3,192 |
| 2 | `0x4` | Not read by the client. Set on ordinary goods of every kind; FFXIDat calls it “in mystery box”. | 3,648 |
| 3 | `0x8` | Allows use in a special My Room | 3,578 |
| 4 | `0x10` | Requires account-item delivery permission | 618 |
| 5 | `0x20` | Going by the values, crafted items that can carry their maker's signature. Not read by the client; name from FFXIDat. | 474 |
| 6 | `0x40` | Cannot be listed at auction | 4,618 |
| 7 | `0x80` | Going by the values, teaches something when used: spell scrolls and Corsair dice. A few other items have it too, such as fireflies. Not read by the client. | 1,110 |
| 9 | `0x200` | Going by the values, can be used from the item menu. Not read by the client. | 4,958 |
| 10 | `0x400` | Usable item | 4,936 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 4,374 |
| 13 | `0x2000` | Cannot be delivered normally | 4,560 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 4,350 |
| 15 | `0x8000` | Rare: cannot hold another copy | 4,460 |
| 0, 8, 11, 16–31 | — | Never set in the files | 0 |

Example: 1,548 is `0x4 + 0x8 + 0x200 + 0x400`, used by Fire Cluster.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 1 | General item | 3,616 |
| 2 | Items traded or handed in, such as Tjn. Wildgrass and New Year's Pouch | 4 |
| 3 | Fish | 176 |
| 7 | Item used or traded: food, medicine, scrolls, keys, tools | 4,332 |
| 8 | Synthesis crystal | 48 |
| 15 | Battlefield codex | 16 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Crystals | 48 |
| 1 | Crystal clusters | 16 |
| 200 | Other usable items | 8,116 |
| 65000 | Everything else | 12 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Yourself | 8,116 |
| 2 | `0x4` | Party member | 4 |
| 3 | `0x8` | Alliance member | 4 |
| 4 | `0x10` | Any player character | 4 |
| 5 | `0x20` | Enemy | 70 |
| 6 | `0x40` | Object or other non-player target, such as a door, chest or harvesting point | 12 |
| 1, 7–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 6 |
| 1 | Yourself | 8,112 |
| 29 | Yourself + Party member + Alliance member + Any player character | 4 |
| 32 | Enemy | 58 |
| 96 | Enemy + Object | 12 |

`learnedKind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 7,100 |
| 1 | Learnable spell/action | 1,030 |
| 2 | Command ability | 62 |

`targetRange` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No area | 8,044 |
| 4 | Area radius step 4 | 128 |
| 8 | Area radius step 8 | 20 |

`targetMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No area highlighting | 8,044 |
| 1 | Highlight actors inside the radius | 148 |

`actionType` values:

| Value | Meaning | Records |
|---|---|---|
| 1 | Force self as target | 7,984 |
| 2 | Default to self; targetMode 2 uses the selected target | 146 |
| 10 | Pick a player or party member | 4 |
| 13 | Use the current input target; shown as an attack on an enemy | 56 |
| 14 | Pick a target for an effect on enemies around it | 2 |

`castTime` values:

| Value | Time | Examples | Records |
|---|---|---|---|
| 0 | Instant, or cannot be used | Fire Crystal, Ice Crystal | 54 |
| 1 | ⅓ second | Perpetual Hrglass., Blackened Siredon | 6 |
| 2 | ⅔ second | Carnal Incense, Spiritual Incense | 36 |
| 4 | 1⅓ seconds | Fire Cluster, Ice Cluster | 7,740 |
| 6 | 2 seconds | Hyper Ether, Mistmelt | 12 |
| 8 | 2⅔ seconds | Max-Potion, Max-Potion +1 | 72 |
| 10 | 3⅓ seconds | Instant Protect, Instant Shell | 4 |
| 12 | 4 seconds | Pro-Ether, Pro-Ether +1 | 140 |
| 16 | 5⅓ seconds | X-Potion, X-Potion +1 | 8 |
| 20 | 6⅔ seconds | Dragon Chronicles, Miratete's Mem. | 14 |
| 28 | 9⅓ seconds | Instant Stoneskin | 2 |
| 32 | 10⅔ seconds | Hi-Ether, Hi-Ether +1 | 8 |
| 40 | 13⅓ seconds | Super Ether, Super Ether +1 | 96 |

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
| 0x04 | `flags` | `uint32_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack; 12 = stacks of 12; 99 = stacks of 99. |
| 0x0A | `kind` | `uint16_t` | Selects item-specific behavior and details. | 3 values: 0, 1, 4. See `kind` values below. |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 9,845 to 65,099. Lower numbers come first when the client sorts items. Each kind of item has its own range; see `sortKey` ranges below. |
| 0x0E | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x10 | `level` | `uint16_t` | Required equipment level. | 1 to 99 = job level needed to equip it. 255 = blank record (1,024). |
| 0x12 | `slots` | `uint16_t` | Equipment positions allowed by this record. | Bit flags: each number is the sum of the masks of the bits that are on. See `slots` bits below. |
| 0x14 | `races` | `uint16_t` | Playable race and sex combinations allowed. | Bit flags: each number is the sum of the masks of the bits that are on. See `races` bits below. |
| 0x16 | `padding16` | `uint8_t[2]` | Padding | always 0 |
| 0x18 | `jobs` | `uint32_t` | Jobs allowed; bit number equals job number. | Bit flags: each number is the sum of the masks of the bits that are on. See `jobs` bits below. |
| 0x1C | `superior` | `uint8_t` | Required Superior equipment tier. | 0 = no requirement; 1 to 5 = Superior level needed to wear it (shown as Su1 to Su5). See `superior` values below. |
| 0x1D | `padding1D` | `uint8_t[3]` | Padding | always 0 |
| 0x20 | `damage` | `uint16_t` | Weapon damage. | 0 to 10,851. 0 = no damage value. Real weapons go up to 403. Pet food, automaton oils and pet broths hold larger numbers, which are not weapon damage. |
| 0x22 | `delay` | `uint16_t` | Weapon attack delay. | 0 to 65,506, in 1/60 second: 240 is 4 seconds between attacks. 0 = no delay value. 999 fills the field on items that never attack, such as animators and sachets. Pet broths hold 2,195 to 2,295, which are not delays. Sword Strap holds 65,506, which is −30 as a signed number; its description says weapon delay −3%. |
| 0x24 | `damagePerSecond` | `uint16_t` | Going by the values, damage per second times 100: `damage * 6000 / delay`, rounded to the nearest whole number; ties round to even. Ten items go past 65,535 and keep only the low 16 bits. 0 when the item has no damage or delay. | 0 to 63,529, in hundredths: 1,250 means 12.5 damage per second. 0 = no damage or delay. |
| 0x26 | `skill` | `uint16_t` | Weapon skill family. | 21 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 25, 26, 27, 41, 42, 45, 48, 255. See `skill` values below. |
| 0x28 | `motion` | `uint8_t` | Offset added when selecting an actor motion; 255 disables motion class 0x7A. | 0 to 5 = motion group; 255 = none. See `motion` values below. |
| 0x29 | `padding29` | `uint8_t[3]` | Padding | always 0 |
| 0x2C | `charges` | `uint8_t` | Maximum item charges. | 0 = not an item with charges; otherwise the number of uses. See `charges` values below. |
| 0x2D | `castTime` | `uint8_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. See `castTime` values below. |
| 0x2E | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | Seconds. 0 = no wait. See `reuseDelay` values below. |
| 0x30 | `reuseInterval` | `uint32_t` | Interval between item uses. | Seconds. 0 = no wait. See `reuseInterval` values below. |
| 0x34 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (56 different items). See `firstVersionId` values below. |
| 0x36 | `itemLevel` | `uint8_t` | Item-level label used by equipment details. | 0 = no item level; otherwise the item level shown on the item, from 100 to 119. See `itemLevel` values below. |
| 0x37 | `descriptionMode` | `uint8_t` | Selects an equipment detail layout. | 2 values: 0, 1. See `descriptionMode` values below. |
| 0x38 | `itemMode` | `uint8_t` | Mode byte used by equipment selection. | 5 values: 0, 1, 2, 4, 5. See `itemMode` values below. |
| 0x39 | `targetRange` | `uint8_t` | Selects the radius of the target display. | 2 values: 0, 8. See `targetRange` values below. |
| 0x3A | `targetMode` | `uint8_t` | Selects the item target query mode. | 2 values: 0, 1. See `targetMode` values below. |
| 0x3B | `actionType` | `uint8_t` | Selects the item target query action type. | 5 values: 1, 2, 6, 13, 15. See `actionType` values below. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Allows delivery of an augmented account-sendable item | 316 |
| 1 | `0x2` | Going by the values, internal items: game master gear such as Judge's Shield, test items and blank entries. Not read by the client. | 1,844 |
| 2 | `0x4` | Not read by the client. Set on ordinary goods of every kind; FFXIDat calls it “in mystery box”. | 5,112 |
| 3 | `0x8` | Allows use in a special My Room | 102 |
| 4 | `0x10` | Requires account-item delivery permission | 2,240 |
| 5 | `0x20` | Going by the values, crafted items that can carry their maker's signature. Not read by the client; name from FFXIDat. | 2,952 |
| 6 | `0x40` | Cannot be listed at auction | 8,298 |
| 10 | `0x400` | Usable item | 322 |
| 11 | `0x800` | Going by the values, can be equipped. Not read by the client. | 12,288 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 8,258 |
| 13 | `0x2000` | Cannot be delivered normally | 8,292 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 8,238 |
| 15 | `0x8000` | Rare: cannot hold another copy | 8,160 |
| 7–9, 16–31 | — | Never set in the files | 0 |

Example: 63,552 is `0x40 + 0x800 + 0x1000 + 0x2000 + 0x4000 + 0x8000`, used by Chaosbringer.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 1,828 |
| 1 | General item | 1,024 |
| 4 | Weapon | 10,460 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Yourself | 270 |
| 2 | `0x4` | Party member | 22 |
| 3 | `0x8` | Alliance member | 10 |
| 4 | `0x10` | Any player character | 10 |
| 5 | `0x20` | Enemy | 42 |
| 7 | `0x80` | Only a fallen character | 4 |
| 1, 6, 8–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 12,988 |
| 1 | Yourself | 260 |
| 4 | Party member | 12 |
| 29 | Yourself + Party member + Alliance member + Any player character | 6 |
| 32 | Enemy | 42 |
| 157 | Yourself + Party member + Alliance member + Any player character + Fallen character | 4 |

`slots` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Main | 10,652 |
| 1 | `0x2` | Sub | 6,798 |
| 2 | `0x4` | Ranged | 1,324 |
| 3 | `0x8` | Ammo | 1,076 |
| 4–15 | — | Never set in the files | 0 |

`slots` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 1 | Main | 4,114 |
| 2 | Sub | 260 |
| 3 | Main + Sub | 6,538 |
| 4 | Ranged | 1,324 |
| 8 | Ammo | 1,076 |

`races` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Hume male | 10,356 |
| 2 | `0x4` | Hume female | 10,356 |
| 3 | `0x8` | Elvaan male | 10,356 |
| 4 | `0x10` | Elvaan female | 10,356 |
| 5 | `0x20` | Tarutaru male | 10,356 |
| 6 | `0x40` | Tarutaru female | 10,356 |
| 7 | `0x80` | Mithra | 10,356 |
| 8 | `0x100` | Galka | 10,356 |
| 0, 9–15 | — | Never set in the files | 0 |

`races` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | None | 2,944 |
| 2 | Hume male | 2 |
| 4 | Hume female | 2 |
| 8 | Elvaan male | 2 |
| 16 | Elvaan female | 2 |
| 96 | Tarutaru male + Tarutaru female | 2 |
| 128 | Mithra | 2 |
| 256 | Galka | 2 |
| 510 | Every race and sex | 10,354 |

`jobs` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Warrior | 4,444 |
| 2 | `0x4` | Monk | 2,070 |
| 3 | `0x8` | White Mage | 2,248 |
| 4 | `0x10` | Black Mage | 2,350 |
| 5 | `0x20` | Red Mage | 2,866 |
| 6 | `0x40` | Thief | 2,792 |
| 7 | `0x80` | Paladin | 3,210 |
| 8 | `0x100` | Dark Knight | 3,920 |
| 9 | `0x200` | Beastmaster | 2,804 |
| 10 | `0x400` | Bard | 2,608 |
| 11 | `0x800` | Ranger | 3,136 |
| 12 | `0x1000` | Samurai | 2,472 |
| 13 | `0x2000` | Ninja | 2,858 |
| 14 | `0x4000` | Dragoon | 2,384 |
| 15 | `0x8000` | Summoner | 2,248 |
| 16 | `0x10000` | Blue Mage | 1,890 |
| 17 | `0x20000` | Corsair | 2,032 |
| 18 | `0x40000` | Puppetmaster | 1,894 |
| 19 | `0x80000` | Dancer | 1,956 |
| 20 | `0x100000` | Scholar | 2,198 |
| 21 | `0x200000` | Geomancer | 2,246 |
| 22 | `0x400000` | Rune Fencer | 2,382 |
| 0, 23–31 | — | Never set in the files | 0 |

Examples: 0 = none (2,944 records); 8,388,606 = every job (1,132 records); 66 = Warrior + Thief.

`skill` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No weapon-family label | 898 |
| 1 | Hand-to-Hand | 2,524 |
| 2 | Dagger | 872 |
| 3 | Sword | 2,032 |
| 4 | Great Sword | 520 |
| 5 | Axe | 510 |
| 6 | Great Axe | 486 |
| 7 | Scythe | 486 |
| 8 | Polearm | 586 |
| 9 | Katana | 494 |
| 10 | Great Katana | 466 |
| 11 | Club | 802 |
| 12 | Staff | 872 |
| 25 | Archery | 532 |
| 26 | Marksmanship | 698 |
| 27 | Throwing | 196 |
| 41 | String Instr. | 68 |
| 42 | Wind Instr. | 138 |
| 45 | Handbell | 10 |
| 48 | Fishing Tackle | 118 |
| 255 | No weapon-family label; hides equipment requirements | 4 |

`descriptionMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Augmentation text with the main description | 12,662 |
| 1 | Augmentation text on a separate page | 650 |

`itemMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Nothing special | 13,220 |
| 1 | Only Yagrush | 20 |
| 2 | Only Epeolatry | 4 |
| 4 | Harps, such as Maple Harp | 66 |
| 5 | Only Yagyu Darkblade | 2 |

`targetRange` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No area | 13,310 |
| 8 | Area radius step 8 | 2 |

`targetMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No area highlighting | 13,310 |
| 1 | Highlight actors inside the radius | 2 |

`actionType` values:

| Value | Meaning | Records |
|---|---|---|
| 1 | Force self as target | 13,254 |
| 2 | Default to self; targetMode 2 uses the selected target | 2 |
| 6 | Use the current input target | 18 |
| 13 | Use the current input target; shown as an attack on an enemy | 34 |
| 15 | Pick a fallen character | 4 |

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

`superior` values:

| Value | Examples | Records |
|---|---|---|
| 0 | Cesti, Lizard Cesti | 12,722 |
| 1 | Divine Arrow, Divine Bolt | 70 |
| 2 | Blurred Claws, Blurred Claws +1 | 160 |
| 3 | Raetic Arrow, Raetic Baghnakhs | 46 |
| 4 | Skia Grip, Arctus Grip | 208 |
| 5 | Telognophos Grip, Telopanos Grip | 106 |

`motion` values; the groups come from the weapons that use each number:

| Value | Weapons in this group | Examples | Records |
|---|---|---|---|
| 0 | Sword, Dagger, Club, Great Katana, Archery, String instruments | Rusty Dagger, Bronze Dagger | 3,202 |
| 1 | Marksmanship, Axe, Club | Bronze Axe, Brass Axe | 1,358 |
| 2 | Katana, Throwing | Kunai, Kageboshi | 682 |
| 3 | Hand-to-Hand, No weapon skill | Cesti, Lizard Cesti | 692 |
| 4 | Great Sword | Claymore, Mythril Claymore | 512 |
| 5 | Staff, Polearm, Great Axe, Scythe | Butterfly Axe, Great Axe | 2,406 |
| 255 | Everything else: ammunition, most instruments, fishing tackle, grips and a few special weapons | Slice of Bluetail, Peeled Crayfish | 4,460 |

`charges` values:

| Uses | Examples | Records |
|---|---|---|
| 0 | Cesti, Lizard Cesti | 12,990 |
| 1 | Shell Scepter, Gobbie Gavel | 126 |
| 8 | Raphael's Rod, Moggiebag | 4 |
| 9 | Moogle's Largesse | 2 |
| 10 | Trick Staff II, Charm Wand | 8 |
| 11 | Moogle Moolah | 2 |
| 12 | Soulgauger SGR-1, Soultrapper | 10 |
| 15 | Seito, Hushed Dagger | 24 |
| 20 | Raise Rod, Raise II Rod | 20 |
| 25 | Kgd. Signet Staff, Rep. Signet Staff | 6 |
| 30 | Hallowed Sword, Sacred Lance | 34 |
| 48 | Soultrapper 2000 | 2 |
| 50 | Pealing Nagan, Pealing Buzdygan | 60 |
| 100 | Halo Claymore, Spirit Sword | 24 |

`castTime` values:

| Value | Time | Examples | Records |
|---|---|---|---|
| 0 | Instant, or cannot be used | Cesti, Lizard Cesti | 12,990 |
| 1 | ⅓ second | Ibushi Shinai | 2 |
| 4 | 1⅓ seconds | Shell Scepter, Gobbie Gavel | 72 |
| 8 | 2⅔ seconds | Pealing Nagan, Pealing Buzdygan | 84 |
| 12 | 4 seconds | Hallowed Sword, Halo Claymore | 126 |
| 16 | 5⅓ seconds | Carbuncle's Pole | 2 |
| 24 | 8 seconds | Kinkobo, Dispel Couse | 8 |
| 32 | 10⅔ seconds | Warp Cudgel, Trick Staff II | 24 |
| 40 | 13⅓ seconds | Raise Rod | 2 |
| 60 | 20 seconds | Raise II Rod | 2 |

`reuseDelay` values:

| Value | Time | Examples | Records |
|---|---|---|---|
| 0 | No wait | Cesti, Lizard Cesti | 12,990 |
| 3 | 3 seconds | Warp Cudgel | 2 |
| 5 | 5 seconds | Hoxne Ampulla | 2 |
| 10 | 10 seconds | Ibushi Shinai, Moogle Moolah | 50 |
| 30 | 30 seconds | Hallowed Sword, Halo Claymore | 268 |

`reuseInterval` values:

| Value | Time | Examples | Records |
|---|---|---|---|
| 0 | No wait | Cesti, Lizard Cesti | 12,990 |
| 10 | 10 seconds | Kgd. Signet Staff, Rep. Signet Staff | 6 |
| 15 | 15 seconds | Ibushi Shinai | 2 |
| 30 | 30 seconds | Dispel Couse, Soulgauger SGR-1 | 8 |
| 60 | 1 minute | Warp Cudgel, Raise Rod | 10 |
| 120 | 2 minutes | Raphael's Rod | 2 |
| 300 | 5 minutes | Hallowed Sword, Sacred Lance | 34 |
| 600 | 10 minutes | Halo Claymore, Spirit Sword | 84 |
| 1800 | 30 minutes | Kinkobo, Anubis's Knife | 46 |
| 3600 | 1 hour | Shell Scepter, Gobbie Gavel | 66 |
| 7200 | 2 hours | Miracle Wand, Decazoom Mk-XI | 4 |
| 72000 | 20 hours | Treat Staff II, Moogle Rod | 16 |
| 86400 | 1 day | Charm Wand, Ram Staff | 22 |
| 216000 | 60 hours | Abdhaljs Tome, Mandragora Pouch | 4 |
| 259200 | 3 days | Moogle Moolah, Moogle's Largesse | 12 |
| 432000 | 5 days | Charm Wand +1, Miracle Wand +1 | 4 |
| 604800 | 1 week | Rounsey Wand | 2 |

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

`itemLevel` values:

| Value | Examples | Records |
|---|---|---|
| 0 | Cesti, Lizard Cesti | 10,700 |
| 100 | Vineslash Cesti, Akua Sainti | 74 |
| 101 | Akua Sainti +1, Nitric Baselard | 36 |
| 103 | Mantid Arrow, Damascus Bolt | 6 |
| 105 | Ninzas, Leisilonu | 34 |
| 106 | Forefront Cesti, Tlalpoloani | 50 |
| 107 | Voay Sword, Voay Staff | 12 |
| 108 | Voay Sword +1, Voay Staff +1 | 6 |
| 109 | Pinion Cesti, Gnafron's Adargas | 100 |
| 113 | Ninzas +1, Rigor Baghnakhs | 76 |
| 115 | Maochinoli, Atoyac | 48 |
| 117 | Bhakazi Sainti, Em. Baghnakhs | 86 |
| 118 | Bhakazi Sainti +1, Nanti Knife +1 | 36 |
| 119 | Crepuscular Scythe, Molybdosis | 2,048 |

### Armor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 10,240 to 28,671. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack. |
| 0x0A | `kind` | `uint16_t` | Selects item-specific behavior and details. | 5. See `kind` values below. |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0 to 51,099. Lower numbers come first when the client sorts items. Each kind of item has its own range; see `sortKey` ranges below. |
| 0x0E | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x10 | `level` | `uint16_t` | Required equipment level. | 1 to 99 = job level needed to equip it. 127 = blank record (2,904). |
| 0x12 | `slots` | `uint16_t` | Equipment positions allowed by this record. | Bit flags: each number is the sum of the masks of the bits that are on. See `slots` bits below. |
| 0x14 | `races` | `uint16_t` | Playable race and sex combinations allowed. | Bit flags: each number is the sum of the masks of the bits that are on. See `races` bits below. |
| 0x16 | `padding16` | `uint8_t[2]` | Padding | always 0 |
| 0x18 | `jobs` | `uint32_t` | Jobs allowed; bit number equals job number. | Bit flags: each number is the sum of the masks of the bits that are on. See `jobs` bits below. |
| 0x1C | `superior` | `uint8_t` | Required Superior equipment tier. | 0 = no requirement; 1 to 5 = Superior level needed to wear it (shown as Su1 to Su5). See `superior` values below. |
| 0x1D | `padding1D` | `uint8_t[1]` | Padding | always 0 |
| 0x1E | `shieldSize` | `uint16_t` | Going by the values, shield size. Only shields have one; every other piece of armor stores 0. | 0 = no shield size, also used by Skia Shield, Arctus Shield and Telognophos Sh.; 1 = small, such as Chocobo Shield; 2 = such as Maple Shield; 3 = such as Kite Shield; 4 = large, such as Tower Shield; 5 = Aegis; 6 = Ochain and Duban |
| 0x20 | `charges` | `uint8_t` | Maximum item charges. | 0 = not an item with charges; otherwise the number of uses. See `charges` values below. |
| 0x21 | `castTime` | `uint8_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. See `castTime` values below. |
| 0x22 | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | Seconds. 0 = no wait. See `reuseDelay` values below. |
| 0x24 | `reuseInterval` | `uint32_t` | Interval between item uses. | Seconds. 0 = no wait. See `reuseInterval` values below. |
| 0x28 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (15 different items). See `firstVersionId` values below. |
| 0x2A | `itemLevel` | `uint8_t` | Item-level label used by equipment details. | 0 = no item level; otherwise the item level shown on the item, from 100 to 119. See `itemLevel` values below. |
| 0x2B | `descriptionMode` | `uint8_t` | Selects an equipment detail layout. | 2 values: 0, 1. See `descriptionMode` values below. |
| 0x2C | `itemMode` | `uint8_t` | Mode byte used by equipment selection. | 2 values: 0, 3. See `itemMode` values below. |
| 0x2D | `targetRange` | `uint8_t` | Selects the radius of the target display. | 4 values: 0, 3, 8, 12. See `targetRange` values below. |
| 0x2E | `targetMode` | `uint8_t` | Selects the item target query mode. | 2 values: 0, 1. See `targetMode` values below. |
| 0x2F | `actionType` | `uint8_t` | Selects the item target query action type. | 7 values: 0, 1, 2, 6, 13, 14, 15. See `actionType` values below. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Allows delivery of an augmented account-sendable item | 752 |
| 1 | `0x2` | Going by the values, internal items: game master gear such as Judge's Shield, test items and blank entries. Not read by the client. | 22 |
| 2 | `0x4` | Not read by the client. Set on ordinary goods of every kind; FFXIDat calls it “in mystery box”. | 9,592 |
| 3 | `0x8` | Allows use in a special My Room | 440 |
| 4 | `0x10` | Requires account-item delivery permission | 5,908 |
| 5 | `0x20` | Going by the values, crafted items that can carry their maker's signature. Not read by the client; name from FFXIDat. | 5,026 |
| 6 | `0x40` | Cannot be listed at auction | 15,582 |
| 10 | `0x400` | Usable item | 812 |
| 11 | `0x800` | Going by the values, can be equipped. Not read by the client. | 23,552 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 15,234 |
| 13 | `0x2000` | Cannot be delivered normally | 15,568 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 15,526 |
| 15 | `0x8000` | Rare: cannot hold another copy | 15,562 |
| 7–9, 16–31 | — | Never set in the files | 0 |

Example: 63,552 is `0x40 + 0x800 + 0x1000 + 0x2000 + 0x4000 + 0x8000`, used by War. Mask +2.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 5 | Armor | 23,552 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Yourself | 814 |
| 2 | `0x4` | Party member | 4 |
| 3 | `0x8` | Alliance member | 2 |
| 4 | `0x10` | Any player character | 2 |
| 5 | `0x20` | Enemy | 14 |
| 7 | `0x80` | Only a fallen character | 2 |
| 1, 6, 8–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 22,724 |
| 1 | Yourself | 810 |
| 5 | Yourself + Party member | 2 |
| 32 | Enemy | 14 |
| 157 | Yourself + Party member + Alliance member + Any player character + Fallen character | 2 |

`slots` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Sub | 664 |
| 4 | `0x10` | Head | 3,066 |
| 5 | `0x20` | Body | 6,120 |
| 6 | `0x40` | Hands | 2,778 |
| 7 | `0x80` | Legs | 2,782 |
| 8 | `0x100` | Feet | 2,688 |
| 9 | `0x200` | Neck | 1,070 |
| 10 | `0x400` | Waist | 912 |
| 11 | `0x800` | Left ear | 1,282 |
| 12 | `0x1000` | Right ear | 1,282 |
| 13 | `0x2000` | Left ring | 1,314 |
| 14 | `0x4000` | Right ring | 1,314 |
| 15 | `0x8000` | Back | 876 |
| 0, 2–3 | — | Never set in the files | 0 |

`slots` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 2 | Sub | 664 |
| 16 | Head | 3,066 |
| 32 | Body | 6,120 |
| 64 | Hands | 2,778 |
| 128 | Legs | 2,782 |
| 256 | Feet | 2,688 |
| 512 | Neck | 1,070 |
| 1,024 | Waist | 912 |
| 6,144 | Left ear + Right ear | 1,282 |
| 24,576 | Left ring + Right ring | 1,314 |
| 32,768 | Back | 876 |

`races` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Hume male | 22,806 |
| 2 | `0x4` | Hume female | 19,920 |
| 3 | `0x8` | Elvaan male | 22,806 |
| 4 | `0x10` | Elvaan female | 19,920 |
| 5 | `0x20` | Tarutaru male | 22,806 |
| 6 | `0x40` | Tarutaru female | 19,920 |
| 7 | `0x80` | Mithra | 19,920 |
| 8 | `0x100` | Galka | 22,806 |
| 0, 9–15 | — | Never set in the files | 0 |

`races` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | None | 156 |
| 2 | Hume male | 52 |
| 4 | Hume female | 52 |
| 6 | Hume male + Hume female | 16 |
| 8 | Elvaan male | 52 |
| 16 | Elvaan female | 52 |
| 24 | Elvaan male + Elvaan female | 16 |
| 32 | Tarutaru male | 28 |
| 64 | Tarutaru female | 28 |
| 96 | Tarutaru male + Tarutaru female | 40 |
| 128 | Mithra | 68 |
| 212 | Hume female + Elvaan female + Tarutaru female + Mithra | 186 |
| 256 | Galka | 68 |
| 298 | Hume male + Elvaan male + Tarutaru male + Galka | 3,072 |
| 510 | Every race and sex | 19,666 |

`jobs` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Warrior | 12,026 |
| 2 | `0x4` | Monk | 11,542 |
| 3 | `0x8` | White Mage | 11,144 |
| 4 | `0x10` | Black Mage | 10,702 |
| 5 | `0x20` | Red Mage | 12,798 |
| 6 | `0x40` | Thief | 11,712 |
| 7 | `0x80` | Paladin | 12,628 |
| 8 | `0x100` | Dark Knight | 12,260 |
| 9 | `0x200` | Beastmaster | 12,028 |
| 10 | `0x400` | Bard | 12,150 |
| 11 | `0x800` | Ranger | 11,538 |
| 12 | `0x1000` | Samurai | 11,654 |
| 13 | `0x2000` | Ninja | 11,384 |
| 14 | `0x4000` | Dragoon | 11,370 |
| 15 | `0x8000` | Summoner | 11,086 |
| 16 | `0x10000` | Blue Mage | 12,462 |
| 17 | `0x20000` | Corsair | 11,362 |
| 18 | `0x40000` | Puppetmaster | 10,952 |
| 19 | `0x80000` | Dancer | 11,408 |
| 20 | `0x100000` | Scholar | 10,630 |
| 21 | `0x200000` | Geomancer | 7,850 |
| 22 | `0x400000` | Rune Fencer | 9,238 |
| 0, 23–31 | — | Never set in the files | 0 |

Examples: 0 = none (160 records); 8,388,606 = every job (5,176 records); 40 = White Mage + Red Mage.

`descriptionMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Augmentation text with the main description | 22,760 |
| 1 | Augmentation text on a separate page | 792 |

`itemMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Nothing special | 23,550 |
| 3 | Only Luzaf's Ring | 2 |

`targetRange` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No area | 23,532 |
| 3 | Area radius step 3 | 2 |
| 8 | Area radius step 8 | 16 |
| 12 | Area radius step 12 | 2 |

`targetMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No area highlighting | 23,532 |
| 1 | Highlight actors inside the radius | 20 |

`actionType` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 2,898 |
| 1 | Force self as target | 20,616 |
| 2 | Default to self; targetMode 2 uses the selected target | 16 |
| 6 | Use the current input target | 6 |
| 13 | Use the current input target; shown as an attack on an enemy | 10 |
| 14 | Pick a target for an effect on enemies around it | 4 |
| 15 | Pick a fallen character | 2 |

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

`superior` values:

| Value | Examples | Records |
|---|---|---|
| 0 | Hexed Haubert, Hexed Domaru | 22,960 |
| 1 | Gefechtschaller, Wildheitschaller | 60 |
| 2 | Rav. Breastplate, Rav. Breastplate +1 | 16 |
| 3 | Oshosi Mask, Oshosi Mask +1 | 204 |
| 4 | Hope Masque, Perfection Masque | 208 |
| 5 | Revelation Masque, Revelation Plate. | 104 |

`charges` values:

| Uses | Examples | Records |
|---|---|---|
| 0 | Hexed Haubert, Hexed Domaru | 22,740 |
| 1 | Moogle Suit, Decennial Coat +1 | 364 |
| 3 | Emperor Band, Caliber Ring | 10 |
| 4 | Elixir Tank | 2 |
| 5 | Gaiardas Ring, Gaubious Ring | 34 |
| 7 | Chariot Band, Empress Band | 6 |
| 8 | Orange Tank, Apple Tank | 8 |
| 10 | Decennial Ring, Airmid's Gorget | 74 |
| 11 | Potion Tank, Kupofried's Ring | 6 |
| 12 | Bolt Belt, Tathlum Belt | 8 |
| 15 | Dominus Shield, Mist Slacks | 16 |
| 20 | Coated Shield, Absorbing Shield | 54 |
| 24 | Pellet Belt | 2 |
| 25 | Carpenter's Belt, Blacksmith's Blt. | 20 |
| 30 | Skeleton Robe, Mana Tunic | 94 |
| 40 | Water Tank | 2 |
| 50 | Oscar Scarf, Regen Cuirass | 92 |
| 100 | Reviler's Helm, Ecphoria Ring | 12 |
| 180 | Pelican Ring, Albatross Ring | 6 |
| 250 | Wailing Belt | 2 |

`castTime` values:

| Value | Time | Examples | Records |
|---|---|---|---|
| 0 | Instant, or cannot be used | Hexed Haubert, Hexed Domaru | 22,740 |
| 4 | 1⅓ seconds | Janus Guard, Orc Belt | 166 |
| 8 | 2⅔ seconds | Moogle Suit, Decennial Coat +1 | 234 |
| 9 | 3 seconds | Jester's Hat | 2 |
| 12 | 4 seconds | Gaiardas Ring, Gaubious Ring | 172 |
| 16 | 5⅓ seconds | Mana Tunic, Mana Cloak | 18 |
| 20 | 6⅔ seconds | Talaria, Portafurnace | 14 |
| 24 | 8 seconds | Dream Mittens +1, Decennial Tights +1 | 20 |
| 28 | 9⅓ seconds | Gargoyle Boots, Earth Greaves | 4 |
| 32 | 10⅔ seconds | Cumulus Masque +1, Airmid's Gorget | 160 |
| 40 | 13⅓ seconds | Dominus Shield, Reraise Gorget | 16 |
| 48 | 16 seconds | Blink Band | 2 |
| 56 | 18⅔ seconds | Stoneskin Torque | 2 |
| 64 | 21⅓ seconds | Mamool Ja Earring | 2 |

`reuseDelay` values:

| Value | Time | Examples | Records |
|---|---|---|---|
| 0 | No wait | Hexed Haubert, Hexed Domaru | 22,740 |
| 5 | 5 seconds | Allied Ring, Sprout Beret | 48 |
| 8 | 8 seconds | Kupo Masque, Dim. Ring (Holla) | 10 |
| 10 | 10 seconds | Signal Pearl, Tactics Pearl | 46 |
| 15 | 15 seconds | Gaiardas Ring, Gaubious Ring | 44 |
| 30 | 30 seconds | Moogle Suit, Decennial Coat +1 | 664 |

`reuseInterval` values:

| Value | Time | Examples | Records |
|---|---|---|---|
| 0 | No wait | Hexed Haubert, Hexed Domaru | 22,740 |
| 10 | 10 seconds | Poisona Ring, Drover's Mantle | 6 |
| 20 | 20 seconds | Invisible Mantle, Curaga Earring | 6 |
| 30 | 30 seconds | Stoneskin Torque | 2 |
| 36 | 36 seconds | Magic Slacks | 2 |
| 40 | 40 seconds | Haste Belt | 2 |
| 60 | 1 minute | Airmid's Gorget, Dragon Tank | 52 |
| 120 | 2 minutes | Reraise Gorget | 2 |
| 180 | 3 minutes | Dominus Shield, High Mana Cloak | 22 |
| 300 | 5 minutes | Gaiardas Ring, Gaubious Ring | 48 |
| 600 | 10 minutes | Skeleton Robe, Jester's Hat | 86 |
| 900 | 15 minutes | Oscar Scarf, Allied Ring | 38 |
| 1200 | 20 minutes | Pelican Ring, Albatross Ring | 6 |
| 1800 | 30 minutes | Talaria, Coated Shield | 88 |
| 2700 | 45 minutes | Megrim Crown | 2 |
| 3600 | 1 hour | Decennial Ring, Janus Guard | 206 |
| 7200 | 2 hours | Dream Mittens +1, Dream Boots +1 | 12 |
| 21600 | 6 hours | Signal Pearl | 2 |
| 28800 | 8 hours | Wailing Belt | 2 |
| 43200 | 12 hours | Mamool Ja Earring | 2 |
| 57600 | 16 hours | Town Mog. Shield, Nomad Mog. Shield | 4 |
| 72000 | 20 hours | Chocobo Shirt, Cumulus Masque +1 | 108 |
| 86400 | 1 day | Moogle Suit, Decennial Coat +1 | 94 |
| 216000 | 60 hours | Prishe's Boots +1, Moogle Sacoche | 4 |
| 604800 | 1 week | Otoko Yukata, Onago Yukata | 16 |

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

`itemLevel` values:

| Value | Examples | Records |
|---|---|---|
| 0 | Hexed Haubert, Hexed Domaru | 17,976 |
| 100 | Orvail Corona, Thurandaut Chapeau | 38 |
| 101 | Pak Corselet +1, Matamata Shield +1 | 6 |
| 105 | Tema. Headband, Temachtiani Shirt | 10 |
| 106 | Gorney Morion, Shneddick Chapeau | 44 |
| 107 | Enedron Glasses, Aiwon Gauntlets | 8 |
| 109 | Agoge Mask, Hes. Crown | 708 |
| 110 | Mikinaak Helm, Manibozho Beret | 30 |
| 113 | Cizin Helm, Otronif Mask | 54 |
| 114 | Aetosaur Helm, Shabti Armet | 30 |
| 115 | Quiahuiz Helm, Kaabnax Hat | 54 |
| 117 | Outrider Mask, Espial Cap | 34 |
| 118 | Fugacity Beret +1, Pixie Hairpin +1 | 52 |
| 119 | Pummeler's Mask +2, Anch. Crown +2 | 4,508 |

### Puppet

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 8,192 to 8,703. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties; each set bit enables a separate rule. | 0: no bit is ever set. |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 0 = never held as an item. |
| 0x0A | `kind` | `uint16_t` | Selects item-specific behavior and details. | 0. See `kind` values below. |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 10 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. See `sortKey` values below. |
| 0x0E | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | 0: no bit is ever set. |
| 0x10 | `slots` | `uint16_t` | Equipment positions allowed by this record. | Bit flags: each number is the sum of the masks of the bits that are on. See `slots` bits below. |
| 0x12 | `padding12` | `uint8_t[2]` | Padding | always 0 |
| 0x14 | `elementLoads` | `uint32_t` | Eight 4-bit automaton element loads; low nibble first. | Eight numbers of 0 to 5 packed together, 4 bits each. See the element order below. Example: 0x30 = 3 Ice; 0x500 = 5 Wind. |
| 0x18 | `level` | `uint16_t` | Required equipment level. | 0 in every record (not used for attachments). |
| 0x1A | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–31 | — | Never set in the files | 0 |

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 1,024 |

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

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

`slots` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Main | 250 |
| 1 | `0x2` | Sub | 246 |
| 2–15 | — | Never set in the files | 0 |

`slots` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Not equipment | 766 |
| 1 | Main | 12 |
| 2 | Sub | 8 |
| 3 | Main + Sub | 238 |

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
| 0x04 | `flags` | `uint32_t` | Item properties; each set bit enables a separate rule. | 0: no bit is ever set. |
| 0x08 | `stack` | `uint16_t` | Stored currency stack word. | 57599. See `stack` values below. |
| 0x0A | `kind` | `uint16_t` | Selects item-specific behavior and details. | 9. See `kind` values below. |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0. See `sortKey` values below. |
| 0x0E | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | 0: no bit is ever set. |
| 0x10 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x12 | `padding12` | `uint8_t[2]` | Padding | always 0 |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–31 | — | Never set in the files | 0 |

`stack` values:

| Value | Meaning | Records |
|---|---|---|
| 57599 | Unknown | 2 |

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 9 | Currency | 2 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Unknown | 2 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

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
| 0x04 | `flags` | `uint32_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack. |
| 0x0A | `kind` | `uint16_t` | Selects item-specific behavior and details. | 7 values: 1, 22, 23, 24, 25, 27, 32. See `kind` values below. |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 7,000 to 64,675. Lower numbers come first when the client sorts items. Each kind of item has its own range; see `sortKey` ranges below. |
| 0x0E | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x10 | `castTime` | `uint16_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. See `castTime` values below. |
| 0x12 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x14 | `placement` | `uint8_t[64]` | 64 bytes shared by grid cells, equipment gates and allowed-item bits. | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 14, 15, 16, 17, 18, 20, 21, 22, 24, 28, 31, 32, 33, 34, 35, 58, 63, 66, 74, 96, 99, 111, 120, 123, 192, 199, 206, 210, 218, 224, 226, 238, 240, 248, 249, 252, 254, 255 bytes. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Going by the values, internal items: game master gear such as Judge's Shield, test items and blank entries. Not read by the client. | 478 |
| 6 | `0x40` | Cannot be listed at auction | 1,832 |
| 7 | `0x80` | Going by the values, teaches something when used: spell scrolls and Corsair dice. A few other items have it too, such as fireflies. Not read by the client. | 1,152 |
| 9 | `0x200` | Going by the values, can be used from the item menu. Not read by the client. | 1,152 |
| 10 | `0x400` | Usable item | 1,152 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 1,832 |
| 13 | `0x2000` | Cannot be delivered normally | 1,832 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 1,830 |
| 15 | `0x8000` | Rare: cannot hold another copy | 1,830 |
| 0, 2–5, 8, 11, 16–31 | — | Never set in the files | 0 |

Example: 63,168 is `0x40 + 0x80 + 0x200 + 0x400 + 0x1000 + 0x2000 + 0x4000 + 0x8000`, used by Maze Voucher 01.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 1 | General item | 658 |
| 22 | Tabula, such as Maze Tabula M01 | 64 |
| 23 | Rune-type tabula, such as Maze Tabula R01 | 64 |
| 24 | Used in batches: Maze Voucher 01, Maze Voucher 02, Maze Voucher 03, Maze Voucher 04 | 128 |
| 25 | Such as Maze Rune 001, Maze Rune 002, Maze Rune 003, Maze Rune 004 | 1,024 |
| 27 | Storage slip | 72 |
| 32 | Such as Celestite (Acc.), Celestite (Evasion), Celestite (Attack), Celestite (Defense) | 38 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Yourself | 1,280 |
| 1–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 768 |
| 1 | Yourself | 1,280 |

For a grid shape, read the first 25 placement bytes as signed cells in a 5 × 5 grid.
Values below −1 mark blocked cells; cell index i maps to occupied-mask bit 24 − i.
For an allowed-item mask, bit n permits item 28800 + n; byte n/8 holds bit n%8.
Storage-slip contents come from [event scripts](ZoneEvents.md), rather than this 64-byte area.
The following bit counts cover the whole placement field, including records that use it as a grid shape.

| Bit | Mask in its byte | Allowed item in the mask interpretation | Records with bit set |
|---|---|---|---|
| 0 | `0x01` | 28800 | 1068 |
| 1 | `0x02` | 28801 | 1084 |
| 2 | `0x04` | 28802 | 1040 |
| 3 | `0x08` | 28803 | 920 |
| 4 | `0x10` | 28804 | 920 |
| 5 | `0x20` | 28805 | 960 |
| 6 | `0x40` | 28806 | 960 |
| 7 | `0x80` | 28807 | 920 |
| 8 | `0x01` | 28808 | 312 |
| 9 | `0x02` | 28809 | 364 |
| 10 | `0x04` | 28810 | 284 |
| 11 | `0x08` | 28811 | 246 |
| 12 | `0x10` | 28812 | 166 |
| 13 | `0x20` | 28813 | 166 |
| 14 | `0x40` | 28814 | 170 |
| 15 | `0x80` | 28815 | 170 |
| 16 | `0x01` | 28816 | 148 |
| 17 | `0x02` | 28817 | 156 |
| 18 | `0x04` | 28818 | 150 |
| 19 | `0x08` | 28819 | 146 |
| 20 | `0x10` | 28820 | 140 |
| 21 | `0x20` | 28821 | 136 |
| 22 | `0x40` | 28822 | 130 |
| 23 | `0x80` | 28823 | 130 |
| 24 | `0x01` | 28824 | 134 |
| 25 | `0x02` | 28825 | 132 |
| 26 | `0x04` | 28826 | 130 |
| 27 | `0x08` | 28827 | 128 |
| 28 | `0x10` | 28828 | 132 |
| 29 | `0x20` | 28829 | 130 |
| 30 | `0x40` | 28830 | 130 |
| 31 | `0x80` | 28831 | 130 |
| 32 | `0x01` | 28832 | 126 |
| 33 | `0x02` | 28833 | 134 |
| 34 | `0x04` | 28834 | 138 |
| 35 | `0x08` | 28835 | 134 |
| 36 | `0x10` | 28836 | 132 |
| 37 | `0x20` | 28837 | 122 |
| 38 | `0x40` | 28838 | 122 |
| 39 | `0x80` | 28839 | 122 |
| 40 | `0x01` | 28840 | 122 |
| 41 | `0x02` | 28841 | 122 |
| 42 | `0x04` | 28842 | 126 |
| 43 | `0x08` | 28843 | 122 |
| 44 | `0x10` | 28844 | 122 |
| 45 | `0x20` | 28845 | 122 |
| 46 | `0x40` | 28846 | 120 |
| 47 | `0x80` | 28847 | 120 |
| 48 | `0x01` | 28848 | 108 |
| 49 | `0x02` | 28849 | 120 |
| 50 | `0x04` | 28850 | 124 |
| 51 | `0x08` | 28851 | 116 |
| 52 | `0x10` | 28852 | 116 |
| 53 | `0x20` | 28853 | 116 |
| 54 | `0x40` | 28854 | 116 |
| 55 | `0x80` | 28855 | 116 |
| 56 | `0x01` | 28856 | 120 |
| 57 | `0x02` | 28857 | 124 |
| 58 | `0x04` | 28858 | 124 |
| 59 | `0x08` | 28859 | 120 |
| 60 | `0x10` | 28860 | 120 |
| 61 | `0x20` | 28861 | 120 |
| 62 | `0x40` | 28862 | 120 |
| 63 | `0x80` | 28863 | 120 |
| 64 | `0x01` | 28864 | 112 |
| 65 | `0x02` | 28865 | 120 |
| 66 | `0x04` | 28866 | 124 |
| 67 | `0x08` | 28867 | 120 |
| 68 | `0x10` | 28868 | 120 |
| 69 | `0x20` | 28869 | 120 |
| 70 | `0x40` | 28870 | 126 |
| 71 | `0x80` | 28871 | 126 |
| 72 | `0x01` | 28872 | 126 |
| 73 | `0x02` | 28873 | 130 |
| 74 | `0x04` | 28874 | 128 |
| 75 | `0x08` | 28875 | 130 |
| 76 | `0x10` | 28876 | 128 |
| 77 | `0x20` | 28877 | 130 |
| 78 | `0x40` | 28878 | 130 |
| 79 | `0x80` | 28879 | 126 |
| 80 | `0x01` | 28880 | 122 |
| 81 | `0x02` | 28881 | 128 |
| 82 | `0x04` | 28882 | 126 |
| 83 | `0x08` | 28883 | 122 |
| 84 | `0x10` | 28884 | 122 |
| 85 | `0x20` | 28885 | 122 |
| 86 | `0x40` | 28886 | 122 |
| 87 | `0x80` | 28887 | 122 |
| 88 | `0x01` | 28888 | 118 |
| 89 | `0x02` | 28889 | 126 |
| 90 | `0x04` | 28890 | 126 |
| 91 | `0x08` | 28891 | 122 |
| 92 | `0x10` | 28892 | 122 |
| 93 | `0x20` | 28893 | 136 |
| 94 | `0x40` | 28894 | 122 |
| 95 | `0x80` | 28895 | 122 |
| 96 | `0x01` | 28896 | 114 |
| 97 | `0x02` | 28897 | 126 |
| 98 | `0x04` | 28898 | 130 |
| 99 | `0x08` | 28899 | 132 |
| 100 | `0x10` | 28900 | 136 |
| 101 | `0x20` | 28901 | 134 |
| 102 | `0x40` | 28902 | 138 |
| 103 | `0x80` | 28903 | 138 |
| 104 | `0x01` | 28904 | 116 |
| 105 | `0x02` | 28905 | 136 |
| 106 | `0x04` | 28906 | 126 |
| 107 | `0x08` | 28907 | 134 |
| 108 | `0x10` | 28908 | 130 |
| 109 | `0x20` | 28909 | 126 |
| 110 | `0x40` | 28910 | 126 |
| 111 | `0x80` | 28911 | 122 |
| 112 | `0x01` | 28912 | 118 |
| 113 | `0x02` | 28913 | 126 |
| 114 | `0x04` | 28914 | 122 |
| 115 | `0x08` | 28915 | 122 |
| 116 | `0x10` | 28916 | 122 |
| 117 | `0x20` | 28917 | 122 |
| 118 | `0x40` | 28918 | 122 |
| 119 | `0x80` | 28919 | 120 |
| 120 | `0x01` | 28920 | 116 |
| 121 | `0x02` | 28921 | 124 |
| 122 | `0x04` | 28922 | 120 |
| 123 | `0x08` | 28923 | 120 |
| 124 | `0x10` | 28924 | 120 |
| 125 | `0x20` | 28925 | 120 |
| 126 | `0x40` | 28926 | 120 |
| 127 | `0x80` | 28927 | 120 |
| 128 | `0x01` | 28928 | 116 |
| 129 | `0x02` | 28929 | 120 |
| 130 | `0x04` | 28930 | 116 |
| 131 | `0x08` | 28931 | 116 |
| 132 | `0x10` | 28932 | 116 |
| 133 | `0x20` | 28933 | 116 |
| 134 | `0x40` | 28934 | 116 |
| 135 | `0x80` | 28935 | 116 |
| 136 | `0x01` | 28936 | 116 |
| 137 | `0x02` | 28937 | 120 |
| 138 | `0x04` | 28938 | 120 |
| 139 | `0x08` | 28939 | 120 |
| 140 | `0x10` | 28940 | 120 |
| 141 | `0x20` | 28941 | 120 |
| 142 | `0x40` | 28942 | 120 |
| 143 | `0x80` | 28943 | 120 |
| 144 | `0x01` | 28944 | 112 |
| 145 | `0x02` | 28945 | 120 |
| 146 | `0x04` | 28946 | 124 |
| 147 | `0x08` | 28947 | 116 |
| 148 | `0x10` | 28948 | 116 |
| 149 | `0x20` | 28949 | 116 |
| 150 | `0x40` | 28950 | 116 |
| 151 | `0x80` | 28951 | 116 |
| 152 | `0x01` | 28952 | 116 |
| 153 | `0x02` | 28953 | 124 |
| 154 | `0x04` | 28954 | 124 |
| 155 | `0x08` | 28955 | 124 |
| 156 | `0x10` | 28956 | 124 |
| 157 | `0x20` | 28957 | 124 |
| 158 | `0x40` | 28958 | 124 |
| 159 | `0x80` | 28959 | 124 |
| 160 | `0x01` | 28960 | 116 |
| 161 | `0x02` | 28961 | 120 |
| 162 | `0x04` | 28962 | 120 |
| 163 | `0x08` | 28963 | 120 |
| 164 | `0x10` | 28964 | 120 |
| 165 | `0x20` | 28965 | 120 |
| 166 | `0x40` | 28966 | 120 |
| 167 | `0x80` | 28967 | 120 |
| 168 | `0x01` | 28968 | 120 |
| 169 | `0x02` | 28969 | 120 |
| 170 | `0x04` | 28970 | 120 |
| 171 | `0x08` | 28971 | 116 |
| 172 | `0x10` | 28972 | 116 |
| 173 | `0x20` | 28973 | 116 |
| 174 | `0x40` | 28974 | 116 |
| 175 | `0x80` | 28975 | 116 |
| 176 | `0x01` | 28976 | 116 |
| 177 | `0x02` | 28977 | 120 |
| 178 | `0x04` | 28978 | 124 |
| 179 | `0x08` | 28979 | 120 |
| 180 | `0x10` | 28980 | 120 |
| 181 | `0x20` | 28981 | 120 |
| 182 | `0x40` | 28982 | 120 |
| 183 | `0x80` | 28983 | 120 |
| 184 | `0x01` | 28984 | 120 |
| 185 | `0x02` | 28985 | 124 |
| 186 | `0x04` | 28986 | 120 |
| 187 | `0x08` | 28987 | 120 |
| 188 | `0x10` | 28988 | 120 |
| 189 | `0x20` | 28989 | 120 |
| 190 | `0x40` | 28990 | 120 |
| 191 | `0x80` | 28991 | 120 |
| 192 | `0x01` | 28992 | 116 |
| 193 | `0x02` | 28993 | 124 |
| 194 | `0x04` | 28994 | 124 |
| 195 | `0x08` | 28995 | 120 |
| 196 | `0x10` | 28996 | 120 |
| 197 | `0x20` | 28997 | 120 |
| 198 | `0x40` | 28998 | 120 |
| 199 | `0x80` | 28999 | 120 |
| 200–511 | — | Never set | 0 |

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

`castTime` values:

| Value | Time | Examples | Records |
|---|---|---|---|
| 0 | Instant, or cannot be used | Maze Tabula M01, Maze Tabula M02 | 128 |
| 4 | 1⅓ seconds | Maze Voucher 01, Maze Voucher 02 | 1,920 |

### Species

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 61,440 to 61,951. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `speciesNumber` | `uint32_t` | Species number: `itemId` - 61440. | 0 to 511; step 1. |
| 0x08 | `displayName` | `char[32]` | Fixed internal species label, NUL-terminated and zero-filled. | 1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14 bytes before NUL. 127 distinct NUL-terminated byte strings; zero-filled. |
| 0x28 | `kind` | `uint16_t` | Species category value copied into item data. | 20 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19. See `kind` values below. |
| 0x2A | `levelIndex` | `uint16_t` | Species level-table index. | 0 to 255; step 1; 256 distinct values. |
| 0x2C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0 to 190. Lower numbers come first in the species list; related species are next to each other. 0 = Belladonna, Yztarg and blank records. |
| 0x2E | `copiedWords` | `uint16_t[2]` | Two words retained in the item-history snapshot. | 0, 1, 2. |
| 0x32 | `padding32` | `uint8_t[2]` | Padding | always 0 |
| 0x34 | `abilities` | `uint32_t[16]` | Sixteen packed species ability entries. | 0 to 4294905477; step 1; 1147 distinct values. |

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None (blank record) | 304 |
| 1 | Aquans: Crab, Pugil, Sea Monk … | 40 |
| 2 | Amorphs: Worm, Slime, Hecteyes … | 46 |
| 3 | No species uses it yet; all its records are blank | 82 |
| 4 | No species uses it yet; all its records are blank | 8 |
| 5 | No species uses it yet; all its records are blank | 40 |
| 6 | Vermin: Bee, Beetle, Crawler … | 82 |
| 7 | No species uses it yet; all its records are blank | 8 |
| 8 | No species uses it yet; all its records are blank | 36 |
| 9 | No species uses it yet; all its records are blank | 12 |
| 10 | No species uses it yet; all its records are blank | 42 |
| 11 | No species uses it yet; all its records are blank | 36 |
| 12 | Birds: Bird, Cockatrice, Roc … | 44 |
| 13 | Beasts: Rabbit, Behemoth, Tiger … | 58 |
| 14 | Plantoids: Funguar, Morbol, Mandragora … | 62 |
| 15 | Lizards: Lizard, Raptor, Adamantoise … | 38 |
| 16 | No species uses it yet; all its records are blank | 14 |
| 17 | No species uses it yet; all its records are blank | 4 |
| 18 | No species uses it yet; all its records are blank | 56 |
| 19 | Visitors from another world: Slime, She-Slime, Spriggan … | 12 |

`copiedWords` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Unknown | 1,850 |
| 1 | Unknown | 106 |
| 2 | Unknown | 92 |

### Instinct

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 29,696 to 30,719. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint32_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x08 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack. |
| 0x0A | `kind` | `uint16_t` | Selects item-specific behavior and details. | 30. See `kind` values below. |
| 0x0C | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 4 to 999. Lower numbers come first. Each species has three numbers in a row (Rabbit Instinct I, II and III are 4, 5 and 6); job instincts end at 800; 999 = blank record. |
| 0x0E | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | 0: no bit is ever set. |
| 0x10 | `level` | `uint16_t` | Required equipment level. | 1 in every record. |
| 0x12 | `slots` | `uint16_t` | Equipment positions allowed by this record. | 0: no bit is ever set. |
| 0x14 | `races` | `uint16_t` | Playable race and sex combinations allowed. | Bit flags: each number is the sum of the masks of the bits that are on. See `races` bits below. |
| 0x16 | `padding16` | `uint8_t[2]` | Padding | always 0 |
| 0x18 | `jobs` | `uint32_t` | Jobs allowed; bit number equals job number. | 0: no bit is ever set. |
| 0x1C | `cost` | `uint16_t` | Monstrosity instinct cost. | 1 to 30 = points the instinct uses up when equipped: 2 to 8 for most first and second instincts, 15 for job instincts. 255 = blank record. |
| 0x1E | `charges` | `uint8_t` | Maximum item charges. | 0 = no charges, in every record. |
| 0x1F | `castTime` | `uint8_t` | Time used by item casting. | 0 = instant, in every record. |
| 0x20 | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | 0 in every record. |
| 0x22 | `padding22` | `uint8_t[2]` | Padding | always 0 |
| 0x24 | `reuseInterval` | `uint32_t` | Interval between item uses. | 0 in every record. |
| 0x28 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x2A | `padding2A` | `uint8_t[2]` | Padding | always 0 |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 11 | `0x800` | Going by the values, can be equipped. Not read by the client. | 2,048 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 2,048 |
| 0–10, 13–31 | — | Never set in the files | 0 |

Example: 6,144 is `0x800 + 0x1000`, used by Rabbit Ins. I.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 30 | Monstrosity instinct | 2,048 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

`slots` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

`races` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Hume male | 2,048 |
| 2 | `0x4` | Hume female | 2,048 |
| 3 | `0x8` | Elvaan male | 2,048 |
| 4 | `0x10` | Elvaan female | 2,048 |
| 5 | `0x20` | Tarutaru male | 2,048 |
| 6 | `0x40` | Tarutaru female | 2,048 |
| 7 | `0x80` | Mithra | 2,048 |
| 8 | `0x100` | Galka | 2,048 |
| 0, 9–15 | — | Never set in the files | 0 |

`races` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 510 | Every race and sex | 2,048 |

`jobs` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–31 | — | Never set in the files | 0 |

### Objective

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 57,344 to 61,431. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `attributes` | `uint32_t` | Stored date tag in decimal YYYYMMDD form; 0 means no date. Copied to history. | 59 values: 0, 20131211, 20140121, 20140213, 20140318, 20140408, 20140515, 20140617, 20140708, 20140812, 20140909, 20141007, 20141110, 20141210, 20150115, 20150217, 20150317, 20150514, 20150625, 20150805, 20150915, 20151110, 20160210, 20160405, 20160510, 20160607, 20160803, 20160906, 20161012, 20170210, 20170310, 20170404, 20170510, 20170705, 20170911, 20171011, 20171110, 20180110, 20180312, 20180510, 20180806, 20191111, 20200310, 20200708, 20200910, 20201110, 20210112, 20210610, 20210910, 20211210, 20220310, 20220711, 20221011, 20230210, 20240701, 20241201, 20260511, 20261110, 20261210. See `attributes` values below. |
| 0x08 | `repeatable` | `uint32_t` | Repeatability word used by objective menus. | 2 values: 0, 1. See `repeatable` values below. |
| 0x0C | `requiredCount` | `int32_t` | Progress needed to complete the objective. | 0 to 500,000. How many times to do the task; 0 = blank record, or no count is shown. Most common: 1 (First Step Forward), 5 (Harvesting: East Ronfaure), 10 (Deal 10-20 Damage). All values: 0, 1, 2, 3, 4, 5, 9, 10, 12, 15, 20, 30, 50, 75, 80, 100, 150, 180, 200, 250, 300, 500, 600, 750, 1000, 1200, 1800, 2000, 2500, 2700, 3600, 5000, 5400, 7200, 10000, 20000, 30000, 100000, 200000, 300000, 500000. |
| 0x10 | `sparks` | `int32_t` | Sparks of Eminence reward. | 0 to 9,999. Sparks of Eminence given; 0 = none. Most common: 100 (First Step Forward), 300 (Deal 10-20 Damage), 500 (Weapon Skills I). All values: 0, 1, 3, 10, 11, 12, 13, 14, 15, 16, 17, 50, 60, 70, 80, 100, 110, 120, 130, 150, 160, 170, 180, 200, 250, 300, 400, 500, 750, 1000, 1250, 1500, 1750, 2000, 2250, 3000, 5000, 7388, 9999. |
| 0x14 | `experience` | `int32_t` | Experience reward. | 0 to 37,339. Experience points given; 0 = none. Most common: 300 (First Step Forward), 500 (Vanquish One Enemy), 2,500 (Deal 10-20 Damage). |
| 0x18 | `capacityPoints` | `int32_t` | Capacity point reward. | 0 to 30,000. Capacity points given; 0 = none. Most common: 100 (Conflict: Rala Waterways I), 1,000 (Subjugation: Valkurm Imperator (UC)), 5,000 (Subjugation: Putraxia). All values: 0, 1, 100, 150, 200, 300, 500, 600, 700, 800, 900, 1000, 1100, 1200, 1250, 1300, 1400, 1500, 1600, 1700, 1800, 1900, 2000, 2100, 2200, 2300, 2400, 2500, 2600, 2700, 2800, 2900, 3000, 3100, 3200, 3300, 3400, 3500, 3600, 3700, 3800, 3900, 4000, 4100, 4200, 4300, 4400, 4500, 4600, 4700, 4800, 4900, 5000, 5100, 5200, 10000, 30000. |
| 0x1C | `accolades` | `int32_t` | Unity accolade reward. | 0 to 1,000. Unity accolades given; 0 = none. Most common: 5 (Conflict: West Ronfaure), 30 (Harvesting: Ceizak Battlegrounds II), 500 (Van. Beasts w. Magic A (UC)). All values: 0, 1, 5, 6, 7, 8, 10, 11, 12, 13, 16, 17, 18, 20, 25, 30, 50, 100, 200, 300, 400, 500, 1000. |

`attributes` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No date | 4,996 |
| 20131211 | 2013-12-11 date tag | 322 |
| 20140121 | 2014-01-21 date tag | 160 |
| 20140213 | 2014-02-13 date tag | 138 |
| 20140318 | 2014-03-18 date tag | 92 |
| 20140408 | 2014-04-08 date tag | 90 |
| 20140515 | 2014-05-15 date tag | 162 |
| 20140617 | 2014-06-17 date tag | 48 |
| 20140708 | 2014-07-08 date tag | 40 |
| 20140812 | 2014-08-12 date tag | 82 |
| 20140909 | 2014-09-09 date tag | 32 |
| 20141007 | 2014-10-07 date tag | 62 |
| 20141110 | 2014-11-10 date tag | 378 |
| 20141210 | 2014-12-10 date tag | 40 |
| 20150115 | 2015-01-15 date tag | 12 |
| 20150217 | 2015-02-17 date tag | 184 |
| 20150317 | 2015-03-17 date tag | 78 |
| 20150514 | 2015-05-14 date tag | 138 |
| 20150625 | 2015-06-25 date tag | 120 |
| 20150805 | 2015-08-05 date tag | 136 |
| 20150915 | 2015-09-15 date tag | 22 |
| 20151110 | 2015-11-10 date tag | 148 |
| 20160210 | 2016-02-10 date tag | 6 |
| 20160405 | 2016-04-05 date tag | 2 |
| 20160510 | 2016-05-10 date tag | 34 |
| 20160607 | 2016-06-07 date tag | 8 |
| 20160803 | 2016-08-03 date tag | 6 |
| 20160906 | 2016-09-06 date tag | 4 |
| 20161012 | 2016-10-12 date tag | 4 |
| 20170210 | 2017-02-10 date tag | 6 |
| 20170310 | 2017-03-10 date tag | 80 |
| 20170404 | 2017-04-04 date tag | 190 |
| 20170510 | 2017-05-10 date tag | 16 |
| 20170705 | 2017-07-05 date tag | 22 |
| 20170911 | 2017-09-11 date tag | 18 |
| 20171011 | 2017-10-11 date tag | 4 |
| 20171110 | 2017-11-10 date tag | 18 |
| 20180110 | 2018-01-10 date tag | 18 |
| 20180312 | 2018-03-12 date tag | 18 |
| 20180510 | 2018-05-10 date tag | 6 |
| 20180806 | 2018-08-06 date tag | 44 |
| 20191111 | 2019-11-11 date tag | 4 |
| 20200310 | 2020-03-10 date tag | 2 |
| 20200708 | 2020-07-08 date tag | 2 |
| 20200910 | 2020-09-10 date tag | 2 |
| 20201110 | 2020-11-10 date tag | 4 |
| 20210112 | 2021-01-12 date tag | 2 |
| 20210610 | 2021-06-10 date tag | 6 |
| 20210910 | 2021-09-10 date tag | 4 |
| 20211210 | 2021-12-10 date tag | 4 |
| 20220310 | 2022-03-10 date tag | 4 |
| 20220711 | 2022-07-11 date tag | 4 |
| 20221011 | 2022-10-11 date tag | 4 |
| 20230210 | 2023-02-10 date tag | 4 |
| 20240701 | 2024-07-01 date tag | 18 |
| 20241201 | 2024-12-01 date tag | 16 |
| 20260511 | 2026-05-11 date tag | 64 |
| 20261110 | 2026-11-10 date tag | 14 |
| 20261210 | 2026-12-10 date tag | 34 |

`repeatable` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Cannot repeat | 7,000 |
| 1 | Can repeat | 1,176 |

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
| 0x04 | `category` | `uint8_t` | Guide list category. | 7 values: 0, 1, 2, 3, 4, 5, 6. See `category` values below. |
| 0x05 | `padding5` | `uint8_t[1]` | Padding | always 0 |
| 0x06 | `characterCount` | `uint16_t` | Number of valid character IDs in characters. | 0, 4, 7, 11, 14, 56. Number of entries in the list; 0 = empty list. |
| 0x08 | `characters` | `uint32_t[64]` | Guide-entry resource IDs; remaining entries are zero. | 0 to 63208; step 1; 104 distinct values. |

`category` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Empty list | 20 |
| 1 | Basics | 2 |
| 2 | Growing Your Character | 2 |
| 3 | Story Content | 2 |
| 4 | Early Content | 2 |
| 5 | Intermediate Content | 2 |
| 6 | Advanced Content | 2 |

### GridLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 28,672 to 29,695. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack. |
| 0x08 | `kind` | `uint16_t` | Selects item-specific behavior and details. | 6 values: 1, 22, 23, 24, 25, 27. See `kind` values below. |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 7,000 to 64,671. Lower numbers come first when the client sorts items. Each kind of item has its own range; see [Grid](#grid). |
| 0x0C | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x0E | `castTime` | `uint16_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. Read it as in [Grid](#grid). |
| 0x10 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x12 | `padding12` | `uint8_t[2]` | Padding | always 0 |
| 0x14 | `placement` | `uint8_t[64]` | 64 bytes shared by grid cells, equipment gates and allowed-item bits. | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 14, 15, 16, 17, 18, 24, 31, 32, 58, 63, 66, 74, 96, 111, 120, 123, 192, 199, 206, 210, 218, 224, 226, 238, 240, 248, 249, 252, 254, 255 bytes. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 6 | `0x40` | Cannot be listed at auction | 1,346 |
| 7 | `0x80` | Going by the values, teaches something when used: spell scrolls and Corsair dice. A few other items have it too, such as fireflies. Not read by the client. | 1,152 |
| 9 | `0x200` | Going by the values, can be used from the item menu. Not read by the client. | 1,152 |
| 10 | `0x400` | Usable item | 1,152 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 1,346 |
| 13 | `0x2000` | Cannot be delivered normally | 1,346 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 1,344 |
| 15 | `0x8000` | Rare: cannot hold another copy | 1,344 |
| 0–5, 8, 11 | — | Never set in the files | 0 |

Example: 63,168 is `0x40 + 0x80 + 0x200 + 0x400 + 0x1000 + 0x2000 + 0x4000 + 0x8000`, used by Maze Voucher 01.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 1 | General item | 704 |
| 22 | Tabula, such as Maze Tabula M01 | 64 |
| 23 | Rune-type tabula, such as Maze Tabula R01 | 64 |
| 24 | Used in batches: Maze Voucher 01, Maze Voucher 02, Maze Voucher 03, Maze Voucher 04 | 128 |
| 25 | Such as Maze Rune 001, Maze Rune 002, Maze Rune 003, Maze Rune 004 | 1,024 |
| 27 | Storage slip | 64 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Yourself | 1,280 |
| 1–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 768 |
| 1 | Yourself | 1,280 |

For a grid shape, read the first 25 placement bytes as signed cells in a 5 × 5 grid.
Values below −1 mark blocked cells; cell index i maps to occupied-mask bit 24 − i.
For an allowed-item mask, bit n permits item 28800 + n; byte n/8 holds bit n%8.
Storage-slip contents come from [event scripts](ZoneEvents.md), rather than this 64-byte area.
The following bit counts cover the whole placement field, including records that use it as a grid shape.

| Bit | Mask in its byte | Allowed item in the mask interpretation | Records with bit set |
|---|---|---|---|
| 0 | `0x01` | 28800 | 1030 |
| 1 | `0x02` | 28801 | 1046 |
| 2 | `0x04` | 28802 | 1040 |
| 3 | `0x08` | 28803 | 920 |
| 4 | `0x10` | 28804 | 920 |
| 5 | `0x20` | 28805 | 922 |
| 6 | `0x40` | 28806 | 922 |
| 7 | `0x80` | 28807 | 920 |
| 8 | `0x01` | 28808 | 312 |
| 9 | `0x02` | 28809 | 326 |
| 10 | `0x04` | 28810 | 246 |
| 11 | `0x08` | 28811 | 208 |
| 12 | `0x10` | 28812 | 128 |
| 13 | `0x20` | 28813 | 128 |
| 14 | `0x40` | 28814 | 132 |
| 15 | `0x80` | 28815 | 132 |
| 16 | `0x01` | 28816 | 130 |
| 17 | `0x02` | 28817 | 138 |
| 18 | `0x04` | 28818 | 134 |
| 19 | `0x08` | 28819 | 134 |
| 20 | `0x10` | 28820 | 130 |
| 21 | `0x20` | 28821 | 130 |
| 22 | `0x40` | 28822 | 130 |
| 23 | `0x80` | 28823 | 130 |
| 24 | `0x01` | 28824 | 130 |
| 25 | `0x02` | 28825 | 130 |
| 26 | `0x04` | 28826 | 126 |
| 27 | `0x08` | 28827 | 126 |
| 28 | `0x10` | 28828 | 130 |
| 29 | `0x20` | 28829 | 130 |
| 30 | `0x40` | 28830 | 130 |
| 31 | `0x80` | 28831 | 130 |
| 32 | `0x01` | 28832 | 126 |
| 33 | `0x02` | 28833 | 134 |
| 34 | `0x04` | 28834 | 138 |
| 35 | `0x08` | 28835 | 134 |
| 36 | `0x10` | 28836 | 132 |
| 37 | `0x20` | 28837 | 122 |
| 38 | `0x40` | 28838 | 122 |
| 39 | `0x80` | 28839 | 122 |
| 40 | `0x01` | 28840 | 122 |
| 41 | `0x02` | 28841 | 122 |
| 42 | `0x04` | 28842 | 126 |
| 43 | `0x08` | 28843 | 122 |
| 44 | `0x10` | 28844 | 122 |
| 45 | `0x20` | 28845 | 122 |
| 46 | `0x40` | 28846 | 120 |
| 47 | `0x80` | 28847 | 120 |
| 48 | `0x01` | 28848 | 108 |
| 49 | `0x02` | 28849 | 120 |
| 50 | `0x04` | 28850 | 124 |
| 51 | `0x08` | 28851 | 116 |
| 52 | `0x10` | 28852 | 116 |
| 53 | `0x20` | 28853 | 116 |
| 54 | `0x40` | 28854 | 116 |
| 55 | `0x80` | 28855 | 116 |
| 56 | `0x01` | 28856 | 120 |
| 57 | `0x02` | 28857 | 124 |
| 58 | `0x04` | 28858 | 124 |
| 59 | `0x08` | 28859 | 120 |
| 60 | `0x10` | 28860 | 120 |
| 61 | `0x20` | 28861 | 120 |
| 62 | `0x40` | 28862 | 120 |
| 63 | `0x80` | 28863 | 120 |
| 64 | `0x01` | 28864 | 112 |
| 65 | `0x02` | 28865 | 120 |
| 66 | `0x04` | 28866 | 124 |
| 67 | `0x08` | 28867 | 120 |
| 68 | `0x10` | 28868 | 120 |
| 69 | `0x20` | 28869 | 120 |
| 70 | `0x40` | 28870 | 126 |
| 71 | `0x80` | 28871 | 126 |
| 72 | `0x01` | 28872 | 126 |
| 73 | `0x02` | 28873 | 130 |
| 74 | `0x04` | 28874 | 128 |
| 75 | `0x08` | 28875 | 130 |
| 76 | `0x10` | 28876 | 128 |
| 77 | `0x20` | 28877 | 130 |
| 78 | `0x40` | 28878 | 130 |
| 79 | `0x80` | 28879 | 126 |
| 80 | `0x01` | 28880 | 122 |
| 81 | `0x02` | 28881 | 128 |
| 82 | `0x04` | 28882 | 126 |
| 83 | `0x08` | 28883 | 122 |
| 84 | `0x10` | 28884 | 122 |
| 85 | `0x20` | 28885 | 122 |
| 86 | `0x40` | 28886 | 122 |
| 87 | `0x80` | 28887 | 122 |
| 88 | `0x01` | 28888 | 118 |
| 89 | `0x02` | 28889 | 126 |
| 90 | `0x04` | 28890 | 126 |
| 91 | `0x08` | 28891 | 122 |
| 92 | `0x10` | 28892 | 122 |
| 93 | `0x20` | 28893 | 136 |
| 94 | `0x40` | 28894 | 122 |
| 95 | `0x80` | 28895 | 122 |
| 96 | `0x01` | 28896 | 114 |
| 97 | `0x02` | 28897 | 126 |
| 98 | `0x04` | 28898 | 130 |
| 99 | `0x08` | 28899 | 132 |
| 100 | `0x10` | 28900 | 136 |
| 101 | `0x20` | 28901 | 134 |
| 102 | `0x40` | 28902 | 138 |
| 103 | `0x80` | 28903 | 138 |
| 104 | `0x01` | 28904 | 116 |
| 105 | `0x02` | 28905 | 136 |
| 106 | `0x04` | 28906 | 126 |
| 107 | `0x08` | 28907 | 134 |
| 108 | `0x10` | 28908 | 130 |
| 109 | `0x20` | 28909 | 126 |
| 110 | `0x40` | 28910 | 126 |
| 111 | `0x80` | 28911 | 122 |
| 112 | `0x01` | 28912 | 118 |
| 113 | `0x02` | 28913 | 126 |
| 114 | `0x04` | 28914 | 122 |
| 115 | `0x08` | 28915 | 122 |
| 116 | `0x10` | 28916 | 122 |
| 117 | `0x20` | 28917 | 122 |
| 118 | `0x40` | 28918 | 122 |
| 119 | `0x80` | 28919 | 120 |
| 120 | `0x01` | 28920 | 116 |
| 121 | `0x02` | 28921 | 124 |
| 122 | `0x04` | 28922 | 120 |
| 123 | `0x08` | 28923 | 120 |
| 124 | `0x10` | 28924 | 120 |
| 125 | `0x20` | 28925 | 120 |
| 126 | `0x40` | 28926 | 120 |
| 127 | `0x80` | 28927 | 120 |
| 128 | `0x01` | 28928 | 116 |
| 129 | `0x02` | 28929 | 120 |
| 130 | `0x04` | 28930 | 116 |
| 131 | `0x08` | 28931 | 116 |
| 132 | `0x10` | 28932 | 116 |
| 133 | `0x20` | 28933 | 116 |
| 134 | `0x40` | 28934 | 116 |
| 135 | `0x80` | 28935 | 116 |
| 136 | `0x01` | 28936 | 116 |
| 137 | `0x02` | 28937 | 120 |
| 138 | `0x04` | 28938 | 120 |
| 139 | `0x08` | 28939 | 120 |
| 140 | `0x10` | 28940 | 120 |
| 141 | `0x20` | 28941 | 120 |
| 142 | `0x40` | 28942 | 120 |
| 143 | `0x80` | 28943 | 120 |
| 144 | `0x01` | 28944 | 112 |
| 145 | `0x02` | 28945 | 120 |
| 146 | `0x04` | 28946 | 124 |
| 147 | `0x08` | 28947 | 116 |
| 148 | `0x10` | 28948 | 116 |
| 149 | `0x20` | 28949 | 116 |
| 150 | `0x40` | 28950 | 116 |
| 151 | `0x80` | 28951 | 116 |
| 152 | `0x01` | 28952 | 116 |
| 153 | `0x02` | 28953 | 124 |
| 154 | `0x04` | 28954 | 124 |
| 155 | `0x08` | 28955 | 124 |
| 156 | `0x10` | 28956 | 124 |
| 157 | `0x20` | 28957 | 124 |
| 158 | `0x40` | 28958 | 124 |
| 159 | `0x80` | 28959 | 124 |
| 160 | `0x01` | 28960 | 116 |
| 161 | `0x02` | 28961 | 120 |
| 162 | `0x04` | 28962 | 120 |
| 163 | `0x08` | 28963 | 120 |
| 164 | `0x10` | 28964 | 120 |
| 165 | `0x20` | 28965 | 120 |
| 166 | `0x40` | 28966 | 120 |
| 167 | `0x80` | 28967 | 120 |
| 168 | `0x01` | 28968 | 120 |
| 169 | `0x02` | 28969 | 120 |
| 170 | `0x04` | 28970 | 120 |
| 171 | `0x08` | 28971 | 116 |
| 172 | `0x10` | 28972 | 116 |
| 173 | `0x20` | 28973 | 116 |
| 174 | `0x40` | 28974 | 116 |
| 175 | `0x80` | 28975 | 116 |
| 176 | `0x01` | 28976 | 116 |
| 177 | `0x02` | 28977 | 120 |
| 178 | `0x04` | 28978 | 124 |
| 179 | `0x08` | 28979 | 120 |
| 180 | `0x10` | 28980 | 120 |
| 181 | `0x20` | 28981 | 120 |
| 182 | `0x40` | 28982 | 120 |
| 183 | `0x80` | 28983 | 120 |
| 184 | `0x01` | 28984 | 120 |
| 185 | `0x02` | 28985 | 124 |
| 186 | `0x04` | 28986 | 120 |
| 187 | `0x08` | 28987 | 120 |
| 188 | `0x10` | 28988 | 120 |
| 189 | `0x20` | 28989 | 120 |
| 190 | `0x40` | 28990 | 120 |
| 191 | `0x80` | 28991 | 120 |
| 192 | `0x01` | 28992 | 116 |
| 193 | `0x02` | 28993 | 124 |
| 194 | `0x04` | 28994 | 124 |
| 195 | `0x08` | 28995 | 120 |
| 196 | `0x10` | 28996 | 120 |
| 197 | `0x20` | 28997 | 120 |
| 198 | `0x40` | 28998 | 120 |
| 199 | `0x80` | 28999 | 120 |
| 200–511 | — | Never set | 0 |

### ArmorLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 10,240 to 28,671. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack. |
| 0x08 | `kind` | `uint16_t` | Selects item-specific behavior and details. | 5. See `kind` values below. |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0 to 51,099. Lower numbers come first when the client sorts items. Each kind of item has its own range; see [Armor](#armor). |
| 0x0C | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x0E | `level` | `uint16_t` | Required equipment level. | 1 to 99 = job level needed to equip it. 127 = above any job level, so nobody can equip it: Ma'iitsoh Haube, Blistering Sallet (4,214). |
| 0x10 | `slots` | `uint16_t` | Equipment positions allowed by this record. | Bit flags: each number is the sum of the masks of the bits that are on. See `slots` bits below. |
| 0x12 | `races` | `uint16_t` | Playable race and sex combinations allowed. | Bit flags: each number is the sum of the masks of the bits that are on. See `races` bits below. |
| 0x14 | `jobs` | `uint32_t` | Jobs allowed; bit number equals job number. | Bit flags: each number is the sum of the masks of the bits that are on. See `jobs` bits below. |
| 0x18 | `shieldSize` | `uint16_t` | Going by the values, shield size. Only shields have one; every other piece of armor stores 0. | 0 = not a shield; 1 = small, such as Chocobo Shield; 2 = such as Maple Shield; 3 = such as Kite Shield; 4 = large, such as Tower Shield; 5 = Aegis; 6 = Ochain |
| 0x1A | `charges` | `uint8_t` | Maximum item charges. | 0 = not an item with charges; otherwise the number of uses. Read it as in [Armor](#armor). |
| 0x1B | `castTime` | `uint8_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. Read it as in [Armor](#armor). |
| 0x1C | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | Seconds. 0 = no wait. Read it as in [Armor](#armor). |
| 0x1E | `padding1E` | `uint8_t[2]` | Padding | always 0 |
| 0x20 | `reuseInterval` | `uint32_t` | Interval between item uses. | Seconds. 0 = no wait. Read it as in [Armor](#armor). |
| 0x24 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (15 different items). Read it as in [Armor](#armor). |
| 0x26 | `itemLevel` | `uint8_t` | Item-level label used by equipment details. | 0 = no item level; otherwise the item level shown on the item, from 100 to 119. Read it as in [Armor](#armor). |
| 0x27 | `descriptionMode` | `uint8_t` | Selects an equipment detail layout. | 0. See `descriptionMode` values below. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 3 | `0x8` | Allows use in a special My Room | 248 |
| 4 | `0x10` | Requires account-item delivery permission | 8,484 |
| 5 | `0x20` | Going by the values, crafted items that can carry their maker's signature. Not read by the client; name from FFXIDat. | 4,134 |
| 6 | `0x40` | Cannot be listed at auction | 11,548 |
| 10 | `0x400` | Usable item | 630 |
| 11 | `0x800` | Going by the values, can be equipped. Not read by the client. | 18,432 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 11,360 |
| 13 | `0x2000` | Cannot be delivered normally | 11,536 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 11,494 |
| 15 | `0x8000` | Rare: cannot hold another copy | 12,166 |
| 0–2, 7–9 | — | Never set in the files | 0 |

Example: 63,568 is `0x10 + 0x40 + 0x800 + 0x1000 + 0x2000 + 0x4000 + 0x8000`, used by Ma'iitsoh Haube.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 5 | Armor | 18,432 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Yourself | 632 |
| 2 | `0x4` | Party member | 6 |
| 5 | `0x20` | Enemy | 10 |
| 1, 3–4, 6–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 17,786 |
| 1 | Yourself | 630 |
| 4 | Party member | 4 |
| 5 | Yourself + Party member | 2 |
| 32 | Enemy | 10 |

`slots` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Sub | 426 |
| 4 | `0x10` | Head | 2,024 |
| 5 | `0x20` | Body | 6,324 |
| 6 | `0x40` | Hands | 1,846 |
| 7 | `0x80` | Legs | 1,836 |
| 8 | `0x100` | Feet | 1,776 |
| 9 | `0x200` | Neck | 752 |
| 10 | `0x400` | Waist | 738 |
| 11 | `0x800` | Left ear | 972 |
| 12 | `0x1000` | Right ear | 972 |
| 13 | `0x2000` | Left ring | 1,024 |
| 14 | `0x4000` | Right ring | 1,024 |
| 15 | `0x8000` | Back | 714 |
| 0, 2–3 | — | Never set in the files | 0 |

`slots` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 2 | Sub | 426 |
| 16 | Head | 2,024 |
| 32 | Body | 6,324 |
| 64 | Hands | 1,846 |
| 128 | Legs | 1,836 |
| 256 | Feet | 1,776 |
| 512 | Neck | 752 |
| 1,024 | Waist | 738 |
| 6,144 | Left ear + Right ear | 972 |
| 24,576 | Left ring + Right ring | 1,024 |
| 32,768 | Back | 714 |

`races` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Hume male | 17,952 |
| 2 | `0x4` | Hume female | 13,754 |
| 3 | `0x8` | Elvaan male | 17,952 |
| 4 | `0x10` | Elvaan female | 13,754 |
| 5 | `0x20` | Tarutaru male | 17,952 |
| 6 | `0x40` | Tarutaru female | 13,754 |
| 7 | `0x80` | Mithra | 13,754 |
| 8 | `0x100` | Galka | 17,952 |
| 0, 9–15 | — | Never set in the files | 0 |

`races` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 2 | Hume male | 44 |
| 4 | Hume female | 44 |
| 6 | Hume male + Hume female | 16 |
| 8 | Elvaan male | 44 |
| 16 | Elvaan female | 44 |
| 24 | Elvaan male + Elvaan female | 16 |
| 32 | Tarutaru male | 28 |
| 64 | Tarutaru female | 28 |
| 96 | Tarutaru male + Tarutaru female | 32 |
| 128 | Mithra | 60 |
| 212 | Hume female + Elvaan female + Tarutaru female + Mithra | 124 |
| 256 | Galka | 60 |
| 298 | Hume male + Elvaan male + Tarutaru male + Galka | 4,322 |
| 510 | Every race and sex | 13,570 |

`jobs` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Warrior | 11,088 |
| 2 | `0x4` | Monk | 10,844 |
| 3 | `0x8` | White Mage | 10,536 |
| 4 | `0x10` | Black Mage | 10,120 |
| 5 | `0x20` | Red Mage | 11,950 |
| 6 | `0x40` | Thief | 11,066 |
| 7 | `0x80` | Paladin | 11,758 |
| 8 | `0x100` | Dark Knight | 11,450 |
| 9 | `0x200` | Beastmaster | 11,268 |
| 10 | `0x400` | Bard | 11,446 |
| 11 | `0x800` | Ranger | 10,836 |
| 12 | `0x1000` | Samurai | 10,944 |
| 13 | `0x2000` | Ninja | 10,642 |
| 14 | `0x4000` | Dragoon | 10,672 |
| 15 | `0x8000` | Summoner | 10,422 |
| 16 | `0x10000` | Blue Mage | 11,686 |
| 17 | `0x20000` | Corsair | 10,746 |
| 18 | `0x40000` | Puppetmaster | 10,328 |
| 19 | `0x80000` | Dancer | 10,778 |
| 20 | `0x100000` | Scholar | 10,004 |
| 21 | `0x200000` | Geomancer | 5,962 |
| 22 | `0x400000` | Rune Fencer | 7,202 |
| 0, 23–31 | — | Never set in the files | 0 |

Examples: 0 = none (0 records); 8,388,606 = every job (3,894 records); 130 = Warrior + Paladin.

`descriptionMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Augmentation text with the main description | 18,432 |

### SpeciesLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 61,440 to 61,951. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `speciesNumber` | `uint16_t` | Species number: `itemId` - 61440. | 0 to 511; step 1. |
| 0x06 | `displayName` | `char[32]` | Fixed internal species label, NUL-terminated and zero-filled. | 1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14 bytes before NUL. 127 distinct NUL-terminated byte strings; zero-filled. |
| 0x26 | `kind` | `uint16_t` | Species category value copied into item data. | 20 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19. See `kind` values below. |
| 0x28 | `levelIndex` | `uint16_t` | Species level-table index. | 0 to 255; step 1; 256 distinct values. |
| 0x2A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0 to 190. Lower numbers come first in the species list; related species are next to each other. 0 = Belladonna, Yztarg and blank records. |
| 0x2C | `copiedWords` | `uint16_t[2]` | Two words retained in the item-history snapshot. | 0, 1, 2. |
| 0x30 | `abilities` | `uint32_t[16]` | Sixteen packed species ability entries. | 0 to 4294905477; step 1; 1162 distinct values. |

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None (blank record) | 304 |
| 1 | Aquans: Crab, Pugil, Sea Monk … | 40 |
| 2 | Amorphs: Worm, Slime, Hecteyes … | 46 |
| 3 | No species uses it yet; all its records are blank | 82 |
| 4 | No species uses it yet; all its records are blank | 8 |
| 5 | No species uses it yet; all its records are blank | 40 |
| 6 | Vermin: Bee, Beetle, Crawler … | 82 |
| 7 | No species uses it yet; all its records are blank | 8 |
| 8 | No species uses it yet; all its records are blank | 36 |
| 9 | No species uses it yet; all its records are blank | 12 |
| 10 | No species uses it yet; all its records are blank | 42 |
| 11 | No species uses it yet; all its records are blank | 36 |
| 12 | Birds: Bird, Cockatrice, Roc … | 44 |
| 13 | Beasts: Rabbit, Behemoth, Tiger … | 58 |
| 14 | Plantoids: Funguar, Morbol, Mandragora … | 62 |
| 15 | Lizards: Lizard, Raptor, Adamantoise … | 38 |
| 16 | No species uses it yet; all its records are blank | 14 |
| 17 | No species uses it yet; all its records are blank | 4 |
| 18 | No species uses it yet; all its records are blank | 56 |
| 19 | Visitors from another world: Slime, She-Slime, Spriggan … | 12 |

`copiedWords` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Unknown | 1,850 |
| 1 | Unknown | 106 |
| 2 | Unknown | 92 |

### InstinctLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 29,696 to 30,719. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack. |
| 0x08 | `kind` | `uint16_t` | Selects item-specific behavior and details. | 30. See `kind` values below. |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 4 to 999. Lower numbers come first. Each species has three numbers in a row (Rabbit Instinct I, II and III are 4, 5 and 6); job instincts end at 800; 999 = blank record. |
| 0x0C | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | 0: no bit is ever set. |
| 0x0E | `level` | `uint16_t` | Required equipment level. | 1 in every record. |
| 0x10 | `slots` | `uint16_t` | Equipment positions allowed by this record. | 0: no bit is ever set. |
| 0x12 | `races` | `uint16_t` | Playable race and sex combinations allowed. | Bit flags: each number is the sum of the masks of the bits that are on. See `races` bits below. |
| 0x14 | `jobs` | `uint32_t` | Jobs allowed; bit number equals job number. | 0: no bit is ever set. |
| 0x18 | `cost` | `uint16_t` | Monstrosity instinct cost. | 1 to 30 = points the instinct uses up when equipped: 2 to 8 for most first and second instincts, 15 for job instincts. 255 = blank record. |
| 0x1A | `charges` | `uint8_t` | Maximum item charges. | 0 = not an item with charges; otherwise the number of uses. Read it as in [Instinct](#instinct). |
| 0x1B | `castTime` | `uint8_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. Read it as in [Instinct](#instinct). |
| 0x1C | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | Seconds. 0 = no wait. Read it as in [Instinct](#instinct). |
| 0x1E | `padding1E` | `uint8_t[2]` | Padding | always 0 |
| 0x20 | `reuseInterval` | `uint32_t` | Interval between item uses. | 0 in every record. |
| 0x24 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |
| 0x26 | `padding26` | `uint8_t[2]` | Padding | always 0 |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 11 | `0x800` | Going by the values, can be equipped. Not read by the client. | 2,048 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 2,048 |
| 0–10, 13–15 | — | Never set in the files | 0 |

Example: 6,144 is `0x800 + 0x1000`, used by Rabbit Ins. I.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 30 | Monstrosity instinct | 2,048 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

`slots` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

`races` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Hume male | 2,048 |
| 2 | `0x4` | Hume female | 2,048 |
| 3 | `0x8` | Elvaan male | 2,048 |
| 4 | `0x10` | Elvaan female | 2,048 |
| 5 | `0x20` | Tarutaru male | 2,048 |
| 6 | `0x40` | Tarutaru female | 2,048 |
| 7 | `0x80` | Mithra | 2,048 |
| 8 | `0x100` | Galka | 2,048 |
| 0, 9–15 | — | Never set in the files | 0 |

`races` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 510 | Every race and sex | 2,048 |

`jobs` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–31 | — | Never set in the files | 0 |

### GeneralLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 0 to 10,239. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack; 12 = stacks of 12; 99 = stacks of 99. |
| 0x08 | `kind` | `uint16_t` | Selects item-specific behavior and details. | 18 values: 1, 2, 6, 7, 10, 11, 12, 14, 15, 16, 17, 18, 19, 20, 21, 26, 28, 29. See `kind` values below. |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 3 values: 100, 200, 65000. See `sortKey` values below. |
| 0x0C | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x0E | `element` | `uint16_t` | Element glyph; 65535 means no element. | 9 values: 0, 1, 2, 3, 4, 5, 6, 7, 65535. See `element` values below. |
| 0x10 | `storage` | `uint16_t` | Storage spaces supplied by a furnishing. | Number of Mog House storage slots the furnishing adds; 0 = none. Items that are not furnishings store 0 or 1, which has no effect. Read it as in [General](#general). |
| 0x12 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (7 different items). Read it as in [General](#general). |
| 0x14 | `padding14` | `uint8_t[1]` | Padding | always 0 |
| 0x15 | `learnedKind` | `uint8_t` | Selects the learned-resource family. | 2 values: 0, 3. See `learnedKind` values below. |
| 0x16 | `learnedId` | `uint16_t` | Number of the learned resource. | 0 to 232. 0 = nothing. With `learnedKind` 3 it is an automaton attachment number. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 4 | `0x10` | Requires account-item delivery permission | 1,950 |
| 5 | `0x20` | Going by the values, crafted items that can carry their maker's signature. Not read by the client; name from FFXIDat. | 410 |
| 6 | `0x40` | Cannot be listed at auction | 7,068 |
| 8 | `0x100` | Linkshell, pearlsack or linkpearl. | 12 |
| 10 | `0x400` | Usable item | 142 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 7,514 |
| 13 | `0x2000` | Cannot be delivered normally | 7,032 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 6,518 |
| 15 | `0x8000` | Rare: cannot hold another copy | 6,200 |
| 0–3, 7, 9, 11 | — | Never set in the files | 0 |

Example: 61,504 is `0x40 + 0x1000 + 0x2000 + 0x4000 + 0x8000`, used by Mog Pell (Red).

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 1 | General item | 10,038 |
| 2 | Quest item to trade or hand in: testimonies, orbs, chips, invitations | 202 |
| 6 | Linkshell item | 8 |
| 7 | Item used or traded: food, medicine, scrolls, keys, tools | 138 |
| 10 | Furnishing | 768 |
| 11 | Gardening seed | 16 |
| 12 | Flowerpot | 12 |
| 14 | Mannequin | 16 |
| 15 | Battlefield codex | 4 |
| 16 | Chocobo raising and racing items, such as Chocobo Egg and VCS Reg. Card | 22 |
| 17 | Chocobo racing ticket | 4 |
| 18 | Soul plate | 6 |
| 19 | Soul reflector | 4 |
| 20 | Assault log | 10 |
| 21 | Lottery ticket | 2 |
| 26 | Evolith | 2 |
| 28 | Legion Pass | 2 |
| 29 | Grimoire, such as Diligence Grimoire | 10 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 100 | Chest, coffer and dungeon keys | 138 |
| 200 | Other usable items | 48 |
| 65000 | Everything else | 11,078 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 5 | `0x20` | Enemy | 190 |
| 6 | `0x40` | Object or other non-player target, such as a door, chest or harvesting point | 190 |
| 0–4, 7–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 11,074 |
| 96 | Enemy + Object | 190 |

`element` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Fire | 112 |
| 1 | Ice | 84 |
| 2 | Wind | 82 |
| 3 | Earth | 148 |
| 4 | Lightning | 74 |
| 5 | Water | 80 |
| 6 | Light | 112 |
| 7 | Dark | 104 |
| 65535 | No element | 10,468 |

`learnedKind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 11,136 |
| 3 | Automaton attachment | 128 |

### ObjectiveLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 57,344 to 61,431. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `attributes` | `uint32_t` | Stored date tag in decimal YYYYMMDD form; 0 means no date. Copied to history. | 10 values: 0, 1, 20131211, 20140121, 20140213, 20140318, 20140408, 20140515, 20140617, 20140708. See `attributes` values below. |
| 0x08 | `repeatable` | `uint32_t` | Repeatability word used by objective menus. | 2 values: 0, 1. See `repeatable` values below. |
| 0x0C | `requiredCount` | `int32_t` | Progress needed to complete the objective. | 0 to 300,000. How many times to do the task; 0 = blank record, or no count is shown. Most common: 1 (First Step Forward), 5 (Harvesting: East Ronfaure), 10 (Deal 10-20 Damage). All values: 0, 1, 3, 5, 10, 15, 20, 30, 50, 100, 150, 200, 250, 300, 500, 750, 1000, 2000, 5000, 10000, 20000, 30000, 100000, 200000, 300000. |
| 0x10 | `sparks` | `int32_t` | Sparks of Eminence reward. | 0 to 5,000. Sparks of Eminence given; 0 = none. Most common: 100 (First Step Forward), 250 (Subjugation: Jaggedy-Eared Jack), 500 (Weapon Skills I). All values: 0, 3, 10, 11, 12, 13, 14, 15, 16, 17, 50, 60, 70, 80, 100, 110, 120, 130, 150, 160, 170, 200, 250, 300, 500, 1000, 2000, 3000, 5000. |
| 0x14 | `experience` | `int32_t` | Experience reward. | 0 to 10,000. Experience points given; 0 = none. Most common: 300 (First Step Forward), 500 (Vanquish One Enemy), 2,500 (Deal 10-20 Damage). All values: 0, 10, 100, 150, 200, 250, 300, 500, 550, 600, 650, 700, 750, 800, 850, 900, 1000, 1500, 2500, 5000, 6000, 7000, 10000. |
| 0x18 | `capacityPoints` | `int32_t` | Capacity point reward. | 0 to 1,250. Capacity points given; 0 = none. Most common: 100 (Conflict: Rala Waterways I), 1,250 (Lair Reives: Ceizak Battlegrounds). All values: 0, 100, 1250. |

`attributes` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No date | 7,100 |
| 1 | Unknown | 2 |
| 20131211 | 2013-12-11 date tag | 340 |
| 20140121 | 2014-01-21 date tag | 162 |
| 20140213 | 2014-02-13 date tag | 138 |
| 20140318 | 2014-03-18 date tag | 92 |
| 20140408 | 2014-04-08 date tag | 90 |
| 20140515 | 2014-05-15 date tag | 162 |
| 20140617 | 2014-06-17 date tag | 50 |
| 20140708 | 2014-07-08 date tag | 40 |

`repeatable` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Cannot repeat | 7,348 |
| 1 | Can repeat | 828 |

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
| 0x04 | `flags` | `uint16_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack; 12 = stacks of 12; 99 = stacks of 99. |
| 0x08 | `kind` | `uint16_t` | Selects item-specific behavior and details. | 6 values: 1, 2, 3, 7, 8, 15. See `kind` values below. |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 4 values: 0, 1, 200, 65000. See `sortKey` values below. |
| 0x0C | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x0E | `castTime` | `uint16_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. Read it as in [Usable](#usable). |
| 0x10 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (32 different items). Read it as in [Usable](#usable). |
| 0x12 | `padding12` | `uint8_t[1]` | Padding | always 0 |
| 0x13 | `learnedKind` | `uint8_t` | Selects the learned-resource family. | 3 values: 0, 1, 2. See `learnedKind` values below. |
| 0x14 | `learnedId` | `uint16_t` | Number of the learned resource. | 0 to 840. 0 = nothing. With `learnedKind` 1 it is a spell number; with 2 an ability number; with 3 an automaton attachment number. |
| 0x16 | `targetRange` | `uint8_t` | Selects the radius of the target display. | 0. See `targetRange` values below. |
| 0x17 | `targetMode` | `uint8_t` | Selects the item target query mode. | 0. See `targetMode` values below. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 3 | `0x8` | Allows use in a special My Room | 1,972 |
| 4 | `0x10` | Requires account-item delivery permission | 342 |
| 5 | `0x20` | Going by the values, crafted items that can carry their maker's signature. Not read by the client; name from FFXIDat. | 450 |
| 6 | `0x40` | Cannot be listed at auction | 830 |
| 7 | `0x80` | Going by the values, teaches something when used: spell scrolls and Corsair dice. A few other items have it too, such as fireflies. Not read by the client. | 1,056 |
| 9 | `0x200` | Going by the values, can be used from the item menu. Not read by the client. | 8,148 |
| 10 | `0x400` | Usable item | 8,150 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 740 |
| 13 | `0x2000` | Cannot be delivered normally | 788 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 596 |
| 15 | `0x8000` | Rare: cannot hold another copy | 1,152 |
| 0–2, 8, 11 | — | Never set in the files | 0 |

Example: 1,544 is `0x8 + 0x200 + 0x400`, used by Fire Cluster.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 1 | General item | 4,218 |
| 2 | Items traded or handed in, such as Tjn. Wildgrass | 2 |
| 3 | Fish | 156 |
| 7 | Item used or traded: food, medicine, scrolls, keys, tools | 3,768 |
| 8 | Synthesis crystal | 32 |
| 15 | Battlefield codex | 16 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Crystals | 32 |
| 1 | Crystal clusters | 16 |
| 200 | Other usable items | 8,138 |
| 65000 | Everything else | 6 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Yourself | 8,114 |
| 2 | `0x4` | Party member | 4 |
| 3 | `0x8` | Alliance member | 4 |
| 4 | `0x10` | Any player character | 4 |
| 5 | `0x20` | Enemy | 70 |
| 6 | `0x40` | Object or other non-player target, such as a door, chest or harvesting point | 12 |
| 1, 7–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 8 |
| 1 | Yourself | 8,110 |
| 29 | Yourself + Party member + Alliance member + Any player character | 4 |
| 32 | Enemy | 58 |
| 96 | Enemy + Object | 12 |

`learnedKind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 7,168 |
| 1 | Learnable spell/action | 966 |
| 2 | Command ability | 58 |

`targetRange` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No area | 8,192 |

`targetMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No area highlighting | 8,192 |

### WeaponLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 16,384 to 21,503. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties; each set bit enables a separate rule. | Bit flags: each number is the sum of the masks of the bits that are on. See `flags` bits below. |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack; 12 = stacks of 12; 99 = stacks of 99. |
| 0x08 | `kind` | `uint16_t` | Selects item-specific behavior and details. | 3 values: 0, 1, 4. See `kind` values below. |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 9,845 to 65,099. Lower numbers come first when the client sorts items. Each kind of item has its own range; see [Weapon](#weapon). |
| 0x0C | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | Bit flags: each number is the sum of the masks of the bits that are on. See `targets` bits below. |
| 0x0E | `level` | `uint16_t` | Required equipment level. | 1 to 99 = job level needed to equip it. 255 = blank record (1,024). |
| 0x10 | `slots` | `uint16_t` | Equipment positions allowed by this record. | Bit flags: each number is the sum of the masks of the bits that are on. See `slots` bits below. |
| 0x12 | `races` | `uint16_t` | Playable race and sex combinations allowed. | Bit flags: each number is the sum of the masks of the bits that are on. See `races` bits below. |
| 0x14 | `jobs` | `uint32_t` | Jobs allowed; bit number equals job number. | Bit flags: each number is the sum of the masks of the bits that are on. See `jobs` bits below. |
| 0x18 | `damage` | `uint16_t` | Weapon damage. | 0 to 7,996. 0 = no damage value. Real weapons go up to 403. Pet food, automaton oils and pet broths hold larger numbers, which are not weapon damage. |
| 0x1A | `delay` | `uint16_t` | Weapon attack delay. | 0 to 65,506, in 1/60 second: 240 is 4 seconds between attacks. 0 = no delay value. 999 fills the field on items that never attack, such as animators and sachets. Pet broths hold 2,195 to 2,295, which are not delays. Sword Strap holds 65,506, which is −30 as a signed number; its description says weapon delay −3%. |
| 0x1C | `damagePerSecond` | `uint16_t` | Going by the values, damage per second times 100: `damage * 6000 / delay`, rounded to the nearest whole number; ties round to even. Ten items go past 65,535 and keep only the low 16 bits. 0 when the item has no damage or delay. | 0 to 63,529, in hundredths: 1,250 means 12.5 damage per second. 0 = no damage or delay. |
| 0x1E | `skill` | `uint16_t` | Weapon skill family. | 21 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 25, 26, 27, 41, 42, 45, 48, 255. See `skill` values below. |
| 0x20 | `motion` | `uint8_t` | Offset added when selecting an actor motion; 255 disables motion class 0x7A. | 0 to 5 = motion group; 255 = none. Read it as in [Weapon](#weapon). |
| 0x21 | `padding21` | `uint8_t[3]` | Padding | always 0 |
| 0x24 | `charges` | `uint8_t` | Maximum item charges. | 0 = not an item with charges; otherwise the number of uses. Read it as in [Weapon](#weapon). |
| 0x25 | `castTime` | `uint8_t` | Time used by item casting. | Thirds of a second: divide by 3 to get seconds. Read it as in [Weapon](#weapon). |
| 0x26 | `reuseDelay` | `uint16_t` | Delay before using the item after equipping it. | Seconds. 0 = no wait. Read it as in [Weapon](#weapon). |
| 0x28 | `reuseInterval` | `uint32_t` | Interval between item uses. | Seconds. 0 = no wait. Read it as in [Weapon](#weapon). |
| 0x2C | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link; otherwise an item number (50 different items). Read it as in [Weapon](#weapon). |
| 0x2E | `itemLevel` | `uint8_t` | Item-level label used by equipment details. | 0 = no item level; otherwise the item level shown on the item, from 100 to 119. Read it as in [Weapon](#weapon). |
| 0x2F | `descriptionMode` | `uint8_t` | Selects an equipment detail layout. | 0. See `descriptionMode` values below. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 3 | `0x8` | Allows use in a special My Room | 48 |
| 4 | `0x10` | Requires account-item delivery permission | 1,552 |
| 5 | `0x20` | Going by the values, crafted items that can carry their maker's signature. Not read by the client; name from FFXIDat. | 2,440 |
| 6 | `0x40` | Cannot be listed at auction | 5,884 |
| 10 | `0x400` | Usable item | 246 |
| 11 | `0x800` | Going by the values, can be equipped. Not read by the client. | 9,216 |
| 12 | `0x1000` | Cannot be sold to NPC shops | 5,870 |
| 13 | `0x2000` | Cannot be delivered normally | 5,878 |
| 14 | `0x4000` | Cannot be traded or sold in a bazaar | 5,832 |
| 15 | `0x8000` | Rare: cannot hold another copy | 6,018 |
| 0–2, 7–9 | — | Never set in the files | 0 |

Example: 63,552 is `0x40 + 0x800 + 0x1000 + 0x2000 + 0x4000 + 0x8000`, used by Chaosbringer.

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 1,108 |
| 1 | General item | 1,024 |
| 4 | Weapon | 8,108 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Yourself | 202 |
| 2 | `0x4` | Party member | 22 |
| 3 | `0x8` | Alliance member | 10 |
| 4 | `0x10` | Any player character | 10 |
| 5 | `0x20` | Enemy | 34 |
| 7 | `0x80` | Only a fallen character | 4 |
| 1, 6, 8–15 | — | Never set in the files | 0 |

`targets` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Cannot be used on a target | 9,992 |
| 1 | Yourself | 192 |
| 4 | Party member | 12 |
| 29 | Yourself + Party member + Alliance member + Any player character | 6 |
| 32 | Enemy | 34 |
| 157 | Yourself + Party member + Alliance member + Any player character + Fallen character | 4 |

`slots` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Main | 8,198 |
| 1 | `0x2` | Sub | 5,158 |
| 2 | `0x4` | Ranged | 1,064 |
| 3 | `0x8` | Ammo | 810 |
| 4–15 | — | Never set in the files | 0 |

`slots` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 1 | Main | 3,208 |
| 2 | Sub | 168 |
| 3 | Main + Sub | 4,990 |
| 4 | Ranged | 1,064 |
| 8 | Ammo | 810 |

`races` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Hume male | 8,094 |
| 2 | `0x4` | Hume female | 8,094 |
| 3 | `0x8` | Elvaan male | 8,094 |
| 4 | `0x10` | Elvaan female | 8,094 |
| 5 | `0x20` | Tarutaru male | 8,094 |
| 6 | `0x40` | Tarutaru female | 8,094 |
| 7 | `0x80` | Mithra | 8,094 |
| 8 | `0x100` | Galka | 8,094 |
| 0, 9–15 | — | Never set in the files | 0 |

`races` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | None | 2,134 |
| 2 | Hume male | 2 |
| 4 | Hume female | 2 |
| 8 | Elvaan male | 2 |
| 16 | Elvaan female | 2 |
| 96 | Tarutaru male + Tarutaru female | 2 |
| 128 | Mithra | 2 |
| 256 | Galka | 2 |
| 510 | Every race and sex | 8,092 |

`jobs` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Warrior | 3,478 |
| 2 | `0x4` | Monk | 1,486 |
| 3 | `0x8` | White Mage | 1,638 |
| 4 | `0x10` | Black Mage | 1,684 |
| 5 | `0x20` | Red Mage | 2,132 |
| 6 | `0x40` | Thief | 2,134 |
| 7 | `0x80` | Paladin | 2,480 |
| 8 | `0x100` | Dark Knight | 3,036 |
| 9 | `0x200` | Beastmaster | 2,050 |
| 10 | `0x400` | Bard | 1,944 |
| 11 | `0x800` | Ranger | 2,386 |
| 12 | `0x1000` | Samurai | 1,836 |
| 13 | `0x2000` | Ninja | 2,168 |
| 14 | `0x4000` | Dragoon | 1,768 |
| 15 | `0x8000` | Summoner | 1,598 |
| 16 | `0x10000` | Blue Mage | 1,324 |
| 17 | `0x20000` | Corsair | 1,452 |
| 18 | `0x40000` | Puppetmaster | 1,334 |
| 19 | `0x80000` | Dancer | 1,398 |
| 20 | `0x100000` | Scholar | 1,566 |
| 21 | `0x200000` | Geomancer | 1,630 |
| 22 | `0x400000` | Rune Fencer | 1,692 |
| 0, 23–31 | — | Never set in the files | 0 |

Examples: 0 = none (2,134 records); 8,388,606 = every job (720 records); 66 = Warrior + Thief.

`skill` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | No weapon-family label | 614 |
| 1 | Hand-to-Hand | 1,668 |
| 2 | Dagger | 702 |
| 3 | Sword | 1,806 |
| 4 | Great Sword | 388 |
| 5 | Axe | 386 |
| 6 | Great Axe | 368 |
| 7 | Scythe | 370 |
| 8 | Polearm | 466 |
| 9 | Katana | 388 |
| 10 | Great Katana | 356 |
| 11 | Club | 600 |
| 12 | Staff | 698 |
| 25 | Archery | 410 |
| 26 | Marksmanship | 566 |
| 27 | Throwing | 152 |
| 41 | String Instr. | 60 |
| 42 | Wind Instr. | 116 |
| 45 | Handbell | 10 |
| 48 | Fishing Tackle | 112 |
| 255 | No weapon-family label; hides equipment requirements | 4 |

`descriptionMode` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Augmentation text with the main description | 10,240 |

### PuppetLegacy

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `uint32_t` | Number of this item or resource. Other files and network messages use the same number. | 8,192 to 8,703. The number is the item itself; each range belongs to one layout, as in the file list below. |
| 0x04 | `flags` | `uint16_t` | Item properties; each set bit enables a separate rule. | 0: no bit is ever set. |
| 0x06 | `stack` | `uint16_t` | Maximum units in one inventory slot. | 1 = does not stack. |
| 0x08 | `kind` | `uint16_t` | Selects item-specific behavior and details. | 0. See `kind` values below. |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 10 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. See `sortKey` values below. |
| 0x0C | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | 0: no bit is ever set. |
| 0x0E | `slots` | `uint16_t` | Equipment positions allowed by this record. | Bit flags: each number is the sum of the masks of the bits that are on. See `slots` bits below. |
| 0x10 | `elementLoads` | `uint32_t` | Eight 4-bit automaton element loads; low nibble first. | Eight numbers of 0 to 5 packed together, 4 bits each. See the element order below. Example: 0x30 = 3 Ice; 0x500 = 5 Wind. |
| 0x14 | `level` | `uint16_t` | Required equipment level. | 0 in every record (not used for attachments). |
| 0x16 | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | None | 1,024 |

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

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

`slots` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Main | 144 |
| 1 | `0x2` | Sub | 140 |
| 2–15 | — | Never set in the files | 0 |

`slots` totals in the files:

| Total | Bits it contains | Records |
|---|---|---|
| 0 | Not equipment | 872 |
| 1 | Main | 12 |
| 2 | Sub | 8 |
| 3 | Main + Sub | 132 |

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
| 0x04 | `flags` | `uint16_t` | Item properties; each set bit enables a separate rule. | 0: no bit is ever set. |
| 0x06 | `stack` | `uint16_t` | Stored currency stack word. | 57599. See `stack` values below. |
| 0x08 | `kind` | `uint16_t` | Selects item-specific behavior and details. | 9. See `kind` values below. |
| 0x0A | `sortKey` | `uint16_t` | Item ordering/category key copied into inventory item data. | 0. See `sortKey` values below. |
| 0x0C | `targets` | `uint16_t` | Allowed-target mask passed to item-use selection. | 0: no bit is ever set. |
| 0x0E | `firstVersionId` | `uint16_t` | Going by the values, item number of the first version of this item. Every Excalibur stage points to item 18276. 0 = no link to a first version. The client copies it into the item history. | 0 = no link, in every record. |

`flags` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

`stack` values:

| Value | Meaning | Records |
|---|---|---|
| 57599 | Unknown | 2 |

`kind` values:

| Value | Meaning | Records |
|---|---|---|
| 9 | Currency | 2 |

`sortKey` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Unknown | 2 |

`targets` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0–15 | — | Never set in the files | 0 |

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

### IconHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `format` | `uint8_t` | Texture mode byte: bit 7 enables the trailing compression-tag path; bits 4–6 select the texture mode. | 145. |
| 0x01 | `name` | `char[16]` | 16-byte texture-cache key, padded with spaces; not a NUL-terminated filename. | 13,617 distinct 16-byte keys; space-padded ASCII. |
| 0x11 | `headerSize` | `uint32_t` | Size of the bitmap-style header after the key. | 40. |
| 0x15 | `width` | `uint32_t` | Image width. | 32 pixels. |
| 0x19 | `height` | `uint32_t` | Image height. | 32 pixels. |
| 0x1D | `planes` | `uint16_t` | Bitmap plane count. | 1. |
| 0x1F | `bitCount` | `uint16_t` | Bits per source pixel; 8 uses palette indices and 32 stores direct color. | 8 bits. |
| 0x21 | `compression` | `uint32_t` | Bitmap compression word. | 0. |
| 0x25 | `imageSize` | `uint32_t` | Stored bitmap image-size word. | 0. |
| 0x29 | `xPixelsPerMeter` | `uint32_t` | Bitmap horizontal density word. | 0. |
| 0x2D | `yPixelsPerMeter` | `uint32_t` | Bitmap vertical density word. | 0. |
| 0x31 | `colorsUsed` | `uint32_t` | Bitmap color-count word. | 0. |
| 0x35 | `outputFormat` | `uint32_t` | Output color depth; also sets palette entry size. | 32 bits. |

`format` bits; counts include every record in this struct.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Stored, not used by the client | 118,788 |
| 4 | `0x10` | Texture selection mode 1 | 118,788 |
| 7 | `0x80` | Check the trailing compression tag | 118,788 |
| 1–3, 5–6 | — | Never set in the files | 0 |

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
| 0x02 | `rowWord` | `uint16_t` | Unknown | 0. |
| 0x04 | `conditions` | `uint32_t[4]` | Four conditions; all must pass. High byte is operation; low 24 bits hold operands. | 0 to 117440523; step 1; 517 distinct values. |

| Value | Meaning | Records |
|---|---|---|
| 0 | No condition | 453,506 |
| 1 | Quest flag | 2,872 |
| 2 | All jobs named by the mask are unlocked | 0 |
| 3 | Named job meets the required level | 0 |
| 4 | Zone visited | 1,340 |
| 5 | Named skill meets the required level | 0 |
| 6 | Indexed objective status | 572 |
| 7 | Unity faction | 462 |
| 8 | Nonzero threshold is at least one job's level | 0 |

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
| 0x02 | `kind` | `uint16_t` | Selects marker images and availability rules. | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11. |
| 0x04 | `zone` | `uint16_t` | Zone containing this marker. | 0 to 291; step 1; 162 distinct values. |
| 0x06 | `cell` | `uint8_t` | Map cell within the zone. | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 15, 16, 18. |
| 0x07 | `availabilityIndex` | `uint8_t` | Index used by marker availability rules. | 0 to 121; step 1; 122 distinct values. |
| 0x08 | `worldX` | `int32_t` | World X coordinate in 1/1000 world units. | -984000 to 1060000; step 1; 442 distinct values. |
| 0x0C | `worldZ` | `int32_t` | World Z coordinate in 1/1000 world units. | -866000 to 827000; step 1; 411 distinct values. |
| 0x10 | `tail` | `uint32_t` | Stored tail word. | 0 to 4294967266; step 1; 267 distinct values. |

| Value | Meaning | Records |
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

availabilityIndex selects the visited/unlocked bit for kinds 0, 1, 2, 3, 9 and 10. Other kinds display as available.

### SpeciesAbility

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `abilityId` | `uint16_t` | 0 means no ability; nonzero values become command ID abilityId + 0x600. | 0 to 3717; step 1; 1234 distinct values. |
| 0x02 | `learnLevel` | `uint8_t` | Level at which the species learns the ability, going by the values. The client stores it with the ability list and does not test it. | 0, 1, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 99, 231, 255. |
| 0x03 | `modeMask` | `uint8_t` | Bit n allows use while actor model type is n. | 0, 1, 2, 32, 255. |

`learnLevel` values:

| Value | Meaning | Entries |
|---|---|---|
| 0 | Empty slot | 24,396 |
| 1 | Level 1 | 984 |
| 10 | Level 10 | 812 |
| 20 | Level 20 | 760 |
| 30 | Level 30 | 712 |
| 40 | Level 40 | 600 |
| 50 | Level 50 | 472 |
| 60 | Level 60 | 288 |
| 70 | Level 70 | 116 |
| 80 | Level 80 | 88 |
| 90 | Level 90 | 40 |
| 95 | Level 95 | 8 |
| 99 | Level 99 | 8 |
| 231 | Unknown; used by the Sandworm family only | 24 |
| 255 | Unknown | 3,460 |

Read each abilities word as SpeciesAbility. Values count ability entries, rather than species records.

`modeMask` bits; counts include every entry in this struct.

| Bit | Mask | Meaning | Entries with bit set |
|---|---|---|---|
| 0 | `0x1` | Actor model type 0 | 8,324 |
| 1 | `0x2` | Actor model type 1 | 8,332 |
| 2 | `0x4` | Actor model type 2 | 8,308 |
| 3 | `0x8` | Actor model type 3 | 8,308 |
| 4 | `0x10` | Actor model type 4 | 8,308 |
| 5 | `0x20` | Actor model type 5 | 8,328 |
| 6 | `0x40` | Actor model type 6 | 8,308 |
| 7 | `0x80` | Actor model type 7 | 8,308 |

### Target display fields

The target display marks the area around the selected actor. It does not set the distance allowed for using an item.
For `targetRange`, the client accepts indices 0–15 for these base radii, in world units:
0, 1, 3, 4, 5, 6, 7, 8, 10, 12, 14, 16, 20, 25, 30, 255.
The displayed radius is limited to 40 world units. Item requests use no radius adjustment.
The files use indices 0, 3, 4, 8 and 12, giving radii 0, 4, 5, 10 and 20 world units.

For `targetMode`, 0 disables area highlighting; 1 and 3 highlight eligible actors inside the radius.
The client also accepts 2: it chooses the selected-target path, then becomes 0 before display-mode conversion.
Only 0 and 1 occur in current item records; legacy records contain only 0.

For `descriptionMode`, 1 puts augmentation text on a separate detail page; 0 keeps it with the main description.
Augmentation means extra properties added to an individual copy of an item.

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

- Where is `damagePerSecond` displayed?
- What does `learnLevel` 255 mean?
- The `stack` word of the currency record (57,599).
- Meaning of the objective date tag beyond its YYYYMMDD representation.
- What the client does with the map tail words, and the effect of the special itemMode values.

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
