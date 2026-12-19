# `Misc_12`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `67616..67616` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

The catalogue groups this single unclassified file under `Misc_12` because its first byte is `0x12`. The file is 8,880 bytes long. Its first four bytes are a little-endian block count of `18`, followed by eighteen little-endian 32-bit block lengths; the blocks follow in order starting at file offset `76` (`0x4C`). The lengths sum to 8,804 bytes, covering the file exactly after the 76-byte table, and each length is a multiple of four.

Each block has the client's event-data record layout: a 32-bit actor reference, a 32-bit event count, a table of 16-bit event offsets, a table of 16-bit event IDs, a 16-bit reference count and a skipped 16-bit word, a table of 32-bit reference values, a skipped 32-bit bytecode-size word, the bytecode, and zero to three `0xFF` padding bytes. The eighteen blocks have event counts of one to five, reference counts of zero to ninety-seven, and bytecode sizes of one to 1,547 bytes.

The event-file read routine at `0x100AEC70` maps an event file number to a DAT file id: below `0x100`, `fileNumber + 5820`; from `0x100` to `0x3E7`, `fileNumber + 84735`; from `0x3E8` to `0x7CF`, `fileNumber + 56881`; and from `0x7D0` upward, `fileNumber + 65611`. File id `67616` therefore corresponds to event file number `2005`. The event-data routines at `0x100AEF90`, `0x100AF270`, `0x100BD220` and `0x100BD290` parse the block table and block records described here. The file uses the [ZoneEvents](ZoneEvents.md) block layout. Event files from 2000 upward belong to zone overlays, numbered event file − 1,000: this file is overlay `1005` (Moblin Maze Mongers, "Appropriation"). All 17 NPC actor ids are in LandSandBoat's NPC list for overlay 1005. The catalogue has not recorded a load of this file, so when the server selects it has not been observed.

Sources for the identification: the event-file number mapping and the overlay rule are in ffximain (`EventStartState.cpp`, `EventMessageState.cpp`) and in [XiPackets](https://github.com/atom0s/XiPackets) (AGPL-3.0, packet `0x0032`); the NPC ids and overlay names are in [LandSandBoat](https://github.com/LandSandBoat/server)'s NPC list (GPL-3.0); the DAT path is listed as an event DAT in [FFXIDat](https://github.com/XiyanFlowC/FFXIDat)'s `defs.csv` (AGPL-3.0, adapted from XiEvents) and in [retail-resources](https://github.com/ffxi-dev/retail-resources) (no license; facts only).

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67616 | 2005 | 18 | 24–1852 | 1–5 | 0–97 | 1–1547 | 0 |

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

The fixed header is one little-endian 32-bit count. It is followed by that many 32-bit block lengths and then the variable-length, concatenated blocks. Only the four-byte count is a fixed struct; the block table and blocks are described below.

```cpp
#pragma pack(push, 1)
struct Misc12FileHeader {
    uint32_t blockCount;
    // Followed by uint32_t blockSizeBytes[blockCount], then blockCount concatenated blocks.
};
#pragma pack(pop)
```

Each block is variable length. Let `E` be `eventCount` and `D` be `referenceCount`; offsets below are relative to the block start.

| Offset | Type | Field | Notes |
|---|---|---|---|
| `0` | `uint32_t` | `actorReference` | Resolved by `0x100AF270`. |
| `4` | `uint32_t` | `eventCount` | Low 16 bits place the arrays in `0x100BD290`; all 32 bits bound `0x100BD220`. |
| `8` | `uint16_t[E]` | `eventOffsets` | Byte offsets into this block's bytecode. |
| `8 + 2*E` | `uint16_t[E]` | `eventIds` | Event tags paired by index with `eventOffsets`. |
| `8 + 4*E` | `uint16_t` | `referenceCount` | Low 16 bits of the four-byte count pair. |
| `10 + 4*E` | `uint16_t` | `skippedWordAfterReferenceCount` | The block reader steps over it. |
| `12 + 4*E` | `uint32_t[D]` | `referenceValues` | Values selected by high-bit-set script operands. |
| `12 + 4*E + 4*D` | `uint32_t` | `bytecodeSize` | Stepped over by the block reader; defines where bytecode ends before padding. |
| `16 + 4*E + 4*D` | `uint8_t[bytecodeSize]` | `bytecode` | Event instructions. |
| `16 + 4*E + 4*D + bytecodeSize` | `uint8_t[0..3]` | `blockTail` | `0xFF` padding to the four-byte block boundary. |

Any remaining bytes through the declared block length are tail bytes. The block walker advances by the declared block length, including this tail.

## Fields

### blockCount

Little-endian `uint32_t` at file offset `0`. The generated census reads it once in the single file and reports `18 (0x12)`. The event-data initializer at `0x100AEF90` loads it once, uses it to locate the first block after the size table at file offset `4 + 4 * blockCount`, and bounds its block loop by it. Its low byte is the `0x12` that gave this group its name.

### blockSizeBytes

`blockCount` little-endian `uint32_t` values starting at file offset `4`. In this file the values are `440, 980, 1852, 132, 24, 24, 244, 24, 356, 1004, 548, 620, 408, 276, 148, 1360, 188, 176`, summing to `8,804` bytes. The walker at `0x100AEF90` loads each length, shifts it right by two, and advances its block position by that many four-byte units. Its length depends on `blockCount`, so it is not part of the fixed Layout struct or the generated census.

### actorReference

The first little-endian `uint32_t` of each block. `0x100AEF90` passes it to `0x100AF270`. That routine resolves the special values `0x7FFFFFC0` through `0x7FFFFFD1` and `0x7FFFFFF0` through `0x7FFFFFF5` to the local player or party-member and zone-member records (values `0x7FFFFFD2` through `0x7FFFFFEF` are not special); for any other value it returns the value itself as the actor id and its low ten bits as the entity index. In this file block 0 holds `0x7FFFFFF0`; the remaining blocks hold the `0x013ED...` values listed under Reading / Unpacking.

### eventCount

Little-endian `uint32_t` at block offset `4`. `0x100BD220` loads all 32 bits to bound its scan of the event-ID table, while `0x100BD290` loads the low 16 bits with sign extension to place the offset, ID and reference tables. In this file the upper 16 bits are `0` in every block and the counts for blocks 0 through 17 are `5, 2, 2, 2, 1, 1, 5, 1, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2`.

### eventOffsets

`eventCount` little-endian `uint16_t` byte offsets starting at block offset `8`. `0x100BD290` stores a pointer to this array. `0x100BCEC0` uses its first entry as the initial bytecode offset and an entry selected by a matched event ID; `0x100B3810` reads the entry for a request tag when queueing an event request. In this file every block has offset 0 as entry 0; blocks 0 and 6 have five increasing offsets (`0, 1, 0x32, 0x81, 0xF6` and `0, 1, 0x14, 0x42, 0x7E`), and the remaining two-event blocks hold `0, 1`.

### eventIds

`eventCount` little-endian `uint16_t` tags starting at block offset `8 + 2 * eventCount`. `0x100BD220` scans them for the current requested event ID or the `0xFFFE` fallback marker; `0x100BD290` and `0x100BCEC0` also compare them with the requested event ID or `0xFFFE`. In this file every block starts with `0xFFFF`, and the remaining IDs are `0x2710` through `0x2718` and `0x3E8` through `0x3F3`. The `0xFFFE` marker does not occur here.

### referenceCount

Little-endian `uint16_t` at block offset `8 + 4 * eventCount`. `0x100BD290` loads this count, stores it, and places the reference-value pointer one dword after this word. In this file the eighteen values are `9, 30, 70, 7, 0, 0, 14, 0, 16, 63, 28, 38, 27, 16, 7, 97, 10, 7` for blocks 0 through 17.

### skippedWordAfterReferenceCount

The sixteen bits at block offset `10 + 4 * eventCount`, immediately after `referenceCount`. `0x100BD290` advances over the four-byte pair containing the count and this word without loading this half; it is `0` in all eighteen blocks of this file. The bytes alone would also fit a 32-bit count, but the reader uses only the low 16 bits.

### referenceValues

`referenceCount` little-endian `uint32_t` values starting at block offset `12 + 4 * eventCount`. `0x100BD290` stores a pointer to the table. When a script operand has bit 15 set, `0x100AF5B0` reads the entry selected by the low 15 bits of the operand. In this file the entries range from small integers through values in the thousands and some large unsigned words such as `4294882444`.

### bytecodeSize

Little-endian `uint32_t` at block offset `12 + 4 * eventCount + 4 * referenceCount`. `0x100BD290` advances over this word without loading it and sets the bytecode pointer to the following byte; no listed reader reads its stored value. In this file the eighteen stored values are `365, 834, 1547, 79, 1, 1, 151, 1, 268, 725, 409, 442, 273, 185, 94, 948, 122, 122`, and each block's declared length is the bytecode end rounded up to a four-byte boundary with `0xFF` bytes.

### bytecode

`bytecodeSize` instruction bytes starting at block offset `16 + 4 * eventCount + 4 * referenceCount`. `0x100BC370` dispatches instructions starting from the bytecode offset selected through `eventOffsets`, and `0x100AF5B0` reads variable operands from it. `0x100BD290` stores its pointer. Individual opcode meanings are not described here.

### blockTail

Zero to three `0xFF` bytes after the bytecode, rounding the block to a four-byte boundary. In this file every block has exactly `(4 - bytecodeSize % 4) % 4` such bytes, all `0xFF`. The block walker at `0x100AEF90` skips them by advancing by the declared block size.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc12FileHeader` | once at file offset 0 | 1 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `blockCount` | `uint32_t` | +0x00 | constant | `18 (0x12)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All multi-byte integers are little-endian. Read the 32-bit block count at offset 0, then read that many 32-bit block byte lengths from offset 4. The first block begins at `4 + 4 * blockCount`; add each length to reach the next block, and check that the final offset equals the file length.

For each block, read `actorReference` and `eventCount` at offsets 0 and 4. Read `eventCount` 16-bit offsets at offset 8 and `eventCount` 16-bit IDs at offset `8 + 2 * eventCount`. At offset `8 + 4 * eventCount` read the 16-bit `referenceCount`, skip the next 16-bit word, then read `referenceCount` 32-bit reference values. Read the 32-bit `bytecodeSize` word, skip it, and take `bytecodeSize` bytes as bytecode. The rest of the block, up to three bytes, is `0xFF` padding. No packing, encryption, compression or scrambling step is applied.

The eighteen blocks of the single catalogued file are:

| Block | File offset | Size | `actorReference` | `eventCount` | `referenceCount` | `bytecodeSize` |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | `0x004C` | 440 | `0x7FFFFFF0` | 5 | 9 | 365 |
| 1 | `0x0204` | 980 | `0x013ED0E5` | 2 | 30 | 834 |
| 2 | `0x05D8` | 1852 | `0x013ED0E7` | 2 | 70 | 1547 |
| 3 | `0x0D14` | 132 | `0x013ED0EF` | 2 | 7 | 79 |
| 4 | `0x0D98` | 24 | `0x013ED0F0` | 1 | 0 | 1 |
| 5 | `0x0DB0` | 24 | `0x013ED0F1` | 1 | 0 | 1 |
| 6 | `0x0DC8` | 244 | `0x013ED0F2` | 5 | 14 | 151 |
| 7 | `0x0EBC` | 24 | `0x013ED0F3` | 1 | 0 | 1 |
| 8 | `0x0ED4` | 356 | `0x013ED0F4` | 2 | 16 | 268 |
| 9 | `0x1038` | 1004 | `0x013ED168` | 2 | 63 | 725 |
| 10 | `0x1424` | 548 | `0x013ED0F5` | 2 | 28 | 409 |
| 11 | `0x1648` | 620 | `0x013ED109` | 2 | 38 | 442 |
| 12 | `0x18B4` | 408 | `0x013ED11E` | 2 | 27 | 273 |
| 13 | `0x1A4C` | 276 | `0x013ED128` | 2 | 16 | 185 |
| 14 | `0x1B60` | 148 | `0x013ED12E` | 2 | 7 | 94 |
| 15 | `0x1BF4` | 1360 | `0x013ED130` | 2 | 97 | 948 |
| 16 | `0x2144` | 188 | `0x013ED169` | 2 | 10 | 122 |
| 17 | `0x2200` | 176 | `0x013ED166` | 2 | 7 | 122 |

The routine below parses the container, validates the size table and every block span, and prints each block's header values.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(data.Slice(at, 4));
static ushort ReadU16(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt16LittleEndian(data.Slice(at, 2));

static void ParseMisc12(string path)
{
    byte[] data = File.ReadAllBytes(path);
    var span = data.AsSpan();
    int blockCount = checked((int)ReadU32(span, 0));
    long tableEnd = 4L + 4L * blockCount;
    if (tableEnd > data.Length)
        throw new InvalidDataException("block size table does not fit");

    long blockAt = tableEnd;
    for (int i = 0; i < blockCount; ++i)
    {
        int size = checked((int)ReadU32(span, 4 + 4 * i));
        if (size < 16 || size % 4 != 0 || blockAt + size > data.Length)
            throw new InvalidDataException("invalid block span");
        var block = span.Slice(checked((int)blockAt), size);
        uint actorReference = ReadU32(block, 0);
        int eventCount = checked((int)ReadU32(block, 4));
        int referenceCountAt = checked(8 + 4 * eventCount);
        if (referenceCountAt + 4 > block.Length)
            throw new InvalidDataException("short event tables");
        int referenceCount = ReadU16(block, referenceCountAt);
        int bytecodeSizeAt = checked(referenceCountAt + 4 + 4 * referenceCount);
        if (bytecodeSizeAt + 4 > block.Length)
            throw new InvalidDataException("short reference table");
        uint bytecodeSize = ReadU32(block, bytecodeSizeAt);
        int bytecodeAt = bytecodeSizeAt + 4;
        long bytecodeEnd = bytecodeAt + (long)bytecodeSize;
        if (bytecodeEnd > block.Length)
            throw new InvalidDataException("bytecode exceeds block");
        int padding = block.Length - (int)bytecodeEnd;
        if (padding > 3 || padding != (4 - (int)(bytecodeSize % 4)) % 4)
            throw new InvalidDataException("invalid block tail length");
        for (int p = (int)bytecodeEnd; p < block.Length; ++p)
            if (block[p] != 0xFF)
                throw new InvalidDataException("block tail is not all 0xFF");
        Console.WriteLine($"block {i}: offset 0x{blockAt:X4}, size {size}, actor 0x{actorReference:X8}, events {eventCount}, refs {referenceCount}, bytecode {bytecodeSize}");
        blockAt += size;
    }
    if (blockAt != data.Length)
        throw new InvalidDataException("blocks do not reach the end of the file");
}
```

## Readers

No reader function is listed for `Misc_12` in the reader table. The event-data loaders and block readers cited under Fields decode this same block layout when an event data file is requested; their DAT-file mapping gives file id `67616` for event file number `2005`. The catalogue records no load of this file and no server request for event file `2005` was confirmed, so the file's actual loading path remains unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67616 | `ROM/216/48.DAT` | 8880 | unknown |
<!-- xidats:generated:end files -->
