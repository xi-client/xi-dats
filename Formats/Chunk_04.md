# `Chunk_04`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `81..81` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

Type-`0x04` chunks are payload records inside Resource container DAT files. The resource walker at `0x10073520` steps through the record chain and creates each resource through `0x10071360`. That factory has no dedicated case for type `0x04`: it allocates a default base resource object followed by the payload and calls the resource's descriptor loader at `0x10071EF0`, which copies the whole record, header included, into the object. The payload after the 16-byte chunk header therefore starts at offset `+0x30` in the loaded resource.

The tag in the chunk header selects the payload format. Boot initialization at `0x10168890` queries type-`0x04` resources by tag through `0x10074400` and `0x10074470` for three tags present in this page's file: `mnc2` (augment menu data), `mon_` (monstrosity menu data) and `levc` (ability skill levels), and stores each payload pointer in a global for later readers. The catalogue contains one file with this chunk type, id `81` (`ROM/118/114.DAT`), and it holds three type-`0x04` chunks, one for each of those tags. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The meaning and handling of any other type-`0x04` tag not present here are unverified.

## Layout

Every type-`0x04` chunk begins with the 16-byte chunk header below. The packed word at `+0x04` gives the resource type in bits `0..6` and the total chunk length in 16-byte units in bits `7..25`; the length includes the header. The payload starts immediately after the header and has no single fixed schema across tags. The three tag-specific payload layouts verified in the December client are documented in [Reading / Unpacking](#reading--unpacking) and [Fields](#fields). Because the payload shape depends on the tag, the all-file census measures the payload as a byte stream.

| Layout parameter | Bytes / field |
|---|---|
| **chunk-header-size** | `16` |
| **record-size** | `1` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    char header_tag[4];          // +0x00, descriptor tag
    uint32_t type_and_length;    // +0x04
    uint8_t header_extension[8]; // +0x08
};

struct Chunk04PayloadByte {
    uint8_t payload_byte;        // repeated from payload +0x00 to its end
};
#pragma pack(pop)
```

## Fields

The census below measures the 16-byte header over every type-`0x04` chunk in the single catalogued file and measures every payload byte after the header as the byte stream `Chunk04PayloadByte`. Values for the tag-specific fields in the last part of this section were read directly from the three payloads of that file; the byte-stream census does not assign those changing layouts to separate fields.

### header_tag

Four bytes at chunk offset `0x00`, read as a 32-bit descriptor tag (little-endian). The query test at `0x10074470` compares this tag with the requested value after checking that `type_and_length & 0x7F` is the queried kind; `0x10074400` initializes that query. `0x10168890` queries type `4` for the exact tags `mon_` (`0x5F6E6F6D`), `mnc2` (`0x32636E6D`) and `levc` (`0x6376656C`) and keeps the payload pointer of a match. The walker `0x10073520` does not dispatch on the tag; it only copies and links the record. The census classifies the tag as a small set of three values: `"levc"`, `"mnc2"` and `"mon_"`, each occurring once.

### type_and_length

Little-endian word at chunk offset `0x04`. `0x10073520` and `0x10071360` take the type from bits `0..6` and calculate the full chunk length from bits `7..25` as `((word >> 7) & 0x7FFFF) * 16`; the length includes the 16-byte header. `0x10071360` switches on the type to choose a resource class; type `0x04` matches no dedicated case and takes the default resource allocation, whose descriptor loader `0x10071EF0` copies `16 * ((word >> 7) & 0x7FFFF)` bytes from the record start into the object. Bits `26..31` are not used by these operations. The census reports three distinct words, each once: `4228` (`0x1084`), `8324` (`0x2084`) and `1313028` (`0x140904`). Each word has the type bits set to `4`.

### header_extension

Eight bytes at chunk offset `0x08`. The descriptor loader `0x10071EF0` copies them as part of the 16-byte first descriptor unit into the loaded resource at offsets `+0x28` and `+0x2C`, which are runtime handle-link slots; the tree builder at `0x10073520` fills those slots with live handle links. The listed readers do not interpret the on-disk bytes as data. The census reports all eight bytes as zero in all three chunks.

### payload_byte

Each byte after the 16-byte chunk header, up to the chunk length from `type_and_length`. The client does not read this stream as unstructured bytes; it reads the payload through the typed view selected by `header_tag`: `0x101015A0` and `0x101016B0` for `mnc2`, `0x10143E30` for `mon_`, and `0x1022CFF0` for `levc`. The census measures 165,648 payload bytes in the single file: all 256 byte values occur, with `0` occurring 135,072 times, `10` 2,689 times, `1` 2,066 times, `2` 1,670 times and `5` 1,639 times. Those values are across all three payloads together, not a range for any one semantic field.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x04 chunk header | 3 | 1 |
| `Chunk04PayloadByte` | repeated after the 0-byte payload prefix (as many as fit) | 165,648 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `header_tag` | `char[4]` | +0x00 | small set (3 values) | `"levc"` ×1, `"mnc2"` ×1, `"mon_"` ×1 |
| `type_and_length` | `uint32_t` | +0x04 | small set (3 values) | `4228 (0x1084)` ×1, `8324 (0x2084)` ×1, `1313028 (0x140904)` ×1; every value a multiple of 4; bits set: 2, 7, 8, 11, 12, 13, 18, 20 (always set: 2) |
| `header_extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `payload_byte` | `uint8_t` | +0x00 | contiguous range | 0 .. 255 (0xFF), 256 distinct; most common `0` ×135,072, `10 (0xA)` ×2,689, `1` ×2,066, `2` ×1,670, `5` ×1,639 |

Relations found in every record:

- `type_and_length` = 8 × the chunk length in bytes (header included) + 4 in every record.
- `type_and_length` = 8 × the chunk payload length in bytes + 132 in every record.
- `type_and_length` = 8 × the record count + 132 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `header_tag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `type_and_length` | `ResourceChunkHeader` | `0x10071EF0` (+0x4 at 0x10071EF8); `0x10073520` (+0x4 at 0x10073539, 0x100735A0, 0x1007366F, 0x10073713); `0x101015A0` (+0x4 at 0x101015BA, 0x101015C6, 0x101015D5, 0x101015F1); `0x10143E30` (+0x4 at 0x10143EEE, 0x10143EFB, 0x10143F53, 0x10143F9B and 2 more) |
| `header_extension` | `ResourceChunkHeader` | `0x10073520` (+0x8 at 0x1007374C, 0x1007377C, 0x100737AF); `0x10074470` (+0x8 at 0x10074483, 0x100744A1); `0x100744C0` (+0x8 at 0x100744E3, 0x1007455E, 0x1007457D, 0x10074604 and 1 more); `0x101015A0` (+0x8 at 0x10101630, 0x10101644, 0x10101657); `0x101016B0` (+0x8 at 0x101016E5); `0x10143E30` (+0x8 at 0x10143E5A, 0x10143EFE) |
| `payload_byte` | `Chunk04PayloadByte` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x10071360`, `0x10071EF0`, `0x100730C0`, `0x10073520`, `0x10074400`, `0x10074470`, `0x100744C0`, `0x10101590`, `0x101015A0`, `0x101016B0`, `0x10101B90`, `0x10143E30`, `0x10168890`, `0x1022CFF0`. Block copies (a field may move without a displacement read): `0x10071EF0` at 0x10071F0F, 0x10071F16, `0x101016B0` at 0x10101B07.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### December 11 file offsets

Offsets start at the chunk tag. Add 16 to reach the payload. The last eight header bytes are zero throughout this table.

| DAT ID | Tag | File offset | Payload bytes | Contents |
|---:|---|---:|---:|---|
| 81 | `mnc2` | 32 | 164,112 | 1,996 definitions after 0x3080 bytes |
| 81 | `mon_` | 164,160 | 1,024 | 1,024 bytes |
| 81 | `levc` | 165,200 | 512 | 256 two-byte slots |

Read the little-endian word at chunk offset `4`: `type = word & 0x7F`, `length = ((word >> 7) & 0x7FFFF) * 16`. The chunk occupies `length` bytes starting at its header; the payload is the `length - 16` bytes after the header. The tag is the first four header bytes. For type `0x04` the client copies the whole record without changing its bytes; no type-specific decompression or decryption occurs in this path. Inside the payload, the client selects the view by tag.

### `mnc2` payload

The layout is 0x3080 bytes of fixed tables followed by zero or more 76-byte opcode definitions:

```c
#pragma pack(push, 1)
struct Mnc2DetailRecord {
    int16_t opcodeIndices[4];   // +0x00
    uint32_t detailFlags;       // +0x08
};

struct Mnc2OpcodeDefinition {
    uint8_t copiedPrefix[8];    // +0x00, copied without interpretation
    int16_t opcodeKind;         // +0x08
    uint16_t selectionMask;     // +0x0A
    int16_t rankValues[32];     // +0x0C
};

struct Mnc2MenuData {
    uint16_t rankAmounts[2][32];              // +0x0000
    struct Mnc2DetailRecord detailRecords[1024];     // +0x0080, each 12 bytes
    struct Mnc2OpcodeDefinition opcodeDefinitions[]; // +0x3080, each 76 bytes
};
#pragma pack(pop)
```

`0x10168890` stores the `mnc2` payload pointer; `0x10101590` returns it. `0x101015A0` indexes `rankAmounts` as `2 * (32 * pathIndex + amountIndex)` with a two-bit path index and a five-bit amount index, and reads the flags dword at `0x88 + 12 * detailIndex`. It reads the four signed `opcodeIndices` from `0x80 + 12 * detailIndex`; each nonzero index selects a 76-byte `opcodeDefinitions` entry at `0x3080 + 76 * index`, which it passes to `0x101016B0`. That function reads `opcodeKind`, `selectionMask` and `rankValues`; the first eight bytes of each definition are only carried along when a definition is passed recursively. Because the indices in the payload are signed, a negative value would read before its table in the client; this file's indices are non-negative.

In this file the `mnc2` payload is 164,112 bytes: the 0x3080-byte fixed part followed by 1,996 opcode definitions. The 64 `rankAmounts` halfwords range from 0 to 55,800 with 61 distinct values. Among the 4,096 detail `opcodeIndices`, zero occurs 2,624 times and the largest value is 924; `detailFlags` is 0 in 900 records and 1 in 124. The 1,996 `opcodeKind` values have 129 distinct entries, with zero occurring 1,072 times and 30, 2,052, 2,076, 2,050 and 19 among the other frequent kinds. `selectionMask` has 97 distinct values, zero 1,556 times and maximum 4,096. The 63,872 `rankValues` range from -25 to 500, with zero occurring 40,708 times. The eight-byte per-definition prefixes have 222 distinct values.

### `mon_` payload

The payload is 512 little-endian 16-bit species or variant identifiers at offsets `0x000..0x3FF`. `0x10168890` stores its pointer; `0x10143E30` scans each non-zero halfword, treats values below `0x100` as species IDs, and subtracts `0x100` from larger values to test the variant availability bit. The file's payload is exactly 1024 bytes. Its 512 halfwords have 161 distinct values from 0 through 511; zero occurs 352 times.

### `levc` payload

The payload is a sequence of little-endian 16-bit skill levels in tenths, with stride two, from offset `0` to the end. `0x10168890` stores its pointer; `0x1022CFF0` selects an element with a 16-bit index, divides the unsigned value by 10, and uses the quotient in its skill-ratio calculation. The file's payload is exactly 512 bytes, 256 entries spanning 0 through 14,550; all 256 values are distinct.

This C# example walks a resource file and decodes the three type-`0x04` payload views.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static class Chunk04Reader
{
    public static void ReadResource(byte[] file)
    {
        for (int offset = 0; offset < file.Length;)
        {
            if (file.Length - offset < 16)
                throw new InvalidDataException("short chunk header");

            uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(offset + 4, 4));
            int type = (int)(word & 0x7F);
            int length = (int)(((word >> 7) & 0x7FFFF) * 16);
            if (length < 16 || length > file.Length - offset)
                throw new InvalidDataException("invalid chunk length");

            if (type == 0x04)
            {
                string tag = System.Text.Encoding.ASCII.GetString(file, offset, 4);
                ReadOnlySpan<byte> payload = file.AsSpan(offset + 16, length - 16);
                switch (tag)
                {
                    case "mnc2": DecodeMnc2(payload); break;
                    case "mon_": DecodeMon(payload); break;
                    case "levc": DecodeLevc(payload); break;
                }
            }
            offset += length;
        }
    }

    static void DecodeMnc2(ReadOnlySpan<byte> p)
    {
        const int fixedSize = 0x3080;
        if (p.Length < fixedSize || (p.Length - fixedSize) % 76 != 0)
            throw new InvalidDataException("invalid mnc2 payload");
        int opcodeCount = (p.Length - fixedSize) / 76;
        for (int i = 0; i < 64; i++)
        {
            ushort rankAmount = BinaryPrimitives.ReadUInt16LittleEndian(p.Slice(i * 2, 2));
        }
        for (int r = 0; r < 1024; r++)
        {
            int record = 0x80 + r * 12;
            for (int slot = 0; slot < 4; slot++)
            {
                short opcodeIndex = BinaryPrimitives.ReadInt16LittleEndian(p.Slice(record + slot * 2, 2));
            }
            uint detailFlags = BinaryPrimitives.ReadUInt32LittleEndian(p.Slice(record + 8, 4));
        }
        for (int d = 0; d < opcodeCount; d++)
        {
            int definition = fixedSize + d * 76;
            short opcodeKind = BinaryPrimitives.ReadInt16LittleEndian(p.Slice(definition + 8, 2));
            ushort selectionMask = BinaryPrimitives.ReadUInt16LittleEndian(p.Slice(definition + 10, 2));
            for (int k = 0; k < 32; k++)
            {
                short rankValue = BinaryPrimitives.ReadInt16LittleEndian(p.Slice(definition + 12 + k * 2, 2));
            }
        }
    }

    static void DecodeMon(ReadOnlySpan<byte> p)
    {
        if (p.Length % 2 != 0)
            throw new InvalidDataException("invalid mon_ payload");
        for (int i = 0; i < p.Length / 2; i++)
        {
            ushort id = BinaryPrimitives.ReadUInt16LittleEndian(p.Slice(i * 2, 2));
        }
    }

    static void DecodeLevc(ReadOnlySpan<byte> p)
    {
        if (p.Length % 2 != 0)
            throw new InvalidDataException("invalid levc payload");
        for (int i = 0; i < p.Length / 2; i++)
        {
            ushort tenths = BinaryPrimitives.ReadUInt16LittleEndian(p.Slice(i * 2, 2));
        }
    }
}
```

## Readers

The verified path is:

- `0x100730C0` reads a requested DAT file into memory and passes its bytes to the resource walker.
- `0x10073520` walks the record chain in 16-byte units and creates, links and processes each resource node.
- `0x10071360` reads the packed type and length, dispatches the type to its resource class, and for type `0x04` takes the default resource path.
- `0x10071EF0` copies the declared record length, header included, into the resource descriptor at `+0x20`; payload bytes therefore start at `+0x30`.
- `0x10074400` initializes a DAT query over the category list for a resource kind and tag filter.
- `0x10074470` tests a node against the query kind and tag.
- `0x100744C0` advances a query through tree or category links.
- `0x10168890` loads boot resources, queries type `4` tags `mon_`, `mnc2` and `levc`, and stores their payload pointers.
- `0x10101590` returns the stored `mnc2` payload pointer.
- `0x101015A0` decodes the augment header from the `mnc2` payload: rank amount, detail record, and up to four opcode definitions.
- `0x101016B0` interprets one 76-byte `mnc2` opcode definition using `opcodeKind`, `selectionMask` and `rankValues`.
- `0x10101B90` iterates the selected bits of an opcode definition's `selectionMask` and appends values from `rankValues`.
- `0x10143E30` rebuilds monstrosity visibility records by scanning the `mon_` payload halfwords.
- `0x1022CFF0` resolves a menu action state using a `levc` skill level divided by 10.

<!-- xidats:generated:begin readers -->
- `0x100730C0`
- `0x10073520`
- `0x10071360`
- `0x10071EF0`
- `0x10074400`
- `0x10074470`
- `0x100744C0`
- `0x10168890`
- `0x10101590`
- `0x101015A0`
- `0x101016B0`
- `0x10101B90`
- `0x10143E30`
- `0x1022CFF0`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 81 | `ROM/118/114.DAT` | 403344 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990)._
