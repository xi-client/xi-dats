# Camera keys and paths (chunk type 0x06)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1389 files under 1391 file IDs, from 23 to 109443 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 336 to 13424032 bytes |
| **Chunks** | 82902 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds camera eye positions, look-at targets, lens values, and roll.
A key is one saved camera state along a transition.
The client loads it with a resource DAT; [timeline camera commands](Chunk_07.md) start its transition.
Zone paths can use the same keys to build smooth position channels.

## Layout

All integers are little-endian; floats are IEEE 754 binary32.
Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct AttachmentHeader {
    uint32_t placement;       // +0x00
    uint32_t storedValue;     // +0x04
    uint32_t firstReference;  // +0x08
    uint32_t secondReference; // +0x0C
};
struct CameraHeader {
    AttachmentHeader attachment; // +0x00
    uint8_t keyCount;             // +0x10
    uint8_t attachmentBlend;      // +0x11
    uint16_t flags;               // +0x12
    int32_t curveMode;            // +0x14
    uint32_t curveCache;          // +0x18
    uint32_t storedTail;          // +0x1C
};
struct CameraKey {
    float eye[3];                // +0x00
    float focalLength;           // +0x0C
    float lookAt[3];             // +0x10
    float roll;                  // +0x1C
    float storedKeyframe;        // +0x20
    int16_t storedFocusNear;     // +0x24
    int16_t storedFocusFar;      // +0x26
    uint32_t storedTail[2];      // +0x28
};
#pragma pack(pop)
```

`CameraHeader` is followed by `keyCount` keys, each 48 bytes.
Every payload has length `32 + 48 * keyCount`; there is no padding tail.
Keys are evenly ordered for interpolation; the saved keyframe float does not set the spline knot positions.

## Fields

The numbers cover 82,915 chunks in 1,396 physical DAT files.
Their payloads contain 10,213,856 bytes.

### AttachmentHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `placement` | `uint32_t` | Packed placement and attachment selectors. | 23 distinct values in the files. |
| 0x04 | `storedValue` | `uint32_t` | Attachment word copied to the in-memory attachment record. It is zero in every camera. Its original purpose is not established. | `0`. |
| 0x08 | `firstReference` | `uint32_t` | First actor reference; cleared during load. | `0`. |
| 0x0C | `secondReference` | `uint32_t` | Second actor reference; cleared during load. | `0`. |

**`placement` values**

The word packs separate selectors, whose meanings are listed under Placement selectors.
For example, `337 = 0x151` selects placement 1 (first actor yaw and point) and first element 21.

| Value | Meaning | Records |
|---|---|---|
| 0 | Placement 0; first element 0; second element 0 | 82,746 |
| 1 | Placement 1; first element 0; second element 0 | 29 |
| 15 | Placement 15; first element 0; second element 0 | 1 |
| 16 | Placement 0; first element 1; second element 0 | 13 |
| 32 | Placement 0; first element 2; second element 0 | 3 |
| 33 | Placement 1; first element 2; second element 0 | 2 |
| 80 | Placement 0; first element 5; second element 0 | 1 |
| 113 | Placement 1; first element 7; second element 0 | 1 |
| 337 | Placement 1; first element 21; second element 0 | 50 |
| 353 | Placement 1; first element 22; second element 0 | 1 |
| 368 | Placement 0; first element 23; second element 0 | 6 |
| 401 | Placement 1; first element 25; second element 0 | 1 |
| 1024 | Placement 0; first element 0; second element 1 | 1 |
| 1075 | Placement 3; first element 3; second element 1 | 1 |
| 2080 | Placement 0; first element 2; second element 2 | 4 |
| 2081 | Placement 1; first element 2; second element 2 | 18 |
| 2083 | Placement 3; first element 2; second element 2 | 9 |
| 3088 | Placement 0; first element 1; second element 3 | 1 |
| 3120 | Placement 0; first element 3; second element 3 | 1 |
| 3121 | Placement 1; first element 3; second element 3 | 12 |
| 3122 | Placement 2; first element 3; second element 3 | 1 |
| 3123 | Placement 3; first element 3; second element 3 | 8 |
| 3126 | Placement 6; first element 3; second element 3 | 5 |

### CameraHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `attachment` | `AttachmentHeader` | Common actor placement descriptor. | Exactly 16 bytes; fields above. |
| 0x10 | `keyCount` | `uint8_t` | Number of stored camera states. | `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `21`, `26`, `27`, `28`, `33`, `36`, `39`, `41`, `57`, `60`; keys. |
| 0x11 | `attachmentBlend` | `uint8_t` | Blend of attachment matrix toward its current actor placement on each update; divide by 255. | `0`, `1`, `10`, `20`, `30`, `40`, `46`, `60`, `100`, `255`; 1/255 steps. |
| 0x12 | `flags` | `uint16_t` | Extra endpoint and curve-sampling controls. | Bit flags: each number is the sum of the masks of the bits that are on. See camera flag bits below. |
| 0x14 | `curveMode` | `int32_t` | Built-in easing mode 0..4; other values name a type-0x19 curve. | 11 distinct values in the files. |
| 0x18 | `curveCache` | `uint32_t` | Runtime handle for the external easing curve. | `0`. |
| 0x1C | `storedTail` | `uint32_t` | PS2 YmCamera names the corresponding trailing header word padding; it is zero in every camera. | `0`. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 1 | `0x0002` | PS2 YmCamera names this enable_auto_focus: automatic camera focus. | 11 |
| 2 | `0x0004` | PS2 YmCamera names this enable_colligion: camera collision control. | 8 |
| 3 | `0x0008` | Prepend active camera state. | 889 |
| 4 | `0x0010` | Reserve a final key; a two-key transition fills it from the target camera. | 0 |
| 5 | `0x0020` | Sample external easing curve with spline interpolation; clear uses linear interpolation. | 8 |
| 0, 6..15 | `0xFFC1` | PS2 YmCamera names bit 0 real_time_attach. Bits 6..15 have no named member in that original packed word. | 0 |

For example, `flags = 40 = 0x0008 + 0x0020` prepends the active camera state and samples an external easing curve as a spline (1 chunk).

Effective key count is stored keyCount plus one for each of bits 3 and 4.
One effective key applies immediately only when transition duration is zero.
Two effective keys interpolate directly; more than two build spline channels.

| Mode | Easing at normalized progress t | Records |
|---|---|---|
| `0` | Constant speed: t | 22,296 |
| `1` | Slow down toward the end: sin(t × π/2) | 54,577 |
| `2` | Speed up from the start: 1 − cos(t × π/2) | 879 |
| `3` | Slow at the midpoint: sin(πt)/2 through midpoint; 1 − sin(πt)/2 afterward | 8 |
| `4` | Smooth start and finish: (1 − cos(πt))/2 | 5,146 |
| `808464491` | Easing curve `k000` in a [keyframe resource](Chunk_19.md) | 2 |
| `808464761` | Easing curve `y100` in a [keyframe resource](Chunk_19.md) | 1 |
| `808530297` | Easing curve `y110` in a [keyframe resource](Chunk_19.md) | 3 |
| `808661369` | Easing curve `y130` in a [keyframe resource](Chunk_19.md) | 1 |
| `808726649` | Easing curve `y040` in a [keyframe resource](Chunk_19.md) | 1 |
| `1798385763` | Easing curve `c01k` in a [keyframe resource](Chunk_19.md) | 1 |

### CameraKey

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `eye[0]` | `float` | Eye position in attachment space. | -4297.93 to 5086.16 world units; 140,344 distinct values. |
| 0x04 | `eye[1]` | `float` | Eye position in attachment space. | -1203.96 to 524.909 world units; 127,856 distinct values. |
| 0x08 | `eye[2]` | `float` | Eye position in attachment space. | -2282.48 to 2225.38 world units; 140,263 distinct values. |
| 0x0C | `focalLength` | `float` | Projection focal length; vertical field of view is `2 * atan2(192, focalLength)` radians. | 6.75453 to 11000.3 projection units, with a reference half-height of 192; 64,345 distinct values. |
| 0x10 | `lookAt[0]` | `float` | Look-at target in attachment space. | -4199.86 to 5091.93 world units; 118,482 distinct values. |
| 0x14 | `lookAt[1]` | `float` | Look-at target in attachment space. | -1201.4 to 523.455 world units; 109,740 distinct values. |
| 0x18 | `lookAt[2]` | `float` | Look-at target in attachment space. | -2267.72 to 2218.21 world units; 118,492 distinct values. |
| 0x1C | `roll` | `float` | Camera roll around view direction. | -3.11713 to 3.13986 radians; 7,208 distinct values. |
| 0x20 | `storedKeyframe` | `float` | PS2 YmCameraKey names this keyframe: the saved position of the key in the camera sequence. Current interpolation uses key order. | 0 to 1 normalized value; 352 distinct values. |
| 0x24 | `storedFocusNear` | `int16_t` | PS2 YmCameraKey names this focus_near: a saved near-focus setting. | `-29559`, `-29173`, `-24446`, `-24309`, `-21886`, `-19070`, `-17524`, `-15230`, `-15221`, `-14197`, `-13678`, `-13432`, `-13182`, `-13107`, `-9854`, `-8045`, `-6270`, `-4725`, `-3966`, `-3436`, `-2930`, `-1653`, `-2`, `0`, `41`, `4142`, `7159`, `7422`, `8300`, `10504`, `11147`, `12555`, `12850`, `13088`, `13107`, `16513`, `17163`, `21326`, `26499`, `26755`, `27258`, `27648`, `28547`, `30065`; integer. |
| 0x26 | `storedFocusFar` | `int16_t` | PS2 YmCameraKey names this focus_far: a saved far-focus setting. | `-32701`, `-32653`, `-30057`, `-29309`, `-29134`, `-23934`, `-21630`, `-19070`, `-16384`, `-15998`, `-15745`, `-15731`, `-14462`, `-13421`, `-6767`, `-6014`, `-5502`, `-3189`, `0`, `1`, `2`, `4`, `6`, `11`, `16`, `54`, `8224`, `15692`, `15890`, `16256`, `16720`, `16723`, `16816`, `17539`, `19240`, `22659`, `26007`, `29541`; integer. |
| 0x28 | `storedTail[0]` | `uint32_t` | PS2 YmCameraKey names these bytes padding; they finish the 48-byte key record. | `0`, `20`, `116`, `17025`, `18049`, `28380176`, `29746560`, `29746752`, `30800304`, `33863072`, `33863264`, `33863456`, `33863648`, `33863840`, `35686240`, `1047912972`, `1065353216`, `1074035416`, `1082212481`, `1099021698`, `1099025538`, `1137180672`, `1137213440`, `1140293632`, `1141637120`, `1142947840`, `1145569280`, `1146880000`, `1149370368`, `1149462403`, `1157476352`, `1182913166`, `1317231489`, `1361072962`, `1600282996`, `1771195274`, `1851880053`, `2123875458`, `2148732687`, `2150708552`, `2195625965`, `2325203848`, `2474871171`, `2643345537`, `3211607800`, `3263341698`, `3273654272`, `3278897139`, `3284664320`, `3291972417`, `3293540388`, `3295521810`, `3314403714`, `3330468226`, `3380791959`, `3431135378`; word. |
| 0x2C | `storedTail[1]` | `uint32_t` | PS2 YmCameraKey names these bytes padding; they finish the 48-byte key record. | `0`, `1`, `42129`, `1048577`, `2715492`, `26797184`, `30781168`, `33735056`, `33850224`, `33863008`, `33863152`, `33863200`, `33863344`, `33863392`, `33863584`, `33863776`, `33864144`, `538997345`, `1008981770`, `1053796186`, `1065353216`, `1082220161`, `1135542272`, `1137213440`, `1138835456`, `1166106765`, `1182913166`, `1317231489`, `1936029041`, `1953719669`, `1988212098`, `2021867649`, `2090184843`, `2147483648`, `2151372399`, `2155449252`, `2155830107`, `2191299020`, `2323871875`, `2474859139`, `2726475138`, `2760024706`, `3296882575`, `3296903554`, `3363982227`, `4069802113`; word. |

All camera floats are finite; no NaN or infinity occurs.

### Placement selectors

Placement word bits 0..3 select a placement mode; bit 16 extends that mode by 16.
Bits 4..9 select the first actor element; bit 18 extends that selector by 64.
Bits 10..15 select the second actor element.
Bits 20..23 and 24..27 hold first and second scale selectors; camera placement does not use them.
Bit 19 is an additional selector flag.
Bits 17 and 28..31 retain the destination attachment state when descriptors merge.

| Value | Meaning | Records |
|---|---|---|
| 0 | Identity transform. | 82,776 |
| 1 | First actor yaw and selected point. | 114 |
| 2 | Second actor yaw and selected point. | 1 |
| 3 | Look from first selected point to second. | 18 |
| 4 | First actor yaw at second selected point. | 0 |
| 5 | Second actor yaw at first selected point. | 0 |
| 6 | Look from second selected point to first. | 5 |
| 7 | View rotation at first selected point. | 0 |
| 8 | View rotation at second selected point. | 0 |
| 9 | First actor selected element matrix. | 0 |
| 10 | Second actor selected element matrix. | 0 |
| 11 | First element yaw at first selected point. | 0 |
| 12 | Second element yaw at second selected point. | 0 |
| 13 | First-to-second look transform with alternate orientation. | 0 |
| 14 | Main background-light position. | 0 |
| 15 | Secondary background-light position. | 1 |
| 16 | Look between two points on first actor. | 0 |
| 17 | Look between two points on second actor. | 0 |
| 18 | Look from second selected point to first. | 0 |
| 19 | Second actor point 2 with Y offset 0.18. | 0 |
| 20 | Zone map transform. | 0 |
| 21 | Zone map rotation without translation. | 0 |
| 22 | Mode 3 using first actor target as second actor. | 0 |
| 23 | Mode 4 using first actor target as second actor. | 0 |
| 24 | Mode 5 using first actor target as second actor. | 0 |
| 25 | Mode 6 using first actor target as second actor. | 0 |
| 26 | Mode 13 using first actor target as second actor. | 0 |
| 27 | Mode 18 using first actor target as second actor. | 0 |
| 28..31 | Identity transform. | 0 |

| Selector part | Bits | Values in the files (records) |
|---|---|---|
| First element | 4..9 | `0` (82,777), `1` (14), `2` (36), `3` (28), `5` (1), `7` (1), `21` (50), `22` (1), `23` (6), `25` (1) |
| Second element | 10..15 | `0` (82,854), `1` (2), `2` (31), `3` (28) |
| First scale | 20..23 | `0` (82,915) |
| Second scale | 24..27 | `0` (82,915) |

| Element selector | Meaning | First selector records | Second selector records |
|---|---|---|---|
| 0 | Numbered skeleton element 0 | 82,777 | 82,854 |
| 1 | Numbered skeleton element 1 | 14 | 2 |
| 2 | Numbered skeleton element 2 | 36 | 31 |
| 3 | Numbered skeleton element 3 | 28 | 28 |
| 5 | Numbered skeleton element 5 | 1 | 0 |
| 7 | Numbered skeleton element 7 | 1 | 0 |
| 21 | Numbered skeleton element 21 | 50 | 0 |
| 22 | Numbered skeleton element 22 | 1 | 0 |
| 23 | Numbered skeleton element 23 | 6 | 0 |
| 25 | Numbered skeleton element 25 | 1 | 0 |
| 48 | Terrain surface beneath element 0 | 0 | 0 |
| 49 | Nearest of elements 13–20 to the other actor | 0 | 0 |
| 50 | Nearest of elements 13–20 to the other actor | 0 | 0 |
| 51 | Nearest of elements 13–20 to the camera eye | 0 | 0 |
| 52 | Footstep effect position | 0 | 0 |
| 53 | Current actor position | 0 | 0 |
| 54 | Skeleton element 126 | 0 | 0 |
| 55 | Skeleton element 127 | 0 | 0 |
| 56 | Skeleton element 102 | 0 | 0 |
| 57 | Skeleton element 103 | 0 | 0 |
| 58 | Skeleton element 104 | 0 | 0 |
| 59 | Skeleton element 105 | 0 | 0 |
| 60 | Skeleton element 106 | 0 | 0 |
| Other values 0–127 | Numbered skeleton element; second selector is limited to 0–63 | 0 | 0 |

Element numbers index the actor’s [skeleton](Chunk_29.md), rather than a global list of body-part names.

Scale selectors and the preserved selector flags are zero in these camera files.
Camera placement does not apply scale selectors.

| Scale selector | Meaning for cameras | First selector records | Second selector records |
|---|---|---|---|
| 0 | No camera scaling: placement builds position and rotation without applying either scale selector. | 82915 | 82915 |
| 1–15 | No camera scaling: placement builds position and rotation without applying either scale selector. | 0 | 0 |
Selector bit 19 is copied when attachments merge; it has no separate use in camera placement.

## Reading it

1. Read the attachment descriptor and 16-byte camera header.
2. Read keyCount records from payload offset 32, with a 48-byte stride.
3. Keep the saved tail fields when editing.
4. Build eye, look-at, and lens/roll channels using key order and the endpoint flags.

```python
import struct
import sys

def chunks(path, wanted):
    data = open(path, 'rb').read()
    pos = 0
    while pos < len(data):
        word = struct.unpack_from('<I', data, pos + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        assert size >= 16 and pos + size <= len(data)
        if word & 127 == wanted:
            yield data[pos + 16:pos + size]
        pos += size

for b in chunks(sys.argv[1], 6):
    n, blend, flags, mode = struct.unpack_from('<BBHi', b, 16)
    assert len(b) == 32 + 48*n
    print('keys', n, 'blend', blend / 255, 'flags', flags, 'mode', mode)
    for i in range(n):
        print(i, struct.unpack_from('<9fhhII', b, 32 + 48*i))
```

## Not known yet

PS2 YmCamera names flag bit 1 enable_auto_focus and bit 2 enable_colligion. These are automatic-focus and camera-collision controls in the original layout. Current camera interpolation tests neither control.
PS2 YmCameraKey names the fields keyframe, focus_near, focus_far, and padding. Keyframe stores the key position; the two focus fields store near and far focus settings. Current interpolation uses key order and the first eight floats of each key.
PS2 YmAttachData places bit 19 in sub_attach_point, its four-bit secondary attachment-point selector. Current placement copies this bit when merging descriptors; its effect beyond that original name is not established.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates type-0x06 camera resource. |
| `0x1003CB30` | Copies attachment descriptor, camera header, and all keys. |
| `0x1003C8A0` | Starts a timed transition or applies a single effective key. |
| `0x1003C970` | Reads first key and transforms eye/look-at through attachment placement. |
| `0x1003CC80` | Builds two-key interpolation data or a multi-key path. |
| `0x10055880` | Builds XYZ and lens/roll spline channels from stored keys. |
| `0x1003D0B0` | Evaluates built-in easing modes 0..4. |
| `0x1003D160` | Looks up external curve by mode and samples it linearly or as a spline. |
| `0x1003D220` | Advances transition and blends attachment placement using attachmentBlend. |
| `0x1003C740` | Merges packed placement selectors. |
| `0x1003BE10` | Builds placement matrix from the camera attachment selector. |
| `0x1003BA20` | Resolves element selector positions. |
| `0x1003BD90` | Resolves element selector matrices. |
| `0x10055140` | Builds zone path channels from camera keys. |
| `0x10015490` | Converts focal length to projection field of view. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 23–26 (4 files) | `ROM/0/23.DAT` to `ROM/0/26.DAT` | 3392 to 73872 |
| 101 | `ROM3/0/0.DAT` | 6384496 |
| 103 | `ROM3/0/2.DAT` | 8606624 |
| 146–147 (2 files) | `ROM4/0/0.DAT` to `ROM4/0/1.DAT` | 7350544 to 7400752 |
| 158–160 (3 files) | `ROM4/0/11.DAT` to `ROM4/0/13.DAT` | 6995904 to 8017104 |
| 270 | `ROM2/0/12.DAT` | 4051136 |
| 320–328 (9 files) | `ROM/1/24.DAT` to `ROM/1/30.DAT` | 4575664 to 7085616 |
| 616–617 (2 files) | `ROM2/15/122.DAT` to `ROM2/15/123.DAT` | 5357184 to 5832000 |
| 619 | `ROM2/16/2.DAT` | 7184656 |
| 13929 | `ROM/263/84.DAT` | 82176 |
| 30704–30734 (31 files) | `ROM/61/111.DAT` to `ROM/123/107.DAT` | 624 to 94096 |
| 30736–30745 (10 files) | `ROM/149/97.DAT` to `ROM/62/16.DAT` | 6288 to 70176 |
| 30748 | `ROM/62/19.DAT` | 10496 |
| 30750–30760 (11 files) | `ROM/62/21.DAT` to `ROM/130/56.DAT` | 1632 to 32432 |
| 30763 | `ROM2/14/97.DAT` | 11680 |
| 30765–30794 (30 files) | `ROM3/4/21.DAT` to `ROM/62/65.DAT` | 2832 to 39616 |
| 30796–30798 (3 files) | `ROM/62/67.DAT` to `ROM/62/69.DAT` | 3376 to 30320 |
| 30800 | `ROM/62/71.DAT` | 864 |
| 30802–30803 (2 files) | `ROM/62/73.DAT` to `ROM/139/56.DAT` | 336 to 13520 |
| 30805–30825 (21 files) | `ROM/139/57.DAT` to `ROM/139/63.DAT` | 2480 to 47472 |
| 30827–30828 (2 files) | `ROM/139/65.DAT` to `ROM/139/66.DAT` | 21104 to 62768 |
| 30830–30861 (32 files) | `ROM/139/68.DAT` to `ROM3/4/40.DAT` | 5424 to 57776 |
| 30864–30873 (10 files) | `ROM3/4/43.DAT` to `ROM3/8/49.DAT` | 4656 to 40320 |
| 30875–30889 (15 files) | `ROM3/8/51.DAT` to `ROM/156/24.DAT` | 4464 to 65088 |
| 30891–30904 (14 files) | `ROM/62/105.DAT` to `ROM/62/110.DAT` | 5760 to 76240 |
| 30906–30924 (19 files) | `ROM/62/112.DAT` to `ROM2/19/111.DAT` | 3264 to 45264 |
| 30926–30927 (2 files) | `ROM2/19/113.DAT` to `ROM2/19/114.DAT` | 8496 to 17584 |
| 30930–30964 (35 files) | `ROM2/19/117.DAT` to `ROM/160/31.DAT` | 576 to 86288 |
| 30966–30971 (6 files) | `ROM/160/33.DAT` to `ROM/160/38.DAT` | 28368 to 47376 |
| 30973–31003 (31 files) | `ROM/165/23.DAT` to `ROM/180/91.DAT` | 5712 to 74432 |
| 50785 | `ROM/159/112.DAT` | 376384 |
| 51146 | `ROM7/0/0.DAT` | 234128 |
| 51149 | `ROM7/0/3.DAT` | 83088 |
| 51152 | `ROM7/0/6.DAT` | 180208 |
| 51252 | `ROM3/9/4.DAT` | 601136 |
| 51263–51264 (2 files) | `ROM3/9/15.DAT` to `ROM3/9/16.DAT` | 94752 to 95072 |
| 52484–52485 (2 files) | `ROM5/7/34.DAT` to `ROM5/7/35.DAT` | 1518208 to 1621808 |
| 52646 | `ROM6/0/12.DAT` | 369152 |
| 52661 | `ROM7/0/14.DAT` | 470848 |
| 52705 | `ROM/261/110.DAT` | 138752 |
| 53120 | `ROM9/2/97.DAT` | 122240 |
| 53128 | `ROM9/2/105.DAT` | 136544 |
| 53227 | `ROM/335/84.DAT` | 1679344 |
| 53233 | `ROM/343/16.DAT` | 1678560 |
| 53245 | `ROM/353/3.DAT` | 471744 |
| 56775 | `ROM/186/74.DAT` | 320880 |
| 56779–56781 (3 files) | `ROM/186/94.DAT` to `ROM/186/106.DAT` | 87248 to 318128 |
| 56828 | `ROM/188/63.DAT` | 9776 |
| 56843 | `ROM/197/69.DAT` | 140560 |
| 56882 | `ROM/211/16.DAT` | 158448 |
| 56884 | `ROM/211/17.DAT` | 78912 |
| 56889 | `ROM/211/33.DAT` | 266048 |
| 56891 | `ROM/211/109.DAT` | 735104 |
| 56898–56899 (2 files) | `ROM/211/116.DAT` to `ROM/211/117.DAT` | 74320 to 140544 |
| 56901–56903 (3 files) | `ROM/211/119.DAT` to `ROM/211/121.DAT` | 130464 to 577840 |
| 56906–56907 (2 files) | `ROM/212/24.DAT` to `ROM/212/25.DAT` | 9504 to 231632 |
| 56917–56918 (2 files) | `ROM/213/26.DAT` to `ROM/213/29.DAT` | 16096 to 403664 |
| 56923 | `ROM/213/89.DAT` | 734272 |
| 56929 | `ROM/214/11.DAT` | 175264 |
| 56936 | `ROM/214/55.DAT` | 324544 |
| 56941–56942 (2 files) | `ROM/180/105.DAT` to `ROM/180/106.DAT` | 7680 to 71856 |
| 56946–56967 (22 files) | `ROM/180/110.DAT` to `ROM/181/3.DAT` | 7968 to 81424 |
| 56972–56979 (8 files) | `ROM/181/8.DAT` to `ROM/181/15.DAT` | 4896 to 88256 |
| 56982–56985 (4 files) | `ROM/181/18.DAT` to `ROM/185/36.DAT` | 25504 to 63408 |
| 56989–57014 (26 files) | `ROM/186/67.DAT` to `ROM/191/27.DAT` | 7808 to 85552 |
| 57018–57031 (14 files) | `ROM/191/31.DAT` to `ROM/204/6.DAT` | 26224 to 81824 |
| 57035–57037 (3 files) | `ROM/204/10.DAT` to `ROM/204/12.DAT` | 15696 to 26208 |
| 57039–57048 (10 files) | `ROM/204/14.DAT` to `ROM/213/43.DAT` | 1008 to 73760 |
| 57055–57064 (10 files) | `ROM/213/50.DAT` to `ROM/213/59.DAT` | 7296 to 66896 |
| 57075–57082 (8 files) | `ROM/213/92.DAT` to `ROM/216/12.DAT` | 23312 to 51408 |
| 57088–57098 (11 files) | `ROM/216/18.DAT` to `ROM/216/28.DAT` | 10080 to 72800 |
| 57100–57111 (12 files) | `ROM/216/36.DAT` to `ROM/219/118.DAT` | 6592 to 75696 |
| 57113–57119 (7 files) | `ROM/219/120.DAT` to `ROM/219/126.DAT` | 10800 to 34800 |
| 57121–57140 (20 files) | `ROM/220/0.DAT` to `ROM/222/47.DAT` | 1200 to 76880 |
| 57142–57175 (34 files) | `ROM/222/49.DAT` to `ROM/231/55.DAT` | 20688 to 76544 |
| 57177–57204 (28 files) | `ROM/231/57.DAT` to `ROM/241/3.DAT` | 7968 to 75008 |
| 57210 | `ROM/241/9.DAT` | 14000 |
| 57215–57222 (8 files) | `ROM/261/115.DAT` to `ROM/280/34.DAT` | 5520 to 45904 |
| 60847 | `ROM/213/99.DAT` | 185984 |
| 60905–60912 (8 files) | `ROM/223/82.DAT` to `ROM/223/116.DAT` | 132736 to 437616 |
| 60915 | `ROM/225/34.DAT` | 221888 |
| 60918–60920 (3 files) | `ROM/225/10.DAT` to `ROM/245/41.DAT` | 212480 to 241072 |
| 60939–60940 (2 files) | `ROM/238/52.DAT` to `ROM/238/53.DAT` | 207504 to 357744 |
| 60943–60944 (2 files) | `ROM/239/17.DAT` to `ROM/238/54.DAT` | 83168 to 243120 |
| 60948 | `ROM/239/20.DAT` | 265920 |
| 61033–61050 (18 files) | `ROM/261/47.DAT` to `ROM/261/63.DAT` | 37392 to 829312 |
| 61504 | `ROM/257/72.DAT` | 199024 |
| 61744 | `ROM/255/9.DAT` | 415968 |
| 64330 | `ROM/267/18.DAT` | 85008 |
| 67361–67363 (3 files) | `ROM/215/14.DAT` to `ROM/215/16.DAT` | 8000 to 29824 |
| 67367–67368 (2 files) | `ROM/215/104.DAT` to `ROM/215/105.DAT` | 12000 to 30912 |
| 67382 | `ROM/217/28.DAT` | 44320 |
| 67396–67397 (2 files) | `ROM/218/88.DAT` to `ROM/218/89.DAT` | 26416 to 581968 |
| 67399–67400 (2 files) | `ROM/218/100.DAT` to `ROM/218/101.DAT` | 78800 to 87728 |
| 67411–67413 (3 files) | `ROM/219/47.DAT` to `ROM/219/49.DAT` | 25472 to 79216 |
| 67415–67416 (2 files) | `ROM/219/51.DAT` to `ROM/219/52.DAT` | 39008 to 48944 |
| 67419 | `ROM/219/57.DAT` | 56496 |
| 67421–67426 (6 files) | `ROM/219/59.DAT` to `ROM/219/103.DAT` | 15952 to 750480 |
| 67429 | `ROM/219/106.DAT` | 54128 |
| 67433–67435 (3 files) | `ROM/219/110.DAT` to `ROM/219/112.DAT` | 41696 to 76608 |
| 67437 | `ROM6/0/92.DAT` | 313648 |
| 67445–67446 (2 files) | `ROM6/0/100.DAT` to `ROM6/0/101.DAT` | 14416 to 19888 |
| 67448 | `ROM6/0/103.DAT` | 169648 |
| 67450 | `ROM6/0/105.DAT` | 274224 |
| 67452–67453 (2 files) | `ROM/221/81.DAT` to `ROM/221/88.DAT` | 16400 to 368464 |
| 67456–67458 (3 files) | `ROM/221/101.DAT` to `ROM/221/103.DAT` | 21680 to 95024 |
| 67460–67461 (2 files) | `ROM/221/125.DAT` to `ROM/221/126.DAT` | 37984 to 51264 |
| 67464–67471 (8 files) | `ROM/222/12.DAT` to `ROM/222/25.DAT` | 14768 to 158976 |
| 67474–67475 (2 files) | `ROM/222/35.DAT` to `ROM/222/36.DAT` | 13296 to 13952 |
| 67477 | `ROM/222/38.DAT` | 176512 |
| 67480–67483 (4 files) | `ROM7/0/44.DAT` to `ROM7/0/47.DAT` | 193552 to 240032 |
| 67485 | `ROM7/0/49.DAT` | 109920 |
| 67487–67488 (2 files) | `ROM7/0/51.DAT` to `ROM7/0/52.DAT` | 187232 to 503664 |
| 67492–67493 (2 files) | `ROM7/0/56.DAT` to `ROM7/0/57.DAT` | 252880 to 318016 |
| 67496–67497 (2 files) | `ROM7/0/59.DAT` to `ROM7/0/60.DAT` | 166576 to 180416 |
| 67500 | `ROM/223/74.DAT` | 335568 |
| 67511 | `ROM/224/53.DAT` | 238208 |
| 67519 | `ROM/224/68.DAT` | 215984 |
| 67523–67526 (4 files) | `ROM/224/72.DAT` to `ROM/224/75.DAT` | 25152 to 387712 |
| 67529 | `ROM/224/78.DAT` | 95888 |
| 67531–67532 (2 files) | `ROM/224/80.DAT` to `ROM/224/81.DAT` | 242112 to 245984 |
| 67534 | `ROM/224/83.DAT` | 236576 |
| 67537–67543 (7 files) | `ROM8/0/26.DAT` to `ROM8/0/32.DAT` | 80496 to 260448 |
| 67545 | `ROM8/0/34.DAT` | 143120 |
| 67549–67552 (4 files) | `ROM8/0/38.DAT` to `ROM8/0/41.DAT` | 67536 to 519584 |
| 67554 | `ROM8/0/43.DAT` | 67536 |
| 67559 | `ROM8/0/65.DAT` | 244528 |
| 67572 | `ROM/230/93.DAT` | 272272 |
| 67576 | `ROM/231/48.DAT` | 139200 |
| 67597–67599 (3 files) | `ROM/234/126.DAT` to `ROM/235/0.DAT` | 23376 to 95216 |
| 70439 | `ROM/239/92.DAT` | 162896 |
| 70443–70444 (2 files) | `ROM/239/96.DAT` to `ROM/239/97.DAT` | 8624 to 29152 |
| 70447 | `ROM/240/83.DAT` | 22384 |
| 70450 | `ROM/239/103.DAT` | 41808 |
| 70452–70453 (2 files) | `ROM/239/105.DAT` to `ROM/239/106.DAT` | 223648 to 223904 |
| 70456–70457 (2 files) | `ROM/239/109.DAT` to `ROM/239/110.DAT` | 75760 to 211920 |
| 70459–70462 (4 files) | `ROM/239/112.DAT` to `ROM/239/115.DAT` | 30512 to 101248 |
| 70464 | `ROM/239/117.DAT` | 396400 |
| 70468 | `ROM/239/121.DAT` | 47904 |
| 70470–70471 (2 files) | `ROM/239/123.DAT` to `ROM/239/124.DAT` | 267088 to 364416 |
| 70474–70478 (5 files) | `ROM/246/122.DAT` to `ROM/250/5.DAT` | 19552 to 96768 |
| 70480–70481 (2 files) | `ROM/250/7.DAT` to `ROM/250/18.DAT` | 122832 to 345376 |
| 70483–70484 (2 files) | `ROM/250/20.DAT` to `ROM/250/21.DAT` | 25520 to 187168 |
| 70487–70488 (2 files) | `ROM/250/24.DAT` to `ROM/250/25.DAT` | 108400 to 179552 |
| 70490–70508 (19 files) | `ROM/250/27.DAT` to `ROM/250/45.DAT` | 66512 to 398576 |
| 70510–70511 (2 files) | `ROM/250/47.DAT` to `ROM/250/48.DAT` | 147632 to 196528 |
| 70516–70522 (7 files) | `ROM/250/53.DAT` to `ROM/258/35.DAT` | 46432 to 631120 |
| 70529–70531 (3 files) | `ROM/258/55.DAT` to `ROM/261/42.DAT` | 11888 to 98144 |
| 70537 | `ROM/262/73.DAT` | 44480 |
| 70539–70548 (10 files) | `ROM/262/75.DAT` to `ROM/262/102.DAT` | 15760 to 447680 |
| 70550–70551 (2 files) | `ROM/262/86.DAT` to `ROM/262/107.DAT` | 16304 to 74464 |
| 70557 | `ROM/262/79.DAT` | 126960 |
| 70570–70574 (5 files) | `ROM9/3/104.DAT` to `ROM9/3/105.DAT` | 133200 to 444000 |
| 70584 | `ROM/302/81.DAT` | 159248 |
| 70586–70588 (3 files) | `ROM/302/83.DAT` to `ROM/302/106.DAT` | 28720 to 110624 |
| 70590–70591 (2 files) | `ROM/302/119.DAT` to `ROM/303/0.DAT` | 12704 to 156272 |
| 70593–70597 (5 files) | `ROM/304/94.DAT` to `ROM/304/108.DAT` | 6288 to 132160 |
| 70599 | `ROM/306/48.DAT` | 259328 |
| 70602–70603 (2 files) | `ROM/307/90.DAT` to `ROM/307/92.DAT` | 7152 to 47696 |
| 70605–70606 (2 files) | `ROM/307/94.DAT` to `ROM/307/95.DAT` | 110160 to 367680 |
| 70615–70623 (9 files) | `ROM/311/62.DAT` to `ROM/311/70.DAT` | 10592 to 361712 |
| 70625–70628 (4 files) | `ROM/311/72.DAT` to `ROM/311/103.DAT` | 61984 to 245264 |
| 70631–70636 (6 files) | `ROM/311/105.DAT` to `ROM/312/12.DAT` | 27776 to 704304 |
| 70638 | `ROM/315/47.DAT` | 91408 |
| 70640 | `ROM/316/61.DAT` | 32720 |
| 70644–70648 (5 files) | `ROM/316/72.DAT` to `ROM/316/86.DAT` | 21520 to 165744 |
| 70653–70657 (5 files) | `ROM/316/91.DAT` to `ROM/316/117.DAT` | 31296 to 159680 |
| 70664–70666 (3 files) | `ROM/316/126.DAT` to `ROM/317/0.DAT` | 14048 to 152320 |
| 70668 | `ROM/317/2.DAT` | 272720 |
| 70673 | `ROM/320/61.DAT` | 190704 |
| 70678 | `ROM/320/66.DAT` | 22832 |
| 70685 | `ROM/320/73.DAT` | 76352 |
| 70687 | `ROM/320/75.DAT` | 75824 |
| 70689–70690 (2 files) | `ROM/320/77.DAT` to `ROM/320/78.DAT` | 45984 to 46512 |
| 70693 | `ROM/318/104.DAT` | 118768 |
| 70695–70696 (2 files) | `ROM/320/22.DAT` to `ROM/320/23.DAT` | 96640 to 97088 |
| 70699 | `ROM/320/27.DAT` | 255968 |
| 70701–70702 (2 files) | `ROM/320/29.DAT` to `ROM/320/60.DAT` | 22416 to 114736 |
| 70705–70709 (5 files) | `ROM/322/3.DAT` to `ROM/322/110.DAT` | 8992 to 609712 |
| 70712 | `ROM/322/113.DAT` | 99968 |
| 70715–70717 (3 files) | `ROM/322/116.DAT` to `ROM/322/118.DAT` | 55968 to 111472 |
| 70723–70724 (2 files) | `ROM/322/127.DAT` to `ROM/323/0.DAT` | 45264 to 53232 |
| 70727–70733 (7 files) | `ROM/323/3.DAT` to `ROM/323/9.DAT` | 13824 to 235456 |
| 70735–70739 (5 files) | `ROM/323/11.DAT` to `ROM/323/15.DAT` | 44400 to 173072 |
| 70749–70750 (2 files) | `ROM/323/7.DAT` to `ROM/323/76.DAT` | 80944 to 148224 |
| 70757–70760 (4 files) | `ROM/323/71.DAT` to `ROM/323/74.DAT` | 17968 to 680304 |
| 70762–70763 (2 files) | `ROM/323/64.DAT` to `ROM/323/77.DAT` | 107392 to 118768 |
| 70767–70772 (6 files) | `ROM/323/83.DAT` to `ROM/323/88.DAT` | 75008 to 291344 |
| 70775–70779 (5 files) | `ROM/324/44.DAT` to `ROM/324/48.DAT` | 8832 to 490320 |
| 70781–70782 (2 files) | `ROM/324/50.DAT` to `ROM/324/51.DAT` | 53072 to 148064 |
| 70786 | `ROM/325/117.DAT` | 114064 |
| 70788–70792 (5 files) | `ROM/326/63.DAT` to `ROM/333/12.DAT` | 8880 to 290640 |
| 70795–70797 (3 files) | `ROM/333/17.DAT` to `ROM/333/19.DAT` | 46576 to 53424 |
| 70799–70813 (15 files) | `ROM/333/21.DAT` to `ROM/333/51.DAT` | 60512 to 209808 |
| 70818–70830 (13 files) | `ROM/334/127.DAT` to `ROM/335/93.DAT` | 40848 to 269040 |
| 70833 | `ROM/337/69.DAT` | 121152 |
| 70835 | `ROM/337/70.DAT` | 93200 |
| 70837–70840 (4 files) | `ROM/337/72.DAT` to `ROM/337/85.DAT` | 73824 to 210624 |
| 70842–70851 (10 files) | `ROM/338/43.DAT` to `ROM/338/64.DAT` | 40368 to 346288 |
| 70854–70858 (5 files) | `ROM/338/71.DAT` to `ROM/342/36.DAT` | 115904 to 430688 |
| 70861–70864 (4 files) | `ROM/348/120.DAT` to `ROM/348/123.DAT` | 21984 to 711520 |
| 70868–70873 (6 files) | `ROM/348/127.DAT` to `ROM/349/9.DAT` | 42224 to 736432 |
| 70875–70879 (5 files) | `ROM/349/14.DAT` to `ROM/349/77.DAT` | 106896 to 648336 |
| 70881 | `ROM/349/79.DAT` | 73792 |
| 70883–70887 (5 files) | `ROM/349/81.DAT` to `ROM/349/85.DAT` | 47072 to 399824 |
| 70890–70897 (8 files) | `ROM/349/88.DAT` to `ROM/349/96.DAT` | 51648 to 235904 |
| 70899–70907 (9 files) | `ROM/349/98.DAT` to `ROM/349/106.DAT` | 10208 to 276928 |
| 70909–70919 (11 files) | `ROM/349/108.DAT` to `ROM/349/118.DAT` | 36048 to 226208 |
| 70921–70922 (2 files) | `ROM/350/30.DAT` to `ROM/350/31.DAT` | 14416 to 163920 |
| 70924–70929 (6 files) | `ROM/350/33.DAT` to `ROM/350/38.DAT` | 18576 to 396912 |
| 70931–70933 (3 files) | `ROM/350/40.DAT` to `ROM/350/42.DAT` | 12448 to 369120 |
| 70935–70941 (7 files) | `ROM/350/44.DAT` to `ROM/350/51.DAT` | 38256 to 325040 |
| 70957–71061 (105 files) | `ROM/287/55.DAT` to `ROM/317/91.DAT` | 1776 to 75968 |
| 71067–71168 (102 files) | `ROM/317/97.DAT` to `ROM/352/59.DAT` | 432 to 69776 |
| 71176–71229 (54 files) | `ROM/364/4.DAT` to `ROM/370/45.DAT` | 3168 to 44880 |
| 71231–71246 (16 files) | `ROM/370/47.DAT` to `ROM/370/62.DAT` | 9600 to 49456 |
| 83791 | `ROM/309/10.DAT` | 7957280 |
| 83891 | `ROM9/0/3.DAT` | 12066608 |
| 83893–83895 (3 files) | `ROM9/0/5.DAT` to `ROM9/0/7.DAT` | 9786784 to 11094912 |
| 83897 | `ROM9/0/9.DAT` | 12077184 |
| 83901–83902 (2 files) | `ROM9/0/13.DAT` to `ROM9/0/14.DAT` | 11508960 to 13424032 |
| 83907–83908 (2 files) | `ROM9/0/19.DAT` to `ROM9/0/20.DAT` | 8353280 to 9815376 |
| 83915 | `ROM/309/10.DAT` | 7957280 |
| 83919 | `ROM/303/26.DAT` | 1937824 |
| 83926 | `ROM/342/73.DAT` | 12242944 |
| 83928 | `ROM/342/74.DAT` | 3138192 |
| 83934 | `ROM/378/99.DAT` | 12458640 |
| 86799 | `ROM/278/96.DAT` | 374368 |
| 86802 | `ROM/278/98.DAT` | 404992 |
| 86812 | `ROM/278/106.DAT` | 368256 |
| 86815 | `ROM/278/108.DAT` | 394336 |
| 86818–86821 (4 files) | `ROM/278/109.DAT` to `ROM/278/112.DAT` | 311712 to 464544 |
| 87122 | `ROM/321/112.DAT` | 77696 |
| 87130–87132 (3 files) | `ROM/323/105.DAT` to `ROM/323/107.DAT` | 62320 to 104064 |
| 87135–87137 (3 files) | `ROM/323/110.DAT` to `ROM/323/112.DAT` | 263616 to 312832 |
| 87139–87143 (5 files) | `ROM/323/114.DAT` to `ROM/323/118.DAT` | 158432 to 217776 |
| 87145–87148 (4 files) | `ROM/323/120.DAT` to `ROM/323/123.DAT` | 150784 to 618960 |
| 87152–87156 (5 files) | `ROM/323/127.DAT` to `ROM/324/3.DAT` | 184624 to 265472 |
| 87159 | `ROM/324/6.DAT` | 201424 |
| 87161–87163 (3 files) | `ROM/324/8.DAT` to `ROM/324/10.DAT` | 217968 to 342432 |
| 87228–87229 (2 files) | `ROM/337/125.DAT` to `ROM/337/126.DAT` | 334080 to 367600 |
| 87280 | `ROM/338/16.DAT` | 256864 |
| 87283 | `ROM/338/19.DAT` | 519536 |
| 87294 | `ROM/345/116.DAT` | 254816 |
| 87301–87303 (3 files) | `ROM/345/121.DAT` to `ROM/345/123.DAT` | 271552 to 718864 |
| 100018–100019 (2 files) | `ROM/310/3.DAT` to `ROM/310/4.DAT` | 1794624 to 1795408 |
| 102450–102452 (3 files) | `ROM/350/68.DAT` to `ROM/350/70.DAT` | 32528 to 124992 |
| 102454–102455 (2 files) | `ROM/350/72.DAT` to `ROM/350/77.DAT` | 138560 to 295472 |
| 102458–102462 (5 files) | `ROM/350/76.DAT` to `ROM/350/81.DAT` | 86880 to 305600 |
| 102464–102465 (2 files) | `ROM/350/83.DAT` to `ROM/350/84.DAT` | 53552 to 517008 |
| 102467 | `ROM/350/86.DAT` | 258032 |
| 102472–102474 (3 files) | `ROM/372/7.DAT` to `ROM/372/9.DAT` | 54656 to 259424 |
| 102479–102480 (2 files) | `ROM/376/16.DAT` to `ROM/378/93.DAT` | 183440 to 191776 |
| 102482 | `ROM/378/95.DAT` | 758400 |
| 102485 | `ROM/378/98.DAT` | 40752 |
| 102487 | `ROM/378/108.DAT` | 227072 |
| 109401–109414 (14 files) | `ROM/373/61.DAT` to `ROM/373/74.DAT` | 3600 to 41824 |
| 109431–109443 (13 files) | `ROM/373/91.DAT` to `ROM/373/103.DAT` | 4976 to 58720 |

</details>
<!-- xidats:generated:end files -->
