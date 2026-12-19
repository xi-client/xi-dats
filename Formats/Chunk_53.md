# `Chunk_53`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `2` files, ids `81..83` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 2 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

Type `0x53` is an ability-record table. The two catalogued files each contain one chunk of this type, both tagged `comm`; file id 81 (`ROM/118/114.DAT`) holds 2,816 records and file id 83 (`ROM/118/116.DAT`) holds 1,024, every record 48 bytes. The client creates a generic resource for the type (`0x10071360` has no dedicated case for `0x53` and falls through to its default path) and copies the whole chunk with `0x10071EF0`, so the payload lies 16 bytes after the chunk header. At boot, `0x10168890` finds the type-`0x53` resource through the category query initialized at `0x10074400`, stores its payload address as the ability-record table pointer, then loops `0xB00` (2,816) times over that pointer, transforming each 48-byte record with `0x1021FF80` before any field is read. The transform is part of the file encoding: the stored bytes are not readable field values until it is applied (see [Reading / Unpacking](#reading--unpacking)).

The field meanings below describe file id 81, whose 2,816 transformed records form the ability table that menus, recast timers and target selection read. File id 83 shares the 16-byte header and 48-byte stride, and its first word of every record runs 0 through 1023, but the ordinary transform leaves bytes `+0x0B` and `+0x0C` of the name encoded. Rotating those bytes too recovers character text from `+0x0A` onward (for example `Weapon Abilities`, `White Magic` and `Mighty Strikes`); bytes `+0x0B` and `+0x0C` are left unchanged by `0x1021FF80`, and no reader identified in this client consumes that text shape. How the client uses file id 83 is unverified. The catalogue marks neither file as seen loaded; that does not show they are never loaded.

## Layout

| Layout parameter | Bytes / field |
|---|---|
| **chunk-header-size** | `16` |
| **record-size** | `48` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    uint8_t chunkTag[4];         // +0x00
    uint32_t typeAndLength;      // +0x04
    uint8_t headerTail[8];       // +0x08
};                               // 16 bytes
struct AbilityRecord {
    uint16_t id;                 // +0x00
    uint8_t type;                // +0x02
    uint8_t fallbackIconId;      // +0x03
    uint16_t listIconId;         // +0x04
    uint16_t manaCost;           // +0x06
    uint16_t sharedTimerId;      // +0x08
    uint16_t validTargets;       // +0x0A
    uint16_t tpCost;             // +0x0C
    uint8_t chargeGroupKind;     // +0x0E
    uint8_t requiredLevel;       // +0x0F
    uint8_t range;               // +0x10
    uint8_t targetSelectionIndex;// +0x11
    uint8_t targetMode;          // +0x12
    uint8_t actionType;          // +0x13
    uint8_t recordData;          // +0x14
    uint8_t tpScalingMode;       // +0x15
    int16_t tpValues[3];         // +0x16
    uint16_t targetRuleKind;     // +0x1C
    uint16_t targetRuleSubtype;  // +0x1E
    uint8_t recordPayload[2];    // +0x20
    uint16_t targetItemId;       // +0x22
    uint8_t recordTail[12];      // +0x24
};                               // 48 bytes
#pragma pack(pop)
```

## Fields

The generated census covers all 2 chunks and all 3,840 records of both files. Each `###` section states what the field means for the ability-record shape of file id 81; file id 83's differing decoded content is included in the census totals where noted.

### chunkTag

Four raw bytes at chunk offset `+0x00`. Both chunks hold `636F6D6D`, the ASCII text `comm`. `0x10071EF0` copies them with the complete chunk into the resource object; the client never reads them as a separate value in the listed readers.

### typeAndLength

Little-endian 32-bit word at chunk offset `+0x04`. `0x10071360` masks bits `0..6` for the resource type (`0x53` here) and derives the payload size `16 * ((word >> 7) & 0x7FFFF) - 16` from bits `7..25`; `0x10071EF0` uses the full encoded length as its copy size, and `0x10074400`/`0x10074470` compare the low seven bits with category `83`. The census lists `393427 (0x600D3)` once and `1081555 (0x1080D3)` once, with always-set bits 0, 1, 4, 6 and 7.

### headerTail

Eight bytes at chunk offset `+0x08`, all eight zero in both chunks. `0x10071EF0` copies them with the chunk; the client never reads them.

### id

Unsigned 16-bit record identifier at record offset `+0x00`. In all 3,840 records the census proves `id` equals the record index. `0x10224530` tests it for nonzero and returns it when a name matches, and `0x10224BC0` compares it with `0x2C2` and `0x375` to override target mode and selection.

### type

Unsigned byte at `+0x02`; it is one of the transform's selector bytes and is therefore not rotated. `0x102243A0` switches on it when computing charges and periods for kinds 9, `0x0F` and `0x12`; `0x102247E0` filters listed abilities by it; `0x10224AF0` tests kinds 6 and `0x0A` to find a paired ability; `0x10224BC0` sets pet-use flags for kinds 2, 6, `0x0A` and `0x12`; and `0x10224530` filters by it. File id 81 uses kinds 1 through 23; the census also includes file id 83's selector values.

### fallbackIconId

Unsigned byte at `+0x03`, a fallback icon selector. `0x10226190` passes this byte with `listIconId` to the icon resolver at `0x10222450`, and `0x101F6280` reads the same pair for row payload kind `0x2C`. The resolver `0x10222450` uses this fallback when config flag 2 is set or `listIconId` is `0xFFFF`.

### listIconId

Unsigned 16-bit icon selector at `+0x04`. `0x10226190` passes it with `fallbackIconId` to `0x10222450`; `0x101F6280` reads the pair as well. In `0x10222450`, values of 1000 and above select image set 6 at value minus 1000, lower values select image set 5, and `0xFFFF` selects `fallbackIconId`.

### manaCost

Unsigned 16-bit MP cost at `+0x06`. `0x102247E0` formats it into a chat listing, and `0x10226280` adjusts it for player status effects before comparing it with the player's MP. The census lists 0 through 900 (0x384), 141 distinct values; most common `0` ×2,677, `1` ×320, `900 (0x384)` ×256, `255 (0xFF)` ×210, `173 (0xAD)` ×55.

### sharedTimerId

Unsigned 16-bit timer-slot identifier at `+0x08`. `0x10226830` and `0x10226930` read it and pass it to `0x102267A0` to find the shared timer slot used for recast and charge calculations. The census lists 0 through 900 (0x384), 238 distinct values; most common `900 (0x384)` ×1,536, `0` ×593, `32 (0x20)` ×519, `1` ×368, `102 (0x66)` ×340.

### validTargets

Unsigned 16-bit target-selection value at `+0x0A`. `0x102258B0` passes it to `0x1015AB00` when starting target selection for the chosen ability. The census lists 0 through 62529 (0xF441), 242 distinct values; most common `32 (0x20)` ×1,670, `1` ×729, `46 (0x2E)` ×544, `0` ×256, `3` ×127.

### tpCost

Unsigned 16-bit TP cost at `+0x0C`. `0x10226280` compares it with the player's TP for some menu categories (one comparison is guarded by menu action `0x178`) and returns status 4 when it is higher; `0x10225D50` copies it into the ability subwindow's required-TP display. The census lists 0 through 65535 (0xFFFF), 296 distinct values; most common `65535 (0xFFFF)` ×1,770, `9999 (0x270F)` ×609, `0` ×547, `1000 (0x3E8)` ×138, `1500 (0x5DC)` ×63.

### chargeGroupKind

Unsigned byte at `+0x0E`. A nonzero value makes `0x102258B0` open that ability submenu; `0x10224320` treats values 9, `0x0F` and `0x12` as charge groups and scans learned records whose `type` matches; `0x10226280` returns status `0x0C` for values `0x0C` and `0x0B` under specific menu actions; `0x10224530` skips nonzero records when grouping is requested. The census lists 0 through 122 (0x7A), 49 distinct values; most common `0` ×3,357, `101 (0x65)` ×52, `32 (0x20)` ×50, `105 (0x69)` ×49, `116 (0x74)` ×38.

### requiredLevel

Unsigned byte at `+0x0F`, a job level requirement. `0x10226280` compares it unsigned with the main job level and returns status `0x0D` when the player is lower. The census lists 0 through 255 (0xFF), 50 distinct values; most common `0` ×2,365, `255 (0xFF)` ×612, `1` ×77, `32 (0x20)` ×75, `10 (0xA)` ×69.

### range

Unsigned byte at `+0x10`. `0x10224AF0` uses it twice to index the range-code table into target-selection distances, including the paired record's value for kinds 6 and `0x0A`. The census lists 0 through 121 (0x79), 58 distinct values; most common `0` ×1,830, `2` ×730, `15 (0xF)` ×313, `8` ×152, `12 (0xC)` ×122.

### targetSelectionIndex

Unsigned byte at `+0x11`. `0x10224BC0` copies it into the target query state's selection index; it overrides the value to `0x0B` for a mode-3 pending inventory entry when `targetRuleKind` is `0x25`, and sets it to 8 with target mode 1 for ability id `0x2C2` when menu action `0x246` is present (and for id `0x375` with a mode-2 pending entry). The census lists 0 through 121 (0x79), 60 distinct values; most common `0` ×2,970, `8` ×273, `7` ×61, `32 (0x20)` ×52, `10 (0xA)` ×49.

### targetMode

Unsigned byte at `+0x12`. `0x10224BC0` copies it into the target query state's target mode and forces it to 1 in the `0x2C2` and `0x375` override cases. The census lists 0 through 121 (0x79), 44 distinct values; most common `0` ×3,007, `3` ×166, `1` ×144, `2` ×144, `32 (0x20)` ×36.

### actionType

Unsigned byte at `+0x13`. `0x10224BC0` copies it into the target query state's action type before resolving the attack request. The census lists 0 through 121 (0x79), 53 distinct values; most common `0` ×2,010, `13 (0xD)` ×582, `1` ×427, `14 (0xE)` ×179, `5` ×172.

### recordData

Unsigned byte at `+0x14`. `0x1021FF80` rotates it with the rest of the record; no listed reader reads it as a value, so the client never reads it after the transform. The census lists 0 through 121 (0x79), 33 distinct values; most common `0` ×3,559, `101 (0x65)` ×29, `108 (0x6C)` ×24, `114 (0x72)` ×24, `115 (0x73)` ×21.

### tpScalingMode

Unsigned byte at `+0x15`. `0x10224BC0` tests it for zero: when zero it obtains the player or pet TP and calls `0x10224DF0` with `tpValues` to compute the target radius scale adjustment. The census lists 0 through 255 (0xFF), 45 distinct values; most common `0` ×3,365, `1` ×60, `7` ×43, `101 (0x65)` ×29, `16 (0x10)` ×27.

### tpValues

Three signed 16-bit values at `+0x16..+0x1B`. When `tpScalingMode` is zero, `0x10224BC0` passes this array to `0x10224DF0`, which clamps TP to 1000..3000 and linearly interpolates `values[0]` at 1000 TP, `values[1]` at 2000 TP and `values[2]` at 3000 TP, truncating toward zero. The census lists 246 distinct sequences; most common `000000000000` ×3,432, `000000010002` ×25, `650000000000` ×13.

### targetRuleKind

Unsigned 16-bit target-rule selector at `+0x1C`. `0x10224BC0` tests it for `0x25` (mode-3 pending entry override) and for `0x2B` (with `targetRuleSubtype` 6, checks `targetItemId`). The census lists 0 through 43 (0x2B), 43 distinct values; most common `0` ×3,491, `2` ×75, `39 (0x27)` ×61, `3` ×34, `37 (0x25)` ×33.

### targetRuleSubtype

Unsigned 16-bit target-rule qualifier at `+0x1E`. `0x10224BC0` compares it with 6 only when `targetRuleKind` is `0x2B`; a match with `targetItemId` in the special set enables forced pet targeting. The census lists 0 through 33159 (0x8187), 188 distinct values; most common `0` ×3,547, `2` ×16, `1` ×14, `31 (0x1F)` ×8, `4` ×7.

### recordPayload

Two bytes at `+0x20..+0x21`. `0x1021FF80` rotates them with the record; no listed reader reads them as values, so the client never reads them after the transform. The census lists 98 distinct values; most common `0000` ×3,667, `3200` ×17, `1900` ×9.

### targetItemId

Unsigned 16-bit item identifier at `+0x22`. `0x10224BC0` reads it when `targetRuleKind` is `0x2B` and `targetRuleSubtype` is 6; values `0x0BE5`, `0x0BEB` and `0x0BEC` set forced pet targeting. The census lists 0 through 8794 (0x225A), 49 distinct values; most common `0` ×3,566, `572 (0x23C)` ×71, `773 (0x305)` ×51, `542 (0x21E)` ×30, `771 (0x303)` ×26.

### recordTail

Twelve bytes at `+0x24..+0x2F`. The census finds the single sequence `0000000000000000000000FF` in all 3,840 records. `0x1021FF80` rotates them with the record; no listed reader reads them as values, so the client never reads them after the transform.


## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2` of `2` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x53 chunk header | 2 | 2 |
| `AbilityRecord` | repeated after the 0-byte payload prefix (as many as fit) | 3,840 | 2 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunkTag` | `uint8_t[4]` | +0x00 | constant | `636F6D6D` |
| `typeAndLength` | `uint32_t` | +0x04 | small set (2 values) | `393427 (0x600D3)` ×1, `1081555 (0x1080D3)` ×1; bits set: 0, 1, 4, 6, 7, 15, 17, 18, 20 (always set: 0, 1, 4, 6, 7) |
| `headerTail` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `id` | `uint16_t` | +0x00 | contiguous range | 0 .. 2815 (0xAFF), 2,816 distinct; most common `0` ×2, `1` ×2, `2` ×2, `3` ×2, `4` ×2 |
| `type` | `uint8_t` | +0x02 | widely variable | 0 .. 192 (0xC0), 36 distinct; most common `20 (0x14)` ×1,027, `3` ×519, `1` ×409, `18 (0x12)` ×339, `2` ×300 |
| `fallbackIconId` | `uint8_t` | +0x03 | widely variable | 16 (0x10) .. 66 (0x42), 26 distinct; most common `46 (0x2E)` ×2,780, `22 (0x16)` ×162, `47 (0x2F)` ×126, `42 (0x2A)` ×107, `40 (0x28)` ×77 |
| `listIconId` | `uint16_t` | +0x04 | widely variable | 0 .. 1085 (0x43D), 350 distinct; most common `46 (0x2E)` ×1,813, `0` ×955, `47 (0x2F)` ×60, `45 (0x2D)` ×56, `42 (0x2A)` ×48 |
| `manaCost` | `uint16_t` | +0x06 | widely variable | 0 .. 900 (0x384), 141 distinct; most common `0` ×2,677, `1` ×320, `900 (0x384)` ×256, `255 (0xFF)` ×210, `173 (0xAD)` ×55 |
| `sharedTimerId` | `uint16_t` | +0x08 | widely variable | 0 .. 900 (0x384), 238 distinct; most common `900 (0x384)` ×1,536, `0` ×593, `32 (0x20)` ×519, `1` ×368, `102 (0x66)` ×340 |
| `validTargets` | `uint16_t` | +0x0A | widely variable | 0 .. 62529 (0xF441), 242 distinct; most common `32 (0x20)` ×1,670, `1` ×729, `46 (0x2E)` ×544, `0` ×256, `3` ×127 |
| `tpCost` | `uint16_t` | +0x0C | widely variable | 0 .. 65535 (0xFFFF), 296 distinct; most common `65535 (0xFFFF)` ×1,770, `9999 (0x270F)` ×609, `0` ×547, `1000 (0x3E8)` ×138, `1500 (0x5DC)` ×63 |
| `chargeGroupKind` | `uint8_t` | +0x0E | widely variable | 0 .. 122 (0x7A), 49 distinct; most common `0` ×3,357, `101 (0x65)` ×52, `32 (0x20)` ×50, `105 (0x69)` ×49, `116 (0x74)` ×38 |
| `requiredLevel` | `uint8_t` | +0x0F | widely variable | 0 .. 255 (0xFF), 50 distinct; most common `0` ×2,365, `255 (0xFF)` ×612, `1` ×77, `32 (0x20)` ×75, `10 (0xA)` ×69 |
| `range` | `uint8_t` | +0x10 | widely variable | 0 .. 121 (0x79), 58 distinct; most common `0` ×1,830, `2` ×730, `15 (0xF)` ×313, `8` ×152, `12 (0xC)` ×122 |
| `targetSelectionIndex` | `uint8_t` | +0x11 | widely variable | 0 .. 121 (0x79), 60 distinct; most common `0` ×2,970, `8` ×273, `7` ×61, `32 (0x20)` ×52, `10 (0xA)` ×49 |
| `targetMode` | `uint8_t` | +0x12 | widely variable | 0 .. 121 (0x79), 44 distinct; most common `0` ×3,007, `3` ×166, `1` ×144, `2` ×144, `32 (0x20)` ×36 |
| `actionType` | `uint8_t` | +0x13 | widely variable | 0 .. 121 (0x79), 53 distinct; most common `0` ×2,010, `13 (0xD)` ×582, `1` ×427, `14 (0xE)` ×179, `5` ×172 |
| `recordData` | `uint8_t` | +0x14 | widely variable | 0 .. 121 (0x79), 33 distinct; most common `0` ×3,559, `101 (0x65)` ×29, `108 (0x6C)` ×24, `114 (0x72)` ×24, `115 (0x73)` ×21 |
| `tpScalingMode` | `uint8_t` | +0x15 | widely variable | 0 .. 255 (0xFF), 45 distinct; most common `0` ×3,365, `1` ×60, `7` ×43, `101 (0x65)` ×29, `16 (0x10)` ×27 |
| `tpValues` | `int16_t[3]` | +0x16 | widely variable | 246 distinct; element values -32763 .. 31353 (0x7A79); most common `000000000000` ×3,432, `000000010002` ×25, `650000000000` ×13 |
| `targetRuleKind` | `uint16_t` | +0x1C | widely variable | 0 .. 43 (0x2B), 43 distinct; most common `0` ×3,491, `2` ×75, `39 (0x27)` ×61, `3` ×34, `37 (0x25)` ×33 |
| `targetRuleSubtype` | `uint16_t` | +0x1E | widely variable | 0 .. 33159 (0x8187), 188 distinct; most common `0` ×3,547, `2` ×16, `1` ×14, `31 (0x1F)` ×8, `4` ×7 |
| `recordPayload` | `uint8_t[2]` | +0x20 | widely variable | 98 distinct; element values 0 .. 255 (0xFF); most common `0000` ×3,667, `3200` ×17, `1900` ×9 |
| `targetItemId` | `uint16_t` | +0x22 | widely variable | 0 .. 8794 (0x225A), 49 distinct; most common `0` ×3,566, `572 (0x23C)` ×71, `773 (0x305)` ×51, `542 (0x21E)` ×30, `771 (0x303)` ×26 |
| `recordTail` | `uint8_t[12]` | +0x24 | constant | `0000000000000000000000FF` |

Relations found in every record:

- `id` = the record index in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunkTag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunkHeader` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x101F6280` (+0x4 at 0x101F7260, 0x101F7373, 0x101F7525, 0x101F7852); `0x10224DF0` (+0x4 at 0x10224E1C); `0x10226190` (+0x4 at 0x10226245); `0x10226830` (+0x4 at 0x1022687C); `0x10226930` (+0x4 at 0x10226985) |
| `headerTail` | `ResourceChunkHeader` | `0x101F6280` (+0x8 at 0x101F6648, 0x101F670F, 0x101F677C, 0x101F67ED and 13 more); `0x102258B0` (+0x8 at 0x1022591C, 0x10225998, 0x102259C6, 0x102259E2); `0x10226830` (+0x8 at 0x10226861); `0x10226930` (+0x8 at 0x1022696E) |
| `id` | `AbilityRecord` | offset 0: not matched (every plain register read would match) |
| `type` | `AbilityRecord` | `0x1021FF80` (+0x2 at 0x1021FF91); `0x10224320` (+0x2 at 0x10224382); `0x102243A0` (+0x2 at 0x102243F8); `0x10224530` (+0x2 at 0x1022459E, 0x10224618); `0x102247E0` (+0x2 at 0x10224846); `0x10224AF0` (+0x2 at 0x10224B45); `0x10224BC0` (+0x2 at 0x10224D05); `0x10224DF0` (+0x2 at 0x10224E18, 0x10224E4F); `0x10226830` (+0x2 at 0x102268BF); `0x10226930` (+0x2 at 0x1022699C) |
| `fallbackIconId` | `AbilityRecord` | `0x101F6280` (+0x3 at 0x101F7264); `0x10226190` (+0x3 at 0x10226249) |
| `listIconId` | `AbilityRecord` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x101F6280` (+0x4 at 0x101F7260, 0x101F7373, 0x101F7525, 0x101F7852); `0x10224DF0` (+0x4 at 0x10224E1C); `0x10226190` (+0x4 at 0x10226245); `0x10226830` (+0x4 at 0x1022687C); `0x10226930` (+0x4 at 0x10226985) |
| `manaCost` | `AbilityRecord` | `0x102247E0` (+0x6 at 0x1022487C); `0x10226280` (+0x6 at 0x10226460, 0x102265BA) |
| `sharedTimerId` | `AbilityRecord` | `0x101F6280` (+0x8 at 0x101F6648, 0x101F670F, 0x101F677C, 0x101F67ED and 13 more); `0x102258B0` (+0x8 at 0x1022591C, 0x10225998, 0x102259C6, 0x102259E2); `0x10226830` (+0x8 at 0x10226861); `0x10226930` (+0x8 at 0x1022696E) |
| `validTargets` | `AbilityRecord` | `0x101F6280` (+0xA at 0x101F77D9); `0x102258B0` (+0xA at 0x1022595C) |
| `tpCost` | `AbilityRecord` | `0x1021FF80` (+0xC at 0x1021FFAE); `0x10226280` (+0xC at 0x10226383, 0x1022641B) |
| `chargeGroupKind` | `AbilityRecord` | `0x10224320` (+0xE at 0x10224344); `0x10224530` (+0xE at 0x1022458A); `0x102258B0` (+0xE at 0x10225915, 0x1022593B); `0x10226280` (+0xE at 0x10226337, 0x1022634E) |
| `requiredLevel` | `AbilityRecord` | `0x10226280` (+0xF at 0x102263AE) |
| `range` | `AbilityRecord` | `0x101F6280` (+0x10 at 0x101F67B6); `0x10224AF0` (+0x10 at 0x10224B3B, 0x10224B76) |
| `targetSelectionIndex` | `AbilityRecord` | `0x101F6280` (+0x11 at 0x101F67C2); `0x10224BC0` (+0x11 at 0x10224C1D) |
| `targetMode` | `AbilityRecord` | `0x101F6280` (+0x12 at 0x101F67CC); `0x10224BC0` (+0x12 at 0x10224C20) |
| `actionType` | `AbilityRecord` | `0x101F6280` (+0x13 at 0x101F67D6); `0x10224BC0` (+0x13 at 0x10224C26) |
| `recordData` | `AbilityRecord` | `0x10071360` (+0x14 at 0x1007196A); `0x101F6280` (+0x14 at 0x101F67E0, 0x101F6B3F) |
| `tpScalingMode` | `AbilityRecord` | `0x10224BC0` (+0x15 at 0x10224D6B) |
| `tpValues` | `AbilityRecord` | `0x101F6280` (+0x16 at 0x101F67F8, 0x101F6B36) |
| `targetRuleKind` | `AbilityRecord` | `0x10071360` (+0x1C at 0x1007195F); `0x10224BC0` (+0x1C at 0x10224CD6, 0x10224D33) |
| `targetRuleSubtype` | `AbilityRecord` | `0x10224BC0` (+0x1E at 0x10224D3A) |
| `recordPayload` | `AbilityRecord` | `0x101F6280` (+0x20 at 0x101F672C, 0x101F686A, 0x101F76D6) |
| `targetItemId` | `AbilityRecord` | `0x101F6280` (+0x22 at 0x101F673C, 0x101F6866, 0x101F76D1); `0x10224BC0` (+0x22 at 0x10224D43) |
| `recordTail` | `AbilityRecord` | `0x10071360` (+0x24 at 0x10071409, 0x1007141B, 0x10071451, 0x10071464); `0x101F6280` (+0x24 at 0x101F670B); `0x10226280` (+0x24 at 0x10226487) |

Readers decoded: `0x10071360`, `0x10071EF0`, `0x10074400`, `0x10168890`, `0x101F6280`, `0x1021FF80`, `0x10224320`, `0x102243A0`, `0x10224530`, `0x102247E0`, `0x10224AF0`, `0x10224BC0`, `0x10224DF0`, `0x102258B0`, `0x10226190`, `0x10226280`, `0x10226830`, `0x10226930`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 81 | `comm` | 268,144 | 135,168 | 2,816 ability rows |
| 83 | `comm` | 49,200 | 49,152 | 1,024 rows with names |

Walk the resource chunk chain from offset zero: each 16-byte header stores the type in bits `0..6` of the little-endian word at `+4` and the total chunk length in 16-byte units in bits `7..25`; `chunkBytes = ((word >> 7) & 0x7FFFF) * 16`. Select chunks whose low seven type bits are `0x53`. The payload starts 16 bytes after the header and is a whole number of 48-byte records (2,816 in `ROM/118/114.DAT`, 1,024 in `ROM/118/116.DAT`).

The stored records are encoded. Before reading fields, apply the transformation of `0x1021FF80` to each 48-byte record independently, in place. For record bytes `b[]`:

1. Read the selector bytes `b[2]`, `b[11]` and `b[12]`; they are not changed.
2. Compute `r = popcount(b[2]) - popcount(b[11]) + popcount(b[12])`, take the C/C++ signed remainder `r %= 5`, and set `mode = |r|`.
3. For every index `i` except 2, 11 and 12, rotate `b[i]` according to `mode`: 0 = rotate left 1 bit, 1 = rotate right 1 bit, 2 = rotate left 2 bits, 3 = rotate right 2 bits, 4 = rotate left 3 bits.

For **file 83 only**, compute the same mode from the original bytes. Rotate the name bytes at 11 and 12 too. All 1,024 names then contain only printable ASCII before a NUL within offsets 10 through 46. Keeping the two selector bytes unchanged yields only 554 printable names. This is a file observation. The December boot loop at `0x10168994` uses 48-byte steps up to `0x21000` bytes, which exceeds file 83's payload.

The client transform for file 81 skips indices 2, 11 and 12 in every record; there is no other compression, encryption or per-record padding. `ROM/118/114.DAT` contains the chunk at file offset 268,144 with total length 135,184 bytes and 2,816 records; after the transform its record ids run 0 through 2815.

This C# example walks a resource file, finds type-`0x53` chunks, applies the transform and prints the decoded fields of each record.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static class Chunk53Reader
{
    static int PopCount(byte v)
    {
        int count = 0;
        for (; v != 0; v >>= 1) count += v & 1;
        return count;
    }

    static void Transform(byte[] data, int at, bool names)
    {
        int remainder = PopCount(data[at + 2]) - PopCount(data[at + 11]) + PopCount(data[at + 12]);
        remainder %= 5;
        int mode = remainder < 0 ? -remainder : remainder;
        for (int i = 0; i < 48; i++)
        {
            if (i == 2 || (!names && (i == 11 || i == 12))) continue;
            byte value = data[at + i];
            byte high;
            switch (mode)
            {
                case 0: high = (byte)(value >> 7); value = (byte)(value * 2); break;
                case 1: high = (byte)(value << 7); value >>= 1; break;
                case 2: high = (byte)(value >> 6); value = (byte)(value << 2); break;
                case 3: high = (byte)(value << 6); value >>= 2; break;
                case 4: high = (byte)(value >> 5); value = (byte)(value << 3); break;
                default: continue;
            }
            data[at + i] = (byte)(high | value);
        }
    }

    static void Main(string[] args)
    {
        byte[] file = File.ReadAllBytes(args[0]);
        for (int at = 0; at < file.Length;)
        {
            if (file.Length - at < 16) throw new InvalidDataException("truncated header");
            uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(at + 4, 4));
            int length = (int)((word >> 7) & 0x7FFFF) * 16;
            if (length < 16 || length > file.Length - at) throw new InvalidDataException("bad length");
            if ((word & 0x7F) == 0x53)
            {
                if (length - 16 != 135168 && length - 16 != 49152)
                    throw new InvalidDataException("unknown table size");
                int payload = at + 16, count = (length - 16) / 48;
                for (int r = 0; r < count; r++)
                {
                    int p = payload + r * 48;
                    Transform(file, p, count == 1024);
                    ushort id = BinaryPrimitives.ReadUInt16LittleEndian(file.AsSpan(p, 2));
                    if (count == 1024)
                    {
                        string name = System.Text.Encoding.ASCII.GetString(file, p + 10, 37).Split('\0')[0];
                        Console.WriteLine($"{id} {name}");
                        continue;
                    }
                    byte type = file[p + 2];
                    ushort mana = BinaryPrimitives.ReadUInt16LittleEndian(file.AsSpan(p + 6, 2));
                    ushort timer = BinaryPrimitives.ReadUInt16LittleEndian(file.AsSpan(p + 8, 2));
                    ushort tpCost = BinaryPrimitives.ReadUInt16LittleEndian(file.AsSpan(p + 0x0C, 2));
                    Console.WriteLine($"record {r}: id={id} type={type} mana={mana} timer={timer} tpCost={tpCost}");
                }
            }
            at += length;
        }
    }
}
```

For file id 81 the decoded record's first field is its id and the remaining bytes match the `AbilityRecord` layout above; file id 83's decoded bytes from `+0x0A` onward are not ability-record values (see Description).

## Readers

<!-- xidats:generated:begin readers -->
- `0x10071360`
- `0x10071EF0`
- `0x10074400`
- `0x10168890`
- `0x1021FF80`
- `0x10224320`
- `0x102243A0`
- `0x10224530`
- `0x102247E0`
- `0x10224AF0`
- `0x10224BC0`
- `0x10224DF0`
- `0x102258B0`
- `0x10226190`
- `0x10226280`
- `0x10226830`
- `0x10226930`
- `0x101F6280`
<!-- xidats:generated:end readers -->

The client's path for type `0x53`:

- `0x10071360` selects the resource implementation from the chunk type; type `0x53` has no dedicated case and takes the default generic resource path.
- `0x10071EF0` copies the encoded chunk, header included, into the resource body and returns the byte count.
- `0x10074400` initializes a category query; the boot path asks for category 83, and `0x10074470` matches a resource whose low seven type bits equal 83.
- `0x10168890` stores the type-`0x53` payload pointer as the ability-record table and transforms the first 2,816 records with `0x1021FF80`.
- `0x1021FF80` computes the per-record rotation mode from popcounts of bytes 2, 11 and 12 and rotates the other 45 bytes in place.
- `0x10224320` finds the learned ability whose timer applies to a charge-group ability.
- `0x102243A0` computes recast time and charges from the record's `type`.
- `0x10224530` searches the record ranges for a matching ability name and returns its `id`.
- `0x102247E0` prints learned abilities of one kind with their `manaCost`.
- `0x10224AF0` installs target-selection rules using `range` and paired ability kinds.
- `0x10224BC0` resolves target state from `targetSelectionIndex`, `targetMode`, `actionType`, `id`, the rule words, `tpScalingMode` and `tpValues`.
- `0x10224DF0` interpolates the three `tpValues` entries at 1000, 2000 and 3000 TP.
- `0x102258B0` opens a submenu for a nonzero `chargeGroupKind`, otherwise passes `validTargets` to target selection.
- `0x10226190` draws an ability row using `fallbackIconId` and `listIconId`.
- `0x10226280` evaluates usability from `chargeGroupKind`, `tpCost`, `manaCost` and `requiredLevel`.
- `0x10226830` and `0x10226930` read `sharedTimerId` to compute recast seconds and charges.
- `0x101F6280` reads `listIconId` and `fallbackIconId` for ability row payloads (and also reads other row record types).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 81 | `ROM/118/114.DAT` | 403344 | unknown |
| 83 | `ROM/118/116.DAT` | 98384 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
