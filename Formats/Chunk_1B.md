# `Chunk_1B`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `4` files, ids `5212..32927` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 4 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

Type `0x1B` is a texture chunk with the same handler and payload layout as type `0x20`; see [Chunk_20](Chunk_20.md) for the fields and the decode. In the resource creator's type switch (`0x10071270`), codes `0x1B` and `0x20` build the same texture node, whose registration slot is `0x1001D800` for both. The type-`0x20` case also writes `0x1B` into the node's in-memory type word (keeping bit 7), so a loaded type-`0x20` node carries the type-`0x1B` code.

The catalogue has only four files with a type-`0x1B` chunk. They have not been read against the Chunk_20 layout yet, so no struct or census is declared on this page.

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

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/textures.md` (type `0x1B` shares the type-`0x20` handler).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 5212 | `ROM/17/18.DAT` | 67856 | unknown |
| 5213 | `ROM/17/19.DAT` | 66688 | unknown |
| 5215 | `ROM/17/21.DAT` | 2176 | unknown |
| 32927 | `ROM/0/97.DAT` | 27904 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
