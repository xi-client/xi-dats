# Status descriptions and icons

## What it is

Status records supply the help text and icons for beneficial and harmful effects.
The status menu requests individual records by effect number as it draws the player or party status list.
Each language has a normal icon file and a compact icon file.
Descriptions use a single [DMsg](DMsg.md) row embedded beside the icon.

## Layout

The file is a sequence of 0x1800-byte records with no file header. All numeric fields are little-endian.
Only the first 0x1FC bytes are rotated. Bytes at offsets 2, 11 and 12 select the rotation and stay unchanged.
Let k = abs(popcount(byte[2]) − popcount(byte[11]) + popcount(byte[12])) % 5.
Decode modes 0–4 by rotating left 1, right 1, left 2, right 2 or left 3 bits, respectively.
Popcount means the number of set bits in a byte.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct StatusRecord {
    uint16_t recordId;         // +0x000
    uint8_t canCancel;         // +0x002
    uint8_t expiryMarker;      // +0x003
    uint16_t fieldCount;       // +0x004
    uint16_t padding06;        // +0x006
    uint32_t textOffset;       // +0x008, relative to record +4
    uint32_t fieldType;        // +0x00C
    uint16_t textKind;         // +0x010
    uint8_t padding12[26];     // +0x012
    char description[0x254];   // +0x02C
    uint32_t iconLength;       // +0x280
    uint8_t imageAndPadding[0x157B]; // +0x284
    uint8_t marker;            // +0x17FF
};
struct IconHeader {
    uint8_t format; // +0x00
    char name[16]; // +0x01
    uint32_t headerSize; // +0x11
    uint32_t width; // +0x15
    uint32_t height; // +0x19
    uint16_t planes; // +0x1D
    uint16_t bitCount; // +0x1F
    uint32_t compression; // +0x21
    uint32_t imageSize; // +0x25
    uint32_t xPixelsPerMeter; // +0x29
    uint32_t yPixelsPerMeter; // +0x2D
    uint32_t colorsUsed; // +0x31
    uint32_t outputFormat; // +0x35
};
#pragma pack(pop)
```

Read iconLength bytes from +0x284 as IconHeader, optional palette and pixel data. Zero bytes follow to the final marker.

## Fields

Values cover 5,120 records in eight files; each file contains 640 records.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x000 | `recordId` | `uint16_t` | Stored effect-number metadata. Lookup selects the record by position and displays that record’s icon and text; this word does not redirect the lookup. | 0 to 639; step 1; 638 distinct values. |
| 0x002 | `canCancel` | `uint8_t` | Nonzero allows cancellation from the status menu. | 0 = cannot cancel (2,884 records); 1 = can cancel (2,236). The client accepts every nonzero byte as can cancel. |
| 0x003 | `expiryMarker` | `uint8_t` | 255 hides countdown and imminent-expiry highlighting; other values allow both. | 0 (2,288), 1 (4), 255 (2,828); every value except 255 permits countdown and expiry highlight. |
| 0x004 | `fieldCount` | `uint16_t` | Number of packed text fields. | 1. |
| 0x006 | `padding06` | `uint16_t` | Padding | always 0 |
| 0x008 | `textOffset` | `uint32_t` | Text payload offset relative to record +4; payload begins at record +0x10. | 12 bytes. |
| 0x00C | `fieldType` | `uint32_t` | 0 selects a text payload; other values produce no text through this accessor. | 0 in all 5,120 records. |
| 0x010 | `textKind` | `uint16_t` | 1 selects text after the 28-byte payload header; other values produce no text through this accessor. | 1 in all 5,120 records. |
| 0x012 | `padding12` | `uint8_t[26]` | Padding | always 0 |
| 0x02C | `description` | `char[596]` | NUL-terminated Shift-JIS game text; zero-filled after its terminator. | 0 to 155 bytes before NUL; step 1; 145 distinct values. 2,061 distinct byte strings. |
| 0x280 | `iconLength` | `uint32_t` | Number of icon image bytes, excluding subsequent zero-fill. | 1081, 1337, 2105, 4153 bytes. |
| 0x284 | `imageAndPadding` | `uint8_t[5499]` | Icon image followed by zero-fill. | IconHeader, optional palette, width × height pixels; remaining bytes always 0. |
| 0x17FF | `marker` | `uint8_t` | End marker. | 255. |

canCancel values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Cannot cancel | 2,884 |
| 1 | Can cancel | 2,236 |

expiryMarker values:

| Value | Meaning | Records |
|---|---|---|
| 0 | Show countdown and expiry highlight | 2,288 |
| 1 | Show countdown and expiry highlight | 4 |
| 255 | Hide countdown and expiry highlight | 2,828 |

In every file, indices 233 and 234 store IDs 248 and 249. Japanese and English files also store ID 614 at index 613.
Other records store their own index as recordId.

### IconHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `format` | `uint8_t` | Low nibble stored; bits 4–6 select the texture path; bit 7 enables compression-tag lookup. | 145 = 0x01 + 0x10 + 0x80 in all 5,120 images; selector and flag bits below. |
| 0x01 | `name` | `char[16]` | 16-byte texture-cache key, padded with spaces; not a NUL-terminated filename. | 401 distinct 16-byte keys; space-padded ASCII. |
| 0x11 | `headerSize` | `uint32_t` | Size of the bitmap-style header after the key. | 40. |
| 0x15 | `width` | `uint32_t` | Image width. | 16, 32 pixels. |
| 0x19 | `height` | `uint32_t` | Image height. | 16, 32 pixels. |
| 0x1D | `planes` | `uint16_t` | Bitmap plane count. | 1. |
| 0x1F | `bitCount` | `uint16_t` | Bits per source pixel; 8 uses palette indices and 32 stores direct color. | 8 and 32 in the files; accepted depths and counts below. |
| 0x21 | `compression` | `uint32_t` | Bitmap compression word. | 0. |
| 0x25 | `imageSize` | `uint32_t` | Bitmap image-size metadata; always 0 here. The client never reads this word; image dimensions, color depth and output format determine the texture. | 0. |
| 0x29 | `xPixelsPerMeter` | `uint32_t` | Bitmap horizontal print-density metadata; always 0 here. The client never reads this word; image dimensions, color depth and output format determine the texture. | 0. |
| 0x2D | `yPixelsPerMeter` | `uint32_t` | Bitmap vertical print-density metadata; always 0 here. The client never reads this word; image dimensions, color depth and output format determine the texture. | 0. |
| 0x31 | `colorsUsed` | `uint32_t` | Bitmap palette-count metadata; always 0 here. The client never reads this word; image dimensions, color depth and output format determine the texture. | 0. |
| 0x35 | `outputFormat` | `uint32_t` | Output color depth; also sets palette entry size. | 32 in every image; accepted palette depths and counts below. |

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Excluded from icon texture selection. The client uses bits 4–6 for the mode and bit 7 for the optional compression path; these low bits do not choose a texture format. | 5,120 |
| 4 | `0x10` | Contributes 1 to the texture-path selector | 5,120 |
| 5 | `0x20` | Contributes 2 to the texture-path selector | 0 |
| 6 | `0x40` | Contributes 4 to the texture-path selector | 0 |
| 7 | `0x80` | Enable compression-tag lookup; selector 2 requires this bit | 5,120 |
| 1–3 | `0x0E` | Excluded from icon texture selection. The client uses bits 4–6 for the mode and bit 7 for the optional compression path; these low bits do not choose a texture format. | 0 |

For example, `145 = 0x01 + 0x10 + 0x80`: stored bit 0, selector 1, and compression-tag lookup enabled.

**format bits 4–6: texture-path selector**

| Value | Meaning | Records |
|---|---|---|
| `0` | Bitmap pixels and optional palette | 0 |
| `1` | Bitmap pixels and optional palette, same as selector 0 | 5,120 |
| `2` | Explicit compression tag before the pixels | 0 |
| `3` | Read the low nibble of a four-byte prefix as the texture kind, then bitmap pixels and optional palette | 0 |
| `4` | No effect after copying image metadata | 0 |
| `5` | No effect after copying image metadata | 0 |
| `6` | No effect after copying image metadata | 0 |
| `7` | No effect after copying image metadata | 0 |

**bitCount: source pixel depth**

| Value | Meaning | Records |
|---|---|---|
| `4` | Two palette indices per byte; 16 palette entries | 0 |
| `8` | One palette index per byte; 256 palette entries | 858 |
| `16` | Two-byte direct-color pixels | 0 |
| `24` | Three-byte direct-color pixels | 0 |
| `32` | Four-byte direct-color pixels | 4,262 |

**outputFormat: palette or output color depth**

| Value | Meaning | Records |
|---|---|---|
| `16` | Two bytes per palette entry; 16-bit output | 0 |
| `24` | Three bytes per palette entry; 24-bit output | 0 |
| `32` | Four bytes per palette entry; 32-bit output | 5,120 |

Palette entries follow the 57-byte icon header for 8-bit images: 256 entries of four bytes each.
Pixel bytes follow the palette, or immediately follow the header for 32-bit images.
Image length equals 57 + palette bytes + width × height × bitsPerPixel / 8 in every image.
The last bitmap word is output color depth, rather than a count of important colors.
Palette and direct-color bytes range from 0 to 255 in the files. Each palette entry occupies four bytes.

### Language files

| Language | Normal icons | Compact icons |
|---|---|---|
| Japanese | 12 | 39556 |
| English | 87 | 39557 |
| German | 55823 | 39558 |
| French | 56243 | 39559 |

## Reading it

1. Split the file into 0x1800-byte records.
2. Derive the rotation from the three unchanged selector bytes.
3. Decode the first 508 bytes, excluding those three bytes.
4. Resolve the text directory from record +4.
5. Read iconLength and the bitmap-style image at +0x284.

```python
import struct
from pathlib import Path

def read_status(path):
    data = Path(path).read_bytes()
    assert len(data) % 0x1800 == 0
    for offset in range(0, len(data), 0x1800):
        row = bytearray(data[offset:offset + 0x1800])
        mode = abs(row[2].bit_count() - row[11].bit_count()
                   + row[12].bit_count()) % 5
        shift = (1, 7, 2, 6, 3)[mode]
        for i in range(0x1FC):
            if i not in (2, 11, 12):
                row[i] = ((row[i] << shift) | (row[i] >> (8-shift))) & 255
        status_id, cancel, expiry = struct.unpack_from('<HBB', row)
        count = struct.unpack_from('<H', row, 4)[0]
        relative, field_type = struct.unpack_from('<II', row, 8)
        assert count == 1 and field_type == 0
        start = 4 + relative + 0x1C
        end = row.index(0, start, 0x280)
        length = struct.unpack_from('<I', row, 0x280)[0]
        yield status_id, cancel, expiry, bytes(row[start:end]), bytes(row[0x284:0x284+length])

if __name__ == '__main__':
    import sys
    for status_id, cancel, expiry, text, image in read_status(sys.argv[1]):
        print(status_id, cancel, expiry, text.decode('cp932', errors='replace'), len(image))
```

## Not known yet

The status number selects its record by position; the stored ID is not a lookup key. Every language stores 248/249 at positions 233/234. Japanese/English also store 614 at position 613. The client still displays the icon and text belonging to the selected position.
Expiry markers 0 and 1 behave the same. Only 255 disables the countdown. Marker 1 occurs only on Stoneskin in the German/French copies; it does not give Stoneskin a different timer rule.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x102288E0` | Selects localized resource 58 for normal status records. |
| `0x10228990` | Selects the localized status file for the requested resource group. |
| `0x1022A020` | Selects normal or compact status resources for target status display. |
| `0x10229650` | Selects the status-resource group for the player status menu. |
| `0x102289C0` | Reads 0x1800 bytes at recordIndex × 0x1800 and starts icon setup. |
| `0x10228850` | Decodes 508 bytes, publishes the text row and creates the icon. |
| `0x1021FF80` | Applies the selector-controlled byte rotation. |
| `0x10228800` | Returns the canCancel byte. |
| `0x10228810` | Returns the expiry marker. |
| `0x10228830` | Returns field 0 of the embedded text row. |
| `0x10258C20` | Reads the field count, directory entry and text-payload kind. |
| `0x10229680` | Copies cancellation state and draws the status icon with expiry highlighting. |
| `0x102295C0` | Tests cancellation state before requesting status cancellation. |
| `0x10229790` | Uses expiryMarker to control countdown display. |
| `0x10026890` | Creates the image texture. |
| `0x1001D940` | Reads bitmap dimensions, source depth, output format and pixel/palette addresses. |

## Sources

[xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This page takes its entry layout and
field values from it:

- [`crates/dats/src/formats/status_info.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/status_info.rs)
- [`crates/dats/src/utils.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/utils.rs)
- [`crates/dats/resources/test/status_infos.DAT`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/resources/test/status_infos.DAT)
