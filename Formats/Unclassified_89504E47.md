# `Unclassified_89504E47`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `66` files, ids `5542..39544` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 66 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

The 66 files in this group are PNG image streams. Their bytes establish the image format and the image data, but do not establish which game feature uses them or when. No September reader is documented for this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Client-side use remains unverified.

Two of these files are identified by ffximain's texture notes. File IDs `39543` (`ROM/272/120.DAT`, 1024×2048) and `39544` (`ROM/272/121.DAT`, 2048×4096) are the high-resolution font atlases, and these sizes are the two large images in the census below. The client keeps a two-row table of `{file ID, width, height}` for them and chooses a row by client registry value `0036`: 0 (the default) turns the option off, 1 selects file 39543 and 2 selects file 39544, and the client falls back to the first row when the device cannot hold the larger texture. It makes an empty 32-bit texture of that size and loads the PNG into it through Direct3D's file loader. The atlas replaces the base glyph atlas, a texture entry keyed `font    moji    `, whose glyph cells are laid out 64 to a row. The use of the other 64 files is still unverified.

## Layout

The struct covers the PNG signature and the complete first `IHDR` chunk, including its CRC.

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `33` |

```cpp
#pragma pack(push, 1)
struct PngHeader {
    uint8_t signature[8];
    uint8_t ihdrLength[4];
    uint8_t ihdrType[4];
    uint8_t width[4];
    uint8_t height[4];
    uint8_t bitDepth;
    uint8_t colorType;
    uint8_t compressionMethod;
    uint8_t filterMethod;
    uint8_t interlaceMethod;
    uint8_t ihdrCrc[4];
};
#pragma pack(pop)
```

## Fields

### signature

The eight bytes at offset 0 identify a PNG stream: `89 50 4E 47 0D 0A 1A 0A`. The census finds this same signature in all 66 files. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### ihdrLength

The four-byte big-endian length of the first chunk's data, which is 13 in all 66 files. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### ihdrType

The four ASCII bytes naming the first chunk, `IHDR` in all 66 files. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### width

The four-byte big-endian image width in pixels. The census finds 48 in 64 files, 1,024 in one file, and 2,048 in one file. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### height

The four-byte big-endian image height in pixels. The census finds 48 in 64 files, 2,048 in one file, and 4,096 in one file. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### bitDepth

The number of bits per sample; it is 8 in all 66 files. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### colorType

The PNG color model. The census finds type 3 (indexed color) in 64 files and type 6 (truecolor with alpha) in two files. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### compressionMethod

The PNG compression method from `IHDR`; it is 0 in all 66 files. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### filterMethod

The PNG filter method from `IHDR`; it is 0 in all 66 files. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### interlaceMethod

The PNG interlace method from `IHDR`; it is 0 in all 66 files, so these files are not interlaced. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

### ihdrCrc

The four-byte big-endian CRC-32 for the first chunk's type and data. The census finds `60DC09B5` in 64 files, `B8BD41F7` in one, and `E6960199` in one; each value validates against the chunk type and data. No listed reader reads this field; client-side use remains unverified because no reader VA is documented for the group.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`66` of `66` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `PngHeader` | once at file offset 0 | 66 | 66 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `signature` | `uint8_t[8]` | +0x00 | constant | `89504E470D0A1A0A` |
| `ihdrLength` | `uint8_t[4]` | +0x08 | constant | `0000000D` |
| `ihdrType` | `uint8_t[4]` | +0x0C | constant | `49484452` |
| `width` | `uint8_t[4]` | +0x10 | small set (3 values) | `00000030` ×64, `00000400` ×1, `00000800` ×1 |
| `height` | `uint8_t[4]` | +0x14 | small set (3 values) | `00000030` ×64, `00000800` ×1, `00001000` ×1 |
| `bitDepth` | `uint8_t` | +0x18 | constant | `8` |
| `colorType` | `uint8_t` | +0x19 | small set (2 values) | `3` ×64, `6` ×2; every value a multiple of 3 |
| `compressionMethod` | `uint8_t` | +0x1A | always zero | `0` |
| `filterMethod` | `uint8_t` | +0x1B | always zero | `0` |
| `interlaceMethod` | `uint8_t` | +0x1C | always zero | `0` |
| `ihdrCrc` | `uint8_t[4]` | +0x1D | small set (3 values) | `60DC09B5` ×64, `B8BD41F7` ×1, `E6960199` ×1 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The file starts with the eight-byte PNG signature. It is followed by chunks, each encoded as a four-byte big-endian data length, a four-byte type, that many data bytes, and a four-byte big-endian CRC-32 over the type and data. `IHDR` is first. `IDAT` payloads form one zlib stream when concatenated; `IEND` ends the file. For indexed-color images, `PLTE` supplies the palette. A decoder inflates the `IDAT` stream and reverses each row's PNG filter to obtain pixel samples. There is no additional wrapper around the PNG stream in these files.

This C# example checks the 33-byte header, walks every chunk, validates chunk CRCs, and reports the dimensions of a real file:

```csharp
using System.Buffers.Binary;
using System.IO;
using System.Linq;
using System.Text;

static byte[] ReadExact(BinaryReader reader, int count)
{
    var bytes = reader.ReadBytes(count);
    if (bytes.Length != count) throw new EndOfStreamException();
    return bytes;
}

static uint PngCrc32(byte[] bytes)
{
    uint crc = 0xffffffff;
    foreach (var value in bytes)
    {
        crc ^= value;
        for (var bit = 0; bit < 8; bit++)
            crc = (crc >> 1) ^ ((crc & 1) != 0 ? 0xedb88320u : 0);
    }
    return ~crc;
}

var path = args[0];
using var stream = File.OpenRead(path);
using var reader = new BinaryReader(stream);
byte[] signature = ReadExact(reader, 8);
if (!signature.AsSpan().SequenceEqual(new byte[] { 0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a }))
    throw new InvalidDataException("not a PNG stream");

uint width = 0, height = 0;
bool sawIhdr = false, sawIend = false;
while (stream.Position < stream.Length)
{
    uint length = BinaryPrimitives.ReadUInt32BigEndian(ReadExact(reader, 4));
    byte[] type = ReadExact(reader, 4);
    if (length > int.MaxValue || length > stream.Length - stream.Position - 4)
        throw new InvalidDataException("chunk exceeds file bounds");
    byte[] data = ReadExact(reader, (int)length);
    uint storedCrc = BinaryPrimitives.ReadUInt32BigEndian(ReadExact(reader, 4));
    byte[] crcInput = type.Concat(data).ToArray();
    if (PngCrc32(crcInput) != storedCrc) throw new InvalidDataException("bad chunk CRC");

    string kind = Encoding.ASCII.GetString(type);
    if (!sawIhdr && kind != "IHDR") throw new InvalidDataException("IHDR is not first");
    if (kind == "IHDR")
    {
        if (sawIhdr || length != 13) throw new InvalidDataException("bad IHDR");
        width = BinaryPrimitives.ReadUInt32BigEndian(data.AsSpan(0, 4));
        height = BinaryPrimitives.ReadUInt32BigEndian(data.AsSpan(4, 4));
        sawIhdr = true;
    }
    if (kind == "IEND")
    {
        if (length != 0 || stream.Position != stream.Length) throw new InvalidDataException("bad IEND");
        sawIend = true;
        break;
    }
}
if (!sawIhdr || !sawIend) throw new InvalidDataException("missing IHDR or IEND");
Console.WriteLine($"{width} x {height}");
```

## Readers

No September reader VA is identified for this file group, so the client behavior that would establish a loader and its timing could not be checked.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/textures.md` (the high-resolution font atlases).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 5542 | `ROM/172/90.DAT` | 3031 | unknown |
| 5543 | `ROM/172/91.DAT` | 2973 | unknown |
| 5544 | `ROM/172/92.DAT` | 2820 | unknown |
| 5545 | `ROM/172/93.DAT` | 2960 | unknown |
| 5546 | `ROM/172/94.DAT` | 3011 | unknown |
| 5547 | `ROM/172/95.DAT` | 3003 | unknown |
| 5548 | `ROM/172/96.DAT` | 2848 | unknown |
| 5549 | `ROM/172/97.DAT` | 2992 | unknown |
| 5550 | `ROM/172/98.DAT` | 2915 | unknown |
| 5551 | `ROM/172/99.DAT` | 2982 | unknown |
| 5552 | `ROM/172/100.DAT` | 3016 | unknown |
| 5553 | `ROM/172/101.DAT` | 3055 | unknown |
| 5554 | `ROM/172/102.DAT` | 2798 | unknown |
| 5555 | `ROM/172/103.DAT` | 2972 | unknown |
| 5556 | `ROM/172/104.DAT` | 3033 | unknown |
| 5557 | `ROM/172/105.DAT` | 2866 | unknown |
| 5558 | `ROM/172/106.DAT` | 2974 | unknown |
| 5559 | `ROM/172/107.DAT` | 3001 | unknown |
| 5560 | `ROM/172/108.DAT` | 2852 | unknown |
| 5561 | `ROM/172/109.DAT` | 2886 | unknown |
| 5562 | `ROM/172/110.DAT` | 2907 | unknown |
| 5563 | `ROM/172/111.DAT` | 2841 | unknown |
| 5564 | `ROM/172/112.DAT` | 3019 | unknown |
| 5565 | `ROM/172/113.DAT` | 2949 | unknown |
| 5566 | `ROM/172/114.DAT` | 2922 | unknown |
| 5567 | `ROM/172/115.DAT` | 2953 | unknown |
| 5568 | `ROM/172/116.DAT` | 2944 | unknown |
| 5569 | `ROM/172/117.DAT` | 2954 | unknown |
| 5570 | `ROM/172/118.DAT` | 2980 | unknown |
| 5571 | `ROM/172/119.DAT` | 2967 | unknown |
| 5572 | `ROM/172/120.DAT` | 2937 | unknown |
| 5573 | `ROM/172/121.DAT` | 2953 | unknown |
| 5574 | `ROM/172/122.DAT` | 2961 | unknown |
| 5575 | `ROM/172/123.DAT` | 2937 | unknown |
| 5576 | `ROM/172/124.DAT` | 2838 | unknown |
| 5577 | `ROM/172/125.DAT` | 2934 | unknown |
| 5578 | `ROM/172/126.DAT` | 2986 | unknown |
| 5579 | `ROM/172/127.DAT` | 2810 | unknown |
| 5580 | `ROM/173/0.DAT` | 2845 | unknown |
| 5581 | `ROM/173/1.DAT` | 2881 | unknown |
| 5582 | `ROM/173/2.DAT` | 2898 | unknown |
| 5583 | `ROM/173/3.DAT` | 2870 | unknown |
| 5584 | `ROM/173/4.DAT` | 2895 | unknown |
| 5585 | `ROM/173/5.DAT` | 2925 | unknown |
| 5586 | `ROM/173/6.DAT` | 2970 | unknown |
| 5587 | `ROM/173/7.DAT` | 2989 | unknown |
| 5588 | `ROM/173/8.DAT` | 2995 | unknown |
| 5589 | `ROM/173/9.DAT` | 2923 | unknown |
| 5590 | `ROM/173/10.DAT` | 2952 | unknown |
| 5591 | `ROM/173/11.DAT` | 3047 | unknown |

16 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
