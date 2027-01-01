# PNG images

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 66 files under 66 file IDs, from 5542 to 39544 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 2798 to 2636122 bytes |
<!-- xidats:generated:end info -->

## What it is

These files contain ordinary PNG images, with no DAT-specific header.
Two images, files `39543` and `39544`, hold high-resolution font atlases: grids containing many character glyphs.
The text renderer loads one when the high-resolution font option is enabled and the font texture is first bound.
Files `5542` through `5605` contain 48-by-48 indexed images.

## Layout

PNG integers are big-endian. Structure offsets start at each record's beginning.
A chunk is a named block with a length and checksum; PNG chunks differ from [resource-container chunks](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct PngSignature {
    uint8_t bytes[8];               // +0x00; file offset 0
};
struct ChunkHeader {
    uint32_t lengthBE;              // +0x00; bytes in data only
    char type[4];                   // +0x04
    // uint8_t data[lengthBE];      // +0x08
    // ChunkChecksum follows data.
};
struct ChunkChecksum {
    uint32_t crcBE;                 // +0x00
};
struct ImageHeader {               // IHDR data, 13 bytes
    uint32_t widthBE;               // +0x00
    uint32_t heightBE;              // +0x04
    uint8_t bitDepth;               // +0x08
    uint8_t colorType;              // +0x09
    uint8_t compressionMethod;      // +0x0A
    uint8_t filterMethod;           // +0x0B
    uint8_t interlaceMethod;        // +0x0C
};
struct PaletteEntry {              // PLTE data, repeated
    uint8_t red;                    // +0x00
    uint8_t green;                  // +0x01
    uint8_t blue;                   // +0x02
};
struct SignificantBitsRGB {
    uint8_t redBits;                // +0x00
    uint8_t greenBits;              // +0x01
    uint8_t blueBits;               // +0x02
};
struct SignificantBitsRGBA {
    SignificantBitsRGB rgb;        // +0x00
    uint8_t alphaBits;              // +0x03
};
struct SoftwareText {              // tEXt data in these files
    char keyword[8];                // +0x00
    uint8_t separator;              // +0x08
    char value[22];                 // +0x09
};
struct FilteredRow {               // after inflating joined IDAT data
    uint8_t filter;                 // +0x00
    // uint8_t bytes[rowBytes];     // +0x01
};
#pragma pack(pop)
```

1. Read the eight-byte signature.
2. Read `ChunkHeader`, `lengthBE` data bytes, and `ChunkChecksum` until `IEND`.
3. Indexed files use `IHDR`, `sBIT`, `PLTE`, `tEXt`, one `IDAT`, `IEND`, in that order.
4. RGBA files use `IHDR`, `sBIT`, multiple consecutive `IDAT` chunks, then `IEND`.
5. Concatenate all `IDAT` data and inflate its single zlib stream.
6. Read `heightBE` filtered rows. Each has one filter byte and `widthBE * channels` data bytes.

`channels` is 1 for indexed images and 4 for RGBA images.
There are no bytes after the final `IEND` checksum.

## Fields

Values cover all 66 files, 978 PNG chunks, and 9216 image rows.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | bytes | uint8_t[8] | PNG signature. | `89 50 4E 47 0D 0A 1A 0A` in all 66 files. |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | lengthBE | uint32_t | Data length, excluding the eight-byte header and four-byte checksum. | 0 to 8192 bytes; next chunk starts `lengthBE + 12` bytes after this header. No alignment padding. |
| 0x04 | type | char[4] | Four ASCII letters identifying the data layout. | Six distinct values; exactly four bytes, no terminator or padding. |
| 0x08 | data | uint8_t[lengthBE] | Chunk contents selected by `type`. | 0 to 255 per byte; layout and lengths below. |

| Value | Meaning | Records |
|---|---|---|
| `IHDR` | Image header; first chunk. | 66 |
| `sBIT` | Original significant bits per color component. | 66 |
| `PLTE` | 256 RGB palette entries. | 64 |
| `IDAT` | Part of the compressed image stream. | 652 |
| `tEXt` | Software text. | 64 |
| `IEND` | End of image; zero data bytes. | 66 |
| `tRNS` | Palette-entry alpha bytes in the memory reader; 0 is transparent and 255 opaque. | 0 |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | crcBE | uint32_t | PNG CRC-32 of the four type bytes followed by the data bytes. | 2738256 to 4287139366; all 978 checksums match. |

CRC-32 starts with `0xFFFFFFFF`, uses reflected polynomial `0xEDB88320`, and finishes with XOR `0xFFFFFFFF`.
The length word is excluded.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | widthBE | uint32_t | Width in pixels. | 48 in 64 images; 1024 in file 39543; 2048 in file 39544. |
| 0x04 | heightBE | uint32_t | Height in pixels. | 48 in 64 images; 2048 in file 39543; 4096 in file 39544. |
| 0x08 | bitDepth | uint8_t | Bits per sample or palette index. | 8 in all 66 images. |
| 0x09 | colorType | uint8_t | Pixel representation. | 3 = palette index, 64 images; 6 = red, green, blue, alpha, 2 images. |
| 0x0A | compressionMethod | uint8_t | Compression used for joined IDAT data. | 0 = zlib stream containing DEFLATE, 66 images. |
| 0x0B | filterMethod | uint8_t | Row prediction method. | 0 = the five PNG row filters, 66 images. |
| 0x0C | interlaceMethod | uint8_t | Row ordering. | 0 = consecutive complete rows, 66 images. |

`colorType` values accepted by the general PNG readers:

| Value | Meaning | Records |
|---|---|---|
| 0 | Grayscale; client builds a gray palette. | 0 |
| 2 | Red, green, blue; client changes decoded component order to BGR. | 0 |
| 3 | Palette index; each pixel selects a PLTE entry. | 64 |
| 4 | Grayscale and alpha; general reader discards alpha and builds a gray palette. | 0 |
| 6 | Red, green, blue, alpha; general reader discards alpha and changes component order to BGR. | 2 |

`bitDepth` gives the number of bits in each sample or palette index.
The files use 8 (66 images), allowing 0 to 255 per sample.
The general reader also handles 1 (0 to 1), 2 (0 to 3), 4 (0 to 15), and 16 (0 to 65535), each in 0 files.
It expands two-bit values to four-bit storage and reduces sixteen-bit samples to their upper eight bits.

Valid PNG depth/type pairs are: grayscale 1, 2, 4, 8, or 16 bits; palette 1, 2, 4, or 8;
RGB, grayscale-alpha and RGBA 8 or 16. Each component is a sample, so RGBA has four samples per pixel.
The tables describe the general PNG readers; the font-atlas path uses Direct3D’s decoder.

`interlaceMethod` values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Complete rows in top-to-bottom order. | 66 |
| 1 | Adam7: seven passes fill progressively finer pixel positions. | 0 |

`IHDR` data is exactly 13 bytes.
Other data lengths are 3 or 4 for `sBIT`, 768 for `PLTE`, 31 for `tEXt`, and 0 for `IEND`.
The 64 `IDAT` data lengths, in bytes, are: 1903, 1915, 1925, 1943, 1946, 1950, 1953, 1957, 1971, 1975, 1986, 1991, 2000, 2003, 2012, 2020, 2027, 2028, 2030, 2036, 2039, 2042, 2049, 2054, 2055, 2057, 2058, 2059, 2065, 2066, 2070, 2072, 2074, 2075, 2077, 2078, 2079, 2085, 2087, 2091, 2094, 2097, 2100, 2106, 2108, 2116, 2118, 2121, 2124, 2130, 2131, 2134, 2136, 2138, 2150, 2152, 2155, 2160, 2164, 2194, 2222, 2565, 3336, 8192.
The two font atlases decompress to 8390656 and 33558528 bytes including row filter bytes.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | red | uint8_t | Red component of one palette color. | 0 = no red; 255 = full red; steps of 1. |
| 0x01 | green | uint8_t | Green component of one palette color. | 0 = no green; 255 = full green; steps of 1. |
| 0x02 | blue | uint8_t | Blue component of one palette color. | 0 = no blue; 255 = full blue; steps of 1. |

Each `PLTE` has 768 data bytes, or 256 entries. There are 16384 palette entries altogether.
Pixels are byte indices into this table. No file has a `tRNS` transparency chunk.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | redBits | uint8_t | Significant red bits before encoding. | 8 in all 66 `sBIT` records. |
| 0x01 | greenBits | uint8_t | Significant green bits before encoding. | 8 in all 66 records. |
| 0x02 | blueBits | uint8_t | Significant blue bits before encoding. | 8 in all 66 records. |

Indexed images have three-byte `SignificantBitsRGB` data; RGBA images have four-byte `SignificantBitsRGBA` data.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | rgb | SignificantBitsRGB | Significant red, green, and blue bits. | `{8,8,8}` in both RGBA images. |
| 0x03 | alphaBits | uint8_t | Significant alpha bits before encoding. | 8 in both RGBA images. |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | keyword | char[8] | Latin-1 text identifying the property. | `Software` in all 64 records; 8 bytes, one distinct value. |
| 0x08 | separator | uint8_t | Terminates the keyword. | Always 0. |
| 0x09 | value | char[22] | Latin-1 software name, ending at the chunk boundary. | `OPTPiX iMageStudio 3.0` in all 64 records; 22 bytes, no terminator or padding, one distinct value. |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | filter | uint8_t | Predictor subtracted from this row's bytes before compression. | Method codes 0 to 4, listed below; one byte per row. |
| 0x01 | bytes | uint8_t[rowBytes] | Filtered pixel bytes; add the predictor modulo 256 to reconstruct each byte. | 0 to 255; `rowBytes = widthBE * channels`, giving 48, 4096, or 8192 bytes. |

| Value | Meaning | Records |
|---|---|---|
| 0 | None: predictor 0. | 4564 |
| 1 | Sub: predictor is reconstructed byte one pixel to the left. | 411 |
| 2 | Up: predictor is reconstructed byte above. | 238 |
| 3 | Average: floor of the mean of left and above. | 0 |
| 4 | Paeth: choose left, above, or upper-left closest to `left + above - upperLeft`; ties prefer left, then above. | 4003 |

Unavailable neighbors are zero. Reconstruct rows from top to bottom, and each row from left to right.
RGBA pixels store red, green, blue, then alpha; 0 alpha is transparent and 255 is opaque.
Indexed pixels select their palette color.

## Reading it

1. Walk every chunk and validate its checksum.
2. Read `IHDR` and retain the palette when present.
3. Join `IDAT` bytes before decompression; an individual chunk need not end at a compression boundary.
4. Reconstruct rows with the filter rules above, then expand palette indices if needed.

This complete example validates chunks and expands the compressed stream into filtered rows.
Pass a DAT path on the command line.

```python
import struct
import sys
import zlib
from pathlib import Path

data = Path(sys.argv[1]).read_bytes()
assert data[:8] == b"\x89PNG\r\n\x1a\n"
at, packed = 8, bytearray()
while at < len(data):
    size, kind = struct.unpack_from(">I4s", data, at)
    body = data[at + 8:at + 8 + size]
    crc, = struct.unpack_from(">I", data, at + 8 + size)
    assert zlib.crc32(kind + body) == crc
    if kind == b"IHDR":
        w, h, depth, color, cm, fm, interlace = struct.unpack(">IIBBBBB", body)
    if kind == b"IDAT":
        packed.extend(body)
    at += size + 12
    if kind == b"IEND":
        break
assert at == len(data)
assert depth == 8 and color in (3, 6) and (cm, fm, interlace) == (0, 0, 0)
row_bytes = w * (1 if color == 3 else 4)
rows = zlib.decompress(packed)
assert len(rows) == h * (row_bytes + 1)
assert all(rows[y * (row_bytes + 1)] <= 4 for y in range(h))
print(w, h, color, len(rows))
```

## Not known yet

Search-result messages attach the sender’s face portrait. The file number is 5542 + 8 × (race number − 1) + face number, with face numbers 0–7. The eight groups are Hume male, Hume female, Elvaan male, Elvaan female, Tarutaru male, Tarutaru female, Mithra and Galka. All 64 files belong to this formula.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x1011D060` | Binds the selected font atlas for text drawing and loads it on first use. |
| `0x1011DCA0` | Selects font file 39543 or 39544, creates the matching texture, and requests the upload. |
| `0x1011DBF0` | Reads the selected font DAT and passes its bytes to Direct3D's in-memory image loader. |
| `0x102555A0` | Builds the runtime texture payload from decoded pixels and palette colors. |
| `0x10255080` | Loads the image and creates its icon object. |
| `0x10255690` | Draws a rectangle from the decoded icon. |
| `0x10255150` | Loads a PNG from a supplied buffer or named file. |
| `0x102551F0` | Reads PNG header, palette, and image rows from a file through libpng. |
| `0x102557D0` | Reads PNG header, palette, transparency, and image rows from memory through libpng. |
| `0x102554B0` | Reads the PNG signature. |
| `0x102557A0` | Copies bytes from memory and advances the input cursor. |
| `0x10254F60` | Forwards a PNG read to the configured input callback. |

The font-file route uses Direct3D's decoder.
The general PNG readers use libpng and can load both named files and supplied memory.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 5542–5605 (64 files) | `ROM/172/90.DAT` to `ROM/173/25.DAT` | 2798 to 3117 |
| 39543–39544 (2 files) | `ROM/272/120.DAT` to `ROM/272/121.DAT` | 2177469 to 2636122 |
<!-- xidats:generated:end files -->
