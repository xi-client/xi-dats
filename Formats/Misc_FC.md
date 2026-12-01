# `Misc_FC`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `24` files, ids `6133..85310` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 24 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

These 24 files share an observed 256-byte block framing. The first byte is `0xFC`; the little-endian 16-bit value at offset 1 equals the number of 256-byte payload blocks after the first 256-byte block, and byte 3 is `0x10`. The game's purpose for this group and the meaning of its block contents are unverified. No September reader is listed for this group, and none of these files appears among the observed client loads.

## Layout

| **header-size** | `256` |
| **record-size** | `256` |

```cpp
#pragma pack(push, 1)
struct FileHeaderBlock {
    uint8_t signature;
    uint16_t payloadBlockCount;
    uint8_t marker;
    uint8_t headerTail[252];
};

struct PayloadBlock {
    uint8_t payloadBytes[256];
};
#pragma pack(pop)
```

## Fields

### signature

The byte at offset 0 is `0xFC` in all 24 files. It identifies the observed leading-byte group. The census classifies it as constant `252 (0xFC)`. No listed reader reads `signature`; its game-side use is unverified.

### payloadBlockCount

This little-endian 16-bit field at offset 1 equals the number of 256-byte payload blocks after the first 256-byte block in every file. The census classifies it as widely variable, with 19 distinct values from `2731 (0xAAB)` through `7495 (0x1D47)`; the most common are `2735 (0xAAF)` and `2820 (0xB04)`, each in 3 files. No listed reader reads `payloadBlockCount`; its game-side use is unverified.

### marker

The byte at offset 3 is `0x10` in all 24 files. The census classifies it as constant `16 (0x10)`. Its meaning is unverified. No listed reader reads `marker`.

### headerTail

These 252 bytes occupy offsets 4 through 255 of the first block. Their meaning is unverified. The census finds 19 distinct arrays across 24 headers, with element values from `0` through `255`; the most common array occurs in 3 files. No listed reader reads `headerTail`.

### payloadBytes

These 256 bytes are the contents of each block after the first block. Their meaning is unverified. Across 93,916 payload blocks, the census finds 54,522 distinct arrays and element values from `0` through `255`; the most common array occurs 67 times. No listed reader reads `payloadBytes`.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`24` of `24` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `FileHeaderBlock` | once at file offset 0 | 24 | 24 |
| `PayloadBlock` | repeated from file offset 256 (as many as fit) | 93,916 | 24 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `signature` | `uint8_t` | +0x00 | constant | `252 (0xFC)` |
| `payloadBlockCount` | `uint16_t` | +0x01 | widely variable | 2731 (0xAAB) .. 7495 (0x1D47), 19 distinct; most common `2735 (0xAAF)` ×3, `2820 (0xB04)` ×3, `3391 (0xD3F)` ×2, `2731 (0xAAB)` ×1, `2886 (0xB46)` ×1 |
| `marker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |
| `headerTail` | `uint8_t[252]` | +0x04 | widely variable | 19 distinct; element values 0 .. 255 (0xFF); most common `4CF5808013F780809BF8808044F880807AF88080AAF98080E4F9808016F980804EF9808084FA8080B6FA8080EEFA808024FA80805CFA808096FB808000FB8080E5FE808007FE80802EFE808061FE8080C8FF808017FF80805CFF808081008080A6008080CB008080F0008080150080803F008080A9018080EB0180803701808083028080CF0280801B02808067028080C70380800C0380804403808078038080A8048080D20480802C0480806F048080DC058080420580809E06808040068080F1078080C0088080AF098080BD0A8080F40B80804B0C8080C10E80808E0F8080BF0F8080FF0F80804A0F80807A0F8080A510808085118080D1118080` ×3, `E0F58080A7F780802FF78080D8F880800EF880803EF8808078F88080AAF98080E2F9808018F980804AF9808082FA8080B8FA8080F0FA80802AFA808094FB808079FD80809BFE8080C2FE8080F5FE80805CFE8080ABFF8080F0FF808015FF80803AFF80805FFF808084008080A9008080D30080803D0080807F008080CB0180801701808063018080AF028080FB0280805B028080A0038080D80380800C0380803C03808066038080C00480800304808070048080D605808032058080D406808085078080540780804308808051098080880B8080DF0C8080550D8080220E8080530E8080930F8080DE0F80800E0F8080390F80801910808065108080` ×3, `B8F480800EF68080CAF7808077F78080C5F8808012F8808064F88080B1F9808003F9808056F98080A7FA8080F5FA808044FA80808EFB8080DDFB808097FC80808EFF8080BBFF8080E4FF808025FF8080D200808029008080B4018080E6018080180180804A0180807C018080AE0280800B0280804F0280808E038080D50380801C03808063038080AA048080F10480806E048080B0058080FD0580804F05808095068080CF068080610680809A078080F30780804C078080890880805208808035098080360A8080550B8080920D8080F90E808081108080241180801D12808060128080A0138080DE1380800C1380803C1380801114808059148080` ×2 |
| `payloadBytes` | `uint8_t[256]` | +0x00 | widely variable | 54,522 distinct; element values 0 .. 255 (0xFF); most common `87CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3` ×67, `E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EE` ×67, `E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4F4F2E5A0F5EEA0E3E5F2F4E1E9EEA0EEEFEDE2F2E5A0E4A7E5EEEEE5EDE9F38C84DBA0F2E1F0F0EFF2F4E1EEF4A0E4E5F3A0F0EFE9EEF4F3A0E4A7E5F8F00548F2E9E5EEE3E5AFDDAEFFB18087CFE2EAE5E3F4E9E6A0BAA0E1E2E1F4` ×67 |

Relations found in every record:

- `payloadBlockCount` = 1/256 × the file length in bytes − 1 in every record.
- `payloadBlockCount` = the record count in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first byte, the little-endian block count, and byte 3, then read the remaining 252 bytes of the first 256-byte block. Each following block is 256 bytes, and the stored count equals the number of those blocks in all 24 files. Keep the block contents as bytes; no game-side decoding is established for this group.

```csharp
using var stream = File.OpenRead(path);
using var reader = new BinaryReader(stream);

byte signature = reader.ReadByte();
ushort payloadBlockCount = reader.ReadUInt16();
byte marker = reader.ReadByte();
byte[] headerTail = reader.ReadBytes(252);

if (signature != 0xFC || marker != 0x10 || headerTail.Length != 252)
    throw new InvalidDataException("Invalid FC file header");
if (stream.Length != 256L + 256L * payloadBlockCount)
    throw new InvalidDataException("FC block count does not match file length");

for (int i = 0; i < payloadBlockCount; i++)
{
    byte[] payloadBytes = reader.ReadBytes(256);
    if (payloadBytes.Length != 256)
        throw new EndOfStreamException();
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6133 | `ROM3/1/51.DAT` | 739072 | unknown |
| 6211 | `ROM/22/28.DAT` | 856320 | unknown |
| 6253 | `ROM9/8/69.DAT` | 700416 | unknown |
| 6270 | `ROM/22/87.DAT` | 699392 | unknown |
| 6287 | `ROM/22/104.DAT` | 838400 | unknown |
| 6309 | `ROM/22/126.DAT` | 700416 | unknown |
| 55877 | `ROM/177/8.DAT` | 1148160 | unknown |
| 55929 | `ROM/177/60.DAT` | 1180160 | unknown |
| 55934 | `ROM/177/65.DAT` | 1177088 | unknown |
| 55935 | `ROM/177/66.DAT` | 1487104 | unknown |
| 56100 | `ROM/167/92.DAT` | 1918976 | unknown |
| 56365 | `ROM/179/15.DAT` | 1682432 | unknown |
| 56380 | `ROM/179/30.DAT` | 1119744 | unknown |
| 56409 | `ROM/179/59.DAT` | 1210880 | unknown |
| 56486 | `ROM/180/8.DAT` | 968704 | unknown |
| 56531 | `ROM/180/53.DAT` | 1126400 | unknown |
| 56533 | `ROM/180/55.DAT` | 1002496 | unknown |
| 57978 | `ROM/186/100.DAT` | 888832 | unknown |
| 68224 | `ROM/287/16.DAT` | 722176 | unknown |
| 68225 | `ROM/288/46.DAT` | 722176 | unknown |
| 68229 | `ROM/288/50.DAT` | 722176 | unknown |
| 68520 | `ROM/281/88.DAT` | 868352 | unknown |
| 68522 | `ROM/281/90.DAT` | 868352 | unknown |
| 85310 | `ROM9/5/96.DAT` | 700416 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 0cbbdcf8c3e1e760f3ae71d42cd40338727dd5ce8a592ef54b0b031e2b20657e -->
