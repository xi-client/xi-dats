# FFXIDat names (to verify)

Names, offsets and values that the [FFXIDat](https://github.com/XiyanFlowC/FFXIDat) project by XiyanFlowC uses for DAT formats, struct fields and enums. They come from FFXIDat's core library headers and README, which are released under the Unlicense (public domain). They were collected in ffximain (`docs/ia/names/ffxidat`) and copied here on 2026-12-18.

**None of these has been verified yet.** Each name, offset and value is FFXIDat's reading, not ours. The plan is to confirm every row against the retail DAT files and the ffximain source, so that xi-dats states the fact from its own work and no longer depends on this list. Until a row is confirmed that way, treat it as a hint. The `Verified` column is for that work: `no` means not yet checked.

Names that ffximain took from ShiningFantasia (GPL-3.0) and xi-tinkerer (AGPL-3.0) are deliberately left out.

Offsets in the field table assume natural alignment, as worked out in ffximain; an empty offset means the member's type was not known, so the offsets after it are uncertain too.

## Formats

The formats FFXIDat's README lists, with the magic it gives where it gives one.

| Format | Magic | FFXIDat's description | Verified |
|---|---|---|---|
| XISTRING | `XISTRING` | System messages | no |
| DMsg | `d_msg` | System messages and menu text | no |
| Event Strings |  | Per-area dialogue and event text (e.g., ROM/22/17.DAT) | no |
| Fixed Phrase |  | Auto-translate dictionary entries | no |
| Item Data |  | Equipment, weapons, usables, currency, etc. | no |
| Status Data |  | Status effects and buffs | no |
| Records of Eminence |  | Quest and category data | no |
| Monster Bridge |  | Monster name data | no |
| Block Files | `menu` | Menu layouts and textures | no |

## Struct fields

### BlockFileHeader

From `BlockFile.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `type` | 0x0 | `char` | [4] |  | no |
| `flg1` | 0x4 | `uint8_t` |  |  | no |
| `flg2` | 0x5 | `uint8_t` |  |  | no |
| `ukn` | 0x6 | `uint16_t` |  |  | no |
| `ukn1` | 0x8 | `uint32_t` |  |  | no |
| `ukn2` | 0xC | `uint32_t` |  |  | no |
| `ukn3` | 0x10 | `uint32_t` |  |  | no |
| `ukn4` | 0x14 | `uint32_t` |  |  | no |
| `ukn5` | 0x18 | `uint32_t` |  |  | no |
| `ukn6` | 0x1C | `uint32_t` |  |  | no |

### BlockHeader

From `BlockFile.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `name` | 0x0 | `char` | [4] |  | no |
| `type` | 0x4 | `uint32_t` |  | 7 | no |
| `size` | 0x4 | `uint32_t` |  | 25 | no |
| `padding` | 0x8 | `uint32_t` | [2] |  | no |

### MenuLayoutBlock

From `BlockFile.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `group` | 0x0 | `char` | [8] |  | no |
| `name` | 0x8 | `char` | [8] |  | no |
| `dstCount` | 0x10 | `uint8_t` |  |  | no |
| `srcCount` | 0x11 | `uint8_t` |  |  | no |
| `padding` | 0x12 | `uint8_t` | [14] |  | no |
| `size` | 0x20 | `uint16_t` |  |  | no |
| `ukn1` | 0x22 | `uint16_t` |  |  | no |
| `ukn2` | 0x24 | `uint16_t` |  |  | no |
| `ukn3` | 0x26 | `uint16_t` |  |  | no |
| `ukn4` | 0x28 | `uint16_t` |  |  | no |
| `ukn5` | 0x2A | `uint16_t` |  |  | no |
| `ukn6` | 0x2C | `uint16_t` |  |  | no |
| `flags` | 0x2E | `uint8_t` | [18] |  | no |
| `ukn7` | 0x40 | `uint32_t` |  |  | no |
| `group` | 0x44 | `char` | [8] |  | no |
| `name` | 0x4C | `char` | [8] |  | no |

### ImageClipBlock

From `BlockFile.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `group` | 0x0 | `char` | [8] |  | no |
| `name` | 0x8 | `char` | [8] |  | no |
| `refCount` | 0x10 | `uint8_t` |  |  | no |
| `groupCount` | 0x12 | `uint16_t` |  |  | no |
| `imageCount` | 0x14 | `uint8_t` |  |  | no |

### DMsgHeader

From `DMsg.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `magic_header` | 0x0 | `char` | [8] |  | no |
| `ukn1` | 0x8 | `int16_t` |  |  | no |
| `obs` | 0xA | `int16_t` |  |  | no |
| `ukn2` | 0xC | `int32_t` |  |  | no |
| `ukn3` | 0x10 | `int32_t` |  |  | no |
| `fileSize` | 0x14 | `int32_t` |  |  | no |
| `headerSize` | 0x18 | `int32_t` |  |  | no |
| `indexSize` | 0x1C | `int32_t` |  |  | no |
| `blockSize` | 0x20 | `int32_t` |  |  | no |
| `dataSize` | 0x24 | `int32_t` |  |  | no |
| `entriesCount` | 0x28 | `int32_t` |  |  | no |
| `one` | 0x2C | `int32_t` |  |  | no |
| `zero` | 0x30 | `int32_t` | [4] |  | no |

### DMsgIndex

From `DMsg.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `offset` | 0x0 | `int32_t` |  |  | no |
| `size` | 0x4 | `int32_t` |  |  | no |

### EventStringBaseHeader

From `EventStringBase.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `size` | 0x0 | `uint32_t` |  | 24 | no |
| `flag` | 0x0 | `uint32_t` |  | 8 | no |

### fixed_phrase_category

From `FixedPhrase.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `a` | 0x0 | `uint8_t` |  |  | no |
| `b` | 0x1 | `uint8_t` |  |  | no |
| `cat` | 0x2 | `uint8_t` |  |  | no |
| `ent` | 0x3 | `uint8_t` |  |  | no |

### fixed_phrase_category_header

From `FixedPhrase.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `cat` | 0x0 | `fixed_phrase_category` |  |  | no |
| `cat_name` | 0x4 | `char` | [32] |  | no |
| `cat_pron` | 0x24 | `char` | [32] |  | no |
| `count` | 0x44 | `int32_t` |  |  | no |
| `size` | 0x48 | `int32_t` |  |  | no |

### ImageHeader

From `Image.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `type` | 0x0 | `uint8_t` |  |  | no |
| `group` | 0x1 | `char` | [8] |  | no |
| `name` | 0x9 | `char` | [8] |  | no |
| `version` | 0x14 | `uint32_t` |  |  | no |
| `width` | 0x18 | `uint32_t` |  |  | no |
| `height` | 0x1C | `uint32_t` |  |  | no |
| `mipmapCount` | 0x20 | `uint16_t` |  |  | no |
| `bitCount` | 0x22 | `uint16_t` |  |  | no |
| `ukn` | 0x24 | `uint32_t` | [6] |  | no |

### DxtImageHeader

From `Image.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `fourCC` | 0x0 | `char` | [4] |  | no |
| `textureSize` | 0x4 | `uint32_t` |  |  | no |
| `pitch` | 0x8 | `uint32_t` |  |  | no |

### RGBA

From `Image.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `r` | 0x0 | `uint8_t` |  |  | no |
| `g` | 0x1 | `uint8_t` |  |  | no |
| `b` | 0x2 | `uint8_t` |  |  | no |
| `a` | 0x3 | `uint8_t` |  |  | no |

### ItemHeader

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `id` | 0x0 | `uint32_t` |  |  | no |
| `is_wall_decoration` | 0x4 | `uint8_t` |  | 1 | no |
| `is_gm_item` | 0x4 | `uint8_t` |  | 1 | no |
| `is_in_mystery_box` | 0x4 | `uint8_t` |  | 1 | no |
| `ukn_flg1` | 0x4 | `uint8_t` |  | 1 | no |
| `is_alt` | 0x4 | `uint8_t` |  | 1 | no |
| `is_inscribable` | 0x4 | `uint8_t` |  | 1 | no |
| `is_not_listable` | 0x4 | `uint8_t` |  | 1 | no |
| `is_scroll` | 0x4 | `uint8_t` |  | 1 | no |
| `is_linkshell` | 0x5 | `uint8_t` |  | 1 | no |
| `is_usable` | 0x5 | `uint8_t` |  | 1 | no |
| `is_npc_tradeable` | 0x5 | `uint8_t` |  | 1 | no |
| `is_equipment` | 0x5 | `uint8_t` |  | 1 | no |
| `is_unsellable` | 0x5 | `uint8_t` |  | 1 | no |
| `is_unmailable` | 0x5 | `uint8_t` |  | 1 | no |
| `is_ex` | 0x5 | `uint8_t` |  | 1 | no |
| `is_rare` | 0x5 | `uint8_t` |  | 1 | no |
| `stack_size` | 0x6 | `uint16_t` |  |  | no |
| `item_type` | 0x8 | `uint16_t` |  |  | no |
| `resource_id` | 0xA | `uint16_t` |  |  | no |
| `valid_targets` | 0xC | `uint16_t` |  |  | no |

### ItemJobApplicability

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `rsv1` | 0x0 | `uint32_t` |  | 1 | no |
| `war` | 0x0 | `uint32_t` |  | 1 | no |
| `mnk` | 0x0 | `uint32_t` |  | 1 | no |
| `whm` | 0x0 | `uint32_t` |  | 1 | no |
| `blm` | 0x0 | `uint32_t` |  | 1 | no |
| `rdm` | 0x0 | `uint32_t` |  | 1 | no |
| `thf` | 0x0 | `uint32_t` |  | 1 | no |
| `pld` | 0x0 | `uint32_t` |  | 1 | no |
| `drk` | 0x0 | `uint32_t` |  | 1 | no |
| `bst` | 0x0 | `uint32_t` |  | 1 | no |
| `brd` | 0x0 | `uint32_t` |  | 1 | no |
| `rng` | 0x0 | `uint32_t` |  | 1 | no |
| `sam` | 0x0 | `uint32_t` |  | 1 | no |
| `nin` | 0x0 | `uint32_t` |  | 1 | no |
| `drg` | 0x0 | `uint32_t` |  | 1 | no |
| `smn` | 0x0 | `uint32_t` |  | 1 | no |
| `blu` | 0x0 | `uint32_t` |  | 1 | no |
| `cor` | 0x0 | `uint32_t` |  | 1 | no |
| `pup` | 0x0 | `uint32_t` |  | 1 | no |
| `dnc` | 0x0 | `uint32_t` |  | 1 | no |
| `sch` | 0x0 | `uint32_t` |  | 1 | no |
| `geo` | 0x0 | `uint32_t` |  | 1 | no |
| `run` | 0x0 | `uint32_t` |  | 1 | no |
| `mon` | 0x0 | `uint32_t` |  | 1 | no |
| `rsv2` | 0x0 | `uint32_t` |  | 8 | no |

### ItemEquipSlot

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `main_hand` | 0x0 | `uint16_t` |  | 1 | no |
| `sub_hand` | 0x0 | `uint16_t` |  | 1 | no |
| `ranged` | 0x0 | `uint16_t` |  | 1 | no |
| `ammo` | 0x0 | `uint16_t` |  | 1 | no |
| `head` | 0x0 | `uint16_t` |  | 1 | no |
| `body` | 0x0 | `uint16_t` |  | 1 | no |
| `hands` | 0x0 | `uint16_t` |  | 1 | no |
| `legs` | 0x0 | `uint16_t` |  | 1 | no |
| `feet` | 0x0 | `uint16_t` |  | 1 | no |
| `neck` | 0x0 | `uint16_t` |  | 1 | no |
| `waist` | 0x0 | `uint16_t` |  | 1 | no |
| `left_ear` | 0x0 | `uint16_t` |  | 1 | no |
| `right_ear` | 0x0 | `uint16_t` |  | 1 | no |
| `left_ring` | 0x0 | `uint16_t` |  | 1 | no |
| `right_ring` | 0x0 | `uint16_t` |  | 1 | no |
| `back` | 0x0 | `uint16_t` |  | 1 | no |

### ItemRaceApplicability

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `None` | 0x0 | `uint16_t` |  | 1 | no |
| `HumeMale` | 0x0 | `uint16_t` |  | 1 | no |
| `HumeFemale` | 0x0 | `uint16_t` |  | 1 | no |
| `ElvaanMale` | 0x0 | `uint16_t` |  | 1 | no |
| `ElvaanFemale` | 0x0 | `uint16_t` |  | 1 | no |
| `TaruMale` | 0x0 | `uint16_t` |  | 1 | no |
| `TaruFemale` | 0x0 | `uint16_t` |  | 1 | no |
| `Mithra` | 0x0 | `uint16_t` |  | 1 | no |
| `Galka` | 0x0 | `uint16_t` |  | 1 | no |
| `Rsv` | 0x0 | `uint16_t` |  | 7 | no |

### ItemArmourSpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `level` | 0x0 | `int16_t` |  |  | no |
| `equip_slots` | 0x2 | `ItemEquipSlot` |  |  | no |
| `equip_races` | 0x4 | `ItemRaceApplicability` |  |  | no |
| `equip_jobs` | 0x8 | `ItemJobApplicability` |  |  | no |
| `slvl` | 0xC | `uint16_t` |  |  | no |
| `shield_size` | 0xE | `uint16_t` |  |  | no |
| `max_charges` | 0x10 | `uint8_t` |  |  | no |
| `cast_factor` | 0x11 | `uint8_t` |  |  | no |
| `use_time` | 0x12 | `uint16_t` |  |  | no |
| `reuse_time` | 0x14 | `uint16_t` |  |  | no |
| `ukn1` | 0x16 | `uint16_t` |  |  | no |
| `related_item_id` | 0x18 | `uint16_t` |  |  | no |
| `ilvl` | 0x1A | `uint16_t` |  |  | no |
| `ukn3` | 0x1C | `uint16_t` |  |  | no |
| `ukn4` | 0x1E | `uint16_t` |  |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemPuppetSlot

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `head` | 0x0 | `uint16_t` |  | 1 | no |
| `body` | 0x0 | `uint16_t` |  | 1 | no |
| `attachment` | 0x0 | `uint16_t` |  | 1 | no |
| `rsv` | 0x0 | `uint16_t` |  | 13 | no |

### ItemPuppetSpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `equip_slots` | 0x0 | `ItemPuppetSlot` |  |  | no |
| `fire` | 0x2 | `uint8_t` |  | 4 | no |
| `ice` | 0x2 | `uint8_t` |  | 4 | no |
| `air` | 0x3 | `uint8_t` |  | 4 | no |
| `earth` | 0x3 | `uint8_t` |  | 4 | no |
| `thunder` | 0x4 | `uint8_t` |  | 4 | no |
| `water` | 0x4 | `uint8_t` |  | 4 | no |
| `light` | 0x5 | `uint8_t` |  | 4 | no |
| `dark` | 0x5 | `uint8_t` |  | 4 | no |
| `ukn` | 0x8 | `uint32_t` |  |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemNormalSpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `element` | 0x0 | `int16_t` |  |  | no |
| `storage` | 0x2 | `int16_t` |  |  | no |
| `related_item_id` | 0x4 | `int16_t` |  |  | no |
| `ukn4` | 0x6 | `int16_t` |  |  | no |
| `ukn5` | 0x8 | `int16_t` |  |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemUsableSpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `cast_factor` | 0x0 | `int16_t` |  |  | no |
| `ukn1` | 0x4 | `int32_t` |  |  | no |
| `ukn2` | 0x8 | `int32_t` |  |  | no |
| `ukn3` | 0xC | `int32_t` |  |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemUsableOldSpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `cast_factor` | 0x0 | `int16_t` |  |  | no |
| `ukn1` | 0x4 | `int32_t` |  |  | no |
| `ukn2` | 0x8 | `int32_t` |  |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemWeaponSpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `level` | 0x0 | `uint16_t` |  |  | no |
| `equip_slots` | 0x2 | `ItemEquipSlot` |  |  | no |
| `races` | 0x4 | `ItemRaceApplicability` |  |  | no |
| `jobs` | 0x8 | `ItemJobApplicability` |  |  | no |
| `slvl` | 0xC | `uint16_t` |  |  | no |
| `ukn2` | 0xE | `uint16_t` |  |  | no |
| `dmg` | 0x10 | `uint16_t` |  |  | no |
| `delay` | 0x12 | `uint16_t` |  |  | no |
| `dps` | 0x14 | `uint16_t` |  |  | no |
| `skill` | 0x16 | `uint8_t` |  |  | no |
| `ukn12` | 0x17 | `uint8_t` |  |  | no |
| `ukn7` | 0x18 | `uint16_t` |  |  | no |
| `ukn9` | 0x1A | `uint16_t` |  |  | no |
| `max_charges` | 0x1C | `uint8_t` |  |  | no |
| `cast_factor` | 0x1D | `uint8_t` |  |  | no |
| `use_time` | 0x1E | `uint16_t` |  |  | no |
| `reuse_time` | 0x20 | `uint16_t` |  |  | no |
| `ukn20` | 0x22 | `uint16_t` |  |  | no |
| `related_item_id` | 0x24 | `uint16_t` |  |  | no |
| `ilvl` | 0x26 | `uint16_t` |  |  | no |
| `ukn22` | 0x28 | `uint16_t` |  |  | no |
| `ukn23` | 0x2A | `uint16_t` |  |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemSlipSpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `ukn` | 0x0 | `uint8_t` | [70] |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemInstinctSpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `ukn` | 0x0 | `uint16_t` | [13] |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemCurrencySpec

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `ukn` | 0x0 | `uint16_t` |  |  | no |
| `info_rec` |  | `Record` |  |  | no |

### ItemEntry

From `ItemData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `header` | 0x0 | `ItemHeader` |  |  | no |
| `spec` |  | `ItemSpecData` |  |  | no |
| `image_length` |  | `uint32_t` |  |  | no |
| `image_data` |  | `char` | [2427] |  | no |
| `end_marker` |  | `uint8_t` |  |  | no |

### MBRecord

From `MonBridge.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `id` | 0x0 | `uint32_t` |  |  | no |
| `idx` | 0x4 | `uint16_t` |  |  | no |
| `name` | 0x6 | `char` | [32] |  | no |
| `para1` | 0x26 | `int16_t` | [5] |  | no |
| `para2` | 0x30 | `int8_t` | [64] |  | no |
| `raw` | 0x70 | `char` | [528] |  | no |
| `info_rec` |  | `Record` |  |  | no |

### RecordString

From `Record.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `one` | 0x0 | `int32_t` |  |  | no |
| `zero` | 0x4 | `int32_t` | [6] |  | no |
| `str` | 0x1C | `char` | [1] |  | no |

### RecordSpec

From `Record.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `offset` | 0x0 | `int32_t` |  |  | no |
| `type` | 0x4 | `int32_t` |  |  | no |

### Record

From `Record.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `cellCount` | 0x0 | `int32_t` |  |  | no |
| `spec` | 0x4 | `RecordSpec` | [1] |  | no |

### RoeQuestEntry

From `RecordsOfEminence.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `id` | 0x0 | `uint32_t` |  |  | no |
| `release_date` | 0x4 | `uint32_t` |  |  | no |
| `repeatable` | 0x8 | `uint32_t` |  |  | no |
| `target_count` | 0xC | `uint32_t` |  |  | no |
| `emi_reward` | 0x10 | `uint32_t` |  |  | no |
| `exp_reward` | 0x14 | `uint32_t` |  |  | no |
| `cap_reward` | 0x18 | `uint32_t` |  |  | no |
| `uni_reward` | 0x1C | `uint32_t` |  |  | no |
| `raw` | 0x20 | `char` | [3039] |  | no |
| `info_rec` |  | `Record` |  |  | no |

### RoeCategoryEntry

From `RecordsOfEminence.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `id` | 0x0 | `uint32_t` |  |  | no |
| `count_of_children` | 0x4 | `uint32_t` |  |  | no |
| `child_id` | 0x8 | `uint32_t` |  |  | no |
| `quest_flag` | 0xC | `uint32_t` |  |  | no |
| `ukn` | 0x10 | `uint32_t` | [3] |  | no |

### StatusEntry

From `StatusData.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `id` | 0x0 | `uint16_t` |  |  | no |
| `flg` | 0x2 | `uint16_t` |  |  | no |
| `spec` |  | `StatusSpecData` |  |  | no |
| `image_length` |  | `uint32_t` |  |  | no |
| `image_data` |  | `char` | [5499] |  | no |
| `end_marker` |  | `uint8_t` |  |  | no |

### XiStringHeader

From `XiString.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `magicHeader` | 0x0 | `char` | [8] |  | no |
| `version` | 0x8 | `int32_t` |  |  | no |
| `zero` | 0xC | `int32_t` | [5] |  | no |
| `fileSize` | 0x20 | `int32_t` |  |  | no |
| `entriesCount` | 0x24 | `int32_t` |  |  | no |
| `indicesSize` | 0x28 | `int32_t` |  |  | no |
| `dataSize` | 0x2C | `int32_t` |  |  | no |
| `reserved` | 0x30 | `int32_t` |  |  | no |
| `id` | 0x34 | `int32_t` |  |  | no |

### XiStringIndex

From `XiString.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `offset` | 0x0 | `int32_t` |  |  | no |
| `size` | 0x4 | `uint16_t` |  |  | no |
| `flag1` | 0x6 | `uint16_t` |  |  | no |
| `flag2` | 0x8 | `uint16_t` |  |  | no |
| `flag3` | 0xA | `uint16_t` |  |  | no |

### StringEntry

From `XiString.h`.

| Field | Offset | Type | Array | Bits | Verified |
|---|---|---|---|---|---|
| `str` |  | `std::string` |  |  | no |

## Enums

### BlockType

From `BlockFile.h`.

| Member | Value | Hex | Verified |
|---|---|---|---|
| `BT_MENU_FORM` | 48 | 0x30 | no |
| `BT_IMAGE_SET` | 49 | 0x31 | no |
| `BT_IMAGE` | 32 | 0x20 | no |
| `BT_END` | 0 | 0x0 | no |

### MappingType

From `BlockFile.h`.

| Member | Value | Hex | Verified |
|---|---|---|---|
| `MT_NORMAL` | 0 | 0x0 | no |
| `MT_FLIP_HORIZONTAL` | 1 | 0x1 | no |
| `MT_FLIP_VERTICAL` | 2 | 0x2 | no |
| `MT_FLIP_BOTH` | 3 | 0x3 | no |

### Mode

From `DMsg.h`.

| Member | Value | Hex | Verified |
|---|---|---|---|
| `Block` | 0 | 0x0 | no |
| `Variable` | 1 | 0x1 | no |

### ImageType

From `Image.h`.

| Member | Value | Hex | Verified |
|---|---|---|---|
| `IT_BITMAP` | 0 | 0x0 | no |
| `IT_DXT1` | 1 | 0x1 | no |
| `IT_DXT2` | 2 | 0x2 | no |
| `IT_DXT3` | 3 | 0x3 | no |
| `IT_DXT4` | 4 | 0x4 | no |
| `IT_DXT5` | 5 | 0x5 | no |

### SkillType

From `ItemData.h`.

| Member | Value | Hex | Verified |
|---|---|---|---|
| `None` | 0 | 0x0 | no |
| `HandToHand` | 1 | 0x1 | no |
| `Dagger` | 2 | 0x2 | no |
| `Sword` | 3 | 0x3 | no |
| `GreatSword` | 4 | 0x4 | no |
| `Axe` | 5 | 0x5 | no |
| `GreatAxe` | 6 | 0x6 | no |
| `Scythe` | 7 | 0x7 | no |
| `Polearm` | 8 | 0x8 | no |
| `Katana` | 9 | 0x9 | no |
| `GreatKatana` | 10 | 0xA | no |
| `Club` | 11 | 0xB | no |
| `Staff` | 12 | 0xC | no |
| `Weapon12` | 13 | 0xD | no |
| `Weapon11` | 14 | 0xE | no |
| `Weapon10` | 15 | 0xF | no |
| `Weapon9` | 16 | 0x10 | no |
| `Weapon8` | 17 | 0x11 | no |
| `Weapon7` | 18 | 0x12 | no |
| `Weapon6` | 19 | 0x13 | no |
| `Weapon5` | 20 | 0x14 | no |
| `Weapon4` | 21 | 0x15 | no |
| `AutomatonMelee` | 22 | 0x16 | no |
| `AutomatonArchery` | 23 | 0x17 | no |
| `AutomatonMagic` | 24 | 0x18 | no |
| `Archery` | 25 | 0x19 | no |
| `Marksmanship` | 26 | 0x1A | no |
| `Throwing` | 27 | 0x1B | no |
| `Guard` | 28 | 0x1C | no |
| `Evasion` | 29 | 0x1D | no |
| `Shield` | 30 | 0x1E | no |
| `Parrying` | 31 | 0x1F | no |
| `DivineMagic` | 32 | 0x20 | no |
| `HealingMagic` | 33 | 0x21 | no |
| `EnhancingMagic` | 34 | 0x22 | no |
| `EnfeeblingMagic` | 35 | 0x23 | no |
| `ElementalMagic` | 36 | 0x24 | no |
| `DarkMagic` | 37 | 0x25 | no |
| `SummoningMagic` | 38 | 0x26 | no |
| `Ninjutsu` | 39 | 0x27 | no |
| `Singing` | 40 | 0x28 | no |
| `StringedInstrument` | 41 | 0x29 | no |
| `WindInstrument` | 42 | 0x2A | no |
| `BlueMagic` | 43 | 0x2B | no |
| `Geomancy` | 44 | 0x2C | no |
| `Handbell` | 45 | 0x2D | no |
| `Magic2` | 46 | 0x2E | no |
| `Magic1` | 47 | 0x2F | no |
| `Fishing` | 48 | 0x30 | no |
| `Woodworking` | 49 | 0x31 | no |
| `Smithing` | 50 | 0x32 | no |
| `Goldsmithing` | 51 | 0x33 | no |
| `Clothcraft` | 52 | 0x34 | no |
| `Leatherworking` | 53 | 0x35 | no |
| `Bonecraft` | 54 | 0x36 | no |
| `Alchemy` | 55 | 0x37 | no |
| `Cooking` | 56 | 0x38 | no |
| `Synergy` | 57 | 0x39 | no |
| `Synthesis6` | 58 | 0x3A | no |
| `Synthesis5` | 59 | 0x3B | no |
| `Synthesis4` | 60 | 0x3C | no |
| `Synthesis3` | 61 | 0x3D | no |
| `Synthesis2` | 62 | 0x3E | no |
| `Synthesis1` | 63 | 0x3F | no |

### ItemSpecType

From `ItemData.h`.

| Member | Value | Hex | Verified |
|---|---|---|---|
| `NORMAL` | 0 | 0x0 | no |
| `USABLE` | 1 | 0x1 | no |
| `WEAPON` | 2 | 0x2 | no |
| `ARMOUR` | 3 | 0x3 | no |
| `PUPPET` | 4 | 0x4 | no |
| `SLIP` | 5 | 0x5 | no |
| `CURRENCY` | 6 | 0x6 | no |
| `INSTINCT` | 7 | 0x7 | no |

### RecordFormat

From `RecordFormat.h`.

| Member | Value | Hex | Verified |
|---|---|---|---|
| `Unknown` | 0 | 0x0 | no |
| `ItemJapanese` | 1 | 0x1 | no |
| `logFlag` | 2 | 0x2 | no |
| `singular` | 3 | 0x3 | no |
| `plural` | 4 | 0x4 | no |
| `description` | 5 | 0x5 | no |
| `questName` | 6 | 0x6 | no |
| `empty` | 7 | 0x7 | no |
| `description` | 8 | 0x8 | no |

## Source

- [FFXIDat](https://github.com/XiyanFlowC/FFXIDat) by XiyanFlowC, core library and README, Unlicense. Copied by way of [ffximain](https://github.com/xi-client/ffximain) `docs/ia/names/ffxidat`.
