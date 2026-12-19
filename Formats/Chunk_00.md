# `Chunk_00`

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

Type-`0x00` chunks are the terminator records of Resource container DAT files. Every one of the `82,451` catalogued files on this page begins with a type-`0x01` record and ends with a 16-byte type-`0x00` record whose four tag bytes are `end\0` and whose packed word is `0x00000080`: type `0` in bits `0..6` and a length of one 16-byte unit in bits `7..25`. Within this classification there are `129,382` such chunks; a file can contain several when type-`0x01` groups are nested or repeated. The catalogue records no observed client load of these files; that does not show the client never loads them.

`0x100730C0` opens and reads a DAT file and passes its record stream to the tree walker `0x10073520`. The walker steps from record to record by the packed length, creates a resource object for each record through `0x10071360`, and links the chain. Type `0x00` has no dedicated case in `0x10071360`, so it takes the default `CMoResource` allocation and its descriptor loader `0x10071EF0` copies the whole 16-byte record into the object at `+0x20`. The tree walker treats a record whose low seven type bits are zero as the end of the current group: it moves back to the parent resource, stores the record's handle cell at offset `+0x3C` of the group resource, and decrements the group depth; at depth zero it stops walking. `0x10073840` is the alternative stream processor and applies the same type-zero group-close rule. The chunk carries no payload bytes; the four-byte tag, packed type-and-length word and eight trailing header bytes are all that is stored on disk.

## Layout

All integers are little-endian. The chunk is exactly the 16-byte record header; there is no payload after it.

| Layout parameter | Bytes / field |
|---|---:|
| **chunk-header-size** | `16` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    char descriptorTag[4];            // +0x00: "end\0" in every type-0x00 chunk
    uint32_t typeAndLength;           // +0x04: type in bits 0..6, length in 16-byte units in bits 7..25
    uint8_t linkSlotBytes[8];         // +0x08: eight header bytes copied into runtime link slots; zero on disk
};
#pragma pack(pop)
// A type-0x00 record is 16 bytes long (one unit); no bytes follow the header.
```

The packed word at `+0x04` gives the type in bits `0..6` and the total byte length as `((word >> 7) & 0x7FFFF) * 16`, including the 16-byte header. In every type-`0x00` chunk in the catalogue the word is `0x00000080`, so the type is `0` and the total length is `16`.

## Fields

The counts and values below come from the generated census over every file of this page. Each use is taken from the December instructions of the readers listed on this page.

### descriptorTag

Four bytes at chunk offset `+0x00`, copied by the descriptor loader `0x10071EF0` into the resource object's descriptor field at `+0x20` together with the rest of the 16-byte record. The walker `0x10073520` and the stream processor `0x10073840` dispatch on the type bits of `typeAndLength` rather than on this tag, so for a type-`0x00` record neither compares or interprets these four bytes. The census finds the same four bytes in all 129,382 records: the ASCII characters `end` followed by a zero byte (NUL-padded). The bytes are the record's descriptor tag value; no other meaning is verified.

### typeAndLength

Little-endian 32-bit word at chunk offset `+0x04`. `0x10071360` takes the type from bits `0..6` and the length from bits `7..25` as `((word >> 7) & 0x7FFFF) * 16` bytes; `0x10073520` and `0x10073840` use the same length to advance to the next record and test the type against zero to close the current group or end the walk. The census reports the constant value `128` (`0x80`) in all 129,382 records: bits `0..6` are zero and the length field is one unit. Bits `26..31` are not read by these operations.

### linkSlotBytes

Eight bytes at chunk offsets `+0x08..+0x0F`. `0x10071EF0` copies them into the in-memory resource descriptor at `+0x28` and `+0x2C`, which the resource manager uses as runtime handle-link slots; `0x10073520` and `0x10073840` overwrite or link those slots in memory rather than treating the on-disk bytes as data. The census reports all eight bytes as zero in all 129,382 chunks. Their stored value has no verified application meaning.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`82,451` of `82,451` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x00 chunk header | 129,382 | 82,451 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `descriptorTag` | `char[4]` | +0x00 | constant | `"end" (NUL-padded)` |
| `typeAndLength` | `uint32_t` | +0x04 | constant | `128 (0x80)` |
| `linkSlotBytes` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `descriptorTag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunkHeader` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713); `0x10073840` (+0x4 at 0x1007388A, 0x100738A3, 0x100738A6, 0x100738D0 and 1 more) |
| `linkSlotBytes` | `ResourceChunkHeader` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF); `0x10073840` (+0x8 at 0x100738E4, 0x10073ABC, 0x10073AEE, 0x10073B1B) |

Readers decoded: `0x10071360`, `0x10071EF0`, `0x100730C0`, `0x10073520`, `0x10073840`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

A Resource DAT is a chain of 16-byte-aligned records. For each record, read the little-endian 32-bit word at offset `+0x04`: the type is `word & 0x7F` and the record's total byte length is `((word >> 7) & 0x7FFFF) * 16`, including the 16-byte header. A type-`0x00` record is always 16 bytes long: the header is the whole record, its first four bytes are `end\0`, and its word is `0x00000080`. No decompression, decompression key or byte scrambling applies; the client copies the 16 bytes unchanged. For an inventory, walk to the end of the file. For the initial tree only, stop when its root closes.

This C++ program scans a Resource file, follows the length chain, and prints each type-`0x00` record found:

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
    std::ifstream in("ROM/0/3.DAT", std::ios::binary);
    if (!in) throw std::runtime_error("cannot open DAT file");
    std::vector<uint8_t> file((std::istreambuf_iterator<char>(in)), {});
    size_t offset = 0;
    while (offset < file.size()) {
        if (file.size() - offset < 16) throw std::runtime_error("short record header");
        const uint8_t* record = file.data() + offset;
        const uint32_t word = readU32LE(record + 4);
        const uint32_t type = word & 0x7Fu;
        const size_t bytes = size_t((word >> 7) & 0x7FFFFu) * 16u;
        if (bytes < 16 || bytes > file.size() - offset)
            throw std::runtime_error("invalid record length");
        if (type == 0) {
            const std::string tag(reinterpret_cast<const char*>(record), 4);
            std::cout << "end record at 0x" << std::hex << offset
                      << " tag=" << tag << " word=0x" << word << "\n";
        }
        offset += bytes;
    }
    if (offset != file.size()) throw std::runtime_error("record chain does not end at EOF");
}
```

For `ROM/0/3.DAT` the chain has a type-`0x01` record at offset `0x00` (length 32) and a type-`0x00` record at offset `0x20` (length 16), so the program prints one `end` record at `0x20` with word `0x80`.

## Readers

- `0x100730C0` opens a DAT file, reads its bytes, and invokes the resource tree builder on the record stream.
- `0x10073520` walks the record chain, creates each record's resource object through `0x10071360`, links it into the tree, and treats a type-`0x00` record as the end of the current group (stopping at depth zero).
- `0x10073840` is the stream processor's record-linking phase; it also creates records through `0x10071360` and closes the current group or ends the walk on a type-`0x00` record.
- `0x10071360` creates the resource object selected by the record's type bits; type `0x00` falls into the default `CMoResource` allocation and calls its descriptor loader.
- `0x10071EF0` copies `16 * ((word >> 7) & 0x7FFFF)` bytes of the record into the resource object at `+0x20`; for a type-`0x00` record it copies the 16-byte header.

<!-- xidats:generated:begin readers -->
- `0x100730C0`
- `0x10073520`
- `0x10073840`
- `0x10071360`
- `0x10071EF0`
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
