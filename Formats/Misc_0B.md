# `Misc_0B`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `67618..67618` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

The catalogue groups this file under the small unclassified prefix `0x0B` because its first byte is `0x0B`. In the single catalogued file, that byte is also the low byte of a little-endian 32-bit section count. The file is 5,236 bytes long and begins with a table of eleven section lengths: the first four bytes hold the count `11`, the next eleven little-endian `uint32_t` words hold the byte length of each section, and the eleven sections follow in order. The table occupies 48 bytes (`0x30`); the eleven lengths sum to 5,188 bytes, exactly the remaining file size.

Every section is at least 24 bytes long. Section 0 begins with the 32-bit word `0x7FFFFFF0`. The other ten sections begin with the 32-bit tags `0x013EF061`, `0x013EF063`, `0x013EF06B`, `0x013EF06C`, `0x013EF06D`, `0x013EF06E`, `0x013EF072`, `0x013EF074`, `0x013EF075` and `0x013EF079`; their upper three bytes are `F0 3E 01` and the low byte varies. Sections 4, 5 and 7 are 24 bytes long and have identical bytes after the tag. In every section the 32-bit word at section offset 4 is `5, 2, 2, 2, 1, 1, 4, 1, 3, 3, 2` for sections 0 through 10, followed by two zero bytes at offset 8; the 16-bit word at offset 10 is `0x0001` in eight sections and `0xFFFF` in sections 4, 5 and 7. The remaining section bodies contain the readable four-byte ASCII labels `main`, `fdo1` and `fdi1` in section 0 and `who0` and `whi0` in section 6, along with many two-byte pairs whose high byte is `0x80`. The meaning of the section tags, the other section prefix words and the body encoding is unverified.

**Identification.** This is a zone event file with the [ZoneEvents](ZoneEvents.md) layout. The event-file read routine (`0x100AEC70`) maps event file numbers from `0x7D0` upward to DAT ids by adding 65,611, so file `67618` is event file `2007`. Event files from 2000 upward belong to zone overlays: the overlay number is the event file number minus 1,000, here overlay `1007` (Moblin Maze Mongers, "Aquatic Depopulation"). The "sections" below are event blocks, and each "section tag" is the block's actor reference: `0x7FFFFFF0` is the local player, and the other values are NPC actor ids whose zone field (bits 12 to 23) is `0x3EF` = 1007. All ten NPC ids are in LandSandBoat's NPC list for overlay 1007. The observations below fit the event block: the word at section offset 4 is `eventCount`; the 16-bit word at offset 10 is `eventIds[0]` (`0xFFFF`, the fallback tag) in the sections whose count is 1 and `eventOffsets[1]` in the others; and two-byte values whose high byte is `0x80` are script operands with bit 15 set, which select `referenceValues[id & 0x7FFF]`.

Sources for the identification: the event-file number mapping and the overlay rule are in ffximain (`EventStartState.cpp`, `EventMessageState.cpp`) and in [XiPackets](https://github.com/atom0s/XiPackets) (AGPL-3.0, packet `0x0032`); the NPC ids and overlay names are in [LandSandBoat](https://github.com/LandSandBoat/server)'s NPC list (GPL-3.0); the DAT path is listed as an event DAT in [FFXIDat](https://github.com/XiyanFlowC/FFXIDat)'s `defs.csv` (AGPL-3.0, adapted from XiEvents) and in [retail-resources](https://github.com/ffxi-dev/retail-resources) (no license; facts only).

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67618 | 2007 | 11 | 24–1852 | 1–5 | 0–70 | 1–1547 | 0 |

Block offsets are relative to the start of each block. All integers are little-endian.

| Offset | Stored value | Evidence |
|---|---|---|
| 0 | 32-bit actor reference | The first word of each section identifies the actor for resolution. |
| 4 | 32-bit event count E | `0x100BD220` scans E IDs. `0x100BD290` sign-extends the low 16 bits for placement. Every E here fits. |
| 8 | E unsigned 16-bit code offsets | All are below the measured code length. |
| 8 + 2E | E unsigned 16-bit IDs | `0x100BD220` accepts the requested ID or `0xFFFE`. |
| 8 + 4E | 16-bit reference count R, then 16 skipped bits | The skipped word is zero in every block. |
| 12 + 4E | R 32-bit reference values | `0x100BD290` advances past this array and one more word of 32 bits. |
| 12 + 4E + 4R | 32-bit code length L | Measured from the files. The setup routine skips this word. |
| 16 + 4E + 4R | L code bytes | Zero to three `0xFF` bytes complete the four-byte alignment. |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/game/event/session/EventStartState.cpp`, `src/game/event/vm/EventDataState.cpp` and `src/game/event/vm/XiEvent.cpp`.

## Layout

| Property | Value |
|---|---:|
| **header-size** | `4` |

The four-byte header is the section count. It is followed by the variable-length section-length table and then the sections; the layout check reads the header once per file.

```cpp
#pragma pack(push, 1)
struct Misc0BHeader {
    uint32_t sectionCount;
    // Followed by uint32_t sectionSizes[sectionCount], then sectionCount concatenated sections.
};
#pragma pack(pop)
```

## Fields

### sectionCount

Little-endian `uint32_t` at file offset `0`. The census reads it once in the single file and reports the value `11`. It gives the number of section-length words that follow it at offset `4` and the number of concatenated sections after that table.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc0BHeader` | once at file offset 0 | 1 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `sectionCount` | `uint32_t` | +0x00 | constant | `11 (0xB)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All multi-byte integers are little-endian. Read the 32-bit section count at offset 0. The section-length table starts at offset 4 and holds `sectionCount` 32-bit byte lengths, so the first section starts at `4 + 4 * sectionCount`. Sum the lengths and walk the sections in order; the last section ends at the end of the file. No packing, encryption, compression or scrambling step is verified for this file, and the section bodies are not decoded here.

For the single catalogued file the count is 11, the table ends at offset 48 (`0x30`), and the sections are:

| Section | File offset | Length | First word |
|---|---:|---:|---:|
| 0 | `0x0030` | 440 | `0x7FFFFFF0` |
| 1 | `0x01E8` | 980 | `0x013EF061` |
| 2 | `0x05BC` | 1852 | `0x013EF063` |
| 3 | `0x0CF8` | 132 | `0x013EF06B` |
| 4 | `0x0D7C` | 24 | `0x013EF06C` |
| 5 | `0x0D94` | 24 | `0x013EF06D` |
| 6 | `0x0DAC` | 180 | `0x013EF06E` |
| 7 | `0x0E60` | 24 | `0x013EF072` |
| 8 | `0x0E78` | 884 | `0x013EF074` |
| 9 | `0x11EC` | 436 | `0x013EF075` |
| 10 | `0x13A0` | 212 | `0x013EF079` |

The routine below parses the container, validates the table against the file length and prints each section's offset, length and tag.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] data, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(at, 4));

static void ParseMisc0B(string path)
{
    byte[] data = File.ReadAllBytes(path);
    if (data.Length < 4)
        throw new InvalidDataException("file has no section count");
    uint count = ReadU32(data, 0);
    if (count == 0 || count > (data.Length - 4) / 4)
        throw new InvalidDataException("section count does not fit the file");
    int tableEnd = 4 + 4 * checked((int)count);
    long total = 0;
    for (int i = 0; i < count; ++i)
        total += ReadU32(data, 4 + 4 * i);
    if (tableEnd + total != data.Length)
        throw new InvalidDataException("section lengths do not match the file size");
    int offset = tableEnd;
    for (int i = 0; i < count; ++i)
    {
        int size = checked((int)ReadU32(data, 4 + 4 * i));
        if (size < 4 || offset + size > data.Length)
            throw new InvalidDataException("invalid section span");
        uint tag = ReadU32(data, offset);
        Console.WriteLine($"section {i}: offset 0x{offset:X}, size {size}, tag 0x{tag:X8}");
        offset += size;
    }
    if (offset != data.Length)
        throw new InvalidDataException("sections do not reach the end of the file");
}
```

## Readers

The client reads this file with the event-data readers listed on [ZoneEvents](ZoneEvents.md): `0x100AEC70` queues the read, `0x100AEF90` walks the block table, `0x100AF270` resolves each actor reference, and `0x100BD220`, `0x100BD290`, `0x100BCEC0`, `0x100BC370` and `0x100AF5B0` read the block fields. The catalogue has not recorded a load of this file, so when the server selects it has not been observed.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67618 | `ROM/224/116.DAT` | 5236 | unknown |
<!-- xidats:generated:end files -->
