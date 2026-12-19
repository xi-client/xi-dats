# `Misc_49`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `2` files, ids `67632..67633` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 2 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These two files are zone event-script data files. Each file is a header holding a block count and a block-size table, followed by that many event data blocks. Every block binds an actor reference to one or more event IDs and event script offsets, a table of immediate reference values and a bytecode program for the event interpreter. Both files contain 73 blocks and are 14,120 bytes long.

The client selects such a file by event file number. The routine at `0x100AEDF0` chooses the event file number from the zone sub-number when that sub-number is `1000..1299` (`fileNo = zone_sub_no + 1000`), or from the alternate event-file selector plus `1000` when the two selectors differ; otherwise it uses the primary selector. It then calls `0x100AEC70`, which maps the event file number to a DAT file number: below `0x100` it adds `5820`, below `0x3E8` it adds `84735`, below `0x7D0` it adds `56881`, and from `0x7D0` upward it adds `65611` (`0x1004B`). File id `67632` is event file number `2021` (`2021 + 65611`) and file id `67633` is event file number `2022` (`2022 + 65611`), so they are the files requested for event file numbers 2021 and 2022.

When the read completes, `0x100AEB30` calls `0x100AEF90`, which reads the block count and size table, walks every block, reads each block's actor reference, resolves it with `0x100AF270`, checks its event IDs with `0x100BD220`, and passes a matching block to the entity event constructor at `0x1008EEB0`, which calls `0x100BD290` to initialize the event context and its bytecode pointer. The interpreter then runs the bytecode through `0x100BC370` and `0x100BCDC0`.

The two files have the same length and the same block sizes and are identical except for one byte in each of the 72 blocks after block 0: the second byte of `actorReference` is `0xD2` in id `67632` and `0xE2` in id `67633`. Block 0 of both files stores `actorReference` `0x7FFFFFF0`, which `0x100AF270` resolves to the local player. The first byte `0x49` of each file is the low byte of the block count `73`; it is not a format tag.

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67632 | 2021 | 73 | 84–712 | 2–4 | 3–47 | 47–497 | 1 |
| 67633 | 2022 | 73 | 84–712 | 2–4 | 3–47 | 47–497 | 1 |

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

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct EventDataFileHeader {
    uint32_t blockCount;    // +0x00: number of block records; the size table follows at +0x04
};
#pragma pack(pop)
```

After the four-byte header the file holds `blockCount` 32-bit block sizes, then the blocks themselves in the same order. The blocks are variable-length records with three count-driven arrays; those arrays cannot be declared with fixed array bounds, so the complete file and block layout is listed here as tables.

| File offset | Field | Type |
|---|---|---|
| `+0x00` | `blockCount` | `uint32_t` |
| `+0x04` | `blockSizes[blockCount]` | `uint32_t[blockCount]` |
| `+0x04 + 4*blockCount` | `blocks[blockCount]` | `EventDataRecord[blockCount]` |

Each block has this layout (`E` is `eventCount`, `D` is `referenceCount`):

| Block offset | Field | Type |
|---|---|---|
| `+0x00` | `actorReference` | `uint32_t` |
| `+0x04` | `eventCount` | `uint32_t` |
| `+0x08` | `eventOffsets[E]` | `uint16_t[E]` |
| `+0x08 + 2*E` | `eventIds[E]` | `uint16_t[E]` |
| `+0x08 + 4*E` | `referenceCount` | `uint16_t` |
| `+0x0A + 4*E` | `referenceHeaderTail` | `uint16_t` |
| `+0x0C + 4*E` | `referenceValues[D]` | `uint32_t[D]` |
| `+0x0C + 4*E + 4*D` | `bytecodeSize` | `uint32_t` |
| `+0x10 + 4*E + 4*D` | `bytecode[bytecodeSize]` | `uint8_t[bytecodeSize]` |
| block end | padding | `0..3` bytes of `0xFF` |

## Fields

### blockCount

Little-endian `uint32_t` at file offset `0`. It states how many size entries and blocks follow and is read by `0x100AEF90` at the start of its block walk; that routine loops over `blockCount` blocks and advances through the blocks using the size table. The census reports `73 (0x49)` in both files, so the size table occupies `73 * 4 = 292` bytes and the blocks begin at file offset `4 + 292 = 296` (`0x128`).

### blockSizes

An array of `blockCount` little-endian `uint32_t` values starting at file offset `4`, one byte size per block in file order. `0x100AEF90` reads each entry and shifts it right by 2 to advance its dword cursor (`size / 4`) from one block to the next. In both files the sizes are `144` once (block 0), `380` three times, `712` ten times, `92` fifty-eight times, and `84` once; all are multiples of four, their sum is `13,824`, and `4 + 4*73 + 13,824 = 14,120`, the file length.

### actorReference

Little-endian `uint32_t` at block offset `0`. `0x100AEF90` loads it and passes it to `0x100AF270`, which resolves the actor. For the values `0x7FFFFFC0` and `0x7FFFFFF0`, `0x100AF270` writes the local player's unique id and entity index; other values are returned unchanged as the actor id with the low 10 bits as the entity index. Block 0 of both files stores `0x7FFFFFF0`. Blocks 1 through 72 store `0x013FD299` through `0x013FD2E6` in id `67632` and `0x013FE299` through `0x013FE2E6` in id `67633`, skipping the six values from `0x013FD2A6` through `0x013FD2AB` (and the corresponding `0x013FE2A6` through `0x013FE2AB` values); their low 10 bits are `0x299` through `0x2E6` with that same skip (`665` through `742`).

### eventCount

Little-endian `uint32_t` at block offset `4`. `0x100BD220` reads the full dword as the number of event ID entries to scan. `0x100BD290` copies only the low 16 bits into the event context as a signed event count and uses that to skip the offset and ID tables. In both files block 0 has `4` and the other 72 blocks have `2`; the upper 16 bits are `0` in every block of both files.

### eventOffsets

An array of `eventCount` little-endian `uint16_t` values at block offset `8`, giving byte offsets into the block's bytecode. `0x100BD290` stores a pointer to this array in the event context, and `0x100BCEC0` seeds the instruction offset from `eventOffsets[0]`, then from `eventOffsets[eventIndex]` after matching an event ID. In both files block 0 stores `0`, `1`, `2` and `28`; every other block stores `0` and `1`. Every offset is smaller than that block's `bytecodeSize` (the largest offset is `28` and the smallest `bytecodeSize` is `47`).

### eventIds

An array of `eventCount` little-endian `uint16_t` values immediately after `eventOffsets`, at block offset `8 + 2*eventCount`. `0x100BD220` scans these IDs for the requested event ID or for `0xFFFE`, and `0x100BCEC0` matches the requested event ID and falls back to `0xFFFE` in the same array. In both files every block starts its ID array with `0xFFFF`. Block 0 then stores `0xFFFE`, `0x2711` and `0x2710`; each of the other 72 blocks stores one second ID, and those 72 second IDs are distinct values from `0x3E8` to `0x44F` (`1000` to `1103`). Across both files the arrays contain 76 distinct event IDs in total.

### referenceCount

Little-endian `uint16_t` at block offset `8 + 4*eventCount`, the first two bytes of the four-byte reference-table header. `0x100BD290` loads it as an unsigned 16-bit count, records it in the event context, and uses it to locate `referenceValues` and to step past the reference values to the bytecode. In each file it is `4` in 59 blocks (including block 0), `47` in 10 blocks, `23` in 3 blocks, and `3` in 1 block.

### referenceHeaderTail

Little-endian `uint16_t` immediately after `referenceCount`, at block offset `0x0A + 4*eventCount`. The setup routine skips this field. `0x100BD290` reads the 16-bit count at the start of the reference-table header, then adds 4 to the table address so the two trailing bytes are stepped over without a load, and none of the listed readers reads them. It is `0` in every block of both files.

### referenceValues

An array of `referenceCount` little-endian `uint32_t` values immediately after the reference-table header, at block offset `0x0C + 4*eventCount`. `0x100BD290` stores a pointer to this array in the event context. Script operands with bit 15 set index this table: `0x100AF5B0` masks the operand with `0x7FFF` and loads `referenceValues[index]` (at instruction `0x100AF85F`). The values are consumed by script opcodes; for example block 0 of both files stores `1`, `0`, `120` and `200`, and block 14 of both files stores `0x1C40`, `0x1C41`, `1` and `0`.

### bytecodeSize

Little-endian `uint32_t` immediately after `referenceValues`, at block offset `0x0C + 4*eventCount + 4*referenceCount`. The setup routine skips this field. `0x100BD290` computes the bytecode pointer as `referenceValues + 4*referenceCount + 4`, stepping over the size dword without loading it, and none of the listed readers reads it. In each file its values range from `47` to `497` and sum to `8,800`; after the bytecode of that many bytes, `(4 - (bytecodeSize % 4)) % 4` bytes of `0xFF` pad the block to its stored size.

### bytecode

`bytecodeSize` bytes immediately after the `bytecodeSize` dword, at block offset `0x10 + 4*eventCount + 4*referenceCount`. `0x100BCDC0` fetches the opcode byte at `bytecode + instructionOffset` and passes it to `0x100BC370`, which dispatches it to a handler. Handlers read 16-bit little-endian and 32-bit little-endian operands from the bytecode through `0x100AFB80` and `0x100AFBB0`. The initial instruction offset comes from `eventOffsets` through `0x100BCEC0`. The individual bytecode programs differ from block to block; the `0..3` bytes after the bytecode are `0xFF` padding as described under `bytecodeSize`.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2` of `2` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `EventDataFileHeader` | once at file offset 0 | 2 | 2 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `blockCount` | `uint32_t` | +0x00 | constant | `73 (0x49)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `blockCount` | `EventDataFileHeader` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x100AEC70`, `0x100AEDF0`, `0x100AEF90`, `0x100AF270`, `0x100AF5B0`, `0x100AFB80`, `0x100AFBB0`, `0x100BC370`, `0x100BCDC0`, `0x100BCEC0`, `0x100BD220`, `0x100BD290`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All multi-byte integers are little-endian. No compression, encryption or scrambling step is verified for this format. Read `blockCount` at file offset 0, read that many 32-bit block sizes, then parse each block at the running sum of the sizes. Inside a block read `actorReference` and `eventCount`, read `eventCount` 16-bit event offsets and `eventCount` 16-bit event IDs, read the 16-bit `referenceCount` and the 16-bit unused tail, read `referenceCount` 32-bit reference values, read the 32-bit `bytecodeSize`, and then read `bytecodeSize` bytecode bytes. The rest of the block, if any, is `0xFF` alignment padding.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static ushort ReadU16(byte[] data, ref int at)
{
    ushort value = BinaryPrimitives.ReadUInt16LittleEndian(data.AsSpan(at, 2));
    at += 2;
    return value;
}

static uint ReadU32(byte[] data, ref int at)
{
    uint value = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(at, 4));
    at += 4;
    return value;
}

static void ParseEventDataFile(string path)
{
    byte[] data = File.ReadAllBytes(path);
    int at = 0;
    int blockCount = checked((int)ReadU32(data, ref at));
    int[] blockSizes = new int[blockCount];
    for (int i = 0; i < blockCount; i++)
        blockSizes[i] = checked((int)ReadU32(data, ref at));

    for (int block = 0; block < blockCount; block++)
    {
        int blockEnd = at + blockSizes[block];
        if (blockEnd > data.Length)
            throw new InvalidDataException("block extends past the end of the file");

        uint actorReference = ReadU32(data, ref at);
        int eventCount = checked((int)ReadU32(data, ref at));
        ushort[] eventOffsets = new ushort[eventCount];
        ushort[] eventIds = new ushort[eventCount];
        for (int i = 0; i < eventCount; i++)
            eventOffsets[i] = ReadU16(data, ref at);
        for (int i = 0; i < eventCount; i++)
            eventIds[i] = ReadU16(data, ref at);

        int referenceCount = ReadU16(data, ref at);
        _ = ReadU16(data, ref at);
        uint[] referenceValues = new uint[referenceCount];
        for (int i = 0; i < referenceCount; i++)
            referenceValues[i] = ReadU32(data, ref at);

        int bytecodeSize = checked((int)ReadU32(data, ref at));
        if (at + bytecodeSize > blockEnd)
            throw new InvalidDataException("bytecode extends past the block");
        int bytecodeStart = at;
        at += bytecodeSize;
        while (at < blockEnd)
        {
            if (data[at] != 0xFF)
                throw new InvalidDataException("unexpected block padding byte");
            at++;
        }

        Console.WriteLine(
            $"block {block}: actor 0x{actorReference:X8}, events {eventCount}, " +
            $"ids [{string.Join(",", Array.ConvertAll(eventIds, id => $"0x{id:X}"))}], " +
            $"references {referenceCount}, bytecode {bytecodeSize} bytes at 0x{bytecodeStart:X}");
    }
    if (at != data.Length)
        throw new InvalidDataException("blocks do not cover the file");
}
```

## Readers

- `0x100AEDF0` chooses the event file number from the zone sub-number or the alternate selector and requests that event file.
- `0x100AEC70` maps an event file number to a DAT file number and queues the asynchronous read; the branches add `5820`, `84735`, `56881` or `65611`.
- `0x100AEF90` reads `blockCount` and `blockSizes`, walks every block, reads `actorReference`, and checks the block through `0x100AF270` and `0x100BD220`.
- `0x100AF270` resolves an `actorReference` to an actor id and entity index; its local-player special values select the local player, while other values keep the reference and take the low 10 bits as the entity index.
- `0x100BD220` reads the full 32-bit `eventCount` and scans `eventIds` for the requested event ID or `0xFFFE`.
- `0x100BD290` reads the low 16 bits of `eventCount`, copies pointers to `eventOffsets` and `eventIds`, reads `referenceCount` and the `referenceValues` pointer, and computes the bytecode pointer past the reference table and size dword.
- `0x100BCEC0` seeds the instruction offset from `eventOffsets[0]`, runs the script until it yields, then matches the requested event ID or `0xFFFE` in `eventIds` and reseeds from the matched `eventOffsets` entry.
- `0x100AF5B0` reads a script value; for an operand with bit 15 set it indexes `referenceValues` with the operand masked by `0x7FFF`.
- `0x100BC370` dispatches the current event opcode to its handler.
- `0x100BCDC0` fetches the opcode byte at `bytecode + instructionOffset` and calls `0x100BC370` until the handler yields.
- `0x100AFB80` reads a 16-bit little-endian operand from the bytecode at `instructionOffset + dataBase`.
- `0x100AFBB0` reads a 32-bit little-endian operand from the bytecode at `instructionOffset + dataBase`.

<!-- xidats:generated:begin readers -->
- `0x100AEC70`
- `0x100AEDF0`
- `0x100AEF90`
- `0x100AF270`
- `0x100BD220`
- `0x100BD290`
- `0x100BCEC0`
- `0x100AF5B0`
- `0x100BC370`
- `0x100BCDC0`
- `0x100AFB80`
- `0x100AFBB0`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67632 | `ROM/363/63.DAT` | 14120 | unknown |
| 67633 | `ROM/363/64.DAT` | 14120 | unknown |
<!-- xidats:generated:end files -->
