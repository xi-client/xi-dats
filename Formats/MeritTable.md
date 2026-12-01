# `MeritTable`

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

Merit point definitions. Lists every available merit grouped by category, with
max-merit caps, applicable jobs, and an index into the merit name `DmsgTable`.

Confidence: this page comes from xi-tinkerer, which round-trip tests its parser.
Only the parts marked as checked were compared with a September 2026 file.

### ROM Index / Path

From xi-tinkerer `crates/dats/src/id_mapping.rs`:

| Descriptor          | EN id |
|---------------------|-------|
| MeritTable          | 88    |
| MeritCategoryTable  | 89    |

Names/descriptions for individual merits live in the `DmsgTable` registered as
`Merits` (`55686` / `55566`).

### Binary Layout

#### File header

There is no file header: the 12-byte entries start at offset 0 and fill the file.
This was checked on the September 2026 file for ID 88 (`ROM/147/118.DAT`). It is
36,864 bytes, so it holds 3,072 entries, and the first 16-bit word of each entry
is its index, from 0 to 3,071.

#### Per-entry (12 bytes per `MeritCategoryEntry`)

| Offset | Size | Type    | Field            | Description                                                                |
|--------|------|---------|------------------|----------------------------------------------------------------------------|
| 0x00   | 2    | u16     | expected_full_idx| Sequential index of this entry across the whole table.                     |
| 0x02   | 1    | u8      | category         | `MeritCategory` enum (see `merit_category_table.rs`). 0 = "None".          |
| 0x03   | 1    | u8      | entry_idx        | Per-category running index. Resets per category.                           |
| 0x04   | 1    | u8      | max_merits       | Cap on merits investable (0 = sentinel/disabled).                          |
| 0x05   | 3    | u8[3]   | unknown          | Three preserved bytes; meaning unknown.                                    |
| 0x08   | 4    | u32     | jobs             | `JobFlag` bitfield (which jobs may use this merit).                        |

#### MeritCategory enum (highlights)

| ID  | Category               |
|-----|------------------------|
| 0   | None                   |
| 1   | HpMp                   |
| 2   | Attributes             |
| 3   | CombatSkills           |
| 4   | MagicSkills            |
| 5   | Others                 |
| 6   | WarriorGroup1          |
| 7   | MonkGroup1             |
| 8   | WhiteMageGroup1        |
| 9   | BlackMageGroup1        |
| 10  | RedMageGroup1          |
| ... | (jobs 1)               |
| 26  | WeaponSkills           |
| 27  | GeomancerGroup1        |
| 28  | RuneFencerGroup1       |
| 32+ | ...Group2 categories   |

(Full list in xi-tinkerer `formats/merit_category_table.rs`.)

#### Name lookup

Each entry's display name lives in the merits `DmsgTable` at:
```
list_index = (category * 64) + (entry_idx * 2)       # name
list_index = (category * 64) + (entry_idx * 2) + 1   # description
```

### Parsing Notes

- xi-tinkerer enforces `expected_full_idx` matches the running counter.
- Category-0 sentinel entries with `entry_idx != expected_entry_idx` are
  preserved as `UnexpectedEntryIdx { entry_idx, unexpected_idx }` to allow
  byte-exact round-trip (SE shipped some inconsistent entries).

### Gaps / Unknowns

- The 3 `unknown` bytes per record. These are preserved verbatim.
- Why category 0 sentinels sometimes have unexpected indices is unknown.

### Sources

[xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This page takes its ID table, entry
layout and field names, category list and name lookup from it:

- [`crates/dats/src/formats/merit_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/merit_table.rs)
- [`crates/dats/src/formats/merit_category_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/merit_category_table.rs)
- [`crates/dats/src/id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs)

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
