# `Misc_20`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `20` files, ids `6150..86203` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 2 / mapped 8 / never-used 0 / unknown 10 / seen-unexplained 0` |
| **Readers** | `0x1008A7D0`<br>`0x1008A890`<br>`0x1008A8D0`<br>`0x10096250`<br>`0x10096220`<br>`0x10096410`<br>`0x100AE1E0`<br>`0x100AE2D0`<br>`0x100AE180`<br>`0x1025B4F0`<br>`0x1025B560` |
<!-- xidats:generated:end info -->

## Description

These 20 files use a four-byte header and a decoded offset-table container. The first byte, 0x20, is the low byte of the three-byte payload length; it is not a separate type field. September 0x1008A890 transforms the tail, and 0x10096250 and 0x10096220 use its offset table to find variable-length records. The contents of those records have not been semantically identified.

The localized loader at 0x1008A7D0 selects a resource id from the active language table. In the Japanese table, entry 0x6B is 6120; zone numbers below 256 add directly to that base. This formula selects ids 6150, 6223, 6244, 6257, 6274, 6313, and 6350 for zone numbers 30, 103, 124, 137, 154, 193, and 230. For zone number 265, entry 0x6E has Japanese base 85291, so the same loader formula selects file 85300. The event-message request at 0x100AE1E0 can also select 85300 from message number 265.

For the French table, entry 0x6D has base 86191. The override branch in 0x1008A7D0 selects files 86201 and 86203 for override values 1010 and 1012; 0x100AE1E0 reaches those same ids for event-message numbers 2010 and 2012. These formulas describe possible resource selections, not observed loads. The selector for ids 55938, 55951, 56099, 56341, 56353, 56449, 56458, 56460, 56509, and 56511 is unverified. The catalogue marks none of these files as seen loaded; that does not show they are never loaded.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | 4 |

```cpp
#pragma pack(push, 1)
struct Misc20FileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 in the stored files
};
#pragma pack(pop)
// Variable tail, after decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // starts at +0x04
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

Let B be file offset 4. After decoding, the first uint32_t at B is both the byte length of the offset table and the first record's relative offset. The table therefore contains firstOffset / 4 entries. Each entry is relative to B, so record i begins at B + recordStartOffsets[i]; the next entry ends its byte span, and the final span ends at EOF. The table and record bytes are variable-length data, not fixed-size records.

## Fields

### payloadByteCountLe

This three-byte little-endian unsigned value counts the bytes after the four-byte prefix; it equals file length minus four in all 20 files. The leading 0x20 is the low byte of this count and does not identify record content. The client routines listed here do not interpret these three bytes as the file size: 0x1008A7D0 and 0x100AE1E0 obtain the length from the file manager, 0x1008A890 uses that supplied length as its loop bound, and 0x100AE2D0 copies the complete buffer using the read-completion length. The record accessors start at offset 4.

### descrambleMarker

The byte at offset 3 is 0x10 in every file. September 0x1008A890 reads this byte; when it is 0x10, the function XORs each byte from offset 4 through the supplied file length with 0x80, calls 0x1008A8D0, and clears the marker. Other marker values skip this transform. The XOR applies to the offset table and record data.

### recordStartOffsets

This variable-length array consists of little-endian 32-bit offsets starting at file offset 4, after the XOR step. Its first value gives the table byte length, so the entry count is that value divided by four. September 0x10096250 reads the first entry and returns (firstOffset - 4) >> 2, the greatest valid index. 0x10096220 rejects a negative signed 16-bit index or one above that limit, reads the selected entry, and returns B + entry. The twenty files contain 190005 entries; table sizes range from 28788 to 67764 bytes.

### recordBytes

The byte ranges between successive offsets are the stored records. 0x10096220 returns a pointer to the selected record, and 0x10096410 routes the current localized message buffer through that accessor. 0x1008A890 decodes these bytes with the offset table. Record boundaries are fully described by the offsets, but the meaning of individual record bytes is unverified. Across all 20 files, record spans are 2 to 1479 bytes.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`20` of `20` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc20FileHeader` | once at file offset 0 | 20 | 20 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | widely variable | 19 distinct; element values 1 .. 217 (0xD9); most common `20350E` ×2, `20010C` ×1, `20020B` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc20FileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc20FileHeader` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A7D0`, `0x1008A890`, `0x1008A8D0`, `0x10096220`, `0x10096250`, `0x10096410`, `0x100AE180`, `0x100AE1E0`, `0x100AE2D0`, `0x1025B4F0`, `0x1025B560`. Block copies (a field may move without a displacement read): `0x100AE2D0` at 0x100AE319, 0x100AE321.
<!-- xidats:generated:end census -->

## Reading / Unpacking

On disk, keep bytes 0..3 intact. If byte 3 is 0x10, XOR bytes 4..EOF with 0x80; then clear byte 3. Decode the first word at offset 4 as the table byte length. Read that many bytes as little-endian 32-bit offsets, each relative to offset 4. Use the next offset as each record's end and EOF for the final record.

This parser reads ROM3/1/68.DAT. It validates the prefix, decodes the table, and returns each record as a byte span without assigning meaning to its contents.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> DecodeMisc20(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or offset table");

    uint payloadBytes = checked((uint)(bytes.Length - 4));
    uint declaredBytes = (uint)(bytes[0] | (bytes[1] << 8) | (bytes[2] << 16));
    if (declaredBytes != payloadBytes)
        throw new InvalidDataException("payload byte count does not match file");

    if (bytes[3] == 0x10)
    {
        for (int offset = 4; offset < bytes.Length; ++offset)
            bytes[offset] ^= 0x80;
        bytes[3] = 0;
    }
    else if (bytes[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(bytes, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes >= payloadBytes)
        throw new InvalidDataException("invalid offset table length");

    int recordCount = checked((int)(tableBytes / 4));
    var records = new List<ReadOnlyMemory<byte>>(recordCount);
    for (int index = 0; index < recordCount; ++index)
    {
        uint start = ReadU32(bytes, 4 + index * 4);
        uint end = index + 1 < recordCount
            ? ReadU32(bytes, 4 + (index + 1) * 4)
            : payloadBytes;
        if (index == 0 && start != tableBytes)
            throw new InvalidDataException("first record does not follow the table");
        if (start < tableBytes || start >= payloadBytes ||
            end <= start || end > payloadBytes)
            throw new InvalidDataException("record offset outside file or out of order");

        int fileStart = checked(4 + (int)start);
        int fileEnd = checked(4 + (int)end);
        records.Add(bytes.AsMemory(fileStart, fileEnd - fileStart));
    }
    return records;
}

Console.WriteLine(DecodeMisc20("ROM3/1/68.DAT").Count); // 7830
```

The parser returns all 7830 records from that file. The full audit read all 20 files, checked every table entry and record span, and counted 190005 records with spans from 2 through 1479 bytes.

## Readers

- 0x1008A7D0 chooses a localized resource id, obtains the file size, reads the complete file, and calls the descrambler.
- 0x1008A890 checks the marker, XORs the tail when it is 0x10, calls 0x1008A8D0, and clears the marker.
- 0x1008A8D0 is called after the transform and returns without accessing the buffer.
- 0x10096250 derives the greatest valid record index from the first table word.
- 0x10096220 checks the signed record index and returns the address selected by the offset table.
- 0x10096410 supplies the current localized message buffer to the indexed record accessor.
- 0x100AE1E0 maps an event-message number to a localized resource, reuses a matching buffer, or queues a file read.
- 0x100AE2D0 copies a completed event-message read into its allocated buffer.
- 0x100AE180 waits for the read and descrambles a newly loaded buffer.
- 0x1025B4F0 selects the active language's resource-id table.
- 0x1025B560 reads the requested resource id from that table.

<!-- xidats:generated:begin readers -->
- `0x1008A7D0`
- `0x1008A890`
- `0x1008A8D0`
- `0x10096250`
- `0x10096220`
- `0x10096410`
- `0x100AE1E0`
- `0x100AE2D0`
- `0x100AE180`
- `0x1025B4F0`
- `0x1025B560`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6150 | `ROM3/1/68.DAT` | 721444 | mapped |
| 6223 | `ROM/22/40.DAT` | 947748 | mapped |
| 6244 | `ROM2/13/55.DAT` | 866852 | mapped |
| 6257 | `ROM/22/74.DAT` | 805412 | mapped |
| 6274 | `ROM2/13/62.DAT` | 704548 | mapped |
| 6313 | `ROM/23/2.DAT` | 875556 | mapped |
| 6350 | `ROM/23/39.DAT` | 1508132 | mapped |
| 55938 | `ROM/177/69.DAT` | 1159460 | unknown |
| 55951 | `ROM/177/82.DAT` | 1157156 | unknown |
| 56099 | `ROM/167/91.DAT` | 1985060 | unknown |
| 56341 | `ROM/178/119.DAT` | 962340 | unknown |
| 56353 | `ROM/179/3.DAT` | 1035556 | unknown |
| 56449 | `ROM/179/99.DAT` | 1091108 | unknown |
| 56458 | `ROM/179/108.DAT` | 1151524 | unknown |
| 56460 | `ROM/179/110.DAT` | 1104164 | unknown |
| 56509 | `ROM/180/31.DAT` | 931108 | unknown |
| 56511 | `ROM/180/33.DAT` | 931108 | unknown |
| 85300 | `ROM9/5/86.DAT` | 786724 | mapped |
| 86201 | `ROM9/6/31.DAT` | 1050916 | fixed |
| 86203 | `ROM9/6/33.DAT` | 1027876 | fixed |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 33ea1bb52f174a4de701746c64fdae813d46a01385d1bdd4712d275aeeaaa42f -->
