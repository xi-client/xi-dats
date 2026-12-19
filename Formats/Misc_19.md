# `Misc_19`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `3` files, ids `67641..67643` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 3 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These three files are event-script containers that use the same layout as the zone event files. Each file has a four-byte block count, a table of 32-bit block sizes, and 25 variable-length blocks. Each block holds an actor reference, an event-count field, two 16-bit arrays for event entry offsets and event IDs, a reference-value table, a byte size word, and the event bytecode that the event virtual machine executes. Offsets and values are little-endian.

The event-file reader at `0x100AEC70` maps an event-file number to a DAT file number with four ranges: below `0x100` it adds `5820`, from `0x100` through `0x3E7` it adds `84735`, from `0x3E8` through `0x7CF` it adds `56881`, and from `0x7D0` upward it adds `65611`. The three catalogued file IDs `67641`, `67642` and `67643` therefore correspond to event-file numbers `2030`, `2031` and `2032`. The initializer at `0x100AEDF0` adds `1000` to the zone sub-number when that number is between `1000` and `1299` (giving event-file numbers `2000` through `2299`), or to the alternate selector when the primary and alternate selectors differ, and passes the result to `0x100AEC70`. None of these files is marked as seen loaded in the boot-run history, which does not prove that the client never loads them.

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67641 | 2030 | 25 | 216–656 | 2–5 | 6–43 | 154–501 | 1 |
| 67642 | 2031 | 25 | 216–656 | 2–5 | 6–43 | 154–501 | 1 |
| 67643 | 2032 | 25 | 216–656 | 2–5 | 6–43 | 154–501 | 1 |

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

| **header-size** | `4` |
|---|---|

```cpp
struct Misc19EventFileHeader {
    uint32_t blockCount;
};
```

The fixed header is followed by `blockCount` little-endian `uint32_t` block-size values. The first block begins at file offset `4 + 4 * blockCount`, and each block spans the number of bytes in its size entry. All block sizes in the three files are multiples of four, and the sizes plus the header account for the whole file.

Every block has the variable-length layout below. Let `E` be `eventCount` and `D` be `referenceCount`; offsets are relative to the start of the block.

| Offset | Type | Field | Meaning |
|---|---|---|---|
| `0` | `uint32_t` | `actorReference` | Reference resolved to an actor ID and entity index by `0x100AF270`. |
| `4` | `uint32_t` | `eventCount` | Number of entries in both event arrays. |
| `8` | `uint16_t[E]` | `eventOffsets` | Byte offsets into this block's bytecode, one per event. |
| `8 + 2*E` | `uint16_t[E]` | `eventIds` | Event tags paired by index with `eventOffsets`. |
| `8 + 4*E` | `uint16_t` | `referenceCount` | Number of 32-bit values in the reference table. |
| `10 + 4*E` | `uint16_t` | `skippedWordAfterReferenceCount` | Word the block reader steps over without reading its value. |
| `12 + 4*E` | `uint32_t[D]` | `referenceValues` | Values selected by high-bit-set script operands. |
| `12 + 4*E + 4*D` | `uint32_t` | `bytecodeSize` | Stored byte count before the bytecode; the client reader skips this word. |
| `16 + 4*E + 4*D` | `uint8_t[bytecodeSize]` | `bytecode` | Event instructions. |

Any bytes after the declared bytecode end through the block boundary are block padding. In all 75 blocks of the three files these are `0xFF` bytes that pad `bytecodeSize` to a multiple of four: 54 blocks have 2 pad bytes and 21 blocks have 3.

## Fields

### blockCount

A little-endian 32-bit count at file offset 0. `0x100AEF90` reads it to bound the block loop and to find the end of the size table; the client reads it once per loaded event file. In all 3 files it is `25` (0x19), and each file has 25 block-size entries followed by 25 blocks.

### blockSizeBytes

`blockCount` little-endian 32-bit byte counts immediately after the header. `0x100AEF90` reads each entry, shifts it right by two, and advances its block cursor by that many four-byte words to locate the next block. The reader does not derive the block boundary from the fields inside the block. In the three files the sizes range from `216` to `656` bytes, are all multiples of four, and together with the 104-byte header (4 bytes plus 25 size entries) sum to the 11136-byte file length.

### actorReference

The first dword of each block. `0x100AEF90` passes it to `0x100AF270`, which resolves the reference to an actor ID and an entity index and returns whether it resolved. The resolved actor ID and index are then passed together with the block to `0x100BD220` for the event-context check, and on a match to `0x1008EEB0` to create the entity event. In each file, block 0 carries `0x7FFFFFF0`; blocks 1 through 24 carry the sequence `0x01406331` through `0x01406348` in file 67641, `0x01407331` through `0x01407348` in file 67642, and `0x01408331` through `0x01408348` in file 67643.

### eventCount

A little-endian 32-bit count at block offset 4. `0x100BD220` reads the full dword as the number of 16-bit event IDs to scan and treats zero as no match. `0x100BD290` reads the low 16 bits as a signed count and uses it to locate the event-ID table and the reference table; `0x100BCEC0` also uses the signed count to bound its scans of `eventIds`. In each file, block 0 has `5` and each of blocks 1 through 24 has `2`.

### eventOffsets

A variable-length array of unsigned 16-bit byte offsets starting at block offset 8, one entry per event. `0x100BD290` stores a pointer to the array. `0x100BCEC0` reads entry 0 as the first script entry offset and reads the entry selected by the matched event index. `0x100B3810` reads entry `requestTag` when it adds a tagged request. Every entry in the three files is smaller than the block's `bytecodeSize`: block 0 has `0, 1, 2, 62, 88`; blocks 1 through 16 have `0, 1`; and blocks 17 through 24 have `0, 0`.

### eventIds

A variable-length array of unsigned 16-bit event tags starting at block offset `8 + 2 * eventCount`, paired by index with `eventOffsets`. `0x100BD220` scans it for the requested event ID or `0xFFFE` and returns a match if either is found. `0x100BD290` scans it for the requested event ID and then for `0xFFFE` to decide which event state to apply. `0x100BCEC0` scans it for the requested event ID and then for `0xFFFE` to select the entry offset to run. In each file, block 0 holds `0xFFFF, 0xFFFE, 0x0400, 0x2711, 0x2710`; each of blocks 1 through 24 holds `0xFFFF` and one value from `0x03E8` through `0x03FF`, and those 24 values cover the range once each.

### referenceCount

An unsigned 16-bit count at block offset `8 + 4 * eventCount`. `0x100BD290` reads it, stores it on the event context, and uses it to compute the start of the bytecode pointer past the reference values. The values in the three files range from `6` to `43` and consist of `6, 15, 17, 19, 25, 30, 32` and `43`.

### skippedWordAfterReferenceCount

The unsigned 16-bit word immediately after `referenceCount`, at block offset `10 + 4 * eventCount`. `0x100BD290` steps over the four-byte reference-table header while locating `referenceValues`; it does not load this word. It is `0` in all 75 blocks of the three files. The setup routine skips its value.

### referenceValues

A variable-length array of `referenceCount` little-endian 32-bit values starting at block offset `12 + 4 * eventCount`. `0x100BD290` stores a pointer to its first entry. `0x100AF5B0` reads an entry when a script variable operand has bit 15 set, using the operand's low 15 bits as the index. Across the 75 blocks of the three files the array holds 1,749 dwords (583 per file). What individual values mean is script-defined and is not fixed by this layout.

### bytecodeSize

A little-endian 32-bit word at block offset `12 + 4 * eventCount + 4 * referenceCount`. `0x100BD290` advances one dword past the counted reference values to the bytecode pointer without reading this word's value. No listed reader loads or stores this value; the block-size table, not this word, determines where the next block starts. In the three files its values range from `154` to `501` and consist of `154, 206, 217, 310, 345, 402, 413` and `501`.

### bytecode

The instruction bytes beginning at block offset `16 + 4 * eventCount + 4 * referenceCount`. `0x100BCDC0` reads the byte selected by the current instruction offset and passes it to `0x100BC370`, which dispatches the event opcode; `0x100AF5B0` and other opcode handlers read operands from these bytes. `eventOffsets` select entry positions inside this array. Every `eventOffsets` entry in the three files is smaller than the block's stored byte count; the remaining bytes through the block boundary are padding.

### blockPadding

The bytes between the declared bytecode end and the block boundary. `0x100AEF90` advances to the next block by the block-size entry rather than by the bytecode end, and none of the listed readers inspects these bytes. In all 75 blocks they are `0xFF` bytes: 2 bytes in 54 blocks and 3 bytes in 21, completing `bytecodeSize` to a multiple of four.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`3` of `3` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc19EventFileHeader` | once at file offset 0 | 3 | 3 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `blockCount` | `uint32_t` | +0x00 | constant | `25 (0x19)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `blockCount` | `Misc19EventFileHeader` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x1008EEB0`, `0x100AEB30`, `0x100AEC70`, `0x100AED10`, `0x100AEDF0`, `0x100AEF90`, `0x100AF270`, `0x100AF5B0`, `0x100B3810`, `0x100BC370`, `0x100BCDC0`, `0x100BCEC0`, `0x100BD220`, `0x100BD290`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the file as little-endian data; no packing, encryption or compression is applied. Check that the four-byte header and its size table fit. Start the first block at `4 + 4 * blockCount` and advance through the blocks using the declared byte sizes. For each block read the actor reference and event count, locate the event-offset and event-ID arrays, skip the two-byte word after the 16-bit reference count, locate the reference values, step over the 32-bit bytecode-size word, and take the bytecode slice of the declared length. Reject a file if any table or bytecode span crosses its block or if the blocks do not end exactly at EOF.

This example reads `ROM/373/40.DAT`, validates its 25 blocks, and counts their events.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint U32(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(data.Slice(at, 4));
static ushort U16(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt16LittleEndian(data.Slice(at, 2));

static void ReadMisc19EventFile(string path)
{
    var data = File.ReadAllBytes(path).AsSpan();
    if (data.Length < 4) throw new InvalidDataException("short header");
    int blockCount = checked((int)U32(data, 0));
    int blockStart = checked(4 + 4 * blockCount);
    if (blockStart > data.Length) throw new InvalidDataException("short block-size table");
    int eventTotal = 0;

    for (int i = 0; i < blockCount; ++i)
    {
        int blockSize = checked((int)U32(data, 4 + 4 * i));
        if (blockSize < 16 || blockSize > data.Length - blockStart)
            throw new InvalidDataException("invalid block size");
        var block = data.Slice(blockStart, blockSize);
        uint actorReference = U32(block, 0);
        int eventCount = checked((int)U32(block, 4));
        int referenceCountAt = checked(8 + 4 * eventCount);
        if (referenceCountAt + 4 > block.Length)
            throw new InvalidDataException("short event arrays");

        for (int j = 0; j < eventCount; ++j)
        {
            ushort offset = U16(block, 8 + 2 * j);
            ushort id = U16(block, 8 + 2 * eventCount + 2 * j);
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

        eventTotal += eventCount;
        blockStart = checked(blockStart + blockSize);
    }

    if (blockStart != data.Length) throw new InvalidDataException("trailing file bytes");
    Console.WriteLine($"{blockCount} blocks, {eventTotal} events");
}

ReadMisc19EventFile("ROM/373/40.DAT"); // 25 blocks, 53 events
```

## Readers

- `0x100AEC70` maps an event-file number to a DAT file number with the four range branches and queues an asynchronous read with `0x100AED10` as its completion callback.
- `0x100AED10` is the read callback: on success it stores the returned buffer as the current event data and sets the completion byte; on failure it prints a diagnostic, frees the buffer, and stores `-1`.
- `0x100AEB30` reads the event-data status, retries the read when it failed, and calls `0x100AEF90` once both the event data and the event-message buffer are ready.
- `0x100AEF90` reads `blockCount`, walks the blocks using the size table, resolves each block's `actorReference` with `0x100AF270`, checks its event IDs with `0x100BD220`, and calls `0x1008EEB0` to create the entity event.
- `0x100AF270` resolves a 32-bit actor reference to an actor ID and entity index, handling local-player, party, selectors, and server-id forms.
- `0x100BD220` reads `eventCount` and scans the following `eventIds` array for the requested event ID or the `0xFFFE` fallback.
- `0x1008EEB0` creates and attaches the entity's event object from the block record, discarding it if the entity loses appearance flag bit 7.
- `0x100BD290` initializes an event object from a block: reads the low 16 bits of `eventCount`, locates `eventOffsets`, `eventIds`, `referenceCount`, `referenceValues` and `bytecode`, and scans `eventIds` for the requested ID or `0xFFFE`.
- `0x100BCEC0` starts an event script from `eventOffsets[0]`, runs it to its first yield, scans `eventIds` for the requested ID or `0xFFFE`, and re-seeds the request slot with the matched `eventOffsets` entry.
- `0x100BCDC0` returns if no event bytecode exists and otherwise reads `bytecode[instructionOffset]` and executes opcodes through `0x100BC370` until the script yields.
- `0x100BC370` dispatches the event opcode currently held in the instruction stream to its handler.
- `0x100AF5B0` reads a script variable operand; when bit 15 is set it indexes `referenceValues` with the low 15 bits, otherwise it reads the local, zone, or entity variable selected by the ID.
- `0x100B3810` adds a tagged request to an event request slot and stores `eventOffsets[requestTag]` as the slot's entry offset.
- `0x100AEDF0` initializes zone event state, chooses the event-file number including sub-zone numbers of `1000` through `1299`, and calls `0x100AEC70`.

<!-- xidats:generated:begin readers -->
- `0x100AEC70`
- `0x100AED10`
- `0x100AEB30`
- `0x100AEF90`
- `0x100AF270`
- `0x100BD220`
- `0x1008EEB0`
- `0x100BD290`
- `0x100BCEC0`
- `0x100BCDC0`
- `0x100BC370`
- `0x100AF5B0`
- `0x100B3810`
- `0x100AEDF0`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67641 | `ROM/373/40.DAT` | 11136 | unknown |
| 67642 | `ROM/373/41.DAT` | 11136 | unknown |
| 67643 | `ROM/376/30.DAT` | 11136 | unknown |
<!-- xidats:generated:end files -->
