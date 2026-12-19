# `Misc_0A`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `67619..67619` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This group contains one file, `ROM/238/85.DAT` (id 67619), and its first four bytes are the block count `10` (`0x0A`). The file is an event-data file in the same on-disk block format as the zone event files: a block count, a table of block byte sizes, and one event block per entry.

December `0x100AEC70` maps an event-file selector to a DAT id. For selectors of `2000` and above it adds `65611`, so selector `2008` maps to file id `67619`. The asynchronous read is started by that routine and awaited by `0x100AEB30`, which then calls `0x100AEF90` to walk the blocks. `0x100AEF90` reads the block count and size table, resolves each block's actor reference through `0x100AF270`, and checks the block's event IDs through `0x100BD220`. When a block matches, `0x100BD290` initializes the script context from that block's event offsets, event IDs, reference table and bytecode. The catalogue records no observed client load for this file, and no lookup row maps it yet; the reachability entry is unknown.

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67619 | 2008 | 10 | 24–1852 | 1–11 | 0–70 | 1–1547 | 0 |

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

```cpp
struct Misc0AFileHeader {
    uint32_t blockCount;
};
```

The fixed header is followed by `blockCount` little-endian `uint32_t` block sizes. The first block starts at file offset `4 + 4 * blockCount`, and each block occupies its table entry's byte count. Every entry is a multiple of four in this file.

Each block is variable length. Let `E` be `eventCount`, `D` be `referenceCount`, and let all offsets below be relative to the block start.

| Offset | Type | Field | Meaning |
|---|---|---|---|
| `0` | `uint32_t` | `actorReference` | Entity or local-player reference resolved by `0x100AF270`. |
| `4` | `uint32_t` | `eventCount` | Number of entries in both event arrays. |
| `8` | `uint16_t[E]` | `eventOffsets` | Byte offsets into this block's bytecode. |
| `8 + 2*E` | `uint16_t[E]` | `eventIds` | Event tags paired by index with `eventOffsets`. |
| `8 + 4*E` | `uint16_t` | `referenceCount` | Number of 32-bit entries in `referenceValues`. |
| `10 + 4*E` | `uint16_t` | `unusedHeaderTail` | Two bytes the reader steps over. |
| `12 + 4*E` | `uint32_t[D]` | `referenceValues` | Immediate data values selected by script operands. |
| `12 + 4*E + 4*D` | `uint32_t` | `bytecodeSize` | Stored byte count before the bytecode. |
| `16 + 4*E + 4*D` | `uint8_t[bytecodeSize]` | `bytecode` | Event instructions. |
| `16 + 4*E + 4*D + bytecodeSize` | `uint8_t[...]` | `blockPadding` | Zero to three `0xFF` bytes completing the block. |

## Fields

### blockCount

Little-endian `uint32_t` at file offset `0`, the number of blocks. The generated census reads it once in the file and classifies it as the constant `10 (0xA)`. `0x100AEF90` loads this dword as the block-loop bound and locates the size table immediately after it.

### blockSizes

Ten little-endian `uint32_t` values beginning at file offset `4`, one byte length per block. `0x100AEF90` reads entry `i`, shifts it right by two, and advances the block cursor by that many 32-bit units; every entry is a multiple of four. The ten entries sum to `6,064` bytes, starting at offset `44` and ending at the file length of `6,108` bytes. The generated census covers the fixed header only; these entries are variable in length.

### actorReference

Little-endian `uint32_t` at block offset `0`. `0x100AEF90` loads it and passes it to `0x100AF270`, which resolves special references (including `0x7FFFFFF0` for the local player) or server ids to an actor id and entity index. `0x100AEF90` then looks up that entity and starts its event through `0x100BD290`. Block 0 holds `0x7FFFFFF0`; the other nine blocks hold `0x013F0058`, `0x013F005A`, `0x013F0062`, `0x013F0063`, `0x013F0064`, `0x013F0065`, `0x013F0066`, `0x013F0067` and `0x013F0068`. The generated census covers the fixed header only.

### eventCount

Little-endian `uint32_t` at block offset `4`, the number of entries in both `eventOffsets` and `eventIds`. `0x100BD220` reads it to bound its scan of `eventIds`; `0x100BD290` reads its low 16-bit half as the event count and uses it to locate the offset table, the ID table, the reference table and the bytecode. The ten blocks hold `5`, `2`, `2`, `2`, `1`, `1`, `3`, `1`, `11` and `2` events. The generated census covers the fixed header only.

### eventOffsets

`E` little-endian `uint16_t` values at block offset `8`, giving byte offsets from the start of `bytecode` for each event. `0x100BD290` stores the table address in the event context; the script VM reads the selected entry when it starts a script. The first entry is `0` in every block of this file. The generated census covers the fixed header only.

### eventIds

`E` little-endian `uint16_t` tags beginning at block offset `8 + 2*E`, paired by index with `eventOffsets`. `0x100BD220` scans the tags for the requested event id or the `0xFFFE` fallback tag and stops at the first match; `0x100BD290` also scans them for the requested event id and `0xFFFE`. Every block of this file begins with tag `0xFFFF`, which is not the `0xFFFE` fallback; the other tags are `0x2710` through `0x2718`, `0x64` through `0x69` and `0x6A` through `0x6E`. The generated census covers the fixed header only.

### referenceCount

Little-endian `uint16_t` at block offset `8 + 4*E`, the number of 32-bit entries in `referenceValues`. `0x100BD290` loads it, stores it in the event context and advances over the reference table to reach the bytecode. The ten blocks hold `9`, `30`, `70`, `7`, `0`, `0`, `7`, `0`, `68` and `33` reference values. The generated census covers the fixed header only.

### unusedHeaderTail

Two bytes at block offset `10 + 4*E`, immediately after `referenceCount`. `0x100BD290` steps over these bytes without loading or storing them, and no other listed reader reads them. The two bytes are zero in all ten blocks, so all 20 bytes across the file are zero. The generated census covers the fixed header only.

### referenceValues

`D` little-endian `uint32_t` values beginning at block offset `12 + 4*E`. `0x100BD290` stores the table address in the event context. `0x100AF5B0` reads an entry when a script variable operand has bit 15 set, using the low 15 bits as the index into this table. The generated census covers the fixed header only because the array length is `referenceCount`.

### bytecodeSize

Little-endian `uint32_t` immediately after `referenceValues`, at block offset `12 + 4*E + 4*D`. It stores the byte length of `bytecode`. `0x100BD290` steps over this word to compute the bytecode pointer and never reads its value through the listed readers; the `blockSizes` entry determines where the next block starts. The ten stored values are `365`, `834`, `1547`, `79`, `1`, `1`, `66`, `1`, `1269` and `703` bytes. The generated census covers the fixed header only.

### bytecode

Event instruction bytes beginning at block offset `16 + 4*E + 4*D`, `bytecodeSize` bytes long. `0x100BD290` sets the event context's bytecode pointer to this address; `0x100BC370` dispatches opcodes fetched from it, and `0x100AF5B0` reads variable operands from it. The `eventOffsets` entries are byte offsets into this area. The generated census covers the fixed header only.

### blockPadding

Trailing bytes between the end of `bytecode` and the end of the block. For each of the ten blocks the count is `(4 - bytecodeSize % 4) % 4` bytes, every padding byte is `0xFF`, and the declared block size includes them. `0x100AEF90` advances to the next block by the declared block size; the listed readers do not consume these bytes as script data. The generated census covers the fixed header only.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc0AFileHeader` | once at file offset 0 | 1 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `blockCount` | `uint32_t` | +0x00 | constant | `10 (0xA)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `blockCount` | `Misc0AFileHeader` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x100AEB30`, `0x100AEC70`, `0x100AEF90`, `0x100AF270`, `0x100AF5B0`, `0x100BC370`, `0x100BD220`, `0x100BD290`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the file as little-endian data. No compression, encryption or scrambling is applied to the blocks.

1. Read `blockCount` at offset `0`.
2. Read `blockCount` little-endian `uint32_t` block sizes starting at offset `4`. The block area starts at `4 + 4 * blockCount`; the block sizes must sum to the rest of the file.
3. For each block, read `actorReference` and `eventCount` at offsets `0` and `4`. Read `eventCount` 16-bit offsets at offset `8`, then `eventCount` 16-bit IDs immediately after them, then the 16-bit `referenceCount`.
4. Skip the two bytes after `referenceCount`, read `referenceCount` 32-bit reference values, then skip the 32-bit `bytecodeSize` word. The bytecode starts after that word and occupies `bytecodeSize` bytes; the declared block size includes the remaining padding.
5. Advance to the next block by the block size from the size table.

This program reads `ROM/238/85.DAT` and prints each block's header values.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint U32(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(data.Slice(at, 4));
static ushort U16(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt16LittleEndian(data.Slice(at, 2));

static void ReadMisc0A(byte[] file)
{
    var data = file.AsSpan();
    int blockCount = checked((int)U32(data, 0));
    int blockStart = checked(4 + 4 * blockCount);
    if (blockStart > data.Length)
        throw new InvalidDataException("short size table");

    for (int i = 0; i < blockCount; ++i)
    {
        int blockSize = checked((int)U32(data, 4 + 4 * i));
        if (blockSize < 16 || blockSize > data.Length - blockStart)
            throw new InvalidDataException("invalid block size");
        var block = data.Slice(blockStart, blockSize);
        uint actorReference = U32(block, 0);
        int eventCount = checked((int)U32(block, 4));
        int eventIdsAt = checked(8 + 2 * eventCount);
        int referenceCountAt = checked(8 + 4 * eventCount);
        if (referenceCountAt + 4 > block.Length)
            throw new InvalidDataException("short event arrays");

        var offsets = new ushort[eventCount];
        var ids = new ushort[eventCount];
        for (int j = 0; j < eventCount; ++j)
        {
            offsets[j] = U16(block, 8 + 2 * j);
            ids[j] = U16(block, eventIdsAt + 2 * j);
        }

        int referenceCount = U16(block, referenceCountAt);
        int referencesAt = checked(referenceCountAt + 4);
        int bytecodeSizeAt = checked(referencesAt + 4 * referenceCount);
        int bytecodeAt = checked(bytecodeSizeAt + 4);
        if (bytecodeAt > block.Length)
            throw new InvalidDataException("short reference table");

        int bytecodeSize = checked((int)U32(block, bytecodeSizeAt));
        if (bytecodeSize > block.Length - bytecodeAt)
            throw new InvalidDataException("short bytecode");

        Console.WriteLine(
            $"block {i}: actor 0x{actorReference:X8}, events {eventCount}, " +
            $"references {referenceCount}, bytecode {bytecodeSize} bytes, " +
            $"first offset {offsets[0]}, first id 0x{ids[0]:X4}");
        blockStart = checked(blockStart + blockSize);
    }

    if (blockStart != data.Length)
        throw new InvalidDataException("trailing file bytes");
}

ReadMisc0A(File.ReadAllBytes("ROM/238/85.DAT"));
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100AEB30`
- `0x100AEC70`
- `0x100AEF90`
- `0x100AF270`
- `0x100AF5B0`
- `0x100BC370`
- `0x100BD220`
- `0x100BD290`
<!-- xidats:generated:end readers -->

- `0x100AEB30` waits for the event-data read and calls `0x100AEF90` once the buffer is available.
- `0x100AEC70` maps an event-file selector to a DAT file id (adding `65611` for selectors of `2000` and above) and queues the read.
- `0x100AEF90` reads `blockCount`, walks the block size table, resolves each block's `actorReference`, and checks its event IDs.
- `0x100AF270` resolves an actor reference to an actor id and entity index.
- `0x100AF5B0` reads `referenceValues` for script variable operands with bit 15 set.
- `0x100BC370` dispatches script opcodes from `bytecode`.
- `0x100BD220` scans a block's `eventIds` for the requested event id or `0xFFFE`.
- `0x100BD290` locates the event arrays, reference table and bytecode in a matching block and initializes the script context.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67619 | `ROM/238/85.DAT` | 6108 | unknown |
<!-- xidats:generated:end files -->
