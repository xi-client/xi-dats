# `Misc_0D`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `1` files, ids `100498..100498` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 1 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

`Misc_0D` holds one unclassified DAT file, id `100498` (`ROM/342/14.DAT`, 15,369 bytes), whose first four bytes are `0D 0A 0D 0A`. The file is an English plain-text staff-credits document stored as CRLF-terminated lines. There are 1,754 CRLF-terminated lines, of which 1,003 are empty and 751 non-empty. The longest line is 32 bytes. Splitting the whole file on CRLF also yields a final empty string after the last terminator. Every byte is printable ASCII (`0x20` through `0x7E`) or part of a CRLF pair except one byte `0xA9` at offset 15,305, which stands for the copyright symbol on the `2002-2015` line.

The text opens with `FINAL FANTASY XI` and `ONLINE`, lists the development team, localization, sound, PlayOnline viewer, community and service, quality assurance, information systems, marketing, legal, Square Enix, Inc. and Square Enix Ltd. Europe staff, contributers, special thanks, and closing greetings, then ends with `Produced by` / `SQUARE ENIX CO., LTD.` and the copyright notice. Some accented names in the stored text use literal ASCII punctuation instead of accented characters (for example `Cl[ment`, `Kr~ger` and `W~rz-Maurus`).

The stored bytes are plain text. The event-text setup routine at `0x101647F0` loads resource number `100498 + messageId` via `0x101A0000`. Input opcode `0x71`, subcommand `0x50`, reaches that routine at `0x100B8205` with a work-variable value for `messageId`. Therefore message id zero selects this DAT. The catalogue records no observed load, and the event script that selects this exact file was not identified.

 Event scripts show this text. Event instruction `0x71` with sub-operation `0x50` takes a number from the event's work value 2 and calls `CXiSub_10163130::EnsureEventTextAndUpdateGeometry` (`0x101647F0`), which loads DAT `100498 + number` through `CEventText::LoadTextDat` (`0x101A0000`). That routine asks for the file's size, reads the whole file into one buffer, counts its lines and starts the scrolling text; it accepts CRLF, CR or LF as line ends. So this file is credits text number 0, and DAT ids above `100498` may hold more such texts. The same module separately loads the installer's `credits.dat`, which is a different file. [XiEvents](https://github.com/atom0s/XiEvents) (AGPL-3.0) documents sub-operation `0x50` of instruction `0x71` only as related to the character-creation menu; the ffximain source is more specific. The catalogue has not recorded a load of this file.

## Layout

The file has no fixed-size records: it is a variable-length sequence of CRLF-terminated text lines. The struct below reads the file as single bytes so the generated census can measure the whole file without claiming a record structure.

```cpp
struct TextByte {
    uint8_t value; // one byte at the current file offset
};
```

## Fields

### value

One stored byte at the current file offset. The text line scanner `0x101A0430` tests each byte for NUL, CR (`0x0D`) or LF (`0x0A`). It consumes CRLF together and returns the start of the next line. `0x101A0470` also tests the separator bytes while rendering a line. Exact glyph interpretation of the copyright symbol and punctuation substitutions remains unverified. The census measures every byte of the one catalogued file: 15,369 bytes, of which 1,754 are `0x0D` and 1,754 are `0x0A`; the remaining bytes are printable ASCII except the single `0xA9` at offset 15,305.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`1` of `1` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `TextByte` | repeated from file offset 0 (as many as fit) | 15,369 | 1 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `value` | `uint8_t` | +0x00 | widely variable | 10 (0xA) .. 169 (0xA9), 70 distinct; most common `10 (0xA)` ×1,754, `13 (0xD)` ×1,754, `32 (0x20)` ×1,518, `97 (0x61)` ×1,187, `105 (0x69)` ×934 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the whole file as bytes. It is plain 8-bit text with no header and no record table; every line ends with the two-byte sequence `0D 0A`. Splitting at those two bytes yields 1,754 lines. Decode line bytes as Latin-1 to preserve the copyright symbol `0xA9` at offset 15,305. The client reads the bytes unchanged, adds any requested leading and trailing LF padding, and appends NUL in its in-memory buffer. The file itself contains no NUL.

```csharp
using System;
using System.IO;
using System.Text;

static void ParseMisc0D(string path)
{
    byte[] data = File.ReadAllBytes(path);
    if (data.Length < 4 || data[0] != 0x0D || data[1] != 0x0A || data[2] != 0x0D || data[3] != 0x0A)
        throw new InvalidDataException("not a Misc_0D CRLF text file");
    int lines = 0, at = 0;
    while (at < data.Length)
    {
        int end = at;
        while (end + 1 < data.Length && !(data[end] == 0x0D && data[end + 1] == 0x0A))
            end++;
        if (end + 1 >= data.Length)
            throw new InvalidDataException("line without CRLF terminator");
        string text = Encoding.Latin1.GetString(data, at, end - at);
        Console.WriteLine($"line {lines}: {text.Length} bytes: {text}");
        lines++;
        at = end + 2;
    }
    if (lines != 1754)
        throw new InvalidDataException("unexpected line count");
    Console.WriteLine($"done: {lines} lines, {data.Length} bytes");
}
```

## Readers

The catalogue records no observed load. The following reader chain is established from the December retail code.

- `0x101647F0` adds 100498 to the requested message id and calls the text loader.
- `0x101A0000` queries the resource size at `0x101C61B0`, reads it through `0x101C5E00`, and calls `0x101A00C0`.
- `0x101A00C0` initializes the text buffer with LF padding and a terminating NUL, and counts lines through `0x101A0430`.
- `0x101A0430` advances past a CR, LF or CRLF line terminator and returns null at the NUL terminator.
- `0x101A0470` renders the line text, testing CR and LF and passing text to the glyph renderer.

The exact event script that requests file 100498 remains unverified.

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 100498 | `ROM/342/14.DAT` | 15369 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the December 2026 retail client (image 34A63990) and the December 11, 2026 DAT snapshot._
