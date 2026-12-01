# `Unclassified_6E6F6E65`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `33` files, ids `67911..67943` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 33 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

This group contains 33 DAT files with the four-byte ASCII tag `none` at offset 0. Each file has a 32-byte header followed by 32-byte records. The header's remaining 28 bytes are zero in every file. Each record contains 28 bytes of NUL-terminated ASCII text, followed by a little-endian 32-bit value; 107 records have an empty text field. These bytes describe the files, but their game purpose and the meaning of the record values are unverified. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. No September reader is identified for this group, so who requests them and when is unverified.

## Layout

| Property | Value |
|---|---|
| **header-size** | `32` |
| **record-size** | `32` |

```cpp
// The 32-byte file header starts at offset 0.
struct FileHeader {
    char     groupTag[4];
    uint8_t  headerTail[28];
};

// Fixed 32-byte records start at offset 0x20 and continue to end of file.
struct FileEntry {
    char     entryText[28];
    uint32_t entryValue;
};
```

## Fields

### `groupTag`

Unit: four ASCII bytes at file offset 0. All 33 file headers contain `none`, which selects this page's group. No listed reader reads this tag; the reader list is empty, so whether an unidentified client path uses it is unverified.

### `headerTail`

Unit: 28 bytes at file offsets 4 through 31. These bytes are zero in all 33 headers. No listed reader reads them; the reader list is empty, so whether an unidentified client path consumes this range is unverified.

### `entryText`

Unit: 28 bytes at the start of each record. Every nonempty value is NUL-terminated ASCII with zero bytes after its terminator; 107 of the 10,687 records are empty. The census finds 936 distinct values, element values 0 through 122 (`0x7A`), and most often `???` (NUL-padded) 323 times, `Zisurru` (NUL-padded) 297 times, and `Maze Lurker` (NUL-padded) 253 times. No listed reader reads this field; the reader list is empty, so its client use and meaning are unverified.

### `entryValue`

Unit: one little-endian 32-bit value at offset +0x1C of each record. The census reports values from 0 through 21,005,174 (`0x1408376`), with 10,603 distinct values; 20,922,554 (`0x13F40BA`) through 20,922,558 (`0x13F40BE`) are the most common, each appearing twice. No listed reader reads this field; the reader list is empty, so its client meaning and use are unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`33` of `33` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `FileHeader` | once at file offset 0 | 33 | 33 |
| `FileEntry` | repeated from file offset 32 (as many as fit) | 10,687 | 33 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `groupTag` | `char[4]` | +0x00 | constant | `"none"` |
| `headerTail` | `uint8_t[28]` | +0x04 | always zero | all 28 bytes are 0 |
| `entryText` | `char[28]` | +0x00 | widely variable | 936 distinct; element values 0 .. 122 (0x7A); most common `"???" (NUL-padded)` ×323, `"Zisurru" (NUL-padded)` ×297, `"Maze Lurker" (NUL-padded)` ×253 |
| `entryValue` | `uint32_t` | +0x1C | widely variable | 0 .. 21005174 (0x1408376), 10,603 distinct; most common `20922554 (0x13F40BA)` ×2, `20922555 (0x13F40BB)` ×2, `20922556 (0x13F40BC)` ×2, `20922557 (0x13F40BD)` ×2, `20922558 (0x13F40BE)` ×2 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the first four bytes as the ASCII group tag, then read the remaining 28 bytes of the header. Starting at offset 0x20, read each record as 28 text bytes followed by a little-endian `uint32_t`; all 33 files have lengths that fit this layout. No September reader is identified to establish whether the client applies compression, encryption, or another transformation, so those behaviors are unverified. This sample parses the real file `ROM/216/50.DAT` while preserving each text field as bytes because its client meaning is unknown.

```csharp
using var reader = new BinaryReader(File.OpenRead("ROM/216/50.DAT"));
string groupTag = Encoding.ASCII.GetString(reader.ReadBytes(4));
if (groupTag != "none")
    throw new InvalidDataException("not in the none group");

byte[] headerTail = reader.ReadBytes(28);
var entries = new List<(byte[] Text, uint Value)>();
while (reader.BaseStream.Position < reader.BaseStream.Length)
{
    byte[] text = reader.ReadBytes(28);
    if (text.Length != 28)
        throw new InvalidDataException("incomplete record text");
    uint value = reader.ReadUInt32();
    entries.Add((text, value));
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader function is identified for this group. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The code that might request them and their load timing remain unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 67911 | `ROM/214/62.DAT` | 9440 | unknown |
| 67912 | `ROM/216/50.DAT` | 4480 | unknown |
| 67913 | `ROM/216/51.DAT` | 6016 | unknown |
| 67914 | `ROM/216/52.DAT` | 12384 | unknown |
| 67915 | `ROM/216/53.DAT` | 8064 | unknown |
| 67916 | `ROM/216/54.DAT` | 11520 | unknown |
| 67917 | `ROM/216/55.DAT` | 4160 | unknown |
| 67918 | `ROM/224/117.DAT` | 4448 | unknown |
| 67919 | `ROM/238/86.DAT` | 3168 | unknown |
| 67920 | `ROM/281/80.DAT` | 5536 | unknown |
| 67921 | `ROM/281/81.DAT` | 4832 | unknown |
| 67922 | `ROM/281/82.DAT` | 5600 | unknown |
| 67923 | `ROM/281/83.DAT` | 7552 | unknown |
| 67924 | `ROM/286/102.DAT` | 5792 | unknown |
| 67925 | `ROM/288/41.DAT` | 5120 | unknown |
| 67926 | `ROM/288/42.DAT` | 5472 | unknown |
| 67927 | `ROM/288/43.DAT` | 7552 | unknown |
| 67928 | `ROM/288/44.DAT` | 7552 | unknown |
| 67929 | `ROM/288/45.DAT` | 5824 | unknown |
| 67930 | `ROM/363/67.DAT` | 20384 | unknown |
| 67931 | `ROM/363/68.DAT` | 20384 | unknown |
| 67932 | `ROM/363/69.DAT` | 23296 | unknown |
| 67933 | `ROM/363/70.DAT` | 23296 | unknown |
| 67934 | `ROM/363/71.DAT` | 19200 | unknown |
| 67935 | `ROM/363/72.DAT` | 19200 | unknown |
| 67936 | `ROM/364/110.DAT` | 2816 | unknown |
| 67937 | `ROM/364/111.DAT` | 2816 | unknown |
| 67938 | `ROM/371/62.DAT` | 2464 | unknown |
| 67939 | `ROM/371/63.DAT` | 448 | unknown |
| 67940 | `ROM/371/64.DAT` | 1376 | unknown |
| 67941 | `ROM/373/59.DAT` | 27616 | unknown |
| 67942 | `ROM/373/60.DAT` | 27616 | unknown |
| 67943 | `ROM/376/31.DAT` | 27616 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 2bc56b78e465083b8590a2456ab36b81acfff29cc8b3ed439abd7955db0ceeb5 -->
