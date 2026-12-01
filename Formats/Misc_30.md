# `Misc_30`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `16` files, ids `6233..69115` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 16 / seen-unexplained 0` |
| **Readers** | `0x1008A890`<br>`0x10096250`<br>`0x10096220` |
<!-- xidats:generated:end info -->

## Description

Fourteen of the 16 files on this page use the offset-table container that carries localized event-message text, also described under [Dialog](Dialog.md) and [Misc_24](Misc_24.md). In those 14 files the first three bytes, read little-endian, equal the number of bytes after the four-byte prefix, and the low byte of that count is `0x30` in every one. The page name therefore records a length residue, not a format identifier. Byte 3 is `0x10` in the 14 files, which selects an XOR transform over the variable tail. The tail begins with a table of record-start offsets; the records after the table hold text with embedded control values.

The other two files, ids `67634` and `67635` (`ROM/363/65.DAT` and `ROM/363/66.DAT`, 7,760 bytes each), also begin with byte `0x30`, but they do not follow this container: their first three bytes are `30 00 00`, which is not their payload length, and the words after the prefix do not form an increasing offset table. Their layout, purpose, encoding and load path are unverified.

No load of the 16 file ids was observed, so the subsystem that requests them and their load timing are unverified.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc30Prefix {
    uint8_t unreadPrefix[3];  // +0x00: never read by the listed readers
    uint8_t descrambleMarker; // +0x03: 0x10 selects the XOR transform
};
#pragma pack(pop)
// Variable tail at +0x04, after XOR decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian, relative to +0x04
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

## Fields

### unreadPrefix

The three bytes at offsets `0..2`. The listed readers never read them: `0x1008A890` tests only byte `3`, and `0x10096250` and `0x10096220` work from the offset table at offset `4` and later. In 14 of the 16 files, read as an unsigned little-endian value, these bytes equal the file length minus four; for `ROM/167/71.DAT` the bytes are `30 4A 14` and decode to `1,329,712`, while the file is `1,329,716` bytes. The remaining two files, ids `67634` and `67635`, begin `30 00 00`, a value of `48` that does not match their 7,760-byte length. The census below lists the 13 distinct three-byte values.

### descrambleMarker

The byte at offset `3`. September `0x1008A890` reads it at `0x1008A895`. Value `0x10` enters an XOR loop: every byte from offset `4` to one before the supplied buffer length is XORed with `0x80`, and the reader then clears the marker to zero. A zero marker, or any value other than `0x10`, leaves the buffer unchanged. The census records `0x10` in 14 files and `0` in the two 7,760-byte files. The transform only obfuscates the tail; it does not compress it.

### recordStartOffsets

The variable table at offset `4` of the decoded tail. Its first entry is the table's byte length, so the entry count is that value divided by four; entries are little-endian 32-bit offsets relative to offset `4`. Each of the 14 container files has a first entry that is a positive multiple of four, every successive entry is greater than its predecessor, and every entry lies before the end of the decoded payload. `0x10096250` reads the first entry and returns `(entry - 4) >> 2`, the greatest valid record index, or `-1` for a null buffer. `0x10096220` takes a signed 16-bit index, rejects a negative index or one greater than that result, and returns the address at offset `4` plus the selected entry. The table length varies by file, so the generated census does not classify its entries as a fixed-size field.

### recordBytes

The bytes after the offset table. Record `i` starts at `4 + recordStartOffsets[i]`; the next entry bounds it, and the last record ends at the file length. The 14 container files hold `107,281` records in total, with lengths from `4` to `1,479` bytes and no empty record. The bytes carry text and embedded control values; their character encoding and the control-code meanings are unverified. `0x10096220` returns a pointer to the selected record start but does not inspect its contents.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`16` of `16` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc30Prefix` | once at file offset 0 | 16 | 16 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `unreadPrefix` | `uint8_t[3]` | +0x00 | small set (13 values) | `300000` ×2, `300E12` ×1, `301C00` ×1, `304012` ×2, `304A14` ×1, `30640D` ×1, `307610` ×1, `30790E` ×1, `308B11` ×2, `308E11` ×1, `30A012` ×1, `30B111` ×1, `30E90E` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | small set (2 values) | `0` ×2, `16 (0x10)` ×14; every value a multiple of 16; bits set: 4 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `unreadPrefix` | `Misc30Prefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc30Prefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A890`, `0x10096220`, `0x10096250`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All table entries are little-endian. The first four bytes are never transformed. If byte `3` is `0x10`, XOR every byte from offset `4` to the end of the file with `0x80` and clear byte `3`, matching September `0x1008A890`. Then read the first 32-bit word at offset `4`: it is the offset-table byte length. There are `firstOffset / 4` table entries, so the greatest valid record index is `(firstOffset - 4) / 4`. Each entry is relative to offset `4`; record `i` starts at `4 + recordStartOffsets[i]`, and the last record ends at the file length.

The two files ids `67634` and `67635` are not this container, and the parser below rejects them because their prefix does not match the file length.

This C# example parses `ROM/167/71.DAT` from the game data directory:

```csharp
using System.Buffers.Binary;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> ReadEventMessageRecords(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    var payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
        throw new InvalidDataException("not the offset-table container");

    if (bytes[3] == 0x10)
    {
        for (var at = 4; at < bytes.Length; at++)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported marker");

    var firstOffset = ReadU32(bytes, 4);
    var lastIndex = checked((int)((firstOffset - 4) / 4));
    var records = new List<ReadOnlyMemory<byte>>(lastIndex + 1);
    for (var index = 0; index <= lastIndex; index++)
    {
        var start = checked(4 + (int)ReadU32(bytes, 4 + index * 4));
        var end = index == lastIndex
            ? bytes.Length
            : checked(4 + (int)ReadU32(bytes, 4 + (index + 1) * 4));
        records.Add(bytes.AsMemory(start, end - start));
    }
    return records;
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A890`
- `0x10096250`
- `0x10096220`
<!-- xidats:generated:end readers -->

These routines read a buffer with this layout. Their connection to the 16 file ids is unverified because no load of those ids was observed.

- `0x1008A890` reads the marker at offset `3`. For `0x10`, it XORs bytes from offset `4` to one before the supplied length with `0x80`, then clears the marker; any other value returns without a change.
- `0x10096250` returns the greatest record index of an offset table at offset `4`, or `-1` for a null buffer.
- `0x10096220` rejects a negative or out-of-range signed 16-bit index and otherwise returns a pointer to the selected record.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6233 | `ROM2/13/50.DAT` | 877620 | unknown |
| 7025 | `ROM/27/70.DAT` | 7220 | unknown |
| 55868 | `ROM/176/127.DAT` | 1159476 | unknown |
| 55876 | `ROM/177/7.DAT` | 1220660 | unknown |
| 55894 | `ROM/177/25.DAT` | 1183284 | unknown |
| 56050 | `ROM/177/122.DAT` | 1149748 | unknown |
| 56053 | `ROM/177/125.DAT` | 1149748 | unknown |
| 56075 | `ROM/167/71.DAT` | 1329716 | unknown |
| 56298 | `ROM/178/76.DAT` | 977204 | unknown |
| 56442 | `ROM/179/92.DAT` | 1150516 | unknown |
| 56456 | `ROM/179/106.DAT` | 1078836 | unknown |
| 67634 | `ROM/363/65.DAT` | 7760 | unknown |
| 67635 | `ROM/363/66.DAT` | 7760 | unknown |
| 68820 | `ROM/281/92.DAT` | 1196084 | unknown |
| 68822 | `ROM/281/94.DAT` | 1196084 | unknown |
| 69115 | `ROM/216/77.DAT` | 948532 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked fc67d902f8f0c05261c5daf913840c47c9974442ec112e59375b035a05383e30 -->
