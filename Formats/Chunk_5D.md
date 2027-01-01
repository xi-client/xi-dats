# Height maps (chunk type 0x5D)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 284 files under 287 file IDs, from 39833 to 84734 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 16480 to 2446992 bytes |
| **Chunks** | 6644 |
<!-- xidats:generated:end info -->

## What it is

This chunk stores a byte height grid used to make a normal-map texture for surface lighting.
A normal map records the direction a surface faces, so small bumps can affect lighting without adding mesh vertices.
The client registers the image during resource preparation and converts heights during texture upload.
Its texture key starts with `.bumptex`; ordinary color images use [texture chunks](Chunk_20.md).

## Layout

All integers are little-endian; structures are packed.
Offsets start at the payload after the shared [16-byte resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct HeightMapHeader {           // 32 bytes
    char signature[2];            // +0x00
    int16_t effectDivisor;        // +0x02
    int16_t width;                // +0x04
    int16_t height;               // +0x06
    uint8_t padding[8];           // +0x08
    char storedGroup[8];          // +0x10
    char textureName[8];          // +0x18
};
struct HeightSample {
    uint8_t height;               // +0x00
};
#pragma pack(pop)
```

Exactly `width * height` HeightSample records follow the header at payload 0x20.
Sample `(x,y)` is at `0x20 + y * width + x`; columns advance first.
Every payload ends immediately after those samples, without alignment or other trailing bytes.
The 386,227,264 payload bytes divide into 213,312 header bytes and 386,013,952 sample bytes.

## Fields

Values cover **6,666 chunks in 285 physical DAT files**, including installed paths without a file-ID mapping.
File-ID aliases count once.

### HeightMapHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `signature` | `char[2]` | Going by the values, a bump-map signature. Texture preparation identifies the resource by chunk type, without checking these bytes. | ASCII `bp`, exactly two bytes, no terminator or padding; 1 distinct value (6,666). |
| 0x02 | `effectDivisor` | `int16_t` | Generic countdown divisor if this resource is selected by that command. Normal-map drawing uses width, height, and height samples instead. | 0 (6,666); dimensionless divisor, unused by the normal-map path. |
| 0x04 | `width` | `int16_t` | Number of samples in each row; also supplies the horizontal wrap mask. | 16, 32, 64, 128, 256, 512, 1024 samples, all powers of two. |
| 0x06 | `height` | `int16_t` | Number of rows; supplies the vertical wrap mask together with width. | 16, 32, 64, 128, 256, 512, 1024 rows, all powers of two. |
| 0x08 | `padding` | `uint8_t[8]` | Padding. | Always 0. |
| 0x10 | `storedGroup` | `char[8]` | Going by the values, a bump-map group label. Texture registration replaces it with .bumptex. | ASCII `bump    `, fixed 8 bytes with spaces, no terminator; 1 distinct value (6,666). |
| 0x18 | `textureName` | `char[8]` | Last eight bytes of the texture-registry key. | ASCII, fixed 8 bytes, space padding, no terminator; 3,010 distinct values; byte range 32 to 126. |

Normal-map preparation reads dimensions and samples. It creates the texture key from .bumptex plus textureName, without consulting the saved signature or group label.
The full 16-byte texture key is `.bumptex` followed by `textureName`, including all spaces.

### HeightSample

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `height` | `uint8_t` | Relative surface elevation used for local differences. | 0 to 255, step 1; dimensionless. |

### Height-to-normal conversion

Neighbors wrap at both image edges using the power-of-two width and height.
For the 3-by-3 neighborhood, write `a,b,c` for the previous row, `d,e,f` for the current row, and `g,h,i` for the next row.
The client forms `gx = a + c + 2*(b-h) - i - g` and `gy = g + a + 2*(d-f) - c - i`.
It sets `s = 127 / sqrt(gx*gx + gy*gy + 255*255)`.
The output components are `nx = trunc(gx*s)+128`, `ny = trunc(gy*s)+128`, and `nz = 128-trunc(-255*s)`.
The resulting four bytes are `nz, ny, nx, 0`, corresponding to blue, green, red, alpha in a 32-bit texture.
A flat grid produces `FF 80 80 00`.
The client walks sample rows in stored order; it does not apply the bottom-up row reversal used for ordinary bitmap images.

## Reading it

1. Walk the resource container and select type 0x5D.
2. Read the 32-byte header and exactly `width * height` byte samples.
3. Build the texture key from `.bumptex` and the eight-byte texture name.
4. Use wrapped neighbors to produce normal pixels when a rendered image is needed.

This complete sample reads each height grid and computes its first normal pixel.
It accepts a DAT path on the command line.

```python
import math
import struct
import sys

def normal_at(samples, width, height, x, y):
    def h(dx, dy):
        return samples[((y+dy) & (height-1))*width + ((x+dx) & (width-1))]
    a, b, c = h(-1,-1), h(0,-1), h(1,-1)
    d, f = h(-1,0), h(1,0)
    g, h0, i = h(-1,1), h(0,1), h(1,1)
    gx = a+c+2*(b-h0)-i-g
    gy = g+a+2*(d-f)-c-i
    s = 127 / math.sqrt(gx*gx+gy*gy+65025)
    nx, ny, nz = math.trunc(gx*s)+128, math.trunc(gy*s)+128, 128-math.trunc(-255*s)
    return bytes((nz, ny, nx, 0))

def read_dat(path, emit=print):
    data = open(path, 'rb').read()
    pos = 0
    while pos < len(data):
        word = struct.unpack_from('<I', data, pos+4)[0]
        size = ((word >> 7) & 0x7ffff)*16
        assert size >= 16 and pos+size <= len(data)
        if word & 127 == 0x5d:
            b = data[pos+16:pos+size]
            width, height = struct.unpack_from('<hh', b, 4)
            assert width > 0 and width & (width-1) == 0
            assert height > 0 and height & (height-1) == 0
            assert len(b) == 32+width*height
            samples = b[32:]
            emit((b'.bumptex'+b[24:32], width, height, samples,
                  normal_at(samples, width, height, 0, 0)))
        pos += size
    assert pos == len(data)

if __name__ == '__main__':
    read_dat(sys.argv[1])
```

## Not known yet

Normal-map drawing does not use effectDivisor. Whether the generic countdown command selects a height-map resource remains unproved.
Going by the values, bp and bump identify bump-map data. Texture lookup instead combines the resource tag with the .bumptex prefix.

## Client functions

Addresses identify image SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the height-map resource for type 0x5D. |
| `0x10071EF0` | Copies the resource header and height-map payload. |
| `0x1001DF60` | Registers the texture with dimensions and a pointer to height samples. |
| `0x1001E070` | Forms the `.bumptex` key from the stored name. |
| `0x10039A80` | Creates the texture used for the generated normal pixels. |
| `0x10039E50` | Selects normal-map generation during texture upload. |
| `0x1001E0A0` | Reads the grid and writes one packed normal pixel per sample. |
| `0x1001E000` | Forms the key again and releases the registered normal-map texture. |
| `0x1004E8D0` | Generic effect command 0x1D reads payload 0x02 as its countdown divisor. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 39833 | `ROM3/5/125.DAT` | 1286768 |
| 39835–39879 (45 files) | `ROM3/5/126.DAT` to `ROM4/7/81.DAT` | 646080 to 2304448 |
| 39881–40012 (132 files) | `ROM4/7/82.DAT` to `ROM2/21/92.DAT` | 377216 to 2120416 |
| 40014–40029 (16 files) | `ROM/92/63.DAT` to `ROM/92/73.DAT` | 442800 to 1624224 |
| 40031–40040 (10 files) | `ROM/92/74.DAT` to `ROM2/21/103.DAT` | 983664 to 2261952 |
| 40042–40044 (3 files) | `ROM2/21/104.DAT` to `ROM2/21/106.DAT` | 524384 to 1835488 |
| 40046–40049 (4 files) | `ROM/254/13.DAT` to `ROM/258/114.DAT` | 1458848 to 1672416 |
| 40053 | `ROM/280/3.DAT` | 1048912 |
| 40060–40085 (26 files) | `ROM/373/37.DAT` to `ROM/258/116.DAT` | 847120 to 2446992 |
| 40347–40348 (2 files) | `ROM2/21/112.DAT` to `ROM2/21/113.DAT` | 1032720 to 1524576 |
| 40371–40377 (7 files) | `ROM3/6/38.DAT` to `ROM3/6/44.DAT` | 16480 to 1770624 |
| 40415 | `ROM9/6/119.DAT` | 1529952 |
| 84591 | `ROM/309/11.DAT` | 1673088 |
| 84691–84701 (11 files) | `ROM9/6/117.DAT` to `ROM9/7/65.DAT` | 1016720 to 1697520 |
| 84703–84704 (2 files) | `ROM9/7/5.DAT` to `ROM9/7/6.DAT` | 819728 to 918080 |
| 84707–84713 (7 files) | `ROM9/7/69.DAT` to `ROM/375/124.DAT` | 744480 to 1688272 |
| 84715–84720 (6 files) | `ROM/309/11.DAT` to `ROM/306/55.DAT` | 209568 to 1673088 |
| 84722–84732 (11 files) | `ROM/362/19.DAT` to `ROM/355/48.DAT` | 442800 to 2066112 |
| 84734 | `ROM/378/100.DAT` | 1819392 |
<!-- xidats:generated:end files -->
