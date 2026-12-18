# `Chunk_20`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `49131` files, ids `0..109399` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 49131 / seen-unexplained 0` |
| **Readers** | `0x1001D800`<br>`0x1001D8E0`<br>`0x1001D940` |
<!-- xidats:generated:end info -->

## Description

Type 0x20 entries provide resource keys and image data to the September client's texture path. Function `0x1001D800` checks the variant bits and looks up or creates texture state. Function `0x1001D8E0` passes the key, variant, and selection flag to `0x1001D940`, which copies the key and dimensions, chooses the image layout, and selects a pixel-data pointer.

The catalogue contains 49,131 DAT files with at least one type-0x20 entry. Their reachability is unknown, so the screens and load timing for these assets are unverified.

## Layout

| Prefix measurement | Bytes |
|---|---|
| **header-size** | 61 |

```cpp
#pragma pack(push, 1)
struct Chunk20TexturePrefix {
    uint8_t variant_flags;          // payload +0x00
    char resource_group[8];         // payload +0x01
    char resource_name[8];          // payload +0x09
    uint32_t subheader_word;        // payload +0x11
    uint32_t width;                 // payload +0x15
    uint32_t height;                // payload +0x19
    uint8_t opaque_properties[2];   // payload +0x1D
    uint8_t pixel_layout_code;      // payload +0x1F
    uint8_t opaque_byte_0f;         // payload +0x20
    uint8_t opaque_header_tail[20]; // payload +0x21
    uint8_t pixel_storage_code;     // payload +0x35
    uint8_t opaque_storage_tail[3]; // payload +0x36
    uint8_t variant_data_prefix[4]; // payload +0x39
};
#pragma pack(pop)
```

The struct starts at the type-0x20 chunk payload, after the common resource-chunk header. It describes the 61-byte prefix present in the catalogued type-0x20 entries. Bits 4–6 of `variant_flags` select the reader path. The census contains variants 0, 2, and 3; `0x1001D800` reports a version error for variant 0 and continues, while `0x1001D940` shares the raw-image path for variants 0 and 1. No variant-1 entry occurs in the census.

`variant_data_prefix` is a four-byte alternative at payload offset 0x39. For variant 2 it contains a DXT marker, followed by the candidate compressed stream at 0x3D. The client selects that stream only when bit 7 and the marker's runtime support flag permit it. For variant 3, the word at 0x39 is a selector and data starts at 0x3D. For variants 0 and 1, layout-driven data starts at 0x39. With layout 4 or 8, a palette follows the start of data. For storage 0x10, 0x18, and 0x20 respectively, layout 4 uses 0x20, 0x30, and 0x40 palette bytes; layout 8 uses 0x200, 0x300, and 0x400 bytes. Layouts 16, 24, and 32 use no palette. Call the position after the selector (for variant 3) or after the palette (for variants 0 and 1) `R`, the raw image start. With `N = (width & 0xFFFF) * (height & 0xFFFF)`, the raw byte count is:

| Layout | Raw image bytes |
|---|---|
| 4 | `(N + 1) / 2`, integer division |
| 8 | `N` |
| 16 | `2 * N` |
| 24 | `3 * N` |
| 32 | `4 * N` |

For variants 0, 1, and 3, if bit 7 is set, the client checks a four-byte marker at `R + raw image bytes`. An accepted marker and enabled runtime support flag replace the selected pointer with the position four bytes after that marker; otherwise it stays at `R`. Thus the raw image and optional compressed stream are separate regions. Variant 2 checks at payload+0x39 instead. Layouts 16, 24, and 32 are handled by the reader; layout 24 does not occur in the catalogued entries.

## Fields

The values below cover all 118,651 type-0x20 entries in 49,131 files; the generated census table gives the complete per-field counts.

### variant_flags

One byte. `0x1001D800` branches on bits 4–6 and reports a version error for variant 0 before continuing; `0x1001D8E0` passes bits 4–6 and bit 7 to `0x1001D940`. Bit 7 enables conditional DXT selection: variant 2 checks the marker at payload+0x39, while variants 0, 1, and 3 check after the raw image using the layout, palette length, and low-16-bit dimensions. The reader accepts `1TXD` and `3TXD` markers only when their separate runtime support flags are enabled. With bit 7 clear, an unrecognized marker, or its support flag disabled, variants 0, 1, and 3 keep the raw image pointer; variant 2 does not replace the existing pixel pointer. The full census has values 0x81 (51 entries), 0xA1 (112,516), and 0xB1 (6,084), selecting variants 0, 2, and 3 respectively. The low nibble is 1 in all entries; its meaning is unverified. Runtime support-flag values during actual loads are also unverified.

ffximain's texture notes also cover the variants the census does not contain (1 and 4–7): the registration slot `0x1001D800` lets variants 1–3 through quietly, while variant 0 and variants 4–7 print `Bm2 Version Error` and continue (the print goes to a function that does nothing in the retail image). `0x1001D940` reads nothing more for variants 4–7, so such an entry is left with no pixel pointer.

### resource_group

Eight bytes, stored as ASCII with spaces padding shorter names. At `0x1001D940`, the reader compares this part of the key with the eight-byte value `cubemap `, passes the full 16-byte key through `0x10039810` for copying, and stores it in texture state through `0x100398E0`. The `0x1001D800` reader uses the key to find or create the texture entry. When the group is `cubemap `, the reader sets the entry's low three flag bits to 5, which marks a cube texture. ffximain's texture notes follow that value into the upload: a value from 1 to 5 names one face, so the client creates a blank cube texture, loads this chunk's image into face 5 alone (with its own mip chain) and leaves the other five faces blank. The census has 5,358 distinct values; element bytes range from 0x20 to 0x7A. The most common values are `tim     ` (43,794), `data    ` (5,871), and `eff     ` (3,134).

### resource_name

Eight bytes, often space-padded. At `0x1001D940`, the reader passes these bytes with `resource_group` to `0x10039810`, which copies the full 16-byte key; `0x100398E0` stores the key in texture state and `0x1001D800` uses it for lookup. The reader does not branch on the name bytes or convert them to text. The census has 18,727 distinct values, with element bytes from 0x20 to 0x94. The most common values are `gp      ` (2,549), `sword   ` (2,198), and `un      ` (1,226).

### subheader_word

A 32-bit little-endian word. It is 40 in all 118,651 entries. `0x1001D940` advances by a fixed 40 bytes from the start of the 40-byte header after the key; it does not read this word's value, so its meaning is unverified.

### width

A 32-bit little-endian pixel width in pixels. `0x1001D940` reads the low 16 bits and multiplies them by the low 16 bits of `height` to calculate pixel-data offsets. Across the census, values are 2 (190), 8 (18), 16 (375), 32 (14,856), 64 (57,632), 128 (39,184), 256 (4,089), 512 (1,180), and 1024 (1,127); minimum 2 and maximum 1024.

### height

A 32-bit little-endian pixel height in pixels. `0x1001D940` reads the low 16 bits and multiplies them by the low 16 bits of `width` to calculate pixel-data offsets. Across the census, values are 1 (190), 8 (19), 16 (415), 32 (18,862), 64 (75,363), 128 (12,541), 256 (9,065), 512 (1,075), 1024 (1,115), and 2048 (6); minimum 1 and maximum 2048.

### opaque_properties

Two bytes. They are `01 00` in all 118,651 entries. The client never reads these bytes in the listed readers `0x1001D800`, `0x1001D8E0`, or `0x1001D940`, so their meaning is unverified.

### pixel_layout_code

One byte selecting the pixel layout. `0x1001D940` reads it to choose palette length and raw image byte count; layouts 4 and 8 place a palette after the start of data, while layouts 16, 24, and 32 start raw pixels there. For variants 0, 1, and 3 with bit 7 set, the resulting raw byte count locates the optional DXT marker. Census values are 4 (177), 8 (115,000), 16 (128), and 32 (3,346), minimum 4 and maximum 32. Layout 24 is a reader branch but does not occur in these entries.

### opaque_byte_0f

One byte. It is 0 in all 118,651 entries. The client never reads this byte at payload+0x20 in `0x1001D800`, `0x1001D8E0`, or `0x1001D940`. The +0x30 object-member reads in `0x1001D800` and `0x1001D8E0` address `variant_flags` at payload+0, not this byte. Its meaning is unverified.

### opaque_header_tail

Twenty bytes. They are all zero in all 118,651 entries. The client never reads these bytes in `0x1001D800`, `0x1001D8E0`, or `0x1001D940`; their meaning is unverified.

### pixel_storage_code

One byte used by `0x1001D940` with layout 4 or 8 to locate the palette end and raw image start. For storage 0x10, 0x18, and 0x20 respectively, layout 4 uses palette lengths of 0x20, 0x30, and 0x40 bytes, while layout 8 uses 0x200, 0x300, and 0x400 bytes. Census values are 0x10 (374 entries) and 0x20 (118,277); the reader's 0x18 branch is not present in these entries. With layout 8 and storage 0x20, the palette begins at payload+0x3D and raw pixels at payload+0x43D. A successful bit-7 marker lookup can select a later compressed stream instead. On selection, the client replaces its in-memory storage byte with 0x80 for `1TXD` or 0x82 for `3TXD`; it does not change the DAT byte.

### opaque_storage_tail

Three bytes. They are all zero in all 118,651 entries. The client never reads these bytes in `0x1001D800`, `0x1001D8E0`, or `0x1001D940`; their meaning is unverified.

### variant_data_prefix

Four bytes. `0x1001D940` treats them according to the variant passed by `0x1001D8E0`. For variant 2, it checks this word for `1TXD` or `3TXD` when bit 7 is set, and selects the following stream only when the matching runtime support flag is enabled. The census contains byte sequences `31 54 58 44` (374 entries) and `33 54 58 44` (112,141 entries); other marker values are not accepted. For variant 3, the first byte's low nibble updates texture mode; the higher selector bits' meaning is unverified. For variants 0 and 1, layout-driven palette or raw data starts at this offset. For variants 0, 1, and 3, a DXT marker is separate from this prefix and follows the raw image when present. The complete set of 15 byte patterns and their counts is listed in the generated census table.

The marker comparison uses a table of five four-byte tags, `1TXD` through `5TXD` (indexes 0 to 4). Only index 0 (`1TXD`, accepted when the device supports DXT1) and index 2 (`3TXD`, accepted with DXT3 support) can match; indexes 1, 3 and 4 are never accepted. On a match the client sets its in-memory storage byte to `0x80` plus the index. The texture-creation code has a format table for all five DXT codes, but only DXT1 and DXT3 can be reached (ffximain texture notes).

ffximain calls the variant-3 low nibble the texture's "kind" and shows how texture creation uses it to choose between an uncompressed texture and a DXT-compressed one:

- kind 9 is never compressed;
- otherwise, data that is already DXT-compressed (see [Reading / Unpacking](#reading--unpacking)) is always created compressed;
- kind 10 stays uncompressed while client registry value `0019` is nonzero;
- kind 0 is always compressed;
- any other kind stays uncompressed when it is not greater than registry value `0018`.

Both registry values default to 1, so with default settings kinds 1, 9 and 10 stay uncompressed and every other kind is compressed by the client at load time.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`49,131` of `49,131` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk20TexturePrefix` | once per type-0x20 chunk payload | 118,651 | 49,131 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `variant_flags` | `uint8_t` | +0x00 | small set (3 values) | `129 (0x81)` ×51, `161 (0xA1)` ×112,516, `177 (0xB1)` ×6,084; bits set: 0, 4, 5, 7 (always set: 0, 7) |
| `resource_group` | `char[8]` | +0x01 | widely variable | 5,358 distinct; element values 32 (0x20) .. 122 (0x7A); most common `"tim     "` ×43,794, `"data    "` ×5,871, `"eff     "` ×3,134 |
| `resource_name` | `char[8]` | +0x09 | widely variable | 18,727 distinct; element values 32 (0x20) .. 148 (0x94); most common `"gp      "` ×2,549, `"sword   "` ×2,198, `"un      "` ×1,226 |
| `subheader_word` | `uint32_t` | +0x11 | constant | `40 (0x28)` |
| `width` | `uint32_t` | +0x15 | small set (9 values) | `2` ×190, `8` ×18, `16 (0x10)` ×375, `32 (0x20)` ×14,856, `64 (0x40)` ×57,632, `128 (0x80)` ×39,184, `256 (0x100)` ×4,089, `512 (0x200)` ×1,180, `1024 (0x400)` ×1,127; every value a power of two |
| `height` | `uint32_t` | +0x19 | small set (10 values) | `1` ×190, `8` ×19, `16 (0x10)` ×415, `32 (0x20)` ×18,862, `64 (0x40)` ×75,363, `128 (0x80)` ×12,541, `256 (0x100)` ×9,065, `512 (0x200)` ×1,075, `1024 (0x400)` ×1,115, `2048 (0x800)` ×6; every value a power of two |
| `opaque_properties` | `uint8_t[2]` | +0x1D | constant | `0100` |
| `pixel_layout_code` | `uint8_t` | +0x1F | small set (4 values) | `4` ×177, `8` ×115,000, `16 (0x10)` ×128, `32 (0x20)` ×3,346; every value a power of two |
| `opaque_byte_0f` | `uint8_t` | +0x20 | always zero | `0` |
| `opaque_header_tail` | `uint8_t[20]` | +0x21 | always zero | all 20 bytes are 0 |
| `pixel_storage_code` | `uint8_t` | +0x35 | small set (2 values) | `16 (0x10)` ×374, `32 (0x20)` ×118,277; every value a power of two |
| `opaque_storage_tail` | `uint8_t[3]` | +0x36 | always zero | all 3 bytes are 0 |
| `variant_data_prefix` | `uint8_t[4]` | +0x39 | small set (15 values) | `00000000` ×42, `00000080` ×10, `000000FF` ×6, `01000000` ×5,056, `02000000` ×245, `020102FF` ×6, `03000000` ×3, `040404FF` ×6, `09000000` ×539, `090909FF` ×6, `0A000000` ×209, `0A0D1180` ×4, `22252A80` ×4, `31545844` ×374, `33545844` ×112,141 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `variant_flags` | `Chunk20TexturePrefix` | `0x1001D800` (+0x10 from the chunk start at 0x1001D8AC) |
| `resource_group` | `Chunk20TexturePrefix` | `0x1001D940` (+0x1 at 0x1001DB87, 0x1001DB93) |
| `resource_name` | `Chunk20TexturePrefix` | none |
| `subheader_word` | `Chunk20TexturePrefix` | none |
| `width` | `Chunk20TexturePrefix` | none |
| `height` | `Chunk20TexturePrefix` | `0x1001D940` (+0x29 from the chunk start at 0x1001DA74, 0x1001DAAC) |
| `opaque_properties` | `Chunk20TexturePrefix` | none |
| `pixel_layout_code` | `Chunk20TexturePrefix` | none |
| `opaque_byte_0f` | `Chunk20TexturePrefix` | `0x1001D800` (+0x30 from the chunk start at 0x1001D807, 0x1001D825, 0x1001D837); `0x1001D8E0` (+0x20 at 0x1001D8FD, 0x1001D90D); `0x1001D8E0` (+0x30 from the chunk start at 0x1001D91F) |
| `opaque_header_tail` | `Chunk20TexturePrefix` | none |
| `pixel_storage_code` | `Chunk20TexturePrefix` | none |
| `opaque_storage_tail` | `Chunk20TexturePrefix` | none |
| `variant_data_prefix` | `Chunk20TexturePrefix` | none |

Readers decoded: `0x1001D800`, `0x1001D8E0`, `0x1001D940`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Walk the surrounding file as resource chunks using the 16-byte container header described in [ResourceContainer](../Basics/ResourceContainer.md). For each chunk whose type is 0x20, its payload begins with `variant_flags`, the two eight-byte key parts, and the 40-byte image header. Variants 0 and 1 use the layout-driven raw-image path; variant 2 checks the marker at payload+0x39; variant 3 skips its selector and then uses the raw-image path. Apply the bit-7 selection rule to the relevant path. In variant 2 a rejected or disabled marker does not initialize a new pixel pointer. In variants 0, 1, and 3 the raw image pointer is installed first and remains the fallback. The readers do not decrypt or decompress these data; downstream GPU decoding is unverified.

ffximain's texture notes describe what the upload code (`0x10039E50`) does with the selected data:

- **Pre-compressed stream.** When the storage byte has bit 7 set (a marker was accepted), the client also tests the first dword at the selected pointer, that is, the dword right after the marker. Only when that dword is nonzero does it treat the entry as pre-compressed DXT data and hand the stream to Direct3D without a CPU decode. If that dword is 0, the entry is decoded as raw pixels like an entry with no marker.
- **Raw image.** The client decodes raw images into a temporary texture: A1R5G5B5 for storage 0x10, R8G8B8 for 0x18 and A8R8G8B8 for 0x20. Rows are stored bottom-up: the first stored row is the bottom row of the image.
- **4-bit pixels.** Each byte holds two palette indexes, high nibble first.
- **Palette entries.** Their width follows the storage code: 4 bytes per entry for storage 0x18 and 0x20, 2 bytes for 0x10. For storage 0x18 this does not match the palette length above, which allows 3 bytes per entry (0x30 or 0x300 bytes); no census entry uses storage 0x18.
- **16-bit pixels** converted to a 32-bit target keep blue and green from their 5-bit fields, but red comes from the top bit of the word only.
- **24-bit pixels** converted to 32 bits get alpha 0x80.

The C# example scans `ROM/0/0.DAT`. `StoredOffset` and `SelectedOffset` are relative to the payload. `StoredOffset` marks the raw image start for variants 0, 1, and 3, or the candidate stream after the variant-2 marker. `StoredTail` runs from that offset to the end of the chunk. `SelectedData` starts at the client-selected pointer; it is null for variant 2 when no pointer is selected. The two support flags are explicit inputs because the file does not determine their runtime values. The example enables both for illustration. It checks file bounds and integer overflow; a marker that does not fit inside the chunk is treated as absent.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;
using System.Text;

static List<Texture20> ReadChunk20(byte[] file, bool supportsDxt1, bool supportsDxt3)
{
    string? SupportedMarker(ReadOnlySpan<byte> bytes)
    {
        if (bytes.Length < 4) return null;
        return BinaryPrimitives.ReadUInt32LittleEndian(bytes) switch
        {
            0x44585431 when supportsDxt1 => "1TXD",
            0x44585433 when supportsDxt3 => "3TXD",
            _ => null
        };
    }

    var found = new List<Texture20>();
    int pos = 0;
    while (pos < file.Length)
    {
        if (file.Length - pos < 16) throw new InvalidDataException("short chunk header");
        uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(pos + 4, 4));
        int size = checked((int)(((word >> 7) & 0x7FFFF) * 16));
        if (size < 16 || size > file.Length - pos) throw new InvalidDataException("bad chunk size");
        if ((word & 0x7F) == 0x20)
        {
            ReadOnlySpan<byte> p = file.AsSpan(pos + 16, size - 16);
            if (p.Length < 61) throw new InvalidDataException("short type-0x20 payload");
            byte flags = p[0];
            int variant = (flags >> 4) & 7;
            uint width = BinaryPrimitives.ReadUInt32LittleEndian(p.Slice(21, 4));
            uint height = BinaryPrimitives.ReadUInt32LittleEndian(p.Slice(25, 4));
            int paletteLength = 0;
            int dataOffset = 57;
            int paletteOffset = 57;
            int storedOffset = 57;
            int? selectedOffset = null;
            string? selectedMarker = null;
            if (variant == 2)
            {
                // The marker occupies the four bytes before its candidate stream.
                storedOffset = 61;
                if ((flags & 0x80) != 0)
                    selectedMarker = SupportedMarker(p.Slice(57, 4));
                if (selectedMarker != null) selectedOffset = storedOffset;
            }
            else if (variant == 0 || variant == 1 || variant == 3)
            {
                // Variant 3 skips its selector; variants 0 and 1 begin data here.
                if (variant == 3) dataOffset += 4;
                paletteOffset = dataOffset;
                int layout = p[31];
                int storage = p[53];
                paletteLength = layout switch
                {
                    4 => storage switch
                    {
                        0x10 => 0x20,
                        0x18 => 0x30,
                        0x20 => 0x40,
                        _ => throw new NotSupportedException("unverified palette storage")
                    },
                    8 => storage switch
                    {
                        0x10 => 0x200,
                        0x18 => 0x300,
                        0x20 => 0x400,
                        _ => throw new NotSupportedException("unverified palette storage")
                    },
                    16 or 24 or 32 => 0,
                    _ => throw new NotSupportedException("unverified pixel layout")
                };
                storedOffset = dataOffset + paletteLength;
                // The client reads only the low 16 bits of each dimension.
                long pixels = (long)(width & 0xFFFF) * (height & 0xFFFF);
                int rawLength = checked((int)(layout == 4 ? (pixels + 1) / 2
                                                         : pixels * (layout / 8)));
                if (storedOffset > p.Length || rawLength > p.Length - storedOffset)
                    throw new InvalidDataException("short palette or raw image");
                selectedOffset = storedOffset;
                int rawEnd = storedOffset + rawLength;
                if ((flags & 0x80) != 0)
                    selectedMarker = SupportedMarker(p[rawEnd..]);
                if (selectedMarker != null) selectedOffset = rawEnd + 4;
            }
            else throw new NotSupportedException("unverified variant");

            found.Add(new Texture20(flags,
                Encoding.ASCII.GetString(p.Slice(1, 8)).TrimEnd(' '),
                Encoding.ASCII.GetString(p.Slice(9, 8)).TrimEnd(' '),
                width, height, p.Slice(paletteOffset, paletteLength).ToArray(),
                storedOffset, p[storedOffset..].ToArray(), selectedOffset,
                selectedOffset is int at ? p[at..].ToArray() : null,
                selectedMarker));
        }
        pos += size;
    }
    return found;
}

var textures = ReadChunk20(File.ReadAllBytes("ROM/0/0.DAT"),
                          supportsDxt1: true, supportsDxt3: true);

record Texture20(byte Flags, string Group, string Name, uint Width, uint Height,
                 byte[] Palette, int StoredOffset, byte[] StoredTail,
                 int? SelectedOffset, byte[]? SelectedData, string? SelectedMarker);
```

In `ROM/0/0.DAT`, the type-0x20 chunk at 0x4A4A0 has flags 0xB1, layout 8, storage 0x20, and dimensions 32x32. Its palette is the half-open range [payload+0x3D, payload+0x43D), followed by 1024 raw image bytes. The chunk has only three zero padding bytes after the raw image at payload+0x83D, so there is no complete alternate marker and the client selects payload+0x43D. Its palette is 1024 bytes and its stored tail is 1027 bytes. If an otherwise equivalent, sufficiently long chunk instead has `1TXD` at payload+0x83D and runtime DXT1 support is enabled, the client selects payload+0x841. Disabling that support flag, clearing bit 7, or using an unaccepted marker keeps the selection at payload+0x43D.

## Readers

<!-- xidats:generated:begin readers -->
- `0x1001D800`
- `0x1001D8E0`
- `0x1001D940`
<!-- xidats:generated:end readers -->

- `0x1001D800` looks up texture state by the 16-byte resource key and creates and registers a texture entry when no entry exists.
- `0x1001D8E0` stores the caller's context, adjusts a context flag for the resource, then forwards the key, bit 7, and bits 4–6 of the flag byte to `0x1001D940`.
- `0x1001D940` reads dimensions and chooses the variant path. It locates palettes and raw images, checks conditional DXT markers against runtime support flags, and selects the corresponding data pointer.

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/textures.md` (variants 4–7, the marker table, texture kinds, cube textures, pre-compressed streams and raw-image decode).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 1 | `ROM/0/1.DAT` | 3753968 | unknown |
| 2 | `ROM/0/2.DAT` | 339696 | unknown |
| 13 | `ROM/0/13.DAT` | 16464 | unknown |
| 14 | `ROM/0/14.DAT` | 10880 | unknown |
| 15 | `ROM/0/15.DAT` | 10880 | unknown |
| 16 | `ROM/0/16.DAT` | 10880 | unknown |
| 17 | `ROM/0/17.DAT` | 10880 | unknown |
| 18 | `ROM/0/18.DAT` | 10880 | unknown |
| 19 | `ROM/0/19.DAT` | 10880 | unknown |
| 20 | `ROM/0/20.DAT` | 10880 | unknown |
| 21 | `ROM/0/21.DAT` | 10880 | unknown |
| 78 | `ROM/118/111.DAT` | 4060608 | unknown |
| 79 | `ROM/118/112.DAT` | 416016 | unknown |
| 92 | `ROM/216/123.DAT` | 94160 | unknown |
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 359 | `ROM/1/48.DAT` | 829456 | unknown |
| 360 | `ROM/1/49.DAT` | 739072 | unknown |
| 361 | `ROM/1/50.DAT` | 933280 | unknown |
| 362 | `ROM/1/51.DAT` | 1402336 | unknown |
| 363 | `ROM/1/52.DAT` | 730304 | unknown |
| 364 | `ROM/1/53.DAT` | 1390288 | unknown |
| 365 | `ROM/1/54.DAT` | 1384576 | unknown |
| 366 | `ROM/1/55.DAT` | 1375664 | unknown |
| 367 | `ROM/1/56.DAT` | 908432 | unknown |
| 368 | `ROM/1/57.DAT` | 1140640 | unknown |
| 369 | `ROM/1/58.DAT` | 1097312 | unknown |
| 370 | `ROM/1/59.DAT` | 994416 | unknown |
| 371 | `ROM/1/60.DAT` | 883072 | unknown |
| 372 | `ROM/0/40.DAT` | 1299696 | unknown |
| 373 | `ROM/0/40.DAT` | 1299696 | unknown |
| 374 | `ROM/1/61.DAT` | 1561040 | unknown |
| 375 | `ROM/1/62.DAT` | 1417504 | unknown |
| 376 | `ROM/1/63.DAT` | 1347328 | unknown |
| 377 | `ROM/1/64.DAT` | 1398800 | unknown |
| 378 | `ROM/1/65.DAT` | 1319632 | unknown |
| 379 | `ROM/1/66.DAT` | 1298640 | unknown |
| 380 | `ROM/1/67.DAT` | 1313712 | unknown |
| 381 | `ROM/1/68.DAT` | 1450608 | unknown |
| 382 | `ROM/1/69.DAT` | 1451728 | unknown |
| 383 | `ROM/1/70.DAT` | 1506016 | unknown |
| 384 | `ROM/1/71.DAT` | 1386160 | unknown |
| 385 | `ROM/1/72.DAT` | 1239360 | unknown |
| 386 | `ROM/1/73.DAT` | 1290592 | unknown |
| 387 | `ROM/1/74.DAT` | 1256944 | unknown |
| 388 | `ROM/1/23.DAT` | 1002272 | unknown |
| 389 | `ROM/1/45.DAT` | 696896 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |

49081 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
