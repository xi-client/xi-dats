# `Misc_02`

The generated tables below preserve the previous catalogue and census. The authored observations were checked against the December 11, 2026 data snapshot; reachability and reader tables have not been regenerated.

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `8` files, ids `33185..67629` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 8 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

This page groups eight files whose first byte is `0x02`, but they do not share one
layout. Five files are word-completion phrase dictionaries for the chat text input,
and three files are small containers whose payload is unverified.

The localized resource selector at `0x1025CC90` returns an entry from one of four
resource-id tables chosen by `0x1025CC20`; with index `24` it returns
`55545` for Japanese, `55665` for English, `55785` for German and `56205` for
French. The chat input's loader at `0x101BCE60` calls `0x1025CC90` with index
`24`, reads the whole file, and walks a chain of 76-byte group headers. Each header
names a phrase category and is followed by a payload of variable-length phrase
records. File `33185` uses the same group and record shapes for 38 English groups
followed by 38 Japanese groups, but no December lookup selects it and no listed
reader reads it. The catalogue marks the four language-selected files reachable by
the lookup and the other four files unknown.

All four localized files contain 42 groups and 2,685 phrase records each. File 33185 contains 76 groups and 3,734 phrase records. Walking every group and every record using the lengths below ends exactly at each payload boundary and file end.

The other three files (ids `67624`, `67625` and `67629`, each 3372 bytes) share
the prefix `02 00 00 00` and a different layout: a 32-bit block count (`2`), two
32-bit block byte lengths (`2976` and `384`), and then the two blocks. Only bytes 12
and 13 differ between the three files. No December reader is tied to these three
files, and the meaning of their block bytes is unverified.

## Layout

| Layout parameter | Bytes |
|---|---:|
| **header-size** | `76` |

```cpp
#pragma pack(push, 1)
struct PhraseGroupHeader {
    uint8_t recordType;        // +0x00: FS_ID type byte
    uint8_t language;          // +0x01: FS_ID language byte
    uint8_t groupId;           // +0x02: FS_ID id byte
    uint8_t wordId;            // +0x03: FS_ID wordId byte
    char name[32];             // +0x04: category display name, NUL-terminated
    char read[32];             // +0x24: category reading / secondary name, NUL-terminated
    int32_t wordCount;         // +0x44: phrase records in the payload
    int32_t payloadSize;       // +0x48: payload byte length
};
#pragma pack(pop)
```

The first group header starts at file offset 0. Its payload starts at offset 76 and
runs for `payloadSize` bytes; the next group header starts immediately after that
payload, and the chain repeats to the end of the file. A parser must bound both the
76-byte header and the payload by the file length.

Each payload is a sequence of `wordCount` phrase records. The record shape depends on
the group's `language`:

```c
// record header shared by both record shapes
struct PhraseRecordId {
    uint8_t recordType;    // +0: 2 or 4 in these files
    uint8_t language;      // +1: matches the group language
    uint8_t groupId;       // +2: group ordinal, from 1
    uint8_t wordId;        // +3: phrase ordinal, from 1
};

// language 1 or 4, recordType < 7 or recordType >= 19
struct PhraseRecordTwoStrings {
    struct PhraseRecordId id;  // +0
    uint8_t primaryLength;     // +4: byte count including the NUL terminator
    // primaryLength bytes of primary text (terminator included)
    uint8_t secondaryLength;   // next byte: byte count including the NUL terminator
    // secondaryLength bytes of secondary text (terminator included)
};
// language 1 or 4, recordType 7..18: the secondary length and text are absent.

// language 2 or 3 (all record types)
struct PhraseRecordOneString {
    struct PhraseRecordId id;  // +0
    uint8_t primaryLength;     // +4: byte count including the NUL terminator
    // primaryLength bytes of primary text (terminator included)
};
```

For the three binary files the top-level layout is:

```c
struct Misc02BlockContainer {
    uint32_t blockCount;       // +0x00: 2 in the three files
    uint32_t blockSize[2];     // +0x04: 2976 and 384
    // blockCount blocks follow, back to back
};
```

## Fields

### recordType

Byte at header offset 0, the type byte of the 4-byte record id. `0x101BCE60`
reads it: a group is accepted when its language matches the table's active language,
or when this byte is `1`. `0x101BC180` copies the four id bytes into the category
text between `0xFD` markers and passes them to the category entry. In the five
phrase files the first group header carries `2`; the Japanese groups inside file
`33185` carry `4`, while its English groups carry `2`. Census: constant `2` over
the 8 file prefixes.

### language

Byte at header offset 1, the language byte of the record id. `0x101BCE60` compares
it with the active language of the word-completion table and skips the group when
they differ and the type byte is not `1`. `0x101BC180` chooses the record parser from
the category's language: `1` and `4` use the two-string parser, other values use the
one-string parser. `0x101BBE00` treats language `4` specially by comparing the two
title strings and scanning the records. Census: small set (5 values), `0` ×3,
`1` ×1, `2` ×2, `3` ×1, `4` ×1.

### groupId

Byte at header offset 2, the id byte of the record id. `0x101BC180` copies it into
the category text and passes it to the category entry. Group headers in a file number
this byte from `1` within each type/language block. The listed readers do not use it
as an array index or a bound for reading. Census: small set (2 values), `0` ×3,
`1` ×5.

### wordId

Byte at header offset 3, the fourth byte of the record id. `0x101BC180` copies it
into the category text and passes it to the category entry. In every group of the
five phrase files it is `0`. Census: always zero, `0`.

### name

The 32-byte first title at offset `0x04`, NUL-terminated within the field. In the
Japanese and European files the title is enclosed in the Shift-JIS quote bytes
`0x81 0x79` and `0x81 0x7A`. `0x101BC180` measures it as a C string and stores it
with `read` in the category's entry through the string setter `0x101BDEB0`;
`0x101BBE00` reads it two bytes in (`name + 2`) for language `4` and compares it
case-folded with `read` over the length of `read` using `0x101C9F60`. Census: small
set (7 values) over the 8 file prefixes: the four distinct NUL-padded title strings listed
in the ## Census block plus the three 32-byte prefixes of the binary files.

### read

The 32-byte second title at offset `0x24`, NUL-terminated within the field.
`0x101BC180` measures it as a C string and stores it with `name` in the category's
entry through `0x101BDEB0`. For language `4`, `0x101BBE00` compares it case-folded
with `name + 2` over its own length to decide whether the group has one or two name
variants. Census: small set (5 values): `"Greetings" (NUL-padded)` ×2,
`"Salutations" (NUL-padded)` ×1, the German byte string ×1, the Japanese katakana
byte string ×1, and the three binary-file prefixes ×3.

### wordCount

The 32-bit signed count at offset `0x44` of phrase records in the payload.
`0x101BCE60` copies the header but does not branch on this field. `0x101BC180`
passes it to `0x101BBE00`; for languages other than `4`, `0x101BBE00` returns it as
the entry count, while for language `4` it iterates this many records and counts one
or two entries per record. `0x101BC180` also reads it directly when request mode is
`1`. Census: small set (3 values), `8` ×3, `19 (0x13)` ×1, `20 (0x14)` ×4.

### payloadSize

The 32-bit signed byte length at offset `0x48` of the payload following the 76-byte
header. `0x101BCE60` reads it to reserve and copy the payload bytes into its pool
and to advance to the next group header by `76 + payloadSize`. `0x101BC180` and its
callees use it as the payload length bound. The reader match table reports `none`
because `0x101BCE60` reads its stack copy of the header rather than the original
buffer. Census: small set (6 values), `9` ×3, `344 (0x158)` ×1, `360 (0x168)` ×1,
`363 (0x16B)` ×1, `421 (0x1A5)` ×1, `708 (0x2C4)` ×1.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`8` of `8` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `PhraseGroupHeader` | once at file offset 0 | 8 | 8 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `recordType` | `uint8_t` | +0x00 | constant | `2` |
| `language` | `uint8_t` | +0x01 | small set (5 values) | `0` ×3, `1` ×1, `2` ×2, `3` ×1, `4` ×1 |
| `groupId` | `uint8_t` | +0x02 | small set (2 values) | `0` ×3, `1` ×5 |
| `wordId` | `uint8_t` | +0x03 | always zero | `0` |
| `name` | `char[32]` | +0x04 | small set (7 values) | `81794265677285DB85BE756E67817A0000000000000000000000000000000000` ×1, `81794772656574696E6773817A00000000000000000000000000000000000000` ×2, `817953616C75746174696F6E73817A0000000000000000000000000000000000` ×1, `817982A082A282B382C2817A0000000000000000000000000000000000000000` ×1, `A00B000080010000A4603F0103000000000001007C01FFFF320133015E000000` ×1, `A00B000080010000BA503F0103000000000001007C01FFFF320133015E000000` ×1, `A00B000080010000BBA03F0103000000000001007C01FFFF320133015E000000` ×1 |
| `read` | `char[32]` | +0x24 | small set (5 values) | `"Greetings" (NUL-padded)` ×2, `"Salutations" (NUL-padded)` ×1, `0000000001000000020000000300000004000000050000000600000007000000` ×3, `4265677285DB85BE756E67000000000000000000000000000000000000000000` ×1, `8341834383548363000000000000000000000000000000000000000000000000` ×1 |
| `wordCount` | `int32_t` | +0x44 | small set (3 values) | `8` ×3, `19 (0x13)` ×1, `20 (0x14)` ×4 |
| `payloadSize` | `int32_t` | +0x48 | small set (6 values) | `9` ×3, `344 (0x158)` ×1, `360 (0x168)` ×1, `363 (0x16B)` ×1, `421 (0x1A5)` ×1, `708 (0x2C4)` ×1 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `recordType` | `PhraseGroupHeader` | offset 0: not matched (every plain register read would match) |
| `language` | `PhraseGroupHeader` | `0x101BBC90` (+0x1 at 0x101BBCAE); `0x101BBE00` (+0x1 at 0x101BBE06); `0x101BBEF0` (+0x1 at 0x101BBF2E); `0x101BC090` (+0x1 at 0x101BC0C3); `0x101BC180` (+0x1 at 0x101BC1DF) |
| `groupId` | `PhraseGroupHeader` | `0x101BBEF0` (+0x2 at 0x101BBF35); `0x101BC090` (+0x2 at 0x101BC0CA) |
| `wordId` | `PhraseGroupHeader` | `0x101BBEF0` (+0x3 at 0x101BBF3D); `0x101BC090` (+0x3 at 0x101BC0D2) |
| `name` | `PhraseGroupHeader` | `0x101BBE00` (+0x4 at 0x101BBE6E); `0x101BC090` (+0x4 at 0x101BC128, 0x101BC13A); `0x101BC180` (+0x4 at 0x101BC339, 0x101BC35B, 0x101BC36B) |
| `read` | `PhraseGroupHeader` | `0x101BC180` (+0x24 at 0x101BC27B, 0x101BC29F, 0x101BC2AD) |
| `wordCount` | `PhraseGroupHeader` | `0x101BBE00` (+0x44 at 0x101BBE16, 0x101BBE54); `0x101BC180` (+0x44 at 0x101BC19E) |
| `payloadSize` | `PhraseGroupHeader` | none |

Readers decoded: `0x101BBC90`, `0x101BBE00`, `0x101BBEF0`, `0x101BC090`, `0x101BC180`, `0x101BCE60`, `0x1025CC20`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x101BCE60` at 0x101BCF2E, 0x101BCFA9, 0x101BCFB0.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The phrase files are not encrypted, compressed, or byte-swapped. Read the whole
file, then start at offset 0. While the offset is below the file length, treat the
next 76 bytes as a group header and the next `payloadSize` bytes as its payload; the
next header begins at `offset + 76 + payloadSize`. Reject a header or payload that
runs past the file end. A group is used when `language` equals the active language
(Japanese `1`, English `2`, German `3`, French `4`) or `recordType` is `1`.

Inside a kept payload, walk `wordCount` records. Every record starts with the
four-byte id (`recordType`, `language`, `groupId`, `wordId`) and a one-byte
`primaryLength` that includes the trailing NUL byte, followed by that many bytes of
primary text. For languages `1` and `4`, when `recordType` is below `7` or at least
`19`, the record continues with a one-byte `secondaryLength` (including NUL) and
that many bytes of secondary text; record types `7` through `18` in those groups
contain only the primary string. For languages `2` and `3`, every record contains
only the primary string.

The client resolves a leading `@` byte in a primary string through `0x101BBC90`:
`@A<hex>` and `@J<hex>` and `@M<hex>` fetch menu text from tables `20`/`21`,
`18` and `19`, `@C<hex>` fetches event text and `@Y<hex>` fetches an ability
command name; any other kind or a missing lookup leaves the original string. The
stored text length drops the terminating NUL (`primaryLength - 1`) for resolved or
ordinary records, while record types `7` through `18` keep the raw length. String
bytes are passed through as Shift-JIS-style byte strings; the 8-bit German and
French text uses two-byte sequences beginning with `0x85` (for example `0x85 0xDB`
in the German name), and no Unicode conversion is performed by these readers.

For the three binary files, read the leading 32-bit block count, then that many
32-bit block byte lengths, then the blocks back to back. The three files here have
count `2`, lengths `2976` and `384`, no bytes after the second block, and differ
only in bytes 12 and 13. Their block grammar and purpose are unverified.

The sample reads `ROM/168/25.DAT` (English, language `2`), walks all group headers,
and parses the one-string records of each payload.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;
using System.IO;

static List<(string Name, int Records)> ReadPhraseGroups(string path)
{
    var data = File.ReadAllBytes(path);
    var groups = new List<(string, int)>();
    int offset = 0;
    while (offset < data.Length)
    {
        if (data.Length - offset < 0x4C)
            throw new InvalidDataException("truncated group header");
        int language = data[offset + 1];
        int end = offset + 4;
        while (end < offset + 0x24 && data[end] != 0) end++;
        string name = System.Text.Encoding.Latin1.GetString(data, offset + 4, end - (offset + 4));
        int wordCount = BinaryPrimitives.ReadInt32LittleEndian(data.AsSpan(offset + 0x44, 4));
        int payloadSize = BinaryPrimitives.ReadInt32LittleEndian(data.AsSpan(offset + 0x48, 4));
        int payload = offset + 0x4C;
        if (wordCount < 0 || payloadSize < 0 || payload > data.Length - payloadSize)
            throw new InvalidDataException("group payload exceeds file");
        int position = payload;
        for (int record = 0; record < wordCount; record++)
        {
            if (position + 5 > payload + payloadSize)
                throw new InvalidDataException("truncated phrase record");
            int recordType = data[position];
            int primaryLength = data[position + 4];
            position += 5 + primaryLength;
            if (language == 1 || language == 4)
            {
                if (recordType < 7 || recordType >= 19)
                {
                    if (position >= payload + payloadSize)
                        throw new InvalidDataException("missing secondary length");
                    int secondaryLength = data[position];
                    position += 1 + secondaryLength;
                }
            }
            if (position > payload + payloadSize)
                throw new InvalidDataException("phrase record exceeds payload");
        }
        if (position != payload + payloadSize)
            throw new InvalidDataException("phrase records do not cover payload");
        groups.Add((name, wordCount));
        offset = payload + payloadSize;
    }
    return groups;
}

Console.WriteLine(ReadPhraseGroups("ROM/168/25.DAT").Count); // 42
```

## Readers

- `0x1025CC20` selects one of the four resource-id tables from a case index and a
  language flag byte.
- `0x1025CC90` returns the resource id at the requested index from the selected
  language table; with index `24` it selects the phrase file for the active language.
- `0x101BCE60` reads resource `24`, walks the 76-byte group headers, accepts groups
  whose language matches the active language or whose type byte is `1`, copies the
  payloads into its pool, and calls `0x101BC180` for each accepted group.
- `0x101BC180` builds a category's entries: counts name variants, sets the category
  entry from the header titles and id, dispatches to the record parser for the group
  language, and sorts the entry pointers.
- `0x101BBE00` counts entries for a group: for language `4` it compares the two
  title strings case-folded and scans `wordCount` records counting one or two
  variants; other languages return `wordCount`.
- `0x101BBEF0` parses two-string phrase records for languages `1` and `4`, resolving
  inline `@` tokens and storing one or two entries per record.
- `0x101BC090` parses one-string phrase records for languages `2` and `3`, resolving
  inline `@` tokens when the record type is outside `7..18`.
- `0x101BBC90` resolves an inline `@` token from the menu text, event text or ability
  command tables, or returns the original string when no lookup matches.

<!-- xidats:generated:begin readers -->
- `0x1025CC20`
- `0x1025CC90`
- `0x101BCE60`
- `0x101BC180`
- `0x101BBE00`
- `0x101BBEF0`
- `0x101BC090`
- `0x101BBC90`
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 33185 | `ROM/76/23.DAT` | 68947 | unknown |
| 55545 | `ROM/168/24.DAT` | 58360 | unknown |
| 55665 | `ROM/168/25.DAT` | 36798 | unknown |
| 55785 | `ROM/176/96.DAT` | 37862 | unknown |
| 56205 | `ROM/178/35.DAT` | 51707 | unknown |
| 67624 | `ROM/286/101.DAT` | 3372 | unknown |
| 67625 | `ROM/288/36.DAT` | 3372 | unknown |
| 67629 | `ROM/288/40.DAT` | 3372 | unknown |
<!-- xidats:generated:end files -->

---

_Data observations rechecked against the December 11, 2026 snapshot. Client instruction evidence, where identified, uses the December 2026 image (34A63990)._
