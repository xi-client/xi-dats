# `MenuTable`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | catalogue format not yet identified |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

Migrated from the 2026-05 working notes; to be re-verified against the client.

### Purpose

"Menu" data tables: spells/abilities/quests/missions/key-items/etc. The format
is sectioned (each section has a 4-char code and a packed type/length word) and
holds either bulk binary blocks or structured per-entry records.

Confidence: partial (xi-tinkerer parses it, but several
section codes are stored as opaque base64 byte arrays).

### ROM Index / Path

From xi-tinkerer `crates/dats/src/id_mapping.rs`:

| Descriptor                | EN id |
|---------------------------|-------|
| DataMenu                  | 81    |
| QuestsMissionsKeyItems    | 82    |
| StatusInfo (uses StatusInfoTable, not MenuTable) | (87) |

### Binary Layout

The file is a sequence of `Section` entries until `Section::End` is hit.

#### Section header (8 bytes)

| Offset | Size | Type    | Field         | Description                                      |
|--------|------|---------|---------------|--------------------------------------------------|
| 0x00   | 4    | char[4] | section_code  | 4-char ASCII section identifier.                 |
| 0x04   | 4    | u32     | size_info     | Packed: `section_size = ((size_info & 0xFFFFFF80) >> 3) - 16`, `kind = size_info & 0x7F`. |

After the header, `section_size` payload bytes follow.

#### Known section codes

| Code   | Variant in xi-tinkerer            | Decoded as                                |
|--------|-----------------------------------|-------------------------------------------|
| `Mnc2` | `Section::Mnc2(Vec<u8>)`          | Opaque (base64).                          |
| `Mon_` | `Section::Mon_(Vec<u8>)`          | Opaque (base64). Trailing underscore.     |
| `Levc` | `Section::Levc(Vec<u8>)`          | Opaque (base64).                          |
| (text) | `Section::NamesAndDescription{kind,code,menu}` | Decoded names/descriptions.   |
| `Comm` | `Section::Comm(Vec<AbilityInfo>)` | Ability records (commands).               |
| `Mgc_` | `Section::Mgc_(Vec<MagicInfo>)`   | Spell records (magic).                    |
| `End ` (or sentinel) | `Section::End`          | Terminator.                               |

Unknown codes are stored as `Section::Unknown(kind, code, base64_bytes)` so the
file round-trips exactly.

#### `AbilityInfo` / `MagicInfo` records

Per-record fixed size (`SectionInfo::entry_size()`). Fields include:
- `id`, `type` (`AbilityType` / `MagicType`), `element`, `valid_targets`,
  `skill_type`, `area_shape`, `spell_distance`, ...
- See xi-tinkerer `formats/menu_table.rs` for the exact field walk; enums live in
  xi-tinkerer `crates/dats/src/enums.rs` (`AbilityType`, `Element`, `JobEnum`, `MagicType`,
  `SkillType`, `AreaShapeType`, `SpellDistance`).

### Parsing Notes

- Each section's payload is parsed independently; size is implicit per kind.
- `decode_text_block` / `decode_data_block_masked` are used to deobfuscate
  text/data sections respectively.
- Round-trip relies on opaque preservation of unknown sections.

### Gaps / Unknowns

- Semantics of `Mnc2`, `Mon_`, `Levc` payloads.
- Some sub-fields in `AbilityInfo`/`MagicInfo` are still unnamed.
- The `kind` byte (low 7 bits of size_info) is preserved but its full meaning
  is not documented.

### Sources

[xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This page takes its ID table, section
names, size expression and record names from it:

- [`crates/dats/src/formats/menu_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/menu_table.rs)
- [`crates/dats/src/id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs)
- [`crates/dats/src/enums.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/enums.rs)
- [`crates/dats/src/flags.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/flags.rs)

## Layout

```cpp
// Not documented yet.
```

## Fields

_Not documented yet._

## Reading / Unpacking

_Not documented yet._

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
_No files are catalogued under this name yet._
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
