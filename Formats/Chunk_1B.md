# Bitmap images (chunk type 0x1B)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 4 files under 4 file IDs, from 5212 to 32927 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 2176 to 67856 bytes |
| **Chunks** | 4 |
<!-- xidats:generated:end info -->

## What it is

This chunk stores a named bitmap image with its palette.
The client creates a texture entry during resource preparation and uploads the bitmap when that texture is needed.
A palette is a table of colors selected by small pixel indexes.
It shares its reader and accepted image variants with [textures](Chunk_20.md).

## Layout

All integers are little-endian; structures are packed.
Offsets start at the payload after the shared [16-byte resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct BitmapHeader {                // 57 bytes
    uint8_t flags;                   // +0x00
    char key[16];                    // +0x01
    uint32_t headerSize;             // +0x11
    uint32_t width;                  // +0x15
    uint32_t height;                 // +0x19
    uint16_t planes;                 // +0x1D
    uint16_t bitsPerPixel;           // +0x1F
    uint32_t compression;            // +0x21
    uint32_t imageSize;              // +0x25
    uint32_t xPixelsPerMeter;        // +0x29
    uint32_t yPixelsPerMeter;        // +0x2D
    uint32_t colorsUsed;             // +0x31
    uint32_t outputFormat;           // +0x35
};
struct PaletteEntry {                // 4 bytes
    uint8_t blue;                    // +0x00
    uint8_t green;                   // +0x01
    uint8_t red;                     // +0x02
    uint8_t alpha;                   // +0x03
};
struct IndexedPixel {
    uint8_t index;                   // +0x00
};
#pragma pack(pop)
```

Every installed 0x1B chunk contains the header, 256 PaletteEntry records, and `width * height` IndexedPixel records.
The palette starts at payload 0x39 and the pixels at 0x439.
Pixels are consecutive bottom-up rows with no row padding; the first stored row is the bottom image row.
Seven zero bytes finish each payload at the resource's 16-byte boundary.
The four payloads total 152,832 bytes: 152,804 header/palette/pixel bytes and 28 alignment bytes.
The 40 bytes beginning at 0x11 follow the Windows BITMAPINFOHEADER arrangement, with the final word reused as outputFormat.
The client accepts the same variants as type 0x20: raw 0/1, compressed 2, and raw-with-selector 3.
Only raw variant 0 occurs here.
For the other accepted variants and pixel layouts, use the complete [texture layout](Chunk_20.md#layout).

## Fields

Values cover **4 chunks in 4 physical DAT files**.

### BitmapHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `flags` | `uint8_t` | Bits 4..6 select variant; bit 7 enables optional compressed-image selection. | Bit flags: each number is the sum of the masks of the bits that are on. Bits below; `0x01 = 0x01` (bit 0 only), in all 4 chunks. |
| 0x01 | `key` | `char[16]` | Exact texture-registry key, first eight bytes group and last eight name. | ASCII; fixed 16 bytes, space padding, no terminator; 4 values below. |
| 0x11 | `headerSize` | `uint32_t` | Windows bitmap metadata: bitmap header size. The stored value is 40 bytes; texture loading uses its fixed layout and pixel depth. | 40 bytes (4). |
| 0x15 | `width` | `uint32_t` | Pixel width; client copies low 16 bits. | 32, 128, 256 pixels. |
| 0x19 | `height` | `uint32_t` | Pixel height; client copies low 16 bits. | 32, 128, 256 pixels; equals width in every chunk. |
| 0x1D | `planes` | `uint16_t` | Windows bitmap metadata: bitmap plane count. The stored value is 1; texture loading uses its fixed layout and pixel depth. | 1 (4). |
| 0x1F | `bitsPerPixel` | `uint16_t` | Raw image depth; low byte selects pixel layout. | 8 (4); one palette index per pixel. Accepted depths below. |
| 0x21 | `compression` | `uint32_t` | Windows bitmap metadata: bitmap compression code. The stored value is 0, meaning uncompressed; texture loading uses its fixed layout and pixel depth. | 0 (4). |
| 0x25 | `imageSize` | `uint32_t` | Windows bitmap metadata: bitmap image-byte count. The stored value is 0; texture loading uses its fixed layout and pixel depth. | 0 (4). |
| 0x29 | `xPixelsPerMeter` | `uint32_t` | Windows bitmap metadata: horizontal bitmap resolution. The stored value is 0 pixels per metre; texture loading uses its fixed layout and pixel depth. | 0 pixels per metre (4). |
| 0x2D | `yPixelsPerMeter` | `uint32_t` | Windows bitmap metadata: vertical bitmap resolution. The stored value is 0 pixels per metre; texture loading uses its fixed layout and pixel depth. | 0 pixels per metre (4). |
| 0x31 | `colorsUsed` | `uint32_t` | Windows bitmap metadata: declared palette count. The stored value is 0, meaning the full palette for this depth; texture loading uses its fixed layout and pixel depth. | 0 (4). |
| 0x35 | `outputFormat` | `uint32_t` | Low byte selects palette entry width and upload format. | 32 (4); BGRA bytes, 256 entries. Accepted output formats below. |

The bitmap metadata fields at 0x11, 0x1D, and 0x21 through 0x34 are stored, not used by the bitmap texture reader.

| Value | Meaning | Records |
|---|---|---|
| `celestiatex2    ` | Texture key. | 1 |
| `data    spec    ` | Texture key. | 1 |
| `flare   flare   ` | Texture key. | 1 |
| `hon_testteschair` | Texture key. | 1 |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x01 | Stored in the file; the client never tests these low flag bits. Bit 0 is always set; bits 1..3 are always clear. | 4 |
| 1..3 | 0x0E | Stored in the file; the client never tests these low flag bits. Bit 0 is always set; bits 1..3 are always clear. | 0 |
| 4 | 0x10 | Low bit of the three-bit variant selector below. | 0 |
| 5 | 0x20 | Middle bit of the three-bit variant selector below. | 0 |
| 6 | 0x40 | High bit of the three-bit variant selector below. | 0 |
| 7 | 0x80 | Enable optional compressed-image selection; never set here. | 0 |

`(flags >> 4) & 7` selects the variant:

| Value | Meaning | Records |
|---|---|---|
| 0 | Raw pixels, with a palette for indexed depths. | 4 |
| 1 | Same raw-pixel layout as 0. | 0 |
| 2 | Compressed image following its four-byte format marker, when bit 7 is set. | 0 |
| 3 | Four-byte upload-policy selector followed by the raw image. | 0 |
| 4 | Reports a bitmap version error, copies key and image metadata, then leaves the pixel pointer unset. | 0 |
| 5 | Reports a bitmap version error, copies key and image metadata, then leaves the pixel pointer unset. | 0 |
| 6 | Reports a bitmap version error, copies key and image metadata, then leaves the pixel pointer unset. | 0 |
| 7 | Reports a bitmap version error, copies key and image metadata, then leaves the pixel pointer unset. | 0 |

`bitsPerPixel` selects the stored pixels:

| Value | Meaning | Records |
|---|---|---|
| 4 | Two 16-color palette indexes per byte; high nibble first. | 0 |
| 8 | One 256-color palette index per byte. | 4 |
| 16 | Little-endian A1R5G5B5 pixels: one alpha bit and five bits per color. | 0 |
| 24 | Blue, green, red bytes; opaque. | 0 |
| 32 | Blue, green, red, alpha bytes. | 0 |

`outputFormat` selects raw output:

| Value | Meaning | Records |
|---|---|---|
| 16 | Two-byte A1R5G5B5 palette entries or output pixels. | 0 |
| 24 | Three-byte blue, green, red palette span or output pixels. | 0 |
| 32 | Four-byte blue, green, red, alpha palette entries or output pixels. | 4 |

Compressed markers and runtime format codes:

| Marker name | Runtime outputFormat | Meaning | Records |
|---|---|---|---|
| DXT1 | 0x80 | Four-by-four compressed color blocks; selected when DXT1 is supported. | 0 |
| DXT2 | 0x81 | Recognized compressed marker, but normal bitmap selection enables only DXT1 and DXT3. | 0 |
| DXT3 | 0x82 | Four-by-four compressed color blocks with explicit alpha; selected when DXT3 is supported. | 0 |
| DXT4 | 0x83 | Recognized compressed marker, but normal bitmap selection enables only DXT1 and DXT3. | 0 |
| DXT5 | 0x84 | Recognized compressed marker, but normal bitmap selection enables only DXT1 and DXT3. | 0 |

The complete marker byte order and compressed block layouts are in [textures](Chunk_20.md#layout). The codes above are runtime values assigned after reading a compressed marker; all stored outputFormat words here are 32.

### PaletteEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `blue` | `uint8_t` | Blue intensity copied to texture pixels. | 0 to 255, step 1. |
| 0x01 | `green` | `uint8_t` | Green intensity copied to texture pixels. | 0 to 255, step 1. |
| 0x02 | `red` | `uint8_t` | Red intensity copied to texture pixels. | 0 to 255, step 1. |
| 0x03 | `alpha` | `uint8_t` | Alpha copied without image-set color adjustment. | 128 and 255; 512 palette entries each. |

### IndexedPixel

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `index` | `uint8_t` | Zero-based index into the 256-entry palette. | 0 to 255, step 1. |

## Reading it

1. Walk the resource container and select type 0x1B.
2. Read the 57-byte header and the 1,024-byte palette.
3. Read `width * height` indexes; reverse row order to obtain a top-down image.
4. Replace each index with its BGRA palette entry; preserve the seven alignment bytes.

This complete sample returns top-down RGBA pixels for the installed variant.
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
        if word & 127 == 0x1b:
            b = data[pos+16:pos+size]
            width, height = struct.unpack_from('<II', b, 21)
            assert b[0] == 1
            assert struct.unpack_from('<H', b, 31)[0] == 8
            assert struct.unpack_from('<I', b, 53)[0] == 32
            palette = [tuple(b[p:p+4]) for p in range(57, 1081, 4)]
            indexes = b[1081:1081+width*height]
            assert len(indexes) == width*height
            rgba = bytearray()
            for y in range(height-1, -1, -1):
                for index in indexes[y*width:(y+1)*width]:
                    blue, green, red, alpha = palette[index]
                    rgba.extend((red, green, blue, alpha))
            tail = b[1081+width*height:]
            assert tail == bytes(7)
            emit((b[1:17], width, height, bytes(rgba), tail))
        pos += size
    assert pos == len(data)

if __name__ == '__main__':
    read_dat(sys.argv[1])
```

## Not known yet

Stored in the file; the client never tests bitmap flag bits 0..3. Bit 0 is set in all four bitmaps, and bits 1..3 are clear.
The flare bitmap is referenced by its own flare animation. The chair bitmap belongs to the furniture fallback model. No screen or normal loading path was established for the three standalone test images.

## Client functions

Addresses identify image SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the bitmap resource for both 0x20 and 0x1B. |
| `0x10071EF0` | Copies the serialized resource and payload. |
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
| File id | Path | Size (bytes) |
|---|---|---|
| 5212 | `ROM/17/18.DAT` | 67856 |
| 5213 | `ROM/17/19.DAT` | 66688 |
| 5215 | `ROM/17/21.DAT` | 2176 |
| 32927 | `ROM/0/97.DAT` | 27904 |
<!-- xidats:generated:end files -->
