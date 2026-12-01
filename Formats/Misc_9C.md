# `Misc_9C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `21` files, ids `6144..85901` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 10 / never-used 0 / unknown 11 / seen-unexplained 0` |
| **Readers** | `0x1008A7D0`<br>`0x1008A890`<br>`0x1008A8D0`<br>`0x10096250`<br>`0x10096220`<br>`0x10096410`<br>`0x100AE1E0`<br>`0x100AE2D0`<br>`0x100AE180`<br>`0x1025B4F0`<br>`0x1025B560` |
<!-- xidats:generated:end info -->

## Description

These files contain localized event-message text in the offset-table container also described under [Dialog](Dialog.md). The page name groups files whose first byte happens to be `0x9C`: that byte is the low byte of the payload length, not a separate format identifier. All 21 files have the same four-byte prefix and XOR-encoded variable-length tail.

For the Japanese resource table selected by September `0x1025B4F0`, entry `0x6B` holds `6120` at `0x1038ACB4`. During zone-resource loading, `0x1008A7D0` normally selects `6120 + zoneNumber` for zone numbers below `256`, reads the file, and calls `0x1008A890` to decode it. This selects the ten files in this page with ids `6144..6367`. An event-message override in the inclusive range `1000..1299` instead selects entry `0x6D` plus the override minus `1000`; its Japanese base is `68211` at `0x1038ACBC`. This can select files `68241`, `68242`, and `68243` with overrides `1030`, `1031`, and `1032`.

The event-message request path at `0x100AE1E0` can also select those three files with message-file numbers `2030..2032`. It uses the same Japanese base plus the message-file number minus `2000`; number `2607` selects file `68818`. These formulas establish selection paths, not observations that those requests occurred. The calls and language states that select the seven other files (`56047`, `56318`, `56422`, `56424`, `56501`, `56506`, and `85901`) remain **unverified**. Their binary layout and decoding were checked against every file, independently of load coverage.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct Misc9CHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit byte count
    uint8_t descrambleMarker;     // +0x03: 0x10 on disk, cleared after XOR
};
#pragma pack(pop)
// Variable tail at +0x04, after XOR decoding:
// uint32_t recordStartOffsets[firstOffset / 4]; // little-endian
// uint8_t recordBytes[fileBytes - 4 - firstOffset];
```

There is no fixed-size record struct. Let `B` be the file address plus `4`, and let `firstOffset` be the decoded little-endian word at `B`. The offset table occupies `firstOffset` bytes and has `firstOffset / 4` entries. Entry zero is both the first record's offset and the table byte length. Every table entry is relative to `B`, not to the file address or to the end of the table. Record `i` begins at `B + recordStartOffsets[i]`; the next offset bounds its stored byte span. The final span ends at the file length and retains any trailing zero bytes.

The generated census covers the fixed prefix. The variable table and record spans are exhaustively checked by the parser below; declaring them as repeated fixed-size records would incorrectly include text bytes in the table census.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2`, interpreted little-endian, give the number of bytes following the four-byte prefix. The equality `payloadByteCountLe = fileBytes - 4` holds in all 21 files. The leading `0x9C` therefore describes a length residue, not the record size or a type code. The census below contains 16 distinct three-byte patterns: `9C770A` and `9C930A` each occur in three files, `9C900A` occurs in two, and each remaining pattern occurs once.

The listed readers do not interpret these three prefix bytes as a length. `0x1008A7D0` obtains the byte count from the file service; `0x1008A890` uses that supplied count as its loop bound and reads only prefix byte `3`. `0x10096220` and `0x10096250` start at offset `4`. `0x100AE1E0` likewise obtains the size from the file service, and `0x100AE2D0` copies the whole buffer, including these bytes, using the completion byte count without interpreting this field. The parser uses this length relation as an input consistency check.

### descrambleMarker

The byte at offset `3` is `16 (0x10)` in all 21 files. September `0x1008A890` reads this byte at `0x1008A895`. Only value `0x10` enters its XOR loop: each byte from offset `4` to the supplied file length is XORed with `0x80`. It then calls the no-operation routine at `0x1008A8D0` and writes zero back to offset `3`. Other marker values leave the buffer unchanged. This is reversible byte obfuscation; it does not compress the data.

### recordStartOffsets

A variable-length array of little-endian 32-bit byte offsets in the decoded tail. `0x10096250` reads the first entry at file offset `4` and computes `(firstOffset - 4) >> 2`, the greatest valid record index. `0x10096220` rejects a negative signed 16-bit index or an index greater than that result, reads the requested entry at `file + 4 + 4 * index`, and returns `file + 4 + entry`. No per-record length or separate record count is stored.

Decoding every file yields `168,557` entries in total. Every first offset is a positive multiple of four, every offset is inside its file's decoded record area, and every successive offset is strictly greater than its predecessor. These are checks over the complete variable tail, in addition to the fixed-prefix census.

### recordBytes

The byte spans after the decoded offset table hold message text and inline control bytes. September `0x10096220` returns a pointer into this area; `0x10096410` supplies the current zone-message buffer to that lookup. The reader does not copy a fixed-size record and does not compute a record length. `0x1008A890` XOR-decodes these bytes together with the offset table.

Use successive offsets to separate stored records. Zero bytes can occur inside a stored span, so splitting the whole payload on zero bytes loses part of the record. Preserve the entire span, including control bytes. The last span also retains the file's trailing zero bytes; the lookup routine does not consult them to find a subsequent record. Interpretation of individual text-control opcodes is outside this container layout and is **unverified** here; the parser returns the decoded message byte streams without converting them to Unicode.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`21` of `21` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc9CHeader` | once at file offset 0 | 21 | 21 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (16 values) | `9C130F` ×1, `9C4410` ×1, `9C4E0E` ×1, `9C6313` ×1, `9C770A` ×3, `9C7910` ×1, `9C8C0E` ×1, `9C8D12` ×1, `9C900A` ×2, `9C930A` ×3, `9C970A` ×1, `9CA811` ×1, `9CB40C` ×1, `9CCA0B` ×1, `9CE70B` ×1, `9CFE0E` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | constant | `16 (0x10)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `Misc9CHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `Misc9CHeader` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A7D0`, `0x1008A890`, `0x1008A8D0`, `0x10096220`, `0x10096250`, `0x10096410`, `0x100AE180`, `0x100AE1E0`, `0x100AE2D0`, `0x1025B4F0`, `0x1025B560`. Block copies (a field may move without a displacement read): `0x100AE2D0` at 0x100AE319, 0x100AE321.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the four-byte prefix unchanged. When byte `3` is `0x10`, XOR every remaining byte with `0x80` and clear that marker in memory, matching `0x1008A890`. Read `firstOffset` from decoded offset `4`, then read exactly `firstOffset / 4` little-endian offset entries. For each entry, add `4` to obtain the absolute file position. Use the next position as the end, or the file length for the final span.

This C# program parses a real file such as `ROM3/1/62.DAT`. It checks the complete table before exposing records and prints the record count. Its checks confirm that the payload byte count matches the file, the offset table length is valid, and the record offsets increase and stay inside the record area. The byte spans remain owned by the decoded byte array through `ReadOnlyMemory<byte>`.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static uint ReadU32(byte[] bytes, int offset) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(offset, 4));

static List<ReadOnlyMemory<byte>> ReadMisc9C(string path)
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

Console.WriteLine(ReadMisc9C(args[0]).Count);
```

For `ROM3/1/62.DAT`, the file is `772,768` bytes, the prefix's payload count is `772,764`, and the decoded first offset is `35,396`. There are `8,849` offsets; the first record starts at absolute file offset `35,400`. The code above was exercised over all 21 files, yielding `168,557` records with no size or offset validation failures.

## Readers

- `0x1008A7D0` selects a localized zone-message resource or event override, reads the complete file, and calls the descrambler.
- `0x1008A890` checks the marker, XORs bytes after the prefix, and clears the marker.
- `0x1008A8D0` returns without accessing the decoded buffer.
- `0x10096250` derives the greatest record index from the first decoded offset; a null buffer returns `-1`.
- `0x10096220` checks a signed 16-bit record index and resolves it through the decoded offset table.
- `0x10096410` routes a message index through the current localized zone-message buffer.
- `0x100AE1E0` maps an event-message file number to a localized resource and reuses the zone buffer or queues a file read.
- `0x100AE2D0` copies a completed event-message file into an allocated buffer without decoding its fields.
- `0x100AE180` waits for that read and descrambles a newly read buffer; an already cached buffer is reused.
- `0x1025B4F0` selects the language's resource-id table.
- `0x1025B560` selects that table and reads its requested resource-id entry.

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
| 6144 | `ROM3/1/62.DAT` | 772768 | mapped |
| 6159 | `ROM3/1/77.DAT` | 693152 | mapped |
| 6160 | `ROM3/1/78.DAT` | 693152 | mapped |
| 6161 | `ROM3/1/79.DAT` | 693152 | mapped |
| 6206 | `ROM/22/23.DAT` | 694176 | mapped |
| 6215 | `ROM/22/32.DAT` | 832672 | mapped |
| 6335 | `ROM/23/24.DAT` | 780192 | mapped |
| 6341 | `ROM/23/30.DAT` | 692384 | mapped |
| 6348 | `ROM/23/37.DAT` | 692384 | mapped |
| 6367 | `ROM2/13/91.DAT` | 988064 | mapped |
| 56047 | `ROM/167/54.DAT` | 1215904 | unknown |
| 56318 | `ROM/178/96.DAT` | 953504 | unknown |
| 56422 | `ROM/179/72.DAT` | 1079712 | unknown |
| 56424 | `ROM/179/74.DAT` | 982688 | unknown |
| 56501 | `ROM/180/23.DAT` | 1066144 | unknown |
| 56506 | `ROM/180/28.DAT` | 937632 | unknown |
| 68241 | `ROM/373/42.DAT` | 685984 | unknown |
| 68242 | `ROM/373/43.DAT` | 685984 | unknown |
| 68243 | `ROM/376/32.DAT` | 685984 | unknown |
| 68818 | `ROM/224/120.DAT` | 1157280 | unknown |
| 85901 | `ROM9/6/7.DAT` | 1270688 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked d6ab6b431b6281af4cf086f3f169f474e41bcb80860ddbcdd72d1a1e41b1c013 -->
