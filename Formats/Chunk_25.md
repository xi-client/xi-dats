# Morph-target mesh (chunk type 0x25)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 404 files under 409 file IDs, from 101 to 102487 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 22928 to 15495456 bytes |
| **Chunks** | 671 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds a mesh that changes shape by blending several target shapes.
A morph target is a second set of positions and normals for the same mesh.
Effect elements supply the blend weights and draw the result, including distorted versions.
The client resolves its [texture](Chunk_20.md) when registering the resource inside a [resource container](../Basics/ResourceContainer.md).

## Layout

Offsets start at the payload, after the shared 16-byte resource header.
Integers are little-endian; floats are IEEE 754 binary32.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct MorphHeader {            // 32 bytes
    uint16_t stored;            // +0x00
    uint8_t influencesAndAlpha; // +0x02
    int8_t indexOffsetHigh;     // +0x03
    int16_t positionRows;       // +0x04
    int16_t normalRows;         // +0x06
    uint16_t indexOffsetLow;    // +0x08
    uint16_t triangleCount;     // +0x0A
    uint16_t colorOffset;       // +0x0C
    uint16_t uvOffsetLow;       // +0x0E
    char textureKey[16];       // +0x10
};
struct PositionRow {
    float xyz[3];              // +0x00
};
struct PackedNormal {
    uint32_t xyzAndUnused;     // +0x00; signed 10:10:10, two upper bits
};
struct RowIndex {
    uint16_t row;              // +0x00
};
struct VertexColor {
    uint32_t bgra;             // +0x00
};
struct TextureCoordinates {
    float uv[2];               // +0x00
};
struct StoredByte {
    uint8_t value;             // +0x00; gaps and alignment tail
};
#pragma pack(pop)
```

| Region | Start and length |
|---|---|
| Target sources | Byte 32; each target contains `positionRows` positions, then `normalRows` packed normals. |
| Next target | Advance `12*positionRows + 4*normalRows` bytes. |
| Colors | `colorOffset`; one four-byte color per triangle corner. |
| Texture coordinates | `uvOffsetLow + (colorOffset >= uvOffsetLow ? 65536 : 0)`; one eight-byte pair per corner. |
| Position indices | `indexOffsetLow + 65536*indexOffsetHigh`; one two-byte index per corner. |
| Normal indices | Immediately after all `3*triangleCount` position indices; same number of indices. |
| Tail | All bytes after the final normal index through the payload end. |

All offsets count bytes from the payload start.
In every file, colors end at the UV start, and UVs end at the position-index start.
The target-source end can overlap the color start: two chunks share 8 bytes, and two share 12 bytes.
Keep both interpretations for these shared bytes.
Other chunks have a gap of 0 to 1684 bytes between target sources and colors; preserve its contents.

## Fields

These values cover 671 chunks in 404 physical DAT files addressed by file IDs.
No float field contains NaN or infinity.
The layout accounts for all 8,451,600 payload bytes; source and color views share 40 bytes in total.
Counts and row indices use integer steps of one.
All stored and expanded stream offsets are byte offsets aligned to 4 bytes.
Positions use model-coordinate units and binary32 precision rather than a fixed grid; normal components and UVs are dimensionless.

### MorphHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `stored` | `uint16_t` | Stored in the file; the client never interprets this word. It is 1 in every chunk. | `1` (671) |
| 0x02 | `influencesAndAlpha` | `uint8_t` | Bits 0..6: signed target count; bit 7: alpha test. | Packed count and alpha-test flag: targets `2` (461), `3` (138), `4` (45), `5` (27); bit 7 adds mask `0x80`. |
| 0x03 | `indexOffsetHigh` | `int8_t` | Signed upper byte of the position-index byte offset. | `0` (663); `1` (8) |
| 0x04 | `positionRows` | `int16_t` | Position rows per target. | 4 to 1606 |
| 0x06 | `normalRows` | `int16_t` | Packed-normal rows per target. | 4 to 3120 |
| 0x08 | `indexOffsetLow` | `uint16_t` | Low 16 bits of the position-index byte offset. | 232 to 64688 |
| 0x0A | `triangleCount` | `uint16_t` | Triangle count; three indices, colors, and UV pairs per triangle. | 2 to 2066 |
| 0x0C | `colorOffset` | `uint16_t` | Color stream byte offset. | 160 to 54512 |
| 0x0E | `uvOffsetLow` | `uint16_t` | Low 16 bits of the UV stream byte offset. | 184 to 48476 |
| 0x10 | `textureKey` | `char[16]` | Fixed-width texture lookup key; spaces are significant. | 16 bytes; no NUL terminator required; 274 distinct keys; ASCII lookup bytes; byte values 32 to 122; preserve space padding. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 7 | 0x80 | Enable alpha test; keep alpha greater than 96. | 12 |

Bit 7 is clear in 659 chunks.
For example, stored `130 = 2 + 0x80`: blend two targets and enable alpha testing. It occurs in 11 chunks.
Bits 0..6 together encode the count; they are not independent flags.
A count at most 0 selects the weight fallback and contributes no target rows (0 records in the files).
The client sign-extends the low seven target-count bits; the installed target counts are 2 through 5.
The client normalizes the supplied weights by their sum, then forms weighted sums of position and normal rows independently.
If the sum is below the smallest positive normal float, the client sets the weight of the target with the largest saved selection weight to 1.
It keeps the other supplied weights and uses the resulting weights without normalization.
The first target wins equal selection weights.
Texture resolution replaces the first four key bytes with a texture pointer.

### PositionRow

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `xyz` | `float[3]` | Position in target-local model coordinates. | x: -25 to 25.9065; y: -22.4938 to 47.124; z: -74.4259 to 80.6053 |

### PackedNormal

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `xyzAndUnused` | `uint32_t` | Signed components in bits 0..9, 10..19, 20..29; divide each by 512. | Each component: -1 to 0.998047, step 1/512; top-bit values below. |

| Value of bits 30..31 | Meaning | Records |
|---|---|---|
| 0 | Upper packed-normal bits. The client discards them when extracting signed X, Y, and Z. | 406,233 |
| 1 | Upper packed-normal bits. The client discards them when extracting signed X, Y, and Z. | 4 |
| 2 | Upper packed-normal bits. The client discards them when extracting signed X, Y, and Z. | 62 |
| 3 | Upper packed-normal bits. The client discards them when extracting signed X, Y, and Z. | 0 |

### RowIndex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `row` | `uint16_t` | Zero-based source row, selected separately for position and normal. | Position: 0 to 1605; normal: 0 to 3119. Index 0 selects the first row of each target; 1 selects the second. |

Every position index is less than `positionRows`; every normal index is less than `normalRows`.

### VertexColor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `bgra` | `uint32_t` | Packed color 0xAARRGGBB. | B, G, R: 0 to 255; A: 0 to 128; word: 0 to 2164240817. |

A channel value of 0 contributes no color or opacity. With the resource texture, 128 reaches full intensity because drawing doubles each color channel and saturates at 255.
When a distortion caller supplies its own texture, drawing uses the stored color without doubling.

### TextureCoordinates

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `uv` | `float[2]` | One texture-coordinate pair per triangle corner; one unit spans the texture. | u: 0 to 6; v: -1 to 7. |

A distortion caller can supply projected UVs in the blended vertex buffer instead of using this stream.

### StoredByte

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `value` | `uint8_t` | Preserved gap or tail byte. | Gap bytes: 0 to 255; tail bytes: always 0. |

The gaps contain 3,260 bytes.
The tails contain 1,516 bytes; lengths are `0`; `4`; `8`; `12` bytes.

Unassigned DAT paths contain another seven chunks in six files. They follow the same target and stream-offset layout.

## Reading it

1. Walk the shared resource headers and select type 0x25.
2. Decode the header, signed target count, and complete byte offsets.
3. Read each target's position and packed-normal rows.
4. Read the position indices, normal indices, colors, and UVs for every triangle corner.
5. Preserve gaps, shared source/color bytes, and the alignment tail.

```python
import struct
import sys

def morph(p):
    stored, bits, high, np, nn, low, nt, color, uv = struct.unpack_from('<HBbhhHHHH', p)
    count = (bits & 127) - (128 if bits & 64 else 0)
    index = low + high*65536
    uv += 65536 if color >= uv else 0
    targets = []
    for i in range(count):
        start = 32 + i*(12*np + 4*nn)
        positions = list(struct.iter_unpack('<3f', p[start:start+12*np]))
        normals = []
        for packed, in struct.iter_unpack('<I', p[start+12*np:start+12*np+4*nn]):
            component = [(packed >> shift) & 1023 for shift in (0, 10, 20)]
            normals.append(tuple((v-1024 if v & 512 else v)/512 for v in component))
        targets.append((positions, normals))
    positions = struct.unpack_from('<'+'H'*(3*nt), p, index)
    normals = struct.unpack_from('<'+'H'*(3*nt), p, index+6*nt)
    assert max(positions) < np and max(normals) < nn
    colors = struct.unpack_from('<'+'I'*(3*nt), p, color)
    texcoords = list(struct.iter_unpack('<2f', p[uv:uv+24*nt]))
    return {'targets': targets, 'positionIndices': positions,
            'alphaTest': bool(bits & 128), 'textureKey': bytes(p[16:32]),
            'payload': bytes(p),
            'normalIndices': normals, 'colors': colors, 'uv': texcoords}

def read(path):
    data = memoryview(open(path, 'rb').read())
    at = 0
    while at < len(data):
        word, = struct.unpack_from('<I', data, at+4)
        size = ((word >> 7) & 0x7ffff)*16
        assert size >= 16 and at+size <= len(data)
        if word & 127 == 0x25:
            yield morph(data[at+16:at+size])
        at += size

if __name__ == '__main__':
    for mesh in read(sys.argv[1]):
        print(len(mesh['targets']), len(mesh['positionIndices'])//3)
```

## Not known yet

The first word is 1 in every installed chunk. It has no reader beyond copying the resource bytes.
Positions use the model’s local coordinates. Drawing applies the model-to-world transform; the file stores no fixed metre conversion.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the morph mesh resource for type 0x25. |
| `0x10071EF0` | Copies the descriptor and variable streams into the resource. |
| `0x1003F420` | Resolves the texture key. |
| `0x1003F430` | Resource disposal slot; no effect. |
| `0x1003F8A0` | Blends position and packed-normal targets using element weights. |
| `0x1003F440` | Reads indices, colors, and UVs, then draws the blended mesh. |
| `0x1003FBB0` | Draws the morph-model effect element. |
| `0x1003FC30` | Blends and projects position rows to compute screen bounds. |
| `0x10043590` | Builds distorted blended geometry and supplies projected UVs. |
| `0x10075610` | Resolves the fixed-width texture key in place. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 101–103 (3 files) | `ROM3/0/0.DAT` to `ROM3/0/2.DAT` | 6384496 to 11350576 |
| 107–108 (2 files) | `ROM3/0/6.DAT` to `ROM3/0/7.DAT` | 8681120 to 14650688 |
| 117 | `ROM3/0/16.DAT` | 4804512 |
| 119 | `ROM3/0/18.DAT` | 4812352 |
| 121 | `ROM3/0/20.DAT` | 4812960 |
| 123–125 (3 files) | `ROM3/0/22.DAT` to `ROM3/0/24.DAT` | 4974928 to 13564048 |
| 129–131 (3 files) | `ROM3/0/28.DAT` to `ROM3/0/30.DAT` | 7358208 to 13765248 |
| 140–141 (2 files) | `ROM3/5/3.DAT` to `ROM3/5/4.DAT` | 10347104 to 11162240 |
| 146–147 (2 files) | `ROM4/0/0.DAT` to `ROM4/0/1.DAT` | 7350544 to 7400752 |
| 158–159 (2 files) | `ROM4/0/11.DAT` to `ROM4/0/12.DAT` | 7750304 to 8017104 |
| 165–166 (2 files) | `ROM4/0/18.DAT` to `ROM4/0/19.DAT` | 11552352 to 12999872 |
| 168 | `ROM4/0/21.DAT` | 11056032 |
| 170 | `ROM4/5/106.DAT` | 14185440 |
| 172–176 (5 files) | `ROM4/0/25.DAT` to `ROM4/0/29.DAT` | 8423552 to 10076192 |
| 181–182 (2 files) | `ROM5/0/1.DAT` to `ROM5/0/2.DAT` | 13339968 to 13375728 |
| 184 | `ROM5/0/4.DAT` | 14566368 |
| 188 | `ROM5/0/8.DAT` | 13864288 |
| 190–191 (2 files) | `ROM5/0/10.DAT` to `ROM5/0/11.DAT` | 12689552 to 15495456 |
| 195 | `ROM5/0/15.DAT` | 11208560 |
| 197–198 (2 files) | `ROM5/0/17.DAT` to `ROM5/0/18.DAT` | 13972448 to 14591856 |
| 200–210 (11 files) | `ROM/0/120.DAT` to `ROM/0/126.DAT` | 9335568 to 14924656 |
| 214–220 (7 files) | `ROM2/0/1.DAT` to `ROM/1/2.DAT` | 10507600 to 13899792 |
| 223–226 (4 files) | `ROM2/0/4.DAT` to `ROM/0/58.DAT` | 12405488 to 14880896 |
| 230 | `ROM2/12/107.DAT` | 14711984 |
| 232 | `ROM/240/108.DAT` | 10203216 |
| 238 | `ROM5/0/23.DAT` | 9314192 |
| 248 | `ROM/0/62.DAT` | 5351520 |
| 250 | `ROM/0/100.DAT` | 6358160 |
| 252 | `ROM/0/64.DAT` | 3784816 |
| 256 | `ROM5/0/25.DAT` | 6750192 |
| 269–270 (2 files) | `ROM/0/65.DAT` to `ROM2/0/12.DAT` | 4051136 to 10296880 |
| 279 | `ROM2/0/16.DAT` | 5752000 |
| 308 | `ROM2/12/120.DAT` | 10510736 |
| 312 | `ROM2/12/121.DAT` | 3179616 |
| 320–321 (2 files) | `ROM/1/24.DAT` to `ROM/1/25.DAT` | 6623088 to 6629456 |
| 323–325 (3 files) | `ROM/1/26.DAT` to `ROM/1/28.DAT` | 4575664 to 4970272 |
| 327–329 (3 files) | `ROM/1/29.DAT` to `ROM/373/34.DAT` | 6653136 to 6749984 |
| 338–341 (4 files) | `ROM/0/78.DAT` to `ROM/0/81.DAT` | 8287312 to 10535952 |
| 345–346 (2 files) | `ROM/1/41.DAT` to `ROM/1/42.DAT` | 8804400 to 9914576 |
| 348–350 (3 files) | `ROM/1/43.DAT` to `ROM2/0/25.DAT` | 6308816 to 7822896 |
| 512 | `ROM/2/50.DAT` | 1046064 |
| 1690 | `ROM/97/12.DAT` | 771200 |
| 2802 | `ROM/10/10.DAT` | 40944 |
| 2811 | `ROM/10/19.DAT` | 130832 |
| 2843–2846 (4 files) | `ROM/10/51.DAT` to `ROM/10/54.DAT` | 35536 to 44784 |
| 2856 | `ROM/10/64.DAT` | 58992 |
| 2860–2865 (6 files) | `ROM/10/68.DAT` to `ROM/10/73.DAT` | 42720 to 53648 |
| 2913 | `ROM/10/121.DAT` | 50592 |
| 2927–2930 (4 files) | `ROM/11/5.DAT` to `ROM/11/8.DAT` | 37824 to 47936 |
| 2962–2963 (2 files) | `ROM/11/35.DAT` to `ROM/11/36.DAT` | 52240 to 68096 |
| 2965–2968 (4 files) | `ROM/172/76.DAT` to `ROM/172/79.DAT` | 39072 to 55440 |
| 2984–2988 (5 files) | `ROM/11/57.DAT` to `ROM/11/61.DAT` | 36432 to 59872 |
| 2990–2993 (4 files) | `ROM/11/63.DAT` to `ROM/11/66.DAT` | 37856 to 81552 |
| 3002 | `ROM/11/75.DAT` | 56864 |
| 3017 | `ROM/11/90.DAT` | 52464 |
| 3030–3034 (5 files) | `ROM/11/103.DAT` to `ROM/11/107.DAT` | 34688 to 65600 |
| 3055 | `ROM/12/0.DAT` | 50080 |
| 3058 | `ROM/12/3.DAT` | 46416 |
| 3068 | `ROM/95/71.DAT` | 45920 |
| 3071 | `ROM/95/74.DAT` | 50016 |
| 3083 | `ROM/168/2.DAT` | 56560 |
| 3129–3130 (2 files) | `ROM/12/19.DAT` to `ROM/12/20.DAT` | 74624 to 95168 |
| 3144–3146 (3 files) | `ROM/12/31.DAT` to `ROM/12/33.DAT` | 54224 to 92720 |
| 3269 | `ROM/13/11.DAT` | 87360 |
| 3273 | `ROM/13/15.DAT` | 83888 |
| 3276 | `ROM/13/18.DAT` | 71088 |
| 3289 | `ROM/95/77.DAT` | 57984 |
| 3400–3401 (2 files) | `ROM/97/97.DAT` to `ROM/97/98.DAT` | 157792 to 269424 |
| 3430 | `ROM/161/43.DAT` | 52512 |
| 3475 | `ROM/161/89.DAT` | 57296 |
| 3477 | `ROM/161/91.DAT` | 83056 |
| 3490 | `ROM/161/104.DAT` | 154448 |
| 3507 | `ROM/161/121.DAT` | 73264 |
| 3523 | `ROM/162/9.DAT` | 41664 |
| 3590 | `ROM/224/20.DAT` | 290608 |
| 3654 | `ROM/269/63.DAT` | 85664 |
| 3660 | `ROM/269/69.DAT` | 83680 |
| 3742 | `ROM/321/67.DAT` | 175344 |
| 3752 | `ROM/327/126.DAT` | 127376 |
| 3936 | `ROM/13/69.DAT` | 73520 |
| 3944 | `ROM/13/72.DAT` | 46704 |
| 3961 | `ROM/13/86.DAT` | 167552 |
| 3976 | `ROM/13/95.DAT` | 148160 |
| 3982 | `ROM/13/100.DAT` | 77008 |
| 3988 | `ROM/13/106.DAT` | 56032 |
| 4047 | `ROM/14/23.DAT` | 243216 |
| 4068–4069 (2 files) | `ROM/14/38.DAT` to `ROM/14/39.DAT` | 47536 to 72352 |
| 4083 | `ROM/142/104.DAT` | 214880 |
| 4106–4107 (2 files) | `ROM/14/68.DAT` to `ROM/14/69.DAT` | 154416 to 168688 |
| 4118 | `ROM/14/78.DAT` | 82144 |
| 4139 | `ROM/14/92.DAT` | 82608 |
| 4144 | `ROM/14/96.DAT` | 83744 |
| 4168 | `ROM/14/104.DAT` | 90576 |
| 4195 | `ROM/14/118.DAT` | 102576 |
| 4201 | `ROM/14/123.DAT` | 76976 |
| 4207 | `ROM/14/127.DAT` | 165696 |
| 4209 | `ROM/15/0.DAT` | 78272 |
| 4306 | `ROM/15/55.DAT` | 110528 |
| 4317 | `ROM/15/66.DAT` | 167792 |
| 4321 | `ROM/15/70.DAT` | 149584 |
| 4324 | `ROM/15/73.DAT` | 135168 |
| 4377 | `ROM/142/127.DAT` | 133488 |
| 4584–4587 (4 files) | `ROM/195/113.DAT` to `ROM/195/116.DAT` | 127456 to 139376 |
| 4589–4592 (4 files) | `ROM/195/121.DAT` to `ROM/195/124.DAT` | 127440 to 139248 |
| 4603–4604 (2 files) | `ROM/198/48.DAT` to `ROM/198/49.DAT` | 126640 to 126944 |
| 4622–4625 (4 files) | `ROM/218/104.DAT` to `ROM/218/107.DAT` | 135520 to 161984 |
| 4629 | `ROM/221/76.DAT` | 104304 |
| 4656–4657 (2 files) | `ROM/262/52.DAT` to `ROM/262/53.DAT` | 173184 to 213632 |
| 4670 | `ROM/265/15.DAT` | 103952 |
| 4928–4935 (8 files) | `ROM/16/56.DAT` to `ROM/16/63.DAT` | 52688 to 71440 |
| 4985 | `ROM/155/113.DAT` | 130784 |
| 5006 | `ROM/157/74.DAT` | 39056 |
| 5036–5037 (2 files) | `ROM/16/98.DAT` to `ROM/16/99.DAT` | 74304 to 126288 |
| 10074 | `ROM/259/111.DAT` | 322896 |
| 10077 | `ROM/259/114.DAT` | 196704 |
| 13250 | `ROM/260/6.DAT` | 326384 |
| 13253 | `ROM/260/9.DAT` | 197984 |
| 16426 | `ROM/260/29.DAT` | 321840 |
| 16429 | `ROM/260/32.DAT` | 199168 |
| 19602 | `ROM/260/52.DAT` | 326128 |
| 19605 | `ROM/260/55.DAT` | 199936 |
| 22778 | `ROM/260/75.DAT` | 306656 |
| 22781 | `ROM/260/78.DAT` | 198160 |
| 23002 | `ROM/260/98.DAT` | 306656 |
| 23005 | `ROM/260/101.DAT` | 198160 |
| 26178 | `ROM/260/121.DAT` | 345392 |
| 26181 | `ROM/260/124.DAT` | 216656 |
| 29354 | `ROM/261/16.DAT` | 340368 |
| 29357 | `ROM/261/19.DAT` | 212480 |
| 33030 | `ROM/74/124.DAT` | 156192 |
| 33047–33048 (2 files) | `ROM/75/13.DAT` to `ROM/75/14.DAT` | 182352 to 182768 |
| 33149–33150 (2 files) | `ROM/75/115.DAT` to `ROM/75/116.DAT` | 121264 to 177968 |
| 33152 | `ROM/75/118.DAT` | 157984 |
| 33241 | `ROM/207/56.DAT` | 307152 |
| 33257 | `ROM/272/32.DAT` | 698288 |
| 33300 | `ROM/256/89.DAT` | 651632 |
| 33377 | `ROM/257/77.DAT` | 165936 |
| 33464–33465 (2 files) | `ROM/268/62.DAT` to `ROM/268/63.DAT` | 490816 to 551536 |
| 33476 | `ROM/147/56.DAT` | 82608 |
| 33480 | `ROM/147/60.DAT` | 83776 |
| 34009 | `ROM/207/101.DAT` | 314144 |
| 34025 | `ROM/272/38.DAT` | 713520 |
| 34068 | `ROM/256/104.DAT` | 654048 |
| 34145 | `ROM/257/89.DAT` | 167520 |
| 34232–34233 (2 files) | `ROM/268/77.DAT` to `ROM/268/78.DAT` | 505680 to 564128 |
| 34777 | `ROM/208/18.DAT` | 317184 |
| 34793 | `ROM/272/44.DAT` | 730384 |
| 34836 | `ROM/256/119.DAT` | 669296 |
| 34913 | `ROM/257/101.DAT` | 178416 |
| 35000–35001 (2 files) | `ROM/268/92.DAT` to `ROM/268/93.DAT` | 499680 to 585616 |
| 35012 | `ROM/140/46.DAT` | 82608 |
| 35016 | `ROM/140/50.DAT` | 83776 |
| 35545 | `ROM/208/63.DAT` | 319504 |
| 35561 | `ROM/272/50.DAT` | 705120 |
| 35604 | `ROM/257/6.DAT` | 663280 |
| 35681 | `ROM/257/113.DAT` | 177440 |
| 35768–35769 (2 files) | `ROM/268/107.DAT` to `ROM/268/108.DAT` | 501888 to 572656 |
| 36313 | `ROM/208/108.DAT` | 278752 |
| 36329 | `ROM/272/56.DAT` | 679376 |
| 36372 | `ROM/257/21.DAT` | 643856 |
| 36449 | `ROM/257/125.DAT` | 171600 |
| 36536–36537 (2 files) | `ROM/268/122.DAT` to `ROM/268/123.DAT` | 478320 to 544320 |
| 36548 | `ROM/147/71.DAT` | 82608 |
| 36552 | `ROM/147/75.DAT` | 83776 |
| 37081 | `ROM/209/25.DAT` | 306736 |
| 37097 | `ROM/272/62.DAT` | 747648 |
| 37140 | `ROM/257/36.DAT` | 657280 |
| 37217 | `ROM/258/9.DAT` | 175840 |
| 37304–37305 (2 files) | `ROM/269/9.DAT` to `ROM/269/10.DAT` | 528320 to 587088 |
| 37316 | `ROM/147/86.DAT` | 82608 |
| 37320 | `ROM/147/90.DAT` | 83776 |
| 37849 | `ROM/209/70.DAT` | 318928 |
| 37865 | `ROM/272/68.DAT` | 722752 |
| 37908 | `ROM/257/51.DAT` | 656880 |
| 37985 | `ROM/258/21.DAT` | 169968 |
| 38072–38073 (2 files) | `ROM/269/24.DAT` to `ROM/269/25.DAT` | 519488 to 586560 |
| 38084 | `ROM/147/101.DAT` | 81968 |
| 38088 | `ROM/147/105.DAT` | 83776 |
| 49444 | `ROM/118/50.DAT` | 52224 |
| 49458–49459 (2 files) | `ROM/118/57.DAT` to `ROM/118/58.DAT` | 57984 to 149312 |
| 49463 | `ROM/118/62.DAT` | 270128 |
| 49472 | `ROM/118/64.DAT` | 38800 |
| 49478 | `ROM/118/70.DAT` | 140144 |
| 49504 | `ROM/118/82.DAT` | 39504 |
| 49508 | `ROM/118/86.DAT` | 53568 |
| 49554 | `ROM/314/69.DAT` | 197568 |
| 50191 | `ROM2/24/46.DAT` | 52224 |
| 50202–50203 (2 files) | `ROM2/24/53.DAT` to `ROM2/24/54.DAT` | 57984 to 149312 |
| 50207 | `ROM/119/68.DAT` | 270112 |
| 50213 | `ROM2/24/60.DAT` | 38800 |
| 50219 | `ROM2/24/66.DAT` | 140144 |
| 50239 | `ROM2/24/78.DAT` | 39504 |
| 50243 | `ROM2/24/82.DAT` | 53568 |
| 50479 | `ROM/156/13.DAT` | 92160 |
| 50517–50521 (5 files) | `ROM/161/8.DAT` to `ROM/161/12.DAT` | 110288 to 133312 |
| 50525 | `ROM/224/30.DAT` | 81504 |
| 50530 | `ROM/174/2.DAT` | 74560 |
| 50535 | `ROM/239/89.DAT` | 82192 |
| 50578 | `ROM3/9/3.DAT` | 237168 |
| 50723 | `ROM/155/56.DAT` | 112480 |
| 50770 | `ROM/158/79.DAT` | 237168 |
| 50830 | `ROM4/6/14.DAT` | 218160 |
| 50860 | `ROM/188/80.DAT` | 174784 |
| 50986 | `ROM/169/62.DAT` | 377152 |
| 51054 | `ROM/175/79.DAT` | 120176 |
| 51096–51097 (2 files) | `ROM/185/31.DAT` to `ROM/185/32.DAT` | 208800 to 244944 |
| 51204 | `ROM/123/116.DAT` | 187088 |
| 51217 | `ROM/128/63.DAT` | 190096 |
| 51219 | `ROM/128/65.DAT` | 59728 |
| 51281 | `ROM3/9/111.DAT` | 154720 |
| 51328 | `ROM/156/72.DAT` | 171120 |
| 51335 | `ROM/156/116.DAT` | 419520 |
| 51371–51379 (9 files) | `ROM/160/19.DAT` to `ROM/160/22.DAT` | 52880 to 100384 |
| 51402 | `ROM/164/70.DAT` | 22928 |
| 51554–51555 (2 files) | `ROM/222/81.DAT` to `ROM/222/82.DAT` | 117600 to 144592 |
| 51660–51661 (2 files) | `ROM/75/115.DAT` to `ROM/75/116.DAT` | 121264 to 177968 |
| 51663 | `ROM/75/118.DAT` | 157984 |
| 52786–52787 (2 files) | `ROM/333/58.DAT` to `ROM/343/15.DAT` | 72064 to 78000 |
| 56593 | `ROM/263/43.DAT` | 192384 |
| 56597 | `ROM/282/2.DAT` | 254864 |
| 56798 | `ROM/187/97.DAT` | 76896 |
| 56800 | `ROM/187/99.DAT` | 74768 |
| 56802–56804 (3 files) | `ROM/187/106.DAT` to `ROM/187/108.DAT` | 74768 to 74768 |
| 56834–56835 (2 files) | `ROM/195/118.DAT` to `ROM/195/119.DAT` | 78544 to 78592 |
| 56926 | `ROM/213/98.DAT` | 119344 |
| 56928 | `ROM/214/9.DAT` | 138384 |
| 60735 | `ROM/272/96.DAT` | 222864 |
| 60782 | `ROM/302/92.DAT` | 161328 |
| 60881–60882 (2 files) | `ROM/222/121.DAT` to `ROM/222/122.DAT` | 131936 to 197568 |
| 61036 | `ROM/261/51.DAT` | 453856 |
| 61038 | `ROM/261/53.DAT` | 449728 |
| 61041 | `ROM/262/2.DAT` | 615920 |
| 61185 | `ROM/272/118.DAT` | 232816 |
| 61204 | `ROM/279/3.DAT` | 724768 |
| 67408 | `ROM/218/123.DAT` | 89296 |
| 67478–67479 (2 files) | `ROM7/0/42.DAT` to `ROM7/0/43.DAT` | 290816 to 441024 |
| 67486 | `ROM7/0/50.DAT` | 431504 |
| 67495 | `ROM/222/43.DAT` | 154720 |
| 67502 | `ROM/223/109.DAT` | 1175568 |
| 67508 | `ROM/224/35.DAT` | 82128 |
| 67529 | `ROM/224/78.DAT` | 95888 |
| 67550 | `ROM8/0/39.DAT` | 217792 |
| 67559 | `ROM8/0/65.DAT` | 244528 |
| 70445 | `ROM/239/98.DAT` | 450864 |
| 70522 | `ROM/258/35.DAT` | 170512 |
| 70531 | `ROM/261/42.DAT` | 98144 |
| 70540 | `ROM/262/76.DAT` | 172464 |
| 83791 | `ROM/309/10.DAT` | 7957280 |
| 83891–83892 (2 files) | `ROM9/0/3.DAT` to `ROM9/0/4.DAT` | 10483984 to 12066608 |
| 83895–83897 (3 files) | `ROM9/0/7.DAT` to `ROM9/0/9.DAT` | 11094912 to 12394176 |
| 83901 | `ROM9/0/13.DAT` | 13424032 |
| 83903–83908 (6 files) | `ROM9/0/15.DAT` to `ROM9/0/20.DAT` | 6977344 to 11641360 |
| 83911–83912 (2 files) | `ROM9/0/23.DAT` to `ROM9/0/24.DAT` | 5276912 to 10753280 |
| 83915 | `ROM/309/10.DAT` | 7957280 |
| 83926–83927 (2 files) | `ROM/342/73.DAT` to `ROM/351/58.DAT` | 8063632 to 12242944 |
| 83935 | `ROM/1/5.DAT` | 6315264 |
| 86903 | `ROM9/7/87.DAT` | 332960 |
| 87092 | `ROM/318/120.DAT` | 268896 |
| 87138 | `ROM/323/113.DAT` | 415936 |
| 87167 | `ROM/322/21.DAT` | 144240 |
| 87182–87183 (2 files) | `ROM/337/90.DAT` to `ROM/337/91.DAT` | 67360 to 108176 |
| 87185–87186 (2 files) | `ROM/337/93.DAT` to `ROM/337/94.DAT` | 359184 to 360464 |
| 87282 | `ROM/338/18.DAT` | 427536 |
| 87350 | `ROM/363/90.DAT` | 50752 |
| 102487 | `ROM/378/108.DAT` | 227072 |

</details>
<!-- xidats:generated:end files -->
