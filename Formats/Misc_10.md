# `Misc_10`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `19` files, ids `6312..86222` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 19 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

This classifier group contains 19 DAT files whose first byte is `0x10`. Their first four bytes form a little-endian word: the low 24 bits give the number of bytes after the word, and the high byte is `0x10` in all 19 files. That decoded length equals each file's size minus four. No September reader is documented for this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The files' game role, loading time, and payload meaning remain unverified.

## Layout

The header is one little-endian word. The rest of the file is the declared number of payload bytes; their internal structure is unverified.

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `4` |

```cpp
struct Misc10FileHeader {
    uint32_t headerWord;
    // Followed by (headerWord & 0x00FFFFFF) payload bytes.
};
```

## Fields

### headerWord

One little-endian 32-bit word. Its low 24 bits equal the payload length in bytes; its high byte is `0x10` in all 19 files. The decoded payload length equals the file size minus four. This describes the stored bits and does not establish that the high byte is a semantic type code. No listed reader reads this word, and no September reader VA is documented for this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Client use and the payload's meaning remain unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`19` of `19` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc10FileHeader` | once at file offset 0 | 19 | 19 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `headerWord` | `uint32_t` | +0x00 | bounded range | 268436496 (0x10000410) .. 269850640 (0x10159810), 18 distinct; every value a multiple of 16; most common `269119760 (0x100A7110)` ×2, `268436496 (0x10000410)` ×1, `269122320 (0x100A7B10)` ×1, `269158160 (0x100B0710)` ×1, `269260816 (0x100C9810)` ×1 |

Relations found in every record:

- `headerWord` = the file length in bytes + 268435452 in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first four bytes as a little-endian `uint32_t`. Take the low 24 bits as the byte length of the remaining payload. The high byte is `0x10` in these files, but no reader establishes its meaning. The decoded length matches the bytes remaining after the header in every file in this group. This envelope does not identify any structure, compression, or transformation inside the payload; preserve those bytes without interpreting them.

This example extracts the header and raw payload from `ROM/27/67.DAT` (file id `7022`):

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

byte[] file = File.ReadAllBytes("ROM/27/67.DAT");
if (file.Length < 4)
    throw new InvalidDataException("file has no four-byte header");

uint word = BinaryPrimitives.ReadUInt32LittleEndian(file.AsSpan(0, 4));
uint bodyLength = word & 0x00FFFFFF;
byte headerByte = (byte)(word >> 24);
if (headerByte != 0x10 || bodyLength != file.Length - 4)
    throw new InvalidDataException("header does not match this file group");

ReadOnlySpan<byte> payload = file.AsSpan(4, checked((int)bodyLength));
Console.WriteLine($"header byte={headerByte:X2}, payload={payload.Length} bytes");
```

## Readers

No September reader VA is documented for this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The client-side role and any interpretation of the payload remain unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6312 | `ROM/23/1.DAT` | 825364 | unknown |
| 7022 | `ROM/27/67.DAT` | 1044 | unknown |
| 55880 | `ROM/177/11.DAT` | 1259028 | unknown |
| 55892 | `ROM/177/23.DAT` | 1157908 | unknown |
| 55979 | `ROM/177/97.DAT` | 1403668 | unknown |
| 56003 | `ROM/167/25.DAT` | 1249556 | unknown |
| 56065 | `ROM/167/68.DAT` | 1415188 | unknown |
| 56330 | `ROM/178/108.DAT` | 1027604 | unknown |
| 56362 | `ROM/179/12.DAT` | 968468 | unknown |
| 56399 | `ROM/179/49.DAT` | 1208596 | unknown |
| 56438 | `ROM/179/88.DAT` | 1216788 | unknown |
| 68212 | `ROM/216/56.DAT` | 686868 | unknown |
| 68821 | `ROM/281/93.DAT` | 1196564 | unknown |
| 85314 | `ROM9/5/100.DAT` | 684308 | unknown |
| 85323 | `ROM/332/105.DAT` | 722708 | unknown |
| 85333 | `ROM/361/88.DAT` | 684308 | unknown |
| 85895 | `ROM9/6/1.DAT` | 1253396 | unknown |
| 86216 | `ROM/315/112.DAT` | 947732 | unknown |
| 86222 | `ROM/362/24.DAT` | 934676 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked cc15d8f197f058eb7a7ef0f8fdb091e7fdd415cb48a3748bb205da3453702f66 -->
