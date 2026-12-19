# `Chunk_59`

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

`Chunk_59` is the My Room furniture-property table. The catalogued file id 32922 (`ROM/74/21.DAT`, 9,056 bytes) is resource file `0x809A`, a resource tree with a `myro` type-1 root whose children include the type-`0x3D`, type-`0x59` and type-`0x5B` records. Its type-`0x59` child has the four-byte tag `furn` and an 8,192-byte payload, an array of 1,024 eight-byte furniture-property records.

At room setup, the room pointer-initialization routine (`0x101D47E0`) loads resource `0x809A`, takes a reference on it, asks it for the child resource whose low seven type bits equal `0x59` with tag zero, and stores the resulting generic resource object as the room's furniture-property table. The generic resource path creates the type-`0x59` record through `0x10071360` (which has no dedicated type-`0x59` case and falls through to the default resource) and `0x10071EF0` copies the complete record into the resource body, placing the 8,192-byte payload at resource offset `+0x30`.

The furniture-record lookup routine (`0x101D48A0`) indexes that payload with a furniture history key: keys at or above `0xE00` are reduced by `0xC00`, then the record address is `table + 0x30 + 8 * key`. The furnishing constructor (`0x101CEA70`) calls it, stores the record pointer, and reads its model number, footprint bytes and height to spawn or scale the furnishing. Other furniture methods read the placement flag bits, the footprint extents and the support height directly from the record.

The catalogue marks file id 32922 as fixed by the `0x809A` load in `0x101D47E0`; the boot-run logs record no observed load of this file. The data is stored little-endian with no compression, encryption or payload transform.

## Layout

| Property | Bytes |
|---|---|
| **chunk-header-size** | `16` |
| **record-size** | `8` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    uint8_t chunkTag[4];
    uint32_t typeAndLength;
    uint8_t headerTail[8];
};

struct FurnitureProperty {
    uint16_t placementFlags;
    uint16_t modelNumber;
    uint8_t x;
    uint8_t z;
    uint16_t height;
};
#pragma pack(pop)
```

## Fields

### chunkTag

Four raw bytes at chunk offset `+0`. In the single catalogued type-`0x59` record the four bytes are `6675726E` (ASCII `furn`). `0x10071360` chooses the resource implementation from the type bits in `typeAndLength`, not from these bytes; `0x10071EF0` copies the four bytes as part of the complete chunk. No listed reader interprets them as a separate value. The census over the single header record finds the constant bytes `6675726E`.

### typeAndLength

Little-endian 32-bit word at chunk offset `+4`. `0x10073520` advances through the file's record stream using its encoded length and calls the resource factory for each record; `0x10071360` masks bits `0..6` as the resource type (selecting the default resource for `0x59`) and derives the payload byte size from bits `7..25`; `0x10071EF0` uses the same bits `7..25` bits to compute the byte count copied with the chunk. The single type-`0x59` chunk's word is `65753` (`0x100D9`): the low seven bits are `0x59` and the length field holds `513` 16-byte units, i.e. 8,208 bytes including the 16-byte header. The census finds this word constant at `65753` (`0x100D9`).

### headerTail

Eight bytes at chunk offset `+8`. `0x10071EF0` copies them with the complete chunk; no listed reader interprets them as a separate value. All eight bytes are zero in the single type-`0x59` chunk; the census finds this field always zero.

### placementFlags

Little-endian 16-bit word at record offset `+0`. The client tests individual bits of its low byte: `0x101D02A0` returns bit 0, which selects slot-based placement rather than room-grid placement (for example `0x101D07D0` branches on it when drawing the preview); `0x101D02B0` returns bit 1, which callers use to gate furniture-placement operations, grid moves, rotation and linked-child updates; `0x101D02C0` returns bit 2, which enables the second room-grid placement check; and `0x101D02D0` returns bit 3, which gates the inventory-model synchronization check. The upper twelve bits are not tested by any listed reader. Over all 1,024 records the census finds five values: `0` ×648, `1` ×55, `2` ×94, `4` ×217 and `12` ×10.

### modelNumber

Little-endian 16-bit word at record offset `+2`. `0x101CEA70` loads it in the furnishing constructor: a value at most `0x107` or at least `0x12C` is passed to a furniture resource lookup; a value from `0x108` through `0x12B` is used as the appearance model number for a skeleton furniture actor. The census finds 1,024 distinct values from `0` through `4095` (`0xFFF`) across all 1,024 records.

### x

Unsigned byte at record offset `+4`, the first horizontal footprint extent in grid units. `0x101CEA70` multiplies it by `0.6` to set a model actor's X scale. `0x101D01B0` returns it when the furnishing's facing quarter-turn is 0 or 2 and `0x101D0200` returns it when the facing is 1 or 3. The census finds nine values across all 1,024 records: `0` ×161, `1` ×503, `2` ×144, `3` ×117, `4` ×39, `5` ×13, `6` ×36, `7` ×7 and `8` ×4.

### z

Unsigned byte at record offset `+5`, the second horizontal footprint extent in grid units. `0x101CEA70` multiplies it by `0.6` to set a model actor's Z scale. `0x101D01B0` returns it when the facing quarter-turn is 1 or 3 and `0x101D0200` returns it when the facing is 0 or 2. The census finds eight values across all 1,024 records: `0` ×161, `1` ×627, `2` ×154, `3` ×40, `4` ×8, `5` ×10, `6` ×23 and `8` ×1.

### height

Little-endian 16-bit word at record offset `+6`, the support height in hundredths. `0x101CEA70` multiplies it by `0.01` to set a model actor's Y scale, and `0x101D0290` returns it as the furnishing's support-height value. The census finds 67 distinct values from `0` through `900` (`0x384`) across all 1,024 records; the most common are `10` ×368, `0` ×160, `60` ×48, `90` ×41 and `1` ×31.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x59 chunk header | 1 | 1 |
| `FurnitureProperty` | repeated after the 0-byte payload prefix (as many as fit) | 1,024 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunkTag` | `uint8_t[4]` | +0x00 | constant | `6675726E` |
| `typeAndLength` | `uint32_t` | +0x04 | constant | `65753 (0x100D9)` |
| `headerTail` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `placementFlags` | `uint16_t` | +0x00 | small set (5 values) | `0` ×648, `1` ×55, `2` ×94, `4` ×217, `12 (0xC)` ×10 |
| `modelNumber` | `uint16_t` | +0x02 | widely variable | 0 .. 4095 (0xFFF), 1,024 distinct; most common `0` ×1, `1` ×1, `2` ×1, `3` ×1, `4` ×1 |
| `x` | `uint8_t` | +0x04 | small set (9 values) | `0` ×161, `1` ×503, `2` ×144, `3` ×117, `4` ×39, `5` ×13, `6` ×36, `7` ×7, `8` ×4 |
| `z` | `uint8_t` | +0x05 | small set (8 values) | `0` ×161, `1` ×627, `2` ×154, `3` ×40, `4` ×8, `5` ×10, `6` ×23, `8` ×1 |
| `height` | `uint16_t` | +0x06 | widely variable | 0 .. 900 (0x384), 67 distinct; most common `10 (0xA)` ×368, `0` ×160, `60 (0x3C)` ×48, `90 (0x5A)` ×41, `1` ×31 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunkTag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunkHeader` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713); `0x101CEA70` (+0x4 at 0x101CEB12, 0x101CEC29, 0x101CEDD3); `0x101D01B0` (+0x4 at 0x101D01C8); `0x101D0200` (+0x4 at 0x101D0227) |
| `headerTail` | `ResourceChunkHeader` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF); `0x101CEA70` (+0x8 at 0x101CEF83); `0x101D47E0` (+0x8 at 0x101D4809, 0x101D482A) |
| `placementFlags` | `FurnitureProperty` | offset 0: not matched (every plain register read would match) |
| `modelNumber` | `FurnitureProperty` | `0x101CEA70` (+0x2 at 0x101CECBE, 0x101CED75) |
| `x` | `FurnitureProperty` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713); `0x101CEA70` (+0x4 at 0x101CEB12, 0x101CEC29, 0x101CEDD3); `0x101D01B0` (+0x4 at 0x101D01C8); `0x101D0200` (+0x4 at 0x101D0227) |
| `z` | `FurnitureProperty` | `0x101CEA70` (+0x5 at 0x101CEDBE); `0x101D01B0` (+0x5 at 0x101D01D7); `0x101D0200` (+0x5 at 0x101D0218) |
| `height` | `FurnitureProperty` | `0x101CEA70` (+0x6 at 0x101CEB94, 0x101CEDC1, 0x101CEF75); `0x101D0290` (+0x6 at 0x101D0298) |

Readers decoded: `0x10071360`, `0x10071EF0`, `0x10073520`, `0x101CEA70`, `0x101D01B0`, `0x101D0200`, `0x101D0290`, `0x101D02A0`, `0x101D02B0`, `0x101D02C0`, `0x101D02D0`, `0x101D47E0`, `0x101D48A0`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16, `0x101CEA70` at 0x101CEBBB.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 32922 | `furn` | 352 | 8,192 | 1,024 rows of eight bytes |

The word at row offset +2 equals the row index for rows 0 through 511. For rows 512 through 1023 it equals the index plus 3,072. The two observed ID ranges are therefore 0–511 and 3,584–4,095.

The file is a chain of 16-byte chunk headers. Each chunk has a 16-byte header whose first four bytes are a tag, whose word at `+4` holds the type in bits `0..6` and the total chunk length in 16-byte units in bits `7..25`, and whose last eight bytes are copied but not interpreted. The type-`0x59` payload starts immediately after its 16-byte header and is a flat array of eight-byte records; there is no prefix, compression, encryption or byte transform.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static void ParseChunk59(string path)
{
    byte[] file = File.ReadAllBytes(path);
    for (int at = 0; at < file.Length;)
    {
        if (file.Length - at < 16)
            throw new InvalidDataException("truncated chunk header");
        uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(at + 4, 4));
        int length = (int)((word >> 7) & 0x7FFFF) * 16;
        if (length < 16 || length > file.Length - at)
            throw new InvalidDataException("invalid chunk length");
        if ((word & 0x7F) == 0x59)
        {
            int payload = at + 16;
            int count = (length - 16) / 8;
            for (int i = 0; i < count; i++)
            {
                int p = payload + i * 8;
                ushort flags = BinaryPrimitives.ReadUInt16LittleEndian(file.AsSpan(p, 2));
                ushort model = BinaryPrimitives.ReadUInt16LittleEndian(file.AsSpan(p + 2, 2));
                byte x = file[p + 4];
                byte z = file[p + 5];
                ushort height = BinaryPrimitives.ReadUInt16LittleEndian(file.AsSpan(p + 6, 2));
                Console.WriteLine($"record {i}: flags=0x{flags:X4} model={model} x={x} z={z} height={height}");
            }
        }
        at += length;
    }
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x10071360`
- `0x10071EF0`
- `0x10073520`
- `0x101CEA70`
- `0x101D01B0`
- `0x101D0200`
- `0x101D0290`
- `0x101D02A0`
- `0x101D02B0`
- `0x101D02C0`
- `0x101D02D0`
- `0x101D47E0`
- `0x101D48A0`
<!-- xidats:generated:end readers -->

- `0x10073520` walks the file's resource-record stream, reads each record's encoded type and length, and creates and links the resource nodes.
- `0x10071360` creates the resource selected by the chunk type; type `0x59` has no dedicated case and uses the default resource with a copied byte payload.
- `0x10071EF0` copies the complete chunk, header included, into the resource body according to the encoded length.
- `0x101D47E0` loads resource file `0x809A`, finds its type-`0x59` child with tag zero, and caches the generic resource object as the room's furniture-property table.
- `0x101D48A0` converts a furniture history key into a pointer to its eight-byte record in the type-`0x59` payload, remapping keys at or above `0xE00` by subtracting `0xC00`.
- `0x101CEA70` constructs a furnishing, stores the definition pointer returned by `0x101D48A0`, and reads `modelNumber`, `x`, `z` and `height` to choose the model and set its scales.
- `0x101D01B0` returns the horizontal footprint extent along the world X axis, choosing `x` or `z` from the facing quarter-turn.
- `0x101D0200` returns the horizontal footprint extent along the world Z axis with the opposite facing choice.
- `0x101D0290` returns the 16-bit support `height`.
- `0x101D02A0` returns placement-flag bit 0 (slot placement).
- `0x101D02B0` returns placement-flag bit 1 (placement action allowed).
- `0x101D02C0` returns placement-flag bit 2 (second room-grid placement check).
- `0x101D02D0` returns placement-flag bit 3 (inventory-model gate).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 32922 | `ROM/74/21.DAT` | 9056 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
