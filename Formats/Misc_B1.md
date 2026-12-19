# `Misc_B1`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `67614..67614` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

The catalogue groups this single unclassified file under `Misc_B1` because its first byte is `0xB1`. The file is 97,836 bytes long. Its first four bytes are a little-endian block count of `177`, followed by 177 little-endian 32-bit block lengths; the blocks follow in order starting at file offset `712` (`0x2C8`). The lengths sum to 97,124 bytes, covering the file exactly after the 712-byte table, and each length is a multiple of four.

Each block has the client's event-data record layout: a 32-bit actor reference, a 32-bit event count, a table of 16-bit event offsets, a table of 16-bit event IDs, a 16-bit reference count and a skipped 16-bit word, a table of 32-bit reference values, a skipped 32-bit bytecode-size word, the bytecode, and zero to three `0xFF` padding bytes. The 177 blocks have event counts of one to 172, reference counts of zero to 70, and bytecode sizes of one to 9,569 bytes.

The event-file read routine at `0x100AEC70` maps an event file number to a DAT file id: below `0x100`, `fileNumber + 5820`; from `0x100` to `0x3E7`, `fileNumber + 84735`; from `0x3E8` to `0x7CF`, `fileNumber + 56881`; and from `0x7D0` upward, `fileNumber + 65611`. File id `67614` therefore corresponds to event file number `2003`. The event-data initializer at `0x100AEF90` walks the block table, resolves each block's actor reference through `0x100AF270`, and tests its event IDs through `0x100BD220`; the block routines at `0x100BD290`, `0x100BCEC0`, `0x100BC370` and `0x100AF5B0` read the fields described below. The file uses the [ZoneEvents](ZoneEvents.md) block layout. Event files from 2000 upward belong to zone overlays, numbered event file − 1,000: this file is overlay `1003` (Moblin Maze Mongers, "Materialization"). All 171 NPC actor ids are in LandSandBoat's NPC list for overlay 1003; blocks 0 to 5 use `0x7FFFFFF0` to `0x7FFFFFF5`, the local player and the party members in the zone. The catalogue has not recorded a load of this file, so when the server selects it has not been observed.

Sources for the identification: the event-file number mapping and the overlay rule are in ffximain (`EventStartState.cpp`, `EventMessageState.cpp`) and in [XiPackets](https://github.com/atom0s/XiPackets) (AGPL-3.0, packet `0x0032`); the NPC ids and overlay names are in [LandSandBoat](https://github.com/LandSandBoat/server)'s NPC list (GPL-3.0); the DAT path is listed as an event DAT in [FFXIDat](https://github.com/XiyanFlowC/FFXIDat)'s `defs.csv` (AGPL-3.0, adapted from XiEvents) and in [retail-resources](https://github.com/ffxi-dev/retail-resources) (no license; facts only).

## December event block checks

The first little-endian 32-bit word counts blocks. Read that many 32-bit byte sizes, then consume consecutive blocks in directory order. Each row below accounts for the entire file. The event file number is the input that would select this DAT at `0x100AEC70`. This mapping alone establishes neither a zone identity nor an observed load.

| DAT | Event file | Blocks | Block bytes | Events per block | References per block | Code bytes | IDs equal to 0xFFFE |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 67614 | 2003 | 177 | 24–10504 | 1–172 | 0–70 | 1–9569 | 1 |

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
struct MiscB1FileHeader {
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

All 177 block lengths are multiples of four and every block ends at the next declared block length; the last block ends at the file end.

## Fields

### blockCount

Little-endian `uint32_t` at file offset `0`. The generated census reads it once in the single file and reports `177 (0xB1)`. The event-data initializer at `0x100AEF90` loads it once, uses it to find the first block after the block-length table at file offset `4 + 4 * blockCount`, and bounds its block loop by it. Its low byte is the `0xB1` that gave this group its name.

### blockSizeBytes

`blockCount` little-endian `uint32_t` values starting at file offset `4`. In this file the values are 10,504 bytes for block 0; 240 bytes for blocks 1 through 5; 156 for block 6; 788 for blocks 7 and 8; 520 for blocks 9 through 162; 68 for blocks 163 through 167; 980 for block 168; 1,852 for block 169; 132 for block 170; 24 for blocks 171, 172 and 174; 124 for block 173; 56 for block 175; and 52 for block 176. Their sum is `97,124` bytes. The walker at `0x100AEF90` loads each length, shifts it right by two, and advances its block position by that many four-byte units. Its length depends on `blockCount`, so it is not part of the fixed Layout struct or the generated census.

### actorReference

The first little-endian `uint32_t` of each block. `0x100AEF90` loads it and passes it to `0x100AF270`. That routine resolves the special values `0x7FFFFFC0` through `0x7FFFFFD1` and `0x7FFFFFF0` through `0x7FFFFFF5` to the local player or party-member and zone-member records (values `0x7FFFFFD2` through `0x7FFFFFEF` are not special); for any other value it returns the value itself as the actor id and its low ten bits as the entity index. In this file blocks 0 through 5 hold `0x7FFFFFF0` through `0x7FFFFFF5`; blocks 6 through 8 hold `0x013EB17D`, `0x013EB17E` and `0x013EB17F`; blocks 9 through 162 hold `0x013EB08D` through `0x013EB126` in order; blocks 163 through 167 hold `0x013EB188` through `0x013EB18C` in order; and blocks 168 through 176 hold `0x013EB16E`, `0x013EB170`, `0x013EB178`, `0x013EB179`, `0x013EB17A`, `0x013EB17B`, `0x013EB17C`, `0x013EB18D` and `0x013EB187`. All 177 actor references are distinct. The last 171 values are not special values, so `0x100AF270` treats each as an actor id equal to the stored value with its low ten bits as the entity index. (The nonzero-top-byte test that separates actor ids from other operands is in `XiEvent::ResolveActorRef`, `0x100AFBF0`, not in `0x100AF270`.)

### eventCount

Little-endian `uint32_t` at block offset `4`. `0x100BD220` loads all 32 bits to bound its scan of the event-ID table, while `0x100BD290` loads the low 16 bits with sign extension to place the offset, ID and reference tables. In this file the upper 16 bits are `0` in every block and the counts are `172` in block 0, `11` in blocks 1 through 5, `9` in block 6, `6` in block 7, `5` in block 8 and blocks 163 through 167, `4` in block 175, `3` in block 173, `2` in 158 blocks, and `1` in blocks 171, 172 and 174.

### eventOffsets

`eventCount` little-endian `uint16_t` byte offsets starting at block offset `8`. `0x100BD290` stores a pointer to this array. `0x100BCEC0` uses its first entry as the initial bytecode offset and an entry selected by a matched event ID; `0x100BC370` dispatches instructions from the selected bytecode offset. In this file every block has offset 0 as entry 0, and every block's entries increase strictly. Across all blocks the offsets range from `0` to `9,513`, and no offset exceeds its block's `bytecodeSize`.

### eventIds

`eventCount` little-endian `uint16_t` tags starting at block offset `8 + 2 * eventCount`. `0x100BD220` scans them for the current requested event ID or the `0xFFFE` fallback marker; `0x100BCEC0` also compares them with the requested event ID or `0xFFFE`. In this file the 598 entries include 235 copies of `0xFFFF`, one `0xFFFE` (block 0, index 5), event numbers 10 through 66 and 74 through 180, 182, 200, and 10000 through 10008. Every block's first entry is `0xFFFF`.

### referenceCount

Little-endian `uint16_t` at block offset `8 + 4 * eventCount`. `0x100BD290` loads this count, stores it, and places the reference-value pointer one dword after this word. In this file the values are `57` in block 0; `19` in blocks 1 through 5 and 9 through 162; `2` in blocks 6, 175 and 176; `30` in blocks 7 and 168; `23` in block 8; `4` in blocks 163 through 167; `70` in block 169; `7` in blocks 170 and 173; and `0` in blocks 171, 172 and 174.

### skippedWordAfterReferenceCount

The sixteen bits at block offset `10 + 4 * eventCount`, immediately after `referenceCount`. `0x100BD290` advances over the four-byte pair containing the count and this word without loading this half; it is `0` in all 177 blocks of this file. The bytes alone would also fit a 32-bit count, but the reader uses only the low 16 bits.

### referenceValues

`referenceCount` little-endian `uint32_t` values starting at block offset `12 + 4 * eventCount`. `0x100BD290` stores a pointer to the table. When a script operand has bit 15 set, `0x100AF5B0` reads the entry selected by the low 15 bits of the operand. In this file the table holds `3,271` entries in total, with `197` distinct values ranging from `0` to `4294967295`, including small integers and large unsigned words such as `4294728327`.

### bytecodeSize

Little-endian `uint32_t` at block offset `12 + 4 * eventCount + 4 * referenceCount`. `0x100BD290` steps over this word without loading it and sets the bytecode pointer to the following byte; no listed reader reads its stored value. In this file the values are `418` in 154 blocks, `102` in five blocks, `16` in five blocks, `1` in three blocks, and `9569`, `94`, `625`, `658`, `834`, `1547`, `79`, `66`, `15` and `20` once each. Each block's declared length is the bytecode end rounded up to a four-byte boundary with `0xFF` bytes.

### bytecode

`bytecodeSize` instruction bytes starting at block offset `16 + 4 * eventCount + 4 * referenceCount`. `0x100BCEC0` selects the starting offset through `eventOffsets`, `0x100BC370` dispatches instructions from the bytecode, and `0x100AF5B0` reads variable operands and reference values from it. In this file the 177 blocks hold `78,472` bytecode bytes in total. Individual opcode meanings are not described here.

### blockTail

Zero to three `0xFF` bytes after the bytecode, rounding the block to a four-byte boundary. In this file 163 blocks have two such bytes, six blocks have none, five blocks have three, and three blocks have one; every tail byte is `0xFF`. The block walker at `0x100AEF90` skips them by advancing by the declared block size.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscB1FileHeader` | once at file offset 0 | 1 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `blockCount` | `uint32_t` | +0x00 | constant | `177 (0xB1)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All multi-byte integers are little-endian. Read the 32-bit block count at offset 0, then read that many 32-bit block byte lengths from offset 4. The first block begins at `4 + 4 * blockCount`; add each length to reach the next block, and check that the final offset equals the file length.

For each block, read `actorReference` and `eventCount` at offsets 0 and 4. Read `eventCount` 16-bit offsets at offset 8 and `eventCount` 16-bit IDs at offset `8 + 2 * eventCount`. At offset `8 + 4 * eventCount` read the 16-bit `referenceCount`, skip the next 16-bit word, then read `referenceCount` 32-bit reference values. Read the 32-bit `bytecodeSize` word, skip it, and take `bytecodeSize` bytes as bytecode. The rest of the block, up to three bytes, is `0xFF` padding. No packing, encryption, compression or scrambling step is applied.

The 177 blocks of the single catalogued file are:

| Block | File offset | Size | `actorReference` | `eventCount` | `referenceCount` | `bytecodeSize` |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | `0x2C8` | 10504 | `0x7FFFFFF0` | 172 | 57 | 9569 |
| 1 | `0x2BD0` | 240 | `0x7FFFFFF1` | 11 | 19 | 102 |
| 2 | `0x2CC0` | 240 | `0x7FFFFFF2` | 11 | 19 | 102 |
| 3 | `0x2DB0` | 240 | `0x7FFFFFF3` | 11 | 19 | 102 |
| 4 | `0x2EA0` | 240 | `0x7FFFFFF4` | 11 | 19 | 102 |
| 5 | `0x2F90` | 240 | `0x7FFFFFF5` | 11 | 19 | 102 |
| 6 | `0x3080` | 156 | `0x013EB17D` | 9 | 2 | 94 |
| 7 | `0x311C` | 788 | `0x013EB17E` | 6 | 30 | 625 |
| 8 | `0x3430` | 788 | `0x013EB17F` | 5 | 23 | 658 |
| 9 | `0x3744` | 520 | `0x013EB08D` | 2 | 19 | 418 |
| 10 | `0x394C` | 520 | `0x013EB08E` | 2 | 19 | 418 |
| 11 | `0x3B54` | 520 | `0x013EB08F` | 2 | 19 | 418 |
| 12 | `0x3D5C` | 520 | `0x013EB090` | 2 | 19 | 418 |
| 13 | `0x3F64` | 520 | `0x013EB091` | 2 | 19 | 418 |
| 14 | `0x416C` | 520 | `0x013EB092` | 2 | 19 | 418 |
| 15 | `0x4374` | 520 | `0x013EB093` | 2 | 19 | 418 |
| 16 | `0x457C` | 520 | `0x013EB094` | 2 | 19 | 418 |
| 17 | `0x4784` | 520 | `0x013EB095` | 2 | 19 | 418 |
| 18 | `0x498C` | 520 | `0x013EB096` | 2 | 19 | 418 |
| 19 | `0x4B94` | 520 | `0x013EB097` | 2 | 19 | 418 |
| 20 | `0x4D9C` | 520 | `0x013EB098` | 2 | 19 | 418 |
| 21 | `0x4FA4` | 520 | `0x013EB099` | 2 | 19 | 418 |
| 22 | `0x51AC` | 520 | `0x013EB09A` | 2 | 19 | 418 |
| 23 | `0x53B4` | 520 | `0x013EB09B` | 2 | 19 | 418 |
| 24 | `0x55BC` | 520 | `0x013EB09C` | 2 | 19 | 418 |
| 25 | `0x57C4` | 520 | `0x013EB09D` | 2 | 19 | 418 |
| 26 | `0x59CC` | 520 | `0x013EB09E` | 2 | 19 | 418 |
| 27 | `0x5BD4` | 520 | `0x013EB09F` | 2 | 19 | 418 |
| 28 | `0x5DDC` | 520 | `0x013EB0A0` | 2 | 19 | 418 |
| 29 | `0x5FE4` | 520 | `0x013EB0A1` | 2 | 19 | 418 |
| 30 | `0x61EC` | 520 | `0x013EB0A2` | 2 | 19 | 418 |
| 31 | `0x63F4` | 520 | `0x013EB0A3` | 2 | 19 | 418 |
| 32 | `0x65FC` | 520 | `0x013EB0A4` | 2 | 19 | 418 |
| 33 | `0x6804` | 520 | `0x013EB0A5` | 2 | 19 | 418 |
| 34 | `0x6A0C` | 520 | `0x013EB0A6` | 2 | 19 | 418 |
| 35 | `0x6C14` | 520 | `0x013EB0A7` | 2 | 19 | 418 |
| 36 | `0x6E1C` | 520 | `0x013EB0A8` | 2 | 19 | 418 |
| 37 | `0x7024` | 520 | `0x013EB0A9` | 2 | 19 | 418 |
| 38 | `0x722C` | 520 | `0x013EB0AA` | 2 | 19 | 418 |
| 39 | `0x7434` | 520 | `0x013EB0AB` | 2 | 19 | 418 |
| 40 | `0x763C` | 520 | `0x013EB0AC` | 2 | 19 | 418 |
| 41 | `0x7844` | 520 | `0x013EB0AD` | 2 | 19 | 418 |
| 42 | `0x7A4C` | 520 | `0x013EB0AE` | 2 | 19 | 418 |
| 43 | `0x7C54` | 520 | `0x013EB0AF` | 2 | 19 | 418 |
| 44 | `0x7E5C` | 520 | `0x013EB0B0` | 2 | 19 | 418 |
| 45 | `0x8064` | 520 | `0x013EB0B1` | 2 | 19 | 418 |
| 46 | `0x826C` | 520 | `0x013EB0B2` | 2 | 19 | 418 |
| 47 | `0x8474` | 520 | `0x013EB0B3` | 2 | 19 | 418 |
| 48 | `0x867C` | 520 | `0x013EB0B4` | 2 | 19 | 418 |
| 49 | `0x8884` | 520 | `0x013EB0B5` | 2 | 19 | 418 |
| 50 | `0x8A8C` | 520 | `0x013EB0B6` | 2 | 19 | 418 |
| 51 | `0x8C94` | 520 | `0x013EB0B7` | 2 | 19 | 418 |
| 52 | `0x8E9C` | 520 | `0x013EB0B8` | 2 | 19 | 418 |
| 53 | `0x90A4` | 520 | `0x013EB0B9` | 2 | 19 | 418 |
| 54 | `0x92AC` | 520 | `0x013EB0BA` | 2 | 19 | 418 |
| 55 | `0x94B4` | 520 | `0x013EB0BB` | 2 | 19 | 418 |
| 56 | `0x96BC` | 520 | `0x013EB0BC` | 2 | 19 | 418 |
| 57 | `0x98C4` | 520 | `0x013EB0BD` | 2 | 19 | 418 |
| 58 | `0x9ACC` | 520 | `0x013EB0BE` | 2 | 19 | 418 |
| 59 | `0x9CD4` | 520 | `0x013EB0BF` | 2 | 19 | 418 |
| 60 | `0x9EDC` | 520 | `0x013EB0C0` | 2 | 19 | 418 |
| 61 | `0xA0E4` | 520 | `0x013EB0C1` | 2 | 19 | 418 |
| 62 | `0xA2EC` | 520 | `0x013EB0C2` | 2 | 19 | 418 |
| 63 | `0xA4F4` | 520 | `0x013EB0C3` | 2 | 19 | 418 |
| 64 | `0xA6FC` | 520 | `0x013EB0C4` | 2 | 19 | 418 |
| 65 | `0xA904` | 520 | `0x013EB0C5` | 2 | 19 | 418 |
| 66 | `0xAB0C` | 520 | `0x013EB0C6` | 2 | 19 | 418 |
| 67 | `0xAD14` | 520 | `0x013EB0C7` | 2 | 19 | 418 |
| 68 | `0xAF1C` | 520 | `0x013EB0C8` | 2 | 19 | 418 |
| 69 | `0xB124` | 520 | `0x013EB0C9` | 2 | 19 | 418 |
| 70 | `0xB32C` | 520 | `0x013EB0CA` | 2 | 19 | 418 |
| 71 | `0xB534` | 520 | `0x013EB0CB` | 2 | 19 | 418 |
| 72 | `0xB73C` | 520 | `0x013EB0CC` | 2 | 19 | 418 |
| 73 | `0xB944` | 520 | `0x013EB0CD` | 2 | 19 | 418 |
| 74 | `0xBB4C` | 520 | `0x013EB0CE` | 2 | 19 | 418 |
| 75 | `0xBD54` | 520 | `0x013EB0CF` | 2 | 19 | 418 |
| 76 | `0xBF5C` | 520 | `0x013EB0D0` | 2 | 19 | 418 |
| 77 | `0xC164` | 520 | `0x013EB0D1` | 2 | 19 | 418 |
| 78 | `0xC36C` | 520 | `0x013EB0D2` | 2 | 19 | 418 |
| 79 | `0xC574` | 520 | `0x013EB0D3` | 2 | 19 | 418 |
| 80 | `0xC77C` | 520 | `0x013EB0D4` | 2 | 19 | 418 |
| 81 | `0xC984` | 520 | `0x013EB0D5` | 2 | 19 | 418 |
| 82 | `0xCB8C` | 520 | `0x013EB0D6` | 2 | 19 | 418 |
| 83 | `0xCD94` | 520 | `0x013EB0D7` | 2 | 19 | 418 |
| 84 | `0xCF9C` | 520 | `0x013EB0D8` | 2 | 19 | 418 |
| 85 | `0xD1A4` | 520 | `0x013EB0D9` | 2 | 19 | 418 |
| 86 | `0xD3AC` | 520 | `0x013EB0DA` | 2 | 19 | 418 |
| 87 | `0xD5B4` | 520 | `0x013EB0DB` | 2 | 19 | 418 |
| 88 | `0xD7BC` | 520 | `0x013EB0DC` | 2 | 19 | 418 |
| 89 | `0xD9C4` | 520 | `0x013EB0DD` | 2 | 19 | 418 |
| 90 | `0xDBCC` | 520 | `0x013EB0DE` | 2 | 19 | 418 |
| 91 | `0xDDD4` | 520 | `0x013EB0DF` | 2 | 19 | 418 |
| 92 | `0xDFDC` | 520 | `0x013EB0E0` | 2 | 19 | 418 |
| 93 | `0xE1E4` | 520 | `0x013EB0E1` | 2 | 19 | 418 |
| 94 | `0xE3EC` | 520 | `0x013EB0E2` | 2 | 19 | 418 |
| 95 | `0xE5F4` | 520 | `0x013EB0E3` | 2 | 19 | 418 |
| 96 | `0xE7FC` | 520 | `0x013EB0E4` | 2 | 19 | 418 |
| 97 | `0xEA04` | 520 | `0x013EB0E5` | 2 | 19 | 418 |
| 98 | `0xEC0C` | 520 | `0x013EB0E6` | 2 | 19 | 418 |
| 99 | `0xEE14` | 520 | `0x013EB0E7` | 2 | 19 | 418 |
| 100 | `0xF01C` | 520 | `0x013EB0E8` | 2 | 19 | 418 |
| 101 | `0xF224` | 520 | `0x013EB0E9` | 2 | 19 | 418 |
| 102 | `0xF42C` | 520 | `0x013EB0EA` | 2 | 19 | 418 |
| 103 | `0xF634` | 520 | `0x013EB0EB` | 2 | 19 | 418 |
| 104 | `0xF83C` | 520 | `0x013EB0EC` | 2 | 19 | 418 |
| 105 | `0xFA44` | 520 | `0x013EB0ED` | 2 | 19 | 418 |
| 106 | `0xFC4C` | 520 | `0x013EB0EE` | 2 | 19 | 418 |
| 107 | `0xFE54` | 520 | `0x013EB0EF` | 2 | 19 | 418 |
| 108 | `0x1005C` | 520 | `0x013EB0F0` | 2 | 19 | 418 |
| 109 | `0x10264` | 520 | `0x013EB0F1` | 2 | 19 | 418 |
| 110 | `0x1046C` | 520 | `0x013EB0F2` | 2 | 19 | 418 |
| 111 | `0x10674` | 520 | `0x013EB0F3` | 2 | 19 | 418 |
| 112 | `0x1087C` | 520 | `0x013EB0F4` | 2 | 19 | 418 |
| 113 | `0x10A84` | 520 | `0x013EB0F5` | 2 | 19 | 418 |
| 114 | `0x10C8C` | 520 | `0x013EB0F6` | 2 | 19 | 418 |
| 115 | `0x10E94` | 520 | `0x013EB0F7` | 2 | 19 | 418 |
| 116 | `0x1109C` | 520 | `0x013EB0F8` | 2 | 19 | 418 |
| 117 | `0x112A4` | 520 | `0x013EB0F9` | 2 | 19 | 418 |
| 118 | `0x114AC` | 520 | `0x013EB0FA` | 2 | 19 | 418 |
| 119 | `0x116B4` | 520 | `0x013EB0FB` | 2 | 19 | 418 |
| 120 | `0x118BC` | 520 | `0x013EB0FC` | 2 | 19 | 418 |
| 121 | `0x11AC4` | 520 | `0x013EB0FD` | 2 | 19 | 418 |
| 122 | `0x11CCC` | 520 | `0x013EB0FE` | 2 | 19 | 418 |
| 123 | `0x11ED4` | 520 | `0x013EB0FF` | 2 | 19 | 418 |
| 124 | `0x120DC` | 520 | `0x013EB100` | 2 | 19 | 418 |
| 125 | `0x122E4` | 520 | `0x013EB101` | 2 | 19 | 418 |
| 126 | `0x124EC` | 520 | `0x013EB102` | 2 | 19 | 418 |
| 127 | `0x126F4` | 520 | `0x013EB103` | 2 | 19 | 418 |
| 128 | `0x128FC` | 520 | `0x013EB104` | 2 | 19 | 418 |
| 129 | `0x12B04` | 520 | `0x013EB105` | 2 | 19 | 418 |
| 130 | `0x12D0C` | 520 | `0x013EB106` | 2 | 19 | 418 |
| 131 | `0x12F14` | 520 | `0x013EB107` | 2 | 19 | 418 |
| 132 | `0x1311C` | 520 | `0x013EB108` | 2 | 19 | 418 |
| 133 | `0x13324` | 520 | `0x013EB109` | 2 | 19 | 418 |
| 134 | `0x1352C` | 520 | `0x013EB10A` | 2 | 19 | 418 |
| 135 | `0x13734` | 520 | `0x013EB10B` | 2 | 19 | 418 |
| 136 | `0x1393C` | 520 | `0x013EB10C` | 2 | 19 | 418 |
| 137 | `0x13B44` | 520 | `0x013EB10D` | 2 | 19 | 418 |
| 138 | `0x13D4C` | 520 | `0x013EB10E` | 2 | 19 | 418 |
| 139 | `0x13F54` | 520 | `0x013EB10F` | 2 | 19 | 418 |
| 140 | `0x1415C` | 520 | `0x013EB110` | 2 | 19 | 418 |
| 141 | `0x14364` | 520 | `0x013EB111` | 2 | 19 | 418 |
| 142 | `0x1456C` | 520 | `0x013EB112` | 2 | 19 | 418 |
| 143 | `0x14774` | 520 | `0x013EB113` | 2 | 19 | 418 |
| 144 | `0x1497C` | 520 | `0x013EB114` | 2 | 19 | 418 |
| 145 | `0x14B84` | 520 | `0x013EB115` | 2 | 19 | 418 |
| 146 | `0x14D8C` | 520 | `0x013EB116` | 2 | 19 | 418 |
| 147 | `0x14F94` | 520 | `0x013EB117` | 2 | 19 | 418 |
| 148 | `0x1519C` | 520 | `0x013EB118` | 2 | 19 | 418 |
| 149 | `0x153A4` | 520 | `0x013EB119` | 2 | 19 | 418 |
| 150 | `0x155AC` | 520 | `0x013EB11A` | 2 | 19 | 418 |
| 151 | `0x157B4` | 520 | `0x013EB11B` | 2 | 19 | 418 |
| 152 | `0x159BC` | 520 | `0x013EB11C` | 2 | 19 | 418 |
| 153 | `0x15BC4` | 520 | `0x013EB11D` | 2 | 19 | 418 |
| 154 | `0x15DCC` | 520 | `0x013EB11E` | 2 | 19 | 418 |
| 155 | `0x15FD4` | 520 | `0x013EB11F` | 2 | 19 | 418 |
| 156 | `0x161DC` | 520 | `0x013EB120` | 2 | 19 | 418 |
| 157 | `0x163E4` | 520 | `0x013EB121` | 2 | 19 | 418 |
| 158 | `0x165EC` | 520 | `0x013EB122` | 2 | 19 | 418 |
| 159 | `0x167F4` | 520 | `0x013EB123` | 2 | 19 | 418 |
| 160 | `0x169FC` | 520 | `0x013EB124` | 2 | 19 | 418 |
| 161 | `0x16C04` | 520 | `0x013EB125` | 2 | 19 | 418 |
| 162 | `0x16E0C` | 520 | `0x013EB126` | 2 | 19 | 418 |
| 163 | `0x17014` | 68 | `0x013EB188` | 5 | 4 | 16 |
| 164 | `0x17058` | 68 | `0x013EB189` | 5 | 4 | 16 |
| 165 | `0x1709C` | 68 | `0x013EB18A` | 5 | 4 | 16 |
| 166 | `0x170E0` | 68 | `0x013EB18B` | 5 | 4 | 16 |
| 167 | `0x17124` | 68 | `0x013EB18C` | 5 | 4 | 16 |
| 168 | `0x17168` | 980 | `0x013EB16E` | 2 | 30 | 834 |
| 169 | `0x1753C` | 1852 | `0x013EB170` | 2 | 70 | 1547 |
| 170 | `0x17C78` | 132 | `0x013EB178` | 2 | 7 | 79 |
| 171 | `0x17CFC` | 24 | `0x013EB179` | 1 | 0 | 1 |
| 172 | `0x17D14` | 24 | `0x013EB17A` | 1 | 0 | 1 |
| 173 | `0x17D2C` | 124 | `0x013EB17B` | 3 | 7 | 66 |
| 174 | `0x17DA8` | 24 | `0x013EB17C` | 1 | 0 | 1 |
| 175 | `0x17DC0` | 56 | `0x013EB18D` | 4 | 2 | 15 |
| 176 | `0x17DF8` | 52 | `0x013EB187` | 2 | 2 | 20 |

The routine below parses the container, validates the size table and every block span, and prints each block's header values.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(data.Slice(at, 4));
static ushort ReadU16(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt16LittleEndian(data.Slice(at, 2));

static void ParseMiscB1(string path)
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

No reader function is listed for `Misc_B1` in the reader table. The event-data loader and block readers cited under Fields decode this same block layout when an event data file is requested; their DAT-file mapping gives file id `67614` for event file number `2003`. The catalogue records no load of this file and no server request for event file `2003` was confirmed, so the file's actual loading path remains unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67614 | `ROM/216/46.DAT` | 97836 | unknown |
<!-- xidats:generated:end files -->
