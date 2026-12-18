# `Chunk_05`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `12032` files, ids `0..109441` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 12032 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10047C30` |
<!-- xidats:generated:end info -->

## Description

Type `0x05` chunks are embedded in resource-container DAT files; they are not standalone files. A resource request reaches `0x100731B0`, which reads the DAT file and passes the chunk chain to `0x10073430`; that walker calls `0x10071270` for every chunk. The low seven bits of the length word at chunk offset `+0x04` route the chunk. For type `0x05`, `0x10071270` constructs a type-specific object, and that object's load slot `0x10047C30` fills it from the chunk: it copies four words of the 16-byte header, four words of the 80-byte payload prefix, three later words, and the variable tail as unchanged bytes.

The gameplay meaning of the copied words and tail is unverified, and so is the specific event that requests the 12,032 catalogued files.

## Layout

All integers are little endian. Structures are packed without implicit alignment. The enclosing chunk header and the type-`0x05` payload prefix are separate structures: offsets in `ResourceChunkHeader` are relative to the chunk start, and offsets in `Chunk05PayloadPrefix` are relative to the payload, 16 bytes after the chunk header.

| Layout parameter | Bytes / field |
|---|---:|
| **chunk-header-size** | `16` |
| **header-size** | `80` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    char chunkName[4];              // +0x00
    uint32_t encodedLengthAndType;  // +0x04
    uint32_t copiedHeaderWord08;    // +0x08
    uint32_t copiedHeaderWord0C;    // +0x0C
};
struct Chunk05PayloadPrefix {
    uint32_t copiedWord10;          // +0x00 (chunk +0x10)
    uint32_t copiedWord14;          // +0x04 (chunk +0x14)
    uint32_t copiedWord18;          // +0x08 (chunk +0x18)
    uint32_t copiedWord1C;          // +0x0C (chunk +0x1C)
    uint32_t copiedWord20;          // +0x10 (chunk +0x20)
    uint32_t copiedWord24;          // +0x14 (chunk +0x24)
    uint32_t unreadWord28;          // +0x18 (chunk +0x28)
    uint32_t copiedWord2C;          // +0x1C (chunk +0x2C)
    uint32_t unreadWords30To5F[12]; // +0x20 (chunk +0x30)
};
#pragma pack(pop)
```

The fixed payload prefix is 80 bytes (chunk offset `0x10` through `0x5F`). The variable tail begins at chunk offset `0x60` and continues to the end of the chunk.

## Fields

Counts, ranges and most-common values below are from the generated census: it read every one of the 12,032 catalogue files, covering 215,043 type-`0x05` chunks. Values are raw little-endian 32-bit words unless stated otherwise. Each use is taken from the September instructions of the readers listed on this page.

### chunkName

Four bytes at chunk offset `+0x00`, part of the enclosing header. `0x10047C30` copies them unchanged to the in-memory object at `+0x20`. The census counts 14,610 distinct tags, with byte values from `0` to `126` (`0x7E`); the most common are `g000` (1,702 chunks), `g001` (1,698) and `gp00` (1,686). The chain walker `0x10073430` reads the copy at `+0x20` only for chunks whose type is `0x1B` or `0x20`, so for a type-`0x05` resource no listed reader reads it again and its gameplay meaning is unverified.

### encodedLengthAndType

Little-endian 32-bit word at chunk offset `+0x04`. Bits `0..6` are the chunk type, and every one of the 215,043 type-`0x05` chunks has `0x05` in them (the census reports bits `0` and `2` always set). Bits `7..25` hold the chunk length in 16-byte units, including the 16-byte header, so the byte length is `((word >> 7) & 0x7FFFF) * 16`. `0x10071270` and `0x10073430` read exactly those fields to route and walk the chain, and `0x10047C30` copies the complete word to the in-memory object at `+0x24`. The census reports 87 distinct raw values from `0x00000785` to `0xF0000A85`; the census also finds bits `7..12` variable, bits `13..27` never set, and bits `28..31` set in some chunks, and the meaning of that last group is unverified.

### copiedHeaderWord08

32-bit word at chunk offset `+0x08`, part of the enclosing header. `0x10047C30` copies it unchanged to the in-memory object at `+0x28`, but `0x10071270` overwrites that word with a caller link when it receives one, so the copied value does not survive into the object. The census classifies it `always zero`: it is `0` in every record.

### copiedHeaderWord0C

32-bit word at chunk offset `+0x0C`, part of the enclosing header. `0x10047C30` copies it unchanged to the in-memory object at `+0x2C`; no listed reader reads the copy again. The census classifies it `always zero`: it is `0` in every record.

### copiedWord10

32-bit word at payload offset `+0x00` (chunk offset `+0x10`). `0x10047C30` copies it unchanged to the in-memory object at `+0x34`, and no listed reader applies a scale or interpretation. The census reports 1,930 distinct raw values with minimum `0` and maximum `0x0881CD52`; the most common are `0x04400151` (24,988 chunks), `0x0000C402` (14,982), `0x04400001` (13,087), `0` (11,152) and `1` (10,187).

### copiedWord14

32-bit word at payload offset `+0x04` (chunk offset `+0x14`). `0x10047C30` copies it unchanged to the in-memory object at `+0x38`; no listed reader reads the copy again. The census classifies it `always zero`: it is `0` in every record.

### copiedWord18

32-bit word at payload offset `+0x08` (chunk offset `+0x18`). `0x10047C30` copies it unchanged to the in-memory object at `+0x3C`; no listed reader reads the copy again. The census classifies it `always zero`: it is `0` in every record.

### copiedWord1C

32-bit word at payload offset `+0x0C` (chunk offset `+0x1C`). `0x10047C30` copies it unchanged to the in-memory object at `+0x40`; no listed reader reads the copy again. The census classifies it `always zero`: it is `0` in every record.

### copiedWord20

32-bit word at payload offset `+0x10` (chunk offset `+0x20`). `0x10047C30` copies it unchanged to the in-memory object at `+0x70`; no listed reader applies a unit or numeric conversion. The census reports 264 distinct raw values with minimum `0` and maximum `0x41200000`; the most common are `0` (104,279 chunks), `0x3ECCCCCC` (44,149), `0x3F800000` (23,708), `0x3EFFFFFF` (11,021) and `0x3F199999` (5,732). Several frequent values are the binary32 encodings of common fractions (`0x3ECCCCCC` is 0.4 and `0x3F800000` is 1.0), but this reader copies the raw word.

### copiedWord24

32-bit word at payload offset `+0x14` (chunk offset `+0x24`). `0x10047C30` copies it unchanged to the in-memory object at `+0x74`; no listed reader applies a unit or numeric conversion. The census reports 297 distinct raw values with minimum `0` and maximum `0x40A00000`; the most common are `0` (98,907 chunks), `0x3ECCCCCC` (49,385), `0x3F800000` (21,713), `0x3EFFFFFF` (12,397) and `0x3E999999` (6,192).

### unreadWord28

32-bit word at payload offset `+0x18` (chunk offset `+0x28`). No listed reader reads it: `0x10047C30` copies the words before and after it but not this one. Its meaning is unverified. The census reports 306 distinct raw values from `0` to `0x4265B2E1`, with `0` in 214,569 chunks.

### copiedWord2C

32-bit word at payload offset `+0x1C` (chunk offset `+0x2C`). `0x10047C30` copies it unchanged to the in-memory object at `+0x98`; no listed reader reads the copy again. The census classifies it `small set (2 values)`: `0` in 214,874 chunks and `1` in 169.

### unreadWords30To5F

Twelve 32-bit words at payload offsets `+0x20` through `+0x4F` (chunk offsets `+0x30` through `+0x5F`). No listed reader reads them: `0x10047C30` takes the words through chunk `+0x1F` and the selected words at `+0x20`, `+0x24` and `+0x2C`, then copies the tail from chunk `+0x60`, so these 48 bytes are skipped. Their meaning is unverified. The census counts 2,583 distinct complete 48-byte arrays with element values from `0` to `0x421A6F42`; the most common array is the twelve words `0`, `0`, `0`, `0`, `1.0`, `1.0`, `1.0`, `0`, `1.0`, `1.0`, `1.0`, `0` (160,749 chunks).

### variableTail

Bytes from chunk offset `+0x60` through the end of the chunk. `0x10047C30` copies `(units - 6) * 16` bytes from chunk `+0x60` to the in-memory object at `+0xC0`, where `units` is the length in 16-byte units taken from `encodedLengthAndType`; the copy is a raw block copy with no decompression or other transformation. The census records 215,043 payload prefixes, so there are 215,043 tails in the catalogue files, each equal to the chunk length minus the 96 bytes of header and prefix.

*Unverified:* this object is probably ffximain's effect generator (retail class `CMoGeneratorClone`, `0xFC` bytes), and the tail probably supplies its members from `+0xC0` onward. ffximain's effect notes do not name the chunk type, so this mapping rests only on the tail landing at the same object offset. Read that way, tail offset `t` is generator offset `+0xC0 + t`, and the notes describe these generator members:

| Object offset | Tail offset | Meaning in ffximain |
|---|---|---|
| `+0xC8`, `+0xCC`, `+0xD0` | `+0x08`, `+0x0C`, `+0x10` | elapsed frames, emission countdown, duration in frames (0 means no limit) |
| `+0xD4`, `+0xD6` | `+0x14`, `+0x16` | 16-bit emission-interval jitter range and interval |
| `+0xD8` | `+0x18` | count and flags: bits 0–8 are the number of elements per emission, `0x400` forces the emitter to count as static, `0x20000000` spawns only one element per emission |
| `+0xDE` | `+0x1E` | option bits: bit 0 scales the per-emission count by the client's density setting × 0.3, bit 1 uses the unclamped frame step |
| `+0xE0` | `+0x20` | step script, run every frame |
| `+0xE4` | `+0x24` | creation script, run once for each new element |
| `+0xE8` | `+0x28` | per-element script, run every frame for each live element |
| `+0xEC` | `+0x2C` | end-hook list, run when an element expires |

The notes give the four script fields as pointers in memory; how they are stored in the file is not established. All four lists share one record format: a run of 32-bit words in which the first word's byte 0 is the record type (0 ends the list), bits 8–12 are the record length in words and bits 13–18 select a work slot.

- **Step script.** Record types run from 4 to `0x17`. Some turn a rate curve into an emission interval and count, others write curve values into the creation records (so later spawns change) or stop spawning when the generator is beyond a camera distance or its projected bounds are not visible.
- **Creation script.** Record types run from 1 to 158. A type-1 record creates the element: its byte `+0x21` is the element kind, which the client maps through two byte tables (the second covers kinds 1 to 92) to one of 22 element classes. If the signed 16-bit value at `+0x22` of the first creation record is 0, the generator is a static emitter, which spawns once and skips the emission timer.
- **Per-element script.** Records here are tagged 1 to 110 (the client's table has 110 entries; tags above that do nothing), and the work-slot bits select an operand slot of the element.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`12,032` of `12,032` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x05 chunk header | 215,043 | 12,032 |
| `Chunk05PayloadPrefix` | once per type-0x05 chunk payload | 215,043 | 12,032 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `chunkName` | `char[4]` | +0x00 | widely variable | 14,610 distinct; element values 0 .. 126 (0x7E); most common `"g000"` ×1,702, `"g001"` ×1,698, `"gp00"` ×1,686 |
| `encodedLengthAndType` | `uint32_t` | +0x04 | bounded range | 1925 (0x785) .. 4026534533 (0xF0000A85), 87 distinct; bits set: 0, 2, 7, 8, 9, 10, 11, 12, 28, 29, 30, 31 (always set: 0, 2); most common `3077 (0xC05)` ×28,789, `2693 (0xA85)` ×17,332, `2949 (0xB85)` ×17,272, `3333 (0xD05)` ×16,483, `3717 (0xE85)` ×14,465 |
| `copiedHeaderWord08` | `uint32_t` | +0x08 | always zero | `0` |
| `copiedHeaderWord0C` | `uint32_t` | +0x0C | always zero | `0` |
| `copiedWord10` | `uint32_t` | +0x00 | widely variable | 0 .. 142724434 (0x881CD52), 1,930 distinct; most common `71303505 (0x4400151)` ×24,988, `50178 (0xC402)` ×14,982, `71303169 (0x4400001)` ×13,087, `0` ×11,152, `1` ×10,187 |
| `copiedWord14` | `uint32_t` | +0x04 | always zero | `0` |
| `copiedWord18` | `uint32_t` | +0x08 | always zero | `0` |
| `copiedWord1C` | `uint32_t` | +0x0C | always zero | `0` |
| `copiedWord20` | `uint32_t` | +0x10 | widely variable | 0 .. 1092616192 (0x41200000), 264 distinct; most common `0` ×104,279, `1053609164 (0x3ECCCCCC)` ×44,149, `1065353216 (0x3F800000)` ×23,708, `1056964607 (0x3EFFFFFF)` ×11,021, `1058642329 (0x3F199999)` ×5,732 |
| `copiedWord24` | `uint32_t` | +0x14 | widely variable | 0 .. 1084227584 (0x40A00000), 297 distinct; most common `0` ×98,907, `1053609164 (0x3ECCCCCC)` ×49,385, `1065353216 (0x3F800000)` ×21,713, `1056964607 (0x3EFFFFFF)` ×12,397, `1050253721 (0x3E999999)` ×6,192 |
| `unreadWord28` | `uint32_t` | +0x18 | widely variable | 0 .. 1113961185 (0x4265B2E1), 306 distinct; most common `0` ×214,569, `1066364211 (0x3F8F6D33)` ×24, `1087509831 (0x40D21547)` ×23, `1085728572 (0x40B6E73C)` ×12, `1079017074 (0x40507E72)` ×7 |
| `copiedWord2C` | `uint32_t` | +0x1C | small set (2 values) | `0` ×214,874, `1` ×169 |
| `unreadWords30To5F` | `uint32_t[12]` | +0x20 | widely variable | 2,583 distinct; element values 0 .. 1109028674 (0x421A6F42); most common `000000000000000000000000000000000000803F0000803F0000803F000000000000803F0000803F0000803F00000000` ×160,749, `000000000000000000000000000000000000803F0000803F0000803F000000000000803F0000803F0000803F0000803F` ×29,877, `0000000000000000000000000000000048E17A3F48E17A3F48E17A3F0000000048E17A3F48E17A3F48E17A3F00000000` ×5,563 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `chunkName` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `encodedLengthAndType` | `ResourceChunkHeader` | `0x10047C30` (+0x4 at 0x10047C51, 0x10047C6D, 0x10047C85); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `copiedHeaderWord08` | `ResourceChunkHeader` | `0x10047C30` (+0x8 at 0x10047C57, 0x10047C73); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `copiedHeaderWord0C` | `ResourceChunkHeader` | `0x10047C30` (+0xC at 0x10047C5D, 0x10047C7F) |
| `copiedWord10` | `Chunk05PayloadPrefix` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE) |
| `copiedWord14` | `Chunk05PayloadPrefix` | `0x10047C30` (+0x4 at 0x10047C51, 0x10047C6D, 0x10047C85); `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x100731B0` (+0x14 from the chunk start at 0x100731D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10073430` (+0x14 from the chunk start at 0x10073508, 0x10073606) |
| `copiedWord18` | `Chunk05PayloadPrefix` | `0x10047C30` (+0x8 at 0x10047C57, 0x10047C73); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `copiedWord1C` | `Chunk05PayloadPrefix` | `0x10047C30` (+0xC at 0x10047C5D, 0x10047C7F); `0x10071270` (+0x1C from the chunk start at 0x1007186F) |
| `copiedWord20` | `Chunk05PayloadPrefix` | `0x10047C30` (+0x20 from the chunk start at 0x10047CB2); `0x100731B0` (+0x10 at 0x100731EE); `0x10073430` (+0x20 from the chunk start at 0x1007358E) |
| `copiedWord24` | `Chunk05PayloadPrefix` | `0x10047C30` (+0x24 from the chunk start at 0x10047CB7); `0x10071270` (+0x14 at 0x1007187A); `0x10071270` (+0x24 from the chunk start at 0x10071319, 0x1007132B, 0x10071361, 0x10071374); `0x100731B0` (+0x14 at 0x100731D1); `0x10073430` (+0x14 at 0x10073508, 0x10073606); `0x10073430` (+0x24 from the chunk start at 0x100734F9, 0x10073573, 0x100735E9) |
| `unreadWord28` | `Chunk05PayloadPrefix` | none |
| `copiedWord2C` | `Chunk05PayloadPrefix` | `0x10047C30` (+0x2C from the chunk start at 0x10047CBD); `0x10071270` (+0x1C at 0x1007186F) |
| `unreadWords30To5F` | `Chunk05PayloadPrefix` | `0x10047C30` (+0x20 at 0x10047CB2); `0x10073430` (+0x20 at 0x1007358E) |

Readers decoded: `0x10047C30`, `0x10071270`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10047C30` at 0x10047C9F, 0x10047CA6.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The file is a chain of chunks. Each chunk starts with a 16-byte header; read the little-endian word at chunk offset `+0x04`, take bits `0..6` as the type and bits `7..25` as the chunk length in 16-byte units (including the 16-byte header), and advance by `((word >> 7) & 0x7FFFF) * 16`. Reject a zero length or a chunk that runs past EOF. A type-`0x05` chunk has an 80-byte payload prefix at chunk offsets `+0x10` through `+0x5F` and a variable tail from chunk offset `+0x60` to the chunk end.

No decompression, descrambling, encryption or other transformation applies to type-`0x05` content: the reader copies the selected words and the tail unchanged. The tail length is `(units - 6) * 16` bytes, that is, the chunk length minus the 96 bytes of header and prefix. Across the catalogue files the length field gives 15..44 units (`240..704` bytes per chunk), so the tails are `144..608` bytes.

The program below scans `ROM/0/0.DAT`, validates each chunk boundary, and keeps the type-`0x05` tail as raw bytes:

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
        if (file.size() - offset < 16) throw std::runtime_error("short chunk header");
        const uint8_t* chunk = file.data() + offset;
        const uint32_t word = readU32LE(chunk + 4);
        const size_t units = size_t((word >> 7) & 0x7FFFFu);
        const size_t chunkBytes = units * 16u;
        if (chunkBytes < 16 || chunkBytes > file.size() - offset)
            throw std::runtime_error("invalid chunk length");
        const uint32_t type = word & 0x7Fu;
        if (first && type != 1) throw std::runtime_error("missing type-0x01 root");
        first = false;
        if (type == 5) {
            if (chunkBytes < 0x60) throw std::runtime_error("short type-0x05 prefix");
            const std::string name(reinterpret_cast<const char*>(chunk), 4);
            const uint32_t copiedWord10 = readU32LE(chunk + 0x10);
            const std::vector<uint8_t> tail(chunk + 0x60, chunk + chunkBytes);
            std::cout << name << " units=" << units
                      << " word10=" << copiedWord10
                      << " tail-bytes=" << tail.size() << '\n';
        }
        offset += chunkBytes;
    }
    if (offset != file.size()) throw std::runtime_error("chunk chain does not end at EOF");
}
```

## Readers

- `0x100731B0` resolves a requested DAT file and starts building its resource record tree.
- `0x10073430` walks the chunk chain, constructs each chunk's resource object through `0x10071270`, and routes it by the object's type word.
- `0x10071270` constructs the type-specific resource object for a chunk; type `0x05` uses the object whose load slot is `0x10047C30`.
- `0x10047C30` fills the type-`0x05` object, copying the header words, the selected payload words and the variable tail.

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10047C30`
<!-- xidats:generated:end readers -->

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/effects.md` (generator members and script record formats, mapped to this tail by inference).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 27 | `ROM/0/27.DAT` | 4960 | unknown |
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
| 381 | `ROM/1/68.DAT` | 1450608 | unknown |
| 382 | `ROM/1/69.DAT` | 1451728 | unknown |
| 383 | `ROM/1/70.DAT` | 1506016 | unknown |
| 384 | `ROM/1/71.DAT` | 1386160 | unknown |
| 385 | `ROM/1/72.DAT` | 1239360 | unknown |
| 386 | `ROM/1/73.DAT` | 1290592 | unknown |
| 387 | `ROM/1/74.DAT` | 1256944 | unknown |
| 388 | `ROM/1/23.DAT` | 1002272 | unknown |
| 389 | `ROM/1/45.DAT` | 696896 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 392 | `ROM9/0/2.DAT` | 2091648 | unknown |
| 393 | `ROM/1/75.DAT` | 1073024 | unknown |
| 394 | `ROM/1/76.DAT` | 1400928 | unknown |
| 395 | `ROM/1/77.DAT` | 1242144 | unknown |
| 396 | `ROM/1/78.DAT` | 796880 | unknown |
| 397 | `ROM/1/79.DAT` | 803696 | unknown |
| 398 | `ROM/1/80.DAT` | 796608 | unknown |
| 399 | `ROM/1/81.DAT` | 1142944 | unknown |
| 400 | `ROM/1/82.DAT` | 1263024 | unknown |
| 401 | `ROM/1/83.DAT` | 1395712 | unknown |
| 402 | `ROM/1/84.DAT` | 1133792 | unknown |
| 403 | `ROM/1/85.DAT` | 649328 | unknown |

11982 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
