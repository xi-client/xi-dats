# `Chunk_21`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `4425` files, ids `0..109110` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 4425 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x1003E6B0`<br>`0x10075520` |
<!-- xidats:generated:end info -->

## Description

These are type `0x21` chunks inside the client’s Resource DAT files. When a resource is requested, `0x100731B0` reads its DAT data, `0x10073430` walks the chunk chain, and `0x10071270` dispatches each chunk by the low seven bits of its type-and-length word. The type-specific handler `0x1003E6B0` resolves the texture reference and either keeps a reference-only entry or builds runtime geometry from rows of vertices.

The catalogue contains 4,425 file IDs with this chunk. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Which game subsystem requests these files and when is unverified.

## Layout

```cpp
struct ResourceChunkHeader {
    uint8_t header_tag[4];
    uint32_t type_and_length;
    uint8_t header_extension[8];
};

struct Chunk21PayloadHeader {
    int16_t texture_scale_gate;
    int16_t row_count;
    uint8_t reference_copy_mode;
    uint8_t payload_byte_05;
    uint8_t payload_byte_06;
    uint8_t uv_scale_passthrough;
    uint8_t texture_reference[16];
};

struct Chunk21RowHeader {
    uint16_t row_prefix;
    uint8_t vertex_group_count;
    uint8_t row_marker;
};

struct Chunk21Vertex {
    float position_x;
    float position_y;
    float position_z;
    uint32_t packed_color;
    float texture_u;
    float texture_v;
};
```

## Fields

The 16-byte common header is followed by the 24-byte type-`0x21` payload header. In geometry mode, a positive `row_count` makes the reader consume that many rows, each with a 4-byte row header and `6 * vertex_group_count` vertices of 24 bytes each; a zero or negative count reads no rows. The generated census below interprets each declared struct at its stride across all 4,425 files; its measurements describe those complete-file records, not only type-`0x21` chunks.

### header_tag

Four bytes at chunk offset `0x00`. The client never reads this field in the listed readers `0x100731B0`, `0x10073430`, `0x10071270`, `0x1003E6B0`, or `0x10075520`; its meaning is unverified. The all-file census found 851 distinct four-byte values, with byte values from 0 to 255. The most frequent sequences were `00000000` (59,781 records), `80808080` (53,781), and `0000803F` (30,264).

### type_and_length

Little-endian 32-bit word at chunk offset `0x04`. `0x10073430` uses bits `7..25` to get the chunk length in 16-byte units, then advances by that length; `0x10071270` masks bits `0..6` to select the chunk handler. These reads ignore bits `26..31`. Across the all-file census, the word ranged from `0` to `4,290,772,992` (`0xFFC00000`) with 355 distinct values. Its most frequent values were `0` (85,136 records), `1065353216` (`0x3F800000`, 39,565), `2155905152` (`0x80808080`, 24,351), `3212836864` (`0xBF800000`, 20,990), and `1056964608` (`0x3F000000`, 14,772).

### header_extension

Eight bytes at chunk offset `0x08`. The client never reads these bytes in the listed readers `0x100731B0`, `0x10073430`, `0x10071270`, `0x1003E6B0`, or `0x10075520`; their meaning is unverified. The all-file census found 3,754 distinct eight-byte values, with byte values from 0 to 255. The most frequent sequences were `0000000080808080` (24,351 records), `0000803F00000000` (22,560), and `8080808000000000` (21,798).

### texture_scale_gate

Signed 16-bit value at payload offset `0`. In geometry mode, `0x1003E6B0` compares it with `1`; if it is at least `1` and `uv_scale_passthrough` is zero, the handler derives UV scales from the resolved texture dimensions. The reference-copy path returns before this check. The all-file census ranged from `-32668` to `31054` (`0x794E`) with 24 distinct values; the most frequent were `0` (158,132 records), `-32640` (19,846), `1` (14,192), `-32668` (222), and `-2555` (144).

### row_count

Signed 16-bit count at payload offset `2`. In geometry mode, `0x1003E6B0` uses this signed count to control the row loop; the reference-copy path returns without reading rows. The all-file census ranged from `-32640` to `32640` (`0x7F80`) with 167 distinct values. The most frequent were `0` (52,761 records), `16256` (`0x3F80`, 27,490), `1` (21,782), `-32640` (17,297), and `16128` (`0x3F00`, 9,162).

### reference_copy_mode

Byte at payload offset `4`. After resolving the texture reference, `0x1003E6B0` tests this byte; a nonzero value selects the path that copies the 16-byte reference, clears the geometry-buffer slot, and returns without reading rows. The all-file census ranged from `0` to `254` (`0xFE`) with 21 distinct values. The most frequent were `0` (168,098 records), `128` (`0x80`, 20,569), `1` (3,857), `100` (`0x64`, 222), and `5` (156).

### payload_byte_05

Byte at payload offset `5`. The client never reads this byte in the listed readers `0x100731B0`, `0x10073430`, `0x10071270`, `0x1003E6B0`, or `0x10075520`; its meaning is unverified. The all-file census ranged from `0` to `255` (`0xFF`) with 40 distinct values. The most frequent were `0` (161,270 records), `128` (`0x80`, 20,569), `1` (9,181), `16` (`0x10`, 611), and `2` (546).

### payload_byte_06

Byte at payload offset `6`. The client never reads this byte in the listed readers `0x100731B0`, `0x10073430`, `0x10071270`, `0x1003E6B0`, or `0x10075520`; its meaning is unverified. The all-file census ranged from `0` to `255` (`0xFF`) with 100 distinct values. The most frequent were `0` (72,638 records), `128` (`0x80`, 71,802), `1` (12,584), `112` (`0x70`, 8,095), and `248` (`0xF8`, 6,224).

### uv_scale_passthrough

Byte at payload offset `7`. `0x1003E6B0` tests this byte in geometry mode. A nonzero value leaves both UV scales at `1.0`; when it is zero and `texture_scale_gate` is at least `1`, the handler uses the reciprocal texture width and height. The all-file census ranged from `0` to `255` (`0xFF`) with 30 distinct values. The most frequent were `63` (`0x3F`, 50,565 records), `0` (46,370), `191` (`0xBF`, 28,998), `64` (`0x40`, 18,028), and `128` (`0x80`, 16,519).

### texture_reference

Fixed 16-byte key at payload offset `8`. `0x1003E6B0` passes these bytes to `0x10075520` for texture resolution and copies the same 16 bytes on the reference-copy path. The key is fixed-width data, not a NUL-terminated string. The all-file census found 7,800 distinct 16-byte values, with byte values from `0` to `255`. The most frequent were `0000803F000000008080808000000000` (6,880 records), `000000C000000000808080800000803F` (6,441), and `00000040000000008080808000000000` (6,137).

### row_prefix

16-bit value at row offset `0`. The client never reads these two bytes: `0x1003E6B0` reads the group count at row offset `2` and starts vertex data after the four-byte row header. Its meaning is unverified. The all-file census ranged from `0` to `65534` (`0xFFFE`) with 651 distinct values. The most frequent were `0` (915,478 records), `32896` (`0x8080`, 174,648), `1` (29,231), `8224` (`0x2020`, 15,682), and `256` (`0x100`, 9,181).

### vertex_group_count

Byte at row offset `2`. `0x1003E6B0` uses it to process six vertices per count unit and to advance to the next row by `4 + 144 * vertex_group_count` bytes. The all-file census ranged from `0` to `255` (`0xFF`) with 148 distinct values. The most frequent were `128` (`0x80`, 458,358 records), `0` (449,801), `1` (45,241), `64` (`0x40`, 38,116), and `112` (`0x70`, 36,377).

### row_marker

Byte at row offset `3`. The client never reads this byte; `0x1003E6B0` reads the group count at row offset `2` and begins vertex reads after the four-byte row header. Its meaning is unverified. The all-file census ranged from `0` to `255` (`0xFF`) with 76 distinct values. The most frequent were `0` (350,477 records), `63` (`0x3F`, 306,330), `128` (`0x80`, 156,711), `191` (`0xBF`, 110,723), and `62` (`0x3E`, 67,165).

### position_x

First little-endian 32-bit float in each vertex. `0x1003E6B0` copies it unchanged into the runtime vertex position. The all-file census ranged from `-8` to positive infinity with 198 distinct values.

### position_y

Second little-endian 32-bit float in each vertex. `0x1003E6B0` copies it unchanged into the runtime vertex position. The all-file census ranged from `-237` to positive infinity with 256 distinct values.

### position_z

Third little-endian 32-bit float in each vertex. `0x1003E6B0` copies it unchanged into the runtime vertex position. The all-file census ranged from `-10` to positive infinity with 1,232 distinct values.

### packed_color

Little-endian 32-bit packed value at vertex offset `0x0C`. `0x1003E6B0` copies it unchanged into the runtime vertex buffer's corresponding color slot; the channel meaning is not established here. The all-file census ranged from `0` to `4,290,772,992` (`0xFFC00000`) with 1,702 distinct values. The most frequent were `0` (92,734 records), `3212836864` (`0xBF800000`, 13,581), `1065353216` (`0x3F800000`, 12,065), `2155905152` (`0x80808080`, 12,018), and `1056964608` (`0x3F000000`, 8,334).

### texture_u

Little-endian 32-bit float U coordinate at vertex offset `0x10`. `0x1003E6B0` multiplies it by the selected U scale before writing the runtime vertex. The all-file census ranged from `-43` to positive infinity with 698 distinct values.

### texture_v

Little-endian 32-bit float V coordinate at vertex offset `0x14`. `0x1003E6B0` multiplies it by the selected V scale before writing the runtime vertex. The all-file census ranged from `-8` to positive infinity with 194 distinct values.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`4,425` of `4,425` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | repeated after the 0-byte payload prefix (as many as fit) | 295,068 | 4,425 |
| `Chunk21PayloadHeader` | repeated after the 0-byte payload prefix (as many as fit) | 193,268 | 4,425 |
| `Chunk21RowHeader` | repeated after the 0-byte payload prefix (as many as fit) | 1,180,272 | 4,425 |
| `Chunk21Vertex` | repeated after the 0-byte payload prefix (as many as fit) | 193,268 | 4,425 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `header_tag` | `uint8_t[4]` | +0x00 | widely variable | 851 distinct; element values 0 .. 255 (0xFF); most common `00000000` ×59,781, `80808080` ×53,781, `0000803F` ×30,264 |
| `type_and_length` | `uint32_t` | +0x04 | widely variable | 0 .. 4290772992 (0xFFC00000), 355 distinct; most common `0` ×85,136, `1065353216 (0x3F800000)` ×39,565, `2155905152 (0x80808080)` ×24,351, `3212836864 (0xBF800000)` ×20,990, `1056964608 (0x3F000000)` ×14,772 |
| `header_extension` | `uint8_t[8]` | +0x08 | widely variable | 3,754 distinct; element values 0 .. 255 (0xFF); most common `0000000080808080` ×24,351, `0000803F00000000` ×22,560, `8080808000000000` ×21,798 |
| `texture_scale_gate` | `int16_t` | +0x00 | widely variable | -32668 .. 31054 (0x794E), 24 distinct; most common `0` ×158,132, `-32640` ×19,846, `1` ×14,192, `-32668` ×222, `-2555` ×144 |
| `row_count` | `int16_t` | +0x02 | widely variable | -32640 .. 32640 (0x7F80), 167 distinct; most common `0` ×52,761, `16256 (0x3F80)` ×27,490, `1` ×21,782, `-32640` ×17,297, `16128 (0x3F00)` ×9,162 |
| `reference_copy_mode` | `uint8_t` | +0x04 | widely variable | 0 .. 254 (0xFE), 21 distinct; most common `0` ×168,098, `128 (0x80)` ×20,569, `1` ×3,857, `100 (0x64)` ×222, `5` ×156 |
| `payload_byte_05` | `uint8_t` | +0x05 | widely variable | 0 .. 255 (0xFF), 40 distinct; most common `0` ×161,270, `128 (0x80)` ×20,569, `1` ×9,181, `16 (0x10)` ×611, `2` ×546 |
| `payload_byte_06` | `uint8_t` | +0x06 | widely variable | 0 .. 255 (0xFF), 100 distinct; most common `0` ×72,638, `128 (0x80)` ×71,802, `1` ×12,584, `112 (0x70)` ×8,095, `248 (0xF8)` ×6,224 |
| `uv_scale_passthrough` | `uint8_t` | +0x07 | widely variable | 0 .. 255 (0xFF), 30 distinct; most common `63 (0x3F)` ×50,565, `0` ×46,370, `191 (0xBF)` ×28,998, `64 (0x40)` ×18,028, `128 (0x80)` ×16,519 |
| `texture_reference` | `uint8_t[16]` | +0x08 | widely variable | 7,800 distinct; element values 0 .. 255 (0xFF); most common `0000803F000000008080808000000000` ×6,880, `000000C000000000808080800000803F` ×6,441, `00000040000000008080808000000000` ×6,137 |
| `row_prefix` | `uint16_t` | +0x00 | widely variable | 0 .. 65534 (0xFFFE), 651 distinct; most common `0` ×915,478, `32896 (0x8080)` ×174,648, `1` ×29,231, `8224 (0x2020)` ×15,682, `256 (0x100)` ×9,181 |
| `vertex_group_count` | `uint8_t` | +0x02 | widely variable | 0 .. 255 (0xFF), 148 distinct; most common `128 (0x80)` ×458,358, `0` ×449,801, `1` ×45,241, `64 (0x40)` ×38,116, `112 (0x70)` ×36,377 |
| `row_marker` | `uint8_t` | +0x03 | widely variable | 0 .. 255 (0xFF), 76 distinct; most common `0` ×350,477, `63 (0x3F)` ×306,330, `128 (0x80)` ×156,711, `191 (0xBF)` ×110,723, `62 (0x3E)` ×67,165 |
| `position_x` | `float` | +0x00 | widely variable | -8 .. Infinity, 198 distinct; most common `0` ×52,761, `1` ×27,490, `-0` ×17,297, `0` ×13,151, `0.5` ×9,162 |
| `position_y` | `float` | +0x04 | widely variable | -237 .. Infinity, 256 distinct; most common `0` ×33,198, `1` ×22,512, `-1` ×21,738, `-0` ×16,517, `2` ×14,823 |
| `position_z` | `float` | +0x08 | widely variable | -10 .. Infinity, 1,232 distinct; most common `0` ×27,481, `1` ×25,664, `-1` ×25,203, `-2` ×14,631, `2` ×13,641 |
| `packed_color` | `uint32_t` | +0x0C | widely variable | 0 .. 4290772992 (0xFFC00000), 1,702 distinct; most common `0` ×92,734, `3212836864 (0xBF800000)` ×13,581, `1065353216 (0x3F800000)` ×12,065, `2155905152 (0x80808080)` ×12,018, `1056964608 (0x3F000000)` ×8,334 |
| `texture_u` | `float` | +0x10 | widely variable | -43 .. Infinity, 698 distinct; most common `-0` ×76,836, `0` ×32,441, `-1` ×11,694, `1` ×11,111, `0.5` ×7,486 |
| `texture_v` | `float` | +0x14 | widely variable | -8 .. Infinity, 194 distinct; most common `0` ×54,252, `1` ×32,385, `-0` ×20,166, `0` ×10,418, `0.5` ×10,218 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `header_tag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `ResourceChunkHeader` | `0x1003E6B0` (+0x4 at 0x1003E6D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `header_extension` | `ResourceChunkHeader` | `0x1003E6B0` (+0x8 at 0x1003E6D4, 0x1003E83C); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `texture_scale_gate` | `Chunk21PayloadHeader` | offset 0: not matched (every plain register read would match) |
| `row_count` | `Chunk21PayloadHeader` | `0x1003E6B0` (+0x2 at 0x1003E740, 0x1003E74B) |
| `reference_copy_mode` | `Chunk21PayloadHeader` | `0x1003E6B0` (+0x4 at 0x1003E6D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `payload_byte_05` | `Chunk21PayloadHeader` | none |
| `payload_byte_06` | `Chunk21PayloadHeader` | none |
| `uv_scale_passthrough` | `Chunk21PayloadHeader` | none |
| `texture_reference` | `Chunk21PayloadHeader` | `0x1003E6B0` (+0x8 at 0x1003E6D4, 0x1003E83C); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `row_prefix` | `Chunk21RowHeader` | offset 0: not matched (every plain register read would match) |
| `vertex_group_count` | `Chunk21RowHeader` | `0x1003E6B0` (+0x2 at 0x1003E740, 0x1003E74B) |
| `row_marker` | `Chunk21RowHeader` | none |
| `position_x` | `Chunk21Vertex` | offset 0: not matched (every plain register read would match) |
| `position_y` | `Chunk21Vertex` | `0x1003E6B0` (+0x4 at 0x1003E6D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `position_z` | `Chunk21Vertex` | `0x1003E6B0` (+0x8 at 0x1003E6D4, 0x1003E83C); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `packed_color` | `Chunk21Vertex` | `0x1003E6B0` (+0xC at 0x1003E6D7); `0x10075520` (+0xC at 0x10075569) |
| `texture_u` | `Chunk21Vertex` | `0x100731B0` (+0x10 at 0x100731EE) |
| `texture_v` | `Chunk21Vertex` | `0x10071270` (+0x14 at 0x1007187A); `0x100731B0` (+0x14 at 0x100731D1); `0x10073430` (+0x14 at 0x10073508, 0x10073606) |

Readers decoded: `0x1003E6B0`, `0x10071270`, `0x100731B0`, `0x10073430`, `0x10075520`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All integer and floating-point fields are little-endian. The resource reader walks chunks by adding the length decoded from the word at chunk offset `4`; the chunk length includes the 16-byte header and is a multiple of 16. There is no compression or decryption in this type-`0x21` path.

After the 16-byte chunk header, read the 24-byte payload header. The texture reference is resolved in both modes. When `reference_copy_mode` is nonzero, the handler copies that reference and skips the row data. Otherwise, a positive `row_count` reads that many row headers; a zero or negative count reads none. Each row contributes six vertices per `vertex_group_count` unit, each vertex 24 bytes. The handler copies the first 12 position bytes and the packed color, then scales U and V according to the flags and texture dimensions. Bytes remaining after the declared rows are not read by the geometry handler.

```csharp
using System;
using System.Buffers.Binary;

static class Chunk21Reader
{
    static float ReadF32(ReadOnlySpan<byte> data, int offset) =>
        BitConverter.Int32BitsToSingle(BinaryPrimitives.ReadInt32LittleEndian(data.Slice(offset, 4)));

    public static void ReadResource(ReadOnlySpan<byte> file,
        Func<byte[], (int Width, int Height)> resolveTexture)
    {
        for (int offset = 0; offset < file.Length;)
        {
            if (file.Length - offset < 16) throw new FormatException("short chunk header");
            uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.Slice(offset + 4, 4));
            int type = (int)(word & 0x7F);
            int length = (int)(((word >> 7) & 0x7FFFF) * 16);
            if (length < 16 || offset > file.Length - length) throw new FormatException("bad chunk length");

            if (type == 0x21)
            {
                ReadOnlySpan<byte> p = file.Slice(offset + 16, length - 16);
                if (p.Length < 24) throw new FormatException("short type-0x21 payload");
                short scaleGate = BinaryPrimitives.ReadInt16LittleEndian(p.Slice(0, 2));
                short rows = BinaryPrimitives.ReadInt16LittleEndian(p.Slice(2, 2));
                bool referenceOnly = p[4] != 0;
                bool passUvThrough = p[7] != 0;
                var texture = resolveTexture(p.Slice(8, 16).ToArray());

                if (!referenceOnly)
                {
                    float uScale = 1.0f, vScale = 1.0f;
                    if (scaleGate >= 1 && !passUvThrough)
                    {
                        uScale = 1.0f / texture.Width;
                        vScale = 1.0f / texture.Height;
                    }

                    int rowAt = 24;
                    for (int row = 0; row < rows; row++)
                    {
                        if (rowAt > p.Length - 4) throw new FormatException("short row header");
                        int groups = p[rowAt + 2];
                        int vertexCount = 6 * groups;
                        int rowBytes = 4 + 24 * vertexCount;
                        if (rowAt > p.Length - rowBytes) throw new FormatException("short vertex row");

                        for (int i = 0; i < vertexCount; i++)
                        {
                            int v = rowAt + 4 + 24 * i;
                            float x = ReadF32(p, v), y = ReadF32(p, v + 4), z = ReadF32(p, v + 8);
                            uint color = BinaryPrimitives.ReadUInt32LittleEndian(p.Slice(v + 12, 4));
                            float u = ReadF32(p, v + 16) * uScale;
                            float textureV = ReadF32(p, v + 20) * vScale;
                        }
                        rowAt += rowBytes;
                    }
                }
            }
            offset += length;
        }
    }
}
```

## Readers

The verified resource path is:

- `0x100731B0` reads a requested DAT resource and passes its bytes to the chunk walker.
- `0x10073430` walks the chunk chain and invokes the type dispatcher for each entry.
- `0x10071270` selects the type-`0x21` resource handler from the low seven type bits.
- `0x1003E6B0` resolves the texture reference and processes the optional rows and vertices.
- `0x10075520` resolves the fixed 16-byte texture key to a texture entry.

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x1003E6B0`
- `0x10075520`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 361 | `ROM/1/50.DAT` | 933280 | unknown |
| 362 | `ROM/1/51.DAT` | 1402336 | unknown |
| 363 | `ROM/1/52.DAT` | 730304 | unknown |
| 364 | `ROM/1/53.DAT` | 1390288 | unknown |
| 365 | `ROM/1/54.DAT` | 1384576 | unknown |
| 366 | `ROM/1/55.DAT` | 1375664 | unknown |
| 367 | `ROM/1/56.DAT` | 908432 | unknown |
| 368 | `ROM/1/57.DAT` | 1140640 | unknown |
| 369 | `ROM/1/58.DAT` | 1097312 | unknown |
| 372 | `ROM/0/40.DAT` | 1299696 | unknown |
| 373 | `ROM/0/40.DAT` | 1299696 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |
| 410 | `ROM/1/92.DAT` | 446224 | unknown |
| 412 | `ROM/0/40.DAT` | 1299696 | unknown |
| 413 | `ROM/0/40.DAT` | 1299696 | unknown |
| 414 | `ROM/0/40.DAT` | 1299696 | unknown |
| 424 | `ROM/0/40.DAT` | 1299696 | unknown |
| 425 | `ROM/0/40.DAT` | 1299696 | unknown |
| 434 | `ROM/0/40.DAT` | 1299696 | unknown |
| 435 | `ROM/1/111.DAT` | 1511968 | unknown |
| 438 | `ROM/1/114.DAT` | 1356064 | unknown |
| 445 | `ROM/0/40.DAT` | 1299696 | unknown |
| 446 | `ROM/0/40.DAT` | 1299696 | unknown |
| 447 | `ROM/0/40.DAT` | 1299696 | unknown |
| 448 | `ROM/0/40.DAT` | 1299696 | unknown |
| 459 | `ROM/2/3.DAT` | 1460112 | unknown |
| 460 | `ROM/2/4.DAT` | 545696 | unknown |
| 461 | `ROM/2/5.DAT` | 1514832 | unknown |
| 462 | `ROM/0/40.DAT` | 1299696 | unknown |
| 463 | `ROM/0/40.DAT` | 1299696 | unknown |
| 466 | `ROM/2/8.DAT` | 1362784 | unknown |
| 470 | `ROM/0/40.DAT` | 1299696 | unknown |
| 477 | `ROM/0/40.DAT` | 1299696 | unknown |
| 478 | `ROM/0/40.DAT` | 1299696 | unknown |
| 481 | `ROM/2/20.DAT` | 879840 | unknown |
| 500 | `ROM/0/40.DAT` | 1299696 | unknown |
| 514 | `ROM/0/40.DAT` | 1299696 | unknown |
| 515 | `ROM/0/40.DAT` | 1299696 | unknown |
| 526 | `ROM/2/62.DAT` | 710592 | unknown |
| 527 | `ROM/2/63.DAT` | 701872 | unknown |
| 528 | `ROM/2/64.DAT` | 929424 | unknown |
| 529 | `ROM/0/40.DAT` | 1299696 | unknown |
| 530 | `ROM/0/40.DAT` | 1299696 | unknown |
| 539 | `ROM/2/73.DAT` | 1250768 | unknown |
| 542 | `ROM/0/40.DAT` | 1299696 | unknown |
| 549 | `ROM/2/82.DAT` | 1335104 | unknown |
| 550 | `ROM/2/83.DAT` | 1486400 | unknown |
| 551 | `ROM/2/84.DAT` | 1398096 | unknown |

4375 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
