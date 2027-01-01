# Effect generators and particle operations (chunk type 0x05)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 11719 files under 12333 file IDs, from 0 to 109441 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 480 to 15495456 bytes |
| **Chunks** | 332722 |
<!-- xidats:generated:end info -->

## What it is

A generator creates and updates effect elements: particles, animated meshes, rings, lights, sounds and lens flares.
It loads with its resource container and runs when a scheduler or weather controller activates it.
Four operation lists control the generator, element creation, element updates and element expiry.
A particle is one short-lived effect element. Curves supply changing scalar values through [keyframes](Chunk_19.md); geometry comes from [meshes](Chunk_1F.md), [animation frames](Chunk_21.md) and [morph targets](Chunk_25.md).

## Layout

All numeric fields are little-endian. Floats are IEEE 754 binary32. Offsets below start after the shared 16-byte [resource header](../Basics/ResourceContainer.md).
List offsets are the exception: they count bytes from the chunk start, including that resource header.
```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct GeneratorHeader {
    uint32_t attachment;       // +0x00
    uint32_t stored04;         // +0x04
    uint32_t firstActor;       // +0x08
    uint32_t secondActor;      // +0x0C
    float firstBlend;          // +0x10
    float secondBlend;         // +0x14
    uint32_t stored18;         // +0x18
    uint32_t offsetTag;        // +0x1C
    uint32_t stored20;         // +0x20
    float storedVectors[11];   // +0x24
    uint32_t next;             // +0x50
    int32_t areaId;            // +0x54
    float age;                // +0x58
    float emissionTimer;      // +0x5C
    float lifetime;           // +0x60
    int16_t intervalSpread;    // +0x64
    int16_t intervalBase;      // +0x66
    uint32_t countAndFlags;    // +0x68
    uint16_t runState;         // +0x6C
    uint8_t scaleFlags;        // +0x6E
    uint8_t eventFlags;        // +0x6F
    uint32_t generateOffset;  // +0x70
    uint32_t initOffset;      // +0x74
    uint32_t idleOffset;      // +0x78
    uint32_t dieOffset;       // +0x7C
};
struct OperationHeader {
    uint32_t tag;              // +0x00; code:8, words:5, work:6, consumed:1, stored:12
};
struct NoneOperation {
    OperationHeader header;    // +0x00
    uint8_t stored04[16]; // +0x04
};
struct GenerateKeyOperation {
    OperationHeader header;    // +0x00
    uint32_t cachedCurve; // +0x04
    uint8_t curveName[4]; // +0x08
    uint8_t mode; // +0x0C
    uint8_t stored0D[3]; // +0x0D
    float firstValue; // +0x10
};
struct DistanceOperation {
    OperationHeader header;    // +0x00
    float farDistance; // +0x04
    float nearDistance; // +0x08
    uint8_t flags; // +0x0C
    uint8_t stored0D[3]; // +0x0D
};
struct TrackingOperation {
    OperationHeader header;    // +0x00
    uint32_t flagsAndLevel; // +0x04
};
struct BoundsOperation {
    OperationHeader header;    // +0x00
    uint32_t boundsResource; // +0x04
    uint8_t storedName[4]; // +0x08
    float xyzScale[3]; // +0x0C
    uint32_t flags; // +0x18
};
struct LifeOperation {
    OperationHeader header;    // +0x00
    uint32_t status; // +0x04
    uint32_t cachedResource; // +0x08
    uint8_t resourceName[4]; // +0x0C
    uint8_t secondaryName[4]; // +0x10
    float position[3]; // +0x14
    uint8_t workWords; // +0x20
    int8_t resourceType; // +0x21
    int16_t life; // +0x22
    int16_t lifeSpread; // +0x24
    int16_t weight; // +0x26
    uint8_t mapObject; // +0x28
    uint8_t stored29[7]; // +0x29
};
struct VectorOperation {
    OperationHeader header;    // +0x00
    float xyz[3]; // +0x04
    uint8_t stored10[4]; // +0x10
};
struct SphereOperation {
    OperationHeader header;    // +0x00
    float radiusSpread; // +0x04
    float radiusBase; // +0x08
    uint8_t stored0C[4]; // +0x0C
};
struct SphereScaleOperation {
    OperationHeader header;    // +0x00
    float radiusSpread; // +0x04
    float radiusBase; // +0x08
    float axisScale[3]; // +0x0C
    float rotationZY[2]; // +0x18
};
struct ScalarOperation {
    OperationHeader header;    // +0x00
    float value; // +0x04
    uint8_t stored08[4]; // +0x08
};
struct ColorOperation {
    OperationHeader header;    // +0x00
    uint8_t rgba[4]; // +0x04
};
struct RandomRgbOperation {
    OperationHeader header;    // +0x00
    uint8_t rgbSpread[3]; // +0x04
    uint8_t stored07; // +0x07
};
struct RandomColorOperation {
    OperationHeader header;    // +0x00
    uint8_t spread; // +0x04
    uint8_t stored05[3]; // +0x05
};
struct RatesOperation {
    OperationHeader header;    // +0x00
    int16_t rgbaRate[4]; // +0x04
};
struct RandomRatesOperation {
    OperationHeader header;    // +0x00
    int16_t rgbSpread[3]; // +0x04
    uint8_t stored0A[2]; // +0x0A
};
struct SelectorOperation {
    OperationHeader header;    // +0x00
    uint16_t selector; // +0x04
    uint8_t stored06[2]; // +0x06
};
struct DirectionOperation {
    OperationHeader header;    // +0x00
    float radiusSpread; // +0x04
    float radiusBase; // +0x08
    float axisScale[3]; // +0x0C
    float rotationZY[2]; // +0x18
    float angle; // +0x20
    float angleSpread; // +0x24
    uint32_t flags; // +0x28
    int16_t subdivision; // +0x2C
    uint8_t stored2E[2]; // +0x2E
};
struct KeyOperation {
    OperationHeader header;    // +0x00
    uint32_t cachedCurve; // +0x04
    uint8_t curveName[4]; // +0x08
    uint32_t status; // +0x0C
};
struct FloatAt8Operation {
    OperationHeader header;    // +0x00
    uint32_t storedWord; // +0x04
    float value; // +0x08
};
struct RingOperation {
    OperationHeader header;    // +0x00
    float radii[4]; // +0x04
    uint8_t colors[16]; // +0x14
    int8_t angularDivisions; // +0x24
    int8_t intermediateRadii; // +0x25
    uint8_t stored26[2]; // +0x26
};
struct ResourceOperation {
    OperationHeader header;    // +0x00
    uint32_t cachedResource; // +0x04
    uint8_t resourceName[4]; // +0x08
};
struct FloatPairOperation {
    OperationHeader header;    // +0x00
    float value; // +0x04
    float spread; // +0x08
    uint8_t stored0C[4]; // +0x0C
};
struct FlareOperation {
    OperationHeader header;    // +0x00
    float size; // +0x04
    float screenColorRate; // +0x08
    uint8_t rgba[4]; // +0x0C
};
struct SplinePositionOperation {
    OperationHeader header;    // +0x00
    uint32_t cachedSpline; // +0x04
    uint8_t splineName[4]; // +0x08
    uint8_t flags; // +0x0C
    uint8_t stored0D[3]; // +0x0D
};
struct SplineKeyOperation {
    OperationHeader header;    // +0x00
    uint32_t cachedCurve; // +0x04
    uint8_t curveName[4]; // +0x08
    uint32_t status; // +0x0C
    uint32_t cachedSpline; // +0x10
    uint8_t splineName[4]; // +0x14
};
struct SpecularOperation {
    OperationHeader header;    // +0x00
    float lightRotation[3]; // +0x04
    uint8_t textureName[4]; // +0x10
    uint32_t cachedTexture; // +0x14
    float nearDistance; // +0x18
    float farDistance; // +0x1C
    uint8_t rgba[4]; // +0x20
    uint32_t flags; // +0x24
};
struct LineOperation {
    OperationHeader header;    // +0x00
    float length; // +0x04
    uint8_t colors[8]; // +0x08
};
struct LightOperation {
    OperationHeader header;    // +0x00
    float range; // +0x04
    float power; // +0x08
    float rangeRatio; // +0x0C
    float powerRatio; // +0x10
};
struct SoundPathOperation {
    OperationHeader header;    // +0x00
    uint8_t pathName[4]; // +0x04
    uint32_t cachedPath; // +0x08
    uint8_t stored0C[4]; // +0x0C
};
struct AttachOffsetsOperation {
    OperationHeader header;    // +0x00
    float casterOffset[3]; // +0x04
    float targetOffset[3]; // +0x10
};
struct AttachKeyOperation {
    OperationHeader header;    // +0x00
    uint32_t cachedCurve; // +0x04
    uint8_t curveName[4]; // +0x08
    uint32_t status; // +0x0C
    float initialFactor; // +0x10
    uint8_t flags; // +0x14
    uint8_t stored15[3]; // +0x15
};
struct LightIdOperation {
    OperationHeader header;    // +0x00
    uint32_t pointLightId; // +0x04
    uint8_t stored08[4]; // +0x08
};
struct HandleOperation {
    OperationHeader header;    // +0x00
    uint32_t resourceCell; // +0x04
};
struct OscillationOperation {
    OperationHeader header;    // +0x00
    float angularRate; // +0x04
    float phase; // +0x08
    uint8_t stored0C[4]; // +0x0C
};
struct AlphaDistanceOperation {
    OperationHeader header;    // +0x00
    float nearDistance; // +0x04
    float farDistance; // +0x08
    uint8_t flags; // +0x0C
    uint8_t stored0D[3]; // +0x0D
};
struct TextureAnimationOperation {
    OperationHeader header;    // +0x00
    int16_t cycle; // +0x04
    int16_t number; // +0x06
    uint8_t textureName[4]; // +0x08
    uint32_t cachedTexture; // +0x0C
    uint8_t stored10[104]; // +0x10
};
struct AlphaDistance4Operation {
    OperationHeader header;    // +0x00
    float nearEnd; // +0x04
    float nearStart; // +0x08
    float farStart; // +0x0C
    float farEnd; // +0x10
    uint8_t flags; // +0x14
    uint8_t stored15[3]; // +0x15
};
struct WeekColorOperation {
    OperationHeader header;    // +0x00
    uint32_t storedHeader; // +0x04
    uint8_t colors[32]; // +0x08
};
struct MoonColorOperation {
    OperationHeader header;    // +0x00
    uint32_t storedHeader; // +0x04
    uint8_t colors[48]; // +0x08
};
struct LinkOperation {
    OperationHeader header;    // +0x00
    uint32_t generatorCell; // +0x04
};
struct OcclusionOperation {
    OperationHeader header;    // +0x00
    float size; // +0x04
    float alphaRate; // +0x08
};
struct DepthRollOperation {
    OperationHeader header;    // +0x00
    float roll; // +0x04
    float offset; // +0x08
    uint8_t stored0C[4]; // +0x0C
};
struct DepthScaleOperation {
    OperationHeader header;    // +0x00
    float xyzBase[3]; // +0x04
    float nearDistance; // +0x10
    float rate; // +0x14
};
struct RumbleOperation {
    OperationHeader header;    // +0x00
    float nearRange; // +0x04
    float farRange; // +0x08
    float shakeRatio; // +0x0C
};
struct FlashOperation {
    OperationHeader header;    // +0x00
    float nearRange; // +0x04
    float farRange; // +0x08
    float centerNear; // +0x0C
    float centerFar; // +0x10
    float penaltyRate; // +0x14
    uint8_t flags; // +0x18
    uint8_t stored19[3]; // +0x19
};
struct SchedulerLinkOperation {
    OperationHeader header;    // +0x00
    uint32_t schedulerOrGenerator; // +0x04
    uint32_t generatorOrScheduler; // +0x08
    float linkedSample; // +0x0C
    uint8_t stored10[12]; // +0x10
};
#pragma pack(pop)
```

Operation structs describe the longest stored form. A shorter record ends at `words * 4`; optional suffix fields exist only inside that extent.
The fixed header occupies 128 payload bytes. Follow each list offset, decode operations, and stop after opcode 0.
A nonzero opcode advances by `words * 4` bytes, including its header. The terminator occupies four bytes.
Keep gaps between lists and bytes after the final terminator. They belong to the stored chunk, not to another operation.
Lists occur in generate, init, idle, die order, without overlap. All starts and record lengths are multiples of four bytes.

| Region | Bytes in the files |
|---|---|
| Fixed headers | 42,588,416 |
| Operations and terminators | 75,507,316 |
| Gaps and final alignment | 10,668,332; 18 nonzero bytes |
| Total payload | 128,764,064 |

## Fields

Values cover all 332,722 chunks in 11,719 physical DAT paths addressed by file IDs. File-ID aliases count once. Operation counts include repeated records.
VU variants build effects from animation-track samples. Frames use a 60 fps time base. Position values use the effect or model coordinate space; scale is dimensionless.
All described float fields are finite: no NaN or infinity. Values use at most six significant digits; nearby binary32 values can share a displayed label.
Integer quantities use steps of 1 unless an alignment is stated. Lists and operation byte lengths use steps of 4.

### GeneratorHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `attachment` | `uint32_t` | Actor placement and attachment selection. | Bit flags: each number is the sum of the masks of the bits that are on; some bit ranges store selectors. See attachment bits and modes below. |
| 0x04 | `stored04` | `uint32_t` | Attachment descriptor value copied into the runtime attachment record; authoring meaning unresolved. | 0 (332,722). |
| 0x08 | `firstActor` | `uint32_t` | First actor reference slot; cleared during setup. | 0 (332,722). |
| 0x0C | `secondActor` | `uint32_t` | Second actor reference slot; cleared during setup. | 0 (332,722). |
| 0x10 | `firstBlend` | `float` | Weight for position scale: 1 + (actor dimension - 1) * weight. A stored 0 uses weight 1. | 0 to 10; 264 distinct. |
| 0x14 | `secondBlend` | `float` | Weight for transform scale: 1 + (actor dimension - 1) * weight. A stored 0 uses weight 1. | 0 to 5; 297 distinct. |
| 0x18 | `stored18` | `uint32_t` | PS2 YmGeneraterHeader names the corresponding slot twin_attach_scale: scale for an attachment between two actors. The current loader skips this saved slot. | 0 to 1113961185; 306 distinct. |
| 0x1C | `offsetTag` | `uint32_t` | 0 disables attachment offsets; 1 resolves init opcode 0x7B on first use; a resolved runtime value is its address. | 0 (332,561); 1 (161). |
| 0x20 | `stored20` | `uint32_t` | PS2 YmGeneraterHeader names the corresponding slot childs: head of the child-generator list. The current loader skips this saved slot. | 0 to 1065353216; 5,413 distinct. |
| 0x50 | `next` | `uint32_t` | PS2 YmGeneraterHeader names the corresponding slot next: next generator link. Loading and cloning copy the saved link. | 0 to 57122864; 83,096 distinct. |
| 0x54 | `areaId` | `int32_t` | Key of an area lighting/fog group in [weather and lighting](Chunk_2F.md); 0 uses the zone defaults. An unmatched key also falls back to the zone. | Five keys, defined below. |
| 0x58 | `age` | `float` | Elapsed generator frames. | 0. |
| 0x5C | `emissionTimer` | `float` | Frames until next emission. | 0. |
| 0x60 | `lifetime` | `float` | Generator lifetime in frames; 0 means unlimited. | 0. |
| 0x64 | `intervalSpread` | `int16_t` | Exclusive random interval bound, in frames; 0 adds no random delay. | 0 to 8000; 123 distinct. |
| 0x66 | `intervalBase` | `int16_t` | Stored interval minus one, in frames; emission adds 1 and a random integer below intervalSpread. Thus 0 emits every frame without spread. | 0 to 32767; 716 distinct. |
| 0x68 | `countAndFlags` | `uint32_t` | Low 9 bits are repeat count minus one; other fields described below. | Bit flags: each number is the sum of the masks of the bits that are on; bits 0..8 store the repeat count. See countAndFlags bits below. |
| 0x6C | `runState` | `uint16_t` | Runtime pause state; setup clears the word. | Bit flags: each number is the sum of the masks of the bits that are on. See Runtime flag bytes below. |
| 0x6E | `scaleFlags` | `uint8_t` | Runtime density and timing flags; setup derives them from the resource name. | Bit flags: each number is the sum of the masks of the bits that are on. See Runtime flag bytes below. |
| 0x6F | `eventFlags` | `uint8_t` | Runtime special-effect flags; setup can preserve existing bits, as described below. | Bit flags: each number is the sum of the masks of the bits that are on. See Runtime flag bytes below. |
| 0x70 | `generateOffset` | `uint32_t` | Generator-update list; byte offset from chunk start. | 144 (332,711); 160 (11). |
| 0x74 | `initOffset` | `uint32_t` | Element-creation list; byte offset from chunk start. | 148 (705); 160 (247,362); 176 (62,744); 192 (21,415); 208 (286); 224 (208); 240 (2). |
| 0x78 | `idleOffset` | `uint32_t` | Element-update list; byte offset from chunk start. | 228 (705); 240 (16,709); 256 (13,228); 272 (19,192); 288 (27,748); 304 (32,848); 320 (42,018); 336 (30,510); 352 (29,989); 368 (25,730); 384 (22,698); 400 (15,786); 416 (15,095); 432 (10,080); 448 (8,481); 464 (8,212); 480 (7,264); 496 (4,012); 512 (1,668); 528 (596); 544 (102); 560 (45); 576 (5); 592 (1). |
| 0x7C | `dieOffset` | `uint32_t` | Element-expiry list; byte offset from chunk start. | 232 (705); 256 (12,159); 272 (7,179); 288 (16,806); 304 (19,578); 320 (28,115); 336 (22,514); 352 (27,516); 368 (35,736); 384 (21,876); 400 (24,708); 416 (23,498); 432 (12,782); 448 (18,445); 464 (8,987); 480 (12,270); 496 (9,067); 512 (6,008); 528 (5,272); 544 (5,924); 560 (5,317); 576 (4,224); 592 (1,896); 608 (1,117); 624 (683); 640 (262); 656 (53); 672 (20); 688 (5). |
| 0x24 | `storedVectors[0]` | `float` | PS2 YmGeneraterHeader names the corresponding slot ref_cnt and generated_num: reference count and generated-element count. The current loader skips this saved slot. | 2 values: 0; 1. |
| 0x28 | `storedVectors[1]` | `float` | PS2 YmGeneraterHeader names the corresponding slot vtx_pos: vertex-position work pointer. The current loader skips this saved slot. | 2 values: 0; 1. |
| 0x2C | `storedVectors[2]` | `float` | PS2 YmGeneraterHeader names the corresponding slot attach_childs: head of the attached-child list. The current loader skips this saved slot. | 2 values: 0; 1. |
| 0x30 | `storedVectors[3]` | `float` | PS2 YmGeneraterHeader names the corresponding slot fit_pos_scale[0]: position scale on X. The current loader skips this saved slot. | 0 to 38.6087; 667 distinct. |
| 0x34 | `storedVectors[4]` | `float` | PS2 YmGeneraterHeader names the corresponding slot fit_pos_scale[1]: position scale on Y. The current loader skips this saved slot. | 0 to 15.2941; 543 distinct. |
| 0x38 | `storedVectors[5]` | `float` | PS2 YmGeneraterHeader names the corresponding slot fit_pos_scale[2]: position scale on Z. The current loader skips this saved slot. | 0 to 15.2941; 550 distinct. |
| 0x3C | `storedVectors[6]` | `float` | PS2 YmGeneraterHeader names the corresponding slot parent_elem: parent effect element. The current loader skips this saved slot. | 2 values: 0; 1. |
| 0x40 | `storedVectors[7]` | `float` | PS2 YmGeneraterHeader names the corresponding slot fit_model_scale[0]: model scale on X. The current loader skips this saved slot. | 0 to 15.2941; 598 distinct. |
| 0x44 | `storedVectors[8]` | `float` | PS2 YmGeneraterHeader names the corresponding slot fit_model_scale[1]: model scale on Y. The current loader skips this saved slot. | 0 to 15.2941; 591 distinct. |
| 0x48 | `storedVectors[9]` | `float` | PS2 YmGeneraterHeader names the corresponding slot fit_model_scale[2]: model scale on Z. The current loader skips this saved slot. | 0 to 15.2941; 598 distinct. |
| 0x4C | `storedVectors[10]` | `float` | PS2 YmGeneraterHeader names the corresponding slot prev: previous generator link. The current loader skips this saved slot. | 2 values: 0; 1. |

Area keys in the files:

| Value | Meaning | Records |
|---|---|---|
| 0 | Zone default lighting and fog. | 331,972 |
| 808547941 | Area lighting/fog group named `ev10`. | 22 |
| 825259621 | Area lighting/fog group named `ev01`. | 673 |
| 842036837 | Area lighting/fog group named `ev02`. | 54 |
| 1059648955 | Area lookup key `0x3F28F5BB`; zone defaults when no group matches. | 1 |

### attachment

The low nibble and bit 16 form placement mode. Bits 4..9 plus bit 18 select the first actor point; bits 10..15 select the second actor point.
Bits 20..23 select position scaling; bits 24..27 select transform scaling. The two blend rates interpolate actor dimensions toward unit scale.
| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Low four bits of placement mode; combine with bit 16 as mode = low nibble + 16 * bit 16 | 139,379 |
| 1 | `0x2` | Low four bits of placement mode; combine with bit 16 as mode = low nibble + 16 * bit 16 | 73,342 |
| 2 | `0x4` | Low four bits of placement mode; combine with bit 16 as mode = low nibble + 16 * bit 16 | 11,482 |
| 3 | `0x8` | Low four bits of placement mode; combine with bit 16 as mode = low nibble + 16 * bit 16 | 13,796 |
| 4 | `0x10` | Primary entity point/matrix selector low 6 bits; bit 18 supplies bit 6 | 90,408 |
| 5 | `0x20` | Primary entity point/matrix selector low 6 bits; bit 18 supplies bit 6 | 55,963 |
| 6 | `0x40` | Primary entity point/matrix selector low 6 bits; bit 18 supplies bit 6 | 81,238 |
| 7 | `0x80` | Primary entity point/matrix selector low 6 bits; bit 18 supplies bit 6 | 62,825 |
| 8 | `0x100` | Primary entity point/matrix selector low 6 bits; bit 18 supplies bit 6 | 83,991 |
| 9 | `0x200` | Primary entity point/matrix selector low 6 bits; bit 18 supplies bit 6 | 49,876 |
| 10 | `0x400` | Secondary entity point/matrix selector 0..63 | 79,179 |
| 11 | `0x800` | Secondary entity point/matrix selector 0..63 | 23,451 |
| 12 | `0x1000` | Secondary entity point/matrix selector 0..63 | 23,315 |
| 13 | `0x2000` | Secondary entity point/matrix selector 0..63 | 22,539 |
| 14 | `0x4000` | Secondary entity point/matrix selector 0..63 | 59,524 |
| 15 | `0x8000` | Secondary entity point/matrix selector 0..63 | 58,470 |
| 16 | `0x10000` | High placement mode bit | 1,992 |
| 18 | `0x40000` | Primary entity selector extension: adds 64 | 444 |
| 20 | `0x100000` | Position inheritance scale mode, values 0..15 | 875 |
| 21 | `0x200000` | Position inheritance scale mode, values 0..15 | 85 |
| 22 | `0x400000` | Position inheritance scale mode, values 0..15 | 98,689 |
| 23 | `0x800000` | Position inheritance scale mode, values 0..15 | 27,828 |
| 24 | `0x1000000` | Transform inheritance scale mode, values 0..15 | 150 |
| 25 | `0x2000000` | Transform inheritance scale mode, values 0..15 | 136 |
| 26 | `0x4000000` | Transform inheritance scale mode, values 0..15 | 101,717 |
| 27 | `0x8000000` | Transform inheritance scale mode, values 0..15 | 31,803 |
| 19 | `0x80000` | PS2 source places this bit inside YmAttachData::sub_attach_point (bits 16..19). PC attribute inheritance copies bit 19 from the source; a distinct PC placement role remains unproved. | 0 |
| 17, 28..31 | `0xF0020000` | PS2 source places bit 17 inside YmAttachData::sub_attach_point; bits 28..31 lie beyond its named fields. PC inheritance preserves these destination bits; further PC behavior remains unproved. | 0 |

For example, `attachment = 0x11` contains masks `0x1 + 0x10`: placement mode 1, first actor point 1, second actor point 0 and unit scale modes.

### Placement modes

| Value | Meaning | Records |
|---|---|---|
| 0 | Identity; generator attachment refresh exits without building | 113,509 |
| 1 | Primary selected point, primary yaw | 127,789 |
| 2 | Secondary selected point, secondary yaw | 67,255 |
| 3 | Look-at transform primary selected point toward secondary selected point; return separation | 732 |
| 4 | Secondary selected point, primary yaw | 7,324 |
| 5 | Primary selected point, secondary yaw | 27 |
| 6 | Look-at transform secondary selected point toward primary selected point; return separation | 486 |
| 7 | Primary selected point with yaw-pitch view basis | 4 |
| 8 | Secondary selected point with yaw-pitch view basis | 1 |
| 9 | Primary selected matrix | 9,562 |
| 10 | Secondary selected matrix | 1,312 |
| 11 | Primary selected point with yaw derived from selected primary matrix | 26 |
| 12 | Secondary selected point with yaw derived from selected secondary matrix | 95 |
| 13 | Two selected points, alternate BuildLookAtTransform mode1 | 131 |
| 14 | Zone main-light position transformed by zone basis; identity orientation | 1,393 |
| 15 | Zone sub-light position transformed by zone basis; identity orientation | 1,084 |
| 16 | Look-at between two selectors on primary actor; return separation | 4 |
| 17 | Look-at between two selectors on secondary actor; return separation | 0 |
| 18 | Look-at from secondary selected point toward primary selected point | 849 |
| 19 | Secondary actor selector2 position, y plus0.18; identity orientation | 9 |
| 20 | Full zone transform | 923 |
| 21 | Zone rotation/basis with zero translation | 15 |
| 22 | Mode3 using primary target actor as secondary | 0 |
| 23 | Mode4 using primary target actor as secondary | 0 |
| 24 | Mode5 using primary target actor as secondary | 0 |
| 25 | Mode6 using primary target actor as secondary | 0 |
| 26 | Mode13 using primary target actor as secondary | 192 |
| 27 | Mode18 using primary target actor as secondary | 0 |
| 28 | Identity | 0 |
| 29 | Identity | 0 |
| 30 | Identity | 0 |
| 31 | Identity | 0 |

### Position scale modes

| Value | Meaning | Records |
|---|---|---|
| 0 | Unit scale (1,1,1) | 205,367 |
| 1 | primary actor width on X/Z only; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 775 |
| 2 | primary actor height on Y only; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 6 |
| 3 | primary actor width on X/Z and height on Y; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 57 |
| 4 | primary actor uniform maximum of width/height; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 98,634 |
| 5 | secondary actor width on X/Z only; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 33 |
| 6 | secondary actor height on Y only; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 12 |
| 7 | secondary actor width on X/Z and height on Y; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 10 |
| 8 | secondary actor uniform maximum of width/height; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 27,828 |
| 9 | Unit scale (1,1,1) | 0 |
| 10 | Unit scale (1,1,1) | 0 |
| 11 | Unit scale (1,1,1) | 0 |
| 12 | Unit scale (1,1,1) | 0 |
| 13 | Unit scale (1,1,1) | 0 |
| 14 | Unit scale (1,1,1) | 0 |
| 15 | Unit scale (1,1,1) | 0 |

### Transform scale modes

| Value | Meaning | Records |
|---|---|---|
| 0 | Unit scale (1,1,1) | 199,067 |
| 1 | primary actor width on X/Z only; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 19 |
| 2 | primary actor height on Y only; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 5 |
| 3 | primary actor width on X/Z and height on Y; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 111 |
| 4 | primary actor uniform maximum of width/height; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 101,687 |
| 5 | secondary actor width on X/Z only; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 10 |
| 6 | secondary actor height on Y only; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 10 |
| 7 | secondary actor width on X/Z and height on Y; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 10 |
| 8 | secondary actor uniform maximum of width/height; use blend 1 when the stored blend is 0; scale = (actorScale-1)*blend+1 | 31,803 |
| 9 | Unit scale (1,1,1) | 0 |
| 10 | Unit scale (1,1,1) | 0 |
| 11 | Unit scale (1,1,1) | 0 |
| 12 | Unit scale (1,1,1) | 0 |
| 13 | Unit scale (1,1,1) | 0 |
| 14 | Unit scale (1,1,1) | 0 |
| 15 | Unit scale (1,1,1) | 0 |

### Actor point selectors

Selectors address the actor's [skeleton/model points](Chunk_29.md), whose numbering depends on the model. For example, 52 uses the footstep-effect position, and 54 maps to model point 126. In the tables, the selected actor is the actor being placed; the other actor is its aiming reference. Matrix placement modes pass selectors 48..53 directly as matrix indices instead of applying their point-position rules. Selectors 54..60 map to 126, 127, 102, 103, 104, 105 and 106 for both point and matrix selection.

First actor:

| Value | Meaning | Records |
|---|---|---|
| 0 | Actor point index 0 | 193,566 |
| 1 | Actor point index 1 | 2,342 |
| 2 | Actor point index 2 | 96 |
| 3 | Actor point index 3 | 80 |
| 4 | Actor point index 4 | 143 |
| 5 | Actor point index 5 | 886 |
| 6 | Actor point index 6 | 1,401 |
| 7 | Actor point index 7 | 1,878 |
| 8 | Actor point index 8 | 4,975 |
| 9 | Actor point index 9 | 802 |
| 10 | Actor point index 10 | 9,920 |
| 11 | Actor point index 11 | 4,414 |
| 12 | Actor point index 12 | 157 |
| 13 | Actor point index 13 | 10 |
| 14 | Actor point index 14 | 11 |
| 15 | Actor point index 15 | 2 |
| 16 | Actor point index 16 | 1 |
| 17 | Actor point index 17 | 25 |
| 18 | Actor point index 18 | 1 |
| 19 | Actor point index 19 | 1 |
| 20 | Actor point index 20 | 28 |
| 21 | Actor point index 21 | 36,917 |
| 22 | Actor point index 22 | 1,363 |
| 23 | Actor point index 23 | 7,173 |
| 24 | Actor point index 24 | 4,080 |
| 25 | Actor point index 25 | 65 |
| 26 | Actor point index 26 | 532 |
| 27 | Actor point index 27 | 530 |
| 28 | Actor point index 28 | 7,226 |
| 29 | Actor point index 29 | 1,877 |
| 30 | Actor point index 30 | 1,552 |
| 31 | Actor point index 31 | 736 |
| 32 | Actor point index 32 | 587 |
| 33 | Actor point index 33 | 477 |
| 34 | Actor point index 34 | 255 |
| 35 | Actor point index 35 | 314 |
| 36 | Actor point index 36 | 200 |
| 37 | Actor point index 37 | 296 |
| 38 | Actor point index 38 | 132 |
| 39 | Actor point index 39 | 121 |
| 40 | Actor point index 40 | 1,248 |
| 41 | Actor point index 41 | 26 |
| 42 | Actor point index 42 | 826 |
| 43 | Actor point index 43 | 22,851 |
| 44 | Actor point index 44 | 8 |
| 45 | Actor point index 45 | 73 |
| 46 | Actor point index 46 | 100 |
| 47 | Actor point index 47 | 146 |
| 48 | Terrain hit along actor point 0 vertical segment y-1 to y+6 | 2,434 |
| 49 | Closest of selected actor points 13..20 to other actor position | 58 |
| 50 | Same position search as 49 | 154 |
| 51 | Closest of selected actor points 13..20 to active camera eye | 2 |
| 52 | Selected skeleton footstep-effect position | 10,335 |
| 53 | Selected skeleton current position | 7,230 |
| 54 | Selected actor point 126 | 410 |
| 55 | Selected actor point 127 | 603 |
| 56 | Selected actor point 102 | 172 |
| 57 | Selected actor point 103 | 207 |
| 58 | Selected actor point 104 | 195 |
| 59 | Selected actor point 105 | 14 |
| 60 | Selected actor point 106 | 14 |
| 61 | Actor point index 61 | 0 |
| 62 | Actor point index 62 | 0 |
| 63 | Actor point index 63 | 0 |
| 64 | Actor point index 64 | 0 |
| 65 | Actor point index 65 | 0 |
| 66 | Actor point index 66 | 0 |
| 67 | Actor point index 67 | 0 |
| 68 | Actor point index 68 | 0 |
| 69 | Actor point index 69 | 0 |
| 70 | Actor point index 70 | 0 |
| 71 | Actor point index 71 | 0 |
| 72 | Actor point index 72 | 0 |
| 73 | Actor point index 73 | 0 |
| 74 | Actor point index 74 | 0 |
| 75 | Actor point index 75 | 0 |
| 76 | Actor point index 76 | 0 |
| 77 | Actor point index 77 | 0 |
| 78 | Actor point index 78 | 0 |
| 79 | Actor point index 79 | 0 |
| 80 | Actor point index 80 | 0 |
| 81 | Actor point index 81 | 0 |
| 82 | Actor point index 82 | 0 |
| 83 | Actor point index 83 | 0 |
| 84 | Actor point index 84 | 0 |
| 85 | Actor point index 85 | 0 |
| 86 | Actor point index 86 | 0 |
| 87 | Actor point index 87 | 0 |
| 88 | Actor point index 88 | 0 |
| 89 | Actor point index 89 | 0 |
| 90 | Actor point index 90 | 0 |
| 91 | Actor point index 91 | 0 |
| 92 | Actor point index 92 | 0 |
| 93 | Actor point index 93 | 0 |
| 94 | Actor point index 94 | 0 |
| 95 | Actor point index 95 | 56 |
| 96 | Actor point index 96 | 70 |
| 97 | Actor point index 97 | 70 |
| 98 | Actor point index 98 | 45 |
| 99 | Actor point index 99 | 49 |
| 100 | Actor point index 100 | 77 |
| 101 | Actor point index 101 | 77 |
| 102 | Actor point index 102 | 0 |
| 103 | Actor point index 103 | 0 |
| 104 | Actor point index 104 | 0 |
| 105 | Actor point index 105 | 0 |
| 106 | Actor point index 106 | 0 |
| 107 | Actor point index 107 | 0 |
| 108 | Actor point index 108 | 0 |
| 109 | Actor point index 109 | 0 |
| 110 | Actor point index 110 | 0 |
| 111 | Actor point index 111 | 0 |
| 112 | Actor point index 112 | 0 |
| 113 | Actor point index 113 | 0 |
| 114 | Actor point index 114 | 0 |
| 115 | Actor point index 115 | 0 |
| 116 | Actor point index 116 | 0 |
| 117 | Actor point index 117 | 0 |
| 118 | Actor point index 118 | 0 |
| 119 | Actor point index 119 | 0 |
| 120 | Actor point index 120 | 0 |
| 121 | Actor point index 121 | 0 |
| 122 | Actor point index 122 | 0 |
| 123 | Actor point index 123 | 0 |
| 124 | Actor point index 124 | 0 |
| 125 | Actor point index 125 | 0 |
| 126 | Actor point index 126 | 0 |
| 127 | Actor point index 127 | 0 |

Second actor:

| Value | Meaning | Records |
|---|---|---|
| 0 | Actor point index 0 | 247,840 |
| 1 | Actor point index 1 | 2,267 |
| 2 | Actor point index 2 | 90 |
| 3 | Actor point index 3 | 0 |
| 4 | Actor point index 4 | 4 |
| 5 | Actor point index 5 | 613 |
| 6 | Actor point index 6 | 339 |
| 7 | Actor point index 7 | 334 |
| 8 | Actor point index 8 | 1 |
| 9 | Actor point index 9 | 17 |
| 10 | Actor point index 10 | 393 |
| 11 | Actor point index 11 | 116 |
| 12 | Actor point index 12 | 55 |
| 13 | Actor point index 13 | 686 |
| 14 | Actor point index 14 | 6 |
| 15 | Actor point index 15 | 0 |
| 16 | Actor point index 16 | 0 |
| 17 | Actor point index 17 | 0 |
| 18 | Actor point index 18 | 0 |
| 19 | Actor point index 19 | 9 |
| 20 | Actor point index 20 | 3 |
| 21 | Actor point index 21 | 19,649 |
| 22 | Actor point index 22 | 555 |
| 23 | Actor point index 23 | 414 |
| 24 | Actor point index 24 | 204 |
| 25 | Actor point index 25 | 0 |
| 26 | Actor point index 26 | 41 |
| 27 | Actor point index 27 | 33 |
| 28 | Actor point index 28 | 377 |
| 29 | Actor point index 29 | 118 |
| 30 | Actor point index 30 | 76 |
| 31 | Actor point index 31 | 12 |
| 32 | Actor point index 32 | 7 |
| 33 | Actor point index 33 | 16 |
| 34 | Actor point index 34 | 2 |
| 35 | Actor point index 35 | 3 |
| 36 | Actor point index 36 | 0 |
| 37 | Actor point index 37 | 0 |
| 38 | Actor point index 38 | 3 |
| 39 | Actor point index 39 | 2 |
| 40 | Actor point index 40 | 15 |
| 41 | Actor point index 41 | 2 |
| 42 | Actor point index 42 | 1 |
| 43 | Actor point index 43 | 20,322 |
| 44 | Actor point index 44 | 0 |
| 45 | Actor point index 45 | 5 |
| 46 | Actor point index 46 | 54 |
| 47 | Actor point index 47 | 5 |
| 48 | Terrain hit along actor point 0 vertical segment y-1 to y+6 | 2,864 |
| 49 | Closest of selected actor points 13..20 to other actor position | 34,528 |
| 50 | Same position search as 49 | 610 |
| 51 | Closest of selected actor points 13..20 to active camera eye | 26 |
| 52 | Selected skeleton footstep-effect position | 0 |
| 53 | Selected skeleton current position | 0 |
| 54 | Selected actor point 126 | 3 |
| 55 | Selected actor point 127 | 2 |
| 56 | Selected actor point 102 | 0 |
| 57 | Selected actor point 103 | 0 |
| 58 | Selected actor point 104 | 0 |
| 59 | Selected actor point 105 | 0 |
| 60 | Selected actor point 106 | 0 |
| 61 | Actor point index 61 | 0 |
| 62 | Actor point index 62 | 0 |
| 63 | Actor point index 63 | 0 |

### Runtime flag bytes

Setup clears `runState` and rebuilds `scaleFlags`. For names starting with `~`, it preserves `eventFlags` unless the resolved resource is sound (type 0x3D). Other names clear `eventFlags`. Setup then adds effect-specific event bits. The counts below describe the serialized bytes.

runState:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Pause generator updates. | 0 |
| 4 | `0x10` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 57,134 |
| 5 | `0x20` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 55,003 |
| 6 | `0x40` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 56,079 |
| 7 | `0x80` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 57,706 |
| 8 | `0x100` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 53,894 |
| 9 | `0x200` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 54,141 |
| 10 | `0x400` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 55,494 |
| 11 | `0x800` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 57,738 |
| 12 | `0x1000` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 53,254 |
| 13 | `0x2000` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 48,586 |
| 14 | `0x4000` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 45,613 |
| 15 | `0x8000` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 49,422 |
| 1..3 | `0xE` | Serialized runState bit cleared when the generator is prepared; the stored value does not survive preparation. | 0 |

scaleFlags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Scale repeated emission by effect density * 0.3; VU sample counts of at least 20 use effect density * 0.5. | 48,487 |
| 1 | `0x2` | Use unclamped frame delta times effect density for the emission timer. | 62,585 |
| 2 | `0x4` | Preparation clears initial activation when set; name decoding clears this bit first. | 59,460 |
| 3 | `0x8` | Serialized scaleFlags bit replaced during preparation by zero or by flags decoded from the resource name. | 31,150 |
| 4 | `0x10` | Serialized scaleFlags bit replaced during preparation by zero or by flags decoded from the resource name. | 57,178 |
| 5 | `0x20` | Dust-weather classification. | 46,284 |
| 6 | `0x40` | Dry-weather classification. | 37,630 |
| 7 | `0x80` | Suppress geometry drawing when effect density is zero. | 65,632 |

eventFlags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Special terrain-projection effect rule. | 66,337 |
| 1 | `0x2` | Bypass reference orientation when lighting. | 44,522 |
| 2..7 | `0xFC` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For example, stored `runState = 0x30` contains `0x10 + 0x20`; setup clears both. Stored `scaleFlags = 3` contains `0x1 + 0x2`, selecting both density rules. Stored `eventFlags = 3` contains `0x1 + 0x2`, enabling both special-effect rules.

### List extents and gaps

| List | Operations before terminator | List length, bytes including terminator | Gap before list, bytes |
|---|---|---|---|
| generate | 6 values: 0; 1; 2; 3; 4; 5. | 20 values: 4; 8; 12; 16; 20; 24; 28; 32; 36; 40; 44; 48; 52; 56; 60; 64; 68; 72; 76; 92. | 2 values: 0; 16. |
| init | 23 values: 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12; 13; 14; 15; 16; 17; 18; 19; 20; 21; 22; 23; 24. | 68 to 432; 86 distinct. | 5 values: 0; 4; 8; 12; 20. |
| idle | 17 values: 0; 1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12; 13; 14; 15; 16. | 35 values: 4; 8; 12; 16; 20; 24; 28; 32; 36; 40; 44; 48; 52; 56; 60; 64; 68; 72; 76; 80; 84; 88; 92; 96; 100; 104; 108; 112; 116; 120; 124; 128; 132; 136; 180. | 4 values: 0; 4; 8; 12. |
| die | 8 values: 0; 1; 2; 3; 4; 5; 8; 9. | 12 values: 4; 8; 12; 16; 20; 28; 32; 40; 52; 64; 100; 112. | 4 values: 0; 4; 8; 12. |
Final alignment length: 4 values: 0; 4; 8; 12 bytes. Gap and alignment byte values: 0 (10,668,314); 3 (3); 33 (1); 43 (1); 48 (6); 117 (3); 186 (1); 195 (1); 255 (2).

### countAndFlags

Bits 0..8 hold repeat count minus one: 54 values: 0; 1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12; 13; 14; 15; 16; 17; 18; 19; 20; 21; 22; 23; 24; 25; 26; 27; 28; 29; 31; 33; 34; 35; 36; 37; 39; 43; 49; 59; 64; 65; 69; 79; 89; 99; 149; 159; 169; 199; 249; 299; 300; 399. Repeating emission produces that count plus one; VU emission creates one element.
| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Repeat-count bit; bits 0..8 hold count minus one. | 44,065 |
| 1 | `0x2` | Repeat-count bit; bits 0..8 hold count minus one. | 24,121 |
| 2 | `0x4` | Repeat-count bit; bits 0..8 hold count minus one. | 20,898 |
| 3 | `0x8` | Repeat-count bit; bits 0..8 hold count minus one. | 9,288 |
| 4 | `0x10` | Repeat-count bit; bits 0..8 hold count minus one. | 2,818 |
| 5 | `0x20` | Repeat-count bit; bits 0..8 hold count minus one. | 398 |
| 6 | `0x40` | Repeat-count bit; bits 0..8 hold count minus one. | 220 |
| 7 | `0x80` | Repeat-count bit; bits 0..8 hold count minus one. | 61 |
| 8 | `0x100` | Repeat-count bit; bits 0..8 hold count minus one. | 31 |
| 9 | `0x200` | Refresh attachment transforms during element updates. | 4,247 |
| 10 | `0x400` | Treat as a one-shot generator regardless of element lifetime. | 7,690 |
| 11 | `0x800` | Generator active. | 0 |
| 12 | `0x1000` | Activate during preparation. | 105,591 |
| 13 | `0x2000` | PS2 source names the corresponding generator flag never_die. PC cloning copies it; a PC behavior controlled by this flag remains unproved. | 0 |
| 14 | `0x4000` | Bit 0 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 237 |
| 15 | `0x8000` | Bit 1 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 1,737 |
| 16 | `0x10000` | Bit 2 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 1,290 |
| 17 | `0x20000` | Bit 3 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 825 |
| 18 | `0x40000` | Bit 4 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 1,616 |
| 19 | `0x80000` | Bit 5 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 842 |
| 20 | `0x100000` | Bit 6 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 83 |
| 21 | `0x200000` | Bit 7 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 17 |
| 22 | `0x400000` | Bit 8 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 0 |
| 23 | `0x800000` | Bit 9 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 0 |
| 24 | `0x1000000` | Bit 10 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 0 |
| 25 | `0x2000000` | Bit 11 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 0 |
| 26 | `0x4000000` | Bit 12 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 0 |
| 27 | `0x8000000` | Bit 13 of the 14-bit activation carryover field. Starting a non-initially-active timed clone stores elapsed scheduler frames here. | 0 |
| 28 | `0x10000000` | PS2 source names the corresponding generator flag is_generate_clipping. PC cloning copies it; a PC behavior controlled by this flag remains unproved. | 0 |
| 29 | `0x20000000` | Use VU particle variants and emit one element per timer event. | 13,522 |
| 30 | `0x40000000` | PS2 source names the corresponding generator flag draw_simple_frame. PC cloning copies it; a PC behavior controlled by this flag remains unproved. | 42,454 |
| 31 | `0x80000000` | PS2 source names the corresponding generator flag draw_wire_frame. PC cloning copies it; a PC behavior controlled by this flag remains unproved. | 0 |

Bits 14..27 store activation carryover in frames: 17 values: 0; 1; 6; 9; 10; 15; 20; 30; 34; 40; 41; 50; 60; 80; 100; 200; 208.

For example, `countAndFlags = 0x1200` contains `0x1000 + 0x200`: activate during preparation and refresh attachment transforms; the zero repeat field emits one element per timer event.

### OperationHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `tag` | `uint32_t` | Packed fields below. | 0 to 2100225; 1,735 distinct. |
| bits 0..7 | `code` | `uint32_t` bits | Opcode; 0 ends this list. | 0 to 158; 151 distinct. |
| bits 8..12 | `words` | `uint32_t` bits | Record size in 4-byte words; nonzero operations include the header. | 13 values: 0; 1; 2; 3; 4; 5; 6; 7; 8; 10; 12; 14; 30. |
| bits 13..18 | `work` | `uint32_t` bits | 4-byte-word offset from the element work-area start. | 32 values: 0; 1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12; 13; 14; 15; 16; 17; 18; 19; 20; 21; 22; 23; 24; 25; 26; 27; 28; 29; 30; 33. |
| bits 19..19 | `consumed` | `uint32_t` bits | Bit 19: the idle compiler marks a record after ordering it; clear means not yet consumed. | 0 (6,425,563); the client compiler also writes 1 (0 in the files). |
| bits 20..31 | `stored` | `uint32_t` bits | PS2 source names bits 19..30 padding and bit 31 error_yet, the warning-already-reported latch. The PC compiler uses bit 19 separately; PC meaning of bits 20..31 remains unconfirmed. | 0 (6,424,084); 2 (1,479). |
The element work area starts immediately after its fixed class data. `work = 3` selects byte 12 of that area, not byte 12 of the chunk.
A work vector occupies three or four floats. A curve work key stores a handle at +0, status at +4 and an initial scalar or linked-operation address at +8.
Curve status bits 0..3 select linear (0) or eased (1..15) sampling. For model blend-weight operations, bit 4 chooses time of day instead of lifetime progress. Bits 5..13 give the number of cycles: 0 samples the full progress including endpoint 1; 1..511 sample `(cycles * progress) mod 1`, so 1 wraps back to the first key at the endpoint. Model blend-weight curves ignore this count when bit 4 selects time of day. The visibility time-of-day curve also uses this repeat count. Other curve operations use their opcode's time source and ignore those time/repeat bits.
Curve units follow the output: positions in model units, colors in fractions of 255, angles in half-turns converted to radians.
A centered float random spread `r` adds a value from `[-r, r)`; a uniform float spread adds `[0, r)` for positive `r`. Integer random bounds are exclusive.

The client accepts work indexes 0..63: multiply by 4 to get byte offsets 0..252 in the element work area. Index 0 is the first slot, not a missing-slot sentinel. The record size field can encode 0..31 words; nonzero opcodes use a positive size sufficient for their arguments. Terminator size bits do not change its four-byte extent.

### Operation arguments

Each opcode table names its argument form. Form offsets are relative to that operation header. Values combine all operations using that form.
Names occupy exactly four raw bytes with no terminator; spaces are significant. Cache words hold serialized values and become runtime references.

A cache value of 0 means no cached handle; setup can fill it from the adjacent name. The life record also uses the runtime sentinel 1 described below. Names are raw four-byte keys rather than text strings; for example, `62 75 72 65` names curve `bure`, and `73 61 6E 6E` names spline `sann`.

### NoneOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 2,678,616 records; size in bytes: 3 values: 4; 8; 20. |
| 0x04 | `stored04` | `uint8_t[16]` | Opaque optional operand bytes for this argument form. Their interpretation must be checked per opcode; preserve bytes within words * 4. | 21 byte values: 0 (293,940); 1 (921); 2 (125); 3 (252); 4 (57); 5 (208); 6 (82); 7 (165); 8 (11); 9 (25); 10 (2); 11 (103); 12 (9); 13 (3); 14 (24); 15 (5); 16 (4); 17 (2); 23 (18); 30 (10); 31 (2). Counts are bytes. |

### GenerateKeyOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 6,468 records; size in bytes: 20. |
| 0x04 | `cachedCurve` | `uint32_t` | Curve reference replaced with a handle while loading. | 0 (6,468). |
| 0x08 | `curveName` | `uint8_t[4]` | Four-byte name of a [keyframe curve](Chunk_19.md) (type 0x19). | Exactly 4 raw bytes, no terminator; byte values 48 to 122; `31 6b 33 6a` to `79 79 79 79`; 568 distinct. |
| 0x0C | `mode` | `uint8_t` | Low nibble selects the generator curve evaluator: 0 linear, nonzero eased. | In the documented files: 0 (6,104), 1 (364). The sampler masks the mode with 0x0F. |
| 0x0D | `stored0D` | `uint8_t[3]` | PS2 source names this GenerateRangeGClipTag::status: remaining bytes of its status storage. | 0. |
| 0x10 | `firstValue` | `float` | First-key override used by generate opcode 0x04, in emissions/second. Clone startup can replace it with the template repeat field. | 21 values: 0; 1; 2; 3; 4; 5; 6; 7; 8; 10; 12; 15; 16; 18; 20; 30; 40; 60; 90; 120; 180. |

The client accepts every evaluator nibble below; the high nibble has no effect.

| Value | Meaning | Records |
|---|---|---|
| 0 | Linear. | 6,104 |
| 1 | Quadratic ease in/out. | 364 |
| 2 | Quadratic ease in/out. | 0 |
| 3 | Quadratic ease in/out. | 0 |
| 4 | Quadratic ease in/out. | 0 |
| 5 | Quadratic ease in/out. | 0 |
| 6 | Quadratic ease in/out. | 0 |
| 7 | Quadratic ease in/out. | 0 |
| 8 | Quadratic ease in/out. | 0 |
| 9 | Quadratic ease in/out. | 0 |
| 10 | Quadratic ease in/out. | 0 |
| 11 | Quadratic ease in/out. | 0 |
| 12 | Quadratic ease in/out. | 0 |
| 13 | Quadratic ease in/out. | 0 |
| 14 | Quadratic ease in/out. | 0 |
| 15 | Quadratic ease in/out. | 0 |

### DistanceOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 78,285 records; size in bytes: 16. |
| 0x04 | `farDistance` | `float` | Far clipping distance; zero uses zone draw distance. | -70 to 2200; 208 distinct position units. |
| 0x08 | `nearDistance` | `float` | Near clipping distance. | 41 values: -9; -1; -1.3411e-07; -4.47035e-08; -3.72529e-08; 0; 3.72529e-08; 5.96046e-08; 0.0999999; 0.1; 0.3; 1; 2; 3; 4; 5; 6; 7; 8; 10; 12; 14; 15; 20; 24; 30; 35; 36; 40; 45; 50; 60; 100; 110; 121; 130; 161; 400; 600 (nearby binary32 values share a rounded label) position units. |
| 0x0C | `flags` | `uint8_t` | Bit 0 deactivates the generator when clipped. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |
| 0x0D | `stored0D` | `uint8_t[3]` | PS2 source names this GenerateCorrectKeyTag::status: remaining bytes of the KeyStatus word at +0x0C. | 0. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Deactivate generator when clipped. | 6 |
| 1..7 | `0xFE` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For example, `flags = 1` contains `0x1`: deactivate the clipped generator.

### TrackingOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 189,811 record; size in bytes: 8. |
| 0x04 | `flagsAndLevel` | `uint32_t` | Bits 0 and 1 choose translation and rotation tracking. Bits 2..9 hold a blend weight in 1/255 steps; 0 keeps the current matrix and 255 copies the attachment matrix. | Bit flags: each number is the sum of the masks of the bits that are on; some bit ranges store quantities. See the bits below. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Blend translation row. | 188,970 |
| 1 | `0x2` | Blend rotation rows. | 59,408 |
| 2 | `0x4` | Blend-level bit; bits 2..9 form level /255. | 189,182 |
| 3 | `0x8` | Blend-level bit; bits 2..9 form level /255. | 188,673 |
| 4 | `0x10` | Blend-level bit; bits 2..9 form level /255. | 188,965 |
| 5 | `0x20` | Blend-level bit; bits 2..9 form level /255. | 188,926 |
| 6 | `0x40` | Blend-level bit; bits 2..9 form level /255. | 189,167 |
| 7 | `0x80` | Blend-level bit; bits 2..9 form level /255. | 188,982 |
| 8 | `0x100` | Blend-level bit; bits 2..9 form level /255. | 189,240 |
| 9 | `0x200` | Blend-level bit; bits 2..9 form level /255. | 188,512 |
| 10..31 | `0xFFFFFC00` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

Blend level: 48 values: 0; 10; 18; 20; 25; 35; 40; 50; 53; 55; 56; 57; 60; 64; 65; 71; 75; 79; 80; 81; 85; 88; 90; 95; 96; 100; 103; 105; 110; 113; 115; 120; 125; 128; 135; 145; 150; 155; 160; 165; 175; 185; 195; 200; 205; 240; 251; 255 1/255.

For example, `flagsAndLevel = 1023` contains `0x1 + 0x2 + 0x3FC`: track position and rotation with blend level 255/255 = 1.

### BoundsOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 21,974 records; size in bytes: 28. |
| 0x04 | `boundsResource` | `uint32_t` | Optional bounds-vertex resource cell; 0 uses a unit box. | 0 (21,974). |
| 0x08 | `storedName` | `uint8_t[4]` | PS2 source names this GenerateViewGClipTag::res_id: resource ID slot, rather than an anonymous name. | Exactly 4 raw bytes, no terminator; byte values 0 to 0; `00 00 00 00` (21,974). |
| 0x0C | `xyzScale` | `float[3]` | Bounding-box scale. | [0]: 0.2 to 200; 83 distinct multipliers. [1]: 0.2 to 200; 85 distinct multipliers. [2]: 0 to 200; 80 distinct multipliers. |
| 0x18 | `flags` | `uint32_t` | Bit 1 enables the projected depth-interval test; preserve other bits until their function is established. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | PS2 source names this status bit clip_then_deactive. PC bounds testing reads bit 1; a PC deactivation role for bit 0 remains unproved. | 45 |
| 1 | `0x2` | Test depth interval. | 86 |
| 2..31 | `0xFFFFFFFC` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For example, `flags = 2` contains `0x2`: enable depth-interval testing.

### LifeOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 332,722 records; size in bytes: 48. |
| 0x04 | `status` | `uint32_t` | Flags copied to the new element. | Bit flags: each number is the sum of the masks of the bits that are on. See Element flags bits below. |
| 0x08 | `cachedResource` | `uint32_t` | Cached manager cell or map-node reference. | 0 (332,722). |
| 0x0C | `resourceName` | `uint8_t[4]` | Four-byte resource name. | Exactly 4 raw bytes, no terminator; byte values 0 to 127; `00 00 00 00` to `7a 7a 32 62`; 9,850 distinct. |
| 0x10 | `secondaryName` | `uint8_t[4]` | PS2 source names this InitLifeTag::res_id2: second resource ID slot; its PC lookup purpose remains unproved. | Exactly 4 raw bytes, no terminator; byte values 0 to 128; `00 00 00 00` (332,669); `00 00 00 80` (53). |
| 0x14 | `position` | `float[3]` | Initial x, y, z position. | [0]: -4560 to 5190.2; 48,313 distinct position units. [1]: -1447.1 to 710; 39,916 distinct position units. [2]: -2200 to 1923; 47,018 distinct position units. |
| 0x20 | `workWords` | `uint8_t` | Number of four-byte words allocated after the element class. A value of 4 allocates 16 bytes; 0 allocates no work area. | 38 values: 0; 4; 8; 12; 16; 20; 24; 28; 32; 36; 40; 44; 48; 52; 56; 60; 64; 68; 72; 76; 80; 84; 88; 92; 96; 100; 104; 108; 112; 116; 120; 124; 128; 132; 136; 144; 156; 180 4-byte words. |
| 0x21 | `resourceType` | `int8_t` | Resource or procedural element kind. | Element kind, defined in the Resource type table below. |
| 0x22 | `life` | `int16_t` | Element duration; 0 selects a one-shot generator. | -32748 to 31767; 439 distinct frames at 60 fps. |
| 0x24 | `lifeSpread` | `int16_t` | Random amount added to duration. | 0 to 6000; 114 distinct frames at 60 fps. |
| 0x26 | `weight` | `int16_t` | PS2 source names this InitLifeTag::weight: signed weight slot; its PC weighting role remains unproved. | 0. |
| 0x28 | `mapObject` | `uint8_t` | Runtime cache-kind flag: 0 treats cachedResource as a resource handle cell; any nonzero byte treats it as a zone-model node. Name lookup sets this flag. See [zone geometry](Chunk_1C.md). | 0 (332,716); 1 (6); other nonzero bytes have the same cache interpretation (0 records). |
| 0x29 | `stored29` | `uint8_t[7]` | PS2 source names this InitLifeTag::padding: seven padding bytes following cMapObjFlag. | 0. |

Element flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Camera-facing draw when orientation mode 0; orientation modes 1/2 use cross-product facing construction | 207,643 |
| 1 | `0x2` | Apply scale after local rotation instead of before | 1,259 |
| 2 | `0x4` | Camera-relative coordinates: without bit3 use view rotation only; with bit3 position is already view-space | 6,573 |
| 3 | `0x8` | Use cached identity/source matrix; with bit2 treat position as direct view-space and enable fixed-FOV billboard path | 2,458 |
| 6 | `0x40` | Orientation selector bit0, part of bits6..8 enum | 35,123 |
| 7 | `0x80` | Orientation selector bit1, part of bits6..8 enum | 30,292 |
| 8 | `0x100` | Orientation selector bit2, part of bits6..8 enum | 0 |
| 9 | `0x200` | Use SetRotationXyz instead of default SetRotation | 39,406 |
| 12 | `0x1000` | Enable depth-buffer writes | 9,706 |
| 13 | `0x2000` | View-source selector bit0: with bit14 select yaw/pitch/yaw-pitch view rotation; also bypass reference orientation composition | 103 |
| 14 | `0x4000` | View-source selector bit1: with bit13 select yaw/pitch/yaw-pitch view rotation; also bypass reference orientation composition | 12,888 |
| 16 | `0x10000` | Enable zone directional lighting | 10,613 |
| 17 | `0x20000` | Translate reference origin to view space, then add element position as view-space offset; bypass reference orientation composition | 787 |
| 18 | `0x40000` | Enable projected-origin viewport visibility test; passed inverted as final zone-model drawing option | 6,431 |
| 20 | `0x100000` | Select distortion model, ring or morph element. | 2,735 |
| 21 | `0x200000` | Select lightmap/model-effect element variant. | 1,439 |
| 22 | `0x400000` | Use depthBias alone as depth key; suppress projection depth-bias adjustment | 22,871 |
| 23 | `0x800000` | Allow creation inheritance commands to copy parent reference transform and inherited scale | 61,918 |
| 24 | `0x1000000` | Select specular model element. | 4,128 |
| 25 | `0x2000000` | Disable zone fog | 9,581 |
| 26 | `0x4000000` | Transform initial position through inverse view, reversing z first. | 233 |
| 27 | `0x8000000` | Force depth key to depthBias-viewZ+400; suppress projection depth-bias adjustment | 15,493 |
| 28 | `0x10000000` | Select primary texture-stage path; selects zone-model texture option and texture-alpha operation | 3,299 |
| 29 | `0x20000000` | After lifetime expiry wait for attached resource reference count to fall to 1 before destroying element | 103 |
| 30 | `0x40000000` | PS2 source names bit 30 ElemStatus::disable_alpha_test. This is the historical authoring name; a corresponding PC behavior remains unproved. | 547 |
| 31 | `0x80000000` | PS2 source names bit 31 ElemStatus::quick_activate. This is the historical authoring name; a corresponding PC behavior remains unproved. | 4,529 |
| 4, 5, 10, 11, 15, 19 | `0x88C30` | PS2 source names these ElemStatus bits check_floor, die_bound, fog_enable, link_ref_mtx, cam_rotz_disable and scissor_enable, respectively. Matching PC behavior for these stored bits remains unproved. | 0 |

Orientation mode:

| Value | Meaning | Records |
|---|---|---|
| 0 | No extra orientation. | 297,542 |
| 1 | Face prior position including elevation. | 4,888 |
| 2 | Face prior position horizontally. | 57 |
| 3 | Face active camera. | 30,235 |
| 4 | Does not enter the extra-facing branch, which accepts only modes 1..3. Ordinary placement and rotation still apply. | 0 |
| 5 | Does not enter the extra-facing branch, which accepts only modes 1..3. Ordinary placement and rotation still apply. | 0 |
| 6 | Does not enter the extra-facing branch, which accepts only modes 1..3. Ordinary placement and rotation still apply. | 0 |
| 7 | Does not enter the extra-facing branch, which accepts only modes 1..3. Ordinary placement and rotation still apply. | 0 |

View source:

| Value | Meaning | Records |
|---|---|---|
| 0 | View rotation. | 319,731 |
| 1 | Yaw view. | 103 |
| 2 | Pitch view. | 12,888 |
| 3 | Yaw-pitch view. | 0 |

Resource type:

| Value | Meaning | Records |
|---|---|---|
| 1 | Skeleton element. | 12 |
| 11 | [Geometry model](Chunk_1F.md) (type 0x1F). | 227,740 |
| 12 | Geometry model (type 0x1F). | 0 |
| 14 | [Frame animation](Chunk_21.md) (type 0x21). | 56,751 |
| 29 | [Morph mesh](Chunk_25.md) (type 0x25). | 1,748 |
| 31 | Geometry model (type 0x1F). | 0 |
| 33 | Frame animation (type 0x21). | 0 |
| 34 | Procedural distortion. | 3,179 |
| 35 | VU line. | 1 |
| 36 | Procedural ring. | 1,293 |
| 37 | Morph mesh (type 0x25). | 0 |
| 44 | Base effect element. | 6 |
| 57 | Lens flare (type 0x21). | 1,086 |
| 61 | [Sound](Chunk_3D.md). | 15,107 |
| 71 | Procedural point light. | 16,097 |
| 87 | Procedural element with no drawing. | 9,688 |
| 90 | Disintegration. | 7 |
| 92 | Floating text. | 7 |

Other signed resource-type bytes (-128..127) use the base effect-element constructor, with that type used for resource lookup (0 records outside the table).

`cachedResource = 0` requests name resolution; 1 (0 records in the files) is the runtime sentinel for a procedural element without a resource. `mapObject = 0` means resource cell; any nonzero byte means zone-model node.

For example, `status = 8388609` contains `0x800000 + 0x1`: retain the parent transform and draw facing the camera in orientation mode 0.

### VectorOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 1,298,860 records; size in bytes: 2 values: 16; 20. |
| 0x04 | `xyz` | `float[3]` | Three independent components in x, y, z order. | [0]: -1010 to 1001; 20,539 distinct units given in the opcode table. [1]: -100 to 1610; 25,085 distinct units given in the opcode table. [2]: -301 to 1010; 18,190 distinct units given in the opcode table. |
| 0x10 | `stored10` | `uint8_t[4]` | Going by the values, reserved or alignment bytes after the defined operands; every present span in the supplied corpus is zero. Preserve them. | 0. |

### SphereOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 12,454 records; size in bytes: 16. |
| 0x04 | `radiusSpread` | `float` | Random radius contribution. | 0 to 25; 167 distinct position units. |
| 0x08 | `radiusBase` | `float` | Value added to the random radius. | 0 to 10; 97 distinct position units. |
| 0x0C | `stored0C` | `uint8_t[4]` | PS2 source names this IdleDepthRollTag::range: depth-roll range float. | 0. |

### SphereScaleOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 20,702 records; size in bytes: 32. |
| 0x04 | `radiusSpread` | `float` | Random radius contribution. | 0 to 100; 599 distinct position units. |
| 0x08 | `radiusBase` | `float` | Value added to the random radius. | 0 to 380; 732 distinct position units. |
| 0x0C | `axisScale` | `float[3]` | Per-axis scale applied to the sphere. | [0]: 0 to 22.6; 786 distinct multipliers. [1]: -1 to 59.9999; 531 distinct multipliers. [2]: 0 to 55.9999; 804 distinct multipliers. |
| 0x18 | `rotationZY` | `float[2]` | Z rotation followed by Y rotation. | [0]: 40 values: -0.855186; -0.698111; -0.523583; -0.349056; -0.261792; -0.244339; -0.157075; -0.122169; -0.104717; -0.0872639; -0.0698111; -0.0174528; -2.98023e-08; -7.45058e-09; 0; 3.72529e-09; 7.45058e-09; 0.0174528; 0.0349056; 0.0523583; 0.0698111; 0.139621; 0.174528; 0.244339; 0.349056; 0.383961; 0.610847; 0.680658; 0.959903; 1.04717; 1.27405; 1.39622; 1.57074; 1.57075; 1.5882 (nearby binary32 values share a rounded label) radians. [1]: -3.1415 to 3.1415; 655 distinct radians. |

### ScalarOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 422,311 record; size in bytes: 2 values: 8; 12. |
| 0x04 | `value` | `float` | Scalar used by the selected operation. | -20000 to 50000; 13,453 distinct units given in the opcode table. |
| 0x08 | `stored08` | `uint8_t[4]` | PS2 source names this InitSpecifyPointLightTag::padding: padding word after the point-light ID. | 0. |

### ColorOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 326,034 records; size in bytes: 8. |
| 0x04 | `rgba` | `uint8_t[4]` | Red, green, blue and alpha bytes; 0 is zero intensity/transparent, 255 is full intensity/opaque. Final drawing also applies the blend selector. | 0 to 255; 254 distinct channel levels. |

### RandomRgbOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 28,525 records; size in bytes: 8. |
| 0x04 | `rgbSpread` | `uint8_t[3]` | Separate upper bounds for red, green and blue increments. | 0 to 240; 79 distinct channel levels. |
| 0x07 | `stored07` | `uint8_t` | PS2 source names this InitRgbRTag::alpha: alpha slot accompanying the random RGB ranges. | 0. |

### RandomColorOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 7,485 records; size in bytes: 8. |
| 0x04 | `spread` | `uint8_t` | One random increment shared by red, green and blue. | 60 values: 0; 4; 5; 6; 7; 8; 9; 10; 11; 12; 13; 14; 15; 16; 17; 18; 19; 20; 21; 22; 23; 24; 25; 26; 27; 28; 29; 30; 31; 32; 33; 35; 36; 37; 38; 40; 41; 42; 44; 45; 48; 49; 50; 54; 57; 58; 60; 62; 64; 66; 70; 75; 80; 86; 89; 90; 100; 102; 109; 120 channel levels. |
| 0x05 | `stored05` | `uint8_t[3]` | Going by the values, reserved or alignment bytes after the defined operands; every present span in the supplied corpus is zero. Preserve them. | 0. |

### RatesOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 71,701 record; size in bytes: 12. |
| 0x04 | `rgbaRate` | `int16_t[4]` | Signed red, green, blue and alpha rates. | [0]: -2272 to 1840; 446 distinct 1/256 channel step per frame; idle opcode 0x0C changes this rate per second. [1]: -3232 to 1432; 501 distinct 1/256 channel step per frame; idle opcode 0x0C changes this rate per second. [2]: -2624 to 14400; 548 distinct 1/256 channel step per frame; idle opcode 0x0C changes this rate per second. [3]: 0 1/256 channel step per frame; idle opcode 0x0C changes this rate per second. |

### RandomRatesOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 3,835 records; size in bytes: 12. |
| 0x04 | `rgbSpread` | `int16_t[3]` | Centered random contribution to each signed color rate. | [0]: 55 values: -1024; -608; -512; -496; -448; -416; -384; -352; -336; -320; -288; -272; -256; -240; -208; -192; -160; -144; -128; -112; -96; -80; -64; -48; -32; -21; -16; -10; -5; -2; -1; 0; 1; 2; 3; 4; 5; 6; 10; 11; 16; 32; 48; 64; 80; 96; 112; 128; 144; 192; 208; 224; 240; 304; 832 1/256 channel step per frame. [1]: 58 values: -704; -576; -512; -496; -448; -432; -416; -384; -368; -336; -320; -288; -272; -256; -240; -208; -192; -176; -165; -160; -144; -128; -112; -96; -80; -64; -50; -48; -32; -16; -9; -6; -1; 0; 1; 2; 3; 5; 6; 10; 11; 16; 32; 48; 64; 80; 96; 112; 128; 144; 160; 176; 192; 224; 240; 288; 384; 544 1/256 channel step per frame. [2]: 55 values: -1024; -512; -448; -416; -384; -336; -320; -288; -272; -256; -240; -208; -192; -160; -128; -112; -96; -64; -58; -50; -48; -32; -16; -14; -10; -9; -3; -2; -1; 0; 1; 2; 3; 5; 6; 9; 10; 11; 16; 32; 48; 64; 80; 96; 112; 128; 144; 160; 192; 240; 256; 272; 288; 416; 496 1/256 channel step per frame. |
| 0x0A | `stored0A` | `uint8_t[2]` | PS2 source names this InitRgbRV_WTag::alpha: signed alpha-rate slot after the three random RGB rates. | 0. |

### SelectorOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 116,549 records; size in bytes: 8. |
| 0x04 | `selector` | `uint16_t` | Low byte selects color blending; high byte supplies alpha in modes 98, 100 and 104. | Modes and alpha-byte values below; 65535 is the draw-setup sentinel for the existing selector (0 records). |
| 0x06 | `stored06` | `uint8_t[2]` | Going by the values, reserved or alignment bytes after the defined operands; every present span in the supplied corpus is zero. Preserve them. | 0. |

The low byte selects the blend factors below. A factor multiplies a color before the source and destination colors are combined. These counts combine both creation opcodes. The client accepts all listed modes even when their count is zero.

| Value | Meaning | Records |
|---|---|---|
| 0 | Replace the destination color (source * 1 + destination * 0). | 0 |
| 3 | Alpha blend (source * alpha + destination * (1-alpha)). | 0 |
| 64 | Keep the current blend factors; frame drawing also selects texture-factor alpha. | 15 |
| 65 | Subtract source * alpha from destination. | 509 |
| 66 | Subtract source * alpha from destination. | 1,705 |
| 67 | Subtract source * alpha from destination. | 54 |
| 68 | Alpha blend (source * alpha + destination * (1-alpha)). | 69,477 |
| 70 | Darken destination by 1-alpha; add no source color. | 106 |
| 71 | Darken destination by 1-alpha; add no source color. | 12 |
| 72 | Add source * alpha to destination; use black fog. | 43,121 |
| 73 | Add source * alpha to destination; keep normal fog. | 60 |
| 75 | Keeps the previously set D3DRS_SRCBLEND and D3DRS_DESTBLEND factors. The selector reaches the blend-setup switch default; other drawing state setup still runs. | 1 |
| 76 | Keeps the previously set D3DRS_SRCBLEND and D3DRS_DESTBLEND factors. The selector reaches the blend-setup switch default; other drawing state setup still runs. | 12 |
| 98 | Subtract source * alpha from destination; high byte supplies alpha. | 1 |
| 100 | Alpha blend; twice the high byte supplies alpha, capped at 255. | 1,429 |
| 104 | Add source * alpha to destination; twice the high byte supplies alpha, capped at 255. | 40 |
| 108 | Keeps the previously set D3DRS_SRCBLEND and D3DRS_DESTBLEND factors. The selector reaches the blend-setup switch default; other drawing state setup still runs. | 2 |
| 116 | Keeps the previously set D3DRS_SRCBLEND and D3DRS_DESTBLEND factors. The selector reaches the blend-setup switch default; other drawing state setup still runs. | 1 |
| 132 | Keeps the previously set D3DRS_SRCBLEND and D3DRS_DESTBLEND factors. The selector reaches the blend-setup switch default; other drawing state setup still runs. | 4 |

Other low bytes keep the current source and destination blend factors (0 records beyond the default-mode rows above). The full word `65535` (`0xFFFF`) requests the element's existing selector when passed to drawing setup (0 records). Creation opcode 0x43 stores a separate selector for ground-projected model effects; base elements ignore that opcode.

The alpha byte is an unsigned level from 0 to 255: 0 is transparent and 255 is opaque. For modes 100 and 104, 128..255 all give alpha 255. In the files, 14 alpha-byte values: 8, 30, 40, 50, 60, 70, 73, 80, 90, 100, 120, 126, 127, 128. Other modes ignore the high byte. For example, selector `32868 = 0x8064` means mode 100 with alpha byte 128, producing alpha 255.

### DirectionOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 66,521 record; size in bytes: 48. |
| 0x04 | `radiusSpread` | `float` | Random radius contribution. | 0 to 300; 2,269 distinct position units. |
| 0x08 | `radiusBase` | `float` | Value added to the random radius. | 0 to 600; 3,567 distinct position units. |
| 0x0C | `axisScale` | `float[3]` | Per-axis scale. | [0]: 0 to 50.9999; 882 distinct multipliers. [1]: 0 to 199.999; 892 distinct multipliers. [2]: 0 to 44.9998; 827 distinct multipliers. |
| 0x18 | `rotationZY` | `float[2]` | Z rotation followed by Y rotation. | [0]: -3.1415 to 3.1415; 1,081 distinct radians. [1]: -3.1415 to 3.1415; 872 distinct radians. |
| 0x20 | `angle` | `float` | Base Z direction angle. | -3.1415 to 3.1415; 892 distinct radians. |
| 0x24 | `angleSpread` | `float` | Centered random Z angle contribution. | 0 to 3.14159; 1,077 distinct radians. |
| 0x28 | `flags` | `uint32_t` | Bit 0 uses the element matrix for the direction. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |
| 0x2C | `subdivision` | `int16_t` | Nonzero divides azimuth into count+1 directions; zero uses random azimuth. | 0 to 110; 66 distinct steps. |
| 0x2E | `stored2E` | `uint8_t[2]` | PS2 source names this InitBallRangeDX2Tag::padding1: two padding bytes after sub_divide. | 0. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Use element matrix. | 8,187 |
| 1..31 | `0xFFFFFFFE` | PS2 source names bits 1..30 of this status word padding; bit 31 has no declared name. A PC role for this entire range remains unproved. | 0 |

For example, `flags = 1` contains `0x1`: transform the direction through the element matrix.

### KeyOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 473,702 records; size in bytes: 16. |
| 0x04 | `cachedCurve` | `uint32_t` | Curve reference replaced with a handle while loading. | 0 (473,702). |
| 0x08 | `curveName` | `uint8_t[4]` | Four-byte name of a [keyframe curve](Chunk_19.md) (type 0x19). | Exactly 4 raw bytes, no terminator; byte values 0 to 122; `00 00 00 00` to `7a 7a 7a 7a`; 15,660 distinct. |
| 0x0C | `status` | `uint32_t` | Curve selection, time source and repeat count. | Bit flags: each number is the sum of the masks of the bits that are on; some bit ranges store quantities. See the bits below. |

Curve status:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 83,975 |
| 1 | `0x2` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 4 |
| 2 | `0x4` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 4 |
| 3 | `0x8` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 4 |
| 4 | `0x10` | Time of day for model blend-weight curves; clear uses lifetime progress. Other opcodes choose their own time source. | 26 |
| 5 | `0x20` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 2,374 |
| 6 | `0x40` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 1,835 |
| 7 | `0x80` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 1,428 |
| 8 | `0x100` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 822 |
| 9 | `0x200` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 1,080 |
| 10 | `0x400` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 638 |
| 11 | `0x800` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 399 |
| 12 | `0x1000` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 367 |
| 13 | `0x2000` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 46 |
| 14..31 | `0xFFFFC000` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

The client accepts these evaluator-nibble values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Linear. | 389,727 |
| 1 | Quadratic ease in/out. | 83,971 |
| 2 | Quadratic ease in/out. | 0 |
| 3 | Quadratic ease in/out. | 0 |
| 4 | Quadratic ease in/out. | 0 |
| 5 | Quadratic ease in/out. | 0 |
| 6 | Quadratic ease in/out. | 0 |
| 7 | Quadratic ease in/out. | 0 |
| 8 | Quadratic ease in/out. | 0 |
| 9 | Quadratic ease in/out. | 0 |
| 10 | Quadratic ease in/out. | 0 |
| 11 | Quadratic ease in/out. | 0 |
| 12 | Quadratic ease in/out. | 0 |
| 13 | Quadratic ease in/out. | 0 |
| 14 | Quadratic ease in/out. | 0 |
| 15 | Quadratic ease in/out. | 4 |
Repeat count: 59 values: 0; 1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 12; 14; 15; 16; 18; 20; 21; 24; 25; 26; 28; 30; 31; 35; 40; 41; 45; 50; 55; 56; 60; 75; 79; 80; 85; 90; 94; 95; 100; 110; 115; 120; 125; 130; 140; 150; 180; 200; 220; 225; 250; 260; 280; 300; 315; 335; 500; 511.

For example, `status = 129` contains `0x1 + 0x80`.
The evaluator nibble is 1; the stored cycle count is 4. Only opcodes that read the cycle field use that count.

### FloatAt8Operation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 5,676 records; size in bytes: 12. |
| 0x04 | `storedWord` | `uint32_t` | PS2 source names this InitDistElemParamTag::size: distortion size slot; PC init 0x32 instead uses amount at +0x08. | 0 to 1090623887; 92 distinct. |
| 0x08 | `value` | `float` | Distortion parameter; model, morph and flat distortion draws shift X and Y by this amount. Ring distortion stores it without applying that shift. | 0 to 10; 332 distinct position units. |

Other element kinds ignore this parameter.

### RingOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 1,293 records; size in bytes: 40. |
| 0x04 | `radii` | `float[4]` | Four ring-band radii. | [0]: 0 to 80; 68 distinct position units. [1]: 0 to 95; 112 distinct position units. [2]: 0 to 100; 106 distinct position units. [3]: 54 values: 0; 0.2; 0.5; 0.82; 0.899999; 0.9; 1; 1.02; 1.05; 1.1; 1.2; 1.3; 1.5; 1.6; 1.9; 2; 2.1; 2.42; 2.45; 2.5; 2.6; 2.71; 2.9; 3; 3.1; 3.2; 3.3; 3.7; 4; 4.7; 5; 5.99999; 10; 11; 50; 90; 108; 120 (nearby binary32 values share a rounded label) position units. |
| 0x14 | `colors` | `uint8_t[16]` | Four red, green, blue, alpha colors. | 0 to 255; 133 distinct channel levels. |
| 0x24 | `angularDivisions` | `int8_t` | Number of angular divisions. | 21 values: 0; 3; 6; 8; 10; 12; 15; 16; 18; 20; 23; 24; 26; 28; 30; 32; 34; 36; 40; 48; 63 segments. |
| 0x25 | `intermediateRadii` | `int8_t` | Number of intermediate radial layers: 0 uses two total layers, 1 uses three, and 2 uses four. Counts 3 to 125 also give four layers; 126 and 127 wrap to negative signed-byte totals after adding 2. | 3 values: 0; 1; 2 layers. |
| 0x26 | `stored26` | `uint8_t[2]` | PS2 source names this InitRingElemParamTag::padding: two padding bytes after the division counts. | 0. |

### ResourceOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 38,434 records; size in bytes: 12. |
| 0x04 | `cachedResource` | `uint32_t` | Resource reference replaced with a handle while loading. | 0 (38,434). |
| 0x08 | `resourceName` | `uint8_t[4]` | Four-byte name of a generator (type 0x05), or a [scheduler](Chunk_07.md) for die opcode 2. | Exactly 4 raw bytes, no terminator; byte values 32 to 122; `30 30 30 31` to `7a 77 61 32`; 1,898 distinct. |

### FloatPairOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 76,727 records; size in bytes: 2 values: 12; 16. |
| 0x04 | `value` | `float` | Base value. | -231 to 12000; 1,779 distinct units given in the opcode table. |
| 0x08 | `spread` | `float` | Second scalar. | -8.59999 to 3000; 305 distinct units given in the opcode table. |
| 0x0C | `stored0C` | `uint8_t[4]` | PS2 source names this InitSoundElemParamTag::width: sound width at +0x0C for init 0x4C; this name does not apply to every FloatPairOperation opcode. | 7 values: 0; 61; 64; 128; 192; 204; 205. |

### FlareOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 1,086 records; size in bytes: 16. |
| 0x04 | `size` | `float` | PS2 source uses this size as the world-space light radius projected to the screen for flare visibility testing. PC init copies it to the flare element. | 15 values: 2; 5; 8; 10; 14; 20; 31; 50; 60; 70; 80; 90; 100; 150; 300. |
| 0x08 | `screenColorRate` | `float` | PS2 source uses this as the screen-coloring multiplier: visibility power times center falloff times this rate scales the screen wash. PC init copies it to the flare element. | 19 values: 0; 0.1; 0.2; 0.22001; 0.3; 0.4; 0.5; 0.6; 0.7; 0.75 (nearby binary32 values share a rounded label). |
| 0x0C | `rgba` | `uint8_t[4]` | Screen-wash red, green, blue and alpha. If all four bytes are 0, use (128,128,128,128) instead. | 20 values: 0; 10; 20; 30; 35; 40; 50; 60; 70; 80; 90; 100; 110; 120; 128; 130; 140; 150; 160; 170 channel levels. |

### SplinePositionOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 646 records; size in bytes: 16. |
| 0x04 | `cachedSpline` | `uint32_t` | Resolved type-0x3E spline reference. | 0 (646). |
| 0x08 | `splineName` | `uint8_t[4]` | Four-byte name of a [vertex spline](Chunk_3E.md); for example, `sann` or `ring`. | Exactly 4 raw bytes, no terminator; byte values 0 to 121; `00 00 00 00` (11); `30 38 31 37` (10); `33 70 20 20` (20); `33 70 6f 69` (97); `34 37 33 31` (8); `61 70 75 72` (1); `62 73 20 20` (51); `63 79 6f 20` (1); `65 6c 65 5f` (1); `68 69 76 31` (3); `68 69 76 32` (3); `68 70 31 33` (10); `6b 69 64 6f` (2); `6d 61 77 61` (1); `6d 64 6c 5f` (10); `6d 6a 20 20` (4); `6f 63 74 70` (15); `70 30 20 20` (4); `70 32 20 20` (2); `70 35 20 20` (9); `70 6f 69 6e` (24); `70 70 20 20` (6); `70 74 20 20` (5); `72 69 6e 67` (3); `72 6f 6b 75` (28); `73 31 70 74` (8); `73 32 70 74` (8); `73 33 70 74` (8); `73 34 70 74` (10); `73 35 70 69` (12); `73 61 6e 6e` (227); `73 65 6e 20` (8); `73 65 6e 6e` (30); `74 65 6e 6e` (1); `74 72 69 33` (1); `75 72 61 6e` (2); `76 70 6f 73` (2). |
| 0x0C | `flags` | `uint8_t` | Bit 0 applies the element matrix. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |
| 0x0D | `stored0D` | `uint8_t[3]` | Going by the values, reserved or alignment bytes after the defined operands; every present span in the supplied corpus is zero. Preserve them. | 0. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Apply element matrix. | 11 |
| 1..7 | `0xFE` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For example, `flags = 1` contains `0x1`: transform the spline offset through the element matrix.

### SplineKeyOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 669 records; size in bytes: 24. |
| 0x04 | `cachedCurve` | `uint32_t` | Curve reference. | 0 (669). |
| 0x08 | `curveName` | `uint8_t[4]` | Four-byte name of a [keyframe curve](Chunk_19.md). | Exactly 4 raw bytes, no terminator; byte values 0 to 112; `00 00 00 00` (642); `66 31 70 6d` (5); `66 32 70 6d` (1); `6b 30 30 34` (21). |
| 0x0C | `status` | `uint32_t` | Curve selection, time source and repeat count. | Bit flags: each number is the sum of the masks of the bits that are on; some bit ranges store quantities. See the bits below. |
| 0x10 | `cachedSpline` | `uint32_t` | Type-0x3E spline reference. | 0 (669). |
| 0x14 | `splineName` | `uint8_t[4]` | Four-byte name of a [vertex spline](Chunk_3E.md). | Exactly 4 raw bytes, no terminator; byte values 32 to 121; `30 31 20 20` to `77 61 30 33`; 111 distinct. |

Curve status:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 0 |
| 1 | `0x2` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 0 |
| 2 | `0x4` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 0 |
| 3 | `0x8` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 0 |
| 4 | `0x10` | Time of day for model blend-weight curves; clear uses lifetime progress. Other opcodes choose their own time source. | 0 |
| 5 | `0x20` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 6 | `0x40` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 7 | `0x80` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 8 | `0x100` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 9 | `0x200` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 10 | `0x400` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 11 | `0x800` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 12 | `0x1000` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 13 | `0x2000` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 14..31 | `0xFFFFC000` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

The client accepts these evaluator-nibble values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Linear. | 669 |
| 1 | Quadratic ease in/out. | 0 |
| 2 | Quadratic ease in/out. | 0 |
| 3 | Quadratic ease in/out. | 0 |
| 4 | Quadratic ease in/out. | 0 |
| 5 | Quadratic ease in/out. | 0 |
| 6 | Quadratic ease in/out. | 0 |
| 7 | Quadratic ease in/out. | 0 |
| 8 | Quadratic ease in/out. | 0 |
| 9 | Quadratic ease in/out. | 0 |
| 10 | Quadratic ease in/out. | 0 |
| 11 | Quadratic ease in/out. | 0 |
| 12 | Quadratic ease in/out. | 0 |
| 13 | Quadratic ease in/out. | 0 |
| 14 | Quadratic ease in/out. | 0 |
| 15 | Quadratic ease in/out. | 0 |
Repeat count: 0.

For example, `status = 0` contains no masks; it selects linear sampling and one cycle.

### SpecularOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 4,126 records; size in bytes: 40. |
| 0x04 | `lightRotation` | `float[3]` | Light rotation angles. | [0]: -3.1415 to 3.1415; 166 distinct radians. [1]: -3.1415 to 3.1415; 163 distinct radians. [2]: -3.1415 to 3.1415; 164 distinct radians. |
| 0x10 | `textureName` | `uint8_t[4]` | Four-byte type-0x0A resource name. | Exactly 4 raw bytes, no terminator; byte values 0 to 122; `00 00 00 00` to `79 73 70 20`; 136 distinct. |
| 0x14 | `cachedTexture` | `uint32_t` | Resolved texture resource. | 0 (4,126). |
| 0x18 | `nearDistance` | `float` | PS2 source names this InitSpecularElemParamTag::near_: near distance slot copied into the specular element. | 19 values: 0; 1; 3; 4; 5; 6; 10; 10.9; 15; 20; 30; 32; 40; 50; 100 (nearby binary32 values share a rounded label) position units. |
| 0x1C | `farDistance` | `float` | PS2 source names this InitSpecularElemParamTag::far_: far distance slot copied into the specular element. | 16 values: 0; 1.8; 10; 20; 30; 30.1; 40; 50; 60; 62.1; 100; 150; 200 (nearby binary32 values share a rounded label) position units. |
| 0x20 | `rgba` | `uint8_t[4]` | Red, green, blue and alpha. | 0 to 255; 152 distinct channel levels. |
| 0x24 | `flags` | `uint32_t` | Bit 0 selects supplied light rotation; bit 1 adds camera rotation. PS2 source names bit 2 on_clip; PC creation copies it to the element. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Use supplied light rotation and unscaled RGB tint; clear uses fixed light rotation and scales RGB by the element color. | 4,061 |
| 1 | `0x2` | Rotate the supplied light with the camera; only applies when bit 0 is set. | 3,558 |
| 2 | `0x4` | PS2 source names bit 2 on_clip and passes it to KO_Vum::SpecularDraw. PC creation copies it to the specular element; this does not establish a PC drawing effect. | 2,653 |
| 3..31 | `0xFFFFFFF8` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For example, `flags = 7` contains `0x1 + 0x2 + 0x4`: use the supplied light rotation and camera rotation; bit 2 has no drawing effect.

### LineOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 1 record; size in bytes: 16. |
| 0x04 | `length` | `float` | Line length. | 0.5 position units. |
| 0x08 | `colors` | `uint8_t[8]` | First and second RGBA colors. | 128 channel levels. |

### LightOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 16,097 records; size in bytes: 20. |
| 0x04 | `range` | `float` | Point-light range. | -50 to 1000; 129 distinct position units. |
| 0x08 | `power` | `float` | Point-light power. | 0 to 1000; 166 distinct multiplier. |
| 0x0C | `rangeRatio` | `float` | Initial range multiplier minus one: -1 gives zero range, 0 keeps the supplied range. | 2 values: -1; 0 multiplier. |
| 0x10 | `powerRatio` | `float` | Initial power multiplier minus one: -1 gives zero power, -0.4 gives 60%, 0 keeps the supplied power. | 3 values: -1; -0.4; 0 multiplier. |

### SoundPathOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 217 records; size in bytes: 16. |
| 0x04 | `pathName` | `uint8_t[4]` | Four-byte name of a [sound path](Chunk_4A.md); for example, `aoka` or `win_`. | Exactly 4 raw bytes, no terminator; byte values 32 to 122; `61 6f 6b 61` to `77 69 6e 5f`; 101 distinct. |
| 0x08 | `cachedPath` | `uint32_t` | Resolved path resource. | 0 (217). |
| 0x0C | `stored0C` | `uint8_t[4]` | PS2 source names this InitPathSoundTag::padding: padding word after the sound-path resource. | 0. |

### AttachOffsetsOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 205 records; size in bytes: 28. |
| 0x04 | `casterOffset` | `float[3]` | Offset from first actor. | [0]: 9 values: -1.2; -0.6; -0.5; -0.1; 0; 1.93715e-07; 0.2; 0.3; 1.4 position units. [1]: 27 values: -6.9; -5.9; -4; -3.6; -3.3; -2.8; -1.8; -1.2; -1.1; -1; -0.9; -0.8; -0.599999; -0.5; -0.4; -0.1; 0; 0.1; 0.3; 0.9; 1 (nearby binary32 values share a rounded label) position units. [2]: 0 position units. |
| 0x10 | `targetOffset` | `float[3]` | Offset from second actor. | [0]: 5 values: -1; -0.05; 0; 1 (nearby binary32 values share a rounded label) position units. [1]: 33 values: -6; -3.47; -2.9; -2.83; -2.82; -2.6; -2.5; -2.4; -2.2; -2; -1.4; -1.3; -1.2; -1; -0.1; -1.49012e-08; 0; 0.3; 1.5 (nearby binary32 values share a rounded label) position units. [2]: 0 position units. |

### AttachKeyOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 6,273 records; size in bytes: 24. |
| 0x04 | `cachedCurve` | `uint32_t` | Resolved curve reference. | 0 (6,273). |
| 0x08 | `curveName` | `uint8_t[4]` | Four-byte name of a [keyframe curve](Chunk_19.md). | Exactly 4 raw bytes, no terminator; byte values 48 to 122; `62 75 72 65` to `7a 33 76 62`; 83 distinct. |
| 0x0C | `status` | `uint32_t` | Curve selection, time source and repeat count. | Packed evaluator, time-source and repeat fields; see Curve status bits below. |
| 0x10 | `initialFactor` | `float` | Multiplier selected by actor flags: 1 leaves scale unchanged. A value of 0 uses 1 when bit 0 is set, or 0.5 when bit 0 is clear and neither tested actor is controlled. | 38 values: 0; 0.0999981; 0.0999993; 0.0999997; 0.0999998; 0.0999999; 0.1; 0.11; 0.2; 0.3; 0.4; 0.5; 0.6; 0.7; 0.8; 0.9; 1; 1.1 (nearby binary32 values share a rounded label). |
| 0x14 | `flags` | `uint8_t` | Attachment factor mode flags. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |
| 0x15 | `stored15` | `uint8_t[3]` | PS2 source names this IdleRangeAlphaClip2Tag::status: remaining bytes of its status storage. | 0. |

Curve status:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 23 |
| 1 | `0x2` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 0 |
| 2 | `0x4` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 0 |
| 3 | `0x8` | Evaluator selector bit; low nibble 0 is linear, nonzero is eased. | 0 |
| 4 | `0x10` | Time of day for model blend-weight curves; clear uses lifetime progress. Other opcodes choose their own time source. | 0 |
| 5 | `0x20` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 6 | `0x40` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 7 | `0x80` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 8 | `0x100` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 9 | `0x200` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 10 | `0x400` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 11 | `0x800` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 12 | `0x1000` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 13 | `0x2000` | Cycle-count bit; bits 5..13 give cycles: 0 samples full progress, 1..511 wrap cycles * progress modulo 1. | 0 |
| 14..31 | `0xFFFFC000` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

The client accepts these evaluator-nibble values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Linear. | 6,250 |
| 1 | Quadratic ease in/out. | 23 |
| 2 | Quadratic ease in/out. | 0 |
| 3 | Quadratic ease in/out. | 0 |
| 4 | Quadratic ease in/out. | 0 |
| 5 | Quadratic ease in/out. | 0 |
| 6 | Quadratic ease in/out. | 0 |
| 7 | Quadratic ease in/out. | 0 |
| 8 | Quadratic ease in/out. | 0 |
| 9 | Quadratic ease in/out. | 0 |
| 10 | Quadratic ease in/out. | 0 |
| 11 | Quadratic ease in/out. | 0 |
| 12 | Quadratic ease in/out. | 0 |
| 13 | Quadratic ease in/out. | 0 |
| 14 | Quadratic ease in/out. | 0 |
| 15 | Quadratic ease in/out. | 0 |
Repeat count: 0.

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Apply factor when a selected actor is player-controlled; clear applies factor when neither is. | 1,283 |
| 1 | `0x2` | Skip first actor test. | 2,744 |
| 2 | `0x4` | Skip second actor test. | 209 |
| 3..7 | `0xF8` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For example, `flags = 7` contains `0x1 + 0x2 + 0x4`: select the player-controlled rule but skip both actor tests.

For example, `status = 0` contains no masks; it selects linear sampling and one cycle.

### LightIdOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 74 records; size in bytes: 12. |
| 0x04 | `pointLightId` | `uint32_t` | PS2 source names this InitSpecifyPointLightTag::res_id: point-light resource ID slot; PC copies it to the element and can inherit it. | 29 values: 3158636; 808479846; 825256299; 825257062; 825257072; 825259116; 825260666; 829451376; 829712236; 842033515; 842034288; 858810731; 858811504; 858861932; 858877026; 858877028; 858877029; 863267952; 875573612; 875588720; 875651442; 892365936; 896300645; 909143152; 925905260; 925920368; 959476844; 1667198064; 1886216556. |
| 0x08 | `stored08` | `uint8_t[4]` | Going by the values, reserved or alignment bytes after the defined operands; every present span in the supplied corpus is zero. Preserve them. | 0. |

### HandleOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 7 records; size in bytes: 8. |
| 0x04 | `resourceCell` | `uint32_t` | Runtime resource handle cell supplied to init opcode 0x89; 0 clears the selected work handle. A nonzero handle also supplies the following spline operation. | 0 (5); 33137408 (1); 34573328 (1). |

### OscillationOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 2,658 records; size in bytes: 16. |
| 0x04 | `angularRate` | `float` | Sine angular rate. | -2.26886 to 10.4717; 297 distinct radians/second. |
| 0x08 | `phase` | `float` | Sine phase. | -2.14669 to 5.23583; 264 distinct radians. |
| 0x0C | `stored0C` | `uint8_t[4]` | PS2 source names this IdleTurbulenceXTag::data: third float of the turbulence data array; individual authoring meaning remains unproved. | 0 to 250; 65 distinct. |

### AlphaDistanceOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 94,337 records; size in bytes: 16. |
| 0x04 | `nearDistance` | `float` | Distance where fading begins. | -30 to 2300; 187 distinct position units. |
| 0x08 | `farDistance` | `float` | Distance where visibility reaches zero. | -120 to 2600; 239 distinct position units. |
| 0x0C | `flags` | `uint8_t` | Bit 0 expires the element when clipped. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |
| 0x0D | `stored0D` | `uint8_t[3]` | PS2 source names this IdleRangeAlphaClipTag::status: remaining bytes of its status storage. | 2 values: 0; 128. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Set remaining lifetime to 1 when clipped. | 103 |
| 1..7 | `0xFE` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For example, `flags = 1` contains `0x1`: expire a clipped element.

### TextureAnimationOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 62 records; size in bytes: 120. |
| 0x04 | `cycle` | `int16_t` | PS2 source names this IdleTextureAnimateTag::cycle: texture-animation cycle slot. | 1. |
| 0x06 | `number` | `int16_t` | PS2 source names this IdleTextureAnimateTag::tex_num: texture-animation number slot. | 0. |
| 0x08 | `textureName` | `uint8_t[4]` | Four-byte type-0x0A texture name. | Exactly 4 raw bytes, no terminator; byte values 32 to 119; `30 6b 77 20` (62). |
| 0x0C | `cachedTexture` | `uint32_t` | Texture reference filled during setup. | 0 (62). |
| 0x10 | `stored10` | `uint8_t[104]` | PS2 source names this IdleTextureAnimateTag::res_list: texture-resource list storage; this is not identified as padding in PS2 debug types. | 0. |

### AlphaDistance4Operation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 3,581 record; size in bytes: 24. |
| 0x04 | `nearEnd` | `float` | End of near invisible region. | -600 to 1000; 78 distinct position units. |
| 0x08 | `nearStart` | `float` | Start of fully visible region. | -600 to 1200; 72 distinct position units. |
| 0x0C | `farStart` | `float` | End of fully visible region. | 0 to 5500; 81 distinct position units. |
| 0x10 | `farEnd` | `float` | Start of far invisible region. | 0 to 6000; 82 distinct position units. |
| 0x14 | `flags` | `uint8_t` | Bit 0 expires the element when clipped. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |
| 0x15 | `stored15` | `uint8_t[3]` | PS2 source names this InitCorrectKeyVibratePadTag::stat: remaining bytes of its PlayerBonusStatus storage. | 0. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Set remaining lifetime to 1 when clipped. | 0 |
| 1..7 | `0xFE` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For example, `flags = 0` contains no masks: clipping does not set remaining lifetime to 1.

### WeekColorOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 1,113 records; size in bytes: 40. |
| 0x04 | `storedHeader` | `uint32_t` | Header-tail word before the color table. PS2 names it padding; an index of -1 reads it as RGBA at runtime. | always 0 |
| 0x08 | `colors` | `uint8_t[32]` | RGBA table indexed by the game weekday (0..7); each entry replaces the element color. See weekday indexes below. | 25 values: 18; 20; 28; 30; 38; 40; 48; 50; 58; 60; 68; 70; 78; 88; 90; 98; 100; 108; 118; 128; 138; 148; 178; 188; 208 channel levels. |

Weekday indexes, in table order:

| Value | Meaning | Records |
|---|---|---|
| 0 | Firesday | 1,113 |
| 1 | Earthsday | 1,113 |
| 2 | Watersday | 1,113 |
| 3 | Windsday | 1,113 |
| 4 | Iceday | 1,113 |
| 5 | Lightningday | 1,113 |
| 6 | Lightsday | 1,113 |
| 7 | Darksday | 1,113 |

The names follow the [indexed weekday and moon strings](XiString.md), tables 16 and 17. Each record contains every table entry; Records counts entries at that index, not days observed in play.

### MoonColorOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 1,094 records; size in bytes: 56. |
| 0x04 | `storedHeader` | `uint32_t` | Header-tail word before the color table. PS2 names it padding; an index of -1 reads it as RGBA at runtime. | always 0 |
| 0x08 | `colors` | `uint8_t[48]` | RGBA multiplier table indexed by the 12-step moon cycle (0..11); divide each byte by 128, so 0 removes a channel and 128 keeps it. See moon indexes below. | 8 values: 0; 20; 30; 40; 60; 80; 108; 128 1/128. |

Moon indexes, in table order; each step lasts seven game days:

| Value | Meaning | Records |
|---|---|---|
| 0 | New moon | 1,094 |
| 1 | Waxing crescent, first step | 1,094 |
| 2 | Waxing crescent, second step | 1,094 |
| 3 | First quarter | 1,094 |
| 4 | Waxing gibbous, first step | 1,094 |
| 5 | Waxing gibbous, second step | 1,094 |
| 6 | Full moon | 1,094 |
| 7 | Waning gibbous, first step | 1,094 |
| 8 | Waning gibbous, second step | 1,094 |
| 9 | Last quarter | 1,094 |
| 10 | Waning crescent, first step | 1,094 |
| 11 | Waning crescent, second step | 1,094 |

The names follow the [indexed weekday and moon strings](XiString.md), tables 16 and 17. Each record contains every table entry; Records counts entries at that index, not days observed in play.

### LinkOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 0 records; size in bytes: No records in the files. |
| 0x04 | `generatorCell` | `uint32_t` | Runtime generator handle-cell pointer. | No records in the files. |

### OcclusionOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 3,999 records; size in bytes: 12. |
| 0x04 | `size` | `float` | Equal x, y, z projected-box scale. | 0 to 160; 137 distinct position units. |
| 0x08 | `alphaRate` | `float` | Zero selects a binary test; otherwise multiplies probe coverage. | 8 values: 0; 0.6; 0.8; 1 (nearby binary32 values share a rounded label). |

### DepthRollOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 380 records; size in bytes: 16. |
| 0x04 | `roll` | `float` | Rotation added per depth unit. | 15 values: 0.00226886; 0.00418867; 0.0174528; 0.0523583; 0.05755; 0.0750028; 0.0872639; 0.0924556; 0.174528; 0.523583 (nearby binary32 values share a rounded label) radians per depth unit. |
| 0x08 | `offset` | `float` | Fixed rotation offset. | 4 values: -0.0523583; 0; 0.157075; 0.174528 radians. |
| 0x0C | `stored0C` | `uint8_t[4]` | PS2 source names this InitBallRangeTag::padding: padding float after radius spread and minimum. | 0. |

### DepthScaleOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 1,664 records; size in bytes: 24. |
| 0x04 | `xyzBase` | `float[3]` | Base scale components. | [0]: 60 values: 0.023; 0.05; 0.08; 0.1; 0.14; 0.15; 0.2; 0.3; 0.4; 0.5; 0.6; 0.7; 0.8; 0.9; 1; 1.2; 1.3; 1.4; 1.5; 1.6; 1.7; 1.8; 1.9; 2; 2.1; 2.3; 2.6; 2.9; 3; 3.4; 3.6; 4; 5; 6; 8; 9; 10; 15; 18; 66 (nearby binary32 values share a rounded label) multipliers. [1]: 61 values: 0.025; 0.05; 0.08; 0.1; 0.13; 0.15; 0.2; 0.3; 0.4; 0.5; 0.6; 0.7; 0.8; 0.9; 1; 1.2; 1.3; 1.4; 1.5; 1.6; 1.7; 1.8; 1.9; 2; 2.1; 2.3; 2.6; 2.9; 3; 3.4; 3.6; 4; 5; 6; 8; 9; 10; 15; 18 (nearby binary32 values share a rounded label) multipliers. [2]: 44 values: 0.02; 0.05; 0.08; 0.1; 0.15; 0.2; 0.3; 0.4; 0.5; 0.6; 0.7; 0.9; 1; 1.2; 1.3; 1.4; 1.5; 1.8; 1.9; 2; 2.1; 2.3; 2.9; 3; 3.3; 3.6; 4; 5; 6; 9; 15 (nearby binary32 values share a rounded label) multipliers. |
| 0x10 | `nearDistance` | `float` | Depth threshold. | 13 values: 0; 0.2; 0.299999; 1; 1.5; 2; 3; 5; 8; 10; 20; 20.1 (nearby binary32 values share a rounded label) depth units. |
| 0x14 | `rate` | `float` | Scale added per depth unit. | 0.0004 to 0.53; 83 distinct scale multipliers per depth unit. |

### RumbleOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 6,273 records; size in bytes: 2 values: 12; 16. |
| 0x04 | `nearRange` | `float` | Start of camera-distance fade. | 43 values: -4; 0; 0.4; 1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12; 13; 14; 15; 16; 17; 18; 20; 21; 22; 30; 31; 35; 38; 40; 41; 42; 50; 60; 80; 90; 100; 101; 120; 200; 300; 400; 998 (nearby binary32 values share a rounded label) position units. |
| 0x08 | `farRange` | `float` | End of camera-distance fade. | 41 values: 1; 6; 8; 9; 10; 11; 12; 13; 14; 15; 16; 17; 18; 19; 20; 21; 22; 24; 25; 26; 30; 31; 35; 39; 40; 45; 50; 55; 60; 65; 70; 80; 100; 120; 150; 200; 300; 500; 600; 1000; 1010 position units. |
| 0x0C | `shakeRatio` | `float` | Camera-shake multiplier; 0 disables shake. Present only when size is 4 words. | 0 to 0.015; 204 distinct. |

### FlashOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 2,308 records; size in bytes: 28. |
| 0x04 | `nearRange` | `float` | Near camera distance. | 0 to 1000; 82 distinct position units. |
| 0x08 | `farRange` | `float` | Far camera distance. | 6 to 1000; 81 distinct position units. |
| 0x0C | `centerNear` | `float` | Near projected center threshold. | 10 values: 0; 100; 921; 3140; 4000; 4090.93; 4096; 4141; 4235; 4540.9 squared projected distance. |
| 0x10 | `centerFar` | `float` | Far projected center threshold. | 10 values: 4910; 14791.5; 23753.8; 54260; 54710; 65017; 65536; 65610; 65710; 355536 squared projected distance. |
| 0x14 | `penaltyRate` | `float` | Screen-wash multiplier selected by actor flags. A value of 0 uses 1 when bit 0 is set, or 0.5 when bit 0 is clear and neither tested actor is controlled. | 6 values: 0; 0.1; 0.3; 0.5; 1 (nearby binary32 values share a rounded label). |
| 0x18 | `flags` | `uint8_t` | Player-bonus status. | Bit flags: each number is the sum of the masks of the bits that are on. See Flags bits below. |
| 0x19 | `stored19` | `uint8_t[3]` | PS2 source names this IdleScreenFlashTag::stat: remaining bytes of its PlayerBonusStatus storage. | 0. |

Flags:

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x1` | Apply penalty to player-controlled actors; clear applies it to other actors. | 496 |
| 1 | `0x2` | Skip first actor test. | 3 |
| 2 | `0x4` | Skip second actor test. | 1 |
| 3..7 | `0xF8` | Function of this bit range remains unresolved; preserve the stored bits. Neither observed values nor a handler-local mask proves a whole-client nonread. | 0 |

For `FlashOperation`, let `d = max(-viewZ, 1)`, `px = focalLength*viewX/d`, and `py = -focalLength*viewY/d`. The center test uses `px*px + py*py`, in squared focal-length units.

For example, `flags = 4` contains `0x4`: skip the second actor test; the player-controlled penalty bit is clear.

### SchedulerLinkOperation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `OperationHeader` | Opcode, length and work slot. | 8 records; size in bytes: 28. |
| 0x04 | `schedulerOrGenerator` | `uint32_t` | Runtime scheduler cell, or serialized four-byte generator name. | 3 values: 808464487; 808481378; 825258594. |
| 0x08 | `generatorOrScheduler` | `uint32_t` | Runtime generator cell, or serialized four-byte scheduler name. | 0. |
| 0x0C | `linkedSample` | `float` | Curve sample written by idle opcode 0x6A. | 6 values: 0.4; 0.8; 1.66299; 2.7; 3; 4.14058. |
| 0x10 | `stored10` | `uint8_t[12]` | Opaque trailing serialized bytes after linkedSample; intended meaning unresolved. Preserve them. | 8 values: 0; 61; 62; 76; 149; 153; 204; 205. |

### Opcodes

The same number has different meanings in different lists. Run generate once per generator update, init once per new element, idle per element update, and die on element expiry.
Frame delta measures elapsed 60 fps frames. Multiply a per-frame rate by this delta; dividing by 60 converts it to seconds.

### Generator update (generate)

| Opcode | Argument form | Meaning and units | Records |
|---|---|---|---|
| `0x00` | `NoneOperation` | End list | 332,722 |
| `0x01` | `NoneOperation` | No effect | 0 |
| `0x02` | `NoneOperation` | No effect | 0 |
| `0x03` | `NoneOperation` | No effect | 0 |
| `0x04` | `GenerateKeyOperation` | Set emission rate from lifetime-progress curve; skip at progress 0. A missing or nonpositive curve sets the timer to 32,767 frames. Rate is emissions/second; interval is trunc(60/rate), capped at 32767 frames; repeat field is trunc(rate/60). | 1,004 |
| `0x05` | `GenerateKeyOperation` | Write curve value into init opcode 0x08 scalar at +0x04 Curve output uses the destination field unit. | 27 |
| `0x06` | `GenerateKeyOperation` | Write ball random range into init opcode 0x1F +0x04 Curve output uses the destination field unit. | 53 |
| `0x07` | `GenerateKeyOperation` | Write ball minimum range into init opcode 0x1F +0x08 Curve output uses the destination field unit. | 502 |
| `0x08` | `GenerateKeyOperation` | Write ball rotation Z into init opcode 0x1F +0x18 Curve values are half-turns, converted to radians. | 21 |
| `0x09` | `GenerateKeyOperation` | Write ball rotation Y into init opcode 0x1F +0x1C Curve values are half-turns, converted to radians. | 77 |
| `0x0A` | `DistanceOperation` | Cull outside camera-distance interval; optional generator deactivation on cull | 78,285 |
| `0x0B` | `GenerateKeyOperation` | Write initial position X into init opcode 0x01 +0x14 Curve output uses the destination field unit. | 172 |
| `0x0C` | `GenerateKeyOperation` | Write initial position Y into init opcode 0x01 +0x18 Curve output uses the destination field unit. | 191 |
| `0x0D` | `GenerateKeyOperation` | Write initial position Z into init opcode 0x01 +0x1C Curve output uses the destination field unit. | 56 |
| `0x0E` | `GenerateKeyOperation` | Postmultiply model rotation X while preserving translation Curve values are half-turns, converted to radians. | 2 |
| `0x0F` | `GenerateKeyOperation` | Postmultiply model rotation Y while preserving translation Curve values are half-turns, converted to radians. | 3,741 |
| `0x10` | `GenerateKeyOperation` | Postmultiply model rotation Z while preserving translation Curve values are half-turns, converted to radians. | 5 |
| `0x11` | `TrackingOperation` | Enable tracking and blend attachment placement matrix into model matrix | 189,811 |
| `0x12` | `GenerateKeyOperation` | Write init opcode 0x02 vector X into +0x04 Curve output uses the destination field unit. | 19 |
| `0x13` | `GenerateKeyOperation` | Write init opcode 0x02 vector Y into +0x08 Curve output uses the destination field unit. | 1 |
| `0x14` | `GenerateKeyOperation` | Write init opcode 0x02 vector Z into +0x0C Curve output uses the destination field unit. | 158 |
| `0x15` | `BoundsOperation` | Cull when projected bounding volume is not visible | 21,974 |
| `0x16` | `NoneOperation` | No effect | 0 |
| `0x17` | `GenerateKeyOperation` | Set emission rate from time-of-day curve Rate is emissions/second; interval is trunc(60/rate), capped at 32767 frames; repeat field is trunc(rate/60). | 439 |
| `0x5D` | `NoneOperation` | No effect | 4,486 |
| `0x18..0x5C` | `NoneOperation` | No effect. | 0 |
Codes 94..255 have no effect in this list; none occur in the files.

### Element creation (init)

| Opcode | Argument form | Meaning and units | Records |
|---|---|---|---|
| `0x00` | `NoneOperation` | Ends the list. | 332,722 |
| `0x01` | `LifeOperation` | Creates the element and initializes its lifetime, position, flags and work area. | 332,722 |
| `0x02` | `VectorOperation` | Copies xyz into the selected work vector. init 0x02: position units/frame; 0x0B: radians/frame; 0x12: scale/frame. | 97,421 |
| `0x03` | `VectorOperation` | Adds independent centered random xyz amounts to the selected work vector. init 0x03: position units/frame; 0x0C: radians/frame; 0x13: scale/frame. | 26,432 |
| `0x04` | `NoneOperation` | No effect. No operands. | 0 |
| `0x05` | `NoneOperation` | No effect. No operands. | 0 |
| `0x06` | `SphereOperation` | Adds a random spherical position offset; skipped for VU elements. | 12,454 |
| `0x07` | `SphereScaleOperation` | Adds a scaled and rotated random spherical position offset. | 20,702 |
| `0x08` | `ScalarOperation` | Adds outward velocity from the spawn origin; skipped for VU elements. position units/frame. | 65,843 |
| `0x09` | `VectorOperation` | Sets rotation. radians. | 301,587 |
| `0x0A` | `VectorOperation` | Adds centered random rotation and wraps each angle. radians. | 86,743 |
| `0x0B` | `VectorOperation` | Copies xyz into the selected work vector. init 0x02: position units/frame; 0x0B: radians/frame; 0x12: scale/frame. | 81,273 |
| `0x0C` | `VectorOperation` | Adds independent centered random xyz amounts to the selected work vector. init 0x03: position units/frame; 0x0C: radians/frame; 0x13: scale/frame. | 34,510 |
| `0x0D` | `NoneOperation` | No effect. No operands. | 0 |
| `0x0E` | `NoneOperation` | No effect. No operands. | 0 |
| `0x0F` | `VectorOperation` | Sets scale. multipliers. | 301,590 |
| `0x10` | `VectorOperation` | Adds separate uniform random scale increments. multipliers. | 8,569 |
| `0x11` | `ScalarOperation` | Adds one uniform random increment to all three scales. multiplier. | 49,779 |
| `0x12` | `VectorOperation` | Copies xyz into the selected work vector. init 0x02: position units/frame; 0x0B: radians/frame; 0x12: scale/frame. | 136,126 |
| `0x13` | `VectorOperation` | Adds independent centered random xyz amounts to the selected work vector. init 0x03: position units/frame; 0x0C: radians/frame; 0x13: scale/frame. | 18,171 |
| `0x14` | `NoneOperation` | No effect. No operands. | 0 |
| `0x15` | `NoneOperation` | No effect. No operands. | 0 |
| `0x16` | `ColorOperation` | Sets RGBA color. | 317,615 |
| `0x17` | `RandomRgbOperation` | Adds separate random RGB increments. | 28,525 |
| `0x18` | `RandomColorOperation` | Adds one random increment to all RGB channels. | 7,485 |
| `0x19` | `RatesOperation` | Initializes color rates in the work slot. | 69,315 |
| `0x1A` | `RandomRatesOperation` | Adds separate centered random RGB rate increments. | 3,835 |
| `0x1B` | `NoneOperation` | No effect. No operands. | 0 |
| `0x1C` | `NoneOperation` | No effect. No operands. | 0 |
| `0x1D` | `NoneOperation` | Sets animation countdown to remaining lifetime divided by resource frame count. | 56,342 |
| `0x1E` | `SelectorOperation` | Sets the blend selector. | 115,110 |
| `0x1F` | `DirectionOperation` | Adds a directional spherical offset with optional evenly divided azimuth. | 66,521 |
| `0x20` | `NoneOperation` | No effect. No operands. | 0 |
| `0x21` | `KeyOperation` | Initializes a curve key from current position x. | 1,967 |
| `0x22` | `KeyOperation` | Initializes a curve key from current position y. | 4,641 |
| `0x23` | `KeyOperation` | Initializes a curve key from current position z. | 1,181 |
| `0x24` | `KeyOperation` | Initializes a curve key from current rotation x. | 836 |
| `0x25` | `KeyOperation` | Initializes a curve key from current rotation y. | 1,347 |
| `0x26` | `KeyOperation` | Initializes a curve key from current rotation z. | 1,030 |
| `0x27` | `KeyOperation` | Initializes a curve key from current scale x. | 59,310 |
| `0x28` | `KeyOperation` | Initializes a curve key from current scale y. | 61,480 |
| `0x29` | `KeyOperation` | Initializes a curve key from current scale z. | 8,541 |
| `0x2A` | `KeyOperation` | Initializes a curve key from current red. | 12,042 |
| `0x2B` | `KeyOperation` | Initializes a curve key from current green. | 15,788 |
| `0x2C` | `KeyOperation` | Initializes a curve key from current blue. | 9,970 |
| `0x2D` | `KeyOperation` | Initializes a curve key from current alpha. | 234,727 |
| `0x2E` | `KeyOperation` | Initializes a curve key from current texture U scroll. | 6,695 |
| `0x2F` | `KeyOperation` | Initializes a curve key from current texture V scroll. | 9,144 |
| `0x30` | `ScalarOperation` | Sets depth bias. depth units. | 125,574 |
| `0x31` | `ScalarOperation` | Sets all work-vector components to one centered random value. position units/frame. | 1,000 |
| `0x32` | `FloatAt8Operation` | Sets the distortion parameter from the float at +8; position units for drawing offsets. | 5,676 |
| `0x33` | `KeyOperation` | Initializes a curve key with initial value zero. | 1,457 |
| `0x34` | `KeyOperation` | Initializes a curve key with initial value zero. | 1,445 |
| `0x35` | `KeyOperation` | Initializes a curve key with initial value zero. | 578 |
| `0x36` | `KeyOperation` | Initializes a curve key with initial value zero. | 236 |
| `0x37` | `KeyOperation` | Initializes a curve key with initial value zero. | 94 |
| `0x38` | `KeyOperation` | Initializes the model unit-value curve key. | 0 |
| `0x39` | `KeyOperation` | Initializes distortion-amount curve key. | 80 |
| `0x3A` | `RingOperation` | Sets ring radii, colors and subdivisions. | 1,293 |
| `0x3B` | `VectorOperation` | Adds spawn index times xyz to rotation and wraps angles. radians per emission. | 60,461 |
| `0x3C` | `ResourceOperation` | Runs the named generator with this element as parent. | 19,863 |
| `0x3D` | `NoneOperation` | Saves spawn azimuth in the turbulence work slot. | 2,008 |
| `0x3E` | `FloatPairOperation` | Sets turbulence x width plus centered random spread. position units. | 959 |
| `0x3F` | `FloatPairOperation` | Sets turbulence y width plus centered random spread. position units. | 252 |
| `0x40` | `FloatPairOperation` | Sets turbulence z width plus centered random spread. position units. | 1,447 |
| `0x41` | `ScalarOperation` | Adds centered random outward velocity to the work vector. position units/frame. | 37,941 |
| `0x42` | `NoneOperation` | Snaps element position to terrain. | 3,549 |
| `0x43` | `SelectorOperation` | Sets blend mode through the element setter. | 1,439 |
| `0x44` | `ResourceOperation` | Starts a child generator clone and links its handle to the work slot; 0x44 omits rotation copying. | 9,780 |
| `0x45` | `NoneOperation` | Inherits parent attachment references, matrix, scales and position. | 39,760 |
| `0x46` | `ScalarOperation` | Copies parent velocity to work xyz and multiplies it. multiplier. | 498 |
| `0x47` | `NoneOperation` | Copies parent rotation. | 2,579 |
| `0x48` | `NoneOperation` | Copies parent color. | 1,973 |
| `0x49` | `NoneOperation` | Copies parent scale. | 780 |
| `0x4A` | `NoneOperation` | Copies parent texture scroll. | 966 |
| `0x4B` | `FlareOperation` | Sets lens-flare size, screen-coloring rate and color. | 1,086 |
| `0x4C` | `FloatPairOperation` | Sets sound far distance at +4 and near distance at +8. position units. | 15,107 |
| `0x4D` | `NoneOperation` | No effect. No operands. | 0 |
| `0x4E` | `SplinePositionOperation` | Adds a random spline point to position; sets sample mode for VU tracks. | 83 |
| `0x4F` | `SplinePositionOperation` | Adds a emission-index spline point to position; sets sample mode for VU tracks. | 563 |
| `0x50` | `KeyOperation` | Initializes curve key and saves x velocity from idle opcode 2. | 11 |
| `0x51` | `KeyOperation` | Initializes curve key and saves y velocity from idle opcode 2. | 23 |
| `0x52` | `KeyOperation` | Initializes curve key and saves z velocity from idle opcode 2. | 0 |
| `0x53` | `ResourceOperation` | Starts a child generator clone and links its handle to the work slot; 0x44 omits rotation copying. | 1,814 |
| `0x54` | `SplineKeyOperation` | Initializes a curve-controlled spline and retains its sample data. | 669 |
| `0x55` | `SpecularOperation` | Sets specular texture, light direction, distance, color and flags. | 4,126 |
| `0x56` | `ScalarOperation` | Builds random VU particle samples from sphere, spline, velocity and acceleration operations. operand stored but not used by this path. | 13,523 |
| `0x57` | `LineOperation` | Sets VU line length and its two colors. | 1 |
| `0x58` | `LightOperation` | Sets point-light range, power and initial ratios. | 16,097 |
| `0x59` | `KeyOperation` | Initializes curve key from current third ring radius. | 942 |
| `0x5A` | `KeyOperation` | Initializes curve key from current fourth ring radius. | 1,477 |
| `0x5B` | `KeyOperation` | Initializes curve key from current first ring color scalar. | 454 |
| `0x5C` | `KeyOperation` | Initializes curve key from current third ring red. | 15 |
| `0x5D` | `KeyOperation` | Initializes curve key from current third ring green. | 28 |
| `0x5E` | `KeyOperation` | Initializes curve key from current third ring blue. | 18 |
| `0x5F` | `KeyOperation` | Initializes curve key from current third ring alpha. | 424 |
| `0x60` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 3,831 |
| `0x61` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 3,564 |
| `0x62` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 3,668 |
| `0x63` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 17,304 |
| `0x64` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 118 |
| `0x65` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 45 |
| `0x66` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 25 |
| `0x67` | `ScalarOperation` | Moves position by velocity times remaining lifetime, then reverses velocity. operand stored but not used by this path. | 1,115 |
| `0x68` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 1,688 |
| `0x69` | `KeyOperation` | Links curve output to idle exponential-scale base. | 10 |
| `0x6A` | `ResourceOperation` | Starts a child generator clone and links its handle to the work slot; 0x44 omits rotation copying. | 221 |
| `0x6B` | `SoundPathOperation` | Places sound at the nearest edge of the named path relative to the camera. | 217 |
| `0x6C` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 1,610 |
| `0x6D` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 10 |
| `0x6E` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 10 |
| `0x6F` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 10 |
| `0x70` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 10 |
| `0x71` | `NoneOperation` | No effect. No operands. | 0 |
| `0x72` | `FloatPairOperation` | Sets depth bias at +4, scaled by the attached actor depth span using weight at +8. depth units; weight is a multiplier, 0 uses 1. | 58,962 |
| `0x73` | `NoneOperation` | No effect. No operands. | 0 |
| `0x74` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 775 |
| `0x75` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 1,062 |
| `0x76` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 568 |
| `0x77` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 545 |
| `0x78` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 1,297 |
| `0x79` | `NoneOperation` | Adds parent rotation. | 135 |
| `0x7A` | `NoneOperation` | Adds parent scale. | 2 |
| `0x7B` | `AttachOffsetsOperation` | Supplies first-actor and second-actor placement offsets. | 205 |
| `0x7C` | `KeyOperation` | Initializes curve key from current point-light power. | 708 |
| `0x7D` | `KeyOperation` | Initializes curve key from current point-light range. | 60 |
| `0x7E` | `NoneOperation` | Copies parent point-light power. | 8 |
| `0x7F` | `NoneOperation` | Copies parent point-light range. | 3 |
| `0x80` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 6 |
| `0x81` | `KeyOperation` | Initializes curve handle and status in the work slot; the idle operation selects its output. | 0 |
| `0x82` | `AttachKeyOperation` | Initializes curve key from attachment effect factor. | 6,273 |
| `0x83` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 4 |
| `0x84` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 0 |
| `0x85` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 0 |
| `0x86` | `NoneOperation` | Inherits parent attachment attributes, translation and scale; adds parent position. | 6 |
| `0x87` | `NoneOperation` | Saves position and clears prior motion delta for target-facing rotation. | 173 |
| `0x88` | `LightIdOperation` | Sets point-light identifier. | 74 |
| `0x89` | `HandleOperation` | Copies runtime handle to work and to the following spline operation. | 7 |
| `0x8A` | `NoneOperation` | Keeps sound alive independently of the owner. | 45 |
| `0x8B` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 34 |
| `0x8C` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 34 |
| `0x8D` | `KeyOperation` | Initializes curve handle and status; the idle operation selects its output. | 305 |
| `0x8E` | `NoneOperation` | Uses first attached actor transform and footstep-effect position. | 5 |
| `0x8F` | `NoneOperation` | Multiplies color by first actor area lighting. | 13,277 |
| `0x90` | `NoneOperation` | Multiplies color by zone lighting. | 1,459 |
| `0x91` | `ColorOperation` | Copies current element RGBA to work; the stored operand is not used. | 8,419 |
| `0x92` | `NoneOperation` | Sets sound attenuation plane mode 1. | 376 |
| `0x93` | `KeyOperation` | Links curve output to idle opcode 0x65 operand +0x0C. | 2 |
| `0x94` | `NoneOperation` | Copies parent spline reference into creation opcode 0x4E. | 11 |
| `0x95` | `KeyOperation` | Initializes position-x curve key. | 12 |
| `0x96` | `KeyOperation` | Initializes position-y curve key. | 403 |
| `0x97` | `KeyOperation` | Initializes position-z curve key. | 3 |
| `0x98` | `NoneOperation` | Inherits parent lifetime, turbulence x width and azimuth. | 6 |
| `0x99` | `NoneOperation` | Inherits parent lifetime, turbulence y width and azimuth. | 0 |
| `0x9A` | `NoneOperation` | Inherits parent lifetime, turbulence z width and azimuth. | 0 |
| `0x9B` | `NoneOperation` | Inherits actor attachments and transforms parent position into child space. | 361 |
| `0x9C` | `NoneOperation` | Copies parent point-light identifier. | 1 |
| `0x9D` | `NoneOperation` | Copies parent view depth and depth bias. | 69 |
| `0x9E` | `NoneOperation` | Sets sound attenuation plane mode 2. | 85 |
Codes 159..255 have no effect in this list; none occur in the files.

### Element update (idle)

| Opcode | Argument form | Meaning and units | Records |
|---|---|---|---|
| `0x00` | `NoneOperation` | End list | 332,722 |
| `0x01` | `VectorOperation` | Add immediate velocity times frame delta to position xyz float x @+0x04, y @+0x08, z @+0x0C; position units per frame-delta unit. | 0 |
| `0x02` | `NoneOperation` | Add work vector times frame delta to position xyz. Uses the selected work slot. | 97,415 |
| `0x03` | `VectorOperation` | Add immediate acceleration times frame delta to work vector xyz; skipped for VU elements float x @+0x04, y @+0x08, z @+0x0C; Header work bits 13..18 select byte offset 4*work; acceleration uses position units/frame squared. | 44,162 |
| `0x04` | `VectorOperation` | Add immediate angular velocity times frame delta to rotation xyz float x @+0x04, y @+0x08, z @+0x0C; radians per frame-delta unit. | 0 |
| `0x05` | `NoneOperation` | Add work angular velocity times frame delta to rotation xyz. Uses the selected work slot. | 81,273 |
| `0x06` | `VectorOperation` | Add immediate xyz times frame delta to work vector xyz; mark transform dirty float x @+0x04, y @+0x08, z @+0x0C; Header work bits 13..18 select byte offset 4*work; angular acceleration uses radians/frame squared. | 25,817 |
| `0x07` | `VectorOperation` | Add immediate scale velocity times frame delta to scale xyz float x @+0x04, y @+0x08, z @+0x0C; scale change per frame-delta unit. | 0 |
| `0x08` | `NoneOperation` | Add work scale velocity times frame delta to scale xyz. Uses the selected work slot. | 136,124 |
| `0x09` | `VectorOperation` | Add immediate xyz times frame delta to work vector xyz; mark transform dirty float x @+0x04, y @+0x08, z @+0x0C; Header work bits 13..18 select byte offset 4*work; scale acceleration uses scale/frame squared. | 67,088 |
| `0x0A` | `RatesOperation` | Apply immediate color channel rates int16 red @+4, green @+6, blue @+8, alpha @+0x0A; 1/256 color-channel step per frame-delta unit. | 0 |
| `0x0B` | `NoneOperation` | Apply work color channel rates. Uses the selected work slot. | 69,315 |
| `0x0C` | `RatesOperation` | Increase work color channel rates using elapsed seconds int16 red @+4, green @+6, blue @+8, alpha @+0x0A; signed rate change per second; Header work bits 13..18 select byte offset 4*work. | 2,386 |
| `0x0D` | `NoneOperation` | Advance animation frame using element countdown and countdown step. No immediate operands read. | 56,342 |
| `0x0E` | `NoneOperation` | Set script progress to 1 - remainingTime/lifetime; use zero for zero lifetime. No immediate operands read. | 266,014 |
| `0x0F` | `NoneOperation` | Set position x to initial value plus curve sample with first key forced to zero. Uses the selected work slot. | 1,967 |
| `0x10` | `NoneOperation` | Set position y to initial value plus curve sample with first key forced to zero. Uses the selected work slot. | 4,641 |
| `0x11` | `NoneOperation` | Set position z to initial value plus curve sample with first key forced to zero. Uses the selected work slot. | 1,181 |
| `0x12` | `NoneOperation` | Set rotation x from seeded curve; two curve units per turn; wrap to radians. Uses the selected work slot. | 836 |
| `0x13` | `NoneOperation` | Set rotation y from seeded curve; two curve units per turn; wrap to radians. Uses the selected work slot. | 1,347 |
| `0x14` | `NoneOperation` | Set rotation z from seeded curve; two curve units per turn; wrap to radians. Uses the selected work slot. | 1,030 |
| `0x15` | `NoneOperation` | Set scale x from seeded curve. Uses the selected work slot. | 59,310 |
| `0x16` | `NoneOperation` | Set scale y from seeded curve. Uses the selected work slot. | 61,480 |
| `0x17` | `NoneOperation` | Set scale z from seeded curve. Uses the selected work slot. | 8,541 |
| `0x18` | `NoneOperation` | Set red from seeded curve times 255; lower clamp zero; narrow to byte. Uses the selected work slot. | 12,042 |
| `0x19` | `NoneOperation` | Set green from seeded curve times 255; lower clamp zero; narrow to byte. Uses the selected work slot. | 15,788 |
| `0x1A` | `NoneOperation` | Set blue from seeded curve times 255; lower clamp zero; narrow to byte. Uses the selected work slot. | 9,970 |
| `0x1B` | `NoneOperation` | Set alpha from seeded curve times 255; lower clamp zero; narrow to byte. Uses the selected work slot. | 234,727 |
| `0x1C` | `NoneOperation` | Set texture U from seeded curve modulo 2. Uses the selected work slot. | 6,695 |
| `0x1D` | `NoneOperation` | Set texture V from seeded curve modulo 2. Uses the selected work slot. | 9,144 |
| `0x1E` | `NoneOperation` | Set kind-15 model blend weight 0 from seeded curve; status chooses lifetime/time-of-day and repeat count. Uses the selected work slot. | 1,457 |
| `0x1F` | `NoneOperation` | Set kind-15 model blend weight 1 from seeded curve; status chooses lifetime/time-of-day and repeat count. Uses the selected work slot. | 1,445 |
| `0x20` | `NoneOperation` | Set kind-15 model blend weight 2 from seeded curve; status chooses lifetime/time-of-day and repeat count. Uses the selected work slot. | 578 |
| `0x21` | `NoneOperation` | Set kind-15 model blend weight 3 from seeded curve; status chooses lifetime/time-of-day and repeat count. Uses the selected work slot. | 236 |
| `0x22` | `NoneOperation` | Set kind-15 model blend weight 4 from seeded curve; status chooses lifetime/time-of-day and repeat count. Uses the selected work slot. | 94 |
| `0x23` | `NoneOperation` | No effect in idle evaluator | 0 |
| `0x24` | `NoneOperation` | Sets the distortion parameter from a seeded curve. Uses the selected work slot; position units for drawing offsets. | 80 |
| `0x25` | `NoneOperation` | Run attached generator Idle when element remaining time is nonzero. No immediate operands read. | 9,777 |
| `0x26` | `VectorOperation` | Rotate work xyz vector in place by immediate Euler angles float x @+0x04, y @+0x08, z @+0x0C; radians; Header work bits 13..18 select byte offset 4*work; float xyz at slot +0/+4/+8. | 8,737 |
| `0x27` | `ScalarOperation` | Add immediate rate times frame delta to texture U float scrollRate @+4; texture coordinate change per frame-delta unit. | 36,561 |
| `0x28` | `ScalarOperation` | Add immediate rate times frame delta to texture V float scrollRate @+4; texture coordinate change per frame-delta unit. | 36,290 |
| `0x29` | `OscillationOperation` | Add sine turbulence displacement on x; horizontal axes rotate by work angle float angularRate @+4, phase @+8; sin((lifetime-remainingTime)/60 * angularRate + phase); angularRate radians/second, phase radians; Header work bits 13..18 select byte offset 4*work selects TurbulenceWork. | 959 |
| `0x2A` | `OscillationOperation` | Add sine turbulence displacement on y; horizontal axes rotate by work angle float angularRate @+4, phase @+8; sin((lifetime-remainingTime)/60 * angularRate + phase); angularRate radians/second, phase radians; Header work bits 13..18 select byte offset 4*work selects TurbulenceWork. | 252 |
| `0x2B` | `OscillationOperation` | Add sine turbulence displacement on z; horizontal axes rotate by work angle float angularRate @+4, phase @+8; sin((lifetime-remainingTime)/60 * angularRate + phase); angularRate radians/second, phase radians; Header work bits 13..18 select byte offset 4*work selects TurbulenceWork. | 1,447 |
| `0x2C` | `ScalarOperation` | Scale work xyz vector by pow(scaleBase,frameDelta) float scaleBase @+4; dimensionless exponential base; Header work bits 13..18 select byte offset 4*work. | 54,187 |
| `0x2D` | `NoneOperation` | No effect in idle evaluator | 0 |
| `0x2E` | `AlphaDistanceOperation` | Fade visibility with camera distance; status bit 0 sets remaining time to 1 when clipped float nearDistance @+4, farDistance @+8; distance units; uint8 status @+0x0C. | 94,337 |
| `0x2F` | `NoneOperation` | Replace work xyz direction with element rotation direction, preserving work vector length. Uses the selected work slot. | 234 |
| `0x30` | `NoneOperation` | Set velocity work vector x for idle code 2 from seeded curve plus stored initial value. Uses the selected work slot. | 11 |
| `0x31` | `NoneOperation` | Set velocity work vector y for idle code 2 from seeded curve plus stored initial value. Uses the selected work slot. | 23 |
| `0x32` | `NoneOperation` | Set velocity work vector z for idle code 2 from seeded curve plus stored initial value. Uses the selected work slot. | 0 |
| `0x33` | `NoneOperation` | Update attached generator transform, scale and world position; run attached Idle. No immediate operands read. | 1,814 |
| `0x34` | `NoneOperation` | Sample vertex spline at lifetime/curve progress; add change from prior spline position. Uses the selected work slot. | 669 |
| `0x35` | `NoneOperation` | Set ring radius[2] using seeded angular curve. Uses the selected work slot. | 942 |
| `0x36` | `NoneOperation` | Set ring radius[3] using seeded angular curve. Uses the selected work slot. | 1,477 |
| `0x37` | `NoneOperation` | Store seeded angular curve float bits in ring bandColors[0]. Uses the selected work slot. | 454 |
| `0x38` | `NoneOperation` | Set ring bandColors[2].red from seeded curve times 255. Uses the selected work slot. | 15 |
| `0x39` | `NoneOperation` | Set ring bandColors[2].green from seeded curve times 255. Uses the selected work slot. | 28 |
| `0x3A` | `NoneOperation` | Set ring bandColors[2].blue from seeded curve times 255. Uses the selected work slot. | 18 |
| `0x3B` | `NoneOperation` | Set ring bandColors[2].alpha from seeded curve times 255. Uses the selected work slot. | 424 |
| `0x3C` | `NoneOperation` | Set red from time-of-day curve times 255. Uses the selected work slot. | 3,831 |
| `0x3D` | `NoneOperation` | Set green from time-of-day curve times 255. Uses the selected work slot. | 3,564 |
| `0x3E` | `NoneOperation` | Set blue from time-of-day curve times 255. Uses the selected work slot. | 3,668 |
| `0x3F` | `NoneOperation` | Scale visibility by time-of-day curve; repeatCount repeats across day. Uses the selected work slot. | 17,304 |
| `0x40` | `NoneOperation` | Set scale x from time-of-day curve. Uses the selected work slot. | 118 |
| `0x41` | `NoneOperation` | Set scale y from time-of-day curve. Uses the selected work slot. | 45 |
| `0x42` | `NoneOperation` | Set scale z from time-of-day curve. Uses the selected work slot. | 25 |
| `0x43` | `NoneOperation` | Set kind-14 sound playback level from time-of-day curve times 127; round to nearest then int16. Uses the selected work slot. | 1,688 |
| `0x44` | `NoneOperation` | Write lifetime curve result to linked idle code 44 scaleBase. Uses the selected work slot. | 10 |
| `0x45` | `NoneOperation` | Set animation frame to moon phase and z rotation to pi/2. No immediate operands read. | 363 |
| `0x46` | `NoneOperation` | Update attached generator using inverse-view rotation, scale and world position; run attached Idle. No immediate operands read. | 221 |
| `0x47` | `TextureAnimationOperation` | Resolves a named texture during setup; no per-frame effect. Setup fills +0x0C from the name at +8. | 62 |
| `0x48` | `AlphaDistance4Operation` | Fade visibility across four camera-distance thresholds; status bit 0 sets remaining time to 1 when clipped float nearEnd @+4, nearStart @+8, farStart @+0x0C, farEnd @+0x10; distance units; uint8 status @+0x14. | 3,304 |
| `0x49` | `NoneOperation` | Set point light power from time-of-day curve. Uses the selected work slot. | 1,610 |
| `0x4A` | `NoneOperation` | Set ring bandColors[2].red from time-of-day curve times 255. Uses the selected work slot. | 10 |
| `0x4B` | `NoneOperation` | Set ring bandColors[2].green from time-of-day curve times 255. Uses the selected work slot. | 10 |
| `0x4C` | `NoneOperation` | Set ring bandColors[2].blue from time-of-day curve times 255. Uses the selected work slot. | 10 |
| `0x4D` | `NoneOperation` | Set ring bandColors[2].alpha from time-of-day curve times 255. Uses the selected work slot. | 10 |
| `0x4E` | `WeekColorOperation` | Set color from weekday table; interpolate during first 3600 game ticks with rotated channel pairing Eight RGBA uint8[4] records @+8, stride 4; +4 header tail; record channels R/G/B/A @+0/+1/+2/+3; values 0..255; first-hour crossfade previous A/R/G/B to current R/G/B/A. | 1,113 |
| `0x4F` | `MoonColorOperation` | Multiply color by moon-phase table values divided by 128; interpolate during first 3600 game ticks Twelve RGBA uint8[4] records @+8, stride 4; +4 header tail; record R/G/B/A @+0/+1/+2/+3; 128 = multiplier 1. | 1,094 |
| `0x50` | `NoneOperation` | Scale visibility by owning weather combiner effect alpha. No immediate operands read. | 9,215 |
| `0x51` | `LinkOperation` | Continue with the linked generator's idle list. The runtime handle-cell pointer is at +4. | 0 |
| `0x52` | `NoneOperation` | No effect in idle evaluator | 0 |
| `0x53` | `OcclusionOperation` | Test projected box occlusion or scale visibility by box probe coverage float size @+4: equal xyz box scale; float viewAlphaRate @+8: zero selects binary visibility, otherwise coverage multiplier. | 3,999 |
| `0x54` | `NoneOperation` | Integrate unseeded lifetime curve into texture U; modulo 2. Uses the selected work slot. | 775 |
| `0x55` | `NoneOperation` | Integrate unseeded lifetime curve into texture V; modulo 2. Uses the selected work slot. | 1,062 |
| `0x56` | `NoneOperation` | Integrate unseeded lifetime curve as angular velocity on x; two curve units per turn. Uses the selected work slot. | 568 |
| `0x57` | `NoneOperation` | Integrate unseeded lifetime curve as angular velocity on y; two curve units per turn. Uses the selected work slot. | 545 |
| `0x58` | `NoneOperation` | Integrate unseeded lifetime curve as angular velocity on z; two curve units per turn. Uses the selected work slot. | 1,297 |
| `0x59` | `DepthRollOperation` | Set z roll to fmod(depth*roll + offset,2*pi)-pi float roll @+4: radians per depth unit; float rollOffset @+8: radians. | 380 |
| `0x5A` | `DepthScaleOperation` | Set scale xyz to baseScale + max(depth-nearDistance,0)*rate float x @+0x04, y @+0x08, z @+0x0C baseScale; float nearDistance @+0x10: depth units; float rate @+0x14: scale per depth unit. | 1,664 |
| `0x5B` | `NoneOperation` | Set ring radii[3] from seeded scalar curve. Uses the selected work slot. | 708 |
| `0x5C` | `NoneOperation` | Set ring radii[2] from seeded scalar curve. Uses the selected work slot. | 60 |
| `0x5D` | `NoneOperation` | Store unseeded scalar curve float bits in ring bandColors[0]. Uses the selected work slot. | 6 |
| `0x5E` | `NoneOperation` | Store unseeded scalar curve float bits in ring bandColors[1]. Uses the selected work slot. | 0 |
| `0x5F` | `RumbleOperation` | Request range-attenuated controller rumble from curve; optional camera shake float nearRange @+4, farRange @+8: camera distance units; float shakeRatio @+0x0C read only when header size=4 dwords; Header work bits 13..18 select byte offset 4*work; WorkKey at slot: resource handle +0, selector/status +4, initial float +8; rumble = sample*initial*attenuation*255. | 6,273 |
| `0x60` | `FlashOperation` | Add range/center-attenuated element color to screen wash float nearRange @+4, farRange @+8: distance; centerNear @+0x0C, centerFar @+0x10: squared projected center distance; penaltyRate @+0x14: multiplier; uint8 playerBonusStatus @+0x18. | 2,308 |
| `0x61` | `NoneOperation` | Integrate time-of-day curve as angular velocity on x; two curve units per turn. Uses the selected work slot. | 4 |
| `0x62` | `NoneOperation` | Integrate time-of-day curve as angular velocity on y; two curve units per turn. Uses the selected work slot. | 0 |
| `0x63` | `NoneOperation` | Integrate time-of-day curve as angular velocity on z; two curve units per turn. Uses the selected work slot. | 0 |
| `0x64` | `VectorOperation` | Set rotation from change in motion heading; update previous position and motion delta float x @+0x04, y @+0x08, z @+0x0C rotationScale: dimensionless per-axis angle multipliers; Header work bits 13..18 select byte offset 4*work; previous xyz +0; previous motion delta xyz +0x0C. | 173 |
| `0x65` | `SchedulerLinkOperation` | Receives a linked curve sample. Setup first fills a zero +4 from the scheduler name at +8. It then fills a zero +8 from the current nonzero +4 using a generator lookup. No per-frame action. | 8 |
| `0x66` | `NoneOperation` | Set rotation x from unseeded time-of-day curve; two curve units per turn. Uses the selected work slot. | 34 |
| `0x67` | `NoneOperation` | Set rotation y from unseeded time-of-day curve; two curve units per turn. Uses the selected work slot. | 34 |
| `0x68` | `NoneOperation` | Set rotation z from unseeded time-of-day curve; two curve units per turn. Uses the selected work slot. | 305 |
| `0x69` | `NoneOperation` | Set RGB from initial work color multiplied by stronger zone light plus ambient. Uses the selected work slot. | 8,419 |
| `0x6A` | `NoneOperation` | Write lifetime curve result to linked scheduler-generator command linkedCurveSample. Uses the selected work slot. | 2 |
| `0x6B` | `NoneOperation` | Set position x to stored initial value plus time-of-day curve with first key forced to zero. Uses the selected work slot. | 12 |
| `0x6C` | `NoneOperation` | Set position y to stored initial value plus time-of-day curve with first key forced to zero. Uses the selected work slot. | 403 |
| `0x6D` | `NoneOperation` | Set position z to stored initial value plus time-of-day curve with first key forced to zero. Uses the selected work slot. | 3 |
| `0x6E` | `AlphaDistance4Operation` | Set kind-15 blend weights 0 and 1 to camera-distance fade and its complement float nearEnd @+4, nearStart @+8, farStart @+0x0C, farEnd @+0x10; distance units. | 277 |
Codes 111..255 have no effect in this list; none occur in the files.

### Element expiry (die)

| Opcode | Argument form | Meaning and units | Records |
|---|---|---|---|
| `0x00` | `NoneOperation` | End list | 332,722 |
| `0x01` | `ResourceOperation` | Run referenced generator once during lifetime handling | 6,756 |
| `0x02` | `ResourceOperation` | Execute referenced scheduler with owner attachment actors | 0 |
| `0x03` | `NoneOperation` | No effect | 0 |
| `0x04` | `NoneOperation` | Release cached vertex spline | 669 |
| `0x05` | `NoneOperation` | Reset remaining element life to its original lifetime | 7,690 |
| `0x06` | `ResourceOperation` | Switch lifetime-script walk to referenced child generator die list | 0 |
| `0x07` | `NoneOperation` | No effect | 7 |
Codes 8..255 have no effect in this list; none occur in the files.

Unassigned DAT paths contain another 2,980 chunks in 117 files. They use no additional opcodes. Their initial actor-reference slots include nonzero values up to 29,203,760; serialized links reach 60,147,552. Scaled-sphere radius spread reaches 370 position units, and flare size includes 1.

## Reading it

1. Walk the resource container by its shared chunk lengths.
2. For type 0x05, read the 128-byte fixed payload header.
3. Subtract 16 from each list offset to locate it within the payload.
4. For each operation, extract code, word count and work index. Read arguments using that list and opcode.
5. Stop each list at code 0. Preserve bytes between lists and after the last terminator.

This complete sample takes a Resource DAT path and prints all four lists.

```python
import pathlib
import struct
import sys

def generators(data):
    at = 0
    while at < len(data):
        if at + 16 > len(data):
            raise ValueError("short resource header")
        word = struct.unpack_from("<I", data, at + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        end = at + size
        if size < 16 or end > len(data):
            raise ValueError("invalid chunk extent")
        if word & 127 == 5:
            if size < 144:
                raise ValueError("short generator")
            lists = {}
            for name, offset in zip(("generate", "init", "idle", "die"),
                                    struct.unpack_from("<4I", data, at + 128)):
                cursor = at + offset
                if cursor < at + 144:
                    raise ValueError("list overlaps fixed header")
                operations = []
                while True:
                    if cursor + 4 > end:
                        raise ValueError("unterminated list")
                    tag = struct.unpack_from("<I", data, cursor)[0]
                    code, words, work = tag & 255, (tag >> 8) & 31, (tag >> 13) & 63
                    extent = 4 * words if code else 4
                    if extent < 4 or cursor + extent > end:
                        raise ValueError("invalid operation extent")
                    operations.append((code, work, data[cursor + 4:cursor + extent]))
                    cursor += extent
                    if code == 0:
                        break
                lists[name] = operations
            yield data[at:at + 4], lists
        at = end

if __name__ == "__main__":
    for name, lists in generators(pathlib.Path(sys.argv[1]).read_bytes()):
        print(repr(name), {key: [(op, work) for op, work, args in value]
                           for key, value in lists.items()})
```

## Not known yet

- PS2 source identifies many stored header slots as legacy generator state, including twin_attach_scale, pointer/counter slots and the two fit-scale vectors. Named operation padding and legacy parameters are listed in their field rows; remaining opaque bytes still need authoring evidence.
- PS2 source calls the serialized next slot YmGeneraterHeader::next and types it as a generator pointer. PC copies it as raw bits. The area slot is a keyed lighting/fog selector, not an address; the provenance of unusual serialized values remains unresolved.
- PC authoring behavior of life-record res_id2 and weight, element bits named disable_alpha_test and quick_activate in PS2 source, and the copied specular clipping flag.
- PS2 source shows size as a projected light radius used for flare visibility, and screen_coloring_rate as a multiplier on the screen wash. These are cross-platform authoring correspondences; the PC path copies both fields.
- Meaning of nonzero operation-gap and final-tail bytes remains unresolved. Eight inter-list gaps contain 18 nonzero bytes; the supplied corpus also has nonzero final tails in ROM/0/85.DAT and ROM/0/86.DAT. Preserve all gap and tail bytes.
- How idle opcode 0x51 receives its runtime generator handle remains unresolved. Its runtime reader follows the +4 handle cell, but no matching serialized opcode occurs in all 335,702 type-5 records in the supplied content.
- Physical length per effect position unit remains unresolved. Position vectors pass through model, actor and view transforms; no universal physical conversion was found in effect code.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the type-0x05 generator resource. |
| `0x10047C30` | Copies header fields, state and operations into the generator. |
| `0x10047CE0` | Relocates list offsets and prepares attachment and activation state. |
| `0x10048220` | Resolves resources named by the four lists. |
| `0x100492B0` | Finds a generate operation by opcode. |
| `0x100492F0` | Finds an init operation by opcode. |
| `0x100493B0` | Reads initial element lifetime. |
| `0x100493C0` | Returns the life-record flags. |
| `0x100493F0` | Tests absolute depth-key mode in life flags. |
| `0x10049420` | Tests depth-key offset mode in life flags. |
| `0x10049450` | Reads direct or actor-scaled depth bias. |
| `0x10049490` | Reads direct depth bias. |
| `0x100494C0` | Reads actor-scaled depth bias. |
| `0x100494F0` | Reads initial outward-velocity scalar. |
| `0x10049520` | Reads initial position. |
| `0x10049560` | Reads initial resource kind. |
| `0x10049570` | Resolves the life record resource or map object. |
| `0x100496F0` | Runs generate operations, emission timing and lifetime updates. |
| `0x1004A980` | Runs idle operations against an element and its work area. |
| `0x1004E8D0` | Runs init operations and constructs an element. |
| `0x10052E70` | Stores the flat distortion drawing offset. |
| `0x10053050` | Stores the model distortion drawing offset. |
| `0x10052F50` | Stores the morph distortion drawing offset. |
| `0x10053100` | Stores the ring distortion parameter. |
| `0x1004E720` | Runs die operations on element expiry. |
| `0x10053550` | Copies template state to a clone while sharing operation lists. |
| `0x10053AE0` | Tests one-shot lifetime mode. |
| `0x10053D80` | Blends attachment matrices using generate opcode 0x11. |
| `0x10053F60` | Updates placement and scale, including init opcode 0x7B offsets. |
| `0x10066AC0` | Compiles idle operations from effect text. |
| `0x1003DE80` | Evaluates a curve work key as an angle. |
| `0x1004E4E0` | Samples a curve key with its initial-value override. |
| `0x1003DF10` | Evaluates a time-of-day angular key. |
| `0x100545D0` | Samples a linear curve with the first value replaced. |
| `0x100547F0` | Samples an eased curve with the first value replaced. |
| `0x10054600` | Samples an unseeded linear curve. |
| `0x100548A0` | Samples an unseeded eased curve. |
| `0x10044AE0` | Updates element lifetime and invokes idle and die scripts. |
| `0x1003BE10` | Builds actor placement from the attachment selector. |
| `0x1003BA20` | Selects an actor attachment point. |
| `0x1003BD90` | Selects an actor attachment matrix. |
| `0x1003C7D0` | Applies player-dependent effect scaling. |
| `0x10044D40` | Applies local rotation and scale flags. |
| `0x10044F10` | Builds view-space position and depth keys. |
| `0x10045190` | Applies orientation mode. |
| `0x10045C50` | Selects the view basis from element flags. |
| `0x10045D40` | Builds camera-facing or inherited transforms. |
| `0x10045920` | Tests projected-origin visibility. |
| `0x10046070` | Applies projected depth bias. |
| `0x100467E0` | Applies blending, lighting, depth and fog flags. |
| `0x10040C20` | Draws zone-model references with element flags. |
| `0x1003E280` | Converts stored RGBA bytes to runtime channel order. |
| `0x1003E500` | Applies signed color rates in 1/256 channel steps. |
| `0x10052A40` | Wraps a work-word allocation count for element construction. |
| `0x10052B60` | Allocates fixed element bytes plus four bytes per work word. |
| `0x10052BD0` | Reads the area lighting key. |
| `0x10052BE0` | Returns runtime density/timing flags. |
| `0x1005E260` | Reads generator lifetime. |
| `0x1005E280` | Reads initial activation state. |
| `0x10049330` | Finds an idle operation by opcode. |
| `0x10049370` | Finds a die operation by opcode. |
| `0x100532D0` | Activates the generator and starts its driver. |
| `0x10053470` | Resets activation state for an expiry-script pass. |
| `0x100537C0` | Clones the generator template and optionally activates it. |
| `0x10053990` | Clears active state and releases or pauses the driver. |
| `0x100539E0` | Stops generated elements and runs eligible expiry work. |
| `0x10053B00` | Expires matching clones by advancing their age. |
| `0x10053ED0` | Applies generate opcode 0x11 attachment tracking. |
| `0x1005E250` | Sets generator lifetime. |
| `0x1018C1A0` | Activates eligible weather generators. |
| `0x1003E9A0` | Selects texture stages from element flags. |
| `0x10052FB0` | Stores the separate ground-projection blend selector. |
| `0x10052D50` | Stores the frame lightmap selector. |
| `0x100412B0` | Applies specular light and camera rotation bits. |
| `0x10041160` | Applies specular color and texture; does not use the clipping bit or distances. |
| `0x10063D70` | Applies density bit 0 to VU sample counts. |
| `0x1018D450` | Returns the weekday color-table index. |
| `0x1018D4A0` | Returns the moon color-table index. |
| `0x100549D0` | Draws lens-flare sprites and the screen wash; uses a default tint when all four color bytes are zero. |
| `0x1018A080` | Finds the named lighting/fog area, falling back to the zone. |
| `0x1018D060` | Selects zone-default or keyed directional lighting. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 |
| 27 | `ROM/0/27.DAT` | 4960 |
| 100–470 (371 files) | `ROM/0/28.DAT` to `ROM/0/40.DAT` | 319184 to 15495456 |
| 474–475 (2 files) | `ROM/2/15.DAT` to `ROM/2/16.DAT` | 1272608 to 1337088 |
| 477–506 (30 files) | `ROM/0/40.DAT` to `ROM/2/44.DAT` | 701456 to 1427392 |
| 508–536 (29 files) | `ROM/2/46.DAT` to `ROM/2/70.DAT` | 379296 to 1408176 |
| 538–582 (45 files) | `ROM/2/72.DAT` to `ROM/2/111.DAT` | 341184 to 1506608 |
| 584–591 (8 files) | `ROM/2/113.DAT` to `ROM/2/119.DAT` | 653904 to 1350496 |
| 593–599 (7 files) | `ROM/2/121.DAT` to `ROM/0/40.DAT` | 654352 to 1299696 |
| 604–617 (14 files) | `ROM/0/40.DAT` to `ROM2/15/123.DAT` | 369152 to 5832000 |
| 619 | `ROM2/16/2.DAT` | 7184656 |
| 640–646 (7 files) | `ROM3/0/47.DAT` to `ROM3/3/83.DAT` | 428384 to 10780304 |
| 659–671 (13 files) | `ROM4/5/7.DAT` to `ROM4/0/50.DAT` | 652592 to 5253200 |
| 674–678 (5 files) | `ROM4/4/123.DAT` to `ROM4/4/127.DAT` | 1008960 to 1523136 |
| 680 | `ROM4/5/1.DAT` | 1355680 |
| 684–690 (7 files) | `ROM9/5/48.DAT` to `ROM9/3/85.DAT` | 1405936 to 6255408 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 700 | `ROM/0/40.DAT` | 1299696 |
| 1308–1316 (9 files) | `ROM/97/58.DAT` to `ROM/97/66.DAT` | 76720 to 513472 |
| 1319 | `ROM/97/69.DAT` | 668320 |
| 1326 | `ROM/238/46.DAT` | 1494672 |
| 1332 | `ROM/3/6.DAT` | 234064 |
| 1336–1337 (2 files) | `ROM/3/10.DAT` to `ROM/3/11.DAT` | 225136 to 251104 |
| 1342 | `ROM/3/16.DAT` | 254416 |
| 1345–1347 (3 files) | `ROM/3/19.DAT` to `ROM/3/21.DAT` | 225136 to 276880 |
| 1351 | `ROM/3/25.DAT` | 77120 |
| 1353–1355 (3 files) | `ROM/3/27.DAT` to `ROM/3/29.DAT` | 34624 to 95936 |
| 1357 | `ROM/142/100.DAT` | 134928 |
| 1409–1413 (5 files) | `ROM/3/83.DAT` to `ROM/3/87.DAT` | 212816 to 314368 |
| 1427–1428 (2 files) | `ROM/3/101.DAT` to `ROM/3/102.DAT` | 256480 to 308368 |
| 1446–1447 (2 files) | `ROM/3/120.DAT` to `ROM/3/121.DAT` | 305904 to 334784 |
| 1450–1452 (3 files) | `ROM/3/124.DAT` to `ROM/3/126.DAT` | 225952 to 287264 |
| 1462–1465 (4 files) | `ROM/4/8.DAT` to `ROM/4/11.DAT` | 366448 to 366848 |
| 1489–1490 (2 files) | `ROM/4/35.DAT` to `ROM/4/36.DAT` | 129136 to 210320 |
| 1493–1494 (2 files) | `ROM/4/39.DAT` to `ROM/4/40.DAT` | 209696 to 225136 |
| 1499–1506 (8 files) | `ROM/4/45.DAT` to `ROM/4/52.DAT` | 251344 to 393856 |
| 1508–1529 (22 files) | `ROM/4/54.DAT` to `ROM/4/75.DAT` | 265488 to 541520 |
| 1531–1534 (4 files) | `ROM/4/77.DAT` to `ROM/4/80.DAT` | 268816 to 363408 |
| 1536–1537 (2 files) | `ROM/4/82.DAT` to `ROM/4/83.DAT` | 225136 to 287440 |
| 1539 | `ROM/4/85.DAT` | 225136 |
| 1541–1549 (9 files) | `ROM/4/87.DAT` to `ROM/4/95.DAT` | 132688 to 521088 |
| 1551 | `ROM/4/97.DAT` | 243136 |
| 1571 | `ROM/203/121.DAT` | 614320 |
| 1574–1575 (2 files) | `ROM/203/122.DAT` to `ROM/203/123.DAT` | 618032 to 626160 |
| 1578 | `ROM/224/22.DAT` | 190464 |
| 1580–1585 (6 files) | `ROM/172/71.DAT` to `ROM/4/118.DAT` | 190464 to 715616 |
| 1587 | `ROM/4/120.DAT` | 440432 |
| 1589–1591 (3 files) | `ROM/259/11.DAT` to `ROM/160/107.DAT` | 408736 to 571296 |
| 1596–1598 (3 files) | `ROM/4/125.DAT` to `ROM/151/84.DAT` | 50896 to 407200 |
| 1602 | `ROM/95/68.DAT` | 263424 |
| 1604–1607 (4 files) | `ROM/5/1.DAT` to `ROM/5/1.DAT` | 448544 to 448544 |
| 1614–1615 (2 files) | `ROM/97/80.DAT` to `ROM/97/80.DAT` | 72768 to 72768 |
| 1618 | `ROM/97/81.DAT` | 741888 |
| 1620–1625 (6 files) | `ROM/5/9.DAT` to `ROM/154/107.DAT` | 262224 to 375072 |
| 1627 | `ROM/142/93.DAT` | 59792 |
| 1632–1633 (2 files) | `ROM/5/15.DAT` to `ROM/5/16.DAT` | 481984 to 481984 |
| 1636–1639 (4 files) | `ROM/5/17.DAT` to `ROM/259/1.DAT` | 742304 to 778192 |
| 1641 | `ROM/249/50.DAT` | 502976 |
| 1643–1647 (5 files) | `ROM4/7/119.DAT` to `ROM/5/21.DAT` | 502976 to 1158896 |
| 1673 | `ROM/5/39.DAT` | 277936 |
| 1675 | `ROM/5/39.DAT` | 277936 |
| 1678–1683 (6 files) | `ROM/333/29.DAT` to `ROM/241/84.DAT` | 494448 to 815392 |
| 1688–1691 (4 files) | `ROM/5/46.DAT` to `ROM/148/68.DAT` | 762144 to 800016 |
| 1694–1695 (2 files) | `ROM/150/13.DAT` to `ROM/148/69.DAT` | 762144 to 762144 |
| 1698–1707 (10 files) | `ROM/97/81.DAT` to `ROM/149/115.DAT` | 400720 to 1256192 |
| 1714–1715 (2 files) | `ROM/5/58.DAT` to `ROM/5/59.DAT` | 219824 to 219824 |
| 1720–1721 (2 files) | `ROM/5/62.DAT` to `ROM/224/23.DAT` | 1145728 to 1145760 |
| 1724–1729 (6 files) | `ROM/5/64.DAT` to `ROM/5/67.DAT` | 222128 to 290512 |
| 1732–1743 (12 files) | `ROM/5/69.DAT` to `ROM/5/78.DAT` | 76816 to 583072 |
| 1770 | `ROM/136/29.DAT` | 216832 |
| 1784–1811 (28 files) | `ROM/5/117.DAT` to `ROM/6/16.DAT` | 419216 to 494832 |
| 1817 | `ROM/288/85.DAT` | 1300432 |
| 1891–1895 (5 files) | `ROM/6/77.DAT` to `ROM/6/81.DAT` | 671008 to 673328 |
| 1908–1911 (4 files) | `ROM/258/58.DAT` to `ROM/146/70.DAT` | 2063968 to 2064032 |
| 1940 | `ROM/97/82.DAT` | 560496 |
| 1942–1943 (2 files) | `ROM/97/84.DAT` to `ROM/97/85.DAT` | 548656 to 548912 |
| 1975 | `ROM/7/22.DAT` | 447680 |
| 1996–1997 (2 files) | `ROM/165/115.DAT` to `ROM3/7/80.DAT` | 429872 to 431376 |
| 1999 | `ROM3/7/81.DAT` | 433040 |
| 2003 | `ROM/7/50.DAT` | 560496 |
| 2007–2011 (5 files) | `ROM/7/54.DAT` to `ROM/7/56.DAT` | 548912 to 554464 |
| 2020–2021 (2 files) | `ROM/7/62.DAT` to `ROM/146/71.DAT` | 67040 to 560752 |
| 2024–2034 (11 files) | `ROM/130/95.DAT` to `ROM/130/105.DAT` | 182016 to 358480 |
| 2039 | `ROM/241/85.DAT` | 624928 |
| 2056 | `ROM/136/51.DAT` | 769664 |
| 2059 | `ROM/130/107.DAT` | 284016 |
| 2062 | `ROM/128/80.DAT` | 741936 |
| 2064–2065 (2 files) | `ROM/128/82.DAT` to `ROM/128/83.DAT` | 299648 to 400992 |
| 2067 | `ROM/128/85.DAT` | 280480 |
| 2069 | `ROM/128/87.DAT` | 287312 |
| 2075 | `ROM/125/76.DAT` | 533776 |
| 2078–2079 (2 files) | `ROM/123/9.DAT` to `ROM/123/10.DAT` | 72832 to 874704 |
| 2083 | `ROM/172/74.DAT` | 1850944 |
| 2089–2091 (3 files) | `ROM/7/80.DAT` to `ROM/97/86.DAT` | 514432 to 769680 |
| 2094 | `ROM/119/59.DAT` | 675456 |
| 2099 | `ROM/97/75.DAT` | 929104 |
| 2103–2110 (8 files) | `ROM/7/84.DAT` to `ROM/7/91.DAT` | 283136 to 415008 |
| 2118 | `ROM/7/99.DAT` | 339760 |
| 2120 | `ROM/7/101.DAT` | 293424 |
| 2124–2127 (4 files) | `ROM/7/105.DAT` to `ROM/7/108.DAT` | 273808 to 288784 |
| 2131–2132 (2 files) | `ROM/7/112.DAT` to `ROM/7/113.DAT` | 288096 to 288464 |
| 2135–2139 (5 files) | `ROM/7/116.DAT` to `ROM/7/120.DAT` | 253808 to 401184 |
| 2222 | `ROM/8/75.DAT` | 374144 |
| 2230 | `ROM/8/83.DAT` | 364672 |
| 2260–2262 (3 files) | `ROM/8/113.DAT` to `ROM/92/102.DAT` | 86496 to 86528 |
| 2265–2269 (5 files) | `ROM/174/64.DAT` to `ROM/241/93.DAT` | 89120 to 89152 |
| 2273–2274 (2 files) | `ROM/119/80.DAT` to `ROM/119/81.DAT` | 383152 to 426336 |
| 2278 | `ROM/142/99.DAT` | 166288 |
| 2284 | `ROM/146/111.DAT` | 332240 |
| 2294 | `ROM/155/103.DAT` | 436848 |
| 2296 | `ROM/156/110.DAT` | 70064 |
| 2304 | `ROM3/5/23.DAT` | 612032 |
| 2344–2345 (2 files) | `ROM3/7/93.DAT` to `ROM/262/101.DAT` | 47968 to 70448 |
| 2349 | `ROM/130/112.DAT` | 582816 |
| 2355–2363 (9 files) | `ROM/130/118.DAT` to `ROM/130/126.DAT` | 133264 to 597536 |
| 2372–2374 (3 files) | `ROM3/10/31.DAT` to `ROM3/7/36.DAT` | 474352 to 3695280 |
| 2377–2380 (4 files) | `ROM3/9/83.DAT` to `ROM/258/109.DAT` | 46784 to 2060336 |
| 2385 | `ROM/131/3.DAT` | 671216 |
| 2389 | `ROM/131/7.DAT` | 578320 |
| 2402–2408 (7 files) | `ROM3/5/31.DAT` to `ROM3/5/37.DAT` | 41280 to 303952 |
| 2410–2417 (8 files) | `ROM3/5/38.DAT` to `ROM3/9/38.DAT` | 278400 to 696608 |
| 2419–2424 (6 files) | `ROM3/9/39.DAT` to `ROM3/9/43.DAT` | 521616 to 690608 |
| 2426–2435 (10 files) | `ROM3/9/44.DAT` to `ROM3/8/15.DAT` | 504288 to 705424 |
| 2437–2444 (8 files) | `ROM3/8/16.DAT` to `ROM3/9/51.DAT` | 504256 to 705312 |
| 2451–2452 (2 files) | `ROM3/10/36.DAT` to `ROM/258/59.DAT` | 1422000 to 1422272 |
| 2454 | `ROM3/10/39.DAT` | 1638336 |
| 2457–2458 (2 files) | `ROM/258/61.DAT` to `ROM/258/62.DAT` | 641264 to 641264 |
| 2461–2469 (9 files) | `ROM3/10/46.DAT` to `ROM/258/63.DAT` | 38544 to 38576 |
| 2479–2481 (3 files) | `ROM/150/14.DAT` to `ROM/150/16.DAT` | 514768 to 956912 |
| 2507 | `ROM/156/25.DAT` | 1180800 |
| 2540–2541 (2 files) | `ROM/148/93.DAT` to `ROM/148/94.DAT` | 252384 to 307840 |
| 2543 | `ROM/148/96.DAT` | 331104 |
| 2547–2549 (3 files) | `ROM/148/99.DAT` to `ROM/148/106.DAT` | 107744 to 440544 |
| 2566 | `ROM/156/32.DAT` | 2390096 |
| 2568 | `ROM/156/33.DAT` | 262656 |
| 2571 | `ROM/156/34.DAT` | 171040 |
| 2573–2575 (3 files) | `ROM/156/35.DAT` to `ROM/156/37.DAT` | 127568 to 175888 |
| 2583 | `ROM/156/38.DAT` | 127552 |
| 2585–2587 (3 files) | `ROM/156/39.DAT` to `ROM/156/51.DAT` | 143664 to 221808 |
| 2593–2595 (3 files) | `ROM/156/52.DAT` to `ROM/156/84.DAT` | 180400 to 198304 |
| 2600 | `ROM/156/85.DAT` | 180400 |
| 2602 | `ROM/156/86.DAT` | 180272 |
| 2613–2614 (2 files) | `ROM/161/2.DAT` to `ROM/161/3.DAT` | 72816 to 145200 |
| 2628–2639 (12 files) | `ROM2/23/46.DAT` to `ROM/157/56.DAT` | 17472 to 664720 |
| 2647–2648 (2 files) | `ROM/156/15.DAT` to `ROM/156/16.DAT` | 398208 to 405664 |
| 2651–2652 (2 files) | `ROM/165/117.DAT` to `ROM/165/118.DAT` | 675296 to 700784 |
| 2655–2658 (4 files) | `ROM3/5/97.DAT` to `ROM/156/42.DAT` | 663648 to 839840 |
| 2664–2678 (15 files) | `ROM/184/119.DAT` to `ROM3/10/77.DAT` | 906672 to 1120800 |
| 2682–2683 (2 files) | `ROM/222/24.DAT` to `ROM/190/125.DAT` | 17760 to 496752 |
| 2687–2692 (6 files) | `ROM/170/57.DAT` to `ROM/170/62.DAT` | 204224 to 273584 |
| 2728 | `ROM2/16/15.DAT` | 361232 |
| 2735–2737 (3 files) | `ROM2/16/22.DAT` to `ROM2/16/24.DAT` | 249248 to 283808 |
| 2743–2745 (3 files) | `ROM3/0/63.DAT` to `ROM3/0/65.DAT` | 1904208 to 1921776 |
| 2800–3087 (288 files) | `ROM/10/8.DAT` to `ROM/263/47.DAT` | 7680 to 291568 |
| 3089–3280 (192 files) | `ROM/168/3.DAT` to `ROM/13/22.DAT` | 16288 to 456672 |
| 3282–3306 (25 files) | `ROM/196/88.DAT` to `ROM/13/31.DAT` | 28736 to 123664 |
| 3309–3312 (4 files) | `ROM/13/34.DAT` to `ROM/92/108.DAT` | 18704 to 41168 |
| 3400–3738 (339 files) | `ROM/97/97.DAT` to `ROM/318/51.DAT` | 2208 to 371424 |
| 3740–3821 (82 files) | `ROM/321/65.DAT` to `ROM/383/14.DAT` | 688 to 446896 |
| 3901–3915 (15 files) | `ROM/13/39.DAT` to `ROM/13/53.DAT` | 17248 to 199360 |
| 3917–4405 (489 files) | `ROM/13/55.DAT` to `ROM/118/118.DAT` | 13008 to 404912 |
| 4412–4613 (202 files) | `ROM/15/89.DAT` to `ROM/198/2.DAT` | 2448 to 380736 |
| 4615–4698 (84 files) | `ROM/212/27.DAT` to `ROM/287/40.DAT` | 23712 to 346112 |
| 4700–4751 (52 files) | `ROM/287/24.DAT` to `ROM/369/65.DAT` | 19264 to 331680 |
| 4912–4957 (46 files) | `ROM/16/41.DAT` to `ROM/92/122.DAT` | 2400 to 71440 |
| 4959–5036 (78 files) | `ROM/119/89.DAT` to `ROM/16/98.DAT` | 736 to 275632 |
| 5038–5094 (57 files) | `ROM/16/100.DAT` to `ROM2/23/118.DAT` | 1968 to 275088 |
| 5098–5191 (94 files) | `ROM2/23/122.DAT` to `ROM/173/111.DAT` | 22928 to 1072048 |
| 7072 | `ROM/27/82.DAT` | 1686976 |
| 7080–7108 (29 files) | `ROM/27/87.DAT` to `ROM/27/99.DAT` | 4512 to 49184 |
| 7111 | `ROM/27/102.DAT` | 31984 |
| 7419 | `ROM/266/123.DAT` | 81536 |
| 7575–7577 (3 files) | `ROM/263/76.DAT` to `ROM/263/78.DAT` | 78128 to 94160 |
| 7581 | `ROM/266/114.DAT` | 95712 |
| 7596 | `ROM/214/14.DAT` | 78384 |
| 8372 | `ROM/240/76.DAT` | 42960 |
| 8700 | `ROM/31/25.DAT` | 16960 |
| 8708 | `ROM/93/34.DAT` | 18528 |
| 8866 | `ROM/376/38.DAT` | 25200 |
| 8870 | `ROM/360/12.DAT` | 21856 |
| 8875 | `ROM/352/99.DAT` | 45216 |
| 8886–8890 (5 files) | `ROM/272/122.DAT` to `ROM/268/52.DAT` | 21840 to 34912 |
| 8926 | `ROM/31/29.DAT` | 14064 |
| 9519–9526 (8 files) | `ROM/272/126.DAT` to `ROM/273/5.DAT` | 23888 to 38976 |
| 9561 | `ROM/360/13.DAT` | 30944 |
| 9567–9569 (3 files) | `ROM/376/39.DAT` to `ROM/376/41.DAT` | 23840 to 28240 |
| 10061–10063 (3 files) | `ROM/32/45.DAT` to `ROM/123/14.DAT` | 111536 to 127872 |
| 10073–10083 (11 files) | `ROM/259/82.DAT` to `ROM/338/97.DAT` | 87984 to 566512 |
| 10248 | `ROM/32/58.DAT` | 1678320 |
| 10256–10285 (30 files) | `ROM/32/63.DAT` to `ROM/200/78.DAT` | 30176 to 61776 |
| 10287 | `ROM/239/33.DAT` | 42864 |
| 10595 | `ROM/266/124.DAT` | 80064 |
| 10751–10753 (3 files) | `ROM/263/79.DAT` to `ROM/263/81.DAT` | 78096 to 95920 |
| 10757 | `ROM/266/115.DAT` | 97488 |
| 10772 | `ROM/214/73.DAT` | 77968 |
| 11548 | `ROM/240/77.DAT` | 42160 |
| 11876 | `ROM/36/1.DAT` | 16960 |
| 11884 | `ROM/93/70.DAT` | 18528 |
| 12042 | `ROM/376/42.DAT` | 25200 |
| 12046 | `ROM/360/14.DAT` | 21856 |
| 12051 | `ROM/352/100.DAT` | 45216 |
| 12062–12066 (5 files) | `ROM/273/70.DAT` to `ROM/268/53.DAT` | 21840 to 34912 |
| 12102 | `ROM/36/5.DAT` | 14064 |
| 12695–12702 (8 files) | `ROM/273/74.DAT` to `ROM/273/81.DAT` | 23888 to 37184 |
| 12737 | `ROM/360/15.DAT` | 30928 |
| 12743–12745 (3 files) | `ROM/376/43.DAT` to `ROM/376/45.DAT` | 23840 to 28112 |
| 13237–13239 (3 files) | `ROM/37/18.DAT` to `ROM/123/23.DAT` | 123424 to 133808 |
| 13249–13259 (11 files) | `ROM/259/85.DAT` to `ROM/338/100.DAT` | 87984 to 578592 |
| 13424 | `ROM/37/31.DAT` | 2016880 |
| 13432–13461 (30 files) | `ROM/37/36.DAT` to `ROM/137/47.DAT` | 30464 to 49616 |
| 13463 | `ROM/239/34.DAT` | 31984 |
| 13771 | `ROM/266/125.DAT` | 82560 |
| 13927–13929 (3 files) | `ROM/263/82.DAT` to `ROM/263/84.DAT` | 79392 to 96208 |
| 13933 | `ROM/266/116.DAT` | 97888 |
| 13948 | `ROM/214/90.DAT` | 79888 |
| 14724 | `ROM/240/78.DAT` | 43264 |
| 15218 | `ROM/376/46.DAT` | 25200 |
| 15222 | `ROM/360/16.DAT` | 22016 |
| 15227 | `ROM/352/101.DAT` | 45216 |
| 15238–15242 (5 files) | `ROM/273/82.DAT` to `ROM/268/54.DAT` | 22000 to 34912 |
| 15278 | `ROM/40/100.DAT` | 14064 |
| 15871–15878 (8 files) | `ROM/273/86.DAT` to `ROM/273/93.DAT` | 23888 to 39488 |
| 15913 | `ROM/360/17.DAT` | 30928 |
| 15919–15921 (3 files) | `ROM/376/47.DAT` to `ROM/376/49.DAT` | 23840 to 29072 |
| 16413–16415 (3 files) | `ROM/41/119.DAT` to `ROM/123/32.DAT` | 123968 to 138528 |
| 16425–16435 (11 files) | `ROM/259/88.DAT` to `ROM/338/103.DAT` | 87984 to 590016 |
| 16600 | `ROM/42/4.DAT` | 1841056 |
| 16608–16636 (29 files) | `ROM/42/9.DAT` to `ROM/42/21.DAT` | 31616 to 58544 |
| 16639 | `ROM/42/24.DAT` | 41824 |
| 16947 | `ROM/266/126.DAT` | 79552 |
| 17103–17105 (3 files) | `ROM/263/85.DAT` to `ROM/263/87.DAT` | 76768 to 95872 |
| 17109 | `ROM/266/117.DAT` | 97568 |
| 17124 | `ROM/214/101.DAT` | 79808 |
| 17900 | `ROM/240/79.DAT` | 42576 |
| 18394 | `ROM/376/50.DAT` | 25200 |
| 18398 | `ROM/360/18.DAT` | 22016 |
| 18403 | `ROM/352/102.DAT` | 45216 |
| 18414–18418 (5 files) | `ROM/273/94.DAT` to `ROM/268/55.DAT` | 22000 to 34912 |
| 18454 | `ROM/45/73.DAT` | 14064 |
| 19047–19054 (8 files) | `ROM/273/98.DAT` to `ROM/273/105.DAT` | 23888 to 36544 |
| 19089 | `ROM/360/19.DAT` | 30928 |
| 19095–19097 (3 files) | `ROM/376/51.DAT` to `ROM/376/53.DAT` | 23840 to 28368 |
| 19589–19591 (3 files) | `ROM/46/80.DAT` to `ROM/123/41.DAT` | 124896 to 135680 |
| 19601–19611 (11 files) | `ROM/259/91.DAT` to `ROM/338/106.DAT` | 87984 to 576704 |
| 19776 | `ROM/46/93.DAT` | 1688832 |
| 19784–19812 (29 files) | `ROM/46/98.DAT` to `ROM/46/110.DAT` | 39616 to 49472 |
| 19815 | `ROM/46/113.DAT` | 41488 |
| 20123 | `ROM/266/127.DAT` | 59904 |
| 20279–20281 (3 files) | `ROM/263/88.DAT` to `ROM/263/90.DAT` | 56400 to 80720 |
| 20285 | `ROM/266/118.DAT` | 82768 |
| 20300 | `ROM/214/109.DAT` | 58704 |
| 21076 | `ROM/240/80.DAT` | 36880 |
| 21570 | `ROM/376/54.DAT` | 25200 |
| 21574 | `ROM/360/20.DAT` | 21920 |
| 21579 | `ROM/352/103.DAT` | 45216 |
| 21590–21594 (5 files) | `ROM/273/106.DAT` to `ROM/268/56.DAT` | 21904 to 34912 |
| 21630 | `ROM/50/34.DAT` | 14064 |
| 22223–22230 (8 files) | `ROM/273/110.DAT` to `ROM/273/117.DAT` | 23888 to 36992 |
| 22265 | `ROM/360/21.DAT` | 30928 |
| 22271–22273 (3 files) | `ROM/376/55.DAT` to `ROM/376/57.DAT` | 23840 to 27984 |
| 22765–22767 (3 files) | `ROM/51/42.DAT` to `ROM/123/50.DAT` | 103024 to 115648 |
| 22777–22787 (11 files) | `ROM/259/94.DAT` to `ROM/338/109.DAT` | 87984 to 561120 |
| 22952–22981 (30 files) | `ROM/51/55.DAT` to `ROM/51/68.DAT` | 39360 to 42032 |
| 22983 | `ROM/51/70.DAT` | 39360 |
| 22989–22991 (3 files) | `ROM/51/76.DAT` to `ROM/123/59.DAT` | 103024 to 115648 |
| 23001–23011 (11 files) | `ROM/259/97.DAT` to `ROM/338/112.DAT` | 87984 to 561120 |
| 23176 | `ROM/51/89.DAT` | 1921856 |
| 23184–23212 (29 files) | `ROM/51/94.DAT` to `ROM/51/106.DAT` | 32208 to 50272 |
| 23215 | `ROM/51/109.DAT` | 33424 |
| 23523 | `ROM/267/0.DAT` | 81296 |
| 23679–23681 (3 files) | `ROM/263/91.DAT` to `ROM/263/93.DAT` | 79264 to 97184 |
| 23685 | `ROM/266/119.DAT` | 98784 |
| 23700 | `ROM/214/120.DAT` | 80224 |
| 24476 | `ROM/240/81.DAT` | 42432 |
| 24970 | `ROM/376/58.DAT` | 25200 |
| 24974 | `ROM/360/22.DAT` | 21920 |
| 24979 | `ROM/352/104.DAT` | 45216 |
| 24990–24994 (5 files) | `ROM/273/118.DAT` to `ROM/268/57.DAT` | 21904 to 34912 |
| 25030 | `ROM/55/30.DAT` | 14064 |
| 25623–25630 (8 files) | `ROM/273/122.DAT` to `ROM/274/1.DAT` | 23888 to 37504 |
| 25665 | `ROM/360/23.DAT` | 30928 |
| 25671–25673 (3 files) | `ROM/376/59.DAT` to `ROM/376/61.DAT` | 23840 to 28112 |
| 26165–26167 (3 files) | `ROM/56/46.DAT` to `ROM/123/68.DAT` | 131104 to 141632 |
| 26177–26187 (11 files) | `ROM/259/100.DAT` to `ROM/338/115.DAT` | 87984 to 599376 |
| 26352 | `ROM/56/59.DAT` | 2059024 |
| 26360–26388 (29 files) | `ROM/56/64.DAT` to `ROM/56/76.DAT` | 28992 to 31232 |
| 26391 | `ROM/56/79.DAT` | 29472 |
| 26699 | `ROM/267/1.DAT` | 85024 |
| 26855–26857 (3 files) | `ROM/263/94.DAT` to `ROM/263/96.DAT` | 81408 to 97024 |
| 26861 | `ROM/266/120.DAT` | 98352 |
| 26876 | `ROM/215/0.DAT` | 76720 |
| 27652 | `ROM/240/82.DAT` | 43104 |
| 28146 | `ROM/376/62.DAT` | 25200 |
| 28150 | `ROM/360/24.DAT` | 21856 |
| 28155 | `ROM/352/105.DAT` | 45216 |
| 28166–28170 (5 files) | `ROM/274/2.DAT` to `ROM/268/58.DAT` | 21840 to 34912 |
| 28206 | `ROM/60/0.DAT` | 14064 |
| 28799–28806 (8 files) | `ROM/274/6.DAT` to `ROM/274/13.DAT` | 23888 to 37184 |
| 28841 | `ROM/360/25.DAT` | 30928 |
| 28847–28849 (3 files) | `ROM/376/63.DAT` to `ROM/376/65.DAT` | 23840 to 28240 |
| 29341–29343 (3 files) | `ROM/61/13.DAT` to `ROM/123/77.DAT` | 132064 to 134288 |
| 29353–29363 (11 files) | `ROM/259/103.DAT` to `ROM/338/118.DAT` | 87984 to 593664 |
| 30727 | `ROM/123/101.DAT` | 58032 |
| 30732–30735 (4 files) | `ROM/123/105.DAT` to `ROM/145/71.DAT` | 672 to 94096 |
| 30760 | `ROM/130/56.DAT` | 26512 |
| 30769 | `ROM/62/40.DAT` | 22816 |
| 30776 | `ROM/139/39.DAT` | 22176 |
| 30781 | `ROM/139/44.DAT` | 28816 |
| 30790 | `ROM/139/52.DAT` | 24432 |
| 30824 | `ROM3/4/34.DAT` | 37424 |
| 30828 | `ROM/139/66.DAT` | 62768 |
| 30833 | `ROM/139/71.DAT` | 33632 |
| 30851 | `ROM/139/72.DAT` | 31808 |
| 30856–30861 (6 files) | `ROM3/4/35.DAT` to `ROM3/4/40.DAT` | 38384 to 57776 |
| 30870–30871 (2 files) | `ROM3/8/46.DAT` to `ROM3/8/47.DAT` | 11552 to 19168 |
| 30875 | `ROM3/8/51.DAT` | 27776 |
| 30878 | `ROM3/8/54.DAT` | 34608 |
| 30880–30883 (4 files) | `ROM3/8/56.DAT` to `ROM3/8/59.DAT` | 25904 to 65088 |
| 30888 | `ROM/156/23.DAT` | 31248 |
| 30895 | `ROM/156/43.DAT` | 76240 |
| 30899–30900 (2 files) | `ROM/62/109.DAT` to `ROM/159/23.DAT` | 31424 to 74112 |
| 30902 | `ROM/159/25.DAT` | 72144 |
| 30904 | `ROM/62/110.DAT` | 23600 |
| 30920 | `ROM/95/3.DAT` | 43488 |
| 30930 | `ROM2/19/117.DAT` | 6688 |
| 30960–30963 (4 files) | `ROM/160/27.DAT` to `ROM/160/30.DAT` | 46832 to 86288 |
| 30969–30970 (2 files) | `ROM/160/36.DAT` to `ROM/160/37.DAT` | 33984 to 35008 |
| 30973–30982 (10 files) | `ROM/165/23.DAT` to `ROM/168/73.DAT` | 47488 to 74432 |
| 30988 | `ROM/168/79.DAT` | 32016 |
| 30991–30994 (4 files) | `ROM/168/82.DAT` to `ROM/171/88.DAT` | 57120 to 71792 |
| 30996 | `ROM/171/90.DAT` | 72272 |
| 31004–31025 (22 files) | `ROM/62/113.DAT` to `ROM4/4/107.DAT` | 93824 to 1294400 |
| 32134 | `ROM/68/106.DAT` | 138032 |
| 32167 | `ROM/69/11.DAT` | 273712 |
| 32203 | `ROM/69/47.DAT` | 295024 |
| 32286 | `ROM/70/2.DAT` | 121904 |
| 32334–32336 (3 files) | `ROM/10/9.DAT` to `ROM/12/2.DAT` | 16592 to 53088 |
| 32344 | `ROM/70/57.DAT` | 252416 |
| 32454–32455 (2 files) | `ROM/71/39.DAT` to `ROM/71/40.DAT` | 256528 to 256576 |
| 32553 | `ROM/262/37.DAT` | 315712 |
| 32568 | `ROM3/4/98.DAT` | 353360 |
| 32759 | `ROM/72/114.DAT` | 225744 |
| 32781 | `ROM/73/8.DAT` | 429376 |
| 33013 | `ROM/74/107.DAT` | 166816 |
| 33015 | `ROM/74/109.DAT` | 125456 |
| 33030 | `ROM/74/124.DAT` | 156192 |
| 33042–33048 (7 files) | `ROM/75/8.DAT` to `ROM/75/14.DAT` | 43792 to 182768 |
| 33065 | `ROM/75/31.DAT` | 146688 |
| 33072–33073 (2 files) | `ROM/75/38.DAT` to `ROM/75/39.DAT` | 31792 to 46080 |
| 33081 | `ROM/75/47.DAT` | 142448 |
| 33086 | `ROM/75/52.DAT` | 34464 |
| 33091 | `ROM/75/57.DAT` | 72544 |
| 33096 | `ROM/75/62.DAT` | 74464 |
| 33101 | `ROM/75/67.DAT` | 105136 |
| 33106–33107 (2 files) | `ROM/75/72.DAT` to `ROM/75/73.DAT` | 44512 to 76672 |
| 33123–33124 (2 files) | `ROM/75/89.DAT` to `ROM/75/90.DAT` | 52880 to 91376 |
| 33126 | `ROM/75/92.DAT` | 31376 |
| 33130–33132 (3 files) | `ROM/75/96.DAT` to `ROM/75/98.DAT` | 38144 to 54496 |
| 33134–33142 (9 files) | `ROM/75/100.DAT` to `ROM/75/108.DAT` | 88624 to 106144 |
| 33149–33152 (4 files) | `ROM/75/115.DAT` to `ROM/75/118.DAT` | 121264 to 177968 |
| 33156 | `ROM/75/122.DAT` | 57408 |
| 33161 | `ROM/75/127.DAT` | 70544 |
| 33166 | `ROM/76/4.DAT` | 59648 |
| 33171 | `ROM/76/9.DAT` | 57488 |
| 33178–33179 (2 files) | `ROM/76/16.DAT` to `ROM/76/17.DAT` | 45152 to 45152 |
| 33227–33408 (182 files) | `ROM/76/29.DAT` to `ROM/76/104.DAT` | 79712 to 698288 |
| 33410 | `ROM/76/106.DAT` | 210272 |
| 33412–33482 (71 files) | `ROM/76/108.DAT` to `ROM/76/29.DAT` | 30448 to 859504 |
| 33995–34176 (182 files) | `ROM/78/35.DAT` to `ROM/78/110.DAT` | 82160 to 713520 |
| 34178 | `ROM/78/112.DAT` | 213104 |
| 34180–34250 (71 files) | `ROM/78/114.DAT` to `ROM/78/35.DAT` | 30448 to 899168 |
| 34763–34944 (182 files) | `ROM/80/31.DAT` to `ROM/80/106.DAT` | 80016 to 730384 |
| 34946 | `ROM/80/108.DAT` | 212432 |
| 34948–35018 (71 files) | `ROM/80/110.DAT` to `ROM/80/31.DAT` | 30448 to 896976 |
| 35531–35712 (182 files) | `ROM/82/30.DAT` to `ROM/82/105.DAT` | 82160 to 705120 |
| 35714 | `ROM/82/107.DAT` | 213424 |
| 35716–35786 (71 files) | `ROM/82/109.DAT` to `ROM/82/30.DAT` | 30448 to 874944 |
| 36299–36480 (182 files) | `ROM/84/26.DAT` to `ROM/84/101.DAT` | 66032 to 679376 |
| 36482 | `ROM/84/103.DAT` | 213264 |
| 36484–36554 (71 files) | `ROM/84/105.DAT` to `ROM/84/26.DAT` | 30448 to 853184 |
| 37067–37248 (182 files) | `ROM/86/22.DAT` to `ROM/86/97.DAT` | 82160 to 747648 |
| 37250 | `ROM/86/99.DAT` | 218928 |
| 37252–37322 (71 files) | `ROM/86/101.DAT` to `ROM/86/22.DAT` | 30448 to 908656 |
| 37835–38016 (182 files) | `ROM/88/18.DAT` to `ROM/88/93.DAT` | 82160 to 722752 |
| 38018 | `ROM/88/95.DAT` | 223104 |
| 38020–38090 (71 files) | `ROM/88/97.DAT` to `ROM/88/18.DAT` | 30448 to 888960 |
| 38604 | `ROM/90/15.DAT` | 446816 |
| 38700 | `ROM/90/21.DAT` | 474144 |
| 38796 | `ROM/90/27.DAT` | 525392 |
| 38892 | `ROM/90/33.DAT` | 435312 |
| 38988 | `ROM/90/39.DAT` | 436816 |
| 39084 | `ROM/90/45.DAT` | 476656 |
| 39180 | `ROM/90/51.DAT` | 557760 |
| 39275–39276 (2 files) | `ROM/90/56.DAT` to `ROM/211/25.DAT` | 244608 to 304320 |
| 39283–39290 (8 files) | `ROM/5/71.DAT` to `ROM/5/77.DAT` | 76816 to 219568 |
| 39319 | `ROM/143/68.DAT` | 173712 |
| 39321–39322 (2 files) | `ROM/334/72.DAT` to `ROM/334/73.DAT` | 116864 to 116864 |
| 39351 | `ROM/143/69.DAT` | 182800 |
| 39353–39354 (2 files) | `ROM/334/74.DAT` to `ROM/334/75.DAT` | 112864 to 112864 |
| 39383 | `ROM/143/70.DAT` | 239424 |
| 39385–39386 (2 files) | `ROM/334/76.DAT` to `ROM/334/77.DAT` | 113360 to 113360 |
| 39415 | `ROM/143/71.DAT` | 194848 |
| 39417–39418 (2 files) | `ROM/334/78.DAT` to `ROM/334/79.DAT` | 107232 to 107232 |
| 39447 | `ROM/143/72.DAT` | 241824 |
| 39449–39450 (2 files) | `ROM/334/80.DAT` to `ROM/334/81.DAT` | 75488 to 75488 |
| 39479 | `ROM/143/73.DAT` | 211408 |
| 39481–39482 (2 files) | `ROM/334/82.DAT` to `ROM/334/83.DAT` | 112832 to 112832 |
| 39511 | `ROM/143/74.DAT` | 183232 |
| 39513–39514 (2 files) | `ROM/334/84.DAT` to `ROM/334/85.DAT` | 96352 to 96352 |
| 41221 | `ROM/31/29.DAT` | 14064 |
| 41258–41259 (2 files) | `ROM/273/6.DAT` to `ROM/273/7.DAT` | 39216 to 40912 |
| 42501 | `ROM/36/5.DAT` | 14064 |
| 42538–42539 (2 files) | `ROM/274/14.DAT` to `ROM/274/15.DAT` | 39216 to 40912 |
| 43781 | `ROM/40/100.DAT` | 14064 |
| 43818–43819 (2 files) | `ROM/274/19.DAT` to `ROM/274/20.DAT` | 39216 to 40912 |
| 45061 | `ROM/45/73.DAT` | 14064 |
| 45098–45099 (2 files) | `ROM/274/24.DAT` to `ROM/274/25.DAT` | 39216 to 40912 |
| 46341 | `ROM/50/34.DAT` | 14064 |
| 46378–46379 (2 files) | `ROM/274/29.DAT` to `ROM/274/30.DAT` | 39216 to 40912 |
| 47621 | `ROM/55/30.DAT` | 14064 |
| 47658–47659 (2 files) | `ROM/274/34.DAT` to `ROM/274/35.DAT` | 39216 to 40912 |
| 48901 | `ROM/60/0.DAT` | 14064 |
| 48938–48939 (2 files) | `ROM/274/39.DAT` to `ROM/274/40.DAT` | 39216 to 40912 |
| 49391–49576 (186 files) | `ROM/118/21.DAT` to `ROM/363/35.DAT` | 16576 to 526512 |
| 49703 | `ROM2/20/23.DAT` | 122912 |
| 49798 | `ROM3/9/80.DAT` | 344784 |
| 49868 | `ROM/151/106.DAT` | 234864 |
| 49994 | `ROM/168/101.DAT` | 267280 |
| 50034 | `ROM/170/76.DAT` | 398800 |
| 50040–50041 (2 files) | `ROM/171/17.DAT` to `ROM/171/18.DAT` | 300464 to 312960 |
| 50068 | `ROM/173/63.DAT` | 305472 |
| 50103 | `ROM/175/76.DAT` | 204368 |
| 50121 | `ROM/180/82.DAT` | 400624 |
| 50129 | `ROM/180/93.DAT` | 184880 |
| 50148 | `ROM/181/31.DAT` | 172944 |
| 50160–50310 (151 files) | `ROM/159/42.DAT` to `ROM/123/6.DAT` | 16592 to 370640 |
| 50316–50349 (34 files) | `ROM/128/12.DAT` to `ROM/128/45.DAT` | 30192 to 712816 |
| 50354–50384 (31 files) | `ROM/128/50.DAT` to `ROM/130/92.DAT` | 30192 to 184688 |
| 50387–50422 (36 files) | `ROM/135/103.DAT` to `ROM/142/65.DAT` | 30192 to 158880 |
| 50428–50640 (213 files) | `ROM/136/56.DAT` to `ROM/149/103.DAT` | 480 to 336208 |
| 50642 | `ROM/149/105.DAT` | 10752 |
| 50645–50803 (159 files) | `ROM/151/31.DAT` to `ROM4/5/116.DAT` | 30400 to 563200 |
| 50806–50868 (63 files) | `ROM/258/64.DAT` to `ROM/160/47.DAT` | 44368 to 343456 |
| 50870–50885 (16 files) | `ROM/250/55.DAT` to `ROM4/7/41.DAT` | 67536 to 280688 |
| 50888–50894 (7 files) | `ROM4/7/44.DAT` to `ROM4/7/50.DAT` | 67520 to 159600 |
| 50899–50908 (10 files) | `ROM/165/47.DAT` to `ROM4/7/67.DAT` | 130208 to 186816 |
| 50911–50917 (7 files) | `ROM4/7/70.DAT` to `ROM4/7/76.DAT` | 120864 to 213120 |
| 50920–50971 (52 files) | `ROM/161/35.DAT` to `ROM/169/6.DAT` | 49424 to 367680 |
| 50974–50986 (13 files) | `ROM/169/47.DAT` to `ROM/169/62.DAT` | 73408 to 377152 |
| 50989–51003 (15 files) | `ROM/169/65.DAT` to `ROM/169/102.DAT` | 30752 to 291520 |
| 51006–51157 (152 files) | `ROM/170/15.DAT` to `ROM/262/125.DAT` | 47872 to 518944 |
| 51183–51423 (241 files) | `ROM/10/9.DAT` to `ROM/169/84.DAT` | 656 to 1570240 |
| 51425–51438 (14 files) | `ROM/169/86.DAT` to `ROM/171/14.DAT` | 8896 to 200032 |
| 51464 | `ROM/301/98.DAT` | 242928 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51502–51503 (2 files) | `ROM/184/107.DAT` to `ROM/184/108.DAT` | 88528 to 153856 |
| 51506–51508 (3 files) | `ROM/184/110.DAT` to `ROM/184/112.DAT` | 157424 to 163456 |
| 51545–51550 (6 files) | `ROM/198/29.DAT` to `ROM/259/31.DAT` | 52656 to 107696 |
| 51554–51556 (3 files) | `ROM/222/81.DAT` to `ROM/222/83.DAT` | 97552 to 144592 |
| 51608 | `ROM/226/13.DAT` | 40352 |
| 51612–51616 (5 files) | `ROM/220/13.DAT` to `ROM/220/17.DAT` | 41520 to 41520 |
| 51621 | `ROM/250/90.DAT` | 34400 |
| 51633 | `ROM/226/14.DAT` | 55552 |
| 51637–51642 (6 files) | `ROM/221/48.DAT` to `ROM/226/15.DAT` | 28464 to 173248 |
| 51645–51653 (9 files) | `ROM/75/100.DAT` to `ROM/75/108.DAT` | 88624 to 106144 |
| 51660–51663 (4 files) | `ROM/75/115.DAT` to `ROM/75/118.DAT` | 121264 to 177968 |
| 51667 | `ROM/75/122.DAT` | 57408 |
| 51672 | `ROM/75/127.DAT` | 70544 |
| 51677 | `ROM/76/4.DAT` | 59648 |
| 51682 | `ROM/76/9.DAT` | 57488 |
| 51689–51690 (2 files) | `ROM/76/16.DAT` to `ROM/76/17.DAT` | 45152 to 45152 |
| 51796–51804 (9 files) | `ROM/184/39.DAT` to `ROM4/1/109.DAT` | 86160 to 314080 |
| 51812 | `ROM4/1/117.DAT` | 456608 |
| 51820 | `ROM4/1/125.DAT` | 81536 |
| 51829–51830 (2 files) | `ROM4/2/6.DAT` to `ROM4/2/7.DAT` | 255424 to 365024 |
| 51835–51836 (2 files) | `ROM4/2/12.DAT` to `ROM4/2/13.DAT` | 297344 to 665648 |
| 51838 | `ROM4/2/15.DAT` | 214064 |
| 51840–51841 (2 files) | `ROM4/2/17.DAT` to `ROM4/2/18.DAT` | 268496 to 402128 |
| 51845–51847 (3 files) | `ROM4/2/22.DAT` to `ROM4/2/24.DAT` | 239360 to 378976 |
| 51851–51874 (24 files) | `ROM4/2/28.DAT` to `ROM4/2/51.DAT` | 37952 to 45280 |
| 51881 | `ROM4/2/58.DAT` | 367088 |
| 51884 | `ROM4/2/61.DAT` | 253440 |
| 51891–51893 (3 files) | `ROM4/2/68.DAT` to `ROM4/2/70.DAT` | 656672 to 732768 |
| 51895–51896 (2 files) | `ROM4/7/124.DAT` to `ROM4/7/125.DAT` | 1116720 to 1154656 |
| 51934–51937 (4 files) | `ROM4/8/35.DAT` to `ROM4/8/38.DAT` | 1171056 to 2013120 |
| 51959–51962 (4 files) | `ROM4/12/1.DAT` to `ROM4/12/4.DAT` | 833056 to 2106864 |
| 51972–51977 (6 files) | `ROM4/12/14.DAT` to `ROM4/12/19.DAT` | 692800 to 1407728 |
| 51999–52001 (3 files) | `ROM4/12/41.DAT` to `ROM4/12/43.DAT` | 866176 to 1153504 |
| 52015–52016 (2 files) | `ROM/301/113.DAT` to `ROM/310/36.DAT` | 819968 to 825024 |
| 52020–52023 (4 files) | `ROM4/12/59.DAT` to `ROM4/12/62.DAT` | 319104 to 1479744 |
| 52027 | `ROM/249/62.DAT` | 1607680 |
| 52033 | `ROM/258/93.DAT` | 1287344 |
| 52069–52071 (3 files) | `ROM4/12/91.DAT` to `ROM4/12/92.DAT` | 1210736 to 1628912 |
| 52076 | `ROM4/12/96.DAT` | 1580368 |
| 52079 | `ROM4/12/99.DAT` | 1012176 |
| 52082–52083 (2 files) | `ROM4/12/102.DAT` to `ROM/272/87.DAT` | 1153504 to 1193264 |
| 52085–52089 (5 files) | `ROM4/12/104.DAT` to `ROM/259/2.DAT` | 65936 to 1410848 |
| 52091–52092 (2 files) | `ROM/250/63.DAT` to `ROM/259/3.DAT` | 2052704 to 2055872 |
| 52100–52104 (5 files) | `ROM/250/64.DAT` to `ROM/286/76.DAT` | 795632 to 2275664 |
| 52107 | `ROM/262/29.DAT` | 328304 |
| 52113 | `ROM4/12/115.DAT` | 275968 |
| 52115–52120 (6 files) | `ROM/258/100.DAT` to `ROM/258/105.DAT` | 387552 to 520128 |
| 52124–52125 (2 files) | `ROM/239/127.DAT` to `ROM/240/0.DAT` | 1518976 to 4095296 |
| 52129 | `ROM4/12/122.DAT` | 1454672 |
| 52158 | `ROM4/13/2.DAT` | 1069584 |
| 52162 | `ROM4/13/6.DAT` | 805936 |
| 52164–52165 (2 files) | `ROM4/13/8.DAT` to `ROM4/13/9.DAT` | 48128 to 48768 |
| 52191 | `ROM4/13/35.DAT` | 122896 |
| 52211–52226 (16 files) | `ROM/293/50.DAT` to `ROM/293/65.DAT` | 134880 to 210400 |
| 52230 | `ROM/286/80.DAT` | 752128 |
| 52234–52235 (2 files) | `ROM/280/83.DAT` to `ROM/280/84.DAT` | 1541600 to 1541600 |
| 52267–52269 (3 files) | `ROM/280/7.DAT` to `ROM/286/105.DAT` | 642704 to 1446096 |
| 52271 | `ROM/162/110.DAT` | 572416 |
| 52276 | `ROM/162/115.DAT` | 586368 |
| 52281 | `ROM/162/120.DAT` | 634208 |
| 52286 | `ROM/162/125.DAT` | 559312 |
| 52310–52312 (3 files) | `ROM/288/71.DAT` to `ROM5/5/88.DAT` | 813696 to 813696 |
| 52319–52324 (6 files) | `ROM/207/9.DAT` to `ROM/272/89.DAT` | 685296 to 1300560 |
| 52353 | `ROM/268/11.DAT` | 4330432 |
| 52356–52358 (3 files) | `ROM/268/0.DAT` to `ROM/268/2.DAT` | 878448 to 892432 |
| 52362–52363 (2 files) | `ROM/268/6.DAT` to `ROM/268/7.DAT` | 278384 to 1187856 |
| 52367 | `ROM5/6/45.DAT` | 537216 |
| 52388–52389 (2 files) | `ROM/277/7.DAT` to `ROM/277/8.DAT` | 900832 to 925376 |
| 52391 | `ROM/277/10.DAT` | 1651680 |
| 52393–52394 (2 files) | `ROM/277/12.DAT` to `ROM/277/13.DAT` | 327808 to 393088 |
| 52397 | `ROM/267/23.DAT` | 886048 |
| 52401–52402 (2 files) | `ROM/265/109.DAT` to `ROM/265/110.DAT` | 488832 to 1189552 |
| 52405 | `ROM/263/56.DAT` | 1189216 |
| 52407 | `ROM5/6/85.DAT` | 615856 |
| 52431–52447 (17 files) | `ROM/262/110.DAT` to `ROM5/6/125.DAT` | 94864 to 1446048 |
| 52466–52467 (2 files) | `ROM5/7/16.DAT` to `ROM5/7/17.DAT` | 547968 to 1172048 |
| 52469–52470 (2 files) | `ROM/239/72.DAT` to `ROM/240/110.DAT` | 75824 to 3171424 |
| 52472 | `ROM/259/81.DAT` | 741936 |
| 52479 | `ROM5/7/29.DAT` | 568704 |
| 52483–52485 (3 files) | `ROM5/7/33.DAT` to `ROM5/7/35.DAT` | 557312 to 1621808 |
| 52490–52491 (2 files) | `ROM/280/31.DAT` to `ROM/284/14.DAT` | 884192 to 1219856 |
| 52496 | `ROM/286/110.DAT` | 884752 |
| 52500–52501 (2 files) | `ROM/258/48.DAT` to `ROM/258/49.DAT` | 549760 to 1187648 |
| 52503 | `ROM/258/51.DAT` | 400720 |
| 52505–52509 (5 files) | `ROM/250/69.DAT` to `ROM/239/35.DAT` | 452928 to 893952 |
| 52511 | `ROM/223/117.DAT` | 420160 |
| 52517–52525 (9 files) | `ROM/222/119.DAT` to `ROM5/9/36.DAT` | 91344 to 2167264 |
| 52528 | `ROM/267/86.DAT` | 1153504 |
| 52531–52532 (2 files) | `ROM5/9/42.DAT` to `ROM5/9/43.DAT` | 1471856 to 1472336 |
| 52534 | `ROM/262/30.DAT` | 393584 |
| 52536 | `ROM5/9/47.DAT` | 906720 |
| 52538–52540 (3 files) | `ROM/267/87.DAT` to `ROM/272/90.DAT` | 190464 to 742784 |
| 52551–52553 (3 files) | `ROM/191/1.DAT` to `ROM/191/3.DAT` | 391888 to 504656 |
| 52556–52557 (2 files) | `ROM/286/99.DAT` to `ROM5/8/33.DAT` | 333936 to 345296 |
| 52559–52560 (2 files) | `ROM5/8/35.DAT` to `ROM5/8/36.DAT` | 274816 to 281456 |
| 52562–52563 (2 files) | `ROM5/8/38.DAT` to `ROM5/8/39.DAT` | 270624 to 281920 |
| 52572–52573 (2 files) | `ROM5/8/48.DAT` to `ROM5/8/49.DAT` | 252608 to 293280 |
| 52575–52576 (2 files) | `ROM5/8/51.DAT` to `ROM5/8/52.DAT` | 486672 to 489968 |
| 52579–52581 (3 files) | `ROM5/8/55.DAT` to `ROM5/8/57.DAT` | 285568 to 297648 |
| 52583 | `ROM5/8/59.DAT` | 306464 |
| 52590–52595 (6 files) | `ROM/222/16.DAT` to `ROM5/8/71.DAT` | 163504 to 356288 |
| 52597–52599 (3 files) | `ROM5/8/73.DAT` to `ROM5/8/75.DAT` | 305456 to 371152 |
| 52601 | `ROM5/8/77.DAT` | 375872 |
| 52605–52617 (13 files) | `ROM5/8/81.DAT` to `ROM5/8/93.DAT` | 63728 to 189488 |
| 52620–52626 (7 files) | `ROM/250/54.DAT` to `ROM/218/92.DAT` | 60272 to 287984 |
| 52630–52632 (3 files) | `ROM5/8/106.DAT` to `ROM5/8/108.DAT` | 85232 to 396752 |
| 52634–52637 (4 files) | `ROM5/8/110.DAT` to `ROM5/8/113.DAT` | 8320 to 132288 |
| 52643 | `ROM/188/70.DAT` | 553952 |
| 52646–52653 (8 files) | `ROM6/0/12.DAT` to `ROM/224/95.DAT` | 76704 to 700144 |
| 52657 | `ROM7/0/10.DAT` | 655280 |
| 52661–52662 (2 files) | `ROM7/0/14.DAT` to `ROM/258/122.DAT` | 470848 to 4032416 |
| 52664 | `ROM8/0/1.DAT` | 190960 |
| 52671 | `ROM/241/86.DAT` | 815648 |
| 52675–52676 (2 files) | `ROM/245/35.DAT` to `ROM/245/36.DAT` | 353600 to 683712 |
| 52678–52680 (3 files) | `ROM/249/67.DAT` to `ROM/249/69.DAT` | 502976 to 1850912 |
| 52682–52684 (3 files) | `ROM/249/71.DAT` to `ROM/250/72.DAT` | 742784 to 1634848 |
| 52686–52694 (9 files) | `ROM/250/74.DAT` to `ROM/258/124.DAT` | 128912 to 2167264 |
| 52697 | `ROM/240/111.DAT` | 205568 |
| 52699 | `ROM/247/22.DAT` | 27840 |
| 52702 | `ROM/259/36.DAT` | 315920 |
| 52705–52708 (4 files) | `ROM/261/110.DAT` to `ROM/261/114.DAT` | 53904 to 138752 |
| 52710 | `ROM/263/55.DAT` | 125760 |
| 52712 | `ROM/267/58.DAT` | 197088 |
| 52715–52721 (7 files) | `ROM/288/107.DAT` to `ROM/372/19.DAT` | 25760 to 111024 |
| 52732 | `ROM/309/6.DAT` | 448736 |
| 52741–52743 (3 files) | `ROM/322/125.DAT` to `ROM/328/76.DAT` | 30512 to 118048 |
| 52751 | `ROM/338/74.DAT` | 30496 |
| 52763 | `ROM/343/14.DAT` | 698144 |
| 52766–52769 (4 files) | `ROM/351/105.DAT` to `ROM/355/11.DAT` | 30768 to 254256 |
| 52772–52774 (3 files) | `ROM/359/26.DAT` to `ROM/384/122.DAT` | 59776 to 254288 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–52797 (3 files) | `ROM9/0/28.DAT` to `ROM9/0/30.DAT` | 844384 to 844384 |
| 52800–52802 (3 files) | `ROM9/0/33.DAT` to `ROM9/0/35.DAT` | 639568 to 640016 |
| 52805–52807 (3 files) | `ROM9/0/38.DAT` to `ROM9/0/40.DAT` | 1440608 to 1443760 |
| 52810–52812 (3 files) | `ROM9/0/43.DAT` to `ROM9/0/45.DAT` | 651696 to 651696 |
| 52815–52816 (2 files) | `ROM9/0/48.DAT` to `ROM9/0/49.DAT` | 1386864 to 1390304 |
| 52820–52821 (2 files) | `ROM9/0/53.DAT` to `ROM9/0/54.DAT` | 1396736 to 1408080 |
| 52826 | `ROM9/0/59.DAT` | 564400 |
| 52830–52833 (4 files) | `ROM9/0/63.DAT` to `ROM/364/117.DAT` | 610352 to 612656 |
| 52835–52836 (2 files) | `ROM9/0/68.DAT` to `ROM9/0/69.DAT` | 414048 to 414048 |
| 52865–52867 (3 files) | `ROM/326/110.DAT` to `ROM9/0/100.DAT` | 868128 to 868400 |
| 52870 | `ROM9/0/103.DAT` | 481648 |
| 52875–52877 (3 files) | `ROM/335/60.DAT` to `ROM/335/61.DAT` | 1387584 to 1388432 |
| 52880–52882 (3 files) | `ROM/375/88.DAT` to `ROM/375/90.DAT` | 1368288 to 1368288 |
| 52890–52892 (3 files) | `ROM/310/112.DAT` to `ROM/364/119.DAT` | 989968 to 990464 |
| 52915–52917 (3 files) | `ROM9/1/20.DAT` to `ROM9/1/22.DAT` | 1835984 to 1836096 |
| 52920–52923 (4 files) | `ROM9/1/25.DAT` to `ROM9/1/28.DAT` | 42240 to 1123536 |
| 52930–52931 (2 files) | `ROM9/1/35.DAT` to `ROM9/1/36.DAT` | 2184608 to 2184608 |
| 52959 | `ROM9/1/64.DAT` | 1158912 |
| 52961 | `ROM/310/114.DAT` | 393264 |
| 52965–52970 (6 files) | `ROM9/1/70.DAT` to `ROM9/1/75.DAT` | 1162208 to 1752912 |
| 52973–52975 (3 files) | `ROM9/1/78.DAT` to `ROM9/1/80.DAT` | 1162320 to 2082064 |
| 52988–52989 (2 files) | `ROM9/1/93.DAT` to `ROM9/1/94.DAT` | 1162208 to 1380176 |
| 52997 | `ROM9/1/102.DAT` | 176864 |
| 53006 | `ROM9/1/111.DAT` | 291264 |
| 53008 | `ROM9/1/113.DAT` | 537136 |
| 53015–53016 (2 files) | `ROM9/1/120.DAT` to `ROM9/1/121.DAT` | 336352 to 462544 |
| 53018 | `ROM/311/35.DAT` | 376848 |
| 53020 | `ROM/311/36.DAT` | 600592 |
| 53023 | `ROM9/2/0.DAT` | 231040 |
| 53040 | `ROM9/2/17.DAT` | 559840 |
| 53042 | `ROM9/2/19.DAT` | 639008 |
| 53072 | `ROM9/2/49.DAT` | 170432 |
| 53075–53078 (4 files) | `ROM9/2/52.DAT` to `ROM9/2/55.DAT` | 74992 to 191728 |
| 53084 | `ROM9/2/61.DAT` | 74992 |
| 53090 | `ROM9/2/67.DAT` | 116448 |
| 53092 | `ROM9/2/69.DAT` | 10784 |
| 53100 | `ROM9/2/77.DAT` | 59584 |
| 53109–53110 (2 files) | `ROM9/2/86.DAT` to `ROM9/2/87.DAT` | 69088 to 71360 |
| 53118–53122 (5 files) | `ROM9/2/95.DAT` to `ROM9/2/99.DAT` | 110784 to 191936 |
| 53125 | `ROM9/2/102.DAT` | 110720 |
| 53128 | `ROM9/2/105.DAT` | 136544 |
| 53145–53161 (17 files) | `ROM/289/56.DAT` to `ROM/289/72.DAT` | 150144 to 1255984 |
| 53165–53166 (2 files) | `ROM/302/88.DAT` to `ROM/302/89.DAT` | 404512 to 452720 |
| 53171–53176 (6 files) | `ROM/306/51.DAT` to `ROM/309/7.DAT` | 715376 to 815648 |
| 53178–53180 (3 files) | `ROM/310/41.DAT` to `ROM/310/116.DAT` | 778160 to 2167264 |
| 53183 | `ROM/311/0.DAT` | 263408 |
| 53201–53203 (3 files) | `ROM/313/33.DAT` to `ROM/313/70.DAT` | 719632 to 1300560 |
| 53206–53207 (2 files) | `ROM/318/22.DAT` to `ROM/314/104.DAT` | 222176 to 760656 |
| 53209–53211 (3 files) | `ROM/318/23.DAT` to `ROM/320/103.DAT` | 141472 to 1126016 |
| 53213 | `ROM/325/113.DAT` | 973584 |
| 53217–53218 (2 files) | `ROM/328/85.DAT` to `ROM/328/86.DAT` | 940896 to 1219856 |
| 53227–53230 (4 files) | `ROM/335/84.DAT` to `ROM/337/35.DAT` | 978672 to 1679344 |
| 53233–53238 (6 files) | `ROM/343/16.DAT` to `ROM/345/111.DAT` | 251728 to 3687392 |
| 53242–53248 (7 files) | `ROM/349/12.DAT` to `ROM/353/112.DAT` | 393600 to 973584 |
| 53251 | `ROM/353/121.DAT` | 222176 |
| 53259 | `ROM/364/121.DAT` | 190464 |
| 55295–55296 (2 files) | `ROM/169/11.DAT` to `ROM/372/29.DAT` | 135600 to 135600 |
| 55329–55330 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55363–55364 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55397–55398 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55431–55432 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 56585–56610 (26 files) | `ROM/16/41.DAT` to `ROM/372/36.DAT` | 8416 to 254864 |
| 56614 | `ROM/371/13.DAT` | 50272 |
| 56685–56702 (18 files) | `ROM/10/9.DAT` to `ROM/173/58.DAT` | 9456 to 300832 |
| 56704–56939 (236 files) | `ROM/173/90.DAT` to `ROM/214/58.DAT` | 960 to 1349488 |
| 56947–56950 (4 files) | `ROM/180/111.DAT` to `ROM/180/114.DAT` | 31168 to 67552 |
| 56952–56954 (3 files) | `ROM/180/116.DAT` to `ROM/180/118.DAT` | 37312 to 59776 |
| 56957–56963 (7 files) | `ROM/180/121.DAT` to `ROM/180/127.DAT` | 34352 to 81424 |
| 56965 | `ROM/181/1.DAT` | 76784 |
| 56972 | `ROM/181/8.DAT` | 78176 |
| 56974–56978 (5 files) | `ROM/181/10.DAT` to `ROM/181/14.DAT` | 58368 to 88256 |
| 56997 | `ROM/191/10.DAT` | 62816 |
| 57001 | `ROM/191/14.DAT` | 68816 |
| 57003–57008 (6 files) | `ROM/191/16.DAT` to `ROM/191/21.DAT` | 43072 to 85552 |
| 57011–57012 (2 files) | `ROM/191/24.DAT` to `ROM/191/25.DAT` | 46832 to 57440 |
| 57014 | `ROM/191/27.DAT` | 68384 |
| 57019 | `ROM/191/32.DAT` | 78912 |
| 57021–57027 (7 files) | `ROM/191/34.DAT` to `ROM/191/40.DAT` | 26224 to 81824 |
| 57029–57031 (3 files) | `ROM/204/4.DAT` to `ROM/204/6.DAT` | 28592 to 62432 |
| 57035 | `ROM/204/10.DAT` | 15696 |
| 57040–57046 (7 files) | `ROM/213/35.DAT` to `ROM/213/41.DAT` | 9424 to 73760 |
| 57048 | `ROM/213/43.DAT` | 36432 |
| 57055–57057 (3 files) | `ROM/213/50.DAT` to `ROM/213/52.DAT` | 47104 to 59280 |
| 57060–57064 (5 files) | `ROM/213/55.DAT` to `ROM/213/59.DAT` | 14048 to 66896 |
| 57078 | `ROM/213/95.DAT` | 51408 |
| 57089 | `ROM/216/19.DAT` | 49360 |
| 57092 | `ROM/216/22.DAT` | 58320 |
| 57094 | `ROM/216/24.DAT` | 51536 |
| 57096 | `ROM/216/26.DAT` | 69232 |
| 57100–57105 (6 files) | `ROM/216/36.DAT` to `ROM/216/41.DAT` | 29360 to 75696 |
| 57109 | `ROM/219/116.DAT` | 17872 |
| 57113 | `ROM/219/120.DAT` | 34800 |
| 57116 | `ROM/219/123.DAT` | 19344 |
| 57121–57122 (2 files) | `ROM/220/0.DAT` to `ROM/220/88.DAT` | 21584 to 35584 |
| 57124–57127 (4 files) | `ROM/220/90.DAT` to `ROM/220/93.DAT` | 47440 to 73536 |
| 57129 | `ROM/220/95.DAT` | 59968 |
| 57133–57134 (2 files) | `ROM/220/99.DAT` to `ROM/220/100.DAT` | 67552 to 76880 |
| 57137 | `ROM/222/44.DAT` | 74704 |
| 57142 | `ROM/222/49.DAT` | 65472 |
| 57144 | `ROM/222/51.DAT` | 52496 |
| 57146–57149 (4 files) | `ROM/222/53.DAT` to `ROM/222/56.DAT` | 30624 to 66128 |
| 57152–57154 (3 files) | `ROM/222/59.DAT` to `ROM/222/61.DAT` | 36784 to 71312 |
| 57156 | `ROM/222/63.DAT` | 44448 |
| 57162 | `ROM/222/69.DAT` | 63280 |
| 57164–57172 (9 files) | `ROM/222/71.DAT` to `ROM/222/79.DAT` | 48832 to 76544 |
| 57177 | `ROM/231/57.DAT` | 37024 |
| 57185–57187 (3 files) | `ROM/240/112.DAT` to `ROM/240/114.DAT` | 49216 to 68688 |
| 57195 | `ROM/240/122.DAT` | 49936 |
| 57197 | `ROM/240/124.DAT` | 56528 |
| 57199 | `ROM/240/126.DAT` | 75008 |
| 57201 | `ROM/241/0.DAT` | 30128 |
| 57204 | `ROM/241/3.DAT` | 28432 |
| 57215–57217 (3 files) | `ROM/261/115.DAT` to `ROM/261/117.DAT` | 34304 to 45904 |
| 57415 | `ROM/182/61.DAT` | 225968 |
| 57448 | `ROM/184/69.DAT` | 294912 |
| 57470 | `ROM/185/27.DAT` | 91536 |
| 57472 | `ROM/185/40.DAT` | 247680 |
| 57481 | `ROM/185/49.DAT` | 448320 |
| 57516 | `ROM/186/63.DAT` | 337296 |
| 57527 | `ROM/186/88.DAT` | 289680 |
| 57567 | `ROM/188/13.DAT` | 160144 |
| 57573 | `ROM/188/24.DAT` | 279424 |
| 57575 | `ROM/188/26.DAT` | 238736 |
| 57597 | `ROM/188/85.DAT` | 242944 |
| 57605 | `ROM/188/93.DAT` | 169328 |
| 57610 | `ROM/188/98.DAT` | 229632 |
| 57648 | `ROM/189/8.DAT` | 351552 |
| 57667 | `ROM/195/127.DAT` | 276224 |
| 57707 | `ROM/197/12.DAT` | 211232 |
| 57713 | `ROM/197/18.DAT` | 144560 |
| 57716 | `ROM/197/21.DAT` | 275664 |
| 57750 | `ROM/197/55.DAT` | 319088 |
| 57753 | `ROM/197/58.DAT` | 294144 |
| 57760 | `ROM/197/78.DAT` | 249360 |
| 57763–57764 (2 files) | `ROM/197/81.DAT` to `ROM/197/82.DAT` | 183440 to 264688 |
| 57776 | `ROM/199/99.DAT` | 379456 |
| 57778 | `ROM/199/101.DAT` | 215664 |
| 57790 | `ROM/201/6.DAT` | 370560 |
| 57798 | `ROM/201/80.DAT` | 227568 |
| 57803 | `ROM/201/85.DAT` | 66448 |
| 57841 | `ROM/201/123.DAT` | 302656 |
| 57876 | `ROM/202/33.DAT` | 227136 |
| 57879 | `ROM/202/36.DAT` | 123824 |
| 58041–58087 (47 files) | `ROM/191/54.DAT` to `ROM/268/37.DAT` | 157520 to 286176 |
| 58425–58471 (47 files) | `ROM/192/2.DAT` to `ROM/268/38.DAT` | 161488 to 274384 |
| 58809–58855 (47 files) | `ROM/192/78.DAT` to `ROM/268/39.DAT` | 158032 to 289632 |
| 59193–59239 (47 files) | `ROM/193/26.DAT` to `ROM/268/40.DAT` | 162064 to 280512 |
| 59577–59623 (47 files) | `ROM/193/102.DAT` to `ROM/268/41.DAT` | 144272 to 267552 |
| 59961–60007 (47 files) | `ROM/194/50.DAT` to `ROM/268/42.DAT` | 160608 to 299648 |
| 60345–60391 (47 files) | `ROM/195/4.DAT` to `ROM/268/43.DAT` | 162224 to 292880 |
| 60730–60809 (80 files) | `ROM/272/91.DAT` to `ROM/200/120.DAT` | 32096 to 260544 |
| 60811–60841 (31 files) | `ROM/197/116.DAT` to `ROM/211/124.DAT` | 24688 to 477920 |
| 60843–60936 (94 files) | `ROM/213/32.DAT` to `ROM/231/76.DAT` | 23888 to 437616 |
| 60938–61238 (301 files) | `ROM/238/60.DAT` to `ROM/286/123.DAT` | 7936 to 829312 |
| 61244 | `ROM/189/46.DAT` | 292176 |
| 61254 | `ROM/189/56.DAT` | 281632 |
| 61260 | `ROM/189/62.DAT` | 301152 |
| 61264 | `ROM/189/66.DAT` | 296816 |
| 61273–61274 (2 files) | `ROM/189/75.DAT` to `ROM/189/76.DAT` | 273936 to 315296 |
| 61280 | `ROM/189/82.DAT` | 70000 |
| 61283–61284 (2 files) | `ROM/189/85.DAT` to `ROM/189/86.DAT` | 247200 to 258912 |
| 61293–61294 (2 files) | `ROM/189/95.DAT` to `ROM/189/96.DAT` | 300848 to 379040 |
| 61303–61307 (5 files) | `ROM/189/105.DAT` to `ROM/189/109.DAT` | 311360 to 551600 |
| 61451–61466 (16 files) | `ROM/199/75.DAT` to `ROM/76/29.DAT` | 82160 to 348768 |
| 61499–61514 (16 files) | `ROM/199/78.DAT` to `ROM/78/35.DAT` | 54672 to 442144 |
| 61547–61562 (16 files) | `ROM/199/37.DAT` to `ROM/80/31.DAT` | 82160 to 253248 |
| 61595–61610 (16 files) | `ROM/202/39.DAT` to `ROM/82/30.DAT` | 82160 to 280368 |
| 61643–61658 (16 files) | `ROM/199/88.DAT` to `ROM/84/26.DAT` | 82160 to 409344 |
| 61691–61706 (16 files) | `ROM/199/109.DAT` to `ROM/86/22.DAT` | 82160 to 453232 |
| 61739–61754 (16 files) | `ROM/199/79.DAT` to `ROM/88/18.DAT` | 82160 to 415968 |
| 61829 | `ROM/202/91.DAT` | 322048 |
| 61833 | `ROM/202/95.DAT` | 320176 |
| 61837 | `ROM/202/99.DAT` | 415200 |
| 61870 | `ROM/203/4.DAT` | 380416 |
| 61872 | `ROM/203/6.DAT` | 414848 |
| 61889 | `ROM/203/23.DAT` | 339408 |
| 61912–61913 (2 files) | `ROM/203/46.DAT` to `ROM/203/47.DAT` | 221296 to 423856 |
| 61915 | `ROM/203/49.DAT` | 194208 |
| 61927 | `ROM/203/61.DAT` | 134352 |
| 61955–61956 (2 files) | `ROM/204/53.DAT` to `ROM/204/54.DAT` | 293520 to 427648 |
| 61958–61959 (2 files) | `ROM/204/56.DAT` to `ROM/204/57.DAT` | 298416 to 352688 |
| 61963 | `ROM/204/78.DAT` | 196704 |
| 62027–62028 (2 files) | `ROM/212/78.DAT` to `ROM/212/79.DAT` | 157712 to 218800 |
| 62036 | `ROM/212/87.DAT` | 276464 |
| 62042 | `ROM/212/93.DAT` | 344608 |
| 62044 | `ROM/212/95.DAT` | 310768 |
| 62050 | `ROM/212/101.DAT` | 410416 |
| 62071 | `ROM/212/121.DAT` | 289616 |
| 62115 | `ROM/213/127.DAT` | 213104 |
| 62182–62183 (2 files) | `ROM/215/79.DAT` to `ROM/215/80.DAT` | 150528 to 170512 |
| 62196 | `ROM/215/93.DAT` | 228304 |
| 62200 | `ROM/215/97.DAT` | 210384 |
| 62243 | `ROM/217/41.DAT` | 293392 |
| 62271 | `ROM/218/51.DAT` | 330320 |
| 62276 | `ROM/218/56.DAT` | 278128 |
| 62303 | `ROM/218/83.DAT` | 54928 |
| 62309 | `ROM6/0/20.DAT` | 386528 |
| 62333–62334 (2 files) | `ROM/219/2.DAT` to `ROM/219/3.DAT` | 238912 to 334560 |
| 62339 | `ROM/219/8.DAT` | 226400 |
| 62355 | `ROM6/0/56.DAT` | 265312 |
| 62377–62378 (2 files) | `ROM7/0/21.DAT` to `ROM7/0/22.DAT` | 125712 to 240720 |
| 62389 | `ROM7/0/33.DAT` | 275968 |
| 62392 | `ROM/220/49.DAT` | 309664 |
| 62397 | `ROM/220/54.DAT` | 280464 |
| 62404 | `ROM/221/13.DAT` | 306224 |
| 62406 | `ROM/221/15.DAT` | 250384 |
| 62429 | `ROM/221/38.DAT` | 280272 |
| 62433 | `ROM/221/42.DAT` | 183776 |
| 62448 | `ROM/221/92.DAT` | 355744 |
| 62466 | `ROM/221/116.DAT` | 292528 |
| 62483 | `ROM/222/10.DAT` | 198032 |
| 62488–62489 (2 files) | `ROM/222/30.DAT` to `ROM/222/31.DAT` | 377632 to 432192 |
| 62498–62499 (2 files) | `ROM8/0/2.DAT` to `ROM8/0/3.DAT` | 160064 to 228240 |
| 62509–62510 (2 files) | `ROM8/0/13.DAT` to `ROM8/0/14.DAT` | 167776 to 255504 |
| 62562 | `ROM/223/30.DAT` | 198832 |
| 62596 | `ROM/224/15.DAT` | 286768 |
| 62598 | `ROM/224/17.DAT` | 258416 |
| 62601–62603 (3 files) | `ROM8/0/47.DAT` to `ROM8/0/49.DAT` | 291008 to 330832 |
| 62605 | `ROM8/0/51.DAT` | 268928 |
| 62607 | `ROM8/0/53.DAT` | 283904 |
| 62609–62611 (3 files) | `ROM8/0/55.DAT` to `ROM8/0/57.DAT` | 119920 to 310416 |
| 62634 | `ROM/224/104.DAT` | 279248 |
| 62637 | `ROM/224/107.DAT` | 253120 |
| 62639 | `ROM/224/109.DAT` | 263472 |
| 62649 | `ROM/224/125.DAT` | 226496 |
| 62669 | `ROM/226/28.DAT` | 176336 |
| 62673 | `ROM/226/42.DAT` | 255056 |
| 62680 | `ROM/226/49.DAT` | 251184 |
| 62707 | `ROM/226/77.DAT` | 257056 |
| 62709–62710 (2 files) | `ROM/226/79.DAT` to `ROM/226/80.DAT` | 156512 to 315120 |
| 62723–62725 (3 files) | `ROM/226/93.DAT` to `ROM/226/95.DAT` | 152832 to 304800 |
| 62737–62740 (4 files) | `ROM/226/107.DAT` to `ROM/226/110.DAT` | 266592 to 550720 |
| 62760 | `ROM/230/119.DAT` | 289632 |
| 62766 | `ROM/230/125.DAT` | 356880 |
| 62785 | `ROM/231/16.DAT` | 253280 |
| 62812 | `ROM/226/31.DAT` | 197808 |
| 62846–62851 (6 files) | `ROM/267/80.DAT` to `ROM/250/67.DAT` | 70128 to 100448 |
| 62870–62873 (4 files) | `ROM/245/45.DAT` to `ROM/250/68.DAT` | 70128 to 100912 |
| 62877 | `ROM/278/121.DAT` | 81872 |
| 62879 | `ROM/282/4.DAT` | 86288 |
| 62888–62889 (2 files) | `ROM/259/56.DAT` to `ROM/259/57.DAT` | 38096 to 60960 |
| 62901 | `ROM/259/69.DAT` | 65936 |
| 62903–62904 (2 files) | `ROM/264/7.DAT` to `ROM/267/29.DAT` | 114304 to 187248 |
| 62925–62939 (15 files) | `ROM/327/119.DAT` to `ROM/351/51.DAT` | 25264 to 208672 |
| 62964 | `ROM/355/30.DAT` | 318192 |
| 63434 | `ROM/267/16.DAT` | 82080 |
| 63659 | `ROM/263/98.DAT` | 17424 |
| 63667–63670 (4 files) | `ROM/266/74.DAT` to `ROM/267/30.DAT` | 20320 to 39680 |
| 63672 | `ROM/269/43.DAT` | 33264 |
| 63674–63712 (39 files) | `ROM/270/56.DAT` to `ROM/273/48.DAT` | 23760 to 38880 |
| 63720–63727 (8 files) | `ROM/279/16.DAT` to `ROM/280/53.DAT` | 21968 to 39872 |
| 63733–63734 (2 files) | `ROM/288/1.DAT` to `ROM/288/2.DAT` | 38944 to 75968 |
| 63882 | `ROM/267/17.DAT` | 84992 |
| 64107 | `ROM/263/99.DAT` | 17424 |
| 64115–64118 (4 files) | `ROM/266/75.DAT` to `ROM/267/32.DAT` | 20320 to 39680 |
| 64120 | `ROM/269/44.DAT` | 33296 |
| 64122–64160 (39 files) | `ROM/270/57.DAT` to `ROM/274/81.DAT` | 23760 to 38880 |
| 64168–64175 (8 files) | `ROM/279/25.DAT` to `ROM/280/55.DAT` | 21968 to 39872 |
| 64181–64182 (2 files) | `ROM/288/3.DAT` to `ROM/288/4.DAT` | 38944 to 75968 |
| 64330 | `ROM/267/18.DAT` | 85008 |
| 64555 | `ROM/263/100.DAT` | 17424 |
| 64563–64566 (4 files) | `ROM/266/76.DAT` to `ROM/267/34.DAT` | 20320 to 39680 |
| 64568 | `ROM/269/45.DAT` | 33296 |
| 64570–64608 (39 files) | `ROM/270/58.DAT` to `ROM/274/119.DAT` | 23760 to 38880 |
| 64616–64623 (8 files) | `ROM/279/34.DAT` to `ROM/280/57.DAT` | 21968 to 39872 |
| 64629–64630 (2 files) | `ROM/288/5.DAT` to `ROM/288/6.DAT` | 38944 to 75968 |
| 64778 | `ROM/267/19.DAT` | 84384 |
| 65003 | `ROM/263/101.DAT` | 17424 |
| 65011–65014 (4 files) | `ROM/266/77.DAT` to `ROM/267/36.DAT` | 20320 to 39680 |
| 65016 | `ROM/269/46.DAT` | 33296 |
| 65018–65056 (39 files) | `ROM/270/59.DAT` to `ROM/275/29.DAT` | 23760 to 38880 |
| 65064–65071 (8 files) | `ROM/279/43.DAT` to `ROM/280/59.DAT` | 21968 to 39872 |
| 65077–65078 (2 files) | `ROM/288/7.DAT` to `ROM/288/8.DAT` | 38944 to 75968 |
| 65226 | `ROM/267/20.DAT` | 68448 |
| 65451 | `ROM/263/102.DAT` | 17424 |
| 65459–65462 (4 files) | `ROM/266/78.DAT` to `ROM/267/38.DAT` | 20320 to 39680 |
| 65464 | `ROM/269/47.DAT` | 33296 |
| 65466–65504 (39 files) | `ROM/270/60.DAT` to `ROM/275/67.DAT` | 23760 to 38880 |
| 65512–65519 (8 files) | `ROM/279/52.DAT` to `ROM/280/61.DAT` | 21968 to 39872 |
| 65525–65526 (2 files) | `ROM/288/9.DAT` to `ROM/288/10.DAT` | 38944 to 75968 |
| 65674 | `ROM/267/21.DAT` | 86816 |
| 65899 | `ROM/263/103.DAT` | 17424 |
| 65907–65910 (4 files) | `ROM/266/79.DAT` to `ROM/267/40.DAT` | 20208 to 39680 |
| 65912 | `ROM/269/48.DAT` | 33296 |
| 65914–65952 (39 files) | `ROM/270/61.DAT` to `ROM/275/105.DAT` | 23760 to 38880 |
| 65960–65967 (8 files) | `ROM/279/61.DAT` to `ROM/280/63.DAT` | 21968 to 39872 |
| 65973–65974 (2 files) | `ROM/288/11.DAT` to `ROM/288/12.DAT` | 38944 to 75968 |
| 66122 | `ROM/267/22.DAT` | 86736 |
| 66347 | `ROM/263/104.DAT` | 17424 |
| 66355–66358 (4 files) | `ROM/266/80.DAT` to `ROM/267/42.DAT` | 20320 to 39680 |
| 66360 | `ROM/269/49.DAT` | 33296 |
| 66362–66400 (39 files) | `ROM/270/62.DAT` to `ROM/276/15.DAT` | 23760 to 38880 |
| 66408–66415 (8 files) | `ROM/279/70.DAT` to `ROM/280/65.DAT` | 21968 to 39872 |
| 66421–66422 (2 files) | `ROM/288/13.DAT` to `ROM/288/14.DAT` | 38944 to 75968 |
| 66475 | `ROM/263/105.DAT` | 17424 |
| 66483 | `ROM/266/81.DAT` | 39680 |
| 66485–66486 (2 files) | `ROM/266/104.DAT` to `ROM/267/44.DAT` | 24416 to 32384 |
| 66488 | `ROM/269/50.DAT` | 33296 |
| 66491–66492 (2 files) | `ROM/273/49.DAT` to `ROM/273/50.DAT` | 27696 to 31376 |
| 66494 | `ROM/273/51.DAT` | 23952 |
| 66498 | `ROM/273/52.DAT` | 23760 |
| 66500 | `ROM/273/53.DAT` | 28080 |
| 66503 | `ROM/273/54.DAT` | 27936 |
| 66505–66507 (3 files) | `ROM/273/55.DAT` to `ROM/273/57.DAT` | 28096 to 33280 |
| 66509–66510 (2 files) | `ROM/273/58.DAT` to `ROM/273/59.DAT` | 28352 to 31200 |
| 66512 | `ROM/273/60.DAT` | 25280 |
| 66515–66516 (2 files) | `ROM/273/61.DAT` to `ROM/273/62.DAT` | 29712 to 32416 |
| 66518–66519 (2 files) | `ROM/273/63.DAT` to `ROM/273/64.DAT` | 32480 to 34016 |
| 66521 | `ROM/273/65.DAT` | 31776 |
| 66525 | `ROM/273/66.DAT` | 26384 |
| 66527 | `ROM/273/67.DAT` | 30032 |
| 66536 | `ROM/279/76.DAT` | 26224 |
| 66538–66542 (5 files) | `ROM/279/116.DAT` to `ROM/280/66.DAT` | 21968 to 36656 |
| 66603 | `ROM/263/106.DAT` | 17424 |
| 66611 | `ROM/266/82.DAT` | 39680 |
| 66613–66614 (2 files) | `ROM/266/105.DAT` to `ROM/267/46.DAT` | 24416 to 32384 |
| 66616 | `ROM/269/51.DAT` | 33296 |
| 66619–66620 (2 files) | `ROM/276/16.DAT` to `ROM/276/17.DAT` | 27696 to 31376 |
| 66622 | `ROM/276/18.DAT` | 23952 |
| 66626 | `ROM/276/19.DAT` | 23760 |
| 66628 | `ROM/276/20.DAT` | 28080 |
| 66631 | `ROM/276/21.DAT` | 27936 |
| 66633–66635 (3 files) | `ROM/276/22.DAT` to `ROM/276/24.DAT` | 28096 to 33280 |
| 66637–66638 (2 files) | `ROM/276/25.DAT` to `ROM/276/26.DAT` | 28352 to 31200 |
| 66640 | `ROM/276/27.DAT` | 25280 |
| 66643–66644 (2 files) | `ROM/276/28.DAT` to `ROM/276/29.DAT` | 29712 to 32416 |
| 66646–66647 (2 files) | `ROM/276/30.DAT` to `ROM/276/31.DAT` | 32480 to 34016 |
| 66649 | `ROM/276/32.DAT` | 31776 |
| 66653 | `ROM/276/33.DAT` | 26384 |
| 66655 | `ROM/276/34.DAT` | 30032 |
| 66664 | `ROM/279/81.DAT` | 26224 |
| 66666–66670 (5 files) | `ROM/279/117.DAT` to `ROM/280/67.DAT` | 21968 to 36656 |
| 66731 | `ROM/263/107.DAT` | 17424 |
| 66739 | `ROM/266/83.DAT` | 39680 |
| 66741–66742 (2 files) | `ROM/266/106.DAT` to `ROM/267/48.DAT` | 24416 to 32384 |
| 66744 | `ROM/269/52.DAT` | 33296 |
| 66747–66748 (2 files) | `ROM/276/35.DAT` to `ROM/276/36.DAT` | 27696 to 31376 |
| 66750 | `ROM/276/37.DAT` | 23952 |
| 66754 | `ROM/276/38.DAT` | 23760 |
| 66756 | `ROM/276/39.DAT` | 28080 |
| 66759 | `ROM/276/40.DAT` | 27936 |
| 66761–66763 (3 files) | `ROM/276/41.DAT` to `ROM/276/43.DAT` | 28096 to 33280 |
| 66765–66766 (2 files) | `ROM/276/44.DAT` to `ROM/276/45.DAT` | 28352 to 31200 |
| 66768 | `ROM/276/46.DAT` | 25280 |
| 66771–66772 (2 files) | `ROM/276/47.DAT` to `ROM/276/48.DAT` | 29712 to 32416 |
| 66774–66775 (2 files) | `ROM/276/49.DAT` to `ROM/276/50.DAT` | 32480 to 34016 |
| 66777 | `ROM/276/51.DAT` | 31776 |
| 66781 | `ROM/276/52.DAT` | 26384 |
| 66783 | `ROM/276/53.DAT` | 30032 |
| 66792 | `ROM/279/86.DAT` | 26224 |
| 66794–66798 (5 files) | `ROM/279/118.DAT` to `ROM/280/68.DAT` | 21968 to 36656 |
| 66859 | `ROM/263/108.DAT` | 17424 |
| 66867 | `ROM/266/84.DAT` | 39680 |
| 66869–66870 (2 files) | `ROM/266/107.DAT` to `ROM/267/50.DAT` | 24416 to 32384 |
| 66872 | `ROM/269/53.DAT` | 33296 |
| 66875–66876 (2 files) | `ROM/276/54.DAT` to `ROM/276/55.DAT` | 27696 to 31376 |
| 66878 | `ROM/276/56.DAT` | 23952 |
| 66882 | `ROM/276/57.DAT` | 23760 |
| 66884 | `ROM/276/58.DAT` | 28080 |
| 66887 | `ROM/276/59.DAT` | 27936 |
| 66889–66891 (3 files) | `ROM/276/60.DAT` to `ROM/276/62.DAT` | 28096 to 33280 |
| 66893–66894 (2 files) | `ROM/276/63.DAT` to `ROM/276/64.DAT` | 28352 to 31200 |
| 66896 | `ROM/276/65.DAT` | 25280 |
| 66899–66900 (2 files) | `ROM/276/66.DAT` to `ROM/276/67.DAT` | 29712 to 32416 |
| 66902–66903 (2 files) | `ROM/276/68.DAT` to `ROM/276/69.DAT` | 32480 to 34016 |
| 66905 | `ROM/276/70.DAT` | 31776 |
| 66909 | `ROM/276/71.DAT` | 26384 |
| 66911 | `ROM/276/72.DAT` | 30032 |
| 66920 | `ROM/279/91.DAT` | 26224 |
| 66922–66926 (5 files) | `ROM/279/119.DAT` to `ROM/280/69.DAT` | 21968 to 36656 |
| 66987 | `ROM/263/109.DAT` | 17424 |
| 66995 | `ROM/266/85.DAT` | 39680 |
| 66997–66998 (2 files) | `ROM/266/108.DAT` to `ROM/267/52.DAT` | 24416 to 32384 |
| 67000 | `ROM/269/54.DAT` | 33296 |
| 67003–67004 (2 files) | `ROM/276/73.DAT` to `ROM/276/74.DAT` | 27696 to 31376 |
| 67006 | `ROM/276/75.DAT` | 23952 |
| 67010 | `ROM/276/76.DAT` | 23760 |
| 67012 | `ROM/276/77.DAT` | 28080 |
| 67015 | `ROM/276/78.DAT` | 27936 |
| 67017–67019 (3 files) | `ROM/276/79.DAT` to `ROM/276/81.DAT` | 28096 to 33280 |
| 67021–67022 (2 files) | `ROM/276/82.DAT` to `ROM/276/83.DAT` | 28352 to 31200 |
| 67024 | `ROM/276/84.DAT` | 25280 |
| 67027–67028 (2 files) | `ROM/276/85.DAT` to `ROM/276/86.DAT` | 29712 to 32416 |
| 67030–67031 (2 files) | `ROM/276/87.DAT` to `ROM/276/88.DAT` | 32480 to 34016 |
| 67033 | `ROM/276/89.DAT` | 31776 |
| 67037 | `ROM/276/90.DAT` | 26384 |
| 67039 | `ROM/276/91.DAT` | 30032 |
| 67048 | `ROM/279/96.DAT` | 26224 |
| 67050–67054 (5 files) | `ROM/279/120.DAT` to `ROM/280/70.DAT` | 21968 to 36656 |
| 67115 | `ROM/263/110.DAT` | 17424 |
| 67123 | `ROM/266/86.DAT` | 39680 |
| 67125–67126 (2 files) | `ROM/266/109.DAT` to `ROM/267/54.DAT` | 24416 to 32384 |
| 67128 | `ROM/269/55.DAT` | 33296 |
| 67131–67132 (2 files) | `ROM/276/92.DAT` to `ROM/276/93.DAT` | 27696 to 31376 |
| 67134 | `ROM/276/94.DAT` | 23952 |
| 67138 | `ROM/276/95.DAT` | 23760 |
| 67140 | `ROM/276/96.DAT` | 28080 |
| 67143 | `ROM/276/97.DAT` | 27936 |
| 67145–67147 (3 files) | `ROM/276/98.DAT` to `ROM/276/100.DAT` | 28096 to 33280 |
| 67149–67150 (2 files) | `ROM/276/101.DAT` to `ROM/276/102.DAT` | 28352 to 31200 |
| 67152 | `ROM/276/103.DAT` | 25280 |
| 67155–67156 (2 files) | `ROM/276/104.DAT` to `ROM/276/105.DAT` | 29712 to 32416 |
| 67158–67159 (2 files) | `ROM/276/106.DAT` to `ROM/276/107.DAT` | 32480 to 34016 |
| 67161 | `ROM/276/108.DAT` | 31776 |
| 67165 | `ROM/276/109.DAT` | 26384 |
| 67167 | `ROM/276/110.DAT` | 30032 |
| 67176 | `ROM/279/101.DAT` | 26224 |
| 67178–67182 (5 files) | `ROM/279/121.DAT` to `ROM/280/71.DAT` | 21968 to 36656 |
| 67243 | `ROM/263/111.DAT` | 17424 |
| 67251 | `ROM/266/87.DAT` | 39680 |
| 67253–67254 (2 files) | `ROM/266/110.DAT` to `ROM/267/56.DAT` | 24416 to 32272 |
| 67256 | `ROM/269/56.DAT` | 33296 |
| 67259–67260 (2 files) | `ROM/276/111.DAT` to `ROM/276/112.DAT` | 27696 to 31376 |
| 67262 | `ROM/276/113.DAT` | 23952 |
| 67266 | `ROM/276/114.DAT` | 23760 |
| 67268 | `ROM/276/115.DAT` | 28080 |
| 67271 | `ROM/276/116.DAT` | 27936 |
| 67273–67275 (3 files) | `ROM/276/117.DAT` to `ROM/276/119.DAT` | 28096 to 33280 |
| 67277–67278 (2 files) | `ROM/276/120.DAT` to `ROM/276/121.DAT` | 28352 to 31200 |
| 67280 | `ROM/276/122.DAT` | 25280 |
| 67283–67284 (2 files) | `ROM/276/123.DAT` to `ROM/276/124.DAT` | 29712 to 32416 |
| 67286–67287 (2 files) | `ROM/276/125.DAT` to `ROM/276/126.DAT` | 32480 to 34016 |
| 67289 | `ROM/276/127.DAT` | 31776 |
| 67293 | `ROM/277/0.DAT` | 26384 |
| 67295 | `ROM/277/1.DAT` | 30032 |
| 67304 | `ROM/279/106.DAT` | 26224 |
| 67306–67310 (5 files) | `ROM/279/122.DAT` to `ROM/280/72.DAT` | 21968 to 36656 |
| 67355–67378 (24 files) | `ROM/10/9.DAT` to `ROM/216/4.DAT` | 7504 to 803456 |
| 67380–67545 (166 files) | `ROM/217/19.DAT` to `ROM8/0/34.DAT` | 2544 to 1175568 |
| 67547–67610 (64 files) | `ROM8/0/36.DAT` to `ROM/239/63.DAT` | 5952 to 1118496 |
| 69414–69415 (2 files) | `ROM/231/41.DAT` to `ROM/231/42.DAT` | 262864 to 315376 |
| 69417 | `ROM/231/44.DAT` | 95504 |
| 69424 | `ROM/238/78.DAT` | 301776 |
| 69437–69438 (2 files) | `ROM/239/30.DAT` to `ROM/239/31.DAT` | 163744 to 387408 |
| 69452 | `ROM/240/86.DAT` | 193728 |
| 69470–69471 (2 files) | `ROM/241/74.DAT` to `ROM/241/75.DAT` | 251728 to 302912 |
| 69505–69506 (2 files) | `ROM/247/48.DAT` to `ROM/247/49.DAT` | 53744 to 295360 |
| 69518 | `ROM/250/9.DAT` | 279440 |
| 69520–69521 (2 files) | `ROM/250/11.DAT` to `ROM/250/12.DAT` | 432784 to 492160 |
| 69524–69526 (3 files) | `ROM/250/15.DAT` to `ROM/250/17.DAT` | 304512 to 409312 |
| 69533–69534 (2 files) | `ROM/254/66.DAT` to `ROM/254/67.DAT` | 255008 to 332256 |
| 69541–69542 (2 files) | `ROM/334/9.DAT` to `ROM/334/10.DAT` | 283344 to 378256 |
| 69546 | `ROM/334/14.DAT` | 263136 |
| 69548–69551 (4 files) | `ROM/334/16.DAT` to `ROM/334/19.DAT` | 286544 to 439296 |
| 69556–69557 (2 files) | `ROM/334/24.DAT` to `ROM/334/25.DAT` | 317616 to 495504 |
| 69561 | `ROM/334/29.DAT` | 252384 |
| 69563 | `ROM/334/31.DAT` | 341520 |
| 69566 | `ROM/334/34.DAT` | 388256 |
| 69569–69571 (3 files) | `ROM/334/37.DAT` to `ROM/334/39.DAT` | 305088 to 483888 |
| 69574 | `ROM/334/42.DAT` | 311712 |
| 69583 | `ROM/334/51.DAT` | 273392 |
| 69587–69588 (2 files) | `ROM/334/54.DAT` to `ROM/334/55.DAT` | 10560 to 345520 |
| 69592 | `ROM/334/59.DAT` | 369456 |
| 69594 | `ROM/334/61.DAT` | 349216 |
| 69596–69597 (2 files) | `ROM/300/95.DAT` to `ROM/300/96.DAT` | 169584 to 384656 |
| 69600–69601 (2 files) | `ROM/293/26.DAT` to `ROM/293/27.DAT` | 289312 to 362064 |
| 69605–69613 (9 files) | `ROM/293/31.DAT` to `ROM/293/39.DAT` | 178656 to 455888 |
| 69615–69618 (4 files) | `ROM/293/41.DAT` to `ROM/293/44.DAT` | 244832 to 351120 |
| 69620–69622 (3 files) | `ROM/300/99.DAT` to `ROM/300/101.DAT` | 357920 to 427792 |
| 69625 | `ROM/301/103.DAT` | 337632 |
| 69628–69631 (4 files) | `ROM/301/106.DAT` to `ROM/301/109.DAT` | 301664 to 397456 |
| 69633–69638 (6 files) | `ROM/301/111.DAT` to `ROM/301/123.DAT` | 288576 to 517520 |
| 69641–69643 (3 files) | `ROM/301/126.DAT` to `ROM/302/0.DAT` | 263264 to 338432 |
| 69645–69651 (7 files) | `ROM/302/2.DAT` to `ROM/302/8.DAT` | 298720 to 521200 |
| 69653 | `ROM/302/10.DAT` | 347168 |
| 69655–69658 (4 files) | `ROM/302/23.DAT` to `ROM/302/57.DAT` | 103056 to 445712 |
| 69664 | `ROM/302/63.DAT` | 284576 |
| 69667 | `ROM/302/108.DAT` | 276224 |
| 69669–69670 (2 files) | `ROM/302/110.DAT` to `ROM/302/111.DAT` | 207504 to 211712 |
| 69677 | `ROM/302/123.DAT` | 302928 |
| 69682 | `ROM/306/89.DAT` | 296432 |
| 69687 | `ROM/306/94.DAT` | 276944 |
| 69689 | `ROM/306/96.DAT` | 211856 |
| 69692 | `ROM/306/99.DAT` | 363440 |
| 69697 | `ROM/306/104.DAT` | 364688 |
| 69700 | `ROM/306/107.DAT` | 305696 |
| 69702–69703 (2 files) | `ROM/306/109.DAT` to `ROM/306/110.DAT` | 254064 to 383760 |
| 69710 | `ROM/307/1.DAT` | 271936 |
| 69712 | `ROM/307/3.DAT` | 394416 |
| 69715 | `ROM/307/6.DAT` | 220160 |
| 69717–69719 (3 files) | `ROM/307/8.DAT` to `ROM/307/10.DAT` | 339728 to 431248 |
| 69721–69723 (3 files) | `ROM/307/12.DAT` to `ROM/307/14.DAT` | 199552 to 376848 |
| 69727 | `ROM/307/75.DAT` | 319200 |
| 69729–69730 (2 files) | `ROM/307/77.DAT` to `ROM/307/78.DAT` | 83984 to 440960 |
| 69733 | `ROM/307/81.DAT` | 228368 |
| 69735 | `ROM/310/26.DAT` | 238192 |
| 69747–69748 (2 files) | `ROM/311/8.DAT` to `ROM/311/9.DAT` | 322304 to 357264 |
| 69755 | `ROM/311/16.DAT` | 351792 |
| 69763 | `ROM/311/24.DAT` | 153664 |
| 69790–69791 (2 files) | `ROM/311/78.DAT` to `ROM/311/79.DAT` | 435136 to 444880 |
| 69793–69794 (2 files) | `ROM/311/81.DAT` to `ROM/311/82.DAT` | 273136 to 442928 |
| 69797–69801 (5 files) | `ROM/311/85.DAT` to `ROM/311/89.DAT` | 323568 to 422816 |
| 69803 | `ROM/311/91.DAT` | 414800 |
| 69805–69808 (4 files) | `ROM/311/93.DAT` to `ROM/311/96.DAT` | 329312 to 415760 |
| 69815–69821 (7 files) | `ROM/313/39.DAT` to `ROM/314/79.DAT` | 342496 to 511248 |
| 69823–69826 (4 files) | `ROM/314/81.DAT` to `ROM/314/86.DAT` | 281968 to 449248 |
| 69828 | `ROM/314/88.DAT` | 598784 |
| 69842 | `ROM/314/126.DAT` | 347680 |
| 69850 | `ROM/315/6.DAT` | 341200 |
| 69852 | `ROM/315/8.DAT` | 318112 |
| 69855–69858 (4 files) | `ROM/315/14.DAT` to `ROM/315/17.DAT` | 283824 to 462224 |
| 69860 | `ROM/315/19.DAT` | 427568 |
| 69862 | `ROM/315/21.DAT` | 338048 |
| 69865–69866 (2 files) | `ROM/315/24.DAT` to `ROM/315/25.DAT` | 317168 to 550768 |
| 69869–69872 (4 files) | `ROM/315/28.DAT` to `ROM/315/31.DAT` | 274640 to 482016 |
| 69875–69877 (3 files) | `ROM/315/34.DAT` to `ROM/315/36.DAT` | 291264 to 415136 |
| 69879–69881 (3 files) | `ROM/315/38.DAT` to `ROM/315/40.DAT` | 378000 to 446592 |
| 69883–69886 (4 files) | `ROM/315/42.DAT` to `ROM/315/45.DAT` | 314576 to 457120 |
| 69892 | `ROM/316/1.DAT` | 328464 |
| 69894 | `ROM/316/3.DAT` | 176704 |
| 69905 | `ROM/316/14.DAT` | 284992 |
| 69908–69911 (4 files) | `ROM/316/73.DAT` to `ROM/316/76.DAT` | 293472 to 499552 |
| 69918–69924 (7 files) | `ROM/318/0.DAT` to `ROM/318/6.DAT` | 253392 to 401712 |
| 69926–69928 (3 files) | `ROM/318/8.DAT` to `ROM/318/25.DAT` | 266832 to 524560 |
| 69931–69932 (2 files) | `ROM/318/28.DAT` to `ROM/318/29.DAT` | 329872 to 516176 |
| 69934 | `ROM/318/62.DAT` | 410800 |
| 69938 | `ROM/318/66.DAT` | 479824 |
| 69941–69946 (6 files) | `ROM/318/69.DAT` to `ROM/318/74.DAT` | 313776 to 547440 |
| 69948–69949 (2 files) | `ROM/318/76.DAT` to `ROM/318/77.DAT` | 237824 to 285008 |
| 69951–69953 (3 files) | `ROM/318/79.DAT` to `ROM/318/81.DAT` | 251872 to 449072 |
| 69957–69960 (4 files) | `ROM/318/85.DAT` to `ROM/318/88.DAT` | 184848 to 480160 |
| 69962–69963 (2 files) | `ROM/318/90.DAT` to `ROM/318/91.DAT` | 290656 to 331792 |
| 69965–69967 (3 files) | `ROM/318/93.DAT` to `ROM/318/95.DAT` | 210864 to 427056 |
| 69978 | `ROM/320/41.DAT` | 418752 |
| 69981–69982 (2 files) | `ROM/320/44.DAT` to `ROM/320/45.DAT` | 300208 to 345216 |
| 69987 | `ROM/320/50.DAT` | 476816 |
| 69992–69998 (7 files) | `ROM/320/55.DAT` to `ROM/320/121.DAT` | 275472 to 472320 |
| 70001 | `ROM/320/124.DAT` | 273040 |
| 70010–70011 (2 files) | `ROM/321/5.DAT` to `ROM/321/6.DAT` | 350512 to 433008 |
| 70022 | `ROM/321/17.DAT` | 394672 |
| 70025–70026 (2 files) | `ROM/321/20.DAT` to `ROM/321/21.DAT` | 146656 to 397008 |
| 70030–70032 (3 files) | `ROM/321/25.DAT` to `ROM/321/27.DAT` | 379904 to 439296 |
| 70034–70036 (3 files) | `ROM/321/29.DAT` to `ROM/321/31.DAT` | 307792 to 351568 |
| 70039 | `ROM/321/34.DAT` | 480448 |
| 70045 | `ROM/321/40.DAT` | 253328 |
| 70068 | `ROM/322/8.DAT` | 244544 |
| 70074 | `ROM/322/14.DAT` | 452128 |
| 70084 | `ROM/322/30.DAT` | 315280 |
| 70100 | `ROM/322/46.DAT` | 351232 |
| 70103 | `ROM/322/49.DAT` | 297424 |
| 70111–70113 (3 files) | `ROM/322/57.DAT` to `ROM/322/59.DAT` | 404992 to 638976 |
| 70115–70116 (2 files) | `ROM/322/61.DAT` to `ROM/322/62.DAT` | 358944 to 496704 |
| 70118 | `ROM/322/64.DAT` | 314704 |
| 70120 | `ROM/322/66.DAT` | 317760 |
| 70124 | `ROM/322/70.DAT` | 351824 |
| 70131 | `ROM/322/77.DAT` | 380144 |
| 70133 | `ROM/322/79.DAT` | 404160 |
| 70138–70139 (2 files) | `ROM/322/84.DAT` to `ROM/322/85.DAT` | 321328 to 337104 |
| 70142–70143 (2 files) | `ROM/322/88.DAT` to `ROM/322/89.DAT` | 155312 to 464432 |
| 70147–70148 (2 files) | `ROM/322/93.DAT` to `ROM/322/94.DAT` | 171984 to 312976 |
| 70150 | `ROM/322/96.DAT` | 201056 |
| 70154 | `ROM/322/100.DAT` | 218448 |
| 70156 | `ROM/322/102.DAT` | 378048 |
| 70163–70164 (2 files) | `ROM/323/16.DAT` to `ROM/323/17.DAT` | 275312 to 385568 |
| 70169–70170 (2 files) | `ROM/323/22.DAT` to `ROM/323/23.DAT` | 239264 to 381584 |
| 70179 | `ROM/323/32.DAT` | 475408 |
| 70186 | `ROM/323/40.DAT` | 367024 |
| 70190 | `ROM/323/44.DAT` | 466720 |
| 70192–70193 (2 files) | `ROM/323/46.DAT` to `ROM/326/58.DAT` | 276896 to 351040 |
| 70198 | `ROM/332/57.DAT` | 260080 |
| 70200–70202 (3 files) | `ROM/332/59.DAT` to `ROM/332/61.DAT` | 294512 to 549120 |
| 70205–70207 (3 files) | `ROM/332/64.DAT` to `ROM/332/66.DAT` | 303008 to 419616 |
| 70212–70215 (4 files) | `ROM/332/71.DAT` to `ROM/332/74.DAT` | 427264 to 528784 |
| 70220 | `ROM/332/79.DAT` | 350064 |
| 70222–70223 (2 files) | `ROM/332/81.DAT` to `ROM/332/82.DAT` | 109488 to 430464 |
| 70227–70230 (4 files) | `ROM/332/86.DAT` to `ROM/332/89.DAT` | 207632 to 410576 |
| 70234 | `ROM/332/93.DAT` | 455824 |
| 70236 | `ROM/332/95.DAT` | 329184 |
| 70247 | `ROM/338/28.DAT` | 413216 |
| 70249–70254 (6 files) | `ROM/338/30.DAT` to `ROM/338/35.DAT` | 314304 to 587024 |
| 70257–70260 (4 files) | `ROM/338/38.DAT` to `ROM/338/41.DAT` | 248368 to 615552 |
| 70263 | `ROM/338/80.DAT` | 324480 |
| 70267 | `ROM/338/84.DAT` | 371456 |
| 70273–70276 (4 files) | `ROM/338/90.DAT` to `ROM/338/93.DAT` | 267104 to 347680 |
| 70278 | `ROM/338/95.DAT` | 118256 |
| 70286 | `ROM/341/52.DAT` | 369744 |
| 70307 | `ROM/343/24.DAT` | 344512 |
| 70309 | `ROM/343/26.DAT` | 388032 |
| 70435–70450 (16 files) | `ROM/10/9.DAT` to `ROM/239/103.DAT` | 8624 to 450864 |
| 70452–70453 (2 files) | `ROM/239/105.DAT` to `ROM/239/106.DAT` | 223648 to 223904 |
| 70455–70468 (14 files) | `ROM/239/108.DAT` to `ROM/239/121.DAT` | 27408 to 396400 |
| 70470–70579 (110 files) | `ROM/239/123.DAT` to `ROM/301/118.DAT` | 9680 to 773952 |
| 70581–70864 (284 files) | `ROM/302/12.DAT` to `ROM/348/123.DAT` | 6288 to 711520 |
| 70866–70933 (68 files) | `ROM/348/125.DAT` to `ROM/350/42.DAT` | 9552 to 736432 |
| 70935–70945 (11 files) | `ROM/350/44.DAT` to `ROM/350/55.DAT` | 37776 to 325040 |
| 70957 | `ROM/287/55.DAT` | 31632 |
| 70967 | `ROM/287/85.DAT` | 72112 |
| 70971 | `ROM/287/89.DAT` | 64208 |
| 70974–70976 (3 files) | `ROM/287/92.DAT` to `ROM/287/94.DAT` | 55760 to 75968 |
| 70980–70981 (2 files) | `ROM/287/98.DAT` to `ROM/287/99.DAT` | 45856 to 68720 |
| 70998 | `ROM/287/116.DAT` | 17088 |
| 71001–71004 (4 files) | `ROM/287/119.DAT` to `ROM/287/122.DAT` | 13984 to 63264 |
| 71007 | `ROM/302/25.DAT` | 48608 |
| 71009 | `ROM/302/27.DAT` | 20624 |
| 71013 | `ROM/302/31.DAT` | 16480 |
| 71015 | `ROM/302/33.DAT` | 18384 |
| 71028 | `ROM/313/44.DAT` | 43248 |
| 71045–71046 (2 files) | `ROM/313/61.DAT` to `ROM/313/62.DAT` | 11888 to 20816 |
| 71072–71075 (4 files) | `ROM/317/102.DAT` to `ROM/317/105.DAT` | 22752 to 38912 |
| 71079–71081 (3 files) | `ROM/317/109.DAT` to `ROM/317/111.DAT` | 19424 to 32080 |
| 71089–71090 (2 files) | `ROM/318/13.DAT` to `ROM/318/14.DAT` | 43040 to 51376 |
| 71092 | `ROM/318/16.DAT` | 56448 |
| 71095 | `ROM/318/19.DAT` | 55328 |
| 71108 | `ROM/326/9.DAT` | 63536 |
| 71115 | `ROM/326/16.DAT` | 37232 |
| 71117 | `ROM/326/18.DAT` | 36576 |
| 71122 | `ROM/326/23.DAT` | 10176 |
| 71135 | `ROM/337/83.DAT` | 22192 |
| 71137–71138 (2 files) | `ROM/342/5.DAT` to `ROM/342/6.DAT` | 9504 to 19712 |
| 71182 | `ROM/364/10.DAT` | 44880 |
| 71193 | `ROM/364/21.DAT` | 31216 |
| 71195 | `ROM/364/23.DAT` | 35376 |
| 71200–71201 (2 files) | `ROM/364/28.DAT` to `ROM/364/29.DAT` | 35360 to 38496 |
| 71235–71236 (2 files) | `ROM/370/51.DAT` to `ROM/370/52.DAT` | 22960 to 49456 |
| 71240–71241 (2 files) | `ROM/370/56.DAT` to `ROM/370/57.DAT` | 30944 to 39088 |
| 71246 | `ROM/370/62.DAT` | 18656 |
| 71567 | `ROM/326/122.DAT` | 112480 |
| 71593 | `ROM/338/123.DAT` | 122464 |
| 72591 | `ROM/313/121.DAT` | 26896 |
| 72643 | `ROM/351/125.DAT` | 42256 |
| 72661–72664 (4 files) | `ROM/381/7.DAT` to `ROM/381/14.DAT` | 54624 to 74000 |
| 72709 | `ROM/380/5.DAT` | 25440 |
| 72720–72721 (2 files) | `ROM/357/125.DAT` to `ROM/357/126.DAT` | 30368 to 37872 |
| 72734–72744 (11 files) | `ROM/360/34.DAT` to `ROM/360/44.DAT` | 20320 to 39872 |
| 73103 | `ROM/327/6.DAT` | 110000 |
| 73129 | `ROM/338/127.DAT` | 123280 |
| 74127 | `ROM/313/127.DAT` | 26896 |
| 74179 | `ROM/351/126.DAT` | 42256 |
| 74197–74200 (4 files) | `ROM/381/8.DAT` to `ROM/381/15.DAT` | 54624 to 74000 |
| 74245 | `ROM/380/7.DAT` | 25440 |
| 74256–74257 (2 files) | `ROM/357/127.DAT` to `ROM/358/0.DAT` | 30368 to 37872 |
| 74270–74280 (11 files) | `ROM/360/45.DAT` to `ROM/360/55.DAT` | 20320 to 39872 |
| 74639 | `ROM/327/18.DAT` | 115552 |
| 74665 | `ROM/339/3.DAT` | 124592 |
| 75663 | `ROM/314/5.DAT` | 26896 |
| 75715 | `ROM/351/127.DAT` | 42256 |
| 75733–75736 (4 files) | `ROM/381/9.DAT` to `ROM/381/16.DAT` | 54624 to 74000 |
| 75781 | `ROM/380/9.DAT` | 25440 |
| 75792–75793 (2 files) | `ROM/358/1.DAT` to `ROM/358/2.DAT` | 30368 to 37872 |
| 75806–75816 (11 files) | `ROM/360/56.DAT` to `ROM/360/66.DAT` | 20320 to 39872 |
| 76175 | `ROM/327/30.DAT` | 112256 |
| 76201 | `ROM/339/7.DAT` | 121680 |
| 77199 | `ROM/314/11.DAT` | 26896 |
| 77251 | `ROM/352/0.DAT` | 42256 |
| 77269–77272 (4 files) | `ROM/381/10.DAT` to `ROM/381/17.DAT` | 41616 to 74000 |
| 77317 | `ROM/380/11.DAT` | 25440 |
| 77328–77329 (2 files) | `ROM/358/3.DAT` to `ROM/358/4.DAT` | 30368 to 37872 |
| 77342–77352 (11 files) | `ROM/360/67.DAT` to `ROM/360/77.DAT` | 20320 to 39872 |
| 77711 | `ROM/327/42.DAT` | 94480 |
| 77737 | `ROM/339/11.DAT` | 107536 |
| 78735 | `ROM/314/17.DAT` | 26896 |
| 78787 | `ROM/352/1.DAT` | 42256 |
| 78805–78808 (4 files) | `ROM/381/11.DAT` to `ROM/381/18.DAT` | 54624 to 74000 |
| 78853 | `ROM/380/14.DAT` | 25440 |
| 78864–78865 (2 files) | `ROM/358/5.DAT` to `ROM/358/6.DAT` | 30368 to 37872 |
| 78878–78888 (11 files) | `ROM/360/78.DAT` to `ROM/360/88.DAT` | 20320 to 39872 |
| 79247 | `ROM/327/54.DAT` | 115776 |
| 79273 | `ROM/339/15.DAT` | 125760 |
| 80271 | `ROM/314/23.DAT` | 26896 |
| 80323 | `ROM/352/2.DAT` | 42256 |
| 80341–80344 (4 files) | `ROM/381/12.DAT` to `ROM/381/19.DAT` | 54624 to 74000 |
| 80389 | `ROM/380/16.DAT` | 25440 |
| 80400–80401 (2 files) | `ROM/358/7.DAT` to `ROM/358/8.DAT` | 30368 to 37872 |
| 80414–80424 (11 files) | `ROM/360/89.DAT` to `ROM/360/99.DAT` | 20208 to 39872 |
| 80783 | `ROM/327/66.DAT` | 117504 |
| 80809 | `ROM/339/19.DAT` | 128912 |
| 81807 | `ROM/314/29.DAT` | 26896 |
| 81859 | `ROM/352/3.DAT` | 42256 |
| 81877–81880 (4 files) | `ROM/381/13.DAT` to `ROM/381/20.DAT` | 54624 to 74000 |
| 81925 | `ROM/380/18.DAT` | 25440 |
| 81936–81937 (2 files) | `ROM/358/9.DAT` to `ROM/358/10.DAT` | 30368 to 37872 |
| 81950–81960 (11 files) | `ROM/360/100.DAT` to `ROM/360/110.DAT` | 20320 to 39872 |
| 82035 | `ROM/376/73.DAT` | 40864 |
| 82115 | `ROM/352/4.DAT` | 42256 |
| 82134 | `ROM/380/35.DAT` | 41616 |
| 82181 | `ROM/380/19.DAT` | 25440 |
| 82193 | `ROM/358/11.DAT` | 30608 |
| 82206–82207 (2 files) | `ROM/360/111.DAT` to `ROM/360/112.DAT` | 24400 to 39680 |
| 82209 | `ROM/360/113.DAT` | 30576 |
| 82213 | `ROM/360/114.DAT` | 26224 |
| 82215 | `ROM/360/115.DAT` | 21968 |
| 82291 | `ROM/376/75.DAT` | 40864 |
| 82371 | `ROM/352/5.DAT` | 42256 |
| 82390 | `ROM/380/36.DAT` | 54624 |
| 82437 | `ROM/380/20.DAT` | 25440 |
| 82449 | `ROM/358/12.DAT` | 30608 |
| 82462–82463 (2 files) | `ROM/360/116.DAT` to `ROM/360/117.DAT` | 24400 to 39680 |
| 82465 | `ROM/360/118.DAT` | 30576 |
| 82469 | `ROM/360/119.DAT` | 26224 |
| 82471 | `ROM/360/120.DAT` | 21968 |
| 82547 | `ROM/376/77.DAT` | 40864 |
| 82627 | `ROM/352/6.DAT` | 42256 |
| 82646 | `ROM/380/37.DAT` | 54624 |
| 82693 | `ROM/380/21.DAT` | 25440 |
| 82705 | `ROM/358/13.DAT` | 30608 |
| 82718–82719 (2 files) | `ROM/360/121.DAT` to `ROM/360/122.DAT` | 24400 to 39680 |
| 82721 | `ROM/360/123.DAT` | 30576 |
| 82725 | `ROM/360/124.DAT` | 26224 |
| 82727 | `ROM/360/125.DAT` | 21968 |
| 82803 | `ROM/376/79.DAT` | 40864 |
| 82883 | `ROM/352/7.DAT` | 42256 |
| 82902 | `ROM/380/38.DAT` | 54624 |
| 82949 | `ROM/380/22.DAT` | 25440 |
| 82961 | `ROM/358/14.DAT` | 30608 |
| 82974–82975 (2 files) | `ROM/360/126.DAT` to `ROM/360/127.DAT` | 24400 to 39680 |
| 82977 | `ROM/361/0.DAT` | 30576 |
| 82981 | `ROM/361/1.DAT` | 26224 |
| 82983 | `ROM/361/2.DAT` | 21968 |
| 83059 | `ROM/376/81.DAT` | 40864 |
| 83139 | `ROM/352/8.DAT` | 42256 |
| 83158 | `ROM/380/39.DAT` | 54624 |
| 83205 | `ROM/380/23.DAT` | 25440 |
| 83217 | `ROM/358/15.DAT` | 30608 |
| 83230–83231 (2 files) | `ROM/361/3.DAT` to `ROM/361/4.DAT` | 24400 to 39680 |
| 83233 | `ROM/361/5.DAT` | 30576 |
| 83237 | `ROM/361/6.DAT` | 26224 |
| 83239 | `ROM/361/7.DAT` | 21968 |
| 83315 | `ROM/376/83.DAT` | 40864 |
| 83395 | `ROM/352/9.DAT` | 42256 |
| 83414 | `ROM/380/40.DAT` | 54624 |
| 83461 | `ROM/380/24.DAT` | 25440 |
| 83473 | `ROM/358/16.DAT` | 30608 |
| 83486–83487 (2 files) | `ROM/361/8.DAT` to `ROM/361/9.DAT` | 24400 to 39680 |
| 83489 | `ROM/361/10.DAT` | 30576 |
| 83493 | `ROM/361/11.DAT` | 26224 |
| 83495 | `ROM/361/12.DAT` | 21968 |
| 83571 | `ROM/376/85.DAT` | 40864 |
| 83651 | `ROM/352/10.DAT` | 42256 |
| 83670 | `ROM/380/41.DAT` | 54624 |
| 83717 | `ROM/380/25.DAT` | 25440 |
| 83729 | `ROM/358/17.DAT` | 30608 |
| 83742–83743 (2 files) | `ROM/361/13.DAT` to `ROM/361/14.DAT` | 24400 to 39680 |
| 83745 | `ROM/361/15.DAT` | 30576 |
| 83749 | `ROM/361/16.DAT` | 26224 |
| 83751 | `ROM/361/17.DAT` | 21968 |
| 83791–83792 (2 files) | `ROM/309/10.DAT` to `ROM/306/62.DAT` | 95520 to 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
| 86792–86980 (189 files) | `ROM/278/89.DAT` to `ROM/302/122.DAT` | 20224 to 544768 |
| 86982–87011 (30 files) | `ROM/303/2.DAT` to `ROM/306/120.DAT` | 39584 to 471264 |
| 87013–87057 (45 files) | `ROM/309/12.DAT` to `ROM/318/55.DAT` | 56768 to 540672 |
| 87059–87373 (315 files) | `ROM/318/57.DAT` to `ROM/387/5.DAT` | 16576 to 718864 |
| 87825–87827 (3 files) | `ROM/293/99.DAT` to `ROM/293/101.DAT` | 314416 to 332208 |
| 87829–87831 (3 files) | `ROM/293/103.DAT` to `ROM/293/105.DAT` | 266032 to 426048 |
| 87833–87837 (5 files) | `ROM/293/107.DAT` to `ROM/293/111.DAT` | 285520 to 358816 |
| 87839–87842 (4 files) | `ROM/293/113.DAT` to `ROM/293/116.DAT` | 155504 to 426368 |
| 87844–87847 (4 files) | `ROM/293/118.DAT` to `ROM/293/121.DAT` | 165600 to 358624 |
| 87849–87851 (3 files) | `ROM/293/123.DAT` to `ROM/293/125.DAT` | 293312 to 446064 |
| 87855–87857 (3 files) | `ROM/294/1.DAT` to `ROM/294/3.DAT` | 324336 to 347760 |
| 87859–87861 (3 files) | `ROM/294/5.DAT` to `ROM/294/7.DAT` | 311424 to 427312 |
| 87865–87867 (3 files) | `ROM/294/11.DAT` to `ROM/294/13.DAT` | 297440 to 311696 |
| 87869–87871 (3 files) | `ROM/294/15.DAT` to `ROM/294/17.DAT` | 258432 to 383216 |
| 87875–87877 (3 files) | `ROM/294/21.DAT` to `ROM/294/23.DAT` | 359104 to 394992 |
| 87879–87881 (3 files) | `ROM/294/25.DAT` to `ROM/294/27.DAT` | 334528 to 490400 |
| 87885–87887 (3 files) | `ROM/294/31.DAT` to `ROM/294/33.DAT` | 397056 to 438752 |
| 87889–87891 (3 files) | `ROM/294/35.DAT` to `ROM/294/37.DAT` | 368640 to 510864 |
| 88035–88069 (35 files) | `ROM/295/53.DAT` to `ROM/295/80.DAT` | 233504 to 450704 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 99908–99913 (6 files) | `ROM/309/21.DAT` to `ROM/309/26.DAT` | 662896 to 922784 |
| 99915 | `ROM/309/28.DAT` | 586448 |
| 99920–99923 (4 files) | `ROM/309/33.DAT` to `ROM/309/36.DAT` | 865408 to 1164768 |
| 99925–99926 (2 files) | `ROM/309/38.DAT` to `ROM/309/39.DAT` | 851568 to 1003344 |
| 99928 | `ROM/309/41.DAT` | 949248 |
| 99930–99931 (2 files) | `ROM/309/43.DAT` to `ROM/309/44.DAT` | 832496 to 932496 |
| 99935–99937 (3 files) | `ROM/309/48.DAT` to `ROM/309/50.DAT` | 549552 to 1166880 |
| 99940 | `ROM/309/53.DAT` | 952704 |
| 99943–99945 (3 files) | `ROM/309/56.DAT` to `ROM/309/58.DAT` | 495712 to 768160 |
| 99947 | `ROM/309/60.DAT` | 696160 |
| 99950–99955 (6 files) | `ROM/309/63.DAT` to `ROM/309/68.DAT` | 885312 to 1155440 |
| 99957–99958 (2 files) | `ROM/309/70.DAT` to `ROM/309/71.DAT` | 811120 to 844432 |
| 99960–99961 (2 files) | `ROM/309/73.DAT` to `ROM/309/74.DAT` | 762192 to 827616 |
| 99963–99964 (2 files) | `ROM/309/76.DAT` to `ROM/309/77.DAT` | 651824 to 921392 |
| 99966–99968 (3 files) | `ROM/309/79.DAT` to `ROM/309/81.DAT` | 659600 to 960256 |
| 99970–99971 (2 files) | `ROM/309/83.DAT` to `ROM/309/84.DAT` | 750368 to 836272 |
| 99973 | `ROM/309/86.DAT` | 879584 |
| 99976 | `ROM/309/89.DAT` | 1001008 |
| 99978 | `ROM/309/91.DAT` | 956880 |
| 99980–99985 (6 files) | `ROM/309/93.DAT` to `ROM/309/98.DAT` | 712064 to 1495248 |
| 99987 | `ROM/309/100.DAT` | 759408 |
| 99992 | `ROM/309/105.DAT` | 2131392 |
| 99994–99999 (6 files) | `ROM/309/107.DAT` to `ROM/309/112.DAT` | 698416 to 1031008 |
| 100001–100003 (3 files) | `ROM/309/114.DAT` to `ROM/309/116.DAT` | 612128 to 1000128 |
| 100005 | `ROM/309/118.DAT` | 832144 |
| 100007 | `ROM/309/120.DAT` | 1362576 |
| 100010–100012 (3 files) | `ROM/309/123.DAT` to `ROM/309/125.DAT` | 981104 to 1121520 |
| 100015 | `ROM/310/0.DAT` | 1310240 |
| 100017–100019 (3 files) | `ROM/310/2.DAT` to `ROM/310/4.DAT` | 758624 to 1795408 |
| 100027–100028 (2 files) | `ROM/310/12.DAT` to `ROM/310/13.DAT` | 906400 to 1125232 |
| 100045 | `ROM/341/110.DAT` | 286416 |
| 100049 | `ROM/341/114.DAT` | 298576 |
| 100060–100061 (2 files) | `ROM/365/24.DAT` to `ROM/369/23.DAT` | 29312 to 364784 |
| 100063 | `ROM/376/6.DAT` | 474304 |
| 100066–100067 (2 files) | `ROM/364/98.DAT` to `ROM/364/66.DAT` | 330544 to 1177296 |
| 100073 | `ROM/369/24.DAT` | 520048 |
| 100078–100080 (3 files) | `ROM/369/27.DAT` to `ROM/369/60.DAT` | 224288 to 282032 |
| 100082–100083 (2 files) | `ROM/370/88.DAT` to `ROM/370/89.DAT` | 47520 to 1185232 |
| 100094 | `ROM/371/116.DAT` | 1177296 |
| 100099 | `ROM/380/3.DAT` | 1187536 |
| 101739–101821 (83 files) | `ROM/345/47.DAT` to `ROM/357/18.DAT` | 40208 to 1766560 |
| 101823 | `ROM/364/67.DAT` | 427088 |
| 101825 | `ROM/364/100.DAT` | 1648624 |
| 101827 | `ROM/369/28.DAT` | 594528 |
| 101830–101832 (3 files) | `ROM/369/61.DAT` to `ROM/370/36.DAT` | 500064 to 1211376 |
| 101835–101836 (2 files) | `ROM/370/39.DAT` to `ROM/370/123.DAT` | 1287360 to 2275664 |
| 101838–101844 (7 files) | `ROM/371/74.DAT` to `ROM/375/99.DAT` | 583072 to 2055840 |
| 101846 | `ROM/376/26.DAT` | 1120800 |
| 101848–101849 (2 files) | `ROM/370/91.DAT` to `ROM/370/92.DAT` | 1185232 to 1541680 |
| 101853–101867 (15 files) | `ROM/371/41.DAT` to `ROM/371/55.DAT` | 278400 to 696608 |
| 101869–101870 (2 files) | `ROM/371/57.DAT` to `ROM/371/117.DAT` | 427088 to 520128 |
| 101872 | `ROM/371/119.DAT` | 1648624 |
| 101877 | `ROM/372/59.DAT` | 771632 |
| 101879–101881 (3 files) | `ROM/372/98.DAT` to `ROM/97/83.DAT` | 553648 to 626320 |
| 101884–101892 (9 files) | `ROM/377/107.DAT` to `ROM/376/10.DAT` | 426704 to 1384000 |
| 101898 | `ROM/377/114.DAT` | 2489872 |
| 101901–101903 (3 files) | `ROM/380/42.DAT` to `ROM/384/106.DAT` | 46784 to 2060272 |
| 102239 | `ROM/339/41.DAT` | 288432 |
| 102241–102243 (3 files) | `ROM/339/43.DAT` to `ROM/339/45.DAT` | 246112 to 291728 |
| 102249 | `ROM/339/51.DAT` | 293616 |
| 102251–102253 (3 files) | `ROM/339/53.DAT` to `ROM/339/55.DAT` | 247648 to 311824 |
| 102259 | `ROM/339/61.DAT` | 314992 |
| 102261–102263 (3 files) | `ROM/339/63.DAT` to `ROM/339/65.DAT` | 264400 to 317344 |
| 102269 | `ROM/339/71.DAT` | 305152 |
| 102271–102273 (3 files) | `ROM/339/73.DAT` to `ROM/339/75.DAT` | 259488 to 325168 |
| 102279 | `ROM/339/81.DAT` | 286720 |
| 102281–102283 (3 files) | `ROM/339/83.DAT` to `ROM/339/85.DAT` | 228032 to 294096 |
| 102289 | `ROM/339/91.DAT` | 371088 |
| 102291–102293 (3 files) | `ROM/339/93.DAT` to `ROM/339/95.DAT` | 293344 to 382240 |
| 102299 | `ROM/339/101.DAT` | 365904 |
| 102301–102303 (3 files) | `ROM/339/103.DAT` to `ROM/339/105.DAT` | 347968 to 384784 |
| 102449–102456 (8 files) | `ROM/10/9.DAT` to `ROM/350/74.DAT` | 16592 to 295472 |
| 102458–102487 (30 files) | `ROM/350/76.DAT` to `ROM/378/108.DAT` | 5232 to 758400 |
| 102718 | `ROM/353/64.DAT` | 400176 |
| 102736 | `ROM/371/58.DAT` | 548352 |
| 102743 | `ROM/384/109.DAT` | 206624 |
| 105210 | `ROM/372/101.DAT` | 25984 |
| 105223–105224 (2 files) | `ROM/376/87.DAT` to `ROM/376/88.DAT` | 27632 to 31328 |
| 105226 | `ROM/376/89.DAT` | 23904 |
| 105230 | `ROM/376/90.DAT` | 23712 |
| 105232 | `ROM/376/91.DAT` | 28032 |
| 105510 | `ROM/372/103.DAT` | 25984 |
| 105523–105524 (2 files) | `ROM/376/92.DAT` to `ROM/376/93.DAT` | 27632 to 31328 |
| 105526 | `ROM/376/94.DAT` | 23904 |
| 105530 | `ROM/376/95.DAT` | 23712 |
| 105532 | `ROM/376/96.DAT` | 28032 |
| 105810 | `ROM/372/105.DAT` | 25984 |
| 105823–105824 (2 files) | `ROM/376/97.DAT` to `ROM/376/98.DAT` | 27632 to 31328 |
| 105826 | `ROM/376/99.DAT` | 23904 |
| 105830 | `ROM/376/100.DAT` | 23712 |
| 105832 | `ROM/376/101.DAT` | 28032 |
| 106110 | `ROM/372/107.DAT` | 25984 |
| 106123–106124 (2 files) | `ROM/376/102.DAT` to `ROM/376/103.DAT` | 27632 to 31328 |
| 106126 | `ROM/376/104.DAT` | 23904 |
| 106130 | `ROM/376/105.DAT` | 23712 |
| 106132 | `ROM/376/106.DAT` | 28032 |
| 106410 | `ROM/372/109.DAT` | 25984 |
| 106423–106424 (2 files) | `ROM/376/107.DAT` to `ROM/376/108.DAT` | 27632 to 31328 |
| 106426 | `ROM/376/109.DAT` | 23904 |
| 106430 | `ROM/376/110.DAT` | 23712 |
| 106432 | `ROM/376/111.DAT` | 28032 |
| 106710 | `ROM/372/111.DAT` | 25984 |
| 106723–106724 (2 files) | `ROM/376/112.DAT` to `ROM/376/113.DAT` | 27632 to 31328 |
| 106726 | `ROM/376/114.DAT` | 23904 |
| 106730 | `ROM/376/115.DAT` | 23712 |
| 106732 | `ROM/376/116.DAT` | 28032 |
| 107010 | `ROM/372/113.DAT` | 25984 |
| 107023–107024 (2 files) | `ROM/376/117.DAT` to `ROM/376/118.DAT` | 27632 to 31328 |
| 107026 | `ROM/376/119.DAT` | 23904 |
| 107030 | `ROM/376/120.DAT` | 23712 |
| 107032 | `ROM/376/121.DAT` | 28032 |
| 107310 | `ROM/372/115.DAT` | 25984 |
| 107323–107333 (11 files) | `ROM/376/122.DAT` to `ROM/377/4.DAT` | 23712 to 31328 |
| 107610 | `ROM/372/117.DAT` | 25984 |
| 107623–107633 (11 files) | `ROM/377/5.DAT` to `ROM/377/15.DAT` | 23712 to 31328 |
| 107910 | `ROM/372/119.DAT` | 25984 |
| 107923–107933 (11 files) | `ROM/377/16.DAT` to `ROM/377/26.DAT` | 23712 to 31328 |
| 108210 | `ROM/372/121.DAT` | 25984 |
| 108223–108233 (11 files) | `ROM/377/27.DAT` to `ROM/377/37.DAT` | 23712 to 31328 |
| 108510 | `ROM/372/123.DAT` | 25984 |
| 108523–108533 (11 files) | `ROM/377/38.DAT` to `ROM/377/48.DAT` | 23712 to 31328 |
| 108810 | `ROM/372/125.DAT` | 25984 |
| 108823–108833 (11 files) | `ROM/377/49.DAT` to `ROM/377/59.DAT` | 23712 to 31328 |
| 109103 | `ROM/371/12.DAT` | 43552 |
| 109110 | `ROM/372/127.DAT` | 25984 |
| 109123–109133 (11 files) | `ROM/377/60.DAT` to `ROM/377/70.DAT` | 23712 to 31328 |
| 109404–109405 (2 files) | `ROM/373/64.DAT` to `ROM/373/65.DAT` | 35200 to 41824 |
| 109410 | `ROM/373/70.DAT` | 34208 |
| 109435 | `ROM/373/95.DAT` | 58720 |
| 109437 | `ROM/373/97.DAT` | 26176 |
| 109439 | `ROM/373/99.DAT` | 35328 |
| 109441 | `ROM/373/101.DAT` | 56080 |

</details>
<!-- xidats:generated:end files -->
