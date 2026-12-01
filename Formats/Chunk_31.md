# `Chunk_31`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `2159` files, ids `0..101693` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 2159 / seen-unexplained 0` |
| **Readers** | `0x10071270`<br>`0x10071E00`<br>`0x1011DF80`<br>`0x10120290`<br>`0x1011E0B0`<br>`0x1011E200`<br>`0x1011E360`<br>`0x1011E4B0`<br>`0x1011E4E0`<br>`0x1011E6D0` |
<!-- xidats:generated:end info -->

## Description

Type `0x31` is a named image set: a table of drawing batches, each containing zero or more textured quadrilaterals. The sets include menu graphics and font shapes. For example, `ROM/0/1.DAT` contains the key `font    fontshp `, while `ROM/0/0.DAT` contains `menu    ncol    `. A DAT may contain several image sets alongside textures and other resource chunks; the catalogue counts containing files, not individual image sets.

During resource loading, the client selects the type-49 resource interface, copies the serialized chunk into it, and registers the image set. Registration reads the set key, dependency keys, batches and quadrilaterals. Each quadrilateral resolves its own texture key and computes normalized texture coordinates. This describes the load-time reader; the exact schedule of every containing file is unverified.

The ranges below cover all **2,399 type-0x31 chunks in 2,159 catalogue files**, comprising **21,122 batches and 138,680 quadrilaterals** in the September data. Counts and byte boundaries were checked for every chunk, including empty batches. They are observations, not additional format limits.

## Layout

All multibyte values are little-endian. Structures are packed with no implicit alignment. These are consecutive pieces of a variable-length stream, not alternative fixed-size records for the entire DAT.

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    uint8_t chunkName[4];       // +0x00
    uint32_t typeAndLength;     // +0x04
    uint32_t copiedHeader8;     // +0x08
    uint32_t copiedHeader12;    // +0x0C
};                             // 16 bytes
struct ImageSetPrefix {
    uint8_t setKey[16];         // chunk +0x10
    uint8_t referenceCount;     // chunk +0x20
};                             // 17 bytes
struct ImageSetReference {
    uint8_t referenceKey[16];   // chunk +0x21 + 16*i
};
struct ImageSetBatchTable {
    uint16_t batchCount;        // chunk +0x21 + 16*referenceCount
};
struct ImageSetBatch {
    uint8_t quadCount;          // followed immediately by quadCount quads
};
struct ImageSetQuad {
    int16_t vertexXY[8];        // +0x00: x0,y0,x1,y1,x2,y2,x3,y3
    int16_t textureWidth;       // +0x10
    int16_t textureHeight;      // +0x12
    int16_t textureLeft;        // +0x14
    int16_t textureTop;         // +0x16
    uint8_t mirrorFlags;        // +0x18
    uint8_t vertexRgba[16];     // +0x19: R0,G0,B0,A0,...,R3,G3,B3,A3
    uint8_t copiedParameters[4];// +0x29: four separate byte copies
    uint8_t textureKey[16];     // +0x2D
};                             // 61 bytes
#pragma pack(pop)
```

After the batch count, repeat `ImageSetBatch` and its quads exactly `batchCount` times. There is no per-batch alignment. Let `Q` be the sum of all `quadCount` values. The consumed chunk length is `35 + 16*referenceCount + batchCount + 61*Q` bytes, including the resource header. The chunk length encoded in `typeAndLength` rounds this up to a multiple of 16. All observed chunks leave 0..15 trailing bytes. Those bytes are skipped, have observed byte values 0..255, and are **not guaranteed zero**. They have no separately read field in these readers.

## Fields

### chunkName

Four raw identifier bytes, copied with the resource header; no terminator is required. `0x10071E00` copies these four bytes along with the rest of the serialized chunk, and no listed reader branches on their value. There are 110 distinct values, ranging lexicographically from `an10` to `yubi`; examples include `ncol`, `fram` and `font`. This is distinct from the 16-byte set key. Further interpretation of the four-byte identifier by other resource consumers is unverified.

### typeAndLength

Packed unsigned word. Bits 0..6 select the resource type (`49` here). Bits 7..25 encode the total chunk length in **16-byte units**, including the 16-byte header: `chunkBytes = ((typeAndLength >> 7) & 0x7FFFF) * 16`. Observed packed values are 1,073..7,153,201, giving chunk lengths 128..894,144 bytes. Bits 26..31 are zero in every observed type-0x31 chunk; their meaning is unverified. `0x10071270` reads this word, masks bits 0..6 for the type switch and derives the body allocation length by subtracting 16 from the decoded size; `0x10071E00` reads it again to copy the full encoded length.

### copiedHeader8

Unsigned 32-bit value at chunk offset 8. `0x10071E00` copies it with the complete serialized chunk, and no listed reader reads the copy again, so the client never reads it in the readers listed on this page. Observed range 0..0. Its semantic meaning is unverified; it is not a pointer or offset used by the image-set deserializer.

### copiedHeader12

Unsigned 32-bit value at chunk offset 12. `0x10071E00` copies it with the complete serialized chunk, and no listed reader reads the copy again, so the client never reads it in the readers listed on this page. Observed range 0..0. Its semantic meaning is unverified; no interpretation is needed to delimit this stream.

### setKey

Sixteen raw key bytes, copied into the registered set. `0x1011E0B0` copies all 16 bytes, through the byte-copy helper `0x1011E200`, into the set object at `+0x24`; none of the listed readers compares or branches on the copied bytes afterward. Treat the key as fixed width; preserve case and spaces. There are 1,102 distinct keys, lexicographically `20th    em_103_1` through `us_data m_sky_03`. Examples show an eight-byte group followed by an eight-byte name, such as `menu    ncol    `. The deserializer copies all 16 bytes without splitting or trimming them.

### referenceCount

Unsigned byte giving the number of following 16-byte dependency keys. `0x1011E0B0` reads this byte, allocates one list entry per unit, and loops that many times; a zero value skips the loop. Unit: keys. Observed range 1..242; 1 occurs in 2,238 chunks. The reader's byte count permits zero even though none was observed.

### referenceKey

One 16-byte dependency key per reference, copied by `0x1011E0B0` into a newly allocated list entry and skipped over with a 16-byte cursor advance. No inline texture data accompanies it. There are 1,484 distinct keys, lexicographically `20th    em_103_1` through `white   wm      `. For example, the `ncol` set references `FONT    font    `. Preserve the full fixed-width value. The quad's texture selection uses `textureKey`, not an integer index into this list.

### batchCount

Unsigned little-endian 16-bit count of batches. `0x1011E0B0` copies it to the set object at `+0x3C`, allocates a pointer table of `batchCount + 1` entries, and drives its batch loop from it. Unit: batches. Observed range 1..845. The extra null sentinel is runtime state and is absent from the file.

### quadCount

Unsigned byte count of 61-byte quadrilaterals in this batch. `0x1011E360` reads it, allocates that many quad objects, and returns failure when the resulting child list is empty; its parent then clears that batch's pointer while retaining the table position. Unit: quads. Observed range 0..234. A zero count consumes only this byte. Do not omit the empty batch from an index-based parser.

### vertexXY

Four signed 16-bit `(x,y)` pairs, in serialized order. They become the quad's local drawing coordinates. `0x1011E4E0` reads the interleaved pairs into separate runtime x and y arrays, and `0x1011E360` scans those four x and four y values for the batch's signed minimum and maximum. Unit: local drawing-coordinate units; no scale conversion occurs while reading. Observed x range -912..1280; y range -848..816. No axis-aligned rectangle or particular winding should be assumed.

### textureWidth

Signed 16-bit horizontal texture-coordinate extent. `0x1011E4E0` copies it to the quad object at `+0x8`; `0x1011E6D0` adds it to `textureLeft` and divides by the resolved texture's width. Observed range 1..1024, in texture texels. It is not the destination quad width.

### textureHeight

Signed 16-bit vertical texture-coordinate extent. `0x1011E4E0` copies it to the quad object at `+0xA`; `0x1011E6D0` adds it to `textureTop` and divides by the resolved texture's height. Observed range 1..1024, in texture texels.

### textureLeft

Signed 16-bit starting horizontal texture coordinate. `0x1011E4E0` copies it to the quad object at `+0xC`; `0x1011E6D0` divides it by the resolved texture's width to form one u endpoint. Observed range 0..772, in texture texels. With mirroring clear, the two normalized u coordinates are `textureLeft / atlasWidth` and `(textureLeft + textureWidth) / atlasWidth`.

### textureTop

Signed 16-bit starting vertical texture coordinate. `0x1011E4E0` copies it to the quad object at `+0xE`; `0x1011E6D0` divides it by the resolved texture's height to form one v endpoint. Observed range -1..482, in texture texels. With mirroring clear, the two normalized v coordinates are `textureTop / atlasHeight` and `(textureTop + textureHeight) / atlasHeight`. Preserve the observed negative value; the reader sign-extends it.

### mirrorFlags

Unsigned flag byte. `0x1011E4E0` copies it to the quad object at `+0x1C`; `0x1011E6D0` tests bit 0 to swap the two u endpoints and bit 1 to swap the two v endpoints. Observed distinct values: 0, 1, 2, 3. Other bits are not tested by this UV setup, and their meaning is unverified.

### vertexRgba

Four interleaved unsigned `(red,green,blue,alpha)` byte groups, one per vertex. `0x1011E4E0` reads the 16 bytes in order and applies the conversions below. Each channel has observed range 0..127 in the file. The reader increments each RGB byte unless it is already 255. Alpha 0 and 255 are preserved; other alpha values become `truncate(min(255, (alpha + 1) * 1.5))`. It then packs runtime color as `(A << 24) | (R << 16) | (G << 8) | B`. The September constants read by the multiply and clamp are the 32-bit floats 1.5 and 255.0. These are encoded intensity values, not four planar arrays or already packed runtime colors.

### copiedParameters

Four bytes read individually into runtime offsets `0x2D..0x30` of the quad. `0x1011E4E0` copies each byte to `+0x2D`, `+0x2E`, `+0x2F` and `+0x30`; no listed reader reads those destinations again, so the client never reads them in the readers listed on this page. Observed values by serialized array index: `[0]` is 0 or 1; `[1]`, `[2]` and `[3]` are each 0, 1 or 2. Their downstream rendering meanings and units are **unverified**; preserve them verbatim rather than interpreting them as padding or inventing enum names.

### textureKey

Sixteen raw bytes used to resolve the quad's texture in the texture registry. `0x1011E4E0` copies all 16 bytes to the quad object at `+0x32`; `0x1011E6D0` passes them to texture resolution, stores the result at `+0x4C`, and returns failure when resolution produces nothing. There are 1,482 distinct keys, lexicographically `20th    em_103_1` through `white   wm      `; examples include `font    font    ` and `menu    keytopHD`. The UV setup returns failure if texture resolution fails. Keys are fixed width and may be entirely occupied without a null terminator.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2,159` of `2,159` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | repeated after the 0-byte payload prefix (as many as fit) | 538,651 | 2,159 |
| `ImageSetPrefix` | repeated after the 0-byte payload prefix (as many as fit) | 505,581 | 2,159 |
| `ImageSetReference` | repeated after the 0-byte payload prefix (as many as fit) | 538,651 | 2,159 |
| `ImageSetBatchTable` | repeated after the 0-byte payload prefix (as many as fit) | 4,309,208 | 2,159 |
| `ImageSetBatch` | repeated after the 0-byte payload prefix (as many as fit) | 8,618,416 | 2,159 |
| `ImageSetQuad` | repeated after the 0-byte payload prefix (as many as fit) | 139,337 | 2,159 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunkName` | `uint8_t[4]` | +0x00 | widely variable | 31,197 distinct; element values 0 .. 255 (0xFF); most common `7F7F7F7F` ×53,538, `20202020` ×10,548, `7F7F7F20` ×8,115 |
| `typeAndLength` | `uint32_t` | +0x04 | widely variable | 0 .. 4294967295 (0xFFFFFFFF), 31,119 distinct; most common `2139062143 (0x7F7F7F7F)` ×53,788, `538976288 (0x20202020)` ×11,887, `0` ×9,864, `545226623 (0x207F7F7F)` ×8,124, `2139062016 (0x7F7F7F00)` ×6,609 |
| `copiedHeader8` | `uint32_t` | +0x08 | widely variable | 0 .. 4294967295 (0xFFFFFFFF), 31,163 distinct; most common `2139062143 (0x7F7F7F7F)` ×53,459, `538976288 (0x20202020)` ×10,593, `0` ×10,357, `545226623 (0x207F7F7F)` ×8,119, `1970169197 (0x756E656D)` ×7,393 |
| `copiedHeader12` | `uint32_t` | +0x0C | widely variable | 0 .. 4294967295 (0xFFFFFFFF), 31,837 distinct; most common `2139062143 (0x7F7F7F7F)` ×51,587, `538976288 (0x20202020)` ×11,681, `0` ×9,676, `2139062016 (0x7F7F7F00)` ×8,794, `545226623 (0x207F7F7F)` ×8,126 |
| `setKey` | `uint8_t[16]` | +0x00 | widely variable | more than 65,536 distinct; element values 0 .. 255 (0xFF); most common `7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F` ×3,679, `007F7F7F7F7F7F7F7F7F7F7F7F7F7F7F` ×3,618, `7F7F7F7F7F7F7F7F7F7F7F7F7F7F0100` ×3,590 |
| `referenceCount` | `uint8_t` | +0x10 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `0` ×125,584, `127 (0x7F)` ×97,470, `32 (0x20)` ×53,468, `1` ×29,160, `110 (0x6E)` ×13,981 |
| `referenceKey` | `uint8_t[16]` | +0x00 | widely variable | more than 65,536 distinct; element values 0 .. 255 (0xFF); most common `7F7F7F7F7F7F7F7F7F7F7F7F7F010002` ×4,244, `007F7F7F7F7F7F7F7F7F7F7F7F7F7F7F` ×4,158, `7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F01` ×3,752 |
| `batchCount` | `uint16_t` | +0x00 | widely variable | 0 .. 65535 (0xFFFF), 3,552 distinct; most common `32639 (0x7F7F)` ×666,071, `8224 (0x2020)` ×278,947, `0` ×244,707, `1` ×81,462, `8319 (0x207F)` ×62,617 |
| `quadCount` | `uint8_t` | +0x00 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `0` ×2,140,477, `127 (0x7F)` ×1,653,710, `32 (0x20)` ×919,152, `1` ×437,363, `110 (0x6E)` ×238,450 |
| `vertexXY` | `int16_t[8]` | +0x00 | widely variable | 48,756 distinct; element values -32768 .. 32639 (0x7F7F); most common `7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F01` ×1,052, `7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F` ×891, `007F7F7F7F7F7F7F7F7F7F7F7F7F7F7F` ×837 |
| `textureWidth` | `int16_t` | +0x10 | widely variable | -32768 .. 32639 (0x7F7F), 1,572 distinct; most common `32639 (0x7F7F)` ×22,152, `8224 (0x2020)` ×8,962, `0` ×7,623, `1` ×2,508, `8319 (0x207F)` ×2,055 |
| `textureHeight` | `int16_t` | +0x12 | widely variable | -32768 .. 32639 (0x7F7F), 1,602 distinct; most common `32639 (0x7F7F)` ×22,508, `8224 (0x2020)` ×9,857, `0` ×7,567, `29806 (0x746E)` ×2,905, `1` ×2,427 |
| `textureLeft` | `int16_t` | +0x14 | widely variable | -32768 .. 32639 (0x7F7F), 1,568 distinct; most common `32639 (0x7F7F)` ×22,250, `8224 (0x2020)` ×9,242, `0` ×7,188, `1` ×2,703, `8319 (0x207F)` ×2,217 |
| `textureTop` | `int16_t` | +0x16 | widely variable | -32768 .. 32639 (0x7F7F), 1,587 distinct; most common `32639 (0x7F7F)` ×22,653, `8224 (0x2020)` ×8,719, `0` ×7,113, `1` ×2,870, `32512 (0x7F00)` ×2,436 |
| `mirrorFlags` | `uint8_t` | +0x18 | widely variable | 0 .. 255 (0xFF), 255 distinct; most common `0` ×33,703, `127 (0x7F)` ×28,671, `32 (0x20)` ×14,196, `1` ×7,006, `101 (0x65)` ×3,758 |
| `vertexRgba` | `uint8_t[16]` | +0x19 | widely variable | 46,460 distinct; element values 0 .. 255 (0xFF); most common `7F7F7F7F7F7F7F7F7F7F7F7F7F7F0100` ×1,250, `7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F01` ×1,165, `007F7F7F7F7F7F7F7F7F7F7F7F7F7F7F` ×1,004 |
| `copiedParameters` | `uint8_t[4]` | +0x29 | widely variable | 14,621 distinct; element values 0 .. 255 (0xFF); most common `7F7F7F7F` ×14,054, `20202020` ×3,125, `7F7F7F20` ×2,059 |
| `textureKey` | `uint8_t[16]` | +0x2D | widely variable | 46,969 distinct; element values 0 .. 255 (0xFF); most common `7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F01` ×1,394, `007F7F7F7F7F7F7F7F7F7F7F7F7F7F7F` ×1,130, `7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F` ×1,127 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunkName` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunkHeader` | `0x10071E00` (+0x4 at 0x10071E08); `0x1011E0B0` (+0x4 at 0x1011E114); `0x1011E4E0` (+0x4 at 0x1011E69E) |
| `copiedHeader8` | `ResourceChunkHeader` | `0x1011E0B0` (+0x8 at 0x1011E11A); `0x1011E4E0` (+0x8 at 0x1011E6AD); `0x1011E6D0` (+0x8 at 0x1011E73B, 0x1011E75E) |
| `copiedHeader12` | `ResourceChunkHeader` | `0x1011E0B0` (+0xC at 0x1011E120); `0x1011E4E0` (+0xC at 0x1011E69B); `0x1011E6D0` (+0xC at 0x1011E710) |
| `setKey` | `ImageSetPrefix` | offset 0: not matched (every plain register read would match) |
| `referenceCount` | `ImageSetPrefix` | none |
| `referenceKey` | `ImageSetReference` | offset 0: not matched (every plain register read would match) |
| `batchCount` | `ImageSetBatchTable` | offset 0: not matched (every plain register read would match) |
| `quadCount` | `ImageSetBatch` | offset 0: not matched (every plain register read would match) |
| `vertexXY` | `ImageSetQuad` | offset 0: not matched (every plain register read would match) |
| `textureWidth` | `ImageSetQuad` | none |
| `textureHeight` | `ImageSetQuad` | none |
| `textureLeft` | `ImageSetQuad` | `0x10071270` (+0x14 at 0x1007187A) |
| `textureTop` | `ImageSetQuad` | `0x10071270` (+0x16 at 0x100718A3, 0x1007190B) |
| `mirrorFlags` | `ImageSetQuad` | none |
| `vertexRgba` | `ImageSetQuad` | none |
| `copiedParameters` | `ImageSetQuad` | none |
| `textureKey` | `ImageSetQuad` | none |

Readers decoded: `0x10071270`, `0x10071E00`, `0x1011DF80`, `0x1011E0B0`, `0x1011E200`, `0x1011E360`, `0x1011E4B0`, `0x1011E4E0`, `0x1011E6D0`, `0x10120290`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26, `0x1011E200` at 0x1011E218, 0x1011E21F, `0x1011E4B0` at 0x1011E4C8, 0x1011E4CF.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Walk resource chunks from byte zero, advancing by the length encoded in each header. Select type `0x31`; its body starts 16 bytes after the header. The image-set readers copy bytes and advance a cursor: no compression, decryption, relative-offset relocation or per-quad alignment is applied. Runtime list nodes, texture pointers, table sentinels and normalized UVs are constructed after reading and are not stored in this disk layout.

This C# example accepts a DAT path, validates each enclosing chunk, walks every image set and prints every quad's position, texture key and first vertex. It reads the variable counts before advancing, and preserves the complete 61-byte record so that colors and the four uninterpreted bytes remain available. `ROM/0/0.DAT` is a small real example: its `ncol` chunk starts at byte 10,864, is 1,616 bytes long, has one reference and 25 one-quad batches; its parsed data ends at chunk-relative byte 1,601, leaving 15 trailing bytes.

```csharp
using System;
using System.IO;
using System.Text;
using System.Buffers.Binary;

byte[] data = File.ReadAllBytes(args[0]);
int sets = 0, batches = 0, quads = 0;
static ushort U16(byte[] b, int p) =>
    BinaryPrimitives.ReadUInt16LittleEndian(b.AsSpan(p, 2));
static short I16(byte[] b, int p) =>
    BinaryPrimitives.ReadInt16LittleEndian(b.AsSpan(p, 2));
static uint U32(byte[] b, int p) =>
    BinaryPrimitives.ReadUInt32LittleEndian(b.AsSpan(p, 4));
static void Need(int p, int n, int end) {
    if (p < 0 || n < 0 || p > end - n)
        throw new InvalidDataException("Truncated resource");
}
for (int at = 0; at < data.Length;) {
    Need(at, 16, data.Length);
    uint packed = U32(data, at + 4);
    int size = (int)((packed >> 7) & 0x7FFFF) * 16;
    if (size < 16) throw new InvalidDataException("Zero chunk length");
    Need(at, size, data.Length);
    int end = at + size;
    if ((packed & 0x7F) == 0x31) {
        Need(at + 16, 17, end);
        string key = Encoding.ASCII.GetString(data, at + 16, 16);
        int refs = data[at + 32], p = at + 33;
        Need(p, refs * 16 + 2, end);
        byte[] referenceKeys = data.AsSpan(p, refs * 16).ToArray();
        p += refs * 16;
        int count = U16(data, p); p += 2;
        sets++; batches += count;
        for (int batch = 0; batch < count; batch++) {
            Need(p, 1, end);
            int leaves = data[p++];
            Need(p, leaves * 61, end);
            for (int q = 0; q < leaves; q++, p += 61) {
                byte[] quad = data.AsSpan(p, 61).ToArray();
                string texture = Encoding.ASCII.GetString(quad, 45, 16);
                Console.WriteLine($"{key} batch={batch} quad={q} at={p} " +
                    $"texture={texture} x0={I16(quad, 0)} y0={I16(quad, 2)}");
                quads++;
            }
        }
        // Ignore the remaining enclosing-chunk bytes; do not require zeros.
        if (end - p > 15)
            throw new InvalidDataException("Unexpected image-set trailing data");
    }
    at = end;
}
Console.WriteLine($"sets={sets} batches={batches} quads={quads}");
```

The example checks bounds and the trailing length. Rendering additionally requires the textures named by the quads, application of the channel conversion above, and the two mirror bits when computing UVs.

## Readers

All addresses below refer to the September image (SHA-256 `471011C89E65DB0FC3E9AD21C9A8BF6E086E0E7C5C86DDDEC0B37BA3C5E28A7F`).

- `0x10071270`: selects the type-49 resource interface and allocates space for the serialized body.
- `0x10071E00`: copies the complete length-encoded serialized chunk into the resource's data area.
- `0x1011DF80`: passes the serialized body to image-set registration.
- `0x10120290`: creates a registry entry, invokes its deserializer, and links the entry.
- `0x1011E0B0`: reads the set key, reference list, batch count and batch table.
- `0x1011E200`: copies a requested number of bytes and advances the source cursor for set-level fields.
- `0x1011E360`: reads a batch's quad count, creates its children, and computes signed coordinate bounds.
- `0x1011E4B0`: copies bytes and advances the source cursor for batch and quad fields.
- `0x1011E4E0`: reads the 61-byte quad, converts its channels, and builds runtime vertex colors.
- `0x1011E6D0`: resolves the quad's texture and computes normalized, optionally mirrored UV endpoints.


<!-- xidats:generated:begin readers -->
- `0x10071270`
- `0x10071E00`
- `0x1011DF80`
- `0x10120290`
- `0x1011E0B0`
- `0x1011E200`
- `0x1011E360`
- `0x1011E4B0`
- `0x1011E4E0`
- `0x1011E6D0`
<!-- xidats:generated:end readers -->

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
| 5312 | `ROM/17/23.DAT` | 262416 | unknown |
| 5313 | `ROM/17/24.DAT` | 263424 | unknown |
| 5314 | `ROM/17/25.DAT` | 263424 | unknown |
| 5315 | `ROM/17/26.DAT` | 263424 | unknown |
| 5316 | `ROM/17/27.DAT` | 263424 | unknown |
| 5317 | `ROM/17/28.DAT` | 262416 | unknown |
| 5318 | `ROM/17/29.DAT` | 263424 | unknown |
| 5319 | `ROM/17/30.DAT` | 262416 | unknown |
| 5320 | `ROM/17/31.DAT` | 263424 | unknown |
| 5321 | `ROM/17/32.DAT` | 263424 | unknown |
| 5322 | `ROM/17/33.DAT` | 263424 | unknown |
| 5323 | `ROM/17/34.DAT` | 263424 | unknown |
| 5324 | `ROM/17/35.DAT` | 263424 | unknown |
| 5325 | `ROM/17/36.DAT` | 262416 | unknown |
| 5326 | `ROM/17/37.DAT` | 263424 | unknown |
| 5327 | `ROM/17/38.DAT` | 263424 | unknown |
| 5328 | `ROM/17/39.DAT` | 263424 | unknown |
| 5329 | `ROM/17/40.DAT` | 263424 | unknown |
| 5330 | `ROM/17/41.DAT` | 263424 | unknown |
| 5331 | `ROM/17/42.DAT` | 262416 | unknown |
| 5332 | `ROM/17/43.DAT` | 262416 | unknown |
| 5333 | `ROM/17/44.DAT` | 263424 | unknown |
| 5334 | `ROM/17/45.DAT` | 263424 | unknown |
| 5335 | `ROM/17/46.DAT` | 263424 | unknown |
| 5336 | `ROM/17/47.DAT` | 263424 | unknown |
| 5337 | `ROM/17/48.DAT` | 263424 | unknown |
| 5338 | `ROM/17/49.DAT` | 263424 | unknown |
| 5339 | `ROM/17/50.DAT` | 263424 | unknown |
| 5340 | `ROM/17/51.DAT` | 263424 | unknown |
| 5341 | `ROM/17/52.DAT` | 263424 | unknown |
| 5342 | `ROM/17/53.DAT` | 263424 | unknown |
| 5343 | `ROM/17/54.DAT` | 263424 | unknown |
| 5344 | `ROM/17/55.DAT` | 263424 | unknown |
| 5345 | `ROM/17/56.DAT` | 263424 | unknown |
| 5346 | `ROM/17/57.DAT` | 263424 | unknown |

2109 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
