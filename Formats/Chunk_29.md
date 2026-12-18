# `Chunk_29`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `3139` files, ids `1300..102768` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 3139 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x10071E00`<br>`0x10034140` |
<!-- xidats:generated:end info -->

## Description

On a resource cache miss, `0x100731B0` reads the DAT file and passes its bytes to `0x10073430`, which walks the chunk chain. For type `0x29`, `0x10071270` selects the resource type and `0x10071E00` copies the complete chunk into the resource object. The type-specific routine at `0x10034140` reads the first payload byte as a version value; a nonzero value takes the diagnostic path whose message is `Sk2 Version Error(%d)\n`. Which game feature requests the files containing this type remains unverified.

## Layout

```cpp
struct ResourceChunk29Header {
    uint8_t copiedHeaderBytes0To3[4];
    uint32_t packedTypeAndLength;
    uint8_t copiedHeaderBytes8To15[8];
};

struct Chunk29PayloadPrefix {
    uint8_t version;
};
```

| Setting | Value |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `1` |

Each type-`0x29` chunk starts with the 16-byte container header. The payload begins with one version byte; any bytes after that prefix are copied with the chunk but have no verified field layout here. `packedTypeAndLength` is little-endian: the low seven bits select the chunk type, and bits 7–25 give the total chunk length in 16-byte units, including the 16-byte header.

ffximain's model notes describe more of this payload as a skeleton. Because the client copies the chunk to resource offset `+0x20`, payload offset `p` sits at resource offset `+0x30 + p`, and ffximain gives these resource offsets:

- payload `+0x02` (resource `+0x32`): the bone count. `CYySkl::Init` (`0x100342A0`) reads it when it sets up the skeleton's matrix palette and per-bone storage. The doc does not give the field's width.
- payload `+0x04` (resource `+0x34`): the first of the bone records, 30 bytes each, one per bone. The bone-matrix update (`0x10034B80`) steps through them 30 bytes at a time. Each record holds the index of the bone's parent; the update builds each bone's matrix and then multiplies by its parent's matrix. The other bytes of a record and the position of the parent index within it are not given in the doc.

These offsets have not been checked against the census yet, so the struct above still declares only the version byte.

## Fields

### copiedHeaderBytes0To3

Four bytes at the start of the chunk header. `0x10071E00` copies them with the complete chunk into the resource object; the listed readers assign them no separate meaning. Their on-disk role is unverified. Across all 3,162 headers, they have 405 distinct sequences; element values range from 32 (0x20) to 122 (0x7A). The most common sequences are `636C6561` (275), `73616F20` (218), and `746F756D` (211).

### packedTypeAndLength

One little-endian 32-bit word. `0x10073430` uses the low seven bits to dispatch chunks and the encoded length to advance through the chain; `0x10071270` uses the type to select the resource path and the decoded length when allocating it; `0x10071E00` uses the length to copy the complete chunk. For this page, the low seven bits are `0x29`; bits 7–25 encode the total chunk length in 16-byte units. Across all 3,162 headers, the encoded word ranges from 27,817 (0x6CA9) to 65,833 (0x10129), with 118 distinct values; decoded chunk lengths range from 3,472 to 8,224 bytes.

### copiedHeaderBytes8To15

Eight bytes at offsets 8–15 of the chunk header. `0x10071E00` copies them with the complete chunk into the resource object; the listed readers assign them no separate meaning. Their on-disk role is unverified. All eight bytes are zero in all 3,162 headers.

### version

One byte at payload offset 0. `0x10071E00` copies the chunk from its start to resource-object offset `+0x20`, placing this byte at object offset `+0x30`; `0x10034140` reads it there. Zero skips its diagnostic path, while a nonzero value is passed with the `Sk2 Version Error(%d)\n` message and the byte is returned. Every one of the 3,162 version bytes is zero.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`3,139` of `3,139` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunk29Header` | once per type-0x29 chunk header | 3,162 | 3,139 |
| `Chunk29PayloadPrefix` | once per type-0x29 chunk payload | 3,162 | 3,139 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `copiedHeaderBytes0To3` | `uint8_t[4]` | +0x00 | widely variable | 405 distinct; element values 32 (0x20) .. 122 (0x7A); most common `636C6561` ×275, `73616F20` ×218, `746F756D` ×211 |
| `packedTypeAndLength` | `uint32_t` | +0x04 | widely variable | 27817 (0x6CA9) .. 65833 (0x10129), 118 distinct; most common `37417 (0x9229)` ×485, `39209 (0x9929)` ×229, `50473 (0xC529)` ×113, `59817 (0xE9A9)` ×103, `60713 (0xED29)` ×100 |
| `copiedHeaderBytes8To15` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `version` | `uint8_t` | +0x00 | always zero | `0` |

Relations found in every record:

- `packedTypeAndLength` = 8 × the chunk length in bytes (header included) + 41 in every record.
- `packedTypeAndLength` = 8 × the chunk payload length in bytes + 169 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `copiedHeaderBytes0To3` | `ResourceChunk29Header` | offset 0: not matched (every plain register read would match) |
| `packedTypeAndLength` | `ResourceChunk29Header` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623) |
| `copiedHeaderBytes8To15` | `ResourceChunk29Header` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF) |
| `version` | `Chunk29PayloadPrefix` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE) |

Readers decoded: `0x10034140`, `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

The use table matches memory displacements and does not track the pointer's origin. Its `+0x8` reads in `0x10073430` follow in-memory resource-list links, and its `+0x10` match in `0x100731B0` checks an existing cache node. The file's payload version byte is read by `0x10034140` after `0x10071E00` copies the chunk into resource-owned storage.

## Reading / Unpacking

Walk the file as a sequence of 16-byte chunk headers. Decode the little-endian word at header offset 4; the chunk length is `((word >> 7) & 0x7FFFF) * 16`, including the header. When the low seven bits equal `0x29`, the first payload byte is the version value and the rest is variable data. The listed reader path copies the chunk as-is and applies no compression or encryption step. `0x10071E00` copies the chunk start to resource-object offset `+0x20`, so the payload version byte at chunk offset `+0x10` is the byte read at object offset `+0x30` by `0x10034140`. Preserve the remaining payload bytes because their layout is not established here.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

using var file = File.OpenRead("ROM/97/58.DAT");
var header = new byte[16];
while (file.Position < file.Length)
{
    long start = file.Position;
    if (file.Length - start < header.Length)
        throw new InvalidDataException("truncated chunk header");

    file.ReadExactly(header);
    uint value = BinaryPrimitives.ReadUInt32LittleEndian(header.AsSpan(4, 4));
    int type = (int)(value & 0x7F);
    int chunkLength = checked((int)(((value >> 7) & 0x7FFFF) * 16));
    if (chunkLength < 16 || chunkLength > file.Length - start)
        throw new InvalidDataException("invalid chunk length");

    if (type == 0x29)
    {
        int payloadLength = chunkLength - 16;
        if (payloadLength < 1)
            throw new InvalidDataException("type-0x29 payload has no version byte");
        file.Position = start + 16;
        int version = file.ReadByte();
        byte[] remainingPayload = new byte[payloadLength - 1];
        file.ReadExactly(remainingPayload);
        Console.WriteLine($"type 0x29 version {version}, preserved {remainingPayload.Length} payload bytes");
    }
    file.Position = start + chunkLength;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x10071E00`
- `0x10034140`
<!-- xidats:generated:end readers -->

- `0x100731B0` looks for an existing resource and, on a cache miss, reads its DAT file and calls `0x10073430`.
- `0x10073430` walks the chunk chain, dispatching each record through `0x10071270` and linking the resulting resources.
- `0x10071270` dispatches on the low seven type bits; type `0x29` selects this resource path.
- `0x10071E00` copies the byte range specified by the packed length, starting at the chunk header, into resource-owned storage.
- `0x10034140` reads the copied first payload byte, passes nonzero values with the version diagnostic message, and returns the byte.

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/models.md` (skeleton bone count and 30-byte bone records).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 1300 | `ROM/3/2.DAT` | 543424 | unknown |
| 1301 | `ROM/3/3.DAT` | 315888 | unknown |
| 1302 | `ROM/3/4.DAT` | 315888 | unknown |
| 1303 | `ROM/3/5.DAT` | 315888 | unknown |
| 1304 | `ROM/3/2.DAT` | 543424 | unknown |
| 1305 | `ROM/3/3.DAT` | 315888 | unknown |
| 1306 | `ROM/3/4.DAT` | 315888 | unknown |
| 1307 | `ROM/3/5.DAT` | 315888 | unknown |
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
| 1327 | `ROM/238/47.DAT` | 765088 | unknown |
| 1328 | `ROM/313/64.DAT` | 670272 | unknown |
| 1329 | `ROM/317/121.DAT` | 363632 | unknown |
| 1330 | `ROM/363/22.DAT` | 1059344 | unknown |
| 1331 | `ROM/4/127.DAT` | 245680 | unknown |
| 1332 | `ROM/3/6.DAT` | 234064 | unknown |
| 1337 | `ROM/3/11.DAT` | 251104 | unknown |
| 1342 | `ROM/3/16.DAT` | 254416 | unknown |
| 1347 | `ROM/3/21.DAT` | 276880 | unknown |
| 1350 | `ROM/3/24.DAT` | 5376 | unknown |
| 1351 | `ROM/3/25.DAT` | 77120 | unknown |
| 1352 | `ROM/3/26.DAT` | 5264 | unknown |
| 1353 | `ROM/3/27.DAT` | 94576 | unknown |
| 1354 | `ROM/3/28.DAT` | 34624 | unknown |
| 1355 | `ROM/3/29.DAT` | 95936 | unknown |
| 1356 | `ROM/3/30.DAT` | 12768 | unknown |
| 1357 | `ROM/142/100.DAT` | 134928 | unknown |
| 1360 | `ROM/3/34.DAT` | 241872 | unknown |
| 1361 | `ROM/3/35.DAT` | 277728 | unknown |
| 1362 | `ROM/3/36.DAT` | 256896 | unknown |
| 1363 | `ROM/3/37.DAT` | 265024 | unknown |
| 1364 | `ROM/3/38.DAT` | 325024 | unknown |
| 1365 | `ROM/3/39.DAT` | 231856 | unknown |

3089 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
