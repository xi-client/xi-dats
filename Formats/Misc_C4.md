# `Misc_C4`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `20` files, ids `6128..85900` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 20 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

The catalogue groups these 20 files because their first byte is `0xC4`. That byte alone does not establish that the files share an internal format. In each file, reading the first four bytes as a little-endian `uint32_t` yields `0x10000000 + file length - 4`; the field's client meaning is unverified. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The loader and load timing are also unverified.

## Layout

The only field established for this page is the four-byte prefix. The bytes after it are retained as opaque data because no September reader has been identified to establish their structure.

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `4` |

```cpp
struct FilePrefix {
    uint32_t firstWord; // +0x00; positional name, client meaning unverified
};
```

## Fields

### firstWord

The little-endian 32-bit value at file offset `0`; its unit is one 32-bit word. Across all 20 files, the census range is `0x1000A3C4` to `0x1015C0C4`, with 19 distinct values; `0x100F01C4` is the most common value and occurs twice. Each value equals `0x10000000 + file length - 4`. These are byte-level observations and do not establish what the client does with the value. **Use (unverified):** the client never reads `firstWord` in the listed September reader set; that set is empty, so no reader VA was available to check. Whether another client path reads it is unverified. The catalogue marks none of these files as seen loaded; that does not show they are never loaded.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`20` of `20` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `FilePrefix` | once at file offset 0 | 20 | 20 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `firstWord` | `uint32_t` | +0x00 | bounded range | 268477380 (0x1000A3C4) .. 269861060 (0x1015C0C4), 19 distinct; every value a multiple of 4; most common `269418948 (0x100F01C4)` ×2, `268477380 (0x1000A3C4)` ×1, `268481476 (0x1000B3C4)` ×1, `269156036 (0x100AFEC4)` ×1, `269188036 (0x100B7BC4)` ×1 |

Relations found in every record:

- `firstWord` = the file length in bytes + 268435452 in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first four bytes as a little-endian word and preserve all remaining bytes without interpreting them. The 20 listed files satisfy `firstWord == 0x10000000 + file length - 4`. This is an observed file relation, not a verified client check. No encryption, compression, text encoding, or internal payload structure has been verified for this group.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static (uint FirstWord, ReadOnlyMemory<byte> OpaqueData) Parse(ReadOnlyMemory<byte> file)
{
    if (file.Length < 4)
        throw new InvalidDataException("file is shorter than the observed prefix");

    uint firstWord = BinaryPrimitives.ReadUInt32LittleEndian(file.Span[..4]);
    return (firstWord, file[4..]);
}
```

This parser exposes the verified prefix and preserves the rest byte-for-byte. Decoding the internal payload remains unverified because no September reader has been identified.

## Readers

No September reader VA has been verified for this group, so no reader is listed. The catalogue marks none of these files as seen loaded; that does not show they are never loaded.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6128 | `ROM3/1/46.DAT` | 720584 | unknown |
| 6247 | `ROM/22/64.DAT` | 880072 | unknown |
| 6252 | `ROM/22/69.DAT` | 752584 | unknown |
| 6269 | `ROM/22/86.DAT` | 755400 | unknown |
| 7026 | `ROM/27/71.DAT` | 41928 | unknown |
| 7038 | `ROM/337/67.DAT` | 46024 | unknown |
| 55903 | `ROM/177/34.DAT` | 1165768 | unknown |
| 56012 | `ROM/167/34.DAT` | 1217992 | unknown |
| 56083 | `ROM/167/76.DAT` | 1425608 | unknown |
| 56393 | `ROM/179/43.DAT` | 1261000 | unknown |
| 56407 | `ROM/179/57.DAT` | 1232072 | unknown |
| 56425 | `ROM/179/75.DAT` | 979656 | unknown |
| 56453 | `ROM/179/103.DAT` | 965576 | unknown |
| 56457 | `ROM/179/107.DAT` | 1156296 | unknown |
| 56466 | `ROM/179/116.DAT` | 961224 | unknown |
| 68538 | `ROM/371/68.DAT` | 825544 | unknown |
| 69127 | `ROM/288/63.DAT` | 983496 | unknown |
| 69128 | `ROM/288/64.DAT` | 983496 | unknown |
| 85315 | `ROM/303/30.DAT` | 801992 | unknown |
| 85900 | `ROM9/6/6.DAT` | 1279944 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 62025dccd076c296a0e8dc2d593ac985a6ae094619e2aa7f156f49456cb04d67 -->
