# `Unclassified_444D4200`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `80` files, ids `31104..31262` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 80 / seen-unexplained 0` |
| **Readers** | `0x102859A0`<br>`0x102859F0`<br>`0x10287D60`<br>`0x10287FB0`<br>`0x102886D0`<br>`0x10288950`<br>`0x10288BB0`<br>`0x10288C20`<br>`0x10288DC0`<br>`0x10288E00`<br>`0x10288E60`<br>`0x10288FF0`<br>`0x102894E0`<br>`0x10279AB0`<br>`0x10279BA0`<br>`0x10288680`<br>`0x10288B70`<br>`0x1028A0F0`<br>`0x10292490`<br>`0x10299B30`<br>`0x10299C30`<br>`0x10299D60`<br>`0x10299E40`<br>`0x10299EE0`<br>`0x1029AA80`<br>`0x1029ABD0`<br>`0x1029ADF0`<br>`0x1029AF20` |
<!-- xidats:generated:end info -->

## Description

These are DMB model streams. When the avatar model changes, the client selects a body resource ID and a head resource ID from a race-specific base in the September code at `0x1024D180`. It queues each selected ID as a DMB and the following ID as its DMP pack through `0x10252610`. After both reads complete, `0x102528D0` passes the two buffers to `0x10287FB0`, which resolves the model objects and their resources.

## Layout

| Setting | Bytes |
|---|---:|
| header-size | `188` |

```cpp
struct DmbFilePrefix {
  uint8_t signatureD;
  uint8_t signatureM;
  uint8_t signatureB;
  uint8_t signatureTerminator;
  uint32_t swappedHeaderWord;
  uint32_t modelAllocationPointerSlot;
  uint32_t additionalAllocationPointerSlot;
  // The 172-byte model record begins at file offset 0x10.
  uint32_t unreadModelWord00;
  uint32_t unreadModelWord04;
  uint32_t validateCallbackSlot;
  uint32_t destroyCallbackSlot;
  uint32_t printCallbackSlot;
  uint32_t unreadModelWord14;
  uint32_t updateCallbackSlot;
  uint32_t texturesPointerSlot;
  uint32_t textureFlagsPointerSlot;
  uint32_t numTextures;
  uint32_t numPreallocTextures;
  uint32_t shadersPointerSlot;
  uint32_t shaderFlagsPointerSlot;
  uint32_t numShaders;
  uint32_t numPreallocShaders;
  uint32_t updatersPointerSlot;
  uint32_t updaterFlagsPointerSlot;
  uint32_t numUpdaters;
  uint32_t numPreallocUpdatersPlus16;
  uint32_t shapesPointerSlot;
  uint32_t matricesPointerSlot;
  uint32_t shapeFlagsPointerSlot;
  uint32_t numShapes;
  uint32_t numPreallocShapes;
  uint32_t auxPointerSlot;
  uint32_t auxFlagsPointerSlot;
  uint32_t numAux;
  uint32_t numPreallocAux;
  uint32_t tagsPointerSlot;
  uint32_t tagTypesPointerSlot;
  uint32_t tagIndicesPointerSlot;
  uint32_t numTags;
  uint32_t numPreallocTags;
  uint32_t filesPointerSlot;
  uint32_t fileTypesPointerSlot;
  uint32_t fileIndicesPointerSlot;
  uint32_t numFiles;
  uint32_t numPreallocFiles;
  uint32_t shaderIndicesPointerSlot;
  uint32_t sceneIndicesPointerSlot;
  uint32_t shapeIndicesPointerSlot;
  uint32_t numSceneIndices;
  uint32_t modelFlags;
};
```

## Fields

### signatureD

One ASCII byte. `0x102859F0` compares byte 0 with `D`; census: `68 (0x44)` in all 80 files.

### signatureM

One ASCII byte. `0x102859F0` compares byte 1 with `M`; census: `77 (0x4D)` in all 80 files.

### signatureB

One ASCII byte. `0x102859F0` compares byte 2 with `B`; census: `66 (0x42)` in all 80 files.

### signatureTerminator

One byte. `0x102859F0` requires byte 3 to be NUL; census: always `0` in all 80 files.

### swappedHeaderWord

One 32-bit word at file offset `0x04`. `0x102859F0` byte-swaps it on its alternate byte-order path, but the listed readers do not establish its meaning; semantic meaning is **unverified**. Census: always `0` in all 80 files.

### modelAllocationPointerSlot

One 32-bit runtime pointer slot. `0x10287FB0` replaces the serialized word at `0x08` with the DMB buffer address; census: always `0` on disk in all 80 files.

### additionalAllocationPointerSlot

One 32-bit runtime pointer slot. `0x10287FB0` clears the word at `0x0C`; census: always `0` on disk in all 80 files.

### unreadModelWord00

One 32-bit word at model-record offset `0x00` (file offset `0x10`). The DMB setup reader bodies described below do not read it; its meaning is **unverified**. Census: constant `1835009 (0x1C0001)` in all 80 files.

### unreadModelWord04

One 32-bit word at model-record offset `0x04` (file offset `0x14`). The DMB setup reader bodies described below do not read it; its meaning is **unverified**. Census: always `0` in all 80 files.

### validateCallbackSlot

One 32-bit callback slot. `0x10287FB0` replaces the serialized `0xEFBEDDBA` sentinel with the callback at `0x10277A50`; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### destroyCallbackSlot

One 32-bit callback slot. `0x10287FB0` replaces the serialized `0xEFBEDDBA` sentinel with the callback at `0x10277AB0`; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### printCallbackSlot

One 32-bit callback slot. `0x10287FB0` replaces the serialized `0xEFBEDDBA` sentinel with the callback at `0x10277FF0`; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### unreadModelWord14

One 32-bit word at model-record offset `0x14` (file offset `0x24`). `0x10287FB0` leaves it unchanged, and the DMB setup reader bodies described below do not read it; its meaning is **unverified**. Census: always `0` in all 80 files.

### updateCallbackSlot

One 32-bit callback slot. `0x10287FB0` replaces the serialized `0xEFBEDDBA` sentinel with the callback at `0x10278490`; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### texturesPointerSlot

One 32-bit pointer slot for the runtime texture records. `0x10287FB0` lays out this table and `0x102886D0` resolves its texture and image entries; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### textureFlagsPointerSlot

One 32-bit pointer slot for a per-texture flags table. `0x10287FB0` lays out this table using the texture capacity. None of the DMB setup reader bodies described below reads the slot after allocation, so its later use is **unverified**; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### numTextures

Number of texture records. `0x10287FB0` allocates the table and `0x102886D0` walks this count of records. Census across all 80 files: `2 ×1, 3 ×6, 4 ×3, 5 ×4, 6 ×3, 7 ×16, 8 ×44, 9 ×3`; it equals `numPreallocTextures` in every file.

### numPreallocTextures

32-bit texture-table capacity. `0x10287FB0` uses the larger of this value and `numTextures` when laying out both texture tables. `0x102886D0` walks `numTextures` records, not this capacity. Census across all 80 files: `2 ×1, 3 ×6, 4 ×3, 5 ×4, 6 ×3, 7 ×16, 8 ×44, 9 ×3`; it equals `numTextures` in every file.

### shadersPointerSlot

One 32-bit pointer slot for runtime shader records. `0x10287FB0` lays out the table and `0x10288950` fills and resolves its entries; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### shaderFlagsPointerSlot

One 32-bit pointer slot for a per-shader flags table. `0x10287FB0` lays out this table using the shader capacity. None of the DMB setup reader bodies described below reads the slot after allocation, so its later use is **unverified**; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### numShaders

Number of shader records. `0x10287FB0` allocates for the larger of this count and `numPreallocShaders`; `0x10288950` walks that same maximum and dispatches each record by type. Census across all 80 files: `3 ×5, 4 ×3, 5 ×4, 6 ×1, 7 ×1, 9 ×24, 10 (0xA) ×8, 11 (0xB) ×15, 12 (0xC) ×1, 13 (0xD) ×9, 14 (0xE) ×7, 15 (0xF) ×1, 18 (0x12) ×1`; it equals `numPreallocShaders` in every file.

### numPreallocShaders

32-bit shader-table capacity. `0x10287FB0` and `0x10288950` use the larger of this value and `numShaders` for table allocation and iteration. Census across all 80 files: `3 ×5, 4 ×3, 5 ×4, 6 ×1, 7 ×1, 9 ×24, 10 (0xA) ×8, 11 (0xB) ×15, 12 (0xC) ×1, 13 (0xD) ×9, 14 (0xE) ×7, 15 (0xF) ×1, 18 (0x12) ×1`; it equals `numShaders` in every file.

### updatersPointerSlot

One 32-bit pointer slot for runtime updater records. `0x10287FB0` lays out this table and `0x10288FF0` builds updater objects from it; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### updaterFlagsPointerSlot

One 32-bit pointer slot for updater flags. `0x10287FB0` lays out the flags table and `0x10288FF0` reads flags while building updater objects; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### numUpdaters

Number of updater records. `0x10287FB0` allocates the table and `0x10288FF0` walks the records to create updater objects. Census across all 80 files: `4 ×3, 5 ×4, 6 ×7, 7 ×2, 9 ×29, 10 (0xA) ×15, 11 (0xB) ×9, 12 (0xC) ×9, 13 (0xD) ×2`.

### numPreallocUpdatersPlus16

32-bit updater-table capacity, including 16 extra slots. `0x10287FB0` uses this capacity when laying out updater and flag tables; the serialized values are `numUpdaters + 16`. Census across all 80 files: `20 (0x14) ×3, 21 (0x15) ×4, 22 (0x16) ×7, 23 (0x17) ×2, 25 (0x19) ×29, 26 (0x1A) ×15, 27 (0x1B) ×9, 28 (0x1C) ×9, 29 (0x1D) ×2`.

### shapesPointerSlot

One 32-bit pointer slot for runtime shape records. `0x10287FB0` lays out the table and `0x10288E60` builds its shape data; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### matricesPointerSlot

One 32-bit pointer slot for the matrix table. `0x10287FB0` lays out the table, `0x10288BB0` replaces sentinel entries with pointers to 64-byte matrices, and `0x102894E0` resolves selected packed skeleton references in those entries; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### shapeFlagsPointerSlot

One 32-bit pointer slot for per-shape flags. `0x10287FB0` lays out the flags table and `0x10288E60` uses shape flags while building shapes; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### numShapes

Number of shape records. `0x10287FB0` allocates shape-related tables and `0x10288E60` walks the shape records. Census across all 80 files: `3 ×6, 4 ×3, 5 ×6, 6 ×31, 7 ×16, 8 ×14, 9 ×4`; it equals `numPreallocShapes` in every file.

### numPreallocShapes

32-bit shape-table capacity. `0x10287FB0` uses the larger of this value and `numShapes` for shape, matrix and index tables; `0x10288BB0` resolves matrix entries within that capacity. Census across all 80 files: `3 ×6, 4 ×3, 5 ×6, 6 ×31, 7 ×16, 8 ×14, 9 ×4`; it equals `numShapes` in every file.

### auxPointerSlot

One 32-bit pointer slot for auxiliary entries. `0x10287FB0` lays out the table and `0x10288DC0` clears its entries after setup; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### auxFlagsPointerSlot

One 32-bit pointer slot for auxiliary flags. `0x10287FB0` lays out the flags table and `0x10288DC0` clears entries through it; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### numAux

Number of auxiliary entries. `0x10287FB0` allocates the table and `0x10288DC0` clears its entries and resets this count during model setup. Census across all 80 files: range `14 (0xE)..45 (0x2D)`, 20 distinct values; most common `34 (0x22) ×29, 38 (0x26) ×11, 42 (0x2A) ×9, 43 (0x2B) ×5, 21 (0x15) ×4`; it equals `numPreallocAux` in every file.

### numPreallocAux

32-bit auxiliary-table capacity. `0x10287FB0` uses the larger of this value and `numAux` for allocation; `0x10288DC0` uses the capacity when clearing the table. Census across all 80 files: range `14 (0xE)..45 (0x2D)`, 20 distinct values; most common `34 (0x22) ×29, 38 (0x26) ×11, 42 (0x2A) ×9, 43 (0x2B) ×5, 21 (0x15) ×4`; it equals `numAux` in every file.

### tagsPointerSlot

One 32-bit pointer slot for tag strings. `0x10287FB0` lays out the table and `0x10288C20` resolves each string to NUL-terminated text padded to four bytes; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### tagTypesPointerSlot

One 32-bit pointer slot for the tag-type table. `0x10287FB0` lays out this table. `0x10279AB0` scans it alongside the tag-index table, returning the first tag whose type and index both match its arguments. `0x10288FF0` requests type `2` and the current updater index when the file-name lookup returns `untitled`; that tag supplies the object name tested for `_sort`. Census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### tagIndicesPointerSlot

One 32-bit pointer slot for the tag-index table. `0x10287FB0` lays out this table. `0x10279AB0` compares each index with the requested object index while checking the type at the same table position; on a match, that position selects the tag string. `0x10288FF0` uses the current updater index and type `2` for its table-only updater path. Census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### numTags

Number of tag strings. `0x10287FB0` lays out three tag-related tables and `0x10288C20` reads this many NUL-terminated strings into the tag-pointer table. Census across all 80 files: `9 ×1, 11 (0xB) ×3, 12 (0xC) ×1, 13 (0xD) ×1, 14 (0xE) ×4, 15 (0xF) ×2, 18 (0x12) ×2, 20 (0x14) ×1, 26 (0x1A) ×28, 27 (0x1B) ×4, 29 (0x1D) ×11, 30 (0x1E) ×3, 31 (0x1F) ×3, 32 (0x20) ×6, 33 (0x21) ×5, 34 (0x22) ×5`; it equals `numPreallocTags` in every file.

### numPreallocTags

32-bit tag-table capacity. `0x10287FB0` uses the larger of this value and `numTags` for allocation; `0x10288C20` uses that capacity while resolving strings. Census across all 80 files: `9 ×1, 11 (0xB) ×3, 12 (0xC) ×1, 13 (0xD) ×1, 14 (0xE) ×4, 15 (0xF) ×2, 18 (0x12) ×2, 20 (0x14) ×1, 26 (0x1A) ×28, 27 (0x1B) ×4, 29 (0x1D) ×11, 30 (0x1E) ×3, 31 (0x1F) ×3, 32 (0x20) ×6, 33 (0x21) ×5, 34 (0x22) ×5`; it equals `numTags` in every file.

### filesPointerSlot

One 32-bit pointer slot for embedded file-name strings. `0x10287FB0` lays out this table and `0x10288C20` resolves each file name; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### fileTypesPointerSlot

One 32-bit pointer slot for the file-type table. `0x10287FB0` lays out this table. `0x10279BA0` scans it alongside the file-index table and returns the first file-name string whose type and index match. `0x10288FF0` requests type `2` and the current updater index; the result decides whether that updater consumes a pack block. Census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### fileIndicesPointerSlot

One 32-bit pointer slot for the file-index table. `0x10287FB0` lays out this table. `0x10279BA0` compares each index with the requested object index while checking the type at the same table position; that position selects the file-name string. For updater `i`, `0x10288FF0` requests index `i` and type `2`, with `untitled` returned if no pair matches. Census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### numFiles

Number of embedded file-name strings. `0x10287FB0` allocates the file tables and `0x10288C20` resolves the names. Census across all 80 files: range `9..27 (0x1B)`, 17 distinct values; most common `21 (0x15) ×20, 23 (0x17) ×14, 20 (0x14) ×8, 25 (0x19) ×8, 24 (0x18) ×6`; it equals `numPreallocFiles` in every file.

### numPreallocFiles

32-bit file-name-table capacity. `0x10287FB0` uses the larger of this value and `numFiles` for allocation; `0x10288C20` uses the capacity while resolving names. Census across all 80 files: range `9..27 (0x1B)`, 17 distinct values; most common `21 (0x15) ×20, 23 (0x17) ×14, 20 (0x14) ×8, 25 (0x19) ×8, 24 (0x18) ×6`; it equals `numFiles` in every file.

### shaderIndicesPointerSlot

One 32-bit pointer slot for shader-index entries associated with shapes. `0x10287FB0` lays out the table and `0x10288E60` indexes it to select a shader for each shape; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### sceneIndicesPointerSlot

One 32-bit pointer slot for scene-index entries. `0x10287FB0` lays out this table and `0x10288E00` clears it during model setup; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### shapeIndicesPointerSlot

One 32-bit pointer slot for shape-index entries. `0x10287FB0` lays out this table and `0x10288E00` clears it during model setup; census: `4022263226 (0xEFBEDDBA)` in all 80 files.

### numSceneIndices

Number of scene-index entries. `0x10287FB0` allocates the scene-index table to the larger of `numPreallocShapes` and this count. `0x10288E00` clears scene-index entries through the larger of `numPreallocShapes` and this count, clears shape-index entries through the larger of `numShapes` and `numPreallocShapes`, then resets this count. Census: always `0` in all 80 files.

### modelFlags

32-bit model flags word. `0x10287FB0` sets bit `0x200` after resolving the model; the serialized census value is `1` in all 80 files, so the resolved word becomes `0x201` on this path.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`80` of `80` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `DmbFilePrefix` | once at file offset 0 | 80 | 80 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `signatureD` | `uint8_t` | +0x00 | constant | `68 (0x44)` |
| `signatureM` | `uint8_t` | +0x01 | constant | `77 (0x4D)` |
| `signatureB` | `uint8_t` | +0x02 | constant | `66 (0x42)` |
| `signatureTerminator` | `uint8_t` | +0x03 | always zero | `0` |
| `swappedHeaderWord` | `uint32_t` | +0x04 | always zero | `0` |
| `modelAllocationPointerSlot` | `uint32_t` | +0x08 | always zero | `0` |
| `additionalAllocationPointerSlot` | `uint32_t` | +0x0C | always zero | `0` |
| `unreadModelWord00` | `uint32_t` | +0x10 | constant | `1835009 (0x1C0001)` |
| `unreadModelWord04` | `uint32_t` | +0x14 | always zero | `0` |
| `validateCallbackSlot` | `uint32_t` | +0x18 | constant | `4022263226 (0xEFBEDDBA)` |
| `destroyCallbackSlot` | `uint32_t` | +0x1C | constant | `4022263226 (0xEFBEDDBA)` |
| `printCallbackSlot` | `uint32_t` | +0x20 | constant | `4022263226 (0xEFBEDDBA)` |
| `unreadModelWord14` | `uint32_t` | +0x24 | always zero | `0` |
| `updateCallbackSlot` | `uint32_t` | +0x28 | constant | `4022263226 (0xEFBEDDBA)` |
| `texturesPointerSlot` | `uint32_t` | +0x2C | constant | `4022263226 (0xEFBEDDBA)` |
| `textureFlagsPointerSlot` | `uint32_t` | +0x30 | constant | `4022263226 (0xEFBEDDBA)` |
| `numTextures` | `uint32_t` | +0x34 | small set (8 values) | `2` ×1, `3` ×6, `4` ×3, `5` ×4, `6` ×3, `7` ×16, `8` ×44, `9` ×3 |
| `numPreallocTextures` | `uint32_t` | +0x38 | small set (8 values) | `2` ×1, `3` ×6, `4` ×3, `5` ×4, `6` ×3, `7` ×16, `8` ×44, `9` ×3 |
| `shadersPointerSlot` | `uint32_t` | +0x3C | constant | `4022263226 (0xEFBEDDBA)` |
| `shaderFlagsPointerSlot` | `uint32_t` | +0x40 | constant | `4022263226 (0xEFBEDDBA)` |
| `numShaders` | `uint32_t` | +0x44 | small set (13 values) | `3` ×5, `4` ×3, `5` ×4, `6` ×1, `7` ×1, `9` ×24, `10 (0xA)` ×8, `11 (0xB)` ×15, `12 (0xC)` ×1, `13 (0xD)` ×9, `14 (0xE)` ×7, `15 (0xF)` ×1, `18 (0x12)` ×1 |
| `numPreallocShaders` | `uint32_t` | +0x48 | small set (13 values) | `3` ×5, `4` ×3, `5` ×4, `6` ×1, `7` ×1, `9` ×24, `10 (0xA)` ×8, `11 (0xB)` ×15, `12 (0xC)` ×1, `13 (0xD)` ×9, `14 (0xE)` ×7, `15 (0xF)` ×1, `18 (0x12)` ×1 |
| `updatersPointerSlot` | `uint32_t` | +0x4C | constant | `4022263226 (0xEFBEDDBA)` |
| `updaterFlagsPointerSlot` | `uint32_t` | +0x50 | constant | `4022263226 (0xEFBEDDBA)` |
| `numUpdaters` | `uint32_t` | +0x54 | small set (9 values) | `4` ×3, `5` ×4, `6` ×7, `7` ×2, `9` ×29, `10 (0xA)` ×15, `11 (0xB)` ×9, `12 (0xC)` ×9, `13 (0xD)` ×2 |
| `numPreallocUpdatersPlus16` | `uint32_t` | +0x58 | small set (9 values) | `20 (0x14)` ×3, `21 (0x15)` ×4, `22 (0x16)` ×7, `23 (0x17)` ×2, `25 (0x19)` ×29, `26 (0x1A)` ×15, `27 (0x1B)` ×9, `28 (0x1C)` ×9, `29 (0x1D)` ×2 |
| `shapesPointerSlot` | `uint32_t` | +0x5C | constant | `4022263226 (0xEFBEDDBA)` |
| `matricesPointerSlot` | `uint32_t` | +0x60 | constant | `4022263226 (0xEFBEDDBA)` |
| `shapeFlagsPointerSlot` | `uint32_t` | +0x64 | constant | `4022263226 (0xEFBEDDBA)` |
| `numShapes` | `uint32_t` | +0x68 | small set (7 values) | `3` ×6, `4` ×3, `5` ×6, `6` ×31, `7` ×16, `8` ×14, `9` ×4 |
| `numPreallocShapes` | `uint32_t` | +0x6C | small set (7 values) | `3` ×6, `4` ×3, `5` ×6, `6` ×31, `7` ×16, `8` ×14, `9` ×4 |
| `auxPointerSlot` | `uint32_t` | +0x70 | constant | `4022263226 (0xEFBEDDBA)` |
| `auxFlagsPointerSlot` | `uint32_t` | +0x74 | constant | `4022263226 (0xEFBEDDBA)` |
| `numAux` | `uint32_t` | +0x78 | widely variable | 14 (0xE) .. 45 (0x2D), 20 distinct; most common `34 (0x22)` ×29, `38 (0x26)` ×11, `42 (0x2A)` ×9, `43 (0x2B)` ×5, `21 (0x15)` ×4 |
| `numPreallocAux` | `uint32_t` | +0x7C | widely variable | 14 (0xE) .. 45 (0x2D), 20 distinct; most common `34 (0x22)` ×29, `38 (0x26)` ×11, `42 (0x2A)` ×9, `43 (0x2B)` ×5, `21 (0x15)` ×4 |
| `tagsPointerSlot` | `uint32_t` | +0x80 | constant | `4022263226 (0xEFBEDDBA)` |
| `tagTypesPointerSlot` | `uint32_t` | +0x84 | constant | `4022263226 (0xEFBEDDBA)` |
| `tagIndicesPointerSlot` | `uint32_t` | +0x88 | constant | `4022263226 (0xEFBEDDBA)` |
| `numTags` | `uint32_t` | +0x8C | small set (16 values) | `9` ×1, `11 (0xB)` ×3, `12 (0xC)` ×1, `13 (0xD)` ×1, `14 (0xE)` ×4, `15 (0xF)` ×2, `18 (0x12)` ×2, `20 (0x14)` ×1, `26 (0x1A)` ×28, `27 (0x1B)` ×4, `29 (0x1D)` ×11, `30 (0x1E)` ×3, `31 (0x1F)` ×3, `32 (0x20)` ×6, `33 (0x21)` ×5, `34 (0x22)` ×5 |
| `numPreallocTags` | `uint32_t` | +0x90 | small set (16 values) | `9` ×1, `11 (0xB)` ×3, `12 (0xC)` ×1, `13 (0xD)` ×1, `14 (0xE)` ×4, `15 (0xF)` ×2, `18 (0x12)` ×2, `20 (0x14)` ×1, `26 (0x1A)` ×28, `27 (0x1B)` ×4, `29 (0x1D)` ×11, `30 (0x1E)` ×3, `31 (0x1F)` ×3, `32 (0x20)` ×6, `33 (0x21)` ×5, `34 (0x22)` ×5 |
| `filesPointerSlot` | `uint32_t` | +0x94 | constant | `4022263226 (0xEFBEDDBA)` |
| `fileTypesPointerSlot` | `uint32_t` | +0x98 | constant | `4022263226 (0xEFBEDDBA)` |
| `fileIndicesPointerSlot` | `uint32_t` | +0x9C | constant | `4022263226 (0xEFBEDDBA)` |
| `numFiles` | `uint32_t` | +0xA0 | widely variable | 9 .. 27 (0x1B), 17 distinct; most common `21 (0x15)` ×20, `23 (0x17)` ×14, `20 (0x14)` ×8, `25 (0x19)` ×8, `24 (0x18)` ×6 |
| `numPreallocFiles` | `uint32_t` | +0xA4 | widely variable | 9 .. 27 (0x1B), 17 distinct; most common `21 (0x15)` ×20, `23 (0x17)` ×14, `20 (0x14)` ×8, `25 (0x19)` ×8, `24 (0x18)` ×6 |
| `shaderIndicesPointerSlot` | `uint32_t` | +0xA8 | constant | `4022263226 (0xEFBEDDBA)` |
| `sceneIndicesPointerSlot` | `uint32_t` | +0xAC | constant | `4022263226 (0xEFBEDDBA)` |
| `shapeIndicesPointerSlot` | `uint32_t` | +0xB0 | constant | `4022263226 (0xEFBEDDBA)` |
| `numSceneIndices` | `uint32_t` | +0xB4 | always zero | `0` |
| `modelFlags` | `uint32_t` | +0xB8 | constant | `1` |

Relations found in every record:

- `numTextures` equals `numPreallocTextures` in every record of `DmbFilePrefix`.
- `numShaders` equals `numPreallocShaders` in every record of `DmbFilePrefix`.
- `numShapes` equals `numPreallocShapes` in every record of `DmbFilePrefix`.
- `numAux` equals `numPreallocAux` in every record of `DmbFilePrefix`.
- `numTags` equals `numPreallocTags` in every record of `DmbFilePrefix`.
- `numFiles` equals `numPreallocFiles` in every record of `DmbFilePrefix`.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `signatureD` | `DmbFilePrefix` | offset 0: not matched (every plain register read would match) |
| `signatureM` | `DmbFilePrefix` | `0x102859F0` (+0x1 at 0x10285A2A); `0x10287FB0` (+0x1 at 0x10287FD6); `0x10299B30` (+0x1 at 0x10299B3F); `0x1029AA80` (+0x1 at 0x1029AA91); `0x1029ADF0` (+0x1 at 0x1029AE01) |
| `signatureB` | `DmbFilePrefix` | `0x102859F0` (+0x2 at 0x10285A30); `0x10287FB0` (+0x2 at 0x10287FE0); `0x10299B30` (+0x2 at 0x10299B49); `0x1029AA80` (+0x2 at 0x1029AA9B); `0x1029ADF0` (+0x2 at 0x1029AE0B) |
| `signatureTerminator` | `DmbFilePrefix` | `0x102859F0` (+0x3 at 0x10285A36); `0x10299B30` (+0x3 at 0x10299B53); `0x1029AA80` (+0x3 at 0x1029AAA5); `0x1029ADF0` (+0x3 at 0x1029AE15) |
| `swappedHeaderWord` | `DmbFilePrefix` | `0x10288E60` (+0x4 at 0x10288EB4, 0x10288F43, 0x10288F59, 0x10288F92); `0x10288FF0` (+0x4 at 0x10289189, 0x1028923A, 0x102892BD, 0x102893A5 and 3 more); `0x1029AF20` (+0x4 at 0x1029AFF3, 0x1029B07E) |
| `modelAllocationPointerSlot` | `DmbFilePrefix` | `0x1029AF20` (+0x8 at 0x1029AFF0) |
| `additionalAllocationPointerSlot` | `DmbFilePrefix` | `0x1029AF20` (+0xC at 0x1029B06C) |
| `unreadModelWord00` | `DmbFilePrefix` | `0x1029AF20` (+0x10 at 0x1029B01A, 0x1029B041) |
| `unreadModelWord04` | `DmbFilePrefix` | `0x10288FF0` (+0x14 at 0x10289336); `0x10299C30` (+0x14 at 0x10299CF5); `0x10299E40` (+0x14 at 0x10299EBD); `0x10299EE0` (+0x14 at 0x10299F5E); `0x1029AF20` (+0x14 at 0x1029B017, 0x1029B03E) |
| `validateCallbackSlot` | `DmbFilePrefix` | `0x1029AF20` (+0x18 at 0x1029B014, 0x1029B03B) |
| `destroyCallbackSlot` | `DmbFilePrefix` | `0x102886D0` (+0x1C at 0x1028877A, 0x10288780, 0x102887F2, 0x1028882B and 3 more); `0x10288B70` (+0x1C at 0x10288BA2); `0x10288FF0` (+0x1C at 0x102891F5) |
| `printCallbackSlot` | `DmbFilePrefix` | `0x102886D0` (+0x20 at 0x102887E9, 0x10288825, 0x1028883F, 0x1028888C and 1 more); `0x1029AF20` (+0x20 at 0x1029AFE6, 0x1029B0A8) |
| `unreadModelWord14` | `DmbFilePrefix` | `0x10287FB0` (+0x24 at 0x10288055); `0x102886D0` (+0x24 at 0x10288709, 0x102887EE, 0x10288822, 0x10288898); `0x10288B70` (+0x24 at 0x10288B81); `0x1029AF20` (+0x24 at 0x1029AFE9) |
| `updateCallbackSlot` | `DmbFilePrefix` | `0x10287FB0` (+0x28 at 0x1028805C); `0x102886D0` (+0x28 at 0x102887CD, 0x1028881F, 0x1028885C, 0x10288889) |
| `texturesPointerSlot` | `DmbFilePrefix` | `0x10288950` (+0x2C at 0x102889A5); `0x10288E60` (+0x2C at 0x10288EE0) |
| `textureFlagsPointerSlot` | `DmbFilePrefix` | `0x102886D0` (+0x30 at 0x102888E1, 0x10288911) |
| `numTextures` | `DmbFilePrefix` | `0x10287FB0` (+0x34 at 0x102880DA); `0x102886D0` (+0x34 at 0x102888DC, 0x10288914); `0x10288950` (+0x34 at 0x10288988); `0x10288FF0` (+0x34 at 0x1028930C) |
| `numPreallocTextures` | `DmbFilePrefix` | `0x10287FB0` (+0x38 at 0x102880D7); `0x102886D0` (+0x38 at 0x102888C7, 0x1028890E); `0x10288950` (+0x38 at 0x10288985) |
| `shadersPointerSlot` | `DmbFilePrefix` | `0x10288FF0` (+0x3C at 0x102890FF, 0x1028921C, 0x102892BA, 0x102892FE and 2 more) |
| `shaderFlagsPointerSlot` | `DmbFilePrefix` | `0x10288FF0` (+0x40 at 0x102890C3, 0x1028916C, 0x1028949B) |
| `numShaders` | `DmbFilePrefix` | `0x10287FB0` (+0x44 at 0x10288157); `0x10288FF0` (+0x44 at 0x10289049, 0x10289417, 0x10289463, 0x102894A7 and 1 more) |
| `numPreallocShaders` | `DmbFilePrefix` | `0x10287FB0` (+0x48 at 0x10288154); `0x10288FF0` (+0x48 at 0x102894BC, 0x102894CB) |
| `updatersPointerSlot` | `DmbFilePrefix` | `0x10288950` (+0x4C at 0x10288A81); `0x10288E60` (+0x4C at 0x10288F37, 0x10288FB9); `0x10288FF0` (+0x4C at 0x102890E3, 0x102892AC) |
| `updaterFlagsPointerSlot` | `DmbFilePrefix` | `0x10288950` (+0x50 at 0x10288A21, 0x10288AA3); `0x10288BB0` (+0x50 at 0x10288BF7); `0x10288FF0` (+0x50 at 0x102890E6, 0x10289325); `0x102894E0` (+0x50 at 0x102894FA, 0x10289526, 0x1028953D) |
| `numUpdaters` | `DmbFilePrefix` | `0x10288950` (+0x54 at 0x10288A40, 0x10288AAD); `0x10288E60` (+0x54 at 0x10288ECA); `0x10288FF0` (+0x54 at 0x1028910C, 0x1028931E); `0x102894E0` (+0x54 at 0x102894F1); `0x10299C30` (+0x54 at 0x10299CF8); `0x10299D60` (+0x54 at 0x10299E13); `0x10299E40` (+0x54 at 0x10299EBA); `0x10299EE0` (+0x54 at 0x10299F5B) |
| `numPreallocUpdatersPlus16` | `DmbFilePrefix` | `0x10287FB0` (+0x58 at 0x102881D1, 0x10288480, 0x102884CA); `0x10288950` (+0x58 at 0x10288ABA); `0x10288BB0` (+0x58 at 0x10288BE5); `0x10288E00` (+0x58 at 0x10288E30); `0x10288E60` (+0x58 at 0x10288E98, 0x10288F75, 0x10288FA3, 0x10288FAF); `0x10288FF0` (+0x58 at 0x102890D9, 0x10289141, 0x1028928E, 0x1028931B and 1 more); `0x102894E0` (+0x58 at 0x102894E8, 0x1028954A) |
| `shapesPointerSlot` | `DmbFilePrefix` | `0x10287FB0` (+0x5C at 0x102881CE, 0x1028847D, 0x102884C7, 0x10288511); `0x10288950` (+0x5C at 0x10288ACA); `0x10288BB0` (+0x5C at 0x10288BE2); `0x10288E00` (+0x5C at 0x10288E04, 0x10288E2D); `0x10288E60` (+0x5C at 0x10288FB2, 0x10288FC5) |
| `matricesPointerSlot` | `DmbFilePrefix` | `0x10288950` (+0x60 at 0x102889C4, 0x10288AD4); `0x10288DC0` (+0x60 at 0x10288DE5) |
| `shapeFlagsPointerSlot` | `DmbFilePrefix` | `0x10288950` (+0x64 at 0x102889E3, 0x10288AE1); `0x10288DC0` (+0x64 at 0x10288DD7) |
| `numShapes` | `DmbFilePrefix` | `0x10287FB0` (+0x68 at 0x10288283); `0x10288DC0` (+0x68 at 0x10288DC7) |
| `numPreallocShapes` | `DmbFilePrefix` | `0x10287FB0` (+0x6C at 0x10288280); `0x10288DC0` (+0x6C at 0x10288DC4) |
| `auxPointerSlot` | `DmbFilePrefix` | `0x10279AB0` (+0x70 at 0x10279AE9); `0x10288C20` (+0x70 at 0x10288C82, 0x10288CEA) |
| `auxFlagsPointerSlot` | `DmbFilePrefix` | `0x10279AB0` (+0x74 at 0x10279AC1) |
| `numAux` | `DmbFilePrefix` | `0x10279AB0` (+0x78 at 0x10279AD1) |
| `numPreallocAux` | `DmbFilePrefix` | `0x10279AB0` (+0x7C at 0x10279AB8); `0x10287FB0` (+0x7C at 0x10288303); `0x10288C20` (+0x7C at 0x10288C5C, 0x10288CD5, 0x10288CDD) |
| `tagsPointerSlot` | `DmbFilePrefix` | `0x10287FB0` (+0x80 at 0x102882FD); `0x10288C20` (+0x80 at 0x10288CE0, 0x10288CF6) |
| `tagTypesPointerSlot` | `DmbFilePrefix` | `0x10279BA0` (+0x84 at 0x10279BE2); `0x10288C20` (+0x84 at 0x10288D2F, 0x10288DA0) |
| `tagIndicesPointerSlot` | `DmbFilePrefix` | `0x10279BA0` (+0x88 at 0x10279BB4) |
| `numTags` | `DmbFilePrefix` | `0x10279BA0` (+0x8C at 0x10279BC7) |
| `numPreallocTags` | `DmbFilePrefix` | `0x10279BA0` (+0x90 at 0x10279BA8); `0x10287FB0` (+0x90 at 0x102883B8); `0x10288C20` (+0x90 at 0x10288D06, 0x10288D85, 0x10288D90) |
| `filesPointerSlot` | `DmbFilePrefix` | `0x10287FB0` (+0x94 at 0x102883B2); `0x10288C20` (+0x94 at 0x10288D96, 0x10288DAF) |
| `fileTypesPointerSlot` | `DmbFilePrefix` | `0x10288E60` (+0x98 at 0x10288EDA) |
| `fileIndicesPointerSlot` | `DmbFilePrefix` | `0x10288E00` (+0x9C at 0x10288E1A) |
| `numFiles` | `DmbFilePrefix` | `0x10288E00` (+0xA0 at 0x10288E3F) |
| `numPreallocFiles` | `DmbFilePrefix` | `0x10287FB0` (+0xA4 at 0x10288514); `0x10288E00` (+0xA4 at 0x10288E07) |
| `shaderIndicesPointerSlot` | `DmbFilePrefix` | `0x10287FB0` (+0xA8 at 0x10288625) |
| `sceneIndicesPointerSlot` | `DmbFilePrefix` | `0x10288950` (+0xAC at 0x10288AF1) |
| `shapeIndicesPointerSlot` | `DmbFilePrefix` | `0x10288950` (+0xB0 at 0x10288AFE) |
| `numSceneIndices` | `DmbFilePrefix` | none |
| `modelFlags` | `DmbFilePrefix` | none |

Readers decoded: `0x10279AB0`, `0x10279BA0`, `0x102859A0`, `0x102859F0`, `0x10287D60`, `0x10287FB0`, `0x10288680`, `0x102886D0`, `0x10288950`, `0x10288B70`, `0x10288BB0`, `0x10288C20`, `0x10288DC0`, `0x10288E00`, `0x10288E60`, `0x10288FF0`, `0x102894E0`, `0x1028A0F0`, `0x10292490`, `0x10299B30`, `0x10299C30`, `0x10299D60`, `0x10299E40`, `0x10299EE0`, `0x1029AA80`, `0x1029ABD0`, `0x1029ADF0`, `0x1029AF20`. Block copies (a field may move without a displacement read): `0x1028A0F0` at 0x1028A112, 0x1028A119.
<!-- xidats:generated:end census -->

The generated `Reads in listed readers` table matches raw offsets without tracking each instruction's pointer base. Treat its offsets as leads only. For example, `0x10287FB0` uses the model-record pointer at file offset `0x10`, so its `+0x24` is `numTextures` at file offset `0x34`, not the word at file offset `0x24`. The DMP readers also follow pointers into pack blocks; their `+0x00` and `+0x04` block-header reads are flags and payload length, not fields at those offsets in the DMB prefix. The field descriptions below follow the pointer base and operation shown by each instruction.

## Reading / Unpacking

`0x102859A0` opens a candidate file, asks `0x102859F0` to read exactly 16 bytes, then closes it. The header is `DMB\0`, a 32-bit word at `0x04`, and two 32-bit slots at `0x08` and `0x0C`. When the byte-order mode is enabled, `0x102859F0` passes the word at `0x04` to a byte-swap helper before checking the four signature bytes. The full loader at `0x10287D60` rejects that mode; the September data path therefore reads the model words below as little-endian 32-bit values.

`0x10287D60` reads the DMB file and a separate pack file whose path ends in `.dmp`, growing buffers with repeated 0x800-byte reads. It passes the DMB buffer and pack buffer to `0x10287FB0`. The fixed model record is file offsets `0x10..0xBB` (0xAC bytes). The resolver aligns `0x10 + 0xAC` to 16 bytes, so the first table starts at `0xC0`. Each table element is one 32-bit word and the arrays are adjacent without padding:

1. Texture pointers, texture flags.
2. Shader pointers, shader flags.
3. Updater pointers, updater flags. The stored updater capacity already includes 16 extra entries.
4. Shape pointers, matrix pointers, shape flags.
5. Auxiliary pointers, auxiliary flags.
6. Tag pointers, tag types, tag indices.
7. File-name pointers, file types, file indices.
8. Shader indices, shape indices.
9. Scene indices.

For texture, shader, updater, shape, auxiliary, tag, and file tables, the resolver allocates the larger of the loaded count and its capacity word. The shader-index and shape-index arrays use the larger of `numShapes` and `numPreallocShapes`. The scene-index array uses the larger of `numPreallocShapes` and `numSceneIndices`. After the table block, each DMB section begins at the next 16-byte boundary.

`0x102886D0` walks exactly `numTextures` entries. Each entry is 0x24 bytes. Its word at entry offset `0x1C` is `0xFFFFFFFF` when no image header follows; any other value means a 0x3C-byte image header begins immediately after the entry. In that header, the word at `+0x28` controls pixel data:

- `0xFFFFFFFF`: no pixel bytes follow.
- `0xEFBEDDBA`: align the cursor after the 0x3C-byte header upward to 16 bytes, then read inline pixels. Their length is the product of the three 32-bit words at image offsets `+0x1C`, `+0x20`, and `+0x24`; the reader passes those words and the aligned data pointer to `0x10281830`. The call at `0x102887E4` uses the alignment helper `0x10288680`; omitting this padding can place the next texture inside the current pixel data.
- Any other value less than the current texture index borrows the pixel data from that earlier texture entry. It consumes no pixel bytes here. If that entry or its image is absent, the client logs an error and clears the pixel pointer. A value greater than or equal to the current index also logs an error and clears that pointer, without consuming pixels.

The image-header word at `+0x38` controls CLUT data. `0xFFFFFFFF` means no CLUT bytes; otherwise the reader aligns the cursor to 16 bytes and consumes `image[+0x30] * image[+0x34]` bytes, passing them to `0x102819D0`. There is no per-entry alignment between ordinary texture records.

After textures, `0x10288950` aligns to 16 bytes and walks the larger of `numShaders` and `numPreallocShaders`. The first word selects a fixed record size: type `0xF0001` is 0x180 bytes, `0xF0002` is 0x16C bytes, and `0xF0005` is 0x6C bytes. Other types are rejected. It resolves these 32-bit texture references through `0x10288B70`: type `0xF0001` has references at `+0x4C`, `+0x50`, `+0x54`, `+0x58`, `+0x5C`, `+0x60`, `+0x64`, `+0xAC`, and `+0xB0`; type `0xF0002` uses `+0x50` and `+0x54`; type `0xF0005` uses `+0x60` and `+0x64`. A reference of `0xEFBEDDBA` becomes null; other values must be less than `numTextures` and select that texture pointer. The shader stream has no record padding; the following section starts at the next 16-byte boundary.

`0x10288BB0` then walks the larger of the shape count and capacity in the matrix-pointer array. For each table word equal to `0xEFBEDDBA`, it points that entry at the current cursor and consumes exactly 0x40 bytes. Other table words consume no matrix bytes. `0x102894E0` can later interpret selected matrix-table words as packed skeleton references: it skips entries whose shape flag has bit `0x20`, matches the upper 16 bits to the current skeleton-updater index, and looks up the lower 16-bit value before replacing the entry.

After another 16-byte alignment, `0x10288C20` reads `numTags` tag strings followed by `numFiles` file-name strings. Each is NUL-terminated; the cursor advances to the next 4-byte boundary after each terminator. It clears unused tag and file-name pointers through their respective capacities. The associated type and index words remain serialized table values, used by the joins below. `0x10288DC0` clears both auxiliary tables and resets `numAux`. `0x10288E00` clears the scene-index and shape-index arrays and resets `numSceneIndices`.

### Updater names and table references

For updater index `i`, `0x10288FF0` first calls `0x10279BA0` with the model, type `2`, and index `i`. That function scans positions `j = 0..numFiles-1`, looking for both `fileTypes[j] == 2` and `fileIndices[j] == i`. The first match returns `files[j]`; no match returns the literal string `untitled`. This is a join by type and object index, not a direct `files[i]` access. An explicitly stored `untitled` file name takes the same path as an absent match.

If the result is `untitled`, the reader calls `0x10279AB0` with type `2` and index `i`. This performs the corresponding first-match scan of `tagTypes` and `tagIndices` through `numTags`, returning the tag string at the matched position or `untitled` if absent. Only this path checks whether the tag has at least five characters and ends in the case-sensitive suffix `_sort`.

- A matching `_sort` tag uses `mode = updaterFlags[i] & 0xF` and `shapeIndex = ((int32_t)updaterFlags[i]) >> 8`, with an arithmetic right shift. The shape index must be nonnegative and less than `numShapes`. `0x10288FF0` passes the selected shape, its matrix, and the mode to `0x1029B3A0`, stores the resulting updater, and sets shape flag `0x4000`.
- Every `untitled` file-name path consumes **no pack block**, including a missing tag, a tag without `_sort`, or an invalid sort shape index. The pack cursor stays in place for the next updater.
- A file name other than `untitled` consumes the next updater block; its spelling does not select another position in the pack. The DMB updater-flags word `0xEDFEEDFE` selects the skeleton branch. Otherwise, a nonzero `updaterFlags[i] & 0xBC000000` selects the skin branch. Decode `references = updaterFlags[i] & 0x43FFFFFF`, `shapeIndex = references & 0xFFFF`, and `skeletonUpdaterIndex = ((int32_t)references) >> 16`. The reader requires `shapeIndex < numShapes` and `0 <= skeletonUpdaterIndex < i`, then passes the earlier updater pointer to `0x1029AA80`. It does not independently check that pointer's type before the call. A word failing the mask or reference bounds logs an error but still advances over this block's declared payload.

The reader clears each processed DMB updater-flags entry, including entries taking a table-only path. These words must therefore be read from the serialized tables before applying those runtime mutations.

### DMP block framing and transform header

The `.dmp` pack is a separate stream. `0x10288E60` reads `numShapes` shape blocks in order, then `0x10288FF0` walks `numUpdaters` using the name-selection rules above. Shape blocks require flag `0x04`; consumed updater blocks require flag `0x02`. Each consumed block has this header, with offsets relative to the block start:

| Offset | Bytes | Field | September use |
|---|---:|---|---|
| `0x00` | 4 | blockFlags | `0x10288E60` tests `0x04`; `0x10288FF0` tests `0x02`, then tests `0x01` on a successfully decoded skeleton. These are independent bits. |
| `0x04` | 4 | payloadBytes | Both readers add this byte count to the payload start to find the next block. It excludes the 0x40-byte header. |
| `0x08` | 8 | unusedHeaderWords | The client never reads these bytes in `0x10288E60` or `0x10288FF0`. |
| `0x10` | 12 | translation | With skeleton flag `0x01`, `0x10288FF0` copies three 32-bit float components via `0x10274650` into a newly created joint at `+0x5C`. The client labels this value translation at `0x10291470`; its coordinate unit is unverified. |
| `0x1C` | 4 | unusedTranslationTail | The client never reads this word in the two block readers. |
| `0x20` | 16 | rotation | On the same skeleton branch, four float components are copied via `0x1027A700` to joint `+0x68`, labelled rotation by `0x10291470`. |
| `0x30` | 12 | scaling | On the same branch, three float components are copied via `0x10274650` to joint `+0x78`, labelled scaling by `0x10291470`. |
| `0x3C` | 4 | unusedScalingTail | The client never reads this word in the two block readers. |

The payload starts at `blockStart + 0x40`. For a valid consumed block, the following cursor is `align16(blockStart + 0x40 + payloadBytes)`. There is no padding between fields inside a payload. The three transform values are not used by these readers for shape or skin blocks, or when skeleton flag `0x01` is clear. With that bit set, `0x10288FF0` creates the joint and an additional object linking it to the skeleton's root matrix, then registers both with the model. Header transform words are raw; SQLE decoding below applies to payload reads only.

The block length supplies the outer cursor boundary. A parser should bound every count and read by `payloadBytes`.

### SQLE envelope and byte decoding

The three entry points `0x10299B30` (shape), `0x1029ADF0` (skeleton), and `0x1029AA80` (skin) use this envelope. All multibyte values on this September path are little-endian; `0x1028A0E0` returns zero, disabling the byte-swap path in `0x1028A0F0`.

| Payload offset | Bytes | Field | Rule |
|---|---:|---|---|
| `0x00` | 4 | signature | Literal ASCII `SQLE`, checked directly by all three entry points. |
| `0x04` | 4 | options | Read without byte decoding. Only bit `0x01` is tested by these entry points. |
| `0x08` | 4 | type | Also read without byte decoding, even when options bit `0x01` is set. Shape types are `0xA0009`, `0xA0005`, `0xA0002`; skeleton type is `0xB0001`; skin type is `0x150001`. |
| `0x0C` | 4 | versionWord | Read with byte decoding when options bit `0x01` is set. Shape decoders use the whole signed word as the version. Skeleton and skin require bit `0x10000`, then use `versionWord & 0xFFFEFFFF` as the version. There is **no additional version word**. |

For an encoded byte `b`, `0x10292490` computes `x = b XOR key`, then returns `((x >> 4) | (x << 4)) & 0xFF`. The process key at `0x103BB0C8` initially contains `0xDA`. `0x1028A0F0` copies a requested value run, applies that byte operation if requested, and returns the source cursor advanced by the run's byte length. The operation has no running state or changing key between bytes or fields. Decode the bytes before interpreting their little-endian words or floats. The version word and subsequently read numeric data use this operation; the literal signature, options and type do not. Skipped fixed sections are only skipped, not decoded. The skeleton bone array is decoded in place in one run by `0x1029AF20`, rather than copied through `0x1028A0F0` for each field.

### Shared vertex and attribute data

`0x10299D60` consumes the following sequence at the cursor supplied by the selected shape decoder:

1. `int32_t vertexCount`: must be at least one; becomes the runtime vertex count.
2. `int32_t attributeCount`: controls the following loop; the reader skips it when the count is nonpositive.
3. For each attribute, `int32_t attributeIndex`, then `int32_t componentCount`, then exactly `vertexCount * componentCount` four-byte component values. The index selects a runtime attribute slot through `0x102A9980`; the component count controls allocation and the read length. `0x10299D60` copies the values into that slot. The units and interpretations of slots other than the position input are **unverified** here.

There is no alignment between attributes. The helper returns both the geometry object and the cursor immediately after the last component. The shape decoders use the first attribute-slot pointer and vertex count as inputs to `0x1028DA20` to construct their bounds. Keep component bytes intact when their interpretation is not established.

### Ordered shape payloads

The offsets below start after the shared envelope; `0x10` is the first byte after `versionWord`.

| Shape type | Reader | Ordered data from payload `0x10` |
|---|---|---|
| `0xA0009`, tri-strip | `0x10299C30` | Skip 0x50 fixed bytes; read the complete shared vertex/attribute sequence; read a 32-bit index count; read that many 32-bit indices; if the signed version is greater than one, read one final 32-bit word into runtime shape `+0x50`. Versions greater than two are refused. The index count and indices become runtime `+0x4C` and the array at `+0x48`. The final word's further meaning is unverified. |
| `0xA0005`, points | `0x10299E40` | Require version one; **skip 0x50 fixed bytes**; read the shared vertex/attribute sequence. There is no index run in this decoder. |
| `0xA0002`, curves | `0x10299EE0` | Require version one; read the shared vertex/attribute sequence **immediately at `0x10`**, without the 0x50-byte skip; read one 32-bit word into runtime `+0x4C`, then a 32-bit value count into `+0x44`, then that many four-byte values. The first word is copied but is not used to size this run. Its further meaning and that of the final value run are unverified here. |

The 0x50-byte spans in tri-strips and points are never read by `0x10299C30` and `0x10299E40`; preserve them if rewriting a file. In particular, tri-strip indices follow the variable attribute data, not the fixed span. Unknown shape types cause `0x10299B30` to log an error and return null; the outer shape reader still determines the next block from its declared length.

### Ordered skeleton payload

For type `0xB0001`, `0x1029ADF0` requires the binary bit in the decoded word at `0x0C`, clears only that bit, and passes the resulting version plus a cursor at `0x10` to `0x1029AF20`. That decoder requires version four, skips 0x50 bytes, then reads a signed 32-bit bone count at `0x60`, refusing negative counts. Exactly that many 0x40-byte bone records follow at `0x64`; there is no extra header or alignment between bones. It decodes the whole bone run when options bit `0x01` is set. The skipped 0x50 bytes are never read by these two skeleton readers.

Each bone record has the following ordered fields. Their destination labels come from the client's diagnostic at `0x10291470`, not from another platform's names.

| Bone offset | Type / bytes | Field and client use |
|---|---|---|
| `0x00` | three floats / 12 | translation; `0x1029AF20` passes it through `0x102915B0` into joint `+0x5C`. Coordinate units are unverified. |
| `0x0C` | four floats / 16 | rotation; passed through `0x102915E0` into joint `+0x68`. |
| `0x1C` | three floats / 12 | scaling; passed through `0x102915F0` into joint `+0x78`. |
| `0x28` | three signed words / 12 | fppa (client diagnostic label); `0x102916D0` copies them to joint `+0x84..+0x8C` and stores their integer sum at `+0x90`. Their semantic meaning is unverified. |
| `0x34` | signed word / 4 | radius; `0x1029AF20` converts the integer numerically to float and `0x10291780` stores it at joint `+0x94`. It is not a serialized float. Coordinate units are unverified. |
| `0x38` | signed word / 4 | influence; numerically converted to float and stored by `0x10291790` at joint `+0x98`. Its unit is unverified. |
| `0x3C` | signed word / 4 | parentBoneIndex; for each bone after the first, `0x1029AF20` indexes the skeleton's bone-object array with this value and passes the parent object and current bone object to `0x10291F10`. The first bone's word is skipped. |

### Ordered skin payload

For type `0x150001`, `0x1029AA80` extracts the binary/version word at `0x0C` in the same way and associates the earlier skeleton updater selected by the DMB flags. `0x1029ABD0` requires version two. Starting at `0x10`, it skips 0x50 bytes, then reads signed `clusterCount` at `0x60` and signed `idMax` at `0x64`, both required to be positive. The cluster count allocates the runtime cluster slots through `0x1029A330`; `idMax` is read and checked but not subsequently used in this decoder.

Beginning at `0x68`, repeat the following with no intervening padding:

1. Signed 32-bit `boneIndex`, required to be nonnegative, and signed 32-bit `valueCount`, required to be positive.
2. Exactly `valueCount` 32-bit IDs.
3. Exactly `valueCount` 32-bit float weights.

`0x1029ABD0` uses `boneIndex` in `0x1029A420` to select a bone from the associated skeleton, then creates a cluster holding that bone reference, the ID array, the weight array and their count. `0x10288FF0` subsequently binds the skin to the selected shape's geometry and matrix. All of these numeric reads use the options-controlled decoding rule. The fixed 0x50-byte span is never read by `0x1029AA80` or `0x1029ABD0`.

Across all 80 model/pack pairs, the payload census is 506 tri-strips (version word `0x00000002`), 80 skeletons (`0x00010004`), and 506 skins (`0x00010002`), with 146 table-only sort updaters. Every skeleton block has flags `3`; every shape block has flags `4`; every skin block has flags `2`. All 1,092 SQLE option words are zero. Every ordered inner payload ends exactly at its outer block length, and every pack's final payload ends at EOF. Thus the encoded, points and curves branches above are established from September instructions; there are no instances of those branches in this complete file census.

### DMB parsing example

This C# sample parses a real DMB file through its final string, including the table block and variable texture, shader, matrix, and string sections. The separate `.dmp` stream follows the ordered grammar above. The sample rejects invalid references and out-of-file reads; the client's error recovery can instead clear a pointer as described above.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] d = File.ReadAllBytes(args[0]);
void Need(int at, int n) { if (at < 0 || n < 0 || at > d.Length - n) throw new InvalidDataException(); }
uint U(int at) { Need(at, 4); return BinaryPrimitives.ReadUInt32LittleEndian(d.AsSpan(at, 4)); }
int C(int at) => checked((int)U(at));
int Max(int countAt, int capacityAt) => Math.Max(C(countAt), C(capacityAt));
int Align(int value, int alignment) => checked((value + alignment - 1) & -alignment);
int Product(uint a, uint b, uint c = 1) => checked((int)((ulong)a * b * c));
Need(0, 0xBC);
if (d[0] != (byte)'D' || d[1] != (byte)'M' || d[2] != (byte)'B' || d[3] != 0)
    throw new InvalidDataException("not a DMB model stream");

int p = 0xC0, matrixTable = -1;
void Table(int count, bool matrices = false) { if (matrices) matrixTable = p; Need(p, checked(count * 4)); p += count * 4; }
int textures = C(0x34), textureSlots = Max(0x34, 0x38);
int shaders = Max(0x44, 0x48), updaters = Max(0x54, 0x58);
int shapes = Max(0x68, 0x6C), aux = Max(0x78, 0x7C);
int tags = Max(0x8C, 0x90), files = Max(0xA0, 0xA4);
Table(textureSlots); Table(textureSlots); Table(shaders); Table(shaders); Table(updaters); Table(updaters);
Table(shapes); Table(shapes, matrices: true); Table(shapes); Table(aux); Table(aux);
Table(tags); Table(tags); Table(tags); Table(files); Table(files); Table(files);
Table(shapes); Table(shapes); Table(Math.Max(C(0x6C), C(0xB4)));
p = Align(p, 16);
for (int i = 0; i < textures; i++) {
    Need(p, 0x24); uint imageMarker = U(p + 0x1C); p += 0x24;
    if (imageMarker == uint.MaxValue) continue;
    int image = p; Need(p, 0x3C); uint pixelRef = U(image + 0x28); p += 0x3C;
    if (pixelRef == 0xEFBEDDBA) p = checked(Align(p, 16) + Product(U(image + 0x1C), U(image + 0x20), U(image + 0x24)));
    else if (pixelRef != uint.MaxValue && pixelRef >= (uint)i) throw new InvalidDataException("bad image reference");
    if (U(image + 0x38) != uint.MaxValue) { p = Align(p, 16); p = checked(p + Product(U(image + 0x30), U(image + 0x34))); }
    Need(p, 0);
}
p = Align(p, 16);
for (int i = 0; i < shaders; i++) {
    int size = U(p) switch { 0xF0001u => 0x180, 0xF0002u => 0x16C, 0xF0005u => 0x6C, _ => throw new InvalidDataException("unknown shader type") };
    Need(p, size); p += size;
}
p = Align(p, 16);
for (int i = 0; i < shapes; i++) if (U(matrixTable + i * 4) == 0xEFBEDDBA) { Need(p, 0x40); p += 0x40; }
p = Align(p, 16);
void SkipStrings(int count) { for (int i = 0; i < count; i++) { int end = Array.IndexOf(d, (byte)0, p); if (end < 0) throw new InvalidDataException("unterminated string"); p = Align(end + 1, 4); Need(p, 0); } }
SkipStrings(C(0x8C)); SkipStrings(C(0xA0));
if (p != d.Length) throw new InvalidDataException($"unparsed bytes at 0x{p:X}");
Console.WriteLine($"DMB parsed through 0x{p:X} of 0x{d.Length:X} bytes");
```
## Readers

<!-- xidats:generated:begin readers -->
- `0x102859A0`
- `0x102859F0`
- `0x10287D60`
- `0x10287FB0`
- `0x102886D0`
- `0x10288950`
- `0x10288BB0`
- `0x10288C20`
- `0x10288DC0`
- `0x10288E00`
- `0x10288E60`
- `0x10288FF0`
- `0x102894E0`
- `0x10279AB0`
- `0x10279BA0`
- `0x10288680`
- `0x10288B70`
- `0x1028A0F0`
- `0x10292490`
- `0x10299B30`
- `0x10299C30`
- `0x10299D60`
- `0x10299E40`
- `0x10299EE0`
- `0x1029AA80`
- `0x1029ABD0`
- `0x1029ADF0`
- `0x1029AF20`
<!-- xidats:generated:end readers -->

- `0x102859A0` opens a candidate file, calls `0x102859F0` to validate its 16-byte header, and closes it.
- `0x102859F0` reads that header and checks the `DMB\0` signature, optionally byte-swapping the word at `+0x04`.
- `0x10287D60` reads the DMB file and its `.dmp` companion, then passes both buffers to the model resolver.
- `0x10287FB0` validates the DMB buffer, lays out the runtime tables, and sequences the table and payload readers.
- `0x102886D0` reads `numTextures` 0x24-byte texture records, optional 0x3C-byte image headers, pixel data, and CLUT data.
- `0x10288950` reads the shader stream using the maximum of `numShaders` and `numPreallocShaders`, dispatches the three recognized shader record types, and resolves their texture references.
- `0x10288BB0` fills sentinel matrix slots with pointers to 0x40-byte matrix records.
- `0x10288C20` reads NUL-terminated tag strings and file-name strings, padding each to a four-byte boundary.
- `0x10288DC0` clears auxiliary entries and resets `numAux`.
- `0x10288E00` clears scene-index and shape-index entries, then resets `numSceneIndices`.
- `0x10288E60` reads each shape's DMP block and uses the shader-index table while building shape data.
- `0x10288FF0` reads updater DMP blocks and builds updater objects; `_sort` records use tables without consuming a DMP block.
- `0x102894E0` resolves packed skeleton references in matrix-table entries for skeleton updaters.
- `0x10279AB0` finds the first tag string matching an object type and index, returning `untitled` when absent.
- `0x10279BA0` performs the corresponding file-name lookup that selects whether an updater consumes a pack block.
- `0x10288680` rounds stream cursors upward to a 16-byte boundary, including before inline pixels.
- `0x10288B70` resolves a shader's texture index, returning null for the sentinel or an invalid index.
- `0x1028A0F0` copies numeric runs, optionally decodes their bytes, and advances the source cursor.
- `0x10292490` applies the keyed XOR and nibble exchange used by encoded SQLE reads.
- `0x10299B30` checks the shape SQLE envelope and dispatches by its unencoded type word.
- `0x10299C30` reads tri-strip attributes, indices, and the version-dependent final word.
- `0x10299D60` reads the shared vertex count and variable attribute runs.
- `0x10299E40` reads points after skipping their fixed 0x50-byte section.
- `0x10299EE0` reads curves without that skip, followed by their two words and value run.
- `0x1029AA80` checks the skin envelope and extracts the binary/version word.
- `0x1029ABD0` reads version-two skin clusters, IDs, and weights.
- `0x1029ADF0` checks the skeleton envelope and extracts its binary/version word.
- `0x1029AF20` reads version-four bones, decodes the bone run if requested, and links parent bones.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 31104 | `ROM/63/0.DAT` | 1064488 | unknown |
| 31106 | `ROM/63/2.DAT` | 1113092 | unknown |
| 31108 | `ROM/63/4.DAT` | 2219404 | unknown |
| 31110 | `ROM/63/6.DAT` | 2219404 | unknown |
| 31112 | `ROM/63/8.DAT` | 2220484 | unknown |
| 31114 | `ROM/63/10.DAT` | 2221572 | unknown |
| 31116 | `ROM/63/12.DAT` | 2220448 | unknown |
| 31118 | `ROM/63/14.DAT` | 2220480 | unknown |
| 31120 | `ROM/63/16.DAT` | 2219404 | unknown |
| 31122 | `ROM/63/18.DAT` | 2219404 | unknown |
| 31124 | `ROM/63/20.DAT` | 1077516 | unknown |
| 31126 | `ROM/63/22.DAT` | 1063564 | unknown |
| 31128 | `ROM/63/24.DAT` | 2272656 | unknown |
| 31130 | `ROM/63/26.DAT` | 2256272 | unknown |
| 31132 | `ROM/63/28.DAT` | 2273732 | unknown |
| 31134 | `ROM/63/30.DAT` | 2258424 | unknown |
| 31136 | `ROM/63/32.DAT` | 2257328 | unknown |
| 31138 | `ROM/63/34.DAT` | 2256252 | unknown |
| 31140 | `ROM/63/36.DAT` | 2219632 | unknown |
| 31142 | `ROM/63/38.DAT` | 2258448 | unknown |
| 31144 | `ROM/63/40.DAT` | 1339164 | unknown |
| 31146 | `ROM/63/42.DAT` | 1326120 | unknown |
| 31148 | `ROM/63/44.DAT` | 2251404 | unknown |
| 31150 | `ROM/63/46.DAT` | 2251404 | unknown |
| 31152 | `ROM/63/48.DAT` | 2214548 | unknown |
| 31154 | `ROM/63/50.DAT` | 2214548 | unknown |
| 31156 | `ROM/63/52.DAT` | 2214540 | unknown |
| 31158 | `ROM/63/54.DAT` | 2214540 | unknown |
| 31160 | `ROM/63/56.DAT` | 2214540 | unknown |
| 31162 | `ROM/63/58.DAT` | 2214540 | unknown |
| 31164 | `ROM/63/60.DAT` | 3163812 | unknown |
| 31166 | `ROM/63/62.DAT` | 3430740 | unknown |
| 31168 | `ROM/63/64.DAT` | 2256484 | unknown |
| 31170 | `ROM/63/66.DAT` | 2220660 | unknown |
| 31172 | `ROM/63/68.DAT` | 2256388 | unknown |
| 31174 | `ROM/63/70.DAT` | 2256348 | unknown |
| 31176 | `ROM/63/72.DAT` | 2219372 | unknown |
| 31178 | `ROM/63/74.DAT` | 2256268 | unknown |
| 31180 | `ROM/63/76.DAT` | 2219404 | unknown |
| 31182 | `ROM/63/78.DAT` | 2256268 | unknown |
| 31184 | `ROM/63/80.DAT` | 3179212 | unknown |
| 31186 | `ROM/63/82.DAT` | 1352764 | unknown |
| 31188 | `ROM/63/84.DAT` | 2256268 | unknown |
| 31190 | `ROM/63/86.DAT` | 2256268 | unknown |
| 31192 | `ROM/63/88.DAT` | 2219388 | unknown |
| 31194 | `ROM/63/90.DAT` | 2305584 | unknown |
| 31196 | `ROM/63/92.DAT` | 2206180 | unknown |
| 31198 | `ROM/63/94.DAT` | 2209660 | unknown |
| 31200 | `ROM/63/96.DAT` | 2257372 | unknown |
| 31202 | `ROM/63/98.DAT` | 2483896 | unknown |

30 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 9f4cb1bae6a3ea301cf71eafc17d5b37f3f5329885fb9871c6d00ce73de3939f -->
