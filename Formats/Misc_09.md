# `Misc_09`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `67613..67613` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This group holds the single unclassified file id `67613` (`ROM/216/45.DAT`, 3,776 bytes), whose first byte is `0x09`. Its first 32-bit word is the section count `9`, followed by nine 32-bit section sizes and then the nine sections concatenated in order. The header occupies 40 bytes, the sizes sum to 3,736, and that sum plus the 40-byte header equals the 3,776-byte file length.

Each section begins with a little-endian 32-bit section tag. Section 0 starts with the tag `0x7FFFFFF0`; the other eight start with tags in the range `0x013EA068` through `0x013EA0C2`. Section 0 and the section bodies contain the ASCII strings `main`, `fdo1` and `fdi1`; no meaning has been verified for them.

**Identification.** This is a zone event file with the [ZoneEvents](ZoneEvents.md) layout. The event-file read routine (`0x100AEC70`) maps event file numbers from `0x7D0` upward to DAT ids by adding 65,611, so file `67613` is event file `2002`. Event files from 2000 upward belong to zone overlays: the overlay number is the event file number minus 1,000, here overlay `1002` (Moblin Maze Mongers, "Sanitization Gamma"). The "sections" below are event blocks, and each "section tag" is the block's actor reference: `0x7FFFFFF0` is the local player, and the other values are NPC actor ids whose zone field (bits 12 to 23) is `0x3EA` = 1002. All eight NPC ids are in LandSandBoat's NPC list for overlay 1002 (for example `0x013EA0B4` SystemMaster). *Inferred:* `fdo1` and `fdi1` name fade-out and fade-in schedulers; ffximain uses the scheduler id `fdo0` for the zone fade-out.

Sources for the identification: the event-file number mapping and the overlay rule are in ffximain (`EventStartState.cpp`, `EventMessageState.cpp`) and in [XiPackets](https://github.com/atom0s/XiPackets) (AGPL-3.0, packet `0x0032`); the NPC ids and overlay names are in [LandSandBoat](https://github.com/LandSandBoat/server)'s NPC list (GPL-3.0); the DAT path is listed as an event DAT in [FFXIDat](https://github.com/XiyanFlowC/FFXIDat)'s `defs.csv` (AGPL-3.0, adapted from XiEvents) and in [retail-resources](https://github.com/ffxi-dev/retail-resources) (no license; facts only).

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67613 | 2002 | 9 | 24–1852 | 1–5 | 0–70 | 1–1547 | 0 |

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
| **header-size** | `40` |

```cpp
#pragma pack(push, 1)
struct Misc09Header {
    uint32_t sectionCount;          // +0x00: number of section size words and sections
    uint32_t sectionSizes[9];       // +0x04: byte length of each section, in order
};
#pragma pack(pop)
// The section size array has sectionCount entries; it is 9 in this file.
// The sections follow immediately after the header at file offset 0x28 (40):
// each section is sectionSizes[i] bytes long and begins with uint32_t sectionTag.
```

All multi-byte integers are little-endian. The header is `4 + 4 * sectionCount` bytes: `sectionCount` at offset `0`, then `sectionCount` size words at offsets `4` through `4 + 4 * sectionCount - 1`. The sections start at offset `4 + 4 * sectionCount`, and each section begins where the previous section ends. In this file the header is 40 bytes (`sectionCount` is 9), and the sections occupy offsets `0x28` through `0xEC0` (the end of the file).

The nine sections of this file are:

| Section | Offset | Size | Tag | Tag bytes |
|---:|---:|---:|---|---|
| 0 | `0x28` (40) | 440 | `0x7FFFFFF0` | `F0 FF FF 7F` |
| 1 | `0x1E0` (480) | 980 | `0x013EA0B4` | `B4 A0 3E 01` |
| 2 | `0x5B4` (1,460) | 1,852 | `0x013EA0B6` | `B6 A0 3E 01` |
| 3 | `0xCF0` (3,312) | 132 | `0x013EA0BE` | `BE A0 3E 01` |
| 4 | `0xD74` (3,444) | 24 | `0x013EA0BF` | `BF A0 3E 01` |
| 5 | `0xD8C` (3,468) | 24 | `0x013EA0C0` | `C0 A0 3E 01` |
| 6 | `0xDA4` (3,492) | 124 | `0x013EA0C1` | `C1 A0 3E 01` |
| 7 | `0xE20` (3,616) | 24 | `0x013EA0C2` | `C2 A0 3E 01` |
| 8 | `0xE38` (3,640) | 136 | `0x013EA068` | `68 A0 3E 01` |

## Fields

### sectionCount

Little-endian `uint32_t` at file offset `0`. The census reports `9` in the one file. It is the number of section size words that follow it and the number of concatenated sections. See the December event block checks for the reader.

### sectionSizes

Nine little-endian `uint32_t` values at file offsets `4` through `39` (`0x04` through `0x27`), one per section in section order. In this file the nine values are 440, 980, 1852, 132, 24, 24, 124, 24 and 136. Their sum is 3,736, which equals the file length (3,776) minus the 40-byte header. The census reports the array as a single 36-byte value with element values from 24 to 1,852. See the December event block checks for the reader.

### sectionTag

The first four bytes of each section, a little-endian `uint32_t`. In this file section 0 begins with `0x7FFFFFF0` and sections 1 through 8 begin with `0x013EA0B4`, `0x013EA0B6`, `0x013EA0BE`, `0x013EA0BF`, `0x013EA0C0`, `0x013EA0C1`, `0x013EA0C2` and `0x013EA068`, in that order. See the December event block checks for the reader.

### sectionBody

The bytes of each section after its four-byte `sectionTag`, of length `sectionSizes[i] - 4`. The nine bodies hold 436, 976, 1,848, 128, 20, 20, 120, 20 and 132 bytes in section order; they are preserved raw by the container and the December event block table describes their structure. Section 0 and the section bodies contain the ASCII strings `main`, `fdo1` and `fdi1`, but no meaning is assigned to them. See the December event block checks for the reader.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc09Header` | once at file offset 0 | 1 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `sectionCount` | `uint32_t` | +0x00 | constant | `9` |
| `sectionSizes` | `uint32_t[9]` | +0x04 | constant | `B8010000D40300003C0700008400000018000000180000007C0000001800000088000000` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All fields are little-endian. No compression, encryption or scrambling step is verified for this file. Read `sectionCount` at offset 0, read that many 32-bit byte lengths at offsets `4 + 4 * i`, confirm their sum plus the `4 + 4 * sectionCount` header size equals the file length, then slice the sections consecutively from the end of the header. The first four bytes of each slice are its section tag.

This program parses `ROM/216/45.DAT`, validates the section table and prints each section's offset, size, tag and body length.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static void ParseMisc09(string path)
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

For `ROM/216/45.DAT` the function finds `sectionCount` 9, header size 40, offset sum 3,776 and prints nine sections from `0x28` to `0xEC0`.

## Readers

The client reads this file with the event-data readers listed on [ZoneEvents](ZoneEvents.md): `0x100AEC70` queues the read, `0x100AEF90` walks the block table, `0x100AF270` resolves each actor reference, and `0x100BD220`, `0x100BD290`, `0x100BCEC0`, `0x100BC370` and `0x100AF5B0` read the block fields. The catalogue has not recorded a load of this file, so when the server selects it has not been observed.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67613 | `ROM/216/45.DAT` | 3776 | unknown |
<!-- xidats:generated:end files -->
