# Event scripts

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 334 files under 334 file IDs, from 5820 to 85034 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 4 to 1445780 bytes |
<!-- xidats:generated:end info -->

## What it is

These files control conversations, cutscenes, actor movement, menus, and other zone events.
The client loads an event file when starting an event and creates one interpreter for each matching actor block.
An interpreter, or virtual machine (VM), runs the small instructions stored in that block.
It uses [entity names](EntityNames.md) for actors and [dialog messages](Dialog.md) for message text.

## Layout

All integers are little-endian.
These are standalone files, with no resource-container chunk header.
Offsets in the structs start at that struct; instruction offsets start at the opcode byte.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct EventFileHeader {             // 4 bytes
    uint32_t blockCount;              // +0x00
};
struct BlockSize {                   // One per block; 4 bytes
    uint32_t bytes;                   // +0x00
};
struct EventBlockHeader {            // 8 bytes
    uint32_t actorReference;          // +0x00
    uint32_t eventCount;              // +0x04
};
struct EventOffset {
    uint16_t byteOffset;              // +0x00; bytecode-relative
};
struct EventId {
    uint16_t id;                      // +0x00
};
struct ReferenceHeader {             // 4 bytes
    uint16_t referenceCount;          // +0x00
    uint16_t unused;                  // +0x02
};
struct ReferenceValue {
    uint32_t value;                   // +0x00
};
struct BytecodeHeader {
    uint32_t bytecodeSize;            // +0x00
};
struct Instruction {                 // Variable length
    uint8_t opcode;                   // +0x00
    uint8_t arguments[];              // +0x01; layout selected by opcode
};
struct StorageSlipEntryArray {
    uint16_t entries[192];            // +0x00; 16-bit variable operands
};
#pragma pack(pop)
```

Let `N = blockCount`, `E = eventCount`, `D = referenceCount`, and `C = bytecodeSize`.

| Order | Part | Where it starts | Length in bytes |
|---|---|---|---|
| 1 | `EventFileHeader` | File offset 0 | 4 |
| 2 | `BlockSize[N]` | File offset 4 | `4*N` |
| 3 | Blocks in directory order | First at `4 + 4*N`; each next follows the previous declared block size | Sum of `BlockSize.bytes` |
| Within each block | `EventBlockHeader` | Block offset 0 | 8 |
| Next | `EventOffset[E]` | Block offset 8 | `2*E` |
| Next | `EventId[E]` | Block offset `8 + 2*E` | `2*E` |
| Next | `ReferenceHeader` | Block offset `8 + 4*E` | 4 |
| Next | `ReferenceValue[D]` | Block offset `12 + 4*E` | `4*D` |
| Next | `BytecodeHeader` | Block offset `12 + 4*E + 4*D` | 4 |
| Next | Bytecode and inline data | Block offset `16 + 4*E + 4*D` | `C` |
| Last | Alignment bytes | Immediately after bytecode | `(-C) % 4`, all `0xFF` |

Each file ends exactly after its last block.
A zero-block file is four zero bytes.

## Fields

The values cover all 334 files: 23,317 blocks, 217,419 event entries, and 1,378,260 reference values.
Three files have no blocks; the other 331 contain event data.
The 49,861,948 bytes split into 94,604 file-header/directory bytes, 1,242,748 block-header/event-array bytes, 5,513,040 reference bytes, 42,976,298 bytecode/data bytes, and 35,258 alignment bytes.
The block-header total includes both count headers and the bytecode-size word.

### EventFileHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `blockCount` | `uint32_t` | Number of actor blocks and directory entries. | 0 to 502; 147 distinct values; unit 1 block; 0 means an empty file. |

### BlockSize

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `bytes` | `uint32_t` | Byte length of the corresponding entire block, including alignment bytes. | 24 to 72,192 bytes; 1,733 distinct values; multiples of 4. Always `16 + 4*E + 4*D + C + ((-C) % 4)`. |

### EventBlockHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `actorReference` | `uint32_t` | Actor owning the event entries. Ordinary references are server IDs; special references select player or party actors. | `0x100101C` to `0x7FFFFFF5`; 22,729 distinct values; integer IDs. Special-reference values and counts follow. |
| `+0x04` | `eventCount` | `uint32_t` | Entry count in each of the following two arrays. | 1 to 255; 174 distinct values; unit 1 entry. The block matcher reads 32 bits; the VM constructor uses the signed low 16 bits. |

### actorReference

| Value | Meaning | Records |
|---|---|---|
| `0x7FFFFFC1` | Party member selector 1 | 1 |
| `0x7FFFFFC2` | Party member selector 2 | 1 |
| `0x7FFFFFC3` | Party member selector 3 | 1 |
| `0x7FFFFFC4` | Party member selector 4 | 1 |
| `0x7FFFFFC5` | Party member selector 5 | 1 |
| `0x7FFFFFF0` | Local player | 331 |
| `0x7FFFFFF1` | Party slot 1 in the current zone | 10 |
| `0x7FFFFFF2` | Party slot 2 in the current zone | 10 |
| `0x7FFFFFF3` | Party slot 3 in the current zone | 10 |
| `0x7FFFFFF4` | Party slot 4 in the current zone | 10 |
| `0x7FFFFFF5` | Party slot 5 in the current zone | 10 |
| `0x7FFFFFC0` | Local player | 0 |
| `0x7FFFFFC6` | Alliance member selector 10 | 0 |
| `0x7FFFFFC7` | Alliance member selector 11 | 0 |
| `0x7FFFFFC8` | Alliance member selector 12 | 0 |
| `0x7FFFFFC9` | Alliance member selector 13 | 0 |
| `0x7FFFFFCA` | Alliance member selector 14 | 0 |
| `0x7FFFFFCB` | Alliance member selector 15 | 0 |
| `0x7FFFFFCC` | Alliance member selector 20 | 0 |
| `0x7FFFFFCD` | Alliance member selector 21 | 0 |
| `0x7FFFFFCE` | Alliance member selector 22 | 0 |
| `0x7FFFFFCF` | Alliance member selector 23 | 0 |
| `0x7FFFFFD0` | Alliance member selector 24 | 0 |
| `0x7FFFFFD1` | Alliance member selector 25 | 0 |

The client also accepts `0x7FFFFFC0` for the local player (0 blocks).
It accepts `0x7FFFFFC6..0x7FFFFFCB` for alliance selectors 10..15 and `0x7FFFFFCC..0x7FFFFFD1` for selectors 20..25 (0 blocks each).
For an ordinary reference, the target index is `actorReference & 0x3FF`.

### EventOffset

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `byteOffset` | `uint16_t` | Entry point measured in bytes from bytecode start; paired with the ID at the same array index. | 0 to 65,333 bytes; 10,800 distinct values; byte alignment. All but one are below `C`. File 6063, block 265, entry 25 has ID `0xFFFF` and offset 18,692, equal to `C`. |

### EventId

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `id` | `uint16_t` | Event identifier used to select an entry; actor-request tags instead index the offset array directly. | `0x0` to `0xFFFF`; 2,804 distinct values; unit 1 ID. `0xFFFE` is the fallback marker (486 entries); `0xFFFF` occurs on 151,665 entries; request tags select entries by index; 0 occurs 659 times. |

### ReferenceHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `referenceCount` | `uint16_t` | Number of four-byte reference values following this header. | 0 to 7,115; 564 distinct values; unit 1 value; 0 means no reference values. |
| `+0x02` | `unused` | `uint16_t` | Padding. | Always 0. |

### ReferenceValue

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `value` | `uint32_t` | Bit pattern returned as a signed 32-bit work value when selected by a reference operand. | `0x0` to `0xFFFFFFFF`; 120,184 distinct values; signed interpretation spans -2,147,483,648 to 2,147,483,647. It can hold item IDs, coordinates, masks, and other instruction inputs. |

### BytecodeHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `bytecodeSize` | `uint32_t` | Byte count metadata; skipped when the event is constructed. The file directory supplies the block boundary. | 1 to 65,470 bytes; 2,671 distinct values; byte alignment. The constructor steps over this word; the file directory supplies the block boundary. |

### Instruction

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `opcode` | `uint8_t` | Operation to execute. | Client dispatches `0x00..0xDA`; `0xDB..0xFF` end the current request. Individual meanings and counts are in the instruction table. |
| `+0x01` | `arguments` | `uint8_t[]` | Packed operand fields selected by opcode; no alignment gaps. | Exact offsets, types, encoded values, and lengths follow in the instruction table. |

### Operands

`W`, `V`, and `S` are little-endian 16-bit variable IDs, not immediate numbers.
`W` reads a signed 32-bit value; `V` writes a value and may also read the old value; `S` selects a 16-byte work string.
For numeric reads, bit 15 selects `referenceValues[word & 0x7FFF]`.
For example, `0x8000` reads reference value 0, rather than the integer 32,768.

| Variable ID | Meaning |
|---|---|
| `0x0000..0x004F` | 80 local values belonging to the actor's event work area |
| `0x1000..0x105F` | 96 shared zone work values; query results use slot 0, server parameters use slots 2..9 |
| `0x1100..0x113F` | 64 shared memorized zone work values |
| `0x1700..0x171F` | 32 additional shared zone work values |
| `0x7F00`, `0x7F01`, `0x7F02`, `0x7F03` | Current event X, Y, Z in thousandths, and heading in 1/4096 turns |
| `0x7F06`, `0x7F07`, `0x7F08`, `0x7F0A`, `0x7F0B` | Current entity job, race, level, server ID, and gender |
| `0x7F80`, `0x7F81`, `0x7F82`, `0x7F83` | Local player X, Y, Z in thousandths, and heading in 1/4096 turns |
| `0x7F86`, `0x7F87`, `0x7F88`, `0x7F8A`, `0x7F8B` | Local player job, race, level, server ID, and gender |

Event start clears shared zone slots 0, 1, and 16..95.
That reset leaves slots 2..15 unchanged.

The event entity's job and level come from the player only when that entity is the local player; otherwise they are 0 and 1.
A special variable outside those defined fields reads as zero.
Work strings use four consecutive local or shared 32-bit slots.
String reads copy 16 bytes and set the last byte to zero; reference operands return an empty string.
String destinations accept local IDs `0x00..0x3F`, zone IDs `0x1000..0x104F`, memorized IDs `0x1100..0x112F`, and additional zone IDs `0x1700..0x170F`.
Numeric writes accept the four work arrays and event position/heading IDs `0x7F00..0x7F03`; other special IDs are read-only.
`A` is a four-byte actor reference; `D` is a four-byte immediate integer or four-character tag.
For tags, decode the word as four little-endian bytes: `0x6E69616D` is `main`, `0x6E65706F` is `open`, and `0x736F6C63` is `clos`.
Action tags select [timeline actions](Chunk_07.md); motion tags select [motion resources](Chunk_2B.md).
Inside instructions, `0x7FFFFFF8` means the current event actor and `0x7FFFFFF9` means the local player.
Other instruction actor references with a zero top byte also select the current event actor; ordinary server IDs have a nonzero top byte.
`P` is a two-byte bytecode-relative address; `U` is a one-byte immediate; `I` is an unused two-byte word.
`L` is a 16-byte literal string; `Y` and `Z` are four and six unused bytes respectively.
Map labels replace underscores with spaces.
Literal strings contain 16 ASCII bytes in the files, zero-padded when shorter.
There are 665 distinct texts across 5,250 counted literals; text lengths range from 0 to 16 bytes.
Work-string copies keep at most 15 text bytes and end with zero.
Position operands use X, Z, Y order unless their row says otherwise, in 1/1000 world units.
Camera-eye offsets in `0x46/03` use X, Y, Z order and are cached on their first use.
Camera results in `0xAF` use X, Z, Y order in whole world units, truncated toward zero.
Heading operands use 4096 units per turn.
Opcode `0x18` stores `atan2(-y, x) * 4096 * 0.31831926`, truncated to an integer.
Its result is about 8192 units per turn, twice the heading scale.
Opcode `0x6C` uses alpha 0 for transparent and 255 for opaque; duration zero becomes one frame.
Subroutine calls keep up to eight return offsets.
Wait durations use frame units at 60 frames per second unless the row specifies seconds.
Music volume in `0x5C/A0`, `/A1`, and `0x5D` uses a nominal 0 to 127 level before configured gains.
Music transition duration uses frames at 60 fps; the sound mixer converts these to 50 ticks per second.
Opcode `0x12` stores a random integer from 0 to 32767.
Opcode `0x13` stores `rand() % (bound + 1)`; bound -1 gives zero.
Opcode `0x15` stores an integer quotient, truncated toward zero; a zero divisor gives zero.
A waiting instruction retains its cursor until it completes; the table gives its encoded length, including the opcode and selector.

### Instruction table

Yielding ends the current VM run. It does not require the instruction cursor to stay in place.
For example, `0xB5` mode 0 advances four bytes and yields.
An unsupported `0xB1` selector leaves the cursor unchanged without yielding.
That path can repeat within the same VM run.

A count is a distinct instruction start within a block, counted again in each file containing that block.
Paths begin at every event offset and follow both sides of explicit branches, direct calls, and return continuations.
They stop at request end, event end, a cursor that does not advance, or an unsupported selector.
Indexed calls do not supply a table length, so their indirect destinations are not added by this rule.
These counts describe stored paths, rather than how often a running event executes an instruction.
They cover 6,763,886 starts and 38,003,388 distinct bytes out of 42,976,298 bytecode/data bytes.
The remaining 4,972,910 bytes are retained as inline data or unentered bytes, outside these instruction counts.
Numbers beside operand values are occurrence counts; a range is an inclusive range of encoded IDs or immediates, with unit step unless stated.
Rows with zero records describe operations the client accepts but these paths do not use.

| Opcode | Selector at +1 | Length in bytes | Arguments: offset, type, meaning; values | Meaning | Records |
|---|---|---|---|---|---|
| `0x00` | — | 1 | None | End current request | 182,993 |
| `0x01` | — | 3 | `+1 P` target: `0x0..0xFFA0` (18,643 distinct) | Jump to script offset | 757,887 |
| `0x02` | — | 8 | `+1 W` left: `0x0..0x8075` (234 distinct)<br>`+3 W` right: `0x0..0x8768` (969 distinct)<br>`+5 U` condition: `0x0` (405,025), `0x1` (36,736), `0x2` (102,185), `0x3` (30,801), `0x4` (21,525), `0x5` (12,732), `0x80` (328,510), `0xC0` (159)<br>`+6 P` false target: `0xA..0xFF99` (32,793 distinct) | If branch | 937,673 |
| `0x03` | — | 5 | `+1 V` destination: `0x0..0x171F` (191 distinct)<br>`+3 W` source: `0x0..0x875B` (1,689 distinct) | Copy work value | 1,460,703 |
| `0x04` | — | 3 | `+1 I` unused: no occurrences | Opcode 0x04 advances by three bytes without reading the operand word. | 0 |
| `0x05` | — | 3 | `+1 V` destination: `0x0..0x171D` (115 distinct) | Set work value to one | 43,221 |
| `0x06` | — | 3 | `+1 V` destination: `0x0..0x171F` (151 distinct) | Set work value to zero | 114,531 |
| `0x07` | — | 5 | `+1 V` destination: `0x0..0x171F` (111 distinct)<br>`+3 W` addend: `0x0..0x85B0` (375 distinct) | Add work values | 38,616 |
| `0x08` | — | 5 | `+1 V` destination: `0x0..0x171F` (91 distinct)<br>`+3 W` subtrahend: `0x0..0x8234` (214 distinct) | Subtract work values | 14,921 |
| `0x09` | — | 5 | `+1 V` destination: no occurrences<br>`+3 W` bit number: no occurrences | Set work value bit | 0 |
| `0x0A` | — | 5 | `+1 V` destination: no occurrences<br>`+3 W` bit number: no occurrences | Clear work value bit | 0 |
| `0x0B` | — | 3 | `+1 V` destination: `0x0..0x171F` (108 distinct) | Increment work value | 73,258 |
| `0x0C` | — | 3 | `+1 V` destination: `0x0..0x171F` (81 distinct) | Decrement work value | 25,323 |
| `0x0D` | — | 5 | `+1 V` destination: `0x0..0x171D` (48 distinct)<br>`+3 W` mask: `0x0..0x813D` (44 distinct) | Bitwise and work values | 373 |
| `0x0E` | — | 5 | `+1 V` destination: `0x0..0x1701` (29 distinct)<br>`+3 W` mask: `0x0..0x8277` (106 distinct) | Bitwise or work values | 1,801 |
| `0x0F` | — | 5 | `+1 V` destination: `0x0..0x1718` (30 distinct)<br>`+3 W` mask: `0x0..0x8555` (102 distinct) | Bitwise xor work values | 2,369 |
| `0x10` | — | 5 | `+1 V` destination: `0x0..0x1008` (35 distinct)<br>`+3 W` shift: `0xF..0x80C5` (36 distinct) | Shift work value left | 4,593 |
| `0x11` | — | 5 | `+1 V` destination: `0x0..0x1005` (23 distinct)<br>`+3 W` shift: `0x1003..0x8086` (20 distinct) | Arithmetic shift work value right | 534 |
| `0x12` | — | 3 | `+1 V` destination: `0x0` (6), `0x1` (6), `0x26` (1) | Store random integer | 13 |
| `0x13` | — | 5 | `+1 V` destination: `0x0..0x1705` (43 distinct)<br>`+3 W` inclusive bound: `0x0..0x8282` (120 distinct) | Store random integer from 0 through bound | 1,749 |
| `0x14` | — | 5 | `+1 V` destination: `0x0..0x171C` (87 distinct)<br>`+3 W` factor: `0x0..0x842A` (185 distinct) | Multiply work values | 15,453 |
| `0x15` | — | 5 | `+1 V` destination: `0x0..0x171A` (78 distinct)<br>`+3 W` divisor: `0x1..0x8172` (135 distinct) | Divide work values | 8,382 |
| `0x16` | — | 7 | `+1 V` destination: `0x0..0x2B` (16 distinct)<br>`+3 W` angle: `0x0..0x802E` (18 distinct)<br>`+5 W` amplitude: `0x0..0x8089` (52 distinct) | Store -amplitude * sin(angle) | 706 |
| `0x17` | — | 7 | `+1 V` destination: `0x1..0x2C` (19 distinct)<br>`+3 W` angle: `0x0..0x802E` (20 distinct)<br>`+5 W` amplitude: `0x0..0x8089` (46 distinct) | Store amplitude * cos(angle) | 674 |
| `0x18` | — | 7 | `+1 V` destination: no occurrences<br>`+3 W` y: no occurrences<br>`+5 W` x: no occurrences | Store angle from atan2(-y, x) | 0 |
| `0x19` | — | 5 | `+1 V` first: `0xF..0x171A` (30 distinct)<br>`+3 V` second: `0x4..0x171A` (26 distinct) | Swap two variables | 105 |
| `0x1A` | — | 3 | `+1 P` subroutine: `0x0..0xFFB8` (6,686 distinct) | Call event subroutine | 111,768 |
| `0x1B` | — | 1 | None | Return from subroutine; empty stack ends request | 41,291 |
| `0x1C` | — | 3 | `+1 W` frames: `0x0..0x8647` (864 distinct) | Wait for duration | 160,476 |
| `0x1D` | — | 3 | `+1 W` message: `0x5..0x8596` (586 distinct) | Queue indexed event message | 102,813 |
| `0x1E` | — | 5 | `+1 A` actor: `0x1002155..0x7FFFFFF8` (1,508 distinct) | Face and look at actor | 18,770 |
| `0x1F` | Mode byte | By selector | Packed fields in the selector rows | Walk to position | 72,344 |
| `0x1F` | `0x00` | 8 | `+2 W` x in thousandths: `0x0..0x8776` (847 distinct)<br>`+4 W` z in thousandths: `0x1..0x8777` (853 distinct)<br>`+6 W` y in thousandths: `0x1..0x876E` (547 distinct) | Set walk destination | 36,172 |
| `0x1F` | `0x01` | 2 | None | Walk toward destination | 36,172 |
| `0x20` | — | 2 | `+1 U` lock byte: `0x0` (7,574), `0x1` (10,636) | Set player control lock | 18,210 |
| `0x21` | — | 1 | None | Request event end | 41,737 |
| `0x22` | — | 2 | `+1 U` hidden byte: `0x0` (7,664), `0x1` (3,937) | Set own visibility flag | 11,601 |
| `0x23` | — | 1 | None | Wait for dialog interaction | 349,803 |
| `0x24` | — | 7 | `+1 W` message: `0x0..0x867D` (762 distinct)<br>`+3 W` initial choice: `0x0..0x80DB` (157 distinct)<br>`+5 W` disabled choices: `0x0..0x8174` (156 distinct) | Open query menu from message, initial choice and disabled mask | 69,247 |
| `0x25` | — | 1 | None | Wait for query answer; write zero-based choice to zone slot 0 | 71,535 |
| `0x26` | — | 1 | None | Yield with cursor unchanged | 10 |
| `0x27` | — | 7 | `+1 U` priority: `0x0..0x80` (65 distinct)<br>`+2 A` actor: `0x1002155..0x7FFFFFF8` (7,828 distinct)<br>`+6 U` request tag: `0x1..0xFD` (227 distinct) | Queue actor request | 60,446 |
| `0x28` | — | 7 | `+1 U` priority: `0x3` (49), `0x4` (40), `0x5` (4), `0xA` (1), `0x10` (165), `0x80` (192)<br>`+2 A` actor: `0x1004192..0x7FFFFFF0` (258 distinct)<br>`+6 U` request tag: `0x1` (2), `0x2` (146), `0x3` (62), `0x4` (87), `0x5` (19), `0x6` (10), `0x7` (28), `0x8` (13), `0x9` (12), `0xA` (4), `0xB` (2), `0xD` (5), `0xE` (3), `0xF` (4), `0x10` (3), `0x11` (2), `0x12` (4), `0x13` (4), `0x14` (1), `0x15` (1), `0x16` (3), `0x17` (1), `0x18` (2), `0x1A` (1), `0x1B` (2), `0x1C` (2), `0x1D` (3), `0x1E` (2), `0x20` (3), `0x24` (3), `0x25` (1), `0x2D` (1), `0x2E` (1), `0x2F` (1), `0x33` (1), `0x3E` (1), `0x3F` (1), `0x5A` (1), `0x72` (3), `0x7C` (3), `0xA9` (3) | Queue actor request; wait until started | 451 |
| `0x29` | — | 7 | `+1 U` priority: `0x0` (63), `0x1` (1,212), `0x2` (30), `0x3` (923), `0x4` (542), `0x5` (3,240), `0x6` (34), `0x7` (12), `0x8` (29,111), `0x9` (504), `0xA` (2,886), `0xB` (7,677), `0xC` (26), `0xD` (183), `0xE` (430), `0xF` (8,456), `0x10` (10,254), `0x11` (14), `0x12` (80), `0x13` (1), `0x14` (83), `0x15` (2), `0x17` (1), `0x18` (1), `0x19` (42), `0x1A` (3), `0x1E` (10), `0x20` (14), `0x23` (7), `0x2D` (3), `0x32` (134), `0x33` (1), `0x34` (1), `0x37` (2), `0x4B` (1), `0x64` (48), `0x65` (1), `0x6E` (1), `0x7F` (22), `0x80` (1,187)<br>`+2 A` actor: `0x1002155..0x7FFFFFF5` (4,790 distinct)<br>`+6 U` request tag: `0x1..0xFE` (223 distinct) | Queue actor request; wait until finished | 67,242 |
| `0x2A` | — | 6 | `+1 U` required level: `0x0` (14), `0x1` (70), `0x2` (9), `0x3` (802), `0x4` (178), `0x5` (2,959), `0x6` (7), `0x7` (6), `0x8` (2,211), `0x9` (8), `0xA` (853), `0xB` (1,814), `0xC` (12), `0xD` (81), `0xE` (16), `0xF` (1,281), `0x10` (5,320), `0x11` (1), `0x12` (7), `0x14` (100), `0x15` (1), `0x16` (2), `0x17` (1), `0x19` (53), `0x1E` (13), `0x20` (2), `0x23` (12), `0x28` (15), `0x2D` (2), `0x32` (5), `0x36` (1), `0x37` (2), `0x3C` (1), `0x5A` (5), `0x5B` (3), `0x5C` (2), `0x5F` (2), `0x60` (2), `0x61` (1), `0x62` (2), `0x63` (5), `0x64` (74), `0x65` (56), `0x66` (15), `0x67` (20), `0x68` (5), `0x69` (1), `0x6E` (2), `0x80` (21), `0x8C` (1)<br>`+2 A` actor: `0x1002156..0x7FFFFFF8` (3,096 distinct) | Wait for entity request level | 16,076 |
| `0x2B` | — | 7 | `+1 A` actor or tag: `0x1002151..0x7FFFFFF8` (4,820 distinct)<br>`+5 W` message ID: `0x8000..0x86F0` (1,738 distinct) | Queue actor event message | 120,236 |
| `0x2C` | — | 13 | `+1 A` caster: `0x1004191..0x7FFFFFF8` (1,310 distinct)<br>`+5 A` target: `0x1004191..0x7FFFFFF8` (1,316 distinct)<br>`+9 D` action tag: `0x787878..0xFEFEFE00` (278 distinct) | Start actor scheduler action | 8,288 |
| `0x2D` | — | 13 | `+1 A` caster: `0x10091BB` (3), `0x10091BC` (3), `0x1016191` (5), `0x1016192` (5), `0x1016193` (2), `0x1021204` (1), `0x10320A6` (1), `0x108F19B` (5), `0x108F19C` (14), `0x10A60BD` (3), `0x10A60BE` (1), `0x10A60BF` (1), `0x10A60C0` (1), `0x10A60C1` (1), `0x10AA0AC` (1), `0x10B313B` (6), `0x10BE21A` (6), `0x10BF16D` (6), `0x10C00DB` (4), `0x10C0101` (2), `0x10C11AF` (6), `0x10C2197` (6), `0x10C3170` (6), `0x10C4161` (6), `0x10C5150` (6), `0x10C6200` (6), `0x10C8183` (6), `0x10CC1D1` (6), `0x10FB006` (6), `0x10FB007` (4), `0x7FFFFFF0` (595), `0x7FFFFFF8` (765)<br>`+5 A` target: `0x10091BB` (3), `0x10091BC` (3), `0x1016191` (5), `0x1016192` (5), `0x1016193` (2), `0x1021204` (1), `0x1032130` (1), `0x108F19B` (5), `0x108F19C` (14), `0x10A60BD` (3), `0x10A60BE` (1), `0x10A60BF` (1), `0x10A60C0` (1), `0x10A60C1` (1), `0x10AA0AC` (1), `0x10B313B` (6), `0x10BE21A` (6), `0x10BF16D` (6), `0x10C00DB` (4), `0x10C0101` (2), `0x10C11AF` (6), `0x10C2197` (6), `0x10C3170` (6), `0x10C4161` (6), `0x10C5150` (6), `0x10C6200` (6), `0x10C8183` (6), `0x10CC1D1` (6), `0x10FB006` (6), `0x10FB007` (4), `0x7FFFFFF0` (595), `0x7FFFFFF8` (765)<br>`+9 D` action tag: `0x656D70..0xFEFEFE00` (377 distinct) | Load zone scheduler task for actors | 1,489 |
| `0x2E` | — | 1 | None | Enable cancellation | 3,263 |
| `0x2F` | — | 6 | `+1 U` sleep flag: `0x0` (14,070), `0x1` (4,387)<br>`+2 A` actor: `0x100A071..0x7FFFFFF8` (4,039 distinct) | Set actor event sleep flag | 18,457 |
| `0x30` | — | 1 | None | Keep event state on end | 1,114 |
| `0x31` | Mode byte | By selector | Packed fields in the selector rows | Move to position timed | 434 |
| `0x31` | `0x00` | 10 | `+2 W` x in thousandths: `0x0..0x830B` (77 distinct)<br>`+4 W` z in thousandths: `0x1..0x830C` (76 distinct)<br>`+6 W` y in thousandths: `0x2..0x821B` (58 distinct)<br>`+8 W` time limit in frames at 60 fps: `0x8001..0x82EE` (67 distinct) | Set destination and time limit | 217 |
| `0x31` | `0x01` | 2 | None | Move toward destination until reached or time expires | 217 |
| `0x32` | — | 3 | `+1 W` speed in tenths: `0x4..0x8544` (252 distinct) | Set movement speed to value / 10 | 20,533 |
| `0x33` | — | 2 | `+1 U` ground flag: `0x0` (359), `0x1` (1,545) | Set own event-ground flag | 1,904 |
| `0x34` | — | 3 | `+1 W` zone: `0x0..0x861E` (325 distinct) | Reload zone | 1,394 |
| `0x35` | — | 3 | `+1 W` zone: `0x0..0x8498` (201 distinct) | Poll zone setup | 1,056 |
| `0x36` | — | 7 | `+1 W` x: `0x0..0x8433` (175 distinct)<br>`+3 W` z: `0x1..0x840C` (176 distinct)<br>`+5 W` y: `0x0..0x83F3` (149 distinct) | Set own x, z, y and correct height | 641 |
| `0x37` | — | 9 | `+1 W` x: `0x0..0x8759` (893 distinct)<br>`+3 W` z: `0x1..0x875A` (894 distinct)<br>`+5 W` y: `0x0..0x86FE` (676 distinct)<br>`+7 W` heading: `0x0..0x875B` (863 distinct) | Set own x, z, y, heading and correct height | 14,315 |
| `0x38` | — | 3 | `+1 W` mode flags: `0x8000..0x852B` (177 distinct) | Set local event-mode flags with bit 0x2000 | 6,163 |
| `0x39` | — | 3 | `+1 W` heading: `0x0..0x8778` (186 distinct) | Set own heading | 1,177 |
| `0x3A` | — | 7 | `+1 A` actor: `0x100215A..0x7FFFFFF8` (316 distinct)<br>`+5 V` heading destination: `0x0..0x1028` (27 distinct) | Store actor heading | 1,236 |
| `0x3B` | — | 11 | `+1 A` actor: `0x100215A..0x7FFFFFF8` (323 distinct)<br>`+5 V` x destination: `0x0..0x1025` (20 distinct)<br>`+7 V` z destination: `0x1..0x1026` (21 distinct)<br>`+9 V` y destination: `0x1..0x1027` (19 distinct) | Store actor x, z, y | 1,697 |
| `0x3C` | — | 7 | `+1 V` array base: `0x0..0x171F` (82 distinct)<br>`+3 W` bit number: `0x0..0x8379` (293 distinct)<br>`+5 W` word count bound: `0x8000..0x80DE` (52 distinct) | Set indexed bit within bounded work array | 66,535 |
| `0x3D` | — | 7 | `+1 V` array base: `0x0..0x1703` (68 distinct)<br>`+3 W` bit number: `0x0..0x8281` (248 distinct)<br>`+5 W` word count bound: `0x8000..0x80DE` (34 distinct) | Clear indexed bit within bounded work array | 83,793 |
| `0x3E` | — | 7 | `+1 W` array base: `0x0..0x171E` (88 distinct)<br>`+3 W` bit number: `0x0..0x8281` (320 distinct)<br>`+5 P` clear target: `0x10..0xED37` (5,195 distinct) | Jump when indexed bit is clear | 54,272 |
| `0x3F` | — | 7 | `+1 V` destination: `0x0..0x1719` (63 distinct)<br>`+3 W` dividend: `0x0..0x80AC` (93 distinct)<br>`+5 W` divisor: `0x0..0x81CA` (84 distinct) | Store signed remainder; zero if either input is zero | 4,253 |
| `0x40` | — | 9 | `+1 W` first bit: `0x2..0x8379` (178 distinct)<br>`+3 W` last bit: `0x3..0x837F` (188 distinct)<br>`+5 V` destination: `0x0..0x171E` (52 distinct)<br>`+7 W` source: `0x0..0x8388` (288 distinct) | Replace destination bits first..last with source | 130,028 |
| `0x41` | — | 9 | `+1 W` first bit: `0x1..0x8313` (258 distinct)<br>`+3 W` last bit: `0x1..0x845C` (270 distinct)<br>`+5 W` source: `0x0..0x171E` (109 distinct)<br>`+7 V` destination: `0x0..0x171F` (120 distinct) | Extract source bits first..last into destination | 83,512 |
| `0x42` | — | 1 | None | Disable event cancellation | 29,168 |
| `0x43` | Mode byte | By selector | Packed fields in the selector rows | Notify server of event update | 64,672 |
| `0x43` | `0x00` | 2 | None | Send event update | 32,336 |
| `0x43` | `0x01` | 2 | None | Wait for event update completion | 32,336 |
| `0x44` | — | 5 | `+1 W` server ID: no occurrences<br>`+3 P` missing target: no occurrences | Branch if entity missing | 0 |
| `0x45` | — | 17 | `+1 W` resource number: `0x8000..0x8679` (672 distinct)<br>`+3 A` caster: `0x1002155..0x7FFFFFF8` (518 distinct)<br>`+7 A` target: `0x1002155..0x7FFFFFF8` (506 distinct)<br>`+11 D` action tag: `0x303173..0xFEFEFE00` (16,461 distinct)<br>`+15 W` start frame: `0x1A..0x80CC` (72 distinct) | Start scheduled task | 156,948 |
| `0x46` | Mode byte | By selector | Packed fields in the selector rows | Control camera | 13,287 |
| `0x46` | `0x00` | 2 | None | Restore camera and follow player | 6,669 |
| `0x46` | `0x01` | 2 | None | Take camera control | 6,513 |
| `0x46` | `0x02` | 4 | `+2 V` destination: `0xF` (2), `0x10` (4), `0x11` (1), `0x12` (78), `0x13` (2), `0x14` (6), `0x15` (2), `0x16` (4), `0x29` (2) | Store camera-focus state | 101 |
| `0x46` | `0x03` | 8 | `+2 W` eye offset x in thousandths: `0x801E` (1), `0x801F` (3)<br>`+4 W` eye offset y in thousandths: `0x801F` (1), `0x8020` (3)<br>`+6 W` eye offset z in thousandths: `0x8001` (4) | Follow player with scripted eye offset | 4 |
| `0x47` | Mode byte | By selector | Packed fields in the selector rows | Send player location | 20,468 |
| `0x47` | `0x00` | 10 | `+2 W` x in thousandths: `0x0..0x830B` (367 distinct)<br>`+4 W` z in thousandths: `0x2..0x830C` (365 distinct)<br>`+6 W` y in thousandths: `0x1..0x8265` (307 distinct)<br>`+8 W` heading in 1/4096 turns: `0x3..0x82B3` (334 distinct) | Send player position and heading | 10,234 |
| `0x47` | `0x01` | 2 | None | Wait for position response | 10,234 |
| `0x48` | — | 3 | `+1 W` message: `0x7..0x8669` (746 distinct) | Queue speakerless event message | 138,065 |
| `0x49` | — | 7 | `+1 A` speaker: `0x102D232` (2), `0x104505A` (10), `0x10EE0FC` (1), `0x110112F` (15), `0x7FFFFFF0` (1), `0x7FFFFFF8` (7)<br>`+5 W` message: `0x8008..0x8081` (16 distinct) | Queue unprefixed actor event message | 36 |
| `0x4A` | — | 9 | `+1 A` actor: `0x1002155..0x7FFFFFF8` (4,690 distinct)<br>`+5 A` target: `0x1002155..0x7FFFFFF8` (4,484 distinct) | Face actor | 41,938 |
| `0x4B` | — | 7 | `+1 A` actor: `0x100215A..0x7FFFFFF8` (1,196 distinct)<br>`+5 W` heading: `0x0..0x86CA` (607 distinct) | Set actor yaw | 4,240 |
| `0x4C` | — | 1 | None | Open door with normal collision behavior | 805 |
| `0x4D` | — | 1 | None | Close door with normal collision behavior | 813 |
| `0x4E` | — | 6 | `+1 U` hidden byte: `0x0` (18,790), `0x1` (10,449)<br>`+2 A` actor: `0x1002155..0x7FFFFFF8` (7,518 distinct) | Set entity event hidden | 29,239 |
| `0x4F` | — | 3 | `+1 W` status minus 18: `0x8000` (1), `0x8001` (8), `0x8002` (8), `0x8003` (2), `0x8010` (1), `0x8012` (1), `0x8014` (1) | Set own event status to value + 18 | 22 |
| `0x50` | — | 13 | `+1 A` caster: `0x102009F` (1), `0x1032271` (3), `0x1050287` (1), `0x105E206` (33), `0x107E1AB` (1), `0x10CC1C3` (1), `0x10E615A` (3), `0x10E8093` (3), `0x10E9005` (4), `0x10E903E` (2), `0x10E903F` (1), `0x10EA0C1` (3), `0x10EB0B5` (3), `0x10EF0C0` (3), `0x10F10FF` (3), `0x10F40F7` (3), `0x10F4104` (2), `0x10F5107` (3), `0x1100183` (3), `0x110112C` (3), `0x7FFFFFF0` (1), `0x7FFFFFF8` (18)<br>`+5 A` target: `0x102009F` (1), `0x1032271` (3), `0x1050287` (1), `0x105E206` (33), `0x107E1AB` (1), `0x10CC1C3` (1), `0x10E615A` (3), `0x10E8093` (3), `0x10E9005` (4), `0x10E903E` (2), `0x10E903F` (1), `0x10EA0C1` (3), `0x10EB0B5` (3), `0x10EF0C0` (3), `0x10F10FF` (3), `0x10F40F7` (3), `0x10F4104` (2), `0x10F5107` (3), `0x1100183` (3), `0x110112C` (3), `0x7FFFFFF0` (1), `0x7FFFFFF8` (18)<br>`+9 D` action tag: `0x30306269` (1), `0x30307073` (2), `0x30616873` (7), `0x30617261` (2), `0x30687364` (1), `0x306B6874` (1), `0x306B6C74` (3), `0x30707561` (33), `0x316B6874` (2), `0x34303079` (1), `0x68776163` (1), `0x68776873` (1), `0x6B626163` (4), `0x6B626873` (4), `0x6E65706F` (33), `0x6F736163` (1), `0x74727473` (1) | End scheduler task | 98 |
| `0x51` | — | 13 | `+1 A` caster: `0x10C00DB` (12), `0x7FFFFFF0` (4)<br>`+5 A` target: `0x10C00DB` (12), `0x7FFFFFF0` (4)<br>`+9 D` action tag: `0x616B696B` (1), `0x64696B6B` (4), `0x69616B6B` (4), `0x69687368` (1), `0x696D6F79` (1), `0x6D757A69` (1), `0x7361626B` (4) | End zone scheduler task | 16 |
| `0x52` | — | 15 | `+1 W` resource number: `0x8000..0x8679` (581 distinct)<br>`+3 A` caster: `0x10080E8..0x7FFFFFF8` (90 distinct)<br>`+7 A` target: `0x10080E8..0x7FFFFFF8` (90 distinct)<br>`+11 D` action tag: `0x303173..0xFF823073` (13,722 distinct) | End main scheduler task | 95,307 |
| `0x53` | — | 13 | `+1 A` caster: `0x1004191..0x7FFFFFF8` (1,472 distinct)<br>`+5 A` target: `0x1004191..0x7FFFFFF8` (1,472 distinct)<br>`+9 D` action tag: `0x323063..0xFFFFFF8B` (2,115 distinct) | Wait for actor scheduler | 30,119 |
| `0x54` | — | 13 | `+1 A` caster: `0x1016191` (1), `0x1016192` (1), `0x10B313B` (2), `0x10FB007` (2), `0x7FFFFFF0` (8), `0x7FFFFFF8` (82)<br>`+5 A` target: `0x1016191` (1), `0x1016192` (1), `0x10B313B` (2), `0x10FB007` (2), `0x7FFFFFF0` (8), `0x7FFFFFF8` (82)<br>`+9 D` action tag: `0x30616873` (1), `0x306C656D` (1), `0x306E6F6B` (1), `0x3074616C` (1), `0x31307465` (5), `0x316D6A68` (2), `0x32307465` (5), `0x33307465` (5), `0x33617473` (5), `0x33627473` (5), `0x33637473` (5), `0x616B6968` (3), `0x616C696B` (1), `0x636B616D` (1), `0x686C696B` (1), `0x686E6573` (2), `0x68797263` (2), `0x696C696B` (1), `0x6B6C696B` (1), `0x6D64736D` (1), `0x6E65706F` (20), `0x6E6F6E6F` (1), `0x6E6F776C` (1), `0x6F6A696B` (1), `0x73646E65` (2), `0x736F6C63` (20), `0x74736973` (1), `0x796C696B` (1) | Wait for zone scheduler | 96 |
| `0x55` | — | 15 | `+1 W` resource number: `0x8000..0x8581` (479 distinct)<br>`+3 A` caster: `0x100D0BE` (1), `0x10320D7` (1), `0x1046027` (1), `0x104602A` (1), `0x1046049` (1), `0x104604A` (1), `0x1052353` (1), `0x1088359` (1), `0x108C134` (1), `0x109801E` (1), `0x10A60C4` (1), `0x10AA09C` (1), `0x10B3131` (2), `0x10B313A` (6), `0x10B313E` (3), `0x10C9048` (1), `0x10CE25C` (1), `0x10E6045` (1), `0x10E9003` (5), `0x10E9043` (3), `0x10EC006` (5), `0x10EF001` (17), `0x10F0009` (49), `0x10F3051` (1), `0x10F4001` (1), `0x10F5007` (2), `0x7FFFFFF0` (14,251), `0x7FFFFFF8` (7,025)<br>`+7 A` target: `0x100D0BE` (1), `0x1046024` (1), `0x1046028` (1), `0x1046040` (2), `0x1050283` (6), `0x1052353` (1), `0x1088359` (1), `0x108C134` (1), `0x109801E` (1), `0x10A60C4` (1), `0x10AA09C` (1), `0x10B3131` (2), `0x10B313A` (6), `0x10B313E` (3), `0x10C9048` (1), `0x10CE25C` (1), `0x10E6027` (1), `0x10E6045` (1), `0x10E9003` (5), `0x10E9043` (3), `0x10EC006` (5), `0x10EF001` (17), `0x10F0009` (49), `0x10F3051` (1), `0x10F4001` (1), `0x10F5007` (2), `0x7FFFFFF0` (14,245), `0x7FFFFFF8` (7,025)<br>`+11 D` action tag: `0x393631..0x7A7A616C` (2,358 distinct) | Wait for main load scheduler action | 21,385 |
| `0x56` | — | 5 | `+1 A` actor or tag: `0x7FFFFFF0` (1) | Resolve actor and yield | 1 |
| `0x57` | — | 3 | `+1 V` destination: `0x0` (35), `0x1` (3), `0x2` (33), `0x3` (10), `0x6` (3), `0x1020` (1), `0x1022` (1) | Add integer frame delta to variable | 86 |
| `0x58` | — | 1 | None | Advance one byte and yield | 0 |
| `0x59` | Mode byte | By selector | Packed fields in the selector rows | Process entity event data command | 8,260 |
| `0x59` | `0x00` | 4 | `+2 W` body turn rate in percent: `0x8000` (1), `0x8006` (3), `0x8009` (1), `0x800A` (3), `0x8016` (1), `0x8021` (1), `0x8071` (1) | Set own turn speed | 11 |
| `0x59` | `0x01` | 8 | `+2 A` actor or tag: `0x103208C..0x7FFFFFF8` (92 distinct)<br>`+6 W` body turn rate in percent: `0x8000..0x8274` (86 distinct) | Set actor turn speed | 331 |
| `0x59` | `0x02` | 4 | `+2 W` head turn rate in percent: `0x8004` (3), `0x8009` (3), `0x8014` (1), `0x8016` (1), `0x801E` (1), `0x8042` (1), `0x8071` (1), `0x807C` (2), `0x80AB` (1) | Set own head turn speed | 14 |
| `0x59` | `0x03` | 8 | `+2 A` actor or tag: `0x103208C` (2), `0x10321AC` (1), `0x103222C` (3), `0x1033290` (3), `0x1050286` (2), `0x10732A8` (6), `0x108935F` (2), `0x10A423C` (1), `0x10A423D` (2), `0x10A423E` (1), `0x10A511F` (1), `0x10AA0E8` (1), `0x10F4001` (3), `0x10F4002` (3), `0x10F6093` (2), `0x1100165` (1), `0x1101090` (2), `0x11010C3` (9), `0x110C17F` (2), `0x1119020` (2), `0x7FFFFFF0` (39), `0x7FFFFFF8` (13)<br>`+6 W` head turn rate in percent: `0x8000..0x845C` (52 distinct) | Set actor head turn speed | 101 |
| `0x59` | `0x04` | 8 | `+2 A` actor or tag: `0x1032095..0x7FFFFFF8` (261 distinct)<br>`+6 W` movement speed in tenths of a world unit per second: `0x8000..0x850C` (212 distinct) | Set actor movement speed in tenths | 4,756 |
| `0x59` | `0x05` | 7 | `+2 A` actor: `0x100A071..0x7FFFFFF8` (1,226 distinct)<br>`+6 U` ground flag: `0x0` (540), `0x1` (2,431) | Set actor ground flag | 2,971 |
| `0x59` | `0x06` | 6 | `+2 A` actor or tag: `0x101A035` (1), `0x1032092` (1), `0x1032093` (1), `0x103215C` (4), `0x1032160` (1), `0x10321AC` (2), `0x106E290` (2), `0x1089366` (1), `0x10A421A` (1), `0x10F30DF` (1), `0x10F4100` (1), `0x10F4103` (1), `0x10F4106` (8), `0x7FFFFFF0` (38), `0x7FFFFFF8` (6) | Wait for actor emote action | 69 |
| `0x59` | `0x07` | 4 | `+2 W` background-lighting enable value: no occurrences | Set own background lighting | 0 |
| `0x59` | `0x08` | 8 | `+2 A` actor or tag: `0x10480D9` (1), `0x1048102` (1), `0x1048103` (1), `0x1048104` (1), `0x1048105` (1), `0x1048106` (1), `0x7FFFFFF0` (1)<br>`+6 W` background-lighting enable value: `0x8001` (7) | Set actor background lighting | 7 |
| `0x5A` | Mode byte | By selector | Packed fields in the selector rows | Move to position in3d | 1,682 |
| `0x5A` | `0x00` | 8 | `+2 W` x in thousandths: `0x0..0x84D1` (166 distinct)<br>`+4 W` z in thousandths: `0x1..0x84D2` (173 distinct)<br>`+6 W` y in thousandths: `0x1..0x8308` (163 distinct) | Set 3d destination | 841 |
| `0x5A` | `0x01` | 2 | None | Move toward 3d destination | 841 |
| `0x5B` | — | 15 | `+1 W` resource number: `0x8000..0x8643` (1,092 distinct)<br>`+3 A` caster: `0x1004192..0x7FFFFFF8` (3,002 distinct)<br>`+7 A` target: `0x1004192..0x7FFFFFF8` (3,002 distinct)<br>`+11 D` action tag: `0x787878..0xFFFFFF90` (4,735 distinct) | Load extended scheduler task | 59,979 |
| `0x5C` | Mode byte | By selector | Packed fields in the selector rows | Execute music command | 20,024 |
| `0x5C` | `0x00` | 4 | `+2 W` music track ID: `0x8..0x865C` (633 distinct) | Set music slot 0 track | 8,131 |
| `0x5C` | `0x01` | 4 | `+2 W` music track ID: `0x9..0x865C` (633 distinct) | Set music slot 1 track | 8,126 |
| `0x5C` | `0x02` | 4 | `+2 W` music track ID: `0xA..0x84E5` (288 distinct) | Set music slot 2 track | 1,540 |
| `0x5C` | `0x03` | 4 | `+2 W` music track ID: `0xB..0x84E5` (293 distinct) | Set music slot 3 track | 1,539 |
| `0x5C` | `0x04` | 4 | `+2 W` music track ID: no occurrences | Set music slot 4 track | 0 |
| `0x5C` | `0x05` | 4 | `+2 W` music track ID: no occurrences | Set music slot 5 track | 0 |
| `0x5C` | `0x06` | 4 | `+2 W` music track ID: `0x3` (10), `0x80B5` (10) | Set music slot 6 track | 20 |
| `0x5C` | `0x07` | 4 | `+2 W` music track ID: no occurrences | Set music slot 7 track | 0 |
| `0x5C` | `0x80` | 6 | `+2 W` music track ID: `0x8008..0x826E` (24 distinct)<br>`+4 W` slot volume, 0 to 255: `0x8002..0x823A` (17 distinct) | Set music slot 0 track and volume | 54 |
| `0x5C` | `0x81` | 6 | `+2 W` music track ID: `0x8008..0x826E` (24 distinct)<br>`+4 W` slot volume, 0 to 255: `0x8002..0x823A` (17 distinct) | Set music slot 1 track and volume | 54 |
| `0x5C` | `0x82` | 6 | `+2 W` music track ID: `0x8008` (10), `0x8028` (20), `0x806C` (2), `0x80A5` (1)<br>`+4 W` slot volume, 0 to 255: `0x8029` (30), `0x806D` (3) | Set music slot 2 track and volume | 33 |
| `0x5C` | `0x83` | 6 | `+2 W` music track ID: `0x8008` (10), `0x8028` (20), `0x806C` (2), `0x80A5` (1)<br>`+4 W` slot volume, 0 to 255: `0x8029` (30), `0x806D` (3) | Set music slot 3 track and volume | 33 |
| `0x5C` | `0x84` | 6 | `+2 W` music track ID: no occurrences<br>`+4 W` slot volume, 0 to 255: no occurrences | Set music slot 4 track and volume | 0 |
| `0x5C` | `0x85` | 6 | `+2 W` music track ID: no occurrences<br>`+4 W` slot volume, 0 to 255: no occurrences | Set music slot 5 track and volume | 0 |
| `0x5C` | `0x86` | 6 | `+2 W` music track ID: no occurrences<br>`+4 W` slot volume, 0 to 255: no occurrences | Set music slot 6 track and volume | 0 |
| `0x5C` | `0x87` | 6 | `+2 W` music track ID: no occurrences<br>`+4 W` slot volume, 0 to 255: no occurrences | Set music slot 7 track and volume | 0 |
| `0x5C` | `0xA0` | 6 | `+2 W` music volume: `0x8000..0x82F7` (36 distinct)<br>`+4 W` transition duration: `0x8000..0x8445` (78 distinct) | Change music volume | 243 |
| `0x5C` | `0xA1` | 6 | `+2 W` music volume: `0x8000..0x82F7` (36 distinct)<br>`+4 W` transition duration: `0x8001..0x8476` (85 distinct) | Change music volume | 243 |
| `0x5C` | `0xB0` | 4 | `+2 V` destination: `0x2` (4) | Store music playback state | 4 |
| `0x5C` | `0xB1` | 2 | None | Resume configured music if stopped | 4 |
| `0x5D` | — | 5 | `+1 W` volume: `0x0..0x82C4` (203 distinct)<br>`+3 W` duration: `0x5..0x8678` (304 distinct) | Apply music volume | 6,989 |
| `0x5E` | — | 5 | `+1 D` motion tag: `0x30303030` (25), `0x30316469` (21), `0x30317461` (1), `0x3032616D` (1), `0x3064696B` (1), `0x3069746F` (1), `0x306B6C77` (1), `0x306B7261` (2), `0x306C6469` (3,300), `0x306C7431` (19), `0x306C7462` (5), `0x30746664` (23), `0x30797263` (1), `0x31316469` (1), `0x316C6469` (2), `0x64616564` (1), `0x656C6469` (4), `0xFFFFFFB2` (3) | Set event entity idle motion | 3,412 |
| `0x5F` | Mode byte | By selector | Packed fields in the selector rows | Run actor resource command | 7,235 |
| `0x5F` | `0x00` | 2 | None | Enable ordinary scheduler | 15 |
| `0x5F` | `0x01` | 2 | None | Suppress ordinary scheduler | 18 |
| `0x5F` | `0x02` | 6 | `+2 A` actor: `0x100E030` (1), `0x1024089` (1), `0x107E207` (1), `0x10B0235` (5), `0x10B629D` (10), `0x11010B0` (11), `0x1102188` (5), `0x110520C` (9), `0x110B18B` (20), `0x110E31E` (4), `0x11111D9` (6), `0x11150C4` (61), `0x11150C5` (1), `0x1119034` (6), `0x111A00F` (7), `0x111C024` (1), `0x11212DE` (3), `0x1123305` (11), `0x11250AB` (41) | Wait for resources and release list | 204 |
| `0x5F` | `0x03` | 16 | `+2 W` motion number: `0x8000..0x8569` (544 distinct)<br>`+4 A` caster: `0x100E030..0x7FFFFFF8` (205 distinct)<br>`+8 A` target: `0x100E030..0x7FFFFFF8` (205 distinct)<br>`+12 D` action tag: `0x30303030..0xFEFEFE00` (1,168 distinct) | Load event motion and start action | 3,973 |
| `0x5F` | `0x04` | 16 | `+2 W` motion number: `0x1..0x8394` (203 distinct)<br>`+4 A` caster: `0x10B0232..0x7FFFFFF8` (76 distinct)<br>`+8 A` target: `0x10B0232..0x7FFFFFF8` (76 distinct)<br>`+12 D` action tag: `0x30617266` (8), `0x30626F74` (8), `0x30646562` (1), `0x30646E68` (8), `0x30646E77` (1), `0x30656869` (8), `0x3067616D` (26), `0x30696164` (1), `0x30697274` (8), `0x306B616B` (8), `0x306B6567` (8), `0x306E7562` (8), `0x306F6C73` (16), `0x306F7973` (8), `0x30756B75` (24), `0x30757966` (140), `0x30766168` (8), `0x307A696B` (114), `0x31617266` (8), `0x316B616B` (8), `0x316E7562` (8), `0x316F6C73` (16), `0x316F7973` (8), `0x31756B75` (8), `0x317A696B` (58), `0x32756B75` (8), `0x327A696B` (50), `0x6C6E7562` (8), `0x6C7A696B` (58), `0x6D7A696B` (90), `0x78787878` (48) | Load tpc motion and start action | 779 |
| `0x5F` | `0x05` | 18 | `+2 W` motion number: `0x8000..0x8577` (184 distinct)<br>`+4 A` caster: `0x100E027..0x7FFFFFF8` (107 distinct)<br>`+8 A` target: `0x100E027..0x7FFFFFF8` (107 distinct)<br>`+12 D` action tag: `0x30306261..0x61777566` (223 distinct)<br>`+16 W` timer duration: `0x1002..0x858F` (178 distinct) | Load event motion and timed action | 760 |
| `0x5F` | `0x06` | 18 | `+2 W` motion number: `0x8000..0x80AC` (54 distinct)<br>`+4 A` caster: `0x10ED02F` (1), `0x1100091` (5), `0x1100146` (2), `0x110107E` (1), `0x110108D` (4), `0x11010EA` (4), `0x1122018` (8), `0x7FFFFFF8` (342)<br>`+8 A` target: `0x10ED02F` (1), `0x1100091` (5), `0x1100146` (2), `0x110107E` (1), `0x110108D` (4), `0x11010EA` (4), `0x1122018` (8), `0x7FFFFFF8` (342)<br>`+12 D` action tag: `0x30306B6C` (4), `0x30616C74` (10), `0x3061796B` (1), `0x30626C74` (7), `0x30636C74` (1), `0x30646C74` (2), `0x30647473` (1), `0x30657275` (1), `0x30676961` (1), `0x30676E61` (1), `0x30696F70` (1), `0x306B6874` (1), `0x306B6962` (1), `0x306B6C74` (65), `0x306C746E` (1), `0x306C7475` (2), `0x306E6574` (2), `0x306E6F6D` (5), `0x306F6473` (1), `0x306F726F` (2), `0x30726661` (1), `0x30726B67` (4), `0x30736170` (25), `0x30736173` (1), `0x30736964` (4), `0x30736F70` (3), `0x30746C73` (1), `0x30746E70` (9), `0x30766177` (1), `0x30777761` (1), `0x30797263` (5), `0x307A726F` (1), `0x31616C74` (13), `0x31626874` (1), `0x31626C74` (8), `0x31636C74` (1), `0x31646173` (4), `0x31646C74` (2), `0x31647473` (1), `0x31676961` (1), `0x316B6874` (23), `0x316B6962` (1), `0x316B6C74` (63), `0x316C746E` (1), `0x316C7475` (2), `0x316E6574` (5), `0x316F6473` (1), `0x316F726F` (2), `0x31726661` (1), `0x31726B67` (2), `0x31736173` (1), `0x31746E70` (9), `0x31797263` (5), `0x32616C74` (10), `0x32626874` (1), `0x32626C74` (1), `0x326B6874` (20), `0x326B6C74` (14), `0x32757966` (8)<br>`+16 W` timer duration: `0x1002..0x812C` (52 distinct) | Load tpc motion and timed action | 367 |
| `0x5F` | `0x07` | 14 | `+2 A` caster: `0x100E027..0x7FFFFFF8` (112 distinct)<br>`+6 A` target: `0x100E027..0x7FFFFFF8` (112 distinct)<br>`+10 D` action tag: `0x30306261..0x61777566` (256 distinct) | Wait for timer task | 1,119 |
| `0x60` | Mode byte | By selector | Packed fields in the selector rows | Process entity flag and room action | 77 |
| `0x60` | `0x00` | 4 | `+2 I` unused: no occurrences | Opcode 0x60/00 clears map-scheduler suppression and advances four bytes. The trailing word is skipped. | 0 |
| `0x60` | `0x01` | 4 | `+2 I` unused: no occurrences | Opcode 0x60/01 sets map-scheduler suppression and advances four bytes. The trailing word is skipped. | 0 |
| `0x60` | `0x02` | 6 | `+2 D` room action tag: `0x656D70` (1), `0x30303073` (5), `0x31303073` (1), `0x31617473` (4), `0x32303073` (2), `0x666F3064` (2), `0x6E6F3064` (6), `0x6E6F3069` (14), `0x6E6F3169` (14), `0x6E6F3269` (14), `0x6E6F3369` (14) | Start room action by tag | 77 |
| `0x61` | — | 2 | `+1 U` mode or flag: `0x0` (228), `0x1` (122) | Set own footstep sound flag | 350 |
| `0x62` | — | 17 | `+1 W` resource number: `0x8000..0x825E` (155 distinct)<br>`+3 A` caster: `0x1006075..0x7FFFFFF8` (377 distinct)<br>`+7 A` target: `0x1006075..0x7FFFFFF8` (336 distinct)<br>`+11 D` action tag: `0x3065696B` (3), `0x30677274` (5), `0x31303073` (2), `0x31306773` (29), `0x31306D73` (7), `0x31307273` (1), `0x31336D73` (2), `0x31617A73` (3), `0x3169616D` (10), `0x316D7473` (9), `0x316E6F6B` (342), `0x32303073` (2), `0x32306D73` (5), `0x32307273` (1), `0x32336D73` (3), `0x32616D73` (4), `0x326D7473` (3), `0x326E6F6B` (2), `0x33306D73` (5), `0x33616D73` (1), `0x336D7473` (3), `0x336E6F6B` (2), `0x34306D73` (5), `0x617A6F72` (1), `0x617A7473` (4), `0x646E6573` (29), `0x656E6F6B` (462), `0x6E69616D` (2,297), `0x6E6F7473` (5), `0x706F7473` (3), `0x72617473` (5), `0x73616D73` (2), `0x74736867` (1), `0x74736871` (3), `0x7478656E` (3), `0x75626179` (2), `0x75726564` (36), `0xFEFEFE00` (77)<br>`+15 W` start frame: `0x8000..0x8077` (34 distinct) | Start event scheduler from first bank | 3,379 |
| `0x63` | — | 3 | `+1 W` emote: no occurrences | Play target entity emote | 0 |
| `0x64` | — | 11 | `+1 V` destination: `0x0` (3), `0x5` (301), `0x8` (22), `0x15` (1), `0x25` (1)<br>`+3 W` x0: `0x1` (3), `0x5` (22), `0x6` (1), `0x9` (300), `0x16` (1), `0x26` (1)<br>`+5 W` y0: `0x2` (3), `0x6` (22), `0x8` (1), `0xB` (300), `0x18` (1), `0x28` (1)<br>`+7 W` x1: `0x2` (22), `0x6` (300), `0x8000` (3), `0x8015` (1), `0x8025` (1), `0x802C` (1)<br>`+9 W` y1: `0x3` (22), `0x8` (300), `0x8001` (3), `0x8016` (1), `0x8026` (1), `0x802D` (1) | Store integer distance between two 2d points | 328 |
| `0x65` | — | 11 | `+1 V` destination: `0x0` (1), `0x1` (24)<br>`+3 A` actor0: `0x10E616D` (8), `0x10EA0C9` (8), `0x10F1114` (8), `0x7FFFFFF8` (1)<br>`+7 A` actor1: `0x10E616F` (8), `0x10EA0CB` (8), `0x10F1116` (8), `0x7FFFFFF0` (1) | Store actor distance in thousandths | 25 |
| `0x66` | — | 15 | `+1 W` resource number: `0x0..0x876B` (683 distinct)<br>`+3 A` caster: `0x10080EA..0x7FFFFFF8` (1,672 distinct)<br>`+7 A` target: `0x10080EA..0x7FFFFFF8` (1,672 distinct)<br>`+11 D` action tag: `0x6C6469..0xFEFEFE00` (444 distinct) | Load extended scheduler task | 37,161 |
| `0x67` | — | 5 | `+1 W` horizontal: `0x8000..0x83B5` (57 distinct)<br>`+3 W` vertical: `0x8001..0x83B6` (49 distinct) | Preset event message windows | 152 |
| `0x68` | — | 1 | None | Reset event message windows | 80 |
| `0x69` | — | 4 | `+1 U` mute byte: `0x0` (159), `0x1` (136)<br>`+2 W` group mask: `0x8000..0x8253` (66 distinct) | Mute or unmute selected sound groups | 295 |
| `0x6A` | — | 7 | `+1 W` volume: `0x8000..0x8471` (110 distinct)<br>`+3 W` duration: `0x8000..0x821D` (82 distinct)<br>`+5 W` group mask: `0x8000..0x8472` (73 distinct) | Apply sound group volume transitions | 586 |
| `0x6B` | — | 9 | `+1 D` motion tag: `0x306C64` (1), `0x30316469` (25), `0x30617475` (1), `0x30646C61` (1), `0x30646C69` (2), `0x30696863` (56), `0x306B6469` (1), `0x306C6469` (4,627), `0x306C6964` (1), `0x306C7431` (8), `0x306C7462` (7), `0x30746664` (50), `0x30756F73` (1), `0x316C6469` (9), `0x6F004449` (1)<br>`+5 A` actor: `0x1004192..0x7FFFFFF8` (1,646 distinct) | Set actor ref idle motion | 4,791 |
| `0x6C` | — | 9 | `+1 A` actor: `0x1004191..0x7FFFFFF8` (1,562 distinct)<br>`+5 W` alpha: `0x8000..0x8577` (272 distinct)<br>`+7 W` frames: `0x1002..0x839A` (130 distinct) | Fade actor alpha | 18,007 |
| `0x6D` | — | 7 | `+1 Z` unused: no occurrences | Opcode 0x6D advances seven bytes without reading the six operand bytes. | 0 |
| `0x6E` | — | 7 | `+1 A` actor: `0x1004192..0x7FFFFFF8` (1,450 distinct)<br>`+5 W` motion: `0x1..0x86EF` (582 distinct) | Apply actor motion | 14,592 |
| `0x6F` | — | 1 | None | Wait 16 frame units | 37,407 |
| `0x70` | — | 1 | None | Cancel entity turn when ready | 9,672 |
| `0x71` | Mode byte | By selector | Packed fields in the selector rows | Input prompt | 5,912 |
| `0x71` | `0x00` | 2 | None | Open password entry | 19 |
| `0x71` | `0x01` | 2 | None | Wait for typed password, then send it to the server | 25 |
| `0x71` | `0x02` | 2 | None | Wait for the server password reply | 19 |
| `0x71` | `0x03` | 4 | `+2 V` destination: `0x1002` (5) | Store password rejection flag | 5 |
| `0x71` | `0x10` | 4 | `+2 W` numeric input mode minus 1: `0x8000..0x803F` (24 distinct) | Open numeric input | 786 |
| `0x71` | `0x11` | 4 | `+2 V` destination: `0x0..0x171F` (24 distinct) | Store numeric input | 786 |
| `0x71` | `0x12` | 6 | `+2 W` numeric input mode minus 1: `0x8000..0x8067` (18 distinct)<br>`+4 W` maximum input bytes: `0x13..0x8067` (35 distinct) | Open length-limited numeric input | 2,076 |
| `0x71` | `0x13` | 4 | `+2 V` destination: `0x0..0x1719` (27 distinct) | Store numeric input | 2,076 |
| `0x71` | `0x20` | 16 | `+2 W` tabula item ID: `0xB` (9), `0xC` (2), `0x1002` (21)<br>`+4 W` tabula header and entry mask: `0x2` (9), `0x1003` (21), `0x8000` (2)<br>`+6 W` tabula entry indexes 0: `0x3` (9), `0x1004` (21), `0x8000` (2)<br>`+8 W` tabula entry indexes 1: `0x4` (9), `0x1005` (21), `0x8000` (2)<br>`+10 W` tabula entry indexes 2: `0x5` (9), `0x1006` (21), `0x8000` (2)<br>`+12 W` tabula indexes and planes: `0x6` (9), `0x1007` (21), `0x8000` (2)<br>`+14 W` tabula planes: `0x7` (9), `0x1008` (21), `0x8000` (2) | Open private-dungeon tabula placement menu | 32 |
| `0x71` | `0x21` | 2 | None | Send changed tabula placement when required, then close its menu | 41 |
| `0x71` | `0x30` | 4 | `+2 W` text input mode minus 3: `0x8000` (1), `0x8003` (3) | Open text input | 4 |
| `0x71` | `0x31` | 4 | `+2 S` work string: `0x0` (8), `0x3` (2), `0x10` (1), `0x12` (4) | Store entered string | 15 |
| `0x71` | `0x32` | 6 | `+2 W` text input mode minus 3: `0x8000` (6), `0x801A` (1), `0x801B` (1), `0x801C` (2), `0x801D` (1)<br>`+4 W` maximum input bytes: `0x8002` (2), `0x8005` (1), `0x8016` (1), `0x8026` (1), `0x8031` (6) | Open length-limited text input | 11 |
| `0x71` | `0x40` | 4 | `+2 W` linkshell item-window argument: `0x20` (6) | Open linkshell choice | 6 |
| `0x71` | `0x41` | 8 | `+2 V` selected record index destination: `0x1E` (6)<br>`+4 V` entry ID destination: `0x1F` (6)<br>`+6 V` packed recruitment data destination: `0x21` (6) | Store linkshell choice fields | 6 |
| `0x71` | `0x50` | 4 | `+2 W` event-text ID: `0x8004` (1) | Open event-text display | 1 |
| `0x71` | `0x51` | 2 | None | Close event-text display | 1 |
| `0x71` | `0x52` | 4 | `+2 W` scroll duration in seconds: `0x0` (1) | Set scroll duration in seconds | 1 |
| `0x71` | `0x53` | 2 | None | Wait for text scrolling | 1 |
| `0x71` | `0x54` | 10 | `+2 W` left as percent of window width: `0x8008` (1)<br>`+4 W` top as percent of window height: `0x8008` (1)<br>`+6 W` right as percent of window width: `0x8008` (1)<br>`+8 W` bottom as percent of window height: `0x8008` (1) | Set text-display rectangle in percent | 1 |
| `0x71` | `0x55` | 4 | `+2 W` packed text diffuse colour: no occurrences | Set text diffuse colour | 0 |
| `0x72` | Mode byte | By selector | Packed fields in the selector rows | Get weather | 1,398 |
| `0x72` | `0x00` | 4 | `+2 W` weather region selector; 100 or more selects extended data: `0x1` (3), `0x2` (48), `0x4` (3), `0x11` (645) | Request weather group | 699 |
| `0x72` | `0x01` | 6 | `+2 W` weather region selector: `0x1` (3), `0x2` (48), `0x4` (3), `0x11` (645)<br>`+4 W` weather entry index modulo 2160: `0x0` (3), `0x1` (48), `0x3` (3), `0x10` (645) | Read weather entry into zone slots 2, 3, 4 | 699 |
| `0x73` | — | 11 | `+1 W` action number: `0x1..0x8414` (211 distinct)<br>`+3 A` caster: `0x100217D..0x7FFFFFF8` (335 distinct)<br>`+7 A` target: `0x100419F..0x7FFFFFF8` (247 distinct) | Schedule magic cast for actors | 3,213 |
| `0x74` | — | 2 | `+1 U` suppress byte: no occurrences | Set own magic-scheduler suppression flag | 0 |
| `0x75` | Mode byte | By selector | Packed fields in the selector rows | Set sub map | 2,863 |
| `0x75` | `0x00` | 4 | `+2 W` room number: `0x1006..0x8488` (222 distinct) | Select room | 1,415 |
| `0x75` | `0x01` | 2 | None | Wait step | 1,415 |
| `0x75` | `0x02` | 2 | None | Send submap change using preceding instruction operands | 33 |
| `0x76` | — | 5 | `+1 A` actor or tag: `0x1002155..0x7FFFFFF8` (2,081 distinct) | Wait for entity turn to complete | 13,843 |
| `0x77` | — | 5 | `+1 W` hour or 255: `0x7..0x8511` (265 distinct)<br>`+3 W` weather or 255: `0x0..0x8522` (159 distinct) | Override event time and weather | 1,935 |
| `0x78` | — | 1 | None | Restore event time and weather | 1,649 |
| `0x79` | Mode byte | By selector | Packed fields in the selector rows | Turn actor | 14,771 |
| `0x79` | `0x00` | 10 | `+2 A` looking actor: `0x1002156..0x7FFFFFF8` (2,197 distinct)<br>`+6 A` look-at target actor: `0x1002159..0x7FFFFFF8` (2,586 distinct) | Look at actor point 6 | 14,525 |
| `0x79` | `0x01` | 12 | `+2 A` looking actor: `0x10F7060` (1), `0x11000EE` (2), `0x1119020` (1), `0x7FFFFFF0` (5)<br>`+6 A` look-at target actor: `0x105E302` (1), `0x10E900C` (2), `0x11000EE` (2), `0x1119028` (1), `0x7FFFFFF0` (3)<br>`+10 W` target attachment point number: `0x8006` (2), `0x801B` (1), `0x8020` (2), `0x8039` (1), `0x803D` (2), `0x8089` (1) | Look at scripted attachment point | 9 |
| `0x79` | `0x02` | 10 | `+2 A` actor or tag: `0x1024083..0x7FFFFFF8` (99 distinct)<br>`+6 W` attachment z angle in 1/4096 turns; negated for rotation: `0x8000..0x8563` (88 distinct)<br>`+8 W` attachment y angle in 1/4096 turns: `0x28..0x845E` (82 distinct) | Set attachment z and y angles | 237 |
| `0x7A` | Mode byte | By selector | Packed fields in the selector rows | Process request stack command | 3,313 |
| `0x7A` | `0x00` | 6 | `+2 A` actor or tag: `0x100D097..0x7FFFFFF0` (1,285 distinct) | Cancel actor requests | 3,207 |
| `0x7A` | `0x01` | 7 | `+2 A` actor or tag: no occurrences<br>`+6 U` request tag: no occurrences | Cancel actor request tag | 0 |
| `0x7A` | `0x02` | 6 | `+2 A` actor or tag: `0x10F119C` (2), `0x10F119D` (2), `0x10F119E` (2), `0x10F119F` (2), `0x10F11A0` (2), `0x7FFFFFF0` (50) | Share actor event work | 60 |
| `0x7A` | `0x03` | 2 | None | Stop sharing event work | 10 |
| `0x7A` | `0x04` | 8 | `+2 U` priority: `0x80` (23)<br>`+3 A` actor: `0x1032271` (2), `0x10E615A` (2), `0x10E8093` (2), `0x10EA0C1` (2), `0x10EB0B5` (2), `0x10EF0C0` (2), `0x10F10FF` (2), `0x10F40F7` (2), `0x10F50E3` (1), `0x10F5107` (2), `0x1100183` (2), `0x110112C` (2)<br>`+7 U` tag: `0x2` (22), `0x8` (1) | Queue actor request data | 23 |
| `0x7A` | `0x05` | 6 | `+2 A` actor or tag: `0x1032271` (1), `0x10E615A` (1), `0x10E8093` (1), `0x10EA0C1` (1), `0x10EB0B5` (1), `0x10EF0C0` (1), `0x10F10FF` (1), `0x10F40F7` (1), `0x10F50E3` (1), `0x10F5107` (1), `0x1100183` (1), `0x110112C` (1), `0x7FFFFFF8` (1) | Release actor request | 13 |
| `0x7B` | — | 5 | `+1 A` actor or tag: `0x1002156..0x7FFFFFF8` (2,441 distinct) | End actor look-at link | 10,865 |
| `0x7C` | — | 6 | `+1 U` mouth animation byte: `0x0` (2,890), `0x1` (2,406)<br>`+2 A` actor: `0x1002156..0x7FFFFFF8` (818 distinct) | Set actor mouth-animation flag | 5,296 |
| `0x7D` | — | 3 | `+1 W` resource offset from 5112: `0x8000..0x82B8` (61 distinct) | Load start local player scheduler | 83 |
| `0x7E` | Mode byte | By selector | Packed fields in the selector rows | Update chocobo mount state | 933 |
| `0x7E` | `0x00` | 6 | `+2 A` actor: `0x7FFFFFF8` (3) | Clear actor event status | 3 |
| `0x7E` | `0x01` | 6 | `+2 A` actor: `0x106628C` (1), `0x106628D` (1), `0x106C241` (1), `0x106C242` (1), `0x107526C` (1), `0x107526D` (1), `0x7FFFFFF0` (15), `0x7FFFFFF8` (9) | Set actor event status 5 and chocobo index 1 | 30 |
| `0x7E` | `0x02` | 6 | `+2 A` actor: `0x106628C` (1), `0x106628D` (1), `0x106C241` (1), `0x106C242` (1), `0x107526C` (1), `0x107526D` (1), `0x7FFFFFF0` (18), `0x7FFFFFF8` (12) | Wait for mount resources | 36 |
| `0x7E` | `0x03` | 16 | `+2 A` actor: `0x7FFFFFF8` (47)<br>`+6 W` race ID minus 32: `0x2` (37), `0x1002` (9), `0x8000` (1)<br>`+8 W` body: `0x8000` (32), `0x8001` (2), `0x8002` (12), `0x8010` (1)<br>`+10 W` head: `0x3` (37), `0x1003` (9), `0x8010` (1)<br>`+12 W` feet: `0x4` (37), `0x1004` (9), `0x8010` (1)<br>`+14 W` hands: `0x5` (37), `0x1005` (9), `0x8010` (1) | Set mount appearance | 47 |
| `0x7E` | `0x04` | 6 | `+2 A` actor: `0x105025C` (1), `0x105025D` (1), `0x10502AE` (1), `0x10502D4` (1), `0x10502D5` (1), `0x10502D6` (1), `0x1054398` (1), `0x10543CB` (1), `0x105832C` (2), `0x105832D` (2), `0x105832E` (2), `0x105832F` (2), `0x1058330` (2), `0x1058375` (1), `0x1058379` (1), `0x105837D` (1), `0x1058389` (1), `0x10583A1` (1), `0x10583A2` (1), `0x10583A3` (1), `0x105E218` (1), `0x105E21D` (1), `0x105E21E` (1), `0x105E21F` (1), `0x105E220` (1), `0x105E221` (1), `0x105E222` (1), `0x105E223` (1), `0x105E224` (1), `0x105E225` (1), `0x105E226` (1), `0x105E227` (1), `0x105E228` (1), `0x10602F8` (1), `0x10622F1` (1), `0x106925E` (1), `0x1069268` (1), `0x1069269` (2), `0x106926A` (2), `0x106926B` (1), `0x106926C` (2), `0x106926D` (2), `0x106926E` (2), `0x1069271` (1), `0x10892A0` (1), `0x10892A1` (1), `0x10892CB` (1), `0x10892CC` (1), `0x10892CD` (1), `0x10892CF` (1), `0x10892D0` (1), `0x10892D1` (1), `0x10892D4` (1), `0x10892D8` (1), `0x7FFFFFF8` (192) | Clear chocobo state | 256 |
| `0x7E` | `0x05` | 6 | `+2 A` actor: `0x1054398` (1), `0x10543CB` (1), `0x105832C` (3), `0x105832D` (2), `0x105832E` (2), `0x105832F` (2), `0x1058330` (2), `0x1058375` (1), `0x1058379` (1), `0x105837D` (1), `0x1058389` (1), `0x10583A1` (1), `0x10583A2` (1), `0x10583A3` (1), `0x105E21D` (34), `0x105E21E` (34), `0x105E220` (1), `0x105E221` (1), `0x105E222` (1), `0x105E223` (8), `0x105E224` (1), `0x105E225` (34), `0x105E226` (34), `0x105E227` (34), `0x105E228` (1), `0x10622F1` (1), `0x106925E` (1), `0x1069268` (1), `0x1069269` (2), `0x106926A` (2), `0x106926B` (1), `0x106926C` (2), `0x106926D` (2), `0x106926E` (2), `0x106926F` (1), `0x1069270` (1), `0x1069271` (2), `0x10892A0` (1), `0x10892A1` (1), `0x10892CB` (1), `0x10892CC` (1), `0x10892CD` (1), `0x10892CF` (1), `0x10892D0` (1), `0x10892D1` (1), `0x10892D4` (1), `0x10892D8` (1), `0x7FFFFFF8` (114) | Clear actor event status | 345 |
| `0x7E` | `0x06` | 18 | `+2 A` actor: `0x105025C` (1), `0x105025D` (1), `0x10502AE` (1), `0x10502D4` (1), `0x10502D5` (1), `0x10502D6` (1), `0x1054398` (1), `0x10543CB` (1), `0x105832C` (2), `0x105832D` (2), `0x105832E` (2), `0x105832F` (2), `0x1058330` (2), `0x1058375` (1), `0x1058379` (1), `0x105837D` (1), `0x1058389` (1), `0x10583A1` (1), `0x10583A2` (1), `0x10583A3` (1), `0x105E218` (1), `0x105E21D` (1), `0x105E21E` (1), `0x105E21F` (1), `0x105E220` (1), `0x105E221` (1), `0x105E222` (1), `0x105E223` (1), `0x105E224` (1), `0x105E225` (1), `0x105E226` (1), `0x105E227` (1), `0x105E228` (1), `0x10602F8` (1), `0x10622F1` (1), `0x106925E` (1), `0x1069268` (1), `0x1069269` (2), `0x106926A` (2), `0x106926B` (1), `0x106926C` (2), `0x106926D` (2), `0x106926E` (2), `0x1069271` (1), `0x10892A0` (1), `0x10892A1` (1), `0x10892CB` (1), `0x10892CC` (1), `0x10892CD` (1), `0x10892CF` (1), `0x10892D0` (1), `0x10892D1` (1), `0x10892D4` (1), `0x10892D8` (1), `0x7FFFFFF8` (145)<br>`+6 W` race ID minus 32: `0x8000..0x812C` (30 distinct)<br>`+8 W` body: `0x8000..0x8041` (19 distinct)<br>`+10 W` head: `0x8000..0x805C` (20 distinct)<br>`+12 W` feet: `0x8000..0x805C` (21 distinct)<br>`+14 W` hands: `0x8000..0x805C` (21 distinct)<br>`+16 W` legs: `0x8000..0x8084` (22 distinct) | Set mount appearance with legs | 209 |
| `0x7E` | `0x07` | 8 | `+2 A` actor: `0x7FFFFFF0` (3), `0x7FFFFFF8` (3)<br>`+6 W` mount number minus one: `0x8004` (1), `0x8007` (2), `0x800D` (1), `0x801C` (1), `0x80C3` (1) | Set mount id from value plus one | 6 |
| `0x7E` | `0x08` | 6 | `+2 A` actor: `0x7FFFFFF0` (1) | Clear mount id | 1 |
| `0x7F` | — | 1 | None | Wait for dialog selection | 2 |
| `0x80` | — | 5 | `+1 A` actor or tag: `0x1002156..0x7FFFFFF8` (7,565 distinct) | Wait for entity action resources | 28,491 |
| `0x81` | — | 6 | `+1 U` blinking byte: `0x0` (3,313), `0x1` (2,027)<br>`+2 A` actor: `0x1004192..0x7FFFFFF8` (786 distinct) | Set entity blinking | 5,340 |
| `0x82` | — | 7 | `+1 D` rectangle tag: `0x306F3665` (1), `0x30733665` (1), `0x30743665` (1), `0x307A3365` (1), `0x316F3665` (1), `0x31733665` (1), `0x31743665` (1), `0x317A3365` (1), `0x77355F72` (1)<br>`+5 P` miss target: `0x63` (1), `0x78` (1), `0x89` (1), `0xB5` (1), `0x1D7` (1), `0x23E2` (1), `0x23EE` (1), `0x2490` (1), `0x249C` (1) | Branch unless event entity hits range rect | 9 |
| `0x83` | — | 3 | `+1 V` destination: `0x0..0x171E` (28 distinct) | Store server clock in seconds | 286 |
| `0x84` | — | 1 | None | Mark event entity model dirty | 133 |
| `0x85` | — | 1 | None | Open myroom menu from event | 0 |
| `0x86` | — | 6 | `+1 U` suppression byte: `0x0` (128), `0x1` (83)<br>`+2 A` actor: `0x1020090` (1), `0x1020091` (1), `0x1020092` (1), `0x1020093` (1), `0x103220E` (2), `0x106826C` (2), `0x1094025` (1), `0x10C00E6` (2), `0x10E601E` (1), `0x10E6020` (6), `0x10E607B` (1), `0x10E7002` (1), `0x10E7004` (1), `0x10E700F` (2), `0x10E804C` (2), `0x10E804D` (2), `0x10ED074` (1), `0x10F303F` (1), `0x10F5004` (3), `0x1100118` (1), `0x7FFFFFF0` (1), `0x7FFFFFF8` (177) | Set entity turn reaction suppressed | 211 |
| `0x87` | Mode byte | By selector | Packed fields in the selector rows | Begin world pass purchase | 12 |
| `0x87` | `0x00` | 2 | None | Request world-pass price | 3 |
| `0x87` | `0x01` | 2 | None | Wait for world-pass response | 6 |
| `0x87` | `0x02` | 2 | None | Request world-pass purchase | 3 |
| `0x88` | Mode byte | By selector | Packed fields in the selector rows | Request or buy a friend pass | 12 |
| `0x88` | `0x00` | 2 | None | Request friend-pass price | 3 |
| `0x88` | `0x01` | 2 | None | Wait for friend-pass response | 6 |
| `0x88` | `0x02` | 2 | None | Request friend-pass purchase | 3 |
| `0x89` | — | 3 | `+1 W` zone: `0x0..0x8581` (168 distinct) | Show map zone | 909 |
| `0x8A` | — | 1 | None | Close map window | 1,317 |
| `0x8B` | — | 25 | `+1 W` zone: `0x1004..0x81F2` (65 distinct)<br>`+3 W` entry: `0x0..0x8081` (50 distinct)<br>`+5 W` x: `0x1..0x81F3` (201 distinct)<br>`+7 W` z: `0x2..0x81F4` (198 distinct)<br>`+9 L` label: 247 distinct byte strings | Set map marker | 1,092 |
| `0x8C` | Mode byte | By selector | Packed fields in the selector rows | Send recipe | 196 |
| `0x8C` | `0x00` | 8 | `+2 W` craft skill ID: `0x1008` (30)<br>`+4 W` craft level: `0x1003` (30)<br>`+6 W` item ID: `0x1004` (30) | Request recipe by skill, level, item | 30 |
| `0x8C` | `0x01` | 2 | None | Wait for recipe reply | 95 |
| `0x8C` | `0x02` | 12 | `+2 W` craft skill ID: `0x1` (1), `0x3` (27), `0x4` (3)<br>`+4 W` craft level: `0x3` (1), `0x4` (6), `0x5` (24)<br>`+6 W` packet mode detail: `0x2` (1), `0x4` (21), `0x5` (6), `0x6` (3)<br>`+8 W` packet mode payload: `0x4` (1), `0x6` (21), `0x7` (6), `0x8` (3)<br>`+10 W` packet mode operand: `0x5` (1), `0x7` (21), `0x8` (6), `0x9` (3) | Request recipe with five fields | 31 |
| `0x8C` | `0x03` | 10 | `+2 W` craft skill ID: `0x1` (1), `0x3` (27), `0x4` (3)<br>`+4 W` craft level: `0x3` (1), `0x4` (6), `0x5` (24)<br>`+6 W` packet mode detail: `0x2` (1), `0x4` (21), `0x5` (6), `0x6` (3)<br>`+8 W` packet mode option: `0x6` (7), `0x7` (3), `0x8` (21) | Request recipe mode 3 | 31 |
| `0x8C` | `0x04` | 10 | `+2 W` craft skill ID: `0xD` (3)<br>`+4 W` craft level: `0x3` (3)<br>`+6 W` packet mode detail: `0x4` (3)<br>`+8 W` packet mode option: `0xE` (3) | Request recipe mode 4 | 3 |
| `0x8C` | `0x05` | 14 | `+2 W` packet mode payload: `0x3` (6)<br>`+4 W` craft skill ID: `0xD` (6)<br>`+6 W` craft level: `0x4` (6)<br>`+8 W` packet mode detail: `0xC` (6)<br>`+10 W` packet mode option: `0xE` (6)<br>`+12 W` item ID: `0x1040` (3), `0x8000` (3) | Send recipe mode 5 | 6 |
| `0x8D` | — | 5 | `+1 W` zone: `0x13..0x80FE` (37 distinct)<br>`+3 W` cell: `0x0..0x8017` (15 distinct) | Open map with properties | 554 |
| `0x8E` | — | 1 | None | Open door keeping collision | 21 |
| `0x8F` | — | 1 | None | Close door enabling collision | 20 |
| `0x90` | — | 1 | None | Hide and mark entity for removal | 21 |
| `0x91` | — | 3 | `+1 W` speed divided by 10: `0x8001` (1) | Set base movement speed to value * 10 | 1 |
| `0x92` | — | 6 | `+1 U` hide-name byte: `0x0` (649), `0x1` (19,480)<br>`+2 A` actor: `0x1002155..0x7FFFFFF8` (5,248 distinct) | Set entity name hidden during event | 20,129 |
| `0x93` | — | 3 | `+1 W` item or zero: `0x0..0x85AA` (243 distinct) | Show item information; item 0 closes it | 19,415 |
| `0x94` | — | 6 | `+1 U` disable-culling byte: `0x0` (140), `0x1` (15,541)<br>`+2 A` actor: `0x1004191..0x7FFFFFF8` (4,831 distinct) | Set entity screen culling disabled | 15,681 |
| `0x95` | — | 3 | `+1 W` NPC mode: `0x8000..0x80B6` (43 distinct) | Set own npc mode from low two bits; reload model | 287 |
| `0x96` | — | 1 | None | Clear own npc mode; reload model | 179 |
| `0x97` | — | 5 | `+1 W` wind base: `0x8000..0x8029` (14 distinct)<br>`+3 W` wind width: `0x8000..0x8094` (28 distinct) | Set wind base and width | 179 |
| `0x98` | — | 1 | None | Wait for zone load to finish | 1 |
| `0x99` | — | 5 | `+1 A` actor or tag: `0x1004192..0x7FFFFFF8` (1,453 distinct) | Wait for actor animation | 16,840 |
| `0x9A` | — | 1 | None | Wait for music data read | 5,652 |
| `0x9B` | — | 1 | None | Wait for entity animation to finish | 0 |
| `0x9C` | — | 3 | `+1 V` destination: `0x0` (51), `0x1` (4), `0x2` (2), `0x3` (1), `0x4` (1), `0x5` (2), `0x9` (1), `0x13` (3), `0x34` (7), `0x35` (1), `0x1002` (21) | Store language: 1 japanese, 2 english, 3 german, 4 french | 94 |
| `0x9D` | Mode byte | By selector | Packed fields in the selector rows | Manage indexed event data | 64,191 |
| `0x9D` | `0x00` | 8 | `+2 P` table: `0x48..0xCDA7` (1,257 distinct)<br>`+4 V` value: `0x0..0x171F` (102 distinct)<br>`+6 W` index: `0x0..0x80DF` (194 distinct) | Read operand table element | 47,701 |
| `0x9D` | `0x01` | 8 | `+2 P` table: `0xA1E` (372)<br>`+4 S` value: `0x1703` (186), `0x1706` (186)<br>`+6 W` index: `0x8002` (18), `0x8003` (54), `0x8018` (108), `0x802B` (72), `0x802D` (60), `0x802F` (60) | Read 16-byte table string | 372 |
| `0x9D` | `0x02` | 6 | `+2 P` table: `0x9..0x3966` (101 distinct)<br>`+4 W` pointer slot: `0x8000` (679), `0x8001` (15), `0x8002` (15), `0x8003` (13), `0x8004` (11) | Save table pointer and reference table in slot | 733 |
| `0x9D` | `0x03` | 8 | `+2 W` pointer slot: `0x11..0x8017` (19 distinct)<br>`+4 V` destination: `0x0..0x171D` (22 distinct)<br>`+6 W` index: `0x0..0x800C` (29 distinct) | Read operand through pointer slot | 494 |
| `0x9D` | `0x04` | 8 | `+2 W` pointer slot: `0x8001` (3), `0x8004` (1)<br>`+4 S` destination: `0x5` (1), `0x37` (3)<br>`+6 W` index: `0x1002` (4) | Read string through pointer slot | 4 |
| `0x9D` | `0x05` | 8 | `+2 P` table: `0x116..0xCDA7` (102 distinct)<br>`+4 W` value: `0x0..0x8045` (77 distinct)<br>`+6 W` index: `0x0..0x800D` (63 distinct) | Write through table operand | 7,092 |
| `0x9D` | `0x06` | 8 | `+2 P` table: no occurrences<br>`+4 S` value: no occurrences<br>`+6 W` index: no occurrences | Write through table string | 0 |
| `0x9D` | `0x07` | 6 | `+2 P` call table: `0x6D` (1), `0x6E` (2), `0x1014` (1), `0x101A` (2), `0x1020` (1), `0x1064` (1), `0x106A` (2), `0x1070` (1), `0x18D8` (2), `0x3731` (1), `0x3747` (1), `0x3763` (1)<br>`+4 W` index: `0x1B` (8), `0x2B` (1), `0x1000` (4), `0x1002` (3) | Call address table entry | 16 |
| `0x9D` | `0x08` | 23 | `+2 S` left: `0x0` (16), `0x3` (2), `0x10` (1), `0x12` (4)<br>`+4 U` condition: `0x0` (18), `0x1` (5)<br>`+5 L` right: `''` (6), `'AMAN'` (1), `'Abdhaljs'` (1), `'Cardian'` (1), `'Cardians'` (1), `'ERGISADE'` (1), `'HGSI'` (2), `'Jeuno'` (1), `'Legion'` (1), `'Rycharde'` (1), `'abdhaljs'` (1), `'aman'` (1), `'cardian'` (1), `'cardians'` (1), `'jeuno'` (1), `'legion'` (1), `'rycharde'` (1)<br>`+21 P` false target: `0x6F..0x4FC3` (21 distinct) | Branch on work-string/literal comparison | 23 |
| `0x9D` | `0x09` | 9 | `+2 S` left: no occurrences<br>`+4 S` right: no occurrences<br>`+6 U` condition: no occurrences<br>`+7 P` false target: no occurrences | Branch on two work-string comparison | 0 |
| `0x9D` | `0x0A` | 10 | `+2 P` table: `0xF6..0xD7E7` (398 distinct)<br>`+4 V` value: `0x0..0x171F` (80 distinct)<br>`+6 W` index: `0x0..0x8153` (358 distinct)<br>`+8 W` bound: `0x16..0x871D` (56 distinct) | Bounded operand-table read | 6,936 |
| `0x9D` | `0x0B` | 10 | `+2 P` table: no occurrences<br>`+4 S` value: no occurrences<br>`+6 W` index: no occurrences<br>`+8 W` bound: no occurrences | Bounded string-table read | 0 |
| `0x9D` | `0x0C` | 8 | `+2 P` table: `0x2076..0x5A49` (66 distinct)<br>`+4 W` pointer slot: `0x8000` (60), `0x8004` (30), `0x8023` (36)<br>`+6 W` slot bound: `0x13` (60), `0x803A` (22), `0x803D` (11), `0x8041` (1), `0x8043` (30), `0x80B9` (1), `0x80DF` (1) | Bounded pointer-slot save | 126 |
| `0x9D` | `0x0D` | 10 | `+2 W` pointer slot: `0x8000` (150), `0x8001` (9), `0x8002` (9), `0x8003` (9), `0x8004` (12), `0x8023` (1)<br>`+4 V` destination: `0x0` (15), `0x8` (9), `0xC` (9), `0x10` (9), `0x1B` (6), `0x1C` (6), `0x41` (1), `0x171D` (135)<br>`+6 W` index: `0x3..0x8045` (27 distinct)<br>`+8 W` bound: `0x13` (141), `0x48` (1), `0x8020` (36), `0x8043` (12) | Bounded pointer operand read | 190 |
| `0x9D` | `0x0E` | 10 | `+2 W` pointer slot: no occurrences<br>`+4 S` destination: no occurrences<br>`+6 W` index: no occurrences<br>`+8 W` bound: no occurrences | Bounded pointer string read | 0 |
| `0x9D` | `0x0F` | 10 | `+2 P` table: `0x136..0x930C` (38 distinct)<br>`+4 W` value: `0x0..0x802E` (27 distinct)<br>`+6 W` index: `0x0..0x805A` (33 distinct)<br>`+8 W` bound: `0x13..0x871D` (32 distinct) | Bounded operand-table write | 504 |
| `0x9D` | `0x10` | 10 | `+2 P` table: no occurrences<br>`+4 S` value: no occurrences<br>`+6 W` index: no occurrences<br>`+8 W` bound: no occurrences | Bounded string-table write | 0 |
| `0x9E` | — | 2 | `+1 U` gate byte: `0x0` (4) | Close command gate when byte is zero | 4 |
| `0x9F` | — | 17 | `+1 W` resource number: `0x0..0x8476` (313 distinct)<br>`+3 A` caster: `0x1004193..0x7FFFFFF8` (576 distinct)<br>`+7 A` target: `0x1004192..0x7FFFFFF8` (571 distinct)<br>`+11 D` action tag: `0x3030676E..0xFEFEFE00` (100 distinct)<br>`+15 W` start frame: `0x8000..0x8044` (36 distinct) | Start event scheduler from second bank | 5,495 |
| `0xA0` | — | 15 | `+1 W` resource number: `0x8001..0x80C7` (14 distinct)<br>`+3 A` caster: `0x101F0A5` (1), `0x10200A1` (1), `0x105E21A` (1), `0x10642FA` (13), `0x106528A` (13), `0x106A2EA` (13), `0x106B2D9` (13), `0x1073278` (13), `0x10742F9` (13), `0x108C14D` (1), `0x10F4090` (2), `0x10F501B` (1), `0x7FFFFFF0` (4), `0x7FFFFFF8` (7)<br>`+7 A` target: `0x101F0A5` (1), `0x10200A1` (1), `0x105E21A` (1), `0x10642FA` (13), `0x106528A` (13), `0x106A2EA` (13), `0x106B2D9` (13), `0x1073278` (13), `0x10742F9` (13), `0x108C14D` (1), `0x10F4090` (2), `0x10F501B` (1), `0x7FFFFFF0` (4), `0x7FFFFFF8` (7)<br>`+11 D` action tag: `0x30727473` (2), `0x66666F62` (6), `0x6E69616D` (88) | Wait for event scheduler from first bank | 96 |
| `0xA1` | — | 15 | `+1 W` resource number: no occurrences<br>`+3 A` caster: no occurrences<br>`+7 A` target: no occurrences<br>`+11 D` action tag: no occurrences | Stop event scheduler from first bank | 0 |
| `0xA2` | — | 15 | `+1 W` resource number: `0x8012` (3), `0x8013` (6), `0x801A` (1), `0x8021` (1), `0x803D` (1), `0x804A` (2), `0x8068` (4), `0x8073` (1), `0x80AE` (1)<br>`+3 A` caster: `0x1035065` (4), `0x10662F4` (1), `0x107E1DB` (1), `0x108F1CB` (1), `0x1090301` (1), `0x7FFFFFF8` (12)<br>`+7 A` target: `0x1035040` (3), `0x1035063` (1), `0x10662F4` (1), `0x107E1DB` (1), `0x108F1CB` (1), `0x1090303` (1), `0x7FFFFFF8` (12)<br>`+11 D` action tag: `0x30727473` (1), `0x6C6C696B` (11), `0x6E69616D` (8) | Wait for event scheduler from second bank | 20 |
| `0xA3` | — | 15 | `+1 W` resource number: `0x8043` (2), `0x805B` (1)<br>`+3 A` caster: `0x100E011` (1), `0x7FFFFFF8` (2)<br>`+7 A` target: `0x100E011` (1), `0x7FFFFFF8` (2)<br>`+11 D` action tag: `0x30727473` (1), `0x34747563` (1), `0x6E69616D` (1) | Stop event scheduler from second bank | 3 |
| `0xA4` | — | 2 | `+1 U` alpha-override byte: `0x0` (67), `0x1` (384) | Set own full-alpha override | 451 |
| `0xA5` | — | 2 | `+1 U` shadow-hidden byte: `0x0` (85), `0x1` (319) | Set own shadow-hidden flag | 404 |
| `0xA6` | Mode byte | By selector | Packed fields in the selector rows | Request event map number | 3 |
| `0xA6` | `0x00` | 2 | None | Request map number | 1 |
| `0xA6` | `0x01` | 2 | None | Wait for map number reply | 1 |
| `0xA6` | `0x02` | 4 | `+2 V` destination: `0x1006` (1) | Store returned map number | 1 |
| `0xA7` | Mode byte | By selector | Packed fields in the selector rows | Wait for server response | 108 |
| `0xA7` | `0x00` | 2 | None | Send event response request | 54 |
| `0xA7` | `0x01` | 4 | `+2 V` destination: `0x0` (12), `0x8` (25), `0x1001` (17) | Store response when received | 54 |
| `0xA8` | — | 6 | `+1 U` mode: `0x0` (245)<br>`+2 W` zone: `0x1004..0x8072` (18 distinct)<br>`+4 W` entry: `0x0..0x8082` (40 distinct) | Clear map marker | 245 |
| `0xA9` | — | 3 | `+1 W` moon phase: `0x8006` (1), `0x8016` (1), `0x8025` (1), `0x8035` (1), `0x80AA` (1) | Take over game clock at phase * 7 days and minute 30 | 5 |
| `0xAA` | — | 17 | `+1 W` timestamp: `0x4..0x80FE` (26 distinct)<br>`+3 V` year destination: `0x0..0x171E` (15 distinct)<br>`+5 V` month destination: `0x0..0x171E` (15 distinct)<br>`+7 V` day destination: `0x0..0x171E` (15 distinct)<br>`+9 V` weekday destination: `0x0..0x171E` (15 distinct)<br>`+11 V` hour destination: `0x0..0x171F` (16 distinct)<br>`+13 V` minute destination: `0x0..0x171E` (15 distinct)<br>`+15 V` moon destination: `0x0..0x171E` (14 distinct) | Split timestamp into year, month, day, weekday, hour, minute, moon | 222 |
| `0xAB` | Mode byte | By selector | Packed fields in the selector rows | Apply entity and render settings | 3,311 |
| `0xAB` | `0x00` | 2 | None | No effect | 0 |
| `0xAB` | `0x01` | 2 | None | Hold server status | 3 |
| `0xAB` | `0x02` | 2 | None | Release server status | 3 |
| `0xAB` | `0x03` | 2 | None | Hold event status | 338 |
| `0xAB` | `0x04` | 2 | None | Release event status when animation ends | 302 |
| `0xAB` | `0x05` | 2 | None | Suppress status exit | 14 |
| `0xAB` | `0x06` | 2 | None | Allow status exit | 14 |
| `0xAB` | `0x07` | 2 | None | Suppress idle footsteps | 60 |
| `0xAB` | `0x08` | 2 | None | Allow idle footsteps | 67 |
| `0xAB` | `0x09` | 2 | None | Force default effect density | 597 |
| `0xAB` | `0x0A` | 2 | None | Stop forcing effect density | 736 |
| `0xAB` | `0x0B` | 2 | None | Exclude from nearest-target selection | 0 |
| `0xAB` | `0x0C` | 2 | None | Include in nearest-target selection | 0 |
| `0xAB` | `0x0D` | 2 | None | Suppress generator start | 2 |
| `0xAB` | `0x0E` | 2 | None | Allow generator start | 0 |
| `0xAB` | `0x0F` | 2 | None | Suppress position height correction | 7 |
| `0xAB` | `0x10` | 2 | None | Allow position height correction | 9 |
| `0xAB` | `0x11` | 4 | `+2 W` model refresh selector: `0x8000..0x8041` (32 distinct) | Request model refresh | 1,130 |
| `0xAB` | `0x12` | 2 | None | Set event fishing flag | 9 |
| `0xAB` | `0x13` | 2 | None | Clear event fishing flag | 0 |
| `0xAB` | `0x14` | 4 | `+2 W` name gender: no occurrences | Set name gender | 0 |
| `0xAB` | `0x15` | 4 | `+2 W` feminine-name flag: no occurrences | Set feminine-name flag | 0 |
| `0xAB` | `0x16` | 4 | `+2 W` French h/y-elision flag: no occurrences | Set french h/y elision flag | 0 |
| `0xAB` | `0x17` | 4 | `+2 W` German no-article flag: no occurrences | Set german no-article flag | 0 |
| `0xAB` | `0x18` | 4 | `+2 W` French no-article flag: no occurrences | Set french name-without-article flag | 0 |
| `0xAB` | `0x19` | 2 | None | Suppress own collision-area updates | 0 |
| `0xAB` | `0x1A` | 2 | None | Allow own collision-area updates | 0 |
| `0xAB` | `0x1B` | 6 | `+2 A` actor or tag: `0x1024081` (2), `0x1024083` (2), `0x10480D9` (1), `0x1048102` (1), `0x1048103` (1), `0x1048104` (1), `0x1048105` (1), `0x1048106` (1), `0x7FFFFFF0` (3) | Suppress actor collision-area updates | 13 |
| `0xAB` | `0x1C` | 6 | `+2 A` actor or tag: `0x10480D9` (1), `0x1048102` (1), `0x1048103` (1), `0x1048104` (1), `0x1048105` (1), `0x1048106` (1), `0x7FFFFFF0` (1) | Allow actor collision-area updates | 7 |
| `0xAC` | Mode byte | By selector | Packed fields in the selector rows | Update entity status and flags | 2,091 |
| `0xAC` | `0x00` | 4 | `+2 W` server status: no occurrences | Set server status | 0 |
| `0xAC` | `0x01` | 4 | `+2 W` event status: `0x8000..0x8145` (58 distinct) | Set event status | 657 |
| `0xAC` | `0x02` | 6 | `+2 A` actor or tag: `0x1118009..0x111808E` (86 distinct) | Set actor event-controlled flag | 1,377 |
| `0xAC` | `0x03` | 6 | `+2 A` actor or tag: `0x1118071` (14), `0x1118080` (5), `0x1118081` (5), `0x1118082` (5), `0x1118083` (5), `0x1118084` (5), `0x1118087` (14) | Clear event-controlled flag and request character data | 53 |
| `0xAC` | `0x04` | 8 | `+2 A` actor or tag: `0x111808A` (1), `0x111808B` (1), `0x111808C` (1), `0x111808D` (1)<br>`+6 W` render-state bits; low two bits used: `0x8000` (4) | Or value low two bits into actor render state | 4 |
| `0xAD` | — | 12 | `+1 U` action kind: `0x0` (1,470), `0x2` (119), `0x3` (2), `0x4` (8), `0x5` (2)<br>`+2 W` action number: `0x2..0x849D` (126 distinct)<br>`+4 A` caster: `0x10041B2..0x7FFFFFF8` (124 distinct)<br>`+8 A` target: `0x10041B2..0x7FFFFFF8` (77 distinct) | Dispatch actor scheduler action | 1,601 |
| `0xAE` | Mode byte | By selector | Packed fields in the selector rows | Apply event entity and weather settings | 1,005 |
| `0xAE` | `0x00` | 6 | `+2 W` environment tag: `0x6..0x80A0` (18 distinct)<br>`+4 W` environment transition duration: `0x8000..0x80A8` (16 distinct) | Apply zone tag and transition | 57 |
| `0xAE` | `0x01` | 8 | `+2 A` actor or tag: `0x10ED0B9` (68), `0x10ED0BA` (68), `0x10ED0BB` (17), `0x10ED0BC` (68), `0x10ED0BD` (68)<br>`+6 W` name colour index: `0x8000` (221), `0x8001` (68) | Set actor name colour | 289 |
| `0xAE` | `0x02` | 8 | `+2 A` actor or tag: no occurrences<br>`+6 I` unused operand: no occurrences | Opcode 0xAE/02 reads the actor and sets name color 23. It skips the word at +6. | 0 |
| `0xAE` | `0x03` | 8 | `+2 A` actor or tag: `0x103208C` (15), `0x10320CA` (7), `0x10320CC` (6), `0x10320D8` (5), `0x103627E` (4), `0x10430EC` (3), `0x10480D9` (5), `0x10480DA` (1), `0x10480DB` (2), `0x10480E0` (2), `0x10480E1` (2), `0x104F221` (3), `0x104F224` (3), `0x104F226` (1), `0x104F22F` (1), `0x1059349` (1)<br>`+6 W` mouth-motion selector; 0 mou4, 1 kut4: `0x8003` (5), `0x8005` (14), `0x8008` (1), `0x800A` (4), `0x800C` (8), `0x8030` (7), `0x8044` (8), `0x8058` (1), `0x805B` (1), `0x8066` (11), `0x809B` (1) | Select mouth-motion tag | 61 |
| `0xAE` | `0x04` | 8 | `+2 A` actor or tag: `0x103208C` (13), `0x10320CA` (6), `0x10320CC` (6), `0x10320D8` (5), `0x103627E` (4), `0x10430EC` (3), `0x10480D9` (5), `0x10480DA` (1), `0x10480DB` (2), `0x10480E0` (2), `0x10480E1` (2), `0x104F221` (3), `0x104F224` (3), `0x104F226` (1), `0x104F22F` (1), `0x1059349` (1)<br>`+6 W` read value; reset always chooses mou4: `0x0` (58) | Reset mouth-motion tag | 58 |
| `0xAE` | `0x05` | 10 | `+2 A` motion-phase source actor: `0x10B0235` (2), `0x10B629D` (5), `0x10FC086` (1), `0x110108F` (1), `0x1101090` (5), `0x1101095` (2), `0x11010A0` (2), `0x11010A1` (2), `0x11010A2` (1), `0x11010B0` (12), `0x1102144` (1), `0x1102177` (2), `0x1102179` (2), `0x11051FB` (1), `0x11051FD` (4), `0x11051FF` (1), `0x1105200` (2), `0x1105206` (1), `0x110520C` (15), `0x1106263` (1), `0x1107241` (1), `0x1107256` (2), `0x110A1EA` (1), `0x110B17F` (1), `0x110B180` (2), `0x110B181` (5), `0x110B18B` (9), `0x110E349` (3), `0x110E34F` (1), `0x11111D9` (2), `0x11150C4` (63), `0x11150C5` (5), `0x11150C6` (4), `0x11150C8` (7), `0x11150C9` (1), `0x11150CA` (1), `0x11150CB` (3), `0x11150CC` (3), `0x11150CD` (2), `0x11150CE` (2), `0x1119022` (1), `0x1119023` (3), `0x1119029` (1), `0x111902A` (1), `0x1119034` (4), `0x111A008` (2), `0x111A009` (5), `0x111A00F` (5), `0x111C00F` (2), `0x111C01F` (2), `0x111C023` (1), `0x11212DE` (2), `0x1123305` (9), `0x1123320` (3), `0x1123321` (8), `0x1123323` (1), `0x11250AB` (25), `0x11250AC` (1), `0x11250B3` (1), `0x11250B4` (2), `0x11250B6` (1), `0x11250B7` (2), `0x7FFFFFF0` (11)<br>`+6 A` actor following that motion phase: `0x10B0230..0x7FFFFFF8` (94 distinct) | Link second actor to first actor | 274 |
| `0xAE` | `0x06` | 6 | `+2 A` actor or tag: `0x10B0230..0x7FFFFFF0` (92 distinct) | Clear actor link | 262 |
| `0xAE` | `0x07` | 10 | `+2 A` actor: `0x112201B` (1), `0x7FFFFFF0` (1)<br>`+6 D` environment area tag: `0x31637665` (2) | Set actor environment area tag | 2 |
| `0xAE` | `0x08` | 6 | `+2 A` actor or tag: `0x112201B` (1), `0x7FFFFFF0` (1) | Clear actor environment area tag | 2 |
| `0xAF` | Mode byte | By selector | Packed fields in the selector rows | Store camera eye or look at | 0 |
| `0xAF` | `0x00` | 8 | `+2 V` x destination in whole world units: no occurrences<br>`+4 V` z destination in whole world units: no occurrences<br>`+6 V` y destination in whole world units: no occurrences | Store camera eye coordinates | 0 |
| `0xAF` | `0x01` | 8 | `+2 V` x destination in whole world units: no occurrences<br>`+4 V` z destination in whole world units: no occurrences<br>`+6 V` y destination in whole world units: no occurrences | Store camera look-at coordinates | 0 |
| `0xB0` | Mode byte | By selector | Packed fields in the selector rows | Queue dual actor event message | 168 |
| `0xB0` | `0x00` | 12 | `+2 A` named speaker: `0x1011066` (6), `0x1013075` (6), `0x101505A` (6), `0x101F0B1` (9), `0x10460B7` (3), `0x1050287` (1), `0x105028B` (1), `0x105E201` (2), `0x105E236` (1), `0x1069258` (3), `0x1073266` (1), `0x107A13C` (2), `0x107E1D3` (27), `0x1089357` (1), `0x108A2F5` (1), `0x10E71A8` (1), `0x10EF021` (2), `0x10F30DD` (1), `0x10F30DE` (1), `0x10F705E` (59), `0x7FFFFFF8` (34)<br>`+6 A` associated actor: `0x1011067` (6), `0x1013076` (6), `0x101505B` (6), `0x101F0B5` (9), `0x103625A` (1), `0x1036261` (1), `0x10460B7` (3), `0x1050283` (1), `0x1050297` (1), `0x105E243` (2), `0x105E25F` (1), `0x106924E` (3), `0x1073268` (1), `0x107A13A` (2), `0x107E1D4` (23), `0x107E1DB` (4), `0x1089356` (1), `0x108A2B3` (1), `0x108F1BD` (1), `0x109920F` (4), `0x10A215A` (3), `0x10A2168` (1), `0x10AF31B` (1), `0x10E71A6` (1), `0x10EF0B7` (2), `0x10F30DD` (1), `0x10F30DE` (1), `0x10F4103` (2), `0x10F5124` (1), `0x10F7032` (8), `0x10F7060` (59), `0x1100094` (1), `0x1100098` (1), `0x11000D8` (1), `0x11010C8` (3), `0x11051FC` (2), `0x11051FD` (1), `0x1107257` (1), `0x110726C` (1)<br>`+10 W` message ID: `0x8001..0x8431` (114 distinct) | Message under first actor name, associated with second actor | 168 |
| `0xB1` | Mode byte | By selector | Packed fields in the selector rows | Store application flag value | 139 |
| `0xB1` | `0x00` | 4 | `+2 V` destination: `0x2A` (2), `0x2C` (1), `0x32` (5), `0x3D` (3) | Store date-format flag | 11 |
| `0xB1` | `0x01` | 4 | `+2 V` destination: no occurrences | Store time-format flag | 0 |
| `0xB1` | `0x02` | 4 | `+2 V` destination: `0xA` (32) | Store one | 32 |
| `0xB1` | `0x03` | 0 advance; 2-byte prefix | None | No effect; cursor unchanged | 0 |
| `0xB1` | `0x04` | 0 advance; 2-byte prefix | None | No effect; cursor unchanged | 96 |
| `0xB2` | Mode byte | By selector | Packed fields in the selector rows | Wait for delivery | 0 |
| `0xB2` | `0x00` | 4 | `+1 W` delay operand overlaps selector: no occurrences<br>`+3 U` unused: no occurrences | Opcode 0xB2/00 reads its work reference at +1, overlapping the selector. Byte +3 is skipped. | 0 |
| `0xB2` | `0x01` | 2 | None | Wait for delivery transition | 0 |
| `0xB3` | Mode byte | By selector | Packed fields in the selector rows | Ranking board | 75 |
| `0xB3` | `0x00` | 4 | `+2 W` ranking selector; low byte used: `0x7` (2), `0x1C` (4), `0x32` (1), `0x8000` (1), `0x800F` (1) | Request ranking board | 9 |
| `0xB3` | `0x01` | 14 | `+2 V` status destination: `0x0` (1), `0x8` (2), `0xA` (1), `0x1A` (4), `0x33` (1)<br>`+4 V` entry count destination: `0x1` (1), `0x9` (2), `0xB` (1), `0x16` (4), `0x34` (1)<br>`+6 V` entry rank destination: `0x2` (1), `0xA` (2), `0xC` (1), `0x15` (4), `0x35` (1)<br>`+8 V` main job destination: `0x3` (1), `0xB` (2), `0xD` (1), `0x17` (4), `0x36` (1)<br>`+10 V` rank dataset destination: `0x4` (1), `0xC` (2), `0xE` (1), `0x19` (4), `0x37` (1)<br>`+12 V` shared-rank count destination: `0x5` (1), `0xD` (2), `0xF` (1), `0x18` (4), `0x38` (1) | Store six ranking fields | 9 |
| `0xB3` | `0x02` | 2 | None | Set ranking menu mode | 9 |
| `0xB3` | `0x03` | 4 | `+2 W` ranking selector; low byte used: `0x7` (1), `0x1C` (4), `0x32` (1), `0x8000` (1), `0x800F` (1) | Request ranking mode 10 | 8 |
| `0xB3` | `0x04` | 4 | `+2 W` ranking selector; low byte used: `0x8000` (1) | Request ranking mode 11 | 1 |
| `0xB3` | `0x05` | 18 | `+2 V` status destination: `0x0` (8), `0x8` (1), `0xA` (1), `0x1A` (7), `0x33` (2)<br>`+4 V` entry count destination: `0x1` (8), `0x9` (1), `0xB` (1), `0x16` (7), `0x34` (2)<br>`+6 V` entry rank destination: `0x2` (8), `0xA` (1), `0xC` (1), `0x15` (7), `0x35` (2)<br>`+8 V` main job destination: `0x3` (8), `0xB` (1), `0xD` (1), `0x17` (7), `0x36` (2)<br>`+10 V` rank dataset destination: `0x4` (8), `0xC` (1), `0xE` (1), `0x19` (7), `0x37` (2)<br>`+12 V` shared-rank count destination: `0x5` (8), `0xD` (1), `0xF` (1), `0x18` (7), `0x38` (2)<br>`+14 V` local score destination: `0x6` (8), `0xE` (1), `0x10` (1), `0x1B` (7), `0x39` (2)<br>`+16 V` submission timestamp destination: `0x7` (8), `0xF` (1), `0x11` (1), `0x14` (7), `0x3A` (2) | Store eight ranking results | 19 |
| `0xB3` | `0x06` | 4 | `+2 W` ranking selector; low byte used: `0x8000` (1) | Request ranking mode 12 | 1 |
| `0xB3` | `0x07` | 4 | `+2 W` ranking selector; low byte used: `0x1C` (3), `0x32` (1), `0x8000` (5) | Request ranking mode 13 | 9 |
| `0xB3` | `0x08` | 2 | None | Close ranking board | 0 |
| `0xB3` | `0x09` | 4 | `+2 V` destination: `0x1` (4), `0x4` (3), `0x3B` (1), `0x1002` (2) | Store whether ranking window exists | 10 |
| `0xB4` | Mode byte | By selector | Packed fields in the selector rows | Dispatch user interface commands | 5,191 |
| `0xB4` | `0x00` | 20 | `+2 S` destination: `0x0` (955), `0x1` (5), `0x2` (1,800), `0x3` (138), `0x4` (198), `0x5` (199), `0x6` (14), `0x8` (1), `0x9` (1), `0x12` (1), `0x16` (6), `0x37` (9), `0x3B` (3)<br>`+4 L` text: 260 distinct byte strings | Copy literal to work string | 3,330 |
| `0xB4` | `0x01` | 6 | `+2 S` work string: `0x0` (44), `0x5` (4), `0xA` (13), `0xB` (2), `0xE` (13), `0xF` (2), `0x12` (13), `0x13` (5), `0x14` (1), `0x16` (17), `0x17` (23), `0x1A` (1), `0x1B` (5), `0x1E` (1), `0x1F` (5), `0x20` (3), `0x22` (1), `0x23` (5), `0x26` (1), `0x27` (5), `0x2B` (3), `0x2F` (3), `0x37` (12), `0x1020` (2), `0x1024` (2), `0x1028` (2), `0x102C` (2), `0x103C` (43), `0x103F` (64)<br>`+4 W` shared name slot, 0 to 3; other values select 0: `0x8000..0x803C` (30 distinct) | Copy shared name to work string | 297 |
| `0xB4` | `0x02` | 6 | `+2 S` work string: `0x20` (3)<br>`+4 W` health percent, 0 to 100: `0x1003` (3) | Show target with string and hp percent | 3 |
| `0xB4` | `0x03` | 2 | None | Close target window | 9 |
| `0xB4` | `0x04` | 6 | `+2 S` work string: `0x0` (3), `0x5` (35), `0x8` (2), `0x9` (1), `0xA` (51), `0xB` (6), `0xC` (4), `0xE` (51), `0xF` (4), `0x10` (1), `0x12` (55), `0x13` (12), `0x14` (4), `0x16` (71), `0x17` (12), `0x1A` (3), `0x1B` (12), `0x1E` (3), `0x1F` (12), `0x22` (3), `0x23` (12), `0x26` (3), `0x27` (12), `0x2B` (8), `0x2F` (8), `0x37` (105), `0x3B` (3), `0x1020` (2), `0x1024` (4), `0x1028` (4), `0x102C` (4), `0x1703` (30), `0x1706` (30)<br>`+4 W` shared name slot, 0 to 3; other values select 0: `0x1003..0x803C` (17 distinct) | Copy work string to shared name | 570 |
| `0xB4` | `0x05` | 3 | `+2 U` mode: `0x0` (1) | Set event-message input mode | 1 |
| `0xB4` | `0x06` | 3 | `+2 U` mode: `0x0` (40), `0x1` (7) | Set query mode | 47 |
| `0xB4` | `0x07` | 4 | `+2 W` duration in frames at 60 fps: no occurrences | Open cast timer | 0 |
| `0xB4` | `0x08` | 2 | None | Close cast timer | 0 |
| `0xB4` | `0x09` | 4 | `+2 V` remaining frames destination: no occurrences | Store cast timer remainder | 0 |
| `0xB4` | `0x0A` | 4 | `+2 W` duration in frames at 60 fps: `0x0..0x8422` (13 distinct) | Open event timer | 19 |
| `0xB4` | `0x0B` | 2 | None | Close event timer | 27 |
| `0xB4` | `0x0C` | 4 | `+2 V` remaining frames destination: `0x0..0x104E` (14 distinct) | Store event timer remainder | 31 |
| `0xB4` | `0x0D` | 2 | None | Disable zone path playback | 2 |
| `0xB4` | `0x0E` | 2 | None | Enable zone path playback | 2 |
| `0xB4` | `0x0F` | 6 | `+2 W` race index: `0x1009` (25)<br>`+4 W` betting time in seconds: `0x1007` (25) | Open chocobo betting menu | 25 |
| `0xB4` | `0x10` | 6 | `+2 Y` unused: `00800080` (25), `03800380` (2) | Opcode 0xB4/10 closes the betting menu, then advances six bytes. The four bytes at +2 are skipped. | 27 |
| `0xB4` | `0x11` | 6 | `+2 W` race index: `0x1009` (25)<br>`+4 W` read value; race-card window does not use it: `0x1007` (25) | Opcode 0xB4/11 reads both work references. The race-card window uses the first and discards the second argument. | 25 |
| `0xB4` | `0x12` | 6 | `+2 Y` unused: `00800080` (25), `03800380` (2) | Opcode 0xB4/12 closes the race-card menu, then advances six bytes. The four bytes at +2 are skipped. | 27 |
| `0xB4` | `0x13` | 20 | `+2 S` destination: `0x0` (214), `0x2` (9), `0x3` (2), `0x4` (3), `0x6` (5), `0x7` (2), `0x8` (1), `0x12` (1)<br>`+4 L` text: 88 distinct byte strings | Copy literal to work string, replacing @ with spaces | 237 |
| `0xB4` | `0x14` | 12 | `+2 W` map x in thousandths of an image pixel: `0x0..0x853B` (147 distinct)<br>`+4 W` map y in thousandths of an image pixel: `0x1..0x853B` (179 distinct)<br>`+6 W` map scale in thousandths of the default scale: `0x2..0x8582` (171 distinct)<br>`+8 W` transition rate in thousandths; progress step is value / 200000 per frame: `0x3` (1), `0x8000` (26), `0x8001` (111), `0x8002` (13), `0x8003` (12), `0x8004` (31), `0x8005` (4), `0x8007` (21), `0x8008` (5), `0x800D` (1), `0x800E` (1), `0x8012` (1), `0x801C` (17), `0x801E` (4), `0x8021` (1), `0x8022` (1), `0x8023` (4), `0x8024` (9), `0x802C` (1), `0x802D` (11), `0x8030` (1), `0x8036` (1), `0x8037` (1), `0x8039` (3), `0x803C` (3), `0x803F` (2), `0x805B` (10), `0x805C` (18), `0x8061` (2), `0x8067` (1), `0x806A` (1), `0x8075` (4), `0x8077` (2), `0x8083` (2), `0x808C` (1), `0x8091` (1), `0x8092` (5), `0x8095` (2), `0x80A0` (3), `0x80A6` (18), `0x80DD` (1), `0x80DE` (1), `0x80F2` (2), `0x80F4` (1), `0x80F7` (2), `0x80F9` (4), `0x80FC` (3), `0x8104` (1), `0x810F` (1), `0x8113` (1), `0x8124` (1), `0x813A` (1), `0x8153` (1), `0x815C` (1), `0x8196` (1), `0x81B5` (1), `0x81BB` (4), `0x81DE` (1), `0x820C` (1), `0x82A8` (4), `0x82EF` (1), `0x82FD` (1), `0x8302` (1)<br>`+10 W` transition mode; bit 7 fades out; low 7 bits choose interpolation: `0x4` (1), `0x8000` (12), `0x8002` (7), `0x8003` (123), `0x8004` (46), `0x8005` (40), `0x8007` (37), `0x800A` (6), `0x800E` (44), `0x8011` (8), `0x8014` (1), `0x801C` (1), `0x8021` (1), `0x8023` (1), `0x802D` (4), `0x802E` (5), `0x8037` (33), `0x803D` (3), `0x804A` (6), `0x80FA` (1), `0x8189` (1), `0x8217` (4), `0x82FF` (1), `0x8312` (1), `0x8324` (4), `0x8451` (1) | Set map position, scale and transition | 392 |
| `0xB4` | `0x15` | 2 | None | Wait for map window to close | 120 |
| `0xB5` | — | 4 | `+1 U` mode 0: `0x0` (1,319)<br>`+2 S` work string: `0x0` (1,208), `0x1` (5), `0x2` (45), `0x3` (13), `0x4` (12), `0x5` (7), `0x6` (19), `0x7` (2), `0x8` (2), `0x12` (2), `0x16` (4) | Set own display name from work string | 1,319 |
| `0xB6` | Mode byte | By selector | Packed fields in the selector rows | Apply appearance | 11,707 |
| `0xB6` | `0x00` | 4 | `+2 W` hair model ID: `0x0..0x8420` (145 distinct) | Set hair | 4,994 |
| `0xB6` | `0x01` | 4 | `+2 W` race ID: no occurrences | Set race | 0 |
| `0xB6` | `0x02` | 4 | `+2 W` hair model ID: no occurrences | Set appearance hair slot | 0 |
| `0xB6` | `0x03` | 4 | `+2 W` head model ID: `0x1701` (2), `0x8000` (7), `0x8002` (2), `0x8003` (4), `0x8004` (1), `0x8012` (3), `0x8034` (1) | Set head | 20 |
| `0xB6` | `0x04` | 4 | `+2 W` body model ID: no occurrences | Set body | 0 |
| `0xB6` | `0x05` | 4 | `+2 W` hands model ID: `0x8000` (4), `0x8001` (1), `0x8002` (1) | Set hands | 6 |
| `0xB6` | `0x06` | 4 | `+2 W` legs model ID: no occurrences | Set legs | 0 |
| `0xB6` | `0x07` | 4 | `+2 W` feet model ID: `0x8000` (4), `0x8001` (1), `0x8002` (1) | Set feet | 6 |
| `0xB6` | `0x08` | 4 | `+2 W` main-weapon model ID: `0x1005..0x817D` (37 distinct) | Set main weapon | 60 |
| `0xB6` | `0x09` | 4 | `+2 W` subweapon model ID: `0x1006` (1), `0x8000` (2), `0x8002` (2), `0x8003` (2), `0x8005` (2), `0x8006` (3), `0x800A` (1), `0x801A` (1), `0x816B` (1), `0x817B` (1) | Set subweapon | 16 |
| `0xB6` | `0x0A` | 4 | `+2 W` ranged-weapon model ID: `0x1005..0x817A` (42 distinct) | Set ranged weapon | 321 |
| `0xB6` | `0x0B` | 20 | `+2 W` race ID: `0x1..0x83BB` (154 distinct)<br>`+4 W` hair model ID: `0x0..0x8238` (142 distinct)<br>`+6 W` head model ID: `0xD..0x8463` (175 distinct)<br>`+8 W` body model ID: `0xE..0x8575` (215 distinct)<br>`+10 W` hands model ID: `0xF..0x844B` (186 distinct)<br>`+12 W` legs model ID: `0x10..0x844B` (209 distinct)<br>`+14 W` feet model ID: `0x11..0x844B` (205 distinct)<br>`+16 W` main-weapon model ID: `0x12..0x81A3` (147 distinct)<br>`+18 W` subweapon model ID: `0x13..0x8576` (115 distinct) | Set race and eight appearance slots | 4,461 |
| `0xB6` | `0x0C` | 4 | `+2 W` encoded model ID: `0x1002` (1), `0x8000` (1), `0x8001` (1) | Set encoded model id | 3 |
| `0xB6` | `0x0D` | 14 | `+2 W` graph-size selector: `0x1` (10), `0x1002` (3), `0x1004` (18), `0x8000` (3), `0x8005` (9), `0x8006` (1), `0x8017` (2)<br>`+4 W` race ID minus 32: `0x2` (11), `0x1003` (3), `0x1005` (20), `0x8001` (2), `0x8004` (3), `0x8007` (3), `0x8008` (4)<br>`+6 W` body model ID: `0x1006` (18), `0x8000` (5), `0x8001` (3), `0x8002` (1), `0x8005` (10), `0x8006` (2), `0x8007` (5), `0x801F` (2)<br>`+8 W` head model ID: `0x3` (11), `0x1004` (3), `0x1007` (20), `0x8001` (2), `0x8005` (6), `0x8006` (3), `0x8007` (1)<br>`+10 W` feet model ID: `0x4` (11), `0x1005` (3), `0x1008` (20), `0x8001` (2), `0x8005` (6), `0x8006` (3), `0x8007` (1)<br>`+12 W` hands model ID: `0x5` (11), `0x1006` (3), `0x1009` (20), `0x8001` (2), `0x8005` (6), `0x8006` (3), `0x8007` (1) | Set alternate race and body parts | 46 |
| `0xB6` | `0x0E` | 16 | `+2 W` graph-size selector: `0x8000` (67), `0x8001` (24), `0x8002` (5), `0x8005` (1), `0x8006` (6), `0x800A` (5), `0x8011` (1), `0x8017` (2), `0x8019` (1)<br>`+4 W` race ID minus 32: `0x8000..0x802D` (13 distinct)<br>`+6 W` body model ID: `0x8000..0x801A` (13 distinct)<br>`+8 W` head model ID: `0x8000` (41), `0x8001` (44), `0x8002` (9), `0x8003` (2), `0x8006` (4), `0x8007` (1), `0x8008` (2), `0x800A` (3), `0x800C` (2), `0x8011` (1), `0x8017` (2), `0x8019` (1)<br>`+10 W` feet model ID: `0x8000` (41), `0x8001` (44), `0x8002` (9), `0x8003` (2), `0x8006` (4), `0x8007` (1), `0x8008` (2), `0x800A` (3), `0x800C` (2), `0x8011` (1), `0x8017` (2), `0x8019` (1)<br>`+12 W` hands model ID: `0x8000` (41), `0x8001` (44), `0x8002` (9), `0x8003` (2), `0x8006` (4), `0x8007` (1), `0x8008` (2), `0x800A` (3), `0x800C` (2), `0x8011` (1), `0x8017` (2), `0x8019` (1)<br>`+14 W` legs model ID: `0x8001` (63), `0x8002` (29), `0x8003` (4), `0x8007` (3), `0x8008` (4), `0x800C` (5), `0x8012` (1), `0x8018` (2), `0x801A` (1) | Set alternate race and body parts with legs | 112 |
| `0xB6` | `0x0F` | 4 | `+2 W` model scale in percent: `0x0..0x830B` (174 distinct) | Set own model scale in percent | 1,528 |
| `0xB6` | `0x10` | 2 | None | Wait for player actor attachment | 8 |
| `0xB6` | `0x11` | 4 | `+2 W` model variant ID: `0x0` (12), `0x8000` (30), `0x8004` (1), `0x8005` (28), `0x8007` (3), `0x8008` (2) | Load model variant | 76 |
| `0xB6` | `0x12` | 2 | None | Enable own targeting | 0 |
| `0xB6` | `0x13` | 2 | None | Disable own targeting | 0 |
| `0xB6` | `0x14` | 6 | `+2 A` actor or tag: `0x1118036` (14) | Enable actor targeting | 14 |
| `0xB6` | `0x15` | 6 | `+2 A` actor or tag: `0x1118036` (16) | Disable actor targeting | 16 |
| `0xB6` | `0x16` | 22 | `+2 W` player race ID: `0x0` (8), `0x4` (4)<br>`+4 W` hair model ID: `0x8` (12)<br>`+6 W` head model ID: `0xC` (4), `0x802B` (1), `0x802C` (3), `0x804A` (1), `0x804B` (3)<br>`+8 W` body model ID: `0xD` (8), `0x802B` (1), `0x802C` (3)<br>`+10 W` hands model ID: `0xE` (8), `0x802B` (1), `0x802C` (3)<br>`+12 W` legs model ID: `0xF` (8), `0x802B` (1), `0x802C` (3)<br>`+14 W` feet model ID: `0x10` (8), `0x802B` (1), `0x802C` (3)<br>`+16 W` main-weapon model ID: `0x11` (8), `0x8001` (4)<br>`+18 W` subweapon model ID: `0x12` (8), `0x8001` (4)<br>`+20 W` ranged-weapon model ID: `0x13` (8), `0x8001` (4) | Set player race and nine appearance slots | 12 |
| `0xB6` | `0x17` | 4 | `+2 W` player model scale in percent: `0xA` (8) | Set player model scale in percent | 8 |
| `0xB7` | Mode byte | By selector | Packed fields in the selector rows | Store resolved actor data | 31 |
| `0xB7` | `0x00` | 10 | `+2 A` actor: no occurrences<br>`+6 I` unused word in this instruction: no occurrences<br>`+8 W` value: no occurrences | Opcode 0xB7/00 reads actor +2 and value +8. It writes through the target event’s own operand +6; the current instruction’s word +6 is skipped. | 0 |
| `0xB7` | `0x01` | 8 | `+2 S` destination: `0x0` (8), `0x1` (7), `0x8` (2), `0xC` (4)<br>`+4 A` actor: `0x10F705E` (1), `0x11000DA` (4), `0x11000DB` (1), `0x11000E8` (1), `0x7FFFFFF0` (6), `0x7FFFFFF8` (8) | Store actor name | 21 |
| `0xB7` | `0x02` | 8 | `+2 V` destination: `0x31` (10)<br>`+4 A` actor: `0x7FFFFFF1` (2), `0x7FFFFFF2` (2), `0x7FFFFFF3` (2), `0x7FFFFFF4` (2), `0x7FFFFFF5` (2) | Store actor server id | 10 |
| `0xB7` | `0x03` | 8 | `+2 V` destination: no occurrences<br>`+4 A` actor: no occurrences | Store actor target index | 0 |
| `0xB7` | `0x04` | 8 | `+2 W` message actor-user slot: no occurrences<br>`+4 A` actor: no occurrences | Set message actor-user slot | 0 |
| `0xB8` | — | 27 | `+1 W` zone: `0x8004..0x80B3` (30 distinct)<br>`+3 W` cell: `0x8000..0x8017` (16 distinct)<br>`+5 W` entry: `0x4..0x8062` (30 distinct)<br>`+7 W` x: `0x8008..0x80DC` (123 distinct)<br>`+9 W` z: `0x8009..0x80DD` (120 distinct)<br>`+11 L` label: 96 distinct byte strings | Place map marker | 568 |
| `0xB9` | — | 8 | `+1 U` mode: `0x0` (64), `0x1` (2)<br>`+2 W` zone: `0x13` (2), `0x8008` (13), `0x800E` (8), `0x8011` (7), `0x8012` (6), `0x8025` (20), `0x80B3` (10)<br>`+4 W` cell: `0x8001` (12), `0x8004` (6), `0x8005` (28), `0x8008` (5), `0x8011` (4), `0x8012` (4), `0x8014` (1), `0x8017` (6)<br>`+6 W` entry: `0x8000..0x8062` (20 distinct) | Clear map marker | 66 |
| `0xBA` | — | 13 | `+1 A` actor: `0x100A071..0x7FFFFFF8` (5,596 distinct)<br>`+5 W` x: `0x0..0x8650` (1,416 distinct)<br>`+7 W` z: `0x0..0x8651` (1,424 distinct)<br>`+9 W` y: `0x0..0x8638` (1,320 distinct)<br>`+11 W` heading: `0x0..0x8652` (1,316 distinct) | Set actor position | 40,318 |
| `0xBB` | — | 17 | `+1 W` resource number: `0x8000..0x852E` (380 distinct)<br>`+3 A` caster: `0x10301F5..0x7FFFFFF8` (556 distinct)<br>`+7 A` target: `0x100F22C..0x7FFFFFF8` (593 distinct)<br>`+11 D` action tag: `0x30303061..0xFEFEFE00` (203 distinct)<br>`+15 W` start frame: `0x8000..0x8040` (35 distinct) | Start event scheduler from third bank | 4,222 |
| `0xBC` | — | 15 | `+1 W` resource number: `0x800F..0x82BD` (13 distinct)<br>`+3 A` caster: `0x10320DC` (6), `0x104E28B` (2), `0x1100091` (5), `0x11000C8` (1), `0x1118051` (4), `0x7FFFFFF0` (1,392), `0x7FFFFFF8` (49)<br>`+7 A` target: `0x10320DC` (6), `0x104E28B` (2), `0x1100091` (5), `0x11000C8` (1), `0x1118051` (4), `0x7FFFFFF0` (1,392), `0x7FFFFFF8` (49)<br>`+11 D` action tag: `0x30303073..0x736C696B` (85 distinct) | Wait for event scheduler from third bank | 1,459 |
| `0xBD` | — | 15 | `+1 W` resource number: `0x8042` (1)<br>`+3 A` caster: `0x108F1BF` (1)<br>`+7 A` target: `0x108F1BF` (1)<br>`+11 D` action tag: `0x6E69616D` (1) | Stop event scheduler from third bank | 1 |
| `0xBE` | — | 3 | `+1 V` destination: no occurrences | Store current request sender server id | 0 |
| `0xBF` | Mode byte | By selector | Packed fields in the selector rows | Store chocobo race value | 133 |
| `0xBF` | `0x00` | 8 | `+2 W` unused value: `0x8000` (2), `0x8002` (1)<br>`+4 W` parameter: `0x8000` (2), `0x8002` (1)<br>`+6 V` destination: `0x7` (1), `0x8` (2) | Opcode 0xBF/00 resolves the work reference at +2 and discards the result. Invalid references can still trigger diagnostics. | 3 |
| `0xBF` | `0x20` | 10 | `+2 W` unused value: `0x8000` (26), `0x8001` (6), `0x8002` (6)<br>`+4 W` record: `0x8000` (8), `0x8001` (18), `0x8009` (2), `0x800A` (2), `0x800B` (2), `0x800E` (2), `0x8014` (2), `0x801C` (2)<br>`+6 W` parameter: `0x8000..0x8015` (14 distinct)<br>`+8 V` destination: `0x0` (38) | Opcode 0xBF/20 resolves the work reference at +2 and discards the result. Invalid references can still trigger diagnostics. | 38 |
| `0xBF` | `0x40` | 10 | `+2 W` unused value: `0x8000` (34), `0x8001` (16), `0x8002` (13), `0x8003` (4)<br>`+4 W` record: `0x0` (9), `0xB` (10), `0xC` (2), `0xF` (5), `0x10` (18), `0x11` (16), `0x31` (1), `0x8028` (1), `0x802B` (1), `0x802C` (2), `0x802F` (1), `0x8030` (1)<br>`+6 W` parameter: `0x8000..0x8034` (15 distinct)<br>`+8 V` destination: `0x0..0x1700` (13 distinct) | Opcode 0xBF/40 resolves the work reference at +2 and discards the result. Invalid references can still trigger diagnostics. | 67 |
| `0xBF` | `0x60` | 8 | `+2 W` unused value: `0x8000` (8), `0x8001` (2), `0x8002` (3), `0x8003` (2), `0x8007` (8), `0x800B` (2)<br>`+4 W` parameter: `0x8000` (8), `0x8001` (2), `0x8002` (3), `0x8003` (2), `0x8007` (8), `0x800B` (2)<br>`+6 V` destination: `0xD` (12), `0xF` (2), `0x11` (4), `0x12` (4), `0x1002` (3) | Opcode 0xBF/60 resolves the work reference at +2 and discards the result. Invalid references can still trigger diagnostics. | 25 |
| `0xC0` | — | 3 | `+1 W` suppression: `0x8000..0x80A7` (45 distinct) | Set own simple-shadow suppression flag | 1,080 |
| `0xC1` | — | 5 | `+1 A` actor or tag: `0x103215C` (1), `0x1032160` (1), `0x10321AC` (1), `0x103222B` (1), `0x103222C` (1), `0x103222D` (1), `0x103222E` (1), `0x103222F` (1), `0x1032230` (1), `0x1032231` (1), `0x1032234` (1), `0x10F5121` (1) | Wait for entity resources | 12 |
| `0xC2` | Mode byte | By selector | Packed fields in the selector rows | Store mog house party member data | 46 |
| `0xC2` | `0x00` | 2 | None | No effect | 0 |
| `0xC2` | `0x01` | 4 | `+2 V` destination: `0x0` (2), `0x1` (17), `0x2` (11) | Store mog house party-member mask | 30 |
| `0xC2` | `0x02` | 6 | `+2 W` party slot: `0x1000` (16)<br>`+4 V` destination: `0x1001` (16) | Store party member server id | 16 |
| `0xC3` | — | 7 | `+1 W` record index: `0x1003..0x8036` (27 distinct)<br>`+3 S` work string: `0x0` (10), `0xA` (8), `0xB` (16), `0xE` (8), `0xF` (12), `0x12` (8), `0x13` (34), `0x16` (8), `0x17` (52), `0x1A` (8), `0x1B` (30), `0x1E` (8), `0x1F` (34), `0x22` (8), `0x23` (28), `0x26` (8), `0x27` (34), `0x2B` (22), `0x2F` (22), `0x103C` (43), `0x103F` (64)<br>`+5 W` option index: `0x1002..0x8022` (14 distinct) | Copy work string and option to shared record | 465 |
| `0xC4` | Mode byte | By selector | Packed fields in the selector rows | Dispatch selected scheduler action for matching actors | 427 |
| `0xC4` | `0x00` | 12 | `+2 W` action number: `0x8008..0x81A3` (19 distinct)<br>`+4 A` caster: `0x108F1C0` (1), `0x10D0269` (1), `0x10E615D` (1), `0x10EB0B8` (1), `0x10F1103` (1), `0x10F4103` (1), `0x11000DA` (1), `0x1100146` (1), `0x1100186` (1), `0x11010C8` (2), `0x1106224` (2), `0x110A1D7` (1), `0x110D16D` (1), `0x110D172` (1), `0x1119052` (1), `0x7FFFFFF8` (7)<br>`+8 A` target: `0x108F1BB` (1), `0x10D0271` (1), `0x10E615D` (1), `0x10EB0B8` (1), `0x10F1103` (1), `0x10F4104` (1), `0x11000E4` (1), `0x1100140` (1), `0x1100186` (1), `0x11010A3` (1), `0x11010C3` (1), `0x1106229` (1), `0x110622A` (1), `0x110A1D9` (3), `0x110A1DA` (1), `0x110A1DB` (1), `0x110D16C` (1), `0x110D178` (1), `0x1119053` (1), `0x7FFFFFF0` (3) | Weapon skill | 24 |
| `0xC4` | `0x01` | 12 | `+2 W` action number: `0x8000..0x802B` (15 distinct)<br>`+4 A` caster: `0x1019184` (5), `0x10682B4` (1), `0x10821B2` (1), `0x10A215C` (3), `0x10A215E` (1), `0x10A215F` (1), `0x10A2160` (1), `0x10A2161` (1), `0x10A2162` (1), `0x10A2166` (1), `0x10A2167` (1), `0x10F30DD` (1), `0x10F30DE` (1), `0x110212F` (1), `0x1102130` (1), `0x1106270` (1), `0x1107258` (2), `0x110726C` (1), `0x11092EF` (1), `0x1109309` (2), `0x110A1DC` (1), `0x110D172` (1), `0x110D178` (1), `0x1118052` (3), `0x111805A` (11), `0x111904C` (1), `0x111904F` (1), `0x1119050` (2), `0x1119051` (2), `0x1119052` (2), `0x1119053` (2), `0x7FFFFFF0` (27), `0x7FFFFFF8` (41)<br>`+8 A` target: `0x1019184` (5), `0x10543C1` (1), `0x10543C2` (1), `0x10543C3` (1), `0x10543C7` (2), `0x105530E` (2), `0x10602EA` (3), `0x10662FE` (12), `0x10682B4` (1), `0x10821B5` (1), `0x10882FA` (4), `0x108F1BE` (1), `0x109B2BA` (2), `0x10A215C` (9), `0x10A215E` (1), `0x10A215F` (1), `0x10A2160` (1), `0x10F30DD` (1), `0x10F30DE` (1), `0x1102128` (1), `0x1102130` (1), `0x110626F` (1), `0x110723E` (1), `0x1107257` (3), `0x110726E` (1), `0x110726F` (1), `0x1109305` (1), `0x110930E` (1), `0x110A1D3` (2), `0x110A1D4` (1), `0x110A1D7` (1), `0x110A1D8` (2), `0x110A1D9` (4), `0x110A1DA` (1), `0x110A1DB` (1), `0x110A1DC` (1), `0x110A1EA` (1), `0x110B16D` (1), `0x110D172` (1), `0x110D178` (1), `0x11121E9` (1), `0x111801D` (14), `0x111805B` (13), `0x111904C` (1), `0x111904F` (1), `0x1119053` (8), `0x7FFFFFF0` (6), `0x7FFFFFF8` (1) | Melee attack | 123 |
| `0xC4` | `0x02` | 12 | `+2 W` action number: `0x1705..0x835B` (76 distinct)<br>`+4 A` caster: `0x1043127..0x7FFFFFF8` (90 distinct)<br>`+8 A` target: `0x103625A..0x7FFFFFF8` (102 distinct) | Monster ability | 280 |
| `0xC5` | — | 17 | `+1 W` resource number: `0x8000..0x85BF` (342 distinct)<br>`+3 A` caster: `0x100D0D7..0x7FFFFFF8` (506 distinct)<br>`+7 A` target: `0x100D0D7..0x7FFFFFF8` (510 distinct)<br>`+11 D` action tag: `0x30303062..0xFEFEFE00` (106 distinct)<br>`+15 W` start frame: `0x8000..0x8041` (40 distinct) | Start event scheduler from fourth bank | 2,619 |
| `0xC6` | — | 15 | `+1 W` resource number: `0x8000` (20), `0x8001` (1), `0x8003` (16), `0x8006` (2), `0x804C` (1), `0x80F1` (2), `0x80F5` (2), `0x80F8` (2), `0x80FF` (2), `0x81DE` (1), `0x8341` (1), `0x83CF` (3)<br>`+3 A` caster: `0x1050283` (2), `0x105030C` (1), `0x1053326` (1), `0x1088356` (1), `0x10D026A` (1), `0x7FFFFFF8` (47)<br>`+7 A` target: `0x1050283` (2), `0x105030C` (1), `0x1053326` (1), `0x1073265` (1), `0x10742DF` (1), `0x1088356` (1), `0x10D026A` (1), `0x7FFFFFF8` (45)<br>`+11 D` action tag: `0x30303073` (8), `0x30727473` (2), `0x31303073` (1), `0x31727473` (2), `0x616C696B` (2), `0x6E69616D` (38) | Wait for event scheduler from fourth bank | 53 |
| `0xC7` | — | 15 | `+1 W` resource number: `0x8039` (1), `0x80DA` (6), `0x814F` (2)<br>`+3 A` caster: `0x1059325` (6), `0x105E305` (2), `0x108836C` (1)<br>`+7 A` target: `0x1059325` (6), `0x105E305` (2), `0x108836C` (1)<br>`+11 D` action tag: `0x31303073` (2), `0x31307473` (2), `0x32303073` (1), `0x32307473` (2), `0x33307473` (2) | Stop event scheduler from fourth bank | 9 |
| `0xC8` | — | 7 | `+1 W` zone: `0x8012..0x81F2` (24 distinct)<br>`+3 W` cell: `0x8000` (8), `0x8002` (5), `0x8003` (3), `0x8004` (5), `0x8005` (6), `0x8007` (3), `0x800B` (2), `0x800F` (2), `0x8013` (1), `0x802D` (1), `0x8032` (6), `0x8042` (1)<br>`+5 W` refresh markers: `0x7..0x8042` (13 distinct) | Open map window | 43 |
| `0xC9` | — | 1 | None | Resume game clock and zone keyframes | 17 |
| `0xCA` | — | 1 | None | End current request | 0 |
| `0xCB` | — | 1 | None | End current request | 0 |
| `0xCC` | Mode byte | By selector | Packed fields in the selector rows | Open info menu | 8,272 |
| `0xCC` | `0x00` | 10 | `+2 W` item ID; 0 closes the window: no occurrences<br>`+4 W` item extra-data word 0: no occurrences<br>`+6 W` item extra-data word 1: no occurrences<br>`+8 W` item extra-data word 2: no occurrences | Show item information with three extra values | 0 |
| `0xCC` | `0x01` | 10 | `+2 W` item ID; 0 closes the window: `0x0..0x80FE` (35 distinct)<br>`+4 W` item extra-data word 0: `0x1..0x875C` (39 distinct)<br>`+6 W` item extra-data word 1: `0x2..0x875D` (42 distinct)<br>`+8 W` item extra-data word 2: `0x0..0x8008` (33 distinct) | Show item information with three extra values | 8,183 |
| `0xCC` | `0x02` | 14 | `+2 W` linkshell item ID: no occurrences<br>`+4 W` red component: no occurrences<br>`+6 W` green component: no occurrences<br>`+8 W` blue component: no occurrences<br>`+10 W` comlink status byte: no occurrences<br>`+12 S` compressed linkshell name; first 15 bytes: no occurrences | Show linkshell information with colour, status and name | 0 |
| `0xCC` | `0x03` | 10 | `+2 W` item ID; 0 closes the window: `0x2` (1), `0x6` (1), `0xA` (1), `0x1002` (19), `0x1006` (3)<br>`+4 W` item extra-data word 0: `0x3` (1), `0x7` (1), `0xB` (1), `0x1003` (6), `0x1702` (8), `0x1705` (8)<br>`+6 W` item extra-data word 1: `0x4` (1), `0x8` (1), `0xC` (1), `0x1004` (6), `0x1703` (8), `0x1706` (8)<br>`+8 W` item extra-data word 2: `0x5` (1), `0x9` (1), `0xD` (1), `0x1005` (6), `0x1704` (8), `0x1707` (8) | Show alternate item information | 25 |
| `0xCC` | `0x10` | 6 | `+2 W` event level bound; low byte: `0x5` (2)<br>`+4 W` alternate mode; 0 off, nonzero on: `0x6` (2) | Open area selection | 2 |
| `0xCC` | `0x11` | 4 | `+2 V` destination: `0x2` (2) | Store area selection | 2 |
| `0xCC` | `0x20` | 4 | `+2 W` event item ID; 0 closes the menu: `0x2..0x8220` (14 distinct) | Open or close restricted event item menu | 60 |
| `0xCD` | — | 17 | `+1 W` resource number: `0x8000..0x8692` (369 distinct)<br>`+3 A` caster: `0x100D0D7..0x7FFFFFF8` (372 distinct)<br>`+7 A` target: `0x100D0D7..0x7FFFFFF8` (380 distinct)<br>`+11 D` action tag: `0x30303061..0xFEFEFE00` (280 distinct)<br>`+15 W` start frame: `0x8000..0x8041` (35 distinct) | Start event scheduler from fifth bank | 4,062 |
| `0xCE` | — | 15 | `+1 W` resource number: `0x8002..0x8127` (14 distinct)<br>`+3 A` caster: `0x7FFFFFF0` (3), `0x7FFFFFF8` (119)<br>`+7 A` target: `0x7FFFFFF0` (3), `0x7FFFFFF8` (119)<br>`+11 D` action tag: `0x30303073` (57), `0x31303073` (1), `0x6E6F6E6F` (20), `0x706F7473` (3), `0x796D666F` (3), `0x796D6C6B` (5), `0x796D6E6F` (33) | Wait for event scheduler from fifth bank | 122 |
| `0xCF` | — | 15 | `+1 W` resource number: `0x8009` (1)<br>`+3 A` caster: `0x7FFFFFF0` (1)<br>`+7 A` target: `0x7FFFFFF0` (1)<br>`+11 D` action tag: `0x30303073` (1) | Stop event scheduler from fifth bank | 1 |
| `0xD0` | — | 17 | `+1 W` resource number: `0x8000..0x859E` (319 distinct)<br>`+3 A` caster: `0x100A081..0x7FFFFFF8` (373 distinct)<br>`+7 A` target: `0x100A081..0x7FFFFFF8` (290 distinct)<br>`+11 D` action tag: `0x30303061..0xFEFEFE00` (441 distinct)<br>`+15 W` start frame: `0x8000..0x8032` (15 distinct) | Start event scheduler from sixth bank | 2,644 |
| `0xD1` | — | 15 | `+1 W` resource number: no occurrences<br>`+3 A` caster: no occurrences<br>`+7 A` target: no occurrences<br>`+11 D` action tag: no occurrences | Wait for event scheduler from sixth bank | 0 |
| `0xD2` | — | 15 | `+1 W` resource number: no occurrences<br>`+3 A` caster: no occurrences<br>`+7 A` target: no occurrences<br>`+11 D` action tag: no occurrences | Stop event scheduler from sixth bank | 0 |
| `0xD3` | Mode byte | By selector | Packed fields in the selector rows | Clear motion queues | 193 |
| `0xD3` | `0x00` | 6 | `+2 A` actor or tag: `0x1019184` (2), `0x1024081` (1), `0x1050283` (2), `0x1054397` (1), `0x105B370` (1), `0x106233A` (1), `0x106924D` (1), `0x106E28C` (1), `0x107823D` (1), `0x107B291` (2), `0x10B0230` (1), `0x10B6258` (4), `0x10B6264` (1), `0x10B8169` (1), `0x10F313D` (1), `0x10FC086` (2), `0x1100092` (1), `0x1100094` (6), `0x11000A8` (1), `0x110108F` (6), `0x1101090` (25), `0x11010A0` (1), `0x1102171` (2), `0x1102172` (6), `0x11051FB` (9), `0x11051FC` (3), `0x1105207` (1), `0x110B17F` (23), `0x110B181` (1), `0x110B182` (5), `0x110E31D` (2), `0x11111CF` (1), `0x11150C6` (5), `0x11150C8` (1), `0x11150CA` (2), `0x11150CC` (1), `0x11150CE` (3), `0x1119020` (20), `0x1119022` (5), `0x111902A` (1), `0x111A007` (15), `0x111A009` (1), `0x111A00A` (5), `0x111C01F` (6), `0x1123308` (3), `0x1123323` (2), `0x11250AD` (5), `0x7FFFFFF8` (2) | Fade skeleton motion queues 3 and 6 | 193 |
| `0xD4` | Mode byte | By selector | Packed fields in the selector rows | Configure query menu preview | 8,741 |
| `0xD4` | `0x00` | 8 | `+2 W` message: `0x8004..0x8080` (27 distinct)<br>`+4 W` initial choice: `0xC` (98), `0xD` (670), `0xF` (4), `0x11` (8), `0x2F` (98), `0x8000` (891), `0x8002` (10)<br>`+6 W` disabled mask: `0x6` (51), `0x7` (52), `0x8` (52), `0x9` (52), `0xA` (52), `0xB` (52), `0xC` (1,057), `0xD` (150), `0xE` (56), `0xF` (1), `0x10` (8), `0x30` (196) | Open map-preview query | 1,779 |
| `0xD4` | `0x01` | 8 | `+2 W` menu row index: `0xF..0x8026` (24 distinct)<br>`+4 W` map record kind: `0x8000` (1,002), `0x8002` (3), `0x8004` (3), `0x800C` (294), `0x800D` (2,601), `0x8012` (3), `0x801C` (51), `0x801E` (4), `0x801F` (3), `0x8024` (4), `0x808C` (4)<br>`+6 W` map marker ID: `0x22..0x806D` (74 distinct) | Set map-preview row | 3,972 |
| `0xD4` | `0x02` | 8 | `+2 W` message: `0xB..0x8577` (107 distinct)<br>`+4 W` initial choice: `0x0..0x801B` (46 distinct)<br>`+6 W` disabled mask: `0x0..0x8023` (42 distinct) | Open item-preview query | 511 |
| `0xD4` | `0x03` | 6 | `+2 W` menu row index: `0x0..0x8130` (122 distinct)<br>`+4 W` item ID: `0x0..0x82BE` (84 distinct) | Set item row | 2,356 |
| `0xD4` | `0x04` | 12 | `+2 W` menu row index: `0x3..0x805A` (24 distinct)<br>`+4 W` item ID: `0x0..0x1704` (15 distinct)<br>`+6 W` item extra-data word 0: `0x13..0x875C` (17 distinct)<br>`+8 W` item extra-data word 1: `0x14..0x875D` (17 distinct)<br>`+10 W` item extra-data word 2: `0x0..0x171A` (17 distinct) | Set item row with three extra values | 53 |
| `0xD4` | `0x05` | 12 | `+2 W` menu row index: `0x8000..0x8043` (20 distinct)<br>`+4 W` item ID: `0x1..0x1006` (16 distinct)<br>`+6 W` item extra-data word 0: `0x3..0x1703` (17 distinct)<br>`+8 W` item extra-data word 1: `0x4..0x1704` (17 distinct)<br>`+10 W` item extra-data word 2: `0x5..0x1705` (17 distinct) | Set alternate item row with three extra values | 70 |
| `0xD5` | — | 17 | `+1 W` resource number: `0x8000..0x833C` (58 distinct)<br>`+3 A` caster: `0x100B11E..0x7FFFFFF8` (71 distinct)<br>`+7 A` target: `0x100B11E..0x7FFFFFF8` (70 distinct)<br>`+11 D` action tag: `0x30303065..0xFEFEFE00` (72 distinct)<br>`+15 W` start frame: `0x8000` (4), `0x8001` (267), `0x8002` (2), `0x8003` (1), `0x800A` (1), `0x800B` (1), `0x8012` (3), `0x8017` (3) | Start event scheduler from seventh bank | 282 |
| `0xD6` | — | 15 | `+1 W` resource number: `0x800A` (1), `0x81A3` (2)<br>`+3 A` caster: `0x10D026B` (2), `0x10D026C` (1)<br>`+7 A` target: `0x10D026B` (2), `0x10D026C` (1)<br>`+11 D` action tag: `0x30306E69` (3) | Wait for event scheduler from seventh bank | 3 |
| `0xD7` | — | 15 | `+1 W` resource number: no occurrences<br>`+3 A` caster: no occurrences<br>`+7 A` target: no occurrences<br>`+11 D` action tag: no occurrences | Stop event scheduler from seventh bank | 0 |
| `0xD8` | Mode byte | By selector | Packed fields in the selector rows | Set entity event direction | 153 |
| `0xD8` | `0x00` | 6 | `+2 A` actor or tag: `0x10332B7` (1), `0x10430EF` (1), `0x104311E` (1), `0x1043123` (1), `0x1043131` (1), `0x1043132` (1), `0x105032B` (1), `0x10732A6` (1), `0x10732A7` (1), `0x10AF313` (2), `0x10F314E` (1), `0x10F4104` (2), `0x110A208` (1), `0x1119020` (1), `0x112337E` (2), `0x1123383` (2), `0x7FFFFFF8` (1) | Copy actor last rotation into event direction | 21 |
| `0xD8` | `0x01` | 8 | `+2 A` actor or tag: `0x100D0DB` (1), `0x10362B1` (1), `0x104311E` (1), `0x1043131` (1), `0x1043132` (1), `0x104F26A` (2), `0x105032B` (1), `0x10732A6` (1), `0x10732A7` (1), `0x107E214` (2), `0x10AD1C8` (1), `0x10AF313` (2), `0x10B50AA` (3), `0x10D0270` (1), `0x10F314E` (1), `0x10F4104` (5), `0x110A208` (1), `0x1119020` (4), `0x111902F` (1), `0x112337E` (2), `0x1123383` (2), `0x1123395` (1), `0x7FFFFFF8` (3)<br>`+6 W` x angle in 1/4096 turns: `0x0..0x8318` (19 distinct) | Set event x angle | 39 |
| `0xD8` | `0x02` | 8 | `+2 A` actor or tag: `0x100D0DB` (1), `0x10332DF` (1), `0x10332E0` (1), `0x10362B0` (1), `0x1043131` (1), `0x1043132` (1), `0x104F26A` (2), `0x105032B` (1), `0x10732A6` (1), `0x10732A7` (1), `0x107E214` (2), `0x10AD1C8` (1), `0x10AF313` (2), `0x10B50AA` (3), `0x10D0270` (1), `0x10EC15A` (1), `0x10EC15B` (1), `0x10F4104` (4), `0x1119020` (4), `0x111902F` (1), `0x1123395` (1), `0x7FFFFFF8` (1)<br>`+6 W` y angle in 1/4096 turns: `0x1..0x8121` (19 distinct) | Set event y angle | 33 |
| `0xD8` | `0x03` | 8 | `+2 A` actor or tag: `0x100D0DB` (1), `0x10320C5` (1), `0x10332B7` (1), `0x10430EF` (1), `0x104311E` (1), `0x1043123` (1), `0x1043131` (1), `0x1043132` (1), `0x104F26A` (2), `0x105032B` (1), `0x106F1CA` (2), `0x106F1DB` (4), `0x10732A6` (1), `0x10732A7` (1), `0x107E214` (2), `0x108F1CB` (1), `0x10A2165` (1), `0x10A2166` (4), `0x10A2167` (3), `0x10A216A` (3), `0x10AD1C8` (1), `0x10AF313` (2), `0x10B50AA` (3), `0x10D0270` (1), `0x10EC15A` (1), `0x10EC15B` (1), `0x10F314E` (1), `0x10F4104` (4), `0x1112219` (1), `0x1119020` (4), `0x111902F` (1), `0x1119058` (1), `0x111B01D` (1), `0x1123395` (1), `0x7FFFFFF8` (4)<br>`+6 W` z angle in 1/4096 turns: `0x2..0x82EB` (32 distinct) | Set event z angle | 60 |
| `0xD8` | `0x04` | 12 | `+2 A` actor or tag: no occurrences<br>`+6 W` x angle in 1/4096 turns: no occurrences<br>`+8 W` y angle in 1/4096 turns: no occurrences<br>`+10 W` z angle in 1/4096 turns: no occurrences | Set all event angles | 0 |
| `0xD9` | — | 2 | `+1 U` override byte: `0x0` (25), `0x1` (25) | Enable sound-limit override when byte is zero | 50 |
| `0xDA` | — | 3 | `+1 V` destination: `0x0` (1), `0xC` (1) | Store configuration value 67 | 2 |
| `0xDB..0xFF` | — | 1 opcode byte; no cursor advance | None | End current request | 0 |

| Opcode | Selector at +1 | Cursor advance in bytes | Arguments | Meaning | Records |
|---|---|---|---|---|---|
| `0x1F` | Other selectors | 0 | No additional operands | Apply ordinary ground-height correction; hold the instruction cursor | 0 |
| `0x31` | Other selectors | 0 | No additional operands | Apply ordinary ground-height correction; hold the instruction cursor | 0 |
| `0x43` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x46` | Other selectors | 2 | No additional operands | No effect; advance 2 bytes | 0 |
| `0x47` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x59` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x5A` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x5C` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x5F` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x60` | Other selectors | 2 | No additional operands | No effect; advance 2 bytes | 0 |
| `0x71` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x72` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x75` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x79` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x7A` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x7E` | Other selectors | Undefined: cursor advance comes from an uninitialized stack value | `+2 A` actor | No defined mount action | 0 |
| `0x87` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x88` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x8C` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0x9D` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xA6` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xA7` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xAB` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xAC` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xAE` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xAF` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xB0` | Other selectors | 0 | No additional operands | Clear the event mouth-animation actor index; hold the instruction cursor | 0 |
| `0xB1` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xB2` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xB3` | Other selectors | 2 | No additional operands | No effect; advance 2 bytes | 0 |
| `0xB4` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xB5` | Other modes | 0 | No additional operands | Hold the instruction cursor and yield | 0 |
| `0xB6` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xB7` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xBF` | Other selectors | 0 | `+2 W` read and discarded | Discard the resolved value; hold the instruction cursor | 0 |
| `0xC2` | Other selectors | 2 | No additional operands | No effect; advance 2 bytes | 0 |
| `0xC4` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xCC` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xD3` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xD4` | Other selectors | 0 | No additional operands | No effect; hold the instruction cursor | 0 |
| `0xD8` | Other selectors | 6 | `+2 A` actor | No direction change; advance 6 bytes | 0 |

For opcode `0x60`, other selectors have no effect and advance two bytes.
For `0xB3`, other selectors have no effect and advance two bytes.
For `0xC2`, other selectors have no effect and advance two bytes.
For `0xD8`, other selectors have no effect and advance six bytes.
Other unlisted selectors hold the cursor, except `0x46`, which advances two bytes, and `0x7E`.
For `0x7E` selectors 9..255, an unwritten stack word supplies the cursor advance.
That advance has no fixed value.
Selectors `0xB1/03` and `/04` read only their two-byte opcode/selector prefix and leave the cursor unchanged.
Opcode `0xB5` mode 0 advances four bytes and yields. Other modes hold its cursor and yield.
Opcodes `0xA8` and `0xB9` accept modes 0 and 1; other modes have no effect at the same encoded length.
Opcode `0xAD` uses low-nibble values 0..9 only when its high nibble is zero; other values have no effect.
Opcode `0x72/00` has four encoded bytes; a read-queue failure skips ten bytes to pass the following weather-read instruction.
Opcode `0x75/02` advances two bytes after sending; its variable word starts four bytes before its opcode.
Opcode `0xB2/00` reads its variable word at +1, overlapping the selector; byte +3 is unused.

### Action kinds and NPC status

Opcode `0xAD` accepts these action-kind bytes; the action tag is `main`.

| Value | Meaning | Records |
|---|---|---|
| 0 | Item-effect scheduler | 1,470 |
| 1 | Magic with message | 0 |
| 2 | Actor task at action number plus 4412 | 119 |
| 3 | First event scheduler bank | 2 |
| 4 | Second event scheduler bank | 8 |
| 5 | Third event scheduler bank | 2 |
| 6 | Fourth event scheduler bank | 0 |
| 7 | Fifth event scheduler bank | 0 |
| 8 | Sixth event scheduler bank | 0 |
| 9 | Seventh event scheduler bank | 0 |
| 10..255 | No effect | 0 |

Opcode `0x95` takes the low two bits of its resolved value and overrides the actor's server NPC status.
All 287 operands read reference values directly.

| Value | Meaning | Records |
|---|---|---|
| 0 | Ordinary NPC status selection | 137 |
| 1 | Select the race-based skeleton constructor where the entity's actor-creation path uses NPC status | 54 |
| 2 | Select idle tags `dft ` and `df1 `, walk tag `ark ` and run tag `hsr ` | 78 |
| 3 | Enable the default `@scd` scheduler path for attached actors outside status 34 | 18 |

Opcode `0x96` removes the override and restores the server's NPC status.
Opcode `0x59/07` and `/08` select actor background-lighting mode through the work value.
The actor stores all 32 bits; its lighting readers distinguish zero from nonzero.
Body and head turn-rate values in `0x59` use 100 for the normal rate; zero also selects that normal rate.
Opcode `0x97` sets wind power to `(base + random_integer % width) * 0.0025` during the active wind phase.
All 179 instructions read base 0 and width 1, so their active wind power is zero.

The `0xAE/03` mouth-motion selector resolves to these values; its word is a variable ID, not the selector itself.

| Value | Meaning | Records |
|---|---|---|
| 0 | Use mouth-motion tag `mou4` | 0 |
| 1 | Use mouth-motion tag `kut4` | 61 |
| All other signed 32-bit values | No effect | 0 |

Opcode `0xAC/04` ORs the following resolved flag bits into the actor’s existing placement flags.
These are bit flags: each number is the sum of the masks of the bits that are on.
All four stored operands resolve to zero, so they leave the flags unchanged.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x00000001` | Hold NPC network position updates; allow server-position restoration when event mode bit 15 is set | 0 |
| 1 | `0x00000002` | Bit 1 is carried with actor placement flags. Position-update and position-restoration tests use bit 0 only. | 0 |
| 2–31 | `0xFFFFFFFC` | Masked off by 0xAC/04 before it updates actor placement flags. Always clear in installed operands. | 0 |

### Local event-mode flags

Opcode `0x38` reads a work value, sets bit 13, and stores the low 16 bits.
These are bit flags: each number is the sum of the masks of the bits that are on. See local event-mode flag bits below.
These flags combine with the server's event flags while the event runs.
All 6,163 operands read reference values directly. Counts below include the forced bit 13.

| Bit | Mask | Meaning when set | Records with bit set |
|---|---|---|---|
| 0 | `0x0001` | Restore saved player position when the event ends | 5,928 |
| 1 | `0x0002` | Hide players outside the event | 5,971 |
| 2 | `0x0004` | Copy event actor transforms back into entity positions | 22 |
| 3 | `0x0008` | No effect in local event mode | 811 |
| 4 | `0x0010` | Hide server NPCs outside the event | 5,167 |
| 5 | `0x0020` | Suppress incoming scheduler actions involving event actors | 0 |
| 6 | `0x0040` | Suppress incoming server dialogue messages | 0 |
| 7 | `0x0080` | No effect in local event mode | 420 |
| 8 | `0x0100` | No effect in local event mode | 4 |
| 9 | `0x0200` | Keep event actor colour instead of resetting to neutral | 0 |
| 10 | `0x0400` | Suppress incoming battle actions involving event actors | 6 |
| 11 | `0x0800` | Suppress incoming scheduler actions during an event | 21 |
| 12 | `0x1000` | Allow local-player magic/action processing during an event | 0 |
| 13 | `0x2000` | Ignore server event-off mode 0 | 6,163 |
| 14 | `0x4000` | No effect in local event mode | 0 |
| 15 | `0x8000` | Restore entities from server positions when the event ends | 1 |

Bits 5, 6, 9, 12 and 14 are never set by these stored operands.
For example, `0x0013 = 0x0001 + 0x0002 + 0x0010` restores the player position and hides outside players and NPCs; the opcode also sets `0x2000`.

### Immediate flag bits

Bit flags: each number is the sum of the masks of the bits that are on. See command bits below.
For example, opcode `0x22` with byte `1 = 0x01` hides the actor; byte 0 shows it.

These commands copy bit 0 of their byte at +1. A clear bit reverses the named setting.
Ground-height correction keeps an actor on the terrain below it.

| Opcode | Bit | Mask | Meaning when set | Records with bit set |
|---|---|---|---|---|
| `0x22` | 0 | `0x01` | Hide own actor | 3,937 |
| `0x2F` | 0 | `0x01` | Set actor event-sleep flag | 4,387 |
| `0x33` | 0 | `0x01` | Disable own ground-height correction | 1,545 |
| `0x4E` | 0 | `0x01` | Hide actor | 10,449 |
| `0x61` | 0 | `0x01` | Enable own footstep sound | 122 |
| `0x74` | 0 | `0x01` | Suppress own magic scheduler | 0 |
| `0x86` | 0 | `0x01` | Suppress heading reaction | 83 |
| `0x92` | 0 | `0x01` | Hide actor name | 19,480 |
| `0x94` | 0 | `0x01` | Disable screen culling | 15,541 |
| `0xA4` | 0 | `0x01` | Force actor alpha to 1 | 384 |
| `0xA5` | 0 | `0x01` | Hide actor shadow | 319 |
| `0x59/05` (+6) | 0 | `0x01` | Disable actor ground-height correction | 2,431 |
| All commands above | 1..7 | `0xFE` | No effect; never set in these operands | 0 |

For `0x20`, byte 0 releases player control and byte 1 locks it; both occur in the files.
For `0x69`, zero unmutes the selected sound groups and nonzero mutes them.
For `0x7C` and `0x81`, zero disables mouth animation or blinking; nonzero enables it.
For `0x9E`, zero closes the command gate and nonzero opens it.
For `0xD9`, zero enables the event sound-limit override and nonzero disables it.
Opcode `0xB4/05` accepts byte 0 to set event-message input pending and 1 to clear it; other values have no effect.
Opcode `0xB4/06` maps its mode byte 0 to query mode 1, 1 to mode 0, and 2 to mode 2; other values have no effect.
Opcode `0xC0` copies bit 0 of its resolved work value to simple-shadow suppression; upper bits have no effect.

### Map transitions

Opcode `0xB4/14` uses image pixels for its center, rather than world coordinates.
Its scale multiplies the map's default scale; its rate controls progress per frame at 60 fps.
The transition mode's low seven bits select 0 to hold, 1 for constant progress, 2 to slow down, or 3 to speed up.
Other low-seven-bit values hold progress. Bit 7 also starts a fade to zero alpha.

Counts below cover 391 operands that directly read reference values. One further instruction reads work variable `0x0004`; its transition mode depends on the event.

| Low-seven-bit mode | Meaning | Records |
|---|---|---|
| 0 | Hold the current progress | 0 |
| 1 | Advance at constant speed | 387 |
| 2 | Slow toward the target | 4 |
| 3 | Speed up toward the target | 0 |
| 4–127 | Hold the current progress | 0 |

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 7 | `0x80` | Start fading the map to transparent | 70 |

The mode word combines a numeric selector and a flag. For example, `129 = 0x01 + 0x80` advances at constant speed while fading out (70 instructions).
A nonpositive rate applies the target center and scale immediately.

### Query choice masks

Opcodes `0x24`, `0xD4/00`, and `0xD4/02` use the same disabled-choice mask.
Bit flags: each number is the sum of the masks of the bits that are on. See query choice bits below.
Counts cover 48,472 operands that directly read reference values across all files; 23,065 operands read mutable work values, whose mask depends on the event.
Choices are numbered from zero in their [dialog message](Dialog.md). Set bits omit choices; they do not create a grey menu entry.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x00000001` | Omit choice 0 (the first choice) | 47 |
| 1 | `0x00000002` | Omit choice 1 (the 2th choice) | 49 |
| 2 | `0x00000004` | Omit choice 2 (the 3th choice) | 83 |
| 3 | `0x00000008` | Omit choice 3 (the 4th choice) | 28 |
| 4 | `0x00000010` | Omit choice 4 (the 5th choice) | 26 |
| 5 | `0x00000020` | Omit choice 5 (the 6th choice) | 24 |
| 6 | `0x00000040` | Omit choice 6 (the 7th choice) | 18 |
| 7 | `0x00000080` | Omit choice 7 (the 8th choice) | 11 |
| 8 | `0x00000100` | Omit choice 8 (the 9th choice) | 12 |
| 9 | `0x00000200` | Omit choice 9 (the 10th choice) | 14 |
| 10 | `0x00000400` | Omit choice 10 (the 11th choice) | 131 |
| 11 | `0x00000800` | Omit choice 11 (the 12th choice) | 28 |
| 12 | `0x00001000` | Omit choice 12 (the 13th choice) | 9 |
| 13 | `0x00002000` | Omit choice 13 (the 14th choice) | 9 |
| 14 | `0x00004000` | Omit choice 14 (the 15th choice) | 5 |
| 15 | `0x00008000` | Omit choice 15 (the 16th choice) | 1 |
| 16 | `0x00010000` | Omit choice 16 (the 17th choice) | 4 |
| 17 | `0x00020000` | Omit choice 17 (the 18th choice) | 1 |
| 18 | `0x00040000` | Omit choice 18 (the 19th choice) | 1 |
| 19 | `0x00080000` | Omit choice 19 (the 20th choice) | 1 |
| 20 | `0x00100000` | Omit choice 20 (the 21th choice) | 1 |
| 21 | `0x00200000` | Omit choice 21 (the 22th choice) | 1 |
| 22 | `0x00400000` | Omit choice 22 (the 23th choice) | 3 |
| 23 | `0x00800000` | Omit choice 23 (the 24th choice) | 3 |
| 24 | `0x01000000` | Omit choice 24 (the 25th choice) | 0 |
| 25 | `0x02000000` | Omit choice 25 (the 26th choice) | 0 |
| 26 | `0x04000000` | Omit choice 26 (the 27th choice) | 0 |
| 27 | `0x08000000` | Omit choice 27 (the 28th choice) | 0 |
| 28 | `0x10000000` | Omit choice 28 (the 29th choice) | 0 |
| 29 | `0x20000000` | Omit choice 29 (the 30th choice) | 0 |
| 30 | `0x40000000` | Omit choice 30 (the 31th choice) | 1 |
| 31 | `0x80000000` | Omit choice 31 and every later choice; signed shifts keep the sign bit set | 0 |

For example, stored mask `3 = 0x1 + 0x2` omits each choice whose bit is set (3 direct-reference operands).

### Sound group masks

Opcode `0x69` resolves its counted group-mask operands through a reference value (295 instructions).

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Effect volume | 155 |
| 1 | `0x2` | System volume | 87 |
| 2 | `0x4` | Zone volume | 144 |
| 3 | `0x8` | All sound elements | 109 |
| 4 | `0x10` | Chat-cue gain | 26 |
| 5..31 | `0xFFFFFFE0` | No effect; never set in these operands | 0 |

Bit flags: each number is the sum of the masks of the bits that are on. See sound group bits above.
For example, `0x1F = 0x01 + 0x02 + 0x04 + 0x08 + 0x10` selects all defined masks (24 instructions); bit 4 includes chat-cue gain.

Opcode `0x6A` resolves its counted group-mask operands through a reference value (586 instructions).

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Effect fade | 423 |
| 1 | `0x2` | System fade | 418 |
| 2 | `0x4` | Zone fade | 480 |
| 3 | `0x8` | All four channel fades | 358 |
| 4 | `0x10` | No effect | 9 |
| 5..31 | `0xFFFFFFE0` | No effect; never set in these operands | 0 |

Bit flags: each number is the sum of the masks of the bits that are on. See sound group bits above.
For example, `0x1F = 0x01 + 0x02 + 0x04 + 0x08 + 0x10` selects all defined masks (4 instructions); bit 4 has no effect on fades.

Opcode `0x6A` scales volume by 0.001 before starting the fade.

### Conditions and indexed data

Opcode `0x02` tests the low nibble of its condition byte and jumps to `P` when the condition fails.
The upper nibble does not affect its comparison.

| Low nibble | Continue when | Records |
|---|---|---|
| 0 | `left == right` | 733,694 |
| 1 | `left != right` | 36,736 |
| 2 | `left > right` | 102,185 |
| 3 | `left < right` | 30,801 |
| 4 | `left >= right` | 21,525 |
| 5 | `left <= right` | 12,732 |
| 6 or 9 | `(left & right) != 0` | 0 |
| 7 | `left != right` | 0 |
| 8 | `(left &#124; right) != 0` | 0 |
| 10 | `(~left & right) != 0` | 0 |
| 11..15 | Never; always jump | 0 |

String comparisons in `0x9D/08` and `/09` use low-nibble 0 for equal and 1 for unequal; other values take the branch.
For indexed operand tables, element `i` occupies two bytes and names a variable or reference value.
For indexed string reads, element `i` occupies 16 literal bytes.
String-table writes instead read a destination variable ID at `table + 16*i`, then write four work slots.
The bounded forms substitute index zero when a nonzero signed bound is less than or equal to the signed index.
Pointer slots retain both a data pointer and that table's reference-value pointer.
The client has 64 pointer slots.

### StorageSlipEntryArray

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `entries` | `uint16_t[192]` | Ordered operands selecting item IDs for one storage slip. | Bit 15 set in every word; low 15 bits select the companion block's reference table. Exactly 192 entries per slip; 126,720 words across the 20 zone/subzone tables, `0x8000..0x901D`, 4,094 distinct values. Reference value zero means an empty entry. All nonempty entries precede empty entries. |

## Reading it

1. Read the block count and its array of four-byte sizes.
2. Start the first block immediately after that array.
3. Read the event count, offset array, ID array, reference header, reference values, and bytecode-size word in order.
4. Read the declared bytecode bytes and preserve the `0xFF` alignment bytes.
5. Advance to the next block by its directory size.
6. For instructions, start at an event offset and follow control flow; keep inline tables as data.

Save this as `events.py` and run `python events.py path/to/file.DAT`.

```python
from pathlib import Path
import struct
import sys

def read_events(data):
    def u16(at): return struct.unpack_from("<H", data, at)[0]
    def u32(at): return struct.unpack_from("<I", data, at)[0]
    count = u32(0)
    cursor = 4 + 4 * count
    assert cursor <= len(data)
    blocks = []
    for index in range(count):
        size = u32(4 + 4 * index)
        end = cursor + size
        assert size >= 16 and size % 4 == 0 and end <= len(data)
        actor, events = u32(cursor), u32(cursor + 4)
        refs_at = cursor + 8 + 4 * events
        assert refs_at + 4 <= end
        offsets = [u16(cursor + 8 + 2 * i) for i in range(events)]
        ids = [u16(cursor + 8 + 2 * events + 2 * i) for i in range(events)]
        refs_count = u16(refs_at)
        assert u16(refs_at + 2) == 0
        code_size_at = refs_at + 4 + 4 * refs_count
        assert code_size_at + 4 <= end
        refs = [u32(refs_at + 4 + 4 * i) for i in range(refs_count)]
        code_at, code_size = code_size_at + 4, u32(code_size_at)
        assert code_at + code_size <= end
        code = data[code_at:code_at + code_size]
        tail = data[code_at + code_size:end]
        assert tail == b"\xFF" * (-code_size % 4)
        blocks.append((actor, offsets, ids, refs, code))
        cursor = end
    assert cursor == len(data)
    return blocks

if __name__ == "__main__":
    for actor, offsets, ids, refs, code in read_events(Path(sys.argv[1]).read_bytes()):
        print(f"{actor:08X}: {len(ids)} events, {len(refs)} constants, {len(code)} code bytes")
```

### File selection

| Event-file selector | DAT file ID |
|---|---|
| `0..255` | `5820 + selector` |
| `256..999` | `84735 + selector` |
| `1000..1999` | `56881 + selector` |
| `2000..65535` | `65611 + selector` |

First choose a 16-bit event-file selector.
Subzone numbers 1000..1299 take precedence and select `subzone + 1000`.
Otherwise, matching primary and alternate selectors use the primary selector.
Different selectors use `alternate + 1000`, reduced to 16 bits.
Both event data and event messages use this selected number.
For different selectors, an alternate value `X` below 1000 gives event file ID `57881 + X`.
The matching English message file ID is `57945 + X`; the subzone override must be absent.
The selected file is read as plain event data; the separate event-message buffer has its own decoding path.
Packet reference: [XiPackets](https://github.com/atom0s/XiPackets) packet `0x0032`, AGPL-3.0.

### Storage slip table

Porter Moogle storage lists are inline data in these scripts.
The item lists are in [Storage slips](../Tables/StorageSlips.md).

#### Where it is

The companion actor is the Porter Moogle actor plus one in all 20 matching name tables: 18 zones and subzones 1025 and 1026.
Its request tag 5 chooses one of 33 slip arrays.
Each companion block is 29,828 bytes: 6 events, 4,126 reference values, and 13,282 bytecode/data bytes.

#### Layout

| Part | Content |
|---|---|
| `referenceValues[0]` | Zero, used for empty entries |
| `referenceValues[1..32]` | Slip indexes 1..32 |
| `referenceValues[33]` | 192 entries per slip |
| `referenceValues[34..4125]` | Item IDs |
| Bytecode `0x262 + 0x180*s` | Slip index `s` array, 192 two-byte reference operands |

The slip index is zero-based; the displayed slip number is index plus one.
The Porter Moogle's own operand table supplies its slip item ID, `29312 + s`.
In Lower Jeuno, block 208 holds that table at bytecode `0x0951`; Mog Garden uses `0x0952`.

#### How the client reads it

The retrieve event copies the six item-mask parameters to local work, selects the slip from parameter 7, and requests the companion.
The companion selects a table pointer with `0x9D/02` and shares its reference values with that pointer.
The Porter Moogle waits for the request, then tests each parameter bit with `0x3E` and reads the matching operand using `0x9D/03`.
Item-preview rows use `0xD4/03`.
The menu pages hold 16 selectable items each.

#### Proven mapping

Bit `b` of parameter `d` selects entry `k = 32*d + b`, for `d = 0..5`, `b = 0..31`.
Read as 24 little-endian bytes, entry `k` is bit `k & 7` of byte `k >> 3`.
Selecting a displayed item sends its zero-based ordinal among the set bits in bit order: `(page - 1)*16 + row - 1`.
An empty table entry is skipped; setting a bit for an empty entry still advances the script's bit counter.

#### Extracting the table

The program below finds the Porter Moogle by its name, finds its retrieve event by decoding its requests and bit tests, and interprets the scripts.
It executes the companion request using separate local work and shared zone work and pointer slots.
It prints nonempty entries as TSV and compares every Porter Moogle zone before printing the table.
In a .NET 10 console project named `SlipProgram`, replace `Program.cs` with the code below and run:

```text
dotnet run --project SlipProgram.csproj -- "<install root>" "<unpacked client image>" > slips.tsv
```

#### Assumptions

The program uses English `Porter Moogle` names and the zone-to-file rules above.
It requires one Porter Moogle block and one matching retrieve event in each included zone.
It checks an unpacked image's SHA-256 before using its instruction definitions; it reads the image as bytes.
It rejects unset work-value reads, unsupported instructions, ambiguous request links, and different decoded tables.
Messages, facing, cancellation flags, and request cancellation are omitted from its numeric work simulation.
The companion request runs synchronously because the retrieve script waits for it.

#### Validation

All 20 zone/subzone tables produce 33 slips of 192 entries, with 4,093 nonempty entries and no zero gap before a slip's last item.
Each zone/subzone table checks 583 played selections, for 11,660 selections in total.
The table hash is `b8cbefbd7dbae98d505464cd312e916b5e8e855a610781b8c4f00fadb7f261c3`.
The linked Storage slips table has 4,088 rows; all still match.
Slip 31 now also has these five entries:

| Entry | Item ID |
|---|---|
| 86 | 3758 |
| 87 | 22238 |
| 88 | 18889 |
| 89 | 3761 |
| 90 | 18835 |

#### Program

```csharp
// Determine the Porter Moogle storage-slip item lists of a FINAL FANTASY XI install by executing the
// event scripts with the retail client's event-VM semantics.
// No byte signature is assumed: the Porter Moogle is found by name, the retrieve event and the
// companion request by decoding, and the table by running the script.
// Usage: dotnet run --project SlipProgram.csproj -- "<install root>" "<unpacked image>" > slips.tsv
// The TSV goes to standard output; the provenance report and the summary go to standard error.
// Any failure prints "FAIL: ..." and exits with code 1.
using System.Security.Cryptography;
using System.Text;

const string VerifiedDllSha256 = "34a639904248b761aaaaba62ce480c7817ab81e53499a79f555018b1a4aee145";

string? rootArg = args.FirstOrDefault(a => !a.StartsWith("--"));
if (rootArg is null)
{
    Console.Error.WriteLine("usage: SlipTableVm install-root unpacked-image");
    return 1;
}
string root = rootArg;
if (args.Length != 2) throw new ArgumentException("Supply install root and unpacked image.");
var log = Console.Error;
try
{
    var install = new Install(root);
    string dllSha = Install.Sha256(File.ReadAllBytes(args[1]));
    log.WriteLine($"# unpacked image SHA-256 {dllSha}");
    if (dllSha != VerifiedDllSha256)
    {
            throw new VmFailure($"Unpacked image does not match ({VerifiedDllSha256}); the instruction table must be re-derived from this client");
    }
    foreach (var (path, sha) in install.TableHashes) log.WriteLine($"# table {path} SHA-256 {sha}");

    var zones = new List<ZoneTable>();
    foreach (int zone in Enumerable.Range(0, 512).Concat(Enumerable.Range(1000, 300)))
    {
        int namesId = zone >= 1000 ? 66911 + zone : zone < 256 ? 6720 + zone : 86235 + zone; // 0x10095470
        int eventsId = zone >= 1000 ? 66611 + zone : zone < 256 ? 5820 + zone : 84735 + zone; // subzone selector = zone + 1000
        string? namesPath = install.PathOf(namesId), eventsPath = install.PathOf(eventsId);
        if (namesPath is null || eventsPath is null) continue;
        byte[] namesData = File.ReadAllBytes(namesPath);
        var names = EntityNames.Read(namesData);
        if (names.Count == 0 || names[0].Name != "none" || names[0].Id != 0) continue; // not an entity-name file
        var porters = names.Where(n => n.Name == "Porter Moogle").ToList();
        if (porters.Count == 0) continue;
        if (porters.Count > 1)
            throw new VmFailure($"zone {zone}: {porters.Count} entities named \"Porter Moogle\" in {namesPath}");
        byte[] eventData = File.ReadAllBytes(eventsPath);
        var blocks = EventFile.Read(eventData, eventsPath);
        var porterBlocks = blocks.Where(b => b.Actor == porters[0].Id).ToList();
        if (porterBlocks.Count != 1)
            throw new VmFailure($"zone {zone}: {porterBlocks.Count} event blocks have the Porter Moogle's actor 0x{porters[0].Id:X8} in {eventsPath}");
        var table = SlipExtractor.Extract(zone, blocks, porterBlocks[0]);
        table.NamesPath = namesPath; table.NamesSha = Install.Sha256(namesData);
        table.EventsPath = eventsPath; table.EventsSha = Install.Sha256(eventData); table.EventsId = eventsId;
        zones.Add(table);
    }
    if (zones.Count == 0) throw new VmFailure("no zone has an entity named \"Porter Moogle\"");

    log.WriteLine("# zone\tevent file\tpath\tSHA-256\tnames SHA-256\tporter block/actor\tretrieve event\tcompanion block/actor/tag\tslip variable\tslips\tentries\tnon-empty\toptions checked\ttable SHA-256");
    foreach (var z in zones)
        log.WriteLine($"# {z.Zone}\t{z.EventsId}\t{z.EventsPath}\t{z.EventsSha}\t{z.NamesSha}\t{z.PorterBlock}/0x{z.PorterActor:X8}\t" +
            $"0x{z.RetrieveEventId:X4} (event {z.RetrieveEventIndex})\t{z.CompanionBlock}/0x{z.CompanionActor:X8}/{z.CompanionTag}\t" +
            $"0x{z.SlipVariable:X4}\t{z.Slips.Count}\t{z.EntriesPerSlip}\t{z.NonEmpty}\t{z.OptionsChecked}\t{z.TableHash}");

    var first = zones[0];
    var different = zones.Where(z => z.TableHash != first.TableHash).ToList();
    if (different.Count > 0)
    {
        foreach (var z in different)
            foreach (var line in ZoneTable.Differences(first, z).Take(50)) log.WriteLine($"# DIFF zone {first.Zone} vs {z.Zone}: {line}");
        throw new VmFailure($"{different.Count} Porter Moogle zone(s) decode to a different table than zone {first.Zone}");
    }

    var sb = new StringBuilder("slip_number\tslip_item_id\tentry_index\titem_id\n");
    foreach (var slip in first.Slips)
        for (int entry = 0; entry < slip.Entries.Length; entry++)
            if (slip.Entries[entry] != 0)
                sb.Append($"{slip.Index + 1}\t{slip.ItemId}\t{entry}\t{slip.Entries[entry]}\n");
    Console.Out.Write(sb.ToString());

    foreach (var slip in first.Slips)
    {
        int last = Array.FindLastIndex(slip.Entries, e => e != 0);
        for (int entry = 0; entry < last; entry++)
            if (slip.Entries[entry] == 0)
                log.WriteLine($"# ZERO-ENTRY slip index {slip.Index} entry {entry}: empty entry below the last non-empty one; a set bit here shifts the option ordinals");
    }
    log.WriteLine($"# summary: {zones.Count} Porter Moogle zones, all identical (table SHA-256 {first.TableHash}); " +
        $"{first.Slips.Count} slips x {first.EntriesPerSlip} entries, {first.NonEmpty} non-empty; " +
        $"bit -> entry mapping {first.BitMapping}; option sent = 0-based ordinal among set bits ({zones.Sum(z => z.OptionsChecked)} selections checked); zero entries below a slip's last item: {first.ZeroGaps}");
    return 0;
}
catch (VmFailure e)
{
    log.WriteLine($"FAIL: {e.Message}");
    return 1;
}

sealed class VmFailure(string message) : Exception(message);
sealed class NoCaseException() : Exception("no slip case");

/// <summary>File id -> ROM path through VTABLE (volume byte per id) and FTABLE (u16: folder &lt;&lt; 7 | file).</summary>
sealed class Install
{
    readonly string root;
    readonly List<(byte[] V, byte[] F, string Rom)> volumes = new();
    public readonly List<(string Path, string Sha)> TableHashes = new();
    public Install(string root)
    {
        this.root = root;
        for (int volume = 1; volume <= 9; volume++)
        {
            string rom = volume == 1 ? "ROM" : $"ROM{volume}";
            string vt = volume == 1 ? Path.Combine(root, "VTABLE.DAT") : Path.Combine(root, rom, $"VTABLE{volume}.DAT");
            string ft = volume == 1 ? Path.Combine(root, "FTABLE.DAT") : Path.Combine(root, rom, $"FTABLE{volume}.DAT");
            if (!File.Exists(vt) || !File.Exists(ft)) continue;
            byte[] v = File.ReadAllBytes(vt), f = File.ReadAllBytes(ft);
            volumes.Add((v, f, rom));
            TableHashes.Add((vt, Sha256(v)));
            TableHashes.Add((ft, Sha256(f)));
            volumeIds.Add(volume);
        }
        if (volumes.Count == 0) throw new VmFailure($"no VTABLE.DAT under {root}");
    }
    readonly List<int> volumeIds = new();
    public string? PathOf(int fileId)
    {
        for (int i = 0; i < volumes.Count; i++)
        {
            var (v, f, rom) = volumes[i];
            if (fileId >= v.Length || v[fileId] != volumeIds[i] || fileId * 2 + 1 >= f.Length) continue;
            int entry = f[fileId * 2] | f[fileId * 2 + 1] << 8;
            string p = Path.Combine(root, rom, (entry >> 7).ToString(), $"{entry & 0x7F}.DAT");
            return File.Exists(p) ? p : null;
        }
        return null;
    }
    public static string Sha256(byte[] data) => Convert.ToHexString(SHA256.HashData(data)).ToLowerInvariant();
}

/// <summary>EntityNames rows: char name[24]; u32 tail; u32 entity number (0x10095470).</summary>
static class EntityNames
{
    public static List<(string Name, uint Id)> Read(byte[] d)
    {
        var rows = new List<(string, uint)>();
        for (int at = 0; at + 0x20 <= d.Length; at += 0x20)
        {
            int end = Array.IndexOf(d, (byte)0, at, 24);
            if (end < 0) end = at + 24;
            rows.Add((Encoding.ASCII.GetString(d, at, end - at), BitConverter.ToUInt32(d, at + 0x1C)));
        }
        return rows;
    }
}

/// <summary>One actor's event block, laid out as 0x100BD290 reads it.</summary>
sealed class Block
{
    public int Index; public uint Actor; public ushort[] EventOffsets = []; public ushort[] EventIds = [];
    public uint[] References = []; public byte[] Code = []; public string File = "";
    public string Where(int off) => $"{File} block {Index} offset 0x{off:X4}";
    public int Word(int at)
    {
        if (at < 0 || at + 2 > Code.Length) throw new VmFailure($"read past the bytecode ({Where(at)})");
        return Code[at] | Code[at + 1] << 8;
    }
    public uint Dword(int at)
    {
        if (at < 0 || at + 4 > Code.Length) throw new VmFailure($"read past the bytecode ({Where(at)})");
        return BitConverter.ToUInt32(Code, at);
    }
}

static class EventFile
{
    /// <summary>u32 blockCount; u32 blockSize[blockCount]; blocks back to back (0x100AEF90).</summary>
    public static List<Block> Read(byte[] d, string file)
    {
        var blocks = new List<Block>();
        if (d.Length < 4) throw new VmFailure($"{file}: shorter than the block count");
        int count = BitConverter.ToInt32(d, 0);
        long start = 4 + 4L * count;
        if (count < 0 || start > d.Length) throw new VmFailure($"{file}: size table does not fit");
        for (int i = 0; i < count; i++)
        {
            int size = BitConverter.ToInt32(d, 4 + 4 * i);
            if (size < 0 || start + size > d.Length) throw new VmFailure($"{file}: block {i} crosses the file end");
            var b = Parse(d.AsSpan((int)start, size), i, file);
            if (b is not null) blocks.Add(b);
            start += size;
        }
        return blocks;
    }

    // u32 actor; u32 eventCount (low 16 bits); u16 eventOffset[n]; u16 eventId[n]; u16 referenceCount; u16 skipped;
    // u32 referenceValue[referenceCount]; u32 bytecodeSize (not read by the client); bytecode to the block end.
    static Block? Parse(ReadOnlySpan<byte> s, int index, string file)
    {
        if (s.Length < 16) return null;
        int n = BitConverter.ToInt32(s[4..]) & 0xFFFF;
        int refAt = 8 + 4 * n;
        if (refAt + 4 > s.Length) return null;
        int refCount = BitConverter.ToUInt16(s[refAt..]);
        int codeAt = refAt + 4 + 4 * refCount + 4;
        if (codeAt > s.Length) return null;
        var b = new Block { Index = index, Actor = BitConverter.ToUInt32(s), File = file };
        b.EventOffsets = new ushort[n]; b.EventIds = new ushort[n];
        for (int e = 0; e < n; e++) { b.EventOffsets[e] = BitConverter.ToUInt16(s[(8 + 2 * e)..]); b.EventIds[e] = BitConverter.ToUInt16(s[(8 + 2 * n + 2 * e)..]); }
        b.References = new uint[refCount];
        for (int r = 0; r < refCount; r++) b.References[r] = BitConverter.ToUInt32(s[(refAt + 4 + 4 * r)..]);
        b.Code = s[codeAt..].ToArray();
        return b;
    }
}

/// <summary>Instruction lengths from the client's handlers (dispatch 0x100BC370, table 0x100BCA50).
/// An opcode or sub-op that is not listed fails; a length is never guessed.</summary>
static class Isa
{
    public static int Length(Block b, int off)
    {
        if (off < 0 || off >= b.Code.Length) throw new VmFailure($"instruction outside the bytecode ({b.Where(off)})");
        byte op = b.Code[off];
        int sub = off + 1 < b.Code.Length ? b.Code[off + 1] : -1;
        int? n = op switch
        {
            0x00 => 1, 0x01 => 3, 0x02 => 8, 0x03 => 5, 0x05 => 3, 0x06 => 3, 0x07 => 5, 0x0B => 3, 0x0C => 3,
            0x14 => 5, 0x15 => 5, 0x1A => 3, 0x1B => 1, 0x1C => 3, 0x1D => 3, 0x1E => 5, 0x21 => 1, 0x23 => 1,
            0x24 => 7, 0x25 => 1, 0x27 => 7, 0x29 => 7, 0x2A => 6, 0x3C => 7, 0x3D => 7, 0x3E => 7, 0x3F => 7,
            0x40 => 9, 0x42 => 1, 0x48 => 3, 0x93 => 3,
            0x43 => sub is 0 or 1 ? 2 : null,
            0x7A => sub switch { 0 => 6, 1 => 7, 2 => 6, 3 => 2, 4 => 8, 5 => 6, _ => null },
            0x9D => sub switch { 0 or 1 or 3 or 4 or 5 or 6 => 8, 2 => 6, 0xC => 8, 0xA or 0xB or 0xD or 0xE or 0xF or 0x10 => 10, _ => null },
            0xCC => sub is 0 or 1 or 3 ? 10 : null,
            0xD4 => sub switch { 0 or 1 or 2 => 8, 3 => 6, 4 or 5 => 12, _ => null },
            _ => null,
        };
        bool hasSub = op is 0x43 or 0x7A or 0x9D or 0xCC or 0xD4;
        if (n is null)
            throw new VmFailure($"opcode 0x{op:X2}{(hasSub ? $" sub-op 0x{sub:X2}" : "")} is not in the instruction table ({b.Where(off)})");
        if (off + n.Value > b.Code.Length) throw new VmFailure($"instruction 0x{op:X2} runs past the bytecode ({b.Where(off)})");
        return n.Value;
    }

    /// <summary>Static successors; a call's target is walked as well. 0x00, 0x1B and 0x21 end a path.</summary>
    public static IEnumerable<int> Successors(Block b, int off, int len)
    {
        byte op = b.Code[off];
        switch (op)
        {
            case 0x00: case 0x1B: case 0x21: yield break;
            case 0x01: yield return b.Word(off + 1); yield break;
            case 0x02: yield return off + len; yield return b.Word(off + 6); yield break;
            case 0x3E: yield return off + len; yield return b.Word(off + 5); yield break;
            case 0x1A: yield return off + len; yield return b.Word(off + 1); yield break;
            default: yield return off + len; yield break;
        }
    }

    /// <summary>Every instruction reachable from an entry offset.</summary>
    public static SortedDictionary<int, int> Walk(Block b, int entry)
    {
        var seen = new SortedDictionary<int, int>();
        var todo = new Stack<int>();
        todo.Push(entry);
        while (todo.Count > 0)
        {
            int off = todo.Pop();
            if (seen.ContainsKey(off)) continue;
            int len = Length(b, off);
            seen[off] = len;
            foreach (int next in Successors(b, off, len)) todo.Push(next);
        }
        return seen;
    }
}

/// <summary>A script value and its provenance: bit d set = derived from event parameter d.</summary>
struct Val
{
    public int V; public byte Prov; public bool Set; public bool FromSlot;
    public static Val Of(int v, byte prov = 0) => new() { V = v, Prov = prov, Set = true };
}

sealed class Ctx(Block block, int pc, bool companion)
{
    public readonly Block B = block;
    public int Pc = pc;
    public readonly bool Companion = companion;
    public readonly Stack<int> Calls = new();
    public readonly Val[] Local = new Val[0x50];           // Work_Local, ids 0x00..0x4F
    public readonly HashSet<int> GlobalsWritten = new();
    public readonly HashSet<int> GlobalsReadFirst = new();  // globals read before this context wrote them
    public bool SetSlot;
}

sealed class RunLog
{
    public readonly List<(int Slot, int Index, int Word, int Value)> SlotReads = new();
    public readonly List<byte> BitTestProvs = new();   // provenance of each tested word after the request
    public readonly List<(int Table, Val Index, Val Value)> TableReads = new();
    public readonly HashSet<int> CompanionGlobalReads = new();
    public readonly List<List<(int Row, Val Item)>> MenuRows = new();   // rows shown before each menu, in menu order
    public List<(int Row, Val Item)> PendingRows = new();
    public readonly List<Val> SentOptions = new();
    public readonly Dictionary<int, Val> CompanionGlobalValues = new();
    public readonly List<int> SlipCaseConstants = new();
    public bool Requested;
    public string Halt = "";
}

/// <summary>The event VM, per the client's handlers. Every variable read must hit a value the run set.</summary>
sealed class Vm
{
    public readonly Val[] Zone = new Val[0x60];   // Work_Zone, ids 0x1000..0x105F (0x104899A8)
    public readonly Val[] Zone17 = new Val[0x20]; // ids 0x1700..0x171F (0x10489B30)
    public readonly (Block B, int Off)?[] Slots = new (Block, int)?[64]; // Ptr_Work_Zone (0x1048A9A8 / 0x1048A898)
    public Block? Companion; public uint CompanionActor; public int CompanionTag;
    public RunLog Log = new();
    public readonly Queue<int> Choices = new();   // the player's menu answers, as the 0x25 handler stores them in Work_Zone[0]
    const int StepLimit = 2_000_000;

    Val ReadId(Ctx c, int id, uint[] refs, int at)
    {
        if ((id & 0x8000) != 0)
        {
            int r = id & 0x7FFF;
            if (r >= refs.Length) throw new VmFailure($"reference {r} past the table of {refs.Length} ({c.B.Where(at)})");
            return Val.Of((int)refs[r]);
        }
        Val v;
        string name;
        if (id >= 0 && id < 0x50) { v = c.Local[id]; name = $"Work_Local[{id}]"; }
        else if (id >= 0x1000 && id < 0x1060) { v = Zone[id - 0x1000]; name = $"Work_Zone[{id - 0x1000}]"; Global(c, id); }
        else if (id >= 0x1700 && id < 0x1720) { v = Zone17[id - 0x1700]; name = $"variable 0x{id:X4}"; Global(c, id); }
        else throw new VmFailure($"variable 0x{id:X4} is outside the ranges this interpreter models ({c.B.Where(at)})");
        if (!v.Set) throw new VmFailure($"read of {name}, which this run never set ({c.B.Where(at)})");
        if (c.Companion && id >= 0x1000 && !c.GlobalsWritten.Contains(id)) Log.CompanionGlobalValues[id] = v;
        return v;
    }
    static void Global(Ctx c, int id) { if (!c.GlobalsWritten.Contains(id)) c.GlobalsReadFirst.Add(id); }

    /// <summary>0x100AF5B0: the operand word at pc+codeOffset, plus rel.</summary>
    Val Read(Ctx c, int codeOffset, int rel = 0) => ReadId(c, c.B.Word(c.Pc + codeOffset) + rel, c.B.References, c.Pc);

    /// <summary>0x100AF420: writes to Work_Local, Work_Zone, 0x1700..; a reference operand is rejected.</summary>
    void WriteId(Ctx c, int id, Val v, int at)
    {
        if ((id & 0x8000) != 0) throw new VmFailure($"write to reference operand 0x{id:X4} ({c.B.Where(at)})");
        if (id >= 0 && id < 0x50) c.Local[id] = v;
        else if (id >= 0x1000 && id < 0x1060) { Zone[id - 0x1000] = v; c.GlobalsWritten.Add(id); }
        else if (id >= 0x1700 && id < 0x1720) { Zone17[id - 0x1700] = v; c.GlobalsWritten.Add(id); }
        else throw new VmFailure($"write to variable 0x{id:X4}, outside the modelled ranges ({c.B.Where(at)})");
    }
    void Write(Ctx c, int codeOffset, Val v, int rel = 0) => WriteId(c, c.B.Word(c.Pc + codeOffset) + rel, v, c.Pc);

    public void Run(Ctx c)
    {
        for (int steps = 0; ; steps++)
        {
            if (steps > StepLimit) throw new VmFailure($"no end after {StepLimit} instructions ({c.B.Where(c.Pc)})");
            if (!Step(c)) return;
        }
    }

    /// <summary>Executes one instruction; false when the context ends or waits for the player.</summary>
    bool Step(Ctx c)
    {
        int pc = c.Pc;
        int len = Isa.Length(c.B, pc);
        byte op = c.B.Code[pc];
        byte sub = pc + 1 < c.B.Code.Length ? c.B.Code[pc + 1] : (byte)0;
        switch (op)
        {
            case 0x00: Log.Halt = "end"; return false;                                   // 0x100AFD70
            case 0x01: c.Pc = c.B.Word(pc + 1); return true;                              // 0x100AFDE0
            case 0x02:                                                                    // 0x100AFE00
            {
                Val a = Read(c, 1), b = Read(c, 3);
                int cond = c.B.Code[pc + 5] & 0xF;
                if (c.Companion && ((a.Prov | b.Prov) & 0x80) != 0)
                {
                    Val other = (a.Prov & 0x80) != 0 ? b : a;
                    if (cond is not (0 or 1 or 7) || other.Prov != 0)
                        throw new VmFailure($"the slip variable is compared other than for equality with a constant ({c.B.Where(pc)})");
                    Log.SlipCaseConstants.Add(other.V);
                }
                bool fall = cond switch
                {
                    0 => a.V == b.V, 1 => a.V != b.V, 2 => a.V > b.V, 3 => a.V < b.V, 4 => a.V >= b.V, 5 => a.V <= b.V,
                    6 or 9 => (a.V & b.V) != 0, 7 => a.V != b.V, 8 => (a.V | b.V) != 0, 0xA => (~a.V & b.V) != 0, _ => false,
                };
                c.Pc = fall ? pc + 8 : c.B.Word(pc + 6);
                return true;
            }
            case 0x03: Write(c, 1, Read(c, 3)); break;                                    // 0x100AFFB0 (copies the value and its origin)
            case 0x05: Write(c, 1, Val.Of(1)); break;                                     // 0x100B0220
            case 0x06: Write(c, 1, Val.Of(0)); break;                                     // 0x100B0240
            case 0x07: { Val a = Read(c, 1), b = Read(c, 3); Write(c, 1, Val.Of(a.V + b.V, (byte)(a.Prov | b.Prov))); break; } // 0x100B0260
            case 0x0B: { Val a = Read(c, 1); Write(c, 1, Val.Of(a.V + 1, a.Prov)); break; } // 0x100B0480
            case 0x0C: { Val a = Read(c, 1); Write(c, 1, Val.Of(a.V - 1, a.Prov)); break; } // 0x100B04A0
            case 0x14: { Val a = Read(c, 1), b = Read(c, 3); Write(c, 1, Val.Of(a.V * b.V, (byte)(a.Prov | b.Prov))); break; } // 0x100B0680
            case 0x15:                                                                    // 0x100B06B0
            {
                Val a = Read(c, 1), b = Read(c, 3);
                if (a.V == int.MinValue && b.V == -1) throw new VmFailure($"division overflow ({c.B.Where(pc)})");
                Write(c, 1, Val.Of(a.V != 0 && b.V != 0 ? a.V / b.V : 0, (byte)(a.Prov | b.Prov)));
                break;
            }
            case 0x3F:                                                                    // 0x100B6290
            {
                Val a = Read(c, 3), b = Read(c, 5);
                if (a.V == int.MinValue && b.V == -1) throw new VmFailure($"division overflow ({c.B.Where(pc)})");
                Write(c, 1, Val.Of(a.V != 0 && b.V != 0 ? a.V % b.V : 0, (byte)(a.Prov | b.Prov)));
                break;
            }
            case 0x1A:                                                                    // 0x100B0660 / 0x100B0600
                if (c.Calls.Count == 8) throw new VmFailure($"call stack full ({c.B.Where(pc)})");
                c.Calls.Push(pc + 3);
                c.Pc = c.B.Word(pc + 1);
                return true;
            case 0x1B:                                                                    // 0x100B0850
                if (c.Calls.Count == 0) { Log.Halt = "end"; return false; }
                c.Pc = c.Calls.Pop();
                return true;
            case 0x3C: case 0x3D:                                                         // 0x100B0390 / 0x100B03E0
            {
                Val idx = Read(c, 3), limit = Read(c, 5);
                int word = idx.V >> 5;
                if (word < limit.V)
                {
                    Val v = Read(c, 1, word);
                    int bit = 1 << (idx.V & 31);
                    Write(c, 1, Val.Of(op == 0x3C ? v.V | bit : v.V & ~bit, (byte)(v.Prov | idx.Prov)), word);
                }
                break;
            }
            case 0x3E:                                                                    // 0x100B0340
            {
                Val idx = Read(c, 3);
                Val v = Read(c, 1, idx.V >> 5);
                if (!c.Companion && Log.Requested) Log.BitTestProvs.Add(v.Prov);
                c.Pc = (v.V & (1 << (idx.V & 31))) != 0 ? pc + 7 : c.B.Word(pc + 5);
                return true;
            }
            case 0x9D: Op9D(c, sub); return true;                                         // 0x100BA280
            case 0x1D: case 0x1E: case 0x23: case 0x42: case 0x48: break; // message / facing ops: no script-variable writes
            case 0x7A when sub == 0: break;                                               // 0x100B3B40 sub0: cancel the actor's requests
            case 0x27: Request(c, pc, first: true); break;                                // 0x100B3A20 -> ReqSet 0x100B3810
            case 0x29: Request(c, pc, first: false); break;                               // 0x100B40E0
            case 0x2A:                                                                    // 0x100B4370
                if (!Log.Requested || c.B.Dword(pc + 2) != CompanionActor) throw new VmFailure($"wait for a request that was not made ({c.B.Where(pc)})");
                break;
            case 0x24:                                                                    // 0x100B2360 -> 0x100B26E0: open a menu
                Menu(c, 1); break;
            case 0xD4 when sub is 0 or 2:                                                 // 0x100B2370: the same menu, operands one byte later
                Menu(c, 2); break;
            case 0xD4 when sub == 3:                                                      // 0x100B2506: menu row @2 shows item @4
                Log.PendingRows.Add((Read(c, 2).V, Read(c, 4)));
                break;
            case 0x25:                                                                    // 0x100B2A30: Work_Zone[0] = chosen row
                if (Choices.Count == 0) { Log.Halt = $"player input (menu wait at 0x{pc:X4})"; return false; }
                Zone[0] = Val.Of(Choices.Dequeue());
                c.GlobalsWritten.Add(0x1000);
                break;
            case 0x43 when sub == 0:                                                      // 0x100B6490 -> 0x100A0600: packet 0x05B, option = Work_Zone[1]
                Log.SentOptions.Add(ReadId(c, 0x1001, c.B.References, pc));
                break;
            case 0x43 when sub == 1:
                Log.Halt = "waits for the server's reply to the option"; return false;
            case 0x21: Log.Halt = "waits for the server to end the event"; return false;
            default:
                throw new VmFailure($"opcode 0x{op:X2}{(op is 0x43 or 0x7A or 0xD4 ? $" sub-op 0x{sub:X2}" : "")} is decoded but not executable by this interpreter ({c.B.Where(pc)})");
        }
        c.Pc = pc + len;
        return true;
    }

    void Menu(Ctx c, int at)
    {
        Read(c, at); Read(c, at + 2); Read(c, at + 4);   // message, cursor, disabled-row mask
        Log.MenuRows.Add(Log.PendingRows);
        Log.PendingRows = new();
    }

    void Request(Ctx c, int pc, bool first)
    {
        uint actor = c.B.Dword(pc + 2);
        int tag = c.B.Code[pc + 6];
        if (actor - 0x7FFFFFC0u <= 0x35) throw new VmFailure($"request to a special actor reference 0x{actor:X8} ({c.B.Where(pc)})");
        if (Companion is null || actor != CompanionActor || tag != CompanionTag)
            throw new VmFailure($"request to actor 0x{actor:X8} tag {tag}, not the companion found by decoding ({c.B.Where(pc)})");
        if (Log.Requested) return;   // ReqSet returns 0 for a tag that is already queued; the opcode advances
        if (!first) throw new VmFailure($"opcode 0x29 before the request was queued ({c.B.Where(pc)})");
        if (tag >= Companion.EventOffsets.Length) throw new VmFailure($"tag {tag} past the companion's {Companion.EventOffsets.Length} event offsets");
        var cc = new Ctx(Companion, Companion.EventOffsets[tag], companion: true);   // stackExecPointer = EventOffsets[tag]
        string halt = Log.Halt;
        Run(cc);
        if (Log.Halt != "end") throw new VmFailure($"companion request stopped: {Log.Halt}");
        Log.Halt = halt;
        foreach (int g in cc.GlobalsReadFirst) Log.CompanionGlobalReads.Add(g);
        Log.Requested = true;
    }

    void Op9D(Ctx c, byte sub)
    {
        int pc = c.Pc;
        switch (sub)
        {
            case 0:   // value = table[index] (a variable operand), stored to @4
            {
                Val index = Read(c, 6);
                int table = c.B.Word(pc + 2);
                int at = table + 2 * (short)index.V;
                Val value = ReadId(c, c.B.Word(at), c.B.References, at);
                if (!c.Companion) Log.TableReads.Add((table, index, value));
                Write(c, 4, Val.Of(value.V, (byte)(value.Prov | index.Prov)));
                c.Pc = pc + 8;
                return;
            }
            case 2:   // Ptr_Work_Zone[@4] = bytecode + @2, with this block's references
            {
                Val slot = Read(c, 4);
                if ((short)slot.V is < 0 or >= 64) throw new VmFailure($"pointer slot {slot.V} out of range ({c.B.Where(pc)})");
                Slots[(short)slot.V] = (c.B, c.B.Word(pc + 2));
                c.SetSlot = true;
                c.Pc = pc + 6;
                return;
            }
            case 3:   // @4 = word[@6] of Ptr_Work_Zone[@2], resolved through that slot's references
            {
                Val slot = Read(c, 2);
                if ((short)slot.V is < 0 or >= 64) throw new VmFailure($"pointer slot {slot.V} out of range ({c.B.Where(pc)})");
                if (Slots[(short)slot.V] is not (Block sb, int so))
                {
                    if (c.Companion && !c.SetSlot) throw new NoCaseException();
                    throw new VmFailure($"read of pointer slot {slot.V}, which this run never set ({c.B.Where(pc)})");
                }
                Val index = Read(c, 6);
                int at = so + 2 * (short)index.V;
                int word = sb.Word(at);
                if ((word & 0x8000) == 0) throw new VmFailure($"entry word 0x{word:X4} is not a reference operand ({sb.Where(at)})");
                if ((word & 0x7FFF) >= sb.References.Length) throw new VmFailure($"entry word 0x{word:X4} past the references ({sb.Where(at)})");
                int value = (int)sb.References[word & 0x7FFF];
                if (!c.Companion) Log.SlotReads.Add(((short)slot.V, (short)index.V, word, value));
                var read = Val.Of(value); read.FromSlot = true;
                Write(c, 4, read);
                c.Pc = pc + 8;
                return;
            }
            case 5:   // variable named by table[index] = @4
            {
                Val index = Read(c, 6), value = Read(c, 4);
                int at = c.B.Word(pc + 2) + 2 * (short)index.V;
                WriteId(c, c.B.Word(at), value, at);
                c.Pc = pc + 8;
                return;
            }
            default:
                throw new VmFailure($"opcode 0x9D sub-op 0x{sub:X2} is decoded but not executable by this interpreter ({c.B.Where(pc)})");
        }
    }
}

sealed class SlipTable { public int Index; public int ItemId; public int[] Entries = []; }

sealed class ZoneTable
{
    public int Zone, EventsId, PorterBlock, CompanionBlock, CompanionTag, RetrieveEventIndex, RetrieveEventId, SlipVariable, EntriesPerSlip, NonEmpty, ZeroGaps, OptionsChecked;
    public uint PorterActor, CompanionActor;
    public string EventsPath = "", EventsSha = "", NamesPath = "", NamesSha = "", TableHash = "", BitMapping = "";
    public List<SlipTable> Slips = new();
    public static IEnumerable<string> Differences(ZoneTable a, ZoneTable b)
    {
        if (a.Slips.Count != b.Slips.Count) yield return $"{a.Slips.Count} slips vs {b.Slips.Count}";
        foreach (var (x, y) in a.Slips.Zip(b.Slips))
        {
            if (x.ItemId != y.ItemId) yield return $"slip index {x.Index}: item {x.ItemId} vs {y.ItemId}";
            for (int e = 0; e < Math.Max(x.Entries.Length, y.Entries.Length); e++)
            {
                int u = e < x.Entries.Length ? x.Entries[e] : -1, v = e < y.Entries.Length ? y.Entries[e] : -1;
                if (u != v) yield return $"slip index {x.Index} entry {e}: {u} vs {v}";
            }
        }
        if (a.BitMapping != b.BitMapping) yield return $"bit mapping {a.BitMapping} vs {b.BitMapping}";
    }
}

static class SlipExtractor
{
    const int Params = 8;   // RecvEventCalcNum 0x100A03C0 copies eight dwords to Work_Zone[2..9]

    public static ZoneTable Extract(int zone, List<Block> blocks, Block porter)
    {
        // 1. Decode every event of the Porter Moogle block; find the one request to another actor and the one event
        //    that reaches both that request and a bit test (the talk event reaches the request too, to browse a slip).
        var walks = porter.EventOffsets.Select(o => Isa.Walk(porter, o)).ToList();
        var requests = new HashSet<(uint Actor, int Tag)>();
        var requestEvents = new List<int>();
        for (int e = 0; e < walks.Count; e++)
        {
            bool reaches = false;
            foreach (var off in walks[e].Keys)
                if (porter.Code[off] is 0x27 or 0x29)
                {
                    uint actor = porter.Dword(off + 2);
                    if (actor == porter.Actor || actor - 0x7FFFFFC0u <= 0x35) continue;
                    requests.Add((actor, porter.Code[off + 6]));
                    if (porter.Code[off] == 0x27) reaches = true;
                }
            if (reaches && walks[e].Keys.Any(off => porter.Code[off] == 0x3E)) requestEvents.Add(e);
        }
        if (requests.Count != 1) throw new VmFailure($"zone {zone}: {requests.Count} distinct requests to another actor in {porter.Where(0)}; need exactly one");
        if (requestEvents.Count != 1) throw new VmFailure($"zone {zone}: {requestEvents.Count} Porter Moogle events reach both the companion request and a bit test (0x3E); need exactly one");
        var (companionActor, tag) = requests.First();
        var companions = blocks.Where(b => b.Actor == companionActor).ToList();
        if (companions.Count != 1) throw new VmFailure($"zone {zone}: {companions.Count} blocks for companion actor 0x{companionActor:X8}");
        var companion = companions[0];
        if (tag >= companion.EventOffsets.Length) throw new VmFailure($"zone {zone}: tag {tag} past the companion's event offsets");
        Isa.Walk(companion, companion.EventOffsets[tag]);
        int retrieve = requestEvents[0];

        var t = new ZoneTable
        {
            Zone = zone, PorterBlock = porter.Index, PorterActor = porter.Actor, CompanionBlock = companion.Index,
            CompanionActor = companionActor, CompanionTag = tag, RetrieveEventIndex = retrieve, RetrieveEventId = porter.EventIds[retrieve],
        };

        // 2. Learn the slip variable: the one global the companion reads that the porter set from parameter 7.
        var probe = RunRetrieve(porter, companion, companionActor, tag, retrieve, AllBits(), p6: 0, slip: 0);
        if (probe.CompanionGlobalReads.Count != 1)
            throw new VmFailure($"zone {zone}: the companion reads {probe.CompanionGlobalReads.Count} globals it did not set ({string.Join(", ", probe.CompanionGlobalReads.Select(g => $"0x{g:X4}"))}); the case dispatch must depend on one slip variable");
        t.SlipVariable = probe.CompanionGlobalReads.First();
        if (probe.CompanionGlobalValues[t.SlipVariable].Prov != 0x80)
            throw new VmFailure($"zone {zone}: the companion's variable 0x{t.SlipVariable:X4} does not come from event parameter 7 alone");

        // 3. The case chain: run the companion alone with a slip value no case can hold; collect the constants it is compared with.
        var vm = new Vm { Companion = companion, CompanionActor = companionActor, CompanionTag = tag };
        var sentinel = Val.Of(int.MinValue, 0x80);
        if (t.SlipVariable >= 0x1700) vm.Zone17[t.SlipVariable - 0x1700] = sentinel; else vm.Zone[t.SlipVariable - 0x1000] = sentinel;
        try { vm.Run(new Ctx(companion, companion.EventOffsets[tag], companion: true)); throw new VmFailure($"zone {zone}: the companion selected a slip for value {int.MinValue}"); }
        catch (NoCaseException) { }
        var cases = vm.Log.SlipCaseConstants.Distinct().OrderBy(x => x).ToList();
        if (cases.Count == 0 || cases[0] != 0 || cases[^1] != cases.Count - 1)
            throw new VmFailure($"zone {zone}: slip cases are not 0..N-1 ({string.Join(",", cases)})");

        // 4. Per slip: all bits set (with parameter 6 = 0 and 1), then every single bit of parameters 0..6.
        var mapping = new Dictionary<(int Param, int Bit), int>();
        foreach (int s in cases)
        {
            var all = RunRetrieve(porter, companion, companionActor, tag, retrieve, AllBits(), p6: 0, slip: s);
            var all6 = RunRetrieve(porter, companion, companionActor, tag, retrieve, AllBits(), p6: 1, slip: s);
            if (!all.SlotReads.SequenceEqual(all6.SlotReads)) throw new VmFailure($"zone {zone} slip {s}: parameter 6 changes the entries read");
            if (all.SlotReads.Count == 0) throw new VmFailure($"zone {zone} slip {s}: the retrieve loop read no entries");
            if (all.SlotReads.Select(r => r.Slot).Distinct().Count() != 1) throw new VmFailure($"zone {zone} slip {s}: entries read from more than one pointer slot");
            int n = all.SlotReads.Count;
            if (!all.SlotReads.Select(r => r.Index).OrderBy(i => i).SequenceEqual(Enumerable.Range(0, n)))
                throw new VmFailure($"zone {zone} slip {s}: with every bit set the loop does not read entries 0..{n - 1} once each");
            var provs = all.BitTestProvs.Distinct().ToList();
            if (provs.Any(p => p == 0 || (p & (p - 1)) != 0 || p >= 1 << 6) || provs.Count != 6)
                throw new VmFailure($"zone {zone} slip {s}: the loop's bit tests are not over event parameters 0..5 ({string.Join(",", provs)})");
            var slipReads = all.TableReads.Where(r => r.Index.Prov == 0x80).ToList();
            if (slipReads.Count != 1 || slipReads[0].Value.V == 0)
                throw new VmFailure($"zone {zone} slip {s}: the slip item id is not read exactly once from a table indexed by parameter 7");
            if (t.EntriesPerSlip != 0 && t.EntriesPerSlip != n) throw new VmFailure($"zone {zone}: slips read {t.EntriesPerSlip} and {n} entries");
            t.EntriesPerSlip = n;
            var entries = new int[n];
            foreach (var r in all.SlotReads) entries[r.Index] = r.Value;

            for (int p = 0; p < Params - 1; p++)
                for (int bit = 0; bit < 32; bit++)
                {
                    var single = new uint[Params - 1];
                    single[p] = 1u << bit;
                    var run = RunRetrieve(porter, companion, companionActor, tag, retrieve, single, p6: null, slip: s);
                    if (run.SlotReads.Count > 1) throw new VmFailure($"zone {zone} slip {s}: one set bit read {run.SlotReads.Count} entries");
                    if (run.SlotReads.Count == 0) continue;
                    int index = run.SlotReads[0].Index;
                    if (mapping.TryGetValue((p, bit), out int seen) && seen != index)
                        throw new VmFailure($"zone {zone}: parameter {p} bit {bit} maps to entry {seen} for one slip and {index} for slip {s}");
                    mapping[(p, bit)] = index;
                    if (run.SlotReads[0].Value != entries[index]) throw new VmFailure($"zone {zone} slip {s}: entry {index} differs between runs");
                }
            var table = new SlipTable { Index = s, ItemId = slipReads[0].Value.V, Entries = entries };
            t.OptionsChecked += CheckMenus(zone, porter, companion, companionActor, tag, retrieve, table);
            t.Slips.Add(table);
        }
        if (mapping.Count != t.EntriesPerSlip || mapping.Values.Distinct().Count() != mapping.Count)
            throw new VmFailure($"zone {zone}: {mapping.Count} parameter bits select entries; the loop reads {t.EntriesPerSlip}");
        bool linear = mapping.All(m => m.Value == 32 * m.Key.Param + m.Key.Bit);
        var usedParams = mapping.Keys.Select(k => k.Param).Distinct().OrderBy(x => x).ToList();
        t.BitMapping = linear
            ? $"entry = 32 * parameter + bit over parameters {string.Join(",", usedParams)} ({mapping.Count} bits)"
            : "NOT 32 * parameter + bit: " + string.Join(" ", mapping.OrderBy(m => m.Value).Select(m => $"p{m.Key.Param}b{m.Key.Bit}->{m.Value}"));
        if (!linear) throw new VmFailure($"zone {zone}: bit mapping is {t.BitMapping}");
        t.NonEmpty = t.Slips.Sum(s => s.Entries.Count(e => e != 0));
        t.ZeroGaps = t.Slips.Sum(s => { int last = Array.FindLastIndex(s.Entries, e => e != 0); return s.Entries.Take(Math.Max(last, 0)).Count(e => e == 0); });
        var canon = new StringBuilder();
        foreach (var s in t.Slips) canon.Append($"{s.Index}:{s.ItemId}:{string.Join(",", s.Entries)};");
        canon.Append(t.BitMapping);
        t.TableHash = Install.Sha256(Encoding.ASCII.GetBytes(canon.ToString()));
        return t;
    }

    static uint[] AllBits() => Enumerable.Repeat(0xFFFFFFFFu, Params - 2).ToArray();

    /// <summary>Runs the retrieve event as the Porter Moogle with the given parameters 0..5 (or 0..6), parameter 6 and slip
    /// index (parameter 7), from its event offset to the first wait for the player.</summary>
    static RunLog RunRetrieve(Block porter, Block companion, uint companionActor, int tag, int retrieve, uint[] bits, int? p6, int slip, params int[] choices)
    {
        var vm = new Vm { Companion = companion, CompanionActor = companionActor, CompanionTag = tag };
        foreach (int choice in choices) vm.Choices.Enqueue(choice);
        for (int p = 0; p < Params; p++)
        {
            int v = p < bits.Length ? (int)bits[p] : 0;
            if (p == 6 && p6 is int six) v = six;
            if (p == 7) v = slip;
            vm.Zone[2 + p] = Val.Of(v, (byte)(1 << p));   // RecvEventCalcNum: packet num[p] -> Work_Zone[2 + p]
        }
        try { vm.Run(new Ctx(porter, porter.EventOffsets[retrieve], companion: false)); }
        catch (NoCaseException) { throw new VmFailure($"slip {slip}: the companion matched no case"); }
        if (!vm.Log.Requested) throw new VmFailure($"slip {slip}: the retrieve event stopped ({vm.Log.Halt}) before the companion request");
        if (choices.Length == 0 && !vm.Log.Halt.StartsWith("player input")) throw new VmFailure($"slip {slip}: the retrieve event stopped ({vm.Log.Halt}) instead of waiting for the player");
        return vm.Log;
    }

    /// <summary>Plays the retrieve menus with a sparse set of bits: finds the menu answer that lists the stored items, checks
    /// that each listed row shows the entry of its set bit (a value read through the pointer slot), that picking a row sends
    /// its 0-based ordinal among the set bits, and the same on the second page. Returns the number of options checked.</summary>
    static int CheckMenus(int zone, Block porter, Block companion, uint companionActor, int tag, int retrieve, SlipTable slip)
    {
        int last = Array.FindLastIndex(slip.Entries, e => e != 0);
        var set = Enumerable.Range(0, last + 1).Where(k => k % 7 == 3 && slip.Entries[k] != 0).ToList();
        if (set.Count < 2) return 0;
        var bits = new uint[Params - 2];
        foreach (int k in set) bits[k >> 5] |= 1u << (k & 31);   // the mapping proven by the single-bit runs
        RunLog Play(params int[] choices) => RunRetrieve(porter, companion, companionActor, tag, retrieve, bits, p6: 0, slip: slip.Index, choices);
        bool Lists(List<(int Row, Val Item)> rows, int from) =>
            rows.Count > 0 && rows.Count <= set.Count - from &&
            rows.Select((r, i) => r.Item.FromSlot && r.Item.V == slip.Entries[set[from + i]]).All(x => x);

        var tops = Enumerable.Range(0, 32).Where(a => { var l = Play(a); return l.MenuRows.Count >= 2 && Lists(l.MenuRows[1], 0); }).ToList();
        if (tops.Count != 1) throw new VmFailure($"zone {zone} slip {slip.Index}: {tops.Count} top-menu answers list the stored items");
        int top = tops[0];
        var page1 = Play(top).MenuRows[1];
        int checkedOptions = 0;
        for (int i = 0; i < page1.Count; i++)
        {
            var sent = Play(top, page1[i].Row).SentOptions;
            if (sent.Count != 1 || sent[0].V != i)
                throw new VmFailure($"zone {zone} slip {slip.Index}: row {page1[i].Row} (entry {set[i]}) sent {string.Join(",", sent.Select(v => v.V))}, not ordinal {i}");
            checkedOptions++;
        }
        if (set.Count > page1.Count)
        {
            var nexts = Enumerable.Range(0, 32).Where(a => { var l = Play(top, a); return l.MenuRows.Count >= 3 && Lists(l.MenuRows[2], page1.Count); }).ToList();
            if (nexts.Count != 1) throw new VmFailure($"zone {zone} slip {slip.Index}: {nexts.Count} answers show the next page");
            var page2 = Play(top, nexts[0]).MenuRows[2];
            for (int i = 0; i < page2.Count; i++)
            {
                var sent = Play(top, nexts[0], page2[i].Row).SentOptions;
                if (sent.Count != 1 || sent[0].V != page1.Count + i)
                    throw new VmFailure($"zone {zone} slip {slip.Index}: page 2 row {page2[i].Row} sent {string.Join(",", sent.Select(v => v.V))}, not ordinal {page1.Count + i}");
                checkedOptions++;
            }
        }
        return checkedOptions;
    }
}
```

## Not known yet

Tabula entries describe pieces on a 5×5 grid. The first word packs a seven-bit voucher index and a 25-bit blocked-cell mask. Twelve nine-bit piece IDs follow. Twelve two-bit values choose each piece’s quarter-turn rotation; these are rotations, not separate planes. Seven bits count remaining uses; the final 21 bits are carried without a placement rule.

The ranking timestamp counts seconds on the server clock. The ranking window converts it to local wall-clock time by subtracting the current server seconds and adding the current local time. Item extra data has no single word layout: item kind chooses fish measurements, charge/augment data, linkshell data, a book, betting slip, soul plate/reflector, Assault log, lottery ticket, tabula or crafting-quality data. Special reservation items use their own time layouts.
- Which unentered byte ranges are unused instructions rather than inline data; the instruction counts exclude those ranges.
- Complete indirect-call targets for the 16 indexed call-table instructions; their table lengths are not encoded.
0xB1 selectors 03 and 04 consume no operands and do not advance the instruction cursor.
File 6063 has one unassigned entry at the end of its bytecode. No instruction starts there.
- Effects of NPC status overrides on each individual model beyond the selection rules above.

A normal confirm copies the highlighted row’s command into the pending result. The selected-record getter uses that row’s command minus one; the event result also subtracts one. Cancellation differs: the pending result becomes 255, then the event returns 254, while the highlighted row still exists. The two getters therefore do not always mean the same thing.

## Client functions

Addresses belong to unpacked image SHA-256 `34a639904248b761aaaaba62ce480c7817ab81e53499a79f555018b1a4aee145`.

| Address | What it does with this data |
|---|---|
| `0x100AEC70` | Maps an event-file selector to a DAT ID and queues its read. |
| `0x100AED10` | Retains the completed event buffer. |
| `0x100AEB30` | Waits for both event and message files, then initializes actor events. |
| `0x100AEF90` | Reads the block directory, resolves actors, and starts matching blocks. |
| `0x100AF270` | Resolves a block's actor reference. |
| `0x100BD220` | Reads event IDs to match the requested event or fallback marker. |
| `0x1008EEB0` | Creates the actor's event VM with its block pointer. |
| `0x100BD290` | Reads both event arrays, the reference count and values, and the bytecode pointer into the VM. |
| `0x100AF400` | Forwards a numeric work-variable write without a relative index. |
| `0x100AF420` | Writes numeric work variables or event position and heading. |
| `0x100AF5B0` | Reads reference values, work arrays, and special numeric variables. |
| `0x100AF8F0` | Copies 16 bytes into a writable work-string destination. |
| `0x100AF5A0` | Get work variable value. |
| `0x100AF8D0` | Set work variable string. |
| `0x100AFA50` | Get work string offset. |
| `0x100AFA60` | Resolve work string offset. |
| `0x100AFB80` | Read event code. |
| `0x100AFBB0` | Read event operand. |
| `0x100AFD60` | Yield with cursor unchanged. |
| `0x100AFDE0` | Jump to script offset. |
| `0x100AFE00` | If branch. |
| `0x100AFFB0` | Copy work value. |
| `0x100AFFD0` | Store resolved actor data. |
| `0x100B0210` | No effect; skip operand word. |
| `0x100B0220` | Set work value to one. |
| `0x100B0240` | Set work value to zero. |
| `0x100B0260` | Add work values. |
| `0x100B0290` | Subtract work values. |
| `0x100B02C0` | Set work value bit. |
| `0x100B0300` | Clear work value bit. |
| `0x100B0340` | Jump when indexed bit is clear. |
| `0x100B0390` | Set indexed bit within bounded work array. |
| `0x100B03E0` | Clear indexed bit within bounded work array. |
| `0x100B0440` | Add integer frame delta to variable. |
| `0x100B0470` | Advance one byte and yield. |
| `0x100B0480` | Increment work value. |
| `0x100B04A0` | Decrement work value. |
| `0x100B04C0` | Bitwise and work values. |
| `0x100B04F0` | Bitwise or work values. |
| `0x100B0520` | Bitwise xor work values. |
| `0x100B0550` | Shift work value left. |
| `0x100B0580` | Arithmetic shift work value right. |
| `0x100B05B0` | Store random integer. |
| `0x100B05D0` | Store random integer from 0 through bound. |
| `0x100B0660` | Call event subroutine. |
| `0x100B0680` | Multiply work values. |
| `0x100B06B0` | Divide work values. |
| `0x100B06F0` | Store -amplitude * sin(angle). |
| `0x100B0750` | Store amplitude * cos(angle). |
| `0x100B07B0` | Store angle from atan2(-y, x). |
| `0x100B0810` | Swap two variables. |
| `0x100B0850` | Return from subroutine; empty stack ends request. |
| `0x100B08E0` | Wait 16 frame units. |
| `0x100B0960` | Wait for duration. |
| `0x100B0A00` | Wait for delivery. |
| `0x100B0AF0` | Dispatch user interface commands. |
| `0x100B11E0` | Set own display name from work string. |
| `0x100B1240` | Apply appearance. |
| `0x100B1ED0` | Queue unprefixed actor event message. |
| `0x100B1F70` | Queue actor event message. |
| `0x100B2090` | Queue dual actor event message. |
| `0x100B21F0` | Queue indexed event message. |
| `0x100B22F0` | Queue speakerless event message. |
| `0x100B2360` | Open query menu from message, initial choice and disabled mask. |
| `0x100B2370` | Configure query menu preview. |
| `0x100B26E0` | Build query menu. |
| `0x100B2A30` | Wait for query answer; write zero-based choice to zone slot 0. |
| `0x100B2B90` | Wait for dialog selection. |
| `0x100B2C80` | Store actor x, z, y. |
| `0x100B2D70` | Store actor heading. |
| `0x100B2E10` | Face and look at actor. |
| `0x100B2EC0` | Wait for dialog interaction. |
| `0x100B2F90` | Walk to position. |
| `0x100B32E0` | Move to position in3d. |
| `0x100B35B0` | Set player control lock. |
| `0x100B35D0` | Request event end. |
| `0x100B35F0` | Set own visibility flag. |
| `0x100B3630` | Hide and mark entity for removal. |
| `0x100B3670` | Set entity event hidden. |
| `0x100B36D0` | Set actor event sleep flag. |
| `0x100B3810` | Req set. |
| `0x100B38C0` | Set request data. |
| `0x100B3A20` | Queue actor request. |
| `0x100B3B40` | Process request stack command. |
| `0x100B3F10` | Store current request sender server id. |
| `0x100B3F40` | Queue actor request; wait until started. |
| `0x100B40E0` | Queue actor request; wait until finished. |
| `0x100B4370` | Wait for entity request level. |
| `0x100B4480` | Reads a resource number, actor pair, action tag, and frame to start a scheduler task. |
| `0x100B45B0` | Start scheduled task. |
| `0x100B45C0` | Start event scheduler from first bank. |
| `0x100B45D0` | Start event scheduler from second bank. |
| `0x100B45E0` | Start event scheduler from third bank. |
| `0x100B45F0` | Start event scheduler from fourth bank. |
| `0x100B4600` | Start event scheduler from fifth bank. |
| `0x100B4610` | Start event scheduler from sixth bank. |
| `0x100B4620` | Start event scheduler from seventh bank. |
| `0x100B4630` | Schedule magic cast for actors. |
| `0x100B4640` | Dispatch selected scheduler action for matching actors. |
| `0x100B4680` | Dispatch scheduler action for matching actors. |
| `0x100B49C0` | End main scheduler task. |
| `0x100B49D0` | Stop event scheduler from first bank. |
| `0x100B49E0` | Stop event scheduler from second bank. |
| `0x100B49F0` | Stop event scheduler from third bank. |
| `0x100B4A00` | Stop event scheduler from fourth bank. |
| `0x100B4A10` | Stop event scheduler from fifth bank. |
| `0x100B4A20` | Stop event scheduler from sixth bank. |
| `0x100B4A30` | Stop event scheduler from seventh bank. |
| `0x100B4A40` | Wait for main load scheduler action. |
| `0x100B4A50` | Wait for event scheduler from first bank. |
| `0x100B4A60` | Wait for event scheduler from second bank. |
| `0x100B4A70` | Wait for event scheduler from third bank. |
| `0x100B4A80` | Wait for event scheduler from fourth bank. |
| `0x100B4A90` | Wait for event scheduler from fifth bank. |
| `0x100B4AA0` | Wait for event scheduler from sixth bank. |
| `0x100B4AB0` | Wait for event scheduler from seventh bank. |
| `0x100B4AC0` | End main scheduler. |
| `0x100B4BE0` | Check main load scheduler action. |
| `0x100B4D10` | Start actor scheduler action. |
| `0x100B4E00` | End scheduler task. |
| `0x100B4EF0` | Wait for actor scheduler. |
| `0x100B4F00` | Wait for entity scheduler. |
| `0x100B5000` | Load zone scheduler task for actors. |
| `0x100B50F0` | End zone scheduler task. |
| `0x100B51E0` | Wait for zone scheduler. |
| `0x100B52E0` | Load extended scheduler task. |
| `0x100B52F0` | Load extended scheduler task. |
| `0x100B5300` | Load extended scheduler task. |
| `0x100B55F0` | Wait for entity resources. |
| `0x100B5600` | Wait for entity resources and release list nodes. |
| `0x100B56C0` | Enable cancellation. |
| `0x100B56F0` | Disable event cancellation. |
| `0x100B5710` | Keep event state on end. |
| `0x100B5720` | Move to position timed. |
| `0x100B5B00` | Set movement speed to value / 10. |
| `0x100B5B30` | Set own event-ground flag. |
| `0x100B5B80` | Reload zone. |
| `0x100B5C60` | Poll zone setup. |
| `0x100B5D40` | Set own x, z, y and correct height. |
| `0x100B5EC0` | Set own x, z, y, heading and correct height. |
| `0x100B6060` | Set actor position. |
| `0x100B6230` | Set own heading. |
| `0x100B6270` | Set local event-mode flags with bit 0x2000. |
| `0x100B6290` | Store signed remainder; zero if either input is zero. |
| `0x100B62D0` | Replace destination bits first..last with source. |
| `0x100B6340` | Extract source bits first..last into destination. |
| `0x100B63A0` | Send player location. |
| `0x100B6490` | Notify server of event update. |
| `0x100B64F0` | Branch if entity missing. |
| `0x100B6530` | Control camera. |
| `0x100B67B0` | Resolve actor and yield. |
| `0x100B67F0` | Face actor. |
| `0x100B6960` | Set actor yaw. |
| `0x100B6A40` | Open door with normal collision behavior. |
| `0x100B6A70` | Open door keeping collision. |
| `0x100B6AA0` | Set own event status to value + 18. |
| `0x100B6AF0` | Close door with normal collision behavior. |
| `0x100B6B20` | Close door enabling collision. |
| `0x100B6B50` | Process entity event data command. |
| `0x100B6EE0` | Wait for music data read. |
| `0x100B6F20` | Execute music command. |
| `0x100B7130` | Apply music volume. |
| `0x100B7160` | Set actor ref idle motion. |
| `0x100B7230` | Clear motion queues. |
| `0x100B72D0` | Set event entity idle motion. |
| `0x100B73B0` | Run actor resource command. |
| `0x100B74E0` | Process entity flag and room action. |
| `0x100B7580` | Set own magic-scheduler suppression flag. |
| `0x100B75D0` | Set own footstep sound flag. |
| `0x100B7610` | Wait for entity animation to finish. |
| `0x100B7640` | Play target entity emote. |
| `0x100B76B0` | Store integer distance between two 2d points. |
| `0x100B7720` | Fade actor alpha. |
| `0x100B7940` | No effect; skip six argument bytes. |
| `0x100B7950` | Store actor distance in thousandths. |
| `0x100B7AB0` | Preset event message windows. |
| `0x100B7B10` | Reset event message windows. |
| `0x100B7B50` | Mute or unmute selected sound groups. |
| `0x100B7BE0` | Apply sound group volume transitions. |
| `0x100B7CD0` | Enable sound-limit override when byte is zero. |
| `0x100B7D00` | Store configuration value 67. |
| `0x100B7D30` | Apply actor motion. |
| `0x100B7DD0` | Wait for actor animation. |
| `0x100B7E40` | Wait for entity turn to complete. |
| `0x100B7EC0` | Cancel entity turn when ready. |
| `0x100B7F00` | Input prompt. |
| `0x100B85A0` | Get weather. |
| `0x100B8720` | Wait for zone load to finish. |
| `0x100B8750` | Set sub map. |
| `0x100B8800` | Override event time and weather. |
| `0x100B88A0` | Restore event time and weather. |
| `0x100B88D0` | Resume game clock and zone keyframes. |
| `0x100B89D0` | Turn actor. |
| `0x100B8AF0` | End actor look-at link. |
| `0x100B8B70` | Set actor mouth-animation flag. |
| `0x100B8C10` | Load start local player scheduler. |
| `0x100B8C70` | Update chocobo mount state. |
| `0x100B8F80` | Wait for entity action resources. |
| `0x100B9020` | Set entity turn reaction suppressed. |
| `0x100B90A0` | Set entity blinking. |
| `0x100B9130` | Branch unless event entity hits range rect. |
| `0x100B91D0` | Store server clock in seconds. |
| `0x100B91F0` | Mark event entity model dirty. |
| `0x100B9210` | Open myroom menu from event. |
| `0x100B9230` | Begin world pass purchase. |
| `0x100B9310` | Confirm world pass purchase. |
| `0x100B93F0` | Show map zone. |
| `0x100B9420` | Open map with properties. |
| `0x100B9460` | Open map window. |
| `0x100B94B0` | Close map window. |
| `0x100B94D0` | Open private dungeon menu. |
| `0x100B9580` | Set map marker. |
| `0x100B96F0` | Place map marker. |
| `0x100B9870` | Clear map marker. |
| `0x100B9910` | Clear map marker. |
| `0x100B99D0` | Send recipe. |
| `0x100B9C60` | Set base movement speed to value * 10. |
| `0x100B9C90` | Set entity name hidden during event. |
| `0x100B9D10` | Set own npc mode from low two bits; reload model. |
| `0x100B9D60` | Clear own npc mode; reload model. |
| `0x100B9DA0` | Set entity screen culling disabled. |
| `0x100B9E20` | Show item information; item 0 closes it. |
| `0x100B9E80` | Open info menu. |
| `0x100BA1B0` | Set wind base and width. |
| `0x100BA1F0` | Store language: 1 japanese, 2 english, 3 german, 4 french. |
| `0x100BA280` | Manage indexed event data. |
| `0x100BA990` | Close command gate when byte is zero. |
| `0x100BA9C0` | Set own full-alpha override. |
| `0x100BAA10` | Set own shadow-hidden flag. |
| `0x100BAA60` | Set own simple-shadow suppression flag. |
| `0x100BAAB0` | Request event map number. |
| `0x100BAB50` | Wait for server response. |
| `0x100BAC40` | Take over game clock at phase * 7 days and minute 30. |
| `0x100BACD0` | Split timestamp into year, month, day, weekday, hour, minute, moon. |
| `0x100BAD80` | Apply entity and render settings. |
| `0x100BB270` | Update entity status and flags. |
| `0x100BB430` | Dispatch actor scheduler action. |
| `0x100BB710` | Apply event entity and weather settings. |
| `0x100BBAB0` | Store camera eye or look at. |
| `0x100BBB60` | Store application flag value. |
| `0x100BBBE0` | Ranking board. |
| `0x100BBE70` | Store chocobo race value. |
| `0x100BC070` | Store mog house party member data. |
| `0x100BC0F0` | Copy work string and option to shared record. |
| `0x100BC150` | Set entity event direction. |
| `0x100BC370` | Dispatches opcodes 0x00 through 0xDA to their handlers. |
| `0x100B35F0` | Applies the own-actor hide byte for opcode 0x22. |
| `0x100B9560` | Sends changed tabula placement when required and closes its menu. |
| `0x1008A880` | Passes the script actor-lighting value to the attached actor. |
| `0x10082460` | Stores the actor background-lighting mode. |
| `0x10087EB0` | Returns the overridden NPC status or the server status. |
| `0x1008A290` | Selects motion tags using NPC status. |
| `0x1008F340` | Runs the default actor scheduler selected by NPC status 3. |
| `0x1018A110` | Converts wind base and width into active wind power. |
| `0x100A98A0` | Starts an actor task at action number plus 4412. |
| `0x100BCDC0` | Repeatedly dispatches instructions until a handler yields. |
| `0x100BCEC0` | Starts entry zero, then selects the requested event ID or the fallback entry. |

## Sources

Earlier versions of this page took their layout from these projects. It was then checked against the retail client and files.

- [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0): [`events.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/events.rs), [`id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs) and the test file `crates/dats/resources/test/events_whitegate.DAT`
- [XiEvents](https://github.com/atom0s/XiEvents) by atom0s (AGPL-3.0): `Event DAT Structures.md`, `Event DAT Files.md` and `Event VM Functions.md`

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 5820–6075 (256 files) | `ROM3/0/66.DAT` to `ROM/21/64.DAT` | 4 to 933572 |
| 57881–57882 (2 files) | `ROM/186/95.DAT` to `ROM/186/96.DAT` | 36 to 727860 |
| 67611–67643 (33 files) | `ROM/214/61.DAT` to `ROM/376/30.DAT` | 160 to 97836 |
| 84991–85020 (30 files) | `ROM9/5/53.DAT` to `ROM/306/56.DAT` | 152 to 1445780 |
| 85022–85034 (13 files) | `ROM/362/20.DAT` to `ROM/378/101.DAT` | 152 to 245144 |
<!-- xidats:generated:end files -->
