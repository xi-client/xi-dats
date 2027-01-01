# Image sets (chunk type 0x31)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1427 files under 2159 file IDs, from 0 to 101693 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 1472 to 4315296 bytes |
| **Chunks** | 1667 |
<!-- xidats:generated:end info -->

## What it is

An image set names an indexed collection of menu shapes, including font glyphs, frames, icons, and color swatches.
Each shape contains zero or more textured quadrilaterals: four-corner drawing pieces.
The client registers sets during resource preparation and resolves their [texture keys](Chunk_20.md) when reading or refreshing shapes.
Draw routines use the corners, colors, texture rectangle, and blend settings together.

## Layout

All multibyte integers are little-endian; structures are packed with no implicit alignment.
Offsets start at the payload after the shared [16-byte resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct ImageSetHeader {            // 17 bytes
    char setKey[16];              // +0x00
    uint8_t referenceCount;       // +0x10
};
struct ImageSetReference {
    char referenceKey[16];        // +0x00
};
struct ShapeTableHeader {
    uint16_t shapeCount;          // +0x00
};
struct ShapeHeader {
    uint8_t quadCount;            // +0x00
};
struct ImageQuad {                 // 61 bytes
    int16_t vertexXY[4][2];       // +0x00; x0,y0,x1,y1,x2,y2,x3,y3
    int16_t textureWidth;         // +0x10
    int16_t textureHeight;        // +0x12
    int16_t textureLeft;          // +0x14
    int16_t textureTop;           // +0x16
    uint8_t mirrorFlags;          // +0x18
    uint8_t vertexRgba[4][4];     // +0x19; R,G,B,A per corner
    uint8_t blendEnabled;         // +0x29
    uint8_t blendMinuend;         // +0x2A
    uint8_t blendSubtrahend;      // +0x2B
    uint8_t blendAddend;          // +0x2C
    char textureKey[16];          // +0x2D
};
#pragma pack(pop)
```

| Part | Start and extent |
|---|---|
| Set header | Payload 0x00, 17 bytes. |
| Auxiliary name list | Payload 0x11; `referenceCount` consecutive 16-byte ImageSetReference records. |
| Shape count | Payload `17 + 16*referenceCount`, two bytes. |
| Shapes | Repeat ShapeHeader and its `quadCount` ImageQuad records `shapeCount` times. |
| Alignment tail | Remaining 0 to 15 bytes through the chunk end; preserve stored bytes. |

No alignment occurs between shapes or quads.
A zero quadCount consumes its one-byte ShapeHeader and retains the shape's index.
The client stores a null shape at that index.
With `Q` total quads and `S` shapes, the used payload length is `19 + 16*referenceCount + S + 61*Q`.
The 8,585,728 payload bytes divide into 8,562,832 structured bytes and 22,896 alignment bytes.
Two chunks have nonzero alignment bytes; tail byte values range from 0 to 255.

## Fields

Values cover **1,667 chunks in 1,427 physical DAT files**, with 2,915 auxiliary names, 20,464 shapes, and 138,755 quads.
File-ID aliases count once.

### ImageSetHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `setKey` | `char[16]` | Registry name; set lookup compares 16 bytes without case. | ASCII; fixed 16 bytes with space padding, no terminator; 1,102 distinct values; byte range 32 to 121. |
| 0x10 | `referenceCount` | `uint8_t` | Number of auxiliary names immediately following this header. | 1, 2, 3, 4, 5, 6, 9, 10, 11, 12, 15, 16, 17, 21, 22, 24, 25, 26, 27, 30, 35, 40, 41, 50, 51, 88, 242 names; client also accepts 0. |

### ImageSetReference

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `referenceKey` | `char[16]` | Saved auxiliary name; runtime quad lookup never reads this name. Each quad uses its own textureKey. | ASCII; fixed 16 bytes with space padding, no terminator; 1,484 distinct values; byte range 32 to 122. |

### ShapeTableHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `shapeCount` | `uint16_t` | Number of shapes; shape index selects a drawing or glyph shape. | 1, 2, 4, 6, 7, 8, 10, 12, 14, 16, 22, 23, 25, 29, 33, 37, 41, 42, 45, 47, 62, 68, 89, 98, 113, 115, 140, 142, 146, 192, 200, 218, 227, 236, 428, 433, 435, 507, 551, 581, 677, 687, 798, 859 shapes; client also accepts 0. |

### ShapeHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `quadCount` | `uint8_t` | Number of immediately following ImageQuad records. | 0 to 234 quads, integer step 1; 3 empty shapes. |

### ImageQuad

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `vertexXY` | `int16_t[4][2]` | Four local drawing-coordinate pairs in serialized order. | x: -912 to 1280; y: -848 to 816; integer pixel units before draw scaling. |
| 0x10 | `textureWidth` | `int16_t` | Horizontal extent of the source rectangle. | 1 to 1024 texels, integer step 1. |
| 0x12 | `textureHeight` | `int16_t` | Vertical extent of the source rectangle. | 1 to 1024 texels, integer step 1. |
| 0x14 | `textureLeft` | `int16_t` | Left source coordinate. | 0 to 772 texels, integer step 1. |
| 0x16 | `textureTop` | `int16_t` | Top source coordinate. | -1 to 482 texels, integer step 1; -1 remains a signed coordinate. |
| 0x18 | `mirrorFlags` | `uint8_t` | Reverse source U or V endpoints. | Bit flags: each number is the sum of the masks of the bits that are on. See mirror bits below. |
| 0x19 | `vertexRgba` | `uint8_t[4][4]` | Encoded red, green, blue, alpha intensities per corner. | Channel values below; each has integer step 1. |
| 0x29 | `blendEnabled` | `uint8_t` | Enables alpha blending when nonzero, unless the caller supplies an override. | 0 = disabled (2,397); 1 = enabled (136,358). |
| 0x2A | `blendMinuend` | `uint8_t` | First color term in the blend expression. | Selector table below. |
| 0x2B | `blendSubtrahend` | `uint8_t` | Subtracted color term in the blend expression. | Selector table below. |
| 0x2C | `blendAddend` | `uint8_t` | Color added after multiplication by source alpha. | Selector table below. |
| 0x2D | `textureKey` | `char[16]` | Texture name copied and lowercased before lookup; not an auxiliary-list index. | ASCII; fixed 16 bytes with space padding, no terminator; 1,482 distinct values; byte range 32 to 122. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x01 | Reverse U, the horizontal texture coordinate. | 1,576 |
| 1 | 0x02 | Reverse V, the vertical texture coordinate. | 904 |
| 2..7 | 0xFC | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, `mirrorFlags = 3 = 0x01 + 0x02` reverses both texture axes (622 quads).
Zero leaves both axes unchanged (136,897 quads); 954 quads reverse U alone and 282 reverse V alone.

| Channel | Stored values across all corners |
|---|---|
| red | 0, 32, 42, 45, 46, 48, 52, 56, 64, 72, 80, 84, 88, 96, 104, 127 |
| green | 0, 4, 24, 32, 48, 52, 56, 60, 61, 64, 72, 76, 80, 84, 88, 96, 104, 112, 127 |
| blue | 0, 12, 24, 31, 32, 42, 48, 52, 56, 64, 80, 84, 88, 89, 96, 104, 112, 127 |
| alpha | 0, 2, 6, 8, 16, 23, 24, 32, 46, 48, 56, 64, 72, 80, 88, 95, 96, 104, 112, 114, 127 |

| Field | Value | Meaning | Records |
|---|---|---|---|
| `blendMinuend` | 0 | Texture | 105,628 |
| `blendMinuend` | 1 | Frame | 70 |
| `blendMinuend` | 2 | Zero | 33,057 |
| `blendSubtrahend` | 0 | Texture | 33,109 |
| `blendSubtrahend` | 1 | Frame | 41,011 |
| `blendSubtrahend` | 2 | Zero | 64,635 |
| `blendAddend` | 0 | Texture | 48 |
| `blendAddend` | 1 | Frame | 136,397 |
| `blendAddend` | 2 | Zero | 2,310 |

The four corners are submitted as a triangle strip, two joined triangles using vertex order 0, 1, 2, 3.
Ordinary draws scale local corners and add the draw origin, with a half-pixel offset of -0.5.
The first-quad draw can instead use a rectangle supplied by the caller.
The source rectangle and destination corners are independent; textureWidth is not the destination quad width.
The client derives shape bounds from all four corners of every quad.

For an atlas of width `W` and height `H`, U endpoints are `textureLeft/W` and `(textureLeft+textureWidth)/W`.
V endpoints are `textureTop/H` and `(textureTop+textureHeight)/H`.
U's first endpoint goes to corners 0 and 2; its second goes to 1 and 3.
V's first endpoint goes to corners 0 and 1; its second goes to 2 and 3.
Mirror bits swap the corresponding two endpoints.

RGB bytes below 255 increase by one during loading; 255 stays 255.
Stored RGB 127 becomes intensity 128; stored zero becomes 1.
Stored alpha 0 is transparent; alpha 127 becomes 192 after the conversion below.
Alpha 0 and 255 stay unchanged; other alpha bytes become `trunc(min(255, (alpha+1)*1.5))`.
The runtime color word is `A<<24 | R<<16 | G<<8 | B`.
Font-glyph extraction reads the first quad's UVs and subtracts one from its corner-derived width and height.
Name-color and HP-color lookup read the adjusted corner colors.

The selector names describe the terms of `(minuend - subtrahend) * sourceAlpha + addend`.
The table includes every selector combination the client handles; counts cover quads with blending enabled.
Here `T` is modulated texture RGB, `F` is framebuffer RGB, and `A` is source alpha from 0 to 1.

| Minuend / subtrahend / addend | Draw result | Records with blending enabled |
|---|---|---|
| 0 / 0 / 0 | Keeps the current blend factors. | 0 |
| 0 / 0 / 1 | Keeps the current blend factors. | 0 |
| 0 / 0 / 2 | Keeps the current blend factors. | 0 |
| 0 / 1 / 0 | `T - F*A` with subtraction support; otherwise blending off, `T`. | 0 |
| 0 / 1 / 1 | `T*A + F*(1-A)` | 40,831 |
| 0 / 1 / 2 | Keeps the current blend factors. | 0 |
| 0 / 2 / 0 | Blending off; `T`. | 24 |
| 0 / 2 / 1 | `T*A + F` | 60,249 |
| 0 / 2 / 2 | `T*A` | 2,145 |
| 1 / 0 / 0 | `T*(1-A) + F*A`. | 0 |
| 1 / 0 / 1 | `F - T*A`; reverse subtraction or an extra inversion pass. | 52 |
| 1 / 0 / 2 | Keeps the current blend factors. | 0 |
| 1 / 1 / 0 | Blending off; `T`. | 0 |
| 1 / 1 / 1 | Keeps the current blend factors. | 0 |
| 1 / 1 / 2 | Keeps the current blend factors. | 0 |
| 1 / 2 / 0 | `T + F*A`. | 0 |
| 1 / 2 / 1 | `T*F + F*A`. | 0 |
| 1 / 2 / 2 | `F*A`. | 0 |
| 2 / 0 / 0 | No effect on blend factors; keeps the current factors. | 24 |
| 2 / 0 / 1 | `F - T*A`; reverse subtraction or an extra inversion pass. | 33,027 |
| 2 / 0 / 2 | No effect on blend factors; keeps the current factors. | 6 |
| 2 / 1 / 0 | `T - F*A` with subtraction support; otherwise blending off, `T`. | 0 |
| 2 / 1 / 1 | `F*(1-A)` with subtraction support; otherwise blending off, `T`. | 0 |
| 2 / 1 / 2 | Keeps the current blend factors. | 0 |
| 2 / 2 / 0 | Keeps the current blend factors. | 0 |
| 2 / 2 / 1 | Keeps the current blend factors. | 0 |
| 2 / 2 / 2 | Keeps the current blend factors. | 0 |

Color results are clamped by the graphics device.
For blendEnabled 0, the three selector bytes have no effect and blending stays off.
Other nonzero blendEnabled values also enable blending; none occur in the files.
A selector from 3 to 255 leaves the blend factors unchanged; none occur in the files.
Mirror bits 2 through 7 have no effect on texture coordinates.

## Reading it

1. Walk the resource container and select type 0x31.
2. Read the set key, auxiliary-name count, and that many 16-byte names.
3. Read the two-byte shape count, then each one-byte quad count and its 61-byte quads.
4. Keep empty shapes in the index sequence; preserve trailing alignment bytes.
5. Resolve each quad's own lowercase texture key, normalize its texel rectangle, and apply mirror bits.
6. Apply the color conversion and stored blend selectors when drawing the quad.

This complete sample returns each shape's records, including empty shapes and the stored tail.
It accepts a DAT path on the command line.

```python
import struct
import sys

def read_dat(path, emit=print):
    data = open(path, 'rb').read()
    pos = 0
    while pos < len(data):
        word = struct.unpack_from('<I', data, pos+4)[0]
        size = ((word >> 7) & 0x7ffff)*16
        assert size >= 16 and pos+size <= len(data)
        if word & 127 == 0x31:
            b = data[pos+16:pos+size]
            key, count = b[:16], b[16]
            refs = [b[17+16*i:33+16*i] for i in range(count)]
            p = 17+16*count
            shape_count = struct.unpack_from('<H', b, p)[0]
            p += 2
            shapes = []
            for _ in range(shape_count):
                quad_count = b[p]
                p += 1
                shape = []
                for _ in range(quad_count):
                    v = struct.unpack_from('<12h21B16s', b, p)
                    shape.append({'xy': v[:8], 'texel_rectangle': v[8:12],
                                  'mirrors': v[12], 'rgba': v[13:29],
                                  'blend': v[29:33], 'texture': v[33]})
                    p += 61
                shapes.append(shape)
            assert 0 <= len(b)-p <= 15
            emit((key, refs, shapes, b[p:]))
        pos += size
    assert pos == len(data)

if __name__ == '__main__':
    read_dat(sys.argv[1])
```

## Not known yet

The auxiliary names are copied into list nodes but never used as texture lookup keys. Quads resolve their own textureKey values.

## Client functions

Addresses identify image SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the image-set resource for type 0x31. |
| `0x10071EF0` | Copies the serialized resource and payload. |
| `0x1011F500` | Registers the image-set payload during preparation. |
| `0x10121810` | Allocates and appends the registered set. |
| `0x1011F630` | Reads the set key, auxiliary names, shape count, and shapes. |
| `0x1011F780` | Copies bytes and advances the set parser's cursor. |
| `0x1011F8E0` | Reads quad counts, loads each quad, and computes shape bounds. |
| `0x1011FA30` | Copies bytes and advances the quad parser's cursor. |
| `0x1011FA60` | Reads all quad fields and adjusts vertex colors. |
| `0x1011FC50` | Resolves the texture name and computes normalized, mirrored UVs. |
| `0x1011F570` | Destroys the auxiliary name list and the counted shapes. |
| `0x1011F870` | Destroys a shape's quad list. |
| `0x10121850` | Finds a set by name, removes it, and releases its shapes. |
| `0x1011F520` | Removes a registered set using its stored name. |
| `0x10121970` | Finds a set by case-insensitive 16-byte name for removal. |
| `0x101219D0` | Finds the shape table by case-insensitive set name. |
| `0x10121A30` | Searches set names from the end of the registry. |
| `0x10121ED0` | Refreshes registered image sets after a frame-resource change. |
| `0x1011F820` | Visits every nonempty shape to refresh texture bindings. |
| `0x101215F0` | Refreshes each quad's texture and UVs. |
| `0x10121A90` | Selects font glyph shapes and copies their first-quad geometry. |
| `0x10121CB0` | Selects damage-number glyph shapes and copies first-quad geometry. |
| `0x10121000` | Reads first-quad UVs and corner dimensions for font glyphs. |
| `0x10121080` | Returns an adjusted corner color for names or HP display. |
| `0x1011F7B0` | Draws an indexed shape at unit scale. |
| `0x1011F7F0` | Returns an indexed shape. |
| `0x1011F810` | Returns the set's shape table. |
| `0x101210E0` | Draws a shape's quads using stored geometry and caller tint. |
| `0x10121170` | Draws a selected range of quads. |
| `0x10121200` | Draws quads with optional scaling about shape bounds. |
| `0x10121360` | Draws quads with explicit scale and color. |
| `0x10121480` | Draws quads with rotation. |
| `0x101214F0` | Draws quads with a supplied transform. |
| `0x10121580` | Draws the first quad with optional dimension overrides. |
| `0x1011FD80` | Draws corners with a screen origin and stored blend selectors. |
| `0x1011FF00` | Scales, tints, clips, and draws a quad. |
| `0x101202F0` | Builds a rotation transform for a quad. |
| `0x10120360` | Reads signed corners and blend selectors for transformed drawing. |
| `0x101204E0` | Draws a scaled quad using stored or overridden source dimensions. |
| `0x10120850` | Draws prepared vertices with stored blend selectors. |
| `0x10120880` | Applies blendEnabled and the three color selectors, then draws a triangle strip. |
| `0x1023C800` | Selects glyph shapes from text and advances by their corner-derived width. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 0–2 (3 files) | `ROM/0/0.DAT` to `ROM/0/2.DAT` | 339696 to 3753968 |
| 13–21 (9 files) | `ROM/0/13.DAT` to `ROM/0/21.DAT` | 10880 to 16464 |
| 78–79 (2 files) | `ROM/118/111.DAT` to `ROM/118/112.DAT` | 416016 to 4060608 |
| 92 | `ROM/216/123.DAT` | 94160 |
| 5312–5541 (230 files) | `ROM/17/23.DAT` to `ROM/18/124.DAT` | 16656 to 263424 |
| 5606–5748 (143 files) | `ROM/282/121.DAT` to `ROM/284/6.DAT` | 262416 to 262416 |
| 39531–39542 (12 files) | `ROM/91/14.DAT` to `ROM/119/51.DAT` | 131552 to 4315296 |
| 39551 | `ROM/280/15.DAT` | 403904 |
| 39560 | `ROM/324/95.DAT` | 103984 |
| 39631–39758 (128 files) | `ROM/91/17.DAT` to `ROM/92/16.DAT` | 131344 to 131344 |
| 53295–53658 (364 files) | `ROM/284/15.DAT` to `ROM/342/69.DAT` | 1472 to 262416 |
| 54295–54409 (115 files) | `ROM/303/15.DAT` to `ROM/348/119.DAT` | 65808 to 262432 |
| 54412–54444 (33 files) | `ROM/369/31.DAT` to `ROM/377/106.DAT` | 262416 to 1048848 |
| 55745–55747 (3 files) | `ROM/176/74.DAT` to `ROM/176/76.DAT` | 182176 to 4045984 |
| 56165–56167 (3 files) | `ROM/178/13.DAT` to `ROM/178/15.DAT` | 177840 to 4017008 |
| 100497 | `ROM/349/120.DAT` | 48192 |
| 100539–101093 (555 files) | `ROM/333/52.DAT` to `ROM/342/34.DAT` | 1048848 to 1049856 |
| 101139–101693 (555 files) | `ROM/333/93.DAT` to `ROM/342/67.DAT` | 1048848 to 1049856 |
<!-- xidats:generated:end files -->
