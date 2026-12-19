# `Chunk_5B`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `32922..32922` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

`Chunk_5B` is a resource-container chunk type used by the Mog House area resource. The room initializer at `0x101D47E0` loads resource id `0x809A` (file id `32922`) through the resource loader at `0x100732A0`, asks the loaded resource tree for a type-`0x5B` resource through `0x10072380` with an empty tag filter, and caches the returned object pointer. The resource factory at `0x10071360` has no dedicated case for type `0x5B`: it takes the default allocation path, and `0x10071EF0` copies the complete chunk, header included, into the resource object at `+0x20`, so the payload begins at object offset `+0x30`.

The payload is a plant model lookup table. The lookup function at `0x101D7580` reads a 32-bit offset from the payload row-offset array and returns the model number at the requested row and column. The furniture update at `0x101CF120` calls it at `0x101CF26B` with row `attributes[4] - 1` and column `attributes[0]`, compares the result with `999` (`0x3E7`), and skips plant model creation on `999`. Any other result is passed to `0x101CE4C0`, which maps a value below `0x100` to resource id `0x809F + value`.

The catalogue contains one file with this chunk type, id `32922` (`ROM/74/21.DAT`, 9,056 bytes), holding one type-`0x5B` chunk tagged `mode`. The catalogue does not mark the file as seen loaded; the lookup from `0x101D47E0` supplies its fixed reachability entry. No other file in the install contains this chunk type, so the handling of other tags or table sizes is unverified.

## Layout

All integers are little endian. The chunk starts with the common 16-byte resource-chunk header. The 36-byte payload header follows immediately, then eight 52-byte `PlantModelTable` records. The PS2 type data names the payload header `PlantModelTableHeader` and the records `PlantModelTable` (PS2 names).

| Layout parameter | Bytes / field |
|---|---:|
| **chunk-header-size** | `16` |
| **header-size** | `36` |
| **record-size** | `52` |
| **record-count-field** | `tableCount` |

```cpp
#pragma pack(push, 1)
struct Chunk5BHeader {
    char headerTag[4];          // +0x00
    uint32_t typeAndLength;     // +0x04
    uint8_t headerExtension[8]; // +0x08
};

struct PlantModelTableHeader {  // PS2 name
    uint32_t tableCount;        // +0x00 (PS2 name tbl_num)
    uint32_t tableOffsets[8];   // +0x04 (PS2 name tbl_list)
};

struct PlantModelTable {        // PS2 name
    uint32_t modelCount;        // +0x00 (PS2 name step_num)
    uint32_t modelNumbers[12];  // +0x04 (PS2 name model_no)
};
#pragma pack(pop)
```

The declared fixed sizes `tableOffsets[8]` and `modelNumbers[12]` match the only catalogued chunk; the count fields give the number of entries. After the eight 52-byte tables the payload ends with 12 zero bytes at payload offsets `+0x1C4` through `+0x1CF`, which no listed reader reads.

## Fields

Offsets are relative to the named structure. The census covers the single type-`0x5B` chunk in the single catalogued file.

### headerTag

Four bytes at chunk offset `+0x00`. In the single chunk they spell `mode` (`6D 6F 64 65`). `0x10073520` reads the type and length from the word at `+0x04`, not this tag. `0x10071EF0` copies these bytes with the complete chunk into the resource object at `+0x20`. `0x10072380` searches with an empty tag filter, which the matching helper `0x100723B0` treats as accepting any tag, so this path does not compare the tag. Its meaning is unverified.

### typeAndLength

Little-endian 32-bit word at chunk offset `+0x04`. Bits `0..6` hold the chunk type (`0x5B`); bits `7..25` hold the complete chunk length in 16-byte units, so `((typeAndLength >> 7) & 0x7FFFF) * 16` bytes including the 16-byte header. The single chunk's value is `3931` (`0xF5B`): type `0x5B` and length `480` bytes, leaving a `464`-byte payload. `0x10073520` masks the low seven bits and shifts the length field to advance through the chunk chain and to create each resource; `0x10071360` switches on the same seven bits and selects the default allocation for type `0x5B`; `0x10071EF0` uses the length field to size its copy. Bits `26..31` are zero here and are not used by these operations.

### headerExtension

Eight bytes at chunk offset `+0x08`. All eight bytes are zero in the single chunk. `0x10071EF0` copies them with the complete chunk. No listed reader interprets them, and their meaning is unverified.

### tableCount

Little-endian 32-bit word at payload offset `+0x00`. The PS2 type data names this word `tbl_num` (PS2 name). The census finds `8` in the single payload. No listed reader reads this word: `0x101D7580` indexes the following offset array by row without consulting it, and the other listed readers either copy the payload through `0x10071EF0` or select the resource through `0x10071360`. The generated `+0x10` matches for `0x100732A0`, `0x101CF120` and `0x101D7580` are reads of runtime object fields, not this payload word. Its role as the count of following offsets and tables is consistent with the data and the PS2 name but is unverified.

### tableOffsets

Eight little-endian 32-bit offsets beginning at payload offset `+0x04`; the count field gives the number of entries. In the single payload they are `36`, `88`, `140`, `192`, `244`, `296`, `348` and `400` (`0x24` through `0x190`), each 52 bytes after the previous. Each value is a byte offset from the payload start to a `PlantModelTable` record. `0x101D7580` clamps a negative row to `0`, loads the row's dword at object offset `+0x34 + row*4` (payload offset `+0x04 + row*4`), and adds it to the payload base to address the selected table. The generated `+0x14` matches in other listed readers are reads of runtime object fields, not this payload array; `0x101D7580` uses displacement `+0x34` against the object pointer.

### modelCount

Little-endian 32-bit word at record offset `+0x00` of each 52-byte `PlantModelTable`. The PS2 type data names this word `step_num` (PS2 name). The census finds `12` in all 8 records. No listed reader reads it: `0x101D7580` reads `modelNumbers` at `+0x04 + column*4` without consulting this value. Its role as the count of model numbers is consistent with the data and the PS2 name but is unverified.

### modelNumbers

Twelve little-endian 32-bit model numbers at record offsets `+0x04` through `+0x33`; the PS2 type data names this array `model_no` (PS2 name). `0x101D7580` reads the entry at `payload + rowOffset + 4 + column*4` with no bounds check on `column`. `0x101CF120` calls it at `0x101CF26B` with row `attributes[4] - 1` and column `attributes[0]`, compares the result with `999` (`0x3E7`), and skips plant model creation on `999`; any other value is passed to `0x101CE4C0`, which maps a value below `0x100` to resource id `0x809F + value`. In all eight records the first two columns hold `999`; the remaining values lie in the ranges 156 through 175 and 226 through 245.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk5BHeader` | once per type-0x5B chunk header | 1 | 1 |
| `PlantModelTableHeader` | once per type-0x5B chunk payload | 1 | 1 |
| `PlantModelTable` | repeated after the 36-byte payload prefix (`tableCount` records) | 8 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `headerTag` | `char[4]` | +0x00 | constant | `"mode"` |
| `typeAndLength` | `uint32_t` | +0x04 | constant | `3931 (0xF5B)` |
| `headerExtension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `tableCount` | `uint32_t` | +0x00 | constant | `8` |
| `tableOffsets` | `uint32_t[8]` | +0x04 | constant | `24000000580000008C000000C0000000F4000000280100005C01000090010000` |
| `modelCount` | `uint32_t` | +0x00 | constant | `12 (0xC)` |
| `modelNumbers` | `uint32_t[12]` | +0x04 | small set (8 values) | `E7030000E70300009C0000009C0000009C0000009D0000009D0000009D0000009D0000009E0000009F000000A0000000` ×1, `E7030000E7030000A1000000A1000000A1000000A2000000A2000000A2000000A2000000A3000000A4000000A5000000` ×1, `E7030000E7030000A6000000A6000000A6000000A7000000A7000000A7000000A7000000A8000000A9000000AA000000` ×1, `E7030000E7030000AB000000AB000000AB000000AC000000AC000000AC000000AC000000AD000000AE000000AF000000` ×1, `E7030000E7030000E2000000E2000000E2000000E3000000E3000000E3000000E3000000E4000000E5000000E6000000` ×1, `E7030000E7030000E7000000E7000000E7000000E8000000E8000000E8000000E8000000E9000000EA000000EB000000` ×1, `E7030000E7030000EC000000EC000000EC000000ED000000ED000000ED000000ED000000EE000000EF000000F0000000` ×1, `E7030000E7030000F1000000F1000000F1000000F2000000F2000000F2000000F2000000F3000000F4000000F5000000` ×1 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `headerTag` | `Chunk5BHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `Chunk5BHeader` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `headerExtension` | `Chunk5BHeader` | `0x100723B0` (+0x8 at 0x10072457); `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF); `0x101CF120` (+0x8 at 0x101CF22C, 0x101CF247); `0x101D47E0` (+0x8 at 0x101D4809, 0x101D482A) |
| `tableCount` | `PlantModelTableHeader` | `0x100732A0` (+0x10 from the chunk start at 0x100732DE); `0x101CF120` (+0x10 from the chunk start at 0x101CF138, 0x101CF153, 0x101CF171, 0x101CF17A and 1 more); `0x101D7580` (+0x10 from the chunk start at 0x101D758A) |
| `tableOffsets` | `PlantModelTableHeader` | `0x10071360` (+0x14 from the chunk start at 0x1007196A); `0x10071EF0` (+0x4 at 0x10071EF8); `0x100723B0` (+0x14 from the chunk start at 0x10072433, 0x10072477); `0x100732A0` (+0x14 from the chunk start at 0x100732C1); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713); `0x10073520` (+0x14 from the chunk start at 0x100735F8, 0x100736F6); `0x101CF120` (+0x14 from the chunk start at 0x101CF260) |
| `modelCount` | `PlantModelTable` | offset 0: not matched (every plain register read would match) |
| `modelNumbers` | `PlantModelTable` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |

Readers decoded: `0x10071360`, `0x10071EF0`, `0x10072380`, `0x100723B0`, `0x100730A0`, `0x100732A0`, `0x10073520`, `0x101CE4C0`, `0x101CF120`, `0x101D47E0`, `0x101D7580`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 32922 | `mode` | 8,560 | 464 | Eight rows of twelve model numbers, twelve trailing zero bytes |

Walk the resource chunk chain: each chunk starts with a 16-byte header; `type = littleEndianWord(offset + 4) & 0x7F` and `length = ((littleEndianWord(offset + 4) >> 7) & 0x7FFFF) * 16`, including the header. A type-`0x5B` chunk has a payload of `length - 16` bytes immediately after the header. In the only catalogued file, the type-`0x5B` chunk starts at file offset `8560`, and its 464-byte payload starts at file offset `8576`.

Read `tableCount` at payload `+0x00`. Read `tableCount` little-endian 32-bit row offsets starting at payload `+0x04`. Each row offset points from the payload start to a table holding a 32-bit model count followed by that many 32-bit model numbers. To look up a row and column as the client does, clamp a negative row to `0`, read the row offset at payload `+0x04 + 4*row`, and read the model number at payload `+rowOffset + 4 + 4*column`. No compression, encryption or byte shuffling is applied to this chunk.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint U32(byte[] data, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(offset, 4));

static void DumpChunk5B(string path)
{
    byte[] data = File.ReadAllBytes(path);
    for (int at = 0; at < data.Length;)
    {
        uint word = U32(data, at + 4);
        int type = (int)(word & 0x7F);
        int length = (int)(((word >> 7) & 0x7FFFF) * 16);
        if (length < 16 || at + length > data.Length)
            throw new InvalidDataException("bad chunk chain");
        if (type == 0x5B)
        {
            int payload = at + 16;
            uint tableCount = U32(data, payload);
            for (int row = 0; row < tableCount; row++)
            {
                uint rowOffset = U32(data, payload + 4 + 4 * row);
                uint modelCount = U32(data, payload + (int)rowOffset);
                Console.Write($"row {row}:");
                for (int column = 0; column < modelCount; column++)
                    Console.Write($" {U32(data, payload + (int)rowOffset + 4 + 4 * column)}");
                Console.WriteLine();
            }
        }
        at += length;
    }
}

static uint GetPlantModelNo(byte[] data, int payload, int row, int column)
{
    if (row < 0) row = 0;
    uint rowOffset = U32(data, payload + 4 + 4 * row);
    return U32(data, payload + (int)rowOffset + 4 + 4 * column);
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100732A0`
- `0x10073520`
- `0x10071360`
- `0x10071EF0`
- `0x10072380`
- `0x100723B0`
- `0x100730A0`
- `0x101D47E0`
- `0x101D7580`
- `0x101CF120`
- `0x101CE4C0`
<!-- xidats:generated:end readers -->

- `0x100732A0` loads resource id `0x809A` and starts the resource tree build.
- `0x10073520` walks the chunk chain, reads the type and length from chunk `+0x04`, and creates each resource.
- `0x10071360` selects the resource allocation from the low seven type bits; type `0x5B` takes the default path.
- `0x10071EF0` copies the complete chunk (16-byte header and payload) into the resource object at `+0x20`.
- `0x10072380` searches the loaded resource tree for the requested type and tag.
- `0x100723B0` matches the type and optional tag; an empty tag filter accepts any tag.
- `0x100730A0` returns the resource object pointer from a handle.
- `0x101D47E0` loads resource id `0x809A` and caches its type-`0x5B` object at `+0x10`.
- `0x101D7580` looks up the model number for a row and column in the plant model table.
- `0x101CF120` calls the plant model lookup, skips on `999`, and resolves other values through `0x101CE4C0`.
- `0x101CE4C0` maps a model value below `0x100` to resource id `0x809F + value`.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 32922 | `ROM/74/21.DAT` | 9056 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
