# Skinned mesh (chunk type 0x2A)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 26623 files under 49702 file IDs, from 1300 to 109399 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 208 to 4330432 bytes |
| **Chunks** | 39951 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds a model part: its triangles, texture names, material settings, and vertices bound to skeleton bones.
Characters, creatures, and equipment use these parts; kind 1 adds cloth motion and collision constraints.
The client prepares the mesh on first use and creates its node when assigning the actor’s model.
It works with a [skeleton](Chunk_29.md), [motion](Chunk_2B.md), and [textures](Chunk_20.md) inside a [resource container](../Basics/ResourceContainer.md).

## Layout

All integers are little-endian; every `float` is an IEEE 754 binary32 value.
Offsets start at the payload, after the shared 16-byte [chunk header](../Basics/ResourceContainer.md).
Each section offset counts 2-byte words from the payload start, not from its own table entry.
A section count also counts 2-byte words; it is not a byte count or a count of vertices.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct Section {
    uint32_t offset16;            // +0x00; payload-relative, in 2-byte words
    uint16_t wordCount;           // +0x04; length in 2-byte words
};
struct MeshHeader {             // 0x34 bytes
    uint8_t version;              // +0x00
    uint8_t setupComplete;        // +0x01
    uint8_t nodeAndRemap;         // +0x02
    uint8_t drawMode;             // +0x03
    uint8_t renderFlags;          // +0x04
    uint8_t padding05;            // +0x05
    Section sections[6];         // +0x06; commands, remap, counts, indices, vertices, secondary
    uint16_t drivenSingle;       // +0x2A; cloth only
    uint16_t drivenPaired;       // +0x2C; cloth only
    uint32_t renderOffset16;     // +0x2E; cloth edge table, otherwise replaced at runtime
    uint16_t renderWords;        // +0x32; cloth edge table length
};
struct SkinnedHeaderV1 {        // 0x40 bytes; node kind 0, version 1
    MeshHeader base;              // +0x00
    uint8_t padding[12];          // +0x34
};
struct ClothHeader {            // 0x52 bytes; node kind 1
    MeshHeader base;              // +0x00
    uint16_t firstEdgeWords;      // +0x34
    uint16_t secondEdgeWords;     // +0x36
    float firstRelaxation;        // +0x38
    float secondRelaxation;       // +0x3C
    float velocityRetention;      // +0x40
    float verticalAcceleration;   // +0x44
    float translationRelaxation;  // +0x48
    Section sweepPoints;          // +0x4C
};
struct MatrixRemapEntry {
    uint16_t boneIndex;           // +0x00
};
struct VertexCounts {
    uint16_t single;              // +0x00
    uint16_t paired;              // +0x02
};
struct MatrixIndexPair {
    uint16_t first;               // +0x00
    uint16_t second;              // +0x02
};
struct SingleVertex {           // 24 bytes; kind 0
    float position[3];           // +0x00; x, y, z
    float normal[3];             // +0x0C; x, y, z
};
struct PairedVertex {           // 56 bytes; kind 0
    float position[4][2];        // +0x00; x0,x1,y0,y1,z0,z1,w0,w1
    float normal[3][2];          // +0x20; nx0,nx1,ny0,ny1,nz0,nz1
};
struct ClothSingleVertex {      // 12 bytes; kind 1
    float position[3];           // +0x00
};
struct ClothPairedVertex {      // 32 bytes; kind 1
    float position[4][2];        // +0x00; x0,x1,y0,y1,z0,z1,w0,w1
};
struct TriangleListCommand {
    uint16_t opcode;             // +0x00; 0x0054
    uint16_t triangleCount;      // +0x02
    // triangleCount Triangle records follow.
};
struct TriangleStripCommand {
    uint16_t opcode;             // +0x00; 0x5453
    uint16_t triangleCount;      // +0x02
    // One Triangle, then triangleCount - 1 StripVertex records follow.
};
struct IndexTriangleListCommand {
    uint16_t opcode;             // +0x00; 0x0043
    uint16_t triangleCount;      // +0x02
    // triangleCount IndexTriangle records follow.
};
struct IndexTriangleStripCommand {
    uint16_t opcode;             // +0x00; 0x4353
    uint16_t triangleCount;      // +0x02
    // One IndexTriangle, then triangleCount - 1 uint16_t indices follow.
};
struct TextureCommand {
    uint16_t opcode;             // +0x00
    char textureName[16];        // +0x02
};
struct MaterialData {           // 44 bytes, after material opcode
    uint32_t color;              // +0x00
    uint32_t storedHeader[2];    // +0x04
    uint16_t modeWord;           // +0x0C; selector in bits 8..11
    uint16_t environmentEnabled; // +0x0E
    float lightScale;            // +0x10
    uint32_t padding[2];         // +0x14
    uint16_t mode8Override;      // +0x1C
    uint16_t storedInterior[3];  // +0x1E
    float environmentBlend;      // +0x24
    float reflectionEnabled;     // +0x28
};
struct MaterialCommand {
    uint16_t opcode;             // +0x00
    MaterialData data;           // +0x02
};
struct Triangle {               // 30 bytes
    uint16_t indices[3];         // +0x00
    float uv[3][2];              // +0x06; u0,v0,u1,v1,u2,v2
};
struct StripVertex {            // 10 bytes, after opening Triangle
    uint16_t index;              // +0x00
    float uv[2];                 // +0x02
};
struct IndexTriangle {          // 10 bytes
    uint16_t indices[3];         // +0x00
    uint32_t attributeWord;      // +0x06
};
struct EndCommand {
    uint16_t opcode;             // +0x00
};
struct ClothEdge {              // 8 bytes
    uint16_t first;              // +0x00; vertex index and fixed flag
    uint16_t second;             // +0x02; vertex index and fixed flag
    float restLength;            // +0x04
};
struct SweepPoint {
    int16_t index;               // +0x00
};
#pragma pack(pop)
```

The payload sections appear in this order, with no internal gaps:

| Part | Start and extent |
|---|---|
| Header | Kind 0, version 0: `MeshHeader` (52 bytes). Kind 0, version 1: `SkinnedHeaderV1` (64 bytes). Kind 1: `ClothHeader` (82 bytes). |
| Primary commands | `sections[0]`; `wordCount` includes the final `0xFFFF`. |
| Bone remap | `sections[1]`; one `MatrixRemapEntry` per word. |
| Vertex counts | `sections[2]`; exactly one `VertexCounts`, two words. |
| Matrix selectors | `sections[3]`; `single + paired` records of `MatrixIndexPair`. |
| Source vertices | `sections[4]`; all single vertices, then all paired vertices; kind selects their sizes. |
| Secondary commands | `sections[5]`; empty when its count is zero; otherwise the same command grammar. |
| Cloth edges | Kind 1 only: `renderOffset16 * 2`, `renderWords * 2` bytes; first set, then second set. |
| Cloth sweep points | Kind 1 only: `sweepPoints.offset16 * 2`; `sweepPoints.wordCount` signed indices, subject to the short lists below. |
| Alignment tail | Remaining bytes up to the next 16-byte chunk boundary; preserve their stored values. |

For entries 0 through 4, `sections[i+1].offset16 == sections[i].offset16 + sections[i].wordCount`.
For kind 0, `renderOffset16 == sections[5].offset16 + sections[5].wordCount`; this stored offset is replaced by a vertex-buffer pointer.
For kind 1, the edge table starts there instead; the sweep list immediately follows both edge sets.

## Fields

Values cover all 41,267 chunks in 27,054 installed DAT paths; aliases count once.
Their 513,411,344 payload bytes comprise 513,128,504 header/section bytes and 282,840 alignment bytes.
Alignment tails contain 0 to 14 bytes, in steps of 2; 2,651 have nonzero bytes.
Resource names are 4-byte ASCII keys with significant spaces: 84 distinct names, byte values 32 to 121.
Float ranges are finite; only the normal components marked below contain NaN. No float field contains infinity.

### Section

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset16` | `uint32_t` | Start relative to payload base; multiply by 2 to get bytes. | See per-entry table below. |
| 0x04 | `wordCount` | `uint16_t` | Stored section length; multiply by 2 to get bytes. | See per-entry table below. |

| Entry | Offset field / count field in payload | Contents | Offset values (2-byte words) | Count values (2-byte words) |
|---|---|---|---|---|
| 0 | `0x06` / `0x0A` | Primary commands | 26, 32, 41 | 1 to 56246 |
| 1 | `0x0C` / `0x10` | Bone remap | 27 to 56278 | 1 to 113 |
| 2 | `0x12` / `0x16` | Vertex counts | 28 to 56279 | 2 |
| 3 | `0x18` / `0x1C` | Matrix selectors | 30 to 56281 | 6 to 6000 |
| 4 | `0x1E` / `0x22` | Source vertices | 36 to 60715 | 36 to 48420 |
| 5 | `0x24` / `0x28` | Secondary commands | 72 to 97713 | 0, 4509 |

Offsets are aligned to 2 bytes; integer word ranges have step 1, except entries 3 and 4 whose counts are even.

### MeshHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `version` | `uint8_t` | Header version; the client accepts 0 and 1. | `0` (131); `1` (41,136). |
| 0x01 | `setupComplete` | `uint8_t` | One-time setup latch; set to 1 in memory after pointer expansion. | Always 0 on disk. |
| 0x02 | `nodeAndRemap` | `uint8_t` | Low seven bits select kind; bit 7 enables bone remapping for kind 0. | Packed kind and flag; kind 0 = skinned mesh (41,215), kind 1 = cloth (52). Bit 7 adds mask `0x80`; see bits below. |
| 0x03 | `drawMode` | `uint8_t` | Marks material selector groups for omission in the skinned draw path. | 23 stored values; effects and counts below. |
| 0x04 | `renderFlags` | `uint8_t` | Mirrored rendering and runtime vertex-buffer state. | Bit flags: each number is the sum of the masks of the bits that are on. See renderFlags bits below; `0` = ordinary streams, `1` = ordinary and mirrored streams. |
| 0x05 | `padding05` | `uint8_t` | Padding. | Always 0. |
| 0x06 | `sections` | `Section[6]` | Offsets and word counts for the six sections. | See per-entry table above. |
| 0x2A | `drivenSingle` | `uint16_t` | Kind 1: prefix of single vertices driven directly by bones on later cloth updates. | Kind 1: 12 values: 3, 5, 7, 8, 9, 10, 13, 17, 19, 35, 50, 56 vertices. Kind 0 values below. |
| 0x2C | `drivenPaired` | `uint16_t` | Kind 1: prefix of paired vertices driven directly by bones on later cloth updates. | Kind 1: 7 values: 0, 2, 4, 6, 8, 19, 24 vertices. Kind 0 values below. |
| 0x2E | `renderOffset16` | `uint32_t` | Kind 1: edge-table offset in payload-relative words. Kind 0: runtime buffer-pointer storage. | 72 to 97713 2-byte words. |
| 0x32 | `renderWords` | `uint16_t` | Kind 1: total edge-table length in 2-byte words. | Kind 1: 16 values: 172, 308, 428, 556, 624, 632, 832, 896, 932, 1044, 1048, 1396, 1420, 1432, 1612, 1964. Kind 0: always 0. |

Kind 0 stores `drivenSingle`: 0, 123; `drivenPaired`: 0, 79. These counts only control cloth updates.

| Field | Bit | Mask | Meaning | Records set |
|---|---|---|---|---|
| `nodeAndRemap` | 0 | `0x01` | Low kind bit; kind 1 adds cloth simulation, kind 0 uses skeletal skinning. | 52 |
| `nodeAndRemap` | 7 | `0x80` | Map 7-bit matrix selectors through the bone remap table. | 35,493 |
| `renderFlags` | 0 | `0x01` | Draw mirrored position and normal streams in kind 0. | 23,547 |
| `renderFlags` | 1 | `0x02` | Vertex-buffer companion created; runtime state. | 0 |
| `nodeAndRemap` | 1..6 | `0x7E` | Upper bits of the kind selector; no mesh-node kind beyond 0 and 1 is defined. Never set in the files. | 0 |
| `renderFlags` | 2..7 | `0xFC` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

`renderFlags` bit 0 does not change the stored vertex stride; kind alone selects the vertex record sizes.
For example, stored `renderFlags = 1 = 0x01` enables the mirrored streams.
Stored `nodeAndRemap = 128 = 0x80` means kind 0 with bone remapping; the kind occupies bits 0..6 together.

`drawMode` marks these material selectors for omission in kind 0:

| Value | Meaning | Records |
|---|---|---|
| `0` | No effect | 28,648 |
| `1` | No effect | 842 |
| `2` | Mark selector 1 | 947 |
| `3` | Mark selectors 1, 2 | 115 |
| `4` | Mark selectors 1, 2, 3 | 1,018 |
| `5` | Mark selectors 1, 2, 3, 4, 8 | 170 |
| `6` | Mark selectors 1, 2, 3, 8 | 57 |
| `14` | No effect | 53 |
| `17` | No effect | 2,682 |
| `18` | Mark selector 5 | 1,065 |
| `30` | No effect | 49 |
| `33` | No effect | 2,221 |
| `34` | Mark selector 7 | 655 |
| `46` | No effect | 4 |
| `49` | No effect | 2,098 |
| `50` | Mark selector 6 | 559 |
| `60` | No effect | 1 |
| `65` | No effect | 15 |
| `73` | No effect | 2 |
| `80` | No effect | 3 |
| `81` | No effect | 46 |
| `97` | No effect | 9 |
| `254` | No effect | 8 |

All other bytes also have no effect in this switch.

### SkinnedHeaderV1

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `base` | `MeshHeader` | Common header. | Kind 0, version 1; 41,136 records. |
| 0x34 | `padding` | `uint8_t[12]` | Padding. | Always 0. |

### ClothHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `base` | `MeshHeader` | Common header. | Kind 1; version 0 in all 52 records. |
| 0x34 | `firstEdgeWords` | `uint16_t` | Length of first edge set; divide by 4 for edge count. | 16 values: 172, 220, 236, 316, 336, 360, 496, 516, 636, 740, 748, 760, 768, 832, 1020, 1340 2-byte words; multiples of 4. |
| 0x36 | `secondEdgeWords` | `uint16_t` | Length of second edge set; divide by 4 for edge count. | 14 values: 0, 88, 192, 240, 272, 288, 400, 408, 416, 592, 624, 656, 664, 672 2-byte words; multiples of 4; 0 = no second set. |
| 0x38 | `firstRelaxation` | `float` | Correction multiplier for the first edge set. | 9 values: 0.35, 0.41, 0.5, 0.52, 0.54, 0.62, 0.68, 0.69, 0.7; dimensionless. |
| 0x3C | `secondRelaxation` | `float` | Correction multiplier for the second edge set. | 11 values: 0.05, 0.1, 0.15, 0.5, 0.55, 0.6, 0.62, 0.63, 0.66, 0.68, 0.9; dimensionless. |
| 0x40 | `velocityRetention` | `float` | Multiplies current position minus previous position before integration. | 11 values: 0.35, 0.43, 0.55, 0.8, 0.81, 0.83, 0.85, 0.91, 0.92, 0.94, 0.95; dimensionless. |
| 0x44 | `verticalAcceleration` | `float` | Adds this value times 0.1 to Y during each cloth update. | 13 values: 0.04, 0.05, 0.06, 0.07, 0.1, 0.15, 0.16, 0.17, 0.25, 0.31, 0.55, 0.6, 0.78 model-coordinate units per update before the 0.1 multiplier. |
| 0x48 | `translationRelaxation` | `float` | For free vertices, adds `(0.75 - value) * modelTranslation` to current positions and `0.75 * modelTranslation` to previous positions. | 8 values: 0, 0.01, 0.03, 0.05, 0.09, 0.11, 0.4, 0.5; dimensionless. |
| 0x4C | `sweepPoints` | `Section` | Collision-point index list. | Offsets: 17 values: 771, 834, 1169, 1595, 1977, 2219, 2271, 3103, 3462, 3525, 3553, 3984, 4097, 4650, 4853, 5610, 6084 payload-relative 2-byte words. Counts: 9 values: 1, 2, 4, 5, 6, 7, 8, 9, 17 indices. |

`base.renderWords == firstEdgeWords + secondEdgeWords`; each edge occupies four 2-byte words.
The first cloth update transforms every source vertex and initializes previous positions and velocities.
Later updates transform only the driven prefixes, integrate the remaining vertices, and perform four edge-relaxation passes.
A zero driven count leaves no bone-driven prefix on later cloth updates. Zero relaxation applies no edge correction; zero velocityRetention removes carried motion; zero verticalAcceleration adds no Y acceleration.
Cloth normals come from the command-stream triangles rather than from stored source normals.
The client starts each normal at (0, 1, 0), adds face cross products, then normalizes it.

### MatrixRemapEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `boneIndex` | `uint16_t` | Index into the [skeleton Bone array](Chunk_29.md#bone); bone 0 is the root. | 0 to 119; index, step 1. |

### VertexCounts

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `single` | `uint16_t` | Number of vertices using one matrix. | 0 to 3000 vertices; step 1. |
| 0x02 | `paired` | `uint16_t` | Number of vertices using two matrices. | 0 to 1566 vertices; step 1. |

`sections[3].wordCount == 2 * (single + paired)`.
Kind 0 requires `sections[4].wordCount == 12 * single + 28 * paired`.
Kind 1 requires `sections[4].wordCount == 6 * single + 16 * paired`.

### MatrixIndexPair

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `first` | `uint16_t` | Matrix selectors for a single vertex, or first contribution of a paired vertex. | 0 to 64374; packed layout below. |
| 0x02 | `second` | `uint16_t` | Matrix selectors for second contribution; unused for single vertices. | 0 to 64374; packed layout below. |

| Bits | Meaning | Values in the files |
|---|---|---|
| 0..6 | Primary matrix selector; remap when nodeAndRemap bit 7 is set. | First word: 0 to 118; second word: 0 to 119. |
| 7..13 | Mirrored matrix selector for kind 0. | First word: 0 to 118; second word: 0 to 119. |
| 14..15 | Mirror coordinate signs: 0 = unchanged, 1 = negate X, 2 = negate Y, 3 = negate Z. | First/second word distributions below. |

With remapping enabled, selectors address `sections[1]`; its entries then address the skeleton’s matrix palette.
Kind 1 uses each word’s low seven bits directly as the bone-matrix index.

| First word, bits 14..15 | Meaning | Records |
|---|---|---|
| `0` | Unchanged | 408 |
| `1` | Negate X | 2,798,635 |
| `2` | Negate Y | 50,702 |
| `3` | Negate Z | 3,618,994 |

| Second word, bits 14..15 | Meaning | Records |
|---|---|---|
| `0` | Unchanged | 4,132,759 |
| `1` | Negate X | 374,752 |
| `2` | Negate Y | 31,797 |
| `3` | Negate Z | 1,929,431 |

### SingleVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `position` | `float[3]` | Bone-local position, X/Y/Z. | Component values follow this table. |
| 0x0C | `normal` | `float[3]` | Bone-local normal, X/Y/Z. | Component values follow this table. |

Positions use model-coordinate units; normals and W are dimensionless.

| Component | Values | NaN components |
|---|---|---|
| x | -7.04264 to 12.9956 | 0 |
| y | -15.2216 to 19.997 | 0 |
| z | -13.0198 to 10.5783 | 0 |
| nx | -1.3 to 1.3 | 66 |
| ny | -1.3 to 1.3 | 66 |
| nz | -1.3 to 1.3 | 66 |

### PairedVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `position` | `float[4][2]` | Two position contributions, interleaved by component, including translation weights W. | Component values follow this table. |
| 0x20 | `normal` | `float[3][2]` | Two normal contributions, interleaved by component. | Component values follow this table. |

Positions use model-coordinate units; normals and W are dimensionless.

| Component | Values | NaN components |
|---|---|---|
| x0 | -1.97594 to 8.62957 | 0 |
| x1 | -2.76 to 6.95761 | 0 |
| y0 | -4.8453 to 5.18461 | 0 |
| y1 | -3.99784 to 3.61219 | 0 |
| z0 | -4.45343 to 2.20568 | 0 |
| z1 | -4.061 to 3.31422 | 0 |
| w0 | 0 to 0.99999 | 0 |
| w1 | 1e-05 to 1 | 0 |
| nx0 | -0.999601 to 0.999626 | 12 |
| nx1 | -0.999632 to 0.99925 | 12 |
| ny0 | -0.999979 to 0.999752 | 12 |
| ny1 | -0.999985 to 0.995047 | 12 |
| nz0 | -0.99957 to 0.99957 | 12 |
| nz1 | -0.997474 to 0.997474 | 12 |

A paired position is `M0 * (x0,y0,z0,w0) + M1 * (x1,y1,z1,w1)`; W scales matrix translation.
A paired normal combines the two transformed normal triplets without translation. The stored contributions already include their weights.

### ClothSingleVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `position` | `float[3]` | Bone-local position, X/Y/Z. | Component values follow this table. |

Positions use model-coordinate units.

| Component | Values | NaN components |
|---|---|---|
| x | -1.85664 to 1.85664 | 0 |
| y | -3.6 to 2.36854 | 0 |
| z | -1.34931 to 1.06932 | 0 |

### ClothPairedVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `position` | `float[4][2]` | Two position contributions, interleaved by component, including W. | Component values follow this table. |

Positions use model-coordinate units; W is dimensionless.

| Component | Values | NaN components |
|---|---|---|
| x0 | -0.117529 to 0.381113 | 0 |
| x1 | -0.103194 to 0.418724 | 0 |
| y0 | -0.159692 to 0.614584 | 0 |
| y1 | -0.161203 to 0.614584 | 0 |
| z0 | -0.181103 to 0.1847 | 0 |
| z1 | -0.207666 to 0.207666 | 0 |
| w0 | 17 values: 0.1, 0.15, 0.2, 0.2, 0.3, 0.35, 0.4, 0.4, 0.45, 0.5, 0.55, 0.6, 0.7, 0.75, 0.8, 0.85, 0.9 (rounded; some distinct binary32 values display alike) | 0 |
| w1 | 15 values: 0.1, 0.15, 0.2, 0.25, 0.3, 0.4, 0.45, 0.5, 0.55, 0.6, 0.65, 0.7, 0.8, 0.85, 0.9 | 0 |

Paired cloth positions use the same weighted matrix sum as `PairedVertex`.

### TriangleListCommand

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `opcode` | `uint16_t` | Selects this command. | 0x0054; see command table for record count. |
| 0x02 | `triangleCount` | `uint16_t` | Number of triangles. | 1 to 294 triangles. |

### TriangleStripCommand

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `opcode` | `uint16_t` | Selects this command. | 0x5453; see command table for record count. |
| 0x02 | `triangleCount` | `uint16_t` | Number of triangles, including the opening triangle. | 35 values: 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 35, 37, 40, 42, 44, 48, 51 triangles. |

### IndexTriangleListCommand

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `opcode` | `uint16_t` | Selects this command. | 0x0043; see command table for record count. |
| 0x02 | `triangleCount` | `uint16_t` | Number of triangles. | 14 values: 1, 2, 3, 4, 5, 6, 8, 9, 11, 12, 14, 26, 48, 66 triangles. |

### IndexTriangleStripCommand

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `opcode` | `uint16_t` | Selects this command. | 0x4353; see command table for record count. |
| 0x02 | `triangleCount` | `uint16_t` | Number of triangles, including the opening triangle. | 5 values: 24, 25, 26, 27, 30 triangles. |

### Command stream

Read 16-bit opcodes until `0xFFFF`; there is no command-count field.
Lengths below include the opcode and any count; `n` means `triangleCount`.
`0x8000` binds a texture for later triangles; `0x8010` changes their material settings.
`0x0054` draws separate textured triangles; `0x5453` draws a textured strip.
`0x0043` and `0x4353` supply triangle lists and strips only for cloth normals.

| Opcode | Arguments after opcode | Total bytes | Records |
|---|---|---|---|
| `0x8000` | 16-byte texture name | 18 | 87,933 |
| `0x8010` | `MaterialData` | 46 | 87,682 |
| `0x0054` | `n`, then `n` × `Triangle` | `4 + 30*n` | 120,263 |
| `0x5453` | `n`, one `Triangle`, then `n-1` × `StripVertex` | `24 + 10*n` | 9,585 |
| `0x0043` | `n`, then `n` × `IndexTriangle` | `4 + 10*n` | 290 |
| `0x4353` | `n`, one `IndexTriangle`, then `n-1` × `uint16_t` vertex index | `12 + 2*n` | 75 |
| `0xFFFF` | None; end of stream | 2 | 41,268 |

The client accepts texture controls with bit 15 set and bits 4..7 of the low byte zero; material controls use low-byte bits 4..7 equal to 1.
Texture control bit 0 marks a resolved name in memory; its first four name bytes then hold a texture pointer.
Stored controls are only `0x8000` and `0x8010`; `0xFFFF` takes priority as the terminator.
For example, `0x8010 = 0x8000 + 0x0010`: bit 15 marks a control and the low-byte high nibble selects material kind 1.
Bits 8..14 and low-byte bits 1..3 do not affect texture or material control selection; all are zero in the stored controls.
Only texture controls use bit 0; it is never set on disk. Material controls ignore that bit.
Triangle lists store three indices per triangle. A strip shares the previous two vertices and alternates winding.
The `0x0043` and `0x4353` commands contribute indices to cloth normal construction; the draw paths step over them.
The on-disk textured records interleave indices and UV data per triangle or strip vertex; they are not separate index and UV arrays.

### TextureCommand

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `opcode` | `uint16_t` | Texture control; runtime bit 0 means resolved. | 0x8000 (87,933); bit 0 marks a resolved name in memory. |
| 0x02 | `textureName` | `char[16]` | Exact key of a texture resource. | ASCII; exactly 16 bytes; space-padded, no NUL bytes; 11,340 distinct keys; character codes 32 to 122. |

All 16 texture-name bytes take part in matching, including spaces; keep them intact.

### MaterialCommand

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `opcode` | `uint16_t` | Material control. | 0x8010 (87,682). |
| 0x02 | `data` | `MaterialData` | Material settings for following geometry. | 44 bytes; values below. |

### MaterialData

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `color` | `uint32_t` | Packed color; byte order is B, G, R, A. RGB tints the actor color; drawing fixes alpha at 128. | `0x00808080` (40,185); `0x80808080` (47,497); neutral RGB = 128. |
| 0x04 | `storedHeader` | `uint32_t[2]` | Stored in the file; material shading does not interpret these words. Preserve the listed constants. | Always `{0x45800000, 0x3F800000}`. |
| 0x0C | `modeWord` | `uint16_t` | Bits 8..11 select a material-usage slot; remaining bits are zero in the files. | 8 values; selectors and counts below. |
| 0x0E | `environmentEnabled` | `uint16_t` | Nonzero selects the actor environment texture when available and cube maps are supported. | `0` (86,980); `1` (702); 0 = off, nonzero = on. |
| 0x10 | `lightScale` | `float` | Scales diffuse light RGB; kind 0 also scales ambient RGB, and kind 1 derives emissive RGB. | 24 values: 0.3, 0.5, 0.6, 0.65, 0.7, 0.75, 0.8, 0.9, 1, 1.1, 1.2, 1.3, 1.4, 1.5, 1.51, 1.6, 1.7, 1.8, 1.9, 2, 13, 16, 18, 20; dimensionless. |
| 0x14 | `padding` | `uint32_t[2]` | Padding. | Always 0. |
| 0x1C | `mode8Override` | `uint16_t` | Nonzero allows a material to use selector 8 when the override path is active. | `0` (87,440); `1` (242); 0 = off, nonzero = on. |
| 0x1E | `storedInterior` | `uint16_t[3]` | Stored in the file; material shading does not interpret these words. Preserve the listed constants. | Always `{0, 0x4580, 0}`. |
| 0x24 | `environmentBlend` | `float` | Half this value supplies texture-factor alpha for environment/reflection blending. | 0 to 255; alpha units before division by 2. |
| 0x28 | `reflectionEnabled` | `float` | Nonzero enables reflection mapping when the environment-map path is inactive and cube maps are supported. | 7 values; enabling test and counts below. |

The files use selectors 0 through 7. The client also reads selectors 8 through 15; selector 8 supplies the runtime override.
A nonzero byte in the selected model-usage slot skips following geometry.
Slots 0 through 8 start clear; the `drawMode` switch sets the slots described below.
Selectors 9 through 11 read model bytes that have no defined initial value.

During kind-0 buffer preparation, selectors 1 through 4 enable the override path.
A selector-4 material with nonzero `mode8Override` is changed to selector 8 in memory.
When this path is active, kind-0 drawing uses selector 8 for any material with nonzero `mode8Override`.
For kind 1, emissive R/G/B is `max(lightScale - 1.5, 0)`; stored color supplies RGB tint with alpha fixed at 128.

| modeWord | Meaning | Records |
|---|---|---|
| `0` | Keep geometry; this slot stays clear. | 75,241 |
| `256` | Skip geometry for drawMode 2, 3, 4, 5, or 6. | 778 |
| `512` | Skip geometry for drawMode 3, 4, 5, or 6. | 132 |
| `768` | Skip geometry for drawMode 4, 5, or 6. | 669 |
| `1024` | Skip geometry for drawMode 5. | 2,210 |
| `1280` | Skip geometry for drawMode 18. | 3,256 |
| `1536` | Skip geometry for drawMode 50. | 2,388 |
| `1792` | Skip geometry for drawMode 34. | 3,008 |
| `2048` | Skip geometry for drawMode 5 or 6; runtime override slot. | 0 |
| `2304` | Selector 9 tests an unwritten model byte. No installed material uses it. | 0 |
| `2560` | Selector 10 tests an unwritten model byte. No installed material uses it. | 0 |
| `2816` | Selector 11 tests an unwritten model byte. No installed material uses it. | 0 |
| `3072` | Skip geometry when bits 0..7 of the model render status are nonzero | 0 |
| `3328` | Skip geometry when bits 8..15 of the model render status are nonzero | 0 |
| `3584` | Skip geometry when bits 16..23 of the model render status are nonzero | 0 |
| `3840` | Skip geometry when bits 24..31 of the model render status are nonzero | 0 |

| reflectionEnabled | Meaning | Records |
|---|---|---|
| `0` | Off | 68,132 |
| `1` | On | 19,470 |
| `2` | On | 15 |
| `3` | On | 1 |
| `4` | On | 61 |
| `5` | On | 2 |
| `6` | On | 1 |

### Triangle

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `indices` | `uint16_t[3]` | Indices into the concatenated single/paired source pool. | 0 to 2999; step 1. |
| 0x06 | `uv` | `float[3][2]` | Per-corner texture coordinates: U in texture widths, V in texture heights; 0 to 1 covers the image once. | -0.0625 to 255.93; texture-coordinate units. |

The textured draw paths use full 16-bit indices; cloth normal construction masks indices with `0x7FFF`.
A UV seam can reuse a source index with different UVs; the client creates an additional draw vertex for that corner.

### StripVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `index` | `uint16_t` | Next index after the opening triangle. | 0 to 2141; vertex indices, step 1. |
| 0x02 | `uv` | `float[2]` | Texture coordinates for this corner, in texture widths and heights. | 0 to 1; in texture widths and heights. |

### IndexTriangle

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `indices` | `uint16_t[3]` | Source indices; strip continuations are single uint16_t indices. | 0 to 1008; step 1. |
| 0x06 | `attributeWord` | `uint32_t` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 34 stored values, listed below; four bytes. |

| Value | Meaning | Records |
|---|---|---|
| `0x80000000` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 55 |
| `0x80030303` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 2 |
| `0x80150318` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 2 |
| `0x8015100D` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 6 |
| `0x801B1410` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 7 |
| `0x80222129` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 25 |
| `0x80262530` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 2 |
| `0x8027170C` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 4 |
| `0x80331919` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 15 |
| `0x80352620` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 3 |
| `0x8042364B` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 2 |
| `0x80564D47` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 7 |
| `0x80574D48` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 14 |
| `0x80646451` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 1 |
| `0x806C2E1E` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 1 |
| `0x806F2506` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 5 |
| `0x80797979` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 12 |
| `0x807A4936` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 3 |
| `0x807A633A` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 2 |
| `0x807D2222` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 6 |
| `0x8080743C` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 75 |
| `0x80808080` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 321 |
| `0x80869EA8` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 2 |
| `0x8091763C` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 2 |
| `0x809A9A9A` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 2 |
| `0x80B2B2B2` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 150 |
| `0x80B8A8A7` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 1 |
| `0x80C8C8C8` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 1 |
| `0x80D6CDC0` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 4 |
| `0x80D97200` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 288 |
| `0x80E0B95C` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 1 |
| `0x80ECE8E3` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 1 |
| `0x80FEDAB1` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 5 |
| `0x80FFFFFF` | Going by the values, packed BGRA face color with alpha 128. Index-only commands retain it while supplying triangle indices for cloth normals. | 295 |

### EndCommand

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `opcode` | `uint16_t` | Ends this command stream. | 0xFFFF (41,268), including one secondary-stream terminator. |

### ClothEdge

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `first` | `uint16_t` | Low 15 bits: first vertex; bit 15: fixed endpoint. | 3 to 32921; fixed-bit counts below. |
| 0x02 | `second` | `uint16_t` | Low 15 bits: second vertex; bit 15: fixed endpoint. | 3 to 32954; fixed-bit counts below. |
| 0x04 | `restLength` | `float` | Desired edge length. | 0.0159539 to 0.595541; model-coordinate units. |

| Edge field | Bit | Mask | Meaning | Records set |
|---|---|---|---|---|
| `first` | 15 | `0x8000` | Keep this endpoint fixed during edge relaxation. | 2,117 |
| `second` | 15 | `0x8000` | Keep this endpoint fixed during edge relaxation. | 2,665 |

Bits 0..14 are an index, not independent flags.

Endpoint index ranges are 0 to 191 for `first` and 0 to 191 for `second`, in vertices, step 1.

### SweepPoint

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `index` | `int16_t` | Index into the [skeleton collision-sphere table](Chunk_29.md#collisionsphere). | 0 to 15 and 16184; collision-sphere indices, step 1. Counts below. |

| Value | Meaning | Records |
|---|---|---|
| `0` | Collision sphere 0 in this skeleton | 67 |
| `1` | Collision sphere 1 in this skeleton | 24 |
| `2` | Collision sphere 2 in this skeleton | 24 |
| `3` | Collision sphere 3 in this skeleton | 24 |
| `4` | Collision sphere 4 in this skeleton | 19 |
| `5` | Collision sphere 5 in this skeleton | 5 |
| `6` | Collision sphere 6 in this skeleton | 5 |
| `7` | Collision sphere 7 in this skeleton | 5 |
| `8` | Collision sphere 8 in this skeleton | 1 |
| `9` | Collision sphere 9 in this skeleton | 1 |
| `10` | Collision sphere 10 in this skeleton | 1 |
| `11` | Collision sphere 11 in this skeleton | 1 |
| `12` | Collision sphere 12 in this skeleton | 1 |
| `13` | Collision sphere 13 in this skeleton | 1 |
| `14` | Collision sphere 14 in this skeleton | 1 |
| `15` | Collision sphere 15 in this skeleton | 1 |
| `16184` | Collision sphere 16184 in this skeleton | 1 |

7 chunks end one 16-bit word before their declared sweep list ends; their list lengths are:

| File ID | Chunk offset in DAT (bytes) | List offset in payload (bytes) | Declared indices | Available indices |
|---|---|---|---|---|
| 1943 | 146384 | 1542 | 6 | 5 |
| 1943 | 204400 | 1542 | 6 | 5 |
| 101879 | 162304 | 1542 | 6 | 5 |
| 101879 | 250720 | 1542 | 6 | 5 |
| 2009 | 147536 | 1542 | 6 | 5 |
| 2009 | 193856 | 1542 | 6 | 5 |
| 1368 | 169136 | 7968 | 9 | 8 |

The sweep-index value distribution counts only physically present words within the declared list span.
For example, 0 selects the first collision sphere and 1 selects the second; these are separate from attachment points.
The stored value 16184 has no named or special treatment in the client.

## Reading it

1. Read the shared resource header and compute its chunk length from the packed type/length word.
2. Use `payload[2] & 0x7F` for kind. Read the six offset/count entries at payload offset `0x06`.
3. Walk primary commands within entry 0’s span, using the opcode lengths above and including the final terminator.
4. Read the remap table, the two vertex counts, and one matrix-index pair per source vertex.
5. Read single vertices first, then paired vertices, using kind 0 strides 24/56 or kind 1 strides 12/32.
6. Read secondary commands only when entry 5’s count is nonzero.
7. For kind 1, read both edge sets and the sweep list. Preserve a short list as stored rather than borrowing bytes from the next chunk.
8. Preserve the alignment tail and any stored fields when editing; recompute offsets, word counts, and the resource length when sizes change.

This complete sample prints every section and command in each 0x2A chunk of one DAT.

```python
import struct
import sys

def read_dat(path, output=print):
    data = open(path, 'rb').read()
    pos = 0
    while pos + 16 <= len(data):
        word = struct.unpack_from('<I', data, pos + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        if size < 16 or pos + size > len(data):
            raise ValueError(f'Invalid chunk length at {pos}')
        if word & 0x7F == 0x2A:
            b = data[pos + 16:pos + size]
            kind = b[2] & 0x7F
            sections = [struct.unpack_from('<IH', b, 6 + 6*i) for i in range(6)]
            output(('mesh', pos, 'version', b[0], 'kind', kind))
            for i, (offset, count) in enumerate(sections):
                start, end = offset * 2, (offset + count) * 2
                assert end <= len(b)
                output(('section', i, start, end))
                if i not in (0, 5) or not count:
                    continue
                p = start
                while p < end:
                    tag = struct.unpack_from('<H', b, p)[0]
                    if tag == 0xFFFF:
                        output(('end', p))
                        p += 2
                        break
                    if tag & 0x8000:
                        control = (tag & 255) >> 4
                        length = {0: 18, 1: 46}[control]
                        argument = b[p+2:p+18].decode('ascii') if control == 0 else 'material'
                    else:
                        argument = struct.unpack_from('<H', b, p+2)[0]
                        scale, base = {0x54: (30, 4), 0x5453: (10, 24),
                                       0x43: (10, 4), 0x4353: (2, 12)}[tag]
                        length = scale * argument + base
                    output(('command', p, hex(tag), argument, length))
                    p += length
                assert p == end
            single, paired = struct.unpack_from('<HH', b, sections[2][0]*2)
            assert sections[3][1] == 2 * (single + paired)
            a, c = (12, 28) if kind == 0 else (6, 16)
            assert sections[4][1] == a*single + c*paired
            logical_end = (sections[5][0] + sections[5][1])*2
            if kind == 1:
                edge, edge_words = struct.unpack_from('<IH', b, 46)
                sweep, count = struct.unpack_from('<IH', b, 76)
                assert edge*2 == logical_end and sweep*2 == (edge + edge_words)*2
                available = min(count, (len(b) - sweep*2)//2)
                output(('cloth', 'edges', edge_words//4, 'sweeps', available, 'declared', count))
                logical_end = sweep*2 + available*2
            output(('alignment', b[logical_end:].hex()))
        pos += size

if __name__ == '__main__':
    read_dat(sys.argv[1])
```

## Not known yet

Selectors 9 through 11 test unwritten model bytes. Their result is not defined, and no installed material selects them.
Material shading never interprets these words. They contain 4096.0 and 1.0 bit patterns, plus the listed fixed interior words.
Going by the values, attributeWord is a packed BGRA face color with alpha 128. The index-only commands supply cloth-normal triangles without drawing that color.

## Client functions

Addresses below identify functions in the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the mesh resource for chunk type 0x2A. |
| `0x10071EF0` | Copies the resource header and payload. |
| `0x1002D7F0` | Prepares kind 0 or kind 1 and sets the setup latch. |
| `0x1002D8F0` | Expands six word offsets and creates the kind-0 vertex-buffer companion. |
| `0x10022470` | Expands the cloth offsets, including edges and sweep points. |
| `0x10029F70` | Uses the low seven bits of nodeAndRemap to create the model node. |
| `0x1002CB80` | Counts indices using every command’s stored length; handles material selector override. |
| `0x1002CE20` | Reads triangles, strips, indices, and floating-point UVs into draw buffers. |
| `0x1002D340` | Builds mirrored source vertices using packed sign selectors. |
| `0x1002F200` | Skins single/paired vertices and applies optional bone remapping. |
| `0x100309B0` | Transforms one single position and normal. |
| `0x10030A40` | Combines two weighted position and normal contributions. |
| `0x1002DC10` | Draws kind 0, reads textures/materials, and selects material groups. |
| `0x100224D0` | Draws kind 1 using dynamic triangles and strips. |
| `0x10023290` | Reads 12/32-byte cloth vertices and driven-prefix counts. |
| `0x10023700` | Integrates cloth particles and relaxes both edge sets. |
| `0x10023BD0` | Uses sweep points for cloth-edge collisions. |
| `0x10023FF0` | Reads a 16-bit sweep-point index. |
| `0x10024900` | Rebuilds cloth normals from all four geometry opcodes. |
| `0x1003AF10` | Matches all 16 bytes of a texture name. |
| `0x1002D9A0` | Walks command lengths and repacks textured records into separated index/attribute runs. |
| `0x100732A0` | Loads a DAT on first request; reuses its registered root on later requests. |
| `0x10073520` | Walks chunk headers and dispatches resource creation. |
| `0x100223E0` | Encodes all eight interior pointers as word offsets. |
| `0x1002D880` | Encodes the six common pointers before an arena move. |
| `0x1002D8E0` | Restores common pointers after an arena move. |
| `0x1002D860` | Reads kind and releases the kind-0 buffer companion. |
| `0x1002D980` | Visits primary commands and any nonempty secondary stream. |
| `0x1002DA70` | Separates triangle-list indices from attributes in memory. |
| `0x1002DB20` | Separates strip indices from attributes in memory. |
| `0x1002C990` | Prepares source counts, command buffers, and mirrored vertex data. |
| `0x1002D310` | Reads the resource source-vertex pointer. |
| `0x1002CCB0` | Sizes index and UV buffers from command counts. |
| `0x1002F1D0` | Chooses scalar or SIMD skinning. |
| `0x100300B0` | Selects ordinary or mirrored SIMD skinning. |
| `0x100300C0` | Skins source positions/normals using packed matrix selectors. |
| `0x100303B0` | Skins both ordinary and mirrored streams. |
| `0x10023010` | Expands textured triangle corners into cloth draw vertices. |
| `0x100230D0` | Expands textured strip corners into cloth draw vertices. |
| `0x100231C0` | Prepares cloth staging positions for a model update. |
| `0x100231F0` | Reads vertex counts to translate cloth staging positions. |
| `0x100235C0` | Transforms a cloth position using one bone matrix. |
| `0x10023620` | Combines paired cloth position contributions. |
| `0x10024020` | Reads cloth edge indices and fixed flags during swept collision. |
| `0x10024A70` | Accumulates normals from index-only triangle lists. |
| `0x10024B60` | Accumulates normals from textured triangle lists. |
| `0x10024C50` | Accumulates normals from index-only strips. |
| `0x10024E30` | Accumulates normals from textured strips. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 1300–1332 (33 files) | `ROM/3/2.DAT` to `ROM/3/6.DAT` | 76720 to 1494672 |
| 1336–1337 (2 files) | `ROM/3/10.DAT` to `ROM/3/11.DAT` | 225136 to 251104 |
| 1342 | `ROM/3/16.DAT` | 254416 |
| 1345–1347 (3 files) | `ROM/3/19.DAT` to `ROM/3/21.DAT` | 225136 to 276880 |
| 1350–1357 (8 files) | `ROM/3/24.DAT` to `ROM/142/100.DAT` | 5264 to 134928 |
| 1360–1379 (20 files) | `ROM/3/34.DAT` to `ROM/3/53.DAT` | 147936 to 352080 |
| 1381–1383 (3 files) | `ROM/3/55.DAT` to `ROM/3/57.DAT` | 214064 to 381552 |
| 1385–1414 (30 files) | `ROM/3/59.DAT` to `ROM/3/88.DAT` | 177008 to 314368 |
| 1418–1419 (2 files) | `ROM/3/92.DAT` to `ROM/3/93.DAT` | 206544 to 208960 |
| 1422 | `ROM/3/96.DAT` | 174208 |
| 1426–1432 (7 files) | `ROM/3/100.DAT` to `ROM/3/106.DAT` | 164912 to 308368 |
| 1434–1435 (2 files) | `ROM/3/108.DAT` to `ROM/3/109.DAT` | 180880 to 180880 |
| 1438–1444 (7 files) | `ROM/3/112.DAT` to `ROM/3/118.DAT` | 194704 to 220272 |
| 1446–1455 (10 files) | `ROM/3/120.DAT` to `ROM/4/1.DAT` | 203952 to 369488 |
| 1458 | `ROM/4/4.DAT` | 197152 |
| 1462–1474 (13 files) | `ROM/4/8.DAT` to `ROM/4/20.DAT` | 175072 to 366848 |
| 1478–1483 (6 files) | `ROM/4/24.DAT` to `ROM/4/29.DAT` | 164848 to 201408 |
| 1489–1490 (2 files) | `ROM/4/35.DAT` to `ROM/4/36.DAT` | 129136 to 210320 |
| 1493–1494 (2 files) | `ROM/4/39.DAT` to `ROM/4/40.DAT` | 209696 to 225136 |
| 1499–1529 (31 files) | `ROM/4/45.DAT` to `ROM/4/75.DAT` | 251344 to 541520 |
| 1531–1534 (4 files) | `ROM/4/77.DAT` to `ROM/4/80.DAT` | 268816 to 363408 |
| 1536–1537 (2 files) | `ROM/4/82.DAT` to `ROM/4/83.DAT` | 225136 to 287440 |
| 1539 | `ROM/4/85.DAT` | 225136 |
| 1541–1660 (120 files) | `ROM/4/87.DAT` to `ROM/128/78.DAT` | 5424 to 1158896 |
| 1664–1770 (107 files) | `ROM/5/33.DAT` to `ROM/136/29.DAT` | 76816 to 1256192 |
| 1776–1811 (36 files) | `ROM/5/109.DAT` to `ROM/6/16.DAT` | 419216 to 942224 |
| 1816–1817 (2 files) | `ROM/288/84.DAT` to `ROM/288/85.DAT` | 846976 to 1300432 |
| 1823–1824 (2 files) | `ROM/313/36.DAT` to `ROM/313/37.DAT` | 5712 to 290480 |
| 1826–1852 (27 files) | `ROM/258/57.DAT` to `ROM/6/53.DAT` | 5424 to 1623520 |
| 1864 | `ROM/6/54.DAT` | 325424 |
| 1869–2059 (191 files) | `ROM/9/90.DAT` to `ROM/130/107.DAT` | 5424 to 2064032 |
| 2061–2101 (41 files) | `ROM/130/108.DAT` to `ROM/7/82.DAT` | 72832 to 1850944 |
| 2103–2111 (9 files) | `ROM/7/84.DAT` to `ROM/7/92.DAT` | 246032 to 415008 |
| 2114–2141 (28 files) | `ROM/7/95.DAT` to `ROM/7/122.DAT` | 8912 to 401184 |
| 2148–2149 (2 files) | `ROM/8/1.DAT` to `ROM/8/2.DAT` | 196752 to 221744 |
| 2154–2155 (2 files) | `ROM/8/7.DAT` to `ROM/8/8.DAT` | 218512 to 222016 |
| 2160–2169 (10 files) | `ROM/8/13.DAT` to `ROM/8/22.DAT` | 171792 to 186336 |
| 2173–2181 (9 files) | `ROM/8/26.DAT` to `ROM/8/34.DAT` | 202000 to 230928 |
| 2222 | `ROM/8/75.DAT` | 374144 |
| 2230 | `ROM/8/83.DAT` | 364672 |
| 2254–2257 (4 files) | `ROM/8/107.DAT` to `ROM/8/110.DAT` | 157776 to 171824 |
| 2260–2278 (19 files) | `ROM/8/113.DAT` to `ROM/142/99.DAT` | 21920 to 426336 |
| 2280–2298 (19 files) | `ROM/142/101.DAT` to `ROM/165/88.DAT` | 11648 to 633136 |
| 2300–2311 (12 files) | `ROM/9/5.DAT` to `ROM/9/14.DAT` | 469600 to 1019008 |
| 2315 | `ROM/9/18.DAT` | 482256 |
| 2319 | `ROM/9/22.DAT` | 538976 |
| 2344–2392 (49 files) | `ROM3/7/93.DAT` to `ROM/9/51.DAT` | 46784 to 3695280 |
| 2396–2460 (65 files) | `ROM/9/56.DAT` to `ROM3/10/45.DAT` | 5424 to 3115120 |
| 2470–2479 (10 files) | `ROM3/10/55.DAT` to `ROM/150/14.DAT` | 5424 to 956912 |
| 2482–2508 (27 files) | `ROM/151/126.DAT` to `ROM2/22/54.DAT` | 343952 to 1180800 |
| 2511–2513 (3 files) | `ROM2/22/57.DAT` to `ROM2/22/59.DAT` | 443824 to 445168 |
| 2517 | `ROM2/22/63.DAT` | 443824 |
| 2521–2523 (3 files) | `ROM2/22/67.DAT` to `ROM2/22/69.DAT` | 443824 to 445456 |
| 2525–2526 (2 files) | `ROM2/22/71.DAT` to `ROM2/22/72.DAT` | 444576 to 444576 |
| 2530–2531 (2 files) | `ROM2/22/76.DAT` to `ROM2/22/77.DAT` | 446320 to 446528 |
| 2533 | `ROM2/22/79.DAT` | 446528 |
| 2539–2551 (13 files) | `ROM2/22/85.DAT` to `ROM2/22/97.DAT` | 107744 to 500656 |
| 2554–2555 (2 files) | `ROM2/22/100.DAT` to `ROM2/22/101.DAT` | 629264 to 629264 |
| 2559–2563 (5 files) | `ROM2/22/105.DAT` to `ROM/159/26.DAT` | 465376 to 630512 |
| 2565–2616 (52 files) | `ROM2/22/111.DAT` to `ROM/162/49.DAT` | 5776 to 2457536 |
| 2618–2685 (68 files) | `ROM2/23/36.DAT` to `ROM/187/11.DAT` | 5424 to 1243056 |
| 2687–2692 (6 files) | `ROM/170/57.DAT` to `ROM/170/62.DAT` | 204224 to 273584 |
| 2699–2705 (7 files) | `ROM/4/127.DAT` to `ROM2/16/32.DAT` | 199168 to 245680 |
| 2707–2718 (12 files) | `ROM2/23/60.DAT` to `ROM2/23/71.DAT` | 230880 to 382496 |
| 2720–2728 (9 files) | `ROM/217/60.DAT` to `ROM2/16/15.DAT` | 115664 to 361232 |
| 2730–2737 (8 files) | `ROM2/16/17.DAT` to `ROM2/16/24.DAT` | 194624 to 283808 |
| 2741–2757 (17 files) | `ROM/261/56.DAT` to `ROM3/5/112.DAT` | 17024 to 1921776 |
| 2759–2774 (16 files) | `ROM3/5/114.DAT` to `ROM3/8/28.DAT` | 194624 to 506720 |
| 2777–2783 (7 files) | `ROM3/8/29.DAT` to `ROM3/10/103.DAT` | 179488 to 210256 |
| 7080–8862 (1783 files) | `ROM/27/87.DAT` to `ROM/241/113.DAT` | 224 to 99040 |
| 8864–9572 (709 files) | `ROM/378/112.DAT` to `ROM/386/99.DAT` | 256 to 45216 |
| 9574–9671 (98 files) | `ROM/387/88.DAT` to `ROM/31/80.DAT` | 256 to 14368 |
| 10256–12038 (1783 files) | `ROM/32/63.DAT` to `ROM/241/118.DAT` | 224 to 122000 |
| 12040–12748 (709 files) | `ROM/378/113.DAT` to `ROM/386/101.DAT` | 256 to 45216 |
| 12750–12847 (98 files) | `ROM/387/89.DAT` to `ROM/36/56.DAT` | 256 to 14368 |
| 13432–15214 (1783 files) | `ROM/37/36.DAT` to `ROM/241/123.DAT` | 224 to 123376 |
| 15216–15924 (709 files) | `ROM/378/114.DAT` to `ROM/386/103.DAT` | 256 to 91536 |
| 15926–16023 (98 files) | `ROM/387/90.DAT` to `ROM/41/23.DAT` | 256 to 14368 |
| 16608–18390 (1783 files) | `ROM/42/9.DAT` to `ROM/242/0.DAT` | 224 to 97568 |
| 18392–19100 (709 files) | `ROM/378/115.DAT` to `ROM/386/105.DAT` | 256 to 45216 |
| 19102–19199 (98 files) | `ROM/387/91.DAT` to `ROM/45/124.DAT` | 256 to 14368 |
| 19784–21566 (1783 files) | `ROM/46/98.DAT` to `ROM/242/5.DAT` | 224 to 82768 |
| 21568–22276 (709 files) | `ROM/378/116.DAT` to `ROM/386/107.DAT` | 256 to 45216 |
| 22278–22375 (98 files) | `ROM/387/92.DAT` to `ROM/50/85.DAT` | 256 to 14368 |
| 22952–22983 (32 files) | `ROM/51/55.DAT` to `ROM/51/70.DAT` | 35360 to 42032 |
| 23184–24966 (1783 files) | `ROM/51/94.DAT` to `ROM/242/10.DAT` | 224 to 103024 |
| 24968–25676 (709 files) | `ROM/378/117.DAT` to `ROM/386/109.DAT` | 256 to 45216 |
| 25678–25775 (98 files) | `ROM/387/93.DAT` to `ROM/55/81.DAT` | 256 to 14368 |
| 26360–28142 (1783 files) | `ROM/56/64.DAT` to `ROM/242/15.DAT` | 224 to 98352 |
| 28144–28852 (709 files) | `ROM/378/118.DAT` to `ROM/386/111.DAT` | 256 to 45216 |
| 28854–28951 (98 files) | `ROM/387/94.DAT` to `ROM/60/51.DAT` | 256 to 14368 |
| 29528–29911 (384 files) | `ROM/61/26.DAT` to `ROM/61/53.DAT` | 208 to 47824 |
| 29913–29916 (4 files) | `ROM/61/34.DAT` to `ROM/61/34.DAT` | 208 to 208 |
| 29920–30303 (384 files) | `ROM/61/59.DAT` to `ROM/61/81.DAT` | 208 to 33008 |
| 30305–30308 (4 files) | `ROM/61/62.DAT` to `ROM/61/62.DAT` | 208 to 208 |
| 30312–30695 (384 files) | `ROM/61/86.DAT` to `ROM/61/106.DAT` | 208 to 51408 |
| 30697–30700 (4 files) | `ROM/61/94.DAT` to `ROM/61/94.DAT` | 208 to 208 |
| 39275–39276 (2 files) | `ROM/90/56.DAT` to `ROM/211/25.DAT` | 244608 to 304320 |
| 39283–39298 (16 files) | `ROM/5/71.DAT` to `ROM/326/64.DAT` | 76816 to 247456 |
| 39307–39530 (224 files) | `ROM/90/58.DAT` to `ROM/91/2.DAT` | 67616 to 241824 |
| 41199–41669 (471 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 40912 |
| 41671–41710 (40 files) | `ROM/378/119.DAT` to `ROM/142/14.DAT` | 10576 to 24288 |
| 42479–42949 (471 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 40912 |
| 42951–42990 (40 files) | `ROM/378/120.DAT` to `ROM/142/22.DAT` | 10576 to 24288 |
| 43759–44229 (471 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 416 to 40912 |
| 44231–44270 (40 files) | `ROM/378/121.DAT` to `ROM/142/30.DAT` | 10576 to 24288 |
| 45039–45509 (471 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 40912 |
| 45511–45550 (40 files) | `ROM/378/122.DAT` to `ROM/142/38.DAT` | 10576 to 24288 |
| 46319–46789 (471 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 40912 |
| 46791–46830 (40 files) | `ROM/378/123.DAT` to `ROM/142/46.DAT` | 10576 to 24288 |
| 47599–48069 (471 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 40912 |
| 48071–48110 (40 files) | `ROM/378/124.DAT` to `ROM/142/54.DAT` | 10576 to 24288 |
| 48879–49349 (471 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 40912 |
| 49351–49390 (40 files) | `ROM/378/125.DAT` to `ROM/142/62.DAT` | 10576 to 24288 |
| 49442 | `ROM/118/48.DAT` | 223104 |
| 49449 | `ROM/325/120.DAT` | 289472 |
| 49475 | `ROM/118/67.DAT` | 197504 |
| 49479 | `ROM/118/71.DAT` | 289344 |
| 50189 | `ROM2/24/44.DAT` | 223088 |
| 50196 | `ROM2/26/39.DAT` | 289472 |
| 50216 | `ROM2/24/63.DAT` | 197504 |
| 50220 | `ROM/119/69.DAT` | 289344 |
| 51447–51465 (19 files) | `ROM/216/42.DAT` to `ROM/301/99.DAT` | 100880 to 573920 |
| 51467 | `ROM/304/111.DAT` | 254640 |
| 51469–51470 (2 files) | `ROM/304/113.DAT` to `ROM/306/117.DAT` | 220608 to 222112 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51795–51850 (56 files) | `ROM4/6/51.DAT` to `ROM4/2/27.DAT` | 5424 to 665648 |
| 51875–51913 (39 files) | `ROM/202/44.DAT` to `ROM4/8/14.DAT` | 5424 to 1154656 |
| 51915–51986 (72 files) | `ROM4/8/16.DAT` to `ROM4/12/28.DAT` | 5424 to 2106864 |
| 51988–52006 (19 files) | `ROM4/12/30.DAT` to `ROM4/12/48.DAT` | 5424 to 1153504 |
| 52008–52165 (158 files) | `ROM4/12/50.DAT` to `ROM4/13/9.DAT` | 5376 to 4095296 |
| 52200–52235 (36 files) | `ROM4/13/44.DAT` to `ROM/280/84.DAT` | 5424 to 1541600 |
| 52266–52270 (5 files) | `ROM4/13/79.DAT` to `ROM/204/1.DAT` | 5424 to 1446096 |
| 52272–52275 (4 files) | `ROM/162/111.DAT` to `ROM/162/114.DAT` | 81216 to 90928 |
| 52277–52280 (4 files) | `ROM/162/116.DAT` to `ROM/162/119.DAT` | 101712 to 108720 |
| 52282–52285 (4 files) | `ROM/162/121.DAT` to `ROM/162/124.DAT` | 98224 to 107936 |
| 52287–52305 (19 files) | `ROM/162/126.DAT` to `ROM/174/14.DAT` | 13520 to 168752 |
| 52307–52473 (167 files) | `ROM/306/65.DAT` to `ROM/286/97.DAT` | 5424 to 4330432 |
| 52475–52476 (2 files) | `ROM5/7/25.DAT` to `ROM5/7/26.DAT` | 717520 to 944272 |
| 52479 | `ROM5/7/29.DAT` | 568704 |
| 52482–52665 (184 files) | `ROM5/7/32.DAT` to `ROM/4/127.DAT` | 5424 to 4032416 |
| 52667–52668 (2 files) | `ROM/172/68.DAT` to `ROM8/0/63.DAT` | 164416 to 177376 |
| 52671–52721 (51 files) | `ROM/241/86.DAT` to `ROM/372/19.DAT` | 13520 to 2167264 |
| 52725–52736 (12 files) | `ROM/309/3.DAT` to `ROM/313/68.DAT` | 65168 to 637008 |
| 52739–52774 (36 files) | `ROM/320/79.DAT` to `ROM/384/122.DAT` | 14608 to 1209472 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–52970 (176 files) | `ROM9/0/28.DAT` to `ROM9/1/75.DAT` | 5424 to 2220288 |
| 52972–52975 (4 files) | `ROM9/1/77.DAT` to `ROM9/1/80.DAT` | 651152 to 2082064 |
| 52988–53161 (174 files) | `ROM9/1/93.DAT` to `ROM/289/72.DAT` | 5424 to 1380176 |
| 53163–53184 (22 files) | `ROM/293/49.DAT` to `ROM/311/1.DAT` | 149536 to 2167264 |
| 53201–53263 (63 files) | `ROM/313/33.DAT` to `ROM/380/27.DAT` | 109808 to 3687392 |
| 55297–55324 (28 files) | `ROM/169/12.DAT` to `ROM/372/33.DAT` | 5840 to 66240 |
| 55326–55328 (3 files) | `ROM/188/69.DAT` to `ROM/372/34.DAT` | 5840 to 49392 |
| 55331–55358 (28 files) | `ROM/169/21.DAT` to `ROM/169/27.DAT` | 5840 to 66240 |
| 55360–55362 (3 files) | `ROM/188/69.DAT` to `ROM/169/27.DAT` | 5840 to 49392 |
| 55365–55392 (28 files) | `ROM/169/30.DAT` to `ROM/169/36.DAT` | 5840 to 66240 |
| 55394–55396 (3 files) | `ROM/188/69.DAT` to `ROM/169/36.DAT` | 5840 to 49392 |
| 55399–55426 (28 files) | `ROM/170/41.DAT` to `ROM/170/47.DAT` | 5840 to 66240 |
| 55428–55430 (3 files) | `ROM/188/69.DAT` to `ROM/170/47.DAT` | 5840 to 49392 |
| 55433–55460 (28 files) | `ROM/170/49.DAT` to `ROM/170/55.DAT` | 5776 to 66240 |
| 55462–55464 (3 files) | `ROM/188/69.DAT` to `ROM/170/55.DAT` | 5776 to 49392 |
| 63323–67354 (4032 files) | `ROM/229/98.DAT` to `ROM/59/125.DAT` | 224 to 138464 |
| 71247–71365 (119 files) | `ROM/268/13.DAT` to `ROM/352/14.DAT` | 224 to 39728 |
| 71368–71438 (71 files) | `ROM/27/103.DAT` to `ROM/27/103.DAT` | 224 to 32400 |
| 71440–71449 (10 files) | `ROM/383/58.DAT` to `ROM/387/6.DAT` | 2272 to 27792 |
| 71458 | `ROM/27/103.DAT` | 224 |
| 71461–71682 (222 files) | `ROM/27/103.DAT` to `ROM/28/8.DAT` | 224 to 163664 |
| 71690–71694 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71696–71707 (12 files) | `ROM/383/63.DAT` to `ROM/28/8.DAT` | 53424 to 59168 |
| 71710–71714 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71716–71838 (123 files) | `ROM/28/8.DAT` to `ROM/28/53.DAT` | 224 to 54384 |
| 71840–71882 (43 files) | `ROM/28/53.DAT` to `ROM/383/25.DAT` | 224 to 31888 |
| 71885–71938 (54 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 224 to 19264 |
| 71941–71942 (2 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71945–71950 (6 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71952–71963 (12 files) | `ROM/383/68.DAT` to `ROM/28/53.DAT` | 16064 to 19264 |
| 71966–71970 (5 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71972–72094 (123 files) | `ROM/28/53.DAT` to `ROM/28/85.DAT` | 224 to 49472 |
| 72096–72195 (100 files) | `ROM/335/107.DAT` to `ROM/28/85.DAT` | 224 to 70864 |
| 72200–72201 (2 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72204–72206 (3 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72208–72219 (12 files) | `ROM/383/73.DAT` to `ROM/28/85.DAT` | 24304 to 27648 |
| 72222–72226 (5 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72228–72350 (123 files) | `ROM/28/85.DAT` to `ROM/28/117.DAT` | 256 to 38192 |
| 72352–72450 (99 files) | `ROM/28/117.DAT` to `ROM/383/15.DAT` | 256 to 36560 |
| 72452 | `ROM/28/117.DAT` | 18336 |
| 72455 | `ROM/28/117.DAT` | 18336 |
| 72457–72462 (6 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72464–72475 (12 files) | `ROM/383/78.DAT` to `ROM/28/117.DAT` | 15088 to 20704 |
| 72478–72481 (4 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72484–72665 (182 files) | `ROM/28/117.DAT` to `ROM/349/24.DAT` | 10640 to 74000 |
| 72669–72686 (18 files) | `ROM/354/95.DAT` to `ROM/357/46.DAT` | 14080 to 30240 |
| 72688–72901 (214 files) | `ROM/353/4.DAT` to `ROM/352/15.DAT` | 224 to 66640 |
| 72904–72974 (71 files) | `ROM/32/79.DAT` to `ROM/32/79.DAT` | 224 to 32304 |
| 72976–72985 (10 files) | `ROM/383/83.DAT` to `ROM/387/7.DAT` | 2272 to 28592 |
| 72994 | `ROM/32/79.DAT` | 224 |
| 72997–73218 (222 files) | `ROM/32/79.DAT` to `ROM/32/112.DAT` | 224 to 160800 |
| 73226–73230 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73232–73243 (12 files) | `ROM/383/88.DAT` to `ROM/32/112.DAT` | 53136 to 60704 |
| 73246–73250 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73252–73374 (123 files) | `ROM/32/112.DAT` to `ROM/33/29.DAT` | 224 to 53136 |
| 73376–73418 (43 files) | `ROM/33/29.DAT` to `ROM/383/30.DAT` | 224 to 29424 |
| 73421–73474 (54 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 224 to 19712 |
| 73477–73478 (2 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73481–73486 (6 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73488–73499 (12 files) | `ROM/383/93.DAT` to `ROM/33/29.DAT` | 15872 to 19712 |
| 73502–73506 (5 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73508–73630 (123 files) | `ROM/33/29.DAT` to `ROM/33/61.DAT` | 224 to 49408 |
| 73632–73731 (100 files) | `ROM/336/1.DAT` to `ROM/33/61.DAT` | 224 to 59424 |
| 73736–73737 (2 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73740–73742 (3 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73744–73755 (12 files) | `ROM/383/98.DAT` to `ROM/33/61.DAT` | 23344 to 26960 |
| 73758–73762 (5 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73764–73886 (123 files) | `ROM/33/61.DAT` to `ROM/33/93.DAT` | 256 to 36064 |
| 73888–73986 (99 files) | `ROM/33/93.DAT` to `ROM/383/16.DAT` | 256 to 33968 |
| 73988 | `ROM/33/93.DAT` | 17024 |
| 73991 | `ROM/33/93.DAT` | 17024 |
| 73993–73998 (6 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 74000–74011 (12 files) | `ROM/383/103.DAT` to `ROM/33/93.DAT` | 15280 to 19600 |
| 74014–74017 (4 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 74020–74201 (182 files) | `ROM/33/93.DAT` to `ROM/349/26.DAT` | 10640 to 74000 |
| 74205–74222 (18 files) | `ROM/354/96.DAT` to `ROM/357/51.DAT` | 14080 to 30240 |
| 74224–74437 (214 files) | `ROM/353/5.DAT` to `ROM/352/16.DAT` | 224 to 66640 |
| 74440–74510 (71 files) | `ROM/37/52.DAT` to `ROM/37/52.DAT` | 224 to 34416 |
| 74512–74521 (10 files) | `ROM/383/108.DAT` to `ROM/387/8.DAT` | 2272 to 28128 |
| 74530 | `ROM/37/52.DAT` | 224 |
| 74533–74754 (222 files) | `ROM/37/52.DAT` to `ROM/37/84.DAT` | 224 to 165520 |
| 74762–74766 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74768–74779 (12 files) | `ROM/383/113.DAT` to `ROM/37/84.DAT` | 55312 to 62800 |
| 74782–74786 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74788–74910 (123 files) | `ROM/37/84.DAT` to `ROM/38/0.DAT` | 224 to 55312 |
| 74912–74954 (43 files) | `ROM/38/0.DAT` to `ROM/383/35.DAT` | 224 to 33680 |
| 74957–75010 (54 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 224 to 20592 |
| 75013–75014 (2 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75017–75022 (6 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75024–75035 (12 files) | `ROM/383/118.DAT` to `ROM/38/0.DAT` | 16288 to 20592 |
| 75038–75042 (5 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75044–75166 (123 files) | `ROM/38/0.DAT` to `ROM/38/31.DAT` | 224 to 49392 |
| 75168–75267 (100 files) | `ROM/336/23.DAT` to `ROM/38/31.DAT` | 224 to 71088 |
| 75272–75273 (2 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75276–75278 (3 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75280–75291 (12 files) | `ROM/383/123.DAT` to `ROM/38/31.DAT` | 24336 to 28416 |
| 75294–75298 (5 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75300–75422 (123 files) | `ROM/38/31.DAT` to `ROM/38/62.DAT` | 256 to 38576 |
| 75424–75522 (99 files) | `ROM/38/62.DAT` to `ROM/383/17.DAT` | 256 to 38704 |
| 75524 | `ROM/38/62.DAT` | 17744 |
| 75527 | `ROM/38/62.DAT` | 17744 |
| 75529–75534 (6 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75536–75547 (12 files) | `ROM/384/0.DAT` to `ROM/38/62.DAT` | 15936 to 21152 |
| 75550–75553 (4 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75556–75737 (182 files) | `ROM/38/62.DAT` to `ROM/349/28.DAT` | 10640 to 74000 |
| 75741–75758 (18 files) | `ROM/354/97.DAT` to `ROM/357/56.DAT` | 14080 to 30240 |
| 75760–75973 (214 files) | `ROM/353/6.DAT` to `ROM/352/17.DAT` | 224 to 66640 |
| 75976–76046 (71 files) | `ROM/42/25.DAT` to `ROM/42/25.DAT` | 224 to 33888 |
| 76048–76057 (10 files) | `ROM/384/5.DAT` to `ROM/387/9.DAT` | 2048 to 28128 |
| 76066 | `ROM/42/25.DAT` | 224 |
| 76069–76290 (222 files) | `ROM/42/25.DAT` to `ROM/42/57.DAT` | 224 to 163200 |
| 76298–76302 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76304–76315 (12 files) | `ROM/384/10.DAT` to `ROM/42/57.DAT` | 53552 to 61712 |
| 76318–76322 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76324–76446 (123 files) | `ROM/42/57.DAT` to `ROM/42/101.DAT` | 224 to 53552 |
| 76448–76490 (43 files) | `ROM/42/101.DAT` to `ROM/383/40.DAT` | 224 to 30672 |
| 76493–76546 (54 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 224 to 19760 |
| 76549–76550 (2 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76553–76558 (6 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76560–76571 (12 files) | `ROM/384/15.DAT` to `ROM/42/101.DAT` | 14944 to 19056 |
| 76574–76578 (5 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76580–76702 (123 files) | `ROM/42/101.DAT` to `ROM/43/4.DAT` | 224 to 50752 |
| 76704–76803 (100 files) | `ROM/336/45.DAT` to `ROM/43/4.DAT` | 224 to 61680 |
| 76808–76809 (2 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76812–76814 (3 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76816–76827 (12 files) | `ROM/384/20.DAT` to `ROM/43/4.DAT` | 23728 to 28016 |
| 76830–76834 (5 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76836–76958 (123 files) | `ROM/43/4.DAT` to `ROM/43/35.DAT` | 256 to 35696 |
| 76960–77058 (99 files) | `ROM/43/35.DAT` to `ROM/383/18.DAT` | 256 to 35856 |
| 77060 | `ROM/43/35.DAT` | 17296 |
| 77063 | `ROM/43/35.DAT` | 17296 |
| 77065–77070 (6 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 77072–77083 (12 files) | `ROM/384/25.DAT` to `ROM/43/35.DAT` | 15360 to 20816 |
| 77086–77089 (4 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 77092–77273 (182 files) | `ROM/43/35.DAT` to `ROM/349/30.DAT` | 10640 to 74000 |
| 77277–77294 (18 files) | `ROM/354/98.DAT` to `ROM/357/61.DAT` | 14080 to 30240 |
| 77296–77509 (214 files) | `ROM/353/7.DAT` to `ROM/352/18.DAT` | 224 to 66640 |
| 77512–77582 (71 files) | `ROM/46/114.DAT` to `ROM/46/114.DAT` | 224 to 35872 |
| 77584–77593 (10 files) | `ROM/384/30.DAT` to `ROM/387/10.DAT` | 2496 to 29824 |
| 77602 | `ROM/46/114.DAT` | 224 |
| 77605–77826 (222 files) | `ROM/46/114.DAT` to `ROM/47/18.DAT` | 224 to 130176 |
| 77834–77838 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77840–77851 (12 files) | `ROM/384/35.DAT` to `ROM/47/18.DAT` | 33984 to 42864 |
| 77854–77858 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77860–77982 (123 files) | `ROM/47/18.DAT` to `ROM/47/62.DAT` | 224 to 33984 |
| 77984–78026 (43 files) | `ROM/47/62.DAT` to `ROM/383/45.DAT` | 224 to 24368 |
| 78029–78082 (54 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 224 to 12576 |
| 78085–78086 (2 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78089–78094 (6 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78096–78107 (12 files) | `ROM/384/40.DAT` to `ROM/47/62.DAT` | 9040 to 12208 |
| 78110–78114 (5 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78116–78238 (123 files) | `ROM/47/62.DAT` to `ROM/47/93.DAT` | 224 to 33248 |
| 78240–78339 (100 files) | `ROM/336/70.DAT` to `ROM/47/93.DAT` | 224 to 50000 |
| 78344–78345 (2 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78348–78350 (3 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78352–78363 (12 files) | `ROM/384/45.DAT` to `ROM/47/93.DAT` | 14240 to 17696 |
| 78366–78370 (5 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78372–78494 (123 files) | `ROM/47/93.DAT` to `ROM/47/124.DAT` | 256 to 32800 |
| 78496–78594 (99 files) | `ROM/47/124.DAT` to `ROM/383/19.DAT` | 256 to 33600 |
| 78596 | `ROM/47/124.DAT` | 11408 |
| 78599 | `ROM/47/124.DAT` | 11408 |
| 78601–78606 (6 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78608–78619 (12 files) | `ROM/384/50.DAT` to `ROM/47/124.DAT` | 9648 to 15328 |
| 78622–78625 (4 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78628–78809 (182 files) | `ROM/47/124.DAT` to `ROM/349/32.DAT` | 10640 to 74000 |
| 78813–78830 (18 files) | `ROM/354/99.DAT` to `ROM/357/68.DAT` | 14080 to 30240 |
| 78832–79045 (214 files) | `ROM/353/8.DAT` to `ROM/352/19.DAT` | 224 to 66640 |
| 79048–79118 (71 files) | `ROM/51/110.DAT` to `ROM/51/110.DAT` | 224 to 32736 |
| 79120–79129 (10 files) | `ROM/384/55.DAT` to `ROM/387/11.DAT` | 2320 to 28832 |
| 79138 | `ROM/51/110.DAT` | 224 |
| 79141–79362 (222 files) | `ROM/51/110.DAT` to `ROM/52/14.DAT` | 224 to 166976 |
| 79370–79374 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79376–79387 (12 files) | `ROM/384/60.DAT` to `ROM/52/14.DAT` | 53616 to 60256 |
| 79390–79394 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79396–79518 (123 files) | `ROM/52/14.DAT` to `ROM/52/58.DAT` | 224 to 53616 |
| 79520–79562 (43 files) | `ROM/52/58.DAT` to `ROM/383/50.DAT` | 224 to 31120 |
| 79565–79618 (54 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 224 to 19920 |
| 79621–79622 (2 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79625–79630 (6 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79632–79643 (12 files) | `ROM/384/65.DAT` to `ROM/52/58.DAT` | 15872 to 19920 |
| 79646–79650 (5 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79652–79774 (123 files) | `ROM/52/58.DAT` to `ROM/52/89.DAT` | 224 to 51584 |
| 79776–79875 (100 files) | `ROM/336/94.DAT` to `ROM/52/89.DAT` | 224 to 60992 |
| 79880–79881 (2 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79884–79886 (3 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79888–79899 (12 files) | `ROM/384/70.DAT` to `ROM/52/89.DAT` | 23760 to 27568 |
| 79902–79906 (5 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79908–80030 (123 files) | `ROM/52/89.DAT` to `ROM/52/120.DAT` | 256 to 36576 |
| 80032–80130 (99 files) | `ROM/52/120.DAT` to `ROM/383/20.DAT` | 256 to 37008 |
| 80132 | `ROM/52/120.DAT` | 17536 |
| 80135 | `ROM/52/120.DAT` | 17536 |
| 80137–80142 (6 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80144–80155 (12 files) | `ROM/384/75.DAT` to `ROM/52/120.DAT` | 15488 to 20848 |
| 80158–80161 (4 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80164–80345 (182 files) | `ROM/52/120.DAT` to `ROM/349/34.DAT` | 10640 to 74000 |
| 80349–80366 (18 files) | `ROM/354/100.DAT` to `ROM/357/73.DAT` | 14080 to 30240 |
| 80368–80581 (214 files) | `ROM/353/9.DAT` to `ROM/352/20.DAT` | 224 to 66640 |
| 80584–80654 (71 files) | `ROM/56/80.DAT` to `ROM/56/80.DAT` | 224 to 31360 |
| 80656–80665 (10 files) | `ROM/384/80.DAT` to `ROM/387/12.DAT` | 1808 to 28128 |
| 80674 | `ROM/56/80.DAT` | 224 |
| 80677–80898 (222 files) | `ROM/56/80.DAT` to `ROM/56/112.DAT` | 224 to 174032 |
| 80906–80910 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80912–80923 (12 files) | `ROM/384/85.DAT` to `ROM/56/112.DAT` | 57264 to 63728 |
| 80926–80930 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80932–81054 (123 files) | `ROM/56/112.DAT` to `ROM/57/28.DAT` | 224 to 57264 |
| 81056–81098 (43 files) | `ROM/57/28.DAT` to `ROM/383/55.DAT` | 224 to 32256 |
| 81101–81154 (54 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 224 to 19312 |
| 81157–81158 (2 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81161–81166 (6 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81168–81179 (12 files) | `ROM/384/90.DAT` to `ROM/57/28.DAT` | 16080 to 19312 |
| 81182–81186 (5 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81188–81310 (123 files) | `ROM/57/28.DAT` to `ROM/57/59.DAT` | 224 to 52400 |
| 81312–81411 (100 files) | `ROM/336/116.DAT` to `ROM/57/59.DAT` | 224 to 74688 |
| 81416–81417 (2 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81420–81422 (3 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81424–81435 (12 files) | `ROM/384/95.DAT` to `ROM/57/59.DAT` | 26336 to 31056 |
| 81438–81442 (5 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81444–81566 (123 files) | `ROM/57/59.DAT` to `ROM/57/90.DAT` | 256 to 37152 |
| 81568–81666 (99 files) | `ROM/57/90.DAT` to `ROM/383/21.DAT` | 256 to 36496 |
| 81668 | `ROM/57/90.DAT` | 17888 |
| 81671 | `ROM/57/90.DAT` | 17888 |
| 81673–81678 (6 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81680–81691 (12 files) | `ROM/384/100.DAT` to `ROM/57/90.DAT` | 16752 to 21040 |
| 81694–81697 (4 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81700–81881 (182 files) | `ROM/57/90.DAT` to `ROM/349/36.DAT` | 10640 to 74000 |
| 81885–81902 (18 files) | `ROM/354/101.DAT` to `ROM/357/78.DAT` | 14080 to 30240 |
| 81904–82003 (100 files) | `ROM/353/10.DAT` to `ROM/314/31.DAT` | 10000 to 66640 |
| 82005–82036 (32 files) | `ROM/306/38.DAT` to `ROM/376/74.DAT` | 16400 to 44240 |
| 82039–82040 (2 files) | `ROM/385/86.DAT` to `ROM/385/87.DAT` | 22112 to 70304 |
| 82042–82158 (117 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 42256 |
| 82160–82259 (100 files) | `ROM/353/11.DAT` to `ROM/314/35.DAT` | 592 to 66640 |
| 82261–82292 (32 files) | `ROM/306/39.DAT` to `ROM/376/76.DAT` | 16400 to 44240 |
| 82295–82296 (2 files) | `ROM/385/88.DAT` to `ROM/385/89.DAT` | 22112 to 70304 |
| 82298–82414 (117 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 54624 |
| 82416–82515 (100 files) | `ROM/353/12.DAT` to `ROM/314/39.DAT` | 592 to 66640 |
| 82517–82548 (32 files) | `ROM/306/40.DAT` to `ROM/376/78.DAT` | 16400 to 44240 |
| 82551–82552 (2 files) | `ROM/385/90.DAT` to `ROM/385/91.DAT` | 22112 to 70304 |
| 82554–82670 (117 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 54624 |
| 82672–82771 (100 files) | `ROM/353/13.DAT` to `ROM/314/43.DAT` | 592 to 66640 |
| 82773–82804 (32 files) | `ROM/306/41.DAT` to `ROM/376/80.DAT` | 16400 to 44240 |
| 82807–82808 (2 files) | `ROM/385/92.DAT` to `ROM/385/93.DAT` | 22112 to 70304 |
| 82810–82926 (117 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 54624 |
| 82928–83027 (100 files) | `ROM/353/14.DAT` to `ROM/314/47.DAT` | 592 to 66640 |
| 83029–83060 (32 files) | `ROM/306/42.DAT` to `ROM/376/82.DAT` | 16400 to 44240 |
| 83063–83064 (2 files) | `ROM/385/94.DAT` to `ROM/385/95.DAT` | 22112 to 70304 |
| 83066–83182 (117 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 54624 |
| 83184–83283 (100 files) | `ROM/353/15.DAT` to `ROM/314/51.DAT` | 592 to 66640 |
| 83285–83316 (32 files) | `ROM/306/43.DAT` to `ROM/376/84.DAT` | 16400 to 44240 |
| 83319–83320 (2 files) | `ROM/385/96.DAT` to `ROM/385/97.DAT` | 22112 to 70304 |
| 83322–83438 (117 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 54624 |
| 83440–83539 (100 files) | `ROM/353/16.DAT` to `ROM/314/55.DAT` | 592 to 66640 |
| 83541–83572 (32 files) | `ROM/306/44.DAT` to `ROM/376/86.DAT` | 16400 to 44240 |
| 83575–83576 (2 files) | `ROM/385/98.DAT` to `ROM/385/99.DAT` | 22112 to 70304 |
| 83578–83694 (117 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 54624 |
| 83696–83790 (95 files) | `ROM/353/17.DAT` to `ROM/59/125.DAT` | 592 to 66640 |
| 87815 | `ROM9/0/1.DAT` | 543424 |
| 98787–100028 (1242 files) | `ROM/27/103.DAT` to `ROM/310/13.DAT` | 224 to 2131392 |
| 100035–100099 (65 files) | `ROM/341/100.DAT` to `ROM/380/3.DAT` | 13552 to 1460800 |
| 100507–100519 (13 files) | `ROM/321/64.DAT` to `ROM/378/110.DAT` | 5776 to 53440 |
| 101739–101904 (166 files) | `ROM/345/47.DAT` to `ROM/384/107.DAT` | 40208 to 2489872 |
| 102705–102737 (33 files) | `ROM/351/100.DAT` to `ROM/372/17.DAT` | 50240 to 548352 |
| 102739–102743 (5 files) | `ROM/375/105.DAT` to `ROM/384/109.DAT` | 206624 to 483536 |
| 102768 | `ROM/351/104.DAT` | 222080 |
| 102962–103024 (63 files) | `ROM/27/103.DAT` to `ROM/27/103.DAT` | 224 to 224 |
| 103026–103088 (63 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 103090–103152 (63 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 103154–103216 (63 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 103218–103280 (63 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 103282–103344 (63 files) | `ROM/32/79.DAT` to `ROM/32/79.DAT` | 224 to 224 |
| 103346–103408 (63 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 103410–103472 (63 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 103474–103536 (63 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 103538–103600 (63 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 103602–103664 (63 files) | `ROM/37/52.DAT` to `ROM/37/52.DAT` | 224 to 224 |
| 103666–103728 (63 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 103730–103792 (63 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 103794–103856 (63 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 103858–103920 (63 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 103922–103984 (63 files) | `ROM/42/25.DAT` to `ROM/42/25.DAT` | 224 to 224 |
| 103986–104048 (63 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 104050–104112 (63 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 104114–104176 (63 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 104178–104240 (63 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 104242–104304 (63 files) | `ROM/46/114.DAT` to `ROM/46/114.DAT` | 224 to 224 |
| 104306–104368 (63 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 104370–104432 (63 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 104434–104496 (63 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 104498–104560 (63 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 104562–104624 (63 files) | `ROM/51/110.DAT` to `ROM/51/110.DAT` | 224 to 224 |
| 104626–104688 (63 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 104690–104752 (63 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 104754–104816 (63 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 104818–104880 (63 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 104882–104944 (63 files) | `ROM/56/80.DAT` to `ROM/56/80.DAT` | 224 to 224 |
| 104946–105008 (63 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 105010–105072 (63 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 105074–105136 (63 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 105138–105248 (111 files) | `ROM/57/90.DAT` to `ROM/31/26.DAT` | 592 to 31328 |
| 105252–105253 (2 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 105255–105275 (21 files) | `ROM/108/124.DAT` to `ROM/387/73.DAT` | 592 to 25248 |
| 105278–105280 (3 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 105283–105284 (2 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 105286–105484 (199 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 105486–105499 (14 files) | `ROM/385/30.DAT` to `ROM/385/30.DAT` | 10800 to 10800 |
| 105501–105548 (48 files) | `ROM/370/94.DAT` to `ROM/36/2.DAT` | 592 to 31328 |
| 105552–105553 (2 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 105555–105575 (21 files) | `ROM/110/43.DAT` to `ROM/387/74.DAT` | 592 to 25248 |
| 105578–105580 (3 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 105583–105584 (2 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 105586–105784 (199 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 105786–105799 (14 files) | `ROM/385/31.DAT` to `ROM/385/31.DAT` | 10800 to 10800 |
| 105801–105848 (48 files) | `ROM/370/95.DAT` to `ROM/40/97.DAT` | 592 to 31328 |
| 105852–105853 (2 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 105855–105875 (21 files) | `ROM/111/90.DAT` to `ROM/387/75.DAT` | 592 to 25248 |
| 105878–105880 (3 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 105883–105884 (2 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 105886–106084 (199 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 106086–106099 (14 files) | `ROM/385/32.DAT` to `ROM/385/32.DAT` | 10800 to 10800 |
| 106101–106148 (48 files) | `ROM/370/96.DAT` to `ROM/45/70.DAT` | 592 to 31328 |
| 106152–106153 (2 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 106155–106175 (21 files) | `ROM/112/125.DAT` to `ROM/387/76.DAT` | 592 to 25248 |
| 106178–106180 (3 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 106183–106184 (2 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 106186–106384 (199 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 106386–106399 (14 files) | `ROM/385/33.DAT` to `ROM/385/33.DAT` | 10800 to 10800 |
| 106401–106448 (48 files) | `ROM/370/97.DAT` to `ROM/50/31.DAT` | 592 to 31328 |
| 106452–106453 (2 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 106455–106475 (21 files) | `ROM/114/38.DAT` to `ROM/387/77.DAT` | 592 to 25248 |
| 106478–106480 (3 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 106483–106484 (2 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 106486–106684 (199 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 106686–106699 (14 files) | `ROM/385/34.DAT` to `ROM/385/34.DAT` | 10800 to 10800 |
| 106701–106748 (48 files) | `ROM/370/98.DAT` to `ROM/55/27.DAT` | 592 to 31328 |
| 106752–106753 (2 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 106755–106775 (21 files) | `ROM/115/85.DAT` to `ROM/387/78.DAT` | 592 to 25248 |
| 106778–106780 (3 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 106783–106784 (2 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 106786–106984 (199 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 106986–106999 (14 files) | `ROM/385/35.DAT` to `ROM/385/35.DAT` | 10800 to 10800 |
| 107001–107048 (48 files) | `ROM/370/99.DAT` to `ROM/59/125.DAT` | 592 to 31328 |
| 107052–107053 (2 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 107055–107075 (21 files) | `ROM/116/126.DAT` to `ROM/387/79.DAT` | 592 to 25248 |
| 107078–107080 (3 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 107083–107084 (2 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 107086–107284 (199 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 107286–107299 (14 files) | `ROM/385/36.DAT` to `ROM/385/36.DAT` | 10800 to 10800 |
| 107301–107346 (46 files) | `ROM/370/100.DAT` to `ROM/382/120.DAT` | 10560 to 31328 |
| 107355–107375 (21 files) | `ROM/29/36.DAT` to `ROM/387/80.DAT` | 10560 to 38416 |
| 107386–107584 (199 files) | `ROM/29/24.DAT` to `ROM/29/24.DAT` | 12240 to 12240 |
| 107586–107599 (14 files) | `ROM/29/21.DAT` to `ROM/29/21.DAT` | 11792 to 11792 |
| 107601–107646 (46 files) | `ROM/370/101.DAT` to `ROM/382/121.DAT` | 10560 to 31328 |
| 107655–107675 (21 files) | `ROM/34/12.DAT` to `ROM/387/81.DAT` | 10560 to 38416 |
| 107686–107884 (199 files) | `ROM/34/0.DAT` to `ROM/34/0.DAT` | 11904 to 11904 |
| 107886–107899 (14 files) | `ROM/33/125.DAT` to `ROM/33/125.DAT` | 11792 to 11792 |
| 107901–107946 (46 files) | `ROM/370/102.DAT` to `ROM/382/122.DAT` | 10560 to 31328 |
| 107955–107975 (21 files) | `ROM/38/108.DAT` to `ROM/387/82.DAT` | 10560 to 38416 |
| 107986–108184 (199 files) | `ROM/38/96.DAT` to `ROM/38/96.DAT` | 12192 to 12192 |
| 108186–108199 (14 files) | `ROM/38/93.DAT` to `ROM/38/93.DAT` | 11792 to 11792 |
| 108201–108246 (46 files) | `ROM/370/103.DAT` to `ROM/382/123.DAT` | 10560 to 31328 |
| 108255–108275 (21 files) | `ROM/43/81.DAT` to `ROM/387/83.DAT` | 10560 to 38416 |
| 108286–108484 (199 files) | `ROM/43/69.DAT` to `ROM/43/69.DAT` | 12192 to 12192 |
| 108486–108499 (14 files) | `ROM/43/66.DAT` to `ROM/43/66.DAT` | 11792 to 11792 |
| 108501–108546 (46 files) | `ROM/370/104.DAT` to `ROM/382/124.DAT` | 10560 to 31328 |
| 108555–108575 (21 files) | `ROM/48/42.DAT` to `ROM/387/84.DAT` | 10560 to 38416 |
| 108586–108784 (199 files) | `ROM/48/30.DAT` to `ROM/48/30.DAT` | 11904 to 11904 |
| 108786–108799 (14 files) | `ROM/48/27.DAT` to `ROM/48/27.DAT` | 11792 to 11792 |
| 108801–108846 (46 files) | `ROM/370/105.DAT` to `ROM/382/125.DAT` | 10560 to 31328 |
| 108855–108875 (21 files) | `ROM/53/38.DAT` to `ROM/387/85.DAT` | 10560 to 38416 |
| 108886–109084 (199 files) | `ROM/53/26.DAT` to `ROM/53/26.DAT` | 12192 to 12192 |
| 109086–109099 (14 files) | `ROM/53/23.DAT` to `ROM/53/23.DAT` | 11792 to 11792 |
| 109101–109146 (46 files) | `ROM/370/106.DAT` to `ROM/382/126.DAT` | 10560 to 43552 |
| 109155–109175 (21 files) | `ROM/58/8.DAT` to `ROM/387/86.DAT` | 10560 to 38416 |
| 109186–109384 (199 files) | `ROM/57/124.DAT` to `ROM/57/124.DAT` | 12192 to 12192 |
| 109386–109399 (14 files) | `ROM/57/121.DAT` to `ROM/57/121.DAT` | 11792 to 11792 |

</details>
<!-- xidats:generated:end files -->
