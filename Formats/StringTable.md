# `StringTable`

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

Old-style legacy string table. Fixed 64-byte entries. Used by some early DATs
not yet migrated to `XISTRING`/`d_msg`.

Confidence: read-only; xi-tinkerer parses but does not re-encode.

### ROM Index / Path

Format used by various DATs - matched at parse time by structural check
(file size multiple of 0x40, byte 0x40 is `0xFF`). xi-tinkerer registers this
under specific descriptors in `id_mapping.rs` if needed.

### Binary Layout

#### Per-entry (size 0x40 = 64 bytes)

| Offset | Size | Type     | Field   | Description                                   |
|--------|------|----------|---------|-----------------------------------------------|
| 0x00   | 4    | u32      | id      | String id.                                    |
| 0x04   | 59   | char[59] | string  | Simple-encoded string, zero-padded.           |
| 0x3F   | 1    | u8       | trailer | Always `0xFF` - sentinel ending each record.  |

The total entry count is `file_size / 0x40`.

### Parsing Notes

- Magic check: byte at offset `0x40` (i.e. byte 1 of entry index 1) must be
  `0xFF`. Used as cheap format detection.
- Strings decoded with `Decoder::decode_simple`.
- xi-tinkerer's `write` is `Err("Not yet implemented")`; this format is
  read-only currently.

### Gaps / Unknowns

- Encoding of writing back to disk has not been implemented.

### Sources

[xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This page takes its entry layout and
format check from it:

- [`crates/dats/src/formats/string_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/string_table.rs)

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
