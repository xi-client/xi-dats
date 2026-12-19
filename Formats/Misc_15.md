# `Misc_15`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `67615..67615` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This group holds the single unclassified file id `67615` (`ROM/216/47.DAT`, 9,544 bytes), whose first byte is `0x15`. Its first 32-bit word is the section count `21`, followed by twenty-one 32-bit section sizes and then the twenty-one sections concatenated in order. The header occupies 88 bytes (`0x58`), the sizes sum to 9,456, and that sum plus the 88-byte header equals the 9,544-byte file length.

Each section begins with a little-endian 32-bit section tag and its length is a multiple of four bytes, from 24 to 1,852 bytes. Section 0 begins with the tag `0x7FFFFFF0`; the other twenty begin with tags from `0x013EC001` through `0x013EC101`, not in increasing section order. At section offset 4 the 32-bit word takes values from `1` through `15`; the two bytes at section offset 8 are zero in every section, and the 16-bit word at section offset 10 is `0x0001` in seventeen sections, `0xFFFF` in sections 4, 5 and 7, and `0x0000` in section 20. The ASCII labels `main`, `fdo1` and `fdi1` appear in section 0, and `fdo1` and `fdi1` appear in sections 15 and 16.

**Identification.** This is a zone event file with the [ZoneEvents](ZoneEvents.md) layout. The event-file read routine (`0x100AEC70`) maps event file numbers from `0x7D0` upward to DAT ids by adding 65,611, so file `67615` is event file `2004`. Event files from 2000 upward belong to zone overlays: the overlay number is the event file number minus 1,000, here overlay `1004` (Moblin Maze Mongers, "Actualization"). The "sections" below are event blocks, and each "section tag" is the block's actor reference: `0x7FFFFFF0` is the local player, and the other values are NPC actor ids whose zone field (bits 12 to 23) is `0x3EC` = 1004. Eighteen of the twenty NPC ids are in LandSandBoat's NPC list for overlay 1004; `0x013EC001` and `0x013EC009` are not listed there. The word at section offset 4 is `eventCount`, and the word at offset 10 is `eventIds[0]` (`0xFFFF`) in the three sections whose count is 1 and `eventOffsets[1]` in the others.

Sources for the identification: the event-file number mapping and the overlay rule are in ffximain (`EventStartState.cpp`, `EventMessageState.cpp`) and in [XiPackets](https://github.com/atom0s/XiPackets) (AGPL-3.0, packet `0x0032`); the NPC ids and overlay names are in [LandSandBoat](https://github.com/LandSandBoat/server)'s NPC list (GPL-3.0); the DAT path is listed as an event DAT in [FFXIDat](https://github.com/XiyanFlowC/FFXIDat)'s `defs.csv` (AGPL-3.0, adapted from XiEvents) and in [retail-resources](https://github.com/ffxi-dev/retail-resources) (no license; facts only).

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67615 | 2004 | 21 | 24–1852 | 1–15 | 0–70 | 1–1547 | 0 |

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

| Layout parameter | Value |
|---|---:|
| **header-size** | `88` |

```cpp
#pragma pack(push, 1)
struct Misc15Header {
    uint32_t sectionCount;          // +0x00: number of section size words and sections
    uint32_t sectionSizes[21];      // +0x04: byte length of each section, in order
};
#pragma pack(pop)
// The section size array has sectionCount entries; it is 21 in this file.
// The sections follow immediately after the header at file offset 0x58 (88):
// each section is sectionSizes[i] bytes long and begins with uint32_t sectionTag.
```

All multi-byte integers are little-endian. The header is `4 + 4 * sectionCount` bytes: `sectionCount` at offset `0`, then `sectionCount` size words at offsets `4` through `4 + 4 * sectionCount - 1`. The sections start at offset `4 + 4 * sectionCount`, and each section begins where the previous section ends. In this file the header is 88 bytes (`sectionCount` is 21), and the sections occupy offsets `0x58` through `0x2548` (the end of the file).

The twenty-one sections of this file are:

| Section | Offset | Size | Tag | Tag bytes |
|---:|---:|---:|---|---|
| 0 | `0x0058` (88) | 440 | `0x7FFFFFF0` | `F0 FF FF 7F` |
| 1 | `0x0210` (528) | 980 | `0x013EC0E0` | `E0 C0 3E 01` |
| 2 | `0x05E4` (1,508) | 1,852 | `0x013EC0E2` | `E2 C0 3E 01` |
| 3 | `0x0D20` (3,360) | 132 | `0x013EC0EA` | `EA C0 3E 01` |
| 4 | `0x0DA4` (3,492) | 24 | `0x013EC0EB` | `EB C0 3E 01` |
| 5 | `0x0DBC` (3,516) | 24 | `0x013EC0EC` | `EC C0 3E 01` |
| 6 | `0x0DD4` (3,540) | 124 | `0x013EC0ED` | `ED C0 3E 01` |
| 7 | `0x0E50` (3,664) | 24 | `0x013EC0EE` | `EE C0 3E 01` |
| 8 | `0x0E68` (3,688) | 396 | `0x013EC0EF` | `EF C0 3E 01` |
| 9 | `0x0FF4` (4,084) | 292 | `0x013EC0F0` | `F0 C0 3E 01` |
| 10 | `0x1118` (4,376) | 588 | `0x013EC0F1` | `F1 C0 3E 01` |
| 11 | `0x1364` (4,964) | 1,016 | `0x013EC0F2` | `F2 C0 3E 01` |
| 12 | `0x175C` (5,980) | 504 | `0x013EC0F3` | `F3 C0 3E 01` |
| 13 | `0x1954` (6,484) | 852 | `0x013EC0F4` | `F4 C0 3E 01` |
| 14 | `0x1CA8` (7,336) | 444 | `0x013EC0F6` | `F6 C0 3E 01` |
| 15 | `0x1E64` (7,780) | 176 | `0x013EC0FA` | `FA C0 3E 01` |
| 16 | `0x1F14` (7,956) | 188 | `0x013EC101` | `01 C1 3E 01` |
| 17 | `0x1FD0` (8,144) | 276 | `0x013EC001` | `01 C0 3E 01` |
| 18 | `0x20E4` (8,420) | 948 | `0x013EC0F7` | `F7 C0 3E 01` |
| 19 | `0x2498` (9,368) | 44 | `0x013EC009` | `09 C0 3E 01` |
| 20 | `0x24C4` (9,412) | 132 | `0x013EC089` | `89 C0 3E 01` |

## Fields

### sectionCount

Little-endian `uint32_t` at file offset `0`. The census reports `21 (0x15)` in the one file. It is the number of section size words that follow it and the number of concatenated sections.

### sectionSizes

Twenty-one little-endian `uint32_t` values at file offsets `4` through `87` (`0x04` through `0x57`), one per section in section order. In this file the twenty-one values are 440, 980, 1852, 132, 24, 24, 124, 24, 396, 292, 588, 1016, 504, 852, 444, 176, 188, 276, 948, 44 and 132; their sum is 9,456, which equals the file length (9,544) minus the 88-byte header. The census reports the array as a single 84-byte value, shown in the Census section.

### sectionTag

The first four bytes of each section, a little-endian `uint32_t`. In this file section 0 begins with `0x7FFFFFF0` and sections 1 through 20 begin with the tags in the table above.

### sectionBody

The bytes of each section after its four-byte `sectionTag`, of length `sectionSizes[i] - 4`. The twenty-one bodies hold 436, 976, 1,848, 128, 20, 20, 120, 20, 392, 288, 584, 1,012, 500, 848, 440, 172, 184, 272, 944, 40 and 128 bytes in section order; they are preserved raw by the container and the December event block table describes their structure. At section offset 4 the 32-bit word is 5, 2, 2, 2, 1, 1, 3, 1, 9, 9, 15, 14, 11, 12, 11, 2, 2, 6, 7, 2 and 2 for sections 0 through 20; the bytes at section offsets 8 and 9 are zero in every section, and the 16-bit word at section offset 10 is `0x0001` in seventeen sections, `0xFFFF` in sections 4, 5 and 7 and `0x0000` in section 20. Section 0 and sections 15 and 16 contain the ASCII labels `main`, `fdo1` and `fdi1`, with no verified meaning.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc15Header` | once at file offset 0 | 1 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `sectionCount` | `uint32_t` | +0x00 | constant | `21 (0x15)` |
| `sectionSizes` | `uint32_t[21]` | +0x04 | constant | `B8010000D40300003C0700008400000018000000180000007C000000180000008C010000240100004C020000F8030000F801000054030000BC010000B0000000BC00000014010000B40300002C00000084000000` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All fields are little-endian. No compression, encryption or scrambling step is verified for this file. Read `sectionCount` at offset 0, read that many 32-bit byte lengths at offsets `4 + 4 * i`, confirm their sum plus the `4 + 4 * sectionCount` header size equals the file length, then slice the sections consecutively from the end of the header. The first four bytes of each slice are its section tag and the remaining bytes are its body.

This program parses `ROM/216/47.DAT`, validates the section table and prints each section's offset, size, tag and body length.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static void ParseMisc15(string path)
{
    byte[] data = File.ReadAllBytes(path);
    if (data.Length < 4)
        throw new InvalidDataException("missing section count");

    uint sectionCount = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(0, 4));
    long headerSize = 4L + 4L * sectionCount;
    if (headerSize > data.Length)
        throw new InvalidDataException("section size table runs past the file");

    long total = 0;
    for (int i = 0; i < sectionCount; ++i)
        total += BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4 + 4 * i, 4));
    if (headerSize + total != data.Length)
        throw new InvalidDataException("section sizes do not match the file length");

    long offset = headerSize;
    for (int i = 0; i < sectionCount; ++i)
    {
        uint size = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(4 + 4 * i, 4));
        if (size < 4 || offset + size > data.Length)
            throw new InvalidDataException("invalid section span");
        uint tag = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan((int)offset, 4));
        Console.WriteLine($"section {i}: offset 0x{offset:X}, size {size}, tag 0x{tag:X8}, body {size - 4} bytes");
        offset += size;
    }
}
```

For `ROM/216/47.DAT` the function finds `sectionCount` 21, header size 88, offset sum 9,544 and prints twenty-one sections from `0x58` to `0x2548`.

## Readers

The client reads this file with the event-data readers listed on [ZoneEvents](ZoneEvents.md): `0x100AEC70` queues the read, `0x100AEF90` walks the block table, `0x100AF270` resolves each actor reference, and `0x100BD220`, `0x100BD290`, `0x100BCEC0`, `0x100BC370` and `0x100AF5B0` read the block fields. The catalogue has not recorded a load of this file, so when the server selects it has not been observed.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67615 | `ROM/216/47.DAT` | 9544 | unknown |
<!-- xidats:generated:end files -->
