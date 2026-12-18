# `Chunk_2E`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1032` files, ids `356..87298` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1032 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10176E80`<br>`0x10071E00`<br>`0x10072030`<br>`0x10073A60`<br>`0x10176ED0`<br>`0x101792F0`<br>`0x1016FCD0`<br>`0x10170E80` |
<!-- xidats:generated:end info -->

## Description

Type `0x2E` stores a zone model: a named mesh asset with a bounding box, a mesh record and submeshes carrying vertices and triangle indices. A resource request that is not already cached enters at `0x100731B0`, which reads its DAT file and passes the bytes to `0x10073430`; that function walks the chunk chain and calls `0x10071270` for each chunk. When the low seven bits of the word at offset 4 equal `0x2E`, the dispatcher initializes a type-specific resource object with `0x10176E80`, whose build slot `0x10176ED0` derives the content length and forwards through `0x101792F0` to `0x1016FCD0`. That last one descrambles the payload (version 5), conditionally permutes 8-byte blocks via `0x10170E80`, and constructs the runtime mesh node, consuming the name at `+0x10`, the record count at `+0x20`, the bounds at `+0x24`, the record slots at `+0x3C` and the geometry. `0x10071E00` copies the complete chunk, including the header, as raw bytes.

On disk the catalogue shows three generations: version 5 (13,004 of 13,697 chunks) stores scrambled content behind an 8-byte transport prefix; versions 4 down to 1 (693 chunks) store the content unscrambled, with the ASCII characters `MMB` in place of the length. The catalogue contains 1,032 files with at least one type-`0x2E` chunk. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Which game feature requests them and when remains unverified.

## Layout

All integers are little endian; floats are IEEE 754 binary32. Structures are packed without implicit alignment. Offsets in the first structure are relative to the chunk start; offsets in the second are relative to the payload, 16 bytes after the enclosing chunk header.

| Layout parameter | Bytes / field |
|---|---:|
| **chunk-header-size** | `16` |
| **header-size** | `60` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    char header_tag[4];            // +0x00
    uint32_t type_and_length;      // +0x04
    uint8_t header_extension[8];   // +0x08
};
struct Chunk2EPayloadHeader {
    uint8_t payload_length[3];     // +0x00
    uint8_t version;               // +0x03
    uint8_t variant;               // +0x04
    uint8_t key;                   // +0x05
    uint8_t scramble_check[2];     // +0x06
    char author_tag[8];            // +0x08
    char name[16];                 // +0x10
    uint32_t record_count;         // +0x20
    float bounds[6];               // +0x24
};
#pragma pack(pop)
```

The fixed 60-byte prefix is followed by `record_count` little-endian 32-bit record slots (nine when `version < 2`), each holding an offset measured from the start of the payload, and then by the records; both are variable-size and are described under Reading / Unpacking. `record_count` is `0` in 415 payloads (400 version 5 with a 60-byte content, plus 15 version 4) and `1` in the other 13,282. Every single-record payload of versions 2 to 5 stores the offset `0x40` in its only slot; the single version-1 payload uses the nine slots `0x1016FCD0` reads when `version < 2`, keeps its record in the fifth slot at `0x60`, and leaves the other eight slots `0`. A slot whose offset is `0` is empty and no record is read from it.

The enclosing header uses `type = wordAt4 & 0x7F` and `chunkBytes = ((wordAt4 >> 7) & 0x7FFFF) * 16`, including its 16 bytes. Walk those lengths from the beginning of the file and select type `0x2E`; the file itself need not start with that type. Reject zero lengths, incomplete headers and chunks extending past EOF.

## Fields

Ranges below come from every chunk on this page: all 1,032 catalogue files were decoded, covering 13,697 type-`0x2E` chunks. Version-5 values are after descrambling, reproduced by the program in Reading / Unpacking; read raw, version-5 payload bytes are scrambled and show arbitrary values. The generated census below instead reports raw on-disk bytes, including scrambled version-5 content. These decoded observations are not limits imposed by the encoding. Payloads occupy 64..741,056 bytes.

### header_tag

Four ASCII bytes at chunk offset `0`. 4,030 distinct tags were observed; the most common are `ent0` (150 chunks), `col_` (103) and `moon` (77). The dispatcher and the load path select chunks by their type alone; `0x10071E00` copies it with the complete chunk; a further role of the tag is **unverified**.

### type_and_length

Little-endian 32-bit word at chunk offset `4`. The low seven bits select the chunk type (`0x2E` observed). Bits `7..25` encode the complete chunk length in 16-byte units, including this 16-byte header: `((word >> 7) & 0x7FFFF) * 16`. Bits `26..31` are `0` in every observed chunk. `0x10072030` tests bit 27, and when it is set skips registering the chunk before setting the bit in its own in-memory copy of the word; that latch state never appears on disk.

### header_extension

Eight bytes at chunk offset `8`. All eight bytes are `0` in every observed chunk. `0x10071E00` copies these bytes with the complete chunk; no separate interpretation was established in the listed readers. Their meaning is **unverified**.

### payload_length

24-bit little-endian length at payload `+0x00`, meaningful for version 5. It counts from the start of the payload and includes the 8-byte transport prefix (`version`, `variant`, `key`, `scramble_check`). Observed `60..728,684`. For every one of the 12,604 single-record version-5 payloads the record walk ends exactly at this length; the payload may extend 0, 4, 8 or 12 bytes further, always zero. `0x10176ED0` derives the payload byte count from the chunk's packed length word, and `0x10170E80` receives this 24-bit value as its length argument. In versions 1 to 4 the same three bytes are the ASCII characters `M`, `M` and `B` (693 payloads) and mark unscrambled storage.

### version

Format version at payload `+0x03`. Observed: `5` (13,004 chunks), `4` (677), `3` (13), `2` (2) and `1` (1). Version 5 payloads are scrambled and carry the 8-byte transport prefix; versions 1 to 4 are stored unscrambled, begin with `MMB` and have a zero `key`. `0x1016FCD0` tests only `version >= 5` for descrambling, and versions below 2 make it force the record count to 9 regardless of the stored value. The single version-1 payload stores `1`; the forced count of `9` makes `0x1016FCD0` read nine slots there, of which only the fifth is non-zero (offset `0x60`, with the other eight `0`), and the record behind it parses to the exact end of that payload.

### variant

Vertex-layout selector at payload `+0x04`. Observed: `1` (13,657 chunks), `2` (39) and `0` (1). Value `2` selects 48-byte vertices with a second three-float vector used by the client's blend setup; every other observed value selects 36-byte vertices. A parser should treat any value other than `2` as the 36-byte layout. `0x1016FCD0` also branches on this value when it derives each submesh's triangle count: values `1` and `3` are treated as triangle strips (`indexCount - 2` triangles) and every other value as a triangle list (`indexCount / 3`).

ffximain's zone notes call this byte the mesh type: 0 and 1 are static meshes (1 drawn as a strip), 2 is vertex-animated and 3 is static with a shader variant. A type-1 mesh can be promoted to type 3 at load when shaders are available and the layer has a shader-variant resource.

**Open question: is a stored variant 3 a strip or a list?** The two readings disagree:

- This page, from the triangle count in `0x1016FCD0`: variants `1` and `3` are counted as strips (`indexCount - 2` triangles).
- ffximain's zone notes, from the primitive type the mesh builder sets: strips (Direct3D primitive type 5) for type 1 and for a type-1 mesh promoted to type 3, but lists (type 4) for types 0 and 2 and for a type 3 stored in the file.

They agree for variants 0, 1 and 2. They differ only for a variant `3` stored on disk, which no catalogued chunk has, so the census cannot settle it. Until the draw path for such a mesh is traced, both readings stand.

### key

Descrambling seed selector at payload `+0x05`; meaningful for version 5 and zero in versions 1 to 4. `0x1016FCD0` descrambles with the 256-byte table at `0x10376AC0`, indexed by `key ^ 0xF0`; all 256 indices occur in the catalogue. `0x10170E80` indexes the block-permutation table at `0x10376DE8` with the same value.

### scramble_check

Two bytes at payload `+0x06`; the XOR step starts at `+0x08`, so they survive it unchanged. In version 5 the first byte equals `key ^ 0xF0` in all 9,153 unpermuted payloads; the pair `0xFF, 0xFF` instead marks the 3,851 payloads whose content is block-permuted. Nothing observed constrains the second byte of unpermuted payloads. In versions 1 to 4 both bytes are `0`. `0x1016FCD0` passes the word containing these bytes to `0x10170E80`, which compares the pair with `0xFFFF` and performs the block permutation when it matches.

### author_tag

Eight ASCII bytes at payload `+0x08`, most likely an authoring tag. 28 distinct values; the values are not listed here because they look like staff user names. Three chunks carry an empty tag; padding is NUL, or the field is exactly full. `0x1016FCD0` includes these bytes in the version-5 XOR and, when selected, the block permutation; a separate use of the decoded tag in the listed readers is **unverified**.

### name

Sixteen ASCII bytes at payload `+0x10`, a space-padded model name: in 13,648 chunks a space follows the text, 49 chunks fill all 16 bytes, and no observed chunk pads with NUL. 7,031 distinct names, all lowercase letters, digits and underscores; examples are `m_jun01_t`, `sunsphere`, `test_chair` and `j02atari`. `0x1016FCD0` stores the field as the runtime node's name.

### record_count

Little-endian 32-bit count at payload `+0x20`. Observed `0` (415 chunks) or `1` (13,282 chunks); version 1 and lower makes `0x1016FCD0` use `9` instead of the stored value. The record slots are read from payload `+0x3C`; with no record the slot table is absent, and a slot holding `0` is empty and skipped.

### bounds

Six little-endian binary32 values at payload `+0x24` forming the model bounding box as `(xmin, xmax, ymin, ymax, zmin, zmax)`. Every observed pair is ordered (`min <= max`; none violated across 82,182 values). Observed values span approximately `-120.426..120.698`. `0x1016FCD0` copies the six values and builds the eight box corners from them.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1,032` of `1,032` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x2E chunk header | 13,697 | 1,032 |
| `Chunk2EPayloadHeader` | once per type-0x2E chunk payload | 13,697 | 1,032 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `header_tag` | `char[4]` | +0x00 | widely variable | 4,030 distinct; element values 32 (0x20) .. 122 (0x7A); most common `"ent0"` ×150, `"col_"` ×103, `"moon"` ×77 |
| `type_and_length` | `uint32_t` | +0x04 | bounded range | 686 (0x2AE) .. 5928622 (0x5A76AE), 2,087 distinct; every value a multiple of 2; most common `686 (0x2AE)` ×415, `8622 (0x21AE)` ×322, `2350 (0x92E)` ×317, `7342 (0x1CAE)` ×209, `27438 (0x6B2E)` ×144 |
| `header_extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `payload_length` | `uint8_t[3]` | +0x00 | widely variable | 3,873 distinct; element values 0 .. 255 (0xFF); most common `4D4D42` ×693, `3C0000` ×400, `1C0400` ×311 |
| `version` | `uint8_t` | +0x03 | small set (5 values) | `1` ×1, `2` ×2, `3` ×13, `4` ×677, `5` ×13,004 |
| `variant` | `uint8_t` | +0x04 | small set (3 values) | `0` ×1, `1` ×13,657, `2` ×39 |
| `key` | `uint8_t` | +0x05 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `0` ×767, `7` ×194, `77 (0x4D)` ×182, `202 (0xCA)` ×143, `51 (0x33)` ×136 |
| `scramble_check` | `uint8_t[2]` | +0x06 | widely variable | 257 distinct; element values 0 .. 255 (0xFF); most common `FFFF` ×3,851, `0000` ×796, `F7CF` ×184 |
| `author_tag` | `char[8]` | +0x08 | widely variable | 2,479 distinct; element values 0 .. 255 (0xFF); most common `"nako" (NUL-padded)` ×370, `036F16102D47455D` ×176, `366B7B99D9671B56` ×172 |
| `name` | `char[16]` | +0x10 | widely variable | 7,835 distinct; element values 0 .. 255 (0xFF); most common `E664941E32101607D226574164E89B90` ×140, `0107AF00F42DD94D66988357D4325E01` ×136, `20E235116F64AB892C501E3F0CB626E6` ×69 |
| `record_count` | `uint32_t` | +0x20 | widely variable | 0 .. 4283051352 (0xFF4A2D58), 1,607 distinct; most common `1` ×678, `1441995732 (0x55F31BD4)` ×208, `3171065158 (0xBD029D46)` ×208, `3060467817 (0xB66B0869)` ×184, `2579886370 (0x99C5F122)` ×181 |
| `bounds` | `float[6]` | +0x24 | widely variable | 9,109 distinct; element values -337965791225648000000000000000000000000 .. 336776045360707000000000000000000000000; most common `461903F339BA4508D0A58CF68EC93B7CE3AA55B39D09BF70` ×71, `3C1940E0402B5261919C813BB92A69BC8119C715AAD24DDC` ×69, `D14772305417DA3DCB98CD0E32A55E239BECF7243C6382FC` ×69 |

Relations found in every record:

- `type_and_length` = 8 × the chunk length in bytes (header included) + 46 in every record.
- `type_and_length` = 8 × the chunk payload length in bytes + 174 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `header_tag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `ResourceChunkHeader` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x1016FCD0` (+0x4 at 0x1016FD7D, 0x1016FD9B, 0x1016FE56, 0x1016FE65 and 13 more); `0x10170E80` (+0x4 at 0x10170EE1, 0x10170EE6); `0x10176ED0` (+0x4 at 0x10176F22) |
| `header_extension` | `ResourceChunkHeader` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF); `0x1016FCD0` (+0x8 at 0x1016FD86, 0x1016FE7B, 0x1016FEBA, 0x1016FECC and 8 more) |
| `payload_length` | `Chunk2EPayloadHeader` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE); `0x1016FCD0` (+0x10 from the chunk start at 0x1016FEF0, 0x1016FF0A, 0x1016FF5A, 0x1016FF74 and 11 more) |
| `version` | `Chunk2EPayloadHeader` | none |
| `variant` | `Chunk2EPayloadHeader` | `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08); `0x10072030` (+0x14 from the chunk start at 0x1007207F, 0x10072091); `0x100731B0` (+0x14 from the chunk start at 0x100731D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10073430` (+0x14 from the chunk start at 0x10073508, 0x10073606); `0x1016FCD0` (+0x4 at 0x1016FD7D, 0x1016FD9B, 0x1016FE56, 0x1016FE65 and 13 more); `0x1016FCD0` (+0x14 from the chunk start at 0x1016FEC0, 0x1016FED5, 0x1016FF24, 0x1016FF3F and 6 more); `0x10170E80` (+0x4 at 0x10170EE1, 0x10170EE6); `0x10176ED0` (+0x4 at 0x10176F22) |
| `key` | `Chunk2EPayloadHeader` | `0x10071270` (+0x15 from the chunk start at 0x100718BB); `0x100731B0` (+0x15 from the chunk start at 0x1007328C); `0x1016FCD0` (+0x5 at 0x1016FE49) |
| `scramble_check` | `Chunk2EPayloadHeader` | `0x10071270` (+0x16 from the chunk start at 0x100718A3, 0x1007190B) |
| `author_tag` | `Chunk2EPayloadHeader` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF); `0x1016FCD0` (+0x8 at 0x1016FD86, 0x1016FE7B, 0x1016FEBA, 0x1016FECC and 8 more); `0x1016FCD0` (+0x18 from the chunk start at 0x1017071A, 0x101707E5, 0x1017088E, 0x1017091E and 1 more) |
| `name` | `Chunk2EPayloadHeader` | `0x100731B0` (+0x10 at 0x100731EE); `0x10073430` (+0x20 from the chunk start at 0x1007358E); `0x10073A60` (+0x20 from the chunk start at 0x10073A9D, 0x10073B10); `0x1016FCD0` (+0x10 at 0x1016FEF0, 0x1016FF0A, 0x1016FF5A, 0x1016FF74 and 11 more); `0x1016FCD0` (+0x20 from the chunk start at 0x1017051C, 0x10170738, 0x10170803, 0x101708A8 and 2 more); `0x10176ED0` (+0x20 from the chunk start at 0x10176F02) |
| `record_count` | `Chunk2EPayloadHeader` | `0x10073430` (+0x20 at 0x1007358E); `0x10073A60` (+0x20 at 0x10073A9D, 0x10073B10); `0x1016FCD0` (+0x20 at 0x1017051C, 0x10170738, 0x10170803, 0x101708A8 and 2 more); `0x1016FCD0` (+0x30 from the chunk start at 0x10170386, 0x10170462, 0x101704FB, 0x1017059E and 2 more); `0x10176ED0` (+0x20 at 0x10176F02) |
| `bounds` | `Chunk2EPayloadHeader` | `0x10071270` (+0x24 at 0x10071319, 0x1007132B, 0x10071361, 0x10071374); `0x10072030` (+0x24 at 0x10072034, 0x1007204F, 0x10072099); `0x100731B0` (+0x34 from the chunk start at 0x100731E5); `0x10073430` (+0x24 at 0x100734F9, 0x10073573, 0x100735E9); `0x10073A60` (+0x24 at 0x10073A6C); `0x1016FCD0` (+0x24 at 0x1017052C, 0x1017053F, 0x10170A58, 0x10170A6B); `0x10176ED0` (+0x24 at 0x10176F36) |

Readers decoded: `0x10071270`, `0x10071E00`, `0x10072030`, `0x100731B0`, `0x10073430`, `0x10073A60`, `0x1016FCD0`, `0x10170E80`, `0x10176E80`, `0x10176ED0`, `0x101792F0`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26, `0x1016FCD0` at 0x1016FE9E, 0x1017011D, 0x101704E9, 0x101704F0.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the enclosing chunk first: the word at offset `4` gives the type (low seven bits) and the total chunk size (`((word >> 7) & 0x7FFFF) * 16`, including the 16-byte header). The payload starts 16 bytes later and begins with the 60-byte `Chunk2EPayloadHeader`.

For version 5 the payload is scrambled and `0x1016FCD0` xor-descrambles each byte from payload `+0x08` up to `payload_length - 1` (the transport prefix and any trailing padding are not touched) before `0x10170E80` permutes 8-byte blocks when `scramble_check` is `0xFF, 0xFF`:

- Descrambling (`0x1016FCD0`): with `s` the 256-byte table at `0x10376AC0`, `state = s[key ^ 0xF0]` and `step = 0`; for every byte at offset `8..payload_length - 1`: take `b = state & 0xFF`; `step += 1; state += step`; xor the byte with `(((b << 8) | b) >> (state & 7)) & 0xFF`; `step += 1; state += step`. `state` and `step` are 32-bit and wrap; both orderings of the two increments per iteration matter and are reproduced in the program below.
- Block permutation (`0x10170E80`, called with the 32-bit word at payload `+0x04`, `payload_length`, `key ^ 0xF0` and the payload pointer): `eax = ((payload_length - 8) & ~0xFF) | ((payload_length - 8) & 0xF0)`; only the low byte is rounded to a multiple of 16. `eax` is then halved with truncation toward zero, and nothing happens when it is `0` or negative. With `ebx = key ^ 0xF0` and `edi` the 256-byte table at `0x10376DE8` indexed by the same value: for `o = 0, 8, 16, ... < eax`, test `edi & 1`, then `ebx += 9`, then `edi += ebx`; when the test was odd, exchange the 8-byte block at `payload + 8 + o` with the 8-byte block at `payload + 8 + o + eax`.

Versions 1 to 4 skip both steps: storage is plain and the length field carries `MMB`.

All value ranges in Fields are after these two steps. Then parse, relative to the payload start:

- Read the effective record count at `+0x20` (or `9` when `version < 2`) and that many 32-bit little-endian slots at `+0x3C`; a slot holding `0` is empty, any other value is a record offset measured from the payload start (versions 2 to 5 store `0x40` in their single slot, the version-1 payload stores `0x60` in its fifth), and validate an offset against the payload before reading the record behind it;
- Each record begins with a 32-bit submesh count, then its own 24-byte box (six binary32 in the same pair order as `bounds`; it equals the payload box in 13,080 of 13,282 records), then a 32-bit value at `+0x1C` (observed `0..15,531`; the client copies it into its runtime record; its meaning is **unverified**), then the submeshes packed from `+0x20`;
- Each submesh begins with a 16-byte ASCII name (`model` 23,118, `effect` 265, `star` 146, an empty name 668, and other tool names; a type word plus a model name such as `model   tur_w2` is common), then a 32-bit word at `+0x10` whose low 28 bits are the vertex count and whose top four bits were observed only as `0`, `2`, `8` or `10` (the client stores those bits into separate runtime flags; their meaning is **unverified**). The vertex array follows, then a 32-bit index count and that many 16-bit indices; the client derives the triangle count from that index count, treating `variant` `1` and `3` as triangle strips (`indexCount - 2` triangles) and every other variant as a triangle list (`indexCount / 3`). The next submesh begins `20 + vertexCount * stride + 4 + 2 * ((indexCount + 1) & ~1)` bytes after this one — the formula reproduces every observed submesh chain, and for version 5 the walk of every single-record payload ends exactly at `payload_length`, as does the chain of the single version-1 payload, whose one record sits in the fifth of its nine read slots.

Vertex stride is 36 bytes, or 48 when `variant == 2`:

- 36 bytes: position `x, y, z` (three binary32), normal `nx, ny, nz` (not unit length; observed length `0..7.45`), a 32-bit color whose common values are the grays `0x80808080` (1,177,377 vertices), `0xFF808080` (430,714) and `0x80666666` (143,275), and texture `u, v` (observed `-3.036..46`);
- 48 bytes: position, then a second three-float vector (observed length `0..0.446`), then normal `nx, ny, nz` (unit length, observed `0.23..1.000001`), then the color and `u, v` as above.

ffximain's zone notes describe how the client uses variant 2, the vertex-animated mesh. The mesh builder reads a position `P` and a vector `D` from each source vertex (on this layout, the position and the second three-float vector) and builds one position buffer per animation frame: frame `j` of `n` is at `P + (j / (n - 1)) × D`, so `D` is the full displacement from the first frame to the last. The frame count is a client setting, not a value in the file: 1, 16 or 32 frames (the retail default of that setting is not established). The same notes say the client finds each submesh's texture by the submesh name, so the 16-byte names are texture keys. Among the fields of a runtime part (one per submesh), the notes list a flag word taken from bit 30 of a file word, which the draw path does not read; that is probably bit 30 of the vertex-count word above. They also list a blend-class word and a cull-override word, but do not say which file bits fill them.

The walk covers 25,736 submeshes, 3,682,923 vertices and 6,892,281 indices. Version-4 record payloads end at the last index plus 0, 4, 8 or 12 bytes (207, 186, 133 and 136 of the 662), and those bytes are not always zero (32 payloads); a parser should stop at the end of the last submesh rather than read to the chunk end.

The decoding tables and steps were checked against September 2026. [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0) has the same table values and a similar decoder; we have not established whether this sample used it.

The following C# console program decodes every type `0x2E` occurrence in resource DAT files supplied as arguments (for example `ROM/2/14.DAT`) and prints the counts and offsets above. The two 256-byte tables are the client's, at image VAs `0x10376AC0` and `0x10376DE8`.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] seedTable = Convert.FromHexString("e2e506a9ed26f44215f4817fde9aded01a982091394948a40a9f4069ecbd81818dad10b8c188150511b1aaf00f1e34e681aacdac0284330a19389ee6734a115dbf857708cdd9960d7978cc35068ef9fe66b9210320291e27ca8682e64507dda9b6d5a203ecad62452dce79bd8f2d1018e60a6faa6f4684329f292cc2f0eb186ff23adcea7b0c812dcceba151772cfb49e890f790ce5c01f35cf441ab04e716cc3a055455dceda4d6bf3f9e0893b5633890f75af0a25f56c80870cb2416ddd274953a1a2a74c49debaf69aa51396594a24b1f1a605239e823ee5839063d226a2dd29125a52e7162a50bc1e56e43497c5846199f4549c64009a2995b7b987fa0d0");
byte[] orderTable = Convert.FromHexString("b8c5f784e45a237bc8901df65d0951c10724ef5b1d739008a5701c225f6bebb006c72a3ad26681db4162f29717fe05efa3dc22b345703e182db4ba0a651d87c312ce8f9df70d50243af3ca706b679cb2c24d6a0ca8fa81a679ebbefe89b7ac7f6543ec565b35da813cab6d28602c5f31ebdf8e0f4ffaa3da127ef1a5d222a00c868c0a0c06c76518cef2a368fe359695a6fa58634159eadd7fd31ba84844ab91fd13b16801ac3a11783033d84e6a89057b068eb086fd9fd7485404aef3061736533fa81153caa195c2cde61f57b47faaf36bf9a027d009eff6687360dc502a250f77b9b0040be1cc353184e622f9c2ab959161d92bb9724e107631660a0b2e83");

foreach (var path in args) Process(path);

void Process(string path)
{
    byte[] file = File.ReadAllBytes(path);
    for (int at = 0; at < file.Length;)
    {
        if (at + 16 > file.Length) { Console.WriteLine($"{path}: incomplete header at {at}"); return; }
        uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(at + 4, 4));
        int length = checked((int)(((word >> 7) & 0x7FFFF) * 16));
        if (length < 16 || at + length > file.Length) { Console.WriteLine($"{path}: bad chunk length at {at}"); return; }
        if ((word & 0x7F) == 0x2E) Dump(path, at, file.AsSpan(at + 16, length - 16));
        at += length;
    }
}

void Dump(string path, int fileOffset, ReadOnlySpan<byte> span)
{
    byte[] p = span.ToArray();
    int version = p[3], variant = p[4];
    int content = version >= 5 ? p[0] | (p[1] << 8) | (p[2] << 16) : p.Length;
    if (version >= 5)
    {
        uint state = seedTable[p[5] ^ 0xF0], step = 0;
        for (int i = 8; i < content && i < p.Length; i++)
        {
            uint b = state & 0xFF;
            state += ++step;
            p[i] ^= (byte)(((b << 8) | b) >> (int)(state & 7));
            state += ++step;
        }
    }
    if (p[6] == 0xFF && p[7] == 0xFF)
    {
        int x = content - 8;
        int half = ((x & ~0xFF) | (x & 0xF0)) >> 1;
        int ebx = p[5] ^ 0xF0, edi = orderTable[p[5] ^ 0xF0];
        for (int o = 0; o < half; o += 8)
        {
            bool swap = (edi & 1) != 0;
            ebx = unchecked(ebx + 9);
            edi = unchecked(edi + ebx);
            if (swap)
                for (int k = 0; k < 8; k++)
                    (p[8 + o + k], p[8 + o + half + k]) = (p[8 + o + half + k], p[8 + o + k]);
        }
    }
    try
    {
        Console.WriteLine($"2E @{fileOffset}: ver {version}, variant {variant}, " +
            $"tag '{Ascii(p, 8, 8)}', name '{Ascii(p, 0x10)}', content {content}, payload {p.Length}");
        int count = (int)U32(p, 0x20);
        if (version < 2) count = 9;
        if (0x3C + 4 * count > p.Length)
            throw new InvalidDataException("record slot table runs past the payload");
        for (int r = 0; r < count; r++)
        {
            int ro = (int)U32(p, 0x3C + 4 * r);
            if (ro == 0) continue;
            if (ro < 0x3C + 4 * count || ro + 0x20 > p.Length)
                throw new InvalidDataException($"record {r} offset {ro} outside the record area");
            int subs = (int)U32(p, ro);
            Console.WriteLine($"  record {r} @{ro}: {subs} submeshes, value {U32(p, ro + 0x1C)}");
            int so = ro + 0x20;
            for (int s = 0; s < subs; s++)
            {
                uint w16 = U32(p, so + 16);
                int vlen = (int)(w16 & 0x0FFFFFFF);
                int stride = variant == 2 ? 48 : 36;
                int ioff = so + 20 + stride * vlen;
                int icnt = (int)U32(p, ioff);
                int tri = variant == 1 || variant == 3 ? icnt - 2 : icnt / 3;
                Console.WriteLine($"    sub '{Ascii(p, so)}': {vlen} vertices, " +
                    $"{icnt} indices, {tri} triangles, flags 0x{w16 >> 28:X}");
                so = ioff + 4 + 2 * ((icnt + 1) & ~1);
                if (so > p.Length) throw new InvalidDataException("submesh chain runs past the payload");
            }
        }
    }
    catch (Exception e) { Console.WriteLine($"  ({path} @{fileOffset} stopped: {e.Message})"); }
}

string Ascii(byte[] p, int at, int len = 16)
{
    int end = at;
    while (end < at + len && p[end] != 0) end++;
    return System.Text.Encoding.ASCII.GetString(p, at, end - at).TrimEnd(' ');
}

uint U32(byte[] p, int at) => BinaryPrimitives.ReadUInt32LittleEndian(p.AsSpan(at, 4));
```

On `ROM/1/20.DAT` the first selected chunk starts at file offset `0x95B70` — the version-5, key `0xDD` example whose first masked byte changes `0x48` to `0x74` (`t`) — and decodes to the model `m_jun01_t` with 5 submeshes; the same file also carries version-4 payloads such as `dn00`. `ROM2/0/28.DAT` contains the block-permuted example `ka_r_rom1` at `0x5BA50` (the permutation decoded it there; its stored bytes are not ASCII) and the variant-0 model `e_irori`. `ROM/0/97.DAT` carries the single version-1 payload `test_chair`, whose nine read slots hold one record offset (`0x60`, in the fifth slot) and whose walk also ends exactly at the payload end.

## Readers

- `0x100731B0` looks up a requested resource, reads its DAT on a cache miss, and passes the bytes to the chunk walker.
- `0x10073430` walks the chunk chain and sends each chunk to the type dispatcher.
- `0x10071270` dispatches on the low seven bits; type `0x2E` selects this resource object.
- `0x10176E80` initializes the type-`0x2E` resource object and installs its build table.
- `0x10071E00` copies the complete chunk, using the length encoded at offset `4`.
- `0x10072030` tests bit 27 of the packed length word and skips registering the chunk when it is set, then sets it in its own copy.
- `0x10073A60` runs the load pass and selects build slot `0x10176ED0` for type-`0x2E` chunks.
- `0x10176ED0` derives the payload byte count from the chunk's packed word and forwards to `0x101792F0`.
- `0x101792F0` resolves the scene target for the chunk and calls `0x1016FCD0`.
- `0x1016FCD0` descrambles version-5 content, walks the records and constructs the runtime mesh node.
- `0x10170E80` permutes 8-byte blocks of version-5 content when the transport bytes indicate it.

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10176E80`
- `0x10071E00`
- `0x10072030`
- `0x10073A60`
- `0x10176ED0`
- `0x101792F0`
- `0x1016FCD0`
- `0x10170E80`
<!-- xidats:generated:end readers -->

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/world.md` (mesh types, primitive types and the vertex-animated mesh).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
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
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 392 | `ROM9/0/2.DAT` | 2091648 | unknown |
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

982 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
