# `Misc_14`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `23` files, ids `6152..69123` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 23 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

These 23 files share a counted table shape: a 24-byte prefix followed by 256-byte records. Their purpose and loading time in the September client are unverified; no reader function has been tied to this group. The internal meaning of each record is also unverified.

## Layout

| **header-size** | `24` |
| **record-size** | `256` |

```cpp
#pragma pack(push, 1)
struct Misc14Header {
    uint8_t formatTag;
    uint16_t recordCount;
    uint8_t headerByte3;
    uint8_t headerBytes[20];
};

struct Misc14Record {
    uint8_t recordBytes[256];
};
#pragma pack(pop)
```

## Fields

### formatTag

One byte at offset `0x00`; the census measures `0x14` in all 23 headers. It groups these files by their first byte. The client never reads it in the listed reader set; no September reader VA is associated with this page, so use outside that set is unverified.

### recordCount

A little-endian 16-bit count at offset `0x01`, measured in 256-byte records. For every file, `24 + recordCount * 256` equals its full byte length. The census range is `239..6631` across 21 distinct values; `3398` and `4681` each occur twice. The client never reads it in the listed reader set; no September reader VA is associated with this page, so use outside that set is unverified.

### headerByte3

One byte at offset `0x03`; the census measures `0x10` in all 23 headers. Its meaning is unverified. The client never reads it in the listed reader set; no September reader VA is associated with this page, so use outside that set is unverified.

### headerBytes

Twenty bytes at offsets `0x04` through `0x17`. They are retained as uninterpreted header data. Across 23 headers, the census finds 21 distinct 20-byte sequences, with element values spanning `0..255`. The client never reads them in the listed reader set; no September reader VA is associated with this page, so use outside that set is unverified.

### recordBytes

The 256 uninterpreted bytes in each record. Across 90,806 records in all 23 files, the census finds 58,125 distinct 256-byte sequences, with element values spanning `0..255`. No September reader VA is associated with this page, so the client never reads them in the listed reader set; interpretation and use outside that set are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`23` of `23` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc14Header` | once at file offset 0 | 23 | 23 |
| `Misc14Record` | repeated from file offset 24 (as many as fit) | 90,806 | 23 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `formatTag` | `uint8_t` | +0x00 | constant | `20 (0x14)` |
| `recordCount` | `uint16_t` | +0x01 | widely variable | 239 (0xEF) .. 6631 (0x19E7), 21 distinct; most common `3398 (0xD46)` ×2, `4681 (0x1249)` ×2, `239 (0xEF)` ×1, `2683 (0xA7B)` ×1, `2812 (0xAFC)` ×1 |
| `headerByte3` | `uint8_t` | +0x03 | constant | `16 (0x10)` |
| `headerBytes` | `uint8_t[20]` | +0x04 | widely variable | 21 distinct; element values 0 .. 255 (0xFF); most common `34F480808AF7808046F78080F3F8808041F88080` ×2, `70F38080EFF680807EF6808001F7808047F78080` ×2, `00398080DE3A8080183A8080333A8080E73B8080` ×1 |
| `recordBytes` | `uint8_t[256]` | +0x00 | widely variable | 58,125 distinct; element values 0 .. 255 (0xFF); most common `E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EE` ×49, `A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2` ×48, `E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EE` ×48 |

Relations found in every record:

- `recordCount` = the record count in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the count as little-endian, then verify that the file contains exactly that many 256-byte records after the 24-byte prefix. The record contents have no verified subfields or unpacking step, so preserve them as opaque bytes.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static IReadOnlyList<ReadOnlyMemory<byte>> ParseMisc14(byte[] data)
{
    if (data.Length < 24 || data[0] != 0x14 || data[3] != 0x10)
        throw new InvalidDataException("Not a recognized Misc_14 file.");

    int count = BinaryPrimitives.ReadUInt16LittleEndian(data.AsSpan(1, 2));
    if (24L + count * 256L != data.Length)
        throw new InvalidDataException("Record count does not match file length.");

    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int i = 0; i < count; i++)
        records.Add(data.AsMemory(24 + i * 256, 256));
    return records;
}
```

## Readers

No September reader function has been identified for this group. Its client use and loading time remain unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6152 | `ROM3/1/70.DAT` | 735512 | unknown |
| 6155 | `ROM3/1/73.DAT` | 719896 | unknown |
| 6163 | `ROM3/1/81.DAT` | 749848 | unknown |
| 6231 | `ROM/22/48.DAT` | 982296 | unknown |
| 6275 | `ROM/22/92.DAT` | 759576 | unknown |
| 6283 | `ROM2/13/65.DAT` | 722712 | unknown |
| 55873 | `ROM/177/4.DAT` | 1187096 | unknown |
| 55950 | `ROM/177/81.DAT` | 1267736 | unknown |
| 56062 | `ROM/167/65.DAT` | 1405208 | unknown |
| 56268 | `ROM/167/119.DAT` | 61208 | unknown |
| 56385 | `ROM/179/35.DAT` | 1338136 | unknown |
| 56386 | `ROM/179/36.DAT` | 1266200 | unknown |
| 56432 | `ROM/179/82.DAT` | 1000472 | unknown |
| 56451 | `ROM/179/101.DAT` | 1164312 | unknown |
| 56482 | `ROM/180/4.DAT` | 1212696 | unknown |
| 56497 | `ROM/180/19.DAT` | 1164568 | unknown |
| 56526 | `ROM/180/48.DAT` | 1697560 | unknown |
| 68211 | `ROM/214/63.DAT` | 686872 | unknown |
| 68527 | `ROM/288/53.DAT` | 869912 | unknown |
| 68528 | `ROM/288/54.DAT` | 869912 | unknown |
| 68827 | `ROM/288/58.DAT` | 1198360 | unknown |
| 68828 | `ROM/288/59.DAT` | 1198360 | unknown |
| 69123 | `ROM/281/99.DAT` | 988440 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 2c1aab6974787d82c8116d0e2e3190041416cfcd6ad353ecd922e22f1b7640d8 -->
