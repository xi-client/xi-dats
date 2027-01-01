# Zone layout and terrain collision (chunk type 0x1C)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 602 files under 656 file IDs, from 100 to 84631 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 151488 to 15495456 bytes |
| **Chunks** | 618 |
<!-- xidats:generated:end info -->

## What it is

This chunk places [scenery models](Chunk_2E.md) and supplies the terrain collision used for movement and ground tests. It also groups visible objects and assigns their [lighting environments](Chunk_2F.md). The client prepares it with its [zone resource](ZoneData.md). A quadtree divides space into four children per node, allowing whole groups of scenery to be skipped outside the view.

## Layout

Integers are little-endian; `float` means IEEE 754 binary32.

Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct LayoutHeader { // 32 bytes
    uint8_t storagePrefix[3]; // +0x00
    uint8_t version; // +0x03
    uint8_t placementCount[3]; // +0x04
    uint8_t scrambleKey; // +0x07
    uint32_t collisionOffset; // +0x08
    uint8_t gridFactors[4]; // +0x0C
    uint32_t elementLayout; // +0x10
    uint32_t groupsOffset; // +0x14
    uint32_t lightsOffset; // +0x18
    uint8_t layerCode; // +0x1C
    uint8_t searchFlags; // +0x1D
    uint8_t padding[2]; // +0x1E
};
struct Placement { // 100 bytes
    char name[16]; // +0x00
    float position[3]; // +0x10
    float rotation[3]; // +0x1C
    float scale[3]; // +0x28
    char groupKey[4]; // +0x34
    float innerLod; // +0x38
    float outerLod; // +0x3C
    float cull; // +0x40
    uint8_t storedHead; // +0x44
    uint8_t storedMiddle; // +0x45
    uint8_t flags; // +0x46
    uint8_t storedTail; // +0x47
    uint32_t entries; // +0x48
    char areaKey[4]; // +0x4C
    uint32_t recordKey; // +0x50
    uint32_t lightIndices[4]; // +0x54
};
struct GroupTableHeader { // 4 bytes
    int32_t groupCount; // +0x00
};
struct GroupHeader { // 4 bytes
    int32_t count; // +0x00
};
struct PlacementIndex { // 4 bytes
    uint32_t index; // +0x00
};
struct TreeNode { // 120 bytes
    float corners[24]; // +0x00
    uint32_t listOffset; // +0x60
    int32_t count; // +0x64
    uint32_t children[4]; // +0x68
};
struct RenderEntryList { // 4 bytes
    int32_t count; // +0x00
};
struct LightEntry { // 76 bytes
    char key[4]; // +0x00
    uint32_t runtimeSlot; // +0x04
    uint8_t carried[68]; // +0x08
};
struct CollisionSection { // 28 bytes
    int32_t meshCount; // +0x00
    uint32_t meshesOffset; // +0x04
    int32_t cellNodeCount; // +0x08
    uint32_t cellNodesOffset; // +0x0C
    uint32_t cellHeadsOffset; // +0x10
    uint32_t instancesOffset; // +0x14
    int32_t instanceCount; // +0x18
};
struct CollisionMesh { // 16 bytes
    uint32_t verticesOffset; // +0x00
    uint32_t normalsOffset; // +0x04
    uint32_t trianglesOffset; // +0x08
    int16_t triangleCount; // +0x0C
    uint16_t metadataMode; // +0x0E
};
struct CollisionVector { // 12 bytes
    float xyz[3]; // +0x00
};
struct CollisionTriangle { // 8 bytes
    uint16_t vertex0Material; // +0x00
    uint16_t vertex1Flags; // +0x02
    uint16_t vertex2Flags; // +0x04
    uint16_t normalMaterial; // +0x06
};
struct CollisionInstance { // 192 bytes
    float transform[16]; // +0x00
    float inverse[16]; // +0x40
    float normalMatrix[9]; // +0x80
    uint32_t flags; // +0xA4
    uint32_t entries; // +0xA8
    uint8_t lights[4]; // +0xAC
    char areaKey[4]; // +0xB0
    float minY; // +0xB4
    float maxY; // +0xB8
    char filterKey[4]; // +0xBC
};
struct CollisionCell { // 4 bytes
    uint32_t header; // +0x00
};
struct CollisionPair { // 8 bytes
    uint32_t instanceOffset; // +0x00
    uint32_t meshOffset; // +0x04
};
struct CollisionLink { // 4 bytes
    uint32_t offset; // +0x00
};
#pragma pack(pop)
```

The header is followed by `placementCount` placements. A placement is 84 bytes up to version 8 (no light indices), 92 bytes in version 9 and 100 bytes from version 14 on. The groups start right after the last placement. From version 21 onward, the group stream starts with a signed group count, then that many `GroupHeader` and `PlacementIndex` runs. Earlier versions take the group count from `elementLayout`, without the leading count word. Tree children and leaf lists use payload-relative byte offsets. Leaf indices select placements, not models. The light table has 256 entries when present. All offsets below are relative to the same payload base.

In version 27 everything after the first 8 bytes is scrambled; see [Unscrambling](#unscrambling). The structures describe the plain data.

Each collision mesh stores its header, vertices, normals, then triangles. Vertex count is `(normalsOffset - verticesOffset) / 12`; normal count is `(trianglesOffset - normalsOffset) / 12`. The next mesh begins at `trianglesOffset + 8 * triangleCount`. The instance array has 192-byte records from version 26 onward; versions 23 and 24 store 112-byte records. A cell is its four-byte header, `header & 0x7FF` pairs, then a four-byte trailing link. The next cell begins after that link. The cell-head table has `(X1 * X2 / 4) * (Z1 * Z2 / 4)` four-byte entries, indexed as `z * (X1 * X2 / 4) + x`. Each head is zero or a payload-relative cell offset; stored trailing links are zero.

## Fields

The numbers cover all 667 layouts in 647 DAT files, after unscrambling: 1,128,251 placements, 495,497 tree nodes, 1,247,477 collision meshes, 17,340,197 triangles, 5,707,006 collision cells. Values for collision instances cover the 1,079,584 records of versions 26 and 27. One very old test layout (version 9, `ROM/0/116.DAT`, which no file ID points to) has a damaged group list.

### LayoutHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `storagePrefix` | `uint8_t[3]` | Up to version 26: signature. Version 27: where the scrambled data ends, as a 24-bit little-endian byte offset. | Up to version 26: ASCII `MZB`; version 27: 65792 to 8269520 bytes, followed by 0 to 12 alignment bytes in multiples of 4. |
| 0x03 | `version` | `uint8_t` | Storage and layout version. | Version counts below. |
| 0x04 | `placementCount` | `uint8_t[3]` | Unsigned 24-bit little-endian placement count. | 1 to 15556 placements |
| 0x07 | `scrambleKey` | `uint8_t` | Version 27: key that undoes the scrambling; see [Unscrambling](#unscrambling). Older versions: not used. | 0 to 254 |
| 0x08 | `collisionOffset` | `uint32_t` | Payload-relative byte offset of CollisionSection; 0 means absent. | 0 to 2147024 bytes, multiples of 4 |
| 0x0C | `gridFactors` | `uint8_t[4]` | X1, Z1, X2, Z2; world extents are X1×X2 and Z1×Z2. | X1: 2, 4, 5, 6, 8, 10, 12, 14, 15, 16, 18, 20, 21, 22, 23, 24, 25, 26, 28, 29, 30, 32, 34, 35, 36, 37, 38, 40, 42, 44, 45, 46, 48, 50, 52, 58, 60, 65, 70, 80, 100<br>Z1: 2, 4, 5, 6, 8, 10, 12, 14, 16, 18, 20, 21, 22, 23, 24, 25, 26, 28, 30, 31, 32, 34, 35, 36, 38, 40, 42, 44, 45, 46, 47, 48, 49, 50, 52, 60, 65, 76, 80, 100<br>X2: 20, 40, 80, 160<br>Z2: 20, 40, 80, 160 |
| 0x10 | `elementLayout` | `uint32_t` | Version at least 21: root TreeNode offset in payload bytes; earlier: number of groups. | Version 21 and up: 148 to 1691196 bytes, multiples of 4. Older versions: 0, 1, 2 or 67 groups |
| 0x14 | `groupsOffset` | `uint32_t` | Payload-relative group stream offset, immediately after placements. | 116 to 1555632 bytes, multiples of 4 |
| 0x18 | `lightsOffset` | `uint32_t` | Payload-relative offset of 256 LightEntry records; 0 means absent. | 920 to 2127568 bytes, multiples of 4 |
| 0x1C | `layerCode` | `uint8_t` | Runtime layer type minus one; 0 builds the collision grid; 2 selects an animated-path layer. | Layer-code table below. |
| 0x1D | `searchFlags` | `uint8_t` | Collision search options; bits below. | Bit flags: each number is the sum of the masks of the bits that are on. Bits below; for example, `12 = 0x04 + 0x08` enables both wider searches. |
| 0x1E | `padding` | `uint8_t[2]` | Two zero bytes; purpose unknown. | Always 0 |

| Value | Meaning | Records |
|---|---|---|
| 0 | Ordinary layer; builds the base collision grid. | 650 |
| 1 | Layer without the base-grid or animated-path behavior. | 0 |
| 2 | Layer transformed along an animated path. | 17 |
| 3 to 255 | Layer without the base-grid or animated-path behavior. | 0 |

version

| Value | Meaning | Records |
|---|---|---|
| 5 | Plain; 84-byte placements, group count in the header. | 6 |
| 6 | Plain; 84-byte placements, group count in the header. | 5 |
| 8 | Plain; 84-byte placements, group count in the header. | 14 |
| 9 | Plain; 92-byte placements with two light-index words, group count in the header. | 4 |
| 14 | Plain; 100-byte placements, group count in the header. | 4 |
| 17 | Plain; 100-byte placements, group count in the header. | 1 |
| 18 | Plain; 100-byte placements, group count in the header. | 2 |
| 20 | Plain; 100-byte placements, group count in the header. | 1 |
| 23 | Plain; group stream begins with its count; 112-byte collision instances. | 2 |
| 24 | Plain; group stream begins with its count; 112-byte collision instances. | 5 |
| 26 | Plain; 192-byte collision instances. | 14 |
| 27 | Same layout as 26, scrambled. | 609 |

Collision searchFlags

| Bit | Mask | Meaning | Layouts with it set |
|---|---|---|---|
| 0 | 0x01 | Stored, without an effect on searches. | Copied to collision-search state +0x34138; purpose unknown. |
| 2 | 0x04 | Search a wider area in collision checks. | 3 |
| 3 | 0x08 | Search a wider area in line checks. | 2 |
| 4 | 0x10 | Stored, without an effect on searches. | Copied to collision-search state +0x3413B; purpose unknown. |
| 1, 5..7 | 0xE2 | Never set, not used by the client. | Purpose unknown; clear in surveyed layouts. |

### Placement

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `name` | `char[16]` | 16-byte model name; selects near/medium/far resources. | 29,489 different names; ASCII, 16 bytes, space padded |
| 0x10 | `position` | `float[3]` | XYZ world translation, in scene units. | X: -6000 to 5840<br>Y: -1033.07 to 521<br>Z: -9932912 to 3240<br>One placement sits at Z -9.93 million; all others are within 6,000 |
| 0x1C | `rotation` | `float[3]` | Euler X, Y, Z rotation angles in radians, applied in that order. | 0 to 6.28319 (0 to 360 degrees) on each axis. Two old files go further: Y up to 6.28319, Z up to 6.28319 |
| 0x28 | `scale` | `float[3]` | Dimensionless XYZ scale factors; negative X×Z reverses triangle winding. | X: -6.36497 to 40<br>Y: -1.1 to 40<br>Z: -23.1125 to 100 |
| 0x34 | `groupKey` | `char[4]` | Four-letter key. Placements with the same key are drawn and switched as a group, such as the parts of a door. | 4,245 different keys; four zero bytes = none |
| 0x38 | `innerLod` | `float` | Inner level-of-detail distance, in scene units; squared at load. | 0 to 1210 scene units; 10 is the most common |
| 0x3C | `outerLod` | `float` | Outer level-of-detail distance candidate, in scene units; max(innerLod, outerLod) is squared at load. | 0 to 1200 scene units |
| 0x40 | `cull` | `float` | Cull distance in scene units before zone scaling; squared at load and used when placement flag bit 0 is set. | 0 to 1120 scene units |
| 0x44 | `storedHead` | `uint8_t` | Copied to placement node +0x09; purpose unknown. | 0 to 255; 0 in 1,045,804 |
| 0x45 | `storedMiddle` | `uint8_t` | Copied to placement node +0x0A; purpose unknown. | 0 (593,959)<br>1 (53,326)<br>2 (480,967) |
| 0x46 | `flags` | `uint8_t` | Placement draw options; bits below. | Bit flags: each number is the sum of the masks of the bits that are on. Bits below; `7 = 0x01 + 0x02 + 0x04`. |
| 0x47 | `storedTail` | `uint8_t` | Copied to placement node +0x0D; purpose unknown. | 0 (193,671)<br>1 (934,581) |
| 0x48 | `entries` | `uint32_t` | Payload-relative RenderEntryList offset; 0 means absent. | 0 to 1685416 bytes, multiples of 4 |
| 0x4C | `areaKey` | `char[4]` | Four-letter key of the [lighting and weather area](Chunk_2F.md) that lights this object; none = the zone's normal one. | none (928,884), `0\0\0\0` (82), `ent4` (1), `ev01` (163,961), `ev02` (4,356), `ev03` (201), `ev04` (1), `ev10` (17,400), `evc1` (1), `ex02` (5), `subl` (13,359) |
| 0x50 | `recordKey` | `uint32_t` | Placement key compared with the current submap and used by keyed lookup. | 0 to 999; 0 = none |
| 0x54 | `lightIndices` | `uint32_t[4]` | Four 1-based indices into the layout’s LightEntry array; 0 means no light. | Light 1: 0 to 251<br>Light 2: 0 to 8738<br>Light 3: 0 to 8738<br>Light 4: 0 to 8738<br>Versions below 18 force all four runtime indices to zero, regardless of these file words |

Placement flags and names

| Bit | Mask | Meaning | Placements with it set |
|---|---|---|---|
| 0 | 0x01 | Use the placement’s distance factor in the cull test. | 746,697 |
| 1 | 0x02 | No effect in the placement setup path. | Purpose unknown; placement setup extracts bits 0 and 2 only. |
| 2 | 0x04 | Queue this placement for deferred drawing. | 400 |
| 3..7 | 0xF8 | Never set, not used by the client. | Purpose unknown; placement setup extracts bits 0 and 2 only. |

Level of detail (LOD) chooses a near, medium, or far model according to camera distance. A final nonblank `h`, `m`, or `l` in a name selects its variant family. The client tries the original name, then the medium, high, and low variants. A leading underscore enables alpha testing. A leading `#` selects clamp texture addressing without alpha testing. Other names use wrap addressing without alpha testing. Group keys whose first byte is `_` or `@` collect up to four drawable members per post-pass group.

### GroupTableHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `groupCount` | `int32_t` | Number of following group-count/index runs; version 21 onward. | 0 to 213 groups |

### GroupHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `count` | `int32_t` | Number of following placement indices. | 1 to 8996 placements |

### PlacementIndex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `index` | `uint32_t` | Zero-based index into the placement array. | 0 to one less than `placementCount` |

### TreeNode

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `corners` | `float[24]` | Eight world-space XYZ corners for visibility testing. | X: -6080 to 5920<br>Y: -1072.72 to 581<br>Z: -9932924 to 3360 |
| 0x60 | `listOffset` | `uint32_t` | Payload-relative offset of a leaf’s placement-index array; 0 selects an interior node. | 0 to 2127564 bytes, multiples of 4; 279,930 leaves and 215,567 inner nodes |
| 0x64 | `count` | `int32_t` | Number of placement indices for a leaf. | 0 to 328 placements |
| 0x68 | `children` | `uint32_t[4]` | Four payload-relative child offsets for an interior node; 0 means no child. | 0 to 2065216 bytes, multiples of 4; trees are up to 7 levels deep |

### RenderEntryList

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `count` | `int32_t` | Number of following PlacementIndex records. | 0 to 1065353216 placements |

### LightEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `key` | `char[4]` | Four-letter name of a light in the zone; zero = empty slot. | 7,742 different keys; four zero bytes = none |
| 0x04 | `runtimeSlot` | `uint32_t` | Replaced by the claimed light-pool entry pointer during loading. | Always 0 in the files |
| 0x08 | `carried` | `uint8_t[68]` | 68 opaque bytes carried inside each 76-byte record; purpose unknown. | Always 0 |

### CollisionSection

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `meshCount` | `int32_t` | Number of variable collision mesh blocks. | 7 to 25068 meshes |
| 0x04 | `meshesOffset` | `uint32_t` | Payload-relative byte offset of the first CollisionMesh. | 20408 to 2147056 bytes, multiples of 8 |
| 0x08 | `cellNodeCount` | `int32_t` | Number of sequential variable-length collision cell nodes. | 0 to 124103 cells |
| 0x0C | `cellNodesOffset` | `uint32_t` | Payload-relative byte offset of the first CollisionCell. | 21472 to 6849448 bytes, multiples of 4 |
| 0x10 | `cellHeadsOffset` | `uint32_t` | Payload-relative byte offset of the grid’s uint32_t cell-head table. | 21512 to 7631112 bytes, multiples of 4 |
| 0x14 | `instancesOffset` | `uint32_t` | Payload-relative byte offset of CollisionInstance records. | 21280 to 5921716 bytes, multiples of 4 |
| 0x18 | `instanceCount` | `int32_t` | Number of collision instances. | 1 to 15556 instances |

### CollisionMesh

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `verticesOffset` | `uint32_t` | Payload-relative byte offset of XYZ vertex triples. | Always 16 bytes after the start of this record |
| 0x04 | `normalsOffset` | `uint32_t` | Payload-relative byte offset of XYZ normal triples. | `verticesOffset` + 12 per vertex; 3 to 2462 vertices |
| 0x08 | `trianglesOffset` | `uint32_t` | Payload-relative byte offset of CollisionTriangle records. | `normalsOffset` + 12 per normal; 1 to 4157 normals |
| 0x0C | `triangleCount` | `int16_t` | Number of 8-byte triangle records. | 1 to 4659 triangles |
| 0x0E | `metadataMode` | `uint16_t` | 0 ignores per-triangle filter metadata; nonzero enables that filtering. | 0 (1,090,136)<br>1 (157,341) |

### CollisionVector

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `xyz` | `float[3]` | XYZ vertex position in model units, or a dimensionless normal. | Vertices: X -114 to 121.04, Y -129.182 to 120, Z -124 to 112.8<br>Normals: -1 to 1 per axis; 3 normals in one old file are not a number |

### CollisionTriangle

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `vertex0Material` | `uint16_t` | Low 15 bits: vertex 0 index. Bit 15: material bit 0. | Index: 0 to one less than the vertex count |
| 0x02 | `vertex1Flags` | `uint16_t` | Low 14 bits: vertex 1 index. Bit 14: zero-length edge. Bit 15: material bit 1. | Index: 0 to one less than the vertex count; bit 14 never set |
| 0x04 | `vertex2Flags` | `uint16_t` | Low 14 bits: vertex 2 index. Bit 14: exclude from filtered world trace. Bit 15: material bit 2. | Index: 0 to one less than the vertex count; bit 14 set in 245,198 |
| 0x06 | `normalMaterial` | `uint16_t` | Low 15 bits: normal index. Bit 15: material bit 3. | Index: 0 to one less than the normal count |

Collision triangle flags

All masked triangle indices address their corresponding vertex or normal arrays. Material combines the high bits as `(word0 >> 15) | ((word1 >> 15) << 1) | ((word2 >> 15) << 2) | ((word3 >> 15) << 3)`. The zero-edge flag is clear in all 17,340,197 stored triangles; the loader recomputes it from the vertex positions. The filtered-trace exclusion bit is set in 245,198 triangles.

| Material | Meaning | Triangles |
|---|---|---|
| 0 | No special footsteps. | 2,995,191 |
| 1 | Own footstep sound and effect. | 836,376 |
| 2 | Own footstep sound and effect. | 747,097 |
| 3 | Own footstep sound and effect, and footprints. | 153,605 |
| 4 | Own footstep sound and effect, and footprints. | 299,647 |
| 5 | Own footstep sound and effect. | 9,221,606 |
| 6 | Own footstep sound and effect. | 765,990 |
| 7 | Own footstep sound and effect. | 2,024,637 |
| 8 | Own footstep sound and effect, and footprints. | 35,929 |
| 9 | Water: footsteps, footprints off, water effects. | 260,119 |
| 10 | Select ground sound/effect key character `:`; no footprints or water-entry effect. | 0 |
| 11 | Select ground sound/effect key character `;`; no footprints or water-entry effect. | 0 |
| 12 | Select ground sound/effect key character `<`; no footprints or water-entry effect. | 0 |
| 13 | Select ground sound/effect key character `=`; no footprints or water-entry effect. | 0 |
| 14 | Select ground sound/effect key character `>`; no footprints or water-entry effect. | 0 |
| 15 | Select ground sound/effect key character `?`; no footprints or water-entry effect. | 0 |

The material is a four-bit number, not independent surface flags. For example, 9 means water; it does not combine the behaviors of materials 1 and 8. Sound keys begin with `0`, then the ground character, then the model footstep variant and size. Effect keys use the same ground character; footprint markers are limited to materials 3, 4, and 8.

### CollisionInstance

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `transform` | `float[16]` | Row-major 4×4 model-to-world matrix; translation uses scene units, other entries are dimensionless. | Translation: X -1200 to 1340, Y -1033.07 to 521, Z -9932912 to 1202.11<br>The last column is always 0, 0, 0, 1 |
| 0x40 | `inverse` | `float[16]` | Row-major 4×4 world-to-model matrix; translation uses model units, other entries are dimensionless. | The inverse of `transform`; always finite |
| 0x80 | `normalMatrix` | `float[9]` | Row-major 3×3 dimensionless matrix for transforming collision normals. | Always finite |
| 0xA4 | `flags` | `uint32_t` | Packed winding, box, indoor, map cell ID, water-height, and remap fields; bit layout below. | See the bit table below |
| 0xA8 | `entries` | `uint32_t` | Payload-relative RenderEntryList offset; 0 means absent. | 0 to 1685416 bytes, multiples of 4 |
| 0xAC | `lights` | `uint8_t[4]` | Four 1-based light-table indices; 0 means no light; remapped to pool indices at load. | Light 1: 0 to 251<br>Light 2: 0 to 251<br>Light 3: 0 to 221<br>Light 4: 0 to 211 |
| 0xB0 | `areaKey` | `char[4]` | Four-byte lighting/fog area key. | none (880,217), `0\0\0\0` (82), `ent4` (1), `ev01` (163,961), `ev02` (4,356), `ev03` (201), `ev04` (1), `ev10` (17,400), `evc1` (1), `ex02` (5), `subl` (13,359) |
| 0xB4 | `minY` | `float` | Lower world-space Y bound, in scene units. | -1072.72 to 501 |
| 0xB8 | `maxY` | `float` | Upper world-space Y bound, in scene units. | -1023.75 to 581 |
| 0xBC | `filterKey` | `char[4]` | A query with this exclusion key skips the instance. | 262 different keys; four zero bytes = none |

The independent options in `CollisionInstance.flags` add their masks. The map-cell ID and water-height ranges are packed numbers instead; extract them before interpreting their values. A zero flags word has no options, map-cell ID 0, water height 0, and no remapped lights.

CollisionInstance flags

| Bit | Mask | Meaning | Instances with it set |
|---|---|---|---|
| 0 | 0x00000001 | Reverse winding. | 77,677 |
| 1 | 0x00000002 | Box-collision metadata bit. | 914,771 |
| 2 | 0x00000004 | Indoor. | 163,663 |
| 3 | 0x00000008 | Map cell ID bit 0. | 211,912 |
| 4 | 0x00000010 | Map cell ID bit 1. | 150,276 |
| 5 | 0x00000020 | Map cell ID bit 2. | 71,012 |
| 26 | 0x04000000 | Map cell ID bit 3. | 43,622 |
| 27 | 0x08000000 | Map cell ID bit 4. | 11,928 |
| 28 | 0x10000000 | Light slot 0 already remapped. | 0 |
| 29 | 0x20000000 | Light slot 1 already remapped. | 0 |
| 30 | 0x40000000 | Light slot 2 already remapped. | 0 |
| 31 | 0x80000000 | Light slot 3 already remapped. | 0 |

The five map cell ID bits form `(flags >> 3 & 7) | (flags >> 23 & 24)`. The client uses this ID for map coordinates and party markers; its range is 0 to 31.

Bits 6..25 hold a signed 20-bit water height in 1/256 scene units. Sign-extend that field before dividing by 256. Stored heights run from -418.203 to 102 scene units; 0 = none. Each nonzero light index is remapped through the claimed light-pool table, then its matching remap bit is set.

### CollisionCell

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `uint32_t` | Packed pair count, grid coordinates, and link flags; bit layout below. | See the bit table below |

`CollisionCell.header` packs counts and coordinates alongside three independent flags. Do not interpret its complete number as a mode. For example, the pair-count field value 1 means one following CollisionPair; bit 13 independently suppresses those pairs.

CollisionCell header

| Bits | Mask | Meaning | Values in the files |
|---|---|---|---|
| 0..10 | 0x000007FF | Pair count. | 1 to 71 pairs |
| 11 | 0x00000800 | Generated-object node marker. | 0 nodes set |
| 12 | 0x00001000 | Layer-file node marker set during insertion. | 0 stored nodes set |
| 13 | 0x00002000 | Skip this node’s pairs. | 0 nodes set |
| 14..22 | 0x007FC000 | Grid X coordinate. | 0 to 511 |
| 23..31 | 0xFF800000 | Grid Z coordinate. | 0 to 511 |

The grid is centered on world X=0, Z=0. Each cell is four scene units wide. World position `(x,z)` maps to `int((x + X1*X2/2)/4)` and `int((z + Z1*Z2/2)/4)` within the grid. Bit 12 marks a layer-file node; it does not mean the final node of a chain.

### CollisionPair

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `instanceOffset` | `uint32_t` | Payload-relative byte offset of a CollisionInstance. | Always the start of an instance record |
| 0x04 | `meshOffset` | `uint32_t` | Payload-relative byte offset of a CollisionMesh. | Always the start of a mesh record |

### CollisionLink

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset` | `uint32_t` | Cell-head offset into the payload; the trailing cell link becomes a runtime chain pointer. | 0 after every cell. In the grid, 0 = empty, otherwise the start of a cell |

## Reading it

1. Walk the container and take each chunk of type 0x1C.
2. Undo the scrambling if the version is 27.
3. Read the placements. Their size depends on the version (84, 92 or 100 bytes).
4. Follow the offsets in the header for groups, tree, lights and collision. Mask the triangle indices before using them.

### Unscrambling

Version 27 stores everything after the first 8 bytes scrambled. Older versions are plain. Two steps undo it:

1. **Invert runs.** Start with the table byte for `scrambleKey`. Each run is 16 to 23 bytes long, taken from bits 4 to 6 of the key. If the key is odd and the run ends before the end of the data, flip every bit in the run. Then add 1, 2, 3 ... to the key.
2. **Names.** XOR the 16 name bytes of every placement with `0x55`.

The decoding tables and steps were checked against the retail client and files. [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0) has the same table values and a similar decoder; we have not established whether this sample used it.

Save the sample as `reader.py` and run `python reader.py path/to/file.DAT`. It lists every placement with position, rotation and scale, then counts the collision triangles.

```python
import pathlib
import struct
import sys

def chunks(data):
    at = 0
    while at < len(data):
        word = struct.unpack_from("<I", data, at + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        if size < 16 or at + size > len(data):
            raise ValueError("bad chunk size")
        yield data[at:at+4], word & 127, data[at+16:at+size]
        at += size

KEYS = bytes.fromhex("""
    d0a07f987b5b99a20940c649459f1946587c49436ee5c10ba562712ea52591d2
    2d6a223d063958ee23e83952601a1f4ba294653951aa69afeb9dc4742a1a3a95
    74d2dd1624cb7008c8565fa2f05af7903863b593089e3fbfd6a4eddc5554053a
    cc16e704ab41f45cf3015cce90f790e849fb2c7751a1ebcc2d810c7beadc3af2
    6f18ebf0c22c299f3284466faa6f0ae618102d8fbd79ce2d4562adec03a2d5b6
    a9dd0745e68286ca271e29200321b966fef98e0635cc78790d96d9cd087785bf
    5d114a73e69e38190a338402accdaa81e6341e0ff0aab111051588c1b810ad8d
    8181bdec69409f0aa44849399120981ad0de9ade7f81f41542f426eda906e5e2
""")

def unscramble(payload):
    p = bytearray(payload)
    if p[3] < 27:
        return p
    size = int.from_bytes(p[0:3], "little") - 8
    key, at, step = KEYS[p[7]], 0, 0
    while at < size:
        run = (key >> 4 & 7) + 16
        if key & 1 and at + run < size:
            for i in range(8 + at, 8 + at + run):
                p[i] ^= 0xFF
        at += run
        step += 1
        key = key + step & 0xFF
    for n in range(int.from_bytes(p[4:7], "little")):
        for i in range(32 + 100 * n, 48 + 100 * n):
            p[i] ^= 0x55
    return p

for tag, kind, payload in chunks(pathlib.Path(sys.argv[1]).read_bytes()):
    if kind != 0x1C:
        continue
    p = unscramble(payload)
    version, count = p[3], int.from_bytes(p[4:7], "little")
    size = 84 if version <= 8 else 92 if version == 9 else 100
    print("version", version, count, "placements")
    for n in range(count):
        name, *place = struct.unpack_from("<16s9f", p, 32 + size * n)
        print("   ", name.decode("ascii", "replace"), [round(value, 3) for value in place])
    collision, = struct.unpack_from("<I", p, 8)
    if version < 23 or collision == 0:
        continue
    mesh_count, at = struct.unpack_from("<iI", p, collision)
    triangles = 0
    for _ in range(mesh_count):
        vertices, normals, first, n = struct.unpack_from("<3Ih", p, at)
        for i in range(n):
            a, b, c, normal = struct.unpack_from("<4H", p, first + 8 * i)
            corners = [struct.unpack_from("<3f", p, vertices + 12 * j) for j in (a & 0x7FFF, b & 0x3FFF, c & 0x3FFF)]
        triangles += n
        at = first + 8 * n
    print("   ", mesh_count, "collision meshes,", triangles, "triangles")
```

## Not known yet

Going by the values, versions 23 and 24 use 112-byte collision instances: a 4x4 transform at +0x00, a 3x3 normal matrix at +0x40, flag-like word at +0x64, optional counted placement-index-list offset at +0x68, and four zero bytes at +0x6C. The normal matrix is either row-normalized from the transform or all zero. The current client selects a 128-byte legacy stride, so its handling of these old files remains unresolved.

Going by the values, the 2,632 version-26 bytes comprise 2,456 zero bytes between typed blocks, 112 bytes of eight-byte exporter stamps, and 64 final zero alignment bytes. The gaps are 8 bytes after each of 279 tree nodes, 12 bytes before each tree block, and 4 bytes before each collision-mesh block. Each of the fourteen tails starts with `tshimono` or `nako\0\1\0\1`; eight tails have eight additional zero bytes.

- Terrain names for material values other than water; numeric footstep dispatch alone does not establish those names.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the dedicated zone-layout resource. |
| `0x10071EF0` | Copies the serialized payload. |
| `0x10178620` | Constructs the resource. |
| `0x10178670` | Prepares layouts except resources named fune. |
| `0x1017AAF0` | Builds placements, transforms, groups, the visibility tree, lights, and collision state. |
| `0x1017C640` | Finds the model set named by one placement. |
| `0x1017C6A0` | Resolves near/medium/far model variants and name-based alpha modes. |
| `0x1017C5F0` | Resolves counted placement-index lists. |
| `0x1017DEE0` | Turns tree offsets and placement indices into runtime references. |
| `0x1017DF70` | Culls tree bounds and draws or queues visible placements. |
| `0x10183270` | Tests the eight bounding corners against the view. |
| `0x1017BD90` | Claims light-pool entries from the 256-entry table. |
| `0x10179DE0` | Finds or allocates a light-pool slot for a key. |
| `0x1017BD50` | Releases claimed layout-light references. |
| `0x1017C010` | Builds post-pass groups from placement group keys. |
| `0x10188240` | Collects environment-area keys from placements. |
| `0x10188370` | Connects placements to their lighting/fog area objects. |
| `0x1017BCA0` | Finds a placement by its record key. |
| `0x1017BCF0` | Sets placement draw states using group and submap keys. |
| `0x1017CBD0` | Walks visible scenery for the main zone draw pass. |
| `0x1017E080` | Draws a visible placement and reads its lights and model state. |
| `0x1017F4E0` | Applies LOD distance, culling, area lighting, and CPU projection. |
| `0x10185460` | Draws one placement in a fog post-pass. |
| `0x10169610` | Builds the first terrain collision grid and relocates collision structures. |
| `0x101692A0` | Relocates and inserts collision nodes from an additional layer. |
| `0x10169060` | Removes a layer’s collision nodes from the grid. |
| `0x1016C890` | Reads instances, triangle indices, normals, and material/surface flags during terrain intersection. |
| `0x1016EC40` | Builds transformed collision candidates for terrain traces. |
| `0x1016E310` | Builds collision candidates for an alternate terrain trace. |
| `0x10169B30` | Draws collision-grid debug geometry; no caller. |
| `0x10182890` | Reads the five-bit map cell ID at a world position. |
| `0x101F8D10` | Uses that ID to find map grid coordinates. |
| `0x101F95D0` | Filters party markers by that map cell ID. |
| `0x100D4CB0` | Uses terrain materials for footsteps, footprint markers, and water effects. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 100–536 (437 files) | `ROM/0/28.DAT` to `ROM/2/70.DAT` | 151488 to 15495456 |
| 538–582 (45 files) | `ROM/2/72.DAT` to `ROM/2/111.DAT` | 341184 to 1506608 |
| 584–591 (8 files) | `ROM/2/113.DAT` to `ROM/2/119.DAT` | 653904 to 1350496 |
| 593–599 (7 files) | `ROM/2/121.DAT` to `ROM/0/40.DAT` | 654352 to 1299696 |
| 604–619 (16 files) | `ROM/0/40.DAT` to `ROM2/16/2.DAT` | 369152 to 7184656 |
| 622–646 (25 files) | `ROM2/21/115.DAT` to `ROM3/3/83.DAT` | 428384 to 10780304 |
| 651–654 (4 files) | `ROM3/7/49.DAT` to `ROM3/7/52.DAT` | 1662512 to 2263968 |
| 659–671 (13 files) | `ROM4/5/7.DAT` to `ROM4/0/50.DAT` | 652592 to 5253200 |
| 674–690 (17 files) | `ROM4/4/123.DAT` to `ROM9/3/85.DAT` | 1008960 to 6255408 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 700 | `ROM/0/40.DAT` | 1299696 |
| 83791 | `ROM/309/10.DAT` | 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83816–83831 (16 files) | `ROM/337/43.DAT` to `ROM/337/58.DAT` | 1291024 to 1966224 |
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
| 84616–84631 (16 files) | `ROM/337/43.DAT` to `ROM/337/58.DAT` | 1291024 to 1966224 |
<!-- xidats:generated:end files -->
