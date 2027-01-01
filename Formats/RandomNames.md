# Random character names

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 8 files under 8 file IDs, from 31744 to 31751 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 15712 to 1671696 bytes |
<!-- xidats:generated:end info -->

## What it is

These lists supply words for random names during character creation.
The client reads one 16-byte record when the player requests a candidate name.
Hume and Galka use these files; other races also have name-building data in the executable.

## Layout

The file is an array of 16-byte records, with no header or trailing bytes.
ASCII is the character encoding used for ordinary English letters.

```cpp
struct NameWord {
    char name[16]; // +0x00; text, NUL terminator, then zero padding
};
```

## Fields

The values cover all eight files and 288,629 records.

### NameWord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `name` | `char[16]` | A name or a word used to make a name. | Lowercase ASCII; 0 to 14 bytes; 238,316 distinct values. NUL-terminated and zero-padded to 16 bytes. |

The two empty records are the final records of files 31750 and 31751.
An empty record contributes no letters; those two records lie outside the client’s selection counts.
Other records contain 2 to 14 letters.
The client selects from 1,410 prefixes and 981 suffixes in those two files, excluding their final empty records.
For the first six lists, the client’s record counts match their complete file lengths divided by 16.

Galka names join a prefix from 31750 to a suffix from 31751.
The client divides these lists into eleven groups using tables in the executable; group boundaries are not stored in the DAT files.
Hume name generation selects one of the first six files by sex and head model.

Hume males use odd file IDs and females use even file IDs.
Male head 5 uses kind 1; head 7 uses kind 2; other heads use kind 3.
Female head 6 uses kind 1; head 5 uses kind 2; other heads use kind 3.
Head indices here are zero-based.

### Galka length groups

Each group contains words with one byte length. These consecutive runs match the client’s selection tables.

| Group | Prefix letters | Prefix records | Suffix letters | Suffix records |
|---|---|---|---|---|
| 0 | 3 | 21 | 2 | 2 |
| 1 | 4 | 74 | 3 | 56 |
| 2 | 5 | 153 | 4 | 149 |
| 3 | 6 | 220 | 5 | 171 |
| 4 | 7 | 264 | 6 | 173 |
| 5 | 8 | 317 | 7 | 169 |
| 6 | 9 | 190 | 8 | 127 |
| 7 | 10 | 99 | 9 | 81 |
| 8 | 11 | 51 | 10 | 34 |
| 9 | 12 | 12 | 11 | 17 |
| 10 | 13 | 9 | 12 | 2 |

## Reading it

1. Divide the complete file into 16-byte records.
2. Read each record up to its first NUL.
3. Keep empty records when rewriting the file, so record indices stay unchanged.

This sample prints every word, including the empty final records.

```python
import sys

def read_names(path):
    b = open(path, 'rb').read()
    assert len(b) % 16 == 0
    for p in range(0, len(b), 16):
        record = b[p:p + 16]
        n = record.index(0)
        assert not any(record[n:])
        assert all(97 <= c <= 122 for c in record[:n])
        yield record[:n].decode('ascii')

if __name__ == '__main__':
    for name in read_names(sys.argv[1]):
        print(name)
```

## Not known yet

- Original source of the word lists.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10236A20` | Selects and queues Galka prefix and suffix records. |
| `0x10236B70` | Selects and queues a Hume name-word record. |
| `0x10238B80` | Supplies the suffix read buffer. |
| `0x10238BB0` | Marks a completed suffix read. |
| `0x10238BD0` | Supplies the prefix read buffer. |
| `0x10238C00` | Marks a completed prefix read. |
| `0x10239A40` | Joins pending words, limits the result, checks forbidden text, and fills the name input. |
| `0x10239C10` | Handles the request for a random name. |
| `0x10239DC0` | Chooses the race-specific name-generation path. |
| `0x10236BE0` | Changes an existing Mithra name; this path uses no DAT word list. |

## Files

| File ID | DAT path | Records | Use |
|---|---|---|---|
| 31744 | `ROM/67/124.DAT` | 18,765 | Hume female, kind 1 |
| 31745 | `ROM/67/125.DAT` | 25,987 | Hume male, kind 1 |
| 31746 | `ROM/67/126.DAT` | 20,081 | Hume female, kind 2 |
| 31747 | `ROM/67/127.DAT` | 25,865 | Hume male, kind 2 |
| 31748 | `ROM/68/0.DAT` | 91,057 | Hume female, kind 3 |
| 31749 | `ROM/68/1.DAT` | 104,481 | Hume male, kind 3 |
| 31750 | `ROM/68/2.DAT` | 1,411 | Galka prefixes |
| 31751 | `ROM/68/3.DAT` | 982 | Galka suffixes |

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 31744 | `ROM/67/124.DAT` | 300240 |
| 31745 | `ROM/67/125.DAT` | 415792 |
| 31746 | `ROM/67/126.DAT` | 321296 |
| 31747 | `ROM/67/127.DAT` | 413840 |
| 31748 | `ROM/68/0.DAT` | 1456912 |
| 31749 | `ROM/68/1.DAT` | 1671696 |
| 31750 | `ROM/68/2.DAT` | 22576 |
| 31751 | `ROM/68/3.DAT` | 15712 |
<!-- xidats:generated:end files -->
