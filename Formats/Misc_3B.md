# `Misc_3B`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `2686..2686` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

The catalogue groups the single file `2686` (`ROM/187/12.DAT`, 310 bytes) under the small unclassified prefix `0x3B` because its first byte is `0x3B`, the ASCII semicolon `;`. The file is plain ASCII text consisting of nine lines, each terminated by a single line feed byte `0x0A` (LF). It contains no NUL bytes and no carriage returns.

Three leading lines begin with `;` and are comment text: `;rme infomation` (spelled that way in the file), `;last update by SQUARE-ENIX` and `;last update user ip dosv-gondai2`. The remaining six lines form three directive pairs. Each pair starts with a tab-separated `#resourcefile` line naming the type `Rmp` and a short resource name (`evil`, `mot_`, `wepa`), followed by a `#file` line whose two tabs are followed by a Windows project path: `%PROJ%\obj\ex_mon\evil2a_0\evil2a_main.rmp`, `%PROJ%\obj\ex_mon\evil2a_0\09_w_kon\mot_wkon0.rmp` and `%PROJ%\obj\ex_mon\evil2a_0\09_w_kon\wepa1_ex.rmp`. No meaning beyond the stored text has been verified for these names or paths.

No client reader function has been identified for this group, and the catalogue records no observed client load of the file. That does not show the client never loads it. The purpose, loader, load timing and field meanings remain unverified.

The nine lines in the December 11 sample use 49 distinct byte values. The longest line spans 56 bytes before LF.

## Layout

| Property | Value |
|---|---:|
| **header-size** | `16` |

```cpp
#pragma pack(push, 1)
struct Misc3BHeader {
    uint8_t commentMarker;      // +0x00: 0x3B, ASCII ';'
    char title[14];             // +0x01: "rme infomation" (no line feed)
    uint8_t lineTerminator;     // +0x0F: 0x0A, ASCII LF
};
#pragma pack(pop)
// The rest of the file is ASCII text: LF-terminated lines with no NUL terminators.
// Line forms after the first line:
//   ;<comment text>\n
//   #resourcefile<TAB><type><TAB><name>\n
//   #file<TAB><TAB><path>\n
```

The struct describes the first line at file offset 0. Every line in the file ends with the same single LF byte `0x0A`; the file has nine LF bytes in total and ends on one. The nine lines occupy the whole 310-byte file:

| Line | File offset | Bytes including LF | Text |
|---:|---:|---:|---|
| 0 | `0x000` | 16 | `;rme infomation` |
| 1 | `0x010` | 28 | `;last update by SQUARE-ENIX` |
| 2 | `0x02C` | 34 | `;last update user ip dosv-gondai2` |
| 3 | `0x04E` | 23 | `#resourcefile<TAB>Rmp<TAB>evil` |
| 4 | `0x065` | 50 | `#file<TAB><TAB>%PROJ%\obj\ex_mon\evil2a_0\evil2a_main.rmp` |
| 5 | `0x097` | 23 | `#resourcefile<TAB>Rmp<TAB>mot_` |
| 6 | `0x0AE` | 57 | `#file<TAB><TAB>%PROJ%\obj\ex_mon\evil2a_0\09_w_kon\mot_wkon0.rmp` |
| 7 | `0x0E7` | 23 | `#resourcefile<TAB>Rmp<TAB>wepa` |
| 8 | `0x0FE` | 56 | `#file<TAB><TAB>%PROJ%\obj\ex_mon\evil2a_0\09_w_kon\wepa1_ex.rmp` |

The lines have variable length; there is no fixed record size. The `header-size` setting tells the census to read the first-line struct at offset 0 only.

## Fields

### commentMarker

One byte at file offset 0, `uint8_t`. The census reports `59 (0x3B)` in the one file: the ASCII semicolon that opens the first comment line and makes the classifier group the file under `Misc_3B`. No client reader function has been identified for this format, and the page's reader list is empty, so no listed reader reads this field; its client-side use remains unverified.

### title

Fourteen bytes at file offsets 1 through 14, `char[14]`. The census reports the constant value `"rme infomation"` in the one file; the text has no trailing line feed and keeps the spelling `infomation` from the file. No client reader function has been identified for this format, and the page's reader list is empty, so no listed reader reads this field; its meaning remains unverified.

### lineTerminator

One byte at file offset 15, `uint8_t`. The census reports `10 (0x0A)` in the one file, the line feed that ends the first line. The same `0x0A` byte terminates each of the nine lines of the file. No client reader function has been identified for this format, and the page's reader list is empty, so no listed reader reads this field; its client-side use remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc3BHeader` | once at file offset 0 | 1 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `commentMarker` | `uint8_t` | +0x00 | constant | `59 (0x3B)` |
| `title` | `char[14]` | +0x01 | constant | `"rme infomation"` |
| `lineTerminator` | `uint8_t` | +0x0F | constant | `10 (0xA)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

The file is plain text with no compression, encryption or scrambling. Read the file as bytes and split it on the line feed byte `0x0A`. Each line is ASCII. The observed text convention begins comment lines with `;`. A line beginning with `#resourcefile` carries three tab-separated tokens: the literal `#resourcefile`, a type (`Rmp` here) and a resource name. A line beginning with `#file` carries two leading tab characters after the literal `#file`, followed by a path; it follows the `#resourcefile` line it belongs to.

The sample below parses `ROM/187/12.DAT`, verifies the first-line struct and prints every line classified as comment, resource or file directive.

```csharp
using System;
using System.IO;
using System.Text;

static void ParseMisc3B(string path)
{
    byte[] data = File.ReadAllBytes(path);
    if (data.Length < 16 || data[0] != (byte)';' || data[15] != (byte)'\n')
        throw new InvalidDataException("not a Misc_3B text file");
    string title = Encoding.ASCII.GetString(data, 1, 14);
    if (title != "rme infomation")
        throw new InvalidDataException("unexpected first comment line");

    string text = Encoding.ASCII.GetString(data);
    if (text.IndexOf('\0') >= 0 || text.IndexOf('\r') >= 0)
        throw new InvalidDataException("unexpected NUL or CR byte");
    if (!text.EndsWith("\n"))
        throw new InvalidDataException("last line is not LF-terminated");

    string[] lines = text.Substring(0, text.Length - 1).Split('\n');
    foreach (string line in lines)
    {
        if (line.StartsWith(";"))
        {
            Console.WriteLine($"comment: {line.Substring(1)}");
        }
        else if (line.StartsWith("#resourcefile\t"))
        {
            string[] parts = line.Split('\t');
            if (parts.Length != 3)
                throw new InvalidDataException("malformed resource directive");
            Console.WriteLine($"resource type {parts[1]} name {parts[2]}");
        }
        else if (line.StartsWith("#file\t\t"))
        {
            Console.WriteLine($"file: {line.Substring("#file\t\t".Length)}");
        }
        else
        {
            throw new InvalidDataException("unknown line prefix");
        }
    }
}
```

For `ROM/187/12.DAT` the function reads the title `rme infomation`, then classifies three comment lines, three resource directives (`Rmp` with names `evil`, `mot_` and `wepa`) and three following file paths.

## Readers

No client reader function has been identified for this format, and no reader address is listed. The text file and its line directives are documented from the stored bytes only; the loading path, purpose and load timing remain unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 2686 | `ROM/187/12.DAT` | 310 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990) and the December 11, 2026 DAT snapshot._
