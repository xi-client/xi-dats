# `Chunk_2B`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `25476` files, ids `1300..102768` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 25476 / seen-unexplained 0` |
| **Readers** | `0x10071270`<br>`0x10071E00`<br>`0x10019730`<br>`0x10019A50`<br>`0x10019B30`<br>`0x10019EE0`<br>`0x1001A8E0`<br>`0x1001AC50` |
<!-- xidats:generated:end info -->

## Description

Type `0x2B` stores skeletal animation: a list of bone indices, constant transforms,
and references to quaternion, translation and scale key channels. Multiple
animations can occur in one [resource container](../Basics/ResourceContainer.md).
The four bytes at the start of the enclosing chunk identify the animation;
`0x1001AC50` requests type `0x2B` with that identifier when adding a motion to a
playback queue. `0x10019A50` applies its bone records during pose evaluation.
The catalogue marks none of these files as seen loaded; that does not show they
are never loaded.

The layout below describes bytes on disk. The client copies a chunk verbatim to
offset `0x20` of a loaded resource (`0x10071E00`), so payload offset `p` becomes
resource offset `0x30 + p`. Runtime pointers in the resource prefix are not disk
fields. Initialization subsequently changes some payload values.

## Layout

All integers are little endian; floats are IEEE 754 binary32. Structures are
packed without implicit alignment. Offsets in the first structure are relative
to the payload, 16 bytes after the enclosing chunk header. Offsets in the second
are relative to one bone record.

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `10` |
| **record-size** | `84` |
| **record-count-field** | `boneCount` |

```cpp
#pragma pack(push, 1)
struct MotionPrefix {
    uint8_t version;                  // +0x00
    uint8_t initialized;              // +0x01
    int16_t boneCount;                // +0x02
    int16_t frameCount;               // +0x04, stored key count before initialization
    float phaseRate;                  // +0x06, deliberately unaligned
};
struct MotionBone {
    int32_t boneIndex;                // +0x00
    uint32_t rotationChannel[4];      // +0x04
    float rotationConstant[4];        // +0x14
    uint32_t translationChannel[3];   // +0x24
    float translationConstant[3];     // +0x30
    uint32_t scaleChannel[3];         // +0x3C
    float scaleConstant[3];           // +0x48
};
#pragma pack(pop)
```

Exactly `boneCount` records start at payload `+0x0A`, with stride `0x54`.
The remaining bytes contain float keys and trailing alignment bytes. Channel
indices count **four-byte words from payload `+0x0A`**, including the words occupied
by the bone records. They are neither byte offsets nor indices from the end of
the records. A nonzero channel index `j` addresses its frame `k` at
`payload + 10 + 4 * (j + k)`.

The enclosing header uses `type = wordAt4 & 0x7F` and
`chunkBytes = ((wordAt4 >> 7) & 0x7FFFF) * 16`, including its 16 bytes.
Walk those lengths from the beginning of the file and select type `0x2B`;
the file itself need not start with that type. Reject zero lengths, incomplete
headers and chunks extending past EOF. The enclosing header's other flag bits
and its last eight bytes are outside this payload description; their complete
meaning is **unverified** here.

## Fields

All values below come from the generated census over every file of the page:
265,065 payloads and 12,251,016 bone records across 25,476 files. Aliased
catalogue rows are counted separately. They are measured values, not limits
imposed by the encoding. The 10-byte prefix and the declared 84-byte records fit
in every selected payload; the variable remainder after them is not validated.

### version

Format version byte. The census measures `0` in all 265,065 payloads across
25,476 files. `0x10019730` reports a version error for any nonzero byte, then
continues through the initialization logic. No nonzero version occurs in the
install, so the behavior of other versions as a file format is **unverified**.

### initialized

One-time initialization latch. The census measures `0` in all 265,065 payloads.
`0x10019730` skips its fixups when this byte is nonzero and sets it to `1` after
processing. Do not set it merely to parse a file; it describes the client's
in-memory processing state.

### boneCount

Number of 84-byte bone records; the census measures `1..120` (0x78), 119
distinct values over 265,065 payloads. The most common counts are `10`
(54,617 records), `16` (24,383), `73` (24,128), `71` (22,342) and `12`
(20,428). `0x10019A50` sign-extends this halfword and uses it as its loop count. A parser
should reject a negative count and check `10 + 84 * boneCount <= payloadBytes`.

### frameCount

Stored number of keys per animated scalar channel; the census measures `1..501`
(0x1F5), 229 distinct values over 265,065 payloads. The most common counts are
`2` (46,115 records), `10` (18,257), `19` (16,356), `16` (12,149) and `17`
(11,387). On first initialization, `0x10019730` decrements a nonzero value in place.
The resulting signed halfword is the playback phase limit used by `0x1001A8E0`;
the disk value must be retained when checking the available key sequence.
The samplers fetch both `floor(phase)` and its successor, so normal playback
uses phases below the initialized limit. Do not decrement this value twice.

### phaseRate

Scalar controlling advancement through key positions. The census measures
`0.01..66`, 743 distinct binary32 values over 265,065 payloads. The most common
values are `1` (120,935 records), `0.5` (100,138), `0.25` (10,173), `0.3`
(6,629) and `0.4` (4,475). `0x1001A8E0` normally advances phase by the frame-step value multiplied by
`phaseRate * 0.5 * queueSpeed`. It has a special increment of `1.0` when the
effective phase limit is `2.0` and half the rate is `0.5`. This field is not an
integer frame duration; a conversion to seconds is **unverified** here.

### boneIndex

Signed 32-bit index of the skeleton bone receiving this record. The census
measures `0..119` (0x77), 120 distinct values over 12,251,016 records. The most
common are `40` (135,129 records), `38` (135,059), `39` (135,046), `41`
(134,910) and `42` (134,801). `0x10019A50` uses it to index a bone flag array; the samplers address that bone's
pose row, with 13 floats per row. It is a skeleton index, not the record's ordinal.
Bone `0` has its output scale forced to `(1, 1, 1)` by both samplers.

### rotationChannel

Four channel words for quaternion components, in the order written to the four
rotation floats of the pose row. The low 31 bits select a key sequence, or select
the corresponding `rotationConstant` when zero. Bit 31 causes the bone's sampling
to stop when the caller's sampling mode is nonzero; it is tested before masking.
Consequently `0x80000000` is a meaningful flagged constant channel.

The census measures element values `0..2147483648` (0x80000000) over
12,251,016 records. The most common four-word patterns are all zeros (4,192,722
records), four `0x80000000` words (2,403,608 records) and `0, 0, 0, 1533`
(11,553 records). Both zero and bit-31-flagged words occur.
`0x10019B30` and `0x10019EE0` load adjacent keys and interpolate their quaternion
through `0x10033220`; treating the four components as independent final linear
outputs would omit that quaternion operation.

### rotationConstant

Four binary32 quaternion components used when the corresponding masked channel
index is zero. The census prints element values `-1..1` over 12,251,016 records.
The most common four-word patterns are `0, 0, 0, 1` (3,281,436 records),
`0, 0, 0, 0.99999994` (459,969) and `0, 0, 0, 1.0000001` (186,758); `0` and `1`
are common. Values are dimensionless. `0x10019B30` and `0x10019EE0` copy them
into quaternion temporaries before interpolation; the stored values need not be
renormalized to parse the file.

### translationChannel

Three word indices for translation axes. As with rotation, zero masked indices
use constants, and the samplers mask off bit 31 for key addressing. In
`0x10019B30`, bit 31 of the **first** word with a nonzero sampling mode suppresses
translation, writes zero translation and still samples scale. That suppression
branch is not present in `0x10019EE0`, which samples the masked translation indices
while blending an already populated pose row.

The census measures element values `0..195153` (0x2FA51) over 12,251,016
records; the most common three-word pattern is `0, 0, 0` (10,394,556 records).
No stored word has bit 31 set. The client can set the first
word's high bit during its initialization fixups; it is not a second key table.

### translationConstant

Three binary32 translation components used when the matching masked channel index
is zero. The census measures element values `-132149147598848..147246796505088`
over 12,251,016 records; the most common three-word pattern is `0, 0, 0`
(8,486,785 records). The measured extremes include records far outside the usual
transform range. The values are in the model's translation coordinate space;
their physical unit is **unverified**.
`0x10019730` reads these fields in its fixups, and `0x10019B30` and `0x10019EE0`
use them for linear interpolation between the selected key and its successor.

### scaleChannel

Three word indices for scale axes. A zero word uses the matching `scaleConstant`.
Unlike rotation and translation addressing, these words are used without masking
bit 31 in the samplers. The census measures element values `0..195846` (0x2FD06)
over 12,251,016 records; the most common three-word pattern is `0, 0, 0`
(12,077,458 records). `0x10019B30` and `0x10019EE0` read these words and
interpolate the referenced float keys. Do not apply the rotation-channel flag mask
to a scale word.

### scaleConstant

Three dimensionless binary32 scale components used for zero scale-channel words.
The census measures element values `-33.012665..809999990784` over 12,251,016
records; the most common three-word pattern is `1, 1, 1` (10,968,123 records).
`0x10019B30` and `0x10019EE0` copy these values into the pose row when the
matching scale word is zero. Bone `0`'s final unit-scale override applies even
when these stored values differ.

The bytes after the bone records hold the float keys addressed by the channel
words. The census does not classify them because each sequence's location comes
from a channel word rather than from a fixed record offset. A parser should
bound-check every referenced sequence against the payload before reading it. The
bytes that no channel references are not validated by the census; do not require
them to be zero padding and do not decode them as more bone records. Any semantic
use of those unreferenced bytes is **unverified**.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`25,476` of `25,476` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MotionPrefix` | once per type-0x2B chunk payload | 265,065 | 25,476 |
| `MotionBone` | repeated after the 10-byte payload prefix (`boneCount` records) | 12,251,016 | 25,476 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `version` | `uint8_t` | +0x00 | always zero | `0` |
| `initialized` | `uint8_t` | +0x01 | always zero | `0` |
| `boneCount` | `int16_t` | +0x02 | widely variable | 1 .. 120 (0x78), 119 distinct; most common `10 (0xA)` ×54,617, `16 (0x10)` ×24,383, `73 (0x49)` ×24,128, `71 (0x47)` ×22,342, `12 (0xC)` ×20,428 |
| `frameCount` | `int16_t` | +0x04 | widely variable | 1 .. 501 (0x1F5), 229 distinct; most common `2` ×46,115, `10 (0xA)` ×18,257, `19 (0x13)` ×16,356, `16 (0x10)` ×12,149, `17 (0x11)` ×11,387 |
| `phaseRate` | `float` | +0x06 | widely variable | 0.01 .. 66, 743 distinct; most common `1` ×120,935, `0.5` ×100,138, `0.25` ×10,173, `0.3` ×6,629, `0.4` ×4,475 |
| `boneIndex` | `int32_t` | +0x00 | contiguous range | 0 .. 119 (0x77), 120 distinct; most common `40 (0x28)` ×135,129, `38 (0x26)` ×135,059, `39 (0x27)` ×135,046, `41 (0x29)` ×134,910, `42 (0x2A)` ×134,801 |
| `rotationChannel` | `uint32_t[4]` | +0x04 | widely variable | more than 65,536 distinct; element values 0 .. 2147483648 (0x80000000); most common `00000000000000000000000000000000` ×4,192,722, `00000080000000800000008000000080` ×2,403,608, `000000000000000000000000FD050000` ×11,553 |
| `rotationConstant` | `float[4]` | +0x14 | widely variable | more than 65,536 distinct; element values -1 .. 1; most common `0000000000000000000000000000803F` ×3,281,436, `000000000000000000000000FFFF7F3F` ×459,969, `0000000000000000000000000100803F` ×186,758 |
| `translationChannel` | `uint32_t[3]` | +0x24 | widely variable | more than 65,536 distinct; element values 0 .. 195153 (0x2FA51); most common `000000000000000000000000` ×10,394,556, `00000000FA00000000000000` ×2,558, `000000005401000000000000` ×2,177 |
| `translationConstant` | `float[3]` | +0x30 | widely variable | more than 65,536 distinct; element values -132149147598848 .. 147246796505088; most common `000000000000000000000000` ×8,486,785, `000000000000008000000080` ×238,722, `000000000000000000000080` ×236,383 |
| `scaleChannel` | `uint32_t[3]` | +0x3C | widely variable | 40,691 distinct; element values 0 .. 195846 (0x2FD06); most common `000000000000000000000000` ×12,077,458, `1D0C0000270C0000310C0000` ×764, `430C00004D0C0000570C0000` ×510 |
| `scaleConstant` | `float[3]` | +0x48 | widely variable | 25,104 distinct; element values -33.012665 .. 809999990784; most common `0000803F0000803F0000803F` ×10,968,123, `6666663F6666663F6666663F` ×377,011, `3333933F3333933F3333933F` ×117,401 |

Relations found in every record:

- `boneCount` = the record count in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `version` | `MotionPrefix` | `0x10019EE0` (+0x10 from the chunk start at 0x1001A0C4) |
| `initialized` | `MotionPrefix` | none |
| `boneCount` | `MotionPrefix` | none |
| `frameCount` | `MotionPrefix` | `0x10019B30` (+0x4 at 0x10019C46); `0x10019EE0` (+0x4 at 0x10019F9C, 0x10019FED, 0x1001A08D); `0x10019EE0` (+0x14 from the chunk start at 0x1001A0D0); `0x1001A8E0` (+0x4 at 0x1001AA0A, 0x1001AAD5); `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08) |
| `phaseRate` | `MotionPrefix` | `0x10071270` (+0x16 from the chunk start at 0x100718A3, 0x1007190B) |
| `boneIndex` | `MotionBone` | offset 0: not matched (every plain register read would match) |
| `rotationChannel` | `MotionBone` | `0x10019B30` (+0x4 at 0x10019C46); `0x10019EE0` (+0x4 at 0x10019F9C, 0x10019FED, 0x1001A08D); `0x1001A8E0` (+0x4 at 0x1001AA0A, 0x1001AAD5); `0x10071E00` (+0x4 at 0x10071E08) |
| `rotationConstant` | `MotionBone` | `0x10019EE0` (+0x14 at 0x1001A0D0); `0x10071270` (+0x14 at 0x1007187A) |
| `translationChannel` | `MotionBone` | `0x10019EE0` (+0x24 at 0x1001A116); `0x1001A8E0` (+0x24 at 0x1001A91A, 0x1001A9A0, 0x1001A9B4, 0x1001A9BA and 3 more); `0x10071270` (+0x24 at 0x10071319, 0x1007132B, 0x10071361, 0x10071374) |
| `translationConstant` | `MotionBone` | `0x10019730` (+0x30 at 0x1001973A, 0x10019749) |
| `scaleChannel` | `MotionBone` | none |
| `scaleConstant` | `MotionBone` | none |

Readers decoded: `0x10019730`, `0x10019A50`, `0x10019B30`, `0x10019EE0`, `0x1001A8E0`, `0x1001AC50`, `0x10071270`, `0x10071E00`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

There is no payload compression or encryption on the verified load path:
`0x10071E00` copies the descriptor and its payload verbatim. Read the 10-byte
prefix, then exactly the declared number of bone records. Retain the original
channel words and disk frame count. Key indices refer to the shared word origin
at payload `+10`, not to pointers requiring relocation.

The following C# console program parses every type `0x2B` occurrence in a real
resource DAT supplied as its argument (for example `ROM/3/2.DAT`). It returns the
prefix, bone records and per-channel key arrays, retaining flags and constants.
It validates bounds before allocating key arrays and never reads another chunk
as part of a motion.

```csharp
using System;
using System.IO;
using System.Collections.Generic;
using System.Buffers.Binary;

byte[] file = File.ReadAllBytes(args[0]);
int motions = 0, bones = 0;
for (int at = 0; at < file.Length; ) {
    if (file.Length - at < 16) throw new InvalidDataException("Chunk header");
    uint packed = U32(file, at + 4);
    int length = (int)((packed >> 7) & 0x7FFFF) * 16;
    if (length < 16 || length > file.Length - at)
        throw new InvalidDataException("Chunk length");
    if ((packed & 127) == 43) {
        Motion motion = Parse(file.AsSpan(at + 16, length - 16));
        motions++; bones += motion.Bones.Count;
        Console.WriteLine($"{at:X}: {motion.Bones.Count} bones, " +
            $"{motion.FrameCount} stored keys, rate {motion.PhaseRate:R}");
    }
    at += length;
}
Console.WriteLine($"{motions} motions, {bones} bones");

static uint U32(ReadOnlySpan<byte> s, int p) =>
    BinaryPrimitives.ReadUInt32LittleEndian(s.Slice(p, 4));
static short I16(ReadOnlySpan<byte> s, int p) =>
    BinaryPrimitives.ReadInt16LittleEndian(s.Slice(p, 2));
static float F32(ReadOnlySpan<byte> s, int p) =>
    BitConverter.Int32BitsToSingle(unchecked((int)U32(s, p)));

static Motion Parse(ReadOnlySpan<byte> p) {
    if (p.Length < 10) throw new InvalidDataException("Motion prefix");
    if (p[0] != 0 || p[1] != 0)
        throw new InvalidDataException("Unsupported version or initialized input");
    int count = I16(p, 2), frames = I16(p, 4);
    if (count < 0 || frames < 1 || count > (p.Length - 10) / 84)
        throw new InvalidDataException("Motion counts");
    var result = new Motion(p[0], p[1], frames, F32(p, 6), new());
    for (int i = 0; i < count; i++) {
        int b = 10 + 84 * i;
        var channels = new List<Channel>();
        for (int group = 0; group < 3; group++) {
            int n = group == 0 ? 4 : 3;
            int wordOffset = group == 0 ? 4 : group == 1 ? 36 : 60;
            int constantOffset = wordOffset + 4 * n;
            for (int c = 0; c < n; c++) {
                uint word = U32(p, b + wordOffset + 4 * c);
                uint index = group == 2 ? word : word & 0x7FFFFFFF;
                float[] keys = Array.Empty<float>();
                if (index != 0) {
                    long start = 10L + 4L * index;
                    long end = start + 4L * frames;
                    if (start < 10L + 84L * count || end > p.Length)
                        throw new InvalidDataException("Key sequence bounds");
                    keys = new float[frames];
                    for (int k = 0; k < frames; k++)
                        keys[k] = F32(p, (int)start + 4 * k);
                }
                channels.Add(new Channel(word,
                    F32(p, b + constantOffset + 4 * c), keys));
            }
        }
        result.Bones.Add(new Bone(unchecked((int)U32(p, b)), channels));
    }
    return result;
}
record Channel(uint Word, float Constant, float[] Keys);
record Bone(int Index, List<Channel> Channels); // rotation[4], translation[3], scale[3]
record Motion(byte Version, byte Initialized, int FrameCount, float PhaseRate,
              List<Bone> Bones);
```

For `ROM/3/2.DAT`, the first selected chunk starts at file offset `0x2CDF0`.
It has 94 bone records and the file contains 18 selected chunks. In particular,
the first file header and the first motion prefix are at different offsets.

To reproduce client initialization, `0x10019730` also has two conditional fixups
based on the current resource-file id, not on `version`: ids 49442, 50189 and
49449 replace scale values equal to `10.5` with `-5.5`, in the constant or indexed
sequence as appropriate, over the initialized frame-count range. For ids in
the inclusive ranges `1308..1315`, `1736..1743` and `39283..39290`, it inspects
chunks whose identifier's high
halfword is `0x316C`, `0x316D` or `0x3170`. For each bone it tests the first three
rotation components (their constants for zero masked indices, otherwise their
indexed keys), then the indexed translation keys. A zero translation word is
treated as zero in this test, without examining its constant. If none of those
inspected values is nonzero, it sets bit 31 of the first translation word.
The key loops inspect the initialized frame-count range, excluding the last
stored key. The ranges follow from `0x100C51C0` with pairs `(0,8)..(0,15)`,
`(0,436)..(0,443)` and `(1,8)..(1,15)`: the first two add 1300; the third calls
`0x100C5260`, which adds 39275. A parser needs neither fixup to extract
the stored animation; an exact playback implementation must account for them.

## Readers

The September client uses these functions on this path:

- `0x10071270`: selects the resource implementation for chunk type `0x2B`.
- `0x10071E00`: copies the enclosing chunk, including payload, into the resource.
- `0x10019730`: checks the version and performs the one-time frame and channel fixups.
- `0x10019A50`: walks `boneCount` records with stride `0x54` and selects overwrite or blend sampling.
- `0x10019B30`: samples one bone into a pose row, with mode-dependent suppression.
- `0x10019EE0`: interpolates and blends one bone into an existing pose row.
- `0x1001A8E0`: advances playback phase using the initialized frame count and rate.
- `0x1001AC50`: resolves a type `0x2B` animation identifier for a motion queue.

<!-- xidats:generated:begin readers -->
- `0x10071270`
- `0x10071E00`
- `0x10019730`
- `0x10019A50`
- `0x10019B30`
- `0x10019EE0`
- `0x1001A8E0`
- `0x1001AC50`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 1300 | `ROM/3/2.DAT` | 543424 | unknown |
| 1301 | `ROM/3/3.DAT` | 315888 | unknown |
| 1302 | `ROM/3/4.DAT` | 315888 | unknown |
| 1303 | `ROM/3/5.DAT` | 315888 | unknown |
| 1304 | `ROM/3/2.DAT` | 543424 | unknown |
| 1305 | `ROM/3/3.DAT` | 315888 | unknown |
| 1306 | `ROM/3/4.DAT` | 315888 | unknown |
| 1307 | `ROM/3/5.DAT` | 315888 | unknown |
| 1308 | `ROM/97/58.DAT` | 101888 | unknown |
| 1309 | `ROM/97/59.DAT` | 76720 | unknown |
| 1310 | `ROM/97/60.DAT` | 80320 | unknown |
| 1311 | `ROM/97/61.DAT` | 219536 | unknown |
| 1312 | `ROM/97/62.DAT` | 80224 | unknown |
| 1313 | `ROM/97/63.DAT` | 108192 | unknown |
| 1314 | `ROM/97/64.DAT` | 95760 | unknown |
| 1315 | `ROM/97/65.DAT` | 78640 | unknown |
| 1316 | `ROM/97/66.DAT` | 513472 | unknown |
| 1317 | `ROM/97/67.DAT` | 562160 | unknown |
| 1318 | `ROM/97/68.DAT` | 511456 | unknown |
| 1319 | `ROM/97/69.DAT` | 668320 | unknown |
| 1320 | `ROM/97/70.DAT` | 924768 | unknown |
| 1321 | `ROM/97/71.DAT` | 648480 | unknown |
| 1322 | `ROM/97/72.DAT` | 772496 | unknown |
| 1323 | `ROM/97/73.DAT` | 782416 | unknown |
| 1324 | `ROM/97/74.DAT` | 609168 | unknown |
| 1325 | `ROM/159/51.DAT` | 1294336 | unknown |
| 1326 | `ROM/238/46.DAT` | 1494672 | unknown |
| 1327 | `ROM/238/47.DAT` | 765088 | unknown |
| 1328 | `ROM/313/64.DAT` | 670272 | unknown |
| 1329 | `ROM/317/121.DAT` | 363632 | unknown |
| 1330 | `ROM/363/22.DAT` | 1059344 | unknown |
| 1331 | `ROM/4/127.DAT` | 245680 | unknown |
| 1332 | `ROM/3/6.DAT` | 234064 | unknown |
| 1336 | `ROM/3/10.DAT` | 225136 | unknown |
| 1337 | `ROM/3/11.DAT` | 251104 | unknown |
| 1342 | `ROM/3/16.DAT` | 254416 | unknown |
| 1345 | `ROM/3/19.DAT` | 225136 | unknown |
| 1346 | `ROM/3/20.DAT` | 225136 | unknown |
| 1347 | `ROM/3/21.DAT` | 276880 | unknown |
| 1350 | `ROM/3/24.DAT` | 5376 | unknown |
| 1351 | `ROM/3/25.DAT` | 77120 | unknown |
| 1352 | `ROM/3/26.DAT` | 5264 | unknown |
| 1353 | `ROM/3/27.DAT` | 94576 | unknown |
| 1354 | `ROM/3/28.DAT` | 34624 | unknown |
| 1355 | `ROM/3/29.DAT` | 95936 | unknown |
| 1356 | `ROM/3/30.DAT` | 12768 | unknown |
| 1357 | `ROM/142/100.DAT` | 134928 | unknown |
| 1360 | `ROM/3/34.DAT` | 241872 | unknown |
| 1361 | `ROM/3/35.DAT` | 277728 | unknown |
| 1362 | `ROM/3/36.DAT` | 256896 | unknown |

25426 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked a7b3b361c7fa83703ba659f3f3bf97789d0986b4c71ca855058be0738b7119e9 -->
