# `Chunk_1B`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `4` files, ids `5212..32927` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 4 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

Type `0x1B` holds a bitmap image: a one-byte version and selection field, a
16-byte texture key, a 40-byte bitmap header, and then palette and pixel data.
The resource factory `0x10071360` handles chunk type `0x1B` in its case 27 at
`0x10071475`: it allocates `payloadBytes + 0x6D` bytes through `0x100286B0`
at `0x1007147A`, initializes the object with `0x10071E70` at `0x10071494`,
installs the vtable at `0x1032D8AC` at `0x10071499`, and calls the object's
descriptor loader (slot 7, `0x10071EF0`) at `0x1007195F`. That loader copies
the complete chunk, including its 16-byte header, to object offset `+0x20`,
so the payload starts at object `+0x30`. The same factory builds the same
resource class for chunk type `0x20` at `0x100713E3`.

The post-load reader is slot 8 at `0x1001D800`. It checks the version nibble
of `variantFlags`, looks up or creates a texture entry by the 16-byte
`resourceKey`, binds the entry through `0x1001D8E0`, and forwards the key and
flags to `0x1001D940`. That function reads the bitmap header, computes the
palette and pixel positions, and selects the pixel pointer.

The catalogue lists four files containing a type-`0x1B` chunk, all with
reachability `unknown`, so when the client loads them is not established.
Every such chunk in the catalogue has `variantFlags` `0x01` (variant 0 with
the selection bit clear) and an 8-bit palette image.

## Layout

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `57` |

```cpp
#pragma pack(push, 1)
struct BitmapHeader {
    uint8_t variantFlags;       // +0x00
    char resourceKey[16];       // +0x01
    uint32_t headerSize;        // +0x11
    uint32_t width;             // +0x15
    uint32_t height;            // +0x19
    uint16_t planes;            // +0x1D
    uint16_t bitsPerPixel;      // +0x1F
    uint32_t compression;       // +0x21
    uint32_t imageSize;         // +0x25
    uint32_t xPixelsPerMeter;   // +0x29
    uint32_t yPixelsPerMeter;   // +0x2D
    uint32_t colorsUsed;        // +0x31
    uint32_t outputFormat;      // +0x35
};
#pragma pack(pop)
```

The struct starts at the type-`0x1B` chunk payload, after the common 16-byte
chunk header, and is 57 bytes long with no gaps. Its 40 bytes from `+0x11`
follow the layout of a Windows `BITMAPINFOHEADER`. Palette and pixel bytes
follow immediately at payload `+0x39` (57). Integers are little endian.

## Fields

The generated Census covers all four type-`0x1B` payloads in the catalogue.
Values below describe those four payloads; the header fields are plain
little-endian values.

### variantFlags

One byte at payload `+0x00`. `0x1001D800` reads it at `0x1001D807`, extracts
bits 4-6 with `(byte >> 4) & 7` at `0x1001D80D..0x1001D810`, and switches on
the result at `0x1001D813..0x1001D818`. Variant 0 is sent to the diagnostic
branch at `0x1001D81F`, which calls `0x10017d50` and `0x10017d20` and then
continues; variants above 3 take the same diagnostic route at `0x1001D831`.
`0x1001D8E0` reads the byte at `0x1001D91F` and passes bits 4-6 as the
variant and bit 7 as a separate flag to `0x1001D940` at `0x1001D924..0x1001D931`.
In the census it is `1` in all 4 entries, so bits 4-6 are zero and bit 7 is
clear; the low nibble is not read by `0x1001D800`, `0x1001D8E0` or `0x1001D940`.

### resourceKey

Sixteen bytes at payload `+0x01`. `0x1001D800` passes the address
`payload + 0x01` (formed at `0x1001D80A`) to `0x10039810` at `0x1001D853`,
which copies all 16 bytes; it then calls `0x1003AEA0` at `0x1001D866` with the
manager at `0x1047CB20`, the copied key, the resource pointer, and `0`, to find
an existing texture entry. `0x1003AEA0` compares all 16 key bytes at
`0x1003AED4..0x1003AEE3`. `0x1001D940` receives the same key pointer at
`0x1001D94A`, copies the 16 bytes with `0x10039810` at `0x1001D94F`, stores them
with `0x100398E0` at `0x1001D95F`, and compares the first eight bytes at
`0x1001D968..0x1001D999` with the ASCII bytes `cubemap `; a match clears bit 1
and sets bits 0 and 2 of the runtime texture flag word at
`0x1001D99B..0x1001D9A4`. The census has 4 distinct keys, one per entry:
`flare   flare   `, `celestiatex2    `, `data    spec    ` and
`hon_testteschair`.

### headerSize

A 32-bit little-endian field at payload `+0x11`. `0x1001D940` adds `0x10` to
the key pointer at `0x1001D9A7` so that `eax` points at payload `+0x11`, then
adds `0x28` at `0x1001D9AC` to skip the 40-byte structure; it never reads the
value. The client never reads it in `0x1001D800`, `0x1001D8E0` or
`0x1001D940`. In the census it is `40` in all 4 entries.

### width

A 32-bit little-endian width at payload `+0x15`. `0x1001D940` reads only its
low 16 bits (`mov dx, [eax+4]` at `0x1001D9AF`) and stores them in the runtime
texture record at `+0x24` at `0x1001D9B3`. The variant-0/1 path multiplies
that stored 16-bit width by the stored 16-bit height at `0x1001DAD8..0x1001DAE0`
to find the end of the raw pixels. The upper 16 bits are not read. The census
has 3 distinct values: `32` once, `128` once and `256` twice.

### height

A 32-bit little-endian height at payload `+0x19`. `0x1001D940` reads only its
low 16 bits (`mov cx, [eax+8]` at `0x1001D9B7`) and stores them at runtime
`+0x26` at `0x1001D9BB`. The variant-0/1 path multiplies it by the stored
16-bit width at `0x1001DAD8..0x1001DAE0` to find the end of the raw pixels. The
upper 16 bits are not read. The census has 3 distinct values: `32` once,
`128` once and `256` twice.

### planes

A 16-bit little-endian field at payload `+0x1D`. The client never reads it in
`0x1001D800`, `0x1001D8E0` or `0x1001D940`. In the census it is `1` in all
4 entries.

### bitsPerPixel

A 16-bit little-endian field at payload `+0x1F`. `0x1001D940` reads only its
low byte (`mov dl, [eax+0x0E]` at `0x1001D9BF`), copies it to runtime `+0x28` at
`0x1001D9C2`, and in the variant-0/1 path subtracts 4 and dispatches through
the table at `0x1001DBAC` at `0x1001DA5C..0x1001DA6D`. Values 4, 8, 16, 24 and
32 have handlers; value 8 enters `0x1001DAAC`, which records the palette start
at runtime `+0x1C`, skips the palette selected by `outputFormat`, and computes
the raw end as width times height. The high byte is not read. In the census it
is `8` in all 4 entries.

### compression

A 32-bit little-endian field at payload `+0x21`. The client never reads it in
`0x1001D800`, `0x1001D8E0` or `0x1001D940`. In the census it is `0` in all
4 entries.

### imageSize

A 32-bit little-endian field at payload `+0x25`. The client never reads it in
`0x1001D800`, `0x1001D8E0` or `0x1001D940`. In the census it is `0` in all
4 entries.

### xPixelsPerMeter

A 32-bit little-endian field at payload `+0x29`. The client never reads it in
`0x1001D800`, `0x1001D8E0` or `0x1001D940`. In the census it is `0` in all
4 entries.

### yPixelsPerMeter

A 32-bit little-endian field at payload `+0x2D`. The client never reads it in
`0x1001D800`, `0x1001D8E0` or `0x1001D940`. In the census it is `0` in all
4 entries.

### colorsUsed

A 32-bit little-endian field at payload `+0x31`. The client never reads it in
`0x1001D800`, `0x1001D8E0` or `0x1001D940`; palette length comes from
`bitsPerPixel` and `outputFormat` instead. In the census it is `0` in all
4 entries.

### outputFormat

A 32-bit little-endian field at payload `+0x35`. `0x1001D940` reads only its
low byte (`mov al, [eax+0x24]` at `0x1001D9C5`), copies it to runtime `+0x29`
at `0x1001D9C8`, and in the `bitsPerPixel` 8 handler compares it at
`0x1001DAB2..0x1001DABA`: `0x10` selects `0x200` palette bytes at `0x1001DACE`,
`0x18` selects `0x300` at `0x1001DAC6`, and `0x20` selects `0x400` at
`0x1001DABE`. The upper three bytes are not read. In the census it is `32`
in all 4 entries, so the palette is 1024 bytes.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`4` of `4` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `BitmapHeader` | once per type-0x1B chunk payload | 4 | 4 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `variantFlags` | `uint8_t` | +0x00 | constant | `1` |
| `resourceKey` | `char[16]` | +0x01 | small set (4 values) | `"celestiatex2    "` ×1, `"data    spec    "` ×1, `"flare   flare   "` ×1, `"hon_testteschair"` ×1 |
| `headerSize` | `uint32_t` | +0x11 | constant | `40 (0x28)` |
| `width` | `uint32_t` | +0x15 | small set (3 values) | `32 (0x20)` ×1, `128 (0x80)` ×1, `256 (0x100)` ×2; every value a power of two |
| `height` | `uint32_t` | +0x19 | small set (3 values) | `32 (0x20)` ×1, `128 (0x80)` ×1, `256 (0x100)` ×2; every value a power of two |
| `planes` | `uint16_t` | +0x1D | constant | `1` |
| `bitsPerPixel` | `uint16_t` | +0x1F | constant | `8` |
| `compression` | `uint32_t` | +0x21 | always zero | `0` |
| `imageSize` | `uint32_t` | +0x25 | always zero | `0` |
| `xPixelsPerMeter` | `uint32_t` | +0x29 | always zero | `0` |
| `yPixelsPerMeter` | `uint32_t` | +0x2D | always zero | `0` |
| `colorsUsed` | `uint32_t` | +0x31 | always zero | `0` |
| `outputFormat` | `uint32_t` | +0x35 | constant | `32 (0x20)` |

Relations found in every record:

- `width` equals `height` in every record of `BitmapHeader`.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `variantFlags` | `BitmapHeader` | `0x1001D800` (+0x10 from the chunk start at 0x1001D8AC) |
| `resourceKey` | `BitmapHeader` | `0x1001D940` (+0x1 at 0x1001DB87, 0x1001DB93) |
| `headerSize` | `BitmapHeader` | none |
| `width` | `BitmapHeader` | none |
| `height` | `BitmapHeader` | `0x1001D940` (+0x29 from the chunk start at 0x1001DA74, 0x1001DAAC) |
| `planes` | `BitmapHeader` | none |
| `bitsPerPixel` | `BitmapHeader` | none |
| `compression` | `BitmapHeader` | none |
| `imageSize` | `BitmapHeader` | none |
| `xPixelsPerMeter` | `BitmapHeader` | `0x1001D940` (+0x29 at 0x1001DA74, 0x1001DAAC) |
| `yPixelsPerMeter` | `BitmapHeader` | none |
| `colorsUsed` | `BitmapHeader` | none |
| `outputFormat` | `BitmapHeader` | none |

Readers decoded: `0x1001D800`, `0x1001D8E0`, `0x1001D940`, `0x10071360`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The two header words at +8 and +12 are 15,487,612 and 15,487,688 in file 5212, and 15,486,740 and 15,494,596 in file 5213. Both are zero in the other files. Do not follow them as file offsets.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 5212 | `flar` | 32 | 66,624 | 256 by 256 pixels, seven final zero bytes |
| 5213 | `tex2` | 32 | 66,624 | 256 by 256 pixels, seven final zero bytes |
| 5215 | `spec` | 32 | 2,112 | 32 by 32 pixels, seven final zero bytes |
| 32927 | `tesc` | 32 | 17,472 | 128 by 128 pixels, seven final zero bytes |

The payload is not encrypted, compressed or obfuscated. Walk the container
chunk chain as described in [ResourceContainer](../Basics/ResourceContainer.md):
each chunk has a 16-byte header with `type = wordAt4 & 0x7F` and
`chunkBytes = ((wordAt4 >> 7) & 0x7FFFF) * 16` including the header. Select
type `0x1B` and let `p` be the payload, starting at chunk offset 16.

The fixed prefix is the 57-byte `BitmapHeader` above. Palette and pixel data
begin at `p + 0x39` (57). `0x1001D940` takes the palette-start pointer from
this position (runtime `+0x1C` at `0x1001DAAF` for the 8-bit path). For the
four catalogue entries, `variantFlags` is `0x01`, so bits 4-6 select variant 0
and bit 7 is clear: the reader takes the variant-0/1 path at `0x1001DA54`, the
8-bit handler at `0x1001DAAC`, sees `outputFormat` low byte `0x20` and skips
`0x400` palette bytes, then computes the raw-pixel end as
`width * height` from the low 16 bits of each dimension. The pixel pointer
is stored at runtime `+0x20` at `0x1001DB2D`. With bit 7 clear, the reader
returns at `0x1001DB32` without checking for a DXT marker after the pixels.

Palette length for the documented 8-bit path is 0x200, 0x300 or 0x400 bytes
for `outputFormat` low byte 0x10, 0x18 or 0x20. For other `bitsPerPixel` low
bytes the reader also has 4-bit, 16-bit, 24-bit and 32-bit handlers at
`0x1001DA74`, `0x1001DAE7`, `0x1001DAFB` and `0x1001DB11`; those values do not
occur in the catalogue's type-`0x1B` payloads. Variants 2 and 3 have separate
branches at `0x1001D9DF` and `0x1001DA3F`, and no type-`0x1B` entry in the
catalogue selects them, so their on-disk forms are **unverified**. The
unsigned fallback for other `bitsPerPixel` values is also **unverified**.

Each of the four payloads has 7 zero padding bytes after the 8-bit palette and
pixels: the chunk length is a multiple of 16, and the pixel data ends before
the end of the payload. For example, `ROM/17/21.DAT` has a 2112-byte payload:
57 bytes of header, 1024 bytes of palette, 1024 bytes of pixels, and 7 zero
padding bytes. The reader does not read those padding bytes when bit 7 is
clear.

The following C# example reads `ROM/17/21.DAT`, finds its type-`0x1B` chunk,
reads the header, and prints the key, dimensions, palette range and pixel
range:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;
using System.Text;

static byte[] FindChunk1BPayload(byte[] file)
{
    for (int pos = 0; pos <= file.Length - 16; )
    {
        uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(pos + 4, 4));
        int chunkBytes = checked((int)(((word >> 7) & 0x7FFFF) * 16));
        if (chunkBytes < 16 || chunkBytes > file.Length - pos)
            throw new InvalidDataException("invalid chunk length");
        if ((word & 0x7F) == 0x1B)
            return file.AsSpan(pos + 16, chunkBytes - 16).ToArray();
        pos += chunkBytes;
    }
    throw new InvalidDataException("no type-0x1B chunk");
}

static int PaletteBytes(int bitsPerPixel, int outputFormat)
{
    if (bitsPerPixel == 4)
        return outputFormat switch { 0x10 => 0x20, 0x18 => 0x30, 0x20 => 0x40, _ => 0 };
    if (bitsPerPixel == 8)
        return outputFormat switch { 0x10 => 0x200, 0x18 => 0x300, 0x20 => 0x400, _ => 0 };
    return 0;
}

static int RawPixelBytes(int bitsPerPixel, int width, int height)
{
    long pixels = (long)width * height;
    return bitsPerPixel switch
    {
        4 => checked((int)((pixels + 1) / 2)),
        8 => checked((int)pixels),
        16 => checked((int)(pixels * 2)),
        24 => checked((int)(pixels * 3)),
        32 => checked((int)(pixels * 4)),
        _ => throw new NotSupportedException("unverified bitsPerPixel")
    };
}

byte[] file = File.ReadAllBytes("ROM/17/21.DAT");
byte[] p = FindChunk1BPayload(file);
if (p.Length < 0x39) throw new InvalidDataException("short type-0x1B payload");
int variantFlags = p[0];
int variant = (variantFlags >> 4) & 7;
int select = variantFlags >> 7;
string key = Encoding.ASCII.GetString(p, 1, 16);
int width = (int)BinaryPrimitives.ReadUInt32LittleEndian(p.AsSpan(0x15, 4));
int height = (int)BinaryPrimitives.ReadUInt32LittleEndian(p.AsSpan(0x19, 4));
int bitsPerPixel = BinaryPrimitives.ReadUInt16LittleEndian(p.AsSpan(0x1F, 2)) & 0xFF;
int outputFormat = (int)BinaryPrimitives.ReadUInt32LittleEndian(p.AsSpan(0x35, 4)) & 0xFF;
if (variant != 0 && variant != 1)
    throw new NotSupportedException("variant not present in these files");
int dataStart = 0x39;
int paletteLength = PaletteBytes(bitsPerPixel, outputFormat);
int rawLength = RawPixelBytes(bitsPerPixel, width & 0xFFFF, height & 0xFFFF);
if (paletteLength + rawLength > p.Length - dataStart)
    throw new InvalidDataException("short palette or pixels");
ReadOnlySpan<byte> palette = p.AsSpan(dataStart, paletteLength);
ReadOnlySpan<byte> pixels = p.AsSpan(dataStart + paletteLength, rawLength);
Console.WriteLine($"[{key}] {width}x{height} {bitsPerPixel}bpp " +
                  $"palette={palette.Length} pixels={pixels.Length} select={select}");
```

For `ROM/17/21.DAT` this prints the 16-byte key `data    spec    `, dimensions
32x32, 8bpp, 1024 palette bytes, 1024 pixel bytes and `select=0`.

## Readers

<!-- xidats:generated:begin readers -->
- `0x10071360`
- `0x1001D800`
- `0x1001D8E0`
- `0x1001D940`
<!-- xidats:generated:end readers -->

- `0x10071360`: resource factory; its type-`0x1B` case allocates the bitmap
  resource object, initializes it, installs the bitmap resource vtable, and
  calls the loader that copies the chunk into the object.
- `0x1001D800`: slot 8 post-load reader; checks `variantFlags`, reports a
  version diagnostic for variant 0 or values above 3, copies the 16-byte key,
  finds or creates the texture entry, binds it through `0x1001D8E0`, and
  increments the entry's reference count.
- `0x1001D8E0`: binds a texture entry to the resource, clears one entry flag
  bit, tests a resource-context condition, and passes the key, bit 7 and the
  variant from `variantFlags` to `0x1001D940`.
- `0x1001D940`: reads the bitmap header fields, selects the palette length and
  raw pixel size from `variantFlags`, `bitsPerPixel` and `outputFormat`, and
  stores the palette and pixel pointers in the runtime texture entry.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 5212 | `ROM/17/18.DAT` | 67856 | unknown |
| 5213 | `ROM/17/19.DAT` | 66688 | unknown |
| 5215 | `ROM/17/21.DAT` | 2176 | unknown |
| 32927 | `ROM/0/97.DAT` | 27904 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
