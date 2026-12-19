# `Misc_61`

The generated tables below preserve the previous catalogue and census. The authored observations were checked against the December 11, 2026 data snapshot; reachability and reader tables have not been regenerated.

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `8` files, ids `31744..31751` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 8 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

The catalogue summary predates the reader analysis. See [Readers](#readers) for the functions examined.

## Description

`Misc_61` is a catalogue bucket for unclassified files whose first byte is `0x61` (`a`), not a single semantic format. All eight files in this bucket are character-name word lists read by the client's character-creation name generator. Each file is a plain array of 16-byte, NUL-padded ASCII records with no header.

The generator `0x10239DC0`, reached from the name menu's action handler `0x10239C10` when the player requests a random name, uses two distinct groups in this bucket. For race indices 0 and 1 it calls `0x10236B70`, which picks one record from one of six lists at DAT ids `0x7C00` through `0x7C05` (31744 through 31749) and requests 16 bytes at `16 * recordIndex`. For race index 7 it calls `0x10236A20`, which requests a 16-byte record from DAT `0x7C07` (31751) as the suffix and then a 16-byte record from DAT `0x7C06` (31750) as the prefix. The completion path joins the two strings in `0x10239A40`, rejects names of 16 bytes or more, runs the vulgarity check, and writes an accepted candidate to the name text input.

## Layout

| **record-size** | `16` |

Each file is a consecutive array of fixed 16-byte records with no file header. A record holds a lowercase ASCII word in a NUL-terminated character array; the bytes after the first NUL are zero padding.

```cpp
struct NameWordRecord {
    char name[16];
};
```

## Fields

### name

The record's 16-byte `char` array holds a lowercase ASCII word followed by NUL padding. Across the 288,629 records of all eight files, the census classifies this field as widely variable: there are 238,316 distinct 16-byte values, element byte values run from 0 through 122 (`0x7A`), and the most common values are `"joel"` (NUL-padded, 7 times), `"abi"` (NUL-padded, 6 times) and `"adi"` (NUL-padded, 6 times). Every non-empty word has 2 to 14 letters from `a` to `z`, every byte after its first NUL is zero, and no record fills all 16 bytes with non-NUL characters. The 31750 list has 1,411 records and the 31751 list has 982; in each of those two files the final record is empty (all zero bytes) and the client's selection tables account for only the earlier 1,410 and 981 records respectively. The six word-list files contain 18,765, 25,987, 20,081, 25,865, 91,057 and 104,481 records, matching the client's record-count table at `0x10388544` for indices 0 through 5.

`0x10236B70` requests 16 bytes from a selected record of DAT `0x7C00` through `0x7C05` and `0x10236A20` requests 16 bytes from selected records of DAT `0x7C06` and `0x7C07`. The destination buffers are supplied through the allocator callback `0x10238BD0` (prefix, used by the six word lists and DAT `0x7C06`) or `0x10238B80` (suffix, used by DAT `0x7C07`), with completion callbacks `0x10238C00` and `0x10238BB0` respectively. The joining function `0x10239A40` reads the prefix and suffix as NUL-terminated C strings: it copies the prefix, appends the suffix (truncating the appended part when the combined length exceeds 15), checks that the result is shorter than 16 bytes, passes it to the vulgarity check at `0x101BB900`, and writes it to the active text input. The record bytes after the first NUL are padding and are not part of the copied string.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`8` of `8` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `NameWordRecord` | repeated from file offset 0 (as many as fit) | 288,629 | 8 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `name` | `char[16]` | +0x00 | widely variable | more than 65,536 distinct; element values 0 .. 122 (0x7A); most common `"joel" (NUL-padded)` ×7, `"abi" (NUL-padded)` ×6, `"adi" (NUL-padded)` ×6 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `name` | `NameWordRecord` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x10236A20`, `0x10236B70`, `0x10239A40`. Block copies (a field may move without a displacement read): `0x10239A40` at 0x10239AC0, 0x10239AC7.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No compression, encryption, or packing is applied. Read the whole file, verify that its length is a multiple of 16, and split it into 16-byte records. Decode each record as ASCII up to its first NUL byte.

This C# sample reads `ROM/67/124.DAT`, validates every record's padding, and prints the record count and first word.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;

static List<string> ReadNameWords(string path)
{
    byte[] bytes = File.ReadAllBytes(path);
    if (bytes.Length == 0 || bytes.Length % 16 != 0)
        throw new InvalidDataException("file length is not a whole number of 16-byte records");

    var words = new List<string>(bytes.Length / 16);
    for (int offset = 0; offset < bytes.Length; offset += 16)
    {
        int length = 0;
        while (length < 16 && bytes[offset + length] != 0)
        {
            byte c = bytes[offset + length];
            if (c < (byte)'a' || c > (byte)'z')
                throw new InvalidDataException("record is not lowercase ASCII");
            ++length;
        }
        if (length == 16)
            throw new InvalidDataException("record has no terminator");
        for (int pad = offset + length; pad < offset + 16; ++pad)
            if (bytes[pad] != 0)
                throw new InvalidDataException("non-zero byte after string terminator");
        words.Add(Encoding.ASCII.GetString(bytes, offset, length));
    }
    return words;
}

List<string> words = ReadNameWords("ROM/67/124.DAT");
Console.WriteLine($"{words.Count} records; first word: {words[0]}"); // 18765 records; first word: aaarti
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x10236B70`
- `0x10236A20`
- `0x10239A40`
<!-- xidats:generated:end readers -->

- `0x10236B70` selects one 16-byte record from DAT `0x7C00` + an index derived from the name-word kind and variant (ids 31744 through 31749), using the record-count table for those six indices and requesting 16 bytes at `16 * (rand() % count)`.
- `0x10236A20` selects one 16-byte record from DAT `0x7C07` (31751) as the suffix and one from DAT `0x7C06` (31750) as the prefix; the suffix index is `rand() % 981`, and the prefix group and record come from the client's group-size, group-count and group-start tables.
- `0x10239A40` joins the received prefix and suffix strings, enforces the 15-character limit, runs the vulgarity check, and writes an accepted name to the text input.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 31744 | `ROM/67/124.DAT` | 300240 | unknown |
| 31745 | `ROM/67/125.DAT` | 415792 | unknown |
| 31746 | `ROM/67/126.DAT` | 321296 | unknown |
| 31747 | `ROM/67/127.DAT` | 413840 | unknown |
| 31748 | `ROM/68/0.DAT` | 1456912 | unknown |
| 31749 | `ROM/68/1.DAT` | 1671696 | unknown |
| 31750 | `ROM/68/2.DAT` | 22576 | unknown |
| 31751 | `ROM/68/3.DAT` | 15712 | unknown |
<!-- xidats:generated:end files -->

---

_Data observations rechecked against the December 11, 2026 snapshot. Client instruction evidence, where identified, uses the December 2026 image (34A63990)._
