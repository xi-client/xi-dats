# Skeleton and model points (chunk type 0x29)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 2940 files under 3139 file IDs, from 1300 to 102768 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 5264 to 4330432 bytes |
| **Chunks** | 2963 |
<!-- xidats:generated:end info -->

## What it is

This chunk defines a model’s bones, their resting transforms, attachment points, and bounds. Characters and creatures use it when their models load. A [motion](Chunk_2B.md) changes the bone pose, and [skinned meshes](Chunk_2A.md) follow those bones. A quaternion is four numbers describing a rotation; bone rotations use this form.

## Layout

All integers are little-endian; floats are IEEE 754 binary32. Float values below use up to six significant digits. Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md). Record offsets start at each record.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct SkeletonHeader {
    uint8_t version;          // +0x00
    uint8_t padding;          // +0x01
    uint16_t boneCount;       // +0x02
};
struct Bone {                 // 30 bytes
    uint8_t parent;           // +0x00
    uint8_t stored;           // +0x01
    float rotation[4];       // +0x02; x, y, z, w
    float translation[3];    // +0x12; x, y, z
};
struct PointHeader {
    uint16_t pointCount;      // +0x00
    uint16_t stored;          // +0x02
};
struct ModelPoint {           // 26 bytes
    int16_t bone;            // +0x00
    float rotation[3];       // +0x02; X, Y, Z angles
    float translation[3];    // +0x0E; x, y, z
};
struct Bounds {               // 24 bytes
    float top;               // +0x00
    float bottom;            // +0x04
    float left;              // +0x08
    float right;             // +0x0C
    float front;             // +0x10
    float back;              // +0x14
};
struct GazeLimits {           // 12 bytes
    float horizontal;        // +0x00
    float vertical;          // +0x04
    float depth;             // +0x08
};
struct CollisionSphere {      // 18 bytes
    int16_t bone;            // +0x00
    float radius;            // +0x02
    float offset[3];         // +0x06; x, y, z
};
struct ShortSuffix {          // 60 bytes
    Bounds bounds;           // +0x00
    uint8_t stored[36];      // +0x18
};
#pragma pack(pop)
```

The parts follow without internal gaps:

| Part | Start and extent |
|---|---|
| Skeleton header | Payload +0; 4 bytes. |
| Bones | Payload +4; `boneCount` records, 30 bytes each. |
| Point header | `4 + 30 * boneCount`; 4 bytes. |
| Model points | Immediately after point header; `pointCount` records, 26 bytes each. |
| Full suffix | In 2,960 chunks with `PointHeader.stored == 65535`: three bounds, three gaze limits, then 64 collision-sphere slots. |
| Short suffix | In three chunks with `PointHeader.stored == 0`: one `ShortSuffix`. |
| Alignment tail | Remaining 0 to 14 bytes, in steps of 2; preserve them. |

The short suffix occurs in `ROM/7/109.DAT`, `ROM/7/110.DAT`, and `ROM/326/64.DAT`. The client’s ordinary bounds and gaze accessors use the full-suffix offsets. A sphere slot filled with eighteen `0xCD` bytes is stored filler; retain its index when editing. The full suffix contains no sphere count.

## Fields

The files contain 2,963 chunks in 2,940 physical DAT files. File-ID aliases of one path count once. The 18,796,480 payload bytes divide into 18,777,918 header and record bytes and 18,562 alignment bytes. 75 chunks have nonzero alignment bytes. All defined float fields are finite; none contains NaN or infinity.

### SkeletonHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `version` | `uint8_t` | Format version; 0 is the defined skeleton layout. | `0` (2,963); nonzero versions only trigger a diagnostic. |
| 0x01 | `padding` | `uint8_t` | Padding. | Always 0. |
| 0x02 | `boneCount` | `uint16_t` | Number of bones, indexed from zero. | 2 to 120 bones; integer step 1. |

### Bone

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `parent` | `uint8_t` | Index into this chunk’s Bone array; bone zero is the root and its own parent. | 0 to 117 indices; each non-root parent precedes its child. |
| 0x01 | `stored` | `uint8_t` | Stored in the file; bone calculations never read this byte. Values are 0 or 1. | `0` (96,815); `1` (75,304) |
| 0x02 | `rotation` | `float[4]` | Resting local quaternion, ordered x, y, z, w. | Each component: -1 to 1; unitless. |
| 0x12 | `translation` | `float[3]` | Resting local translation added to the motion pose. | X: -23.1809 to 24.5874; Y: -20 to 16.4944; Z: -20 to 23.8797 model units. |

### PointHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `pointCount` | `uint16_t` | Number of attachment-point records. | `128` points. |
| 0x02 | `stored` | `uint16_t` | Stored in the file; point and bounds lookup never reads this word. Values are 0 or 65535. | `0` (3); `65535` (2,960) |

### ModelPoint

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `bone` | `int16_t` | Index into this chunk’s Bone array; its matrix transforms this attachment point. Bone 0 uses the root transform. | 0 to 118 bone indices; integer step 1. In 12 chunks, 32 records contain an index greater than or equal to `boneCount`. |
| 0x02 | `rotation` | `float[3]` | Local X, then Y, then Z rotations. | All three components are 0 radians (0 degrees). |
| 0x0E | `translation` | `float[3]` | Local offset before applying the bone matrix. | X: -4 to 8; Y: -8 to 5.19; Z: -8 to 6 model units. |

Point indices act as model keys. Gaze tracking uses points 3 and 4 for its direction and keys 3 and 7 to select joints.
Bone indices have no universal anatomical names: each skeleton supplies its own hierarchy.
For example, parent 0 attaches a bone to the root; parent 1 attaches it to Bone record 1.

### Bounds

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `top` | `float` | Upper Y coordinate. | -32 to 0 model units; full suffix. Short suffix: `-1`. |
| 0x04 | `bottom` | `float` | Lower Y coordinate. | `-1.4`; `-1`; `-0.7`; `0`; `0.02`; `0.05`; `0.08`; `0.1`; `0.15`; `0.2`; `0.25`; `0.3`; `0.35`; `0.5`; `0.6`; `0.73`; `0.9`; `1.15`; `1.51`; `2`; `2.5`; `2.9`; `3`; `3.2`; `3.5`; `3.8`; `4.2`; `4.5`; `5`; `5.5`; `6`; `8`; `10`; `15` model units; full suffix. Short suffix: `0`. |
| 0x08 | `left` | `float` | Left X coordinate. | 0 to 25 model units; full suffix. Short suffix: `0.5`. |
| 0x0C | `right` | `float` | Right X coordinate. | -25 to -0.01 model units; full suffix. Short suffix: `-0.5`. |
| 0x10 | `front` | `float` | Front Z coordinate. | -0.6 to 25 model units; full suffix. Short suffix: `0.5`. |
| 0x14 | `back` | `float` | Back Z coordinate. | -26 to 0.95 model units; full suffix. Short suffix: `-0.5`. |

Bounds 0 serves motion states 0, 4, 7, 28, and 31. Bounds 2 serves states 2 and 3. Bounds 1 serves states 1, 6, 38–43, 50–53, and 56–62. Other states use bounds 1 for chocobo or mounted motion and bounds 0 otherwise.

### GazeLimits

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `horizontal` | `float` | Horizontal extent used when clamping the projected look direction. | `0`; `0.1`; `0.15`; `0.16`; `0.2`; `0.24` projection units. |
| 0x04 | `vertical` | `float` | Vertical extent used when clamping the projected look direction. | `0`; `0.06`; `0.1`; `0.15`; `0.16` projection units. |
| 0x08 | `depth` | `float` | Multiplier on X/Z and Y/Z during gaze projection. | `0.5` unitless. |

The full suffix has 189,440 sphere slots: 189,251 filler slots and 189 defined records. Values below describe defined records. Cloth [meshes](Chunk_2A.md) select these spheres by index; the radius controls swept-sphere collision.

### CollisionSphere

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `bone` | `int16_t` | Index into this chunk’s Bone array; its matrix transforms the collision-sphere center. | All defined indices and counts immediately below; filler is eighteen 0xCD bytes. |
| 0x02 | `radius` | `float` | Sphere radius. | `0.08`; `0.1`; `0.11`; `0.13`; `0.14`; `0.15`; `0.16`; `0.17`; `0.18`; `0.19`; `0.2`; `0.22`; `0.23`; `0.25`; `0.28`; `0.3`; `0.32`; `0.33`; `0.34`; `0.35`; `0.36`; `0.39`; `0.4`; `0.41`; `0.45`; `0.5`; `0.55`; `0.71`; `0.72`; `1` model units. |
| 0x06 | `offset` | `float[3]` | Sphere center relative to its bone. | X: `-0.18`; `-0.12`; `-0.06`; `-0.03`; `0`; `0.02`; `0.03`; `0.05`; `0.06`; `0.07`; `0.08`; `0.1`; `0.13`; `0.14`; `0.15`; `0.16`; `0.18`; `0.2`; `0.21`; `0.22`; `0.23`; `0.24`; `0.25`; `0.29`; `0.33`; `0.37`; `0.42`; `0.5`; `0.65`; Y: `-3.35`; `-3.28`; `-3.27`; `-3.24`; `-2.97`; `-2.89`; `-2.84`; `-2.81`; `-2.57`; `-2.49`; `-2.39`; `-2.16`; `-2.06`; `-1.93`; `-1.91`; `-1.73`; `-0.46`; `-0.19`; `-0.18`; `-0.15`; `-0.13`; `-0.03`; `-0.02`; `0`; `0.01`; `0.02`; `0.04`; `0.05`; `0.06`; `0.07`; `0.08`; `0.09`; `0.1`; `0.12`; `0.17`; `0.2`; `0.21`; `0.26`; `0.29`; `0.33`; `0.38`; `0.39`; `0.41`; `0.55`; `0.87`; `1.21`; `1.32`; `1.76`; `2.23`; Z: `-0.42`; `-0.32`; `-0.16`; `-0.15`; `-0.08`; `-0.05`; `-0.04`; `-0.03`; `-0.02`; `-0.01`; `0`; `0.01`; `0.02`; `0.03`; `0.04`; `0.05`; `0.18`; `0.28`; `0.29`; `0.3`; `0.42` model units. |

| Value | Meaning | Records |
|---|---|---|
| `1` | Skeleton bone 1 | 17 |
| `2` | Skeleton bone 2 | 62 |
| `3` | Skeleton bone 3 | 10 |
| `4` | Skeleton bone 4 | 2 |
| `5` | Skeleton bone 5 | 26 |
| `6` | Skeleton bone 6 | 2 |
| `7` | Skeleton bone 7 | 1 |
| `8` | Skeleton bone 8 | 2 |
| `11` | Skeleton bone 11 | 2 |
| `12` | Skeleton bone 12 | 20 |
| `13` | Skeleton bone 13 | 3 |
| `14` | Skeleton bone 14 | 2 |
| `15` | Skeleton bone 15 | 1 |
| `19` | Skeleton bone 19 | 1 |
| `20` | Skeleton bone 20 | 1 |
| `27` | Skeleton bone 27 | 3 |
| `29` | Skeleton bone 29 | 2 |
| `31` | Skeleton bone 31 | 2 |
| `32` | Skeleton bone 32 | 2 |
| `33` | Skeleton bone 33 | 1 |
| `34` | Skeleton bone 34 | 1 |
| `35` | Skeleton bone 35 | 1 |
| `39` | Skeleton bone 39 | 1 |
| `42` | Skeleton bone 42 | 2 |
| `43` | Skeleton bone 43 | 1 |
| `44` | Skeleton bone 44 | 3 |
| `45` | Skeleton bone 45 | 2 |
| `48` | Skeleton bone 48 | 1 |
| `54` | Skeleton bone 54 | 3 |
| `56` | Skeleton bone 56 | 1 |
| `57` | Skeleton bone 57 | 1 |
| `58` | Skeleton bone 58 | 1 |
| `60` | Skeleton bone 60 | 2 |
| `67` | Skeleton bone 67 | 1 |
| `71` | Skeleton bone 71 | 1 |
| `72` | Skeleton bone 72 | 1 |
| `74` | Skeleton bone 74 | 2 |
| `117` | Skeleton bone 117 | 1 |
| `118` | Skeleton bone 118 | 1 |

Gaze projection substitutes 0.001 for a zero horizontal or vertical extent. Gaze-turning paths skip a limit pair when both extents are zero.

### ShortSuffix

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `bounds` | `Bounds` | One complete bounding box. | Top -1; bottom 0; left/front 0.5; right/back -0.5 model units. |
| 0x18 | `stored` | `uint8_t[36]` | Zero-filled bytes after the first box. Normal full-layout offsets place the second box and part of the third here. | All 36 bytes are 0. |

## Reading it

1. Locate type 0x29 through the resource-header lengths.
2. Read the header, then all bone records.
3. Read the point header and all attachment points.
4. Use the full or short stored suffix length above, then retain alignment bytes.

Save this sample as a Python file and pass a DAT path on the command line.

```python
import struct
import sys

def read_dat(path, output=print):
    data = open(path, "rb").read()
    pos = 0
    while pos < len(data):
        if pos + 16 > len(data):
            raise ValueError("Short resource header")
        word = struct.unpack_from("<I", data, pos + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        if size < 16 or pos + size > len(data):
            raise ValueError("Invalid chunk length")
        if word & 0x7F == 0x29:
            b = data[pos + 16:pos + size]
            version, padding, bones = struct.unpack_from("<BBH", b)
            q = 4 + 30 * bones
            points, stored = struct.unpack_from("<HH", b, q)
            bone_rows = list(struct.iter_unpack("<BB7f", b[4:q]))
            q += 4
            point_rows = list(struct.iter_unpack("<h6f", b[q:q+26*points]))
            q += 26 * points
            if stored == 65535:
                bounds = list(struct.iter_unpack("<6f", b[q:q+72]))
                gaze = list(struct.iter_unpack("<3f", b[q+72:q+108]))
                slots = [b[q+108+18*i:q+126+18*i] for i in range(64)]
                spheres = [(i, struct.unpack("<h4f", r))
                           for i, r in enumerate(slots) if r != b"\xcd" * 18]
                q += 1260
                output(("bounds", bounds, "gaze", gaze, "spheres", spheres))
            elif stored == 0:
                output(("short suffix", (struct.unpack_from("<6f", b, q), b[q+24:q+60].hex())))
                q += 60
            else:
                raise ValueError("Unknown suffix layout")
            assert 0 <= len(b)-q <= 14
            output((version, bone_rows, point_rows, "alignment", b[q:].hex()))
        pos += size

if __name__ == "__main__":
    read_dat(sys.argv[1])
```

## Not known yet

Bone.stored is 0 or 1. PointHeader.stored is 0 or 65535. Neither affects bone, point, bounds, gaze, or collision-sphere lookup.
The short suffix contains one box and 36 zero bytes. Normal bounds access still uses three boxes, and gaze access starts 72 bytes after the suffix begins. The short suffix cannot supply that full layout.

Some attachment records name bones outside their skeleton. Their intended targets have not been established.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource selected by the chunk type. |
| `0x10071EF0` | Copies the shared chunk header and payload into resource storage. |
| `0x10034140` | Reads the skeleton version during preparation. |
| `0x10034190` | Displays version and bone count. |
| `0x100342A0` | Reads bone count to allocate matrices and use flags. |
| `0x10034330` | Reads bone count while selecting the current skeleton. |
| `0x100343C0` | Reads bone count and parent indices while building matrices. |
| `0x10034620` | Combines resting quaternion and translation with the current pose. |
| `0x10034760` | Copies resting bone transforms into the pose. |
| `0x100347D0` | Reads bone count and hierarchy during matrix updates. |
| `0x10034B80` | Reads parent indices to rebuild a suffix of bone matrices. |
| `0x100351F0` | Indexes the 26-byte attachment-point records. |
| `0x10035210` | Uses bone count to locate the point header. |
| `0x10035250` | Uses point count to locate the bounds. |
| `0x10035270` | Indexes gaze records after three bounds. |
| `0x10035290` | Locates collision spheres after three gaze records. |
| `0x100352A0` | Reads bone count to clear bone-use flags. |
| `0x100352F0` | Reads bone count while rebuilding ancestor-use flags. |
| `0x10035330` | Reads parent indices while marking ancestors. |
| `0x10035370` | Returns bone count. |
| `0x10035390` | Returns a bone’s parent index. |
| `0x1002A780` | Reads attachment-point rotation, translation, and bone index. |
| `0x1002A890` | Copies an attachment-point translation. |
| `0x1002A8B0` | Adds an attachment-point translation. |
| `0x1002A900` | Builds an attachment-point transform. |
| `0x1002B140` | Uses gaze projection limits. |
| `0x1002B390` | Transforms a collision-sphere center through its bone matrix. |
| `0x10023BD0` | Uses collision-sphere radii in cloth collision. |
| `0x100CFBF0` | Returns the first bounds record. |
| `0x100CFC30` | Selects bounds by current motion state. |
| `0x100D09D0` | Reads left/right bounds for width scale. |
| `0x100D0AA0` | Reads top/bottom bounds for height scale. |
| `0x100D0B70` | Reads front/back bounds for depth scale. |
| `0x1002AC60` | Reads gaze limits and attachment-point bone indices while turning joints. |
| `0x10034C70` | Reads gaze limits for indexed bone rotations. |
| `0x10034F30` | Clamps a direction with the stored gaze limits. |
| `0x10035170` | Reads bone count while translating cached bone matrices. |
| `0x1002A9B0` | Reads an attachment point’s bone index. |
| `0x100C64C0` | Projects model bounds into screen space and controls actor visibility. |
| `0x100CFD00` | Reads all six bounds coordinates to build screen bounds. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 1300–1332 (33 files) | `ROM/3/2.DAT` to `ROM/3/6.DAT` | 76720 to 1494672 |
| 1337 | `ROM/3/11.DAT` | 251104 |
| 1342 | `ROM/3/16.DAT` | 254416 |
| 1347 | `ROM/3/21.DAT` | 276880 |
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
| 1494 | `ROM/4/40.DAT` | 209696 |
| 1499–1529 (31 files) | `ROM/4/45.DAT` to `ROM/4/75.DAT` | 251344 to 541520 |
| 1531–1534 (4 files) | `ROM/4/77.DAT` to `ROM/4/80.DAT` | 268816 to 363408 |
| 1537 | `ROM/4/83.DAT` | 287440 |
| 1542–1660 (119 files) | `ROM/4/88.DAT` to `ROM/128/78.DAT` | 5424 to 1158896 |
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
| 2300–2304 (5 files) | `ROM/9/5.DAT` to `ROM3/5/23.DAT` | 481248 to 612032 |
| 2309–2311 (3 files) | `ROM/9/12.DAT` to `ROM/9/14.DAT` | 469600 to 523024 |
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
| 7072 | `ROM/27/82.DAT` | 1686976 |
| 10248 | `ROM/32/58.DAT` | 1678320 |
| 13424 | `ROM/37/31.DAT` | 2016880 |
| 16600 | `ROM/42/4.DAT` | 1841056 |
| 19776 | `ROM/46/93.DAT` | 1688832 |
| 23176 | `ROM/51/89.DAT` | 1921856 |
| 26352 | `ROM/56/59.DAT` | 2059024 |
| 29912 | `ROM/61/58.DAT` | 70192 |
| 30304 | `ROM/61/85.DAT` | 91168 |
| 30696 | `ROM/61/110.DAT` | 69600 |
| 39275–39276 (2 files) | `ROM/90/56.DAT` to `ROM/211/25.DAT` | 244608 to 304320 |
| 39283–39298 (16 files) | `ROM/5/71.DAT` to `ROM/326/64.DAT` | 76816 to 247456 |
| 39307–39530 (224 files) | `ROM/90/58.DAT` to `ROM/91/2.DAT` | 67616 to 241824 |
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
| 51875–51897 (23 files) | `ROM/202/44.DAT` to `ROM4/7/126.DAT` | 5424 to 1154656 |
| 51915–51920 (6 files) | `ROM4/8/16.DAT` to `ROM4/8/21.DAT` | 5424 to 1119072 |
| 51931–51938 (8 files) | `ROM4/8/32.DAT` to `ROM4/8/39.DAT` | 5424 to 2013120 |
| 51954–51962 (9 files) | `ROM4/11/124.DAT` to `ROM4/12/4.DAT` | 5424 to 2106864 |
| 51969–51977 (9 files) | `ROM4/12/11.DAT` to `ROM4/12/19.DAT` | 5424 to 1407728 |
| 51988–52001 (14 files) | `ROM4/12/30.DAT` to `ROM4/12/43.DAT` | 5424 to 1153504 |
| 52008–52027 (20 files) | `ROM4/12/50.DAT` to `ROM/249/62.DAT` | 5424 to 1607680 |
| 52030–52165 (136 files) | `ROM/258/91.DAT` to `ROM4/13/9.DAT` | 5376 to 4095296 |
| 52200–52235 (36 files) | `ROM4/13/44.DAT` to `ROM/280/84.DAT` | 5424 to 1541600 |
| 52266–52271 (6 files) | `ROM4/13/79.DAT` to `ROM/162/110.DAT` | 5424 to 1446096 |
| 52276 | `ROM/162/115.DAT` | 586368 |
| 52281 | `ROM/162/120.DAT` | 634208 |
| 52286 | `ROM/162/125.DAT` | 559312 |
| 52291–52297 (7 files) | `ROM/168/21.DAT` to `ROM/169/45.DAT` | 13520 to 168752 |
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
| 55295–55296 (2 files) | `ROM/169/11.DAT` to `ROM/372/29.DAT` | 135600 to 135600 |
| 55329–55330 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55363–55364 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55397–55398 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55431–55432 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 87815 | `ROM9/0/1.DAT` | 543424 |
| 99907–100028 (122 files) | `ROM/309/20.DAT` to `ROM/310/13.DAT` | 251632 to 2131392 |
| 100035–100099 (65 files) | `ROM/341/100.DAT` to `ROM/380/3.DAT` | 13552 to 1460800 |
| 100507–100519 (13 files) | `ROM/321/64.DAT` to `ROM/378/110.DAT` | 5776 to 53440 |
| 101739–101806 (68 files) | `ROM/345/47.DAT` to `ROM/352/115.DAT` | 47168 to 1106304 |
| 101809–101904 (96 files) | `ROM/352/118.DAT` to `ROM/384/107.DAT` | 40208 to 2489872 |
| 102705–102737 (33 files) | `ROM/351/100.DAT` to `ROM/372/17.DAT` | 50240 to 548352 |
| 102739–102743 (5 files) | `ROM/375/105.DAT` to `ROM/384/109.DAT` | 206624 to 483536 |
| 102768 | `ROM/351/104.DAT` | 222080 |

</details>
<!-- xidats:generated:end files -->
