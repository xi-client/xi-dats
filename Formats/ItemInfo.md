# `ItemInfo`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `11` files, ids `73..55671` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 11 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

Migrated from the 2026-05 working notes; to be re-verified against the client.

### Purpose

Item information tables - one DAT per item category (Armor, Weapons,
GeneralItems, UsableItems, PuppetItems, Currency, Slips, Instincts,
Monipulators, Vouchers/Slips). Each entry holds id, flags, type-specific
attributes, optional name/description strings, and the icon image.

### Storage slips

Measured on the September 2026 install. File ID 55667 (`ROM/217/21.DAT`) holds 1,024 records of `0x1400` bytes for item IDs `0x7000..0x73FF`; each byte decodes by rotating it right by 5 bits. Storage Slip 01 to 33 are item IDs 29312 to 29344, with item kind 27 in the 16-bit word at decoded record offset `+0x0A`. Their records carry only the common fields, the strings and the icon: no list of the items a slip can hold. Those lists are in the Porter Moogle zone event files; see [ZoneEvents](ZoneEvents.md#storage-slip-table) and [Storage slips](../Tables/StorageSlips.md).

Confidence: partial. Most of this page comes from xi-tinkerer. Only the parts
marked as checked or measured were compared with September 2026 files.

### ROM Index / Path

From xi-tinkerer `crates/dats/src/id_mapping.rs`:

| Descriptor       | EN id | JP id |
|------------------|-------|-------|
| Armor            | 76    | 7     |
| Armor2           | 55668 | 55548 |
| Currency         | 91    | (n/a) |
| GeneralItems     | 73    | 4     |
| GeneralItems2    | 55671 | 55551 |
| PuppetItems      | 77    | 8     |
| UsableItems      | 74    | 5     |
| Weapons          | 75    | 6     |
| VouchersAndSlips | 55667 | (n/a) |
| Monipulator      | 55669 | (n/a) |
| Instincts        | 55670 | (n/a) |

### Item Category by ID range

From `ItemCategory::from_id` in xi-tinkerer `formats/item_info.rs`:

| ID range          | Category    |
|-------------------|-------------|
| `0xFFFF`          | Currency    |
| `0x0000..0x0FFF`  | Item        |
| `0x1000..0x1FFF`  | UsableItem  |
| `0x2000..0x21FF`  | PuppetItem  |
| `0x2200..0x27FF`  | Item        |
| `0x2800..0x3FFF`  | Armor       |
| `0x4000..0x59FF`  | Weapon      |
| `0x5A00..0x6FFF`  | Armor       |
| `0x7000..0x73FF`  | Slip        |
| `0x7400..0x77FF`  | Instinct    |
| `0x7800..0xF1FF`  | Monipulator |

### Binary Layout

Each record is `0x1400` bytes. This was checked on all 11 files in the September
2026 install. In every file except Currency (ID 91), the decoded item IDs go up
by one from record to record. Currency has one item, followed by unused records.
An older size, `0xC00`, does not fit these files.
[FFXIDat](https://github.com/XiyanFlowC/FFXIDat/blob/master/docs/FILE_FORMATS.md)
also says that `0xC00` was used before the 2026-09 update. The block is encoded with `rotate_all` and `get_nibble`
reversal before parsing.

Per-entry top-level fields (always present):

| Field          | Type         | Notes                                      |
|----------------|--------------|--------------------------------------------|
| id             | u32          | Item id.                                   |
| flags          | ItemFlag     | Bitfield (xi-tinkerer `crates/dats/src/flags.rs`).    |
| stack_size     | u16          | Max stack.                                 |
| item_type      | ItemType     | Enum value.                                |
| resource_id    | u16          | Internal resource lookup.                  |
| valid_targets  | ValidTargets | Bitfield (Self/Player/Party/...).          |

Then a category-specific sub-struct (one of `EquipmentData`, `WeaponData`,
`PuppetItemData`, `InstinctData`, `FurnishingData`, `UsableItemData`,
`CurrencyData`, `SlipData`, `MonipulatorData`).

The strings block (`ItemStrings`) is optional and depends on language:

- English: `name`, `article_type`, `singular_name`, `plural_name`, `description`
- Japanese: `name`, `description`
- Name-only: `name`

After the data block comes a u32 icon length at record offset `0x280`, then the
icon image data (BMP/DXT). In file IDs 77 and 55670, the length fits inside the
record in every record. The base64 text that xi-tinkerer uses is its own export
format; it is not in the DAT.

### Parsing Notes

- The block is XOR/rotation obfuscated; `decode_data_block` (general) and
  per-format helpers in xi-tinkerer `formats/item_info.rs` reverse this.
- Category sub-structs are deserialized based on `item_type` and id range.
- `EnglishArticle` enum and other enums are in xi-tinkerer `crates/dats/src/enums.rs`.

### Gaps / Unknowns

- Several sub-struct fields are still unknown bytes preserved as base64.
- French and German encodings are not yet supported.
- Round-trip is byte-exact only when all unknown fields round-trip exactly,
  which xi-tinkerer ensures by storing them verbatim in YAML.

### Sources

[xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This page takes its ID table, item
categories and ID ranges, record and field names, and text field lists from it:

- [`crates/dats/src/formats/item_info.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/item_info.rs)
- [`crates/dats/src/id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs)
- [`crates/dats/src/enums.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/enums.rs)
- [`crates/dats/src/flags.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/flags.rs)

## Layout

```cpp
// Not documented yet.
```

## Fields

_Not documented yet._

## Census

<!-- xidats:generated:begin census -->
_No census yet: it is generated from every file of this page once the Layout section declares a struct._
<!-- xidats:generated:end census -->

## Reading / Unpacking

_Not documented yet._

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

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

_This data is current as of the September 2026 retail client (image 471011C8)._
