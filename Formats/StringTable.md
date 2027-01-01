# Fixed-size title strings

## What it is

These tables pair title numbers with short text labels.
File 22 contains Japanese labels. File 84 contains English labels.
The text occupies a fixed-size slot, unlike the directory-based [DMsg](DMsg.md) format.

## Layout

There is no header or byte transform. Each file contains 512 little-endian 64-byte records.
```cpp
#include <stdint.h>
struct TitleString {
    uint32_t id; // +0x00
    char text[59]; // +0x04
    uint8_t marker; // +0x3F
};
```

## Fields

Values cover all 1,024 records in the two files.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `id` | `uint32_t` | Title number paired with its displayed title; it equals the record index in each file. | 0 to 511; step 1; 512 distinct values. |
| 0x04 | `text` | `char[59]` | NUL-terminated Shift-JIS text, followed by zero-fill. | 1, 3, 4, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 36, 38, 42 bytes before NUL. 989 distinct strings. |
| 0x3F | `marker` | `uint8_t` | Record end marker. | 255 in all 1,024 records. |

Going by the values, title 0 is `N/A` in English, title 1 is Fodderchief Flayer, and title 2 is Warchief Wrecker.
The `marker` is a constant byte, not a bit-flag field; keep all eight bits set.

Byte 0x40 starts the second record’s id. It is not the marker used to recognize this layout.

## Reading it

1. Split the file into 64-byte records.
2. Read the first four bytes as the title number.
3. Read text from +4 to its first NUL; the remaining text-slot bytes are zero.
4. Keep the 0xFF marker at +0x3F when writing a record.

```python
import struct
from pathlib import Path

def read_strings(path):
    data = Path(path).read_bytes()
    assert len(data) % 64 == 0
    for offset in range(0, len(data), 64):
        row = data[offset:offset+64]
        assert row[63] == 255
        key = struct.unpack_from('<I', row)[0]
        text, padding = row[4:63].split(b'\0', 1)
        assert not any(padding)
        yield key, text.decode('cp932')

if __name__ == '__main__':
    import sys
    for key, text in read_strings(sys.argv[1]):
        print(key, text)
```

## Not known yet

- Which current client load path, if any, selects these two files.

## Client functions

| Address | What it does with this data |
|---|---|

## Sources

[xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0). This page takes its entry layout and
format check from it:

- [`crates/dats/src/formats/string_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/string_table.rs)
