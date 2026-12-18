# `ZoneEvents`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `299` files, ids `5820..85034` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 299 / never-used 0 / unknown 0 / seen-unexplained 0` |
| **Readers** | `0x100AEDF0`<br>`0x100AEC70`<br>`0x100AEB30`<br>`0x100AEF90`<br>`0x100AF270`<br>`0x100BD220`<br>`0x1008EEB0`<br>`0x100BD290`<br>`0x100BCEC0`<br>`0x100BC370`<br>`0x100AF5B0` |
<!-- xidats:generated:end info -->

## Description

Zone event files hold the per-entity event tables and bytecode used when event scripts run in a zone. The client selects an event file while initializing a zone event, loads it asynchronously, then walks its blocks and starts the blocks that match the current event and loaded entities.

For zone IDs 0 through 255, the event-file ID is `5820 + zoneId`. For IDs 256 through 511, it is `84991 + (zoneId - 256)`. The event-file read routine `0x100AEC70` takes an event file number rather than a zone id and continues the same rule: numbers below `0x100` add 5,820, `0x100` to `0x3E7` add 84,735, `0x3E8` to `0x7CF` add 56,881, and `0x7D0` and up add 65,611. Numbers from 2000 up are zone overlays, numbered event file − 1,000 (ffximain `EventMessageState.cpp`; [XiPackets](https://github.com/atom0s/XiPackets) packet `0x0032`, AGPL-3.0), and 1000 and 1001 are the two Aht Urhgan Whitegate event files. Files in those ranges are currently catalogued on [Misc_01](Misc_01.md), [Misc_09](Misc_09.md), [Misc_0B](Misc_0B.md), [Misc_12](Misc_12.md), [Misc_15](Misc_15.md), [Misc_1F](Misc_1F.md), [Misc_53](Misc_53.md) and [Misc_B1](Misc_B1.md). The file's block directory pairs each entity block with its byte length so the client can advance to the next block.

## Layout

| **header-size** | `4` |

```cpp
struct ZoneEventsFileHeader {
  uint32_t blockCount;
};
```

The fixed header is followed by `blockCount` little-endian `uint32_t` block sizes. The first block starts at file offset `4 + 4 * blockCount`; each block occupies the corresponding number of bytes. All block sizes are divisible by four, which matches the reader's four-byte stepping.

Each block is variable length. Let `E` be `eventCount` and `D` be `referenceCount`; offsets below are relative to the block start.

| Offset | Type | Field | Meaning |
|---|---|---|---|
| `0` | `uint32_t` | `actorReference` | Reference resolved to an entity and event value by `0x100AF270`. |
| `4` | `uint32_t` | `eventCount` | Number of entries in both event arrays. |
| `8` | `uint16_t[E]` | `eventOffsets` | Byte offsets into this block's bytecode, one per event. |
| `8 + 2*E` | `uint16_t[E]` | `eventIds` | Event tags paired by index with `eventOffsets`. |
| `8 + 4*E` | `uint16_t` | `referenceCount` | Number of 32-bit values in the reference table. This could also be the low half of a 32-bit count; see [below](#skippedwordafterreferencecount). |
| `10 + 4*E` | `uint16_t` | `skippedWordAfterReferenceCount` | A word the block reader steps over. It is 0 in every block. |
| `12 + 4*E` | `uint32_t[D]` | `referenceValues` | Values selected by high-bit-set script operands. |
| `12 + 4*E + 4*D` | `uint32_t` | `bytecodeSize` | Stored byte count before the bytecode. The client reader skips this word. |
| `16 + 4*E + 4*D` | `uint8_t[bytecodeSize]` | `bytecode` | Event instructions. |

Any bytes remaining through the block's declared size are block tail bytes. The file reader advances by the declared block size, including this tail.

## Fields

### blockCount

Number of blocks in the file. The reader at `0x100AEF90` uses it to locate the size table's end and to bound the block walk. The generated census below gives its values across every file in this format.

### blockSizeBytes

One little-endian byte length per block. `0x100AEF90` reads each entry, shifts it right by two, and uses the result to advance through the file in four-byte units. Values for this count-sized table are unverified in the generated census because its length depends on `blockCount`.

### actorReference

The first word of a block. `0x100AEF90` passes it to `0x100AF270`, which resolves it to an event value and entity index before the block is checked and started. Values for variable-length blocks are unverified in the generated census.

### eventCount

Number of offsets and event IDs in the block. `0x100BD220` uses it to scan the IDs for the current event or the `0xFFFE` fallback tag. `0x100BD290` reads its low 16 bits to place the two arrays. Values for variable-length blocks are unverified in the generated census.

### eventOffsets

`eventCount` unsigned 16-bit byte offsets from the start of `bytecode`. `0x100BD290` stores a pointer to this array; `0x100BCEC0` uses its first entry to start the initial script and selects the matching entry when it chooses an event ID. Values for variable-length blocks are unverified in the generated census.

### eventIds

`eventCount` unsigned 16-bit tags paired by index with `eventOffsets`. `0x100BD220` and `0x100BD290` compare them with the current event ID and the `0xFFFE` fallback tag. Values for variable-length blocks are unverified in the generated census.

### referenceCount

Number of 32-bit entries in `referenceValues`. `0x100BD290` reads this count to locate the table and the bytecode-size word, then copies the count into the event state. Values for variable-length blocks are unverified in the generated census.

### skippedWordAfterReferenceCount

The 16-bit word immediately after `referenceCount`. `0x100BD290` advances over it while locating `referenceValues`; it does not load the word's value. It is 0 in all 22,087 blocks of the 299 files. Both a 16-bit count followed by an unused word and a single 32-bit count fit the data. The client does not show which one was intended.

### referenceValues

The `referenceCount` 32-bit values following the skipped word. `0x100BD290` stores a pointer to the table. `0x100AF5B0` reads an entry when a script variable operand has bit 15 set, using the low 15 bits as the index. Values for variable-length blocks are unverified in the generated census.

### bytecodeSize

Stored byte count immediately before `bytecode`. `0x100BD290` steps over this word to set the bytecode pointer but does not load or store its value. The client never reads this value in the listed event-data readers; the file's block-size table determines where the next block starts. Its values are unverified in the generated census.

### bytecode

The instruction bytes beginning after `bytecodeSize`. `0x100BC370` dispatches instructions from this data, and `0x100AF5B0` reads variable operands from it. `eventOffsets` select script entry positions. Values for variable-length blocks are unverified in the generated census.

### block tail

Any bytes between the declared bytecode end and the block boundary. `0x100AEF90` skips them when it advances by the full block size. The event-data reader does not inspect these bytes. In all 22,087 blocks of the 299 files, they are `(4 - bytecodeSize % 4) % 4` bytes of `0xFF`, so there are none when the size is already a multiple of four.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`299` of `299` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ZoneEventsFileHeader` | once at file offset 0 | 299 | 299 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `blockCount` | `uint32_t` | +0x00 | widely variable | 0 .. 502 (0x1F6), 143 distinct; most common `1` ×14, `4` ×14, `18 (0x12)` ×8, `35 (0x23)` ×8, `2` ×5 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `blockCount` | `ZoneEventsFileHeader` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x1008EEB0`, `0x100AEB30`, `0x100AEC70`, `0x100AEDF0`, `0x100AEF90`, `0x100AF270`, `0x100AF5B0`, `0x100BC370`, `0x100BCEC0`, `0x100BD220`, `0x100BD290`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the file as little-endian data. Check that the size table fits after the four-byte header. Start the first block after the table, then for each table entry parse the two counts and their dependent arrays, skip the word after `referenceCount`, and use `bytecodeSize` to extract the bytecode. Advance to the next block by the table entry, not by the parsed field cursor. Reject a file if a table, array, or bytecode span crosses its containing file or block.

The event-data path reads these fields directly. `0x100AEB30` waits for the event DAT and passes its buffer to `0x100AEF90`; it calls `0x1008A980` on the separate event-message buffer, not on the event DAT.

This C# example parses the real file `ROM3/0/67.DAT`:

```csharp
using System.Buffers.Binary;

static uint U32(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(data.Slice(at, 4));
static ushort U16(ReadOnlySpan<byte> data, int at) =>
    BinaryPrimitives.ReadUInt16LittleEndian(data.Slice(at, 2));

static void ReadZoneEvents(byte[] file)
{
    var data = file.AsSpan();
    int blockCount = checked((int)U32(data, 0));
    int blockStart = checked(4 + 4 * blockCount);
    if (blockStart > data.Length) throw new InvalidDataException("short size table");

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
        if (referenceCountAt + 4 > block.Length) throw new InvalidDataException("short event arrays");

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
        if (bytecodeAt > block.Length) throw new InvalidDataException("short reference table");
        int bytecodeSize = checked((int)U32(block, bytecodeSizeAt));
        if (bytecodeSize > block.Length - bytecodeAt) throw new InvalidDataException("short bytecode");
        var bytecode = block.Slice(bytecodeAt, bytecodeSize);

        // actorReference, offsets, ids, references, and bytecode are now available.
        blockStart = checked(blockStart + blockSize);
    }

    if (blockStart != data.Length) throw new InvalidDataException("trailing file bytes");
}

ReadZoneEvents(File.ReadAllBytes("ROM3/0/67.DAT"));
```

## Storage slip table

The list of items each Porter Moogle storage slip can hold is script data in the event files of the Porter Moogle zones. It is not in the item files: the slip records (item IDs 29312 to 29344 in file ID 55667) have item kind 27 and no item list. It is not in the client executable either: no slip item ID and no run of slip item IDs occurs in the image. The decoded lists are in [Storage slips](../Tables/StorageSlips.md).

### Where it is

Each Porter Moogle zone has two adjacent blocks: the Porter Moogle's own block and a companion block whose `actorReference` is the Porter Moogle's plus one. The companion block holds the table. These are all the zone event files that contain one:

| Zone | Name | File id | Path | Porter block | Companion block | Companion `actorReference` |
|---|---|---|---|---|---|---|
| 26 | Tavnazian Safehold | 5846 | `ROM3/0/92.DAT` | 141 | 142 | `0x0101A0B1` |
| 50 | Aht Urhgan Whitegate | 5870 | `ROM4/0/55.DAT` | 470 | 471 | `0x01032269` |
| 53 | Nashmau | 5873 | `ROM4/0/58.DAT` | 108 | 109 | `0x01035085` |
| 80 | Southern San d'Oria [S] | 5900 | `ROM/20/17.DAT` | 361 | 362 | `0x01050323` |
| 87 | Bastok Markets [S] | 5907 | `ROM/20/24.DAT` | 271 | 272 | `0x010572C9` |
| 94 | Windurst Waters [S] | 5914 | `ROM/20/31.DAT` | 333 | 334 | `0x0105E30F` |
| 210 | (no entry in the client's zone name table) | 6030 | `ROM/21/19.DAT` | 53 | 54 | `0x010D203F` |
| 231 | Northern San d'Oria | 6051 | `ROM/21/40.DAT` | 227 | 228 | `0x010E7116` |
| 235 | Bastok Markets | 6055 | `ROM/21/44.DAT` | 115 | 116 | `0x010EB0AD` |
| 240 | Port Windurst | 6060 | `ROM/21/49.DAT` | 191 | 192 | `0x010F00D3` |
| 245 | Lower Jeuno | 6065 | `ROM/21/54.DAT` | 208 | 209 | `0x010F50F3` |
| 247 | Rabao | 6067 | `ROM2/13/46.DAT` | 60 | 61 | `0x010F7052` |
| 248 | Selbina | 6068 | `ROM/21/57.DAT` | 93 | 94 | `0x010F8071` |
| 249 | Mhaura | 6069 | `ROM/21/58.DAT` | 111 | 112 | `0x010F9089` |
| 250 | Kazham | 6070 | `ROM2/13/47.DAT` | 113 | 114 | `0x010FA087` |
| 252 | Norg | 6072 | `ROM2/13/49.DAT` | 97 | 98 | `0x010FC078` |
| 256 | Western Adoulin | 84991 | `ROM9/5/53.DAT` | 270 | 271 | `0x0110017D` |
| 280 | Mog Garden | 85015 | `ROM/303/28.DAT` | 104 | 105 | `0x0111807E` |

Block numbers count from 0 in file order. Every companion block is 29,808 bytes with 6 events, 4,121 `referenceValues` and 13,282 bytecode bytes, and the decoded table is the same in all 18 files. The Porter Moogle's own block (116 `referenceValues`) lists the 33 slip item IDs and 30 Dancer armour IDs; what the script does with the Dancer IDs is unverified.

### Layout

In the companion block:

| Part | Content |
|---|---|
| `referenceValues[0]` | `0`: the value of an empty entry |
| `referenceValues[1..32]` | the slip indexes 1 to 32 (slip index 0 uses `referenceValues[0]`) |
| `referenceValues[33]` | `192`: entries per slip |
| `referenceValues[34..4120]` | item IDs |
| event `eventOffsets[5]` (offset 5) | the table selector, run as request tag 5 |
| bytecode `0x262 + 0x180 * s` | the entry array of slip index `s` (0 to 32): 192 little-endian `uint16_t` operand words |

```cpp
// One slip's entry array: bytecode offset 0x262 + 0x180 * slipIndex in the companion block.
struct StorageSlipEntryArray {
  uint16_t entries[192]; // operand words; bit 15 set, low 15 bits index referenceValues
};
```

Slip index `s` is storage slip number `s + 1`. Its item ID comes from the Porter Moogle block's operand table at bytecode `0x0951` (block 208 in `ROM/21/54.DAT`); for the 33 slips it is `29312 + s`. Every entry word has bit 15 set, so it names `referenceValues[word & 0x7FFF]`. An entry that names `referenceValues[0]` is empty. In all 33 arrays the used entries come first, with no empty entry between them.

Entry `n` of a slip stands for bit `n & 31` of event number `n >> 5`. Read the six event numbers as 24 little-endian bytes and entry `n` is bit `n & 7` of byte `n >> 3`.

Example, `ROM/21/54.DAT`: the companion block starts at file offset `0x83314`, its `referenceValues` at `0x83338` and its bytecode at `0x873A0`. Slip index 0's array starts at `0x87602` with the words `0x8022, 0x8023, ...`. `referenceValues[0x22]` at `0x833C0` is `16084` (Ares' Mask), so entry 0 of Storage Slip 01 is item 16084.

### How the client reads it

The client has no slip-specific code. The Porter Moogle event script does the work with generic event instructions. The offsets below are bytecode offsets in `ROM/21/54.DAT` (zone 245): block 208 is the Porter Moogle (actor `0x010F50F2`), block 209 the companion (actor `0x010F50F3`). Every handler named is the client's; the opcode dispatcher is `0x100BC370` with its jump table at `0x100BCA50`, the instruction cursor is the word at event `+0x256` and the bytecode pointer is at `+0x20`.

Operands are 16-bit variable ids read by `0x100AF5B0` (and written by `0x100AF420`): bit 15 set names `referenceValues[id & 0x7FFF]`; ids `0x00` to `0x4F` are the event's Work_Local values; `0x1000` to `0x105F` are Work_Zone slots (`0x104899A8`); `0x1700` to `0x171F` are a second zone array (`0x10489B30`).

1. **Parameters.** The server starts the event with eight event numbers. The packet 0x34 handler `0x100A03C0` copies them to Work_Zone slots 2 to 9 (`0x104899B0..0x104899CF`); the packet 0x5C handler `0x100A01E0` rewrites the same slots after a withdrawal. The retrieve event (event index 3, ID `0x277A`, entry offset `0x000B`: `1A 9C 00` call `0x009C`) copies slots 2 to 7 to Work_Local 13 to 18 (opcode `0x03`, `0x100AFFB0`, at `0x00A1`..`0x00BA`) and slot 9 to Work_Local 11 (`0x00BF`). At `0x00C4` opcode `0x3E` tests bit 0 of slot 8; it only selects two extra messages.
2. **Slip item ID.** At `0x00D8` opcode `0x9D` subtype 0 (`0x100BA280`) reads entry `Work_Local[11]` of the operand table at `0x0951` (33 reference operands naming item IDs 29312 to 29344) into Work_Local 12.
3. **Companion request.** The subroutine at `0x09B1` stores the slip index in variable `0x1716` (`03 16 17 0b 00`), cancels the companion's requests (`7A 00`, `0x100B3B40`), queues request tag 5 on actor `0x010F50F3` (`27 0b f3 50 0f 01 05`, `0x100B3A20`; ReqSet `0x100B3810` starts the request at that block's `eventOffsets[5]`), and waits for it (`29` at `0x100B40E0`, `2A` at `0x100B4370`).
4. **Case chain.** The companion's tag 5 (offset `0x0005`) compares variable `0x1716` with `referenceValues[0..32]` (`02 16 17 rr 80 80 tt tt`, opcode `0x02`, `0x100AFE00`). On a match, opcode `0x9D` subtype 2 (`9D 02 dd dd 00 80`) stores the address of that slip's array and the companion's `referenceValues` in Ptr_Work_Zone slot 0 (`0x1048A9A8` and `0x1048A898`; the client's own error strings name it, for example "ERROR!:set Ptr_Work_Zone Over[%d]"). Then `0x0236`..`0x0261` counts the non-empty entries (loop bound `referenceValues[33]`, 192) into variable `0x1717`.
5. **Bit loop.** Back in the Porter Moogle, the subroutine at `0x06A6` loops Work_Local 3 over 0 to 5 (`referenceValues[53]` = 6) and Work_Local 2 over 0 to 31 (`referenceValues[54]` = 32). `9D 00 31 09 13 00 03 00` loads parameter word `Work_Local[3]` (the table at `0x0931` names Work_Local 13 to 18) into Work_Local 19. `3E 13 00 02 00 ef 06` (`0x100B0340`) tests bit `Work_Local[2]` of it. For a set bit, `9D 03 03 80 00 00 18 00` (subtype 3) reads entry `Work_Local[24]` through slot 0; Work_Local 24 advances once per bit, so it is `32 * word + bit`. Subtype 3 swaps in the stored array and reference table, so `0x100AF5B0` resolves the entry word to its item ID. A non-zero ID counts one stored item.
6. **Retrieve list.** The top menu (`24 0b 80 03 80 0a 00` at `0x0120`, `0x100B2360` → `0x100B26E0`; `25` at `0x0127`, `0x100B2A30`, which stores the chosen row in Work_Zone slot 0) branches: row 0 calls the retrieve list at `0x04D5`, row 1 the list of every item the slip can hold at `0x0396` (no bit test), row 2 ends. The retrieve list repeats the bit loop page by page: `0x0561`..`0x056B` computes the entry index `32 * word + bit`, `0x0570` reads the entry through slot 0, and `d4 03 2d 00 14 00` at `0x058F` (opcode `0xD4` subtype 3, `0x100B2506`) puts that item ID on menu row `Work_Local[45]` (1 to 16). The menu `d4 02 37 80 30 00 0a 00` at `0x05C5` and `25` at `0x05CD` wait for the player: row 0 is the previous page, row 17 the next page, row 18 leaves.
7. **Option.** For an item row, `0x060F`..`0x0624` sets Work_Zone slot 1 to `(page - 1) * 16 + row - 1`, and `43 00` at `0x0629` (`0x100B6490` → `0x100A0600`) sends packet 0x05B with that value as its option (`+8`, read from `0x104899AC`). `43 01` at `0x062B` waits until packet 0x052 mode 1 (`0x100A2183`) clears the wait flag `0x10486758`; the script then reloads Work_Local 13 to 18 from the updated slots and recounts.

Kind 27 has no case of its own in the item information window: entry 27 of the item kind jump table in `0x1013EC80` leads to the default case at `0x1013F4A6`, which tests only items 3528, 4237 and 5414. The client copies a slip's 28 bytes of item extra data like any other item's and never reads them as slip data. The entry bits reach the client only as event numbers.

### Proven mapping

These follow from the handlers above and are re-checked by the program below on every slip of every Porter Moogle zone:

- **Bit to entry.** Bit `b` of parameter `d` (`d` = 0 to 5, `b` = 0 to 31) stands for entry `k = 32 * d + b` of the slip's array. Read the six parameters as 24 little-endian bytes and entry `k` is bit `k & 7` of byte `k >> 3`. Entries are not compacted, skipped or offset: the loop reads entry `k` only when bit `k` is set, and the bound (6 words of 32 bits, 192 entries) is the loop's own.
- **Option sent.** Picking an item sends its 0-based ordinal among the set bits, counted in bit order: `(page - 1) * 16 + row - 1`. It is not the entry index.
- **Porter to companion.** The Porter Moogle's retrieve event reaches the slip table only through request tag 5 to the companion actor (Porter Moogle actor + 1 in every zone); the request link is the only cross-actor request in the block.

### Extracting the table

The program below finds the table without any byte signature. It decodes the scripts with the client's instruction lengths and runs them with the handler semantics above.

1. **Client check.** It requires the install's `FFXiMain.dll` to match one of the SHA-256 values listed in the program (`checkedClientDlls`): the clients its instruction table has been checked against. It prints the SHA-256 of every table and DAT it reads.
2. **Porter Moogle by data.** For each zone it reads the entity names file (`6720 + zone`, or `86235 + zone` from 256, per `0x10095470`) and takes the row named `Porter Moogle`. The event file is `5820 + zone`, or `84991 + (zone - 256)`. The Porter Moogle's block is the one whose `actorReference` equals that entity number: `0x100AF270` passes an ordinary reference through as the actor ID.
3. **Retrieve event by decoding.** It walks every event of that block from its `eventOffsets` with a decoder whose lengths come from the handlers, including the operand-dependent ones (`0x9D`, `0xD4`, `0x7A`, `0x43`, `0xCC`). The menu opcodes `0x24` and `0xD4` subtypes 0 and 2 advance only once the message is ready, and `0x25`, `0x43` subtype 1, `0x29` and `0x2A` only once their wait ends; the decoder uses the advancing length. It requires exactly one request (`0x27`/`0x29`) to another, non-special actor, and exactly one event that reaches both that request and a bit test (`0x3E`). The talk event also reaches the request, to list a slip's contents, but it has no bit test.
4. **Execute.** An interpreter runs that event as the Porter Moogle with given parameters. It runs the companion request synchronously, in its own Work_Local, sharing Work_Zone, the `0x17xx` array and the pointer slots. It runs until the first wait for the player. Every variable or pointer slot read must have been set in the same run; an opcode outside its table fails with the opcode, file, block and offset.
5. **Slip variable and cases.** From one run it takes the single global the companion reads without setting it (`0x1716`) and requires its value to come from parameter 7 alone. It then runs the companion alone with a value no case holds and collects the constants the slip variable is compared with. They must be `0` to `N - 1`, so `N` (33) comes from the case chain.
6. **Per slip.** With all bits of parameters 0 to 5 set, the loop must read entries `0` to `n - 1` once each through one pointer slot (`n` = 192), and its bit tests must cover parameters 0 to 5. Parameter 6 set to 0 and to 1 must read the same entries. The slip item ID is the one table read indexed by parameter 7. Then each of the 224 bits of parameters 0 to 6 is set alone: each must read at most one entry, and together they must map one-to-one onto the `n` entries as `32 * parameter + bit`.
7. **Menus.** With a sparse set of bits the program plays the menus: it finds the one top-menu row that lists the stored items, and requires every listed row to show the value read through the pointer slot for its bit. Picking each row on page 1, and on page 2 after the row that shows the next page, must send its ordinal among the set bits.
8. **Output.** It prints one TSV row per non-empty entry (`slip_number` = slip index + 1, the slip item ID, the entry index, the item ID) after checking that every zone produced the identical table, plus a validation line per zone and a summary on standard error. A zero entry below a slip's last item is flagged.

### Assumptions

| # | What is assumed | Status | How the program detects a violation |
|---|---|---|---|
| 1 | Instruction lengths and meanings are the client's (dispatcher `0x100BC370`, table `0x100BCA50`, the handler VAs in the program) and the DATs belong to that client. | Read from the handlers of the first listed client. For each later client, the dispatcher, the jump table and every handler the program models were matched by address and moved by one common offset, so none changed size, and the program's own checks pass on that client's DATs. A same-size change inside a handler would not show up this way. | Hard failure if `FFXiMain.dll` is not a listed client (override `--unverified-client`); hard failure on any opcode or subtype not in the table. A changed length or meaning of a known opcode is not detectable: check the handlers of each new client before adding it to the list. The SHA-256 of every file read is printed. |
| 2 | The Porter Moogle is the EntityNames row named `Porter Moogle`. | Data, not code: English client data; other locales name it differently. | Hard failure on two such rows in a zone or none in any zone. A zone with none is skipped. |
| 3 | Zone to file ID rules: names `6720 + zone` / `86235 + zone`, events `5820 + zone` / `84991 + (zone - 256)`; the sub-zone names rule (1000 to 1299) is not used. | Proven (`0x10095470` for names, `0x100AEC70` for events). | A names file must start with the `none` row; a file that does not is skipped. |
| 4 | The Porter Moogle's event block is the one whose `actorReference` equals its entity number. | Proven (`0x100AF270` passes ordinary references through). | Hard failure unless exactly one block matches. |
| 5 | The retrieve logic is the one event that reaches both the only cross-actor request and a bit test. | Proven by the decode; request semantics `0x100B3A20`, `0x100B3810`. | Hard failure unless exactly one request target and exactly one such event exist. |
| 6 | The request runs to its end before the Porter Moogle continues. | Proven: `0x29` (`0x100B40E0`) and `0x2A` (`0x100B4370`) wait for the request. | Hard failure if the companion stops for anything but its end, or if `0x29`/`0x2A` name another request. |
| 7 | Nothing outside the run's own writes and the server's eight parameters affects the result. | Interpreter rule. | Hard failure on a read of any variable or pointer slot the run did not set (the client would read zero or a stale value). Parameter 6, which the client reads, is run as 0 and as 1, and the entries must agree. |
| 8 | The companion's case chain depends only on the slip variable. | Proven by execution. | Hard failure unless the companion reads exactly one global it did not set, its value comes only from parameter 7, it is compared only for equality with constants, and the constants are `0` to `N - 1`. |
| 9 | Opcodes `0x1D`, `0x1E`, `0x23`, `0x42`, `0x48` (messages and facing) and `0x7A` subtype 0 change no script variable. | Proven by disassembly: their handlers, two calls deep, call no variable setter (`0x100AF400`, `0x100AF420`, `0x100AF8D0`) and write none of the Work_Zone, `0x17xx` or pointer-slot arrays. | Nothing: the program treats them as no-ops. |
| 10 | Bit `k` is entry `k` (`k = 32 * d + b`). | Proven (`0x100B0340`, `0x100BA280` subtype 3). | Hard failure unless the single-bit runs map one-to-one as `32 * parameter + bit`. |
| 11 | A reference word is an item ID. | Proven: the value read through the pointer slot is what `0xD4` subtype 3 (`0x100B2506`) puts on the menu row as its item. | Hard failure if a listed row shows a value not read through the slot, or an entry word lacks bit 15. That the numbers exist in the item files is not checked. |
| 12 | Slip index to slip item ID comes from the Porter Moogle's own table (`0x0951` in block 208). | Proven by execution of `0x9D` subtype 0 indexed by parameter 7. | Hard failure unless exactly one such read occurs and it is non-zero. `slip_number` (index + 1) is a label only. |
| 13 | The menu control's row number for `0xD4` subtype 3 (`0x1014F730`) is the row it returns (`0x1014F880`, stored as row - 1 by `0x100B2A30`). | Not traced into the menu control. | Partly: picking each displayed row must send that row's ordinal; a uniform offset inside the control would not be seen. |
| 14 | The option sent is the 0-based ordinal among set bits. | Proven (`0x060F`..`0x0629`, `0x100A0600`). | Hard failure unless every played row on pages 1 and 2 sends its ordinal. |
| 15 | An entry whose word names `referenceValues[0]` is empty. | Known edge: Work_Local 47, the page counter, counts every set bit, while Work_Local 21 counts only non-empty entries, so a set bit on an empty entry shifts the ordinals of later items. | A zero entry below a slip's last item is flagged (none exist). |
| 16 | All Porter Moogle zones carry the same table. | Checked, not assumed. | Hard failure with the differences printed. |
| 17 | Server side: the server sends the slip's extra data unchanged as parameters 0 to 5 and the slip index as parameter 7, treats bit `k` as entry `k`, and reads the returned option as the ordinal among set bits. | Not provable from client files. The client side of each is proven (items 10 and 14). | Nothing. |
| 18 | The bytecode runs to the block end; `bytecodeSize` is not read. | Proven (`0x100BD290`). | A read past the block end fails. |
| 19 | The call stack holds 8 return offsets and operand indexes are signed 16-bit. | Proven (`0x100B0600`, `movsx` in `0x100BA280`). | Hard failure on a ninth nested call. |

### Validation

Run on a retail install, the program finds a Porter Moogle in 18 zones and decodes the same table from each (table SHA-256 `918030ca846e713332e83106dddcac24c10821fd9ca5633a47c228c8d2593579`): 33 slips of 192 entries, 4,088 of them non-empty, no empty entry below a slip's last item, 582 played selections per zone. Its TSV is identical, row for row, to the table in [Storage slips](../Tables/StorageSlips.md).

| Zone | File id | Porter block / actor | Retrieve event | Companion block / actor / tag |
|---|---|---|---|---|
| 26 | 5846 | 141 / `0x0101A0B0` | `0x026D` (index 3) | 142 / `0x0101A0B1` / 5 |
| 50 | 5870 | 470 / `0x01032268` | `0x03BF` (index 3) | 471 / `0x01032269` / 5 |
| 53 | 5873 | 108 / `0x01035084` | `0x014A` (index 3) | 109 / `0x01035085` / 5 |
| 80 | 5900 | 361 / `0x01050322` | `0x0295` (index 3) | 362 / `0x01050323` / 5 |
| 87 | 5907 | 271 / `0x010572C8` | `0x025B` (index 3) | 272 / `0x010572C9` / 5 |
| 94 | 5914 | 333 / `0x0105E30E` | `0x020D` (index 3) | 334 / `0x0105E30F` / 5 |
| 210 | 6030 | 53 / `0x010D203E` | `0x005E` (index 3) | 54 / `0x010D203F` / 5 |
| 231 | 6051 | 227 / `0x010E7115` | `0x036A` (index 3) | 228 / `0x010E7116` / 5 |
| 235 | 6055 | 115 / `0x010EB0AC` | `0x0223` (index 3) | 116 / `0x010EB0AD` / 5 |
| 240 | 6060 | 191 / `0x010F00D2` | `0x0366` (index 3) | 192 / `0x010F00D3` / 5 |
| 245 | 6065 | 208 / `0x010F50F2` | `0x277A` (index 3) | 209 / `0x010F50F3` / 5 |
| 247 | 6067 | 60 / `0x010F7051` | `0x008A` (index 3) | 61 / `0x010F7052` / 5 |
| 248 | 6068 | 93 / `0x010F8070` | `0x0473` (index 3) | 94 / `0x010F8071` / 5 |
| 249 | 6069 | 111 / `0x010F9088` | `0x0152` (index 3) | 112 / `0x010F9089` / 5 |
| 250 | 6070 | 113 / `0x010FA086` | `0x0135` (index 3) | 114 / `0x010FA087` / 5 |
| 252 | 6072 | 97 / `0x010FC077` | `0x00F6` (index 3) | 98 / `0x010FC078` / 5 |
| 256 | 84991 | 270 / `0x0110017C` | `0x002B` (index 3) | 271 / `0x0110017D` / 5 |
| 280 | 85015 | 104 / `0x0111807D` | `0x0322` (index 4) | 105 / `0x0111807E` / 5 |

The retrieve event's ID differs from zone to zone, so the program never assumes one. In every zone the slip variable is `0x1716`.

### Program

```csharp
// Determine the Porter Moogle storage-slip item lists of a FINAL FANTASY XI install by executing the
// event scripts with the retail client's event-VM semantics.
// No byte signature is assumed: the Porter Moogle is found by name, the retrieve event and the
// companion request by decoding, and the table by running the script.
// Usage: dotnet run SlipTableVm.cs -- "<install root>" [--unverified-client] > slips.tsv
// The TSV goes to standard output; the provenance report and the summary go to standard error.
// Any failure prints "FAIL: ..." and exits with code 1.
using System.Security.Cryptography;
using System.Text;

// SHA-256 of each FFXiMain.dll whose event-VM handlers this instruction table has been checked against.
// When Square Enix updates the client, check the handlers and add the new hash (see Assumptions, item 1).
string[] checkedClientDlls =
{
    "f2245d1c9d06e02c36624942483913f5120c0d40777fc1bb8703c6f4bda823e4",
    "b450dd1fe70208af15b3ffb4e39b1f30f5fcceb44229647cc4a3ee45a9a9758c",
};

string? rootArg = args.FirstOrDefault(a => !a.StartsWith("--"));
if (rootArg is null)
{
    Console.Error.WriteLine("usage: SlipTableVm \"<install root>\" [--unverified-client]");
    return 1;
}
string root = rootArg;
bool unverifiedClient = args.Contains("--unverified-client");
var log = Console.Error;
try
{
    var install = new Install(root);
    string dllSha = Install.Sha256(File.ReadAllBytes(Path.Combine(root, "FFXiMain.dll")));
    log.WriteLine($"# client FFXiMain.dll SHA-256 {dllSha}");
    if (!checkedClientDlls.Contains(dllSha))
    {
        if (!unverifiedClient)
            throw new VmFailure("FFXiMain.dll is not a client this instruction table has been checked against; check the event-VM handlers of this client and add its SHA-256 to checkedClientDlls (or pass --unverified-client)");
        log.WriteLine("# WARNING: the instruction table has not been checked against this client");
    }
    foreach (var (path, sha) in install.TableHashes) log.WriteLine($"# table {path} SHA-256 {sha}");

    var zones = new List<ZoneTable>();
    for (int zone = 0; zone < 512; zone++)
    {
        int namesId = zone < 256 ? 6720 + zone : 86235 + zone;        // 0x10095470
        int eventsId = zone < 256 ? 5820 + zone : 84991 + (zone - 256); // zone event file rule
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

This reading path is verified against the client by disassembly and by the program's execution of the scripts; it has not been observed in a running client.

## Readers

`0x100AEDF0` selects and queues event data when a zone event is initialized. `0x100AEC70` maps the event-file ID to a DAT number and queues the asynchronous read. `0x100AEB30` waits for the event and message files, then calls `0x100AEF90`.

`0x100AEF90` reads the file block count and size table, resolves each block's first word through `0x100AF270`, checks its event IDs with `0x100BD220`, and passes matching blocks through `0x1008EEB0` to `0x100BD290`. `0x100BD290` sets pointers to the block arrays and bytecode. `0x100BCEC0` selects a script offset and event ID; `0x100BC370` executes its bytecode; `0x100AF5B0` reads indexed reference values for script operands.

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

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 5820 | `ROM3/0/66.DAT` | 4 | mapped |
| 5821 | `ROM3/0/67.DAT` | 640 | mapped |
| 5822 | `ROM3/0/68.DAT` | 36092 | mapped |
| 5823 | `ROM3/0/69.DAT` | 240 | mapped |
| 5824 | `ROM3/0/70.DAT` | 127840 | mapped |
| 5825 | `ROM3/0/71.DAT` | 136076 | mapped |
| 5826 | `ROM3/0/72.DAT` | 29056 | mapped |
| 5827 | `ROM3/0/73.DAT` | 128136 | mapped |
| 5828 | `ROM3/0/74.DAT` | 31648 | mapped |
| 5829 | `ROM3/0/75.DAT` | 92744 | mapped |
| 5830 | `ROM3/0/76.DAT` | 26264 | mapped |
| 5831 | `ROM3/0/77.DAT` | 60752 | mapped |
| 5832 | `ROM3/0/78.DAT` | 54728 | mapped |
| 5833 | `ROM3/0/79.DAT` | 117076 | mapped |
| 5834 | `ROM3/0/80.DAT` | 23344 | mapped |
| 5835 | `ROM/19/80.DAT` | 633548 | mapped |
| 5836 | `ROM3/0/82.DAT` | 36292 | mapped |
| 5837 | `ROM3/0/83.DAT` | 23616 | mapped |
| 5838 | `ROM3/0/84.DAT` | 36272 | mapped |
| 5839 | `ROM3/0/85.DAT` | 23632 | mapped |
| 5840 | `ROM3/0/86.DAT` | 36280 | mapped |
| 5841 | `ROM3/0/87.DAT` | 23620 | mapped |
| 5842 | `ROM3/0/88.DAT` | 20608 | mapped |
| 5843 | `ROM3/0/89.DAT` | 29712 | mapped |
| 5844 | `ROM3/0/90.DAT` | 203500 | mapped |
| 5845 | `ROM3/0/91.DAT` | 212684 | mapped |
| 5846 | `ROM3/0/92.DAT` | 373020 | mapped |
| 5847 | `ROM3/0/93.DAT` | 21396 | mapped |
| 5848 | `ROM3/0/94.DAT` | 32116 | mapped |
| 5849 | `ROM3/0/95.DAT` | 76932 | mapped |
| 5850 | `ROM3/0/96.DAT` | 84116 | mapped |
| 5851 | `ROM3/0/97.DAT` | 35080 | mapped |
| 5852 | `ROM3/0/98.DAT` | 66572 | mapped |
| 5853 | `ROM3/0/99.DAT` | 91732 | mapped |
| 5854 | `ROM3/0/100.DAT` | 72392 | mapped |
| 5855 | `ROM3/0/101.DAT` | 93412 | mapped |
| 5856 | `ROM3/0/102.DAT` | 93532 | mapped |
| 5857 | `ROM3/0/103.DAT` | 27588 | mapped |
| 5858 | `ROM3/0/104.DAT` | 36876 | mapped |
| 5859 | `ROM3/0/105.DAT` | 1356 | mapped |
| 5860 | `ROM3/0/106.DAT` | 1356 | mapped |
| 5861 | `ROM3/0/107.DAT` | 1356 | mapped |
| 5862 | `ROM3/0/108.DAT` | 1356 | mapped |
| 5863 | `ROM3/0/109.DAT` | 18888 | mapped |
| 5864 | `ROM3/0/110.DAT` | 12220 | mapped |
| 5865 | `ROM/19/110.DAT` | 636388 | mapped |
| 5866 | `ROM4/0/51.DAT` | 224 | mapped |
| 5867 | `ROM4/0/52.DAT` | 224 | mapped |
| 5868 | `ROM4/0/53.DAT` | 128040 | mapped |
| 5869 | `ROM4/0/54.DAT` | 4 | mapped |

249 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->
