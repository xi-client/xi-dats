# Avatar preview models (DMB and DMP)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 160 files under 160 file IDs, from 31104 to 31263 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 149520 to 3430740 bytes |
<!-- xidats:generated:end info -->

## What it is

These paired files hold the body and head models used by the character preview.
DMB contains textures, shaders, bind matrices, names, and links between model parts.
DMP contains shapes, skeletons, and skin weights, which make vertices follow bones.
The client requests each pair when selecting a race or head and combines it with [avatar motion](AvatarMotion.md).
A shader supplies the color, lighting, and texture settings used to draw a shape.

## Layout

All multibyte numbers are little-endian. A `float` is IEEE 754 binary32.
Offsets below start at the containing struct, except `DmbHeader`, which starts at file offset zero.
The first file has signature `DMB\0`; its companion is the next file id and has no whole-file header.
All 80 companions begin with shape flag 4; that first word is not a file version.
`0xEFBEDDBA` is an unset pointer marker, not a byte offset.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct DmbHeader {
    uint32_t signature; // +0x00
    uint32_t headerWord; // +0x04
    uint32_t modelAllocation; // +0x08
    uint32_t extraAllocation; // +0x0C
    uint32_t type; // +0x10
    uint32_t id; // +0x14
    uint32_t validate; // +0x18
    uint32_t destroy; // +0x1C
    uint32_t print; // +0x20
    uint8_t active; // +0x24
    uint8_t activePadding[3]; // +0x25
    uint32_t update; // +0x28
    uint32_t textures; // +0x2C
    uint32_t textureFlags; // +0x30
    uint32_t textureCount; // +0x34
    uint32_t textureCapacity; // +0x38
    uint32_t shaders; // +0x3C
    uint32_t shaderFlags; // +0x40
    uint32_t shaderCount; // +0x44
    uint32_t shaderCapacity; // +0x48
    uint32_t updaters; // +0x4C
    uint32_t updaterFlags; // +0x50
    uint32_t updaterCount; // +0x54
    uint32_t updaterCapacity; // +0x58
    uint32_t shapes; // +0x5C
    uint32_t matrices; // +0x60
    uint32_t shapeFlags; // +0x64
    uint32_t shapeCount; // +0x68
    uint32_t shapeCapacity; // +0x6C
    uint32_t auxiliary; // +0x70
    uint32_t auxiliaryFlags; // +0x74
    uint32_t auxiliaryCount; // +0x78
    uint32_t auxiliaryCapacity; // +0x7C
    uint32_t tags; // +0x80
    uint32_t tagTypes; // +0x84
    uint32_t tagIndices; // +0x88
    uint32_t tagCount; // +0x8C
    uint32_t tagCapacity; // +0x90
    uint32_t files; // +0x94
    uint32_t fileTypes; // +0x98
    uint32_t fileIndices; // +0x9C
    uint32_t fileCount; // +0xA0
    uint32_t fileCapacity; // +0xA4
    uint32_t shaderIndices; // +0xA8
    uint32_t sceneIndices; // +0xAC
    uint32_t shapeIndices; // +0xB0
    uint32_t sceneCount; // +0xB4
    uint32_t flags; // +0xB8
}; // 0xbc bytes

struct Texture {
    uint32_t type; // +0x00
    uint32_t id; // +0x04
    uint32_t validate; // +0x08
    uint32_t destroy; // +0x0C
    uint32_t print; // +0x10
    uint32_t textureId; // +0x14
    uint32_t paletteId; // +0x18
    uint32_t imageReference; // +0x1C
    uint32_t flags; // +0x20
}; // 0x24 bytes

struct Image {
    uint32_t type; // +0x00
    uint32_t id; // +0x04
    uint32_t validate; // +0x08
    uint32_t destroy; // +0x0C
    uint32_t print; // +0x10
    uint8_t flags; // +0x14
    uint8_t padding[3]; // +0x15
    uint32_t name; // +0x18
    uint32_t width; // +0x1C
    uint32_t height; // +0x20
    uint32_t channels; // +0x24
    uint32_t pixels; // +0x28
    uint32_t scanOrder; // +0x2C
    uint32_t paletteEntryBytes; // +0x30
    uint32_t paletteCount; // +0x34
    uint32_t palette; // +0x38
}; // 0x3c bytes

struct Material {
    uint32_t type; // +0x00
    uint32_t id; // +0x04
    uint32_t validate; // +0x08
    uint32_t destroy; // +0x0C
    uint32_t print; // +0x10
    float color[3]; // +0x14
    float ambient; // +0x20
    float diffuse; // +0x24
    float specular; // +0x28
    float shininess; // +0x2C
    float transparency; // +0x30
    uint8_t metallic; // +0x34
    uint8_t padding[3]; // +0x35
}; // 0x38 bytes

struct GenericShader {
    uint32_t type; // +0x00
    uint32_t id; // +0x04
    uint32_t validate; // +0x08
    uint32_t destroy; // +0x0C
    uint32_t print; // +0x10
    Material material; // +0x14
    uint32_t colorTexture; // +0x4C
    uint32_t environmentTexture; // +0x50
    uint32_t bumpTexture; // +0x54
    uint32_t phongTexture; // +0x58
    uint32_t phongMaskTexture; // +0x5C
    uint32_t maskTexture; // +0x60
    uint32_t refractTexture; // +0x64
    float maskOffset; // +0x68
    float environmentStrength; // +0x6C
    float bumpStrength; // +0x70
    float phongStrength; // +0x74
    float refractStrength; // +0x78
    float refractLevel; // +0x7C
    float phongSize; // +0x80
    uint32_t bitFlags; // +0x84
    uint32_t cull; // +0x88
    uint32_t visible; // +0x8C
    uint32_t decal; // +0x90
    uint32_t clamp; // +0x94
    uint32_t useLights; // +0x98
    uint32_t twoSide; // +0x9C
    uint32_t alphaBlendFlags; // +0xA0
    uint32_t useAlphaTest; // +0xA4
    uint32_t useVertexColors; // +0xA8
    uint32_t ambientTexture1; // +0xAC
    uint32_t ambientTexture2; // +0xB0
    uint32_t ambientMapCount; // +0xB4
    float position[30]; // +0xB8
    float weight[10]; // +0x130
    int32_t image[10]; // +0x158
}; // 0x180 bytes

struct SamplingShader {
    uint32_t type; // +0x00
    uint32_t id; // +0x04
    uint32_t validate; // +0x08
    uint32_t destroy; // +0x0C
    uint32_t print; // +0x10
    Material material; // +0x14
    uint32_t cull; // +0x4C
    uint32_t colorTexture; // +0x50
    uint32_t phongTexture; // +0x54
    float backFactor; // +0x58
    float color[64]; // +0x5C
    float phongSize; // +0x15C
    float phongStrength; // +0x160
    uint32_t alphaBlendFlags; // +0x164
    uint32_t clamp; // +0x168
}; // 0x16c bytes

struct AnisotropicShader {
    uint32_t type; // +0x00
    uint32_t id; // +0x04
    uint32_t validate; // +0x08
    uint32_t destroy; // +0x0C
    uint32_t print; // +0x10
    Material material; // +0x14
    uint32_t cull; // +0x4C
    uint32_t visible; // +0x50
    uint32_t useAlphaTest; // +0x54
    uint32_t mode; // +0x58
    uint32_t clamp; // +0x5C
    uint32_t colorTexture; // +0x60
    uint32_t anisoTexture; // +0x64
    uint32_t bitFlags; // +0x68
}; // 0x6c bytes

struct Matrix {
    float value[16]; // +0x00
}; // 0x40 bytes

struct ResourceBlockHeader {
    uint32_t flags; // +0x00
    uint32_t payloadBytes; // +0x04
    char resourceName[8]; // +0x08
    float translation[3]; // +0x10
    float translationW; // +0x1C
    float rotation[4]; // +0x20
    float scale[3]; // +0x30
    float scaleW; // +0x3C
}; // 0x40 bytes

struct PayloadHeader {
    char signature[4]; // +0x00
    uint32_t options; // +0x04
    uint32_t type; // +0x08
    uint32_t version; // +0x0C
}; // 0x10 bytes

struct PayloadDescription {
    char description[80]; // +0x00
}; // 0x50 bytes

struct VertexArrayHeader {
    int32_t vertexCount; // +0x00
    int32_t attributeCount; // +0x04
}; // 0x8 bytes

struct VertexAttributeHeader {
    int32_t slot; // +0x00
    int32_t components; // +0x04
}; // 0x8 bytes

struct Mesh {
    int32_t wordCount; // +0x00
}; // 0x4 bytes

struct MeshGroup {
    int32_t indexCount; // +0x00
}; // 0x4 bytes

struct MeshSubdivision {
    int32_t subdivisions; // +0x00
}; // 0x4 bytes

struct Skeleton {
    int32_t boneCount; // +0x00
}; // 0x4 bytes

struct Bone {
    float translation[3]; // +0x00
    float rotation[4]; // +0x0C
    float scale[3]; // +0x1C
    int32_t translationChannels; // +0x28
    int32_t rotationChannels; // +0x2C
    int32_t scaleChannels; // +0x30
    int32_t radius; // +0x34
    int32_t influence; // +0x38
    int32_t parent; // +0x3C
}; // 0x40 bytes

struct Skin {
    int32_t clusterCount; // +0x00
    int32_t idMax; // +0x04
}; // 0x8 bytes

struct Cluster {
    int32_t bone; // +0x00
    int32_t valueCount; // +0x04
}; // 0x8 bytes

#pragma pack(pop)
```

The DMB sections follow this order:

| Section | Start and size |
|---|---|
| `DmbHeader` | 0x00, 0xBC bytes |
| Alignment | Round 0xBC up to 0xC0 |
| Word tables | Adjacent arrays below, four bytes per entry |
| Textures | Align to 16 bytes; `textureCount` texture records with their images and pixels |
| Shaders | Align to 16 bytes; `max(shaderCount, shaderCapacity)` records |
| Matrices | Align to 16 bytes; one 64-byte matrix for each unset matrix-table entry |
| Strings | Align to 16 bytes; `tagCount` tag strings, then `fileCount` file names |

For each component, `N = max(count, capacity)`.
The tables occupy these exact positions in the sequence, without alignment between arrays:

| Arrays, in order | Entries in each array |
|---|---|
| textures, textureFlags | texture N |
| shaders, shaderFlags | shader N |
| updaters, updaterFlags | updater N |
| shapes, matrices, shapeFlags | shape N |
| auxiliary, auxiliaryFlags | auxiliary N |
| tags, tagTypes, tagIndices | tag N |
| files, fileTypes, fileIndices | file N |
| shaderIndices, shapeIndices | shape N |
| sceneIndices | `max(shapeCapacity, sceneCount)` |

Each texture record is followed immediately by an image record unless `imageReference == 0xFFFFFFFF`.
If image `pixels == 0xEFBEDDBA`, align to 16 bytes and consume `width * height * channels` pixel bytes.
Image `pixels == 0xFFFFFFFF` consumes no pixels; another value selects an earlier texture's pixel data.
If image `palette != 0xFFFFFFFF`, align to 16 bytes and consume `paletteEntryBytes * paletteCount` bytes.
There is no alignment between successive texture records beyond these pixel and palette rules.
Every installed image has inline pixels.

Shader type selects `GenericShader` (0xF0001, 0x180 bytes), `SamplingShader` (0xF0002, 0x16C), or `AnisotropicShader` (0xF0005, 0x6C).
Shader records have no padding between them.
Each texture reference is a zero-based texture index or `0xEFBEDDBA` for no texture.

Tag and file strings are ASCII, NUL-terminated, and individually padded to four bytes.
Alignment bytes have value 0xAD, including string padding.
The final string reaches DMB EOF after its padding.

DMP contains `shapeCount` shape blocks, then the updater blocks selected by file names.
Each block begins on a 16-byte boundary with `ResourceBlockHeader`, followed by `payloadBytes` bytes.
Find the next block at `align16(blockStart + 0x40 + payloadBytes)`.
The final payload ends at EOF in every file.
`PayloadHeader` begins each payload; all installed payloads have options zero.

| Payload type | Sequence after `PayloadHeader` |
|---|---|
| 0xA0009, triangle mesh | `PayloadDescription`, `VertexArrayHeader`, attribute records and values, `Mesh`, mesh command words, `MeshSubdivision` |
| 0xB0001, skeleton | `PayloadDescription`, `Skeleton`, `boneCount` bone records |
| 0x150001, skin | `PayloadDescription`, `Skin`, `clusterCount` cluster records and their arrays |

The client also accepts points (0xA0005, version 1) and curves (0xA0002, version 1); no file uses them.
Points have `PayloadDescription` and the same geometry/attribute sequence, without mesh commands.
Curves start that sequence immediately after `PayloadHeader`, without `PayloadDescription`.
After curve attributes come signed `precision`, signed `curveCount`, and `curveCount` signed point-count words.
Each curve field occupies four bytes; counts measure entries, and precision controls curve subdivision.

Each attribute descriptor is followed by `vertexCount * components` floats, with no padding.
Every installed shape has slots 0, 1, and 2: position XYZ, normal XYZ, and texture coordinates UV.
Each cluster header is followed by `valueCount` unsigned vertex ids, then `valueCount` float weights.
There is no alignment within a payload.

## Fields

Values cover all 160 files: 80 DMB files and their 80 DMP companions.

There are 561 textures, 781 shaders, 506 shapes, 80 skeletons, 5,297 bones, 506 skins, and 6,057 clusters.
Word-table record counts include reserved capacity slots.

Float values below are finite; no NaN or infinity occurs. Float vector ranges cover all components.

### DmbHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `signature` | `uint32_t` | File signature. | `DMB\0` in all 80 files |
| 0x04 | `headerWord` | `uint32_t` | Reserved header word. The writer explicitly sets it to zero. | Always 0. |
| 0x08 | `modelAllocation` | `uint32_t` | Runtime owner of the DMB allocation; replaced with its buffer address. | 0 in all 80 values |
| 0x0C | `extraAllocation` | `uint32_t` | Extra runtime allocation; cleared on load. | 0 in all 80 values |
| 0x10 | `type` | `uint32_t` | Model object type. | `0x1C0001`: 80 records |
| 0x14 | `id` | `uint32_t` | Object identifier; zero in saved objects. | 0 in all 80 values |
| 0x18 | `validate` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 80 values |
| 0x1C | `destroy` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 80 values |
| 0x20 | `print` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 80 values |
| 0x24 | `active` | `uint8_t` | Enables generic updater calls when nonzero. | 0 in all 80 values; 0 disables generic updates |
| 0x25 | `activePadding` | `uint8_t`[3] | Padding | always 0 |
| 0x28 | `update` | `uint32_t` | Runtime update callback slot; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x2C | `textures` | `uint32_t` | Runtime pointer slot for the textures table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x30 | `textureFlags` | `uint32_t` | Runtime pointer slot for the textureFlags table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x34 | `textureCount` | `uint32_t` | Number of texture entries. | 8 values: 2, 3, 4, 5, 6, 7, 8, 9 |
| 0x38 | `textureCapacity` | `uint32_t` | Allocated texture slots; used to size word tables. | 8 values: 2, 3, 4, 5, 6, 7, 8, 9 |
| 0x3C | `shaders` | `uint32_t` | Runtime pointer slot for the shaders table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x40 | `shaderFlags` | `uint32_t` | Runtime pointer slot for the shaderFlags table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x44 | `shaderCount` | `uint32_t` | Number of shader entries. | 13 values: 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 18 |
| 0x48 | `shaderCapacity` | `uint32_t` | Allocated shader slots; used to size word tables. | 13 values: 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 18 |
| 0x4C | `updaters` | `uint32_t` | Runtime pointer slot for the updaters table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x50 | `updaterFlags` | `uint32_t` | Runtime pointer slot for the updaterFlags table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x54 | `updaterCount` | `uint32_t` | Number of updater entries. | 9 values: 4, 5, 6, 7, 9, 10, 11, 12, 13 |
| 0x58 | `updaterCapacity` | `uint32_t` | Allocated updater slots; used to size word tables. | 9 values: 20, 21, 22, 23, 25, 26, 27, 28, 29 |
| 0x5C | `shapes` | `uint32_t` | Runtime pointer slot for the shapes table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x60 | `matrices` | `uint32_t` | Runtime pointer slot for the matrices table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x64 | `shapeFlags` | `uint32_t` | Runtime pointer slot for the shapeFlags table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x68 | `shapeCount` | `uint32_t` | Number of shape entries. | 7 values: 3, 4, 5, 6, 7, 8, 9 |
| 0x6C | `shapeCapacity` | `uint32_t` | Allocated shape slots; used to size word tables. | 7 values: 3, 4, 5, 6, 7, 8, 9 |
| 0x70 | `auxiliary` | `uint32_t` | Runtime pointer slot for the auxiliary table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x74 | `auxiliaryFlags` | `uint32_t` | Runtime pointer slot for the auxiliaryFlags table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x78 | `auxiliaryCount` | `uint32_t` | Number of auxiliary entries. | 20 values: 14, 16, 17, 19, 20, 21, 22, 23, 26, 27, 34, 35, 36, 38, 39, 41, 42, 43, 44, 45 |
| 0x7C | `auxiliaryCapacity` | `uint32_t` | Allocated auxiliary slots; used to size word tables. | 20 values: 14, 16, 17, 19, 20, 21, 22, 23, 26, 27, 34, 35, 36, 38, 39, 41, 42, 43, 44, 45 |
| 0x80 | `tags` | `uint32_t` | Runtime pointer slot for the tags table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x84 | `tagTypes` | `uint32_t` | Runtime pointer slot for the tagTypes table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x88 | `tagIndices` | `uint32_t` | Runtime pointer slot for the tagIndices table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x8C | `tagCount` | `uint32_t` | Number of tag entries. | 16 values: 9, 11, 12, 13, 14, 15, 18, 20, 26, 27, 29, 30, 31, 32, 33, 34 |
| 0x90 | `tagCapacity` | `uint32_t` | Allocated tag slots; used to size word tables. | 16 values: 9, 11, 12, 13, 14, 15, 18, 20, 26, 27, 29, 30, 31, 32, 33, 34 |
| 0x94 | `files` | `uint32_t` | Runtime pointer slot for the files table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x98 | `fileTypes` | `uint32_t` | Runtime pointer slot for the fileTypes table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0x9C | `fileIndices` | `uint32_t` | Runtime pointer slot for the fileIndices table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0xA0 | `fileCount` | `uint32_t` | Number of file entries. | 17 values: 9, 10, 11, 12, 14, 15, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27 |
| 0xA4 | `fileCapacity` | `uint32_t` | Allocated file slots; used to size word tables. | 17 values: 9, 10, 11, 12, 14, 15, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27 |
| 0xA8 | `shaderIndices` | `uint32_t` | Runtime pointer slot for the shaderIndices table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0xAC | `sceneIndices` | `uint32_t` | Runtime pointer slot for the sceneIndices table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0xB0 | `shapeIndices` | `uint32_t` | Runtime pointer slot for the shapeIndices table; replaced on load. | `0xEFBEDDBA` in all 80 values |
| 0xB4 | `sceneCount` | `uint32_t` | Number of scene entries. | 0 in all 80 values |
| 0xB8 | `flags` | `uint32_t` | Model state flags; see bit meanings below. | Bit flags: each number is the sum of the masks of the bits that are on. See DmbHeader bits below. |

`flags = 1` contains only mask 0x1: model loaded.

`DmbHeader.flags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Model loaded | 80 |
| 1 | 0x2 | Linked to a scene | 0 |
| 2 | 0x4 | Visible / updates enabled | 0 |
| 9 | 0x200 | DMB allocation ownership; set during loading | 0 |
| 15 | 0x8000 | Skeleton drawing enabled | 0 |
| 3-8, 10-14, 16-31 | 0xFFFF7DF8 | No separate behavior uses these bits. All are clear in the installed files. | 0 |

### Texture

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `type` | `uint32_t` | Object type tag. | `0x70004`: 561 records |
| 0x04 | `id` | `uint32_t` | Object identifier; zero in saved objects. | 0 in all 561 values |
| 0x08 | `validate` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 561 values |
| 0x0C | `destroy` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 561 values |
| 0x10 | `print` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 561 values |
| 0x14 | `textureId` | `uint32_t` | Runtime GPU texture id; reset to -1 on load. | `0xFFFFFFFF` in all 561 values |
| 0x18 | `paletteId` | `uint32_t` | Runtime GPU palette id; reset to -1 on load. | `0xFFFFFFFF` in all 561 values |
| 0x1C | `imageReference` | `uint32_t` | Image presence marker; -1 means no image. | `0xEFBEDDBA` in all 561 values |
| 0x20 | `flags` | `uint32_t` | Texture state; bits identify file, generated, or skipped-load textures. | Bit flags: each number is the sum of the masks of the bits that are on. See Texture bits below. |

`flags = 1` contains only mask 0x1: image-file texture.

`Texture.flags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Image-file texture; the DMB loader also sets it after uploading inline or shared pixels. | 561 |
| 1 | 0x2 | Generated radial falloff texture for specular highlights. | 0 |
| 2 | 0x4 | Generated anisotropic lighting texture; released with its shader. | 0 |
| 3 | 0x8 | Texture loading was skipped; free the placeholder object without releasing an image. | 0 |
| 4-31 | 0xFFFFFFF0 | No separate behavior uses these bits. All are clear in the installed files. | 0 |

### Image

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `type` | `uint32_t` | Object type tag. | `0x180001`: 561 records |
| 0x04 | `id` | `uint32_t` | Object identifier; zero in saved objects. | 0 in all 561 values |
| 0x08 | `validate` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 561 values |
| 0x0C | `destroy` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 561 values |
| 0x10 | `print` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 561 values |
| 0x14 | `flags` | `uint8_t` | Bit 0 suppresses freeing the pixel allocation. | Bit flags: each number is the sum of the masks of the bits that are on. See Image bits below. |
| 0x15 | `padding` | `uint8_t`[3] | Padding | always 0 |
| 0x18 | `name` | `uint32_t` | Image name pointer slot. | 0 in all 561 values |
| 0x1C | `width` | `uint32_t` | Width in pixels. | 5 values: 16, 64, 128, 256, 512; pixels |
| 0x20 | `height` | `uint32_t` | Height in pixels. | 5 values: 1, 32, 64, 128, 512; pixels |
| 0x24 | `channels` | `uint32_t` | Bytes per pixel; selects the pixel representation. | 1 = palette index or luminance: 54 images; 3 = RGB: 355; 4 = RGBA: 152. The client also accepts 2 = luminance and alpha: 0 images. |
| 0x28 | `pixels` | `uint32_t` | Inline pixels, absent pixels, or an earlier texture index. | `0xEFBEDDBA` in all 561 values |
| 0x2C | `scanOrder` | `uint32_t` | Stored image row order; 0 puts the top row at the lowest address, nonzero puts the bottom row there. | 0 = top row first (561); nonzero = bottom row first (0). |
| 0x30 | `paletteEntryBytes` | `uint32_t` | Bytes per palette color, stored in red, green, blue, then optional alpha order. | 3 = RGB: 513 records; 4 = RGBA: 48 records. |
| 0x34 | `paletteCount` | `uint32_t` | Number of palette entries. | 0 = no palette (513); 256 = full byte-index palette (48) |
| 0x38 | `palette` | `uint32_t` | Palette presence marker; -1 means absent. | `0xEFBEDDBA` = inline palette (48); `0xFFFFFFFF` = no palette (513) |

`flags = 0` contains no masks.

`Image.flags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Suppress freeing pixel allocation | 0 |
| 1-7 | 0xFE | No separate behavior uses these bits. All are clear in the installed files. | 0 |

### Material

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `type` | `uint32_t` | Object type tag. | `0x70003`: 781 records |
| 0x04 | `id` | `uint32_t` | Object identifier; zero in saved objects. | 0 in all 781 values |
| 0x08 | `validate` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 781 values |
| 0x0C | `destroy` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 781 values |
| 0x10 | `print` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 781 values |
| 0x14 | `color` | `float`[3] | Color components. | 29 values: 0.25, 0.325, 0.35, 0.375, 0.4, 0.425, 0.45, 0.475, 0.5, 0.525, 0.55, 0.575, 0.6, 0.625, 0.65, 0.675, 0.7, 0.725, 0.75, 0.775, 0.8, 0.825, 0.85, 0.875, 0.9, 0.925, 0.95, 0.975, 1; no NaN or infinity |
| 0x20 | `ambient` | `float` | Ambient-light multiplier. | 9 values: 0, 0.05, 0.075, 0.1, 0.125, 0.15, 0.175, 0.2, 1; no NaN or infinity |
| 0x24 | `diffuse` | `float` | Diffuse-light multiplier. | 23 values: 0.125, 0.25, 0.4, 0.475, 0.5, 0.55, 0.575, 0.6, 0.62, 0.625, 0.65, 0.67, 0.675, 0.7, 0.725, 0.75, 0.775, 0.8, 0.825, 0.85, 0.9, 0.95, 1; no NaN or infinity |
| 0x28 | `specular` | `float` | Specular-light multiplier. | 1 in all 781 values; no NaN or infinity |
| 0x2C | `shininess` | `float` | Specular highlight setting. | 3 values: 0.8, 0.9, 1; no NaN or infinity |
| 0x30 | `transparency` | `float` | Transparency; zero is opaque. | 0 in all 781 values; no NaN or infinity |
| 0x34 | `metallic` | `uint8_t` | Nonzero selects metallic material lighting. | 0 (off): 649 records; 1 (on): 132 records |
| 0x35 | `padding` | `uint8_t`[3] | Padding | always 0 |

Shader `type` values:

| Value | Meaning | Records |
|---|---|---|
| 0xF0001 | Generic color, highlight, reflection, and refraction passes. | 509 |
| 0xF0002 | Sixteen-color lighting ramp and optional highlight pass. | 148 |
| 0xF0003 | Runtime glow shader; no serialized DMB layout. | 0 |
| 0xF0004 | Runtime two-pass cartoon shading; no serialized DMB layout. | 0 |
| 0xF0005 | Directional highlight using normals or tangents. | 124 |
| 0xF0006 | Runtime material and texture shading with an additive second pass; no serialized DMB layout. | 0 |
| 0xF0007 | Runtime directional ambient-map shading; no serialized DMB layout. | 0 |

The DMB loader accepts only GenericShader, SamplingShader, and AnisotropicShader. The other values name runtime drawing branches, with no records in these files.

### GenericShader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `type` | `uint32_t` | Object type tag. | `0xF0001`: 509 records |
| 0x04 | `id` | `uint32_t` | Object identifier; zero in saved objects. | 0 in all 509 values |
| 0x08 | `validate` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 509 values |
| 0x0C | `destroy` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 509 values |
| 0x10 | `print` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 509 values |
| 0x14 | `material` | `Material` | Embedded material settings. | 781 records across the three shader types |
| 0x4C | `colorTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | 0: 246 records; 1: 4 records; 2: 12 records; 3: 194 records; 4: 5 records; 5: 43 records; 6: 2 records; 7: 2 records; 8: 1 records |
| 0x50 | `environmentTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | 3: 2 records; 4: 123 records; `0xEFBEDDBA`: 379 records; 5: 3 records; 6: 2 records |
| 0x54 | `bumpTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | `0xEFBEDDBA`: 509 records |
| 0x58 | `phongTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | 1: 57 records; 2: 37 records; 3: 4 records; 4: 1 records; `0xEFBEDDBA`: 407 records; 5: 3 records |
| 0x5C | `phongMaskTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | 3: 2 records; 4: 2 records; `0xEFBEDDBA`: 497 records; 5: 8 records |
| 0x60 | `maskTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | `0xEFBEDDBA`: 509 records |
| 0x64 | `refractTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | `0xEFBEDDBA`: 509 records |
| 0x68 | `maskOffset` | `float` | Stored in the file; rendering never reads it. Every value is 0. | 0 in all 509 values; no NaN or infinity |
| 0x6C | `environmentStrength` | `float` | Environment reflection multiplier. | 4 values: 0, 0.35, 0.5, 1; no NaN or infinity |
| 0x70 | `bumpStrength` | `float` | Bump-map multiplier. | 0.005 in all 509 values; no NaN or infinity |
| 0x74 | `phongStrength` | `float` | Highlight multiplier. | 2 values: 0, 1; no NaN or infinity |
| 0x78 | `refractStrength` | `float` | Refraction multiplier. | 0 in all 509 values; no NaN or infinity |
| 0x7C | `refractLevel` | `float` | Refraction index. | 1 in all 509 values; no NaN or infinity |
| 0x80 | `phongSize` | `float` | Highlight size setting. | 5 values: 0, 0.13594, 0.17476, 0.5, 0.6; no NaN or infinity |
| 0x84 | `bitFlags` | `uint32_t` | Shader flags; see bit meanings below. | Bit flags: each number is the sum of the masks of the bits that are on. See GenericShader bits below. |
| 0x88 | `cull` | `uint32_t` | Culling controls; see bit meanings below. Any nonzero value enables bounds culling. | Bit flags: each number is the sum of the masks of the bits that are on. See GenericShader bits below. |
| 0x8C | `visible` | `uint32_t` | Nonzero draws this shader. | 1 = draw (509); 0 = hidden (0); other nonzero values also draw (0) |
| 0x90 | `decal` | `uint32_t` | Depth-bias adjustment for drawing this shader; measured in integer bias steps. | 0 in all 509 values |
| 0x94 | `clamp` | `uint32_t` | Texture addressing switch; 0 repeats both U and V, any nonzero value clamps both coordinates to the texture edge. | 0 = repeat (509); nonzero = clamp (0) |
| 0x98 | `useLights` | `uint32_t` | Nonzero enables lights. | 1 = lights enabled (509); 0 = lights disabled (0); other nonzero values also enable lights (0) |
| 0x9C | `twoSide` | `uint32_t` | Nonzero enables two-sided lighting. | 0 = one-sided lighting (508); 1 = two-sided lighting (1); other nonzero values also enable it (0) |
| 0xA0 | `alphaBlendFlags` | `uint32_t` | Blend controls; see bit meanings below. | Bit flags: each number is the sum of the masks of the bits that are on. See GenericShader bits below. |
| 0xA4 | `useAlphaTest` | `uint32_t` | Stored alpha-test option; No effect in generic drawing. | 0: 337 records; 1: 172 records; both have No effect in generic drawing |
| 0xA8 | `useVertexColors` | `uint32_t` | Nonzero uses per-vertex colors. | 0 = vertex colors disabled (509); nonzero = enabled (0) |
| 0xAC | `ambientTexture1` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | `0xEFBEDDBA`: 509 records |
| 0xB0 | `ambientTexture2` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | `0xEFBEDDBA`: 509 records |
| 0xB4 | `ambientMapCount` | `uint32_t` | Number of active ambient maps. | 0 in all 509 values |
| 0xB8 | `position` | `float`[30] | Ten ambient-map direction vectors. | 0 in all 15,270 values; no NaN or infinity |
| 0x130 | `weight` | `float`[10] | Ten ambient-map strengths. | 0 in all 5,090 values; no NaN or infinity |
| 0x158 | `image` | `int32_t`[10] | Ten zero-based Texture-array references for ambient maps; `0xEFBEDDBA` means no texture. | `0xEFBEDDBA` (-272704070) in all 5,090 slots |

`alphaBlendFlags = 6` is `0x2 + 0x4`: Phong and environment additive passes (2 records). Zero bitFlags contains no masks; cull 1 has only mask 0x1.

| Total | Bits it contains | Records |
|---|---|---|
| 0 | None | 80 |
| 1 | 0x1 | 199 |
| 2 | 0x2 | 100 |
| 4 | 0x4 | 128 |
| 6 | 0x2 + 0x4 | 2 |

`GenericShader.alphaBlendFlags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Texture/material alpha blend | 199 |
| 1 | 0x2 | Modulate alpha and add color for Phong pass | 102 |
| 2 | 0x4 | Modulate alpha and add color for environment pass | 130 |
| 4 | 0x10 | Modulate alpha and add color for refraction pass | 0 |
| 3, 5-31 | 0xFFFFFFE8 | No separate behavior uses these bits. All are clear in the installed files. | 0 |

`GenericShader.bitFlags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Exported as `uvPersp`; No effect when drawing | 0 |
| 1 | 0x2 | Extra material draw before the regular pass; exported as `edgeAA` | 0 |
| 2-31 | 0xFFFFFFFC | No separate behavior uses these bits. All are clear in the installed files. | 0 |

`GenericShader.cull`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Enable bounds culling | 509 |
| 1 | 0x2 | Cull counterclockwise faces | 0 |
| 2 | 0x4 | Cull clockwise faces | 0 |
| 3-31 | 0xFFFFFFF8 | No face-culling effect; setting any of these bits still enables bounds culling. | 0 |

### SamplingShader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `type` | `uint32_t` | Object type tag. | `0xF0002`: 148 records |
| 0x04 | `id` | `uint32_t` | Object identifier; zero in saved objects. | 0 in all 148 values |
| 0x08 | `validate` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 148 values |
| 0x0C | `destroy` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 148 values |
| 0x10 | `print` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 148 values |
| 0x14 | `material` | `Material` | Embedded material settings. | 781 records across the three shader types |
| 0x4C | `cull` | `uint32_t` | Culling controls; see bit meanings below. Any nonzero value enables bounds culling. Setting both face-culling masks, 0x2 and 0x4, suppresses the draw. | Bit flags: each number is the sum of the masks of the bits that are on. See SamplingShader bits below. |
| 0x50 | `colorTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | 0: 78 records; 1: 1 records; 2: 4 records; 3: 64 records; 4: 1 records |
| 0x54 | `phongTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | 1: 46 records; 2: 98 records; 3: 1 records; 4: 3 records |
| 0x58 | `backFactor` | `float` | Back lighting multiplier. | 0 in all 148 values; no NaN or infinity |
| 0x5C | `color` | `float`[64] | Sixteen RGBA colors used as a lighting ramp. | 0 to 1, dimensionless; 135 distinct values; no NaN or infinity. |
| 0x15C | `phongSize` | `float` | Highlight size setting. | 5 values: 0, 0.1, 0.18446, 0.2233, 0.5; no NaN or infinity |
| 0x160 | `phongStrength` | `float` | Highlight multiplier. | 3 values: 0, 0.05, 1; no NaN or infinity |
| 0x164 | `alphaBlendFlags` | `uint32_t` | Blend controls; see bit meanings below. | Bit flags: each number is the sum of the masks of the bits that are on. See SamplingShader bits below. |
| 0x168 | `clamp` | `uint32_t` | Texture addressing switch; 0 repeats both U and V, any nonzero value clamps both coordinates to the texture edge. | 0 = repeat (148); nonzero = clamp (0) |

`alphaBlendFlags = 2` has only mask 0x2. `cull = 1` has only mask 0x1.

`SamplingShader.alphaBlendFlags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Texture alpha blend | 0 |
| 1 | 0x2 | Modulate alpha and add color for Phong pass | 148 |
| 2 | 0x4 | Extra material draw before the regular pass | 0 |
| 3-31 | 0xFFFFFFF8 | No separate behavior uses these bits. All are clear in the installed files. | 0 |

`SamplingShader.cull`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Enable bounds culling | 148 |
| 1 | 0x2 | Cull counterclockwise faces | 0 |
| 2 | 0x4 | Cull clockwise faces | 0 |
| 3-31 | 0xFFFFFFF8 | No face-culling effect; setting any of these bits still enables bounds culling. | 0 |

### AnisotropicShader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `type` | `uint32_t` | Object type tag. | `0xF0005`: 124 records |
| 0x04 | `id` | `uint32_t` | Object identifier; zero in saved objects. | 0 in all 124 values |
| 0x08 | `validate` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 124 values |
| 0x0C | `destroy` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 124 values |
| 0x10 | `print` | `uint32_t` | Callback slot, saved as an unset marker. | `0xEFBEDDBA` in all 124 values |
| 0x14 | `material` | `Material` | Embedded material settings. | 781 records across the three shader types |
| 0x4C | `cull` | `uint32_t` | Culling controls; see bit meanings below. Any nonzero value enables bounds culling. Setting both face-culling masks, 0x2 and 0x4, suppresses the draw. | Bit flags: each number is the sum of the masks of the bits that are on. See AnisotropicShader bits below. |
| 0x50 | `visible` | `uint32_t` | Nonzero draws this shader. | 1 = enabled (124); 0 = disabled (0); other nonzero values also enable it (0) |
| 0x54 | `useAlphaTest` | `uint32_t` | Alpha-test control. | 1 = enabled (124); 0 = disabled (0); other nonzero values also enable it (0) |
| 0x58 | `mode` | `uint32_t` | Tangent stream selection. | 0 = normals (0); 1 = U tangents (18); 2 = V tangents (106). Other values select no tangent stream during display-list preparation (0). |
| 0x5C | `clamp` | `uint32_t` | Saved texture-addressing setting. Anisotropic drawing uses fixed addressing and does not apply this value. | 0 in all 124 values |
| 0x60 | `colorTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | 0: 62 records; 2: 2 records; 3: 60 records |
| 0x64 | `anisoTexture` | `uint32_t` | Zero-based index into this DMB's Texture array; `0xEFBEDDBA` means no texture. | 5: 17 records; 6: 60 records; 7: 45 records; 8: 2 records |
| 0x68 | `bitFlags` | `uint32_t` | Shader flags; see bit meanings below. | Bit flags: each number is the sum of the masks of the bits that are on. See AnisotropicShader bits below. |

`bitFlags = 1` has only mask 0x1: two-sided lighting. `cull = 1` has only mask 0x1.

`AnisotropicShader.bitFlags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Two-sided lighting | 124 |
| 1 | 0x2 | Low bit of triangle-count-minus-one | 0 |
| 2 | 0x4 | High bit of triangle-count-minus-one | 0 |
| 3-31 | 0xFFFFFFF8 | No separate behavior uses these bits. All are clear in the installed files. | 0 |

`AnisotropicShader.cull`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Enable bounds culling | 124 |
| 1 | 0x2 | Cull counterclockwise faces | 0 |
| 2 | 0x4 | Cull clockwise faces | 0 |
| 3-31 | 0xFFFFFFF8 | No face-culling effect; setting any of these bits still enables bounds culling. | 0 |

Anisotropic `bitFlags` bits 1 and 2 store `drawTriangleCount - 1`: 0 means one triangle, 1 two, 2 three, and 3 four. The files all encode one (124 shaders); two, three, and four each have 0 records. The setter clamps the count to 1 through 4. These two bits form a count, not separate draw options.

### Matrix

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `value` | `float`[16] | Row-major 4 by 4 bind matrix. | 2 values: 0, 1; no NaN or infinity |

### ResourceBlockHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `flags` | `uint32_t` | Block kind and optional root transform; see bit meanings below. | Bit flags: each number is the sum of the masks of the bits that are on. See ResourceBlockHeader bits below. |
| 0x04 | `payloadBytes` | `uint32_t` | Payload length in bytes, excluding this 64-byte header. | 208 to 129440; 489 distinct values |
| 0x08 | `resourceName` | `char`[8] | ASCII name, seven bytes plus NUL. | Seven ASCII bytes followed by NUL; 80 distinct names across 1,092 blocks. |
| 0x10 | `translation` | `float`[3] | Translation vector. | 0 in all 3,276 values; no NaN or infinity |
| 0x1C | `translationW` | `float` | Fourth translation component; not applied by the loader. | 1 in all 1,092 values; no NaN or infinity |
| 0x20 | `rotation` | `float`[4] | Quaternion XYZW; quaternion stores a rotation in four numbers. | 2 values: 0, 1; no NaN or infinity |
| 0x30 | `scale` | `float`[3] | Scale factors on three axes. | 2 values: 0, 1; no NaN or infinity |
| 0x3C | `scaleW` | `float` | Fourth scale component; not applied by the loader. | 1 in all 1,092 values; no NaN or infinity |

`flags = 3` is `0x1 + 0x2`: an updater with a root transform.

| Total | Bits it contains | Records |
|---|---|---|
| 2 | 0x2 | 506 |
| 3 | 0x1 + 0x2 | 80 |
| 4 | 0x4 | 506 |

`ResourceBlockHeader.flags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x1 | Apply root joint transform | 80 |
| 1 | 0x2 | Updater payload | 586 |
| 2 | 0x4 | Shape payload | 506 |
| 3-31 | 0xFFFFFFF8 | No separate behavior uses these bits. All are clear in the installed files. | 0 |

### PayloadHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `signature` | `char`[4] | Payload signature. | `SQLE` in all 1,092 values |
| 0x04 | `options` | `uint32_t` | Payload transformation flags. | Bit flags: each number is the sum of the masks of the bits that are on. All 1,092 are 0 (no masks); bits below. |
| 0x08 | `type` | `uint32_t` | Object type tag. | Type table below. |
| 0x0C | `version` | `uint32_t` | Format version; skeleton and skin include binary bit 0x10000. | 2 = triangle meshes with subdivision word (506); 0x10004 = binary skeleton version 4 (80); 0x10002 = binary skin version 2 (506). Mesh versions at most 1 omit subdivision and use 0 (0 records); points and curves accept version 1 (0 records). |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x00000001 | Transform payload fields starting at version; same flag as [motion headerFlags](AvatarMotion.md#fields). | 0 |
| 1–31 | 0xFFFFFFFE | No separate behavior uses these bits. All are clear in the installed files. | 0 |

The payload type identifies what follows:

| Value | Meaning | Records |
|---|---|---|
| 0xA0002 | Curves: vertex attributes, subdivision precision, and curve point counts. | 0 |
| 0xA0005 | Points: independent vertices and their attributes. | 0 |
| 0xA0009 | Triangle lists or strips, selected by signed mesh-group lengths. | 506 |
| 0xB0001 | Bone hierarchy and bind transforms. | 80 |
| 0x150001 | Skin clusters assigning weighted vertices to bones. | 506 |

### PayloadDescription

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `description` | `char`[80] | ASCII description through first NUL; preserve the remaining bytes. | 80 bytes; 12 values: 29, 30, 35, 36, 49, 51, 52, 53, 54, 55, 56, 57 ASCII bytes before NUL; 323 distinct descriptions |

### VertexArrayHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `vertexCount` | `int32_t` | Number of vertices. | 7 to 3098; 194 distinct values; vertices |
| 0x04 | `attributeCount` | `int32_t` | Number of vertex attribute descriptors. | 3 in all 506 values |

### VertexAttributeHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `slot` | `int32_t` | Vertex attribute slot. | Slot meanings and counts follow. |
| 0x04 | `components` | `int32_t` | Floats per vertex in this attribute. | 2 values: 2, 3 |

| Value | Meaning | Records |
|---|---|---|
| 0 | Position XYZ | 506 |
| 1 | Normal XYZ | 506 |
| 2 | Texture coordinates UV | 506 |
| 3 | Vertex colors | 0 |
| 4 | U tangents | 0 |
| 5 | V tangents | 0 |
| 6 | Parent data | 0 |
| 7 | Deformation weights | 0 |
| 8 | Deformation matrix indices | 0 |
| 9 | Deformation matrices | 0 |
| 10 | Application-defined vertex data. Mesh subdivision can use a free user slot for vertex topology states. | 0 |
| 11 | Application-defined vertex data. Mesh subdivision can use a free user slot for vertex topology states. | 0 |

### Mesh

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `wordCount` | `int32_t` | Number of 32-bit mesh words, including group count and signed group lengths. | 20 to 8831; 219 distinct values |

### MeshGroup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `indexCount` | `int32_t` | Signed number of indices in this group. | -224 to 7830; 281 distinct values; positive = triangle list, negative = triangle strip |

### MeshSubdivision

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `subdivisions` | `int32_t` | Spherigon subdivision count; zero draws ordinary triangles. | 0 in all 506 values |

### Skeleton

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `boneCount` | `int32_t` | Number of bone records. | 39 values: 29, 33, 35, 38, 39, 40, 47, 50, 54, 56, 58, 60, 61, 62, 64, 66, 67, 68, 71, 72, 73, 75, 77, 78, 79, 80, 85, 87, 89, 93, 94, 95, 97, 98, 99, 105, 112, 123, 124 |

### Bone

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `translation` | `float`[3] | Translation vector. | -2.0195 to 15.9659; 3938 distinct values; no NaN or infinity |
| 0x0C | `rotation` | `float`[4] | Quaternion XYZW; quaternion stores a rotation in four numbers. | -0.807906 to 1; 6710 distinct values; no NaN or infinity |
| 0x1C | `scale` | `float`[3] | Scale factors on three axes. | 1 in all 15,891 values; no NaN or infinity; dimensionless |
| 0x28 | `translationChannels` | `int32_t` | Translation animation channel count. | 0 = no animated components; 3 = XYZ components. Both occur in the files; positive counts enable XYZ motion input. |
| 0x2C | `rotationChannels` | `int32_t` | Rotation animation channel count. | 0 = no animated components; 4 = quaternion XYZW. Both occur in the files; positive counts enable quaternion motion input. |
| 0x30 | `scaleChannels` | `int32_t` | Scale animation channel count. | 0 = no animated components; 3 = XYZ components. Both occur in the files; positive counts enable XYZ motion input. |
| 0x34 | `radius` | `int32_t` | Integer radius, converted numerically to float. | 0 in all 5,297 values |
| 0x38 | `influence` | `int32_t` | Integer influence, converted numerically to float. | 0 in all 5,297 values |
| 0x3C | `parent` | `int32_t` | Parent bone index; first bone uses -1 and has no parent. | -1 to 121; 119 distinct values |

### Skin

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `clusterCount` | `int32_t` | Number of weighted bone groups. | 55 values: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 20, 21, 23, 24, 25, 26, 27, 28, 29, 30, 31, 33, 34, 37, 38, 39, 40, 42, 44, 45, 48, 50, 52, 53, 54, 57, 60, 61, 62, 67, 69, 71, 74, 75, 79, 91, 95 |
| 0x04 | `idMax` | `int32_t` | Largest cluster size in the files; equals the maximum `Cluster.valueCount` in the same skin. | 7 to 2754 vertex ids; 200 distinct values |

### Cluster

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `bone` | `int32_t` | Zero-based bone index within the associated skeleton. | 0 to 123; 124 distinct values |
| 0x04 | `valueCount` | `int32_t` | Number of ids and matching weights. | 1 to 2754; 537 distinct values |

### Word tables

All table elements are 32-bit words. A pointer table contains `0xEFBEDDBA` in every serialized slot.
Counts include spare slots: the 1,280 unused updater slots contain zero flags.
Auxiliary entries, shape indices, and scene indices are rebuilt during loading.

| Table | Meaning | Values |
|---|---|---|
| `textures` | Texture pointer slots. | `0xEFBEDDBA` in all 561 values |
| `shaders` | Shader pointer slots. | `0xEFBEDDBA` in all 781 values |
| `updaters` | Updater pointer slots. | `0xEFBEDDBA` in all 2,012 values |
| `shapes` | Shape pointer slots. | `0xEFBEDDBA` in all 506 values |
| `matrices` | Unset marker consumes one inline matrix; another word packs skeleton updater in high 16 bits and bone index in low 16 bits. | `0xEFBEDDBA` in all 506 values |
| `auxiliary` | Owned runtime objects; rebuilt on load. | `0xEFBEDDBA` in all 2,740 values |
| `tags` | Tag string pointer slots. | `0xEFBEDDBA` in all 2,074 values |
| `files` | File name pointer slots. | `0xEFBEDDBA` in all 1,653 values |
| `tagTypes` | Object class for each tag. | Class table below. |
| `fileTypes` | Object class for each file name. | Class table below. |
| `tagIndices` | Object index within its class. | 18 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17 |
| `fileIndices` | Object index within its class. | 10 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 |
| `shaderIndices` | Shader index for each shape. | 14 values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 15 |
| `shapeIndices` | Shape index for each linked scene object; cleared on load. | 0 in all 506 values |
| `sceneIndices` | Scene handle for each linked object; low 16 bits object, signed high 16 bits layer. | 0 in all 506 values |
| `textureFlags` | Per-texture flags. | Bit flags: each number is the sum of the masks of the bits that are on. All 561 are 0; bits below. |
| `shaderFlags` | Per-shader flags. | Bit flags: each number is the sum of the masks of the bits that are on. All 781 are 0; bits below. |
| `updaterFlags` | Tagged skeleton, skin, or sort binding; packed indexes are not independent flags. | Binding values and their meanings below. |
| `shapeFlags` | Shape options. | Bit flags: each number is the sum of the masks of the bits that are on. Bits and worked examples below. |
| `auxiliaryFlags` | Bit 8 marks a model-owned object; cleared on load. | Bit flags: each number is the sum of the masks of the bits that are on. All 2,740 are 256; bits below. |

Object classes are 0 = texture, 1 = shader, 2 = updater, 3 = shape, 4 = auxiliary, 5 = matrix, 6 = file name.
The client accepts all seven classes; file and tag type counts in these files are:

| Value | Meaning | Tags | File names |
|---|---|---|---|
| 0 | Texture | 561 | 561 |
| 1 | Shader | 781 | 0 |
| 2 | Updater | 226 | 586 |
| 3 | Shape | 506 | 506 |
| 4 | Auxiliary | 0 | 0 |
| 5 | Matrix | 0 | 0 |
| 6 | File name | 0 | 0 |

`updaterFlags` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Unused capacity slot. | 1,280 |
| 0xEDFEEDFE | Skeleton updater. | 80 |
| 0x00000201 | Triangle sorting for shape 2, every 1 updater call. | 3 |
| 0x00000301 | Triangle sorting for shape 3, every 1 updater call. | 3 |
| 0x00000401 | Triangle sorting for shape 4, every 1 updater call. | 33 |
| 0x00000501 | Triangle sorting for shape 5, every 1 updater call. | 53 |
| 0x00000601 | Triangle sorting for shape 6, every 1 updater call. | 32 |
| 0x00000701 | Triangle sorting for shape 7, every 1 updater call. | 18 |
| 0x00000801 | Triangle sorting for shape 8, every 1 updater call. | 4 |
| 0xBC000000 | Skin binding to shape 0 and skeleton updater 0. | 80 |
| 0xBC000001 | Skin binding to shape 1 and skeleton updater 0. | 80 |
| 0xBC000002 | Skin binding to shape 2 and skeleton updater 0. | 80 |
| 0xBC000003 | Skin binding to shape 3 and skeleton updater 0. | 74 |
| 0xBC000004 | Skin binding to shape 4 and skeleton updater 0. | 71 |
| 0xBC000005 | Skin binding to shape 5 and skeleton updater 0. | 65 |
| 0xBC000006 | Skin binding to shape 6 and skeleton updater 0. | 34 |
| 0xBC000007 | Skin binding to shape 7 and skeleton updater 0. | 18 |
| 0xBC000008 | Skin binding to shape 8 and skeleton updater 0. | 4 |

The model uses counts equal to capacities, except `updaterCapacity == updaterCount + 16`.
This relation holds in every DMB file.
All 506 matrix slots have inline matrices; every matrix is identity.

`shapeFlags = 3168` is `0x20 + 0x40 + 0x400 + 0x800` (360 records); `17504` is `0x20 + 0x40 + 0x400 + 0x4000` (146). Auxiliary flags 256 has only mask 0x100; textureFlags and shaderFlags are 0 with no masks.

`Tables.textureFlags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0-31 | 0xFFFFFFFF | No separate behavior uses these bits. All are clear in the installed files. | 0 |

`Tables.shaderFlags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0-31 | 0xFFFFFFFF | No separate behavior uses these bits. All are clear in the installed files. | 0 |

`Tables.auxiliaryFlags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 8 | 0x100 | Owned object | 2740 |
| 0-7, 9-31 | 0xFFFFFEFF | No separate behavior uses these bits. All are clear in the installed files. | 0 |

`Tables.shapeFlags`

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 5 | 0x20 | Inline matrix ownership | 506 |
| 6 | 0x40 | Casts shadows | 506 |
| 7 | 0x80 | Receives shadows | 0 |
| 10 | 0x400 | Deformed shape; update bounds | 506 |
| 11 | 0x800 | Optimize with shader | 360 |
| 12 | 0x1000 | Recompute vertex normals | 0 |
| 13 | 0x2000 | Omit scene link | 0 |
| 14 | 0x4000 | Triangle sort updater present | 146 |
| 0-4, 8-9, 15-31 | 0xFFFF831F | No separate behavior uses these bits. All are clear in the installed files. | 0 |

### Updater bindings

Find updater `i` by scanning file entries for the first pair `fileTypes[j] == 2 && fileIndices[j] == i`.
Use that position's file name. A missing match returns `untitled`.
For any name other than `untitled`, consume the next DMP updater block; the name does not seek within DMP.
`updaterFlags[i] == 0xEDFEEDFE` selects a skeleton.
Otherwise, a nonzero `updaterFlags[i] & 0xBC000000` selects a skin.
For a skin, clear that mask: `binding = updaterFlags[i] & 0x43FFFFFF`.
The low 16 bits select a shape; the signed upper 16 bits select an earlier skeleton updater.
Every installed skin uses skeleton updater zero, and shape indices run from zero through eight.

An `untitled` file name consumes no DMP block.
Find its tag with the same first-match lookup in `tagTypes` and `tagIndices`.
A tag ending in `_sort` creates an updater that sorts the chosen shape's triangles.
Sort interval is `updaterFlags[i] & 0xF`, measured in updater calls with an attached scene. The client accepts 0 to 15: 1 sorts each call, 2 every second call, through 15 every fifteenth. Zero matches only when the unsigned call counter wraps after 4,294,967,296 calls. Only 1 occurs in the files (146 updaters); the other intervals have 0 records.
Shape index is arithmetic `int32(updaterFlags[i]) >> 8`.
All 146 sort updaters use interval 1, sorting on every update, and select shape indices 2 through 8.

### Mesh commands

The mesh word array starts with the number of groups, followed by that many signed lengths and index runs.
A positive length gives a triangle list: take indices three at a time.
A negative length gives a triangle strip: take its absolute value of indices and alternate triangle winding.
Zero-based vertex ids select the position, normal, and UV at the same vertex index.
The first strip triangle uses indices 0, 1, 2; the next uses 2, 1, 3; then 2, 3, 4.
Every mesh command stream ends exactly at `wordCount` words.

| Quantity | Values |
|---|---|
| `Mesh.groupCount` | 1 to 733; 183 distinct values |
| `Mesh.groupSize` | -224 to 7830; 281 distinct values |
| `Mesh.vertexId` | 0 to 3097; 3098 distinct values |
| `Cluster.vertexId` | 0 to 3097; 3098 distinct values |
| `Cluster.weight` | 1.00032e-06 to 1; 171728 distinct values |
| `Attribute0.value` | -10.8112 to 23.2514; 489514 distinct values |
| `Attribute1.value` | -1 to 1; 776216 distinct values |
| `Attribute2.value` | 0 to 1.00063; 122605 distinct values |
| `Strings.tagsLength` | 19 values: 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 21, 25, 28 |
| `Strings.filesLength` | 15 values: 20, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37 |
| `ResourceBlockHeader.resourceNameLength` | 7 in all 1,092 values |

Positions and translations use model-coordinate units. Normals and quaternion components are dimensionless direction and rotation values. UV values address textures, where one unit spans one texture repeat.
Weights are dimensionless multipliers for the bone's contribution to a vertex.
There are 228 distinct tags and 1,653 distinct file names. Tag strings contain 4 to 28 bytes before NUL.
File names contain 20 to 37 bytes before NUL.
ResourceBlockHeader names contain exactly seven ASCII bytes before NUL, with 80 distinct names.
The 80-byte descriptions are skipped by the payload readers; preserve all bytes when editing.
Bytes after their first NUL are not padding and are not required to be zero.

Material colors, lighting multipliers, transparency, shininess, and shader strengths are dimensionless. RGB components use 0 for no color and 1 for full color. A lighting multiplier of 0 removes that contribution; 1 keeps its full contribution. Transparency is subtracted from 1 to make alpha: 0 is opaque and 1 transparent.
Highlight size is dimensionless; the renderer stores `1 - phongSize` as its highlight parameter.

### Bone channels and parent links

Each bone stores translation, rotation, and scale channel counts; the client also calculates their sum.
The counts connect the skeleton's transform components with [motion channels](AvatarMotion.md).
Translation uses three components, rotation uses four quaternion components, and scale uses three components.
For every bone after the first, `parent` selects another bone in the same skeleton.
The first bone's parent is -1 and is skipped when building the hierarchy.
Radius and influence are signed integers on disk, even though runtime joints store them as floats.

## Reading it

1. Read DMB and the next file id as DMP.
2. Read DMB counts and capacities, then locate each word table starting at 0xC0.
3. Walk textures and optional images, aligning inline pixels and palettes before advancing their exact byte counts.
4. Walk shaders by type and fixed size. Read matrices for unset matrix entries, then padded strings.
5. Read all shape blocks from DMP. Find named updater blocks using the file type/index join.
6. Read SQLE type and version, then walk each payload's counted arrays. Keep fixed descriptions intact.
7. Check that each payload and both file cursors reach their stated ends.

This complete sample lists DMP blocks and their payload types without loading the model:

```python
import pathlib
import struct
import sys

data = pathlib.Path(sys.argv[1]).read_bytes()
pos = 0
while pos < len(data):
    assert pos % 16 == 0 and pos + 0x40 <= len(data)
    flags, size = struct.unpack_from('<II', data, pos)
    name = data[pos + 8:pos + 16].split(b'\0')[0].decode('ascii')
    start = pos + 0x40
    end = start + size
    assert size >= 16 and end <= len(data)
    assert data[start:start + 4] == b'SQLE'
    options, kind, version = struct.unpack_from('<III', data, start + 4)
    assert options == 0
    print(f'{pos:08X} {name} flags={flags:X} type={kind:X} '
          f'version={version:X} bytes={size}')
    pos = (end + 15) & ~15 if end < len(data) else end
assert pos == len(data)
```

## Not known yet

Translations use preview scene coordinates. Bone radius and influence are zero in every installed model and do not affect skin deformation.
User slots carry application-defined data; subdivision uses a free slot to classify vertex topology.
idMax must be positive or the skin loader rejects the block. It does not size the cluster arrays or limit vertex IDs.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x1024E910` | Requests body and head preview models for a race. |
| `0x10253D40` | Queues DMB and the next file id as DMP. |
| `0x10254000` | Resolves the two completed reads into a model. |
| `0x102870D0` | Recognizes DMB files through the header reader. |
| `0x10287120` | Reads the 16-byte DMB prefix and tests its signature. |
| `0x10287300` | Writes the signature and clears the reserved header words before saving. |
| `0x10289490` | Opens DMB and a same-named `.dmp` companion. |
| `0x102896E0` | Locates tables and sequences resource construction. |
| `0x10289E00` | Resolves textures, image records, pixels, and palettes. |
| `0x1028A080` | Resolves shader records and texture indices. |
| `0x1028A2A0` | Converts a texture index or unset marker to a runtime reference. |
| `0x1028A2E0` | Assigns inline bind matrices. |
| `0x1028A350` | Resolves padded tag and file strings. |
| `0x1028A4F0` | Clears the auxiliary-object tables. |
| `0x1028A530` | Clears scene and shape indices. |
| `0x1028A590` | Reads shape blocks and attaches shaders. |
| `0x1028A720` | Builds skeleton, skin, and sort updaters. |
| `0x1028AC10` | Resolves packed skeleton references in matrix slots. |
| `0x1027B1E0` | Finds a tag by object type and index. |
| `0x1027B2D0` | Finds a file name by object type and index. |
| `0x1029B260` | Dispatches shape SQLE types. |
| `0x1029B360` | Reads vertex data, mesh commands, and subdivisions. |
| `0x1029B490` | Reads counted vertex attribute arrays. |
| `0x1029B570` | Reads points using the shared vertex arrays. |
| `0x1029B610` | Reads curves, subdivision precision, and point counts. |
| `0x102AAF80` | Names attribute slots as points, normals, UVs, and other fields. |
| `0x102AD5F0` | Walks triangle-list and strip command groups. |
| `0x102AD9B0` | Writes the triangle mesh description and data. |
| `0x1029C520` | Reads the skeleton SQLE envelope. |
| `0x1029C650` | Builds bones and parent links. |
| `0x10292E00` | Stores translation, rotation, and scale channel counts. |
| `0x1029C1B0` | Reads the skin SQLE envelope. |
| `0x1029C300` | Reads bone clusters, vertex ids, and weights. |
| `0x1029AAE0` | Draws anisotropic shaders using the selected tangent stream. |
| `0x10292290` | Applies generic shader textures and blend controls. |
| `0x1029A7C0` | Applies sampling colors and highlight settings. |
| `0x1029D400` | Copies sixteen RGBA colors into the lighting ramp. |
| `0x102856A0` | Applies the shader depth-bias adjustment. |
| `0x10291500` | Handles shader flags that request an extra material draw. |
| `0x10291720` | Handles the same extra-draw flags in shadow layers. |
| `0x1029CAD0` | Stores a triangle-sort interval and its shape. |
| `0x1029C980` | Sorts triangles after the specified number of updater calls. |
| `0x10299CD0` | Prints image row order and palette format. |
| `0x10282F60` | Selects the texture format from bytes per pixel. |
| `0x10282C40` | Uploads indexed, RGB, or RGBA pixels. |
| `0x10283100` | Uploads RGB or RGBA palette entries. |
| `0x1029AD40` | Selects normal or tangent streams while preparing an anisotropic shape. |
| `0x102A4C00` | Applies material color and lighting values. |
| `0x10285650` | Stores one minus the dimensionless highlight-size setting. |
| `0x102833B0` | Copies the address mode to both texture-coordinate axes. |
| `0x102834E0` | Selects repeat for zero address mode and edge clamp for nonzero. |
| `0x1029A4D0` | Creates a radial highlight texture and sets texture flag bit 1. |
| `0x1029A540` | Creates an anisotropic lookup texture and sets texture flag bit 2. |
| `0x1027B980` | Frees skipped-load texture placeholders when bit 3 is set. |
| `0x10279010` | Reads the anisotropic draw count from bits 1 and 2. |
| `0x10279020` | Clamps and stores the anisotropic draw count. |
| `0x102A3650` | Dispatches the seven runtime shader types. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 31104–31263 (160 files) | `ROM/63/0.DAT` to `ROM/64/31.DAT` | 149520 to 3430740 |
<!-- xidats:generated:end files -->
