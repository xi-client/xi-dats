# Zone scenery models (chunk type 0x2E)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1223 files under 1336 file IDs, from 100 to 87298 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 4752 to 15495456 bytes |
| **Chunks** | 67953 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds a named scenery model: bounds, texture names, vertices, and triangle indices. [Zone layout placements](Chunk_1C.md) refer to its 16-byte name. The client prepares the model when its resource group is processed. A triangle strip reuses two previous vertices for each new triangle; the mesh kind chooses strips or separate triangle lists.

## Layout

Integers are little-endian; `float` means IEEE 754 binary32.

Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct ModelHeader { // 60 bytes
    uint8_t storedPrefix[3]; // +0x00
    uint8_t version; // +0x03
    uint8_t kind; // +0x04
    uint8_t scrambleKey; // +0x05
    uint16_t swapMarker; // +0x06
    char storedTag[8]; // +0x08
    char name[16]; // +0x10
    uint32_t groupCount; // +0x20
    float bounds[6]; // +0x24
};
struct GroupSlot { // 4 bytes
    uint32_t offset; // +0x00
};
struct ModelGroup { // 32 bytes
    int32_t partCount; // +0x00
    float bounds[6]; // +0x04
    uint32_t storedLast; // +0x1C
};
struct ModelPart { // 20 bytes
    char textureName[16]; // +0x00
    uint32_t vertexCountFlags; // +0x10
};
struct StaticVertex { // 36 bytes
    float position[3]; // +0x00
    float normal[3]; // +0x0C
    uint8_t color[4]; // +0x18
    float uv[2]; // +0x1C
};
struct MorphVertex { // 48 bytes
    float position[3]; // +0x00
    float positionDelta[3]; // +0x0C
    float normal[3]; // +0x18
    uint8_t color[4]; // +0x24
    float uv[2]; // +0x28
};
struct IndexHeader { // 4 bytes
    uint32_t indexCount; // +0x00
};
struct VertexIndex { // 2 bytes
    uint16_t index; // +0x00
};
#pragma pack(pop)
```

The fixed header is followed by `groupCount` slots, or nine slots when version is below 2. Each nonzero slot names a `ModelGroup`, followed by its `partCount` parts. Each part is `ModelPart`, its vertex array, `IndexHeader`, its index array, then a zero 16-bit pad when index count is odd. Kind 2 uses `MorphVertex`; the other stored kinds use `StaticVertex`. The next part starts after that optional index pad. Bytes up to the chunk’s 16-byte boundary follow the last group; preserve them, including nonzero values. In version 5 everything after the first 8 bytes is scrambled; see [Unscrambling](#unscrambling). The structures describe the plain data.

## Fields

The numbers cover all 72,370 models in 1,274 DAT files, after unscrambling: 181,959 parts, 27,429,698 vertices and 53,742,056 indices. Every model was read to its last byte.

### ModelHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `storedPrefix` | `uint8_t[3]` | Versions 0..4: signature. Version 5: unsigned 24-bit little-endian payload length in bytes, excluding final alignment. | Versions 0..4: ASCII `MMB`; version 5: 60 to 728684 bytes, followed by 0 to 12 alignment bytes in multiples of 4. |
| 0x03 | `version` | `uint8_t` | Model storage version. | Version counts below. |
| 0x04 | `kind` | `uint8_t` | Vertex layout and primitive path; kinds below. | 0 (623); 1 (70,781); 2 (966); the client also handles 3 (0). |
| 0x05 | `scrambleKey` | `uint8_t` | Version 5: key that undoes the scrambling; see [Unscrambling](#unscrambling). Versions 0–4 do not enter this decoding branch. | 0 to 255 |
| 0x06 | `swapMarker` | `uint16_t` | Version 5: `0xFFFF` means 8-byte blocks were also swapped. Versions 0–4 do not enter this decoding branch. | 0 to 65535; only `0xFFFF` has an effect |
| 0x08 | `storedTag` | `char[8]` | Saved text tag. Scenery lookup uses the following 16-byte name and never interprets this tag. | Short ASCII tag, zero padded; 44 different tags, or empty |
| 0x10 | `name` | `char[16]` | Model resource name used by placements. | 35,742 different names; ASCII, padded with spaces to 16 bytes |
| 0x20 | `groupCount` | `uint32_t` | Declared number of group-offset slots; versions below 2 use nine slots regardless of this value. | 0 to 38. Version 5: always 0 (4,144) or 1 (63,492) |
| 0x24 | `bounds` | `float[6]` | Axis-aligned bounds: xmin, xmax, ymin, ymax, zmin, zmax; in model units. | Lowest and highest corner lie within -456.394 to 439.137 on every axis, except in 4 empty models (below) |

### GroupSlot

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset` | `uint32_t` | Group offset in bytes from payload start; 0 means empty. | 0 to 296296 bytes, multiples of 4. Version 5: always 64 |

### ModelGroup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `partCount` | `int32_t` | Number of sequential parts. | 1 to 35 parts |
| 0x04 | `bounds` | `float[6]` | Saved group box. Preparation copies it, but culling uses the model box and collision uses triangles. | Same as the model box in 63,563 of 73,961 groups |
| 0x1C | `storedLast` | `uint32_t` | Stored in the file; group preparation and drawing never interpret this word. Values range from 0 to 15531. | 0 to 15531 |

### ModelPart

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `textureName` | `char[16]` | Exact key of a [texture resource](Chunk_20.md); all 16 bytes take part in matching. | 6,548 different names; ASCII, 16 bytes, space padded |
| 0x10 | `vertexCountFlags` | `uint32_t` | Low 28 bits count vertices; high four bits control drawing. | Vertices: 1 to 13641. High four bits are bit flags: each number is the sum of the masks of the bits that are on. See [vertexCountFlags bits](#vertexcountflags) |

### StaticVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `position` | `float[3]` | XYZ position, in model units. | x: -257.704 to 260<br>y: -363.7 to 126.811<br>z: -456.394 to 439.137 |
| 0x0C | `normal` | `float[3]` | XYZ surface normal, dimensionless. | Normally -1 to 1 per axis. Not always length 1, and a few stored normals are damaged (up to 1.4e34) |
| 0x18 | `color` | `uint8_t[4]` | Diffuse color in BGRA byte order. | 0 to 255 per channel; 128 is neutral |
| 0x1C | `uv` | `float[2]` | Texture coordinates U and V, dimensionless; outside 0..1 permits repeating. | U: -15.5797 to 46<br>V: from -41; normal values stay below 50, with a few damaged ones (up to 9e33) |

### MorphVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `position` | `float[3]` | Base XYZ position, in model units. | x: -49.1505 to 32.3389<br>y: -113.458 to 54.6402<br>z: -32.3702 to 29.4016 |
| 0x0C | `positionDelta` | `float[3]` | XYZ displacement multiplied by the morph fraction and added to position. | x: -0.738787 to 1.24837<br>y: -2.24076 to 0.781828<br>z: -1.08643 to 1.02595 |
| 0x18 | `normal` | `float[3]` | XYZ surface normal, dimensionless. | -1 to 1 per axis; length 0.22998 to 1 |
| 0x24 | `color` | `uint8_t[4]` | Diffuse BGRA color. | B 0 to 240; G, R and A 0 to 255 |
| 0x28 | `uv` | `float[2]` | U and V texture coordinates, dimensionless. | U: -0.0012393 to 2.92969<br>V: -0.00123906 to 3.99219 |

### IndexHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `indexCount` | `uint32_t` | Number of following 16-bit vertex indices. | 3 to 21279 indices |

### VertexIndex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `index` | `uint16_t` | Zero-based index into the part’s vertices; always less than vertex count. | 0 to one less than the vertex count, in every part |

### version

| Value | Meaning | Records |
|---|---|---|
| 0 | Plain body; nine group slots. | 634 |
| 1 | Plain body; nine group slots. | 1829 |
| 2 | Plain body; declared group count. | 545 |
| 3 | Plain body; declared group count. | 481 |
| 4 | Plain body; declared group count. | 1245 |
| 5 | Scrambled body; zero or one group, always at offset 64. | 67636 |

Four empty models store `(2000000, -2000000)` for all three bounds pairs and have no nonzero group slot.

### kind

| Value | Meaning | Records |
|---|---|---|
| 0 | Static vertex layout; triangle list. | 623 |
| 1 | Static vertex layout; triangle strip. | 70781 |
| 2 | Morph vertex layout; triangle list. | 966 |
| 3 | Static vertices on the shader path; primitive count is indexCount minus 2, with initial triangle-list primitive selection. | 0 |

A kind-1 model can be promoted to kind 3 in memory when the shader path is available.
Kind 2 adds `positionDelta * morphFraction` to each base position: fraction 0 keeps the base, and fraction 1 adds the full displacement.

### vertexCountFlags

| Bit | Mask | Meaning | Parts with it set |
|---|---|---|---|
| 28 | 0x10000000 | Enable zone lighting. | 138 |
| 29 | 0x20000000 | Disable face culling: both sides are drawn. | 15,301 |
| 30 | 0x40000000 | Retained in the part’s flags, but no drawing switch tests this mask. | 21 |
| 31 | 0x80000000 | Enable alpha blending. | 41,992 |

For example, the stored high-flag portion `0xA0000000 = 0x20000000 + 0x80000000` draws both faces with alpha blending.
The low 28 bits still give the vertex count; they are not independent flags.

Index padding is always two zero bytes when present. The final alignment tail has 4 values: 0; 4; 8; 12 bytes. Tail byte values range from 0 to 255.

## Reading it

1. Walk the container and take each chunk of type 0x2E.
2. Undo the scrambling if the version is 5.
3. Read the group slots. Skip the empty ones.
4. In each group, walk the parts: header, vertices, index count, indices.

### Unscrambling

Version 5 stores everything from offset 8 up to the length in `storedPrefix` scrambled. Versions 0 to 4 are plain. Two steps undo it; both use fixed 256-byte tables from the client.

1. **XOR.** Start with the table byte for `scrambleKey ^ 0xF0`. Each data byte is XORed with a rotated copy of the running value, which grows by 1, 2, 3 ... as it goes.
2. **Swap.** Only if `swapMarker` is `0xFFFF`: the data is treated as two halves, and some 8-byte blocks trade places with the block at the same position in the other half. A second table decides which.

The decoding tables and steps were checked against the retail client and files. [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0) has the same table values and a similar decoder; we have not established whether this sample used it.

Save the sample as `reader.py` and run `python reader.py path/to/file.DAT`. It lists every model with its parts. Pure Python takes a while on a large zone file.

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
    e2e506a9ed26f44215f4817fde9aded01a982091394948a40a9f4069ecbd8181
    8dad10b8c188150511b1aaf00f1e34e681aacdac0284330a19389ee6734a115d
    bf857708cdd9960d7978cc35068ef9fe66b9210320291e27ca8682e64507dda9
    b6d5a203ecad62452dce79bd8f2d1018e60a6faa6f4684329f292cc2f0eb186f
    f23adcea7b0c812dcceba151772cfb49e890f790ce5c01f35cf441ab04e716cc
    3a055455dceda4d6bf3f9e0893b5633890f75af0a25f56c80870cb2416ddd274
    953a1a2a74c49debaf69aa51396594a24b1f1a605239e823ee5839063d226a2d
    d29125a52e7162a50bc1e56e43497c5846199f4549c64009a2995b7b987fa0d0
""")
SWAPS = bytes.fromhex("""
    b8c5f784e45a237bc8901df65d0951c10724ef5b1d739008a5701c225f6bebb0
    06c72a3ad26681db4162f29717fe05efa3dc22b345703e182db4ba0a651d87c3
    12ce8f9df70d50243af3ca706b679cb2c24d6a0ca8fa81a679ebbefe89b7ac7f
    6543ec565b35da813cab6d28602c5f31ebdf8e0f4ffaa3da127ef1a5d222a00c
    868c0a0c06c76518cef2a368fe359695a6fa58634159eadd7fd31ba84844ab91
    fd13b16801ac3a11783033d84e6a89057b068eb086fd9fd7485404aef3061736
    533fa81153caa195c2cde61f57b47faaf36bf9a027d009eff6687360dc502a25
    0f77b9b0040be1cc353184e622f9c2ab959161d92bb9724e107631660a0b2e83
""")

def unscramble(payload):
    p = bytearray(payload)
    if p[3] < 5:
        return p
    end = int.from_bytes(p[0:3], "little")
    key = p[5] ^ 0xF0
    state, step = KEYS[key], 0
    for i in range(8, end):
        low = state & 0xFF
        step += 1
        state += step
        p[i] ^= ((low << 8 | low) >> (state & 7)) & 0xFF
        step += 1
        state += step
    if p[6] == 0xFF and p[7] == 0xFF:
        size = end - 8
        half = (size & ~0xFF | size & 0xF0) // 2
        swap = SWAPS[key]
        for at in range(8, 8 + half, 8):
            if swap & 1:
                p[at:at+8], p[at+half:at+half+8] = p[at+half:at+half+8], p[at:at+8]
            key += 9
            swap += key
    return p

for tag, kind, payload in chunks(pathlib.Path(sys.argv[1]).read_bytes()):
    if kind != 0x2E:
        continue
    p = unscramble(payload)
    slot_count = struct.unpack_from("<I", p, 32)[0] if p[3] >= 2 else 9
    stride = 48 if p[4] == 2 else 36
    print(bytes(p[16:32]).decode("ascii", "replace"), "version", p[3], "kind", p[4])
    for offset in struct.unpack_from(f"<{slot_count}I", p, 60):
        if offset == 0:
            continue
        parts, = struct.unpack_from("<i", p, offset)
        at = offset + 32
        for _ in range(parts):
            texture, packed = struct.unpack_from("<16sI", p, at)
            vertices = packed & 0x0FFFFFFF
            at += 20 + vertices * stride
            index_count, = struct.unpack_from("<I", p, at)
            indices = struct.unpack_from(f"<{index_count}H", p, at + 4)
            assert all(i < vertices for i in indices)
            at += 4 + 2 * ((index_count + 1) & ~1)
            print("   ", texture.decode("ascii", "replace"), vertices, "vertices", index_count, "indices")
```

## Not known yet

Group preparation and drawing never interpret the last word. Its values range from 0 to 15531.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the dedicated zone-model resource. |
| `0x10071EF0` | Copies the descriptor and payload. |
| `0x10178540` | Constructs the model reference. |
| `0x10178590` | Prepares its model node and supplies the resource/texture owner. |
| `0x1017A9B0` | Loads the mesh into the active layer’s named-model list. |
| `0x10171390` | Builds bounds, groups, texture references, vertex streams, and index buffers. |
| `0x1017C6A0` | Matches a placement name and its near/medium/far variants. |
| `0x1017BDD0` | Transforms model bounds for a placed scenery node. |
| `0x1017E080` | Draws model parts, including vertex morph frames. |
| `0x1017F4E0` | Projects and lights model vertices on the CPU. |
| `0x10184B50` | Draws a model using an explicit transform. |
| `0x10184E20` | Draws a model as an effect at an explicit transform. |
| `0x10185460` | Draws a model in a post-pass group. |
| `0x1016DC90` | Tests a segment against model triangles. |
| `0x101721F0` | Builds triangle-derived tangent data for the shader path. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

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
| 2021 | `ROM/146/71.DAT` | 67040 |
| 2344 | `ROM3/7/93.DAT` | 47968 |
| 2568 | `ROM/156/33.DAT` | 262656 |
| 2571 | `ROM/156/34.DAT` | 171040 |
| 2573–2575 (3 files) | `ROM/156/35.DAT` to `ROM/156/37.DAT` | 127568 to 175888 |
| 2583 | `ROM/156/38.DAT` | 127552 |
| 2585–2587 (3 files) | `ROM/156/39.DAT` to `ROM/156/51.DAT` | 143664 to 221808 |
| 2593–2595 (3 files) | `ROM/156/52.DAT` to `ROM/156/84.DAT` | 180400 to 198304 |
| 2600 | `ROM/156/85.DAT` | 180400 |
| 2602 | `ROM/156/86.DAT` | 180272 |
| 3713 | `ROM/308/122.DAT` | 79472 |
| 4966 | `ROM/128/97.DAT` | 102896 |
| 5158–5173 (16 files) | `ROM3/8/30.DAT` to `ROM3/10/111.DAT` | 540064 to 1072048 |
| 31004–31025 (22 files) | `ROM/62/113.DAT` to `ROM4/4/107.DAT` | 93824 to 1294400 |
| 32927–32935 (9 files) | `ROM/0/97.DAT` to `ROM/74/29.DAT` | 27904 to 107408 |
| 32937 | `ROM/364/69.DAT` | 10736 |
| 32939–32942 (4 files) | `ROM/369/8.DAT` to `ROM/375/108.DAT` | 10528 to 19328 |
| 32948–32951 (4 files) | `ROM/74/42.DAT` to `ROM/74/45.DAT` | 17856 to 39152 |
| 32953 | `ROM/74/47.DAT` | 28304 |
| 32955–32957 (3 files) | `ROM/74/49.DAT` to `ROM/74/51.DAT` | 39424 to 55872 |
| 32959–32960 (2 files) | `ROM/74/53.DAT` to `ROM/74/54.DAT` | 50752 to 52576 |
| 32970 | `ROM/74/64.DAT` | 9248 |
| 32973 | `ROM/74/67.DAT` | 19936 |
| 32976 | `ROM/74/70.DAT` | 41648 |
| 32978 | `ROM/74/72.DAT` | 21904 |
| 32981–32984 (4 files) | `ROM/74/75.DAT` to `ROM/74/78.DAT` | 25840 to 111792 |
| 32986 | `ROM/74/80.DAT` | 42720 |
| 32988 | `ROM/74/82.DAT` | 27552 |
| 33003–33004 (2 files) | `ROM/74/97.DAT` to `ROM/74/98.DAT` | 38896 to 67840 |
| 33013–33027 (15 files) | `ROM/74/107.DAT` to `ROM/74/121.DAT` | 5984 to 166816 |
| 33029–33182 (154 files) | `ROM/74/123.DAT` to `ROM/76/20.DAT` | 4752 to 182768 |
| 51251–51252 (2 files) | `ROM3/7/48.DAT` to `ROM3/9/4.DAT` | 42544 to 601136 |
| 51439–51446 (8 files) | `ROM/74/22.DAT` to `ROM/74/29.DAT` | 48192 to 107408 |
| 51486–51488 (3 files) | `ROM/171/40.DAT` to `ROM/171/42.DAT` | 48128 to 48128 |
| 51490–51694 (205 files) | `ROM/171/44.DAT` to `ROM/76/20.DAT` | 8432 to 177968 |
| 52613–52614 (2 files) | `ROM5/8/89.DAT` to `ROM5/8/90.DAT` | 118128 to 118288 |
| 52653 | `ROM/224/95.DAT` | 221824 |
| 53072 | `ROM9/2/49.DAT` | 170432 |
| 53075–53077 (3 files) | `ROM9/2/52.DAT` to `ROM9/2/54.DAT` | 116656 to 191728 |
| 56599 | `ROM/307/113.DAT` | 60064 |
| 56601 | `ROM/309/19.DAT` | 145168 |
| 56779 | `ROM/186/94.DAT` | 312432 |
| 62811–62825 (15 files) | `ROM/239/66.DAT` to `ROM/267/27.DAT` | 9520 to 197808 |
| 62827 | `ROM/350/65.DAT` | 22608 |
| 62835–62841 (7 files) | `ROM/350/66.DAT` to `ROM/239/61.DAT` | 15568 to 49680 |
| 62846–62959 (114 files) | `ROM/267/80.DAT` to `ROM/361/93.DAT` | 12624 to 344064 |
| 62962–62983 (22 files) | `ROM/353/116.DAT` to `ROM/384/117.DAT` | 11952 to 318192 |
| 62985 | `ROM/387/22.DAT` | 108240 |
| 62988–62989 (2 files) | `ROM/387/95.DAT` to `ROM/387/87.DAT` | 20336 to 41008 |
| 70608 | `ROM/308/94.DAT` | 21696 |
| 70631–70632 (2 files) | `ROM/311/105.DAT` to `ROM/311/106.DAT` | 581072 to 704304 |
| 70642 | `ROM/316/63.DAT` | 260720 |
| 70644 | `ROM/316/72.DAT` | 165744 |
| 70673 | `ROM/320/61.DAT` | 190704 |
| 70678 | `ROM/320/66.DAT` | 22832 |
| 70732–70733 (2 files) | `ROM/323/8.DAT` to `ROM/323/9.DAT` | 223936 to 235456 |
| 70735 | `ROM/323/11.DAT` | 62384 |
| 70858 | `ROM/342/36.DAT` | 115904 |
| 70861 | `ROM/348/120.DAT` | 711520 |
| 70866–70867 (2 files) | `ROM/348/125.DAT` to `ROM/348/126.DAT` | 64336 to 162640 |
| 70873 | `ROM/349/9.DAT` | 736432 |
| 70886–70887 (2 files) | `ROM/349/84.DAT` to `ROM/349/85.DAT` | 47072 to 85040 |
| 70933 | `ROM/350/42.DAT` | 369120 |
| 83791–83792 (2 files) | `ROM/309/10.DAT` to `ROM/306/62.DAT` | 95520 to 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83816–83831 (16 files) | `ROM/337/43.DAT` to `ROM/337/58.DAT` | 1291024 to 1966224 |
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
| 84616–84631 (16 files) | `ROM/337/43.DAT` to `ROM/337/58.DAT` | 1291024 to 1966224 |
| 86897–86898 (2 files) | `ROM9/3/97.DAT` to `ROM9/7/82.DAT` | 20224 to 177632 |
| 86980 | `ROM/302/122.DAT` | 49296 |
| 87007 | `ROM/306/86.DAT` | 471264 |
| 87054–87055 (2 files) | `ROM/315/11.DAT` to `ROM/313/63.DAT` | 372640 to 448912 |
| 87086 | `ROM/318/114.DAT` | 109568 |
| 87107 | `ROM/320/115.DAT` | 180336 |
| 87160 | `ROM/324/7.DAT` | 303984 |
| 87298 | `ROM/345/118.DAT` | 156608 |

</details>
<!-- xidats:generated:end files -->
