# `Chunk_00`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `82518` files, ids `0..109480` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 82518 / seen-unexplained 0` |
| **Readers** | none documented yet |
| **Occurrence** | occurs in every Resource file (`82518` of `82518`); meaning not yet confirmed |
<!-- xidats:generated:end info -->

## Description

Every resource-container file has at least one type-`0x00` chunk. ffximain's zone notes say the chunk walk ends at the closing chunk of the root scope, without naming its type; ffximain's type registry names type `0x00` `Terminate`, and the menu files end in a 16-byte `end\0` chunk of this type (see [MenuTable](MenuTable.md#end)). So a type-`0x00` chunk probably closes the scope opened by the matching [type-`0x01`](Chunk_01.md) chunk; this is an inference and has not been checked against the parser. See [ResourceContainer](../Basics/ResourceContainer.md#description) for the walk.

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

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/world.md` (the chunk walk and its closing chunk).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 1 | `ROM/0/1.DAT` | 3753968 | unknown |
| 2 | `ROM/0/2.DAT` | 339696 | unknown |
| 3 | `ROM/0/3.DAT` | 48 | unknown |
| 13 | `ROM/0/13.DAT` | 16464 | unknown |
| 14 | `ROM/0/14.DAT` | 10880 | unknown |
| 15 | `ROM/0/15.DAT` | 10880 | unknown |
| 16 | `ROM/0/16.DAT` | 10880 | unknown |
| 17 | `ROM/0/17.DAT` | 10880 | unknown |
| 18 | `ROM/0/18.DAT` | 10880 | unknown |
| 19 | `ROM/0/19.DAT` | 10880 | unknown |
| 20 | `ROM/0/20.DAT` | 10880 | unknown |
| 21 | `ROM/0/21.DAT` | 10880 | unknown |
| 23 | `ROM/0/23.DAT` | 73872 | unknown |
| 24 | `ROM/0/24.DAT` | 3392 | unknown |
| 25 | `ROM/0/25.DAT` | 3808 | unknown |
| 26 | `ROM/0/26.DAT` | 4448 | unknown |
| 27 | `ROM/0/27.DAT` | 4960 | unknown |
| 78 | `ROM/118/111.DAT` | 4060608 | unknown |
| 79 | `ROM/118/112.DAT` | 416016 | unknown |
| 80 | `ROM/118/113.DAT` | 472272 | unknown |
| 81 | `ROM/118/114.DAT` | 403344 | unknown |
| 82 | `ROM/118/115.DAT` | 481392 | unknown |
| 83 | `ROM/118/116.DAT` | 98384 | unknown |
| 92 | `ROM/216/123.DAT` | 94160 | unknown |
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 359 | `ROM/1/48.DAT` | 829456 | unknown |
| 360 | `ROM/1/49.DAT` | 739072 | unknown |
| 361 | `ROM/1/50.DAT` | 933280 | unknown |
| 362 | `ROM/1/51.DAT` | 1402336 | unknown |
| 363 | `ROM/1/52.DAT` | 730304 | unknown |
| 364 | `ROM/1/53.DAT` | 1390288 | unknown |
| 365 | `ROM/1/54.DAT` | 1384576 | unknown |
| 366 | `ROM/1/55.DAT` | 1375664 | unknown |
| 367 | `ROM/1/56.DAT` | 908432 | unknown |
| 368 | `ROM/1/57.DAT` | 1140640 | unknown |
| 369 | `ROM/1/58.DAT` | 1097312 | unknown |
| 370 | `ROM/1/59.DAT` | 994416 | unknown |
| 371 | `ROM/1/60.DAT` | 883072 | unknown |
| 372 | `ROM/0/40.DAT` | 1299696 | unknown |
| 373 | `ROM/0/40.DAT` | 1299696 | unknown |
| 374 | `ROM/1/61.DAT` | 1561040 | unknown |
| 375 | `ROM/1/62.DAT` | 1417504 | unknown |
| 376 | `ROM/1/63.DAT` | 1347328 | unknown |
| 377 | `ROM/1/64.DAT` | 1398800 | unknown |
| 378 | `ROM/1/65.DAT` | 1319632 | unknown |
| 379 | `ROM/1/66.DAT` | 1298640 | unknown |
| 380 | `ROM/1/67.DAT` | 1313712 | unknown |

82468 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
