# Textures (chunk type 0x20)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 36583 files under 49407 file IDs, from 0 to 109399 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 416 to 15495456 bytes |
| **Chunks** | 117177 |
<!-- xidats:generated:end info -->

## What it is

This chunk supplies named images for models, effects, menus, and fonts.
The client registers each image during resource preparation and uploads its pixels when the texture is needed.
A texture is an image applied to a drawn surface.
[Bitmap images](Chunk_1B.md) use the same reader; [image sets](Chunk_31.md) select rectangles from these textures.

## Layout

Integers are little-endian, and structures are packed.
Offsets start at the payload, after the shared [16-byte resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct TextureHeader {                 // 57 bytes
    uint8_t flags;                    // +0x00
    char key[16];                     // +0x01
    uint32_t headerSize;              // +0x11
    uint32_t width;                   // +0x15
    uint32_t height;                  // +0x19
    uint16_t planes;                  // +0x1D
    uint16_t bitsPerPixel;            // +0x1F
    uint32_t compression;             // +0x21
    uint32_t imageSize;               // +0x25
    uint32_t xPixelsPerMeter;         // +0x29
    uint32_t yPixelsPerMeter;         // +0x2D
    uint32_t colorsUsed;              // +0x31
    uint32_t outputFormat;            // +0x35
};
struct Variant3Selector {
    uint32_t kind;                    // +0x00; at payload +0x39
};
struct CompressedHeader {              // after the four-byte format marker
    uint32_t byteCount;               // +0x00
    uint32_t rowPitch;                // +0x04
};
struct Color16 {
    uint16_t argb1555;                // +0x00
};
struct Color24 {
    uint8_t blue;                     // +0x00
    uint8_t green;                    // +0x01
    uint8_t red;                      // +0x02
};
struct Color32 {
    uint8_t blue;                     // +0x00
    uint8_t green;                    // +0x01
    uint8_t red;                      // +0x02
    uint8_t alpha;                    // +0x03
};
struct Dxt1Block {                     // 8 bytes, 4 by 4 pixels
    uint16_t color0;                  // +0x00; RGB565
    uint16_t color1;                  // +0x02; RGB565
    uint32_t colorCodes;              // +0x04
};
struct Dxt3Block {                     // 16 bytes, 4 by 4 pixels
    uint64_t alphaCodes;              // +0x00
    uint16_t color0;                  // +0x08; RGB565
    uint16_t color1;                  // +0x0A; RGB565
    uint32_t colorCodes;              // +0x0C
};
#pragma pack(pop)
```

Let `variant = (flags >> 4) & 7`, `N = width * height`, and `P = 57`.
The client uses only the low 16 bits of each dimension and low byte of each format field.
The remaining bitmap header follows the Windows BITMAPINFOHEADER arrangement; `outputFormat` reuses its final word.

| Variant | Bytes after TextureHeader |
|---|---|
| 0 or 1 | Palette when indexed, then raw pixels; an optional compressed image follows raw pixels when flag 7 is set. |
| 2 | Four-byte format marker, CompressedHeader, then compressed blocks; a zero marker stores no compressed image. |
| 3 | Variant3Selector, palette when indexed, raw pixels, then optional compressed image when flag 7 is set. |
| 4 to 7 | No image selection by this reader. |

For variant 3, add four to `P` before reading palette or pixels.
A palette contains `1 << bitsPerPixel` entries when `bitsPerPixel` is 4 or 8.
Its byte length is `(1 << bitsPerPixel) * outputFormat / 8`.
Raw pixels immediately follow that palette, or start at `P` when not indexed.
Their byte length is `(N * bitsPerPixel + 7) // 8`, with no row padding.
For variants 0, 1, and 3, the optional marker starts immediately after those raw bytes.
The client selects `1TXD` or `3TXD` only when the corresponding device support is enabled and flag 7 is set.
The selected stream starts with CompressedHeader; its blocks follow eight bytes later.
Compressed block rows run from top to bottom, with blocks from left to right.
A block occupies at least four columns and four rows, including for smaller images.
`rowPitch == ceil(width / 4) * blockBytes` and `byteCount == rowPitch * ceil(height / 4)` in the files.
Lower-resolution texture levels are generated during upload; they are not part of that block span.
The client also reads `byteCount` as a nonzero availability flag.

## Fields

Values cover **118,852 chunks in 36,977 physical DAT files**, including installed paths without a file-ID mapping.
File-ID aliases count once.

### TextureHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `flags` | `uint8_t` | Variant and optional compressed-image selection. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below; bits 4..6 together form the variant selector. |
| 0x01 | `key` | `char[16]` | Exact texture-registry key; first eight bytes are group, last eight are name. | 52,098 distinct values; fixed 16 bytes, space padding, no terminator; byte range 32 to 148; ASCII names and non-ASCII byte names occur. |
| 0x11 | `headerSize` | `uint32_t` | BITMAPINFOHEADER biSize; serialized header length in bytes. Texture reader advances a fixed 40-byte metadata block. | 40 bytes in every chunk. |
| 0x15 | `width` | `uint32_t` | Image width. | 2, 8, 16, 32, 64, 128, 256, 512, 1024 pixels; powers of two. |
| 0x19 | `height` | `uint32_t` | Image height. | 1, 8, 16, 32, 64, 128, 256, 512, 1024, 2048 pixels; powers of two. |
| 0x1D | `planes` | `uint16_t` | BITMAPINFOHEADER biPlanes; bitmap color-plane count. | 1 in every chunk. |
| 0x1F | `bitsPerPixel` | `uint16_t` | Raw image depth; compressed variant 2 retains this metadata. | Format values below; client also accepts 24. |
| 0x21 | `compression` | `uint32_t` | BITMAPINFOHEADER biCompression; bitmap compression identifier. This path chooses compression using variant and DXT marker. | 0 in every chunk. |
| 0x25 | `imageSize` | `uint32_t` | BITMAPINFOHEADER biSizeImage; bitmap image byte length. This path derives raw span from dimensions and depth. | 0 in every chunk. |
| 0x29 | `xPixelsPerMeter` | `uint32_t` | BITMAPINFOHEADER biXPelsPerMeter; horizontal bitmap resolution in pixels per metre. | 0 pixels per metre in every chunk. |
| 0x2D | `yPixelsPerMeter` | `uint32_t` | BITMAPINFOHEADER biYPelsPerMeter; vertical bitmap resolution in pixels per metre. | 0 pixels per metre in every chunk. |
| 0x31 | `colorsUsed` | `uint32_t` | BITMAPINFOHEADER biClrUsed; declared palette-color count. This path sizes the palette from indexed depth. | 0 in every chunk. |
| 0x35 | `outputFormat` | `uint32_t` | Palette entry width and uncompressed upload format. | Formats and counts immediately below. |

| Value | Meaning | Records |
|---|---|---|
| 16 | 16-bit A1R5G5B5 pixels or palette entries; raw-image compression uses DXT1. | 381 |
| 24 | 24-bit BGR pixels or three-byte palette spacing; upload uses 32-bit A8R8G8B8, and raw-image compression uses DXT3. | 0 |
| 32 | 32-bit BGRA pixels or palette entries; raw-image compression uses DXT3. | 118,471 |

The bitmap texture reader copies width, height, source depth, and output format from the 40-byte bitmap metadata block, then advances by 40 bytes.

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x01` | Stored, not used by the client. | Not interpreted by current client bitmap paths; preserved in the resource byte. Only bits 4..6 and bit 7 reach texture selection. |
| 2 | `0x04` | Stored, not used by the client. | Not interpreted by current client bitmap paths; preserved in the resource byte. Only bits 4..6 and bit 7 reach texture selection. |
| 4 | `0x10` | Adds 1 to the variant selector. | 7,578 |
| 5 | `0x20` | Adds 2 to the variant selector. | 118,350 |
| 7 | `0x80` | Enable optional compressed-image selection | 118,623 |
| 6 | `0x40` | Adds 4 to the variant selector; never set in the files. | 0 |
| 1, 3 | `0x0A` | Never set, not used by the client. | Not interpreted by current client bitmap paths; preserved in the resource byte. Only bits 4..6 and bit 7 reach texture selection. |

Bits 4 through 6 form one integer selector, not three independent switches.
For example, `161 = 0x01 + 0x20 + 0x80`: stored bit 0, variant 2, and compressed-image selection.

| Variant | Meaning | Records |
|---|---|---|
| 0 | Raw bitmap | 500 |
| 2 | Explicit compressed stream | 110,774 |
| 3 | Raw bitmap with compression policy | 7,576 |
| 1 | Same raw layout as variant 0; accepted by client. | 2 |
| 4 | No effect on image selection. | 0 | Reports a bitmap-version diagnostic during preparation; image selection returns after copying key and size/format metadata, without assigning image data. 
| 5 | No effect on image selection. | 0 | Reports a bitmap-version diagnostic during preparation; image selection returns after copying key and size/format metadata, without assigning image data. 
| 6 | No effect on image selection. | 0 | Reports a bitmap-version diagnostic during preparation; image selection returns after copying key and size/format metadata, without assigning image data. 
| 7 | No effect on image selection. | 0 | Reports a bitmap-version diagnostic during preparation; image selection returns after copying key and size/format metadata, without assigning image data. 

| bitsPerPixel | Raw layout | Records |
|---|---|---|
| 4 | Two palette indexes per byte, high nibble first. | 191 |
| 8 | One palette index per byte. | 115,166 |
| 16 | Two-byte little-endian A1R5G5B5 pixel. | 128 |
| 32 | Four bytes per pixel, B, G, R, A. | 3,367 |
| 24 | Three bytes per pixel, B, G, R. | 0 |

| Variant | bitsPerPixel | outputFormat | Chunks |
|---|---|---|---|
| 0 | 32 | 32 | 2 |
| 0 | 8 | 16 | 6 |
| 0 | 8 | 32 | 492 |
| 1 | 8 | 32 | 2 |
| 2 | 16 | 16 | 128 |
| 2 | 32 | 32 | 3,360 |
| 2 | 4 | 16 | 126 |
| 2 | 4 | 32 | 53 |
| 2 | 8 | 16 | 121 |
| 2 | 8 | 32 | 106,986 |
| 3 | 32 | 32 | 5 |
| 3 | 4 | 32 | 12 |
| 3 | 8 | 32 | 7,559 |

### Variant3Selector

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `kind` | `uint32_t` | Low nibble chooses texture compression policy. | Values and counts below; upper 28 bits always 0. |

| Value | Meaning | Records |
|---|---|---|
| 0 | Compress raw image | 32 |
| 1 | Use compression threshold | 6,183 |
| 2 | Use compression threshold | 1,016 |
| 3 | Use compression threshold | 3 |
| 4 | Use compression threshold | 0 |
| 5 | Use compression threshold | 0 |
| 6 | Use compression threshold | 0 |
| 7 | Use compression threshold | 0 |
| 8 | Use compression threshold | 0 |
| 9 | Keep image uncompressed | 133 |
| 10 | Keep raw image uncompressed while kind-10 switch is nonzero | 209 |
| 11 | Use compression threshold | 0 |
| 12 | Use compression threshold | 0 |
| 13 | Use compression threshold | 0 |
| 14 | Use compression threshold | 0 |
| 15 | Use compression threshold | 0 |

The client accepts selector values 0 to 15; only the low nibble has an effect.
For a raw image, kinds other than 0, 9, and 10 remain uncompressed when kind is at most the compression threshold.
Larger kinds select compression.
A supported stored compressed image takes precedence over the threshold and kind-10 switch; kind 9 bypasses compression.
The client starts that threshold at 1 and the kind-10 uncompressed switch at 1.
The switch and threshold are runtime settings, not stored fields.

### Format marker and CompressedHeader

| Marker bytes | Meaning | Records |
|---|---|---|
| `00 00 00 00` | No compressed image | 3 |
| `1TXD` | DXT1: 4-by-4 blocks with color and optional one-bit transparency. | 375 |
| `3TXD` | DXT3: 4-by-4 blocks with color and four-bit alpha per pixel. | 110,669 |
| `2TXD` | No effect on image selection. | 0 | Recognized DXT tag-table entry; compressed selection accepts only DXT1 and DXT3, so this marker does not select a compressed stream in this path. 
| `4TXD` | No effect on image selection. | 0 | Recognized DXT tag-table entry; compressed selection accepts only DXT1 and DXT3, so this marker does not select a compressed stream in this path. 
| `5TXD` | No effect on image selection. | 0 | Recognized DXT tag-table entry; compressed selection accepts only DXT1 and DXT3, so this marker does not select a compressed stream in this path. 

7,576 raw variant-3 chunks have no complete marker after their pixels.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `byteCount` | `uint32_t` | Block data byte length; nonzero enables compressed upload. | 16, 64, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536, 131072, 262144, 524288, 1048576, 2097152 bytes; equals block span in every stored compressed image. |
| 0x04 | `rowPitch` | `uint32_t` | Byte stride between compressed block rows. | 16, 32, 64, 128, 256, 512, 1024, 2048, 4096 bytes; equals block columns times 8 for DXT1, times 16 for DXT3. |

### Pixel and palette layouts

Raw rows are bottom-up: the first stored row is the bottom image row.
Four-bit indexes take the high nibble first, then the low nibble; eight-bit indexes take one byte each.
The client accepts index values 0 to 15 and 0 to 255 respectively.
For output format 16, each palette entry or direct pixel is a little-endian A1R5G5B5 word.
Bits 0..4 are blue, 5..9 green, 10..14 red, and 15 alpha.
For output format 32, each palette entry or direct pixel is four bytes B, G, R, A.
Palette alpha is copied without the image-set color adjustment.
For direct 24-bit pixels, the client reads B, G, R and supplies alpha 128 for 32-bit output.
The output-format-24 indexed path advances past three-byte palette entries but accesses four-byte colors.
No installed chunk uses output format 24.
For direct 16-bit input converted to 32-bit output, red comes from source bit 15 and destination alpha is left unchanged.

### Color16

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `argb1555` | `uint16_t` | Packed A1R5G5B5 palette entry or pixel. | Client accepts 0 to 65535; stored raw 16-bit palettes 0 to 65535. |

### Color24

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `blue` | `uint8_t` | Blue intensity. | Client accepts 0 to 255; no stored raw 24-bit images. |
| 0x01 | `green` | `uint8_t` | Green intensity. | Client accepts 0 to 255; no stored raw 24-bit images. |
| 0x02 | `red` | `uint8_t` | Red intensity. | Client accepts 0 to 255; no stored raw 24-bit images. |

### Color32

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `blue` | `uint8_t` | Blue intensity. | 0 to 255 in raw pixels; 0 to 255 in raw palettes. |
| 0x01 | `green` | `uint8_t` | Green intensity. | 0 to 255 in raw pixels; 0 to 255 in raw palettes. |
| 0x02 | `red` | `uint8_t` | Red intensity. | 0 to 255 in raw pixels; 0 to 255 in raw palettes. |
| 0x03 | `alpha` | `uint8_t` | Alpha intensity. | 0 to 255 in raw pixels; 0 to 255 in raw palettes. |

DXT1 and DXT3 use RGB565 endpoints: bits 0..4 blue, 5..10 green, 11..15 red.

### Dxt1Block

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `color0` | `uint16_t` | First RGB565 endpoint. | 0 to 65535, integer step 1 in the files. |
| 0x02 | `color1` | `uint16_t` | Second RGB565 endpoint. | 0 to 65535, integer step 1 in the files. |
| 0x04 | `colorCodes` | `uint32_t` | Sixteen 2-bit selectors; pixel `(x,y)` uses bits `2*(4*y+x)`. | 0 to 4294967295 in the files; each selector accepts 0 to 3. |

### Dxt3Block

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `alphaCodes` | `uint64_t` | Sixteen 4-bit alphas; pixel `(x,y)` uses bits `4*(4*y+x)`. | 0 to 18446744073709551615 in the files; nibbles 0 to 15, multiplied by 17 for 8-bit alpha. |
| 0x08 | `color0` | `uint16_t` | First RGB565 endpoint. | 0 to 65535, integer step 1 in the files. |
| 0x0A | `color1` | `uint16_t` | Second RGB565 endpoint. | 0 to 65535, integer step 1 in the files. |
| 0x0C | `colorCodes` | `uint32_t` | Sixteen 2-bit selectors, same pixel order as DXT1. | 0 to 4294967295 in the files; each selector accepts 0 to 3. |

DXT1 codes 0 and 1 select the endpoints.
When `color0 > color1`, codes 2 and 3 select the 2:1 and 1:2 endpoint mixtures.
Otherwise code 2 selects their average and code 3 is transparent black.
DXT3 always uses the four-color mixture rule and its separate explicit alpha.
These are the standard [DXT1 block layout](https://learn.microsoft.com/en-us/windows/win32/direct3d9/opaque-and-1-bit-alpha-textures) and [DXT3 alpha layout](https://learn.microsoft.com/en-us/windows/win32/direct3d9/textures-with-alpha-channels).

A group of `cubemap ` selects face 5, the negative-Z face, of a cube texture.
The upload fills the other five faces with black and generates the selected face's lower-resolution levels.

### Stored remainder

All 2,197,379,872 payload bytes divide into 2,196,013,216 header/image bytes and 1,366,656 remainder bytes.
The remainder is 3 bytes (7,579 chunks), 7 (203), 11 (111,044), 519 (6), or 5,895 (20).
2,766 remainders contain nonzero bytes; their byte range is 0 to 255.
The six 519-byte remainders are zero and follow raw 16-bit-palette images.
The twenty 5,895-byte remainders follow raw variant-0 images in `ROM/0/110.DAT` and `ROM/0/111.DAT`.
Preserve these bytes separately from the selected image; they exceed ordinary alignment in those 26 chunks.

## Reading it

1. Walk the resource container and select type 0x20.
2. Read the 57-byte header and derive variant from flags.
3. Locate palette, raw pixels, and optional compressed stream using the layout above.
4. Read compressed blocks using marker format and stored pitch; keep raw and compressed images separate when both exist.
5. Preserve every byte after the image span when writing the chunk back.

This complete sample reports each image span and preserves its remainder.
It accepts a DAT path on the command line.

```python
import struct
import sys

def read_dat(path, emit=print):
    data = open(path, 'rb').read()
    pos = 0
    while pos < len(data):
        word = struct.unpack_from('<I', data, pos + 4)[0]
        size = ((word >> 7) & 0x7ffff) * 16
        assert size >= 16 and pos + size <= len(data)
        if word & 127 in (0x20, 0x1b):
            b = data[pos+16:pos+size]
            flags = b[0]
            variant = (flags >> 4) & 7
            width, height = struct.unpack_from('<II', b, 21)
            depth = struct.unpack_from('<H', b, 31)[0]
            fmt = struct.unpack_from('<I', b, 53)[0]
            p = 57
            kind = None
            if variant == 3:
                kind = struct.unpack_from('<I', b, p)[0]
                p += 4
            raw = palette = None
            if variant in (0, 1, 3):
                palette_size = (1 << depth)*fmt//8 if depth in (4, 8) else 0
                palette = b[p:p+palette_size]
                p += palette_size
                raw_size = (width*height*depth+7)//8
                raw = b[p:p+raw_size]
                assert len(raw) == raw_size
                p += raw_size
            elif variant != 2:
                raise ValueError('Unsupported variant')
            tag = b[p:p+4]
            compressed = None
            if flags & 128 and tag in (b'1TXD', b'3TXD'):
                count, pitch = struct.unpack_from('<II', b, p+4)
                block_size = 8 if tag == b'1TXD' else 16
                assert pitch == max(1, (width+3)//4)*block_size
                assert count == pitch*max(1, (height+3)//4)
                compressed = b[p+12:p+12+count]
                assert len(compressed) == count
                p += 12+count
            elif variant == 2:
                assert tag == bytes(4)
                p += 4
            emit((pos, b[1:17], width, height, kind, palette, raw,
                  tag, compressed, b[p:]))
        pos += size
    assert pos == len(data)

if __name__ == '__main__':
    read_dat(sys.argv[1])
```

## Not known yet

Not interpreted by current client bitmap paths; preserved in the resource byte. Only bits 4..6 and bit 7 reach texture selection.
- Original text encoding of non-ASCII texture keys; runtime lookup uses raw 16-byte keys.
Going by the values, the extra 512-byte and 5,888-byte regions are exporter buffer residue beyond ordinary alignment. All six 512-byte-extra regions are zero. All twenty 5,888-byte-extra regions share the same bytes despite different selected-image dimensions, starting with a duplicate of the first `hako_1` palette. Preserve them separately; the examined bitmap-selection path does not select them as another image.
- Intended behavior of indexed output format 24, which no installed file uses; selector reserves three bytes per palette entry while upload indexes four-byte colors.

## Client functions

Addresses identify image SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the bitmap resource for both 0x20 and 0x1B. |
| `0x10071EF0` | Copies the serialized resource and payload. |
| `0x100178B0` | Sets the default compression threshold and kind-10 switch. |
| `0x1001D800` | Looks up or registers the texture by key during preparation. |
| `0x1001D8E0` | Binds the resource, variant, and selection bit to its texture entry. |
| `0x1001D940` | Reads dimensions, palette layout, selector, and optional DXT marker. |
| `0x10039A80` | Selects upload format, compression policy, and regular or cube texture. |
| `0x10039E50` | Decodes raw pixels or uploads compressed blocks and generates lower-resolution levels. |
| `0x10039A60` | Uploads the pixels again on texture reload. |
| `0x1001DBD0` | Uses the stored key to release the registered texture. |
| `0x1001DC30` | Uses the stored key to rebind the texture after resource relocation. |
| `0x1001DC70` | Uses the key to draw a texture preview. |
| `0x10039810` | Copies the complete 16-byte key. |
| `0x100398E0` | Stores the key in texture state. |
| `0x1003AEA0` | Compares the texture key and owner during lookup. |
| `0x1003AF10` | Looks up a texture using all 16 key bytes. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0–2 (3 files) | `ROM/0/0.DAT` to `ROM/0/2.DAT` | 339696 to 3753968 |
| 13–21 (9 files) | `ROM/0/13.DAT` to `ROM/0/21.DAT` | 10880 to 16464 |
| 78–79 (2 files) | `ROM/118/111.DAT` to `ROM/118/112.DAT` | 416016 to 4060608 |
| 92 | `ROM/216/123.DAT` | 94160 |
| 100–506 (407 files) | `ROM/0/28.DAT` to `ROM/2/44.DAT` | 319184 to 15495456 |
| 508–536 (29 files) | `ROM/2/46.DAT` to `ROM/2/70.DAT` | 379296 to 1408176 |
| 538–582 (45 files) | `ROM/2/72.DAT` to `ROM/2/111.DAT` | 341184 to 1506608 |
| 584–591 (8 files) | `ROM/2/113.DAT` to `ROM/2/119.DAT` | 653904 to 1350496 |
| 593–617 (25 files) | `ROM/2/121.DAT` to `ROM2/15/123.DAT` | 229904 to 5832000 |
| 619–621 (3 files) | `ROM2/16/2.DAT` to `ROM2/16/4.DAT` | 590640 to 7184656 |
| 624–690 (67 files) | `ROM2/21/117.DAT` to `ROM9/3/85.DAT` | 197088 to 10780304 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 700 | `ROM/0/40.DAT` | 1299696 |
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
| 1541–1598 (58 files) | `ROM/4/87.DAT` to `ROM/151/84.DAT` | 50896 to 1068960 |
| 1600–1602 (3 files) | `ROM/4/127.DAT` to `ROM/95/68.DAT` | 245680 to 263424 |
| 1604–1625 (22 files) | `ROM/5/1.DAT` to `ROM/154/107.DAT` | 72768 to 741888 |
| 1627–1660 (34 files) | `ROM/142/93.DAT` to `ROM/128/78.DAT` | 59792 to 1158896 |
| 1664–1770 (107 files) | `ROM/5/33.DAT` to `ROM/136/29.DAT` | 76816 to 1256192 |
| 1776–1811 (36 files) | `ROM/5/109.DAT` to `ROM/6/16.DAT` | 419216 to 942224 |
| 1816–1817 (2 files) | `ROM/288/84.DAT` to `ROM/288/85.DAT` | 846976 to 1300432 |
| 1823 | `ROM/313/36.DAT` | 290480 |
| 1826 | `ROM/258/57.DAT` | 1515504 |
| 1828–1852 (25 files) | `ROM/249/53.DAT` to `ROM/6/53.DAT` | 563232 to 1623520 |
| 1864 | `ROM/6/54.DAT` | 325424 |
| 1869–2021 (153 files) | `ROM/9/90.DAT` to `ROM/146/71.DAT` | 67040 to 2064032 |
| 2024–2059 (36 files) | `ROM/130/95.DAT` to `ROM/130/107.DAT` | 105152 to 769664 |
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
| 2300–2311 (12 files) | `ROM/9/5.DAT` to `ROM/9/14.DAT` | 469600 to 1019008 |
| 2315 | `ROM/9/18.DAT` | 482256 |
| 2319 | `ROM/9/22.DAT` | 538976 |
| 2344–2392 (49 files) | `ROM3/7/93.DAT` to `ROM/9/51.DAT` | 46784 to 3695280 |
| 2396–2449 (54 files) | `ROM/9/56.DAT` to `ROM3/10/34.DAT` | 41280 to 1634608 |
| 2451–2452 (2 files) | `ROM3/10/36.DAT` to `ROM/258/59.DAT` | 1422000 to 1422272 |
| 2454–2455 (2 files) | `ROM3/10/39.DAT` to `ROM/258/60.DAT` | 1618912 to 1638336 |
| 2457–2458 (2 files) | `ROM/258/61.DAT` to `ROM/258/62.DAT` | 641264 to 641264 |
| 2460–2469 (10 files) | `ROM3/10/45.DAT` to `ROM/258/63.DAT` | 38544 to 3115120 |
| 2476–2508 (33 files) | `ROM/9/121.DAT` to `ROM2/22/54.DAT` | 343024 to 1180800 |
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
| 2618–2639 (22 files) | `ROM2/23/36.DAT` to `ROM/157/56.DAT` | 17472 to 664720 |
| 2645–2678 (34 files) | `ROM/152/123.DAT` to `ROM3/10/77.DAT` | 241024 to 1243056 |
| 2682–2685 (4 files) | `ROM/222/24.DAT` to `ROM/187/11.DAT` | 17760 to 496752 |
| 2687–2692 (6 files) | `ROM/170/57.DAT` to `ROM/170/62.DAT` | 204224 to 273584 |
| 2699–2705 (7 files) | `ROM/4/127.DAT` to `ROM2/16/32.DAT` | 199168 to 245680 |
| 2707–2718 (12 files) | `ROM2/23/60.DAT` to `ROM2/23/71.DAT` | 230880 to 382496 |
| 2720–2728 (9 files) | `ROM/217/60.DAT` to `ROM2/16/15.DAT` | 115664 to 361232 |
| 2730–2737 (8 files) | `ROM2/16/17.DAT` to `ROM2/16/24.DAT` | 194624 to 283808 |
| 2741–2757 (17 files) | `ROM/261/56.DAT` to `ROM3/5/112.DAT` | 17024 to 1921776 |
| 2759–2774 (16 files) | `ROM3/5/114.DAT` to `ROM3/8/28.DAT` | 194624 to 506720 |
| 2777–2783 (7 files) | `ROM3/8/29.DAT` to `ROM3/10/103.DAT` | 179488 to 210256 |
| 2800–3087 (288 files) | `ROM/10/8.DAT` to `ROM/263/47.DAT` | 7680 to 291568 |
| 3089–3280 (192 files) | `ROM/168/3.DAT` to `ROM/13/22.DAT` | 16288 to 456672 |
| 3282–3306 (25 files) | `ROM/196/88.DAT` to `ROM/13/31.DAT` | 28736 to 123664 |
| 3308–3312 (5 files) | `ROM/13/33.DAT` to `ROM/92/108.DAT` | 18704 to 119760 |
| 3400–3415 (16 files) | `ROM/97/97.DAT` to `ROM/97/112.DAT` | 42480 to 269424 |
| 3418–3738 (321 files) | `ROM/159/62.DAT` to `ROM/318/51.DAT` | 15904 to 371424 |
| 3740–3819 (80 files) | `ROM/321/65.DAT` to `ROM/373/58.DAT` | 18704 to 446896 |
| 3901–3915 (15 files) | `ROM/13/39.DAT` to `ROM/13/53.DAT` | 17248 to 199360 |
| 3917–4405 (489 files) | `ROM/13/55.DAT` to `ROM/118/118.DAT` | 13008 to 404912 |
| 4412–4418 (7 files) | `ROM/15/89.DAT` to `ROM/15/95.DAT` | 28352 to 67536 |
| 4420–4434 (15 files) | `ROM/15/97.DAT` to `ROM/15/111.DAT` | 8448 to 52192 |
| 4436–4452 (17 files) | `ROM/15/113.DAT` to `ROM/16/1.DAT` | 28848 to 71040 |
| 4492–4613 (122 files) | `ROM/92/109.DAT` to `ROM/198/2.DAT` | 18864 to 380736 |
| 4615–4698 (84 files) | `ROM/212/27.DAT` to `ROM/287/40.DAT` | 23712 to 346112 |
| 4700–4751 (52 files) | `ROM/287/24.DAT` to `ROM/369/65.DAT` | 19264 to 331680 |
| 4912–4949 (38 files) | `ROM/16/41.DAT` to `ROM/92/100.DAT` | 10176 to 71440 |
| 4959–4966 (8 files) | `ROM/119/89.DAT` to `ROM/128/97.DAT` | 29424 to 149792 |
| 4968–5042 (75 files) | `ROM/131/10.DAT` to `ROM/95/83.DAT` | 6000 to 275632 |
| 5044–5075 (32 files) | `ROM/95/85.DAT` to `ROM2/23/99.DAT` | 10800 to 103664 |
| 5077–5094 (18 files) | `ROM2/23/101.DAT` to `ROM2/23/118.DAT` | 6784 to 275088 |
| 5098–5191 (94 files) | `ROM2/23/122.DAT` to `ROM/173/111.DAT` | 22928 to 1072048 |
| 5312–5541 (230 files) | `ROM/17/23.DAT` to `ROM/18/124.DAT` | 16656 to 263424 |
| 5606–5748 (143 files) | `ROM/282/121.DAT` to `ROM/284/6.DAT` | 262416 to 262416 |
| 7052 | `ROM/27/81.DAT` | 65680 |
| 7080–7095 (16 files) | `ROM/27/87.DAT` to `ROM/27/102.DAT` | 30000 to 40448 |
| 7097–7111 (15 files) | `ROM/27/88.DAT` to `ROM/27/102.DAT` | 25664 to 49184 |
| 7113–7114 (2 files) | `ROM/27/104.DAT` to `ROM/27/105.DAT` | 6000 to 12976 |
| 7116–7119 (4 files) | `ROM/27/106.DAT` to `ROM/27/109.DAT` | 2272 to 12976 |
| 7121 | `ROM/27/110.DAT` | 13040 |
| 7124–7142 (19 files) | `ROM/27/111.DAT` to `ROM/28/1.DAT` | 2272 to 17696 |
| 7144–7148 (5 files) | `ROM/28/2.DAT` to `ROM/28/6.DAT` | 2272 to 2272 |
| 7161–7227 (67 files) | `ROM/136/81.DAT` to `ROM/131/28.DAT` | 2192 to 19488 |
| 7229–7234 (6 files) | `ROM/270/63.DAT` to `ROM/270/66.DAT` | 2112 to 18496 |
| 7236–7268 (33 files) | `ROM/136/85.DAT` to `ROM/156/103.DAT` | 2112 to 18512 |
| 7271–7288 (18 files) | `ROM/158/10.DAT` to `ROM/164/101.DAT` | 10224 to 18704 |
| 7291 | `ROM/247/57.DAT` | 20768 |
| 7293–7298 (6 files) | `ROM/170/98.DAT` to `ROM/174/51.DAT` | 5760 to 11728 |
| 7307–7322 (16 files) | `ROM/182/66.DAT` to `ROM/189/19.DAT` | 2112 to 16800 |
| 7326–7328 (3 files) | `ROM/189/20.DAT` to `ROM/247/58.DAT` | 6240 to 14144 |
| 7330–7336 (7 files) | `ROM/197/84.DAT` to `ROM/201/15.DAT` | 9184 to 14480 |
| 7342–7343 (2 files) | `ROM/209/125.DAT` to `ROM/238/106.DAT` | 15088 to 17968 |
| 7345 | `ROM/218/124.DAT` | 6400 |
| 7347–7354 (8 files) | `ROM/220/1.DAT` to `ROM/239/39.DAT` | 10224 to 20960 |
| 7357–7780 (424 files) | `ROM/223/60.DAT` to `ROM/28/53.DAT` | 10208 to 99040 |
| 7783–7848 (66 files) | `ROM/158/12.DAT` to `ROM/28/53.DAT` | 13056 to 19648 |
| 7851–7853 (3 files) | `ROM/207/28.DAT` to `ROM/28/53.DAT` | 15936 to 16448 |
| 7855 | `ROM/247/69.DAT` | 17968 |
| 7857–7858 (2 files) | `ROM/28/53.DAT` to `ROM/219/60.DAT` | 16448 to 19232 |
| 7860–8292 (433 files) | `ROM/28/53.DAT` to `ROM/28/117.DAT` | 13296 to 47040 |
| 8295–8360 (66 files) | `ROM/158/14.DAT` to `ROM/28/117.DAT` | 14496 to 28832 |
| 8363–8365 (3 files) | `ROM/207/30.DAT` to `ROM/28/117.DAT` | 16368 to 18336 |
| 8367 | `ROM/217/72.DAT` | 19968 |
| 8369–8370 (2 files) | `ROM/28/117.DAT` to `ROM/219/61.DAT` | 18336 to 20672 |
| 8372–8391 (20 files) | `ROM/240/76.DAT` to `ROM/227/96.DAT` | 14640 to 42960 |
| 8393–8410 (18 files) | `ROM/29/21.DAT` to `ROM/29/34.DAT` | 9152 to 14224 |
| 8414–8862 (449 files) | `ROM/29/24.DAT` to `ROM/241/113.DAT` | 5616 to 25456 |
| 8864–8903 (40 files) | `ROM/378/112.DAT` to `ROM/136/116.DAT` | 11920 to 45216 |
| 8923–8924 (2 files) | `ROM/31/27.DAT` to `ROM/31/28.DAT` | 11552 to 12304 |
| 8926 | `ROM/31/29.DAT` | 14064 |
| 8928–8950 (23 files) | `ROM/31/30.DAT` to `ROM/31/52.DAT` | 10432 to 15216 |
| 9021–9047 (27 files) | `ROM/31/53.DAT` to `ROM/31/79.DAT` | 9504 to 12784 |
| 9440–9572 (133 files) | `ROM/31/83.DAT` to `ROM/386/99.DAT` | 9216 to 44144 |
| 9574 | `ROM/387/88.DAT` | 14368 |
| 10061–10063 (3 files) | `ROM/32/45.DAT` to `ROM/123/14.DAT` | 111536 to 127872 |
| 10073–10083 (11 files) | `ROM/259/82.DAT` to `ROM/338/97.DAT` | 87984 to 566512 |
| 10256–10287 (32 files) | `ROM/32/63.DAT` to `ROM/239/33.DAT` | 30176 to 61776 |
| 10289–10290 (2 files) | `ROM/32/80.DAT` to `ROM/32/81.DAT` | 6064 to 13040 |
| 10292–10295 (4 files) | `ROM/32/82.DAT` to `ROM/32/85.DAT` | 2272 to 13040 |
| 10297 | `ROM/32/86.DAT` | 13040 |
| 10300–10318 (19 files) | `ROM/32/87.DAT` to `ROM/32/105.DAT` | 2272 to 18192 |
| 10320–10324 (5 files) | `ROM/32/106.DAT` to `ROM/32/110.DAT` | 2272 to 2272 |
| 10337–10410 (74 files) | `ROM/137/0.DAT` to `ROM/270/73.DAT` | 2272 to 20576 |
| 10412–10444 (33 files) | `ROM/137/4.DAT` to `ROM/156/104.DAT` | 2272 to 18192 |
| 10447–10460 (14 files) | `ROM/158/18.DAT` to `ROM/163/3.DAT` | 10432 to 19104 |
| 10462–10464 (3 files) | `ROM/165/120.DAT` to `ROM/165/122.DAT` | 14032 to 19104 |
| 10467 | `ROM/247/78.DAT` | 20928 |
| 10469–10474 (6 files) | `ROM/170/102.DAT` to `ROM/175/86.DAT` | 5824 to 11728 |
| 10483–10497 (15 files) | `ROM/182/76.DAT` to `ROM/187/119.DAT` | 2288 to 17040 |
| 10499 | `ROM/189/29.DAT` | 15104 |
| 10502–10504 (3 files) | `ROM/189/30.DAT` to `ROM/247/79.DAT` | 6112 to 13856 |
| 10506–10512 (7 files) | `ROM/197/85.DAT` to `ROM/201/22.DAT` | 9456 to 15296 |
| 10518–10519 (2 files) | `ROM/210/11.DAT` to `ROM/238/111.DAT` | 15376 to 19008 |
| 10521 | `ROM/219/62.DAT` | 6512 |
| 10523–10529 (7 files) | `ROM/220/2.DAT` to `ROM/247/82.DAT` | 10432 to 21136 |
| 10533–10915 (383 files) | `ROM/223/61.DAT` to `ROM/132/19.DAT` | 10160 to 122000 |
| 10917–10956 (40 files) | `ROM/137/18.DAT` to `ROM/33/29.DAT` | 13088 to 19648 |
| 10959–11024 (66 files) | `ROM/158/20.DAT` to `ROM/33/29.DAT` | 13088 to 19648 |
| 11027–11029 (3 files) | `ROM/207/32.DAT` to `ROM/33/29.DAT` | 15936 to 16480 |
| 11031–11044 (14 files) | `ROM/247/96.DAT` to `ROM/33/29.DAT` | 13872 to 21184 |
| 11046–11468 (423 files) | `ROM/227/118.DAT` to `ROM/33/93.DAT` | 14880 to 48528 |
| 11471–11536 (66 files) | `ROM/158/22.DAT` to `ROM/33/93.DAT` | 14720 to 26816 |
| 11539–11541 (3 files) | `ROM/207/34.DAT` to `ROM/33/93.DAT` | 16576 to 17024 |
| 11543–11556 (14 files) | `ROM/217/78.DAT` to `ROM/33/93.DAT` | 14880 to 42160 |
| 11558–11567 (10 files) | `ROM/228/10.DAT` to `ROM/228/19.DAT` | 14480 to 19920 |
| 11569–11586 (18 files) | `ROM/33/125.DAT` to `ROM/34/10.DAT` | 8800 to 13200 |
| 11590–12038 (449 files) | `ROM/34/0.DAT` to `ROM/241/118.DAT` | 5616 to 25456 |
| 12040–12079 (40 files) | `ROM/378/113.DAT` to `ROM/137/35.DAT` | 11920 to 45216 |
| 12099–12100 (2 files) | `ROM/36/3.DAT` to `ROM/36/4.DAT` | 11552 to 12304 |
| 12102 | `ROM/36/5.DAT` | 14064 |
| 12104–12126 (23 files) | `ROM/36/6.DAT` to `ROM/36/28.DAT` | 10432 to 15216 |
| 12197–12223 (27 files) | `ROM/36/29.DAT` to `ROM/36/55.DAT` | 9504 to 12784 |
| 12616–12748 (133 files) | `ROM/36/59.DAT` to `ROM/386/101.DAT` | 9216 to 38928 |
| 12750 | `ROM/387/89.DAT` | 14368 |
| 13237–13239 (3 files) | `ROM/37/18.DAT` to `ROM/123/23.DAT` | 123424 to 133808 |
| 13249–13259 (11 files) | `ROM/259/85.DAT` to `ROM/338/100.DAT` | 87984 to 578592 |
| 13432–13463 (32 files) | `ROM/37/36.DAT` to `ROM/239/34.DAT` | 26400 to 49616 |
| 13465–13466 (2 files) | `ROM/37/53.DAT` to `ROM/37/54.DAT` | 6064 to 13200 |
| 13468–13471 (4 files) | `ROM/37/55.DAT` to `ROM/37/58.DAT` | 2272 to 13200 |
| 13473 | `ROM/37/59.DAT` | 13264 |
| 13476–13493 (18 files) | `ROM/37/60.DAT` to `ROM/37/77.DAT` | 2272 to 19392 |
| 13496–13500 (5 files) | `ROM/37/78.DAT` to `ROM/37/82.DAT` | 2272 to 2272 |
| 13513–13579 (67 files) | `ROM/137/48.DAT` to `ROM/132/71.DAT` | 2256 to 20496 |
| 13581–13586 (6 files) | `ROM/270/77.DAT` to `ROM/270/80.DAT` | 1904 to 18144 |
| 13588–13620 (33 files) | `ROM/137/52.DAT` to `ROM/156/105.DAT` | 1904 to 19504 |
| 13623–13636 (14 files) | `ROM/158/26.DAT` to `ROM/162/56.DAT` | 11376 to 19344 |
| 13638–13643 (6 files) | `ROM/166/8.DAT` to `ROM/247/114.DAT` | 14000 to 21808 |
| 13645–13650 (6 files) | `ROM/170/106.DAT` to `ROM/175/101.DAT` | 5856 to 11984 |
| 13659–13674 (16 files) | `ROM/182/94.DAT` to `ROM/198/50.DAT` | 1904 to 17568 |
| 13678–13680 (3 files) | `ROM/198/51.DAT` to `ROM/247/115.DAT` | 6336 to 14048 |
| 13682–13688 (7 files) | `ROM/198/114.DAT` to `ROM/201/28.DAT` | 10336 to 15232 |
| 13694–13695 (2 files) | `ROM/210/25.DAT` to `ROM/238/116.DAT` | 16096 to 19040 |
| 13697 | `ROM/219/65.DAT` | 6400 |
| 13699–13706 (8 files) | `ROM/220/3.DAT` to `ROM/239/45.DAT` | 11376 to 23024 |
| 13709–14132 (424 files) | `ROM/223/62.DAT` to `ROM/38/0.DAT` | 10160 to 123376 |
| 14135–14153 (19 files) | `ROM/158/28.DAT` to `ROM/165/35.DAT` | 16864 to 20528 |
| 14155–14200 (46 files) | `ROM/248/0.DAT` to `ROM/38/0.DAT` | 13456 to 21408 |
| 14203–14205 (3 files) | `ROM/207/36.DAT` to `ROM/38/0.DAT` | 16160 to 16864 |
| 14207 | `ROM/248/4.DAT` | 18176 |
| 14209–14210 (2 files) | `ROM/38/0.DAT` to `ROM/219/67.DAT` | 16864 to 21536 |
| 14212–14644 (433 files) | `ROM/38/0.DAT` to `ROM/38/62.DAT` | 13456 to 54768 |
| 14647–14665 (19 files) | `ROM/158/30.DAT` to `ROM/165/37.DAT` | 14880 to 23392 |
| 14667–14712 (46 files) | `ROM/248/16.DAT` to `ROM/38/62.DAT` | 14880 to 26640 |
| 14715–14717 (3 files) | `ROM/207/38.DAT` to `ROM/38/62.DAT` | 16880 to 17744 |
| 14719 | `ROM/217/84.DAT` | 21056 |
| 14721–14722 (2 files) | `ROM/38/62.DAT` to `ROM/219/69.DAT` | 17744 to 21344 |
| 14724–14743 (20 files) | `ROM/240/78.DAT` to `ROM/228/70.DAT` | 15104 to 43264 |
| 14745–14762 (18 files) | `ROM/38/93.DAT` to `ROM/38/106.DAT` | 9152 to 14224 |
| 14766–15214 (449 files) | `ROM/38/96.DAT` to `ROM/241/123.DAT` | 5616 to 25456 |
| 15216–15255 (40 files) | `ROM/378/114.DAT` to `ROM/137/83.DAT` | 11920 to 45216 |
| 15275–15276 (2 files) | `ROM/40/98.DAT` to `ROM/40/99.DAT` | 11552 to 12304 |
| 15278 | `ROM/40/100.DAT` | 14064 |
| 15280–15302 (23 files) | `ROM/40/101.DAT` to `ROM/40/123.DAT` | 10432 to 15216 |
| 15373–15399 (27 files) | `ROM/40/124.DAT` to `ROM/41/22.DAT` | 9504 to 12784 |
| 15783 | `ROM/126/81.DAT` | 91536 |
| 15792–15924 (133 files) | `ROM/41/26.DAT` to `ROM/386/103.DAT` | 9216 to 44464 |
| 15926 | `ROM/387/90.DAT` | 14368 |
| 16413–16415 (3 files) | `ROM/41/119.DAT` to `ROM/123/32.DAT` | 123968 to 138528 |
| 16425–16435 (11 files) | `ROM/259/88.DAT` to `ROM/338/103.DAT` | 87984 to 590016 |
| 16608–16639 (32 files) | `ROM/42/9.DAT` to `ROM/42/24.DAT` | 29072 to 58544 |
| 16641–16642 (2 files) | `ROM/42/26.DAT` to `ROM/42/27.DAT` | 6000 to 13344 |
| 16644–16647 (4 files) | `ROM/42/28.DAT` to `ROM/42/31.DAT` | 2048 to 13344 |
| 16649 | `ROM/42/32.DAT` | 13392 |
| 16652–16669 (18 files) | `ROM/42/33.DAT` to `ROM/42/50.DAT` | 2048 to 18976 |
| 16672–16676 (5 files) | `ROM/42/51.DAT` to `ROM/42/55.DAT` | 2048 to 2048 |
| 16689–16762 (74 files) | `ROM/137/95.DAT` to `ROM/270/87.DAT` | 2016 to 20928 |
| 16764–16796 (33 files) | `ROM/137/99.DAT` to `ROM/156/106.DAT` | 2048 to 19648 |
| 16799–16812 (14 files) | `ROM/158/34.DAT` to `ROM/163/34.DAT` | 11440 to 18832 |
| 16814–16816 (3 files) | `ROM/166/24.DAT` to `ROM/166/26.DAT` | 12800 to 18832 |
| 16819 | `ROM/248/22.DAT` | 21600 |
| 16821–16826 (6 files) | `ROM/170/110.DAT` to `ROM/175/116.DAT` | 6000 to 11984 |
| 16835–16849 (15 files) | `ROM/182/112.DAT` to `ROM/187/127.DAT` | 2288 to 17136 |
| 16851 | `ROM/198/60.DAT` | 14272 |
| 16854–16856 (3 files) | `ROM/198/61.DAT` to `ROM/248/23.DAT` | 6480 to 14080 |
| 16858–16864 (7 files) | `ROM/198/124.DAT` to `ROM/201/32.DAT` | 10400 to 15920 |
| 16870–16871 (2 files) | `ROM/210/39.DAT` to `ROM/238/121.DAT` | 16416 to 19328 |
| 16873 | `ROM/219/70.DAT` | 6576 |
| 16875–16881 (7 files) | `ROM/220/4.DAT` to `ROM/248/26.DAT` | 11440 to 21808 |
| 16885–17267 (383 files) | `ROM/223/63.DAT` to `ROM/133/62.DAT` | 10160 to 97568 |
| 17269–17308 (40 files) | `ROM/137/113.DAT` to `ROM/42/101.DAT` | 13760 to 18992 |
| 17311–17376 (66 files) | `ROM/158/36.DAT` to `ROM/42/101.DAT` | 13760 to 19760 |
| 17379–17381 (3 files) | `ROM/207/40.DAT` to `ROM/42/101.DAT` | 15008 to 16512 |
| 17383–17396 (14 files) | `ROM/248/40.DAT` to `ROM/42/101.DAT` | 14128 to 19616 |
| 17398–17820 (423 files) | `ROM/228/92.DAT` to `ROM/43/35.DAT` | 14944 to 49344 |
| 17823–17888 (66 files) | `ROM/158/38.DAT` to `ROM/43/35.DAT` | 14944 to 25568 |
| 17891–17893 (3 files) | `ROM/207/42.DAT` to `ROM/43/35.DAT` | 16512 to 17296 |
| 17895–17908 (14 files) | `ROM/217/90.DAT` to `ROM/43/35.DAT` | 15584 to 42576 |
| 17910–17919 (10 files) | `ROM/228/112.DAT` to `ROM/228/121.DAT` | 14704 to 21040 |
| 17921–17938 (18 files) | `ROM/43/66.DAT` to `ROM/43/79.DAT` | 9152 to 14224 |
| 17942–18390 (449 files) | `ROM/43/69.DAT` to `ROM/242/0.DAT` | 5616 to 25456 |
| 18392–18431 (40 files) | `ROM/378/115.DAT` to `ROM/138/2.DAT` | 11920 to 45216 |
| 18451–18452 (2 files) | `ROM/45/71.DAT` to `ROM/45/72.DAT` | 11552 to 12304 |
| 18454 | `ROM/45/73.DAT` | 14064 |
| 18456–18478 (23 files) | `ROM/45/74.DAT` to `ROM/45/96.DAT` | 10432 to 15216 |
| 18549–18575 (27 files) | `ROM/45/97.DAT` to `ROM/45/123.DAT` | 9504 to 12784 |
| 18968–19100 (133 files) | `ROM/45/127.DAT` to `ROM/386/105.DAT` | 9216 to 40688 |
| 19102 | `ROM/387/91.DAT` | 14368 |
| 19589–19591 (3 files) | `ROM/46/80.DAT` to `ROM/123/41.DAT` | 124896 to 135680 |
| 19601–19611 (11 files) | `ROM/259/91.DAT` to `ROM/338/106.DAT` | 87984 to 576704 |
| 19784–19815 (32 files) | `ROM/46/98.DAT` to `ROM/46/113.DAT` | 34848 to 49472 |
| 19817–19818 (2 files) | `ROM/46/115.DAT` to `ROM/46/116.DAT` | 6848 to 13440 |
| 19820–19823 (4 files) | `ROM/46/117.DAT` to `ROM/46/120.DAT` | 2432 to 13504 |
| 19825 | `ROM/46/121.DAT` | 13472 |
| 19828–19845 (18 files) | `ROM/46/122.DAT` to `ROM/47/11.DAT` | 2432 to 21504 |
| 19848–19852 (5 files) | `ROM/47/12.DAT` to `ROM/47/16.DAT` | 2496 to 2496 |
| 19865–19938 (74 files) | `ROM/138/14.DAT` to `ROM/270/94.DAT` | 2112 to 21728 |
| 19940–19972 (33 files) | `ROM/138/18.DAT` to `ROM/156/107.DAT` | 2112 to 21504 |
| 19975–19988 (14 files) | `ROM/158/42.DAT` to `ROM/163/46.DAT` | 12368 to 20368 |
| 19990–19992 (3 files) | `ROM/166/40.DAT` to `ROM/166/42.DAT` | 15520 to 20368 |
| 19995 | `ROM/248/58.DAT` | 22880 |
| 19997–20002 (6 files) | `ROM/170/114.DAT` to `ROM/176/3.DAT` | 6784 to 12144 |
| 20011–20027 (17 files) | `ROM/183/2.DAT` to `ROM/198/71.DAT` | 2112 to 18464 |
| 20030–20032 (3 files) | `ROM/198/72.DAT` to `ROM/248/59.DAT` | 6352 to 13648 |
| 20034–20040 (7 files) | `ROM/199/6.DAT` to `ROM/201/37.DAT` | 11392 to 16528 |
| 20046–20047 (2 files) | `ROM/210/53.DAT` to `ROM/238/126.DAT` | 17392 to 20224 |
| 20049 | `ROM/219/73.DAT` | 6864 |
| 20051–20057 (7 files) | `ROM/220/5.DAT` to `ROM/248/62.DAT` | 12368 to 23088 |
| 20061–20443 (383 files) | `ROM/223/64.DAT` to `ROM/134/22.DAT` | 8096 to 82768 |
| 20445–20484 (40 files) | `ROM/138/32.DAT` to `ROM/47/62.DAT` | 8832 to 13152 |
| 20487–20552 (66 files) | `ROM/158/44.DAT` to `ROM/47/62.DAT` | 8832 to 14768 |
| 20555–20557 (3 files) | `ROM/207/44.DAT` to `ROM/47/62.DAT` | 9040 to 11264 |
| 20559 | `ROM/248/76.DAT` | 12128 |
| 20561–20562 (2 files) | `ROM/47/62.DAT` to `ROM/219/75.DAT` | 9040 to 13744 |
| 20564–20572 (9 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 10832 |
| 20574–20996 (423 files) | `ROM/229/15.DAT` to `ROM/47/124.DAT` | 8576 to 29824 |
| 20999–21064 (66 files) | `ROM/158/46.DAT` to `ROM/47/124.DAT` | 8288 to 16768 |
| 21067–21069 (3 files) | `ROM/207/46.DAT` to `ROM/47/124.DAT` | 10560 to 11408 |
| 21071 | `ROM/217/96.DAT` | 11104 |
| 21073–21074 (2 files) | `ROM/47/124.DAT` to `ROM/219/77.DAT` | 11408 to 14112 |
| 21076–21084 (9 files) | `ROM/240/80.DAT` to `ROM/47/124.DAT` | 9216 to 36880 |
| 21086–21095 (10 files) | `ROM/229/35.DAT` to `ROM/229/44.DAT` | 9616 to 16416 |
| 21097–21114 (18 files) | `ROM/48/27.DAT` to `ROM/48/40.DAT` | 8800 to 13200 |
| 21118–21566 (449 files) | `ROM/48/30.DAT` to `ROM/242/5.DAT` | 5616 to 25456 |
| 21568–21607 (40 files) | `ROM/378/116.DAT` to `ROM/138/49.DAT` | 11920 to 45216 |
| 21627–21628 (2 files) | `ROM/50/32.DAT` to `ROM/50/33.DAT` | 11552 to 12304 |
| 21630 | `ROM/50/34.DAT` | 14064 |
| 21632–21654 (23 files) | `ROM/50/35.DAT` to `ROM/50/57.DAT` | 10432 to 15216 |
| 21725–21751 (27 files) | `ROM/50/58.DAT` to `ROM/50/84.DAT` | 9504 to 12784 |
| 22135–22139 (5 files) | `ROM/50/86.DAT` to `ROM/369/69.DAT` | 8688 to 19360 |
| 22144–22276 (133 files) | `ROM/50/89.DAT` to `ROM/386/107.DAT` | 9216 to 40304 |
| 22278 | `ROM/387/92.DAT` | 14368 |
| 22765–22767 (3 files) | `ROM/51/42.DAT` to `ROM/123/50.DAT` | 103024 to 115648 |
| 22777–22787 (11 files) | `ROM/259/94.DAT` to `ROM/338/109.DAT` | 87984 to 561120 |
| 22952–22983 (32 files) | `ROM/51/55.DAT` to `ROM/51/70.DAT` | 35360 to 42032 |
| 22989–22991 (3 files) | `ROM/51/76.DAT` to `ROM/123/59.DAT` | 103024 to 115648 |
| 23001–23011 (11 files) | `ROM/259/97.DAT` to `ROM/338/112.DAT` | 87984 to 561120 |
| 23184–23215 (32 files) | `ROM/51/94.DAT` to `ROM/51/109.DAT` | 29488 to 50272 |
| 23217–23218 (2 files) | `ROM/51/111.DAT` to `ROM/51/112.DAT` | 6000 to 13456 |
| 23220–23223 (4 files) | `ROM/51/113.DAT` to `ROM/51/116.DAT` | 2320 to 13456 |
| 23225 | `ROM/51/117.DAT` | 13536 |
| 23228–23245 (18 files) | `ROM/51/118.DAT` to `ROM/52/7.DAT` | 2320 to 18288 |
| 23248–23252 (5 files) | `ROM/52/8.DAT` to `ROM/52/12.DAT` | 2320 to 2320 |
| 23265–23338 (74 files) | `ROM/138/70.DAT` to `ROM/270/102.DAT` | 2288 to 20464 |
| 23340–23372 (33 files) | `ROM/138/74.DAT` to `ROM/156/108.DAT` | 2288 to 18848 |
| 23375–23388 (14 files) | `ROM/158/50.DAT` to `ROM/163/66.DAT` | 9984 to 18720 |
| 23390–23392 (3 files) | `ROM/166/56.DAT` to `ROM/166/58.DAT` | 14064 to 18720 |
| 23395 | `ROM/248/94.DAT` | 21568 |
| 23397–23402 (6 files) | `ROM/170/118.DAT` to `ROM/176/18.DAT` | 5904 to 11728 |
| 23411–23425 (15 files) | `ROM/183/20.DAT` to `ROM/188/7.DAT` | 2288 to 16800 |
| 23427 | `ROM/198/85.DAT` | 14960 |
| 23430–23432 (3 files) | `ROM/198/86.DAT` to `ROM/248/95.DAT` | 6544 to 14160 |
| 23434–23440 (7 files) | `ROM/199/16.DAT` to `ROM/201/44.DAT` | 9344 to 15056 |
| 23446–23447 (2 files) | `ROM/210/67.DAT` to `ROM/239/3.DAT` | 15888 to 18864 |
| 23449 | `ROM/219/78.DAT` | 6832 |
| 23451–23457 (7 files) | `ROM/220/6.DAT` to `ROM/248/98.DAT` | 10320 to 21776 |
| 23461–23843 (383 files) | `ROM/223/65.DAT` to `ROM/134/110.DAT` | 10160 to 103024 |
| 23845–23884 (40 files) | `ROM/138/88.DAT` to `ROM/52/58.DAT` | 13296 to 19840 |
| 23887–23952 (66 files) | `ROM/158/52.DAT` to `ROM/52/58.DAT` | 13296 to 20144 |
| 23955–23957 (3 files) | `ROM/207/48.DAT` to `ROM/52/58.DAT` | 15744 to 16480 |
| 23959–23972 (14 files) | `ROM/248/112.DAT` to `ROM/52/58.DAT` | 13872 to 21216 |
| 23974–24396 (423 files) | `ROM/230/51.DAT` to `ROM/52/120.DAT` | 15008 to 49584 |
| 24399–24464 (66 files) | `ROM/158/54.DAT` to `ROM/52/120.DAT` | 14720 to 25184 |
| 24467–24469 (3 files) | `ROM/207/50.DAT` to `ROM/52/120.DAT` | 16112 to 17536 |
| 24471–24484 (14 files) | `ROM/217/102.DAT` to `ROM/52/120.DAT` | 15392 to 42432 |
| 24486–24495 (10 files) | `ROM/230/71.DAT` to `ROM/230/80.DAT` | 14992 to 20880 |
| 24497–24514 (18 files) | `ROM/53/23.DAT` to `ROM/53/36.DAT` | 8800 to 13200 |
| 24518–24966 (449 files) | `ROM/53/26.DAT` to `ROM/242/10.DAT` | 5616 to 25456 |
| 24968–25007 (40 files) | `ROM/378/117.DAT` to `ROM/138/105.DAT` | 11920 to 45216 |
| 25027–25028 (2 files) | `ROM/55/28.DAT` to `ROM/55/29.DAT` | 11552 to 12304 |
| 25030 | `ROM/55/30.DAT` | 14064 |
| 25032–25054 (23 files) | `ROM/55/31.DAT` to `ROM/55/53.DAT` | 10432 to 15216 |
| 25125–25151 (27 files) | `ROM/55/54.DAT` to `ROM/55/80.DAT` | 9504 to 12784 |
| 25544–25676 (133 files) | `ROM/55/84.DAT` to `ROM/386/109.DAT` | 9216 to 42032 |
| 25678 | `ROM/387/93.DAT` | 14368 |
| 26165–26167 (3 files) | `ROM/56/46.DAT` to `ROM/123/68.DAT` | 131104 to 141632 |
| 26177–26187 (11 files) | `ROM/259/100.DAT` to `ROM/338/115.DAT` | 87984 to 599376 |
| 26360–26391 (32 files) | `ROM/56/64.DAT` to `ROM/56/79.DAT` | 24944 to 31232 |
| 26393–26394 (2 files) | `ROM/56/81.DAT` to `ROM/56/82.DAT` | 5872 to 13808 |
| 26396–26399 (4 files) | `ROM/56/83.DAT` to `ROM/56/86.DAT` | 1808 to 13744 |
| 26401 | `ROM/56/87.DAT` | 13792 |
| 26404–26421 (18 files) | `ROM/56/88.DAT` to `ROM/56/105.DAT` | 1728 to 18240 |
| 26424–26428 (5 files) | `ROM/56/106.DAT` to `ROM/56/110.DAT` | 1808 to 1808 |
| 26441–26507 (67 files) | `ROM/138/117.DAT` to `ROM/135/34.DAT` | 1728 to 19552 |
| 26509–26514 (6 files) | `ROM/270/106.DAT` to `ROM/270/109.DAT` | 2112 to 18992 |
| 26516–26548 (33 files) | `ROM/138/121.DAT` to `ROM/156/109.DAT` | 1728 to 18256 |
| 26551–26564 (14 files) | `ROM/158/58.DAT` to `ROM/163/80.DAT` | 9264 to 18064 |
| 26566–26568 (3 files) | `ROM/166/72.DAT` to `ROM/166/74.DAT` | 12800 to 18064 |
| 26571 | `ROM/249/2.DAT` | 20576 |
| 26573–26578 (6 files) | `ROM/170/122.DAT` to `ROM/176/33.DAT` | 5648 to 12656 |
| 26587–26602 (16 files) | `ROM/183/38.DAT` to `ROM/198/95.DAT` | 2112 to 16544 |
| 26606–26608 (3 files) | `ROM/198/96.DAT` to `ROM/249/3.DAT` | 6304 to 15024 |
| 26610–26616 (7 files) | `ROM/199/26.DAT` to `ROM/201/51.DAT` | 8224 to 14400 |
| 26622–26623 (2 files) | `ROM/210/81.DAT` to `ROM/239/8.DAT` | 15632 to 18032 |
| 26625 | `ROM/219/81.DAT` | 6256 |
| 26627–26634 (8 files) | `ROM/220/7.DAT` to `ROM/255/1.DAT` | 9264 to 20784 |
| 26637–27060 (424 files) | `ROM/223/66.DAT` to `ROM/57/28.DAT` | 10160 to 98352 |
| 27063–27128 (66 files) | `ROM/158/60.DAT` to `ROM/57/28.DAT` | 13424 to 21504 |
| 27131–27133 (3 files) | `ROM/207/52.DAT` to `ROM/57/28.DAT` | 16128 to 16544 |
| 27135 | `ROM/249/20.DAT` | 19248 |
| 27137–27138 (2 files) | `ROM/57/28.DAT` to `ROM/219/82.DAT` | 16128 to 20352 |
| 27140–27572 (433 files) | `ROM/57/28.DAT` to `ROM/57/90.DAT` | 13424 to 51840 |
| 27575–27640 (66 files) | `ROM/158/62.DAT` to `ROM/57/90.DAT` | 16096 to 25888 |
| 27643–27645 (3 files) | `ROM/207/54.DAT` to `ROM/57/90.DAT` | 16816 to 17888 |
| 27647 | `ROM/217/108.DAT` | 20928 |
| 27649–27650 (2 files) | `ROM/57/90.DAT` to `ROM/219/84.DAT` | 17888 to 22736 |
| 27652–27671 (20 files) | `ROM/240/82.DAT` to `ROM/229/96.DAT` | 14960 to 43104 |
| 27673–27690 (18 files) | `ROM/57/121.DAT` to `ROM/58/6.DAT` | 9152 to 14224 |
| 27694–28142 (449 files) | `ROM/57/124.DAT` to `ROM/242/15.DAT` | 5616 to 25456 |
| 28144–28183 (40 files) | `ROM/378/118.DAT` to `ROM/139/24.DAT` | 11920 to 45216 |
| 28203–28204 (2 files) | `ROM/59/126.DAT` to `ROM/59/127.DAT` | 11552 to 12304 |
| 28206 | `ROM/60/0.DAT` | 14064 |
| 28208–28230 (23 files) | `ROM/60/1.DAT` to `ROM/60/23.DAT` | 10432 to 15216 |
| 28301–28327 (27 files) | `ROM/60/24.DAT` to `ROM/60/50.DAT` | 9504 to 12784 |
| 28720–28852 (133 files) | `ROM/60/54.DAT` to `ROM/386/111.DAT` | 9216 to 41040 |
| 28854 | `ROM/387/94.DAT` | 14368 |
| 29341–29343 (3 files) | `ROM/61/13.DAT` to `ROM/123/77.DAT` | 132064 to 134288 |
| 29353–29363 (11 files) | `ROM/259/103.DAT` to `ROM/338/118.DAT` | 87984 to 593664 |
| 29528–29535 (8 files) | `ROM/61/26.DAT` to `ROM/61/33.DAT` | 47184 to 47824 |
| 29548 | `ROM/61/35.DAT` | 47184 |
| 29590–29593 (4 files) | `ROM/61/35.DAT` to `ROM/61/37.DAT` | 26064 to 47184 |
| 29612–29613 (2 files) | `ROM/61/38.DAT` to `ROM/61/39.DAT` | 25216 to 25216 |
| 29654–29659 (6 files) | `ROM/61/38.DAT` to `ROM/61/43.DAT` | 11728 to 26064 |
| 29676 | `ROM/61/44.DAT` | 12640 |
| 29718–29721 (4 files) | `ROM/61/44.DAT` to `ROM/61/46.DAT` | 11728 to 18416 |
| 29740 | `ROM/61/47.DAT` | 18416 |
| 29782–29783 (2 files) | `ROM/61/47.DAT` to `ROM/61/45.DAT` | 18416 to 18416 |
| 29785–29788 (4 files) | `ROM/61/49.DAT` to `ROM/61/52.DAT` | 6288 to 6288 |
| 29847–29851 (5 files) | `ROM/61/49.DAT` to `ROM/61/56.DAT` | 6288 to 26576 |
| 29868 | `ROM/61/57.DAT` | 16288 |
| 29910–29911 (2 files) | `ROM/61/57.DAT` to `ROM/61/53.DAT` | 16288 to 26576 |
| 29920–29922 (3 files) | `ROM/61/59.DAT` to `ROM/61/61.DAT` | 27152 to 33008 |
| 29940–29941 (2 files) | `ROM/61/63.DAT` to `ROM/61/64.DAT` | 30752 to 30752 |
| 29982–29985 (4 files) | `ROM/61/63.DAT` to `ROM/61/66.DAT` | 26032 to 30752 |
| 30004–30007 (4 files) | `ROM/61/67.DAT` to `ROM/61/70.DAT` | 25408 to 25408 |
| 30046–30049 (4 files) | `ROM/61/67.DAT` to `ROM/61/72.DAT` | 12288 to 26032 |
| 30068–30069 (2 files) | `ROM/61/73.DAT` to `ROM/61/74.DAT` | 12640 to 12640 |
| 30110–30113 (4 files) | `ROM/61/73.DAT` to `ROM/61/76.DAT` | 12288 to 18464 |
| 30132 | `ROM/61/77.DAT` | 18416 |
| 30174–30175 (2 files) | `ROM/61/77.DAT` to `ROM/61/75.DAT` | 18416 to 18464 |
| 30177–30178 (2 files) | `ROM/61/79.DAT` to `ROM/61/80.DAT` | 7120 to 7120 |
| 30239–30241 (3 files) | `ROM/61/79.DAT` to `ROM/61/82.DAT` | 7120 to 21088 |
| 30260–30261 (2 files) | `ROM/61/83.DAT` to `ROM/61/84.DAT` | 16288 to 16288 |
| 30302–30303 (2 files) | `ROM/61/83.DAT` to `ROM/61/81.DAT` | 16288 to 21088 |
| 30312–30319 (8 files) | `ROM/61/86.DAT` to `ROM/61/93.DAT` | 49840 to 51408 |
| 30375–30379 (5 files) | `ROM/61/86.DAT` to `ROM/61/98.DAT` | 26848 to 49840 |
| 30439–30443 (5 files) | `ROM/61/95.DAT` to `ROM/61/102.DAT` | 12688 to 27184 |
| 30503–30505 (3 files) | `ROM/61/99.DAT` to `ROM/61/104.DAT` | 12688 to 18464 |
| 30567 | `ROM/61/103.DAT` | 18464 |
| 30632–30635 (4 files) | `ROM/61/106.DAT` to `ROM/61/109.DAT` | 15552 to 15552 |
| 30695 | `ROM/61/106.DAT` | 15552 |
| 31004–31025 (22 files) | `ROM/62/113.DAT` to `ROM4/4/107.DAT` | 93824 to 1294400 |
| 32334–32336 (3 files) | `ROM/10/9.DAT` to `ROM/12/2.DAT` | 16592 to 53088 |
| 32454–32455 (2 files) | `ROM/71/39.DAT` to `ROM/71/40.DAT` | 256528 to 256576 |
| 32759 | `ROM/72/114.DAT` | 225744 |
| 32928–32935 (8 files) | `ROM/74/22.DAT` to `ROM/74/29.DAT` | 48192 to 107408 |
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
| 33029–33181 (153 files) | `ROM/74/123.DAT` to `ROM/76/19.DAT` | 4752 to 182768 |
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
| 39283–39298 (16 files) | `ROM/5/71.DAT` to `ROM/326/64.DAT` | 76816 to 247456 |
| 39307–39542 (236 files) | `ROM/90/58.DAT` to `ROM/119/51.DAT` | 67616 to 4315296 |
| 39551 | `ROM/280/15.DAT` | 403904 |
| 39560 | `ROM/324/95.DAT` | 103984 |
| 39631–39758 (128 files) | `ROM/91/17.DAT` to `ROM/92/16.DAT` | 131344 to 131344 |
| 41218–41219 (2 files) | `ROM/31/27.DAT` to `ROM/31/28.DAT` | 11552 to 12304 |
| 41221 | `ROM/31/29.DAT` | 14064 |
| 41223–41247 (25 files) | `ROM/31/30.DAT` to `ROM/122/67.DAT` | 10432 to 16224 |
| 41249–41263 (15 files) | `ROM/130/57.DAT` to `ROM/108/124.DAT` | 12416 to 40912 |
| 41275–41290 (16 files) | `ROM/108/125.DAT` to `ROM/109/12.DAT` | 10896 to 14544 |
| 41299–41342 (44 files) | `ROM/109/13.DAT` to `ROM/31/79.DAT` | 9504 to 16544 |
| 41356–41392 (37 files) | `ROM/109/30.DAT` to `ROM/109/66.DAT` | 10448 to 14624 |
| 41417–41487 (71 files) | `ROM/109/67.DAT` to `ROM/110/9.DAT` | 11104 to 17360 |
| 41506 | `ROM/110/10.DAT` | 15024 |
| 41508–41514 (7 files) | `ROM/110/11.DAT` to `ROM/110/17.DAT` | 10448 to 13712 |
| 41516 | `ROM/110/18.DAT` | 6736 |
| 41519 | `ROM/142/7.DAT` | 18320 |
| 41533 | `ROM/142/8.DAT` | 14640 |
| 41535 | `ROM/142/9.DAT` | 11248 |
| 41542–41543 (2 files) | `ROM/142/10.DAT` to `ROM/142/11.DAT` | 10704 to 16560 |
| 41545–41546 (2 files) | `ROM/142/12.DAT` to `ROM/142/13.DAT` | 10896 to 12400 |
| 41552–41553 (2 files) | `ROM/145/72.DAT` to `ROM/148/1.DAT` | 12448 to 14128 |
| 41557–41559 (3 files) | `ROM/150/102.DAT` to `ROM/149/80.DAT` | 13616 to 14832 |
| 41566 | `ROM/152/14.DAT` | 12160 |
| 41570 | `ROM/158/66.DAT` | 13664 |
| 41572–41574 (3 files) | `ROM/159/99.DAT` to `ROM/164/25.DAT` | 15392 to 18736 |
| 41578–41583 (6 files) | `ROM/164/26.DAT` to `ROM/170/126.DAT` | 12864 to 21376 |
| 41586 | `ROM/171/91.DAT` | 12256 |
| 41588–41589 (2 files) | `ROM/171/92.DAT` to `ROM/171/93.DAT` | 10272 to 12384 |
| 41593–41601 (9 files) | `ROM/172/40.DAT` to `ROM/183/97.DAT` | 8832 to 18384 |
| 41603 | `ROM/184/96.DAT` | 23168 |
| 41608–41612 (5 files) | `ROM/200/40.DAT` to `ROM/203/94.DAT` | 12864 to 18224 |
| 41614 | `ROM/203/95.DAT` | 14864 |
| 41617–41621 (5 files) | `ROM/203/96.DAT` to `ROM/203/100.DAT` | 12208 to 16640 |
| 41625–41627 (3 files) | `ROM/203/126.DAT` to `ROM/205/85.DAT` | 15280 to 20208 |
| 41629–41630 (2 files) | `ROM/210/95.DAT` to `ROM/210/96.DAT` | 12240 to 13008 |
| 41632 | `ROM/210/97.DAT` | 13248 |
| 41636 | `ROM/210/98.DAT` | 11248 |
| 41638 | `ROM/210/99.DAT` | 13600 |
| 41644–41646 (3 files) | `ROM/211/88.DAT` to `ROM/211/90.DAT` | 11344 to 22032 |
| 41648–41649 (2 files) | `ROM/217/31.DAT` to `ROM/219/40.DAT` | 12864 to 16736 |
| 41653 | `ROM/220/32.DAT` | 20224 |
| 41655 | `ROM/221/0.DAT` | 15824 |
| 41658–41659 (2 files) | `ROM/227/31.DAT` to `ROM/227/32.DAT` | 15568 to 19840 |
| 41664–41665 (2 files) | `ROM/245/77.DAT` to `ROM/242/18.DAT` | 19424 to 20960 |
| 41667 | `ROM/245/78.DAT` | 18720 |
| 41671–41710 (40 files) | `ROM/378/119.DAT` to `ROM/142/14.DAT` | 10576 to 24288 |
| 42498–42499 (2 files) | `ROM/36/3.DAT` to `ROM/36/4.DAT` | 11552 to 12304 |
| 42501 | `ROM/36/5.DAT` | 14064 |
| 42503–42527 (25 files) | `ROM/36/6.DAT` to `ROM/122/70.DAT` | 10432 to 16224 |
| 42529–42543 (15 files) | `ROM/130/58.DAT` to `ROM/110/43.DAT` | 12416 to 40912 |
| 42555–42570 (16 files) | `ROM/110/44.DAT` to `ROM/110/59.DAT` | 10896 to 14560 |
| 42579–42622 (44 files) | `ROM/110/60.DAT` to `ROM/36/55.DAT` | 9504 to 16560 |
| 42636–42672 (37 files) | `ROM/110/77.DAT` to `ROM/110/113.DAT` | 10480 to 14640 |
| 42697–42767 (71 files) | `ROM/110/114.DAT` to `ROM/111/56.DAT` | 11120 to 17392 |
| 42786 | `ROM/111/57.DAT` | 15024 |
| 42788–42794 (7 files) | `ROM/111/58.DAT` to `ROM/111/64.DAT` | 10448 to 13712 |
| 42796 | `ROM/111/65.DAT` | 6736 |
| 42799 | `ROM/142/15.DAT` | 18320 |
| 42813 | `ROM/142/16.DAT` | 14640 |
| 42815 | `ROM/142/17.DAT` | 11248 |
| 42822–42823 (2 files) | `ROM/142/18.DAT` to `ROM/142/19.DAT` | 10704 to 16560 |
| 42825–42826 (2 files) | `ROM/142/20.DAT` to `ROM/142/21.DAT` | 10896 to 12400 |
| 42832–42833 (2 files) | `ROM/145/73.DAT` to `ROM/148/2.DAT` | 12448 to 14128 |
| 42837–42839 (3 files) | `ROM/150/105.DAT` to `ROM/149/82.DAT` | 13616 to 14832 |
| 42846 | `ROM/152/15.DAT` | 12160 |
| 42850 | `ROM/158/67.DAT` | 13664 |
| 42852–42854 (3 files) | `ROM/159/100.DAT` to `ROM/164/28.DAT` | 15392 to 18736 |
| 42858–42863 (6 files) | `ROM/164/29.DAT` to `ROM/170/127.DAT` | 12864 to 21376 |
| 42866 | `ROM/171/96.DAT` | 12256 |
| 42868–42869 (2 files) | `ROM/171/97.DAT` to `ROM/171/98.DAT` | 10272 to 12384 |
| 42873–42881 (9 files) | `ROM/172/43.DAT` to `ROM/183/100.DAT` | 8832 to 18384 |
| 42883 | `ROM/184/97.DAT` | 23168 |
| 42888–42892 (5 files) | `ROM/200/44.DAT` to `ROM/205/86.DAT` | 12864 to 18224 |
| 42894 | `ROM/205/87.DAT` | 14864 |
| 42897–42901 (5 files) | `ROM/205/88.DAT` to `ROM/205/92.DAT` | 12208 to 16640 |
| 42905–42907 (3 files) | `ROM/205/93.DAT` to `ROM/205/95.DAT` | 15280 to 20208 |
| 42909–42910 (2 files) | `ROM/210/101.DAT` to `ROM/210/102.DAT` | 12240 to 13008 |
| 42912 | `ROM/210/103.DAT` | 13248 |
| 42916 | `ROM/210/104.DAT` | 11248 |
| 42918 | `ROM/210/105.DAT` | 13600 |
| 42924–42926 (3 files) | `ROM/211/91.DAT` to `ROM/211/93.DAT` | 11344 to 22032 |
| 42928–42929 (2 files) | `ROM/218/31.DAT` to `ROM/219/41.DAT` | 12864 to 16736 |
| 42933 | `ROM/220/33.DAT` | 20224 |
| 42935 | `ROM/221/1.DAT` | 15824 |
| 42938–42939 (2 files) | `ROM/227/33.DAT` to `ROM/227/34.DAT` | 15568 to 19840 |
| 42944–42945 (2 files) | `ROM/245/81.DAT` to `ROM/242/20.DAT` | 19424 to 20960 |
| 42947 | `ROM/245/82.DAT` | 18720 |
| 42951–42990 (40 files) | `ROM/378/120.DAT` to `ROM/142/22.DAT` | 10576 to 24288 |
| 43778–43779 (2 files) | `ROM/40/98.DAT` to `ROM/40/99.DAT` | 11552 to 12304 |
| 43781 | `ROM/40/100.DAT` | 14064 |
| 43783–43823 (41 files) | `ROM/40/101.DAT` to `ROM/111/90.DAT` | 416 to 40912 |
| 43835–43850 (16 files) | `ROM/111/91.DAT` to `ROM/111/106.DAT` | 10896 to 14544 |
| 43859–43902 (44 files) | `ROM/111/107.DAT` to `ROM/41/22.DAT` | 9504 to 16544 |
| 43916–43952 (37 files) | `ROM/111/124.DAT` to `ROM/112/32.DAT` | 10448 to 14624 |
| 43977–44047 (71 files) | `ROM/112/33.DAT` to `ROM/112/103.DAT` | 11104 to 17360 |
| 44066 | `ROM/112/104.DAT` | 15024 |
| 44068–44074 (7 files) | `ROM/112/105.DAT` to `ROM/112/111.DAT` | 10448 to 13712 |
| 44076 | `ROM/112/112.DAT` | 6736 |
| 44079 | `ROM/142/23.DAT` | 18320 |
| 44093 | `ROM/142/24.DAT` | 14640 |
| 44095 | `ROM/142/25.DAT` | 11248 |
| 44102–44103 (2 files) | `ROM/142/26.DAT` to `ROM/142/27.DAT` | 10704 to 16560 |
| 44105–44106 (2 files) | `ROM/142/28.DAT` to `ROM/142/29.DAT` | 10896 to 12400 |
| 44112–44113 (2 files) | `ROM/145/74.DAT` to `ROM/148/3.DAT` | 12448 to 14128 |
| 44117–44119 (3 files) | `ROM/150/108.DAT` to `ROM/149/84.DAT` | 13616 to 14832 |
| 44126 | `ROM/152/16.DAT` | 12160 |
| 44130 | `ROM/158/68.DAT` | 13664 |
| 44132–44134 (3 files) | `ROM/159/101.DAT` to `ROM/164/31.DAT` | 15392 to 18736 |
| 44138–44143 (6 files) | `ROM/164/32.DAT` to `ROM/171/0.DAT` | 12864 to 21376 |
| 44146 | `ROM/171/101.DAT` | 12256 |
| 44148–44149 (2 files) | `ROM/171/102.DAT` to `ROM/171/103.DAT` | 10272 to 12384 |
| 44153–44161 (9 files) | `ROM/172/46.DAT` to `ROM/183/103.DAT` | 8832 to 18384 |
| 44163 | `ROM/184/98.DAT` | 23168 |
| 44168–44172 (5 files) | `ROM/200/48.DAT` to `ROM/205/98.DAT` | 12864 to 18224 |
| 44174 | `ROM/205/99.DAT` | 14864 |
| 44177–44181 (5 files) | `ROM/205/100.DAT` to `ROM/205/104.DAT` | 12208 to 16640 |
| 44185–44187 (3 files) | `ROM/205/105.DAT` to `ROM/205/107.DAT` | 15280 to 20208 |
| 44189–44190 (2 files) | `ROM/210/107.DAT` to `ROM/210/108.DAT` | 12240 to 13008 |
| 44192 | `ROM/210/109.DAT` | 13248 |
| 44196 | `ROM/210/110.DAT` | 11248 |
| 44198 | `ROM/210/111.DAT` | 13600 |
| 44204–44206 (3 files) | `ROM/211/94.DAT` to `ROM/211/96.DAT` | 11344 to 22032 |
| 44208–44209 (2 files) | `ROM/218/32.DAT` to `ROM/219/42.DAT` | 12864 to 16736 |
| 44213 | `ROM/220/34.DAT` | 20224 |
| 44215 | `ROM/221/2.DAT` | 15824 |
| 44218–44219 (2 files) | `ROM/227/35.DAT` to `ROM/227/36.DAT` | 15568 to 19840 |
| 44224–44225 (2 files) | `ROM/245/85.DAT` to `ROM/242/22.DAT` | 19424 to 20960 |
| 44227 | `ROM/245/86.DAT` | 18720 |
| 44231–44270 (40 files) | `ROM/378/121.DAT` to `ROM/142/30.DAT` | 10576 to 24288 |
| 45058–45059 (2 files) | `ROM/45/71.DAT` to `ROM/45/72.DAT` | 11552 to 12304 |
| 45061 | `ROM/45/73.DAT` | 14064 |
| 45063–45087 (25 files) | `ROM/45/74.DAT` to `ROM/122/76.DAT` | 10432 to 16224 |
| 45089–45103 (15 files) | `ROM/130/60.DAT` to `ROM/112/125.DAT` | 12416 to 40912 |
| 45115–45130 (16 files) | `ROM/112/126.DAT` to `ROM/113/13.DAT` | 10896 to 14544 |
| 45139–45182 (44 files) | `ROM/113/14.DAT` to `ROM/45/123.DAT` | 9504 to 16544 |
| 45196–45232 (37 files) | `ROM/113/31.DAT` to `ROM/113/67.DAT` | 10448 to 14624 |
| 45257–45327 (71 files) | `ROM/113/68.DAT` to `ROM/114/10.DAT` | 11104 to 17360 |
| 45346 | `ROM/114/11.DAT` | 15024 |
| 45348–45354 (7 files) | `ROM/114/12.DAT` to `ROM/114/18.DAT` | 10448 to 13712 |
| 45356 | `ROM/114/19.DAT` | 6736 |
| 45359 | `ROM/142/31.DAT` | 18320 |
| 45373 | `ROM/142/32.DAT` | 14640 |
| 45375 | `ROM/142/33.DAT` | 11248 |
| 45382–45383 (2 files) | `ROM/142/34.DAT` to `ROM/142/35.DAT` | 10704 to 16560 |
| 45385–45386 (2 files) | `ROM/142/36.DAT` to `ROM/142/37.DAT` | 10896 to 12400 |
| 45392–45393 (2 files) | `ROM/145/75.DAT` to `ROM/148/4.DAT` | 12448 to 14128 |
| 45397–45399 (3 files) | `ROM/150/111.DAT` to `ROM/149/86.DAT` | 13616 to 14832 |
| 45406 | `ROM/152/17.DAT` | 12160 |
| 45410 | `ROM/158/69.DAT` | 13664 |
| 45412–45414 (3 files) | `ROM/159/102.DAT` to `ROM/162/102.DAT` | 15392 to 18736 |
| 45418–45423 (6 files) | `ROM/164/34.DAT` to `ROM/171/1.DAT` | 12864 to 21376 |
| 45426 | `ROM/171/106.DAT` | 12256 |
| 45428–45429 (2 files) | `ROM/171/107.DAT` to `ROM/171/108.DAT` | 10272 to 12384 |
| 45433–45441 (9 files) | `ROM/172/49.DAT` to `ROM/183/106.DAT` | 8832 to 18384 |
| 45443 | `ROM/184/99.DAT` | 23168 |
| 45448–45452 (5 files) | `ROM/200/52.DAT` to `ROM/205/110.DAT` | 12864 to 18224 |
| 45454 | `ROM/205/111.DAT` | 14864 |
| 45457–45461 (5 files) | `ROM/205/112.DAT` to `ROM/205/116.DAT` | 12208 to 16640 |
| 45465–45467 (3 files) | `ROM/205/117.DAT` to `ROM/205/119.DAT` | 15280 to 20208 |
| 45469–45470 (2 files) | `ROM/210/113.DAT` to `ROM/210/114.DAT` | 12240 to 13008 |
| 45472 | `ROM/210/115.DAT` | 13248 |
| 45476 | `ROM/210/116.DAT` | 11248 |
| 45478 | `ROM/210/117.DAT` | 13600 |
| 45484–45486 (3 files) | `ROM/211/97.DAT` to `ROM/211/99.DAT` | 11344 to 22032 |
| 45488–45489 (2 files) | `ROM/218/33.DAT` to `ROM/219/43.DAT` | 12864 to 16736 |
| 45493 | `ROM/220/35.DAT` | 20224 |
| 45495 | `ROM/221/3.DAT` | 15824 |
| 45498–45499 (2 files) | `ROM/227/37.DAT` to `ROM/227/38.DAT` | 15568 to 19840 |
| 45504–45505 (2 files) | `ROM/245/89.DAT` to `ROM/242/24.DAT` | 19424 to 20960 |
| 45507 | `ROM/245/90.DAT` | 18720 |
| 45511–45550 (40 files) | `ROM/378/122.DAT` to `ROM/142/38.DAT` | 10576 to 24288 |
| 46338–46339 (2 files) | `ROM/50/32.DAT` to `ROM/50/33.DAT` | 11552 to 12304 |
| 46341 | `ROM/50/34.DAT` | 14064 |
| 46343–46367 (25 files) | `ROM/50/35.DAT` to `ROM/122/79.DAT` | 10432 to 16224 |
| 46369–46383 (15 files) | `ROM/130/61.DAT` to `ROM/114/38.DAT` | 12416 to 40912 |
| 46395–46410 (16 files) | `ROM/114/39.DAT` to `ROM/114/54.DAT` | 10896 to 14544 |
| 46419–46462 (44 files) | `ROM/114/55.DAT` to `ROM/50/84.DAT` | 9504 to 16544 |
| 46476–46512 (37 files) | `ROM/114/72.DAT` to `ROM/114/108.DAT` | 10448 to 14624 |
| 46537–46607 (71 files) | `ROM/114/109.DAT` to `ROM/115/51.DAT` | 11104 to 17360 |
| 46626 | `ROM/115/52.DAT` | 15024 |
| 46628–46634 (7 files) | `ROM/115/53.DAT` to `ROM/115/59.DAT` | 10448 to 13712 |
| 46636 | `ROM/115/60.DAT` | 6736 |
| 46639 | `ROM/142/39.DAT` | 18320 |
| 46653 | `ROM/142/40.DAT` | 14640 |
| 46655 | `ROM/142/41.DAT` | 11248 |
| 46662–46663 (2 files) | `ROM/142/42.DAT` to `ROM/142/43.DAT` | 10704 to 16560 |
| 46665–46666 (2 files) | `ROM/142/44.DAT` to `ROM/142/45.DAT` | 10896 to 12400 |
| 46672–46673 (2 files) | `ROM/145/76.DAT` to `ROM/148/5.DAT` | 12448 to 14128 |
| 46677–46679 (3 files) | `ROM/150/114.DAT` to `ROM/149/88.DAT` | 13616 to 14832 |
| 46686 | `ROM/152/18.DAT` | 12160 |
| 46690 | `ROM/158/70.DAT` | 13664 |
| 46692–46694 (3 files) | `ROM/159/103.DAT` to `ROM/164/36.DAT` | 15392 to 18736 |
| 46698–46703 (6 files) | `ROM/164/37.DAT` to `ROM/171/2.DAT` | 12864 to 21376 |
| 46706 | `ROM/171/111.DAT` | 12256 |
| 46708–46709 (2 files) | `ROM/171/112.DAT` to `ROM/171/113.DAT` | 10272 to 12384 |
| 46713–46721 (9 files) | `ROM/172/52.DAT` to `ROM/183/109.DAT` | 8832 to 18384 |
| 46723 | `ROM/184/100.DAT` | 23168 |
| 46728–46732 (5 files) | `ROM/200/56.DAT` to `ROM/205/122.DAT` | 12864 to 18224 |
| 46734 | `ROM/205/123.DAT` | 14864 |
| 46737–46741 (5 files) | `ROM/205/124.DAT` to `ROM/206/0.DAT` | 12208 to 16640 |
| 46745–46747 (3 files) | `ROM/206/1.DAT` to `ROM/206/3.DAT` | 15280 to 20208 |
| 46749–46750 (2 files) | `ROM/210/119.DAT` to `ROM/210/120.DAT` | 12240 to 13008 |
| 46752 | `ROM/210/121.DAT` | 13248 |
| 46756 | `ROM/210/122.DAT` | 11248 |
| 46758 | `ROM/210/123.DAT` | 13600 |
| 46764–46766 (3 files) | `ROM/211/100.DAT` to `ROM/211/102.DAT` | 11344 to 22032 |
| 46768–46769 (2 files) | `ROM/218/34.DAT` to `ROM/219/44.DAT` | 12864 to 16736 |
| 46773 | `ROM/220/36.DAT` | 20224 |
| 46775 | `ROM/221/4.DAT` | 15824 |
| 46778–46779 (2 files) | `ROM/227/39.DAT` to `ROM/227/40.DAT` | 15568 to 19840 |
| 46784–46785 (2 files) | `ROM/245/93.DAT` to `ROM/242/26.DAT` | 19424 to 20960 |
| 46787 | `ROM/245/94.DAT` | 18720 |
| 46791–46830 (40 files) | `ROM/378/123.DAT` to `ROM/142/46.DAT` | 10576 to 24288 |
| 47618–47619 (2 files) | `ROM/55/28.DAT` to `ROM/55/29.DAT` | 11552 to 12304 |
| 47621 | `ROM/55/30.DAT` | 14064 |
| 47623–47647 (25 files) | `ROM/55/31.DAT` to `ROM/122/82.DAT` | 10432 to 16224 |
| 47649–47663 (15 files) | `ROM/130/62.DAT` to `ROM/115/85.DAT` | 12416 to 40912 |
| 47675–47690 (16 files) | `ROM/115/86.DAT` to `ROM/115/101.DAT` | 10896 to 14544 |
| 47699–47742 (44 files) | `ROM/115/102.DAT` to `ROM/55/80.DAT` | 9504 to 16544 |
| 47756–47792 (37 files) | `ROM/115/119.DAT` to `ROM/116/27.DAT` | 10448 to 14624 |
| 47817–47887 (71 files) | `ROM/116/28.DAT` to `ROM/116/98.DAT` | 11104 to 17360 |
| 47906 | `ROM/116/99.DAT` | 15024 |
| 47908–47914 (7 files) | `ROM/116/100.DAT` to `ROM/116/106.DAT` | 10448 to 13712 |
| 47916 | `ROM/116/107.DAT` | 6736 |
| 47919 | `ROM/142/47.DAT` | 18320 |
| 47933 | `ROM/142/48.DAT` | 14640 |
| 47935 | `ROM/142/49.DAT` | 11248 |
| 47942–47943 (2 files) | `ROM/142/50.DAT` to `ROM/142/51.DAT` | 10704 to 16560 |
| 47945–47946 (2 files) | `ROM/142/52.DAT` to `ROM/142/53.DAT` | 10896 to 12400 |
| 47952–47953 (2 files) | `ROM/145/77.DAT` to `ROM/148/6.DAT` | 12448 to 14128 |
| 47957–47959 (3 files) | `ROM/150/117.DAT` to `ROM/149/90.DAT` | 13616 to 14832 |
| 47966 | `ROM/152/19.DAT` | 12160 |
| 47970 | `ROM/158/71.DAT` | 13664 |
| 47972–47974 (3 files) | `ROM/159/104.DAT` to `ROM/164/39.DAT` | 15392 to 18736 |
| 47978–47983 (6 files) | `ROM/164/40.DAT` to `ROM/171/3.DAT` | 12864 to 21376 |
| 47986 | `ROM/171/116.DAT` | 12256 |
| 47988–47989 (2 files) | `ROM/171/117.DAT` to `ROM/171/118.DAT` | 10272 to 12384 |
| 47993–48001 (9 files) | `ROM/172/55.DAT` to `ROM/183/112.DAT` | 8832 to 18384 |
| 48003 | `ROM/184/101.DAT` | 23168 |
| 48008–48012 (5 files) | `ROM/200/60.DAT` to `ROM/206/6.DAT` | 12864 to 18224 |
| 48014 | `ROM/206/7.DAT` | 14864 |
| 48017–48021 (5 files) | `ROM/206/8.DAT` to `ROM/206/12.DAT` | 12208 to 16640 |
| 48025–48027 (3 files) | `ROM/206/13.DAT` to `ROM/206/15.DAT` | 15280 to 20208 |
| 48029–48030 (2 files) | `ROM/210/125.DAT` to `ROM/210/126.DAT` | 12240 to 13008 |
| 48032 | `ROM/210/127.DAT` | 13248 |
| 48036 | `ROM/211/0.DAT` | 11248 |
| 48038 | `ROM/211/1.DAT` | 13600 |
| 48044–48046 (3 files) | `ROM/211/103.DAT` to `ROM/211/105.DAT` | 11344 to 22032 |
| 48048–48049 (2 files) | `ROM/218/35.DAT` to `ROM/219/45.DAT` | 12864 to 16736 |
| 48053 | `ROM/220/37.DAT` | 20224 |
| 48055 | `ROM/221/5.DAT` | 15824 |
| 48058–48059 (2 files) | `ROM/227/41.DAT` to `ROM/227/42.DAT` | 15568 to 19840 |
| 48064–48065 (2 files) | `ROM/245/97.DAT` to `ROM/242/28.DAT` | 19424 to 20960 |
| 48067 | `ROM/245/98.DAT` | 18720 |
| 48071–48110 (40 files) | `ROM/378/124.DAT` to `ROM/142/54.DAT` | 10576 to 24288 |
| 48898–48899 (2 files) | `ROM/59/126.DAT` to `ROM/59/127.DAT` | 11552 to 12304 |
| 48901 | `ROM/60/0.DAT` | 14064 |
| 48903–48927 (25 files) | `ROM/60/1.DAT` to `ROM/122/85.DAT` | 10432 to 16224 |
| 48929–48943 (15 files) | `ROM/130/63.DAT` to `ROM/116/126.DAT` | 12416 to 40912 |
| 48955–48970 (16 files) | `ROM/116/127.DAT` to `ROM/117/14.DAT` | 10896 to 14544 |
| 48979–49022 (44 files) | `ROM/117/15.DAT` to `ROM/60/50.DAT` | 9504 to 16544 |
| 49036–49072 (37 files) | `ROM/117/32.DAT` to `ROM/117/68.DAT` | 10448 to 14624 |
| 49097–49167 (71 files) | `ROM/117/69.DAT` to `ROM/118/11.DAT` | 11104 to 17360 |
| 49186 | `ROM/118/12.DAT` | 15024 |
| 49188–49194 (7 files) | `ROM/118/13.DAT` to `ROM/118/19.DAT` | 10448 to 13712 |
| 49196 | `ROM/118/20.DAT` | 6736 |
| 49199 | `ROM/142/55.DAT` | 18320 |
| 49213 | `ROM/142/56.DAT` | 14640 |
| 49215 | `ROM/142/57.DAT` | 11248 |
| 49222–49223 (2 files) | `ROM/142/58.DAT` to `ROM/142/59.DAT` | 10704 to 16560 |
| 49225–49226 (2 files) | `ROM/142/60.DAT` to `ROM/142/61.DAT` | 10896 to 12400 |
| 49232–49233 (2 files) | `ROM/145/78.DAT` to `ROM/148/7.DAT` | 12448 to 14128 |
| 49237–49239 (3 files) | `ROM/150/120.DAT` to `ROM/149/92.DAT` | 13616 to 14832 |
| 49246 | `ROM/152/20.DAT` | 12160 |
| 49250 | `ROM/158/72.DAT` | 13664 |
| 49252–49254 (3 files) | `ROM/159/105.DAT` to `ROM/164/42.DAT` | 15392 to 18736 |
| 49258–49263 (6 files) | `ROM/164/43.DAT` to `ROM/171/4.DAT` | 12864 to 21376 |
| 49266 | `ROM/171/121.DAT` | 12256 |
| 49268–49269 (2 files) | `ROM/171/122.DAT` to `ROM/171/123.DAT` | 10272 to 12384 |
| 49273–49281 (9 files) | `ROM/172/58.DAT` to `ROM/183/115.DAT` | 8832 to 18384 |
| 49283 | `ROM/184/102.DAT` | 23168 |
| 49288–49292 (5 files) | `ROM/200/64.DAT` to `ROM/206/18.DAT` | 12864 to 18224 |
| 49294 | `ROM/206/19.DAT` | 14864 |
| 49297–49301 (5 files) | `ROM/206/20.DAT` to `ROM/206/24.DAT` | 12208 to 16640 |
| 49305–49307 (3 files) | `ROM/206/25.DAT` to `ROM/206/27.DAT` | 15280 to 20208 |
| 49309–49310 (2 files) | `ROM/211/3.DAT` to `ROM/211/4.DAT` | 12240 to 13008 |
| 49312 | `ROM/211/5.DAT` | 13248 |
| 49316 | `ROM/211/6.DAT` | 11248 |
| 49318 | `ROM/211/7.DAT` | 13600 |
| 49324–49326 (3 files) | `ROM/211/106.DAT` to `ROM/211/108.DAT` | 11344 to 22032 |
| 49328–49329 (2 files) | `ROM/218/36.DAT` to `ROM/219/46.DAT` | 12864 to 16736 |
| 49333 | `ROM/220/38.DAT` | 20224 |
| 49335 | `ROM/221/6.DAT` | 15824 |
| 49338–49339 (2 files) | `ROM/227/43.DAT` to `ROM/227/44.DAT` | 15568 to 19840 |
| 49344–49345 (2 files) | `ROM/245/101.DAT` to `ROM/242/30.DAT` | 19424 to 20960 |
| 49347 | `ROM/245/102.DAT` | 18720 |
| 49351–49530 (180 files) | `ROM/378/125.DAT` to `ROM/118/101.DAT` | 10576 to 341904 |
| 49532–49576 (45 files) | `ROM/159/64.DAT` to `ROM/363/35.DAT` | 16576 to 526512 |
| 50160–50349 (190 files) | `ROM/159/42.DAT` to `ROM/128/45.DAT` | 8768 to 712816 |
| 50354–50384 (31 files) | `ROM/128/50.DAT` to `ROM/130/92.DAT` | 30192 to 184688 |
| 50387–50422 (36 files) | `ROM/135/103.DAT` to `ROM/142/65.DAT` | 30192 to 158880 |
| 50428–50429 (2 files) | `ROM/136/56.DAT` to `ROM/142/71.DAT` | 70000 to 70016 |
| 50436–50578 (143 files) | `ROM/136/57.DAT` to `ROM3/9/3.DAT` | 5808 to 336208 |
| 50580–50606 (27 files) | `ROM/249/101.DAT` to `ROM/249/115.DAT` | 41664 to 284608 |
| 50608–50640 (33 files) | `ROM/249/117.DAT` to `ROM/149/103.DAT` | 36080 to 289936 |
| 50645–50770 (126 files) | `ROM/151/31.DAT` to `ROM/158/79.DAT` | 30400 to 563200 |
| 50772–50803 (32 files) | `ROM/159/53.DAT` to `ROM4/5/116.DAT` | 62064 to 454224 |
| 50806–50868 (63 files) | `ROM/258/64.DAT` to `ROM/160/47.DAT` | 44368 to 343456 |
| 50870–50875 (6 files) | `ROM/250/55.DAT` to `ROM/250/60.DAT` | 110656 to 222992 |
| 50877–50885 (9 files) | `ROM4/7/33.DAT` to `ROM4/7/41.DAT` | 67536 to 280688 |
| 50888–50894 (7 files) | `ROM4/7/44.DAT` to `ROM4/7/50.DAT` | 67520 to 159600 |
| 50899–50908 (10 files) | `ROM/165/47.DAT` to `ROM4/7/67.DAT` | 130208 to 186816 |
| 50911–50917 (7 files) | `ROM4/7/70.DAT` to `ROM4/7/76.DAT` | 120864 to 213120 |
| 50920–50971 (52 files) | `ROM/161/35.DAT` to `ROM/169/6.DAT` | 49424 to 367680 |
| 50974–50986 (13 files) | `ROM/169/47.DAT` to `ROM/169/62.DAT` | 73408 to 377152 |
| 50989–51003 (15 files) | `ROM/169/65.DAT` to `ROM/169/102.DAT` | 30752 to 291520 |
| 51006–51157 (152 files) | `ROM/170/15.DAT` to `ROM/262/125.DAT` | 47872 to 518944 |
| 51183–51204 (22 files) | `ROM/10/9.DAT` to `ROM/123/116.DAT` | 16592 to 496944 |
| 51206–51242 (37 files) | `ROM/128/52.DAT` to `ROM3/7/35.DAT` | 24400 to 383600 |
| 51245–51288 (44 files) | `ROM3/7/42.DAT` to `ROM3/10/2.DAT` | 7536 to 601136 |
| 51290–51309 (20 files) | `ROM3/10/4.DAT` to `ROM/155/22.DAT` | 8960 to 426448 |
| 51311–51411 (101 files) | `ROM/155/24.DAT` to `ROM/166/111.DAT` | 6752 to 1570240 |
| 51413–51423 (11 files) | `ROM/168/20.DAT` to `ROM/169/84.DAT` | 2464 to 306720 |
| 51425–51465 (41 files) | `ROM/169/86.DAT` to `ROM/301/99.DAT` | 8896 to 573920 |
| 51467 | `ROM/304/111.DAT` | 254640 |
| 51469–51470 (2 files) | `ROM/304/113.DAT` to `ROM/306/117.DAT` | 220608 to 222112 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51486–51488 (3 files) | `ROM/171/40.DAT` to `ROM/171/42.DAT` | 48128 to 48128 |
| 51490–51692 (203 files) | `ROM/171/44.DAT` to `ROM/76/19.DAT` | 8432 to 177968 |
| 51795–51804 (10 files) | `ROM4/6/51.DAT` to `ROM4/1/109.DAT` | 86160 to 314080 |
| 51812–51820 (9 files) | `ROM4/1/117.DAT` to `ROM4/1/125.DAT` | 64336 to 456608 |
| 51828–51889 (62 files) | `ROM4/2/5.DAT` to `ROM/209/114.DAT` | 6432 to 665648 |
| 51891–51913 (23 files) | `ROM4/2/68.DAT` to `ROM4/8/14.DAT` | 13856 to 1154656 |
| 51915 | `ROM4/8/16.DAT` | 1117264 |
| 51919–51930 (12 files) | `ROM4/8/20.DAT` to `ROM4/8/31.DAT` | 12640 to 1119072 |
| 51934–51957 (24 files) | `ROM4/8/35.DAT` to `ROM4/11/127.DAT` | 20208 to 2013120 |
| 51959–51968 (10 files) | `ROM4/12/1.DAT` to `ROM4/12/10.DAT` | 33040 to 2106864 |
| 51972–51986 (15 files) | `ROM4/12/14.DAT` to `ROM4/12/28.DAT` | 23632 to 1407728 |
| 51999–52006 (8 files) | `ROM4/12/41.DAT` to `ROM4/12/48.DAT` | 13920 to 1153504 |
| 52014–52016 (3 files) | `ROM4/12/56.DAT` to `ROM/310/36.DAT` | 819968 to 1369072 |
| 52018–52033 (16 files) | `ROM/258/87.DAT` to `ROM/258/93.DAT` | 27232 to 1607680 |
| 52039–52043 (5 files) | `ROM/249/64.DAT` to `ROM/222/42.DAT` | 284768 to 561568 |
| 52045–52064 (20 files) | `ROM4/12/70.DAT` to `ROM4/12/86.DAT` | 325152 to 333200 |
| 52069–52071 (3 files) | `ROM4/12/91.DAT` to `ROM4/12/92.DAT` | 1210736 to 1628912 |
| 52073–52074 (2 files) | `ROM/258/95.DAT` to `ROM4/12/94.DAT` | 1191552 to 1210448 |
| 52076 | `ROM4/12/96.DAT` | 1580368 |
| 52079 | `ROM4/12/99.DAT` | 1012176 |
| 52082–52083 (2 files) | `ROM4/12/102.DAT` to `ROM/272/87.DAT` | 1153504 to 1193264 |
| 52085–52089 (5 files) | `ROM4/12/104.DAT` to `ROM/259/2.DAT` | 65936 to 1410848 |
| 52091–52092 (2 files) | `ROM/250/63.DAT` to `ROM/259/3.DAT` | 2052704 to 2055872 |
| 52094–52104 (11 files) | `ROM/310/37.DAT` to `ROM/286/76.DAT` | 476464 to 2275664 |
| 52106–52108 (3 files) | `ROM4/12/109.DAT` to `ROM4/12/110.DAT` | 328304 to 553296 |
| 52113–52120 (8 files) | `ROM4/12/115.DAT` to `ROM/258/105.DAT` | 202048 to 520128 |
| 52124–52126 (3 files) | `ROM/239/127.DAT` to `ROM4/12/119.DAT` | 93488 to 4095296 |
| 52129–52130 (2 files) | `ROM4/12/122.DAT` to `ROM4/12/123.DAT` | 122416 to 1454672 |
| 52134–52136 (3 files) | `ROM/258/106.DAT` to `ROM/224/52.DAT` | 92736 to 728944 |
| 52140–52158 (19 files) | `ROM/239/69.DAT` to `ROM4/13/2.DAT` | 5376 to 1069584 |
| 52160 | `ROM4/13/4.DAT` | 1733536 |
| 52162 | `ROM4/13/6.DAT` | 805936 |
| 52164–52165 (2 files) | `ROM4/13/8.DAT` to `ROM4/13/9.DAT` | 48128 to 48768 |
| 52191 | `ROM4/13/35.DAT` | 122896 |
| 52211–52235 (25 files) | `ROM/293/50.DAT` to `ROM/280/84.DAT` | 134880 to 1541600 |
| 52267–52305 (39 files) | `ROM/280/7.DAT` to `ROM/174/14.DAT` | 13520 to 1446096 |
| 52307–52308 (2 files) | `ROM/306/65.DAT` to `ROM/267/84.DAT` | 444512 to 444720 |
| 52310–52314 (5 files) | `ROM/288/71.DAT` to `ROM/286/84.DAT` | 369008 to 813696 |
| 52316–52317 (2 files) | `ROM/207/8.DAT` to `ROM5/5/93.DAT` | 754832 to 754832 |
| 52319–52425 (107 files) | `ROM/207/9.DAT` to `ROM5/6/103.DAT` | 118016 to 4330432 |
| 52431–52451 (21 files) | `ROM/262/110.DAT` to `ROM5/7/1.DAT` | 94864 to 1446048 |
| 52454 | `ROM5/7/4.DAT` | 666992 |
| 52457 | `ROM5/7/7.DAT` | 979552 |
| 52460 | `ROM5/7/10.DAT` | 1196496 |
| 52463 | `ROM5/7/13.DAT` | 890064 |
| 52466–52467 (2 files) | `ROM5/7/16.DAT` to `ROM5/7/17.DAT` | 547968 to 1172048 |
| 52469–52470 (2 files) | `ROM/239/72.DAT` to `ROM/240/110.DAT` | 75824 to 3171424 |
| 52472–52473 (2 files) | `ROM/259/81.DAT` to `ROM/286/97.DAT` | 741936 to 1091024 |
| 52475–52476 (2 files) | `ROM5/7/25.DAT` to `ROM5/7/26.DAT` | 717520 to 944272 |
| 52479 | `ROM5/7/29.DAT` | 568704 |
| 52482–52486 (5 files) | `ROM5/7/32.DAT` to `ROM5/7/36.DAT` | 557312 to 1621808 |
| 52490–52665 (176 files) | `ROM/280/31.DAT` to `ROM/4/127.DAT` | 7200 to 4032416 |
| 52667–52668 (2 files) | `ROM/172/68.DAT` to `ROM8/0/63.DAT` | 164416 to 177376 |
| 52671–52721 (51 files) | `ROM/241/86.DAT` to `ROM/372/19.DAT` | 13520 to 2167264 |
| 52725–52736 (12 files) | `ROM/309/3.DAT` to `ROM/313/68.DAT` | 65168 to 637008 |
| 52739–52774 (36 files) | `ROM/320/79.DAT` to `ROM/384/122.DAT` | 14608 to 1209472 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–52797 (3 files) | `ROM9/0/28.DAT` to `ROM9/0/30.DAT` | 844384 to 844384 |
| 52800–52802 (3 files) | `ROM9/0/33.DAT` to `ROM9/0/35.DAT` | 639568 to 640016 |
| 52805–52807 (3 files) | `ROM9/0/38.DAT` to `ROM9/0/40.DAT` | 1440608 to 1443760 |
| 52810–52812 (3 files) | `ROM9/0/43.DAT` to `ROM9/0/45.DAT` | 651696 to 651696 |
| 52815–52816 (2 files) | `ROM9/0/48.DAT` to `ROM9/0/49.DAT` | 1386864 to 1390304 |
| 52820–52821 (2 files) | `ROM9/0/53.DAT` to `ROM9/0/54.DAT` | 1396736 to 1408080 |
| 52825–52826 (2 files) | `ROM9/0/58.DAT` to `ROM9/0/59.DAT` | 564400 to 667552 |
| 52830–52833 (4 files) | `ROM9/0/63.DAT` to `ROM/364/117.DAT` | 610352 to 612656 |
| 52835–52836 (2 files) | `ROM9/0/68.DAT` to `ROM9/0/69.DAT` | 414048 to 414048 |
| 52840–52842 (3 files) | `ROM/310/40.DAT` to `ROM9/0/75.DAT` | 506464 to 506464 |
| 52845–52847 (3 files) | `ROM/324/52.DAT` to `ROM/364/118.DAT` | 1400352 to 1400352 |
| 52850–52852 (3 files) | `ROM9/0/83.DAT` to `ROM9/0/85.DAT` | 582400 to 582480 |
| 52855–52857 (3 files) | `ROM9/0/88.DAT` to `ROM9/0/90.DAT` | 731824 to 733040 |
| 52860–52862 (3 files) | `ROM9/7/77.DAT` to `ROM9/7/79.DAT` | 2216096 to 2220288 |
| 52865–52867 (3 files) | `ROM/326/110.DAT` to `ROM9/0/100.DAT` | 868128 to 868400 |
| 52870 | `ROM9/0/103.DAT` | 481648 |
| 52875–52877 (3 files) | `ROM/335/60.DAT` to `ROM/335/61.DAT` | 1387584 to 1388432 |
| 52880–52882 (3 files) | `ROM/375/88.DAT` to `ROM/375/90.DAT` | 1368288 to 1368288 |
| 52885 | `ROM/375/93.DAT` | 1637808 |
| 52890–52892 (3 files) | `ROM/310/112.DAT` to `ROM/364/119.DAT` | 989968 to 990464 |
| 52895–52897 (3 files) | `ROM/310/113.DAT` to `ROM/364/120.DAT` | 534864 to 534864 |
| 52900–52902 (3 files) | `ROM9/1/5.DAT` to `ROM9/1/7.DAT` | 731952 to 731968 |
| 52905–52906 (2 files) | `ROM/328/81.DAT` to `ROM/363/59.DAT` | 1247360 to 1247472 |
| 52910–52911 (2 files) | `ROM9/1/15.DAT` to `ROM9/1/16.DAT` | 1011664 to 1011664 |
| 52915–52917 (3 files) | `ROM9/1/20.DAT` to `ROM9/1/22.DAT` | 1835984 to 1836096 |
| 52920–52923 (4 files) | `ROM9/1/25.DAT` to `ROM9/1/28.DAT` | 42240 to 1123536 |
| 52925–52928 (4 files) | `ROM/335/62.DAT` to `ROM/335/64.DAT` | 1415440 to 1431568 |
| 52930–52931 (2 files) | `ROM9/1/35.DAT` to `ROM9/1/36.DAT` | 2184608 to 2184608 |
| 52957–52959 (3 files) | `ROM9/1/62.DAT` to `ROM9/1/64.DAT` | 499040 to 2129648 |
| 52961 | `ROM/310/114.DAT` | 393264 |
| 52965–52970 (6 files) | `ROM9/1/70.DAT` to `ROM9/1/75.DAT` | 1162208 to 1752912 |
| 52972–52975 (4 files) | `ROM9/1/77.DAT` to `ROM9/1/80.DAT` | 651152 to 2082064 |
| 52988–52989 (2 files) | `ROM9/1/93.DAT` to `ROM9/1/94.DAT` | 1162208 to 1380176 |
| 52995–53047 (53 files) | `ROM9/1/100.DAT` to `ROM9/2/24.DAT` | 162016 to 1030016 |
| 53070–53091 (22 files) | `ROM9/2/47.DAT` to `ROM9/2/68.DAT` | 5584 to 191728 |
| 53093–53134 (42 files) | `ROM9/2/70.DAT` to `ROM9/2/111.DAT` | 11584 to 191936 |
| 53145–53161 (17 files) | `ROM/289/56.DAT` to `ROM/289/72.DAT` | 150144 to 1255984 |
| 53163–53184 (22 files) | `ROM/293/49.DAT` to `ROM/311/1.DAT` | 149536 to 2167264 |
| 53201–53263 (63 files) | `ROM/313/33.DAT` to `ROM/380/27.DAT` | 109808 to 3687392 |
| 53295–53658 (364 files) | `ROM/284/15.DAT` to `ROM/342/69.DAT` | 1472 to 262416 |
| 54295–54409 (115 files) | `ROM/303/15.DAT` to `ROM/348/119.DAT` | 65808 to 262432 |
| 54412–54444 (33 files) | `ROM/369/31.DAT` to `ROM/377/106.DAT` | 262416 to 1048848 |
| 55295–55324 (30 files) | `ROM/169/11.DAT` to `ROM/372/33.DAT` | 5840 to 135600 |
| 55326–55358 (33 files) | `ROM/188/69.DAT` to `ROM/169/27.DAT` | 5840 to 135600 |
| 55360–55392 (33 files) | `ROM/188/69.DAT` to `ROM/169/36.DAT` | 5840 to 135600 |
| 55394–55426 (33 files) | `ROM/188/69.DAT` to `ROM/170/47.DAT` | 5840 to 135600 |
| 55428–55460 (33 files) | `ROM/188/69.DAT` to `ROM/170/55.DAT` | 5776 to 135600 |
| 55462–55464 (3 files) | `ROM/188/69.DAT` to `ROM/170/55.DAT` | 5776 to 49392 |
| 55745–55747 (3 files) | `ROM/176/74.DAT` to `ROM/176/76.DAT` | 182176 to 4045984 |
| 56165–56167 (3 files) | `ROM/178/13.DAT` to `ROM/178/15.DAT` | 177840 to 4017008 |
| 56585–56610 (26 files) | `ROM/16/41.DAT` to `ROM/372/36.DAT` | 8416 to 254864 |
| 56614 | `ROM/371/13.DAT` | 50272 |
| 56685–56702 (18 files) | `ROM/10/9.DAT` to `ROM/173/58.DAT` | 9456 to 300832 |
| 56704–56707 (4 files) | `ROM/173/90.DAT` to `ROM/181/47.DAT` | 15984 to 163248 |
| 56709 | `ROM/181/49.DAT` | 6032 |
| 56711–56743 (33 files) | `ROM/181/51.DAT` to `ROM/184/24.DAT` | 16400 to 994064 |
| 56745–56805 (61 files) | `ROM/184/31.DAT` to `ROM/187/109.DAT` | 12816 to 370688 |
| 56807–56830 (24 files) | `ROM/187/111.DAT` to `ROM/188/65.DAT` | 9776 to 373840 |
| 56832–56838 (7 files) | `ROM/189/41.DAT` to `ROM/196/104.DAT` | 28912 to 281392 |
| 56840–56909 (70 files) | `ROM/197/0.DAT` to `ROM/212/45.DAT` | 7536 to 1349488 |
| 56911–56939 (29 files) | `ROM/212/47.DAT` to `ROM/214/58.DAT` | 6560 to 734272 |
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
| 61451–61466 (16 files) | `ROM/199/75.DAT` to `ROM/76/29.DAT` | 82160 to 348768 |
| 61499–61514 (16 files) | `ROM/199/78.DAT` to `ROM/78/35.DAT` | 54672 to 442144 |
| 61547–61562 (16 files) | `ROM/199/37.DAT` to `ROM/80/31.DAT` | 82160 to 253248 |
| 61595–61610 (16 files) | `ROM/202/39.DAT` to `ROM/82/30.DAT` | 82160 to 280368 |
| 61643–61658 (16 files) | `ROM/199/88.DAT` to `ROM/84/26.DAT` | 82160 to 409344 |
| 61691–61706 (16 files) | `ROM/199/109.DAT` to `ROM/86/22.DAT` | 82160 to 453232 |
| 61739–61754 (16 files) | `ROM/199/79.DAT` to `ROM/88/18.DAT` | 82160 to 415968 |
| 62811–62825 (15 files) | `ROM/239/66.DAT` to `ROM/267/27.DAT` | 9520 to 197808 |
| 62827 | `ROM/350/65.DAT` | 22608 |
| 62835–62841 (7 files) | `ROM/350/66.DAT` to `ROM/239/61.DAT` | 15568 to 49680 |
| 62846–62959 (114 files) | `ROM/267/80.DAT` to `ROM/361/93.DAT` | 12624 to 344064 |
| 62962–62983 (22 files) | `ROM/353/116.DAT` to `ROM/384/117.DAT` | 11952 to 318192 |
| 62985 | `ROM/387/22.DAT` | 108240 |
| 62988–62989 (2 files) | `ROM/387/95.DAT` to `ROM/387/87.DAT` | 20336 to 41008 |
| 63323–63369 (47 files) | `ROM/229/98.DAT` to `ROM/265/123.DAT` | 2256 to 22720 |
| 63371–63375 (5 files) | `ROM/217/110.DAT` to `ROM/286/85.DAT` | 6544 to 28928 |
| 63377 | `ROM/304/114.DAT` | 28928 |
| 63387–63501 (115 files) | `ROM/229/100.DAT` to `ROM/251/1.DAT` | 13296 to 132416 |
| 63503–63565 (63 files) | `ROM/286/87.DAT` to `ROM/251/13.DAT` | 16448 to 32544 |
| 63567–63629 (63 files) | `ROM/286/88.DAT` to `ROM/251/25.DAT` | 14640 to 33184 |
| 63631–63817 (187 files) | `ROM/286/89.DAT` to `ROM/266/2.DAT` | 2368 to 75968 |
| 63819–63823 (5 files) | `ROM/217/115.DAT` to `ROM/286/90.DAT` | 15104 to 28000 |
| 63825 | `ROM/304/119.DAT` | 28000 |
| 63835–63949 (115 files) | `ROM/229/110.DAT` to `ROM/251/61.DAT` | 13808 to 125344 |
| 63951–64013 (63 files) | `ROM/286/92.DAT` to `ROM/251/73.DAT` | 16480 to 31088 |
| 64015–64077 (63 files) | `ROM/286/93.DAT` to `ROM/251/85.DAT` | 14096 to 32544 |
| 64079–64265 (187 files) | `ROM/286/94.DAT` to `ROM/266/9.DAT` | 2256 to 75968 |
| 64267–64271 (5 files) | `ROM/217/120.DAT` to `ROM/291/74.DAT` | 6544 to 28608 |
| 64273 | `ROM/304/124.DAT` | 28608 |
| 64283–64397 (115 files) | `ROM/229/120.DAT` to `ROM/251/121.DAT` | 13456 to 133792 |
| 64399–64461 (63 files) | `ROM/291/76.DAT` to `ROM/252/5.DAT` | 16864 to 32048 |
| 64463–64525 (63 files) | `ROM/291/77.DAT` to `ROM/252/17.DAT` | 15104 to 33792 |
| 64527–64713 (187 files) | `ROM/291/78.DAT` to `ROM/266/16.DAT` | 2016 to 75968 |
| 64715–64719 (5 files) | `ROM/217/125.DAT` to `ROM/291/84.DAT` | 14272 to 27744 |
| 64721 | `ROM/305/1.DAT` | 27744 |
| 64731–64845 (115 files) | `ROM/230/2.DAT` to `ROM/252/53.DAT` | 14064 to 126656 |
| 64847–64909 (63 files) | `ROM/291/86.DAT` to `ROM/252/65.DAT` | 16512 to 31664 |
| 64911–64973 (63 files) | `ROM/291/87.DAT` to `ROM/252/77.DAT` | 14704 to 33872 |
| 64975–65161 (187 files) | `ROM/291/88.DAT` to `ROM/266/23.DAT` | 2928 to 75968 |
| 65163–65167 (5 files) | `ROM/218/2.DAT` to `ROM/291/94.DAT` | 7440 to 27168 |
| 65169 | `ROM/305/6.DAT` | 27168 |
| 65171–65175 (5 files) | `ROM/218/3.DAT` to `ROM/291/95.DAT` | 15376 to 27168 |
| 65177 | `ROM/305/7.DAT` | 27168 |
| 65179–65293 (115 files) | `ROM/230/12.DAT` to `ROM/252/115.DAT` | 9040 to 87104 |
| 65295–65301 (7 files) | `ROM/291/98.DAT` to `ROM/252/116.DAT` | 9040 to 14000 |
| 65303–65357 (55 files) | `ROM/291/99.DAT` to `ROM/253/0.DAT` | 9040 to 23088 |
| 65359–65365 (7 files) | `ROM/291/100.DAT` to `ROM/253/1.DAT` | 14368 to 25312 |
| 65367–65421 (55 files) | `ROM/291/101.DAT` to `ROM/253/13.DAT` | 9248 to 22048 |
| 65423–65429 (7 files) | `ROM/291/102.DAT` to `ROM/253/14.DAT` | 9296 to 13264 |
| 65431–65609 (179 files) | `ROM/291/103.DAT` to `ROM/266/30.DAT` | 2368 to 75968 |
| 65611–65615 (5 files) | `ROM/218/12.DAT` to `ROM/291/109.DAT` | 14960 to 28128 |
| 65617 | `ROM/305/16.DAT` | 28128 |
| 65627–65741 (115 files) | `ROM/230/83.DAT` to `ROM/253/50.DAT` | 13808 to 132448 |
| 65743–65805 (63 files) | `ROM/291/111.DAT` to `ROM/253/62.DAT` | 16480 to 31168 |
| 65807–65869 (63 files) | `ROM/291/112.DAT` to `ROM/253/74.DAT` | 13936 to 33264 |
| 65871–66057 (187 files) | `ROM/291/113.DAT` to `ROM/266/37.DAT` | 1728 to 75968 |
| 66059–66063 (5 files) | `ROM/218/17.DAT` to `ROM/291/119.DAT` | 5904 to 28112 |
| 66065 | `ROM/305/21.DAT` | 28112 |
| 66075–66189 (115 files) | `ROM/230/22.DAT` to `ROM/253/110.DAT` | 13424 to 138464 |
| 66191–66253 (63 files) | `ROM/291/121.DAT` to `ROM/253/122.DAT` | 16128 to 34528 |
| 66255–66317 (63 files) | `ROM/291/122.DAT` to `ROM/254/6.DAT` | 14896 to 36272 |
| 66319–66458 (140 files) | `ROM/291/123.DAT` to `ROM/308/48.DAT` | 10304 to 75968 |
| 66460 | `ROM/247/40.DAT` | 13328 |
| 66462 | `ROM/242/53.DAT` | 16976 |
| 66464–66466 (3 files) | `ROM/246/32.DAT` to `ROM/246/34.DAT` | 12160 to 23232 |
| 66469 | `ROM/246/35.DAT` | 11344 |
| 66471 | `ROM/246/36.DAT` | 14832 |
| 66474–66475 (2 files) | `ROM/262/10.DAT` to `ROM/263/105.DAT` | 10752 to 17424 |
| 66478–66483 (6 files) | `ROM/264/119.DAT` to `ROM/266/81.DAT` | 12304 to 39680 |
| 66485–66488 (4 files) | `ROM/266/104.DAT` to `ROM/269/50.DAT` | 21136 to 33296 |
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
| 66529 | `ROM/279/72.DAT` | 18128 |
| 66531–66532 (2 files) | `ROM/279/73.DAT` to `ROM/279/74.DAT` | 23600 to 24256 |
| 66534 | `ROM/279/75.DAT` | 24064 |
| 66536 | `ROM/279/76.DAT` | 26224 |
| 66538–66542 (5 files) | `ROM/279/116.DAT` to `ROM/280/66.DAT` | 21968 to 36656 |
| 66544 | `ROM/281/55.DAT` | 15152 |
| 66546–66547 (2 files) | `ROM/281/56.DAT` to `ROM/281/57.DAT` | 14128 to 15296 |
| 66552–66554 (3 files) | `ROM/288/29.DAT` to `ROM/290/4.DAT` | 12272 to 21472 |
| 66556 | `ROM/290/5.DAT` | 21328 |
| 66558 | `ROM/290/6.DAT` | 14784 |
| 66560 | `ROM/304/73.DAT` | 11728 |
| 66562–66564 (3 files) | `ROM/292/1.DAT` to `ROM/292/3.DAT` | 12768 to 20736 |
| 66568 | `ROM/304/74.DAT` | 18576 |
| 66574–66576 (3 files) | `ROM/304/75.DAT` to `ROM/308/50.DAT` | 14240 to 21472 |
| 66578 | `ROM/308/51.DAT` | 21248 |
| 66580 | `ROM/308/52.DAT` | 14784 |
| 66582–66584 (3 files) | `ROM/313/103.DAT` to `ROM/313/104.DAT` | 22912 to 22912 |
| 66588 | `ROM/247/41.DAT` | 13328 |
| 66590 | `ROM/242/54.DAT` | 16976 |
| 66592–66594 (3 files) | `ROM/246/37.DAT` to `ROM/246/39.DAT` | 12160 to 23232 |
| 66597 | `ROM/246/40.DAT` | 11344 |
| 66599 | `ROM/246/41.DAT` | 14832 |
| 66602–66603 (2 files) | `ROM/262/11.DAT` to `ROM/263/106.DAT` | 10752 to 17424 |
| 66606–66611 (6 files) | `ROM/264/122.DAT` to `ROM/266/82.DAT` | 12304 to 39680 |
| 66613–66616 (4 files) | `ROM/266/105.DAT` to `ROM/269/51.DAT` | 21136 to 33296 |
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
| 66657 | `ROM/279/77.DAT` | 18128 |
| 66659–66660 (2 files) | `ROM/279/78.DAT` to `ROM/279/79.DAT` | 23600 to 24256 |
| 66662 | `ROM/279/80.DAT` | 24064 |
| 66664 | `ROM/279/81.DAT` | 26224 |
| 66666–66670 (5 files) | `ROM/279/117.DAT` to `ROM/280/67.DAT` | 21968 to 36656 |
| 66672 | `ROM/281/58.DAT` | 15152 |
| 66674–66675 (2 files) | `ROM/281/59.DAT` to `ROM/281/60.DAT` | 14128 to 15296 |
| 66680–66682 (3 files) | `ROM/288/30.DAT` to `ROM/290/8.DAT` | 12272 to 21472 |
| 66684 | `ROM/290/9.DAT` | 21328 |
| 66686 | `ROM/290/10.DAT` | 14784 |
| 66688 | `ROM/304/76.DAT` | 11728 |
| 66690–66692 (3 files) | `ROM/292/4.DAT` to `ROM/292/6.DAT` | 12768 to 20736 |
| 66696 | `ROM/304/77.DAT` | 18576 |
| 66702–66704 (3 files) | `ROM/304/78.DAT` to `ROM/308/54.DAT` | 14240 to 21472 |
| 66706 | `ROM/308/55.DAT` | 21248 |
| 66708 | `ROM/308/56.DAT` | 14784 |
| 66710–66712 (3 files) | `ROM/313/105.DAT` to `ROM/313/106.DAT` | 22912 to 22912 |
| 66716 | `ROM/247/42.DAT` | 13328 |
| 66718 | `ROM/242/55.DAT` | 16976 |
| 66720–66722 (3 files) | `ROM/246/42.DAT` to `ROM/246/44.DAT` | 12160 to 23232 |
| 66725 | `ROM/246/45.DAT` | 11344 |
| 66727 | `ROM/246/46.DAT` | 14832 |
| 66730–66731 (2 files) | `ROM/262/12.DAT` to `ROM/263/107.DAT` | 10752 to 17424 |
| 66734–66739 (6 files) | `ROM/264/125.DAT` to `ROM/266/83.DAT` | 12304 to 39680 |
| 66741–66744 (4 files) | `ROM/266/106.DAT` to `ROM/269/52.DAT` | 21136 to 33296 |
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
| 66785 | `ROM/279/82.DAT` | 18128 |
| 66787–66788 (2 files) | `ROM/279/83.DAT` to `ROM/279/84.DAT` | 23600 to 24256 |
| 66790 | `ROM/279/85.DAT` | 24064 |
| 66792 | `ROM/279/86.DAT` | 26224 |
| 66794–66798 (5 files) | `ROM/279/118.DAT` to `ROM/280/68.DAT` | 21968 to 36656 |
| 66800 | `ROM/281/61.DAT` | 15152 |
| 66802–66803 (2 files) | `ROM/281/62.DAT` to `ROM/281/63.DAT` | 14128 to 15296 |
| 66808–66810 (3 files) | `ROM/288/31.DAT` to `ROM/290/12.DAT` | 12272 to 21472 |
| 66812 | `ROM/290/13.DAT` | 21328 |
| 66814 | `ROM/290/14.DAT` | 14784 |
| 66816 | `ROM/304/79.DAT` | 11728 |
| 66818–66820 (3 files) | `ROM/292/7.DAT` to `ROM/292/9.DAT` | 12768 to 20736 |
| 66824 | `ROM/304/80.DAT` | 18576 |
| 66830–66832 (3 files) | `ROM/304/81.DAT` to `ROM/308/58.DAT` | 14240 to 21472 |
| 66834 | `ROM/308/59.DAT` | 21248 |
| 66836 | `ROM/308/60.DAT` | 14784 |
| 66838–66840 (3 files) | `ROM/313/107.DAT` to `ROM/313/108.DAT` | 22912 to 22912 |
| 66844 | `ROM/247/43.DAT` | 13328 |
| 66846 | `ROM/242/56.DAT` | 16976 |
| 66848–66850 (3 files) | `ROM/246/47.DAT` to `ROM/246/49.DAT` | 12160 to 23232 |
| 66853 | `ROM/246/50.DAT` | 11344 |
| 66855 | `ROM/246/51.DAT` | 14832 |
| 66858–66859 (2 files) | `ROM/262/13.DAT` to `ROM/263/108.DAT` | 10752 to 17424 |
| 66862–66867 (6 files) | `ROM/265/0.DAT` to `ROM/266/84.DAT` | 12304 to 39680 |
| 66869–66872 (4 files) | `ROM/266/107.DAT` to `ROM/269/53.DAT` | 21136 to 33296 |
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
| 66913 | `ROM/279/87.DAT` | 18128 |
| 66915–66916 (2 files) | `ROM/279/88.DAT` to `ROM/279/89.DAT` | 23600 to 24256 |
| 66918 | `ROM/279/90.DAT` | 24064 |
| 66920 | `ROM/279/91.DAT` | 26224 |
| 66922–66926 (5 files) | `ROM/279/119.DAT` to `ROM/280/69.DAT` | 21968 to 36656 |
| 66928 | `ROM/281/64.DAT` | 15152 |
| 66930–66931 (2 files) | `ROM/281/65.DAT` to `ROM/281/66.DAT` | 14128 to 15296 |
| 66936–66938 (3 files) | `ROM/288/32.DAT` to `ROM/290/16.DAT` | 12272 to 21472 |
| 66940 | `ROM/290/17.DAT` | 21328 |
| 66942 | `ROM/290/18.DAT` | 14784 |
| 66944 | `ROM/304/82.DAT` | 11728 |
| 66946–66948 (3 files) | `ROM/292/10.DAT` to `ROM/292/12.DAT` | 12768 to 20736 |
| 66952 | `ROM/304/83.DAT` | 18576 |
| 66958–66960 (3 files) | `ROM/304/84.DAT` to `ROM/308/62.DAT` | 14240 to 21472 |
| 66962 | `ROM/308/63.DAT` | 21248 |
| 66964 | `ROM/308/64.DAT` | 14784 |
| 66966–66968 (3 files) | `ROM/313/109.DAT` to `ROM/313/110.DAT` | 22912 to 22912 |
| 66972 | `ROM/247/44.DAT` | 13328 |
| 66974 | `ROM/242/57.DAT` | 16976 |
| 66976–66978 (3 files) | `ROM/246/52.DAT` to `ROM/246/54.DAT` | 12160 to 23232 |
| 66981 | `ROM/246/55.DAT` | 11344 |
| 66983 | `ROM/246/56.DAT` | 14832 |
| 66986–66987 (2 files) | `ROM/262/14.DAT` to `ROM/263/109.DAT` | 10752 to 17424 |
| 66990–66995 (6 files) | `ROM/265/3.DAT` to `ROM/266/85.DAT` | 12304 to 39680 |
| 66997–67000 (4 files) | `ROM/266/108.DAT` to `ROM/269/54.DAT` | 21136 to 33296 |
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
| 67041 | `ROM/279/92.DAT` | 18128 |
| 67043–67044 (2 files) | `ROM/279/93.DAT` to `ROM/279/94.DAT` | 23600 to 24256 |
| 67046 | `ROM/279/95.DAT` | 24064 |
| 67048 | `ROM/279/96.DAT` | 26224 |
| 67050–67054 (5 files) | `ROM/279/120.DAT` to `ROM/280/70.DAT` | 21968 to 36656 |
| 67056 | `ROM/281/67.DAT` | 15152 |
| 67058–67059 (2 files) | `ROM/281/68.DAT` to `ROM/281/69.DAT` | 14128 to 15296 |
| 67064–67066 (3 files) | `ROM/288/33.DAT` to `ROM/290/20.DAT` | 12272 to 21472 |
| 67068 | `ROM/290/21.DAT` | 21328 |
| 67070 | `ROM/290/22.DAT` | 14784 |
| 67072 | `ROM/304/85.DAT` | 11728 |
| 67074–67076 (3 files) | `ROM/292/13.DAT` to `ROM/292/15.DAT` | 12768 to 20736 |
| 67080 | `ROM/304/86.DAT` | 18576 |
| 67086–67088 (3 files) | `ROM/304/87.DAT` to `ROM/308/66.DAT` | 14240 to 21472 |
| 67090 | `ROM/308/67.DAT` | 21248 |
| 67092 | `ROM/308/68.DAT` | 14784 |
| 67094–67096 (3 files) | `ROM/313/111.DAT` to `ROM/313/112.DAT` | 22912 to 22912 |
| 67100 | `ROM/247/45.DAT` | 13328 |
| 67102 | `ROM/242/58.DAT` | 16976 |
| 67104–67106 (3 files) | `ROM/246/57.DAT` to `ROM/246/59.DAT` | 12160 to 23232 |
| 67109 | `ROM/246/60.DAT` | 11344 |
| 67111 | `ROM/246/61.DAT` | 14832 |
| 67114–67115 (2 files) | `ROM/262/15.DAT` to `ROM/263/110.DAT` | 10752 to 17424 |
| 67118–67123 (6 files) | `ROM/265/6.DAT` to `ROM/266/86.DAT` | 12304 to 39680 |
| 67125–67128 (4 files) | `ROM/266/109.DAT` to `ROM/269/55.DAT` | 21136 to 33296 |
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
| 67169 | `ROM/279/97.DAT` | 18128 |
| 67171–67172 (2 files) | `ROM/279/98.DAT` to `ROM/279/99.DAT` | 23600 to 24256 |
| 67174 | `ROM/279/100.DAT` | 24064 |
| 67176 | `ROM/279/101.DAT` | 26224 |
| 67178–67182 (5 files) | `ROM/279/121.DAT` to `ROM/280/71.DAT` | 21968 to 36656 |
| 67184 | `ROM/281/70.DAT` | 15152 |
| 67186–67187 (2 files) | `ROM/281/71.DAT` to `ROM/281/72.DAT` | 14128 to 15296 |
| 67192–67194 (3 files) | `ROM/288/34.DAT` to `ROM/290/24.DAT` | 12272 to 21472 |
| 67196 | `ROM/290/25.DAT` | 21328 |
| 67198 | `ROM/290/26.DAT` | 14784 |
| 67200 | `ROM/304/88.DAT` | 11728 |
| 67202–67204 (3 files) | `ROM/292/16.DAT` to `ROM/292/18.DAT` | 12768 to 20736 |
| 67208 | `ROM/304/89.DAT` | 18576 |
| 67214–67216 (3 files) | `ROM/304/90.DAT` to `ROM/308/70.DAT` | 14240 to 21472 |
| 67218 | `ROM/308/71.DAT` | 21248 |
| 67220 | `ROM/308/72.DAT` | 14784 |
| 67222–67224 (3 files) | `ROM/313/113.DAT` to `ROM/313/114.DAT` | 22912 to 22912 |
| 67228 | `ROM/247/46.DAT` | 13328 |
| 67230 | `ROM/242/59.DAT` | 16976 |
| 67232–67234 (3 files) | `ROM/246/62.DAT` to `ROM/246/64.DAT` | 12160 to 23232 |
| 67237 | `ROM/246/65.DAT` | 11344 |
| 67239 | `ROM/246/66.DAT` | 14832 |
| 67242–67243 (2 files) | `ROM/262/16.DAT` to `ROM/263/111.DAT` | 10752 to 17424 |
| 67246–67251 (6 files) | `ROM/265/9.DAT` to `ROM/266/87.DAT` | 12304 to 39680 |
| 67253–67256 (4 files) | `ROM/266/110.DAT` to `ROM/269/56.DAT` | 21136 to 33296 |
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
| 67297 | `ROM/279/102.DAT` | 18128 |
| 67299–67300 (2 files) | `ROM/279/103.DAT` to `ROM/279/104.DAT` | 23600 to 24256 |
| 67302 | `ROM/279/105.DAT` | 24064 |
| 67304 | `ROM/279/106.DAT` | 26224 |
| 67306–67310 (5 files) | `ROM/279/122.DAT` to `ROM/280/72.DAT` | 21968 to 36656 |
| 67312 | `ROM/281/73.DAT` | 15152 |
| 67314–67315 (2 files) | `ROM/281/74.DAT` to `ROM/281/75.DAT` | 14128 to 15296 |
| 67320–67322 (3 files) | `ROM/288/35.DAT` to `ROM/290/28.DAT` | 12272 to 21472 |
| 67324 | `ROM/290/29.DAT` | 21328 |
| 67326 | `ROM/290/30.DAT` | 14784 |
| 67328 | `ROM/304/91.DAT` | 11728 |
| 67330–67332 (3 files) | `ROM/292/19.DAT` to `ROM/292/21.DAT` | 12768 to 20736 |
| 67336 | `ROM/304/92.DAT` | 18576 |
| 67342–67344 (3 files) | `ROM/304/93.DAT` to `ROM/308/74.DAT` | 14240 to 21472 |
| 67346 | `ROM/308/75.DAT` | 21248 |
| 67348 | `ROM/308/76.DAT` | 14784 |
| 67350–67352 (3 files) | `ROM/313/115.DAT` to `ROM/313/116.DAT` | 22912 to 22912 |
| 67355–67378 (24 files) | `ROM/10/9.DAT` to `ROM/216/4.DAT` | 7504 to 803456 |
| 67380–67545 (166 files) | `ROM/217/19.DAT` to `ROM8/0/34.DAT` | 2544 to 1175568 |
| 67547–67610 (64 files) | `ROM8/0/36.DAT` to `ROM/239/63.DAT` | 5952 to 1118496 |
| 70435–70450 (16 files) | `ROM/10/9.DAT` to `ROM/239/103.DAT` | 8624 to 450864 |
| 70452–70453 (2 files) | `ROM/239/105.DAT` to `ROM/239/106.DAT` | 223648 to 223904 |
| 70455–70468 (14 files) | `ROM/239/108.DAT` to `ROM/239/121.DAT` | 27408 to 396400 |
| 70470–70579 (110 files) | `ROM/239/123.DAT` to `ROM/301/118.DAT` | 9680 to 773952 |
| 70581–70592 (12 files) | `ROM/302/12.DAT` to `ROM/303/14.DAT` | 12704 to 205920 |
| 70594–70864 (271 files) | `ROM/304/95.DAT` to `ROM/348/123.DAT` | 6304 to 711520 |
| 70866–70933 (68 files) | `ROM/348/125.DAT` to `ROM/350/42.DAT` | 9552 to 736432 |
| 70935–70945 (11 files) | `ROM/350/44.DAT` to `ROM/350/55.DAT` | 37776 to 325040 |
| 71247–71258 (12 files) | `ROM/268/13.DAT` to `ROM/282/6.DAT` | 2256 to 32400 |
| 71260–71261 (2 files) | `ROM/308/77.DAT` to `ROM/333/22.DAT` | 20112 to 23456 |
| 71263–71266 (4 files) | `ROM/282/32.DAT` to `ROM/305/26.DAT` | 12464 to 15936 |
| 71268–71286 (19 files) | `ROM/326/117.DAT` to `ROM/307/65.DAT` | 2256 to 32496 |
| 71290–71293 (4 files) | `ROM/312/14.DAT` to `ROM/310/57.DAT` | 4048 to 24544 |
| 71295–71306 (12 files) | `ROM/313/117.DAT` to `ROM/324/98.DAT` | 17504 to 28288 |
| 71310–71323 (14 files) | `ROM/325/101.DAT` to `ROM/328/96.DAT` | 6352 to 39728 |
| 71327 | `ROM/335/96.DAT` | 21648 |
| 71329–71330 (2 files) | `ROM/335/97.DAT` to `ROM/335/98.DAT` | 22496 to 23040 |
| 71334 | `ROM/335/99.DAT` | 28912 |
| 71336 | `ROM/338/121.DAT` | 21952 |
| 71339–71345 (7 files) | `ROM/343/33.DAT` to `ROM/343/36.DAT` | 12800 to 32848 |
| 71347–71349 (3 files) | `ROM/343/37.DAT` to `ROM/343/39.DAT` | 16144 to 16928 |
| 71362–71365 (4 files) | `ROM/351/86.DAT` to `ROM/352/14.DAT` | 21856 to 22896 |
| 71370 | `ROM/383/23.DAT` | 7184 |
| 71373 | `ROM/353/66.DAT` | 22352 |
| 71376–71377 (2 files) | `ROM/353/40.DAT` to `ROM/352/121.DAT` | 15392 to 25952 |
| 71381–71383 (3 files) | `ROM/358/25.DAT` to `ROM/361/94.DAT` | 15616 to 22336 |
| 71385–71386 (2 files) | `ROM/362/28.DAT` to `ROM/362/99.DAT` | 14704 to 16096 |
| 71389 | `ROM/364/70.DAT` | 28928 |
| 71391–71399 (9 files) | `ROM/365/95.DAT` to `ROM/378/126.DAT` | 7312 to 32400 |
| 71401 | `ROM/369/72.DAT` | 16416 |
| 71403 | `ROM/373/15.DAT` | 15520 |
| 71406–71414 (9 files) | `ROM/374/52.DAT` to `ROM/379/2.DAT` | 5760 to 24288 |
| 71416–71420 (5 files) | `ROM/381/35.DAT` to `ROM/382/70.DAT` | 2272 to 15696 |
| 71440–71449 (10 files) | `ROM/383/58.DAT` to `ROM/387/6.DAT` | 2272 to 27792 |
| 71503–71682 (180 files) | `ROM/268/15.DAT` to `ROM/28/8.DAT` | 53104 to 163664 |
| 71690–71694 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71696–71707 (12 files) | `ROM/383/63.DAT` to `ROM/28/8.DAT` | 53424 to 59168 |
| 71710–71714 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71716–71769 (54 files) | `ROM/28/8.DAT` to `ROM/28/53.DAT` | 15760 to 54384 |
| 71771–71772 (2 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71775–71791 (17 files) | `ROM/282/36.DAT` to `ROM/304/13.DAT` | 15360 to 23200 |
| 71793–71796 (4 files) | `ROM/305/35.DAT` to `ROM/335/104.DAT` | 19696 to 23200 |
| 71799–71810 (12 files) | `ROM/28/53.DAT` to `ROM/315/53.DAT` | 16352 to 21744 |
| 71812–71814 (3 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71816–71834 (19 files) | `ROM/28/53.DAT` to `ROM/328/112.DAT` | 16448 to 25488 |
| 71836–71838 (3 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71840–71842 (3 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71844–71852 (9 files) | `ROM/28/53.DAT` to `ROM/343/45.DAT` | 16448 to 31888 |
| 71854–71855 (2 files) | `ROM/346/12.DAT` to `ROM/348/47.DAT` | 19728 to 21184 |
| 71857 | `ROM/28/53.DAT` | 16448 |
| 71859–71882 (24 files) | `ROM/28/53.DAT` to `ROM/383/25.DAT` | 16448 to 18448 |
| 71885 | `ROM/28/53.DAT` | 16448 |
| 71887 | `ROM/28/53.DAT` | 16448 |
| 71889–71909 (21 files) | `ROM/28/53.DAT` to `ROM/368/93.DAT` | 16240 to 18528 |
| 71912–71918 (7 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 18960 |
| 71920 | `ROM/28/53.DAT` | 16448 |
| 71922–71933 (12 files) | `ROM/379/8.DAT` to `ROM/382/8.DAT` | 16064 to 19264 |
| 71935–71938 (4 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71941–71942 (2 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71945–71950 (6 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71952–71963 (12 files) | `ROM/383/68.DAT` to `ROM/28/53.DAT` | 16064 to 19264 |
| 71966–71970 (5 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71972–72047 (76 files) | `ROM/28/53.DAT` to `ROM/28/85.DAT` | 16448 to 47040 |
| 72049–72066 (18 files) | `ROM/305/39.DAT` to `ROM/315/54.DAT` | 24304 to 49472 |
| 72068–72070 (3 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72072–72090 (19 files) | `ROM/28/85.DAT` to `ROM/328/119.DAT` | 24832 to 37040 |
| 72092–72094 (3 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72096–72108 (13 files) | `ROM/335/107.DAT` to `ROM/343/47.DAT` | 24832 to 70864 |
| 72110–72111 (2 files) | `ROM/346/13.DAT` to `ROM/348/48.DAT` | 31232 to 36624 |
| 72113–72143 (31 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24576 to 70864 |
| 72145–72165 (21 files) | `ROM/28/85.DAT` to `ROM/368/94.DAT` | 24576 to 30352 |
| 72168–72176 (9 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 43856 |
| 72178–72195 (18 files) | `ROM/379/11.DAT` to `ROM/28/85.DAT` | 24304 to 70864 |
| 72200–72201 (2 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72204–72206 (3 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72208–72219 (12 files) | `ROM/383/73.DAT` to `ROM/28/85.DAT` | 24304 to 27648 |
| 72222–72226 (5 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72228–72281 (54 files) | `ROM/28/85.DAT` to `ROM/304/15.DAT` | 15376 to 26112 |
| 72283–72284 (2 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72287–72303 (17 files) | `ROM/282/40.DAT` to `ROM/28/117.DAT` | 16432 to 27216 |
| 72305–72308 (4 files) | `ROM/305/43.DAT` to `ROM/335/109.DAT` | 18352 to 24896 |
| 72311–72322 (12 files) | `ROM/28/117.DAT` to `ROM/315/55.DAT` | 17856 to 27008 |
| 72324–72326 (3 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72328–72346 (19 files) | `ROM/28/117.DAT` to `ROM/328/126.DAT` | 18336 to 38192 |
| 72348–72350 (3 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72352–72354 (3 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72356–72364 (9 files) | `ROM/28/117.DAT` to `ROM/343/50.DAT` | 18336 to 36560 |
| 72366–72367 (2 files) | `ROM/346/14.DAT` to `ROM/348/49.DAT` | 22640 to 24496 |
| 72369–72397 (29 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18288 to 18336 |
| 72399 | `ROM/28/117.DAT` | 18336 |
| 72401–72421 (21 files) | `ROM/28/117.DAT` to `ROM/368/95.DAT` | 15088 to 26112 |
| 72424–72430 (7 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18288 to 18336 |
| 72432 | `ROM/28/117.DAT` | 18336 |
| 72434–72445 (12 files) | `ROM/379/14.DAT` to `ROM/382/28.DAT` | 14496 to 20704 |
| 72447–72450 (4 files) | `ROM/28/117.DAT` to `ROM/383/15.DAT` | 17760 to 18336 |
| 72452 | `ROM/28/117.DAT` | 18336 |
| 72455 | `ROM/28/117.DAT` | 18336 |
| 72457–72462 (6 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72464–72475 (12 files) | `ROM/383/78.DAT` to `ROM/28/117.DAT` | 15088 to 20704 |
| 72478–72481 (4 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72484–72665 (182 files) | `ROM/28/117.DAT` to `ROM/349/24.DAT` | 10640 to 74000 |
| 72669–72686 (18 files) | `ROM/354/95.DAT` to `ROM/357/46.DAT` | 14080 to 30240 |
| 72688–72793 (106 files) | `ROM/353/4.DAT` to `ROM/304/16.DAT` | 2368 to 66640 |
| 72795–72797 (3 files) | `ROM/282/9.DAT` to `ROM/333/23.DAT` | 11984 to 23456 |
| 72799–72802 (4 files) | `ROM/282/42.DAT` to `ROM/305/46.DAT` | 12048 to 15936 |
| 72804–72822 (19 files) | `ROM/327/1.DAT` to `ROM/307/66.DAT` | 2368 to 31952 |
| 72826–72828 (3 files) | `ROM/312/29.DAT` to `ROM/312/31.DAT` | 4160 to 20112 |
| 72830–72842 (13 files) | `ROM/310/64.DAT` to `ROM/324/112.DAT` | 13808 to 28256 |
| 72846–72859 (14 files) | `ROM/325/102.DAT` to `ROM/329/24.DAT` | 6352 to 38944 |
| 72863 | `ROM/335/118.DAT` | 21072 |
| 72865–72866 (2 files) | `ROM/335/119.DAT` to `ROM/335/120.DAT` | 21344 to 22528 |
| 72871–72872 (2 files) | `ROM/335/121.DAT` to `ROM/338/125.DAT` | 21952 to 23760 |
| 72875–72881 (7 files) | `ROM/343/64.DAT` to `ROM/343/67.DAT` | 12752 to 32368 |
| 72883–72885 (3 files) | `ROM/343/68.DAT` to `ROM/343/70.DAT` | 15952 to 16848 |
| 72898–72901 (4 files) | `ROM/351/88.DAT` to `ROM/352/15.DAT` | 22032 to 23136 |
| 72906 | `ROM/383/28.DAT` | 7120 |
| 72909 | `ROM/353/67.DAT` | 22032 |
| 72912–72913 (2 files) | `ROM/353/42.DAT` to `ROM/352/122.DAT` | 16272 to 26176 |
| 72917–72919 (3 files) | `ROM/358/31.DAT` to `ROM/361/96.DAT` | 14176 to 21184 |
| 72921–72922 (2 files) | `ROM/362/35.DAT` to `ROM/362/104.DAT` | 14768 to 16224 |
| 72925 | `ROM/364/71.DAT` | 28000 |
| 72927–72935 (9 files) | `ROM/366/12.DAT` to `ROM/379/17.DAT` | 7312 to 32304 |
| 72937 | `ROM/369/82.DAT` | 15936 |
| 72939 | `ROM/373/16.DAT` | 15728 |
| 72942–72950 (9 files) | `ROM/374/57.DAT` to `ROM/379/21.DAT` | 5824 to 22848 |
| 72952–72956 (5 files) | `ROM/381/36.DAT` to `ROM/382/75.DAT` | 2272 to 15392 |
| 72976–72985 (10 files) | `ROM/383/83.DAT` to `ROM/387/7.DAT` | 2272 to 28592 |
| 73039–73218 (180 files) | `ROM/277/66.DAT` to `ROM/32/112.DAT` | 53120 to 160800 |
| 73226–73230 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73232–73243 (12 files) | `ROM/383/88.DAT` to `ROM/32/112.DAT` | 53136 to 60704 |
| 73246–73250 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73252–73306 (55 files) | `ROM/32/112.DAT` to `ROM/33/29.DAT` | 15920 to 53136 |
| 73308 | `ROM/33/29.DAT` | 16480 |
| 73311–73327 (17 files) | `ROM/282/46.DAT` to `ROM/304/21.DAT` | 16128 to 23056 |
| 73329–73332 (4 files) | `ROM/305/55.DAT` to `ROM/335/126.DAT` | 20528 to 22688 |
| 73335–73346 (12 files) | `ROM/33/29.DAT` to `ROM/315/59.DAT` | 16480 to 21856 |
| 73348–73350 (3 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73352–73370 (19 files) | `ROM/33/29.DAT` to `ROM/329/40.DAT` | 16480 to 25248 |
| 73372–73374 (3 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73376–73379 (4 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73381–73388 (8 files) | `ROM/33/29.DAT` to `ROM/343/76.DAT` | 16480 to 29424 |
| 73390–73391 (2 files) | `ROM/346/17.DAT` to `ROM/348/52.DAT` | 19248 to 21552 |
| 73393 | `ROM/33/29.DAT` | 16480 |
| 73395–73418 (24 files) | `ROM/33/29.DAT` to `ROM/383/30.DAT` | 16480 to 19232 |
| 73421–73422 (2 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73425–73445 (21 files) | `ROM/33/29.DAT` to `ROM/368/98.DAT` | 15920 to 18624 |
| 73448–73454 (7 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 19296 |
| 73456 | `ROM/33/29.DAT` | 16480 |
| 73458–73470 (13 files) | `ROM/379/27.DAT` to `ROM/33/29.DAT` | 15792 to 19712 |
| 73472–73474 (3 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73477–73478 (2 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73481–73486 (6 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73488–73499 (12 files) | `ROM/383/93.DAT` to `ROM/33/29.DAT` | 15872 to 19712 |
| 73502–73506 (5 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73508–73583 (76 files) | `ROM/33/29.DAT` to `ROM/33/61.DAT` | 16480 to 48672 |
| 73585–73602 (18 files) | `ROM/305/59.DAT` to `ROM/315/60.DAT` | 23136 to 49408 |
| 73604–73606 (3 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73608–73626 (19 files) | `ROM/33/61.DAT` to `ROM/329/47.DAT` | 24528 to 36768 |
| 73628–73630 (3 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73632–73644 (13 files) | `ROM/336/1.DAT` to `ROM/343/78.DAT` | 24528 to 59424 |
| 73646–73647 (2 files) | `ROM/346/18.DAT` to `ROM/348/53.DAT` | 29968 to 35472 |
| 73649–73679 (31 files) | `ROM/33/61.DAT` to `ROM/357/50.DAT` | 23344 to 59424 |
| 73681–73701 (21 files) | `ROM/33/61.DAT` to `ROM/368/99.DAT` | 23344 to 29328 |
| 73704–73712 (9 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24464 to 42496 |
| 73714–73731 (18 files) | `ROM/379/30.DAT` to `ROM/33/61.DAT` | 23344 to 59424 |
| 73736–73737 (2 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73740–73742 (3 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73744–73755 (12 files) | `ROM/383/98.DAT` to `ROM/33/61.DAT` | 23344 to 26960 |
| 73758–73762 (5 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73764–73818 (55 files) | `ROM/33/61.DAT` to `ROM/33/93.DAT` | 14880 to 24528 |
| 73820 | `ROM/33/93.DAT` | 17024 |
| 73823–73839 (17 files) | `ROM/282/50.DAT` to `ROM/33/93.DAT` | 15376 to 26416 |
| 73841–73844 (4 files) | `ROM/305/63.DAT` to `ROM/336/3.DAT` | 18624 to 25392 |
| 73847–73858 (12 files) | `ROM/33/93.DAT` to `ROM/315/61.DAT` | 17024 to 26832 |
| 73860–73862 (3 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 73864–73882 (19 files) | `ROM/33/93.DAT` to `ROM/329/54.DAT` | 17024 to 36064 |
| 73884–73886 (3 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 73888–73891 (4 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 73893–73900 (8 files) | `ROM/33/93.DAT` to `ROM/343/81.DAT` | 17024 to 33968 |
| 73902–73903 (2 files) | `ROM/346/19.DAT` to `ROM/348/54.DAT` | 20016 to 23424 |
| 73905–73934 (30 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 16848 to 17024 |
| 73937–73957 (21 files) | `ROM/33/93.DAT` to `ROM/368/100.DAT` | 15184 to 23024 |
| 73960–73966 (7 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 16848 to 17024 |
| 73968 | `ROM/33/93.DAT` | 17024 |
| 73970–73982 (13 files) | `ROM/379/33.DAT` to `ROM/33/93.DAT` | 14720 to 19600 |
| 73984–73986 (3 files) | `ROM/33/93.DAT` to `ROM/383/16.DAT` | 16480 to 17024 |
| 73988 | `ROM/33/93.DAT` | 17024 |
| 73991 | `ROM/33/93.DAT` | 17024 |
| 73993–73998 (6 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 74000–74011 (12 files) | `ROM/383/103.DAT` to `ROM/33/93.DAT` | 15280 to 19600 |
| 74014–74017 (4 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 74020–74201 (182 files) | `ROM/33/93.DAT` to `ROM/349/26.DAT` | 10640 to 74000 |
| 74205–74222 (18 files) | `ROM/354/96.DAT` to `ROM/357/51.DAT` | 14080 to 30240 |
| 74224–74330 (107 files) | `ROM/353/5.DAT` to `ROM/282/12.DAT` | 2256 to 66640 |
| 74332–74333 (2 files) | `ROM/308/81.DAT` to `ROM/333/24.DAT` | 20384 to 25376 |
| 74335–74338 (4 files) | `ROM/282/52.DAT` to `ROM/305/66.DAT` | 11728 to 17296 |
| 74340–74358 (19 files) | `ROM/327/13.DAT` to `ROM/307/67.DAT` | 2256 to 31888 |
| 74362–74365 (4 files) | `ROM/312/44.DAT` to `ROM/310/71.DAT` | 4048 to 22016 |
| 74367–74378 (12 files) | `ROM/314/1.DAT` to `ROM/324/126.DAT` | 15968 to 28992 |
| 74382–74395 (14 files) | `ROM/325/103.DAT` to `ROM/329/80.DAT` | 6352 to 36416 |
| 74399 | `ROM/336/12.DAT` | 22032 |
| 74401–74402 (2 files) | `ROM/336/13.DAT` to `ROM/336/14.DAT` | 23696 to 23952 |
| 74406 | `ROM/336/15.DAT` | 26160 |
| 74408 | `ROM/339/1.DAT` | 24304 |
| 74411–74417 (7 files) | `ROM/343/95.DAT` to `ROM/343/98.DAT` | 12800 to 32496 |
| 74419–74421 (3 files) | `ROM/343/99.DAT` to `ROM/343/101.DAT` | 16912 to 18112 |
| 74434–74437 (4 files) | `ROM/351/90.DAT` to `ROM/352/16.DAT` | 21600 to 23360 |
| 74442 | `ROM/383/33.DAT` | 7120 |
| 74445 | `ROM/353/68.DAT` | 22864 |
| 74448–74449 (2 files) | `ROM/353/44.DAT` to `ROM/352/123.DAT` | 16000 to 26400 |
| 74453–74455 (3 files) | `ROM/358/37.DAT` to `ROM/361/98.DAT` | 16144 to 21968 |
| 74457–74458 (2 files) | `ROM/362/42.DAT` to `ROM/362/109.DAT` | 17184 to 23024 |
| 74461 | `ROM/364/72.DAT` | 28608 |
| 74463–74471 (9 files) | `ROM/366/57.DAT` to `ROM/379/36.DAT` | 7312 to 34416 |
| 74473 | `ROM/369/92.DAT` | 17136 |
| 74475 | `ROM/373/17.DAT` | 15792 |
| 74478–74486 (9 files) | `ROM/374/62.DAT` to `ROM/379/40.DAT` | 5856 to 23904 |
| 74488–74492 (5 files) | `ROM/381/37.DAT` to `ROM/382/80.DAT` | 2272 to 16416 |
| 74512–74521 (10 files) | `ROM/383/108.DAT` to `ROM/387/8.DAT` | 2272 to 28128 |
| 74575–74754 (180 files) | `ROM/277/92.DAT` to `ROM/37/84.DAT` | 54544 to 165520 |
| 74762–74766 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74768–74779 (12 files) | `ROM/383/113.DAT` to `ROM/37/84.DAT` | 55312 to 62800 |
| 74782–74786 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74788–74841 (54 files) | `ROM/37/84.DAT` to `ROM/38/0.DAT` | 16400 to 55312 |
| 74843–74844 (2 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 74847–74863 (17 files) | `ROM/282/56.DAT` to `ROM/304/29.DAT` | 16560 to 23040 |
| 74865–74868 (4 files) | `ROM/305/75.DAT` to `ROM/336/20.DAT` | 20832 to 22944 |
| 74871–74882 (12 files) | `ROM/38/0.DAT` to `ROM/315/67.DAT` | 16480 to 23216 |
| 74884–74886 (3 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 74888–74906 (19 files) | `ROM/38/0.DAT` to `ROM/329/96.DAT` | 16864 to 26928 |
| 74908–74910 (3 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 74912–74914 (3 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 74916–74924 (9 files) | `ROM/38/0.DAT` to `ROM/343/107.DAT` | 16864 to 33680 |
| 74926–74927 (2 files) | `ROM/346/22.DAT` to `ROM/348/57.DAT` | 19440 to 23536 |
| 74929 | `ROM/38/0.DAT` | 16864 |
| 74931–74954 (24 files) | `ROM/38/0.DAT` to `ROM/383/35.DAT` | 16864 to 19440 |
| 74957 | `ROM/38/0.DAT` | 16864 |
| 74959 | `ROM/38/0.DAT` | 16864 |
| 74961–74981 (21 files) | `ROM/38/0.DAT` to `ROM/368/103.DAT` | 16400 to 19488 |
| 74984–74990 (7 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 20048 |
| 74992 | `ROM/38/0.DAT` | 16864 |
| 74994–75005 (12 files) | `ROM/379/46.DAT` to `ROM/382/14.DAT` | 16288 to 20592 |
| 75007–75010 (4 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75013–75014 (2 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75017–75022 (6 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75024–75035 (12 files) | `ROM/383/118.DAT` to `ROM/38/0.DAT` | 16288 to 20592 |
| 75038–75042 (5 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75044–75119 (76 files) | `ROM/38/0.DAT` to `ROM/38/31.DAT` | 16864 to 49392 |
| 75121–75138 (18 files) | `ROM/305/79.DAT` to `ROM/315/68.DAT` | 24192 to 48624 |
| 75140–75142 (3 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75144–75162 (19 files) | `ROM/38/31.DAT` to `ROM/329/103.DAT` | 25088 to 39152 |
| 75164–75166 (3 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75168–75180 (13 files) | `ROM/336/23.DAT` to `ROM/343/109.DAT` | 25088 to 71088 |
| 75182–75183 (2 files) | `ROM/346/23.DAT` to `ROM/348/58.DAT` | 32432 to 37536 |
| 75185–75215 (31 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 24336 to 71088 |
| 75217–75237 (21 files) | `ROM/38/31.DAT` to `ROM/368/104.DAT` | 24336 to 30864 |
| 75240–75248 (9 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 44000 |
| 75250–75267 (18 files) | `ROM/379/49.DAT` to `ROM/38/31.DAT` | 24336 to 71088 |
| 75272–75273 (2 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75276–75278 (3 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75280–75291 (12 files) | `ROM/383/123.DAT` to `ROM/38/31.DAT` | 24336 to 28416 |
| 75294–75298 (5 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75300–75353 (54 files) | `ROM/38/31.DAT` to `ROM/304/31.DAT` | 16192 to 26304 |
| 75355–75356 (2 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75359–75375 (17 files) | `ROM/282/60.DAT` to `ROM/38/62.DAT` | 16272 to 26576 |
| 75377–75380 (4 files) | `ROM/305/83.DAT` to `ROM/336/25.DAT` | 18928 to 28512 |
| 75383–75394 (12 files) | `ROM/38/62.DAT` to `ROM/315/69.DAT` | 17744 to 27392 |
| 75396–75398 (3 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75400–75418 (19 files) | `ROM/38/62.DAT` to `ROM/329/110.DAT` | 17744 to 38576 |
| 75420–75422 (3 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75424–75426 (3 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75428–75436 (9 files) | `ROM/38/62.DAT` to `ROM/343/112.DAT` | 17744 to 38704 |
| 75438–75439 (2 files) | `ROM/346/24.DAT` to `ROM/348/59.DAT` | 22448 to 28144 |
| 75441–75469 (29 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 19280 |
| 75471 | `ROM/38/62.DAT` | 17744 |
| 75473–75493 (21 files) | `ROM/38/62.DAT` to `ROM/368/105.DAT` | 16336 to 26304 |
| 75496–75502 (7 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 19280 |
| 75504 | `ROM/38/62.DAT` | 17744 |
| 75506–75517 (12 files) | `ROM/379/52.DAT` to `ROM/382/30.DAT` | 14880 to 21152 |
| 75519–75522 (4 files) | `ROM/38/62.DAT` to `ROM/383/17.DAT` | 17744 to 19312 |
| 75524 | `ROM/38/62.DAT` | 17744 |
| 75527 | `ROM/38/62.DAT` | 17744 |
| 75529–75534 (6 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75536–75547 (12 files) | `ROM/384/0.DAT` to `ROM/38/62.DAT` | 15936 to 21152 |
| 75550–75553 (4 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75556–75737 (182 files) | `ROM/38/62.DAT` to `ROM/349/28.DAT` | 10640 to 74000 |
| 75741–75758 (18 files) | `ROM/354/97.DAT` to `ROM/357/56.DAT` | 14080 to 30240 |
| 75760–75865 (106 files) | `ROM/353/6.DAT` to `ROM/304/32.DAT` | 2016 to 66640 |
| 75867–75869 (3 files) | `ROM/282/15.DAT` to `ROM/333/25.DAT` | 11984 to 24448 |
| 75871–75874 (4 files) | `ROM/282/62.DAT` to `ROM/305/86.DAT` | 12064 to 16880 |
| 75876–75894 (19 files) | `ROM/327/25.DAT` to `ROM/307/68.DAT` | 2016 to 33680 |
| 75898–75900 (3 files) | `ROM/312/59.DAT` to `ROM/312/61.DAT` | 4160 to 22560 |
| 75902–75914 (13 files) | `ROM/310/78.DAT` to `ROM/325/12.DAT` | 15392 to 25472 |
| 75918–75931 (14 files) | `ROM/325/104.DAT` to `ROM/330/8.DAT` | 6352 to 36352 |
| 75935 | `ROM/336/34.DAT` | 20848 |
| 75937–75938 (2 files) | `ROM/336/35.DAT` to `ROM/336/36.DAT` | 22064 to 24080 |
| 75943–75944 (2 files) | `ROM/336/37.DAT` to `ROM/339/5.DAT` | 23808 to 23856 |
| 75947–75953 (7 files) | `ROM/343/126.DAT` to `ROM/344/1.DAT` | 12752 to 30288 |
| 75955–75957 (3 files) | `ROM/344/2.DAT` to `ROM/344/4.DAT` | 16464 to 17136 |
| 75970–75973 (4 files) | `ROM/351/92.DAT` to `ROM/352/17.DAT` | 22384 to 23840 |
| 75978 | `ROM/383/38.DAT` | 7152 |
| 75981 | `ROM/353/69.DAT` | 22528 |
| 75984–75985 (2 files) | `ROM/353/46.DAT` to `ROM/352/124.DAT` | 16528 to 26496 |
| 75989–75991 (3 files) | `ROM/358/43.DAT` to `ROM/361/100.DAT` | 14176 to 21184 |
| 75993–75994 (2 files) | `ROM/362/49.DAT` to `ROM/362/114.DAT` | 14736 to 17136 |
| 75997 | `ROM/364/73.DAT` | 27744 |
| 75999–76007 (9 files) | `ROM/366/102.DAT` to `ROM/379/55.DAT` | 7392 to 33888 |
| 76009 | `ROM/369/102.DAT` | 17232 |
| 76011 | `ROM/373/18.DAT` | 15904 |
| 76014–76022 (9 files) | `ROM/374/67.DAT` to `ROM/379/59.DAT` | 6000 to 24160 |
| 76024–76028 (5 files) | `ROM/381/38.DAT` to `ROM/382/85.DAT` | 2048 to 16160 |
| 76048–76057 (10 files) | `ROM/384/5.DAT` to `ROM/387/9.DAT` | 2048 to 28128 |
| 76111–76290 (180 files) | `ROM/277/118.DAT` to `ROM/42/57.DAT` | 53216 to 163200 |
| 76298–76302 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76304–76315 (12 files) | `ROM/384/10.DAT` to `ROM/42/57.DAT` | 53552 to 61712 |
| 76318–76322 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76324–76378 (55 files) | `ROM/42/57.DAT` to `ROM/42/101.DAT` | 15248 to 53552 |
| 76380 | `ROM/42/101.DAT` | 16512 |
| 76383–76399 (17 files) | `ROM/282/66.DAT` to `ROM/304/37.DAT` | 16384 to 22464 |
| 76401–76404 (4 files) | `ROM/305/95.DAT` to `ROM/336/42.DAT` | 19152 to 22464 |
| 76407–76418 (12 files) | `ROM/42/101.DAT` to `ROM/315/75.DAT` | 16512 to 21408 |
| 76420–76422 (3 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76424–76442 (19 files) | `ROM/42/101.DAT` to `ROM/330/24.DAT` | 16512 to 25568 |
| 76444–76446 (3 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76448–76451 (4 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76453–76460 (8 files) | `ROM/42/101.DAT` to `ROM/344/10.DAT` | 16512 to 30672 |
| 76462–76463 (2 files) | `ROM/346/27.DAT` to `ROM/348/62.DAT` | 18640 to 21312 |
| 76465 | `ROM/42/101.DAT` | 16512 |
| 76467–76490 (24 files) | `ROM/42/101.DAT` to `ROM/383/40.DAT` | 16512 to 18784 |
| 76493–76494 (2 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76497–76517 (21 files) | `ROM/42/101.DAT` to `ROM/368/108.DAT` | 15248 to 19392 |
| 76520–76526 (7 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 19760 |
| 76528 | `ROM/42/101.DAT` | 16512 |
| 76530–76542 (13 files) | `ROM/379/65.DAT` to `ROM/42/101.DAT` | 14944 to 19392 |
| 76544–76546 (3 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76549–76550 (2 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76553–76558 (6 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76560–76571 (12 files) | `ROM/384/15.DAT` to `ROM/42/101.DAT` | 14944 to 19056 |
| 76574–76578 (5 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76580–76655 (76 files) | `ROM/42/101.DAT` to `ROM/43/4.DAT` | 16512 to 49488 |
| 76657–76674 (18 files) | `ROM/305/99.DAT` to `ROM/315/76.DAT` | 24064 to 50752 |
| 76676–76678 (3 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76680–76698 (19 files) | `ROM/43/4.DAT` to `ROM/330/31.DAT` | 25056 to 36432 |
| 76700–76702 (3 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76704–76716 (13 files) | `ROM/336/45.DAT` to `ROM/344/12.DAT` | 25056 to 61680 |
| 76718–76719 (2 files) | `ROM/346/28.DAT` to `ROM/348/63.DAT` | 30176 to 36368 |
| 76721–76751 (31 files) | `ROM/43/4.DAT` to `ROM/357/60.DAT` | 23728 to 61680 |
| 76753–76773 (21 files) | `ROM/43/4.DAT` to `ROM/368/109.DAT` | 23728 to 30800 |
| 76776–76784 (9 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 42256 |
| 76786–76803 (18 files) | `ROM/379/68.DAT` to `ROM/43/4.DAT` | 23728 to 61680 |
| 76808–76809 (2 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76812–76814 (3 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76816–76827 (12 files) | `ROM/384/20.DAT` to `ROM/43/4.DAT` | 23728 to 28016 |
| 76830–76834 (5 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76836–76890 (55 files) | `ROM/43/4.DAT` to `ROM/43/35.DAT` | 15408 to 25056 |
| 76892 | `ROM/43/35.DAT` | 17296 |
| 76895–76911 (17 files) | `ROM/282/70.DAT` to `ROM/43/35.DAT` | 15664 to 26000 |
| 76913–76916 (4 files) | `ROM/305/103.DAT` to `ROM/336/47.DAT` | 18720 to 25648 |
| 76919–76930 (12 files) | `ROM/43/35.DAT` to `ROM/315/77.DAT` | 17296 to 28064 |
| 76932–76934 (3 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 76936–76954 (19 files) | `ROM/43/35.DAT` to `ROM/330/38.DAT` | 17296 to 35696 |
| 76956–76958 (3 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 76960–76963 (4 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 76965–76972 (8 files) | `ROM/43/35.DAT` to `ROM/344/15.DAT` | 17296 to 35856 |
| 76974–76975 (2 files) | `ROM/346/29.DAT` to `ROM/348/64.DAT` | 20400 to 23744 |
| 76977–77006 (30 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 18496 |
| 77009–77029 (21 files) | `ROM/43/35.DAT` to `ROM/368/110.DAT` | 15600 to 23952 |
| 77032–77038 (7 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 18496 |
| 77040 | `ROM/43/35.DAT` | 17296 |
| 77042–77054 (13 files) | `ROM/379/71.DAT` to `ROM/43/35.DAT` | 14944 to 20816 |
| 77056–77058 (3 files) | `ROM/43/35.DAT` to `ROM/383/18.DAT` | 17296 to 17408 |
| 77060 | `ROM/43/35.DAT` | 17296 |
| 77063 | `ROM/43/35.DAT` | 17296 |
| 77065–77070 (6 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 77072–77083 (12 files) | `ROM/384/25.DAT` to `ROM/43/35.DAT` | 15360 to 20816 |
| 77086–77089 (4 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 77092–77273 (182 files) | `ROM/43/35.DAT` to `ROM/349/30.DAT` | 10640 to 74000 |
| 77277–77294 (18 files) | `ROM/354/98.DAT` to `ROM/357/61.DAT` | 14080 to 30240 |
| 77296–77405 (110 files) | `ROM/353/7.DAT` to `ROM/333/26.DAT` | 2928 to 66640 |
| 77407–77410 (4 files) | `ROM/282/72.DAT` to `ROM/305/106.DAT` | 12000 to 16864 |
| 77412–77430 (19 files) | `ROM/327/37.DAT` to `ROM/307/69.DAT` | 2928 to 32128 |
| 77434–77450 (17 files) | `ROM/312/74.DAT` to `ROM/322/120.DAT` | 5040 to 24960 |
| 77454–77467 (14 files) | `ROM/325/105.DAT` to `ROM/330/64.DAT` | 6992 to 36704 |
| 77471 | `ROM/336/56.DAT` | 22304 |
| 77473–77474 (2 files) | `ROM/336/57.DAT` to `ROM/336/58.DAT` | 22048 to 22912 |
| 77478–77480 (3 files) | `ROM/336/59.DAT` to `ROM/339/9.DAT` | 23840 to 29152 |
| 77483–77489 (7 files) | `ROM/344/29.DAT` to `ROM/344/32.DAT` | 12784 to 35776 |
| 77491–77493 (3 files) | `ROM/344/33.DAT` to `ROM/344/35.DAT` | 16144 to 18192 |
| 77506–77509 (4 files) | `ROM/351/94.DAT` to `ROM/352/18.DAT` | 22240 to 23520 |
| 77514 | `ROM/383/43.DAT` | 8192 |
| 77517 | `ROM/353/70.DAT` | 22240 |
| 77520–77521 (2 files) | `ROM/353/48.DAT` to `ROM/352/125.DAT` | 17648 to 25984 |
| 77525–77527 (3 files) | `ROM/358/49.DAT` to `ROM/361/102.DAT` | 15488 to 21984 |
| 77529–77530 (2 files) | `ROM/362/56.DAT` to `ROM/362/119.DAT` | 13968 to 17680 |
| 77533 | `ROM/364/74.DAT` | 27168 |
| 77535–77543 (9 files) | `ROM/367/19.DAT` to `ROM/379/74.DAT` | 7376 to 35872 |
| 77545 | `ROM/369/112.DAT` | 17008 |
| 77547 | `ROM/373/19.DAT` | 15440 |
| 77550–77558 (9 files) | `ROM/374/72.DAT` to `ROM/379/78.DAT` | 6784 to 24048 |
| 77560–77564 (5 files) | `ROM/381/39.DAT` to `ROM/382/90.DAT` | 2496 to 16944 |
| 77584–77593 (10 files) | `ROM/384/30.DAT` to `ROM/387/10.DAT` | 2496 to 29824 |
| 77647–77826 (180 files) | `ROM/278/16.DAT` to `ROM/47/18.DAT` | 33984 to 130176 |
| 77834–77838 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77840–77851 (12 files) | `ROM/384/35.DAT` to `ROM/47/18.DAT` | 33984 to 42864 |
| 77854–77858 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77860–77913 (54 files) | `ROM/47/18.DAT` to `ROM/47/62.DAT` | 8832 to 33984 |
| 77916 | `ROM/47/62.DAT` | 9040 |
| 77919–77935 (17 files) | `ROM/282/76.DAT` to `ROM/304/46.DAT` | 8032 to 16480 |
| 77937–77940 (4 files) | `ROM/305/115.DAT` to `ROM/336/66.DAT` | 13024 to 16480 |
| 77943–77954 (12 files) | `ROM/47/62.DAT` to `ROM/315/83.DAT` | 9040 to 13904 |
| 77956–77958 (3 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 77960–77978 (19 files) | `ROM/47/62.DAT` to `ROM/330/80.DAT` | 9040 to 19664 |
| 77980–77982 (3 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 77984–77986 (3 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 77989–77996 (8 files) | `ROM/47/62.DAT` to `ROM/344/41.DAT` | 9040 to 24368 |
| 77998–77999 (2 files) | `ROM/346/32.DAT` to `ROM/348/67.DAT` | 13200 to 17008 |
| 78001 | `ROM/47/62.DAT` | 9040 |
| 78003–78026 (24 files) | `ROM/47/62.DAT` to `ROM/383/45.DAT` | 9040 to 12880 |
| 78029 | `ROM/47/62.DAT` | 9040 |
| 78033–78053 (21 files) | `ROM/47/62.DAT` to `ROM/368/113.DAT` | 8832 to 11712 |
| 78056–78062 (7 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 12576 |
| 78064 | `ROM/47/62.DAT` | 9040 |
| 78066–78077 (12 files) | `ROM/379/84.DAT` to `ROM/382/20.DAT` | 9040 to 12208 |
| 78080–78082 (3 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78085–78086 (2 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78089–78094 (6 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78096–78107 (12 files) | `ROM/384/40.DAT` to `ROM/47/62.DAT` | 9040 to 12208 |
| 78110–78114 (5 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78116–78191 (76 files) | `ROM/47/62.DAT` to `ROM/47/93.DAT` | 9040 to 26784 |
| 78193–78210 (18 files) | `ROM/305/119.DAT` to `ROM/315/84.DAT` | 14080 to 33248 |
| 78212–78214 (3 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78216–78234 (19 files) | `ROM/47/93.DAT` to `ROM/330/87.DAT` | 14368 to 31856 |
| 78236–78238 (3 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78240–78252 (13 files) | `ROM/336/70.DAT` to `ROM/344/43.DAT` | 14368 to 50000 |
| 78254–78255 (2 files) | `ROM/346/33.DAT` to `ROM/348/68.DAT` | 28496 to 32736 |
| 78257–78287 (31 files) | `ROM/47/93.DAT` to `ROM/357/67.DAT` | 14240 to 50000 |
| 78289–78309 (21 files) | `ROM/47/93.DAT` to `ROM/368/114.DAT` | 14240 to 23088 |
| 78312–78320 (9 files) | `ROM/373/51.DAT` to `ROM/47/93.DAT` | 14368 to 29824 |
| 78322–78339 (18 files) | `ROM/379/87.DAT` to `ROM/47/93.DAT` | 14240 to 50000 |
| 78344–78345 (2 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78348–78350 (3 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78352–78363 (12 files) | `ROM/384/45.DAT` to `ROM/47/93.DAT` | 14240 to 17696 |
| 78366–78370 (5 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78372–78425 (54 files) | `ROM/47/93.DAT` to `ROM/304/49.DAT` | 9120 to 18640 |
| 78428 | `ROM/47/124.DAT` | 11408 |
| 78431–78447 (17 files) | `ROM/282/80.DAT` to `ROM/47/124.DAT` | 9488 to 21872 |
| 78449–78452 (4 files) | `ROM/305/123.DAT` to `ROM/336/73.DAT` | 12384 to 17840 |
| 78455–78466 (12 files) | `ROM/47/124.DAT` to `ROM/315/85.DAT` | 11408 to 19200 |
| 78468–78470 (3 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78472–78490 (19 files) | `ROM/47/124.DAT` to `ROM/330/94.DAT` | 11104 to 32800 |
| 78492–78494 (3 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78496–78498 (3 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78501–78508 (8 files) | `ROM/47/124.DAT` to `ROM/344/46.DAT` | 11408 to 33600 |
| 78510–78511 (2 files) | `ROM/346/34.DAT` to `ROM/348/69.DAT` | 15872 to 19728 |
| 78513–78541 (29 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 10000 to 11408 |
| 78545–78565 (21 files) | `ROM/47/124.DAT` to `ROM/368/115.DAT` | 8576 to 18640 |
| 78568–78574 (7 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 10000 to 11408 |
| 78576 | `ROM/47/124.DAT` | 11408 |
| 78578–78589 (12 files) | `ROM/379/90.DAT` to `ROM/382/32.DAT` | 8288 to 15328 |
| 78592–78594 (3 files) | `ROM/47/124.DAT` to `ROM/383/19.DAT` | 9488 to 11408 |
| 78596 | `ROM/47/124.DAT` | 11408 |
| 78599 | `ROM/47/124.DAT` | 11408 |
| 78601–78606 (6 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78608–78619 (12 files) | `ROM/384/50.DAT` to `ROM/47/124.DAT` | 9648 to 15328 |
| 78622–78625 (4 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78628–78809 (182 files) | `ROM/47/124.DAT` to `ROM/349/32.DAT` | 10640 to 74000 |
| 78813–78830 (18 files) | `ROM/354/99.DAT` to `ROM/357/68.DAT` | 14080 to 30240 |
| 78832–78937 (106 files) | `ROM/353/8.DAT` to `ROM/304/50.DAT` | 2368 to 66640 |
| 78939–78941 (3 files) | `ROM/282/24.DAT` to `ROM/333/27.DAT` | 11984 to 24368 |
| 78943–78946 (4 files) | `ROM/282/82.DAT` to `ROM/305/126.DAT` | 12240 to 15936 |
| 78948–78966 (19 files) | `ROM/327/49.DAT` to `ROM/307/70.DAT` | 2368 to 33232 |
| 78970–78972 (3 files) | `ROM/312/89.DAT` to `ROM/312/91.DAT` | 4160 to 22016 |
| 78974–78986 (13 files) | `ROM/310/97.DAT` to `ROM/325/39.DAT` | 14176 to 25920 |
| 78990–79003 (14 files) | `ROM/325/106.DAT` to `ROM/330/120.DAT` | 6416 to 35248 |
| 79007 | `ROM/336/83.DAT` | 21440 |
| 79009–79010 (2 files) | `ROM/336/84.DAT` to `ROM/336/85.DAT` | 22064 to 22704 |
| 79015–79016 (2 files) | `ROM/336/86.DAT` to `ROM/339/13.DAT` | 22496 to 23760 |
| 79019–79025 (7 files) | `ROM/344/60.DAT` to `ROM/344/63.DAT` | 12752 to 31888 |
| 79027–79029 (3 files) | `ROM/344/64.DAT` to `ROM/344/66.DAT` | 16576 to 17120 |
| 79042–79045 (4 files) | `ROM/351/96.DAT` to `ROM/352/19.DAT` | 21376 to 22944 |
| 79050 | `ROM/383/48.DAT` | 7120 |
| 79053 | `ROM/353/71.DAT` | 22032 |
| 79056–79057 (2 files) | `ROM/353/50.DAT` to `ROM/352/126.DAT` | 16160 to 25968 |
| 79061–79063 (3 files) | `ROM/358/55.DAT` to `ROM/361/104.DAT` | 14176 to 21824 |
| 79065–79066 (2 files) | `ROM/362/63.DAT` to `ROM/362/124.DAT` | 15104 to 16752 |
| 79069 | `ROM/364/75.DAT` | 28128 |
| 79071–79079 (9 files) | `ROM/367/64.DAT` to `ROM/379/93.DAT` | 7312 to 32736 |
| 79081 | `ROM/369/122.DAT` | 16272 |
| 79083 | `ROM/373/20.DAT` | 16064 |
| 79086–79094 (9 files) | `ROM/374/77.DAT` to `ROM/379/97.DAT` | 5904 to 22624 |
| 79096–79100 (5 files) | `ROM/381/40.DAT` to `ROM/382/95.DAT` | 2320 to 15264 |
| 79120–79129 (10 files) | `ROM/384/55.DAT` to `ROM/387/11.DAT` | 2320 to 28832 |
| 79183–79362 (180 files) | `ROM/278/42.DAT` to `ROM/52/14.DAT` | 53584 to 166976 |
| 79370–79374 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79376–79387 (12 files) | `ROM/384/60.DAT` to `ROM/52/14.DAT` | 53616 to 60256 |
| 79390–79394 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79396–79450 (55 files) | `ROM/52/14.DAT` to `ROM/52/58.DAT` | 15920 to 53616 |
| 79452 | `ROM/52/58.DAT` | 16480 |
| 79455–79471 (17 files) | `ROM/282/86.DAT` to `ROM/304/55.DAT` | 16416 to 23680 |
| 79473–79476 (4 files) | `ROM/306/7.DAT` to `ROM/336/91.DAT` | 19792 to 23680 |
| 79479–79490 (12 files) | `ROM/52/58.DAT` to `ROM/315/91.DAT` | 16480 to 22176 |
| 79492–79494 (3 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79496–79514 (19 files) | `ROM/52/58.DAT` to `ROM/331/8.DAT` | 16480 to 26224 |
| 79516–79518 (3 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79520–79523 (4 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79525–79532 (8 files) | `ROM/52/58.DAT` to `ROM/344/72.DAT` | 16480 to 31120 |
| 79534–79535 (2 files) | `ROM/346/37.DAT` to `ROM/348/72.DAT` | 19056 to 24176 |
| 79537 | `ROM/52/58.DAT` | 16480 |
| 79539–79562 (24 files) | `ROM/52/58.DAT` to `ROM/383/50.DAT` | 16480 to 19200 |
| 79565–79566 (2 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79569–79589 (21 files) | `ROM/52/58.DAT` to `ROM/368/118.DAT` | 15920 to 18624 |
| 79592–79598 (7 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 19296 |
| 79600 | `ROM/52/58.DAT` | 16480 |
| 79602–79614 (13 files) | `ROM/379/103.DAT` to `ROM/52/58.DAT` | 15792 to 19920 |
| 79616–79618 (3 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79621–79622 (2 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79625–79630 (6 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79632–79643 (12 files) | `ROM/384/65.DAT` to `ROM/52/58.DAT` | 15872 to 19920 |
| 79646–79650 (5 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79652–79727 (76 files) | `ROM/52/58.DAT` to `ROM/52/89.DAT` | 16480 to 49248 |
| 79729–79746 (18 files) | `ROM/306/11.DAT` to `ROM/315/92.DAT` | 23760 to 51584 |
| 79748–79750 (3 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79752–79770 (19 files) | `ROM/52/89.DAT` to `ROM/331/15.DAT` | 24528 to 39648 |
| 79772–79774 (3 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79776–79788 (13 files) | `ROM/336/94.DAT` to `ROM/344/74.DAT` | 24528 to 60992 |
| 79790–79791 (2 files) | `ROM/346/38.DAT` to `ROM/348/73.DAT` | 31120 to 35824 |
| 79793–79823 (31 files) | `ROM/52/89.DAT` to `ROM/357/72.DAT` | 23760 to 60992 |
| 79825–79845 (21 files) | `ROM/52/89.DAT` to `ROM/368/119.DAT` | 23760 to 30384 |
| 79848–79856 (9 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 42976 |
| 79858–79875 (18 files) | `ROM/379/106.DAT` to `ROM/52/89.DAT` | 23760 to 60992 |
| 79880–79881 (2 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79884–79886 (3 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79888–79899 (12 files) | `ROM/384/70.DAT` to `ROM/52/89.DAT` | 23760 to 27568 |
| 79902–79906 (5 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79908–79962 (55 files) | `ROM/52/89.DAT` to `ROM/52/120.DAT` | 15008 to 24784 |
| 79964 | `ROM/52/120.DAT` | 17536 |
| 79967–79983 (17 files) | `ROM/282/90.DAT` to `ROM/52/120.DAT` | 15088 to 26800 |
| 79985–79988 (4 files) | `ROM/306/15.DAT` to `ROM/336/96.DAT` | 18272 to 25424 |
| 79991–80002 (12 files) | `ROM/52/120.DAT` to `ROM/315/93.DAT` | 17056 to 25648 |
| 80004–80006 (3 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80008–80026 (19 files) | `ROM/52/120.DAT` to `ROM/331/22.DAT` | 17536 to 36576 |
| 80028–80030 (3 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80032–80035 (4 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80037–80044 (8 files) | `ROM/52/120.DAT` to `ROM/344/77.DAT` | 17536 to 37008 |
| 80046–80047 (2 files) | `ROM/346/39.DAT` to `ROM/348/74.DAT` | 20304 to 24288 |
| 80049–80078 (30 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17072 to 17536 |
| 80081–80101 (21 files) | `ROM/52/120.DAT` to `ROM/368/120.DAT` | 15184 to 24784 |
| 80104–80110 (7 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17072 to 17536 |
| 80112 | `ROM/52/120.DAT` | 17536 |
| 80114–80126 (13 files) | `ROM/379/109.DAT` to `ROM/52/120.DAT` | 14720 to 20848 |
| 80128–80130 (3 files) | `ROM/52/120.DAT` to `ROM/383/20.DAT` | 16240 to 17536 |
| 80132 | `ROM/52/120.DAT` | 17536 |
| 80135 | `ROM/52/120.DAT` | 17536 |
| 80137–80142 (6 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80144–80155 (12 files) | `ROM/384/75.DAT` to `ROM/52/120.DAT` | 15488 to 20848 |
| 80158–80161 (4 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80164–80345 (182 files) | `ROM/52/120.DAT` to `ROM/349/34.DAT` | 10640 to 74000 |
| 80349–80366 (18 files) | `ROM/354/100.DAT` to `ROM/357/73.DAT` | 14080 to 30240 |
| 80368–80474 (107 files) | `ROM/353/9.DAT` to `ROM/282/27.DAT` | 1728 to 66640 |
| 80476–80477 (2 files) | `ROM/308/89.DAT` to `ROM/333/28.DAT` | 19600 to 23472 |
| 80479–80482 (4 files) | `ROM/282/92.DAT` to `ROM/306/18.DAT` | 11728 to 14560 |
| 80484–80502 (19 files) | `ROM/327/61.DAT` to `ROM/307/71.DAT` | 1728 to 30224 |
| 80506–80509 (4 files) | `ROM/312/104.DAT` to `ROM/310/104.DAT` | 4048 to 22688 |
| 80511–80522 (12 files) | `ROM/314/25.DAT` to `ROM/325/53.DAT` | 16368 to 25968 |
| 80526–80539 (14 files) | `ROM/325/107.DAT` to `ROM/331/48.DAT` | 6352 to 36480 |
| 80543 | `ROM/336/105.DAT` | 19920 |
| 80545–80546 (2 files) | `ROM/336/106.DAT` to `ROM/336/107.DAT` | 23504 to 23888 |
| 80550 | `ROM/336/108.DAT` | 26480 |
| 80552 | `ROM/339/17.DAT` | 23968 |
| 80555–80561 (7 files) | `ROM/344/91.DAT` to `ROM/344/94.DAT` | 12784 to 32128 |
| 80563–80565 (3 files) | `ROM/344/95.DAT` to `ROM/344/97.DAT` | 16288 to 16416 |
| 80578–80581 (4 files) | `ROM/351/98.DAT` to `ROM/352/20.DAT` | 21120 to 23168 |
| 80586 | `ROM/383/53.DAT` | 6928 |
| 80589 | `ROM/353/72.DAT` | 22976 |
| 80592–80593 (2 files) | `ROM/353/52.DAT` to `ROM/352/127.DAT` | 16592 to 25968 |
| 80597–80599 (3 files) | `ROM/358/61.DAT` to `ROM/361/106.DAT` | 15664 to 21520 |
| 80601–80602 (2 files) | `ROM/362/70.DAT` to `ROM/363/1.DAT` | 15872 to 16336 |
| 80605 | `ROM/364/76.DAT` | 28112 |
| 80607–80615 (9 files) | `ROM/367/109.DAT` to `ROM/379/112.DAT` | 7200 to 31360 |
| 80617 | `ROM/370/4.DAT` | 14672 |
| 80619 | `ROM/373/21.DAT` | 15504 |
| 80622–80630 (9 files) | `ROM/374/82.DAT` to `ROM/379/116.DAT` | 5648 to 21824 |
| 80632–80636 (5 files) | `ROM/381/41.DAT` to `ROM/382/100.DAT` | 1808 to 15072 |
| 80656–80665 (10 files) | `ROM/384/80.DAT` to `ROM/387/12.DAT` | 1808 to 28128 |
| 80719–80898 (180 files) | `ROM/278/68.DAT` to `ROM/56/112.DAT` | 55616 to 174032 |
| 80906–80910 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80912–80923 (12 files) | `ROM/384/85.DAT` to `ROM/56/112.DAT` | 57264 to 63728 |
| 80926–80930 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80932–80985 (54 files) | `ROM/56/112.DAT` to `ROM/57/28.DAT` | 15264 to 57264 |
| 80987–80988 (2 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 80991–81007 (17 files) | `ROM/282/96.DAT` to `ROM/304/63.DAT` | 15264 to 22144 |
| 81009–81012 (4 files) | `ROM/306/27.DAT` to `ROM/336/113.DAT` | 19552 to 22144 |
| 81015–81026 (12 files) | `ROM/57/28.DAT` to `ROM/315/99.DAT` | 16128 to 21488 |
| 81028–81030 (3 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81032–81050 (19 files) | `ROM/57/28.DAT` to `ROM/331/64.DAT` | 16128 to 26752 |
| 81052–81054 (3 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81056–81058 (3 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81060–81068 (9 files) | `ROM/57/28.DAT` to `ROM/344/103.DAT` | 16128 to 32256 |
| 81070–81071 (2 files) | `ROM/346/42.DAT` to `ROM/348/77.DAT` | 18560 to 22320 |
| 81073 | `ROM/57/28.DAT` | 16128 |
| 81075–81098 (24 files) | `ROM/57/28.DAT` to `ROM/383/55.DAT` | 16128 to 17632 |
| 81101 | `ROM/57/28.DAT` | 16128 |
| 81103 | `ROM/57/28.DAT` | 16128 |
| 81105–81125 (21 files) | `ROM/57/28.DAT` to `ROM/368/123.DAT` | 15872 to 17680 |
| 81128–81134 (7 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 19168 |
| 81136 | `ROM/57/28.DAT` | 16128 |
| 81138–81149 (12 files) | `ROM/379/122.DAT` to `ROM/382/26.DAT` | 16080 to 19312 |
| 81151–81154 (4 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81157–81158 (2 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81161–81166 (6 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81168–81179 (12 files) | `ROM/384/90.DAT` to `ROM/57/28.DAT` | 16080 to 19312 |
| 81182–81186 (5 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81188–81263 (76 files) | `ROM/57/28.DAT` to `ROM/57/59.DAT` | 16128 to 51840 |
| 81265–81282 (18 files) | `ROM/306/31.DAT` to `ROM/315/100.DAT` | 26064 to 52400 |
| 81284–81286 (3 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81288–81306 (19 files) | `ROM/57/59.DAT` to `ROM/331/71.DAT` | 26336 to 40208 |
| 81308–81310 (3 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81312–81324 (13 files) | `ROM/336/116.DAT` to `ROM/344/105.DAT` | 26336 to 74688 |
| 81326–81327 (2 files) | `ROM/346/43.DAT` to `ROM/348/78.DAT` | 36192 to 39472 |
| 81329–81359 (31 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 74688 |
| 81361–81381 (21 files) | `ROM/57/59.DAT` to `ROM/368/124.DAT` | 26128 to 34528 |
| 81384–81392 (9 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 47952 |
| 81394–81411 (18 files) | `ROM/379/125.DAT` to `ROM/57/59.DAT` | 26336 to 74688 |
| 81416–81417 (2 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81420–81422 (3 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81424–81435 (12 files) | `ROM/384/95.DAT` to `ROM/57/59.DAT` | 26336 to 31056 |
| 81438–81442 (5 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81444–81497 (54 files) | `ROM/57/59.DAT` to `ROM/304/65.DAT` | 16096 to 26368 |
| 81499–81500 (2 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81503–81519 (17 files) | `ROM/282/100.DAT` to `ROM/57/90.DAT` | 15904 to 26304 |
| 81521–81524 (4 files) | `ROM/306/35.DAT` to `ROM/336/118.DAT` | 18096 to 27008 |
| 81527–81538 (12 files) | `ROM/57/90.DAT` to `ROM/315/101.DAT` | 17888 to 26512 |
| 81540–81542 (3 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81544–81562 (19 files) | `ROM/57/90.DAT` to `ROM/331/78.DAT` | 17888 to 37152 |
| 81564–81566 (3 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81568–81570 (3 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81572–81580 (9 files) | `ROM/57/90.DAT` to `ROM/344/108.DAT` | 17888 to 36496 |
| 81582–81583 (2 files) | `ROM/346/44.DAT` to `ROM/348/79.DAT` | 22128 to 27616 |
| 81585–81613 (29 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 18688 |
| 81615 | `ROM/57/90.DAT` | 17888 |
| 81617–81637 (21 files) | `ROM/57/90.DAT` to `ROM/368/125.DAT` | 16432 to 26368 |
| 81640–81646 (7 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 18688 |
| 81648 | `ROM/57/90.DAT` | 17888 |
| 81650–81661 (12 files) | `ROM/380/0.DAT` to `ROM/382/34.DAT` | 16448 to 21040 |
| 81663–81666 (4 files) | `ROM/57/90.DAT` to `ROM/383/21.DAT` | 17888 to 20288 |
| 81668 | `ROM/57/90.DAT` | 17888 |
| 81671 | `ROM/57/90.DAT` | 17888 |
| 81673–81678 (6 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81680–81691 (12 files) | `ROM/384/100.DAT` to `ROM/57/90.DAT` | 16752 to 21040 |
| 81694–81697 (4 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81700–81881 (182 files) | `ROM/57/90.DAT` to `ROM/349/36.DAT` | 10640 to 74000 |
| 81885–81902 (18 files) | `ROM/354/101.DAT` to `ROM/357/78.DAT` | 14080 to 30240 |
| 81904–82003 (100 files) | `ROM/353/10.DAT` to `ROM/314/31.DAT` | 10000 to 66640 |
| 82005–82036 (32 files) | `ROM/306/38.DAT` to `ROM/376/74.DAT` | 16400 to 44240 |
| 82039–82040 (2 files) | `ROM/385/86.DAT` to `ROM/385/87.DAT` | 22112 to 70304 |
| 82066–82070 (5 files) | `ROM/317/17.DAT` to `ROM/319/109.DAT` | 11344 to 22576 |
| 82072 | `ROM/319/110.DAT` | 22912 |
| 82076 | `ROM/319/111.DAT` | 12848 |
| 82078 | `ROM/319/112.DAT` | 23632 |
| 82082–82084 (3 files) | `ROM/325/67.DAT` to `ROM/325/69.DAT` | 17136 to 25312 |
| 82086–82088 (3 files) | `ROM/325/70.DAT` to `ROM/327/73.DAT` | 20032 to 22624 |
| 82090–82092 (3 files) | `ROM/327/74.DAT` to `ROM/331/99.DAT` | 14304 to 20816 |
| 82094 | `ROM/331/100.DAT` | 20448 |
| 82098 | `ROM/331/101.DAT` | 12144 |
| 82100 | `ROM/331/102.DAT` | 15136 |
| 82102 | `ROM/331/103.DAT` | 20832 |
| 82105 | `ROM/331/104.DAT` | 18240 |
| 82107–82112 (6 files) | `ROM/331/105.DAT` to `ROM/337/1.DAT` | 15296 to 24800 |
| 82114–82117 (4 files) | `ROM/337/2.DAT` to `ROM/344/123.DAT` | 13536 to 42256 |
| 82119–82120 (2 files) | `ROM/344/124.DAT` to `ROM/344/125.DAT` | 19872 to 26208 |
| 82122 | `ROM/344/126.DAT` | 23520 |
| 82126 | `ROM/344/127.DAT` | 23728 |
| 82128 | `ROM/345/0.DAT` | 27760 |
| 82130 | `ROM/341/93.DAT` | 18480 |
| 82134 | `ROM/380/35.DAT` | 41616 |
| 82141–82144 (4 files) | `ROM/354/102.DAT` to `ROM/362/77.DAT` | 19072 to 26624 |
| 82146 | `ROM/354/1.DAT` | 23792 |
| 82148–82149 (2 files) | `ROM/368/27.DAT` to `ROM/355/19.DAT` | 22752 to 25968 |
| 82152 | `ROM/354/124.DAT` | 20656 |
| 82155 | `ROM/368/28.DAT` | 15632 |
| 82157 | `ROM/352/77.DAT` | 18048 |
| 82160 | `ROM/353/11.DAT` | 11936 |
| 82162–82164 (3 files) | `ROM/363/6.DAT` to `ROM/365/15.DAT` | 10000 to 12832 |
| 82166 | `ROM/355/112.DAT` | 35424 |
| 82170 | `ROM/356/111.DAT` | 20768 |
| 82173 | `ROM/356/112.DAT` | 15568 |
| 82175 | `ROM/356/113.DAT` | 18240 |
| 82177–82178 (2 files) | `ROM/356/114.DAT` to `ROM/356/115.DAT` | 18736 to 19840 |
| 82181–82186 (6 files) | `ROM/380/19.DAT` to `ROM/358/69.DAT` | 10752 to 25440 |
| 82189–82190 (2 files) | `ROM/357/117.DAT` to `ROM/358/111.DAT` | 10784 to 30736 |
| 82193–82196 (4 files) | `ROM/358/11.DAT` to `ROM/359/105.DAT` | 13040 to 30608 |
| 82198 | `ROM/359/106.DAT` | 13904 |
| 82202 | `ROM/359/107.DAT` | 10272 |
| 82204 | `ROM/359/108.DAT` | 11184 |
| 82206–82207 (2 files) | `ROM/360/111.DAT` to `ROM/360/112.DAT` | 24400 to 39680 |
| 82209 | `ROM/360/113.DAT` | 30576 |
| 82213 | `ROM/360/114.DAT` | 26224 |
| 82215 | `ROM/360/115.DAT` | 21968 |
| 82217 | `ROM/361/34.DAT` | 29888 |
| 82219 | `ROM/361/108.DAT` | 20192 |
| 82221 | `ROM/362/78.DAT` | 19424 |
| 82224–82225 (2 files) | `ROM/372/44.DAT` to `ROM/363/43.DAT` | 13680 to 23296 |
| 82232–82233 (2 files) | `ROM/369/16.DAT` to `ROM/368/29.DAT` | 17792 to 30320 |
| 82235–82236 (2 files) | `ROM/368/30.DAT` to `ROM/368/31.DAT` | 11344 to 12768 |
| 82238 | `ROM/368/32.DAT` | 20736 |
| 82241 | `ROM/368/33.DAT` | 18576 |
| 82243 | `ROM/368/34.DAT` | 21440 |
| 82245–82246 (2 files) | `ROM/364/58.DAT` to `ROM/370/81.DAT` | 53856 to 66640 |
| 82250–82252 (3 files) | `ROM/370/14.DAT` to `ROM/370/16.DAT` | 10752 to 14496 |
| 82255–82259 (5 files) | `ROM/291/47.DAT` to `ROM/314/35.DAT` | 16688 to 28592 |
| 82261–82292 (32 files) | `ROM/306/39.DAT` to `ROM/376/76.DAT` | 16400 to 44240 |
| 82295–82296 (2 files) | `ROM/385/88.DAT` to `ROM/385/89.DAT` | 22112 to 70304 |
| 82322–82326 (5 files) | `ROM/317/18.DAT` to `ROM/319/115.DAT` | 11344 to 22576 |
| 82328 | `ROM/319/116.DAT` | 22912 |
| 82332 | `ROM/319/117.DAT` | 12848 |
| 82334 | `ROM/319/118.DAT` | 23632 |
| 82338–82340 (3 files) | `ROM/325/71.DAT` to `ROM/325/73.DAT` | 17136 to 25312 |
| 82342–82344 (3 files) | `ROM/325/74.DAT` to `ROM/327/75.DAT` | 20032 to 22624 |
| 82346–82348 (3 files) | `ROM/327/76.DAT` to `ROM/331/109.DAT` | 14304 to 20816 |
| 82350 | `ROM/331/110.DAT` | 20448 |
| 82354 | `ROM/331/111.DAT` | 12144 |
| 82356 | `ROM/331/112.DAT` | 15136 |
| 82358 | `ROM/331/113.DAT` | 20832 |
| 82361 | `ROM/331/114.DAT` | 18240 |
| 82363–82368 (6 files) | `ROM/331/115.DAT` to `ROM/337/6.DAT` | 15296 to 24800 |
| 82370–82373 (4 files) | `ROM/337/7.DAT` to `ROM/345/2.DAT` | 13536 to 42256 |
| 82375–82376 (2 files) | `ROM/345/3.DAT` to `ROM/345/4.DAT` | 19872 to 26208 |
| 82378 | `ROM/345/5.DAT` | 23520 |
| 82382 | `ROM/345/6.DAT` | 23728 |
| 82384 | `ROM/345/7.DAT` | 27760 |
| 82386 | `ROM/341/94.DAT` | 18480 |
| 82390 | `ROM/380/36.DAT` | 54624 |
| 82397–82400 (4 files) | `ROM/354/103.DAT` to `ROM/362/79.DAT` | 19072 to 26624 |
| 82402 | `ROM/354/2.DAT` | 23792 |
| 82404–82405 (2 files) | `ROM/368/36.DAT` to `ROM/355/20.DAT` | 22752 to 25968 |
| 82408 | `ROM/354/125.DAT` | 20656 |
| 82411 | `ROM/368/37.DAT` | 15632 |
| 82413 | `ROM/352/78.DAT` | 17312 |
| 82416 | `ROM/353/12.DAT` | 11936 |
| 82418–82420 (3 files) | `ROM/363/8.DAT` to `ROM/365/16.DAT` | 10000 to 12832 |
| 82422 | `ROM/355/113.DAT` | 35424 |
| 82426 | `ROM/356/116.DAT` | 20768 |
| 82429 | `ROM/356/117.DAT` | 15568 |
| 82431 | `ROM/356/118.DAT` | 18240 |
| 82433–82434 (2 files) | `ROM/356/119.DAT` to `ROM/356/120.DAT` | 18736 to 19840 |
| 82437–82442 (6 files) | `ROM/380/20.DAT` to `ROM/358/72.DAT` | 10752 to 25440 |
| 82445–82446 (2 files) | `ROM/357/118.DAT` to `ROM/358/113.DAT` | 10784 to 30736 |
| 82449–82452 (4 files) | `ROM/358/12.DAT` to `ROM/359/110.DAT` | 13040 to 30608 |
| 82454 | `ROM/359/111.DAT` | 13904 |
| 82458 | `ROM/359/112.DAT` | 10272 |
| 82460 | `ROM/359/113.DAT` | 11184 |
| 82462–82463 (2 files) | `ROM/360/116.DAT` to `ROM/360/117.DAT` | 24400 to 39680 |
| 82465 | `ROM/360/118.DAT` | 30576 |
| 82469 | `ROM/360/119.DAT` | 26224 |
| 82471 | `ROM/360/120.DAT` | 21968 |
| 82473 | `ROM/361/37.DAT` | 29888 |
| 82475 | `ROM/361/109.DAT` | 20192 |
| 82477 | `ROM/362/80.DAT` | 19424 |
| 82480–82481 (2 files) | `ROM/372/45.DAT` to `ROM/363/44.DAT` | 13680 to 23296 |
| 82488–82489 (2 files) | `ROM/369/17.DAT` to `ROM/368/38.DAT` | 17792 to 30320 |
| 82491–82492 (2 files) | `ROM/368/39.DAT` to `ROM/368/40.DAT` | 11344 to 12768 |
| 82494 | `ROM/368/41.DAT` | 20736 |
| 82497 | `ROM/368/42.DAT` | 18576 |
| 82499 | `ROM/368/43.DAT` | 21440 |
| 82501–82502 (2 files) | `ROM/364/59.DAT` to `ROM/370/82.DAT` | 53856 to 66640 |
| 82506–82508 (3 files) | `ROM/370/17.DAT` to `ROM/370/19.DAT` | 10752 to 14496 |
| 82511–82515 (5 files) | `ROM/291/48.DAT` to `ROM/314/39.DAT` | 16688 to 28592 |
| 82517–82548 (32 files) | `ROM/306/40.DAT` to `ROM/376/78.DAT` | 16400 to 44240 |
| 82551–82552 (2 files) | `ROM/385/90.DAT` to `ROM/385/91.DAT` | 22112 to 70304 |
| 82578–82582 (5 files) | `ROM/317/19.DAT` to `ROM/319/121.DAT` | 11344 to 22576 |
| 82584 | `ROM/319/122.DAT` | 22912 |
| 82588 | `ROM/319/123.DAT` | 12848 |
| 82590 | `ROM/319/124.DAT` | 23632 |
| 82594–82596 (3 files) | `ROM/325/75.DAT` to `ROM/325/77.DAT` | 17136 to 25312 |
| 82598–82600 (3 files) | `ROM/325/78.DAT` to `ROM/327/77.DAT` | 20032 to 22624 |
| 82602–82604 (3 files) | `ROM/327/78.DAT` to `ROM/331/119.DAT` | 14304 to 20816 |
| 82606 | `ROM/331/120.DAT` | 20448 |
| 82610 | `ROM/331/121.DAT` | 12144 |
| 82612 | `ROM/331/122.DAT` | 15136 |
| 82614 | `ROM/331/123.DAT` | 20832 |
| 82617 | `ROM/331/124.DAT` | 18240 |
| 82619–82624 (6 files) | `ROM/331/125.DAT` to `ROM/337/11.DAT` | 15296 to 24800 |
| 82626–82629 (4 files) | `ROM/337/12.DAT` to `ROM/345/9.DAT` | 13536 to 42256 |
| 82631–82632 (2 files) | `ROM/345/10.DAT` to `ROM/345/11.DAT` | 19872 to 26208 |
| 82634 | `ROM/345/12.DAT` | 23520 |
| 82638 | `ROM/345/13.DAT` | 23728 |
| 82640 | `ROM/345/14.DAT` | 27760 |
| 82642 | `ROM/341/95.DAT` | 18480 |
| 82646 | `ROM/380/37.DAT` | 54624 |
| 82653–82656 (4 files) | `ROM/354/104.DAT` to `ROM/362/81.DAT` | 19072 to 26624 |
| 82658 | `ROM/354/3.DAT` | 23792 |
| 82660–82661 (2 files) | `ROM/368/45.DAT` to `ROM/355/21.DAT` | 22752 to 25968 |
| 82664 | `ROM/354/126.DAT` | 20656 |
| 82667 | `ROM/368/46.DAT` | 15632 |
| 82669 | `ROM/352/79.DAT` | 17312 |
| 82672 | `ROM/353/13.DAT` | 11936 |
| 82674–82676 (3 files) | `ROM/363/10.DAT` to `ROM/365/17.DAT` | 10000 to 12832 |
| 82678 | `ROM/355/114.DAT` | 35424 |
| 82682 | `ROM/356/121.DAT` | 20768 |
| 82685 | `ROM/356/122.DAT` | 15568 |
| 82687 | `ROM/356/123.DAT` | 18240 |
| 82689–82690 (2 files) | `ROM/356/124.DAT` to `ROM/356/125.DAT` | 18736 to 19840 |
| 82693–82698 (6 files) | `ROM/380/21.DAT` to `ROM/358/75.DAT` | 10752 to 25440 |
| 82701–82702 (2 files) | `ROM/357/119.DAT` to `ROM/358/115.DAT` | 10784 to 30736 |
| 82705–82708 (4 files) | `ROM/358/13.DAT` to `ROM/359/115.DAT` | 13040 to 30608 |
| 82710 | `ROM/359/116.DAT` | 13904 |
| 82714 | `ROM/359/117.DAT` | 10272 |
| 82716 | `ROM/359/118.DAT` | 11184 |
| 82718–82719 (2 files) | `ROM/360/121.DAT` to `ROM/360/122.DAT` | 24400 to 39680 |
| 82721 | `ROM/360/123.DAT` | 30576 |
| 82725 | `ROM/360/124.DAT` | 26224 |
| 82727 | `ROM/360/125.DAT` | 21968 |
| 82729 | `ROM/361/40.DAT` | 29888 |
| 82731 | `ROM/361/110.DAT` | 20192 |
| 82733 | `ROM/362/82.DAT` | 18720 |
| 82736–82737 (2 files) | `ROM/372/46.DAT` to `ROM/363/45.DAT` | 13680 to 23296 |
| 82744–82745 (2 files) | `ROM/369/18.DAT` to `ROM/368/47.DAT` | 17792 to 30320 |
| 82747–82748 (2 files) | `ROM/368/48.DAT` to `ROM/368/49.DAT` | 11344 to 12768 |
| 82750 | `ROM/368/50.DAT` | 20736 |
| 82753 | `ROM/368/51.DAT` | 18576 |
| 82755 | `ROM/368/52.DAT` | 21440 |
| 82757–82758 (2 files) | `ROM/364/60.DAT` to `ROM/370/83.DAT` | 53856 to 66640 |
| 82762–82764 (3 files) | `ROM/370/20.DAT` to `ROM/370/22.DAT` | 10752 to 14496 |
| 82767–82771 (5 files) | `ROM/291/49.DAT` to `ROM/314/43.DAT` | 16688 to 28592 |
| 82773–82804 (32 files) | `ROM/306/41.DAT` to `ROM/376/80.DAT` | 16400 to 44240 |
| 82807–82808 (2 files) | `ROM/385/92.DAT` to `ROM/385/93.DAT` | 22112 to 70304 |
| 82834–82838 (5 files) | `ROM/317/20.DAT` to `ROM/319/127.DAT` | 11344 to 22576 |
| 82840 | `ROM/320/0.DAT` | 22912 |
| 82844 | `ROM/320/1.DAT` | 12848 |
| 82846 | `ROM/320/2.DAT` | 23632 |
| 82850–82852 (3 files) | `ROM/325/79.DAT` to `ROM/325/81.DAT` | 17136 to 25312 |
| 82854–82856 (3 files) | `ROM/325/82.DAT` to `ROM/327/79.DAT` | 20032 to 22624 |
| 82858–82860 (3 files) | `ROM/327/80.DAT` to `ROM/332/1.DAT` | 14304 to 20816 |
| 82862 | `ROM/332/2.DAT` | 20448 |
| 82866 | `ROM/332/3.DAT` | 12144 |
| 82868 | `ROM/332/4.DAT` | 15136 |
| 82870 | `ROM/332/5.DAT` | 20832 |
| 82873 | `ROM/332/6.DAT` | 18240 |
| 82875–82880 (6 files) | `ROM/332/7.DAT` to `ROM/337/16.DAT` | 15296 to 24800 |
| 82882–82885 (4 files) | `ROM/337/17.DAT` to `ROM/345/16.DAT` | 13536 to 42256 |
| 82887–82888 (2 files) | `ROM/345/17.DAT` to `ROM/345/18.DAT` | 19872 to 26208 |
| 82890 | `ROM/345/19.DAT` | 23520 |
| 82894 | `ROM/345/20.DAT` | 23728 |
| 82896 | `ROM/345/21.DAT` | 27760 |
| 82898 | `ROM/341/96.DAT` | 18480 |
| 82902 | `ROM/380/38.DAT` | 54624 |
| 82909–82912 (4 files) | `ROM/354/105.DAT` to `ROM/362/83.DAT` | 19072 to 26624 |
| 82914 | `ROM/354/4.DAT` | 23792 |
| 82916–82917 (2 files) | `ROM/368/54.DAT` to `ROM/355/22.DAT` | 22752 to 25968 |
| 82920 | `ROM/354/127.DAT` | 20656 |
| 82923 | `ROM/368/55.DAT` | 15632 |
| 82925 | `ROM/352/80.DAT` | 17312 |
| 82928 | `ROM/353/14.DAT` | 11936 |
| 82930–82932 (3 files) | `ROM/363/12.DAT` to `ROM/365/18.DAT` | 10000 to 12832 |
| 82934 | `ROM/355/115.DAT` | 35424 |
| 82938 | `ROM/356/126.DAT` | 20768 |
| 82941 | `ROM/356/127.DAT` | 15568 |
| 82943 | `ROM/357/0.DAT` | 18240 |
| 82945–82946 (2 files) | `ROM/357/1.DAT` to `ROM/357/2.DAT` | 18736 to 19840 |
| 82949–82954 (6 files) | `ROM/380/22.DAT` to `ROM/358/78.DAT` | 10752 to 25440 |
| 82957–82958 (2 files) | `ROM/357/120.DAT` to `ROM/358/117.DAT` | 10784 to 30736 |
| 82961–82964 (4 files) | `ROM/358/14.DAT` to `ROM/359/120.DAT` | 13040 to 30608 |
| 82966 | `ROM/359/121.DAT` | 13904 |
| 82970 | `ROM/359/122.DAT` | 10272 |
| 82972 | `ROM/359/123.DAT` | 11184 |
| 82974–82975 (2 files) | `ROM/360/126.DAT` to `ROM/360/127.DAT` | 24400 to 39680 |
| 82977 | `ROM/361/0.DAT` | 30576 |
| 82981 | `ROM/361/1.DAT` | 26224 |
| 82983 | `ROM/361/2.DAT` | 21968 |
| 82985 | `ROM/361/43.DAT` | 29888 |
| 82987 | `ROM/361/111.DAT` | 20192 |
| 82989 | `ROM/362/84.DAT` | 18720 |
| 82992–82993 (2 files) | `ROM/372/47.DAT` to `ROM/363/46.DAT` | 13680 to 23296 |
| 83000–83001 (2 files) | `ROM/369/19.DAT` to `ROM/368/56.DAT` | 17792 to 30320 |
| 83003–83004 (2 files) | `ROM/368/57.DAT` to `ROM/368/58.DAT` | 11344 to 12768 |
| 83006 | `ROM/368/59.DAT` | 20736 |
| 83009 | `ROM/368/60.DAT` | 18576 |
| 83011 | `ROM/368/61.DAT` | 21440 |
| 83013–83014 (2 files) | `ROM/364/61.DAT` to `ROM/370/84.DAT` | 53856 to 66640 |
| 83018–83020 (3 files) | `ROM/370/23.DAT` to `ROM/370/25.DAT` | 10752 to 14496 |
| 83023–83027 (5 files) | `ROM/291/50.DAT` to `ROM/314/47.DAT` | 16688 to 28592 |
| 83029–83060 (32 files) | `ROM/306/42.DAT` to `ROM/376/82.DAT` | 16400 to 44240 |
| 83063–83064 (2 files) | `ROM/385/94.DAT` to `ROM/385/95.DAT` | 22112 to 70304 |
| 83090–83094 (5 files) | `ROM/317/21.DAT` to `ROM/320/5.DAT` | 11344 to 22576 |
| 83096 | `ROM/320/6.DAT` | 22912 |
| 83100 | `ROM/320/7.DAT` | 12848 |
| 83102 | `ROM/320/8.DAT` | 23632 |
| 83106–83108 (3 files) | `ROM/325/83.DAT` to `ROM/325/85.DAT` | 17136 to 25312 |
| 83110–83112 (3 files) | `ROM/325/86.DAT` to `ROM/327/81.DAT` | 20032 to 22624 |
| 83114–83116 (3 files) | `ROM/327/82.DAT` to `ROM/332/11.DAT` | 14304 to 20816 |
| 83118 | `ROM/332/12.DAT` | 20448 |
| 83122 | `ROM/332/13.DAT` | 12144 |
| 83124 | `ROM/332/14.DAT` | 15136 |
| 83126 | `ROM/332/15.DAT` | 20832 |
| 83129 | `ROM/332/16.DAT` | 18240 |
| 83131–83136 (6 files) | `ROM/332/17.DAT` to `ROM/337/21.DAT` | 15296 to 24800 |
| 83138–83141 (4 files) | `ROM/337/22.DAT` to `ROM/345/23.DAT` | 13536 to 42256 |
| 83143–83144 (2 files) | `ROM/345/24.DAT` to `ROM/345/25.DAT` | 19872 to 26208 |
| 83146 | `ROM/345/26.DAT` | 23520 |
| 83150 | `ROM/345/27.DAT` | 23728 |
| 83152 | `ROM/345/28.DAT` | 27760 |
| 83154 | `ROM/341/97.DAT` | 18480 |
| 83158 | `ROM/380/39.DAT` | 54624 |
| 83165–83168 (4 files) | `ROM/354/106.DAT` to `ROM/362/85.DAT` | 19072 to 26624 |
| 83170 | `ROM/354/5.DAT` | 23792 |
| 83172–83173 (2 files) | `ROM/368/63.DAT` to `ROM/355/23.DAT` | 22752 to 25968 |
| 83176 | `ROM/355/0.DAT` | 20656 |
| 83179 | `ROM/368/64.DAT` | 15632 |
| 83181 | `ROM/352/81.DAT` | 17312 |
| 83184 | `ROM/353/15.DAT` | 11936 |
| 83186–83188 (3 files) | `ROM/363/14.DAT` to `ROM/365/19.DAT` | 10000 to 12832 |
| 83190 | `ROM/355/116.DAT` | 35424 |
| 83194 | `ROM/357/3.DAT` | 20768 |
| 83197 | `ROM/357/4.DAT` | 15568 |
| 83199 | `ROM/357/5.DAT` | 18240 |
| 83201–83202 (2 files) | `ROM/357/6.DAT` to `ROM/357/7.DAT` | 18736 to 19840 |
| 83205–83210 (6 files) | `ROM/380/23.DAT` to `ROM/358/81.DAT` | 10752 to 25440 |
| 83213–83214 (2 files) | `ROM/357/121.DAT` to `ROM/358/119.DAT` | 10784 to 30736 |
| 83217–83220 (4 files) | `ROM/358/15.DAT` to `ROM/359/125.DAT` | 13040 to 30608 |
| 83222 | `ROM/359/126.DAT` | 13904 |
| 83226 | `ROM/359/127.DAT` | 10272 |
| 83228 | `ROM/360/0.DAT` | 11184 |
| 83230–83231 (2 files) | `ROM/361/3.DAT` to `ROM/361/4.DAT` | 24400 to 39680 |
| 83233 | `ROM/361/5.DAT` | 30576 |
| 83237 | `ROM/361/6.DAT` | 26224 |
| 83239 | `ROM/361/7.DAT` | 21968 |
| 83241 | `ROM/361/46.DAT` | 29888 |
| 83243 | `ROM/361/112.DAT` | 20192 |
| 83245 | `ROM/362/86.DAT` | 18720 |
| 83248–83249 (2 files) | `ROM/372/48.DAT` to `ROM/363/47.DAT` | 13680 to 23296 |
| 83256–83257 (2 files) | `ROM/369/20.DAT` to `ROM/368/65.DAT` | 17792 to 30320 |
| 83259–83260 (2 files) | `ROM/368/66.DAT` to `ROM/368/67.DAT` | 11344 to 12768 |
| 83262 | `ROM/368/68.DAT` | 20736 |
| 83265 | `ROM/368/69.DAT` | 18576 |
| 83267 | `ROM/368/70.DAT` | 21440 |
| 83269–83270 (2 files) | `ROM/364/62.DAT` to `ROM/370/85.DAT` | 53856 to 66640 |
| 83274–83276 (3 files) | `ROM/370/26.DAT` to `ROM/370/28.DAT` | 10752 to 14496 |
| 83279–83283 (5 files) | `ROM/291/51.DAT` to `ROM/314/51.DAT` | 16688 to 28592 |
| 83285–83316 (32 files) | `ROM/306/43.DAT` to `ROM/376/84.DAT` | 16400 to 44240 |
| 83319–83320 (2 files) | `ROM/385/96.DAT` to `ROM/385/97.DAT` | 22112 to 70304 |
| 83346–83350 (5 files) | `ROM/317/22.DAT` to `ROM/320/11.DAT` | 11344 to 22576 |
| 83352 | `ROM/320/12.DAT` | 22912 |
| 83356 | `ROM/320/13.DAT` | 12848 |
| 83358 | `ROM/320/14.DAT` | 23632 |
| 83362–83364 (3 files) | `ROM/325/87.DAT` to `ROM/325/89.DAT` | 17136 to 25312 |
| 83366–83368 (3 files) | `ROM/325/90.DAT` to `ROM/327/83.DAT` | 20032 to 22624 |
| 83370–83372 (3 files) | `ROM/327/84.DAT` to `ROM/332/21.DAT` | 14304 to 20816 |
| 83374 | `ROM/332/22.DAT` | 20448 |
| 83378 | `ROM/332/23.DAT` | 12144 |
| 83380 | `ROM/332/24.DAT` | 15136 |
| 83382 | `ROM/332/25.DAT` | 20832 |
| 83385 | `ROM/332/26.DAT` | 18240 |
| 83387–83392 (6 files) | `ROM/332/27.DAT` to `ROM/337/26.DAT` | 15296 to 24800 |
| 83394–83397 (4 files) | `ROM/337/27.DAT` to `ROM/345/30.DAT` | 13536 to 42256 |
| 83399–83400 (2 files) | `ROM/345/31.DAT` to `ROM/345/32.DAT` | 19872 to 26208 |
| 83402 | `ROM/345/33.DAT` | 23520 |
| 83406 | `ROM/345/34.DAT` | 23728 |
| 83408 | `ROM/345/35.DAT` | 27760 |
| 83410 | `ROM/341/98.DAT` | 18480 |
| 83414 | `ROM/380/40.DAT` | 54624 |
| 83421–83424 (4 files) | `ROM/354/107.DAT` to `ROM/362/87.DAT` | 19072 to 26624 |
| 83426 | `ROM/354/6.DAT` | 23792 |
| 83428–83429 (2 files) | `ROM/368/72.DAT` to `ROM/355/24.DAT` | 22752 to 25968 |
| 83432 | `ROM/355/1.DAT` | 20656 |
| 83435 | `ROM/368/73.DAT` | 15632 |
| 83437 | `ROM/352/82.DAT` | 17312 |
| 83440 | `ROM/353/16.DAT` | 11936 |
| 83442–83444 (3 files) | `ROM/363/16.DAT` to `ROM/365/20.DAT` | 10000 to 12832 |
| 83446 | `ROM/355/117.DAT` | 35424 |
| 83450 | `ROM/357/8.DAT` | 20768 |
| 83453 | `ROM/357/9.DAT` | 15568 |
| 83455 | `ROM/357/10.DAT` | 18240 |
| 83457–83458 (2 files) | `ROM/357/11.DAT` to `ROM/357/12.DAT` | 18736 to 19840 |
| 83461–83466 (6 files) | `ROM/380/24.DAT` to `ROM/358/84.DAT` | 10752 to 25440 |
| 83469–83470 (2 files) | `ROM/357/122.DAT` to `ROM/358/121.DAT` | 10784 to 30736 |
| 83473–83476 (4 files) | `ROM/358/16.DAT` to `ROM/360/2.DAT` | 13040 to 30608 |
| 83478 | `ROM/360/3.DAT` | 13904 |
| 83482 | `ROM/360/4.DAT` | 10272 |
| 83484 | `ROM/360/5.DAT` | 11184 |
| 83486–83487 (2 files) | `ROM/361/8.DAT` to `ROM/361/9.DAT` | 24400 to 39680 |
| 83489 | `ROM/361/10.DAT` | 30576 |
| 83493 | `ROM/361/11.DAT` | 26224 |
| 83495 | `ROM/361/12.DAT` | 21968 |
| 83497 | `ROM/361/49.DAT` | 29888 |
| 83499 | `ROM/361/113.DAT` | 20192 |
| 83501 | `ROM/362/88.DAT` | 18720 |
| 83504–83505 (2 files) | `ROM/372/49.DAT` to `ROM/363/48.DAT` | 13680 to 23296 |
| 83512–83513 (2 files) | `ROM/369/21.DAT` to `ROM/368/74.DAT` | 17792 to 30320 |
| 83515–83516 (2 files) | `ROM/368/75.DAT` to `ROM/368/76.DAT` | 11344 to 12768 |
| 83518 | `ROM/368/77.DAT` | 20736 |
| 83521 | `ROM/368/78.DAT` | 18576 |
| 83523 | `ROM/368/79.DAT` | 21440 |
| 83525–83526 (2 files) | `ROM/364/63.DAT` to `ROM/370/86.DAT` | 53856 to 66640 |
| 83530–83532 (3 files) | `ROM/370/29.DAT` to `ROM/370/31.DAT` | 10752 to 14496 |
| 83535–83539 (5 files) | `ROM/291/52.DAT` to `ROM/314/55.DAT` | 16688 to 28592 |
| 83541–83572 (32 files) | `ROM/306/44.DAT` to `ROM/376/86.DAT` | 16400 to 44240 |
| 83575–83576 (2 files) | `ROM/385/98.DAT` to `ROM/385/99.DAT` | 22112 to 70304 |
| 83602–83606 (5 files) | `ROM/317/23.DAT` to `ROM/320/17.DAT` | 11344 to 22576 |
| 83608 | `ROM/320/18.DAT` | 22912 |
| 83612 | `ROM/320/19.DAT` | 12848 |
| 83614 | `ROM/320/20.DAT` | 23632 |
| 83618–83620 (3 files) | `ROM/325/91.DAT` to `ROM/325/93.DAT` | 17136 to 25312 |
| 83622–83624 (3 files) | `ROM/325/94.DAT` to `ROM/327/85.DAT` | 20032 to 22624 |
| 83626–83628 (3 files) | `ROM/327/86.DAT` to `ROM/332/31.DAT` | 14304 to 20816 |
| 83630 | `ROM/332/32.DAT` | 20448 |
| 83634 | `ROM/332/33.DAT` | 12144 |
| 83636 | `ROM/332/34.DAT` | 15136 |
| 83638 | `ROM/332/35.DAT` | 20832 |
| 83641 | `ROM/332/36.DAT` | 18240 |
| 83643–83648 (6 files) | `ROM/332/37.DAT` to `ROM/337/31.DAT` | 15296 to 24800 |
| 83650–83653 (4 files) | `ROM/337/32.DAT` to `ROM/345/37.DAT` | 13536 to 42256 |
| 83655–83656 (2 files) | `ROM/345/38.DAT` to `ROM/345/39.DAT` | 19872 to 26208 |
| 83658 | `ROM/345/40.DAT` | 23520 |
| 83662 | `ROM/345/41.DAT` | 23728 |
| 83664 | `ROM/345/42.DAT` | 27760 |
| 83666 | `ROM/341/99.DAT` | 18480 |
| 83670 | `ROM/380/41.DAT` | 54624 |
| 83677–83680 (4 files) | `ROM/354/108.DAT` to `ROM/362/89.DAT` | 19072 to 26624 |
| 83682 | `ROM/354/7.DAT` | 23792 |
| 83684–83685 (2 files) | `ROM/368/81.DAT` to `ROM/355/25.DAT` | 22752 to 25968 |
| 83688 | `ROM/355/2.DAT` | 20656 |
| 83691 | `ROM/368/82.DAT` | 15632 |
| 83693 | `ROM/352/83.DAT` | 17312 |
| 83696 | `ROM/353/17.DAT` | 11936 |
| 83698–83700 (3 files) | `ROM/363/18.DAT` to `ROM/365/21.DAT` | 10000 to 12832 |
| 83702 | `ROM/355/118.DAT` | 35424 |
| 83706 | `ROM/357/13.DAT` | 20768 |
| 83709 | `ROM/357/14.DAT` | 15568 |
| 83711 | `ROM/357/15.DAT` | 18240 |
| 83713–83714 (2 files) | `ROM/357/16.DAT` to `ROM/357/17.DAT` | 18736 to 19840 |
| 83717–83722 (6 files) | `ROM/380/25.DAT` to `ROM/358/87.DAT` | 10752 to 25440 |
| 83725–83726 (2 files) | `ROM/357/123.DAT` to `ROM/358/123.DAT` | 10784 to 30736 |
| 83729–83732 (4 files) | `ROM/358/17.DAT` to `ROM/360/7.DAT` | 13040 to 30608 |
| 83734 | `ROM/360/8.DAT` | 13904 |
| 83738 | `ROM/360/9.DAT` | 10272 |
| 83740 | `ROM/360/10.DAT` | 11184 |
| 83742–83743 (2 files) | `ROM/361/13.DAT` to `ROM/361/14.DAT` | 24400 to 39680 |
| 83745 | `ROM/361/15.DAT` | 30576 |
| 83749 | `ROM/361/16.DAT` | 26224 |
| 83751 | `ROM/361/17.DAT` | 21968 |
| 83753 | `ROM/361/52.DAT` | 29888 |
| 83755 | `ROM/361/114.DAT` | 20192 |
| 83757 | `ROM/362/90.DAT` | 18720 |
| 83760–83761 (2 files) | `ROM/372/50.DAT` to `ROM/363/49.DAT` | 13680 to 23296 |
| 83768–83769 (2 files) | `ROM/369/22.DAT` to `ROM/368/83.DAT` | 17792 to 30320 |
| 83771–83772 (2 files) | `ROM/368/84.DAT` to `ROM/368/85.DAT` | 11344 to 12768 |
| 83774 | `ROM/368/86.DAT` | 20736 |
| 83777 | `ROM/368/87.DAT` | 18576 |
| 83779 | `ROM/368/88.DAT` | 21440 |
| 83781–83782 (2 files) | `ROM/364/64.DAT` to `ROM/370/87.DAT` | 53856 to 66640 |
| 83786–83788 (3 files) | `ROM/370/32.DAT` to `ROM/370/34.DAT` | 10752 to 14496 |
| 83791–83792 (2 files) | `ROM/309/10.DAT` to `ROM/306/62.DAT` | 95520 to 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83816–83831 (16 files) | `ROM/337/43.DAT` to `ROM/337/58.DAT` | 1291024 to 1966224 |
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
| 84616–84631 (16 files) | `ROM/337/43.DAT` to `ROM/337/58.DAT` | 1291024 to 1966224 |
| 86792–86980 (189 files) | `ROM/278/89.DAT` to `ROM/302/122.DAT` | 20224 to 544768 |
| 86982–87011 (30 files) | `ROM/303/2.DAT` to `ROM/306/120.DAT` | 39584 to 471264 |
| 87013–87057 (45 files) | `ROM/309/12.DAT` to `ROM/318/55.DAT` | 56768 to 540672 |
| 87059–87373 (315 files) | `ROM/318/57.DAT` to `ROM/387/5.DAT` | 16576 to 718864 |
| 87815 | `ROM9/0/1.DAT` | 543424 |
| 88035–88069 (35 files) | `ROM/295/53.DAT` to `ROM/295/80.DAT` | 233504 to 450704 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 98791 | `ROM/349/37.DAT` | 22480 |
| 98819–98853 (35 files) | `ROM/326/49.DAT` to `ROM/28/53.DAT` | 16448 to 101488 |
| 98855–98917 (63 files) | `ROM/349/39.DAT` to `ROM/28/117.DAT` | 16448 to 44816 |
| 98919–98946 (28 files) | `ROM/349/41.DAT` to `ROM/28/117.DAT` | 18336 to 28624 |
| 98951 | `ROM/349/42.DAT` | 22576 |
| 98979–99013 (35 files) | `ROM/326/50.DAT` to `ROM/33/29.DAT` | 16480 to 101792 |
| 99015–99077 (63 files) | `ROM/349/44.DAT` to `ROM/33/93.DAT` | 16480 to 43088 |
| 99079–99106 (28 files) | `ROM/349/46.DAT` to `ROM/33/93.DAT` | 17024 to 28368 |
| 99111 | `ROM/349/47.DAT` | 23088 |
| 99139–99173 (35 files) | `ROM/326/51.DAT` to `ROM/38/0.DAT` | 16864 to 103872 |
| 99175–99237 (63 files) | `ROM/349/49.DAT` to `ROM/38/62.DAT` | 16864 to 44496 |
| 99239–99266 (28 files) | `ROM/349/51.DAT` to `ROM/38/62.DAT` | 17744 to 29168 |
| 99271 | `ROM/349/52.DAT` | 23152 |
| 99299–99333 (35 files) | `ROM/326/52.DAT` to `ROM/42/101.DAT` | 16512 to 106608 |
| 99335–99397 (63 files) | `ROM/349/54.DAT` to `ROM/43/35.DAT` | 16512 to 43952 |
| 99399–99426 (28 files) | `ROM/349/56.DAT` to `ROM/43/35.DAT` | 17296 to 26384 |
| 99431 | `ROM/349/57.DAT` | 24624 |
| 99447 | `ROM/349/58.DAT` | 24624 |
| 99459–99493 (35 files) | `ROM/326/53.DAT` to `ROM/47/62.DAT` | 9040 to 97472 |
| 99495–99509 (15 files) | `ROM/349/61.DAT` to `ROM/47/62.DAT` | 9040 to 21328 |
| 99511–99557 (47 files) | `ROM/349/62.DAT` to `ROM/47/124.DAT` | 9040 to 34304 |
| 99559–99573 (15 files) | `ROM/349/65.DAT` to `ROM/47/124.DAT` | 11408 to 26304 |
| 99575–99586 (12 files) | `ROM/349/66.DAT` to `ROM/47/124.DAT` | 11408 to 26304 |
| 99591 | `ROM/349/67.DAT` | 22608 |
| 99619–99653 (35 files) | `ROM/326/55.DAT` to `ROM/52/58.DAT` | 16480 to 116112 |
| 99655–99717 (63 files) | `ROM/349/69.DAT` to `ROM/52/120.DAT` | 16480 to 44496 |
| 99719–99746 (28 files) | `ROM/349/71.DAT` to `ROM/52/120.DAT` | 17536 to 28560 |
| 99751 | `ROM/349/72.DAT` | 25520 |
| 99779–99813 (35 files) | `ROM/326/56.DAT` to `ROM/57/28.DAT` | 16128 to 113648 |
| 99815–99877 (63 files) | `ROM/349/74.DAT` to `ROM/57/90.DAT` | 16128 to 47232 |
| 99879–100028 (150 files) | `ROM/349/76.DAT` to `ROM/310/13.DAT` | 17888 to 2131392 |
| 100035–100099 (65 files) | `ROM/341/100.DAT` to `ROM/380/3.DAT` | 13552 to 1460800 |
| 100497 | `ROM/349/120.DAT` | 48192 |
| 100507–100519 (13 files) | `ROM/321/64.DAT` to `ROM/378/110.DAT` | 5776 to 53440 |
| 100539–101093 (555 files) | `ROM/333/52.DAT` to `ROM/342/34.DAT` | 1048848 to 1049856 |
| 101139–101693 (555 files) | `ROM/333/93.DAT` to `ROM/342/67.DAT` | 1048848 to 1049856 |
| 101739–101904 (166 files) | `ROM/345/47.DAT` to `ROM/384/107.DAT` | 40208 to 2489872 |
| 102449–102487 (39 files) | `ROM/10/9.DAT` to `ROM/378/108.DAT` | 1648 to 758400 |
| 102705–102737 (33 files) | `ROM/351/100.DAT` to `ROM/372/17.DAT` | 50240 to 548352 |
| 102739–102743 (5 files) | `ROM/375/105.DAT` to `ROM/384/109.DAT` | 206624 to 483536 |
| 102768 | `ROM/351/104.DAT` | 222080 |
| 103026–103088 (63 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 103090–103152 (63 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 103154–103216 (63 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 103218–103280 (63 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 103346–103408 (63 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 103410–103472 (63 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 103474–103536 (63 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 103538–103600 (63 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 103666–103728 (63 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 103730–103792 (63 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 103794–103856 (63 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 103858–103920 (63 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 103986–104048 (63 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 104050–104112 (63 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 104114–104176 (63 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 104178–104240 (63 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 104306–104368 (63 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 104370–104432 (63 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 104434–104496 (63 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 104498–104560 (63 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 104626–104688 (63 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 104690–104752 (63 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 104754–104816 (63 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 104818–104880 (63 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 104946–105008 (63 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 105010–105072 (63 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 105074–105136 (63 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 105138–105202 (65 files) | `ROM/57/90.DAT` to `ROM/370/126.DAT` | 10768 to 21936 |
| 105204–105213 (10 files) | `ROM/371/76.DAT` to `ROM/374/103.DAT` | 14432 to 25984 |
| 105215 | `ROM/374/104.DAT` | 10896 |
| 105219 | `ROM/374/105.DAT` | 10704 |
| 105221 | `ROM/374/106.DAT` | 15024 |
| 105223–105224 (2 files) | `ROM/376/87.DAT` to `ROM/376/88.DAT` | 27632 to 31328 |
| 105226 | `ROM/376/89.DAT` | 23904 |
| 105230 | `ROM/376/90.DAT` | 23712 |
| 105232 | `ROM/376/91.DAT` | 28032 |
| 105234–105236 (3 files) | `ROM/377/115.DAT` to `ROM/377/117.DAT` | 12736 to 13744 |
| 105240 | `ROM/377/118.DAT` | 12096 |
| 105242 | `ROM/377/119.DAT` | 12176 |
| 105244–105246 (3 files) | `ROM/381/0.DAT` to `ROM/382/127.DAT` | 10560 to 21376 |
| 105255 | `ROM/108/124.DAT` | 12688 |
| 105257–105263 (7 files) | `ROM/385/37.DAT` to `ROM/385/102.DAT` | 17024 to 25248 |
| 105265 | `ROM/385/103.DAT` | 24000 |
| 105269 | `ROM/385/104.DAT` | 10560 |
| 105271 | `ROM/385/105.DAT` | 18864 |
| 105273 | `ROM/386/119.DAT` | 17312 |
| 105275 | `ROM/387/73.DAT` | 15472 |
| 105486–105499 (14 files) | `ROM/385/30.DAT` to `ROM/385/30.DAT` | 10800 to 10800 |
| 105501–105502 (2 files) | `ROM/370/94.DAT` to `ROM/370/127.DAT` | 10768 to 21936 |
| 105504–105513 (10 files) | `ROM/371/77.DAT` to `ROM/374/108.DAT` | 14432 to 25984 |
| 105515 | `ROM/374/109.DAT` | 10896 |
| 105519 | `ROM/374/110.DAT` | 10704 |
| 105521 | `ROM/374/111.DAT` | 15024 |
| 105523–105524 (2 files) | `ROM/376/92.DAT` to `ROM/376/93.DAT` | 27632 to 31328 |
| 105526 | `ROM/376/94.DAT` | 23904 |
| 105530 | `ROM/376/95.DAT` | 23712 |
| 105532 | `ROM/376/96.DAT` | 28032 |
| 105534–105536 (3 files) | `ROM/377/120.DAT` to `ROM/377/122.DAT` | 12736 to 13744 |
| 105540 | `ROM/377/123.DAT` | 12096 |
| 105542 | `ROM/377/124.DAT` | 12176 |
| 105544–105546 (3 files) | `ROM/381/1.DAT` to `ROM/383/0.DAT` | 10560 to 21376 |
| 105555 | `ROM/110/43.DAT` | 12688 |
| 105557–105563 (7 files) | `ROM/385/40.DAT` to `ROM/385/108.DAT` | 17024 to 25248 |
| 105565 | `ROM/385/109.DAT` | 24000 |
| 105569 | `ROM/385/110.DAT` | 10560 |
| 105571 | `ROM/385/111.DAT` | 18864 |
| 105573 | `ROM/386/120.DAT` | 17312 |
| 105575 | `ROM/387/74.DAT` | 15472 |
| 105786–105799 (14 files) | `ROM/385/31.DAT` to `ROM/385/31.DAT` | 10800 to 10800 |
| 105801–105802 (2 files) | `ROM/370/95.DAT` to `ROM/371/0.DAT` | 10768 to 21936 |
| 105804–105813 (10 files) | `ROM/371/78.DAT` to `ROM/374/113.DAT` | 14432 to 25984 |
| 105815 | `ROM/374/114.DAT` | 10896 |
| 105819 | `ROM/374/115.DAT` | 10704 |
| 105821 | `ROM/374/116.DAT` | 15024 |
| 105823–105824 (2 files) | `ROM/376/97.DAT` to `ROM/376/98.DAT` | 27632 to 31328 |
| 105826 | `ROM/376/99.DAT` | 23904 |
| 105830 | `ROM/376/100.DAT` | 23712 |
| 105832 | `ROM/376/101.DAT` | 28032 |
| 105834–105836 (3 files) | `ROM/377/125.DAT` to `ROM/377/127.DAT` | 12736 to 13744 |
| 105840 | `ROM/378/0.DAT` | 12096 |
| 105842 | `ROM/378/1.DAT` | 12176 |
| 105844–105846 (3 files) | `ROM/381/2.DAT` to `ROM/383/1.DAT` | 10560 to 21376 |
| 105855 | `ROM/111/90.DAT` | 12688 |
| 105857–105863 (7 files) | `ROM/385/43.DAT` to `ROM/385/114.DAT` | 17024 to 25248 |
| 105865 | `ROM/385/115.DAT` | 24000 |
| 105869 | `ROM/385/116.DAT` | 10560 |
| 105871 | `ROM/385/117.DAT` | 18864 |
| 105873 | `ROM/386/121.DAT` | 17312 |
| 105875 | `ROM/387/75.DAT` | 15472 |
| 106086–106099 (14 files) | `ROM/385/32.DAT` to `ROM/385/32.DAT` | 10800 to 10800 |
| 106101–106102 (2 files) | `ROM/370/96.DAT` to `ROM/371/1.DAT` | 10768 to 21936 |
| 106104–106113 (10 files) | `ROM/371/79.DAT` to `ROM/374/118.DAT` | 14432 to 25984 |
| 106115 | `ROM/374/119.DAT` | 10896 |
| 106119 | `ROM/374/120.DAT` | 10704 |
| 106121 | `ROM/374/121.DAT` | 15024 |
| 106123–106124 (2 files) | `ROM/376/102.DAT` to `ROM/376/103.DAT` | 27632 to 31328 |
| 106126 | `ROM/376/104.DAT` | 23904 |
| 106130 | `ROM/376/105.DAT` | 23712 |
| 106132 | `ROM/376/106.DAT` | 28032 |
| 106134–106136 (3 files) | `ROM/378/2.DAT` to `ROM/378/4.DAT` | 12736 to 13744 |
| 106140 | `ROM/378/5.DAT` | 12096 |
| 106142 | `ROM/378/6.DAT` | 12176 |
| 106144–106146 (3 files) | `ROM/381/3.DAT` to `ROM/383/2.DAT` | 10560 to 21376 |
| 106155 | `ROM/112/125.DAT` | 12688 |
| 106157–106163 (7 files) | `ROM/385/46.DAT` to `ROM/385/120.DAT` | 17024 to 25248 |
| 106165 | `ROM/385/121.DAT` | 24000 |
| 106169 | `ROM/385/122.DAT` | 10560 |
| 106171 | `ROM/385/123.DAT` | 18864 |
| 106173 | `ROM/386/122.DAT` | 17312 |
| 106175 | `ROM/387/76.DAT` | 15472 |
| 106386–106399 (14 files) | `ROM/385/33.DAT` to `ROM/385/33.DAT` | 10800 to 10800 |
| 106401–106402 (2 files) | `ROM/370/97.DAT` to `ROM/371/2.DAT` | 10768 to 21936 |
| 106404–106413 (10 files) | `ROM/371/80.DAT` to `ROM/374/123.DAT` | 14432 to 25984 |
| 106415 | `ROM/374/124.DAT` | 10896 |
| 106419 | `ROM/374/125.DAT` | 10704 |
| 106421 | `ROM/374/126.DAT` | 15024 |
| 106423–106424 (2 files) | `ROM/376/107.DAT` to `ROM/376/108.DAT` | 27632 to 31328 |
| 106426 | `ROM/376/109.DAT` | 23904 |
| 106430 | `ROM/376/110.DAT` | 23712 |
| 106432 | `ROM/376/111.DAT` | 28032 |
| 106434–106436 (3 files) | `ROM/378/7.DAT` to `ROM/378/9.DAT` | 12736 to 13744 |
| 106440 | `ROM/378/10.DAT` | 12096 |
| 106442 | `ROM/378/11.DAT` | 12176 |
| 106444–106446 (3 files) | `ROM/381/4.DAT` to `ROM/383/3.DAT` | 10560 to 21376 |
| 106455 | `ROM/114/38.DAT` | 12688 |
| 106457–106463 (7 files) | `ROM/385/49.DAT` to `ROM/385/126.DAT` | 17024 to 25248 |
| 106465 | `ROM/385/127.DAT` | 24000 |
| 106469 | `ROM/386/0.DAT` | 10560 |
| 106471 | `ROM/386/1.DAT` | 18864 |
| 106473 | `ROM/386/123.DAT` | 17312 |
| 106475 | `ROM/387/77.DAT` | 15472 |
| 106686–106699 (14 files) | `ROM/385/34.DAT` to `ROM/385/34.DAT` | 10800 to 10800 |
| 106701–106702 (2 files) | `ROM/370/98.DAT` to `ROM/371/3.DAT` | 10768 to 21936 |
| 106704–106713 (10 files) | `ROM/371/81.DAT` to `ROM/375/0.DAT` | 14432 to 25984 |
| 106715 | `ROM/375/1.DAT` | 10896 |
| 106719 | `ROM/375/2.DAT` | 10704 |
| 106721 | `ROM/375/3.DAT` | 15024 |
| 106723–106724 (2 files) | `ROM/376/112.DAT` to `ROM/376/113.DAT` | 27632 to 31328 |
| 106726 | `ROM/376/114.DAT` | 23904 |
| 106730 | `ROM/376/115.DAT` | 23712 |
| 106732 | `ROM/376/116.DAT` | 28032 |
| 106734–106736 (3 files) | `ROM/378/12.DAT` to `ROM/378/14.DAT` | 12736 to 13744 |
| 106740 | `ROM/378/15.DAT` | 12096 |
| 106742 | `ROM/378/16.DAT` | 12176 |
| 106744–106746 (3 files) | `ROM/381/5.DAT` to `ROM/383/4.DAT` | 10560 to 21376 |
| 106755 | `ROM/115/85.DAT` | 12688 |
| 106757–106763 (7 files) | `ROM/385/52.DAT` to `ROM/386/4.DAT` | 17024 to 25248 |
| 106765 | `ROM/386/5.DAT` | 24000 |
| 106769 | `ROM/386/6.DAT` | 10560 |
| 106771 | `ROM/386/7.DAT` | 18864 |
| 106773 | `ROM/386/124.DAT` | 17312 |
| 106775 | `ROM/387/78.DAT` | 15472 |
| 106986–106999 (14 files) | `ROM/385/35.DAT` to `ROM/385/35.DAT` | 10800 to 10800 |
| 107001–107002 (2 files) | `ROM/370/99.DAT` to `ROM/371/4.DAT` | 10768 to 21936 |
| 107004–107013 (10 files) | `ROM/371/82.DAT` to `ROM/375/5.DAT` | 14432 to 25984 |
| 107015 | `ROM/375/6.DAT` | 10896 |
| 107019 | `ROM/375/7.DAT` | 10704 |
| 107021 | `ROM/375/8.DAT` | 15024 |
| 107023–107024 (2 files) | `ROM/376/117.DAT` to `ROM/376/118.DAT` | 27632 to 31328 |
| 107026 | `ROM/376/119.DAT` | 23904 |
| 107030 | `ROM/376/120.DAT` | 23712 |
| 107032 | `ROM/376/121.DAT` | 28032 |
| 107034–107036 (3 files) | `ROM/378/17.DAT` to `ROM/378/19.DAT` | 12736 to 13744 |
| 107040 | `ROM/378/20.DAT` | 12096 |
| 107042 | `ROM/378/21.DAT` | 12176 |
| 107044–107046 (3 files) | `ROM/381/6.DAT` to `ROM/383/5.DAT` | 10560 to 21376 |
| 107055 | `ROM/116/126.DAT` | 12688 |
| 107057–107063 (7 files) | `ROM/385/55.DAT` to `ROM/386/10.DAT` | 17024 to 25248 |
| 107065 | `ROM/386/11.DAT` | 24000 |
| 107069 | `ROM/386/12.DAT` | 10560 |
| 107071 | `ROM/386/13.DAT` | 18864 |
| 107073 | `ROM/386/125.DAT` | 17312 |
| 107075 | `ROM/387/79.DAT` | 15472 |
| 107286–107299 (14 files) | `ROM/385/36.DAT` to `ROM/385/36.DAT` | 10800 to 10800 |
| 107301–107346 (46 files) | `ROM/370/100.DAT` to `ROM/382/120.DAT` | 10560 to 31328 |
| 107355–107375 (21 files) | `ROM/29/36.DAT` to `ROM/387/80.DAT` | 10560 to 38416 |
| 107386–107584 (199 files) | `ROM/29/24.DAT` to `ROM/29/24.DAT` | 12240 to 12240 |
| 107586–107599 (14 files) | `ROM/29/21.DAT` to `ROM/29/21.DAT` | 11792 to 11792 |
| 107601–107646 (46 files) | `ROM/370/101.DAT` to `ROM/382/121.DAT` | 10560 to 31328 |
| 107655–107675 (21 files) | `ROM/34/12.DAT` to `ROM/387/81.DAT` | 10560 to 38416 |
| 107686–107884 (199 files) | `ROM/34/0.DAT` to `ROM/34/0.DAT` | 11904 to 11904 |
| 107886–107899 (14 files) | `ROM/33/125.DAT` to `ROM/33/125.DAT` | 11792 to 11792 |
| 107901–107946 (46 files) | `ROM/370/102.DAT` to `ROM/382/122.DAT` | 10560 to 31328 |
| 107955–107975 (21 files) | `ROM/38/108.DAT` to `ROM/387/82.DAT` | 10560 to 38416 |
| 107986–108184 (199 files) | `ROM/38/96.DAT` to `ROM/38/96.DAT` | 12192 to 12192 |
| 108186–108199 (14 files) | `ROM/38/93.DAT` to `ROM/38/93.DAT` | 11792 to 11792 |
| 108201–108246 (46 files) | `ROM/370/103.DAT` to `ROM/382/123.DAT` | 10560 to 31328 |
| 108255–108275 (21 files) | `ROM/43/81.DAT` to `ROM/387/83.DAT` | 10560 to 38416 |
| 108286–108484 (199 files) | `ROM/43/69.DAT` to `ROM/43/69.DAT` | 12192 to 12192 |
| 108486–108499 (14 files) | `ROM/43/66.DAT` to `ROM/43/66.DAT` | 11792 to 11792 |
| 108501–108546 (46 files) | `ROM/370/104.DAT` to `ROM/382/124.DAT` | 10560 to 31328 |
| 108555–108575 (21 files) | `ROM/48/42.DAT` to `ROM/387/84.DAT` | 10560 to 38416 |
| 108586–108784 (199 files) | `ROM/48/30.DAT` to `ROM/48/30.DAT` | 11904 to 11904 |
| 108786–108799 (14 files) | `ROM/48/27.DAT` to `ROM/48/27.DAT` | 11792 to 11792 |
| 108801–108846 (46 files) | `ROM/370/105.DAT` to `ROM/382/125.DAT` | 10560 to 31328 |
| 108855–108875 (21 files) | `ROM/53/38.DAT` to `ROM/387/85.DAT` | 10560 to 38416 |
| 108886–109084 (199 files) | `ROM/53/26.DAT` to `ROM/53/26.DAT` | 12192 to 12192 |
| 109086–109099 (14 files) | `ROM/53/23.DAT` to `ROM/53/23.DAT` | 11792 to 11792 |
| 109101–109146 (46 files) | `ROM/370/106.DAT` to `ROM/382/126.DAT` | 10560 to 43552 |
| 109155–109175 (21 files) | `ROM/58/8.DAT` to `ROM/387/86.DAT` | 10560 to 38416 |
| 109186–109384 (199 files) | `ROM/57/124.DAT` to `ROM/57/124.DAT` | 12192 to 12192 |
| 109386–109399 (14 files) | `ROM/57/121.DAT` to `ROM/57/121.DAT` | 11792 to 11792 |

</details>
<!-- xidats:generated:end files -->
