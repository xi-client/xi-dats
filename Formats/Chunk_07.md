# `Chunk_07`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `36428` files, ids `0..109443` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 36428 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x100569D0`<br>`0x10056A50`<br>`0x10056AE0`<br>`0x10056D90`<br>`0x10056DD0`<br>`0x10056E10`<br>`0x10056E50`<br>`0x10056E80`<br>`0x10056B80`<br>`0x10056CE0` |
<!-- xidats:generated:end info -->

## Description

`Chunk_07` is a type-`0x07` chunk in the shared Resource container. It holds a four-byte tag, a packed type/length word, copied header bytes, and three offsets to variable-length record lists. The census reads all 36,428 files of this page and 339,116 type-`0x07` chunks; the most common tags are `skaz`, `ef h` and `se h`, and the two copied header runs are always zero. The inspected readers copy the tag; its gameplay meaning is unverified.

When a resource ID is loaded, `0x100731B0` reads or reuses its DAT data, and `0x10073430` walks its chunk chain. `0x10071270` dispatches type `0x07` to this resource handler. `0x100569D0` copies the chunk. If the unsigned first offset is below `0x10000`, `0x10056A50` rebases all three offsets, measures the primary list, and tests markers in the primary and secondary lists. It starts a follow-up task when the secondary list contains marker `1` or the primary list contains marker `0x52`, provided the primary list does not contain marker `0xA2`. An offset at or above the threshold skips all these steps.

The generated census below classifies every field over every type-`0x07` chunk in those files. The catalogue reports zero files of this type as seen-loaded, so gameplay loading time is unverified.

## Layout

All integers are little-endian. The common header is 16 bytes; the following fixed payload prefix is 28 bytes, making 44 bytes before any variable data. List offsets are measured from the chunk start, not the payload start. Lists end independently at a control word with a zero low byte; do not infer their lengths by subtracting their offsets.

| Property | Bytes |
|---|---|
| chunk-header-size | 16 |
| header-size | 28 |

```cpp
#pragma pack(push, 1)
struct Chunk07CommonHeader {
  char tag[4];                       // chunk +0
  uint32_t type_and_length;           // chunk +4
  uint8_t copied_common_header[8];    // chunk +8
};

struct Chunk07PayloadPrefix {
  uint8_t copied_type_header[16];     // chunk +16
  uint32_t auxiliary_table_offset;    // chunk +32
  uint32_t record_table_offset;       // chunk +36: primary list
  uint32_t secondary_table_offset;    // chunk +40
};

struct Chunk07RecordPrefix {
  uint32_t record_control;            // primary record +0
  int16_t cursor_delta;               // primary record +4
  int16_t extent_delta;               // primary record +6
};

struct Chunk07ListRecordPrefix {
  uint32_t list_control;              // auxiliary/secondary record +0
};
#pragma pack(pop)
```

The record structs describe prefixes at the selected offsets, not arrays immediately following the fixed header. A nonterminal primary record advances by its encoded stride, which can exceed eight bytes; auxiliary and secondary searches need only the four-byte control prefix. Retain any remaining record bytes. Their per-marker payload meanings are unverified here.

## Fields

The generated census reads every record of each struct the Layout declares across all 36,428 files of this page. The field descriptions pair those measured values with what the September readers do with each field. The census places the repeated record structs at fixed spacing from chunk offset 44 to the encoded chunk end; that spacing is the census's mechanical placement, not the linked-list walk the client performs at the stored offsets. The ranges it reports are observations of the shipped files, not format limits.

### tag
Four bytes copied verbatim with the common header by `0x100569D0`; no listed reader dispatches on them. The census reads 25,046 distinct four-byte values; the most common are `skaz` (8,353 records), `ef h` (8,352) and `se h` (8,352). Element byte values range from 32 (0x20) to 122 (0x7A). The gameplay meaning of the tag is unverified.

### type_and_length
A 32-bit little-endian word. Bits 0-6 hold the chunk type (`7`), and bits 7-25 hold the total chunk length in 16-byte units, including the common header. `0x100569D0` uses the word to size the final copy: it takes the length unit count, subtracts two 16-byte units for the first 32 bytes, and copies the rest starting at chunk offset `+32`. `0x10071270` uses bits 0-6 to select the type-`0x07` handler, and `0x10073430` uses the length to reach the next chunk in the chain. The inspected readers mask the remaining bits and never test them. The census reads 120 distinct stored words between 903 (0x387) and 2,147,485,831 (0x80000887); the most common are 1,159 (0x487) with 143,852 records, 1,671 (0x687) with 30,585, 1,415 (0x587) with 28,944, 1,287 (0x507) with 27,194 and 1,031 (0x407) with 24,773. The smallest word encodes 7 units (112 bytes); the largest sets bit 31, which the readers ignore, and carries 17 units (272 bytes).

### copied_common_header
The eight bytes at chunk offsets `+8..+15`, copied with the common header into the resource object by `0x100569D0`. The census class is always zero: all eight bytes are 0 in every record. These readers do not interpret them; their purpose is unverified.

### copied_type_header
The 16 bytes at chunk offsets `+16..+31`, copied into the resource object by `0x100569D0`. The census class is always zero: all 16 bytes are 0 in every record. These readers do not interpret them; their purpose is unverified.

### auxiliary_table_offset
A 32-bit byte offset from the chunk start. Its unsigned on-disk value also gates initial processing: values below `0x10000` (65,536) permit rebasing of all three offsets, primary extent measurement, marker queries and conditional task creation. `0x10056A50` performs the unsigned comparison and returns before those steps when the value is at or above the threshold. This is not a limit on chunk length. The census reports two values: 48 (0x30) with 2,996 records and 64 (0x40) with 336,120, and every value is a multiple of 16.

On the permitted path the offset identifies an auxiliary control list: `0x10056D90` searches this list by the control low byte and the stride in bits 8-12. The initial processing path does not call this auxiliary search. The list's gameplay purpose and per-marker payloads remain unverified.

### record_table_offset
A 32-bit byte offset to the primary record list, measured from the chunk start. It is rebased and used only on the permitted path above. `0x10056AE0` measures this list's signed cursor/extent values. `0x10056DD0` searches its control low bytes, including queries for `0x52` and `0xA2`. The census reports three values: 56 (0x38) once, 60 (0x3C) 2,995 times and 80 (0x50) 336,120 times; every value is a multiple of 4.

### secondary_table_offset
A 32-bit byte offset to the secondary control list, measured from the chunk start. It is rebased only on the permitted path above. `0x10056E10` searches this list with the same low-byte terminator and stride encoding as the primary list. `0x10056E50` queries marker `1` here before trying primary marker `0x52`. The census reports 99 distinct values from 96 (0x60) to 2,636 (0xA4C), every one a multiple of 4; the most common are 128 (0x80) with 144,217 records, 192 (0xC0) with 30,589, 160 (0xA0) with 28,956, 144 (0x90) with 27,198 and 112 (0x70) with 24,773.

ffximain's effect notes call this the restart list. When a running timeline reaches the end of its primary list, the client checks the restart list: a record with marker `1` there (or the task's own loop flag) makes the timeline start again, and otherwise it ends. Marker `1` therefore means loop.

### record_control
The primary record's first 32 bits. Its low byte is a marker; zero terminates the list. Bits 8-12 encode the stride in 32-bit words: `((record_control >> 8) & 0x1f) * 4` bytes. The readers ignore bits 13-31. `0x10056AE0` reads the control word after processing both signed fields and uses it to decide termination and stride; the marker search `0x10056DD0` reads only the control word and stops before advancing a terminal record.

The census reads 5,799,178 records at fixed 8-byte spacing from chunk offset 44 and finds 28,036 distinct control words between 0 and 3,272,015,872 (0xC3070000); the most common are 0 with 4,097,216 records, 1,065,353,216 (0x3F800000) with 129,526, 512 (0x200) with 70,143, 1 with 69,043 and 1,027 (0x403) with 61,867. Marker `0x52` and marker `0xA2` drive the follow-up decision described in Reading / Unpacking; their broader gameplay meaning is unverified.

ffximain's effect notes describe the type-`0x07` resource as a timeline run by a scheduler task (`CMoSchedularTask`), and the primary-list markers as its commands. For each record the task adds the record's wait (`+4`) to its wait counter, runs the command and moves on by the record's stride, and it reads the next record once the wait has run out. Commands the notes name:

- `0x02` starts an effect generator. Generators keyed `coll`, `sd03` and `sd01` are handled specially, and a generator whose creation kind is `0x47` is activated in place and stepped once instead of being cloned and started (see [Chunk_05](Chunk_05.md#variabletail)).
- `0x03` and `0x73` start a child timeline.
- `0x1E` and `0x2D` stop or retire generators; `0x3F` stops with an end generator.
- `0x52` waits on the game clock. This fits the follow-up decision above, which starts a task when the list contains `0x52`.
- `0x7B` enters a zone, `0x7C` sets the weather and `0x7D` sets the clock.

The command table has entries for markers 2 to 195. The notes also say the client looks up a type-`0x07` resource tagged `proc` once at boot, while it builds its effect services; what it does with it beyond setting one byte is not traced.

### cursor_delta
A signed 16-bit value at primary record offset `+4`. `0x10056AE0` reads it and adds it to the running cursor after comparing the cursor plus the record's extent with the largest extent. The census reads 5,799,178 records at fixed 8-byte spacing from chunk offset 44; values range from -32,768 to 32,640 (0x7F80) over 2,553 distinct values, and the most common are 0 with 2,614,881 records, 256 (0x100) with 676,745, 513 (0x201) with 336,121, 512 (0x200) with 269,011 and 1,026 (0x402) with 152,133. The stored unit's relationship to gameplay time is unverified.

**Open question: what are `+4` and `+6`?** ffximain's effect notes read the primary record differently from this page:

- This page, from the extent measurement in `0x10056AE0`: `+4` is a signed cursor delta and `+6` a signed extent delta, both in the same unverified unit.
- ffximain, from the scheduler task: `+4` is a signed 16-bit wait (the task adds it, times its speed, to its wait counter before running the record) and `+6` an unsigned 16-bit duration.

Both readings treat `+4` as a signed 16-bit time step, so the cursor this page measures is probably the timeline's clock. They differ on `+6`: signed extent here, unsigned duration in ffximain. The census finds negative values at `+6` when it is read as signed, but it reads records at fixed 8-byte spacing rather than along the list, so it does not settle the question. Both readings stand until the records are read along the list.

### extent_delta
A signed 16-bit value at primary record offset `+6`, in the same unverified unit as the cursor. `0x10056AE0` reads it, adds it to the running cursor, and keeps the largest signed result, starting from zero; it does this before it adds that record's `cursor_delta`. Terminal records participate in this calculation too. The census reads 5,799,178 records at fixed 8-byte spacing from chunk offset 44; values range from -32,768 to 32,767 over 2,060 distinct values, and the most common are 0 with 4,816,252 records, 16,256 (0x3F80) with 124,294, 12,336 (0x3030) with 24,811, 12,592 (0x3130) with 21,677 and 12,660 (0x3174) with 16,413.

ffximain reads this field as an unsigned 16-bit duration; see the open question under `cursor_delta`.

### list_control
The four-byte control prefix of an auxiliary or secondary record. Its low byte is the marker, zero ends the list, and bits 8-12 encode a stride in four-byte words. `0x10056D90` searches the auxiliary list, `0x10056E10` the secondary list and `0x10056DD0` the primary list by this word; each returns the first record whose low byte equals the requested marker. These searches read only the control word; they do not read the primary list's two signed fields from auxiliary or secondary lists.

The census reads 11,937,472 records at fixed 4-byte spacing from chunk offset 44 and finds 56,085 distinct control words between 0 and 3,272,015,872 (0xC3070000); the most common are 0 with 6,841,609 records, 256 (0x100) with 672,533, 512 (0x200) with 339,153, 513 (0x201) with 336,166 and 1,065,353,216 (0x3F800000) with 253,810. Other marker meanings and payloads remain unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`36,428` of `36,428` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk07CommonHeader` | once per type-0x07 chunk header | 339,116 | 36,428 |
| `Chunk07PayloadPrefix` | once per type-0x07 chunk payload | 339,116 | 36,428 |
| `Chunk07RecordPrefix` | repeated after the 28-byte payload prefix (as many as fit) | 5,799,178 | 36,428 |
| `Chunk07ListRecordPrefix` | repeated after the 28-byte payload prefix (as many as fit) | 11,937,472 | 36,428 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `tag` | `char[4]` | +0x00 | widely variable | 25,046 distinct; element values 32 (0x20) .. 122 (0x7A); most common `"skaz"` ×8,353, `"ef h"` ×8,352, `"se h"` ×8,352 |
| `type_and_length` | `uint32_t` | +0x04 | widely variable | 903 (0x387) .. 2147485831 (0x80000887), 120 distinct; most common `1159 (0x487)` ×143,852, `1671 (0x687)` ×30,585, `1415 (0x587)` ×28,944, `1287 (0x507)` ×27,194, `1031 (0x407)` ×24,773 |
| `copied_common_header` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `copied_type_header` | `uint8_t[16]` | +0x00 | always zero | all 16 bytes are 0 |
| `auxiliary_table_offset` | `uint32_t` | +0x10 | small set (2 values) | `48 (0x30)` ×2,996, `64 (0x40)` ×336,120; every value a multiple of 16; bits set: 4, 5, 6 |
| `record_table_offset` | `uint32_t` | +0x14 | small set (3 values) | `56 (0x38)` ×1, `60 (0x3C)` ×2,995, `80 (0x50)` ×336,120; every value a multiple of 4; bits set: 2, 3, 4, 5, 6 (always set: 4) |
| `secondary_table_offset` | `uint32_t` | +0x18 | bounded range | 96 (0x60) .. 2636 (0xA4C), 99 distinct; every value a multiple of 4; bits set: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11; most common `128 (0x80)` ×144,217, `192 (0xC0)` ×30,589, `160 (0xA0)` ×28,956, `144 (0x90)` ×27,198, `112 (0x70)` ×24,773 |
| `record_control` | `uint32_t` | +0x00 | widely variable | 0 .. 3272015872 (0xC3070000), 28,036 distinct; most common `0` ×4,097,216, `1065353216 (0x3F800000)` ×129,526, `512 (0x200)` ×70,143, `1` ×69,043, `1027 (0x403)` ×61,867 |
| `cursor_delta` | `int16_t` | +0x04 | widely variable | -32768 .. 32640 (0x7F80), 2,553 distinct; most common `0` ×2,614,881, `256 (0x100)` ×676,745, `513 (0x201)` ×336,121, `512 (0x200)` ×269,011, `1026 (0x402)` ×152,133 |
| `extent_delta` | `int16_t` | +0x06 | widely variable | -32768 .. 32767 (0x7FFF), 2,060 distinct; most common `0` ×4,816,252, `16256 (0x3F80)` ×124,294, `12336 (0x3030)` ×24,811, `12592 (0x3130)` ×21,677, `12660 (0x3174)` ×16,413 |
| `list_control` | `uint32_t` | +0x00 | widely variable | 0 .. 3272015872 (0xC3070000), 56,085 distinct; most common `0` ×6,841,609, `256 (0x100)` ×672,533, `512 (0x200)` ×339,153, `513 (0x201)` ×336,166, `1065353216 (0x3F800000)` ×253,810 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `tag` | `Chunk07CommonHeader` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `Chunk07CommonHeader` | `0x100569D0` (+0x4 at 0x100569E2, 0x100569FE, 0x10056A13); `0x10056AE0` (+0x4 at 0x10056AF9); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `copied_common_header` | `Chunk07CommonHeader` | `0x100569D0` (+0x8 at 0x100569E8, 0x10056A04); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `copied_type_header` | `Chunk07PayloadPrefix` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE) |
| `auxiliary_table_offset` | `Chunk07PayloadPrefix` | `0x100731B0` (+0x10 at 0x100731EE); `0x10073430` (+0x20 from the chunk start at 0x1007358E) |
| `record_table_offset` | `Chunk07PayloadPrefix` | `0x10071270` (+0x14 at 0x1007187A); `0x10071270` (+0x24 from the chunk start at 0x10071319, 0x1007132B, 0x10071361, 0x10071374); `0x100731B0` (+0x14 at 0x100731D1); `0x10073430` (+0x14 at 0x10073508, 0x10073606); `0x10073430` (+0x24 from the chunk start at 0x100734F9, 0x10073573, 0x100735E9) |
| `secondary_table_offset` | `Chunk07PayloadPrefix` | none |
| `record_control` | `Chunk07RecordPrefix` | offset 0: not matched (every plain register read would match) |
| `cursor_delta` | `Chunk07RecordPrefix` | `0x100569D0` (+0x4 at 0x100569E2, 0x100569FE, 0x10056A13); `0x10056AE0` (+0x4 at 0x10056AF9); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `extent_delta` | `Chunk07RecordPrefix` | `0x10056AE0` (+0x6 at 0x10056AED) |
| `list_control` | `Chunk07ListRecordPrefix` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x100569D0`, `0x10056A50`, `0x10056AE0`, `0x10056B80`, `0x10056CE0`, `0x10056D90`, `0x10056DD0`, `0x10056E10`, `0x10056E50`, `0x10056E80`, `0x10071270`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x100569D0` at 0x10056A2D, 0x10056A34.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The Resource walker reads type and length from the word at chunk offset `+4`, then advances by the encoded length. The type-`0x07` handler copies the common header, bytes `+16..+31`, and the remaining bytes beginning at `+32`. It applies no decompression or decryption in this copy/initial-processing path.

Before any offset is converted, the handler compares the unsigned `auxiliary_table_offset` with `0x10000`. At or above that value, it returns without rebasing, measuring or querying lists, or starting a task. Below it, all three offsets are added to the logical chunk base. Zero is an offset to the chunk start, not an absent-list sentinel.

The permitted path proceeds in this order:

1. Measure the primary list. Start `cursor = 0` and `largestExtent = 0`. At each record, evaluate `cursor + extent_delta`, retaining the larger signed value; then add `cursor_delta` to the cursor. Only after both operations, test the control low byte. Zero terminates; otherwise advance by the encoded stride. This includes the terminal record's two signed fields.
2. Search the secondary list for low byte `1`. If absent, search the primary list for low byte `0x52`. Both searches stop at a zero low byte and use the same stride bits; auxiliary and secondary records need no signed-delta fields for these searches.
3. If either marker was found, search the primary list for low byte `0xA2`. Start the follow-up path only if that marker is absent. In Boolean form: `(secondaryHas1 || primaryHas52) && !primaryHasA2`.
4. On that path, `0x10056A50` calls `0x10056B80` with two zero arguments. Through `0x10056CE0`, it constructs a task whose current and initial record pointers both refer to the primary list, then dispatches the task through `0x100748C0`. That runtime execution is separate from unpacking the bytes; per-marker command execution is unverified here.

This C# example parses a real DAT and reports both the extent and the decision to start a task. Pass a DAT path as its optional argument, or run beside `ROM/0/0.DAT`. It retains the original bytes rather than replacing file offsets with process pointers. Its bounds/zero-stride checks reject malformed input. Arithmetic explicitly wraps at 32 bits before signed comparison, matching the measured extent loop.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] dat = File.ReadAllBytes(args.Length == 0 ? "ROM/0/0.DAT" : args[0]);
int position = 0;
while (position < dat.Length)
{
    ReadOnlySpan<byte> rest = dat.AsSpan(position);
    if (rest.Length < 16) throw new InvalidDataException();
    uint word = U32(rest, 4);
    int chunkBytes = checked((int)(((word >> 7) & 0x7ffff) * 16));
    if (chunkBytes < 16 || chunkBytes > rest.Length) throw new InvalidDataException();
    ReadOnlySpan<byte> chunk = rest.Slice(0, chunkBytes);

    if ((word & 0x7f) == 7)
    {
        if (chunk.Length < 44) throw new InvalidDataException();
        uint auxiliaryOffset = U32(chunk, 32);
        if (auxiliaryOffset >= 0x10000u)
        {
            position += chunkBytes;
            continue;
        }
        uint primaryOffset = U32(chunk, 36);
        uint secondaryOffset = U32(chunk, 40);
        int at = checked((int)primaryOffset);
        int cursor = 0, largestExtent = 0;
        while (true)
        {
            if (at < 0 || at > chunk.Length - 8) throw new InvalidDataException();
            uint control = U32(chunk, at);
            short extentDelta = BinaryPrimitives.ReadInt16LittleEndian(chunk.Slice(at + 6, 2));
            largestExtent = Math.Max(largestExtent, unchecked(cursor + extentDelta));
            short cursorDelta = BinaryPrimitives.ReadInt16LittleEndian(chunk.Slice(at + 4, 2));
            cursor = unchecked(cursor + cursorDelta);
            if ((control & 0xff) == 0) break;
            at = Advance(chunk, at, control);
        }
        bool startFollowUpTask =
            (FindRecord(chunk, secondaryOffset, 1) || FindRecord(chunk, primaryOffset, 0x52))
            && !FindRecord(chunk, primaryOffset, 0xA2);
        Console.WriteLine($"chunk at {position}: largest record extent {largestExtent}; " +
                          $"start follow-up task: {startFollowUpTask}");
    }
    position += chunkBytes;
}

static uint U32(ReadOnlySpan<byte> bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.Slice(at, 4));

static int Advance(ReadOnlySpan<byte> chunk, int at, uint control)
{
    int stride = (int)((control >> 8) & 0x1f) * 4;
    if (stride == 0 || stride > chunk.Length - at) throw new InvalidDataException();
    return at + stride;
}

static bool FindRecord(ReadOnlySpan<byte> chunk, uint offset, byte marker)
{
    int at = checked((int)offset);
    while (true)
    {
        if (at < 0 || at > chunk.Length - 4) throw new InvalidDataException();
        uint control = U32(chunk, at);
        byte low = (byte)(control & 0xff);
        if (low == marker) return true;
        if (low == 0) return false;
        at = Advance(chunk, at, control);
    }
}
```

For `ROM/0/0.DAT`, the chunk at byte 332,848 has largest extent 220 and does not select the follow-up task; its terminal record contributes to that maximum. The predicate is Boolean: secondary marker `1` or primary marker `0x52` permits the task, and any primary marker `0xA2` suppresses it. The first-offset gate is separate: 65,535 permits processing; 65,536 skips it even when the primary and secondary lists are in bounds.

## Readers

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x100569D0`
- `0x10056A50`
- `0x10056AE0`
- `0x10056D90`
- `0x10056DD0`
- `0x10056E10`
- `0x10056E50`
- `0x10056E80`
- `0x10056B80`
- `0x10056CE0`
<!-- xidats:generated:end readers -->

The reader chain and related list queries are:

- `0x100731B0` reads or reuses the requested DAT and calls the chunk parser.
- `0x10073430` walks the Resource chunk chain using the encoded length.
- `0x10071270` selects a handler from the chunk type; case `0x07` creates this handler.
- `0x100569D0` copies the type-`0x07` header and variable data into the resource object.
- `0x10056A50` checks the unsigned first-offset gate, rebases the offsets, measures the primary list, and conditionally starts the follow-up task.
- `0x10056AE0` measures primary extents against the old cursor, applies the cursor delta, then tests termination.
- `0x10056D90` searches the auxiliary list for a requested low-byte marker.
- `0x10056DD0` searches the primary list for a requested low-byte marker.
- `0x10056E10` searches the secondary list for a requested low-byte marker.
- `0x10056E50` accepts secondary marker `1`, or otherwise primary marker `0x52`.
- `0x10056E80` additionally requires primary marker `0xA2` to be absent.
- `0x10056B80` constructs the follow-up task and dispatches it when construction returns a task.
- `0x10056CE0` initializes that task with both record pointers referring to the primary list.

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/effects.md` (timeline commands, the restart list, the `proc` resource and the reading of record `+4`/`+6`).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 23 | `ROM/0/23.DAT` | 73872 | unknown |
| 24 | `ROM/0/24.DAT` | 3392 | unknown |
| 25 | `ROM/0/25.DAT` | 3808 | unknown |
| 26 | `ROM/0/26.DAT` | 4448 | unknown |
| 27 | `ROM/0/27.DAT` | 4960 | unknown |
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 388 | `ROM/1/23.DAT` | 1002272 | unknown |
| 389 | `ROM/1/45.DAT` | 696896 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 392 | `ROM9/0/2.DAT` | 2091648 | unknown |
| 616 | `ROM2/15/122.DAT` | 5357184 | unknown |
| 617 | `ROM2/15/123.DAT` | 5832000 | unknown |
| 619 | `ROM2/16/2.DAT` | 7184656 | unknown |
| 640 | `ROM3/0/47.DAT` | 6518448 | unknown |
| 641 | `ROM3/0/48.DAT` | 5991504 | unknown |
| 643 | `ROM3/0/50.DAT` | 5953232 | unknown |
| 644 | `ROM3/0/51.DAT` | 4754352 | unknown |
| 645 | `ROM3/0/52.DAT` | 4614592 | unknown |
| 659 | `ROM4/5/7.DAT` | 5253200 | unknown |
| 674 | `ROM4/4/123.DAT` | 1396832 | unknown |
| 675 | `ROM4/4/124.DAT` | 1397280 | unknown |
| 676 | `ROM4/4/125.DAT` | 1523136 | unknown |
| 678 | `ROM4/4/127.DAT` | 1008960 | unknown |
| 684 | `ROM9/5/48.DAT` | 6255408 | unknown |
| 693 | `ROM9/6/116.DAT` | 1801616 | unknown |
| 1300 | `ROM/3/2.DAT` | 543424 | unknown |
| 1304 | `ROM/3/2.DAT` | 543424 | unknown |
| 1308 | `ROM/97/58.DAT` | 101888 | unknown |
| 1309 | `ROM/97/59.DAT` | 76720 | unknown |
| 1310 | `ROM/97/60.DAT` | 80320 | unknown |
| 1311 | `ROM/97/61.DAT` | 219536 | unknown |
| 1312 | `ROM/97/62.DAT` | 80224 | unknown |
| 1313 | `ROM/97/63.DAT` | 108192 | unknown |
| 1314 | `ROM/97/64.DAT` | 95760 | unknown |
| 1315 | `ROM/97/65.DAT` | 78640 | unknown |
| 1316 | `ROM/97/66.DAT` | 513472 | unknown |
| 1317 | `ROM/97/67.DAT` | 562160 | unknown |
| 1318 | `ROM/97/68.DAT` | 511456 | unknown |
| 1319 | `ROM/97/69.DAT` | 668320 | unknown |
| 1320 | `ROM/97/70.DAT` | 924768 | unknown |
| 1321 | `ROM/97/71.DAT` | 648480 | unknown |
| 1322 | `ROM/97/72.DAT` | 772496 | unknown |
| 1323 | `ROM/97/73.DAT` | 782416 | unknown |
| 1324 | `ROM/97/74.DAT` | 609168 | unknown |
| 1325 | `ROM/159/51.DAT` | 1294336 | unknown |
| 1326 | `ROM/238/46.DAT` | 1494672 | unknown |

36378 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
