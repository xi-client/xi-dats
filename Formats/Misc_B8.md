# `Misc_B8`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `22` files, ids `6139..86209` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 22 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

This page groups 22 files whose first byte is `0xB8`. Across all 22 files, the first 188 bytes are followed by 256-byte blocks. Reading bytes 1–2 as a little-endian value gives exactly the number of following blocks, and byte 3 is `0x10`. This is a verified way to split the observed bytes; the meaning of the header tail and block contents is unknown. No September reader has been identified for this group, and none of the files appears in the observed client loads. Whether or when the client uses these files remains unverified.

## Layout

| Property | Value |
|---|---|
| **header-size** | `188` |
| **record-size** | `256` |

```cpp
#pragma pack(push, 1)
struct MiscB8Header {
    uint8_t leadingByte;
    uint16_t recordCountCandidate;
    uint8_t byte3;
    uint8_t uninterpretedHeader[184];
};

struct MiscB8Block {
    uint8_t rawBytes[256];
};
#pragma pack(pop)
```

The count field is named as a candidate because its relationship to the block count is established from file bytes and lengths, not from an identified client reader. The layout records observed framing; it does not assign meanings to the header tail or blocks.

## Fields

### leadingByte

One byte at offset 0. It is constant at `184 (0xB8)` across all 22 headers and identifies this file group. The client-side meaning is unverified. No listed reader reads `leadingByte`; no September reader has been identified for this format, so its actual client use is unverified.

### recordCountCandidate

The two bytes at offset 1, interpreted as a little-endian `uint16_t`. In every file this value equals `(file length - 188) / 256`, so it gives the number of following 256-byte blocks in the observed framing. The census has 20 distinct values from `2723 (0xAA3)` to `5330 (0x14D2)`; `3210 (0xC8A)` occurs in three headers. Its client-side meaning is unverified. No listed reader reads `recordCountCandidate`; no September reader has been identified for this format, so its actual client use is unverified.

### byte3

One byte at offset 3. It is constant at `16 (0x10)` across all 22 headers; its meaning is unverified. No listed reader reads `byte3`; no September reader has been identified for this format, so its actual client use is unverified.

### uninterpretedHeader

The 184 bytes at offsets 4 through 187. Their meaning is unverified. The census finds 20 distinct arrays across 22 headers, with byte values from `0` through `255`; the most common array occurs three times. No listed reader reads `uninterpretedHeader`; no September reader has been identified for this format, so its actual client use is unverified.

### rawBytes

The 256 bytes in each block after the 188-byte prefix. They are retained as raw data because no block fields or decoding steps have been verified. Across 87,940 blocks, the census finds 53,828 distinct arrays and byte values from `0` through `255`; the most common array occurs 133 times. No listed reader reads `rawBytes`; no September reader has been identified for this format, so its actual client use is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`22` of `22` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscB8Header` | once at file offset 0 | 22 | 22 |
| `MiscB8Block` | repeated from file offset 188 (as many as fit) | 87,940 | 22 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `leadingByte` | `uint8_t` | +0x00 | constant | `184 (0xB8)` |
| `recordCountCandidate` | `uint16_t` | +0x01 | widely variable | 2723 (0xAA3) .. 5330 (0x14D2), 20 distinct; most common `3210 (0xC8A)` ×3, `2723 (0xAA3)` ×1, `2777 (0xAD9)` ×1, `2925 (0xB6D)` ×1, `3018 (0xBCA)` ×1 |
| `byte3` | `uint8_t` | +0x03 | constant | `16 (0x10)` |
| `uninterpretedHeader` | `uint8_t[184]` | +0x04 | widely variable | 20 distinct; element values 0 .. 255 (0xFF); most common `E8F180803EF38080FAF48080A7F58080F5F5808042F5808094F68080E1F6808033F6808086F78080D7F7808025F7808074F78080BEF880800DF88080C7F98080BEFC8080EBFC808014FC808055FC808002FD808059FD8080E4FE808016FE808048FE80807AFE8080ACFF8080DEFF80803BFF80807FFF8080BE008080050080804C00808093018080DA018080210180809E028080E00280802D0280807F028080C5038080FF03808091048080CA048080230480807C048080` ×3, `000E8080C71080804F108080F81180802E1180805E11808098128080CA12808002128080381280806A128080A2138080D8138080101380804A138080B414808099178080BB178080E2178080151780807C178080CB18808010188080351880805A1880807F188080A4198080C9198080F31980805D1980809F1A8080EB1A8080371A8080831B8080CF1B80801B1B80807B1B8080C01C8080F81C80802C1C80805C1C8080861D8080E01D8080231D8080901E8080F61E8080` ×1, `0CFE80802B018080D902808076028080AC038080ED038080340380806C038080A0048080E2048080180480805B04808090058080CC058080020580809406808024098080670980809B0A8080E00A80809A0B8080EF0B80805A0B8080910C8080C80C8080FF0C8080360C80806D0C8080DB0D80804F0D8080B20E8080FD0E8080480E8080930F8080DE0F8080290F8080C010808061108080B1118080F5118080391180807B118080241280806D128080D913808045138080` ×1 |
| `rawBytes` | `uint8_t[256]` | +0x00 | widely variable | 53,828 distinct; element values 0 .. 255 (0xFF); most common `F7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9` ×133, `A0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FA` ×132, `A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BAA0C1F5F3F2055BF3F4E5EEA0E4E5F2A0E7E5F0F20543E7F4E5EEA0D7E1E6E6E5AEFFB18087C7E5E7EEE5F2BAA0C2E5FAF7E9EEE7E5A08A80A0CDEFEEF3F4E5F2A0F5EEE2E5F3F4E9EDEDF4E5F2A0C1F2F4AE87D0F2055BE6F5EEE7F3E2E5E4E9EEE7F5EEE7A0B1BA` ×132 |

Relations found in every record:

- `recordCountCandidate` = the record count in every record.

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No compression, encryption, or client-side unpacking step has been verified. Run the following C# sample on `ROM/373/44.DAT` (file id `68541`) to read the 188-byte prefix and the counted 256-byte blocks. It checks the observed framing and leaves each block uninterpreted.

```csharp
using System.Buffers.Binary;
using System.IO;

using var stream = File.OpenRead(args[0]);
if (stream.Length < 188)
    throw new InvalidDataException("File is shorter than the observed prefix");

byte[] header = new byte[188];
stream.ReadExactly(header);
byte leadingByte = header[0];
ushort recordCountCandidate = BinaryPrimitives.ReadUInt16LittleEndian(header.AsSpan(1, 2));
byte byte3 = header[3];
if (leadingByte != 0xB8 || byte3 != 0x10)
    throw new InvalidDataException("File does not match the observed B8 prefix");
if (stream.Length != 188L + 256L * recordCountCandidate)
    throw new InvalidDataException("Stored count does not match the observed file framing");

byte[] block = new byte[256];
for (int i = 0; i < recordCountCandidate; i++)
    stream.ReadExactly(block);
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader function has been identified for this group. The empty list does not prove that the client never reads these files; their client use and load timing remain unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6139 | `ROM3/1/57.DAT` | 711100 | unknown |
| 6210 | `ROM/22/27.DAT` | 825276 | unknown |
| 6226 | `ROM/22/43.DAT` | 953276 | unknown |
| 6272 | `ROM/22/89.DAT` | 697276 | unknown |
| 6276 | `ROM/22/93.DAT` | 772796 | unknown |
| 6359 | `ROM/23/48.DAT` | 1077180 | unknown |
| 6375 | `ROM/23/64.DAT` | 748988 | unknown |
| 55901 | `ROM/177/32.DAT` | 1183932 | unknown |
| 55902 | `ROM/177/33.DAT` | 1166524 | unknown |
| 55912 | `ROM/177/43.DAT` | 1149884 | unknown |
| 55956 | `ROM/177/87.DAT` | 1364668 | unknown |
| 56038 | `ROM/177/114.DAT` | 1343164 | unknown |
| 56080 | `ROM/167/73.DAT` | 1301180 | unknown |
| 56292 | `ROM/178/70.DAT` | 992444 | unknown |
| 68541 | `ROM/373/44.DAT` | 821948 | unknown |
| 68542 | `ROM/373/45.DAT` | 821948 | unknown |
| 68543 | `ROM/376/33.DAT` | 821948 | unknown |
| 69112 | `ROM/216/74.DAT` | 933308 | unknown |
| 85902 | `ROM9/6/8.DAT` | 1313212 | unknown |
| 85913 | `ROM/376/0.DAT` | 1240764 | unknown |
| 85915 | `ROM/288/112.DAT` | 1240508 | unknown |
| 86209 | `ROM9/6/39.DAT` | 1035452 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 85821f409ad32f23c5c194e0056fd0a1f41ff2850dfd7551e1a4ffa712d66769 -->
