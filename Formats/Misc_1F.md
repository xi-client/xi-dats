# `Misc_1F`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `4` files, ids `95..67628` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 4 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This classifier group contains four unclassified DAT files whose first byte is `0x1F`. The first byte is the only common prefix; the files fall into two distinct internal shapes.

Three files (ids `67623`, `67627` and `67628`, each 10,220 bytes) share one layout: a 32-bit section count, an array of that many 32-bit section sizes, and the sections concatenated after the table. The three files contain the same bytes except for one byte in each of 30 section tags: that byte is `0x40` in id `67623`, `0x80` in id `67627`, and `0x90` in id `67628`.

The fourth file (id `95`, 40,960 bytes) consists of eight consecutive 5,120-byte blocks. Each block has two leading 32-bit words, 127 32-bit words, zero padding, and a final 32-bit word.

**Identification.** Both shapes are identified.

- **File 95 (`ROM/314/89`) is item data** with the [ItemInfo](ItemInfo.md) record layout. Localized row 47 selects DAT 95 in all four languages, and the item cache uses that row for items `0xEFF8` to `0xEFFF` (`ItemCacheRecord::SetPendingRecordData`, `0x1015E380`). It reads one `0x1400`-byte record at `0x1400 × (itemId − 0xEFF8)` and decodes every byte by rotating it right by 5 bits, as on the ItemInfo page and in xi-tinkerer (AGPL-3.0). Decoded that way, the `blockTag` bytes below become item ids `0xEFF8` to `0xEFFF`, one per block, so the eight blocks are still-encoded item records and the field notes for that shape describe encoded bytes.
- **Files 67623, 67627 and 67628 are zone event files** with the [ZoneEvents](ZoneEvents.md) layout: event files `2012`, `2016` and `2017` through the event-file read routine (`0x100AEC70`), which are zone overlays 1012, 1016 and 1017 (Meeble Burrows areas). The "section tags" are actor references; the one byte that differs between the files is part of the actor id's zone field (`0x3F4`, `0x3F8`, `0x3F9`), and section 29's `0x7FFFFFF0` is the local player. All 30 NPC ids per file are in [LandSandBoat](https://github.com/LandSandBoat/server)'s NPC list (GPL-3.0) for those overlays, and FFXIDat's `defs.csv` (AGPL-3.0) lists the paths as event DATs.

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67623 | 2012 | 31 | 232–2976 | 2–8 | 6–94 | 152–2569 | 0 |
| 67627 | 2016 | 31 | 232–2976 | 2–8 | 6–94 | 152–2569 | 0 |
| 67628 | 2017 | 31 | 232–2976 | 2–8 | 6–94 | 152–2569 | 0 |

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
struct Misc1FHeader {
    uint8_t firstByte;      // +0x00: 0x1F in all four files
    uint8_t prefixTail[3];  // +0x01..+0x03: 00 00 00 in three files, FD 00 00 in the fourth
};
#pragma pack(pop)
// The remaining bytes follow one of two shapes described below.
```

The four-byte header above is the only structure common to all four files. After those four bytes the file follows one of the two shapes below.

### Shape of the three 10,220-byte files

In these files the common four-byte header is also the little-endian section count: bytes `0..3` hold `31`, followed by 31 size words and then the 31 sections.

| Offset | Field | Type |
|---|---|---|
| `+0x00` | `sectionCount` (same four bytes as `firstByte` and `prefixTail`) | `uint32_t` |
| `+0x04` | `sectionSizes[31]` | `uint32_t[31]` |
| `+0x80` | `sections` | 31 concatenated byte spans |

`sectionCount` is `31` in all three files, so the offset table ends at file offset `4 + 4 * 31 = 128` (`0x80`). The 31 sizes are `2976` for section 0, `232` for sections 1 through 28, `384` for section 29, and `236` for section 30. Their sum is `10,092`, which equals the file length minus the 128-byte header. Each section begins immediately where the previous one ends; the last section ends at the end of the file.

Sections 0 through 28 and section 30 begin with a little-endian 32-bit word whose bytes 1 through 3 are `40 3F 01` in id `67623`, `80 3F 01` in id `67627`, and `90 3F 01` in id `67628`; byte 0 runs `B7`, then `BA` through `D5`, then `D6`, with `B8` and `B9` absent. Section 29 begins with the word `0x7FFFFFF0`. the December event block table describes their structure.

### Shape of the 40,960-byte file

The file is divided into eight blocks of `5,120` bytes (`0x1400`). Each block has the following layout:

| Block offset | Field | Type |
|---|---|---|
| `+0x000` | `blockTag` | `uint32_t` |
| `+0x004` | `blockWord` | `uint32_t` |
| `+0x008` | `blockValues[127]` | `uint32_t[127]` |
| `+0x204` | `blockPadding[...]` | bytes, all zero |
| `+0x13FC` | `trailingWord` | `uint32_t` |

`blockTag` bytes are `1F FD 00 00` in block 0, `3F FD 00 00` in block 1, `5F FD 00 00` in block 2, `7F FD 00 00` in block 3, `9F FD 00 00` in block 4, `BF FD 00 00` in block 5, `DF FD 00 00` in block 6, and `FF FD 00 00` in block 7 (`0x0000FD1F` through `0x0000FDFF`, adding `0x20` per block). `blockWord` is `239` (`0xEF`) in blocks 0 through 5, `204` (`0xCC`) in block 6, and `0` in block 7. `trailingWord` is `0xFF000000` in every block. The 127 words in `blockValues` are all nonzero; their meaning is unverified.

## Fields

### firstByte

One byte at file offset `0`. The census reports `31 (0x1F)` in all four files, which is the shared classifier prefix.

### prefixTail

Three bytes at file offsets `1` through `3`. The census reports two distinct sequences: `000000` in three files and `FD0000` in the fourth.

### sectionCount

Little-endian `uint32_t` at file offset `0` in the three 10,220-byte files, occupying the same four bytes as `firstByte` and `prefixTail`. It is `31` in all three files.

### sectionSizes

Thirty-one little-endian `uint32_t` size values starting at file offset `4` in the three 10,220-byte files. The values are `2976`, then 28 entries of `232`, then `384`, then `236`; their sum equals the file length minus the 128-byte header.

### blockTag

Little-endian `uint32_t` at offset `0` of each 5,120-byte block in the 40,960-byte file. The eight values are `0x0000FD1F`, `0x0000FD3F`, `0x0000FD5F`, `0x0000FD7F`, `0x0000FD9F`, `0x0000FDBF`, `0x0000FDDF`, and `0x0000FDFF`.

### blockWord

Little-endian `uint32_t` at offset `4` of each 5,120-byte block in the 40,960-byte file. Its values are `239 (0xEF)` in blocks 0 through 5, `204 (0xCC)` in block 6, and `0` in block 7.

### blockValues

127 little-endian `uint32_t` words at offsets `8` through `515` (`0x008` through `0x203`) of each 5,120-byte block in the 40,960-byte file. All 127 words are nonzero in every block.

### trailingWord

Little-endian `uint32_t` at block offset `5116` (`0x13FC`) of each 5,120-byte block in the 40,960-byte file. It is `0xFF000000` in all eight blocks. The bytes between `blockValues` and `trailingWord` are zero in every block.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`4` of `4` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc1FHeader` | once at file offset 0 | 4 | 4 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `firstByte` | `uint8_t` | +0x00 | constant | `31 (0x1F)` |
| `prefixTail` | `uint8_t[3]` | +0x01 | small set (2 values) | `000000` ×3, `FD0000` ×1 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All multi-byte integers are little-endian. No compression, encryption or scrambling step is verified for either shape. Select the shape from the header bytes and the file length, then apply the shape's layout.

This example parses either shape and prints the top-level records. It validates the size table for the 10,220-byte shape and the block headers for the 40,960-byte shape.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] data, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(data.AsSpan(offset, 4));

static void ParseMisc1F(string path)
{
    byte[] data = File.ReadAllBytes(path);
    if (data.Length < 4 || data[0] != 0x1F)
        throw new InvalidDataException("not in the Misc_1F first-byte group");

    if (data.Length == 10220 && data[1] == 0 && data[2] == 0 && data[3] == 0)
    {
        uint count = ReadU32(data, 0);
        long tableEnd = 4L + 4L * count;
        long sum = 0;
        for (int i = 0; i < count; ++i)
            sum += ReadU32(data, 4 + 4 * i);
        if (tableEnd + sum != data.Length)
            throw new InvalidDataException("section sizes do not match the file length");

        long offset = tableEnd;
        for (int i = 0; i < count; ++i)
        {
            uint size = ReadU32(data, 4 + 4 * i);
            if (size == 0 || offset + size > data.Length)
                throw new InvalidDataException("invalid section span");
            uint tag = ReadU32(data, (int)offset);
            Console.WriteLine($"section {i}: offset 0x{offset:X}, size {size}, first word 0x{tag:X8}");
            offset += size;
        }
    }
    else if (data.Length == 40960 && data[1] == 0xFD && data[2] == 0 && data[3] == 0)
    {
        const int blockSize = 5120;
        for (int block = 0; block < 8; ++block)
        {
            int at = block * blockSize;
            uint blockTag = ReadU32(data, at);
            uint blockWord = ReadU32(data, at + 4);
            uint trailing = ReadU32(data, at + 0x13FC);
            if (trailing != 0xFF000000)
                throw new InvalidDataException("missing block trailer");
            Console.WriteLine($"block {block}: tag 0x{blockTag:X8}, word {blockWord}, values 127");
        }
    }
    else
    {
        throw new InvalidDataException("unrecognized Misc_1F shape");
    }
}
```

## Readers

See **Identification** in the Description: the item cache (`0x1015E380`) reads file 95, and the event-data readers on [ZoneEvents](ZoneEvents.md) read the three event files. They are not yet in the generated reader list.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 95 | `ROM/314/89.DAT` | 40960 | unknown |
| 67623 | `ROM/281/79.DAT` | 10220 | unknown |
| 67627 | `ROM/288/38.DAT` | 10220 | unknown |
| 67628 | `ROM/288/39.DAT` | 10220 | unknown |
<!-- xidats:generated:end files -->
