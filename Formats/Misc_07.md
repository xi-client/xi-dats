# `Misc_07`

The generated tables below preserve the previous catalogue and census. The authored observations were checked against the December 11, 2026 data snapshot; reachability and reader tables have not been regenerated.

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `2` files, ids `33189..33191` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 2 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

These two files are command-help text. File id `33189` (`ROM/76/27.DAT`, 19,075 bytes) holds Japanese text in Shift-JIS; file id `33191` (`ROM/119/65.DAT`, 24,814 bytes) holds the corresponding English text in Shift-JIS, mostly ASCII. The English file contains 133 `0x81 0xA8` pairs and four single-byte `0xA6` characters. Both files decode as valid Shift-JIS. Their first records describe `/?`; later records cover commands such as `/servmes` and `/ver`.

Each file is a sequence of `133` zero-terminated records. Every record begins with byte `0x07`, and every line inside a record also begins with `0x07`; the line's text runs to the next `0x07` or to the record's terminating `0x00`. File `33189` has `644` line-break bytes with 2 to 14 lines per record, and file `33191` has `830` with 2 to 15 lines per record.

Each file has a companion index in the [Misc_8A](Misc_8A.md) group: id `33188` (`ROM/76/26.DAT`) pairs with `33189`, and id `33190` (`ROM/119/64.DAT`) pairs with `33191`. In each index, the 133 populated six-byte entries give the offset and byte length of one record of the paired file; the entries cover the paired file exactly, and every slice starts with `0x07` and ends with `0x00`.

The client's encoded-text routines treat `0x07` as a line control: `0x1011E730` emits glyph `0xFFEA` for a `0x07` byte before decoding the next character with `0x1011E400`, which reads one-byte Shift-JIS non-lead codes and two-byte lead codes; `0x1025D550` tests bytes against the line-control list `7`, `13`, `10`, `10`; and `0x100A3330` splits a chat string after `0x07`, `0x0D`, or `0x0A`. No December function that loads file ids `33189` or `33191` has been identified, and the catalogue records no observed client load of either file. Their loader, load timing and game use remain unverified.

## Layout

| Layout parameter | Bytes |
|---|---:|
| **header-size** | `1` |

```cpp
#pragma pack(push, 1)
struct Misc07FilePrefix {
    uint8_t lineBreak; // +0x00: 0x07, the line-break control that also starts every line
};
#pragma pack(pop)
// The one-byte prefix is the leading line-break control; the rest of the file is
// variable-length records, each shaped as:
//   0x07 lineText [0x07 lineText ...] 0x00
// There are 133 records per file; the last byte of each file is the final 0x00.
```

The layout above records only the leading `0x07` byte as the fixed prefix. The remainder of each file is not a fixed record structure: it is 133 zero-terminated records whose line text has variable length.

## Fields

### lineBreak

One byte at file offset 0. Its unit is a control code; the census records the constant value `7` (`0x07`) in both files. The same byte precedes every line of every record. The client's text routines use `0x07` as a line break: `0x1011E730` writes line-break glyph `0xFFEA` for a `0x07` byte and then decodes the following character with `0x1011E400`; `0x1025D550` recognizes `7`, `13` and `10` as line controls; and `0x100A3330` splits a chat string after `0x07`, `0x0D` or `0x0A`. No December reader tied to file ids `33189` or `33191` has been identified, so access through a reader connected to these files remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`2` of `2` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc07FilePrefix` | once at file offset 0 | 2 | 2 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `lineBreak` | `uint8_t` | +0x00 | constant | `7` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `lineBreak` | `Misc07FilePrefix` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x100A3330`, `0x1011E400`, `0x1011E730`, `0x1025D550`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No compression, encryption or scrambling is applied to either file. Read the whole file and split it at each `0x00` byte: the bytes from the previous terminator (or offset 0) up to, but not including, the `0x00` form one record. Both files end with `0x00`, so this yields `133` complete records per file and no trailing partial record. Each record starts with `0x07`. Split a record at its `0x07` bytes; the first piece is empty because the record begins with `0x07`, and each following piece is one line of text. Decode the text bytes in both files as Shift-JIS. The paired index entry for each record (see [Misc_8A](Misc_8A.md)) gives the same start offset and length, so slicing the file by index and splitting at `0x00` agree.

The program below parses `ROM/119/65.DAT` from the canonical install tree.

```csharp
using System;
using System.IO;

static void ReadHelpText(string path)
{
    byte[] bytes = File.ReadAllBytes(path);
    if (bytes.Length == 0 || bytes[^1] != 0)
        throw new InvalidDataException("file must end with a 0x00 terminator");

    int start = 0, records = 0, lines = 0;
    for (int at = 0; at < bytes.Length; at++)
    {
        if (bytes[at] != 0)
            continue;
        if (at == start || bytes[start] != 0x07)
            throw new InvalidDataException($"record at {start} does not start with 0x07");
        records++;
        for (int i = start; i < at; i++)
            if (bytes[i] == 0x07)
                lines++;
        start = at + 1;
    }
    Console.WriteLine($"{records} records, {lines} lines");
}

ReadHelpText("ROM/119/65.DAT"); // 133 records, 830 lines
```

Running the same function on `ROM/76/27.DAT` prints `133 records, 644 lines`.

## Readers

<!-- xidats:generated:begin readers -->
- `0x100A3330`
- `0x1011E400`
- `0x1011E730`
- `0x1025D550`
<!-- xidats:generated:end readers -->

No December function that opens file ids `33189` or `33191` has been identified. The listed routines define how the client decodes and splits encoded text, not a loader for these files.

- `0x100A3330` scans a chat string and splits it into chunks, stopping after a `0x07`, `0x0D` or `0x0A` byte (or at the 2048-byte limit).
- `0x1011E400` decodes the next encoded text unit: a Shift-JIS non-lead byte yields a one-byte glyph index, otherwise it reads a two-byte lead code.
- `0x1011E730` converts encoded text into wide glyph and control values; a `0x07` byte becomes glyph `0xFFEA` and is consumed before decoding the next character.
- `0x1025D550` returns 1 when the first byte is one of the line-control codes `7`, `13` or `10`.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 33189 | `ROM/76/27.DAT` | 19075 | unknown |
| 33191 | `ROM/119/65.DAT` | 24814 | unknown |
<!-- xidats:generated:end files -->

---

_Data observations rechecked against the December 11, 2026 snapshot. Client instruction evidence, where identified, uses the December 2026 image (34A63990)._
