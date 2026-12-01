# `EventStrings`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | catalogue format not yet identified |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

Migrated from older notes; the layout was checked, but instruction meanings were not.

### Purpose

Event scripts for one zone. Each block has one actor reference, its events, a
table of reference values, and bytecode. The client's event interpreter
(`0x100BC280`) runs the bytecode. These are the same files as on the
[ZoneEvents](ZoneEvents.md) page, which has more detail about each field.

Confidence: partial. The layout below was checked against the September 2026
client (image 471011C8) and all 22,087 blocks in its 299 zone event files. What
the individual instructions mean was not checked for this page.

### ROM Index / Path

`0x100AEB80` picks the file ID from the zone number. The zone ranges are from
[xi-tinkerer](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs):

| Zone range | File ID                    |
|------------|----------------------------|
| 0..255     | `5820 + zone_id`           |
| 256..511   | `84991 + (zone_id - 256)`  |

For absolute retail paths see atom0s's [XiEvents](https://github.com/atom0s/XiEvents), `Event DAT Files.md` (e.g. zone 50
Whitegate -> `ROM4/0/55.DAT`).

### Binary Layout

#### File header

`0x100AEEA0` reads the block count, then uses the size table to move from one
block to the next.

| Offset | Type         | Field                                |
|--------|--------------|--------------------------------------|
| 0      | `uint32_t`   | `blockCount`                         |
| 4      | `uint32_t[]` | `blockSizeBytes`: one size per block |

The blocks come right after the size table, in the same order. Every size is a
multiple of four, and in all 299 files the header and blocks fill the file.

#### Block

`E` is `eventCount`, and `D` is `referenceCount`.

| Offset           | Type          | Field             | Evidence |
|------------------|---------------|-------------------|----------|
| `0`              | `uint32_t`    | `actorReference`  | `0x100AEEA0` passes it to `0x100AF180`. |
| `4`              | `uint32_t`    | `eventCount`      | `0x100BD130` uses all 32 bits. `0x100BD1A0` uses the low 16 bits. The upper 16 bits are always 0. |
| `8`              | `uint16_t[E]` | `eventOffsets`    | `0x100BD1A0` stores a pointer to this array. |
| `8 + 2*E`        | `uint16_t[E]` | `eventIds`        | `0x100BD130` compares each ID with the current event ID and with `0xFFFE`. |
| `8 + 4*E`        | 4 bytes       | `referenceCount`  | `0x100BD1A0` reads the first 16 bits, then moves forward 4 bytes. See below. |
| `12 + 4*E`       | `uint32_t[D]` | `referenceValues` | `0x100BD1A0` stores a pointer to this table. |
| `12 + 4*E + 4*D` | `uint32_t`    | `bytecodeSize`    | `0x100BD1A0` moves past it to reach the bytecode. |
| `16 + 4*E + 4*D` | `uint8_t[]`   | `bytecode`        | Holds `bytecodeSize` bytes, then any padding. |

- **`referenceCount`:** the upper 16 bits are 0 in every block. Both a 16-bit
  count followed by an unused word and a single 32-bit count fit the data. The
  client does not show which one was intended.
- **Padding:** `(4 - bytecodeSize % 4) % 4` bytes of `0xFF` follow the bytecode,
  so there is no padding when the size is already a multiple of four. This
  matches every block.
- **`eventOffsets`:** these are byte offsets from the start of `bytecode`. In
  every block, the first one is 0, none is smaller than the one before it, and
  none is past `bytecodeSize`. XiEvents and xi-tinkerer treat the next offset
  (or `bytecodeSize` for the last event) as the end of an event's bytecode.
- **Reference values:** when a script operand has bit 15 set, `0x100AF4C0` uses
  the low 15 bits as the index into `referenceValues`.
- **`actorReference`:** `0x100AF180` handles some of the values from `0x7FFFFFC0`
  to `0x7FFFFFF5` specially. 346 blocks have a reference in this range. The
  client returns other values unchanged as the actor number. XiEvents says
  `0x7FFFFFFF` means player or zone events. No September block uses it, and
  `0x100AF180` does not treat it specially, so that meaning was not confirmed.

### Gaps / Unknowns

- The intended width of `referenceCount`.
- What the individual instructions do. This page does not describe them.

### Sources

Earlier versions of this page took their layout from these projects. The layout
above was then checked against the September 2026 client and files. Where this
page names one of these projects, it is the source of that detail.

- [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0): [`events.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/events.rs), [`id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs) and the test file `crates/dats/resources/test/events_whitegate.DAT`
- [XiEvents](https://github.com/atom0s/XiEvents) by atom0s (AGPL-3.0): `Event DAT Structures.md`, `Event DAT Files.md` and `Event VM Functions.md`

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
