# `Misc_4F`

The generated tables below preserve the previous catalogue and census. The authored observations were checked against the December 11, 2026 data snapshot; reachability and reader tables have not been regenerated.

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `8` files, ids `31728..31735` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 8 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

These eight files are avatar trigger-track files that share the ASCII signature `OC:01.00`. Each file belongs to one avatar race: the avatar loader at `0x1024E910` reaches `0x1024EBA0`, which calls the trigger-item loader at `0x10254630` with trigger-track file id `31728 + raceIndex` and resource-record file id `31736 + raceIndex`. The trigger-item loader queues a DAT read for the trigger-track id; its completion callback at `0x102547F0` passes the received buffer to `0x1028B050`, which builds the in-memory opcode system. On success the callback frees the buffer, sets item flag bit `0x8`, and calls `0x102548E0` to restart the tracks. The same file format has a stream reader at `0x1028AF60`.

Each file holds a fixed 24-byte header followed by six tracks: one counted sequence of 12-byte opcodes per track. During avatar updates, `0x102543F0` walks the selected track's opcodes by frame: an opcode with id 0 looks up and plays a sound, id 1 adds its payload to the left vibration value, and id 2 adds its payload to the right vibration value. The eight files were not observed loaded in the recorded client runs; the fixed file-id derivation at `0x1024EBA0` is the December route that selects them.

## Layout

| Layout parameter | Value |
|---|---|
| **header-size** | `24` |

```cpp
#pragma pack(push, 1)
struct OpcodeSystemHeader {
    char magic[8];          // +0x00: ASCII "OC:01.00"
    uint32_t flags;         // +0x08
    int32_t trackIndex;     // +0x0C: selected track, -1 when none
    int32_t trackCount;     // +0x10: number of tracks that follow
    int32_t trackCapacity;  // +0x14: allocated track slots; tracks are read only when positive
};
#pragma pack(pop)
```

After the 24-byte header, the variable tail is `trackCount` tracks in order. Each track is a 12-byte header followed by its opcodes:

```c
struct OpcodeTrackRecord {
    int32_t opcodeIndex;     // +0x00: selected opcode, -1 when none
    int32_t opcodeCount;     // +0x04: number of opcode records that follow
    int32_t opcodeCapacity;  // +0x08: allocated opcode slots; opcodes are read only when positive
    // Followed by opcodeCount OpcodeRecord entries (only when opcodeCapacity > 0).
};

struct OpcodeRecord {
    int32_t id;            // +0x00: action selector
    int32_t triggerFrame;  // +0x04: signed frame threshold
    int32_t payload;       // +0x08: argument for the selected action
};
```

Only the fixed header is declared in the `cpp` block, so the generated census reads the header once at offset `0` of every file. The track and opcode records are variable-length and are described in the field sections and under Reading / Unpacking.

## Fields

### `magic`

The eight bytes at offsets `0` through `7` are ASCII `OC:01.00` in all eight files. `0x1028AF60` reads eight bytes, zero-terminates the copy, and compares it with `OC:01.00`; `0x1028B050` copies eight bytes and compares them the same way. A mismatch prints a diagnostic and returns `-1` without parsing the rest. All eight catalogued files match.

### `flags`

A 32-bit value at offset `8`; the census reports it as constant `1` in all eight files. `0x1028AF60` and `0x1028B050` read it into the in-memory system's flags word, and `0x1028AD50` initializes that word to `1`. `0x1028AE30` prints it and `0x1028B140` writes it back. No listed reader tests the value or branches on it.

### `trackIndex`

A signed 32-bit value at offset `12`, holding the currently selected track index; `-1` means no track is selected. `0x1028AD50` initializes it to `-1`, and `0x1028AE30` prints it. `0x102543F0` compares the requested track index with this value and stores the new index when they differ; `0x1028B230` stores a requested index, or `trackCount - 1` when the request is `-1`, and returns it. In all eight files the stored value is `-1`. The generated reader table also matches a `+0xC` read in `0x1028B420` and `0x1028B550`; those routines are reading a track's `opcodeArray` pointer at track offset `+0x0C` in memory, not this header field.

### `trackCount`

A signed 32-bit value at offset `16`; the census reports it as constant `6` in all eight files. `0x1028AF60` reads it into a local and, when `trackCapacity` is positive, stores it as the system's track count; `0x1028B050` does the same. `0x1028AEF0` resets the count to `0` when it reserves tracks. The count bounds the per-track loops in `0x1028AF60`, `0x1028B050`, `0x1028ADD0`, `0x102543F0`, `0x102545D0`, and `0x102548E0`; `0x1028B230` uses it to compute the last track for a `-1` request, and `0x1028AE30` prints it.

### `trackCapacity`

A signed 32-bit value at offset `20`; the census reports it as constant `6` in all eight files. `0x1028AF60` and `0x1028B050` read it from the file and read tracks only when it is greater than `0`: a positive value makes them call `0x1028AEF0`, which allocates that many 16-byte track slots, records the capacity, and clears the count; a value of zero or less skips the track loop entirely. `0x1028B1E0` refuses to append a track when the count has reached this capacity, and `0x1028AE30` prints it. In every catalogued file the capacity equals the track count, `6`.

### `opcodeIndex`

The first int32 of each track, at track offset `+0x00`. `0x1028B270` initializes it to `-1`, and `0x1028B420` reads it from the file. `0x1028B5D0` treats a negative value as no current opcode and otherwise copies the selected opcode; `0x1028B620` stores an index in `[0, opcodeCount)` or stores `-1` for any other value; `0x1028B640` advances the index with 32-bit wrap through `0x1028B620`. `0x102545D0` stores a found position and `0x102548E0` calls `0x1028B620` with `0` for each track. In all tracks of all eight files the stored value is `-1`.

### `opcodeCount`

The second int32 of each track, at track offset `+0x04`. `0x1028B420` reads it into a local and installs it as the track's opcode count only when `opcodeCapacity` is positive; `0x1028B3B0` clears the count when it reserves opcode storage. The count is the loop bound for reading opcodes in `0x1028B420` and `0x1028B550`, the bound checked by `0x1028B620`, the zero test in `0x102545D0`, and the loop bound in `0x102543F0` through `0x1028B5D0` and `0x1028B640`. Across all eight files, track 0 holds `122`, `103`, `34`, `67`, `116`, `258`, `97`, and `44` opcodes in files `31728` through `31735`; tracks 1 and 4 hold `0`, and tracks 2, 3, and 5 hold `2` each.

### `opcodeCapacity`

The third int32 of each track, at track offset `+0x08`. `0x1028B420` reads it from the file. When it is positive, the reader calls `0x1028B3B0` to allocate that many 12-byte opcode records, stores the capacity, and reads `opcodeCount` records; when it is zero or less, no opcode records are read and the track keeps the zero count set by `0x1028B270`. `0x1028B4F0` refuses to append an opcode when the count has reached this capacity. In all 48 tracks of the eight files the capacity equals the opcode count.

### `id`

The first int32 of each 12-byte opcode, at `+0x00`. `0x1029CC20` reads it from the stream and `0x1029CCA0` copies it from the memory cursor. `0x102543F0` branches on it: id `0` performs the sound path, id `1` stores the payload in the left vibration value, id `2` stores the payload in the right vibration value, and any other id has no effect. In all `889` opcode records of the eight files the value is `0`. Per-file totals, in file id order, are `128`, `109`, `40`, `73`, `122`, `264`, `103`, and `50`.

### `triggerFrame`

The second int32 of each opcode, at `+0x04`, a signed frame number. `0x102543F0` compares a running frame index with this value (`frameIndex >= triggerFrame`) and advances through records while the condition holds; `0x102545D0` scans a track for the first record whose `triggerFrame` is not less than the requested frame. `0x1029CC20` and `0x1029CCA0` read it, and `0x1029CBC0` prints it. Across the `889` opcode records of all eight files it ranges from `1` through `2944`; the records of track 0 are in non-decreasing frame order within every file.

### `payload`

The third int32 of each opcode, at `+0x08`. `0x1029CC20` and `0x1029CCA0` read it, and `0x1029CBC0` prints it. `0x102543F0` consumes it according to the opcode id: for id `0` it formats the value as four decimal digits with `%04d`, uses those four characters as an integer tag to find a type-61 resource in the trigger item's resource tree, and either starts direct playback when the text is `4056` or spawns a sound element; for id `1` and id `2` it stores the value in the left and right vibration values. Across the `889` opcode records of all eight files it ranges from `1` through `9092`; every record has id `0`, so every stored payload is used as the sound tag.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`8` of `8` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `OpcodeSystemHeader` | once at file offset 0 | 8 | 8 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `magic` | `char[8]` | +0x00 | constant | `"OC:01.00"` |
| `flags` | `uint32_t` | +0x08 | constant | `1` |
| `trackIndex` | `int32_t` | +0x0C | constant | `-1` |
| `trackCount` | `int32_t` | +0x10 | constant | `6` |
| `trackCapacity` | `int32_t` | +0x14 | constant | `6` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `magic` | `OpcodeSystemHeader` | offset 0: not matched (every plain register read would match) |
| `flags` | `OpcodeSystemHeader` | none |
| `trackIndex` | `OpcodeSystemHeader` | `0x1028B420` (+0xC at 0x1028B45C); `0x1028B550` (+0xC at 0x1028B5A0) |
| `trackCount` | `OpcodeSystemHeader` | none |
| `trackCapacity` | `OpcodeSystemHeader` | none |

Readers decoded: `0x1028AF60`, `0x1028B050`, `0x1028B420`, `0x1028B550`, `0x1029CC20`, `0x1029CCA0`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All fixed-width numbers are signed or unsigned 32-bit little-endian values; no compression, encryption, or additional packing is applied. Read and check the eight bytes at offset `0` against `OC:01.00`. Then read `flags` (uint32), `trackIndex` (int32), `trackCount` (int32), and `trackCapacity` (int32) from offsets `8`, `12`, `16`, and `20`.

If `trackCapacity > 0`, exactly `trackCount` tracks follow the header. For each track read `opcodeIndex` (int32), `opcodeCount` (int32), and `opcodeCapacity` (int32). If that track's `opcodeCapacity > 0`, read `opcodeCount` opcode records immediately after the three track words; each record is `id` (int32), `triggerFrame` (int32), and `payload` (int32). If a track's `opcodeCapacity <= 0`, do not read any opcode records for it; its three words are still present. If the header's `trackCapacity <= 0`, no tracks follow at all. In every one of these eight files the header has `trackCapacity = trackCount = 6`, every track has `opcodeCapacity = opcodeCount`, and the file ends exactly after the last opcode record.

This C# sample reads `ROM/67/108.DAT` from the game data directory and prints the parsed header, track sizes, and first opcode:

```csharp
using System.Buffers.Binary;
using System.IO;
using System.Text;

static int ReadI32(byte[] data, ref int at)
{
    if (at + 4 > data.Length)
        throw new InvalidDataException("truncated int32");
    int value = BinaryPrimitives.ReadInt32LittleEndian(data.AsSpan(at, 4));
    at += 4;
    return value;
}

static (uint Flags, int TrackIndex, int TrackCount, int TrackCapacity) ReadHeader(byte[] data)
{
    if (data.Length < 24 || Encoding.ASCII.GetString(data, 0, 8) != "OC:01.00")
        throw new InvalidDataException("not an OC:01.00 trigger-track file");
    int at = 8;
    uint flags = BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(at, 4)); at += 4;
    int trackIndex = ReadI32(data, ref at);
    int trackCount = ReadI32(data, ref at);
    int trackCapacity = ReadI32(data, ref at);
    return (flags, trackIndex, trackCount, trackCapacity);
}

static void Parse(string path)
{
    byte[] data = File.ReadAllBytes(path);
    var header = ReadHeader(data);
    Console.WriteLine($"flags=0x{header.Flags:X} trackIndex={header.TrackIndex} tracks={header.TrackCount}/{header.TrackCapacity}");
    int at = 24;
    for (int track = 0; track < header.TrackCount && header.TrackCapacity > 0; track++)
    {
        int opcodeIndex = ReadI32(data, ref at);
        int opcodeCount = ReadI32(data, ref at);
        int opcodeCapacity = ReadI32(data, ref at);
        Console.WriteLine($"track {track}: index={opcodeIndex} opcodes={opcodeCount}/{opcodeCapacity}");
        if (opcodeCapacity > 0)
        {
            for (int i = 0; i < opcodeCount; i++)
            {
                int id = ReadI32(data, ref at);
                int triggerFrame = ReadI32(data, ref at);
                int payload = ReadI32(data, ref at);
                if (track == 0 && i == 0)
                    Console.WriteLine($"first opcode: id={id} frame={triggerFrame} payload={payload}");
            }
        }
    }
    if (at != data.Length)
        throw new InvalidDataException($"parsed {at} of {data.Length} bytes");
}
```

For `ROM/67/108.DAT`, the header is `flags = 1`, `trackIndex = -1`, `trackCount = 6`, `trackCapacity = 6`; track 0 has `122` opcodes, track 1 has `0`, tracks 2 and 3 have `2` each, track 4 has `0`, and track 5 has `2`. The first track-0 opcode is `id = 0`, `triggerFrame = 345`, `payload = 4017`.

## Readers

<!-- xidats:generated:begin readers -->
- `0x1028AF60`
- `0x1028B420`
- `0x1029CC20`
- `0x1028B050`
- `0x1028B550`
- `0x1029CCA0`
<!-- xidats:generated:end readers -->

- `0x1028AF60` opens the named file, reads the eight-byte signature, then `flags`, `trackIndex`, `trackCount`, and `trackCapacity`; when `trackCapacity` is positive it reserves the track array and reads each counted track through `0x1028B420`; it returns `0` on success and `-1` on open failure or bad signature.
- `0x1028B420` reads one track's `opcodeIndex`, `opcodeCount`, and `opcodeCapacity`; when `opcodeCapacity` is positive it reserves the opcode array and reads `opcodeCount` opcodes through `0x1029CC20`; it returns `0`.
- `0x1029CC20` reads one opcode's `id`, `triggerFrame`, and `payload` as three 32-bit values; it returns `0`.
- `0x1028B050` checks the eight-byte signature in a memory buffer and parses the header; when `trackCapacity` is positive it reserves the track array and builds each counted track through `0x1028B550`; it returns `0` on success and `-1` on bad signature.
- `0x1028B550` reads one track's `opcodeIndex`, `opcodeCount`, and `opcodeCapacity` from the cursor; when `opcodeCapacity` is positive it reserves the opcode array and builds `opcodeCount` opcodes through `0x1029CCA0`; it returns the next unread cursor.
- `0x1029CCA0` copies one opcode's `id`, `triggerFrame`, and `payload` from the cursor and returns the next unread cursor.
- `0x1024EBA0` derives the two file ids `31728 + raceIndex` and `31736 + raceIndex` and passes them to `0x10254630`.
- `0x10254630` stores the two ids and queues their DAT reads; the trigger-track read is completed by `0x102547F0`.
- `0x102547F0` builds the opcode system from the received buffer with `0x1028B050`; on success it sets item flag bit `0x8` and calls `0x102548E0`, and on build failure it reports the error and frees the buffer.
- `0x102543F0` selects the requested track, walks its opcodes while `frameIndex >= triggerFrame`, acts on `id` and `payload`, and advances the cursor through `0x1028B5D0` and `0x1028B640`.
- `0x102545D0` scans a track for the first opcode whose `triggerFrame` is at least the requested frame and stores that position.
- `0x102548E0` resets every track cursor to `0` through `0x1028B620`.
- `0x102549A0` forwards a track selection request to `0x1028B230`.
- `0x1028B230` stores the requested track index, or `trackCount - 1` when the request is `-1`, and returns it.
- `0x1028B5D0` copies the current opcode when `opcodeIndex` is non-negative and returns that index, or `-1` when it is negative.
- `0x1028B620` stores an opcode index in `[0, opcodeCount)` and returns it, or stores `-1` and returns `-1` for any out-of-range index.
- `0x1028B640` advances `opcodeIndex` by one with 32-bit wrap and validates it through `0x1028B620`.
- `0x1028AE30`, `0x1028B300`, and `0x1029CBC0` print the system, track, and opcode fields for diagnostics.
- `0x1028AD50` initializes the in-memory system, `0x1028ADD0` frees its tracks and resets it, `0x1028AEF0` reserves its track storage, `0x1028B270` initializes a track, `0x1028B3B0` reserves a track's opcode storage, and `0x10254940` tears down a trigger item and its opcode system.
- `0x1028B140` saves the system, `0x1028B490` saves a track, and `0x1029CC60` saves an opcode in the same layout.

The file and memory readers establish the layout; the listed functions cover the file reader, the memory builder, the avatar load path, the per-frame consumer, and the track/opcode accessors.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 31728 | `ROM/67/108.DAT` | 1632 | unknown |
| 31729 | `ROM/67/109.DAT` | 1404 | unknown |
| 31730 | `ROM/67/110.DAT` | 576 | unknown |
| 31731 | `ROM/67/111.DAT` | 972 | unknown |
| 31732 | `ROM/67/112.DAT` | 1560 | unknown |
| 31733 | `ROM/67/113.DAT` | 3264 | unknown |
| 31734 | `ROM/67/114.DAT` | 1332 | unknown |
| 31735 | `ROM/67/115.DAT` | 696 | unknown |
<!-- xidats:generated:end files -->

---

_Data observations rechecked against the December 11, 2026 snapshot. Client instruction evidence, where identified, uses the December 2026 image (34A63990)._
