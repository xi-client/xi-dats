# `Misc_03`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `4` files, ids `67620..67626` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 4 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

These four files are event DAT files for the event file numbers 2009, 2010, 2011 and 2015. The event-file loader at `0x100AEC70` turns a event file number into a file ID: for a event file at or above 2000 it adds 65611, so event file 2009 is file 67620, event file 2010 is 67621, event file 2011 is 67622 and event file 2015 is 67626. The same routine uses base 56881 for event file numbers 1000 through 1999, base 84735 for event file numbers 256 through 999, and base 5820 for event file numbers 0 through 255. `0x100AEB30` waits for the read to complete, `0x100AEF90` walks the block directory and selects blocks to start, and the event VM reads the per-entity event scripts from those blocks.

The four files use one fixed layout: a block-count word, a size table of `blockCount` 32-bit entries, and then `blockCount` variable-length blocks of the declared sizes. All four files declare `blockCount` 3 and have the same block sizes `2976`, `384` and `236`; across the four files the blocks are byte-identical except for the `actorReference` word of the first and third blocks. The catalogue marks none of these files as seen loaded; that does not show they are never loaded.

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67620 | 2009 | 3 | 236–2976 | 3–8 | 6–94 | 171–2569 | 0 |
| 67621 | 2010 | 3 | 236–2976 | 3–8 | 6–94 | 171–2569 | 0 |
| 67622 | 2011 | 3 | 236–2976 | 3–8 | 6–94 | 171–2569 | 0 |
| 67626 | 2015 | 3 | 236–2976 | 3–8 | 6–94 | 171–2569 | 0 |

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

| Layout parameter | Bytes |
|---|---:|
| **header-size** | 4 |

```cpp
struct Misc03FileHeader {
    uint32_t blockCount; // +0x00: number of blocks and size-table entries
};
```

The fixed header is followed by `blockCount` little-endian `uint32_t` block sizes. The first block starts at file offset `4 + 4 * blockCount`; each block occupies the number of bytes stored in its size-table entry, and the block sizes cover the rest of the file exactly. In all four files every block size is a multiple of four.

Each block is variable length. Let `E` be `eventCount` and `D` be `referenceCount`; offsets below are relative to the block start.

| Offset | Type | Field | Meaning |
|---|---|---|---|
| `0` | `uint32_t` | `actorReference` | Actor reference passed to `0x100AF270` to resolve an event value and entity index. |
| `4` | `uint32_t` | `eventCount` | Number of entries in both event arrays. |
| `8` | `uint16_t[E]` | `eventOffsets` | Byte offsets into this block's bytecode, one per event. |
| `8 + 2*E` | `uint16_t[E]` | `eventIds` | Event IDs paired by index with `eventOffsets`. |
| `8 + 4*E` | `uint16_t` | `referenceCount` | Number of 32-bit entries in the reference table; the high 16 bits of the 32-bit word are not read. |
| `10 + 4*E` | `uint16_t` | `skippedWordAfterReferenceCount` | A word the block reader steps over. It is 0 in every block of every file. |
| `12 + 4*E` | `uint32_t[D]` | `referenceValues` | Values addressed by script operands whose index has bit 15 set. |
| `12 + 4*E + 4*D` | `uint32_t` | `bytecodeSize` | Stored byte count of the bytecode; the reader skips this word. |
| `16 + 4*E + 4*D` | `uint8_t[bytecodeSize]` | `bytecode` | Event instructions for this block. |
| from `16 + 4*E + 4*D + bytecodeSize` | `uint8_t[...]` | `blockTail` | Remaining bytes through the declared block size. |

## Fields

### `blockCount`

Number of blocks in the file. In the generated census it is `3` in all 4 files. `0x100AEF90` loads it as a signed 32-bit value, stops the block walk when it is zero or negative, and uses it to compute the first block address: the size table begins at file offset 4 and the first block begins at file offset `4 + 4 * blockCount`.

### `blockSizes`

`blockCount` little-endian 32-bit byte sizes starting at file offset 4. In every file of this page the three entries are `2976`, `384` and `236`; the same three values occur in all four files. `0x100AEF90` reads the entry for each block, shifts it right by two, and adds the result to its running block offset, so the declared size also gives the byte distance to the next block.

### `actorReference`

32-bit word at block offset 0. In the twelve blocks of these four files four blocks hold `0x7FFFFFF0`, which `0x100AF270` handles with the local-player cases that call `0x100FC750` and `0x100FC520`: it returns the player data word and the player entity index. The other eight blocks hold `0x013F10B0`, `0x013F10B3`, `0x013F2099`, `0x013F209D`, `0x013F30B1`, `0x013F30B5`, `0x013F70AE` and `0x013F70B1`; these take the default case of `0x100AF270`, which returns the value unchanged as the event value and its low ten bits as the entity index. `0x100AEF90` passes each block's word to `0x100AF270` and keeps both results while walking the blocks.

### `eventCount`

32-bit count at block offset 4. Across all twelve blocks of these four files it is `3` in eight blocks and `8` in four blocks. `0x100BD220` reads the full 32-bit value as the loop bound over the event IDs table, and `0x100BD290` reads its low 16 bits to locate both event arrays, the reference count, the reference table and the bytecode.

### `eventOffsets`

`eventCount` little-endian 16-bit byte offsets from the start of `bytecode`, starting at block offset 8. In all four files the three blocks have the same three offset tables: `[0, 1, 380]` in the first block, `[0, 1, 48, 50, 118, 164, 232, 286]` in the second block, and `[0, 1, 86]` in the third block. `0x100BD290` stores a pointer to this array. `0x100BCEC0` reads the first entry to begin the initial script and, after matching an event ID, reads the entry at that ID's index to choose the event's starting offset.

### `eventIds`

`eventCount` little-endian 16-bit event tags, starting at block offset `8 + 2 * eventCount`. In all four files the first block holds `0xFFFF`, `0x0132`, `0x0133`; the second holds `0xFFFF`, `0x012C`, `0x012D`, `0x012E`, `0x012F`, `0x0131`, `0x2710`, `0x2711`; and the third holds `0xFFFF`, `0x0384`, `0x0385`. `0x100BD220`, `0x100BD290` and `0x100BCEC0` scan these tags for the current event ID (held at `dword_1048988C`) or the fallback tag `0xFFFE`; `0x100BD290` stops at the first index whose tag equals the current ID, and otherwise looks for `0xFFFE`.

### `referenceCount`

16-bit count at block offset `8 + 4 * eventCount`. In each file the first block has count `94`, the second has `6` and the third has `9`. `0x100BD290` reads it as an unsigned 16-bit value, stores it in the event object, and uses it to compute the end of the reference table and the position of the word before `bytecode`. The same function skips the two bytes immediately after this count without reading them, which is why the next field begins at offset `10 + 4 * eventCount`.

### `skippedWordAfterReferenceCount`

16-bit word at block offset `10 + 4 * eventCount`. It is `0` in all twelve blocks of these four files. `0x100BD290` never loads it: it reads `referenceCount` as a 16-bit value and then adds 4 to the pointer, stepping over this word to reach `referenceValues`. The data alone does not show whether the original declaration was a 32-bit count or a 16-bit count followed by an unused word.

### `referenceValues`

`referenceCount` little-endian 32-bit words starting at block offset `12 + 4 * eventCount`. In all four files the three tables are identical: the first block's 94 words begin `0, 1, 2` up to `0x17`, the second block's 6 words are `0xC8`, `0`, `0x3C`, `0x78`, `1`, `0x5A`, and the third block's 9 words are `0x40000000`, `0x1C07`, `1`, `0`, `5`, `0x1C08`, `0x1C0A`, `3`, `0x1C0B`. `0x100BD290` stores a pointer to this table. `0x100AF5B0` reads one entry at `(operand & 0x7FFF)` when the high bit of a script variable operand is set, returning the table word as the variable value.

### `bytecodeSize`

32-bit word at block offset `12 + 4 * eventCount + 4 * referenceCount`. It is `2569` in the first block of each file, `312` in the second and `171` in the third. `0x100BD290` does not load this value: it computes the address just past the reference table, adds 4, and stores the result as the bytecode pointer. The listed readers never read the word itself. The block's declared size in the size table, not this value, determines where the next block begins.

### `bytecode`

Event instruction bytes starting at block offset `16 + 4 * eventCount + 4 * referenceCount` and running for `bytecodeSize` bytes. In all four files the three blocks have byte counts `2569`, `312` and `171`, and their bytecode bytes are identical across the four files. `0x100BD290` stores the bytecode pointer in the event object. `0x100BC370` dispatches instructions from it; `0x100AF5B0` reads script operands through `0x100AFB80` and uses bit 15 of an operand to select `referenceValues`, as described above.

### `blockTail`

Bytes after the bytecode through the end of the declared block. In these four files the first block has 3 tail bytes `0xFF 0xFF 0xFF` (bytecode size 2569 in a block of 2976 bytes), the second block has no tail bytes (bytecode size 312 in 384 bytes), and the third block has 1 tail byte `0xFF` (bytecode size 171 in 236 bytes). `0x100AEF90` advances to the next block by the size-table entry, so it steps over these bytes without reading them.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`4` of `4` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc03FileHeader` | once at file offset 0 | 4 | 4 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `blockCount` | `uint32_t` | +0x00 | constant | `3` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `blockCount` | `Misc03FileHeader` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x1008EEB0`, `0x100AEB30`, `0x100AEC70`, `0x100AEDF0`, `0x100AEF90`, `0x100AF270`, `0x100AF5B0`, `0x100BC370`, `0x100BCEC0`, `0x100BD220`, `0x100BD290`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the file as little-endian data. Load the four-byte `blockCount`, check that the `blockCount` sizes fit after it, and start the first block after the size table. Treat the size in the table as both the block's byte length and the advance to the next block; use a file cursor that moves by that declared size, not by the parsed field positions. Within each block, read `actorReference` and `eventCount`, then `eventCount` 16-bit offsets and the same number of 16-bit event IDs. Read `referenceCount` as a 16-bit value, skip the next 16 bits, read `referenceCount` 32-bit reference values, skip the 32-bit `bytecodeSize` word, and take `bytecodeSize` bytes as the bytecode. Reject a file if the size table, an array, or a bytecode span crosses the file or block.

This C# program walks the blocks of the real file `ROM/281/76.DAT`:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static ushort U16(byte[] data, int at) => BinaryPrimitives.ReadUInt16LittleEndian(data.AsSpan(at, 2));
static uint U32(byte[] data, int at) => BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(at, 4));

static void ReadMisc03(string path)
{
    byte[] data = File.ReadAllBytes(path);
    if (data.Length < 4) throw new InvalidDataException("short file header");
    int blockCount = checked((int)U32(data, 0));
    int tableEnd = checked(4 + 4 * blockCount);
    if (tableEnd > data.Length) throw new InvalidDataException("short block-size table");

    int blockStart = tableEnd;
    for (int i = 0; i < blockCount; ++i)
    {
        int blockSize = checked((int)U32(data, 4 + 4 * i));
        if (blockSize < 8 || blockSize > data.Length - blockStart)
            throw new InvalidDataException("invalid block size");
        var block = data.AsMemory(blockStart, blockSize).Span;
        uint actorReference = U32(data, blockStart);
        int eventCount = checked((int)U32(data, blockStart + 4));
        int offsetsAt = checked(8);
        int idsAt = checked(8 + 2 * eventCount);
        int referenceCountAt = checked(8 + 4 * eventCount);
        if (referenceCountAt + 4 > blockSize) throw new InvalidDataException("short event arrays");

        var eventOffsets = new ushort[eventCount];
        var eventIds = new ushort[eventCount];
        for (int j = 0; j < eventCount; ++j)
        {
            eventOffsets[j] = U16(data, blockStart + offsetsAt + 2 * j);
            eventIds[j] = U16(data, blockStart + idsAt + 2 * j);
        }

        int referenceCount = U16(data, blockStart + referenceCountAt);
        int referencesAt = checked(referenceCountAt + 4);
        int bytecodeSizeAt = checked(referencesAt + 4 * referenceCount);
        int bytecodeAt = checked(bytecodeSizeAt + 4);
        if (bytecodeAt > blockSize) throw new InvalidDataException("short reference table");
        int bytecodeSize = checked((int)U32(data, blockStart + bytecodeSizeAt));
        if (bytecodeSize > blockSize - bytecodeAt) throw new InvalidDataException("short bytecode");

        blockStart = checked(blockStart + blockSize);
    }

    if (blockStart != data.Length) throw new InvalidDataException("trailing file bytes");
}

ReadMisc03("ROM/281/76.DAT");
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100AEDF0`
- `0x100AEC70`
- `0x100AEB30`
- `0x100AEF90`
- `0x100AF270`
- `0x100BD220`
- `0x1008EEB0`
- `0x100BD290`
- `0x100BCEC0`
- `0x100BC370`
- `0x100AF5B0`
<!-- xidats:generated:end readers -->

The event-file loader selects these files by event file number: `0x100AEC70` adds 65611 to a event file number of 2000 or more and queues the read, and `0x100AEB30` polls `0x100AED50` for the loaded data before calling `0x100AEF90`.

- `0x100AEC70` computes the event file ID for a event file number, stores the event file and read state, and requests the read from the DAT manager.
- `0x100AEB30` waits for the event data and event message files to finish loading, then runs `0x100AEF90` and `0x100BCEC0` to begin the event.
- `0x100AEF90` walks the block directory, resolves each block's `actorReference` through `0x100AF270`, and starts matching blocks.
- `0x100AF270` maps an `actorReference` to an event value and an entity index, either through the local-player/party cases or by returning the value with its low ten bits as the index.
- `0x100BD220` scans a block's `eventIds` for the current event ID or the `0xFFFE` fallback tag.
- `0x100BD290` stores the block's event arrays, reference table and bytecode pointer in the event object.
- `0x1008EEB0` allocates an event object for a matching block and passes the block data to `0x100BD290`.
- `0x100BCEC0` initialises the event VM from the selected event ID and `eventOffsets` entry.
- `0x100BC370` dispatches the bytecode instructions.
- `0x100AF5B0` reads script operands and, for high-bit-set operands, reads a `referenceValues` word.
- `0x100AEDF0` resets the event state and calls `0x100AEC70` to queue the event-file read for the zone.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67620 | `ROM/281/76.DAT` | 3612 | unknown |
| 67621 | `ROM/281/77.DAT` | 3612 | unknown |
| 67622 | `ROM/281/78.DAT` | 3612 | unknown |
| 67626 | `ROM/288/37.DAT` | 3612 | unknown |
<!-- xidats:generated:end files -->
