# `Misc_23`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `3` files, ids `5812..5815` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 3 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

`Misc_23` is a catalogue bucket for the three files whose first byte is `0x23`, the ASCII `#`. The files are plain text, not a binary container: all three consist of CRLF-terminated lines with ASCII `#` comment markers, and each file uses a different line schema. `ROM/19/61.DAT` (id 5812) is a host-list text whose active lines carry whitespace-separated fields beginning with an IPv4 address and a host name, with `#` starting comments including inline comments. `ROM/19/63.DAT` (id 5814) is a key/value configuration text whose active lines are `key : value` entries (observed keys: Interface, UseDHCP, UseHostsFile, Hosts_common and Hosts_local) among commented-out sample entries and section separators. `ROM/19/64.DAT` (id 5815) is a comment-only example host list; one comment line contains bytes outside ASCII.

No retail reader is tied to these files. The catalogue marks none of them as seen loaded, which does not show they are never loaded. Their loader, load timing and game purpose are unverified.

## Layout

| Property | Value |
|---|---|
| **header-size** | `1` |

```cpp
// Inventory prefix only: the three files in this bucket are line-oriented
// ASCII text, not fixed-size records. Their only shared byte is byte 0.
struct Misc23Prefix {
    uint8_t firstByte;
};
```

Only byte 0 is modelled as a field for the whole-group census. The rest of each file is variable-length text; the per-file line structure is described under Reading / Unpacking and is not a fixed record layout.

## Fields

### `firstByte`

Unit: one byte at file offset 0. Its value is the ASCII `#` (`0x23`, decimal `35`) in every file of the bucket, and that shared first byte places the three files on this page. Whether the client treats this byte as a comment marker, a format tag or something else is unverified. No listed reader reads this byte: the page lists no retail reader, so client handling of the byte remains unverified. The generated census measures it as `35` in all `3` files.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`3` of `3` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc23Prefix` | once at file offset 0 | 3 | 3 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `firstByte` | `uint8_t` | +0x00 | constant | `35 (0x23)` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the file as bytes and split it into lines at CRLF (`0D 0A`). In all three files every line ends with CRLF and there is no lone CR or LF; the line counts are 34, 41 and 8 for `ROM/19/61.DAT`, `ROM/19/63.DAT` and `ROM/19/64.DAT` respectively, and every blank line is empty. The complete-file measurements are shown below.

| File id | Bytes | CRLF lines | Empty lines | Active lines | Bytes >= 0x80 | Longest line (bytes) |
|---:|---:|---:|---:|---:|---:|---:|
| 5812 | 566 | 34 | 10 | 14 | 0 | 43 |
| 5814 | 658 | 41 | 12 | 5 | 0 | 43 |
| 5815 | 148 | 8 | 2 | 0 | 6 | 38 |

No binary header, length prefix, packing, compression or encryption is present in any of the three files.

The observed text convention uses `#` at the first non-blank character or inline as a comment marker. The client parser behavior remains unverified. The text of a line before `#` is its data; trim whitespace and ignore emptied lines. `ROM/19/61.DAT` has 14 active lines; each is two whitespace-separated tokens, an `a.b.c.d` IPv4 address followed by a host name, separated by one or more tabs or spaces. `ROM/19/63.DAT` has 5 active lines; each is a key followed by `:`, then the value (`key:value` with tabs/spaces allowed before the colon). Its active keys are `Interface` with value `ETHER`, `UseDHCP` with `ON`, `UseHostsFile` with `ON`, `Hosts_common` with `/image/ffxi/net/hosts_common`, and `Hosts_local` with `/image/ffxi/local/hosts_local`. `ROM/19/64.DAT` has only comment and blank lines, so it yields no active entries; its last comment line contains six bytes outside ASCII after the `#`.

The sample below recognizes the bucket's first byte, strips `#` comments, and reads both observed line shapes; a colon selects `key : value`, otherwise whitespace separates the host entry fields.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Text.RegularExpressions;

static IEnumerable<string[]> ReadMisc23(string path)
{
    byte[] bytes = File.ReadAllBytes(path);
    if (bytes.Length == 0 || bytes[0] != (byte)'#')
        throw new InvalidDataException("not in the Misc_23 bucket");

    foreach (string rawLine in Encoding.Latin1.GetString(bytes).Split("\r\n"))
    {
        int hash = rawLine.IndexOf('#');
        string line = (hash >= 0 ? rawLine[..hash] : rawLine).Trim();
        if (line.Length == 0) continue;

        int colon = line.IndexOf(':');
        yield return colon >= 0
            ? new[] { line[..colon].TrimEnd(), line[(colon + 1)..].Trim() } // key, value
            : Regex.Split(line, @"\s+");                                    // address, host
    }
}

foreach (string[] fields in ReadMisc23("ROM/19/61.DAT"))
    Console.WriteLine($"{fields[0]}\t{fields[1]}");
foreach (string[] fields in ReadMisc23("ROM/19/63.DAT"))
    Console.WriteLine($"{fields[0]} = {fields[1]}");
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No retail reader function is identified for this bucket. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. A loader that might request them and its load timing remain unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 5812 | `ROM/19/61.DAT` | 566 | unknown |
| 5814 | `ROM/19/63.DAT` | 658 | unknown |
| 5815 | `ROM/19/64.DAT` | 148 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990) and the December 11, 2026 DAT snapshot._
