# `Chunk_1F`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `10047` files, ids `0..109133` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 10047 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00`<br>`0x1003FCD0`<br>`0x1003FCE0`<br>`0x1003FCF0`<br>`0x1003FD70`<br>`0x1003FDA0`<br>`0x1003FEE0`<br>`0x10040670`<br>`0x10075520` |
<!-- xidats:generated:end info -->

## Description

Type `0x1F` is a geometry chunk inside a Resource DAT container. The client loads the requested resource through `0x100731B0`, walks its chunks through `0x10073430`, and selects this type through `0x10071270`. Initialization resolves texture references, computes a bounding radius from positions, and copies the vertices into a graphics buffer. The rendering path draws triangles using the stored group counts.

A file in this page's catalogue contains at least one such chunk; it is not a flat array of type-`0x1F` records, and its first chunk need not be type `0x1F`. There are 10,047 catalogue file IDs. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Which game subsystem requests each file and when is unverified.

## Layout

Every type-`0x1F` chunk has a 16-byte common header and an 8-byte payload prefix. After that prefix, the reader locates group counts, texture references, and vertices using the mode and counts in the prefix. Their starts vary by mode, so the remaining payload is also represented below as a byte stream for the all-file census; that byte view does not make each byte a semantic record.

| Layout parameter | Bytes / field |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `8` |
| **record-size** | `1` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    uint8_t header_tag[4];          // chunk +0x00
    uint32_t type_and_length;       // chunk +0x04
    uint8_t header_extension[8];    // chunk +0x08
};

struct Chunk1FPayloadHeader {
    uint16_t packed_radius_mode;    // payload +0x00
    uint16_t initialization_flags;  // payload +0x02
    uint8_t reference_count;        // payload +0x04
    uint8_t additional_group_count; // payload +0x05
    uint16_t triangle_count;        // payload +0x06
};

struct Chunk1FPayloadByte {
    uint8_t value;                  // repeated from payload +0x08 to its end
};
#pragma pack(pop)
```

The two headers are separate fixed regions, not one concatenated record. Their sizes are 16 and 8 bytes. Payload offsets below exclude the common header. The reader treats each group count as a 16-bit word, each texture reference as 16 bytes, and each vertex as 36 bytes: three position floats, three normal floats, one 32-bit color, and two texture-coordinate floats.

Let `mode = packed_radius_mode & 15`, `n = reference_count`, and `c = n + additional_group_count`.

| Mode | Reference start in payload | Vertex start in payload |
|---|---|---|
| `5`, `6` | `8 + countBytes(c)` | reference start + `16*n` |
| `7`, with `n != 0` | `8 + countBytes(c)` | reference start + `16*n` |
| `7`, with `n == 0` | `8` | `8` |
| All other values | `16` | `80` |

Here `countBytes(c)` is `2*c` if `c` is divisible by four, otherwise `2*(c - c%4) + 6`. This is the exact offset calculation in `0x1003FCF0`; it is not a conventional alignment operation. In modes `5` and `6`, and mode `7` with references, the helper reserves `countBytes(c)` bytes from payload offset `8`. `0x10040670` reads one count word per referenced group and, when `additional_group_count` is nonzero, reads one more at index `reference_count`; behavior with an additional count greater than one is unverified. For mode `7` with no references, the offset helper adds no count-table length: both the returned reference start and vertex start are payload offset `8`. The renderer obtains the group-count address independently at payload offset `8`, so these views can overlap. For modes outside `5..7`, the group-count address is still payload offset `8`, while the reference and vertex starts are `16` and `80`.

There are `n` texture references from the calculated reference start and `3 * triangle_count` vertices from the vertex start. For modes outside `5..7`, bytes `8..15` are skipped by the reference and vertex offset helpers; the group-count address remains at byte `8`, and the reference region begins at byte `16` before the vertices at byte `80`. The chunk copier retains the complete chunk. Bytes not assigned to a count, reference, or vertex view remain in that copied payload; no padding meaning is assumed for them.

## Fields

The all-file census below measures each declared fixed header field over every type-`0x1F` chunk and measures the variable tail as bytes from payload offset `8` to the end of each payload. The mode-dependent group-count, reference, and vertex fields are documented from the September readers and real file layout; their individual value distributions are unverified because the census byte stream does not assign those changing offsets to separate fields. Values in the byte-stream census are not ranges for any one of those semantic fields.

### header_tag

Four bytes at chunk offset `0`. `0x10071E00` copies them as part of the complete chunk; `0x10073430` selects chunk type from the word at `+4` and does not use this tag to dispatch. The all-file census classifies the four-byte value as widely variable. Observed element range from `32` (`0x20`) to `127` (`0x7F`), across `5,137` distinct values. Its most common values are `67702020` (`2,134`), `70702020` (`1,872`), and `676C3031` (`1,108`). The meaning of individual tags is unverified.

### type_and_length

Little-endian word at chunk offset `4`. `0x10073430` selects the type from bits `0..6`; for this page the value is `31` (`0x1F`). That reader and `0x10071E00` calculate the total chunk length from bits `7..25` as `((word >> 7) & 0x7FFFF) * 16`; the length includes the 16-byte header. These operations do not use bits `26..31`. The all-file census classifies the full word as widely variable. Observed values range from `1183` (`0x49F`) to `2915615` (`0x2C7D1F`), across `404` distinct values. Observed values include `7327` (`25,226` chunks), `2207` (`10,790`), `14239` (`4,573`), `111007` (`2,960`), and `55711` (`2,672`). These are full-word values, not decoded chunk lengths.

### header_extension

Eight bytes at chunk offset `8`. `0x10071E00` copies them as part of the complete chunk; the listed type-`0x1F` readers do not interpret them. The all-file census classifies the array as always zero. Its bytes are all zero in every record. Their meanings are unverified.

### packed_radius_mode

Unsigned 16-bit word at payload offset `0`. `0x1003FCD0` returns its upper 12 bits as the stored radius by shifting right four; `0x1003FCF0` and `0x1003FD70` use the low nibble to select reference and vertex offsets. `0x1003FEE0` recomputes the upper bits from the vertex bounding box while preserving the low nibble, and can change modes `5` or `6` to `7` after its validity checks. The all-file census reports a small set of three full-word values. Observed values are `3` (`217` chunks), `5` (`80`), and `6` (`71,026`). The stored radius bits are therefore zero in these files. The radius uses the coordinate unit of the positions; its physical game-world unit is unverified.

### initialization_flags

Unsigned 16-bit flags at payload offset `2`. `0x1003FEE0` returns early if either bit in mask `0x8080` is set and sets both after initialization. `0x10040670` tests bit `0` to select graphics states. The all-file census classifies the disk word as always zero: it is `0` in all `71,323` records. The meanings of other bits and the visual effect of the state selection are unverified.

### reference_count

Unsigned byte at payload offset `4`, counting 16-byte texture references. `0x1003FEE0` resolves this many entries; `0x1003FD70` uses it to advance the vertex start in modes `5..7`; `0x10040670` loops over this many textured groups. The all-file census reports a small set of seven values. Observed values are `0` (`2,700` chunks), `1` (`68,038`), `2` (`232`), `3` (`274`), `6` (`32`), `8` (`44`), and `13` (`3`).

### additional_group_count

Unsigned byte at payload offset `5`. `0x1003FCF0` adds its full value to `reference_count` when calculating the reserved count-region size. `0x10040670` tests it as a gate for an additional untextured group, reads the next group count when nonzero, and does not loop by this value. The all-file census reports a small set of two values. Observed values are `0` (`68,229` chunks) and `1` (`3,094`).

### triangle_count

Unsigned 16-bit total at payload offset `6`, measured in triangles. `0x1003FDA0` examines three vertex positions per triangle to calculate the bounding radius; `0x1003FEE0` sizes and initializes that many vertices; `0x10040670` uses it when handling the remaining ungrouped triangles. The all-file census classifies the word as widely variable. Observed values range from `1` to `3374` (`0xD2E`), across `290` distinct values. Observed values include `8` (`25,288` chunks), `2` (`11,061`), `16` (`4,640`), `128` (`3,272`), and `64` (`2,831`).

### group_triangle_count

Unsigned 16-bit triangle count at payload offset `8 + 2*i` for group index `i`, when that group-count entry is present. `0x1003FCE0` returns the start of this table. `0x10040670` passes each selected count to the triangle-list draw call and advances the vertex start by three times the count. For modes `5` and `6`, `0x1003FEE0` sums the first `reference_count` words and compares that sum with `3 * triangle_count`. Its individual value distribution is unverified; the all-file byte census covers these bytes together with the other mode-dependent regions.

### texture_reference

A 16-byte texture reference at the calculated reference start. `0x1003FEE0` passes each entry to `0x10075520`; that resolver compares bytes `8..15` during its fallback search and replaces the first four bytes with a runtime reference. Do not treat the entry as a NUL-terminated string or retain the overwritten runtime pointer as an on-disk ID. Its individual value distribution and the namespace represented by its two halves are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### position_x

Float at vertex offset `0`, the x position. `0x1003FDA0` compares it when computing the position bounding box, and `0x1003FEE0` copies it with the vertex into graphics storage. Its physical coordinate unit and individual value distribution are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### position_y

Float at vertex offset `4`, the y position. `0x1003FDA0` compares it when computing the position bounding box, and `0x1003FEE0` copies it with the vertex into graphics storage. Its physical coordinate unit and individual value distribution are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### position_z

Float at vertex offset `8`, the z position. `0x1003FDA0` compares it when computing the position bounding box, and `0x1003FEE0` copies it with the vertex into graphics storage. Its physical coordinate unit and individual value distribution are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### normal_x

Float at vertex offset `12`, the x component of the vertex normal. `0x1003FEE0` copies it with the vertex into graphics storage; the listed readers do not apply a component-specific transform. Its individual value distribution and unit are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### normal_y

Float at vertex offset `16`, the y component of the vertex normal. `0x1003FEE0` copies it with the vertex into graphics storage; the listed readers do not apply a component-specific transform. Its individual value distribution and unit are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### normal_z

Float at vertex offset `20`, the z component of the vertex normal. `0x1003FEE0` copies it with the vertex into graphics storage; the listed readers do not apply a component-specific transform. Its individual value distribution and unit are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### packed_color

Unsigned 32-bit packed color at vertex offset `24`. `0x1003FEE0` copies it unchanged unless the brightness option is active; then it doubles each byte independently and saturates each at `255`. Its individual value distribution and channel ordering are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### texture_u

Float at vertex offset `28`, the U texture coordinate. `0x1003FEE0` copies it unchanged into graphics storage; this initialization path does not rescale it by texture size. Its coordinate unit and individual value distribution are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### texture_v

Float at vertex offset `32`, the V texture coordinate. `0x1003FEE0` copies it unchanged into graphics storage; this initialization path does not rescale it by texture size. Its coordinate unit and individual value distribution are unverified; the all-file byte census covers its bytes together with the other mode-dependent regions.

### value

Byte in the mode-dependent payload stream starting at payload offset `8`. `0x10071E00` copies the complete chunk, while `0x1003FEE0`, `0x10040670`, and `0x10075520` use the field-specific offsets described above. The all-file census classifies this byte view as contiguous. Observed values range from `0` to `255` (`0xFF`), with `256` distinct values. Observed values include `0` (`144,923,551` bytes), `128` (`41,766,492`), `63` (`26,025,533`), `62` (`11,550,679`), and `191` (`10,425,209`). This aggregate is not a value range for an individual count, reference, or vertex field.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`10,047` of `10,047` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x1F chunk header | 71,323 | 10,047 |
| `Chunk1FPayloadHeader` | once per type-0x1F chunk payload | 71,323 | 10,047 |
| `Chunk1FPayloadByte` | repeated after the 8-byte payload prefix (as many as fit) | 401,454,184 | 10,047 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `header_tag` | `uint8_t[4]` | +0x00 | widely variable | 5,137 distinct; element values 32 (0x20) .. 127 (0x7F); most common `67702020` ×2,134, `70702020` ×1,872, `676C3031` ×1,108 |
| `type_and_length` | `uint32_t` | +0x04 | widely variable | 1183 (0x49F) .. 2915615 (0x2C7D1F), 404 distinct; most common `7327 (0x1C9F)` ×25,226, `2207 (0x89F)` ×10,790, `14239 (0x379F)` ×4,573, `111007 (0x1B19F)` ×2,960, `55711 (0xD99F)` ×2,672 |
| `header_extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `packed_radius_mode` | `uint16_t` | +0x00 | small set (3 values) | `3` ×217, `5` ×80, `6` ×71,026 |
| `initialization_flags` | `uint16_t` | +0x02 | always zero | `0` |
| `reference_count` | `uint8_t` | +0x04 | small set (7 values) | `0` ×2,700, `1` ×68,038, `2` ×232, `3` ×274, `6` ×32, `8` ×44, `13 (0xD)` ×3 |
| `additional_group_count` | `uint8_t` | +0x05 | small set (2 values) | `0` ×68,229, `1` ×3,094 |
| `triangle_count` | `uint16_t` | +0x06 | widely variable | 1 .. 3374 (0xD2E), 290 distinct; most common `8` ×25,288, `2` ×11,061, `16 (0x10)` ×4,640, `128 (0x80)` ×3,272, `64 (0x40)` ×2,831 |
| `value` | `uint8_t` | +0x00 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `0` ×144,923,551, `128 (0x80)` ×41,766,492, `63 (0x3F)` ×26,025,533, `62 (0x3E)` ×11,550,679, `191 (0xBF)` ×10,425,209 |

Relations found in every record:

- `type_and_length` = 8 × the chunk length in bytes (header included) + 31 in every record.
- `type_and_length` = 8 × the chunk payload length in bytes + 159 in every record.
- `type_and_length` = 8 × the record count + 223 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `header_tag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `ResourceChunkHeader` | `0x1003FDA0` (+0x4 at 0x1003FE1C, 0x1003FE28, 0x1003FE5D, 0x1003FE67); `0x10040670` (+0x4 at 0x1004067C, 0x100407C4, 0x10040A76, 0x10040B36); `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `header_extension` | `ResourceChunkHeader` | `0x1003FDA0` (+0x8 at 0x1003FE33, 0x1003FE3F, 0x1003FE6E, 0x1003FE7A); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `packed_radius_mode` | `Chunk1FPayloadHeader` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE) |
| `initialization_flags` | `Chunk1FPayloadHeader` | none |
| `reference_count` | `Chunk1FPayloadHeader` | `0x1003FDA0` (+0x4 at 0x1003FE1C, 0x1003FE28, 0x1003FE5D, 0x1003FE67); `0x10040670` (+0x4 at 0x1004067C, 0x100407C4, 0x10040A76, 0x10040B36); `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08); `0x100731B0` (+0x14 from the chunk start at 0x100731D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10073430` (+0x14 from the chunk start at 0x10073508, 0x10073606) |
| `additional_group_count` | `Chunk1FPayloadHeader` | `0x10071270` (+0x15 from the chunk start at 0x100718BB); `0x100731B0` (+0x15 from the chunk start at 0x1007328C) |
| `triangle_count` | `Chunk1FPayloadHeader` | `0x10071270` (+0x16 from the chunk start at 0x100718A3, 0x1007190B) |
| `value` | `Chunk1FPayloadByte` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x1003FCD0`, `0x1003FCE0`, `0x1003FCF0`, `0x1003FD70`, `0x1003FDA0`, `0x1003FEE0`, `0x10040670`, `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`, `0x10075520`. Block copies (a field may move without a displacement read): `0x1003FEE0` at 0x1003FF70, 0x10040182, 0x10040189, `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All numeric fields are little-endian, and floats are IEEE-754 binary32. Walk the Resource chunk chain by its encoded lengths, checking the low seven type bits for `0x1F`. The copy routine places the complete disk chunk at runtime object offset `0x20`; consequently a runtime access at `0x30` reads payload offset `0`. Runtime object offsets are not disk offsets. There is no decompression or decryption in this chunk's copy/initialization path.

Apply the mode-dependent offset rules to the original disk mode before reading references and vertices. Keep the disk bytes immutable: initialization mutates the mode/radius word, flag word, reference slots, and sometimes colors. The following C# parser prints each chunk's header counts, group-count words, texture entries, and vertices. Its length checks reject truncated regions. It leaves bytes not assigned to those views uninterpreted. Call it with the bytes of a Resource DAT file.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static class Chunk1FReader
{
    static ushort U16(ReadOnlySpan<byte> b, int at) =>
        BinaryPrimitives.ReadUInt16LittleEndian(b.Slice(at, 2));
    static uint U32(ReadOnlySpan<byte> b, int at) =>
        BinaryPrimitives.ReadUInt32LittleEndian(b.Slice(at, 4));
    static float F32(ReadOnlySpan<byte> b, int at) =>
        BitConverter.Int32BitsToSingle((int)U32(b, at));

    public static int ReadResource(ReadOnlySpan<byte> file, TextWriter output)
    {
        int found = 0;
        for (int at = 0; at < file.Length;)
        {
            if (file.Length - at < 16) throw new FormatException("short header");
            uint word = U32(file, at + 4);
            int length = (int)(((word >> 7) & 0x7FFFF) * 16);
            if (length < 16 || length > file.Length - at)
                throw new FormatException("bad chunk length");
            if ((word & 127) == 0x1F)
            {
                var p = file.Slice(at + 16, length - 16);
                if (p.Length < 8) throw new FormatException("short payload");
                int mode = U16(p, 0) & 15;
                int n = p[4], extra = p[5], triangles = U16(p, 6);
                int groupCountCount = n + (extra == 0 ? 0 : 1);
                int refs, vertexAt;
                if (mode >= 5 && mode <= 7)
                {
                    bool countsAffectOffsets = mode != 7 || n != 0;
                    int offsetCount = n + extra;
                    int countBytes = !countsAffectOffsets ? 0 :
                        (offsetCount % 4 == 0 ? 2 * offsetCount :
                            2 * (offsetCount - offsetCount % 4) + 6);
                    refs = 8 + countBytes;
                    vertexAt = refs + 16 * n;
                }
                else { refs = 16; vertexAt = 80; }
                if (p.Length < 8 + 2 * groupCountCount)
                    throw new FormatException("short count table");
                for (int i = 0; i < groupCountCount; i++)
                    output.WriteLine($"group {i}: {U16(p, 8 + 2 * i)} triangles");
                int vertexCount = 3 * triangles;
                if (refs > p.Length - 16 * n ||
                    vertexAt > p.Length - 36 * vertexCount)
                    throw new FormatException("short references or vertices");
                output.WriteLine($"chunk {at}: mode {mode}, flags {U16(p, 2)}, " +
                    $"radius {U16(p, 0) >> 4}, references {n}, extra {extra}, triangles {triangles}");
                for (int i = 0; i < n; i++)
                    output.WriteLine(Convert.ToHexString(p.Slice(refs + 16 * i, 16)));
                for (int i = 0; i < vertexCount; i++)
                {
                    int v = vertexAt + 36 * i;
                    output.WriteLine($"{F32(p,v)} {F32(p,v+4)} {F32(p,v+8)}; " +
                        $"{F32(p,v+12)} {F32(p,v+16)} {F32(p,v+20)}; " +
                        $"{U32(p,v+24):X8}; {F32(p,v+28)} {F32(p,v+32)}");
                }
                found++;
            }
            at += length;
        }
        return found;
    }
}
```

The group-count address remains at payload offset `8` even when a mode-specific reference or vertex start differs. In mode `7` with no references, the reader's vertex start also equals `8`, so a parser must preserve the two views instead of assuming they are disjoint. The listed readers do not decode any bytes left outside the count, reference, and vertex spans.

## Readers

- `0x100731B0` loads a requested Resource DAT when it is not already cached.
- `0x10073430` walks chunks and builds the resource hierarchy.
- `0x10071270` dispatches selector `31` to the type-`0x1F` resource.
- `0x10071E00` copies the complete chunk using its encoded byte length.
- `0x1003FCD0` extracts the packed radius by shifting the 16-bit word right four bits.
- `0x1003FCE0` returns the group-count region at payload offset `8`.
- `0x1003FCF0` calculates the reference-region address from the mode and counts.
- `0x1003FD70` calculates the start of the vertex array.
- `0x1003FDA0` computes half the diagonal of the vertex position bounding box.
- `0x1003FEE0` checks the mode, initializes references, radius and vertex storage, and sets initialization flags.
- `0x10040670` draws triangle groups using the count table and rendering flags.
- `0x10075520` resolves a 16-byte texture entry into a runtime reference.

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10071E00`
- `0x1003FCD0`
- `0x1003FCE0`
- `0x1003FCF0`
- `0x1003FD70`
- `0x1003FDA0`
- `0x1003FEE0`
- `0x10040670`
- `0x10075520`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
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
| 371 | `ROM/1/60.DAT` | 883072 | unknown |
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
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 393 | `ROM/1/75.DAT` | 1073024 | unknown |
| 394 | `ROM/1/76.DAT` | 1400928 | unknown |
| 395 | `ROM/1/77.DAT` | 1242144 | unknown |
| 396 | `ROM/1/78.DAT` | 796880 | unknown |
| 397 | `ROM/1/79.DAT` | 803696 | unknown |
| 398 | `ROM/1/80.DAT` | 796608 | unknown |
| 399 | `ROM/1/81.DAT` | 1142944 | unknown |
| 400 | `ROM/1/82.DAT` | 1263024 | unknown |
| 401 | `ROM/1/83.DAT` | 1395712 | unknown |
| 402 | `ROM/1/84.DAT` | 1133792 | unknown |
| 403 | `ROM/1/85.DAT` | 649328 | unknown |
| 404 | `ROM/1/86.DAT` | 703296 | unknown |
| 405 | `ROM/1/87.DAT` | 648112 | unknown |
| 406 | `ROM/1/88.DAT` | 595216 | unknown |
| 407 | `ROM/1/89.DAT` | 1002048 | unknown |
| 408 | `ROM/1/90.DAT` | 796864 | unknown |
| 409 | `ROM/1/91.DAT` | 785040 | unknown |
| 411 | `ROM/1/93.DAT` | 1060864 | unknown |
| 415 | `ROM/1/94.DAT` | 349184 | unknown |
| 416 | `ROM/1/95.DAT` | 1458672 | unknown |
| 417 | `ROM/1/96.DAT` | 1447856 | unknown |

9997 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked a88ca0951adcd8b00b8a9b07c1a11adbd6c72598b00d60ed94b64414873983c7 -->
