# `Chunk_49`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `2` files, ids `81..83` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 2 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

Type `0x49` chunks occur inside Resource DAT files. The resource loader `0x100730C0` obtains the bytes of a requested DAT, `0x10073520` walks the chunk chain, and `0x10071360` dispatches each chunk by its low-seven-bit type. Type `0x49` has no dedicated case in `0x10071360`; it takes the default branch, which allocates a base resource object, initializes it with `0x10071E70`, and calls `0x10071EF0` to copy the complete chunk unchanged into the object.

The catalogue lists 2 files containing this chunk type (ids 81 and 83); the catalogue marks neither as seen loaded, which does not show they are never loaded. The December boot initializer `0x10168890` queries type `0x49`, stores the result plus `0x30` at `0x10668C2C`, then transforms 1,024 records of 100 bytes at `0x10168964` through `0x10168981`. Only file 81 has that length. The shorter file 83 has a distinct spell table. Its use by this client remains unverified.

## Layout

| Setting | Value |
|---|---|
| **chunk-header-size** | `16` |
| **record-size** | `1` |

```cpp
struct Chunk49Header {
    uint8_t headerTag[4];
    uint32_t typeAndLength;
    uint8_t headerExtension[8];
};

struct Chunk49PayloadByte {
    uint8_t payloadByte;
};
```

The on-disk header is 16 bytes. `typeAndLength` is a little-endian word: `type = word & 0x7F`, and `chunkLength = ((word >> 7) & 0x7FFFF) * 16`. The length includes the header. The payload starts at offset `0x10` and occupies `chunkLength - 16` bytes. `Chunk49PayloadByte` describes those bytes one at a time for the census; no listed reader treats them as logical records.

## Fields

### headerTag

Four bytes at chunk offset `0x00`. The census found the single value `6D67635F` (ASCII `mgc_`) in both chunks. The type dispatch does not inspect these bytes; `0x10071EF0` copies them as part of the complete chunk, so no listed reader reads them as an interpreted field. Their meaning is unverified.

### typeAndLength

Little-endian 32-bit word at chunk offset `0x04`. `0x10071360` uses its low seven bits (`73`, or `0x49`) to select the resource branch; `0x10073520` uses bits `7..25` to advance to the next chunk; `0x10071EF0` uses those bits as the byte copy length. In both chunks the low seven bits are `0x49` and bits `26..31` are zero. The census found two values: `393417` (`0x600C9`, chunk length 49,168 bytes) for id 83 and `819401` (`0xC80C9`, chunk length 102,416 bytes) for id 81.

### headerExtension

Eight bytes at chunk offset `0x08`. All eight extension bytes are zero in both chunks. `0x10071EF0` copies them as part of the complete chunk; no listed reader reads them as header fields. The `+8` reads of `0x10073520` at `0x1007374C`, `0x1007377C` and `0x100737AF` are on in-memory linked resource nodes, not the on-disk header. Their meaning is unverified.

### payloadByte

One byte at a time from chunk offset `0x10` through `chunkLength - 1`. `0x10071EF0` copies these bytes with the full chunk; no listed reader reads individual payload bytes as structured fields. The census unit is a byte, not a client record: it covered 151,552 bytes from both chunks, found all 256 byte values (`0..255`), and most often found `255` (61,320 bytes), `0` (48,291), `64` (4,415), `4` (2,812) and `8` (1,649). The generated census covers encoded bytes. The following record views describe decoded data.

### Decoded spell records

Use little-endian words. In file 81, the word at +0 equals the row index in every row, from 0 through 1,023. Words at +2, +4, +6 and +8 range from 0 to 8, 0 to 15, 1 to 157 and 0 to 44 respectively. The word at +10 is the MP cost (0–666). Byte +12 is the casting-time value (0–80). Byte +13 ranges from 0 to 240. The 24 job-level words at +14 through +61 include 20,299 values of `0xFFFF`. The word at +62 ranges from 0 to 973. The two icon words at +64 and +66 range from 0 to 64 and 16 to 65,535. Byte +99 is always `0xFF`.

The casting-time read is at `0x1022CB13`. The availability check `0x1022E640` addresses the level array at `0x1022E72E` and reads MP cost at `0x1022E778`. It also inspects fields at +68 and +92. The complete interpretation of the remaining bytes is unverified.

In file 83 the first word equals the row index from 0 through 767. The 24 bytes starting at +14 include 17,876 instances of `0xFF`. At +41 each row has a NUL-terminated printable ASCII name within 22 bytes. Rows 1–3 read `Cure`, `Cure II` and `Cure III`. Byte +63 is always `0xFF`. The same rotation rule gives these results using the shorter stride.

```python
def spell_rows(payload):
    stride = {102400: 100, 49152: 64}[len(payload)]
    for pos in range(0, len(payload), stride):
        row = bytearray(payload[pos:pos + stride])
        score = row[2].bit_count() - row[11].bit_count() + row[12].bit_count()
        shift = (1, 7, 2, 6, 3)[abs(score) % 5]
        for i, value in enumerate(row):
            if i not in (2, 11, 12):
                row[i] = ((value << shift) | (value >> (8 - shift))) & 255
        yield row
```

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2` of `2` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk49Header` | once per type-0x49 chunk header | 2 | 2 |
| `Chunk49PayloadByte` | repeated after the 0-byte payload prefix (as many as fit) | 151,552 | 2 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `headerTag` | `uint8_t[4]` | +0x00 | constant | `6D67635F` |
| `typeAndLength` | `uint32_t` | +0x04 | small set (2 values) | `393417 (0x600C9)` ×1, `819401 (0xC80C9)` ×1; bits set: 0, 3, 6, 7, 15, 17, 18, 19 (always set: 0, 3, 6, 7, 18) |
| `headerExtension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `payloadByte` | `uint8_t` | +0x00 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `255 (0xFF)` ×61,320, `0` ×48,291, `64 (0x40)` ×4,415, `4` ×2,812, `8` ×1,649 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `headerTag` | `Chunk49Header` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `Chunk49Header` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713) |
| `headerExtension` | `Chunk49Header` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF) |
| `payloadByte` | `Chunk49PayloadByte` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x10071360`, `0x10071E70`, `0x10071EA0`, `0x10071EF0`, `0x100730C0`, `0x10073520`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 81 | `mgc_` | 165,728 | 102,400 | 1,024 rows of 100 bytes |
| 83 | `mgc_` | 32 | 49,152 | 768 rows of 64 bytes |

All integer fields are little-endian. Starting at file offset zero, read the word at chunk offset `+4`; take `word & 0x7F` as the type and decode the complete chunk length as `((word >> 7) & 0x7FFFF) * 16`. Advance by that length. For type `0x49`, the default branch copies the entire chunk, including its 16-byte header, into the resource object without changing it. This path applies no type-specific decompression or decryption. After copying, the boot initializer calls `0x1021FF80` once per file 81 record. The example below extracts the raw payload. Use the decoder above on that payload.

This C# example walks `ROM/118/114.DAT` under the install root and reads its type-`0x49` chunk:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static class Chunk49Reader
{
    public static void ReadFirst(string installRoot)
    {
        byte[] file = File.ReadAllBytes(Path.Combine(installRoot, "ROM", "118", "114.DAT"));
        for (int offset = 0; offset < file.Length;)
        {
            if (file.Length - offset < 16)
                throw new InvalidDataException("short chunk header");

            uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(offset + 4, 4));
            int length = (int)(((word >> 7) & 0x7FFFF) * 16);
            if (length < 16 || length > file.Length - offset)
                throw new InvalidDataException("invalid chunk length");

            if ((word & 0x7F) == 0x49)
            {
                string tag = System.Text.Encoding.ASCII.GetString(file, offset, 4);
                byte[] payload = file.AsSpan(offset + 16, length - 16).ToArray();
                Console.WriteLine($"0x49 chunk: tag={tag}, length={length}, payload={payload.Length} bytes");
                return;
            }
            offset += length;
        }
        throw new InvalidDataException("no type-0x49 chunk");
    }
}
```

## Readers

The verified resource path is:

- `0x100730C0` obtains the bytes of a requested DAT (or reuses a cached resource) and passes them to the resource parser.
- `0x10073520` walks the chunk chain and calls `0x10071360` for each chunk descriptor.
- `0x10071360` switches on the low seven bits of `typeAndLength`; type `0x49` takes its default branch, which allocates the resource object, calls `0x10071E70`, and invokes the object's vtable entry at offset `+0x1C`.
- `0x10071E70` installs the base resource vtable and initializes the resource prefix.
- `0x10071EF0` is the vtable entry at offset `+0x1C`. It copies the complete chunk (`chunkLength` bytes, including the 16-byte header) to the resource object at offset `+0x20` without interpreting the bytes.
- `0x10071EA0` is slot 8 of the base vtable; its body is a single return, so it reads no payload fields.

<!-- xidats:generated:begin readers -->
- `0x100730C0`
- `0x10073520`
- `0x10071360`
- `0x10071E70`
- `0x10071EF0`
- `0x10071EA0`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 81 | `ROM/118/114.DAT` | 403344 | unknown |
| 83 | `ROM/118/116.DAT` | 98384 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
