# `Misc_44`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `9` files, ids `5813..69116` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 9 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

> The generated catalogue blocks record an earlier inventory. The measurements below use the December 11 DAT snapshot. File IDs identify the measured set even when the first byte has changed.

## Description

This page is the catalogue's bucket for ten otherwise unclassified DAT files whose first byte is `0x44`. That byte does not identify one format here. Nine files share an offset-record-table container; the tenth, file `5813` (`ROM/19/62.DAT`), is a plain-text FAQ script data set whose first byte is the letter `D` (`0x44`). The two shapes are described separately below.

In the nine container files, a four-byte prefix is followed by an offset table and variable-length record bytes. The loaders at `0x1008A8C0` and `0x10095620` read such a DAT buffer and `0x1008A980` decodes it. The catalogue records fixed lookup entries for two of them: `68532` and `68533` are selected by the English event-message override entries `1021` and `1022`. Those two files are byte-identical. No loader path is established for the other seven container files.

The helpdesk FAQ browser creates its parser with DAT file number `5813` at `0x10112E10`; its read routines at `0x10112E60` and `0x10112EF0` fetch the resource, and `0x1010CBD0` chooses the text line parser when the buffer does not begin with the `#FDtBIN1` binary signature. The text format is described under Reading / Unpacking. No load of these ten files was observed in the recorded client runs; the fixed lookup entries are formula routes, not observed loads.

## December offset checks

In the December client, `0x1008A980` tests byte 3 for `0x10`, then XORs the tail with `0x80` using the supplied buffer length. The low 24 bits match the tail length in every row below. The decoder does not use them as its loop bound. The first decoded little-endian word is four times the entry count. Despite its source name, `GetRecordCount` at `0x10096340` returns the **last index**. The signed 16-bit lookup at `0x10096310` adds the selected offset to file position 4.

Every start lies after the table and before EOF, or exactly at the table end. Drops count adjacent decreases. Repeats count entries beyond the first occurrence of each offset. Keep index order for lookup. For a physical span, use the next greater distinct start or EOF as an upper bound. The reader supplies no record length.

| DAT | Snapshot path | File bytes | Tail bytes | Entries | Last index | Drops | Repeats |
|---:|---|---:|---:|---:|---:|---:|---:|
| 55970 | ROM/167/3.DAT | 1595464 | 1595460 | 12799 | 12798 | 0 | 0 |
| 56025 | ROM/177/110.DAT | 1347656 | 1347652 | 10514 | 10513 | 0 | 0 |
| 56042 | ROM/177/117.DAT | 1393224 | 1393220 | 11213 | 11212 | 0 | 0 |
| 56329 | ROM/178/107.DAT | 964424 | 964420 | 7545 | 7544 | 0 | 0 |
| 56496 | ROM/180/18.DAT | 964936 | 964932 | 7676 | 7675 | 0 | 0 |
| 56524 | ROM/180/46.DAT | 1301832 | 1301828 | 10221 | 10220 | 2 | 0 |
| 68532 | ROM/363/105.DAT | 821576 | 821572 | 7254 | 7253 | 0 | 0 |
| 68533 | ROM/363/106.DAT | 821576 | 821572 | 7254 | 7253 | 0 | 0 |
| 69116 | ROM/216/78.DAT | 937032 | 937028 | 7251 | 7250 | 0 | 0 |

Source cross-check at `ffximain` commit `121b315eff` against image `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145` in `src/engine/text/strings/CXiOffsetRecordTableHeader.cpp`, `src/util/container/CXiOffsetRecordTable.cpp`, `src/dat/io/LocalizedDatFileBuffer.cpp` and `src/game/event/session/EventMessageFileRequests.cpp`.

## Layout

| Layout parameter | Bytes |
|---|---|
| **header-size** | `4` |

```cpp
#pragma pack(push, 1)
struct OffsetRecordTableHeader {
    uint8_t payloadByteCountLe[3]; // +0x00: little-endian 24-bit payload byte count in the nine container files; ASCII "DEF" in file 5813
    uint8_t descrambleMarker;     // +0x03: 0x10 in the nine container files (cleared in memory after XOR); 0x20 in file 5813
};
#pragma pack(pop)
// Variable tail of the nine container files at +0x04, after XOR decoding:
// uint32_t recordOffsets[firstOffset / 4]; // little-endian, relative to file offset 4
// uint8_t recordBytes[payloadByteCountLe - firstOffset];
```

The struct documents the four-byte prefix that occupies offsets `0..3` in all ten files. File 5813 is not a container: its bytes are lines of text (see Reading / Unpacking), and its first four bytes are ASCII `DEF ` (`44 45 46 20`). The container tail has no fixed record struct; its offset table and record spans are variable-length and are described in Reading / Unpacking. The generated census covers the fixed prefix over every file. The catalogue records file `5813` as a fixed lookup tied to `0x10112E10`.

## Fields

### payloadByteCountLe

The three bytes at offsets `0..2` hold, in the nine container files, an unsigned little-endian 24-bit count of the bytes after the four-byte prefix; that count equals the file length minus four in all nine container files. In file 5813 these offsets are the ASCII bytes `DEF` (`44 45 46`), so the generated census lists that value alongside the nine container prefixes. The census classifies the field as a small set of `9` distinct values: `444215` ×1, `444546` ×1, `444C0E` ×1, `445818` ×1, `44890C` ×2, `449014` ×1, `44B70E` ×1, `44B90E` ×1, `44DD13` ×1.

The listed readers do not read these three bytes as a count: `0x1008A8C0` and `0x10095620` obtain the byte count from the DAT file service, `0x1008A980` uses its supplied length argument and reads only offset `3`, and `0x10096340` and `0x10096310` begin at offset `4`. The text path at `0x1010CD90` and `0x1010CE80` treats file 5813 as lines of text. Whether any other client path uses the stored count is unverified.

### descrambleMarker

The byte at offset `3` is `16 (0x10)` in the nine container files and `32 (0x20)` (ASCII space) in file 5813. The census classifies the field as a small set of `2` values: `16 (0x10)` ×9, `32 (0x20)` ×1. `0x1008A980` reads this byte at offset `3`: when its value is `0x10`, the routine XORs every byte from offset `4` through the supplied file length minus one with `0x80`, calls the empty routine `0x1008A9C0`, and writes zero to offset `3`. Any other value leaves the buffer unchanged. The text line reader `0x1010CD90` treats file 5813 as text and does not apply this marker rule. The generated reader table also matches a `+0x3` read in `0x10109EE0`; that routine scans an in-memory token string, not this file header, so the match is not a read of this field.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`10` of `10` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `OffsetRecordTableHeader` | once at file offset 0 | 10 | 10 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `payloadByteCountLe` | `uint8_t[3]` | +0x00 | small set (9 values) | `444215` ×1, `444546` ×1, `444C0E` ×1, `445818` ×1, `44890C` ×2, `449014` ×1, `44B70E` ×1, `44B90E` ×1, `44DD13` ×1 |
| `descrambleMarker` | `uint8_t` | +0x03 | small set (2 values) | `16 (0x10)` ×9, `32 (0x20)` ×1; every value a power of two |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `payloadByteCountLe` | `OffsetRecordTableHeader` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `OffsetRecordTableHeader` | `0x1008A980` (+0x3 at 0x1008A985); `0x10109EE0` (+0x3 at 0x10109F40, 0x10109F5B) |

Readers decoded: `0x1008A8C0`, `0x1008A980`, `0x1008A9C0`, `0x10095620`, `0x10096310`, `0x10096340`, `0x10109D30`, `0x10109EE0`, `0x1010AA20`, `0x1010B390`, `0x1010B6E0`, `0x1010CBD0`, `0x1010CD90`, `0x1010CE80`, `0x10110430`, `0x10110BB0`, `0x10111310`, `0x10111AF0`, `0x10111E70`, `0x10112E10`, `0x10112E60`, `0x10112EF0`, `0x1025CC90`. Block copies (a field may move without a displacement read): `0x10112EF0` at 0x1011303E, 0x1011304A.
<!-- xidats:generated:end census -->

## Reading / Unpacking

### Offset-record-table container (nine files)

Read the four bytes at offset `0` without transforming them. In the nine container files, bytes `0..2` are a little-endian 24-bit count of the bytes after the prefix; check that it equals the file length minus four. Byte `3` is `0x10` in all nine container files. When byte `3` is `0x10`, XOR every byte from offset `4` to the end of the file with `0x80` in memory and clear byte `3`, matching `0x1008A980`; a zero marker leaves the tail unchanged.

After decoding, read `firstOffset` as a little-endian 32-bit value at offset `4`. The offset table occupies `firstOffset` bytes and has `firstOffset / 4` entries; entry `i` sits at file offset `4 + 4*i` and is relative to file offset `4`, so record `i` begins at absolute file offset `4 + entry[i]`. `0x10096340` returns `(firstOffset - 4) >> 2`, the greatest valid index, and returns `-1` for a null table pointer. `0x10096310` rejects a negative signed 16-bit index or one greater than that greatest index, then returns `file + 4 + entry[index]`; it returns zero for a rejected index. No record length is stored; only a greater physical start can bound a span.

Across the nine container files, decoding yields `81,727` entries, between `7,251` and `12,799` per file, and every entry lies inside its file's decoded tail. Successive entries increase in eight files, but `ROM/180/46.DAT` has two descending transitions: entry `9796` falls from `1,243,078` to `1,242,742` and entry `9923` falls from `1,301,714` to `1,252,023`. Therefore a following entry is not a generic record length, and the accessor returns only a starting pointer.

For `ROM/363/105.DAT`, the prefix byte count is `821,572` and the file is `821,576` bytes. After XOR decoding, `firstOffset` is `29,016`, so the table has `7,254` entries, the greatest index is `7,253`, and record `0` starts at absolute file offset `29,020` (`0x715C`). The files `ROM/363/105.DAT` and `ROM/363/106.DAT` are byte-identical.

This C# program decodes and validates a real container file, then prints its entry count:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static (byte[] Data, uint[] Offsets) ParseContainer(string path)
{
    var source = File.ReadAllBytes(path);
    if (source.Length < 8)
        throw new InvalidDataException("missing prefix or first offset");

    var data = (byte[])source.Clone();
    int payloadBytes = data[0] | (data[1] << 8) | (data[2] << 16);
    if (payloadBytes != data.Length - 4)
        throw new InvalidDataException("payload byte count does not match file");

    if (data[3] == 0x10)
    {
        for (int at = 4; at < data.Length; ++at)
            data[at] ^= 0x80;
        data[3] = 0;
    }
    else if (data[3] != 0)
        throw new InvalidDataException("unsupported descramble marker");

    uint tableBytes = ReadU32(data, 4);
    if (tableBytes < 4 || (tableBytes & 3) != 0 || tableBytes > data.Length - 4)
        throw new InvalidDataException("invalid offset table length");

    int count = checked((int)(tableBytes / 4));
    var offsets = new uint[count];
    for (int index = 0; index < count; ++index)
    {
        uint relative = ReadU32(data, 4 + index * 4);
        if (relative < tableBytes || relative > data.Length - 4)
            throw new InvalidDataException("record start outside the file");
        offsets[index] = relative;
    }
    return (data, offsets);
}

var (_, offsets) = ParseContainer("ROM/363/105.DAT");
Console.WriteLine($"{offsets.Length} entries; index 0 starts at file offset 0x{4 + offsets[0]:X}");
```

### FAQ text data set (file 5813)

File `5813` is a text data set, not a binary container. Its first line is `DEF DATASET 2003022101`, it has `487` newline-terminated lines (`LF` only), and it has `48` `SELECTNODE` nodes, `6` `QUESTIONNODE` nodes, `43` `LINK` records and `43` `UP` link-argument lines. The quoted text is stored in the file's original bytes: Japanese strings are Shift-JIS, and English, German and French columns are mixed in the same lines; do not decode the entire file as UTF-8.

The text reader at `0x1010CD90` carries partial lines across `0x800`-byte reads using the tail at object offset `0x8E0` and splits the stream into lines ending in `CR`, `LF` or `CRLF` (`0x1010CD90`), then `0x1010CE80` tokenizes a line with `#` as the comment character. The tokenizer `0x10109D30` splits on whitespace, accepts double-quoted tokens, keeps backslash escapes inside quotes, ignores a `#` starting a comment, and treats a high-bit byte followed by another byte as one pair so Shift-JIS trail bytes do not split a token. Token decoding in `0x10109EE0` replaces `\"` with `"`, `\n` with `0x0A`, and three decimal digits with the low byte of `64*d0 + 8*d1 + d2`; other escapes are copied literally.

File 5813 has 487 LF lines. Three exceed a read chunk (2,073, 2,329 and 2,309 bytes). The caller limits each line to 32 tokens. The example illustrates this file with decoded text. Its Unicode whitespace test differs from the client’s byte classification and high-bit pairing.

The section grammar, from the readers named under Readers, is:

- `DEF DATASET <id>` opens the dataset and `END DATASET` closes it. Only `DEF DATASET` is recognized at depth zero; `<id>` is parsed as a decimal integer.
- `DEF SELECTNODE <id>` and `DEF QUESTIONNODE <id>` open a node; `END NODE` closes it. `DEF LINK <id>` opens a link record; `END LINK` closes it.
- `LABEL "<text>"`, `HELP "<text>"` set the node label and help text. `HEADER` carries four quoted language strings; the parser selects the string at token `languageIndex + 1` and falls back to the first string when that index is absent.
- `EVAL "<category>.<item>"` and `IGNORE "<category>.<item>"` add or update a category/item attribute entry; the text before the first `.` is the category and the text after it is the item. An item beginning with `*` is stored as an empty item key. `EVAL` enables the entry and `IGNORE` disables it.
- In a `SELECTNODE`, `SLOT <slotId> "<lang0>" "<lang1>" "<lang2>" "<lang3>"` creates a slot; the parser picks the language string by the parser's language index, falling back to the first string. In a `QUESTIONNODE`, the form is `SLOT <slotId> "<type>" "<entryValue>" "<lang0>" "<lang1>" "<lang2>" "<lang3>"`; the type token is also stored as the entry type, and a colon suffix other than `:HIDE` marks the slot as shown.
- `DISP <slotId> "<field.subfield>" "<type>:<op>" "<value>"` attaches a display condition to the named slot. The field selector is split at its first `.`, and an empty field, empty subfield or subfield `*` clears both names. The type/op token is `S:` (text), `I:` (integer) or `F:` (float) followed by `eq`, `ne`, `lt`, `le`, `gt` or `ge`; the final token is the compared value. A malformed type/op leaves the condition incomplete.
- `DEF LINK <id>` contains a link direction line of the form `UP <branchId> <sourceId> <targetId>` (the parser also accepts `DOWN` and `HIDE` with the same three numeric identifiers); `branchId` selects the branch, `sourceId` and `targetId` are node ids. The parser also accepts `<branch>@<source> <target>` in the branch token.

This C# program tokenizes file `5813` and counts its node and link records; it leaves text bytes undecoded:

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;

static IEnumerable<string> ReadLines(byte[] bytes)
{
    int start = 0;
    for (int i = 0; i < bytes.Length; ++i)
    {
        if (bytes[i] == (byte)'\r' || bytes[i] == (byte)'\n')
        {
            yield return Encoding.Latin1.GetString(bytes, start, i - start);
            if (bytes[i] == (byte)'\r' && i + 1 < bytes.Length && bytes[i + 1] == (byte)'\n')
                ++i;
            start = i + 1;
        }
    }
    if (start < bytes.Length)
        yield return Encoding.Latin1.GetString(bytes, start, bytes.Length - start);
}

static List<string> Tokenize(string line, char commentChar)
{
    var tokens = new List<string>();
    int i = 0;
    while (i < line.Length)
    {
        while (i < line.Length && char.IsWhiteSpace(line[i]))
            ++i;
        if (i >= line.Length || line[i] == commentChar)
            break;

        if (line[i] == '"')
        {
            ++i;
            var token = new StringBuilder();
            while (i < line.Length && line[i] != '"')
            {
                if (line[i] == '\\' && i + 1 < line.Length)
                {
                    char next = line[i + 1];
                    if (next == '"') { token.Append('"'); i += 2; }
                    else if (next == 'n') { token.Append('\n'); i += 2; }
                    else if (i + 3 < line.Length && next >= '0' && next <= '9' &&
                             line[i + 2] >= '0' && line[i + 2] <= '9' &&
                             line[i + 3] >= '0' && line[i + 3] <= '9')
                    {
                        int value = ((next - '0') * 8 + (line[i + 2] - '0')) * 8 + (line[i + 3] - '0');
                        token.Append((char)(value & 255));
                        i += 4;
                    }
                    else { token.Append(line[i]); ++i; }
                }
                else if (line[i] >= 0x80 && i + 1 < line.Length)
                {
                    token.Append(line[i]); token.Append(line[i + 1]); i += 2;
                }
                else { token.Append(line[i]); ++i; }
            }
            if (i < line.Length)
                ++i;
            tokens.Add(token.ToString());
        }
        else
        {
            int start = i;
            while (i < line.Length && !char.IsWhiteSpace(line[i]) && line[i] != '"' && line[i] != commentChar)
            {
                if ((line[i] >= 0x80 || line[i] == '\\') && i + 1 < line.Length)
                    i += 2;
                else
                    ++i;
            }
            tokens.Add(line.Substring(start, i - start));
            if (i < line.Length && line[i] == commentChar)
                break;
        }
    }
    return tokens;
}

var bytes = File.ReadAllBytes("ROM/19/62.DAT");
long datasetId = 0; int selectNodes = 0, questionNodes = 0, links = 0;
foreach (var line in ReadLines(bytes))
{
    var tokens = Tokenize(line, '#');
    if (tokens.Count == 0) continue;
    if (tokens.Count >= 3 && tokens[0] == "DEF" && tokens[1] == "DATASET")
        datasetId = long.Parse(tokens[2]);
    else if (tokens.Count >= 3 && tokens[0] == "DEF" && tokens[1] == "SELECTNODE")
        ++selectNodes;
    else if (tokens.Count >= 3 && tokens[0] == "DEF" && tokens[1] == "QUESTIONNODE")
        ++questionNodes;
    else if (tokens.Count >= 3 && tokens[0] == "DEF" && tokens[1] == "LINK")
        ++links;
}
Console.WriteLine($"{datasetId} SELECTNODE={selectNodes} QUESTIONNODE={questionNodes} LINK={links}");
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1008A8C0`
- `0x10095620`
- `0x1008A980`
- `0x1008A9C0`
- `0x10096340`
- `0x10096310`
- `0x1025CC90`
- `0x10112E10`
- `0x10112E60`
- `0x10112EF0`
- `0x1010CBD0`
- `0x1010CD90`
- `0x1010CE80`
- `0x10109D30`
- `0x10109EE0`
- `0x1010B390`
- `0x1010B6E0`
- `0x10111AF0`
- `0x10111E70`
- `0x10111310`
- `0x10110BB0`
- `0x10110430`
- `0x1010AA20`
<!-- xidats:generated:end readers -->

- `0x1008A8C0` maps a DAT id or localized override id through `0x1025CC90`, reads the resource into an allocation of file size plus `1500` bytes, calls `0x1008A980` to descramble it, and stores the resource id.
- `0x10095620` loads a requested DAT resource id into a caller-supplied buffer pointer, allocates file size plus `1500` bytes, and calls `0x1008A980` when its third argument is `1`.
- `0x1008A980` reads the container marker at offset `3`, XORs bytes `4..length-1` with `0x80` when it is `0x10`, calls `0x1008A9C0`, and clears the marker.
- `0x1008A9C0` returns without reading or changing the buffer.
- `0x10096340` returns `(firstOffset - 4) >> 2` for a non-null table and `-1` for a null table.
- `0x10096310` bounds-checks a signed 16-bit record index and returns `file + 4 + entry[index]`, or zero when rejected.
- `0x1025CC90` selects the language's localized resource-id table and returns the requested entry.
- `0x10112E10` initializes the FAQ browser and stores DAT file number `5813` at object offset `+0x8F4`.
- `0x10112E60` checks the FAQ resource size by optional path or by file number `5813`.
- `0x10112EF0` reads the FAQ resource in chunks of at most `0x800` bytes into the parser buffer.
- `0x1010CBD0` advances the file-read state and selects the binary or text parser, detecting the `#FDtBIN1` signature.
- `0x1010CD90` splits each text chunk into lines and passes each line to `0x1010CE80`.
- `0x1010CE80` tokenizes each line with `#` comments, opens and closes `DEF DATASET` sections, and dispatches other lines through the active parser.
- `0x10109D30` tokenizes a mutable line with quoted strings, escapes, comments and paired high-bit bytes.
- `0x10109EE0` decodes `\"`, `\n` and three-digit escapes using base-eight arithmetic in place.
- `0x1010B390` constructs a dataset object with an id for a depth-zero `DEF DATASET` line.
- `0x1010B6E0` parses `DEF SELECTNODE`, `DEF QUESTIONNODE` and `DEF LINK` child records.
- `0x10111AF0` parses selection-node `SLOT`, `DISP`, `GOTO` and slot-token lines.
- `0x10111E70` parses question-node `SLOT` and `SUBSLOT` lines.
- `0x10111310` parses node common lines `LABEL`, `HEADER`, `HELP`, `EVAL` and `IGNORE` and maintains the ordered attribute list.
- `0x10110BB0` parses a slot's `SUBSLOT` line.
- `0x10110430` parses `UP`, `DOWN` and `HIDE` link argument lines.
- `0x1010AA20` parses a `DISP` or `GOTO` condition's field, type/operator and value tokens.

## Measurement sample

The earlier inventory used for the field measurements can differ from the current catalogue. File sizes and reachability here belong to that inventory.

| File id | Path | Size | Reachability |
|---|---|---|---|
| 5813 | `ROM/19/62.DAT` | 57205 | fixed |
| 55970 | `ROM/167/3.DAT` | 1595464 | unknown |
| 56025 | `ROM/177/110.DAT` | 1347656 | unknown |
| 56042 | `ROM/177/117.DAT` | 1393224 | unknown |
| 56329 | `ROM/178/107.DAT` | 964424 | unknown |
| 56496 | `ROM/180/18.DAT` | 964936 | unknown |
| 56524 | `ROM/180/46.DAT` | 1301832 | unknown |
| 68532 | `ROM/363/105.DAT` | 821576 | fixed |
| 68533 | `ROM/363/106.DAT` | 821576 | fixed |
| 69116 | `ROM/216/78.DAT` | 937032 | unknown |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 5813 | `ROM/19/62.DAT` | 57205 | unknown |
| 6363 | `ROM/23/52.DAT` | 1323080 | unknown |
| 55970 | `ROM/167/3.DAT` | 1595464 | unknown |
| 56025 | `ROM/177/110.DAT` | 1347656 | unknown |
| 56042 | `ROM/177/117.DAT` | 1393224 | unknown |
| 56329 | `ROM/178/107.DAT` | 964424 | unknown |
| 56496 | `ROM/180/18.DAT` | 964936 | unknown |
| 56524 | `ROM/180/46.DAT` | 1301832 | unknown |
| 69116 | `ROM/216/78.DAT` | 937032 | unknown |
<!-- xidats:generated:end files -->
