# `StatusInfo`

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

Status effect (debuff/buff) descriptions and icon images. One file holds the
table for every status effect in the game.

Confidence: this page comes from xi-tinkerer, which round-trip tests its parser.
Only the parts marked as checked were compared with a September 2026 file.

### ROM Index / Path

`StatusInfo` -> `StatusInfoTable(87)` (English DAT id 87) per
[`xi-tinkerer: crates/dats/src/id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs).

### Binary Layout

The file is a flat array of fixed-size entries: `file_size % 0x1800 == 0`.
This was checked on the September 2026 file for ID 87 (`ROM/119/57.DAT`). It
holds 640 entries, and the last byte of each entry is `0xFF`.

#### Entry (size 0x1800 bytes = 6144)

| Offset | Size  | Type | Field         | Description                                                                  |
|--------|-------|------|---------------|------------------------------------------------------------------------------|
| 0x000  | 0x280 | u8[] | data_block    | Encoded data block (passed through `decode_data_block` before parsing).      |
| 0x280  | 4     | u32  | icon_size     | Length of `icon_bytes` in bytes.                                             |
| 0x284  | N     | u8[] | icon_bytes    | DXT/BMP-compatible icon image data.                                          |
| ...    | pad   | u8   | 0x00 padding  | Pads to (entry_size - 1).                                                    |
| 0x17FF | 1     | u8   | terminator    | Always `0xFF`.                                                               |

#### Decoded data_block (after `decode_data_block`)

| Offset | Size | Type   | Field        | Description                                                |
|--------|------|--------|--------------|------------------------------------------------------------|
| 0x000  | 2    | u16    | id           | Status effect id.                                          |
| 0x002  | 2    | u16    | flag         | Flag bitfield.                                             |
| 0x004  | 4    | u32    | const = 1    | Magic constant.                                            |
| 0x008  | 4    | u32    | const = 12   | Magic constant.                                            |
| 0x00C  | 4    | u32    | const = 0    | Magic constant.                                            |
| 0x010  | 4    | u32    | const = 1    | Magic constant.                                            |
| 0x014  | 24   | u8[24] | zero padding | Reserved zeros.                                            |
| 0x02C  | var  | str    | description  | Null-terminated, simple-encoded string.                    |

Total decoded payload is at most 0x280 bytes; remaining bytes after the string
are zero.

### Parsing Notes

- The decoded data block is the raw 0x280 bytes after xi-tinkerer's
  `decode_data_block` (in `crates/dats/src/utils.rs`).
- Encoding uses `Decoder::decode_simple` for the description string (same simple
  text decoder used for entity names).
- After the icon, padding fills all remaining bytes up to `0x17FF`, which must
  be `0xFF`.

### Gaps / Unknowns

- The four magic constants (`1, 12, 0, 1`) are required by the format but their
  semantic meaning is unknown. They are simply enforced by both reader and
  writer to ensure round-trip integrity.
- The 24-byte zero padding after the magics: purpose undocumented.

### Sources

[xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This page takes its entry layout and
field values from it:

- [`crates/dats/src/formats/status_info.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/status_info.rs)
- [`crates/dats/src/utils.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/utils.rs)
- [`crates/dats/resources/test/status_infos.DAT`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/resources/test/status_infos.DAT)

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
