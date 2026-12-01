# `Dialog`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `299` files, ids `6420..85634` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 299 / never-used 0 / unknown 0 / seen-unexplained 0` |
| **Readers** | `0x1008A7D0`<br>`0x1008A890`<br>`0x10096220`<br>`0x10096250`<br>`0x10096410`<br>`0x100AE1E0` |
<!-- xidats:generated:end info -->

## Description

These are localized event-message resources selected by zone or event-message number. During zone entry, September `0x1008A7D0` maps the zone number to a localized resource id, reads that DAT, and stores its buffer for event-message lookup. `0x100AE1E0` maps event-message file numbers through the same localized resource groups and requests a read; when the requested id matches the zone resource, the existing buffer is reused.

The localized buffer is an offset table followed by record bytes. The category-8 accessor at `0x10096410` passes this buffer to `0x10096220`, which resolves a signed record index to a pointer inside the file. The record bytes are passed to the requesting text path.

## Layout

| **header-size** | `4` |

The fixed prefix is four bytes. It is followed by a variable-length table of little-endian record-start offsets and then the concatenated record bytes. Offset entries are relative to the address at byte `4`. The first entry gives the byte length of the offset table; the reader derives the greatest record index from it. The table is variable-length, so the generated census below describes the fixed prefix and the parsing section describes the tail.

```cpp
struct DialogFilePrefix {
    uint8_t unreadPrefix[3];
    uint8_t descrambleMarker;
    // Variable tail: uint32_t recordStartOffsets[lastRecordIndex + 1];
    // Followed by the concatenated record bytes.
};
```

## Fields

### unreadPrefix

Bytes at offsets `0..2`; their meaning is unverified. The client never reads these bytes in the listed readers. `0x1008A890` tests only offset `3`, and `0x10096220`, `0x10096250`, and `0x10096410` use the offset table at or after offset `4`. Across all 299 files, this three-byte value has 279 distinct values; its bytes range from `0` to `255`. The most common values are `CCAC0C` (6 files), `000000` (5), and `90D00C` (3).

### descrambleMarker

The byte at offset `3`. `0x1008A890` branches on this byte: when it is `0x10`, the reader XORs every byte from offset `4` to the end of the file with `0x80`, then clears the marker. For any other value it leaves the buffer unchanged. Across all 299 files, the value is `0` in 5 files and `0x10` in 294 files.

### recordStartOffsets

This variable-length array starts at offset `4`; entries are little-endian `uint32_t` values relative to the address at offset `4`. Its first entry is also the byte length of the offset table. `0x10096250` reads that first entry and returns `(entry - 4) >> 2`, which `0x10096220` uses as the greatest valid record index. For a requested index, `0x10096220` reads its offset, adds it to the address at offset `4`, and returns that record's start. `0x10096410` supplies the localized event-message buffer to this lookup. The array length varies by file, so its entries are described by the parser below rather than as a fixed-size field in the generated census.

### recordBytes

The concatenated bytes after the offset table. Each record starts at `file + 4 + recordStartOffsets[index]`; the next entry gives the next record's start, and the last record runs to the file end. `0x10096220` returns a pointer to the selected record bytes; `0x1008A890` descrambles them with the rest of the bytes from offset `4` when the marker is `0x10`. The generated census covers the fixed prefix; it does not classify these variable-length bytes as scalar fields.

## Census
<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`299` of `299` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `DialogFilePrefix` | once at file offset 0 | 299 | 299 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `unreadPrefix` | `uint8_t[3]` | +0x00 | widely variable | 279 distinct; element values 0 .. 255 (0xFF); most common `CCAC0C` ×6, `000000` ×5, `90D00C` ×3 |
| `descrambleMarker` | `uint8_t` | +0x03 | small set (2 values) | `0` ×5, `16 (0x10)` ×294; every value a multiple of 16; bits set: 4 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `unreadPrefix` | `DialogFilePrefix` | offset 0: not matched (every plain register read would match) |
| `descrambleMarker` | `DialogFilePrefix` | `0x1008A890` (+0x3 at 0x1008A895) |

Readers decoded: `0x1008A7D0`, `0x1008A890`, `0x10096220`, `0x10096250`, `0x10096410`, `0x100AE1E0`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

All table entries are little-endian. The file's first four bytes are not descrambled; the marker is byte `3`. If it equals `0x10`, XOR bytes from offset `4` through end-of-file with `0x80`, matching September `0x1008A890`. An all-zero four-byte file has no offset table. For a table-bearing file, read the first offset at byte `4`; its value is the offset-table length. The last valid index is `(firstOffset - 4) / 4`, and there are `lastIndex + 1` start-offset entries. Each entry is relative to byte `4`; the final record ends at the file length.

This C# sample parses records from `ROM3/2/11.DAT` after reading it from the game data directory:

```csharp
using System.Buffers.Binary;

static uint ReadU32(byte[] bytes, int at) =>
    BinaryPrimitives.ReadUInt32LittleEndian(bytes.AsSpan(at, 4));

static List<ReadOnlyMemory<byte>> ReadDialogRecords(string path)
{
    var bytes = File.ReadAllBytes(path);
    if (bytes.Length == 4)
        return new();

    if (bytes[3] == 0x10)
    {
        for (var at = 4; at < bytes.Length; at++)
            bytes[at] ^= 0x80;
        bytes[3] = 0;
    }

    var firstOffset = ReadU32(bytes, 4);
    var lastIndex = checked((int)((firstOffset - 4) / 4));
    var records = new List<ReadOnlyMemory<byte>>(lastIndex + 1);
    for (var index = 0; index <= lastIndex; index++)
    {
        var start = checked(4 + (int)ReadU32(bytes, 4 + index * 4));
        var end = index == lastIndex
            ? bytes.Length
            : checked(4 + (int)ReadU32(bytes, 4 + (index + 1) * 4));
        records.Add(bytes.AsMemory(start, end - start));
    }
    return records;
}
```

## Readers
<!-- xidats:generated:begin readers -->
- `0x1008A7D0`
- `0x1008A890`
- `0x10096220`
- `0x10096250`
- `0x10096410`
- `0x100AE1E0`
<!-- xidats:generated:end readers -->

- `0x1008A7D0` maps the zone number to a localized resource id, reads the DAT, and passes its buffer to the descrambler.
- `0x1008A890` applies the marker-controlled XOR to bytes after the four-byte prefix.
- `0x10096250` derives the greatest valid record index from the first table offset.
- `0x10096220` bounds-checks a signed index and returns the corresponding record pointer.
- `0x10096410` supplies the current localized event-message buffer to the record lookup.
- `0x100AE1E0` maps an event-message file number to a localized resource id and either reuses the current buffer or queues the file read.


## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 6420 | `ROM3/2/10.DAT` | 4 | mapped |
| 6421 | `ROM3/2/11.DAT` | 835120 | mapped |
| 6422 | `ROM3/2/12.DAT` | 853048 | mapped |
| 6423 | `ROM3/2/13.DAT` | 834304 | mapped |
| 6424 | `ROM3/2/14.DAT` | 915628 | mapped |
| 6425 | `ROM3/2/15.DAT` | 899116 | mapped |
| 6426 | `ROM3/2/16.DAT` | 849712 | mapped |
| 6427 | `ROM3/2/17.DAT` | 890744 | mapped |
| 6428 | `ROM3/2/18.DAT` | 859144 | mapped |
| 6429 | `ROM3/2/19.DAT` | 842688 | mapped |
| 6430 | `ROM3/2/20.DAT` | 853328 | mapped |
| 6431 | `ROM3/2/21.DAT` | 896124 | mapped |
| 6432 | `ROM3/2/22.DAT` | 826880 | mapped |
| 6433 | `ROM3/2/23.DAT` | 876468 | mapped |
| 6434 | `ROM3/2/24.DAT` | 832336 | mapped |
| 6435 | `ROM/23/80.DAT` | 913700 | mapped |
| 6436 | `ROM3/2/26.DAT` | 830672 | mapped |
| 6437 | `ROM3/2/27.DAT` | 849228 | mapped |
| 6438 | `ROM3/2/28.DAT` | 830672 | mapped |
| 6439 | `ROM3/2/29.DAT` | 849292 | mapped |
| 6440 | `ROM3/2/30.DAT` | 830672 | mapped |
| 6441 | `ROM3/2/31.DAT` | 849256 | mapped |
| 6442 | `ROM3/2/32.DAT` | 826396 | mapped |
| 6443 | `ROM3/2/33.DAT` | 852648 | mapped |
| 6444 | `ROM3/2/34.DAT` | 921516 | mapped |
| 6445 | `ROM3/2/35.DAT` | 930880 | mapped |
| 6446 | `ROM3/2/36.DAT` | 1265776 | mapped |
| 6447 | `ROM3/2/37.DAT` | 836868 | mapped |
| 6448 | `ROM3/2/38.DAT` | 834732 | mapped |
| 6449 | `ROM3/2/39.DAT` | 863168 | mapped |
| 6450 | `ROM3/2/40.DAT` | 861704 | mapped |
| 6451 | `ROM3/2/41.DAT` | 855688 | mapped |
| 6452 | `ROM3/2/42.DAT` | 875404 | mapped |
| 6453 | `ROM3/2/43.DAT` | 846216 | mapped |
| 6454 | `ROM3/2/44.DAT` | 840696 | mapped |
| 6455 | `ROM3/2/45.DAT` | 857856 | mapped |
| 6456 | `ROM3/2/46.DAT` | 867996 | mapped |
| 6457 | `ROM3/2/47.DAT` | 828456 | mapped |
| 6458 | `ROM3/2/48.DAT` | 828476 | mapped |
| 6459 | `ROM3/2/49.DAT` | 830712 | mapped |
| 6460 | `ROM3/2/50.DAT` | 830712 | mapped |
| 6461 | `ROM3/2/51.DAT` | 830712 | mapped |
| 6462 | `ROM3/2/52.DAT` | 830920 | mapped |
| 6463 | `ROM3/2/53.DAT` | 902296 | mapped |
| 6464 | `ROM3/2/54.DAT` | 851456 | mapped |
| 6465 | `ROM/23/110.DAT` | 917488 | mapped |
| 6466 | `ROM4/0/119.DAT` | 825800 | mapped |
| 6467 | `ROM4/0/120.DAT` | 825780 | mapped |
| 6468 | `ROM4/0/121.DAT` | 914132 | mapped |
| 6469 | `ROM4/0/122.DAT` | 4 | mapped |

249 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked c1fbb6e65f768ce65f0bbc9614f7d5d3e39dd8987dfa872e73f125bf31140ba6 -->
