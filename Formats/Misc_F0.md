# `Misc_F0`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `20` files, ids `6158..86218` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 20 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

These 20 files share a four-byte prefix and a fixed-block length relation. The little-endian 16-bit value at offset 1 is the number of 256-byte payload blocks after the 244-byte prefix. No reader is identified for this group, and none of these files appears among the observed client loads. The game's purpose for the group and the meaning of the payload bytes are unverified.

## Layout

| **header-size** | `244` |
| **record-size** | `256` |

```cpp
#pragma pack(push, 1)
struct FileHeader {
    uint8_t signature;
    uint16_t payloadBlockCount;
    uint8_t marker;
    uint8_t headerTail[240];
};

struct PayloadBlock {
    uint8_t payloadBytes[256];
};
#pragma pack(pop)
```

## Fields

### signature

The first byte identifies this observed group and is `0xF0` in all 20 files. The census classifies `signature` as constant `240 (0xF0)`. No listed reader reads it; its game-side use is unverified.

### payloadBlockCount

This little-endian 16-bit field at offset 1 gives the number of 256-byte payload blocks following the 244-byte prefix. Across all 20 files, the value matches the number of complete blocks through end of file. The census finds 19 distinct values from `2678 (0xA76)` through `5875 (0x16F3)`; `2678 (0xA76)` occurs twice and the other values occur once each. No listed reader reads it; its game-side use is unverified.

### marker

The byte at offset 3 is `0x10` in all 20 files. The census classifies `marker` as constant `16 (0x10)`. Its meaning is unverified. No listed reader reads it.

### headerTail

These 240 bytes occupy offsets 4 through 243 of the prefix. The census finds 19 distinct arrays across 20 headers, with element values from `0` through `255`; the most common array occurs twice. Their meaning is unverified. No listed reader reads them.

### payloadBytes

These are the 256 bytes of one payload block. Across 78,563 blocks, the census finds 50,116 distinct arrays with element values from `0` through `255`; the most common array occurs 89 times. Their meaning is unverified. No listed reader reads them.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`20` of `20` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `FileHeader` | once at file offset 0 | 20 | 20 |
| `PayloadBlock` | repeated from file offset 244 (as many as fit) | 78,563 | 20 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `signature` | `uint8_t` | +0x00 | constant | `240 (0xF0)` |
| `payloadBlockCount` | `uint16_t` | +0x01 | widely variable | 2678 (0xA76) .. 5875 (0x16F3), 19 distinct; most common `2678 (0xA76)` ×2, `2705 (0xA91)` ×1, `2741 (0xAB5)` ×1, `2770 (0xAD2)` ×1, `3260 (0xCBC)` ×1 |
| `marker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |
| `headerTail` | `uint8_t[240]` | +0x04 | widely variable | 19 distinct; element values 0 .. 255 (0xFF); most common `D8F180809FF3808027F38080D0F4808006F4808036F4808070F48080A2F58080DAF5808010F5808042F580807AF58080B0F68080E8F6808022F680808CF7808071F9808093FA8080BAFA8080EDFA808054FA8080A3FB8080E8FB80800DFB808032FB808057FB80807CFB8080A1FC8080CBFC808035FC808077FC8080C3FD80800FFD80805BFD8080A7FE8080F3FE808053FE808098FF8080D0FF808004FF808034FF80805EFF8080B8008080FB00808068008080CE0180802A018080CC0280807D0280804C0380803B0480804905808080078080D70880804D0980801A0A80804B0A80808B0B8080D60B8080060B8080` ×2, `003980809C3A8080D03A8080F13A8080933B8080033B8080813C8080E63C8080DE3D80805E3E8080C33F80800C3F8080553F80808C40808005428080844580801345808096468080DC4680803B4680808B478080D44780801C4780805F478080B4488080F24880803C488080734880809749808012498080204D8080654D80809F4E8080EB4E8080A34F8080F74F80807F4F8080BE508080FD5080803C5080807B508080BA518080295180809C528080FB5280803F52808083538080C75380800B5380804F538080FB548080AC558080F255808049558080A1568080D0568080A8578080F55780806D578080E5588080` ×1, `1C3F80809B4280802A428080AD438080F343808052438080A2448080EB4480803344808076448080CB45808009458080534580808A468080AE46808029468080374A80807C4A8080B64B8080024B8080BA4C80800E4C8080964D8080D54D8080144D8080534D8080924E8080D14E8080404E8080B34F8080124F8080564F80809A508080DE508080225080806650808012518080C35280800952808060528080B8538080E7538080BF5480800C54808084558080FC558080575580802C56808000578080F4588080075980803A5A8080965C8080125D8080AD5F808093608080DC6080802F608080B9618080FD618080` ×1 |
| `payloadBytes` | `uint8_t[256]` | +0x00 | widely variable | 50,116 distinct; element values 0 .. 255 (0xFF); most common `EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0` ×89, `A0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FA` ×88, `A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BA` ×88 |

Relations found in every record:

- `payloadBlockCount` = the record count in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The byte framing is a 244-byte prefix followed by `payloadBlockCount` blocks of 256 bytes. The files in this group use the count to account for the complete remainder. No reader is identified, so no client-side unpacking or interpretation of the prefix tail or payload is established. This sample reads and preserves the blocks without interpreting their contents.

```csharp
using var stream = File.OpenRead(path);
using var reader = new BinaryReader(stream);

byte signature = reader.ReadByte();
ushort payloadBlockCount = reader.ReadUInt16();
byte marker = reader.ReadByte();
byte[] headerTail = reader.ReadBytes(240);

if (signature != 0xF0 || marker != 0x10 || headerTail.Length != 240)
    throw new InvalidDataException("Invalid F0 file prefix");
if (stream.Length != 244L + 256L * payloadBlockCount)
    throw new InvalidDataException("F0 block count does not match file length");

for (int i = 0; i < payloadBlockCount; i++)
{
    byte[] payloadBytes = reader.ReadBytes(256);
    if (payloadBytes.Length != 256)
        throw new EndOfStreamException();
    // Preserve payloadBytes; its contents are unverified.
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader function is identified for this group. The absence of observed loads does not establish that these files are never used, so their game-side use remains unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6158 | `ROM3/1/76.DAT` | 692724 | unknown |
| 6186 | `ROM4/0/105.DAT` | 709364 | unknown |
| 6246 | `ROM/22/63.DAT` | 988148 | unknown |
| 6316 | `ROM/23/5.DAT` | 880372 | unknown |
| 6320 | `ROM/23/9.DAT` | 881652 | unknown |
| 55966 | `ROM/166/127.DAT` | 1466612 | unknown |
| 55967 | `ROM/167/0.DAT` | 1504244 | unknown |
| 56093 | `ROM/167/85.DAT` | 1152500 | unknown |
| 56302 | `ROM/178/80.DAT` | 959732 | unknown |
| 56339 | `ROM/178/117.DAT` | 1108980 | unknown |
| 56444 | `ROM/179/94.DAT` | 1230580 | unknown |
| 68232 | `ROM/363/99.DAT` | 685812 | unknown |
| 68233 | `ROM/363/100.DAT` | 685812 | unknown |
| 68823 | `ROM/281/95.DAT` | 1203700 | unknown |
| 85292 | `ROM9/5/78.DAT` | 1230068 | unknown |
| 85298 | `ROM9/5/84.DAT` | 834804 | unknown |
| 85306 | `ROM9/5/92.DAT` | 701940 | unknown |
| 85903 | `ROM9/6/9.DAT` | 1248500 | unknown |
| 86213 | `ROM/376/1.DAT` | 1021684 | unknown |
| 86218 | `ROM/374/100.DAT` | 929780 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 462487baf720fd914b625e99a42b09119019f8fed87a3f1ed05bb8d253c7c6ad -->
