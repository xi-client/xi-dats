# FFXIDat names compared with these pages

This page compares DAT format, field and enum names used by [FFXIDat](https://github.com/XiyanFlowC/FFXIDat) by XiyanFlowC, released under the Unlicense (public domain).
Links give the corresponding file layouts; differences distinguish stored bytes from library objects and selectors.

## Names that match

Offsets are hexadecimal bytes unless a row says otherwise. Enum rows give values instead of offsets.
Chunk offsets start at the payload; shared-header offsets start at the chunk. Item subtype corrections use absolute record offsets.
The two item strides are 0x1400 (Japanese/English) and 0xC00 (German/French).
Item spec tables below use the 0x1400 layout, except ItemUsableOldSpec. The linked page gives every 0xC00 layout.
For an old `ukn` name, a matching row identifies the same bytes; the new name explains their meaning.

### Formats

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `XISTRING` | [Indexed strings and message templates](../Formats/XiString.md) | XISTRING | Yes |
| `DMsg` | [Typed message tables](../Formats/DMsg.md) | d_msg | Yes |
| `Event Strings` | [Dialog](../Formats/Dialog.md) | — | Yes |
| `Fixed Phrase` | [Chat phrase dictionaries](../Formats/PhraseDictionary.md) | — | Yes |
| `Item Data` | [Item records](../Formats/ItemInfo.md) | — | Yes |
| `Status Data` | [Status records](../Formats/StatusInfo.md) | — | Yes |
| `Records of Eminence` | [Objective and resource-menu records](../Formats/ItemInfo.md) | — | Yes |
| `Monster Bridge` | [Species records](../Formats/ItemInfo.md) | — | Yes; Monstrosity species, not per-zone entity names |
| `Block Files` | [Menu resource containers](../Formats/MenuTable.md) | menu | Yes |

### BlockFileHeader

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `type` | [ResourceChunkHeader.tag](../Basics/ResourceContainer.md) | 0x0 | Yes |
| `ukn1` | [parentCell](../Basics/ResourceContainer.md) | 0x8 | Yes |
| `ukn2` | [nextResourceCell](../Basics/ResourceContainer.md) | 0xC | Yes |

### BlockHeader

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `name` | [tag](../Basics/ResourceContainer.md) | 0x0 | Yes |
| `type` | [typeAndLength bits 0–6](../Basics/ResourceContainer.md) | 0x4 | Yes |

### MenuLayoutBlock

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `group` | [FormHeader.name[0:8]](../Formats/Chunk_30.md) | 0x0 | Yes |
| `srcCount` | [FormHeader.buttonCount](../Formats/Chunk_30.md) | 0x11 | Yes |
| `padding` | [FormHeader.padding](../Formats/Chunk_30.md) | 0x12 | Yes |
| `size` | [Frame.length](../Formats/Chunk_30.md) | 0x20 | Same bytes; signed int16 |
| `ukn1` | [Frame.x](../Formats/Chunk_30.md) | 0x22 | Same bytes; signed int16 |
| `ukn2` | [Frame.y](../Formats/Chunk_30.md) | 0x24 | Same bytes; signed int16 |
| `ukn3` | [Frame.cursorX](../Formats/Chunk_30.md) | 0x26 | Same bytes; signed int16 |
| `ukn4` | [Frame.cursorY](../Formats/Chunk_30.md) | 0x28 | Same bytes; signed int16 |
| `ukn5` | [Frame.width](../Formats/Chunk_30.md) | 0x2A | Same bytes; signed int16 |
| `ukn6` | [Frame.height](../Formats/Chunk_30.md) | 0x2C | Same bytes; signed int16 |
| `group` | [ImageReference.name[0:8]](../Formats/Chunk_30.md) | 0x44 | Yes |
| `name` | [ImageReference.name[8:16]](../Formats/Chunk_30.md) | 0x4C | Yes |

### ImageClipBlock

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `group` | [ImageSetHeader.setKey[0:8]](../Formats/Chunk_31.md) | 0x0 | Yes |
| `name` | [ImageSetHeader.setKey[8:16]](../Formats/Chunk_31.md) | 0x8 | Yes |
| `refCount` | [referenceCount](../Formats/Chunk_31.md) | 0x10 | Yes |

### DMsgHeader

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `magic_header` | [signature](../Formats/DMsg.md) | 0x0 | Yes |
| `ukn1` | [version](../Formats/DMsg.md) | 0x8 | Yes |
| `obs` | [complement](../Formats/DMsg.md) | 0xA | Yes |
| `ukn3` | [word10](../Formats/DMsg.md) | 0x10 | Yes |
| `fileSize` | [fileSize](../Formats/DMsg.md) | 0x14 | Yes |
| `headerSize` | [headerSize](../Formats/DMsg.md) | 0x18 | Yes |
| `indexSize` | [indexSize](../Formats/DMsg.md) | 0x1C | Yes |
| `blockSize` | [rowStride](../Formats/DMsg.md) | 0x20 | Yes |
| `dataSize` | [dataSize](../Formats/DMsg.md) | 0x24 | Yes |
| `entriesCount` | [rowCount](../Formats/DMsg.md) | 0x28 | Yes |
| `one` | [word2c](../Formats/DMsg.md) | 0x2C | Yes |

### DMsgIndex

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `offset` | [DirectoryEntry.offset](../Formats/DMsg.md) | 0x0 | Yes |
| `size` | [DirectoryEntry.size](../Formats/DMsg.md) | 0x4 | Yes |

### EventStringBaseHeader

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `size` | [payloadLengthLE (24 bits)](../Formats/Dialog.md) | 0x0 | Yes |
| `flag` | [descrambleMarker (high byte)](../Formats/Dialog.md) | 0x0 | Yes |

### fixed_phrase_category

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `a` | [PhraseId.type](../Formats/PhraseDictionary.md) | 0x0 | Yes |
| `b` | [PhraseId.language](../Formats/PhraseDictionary.md) | 0x1 | Yes |
| `cat` | [PhraseId.groupId](../Formats/PhraseDictionary.md) | 0x2 | Yes |
| `ent` | [PhraseId.wordId](../Formats/PhraseDictionary.md) | 0x3 | Yes |

### fixed_phrase_category_header

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `cat` | [PhraseId prefix](../Formats/PhraseDictionary.md) | 0x0 | Yes |
| `cat_name` | [name](../Formats/PhraseDictionary.md) | 0x4 | Yes |
| `cat_pron` | [reading](../Formats/PhraseDictionary.md) | 0x24 | Yes |
| `count` | [wordCount](../Formats/PhraseDictionary.md) | 0x44 | Yes |
| `size` | [payloadSize](../Formats/PhraseDictionary.md) | 0x48 | Yes |

### ImageHeader

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `group` | [key[0:8]](../Formats/Chunk_20.md) | 0x1 | Yes |
| `name` | [key[8:16]](../Formats/Chunk_20.md) | 0x9 | Yes |

### DxtImageHeader

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `fourCC` | [Format marker (1TXD or 3TXD)](../Formats/Chunk_20.md) | 0x0 | Yes |
| `textureSize` | [CompressedHeader.byteCount (+4 after marker)](../Formats/Chunk_20.md) | 0x4 | Yes |
| `pitch` | [CompressedHeader.rowPitch (+8 after marker)](../Formats/Chunk_20.md) | 0x8 | Yes |

### RGBA

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `g` | [Color32.green](../Formats/Chunk_20.md) | 0x1 | Yes |
| `a` | [Color32.alpha](../Formats/Chunk_20.md) | 0x3 | Yes |

### ItemHeader

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `id` | [itemId](../Formats/ItemInfo.md) | 0x00 | Yes |
| `ukn_flg1` | [flags bit 3](../Formats/ItemInfo.md) | 0x04, bit 3 | Same bit; never set |
| `is_not_listable` | [flags bit 6: Cannot be listed at auction](../Formats/ItemInfo.md) | 0x4, bit 6 | Yes |
| `is_unsellable` | [flags bit 12: Cannot be sold to NPC shops](../Formats/ItemInfo.md) | 0x5, bit 4 | Yes |
| `is_unmailable` | [flags bit 13: Cannot be delivered normally](../Formats/ItemInfo.md) | 0x5, bit 5 | Yes |
| `is_ex` | [flags bit 14: Cannot be traded or sold in a bazaar](../Formats/ItemInfo.md) | 0x5, bit 6 | Yes |
| `is_rare` | [flags bit 15: Rare](../Formats/ItemInfo.md) | 0x5, bit 7 | Yes |

### ItemJobApplicability

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `rsv1` | [jobs: Reserved](../Formats/ItemInfo.md) | 0x00, bit 0 | Yes; never set |
| `war` | [jobs: Warrior](../Formats/ItemInfo.md) | 0x00, bit 1 | Yes |
| `mnk` | [jobs: Monk](../Formats/ItemInfo.md) | 0x00, bit 2 | Yes |
| `whm` | [jobs: White Mage](../Formats/ItemInfo.md) | 0x00, bit 3 | Yes |
| `blm` | [jobs: Black Mage](../Formats/ItemInfo.md) | 0x00, bit 4 | Yes |
| `rdm` | [jobs: Red Mage](../Formats/ItemInfo.md) | 0x00, bit 5 | Yes |
| `thf` | [jobs: Thief](../Formats/ItemInfo.md) | 0x00, bit 6 | Yes |
| `pld` | [jobs: Paladin](../Formats/ItemInfo.md) | 0x00, bit 7 | Yes |
| `drk` | [jobs: Dark Knight](../Formats/ItemInfo.md) | 0x00, bit 8 | Yes |
| `bst` | [jobs: Beastmaster](../Formats/ItemInfo.md) | 0x00, bit 9 | Yes |
| `brd` | [jobs: Bard](../Formats/ItemInfo.md) | 0x00, bit 10 | Yes |
| `rng` | [jobs: Ranger](../Formats/ItemInfo.md) | 0x00, bit 11 | Yes |
| `sam` | [jobs: Samurai](../Formats/ItemInfo.md) | 0x00, bit 12 | Yes |
| `nin` | [jobs: Ninja](../Formats/ItemInfo.md) | 0x00, bit 13 | Yes |
| `drg` | [jobs: Dragoon](../Formats/ItemInfo.md) | 0x00, bit 14 | Yes |
| `smn` | [jobs: Summoner](../Formats/ItemInfo.md) | 0x00, bit 15 | Yes |
| `blu` | [jobs: Blue Mage](../Formats/ItemInfo.md) | 0x00, bit 16 | Yes |
| `cor` | [jobs: Corsair](../Formats/ItemInfo.md) | 0x00, bit 17 | Yes |
| `pup` | [jobs: Puppetmaster](../Formats/ItemInfo.md) | 0x00, bit 18 | Yes |
| `dnc` | [jobs: Dancer](../Formats/ItemInfo.md) | 0x00, bit 19 | Yes |
| `sch` | [jobs: Scholar](../Formats/ItemInfo.md) | 0x00, bit 20 | Yes |
| `geo` | [jobs: Geomancer](../Formats/ItemInfo.md) | 0x00, bit 21 | Yes |
| `run` | [jobs: Rune Fencer](../Formats/ItemInfo.md) | 0x00, bit 22 | Yes |
| `rsv2` | [jobs: unused bits](../Formats/ItemInfo.md) | 0x00, bits 24–31 | Yes; never set |

### ItemEquipSlot

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `main_hand` | [slots: Main](../Formats/ItemInfo.md) | 0x00, bit 0 | Yes |
| `sub_hand` | [slots: Sub](../Formats/ItemInfo.md) | 0x00, bit 1 | Yes |
| `ranged` | [slots: Ranged](../Formats/ItemInfo.md) | 0x00, bit 2 | Yes |
| `ammo` | [slots: Ammo](../Formats/ItemInfo.md) | 0x00, bit 3 | Yes |
| `head` | [slots: Head](../Formats/ItemInfo.md) | 0x00, bit 4 | Yes |
| `body` | [slots: Body](../Formats/ItemInfo.md) | 0x00, bit 5 | Yes |
| `hands` | [slots: Hands](../Formats/ItemInfo.md) | 0x00, bit 6 | Yes |
| `legs` | [slots: Legs](../Formats/ItemInfo.md) | 0x00, bit 7 | Yes |
| `feet` | [slots: Feet](../Formats/ItemInfo.md) | 0x00, bit 8 | Yes |
| `neck` | [slots: Neck](../Formats/ItemInfo.md) | 0x00, bit 9 | Yes |
| `waist` | [slots: Waist](../Formats/ItemInfo.md) | 0x00, bit 10 | Yes |
| `left_ear` | [slots: Left ear](../Formats/ItemInfo.md) | 0x00, bit 11 | Yes |
| `right_ear` | [slots: Right ear](../Formats/ItemInfo.md) | 0x00, bit 12 | Yes |
| `left_ring` | [slots: Left ring](../Formats/ItemInfo.md) | 0x00, bit 13 | Yes |
| `right_ring` | [slots: Right ring](../Formats/ItemInfo.md) | 0x00, bit 14 | Yes |
| `back` | [slots: Back](../Formats/ItemInfo.md) | 0x00, bit 15 | Yes |

### ItemRaceApplicability

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `HumeMale` | [races: Hume male](../Formats/ItemInfo.md) | 0x00, bit 1 | Yes |
| `HumeFemale` | [races: Hume female](../Formats/ItemInfo.md) | 0x00, bit 2 | Yes |
| `ElvaanMale` | [races: Elvaan male](../Formats/ItemInfo.md) | 0x00, bit 3 | Yes |
| `ElvaanFemale` | [races: Elvaan female](../Formats/ItemInfo.md) | 0x00, bit 4 | Yes |
| `TaruMale` | [races: Tarutaru male](../Formats/ItemInfo.md) | 0x00, bit 5 | Yes |
| `TaruFemale` | [races: Tarutaru female](../Formats/ItemInfo.md) | 0x00, bit 6 | Yes |
| `Mithra` | [races: Mithra](../Formats/ItemInfo.md) | 0x00, bit 7 | Yes |
| `Galka` | [races: Galka](../Formats/ItemInfo.md) | 0x00, bit 8 | Yes |
| `Rsv` | [races: unused](../Formats/ItemInfo.md) | 0x00, bits 9–15 | Yes; never set |

### ItemArmourSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `level` | [Armor.level](../Formats/ItemInfo.md) | record +0x10 | Yes; record offset shown |
| `equip_slots` | [Armor.slots](../Formats/ItemInfo.md) | record +0x12 | Yes; record offset shown |
| `equip_races` | [Armor.races](../Formats/ItemInfo.md) | record +0x14 | Yes; record offset shown |
| `equip_jobs` | [Armor.jobs](../Formats/ItemInfo.md) | record +0x18 | Yes; record offset shown |
| `max_charges` | [Armor.charges](../Formats/ItemInfo.md) | record +0x20 | Yes; record offset shown |
| `cast_factor` | [Armor.castTime](../Formats/ItemInfo.md) | record +0x21 | Yes; record offset shown |
| `use_time` | [Armor.reuseDelay](../Formats/ItemInfo.md) | record +0x22 | Yes; record offset shown |
| `info_rec` | [Armor.Packed row](../Formats/ItemInfo.md) | record +0x30 | Yes; completed offset |

### ItemPuppetSlot

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `rsv` | [slots unused high bits](../Formats/ItemInfo.md) | 0x00 bits 3–15 | Yes; never set |

### ItemPuppetSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `equip_slots` | [Puppet.slots](../Formats/ItemInfo.md) | record +0x10 | Yes; record offset shown |
| `info_rec` | [Puppet.Packed row](../Formats/ItemInfo.md) | record +0x1C | Yes; completed offset |

### ItemNormalSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `element` | [General.element](../Formats/ItemInfo.md) | record +0x10 | Yes; record offset shown |
| `storage` | [General.storage](../Formats/ItemInfo.md) | record +0x12 | Yes; record offset shown |
| `info_rec` | [General.Packed row](../Formats/ItemInfo.md) | record +0x1C | Yes; completed offset |

### ItemUsableSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `cast_factor` | [Usable.castTime](../Formats/ItemInfo.md) | record +0x10 | Yes; record offset shown |
| `info_rec` | [Usable.Packed row](../Formats/ItemInfo.md) | record +0x1C | Yes; completed offset |

### ItemUsableOldSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `cast_factor` | [UsableLegacy.castTime](../Formats/ItemInfo.md) | record +0x0E | Yes; record offset shown |
| `info_rec` | [UsableLegacy.Packed row](../Formats/ItemInfo.md) | record +0x18 | Yes; completed offset |

### ItemWeaponSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `level` | [Weapon.level](../Formats/ItemInfo.md) | record +0x10 | Yes; record offset shown |
| `equip_slots` | [Weapon.slots](../Formats/ItemInfo.md) | record +0x12 | Yes; record offset shown |
| `races` | [Weapon.races](../Formats/ItemInfo.md) | record +0x14 | Yes; record offset shown |
| `jobs` | [Weapon.jobs](../Formats/ItemInfo.md) | record +0x18 | Yes; record offset shown |
| `dmg` | [Weapon.damage](../Formats/ItemInfo.md) | record +0x20 | Yes; record offset shown |
| `delay` | [Weapon.delay](../Formats/ItemInfo.md) | record +0x22 | Yes; record offset shown |
| `max_charges` | [Weapon.charges](../Formats/ItemInfo.md) | record +0x2C | Yes; record offset shown |
| `cast_factor` | [Weapon.castTime](../Formats/ItemInfo.md) | record +0x2D | Yes; record offset shown |
| `use_time` | [Weapon.reuseDelay](../Formats/ItemInfo.md) | record +0x2E | Yes; record offset shown |
| `info_rec` | [Weapon.Packed row](../Formats/ItemInfo.md) | record +0x3C | Yes; completed offset |

### ItemSlipSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `info_rec` | [Grid.Packed row](../Formats/ItemInfo.md) | record +0x54 | Yes; completed offset |

### ItemInstinctSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `info_rec` | [Instinct.Packed row](../Formats/ItemInfo.md) | record +0x2C | Yes; completed offset |

### ItemCurrencySpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `info_rec` | [Currency.Packed row](../Formats/ItemInfo.md) | record +0x14 | Yes; completed offset |

### ItemEntry

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `image_length` | [IconLength.bytes (record +0x280)](../Formats/ItemInfo.md) | 0x280 | Yes |
| `end_marker` | [RecordEnd.marker (+stride−1)](../Formats/ItemInfo.md) | stride − 1 | Yes |

### MBRecord

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `id` | [SpeciesLegacyHeader.itemId](../Formats/ItemInfo.md) | 0x0 | Yes |
| `name` | [SpeciesLegacyHeader.displayName](../Formats/ItemInfo.md) | 0x06 legacy; 0x08 expanded | Yes; 32-byte display name |
| `info_rec` | [Packed row (record +0x70 legacy, +0x74 expanded)](../Formats/ItemInfo.md) | 0x70 | Yes |

### RecordString

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `zero` | [TextPayload.reserved[2:26]](../Formats/DMsg.md) | 0x4 | Yes |
| `str` | [TextPayload.text](../Formats/DMsg.md) | 0x1C | Yes |

### RecordSpec

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `offset` | [FieldEntry.offset](../Formats/DMsg.md) | 0x0 | Yes |
| `type` | [FieldEntry.type](../Formats/DMsg.md) | 0x4 | Yes |

### Record

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `spec` | [FieldEntry array](../Formats/DMsg.md) | 0x4 | Yes |

### RoeQuestEntry

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `id` | [Objective.itemId](../Formats/ItemInfo.md) | 0x0 | Yes |
| `release_date` | [Objective.attributes (YYYYMMDD)](../Formats/ItemInfo.md) | 0x4 | Yes |
| `repeatable` | [Objective.repeatable](../Formats/ItemInfo.md) | 0x8 | Yes |
| `target_count` | [Objective.requiredCount](../Formats/ItemInfo.md) | 0xC | Yes |
| `emi_reward` | [Objective.sparks](../Formats/ItemInfo.md) | 0x10 | Yes |
| `exp_reward` | [Objective.experience](../Formats/ItemInfo.md) | 0x14 | Yes |
| `cap_reward` | [Objective.capacityPoints](../Formats/ItemInfo.md) | 0x18 | Yes |
| `uni_reward` | [Objective.accolades](../Formats/ItemInfo.md) | 0x1C | Yes |
| `info_rec` | [Packed row (+0x20 expanded, +0x1C legacy)](../Formats/ItemInfo.md) | 0x20 | Yes |

### RoeCategoryEntry

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `id` | [ResourceMenu.itemId](../Formats/ItemInfo.md) | 0x0 | Yes |
| `ukn` | [First MenuEntry.conditions[1:4]](../Formats/ItemInfo.md) | 0x10 | Yes |

### StatusEntry

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `id` | [recordId](../Formats/StatusInfo.md) | 0x0 | Yes |
| `spec` | [Embedded packed text row (+0x04)](../Formats/StatusInfo.md) | 0x04 | Yes |
| `image_length` | [iconLength (+0x280)](../Formats/StatusInfo.md) | 0x280 | Yes |
| `image_data` | [imageAndPadding (+0x284, 5499 bytes)](../Formats/StatusInfo.md) | 0x284 | Yes |
| `end_marker` | [marker (+0x17FF)](../Formats/StatusInfo.md) | 0x17FF | Yes |

### XiStringHeader

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `fileSize` | [fileSize](../Formats/XiString.md) | 0x20 | Yes |
| `entriesCount` | [entryCount](../Formats/XiString.md) | 0x24 | Yes |
| `indicesSize` | [metadataBytes](../Formats/XiString.md) | 0x28 | Yes |
| `dataSize` | [dataBytes](../Formats/XiString.md) | 0x2C | Yes |
| `reserved` | Going by its original name (`Time`), this is a time field; all installed values are 0. | 0x30 | Yes |

### XiStringIndex

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `offset` | [XiStringEntry.offset](../Formats/XiString.md) | 0x0 | Yes |
| `size` | [length](../Formats/XiString.md) | 0x4 | Yes |
| `flag2` | Going by its original name (`MaxSize`), this is a maximum size. It is a signed 16-bit field at +8; all installed values are 0. | 0x8 | Yes |
| `flag3` | Going by its original name (`Pad`), this is padding. It is a signed 16-bit field at +10 and contains the varying upper half of storedTail. | 0xA | Yes |

### BlockType

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `BT_MENU_FORM` | [Menu form](../Formats/Chunk_30.md) | 0x30 | Yes |
| `BT_IMAGE_SET` | [Image set](../Formats/Chunk_31.md) | 0x31 | Yes |
| `BT_IMAGE` | [Texture](../Formats/Chunk_20.md) | 0x20 | Yes |
| `BT_END` | [Group end](../Formats/Chunk_00.md) | 0x0 | Yes |

### MappingType

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `MT_NORMAL` | [No mirroring](../Formats/Chunk_31.md) | 0x0 | Yes |
| `MT_FLIP_HORIZONTAL` | [Reverse U](../Formats/Chunk_31.md) | 0x1 | Yes |
| `MT_FLIP_VERTICAL` | [Reverse V](../Formats/Chunk_31.md) | 0x2 | Yes |
| `MT_FLIP_BOTH` | [Reverse U and V](../Formats/Chunk_31.md) | 0x3 | Yes |

### SkillType

| FFXIDat name | Our name | Offset | Same meaning? |
|---|---|---|---|
| `HandToHand` | [skill: Hand-to-Hand](../Formats/ItemInfo.md) | 0x1 | Yes |
| `Dagger` | [skill: Dagger](../Formats/ItemInfo.md) | 0x2 | Yes |
| `Sword` | [skill: Sword](../Formats/ItemInfo.md) | 0x3 | Yes |
| `GreatSword` | [skill: Great Sword](../Formats/ItemInfo.md) | 0x4 | Yes |
| `Axe` | [skill: Axe](../Formats/ItemInfo.md) | 0x5 | Yes |
| `GreatAxe` | [skill: Great Axe](../Formats/ItemInfo.md) | 0x6 | Yes |
| `Scythe` | [skill: Scythe](../Formats/ItemInfo.md) | 0x7 | Yes |
| `Polearm` | [skill: Polearm](../Formats/ItemInfo.md) | 0x8 | Yes |
| `Katana` | [skill: Katana](../Formats/ItemInfo.md) | 0x9 | Yes |
| `GreatKatana` | [skill: Great Katana](../Formats/ItemInfo.md) | 0xA | Yes |
| `Club` | [skill: Club](../Formats/ItemInfo.md) | 0xB | Yes |
| `Staff` | [skill: Staff](../Formats/ItemInfo.md) | 0xC | Yes |
| `AutomatonMelee` | [Automaton melee](../Formats/DMsg.md) | 0x16 | Yes; label in DMsg |
| `AutomatonArchery` | [Automaton ranged](../Formats/DMsg.md) | 0x17 | Yes; label in DMsg |
| `AutomatonMagic` | [Automaton magic](../Formats/DMsg.md) | 0x18 | Yes; label in DMsg |
| `Archery` | [skill: Archery](../Formats/ItemInfo.md) | 0x19 | Yes |
| `Marksmanship` | [skill: Marksmanship](../Formats/ItemInfo.md) | 0x1A | Yes |
| `Throwing` | [skill: Throwing](../Formats/ItemInfo.md) | 0x1B | Yes |
| `Guard` | [Guarding](../Formats/DMsg.md) | 0x1C | Yes; label in DMsg |
| `Evasion` | [Evasion](../Formats/DMsg.md) | 0x1D | Yes; label in DMsg |
| `Shield` | [Shield](../Formats/DMsg.md) | 0x1E | Yes; label in DMsg |
| `Parrying` | [Parrying](../Formats/DMsg.md) | 0x1F | Yes; label in DMsg |
| `DivineMagic` | [Divine magic](../Formats/DMsg.md) | 0x20 | Yes; label in DMsg |
| `HealingMagic` | [Healing magic](../Formats/DMsg.md) | 0x21 | Yes; label in DMsg |
| `EnhancingMagic` | [Enhancing magic](../Formats/DMsg.md) | 0x22 | Yes; label in DMsg |
| `EnfeeblingMagic` | [Enfeebling magic](../Formats/DMsg.md) | 0x23 | Yes; label in DMsg |
| `ElementalMagic` | [Elemental magic](../Formats/DMsg.md) | 0x24 | Yes; label in DMsg |
| `DarkMagic` | [Dark magic](../Formats/DMsg.md) | 0x25 | Yes; label in DMsg |
| `SummoningMagic` | [Summoning magic](../Formats/DMsg.md) | 0x26 | Yes; label in DMsg |
| `Ninjutsu` | [Ninjutsu](../Formats/DMsg.md) | 0x27 | Yes; label in DMsg |
| `Singing` | [Singing](../Formats/DMsg.md) | 0x28 | Yes; label in DMsg |
| `StringedInstrument` | [skill: Stringed instrument](../Formats/ItemInfo.md) | 0x29 | Yes |
| `WindInstrument` | [skill: Wind instrument](../Formats/ItemInfo.md) | 0x2A | Yes |
| `BlueMagic` | [Blue magic](../Formats/DMsg.md) | 0x2B | Yes; label in DMsg |
| `Geomancy` | [Geomancy](../Formats/DMsg.md) | 0x2C | Yes; label in DMsg |
| `Handbell` | [skill: Handbell](../Formats/ItemInfo.md) | 0x2D | Yes |
| `Fishing` | [skill: Fishing](../Formats/ItemInfo.md) | 0x30 | Yes |

Weapon labels come from DMsg file 55653, rows 24–42.
Other skill labels occur in file 55692 at row `255 + value`; Guarding and Evasion occur in file 55686, rows 222 and 224.
These text labels do not imply that every skill value occurs in weapon records.

## Names that differ

### BlockFileHeader

- `flg1`: [typeAndLength low byte](../Basics/ResourceContainer.md); 0x4 → 0x04. This byte mixes the seven-bit type with the low length bit.
- `flg2`: [typeAndLength second byte](../Basics/ResourceContainer.md); 0x5 → 0x05. This byte is part of the 19-bit length, not a separate flag.
- `ukn`: [typeAndLength high half](../Basics/ResourceContainer.md); 0x6 → 0x06. Length bits, version and flags share this word.
- `ukn3`: [MenuRootPayload padding](../Basics/ResourceContainer.md); 0x10 → 0x10. The menu root has 16 zero payload bytes; these words are not part of the shared header.
- `ukn4`: [MenuRootPayload padding](../Basics/ResourceContainer.md); 0x14 → 0x14. The menu root has 16 zero payload bytes; these words are not part of the shared header.
- `ukn5`: [MenuRootPayload padding](../Basics/ResourceContainer.md); 0x18 → 0x18. The menu root has 16 zero payload bytes; these words are not part of the shared header.
- `ukn6`: [MenuRootPayload padding](../Basics/ResourceContainer.md); 0x1C → 0x1C. The menu root has 16 zero payload bytes; these words are not part of the shared header.

### BlockHeader

- `size`: [typeAndLength bits 7–25](../Basics/ResourceContainer.md); 0x4 → 0x04 bits 7–25. Length is 19 bits in 16-byte units; the upper six bits hold flags and version, not length.
- `padding`: [parentCell and nextResourceCell](../Basics/ResourceContainer.md); 0x8 → 0x08, 0x0C. These are link cells; three stored headers contain nonzero values in each cell.

### MenuLayoutBlock

- `name`: [FormHeader.name[8:16]](../Formats/Chunk_30.md); 0x8 → 0x08. One fixed 16-byte lookup key; the eight-byte halves are not independent strings.
- `dstCount`: [FormHeader.stored](../Formats/Chunk_30.md); 0x10 → 0x10. All 2,609 forms store 1; this is not a destination count.
- `flags`: [Frame.minX through Frame.padding](../Formats/Chunk_30.md); 0x2E → 0x2E–0x3F. The 18 bytes mix signed coordinates, byte fields and eight zero padding bytes.
- `ukn7`: [ImageReference.kind and number](../Formats/Chunk_30.md); 0x40 → 0x40. First image reference starts here: two signed 16-bit fields, not one word.

### ImageClipBlock

- `groupCount`: [ShapeTableHeader.shapeCount](../Formats/Chunk_31.md); 0x12 → 17 + 16 × referenceCount. Shape count follows the auxiliary names; all 1,667 chunks have 1–242 names, not a count at fixed 0x12.
- `imageCount`: [ShapeHeader.quadCount](../Formats/Chunk_31.md); 0x14 → 19 + 16 × referenceCount, then variable. Each shape has its own quad count; no fixed field exists at 0x14.

### DMsgHeader

- `ukn2`: [format and formatHigh](../Formats/DMsg.md); 0xC → 0x0C, 0x0E. Two 16-bit fields: 3 and 0 in all 311 headers.
- `zero`: [reserved and packedSubentryStride](../Formats/DMsg.md); 0x30 → 0x30–0x3F. All stored bytes are zero; the final 16-bit word also has a stride meaning in memory.

### ImageHeader

- `type`: [TextureHeader.flags](../Formats/Chunk_20.md); 0x0 → 0x00. Stored values 1, 5, 129, 161, 177 combine variant and compression bits, not ImageType values.
- `version`: [headerSize](../Formats/Chunk_20.md); 0x14 → 0x11. Packed header: 40 in all 104,493 texture chunks; not a version at 0x14.
- `width`: [width](../Formats/Chunk_20.md); 0x18 → 0x15. Packed field, three bytes earlier than 0x18; values 2–1024 pixels.
- `height`: [height](../Formats/Chunk_20.md); 0x1C → 0x19. Packed field, three bytes earlier than 0x1C; values 1–2048 pixels.
- `mipmapCount`: [planes](../Formats/Chunk_20.md); 0x20 → 0x1D. Value 1 in every chunk; this is bitmap plane count, not stored mip levels.
- `bitCount`: [bitsPerPixel](../Formats/Chunk_20.md); 0x22 → 0x1F. Packed field; stored depths 4, 8, 16, 32.
- `ukn`: [compression through outputFormat](../Formats/Chunk_20.md); 0x24 → 0x21–0x38. Six bitmap words start three bytes earlier; final word selects 16- or 32-bit output.

### RGBA

- `r`: [Color32.red](../Formats/Chunk_20.md); 0x0 → 0x02. Bitmap pixels and palettes store B, G, R, A. Image-set corner colors separately store R, G, B, A.
- `b`: [Color32.blue](../Formats/Chunk_20.md); 0x2 → 0x00. Bitmap pixels and palettes store B, G, R, A. Image-set corner colors separately store R, G, B, A.

### ItemHeader

- `is_alt`: [Account delivery rule](../Formats/ItemInfo.md); 0x4, bit 4. Name is_alt does not describe the account-delivery rule.
- `is_usable`: [flags bit 10: Usable item](../Formats/ItemInfo.md); 0x05 bit 1 → bit 2. The usable-item bit is 0x0400; the listed bitfield assigns 0x0200 instead.
- `is_npc_tradeable`: [flags bit 10: Usable item](../Formats/ItemInfo.md); 0x05 bit 2. The listed mask 0x0400 enables item use; it does not describe NPC trading.
- `stack_size`: [stack](../Formats/ItemInfo.md); 0x6 → 0x08 (same old offset in 0xC00 records). The 0x1400 layout has 32-bit flags; the 0xC00 layout has 16-bit flags.
- `item_type`: [kind](../Formats/ItemInfo.md); 0x8 → 0x0A (same old offset in 0xC00 records). The 0x1400 layout has 32-bit flags; the 0xC00 layout has 16-bit flags.
- `resource_id`: [sortKey](../Formats/ItemInfo.md); 0x0A → 0x0C (0x0A in 0xC00 records). This is an ordering/category key, not a file resource ID; General values are 100, 200, 65000.
- `valid_targets`: [targets](../Formats/ItemInfo.md); 0xC → 0x0E (same old offset in 0xC00 records). The 0x1400 layout has 32-bit flags; the 0xC00 layout has 16-bit flags.
- `is_wall_decoration` to `is_equipment`: [flags bits 0 to 11](../Formats/ItemInfo.md). The item page lists the stored bits and says which ones the client uses. Two names do not cover the stored items or client use: bit 7 (`is_scroll`) is also set on Corsair dice and a few other items, and bit 0 (`is_wall_decoration`) lets an augmented copy be sent to your other characters. The client does not read bits 2 (`is_in_mystery_box`) and 5 (`is_inscribable`); those names come from FFXIDat.

### ItemArmourSpec

- `slvl`: [Armor.superior (one byte)](../Formats/ItemInfo.md); 0xC → record +0x1C. Armor records place superior (one byte) at record +0x1C; spec-relative offsets cannot be used as record offsets.
- `shield_size`: [Armor.shieldSize](../Formats/ItemInfo.md); 0xE → record +0x1E. Going by the values, shield size. 0 covers non-shields and three shields; nonzero sizes are 1 to 6.
- `reuse_time`: [Armor.reuseInterval (32 bits)](../Formats/ItemInfo.md); 0x14 → record +0x24. Reuse interval needs 32 bits: values reach 604800 seconds, exceeding 65535.
- `ukn1`: [Armor.reuseInterval high half](../Formats/ItemInfo.md); 0x16 → record +0x26. Armor records place reuseInterval high half at record +0x26; spec-relative offsets cannot be used as record offsets.
- `related_item_id`: [Armor.firstVersionId](../Formats/ItemInfo.md); 0x18 → record +0x28. Going by the values, item number of the first version of the same item; 0 = no link.
- `ilvl`: [Armor.itemLevel and descriptionMode (one byte each)](../Formats/ItemInfo.md); 0x1A → record +0x2A. Armor records place itemLevel and descriptionMode (one byte each) at record +0x2A; spec-relative offsets cannot be used as record offsets.
- `ukn3`: [Armor.itemMode and targetRange](../Formats/ItemInfo.md); 0x1C → record +0x2C. Armor records place itemMode and targetRange at record +0x2C; spec-relative offsets cannot be used as record offsets.
- `ukn4`: [Armor.targetMode and actionType](../Formats/ItemInfo.md); 0x1E → record +0x2E. Armor records place targetMode and actionType at record +0x2E; spec-relative offsets cannot be used as record offsets.

### ItemPuppetSlot

- `head`: [slots bit 0](../Formats/ItemInfo.md); 0x00 bit 0. Stored masks 0, 1, 2, 3 are copied as equipment slots; the page does not assign head/body meanings.
- `body`: [slots bit 1](../Formats/ItemInfo.md); 0x00 bit 1. Stored masks 0, 1, 2, 3 are copied as equipment slots; the page does not assign head/body meanings.

### ItemPuppetSpec

- `fire`: [Puppet.elementLoads Fire nibble](../Formats/ItemInfo.md); 0x2 → record +0x14. Puppet records place elementLoads Fire nibble at record +0x14; spec-relative offsets cannot be used as record offsets.
- `ice`: [Puppet.elementLoads Ice nibble](../Formats/ItemInfo.md); 0x2 → record +0x14. Puppet records place elementLoads Ice nibble at record +0x14; spec-relative offsets cannot be used as record offsets.
- `air`: [Puppet.elementLoads Wind nibble](../Formats/ItemInfo.md); 0x3 → record +0x15. Puppet records place elementLoads Wind nibble at record +0x15; spec-relative offsets cannot be used as record offsets.
- `earth`: [Puppet.elementLoads Earth nibble](../Formats/ItemInfo.md); 0x3 → record +0x15. Puppet records place elementLoads Earth nibble at record +0x15; spec-relative offsets cannot be used as record offsets.
- `thunder`: [Puppet.elementLoads Lightning nibble](../Formats/ItemInfo.md); 0x4 → record +0x16. Puppet records place elementLoads Lightning nibble at record +0x16; spec-relative offsets cannot be used as record offsets.
- `water`: [Puppet.elementLoads Water nibble](../Formats/ItemInfo.md); 0x4 → record +0x16. Puppet records place elementLoads Water nibble at record +0x16; spec-relative offsets cannot be used as record offsets.
- `light`: [Puppet.elementLoads Light nibble](../Formats/ItemInfo.md); 0x5 → record +0x17. Puppet records place elementLoads Light nibble at record +0x17; spec-relative offsets cannot be used as record offsets.
- `dark`: [Puppet.elementLoads Dark nibble](../Formats/ItemInfo.md); 0x5 → record +0x17. Puppet records place elementLoads Dark nibble at record +0x17; spec-relative offsets cannot be used as record offsets.
- `ukn`: [Puppet.level and firstVersionId](../Formats/ItemInfo.md); 0x8 → record +0x18. Puppet records place level and firstVersionId at record +0x18; spec-relative offsets cannot be used as record offsets.

### ItemNormalSpec

- `related_item_id`: [General.firstVersionId](../Formats/ItemInfo.md); 0x4 → record +0x14. Going by the values, item number of the first version of the same item; 0 = no link.
- `ukn4`: [General.padding and learnedKind](../Formats/ItemInfo.md); 0x6 → record +0x16. General records place padding and learnedKind at record +0x16; spec-relative offsets cannot be used as record offsets.
- `ukn5`: [General.learnedId](../Formats/ItemInfo.md); 0x8 → record +0x18. General records place learnedId at record +0x18; spec-relative offsets cannot be used as record offsets.

### ItemUsableSpec

- `ukn1`: [Usable.learnedKind, learnedId and padding](../Formats/ItemInfo.md); 0x4 → record +0x14. Usable records place learnedKind, learnedId and padding at record +0x14; spec-relative offsets cannot be used as record offsets.
- `ukn2`: [Usable.targetRange, targetMode, actionType and padding](../Formats/ItemInfo.md); 0x8 → record +0x18. Usable records place targetRange, targetMode, actionType and padding at record +0x18; spec-relative offsets cannot be used as record offsets.
- `ukn3`: [Usable.PackedRowHeader](../Formats/ItemInfo.md); 0xC → record +0x1C. The packed row starts at +0x1C; this word already belongs to its field-count prefix.

### ItemUsableOldSpec

- `ukn1`: [UsableLegacy.learnedKind, learnedId and padding](../Formats/ItemInfo.md); 0x4 → record +0x12. UsableLegacy records place learnedKind, learnedId and padding at record +0x12; spec-relative offsets cannot be used as record offsets.
- `ukn2`: [UsableLegacy.targetRange and targetMode](../Formats/ItemInfo.md); 0x8 → record +0x16. UsableLegacy records place targetRange and targetMode at record +0x16; spec-relative offsets cannot be used as record offsets.

### ItemWeaponSpec

- `slvl`: [Weapon.superior (one byte)](../Formats/ItemInfo.md); 0xC → record +0x1C. Weapon records place superior (one byte) at record +0x1C; spec-relative offsets cannot be used as record offsets.
- `ukn2`: [Weapon.padding](../Formats/ItemInfo.md); 0xE → record +0x1E. Weapon records place padding at record +0x1E; spec-relative offsets cannot be used as record offsets.
- `dps`: [Weapon.damagePerSecond](../Formats/ItemInfo.md); 0x14 → record +0x24. Going by the values, damage per second in hundredths: damage × 6000 / delay, rounded to nearest; ties round to even.
- `skill`: [Weapon.skill (16 bits)](../Formats/ItemInfo.md); 0x16 → record +0x26. Weapon records place skill (16 bits) at record +0x26; spec-relative offsets cannot be used as record offsets.
- `ukn12`: [Weapon.skill high byte](../Formats/ItemInfo.md); 0x17 → record +0x27. Weapon records place skill high byte at record +0x27; spec-relative offsets cannot be used as record offsets.
- `ukn7`: [Weapon.motion and padding](../Formats/ItemInfo.md); 0x18 → record +0x28. Weapon records place motion and padding at record +0x28; spec-relative offsets cannot be used as record offsets.
- `ukn9`: [Weapon.padding](../Formats/ItemInfo.md); 0x1A → record +0x2A. Weapon records place padding at record +0x2A; spec-relative offsets cannot be used as record offsets.
- `reuse_time`: [Weapon.reuseInterval (32 bits)](../Formats/ItemInfo.md); 0x20 → record +0x30. Reuse interval needs 32 bits: values reach 604800 seconds, exceeding 65535.
- `ukn20`: [Weapon.reuseInterval high half](../Formats/ItemInfo.md); 0x22 → record +0x32. Weapon records place reuseInterval high half at record +0x32; spec-relative offsets cannot be used as record offsets.
- `related_item_id`: [Weapon.firstVersionId](../Formats/ItemInfo.md); 0x24 → record +0x34. Going by the values, item number of the first version of the same item; 0 = no link.
- `ilvl`: [Weapon.itemLevel and descriptionMode (one byte each)](../Formats/ItemInfo.md); 0x26 → record +0x36. Weapon records place itemLevel and descriptionMode (one byte each) at record +0x36; spec-relative offsets cannot be used as record offsets.
- `ukn22`: [Weapon.itemMode and targetRange](../Formats/ItemInfo.md); 0x28 → record +0x38. Weapon records place itemMode and targetRange at record +0x38; spec-relative offsets cannot be used as record offsets.
- `ukn23`: [Weapon.targetMode and actionType](../Formats/ItemInfo.md); 0x2A → record +0x3A. Weapon records place targetMode and actionType at record +0x3A; spec-relative offsets cannot be used as record offsets.

### ItemSlipSpec

- `ukn`: [Grid.castTime, firstVersionId and placement[64]](../Formats/ItemInfo.md); 0x0 → record +0x10. The 70-byte legacy span is cast time, first version number, two zero padding bytes and 64 placement bytes; expanded records use 68 bytes.

### ItemInstinctSpec

- `ukn`: [Instinct.Named equipment, cost, charge and reuse fields](../Formats/ItemInfo.md); 0x0 → record +0x10. Instinct records place Named equipment, cost, charge and reuse fields at record +0x10; spec-relative offsets cannot be used as record offsets.

### ItemCurrencySpec

- `ukn`: [Currency.firstVersionId](../Formats/ItemInfo.md); 0x0 → record +0x10. Currency records place firstVersionId at record +0x10; spec-relative offsets cannot be used as record offsets.

### ItemEntry

- `header`: [Kind-specific fixed header](../Formats/ItemInfo.md); 0x0 → 0x00. A common ItemHeader alone does not describe every item-menu record.
- `spec`: [Kind-specific fields and packed row](../Formats/ItemInfo.md); unspecified → variable. Record kinds use different fixed-header lengths; select the kind before locating text.
- `image_data`: [Icon bytes and zero-fill (+0x284 through +stride−2)](../Formats/ItemInfo.md); unspecified → record +0x284. 2427 bytes fits only the 0xC00 record tail; 0x1400 records have 4475 bytes before the final marker.

### MBRecord

- `idx`: [SpeciesLegacyHeader.flags](../Formats/ItemInfo.md); 0x4 → 0x04 (32 bits in Species). This field is flags, not an index; displayName starts at +6 only in SpeciesLegacy.
- `para1`: [kind, levelIndex, sortKey, copiedWords](../Formats/ItemInfo.md); 0x26 → 0x26–0x2F in SpeciesLegacy. These five words have separate meanings, not one parameter array.
- `para2`: [abilities[16]](../Formats/ItemInfo.md); 0x30 → 0x30 in SpeciesLegacy; 0x34 in Species. Each entry is a four-byte ability record, not 64 signed byte parameters.
- `raw`: [Packed row and fill](../Formats/ItemInfo.md); 0x70 → 0x70 in SpeciesLegacy; 0x74 in Species. This span starts with the packed text row; it is not a separate data block.

### RecordString

- `one`: [TextPayload.kind plus reserved](../Formats/DMsg.md); 0x0 → 0x00. Marker is 16-bit 1 followed by zero padding, not a signed 32-bit field.

### Record

- `cellCount`: [RowHeader.fieldCount and reserved](../Formats/DMsg.md); 0x0 → 0x00. Count is 16 bits; next 16 bits are zero padding. Stored counts are 1–11.

### RoeQuestEntry

- `raw`: [Packed row and fill](../Formats/ItemInfo.md); 0x20 → 0x20 expanded; 0x1C legacy. Objective text begins here; 3039 bytes without field definitions do not describe its fields or either record stride.

### RoeCategoryEntry

- `count_of_children`: [ResourceMenu.entryCount and padding](../Formats/ItemInfo.md); 0x4 → 0x04. All four files store a 16-bit count (0–27), then two zero bytes; not a 32-bit count.
- `child_id`: [First MenuEntry.selectionKey and rowWord](../Formats/ItemInfo.md); 0x8 → 0x08. Child key is 16 bits; next 16-bit rowWord is zero. There are 28 twenty-byte entry slots, not one child.
- `quest_flag`: [First MenuEntry.conditions[0]](../Formats/ItemInfo.md); 0xC → 0x0C. Condition operation is the high byte; operations 0, 1, 4, 6, 7 occur. Only operation 1 tests a quest flag.

### StatusEntry

- `flg`: [canCancel and expiryMarker](../Formats/StatusInfo.md); 0x2 → 0x02, 0x03. Two independent bytes: cancellation is 0/1; expiry marker is 0/1/255.

### XiStringHeader

- `magicHeader`: [signature](../Formats/XiString.md); 0x0 → 0x00, 10 bytes. All 91 headers store XISTRING followed by two NUL bytes, not an eight-byte signature field.
- `version`: [signature tail and majorVersion](../Formats/XiString.md); 0x8 → 0x08 and 0x0A. Major version is signed 16-bit 2 at +0x0A; +8 contains two zero signature bytes.
- `zero`: [minorVersion, characterCode and padding](../Formats/XiString.md); 0xC → 0x0C–0x1F. These are separate fields, all zero in the 91 headers.
- `id`: [dateStamp](../Formats/XiString.md); 0x34 → 0x34. Eight distinct date stamps, 302181700–307021408; slot-date lookup compares this stamp, not an entry ID.

### XiStringIndex

- `flag1`: [parameterCount](../Formats/XiString.md); 0x6 → 0x06. Signed count of integer template arguments: 0–4, not a flag.

### ImageType

- `IT_BITMAP`: [Raw bitmap variants 0/1/3](../Formats/Chunk_20.md); 0x0. Library image-kind number is not the stored texture flags byte; stored compressed markers identify DXT1 (374) and DXT3 (98,420).
- `IT_DXT1`: [DXT1 marker 1TXD](../Formats/Chunk_20.md); 0x1. Library image-kind number is not the stored texture flags byte; stored compressed markers identify DXT1 (374) and DXT3 (98,420).
- `IT_DXT3`: [DXT3 marker 3TXD](../Formats/Chunk_20.md); 0x3. Library image-kind number is not the stored texture flags byte; stored compressed markers identify DXT1 (374) and DXT3 (98,420).

### RecordFormat

- `ItemJapanese (1)`: [Japanese name (field 0)](../Formats/ItemInfo.md); 0x1. 1 is a library role selector; stored descriptors use 0 for text and 1 for integer, not this role number.
- `logFlag (2)`: [English grammar kind (field 1)](../Formats/ItemInfo.md); 0x2. 2 is a library role selector; stored descriptors use 0 for text and 1 for integer, not this role number.
- `singular (3)`: [English singular name (field 2)](../Formats/ItemInfo.md); 0x3. 3 is a library role selector; stored descriptors use 0 for text and 1 for integer, not this role number.
- `plural (4)`: [English plural name (field 3)](../Formats/ItemInfo.md); 0x4. 4 is a library role selector; stored descriptors use 0 for text and 1 for integer, not this role number.
- `description (5)`: [English description (field 4)](../Formats/ItemInfo.md); 0x5. 5 is a library role selector; stored descriptors use 0 for text and 1 for integer, not this role number.
- `questName (6)`: [Objective name (field 0)](../Formats/ItemInfo.md); 0x6. 6 is a library role selector; stored descriptors use 0 for text and 1 for integer, not this role number.
- `description (8)`: [Objective additional description](../Formats/ItemInfo.md); 0x8. 8 is a library role selector; stored descriptors use 0 for text and 1 for integer, not this role number.

## Not found in the files

A missing meaning does not imply missing bytes. Unused values below refer to the named field, not every unrelated number in a DAT.

### ItemJobApplicability

- `mon`: Bit 23 never occurs in the weapon or armor job masks; no Monstrosity applicability meaning follows from the files.

### ItemRaceApplicability

- `None`: Bit 0 never occurs in race masks; zero mask and a set bit named None are different values.

### ItemPuppetSlot

- `attachment`: Bit 2 is never set in any Puppet or PuppetLegacy record; an attachment applicability flag is absent.

### StringEntry

- `str`: std::string is an in-memory library object. Files store NUL-terminated text bytes addressed by XiStringEntry.

### Mode

- `Block`: Library choice 0; no stored Mode enum. DMsg uses indexSize == 0 for fixed rows and indexSize != 0 for indexed rows; all stored format selectors are 3.
- `Variable`: Library choice 1; no stored Mode enum. DMsg uses indexSize == 0 for fixed rows and indexSize != 0 for indexed rows; all stored format selectors are 3.

### ImageType

- `IT_DXT2`: No stored DXT2 image among 104,493 texture chunks; the corresponding marker occurs zero times.
- `IT_DXT4`: No stored DXT4 image among 104,493 texture chunks; the corresponding marker occurs zero times.
- `IT_DXT5`: No stored DXT5 image among 104,493 texture chunks; the corresponding marker occurs zero times.

### SkillType

- `None`: Skill 0 occurs in 1512 weapon records, including pet food; None is not a named skill in these pages.
- `Weapon12`: Value 13: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Weapon11`: Value 14: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Weapon10`: Value 15: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Weapon9`: Value 16: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Weapon8`: Value 17: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Weapon7`: Value 18: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Weapon6`: Value 19: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Weapon5`: Value 20: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Weapon4`: Value 21: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Magic2`: Value 46: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Magic1`: Value 47: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Woodworking`: Value 49: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Smithing`: Value 50: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Goldsmithing`: Value 51: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Clothcraft`: Value 52: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Leatherworking`: Value 53: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Bonecraft`: Value 54: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Alchemy`: Value 55: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Cooking`: Value 56: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Synergy`: Value 57: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Synthesis6`: Value 58: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Synthesis5`: Value 59: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Synthesis4`: Value 60: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Synthesis3`: Value 61: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Synthesis2`: Value 62: zero occurrences in all four weapon files; no stored weapon-skill counterpart.
- `Synthesis1`: Value 63: zero occurrences in all four weapon files; no stored weapon-skill counterpart.

### ItemSpecType

- `NORMAL`: Library subtype selector 0, not a stored discriminator. Record layout comes from the selected file/range; item kind uses different values.
- `USABLE`: Library subtype selector 1, not a stored discriminator. Record layout comes from the selected file/range; item kind uses different values.
- `WEAPON`: Library subtype selector 2, not a stored discriminator. Record layout comes from the selected file/range; item kind uses different values.
- `ARMOUR`: Library subtype selector 3, not a stored discriminator. Record layout comes from the selected file/range; item kind uses different values.
- `PUPPET`: Library subtype selector 4, not a stored discriminator. Record layout comes from the selected file/range; item kind uses different values.
- `SLIP`: Library subtype selector 5, not a stored discriminator. Record layout comes from the selected file/range; item kind uses different values.
- `CURRENCY`: Library subtype selector 6, not a stored discriminator. Record layout comes from the selected file/range; item kind uses different values.
- `INSTINCT`: Library subtype selector 7, not a stored discriminator. Record layout comes from the selected file/range; item kind uses different values.

### RecordFormat

- `Unknown (0)`: Library role selector 0; no stored Unknown/empty type. Descriptors store 0 for text or 1 for integer.
- `empty (7)`: Library role selector 7; no stored Unknown/empty type. Descriptors store 0 for text or 1 for integer.
