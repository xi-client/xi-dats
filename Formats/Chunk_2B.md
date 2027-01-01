# Skeletal motion (chunk type 0x2B)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 16090 files under 25476 file IDs, from 1300 to 102768 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 416 to 4330432 bytes |
| **Chunks** | 125094 |
<!-- xidats:generated:end info -->

## What it is

This chunk moves a [skeleton](Chunk_29.md) by giving selected bones rotations, translations, and scales. The client loads named motions with model resources and selects them for playback through motion queues. A keyframe is a stored value at one animation time; this format stores separate float sequences for each animated component.

## Layout

All integers are little-endian; floats are IEEE 754 binary32. Float values below use up to six significant digits. Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md). Record offsets start at each record.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct MotionHeader {             // 10 bytes
    uint8_t version;              // +0x00
    uint8_t initialized;          // +0x01
    int16_t boneCount;            // +0x02
    int16_t keyCount;             // +0x04
    float phaseRate;              // +0x06
};
struct MotionBone {               // 84 bytes
    int32_t bone;                 // +0x00
    uint32_t rotationChannel[4];  // +0x04; x, y, z, w
    float rotationConstant[4];    // +0x14; x, y, z, w
    uint32_t translationChannel[3]; // +0x24; x, y, z
    float translationConstant[3]; // +0x30; x, y, z
    uint32_t scaleChannel[3];     // +0x3C; x, y, z
    float scaleConstant[3];       // +0x48; x, y, z
};
struct ScalarKey {
    float value;                 // +0x00
};
#pragma pack(pop)
```

`boneCount` records start at payload +0x0A. A float-key pool follows immediately. Every nonzero channel index counts 4-byte words from payload +0x0A, including the bone-record words. Index zero selects the corresponding constant. For rotation and translation, first clear bit 31; scale uses the whole word. Thus key `k` of channel `j` is at payload offset `10 + 4 * (j + k)`.

Each referenced sequence has `keyCount` floats on disk. Sequences may share storage. Their union covers the entire key pool, with no gaps in any file. The pool ends at the largest referenced sequence end, or immediately after the records when all channels are constant. A 2, 6, 10, or 14-byte alignment tail follows.

## Fields

The files contain 125,094 chunks in 16,090 physical DAT files. File-ID aliases of one path count once. They contain 5,851,828 bone records and 488,623,623 stored pool floats. All float fields are finite, with no NaN or infinity. The 2,448,359,152 payload bytes divide into 492,804,492 header/record bytes, 1,954,494,492 key bytes, and 1,060,168 alignment bytes. 2,346 chunks have nonzero alignment bytes.

### MotionHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `version` | `uint8_t` | Format version; 0 is the defined motion layout. | `0` (125,094); nonzero versions only trigger a diagnostic. |
| 0x01 | `initialized` | `uint8_t` | Runtime preparation latch; the client sets it to 1 after fixups. | `0` (125,094) |
| 0x02 | `boneCount` | `int16_t` | Number of motion-bone records. | 1 to 120 records; integer step 1. |
| 0x04 | `keyCount` | `int16_t` | Keys per animated scalar channel, before preparation. | 1 to 501 key positions; integer step 1. |
| 0x06 | `phaseRate` | `float` | Playback phase multiplier. | 0.01 to 66 unitless. |

### keyCount and phaseRate

On preparation, the client subtracts one from a nonzero `keyCount` and uses the result as the phase limit. Keep the disk count when reading key arrays. Normal phase advancement is `frameStep * phaseRate * 0.5 * queueSpeed`. A phase limit of 2 with `phaseRate == 1` advances exactly one key position per update. The samplers interpolate the current key and its successor.

### Preparation changes

For resource IDs 49442, 50189, and 49449, preparation replaces scale values equal to 10.5 with -5.5. The animated-key loop covers the decremented count; constant scales are also eligible. Certain player motion resources also gain translation-channel-X bit 31 when rotation XYZ constants or scanned keys and referenced translation keys are all zero. These scans cover only the first `keyCount - 1` keys and ignore translation constants. The eligible descriptor families have upper words `0x316C`, `0x316D`, or `0x3170`; resource ranges are the mapped entries 8-15 and 436-443 of table 0, and 8-15 of table 1. These are changes to the loaded copy.

### MotionBone

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `bone` | `int32_t` | Index into the [skeleton Bone array](Chunk_29.md#bone); 0 selects its root bone. | 0 to 119 indices; integer step 1. |
| 0x04 | `rotationChannel` | `uint32_t[4]` | Per-component pool offsets; zero uses constants. Bit 31 is a hold-back flag. | 0 to 194460 4-byte words from payload +0x0A; nonzero spans fit in the pool. |
| 0x14 | `rotationConstant` | `float[4]` | Quaternion component used when its channel index is zero. | X: -0.999732 to 1; Y: -1 to 1; Z: -1 to 1; W: -1 to 1 unitless. |
| 0x24 | `translationChannel` | `uint32_t[3]` | Per-component pool offsets; zero uses constants. Bit 31 is a hold-back flag. | 0 to 195153 4-byte words from payload +0x0A; nonzero spans fit in the pool. |
| 0x30 | `translationConstant` | `float[3]` | Local displacement used when its channel index is zero. | X: -1.27886e+14 to 1.14773e+14; Y: -1.32149e+14 to 1.47247e+14; Z: -7.65157e+13 to 8.52583e+13 model units. |
| 0x3C | `scaleChannel` | `uint32_t[3]` | Per-component pool offsets; zero uses constants. All bits belong to the offset. | 0 to 195846 4-byte words from payload +0x0A; nonzero spans fit in the pool. |
| 0x48 | `scaleConstant` | `float[3]` | Axis multiplier used when its channel index is zero. | X: -33.0127 to 8.1e+11; Y: -33.0127 to 8.1e+11; Z: -33.0127 to 8.1e+11 unitless. |

| Channel | Bit | Mask | Meaning | Components set |
|---|---|---|---|---|
| Rotation X/Y/Z/W | 31 | `0x80000000` | Hold back this bone when playback mode is nonzero; details below. | 5,259,480 total; 1,314,870 per component |
| Translation X | 31 | `0x80000000` | Suppress all translation during replacement sampling when playback mode is nonzero; scale still plays. | 0 |
| Translation Y/Z | 31 | `0x80000000` | No effect; cleared before the pool offset is used. | 0 |

The low 31 bits of rotation/translation words are offsets, not flags.
For a flagged constant channel, `0x80000000 = 0x80000000 + 0`: the flag is set and the zero offset selects its constant.
This combination occurs in the files. Playback mode 0 ignores the hold-back flags.
Translation-X bit 31 has no effect during blend sampling. In replacement sampling, a flagged rotation resets rotation/translation/scale to identity/zero/one for modes below 5. Modes 5 and above return with components already written left in place. Blend sampling instead mixes toward the partial quaternion, zero translation, and unit scale for modes below 5; modes 5 and above return without changing the pose. Translation and scale use linear interpolation. Rotation uses quaternion interpolation, then blends by motion weight when combining motions. Bone zero ends with unit scale on a completed sample.

Scale 0 collapses an axis; 1 keeps its size; negative scales reverse its direction.
A translation of 0 adds no displacement. A quaternion uses four numbers to represent a rotation; `(0, 0, 0, 1)` is the identity rotation.

### ScalarKey

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `value` | `float` | One component at one key position; channel supplies its interpretation. | -2.37436e+37 to 3.91389e+35 across all channels; quaternion components are unitless, translation uses model units, scale uses multipliers. |

## Reading it

1. Walk resource headers and select type 0x2B.
2. Read the disk header and all 84-byte bone records.
3. Resolve each nonzero channel from payload +0x0A; retain the high-bit flags separately.
4. Read `keyCount` floats per sequence, and preserve the final alignment bytes.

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
        if word & 0x7F == 0x2b:
            b = data[pos + 16:pos + size]
            version, latch, bones, keys, rate = struct.unpack_from("<BBhhf", b)
            record_end = 10 + 84 * bones
            rows = list(struct.iter_unpack("<i4I4f3I3f3I3f", b[10:record_end]))
            end = record_end
            for row in rows:
                output(("bone", row[0], "constants", row[5:9], row[12:15], row[18:21]))
                for label, channels in (("rotation", row[1:5]),
                                        ("translation", row[9:12]), ("scale", row[15:18])):
                    for axis, word in enumerate(channels):
                        index = word if label == "scale" else word & 0x7FFFFFFF
                        values = ()
                        if index:
                            start = 10 + 4 * index
                            stop = start + 4 * keys
                            assert record_end <= start <= stop <= len(b)
                            values = struct.unpack_from("<" + str(keys) + "f", b, start)
                            end = max(end, stop)
                        output((label, axis, "flag", bool(word & 0x80000000), values))
            assert len(b)-end in (2, 6, 10, 14)
            output((version, latch, keys, rate, "alignment", b[end:].hex()))
        pos += size

if __name__ == "__main__":
    read_dat(sys.argv[1])
```

## Not known yet

- Intended visual effect of the extreme finite translation, scale, and key-pool values.
- Original purpose of nonzero alignment bytes.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource selected by the chunk type. |
| `0x10071EF0` | Copies the shared chunk header and payload into resource storage. |
| `0x10019730` | Reads version, counts, channels, constants, and keys while preparing the loaded motion. |
| `0x10019A50` | Walks motion-bone records and dispatches replacement or blend sampling. |
| `0x10019B30` | Reads channels, constants, and neighboring keys to replace one bone pose. |
| `0x10019EE0` | Reads the same data and blends one bone pose into an existing pose. |
| `0x1001A2B0` | Displays version, bone count, phase limit, and phase rate. |
| `0x1001A8E0` | Reads the prepared phase limit and rate while advancing playback. |
| `0x1001AC50` | Finds a named type-0x2B resource for a motion queue. |
| `0x1001AD00` | Reads phase limits and rates to synchronize a new motion with the queue tail. |
| `0x1005E750` | Returns prepared phase limit divided by phase rate. |
| `0x100580B0` | Reads motion phase limit and duration ratio for scheduler-driven playback. |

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
| 1542–1660 (119 files) | `ROM/4/88.DAT` to `ROM/128/78.DAT` | 5424 to 1158896 |
| 1664–1770 (107 files) | `ROM/5/33.DAT` to `ROM/136/29.DAT` | 76816 to 1256192 |
| 1776–1811 (36 files) | `ROM/5/109.DAT` to `ROM/6/16.DAT` | 419216 to 942224 |
| 1816–1817 (2 files) | `ROM/288/84.DAT` to `ROM/288/85.DAT` | 846976 to 1300432 |
| 1823 | `ROM/313/36.DAT` | 290480 |
| 1826–1852 (27 files) | `ROM/258/57.DAT` to `ROM/6/53.DAT` | 5424 to 1623520 |
| 1864 | `ROM/6/54.DAT` | 325424 |
| 1869–2101 (233 files) | `ROM/9/90.DAT` to `ROM/7/82.DAT` | 5424 to 2064032 |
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
| 2395–2460 (66 files) | `ROM/168/94.DAT` to `ROM3/10/45.DAT` | 5424 to 3115120 |
| 2470–2508 (39 files) | `ROM3/10/55.DAT` to `ROM2/22/54.DAT` | 5424 to 1180800 |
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
| 3400–3415 (16 files) | `ROM/97/97.DAT` to `ROM/97/112.DAT` | 42480 to 269424 |
| 3420–3426 (7 files) | `ROM/363/23.DAT` to `ROM/313/74.DAT` | 93328 to 338768 |
| 3429 | `ROM/363/24.DAT` | 130048 |
| 3434 | `ROM/161/47.DAT` | 132128 |
| 3436 | `ROM/161/49.DAT` | 83184 |
| 3457 | `ROM/161/70.DAT` | 73952 |
| 3460 | `ROM/161/73.DAT` | 96112 |
| 3462 | `ROM/161/75.DAT` | 109136 |
| 3487 | `ROM/161/101.DAT` | 132000 |
| 3490 | `ROM/161/104.DAT` | 154448 |
| 3495 | `ROM/161/109.DAT` | 92304 |
| 3509 | `ROM/161/123.DAT` | 97904 |
| 3557 | `ROM/162/99.DAT` | 186640 |
| 3559 | `ROM/164/86.DAT` | 116480 |
| 3561 | `ROM/165/95.DAT` | 128768 |
| 3571–3572 (2 files) | `ROM/196/61.DAT` to `ROM/196/101.DAT` | 105008 to 166096 |
| 3592 | `ROM/247/0.DAT` | 128304 |
| 3599 | `ROM/247/7.DAT` | 212240 |
| 3601 | `ROM/255/30.DAT` | 197104 |
| 3757 | `ROM/326/84.DAT` | 446896 |
| 3797 | `ROM/335/19.DAT` | 155392 |
| 3901–3903 (3 files) | `ROM/13/39.DAT` to `ROM/13/41.DAT` | 69504 to 114768 |
| 3906–3908 (3 files) | `ROM/13/44.DAT` to `ROM/13/46.DAT` | 79072 to 169408 |
| 3910–3915 (6 files) | `ROM/13/48.DAT` to `ROM/13/53.DAT` | 88720 to 199360 |
| 3917 | `ROM/13/55.DAT` | 131808 |
| 3923–3929 (7 files) | `ROM/97/120.DAT` to `ROM/13/62.DAT` | 85520 to 215904 |
| 3932–3935 (4 files) | `ROM/13/65.DAT` to `ROM/13/68.DAT` | 101536 to 151504 |
| 3937 | `ROM/142/103.DAT` | 127344 |
| 3945–3946 (2 files) | `ROM/13/73.DAT` to `ROM/13/74.DAT` | 90736 to 96544 |
| 3948–3950 (3 files) | `ROM/13/75.DAT` to `ROM/13/77.DAT` | 57904 to 105056 |
| 3953–3956 (4 files) | `ROM/13/79.DAT` to `ROM/13/82.DAT` | 46736 to 109488 |
| 3960–3961 (2 files) | `ROM/13/85.DAT` to `ROM/13/86.DAT` | 167552 to 191216 |
| 3963–3966 (4 files) | `ROM/13/87.DAT` to `ROM/13/90.DAT` | 46784 to 108336 |
| 3968–3969 (2 files) | `ROM/13/91.DAT` to `ROM/131/9.DAT` | 46864 to 70832 |
| 3972–3973 (2 files) | `ROM/13/92.DAT` to `ROM/13/93.DAT` | 105424 to 107872 |
| 3975–3976 (2 files) | `ROM/13/94.DAT` to `ROM/13/95.DAT` | 115840 to 148160 |
| 3978–3982 (5 files) | `ROM/13/96.DAT` to `ROM/13/100.DAT` | 36816 to 105424 |
| 3984 | `ROM/13/102.DAT` | 87728 |
| 3988–3989 (2 files) | `ROM/13/106.DAT` to `ROM/13/107.DAT` | 56032 to 63728 |
| 3995–3999 (5 files) | `ROM/13/112.DAT` to `ROM/13/116.DAT` | 61600 to 161024 |
| 4001–4002 (2 files) | `ROM/13/118.DAT` to `ROM/13/119.DAT` | 78144 to 79968 |
| 4004–4008 (5 files) | `ROM/13/121.DAT` to `ROM/13/125.DAT` | 70960 to 157968 |
| 4011–4013 (3 files) | `ROM/14/0.DAT` to `ROM/14/2.DAT` | 58272 to 99376 |
| 4015–4016 (2 files) | `ROM/14/4.DAT` to `ROM/14/5.DAT` | 80320 to 83264 |
| 4019–4024 (6 files) | `ROM/14/8.DAT` to `ROM/14/13.DAT` | 78928 to 107744 |
| 4036–4039 (4 files) | `ROM/14/15.DAT` to `ROM/14/18.DAT` | 53952 to 131136 |
| 4043–4047 (5 files) | `ROM/14/19.DAT` to `ROM/14/23.DAT` | 127904 to 243216 |
| 4052–4054 (3 files) | `ROM/14/26.DAT` to `ROM/14/28.DAT` | 58672 to 128096 |
| 4059–4061 (3 files) | `ROM/14/31.DAT` to `ROM/14/33.DAT` | 66832 to 93968 |
| 4064–4065 (2 files) | `ROM/14/35.DAT` to `ROM/14/36.DAT` | 70032 to 82480 |
| 4067 | `ROM/14/37.DAT` | 85968 |
| 4069 | `ROM/14/39.DAT` | 72352 |
| 4072–4073 (2 files) | `ROM/14/42.DAT` to `ROM/14/43.DAT` | 47984 to 87360 |
| 4075–4077 (3 files) | `ROM/14/45.DAT` to `ROM/14/47.DAT` | 105360 to 150320 |
| 4081–4084 (4 files) | `ROM/14/48.DAT` to `ROM/142/105.DAT` | 118400 to 214880 |
| 4086–4087 (2 files) | `ROM/14/50.DAT` to `ROM/14/51.DAT` | 58608 to 85456 |
| 4089 | `ROM/14/53.DAT` | 66480 |
| 4093–4097 (5 files) | `ROM/14/56.DAT` to `ROM/14/60.DAT` | 67056 to 141536 |
| 4099 | `ROM/14/62.DAT` | 54336 |
| 4101–4102 (2 files) | `ROM/142/106.DAT` to `ROM/14/64.DAT` | 72976 to 126368 |
| 4104 | `ROM/14/66.DAT` | 73680 |
| 4106–4107 (2 files) | `ROM/14/68.DAT` to `ROM/14/69.DAT` | 154416 to 168688 |
| 4109–4110 (2 files) | `ROM/14/70.DAT` to `ROM/14/71.DAT` | 95824 to 149024 |
| 4112–4114 (3 files) | `ROM/14/73.DAT` to `ROM/14/75.DAT` | 69296 to 80544 |
| 4116–4118 (3 files) | `ROM/14/76.DAT` to `ROM/14/78.DAT` | 82144 to 93024 |
| 4122 | `ROM/14/82.DAT` | 90592 |
| 4128–4129 (2 files) | `ROM/14/84.DAT` to `ROM/14/85.DAT` | 59008 to 85360 |
| 4133 | `ROM/14/88.DAT` | 101664 |
| 4153–4154 (2 files) | `ROM/14/97.DAT` to `ROM/14/98.DAT` | 51552 to 81008 |
| 4157–4158 (2 files) | `ROM/14/99.DAT` to `ROM/95/81.DAT` | 126000 to 142192 |
| 4167 | `ROM/14/103.DAT` | 91936 |
| 4175–4180 (6 files) | `ROM/142/109.DAT` to `ROM/14/108.DAT` | 66576 to 186960 |
| 4182–4183 (2 files) | `ROM/14/110.DAT` to `ROM/14/111.DAT` | 77152 to 87488 |
| 4185–4195 (11 files) | `ROM/14/112.DAT` to `ROM/14/118.DAT` | 78912 to 155680 |
| 4198 | `ROM/14/121.DAT` | 79648 |
| 4203 | `ROM/14/124.DAT` | 115856 |
| 4206–4207 (2 files) | `ROM/14/126.DAT` to `ROM/14/127.DAT` | 102144 to 165696 |
| 4210–4213 (4 files) | `ROM/15/1.DAT` to `ROM/136/61.DAT` | 109776 to 137728 |
| 4216 | `ROM/136/63.DAT` | 229264 |
| 4219–4224 (6 files) | `ROM/136/66.DAT` to `ROM/136/71.DAT` | 99712 to 180192 |
| 4227–4231 (5 files) | `ROM/15/3.DAT` to `ROM/15/7.DAT` | 70624 to 146928 |
| 4235–4238 (4 files) | `ROM/15/9.DAT` to `ROM/136/73.DAT` | 74640 to 150624 |
| 4240–4243 (4 files) | `ROM/136/75.DAT` to `ROM/136/78.DAT` | 75120 to 190224 |
| 4249–4253 (5 files) | `ROM/15/11.DAT` to `ROM/15/15.DAT` | 49696 to 120912 |
| 4255–4259 (5 files) | `ROM/15/17.DAT` to `ROM/15/21.DAT` | 63280 to 154224 |
| 4261–4264 (4 files) | `ROM/15/22.DAT` to `ROM/15/25.DAT` | 84912 to 141936 |
| 4266–4267 (2 files) | `ROM/15/26.DAT` to `ROM/15/27.DAT` | 92592 to 108448 |
| 4272–4283 (12 files) | `ROM/15/28.DAT` to `ROM/15/39.DAT` | 38288 to 404912 |
| 4286–4298 (13 files) | `ROM/15/40.DAT` to `ROM/97/16.DAT` | 94464 to 171056 |
| 4301–4303 (3 files) | `ROM/172/84.DAT` to `ROM/15/53.DAT` | 81632 to 115456 |
| 4305–4316 (12 files) | `ROM/15/34.DAT` to `ROM/15/65.DAT` | 60880 to 404912 |
| 4318–4321 (4 files) | `ROM/15/67.DAT` to `ROM/15/70.DAT` | 81728 to 150416 |
| 4323–4326 (4 files) | `ROM/15/72.DAT` to `ROM/15/75.DAT` | 117696 to 146528 |
| 4329 | `ROM/15/78.DAT` | 95024 |
| 4331 | `ROM/15/80.DAT` | 72288 |
| 4340–4348 (9 files) | `ROM/157/124.DAT` to `ROM/158/4.DAT` | 87696 to 98480 |
| 4352–4354 (3 files) | `ROM/158/6.DAT` to `ROM/158/8.DAT` | 95424 to 99264 |
| 4358–4359 (2 files) | `ROM/146/123.DAT` to `ROM/146/124.DAT` | 65488 to 74880 |
| 4361–4362 (2 files) | `ROM/159/33.DAT` to `ROM/159/34.DAT` | 111680 to 123968 |
| 4365–4372 (8 files) | `ROM/159/37.DAT` to `ROM/142/122.DAT` | 69648 to 179072 |
| 4374–4383 (10 files) | `ROM/142/124.DAT` to `ROM/119/87.DAT` | 64464 to 134256 |
| 4385–4386 (2 files) | `ROM/97/121.DAT` to `ROM/97/122.DAT` | 113104 to 143120 |
| 4388–4402 (15 files) | `ROM/97/124.DAT` to `ROM2/23/87.DAT` | 91344 to 165968 |
| 5036–5037 (2 files) | `ROM/16/98.DAT` to `ROM/16/99.DAT` | 74304 to 126288 |
| 5083 | `ROM2/23/107.DAT` | 228288 |
| 5098–5109 (12 files) | `ROM2/23/122.DAT` to `ROM2/24/5.DAT` | 42480 to 226464 |
| 7072–7076 (5 files) | `ROM/27/82.DAT` to `ROM/27/86.DAT` | 101024 to 1686976 |
| 9672–10081 (410 files) | `ROM/32/13.DAT` to `ROM/259/118.DAT` | 18704 to 794208 |
| 10083 | `ROM/338/97.DAT` | 566512 |
| 10085–10252 (168 files) | `ROM/335/36.DAT` to `ROM/32/62.DAT` | 960 to 1678320 |
| 12848–13257 (410 files) | `ROM/36/117.DAT` to `ROM/260/13.DAT` | 15488 to 835872 |
| 13259 | `ROM/338/100.DAT` | 578592 |
| 13261–13428 (168 files) | `ROM/335/39.DAT` to `ROM/37/35.DAT` | 928 to 2016880 |
| 16024–16433 (410 files) | `ROM/41/84.DAT` to `ROM/260/36.DAT` | 39552 to 908928 |
| 16435 | `ROM/338/103.DAT` | 590016 |
| 16437–16604 (168 files) | `ROM/335/42.DAT` to `ROM/42/8.DAT` | 928 to 1841056 |
| 19200–19609 (410 files) | `ROM/46/57.DAT` to `ROM/260/59.DAT` | 19248 to 851232 |
| 19611–19780 (170 files) | `ROM/338/106.DAT` to `ROM/46/97.DAT` | 928 to 1688832 |
| 22376–22785 (410 files) | `ROM/51/19.DAT` to `ROM/260/82.DAT` | 45312 to 643936 |
| 22787 | `ROM/338/109.DAT` | 561120 |
| 22789–22951 (163 files) | `ROM/335/48.DAT` to `ROM/143/32.DAT` | 928 to 420000 |
| 22984–23009 (26 files) | `ROM/51/71.DAT` to `ROM/260/105.DAT` | 45312 to 419392 |
| 23011 | `ROM/338/112.DAT` | 561120 |
| 23013–23180 (168 files) | `ROM/335/51.DAT` to `ROM/51/93.DAT` | 928 to 1921856 |
| 25776–26185 (410 files) | `ROM/56/14.DAT` to `ROM/261/0.DAT` | 16928 to 759616 |
| 26187 | `ROM/338/115.DAT` | 599376 |
| 26189–26356 (168 files) | `ROM/335/54.DAT` to `ROM/56/63.DAT` | 1088 to 2059024 |
| 28952–29361 (410 files) | `ROM/60/112.DAT` to `ROM/261/23.DAT` | 17648 to 774544 |
| 29363 | `ROM/338/118.DAT` | 593664 |
| 29365–29527 (163 files) | `ROM/335/57.DAT` to `ROM/143/46.DAT` | 1088 to 523824 |
| 29912 | `ROM/61/58.DAT` | 70192 |
| 30304 | `ROM/61/85.DAT` | 91168 |
| 30696 | `ROM/61/110.DAT` | 69600 |
| 32104 | `ROM/68/76.DAT` | 87024 |
| 32109–32110 (2 files) | `ROM/68/81.DAT` to `ROM/68/82.DAT` | 51200 to 253968 |
| 32114–32120 (7 files) | `ROM/68/86.DAT` to `ROM/128/6.DAT` | 75376 to 308656 |
| 32122–32126 (5 files) | `ROM/128/8.DAT` to `ROM/68/98.DAT` | 103120 to 324240 |
| 32128–32129 (2 files) | `ROM/128/10.DAT` to `ROM/68/101.DAT` | 118496 to 141136 |
| 32133–32134 (2 files) | `ROM/128/11.DAT` to `ROM/68/106.DAT` | 138032 to 254128 |
| 32139–32140 (2 files) | `ROM/68/111.DAT` to `ROM/68/112.DAT` | 36624 to 139344 |
| 32158–32161 (4 files) | `ROM/100/16.DAT` to `ROM/69/5.DAT` | 121840 to 311168 |
| 32164–32169 (6 files) | `ROM/69/8.DAT` to `ROM/69/13.DAT` | 92176 to 536816 |
| 32174–32175 (2 files) | `ROM/69/18.DAT` to `ROM/69/19.DAT` | 52336 to 424304 |
| 32179–32182 (4 files) | `ROM/69/23.DAT` to `ROM/69/26.DAT` | 96576 to 409616 |
| 32184–32192 (9 files) | `ROM/69/28.DAT` to `ROM/69/36.DAT` | 55376 to 337616 |
| 32194–32196 (3 files) | `ROM/69/38.DAT` to `ROM/69/40.DAT` | 199216 to 324688 |
| 32199–32204 (6 files) | `ROM/69/43.DAT` to `ROM/69/48.DAT` | 119392 to 295024 |
| 32209–32212 (4 files) | `ROM/69/53.DAT` to `ROM/69/56.DAT` | 34096 to 383024 |
| 32214–32215 (2 files) | `ROM/69/58.DAT` to `ROM/69/59.DAT` | 195888 to 265920 |
| 32219–32226 (8 files) | `ROM/69/63.DAT` to `ROM/69/70.DAT` | 86752 to 306864 |
| 32229–32231 (3 files) | `ROM/69/73.DAT` to `ROM/69/75.DAT` | 258800 to 396064 |
| 32234–32236 (3 files) | `ROM/69/78.DAT` to `ROM/69/80.DAT` | 30016 to 169360 |
| 32239 | `ROM/69/83.DAT` | 430016 |
| 32244–32252 (9 files) | `ROM/69/88.DAT` to `ROM/69/96.DAT` | 40352 to 351312 |
| 32254 | `ROM/69/98.DAT` | 278128 |
| 32259–32260 (2 files) | `ROM/69/103.DAT` to `ROM/69/104.DAT` | 145504 to 235056 |
| 32264–32265 (2 files) | `ROM/69/108.DAT` to `ROM/69/109.DAT` | 60496 to 172560 |
| 32269–32280 (12 files) | `ROM/69/113.DAT` to `ROM/69/124.DAT` | 36240 to 334528 |
| 32283–32287 (5 files) | `ROM/100/17.DAT` to `ROM/70/3.DAT` | 119776 to 202960 |
| 32289–32296 (8 files) | `ROM/70/5.DAT` to `ROM/70/12.DAT` | 54640 to 478672 |
| 32304–32310 (7 files) | `ROM/70/20.DAT` to `ROM/70/26.DAT` | 80464 to 392912 |
| 32319–32327 (9 files) | `ROM/70/35.DAT` to `ROM/70/43.DAT` | 64976 to 357168 |
| 32329–32333 (5 files) | `ROM/122/25.DAT` to `ROM/122/29.DAT` | 49904 to 282416 |
| 32337–32344 (8 files) | `ROM/70/50.DAT` to `ROM/70/57.DAT` | 103376 to 252416 |
| 32347–32371 (25 files) | `ROM/70/60.DAT` to `ROM/70/84.DAT` | 4400 to 446032 |
| 32380–32385 (6 files) | `ROM/70/93.DAT` to `ROM/70/98.DAT` | 275232 to 343712 |
| 32394–32395 (2 files) | `ROM/122/34.DAT` to `ROM/122/35.DAT` | 83504 to 83504 |
| 32400–32413 (14 files) | `ROM/70/113.DAT` to `ROM/70/126.DAT` | 95808 to 458800 |
| 32420–32425 (6 files) | `ROM/71/5.DAT` to `ROM/71/10.DAT` | 61136 to 296992 |
| 32428–32429 (2 files) | `ROM/122/36.DAT` to `ROM/122/37.DAT` | 135648 to 135648 |
| 32440–32457 (18 files) | `ROM/71/25.DAT` to `ROM/71/42.DAT` | 83520 to 595104 |
| 32460–32477 (18 files) | `ROM/71/45.DAT` to `ROM/71/62.DAT` | 35104 to 323648 |
| 32480–32489 (10 files) | `ROM/71/65.DAT` to `ROM/71/74.DAT` | 86032 to 413520 |
| 32500–32509 (10 files) | `ROM/71/85.DAT` to `ROM/71/94.DAT` | 33024 to 255760 |
| 32512–32514 (3 files) | `ROM/122/44.DAT` to `ROM3/4/44.DAT` | 69040 to 281776 |
| 32519–32538 (20 files) | `ROM/222/26.DAT` to `ROM3/4/68.DAT` | 53632 to 474384 |
| 32544–32557 (14 files) | `ROM3/4/74.DAT` to `ROM3/4/87.DAT` | 102624 to 519280 |
| 32559–32590 (32 files) | `ROM3/4/89.DAT` to `ROM3/4/120.DAT` | 68592 to 551440 |
| 32594–32601 (8 files) | `ROM3/4/124.DAT` to `ROM3/5/123.DAT` | 11472 to 560608 |
| 32603–32608 (6 files) | `ROM3/8/60.DAT` to `ROM3/8/65.DAT` | 200048 to 499056 |
| 32611–32623 (13 files) | `ROM3/8/68.DAT` to `ROM/71/106.DAT` | 56208 to 521760 |
| 32645–32655 (11 files) | `ROM/72/0.DAT` to `ROM/72/10.DAT` | 5600 to 84944 |
| 32680–32687 (8 files) | `ROM/72/35.DAT` to `ROM/72/42.DAT` | 8848 to 18528 |
| 32712–32727 (16 files) | `ROM/72/67.DAT` to `ROM/122/45.DAT` | 129712 to 436592 |
| 32729–32747 (19 files) | `ROM/122/47.DAT` to `ROM/122/49.DAT` | 70688 to 448880 |
| 32750–32778 (29 files) | `ROM/72/105.DAT` to `ROM/73/5.DAT` | 27136 to 496512 |
| 32780–32795 (16 files) | `ROM/73/7.DAT` to `ROM/73/22.DAT` | 19888 to 429376 |
| 32797 | `ROM/122/52.DAT` | 56608 |
| 32799–32817 (19 files) | `ROM/122/54.DAT` to `ROM/122/56.DAT` | 12768 to 88352 |
| 32820–32848 (29 files) | `ROM/73/47.DAT` to `ROM/73/75.DAT` | 5840 to 84448 |
| 32850–32865 (16 files) | `ROM/73/77.DAT` to `ROM/73/92.DAT` | 4928 to 66624 |
| 32867 | `ROM/122/59.DAT` | 56608 |
| 32869–32887 (19 files) | `ROM/122/61.DAT` to `ROM/122/63.DAT` | 9648 to 97696 |
| 32890–32913 (24 files) | `ROM/73/117.DAT` to `ROM/74/12.DAT` | 5840 to 98544 |
| 32915–32918 (4 files) | `ROM/74/14.DAT` to `ROM/74/17.DAT` | 6016 to 54096 |
| 32920–32921 (2 files) | `ROM/74/19.DAT` to `ROM/74/20.DAT` | 4320 to 52208 |
| 33228–33286 (59 files) | `ROM/76/30.DAT` to `ROM/269/93.DAT` | 120560 to 698288 |
| 33288–33331 (44 files) | `ROM/76/61.DAT` to `ROM/272/33.DAT` | 96224 to 651632 |
| 33333–33361 (29 files) | `ROM/76/83.DAT` to `ROM/268/60.DAT` | 105440 to 498112 |
| 33363–33391 (29 files) | `ROM/76/97.DAT` to `ROM/270/113.DAT` | 79712 to 441600 |
| 33393–33406 (14 files) | `ROM/100/47.DAT` to `ROM/268/61.DAT` | 108624 to 510848 |
| 33408–33412 (5 files) | `ROM/76/104.DAT` to `ROM/76/108.DAT` | 44784 to 210272 |
| 33417 | `ROM/147/8.DAT` | 121696 |
| 33428–33458 (31 files) | `ROM/95/5.DAT` to `ROM/244/62.DAT` | 106512 to 313584 |
| 33460–33475 (16 files) | `ROM/255/51.DAT` to `ROM/147/11.DAT` | 120976 to 859504 |
| 33484–33542 (59 files) | `ROM/76/124.DAT` to `ROM/269/95.DAT` | 11232 to 49200 |
| 33544–33587 (44 files) | `ROM/77/27.DAT` to `ROM/272/35.DAT` | 4224 to 44368 |
| 33589–33617 (29 files) | `ROM/77/49.DAT` to `ROM/268/65.DAT` | 8128 to 45984 |
| 33619–33647 (29 files) | `ROM/77/63.DAT` to `ROM/270/115.DAT` | 5728 to 39840 |
| 33649–33662 (14 files) | `ROM/100/106.DAT` to `ROM/268/66.DAT` | 11600 to 41024 |
| 33664–33668 (5 files) | `ROM/77/70.DAT` to `ROM/77/74.DAT` | 8016 to 8128 |
| 33673 | `ROM/147/12.DAT` | 9488 |
| 33684–33714 (31 files) | `ROM/95/8.DAT` to `ROM/244/67.DAT` | 11056 to 19904 |
| 33716–33736 (21 files) | `ROM/255/56.DAT` to `ROM/147/65.DAT` | 3296 to 36656 |
| 33740–33798 (59 files) | `ROM/77/80.DAT` to `ROM/269/97.DAT` | 9600 to 42672 |
| 33800–33843 (44 files) | `ROM/77/111.DAT` to `ROM/272/37.DAT` | 3824 to 37680 |
| 33845–33873 (29 files) | `ROM/78/5.DAT` to `ROM/268/70.DAT` | 7408 to 38000 |
| 33875–33903 (29 files) | `ROM/78/19.DAT` to `ROM/270/117.DAT` | 5936 to 33760 |
| 33905–33918 (14 files) | `ROM/101/27.DAT` to `ROM/268/71.DAT` | 10208 to 35168 |
| 33920–33924 (5 files) | `ROM/78/26.DAT` to `ROM/78/30.DAT` | 7376 to 7408 |
| 33929 | `ROM/147/16.DAT` | 7856 |
| 33940–33970 (31 files) | `ROM/95/11.DAT` to `ROM/244/72.DAT` | 9136 to 15136 |
| 33972–33992 (21 files) | `ROM/255/61.DAT` to `ROM/147/70.DAT` | 2864 to 38144 |
| 33996–34054 (59 files) | `ROM/78/36.DAT` to `ROM/269/99.DAT` | 125376 to 713520 |
| 34056–34099 (44 files) | `ROM/78/67.DAT` to `ROM/272/39.DAT` | 97024 to 654048 |
| 34101–34129 (29 files) | `ROM/78/89.DAT` to `ROM/268/75.DAT` | 109840 to 495376 |
| 34131–34159 (29 files) | `ROM/78/103.DAT` to `ROM/270/119.DAT` | 83520 to 445040 |
| 34161–34174 (14 files) | `ROM/101/76.DAT` to `ROM/268/76.DAT` | 111520 to 525360 |
| 34176–34180 (5 files) | `ROM/78/110.DAT` to `ROM/78/114.DAT` | 47616 to 213104 |
| 34196–34226 (31 files) | `ROM/95/14.DAT` to `ROM/244/77.DAT` | 107120 to 316736 |
| 34228–34240 (13 files) | `ROM/255/66.DAT` to `ROM/168/33.DAT` | 152224 to 899168 |
| 34252–34310 (59 files) | `ROM/78/120.DAT` to `ROM/269/101.DAT` | 7008 to 31184 |
| 34312–34355 (44 files) | `ROM/79/23.DAT` to `ROM/272/41.DAT` | 2848 to 35856 |
| 34357–34385 (29 files) | `ROM/79/45.DAT` to `ROM/268/80.DAT` | 4608 to 34688 |
| 34387–34415 (29 files) | `ROM/79/59.DAT` to `ROM/270/121.DAT` | 4240 to 35632 |
| 34417–34430 (14 files) | `ROM/102/7.DAT` to `ROM/268/81.DAT` | 5792 to 31936 |
| 34432–34436 (5 files) | `ROM/79/66.DAT` to `ROM/79/70.DAT` | 4256 to 4608 |
| 34452–34482 (31 files) | `ROM/95/17.DAT` to `ROM/244/82.DAT` | 6640 to 11312 |
| 34484–34496 (13 files) | `ROM/255/71.DAT` to `ROM/168/35.DAT` | 8128 to 42272 |
| 34508–34566 (59 files) | `ROM/79/76.DAT` to `ROM/269/103.DAT` | 14784 to 64816 |
| 34568–34611 (44 files) | `ROM/79/107.DAT` to `ROM/272/43.DAT` | 4976 to 60384 |
| 34613–34641 (29 files) | `ROM/80/1.DAT` to `ROM/268/85.DAT` | 12144 to 61744 |
| 34643–34671 (29 files) | `ROM/80/15.DAT` to `ROM/270/123.DAT` | 5872 to 54432 |
| 34673–34686 (14 files) | `ROM/102/56.DAT` to `ROM/268/86.DAT` | 15536 to 51504 |
| 34688–34692 (5 files) | `ROM/80/22.DAT` to `ROM/80/26.DAT` | 11792 to 12144 |
| 34708–34738 (31 files) | `ROM/95/20.DAT` to `ROM/244/87.DAT` | 13760 to 30752 |
| 34740–34752 (13 files) | `ROM/255/76.DAT` to `ROM/168/37.DAT` | 17056 to 42272 |
| 34764–34822 (59 files) | `ROM/80/32.DAT` to `ROM/269/105.DAT` | 127520 to 730384 |
| 34824–34867 (44 files) | `ROM/80/63.DAT` to `ROM/272/45.DAT` | 97904 to 669296 |
| 34869–34897 (29 files) | `ROM/80/85.DAT` to `ROM/268/90.DAT` | 115872 to 498624 |
| 34899–34927 (29 files) | `ROM/80/99.DAT` to `ROM/270/125.DAT` | 80016 to 451024 |
| 34929–34942 (14 files) | `ROM/102/105.DAT` to `ROM/268/91.DAT` | 117392 to 550512 |
| 34944–34948 (5 files) | `ROM/80/106.DAT` to `ROM/80/110.DAT` | 46944 to 212432 |
| 34953 | `ROM/80/115.DAT` | 120992 |
| 34964–34994 (31 files) | `ROM/95/23.DAT` to `ROM/244/92.DAT` | 106656 to 331920 |
| 34996–35011 (16 files) | `ROM/255/81.DAT` to `ROM/140/45.DAT` | 143376 to 896976 |
| 35017 | `ROM/165/90.DAT` | 246160 |
| 35020–35078 (59 files) | `ROM/80/117.DAT` to `ROM/269/107.DAT` | 12528 to 53680 |
| 35080–35123 (44 files) | `ROM/81/20.DAT` to `ROM/272/47.DAT` | 4448 to 49888 |
| 35125–35153 (29 files) | `ROM/81/42.DAT` to `ROM/268/95.DAT` | 10864 to 50992 |
| 35155–35183 (29 files) | `ROM/81/56.DAT` to `ROM/270/127.DAT` | 7472 to 45152 |
| 35185–35198 (14 files) | `ROM/103/36.DAT` to `ROM/268/96.DAT` | 12064 to 45936 |
| 35200–35204 (5 files) | `ROM/81/63.DAT` to `ROM/81/67.DAT` | 9824 to 10864 |
| 35209 | `ROM/81/72.DAT` | 11328 |
| 35220–35250 (31 files) | `ROM/95/26.DAT` to `ROM/244/97.DAT` | 11840 to 24880 |
| 35252–35273 (22 files) | `ROM/255/86.DAT` to `ROM/165/92.DAT` | 10672 to 42272 |
| 35276–35334 (59 files) | `ROM/81/74.DAT` to `ROM/269/109.DAT` | 9744 to 43408 |
| 35336–35379 (44 files) | `ROM/81/105.DAT` to `ROM/272/49.DAT` | 3680 to 41568 |
| 35381–35409 (29 files) | `ROM/81/127.DAT` to `ROM/268/100.DAT` | 8288 to 40016 |
| 35411–35439 (29 files) | `ROM/82/13.DAT` to `ROM/271/1.DAT` | 6128 to 39104 |
| 35441–35454 (14 files) | `ROM/103/85.DAT` to `ROM/268/101.DAT` | 9712 to 40032 |
| 35456–35460 (5 files) | `ROM/82/20.DAT` to `ROM/82/24.DAT` | 7536 to 8288 |
| 35465 | `ROM/82/29.DAT` | 9088 |
| 35476–35506 (31 files) | `ROM/95/29.DAT` to `ROM/244/102.DAT` | 8512 to 20288 |
| 35508–35529 (22 files) | `ROM/255/91.DAT` to `ROM/165/94.DAT` | 7696 to 42272 |
| 35532–35590 (59 files) | `ROM/82/31.DAT` to `ROM/269/111.DAT` | 129632 to 705120 |
| 35592–35635 (44 files) | `ROM/82/62.DAT` to `ROM/272/51.DAT` | 98016 to 663280 |
| 35637–35665 (29 files) | `ROM/82/84.DAT` to `ROM/268/105.DAT` | 117088 to 510128 |
| 35667–35695 (29 files) | `ROM/82/98.DAT` to `ROM/271/3.DAT` | 84304 to 449104 |
| 35697–35710 (14 files) | `ROM/104/6.DAT` to `ROM/268/106.DAT` | 113472 to 534608 |
| 35712–35716 (5 files) | `ROM/82/105.DAT` to `ROM/82/109.DAT` | 47936 to 213424 |
| 35732–35762 (31 files) | `ROM/95/32.DAT` to `ROM/244/107.DAT` | 108048 to 322224 |
| 35764–35776 (13 files) | `ROM/255/96.DAT` to `ROM/168/39.DAT` | 152752 to 874944 |
| 35788–35846 (59 files) | `ROM/82/115.DAT` to `ROM/269/113.DAT` | 15232 to 66800 |
| 35848–35891 (44 files) | `ROM/83/18.DAT` to `ROM/272/53.DAT` | 5280 to 64672 |
| 35893–35904 (12 files) | `ROM/83/40.DAT` to `ROM/255/99.DAT` | 16848 to 37200 |
| 35906–35921 (16 files) | `ROM/316/38.DAT` to `ROM/268/110.DAT` | 13248 to 44432 |
| 35923–35951 (29 files) | `ROM/83/54.DAT` to `ROM/271/5.DAT` | 8368 to 59040 |
| 35953–35966 (14 files) | `ROM/104/65.DAT` to `ROM/268/111.DAT` | 16464 to 55952 |
| 35968–35972 (5 files) | `ROM/83/61.DAT` to `ROM/83/65.DAT` | 12128 to 13248 |
| 35988–36018 (31 files) | `ROM/95/35.DAT` to `ROM/244/112.DAT` | 11040 to 32864 |
| 36020–36032 (13 files) | `ROM/255/101.DAT` to `ROM/168/41.DAT` | 17872 to 42768 |
| 36044–36102 (59 files) | `ROM/83/71.DAT` to `ROM/269/115.DAT` | 15424 to 67184 |
| 36104–36147 (44 files) | `ROM/83/102.DAT` to `ROM/272/55.DAT` | 5184 to 63888 |
| 36149–36177 (29 files) | `ROM/83/124.DAT` to `ROM/268/115.DAT` | 13248 to 64736 |
| 36179–36207 (29 files) | `ROM/84/10.DAT` to `ROM/271/7.DAT` | 8528 to 57792 |
| 36209–36222 (14 files) | `ROM/104/114.DAT` to `ROM/268/116.DAT` | 16240 to 55024 |
| 36224–36228 (5 files) | `ROM/84/17.DAT` to `ROM/84/21.DAT` | 11952 to 13248 |
| 36244–36274 (31 files) | `ROM/95/38.DAT` to `ROM/244/117.DAT` | 13808 to 32560 |
| 36276–36288 (13 files) | `ROM/255/106.DAT` to `ROM/168/43.DAT` | 18112 to 42768 |
| 36300–36358 (59 files) | `ROM/84/27.DAT` to `ROM/269/117.DAT` | 104144 to 679376 |
| 36360–36403 (44 files) | `ROM/84/58.DAT` to `ROM/272/57.DAT` | 88560 to 643856 |
| 36405–36433 (29 files) | `ROM/84/80.DAT` to `ROM/268/120.DAT` | 84144 to 456720 |
| 36435–36463 (29 files) | `ROM/84/94.DAT` to `ROM/271/9.DAT` | 66032 to 434592 |
| 36465–36478 (14 files) | `ROM/105/35.DAT` to `ROM/268/121.DAT` | 85904 to 511936 |
| 36480–36484 (5 files) | `ROM/84/101.DAT` to `ROM/84/105.DAT` | 47776 to 213264 |
| 36489 | `ROM/147/20.DAT` | 99376 |
| 36500–36530 (31 files) | `ROM/95/41.DAT` to `ROM/244/122.DAT` | 81264 to 312048 |
| 36532–36547 (16 files) | `ROM/255/111.DAT` to `ROM/147/23.DAT` | 103232 to 853184 |
| 36556–36614 (59 files) | `ROM/84/111.DAT` to `ROM/269/119.DAT` | 9488 to 45008 |
| 36616–36659 (44 files) | `ROM/85/14.DAT` to `ROM/272/59.DAT` | 3888 to 41568 |
| 36661–36689 (29 files) | `ROM/85/36.DAT` to `ROM/268/125.DAT` | 8288 to 40528 |
| 36691–36719 (29 files) | `ROM/85/50.DAT` to `ROM/271/11.DAT` | 6528 to 39248 |
| 36721–36734 (14 files) | `ROM/105/94.DAT` to `ROM/268/126.DAT` | 10208 to 36368 |
| 36736–36740 (5 files) | `ROM/85/57.DAT` to `ROM/85/61.DAT` | 7536 to 8288 |
| 36745 | `ROM/147/24.DAT` | 9088 |
| 36756–36786 (31 files) | `ROM/95/44.DAT` to `ROM/244/127.DAT` | 10048 to 20288 |
| 36788–36808 (21 files) | `ROM/255/116.DAT` to `ROM/147/80.DAT` | 5488 to 26688 |
| 36812–36870 (59 files) | `ROM/85/67.DAT` to `ROM/269/121.DAT` | 10528 to 45008 |
| 36872–36915 (44 files) | `ROM/85/98.DAT` to `ROM/272/61.DAT` | 3888 to 41568 |
| 36917–36945 (29 files) | `ROM/85/120.DAT` to `ROM/269/2.DAT` | 8288 to 40528 |
| 36947–36975 (29 files) | `ROM/86/6.DAT` to `ROM/271/13.DAT` | 6528 to 39248 |
| 36977–36990 (14 files) | `ROM/106/15.DAT` to `ROM/269/3.DAT` | 10208 to 36368 |
| 36992–36996 (5 files) | `ROM/86/13.DAT` to `ROM/86/17.DAT` | 7536 to 8288 |
| 37001 | `ROM/147/28.DAT` | 9088 |
| 37012–37042 (31 files) | `ROM/95/47.DAT` to `ROM/245/4.DAT` | 10048 to 20288 |
| 37044–37064 (21 files) | `ROM/255/121.DAT` to `ROM/147/85.DAT` | 5488 to 30256 |
| 37068–37126 (59 files) | `ROM/86/23.DAT` to `ROM/269/123.DAT` | 121216 to 747648 |
| 37128–37171 (44 files) | `ROM/86/54.DAT` to `ROM/272/63.DAT` | 97088 to 657280 |
| 37173–37201 (29 files) | `ROM/86/76.DAT` to `ROM/269/7.DAT` | 115248 to 494800 |
| 37203–37231 (29 files) | `ROM/86/90.DAT` to `ROM/271/15.DAT` | 88944 to 452864 |
| 37233–37246 (14 files) | `ROM/106/64.DAT` to `ROM/269/8.DAT` | 104336 to 546176 |
| 37248–37252 (5 files) | `ROM/86/97.DAT` to `ROM/86/101.DAT` | 53440 to 218928 |
| 37257 | `ROM/147/32.DAT` | 134112 |
| 37268–37298 (31 files) | `ROM/95/50.DAT` to `ROM/245/9.DAT` | 100688 to 325248 |
| 37300–37315 (16 files) | `ROM/255/126.DAT` to `ROM/147/35.DAT` | 135504 to 908656 |
| 37324–37382 (59 files) | `ROM/86/107.DAT` to `ROM/269/125.DAT` | 10704 to 48832 |
| 37384–37427 (44 files) | `ROM/87/10.DAT` to `ROM/272/65.DAT` | 4048 to 44432 |
| 37429–37457 (29 files) | `ROM/87/32.DAT` to `ROM/269/12.DAT` | 8080 to 42672 |
| 37459–37487 (29 files) | `ROM/87/46.DAT` to `ROM/271/17.DAT` | 5248 to 46928 |
| 37489–37502 (14 files) | `ROM/106/123.DAT` to `ROM/269/13.DAT` | 11856 to 39792 |
| 37504–37508 (5 files) | `ROM/87/53.DAT` to `ROM/87/57.DAT` | 8080 to 13600 |
| 37513 | `ROM/147/36.DAT` | 10880 |
| 37524–37554 (31 files) | `ROM/95/53.DAT` to `ROM/245/14.DAT` | 10624 to 24320 |
| 37556–37576 (21 files) | `ROM/256/3.DAT` to `ROM/147/95.DAT` | 8144 to 47584 |
| 37580–37638 (59 files) | `ROM/87/63.DAT` to `ROM/269/127.DAT` | 14720 to 79680 |
| 37640–37683 (44 files) | `ROM/87/94.DAT` to `ROM/272/67.DAT` | 6080 to 74976 |
| 37685–37713 (29 files) | `ROM/87/116.DAT` to `ROM/269/17.DAT` | 12800 to 60240 |
| 37715–37743 (29 files) | `ROM/88/2.DAT` to `ROM/271/19.DAT` | 5248 to 46928 |
| 37745–37758 (14 files) | `ROM/107/44.DAT` to `ROM/269/18.DAT` | 12224 to 56000 |
| 37760–37764 (5 files) | `ROM/88/9.DAT` to `ROM/88/13.DAT` | 13600 to 15632 |
| 37769 | `ROM/147/40.DAT` | 10880 |
| 37780–37810 (31 files) | `ROM/95/56.DAT` to `ROM/245/19.DAT` | 11712 to 23360 |
| 37812–37832 (21 files) | `ROM/256/8.DAT` to `ROM/147/100.DAT` | 10000 to 47584 |
| 37836–37894 (59 files) | `ROM/88/19.DAT` to `ROM/270/1.DAT` | 128128 to 722752 |
| 37896–37939 (44 files) | `ROM/88/50.DAT` to `ROM/272/69.DAT` | 99616 to 656880 |
| 37941–37969 (29 files) | `ROM/88/72.DAT` to `ROM/269/22.DAT` | 105888 to 490000 |
| 37971–37999 (29 files) | `ROM/88/86.DAT` to `ROM/271/21.DAT` | 85024 to 448864 |
| 38001–38014 (14 files) | `ROM/107/93.DAT` to `ROM/269/23.DAT` | 107648 to 546720 |
| 38016–38020 (5 files) | `ROM/88/93.DAT` to `ROM/88/97.DAT` | 57616 to 223104 |
| 38025 | `ROM/147/44.DAT` | 126288 |
| 38036–38066 (31 files) | `ROM/95/59.DAT` to `ROM/245/24.DAT` | 104192 to 312576 |
| 38068–38083 (16 files) | `ROM/256/13.DAT` to `ROM/147/47.DAT` | 135408 to 888960 |
| 38092–38150 (59 files) | `ROM/88/103.DAT` to `ROM/270/3.DAT` | 10272 to 43392 |
| 38152–38195 (44 files) | `ROM/89/6.DAT` to `ROM/272/71.DAT` | 3824 to 40624 |
| 38197–38225 (29 files) | `ROM/89/28.DAT` to `ROM/269/27.DAT` | 7712 to 39008 |
| 38227–38255 (29 files) | `ROM/89/42.DAT` to `ROM/271/23.DAT` | 6224 to 43024 |
| 38257–38270 (14 files) | `ROM/108/24.DAT` to `ROM/269/28.DAT` | 9680 to 35872 |
| 38272–38276 (5 files) | `ROM/89/49.DAT` to `ROM/89/53.DAT` | 7040 to 7712 |
| 38281 | `ROM/147/48.DAT` | 8432 |
| 38292–38322 (31 files) | `ROM/95/62.DAT` to `ROM/245/29.DAT` | 9888 to 18512 |
| 38324–38344 (21 files) | `ROM/256/18.DAT` to `ROM/147/110.DAT` | 5840 to 48672 |
| 38348–38406 (59 files) | `ROM/89/59.DAT` to `ROM/270/5.DAT` | 13152 to 56832 |
| 38408–38451 (44 files) | `ROM/89/90.DAT` to `ROM/272/73.DAT` | 4832 to 53152 |
| 38453–38481 (29 files) | `ROM/89/112.DAT` to `ROM/269/32.DAT` | 10848 to 52048 |
| 38483–38511 (29 files) | `ROM/89/126.DAT` to `ROM/271/25.DAT` | 7552 to 49776 |
| 38513–38526 (14 files) | `ROM/108/73.DAT` to `ROM/269/33.DAT` | 13392 to 46432 |
| 38528–38532 (5 files) | `ROM/90/5.DAT` to `ROM/90/9.DAT` | 9664 to 10848 |
| 38537 | `ROM/147/52.DAT` | 8032 |
| 38548–38578 (31 files) | `ROM/95/65.DAT` to `ROM/245/34.DAT` | 12944 to 26256 |
| 38580–38600 (21 files) | `ROM/256/23.DAT` to `ROM/147/115.DAT` | 7600 to 46864 |
| 38603–38608 (6 files) | `ROM/90/14.DAT` to `ROM/351/61.DAT` | 132288 to 611888 |
| 38635–38640 (6 files) | `ROM/90/16.DAT` to `ROM/351/62.DAT` | 9872 to 74720 |
| 38667–38672 (6 files) | `ROM/90/18.DAT` to `ROM/351/63.DAT` | 8336 to 56928 |
| 38699–38704 (6 files) | `ROM/90/20.DAT` to `ROM/351/64.DAT` | 141280 to 580448 |
| 38731–38736 (6 files) | `ROM/90/22.DAT` to `ROM/351/65.DAT` | 7760 to 54976 |
| 38763–38768 (6 files) | `ROM/90/24.DAT` to `ROM/351/66.DAT` | 15104 to 92848 |
| 38795–38800 (6 files) | `ROM/90/26.DAT` to `ROM/351/67.DAT` | 197856 to 903376 |
| 38827–38832 (6 files) | `ROM/90/28.DAT` to `ROM/351/68.DAT` | 23376 to 126464 |
| 38859–38864 (6 files) | `ROM/90/30.DAT` to `ROM/351/69.DAT` | 20032 to 86768 |
| 38891–38896 (6 files) | `ROM/90/32.DAT` to `ROM/351/70.DAT` | 153280 to 809696 |
| 38923–38928 (6 files) | `ROM/90/34.DAT` to `ROM/351/71.DAT` | 26432 to 152288 |
| 38955–38960 (6 files) | `ROM/90/36.DAT` to `ROM/351/72.DAT` | 26000 to 165008 |
| 38987–38992 (6 files) | `ROM/90/38.DAT` to `ROM/351/73.DAT` | 161808 to 666592 |
| 39019–39024 (6 files) | `ROM/90/40.DAT` to `ROM/351/74.DAT` | 17888 to 96176 |
| 39051–39056 (6 files) | `ROM/90/42.DAT` to `ROM/351/75.DAT` | 21856 to 97264 |
| 39083–39088 (6 files) | `ROM/90/44.DAT` to `ROM/351/76.DAT` | 169312 to 772672 |
| 39115–39120 (6 files) | `ROM/90/46.DAT` to `ROM/351/77.DAT` | 21840 to 124304 |
| 39147–39152 (6 files) | `ROM/90/48.DAT` to `ROM/351/78.DAT` | 23296 to 122416 |
| 39179–39184 (6 files) | `ROM/90/50.DAT` to `ROM/351/79.DAT` | 141424 to 731776 |
| 39211–39216 (6 files) | `ROM/90/52.DAT` to `ROM/351/80.DAT` | 7440 to 96784 |
| 39243–39248 (6 files) | `ROM/90/54.DAT` to `ROM/351/81.DAT` | 8464 to 270064 |
| 39275–39276 (2 files) | `ROM/90/56.DAT` to `ROM/211/25.DAT` | 244608 to 304320 |
| 39283–39298 (16 files) | `ROM/5/71.DAT` to `ROM/326/64.DAT` | 76816 to 247456 |
| 39307–39530 (224 files) | `ROM/90/58.DAT` to `ROM/91/2.DAT` | 67616 to 241824 |
| 40431–41198 (768 files) | `ROM/108/100.DAT` to `ROM/108/120.DAT` | 17616 to 593264 |
| 41711–42478 (768 files) | `ROM/110/19.DAT` to `ROM/110/39.DAT` | 12736 to 584848 |
| 42991–43758 (768 files) | `ROM/111/66.DAT` to `ROM/111/86.DAT` | 21184 to 624656 |
| 44271–45038 (768 files) | `ROM/112/113.DAT` to `ROM/112/123.DAT` | 33936 to 687168 |
| 45551–46318 (768 files) | `ROM/114/20.DAT` to `ROM/114/35.DAT` | 22336 to 505232 |
| 46831–47598 (768 files) | `ROM/115/61.DAT` to `ROM/115/81.DAT` | 22496 to 584464 |
| 48111–48878 (768 files) | `ROM/116/108.DAT` to `ROM/116/123.DAT` | 19632 to 637824 |
| 49391–49394 (4 files) | `ROM/118/21.DAT` to `ROM/118/24.DAT` | 103792 to 143184 |
| 49396–49397 (2 files) | `ROM/118/26.DAT` to `ROM/118/27.DAT` | 131696 to 153520 |
| 49399–49400 (2 files) | `ROM/262/118.DAT` to `ROM/325/118.DAT` | 146384 to 252848 |
| 49407–49410 (4 files) | `ROM/118/28.DAT` to `ROM/118/31.DAT` | 136928 to 200144 |
| 49412–49418 (7 files) | `ROM/118/32.DAT` to `ROM/328/5.DAT` | 128000 to 231440 |
| 49426–49427 (2 files) | `ROM/118/39.DAT` to `ROM/118/40.DAT` | 114672 to 120208 |
| 49429–49433 (5 files) | `ROM/118/42.DAT` to `ROM/325/119.DAT` | 101856 to 257392 |
| 49439 | `ROM/118/45.DAT` | 156672 |
| 49441–49443 (3 files) | `ROM/118/47.DAT` to `ROM/118/49.DAT` | 121504 to 223104 |
| 49445–49449 (5 files) | `ROM/118/51.DAT` to `ROM/325/120.DAT` | 182304 to 289472 |
| 49455 | `ROM/118/54.DAT` | 215536 |
| 49457–49458 (2 files) | `ROM/118/56.DAT` to `ROM/118/57.DAT` | 149312 to 169376 |
| 49461–49465 (5 files) | `ROM/118/60.DAT` to `ROM/324/96.DAT` | 125504 to 341904 |
| 49471 | `ROM/118/63.DAT` | 130752 |
| 49473 | `ROM/118/65.DAT` | 94784 |
| 49475 | `ROM/118/67.DAT` | 197504 |
| 49477–49480 (4 files) | `ROM/118/69.DAT` to `ROM/259/71.DAT` | 138880 to 289344 |
| 49487 | `ROM/118/72.DAT` | 195888 |
| 49489 | `ROM/118/74.DAT` | 145632 |
| 49491 | `ROM/118/76.DAT` | 180384 |
| 49493–49495 (3 files) | `ROM/118/78.DAT` to `ROM/118/80.DAT` | 172608 to 254448 |
| 49497 | `ROM/325/112.DAT` | 156992 |
| 49503 | `ROM/118/81.DAT` | 141600 |
| 49505 | `ROM/118/83.DAT` | 104320 |
| 49507 | `ROM/118/85.DAT` | 99456 |
| 49509–49511 (3 files) | `ROM/118/87.DAT` to `ROM/118/89.DAT` | 187408 to 308288 |
| 49513 | `ROM/324/97.DAT` | 275152 |
| 49525–49532 (8 files) | `ROM/118/96.DAT` to `ROM/159/64.DAT` | 36752 to 254896 |
| 49534–49543 (10 files) | `ROM/159/66.DAT` to `ROM/238/84.DAT` | 125296 to 526512 |
| 49545 | `ROM/246/68.DAT` | 231440 |
| 49552–49553 (2 files) | `ROM/314/67.DAT` to `ROM/314/68.DAT` | 173936 to 182816 |
| 49555–49560 (6 files) | `ROM/314/70.DAT` to `ROM/314/75.DAT` | 285312 to 285488 |
| 49562–49566 (5 files) | `ROM/320/104.DAT` to `ROM/363/25.DAT` | 127808 to 480784 |
| 49569 | `ROM/363/28.DAT` | 285488 |
| 49571 | `ROM/363/30.DAT` | 282720 |
| 49573 | `ROM/363/32.DAT` | 249280 |
| 49575–49576 (2 files) | `ROM/363/34.DAT` to `ROM/363/35.DAT` | 374960 to 384160 |
| 49647–49662 (16 files) | `ROM2/0/73.DAT` to `ROM2/0/88.DAT` | 33696 to 675520 |
| 49665–49666 (2 files) | `ROM2/20/0.DAT` to `ROM2/0/91.DAT` | 282480 to 369408 |
| 49671–49679 (9 files) | `ROM2/0/96.DAT` to `ROM2/0/104.DAT` | 114144 to 634032 |
| 49681–49682 (2 files) | `ROM2/20/1.DAT` to `ROM2/20/2.DAT` | 240800 to 686160 |
| 49686–49687 (2 files) | `ROM2/24/19.DAT` to `ROM2/24/20.DAT` | 25248 to 346608 |
| 49689 | `ROM2/20/9.DAT` | 264832 |
| 49701–49704 (4 files) | `ROM2/20/21.DAT` to `ROM2/20/24.DAT` | 94688 to 394704 |
| 49706–49711 (6 files) | `ROM2/20/26.DAT` to `ROM2/20/31.DAT` | 34496 to 389248 |
| 49716 | `ROM2/20/36.DAT` | 20352 |
| 49723–49724 (2 files) | `ROM2/20/43.DAT` to `ROM2/20/44.DAT` | 110736 to 813152 |
| 49728–49739 (12 files) | `ROM2/20/48.DAT` to `ROM2/20/59.DAT` | 33616 to 1095056 |
| 49744–49789 (46 files) | `ROM2/0/71.DAT` to `ROM3/8/113.DAT` | 13152 to 695872 |
| 49791–49805 (15 files) | `ROM3/9/54.DAT` to `ROM3/9/119.DAT` | 82624 to 344784 |
| 49808 | `ROM3/9/122.DAT` | 40240 |
| 49811–49813 (3 files) | `ROM3/10/112.DAT` to `ROM3/10/114.DAT` | 303376 to 784560 |
| 49815–49816 (2 files) | `ROM3/10/116.DAT` to `ROM/147/0.DAT` | 291856 to 389248 |
| 49819–49839 (21 files) | `ROM/150/123.DAT` to `ROM/151/18.DAT` | 13984 to 426912 |
| 49841 | `ROM/151/20.DAT` | 17440 |
| 49843 | `ROM/151/22.DAT` | 14304 |
| 49845 | `ROM/151/24.DAT` | 17808 |
| 49847 | `ROM/151/26.DAT` | 19040 |
| 49849–49868 (20 files) | `ROM/151/87.DAT` to `ROM/151/106.DAT` | 17520 to 355056 |
| 49870–49876 (7 files) | `ROM/151/108.DAT` to `ROM/151/114.DAT` | 42704 to 362992 |
| 49879–49921 (43 files) | `ROM/151/117.DAT` to `ROM/156/69.DAT` | 416 to 885040 |
| 49923–49939 (17 files) | `ROM/156/74.DAT` to `ROM/160/40.DAT` | 94656 to 450240 |
| 49941 | `ROM/160/42.DAT` | 269184 |
| 49943–50008 (66 files) | `ROM/70/69.DAT` to `ROM/168/117.DAT` | 13296 to 525456 |
| 50010–50011 (2 files) | `ROM/168/119.DAT` to `ROM/168/120.DAT` | 198000 to 235376 |
| 50013–50075 (63 files) | `ROM/169/54.DAT` to `ROM/173/85.DAT` | 121744 to 760592 |
| 50077–50082 (6 files) | `ROM/173/87.DAT` to `ROM/175/53.DAT` | 108464 to 380640 |
| 50084–50110 (27 files) | `ROM/175/55.DAT` to `ROM/180/67.DAT` | 118176 to 484048 |
| 50113–50125 (13 files) | `ROM/180/70.DAT` to `ROM/180/86.DAT` | 67152 to 400624 |
| 50128–50136 (9 files) | `ROM/180/92.DAT` to `ROM/180/100.DAT` | 184880 to 338096 |
| 50140–50158 (19 files) | `ROM/181/23.DAT` to `ROM/181/41.DAT` | 147776 to 393280 |
| 50160–50163 (4 files) | `ROM/159/42.DAT` to `ROM/159/45.DAT` | 136944 to 200128 |
| 50165–50171 (7 files) | `ROM/159/47.DAT` to `ROM/370/65.DAT` | 128000 to 231440 |
| 50176–50177 (2 files) | `ROM2/24/35.DAT` to `ROM2/24/36.DAT` | 114656 to 120176 |
| 50179–50183 (5 files) | `ROM2/24/38.DAT` to `ROM2/26/37.DAT` | 101856 to 257392 |
| 50186 | `ROM2/24/41.DAT` | 156656 |
| 50188–50190 (3 files) | `ROM2/24/43.DAT` to `ROM2/24/45.DAT` | 121504 to 223088 |
| 50192–50196 (5 files) | `ROM2/24/47.DAT` to `ROM2/26/39.DAT` | 182304 to 289472 |
| 50199 | `ROM2/24/50.DAT` | 215520 |
| 50201–50202 (2 files) | `ROM2/24/52.DAT` to `ROM2/24/53.DAT` | 149312 to 169360 |
| 50205–50209 (5 files) | `ROM2/24/56.DAT` to `ROM2/26/41.DAT` | 125504 to 341904 |
| 50212 | `ROM2/24/59.DAT` | 130736 |
| 50214 | `ROM2/24/61.DAT` | 94816 |
| 50216 | `ROM2/24/63.DAT` | 197504 |
| 50218–50221 (4 files) | `ROM2/24/65.DAT` to `ROM2/26/42.DAT` | 138880 to 289344 |
| 50225 | `ROM2/24/68.DAT` | 195872 |
| 50227 | `ROM2/24/70.DAT` | 145632 |
| 50229 | `ROM2/24/72.DAT` | 180720 |
| 50231–50233 (3 files) | `ROM2/24/74.DAT` to `ROM/119/70.DAT` | 172608 to 254432 |
| 50235 | `ROM2/26/45.DAT` | 156992 |
| 50238 | `ROM2/24/77.DAT` | 141584 |
| 50240 | `ROM2/24/79.DAT` | 104320 |
| 50242 | `ROM2/24/81.DAT` | 99840 |
| 50244 | `ROM2/24/83.DAT` | 201696 |
| 50246 | `ROM/119/71.DAT` | 308288 |
| 50248 | `ROM2/26/47.DAT` | 275152 |
| 50251–50255 (5 files) | `ROM/119/53.DAT` to `ROM/118/24.DAT` | 103792 to 187888 |
| 50257–50258 (2 files) | `ROM/118/26.DAT` to `ROM/118/27.DAT` | 131696 to 153520 |
| 50260–50261 (2 files) | `ROM/262/118.DAT` to `ROM/325/118.DAT` | 146384 to 252848 |
| 50274–50285 (12 files) | `ROM/118/96.DAT` to `ROM/122/92.DAT` | 68928 to 252992 |
| 50287–50309 (23 files) | `ROM/122/94.DAT` to `ROM/122/116.DAT` | 64304 to 370640 |
| 50311–50317 (7 files) | `ROM/123/108.DAT` to `ROM/128/13.DAT` | 8768 to 113072 |
| 50319–50320 (2 files) | `ROM/128/15.DAT` to `ROM/128/16.DAT` | 145488 to 159984 |
| 50323–50332 (10 files) | `ROM/128/19.DAT` to `ROM/128/28.DAT` | 82528 to 712816 |
| 50335 | `ROM/128/31.DAT` | 249712 |
| 50338–50354 (17 files) | `ROM/128/34.DAT` to `ROM/128/50.DAT` | 39264 to 128208 |
| 50356–50357 (2 files) | `ROM/130/64.DAT` to `ROM/130/65.DAT` | 42176 to 74704 |
| 50361–50371 (11 files) | `ROM/130/69.DAT` to `ROM/130/79.DAT` | 46112 to 184688 |
| 50374–50377 (4 files) | `ROM/130/82.DAT` to `ROM/130/85.DAT` | 99168 to 145824 |
| 50379–50384 (6 files) | `ROM/130/87.DAT` to `ROM/130/92.DAT` | 56080 to 133616 |
| 50387–50408 (22 files) | `ROM/135/103.DAT` to `ROM/135/124.DAT` | 77696 to 158880 |
| 50410 | `ROM/135/126.DAT` | 80576 |
| 50414–50418 (5 files) | `ROM/136/2.DAT` to `ROM/136/6.DAT` | 50256 to 130640 |
| 50453–50460 (8 files) | `ROM/152/127.DAT` to `ROM/156/10.DAT` | 39520 to 78224 |
| 50464–50467 (4 files) | `ROM/153/5.DAT` to `ROM/166/96.DAT` | 74624 to 111712 |
| 50469–50470 (2 files) | `ROM/166/98.DAT` to `ROM/166/99.DAT` | 97920 to 104256 |
| 50472–50482 (11 files) | `ROM3/6/65.DAT` to `ROM/249/74.DAT` | 58448 to 234288 |
| 50485–50495 (11 files) | `ROM/249/77.DAT` to `ROM/156/81.DAT` | 81504 to 163136 |
| 50497–50502 (6 files) | `ROM/156/83.DAT` to `ROM/185/9.DAT` | 131072 to 301152 |
| 50504–50505 (2 files) | `ROM/249/85.DAT` to `ROM/249/86.DAT` | 57616 to 90448 |
| 50508–50511 (4 files) | `ROM/259/19.DAT` to `ROM/259/22.DAT` | 79776 to 104224 |
| 50513–50514 (2 files) | `ROM/161/4.DAT` to `ROM/161/5.DAT` | 104224 to 181248 |
| 50516–50522 (7 files) | `ROM/161/7.DAT` to `ROM/224/27.DAT` | 51632 to 241248 |
| 50525–50526 (2 files) | `ROM/224/30.DAT` to `ROM/173/126.DAT` | 51552 to 81504 |
| 50531 | `ROM/239/85.DAT` | 51648 |
| 50535–50543 (9 files) | `ROM/239/89.DAT` to `ROM3/7/8.DAT` | 82192 to 189600 |
| 50545 | `ROM3/7/10.DAT` | 308912 |
| 50547–50553 (7 files) | `ROM/184/120.DAT` to `ROM/249/91.DAT` | 99472 to 249904 |
| 50555 | `ROM/249/93.DAT` | 86736 |
| 50557–50560 (4 files) | `ROM/188/71.DAT` to `ROM/188/74.DAT` | 162960 to 223616 |
| 50562–50567 (6 files) | `ROM/259/24.DAT` to `ROM/249/96.DAT` | 117488 to 336208 |
| 50571–50574 (4 files) | `ROM/249/100.DAT` to `ROM3/8/127.DAT` | 111840 to 174432 |
| 50577–50580 (4 files) | `ROM3/9/2.DAT` to `ROM/249/101.DAT` | 73280 to 237168 |
| 50582 | `ROM/249/103.DAT` | 68720 |
| 50584–50589 (6 files) | `ROM/249/105.DAT` to `ROM/249/110.DAT` | 92464 to 162512 |
| 50591–50599 (9 files) | `ROM3/9/88.DAT` to `ROM3/9/96.DAT` | 198528 to 284608 |
| 50601 | `ROM3/9/98.DAT` | 245648 |
| 50603 | `ROM/249/112.DAT` | 111328 |
| 50606 | `ROM/249/115.DAT` | 161024 |
| 50609–50630 (22 files) | `ROM/146/112.DAT` to `ROM/148/87.DAT` | 36080 to 230032 |
| 50632 | `ROM/148/89.DAT` | 56032 |
| 50634–50648 (15 files) | `ROM/148/91.DAT` to `ROM/151/34.DAT` | 10752 to 289936 |
| 50651–50659 (9 files) | `ROM/151/75.DAT` to `ROM/151/120.DAT` | 95472 to 308672 |
| 50661–50671 (11 files) | `ROM/151/122.DAT` to `ROM/152/28.DAT` | 103392 to 315408 |
| 50678–50703 (26 files) | `ROM/152/35.DAT` to `ROM/152/93.DAT` | 99680 to 299808 |
| 50708–50711 (4 files) | `ROM/155/41.DAT` to `ROM/155/44.DAT` | 137552 to 325856 |
| 50713–50717 (5 files) | `ROM/155/46.DAT` to `ROM/155/50.DAT` | 141312 to 295952 |
| 50720 | `ROM/155/53.DAT` | 123120 |
| 50724–50734 (11 files) | `ROM/155/57.DAT` to `ROM/156/1.DAT` | 100144 to 429696 |
| 50736–50737 (2 files) | `ROM/156/3.DAT` to `ROM/156/4.DAT` | 151504 to 186752 |
| 50740–50761 (22 files) | `ROM/156/28.DAT` to `ROM/157/13.DAT` | 121312 to 563200 |
| 50764–50766 (3 files) | `ROM/158/73.DAT` to `ROM/158/75.DAT` | 111840 to 174432 |
| 50769–50772 (4 files) | `ROM/158/78.DAT` to `ROM/159/53.DAT` | 109648 to 237168 |
| 50774–50776 (3 files) | `ROM/159/55.DAT` to `ROM/159/57.DAT` | 188528 to 365536 |
| 50779–50840 (62 files) | `ROM/159/106.DAT` to `ROM4/6/24.DAT` | 55792 to 454224 |
| 50842 | `ROM/165/43.DAT` | 129008 |
| 50845–50854 (10 files) | `ROM/249/120.DAT` to `ROM/249/124.DAT` | 53376 to 235856 |
| 50856–50860 (5 files) | `ROM/249/126.DAT` to `ROM/188/80.DAT` | 144384 to 214656 |
| 50862–50864 (3 files) | `ROM/258/85.DAT` to `ROM/258/86.DAT` | 65536 to 146768 |
| 50870–50872 (3 files) | `ROM/250/55.DAT` to `ROM/250/57.DAT` | 163232 to 222992 |
| 50876–50879 (4 files) | `ROM/250/61.DAT` to `ROM4/7/35.DAT` | 153520 to 195568 |
| 50882–50890 (9 files) | `ROM4/7/38.DAT` to `ROM4/7/46.DAT` | 64560 to 280688 |
| 50893–50926 (34 files) | `ROM4/7/49.DAT` to `ROM/165/49.DAT` | 51696 to 213120 |
| 50929 | `ROM/161/42.DAT` | 367680 |
| 50933–50934 (2 files) | `ROM/162/37.DAT` to `ROM/162/36.DAT` | 211632 to 219056 |
| 50940 | `ROM/164/80.DAT` | 117072 |
| 50942–50946 (5 files) | `ROM/164/82.DAT` to `ROM/165/104.DAT` | 137792 to 325120 |
| 50952–50956 (5 files) | `ROM/165/110.DAT` to `ROM/166/102.DAT` | 69760 to 203360 |
| 50958–50959 (2 files) | `ROM/166/104.DAT` to `ROM/166/105.DAT` | 235024 to 284048 |
| 50961 | `ROM/166/118.DAT` | 131408 |
| 50963–50964 (2 files) | `ROM/168/18.DAT` to `ROM/168/86.DAT` | 58304 to 125296 |
| 50967–50973 (7 files) | `ROM/169/2.DAT` to `ROM/169/8.DAT` | 50800 to 260176 |
| 50975–50976 (2 files) | `ROM/169/48.DAT` to `ROM/169/49.DAT` | 162336 to 187024 |
| 50978–50990 (13 files) | `ROM/169/51.DAT` to `ROM/169/66.DAT` | 145888 to 377152 |
| 50994 | `ROM/169/70.DAT` | 197968 |
| 50997–51002 (6 files) | `ROM/169/73.DAT` to `ROM/169/101.DAT` | 129760 to 240288 |
| 51004–51009 (6 files) | `ROM/169/103.DAT` to `ROM/170/18.DAT` | 64384 to 147456 |
| 51011–51013 (3 files) | `ROM/170/20.DAT` to `ROM/171/36.DAT` | 79888 to 93824 |
| 51015–51018 (4 files) | `ROM/172/64.DAT` to `ROM/173/41.DAT` | 96400 to 305184 |
| 51020–51027 (8 files) | `ROM/173/113.DAT` to `ROM/173/120.DAT` | 124080 to 162896 |
| 51029–51030 (2 files) | `ROM/173/122.DAT` to `ROM/173/123.DAT` | 69472 to 300352 |
| 51033 | `ROM/174/3.DAT` | 169728 |
| 51046–51048 (3 files) | `ROM/174/126.DAT` to `ROM/175/0.DAT` | 93968 to 150944 |
| 51055–51064 (10 files) | `ROM/175/80.DAT` to `ROM/181/94.DAT` | 106000 to 239472 |
| 51067–51080 (14 files) | `ROM/181/97.DAT` to `ROM/183/124.DAT` | 110880 to 337264 |
| 51083–51085 (3 files) | `ROM/183/127.DAT` to `ROM/184/1.DAT` | 168848 to 206960 |
| 51088–51092 (5 files) | `ROM/184/103.DAT` to `ROM/184/126.DAT` | 233216 to 492256 |
| 51094–51109 (16 files) | `ROM/185/20.DAT` to `ROM/186/41.DAT` | 102208 to 518944 |
| 51113–51115 (3 files) | `ROM/187/1.DAT` to `ROM/187/32.DAT` | 230640 to 327664 |
| 51117–51131 (15 files) | `ROM/187/65.DAT` to `ROM/197/114.DAT` | 60016 to 277584 |
| 51133 | `ROM/200/68.DAT` | 178608 |
| 51136–51137 (2 files) | `ROM/302/90.DAT` to `ROM6/0/1.DAT` | 122304 to 162832 |
| 51139–51140 (2 files) | `ROM6/0/3.DAT` to `ROM6/0/4.DAT` | 165328 to 193184 |
| 51146–51156 (11 files) | `ROM7/0/0.DAT` to `ROM/263/42.DAT` | 83088 to 293632 |
| 51184–51193 (10 files) | `ROM/122/117.DAT` to `ROM/122/126.DAT` | 166544 to 496944 |
| 51230 | `ROM/128/76.DAT` | 72672 |
| 51233–51235 (3 files) | `ROM/130/94.DAT` to `ROM3/7/28.DAT` | 114736 to 317936 |
| 51237 | `ROM3/7/30.DAT` | 82336 |
| 51239–51242 (4 files) | `ROM3/7/32.DAT` to `ROM3/7/35.DAT` | 92000 to 383600 |
| 51262 | `ROM3/9/14.DAT` | 434800 |
| 51276 | `ROM3/9/106.DAT` | 95152 |
| 51281 | `ROM3/9/111.DAT` | 154720 |
| 51283–51284 (2 files) | `ROM3/9/125.DAT` to `ROM3/9/126.DAT` | 284832 to 297296 |
| 51293 | `ROM3/10/7.DAT` | 104144 |
| 51303–51304 (2 files) | `ROM/151/82.DAT` to `ROM/151/83.DAT` | 105664 to 122960 |
| 51306–51308 (3 files) | `ROM/155/19.DAT` to `ROM/155/21.DAT` | 296160 to 426448 |
| 51311 | `ROM/155/24.DAT` | 51120 |
| 51314–51325 (12 files) | `ROM/155/27.DAT` to `ROM/155/95.DAT` | 16304 to 726496 |
| 51327 | `ROM/156/71.DAT` | 575936 |
| 51331–51333 (3 files) | `ROM/156/112.DAT` to `ROM/156/114.DAT` | 60800 to 295664 |
| 51335–51341 (7 files) | `ROM/156/116.DAT` to `ROM/156/124.DAT` | 72736 to 1570240 |
| 51344 | `ROM/156/126.DAT` | 135584 |
| 51348–51349 (2 files) | `ROM/157/2.DAT` to `ROM/157/16.DAT` | 513216 to 543856 |
| 51367 | `ROM/160/1.DAT` | 370896 |
| 51394 | `ROM/161/18.DAT` | 228320 |
| 51409–51410 (2 files) | `ROM/165/44.DAT` to `ROM/166/106.DAT` | 127552 to 158224 |
| 51430 | `ROM/169/91.DAT` | 196560 |
| 51437 | `ROM/170/97.DAT` | 47504 |
| 51447–51465 (19 files) | `ROM/216/42.DAT` to `ROM/301/99.DAT` | 100880 to 573920 |
| 51467 | `ROM/304/111.DAT` | 254640 |
| 51469–51470 (2 files) | `ROM/304/113.DAT` to `ROM/306/117.DAT` | 220608 to 222112 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51795–51850 (56 files) | `ROM4/6/51.DAT` to `ROM4/2/27.DAT` | 5424 to 665648 |
| 51875–51878 (4 files) | `ROM/202/44.DAT` to `ROM4/2/55.DAT` | 7216 to 221152 |
| 51881–51897 (17 files) | `ROM4/2/58.DAT` to `ROM4/7/126.DAT` | 5424 to 1154656 |
| 51915–51920 (6 files) | `ROM4/8/16.DAT` to `ROM4/8/21.DAT` | 5424 to 1119072 |
| 51931–51938 (8 files) | `ROM4/8/32.DAT` to `ROM4/8/39.DAT` | 5424 to 2013120 |
| 51954–51962 (9 files) | `ROM4/11/124.DAT` to `ROM4/12/4.DAT` | 5424 to 2106864 |
| 51969–51977 (9 files) | `ROM4/12/11.DAT` to `ROM4/12/19.DAT` | 5424 to 1407728 |
| 51988–52001 (14 files) | `ROM4/12/30.DAT` to `ROM4/12/43.DAT` | 5424 to 1153504 |
| 52008–52027 (20 files) | `ROM4/12/50.DAT` to `ROM/249/62.DAT` | 5424 to 1607680 |
| 52030–52165 (136 files) | `ROM/258/91.DAT` to `ROM4/13/9.DAT` | 5376 to 4095296 |
| 52179 | `ROM4/13/23.DAT` | 32688 |
| 52191 | `ROM4/13/35.DAT` | 122896 |
| 52200–52235 (36 files) | `ROM4/13/44.DAT` to `ROM/280/84.DAT` | 5424 to 1541600 |
| 52266–52271 (6 files) | `ROM4/13/79.DAT` to `ROM/162/110.DAT` | 5424 to 1446096 |
| 52276 | `ROM/162/115.DAT` | 586368 |
| 52281 | `ROM/162/120.DAT` | 634208 |
| 52286 | `ROM/162/125.DAT` | 559312 |
| 52291–52297 (7 files) | `ROM/168/21.DAT` to `ROM/169/45.DAT` | 13520 to 168752 |
| 52306–52473 (168 files) | `ROM/186/73.DAT` to `ROM/286/97.DAT` | 5424 to 4330432 |
| 52475–52479 (5 files) | `ROM5/7/25.DAT` to `ROM5/7/29.DAT` | 32720 to 944272 |
| 52482–52721 (240 files) | `ROM5/7/32.DAT` to `ROM/372/19.DAT` | 5424 to 4032416 |
| 52725–52736 (12 files) | `ROM/309/3.DAT` to `ROM/313/68.DAT` | 65168 to 637008 |
| 52739–52774 (36 files) | `ROM/320/79.DAT` to `ROM/384/122.DAT` | 14608 to 1209472 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–52975 (181 files) | `ROM9/0/28.DAT` to `ROM9/1/80.DAT` | 5424 to 2220288 |
| 52988–53161 (174 files) | `ROM9/1/93.DAT` to `ROM/289/72.DAT` | 5424 to 1380176 |
| 53163–53184 (22 files) | `ROM/293/49.DAT` to `ROM/311/1.DAT` | 149536 to 2167264 |
| 53201–53263 (63 files) | `ROM/313/33.DAT` to `ROM/380/27.DAT` | 109808 to 3687392 |
| 55295–55296 (2 files) | `ROM/169/11.DAT` to `ROM/372/29.DAT` | 135600 to 135600 |
| 55329–55330 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55363–55364 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55397–55398 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55431–55432 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 56690 | `ROM/171/13.DAT` | 193952 |
| 56692–56694 (3 files) | `ROM/172/62.DAT` to `ROM/173/44.DAT` | 75040 to 300832 |
| 56696 | `ROM/173/46.DAT` | 96320 |
| 56699–56700 (2 files) | `ROM/173/55.DAT` to `ROM/173/56.DAT` | 198960 to 260080 |
| 56702 | `ROM/173/58.DAT` | 194144 |
| 56706 | `ROM/175/83.DAT` | 61328 |
| 56742–56743 (2 files) | `ROM/184/23.DAT` to `ROM/184/24.DAT` | 653744 to 994064 |
| 56749 | `ROM/184/46.DAT` | 168016 |
| 56758 | `ROM/185/120.DAT` | 137472 |
| 56761–56764 (4 files) | `ROM/186/32.DAT` to `ROM/186/40.DAT` | 192784 to 368896 |
| 56798 | `ROM/187/97.DAT` | 76896 |
| 56816 | `ROM/188/31.DAT` | 239904 |
| 56818 | `ROM/188/33.DAT` | 96368 |
| 56836–56837 (2 files) | `ROM/196/75.DAT` to `ROM/196/103.DAT` | 204160 to 281392 |
| 56840 | `ROM/197/0.DAT` | 385728 |
| 56843–56846 (4 files) | `ROM/197/69.DAT` to `ROM/197/72.DAT` | 103440 to 333248 |
| 56850 | `ROM/199/98.DAT` | 470064 |
| 56855–56857 (3 files) | `ROM/201/56.DAT` to `ROM/201/58.DAT` | 171488 to 369184 |
| 56860–56863 (4 files) | `ROM/201/61.DAT` to `ROM/201/64.DAT` | 16624 to 182480 |
| 56865–56870 (6 files) | `ROM/201/66.DAT` to `ROM/201/71.DAT` | 11744 to 325824 |
| 56872–56873 (2 files) | `ROM/201/73.DAT` to `ROM/201/74.DAT` | 100576 to 310816 |
| 56875 | `ROM/202/43.DAT` | 197728 |
| 56880 | `ROM/211/13.DAT` | 387568 |
| 56885 | `ROM/211/21.DAT` | 66336 |
| 56889–56892 (4 files) | `ROM/211/33.DAT` to `ROM/211/110.DAT` | 149856 to 735104 |
| 56896 | `ROM/211/114.DAT` | 150000 |
| 56902–56903 (2 files) | `ROM/211/120.DAT` to `ROM/211/121.DAT` | 328192 to 577840 |
| 56907 | `ROM/212/25.DAT` | 231632 |
| 56918 | `ROM/213/29.DAT` | 403664 |
| 56920–56923 (4 files) | `ROM/213/31.DAT` to `ROM/213/89.DAT` | 176704 to 734272 |
| 56928 | `ROM/214/9.DAT` | 138384 |
| 56930–56932 (3 files) | `ROM/214/12.DAT` to `ROM/214/16.DAT` | 87488 to 242112 |
| 56934–56939 (6 files) | `ROM/214/18.DAT` to `ROM/214/58.DAT` | 74352 to 366912 |
| 57241–57245 (5 files) | `ROM/174/42.DAT` to `ROM/174/47.DAT` | 26608 to 111856 |
| 57250 | `ROM/175/68.DAT` | 35952 |
| 57253 | `ROM/198/44.DAT` | 37808 |
| 57255–57272 (18 files) | `ROM/174/42.DAT` to `ROM/174/42.DAT` | 79120 to 79120 |
| 57305–57309 (5 files) | `ROM/174/43.DAT` to `ROM/184/18.DAT` | 36592 to 165520 |
| 57314 | `ROM/184/20.DAT` | 49952 |
| 57317 | `ROM/198/45.DAT` | 50688 |
| 57319–57336 (18 files) | `ROM/174/43.DAT` to `ROM/174/43.DAT` | 114480 to 114480 |
| 57369–57386 (18 files) | `ROM/181/56.DAT` to `ROM/181/115.DAT` | 94032 to 569408 |
| 57389 | `ROM/181/118.DAT` | 210832 |
| 57391–57418 (28 files) | `ROM/181/120.DAT` to `ROM/182/64.DAT` | 40288 to 550640 |
| 57420–57470 (51 files) | `ROM/184/26.DAT` to `ROM/185/27.DAT` | 79264 to 460208 |
| 57472–57483 (12 files) | `ROM/185/40.DAT` to `ROM/185/51.DAT` | 78816 to 448320 |
| 57487–57491 (5 files) | `ROM/185/55.DAT` to `ROM/185/59.DAT` | 100512 to 327264 |
| 57493–57498 (6 files) | `ROM/185/61.DAT` to `ROM/185/66.DAT` | 83840 to 408464 |
| 57500–57527 (28 files) | `ROM/186/33.DAT` to `ROM/186/88.DAT` | 2160 to 357248 |
| 57531–57538 (8 files) | `ROM/186/92.DAT` to `ROM/187/7.DAT` | 11664 to 370528 |
| 57544–57547 (4 files) | `ROM/187/27.DAT` to `ROM/187/30.DAT` | 148192 to 214416 |
| 57549–57557 (9 files) | `ROM/187/35.DAT` to `ROM/187/55.DAT` | 166112 to 332544 |
| 57559 | `ROM/187/79.DAT` | 174224 |
| 57562–57567 (6 files) | `ROM/187/101.DAT` to `ROM/188/13.DAT` | 159600 to 332288 |
| 57571–57578 (8 files) | `ROM/188/22.DAT` to `ROM/188/43.DAT` | 38304 to 313856 |
| 57593–57607 (15 files) | `ROM/188/81.DAT` to `ROM/188/95.DAT` | 104128 to 445072 |
| 57609–57627 (19 files) | `ROM/188/97.DAT` to `ROM/188/115.DAT` | 27888 to 392928 |
| 57629–57732 (104 files) | `ROM/188/117.DAT` to `ROM/197/37.DAT` | 28832 to 716976 |
| 57736–57746 (11 files) | `ROM/197/41.DAT` to `ROM/197/51.DAT` | 110560 to 329120 |
| 57749–57768 (20 files) | `ROM/197/54.DAT` to `ROM/197/93.DAT` | 143312 to 486384 |
| 57770–57871 (102 files) | `ROM/197/95.DAT` to `ROM/202/25.DAT` | 5488 to 522288 |
| 57873–57880 (8 files) | `ROM/202/30.DAT` to `ROM/202/37.DAT` | 123824 to 565872 |
| 58041–58087 (47 files) | `ROM/191/54.DAT` to `ROM/268/37.DAT` | 157520 to 286176 |
| 58169–58215 (47 files) | `ROM/191/86.DAT` to `ROM/191/86.DAT` | 8688 to 19744 |
| 58297–58343 (47 files) | `ROM/191/108.DAT` to `ROM/191/108.DAT` | 7344 to 20304 |
| 58425–58471 (47 files) | `ROM/192/2.DAT` to `ROM/268/38.DAT` | 161488 to 274384 |
| 58553–58599 (47 files) | `ROM/192/34.DAT` to `ROM/192/34.DAT` | 5648 to 14752 |
| 58681–58727 (47 files) | `ROM/192/56.DAT` to `ROM/192/56.DAT` | 11168 to 21632 |
| 58809–58855 (47 files) | `ROM/192/78.DAT` to `ROM/268/39.DAT` | 158032 to 289632 |
| 58937–58983 (47 files) | `ROM/192/110.DAT` to `ROM/192/110.DAT` | 9792 to 18592 |
| 59065–59111 (47 files) | `ROM/193/4.DAT` to `ROM/193/4.DAT` | 8384 to 16288 |
| 59193–59239 (47 files) | `ROM/193/26.DAT` to `ROM/268/40.DAT` | 162064 to 280512 |
| 59321–59367 (47 files) | `ROM/193/58.DAT` to `ROM/193/58.DAT` | 11168 to 22464 |
| 59449–59495 (47 files) | `ROM/193/80.DAT` to `ROM/193/80.DAT` | 11168 to 25504 |
| 59577–59623 (47 files) | `ROM/193/102.DAT` to `ROM/268/41.DAT` | 144272 to 267552 |
| 59705–59751 (47 files) | `ROM/194/6.DAT` to `ROM/194/6.DAT` | 8528 to 16288 |
| 59833–59879 (47 files) | `ROM/194/28.DAT` to `ROM/194/28.DAT` | 8528 to 16288 |
| 59961–60007 (47 files) | `ROM/194/50.DAT` to `ROM/268/42.DAT` | 160608 to 299648 |
| 60089–60135 (47 files) | `ROM/194/84.DAT` to `ROM/194/84.DAT` | 9008 to 28736 |
| 60217–60263 (47 files) | `ROM/194/108.DAT` to `ROM/194/108.DAT` | 10192 to 28736 |
| 60345–60391 (47 files) | `ROM/195/4.DAT` to `ROM/268/43.DAT` | 162224 to 292880 |
| 60473–60519 (47 files) | `ROM/195/36.DAT` to `ROM/195/36.DAT` | 8144 to 22592 |
| 60601–60647 (47 files) | `ROM/195/58.DAT` to `ROM/195/58.DAT` | 10864 to 18224 |
| 60730–60747 (18 files) | `ROM/272/91.DAT` to `ROM/207/17.DAT` | 99776 to 239568 |
| 60749–60761 (13 files) | `ROM5/9/73.DAT` to `ROM/267/90.DAT` | 59296 to 192704 |
| 60767–60769 (3 files) | `ROM/207/20.DAT` to `ROM/207/22.DAT` | 114880 to 145264 |
| 60772–60775 (4 files) | `ROM/207/25.DAT` to `ROM/195/96.DAT` | 103312 to 142304 |
| 60780–60782 (3 files) | `ROM/195/101.DAT` to `ROM/302/92.DAT` | 161328 to 260544 |
| 60787–60788 (2 files) | `ROM/302/97.DAT` to `ROM/302/98.DAT` | 151104 to 173904 |
| 60790 | `ROM/189/14.DAT` | 106960 |
| 60795–60802 (8 files) | `ROM/189/40.DAT` to `ROM/196/22.DAT` | 39008 to 185984 |
| 60807–60809 (3 files) | `ROM/199/74.DAT` to `ROM/200/120.DAT` | 188896 to 220160 |
| 60811–60824 (14 files) | `ROM/197/116.DAT` to `ROM/198/43.DAT` | 85568 to 210816 |
| 60828–60830 (3 files) | `ROM/204/15.DAT` to `ROM/204/61.DAT` | 155008 to 192384 |
| 60832 | `ROM/211/19.DAT` | 477920 |
| 60834–60835 (2 files) | `ROM/211/28.DAT` to `ROM/211/29.DAT` | 131344 to 171728 |
| 60837 | `ROM/211/34.DAT` | 170496 |
| 60841 | `ROM/211/124.DAT` | 250704 |
| 60843–60844 (2 files) | `ROM/213/32.DAT` to `ROM/213/88.DAT` | 178688 to 248976 |
| 60851 | `ROM/214/10.DAT` | 150320 |
| 60853–60858 (6 files) | `ROM/216/86.DAT` to `ROM/216/125.DAT` | 103744 to 401424 |
| 60860 | `ROM/216/127.DAT` | 142800 |
| 60871–60872 (2 files) | `ROM/219/113.DAT` to `ROM/220/39.DAT` | 190768 to 212976 |
| 60875–60877 (3 files) | `ROM/220/84.DAT` to `ROM/220/86.DAT` | 286448 to 328160 |
| 60879–60880 (2 files) | `ROM/222/88.DAT` to `ROM/222/120.DAT` | 173936 to 182800 |
| 60883–60888 (6 files) | `ROM/223/67.DAT` to `ROM/223/72.DAT` | 285312 to 285488 |
| 60890–60891 (2 files) | `ROM/222/125.DAT` to `ROM/222/126.DAT` | 160560 to 194864 |
| 60893–60895 (3 files) | `ROM/223/0.DAT` to `ROM/223/2.DAT` | 136752 to 275120 |
| 60898–60900 (3 files) | `ROM/223/40.DAT` to `ROM/223/42.DAT` | 216000 to 261184 |
| 60903–60906 (4 files) | `ROM/223/58.DAT` to `ROM/223/83.DAT` | 225200 to 285152 |
| 60908–60920 (13 files) | `ROM/223/111.DAT` to `ROM/245/41.DAT` | 132736 to 437616 |
| 60938–60940 (3 files) | `ROM/238/60.DAT` to `ROM/238/53.DAT` | 130992 to 357744 |
| 60942 | `ROM/238/61.DAT` | 309488 |
| 60944–60945 (2 files) | `ROM/238/54.DAT` to `ROM/238/62.DAT` | 243120 to 263552 |
| 60948–60951 (4 files) | `ROM/239/20.DAT` to `ROM/239/51.DAT` | 265920 to 313264 |
| 60953–60954 (2 files) | `ROM/239/52.DAT` to `ROM/239/53.DAT` | 261072 to 261456 |
| 60959–60972 (14 files) | `ROM/238/65.DAT` to `ROM/239/50.DAT` | 87952 to 407568 |
| 60975–60982 (8 files) | `ROM/241/95.DAT` to `ROM/241/102.DAT` | 172224 to 353072 |
| 60985–60989 (5 files) | `ROM/241/105.DAT` to `ROM/241/109.DAT` | 88624 to 205920 |
| 60991–60998 (8 files) | `ROM/243/107.DAT` to `ROM/243/114.DAT` | 71920 to 318416 |
| 61002–61006 (5 files) | `ROM/246/73.DAT` to `ROM/250/84.DAT` | 215152 to 377632 |
| 61010–61030 (21 files) | `ROM/254/53.DAT` to `ROM/254/125.DAT` | 96592 to 488016 |
| 61036–61041 (6 files) | `ROM/261/51.DAT` to `ROM/262/2.DAT` | 362944 to 615920 |
| 61043–61053 (11 files) | `ROM/261/59.DAT` to `ROM/261/121.DAT` | 83072 to 829312 |
| 61061–61065 (5 files) | `ROM/262/31.DAT` to `ROM/262/47.DAT` | 215344 to 639184 |
| 61073–61100 (28 files) | `ROM/262/32.DAT` to `ROM/264/13.DAT` | 68256 to 577008 |
| 61105–61109 (5 files) | `ROM/265/14.DAT` to `ROM/265/18.DAT` | 215504 to 389728 |
| 61118–61121 (4 files) | `ROM/267/2.DAT` to `ROM/267/5.DAT` | 151136 to 295344 |
| 61123–61130 (8 files) | `ROM/267/7.DAT` to `ROM/267/9.DAT` | 131952 to 373488 |
| 61132–61136 (5 files) | `ROM/267/11.DAT` to `ROM/267/14.DAT` | 69728 to 204512 |
| 61144 | `ROM/267/96.DAT` | 211040 |
| 61146–61152 (7 files) | `ROM/268/45.DAT` to `ROM/268/50.DAT` | 136064 to 278016 |
| 61155 | `ROM/272/100.DAT` | 320864 |
| 61162–61177 (16 files) | `ROM/272/104.DAT` to `ROM/272/77.DAT` | 79184 to 509104 |
| 61179–61184 (6 files) | `ROM/272/109.DAT` to `ROM/272/116.DAT` | 168352 to 273856 |
| 61187–61190 (4 files) | `ROM/273/68.DAT` to `ROM/277/14.DAT` | 101760 to 246528 |
| 61197–61238 (42 files) | `ROM/278/113.DAT` to `ROM/286/123.DAT` | 139856 to 724768 |
| 61241–61247 (7 files) | `ROM/189/43.DAT` to `ROM/189/49.DAT` | 139824 to 372960 |
| 61249–61257 (9 files) | `ROM/189/51.DAT` to `ROM/189/59.DAT` | 141744 to 376128 |
| 61259–61277 (19 files) | `ROM/189/61.DAT` to `ROM/189/79.DAT` | 49488 to 385664 |
| 61280–61288 (9 files) | `ROM/189/82.DAT` to `ROM/189/90.DAT` | 41728 to 345648 |
| 61290–61317 (28 files) | `ROM/189/92.DAT` to `ROM/189/119.DAT` | 18960 to 551600 |
| 61319–61327 (9 files) | `ROM/189/121.DAT` to `ROM/190/1.DAT` | 18544 to 50144 |
| 61329–61347 (19 files) | `ROM/190/3.DAT` to `ROM/190/21.DAT` | 6496 to 55360 |
| 61350–61358 (9 files) | `ROM/190/24.DAT` to `ROM/190/32.DAT` | 6752 to 45296 |
| 61360–61387 (28 files) | `ROM/190/34.DAT` to `ROM/190/61.DAT` | 11296 to 74208 |
| 61389–61397 (9 files) | `ROM/190/63.DAT` to `ROM/190/71.DAT` | 20208 to 53840 |
| 61399–61417 (19 files) | `ROM/190/73.DAT` to `ROM/190/91.DAT` | 7648 to 50672 |
| 61420–61428 (9 files) | `ROM/190/94.DAT` to `ROM/190/102.DAT` | 6752 to 45824 |
| 61430–61458 (29 files) | `ROM/190/104.DAT` to `ROM/335/69.DAT` | 14112 to 348768 |
| 61467–61472 (6 files) | `ROM/199/76.DAT` to `ROM/238/95.DAT` | 11600 to 17296 |
| 61474 | `ROM/335/70.DAT` | 13488 |
| 61483–61490 (8 files) | `ROM/199/77.DAT` to `ROM/335/71.DAT` | 10032 to 23984 |
| 61500–61511 (12 files) | `ROM/204/20.DAT` to `ROM/326/81.DAT` | 199024 to 442144 |
| 61516–61527 (12 files) | `ROM/204/22.DAT` to `ROM/326/82.DAT` | 6080 to 21696 |
| 61532–61533 (2 files) | `ROM/204/24.DAT` to `ROM/204/25.DAT` | 14528 to 17648 |
| 61536–61543 (8 files) | `ROM/257/74.DAT` to `ROM/326/83.DAT` | 7008 to 26784 |
| 61547–61550 (4 files) | `ROM/199/37.DAT` to `ROM/204/27.DAT` | 167520 to 253248 |
| 61552–61555 (4 files) | `ROM/239/90.DAT` to `ROM/357/33.DAT` | 172192 to 235584 |
| 61563–61566 (4 files) | `ROM/199/38.DAT` to `ROM/204/29.DAT` | 13600 to 18256 |
| 61569–61571 (3 files) | `ROM/246/75.DAT` to `ROM/199/86.DAT` | 10864 to 18256 |
| 61579–61582 (4 files) | `ROM/199/39.DAT` to `ROM/204/31.DAT` | 10272 to 15328 |
| 61584–61587 (4 files) | `ROM/239/91.DAT` to `ROM/199/87.DAT` | 8288 to 13696 |
| 61595–61597 (3 files) | `ROM/202/39.DAT` to `ROM/204/33.DAT` | 154736 to 280368 |
| 61611–61613 (3 files) | `ROM/202/40.DAT` to `ROM/204/35.DAT` | 16352 to 32560 |
| 61627–61629 (3 files) | `ROM/202/41.DAT` to `ROM/204/37.DAT` | 16512 to 32560 |
| 61643–61647 (5 files) | `ROM/199/88.DAT` to `ROM/247/23.DAT` | 132272 to 281216 |
| 61649–61652 (4 files) | `ROM/298/53.DAT` to `ROM/357/34.DAT` | 218032 to 409344 |
| 61659–61663 (5 files) | `ROM/199/90.DAT` to `ROM/247/24.DAT` | 7248 to 13648 |
| 61668 | `ROM/258/2.DAT` | 21248 |
| 61675–61679 (5 files) | `ROM/199/92.DAT` to `ROM/247/25.DAT` | 7248 to 13648 |
| 61684 | `ROM/258/6.DAT` | 21248 |
| 61691–61696 (6 files) | `ROM/199/109.DAT` to `ROM/357/35.DAT` | 216800 to 453232 |
| 61707–61712 (6 files) | `ROM/199/110.DAT` to `ROM/257/43.DAT` | 11104 to 22784 |
| 61723–61728 (6 files) | `ROM/199/111.DAT` to `ROM/257/48.DAT` | 12800 to 21888 |
| 61739–61740 (2 files) | `ROM/199/79.DAT` to `ROM/199/94.DAT` | 211792 to 254992 |
| 61742–61745 (4 files) | `ROM/204/48.DAT` to `ROM/357/36.DAT` | 218976 to 415968 |
| 61755–61756 (2 files) | `ROM/199/80.DAT` to `ROM/199/95.DAT` | 12320 to 16928 |
| 61758–61759 (2 files) | `ROM/204/49.DAT` to `ROM/216/91.DAT` | 12640 to 14048 |
| 61761 | `ROM/256/15.DAT` | 19616 |
| 61771–61772 (2 files) | `ROM/199/81.DAT` to `ROM/199/96.DAT` | 14048 to 17312 |
| 61774–61777 (4 files) | `ROM/204/50.DAT` to `ROM/256/20.DAT` | 15696 to 26464 |
| 61787–61806 (20 files) | `ROM/202/49.DAT` to `ROM/202/68.DAT` | 116752 to 392736 |
| 61817–61846 (30 files) | `ROM/202/79.DAT` to `ROM/202/108.DAT` | 104240 to 556912 |
| 61852–61889 (38 files) | `ROM/202/114.DAT` to `ROM/203/23.DAT` | 121440 to 577120 |
| 61894 | `ROM/203/28.DAT` | 139616 |
| 61897 | `ROM/203/31.DAT` | 147936 |
| 61900 | `ROM/203/34.DAT` | 202928 |
| 61903 | `ROM/203/37.DAT` | 95104 |
| 61911–61940 (30 files) | `ROM/203/45.DAT` to `ROM/203/74.DAT` | 80672 to 423856 |
| 61943–62172 (230 files) | `ROM/203/111.DAT` to `ROM/215/69.DAT` | 38624 to 460368 |
| 62181–62280 (100 files) | `ROM/215/78.DAT` to `ROM/218/60.DAT` | 73184 to 488016 |
| 62297–62303 (7 files) | `ROM/218/77.DAT` to `ROM/218/83.DAT` | 39040 to 340272 |
| 62308–62315 (8 files) | `ROM6/0/19.DAT` to `ROM6/0/26.DAT` | 221184 to 414768 |
| 62319–62408 (90 files) | `ROM6/0/30.DAT` to `ROM/221/17.DAT` | 3376 to 430304 |
| 62410–62412 (3 files) | `ROM/221/19.DAT` to `ROM/221/21.DAT` | 128432 to 241072 |
| 62420–62611 (192 files) | `ROM/221/29.DAT` to `ROM8/0/57.DAT` | 2032 to 465344 |
| 62616–62619 (4 files) | `ROM/224/84.DAT` to `ROM/224/87.DAT` | 46128 to 414144 |
| 62626–62640 (15 files) | `ROM/224/96.DAT` to `ROM/224/110.DAT` | 82928 to 298288 |
| 62646–62669 (24 files) | `ROM/224/122.DAT` to `ROM/226/28.DAT` | 3968 to 428640 |
| 62672–62699 (28 files) | `ROM/226/41.DAT` to `ROM/226/69.DAT` | 6480 to 630000 |
| 62702–62711 (10 files) | `ROM/226/72.DAT` to `ROM/226/81.DAT` | 156512 to 317728 |
| 62722–62730 (9 files) | `ROM/226/92.DAT` to `ROM/226/100.DAT` | 119616 to 347088 |
| 62732–62741 (10 files) | `ROM/226/102.DAT` to `ROM/226/111.DAT` | 266592 to 550720 |
| 62747–62753 (7 files) | `ROM/230/106.DAT` to `ROM/230/112.DAT` | 18320 to 343136 |
| 62757–62786 (30 files) | `ROM/230/116.DAT` to `ROM/231/17.DAT` | 50528 to 522512 |
| 67369 | `ROM/215/106.DAT` | 325744 |
| 67375 | `ROM/215/127.DAT` | 803456 |
| 67381 | `ROM/217/27.DAT` | 61088 |
| 67386–67387 (2 files) | `ROM/217/57.DAT` to `ROM/217/58.DAT` | 127920 to 212976 |
| 67389–67391 (3 files) | `ROM/217/61.DAT` to `ROM/217/63.DAT` | 126000 to 182400 |
| 67396 | `ROM/218/88.DAT` | 581968 |
| 67398 | `ROM/218/90.DAT` | 180688 |
| 67403–67404 (2 files) | `ROM/218/109.DAT` to `ROM/218/119.DAT` | 143120 to 199168 |
| 67406–67407 (2 files) | `ROM/218/121.DAT` to `ROM/218/122.DAT` | 138992 to 177440 |
| 67416 | `ROM/219/52.DAT` | 48944 |
| 67421 | `ROM/219/59.DAT` | 750480 |
| 67424 | `ROM/219/101.DAT` | 659744 |
| 67432 | `ROM/219/109.DAT` | 142976 |
| 67435–67437 (3 files) | `ROM/219/112.DAT` to `ROM6/0/92.DAT` | 41696 to 319760 |
| 67447 | `ROM6/0/102.DAT` | 175920 |
| 67455–67456 (2 files) | `ROM/221/100.DAT` to `ROM/221/101.DAT` | 78256 to 80176 |
| 67459 | `ROM/221/104.DAT` | 155600 |
| 67462 | `ROM/222/0.DAT` | 174240 |
| 67465 | `ROM/222/13.DAT` | 76624 |
| 67468–67469 (2 files) | `ROM/222/21.DAT` to `ROM/222/22.DAT` | 58384 to 158976 |
| 67471–67472 (2 files) | `ROM/222/25.DAT` to `ROM/222/32.DAT` | 154928 to 243520 |
| 67487–67490 (4 files) | `ROM7/0/51.DAT` to `ROM7/0/54.DAT` | 70784 to 503664 |
| 67492–67498 (7 files) | `ROM7/0/56.DAT` to `ROM7/0/65.DAT` | 68528 to 318016 |
| 67500–67502 (3 files) | `ROM/223/74.DAT` to `ROM/223/109.DAT` | 335568 to 1175568 |
| 67504 | `ROM/224/24.DAT` | 256272 |
| 67506 | `ROM/224/33.DAT` | 154480 |
| 67508–67509 (2 files) | `ROM/224/35.DAT` to `ROM/224/36.DAT` | 68416 to 82128 |
| 67512 | `ROM/224/54.DAT` | 159712 |
| 67515–67516 (2 files) | `ROM/224/64.DAT` to `ROM/224/65.DAT` | 118800 to 298816 |
| 67518 | `ROM/224/67.DAT` | 119616 |
| 67520–67521 (2 files) | `ROM/224/69.DAT` to `ROM/224/70.DAT` | 87104 to 520032 |
| 67523–67524 (2 files) | `ROM/224/72.DAT` to `ROM/224/73.DAT` | 264112 to 387712 |
| 67531–67532 (2 files) | `ROM/224/80.DAT` to `ROM/224/81.DAT` | 242112 to 245984 |
| 67534 | `ROM/224/83.DAT` | 236576 |
| 67567 | `ROM/226/38.DAT` | 115248 |
| 67569 | `ROM/230/30.DAT` | 280112 |
| 67571–67574 (4 files) | `ROM/230/92.DAT` to `ROM/230/103.DAT` | 84272 to 393456 |
| 67576 | `ROM/231/48.DAT` | 139200 |
| 67586 | `ROM/234/115.DAT` | 234080 |
| 67595–67597 (3 files) | `ROM/234/124.DAT` to `ROM/234/126.DAT` | 95216 to 213952 |
| 67601–67602 (2 files) | `ROM/235/2.DAT` to `ROM/238/40.DAT` | 919344 to 966960 |
| 67604–67607 (4 files) | `ROM/238/42.DAT` to `ROM/238/45.DAT` | 70800 to 1118496 |
| 67609 | `ROM/239/36.DAT` | 364640 |
| 69411–69425 (15 files) | `ROM/231/38.DAT` to `ROM/238/79.DAT` | 56224 to 637136 |
| 69430–69455 (26 files) | `ROM/239/23.DAT` to `ROM/240/89.DAT` | 73200 to 711616 |
| 69460–69463 (4 files) | `ROM/240/94.DAT` to `ROM/240/97.DAT` | 210800 to 316064 |
| 69470–69473 (4 files) | `ROM/241/74.DAT` to `ROM/241/77.DAT` | 87056 to 302912 |
| 69480–69481 (2 files) | `ROM/246/77.DAT` to `ROM/246/78.DAT` | 125536 to 269424 |
| 69484–69487 (4 files) | `ROM/246/81.DAT` to `ROM/246/84.DAT` | 133904 to 248928 |
| 69489 | `ROM/246/86.DAT` | 27936 |
| 69494–69506 (13 files) | `ROM/246/91.DAT` to `ROM/247/49.DAT` | 53744 to 469776 |
| 69514–69515 (2 files) | `ROM/249/45.DAT` to `ROM/249/46.DAT` | 103056 to 119968 |
| 69517–69538 (22 files) | `ROM/250/8.DAT` to `ROM/254/71.DAT` | 148208 to 492160 |
| 69540–69597 (58 files) | `ROM/334/8.DAT` to `ROM/300/96.DAT` | 640 to 543648 |
| 69600–69602 (3 files) | `ROM/293/26.DAT` to `ROM/293/28.DAT` | 41344 to 362064 |
| 69605–69675 (71 files) | `ROM/293/31.DAT` to `ROM/302/116.DAT` | 576 to 521200 |
| 69677–69678 (2 files) | `ROM/302/123.DAT` to `ROM/302/124.DAT` | 290224 to 302928 |
| 69682–69704 (23 files) | `ROM/306/89.DAT` to `ROM/306/111.DAT` | 184336 to 411024 |
| 69709–69783 (75 files) | `ROM/307/0.DAT` to `ROM/311/56.DAT` | 576 to 780832 |
| 69789–69809 (21 files) | `ROM/311/77.DAT` to `ROM/311/97.DAT` | 111120 to 624736 |
| 69814–69913 (100 files) | `ROM/313/38.DAT` to `ROM/316/78.DAT` | 416 to 598784 |
| 69918–69946 (29 files) | `ROM/318/0.DAT` to `ROM/318/74.DAT` | 253392 to 600176 |
| 69948–69967 (20 files) | `ROM/318/76.DAT` to `ROM/318/95.DAT` | 111824 to 480160 |
| 69972–70005 (34 files) | `ROM/320/35.DAT` to `ROM/321/0.DAT` | 22352 to 667952 |
| 70007–70036 (30 files) | `ROM/321/2.DAT` to `ROM/321/31.DAT` | 146656 to 573536 |
| 70038–70040 (3 files) | `ROM/321/33.DAT` to `ROM/321/35.DAT` | 26912 to 480448 |
| 70043–70125 (83 files) | `ROM/321/38.DAT` to `ROM/322/71.DAT` | 32016 to 681904 |
| 70131–70150 (20 files) | `ROM/322/77.DAT` to `ROM/322/96.DAT` | 155312 to 464432 |
| 70153–70156 (4 files) | `ROM/322/99.DAT` to `ROM/322/102.DAT` | 184976 to 471936 |
| 70163–70179 (17 files) | `ROM/323/16.DAT` to `ROM/323/32.DAT` | 195360 to 475408 |
| 70183–70193 (11 files) | `ROM/323/37.DAT` to `ROM/326/58.DAT` | 19136 to 585472 |
| 70197–70299 (103 files) | `ROM/332/56.DAT` to `ROM/342/16.DAT` | 22336 to 729696 |
| 70304–70309 (6 files) | `ROM/343/21.DAT` to `ROM/343/26.DAT` | 246272 to 456496 |
| 70314–70322 (9 files) | `ROM/346/0.DAT` to `ROM/346/8.DAT` | 7504 to 866096 |
| 70324–70325 (2 files) | `ROM/349/15.DAT` to `ROM/349/16.DAT` | 171440 to 326000 |
| 70329 | `ROM/352/22.DAT` | 192928 |
| 70452–70453 (2 files) | `ROM/239/105.DAT` to `ROM/239/106.DAT` | 223648 to 223904 |
| 70456 | `ROM/239/109.DAT` | 211920 |
| 70467 | `ROM/239/120.DAT` | 168496 |
| 70471 | `ROM/239/124.DAT` | 364416 |
| 70473 | `ROM/240/1.DAT` | 217440 |
| 70481–70482 (2 files) | `ROM/250/18.DAT` to `ROM/250/19.DAT` | 162768 to 345376 |
| 70488 | `ROM/250/25.DAT` | 179552 |
| 70490–70491 (2 files) | `ROM/250/27.DAT` to `ROM/250/28.DAT` | 235504 to 398576 |
| 70495–70498 (4 files) | `ROM/250/32.DAT` to `ROM/250/35.DAT` | 76336 to 330272 |
| 70503 | `ROM/250/40.DAT` | 170192 |
| 70511–70513 (3 files) | `ROM/250/48.DAT` to `ROM/250/50.DAT` | 147632 to 249488 |
| 70517–70518 (2 files) | `ROM/258/31.DAT` to `ROM/258/32.DAT` | 125504 to 631120 |
| 70530 | `ROM/258/108.DAT` | 11888 |
| 70562 | `ROM/280/1.DAT` | 182016 |
| 70577 | `ROM/291/53.DAT` | 155568 |
| 70582–70584 (3 files) | `ROM/302/13.DAT` to `ROM/302/81.DAT` | 114448 to 205920 |
| 70605 | `ROM/307/94.DAT` | 367680 |
| 70631–70632 (2 files) | `ROM/311/105.DAT` to `ROM/311/106.DAT` | 581072 to 704304 |
| 70705–70706 (2 files) | `ROM/322/3.DAT` to `ROM/322/4.DAT` | 227984 to 228432 |
| 70721 | `ROM/322/124.DAT` | 288816 |
| 70723 | `ROM/322/127.DAT` | 53232 |
| 70757–70758 (2 files) | `ROM/323/71.DAT` to `ROM/323/72.DAT` | 311360 to 680304 |
| 70775 | `ROM/324/44.DAT` | 490320 |
| 70792 | `ROM/333/12.DAT` | 290640 |
| 70842 | `ROM/338/43.DAT` | 113952 |
| 70855–70856 (2 files) | `ROM/338/72.DAT` to `ROM/338/73.DAT` | 342144 to 430688 |
| 86799–86802 (4 files) | `ROM/278/96.DAT` to `ROM/278/98.DAT` | 261808 to 404992 |
| 86804 | `ROM/279/125.DAT` | 324240 |
| 86812–86815 (4 files) | `ROM/278/106.DAT` to `ROM/278/108.DAT` | 254528 to 394336 |
| 86817–86821 (5 files) | `ROM/280/0.DAT` to `ROM/278/112.DAT` | 311712 to 464544 |
| 86823–86845 (23 files) | `ROM/286/125.DAT` to `ROM/287/28.DAT` | 68960 to 544768 |
| 86849–86851 (3 files) | `ROM/287/50.DAT` to `ROM/287/52.DAT` | 210048 to 239936 |
| 86853 | `ROM/287/54.DAT` | 207552 |
| 86860–86884 (25 files) | `ROM9/2/122.DAT` to `ROM9/3/73.DAT` | 77680 to 319552 |
| 86893–86896 (4 files) | `ROM9/3/82.DAT` to `ROM9/3/96.DAT` | 25856 to 184608 |
| 86898–86919 (22 files) | `ROM9/7/82.DAT` to `ROM/324/57.DAT` | 116112 to 389008 |
| 86923–86924 (2 files) | `ROM9/7/107.DAT` to `ROM9/7/108.DAT` | 175248 to 256224 |
| 86926–86936 (11 files) | `ROM9/7/110.DAT` to `ROM9/7/120.DAT` | 92592 to 364224 |
| 86938–86941 (4 files) | `ROM9/7/122.DAT` to `ROM9/7/125.DAT` | 63232 to 282368 |
| 86943–86953 (11 files) | `ROM9/7/127.DAT` to `ROM9/8/9.DAT` | 130064 to 442176 |
| 86958–86960 (3 files) | `ROM/302/15.DAT` to `ROM/302/17.DAT` | 175664 to 346000 |
| 86962–86965 (4 files) | `ROM/302/19.DAT` to `ROM/302/22.DAT` | 225120 to 357072 |
| 86967–86969 (3 files) | `ROM/302/46.DAT` to `ROM/302/48.DAT` | 172368 to 274928 |
| 86971–86979 (9 files) | `ROM/302/50.DAT` to `ROM/302/105.DAT` | 164272 to 474944 |
| 86990–86998 (9 files) | `ROM/304/99.DAT` to `ROM/306/69.DAT` | 92240 to 286848 |
| 87000–87003 (4 files) | `ROM/306/71.DAT` to `ROM/306/82.DAT` | 79072 to 262336 |
| 87005–87009 (5 files) | `ROM/306/84.DAT` to `ROM/306/88.DAT` | 251376 to 471264 |
| 87011–87012 (2 files) | `ROM/306/120.DAT` to `ROM/306/121.DAT` | 58512 to 96352 |
| 87015–87020 (6 files) | `ROM/309/14.DAT` to `ROM/307/86.DAT` | 118192 to 235024 |
| 87022 | `ROM/308/92.DAT` | 100224 |
| 87024–87043 (20 files) | `ROM/310/20.DAT` to `ROM/313/24.DAT` | 58912 to 441664 |
| 87045–87062 (18 files) | `ROM/313/26.DAT` to `ROM/318/60.DAT` | 79168 to 540672 |
| 87067 | `ROM/316/100.DAT` | 527936 |
| 87070–87077 (8 files) | `ROM/316/103.DAT` to `ROM/316/110.DAT` | 127984 to 404096 |
| 87079 | `ROM/316/112.DAT` | 267696 |
| 87082–87085 (4 files) | `ROM/316/115.DAT` to `ROM/318/113.DAT` | 197632 to 507440 |
| 87090–87100 (11 files) | `ROM/318/118.DAT` to `ROM/320/110.DAT` | 154352 to 396304 |
| 87102–87111 (10 files) | `ROM/320/112.DAT` to `ROM/320/119.DAT` | 159376 to 292448 |
| 87116–87121 (6 files) | `ROM/323/95.DAT` to `ROM/323/100.DAT` | 249616 to 423680 |
| 87125–87129 (5 files) | `ROM/321/115.DAT` to `ROM/323/104.DAT` | 171584 to 334512 |
| 87133–87147 (15 files) | `ROM/323/108.DAT` to `ROM/323/122.DAT` | 158432 to 618960 |
| 87152–87177 (26 files) | `ROM/323/127.DAT` to `ROM/325/100.DAT` | 144240 to 503904 |
| 87184–87199 (16 files) | `ROM/337/92.DAT` to `ROM/337/107.DAT` | 181968 to 684080 |
| 87204–87214 (11 files) | `ROM/337/112.DAT` to `ROM/326/115.DAT` | 101056 to 676480 |
| 87218–87222 (5 files) | `ROM/327/90.DAT` to `ROM/332/114.DAT` | 222144 to 398320 |
| 87228–87232 (5 files) | `ROM/337/125.DAT` to `ROM/338/1.DAT` | 225504 to 419632 |
| 87234–87238 (5 files) | `ROM/338/3.DAT` to `ROM/327/94.DAT` | 195264 to 598016 |
| 87242–87256 (15 files) | `ROM/333/5.DAT` to `ROM/333/0.DAT` | 68416 to 502096 |
| 87258–87260 (3 files) | `ROM/338/5.DAT` to `ROM/338/7.DAT` | 187344 to 277712 |
| 87262–87266 (5 files) | `ROM/333/46.DAT` to `ROM/338/9.DAT` | 141120 to 470096 |
| 87268–87276 (9 files) | `ROM/338/11.DAT` to `ROM/335/73.DAT` | 138464 to 381360 |
| 87279–87284 (6 files) | `ROM/338/15.DAT` to `ROM/338/20.DAT` | 256864 to 519536 |
| 87286–87288 (3 files) | `ROM/345/43.DAT` to `ROM/345/45.DAT` | 206000 to 283600 |
| 87290–87296 (7 files) | `ROM/345/114.DAT` to `ROM/346/46.DAT` | 210112 to 594640 |
| 87300–87306 (7 files) | `ROM/345/120.DAT` to `ROM/345/126.DAT` | 199248 to 718864 |
| 87308 | `ROM/346/47.DAT` | 65936 |
| 87310 | `ROM/346/49.DAT` | 103056 |
| 87321 | `ROM/352/11.DAT` | 134688 |
| 87323–87331 (9 files) | `ROM/352/120.DAT` to `ROM/353/39.DAT` | 93792 to 370016 |
| 87333–87337 (5 files) | `ROM/353/55.DAT` to `ROM/363/50.DAT` | 87680 to 201248 |
| 87357 | `ROM/364/68.DAT` | 166528 |
| 87360 | `ROM/369/5.DAT` | 191344 |
| 87369–87372 (4 files) | `ROM/376/3.DAT` to `ROM/378/92.DAT` | 383792 to 603552 |
| 87815 | `ROM9/0/1.DAT` | 543424 |
| 87825–87831 (7 files) | `ROM/293/99.DAT` to `ROM/293/105.DAT` | 121856 to 426048 |
| 87833–87851 (19 files) | `ROM/293/107.DAT` to `ROM/293/125.DAT` | 126992 to 446064 |
| 87854–87861 (8 files) | `ROM/294/0.DAT` to `ROM/294/7.DAT` | 118640 to 427312 |
| 87864–87871 (8 files) | `ROM/294/10.DAT` to `ROM/294/17.DAT` | 83920 to 383216 |
| 87874–87891 (18 files) | `ROM/294/20.DAT` to `ROM/294/37.DAT` | 105520 to 510864 |
| 87894–87900 (7 files) | `ROM/294/40.DAT` to `ROM/294/46.DAT` | 5120 to 83296 |
| 87903–87910 (8 files) | `ROM/294/49.DAT` to `ROM/294/56.DAT` | 4928 to 43888 |
| 87912–87920 (9 files) | `ROM/294/58.DAT` to `ROM/294/66.DAT` | 5728 to 42784 |
| 87924–87930 (7 files) | `ROM/294/70.DAT` to `ROM/294/76.DAT` | 5520 to 43424 |
| 87934–87940 (7 files) | `ROM/294/80.DAT` to `ROM/294/86.DAT` | 4528 to 37152 |
| 87944–87950 (7 files) | `ROM/294/90.DAT` to `ROM/294/96.DAT` | 6496 to 54032 |
| 87952–87960 (9 files) | `ROM/294/98.DAT` to `ROM/294/106.DAT` | 4896 to 59856 |
| 87964–87971 (8 files) | `ROM/294/110.DAT` to `ROM/294/117.DAT` | 9760 to 56848 |
| 87973–87991 (19 files) | `ROM/294/119.DAT` to `ROM/295/9.DAT` | 13456 to 45328 |
| 87994–88001 (8 files) | `ROM/295/12.DAT` to `ROM/295/19.DAT` | 13536 to 39072 |
| 88004–88011 (8 files) | `ROM/295/22.DAT` to `ROM/295/29.DAT` | 9296 to 43616 |
| 88014–88031 (18 files) | `ROM/295/32.DAT` to `ROM/295/49.DAT` | 14096 to 56432 |
| 88034–88069 (36 files) | `ROM/295/52.DAT` to `ROM/295/80.DAT` | 9504 to 450704 |
| 88547–88581 (35 files) | `ROM/295/85.DAT` to `ROM/295/112.DAT` | 5728 to 16064 |
| 89059–89093 (35 files) | `ROM/295/117.DAT` to `ROM/296/16.DAT` | 5488 to 14544 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 90083–90117 (35 files) | `ROM/296/53.DAT` to `ROM/296/80.DAT` | 5536 to 17920 |
| 90595–90629 (35 files) | `ROM/296/85.DAT` to `ROM/296/112.DAT` | 7008 to 33456 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 91619–91653 (35 files) | `ROM/297/21.DAT` to `ROM/297/48.DAT` | 6544 to 18592 |
| 92131–92165 (35 files) | `ROM/297/53.DAT` to `ROM/297/80.DAT` | 7696 to 15552 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 93155–93189 (35 files) | `ROM/297/117.DAT` to `ROM/298/16.DAT` | 6880 to 23776 |
| 93667–93701 (35 files) | `ROM/298/21.DAT` to `ROM/298/48.DAT` | 7584 to 23488 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 94691–94725 (35 files) | `ROM/298/85.DAT` to `ROM/298/112.DAT` | 4688 to 24368 |
| 95203–95237 (35 files) | `ROM/298/117.DAT` to `ROM/299/16.DAT` | 5616 to 24368 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 96227–96261 (35 files) | `ROM/299/56.DAT` to `ROM/299/90.DAT` | 6816 to 20352 |
| 96739–96773 (35 files) | `ROM/299/91.DAT` to `ROM/299/125.DAT` | 7168 to 38912 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 97763–97797 (35 files) | `ROM/300/30.DAT` to `ROM/300/57.DAT` | 8144 to 14176 |
| 98275–98309 (35 files) | `ROM/300/62.DAT` to `ROM/300/89.DAT` | 9024 to 18224 |
| 99907–100028 (122 files) | `ROM/309/20.DAT` to `ROM/310/13.DAT` | 251632 to 2131392 |
| 100035–100099 (65 files) | `ROM/341/100.DAT` to `ROM/380/3.DAT` | 13552 to 1460800 |
| 100507–100519 (13 files) | `ROM/321/64.DAT` to `ROM/378/110.DAT` | 5776 to 53440 |
| 101739–101806 (68 files) | `ROM/345/47.DAT` to `ROM/352/115.DAT` | 47168 to 1106304 |
| 101809–101904 (96 files) | `ROM/352/118.DAT` to `ROM/384/107.DAT` | 40208 to 2489872 |
| 102239–102244 (6 files) | `ROM/339/41.DAT` to `ROM/339/46.DAT` | 236496 to 598672 |
| 102249–102254 (6 files) | `ROM/339/51.DAT` to `ROM/339/56.DAT` | 134864 to 576640 |
| 102259–102264 (6 files) | `ROM/339/61.DAT` to `ROM/339/66.DAT` | 264400 to 619360 |
| 102269–102274 (6 files) | `ROM/339/71.DAT` to `ROM/339/76.DAT` | 259488 to 598832 |
| 102279–102284 (6 files) | `ROM/339/81.DAT` to `ROM/339/86.DAT` | 107456 to 499520 |
| 102289–102294 (6 files) | `ROM/339/91.DAT` to `ROM/339/96.DAT` | 293344 to 664768 |
| 102299–102304 (6 files) | `ROM/339/101.DAT` to `ROM/339/106.DAT` | 288864 to 671040 |
| 102311 | `ROM/339/113.DAT` | 7232 |
| 102313–102314 (2 files) | `ROM/339/115.DAT` to `ROM/339/116.DAT` | 7280 to 25040 |
| 102321 | `ROM/339/123.DAT` | 3840 |
| 102323–102324 (2 files) | `ROM/339/125.DAT` to `ROM/339/126.DAT` | 4768 to 9008 |
| 102331 | `ROM/340/5.DAT` | 7680 |
| 102333–102334 (2 files) | `ROM/340/7.DAT` to `ROM/340/8.DAT` | 8176 to 31472 |
| 102341 | `ROM/340/15.DAT` | 8032 |
| 102343–102344 (2 files) | `ROM/340/17.DAT` to `ROM/340/18.DAT` | 12832 to 28256 |
| 102351 | `ROM/340/25.DAT` | 5328 |
| 102353–102354 (2 files) | `ROM/340/27.DAT` to `ROM/340/28.DAT` | 4160 to 8592 |
| 102361 | `ROM/340/35.DAT` | 10864 |
| 102363–102364 (2 files) | `ROM/340/37.DAT` to `ROM/340/38.DAT` | 11040 to 30032 |
| 102371 | `ROM/340/45.DAT` | 6928 |
| 102373–102374 (2 files) | `ROM/340/47.DAT` to `ROM/340/48.DAT` | 8112 to 26816 |
| 102379–102384 (6 files) | `ROM/340/53.DAT` to `ROM/340/58.DAT` | 5664 to 79424 |
| 102389–102394 (6 files) | `ROM/340/63.DAT` to `ROM/340/68.DAT` | 6016 to 42768 |
| 102399–102404 (6 files) | `ROM/340/73.DAT` to `ROM/340/78.DAT` | 6672 to 46064 |
| 102409–102414 (6 files) | `ROM/340/83.DAT` to `ROM/340/88.DAT` | 12960 to 46064 |
| 102419–102424 (6 files) | `ROM/340/93.DAT` to `ROM/340/98.DAT` | 4160 to 60816 |
| 102429–102434 (6 files) | `ROM/340/103.DAT` to `ROM/340/108.DAT` | 11760 to 54672 |
| 102439–102444 (6 files) | `ROM/340/113.DAT` to `ROM/340/118.DAT` | 8112 to 46384 |
| 102475 | `ROM/372/10.DAT` | 205520 |
| 102482 | `ROM/378/95.DAT` | 758400 |
| 102705–102737 (33 files) | `ROM/351/100.DAT` to `ROM/372/17.DAT` | 50240 to 548352 |
| 102739–102743 (5 files) | `ROM/375/105.DAT` to `ROM/384/109.DAT` | 206624 to 483536 |
| 102768 | `ROM/351/104.DAT` | 222080 |

</details>
<!-- xidats:generated:end files -->
