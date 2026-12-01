# `Misc_AC`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `16` files, ids `6173..86191` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 4 / mapped 6 / never-used 0 / unknown 6 / seen-unexplained 0` |
| **Readers** | `0x1008A7D0`<br>`0x1008A890`<br>`0x1008A8D0`<br>`0x10096250`<br>`0x10096220`<br>`0x10096410`<br>`0x100AE1E0`<br>`0x100AE2D0`<br>`0x100AE180`<br>`0x1025B4F0`<br>`0x1025B560` |
<!-- xidats:generated:end info -->

## Description

These 16 files use the four-byte prefix and offset-table container also described under [Dialog](Dialog.md). The page name groups files whose first four bytes begin with `0xAC`; that byte is the low byte of the three-byte payload count, not a separate type code. All 16 files have the same container and hold localized message text: six are Japanese, four are German, and six are French.

September `0x1008A7D0` selects the six Japanese files through the Japanese resource table. Zone numbers below 256 use entry `0x6B`, which holds `6120`; the files for zone numbers 53, 123, 182, 202, and 250 are `6173`, `6243`, `6302`, `6322`, and `6370`. Zone number 266 uses entry `0x6E`, which holds `85291`, and selects `85301`. The event-message request at `0x100AE1E0` selects the German files `68812` and `85897` through the German entries `0x6C` (`68811`) and `0x6D` (`85891`) for message numbers 1001 and 2006, and the French files `69111` and `86191` through the French entries `0x6C` (`69111`) and `0x6D` (`86191`) for message numbers 1000 and 2000. These formulas describe possible selections, not observed loads.

The selector for the remaining six files (`55883`, `56115`, `56316`, `56352`, `56467`, and `56502`) is unverified. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The binary layout and decoding were checked against every file independently of load coverage.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct MiscAcFileHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;      // +0x03: 0x10 in the stored files
};
#pragma pack(pop)
// Variable tail at +0x04, after decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

There is no fixed-size record struct. Let `B` be the file address plus `4`, and let `firstOffset` be the decoded little-endian word at `B`. The offset table occupies `firstOffset` bytes and has `firstOffset / 4` entries. Entry zero is both the first record's offset and the table byte length. Every table entry is relative to `B`, not to the file address or to the end of the table. Record `i` begins at `B + recordStartOffsets[i]`; the next offset bounds its stored byte span. The final span ends at the file length. The generated census covers the fixed prefix; the variable table and record spans are checked by the parser below.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, interpreted little-endian, give the number of bytes after the four-byte prefix. This value equals the file length minus four in all 16 files. The leading `0xAC` is therefore a length residue, not a record size or a type code. The listed readers do not interpret these three bytes as a length: `0x1008A7D0` and `0x100AE1E0` obtain the length from the file manager, `0x1008A890` uses the supplied length as its loop bound, and `0x100AE2D0` copies the complete buffer using the read-completion length. The record accessors start at offset 4.

### descrambleMarker

The byte at offset `3` is `0x10` in all 16 files. September `0x1008A890` reads this byte; when it is `0x10`, the function XORs every byte from offset `4` through the supplied file length with `0x80`, calls `0x1008A8D0`, and writes zero back to offset `3`. Other marker values leave the buffer unchanged. This is reversible byte obfuscation; it does not compress the data.

### recordStartOffsets

A variable-length array of little-endian 32-bit byte offsets in the decoded tail, starting at offset `4`. The first entry gives the byte length of the table, so the entry count is that value divided by four. September `0x10096250` reads the first entry and returns `(firstOffset - 4) >> 2`, the greatest valid record index; a null buffer returns `-1`. `0x10096220` rejects a negative signed 16-bit index or an index greater than that result, reads the requested entry at `buffer + 4 + 4 * index`, and returns `buffer + 4 + entry`. No per-record length or separate record count is stored. Across the 16 files, every first offset is a positive multiple of four, every entry lies inside its file, and every successive entry is strictly greater than its predecessor.

### recordBytes

The byte spans after the decoded offset table hold localized message text and inline control bytes. September `0x10096220` returns a pointer into this area; `0x10096410` supplies the current localized message buffer at `0x10487E84` to that accessor; and `0x1008A890` decodes these bytes together with the offset table. The client hands the record pointer to the requesting text path, whose interpretation of the control bytes is outside this container. Use successive offsets to separate stored records; zero bytes can occur inside a span.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`16` of `16` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `MiscAcFileHeader` | once at file offset 0 | 16 | 16 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (16 values) | `AC000C` ×1, `AC250E` ×1, `AC280F` ×1, `AC310E` ×1, `AC3D0E` ×1, `AC4310` ×1, `AC5616` ×1, `AC5D13` ×1, `AC7A0B` ×1, `AC8311` ×1, `ACA311` ×1, `ACB016` ×1, `ACC20E` ×1, `ACEA0E` ×1, `ACF20A` ×1, `ACFA0D` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `MiscAcFileHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `MiscAcFileHeader` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A7D0`, `0x1008A890`, `0x1008A8D0`, `0x10096220`, `0x10096250`, `0x10096410`, `0x100AE180`, `0x100AE1E0`, `0x100AE2D0`, `0x1025B4F0`, `0x1025B560`. Block copies (a field may move without a displacement read): `0x100AE2D0` at 0x100AE319, 0x100AE321.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Keep the four-byte prefix unchanged. When byte `3` is `0x10`, XOR every remaining byte with `0x80` and clear that marker in memory, matching `0x1008A890`. Read `firstOffset` from decoded offset `4`, then read exactly `firstOffset / 4` little-endian offset entries. For each entry, add `4` to obtain the absolute file position. Use the next position as the end, or the file length for the final span.

This C# program parses a real file such as `ROM4/0/92.DAT`. It checks the complete table before exposing records, and returns each record as a byte span without assigning meaning to its contents:

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadMiscAc(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    int payloadBytes = bytes[0] | (bytes[1] << 8) | (bytes[2] << 16);
    if (payloadBytes != bytes.Length - 4)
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

    int count = checked((int)(tableBytes / 4));
    var starts = new int[count + 1];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(bytes, 4 + index * 4);
        if (relative < tableBytes || relative >= payloadBytes)
            throw new InvalidDataException("record offset outside record area");
        starts[index] = checked(4 + (int)relative);
        if (index > 0 && starts[index] <= starts[index - 1])
            throw new InvalidDataException("record offsets are not increasing");
    }
    starts[count] = bytes.Length;

    var records = new List<ReadOnlyMemory<byte>>(count);
    for (int index = 0; index < count; ++index)
        records.Add(bytes.AsMemory(starts[index], starts[index + 1] - starts[index]));
    return records;
}

Console.WriteLine(ReadMiscAc(args[0]).Count);
```

For `ROM4/0/92.DAT` the file is `927,152` bytes, the prefix declares `927,148` payload bytes, and the decoded first offset is `48,044`. There are `12,011` offsets; the first record starts at absolute file offset `48,048`. The same code was exercised over all 16 files, returning `145,726` records with record spans of `3` to `1,470` bytes and no size or ordering failure.

## Readers

- `0x1008A7D0` maps a zone number, or an event override in the range 1000 to 1299, to a localized resource id, reads the complete file, passes it to the descrambler, and stores the selected id.
- `0x1008A890` checks the marker at offset 3, XORs the bytes after the prefix with `0x80` when it is `0x10`, calls `0x1008A8D0`, and clears the marker.
- `0x1008A8D0` returns without accessing the buffer.
- `0x10096250` derives the greatest valid record index from the first decoded offset; a null buffer returns `-1`.
- `0x10096220` checks a signed 16-bit record index and resolves it through the decoded offset table.
- `0x10096410` supplies the current localized message buffer to the record lookup.
- `0x100AE1E0` maps an event-message number to a localized resource and either reuses the current buffer or queues a file read.
- `0x100AE2D0` copies a completed event-message file into an allocated buffer without decoding its fields.
- `0x100AE180` waits for that read and descrambles a newly read buffer; an already cached buffer is reused.
- `0x1025B4F0` selects the active language's resource-id table.
- `0x1025B560` reads the requested resource-id entry from that table.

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
| 6173 | `ROM4/0/92.DAT` | 927152 | mapped |
| 6243 | `ROM2/13/54.DAT` | 916144 | mapped |
| 6302 | `ROM/22/119.DAT` | 752304 | mapped |
| 6322 | `ROM2/13/81.DAT` | 717488 | mapped |
| 6370 | `ROM2/13/92.DAT` | 930224 | mapped |
| 55883 | `ROM/177/14.DAT` | 1156016 | unknown |
| 56115 | `ROM/178/10.DAT` | 1487024 | unknown |
| 56316 | `ROM/178/94.DAT` | 967344 | unknown |
| 56352 | `ROM/179/2.DAT` | 977584 | unknown |
| 56467 | `ROM/179/117.DAT` | 993456 | unknown |
| 56502 | `ROM/180/24.DAT` | 1065904 | unknown |
| 68812 | `ROM/216/68.DAT` | 1147824 | fixed |
| 69111 | `ROM/214/66.DAT` | 933296 | fixed |
| 85301 | `ROM9/5/87.DAT` | 786608 | mapped |
| 85897 | `ROM9/6/3.DAT` | 1269168 | fixed |
| 86191 | `ROM9/6/21.DAT` | 1463984 | fixed |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 78cdf1db9429ed497c0700d5688511fd16a146fd5521cc02cccf97c11a4e5ccb -->
