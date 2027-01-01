# Textured effect animation (chunk type 0x21)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 4561 files under 4680 file IDs, from 0 to 109110 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 6000 to 15495456 bytes |
| **Chunks** | 12412 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds textured triangles for effects, including animated flat shapes, lightmap effects, and lens flares.
A lens flare is a row of bright shapes placed across the screen around a visible light.
The client prepares its texture and animation data when the resource loads, then draws frames through the linked effect element.
It uses [textures](Chunk_20.md) in a [resource container](../Basics/ResourceContainer.md).

## Layout

All integers are little-endian; floats are IEEE 754 binary32 values.
Offsets below start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct AnimationHeader {             // 24 bytes
    int16_t textureScaleMode;         // +0x00
    int16_t frameCount;               // +0x02
    uint8_t referenceOnly;            // +0x04
    int8_t partCount;                 // +0x05
    int8_t trianglePairCount;         // +0x06
    uint8_t disableTextureScale;      // +0x07
    char textureKey[16];              // +0x08
};
struct FrameHeader {                 // 4 bytes
    uint16_t storedHead;              // +0x00
    uint8_t groupCount;               // +0x02
    uint8_t storedTail;               // +0x03
};
struct FlarePartHeader {             // 20 bytes
    uint16_t storedHead;              // +0x00
    int8_t groupCount;                // +0x02
    uint8_t storedTail;               // +0x03
    float screenOffsetScale;         // +0x04
    uint8_t storedBytes[12];          // +0x08
};
struct EffectVertex {                // 24 bytes
    float x;                         // +0x00
    float y;                         // +0x04
    float z;                         // +0x08
    uint32_t color;                   // +0x0C
    float u;                         // +0x10
    float v;                         // +0x14
};
#pragma pack(pop)
```

The 24-byte header comes first. `referenceOnly` selects the following layout:

| Value | Following data |
|---|---|
| 0 | `frameCount` frames; each is one `FrameHeader`, then `6 * groupCount` vertices. |
| Nonzero | `partCount` lens-flare parts; each is one `FlarePartHeader`, then `6 * groupCount` vertices. |

Each group contains six vertices and forms two triangles in the ordinary animation and lens-flare draw paths.
For frames, the next header starts `4 + 144 * groupCount` bytes after the current header.
For lens flares, the next header starts `20 + 144 * groupCount` bytes after the current header.
The final 0, 4, 8, or 12 bytes align the complete chunk to 16 bytes; preserve these bytes when editing.
There are no internal gaps between the declared records. All record starts are aligned to 4 payload bytes.

## Fields

The values cover 12,412 chunks in 4,561 physical DAT paths addressed by file IDs; aliases of one path count once. Counts in parentheses are records.
These contain 11,357 frame chunks with 30,001 frame headers and 192,024 vertices, plus 1,055 flare chunks with 14,180 parts and 89,088 vertices.
The 7,498,240 payload bytes divide into 7,448,180 header and vertex bytes, plus 50,060 alignment bytes.
Only frame UV fields contain nonfinite floats: U has 36 NaNs and 198 positive infinities; V has 45 NaNs and 189 positive infinities.
Every other float is finite. Float ranges below describe finite values.
Float lists round to six significant digits; counts combine stored values that round to the same displayed number.

### AnimationHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `textureScaleMode` | `int16_t` | Frame UV scaling: signed values at most 0 keep UVs unchanged; values at least 1 enable division by texture width and height, unless disabled. | `0` = no dimension scaling (10,497); `1` = enable dimension scaling (1,915). Flare headers are 0; the client enables scaling for any signed value at least 1. |
| 0x02 | `frameCount` | `int16_t` | Number of frame blocks; bounds the animation frame index. Lens flares use partCount instead. | `1` (9,677); `2` (823); `3` (5); `4` (2); `5` (1); `6` (4); `7` (30); `8` (39); `9` (5); `11` (1); `12` (405); `13` (11); `14` (12); `15` (5); `16` (709); `17` (229); `18` (156); `20` (3); `21` (3); `24` (5); `26` (216); `28` (1); `29` (3); `32` (35); `33` (1); `36` (1); `40` (8); `47` (5); `48` (8); `52` (4); `58` (1); `106` (1); `111` (1); `112` (1); `240` (1); range 1 to 240 frames, integer step 1. |
| 0x04 | `referenceOnly` | `uint8_t` | 0 builds animation geometry; nonzero retains the texture key for later flare drawing. | `0` = frame geometry (11,357); `1` = saved texture reference (1,055). The client accepts any nonzero byte for the second path. |
| 0x05 | `partCount` | `int8_t` | Flare part count; ribbon animation uses this count to size its four-corner cache. | `-16` (1); `1` (9,677); `2` (823); `3` (5); `4` (2); `5` (1); `6` (4); `7` (30); `8` (39); `9` (5); `11` (1); `12` (405); `13` (11); `14` (12); `15` (5); `16` (709); `17` (229); `18` (156); `20` (3); `21` (3); `24` (5); `26` (216); `28` (1); `29` (3); `32` (35); `33` (1); `36` (1); `40` (8); `47` (5); `48` (8); `52` (4); `58` (1); `106` (1); `111` (1); `112` (1); range -16 to 112 parts, integer step 1. Flare values are 1 to 26. |
| 0x06 | `trianglePairCount` | `int8_t` | Lens-flare draw count in pairs of triangles; ignored by the ordinary frame draw. | `-125` (1); `-16` (1); `1` (9,649); `2` (834); `3` (5); `4` (3); `5` (1); `6` (3); `7` (32); `8` (38); `9` (5); `10` (2); `11` (1); `12` (400); `13` (11); `14` (11); `15` (15); `16` (566); `17` (149); `18` (194); `19` (153); `20` (3); `22` (5); `24` (13); `27` (210); `28` (7); `32` (41); `36` (1); `38` (6); `39` (1); `40` (9); `42` (3); `47` (7); `48` (15); `52` (4); `57` (6); `58` (1); `94` (5); `112` (1); range -125 to 112 pairs, integer step 1. Flare values are 1 to 27. |
| 0x07 | `disableTextureScale` | `uint8_t` | Nonzero keeps frame UV scale at 1 even when textureScaleMode enables scaling. | `0` = allow scaling (10,857); `1` = disable scaling (1,555). The client treats every nonzero value as disabled; flare headers are 0. |
| 0x08 | `textureKey` | `char[16]` | Fixed texture lookup key; all 16 bytes are significant. | ASCII, 16 bytes, space-filled names; no NUL terminator in the files. 4,444 distinct keys; byte range 32 to 122. |

In every header addressed by a file ID, `uint8_t(partCount) == (frameCount & 255)`. The frame count 240 therefore carries partCount -16.
For every flare, `trianglePairCount` equals the sum of all part group counts.
The loader resolves the texture key, then replaces its 16-byte storage with texture and buffer state used while the game runs.
The reference-only branch saves the original key separately and skips frame conversion; the flare renderer later reads the part records directly.

### FrameHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `storedHead` | `uint16_t` | Skipped by ordinary frame loading. Ribbon drawing still reads the first six source vertices of an empty frame, which can include the next frame header. | `1` (30,001) |
| 0x02 | `groupCount` | `uint8_t` | Number of six-vertex groups in this frame. | `0` (2); `1` (28,647); `2` (1,180); `3` (7); `4` (7); `5` (141); `6` (1); `7` (1); `10` (2); `12` (1); `15` (10); `24` (2); range 0 to 24 groups, integer step 1. |
| 0x03 | `storedTail` | `uint8_t` | Skipped by ordinary frame loading. Ribbon drawing still reads the first six source vertices of an empty frame, which can include the next frame header. | `0` (29,220); `2` (6); `119` (775) |

### FlarePartHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `storedHead` | `uint16_t` | Stored in the file; the client never reads this flare-header word. It is always 1. | `1` (14,180) |
| 0x02 | `groupCount` | `int8_t` | Number of six-vertex groups in this part. | `1` (13,512); `2` (668); range 1 to 2 groups, integer step 1. |
| 0x03 | `storedTail` | `uint8_t` | Stored in the file; the client never reads this flare-header byte. It is always 0. | `0` (14,180) |
| 0x04 | `screenOffsetScale` | `float` | Fraction of the light-to-mirrored-light screen displacement used for this part. | -0.109375 to 1; 80 distinct values; dimensionless. 0 places the part at the light, 1 at its mirror across screen center; negative values move away from the mirror. |
| 0x08 | `storedBytes` | `uint8_t[12]` | Stored in the file; the client never reads these twelve flare-header bytes. They contain 32 different byte patterns. | 32 distinct 12-byte sequences; byte range 0 to 255. Exact sequences and record counts follow. |

| Stored bytes, hexadecimal | Records |
|---|---|
| `000000000000000000000000` | 14,075 |
| `000000000000000000ffffff` | 15 |
| `000000000000000005000000` | 1 |
| `000000000000000025000000` | 1 |
| `000000000000000072ffffff` | 15 |
| `000000000000000085000000` | 1 |
| `00000000000000009affffff` | 15 |
| `0000000000000000afffffff` | 15 |
| `00000000000004c242ffffff` | 1 |
| `000000000000094380ffffff` | 1 |
| `00000000000013c300010000` | 1 |
| `0000000000002cc277ffffff` | 1 |
| `0000000000003e4300000000` | 2 |
| `000000000000604100000000` | 1 |
| `00000000000060c189ffffff` | 1 |
| `0000000000006843f2ffffff` | 1 |
| `0000000000006dc300000000` | 1 |
| `000000000000774334ffffff` | 1 |
| `000000000000804300010000` | 1 |
| `000000000000804355ffffff` | 1 |
| `00000000000080438effffff` | 2 |
| `0000000000008043abffffff` | 1 |
| `000000000000a0c029000000` | 1 |
| `000000000000c842beffffff` | 2 |
| `000000000000d84100000000` | 1 |
| `000000000000e4425f000000` | 2 |
| `000009430000000000000000` | 1 |
| `00003b430000000000000000` | 1 |
| `00006442000018c2daffffff` | 1 |
| `000078c2000004c272ffffff` | 1 |
| `000098c10000000000ffffff` | 15 |
| `0000a0c000008043a1ffffff` | 1 |

The flare renderer multiplies vertex X by viewport width / 16 and Y by viewport height / 16, then adds the part position.
It ignores source Z, writes screen Z = 0, and scales the color alpha by caller brightness / 256, capped at 255.
Flare UVs pass through unchanged; the frame-loader texture-scale flags do not affect them.

### EffectVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `x` | `float` | Horizontal position. | Frame: -15.3125 to 11.9375; flare: -24 to 24. Frame positions use model units; flare X/Y use sixteenths of viewport dimensions. |
| 0x04 | `y` | `float` | Vertical position. | Frame: -15.9375 to 8.5625; flare: -18 to 18. Frame positions use model units; flare X/Y use sixteenths of viewport dimensions. |
| 0x08 | `z` | `float` | Depth position; the flare renderer ignores it. | Frame: 0 to 0; flare: 0 to 0. Frame positions use model units; flare X/Y use sixteenths of viewport dimensions. |
| 0x0C | `color` | `uint32_t` | Diffuse color, packed 0xAARRGGBB; little-endian bytes B, G, R, A. Each byte is an intensity from 0 (off) to 255 (full); alpha 0 is transparent. | Frame: 26 values; flare: 30 values. Full values and counts follow. |
| 0x10 | `u` | `float` | Texture coordinate; frame loader divides by texture width only when scaling is enabled. | Frame finite range 0 to 255; flare 0 to 1. Normalized coordinates are dimensionless; enabled frame scaling accepts texture-pixel coordinates. Nonfinite counts are above. |
| 0x14 | `v` | `float` | Texture coordinate; frame loader divides by texture height only when scaling is enabled. | Frame finite range 0 to 191; flare 0 to 1. Normalized coordinates are dimensionless; enabled frame scaling accepts texture-pixel coordinates. Nonfinite counts are above. |

| Color | Meaning (red, green, blue; alpha) | Frame vertices | Flare vertices |
|---|---|---|---|
| `0x08808080` | 128, 128, 128; alpha 8 | 12 | 0 |
| `0x0A646480` | 100, 100, 128; alpha 10 | 0 | 1,260 |
| `0x0A808080` | 128, 128, 128; alpha 10 | 0 | 11,340 |
| `0x10101010` | 16, 16, 16; alpha 16 | 36 | 0 |
| `0x10808080` | 128, 128, 128; alpha 16 | 12 | 0 |
| `0x14808064` | 128, 128, 100; alpha 20 | 0 | 1,260 |
| `0x14808080` | 128, 128, 128; alpha 20 | 0 | 8,250 |
| `0x1E808064` | 128, 128, 100; alpha 30 | 0 | 1,254 |
| `0x1E808080` | 128, 128, 128; alpha 30 | 36 | 5,190 |
| `0x20202020` | 32, 32, 32; alpha 32 | 36 | 0 |
| `0x20808080` | 128, 128, 128; alpha 32 | 18 | 0 |
| `0x26262626` | 38, 38, 38; alpha 38 | 36 | 0 |
| `0x28646480` | 100, 100, 128; alpha 40 | 0 | 6 |
| `0x28808080` | 128, 128, 128; alpha 40 | 594 | 1,134 |
| `0x30808080` | 128, 128, 128; alpha 48 | 480 | 2,172 |
| `0x32808080` | 128, 128, 128; alpha 50 | 822 | 7,956 |
| `0x34343434` | 52, 52, 52; alpha 52 | 36 | 0 |
| `0x3C008050` | 0, 128, 80; alpha 60 | 0 | 6 |
| `0x3C404080` | 64, 64, 128; alpha 60 | 0 | 1,110 |
| `0x3C464680` | 70, 70, 128; alpha 60 | 36 | 0 |
| `0x3C804646` | 128, 70, 70; alpha 60 | 0 | 36 |
| `0x3C808080` | 128, 128, 128; alpha 60 | 252 | 1,650 |
| `0x40404040` | 64, 64, 64; alpha 64 | 72 | 0 |
| `0x40808064` | 128, 128, 100; alpha 64 | 0 | 1,086 |
| `0x40808080` | 128, 128, 128; alpha 64 | 6,420 | 3,390 |
| `0x46464646` | 70, 70, 70; alpha 70 | 36 | 0 |
| `0x46808064` | 128, 128, 100; alpha 70 | 0 | 690 |
| `0x46808080` | 128, 128, 128; alpha 70 | 108 | 2,664 |
| `0x48808080` | 128, 128, 128; alpha 72 | 0 | 2,172 |
| `0x4E4E4E4E` | 78, 78, 78; alpha 78 | 36 | 0 |
| `0x50808080` | 128, 128, 128; alpha 80 | 516 | 5,100 |
| `0x58808080` | 128, 128, 128; alpha 88 | 0 | 690 |
| `0x5A806464` | 128, 100, 100; alpha 90 | 0 | 6 |
| `0x5C5C5C5C` | 92, 92, 92; alpha 92 | 36 | 0 |
| `0x60806464` | 128, 100, 100; alpha 96 | 0 | 1,086 |
| `0x60808080` | 128, 128, 128; alpha 96 | 18 | 2,172 |
| `0x64806464` | 128, 100, 100; alpha 100 | 0 | 2,010 |
| `0x64808080` | 128, 128, 128; alpha 100 | 72 | 4,410 |
| `0x70808080` | 128, 128, 128; alpha 112 | 6 | 0 |
| `0x76767676` | 118, 118, 118; alpha 118 | 36 | 0 |
| `0x80505080` | 80, 80, 128; alpha 128 | 0 | 918 |
| `0x80648064` | 100, 128, 100; alpha 128 | 0 | 1,098 |
| `0x80800000` | 128, 0, 0; alpha 128 | 1,488 | 0 |
| `0x80806480` | 128, 100, 128; alpha 128 | 0 | 6 |
| `0x80808080` | 128, 128, 128; alpha 128 | 180,774 | 18,966 |

`x` in flare vertices: `-24` (15); `-8` (3,012); `-6.875` (3); `-6` (1,017); `-4` (5,826); `-3.75` (459); `-3` (1,335); `-2.8125` (3); `-2` (1,413); `-1.9375` (45); `-1.875` (3); `-1` (9,087); `-0.9375` (12); `0` (44,622); `0.625` (3); `0.999999` (660); `1` (8,427); `1.0625` (12); `2` (1,413); `2.0625` (45); `2.125` (3); `3` (1,335); `3.1875` (3); `3.75` (459); `4` (5,826); `4.625` (3); `6` (1,017); `7.125` (3); `8` (3,012); `24` (15).
`y` in flare vertices: `-18` (3); `-12` (3); `-8` (3,012); `-7` (3); `-6` (1,029); `-4` (5,802); `-3.875` (45); `-3.75` (459); `-3` (348); `-2` (1,449); `-1` (8,109); `-0.0625022` (309); `-0.0624978` (156); `-2.20704e-06` (348); `-1.65528e-06` (3); `-1.10352e-06` (660); `0` (46,620); `1.10352e-06` (330); `1.65528e-06` (6); `2.20704e-06` (16); `2.20705e-06` (170); `1` (8,109); `2` (1,449); `3` (348); `3.75` (459); `3.9375` (465); `4` (5,286); `4.125` (45); `6` (1,029); `7` (3); `8` (3,012); `18` (3).
`z` in flare vertices: `0` (89,088).
`u` in flare vertices: `0` (13,491); `0.03125` (459); `0.0625` (3); `0.25` (5,727); `0.5` (27,927); `0.75` (24,225); `0.9375` (3); `0.96875` (459); `1` (16,794).
`v` in flare vertices: `0` (6,267); `0.015625` (459); `0.03125` (3); `0.25` (21,033); `0.375` (23,991); `0.46875` (3); `0.484375` (459); `0.5` (19,938); `0.625` (5,928); `0.75` (6,174); `1` (4,833).
`z` in frame vertices: `0` (192,024).
`v` in frame vertices: `0` (46,389); `0.0078125` (36); `0.015625` (3,183); `0.03125` (2,865); `0.046875` (12); `0.0625` (210); `0.117188` (72); `0.121094` (12); `0.125` (276); `0.179688` (144); `0.183594` (69); `0.1875` (15); `0.234375` (72); `0.242188` (3,507); `0.246094` (555); `0.25` (14,859); `0.257812` (36); `0.296875` (150); `0.3125` (90); `0.328125` (144); `0.367188` (63); `0.371094` (12); `0.375` (222); `0.46875` (36); `0.484375` (204); `0.492188` (4,383); `0.496094` (642); `0.5` (20,163); `0.507812` (42); `0.515625` (9); `0.617188` (168); `0.621094` (84); `0.625` (444); `0.640625` (54); `0.65625` (384); `0.71875` (72); `0.734375` (72); `0.742188` (3,774); `0.746094` (786); `0.75` (15,924); `0.757812` (36); `0.867188` (195); `0.871094` (27); `0.875` (288); `0.90625` (3); `0.9375` (9); `0.953125` (243); `0.96875` (1,737); `0.984375` (2,451); `0.992188` (5,220); `0.996094` (741); `1` (38,631); `1.00781` (6); `1.01562` (231); `1.03125` (135); `1.96875` (3); `63` (4,320); `64` (4,320); `127` (4,320); `128` (4,320); `191` (4,320); `+Infinity` (189); `NaN` (45).
Ordinary frame drawing uses the selected frame as a triangle list and wraps the animation index to zero at frameCount.
The ribbon animation path builds a triangle strip: linked triangles share vertices to form a ribbon.
For each source frame it reads the first group, taking source vertices 0, 0, 1, 2, 5, 5 for color and UV.
It caches source positions 0, 1, 2, 5 and transforms these corners at successive animation-track sample points.
Screen bounds use all six source positions in every group of the current frame.

The client passes NaN and infinite texture coordinates to the graphics device without changing them.

### Alignment tail

Tail lengths are 0 (1,213 chunks), 4 (9,930), 8 (1,222), or 12 bytes (47).
All flare tails are zero. Fifteen frame tails contain nonzero bytes; all other tails are zero.

Going by the values, the alignment bytes retain unrelated data. Across all paths, nineteen chunks have nonzero tails, including Japanese text and words resembling memory links. Frame and flare counts end the rendered records before these tails.

Unassigned DAT paths contain another 165 chunks in 46 files. In 67 headers from six files, partCount and trianglePairCount are 0 while frameCount is 1. These use the ordinary frame layout.

Releasing the animation frees its generated vertex buffer and the saved texture key or frame table.

## Reading it

1. Walk the shared resource headers and select type 0x21.
2. Read AnimationHeader and select the frame or flare layout from referenceOnly.
3. Read each selected header, then six 24-byte vertices per group, until the selected count is exhausted.
4. Preserve stored fields and alignment bytes. Update counts and shared chunk length when changing record sizes.
This complete sample prints every frame or flare part and reads every vertex from one DAT:

```python
import struct
import sys

def read_dat(path, output=print):
    data = open(path, 'rb').read()
    p = 0
    chunks = vertices = 0
    while p < len(data):
        if p + 16 > len(data):
            raise ValueError('short resource header')
        word = struct.unpack_from('<I', data, p + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        if size < 16 or p + size > len(data):
            raise ValueError('invalid chunk length')
        if word & 127 == 0x21:
            b = data[p + 16:p + size]
            scale, frames, reference, parts, pairs, disable, key = struct.unpack_from('<hhBbbB16s', b)
            output(('animation', p, key, frames, reference, parts, pairs, scale, disable))
            q = 24
            count = parts if reference else frames
            group_sum = 0
            for i in range(max(0, count)):
                groups = struct.unpack_from('<b' if reference else '<B', b, q + 2)[0]
                width = 20 if reference else 4
                output(('flare' if reference else 'frame', i, b[q:q+width]))
                q += width
                if q + 144 * max(0, groups) > len(b):
                    raise ValueError('short vertex stream')
                for vertex in struct.iter_unpack('<fffIff', b[q:q+144*max(0, groups)]):
                    output(vertex)
                    vertices += 1
                q += 144 * max(0, groups)
                group_sum += max(0, groups)
            assert len(b) - q in (0, 4, 8, 12)
            if reference:
                assert pairs == group_sum
            output(('alignment', b[q:]))
            chunks += 1
        p += size
    return chunks, vertices

if __name__ == '__main__':
    read_dat(sys.argv[1])
```


## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 |
| 100–109 (10 files) | `ROM/0/28.DAT` to `ROM3/0/8.DAT` | 6384496 to 14650688 |
| 111–115 (5 files) | `ROM3/0/10.DAT` to `ROM/240/106.DAT` | 3643104 to 11400768 |
| 124–126 (3 files) | `ROM3/0/23.DAT` to `ROM3/0/25.DAT` | 6785072 to 13564048 |
| 129–133 (5 files) | `ROM3/0/28.DAT` to `ROM3/0/32.DAT` | 7358208 to 13765248 |
| 136 | `ROM3/0/35.DAT` | 5577936 |
| 139–152 (14 files) | `ROM3/5/2.DAT` to `ROM4/7/55.DAT` | 1299696 to 13158704 |
| 156 | `ROM4/0/9.DAT` | 8530512 |
| 158–161 (4 files) | `ROM4/0/11.DAT` to `ROM4/0/14.DAT` | 6995904 to 14925280 |
| 165–171 (7 files) | `ROM4/0/18.DAT` to `ROM4/0/24.DAT` | 5138400 to 14185440 |
| 173–185 (13 files) | `ROM4/0/26.DAT` to `ROM5/0/5.DAT` | 5946592 to 14566368 |
| 187–230 (44 files) | `ROM5/0/7.DAT` to `ROM2/12/107.DAT` | 4170784 to 15495456 |
| 232 | `ROM/240/108.DAT` | 10203216 |
| 234–258 (25 files) | `ROM2/12/108.DAT` to `ROM/1/9.DAT` | 3414224 to 11686992 |
| 261–262 (2 files) | `ROM/0/60.DAT` to `ROM/0/73.DAT` | 7115360 to 9151392 |
| 264–269 (6 files) | `ROM5/0/26.DAT` to `ROM/0/65.DAT` | 5004992 to 10296880 |
| 271–273 (3 files) | `ROM5/0/27.DAT` to `ROM2/0/13.DAT` | 7312080 to 9378800 |
| 275–288 (14 files) | `ROM5/0/28.DAT` to `ROM2/12/119.DAT` | 3218416 to 12176000 |
| 290–311 (22 files) | `ROM/1/14.DAT` to `ROM2/0/23.DAT` | 1299696 to 11156016 |
| 315–318 (4 files) | `ROM/254/7.DAT` to `ROM/258/110.DAT` | 10095184 to 13200400 |
| 320–355 (36 files) | `ROM/1/24.DAT` to `ROM/258/113.DAT` | 4115408 to 11996304 |
| 358 | `ROM/1/22.DAT` | 1051696 |
| 361–369 (9 files) | `ROM/1/50.DAT` to `ROM/1/58.DAT` | 730304 to 1402336 |
| 372–373 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 390 | `ROM/1/46.DAT` | 793072 |
| 410 | `ROM/1/92.DAT` | 446224 |
| 412–414 (3 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 424–425 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 434–435 (2 files) | `ROM/0/40.DAT` to `ROM/1/111.DAT` | 1299696 to 1511968 |
| 438 | `ROM/1/114.DAT` | 1356064 |
| 445–448 (4 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 459–463 (5 files) | `ROM/2/3.DAT` to `ROM/0/40.DAT` | 545696 to 1514832 |
| 466 | `ROM/2/8.DAT` | 1362784 |
| 470 | `ROM/0/40.DAT` | 1299696 |
| 477–478 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 481 | `ROM/2/20.DAT` | 879840 |
| 500 | `ROM/0/40.DAT` | 1299696 |
| 514–515 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 526–530 (5 files) | `ROM/2/62.DAT` to `ROM/0/40.DAT` | 701872 to 1299696 |
| 539 | `ROM/2/73.DAT` | 1250768 |
| 542 | `ROM/0/40.DAT` | 1299696 |
| 549–553 (5 files) | `ROM/2/82.DAT` to `ROM/0/40.DAT` | 1299696 to 1486400 |
| 555 | `ROM/2/87.DAT` | 815040 |
| 561 | `ROM/2/93.DAT` | 1272496 |
| 565–567 (3 files) | `ROM/2/97.DAT` to `ROM/0/40.DAT` | 1261760 to 1338096 |
| 578–579 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 586 | `ROM/0/40.DAT` | 1299696 |
| 594 | `ROM/0/40.DAT` | 1299696 |
| 599 | `ROM/0/40.DAT` | 1299696 |
| 604–611 (8 files) | `ROM/0/40.DAT` to `ROM2/0/34.DAT` | 629184 to 1299696 |
| 613 | `ROM/0/40.DAT` | 1299696 |
| 616–617 (2 files) | `ROM2/15/122.DAT` to `ROM2/15/123.DAT` | 5357184 to 5832000 |
| 643 | `ROM3/0/50.DAT` | 5953232 |
| 646 | `ROM3/3/83.DAT` | 10780304 |
| 684 | `ROM9/5/48.DAT` | 6255408 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 700 | `ROM/0/40.DAT` | 1299696 |
| 1308–1316 (9 files) | `ROM/97/58.DAT` to `ROM/97/66.DAT` | 76720 to 513472 |
| 1351 | `ROM/3/25.DAT` | 77120 |
| 1353 | `ROM/3/27.DAT` | 94576 |
| 1355 | `ROM/3/29.DAT` | 95936 |
| 1357 | `ROM/142/100.DAT` | 134928 |
| 1516 | `ROM/4/62.DAT` | 462704 |
| 1521 | `ROM/4/67.DAT` | 472256 |
| 1622–1625 (4 files) | `ROM/136/9.DAT` to `ROM/154/107.DAT` | 262224 to 278736 |
| 1627 | `ROM/142/93.DAT` | 59792 |
| 1689–1690 (2 files) | `ROM/5/47.DAT` to `ROM/97/12.DAT` | 771200 to 800016 |
| 1724–1727 (4 files) | `ROM/5/64.DAT` to `ROM/249/52.DAT` | 222128 to 232576 |
| 1736–1743 (8 files) | `ROM/5/71.DAT` to `ROM/5/78.DAT` | 76816 to 219568 |
| 1784–1811 (28 files) | `ROM/5/117.DAT` to `ROM/6/16.DAT` | 419216 to 494832 |
| 1817 | `ROM/288/85.DAT` | 1300432 |
| 1975 | `ROM/7/22.DAT` | 447680 |
| 2021 | `ROM/146/71.DAT` | 67040 |
| 2064–2065 (2 files) | `ROM/128/82.DAT` to `ROM/128/83.DAT` | 299648 to 400992 |
| 2067 | `ROM/128/85.DAT` | 280480 |
| 2069 | `ROM/128/87.DAT` | 287312 |
| 2091 | `ROM/97/86.DAT` | 514432 |
| 2260–2262 (3 files) | `ROM/8/113.DAT` to `ROM/92/102.DAT` | 86496 to 86528 |
| 2265–2269 (5 files) | `ROM/174/64.DAT` to `ROM/241/93.DAT` | 89120 to 89152 |
| 2278 | `ROM/142/99.DAT` | 166288 |
| 2294 | `ROM/155/103.DAT` | 436848 |
| 2479–2481 (3 files) | `ROM/150/14.DAT` to `ROM/150/16.DAT` | 514768 to 956912 |
| 2540–2541 (2 files) | `ROM/148/93.DAT` to `ROM/148/94.DAT` | 252384 to 307840 |
| 2543 | `ROM/148/96.DAT` | 331104 |
| 2547–2548 (2 files) | `ROM/148/99.DAT` to `ROM/148/100.DAT` | 107744 to 302656 |
| 2587 | `ROM/156/51.DAT` | 198304 |
| 2593–2594 (2 files) | `ROM/156/52.DAT` to `ROM/156/53.DAT` | 198304 to 198304 |
| 2639 | `ROM/157/56.DAT` | 112368 |
| 2683 | `ROM/190/125.DAT` | 496752 |
| 2687–2692 (6 files) | `ROM/170/57.DAT` to `ROM/170/62.DAT` | 204224 to 273584 |
| 2803 | `ROM/10/11.DAT` | 56656 |
| 2814–2815 (2 files) | `ROM/10/22.DAT` to `ROM/10/23.DAT` | 37744 to 46304 |
| 2817 | `ROM/10/25.DAT` | 37504 |
| 2848–2852 (5 files) | `ROM/10/56.DAT` to `ROM/10/60.DAT` | 61440 to 77696 |
| 2854–2855 (2 files) | `ROM/10/62.DAT` to `ROM/10/63.DAT` | 73872 to 105312 |
| 2878 | `ROM/10/86.DAT` | 46992 |
| 2885 | `ROM/10/93.DAT` | 64576 |
| 2892 | `ROM/10/100.DAT` | 63824 |
| 2899 | `ROM/10/107.DAT` | 73824 |
| 2901 | `ROM/10/109.DAT` | 55952 |
| 2903 | `ROM/10/111.DAT` | 55616 |
| 2910–2911 (2 files) | `ROM/10/118.DAT` to `ROM/10/119.DAT` | 32032 to 101776 |
| 2916–2917 (2 files) | `ROM/255/21.DAT` to `ROM/255/22.DAT` | 101616 to 183904 |
| 2919 | `ROM/255/24.DAT` | 79328 |
| 2921–2922 (2 files) | `ROM/266/64.DAT` to `ROM/11/2.DAT` | 37136 to 109616 |
| 2932–2936 (5 files) | `ROM/11/10.DAT` to `ROM/11/14.DAT` | 65296 to 81680 |
| 2942–2952 (11 files) | `ROM/221/8.DAT` to `ROM/11/25.DAT` | 49280 to 186400 |
| 2974–2978 (5 files) | `ROM/11/47.DAT` to `ROM/11/51.DAT` | 50112 to 186128 |
| 2999–3000 (2 files) | `ROM/11/72.DAT` to `ROM/11/73.DAT` | 32096 to 47168 |
| 3002–3004 (3 files) | `ROM/11/75.DAT` to `ROM/11/77.DAT` | 56864 to 156144 |
| 3006 | `ROM/11/79.DAT` | 111648 |
| 3008 | `ROM/11/81.DAT` | 82528 |
| 3010 | `ROM/11/83.DAT` | 46400 |
| 3012 | `ROM/11/85.DAT` | 43440 |
| 3018–3021 (4 files) | `ROM/11/91.DAT` to `ROM/11/94.DAT` | 38720 to 200208 |
| 3025–3026 (2 files) | `ROM/11/98.DAT` to `ROM/11/99.DAT` | 52240 to 77984 |
| 3030–3035 (6 files) | `ROM/11/103.DAT` to `ROM/11/108.DAT` | 34688 to 65600 |
| 3039–3041 (3 files) | `ROM/11/112.DAT` to `ROM/266/65.DAT` | 47648 to 121744 |
| 3044 | `ROM/11/117.DAT` | 33584 |
| 3046 | `ROM/11/119.DAT` | 56032 |
| 3049–3052 (4 files) | `ROM/11/122.DAT` to `ROM/11/125.DAT` | 51680 to 113536 |
| 3056–3057 (2 files) | `ROM/12/1.DAT` to `ROM/12/2.DAT` | 53088 to 63088 |
| 3076–3077 (2 files) | `ROM/97/92.DAT` to `ROM/97/93.DAT` | 53152 to 54400 |
| 3080 | `ROM/119/85.DAT` | 215424 |
| 3085–3087 (3 files) | `ROM/199/40.DAT` to `ROM/263/47.DAT` | 55968 to 85072 |
| 3094–3095 (2 files) | `ROM/197/102.DAT` to `ROM/263/48.DAT` | 61680 to 78992 |
| 3102–3107 (6 files) | `ROM/197/103.DAT` to `ROM/197/108.DAT` | 60624 to 120512 |
| 3124–3125 (2 files) | `ROM/12/14.DAT` to `ROM/12/15.DAT` | 76608 to 105696 |
| 3135–3137 (3 files) | `ROM/12/25.DAT` to `ROM/12/27.DAT` | 65904 to 143920 |
| 3150–3152 (3 files) | `ROM/12/37.DAT` to `ROM/12/39.DAT` | 30880 to 33296 |
| 3157 | `ROM/246/126.DAT` | 40048 |
| 3161–3165 (5 files) | `ROM/263/49.DAT` to `ROM/268/44.DAT` | 59744 to 456672 |
| 3176–3177 (2 files) | `ROM/12/51.DAT` to `ROM/12/52.DAT` | 88816 to 89360 |
| 3208–3210 (3 files) | `ROM/12/83.DAT` to `ROM/12/85.DAT` | 105408 to 105472 |
| 3212 | `ROM/12/87.DAT` | 72832 |
| 3218 | `ROM/12/93.DAT` | 100048 |
| 3221–3222 (2 files) | `ROM/12/96.DAT` to `ROM/12/97.DAT` | 47440 to 96544 |
| 3226 | `ROM/12/101.DAT` | 100560 |
| 3229–3230 (2 files) | `ROM/12/104.DAT` to `ROM/12/105.DAT` | 47920 to 97072 |
| 3257 | `ROM/13/4.DAT` | 93344 |
| 3265 | `ROM/255/28.DAT` | 34928 |
| 3270 | `ROM/13/12.DAT` | 45504 |
| 3272 | `ROM/13/14.DAT` | 78656 |
| 3282 | `ROM/196/88.DAT` | 123664 |
| 3304 | `ROM/13/29.DAT` | 30960 |
| 3308–3310 (3 files) | `ROM/13/33.DAT` to `ROM/13/35.DAT` | 18704 to 119760 |
| 3401 | `ROM/97/98.DAT` | 269424 |
| 3404–3405 (2 files) | `ROM/97/101.DAT` to `ROM/97/102.DAT` | 143296 to 163904 |
| 3420–3421 (2 files) | `ROM/363/23.DAT` to `ROM/238/48.DAT` | 181440 to 338768 |
| 3423 | `ROM/238/50.DAT` | 207056 |
| 3425 | `ROM/313/73.DAT` | 141040 |
| 3427–3428 (2 files) | `ROM/317/122.DAT` to `ROM/317/123.DAT` | 15904 to 114816 |
| 3430–3431 (2 files) | `ROM/161/43.DAT` to `ROM/161/44.DAT` | 46160 to 52512 |
| 3433 | `ROM/161/46.DAT` | 47728 |
| 3435–3437 (3 files) | `ROM/161/48.DAT` to `ROM/161/50.DAT` | 46624 to 83184 |
| 3441–3444 (4 files) | `ROM/161/54.DAT` to `ROM/161/57.DAT` | 49856 to 71680 |
| 3450 | `ROM/161/63.DAT` | 38192 |
| 3453 | `ROM/161/66.DAT` | 66144 |
| 3458–3463 (6 files) | `ROM/161/71.DAT` to `ROM/161/76.DAT` | 45984 to 111456 |
| 3469–3472 (4 files) | `ROM/161/82.DAT` to `ROM/161/85.DAT` | 17136 to 81472 |
| 3478 | `ROM/161/92.DAT` | 54608 |
| 3481 | `ROM/161/95.DAT` | 45760 |
| 3486 | `ROM/161/100.DAT` | 61408 |
| 3489 | `ROM/161/103.DAT` | 54192 |
| 3494 | `ROM/161/108.DAT` | 53920 |
| 3510 | `ROM/161/124.DAT` | 46688 |
| 3514–3515 (2 files) | `ROM/162/0.DAT` to `ROM/162/1.DAT` | 53872 to 87872 |
| 3522 | `ROM/162/8.DAT` | 83696 |
| 3528–3529 (2 files) | `ROM/162/14.DAT` to `ROM/162/15.DAT` | 43984 to 63520 |
| 3540 | `ROM/162/26.DAT` | 87552 |
| 3543–3544 (2 files) | `ROM/162/29.DAT` to `ROM/162/86.DAT` | 51200 to 80832 |
| 3546 | `ROM/162/88.DAT` | 109152 |
| 3548 | `ROM/162/90.DAT` | 60416 |
| 3554–3555 (2 files) | `ROM/162/96.DAT` to `ROM/162/97.DAT` | 52688 to 67504 |
| 3564 | `ROM/173/94.DAT` | 99648 |
| 3567–3588 (22 files) | `ROM/190/126.DAT` to `ROM/196/32.DAT` | 47696 to 166096 |
| 3590–3593 (4 files) | `ROM/224/20.DAT` to `ROM/247/1.DAT` | 45712 to 290608 |
| 3595 | `ROM/247/3.DAT` | 58912 |
| 3602 | `ROM/255/31.DAT` | 46928 |
| 3619–3624 (6 files) | `ROM/255/40.DAT` to `ROM/263/6.DAT` | 81552 to 180096 |
| 3627 | `ROM/262/22.DAT` | 129776 |
| 3632 | `ROM/262/1.DAT` | 80176 |
| 3636 | `ROM/263/45.DAT` | 102288 |
| 3640–3641 (2 files) | `ROM/265/106.DAT` to `ROM/266/69.DAT` | 76912 to 176016 |
| 3643–3644 (2 files) | `ROM/266/88.DAT` to `ROM/266/73.DAT` | 98848 to 117360 |
| 3649–3651 (3 files) | `ROM/269/58.DAT` to `ROM/269/92.DAT` | 29360 to 85648 |
| 3654 | `ROM/269/63.DAT` | 85664 |
| 3657 | `ROM/269/66.DAT` | 193648 |
| 3659–3704 (46 files) | `ROM/269/68.DAT` to `ROM/306/49.DAT` | 27168 to 371424 |
| 3707–3712 (6 files) | `ROM/308/116.DAT` to `ROM/308/121.DAT` | 57024 to 216368 |
| 3714–3717 (4 files) | `ROM/308/123.DAT` to `ROM/308/126.DAT` | 56848 to 232320 |
| 3723–3725 (3 files) | `ROM/312/119.DAT` to `ROM/312/121.DAT` | 107824 to 205328 |
| 3730 | `ROM/317/76.DAT` | 200304 |
| 3742 | `ROM/321/67.DAT` | 175344 |
| 3744–3746 (3 files) | `ROM/321/69.DAT` to `ROM/321/71.DAT` | 55968 to 126560 |
| 3748–3778 (31 files) | `ROM/324/85.DAT` to `ROM/326/105.DAT` | 44672 to 446896 |
| 3780–3781 (2 files) | `ROM/326/107.DAT` to `ROM/326/108.DAT` | 139456 to 200112 |
| 3783–3784 (2 files) | `ROM/332/39.DAT` to `ROM/332/40.DAT` | 68464 to 70944 |
| 3788–3796 (9 files) | `ROM/338/52.DAT` to `ROM/335/18.DAT` | 67120 to 146688 |
| 3798–3804 (7 files) | `ROM/335/20.DAT` to `ROM/338/77.DAT` | 46048 to 207104 |
| 3807–3810 (4 files) | `ROM/335/33.DAT` to `ROM/338/44.DAT` | 60544 to 181088 |
| 3813–3814 (2 files) | `ROM/348/42.DAT` to `ROM/348/43.DAT` | 198560 to 249456 |
| 3816–3819 (4 files) | `ROM/371/15.DAT` to `ROM/373/58.DAT` | 18704 to 77792 |
| 3902–3903 (2 files) | `ROM/13/40.DAT` to `ROM/13/41.DAT` | 112064 to 114768 |
| 3905–3906 (2 files) | `ROM/13/43.DAT` to `ROM/13/44.DAT` | 17248 to 169408 |
| 3908–3910 (3 files) | `ROM/13/46.DAT` to `ROM/13/48.DAT` | 17280 to 195936 |
| 3912 | `ROM/13/50.DAT` | 156352 |
| 3914–3915 (2 files) | `ROM/13/52.DAT` to `ROM/13/53.DAT` | 88720 to 96688 |
| 3919–3923 (5 files) | `ROM/97/116.DAT` to `ROM/97/120.DAT` | 143280 to 215904 |
| 3929–3930 (2 files) | `ROM/13/62.DAT` to `ROM/13/63.DAT` | 47232 to 110576 |
| 3938 | `ROM/13/70.DAT` | 49952 |
| 3953–3956 (4 files) | `ROM/13/79.DAT` to `ROM/13/82.DAT` | 46736 to 109488 |
| 3958–3961 (4 files) | `ROM/13/83.DAT` to `ROM/13/86.DAT` | 37904 to 191216 |
| 3963–3964 (2 files) | `ROM/13/87.DAT` to `ROM/13/88.DAT` | 100448 to 108336 |
| 3972–3973 (2 files) | `ROM/13/92.DAT` to `ROM/13/93.DAT` | 105424 to 107872 |
| 3976 | `ROM/13/95.DAT` | 148160 |
| 3979 | `ROM/13/97.DAT` | 63936 |
| 3983 | `ROM/13/101.DAT` | 54320 |
| 3989 | `ROM/13/107.DAT` | 63728 |
| 3995–3997 (3 files) | `ROM/13/112.DAT` to `ROM/13/114.DAT` | 61600 to 85376 |
| 4004–4006 (3 files) | `ROM/13/121.DAT` to `ROM/13/123.DAT` | 70960 to 82544 |
| 4015–4017 (3 files) | `ROM/14/4.DAT` to `ROM/14/6.DAT` | 80320 to 105920 |
| 4020 | `ROM/14/9.DAT` | 81248 |
| 4022–4024 (3 files) | `ROM/14/11.DAT` to `ROM/14/13.DAT` | 95008 to 107744 |
| 4036–4038 (3 files) | `ROM/14/15.DAT` to `ROM/14/17.DAT` | 53952 to 79232 |
| 4051 | `ROM/14/25.DAT` | 47152 |
| 4053 | `ROM/14/27.DAT` | 58672 |
| 4059 | `ROM/14/31.DAT` | 93968 |
| 4061 | `ROM/14/33.DAT` | 68080 |
| 4064 | `ROM/14/35.DAT` | 70032 |
| 4067 | `ROM/14/37.DAT` | 85968 |
| 4069–4072 (4 files) | `ROM/14/39.DAT` to `ROM/14/42.DAT` | 46064 to 87360 |
| 4074–4075 (2 files) | `ROM/14/44.DAT` to `ROM/14/45.DAT` | 50096 to 150320 |
| 4077 | `ROM/14/47.DAT` | 108768 |
| 4087 | `ROM/14/51.DAT` | 85456 |
| 4093–4097 (5 files) | `ROM/14/56.DAT` to `ROM/14/60.DAT` | 67056 to 141536 |
| 4100–4104 (5 files) | `ROM/14/63.DAT` to `ROM/14/66.DAT` | 66288 to 126368 |
| 4107 | `ROM/14/69.DAT` | 168688 |
| 4110 | `ROM/14/71.DAT` | 95824 |
| 4114 | `ROM/14/75.DAT` | 80544 |
| 4119–4120 (2 files) | `ROM/14/79.DAT` to `ROM/14/80.DAT` | 53824 to 59648 |
| 4122 | `ROM/14/82.DAT` | 90592 |
| 4129–4130 (2 files) | `ROM/14/85.DAT` to `ROM/14/86.DAT` | 44336 to 59008 |
| 4133–4134 (2 files) | `ROM/14/88.DAT` to `ROM/14/89.DAT` | 53168 to 101664 |
| 4136 | `ROM/14/91.DAT` | 74528 |
| 4144 | `ROM/14/96.DAT` | 83744 |
| 4154 | `ROM/14/98.DAT` | 51552 |
| 4164 | `ROM/14/100.DAT` | 81120 |
| 4183 | `ROM/14/111.DAT` | 77152 |
| 4185–4187 (3 files) | `ROM/14/112.DAT` to `ROM/14/114.DAT` | 91888 to 119904 |
| 4195–4196 (2 files) | `ROM/14/118.DAT` to `ROM/14/119.DAT` | 55760 to 102576 |
| 4207 | `ROM/14/127.DAT` | 165696 |
| 4234 | `ROM/15/8.DAT` | 52880 |
| 4238 | `ROM/136/73.DAT` | 83200 |
| 4254–4255 (2 files) | `ROM/15/16.DAT` to `ROM/15/17.DAT` | 59792 to 85376 |
| 4257 | `ROM/15/19.DAT` | 99920 |
| 4273 | `ROM/15/29.DAT` | 330480 |
| 4277–4278 (2 files) | `ROM/15/33.DAT` to `ROM/15/34.DAT` | 224256 to 404912 |
| 4281 | `ROM/15/37.DAT` | 70432 |
| 4283 | `ROM/15/39.DAT` | 38288 |
| 4286–4287 (2 files) | `ROM/15/40.DAT` to `ROM/15/41.DAT` | 98256 to 112960 |
| 4302 | `ROM/15/52.DAT` | 115456 |
| 4304–4305 (2 files) | `ROM/15/54.DAT` to `ROM/15/34.DAT` | 38000 to 404912 |
| 4317 | `ROM/15/66.DAT` | 167792 |
| 4322–4323 (2 files) | `ROM/15/71.DAT` to `ROM/15/72.DAT` | 69328 to 122016 |
| 4325 | `ROM/15/74.DAT` | 146528 |
| 4327 | `ROM/15/76.DAT` | 52464 |
| 4330–4331 (2 files) | `ROM/15/79.DAT` to `ROM/15/80.DAT` | 50848 to 72288 |
| 4343–4345 (3 files) | `ROM/157/127.DAT` to `ROM/158/1.DAT` | 97728 to 98480 |
| 4349–4351 (3 files) | `ROM/158/5.DAT` to `ROM/158/5.DAT` | 56640 to 56640 |
| 4355 | `ROM/146/120.DAT` | 70848 |
| 4359 | `ROM/146/124.DAT` | 74880 |
| 4372 | `ROM/142/122.DAT` | 95968 |
| 4377 | `ROM/142/127.DAT` | 133488 |
| 4381 | `ROM/143/3.DAT` | 83568 |
| 4383 | `ROM/119/87.DAT` | 74624 |
| 4388 | `ROM/97/124.DAT` | 91344 |
| 4392–4394 (3 files) | `ROM/98/0.DAT` to `ROM/98/2.DAT` | 108128 to 141616 |
| 4403–4404 (2 files) | `ROM/146/126.DAT` to `ROM/146/127.DAT` | 63584 to 73840 |
| 4415 | `ROM/15/92.DAT` | 67536 |
| 4417 | `ROM/15/94.DAT` | 57904 |
| 4421 | `ROM/15/98.DAT` | 52192 |
| 4425–4427 (3 files) | `ROM/15/102.DAT` to `ROM/15/104.DAT` | 14976 to 29360 |
| 4431 | `ROM/15/108.DAT` | 41232 |
| 4437 | `ROM/15/114.DAT` | 40304 |
| 4439–4440 (2 files) | `ROM/15/116.DAT` to `ROM/15/117.DAT` | 58704 to 59760 |
| 4446–4447 (2 files) | `ROM/15/123.DAT` to `ROM/15/124.DAT` | 30368 to 68080 |
| 4449 | `ROM/15/126.DAT` | 65536 |
| 4452 | `ROM/16/1.DAT` | 65824 |
| 4496–4497 (2 files) | `ROM/92/113.DAT` to `ROM/92/114.DAT` | 32672 to 37232 |
| 4510–4537 (28 files) | `ROM/163/90.DAT` to `ROM/164/89.DAT` | 66320 to 380736 |
| 4540–4541 (2 files) | `ROM/164/92.DAT` to `ROM/164/93.DAT` | 76544 to 79584 |
| 4550–4551 (2 files) | `ROM/262/28.DAT` to `ROM/265/25.DAT` | 255632 to 280256 |
| 4566–4572 (7 files) | `ROM/168/62.DAT` to `ROM/168/68.DAT` | 27552 to 45472 |
| 4575–4576 (2 files) | `ROM/170/80.DAT` to `ROM/170/81.DAT` | 67200 to 78256 |
| 4580 | `ROM/184/81.DAT` | 48016 |
| 4583–4599 (17 files) | `ROM/195/112.DAT` to `ROM/196/108.DAT` | 61536 to 140864 |
| 4601–4611 (11 files) | `ROM/198/46.DAT` to `ROM/198/0.DAT` | 46768 to 126944 |
| 4613 | `ROM/198/2.DAT` | 148496 |
| 4618–4625 (8 files) | `ROM/212/30.DAT` to `ROM/218/107.DAT` | 55424 to 161984 |
| 4628–4629 (2 files) | `ROM/221/75.DAT` to `ROM/221/76.DAT` | 104304 to 116480 |
| 4632–4642 (11 files) | `ROM/246/103.DAT` to `ROM/246/113.DAT` | 38688 to 150304 |
| 4644–4648 (5 files) | `ROM/255/46.DAT` to `ROM/259/110.DAT` | 54240 to 97984 |
| 4653–4659 (7 files) | `ROM/264/14.DAT` to `ROM/263/8.DAT` | 38736 to 213632 |
| 4661–4663 (3 files) | `ROM/263/46.DAT` to `ROM/263/51.DAT` | 71200 to 230928 |
| 4666–4678 (13 files) | `ROM/264/15.DAT` to `ROM/265/33.DAT` | 36608 to 346112 |
| 4681 | `ROM/266/70.DAT` | 23712 |
| 4684 | `ROM/287/19.DAT` | 164432 |
| 4688–4691 (4 files) | `ROM/307/98.DAT` to `ROM/287/39.DAT` | 73600 to 206816 |
| 4693 | `ROM/287/72.DAT` | 77792 |
| 4695 | `ROM/287/41.DAT` | 59984 |
| 4697–4698 (2 files) | `ROM/287/42.DAT` to `ROM/287/40.DAT` | 49184 to 56624 |
| 4700 | `ROM/287/24.DAT` | 186608 |
| 4711–4716 (6 files) | `ROM/289/43.DAT` to `ROM/289/46.DAT` | 52512 to 318832 |
| 4718–4722 (5 files) | `ROM/289/47.DAT` to `ROM/289/54.DAT` | 77984 to 183360 |
| 4739–4741 (3 files) | `ROM/311/104.DAT` to `ROM/321/73.DAT` | 62000 to 314032 |
| 4744 | `ROM/321/118.DAT` | 123216 |
| 4747–4749 (3 files) | `ROM/287/23.DAT` to `ROM/332/45.DAT` | 96592 to 133568 |
| 4912–4916 (5 files) | `ROM/16/41.DAT` to `ROM/16/44.DAT` | 34048 to 43792 |
| 4918 | `ROM/16/46.DAT` | 54512 |
| 4928–4935 (8 files) | `ROM/16/56.DAT` to `ROM/16/63.DAT` | 52688 to 71440 |
| 4937–4946 (10 files) | `ROM/16/65.DAT` to `ROM/16/74.DAT` | 27840 to 62832 |
| 4949 | `ROM/92/100.DAT` | 13264 |
| 4961–4963 (3 files) | `ROM/119/91.DAT` to `ROM/172/85.DAT` | 43104 to 149792 |
| 4966 | `ROM/128/97.DAT` | 102896 |
| 4972 | `ROM/136/80.DAT` | 120720 |
| 4981 | `ROM/155/109.DAT` | 58960 |
| 4986 | `ROM/155/114.DAT` | 49552 |
| 4996–5001 (6 files) | `ROM/157/64.DAT` to `ROM/157/69.DAT` | 27792 to 43824 |
| 5004–5005 (2 files) | `ROM/157/72.DAT` to `ROM/157/73.DAT` | 49264 to 67712 |
| 5015 | `ROM/16/77.DAT` | 10288 |
| 5020 | `ROM/16/82.DAT` | 25200 |
| 5027–5028 (2 files) | `ROM/16/89.DAT` to `ROM/16/90.DAT` | 6000 to 57056 |
| 5030 | `ROM/16/92.DAT` | 128352 |
| 5032 | `ROM/16/94.DAT` | 114032 |
| 5035–5036 (2 files) | `ROM/16/97.DAT` to `ROM/16/98.DAT` | 126288 to 275632 |
| 5069–5071 (3 files) | `ROM2/23/93.DAT` to `ROM2/23/95.DAT` | 47328 to 48960 |
| 5094 | `ROM2/23/118.DAT` | 275088 |
| 5100–5101 (2 files) | `ROM2/23/124.DAT` to `ROM2/23/125.DAT` | 150864 to 193088 |
| 5112–5157 (46 files) | `ROM/16/101.DAT` to `ROM/17/17.DAT` | 22928 to 30416 |
| 5212 | `ROM/17/18.DAT` | 67856 |
| 8870 | `ROM/360/12.DAT` | 21856 |
| 8890 | `ROM/268/52.DAT` | 21840 |
| 9561 | `ROM/360/13.DAT` | 30944 |
| 10073 | `ROM/259/82.DAT` | 238448 |
| 10075–10079 (5 files) | `ROM/259/112.DAT` to `ROM/259/116.DAT` | 125408 to 233200 |
| 10081 | `ROM/259/118.DAT` | 231760 |
| 10083 | `ROM/338/97.DAT` | 566512 |
| 12046 | `ROM/360/14.DAT` | 21856 |
| 12066 | `ROM/268/53.DAT` | 21840 |
| 12737 | `ROM/360/15.DAT` | 30928 |
| 13249 | `ROM/259/85.DAT` | 241520 |
| 13251–13255 (5 files) | `ROM/260/7.DAT` to `ROM/260/11.DAT` | 126288 to 239600 |
| 13257 | `ROM/260/13.DAT` | 237120 |
| 13259 | `ROM/338/100.DAT` | 578592 |
| 15222 | `ROM/360/16.DAT` | 22016 |
| 15242 | `ROM/268/54.DAT` | 22000 |
| 15913 | `ROM/360/17.DAT` | 30928 |
| 16425 | `ROM/259/88.DAT` | 251232 |
| 16427–16431 (5 files) | `ROM/260/30.DAT` to `ROM/260/34.DAT` | 128320 to 242512 |
| 16433 | `ROM/260/36.DAT` | 235424 |
| 16435 | `ROM/338/103.DAT` | 590016 |
| 18398 | `ROM/360/18.DAT` | 22016 |
| 18418 | `ROM/268/55.DAT` | 22000 |
| 19089 | `ROM/360/19.DAT` | 30928 |
| 19601 | `ROM/259/91.DAT` | 242128 |
| 19603–19607 (5 files) | `ROM/260/53.DAT` to `ROM/260/57.DAT` | 127696 to 232256 |
| 19609 | `ROM/260/59.DAT` | 233328 |
| 19611 | `ROM/338/106.DAT` | 576704 |
| 21574 | `ROM/360/20.DAT` | 21920 |
| 21594 | `ROM/268/56.DAT` | 21904 |
| 22265 | `ROM/360/21.DAT` | 30928 |
| 22777 | `ROM/259/94.DAT` | 232672 |
| 22779–22783 (5 files) | `ROM/260/76.DAT` to `ROM/260/80.DAT` | 125120 to 223088 |
| 22785 | `ROM/260/82.DAT` | 235856 |
| 22787 | `ROM/338/109.DAT` | 561120 |
| 23001 | `ROM/259/97.DAT` | 232672 |
| 23003–23007 (5 files) | `ROM/260/99.DAT` to `ROM/260/103.DAT` | 125120 to 223088 |
| 23009 | `ROM/260/105.DAT` | 235856 |
| 23011 | `ROM/338/112.DAT` | 561120 |
| 24974 | `ROM/360/22.DAT` | 21920 |
| 24994 | `ROM/268/57.DAT` | 21904 |
| 25665 | `ROM/360/23.DAT` | 30928 |
| 26177 | `ROM/259/100.DAT` | 267664 |
| 26179–26183 (5 files) | `ROM/260/122.DAT` to `ROM/260/126.DAT` | 140768 to 251312 |
| 26185 | `ROM/261/0.DAT` | 242288 |
| 26187 | `ROM/338/115.DAT` | 599376 |
| 28150 | `ROM/360/24.DAT` | 21856 |
| 28170 | `ROM/268/58.DAT` | 21840 |
| 28841 | `ROM/360/25.DAT` | 30928 |
| 29353 | `ROM/259/103.DAT` | 254032 |
| 29355–29359 (5 files) | `ROM/261/17.DAT` to `ROM/261/21.DAT` | 132160 to 242800 |
| 29361 | `ROM/261/23.DAT` | 243264 |
| 29363 | `ROM/338/118.DAT` | 593664 |
| 31004–31010 (7 files) | `ROM/62/113.DAT` to `ROM/62/119.DAT` | 1011168 to 1294400 |
| 31017–31019 (3 files) | `ROM/62/126.DAT` to `ROM2/19/127.DAT` | 480784 to 1111712 |
| 31022 | `ROM3/0/45.DAT` | 748320 |
| 31024 | `ROM4/4/106.DAT` | 1004352 |
| 32336 | `ROM/12/2.DAT` | 53088 |
| 33013 | `ROM/74/107.DAT` | 166816 |
| 33015 | `ROM/74/109.DAT` | 125456 |
| 33042–33043 (2 files) | `ROM/75/8.DAT` to `ROM/75/9.DAT` | 108912 to 152704 |
| 33046 | `ROM/75/12.DAT` | 43792 |
| 33065 | `ROM/75/31.DAT` | 146688 |
| 33134–33141 (8 files) | `ROM/75/100.DAT` to `ROM/75/107.DAT` | 88624 to 91328 |
| 33228–33233 (6 files) | `ROM/76/30.DAT` to `ROM/76/35.DAT` | 120560 to 204096 |
| 33235 | `ROM/76/37.DAT` | 125792 |
| 33241–33244 (4 files) | `ROM/207/56.DAT` to `ROM/76/40.DAT` | 165712 to 324592 |
| 33246–33248 (3 files) | `ROM/76/42.DAT` to `ROM/76/44.DAT` | 136832 to 266832 |
| 33253–33264 (12 files) | `ROM/206/31.DAT` to `ROM/76/52.DAT` | 127232 to 698288 |
| 33269 | `ROM/207/58.DAT` | 215024 |
| 33271–33273 (3 files) | `ROM/207/59.DAT` to `ROM/76/54.DAT` | 165296 to 318512 |
| 33278 | `ROM/76/59.DAT` | 265920 |
| 33284–33286 (3 files) | `ROM/244/58.DAT` to `ROM/269/93.DAT` | 227328 to 521760 |
| 33289–33290 (2 files) | `ROM/76/62.DAT` to `ROM/76/63.DAT` | 166832 to 183392 |
| 33294 | `ROM/76/67.DAT` | 340160 |
| 33298–33302 (5 files) | `ROM/207/60.DAT` to `ROM/316/17.DAT` | 164864 to 651632 |
| 33305 | `ROM/76/70.DAT` | 118352 |
| 33308 | `ROM/76/73.DAT` | 128592 |
| 33317 | `ROM/269/71.DAT` | 478304 |
| 33322 | `ROM/76/80.DAT` | 205440 |
| 33329 | `ROM/242/71.DAT` | 238768 |
| 33333 | `ROM/76/83.DAT` | 139392 |
| 33337 | `ROM/76/87.DAT` | 161248 |
| 33343–33347 (5 files) | `ROM/242/72.DAT` to `ROM/308/95.DAT` | 111296 to 457232 |
| 33349–33350 (2 files) | `ROM/76/91.DAT` to `ROM/76/92.DAT` | 136080 to 169008 |
| 33358–33361 (4 files) | `ROM/207/62.DAT` to `ROM/268/60.DAT` | 172976 to 498112 |
| 33363 | `ROM/76/97.DAT` | 95552 |
| 33365 | `ROM/76/99.DAT` | 147712 |
| 33373–33376 (4 files) | `ROM/207/63.DAT` to `ROM/240/2.DAT` | 189728 to 420208 |
| 33388–33390 (3 files) | `ROM/207/66.DAT` to `ROM/256/91.DAT` | 202304 to 441600 |
| 33395 | `ROM/100/49.DAT` | 134864 |
| 33403–33406 (4 files) | `ROM/207/67.DAT` to `ROM/268/61.DAT` | 179040 to 510848 |
| 33413–33414 (2 files) | `ROM/76/109.DAT` to `ROM/76/110.DAT` | 111968 to 111968 |
| 33454–33457 (4 files) | `ROM/207/68.DAT` to `ROM/244/61.DAT` | 173616 to 284208 |
| 33459–33467 (9 files) | `ROM/245/37.DAT` to `ROM/269/94.DAT` | 68720 to 859504 |
| 33469–33471 (3 files) | `ROM/240/57.DAT` to `ROM/168/26.DAT` | 145488 to 233104 |
| 33480 | `ROM/147/60.DAT` | 83776 |
| 33996–34001 (6 files) | `ROM/78/36.DAT` to `ROM/78/41.DAT` | 125376 to 212448 |
| 34003 | `ROM/78/43.DAT` | 129088 |
| 34009–34012 (4 files) | `ROM/207/101.DAT` to `ROM/78/46.DAT` | 170240 to 332944 |
| 34014–34016 (3 files) | `ROM/78/48.DAT` to `ROM/78/50.DAT` | 137776 to 274512 |
| 34021–34032 (12 files) | `ROM/206/46.DAT` to `ROM/78/58.DAT` | 128464 to 713520 |
| 34037 | `ROM/207/103.DAT` | 216112 |
| 34039–34041 (3 files) | `ROM/207/104.DAT` to `ROM/78/60.DAT` | 170944 to 326752 |
| 34046 | `ROM/78/65.DAT` | 275696 |
| 34052–34054 (3 files) | `ROM/244/73.DAT` to `ROM/269/99.DAT` | 236064 to 542432 |
| 34057–34058 (2 files) | `ROM/78/68.DAT` to `ROM/78/69.DAT` | 166976 to 183040 |
| 34062 | `ROM/78/73.DAT` | 346080 |
| 34066–34070 (5 files) | `ROM/207/105.DAT` to `ROM/316/23.DAT` | 164592 to 654048 |
| 34073 | `ROM/78/76.DAT` | 121648 |
| 34076 | `ROM/78/79.DAT` | 133536 |
| 34085 | `ROM/269/74.DAT` | 498032 |
| 34090 | `ROM/78/86.DAT` | 210272 |
| 34097 | `ROM/242/95.DAT` | 240640 |
| 34101 | `ROM/78/89.DAT` | 139776 |
| 34105 | `ROM/78/93.DAT` | 164960 |
| 34111–34115 (5 files) | `ROM/242/96.DAT` to `ROM/308/98.DAT` | 118656 to 473808 |
| 34117–34118 (2 files) | `ROM/78/97.DAT` to `ROM/78/98.DAT` | 135664 to 168592 |
| 34126–34129 (4 files) | `ROM/207/107.DAT` to `ROM/268/75.DAT` | 172560 to 495376 |
| 34131 | `ROM/78/103.DAT` | 94976 |
| 34133 | `ROM/78/105.DAT` | 148320 |
| 34141–34144 (4 files) | `ROM/207/108.DAT` to `ROM/240/8.DAT` | 194512 to 424944 |
| 34156–34158 (3 files) | `ROM/207/111.DAT` to `ROM/256/106.DAT` | 206112 to 445040 |
| 34163 | `ROM/101/78.DAT` | 136976 |
| 34171–34174 (4 files) | `ROM/207/112.DAT` to `ROM/268/76.DAT` | 181152 to 525360 |
| 34181–34182 (2 files) | `ROM/78/115.DAT` to `ROM/78/116.DAT` | 111968 to 111968 |
| 34222–34225 (4 files) | `ROM/207/113.DAT` to `ROM/244/76.DAT` | 176400 to 284464 |
| 34227–34235 (9 files) | `ROM/245/37.DAT` to `ROM/269/100.DAT` | 68720 to 899168 |
| 34237–34239 (3 files) | `ROM/240/9.DAT` to `ROM/168/32.DAT` | 152224 to 237712 |
| 34764–34769 (6 files) | `ROM/80/32.DAT` to `ROM/80/37.DAT` | 127520 to 216752 |
| 34771 | `ROM/80/39.DAT` | 130784 |
| 34777–34780 (4 files) | `ROM/208/18.DAT` to `ROM/80/42.DAT` | 171904 to 337248 |
| 34782–34784 (3 files) | `ROM/80/44.DAT` to `ROM/80/46.DAT` | 140416 to 275200 |
| 34789–34800 (12 files) | `ROM/206/61.DAT` to `ROM/80/54.DAT` | 130016 to 730384 |
| 34805 | `ROM/208/20.DAT` | 217808 |
| 34807–34809 (3 files) | `ROM/208/21.DAT` to `ROM/80/56.DAT` | 174896 to 332240 |
| 34814 | `ROM/80/61.DAT` | 281360 |
| 34820–34822 (3 files) | `ROM/244/88.DAT` to `ROM/269/105.DAT` | 239360 to 532048 |
| 34825–34826 (2 files) | `ROM/80/64.DAT` to `ROM/80/65.DAT` | 178608 to 196016 |
| 34830 | `ROM/80/69.DAT` | 347984 |
| 34834–34838 (5 files) | `ROM/208/22.DAT` to `ROM/316/29.DAT` | 158848 to 669296 |
| 34841 | `ROM/80/72.DAT` | 123440 |
| 34844 | `ROM/80/75.DAT` | 135648 |
| 34853 | `ROM/269/77.DAT` | 495904 |
| 34858 | `ROM/80/82.DAT` | 218928 |
| 34865 | `ROM/242/119.DAT` | 246000 |
| 34869 | `ROM/80/85.DAT` | 145456 |
| 34873 | `ROM/80/89.DAT` | 170992 |
| 34879–34883 (5 files) | `ROM/242/120.DAT` to `ROM/308/101.DAT` | 118272 to 473696 |
| 34885–34886 (2 files) | `ROM/80/93.DAT` to `ROM/80/94.DAT` | 134544 to 167472 |
| 34894–34897 (4 files) | `ROM/208/24.DAT` to `ROM/268/90.DAT` | 171440 to 498624 |
| 34899 | `ROM/80/99.DAT` | 93952 |
| 34901 | `ROM/80/101.DAT` | 147856 |
| 34909–34912 (4 files) | `ROM/208/25.DAT` to `ROM/240/17.DAT` | 192704 to 451024 |
| 34924–34926 (3 files) | `ROM/208/28.DAT` to `ROM/256/121.DAT` | 202608 to 444704 |
| 34931 | `ROM/102/107.DAT` | 148592 |
| 34939–34942 (4 files) | `ROM/208/29.DAT` to `ROM/268/91.DAT` | 192768 to 550512 |
| 34949–34950 (2 files) | `ROM/80/111.DAT` to `ROM/80/112.DAT` | 111968 to 111968 |
| 34990–34993 (4 files) | `ROM/208/30.DAT` to `ROM/244/91.DAT` | 177744 to 289136 |
| 34995–35003 (9 files) | `ROM/245/37.DAT` to `ROM/269/106.DAT` | 68720 to 896976 |
| 35005–35007 (3 files) | `ROM/240/55.DAT` to `ROM/165/89.DAT` | 158144 to 240384 |
| 35016–35017 (2 files) | `ROM/140/50.DAT` to `ROM/165/90.DAT` | 83776 to 246160 |
| 35532–35537 (6 files) | `ROM/82/31.DAT` to `ROM/82/36.DAT` | 129632 to 215920 |
| 35539 | `ROM/82/38.DAT` | 133744 |
| 35545–35548 (4 files) | `ROM/208/63.DAT` to `ROM/82/41.DAT` | 173456 to 335920 |
| 35550–35552 (3 files) | `ROM/82/43.DAT` to `ROM/82/45.DAT` | 140736 to 280784 |
| 35557–35568 (12 files) | `ROM/206/76.DAT` to `ROM/82/53.DAT` | 132336 to 705120 |
| 35573 | `ROM/208/65.DAT` | 220128 |
| 35575–35577 (3 files) | `ROM/208/66.DAT` to `ROM/82/55.DAT` | 174640 to 333040 |
| 35582 | `ROM/82/60.DAT` | 280880 |
| 35588–35590 (3 files) | `ROM/244/103.DAT` to `ROM/269/111.DAT` | 238416 to 551712 |
| 35593–35594 (2 files) | `ROM/82/63.DAT` to `ROM/82/64.DAT` | 172736 to 189584 |
| 35598 | `ROM/82/68.DAT` | 358208 |
| 35602–35606 (5 files) | `ROM/208/67.DAT` to `ROM/316/35.DAT` | 166848 to 663280 |
| 35609 | `ROM/82/71.DAT` | 124272 |
| 35612 | `ROM/82/74.DAT` | 135328 |
| 35621 | `ROM/269/80.DAT` | 488000 |
| 35626 | `ROM/82/81.DAT` | 214752 |
| 35633 | `ROM/243/15.DAT` | 245680 |
| 35637 | `ROM/82/84.DAT` | 140992 |
| 35641 | `ROM/82/88.DAT` | 166816 |
| 35647–35651 (5 files) | `ROM/243/16.DAT` to `ROM/308/104.DAT` | 119744 to 479088 |
| 35653–35654 (2 files) | `ROM/82/92.DAT` to `ROM/82/93.DAT` | 136784 to 169712 |
| 35662–35665 (4 files) | `ROM/208/69.DAT` to `ROM/268/105.DAT` | 173664 to 510128 |
| 35667 | `ROM/82/98.DAT` | 95920 |
| 35669 | `ROM/82/100.DAT` | 149248 |
| 35677–35680 (4 files) | `ROM/208/70.DAT` to `ROM/240/22.DAT` | 199696 to 440352 |
| 35692–35694 (3 files) | `ROM/208/73.DAT` to `ROM/257/8.DAT` | 206896 to 449104 |
| 35699 | `ROM/104/8.DAT` | 138832 |
| 35707–35710 (4 files) | `ROM/208/74.DAT` to `ROM/268/106.DAT` | 183008 to 534608 |
| 35717–35718 (2 files) | `ROM/82/110.DAT` to `ROM/82/111.DAT` | 111968 to 111968 |
| 35758–35761 (4 files) | `ROM/208/75.DAT` to `ROM/244/106.DAT` | 180096 to 297728 |
| 35763–35771 (9 files) | `ROM/245/37.DAT` to `ROM/269/112.DAT` | 68720 to 874944 |
| 35773–35775 (3 files) | `ROM/240/23.DAT` to `ROM/168/38.DAT` | 152752 to 239232 |
| 36300–36305 (6 files) | `ROM/84/27.DAT` to `ROM/84/32.DAT` | 104144 to 174560 |
| 36307 | `ROM/84/34.DAT` | 116544 |
| 36313–36316 (4 files) | `ROM/208/108.DAT` to `ROM/84/37.DAT` | 158416 to 295056 |
| 36318–36320 (3 files) | `ROM/84/39.DAT` to `ROM/84/41.DAT` | 133296 to 250944 |
| 36325–36336 (12 files) | `ROM/206/91.DAT` to `ROM/84/49.DAT` | 115776 to 679376 |
| 36341 | `ROM/208/110.DAT` | 203568 |
| 36343–36345 (3 files) | `ROM/208/111.DAT` to `ROM/84/51.DAT` | 139552 to 278656 |
| 36350 | `ROM/84/56.DAT` | 226960 |
| 36356–36358 (3 files) | `ROM/244/118.DAT` to `ROM/269/117.DAT` | 206400 to 508416 |
| 36361–36362 (2 files) | `ROM/84/59.DAT` to `ROM/84/60.DAT` | 131152 to 147056 |
| 36366 | `ROM/84/64.DAT` | 242976 |
| 36370–36374 (5 files) | `ROM/208/112.DAT` to `ROM/316/41.DAT` | 138288 to 643856 |
| 36377 | `ROM/84/67.DAT` | 104112 |
| 36380 | `ROM/84/70.DAT` | 112176 |
| 36389 | `ROM/269/83.DAT` | 459552 |
| 36394 | `ROM/84/77.DAT` | 152608 |
| 36401 | `ROM/243/39.DAT` | 204992 |
| 36405 | `ROM/84/80.DAT` | 106208 |
| 36409 | `ROM/84/84.DAT` | 142304 |
| 36415–36419 (5 files) | `ROM/243/40.DAT` to `ROM/308/107.DAT` | 105264 to 456720 |
| 36421–36422 (2 files) | `ROM/84/88.DAT` to `ROM/84/89.DAT` | 112272 to 145200 |
| 36430–36433 (4 files) | `ROM/208/114.DAT` to `ROM/268/120.DAT` | 149168 to 427728 |
| 36435 | `ROM/84/94.DAT` | 75152 |
| 36437 | `ROM/84/96.DAT` | 122960 |
| 36445–36448 (4 files) | `ROM/208/115.DAT` to `ROM/240/63.DAT` | 169728 to 424336 |
| 36460–36462 (3 files) | `ROM/208/118.DAT` to `ROM/257/23.DAT` | 188624 to 434592 |
| 36467 | `ROM/105/37.DAT` | 114208 |
| 36475–36478 (4 files) | `ROM/208/119.DAT` to `ROM/268/121.DAT` | 158384 to 511936 |
| 36485–36486 (2 files) | `ROM/84/106.DAT` to `ROM/84/107.DAT` | 111968 to 111968 |
| 36526–36529 (4 files) | `ROM/208/120.DAT` to `ROM/244/121.DAT` | 164496 to 287472 |
| 36531–36539 (9 files) | `ROM/245/37.DAT` to `ROM/269/118.DAT` | 68720 to 853184 |
| 36541–36543 (3 files) | `ROM/240/31.DAT` to `ROM/168/44.DAT` | 142560 to 216720 |
| 36552 | `ROM/147/75.DAT` | 83776 |
| 37068–37073 (6 files) | `ROM/86/23.DAT` to `ROM/86/28.DAT` | 121216 to 206752 |
| 37075 | `ROM/86/30.DAT` | 128784 |
| 37081–37084 (4 files) | `ROM/209/25.DAT` to `ROM/86/33.DAT` | 162240 to 327248 |
| 37086–37088 (3 files) | `ROM/86/35.DAT` to `ROM/86/37.DAT` | 131536 to 258304 |
| 37093–37104 (12 files) | `ROM/206/106.DAT` to `ROM/86/45.DAT` | 128016 to 747648 |
| 37109 | `ROM/209/27.DAT` | 215808 |
| 37111–37113 (3 files) | `ROM/209/28.DAT` to `ROM/86/47.DAT` | 166064 to 317728 |
| 37118 | `ROM/86/52.DAT` | 266864 |
| 37124–37126 (3 files) | `ROM/245/5.DAT` to `ROM/269/123.DAT` | 234640 to 563568 |
| 37129–37130 (2 files) | `ROM/86/55.DAT` to `ROM/86/56.DAT` | 157440 to 175792 |
| 37134 | `ROM/86/60.DAT` | 313984 |
| 37138–37142 (5 files) | `ROM/209/29.DAT` to `ROM/316/47.DAT` | 156272 to 657280 |
| 37145 | `ROM/86/63.DAT` | 118816 |
| 37148 | `ROM/86/66.DAT` | 129248 |
| 37157 | `ROM/269/86.DAT` | 530272 |
| 37162 | `ROM/86/73.DAT` | 190256 |
| 37169 | `ROM/243/63.DAT` | 246256 |
| 37173 | `ROM/86/76.DAT` | 129040 |
| 37177 | `ROM/86/80.DAT` | 161984 |
| 37183–37187 (5 files) | `ROM/243/64.DAT` to `ROM/308/110.DAT` | 119232 to 494800 |
| 37189–37190 (2 files) | `ROM/86/84.DAT` to `ROM/86/85.DAT` | 130944 to 163872 |
| 37198–37201 (4 files) | `ROM/209/31.DAT` to `ROM/269/7.DAT` | 167840 to 490464 |
| 37203 | `ROM/86/90.DAT` | 91760 |
| 37205 | `ROM/86/92.DAT` | 142368 |
| 37213–37216 (4 files) | `ROM/209/32.DAT` to `ROM/240/37.DAT` | 185376 to 441776 |
| 37228–37230 (3 files) | `ROM/209/35.DAT` to `ROM/257/38.DAT` | 211536 to 452864 |
| 37235 | `ROM/106/66.DAT` | 132640 |
| 37243–37246 (4 files) | `ROM/209/36.DAT` to `ROM/269/8.DAT` | 176816 to 546176 |
| 37253–37254 (2 files) | `ROM/86/102.DAT` to `ROM/86/103.DAT` | 111968 to 111968 |
| 37294–37297 (4 files) | `ROM/209/37.DAT` to `ROM/245/8.DAT` | 174592 to 292912 |
| 37299–37307 (9 files) | `ROM/245/37.DAT` to `ROM/269/124.DAT` | 68720 to 908656 |
| 37309–37311 (3 files) | `ROM/240/38.DAT` to `ROM/168/50.DAT` | 163776 to 236592 |
| 37320 | `ROM/147/90.DAT` | 83776 |
| 37836–37841 (6 files) | `ROM/88/19.DAT` to `ROM/88/24.DAT` | 128128 to 218640 |
| 37843 | `ROM/88/26.DAT` | 137424 |
| 37849–37852 (4 files) | `ROM/209/70.DAT` to `ROM/88/29.DAT` | 165728 to 339136 |
| 37854–37856 (3 files) | `ROM/88/31.DAT` to `ROM/88/33.DAT` | 136896 to 266688 |
| 37861–37872 (12 files) | `ROM/206/121.DAT` to `ROM/88/41.DAT` | 136656 to 722752 |
| 37877 | `ROM/209/72.DAT` | 224448 |
| 37879–37881 (3 files) | `ROM/209/73.DAT` to `ROM/88/43.DAT` | 178528 to 337216 |
| 37886 | `ROM/88/48.DAT` | 285104 |
| 37892–37894 (3 files) | `ROM/245/20.DAT` to `ROM/270/1.DAT` | 239552 to 573568 |
| 37897–37898 (2 files) | `ROM/88/51.DAT` to `ROM/88/52.DAT` | 167024 to 185232 |
| 37902 | `ROM/88/56.DAT` | 347424 |
| 37906–37910 (5 files) | `ROM/209/74.DAT` to `ROM/316/53.DAT` | 165952 to 656880 |
| 37913 | `ROM/88/59.DAT` | 125712 |
| 37916 | `ROM/88/62.DAT` | 136160 |
| 37925 | `ROM/269/89.DAT` | 514720 |
| 37930 | `ROM/88/69.DAT` | 204160 |
| 37937 | `ROM/243/87.DAT` | 234192 |
| 37941 | `ROM/88/72.DAT` | 131536 |
| 37945 | `ROM/88/76.DAT` | 164944 |
| 37951–37955 (5 files) | `ROM/243/88.DAT` to `ROM/308/113.DAT` | 130192 to 490000 |
| 37957–37958 (2 files) | `ROM/88/80.DAT` to `ROM/88/81.DAT` | 135792 to 168720 |
| 37966–37969 (4 files) | `ROM/209/76.DAT` to `ROM/269/22.DAT` | 172736 to 488640 |
| 37971 | `ROM/88/86.DAT` | 91856 |
| 37973 | `ROM/88/88.DAT` | 145376 |
| 37981–37984 (4 files) | `ROM/209/77.DAT` to `ROM/240/46.DAT` | 196816 to 423232 |
| 37996–37998 (3 files) | `ROM/209/80.DAT` to `ROM/257/53.DAT` | 207616 to 448864 |
| 38003 | `ROM/107/95.DAT` | 136896 |
| 38011–38014 (4 files) | `ROM/209/81.DAT` to `ROM/269/23.DAT` | 181072 to 546720 |
| 38021–38022 (2 files) | `ROM/88/98.DAT` to `ROM/88/99.DAT` | 111968 to 111968 |
| 38062–38065 (4 files) | `ROM/209/82.DAT` to `ROM/245/23.DAT` | 183360 to 311344 |
| 38067–38075 (9 files) | `ROM/245/37.DAT` to `ROM/270/2.DAT` | 68720 to 888960 |
| 38077–38079 (3 files) | `ROM/240/47.DAT` to `ROM/168/56.DAT` | 160448 to 242640 |
| 38088 | `ROM/147/105.DAT` | 83776 |
| 39275–39276 (2 files) | `ROM/90/56.DAT` to `ROM/211/25.DAT` | 244608 to 304320 |
| 39283–39290 (8 files) | `ROM/5/71.DAT` to `ROM/5/77.DAT` | 76816 to 219568 |
| 39321–39322 (2 files) | `ROM/334/72.DAT` to `ROM/334/73.DAT` | 116864 to 116864 |
| 39353–39354 (2 files) | `ROM/334/74.DAT` to `ROM/334/75.DAT` | 112864 to 112864 |
| 39385–39386 (2 files) | `ROM/334/76.DAT` to `ROM/334/77.DAT` | 113360 to 113360 |
| 39417–39418 (2 files) | `ROM/334/78.DAT` to `ROM/334/79.DAT` | 107232 to 107232 |
| 39449–39450 (2 files) | `ROM/334/80.DAT` to `ROM/334/81.DAT` | 75488 to 75488 |
| 39481–39482 (2 files) | `ROM/334/82.DAT` to `ROM/334/83.DAT` | 112832 to 112832 |
| 39513–39514 (2 files) | `ROM/334/84.DAT` to `ROM/334/85.DAT` | 96352 to 96352 |
| 49395 | `ROM/118/25.DAT` | 131504 |
| 49399 | `ROM/262/118.DAT` | 146384 |
| 49407–49409 (3 files) | `ROM/118/28.DAT` to `ROM/118/30.DAT` | 136928 to 200144 |
| 49412 | `ROM/118/32.DAT` | 179216 |
| 49416 | `ROM/246/68.DAT` | 231440 |
| 49418 | `ROM/328/5.DAT` | 209824 |
| 49424 | `ROM/118/37.DAT` | 49264 |
| 49428 | `ROM/118/41.DAT` | 92704 |
| 49432–49433 (2 files) | `ROM/259/18.DAT` to `ROM/325/119.DAT` | 101856 to 257392 |
| 49449 | `ROM/325/120.DAT` | 289472 |
| 49455 | `ROM/118/54.DAT` | 215536 |
| 49457–49458 (2 files) | `ROM/118/56.DAT` to `ROM/118/57.DAT` | 149312 to 169376 |
| 49461–49465 (5 files) | `ROM/118/60.DAT` to `ROM/324/96.DAT` | 125504 to 341904 |
| 49471 | `ROM/118/63.DAT` | 130752 |
| 49475 | `ROM/118/67.DAT` | 197504 |
| 49477 | `ROM/118/69.DAT` | 209824 |
| 49479–49480 (2 files) | `ROM/118/71.DAT` to `ROM/259/71.DAT` | 138880 to 289344 |
| 49488 | `ROM/118/73.DAT` | 67712 |
| 49492 | `ROM/118/77.DAT` | 93184 |
| 49497 | `ROM/325/112.DAT` | 156992 |
| 49512–49513 (2 files) | `ROM/265/34.DAT` to `ROM/324/97.DAT` | 51680 to 275152 |
| 49525 | `ROM/118/96.DAT` | 79472 |
| 49529–49530 (2 files) | `ROM/118/100.DAT` to `ROM/118/101.DAT` | 68928 to 92784 |
| 49543–49545 (3 files) | `ROM/238/84.DAT` to `ROM/246/68.DAT` | 104080 to 231440 |
| 49552–49563 (12 files) | `ROM/314/67.DAT` to `ROM/320/105.DAT` | 104928 to 285488 |
| 49565–49567 (3 files) | `ROM/328/4.DAT` to `ROM/363/26.DAT` | 80304 to 480784 |
| 49569–49571 (3 files) | `ROM/363/28.DAT` to `ROM/363/30.DAT` | 85904 to 285488 |
| 49573 | `ROM/363/32.DAT` | 249280 |
| 49575–49576 (2 files) | `ROM/363/34.DAT` to `ROM/363/35.DAT` | 374960 to 384160 |
| 50160–50162 (3 files) | `ROM/159/42.DAT` to `ROM/159/44.DAT` | 136944 to 200128 |
| 50165 | `ROM/159/47.DAT` | 179216 |
| 50169 | `ROM/370/63.DAT` | 231440 |
| 50171 | `ROM/370/65.DAT` | 209824 |
| 50174 | `ROM2/24/33.DAT` | 49264 |
| 50178 | `ROM2/24/37.DAT` | 92704 |
| 50182–50183 (2 files) | `ROM2/26/36.DAT` to `ROM2/26/37.DAT` | 101856 to 257392 |
| 50196 | `ROM2/26/39.DAT` | 289472 |
| 50199 | `ROM2/24/50.DAT` | 215520 |
| 50201–50202 (2 files) | `ROM2/24/52.DAT` to `ROM2/24/53.DAT` | 149312 to 169360 |
| 50205–50209 (5 files) | `ROM2/24/56.DAT` to `ROM2/26/41.DAT` | 125504 to 341904 |
| 50212 | `ROM2/24/59.DAT` | 130736 |
| 50216 | `ROM2/24/63.DAT` | 197504 |
| 50218 | `ROM2/24/65.DAT` | 209824 |
| 50220–50221 (2 files) | `ROM/119/69.DAT` to `ROM2/26/42.DAT` | 138880 to 289344 |
| 50226 | `ROM2/24/69.DAT` | 67712 |
| 50230 | `ROM2/24/73.DAT` | 93184 |
| 50235 | `ROM2/26/45.DAT` | 156992 |
| 50247–50248 (2 files) | `ROM2/26/46.DAT` to `ROM2/26/47.DAT` | 51680 to 275152 |
| 50256 | `ROM/118/25.DAT` | 131504 |
| 50260 | `ROM/262/118.DAT` | 146384 |
| 50274 | `ROM/118/96.DAT` | 79472 |
| 50278–50279 (2 files) | `ROM/118/100.DAT` to `ROM/118/101.DAT` | 68928 to 92784 |
| 50281 | `ROM/122/88.DAT` | 179488 |
| 50289 | `ROM/122/96.DAT` | 126848 |
| 50291 | `ROM/122/98.DAT` | 304304 |
| 50294 | `ROM/122/101.DAT` | 261104 |
| 50302 | `ROM/122/109.DAT` | 183888 |
| 50309 | `ROM/122/116.DAT` | 74576 |
| 50323–50324 (2 files) | `ROM/128/19.DAT` to `ROM/128/20.DAT` | 173312 to 199952 |
| 50326–50327 (2 files) | `ROM/128/22.DAT` to `ROM/128/23.DAT` | 188192 to 273200 |
| 50335 | `ROM/128/31.DAT` | 249712 |
| 50357–50358 (2 files) | `ROM/130/65.DAT` to `ROM/130/66.DAT` | 42176 to 68096 |
| 50360 | `ROM/130/68.DAT` | 65552 |
| 50363 | `ROM/130/71.DAT` | 68480 |
| 50366–50367 (2 files) | `ROM/130/74.DAT` to `ROM/130/75.DAT` | 93072 to 184688 |
| 50375–50376 (2 files) | `ROM/130/83.DAT` to `ROM/130/84.DAT` | 121552 to 145824 |
| 50378–50379 (2 files) | `ROM/130/86.DAT` to `ROM/130/87.DAT` | 64272 to 114592 |
| 50400–50403 (4 files) | `ROM/135/116.DAT` to `ROM/135/119.DAT` | 123808 to 140400 |
| 50418 | `ROM/136/6.DAT` | 127936 |
| 50455 | `ROM/153/1.DAT` | 51632 |
| 50458 | `ROM/156/8.DAT` | 56256 |
| 50461 | `ROM/153/2.DAT` | 41824 |
| 50464 | `ROM/153/5.DAT` | 74640 |
| 50469 | `ROM/166/98.DAT` | 104256 |
| 50522 | `ROM/224/27.DAT` | 51632 |
| 50526 | `ROM/173/126.DAT` | 51552 |
| 50531 | `ROM/239/85.DAT` | 51648 |
| 50541 | `ROM3/7/6.DAT` | 118416 |
| 50546 | `ROM/157/122.DAT` | 81632 |
| 50594 | `ROM3/9/91.DAT` | 208544 |
| 50598–50599 (2 files) | `ROM3/9/95.DAT` to `ROM3/9/96.DAT` | 198528 to 222544 |
| 50617 | `ROM/147/3.DAT` | 117808 |
| 50622–50624 (3 files) | `ROM/148/79.DAT` to `ROM/148/81.DAT` | 155760 to 181024 |
| 50626–50628 (3 files) | `ROM/148/83.DAT` to `ROM/148/85.DAT` | 55168 to 77952 |
| 50638 | `ROM/149/95.DAT` | 126368 |
| 50646 | `ROM/151/32.DAT` | 103008 |
| 50652 | `ROM/151/76.DAT` | 130384 |
| 50656 | `ROM/151/80.DAT` | 150784 |
| 50669 | `ROM/152/26.DAT` | 269648 |
| 50673–50674 (2 files) | `ROM/152/30.DAT` to `ROM/152/31.DAT` | 53456 to 81312 |
| 50679 | `ROM/152/37.DAT` | 110624 |
| 50714 | `ROM/155/47.DAT` | 157072 |
| 50720 | `ROM/155/53.DAT` | 123120 |
| 50738–50739 (2 files) | `ROM/156/26.DAT` to `ROM/156/27.DAT` | 30400 to 68112 |
| 50779 | `ROM/159/106.DAT` | 116688 |
| 50815 | `ROM/258/73.DAT` | 107920 |
| 50825–50827 (3 files) | `ROM/188/78.DAT` to `ROM/188/79.DAT` | 136448 to 343456 |
| 50832 | `ROM4/6/16.DAT` | 214848 |
| 50835 | `ROM4/6/19.DAT` | 211632 |
| 50843 | `ROM/249/118.DAT` | 54224 |
| 50860 | `ROM/188/80.DAT` | 174784 |
| 50864–50865 (2 files) | `ROM/258/86.DAT` to `ROM/160/44.DAT` | 65536 to 67600 |
| 50881 | `ROM4/7/37.DAT` | 67536 |
| 50892 | `ROM4/7/48.DAT` | 67520 |
| 50900 | `ROM4/7/59.DAT` | 154448 |
| 50903 | `ROM4/7/62.DAT` | 159680 |
| 50906 | `ROM4/7/65.DAT` | 130208 |
| 50908 | `ROM4/7/67.DAT` | 186816 |
| 50922–50924 (3 files) | `ROM/161/37.DAT` to `ROM/161/39.DAT` | 67248 to 150784 |
| 50931 | `ROM/162/34.DAT` | 71280 |
| 50938–50939 (2 files) | `ROM/164/78.DAT` to `ROM/164/79.DAT` | 55360 to 129728 |
| 50942 | `ROM/164/82.DAT` | 137792 |
| 50959–50960 (2 files) | `ROM/166/105.DAT` to `ROM/166/110.DAT` | 85280 to 284048 |
| 50992 | `ROM/169/68.DAT` | 38704 |
| 50999 | `ROM/169/98.DAT` | 204400 |
| 51001 | `ROM/169/100.DAT` | 240288 |
| 51006–51011 (6 files) | `ROM/170/15.DAT` to `ROM/170/20.DAT` | 82480 to 147456 |
| 51017–51018 (2 files) | `ROM/173/40.DAT` to `ROM/173/41.DAT` | 96400 to 305184 |
| 51029 | `ROM/173/122.DAT` | 300352 |
| 51033 | `ROM/174/3.DAT` | 169728 |
| 51035 | `ROM/174/5.DAT` | 123088 |
| 51040–51045 (6 files) | `ROM/174/18.DAT` to `ROM/174/41.DAT` | 120064 to 147296 |
| 51048 | `ROM/175/0.DAT` | 139584 |
| 51054 | `ROM/175/79.DAT` | 120176 |
| 51057 | `ROM/175/82.DAT` | 106000 |
| 51066 | `ROM/181/96.DAT` | 67536 |
| 51069 | `ROM/181/108.DAT` | 162976 |
| 51073 | `ROM/181/124.DAT` | 210592 |
| 51078 | `ROM/183/66.DAT` | 337264 |
| 51089 | `ROM/184/124.DAT` | 492256 |
| 51091 | `ROM/184/104.DAT` | 320688 |
| 51096–51097 (2 files) | `ROM/185/31.DAT` to `ROM/185/32.DAT` | 208800 to 244944 |
| 51102 | `ROM/185/33.DAT` | 124512 |
| 51105 | `ROM/185/75.DAT` | 226464 |
| 51108 | `ROM/186/30.DAT` | 136592 |
| 51111–51118 (8 files) | `ROM/186/72.DAT` to `ROM/187/94.DAT` | 121552 to 327664 |
| 51130–51132 (3 files) | `ROM/188/36.DAT` to `ROM/197/115.DAT` | 60016 to 129152 |
| 51134–51136 (3 files) | `ROM/199/97.DAT` to `ROM/302/90.DAT` | 74144 to 122304 |
| 51138 | `ROM6/0/2.DAT` | 211328 |
| 51140 | `ROM6/0/4.DAT` | 165328 |
| 51142–51146 (5 files) | `ROM6/0/6.DAT` to `ROM7/0/0.DAT` | 113360 to 234128 |
| 51148–51151 (4 files) | `ROM7/0/2.DAT` to `ROM7/0/5.DAT` | 83088 to 229840 |
| 51153 | `ROM7/0/62.DAT` | 130976 |
| 51155–51157 (3 files) | `ROM7/0/64.DAT` to `ROM/262/125.DAT` | 90000 to 288800 |
| 51197 | `ROM/123/2.DAT` | 107632 |
| 51200 | `ROM/123/5.DAT` | 37168 |
| 51219 | `ROM/128/65.DAT` | 59728 |
| 51230 | `ROM/128/76.DAT` | 72672 |
| 51232 | `ROM/130/93.DAT` | 24400 |
| 51252 | `ROM3/9/4.DAT` | 601136 |
| 51293 | `ROM3/10/7.DAT` | 104144 |
| 51315 | `ROM/155/37.DAT` | 381296 |
| 51319–51326 (8 files) | `ROM/155/89.DAT` to `ROM/156/5.DAT` | 130416 to 726496 |
| 51341 | `ROM/156/124.DAT` | 334624 |
| 51345 | `ROM/156/127.DAT` | 24688 |
| 51349 | `ROM/157/16.DAT` | 543856 |
| 51368–51379 (12 files) | `ROM/160/2.DAT` to `ROM/160/22.DAT` | 52880 to 100384 |
| 51381 | `ROM/160/52.DAT` | 65248 |
| 51392–51393 (2 files) | `ROM/161/16.DAT` to `ROM/161/17.DAT` | 86720 to 100992 |
| 51408 | `ROM/164/76.DAT` | 199072 |
| 51426 | `ROM/169/87.DAT` | 35200 |
| 51428 | `ROM/169/89.DAT` | 200032 |
| 51432 | `ROM/169/106.DAT` | 95168 |
| 51434–51435 (2 files) | `ROM/170/22.DAT` to `ROM/170/23.DAT` | 8896 to 13872 |
| 51437–51438 (2 files) | `ROM/170/97.DAT` to `ROM/171/14.DAT` | 9024 to 47504 |
| 51503 | `ROM/184/108.DAT` | 153856 |
| 51506–51508 (3 files) | `ROM/184/110.DAT` to `ROM/184/112.DAT` | 157424 to 163456 |
| 51548 | `ROM/259/29.DAT` | 99712 |
| 51639–51641 (3 files) | `ROM/222/84.DAT` to `ROM/222/86.DAT` | 41520 to 104576 |
| 51645–51652 (8 files) | `ROM/75/100.DAT` to `ROM/75/107.DAT` | 88624 to 91328 |
| 51812 | `ROM4/1/117.DAT` | 456608 |
| 51820 | `ROM4/1/125.DAT` | 81536 |
| 52015–52016 (2 files) | `ROM/301/113.DAT` to `ROM/310/36.DAT` | 819968 to 825024 |
| 52091–52092 (2 files) | `ROM/250/63.DAT` to `ROM/259/3.DAT` | 2052704 to 2055872 |
| 52107 | `ROM/262/29.DAT` | 328304 |
| 52129 | `ROM4/12/122.DAT` | 1454672 |
| 52211–52226 (16 files) | `ROM/293/50.DAT` to `ROM/293/65.DAT` | 134880 to 210400 |
| 52310–52312 (3 files) | `ROM/288/71.DAT` to `ROM5/5/88.DAT` | 813696 to 813696 |
| 52353 | `ROM/268/11.DAT` | 4330432 |
| 52363 | `ROM/268/7.DAT` | 278384 |
| 52393–52394 (2 files) | `ROM/277/12.DAT` to `ROM/277/13.DAT` | 327808 to 393088 |
| 52431–52432 (2 files) | `ROM/262/110.DAT` to `ROM/262/111.DAT` | 1202736 to 1206336 |
| 52434–52441 (8 files) | `ROM/259/73.DAT` to `ROM/259/80.DAT` | 94864 to 105472 |
| 52446 | `ROM/258/121.DAT` | 172224 |
| 52470 | `ROM/240/110.DAT` | 75824 |
| 52491 | `ROM/284/14.DAT` | 884192 |
| 52496 | `ROM/286/110.DAT` | 884752 |
| 52500 | `ROM/258/48.DAT` | 1187648 |
| 52511 | `ROM/223/117.DAT` | 420160 |
| 52521–52524 (4 files) | `ROM/207/10.DAT` to `ROM5/9/35.DAT` | 278384 to 1189152 |
| 52534 | `ROM/262/30.DAT` | 393584 |
| 52590 | `ROM/222/16.DAT` | 197152 |
| 52605–52608 (4 files) | `ROM5/8/81.DAT` to `ROM5/8/84.DAT` | 130064 to 166496 |
| 52613–52614 (2 files) | `ROM5/8/89.DAT` to `ROM5/8/90.DAT` | 118128 to 118288 |
| 52631 | `ROM5/8/107.DAT` | 85232 |
| 52634 | `ROM5/8/110.DAT` | 122192 |
| 52643 | `ROM/188/70.DAT` | 553952 |
| 52648 | `ROM6/0/14.DAT` | 486048 |
| 52652 | `ROM6/0/18.DAT` | 76704 |
| 52657 | `ROM7/0/10.DAT` | 655280 |
| 52662 | `ROM/258/122.DAT` | 4032416 |
| 52675–52676 (2 files) | `ROM/245/35.DAT` to `ROM/245/36.DAT` | 353600 to 683712 |
| 52687–52689 (3 files) | `ROM/250/75.DAT` to `ROM/250/77.DAT` | 232576 to 1229824 |
| 52691–52692 (2 files) | `ROM/250/79.DAT` to `ROM/250/80.DAT` | 374064 to 1134624 |
| 52710 | `ROM/263/55.DAT` | 125760 |
| 52720–52721 (2 files) | `ROM/286/103.DAT` to `ROM/372/19.DAT` | 89152 to 89152 |
| 52742 | `ROM/326/27.DAT` | 118048 |
| 52787–52788 (2 files) | `ROM/343/15.DAT` to `ROM/375/109.DAT` | 67072 to 78000 |
| 52795–52797 (3 files) | `ROM9/0/28.DAT` to `ROM9/0/30.DAT` | 844384 to 844384 |
| 52800–52802 (3 files) | `ROM9/0/33.DAT` to `ROM9/0/35.DAT` | 639568 to 640016 |
| 52805–52807 (3 files) | `ROM9/0/38.DAT` to `ROM9/0/40.DAT` | 1440608 to 1443760 |
| 52810–52812 (3 files) | `ROM9/0/43.DAT` to `ROM9/0/45.DAT` | 651696 to 651696 |
| 52826 | `ROM9/0/59.DAT` | 564400 |
| 52835–52836 (2 files) | `ROM9/0/68.DAT` to `ROM9/0/69.DAT` | 414048 to 414048 |
| 52865–52867 (3 files) | `ROM/326/110.DAT` to `ROM9/0/100.DAT` | 868128 to 868400 |
| 52870 | `ROM9/0/103.DAT` | 481648 |
| 52880–52882 (3 files) | `ROM/375/88.DAT` to `ROM/375/90.DAT` | 1368288 to 1368288 |
| 52915–52917 (3 files) | `ROM9/1/20.DAT` to `ROM9/1/22.DAT` | 1835984 to 1836096 |
| 52921 | `ROM9/1/26.DAT` | 42240 |
| 52930–52931 (2 files) | `ROM9/1/35.DAT` to `ROM9/1/36.DAT` | 2184608 to 2184608 |
| 52961 | `ROM/310/114.DAT` | 393264 |
| 52965 | `ROM9/1/70.DAT` | 1752288 |
| 52967 | `ROM9/1/72.DAT` | 1382320 |
| 52969–52970 (2 files) | `ROM9/1/74.DAT` to `ROM9/1/75.DAT` | 1380272 to 1512032 |
| 52973–52974 (2 files) | `ROM9/1/78.DAT` to `ROM9/1/79.DAT` | 1380384 to 2082064 |
| 52989 | `ROM9/1/94.DAT` | 1380176 |
| 52997 | `ROM9/1/102.DAT` | 176864 |
| 53018 | `ROM/311/35.DAT` | 376848 |
| 53020 | `ROM/311/36.DAT` | 600592 |
| 53040 | `ROM9/2/17.DAT` | 559840 |
| 53075 | `ROM9/2/52.DAT` | 122384 |
| 53090 | `ROM9/2/67.DAT` | 116448 |
| 53100 | `ROM9/2/77.DAT` | 59584 |
| 53109–53110 (2 files) | `ROM9/2/86.DAT` to `ROM9/2/87.DAT` | 69088 to 71360 |
| 53118–53120 (3 files) | `ROM9/2/95.DAT` to `ROM9/2/97.DAT` | 122240 to 191936 |
| 53128 | `ROM9/2/105.DAT` | 136544 |
| 53145–53160 (16 files) | `ROM/289/56.DAT` to `ROM/289/71.DAT` | 150144 to 224160 |
| 53174 | `ROM/306/68.DAT` | 800016 |
| 53207 | `ROM/314/104.DAT` | 222176 |
| 53227–53228 (2 files) | `ROM/335/84.DAT` to `ROM/335/85.DAT` | 978672 to 1679344 |
| 53233 | `ROM/343/16.DAT` | 1678560 |
| 53242 | `ROM/349/12.DAT` | 813696 |
| 53246–53248 (3 files) | `ROM/353/110.DAT` to `ROM/353/112.DAT` | 393600 to 482080 |
| 53251 | `ROM/353/121.DAT` | 222176 |
| 55295–55296 (2 files) | `ROM/169/11.DAT` to `ROM/372/29.DAT` | 135600 to 135600 |
| 55329–55330 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55363–55364 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55397–55398 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55431–55432 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 56585 | `ROM/16/41.DAT` | 34048 |
| 56587 | `ROM/169/107.DAT` | 84080 |
| 56590 | `ROM/204/2.DAT` | 110208 |
| 56593–56597 (5 files) | `ROM/263/43.DAT` to `ROM/282/2.DAT` | 47392 to 254864 |
| 56599–56601 (3 files) | `ROM/307/113.DAT` to `ROM/309/19.DAT` | 60064 to 145168 |
| 56603–56604 (2 files) | `ROM/317/127.DAT` to `ROM/333/36.DAT` | 41440 to 216432 |
| 56606 | `ROM/349/90.DAT` | 34704 |
| 56614 | `ROM/371/13.DAT` | 50272 |
| 56696 | `ROM/173/46.DAT` | 96320 |
| 56699–56700 (2 files) | `ROM/173/55.DAT` to `ROM/173/56.DAT` | 198960 to 260080 |
| 56705–56706 (2 files) | `ROM/175/58.DAT` to `ROM/175/83.DAT` | 61328 to 163248 |
| 56709 | `ROM/181/49.DAT` | 6032 |
| 56723 | `ROM/181/126.DAT` | 98560 |
| 56745 | `ROM/184/31.DAT` | 211632 |
| 56750 | `ROM/184/49.DAT` | 117952 |
| 56755–56762 (8 files) | `ROM/185/22.DAT` to `ROM/186/38.DAT` | 42272 to 370688 |
| 56765–56766 (2 files) | `ROM/186/42.DAT` to `ROM/186/43.DAT` | 52240 to 91520 |
| 56771–56775 (5 files) | `ROM/186/48.DAT` to `ROM/186/74.DAT` | 17904 to 320880 |
| 56777–56778 (2 files) | `ROM/186/76.DAT` to `ROM/186/77.DAT` | 68576 to 128576 |
| 56781 | `ROM/186/106.DAT` | 87248 |
| 56783–56788 (6 files) | `ROM/187/23.DAT` to `ROM/187/34.DAT` | 42240 to 175664 |
| 56790 | `ROM/187/41.DAT` | 73040 |
| 56792 | `ROM/187/50.DAT` | 112992 |
| 56794 | `ROM/187/57.DAT` | 54224 |
| 56796 | `ROM/187/93.DAT` | 90480 |
| 56799 | `ROM/187/98.DAT` | 53824 |
| 56801 | `ROM/187/100.DAT` | 127088 |
| 56807 | `ROM/187/111.DAT` | 233456 |
| 56810–56815 (6 files) | `ROM/188/18.DAT` to `ROM/188/30.DAT` | 49424 to 309760 |
| 56820–56823 (4 files) | `ROM/188/35.DAT` to `ROM/188/58.DAT` | 37376 to 373840 |
| 56826–56828 (3 files) | `ROM/188/61.DAT` to `ROM/188/63.DAT` | 9776 to 270768 |
| 56832–56838 (7 files) | `ROM/189/41.DAT` to `ROM/196/104.DAT` | 28912 to 281392 |
| 56840–56841 (2 files) | `ROM/197/0.DAT` to `ROM/197/1.DAT` | 217200 to 385728 |
| 56846 | `ROM/197/72.DAT` | 221696 |
| 56848 | `ROM/198/106.DAT` | 167632 |
| 56850 | `ROM/199/98.DAT` | 470064 |
| 56852–56855 (4 files) | `ROM/200/127.DAT` to `ROM/201/56.DAT` | 171488 to 335120 |
| 56860 | `ROM/201/61.DAT` | 182480 |
| 56864 | `ROM/201/65.DAT` | 8608 |
| 56866–56867 (2 files) | `ROM/201/67.DAT` to `ROM/201/68.DAT` | 287744 to 325824 |
| 56870 | `ROM/201/71.DAT` | 319648 |
| 56872–56873 (2 files) | `ROM/201/73.DAT` to `ROM/201/74.DAT` | 100576 to 310816 |
| 56880–56881 (2 files) | `ROM/211/13.DAT` to `ROM/211/14.DAT` | 387568 to 1349488 |
| 56883–56884 (2 files) | `ROM/211/15.DAT` to `ROM/211/17.DAT` | 78912 to 118096 |
| 56887 | `ROM/211/27.DAT` | 95664 |
| 56889–56890 (2 files) | `ROM/211/33.DAT` to `ROM/211/38.DAT` | 266048 to 395824 |
| 56895–56901 (7 files) | `ROM/211/113.DAT` to `ROM/211/119.DAT` | 9200 to 150000 |
| 56903 | `ROM/211/121.DAT` | 328192 |
| 56905 | `ROM/211/123.DAT` | 54320 |
| 56917–56918 (2 files) | `ROM/213/26.DAT` to `ROM/213/29.DAT` | 16096 to 403664 |
| 56920 | `ROM/213/31.DAT` | 212256 |
| 56922–56923 (2 files) | `ROM/213/34.DAT` to `ROM/213/89.DAT` | 176704 to 734272 |
| 56929 | `ROM/214/11.DAT` | 175264 |
| 56933 | `ROM/214/17.DAT` | 80400 |
| 56936 | `ROM/214/55.DAT` | 324544 |
| 56938–56939 (2 files) | `ROM/214/57.DAT` to `ROM/214/58.DAT` | 74352 to 115168 |
| 58041–58054 (14 files) | `ROM/191/54.DAT` to `ROM/191/67.DAT` | 171872 to 271664 |
| 58065–58087 (23 files) | `ROM/191/77.DAT` to `ROM/268/37.DAT` | 157520 to 286176 |
| 58425–58438 (14 files) | `ROM/192/2.DAT` to `ROM/192/15.DAT` | 177760 to 259152 |
| 58449–58471 (23 files) | `ROM/192/25.DAT` to `ROM/268/38.DAT` | 161488 to 274384 |
| 58809–58822 (14 files) | `ROM/192/78.DAT` to `ROM/192/91.DAT` | 187648 to 275120 |
| 58833–58855 (23 files) | `ROM/192/101.DAT` to `ROM/268/39.DAT` | 158032 to 289632 |
| 59193–59206 (14 files) | `ROM/193/26.DAT` to `ROM/193/39.DAT` | 182272 to 266000 |
| 59217–59239 (23 files) | `ROM/193/49.DAT` to `ROM/268/40.DAT` | 162064 to 280512 |
| 59577–59590 (14 files) | `ROM/193/102.DAT` to `ROM/193/115.DAT` | 171024 to 253040 |
| 59601–59623 (23 files) | `ROM/193/125.DAT` to `ROM/268/41.DAT` | 144272 to 267552 |
| 59961–59974 (14 files) | `ROM/194/50.DAT` to `ROM/194/63.DAT` | 210256 to 285136 |
| 59985–60007 (23 files) | `ROM/194/74.DAT` to `ROM/268/42.DAT` | 167456 to 299648 |
| 60345–60358 (14 files) | `ROM/195/4.DAT` to `ROM/195/17.DAT` | 190208 to 278368 |
| 60369–60391 (23 files) | `ROM/195/27.DAT` to `ROM/268/43.DAT` | 162224 to 292880 |
| 60730–60750 (21 files) | `ROM/272/91.DAT` to `ROM5/9/55.DAT` | 81056 to 239568 |
| 60752 | `ROM5/9/57.DAT` | 101072 |
| 60757–60773 (17 files) | `ROM5/9/33.DAT` to `ROM/207/26.DAT` | 33216 to 192704 |
| 60779–60782 (4 files) | `ROM/195/100.DAT` to `ROM/302/92.DAT` | 74464 to 260544 |
| 60785–60792 (8 files) | `ROM/302/95.DAT` to `ROM/189/16.DAT` | 46128 to 173904 |
| 60794 | `ROM/189/18.DAT` | 152544 |
| 60796–60800 (5 files) | `ROM/189/42.DAT` to `ROM/196/20.DAT` | 39008 to 185984 |
| 60802 | `ROM/196/22.DAT` | 102032 |
| 60806–60809 (4 files) | `ROM/196/60.DAT` to `ROM/200/120.DAT` | 54672 to 220160 |
| 60811–60815 (5 files) | `ROM/197/116.DAT` to `ROM/197/120.DAT` | 158144 to 168512 |
| 60817–60824 (8 files) | `ROM/197/122.DAT` to `ROM/198/43.DAT` | 85568 to 210816 |
| 60830 | `ROM/204/61.DAT` | 183888 |
| 60832–60837 (6 files) | `ROM/211/19.DAT` to `ROM/211/34.DAT` | 50416 to 477920 |
| 60843–60845 (3 files) | `ROM/213/32.DAT` to `ROM/213/97.DAT` | 174672 to 248976 |
| 60847–60849 (3 files) | `ROM/213/99.DAT` to `ROM/214/7.DAT` | 87072 to 185984 |
| 60851 | `ROM/214/10.DAT` | 150320 |
| 60853–60857 (5 files) | `ROM/216/86.DAT` to `ROM/216/124.DAT` | 103744 to 401424 |
| 60859–60872 (14 files) | `ROM/216/126.DAT` to `ROM/220/39.DAT` | 38496 to 212976 |
| 60874–60892 (19 files) | `ROM/220/46.DAT` to `ROM/222/127.DAT` | 28176 to 328160 |
| 60894–60896 (3 files) | `ROM/223/1.DAT` to `ROM/223/3.DAT` | 150624 to 275120 |
| 60904–60906 (3 files) | `ROM/223/59.DAT` to `ROM/223/83.DAT` | 244464 to 285152 |
| 60908–60936 (29 files) | `ROM/223/111.DAT` to `ROM/231/76.DAT` | 23888 to 437616 |
| 60938–60940 (3 files) | `ROM/238/60.DAT` to `ROM/238/53.DAT` | 130992 to 357744 |
| 60942 | `ROM/238/61.DAT` | 309488 |
| 60944–60945 (2 files) | `ROM/238/54.DAT` to `ROM/238/62.DAT` | 243120 to 263552 |
| 60948–60954 (7 files) | `ROM/239/20.DAT` to `ROM/239/53.DAT` | 199440 to 313264 |
| 60957–60961 (5 files) | `ROM/238/63.DAT` to `ROM/238/67.DAT` | 43632 to 407568 |
| 60963–60965 (3 files) | `ROM/238/69.DAT` to `ROM/238/71.DAT` | 109392 to 163920 |
| 60967–60973 (7 files) | `ROM/238/92.DAT` to `ROM/239/56.DAT` | 87952 to 251520 |
| 60975–60980 (6 files) | `ROM/241/95.DAT` to `ROM/241/100.DAT` | 172224 to 353072 |
| 60983 | `ROM/241/103.DAT` | 113168 |
| 60985–60990 (6 files) | `ROM/241/105.DAT` to `ROM/241/110.DAT` | 88624 to 205920 |
| 60996–60998 (3 files) | `ROM/243/112.DAT` to `ROM/243/114.DAT` | 155680 to 318416 |
| 61002–61021 (20 files) | `ROM/246/73.DAT` to `ROM/254/73.DAT` | 24608 to 488016 |
| 61023 | `ROM/254/118.DAT` | 197792 |
| 61027–61035 (9 files) | `ROM/254/122.DAT` to `ROM/261/49.DAT` | 37392 to 264992 |
| 61039–61041 (3 files) | `ROM/261/58.DAT` to `ROM/262/2.DAT` | 423936 to 615920 |
| 61043–61049 (7 files) | `ROM/261/59.DAT` to `ROM/261/120.DAT` | 293328 to 829312 |
| 61051–61052 (2 files) | `ROM/261/64.DAT` to `ROM/261/65.DAT` | 185872 to 201280 |
| 61061–61065 (5 files) | `ROM/262/31.DAT` to `ROM/262/47.DAT` | 215344 to 639184 |
| 61073–61078 (6 files) | `ROM/262/32.DAT` to `ROM/262/108.DAT` | 86544 to 577008 |
| 61081–61089 (9 files) | `ROM/262/127.DAT` to `ROM/262/124.DAT` | 68256 to 245360 |
| 61093–61095 (3 files) | `ROM/263/115.DAT` to `ROM/263/116.DAT` | 262128 to 275808 |
| 61097–61104 (8 files) | `ROM/263/117.DAT` to `ROM/264/18.DAT` | 34160 to 309808 |
| 61106–61114 (9 files) | `ROM/265/17.DAT` to `ROM/265/24.DAT` | 55168 to 389728 |
| 61118–61130 (13 files) | `ROM/267/2.DAT` to `ROM/267/9.DAT` | 80144 to 373488 |
| 61133 | `ROM/267/12.DAT` | 69728 |
| 61135–61138 (4 files) | `ROM/267/95.DAT` to `ROM/267/71.DAT` | 44928 to 204512 |
| 61140–61142 (3 files) | `ROM/267/59.DAT` to `ROM/267/74.DAT` | 55344 to 81760 |
| 61144 | `ROM/267/96.DAT` | 211040 |
| 61146–61155 (10 files) | `ROM/268/45.DAT` to `ROM/272/100.DAT` | 123712 to 320864 |
| 61162 | `ROM/272/104.DAT` | 447696 |
| 61164–61167 (4 files) | `ROM/272/114.DAT` to `ROM/272/107.DAT` | 312288 to 509104 |
| 61174–61184 (11 files) | `ROM/278/119.DAT` to `ROM/272/116.DAT` | 168352 to 383664 |
| 61187–61189 (3 files) | `ROM/273/68.DAT` to `ROM/279/1.DAT` | 101760 to 246528 |
| 61191–61206 (16 files) | `ROM/277/15.DAT` to `ROM/277/21.DAT` | 26704 to 724768 |
| 61208–61211 (4 files) | `ROM/277/23.DAT` to `ROM/277/41.DAT` | 190048 to 362912 |
| 61213–61216 (4 files) | `ROM/277/43.DAT` to `ROM/279/6.DAT` | 186464 to 362976 |
| 61219–61220 (2 files) | `ROM/279/108.DAT` to `ROM/279/7.DAT` | 212528 to 231648 |
| 61222–61223 (2 files) | `ROM/286/113.DAT` to `ROM/286/114.DAT` | 188688 to 376144 |
| 61225–61226 (2 files) | `ROM/286/116.DAT` to `ROM/286/117.DAT` | 278000 to 435584 |
| 61228–61229 (2 files) | `ROM/286/119.DAT` to `ROM/286/120.DAT` | 169712 to 240368 |
| 61233 | `ROM/286/11.DAT` | 217392 |
| 61451–61453 (3 files) | `ROM/199/75.DAT` to `ROM/200/124.DAT` | 202576 to 233104 |
| 61455–61458 (4 files) | `ROM/238/73.DAT` to `ROM/335/69.DAT` | 141744 to 348768 |
| 61499–61500 (2 files) | `ROM/199/78.DAT` to `ROM/204/20.DAT` | 54672 to 233088 |
| 61502–61511 (10 files) | `ROM/226/17.DAT` to `ROM/326/81.DAT` | 199024 to 420272 |
| 61547–61549 (3 files) | `ROM/199/37.DAT` to `ROM/204/26.DAT` | 167520 to 250464 |
| 61552–61555 (4 files) | `ROM/239/90.DAT` to `ROM/357/33.DAT` | 172192 to 235584 |
| 61595–61597 (3 files) | `ROM/202/39.DAT` to `ROM/204/33.DAT` | 154736 to 280368 |
| 61643–61647 (5 files) | `ROM/199/88.DAT` to `ROM/247/23.DAT` | 132272 to 281216 |
| 61649–61652 (4 files) | `ROM/298/53.DAT` to `ROM/357/34.DAT` | 218032 to 409344 |
| 61691–61696 (6 files) | `ROM/199/109.DAT` to `ROM/357/35.DAT` | 216800 to 453232 |
| 61739–61745 (7 files) | `ROM/199/79.DAT` to `ROM/357/36.DAT` | 126144 to 415968 |
| 62846–62848 (3 files) | `ROM/267/80.DAT` to `ROM/267/82.DAT` | 75712 to 100448 |
| 62879 | `ROM/282/4.DAT` | 86288 |
| 62903–62904 (2 files) | `ROM/264/7.DAT` to `ROM/267/29.DAT` | 114304 to 187248 |
| 62927 | `ROM/327/121.DAT` | 50320 |
| 63667–63668 (2 files) | `ROM/266/74.DAT` to `ROM/266/90.DAT` | 20320 to 39680 |
| 63670 | `ROM/267/30.DAT` | 32384 |
| 63674 | `ROM/270/56.DAT` | 30080 |
| 63721–63722 (2 files) | `ROM/279/17.DAT` to `ROM/279/109.DAT` | 30560 to 39872 |
| 63724 | `ROM/286/19.DAT` | 36192 |
| 63726–63727 (2 files) | `ROM/280/52.DAT` to `ROM/280/53.DAT` | 21968 to 30416 |
| 63733–63734 (2 files) | `ROM/288/1.DAT` to `ROM/288/2.DAT` | 38944 to 75968 |
| 64115–64116 (2 files) | `ROM/266/75.DAT` to `ROM/266/91.DAT` | 20320 to 39680 |
| 64118 | `ROM/267/32.DAT` | 32384 |
| 64122 | `ROM/270/57.DAT` | 30080 |
| 64169–64170 (2 files) | `ROM/279/26.DAT` to `ROM/279/110.DAT` | 30560 to 39872 |
| 64172 | `ROM/286/25.DAT` | 36192 |
| 64174–64175 (2 files) | `ROM/280/54.DAT` to `ROM/280/55.DAT` | 21968 to 30416 |
| 64181–64182 (2 files) | `ROM/288/3.DAT` to `ROM/288/4.DAT` | 38944 to 75968 |
| 64563–64564 (2 files) | `ROM/266/76.DAT` to `ROM/266/92.DAT` | 20320 to 39680 |
| 64566 | `ROM/267/34.DAT` | 32384 |
| 64570 | `ROM/270/58.DAT` | 30080 |
| 64617–64618 (2 files) | `ROM/279/35.DAT` to `ROM/279/111.DAT` | 30560 to 39872 |
| 64620 | `ROM/286/31.DAT` | 36192 |
| 64622–64623 (2 files) | `ROM/280/56.DAT` to `ROM/280/57.DAT` | 21968 to 30416 |
| 64629–64630 (2 files) | `ROM/288/5.DAT` to `ROM/288/6.DAT` | 38944 to 75968 |
| 65011–65012 (2 files) | `ROM/266/77.DAT` to `ROM/266/93.DAT` | 20320 to 39680 |
| 65014 | `ROM/267/36.DAT` | 32384 |
| 65018 | `ROM/270/59.DAT` | 30080 |
| 65065–65066 (2 files) | `ROM/279/44.DAT` to `ROM/279/112.DAT` | 30560 to 39872 |
| 65068 | `ROM/286/37.DAT` | 36192 |
| 65070–65071 (2 files) | `ROM/280/58.DAT` to `ROM/280/59.DAT` | 21968 to 30416 |
| 65077–65078 (2 files) | `ROM/288/7.DAT` to `ROM/288/8.DAT` | 38944 to 75968 |
| 65459–65460 (2 files) | `ROM/266/78.DAT` to `ROM/266/94.DAT` | 20320 to 39680 |
| 65462 | `ROM/267/38.DAT` | 32384 |
| 65466 | `ROM/270/60.DAT` | 30080 |
| 65513–65514 (2 files) | `ROM/279/53.DAT` to `ROM/279/113.DAT` | 30560 to 39872 |
| 65516 | `ROM/286/45.DAT` | 36192 |
| 65518–65519 (2 files) | `ROM/280/60.DAT` to `ROM/280/61.DAT` | 21968 to 30416 |
| 65525–65526 (2 files) | `ROM/288/9.DAT` to `ROM/288/10.DAT` | 38944 to 75968 |
| 65907–65908 (2 files) | `ROM/266/79.DAT` to `ROM/266/95.DAT` | 20208 to 39680 |
| 65910 | `ROM/267/40.DAT` | 32384 |
| 65914 | `ROM/270/61.DAT` | 30080 |
| 65961–65962 (2 files) | `ROM/279/62.DAT` to `ROM/279/114.DAT` | 30560 to 39872 |
| 65964 | `ROM/286/51.DAT` | 36192 |
| 65966–65967 (2 files) | `ROM/280/62.DAT` to `ROM/280/63.DAT` | 21968 to 30416 |
| 65973–65974 (2 files) | `ROM/288/11.DAT` to `ROM/288/12.DAT` | 38944 to 75968 |
| 66355–66356 (2 files) | `ROM/266/80.DAT` to `ROM/266/96.DAT` | 20320 to 39680 |
| 66358 | `ROM/267/42.DAT` | 32384 |
| 66362 | `ROM/270/62.DAT` | 30080 |
| 66409–66410 (2 files) | `ROM/279/71.DAT` to `ROM/279/115.DAT` | 30560 to 39872 |
| 66412 | `ROM/286/57.DAT` | 36192 |
| 66414–66415 (2 files) | `ROM/280/64.DAT` to `ROM/280/65.DAT` | 21968 to 30416 |
| 66421–66422 (2 files) | `ROM/288/13.DAT` to `ROM/288/14.DAT` | 38944 to 75968 |
| 66483 | `ROM/266/81.DAT` | 39680 |
| 66486 | `ROM/267/44.DAT` | 32384 |
| 66538 | `ROM/279/116.DAT` | 30576 |
| 66540 | `ROM/286/59.DAT` | 36656 |
| 66542 | `ROM/280/66.DAT` | 21968 |
| 66611 | `ROM/266/82.DAT` | 39680 |
| 66614 | `ROM/267/46.DAT` | 32384 |
| 66666 | `ROM/279/117.DAT` | 30576 |
| 66668 | `ROM/286/61.DAT` | 36656 |
| 66670 | `ROM/280/67.DAT` | 21968 |
| 66739 | `ROM/266/83.DAT` | 39680 |
| 66742 | `ROM/267/48.DAT` | 32384 |
| 66794 | `ROM/279/118.DAT` | 30576 |
| 66796 | `ROM/286/63.DAT` | 36656 |
| 66798 | `ROM/280/68.DAT` | 21968 |
| 66867 | `ROM/266/84.DAT` | 39680 |
| 66870 | `ROM/267/50.DAT` | 32384 |
| 66922 | `ROM/279/119.DAT` | 30576 |
| 66924 | `ROM/286/65.DAT` | 36656 |
| 66926 | `ROM/280/69.DAT` | 21968 |
| 66995 | `ROM/266/85.DAT` | 39680 |
| 66998 | `ROM/267/52.DAT` | 32384 |
| 67050 | `ROM/279/120.DAT` | 30576 |
| 67052 | `ROM/286/67.DAT` | 36656 |
| 67054 | `ROM/280/70.DAT` | 21968 |
| 67123 | `ROM/266/86.DAT` | 39680 |
| 67126 | `ROM/267/54.DAT` | 32384 |
| 67178 | `ROM/279/121.DAT` | 30576 |
| 67180 | `ROM/286/69.DAT` | 36656 |
| 67182 | `ROM/280/71.DAT` | 21968 |
| 67251 | `ROM/266/87.DAT` | 39680 |
| 67254 | `ROM/267/56.DAT` | 32272 |
| 67306 | `ROM/279/122.DAT` | 30576 |
| 67308 | `ROM/286/71.DAT` | 36656 |
| 67310 | `ROM/280/72.DAT` | 21968 |
| 67357–67359 (3 files) | `ROM/214/60.DAT` to `ROM/215/12.DAT` | 72240 to 157376 |
| 67361–67363 (3 files) | `ROM/215/14.DAT` to `ROM/215/16.DAT` | 8000 to 29824 |
| 67365 | `ROM/215/18.DAT` | 17200 |
| 67367–67369 (3 files) | `ROM/215/104.DAT` to `ROM/215/106.DAT` | 12000 to 325744 |
| 67371–67372 (2 files) | `ROM/215/109.DAT` to `ROM/215/124.DAT` | 33584 to 207600 |
| 67381 | `ROM/217/27.DAT` | 61088 |
| 67383 | `ROM/217/29.DAT` | 77984 |
| 67386–67387 (2 files) | `ROM/217/57.DAT` to `ROM/217/58.DAT` | 127920 to 212976 |
| 67389–67391 (3 files) | `ROM/217/61.DAT` to `ROM/217/63.DAT` | 126000 to 182400 |
| 67394–67400 (7 files) | `ROM/217/66.DAT` to `ROM/218/101.DAT` | 17216 to 581968 |
| 67404–67407 (4 files) | `ROM/218/119.DAT` to `ROM/218/122.DAT` | 9856 to 177440 |
| 67409 | `ROM/219/9.DAT` | 11296 |
| 67411–67413 (3 files) | `ROM/219/47.DAT` to `ROM/219/49.DAT` | 25472 to 79216 |
| 67418–67419 (2 files) | `ROM/219/55.DAT` to `ROM/219/57.DAT` | 56496 to 159584 |
| 67422–67423 (2 files) | `ROM/219/89.DAT` to `ROM/219/90.DAT` | 15952 to 50976 |
| 67425 | `ROM/219/102.DAT` | 54368 |
| 67427 | `ROM/219/104.DAT` | 147776 |
| 67429–67430 (2 files) | `ROM/219/106.DAT` to `ROM/219/107.DAT` | 54128 to 62704 |
| 67432–67434 (3 files) | `ROM/219/109.DAT` to `ROM/219/111.DAT` | 71008 to 142976 |
| 67436–67438 (3 files) | `ROM6/0/91.DAT` to `ROM6/0/93.DAT` | 163296 to 319760 |
| 67440–67444 (5 files) | `ROM6/0/95.DAT` to `ROM6/0/99.DAT` | 263952 to 526192 |
| 67451–67452 (2 files) | `ROM/220/61.DAT` to `ROM/221/81.DAT` | 41456 to 368464 |
| 67454–67457 (4 files) | `ROM/221/99.DAT` to `ROM/221/102.DAT` | 78256 to 191904 |
| 67459 | `ROM/221/104.DAT` | 155600 |
| 67462 | `ROM/222/0.DAT` | 174240 |
| 67467–67468 (2 files) | `ROM/222/15.DAT` to `ROM/222/21.DAT` | 14768 to 58384 |
| 67472 | `ROM/222/32.DAT` | 243520 |
| 67474 | `ROM/222/35.DAT` | 13296 |
| 67476 | `ROM/222/37.DAT` | 68448 |
| 67479–67483 (5 files) | `ROM7/0/43.DAT` to `ROM7/0/47.DAT` | 193552 to 290816 |
| 67487 | `ROM7/0/51.DAT` | 503664 |
| 67489–67491 (3 files) | `ROM7/0/53.DAT` to `ROM7/0/55.DAT` | 70784 to 232864 |
| 67493–67494 (2 files) | `ROM7/0/57.DAT` to `ROM7/0/58.DAT` | 68528 to 318016 |
| 67498 | `ROM7/0/65.DAT` | 109088 |
| 67501 | `ROM/223/108.DAT` | 402208 |
| 67503–67506 (4 files) | `ROM/224/21.DAT` to `ROM/224/33.DAT` | 22704 to 282016 |
| 67509 | `ROM/224/36.DAT` | 68416 |
| 67514 | `ROM/224/63.DAT` | 90000 |
| 67516–67519 (4 files) | `ROM/224/65.DAT` to `ROM/224/68.DAT` | 30720 to 298816 |
| 67521 | `ROM/224/70.DAT` | 87104 |
| 67525 | `ROM/224/74.DAT` | 66112 |
| 67527–67529 (3 files) | `ROM/224/76.DAT` to `ROM/224/78.DAT` | 22512 to 253232 |
| 67532–67534 (3 files) | `ROM/224/81.DAT` to `ROM/224/83.DAT` | 120064 to 242112 |
| 67536–67537 (2 files) | `ROM8/0/25.DAT` to `ROM8/0/26.DAT` | 80496 to 333408 |
| 67543–67545 (3 files) | `ROM8/0/32.DAT` to `ROM8/0/34.DAT` | 143120 to 260448 |
| 67547–67549 (3 files) | `ROM8/0/36.DAT` to `ROM8/0/38.DAT` | 221264 to 352304 |
| 67551 | `ROM8/0/40.DAT` | 67536 |
| 67553–67555 (3 files) | `ROM8/0/42.DAT` to `ROM8/0/44.DAT` | 67536 to 283296 |
| 67565 | `ROM/225/127.DAT` | 79360 |
| 67569 | `ROM/230/30.DAT` | 280112 |
| 67574–67576 (3 files) | `ROM/230/103.DAT` to `ROM/231/48.DAT` | 15760 to 139200 |
| 67579–67583 (5 files) | `ROM/231/51.DAT` to `ROM/231/66.DAT` | 14096 to 178080 |
| 67585–67588 (4 files) | `ROM/234/114.DAT` to `ROM/234/117.DAT` | 80160 to 234080 |
| 67591 | `ROM/234/120.DAT` | 546480 |
| 67595–67602 (8 files) | `ROM/234/124.DAT` to `ROM/238/40.DAT` | 23376 to 966960 |
| 67604–67605 (2 files) | `ROM/238/42.DAT` to `ROM/238/43.DAT` | 790240 to 1118496 |
| 67607 | `ROM/238/45.DAT` | 212944 |
| 67609–67610 (2 files) | `ROM/239/36.DAT` to `ROM/239/63.DAT` | 22304 to 364640 |
| 70436–70438 (3 files) | `ROM/239/67.DAT` to `ROM/239/84.DAT` | 19936 to 138224 |
| 70446–70447 (2 files) | `ROM/239/99.DAT` to `ROM/240/83.DAT` | 22384 to 108720 |
| 70452 | `ROM/239/105.DAT` | 223904 |
| 70455–70462 (8 files) | `ROM/239/108.DAT` to `ROM/239/115.DAT` | 30512 to 216688 |
| 70464–70468 (5 files) | `ROM/239/117.DAT` to `ROM/239/121.DAT` | 47904 to 396400 |
| 70471–70472 (2 files) | `ROM/239/124.DAT` to `ROM/239/125.DAT` | 202224 to 364416 |
| 70475–70483 (9 files) | `ROM/246/123.DAT` to `ROM/250/20.DAT` | 19552 to 345376 |
| 70485 | `ROM/250/22.DAT` | 24256 |
| 70487 | `ROM/250/24.DAT` | 108400 |
| 70489–70494 (6 files) | `ROM/250/26.DAT` to `ROM/250/31.DAT` | 61248 to 398576 |
| 70496–70500 (5 files) | `ROM/250/33.DAT` to `ROM/250/37.DAT` | 66512 to 330272 |
| 70504 | `ROM/250/41.DAT` | 159360 |
| 70509–70510 (2 files) | `ROM/250/46.DAT` to `ROM/250/47.DAT` | 40320 to 196528 |
| 70512–70513 (2 files) | `ROM/250/49.DAT` to `ROM/250/50.DAT` | 204976 to 249488 |
| 70516–70520 (5 files) | `ROM/250/53.DAT` to `ROM/258/33.DAT` | 46432 to 631120 |
| 70523–70531 (9 files) | `ROM/258/36.DAT` to `ROM/261/42.DAT` | 11888 to 130400 |
| 70533–70534 (2 files) | `ROM/262/17.DAT` to `ROM/262/18.DAT` | 57888 to 79456 |
| 70536 | `ROM/262/20.DAT` | 19184 |
| 70539–70540 (2 files) | `ROM/262/75.DAT` to `ROM/262/76.DAT` | 15760 to 172464 |
| 70546 | `ROM/262/82.DAT` | 288592 |
| 70549 | `ROM/262/85.DAT` | 126976 |
| 70553 | `ROM/262/89.DAT` | 30544 |
| 70558–70563 (6 files) | `ROM/265/21.DAT` to `ROM/280/4.DAT` | 62672 to 390688 |
| 70565 | `ROM9/3/99.DAT` | 45072 |
| 70567–70578 (12 files) | `ROM9/3/101.DAT` to `ROM/292/99.DAT` | 116416 to 444000 |
| 70582 | `ROM/302/13.DAT` | 114448 |
| 70584–70588 (5 files) | `ROM/302/81.DAT` to `ROM/302/106.DAT` | 28720 to 159248 |
| 70590–70592 (3 files) | `ROM/302/119.DAT` to `ROM/303/14.DAT` | 12704 to 156272 |
| 70594–70599 (6 files) | `ROM/304/95.DAT` to `ROM/306/48.DAT` | 10096 to 259328 |
| 70601–70603 (3 files) | `ROM/307/89.DAT` to `ROM/307/92.DAT` | 7152 to 135456 |
| 70606–70607 (2 files) | `ROM/307/95.DAT` to `ROM/307/96.DAT` | 12208 to 110160 |
| 70610–70611 (2 files) | `ROM/310/120.DAT` to `ROM/311/30.DAT` | 81472 to 98048 |
| 70614 | `ROM/311/31.DAT` | 81648 |
| 70617–70618 (2 files) | `ROM/311/64.DAT` to `ROM/311/65.DAT` | 50624 to 99168 |
| 70620–70624 (5 files) | `ROM/311/67.DAT` to `ROM/311/71.DAT` | 10592 to 108736 |
| 70627 | `ROM/311/102.DAT` | 168880 |
| 70634–70635 (2 files) | `ROM/312/10.DAT` to `ROM/312/11.DAT` | 27776 to 141536 |
| 70638–70640 (3 files) | `ROM/315/47.DAT` to `ROM/316/61.DAT` | 8944 to 91408 |
| 70642–70644 (3 files) | `ROM/316/63.DAT` to `ROM/316/72.DAT` | 63648 to 260720 |
| 70646–70651 (6 files) | `ROM/316/84.DAT` to `ROM/316/90.DAT` | 21520 to 117376 |
| 70653–70654 (2 files) | `ROM/316/91.DAT` to `ROM/316/93.DAT` | 133840 to 159680 |
| 70657 | `ROM/316/117.DAT` | 110592 |
| 70659–70661 (3 files) | `ROM/316/121.DAT` to `ROM/316/123.DAT` | 33760 to 143856 |
| 70663–70664 (2 files) | `ROM/316/125.DAT` to `ROM/316/126.DAT` | 37232 to 108896 |
| 70666–70672 (7 files) | `ROM/317/0.DAT` to `ROM/318/54.DAT` | 11904 to 272720 |
| 70677 | `ROM/320/65.DAT` | 62096 |
| 70682 | `ROM/320/70.DAT` | 43056 |
| 70684–70688 (5 files) | `ROM/320/72.DAT` to `ROM/320/76.DAT` | 6304 to 208432 |
| 70694 | `ROM/320/21.DAT` | 134144 |
| 70697–70702 (6 files) | `ROM/320/24.DAT` to `ROM/320/60.DAT` | 22416 to 255968 |
| 70704–70709 (6 files) | `ROM/322/2.DAT` to `ROM/322/110.DAT` | 8992 to 609712 |
| 70712–70716 (5 files) | `ROM/322/113.DAT` to `ROM/322/117.DAT` | 71680 to 111472 |
| 70718–70720 (3 files) | `ROM/322/119.DAT` to `ROM/322/123.DAT` | 25824 to 265536 |
| 70722–70724 (3 files) | `ROM/322/126.DAT` to `ROM/323/0.DAT` | 45264 to 306032 |
| 70727–70731 (5 files) | `ROM/323/3.DAT` to `ROM/323/6.DAT` | 13824 to 183312 |
| 70735–70736 (2 files) | `ROM/323/11.DAT` to `ROM/323/12.DAT` | 62384 to 173072 |
| 70739–70746 (8 files) | `ROM/323/15.DAT` to `ROM/323/61.DAT` | 12144 to 437648 |
| 70748–70751 (4 files) | `ROM/323/63.DAT` to `ROM/323/65.DAT` | 41840 to 148224 |
| 70753–70754 (2 files) | `ROM/323/67.DAT` to `ROM/323/68.DAT` | 22960 to 42304 |
| 70756–70758 (3 files) | `ROM/323/70.DAT` to `ROM/323/72.DAT` | 35888 to 680304 |
| 70760–70763 (4 files) | `ROM/323/74.DAT` to `ROM/323/77.DAT` | 84496 to 173840 |
| 70765–70768 (4 files) | `ROM/323/81.DAT` to `ROM/323/84.DAT` | 62752 to 291344 |
| 70770–70773 (4 files) | `ROM/323/86.DAT` to `ROM/323/89.DAT` | 51376 to 254688 |
| 70775–70778 (4 files) | `ROM/324/44.DAT` to `ROM/324/47.DAT` | 174176 to 490320 |
| 70780–70786 (7 files) | `ROM/324/49.DAT` to `ROM/325/117.DAT` | 22256 to 239600 |
| 70789–70790 (2 files) | `ROM/333/9.DAT` to `ROM/333/10.DAT` | 212368 to 212368 |
| 70792–70797 (6 files) | `ROM/333/12.DAT` to `ROM/333/19.DAT` | 46576 to 290640 |
| 70799–70800 (2 files) | `ROM/333/21.DAT` to `ROM/333/32.DAT` | 75232 to 209808 |
| 70802 | `ROM/333/38.DAT` | 112640 |
| 70804–70815 (12 files) | `ROM/334/3.DAT` to `ROM/334/5.DAT` | 60512 to 190464 |
| 70818–70823 (6 files) | `ROM/334/127.DAT` to `ROM/335/86.DAT` | 40848 to 242864 |
| 70825–70828 (4 files) | `ROM/335/88.DAT` to `ROM/335/91.DAT` | 92864 to 213840 |
| 70830 | `ROM/335/93.DAT` | 269040 |
| 70832–70835 (4 files) | `ROM/337/41.DAT` to `ROM/337/70.DAT` | 93200 to 216400 |
| 70837–70840 (4 files) | `ROM/337/72.DAT` to `ROM/337/85.DAT` | 73824 to 210624 |
| 70842–70854 (13 files) | `ROM/338/43.DAT` to `ROM/338/71.DAT` | 40368 to 346288 |
| 70858–70860 (3 files) | `ROM/342/36.DAT` to `ROM/343/32.DAT` | 53200 to 115904 |
| 70862 | `ROM/348/121.DAT` | 61424 |
| 70864 | `ROM/348/123.DAT` | 220240 |
| 70868–70881 (14 files) | `ROM/348/127.DAT` to `ROM/349/79.DAT` | 42224 to 736432 |
| 70883–70885 (3 files) | `ROM/349/81.DAT` to `ROM/349/83.DAT` | 119584 to 399824 |
| 70887–70897 (11 files) | `ROM/349/85.DAT` to `ROM/349/96.DAT` | 51648 to 235904 |
| 70899–70911 (13 files) | `ROM/349/98.DAT` to `ROM/349/110.DAT` | 10208 to 276928 |
| 70913–70921 (9 files) | `ROM/349/112.DAT` to `ROM/350/30.DAT` | 37760 to 433968 |
| 70924 | `ROM/350/33.DAT` | 396912 |
| 70927–70929 (3 files) | `ROM/350/36.DAT` to `ROM/350/38.DAT` | 18576 to 60688 |
| 70932–70933 (2 files) | `ROM/350/41.DAT` to `ROM/350/42.DAT` | 185088 to 369120 |
| 70935–70940 (6 files) | `ROM/350/44.DAT` to `ROM/350/50.DAT` | 38256 to 325040 |
| 70942 | `ROM/350/67.DAT` | 150112 |
| 70944–70945 (2 files) | `ROM/350/54.DAT` to `ROM/350/55.DAT` | 43104 to 65536 |
| 72591 | `ROM/313/121.DAT` | 26896 |
| 72734 | `ROM/360/34.DAT` | 39680 |
| 72736–72740 (5 files) | `ROM/360/36.DAT` to `ROM/360/40.DAT` | 30080 to 39872 |
| 72742–72744 (3 files) | `ROM/360/42.DAT` to `ROM/360/44.DAT` | 20320 to 29776 |
| 74127 | `ROM/313/127.DAT` | 26896 |
| 74270 | `ROM/360/45.DAT` | 39680 |
| 74272–74276 (5 files) | `ROM/360/47.DAT` to `ROM/360/51.DAT` | 30080 to 39872 |
| 74278–74280 (3 files) | `ROM/360/53.DAT` to `ROM/360/55.DAT` | 20320 to 29776 |
| 75663 | `ROM/314/5.DAT` | 26896 |
| 75806 | `ROM/360/56.DAT` | 39680 |
| 75808–75812 (5 files) | `ROM/360/58.DAT` to `ROM/360/62.DAT` | 30080 to 39872 |
| 75814–75816 (3 files) | `ROM/360/64.DAT` to `ROM/360/66.DAT` | 20320 to 29776 |
| 77199 | `ROM/314/11.DAT` | 26896 |
| 77342 | `ROM/360/67.DAT` | 39680 |
| 77344–77348 (5 files) | `ROM/360/69.DAT` to `ROM/360/73.DAT` | 30080 to 39872 |
| 77350–77352 (3 files) | `ROM/360/75.DAT` to `ROM/360/77.DAT` | 20320 to 29776 |
| 78735 | `ROM/314/17.DAT` | 26896 |
| 78878 | `ROM/360/78.DAT` | 39680 |
| 78880–78884 (5 files) | `ROM/360/80.DAT` to `ROM/360/84.DAT` | 30080 to 39872 |
| 78886–78888 (3 files) | `ROM/360/86.DAT` to `ROM/360/88.DAT` | 20320 to 29776 |
| 80271 | `ROM/314/23.DAT` | 26896 |
| 80414 | `ROM/360/89.DAT` | 39680 |
| 80416–80420 (5 files) | `ROM/360/91.DAT` to `ROM/360/95.DAT` | 30080 to 39872 |
| 80422–80424 (3 files) | `ROM/360/97.DAT` to `ROM/360/99.DAT` | 20208 to 29776 |
| 81807 | `ROM/314/29.DAT` | 26896 |
| 81950 | `ROM/360/100.DAT` | 39680 |
| 81952–81956 (5 files) | `ROM/360/102.DAT` to `ROM/360/106.DAT` | 30080 to 39872 |
| 81958–81960 (3 files) | `ROM/360/108.DAT` to `ROM/360/110.DAT` | 20320 to 29776 |
| 82206 | `ROM/360/111.DAT` | 39680 |
| 82209 | `ROM/360/113.DAT` | 30576 |
| 82215 | `ROM/360/115.DAT` | 21968 |
| 82462 | `ROM/360/116.DAT` | 39680 |
| 82465 | `ROM/360/118.DAT` | 30576 |
| 82471 | `ROM/360/120.DAT` | 21968 |
| 82718 | `ROM/360/121.DAT` | 39680 |
| 82721 | `ROM/360/123.DAT` | 30576 |
| 82727 | `ROM/360/125.DAT` | 21968 |
| 82974 | `ROM/360/126.DAT` | 39680 |
| 82977 | `ROM/361/0.DAT` | 30576 |
| 82983 | `ROM/361/2.DAT` | 21968 |
| 83230 | `ROM/361/3.DAT` | 39680 |
| 83233 | `ROM/361/5.DAT` | 30576 |
| 83239 | `ROM/361/7.DAT` | 21968 |
| 83486 | `ROM/361/8.DAT` | 39680 |
| 83489 | `ROM/361/10.DAT` | 30576 |
| 83495 | `ROM/361/12.DAT` | 21968 |
| 83742 | `ROM/361/13.DAT` | 39680 |
| 83745 | `ROM/361/15.DAT` | 30576 |
| 83751 | `ROM/361/17.DAT` | 21968 |
| 83791–83792 (2 files) | `ROM/309/10.DAT` to `ROM/306/62.DAT` | 95520 to 7957280 |
| 83807 | `ROM/332/97.DAT` | 294656 |
| 83809 | `ROM/351/57.DAT` | 1208992 |
| 83891–83892 (2 files) | `ROM9/0/3.DAT` to `ROM9/0/4.DAT` | 10483984 to 12066608 |
| 83895–83908 (14 files) | `ROM9/0/7.DAT` to `ROM9/0/20.DAT` | 6977344 to 13424032 |
| 83911–83918 (8 files) | `ROM9/0/23.DAT` to `ROM/374/94.DAT` | 1676656 to 12175968 |
| 83920 | `ROM/306/54.DAT` | 7420560 |
| 83922 | `ROM/362/18.DAT` | 6400160 |
| 83926–83927 (2 files) | `ROM/342/73.DAT` to `ROM/351/58.DAT` | 8063632 to 12242944 |
| 83929–83935 (7 files) | `ROM/354/109.DAT` to `ROM/1/5.DAT` | 6129744 to 12458640 |
| 86799 | `ROM/278/96.DAT` | 374368 |
| 86801–86804 (4 files) | `ROM/279/123.DAT` to `ROM/279/125.DAT` | 162656 to 404992 |
| 86812 | `ROM/278/106.DAT` | 368256 |
| 86814–86821 (8 files) | `ROM/279/126.DAT` to `ROM/278/112.DAT` | 162656 to 464544 |
| 86823 | `ROM/286/125.DAT` | 106768 |
| 86829–86849 (21 files) | `ROM/287/3.DAT` to `ROM/287/50.DAT` | 66832 to 544768 |
| 86852–86853 (2 files) | `ROM/287/53.DAT` to `ROM/287/54.DAT` | 114496 to 207552 |
| 86856–86858 (3 files) | `ROM/287/31.DAT` to `ROM/287/33.DAT` | 65904 to 118784 |
| 86860–86867 (8 files) | `ROM9/2/122.DAT` to `ROM9/3/1.DAT` | 85728 to 220640 |
| 86869–86875 (7 files) | `ROM9/3/3.DAT` to `ROM9/3/9.DAT` | 185216 to 216224 |
| 86877–86880 (4 files) | `ROM9/3/66.DAT` to `ROM9/3/69.DAT` | 99168 to 183904 |
| 86882–86885 (4 files) | `ROM9/3/71.DAT` to `ROM9/3/74.DAT` | 80416 to 319552 |
| 86887–86894 (8 files) | `ROM9/3/76.DAT` to `ROM9/3/83.DAT` | 68752 to 184608 |
| 86896–86897 (2 files) | `ROM9/3/96.DAT` to `ROM9/3/97.DAT` | 20224 to 25856 |
| 86901–86922 (22 files) | `ROM9/7/85.DAT` to `ROM9/7/106.DAT` | 38720 to 389008 |
| 86924–86950 (27 files) | `ROM9/7/108.DAT` to `ROM9/8/6.DAT` | 47680 to 442176 |
| 86952–86953 (2 files) | `ROM9/8/8.DAT` to `ROM9/8/9.DAT` | 251728 to 349824 |
| 86956–86960 (5 files) | `ROM/293/48.DAT` to `ROM/302/17.DAT` | 62368 to 346000 |
| 86962–86965 (4 files) | `ROM/302/19.DAT` to `ROM/302/22.DAT` | 225120 to 357072 |
| 86967–86975 (9 files) | `ROM/302/46.DAT` to `ROM/302/54.DAT` | 99360 to 474944 |
| 86980 | `ROM/302/122.DAT` | 49296 |
| 86990–86997 (8 files) | `ROM/304/99.DAT` to `ROM/304/106.DAT` | 173264 to 286848 |
| 86999 | `ROM/306/70.DAT` | 214976 |
| 87001–87009 (9 files) | `ROM/306/80.DAT` to `ROM/306/88.DAT` | 127840 to 471264 |
| 87011 | `ROM/306/120.DAT` | 96352 |
| 87013–87036 (24 files) | `ROM/309/12.DAT` to `ROM/313/17.DAT` | 60320 to 441664 |
| 87038–87043 (6 files) | `ROM/313/19.DAT` to `ROM/313/24.DAT` | 58912 to 242240 |
| 87045–87056 (12 files) | `ROM/313/26.DAT` to `ROM/315/12.DAT` | 153504 to 540672 |
| 87061 | `ROM/318/59.DAT` | 183408 |
| 87063 | `ROM/316/96.DAT` | 68000 |
| 87065–87074 (10 files) | `ROM/316/98.DAT` to `ROM/316/107.DAT` | 85424 to 527936 |
| 87076 | `ROM/316/109.DAT` | 153200 |
| 87078–87085 (8 files) | `ROM/316/111.DAT` to `ROM/318/113.DAT` | 97760 to 507440 |
| 87089–87095 (7 files) | `ROM/318/117.DAT` to `ROM/320/30.DAT` | 93072 to 396304 |
| 87098–87099 (2 files) | `ROM/320/108.DAT` to `ROM/320/109.DAT` | 235424 to 235472 |
| 87101–87104 (4 files) | `ROM/320/111.DAT` to `ROM/322/6.DAT` | 120944 to 271536 |
| 87106 | `ROM/320/114.DAT` | 292448 |
| 87110–87113 (4 files) | `ROM/320/118.DAT` to `ROM/323/92.DAT` | 66432 to 271152 |
| 87115 | `ROM/323/94.DAT` | 109904 |
| 87117–87149 (33 files) | `ROM/323/96.DAT` to `ROM/323/124.DAT` | 62320 to 618960 |
| 87151–87163 (13 files) | `ROM/323/126.DAT` to `ROM/324/10.DAT` | 166544 to 342432 |
| 87166 | `ROM/322/20.DAT` | 160272 |
| 87170 | `ROM/324/11.DAT` | 156304 |
| 87173–87174 (2 files) | `ROM/325/96.DAT` to `ROM/325/97.DAT` | 173904 to 180496 |
| 87176–87179 (4 files) | `ROM/325/99.DAT` to `ROM/337/87.DAT` | 58784 to 503904 |
| 87181–87189 (9 files) | `ROM/337/89.DAT` to `ROM/337/97.DAT` | 67360 to 360464 |
| 87191–87214 (24 files) | `ROM/337/99.DAT` to `ROM/326/115.DAT` | 69488 to 684080 |
| 87218 | `ROM/327/90.DAT` | 336864 |
| 87222–87234 (13 files) | `ROM/332/114.DAT` to `ROM/338/3.DAT` | 68064 to 598016 |
| 87239–87256 (18 files) | `ROM/332/115.DAT` to `ROM/333/0.DAT` | 68416 to 502096 |
| 87258–87264 (7 files) | `ROM/338/5.DAT` to `ROM/333/48.DAT` | 187344 to 465968 |
| 87267–87271 (5 files) | `ROM/338/10.DAT` to `ROM/338/14.DAT` | 50336 to 287664 |
| 87275–87276 (2 files) | `ROM/335/72.DAT` to `ROM/335/73.DAT` | 209824 to 223952 |
| 87278–87298 (21 files) | `ROM/335/75.DAT` to `ROM/345/118.DAT` | 56560 to 594640 |
| 87300–87311 (12 files) | `ROM/345/120.DAT` to `ROM/346/50.DAT` | 60384 to 718864 |
| 87320 | `ROM/351/115.DAT` | 343760 |
| 87322 | `ROM/352/13.DAT` | 251040 |
| 87324 | `ROM/353/1.DAT` | 93792 |
| 87328–87329 (2 files) | `ROM/353/35.DAT` to `ROM/353/37.DAT` | 362896 to 370016 |
| 87333–87335 (3 files) | `ROM/353/55.DAT` to `ROM/354/10.DAT` | 87680 to 201248 |
| 87340–87346 (7 files) | `ROM/363/80.DAT` to `ROM/363/86.DAT` | 32688 to 47984 |
| 87348 | `ROM/363/88.DAT` | 54672 |
| 87353 | `ROM/363/93.DAT` | 31568 |
| 87356–87357 (2 files) | `ROM/363/96.DAT` to `ROM/364/68.DAT` | 62832 to 166528 |
| 87359–87360 (2 files) | `ROM/365/22.DAT` to `ROM/369/5.DAT` | 52480 to 191344 |
| 87369–87370 (2 files) | `ROM/376/3.DAT` to `ROM/376/4.DAT` | 447152 to 462912 |
| 87372–87373 (2 files) | `ROM/378/92.DAT` to `ROM/387/5.DAT` | 199200 to 383792 |
| 88035–88069 (35 files) | `ROM/295/53.DAT` to `ROM/295/80.DAT` | 233504 to 450704 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 99943 | `ROM/309/56.DAT` | 495712 |
| 99981 | `ROM/309/94.DAT` | 1495248 |
| 99992 | `ROM/309/105.DAT` | 2131392 |
| 100007 | `ROM/309/120.DAT` | 1362576 |
| 100010–100011 (2 files) | `ROM/309/123.DAT` to `ROM/309/124.DAT` | 981104 to 1086784 |
| 100017–100019 (3 files) | `ROM/310/2.DAT` to `ROM/310/4.DAT` | 758624 to 1795408 |
| 100082–100083 (2 files) | `ROM/370/88.DAT` to `ROM/370/89.DAT` | 47520 to 1185232 |
| 101803 | `ROM/352/27.DAT` | 479216 |
| 101823 | `ROM/364/67.DAT` | 427088 |
| 101837 | `ROM/370/124.DAT` | 553744 |
| 101840 | `ROM/372/12.DAT` | 2055840 |
| 101849 | `ROM/370/92.DAT` | 1185232 |
| 101870 | `ROM/371/117.DAT` | 427088 |
| 101884–101892 (9 files) | `ROM/377/107.DAT` to `ROM/376/10.DAT` | 426704 to 1384000 |
| 102451–102455 (5 files) | `ROM/350/69.DAT` to `ROM/350/77.DAT` | 32528 to 295472 |
| 102458–102467 (10 files) | `ROM/350/76.DAT` to `ROM/350/86.DAT` | 14000 to 517008 |
| 102470 | `ROM/369/66.DAT` | 375760 |
| 102476–102486 (11 files) | `ROM/374/13.DAT` to `ROM/378/107.DAT` | 39136 to 758400 |
| 102736 | `ROM/371/58.DAT` | 548352 |
| 102743 | `ROM/384/109.DAT` | 206624 |
| 105210 | `ROM/372/101.DAT` | 25984 |
| 105510 | `ROM/372/103.DAT` | 25984 |
| 105810 | `ROM/372/105.DAT` | 25984 |
| 106110 | `ROM/372/107.DAT` | 25984 |
| 106410 | `ROM/372/109.DAT` | 25984 |
| 106710 | `ROM/372/111.DAT` | 25984 |
| 107010 | `ROM/372/113.DAT` | 25984 |
| 107310 | `ROM/372/115.DAT` | 25984 |
| 107610 | `ROM/372/117.DAT` | 25984 |
| 107910 | `ROM/372/119.DAT` | 25984 |
| 108210 | `ROM/372/121.DAT` | 25984 |
| 108510 | `ROM/372/123.DAT` | 25984 |
| 108810 | `ROM/372/125.DAT` | 25984 |
| 109103 | `ROM/371/12.DAT` | 43552 |
| 109110 | `ROM/372/127.DAT` | 25984 |

</details>
<!-- xidats:generated:end files -->
