# Ability parameters and names (chunk type 0x53)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 2 files under 2 file IDs, from 81 to 83 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 98384 to 403344 bytes |
| **Chunks** | 2 |
<!-- xidats:generated:end info -->

## What it is

The main table supplies ability icons, costs, recast groups, and targeting rules. The client decodes its 2,816 records during boot. Ability menus and target selection read the decoded table. A second file holds 1,024 records with English names in a different layout; keep its values separate. Ability names used by the main table also work with [menu text tables](MenuTable.md).

## Layout

Offsets start at the payload, after the shared [16-byte chunk header](../Basics/ResourceContainer.md). Integers are little-endian. Each payload is an array of 48-byte records, with no prefix or trailing padding.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct AbilityRecord {
    uint16_t id;                 // +0x00
    uint8_t type;                // +0x02
    uint8_t fallbackIconId;      // +0x03
    uint16_t listIconId;         // +0x04
    uint16_t manaCost;           // +0x06
    uint16_t sharedTimerId;      // +0x08
    uint16_t validTargets;       // +0x0A
    uint16_t tpCost;             // +0x0C
    uint8_t menuCategoryId;      // +0x0E
    uint8_t requiredLevel;       // +0x0F
    uint8_t range;               // +0x10
    uint8_t areaRange;           // +0x11
    uint8_t targetMode;          // +0x12
    uint8_t cursorTargetType;    // +0x13
    uint8_t unusedHeader;        // +0x14
    uint8_t tpScalingMode;       // +0x15
    int16_t tpValues[3];         // +0x16
    uint16_t targetRuleKind;     // +0x1C
    uint16_t targetRuleSubtype;  // +0x1E
    uint8_t unusedBody[2];       // +0x20
    uint16_t targetItemId;       // +0x22
    uint8_t unusedTail[11];      // +0x24
    uint8_t endMarker;           // +0x2F
};
struct AbilityNameRecord {
    uint16_t id;                 // +0x00
    uint8_t type;                // +0x02
    uint8_t fallbackIconId;      // +0x03
    uint16_t manaCost;           // +0x04
    uint16_t sharedTimerId;      // +0x06
    uint16_t validTargets;       // +0x08
    char name[37];               // +0x0A
    uint8_t tail;                // +0x2F
};
#pragma pack(pop)
```

`ROM/118/114.DAT` holds 2,816 `AbilityRecord` rows. `ROM/118/116.DAT` holds 1,024 `AbilityNameRecord` rows. Both chunks have tag `comm`.

## Fields

Ability values cover all 2,816 main-table records. Name values cover all 1,024 name records. Values below are decoded.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | id | uint16_t | Ability identifier; equals row index | 0 to 2815; 2816 distinct values |
| +0x02 | type | uint8_t | Ability category; selects list, charge, and pet behavior | Value meanings and record counts below. |
| +0x03 | fallbackIconId | uint8_t | Icon used when the configured icon mode selects the fallback | Value meanings and record counts below. |
| +0x04 | listIconId | uint16_t | Icon selector; below 1000 uses image set 5, otherwise image set 6 at id minus 1000 | 18 to 1085; 314 distinct values; the client accepts 65535 to select the fallback icon |
| +0x06 | manaCost | uint16_t | MP cost, or required charge count for categories 9, 15, and 18 | 0 to 248; 70 distinct values |
| +0x08 | sharedTimerId | uint16_t | Shared recast-timer slot | 0 to 900; 238 distinct values |
| +0x0A | validTargets | uint16_t | Target-selection bit mask | Bit flags: each number is the sum of the masks of the bits that are on. See validTargets bits below. |
| +0x0C | tpCost | uint16_t | Minimum TP in displayed TP units: 1000 is one weapon-skill threshold. 0 needs no TP; 9999 and 65535 are literal requirements, with no sentinel shortcut. | 29 values: 0, 100, 200, 250, 300, 350, 400, 450, 500, 600, 650, 700, 750, 800, 1000, 1200, 1250, 1300, 1500, 1600, 1700, 1800, 1900, 2000, 2200, 2500, 3000, 9999, 65535; 65535 occurs in the files |
| +0x0E | menuCategoryId | uint8_t | Nonzero opens this ability submenu | Value meanings and record counts below. |
| +0x0F | requiredLevel | uint8_t | Minimum main-job level where the menu applies this check. 0 imposes no positive minimum; 255 is a literal level requirement. | 14 values: 0, 1, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 99, 255 |
| +0x10 | range | uint8_t | Index into target-distance table | 13 values: 0, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 15 |
| +0x11 | areaRange | uint8_t | Target area-radius index | 13 values: 0, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 15 |
| +0x12 | targetMode | uint8_t | Target-display mode; 2 selects the selected-target path | Value meanings and record counts below. |
| +0x13 | cursorTargetType | uint8_t | Selects player, pet, or input target rules | Value meanings and record counts below. |
| +0x14 | unusedHeader | uint8_t | Saved record bytes; ability menus, recast timers, targeting, and icons never interpret them. | always 0 |
| +0x15 | tpScalingMode | uint8_t | 0 interpolates TP values; other values skip TP interpolation | Value meanings and record counts below. |
| +0x16 | tpValues[0] | int16_t | Radius adjustment at 1000 TP | 42 values: -128, -100, -72, -60, -50, -32, 0, 1, 2, 4, 5, 10, 15, 20, 30, 32, 35, 50, 64, 128, 144, 192, 256, 286, 320, 340, 361, 384, 448, 526, 617, 768, 873, 1129, 1310, 1385, 1641, 1897, 2153, 2409, 2665, 2921 |
| +0x18 | tpValues[1] | int16_t | Radius adjustment at 2000 TP | -32763 to 30514; 98 distinct values |
| +0x1A | tpValues[2] | int16_t | Radius adjustment at 3000 TP | -192 to 12830; 90 distinct values |
| +0x1C | targetRuleKind | uint16_t | Pending-equipment and pet-target rule selector | Value meanings and record counts below. |
| +0x1E | targetRuleSubtype | uint16_t | For targetRuleKind 43, 6 enables the pet-target item test; every other value has no effect in this test. | 0 to 33159; 188 distinct values |
| +0x20 | unusedBody | uint8_t[2] | Saved record bytes; ability menus, recast timers, targeting, and icons never interpret them. | Bytes: 0 to 255; 98 distinct two-byte sequences |
| +0x22 | targetItemId | uint16_t | Operand of the pet-target test; rule 43, subtype 6 compares 3045, 3051 and 3052. Other values do not force the pet target. | Value meanings and record counts below. |
| +0x24 | unusedTail | uint8_t[11] | Saved record bytes; ability menus, recast timers, targeting, and icons never interpret them. | Always 0 |
| +0x2F | endMarker | uint8_t | Saved end marker, always 255. Current ability loading uses a fixed 48-byte record stride. | 255 in all 2,816 records |

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Self | 884 |
| 1 | `0x2` | Charmed entities | 134 |
| 2 | `0x4` | Party members; also alliance members while participating in Ballista | 32 |
| 3 | `0x8` | Alliance member | 5 |
| 4 | `0x10` | Player characters and other friendly, targetable entities | 5 |
| 5 | `0x20` | Enemy | 1,675 |
| 6 | `0x40` | Allow non-monster NPCs without excluding fellows or alter egos | 0 |
| 7 | `0x80` | Allow non-monster NPCs except fellows and alter egos | 0 |
| 8–15 | `0xFF00` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, `5 = 0x1 + 0x4`: self or party member.

### type

| Value | Meaning | Records |
|---|---|---:|
| 1 | Job ability, such as Mighty Strikes | 379 |
| 2 | Pet command, such as Fight, and automaton maneuvers | 30 |
| 3 | Weapon skill | 512 |
| 4 | Job trait, such as Dual Wield | 256 |
| 6 | Blood pact: rage, such as Poison Nails | 126 |
| 8 | Corsair roll | 31 |
| 9 | Corsair quick draw shots; 2 charges at job level 40 or higher, 120-second base period | 8 |
| 10 | Blood pact: ward, such as Healing Ruby | 47 |
| 11 | Samba | 7 |
| 12 | Waltz | 8 |
| 13 | Step | 4 |
| 14 | First set of flourishes: Animated, Desperate, Violent | 3 |
| 15 | Scholar stratagem; `(jobLevel - 10) / 20 + 1` charges, 240-second base period | 16 |
| 16 | Jig | 3 |
| 17 | Second set of flourishes: Reverse, Building, Wild | 3 |
| 18 | Beastmaster pet attack (Ready); uses the pet target; 3 charges at eligible job level 25 or higher, 90-second base period | 339 |
| 19 | Third set of flourishes: Climactic, Striking, Ternary | 3 |
| 20 | Monster ability used in Monstrosity | 1,024 |
| 21 | Rune, such as Ignis | 8 |
| 22 | Rune Fencer ward: Vallation, Pflug, Valiance, Liement, Battuta | 5 |
| 23 | Rune Fencer effusion: Swipe, Lunge, Gambit, Rayke | 4 |

Charge counts use the matching main or support job level. Categories 9 and 15 use Corsair and Scholar, respectively.
For category 18, the recast display tests Beastmaster as main job or Scholar as support job.
The ability-menu usability check instead tests Beastmaster as support job.
The category-15 formula uses integer division that truncates toward zero.
The base period covers all charges before timer adjustments; divide the adjusted period by the charge count for one charge.

### fallbackIconId

Indices select shapes in menu image set 5, described by [image sets](Chunk_31.md). The examples identify records that use each shape.

| Value | Meaning | Records |
|---|---|---|
| `16` | Image-set 5 shape; used by Punch | 16 |
| `17` | Image-set 5 shape; used by Axe Kick | 16 |
| `18` | Image-set 5 shape; used by Claw | 27 |
| `19` | Image-set 5 shape; used by Rock Throw | 16 |
| `20` | Image-set 5 shape; used by Shock Strike | 16 |
| `21` | Image-set 5 shape; used by Barracuda Dive | 16 |
| `22` | Image-set 5 shape; used by Healing Ruby | 34 |
| `23` | Image-set 5 shape; used by Moonlit Charge | 32 |
| `40` | Image-set 5 shape; used by Shijin Spiral | 58 |
| `41` | Image-set 5 shape; used by Shadowstitch | 36 |
| `42` | Image-set 5 shape; used by Gust Slash | 77 |
| `43` | Image-set 5 shape; used by Ukko's Fury | 52 |
| `44` | Image-set 5 shape; used by Shoulder Tackle | 45 |
| `45` | Image-set 5 shape; used by Wasp Sting | 64 |
| `46` | Image-set 5 shape; used by . | 2,162 |
| `47` | Image-set 5 shape; used by Energy Steal | 109 |
| `48` | Image-set 5 shape; used by Fire Shot | 1 |
| `49` | Image-set 5 shape; used by Ice Shot | 1 |
| `50` | Image-set 5 shape; used by Wind Shot | 1 |
| `51` | Image-set 5 shape; used by Earth Shot | 1 |
| `52` | Image-set 5 shape; used by Thunder Shot | 1 |
| `53` | Image-set 5 shape; used by Water Shot | 1 |
| `54` | Image-set 5 shape; used by Light Shot | 1 |
| `55` | Image-set 5 shape; used by Dark Shot | 1 |
| `65` | Image-set 5 shape; used by Fighter's Roll | 32 |

### menuCategoryId

| Value | Meaning | Records |
|---|---|---|
| `0` | Use ability directly | 2,800 |
| `6` | Open Blood Pact: Rage submenu | 1 |
| `8` | Open Phantom Roll submenu | 1 |
| `9` | Open Quick Draw submenu | 1 |
| `10` | Open Blood Pact: Ward submenu | 1 |
| `11` | Open Sambas submenu | 1 |
| `12` | Open Waltzes submenu | 1 |
| `13` | Open Steps submenu | 1 |
| `14` | Open Flourishes I submenu | 1 |
| `15` | Open Stratagems submenu | 1 |
| `16` | Open Jigs submenu | 1 |
| `17` | Open Flourishes II submenu | 1 |
| `18` | Open Ready submenu | 1 |
| `19` | Open Flourishes III submenu | 1 |
| `21` | Open Runes submenu | 1 |
| `22` | Open Wards submenu | 1 |
| `23` | Open Effusions submenu | 1 |

### targetMode

| Value | Meaning | Records |
|---|---|---|
| `0` | Single-target display; a nonzero radius adjustment changes it to an area display | 2,362 |
| `1` | Area display around the resolved target | 144 |
| `2` | Use the selected-target resolution path, then single-target display | 144 |
| `3` | Area display around the resolved target | 166 |

Modes 1 and 3 produce the same area-display output. Other byte values produce no target-shape display; none occur in the files.

### cursorTargetType

| Value | Meaning | Records |
|---|---|---|
| 0 | Use input target; display state checks target compatibility | 1324 |
| 1 | Force self target; display state 2 for player actions or 3 for pet actions | 427 |
| 2 | Default to self; display state 2 for player actions or 3 for pet actions | 86 |
| 3 | Default to self; display state 2 for player actions or 3 for pet actions | 0 |
| 4 | Default to self; display state 7 | 0 |
| 5 | Default to self; display state 7 | 172 |
| 6 | Use input target; display state 2 for player actions or 3 for pet actions | 23 |
| 7 | Default to self; prefer input target; display state 2 for player actions or 3 for pet actions | 4 |
| 8 | Default to self; prefer input target; display state 2 for player actions or 3 for pet actions | 2 |
| 9 | Prefer input target; force self target; display state 2 for player actions or 9 for pet actions | 9 |
| 10 | Use input target; display state 5 for player actions or 6 for pet actions | 0 |
| 11 | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| 12 | Use input target; display state 1 | 6 |
| 13 | Use input target; display state 7 | 582 |
| 14 | Allow pet's target; display state 7 | 179 |
| 15 | Default to self; display state 8 | 2 |
| 16 | Use input target; display state 1 | 0 |
| 17 | Use input target; display state 1 | 0 |

The client accepts cursor classes 0 through 17. Classes with zero records occur only in the client rules.
Display states choose which actors receive the target-area highlight. State 1 highlights none.
States 2 and 3 highlight living, compatible members of the target's six-member party.
States 5 and 6 highlight living, compatible members of the player's alliance.
States 2 and 5 exclude the local player's pet; states 3 and 6 include it through its owner.
State 7 highlights living, incompatible targets. State 8 permits dead compatible party members too.
State 9 highlights the local player and pet when living and compatible.
Compatibility means the client accepts the entity's relationship for friendly targeting.

Bit 7 is ignored by the highlight classifier but remains part of the target-selection byte. The client also handles these high-bit forms:

| Value | Meaning | Records |
|---|---|---|
| `128` | Use input target; highlight depends on target compatibility | 0 |
| `129` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `130` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `131` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `132` | Use input target; display state 7 | 0 |
| `133` | Use input target; display state 7 | 0 |
| `134` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `135` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `136` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `137` | Use input target; display state 2 for player actions or 9 for pet actions | 0 |
| `138` | Use input target; display state 5 for player actions or 6 for pet actions | 0 |
| `139` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `140` | Use input target; display state 1 | 0 |
| `141` | Use input target; display state 7 | 0 |
| `142` | Use input target; display state 7 | 0 |
| `143` | Use input target; display state 8 | 0 |
| `144` | Use input target; display state 1 | 0 |
| `145` | Use input target; display state 1 | 0 |

### tpScalingMode

| Value | Meaning | Records |
|---|---|---|
| 0 | Use TP interpolation | 2567 |
| 1 | Skip TP interpolation | 60 |
| 2 | Skip TP interpolation | 14 |
| 4 | Skip TP interpolation | 5 |
| 5 | Skip TP interpolation | 7 |
| 6 | Skip TP interpolation | 25 |
| 7 | Skip TP interpolation | 43 |
| 8 | Skip TP interpolation | 17 |
| 9 | Skip TP interpolation | 22 |
| 10 | Skip TP interpolation | 19 |
| 13 | Skip TP interpolation | 2 |
| 14 | Skip TP interpolation | 3 |
| 15 | Skip TP interpolation | 1 |
| 16 | Skip TP interpolation | 27 |
| 18 | Skip TP interpolation | 2 |
| 255 | Skip TP interpolation | 2 |

The client skips TP interpolation for every nonzero `tpScalingMode` value, 1 through 255.

### targetRuleKind

| Value | Meaning | Records |
|---|---|---|
| 0 | No effect in target-display rule test | 2467 |
| 1 | No effect in target-display rule test | 31 |
| 2 | No effect in target-display rule test | 75 |
| 3 | No effect in target-display rule test | 34 |
| 4 | No effect in target-display rule test | 2 |
| 5 | No effect in target-display rule test | 1 |
| 6 | No effect in target-display rule test | 1 |
| 7 | No effect in target-display rule test | 1 |
| 8 | No effect in target-display rule test | 3 |
| 9 | No effect in target-display rule test | 1 |
| 10 | No effect in target-display rule test | 1 |
| 11 | No effect in target-display rule test | 1 |
| 12 | No effect in target-display rule test | 2 |
| 13 | No effect in target-display rule test | 1 |
| 14 | No effect in target-display rule test | 1 |
| 15 | No effect in target-display rule test | 1 |
| 16 | No effect in target-display rule test | 21 |
| 17 | No effect in target-display rule test | 1 |
| 18 | No effect in target-display rule test | 1 |
| 19 | No effect in target-display rule test | 2 |
| 20 | No effect in target-display rule test | 1 |
| 21 | No effect in target-display rule test | 2 |
| 22 | No effect in target-display rule test | 3 |
| 23 | No effect in target-display rule test | 1 |
| 24 | No effect in target-display rule test | 1 |
| 25 | No effect in target-display rule test | 1 |
| 26 | No effect in target-display rule test | 2 |
| 27 | No effect in target-display rule test | 2 |
| 28 | No effect in target-display rule test | 1 |
| 29 | No effect in target-display rule test | 1 |
| 30 | No effect in target-display rule test | 1 |
| 32 | No effect in target-display rule test | 2 |
| 33 | No effect in target-display rule test | 4 |
| 34 | No effect in target-display rule test | 1 |
| 35 | No effect in target-display rule test | 3 |
| 36 | No effect in target-display rule test | 2 |
| 37 | Pending mode-3 equipment forces area index 11 | 33 |
| 38 | No effect in target-display rule test | 8 |
| 39 | No effect in target-display rule test | 61 |
| 40 | No effect in target-display rule test | 17 |
| 41 | No effect in target-display rule test | 4 |
| 42 | No effect in target-display rule test | 9 |
| 43 | Subtype 6 forces the pet target when targetItemId is 3045, 3051, or 3052 | 8 |

**targetRuleSubtype outcomes**

| Value | Meaning | Records |
|---|---|---|
| 6 | Enable the item-number test when targetRuleKind is 43 | 5 |
| 0–5, 7–65535 | No effect in the pet-target item test | 2811 |

### targetItemId

The client tests this word only for `targetRuleKind = 43` and `targetRuleSubtype = 6`.

| Value | Meaning | Records |
|---|---|---|
| `0` | No effect in the pet-target item test | 2,542 |
| `1` | No effect in the pet-target item test | 1 |
| `2` | No effect in the pet-target item test | 3 |
| `3` | No effect in the pet-target item test | 1 |
| `4` | No effect in the pet-target item test | 1 |
| `5` | No effect in the pet-target item test | 1 |
| `6` | No effect in the pet-target item test | 1 |
| `7` | No effect in the pet-target item test | 1 |
| `8` | No effect in the pet-target item test | 1 |
| `25` | No effect in the pet-target item test | 3 |
| `35` | No effect in the pet-target item test | 1 |
| `50` | No effect in the pet-target item test | 10 |
| `70` | No effect in the pet-target item test | 1 |
| `75` | No effect in the pet-target item test | 1 |
| `99` | No effect in the pet-target item test | 1 |
| `100` | No effect in the pet-target item test | 5 |
| `125` | No effect in the pet-target item test | 1 |
| `150` | No effect in the pet-target item test | 1 |
| `198` | No effect in the pet-target item test | 1 |
| `200` | No effect in the pet-target item test | 1 |
| `240` | No effect in the pet-target item test | 1 |
| `500` | No effect in the pet-target item test | 1 |
| `522` | No effect in the pet-target item test | 1 |
| `527` | No effect in the pet-target item test | 3 |
| `532` | No effect in the pet-target item test | 1 |
| `542` | No effect in the pet-target item test | 30 |
| `557` | No effect in the pet-target item test | 4 |
| `572` | No effect in the pet-target item test | 71 |
| `602` | No effect in the pet-target item test | 8 |
| `632` | No effect in the pet-target item test | 4 |
| `692` | No effect in the pet-target item test | 4 |
| `769` | No effect in the pet-target item test | 8 |
| `770` | No effect in the pet-target item test | 5 |
| `771` | No effect in the pet-target item test | 26 |
| `773` | No effect in the pet-target item test | 51 |
| `775` | No effect in the pet-target item test | 1 |
| `778` | No effect in the pet-target item test | 2 |
| `888` | No effect in the pet-target item test | 5 |
| `1372` | No effect in the pet-target item test | 1 |
| `2048` | No effect in the pet-target item test | 1 |
| `2296` | No effect in the pet-target item test | 2 |
| `2303` | No effect in the pet-target item test | 1 |
| `2680` | No effect in the pet-target item test | 1 |
| `3045` | Force the pet as target for rule 43, subtype 6 | 1 |
| `3051` | Force the pet as target for rule 43, subtype 6 | 1 |
| `3052` | Force the pet as target for rule 43, subtype 6 | 1 |
| `4867` | No effect in the pet-target item test | 1 |
| `6914` | No effect in the pet-target item test | 1 |
| `8794` | No effect in the pet-target item test | 1 |

### Range selectors

| Value | Meaning | Records |
|---|---|---|
| `0` | 0 distance units | 1,242 |
| `1` | 1 distance units | 0 |
| `2` | 3 distance units | 730 |
| `3` | 4 distance units | 6 |
| `4` | 5 distance units | 37 |
| `5` | 6 distance units | 1 |
| `6` | 7 distance units | 5 |
| `7` | 8 distance units | 51 |
| `8` | 10 distance units | 152 |
| `9` | 12 distance units | 118 |
| `10` | 14 distance units | 15 |
| `11` | 16 distance units | 24 |
| `12` | 20 distance units | 122 |
| `13` | 25 distance units | 0 |
| `14` | 30 distance units | 0 |
| `15` | 255 distance units | 313 |

### Area-radius selectors

| Value | Meaning | Records |
|---|---|---|
| `0` | 0 distance units before TP scaling | 2,356 |
| `1` | 1 distance units before TP scaling | 0 |
| `2` | 3 distance units before TP scaling | 0 |
| `3` | 4 distance units before TP scaling | 6 |
| `4` | 5 distance units before TP scaling | 2 |
| `5` | 6 distance units before TP scaling | 7 |
| `6` | 7 distance units before TP scaling | 10 |
| `7` | 8 distance units before TP scaling | 61 |
| `8` | 10 distance units before TP scaling | 273 |
| `9` | 12 distance units before TP scaling | 23 |
| `10` | 14 distance units before TP scaling | 49 |
| `11` | 16 distance units before TP scaling | 3 |
| `12` | 20 distance units before TP scaling | 18 |
| `13` | 25 distance units before TP scaling | 7 |
| `14` | 30 distance units before TP scaling | 0 |
| `15` | 255 distance units before TP scaling | 1 |

Area-radius indices at least 16 resolve to 0; none occur in the files.

### TP interpolation

Interpolation computes a value between two stored points. With `tpScalingMode == 0`, the client clamps current TP to 1000..3000, then interpolates adjacent `tpValues` points.
For adjacent points `a` and `b`, the result is `a + trunc((b - a) * segmentTP / 1000)`, where `segmentTP` is TP above 1000 or 2000.
Only the divided term truncates toward zero. The values are radius multiplier adjustments in 1/256 units.
The displayed radius is `clamp(floor(baseRadius * (256 + adjustment) / 256), 0, 40)` distance units.
The client uses pet TP for pet or pet-target resolution, and player TP otherwise.

### Name-record fields

An older copy of the ability table, with English names in it. 469 of its records have a name that is also in today's list. Compared with today's record of that name, each of type, icon, cost, timer and targets matches in at least 456 of them. An ability's number can differ from today's.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | id | uint16_t | Equals the record index | 0 to 1023 |
| +0x02 | type | uint8_t | Ability type | Values below |
| +0x03 | fallbackIconId | uint8_t | Icon number | 16 to 66; 26 different values |
| +0x04 | manaCost | uint16_t | MP cost, or charges needed | 0 to 182; 42 different values |
| +0x06 | sharedTimerId | uint16_t | Shared recast timer | 0 to 900; 101 different values |
| +0x08 | validTargets | uint16_t | Who it can target, as above | Bit flags: each number is the sum of the masks of the bits that are on. See validTargets bits below. |
| +0x0A | name | char[37] | English name, ending in a zero byte | 476 different names, up to 18 bytes |
| +0x2F | tail | uint8_t | Saved end marker, always 255. This legacy name table has fixed 48-byte records. | Always 255 |

**AbilityNameRecord.type**

| Value | Meaning | Records |
|---|---|---:|
| 0 | Menu heading, such as Ranged or White Magic | 16 |
| 1 | Job ability, such as Mighty Strikes | 313 |
| 2 | Pet command, such as Fight, and automaton maneuvers | 22 |
| 3 | Weapon skill | 256 |
| 4 | Job trait, such as Dual Wield | 128 |
| 6 | Blood pact: rage, such as Poison Nails | 232 |
| 8 | Corsair roll | 25 |
| 9 | Corsair quick draw shots | 8 |
| 10 | Blood pact: ward, such as Healing Ruby | 24 |

**AbilityNameRecord.fallbackIconId**

Indices select shapes in menu image set 5, described by [image sets](Chunk_31.md). The examples identify records that use each shape.

| Value | Meaning | Records |
|---|---|---|
| `16` | Image-set 5 shape; used by Punch | 16 |
| `17` | Image-set 5 shape; used by Axe Kick | 16 |
| `18` | Image-set 5 shape; used by Claw | 16 |
| `19` | Image-set 5 shape; used by Rock Throw | 16 |
| `20` | Image-set 5 shape; used by Shock Strike | 16 |
| `21` | Image-set 5 shape; used by Barracuda Dive | 16 |
| `22` | Image-set 5 shape; used by Healing Ruby | 128 |
| `23` | Image-set 5 shape; used by Moonlit Charge | 32 |
| `40` | Image-set 5 shape; used by Mighty Strikes | 19 |
| `41` | Image-set 5 shape; used by Provoke | 11 |
| `42` | Image-set 5 shape; used by Perfect Dodge | 30 |
| `43` | Image-set 5 shape; used by Invincible | 10 |
| `44` | Image-set 5 shape; used by Hundred Fists | 23 |
| `45` | Image-set 5 shape; used by Manafont | 7 |
| `46` | Image-set 5 shape; used by . | 618 |
| `47` | Image-set 5 shape; used by Blood Weapon | 17 |
| `48` | Image-set 5 shape; used by Fire Shot | 1 |
| `49` | Image-set 5 shape; used by Ice Shot | 1 |
| `50` | Image-set 5 shape; used by Wind Shot | 1 |
| `51` | Image-set 5 shape; used by Earth Shot | 1 |
| `52` | Image-set 5 shape; used by Thunder Shot | 1 |
| `53` | Image-set 5 shape; used by Water Shot | 1 |
| `54` | Image-set 5 shape; used by Light Shot | 1 |
| `55` | Image-set 5 shape; used by Dark Shot | 1 |
| `65` | Image-set 5 shape; used by Fighter's Roll | 18 |
| `66` | Image-set 5 shape; used by . | 7 |

**AbilityNameRecord.validTargets**

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Self | 375 |
| 1 | `0x2` | Charmed entities | 0 |
| 2 | `0x4` | Party member | 11 |
| 3 | `0x8` | Alliance member | 0 |
| 4 | `0x10` | Player characters and other friendly, targetable entities | 0 |
| 5 | `0x20` | Enemy | 518 |
| 6 | `0x40` | Allow non-monster NPCs without excluding fellows or alter egos | 0 |
| 7 | `0x80` | Allow non-monster NPCs except fellows and alter egos | 0 |
| 8–15 | `0xFF00` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, `5 = 0x1 + 0x4`: self or party member.

## Reading it

1. Find the type-`0x53` chunk and divide its payload size by 48.
2. Use 2,816 rows for ability parameters or 1,024 for names.
3. Before changing bytes, count the set bits in stored bytes 2, 11, and 12.
4. Set `mode = abs(popcount(byte2) - popcount(byte11) + popcount(byte12)) % 5`.
5. Rotate bytes left by 1, right by 1, left by 2, right by 2, or left by 3 for modes 0..4.
6. For parameters, leave bytes 2, 11, and 12 unchanged. In the older table with names, rotate every byte.

```python
import struct, sys
from pathlib import Path

data = Path(sys.argv[1]).read_bytes()
at = 0
while at < len(data):
    word = struct.unpack_from('<I', data, at + 4)[0]
    size = ((word >> 7) & 0x7ffff) * 16
    assert 16 <= size <= len(data) - at
    if word & 0x7f == 0x53:
        p = data[at + 16:at + size]
        assert len(p) in (2816*48, 1024*48)
        names = len(p) == 1024*48
        for offset in range(0, len(p), 48):
            row = bytearray(p[offset:offset + 48])
            mode = abs(row[2].bit_count() - row[11].bit_count()
                       + row[12].bit_count()) % 5
            shift = (1, 7, 2, 6, 3)[mode]
            for i, b in enumerate(row):
                if not names and i in (2, 11, 12):
                    continue
                row[i] = ((b << shift) | (b >> (8-shift))) & 255
            id_ = struct.unpack_from('<H', row)[0]
            print(id_, row[10:47].split(b'\0')[0].decode('ascii')
                  if names else row.hex())
    at += size
```

The boot decoder applies the parameter rule. The name variant needs the separate rule above to recover text.

## Not known yet

The 1,024-row name variant is a legacy table. Current boot reads the 2,816-row ability table in DAT 81, while localized name and help files supply displayed text.
Icon numbers are image-set shape indices, not an ability-name enum. Timer slots group abilities sharing a recast countdown. Target rules select equipment checks and player, pet, or selected targets; their behavior defines the values.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource object for this chunk type. |
| `0x10071EF0` | Copies the complete chunk into the resource. |
| `0x100732A0` | Loads the DAT resource bytes. |
| `0x10073520` | Walks the resource chunk chain. |
| `0x10074400` | Starts the category query used to find the ability table. |
| `0x10168890` | Finds category 83 and decodes 2,816 records at boot. |
| `0x1021FF80` | Applies the parameter-record byte rotation. |
| `0x10224320` | Finds the learned member of a charge group. |
| `0x102243A0` | Computes charge counts and charge periods from category. |
| `0x10224530` | Finds a named ability and returns its identifier. |
| `0x102247E0` | Lists learned abilities with MP costs. |
| `0x10224AF0` | Installs range rules, including paired pet abilities. |
| `0x10224BC0` | Builds target-display rules and TP adjustments. |
| `0x10224DF0` | Interpolates the three TP points. |
| `0x102258B0` | Opens an ability submenu or starts target selection. |
| `0x10225D50` | Copies required TP into the ability subwindow. |
| `0x10226190` | Draws an ability icon using both icon fields. |
| `0x10226280` | Checks MP, TP, level, and menu category for usability. |
| `0x10226830` | Reads sharedTimerId for recast time. |
| `0x10226930` | Computes available charges from the adjusted recharge period. |
| `0x10226930` | Reads sharedTimerId for charge count. |
| `0x101F6280` | Draws an ability list row using both icon fields. |
| `0x1022EA80` | Resolves cursor target type to a player, pet, or input target. |
| `0x1008F5F0` | Uses display state to choose target-area highlights. |
| `0x1022EC20` | Resolves display state from cursor class and pet mode. |
| `0x1022E9A0` | Converts target modes to single-target or area-display outputs. |
| `0x10222450` | Resolves fallback and preferred icon indices to image-set shapes. |
| `0x1009AFB0` | Converts the TP adjustment to a displayed radius. |
| `0x10224750` | Finds a learned ability by category and ordinal. |
| `0x10224950` | Resolves weapon-skill and pet-command names to identifiers. |
| `0x10224E70` | Installs weapon-skill range and target-query rules. |
| `0x10224EF0` | Reads weapon-skill area range, target mode, and cursor target type. |
| `0x102255D0` | Builds the ability list by category and required level. |
| `0x102257C0` | Rebuilds ability rows after learned-order changes. |
| `0x10225870` | Returns a record using an explicit or selected ability identifier. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 81 | `ROM/118/114.DAT` | 403344 |
| 83 | `ROM/118/116.DAT` | 98384 |
<!-- xidats:generated:end files -->
