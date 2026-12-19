# `Chunk_01`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `82518` files, ids `0..109480` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 82518 / seen-unexplained 0` |
| **Readers** | none documented yet |
| **Occurrence** | occurs in every Resource file (`82518` of `82518`); meaning not yet confirmed |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

The December 11 volume and file tables assign **82,489 IDs** to these resource streams outside the dedicated zone-data ranges. IDs can share a path. Scanning by ID gives **129,434 group headers and 129,435 terminators**. The first-byte rule for [Misc_78](Misc_78.md) takes 38 of those IDs, accounting for 53 groups and 53 terminators. Its first byte also starts a valid resource tag. Excluding those IDs leaves 82,451 IDs, 129,381 groups and 129,382 terminators.

For a complete file scan, continue by record length to EOF. In `ROM/71/31.DAT`, the initial group closes at byte 154,208. Another group starts at 154,224 and closes at 176,176. A final terminator at 176,192 has no matching opener in a linear scan. Report that condition without popping an empty stack. Stopping when the initial group closes misses the trailing records.

The generated blocks below and above use the older 82,518-ID catalogue. The field counts in this page's text refer to that catalogue unless explicitly dated.

Type-`0x01` records are the group records of a resource-container DAT file. Every one of the 82,518 resource-container files in the catalogue begins with a type-`0x01` root record, and a file may contain additional type-`0x01` records nested inside groups; the type-`0x00` record named `end` closes the innermost open group. All 129,444 type-`0x01` records in the catalogue are 32 bytes long: the common 16-byte chunk header followed by a 16-byte payload.

The resource loader at `0x100730C0` reads a DAT file and passes its bytes to the tree builder at `0x10073520`. The builder accepts the stream only when its first record has type `0x01`, creates the root resource through `0x10071360`, and then walks the following records. Each further type-`0x01` record creates a resource through `0x10071360`, opens a new nesting level, and becomes the current parent; each type-`0x00` record closes the current level and restores the parent from the open record's parent link. The factory at `0x10071360` has a dedicated `type 0x01` case that allocates a resource container object, whose descriptor loader `0x10071EF0` copies the whole 32-byte record, header and payload included. Resource tree searches at `0x100725B0`, `0x10072520`, `0x10072630`, `0x100729C0`, `0x100743A0`, `0x100744C0` and `0x10072700` also count type-`0x01` records as opening a nesting level and type-`0x00` records as closing one.

The payload's last three words map to the runtime registration fields of a resource group head (`+0x34`, `+0x38` and `+0x3C` of the loaded object). The descriptor copy at `0x10071EF0` copies the whole 32-byte record, so the on-disk words become the initial contents of those fields; the loaders and searches write and read them as runtime state. The first payload word is copied into the object at `+0x30` but is not interpreted by the listed readers. The reason each group carries a particular four-byte tag is not recorded by the listed readers; the catalogue marks none of these files as seen loaded.

## Layout

All integers are little endian. Structures are packed without implicit alignment. The enclosing chunk header and the type-`0x01` payload are separate structures: offsets in `ResourceChunkHeader` are relative to the chunk start, and offsets in `Chunk01Payload` are relative to the payload, 16 bytes after the chunk header.

| Layout parameter | Bytes / field |
|---|---:|
| **chunk-header-size** | `16` |
| **record-size** | `16` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    char descriptorTag[4];          // +0x00
    uint32_t encodedLengthAndType;  // +0x04
    uint32_t referenceChainHandle;  // +0x08
    uint32_t nextResourceSlot;      // +0x0C
};
struct Chunk01Payload {
    uint32_t copiedPayloadWord10;   // +0x00 (chunk +0x10)
    uint32_t registrationId;        // +0x04 (chunk +0x14)
    uint32_t registrationGeneration;// +0x08 (chunk +0x18)
    uint32_t nextHeadCell;          // +0x0C (chunk +0x1C)
};
#pragma pack(pop)
```

Every type-`0x01` record is 32 bytes: the 16-byte chunk header followed by the 16-byte payload. No payload bytes follow the structure.

## Fields

Values below are from the generated census over every type-`0x01` record in every file of this page. Each use is taken from the December instructions of the readers listed on this page.

### descriptorTag

Four bytes at chunk offset `+0x00`, treated as a 32-bit descriptor tag. `0x10071EF0` copies the tag into the resource at `+0x20`. Searches compare it with a requested tag: `0x100725B0`, `0x10072520`, `0x10072630`, `0x100729C0`, `0x100723B0` and `0x100744C0` read the copy as the descriptor tag. For type-`0x01` records the tag names the group. The census reports 3,897 distinct tags: element byte values run from `32` (`0x20`) to `122` (`0x7A`), and the most common are `mot_` (5,354 records), `ef_i` (2,029) and `em_b` (1,702).

### encodedLengthAndType

Little-endian 32-bit word at chunk offset `+0x04`. Bits `0..6` are the record type; every one of the 129,444 type-`0x01` records has `0x01` there. Bits `7..25` hold the record length in 16-byte units, including the 16-byte header, so the byte length is `((word >> 7) & 0x7FFFF) * 16`; every record has length 2 units. `0x10073520` tests the low seven bits against 1 for the root record, and `0x10071360` switches on the low seven bits to select the type-`0x01` allocation. `0x10071EF0` copies `16 * ((word >> 7) & 0x7FFFF)` bytes from the record start. The census reports 3 distinct values: `257` (`0x101`) in 129,430 records, `2147483905` (`0x80000101`) in 13 and `536871169` (`0x20000101`) in 1; bits 0 and 8 are always set, and bits 29 and 31 are set in those 14 records. The listed readers mask bits `0..6` and `7..25` only, so the meaning of bits 26..31 is unverified.

### referenceChainHandle

32-bit word at chunk offset `+0x08`. `0x10071EF0` copies it into the loaded resource at `+0x28`, the reference-chain slot that `0x10072360` reads to obtain a resource's parent or root. The tree builder at `0x10073520` fills that runtime slot with a handle cell. The census classifies the on-disk word as always zero (`0` in all 129,444 records).

### nextResourceSlot

32-bit word at chunk offset `+0x0C`. `0x10071EF0` copies it into the loaded resource at `+0x2C`, the next-resource slot that the registry search at `0x10073D20` follows. The census classifies the on-disk word as always zero (`0` in all 129,444 records).

### copiedPayloadWord10

32-bit word at payload offset `+0x00` (chunk offset `+0x10`). `0x10071EF0` copies it into the loaded object at `+0x30`; no listed reader reads or interprets the copy. The census classifies it as a small set of 11 values: `0` in 97,456 records, `0x20000000` in 13,378, `0xA0000000` in 12,880, `0x60000000` in 4,870, `0x40000000` in 587, `0x10000000` in 157, `0xC0000000` in 79, `0x1FC8A44` in 33, `0x80000000` in 2, and `0x6F6F543B` and `0xE0000000` once each.

### registrationId

32-bit word at payload offset `+0x04` (chunk offset `+0x14`). In the loaded object it sits at `+0x34`, the registration identifier of a group root: `0x100733E0` writes the requested identifier there and reads it while scanning registered resources, and `0x10073E70` and `0x10074310` compare it with lookup keys. The census classifies the on-disk word as a small set of 3 values: `0` in 129,410 records, `4036` (`0xFC4`) in 33 and `3896172` (`0x3B736C`) in 1; every value is a multiple of 4.

### registrationGeneration

32-bit word at payload offset `+0x08` (chunk offset `+0x18`). In the loaded object it sits at `+0x38`, the generation stamp that searches `0x100723B0`, `0x10072700` and `0x100744C0` write and compare to mark visited group heads. The census classifies the on-disk word as a small set of 3 values: `0` in 129,410 records, `16834560` (`0x100E000`) in 33 and `17452812` (`0x10A4F0C`) in 1; every value is a multiple of 12.

### nextHeadCell

32-bit word at payload offset `+0x0C` (chunk offset `+0x1C`). In the loaded object it sits at `+0x3C`, the first-child handle cell of a group: `0x10073520` stores the first child's cell there when a group closes, and `0x100723B0`, `0x10072700` and `0x100744C0` follow it to reach a group's children. The census classifies the on-disk word as a small set of 4 values: `0` in 129,409 records, `3758096512` (`0xE0000080`) in 33, `16298780` (`0xF8B31C`) in 1 and `17452812` (`0x10A4F0C`) in 1; every value is a multiple of 4.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`82,518` of `82,518` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x01 chunk header | 129,444 | 82,518 |
| `Chunk01Payload` | repeated after the 0-byte payload prefix (as many as fit) | 129,444 | 82,518 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `descriptorTag` | `char[4]` | +0x00 | widely variable | 3,897 distinct; element values 32 (0x20) .. 122 (0x7A); most common `"mot_"` ×5,354, `"ef_i"` ×2,029, `"em_b"` ×1,702 |
| `encodedLengthAndType` | `uint32_t` | +0x04 | small set (3 values) | `257 (0x101)` ×129,430, `536871169 (0x20000101)` ×1, `2147483905 (0x80000101)` ×13; bits set: 0, 8, 29, 31 (always set: 0, 8) |
| `referenceChainHandle` | `uint32_t` | +0x08 | always zero | `0` |
| `nextResourceSlot` | `uint32_t` | +0x0C | always zero | `0` |
| `copiedPayloadWord10` | `uint32_t` | +0x00 | small set (11 values) | `0` ×97,456, `33327684 (0x1FC8A44)` ×33, `268435456 (0x10000000)` ×157, `536870912 (0x20000000)` ×13,378, `1073741824 (0x40000000)` ×587, `1610612736 (0x60000000)` ×4,870, `1869567035 (0x6F6F543B)` ×1, `2147483648 (0x80000000)` ×2, `2684354560 (0xA0000000)` ×12,880, `3221225472 (0xC0000000)` ×79, `3758096384 (0xE0000000)` ×1 |
| `registrationId` | `uint32_t` | +0x04 | small set (3 values) | `0` ×129,410, `4036 (0xFC4)` ×33, `3896172 (0x3B736C)` ×1; every value a multiple of 4 |
| `registrationGeneration` | `uint32_t` | +0x08 | small set (3 values) | `0` ×129,410, `16834560 (0x100E000)` ×33, `17452812 (0x10A4F0C)` ×1; every value a multiple of 12; bits set: 2, 3, 8, 9, 10, 11, 13, 14, 15, 17, 19, 24 |
| `nextHeadCell` | `uint32_t` | +0x0C | small set (4 values) | `0` ×129,409, `16298780 (0xF8B31C)` ×1, `17452812 (0x10A4F0C)` ×1, `3758096512 (0xE0000080)` ×33; every value a multiple of 4 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `descriptorTag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `encodedLengthAndType` | `ResourceChunkHeader` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `referenceChainHandle` | `ResourceChunkHeader` | `0x100723B0` (+0x8 at 0x10072457); `0x10072520` (+0x8 at 0x10072575); `0x100725B0` (+0x8 at 0x10072601); `0x10072630` (+0x8 at 0x10072696); `0x10072700` (+0x8 at 0x10072798); `0x100729C0` (+0x8 at 0x10072A47); `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF); `0x100744C0` (+0x8 at 0x100744E3, 0x1007455E, 0x1007457D, 0x10074604 and 1 more) |
| `nextResourceSlot` | `ResourceChunkHeader` | `0x100744C0` (+0xC at 0x100744E0, 0x10074572, 0x10074633) |
| `copiedPayloadWord10` | `Chunk01Payload` | offset 0: not matched (every plain register read would match) |
| `registrationId` | `Chunk01Payload` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `registrationGeneration` | `Chunk01Payload` | `0x100723B0` (+0x8 at 0x10072457); `0x10072520` (+0x8 at 0x10072575); `0x100725B0` (+0x8 at 0x10072601); `0x10072630` (+0x8 at 0x10072696); `0x10072700` (+0x8 at 0x10072798); `0x100729C0` (+0x8 at 0x10072A47); `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF); `0x100744C0` (+0x8 at 0x100744E3, 0x1007455E, 0x1007457D, 0x10074604 and 1 more) |
| `nextHeadCell` | `Chunk01Payload` | `0x100744C0` (+0xC at 0x100744E0, 0x10074572, 0x10074633) |

Readers decoded: `0x10071360`, `0x10071EF0`, `0x10072360`, `0x100723B0`, `0x10072520`, `0x100725B0`, `0x10072630`, `0x10072700`, `0x100729C0`, `0x100730C0`, `0x100733E0`, `0x10073520`, `0x10073B50`, `0x10073D20`, `0x10073E70`, `0x10074310`, `0x100743A0`, `0x100744C0`, `0x10074700`, `0x10074710`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The file is a chain of records. Each record starts with a 16-byte header; read the little-endian word at chunk offset `+0x04`, take bits `0..6` as the type and bits `7..25` as the record length in 16-byte units (including the 16-byte header), and advance by `((word >> 7) & 0x7FFFF) * 16`. Reject a zero length or a record that runs past EOF. A type-`0x01` record is always 32 bytes: the 16-byte header followed by the 16-byte `Chunk01Payload`.

The first record of a resource-container file must be type `0x01`; it is the root group. Read records in order, treating each type-`0x01` record as opening a nested group and each type-`0x00` record as ending the innermost open group. No decompression, descrambling, encryption or other transformation applies to type-`0x01` content: the loader copies the record bytes unchanged.

The program below scans `ROM/0/0.DAT`, validates each record boundary, and prints every type-`0x01` tag with its 16 payload bytes:

```cpp
#include <cstdint>
#include <fstream>
#include <iostream>
#include <iterator>
#include <stdexcept>
#include <string>
#include <vector>

static uint32_t readU32LE(const uint8_t* p) {
    return uint32_t(p[0]) | (uint32_t(p[1]) << 8) |
           (uint32_t(p[2]) << 16) | (uint32_t(p[3]) << 24);
}

int main() {
    std::ifstream in("ROM/0/0.DAT", std::ios::binary);
    if (!in) throw std::runtime_error("cannot open DAT file");
    std::vector<uint8_t> file((std::istreambuf_iterator<char>(in)), {});
    size_t offset = 0;
    bool first = true;
    while (offset < file.size()) {
        if (file.size() - offset < 16) throw std::runtime_error("short record header");
        const uint8_t* record = file.data() + offset;
        const uint32_t word = readU32LE(record + 4);
        const size_t units = size_t((word >> 7) & 0x7FFFFu);
        const size_t recordBytes = units * 16u;
        if (recordBytes < 16 || recordBytes > file.size() - offset)
            throw std::runtime_error("invalid record length");
        const uint32_t type = word & 0x7Fu;
        if (first && type != 1) throw std::runtime_error("missing type-0x01 root");
        first = false;
        if (type == 1) {
            if (recordBytes != 32) throw std::runtime_error("type-0x01 record is not 32 bytes");
            const std::string tag(reinterpret_cast<const char*>(record), 4);
            const uint32_t copiedPayloadWord10 = readU32LE(record + 0x10);
            std::cout << tag << " word10=0x" << std::hex << copiedPayloadWord10 << '\n';
        }
        offset += recordBytes;
    }
    if (offset != file.size()) throw std::runtime_error("record chain does not end at EOF");
}
```

## Readers

- `0x100730C0` loads a DAT resource by file id and starts building its resource tree.
- `0x100733E0` opens a named DAT file, calls `0x10073520` to build its record tree, and stamps the root's registration id.
- `0x10073520` parses the record stream: it requires a type-`0x01` root, pushes each nested type-`0x01` record on a group stack, and pops on type `0x00`.
- `0x10071360` creates the resource for a record; the type-`0x01` case allocates a resource container object and calls its descriptor loader.
- `0x10071EF0` copies the record bytes, header and payload, into the loaded resource.
- `0x10073B50` registers a resource and dispatches its slot-8 validation.
- `0x10074700` is the resource container's slot-8 validation, which does no work.
- `0x10074710` is the resource container's disposal slot, which runs the common resource detach path.
- `0x100725B0` searches a resource group by type and tag, counting type-`0x01` records as opens and type `0x00` as closes.
- `0x10072520` searches under a start node with the same type-`0x01`/type-`0x00` depth tracking.
- `0x100729C0` visits matching resource handles within the same nesting boundary.
- `0x10072630` walks nested resource nodes within the same nesting boundary.
- `0x100723B0` searches a resource tree using type-`0x01` roots and their marked child lists.
- `0x10072360` returns a resource's parent link or null.
- `0x10072700` searches registered resources and treats a type-`0x01` record as a search head.
- `0x10073D20` walks resource registry links through the resource's next-resource slot.
- `0x100743A0` initializes a resource query from a node, tracking type-`0x01` nesting.
- `0x100744C0` advances a resource query through type-`0x01` child lists and stops at a type-`0x00` close.
- `0x10073E70` looks up a keyed group resource by its registration id.
- `0x10074310` finds a cached resource by registration id.

<!-- xidats:generated:begin readers -->
- `0x100730C0`
- `0x100733E0`
- `0x10073520`
- `0x10071360`
- `0x10071EF0`
- `0x10073B50`
- `0x10074700`
- `0x10074710`
- `0x100725B0`
- `0x10072520`
- `0x100729C0`
- `0x10072630`
- `0x100723B0`
- `0x10072360`
- `0x10072700`
- `0x10073D20`
- `0x100743A0`
- `0x100744C0`
- `0x10073E70`
- `0x10074310`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 1 | `ROM/0/1.DAT` | 3753968 | unknown |
| 2 | `ROM/0/2.DAT` | 339696 | unknown |
| 3 | `ROM/0/3.DAT` | 48 | unknown |
| 13 | `ROM/0/13.DAT` | 16464 | unknown |
| 14 | `ROM/0/14.DAT` | 10880 | unknown |
| 15 | `ROM/0/15.DAT` | 10880 | unknown |
| 16 | `ROM/0/16.DAT` | 10880 | unknown |
| 17 | `ROM/0/17.DAT` | 10880 | unknown |
| 18 | `ROM/0/18.DAT` | 10880 | unknown |
| 19 | `ROM/0/19.DAT` | 10880 | unknown |
| 20 | `ROM/0/20.DAT` | 10880 | unknown |
| 21 | `ROM/0/21.DAT` | 10880 | unknown |
| 23 | `ROM/0/23.DAT` | 73872 | unknown |
| 24 | `ROM/0/24.DAT` | 3392 | unknown |
| 25 | `ROM/0/25.DAT` | 3808 | unknown |
| 26 | `ROM/0/26.DAT` | 4448 | unknown |
| 27 | `ROM/0/27.DAT` | 4960 | unknown |
| 78 | `ROM/118/111.DAT` | 4060608 | unknown |
| 79 | `ROM/118/112.DAT` | 416016 | unknown |
| 80 | `ROM/118/113.DAT` | 472272 | unknown |
| 81 | `ROM/118/114.DAT` | 403344 | unknown |
| 82 | `ROM/118/115.DAT` | 481392 | unknown |
| 83 | `ROM/118/116.DAT` | 98384 | unknown |
| 92 | `ROM/216/123.DAT` | 94160 | unknown |
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 359 | `ROM/1/48.DAT` | 829456 | unknown |
| 360 | `ROM/1/49.DAT` | 739072 | unknown |
| 361 | `ROM/1/50.DAT` | 933280 | unknown |
| 362 | `ROM/1/51.DAT` | 1402336 | unknown |
| 363 | `ROM/1/52.DAT` | 730304 | unknown |
| 364 | `ROM/1/53.DAT` | 1390288 | unknown |
| 365 | `ROM/1/54.DAT` | 1384576 | unknown |
| 366 | `ROM/1/55.DAT` | 1375664 | unknown |
| 367 | `ROM/1/56.DAT` | 908432 | unknown |
| 368 | `ROM/1/57.DAT` | 1140640 | unknown |
| 369 | `ROM/1/58.DAT` | 1097312 | unknown |
| 370 | `ROM/1/59.DAT` | 994416 | unknown |
| 371 | `ROM/1/60.DAT` | 883072 | unknown |
| 372 | `ROM/0/40.DAT` | 1299696 | unknown |
| 373 | `ROM/0/40.DAT` | 1299696 | unknown |
| 374 | `ROM/1/61.DAT` | 1561040 | unknown |
| 375 | `ROM/1/62.DAT` | 1417504 | unknown |
| 376 | `ROM/1/63.DAT` | 1347328 | unknown |
| 377 | `ROM/1/64.DAT` | 1398800 | unknown |
| 378 | `ROM/1/65.DAT` | 1319632 | unknown |
| 379 | `ROM/1/66.DAT` | 1298640 | unknown |
| 380 | `ROM/1/67.DAT` | 1313712 | unknown |

82468 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
