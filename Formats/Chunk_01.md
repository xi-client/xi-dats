# Resource group (chunk type 0x01)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 48358 files under 82790 file IDs, from 0 to 109530 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 48 to 15495456 bytes |
| **Chunks** | 95985 |
<!-- xidats:generated:end info -->

## What it is

This record opens a named group inside a [resource container](../Basics/ResourceContainer.md).
Groups put related textures, models, motions, and effects in one searchable tree.
The client builds this tree when loading a resource file; a [group end](Chunk_00.md) closes each group.
Tree searches use the group boundaries to stay within a requested group or skip a group already visited.

## Layout

All integers are little-endian.
Offsets start at the payload, after the shared [16-byte chunk header](../Basics/ResourceContainer.md#layout).
The payload is 16 bytes; the whole record is 32 bytes.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct ResourceGroupPayload {
    uint32_t serializedFileState; // +0x00
    uint32_t resourceId;          // +0x04
    uint32_t searchGeneration;    // +0x08
    uint32_t groupEndCell;        // +0x0C
};
#pragma pack(pop)
```

## Fields

The values cover 97,961 group records in 49,154 distinct DAT paths, including paths without a file ID.
The header has 8,882 distinct four-byte tags, using ASCII bytes `0x20` to `0x7A` without a terminating NUL.
Both header link slots are always zero in the files.
The packed header word is `0x00000101` in 97,768 records, `0x80000101` in 192, and `0x20000101` in one.
All three words encode type `0x01` and a two-unit length; the other bits are described in the shared header.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | serializedFileState | uint32_t | PS2 YmResourceFileHeader names this saved word as reference count (bits 0..19), auto-delete (20), scheduler loading (21), read complete (22), search nesting (23..27), and file type (28..31). | 17 values; listed immediately below |
| +0x04 | resourceId | uint32_t | Initial resource ID; the loader replaces this in a loaded root with its requested file ID or a transient registration ID | 23 values |
| +0x08 | searchGeneration | uint32_t | Marks the last tree search that visited this group | 21 values |
| +0x0C | groupEndCell | uint32_t | Initial handle-cell value; tree construction replaces this with the matching end record's handle | 11 values; these are not file offsets |

**serializedFileState**

Values in the files, with the number of records: `0x00000000` (63,180), `0x0000001B` (1), `0x01F1547C` (1), `0x01FC8A44` (94), `0x02E84768` (1), `0x0745F014` (1), `0x10000000` (165), `0x20000000` (21,765), `0x40000000` (917), `0x40000001` (3), `0x50000000` (1), `0x60000000` (4,537), `0x6F6F543B` (2), `0x80000000` (2), `0xA0000000` (6,850), `0xC0000000` (436), `0xE0000000` (5).

**resourceId**

The loader replaces this initial value in a loaded root. Values in the files, with the number of records: `0x00000000` (97,844), `0x00000065` (1), `0x0000006B` (1), `0x0000006C` (1), `0x0000006E` (1), `0x00000FC4` (94), `0x003B736C` (2), `0x01EF8754` (1), `0x074613F0` (1), `0x14000000` (1), `0x16000000` (1), `0x18000000` (1), `0x19000000` (1), `0x1B000000` (2), `0x1D000000` (1), `0x1E000000` (1), `0x1F000000` (1), `0x40000000` (1), `0x4000007F` (1), `0x4EE84860` (1), `0x52000000` (1), `0x54000000` (1), `0x56000000` (1).

**searchGeneration**

| Value | Meaning | Records |
|---|---|---|
| `0x00000000` | No search generation recorded | 97,848 |
| `0x00000009` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x0000002F` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 2 |
| `0x00A237B0` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x00E70A50` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x00E90140` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x00EAABC0` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x00EC3310` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x00F09C50` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x0100E000` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 93 |
| `0x0107D250` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x010A4F0C` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0x010A77F8` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0x014A237C` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x01F15A68` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x021F7610` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x0290C4F4` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x02BE33E8` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x02BE398C` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x02E84988` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x035AACDC` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |

**groupEndCell**

| Value | Meaning | Records |
|---|---|---|
| `0x00000000` | No end handle recorded | 97,858 |
| `0x008F3130` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0x00A29130` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0x00F8B31C` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0x0108E318` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0x010A1688` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0x010A4F0C` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x010A77F8` | Initial search-generation number; a search compares it with its current generation, then records that generation. | 1 |
| `0x020B032C` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0x414D0412` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 1 |
| `0xE0000080` | Initial end-handle word; tree construction replaces it with the matching group end handle. | 94 |

The loader copies these words to the loaded group at object offsets `+0x30` through `+0x3C`.
Searches compare `searchGeneration` with their current generation number and follow `groupEndCell` to skip a visited subtree.
A registration ID identifies a loaded resource; named-file loads allocate successive negative IDs instead of DAT file IDs.
Stored nonzero values in these fields must not be treated as offsets within the DAT.

## Reading it

1. Walk the shared chunk headers by their encoded lengths.
2. For type `0x01`, read four little-endian words from the 16-byte payload and open a group.
3. Close the innermost group on type `0x00`.
4. Continue to EOF when listing the whole file; the client tree builder stops when its initial root closes.

Run this as `python read.py path/to/file.DAT`; it prints each group and its stored payload values.

```python
import struct
import sys
from pathlib import Path

data = Path(sys.argv[1]).read_bytes()
offset = 0
while offset < len(data):
    if len(data) - offset < 16:
        raise ValueError("short chunk header")
    tag, word = struct.unpack_from("<4sI", data, offset)
    size = ((word >> 7) & 0x7FFFF) * 16
    if size < 16 or offset + size > len(data):
        raise ValueError("invalid chunk length")
    if (word & 0x7F) == 1:
        if size != 32:
            raise ValueError("group record must be 32 bytes")
        fields = struct.unpack_from("<4I", data, offset + 16)
        print(f"{offset:08X} {tag!r}", *(f"0x{v:08X}" for v in fields))
    offset += size
```

## Not known yet

PS2 YmResourceFileHeader defines the word as a 20-bit reference count, auto-delete, scheduler-loading and read-complete flags, a five-bit search nesting value, and a four-bit file type. The saved word remains in the PC record; live PC reference counts and search state have separate fields.
Going by the values, some groups retain saved state from memory. Loading replaces the root resource ID and group end handle. Searches compare the saved generation number with the current search generation.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource class selected by the header type. |
| `0x10071EF0` | Copies the descriptor and payload into the resource object. |
| `0x10073520` | Builds a resource tree and records each group end. |
| `0x10073840` | Links streamed records and records each group end. |
| `0x100730C0` | Reuses a loaded root by file ID or loads it and sets that ID. |
| `0x100732A0` | Finds or loads a root by file ID and stores that ID. |
| `0x100733E0` | Loads a named file and sets the root registration ID. |
| `0x100731D0` | Finds a root by file ID or starts its asynchronous load. |
| `0x10073E70` | Finds a registered group by its resource ID or requests its load. |
| `0x10074310` | Finds a registered root by its resource ID. |
| `0x100723B0` | Compares search generations and follows group end handles to skip visited groups. |
| `0x10072860` | Starts a masked search and marks the containing group with its search generation. |
| `0x10072700` | Compares and updates search generations and skips visited groups. |
| `0x100744C0` | Advances a query through nested groups and end records. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0–3 (4 files) | `ROM/0/0.DAT` to `ROM/0/3.DAT` | 48 to 3753968 |
| 13–21 (9 files) | `ROM/0/13.DAT` to `ROM/0/21.DAT` | 10880 to 16464 |
| 23–27 (5 files) | `ROM/0/23.DAT` to `ROM/0/27.DAT` | 3392 to 73872 |
| 78–83 (6 files) | `ROM/118/111.DAT` to `ROM/118/116.DAT` | 98384 to 4060608 |
| 92 | `ROM/216/123.DAT` | 94160 |
| 100–693 (594 files) | `ROM/0/28.DAT` to `ROM9/6/116.DAT` | 48 to 15495456 |
| 700 | `ROM/0/40.DAT` | 1299696 |
| 1300–1817 (518 files) | `ROM/3/2.DAT` to `ROM/288/85.DAT` | 48 to 1494672 |
| 1823–1824 (2 files) | `ROM/313/36.DAT` to `ROM/313/37.DAT` | 5712 to 290480 |
| 1826–2685 (860 files) | `ROM/258/57.DAT` to `ROM/187/11.DAT` | 48 to 3695280 |
| 2687–3312 (626 files) | `ROM/170/57.DAT` to `ROM/92/108.DAT` | 48 to 1921776 |
| 3400–3821 (422 files) | `ROM/97/97.DAT` to `ROM/383/14.DAT` | 192 to 446896 |
| 3900–4405 (506 files) | `ROM/13/38.DAT` to `ROM/118/118.DAT` | 176 to 404912 |
| 4412–4751 (340 files) | `ROM/15/89.DAT` to `ROM/369/65.DAT` | 48 to 380736 |
| 4912–5191 (280 files) | `ROM/16/41.DAT` to `ROM/173/111.DAT` | 464 to 1072048 |
| 5212–5216 (5 files) | `ROM/17/18.DAT` to `ROM/17/22.DAT` | 48 to 67856 |
| 5312–5541 (230 files) | `ROM/17/23.DAT` to `ROM/18/124.DAT` | 16656 to 263424 |
| 5606–5748 (143 files) | `ROM/282/121.DAT` to `ROM/284/6.DAT` | 262416 to 262416 |
| 7052 | `ROM/27/81.DAT` | 65680 |
| 7072–7076 (5 files) | `ROM/27/82.DAT` to `ROM/27/86.DAT` | 101024 to 1686976 |
| 7080–8862 (1783 files) | `ROM/27/87.DAT` to `ROM/241/113.DAT` | 224 to 99040 |
| 8864–9572 (709 files) | `ROM/378/112.DAT` to `ROM/386/99.DAT` | 256 to 45216 |
| 9574–10252 (679 files) | `ROM/387/88.DAT` to `ROM/32/62.DAT` | 256 to 1678320 |
| 10256–12038 (1783 files) | `ROM/32/63.DAT` to `ROM/241/118.DAT` | 224 to 122000 |
| 12040–12748 (709 files) | `ROM/378/113.DAT` to `ROM/386/101.DAT` | 256 to 45216 |
| 12750–13428 (679 files) | `ROM/387/89.DAT` to `ROM/37/35.DAT` | 256 to 2016880 |
| 13432–15214 (1783 files) | `ROM/37/36.DAT` to `ROM/241/123.DAT` | 224 to 123376 |
| 15216–15924 (709 files) | `ROM/378/114.DAT` to `ROM/386/103.DAT` | 256 to 91536 |
| 15926–16604 (679 files) | `ROM/387/90.DAT` to `ROM/42/8.DAT` | 256 to 1841056 |
| 16608–18390 (1783 files) | `ROM/42/9.DAT` to `ROM/242/0.DAT` | 224 to 97568 |
| 18392–19100 (709 files) | `ROM/378/115.DAT` to `ROM/386/105.DAT` | 256 to 45216 |
| 19102–19780 (679 files) | `ROM/387/91.DAT` to `ROM/46/97.DAT` | 256 to 1688832 |
| 19784–21566 (1783 files) | `ROM/46/98.DAT` to `ROM/242/5.DAT` | 224 to 82768 |
| 21568–22276 (709 files) | `ROM/378/116.DAT` to `ROM/386/107.DAT` | 256 to 45216 |
| 22278–23180 (903 files) | `ROM/387/92.DAT` to `ROM/51/93.DAT` | 256 to 1921856 |
| 23184–24966 (1783 files) | `ROM/51/94.DAT` to `ROM/242/10.DAT` | 224 to 103024 |
| 24968–25676 (709 files) | `ROM/378/117.DAT` to `ROM/386/109.DAT` | 256 to 45216 |
| 25678–26356 (679 files) | `ROM/387/93.DAT` to `ROM/56/63.DAT` | 256 to 2059024 |
| 26360–28142 (1783 files) | `ROM/56/64.DAT` to `ROM/242/15.DAT` | 224 to 98352 |
| 28144–28852 (709 files) | `ROM/378/118.DAT` to `ROM/386/111.DAT` | 256 to 45216 |
| 28854–29916 (1063 files) | `ROM/387/94.DAT` to `ROM/61/34.DAT` | 208 to 774544 |
| 29920–30308 (389 files) | `ROM/61/59.DAT` to `ROM/61/62.DAT` | 208 to 91168 |
| 30312–30700 (389 files) | `ROM/61/86.DAT` to `ROM/61/94.DAT` | 208 to 69600 |
| 30704–31025 (322 files) | `ROM/61/111.DAT` to `ROM4/4/107.DAT` | 48 to 1294400 |
| 31736–31743 (8 files) | `ROM/67/116.DAT` to `ROM/67/123.DAT` | 7232 to 15440 |
| 32104–32922 (819 files) | `ROM/68/76.DAT` to `ROM/74/21.DAT` | 48 to 595104 |
| 32927–33182 (256 files) | `ROM/0/97.DAT` to `ROM/76/20.DAT` | 48 to 182768 |
| 33193 | `ROM/76/28.DAT` | 560 |
| 33227–38608 (5382 files) | `ROM/76/29.DAT` to `ROM/351/61.DAT` | 48 to 908656 |
| 38635–38640 (6 files) | `ROM/90/16.DAT` to `ROM/351/62.DAT` | 9872 to 74720 |
| 38667–38672 (6 files) | `ROM/90/18.DAT` to `ROM/351/63.DAT` | 8336 to 56928 |
| 38699–38704 (6 files) | `ROM/90/20.DAT` to `ROM/351/64.DAT` | 141280 to 580448 |
| 38731–38736 (6 files) | `ROM/90/22.DAT` to `ROM/351/65.DAT` | 7760 to 54976 |
| 38763–38768 (6 files) | `ROM/90/24.DAT` to `ROM/351/66.DAT` | 15104 to 92848 |
| 38795–38800 (6 files) | `ROM/90/26.DAT` to `ROM/351/67.DAT` | 197856 to 903376 |
| 38827–38832 (6 files) | `ROM/90/28.DAT` to `ROM/351/68.DAT` | 23376 to 126464 |
| 38859–38864 (6 files) | `ROM/90/30.DAT` to `ROM/351/69.DAT` | 20032 to 86768 |
| 38891–38896 (6 files) | `ROM/90/32.DAT` to `ROM/351/70.DAT` | 153280 to 809696 |
| 38923–38928 (6 files) | `ROM/90/34.DAT` to `ROM/351/71.DAT` | 26432 to 152288 |
| 38955–38960 (6 files) | `ROM/90/36.DAT` to `ROM/351/72.DAT` | 26000 to 165008 |
| 38987–38992 (6 files) | `ROM/90/38.DAT` to `ROM/351/73.DAT` | 161808 to 666592 |
| 39019–39024 (6 files) | `ROM/90/40.DAT` to `ROM/351/74.DAT` | 17888 to 96176 |
| 39051–39056 (6 files) | `ROM/90/42.DAT` to `ROM/351/75.DAT` | 21856 to 97264 |
| 39083–39088 (6 files) | `ROM/90/44.DAT` to `ROM/351/76.DAT` | 169312 to 772672 |
| 39115–39120 (6 files) | `ROM/90/46.DAT` to `ROM/351/77.DAT` | 21840 to 124304 |
| 39147–39152 (6 files) | `ROM/90/48.DAT` to `ROM/351/78.DAT` | 23296 to 122416 |
| 39179–39184 (6 files) | `ROM/90/50.DAT` to `ROM/351/79.DAT` | 141424 to 731776 |
| 39211–39216 (6 files) | `ROM/90/52.DAT` to `ROM/351/80.DAT` | 7440 to 96784 |
| 39243–39248 (6 files) | `ROM/90/54.DAT` to `ROM/351/81.DAT` | 8464 to 270064 |
| 39275–39298 (24 files) | `ROM/90/56.DAT` to `ROM/326/64.DAT` | 3712 to 304320 |
| 39307–39542 (236 files) | `ROM/90/58.DAT` to `ROM/119/51.DAT` | 67616 to 4315296 |
| 39551 | `ROM/280/15.DAT` | 403904 |
| 39560 | `ROM/324/95.DAT` | 103984 |
| 39631–39758 (128 files) | `ROM/91/17.DAT` to `ROM/92/16.DAT` | 131344 to 131344 |
| 39831–41669 (1839 files) | `ROM/92/17.DAT` to `ROM/31/26.DAT` | 48 to 2446992 |
| 41671–42949 (1279 files) | `ROM/378/119.DAT` to `ROM/36/2.DAT` | 592 to 584848 |
| 42951–44229 (1279 files) | `ROM/378/120.DAT` to `ROM/40/97.DAT` | 416 to 624656 |
| 44231–45509 (1279 files) | `ROM/378/121.DAT` to `ROM/45/70.DAT` | 592 to 687168 |
| 45511–46789 (1279 files) | `ROM/378/122.DAT` to `ROM/50/31.DAT` | 592 to 505232 |
| 46791–48069 (1279 files) | `ROM/378/123.DAT` to `ROM/55/27.DAT` | 592 to 584464 |
| 48071–49349 (1279 files) | `ROM/378/124.DAT` to `ROM/59/125.DAT` | 592 to 637824 |
| 49351–49576 (226 files) | `ROM/378/125.DAT` to `ROM/363/35.DAT` | 10576 to 526512 |
| 49647–51157 (1511 files) | `ROM2/0/73.DAT` to `ROM/262/125.DAT` | 48 to 1095056 |
| 51183–51465 (283 files) | `ROM/10/9.DAT` to `ROM/301/99.DAT` | 176 to 1570240 |
| 51467 | `ROM/304/111.DAT` | 254640 |
| 51469–51470 (2 files) | `ROM/304/113.DAT` to `ROM/306/117.DAT` | 220608 to 222112 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51483–51694 (212 files) | `ROM/171/37.DAT` to `ROM/76/20.DAT` | 48 to 177968 |
| 51795–52736 (942 files) | `ROM4/6/51.DAT` to `ROM/313/68.DAT` | 48 to 4330432 |
| 52739–53263 (525 files) | `ROM/320/79.DAT` to `ROM/380/27.DAT` | 48 to 3687392 |
| 53295–53658 (364 files) | `ROM/284/15.DAT` to `ROM/342/69.DAT` | 1472 to 262416 |
| 54295–54409 (115 files) | `ROM/303/15.DAT` to `ROM/348/119.DAT` | 65808 to 262432 |
| 54412–54444 (33 files) | `ROM/369/31.DAT` to `ROM/377/106.DAT` | 262416 to 1048848 |
| 55295–55464 (170 files) | `ROM/169/11.DAT` to `ROM/170/55.DAT` | 48 to 135600 |
| 55745–55747 (3 files) | `ROM/176/74.DAT` to `ROM/176/76.DAT` | 182176 to 4045984 |
| 56165–56167 (3 files) | `ROM/178/13.DAT` to `ROM/178/15.DAT` | 177840 to 4017008 |
| 56585–56610 (26 files) | `ROM/16/41.DAT` to `ROM/372/36.DAT` | 8416 to 254864 |
| 56614 | `ROM/371/13.DAT` | 50272 |
| 56685–56939 (255 files) | `ROM/10/9.DAT` to `ROM/214/58.DAT` | 320 to 1349488 |
| 56941–57239 (299 files) | `ROM/180/105.DAT` to `ROM/280/51.DAT` | 48 to 88256 |
| 57241–57272 (32 files) | `ROM/174/42.DAT` to `ROM/174/42.DAT` | 48 to 111856 |
| 57305–57336 (32 files) | `ROM/174/43.DAT` to `ROM/174/43.DAT` | 48 to 165520 |
| 57369–57880 (512 files) | `ROM/181/56.DAT` to `ROM/202/37.DAT` | 48 to 716976 |
| 58041–58087 (47 files) | `ROM/191/54.DAT` to `ROM/268/37.DAT` | 157520 to 286176 |
| 58169–58215 (47 files) | `ROM/191/86.DAT` to `ROM/191/86.DAT` | 8688 to 19744 |
| 58297–58343 (47 files) | `ROM/191/108.DAT` to `ROM/191/108.DAT` | 7344 to 20304 |
| 58425–58471 (47 files) | `ROM/192/2.DAT` to `ROM/268/38.DAT` | 161488 to 274384 |
| 58553–58599 (47 files) | `ROM/192/34.DAT` to `ROM/192/34.DAT` | 5648 to 14752 |
| 58681–58727 (47 files) | `ROM/192/56.DAT` to `ROM/192/56.DAT` | 11168 to 21632 |
| 58809–58855 (47 files) | `ROM/192/78.DAT` to `ROM/268/39.DAT` | 158032 to 289632 |
| 58937–58983 (47 files) | `ROM/192/110.DAT` to `ROM/192/110.DAT` | 9792 to 18592 |
| 59065–59111 (47 files) | `ROM/193/4.DAT` to `ROM/193/4.DAT` | 8384 to 16288 |
| 59193–59239 (47 files) | `ROM/193/26.DAT` to `ROM/268/40.DAT` | 162064 to 280512 |
| 59321–59367 (47 files) | `ROM/193/58.DAT` to `ROM/193/58.DAT` | 11168 to 22464 |
| 59449–59495 (47 files) | `ROM/193/80.DAT` to `ROM/193/80.DAT` | 11168 to 25504 |
| 59577–59623 (47 files) | `ROM/193/102.DAT` to `ROM/268/41.DAT` | 144272 to 267552 |
| 59705–59751 (47 files) | `ROM/194/6.DAT` to `ROM/194/6.DAT` | 8528 to 16288 |
| 59833–59879 (47 files) | `ROM/194/28.DAT` to `ROM/194/28.DAT` | 8528 to 16288 |
| 59961–60007 (47 files) | `ROM/194/50.DAT` to `ROM/268/42.DAT` | 160608 to 299648 |
| 60089–60135 (47 files) | `ROM/194/84.DAT` to `ROM/194/84.DAT` | 9008 to 28736 |
| 60217–60263 (47 files) | `ROM/194/108.DAT` to `ROM/194/108.DAT` | 10192 to 28736 |
| 60345–60391 (47 files) | `ROM/195/4.DAT` to `ROM/268/43.DAT` | 162224 to 292880 |
| 60473–60519 (47 files) | `ROM/195/36.DAT` to `ROM/195/36.DAT` | 8144 to 22592 |
| 60601–60647 (47 files) | `ROM/195/58.DAT` to `ROM/195/58.DAT` | 10864 to 18224 |
| 60729–61239 (511 files) | `ROM/13/38.DAT` to `ROM/13/38.DAT` | 176 to 829312 |
| 61241–62806 (1566 files) | `ROM/189/43.DAT` to `ROM/231/37.DAT` | 48 to 630000 |
| 62811–62959 (149 files) | `ROM/239/66.DAT` to `ROM/361/93.DAT` | 48 to 344064 |
| 62962–62983 (22 files) | `ROM/353/116.DAT` to `ROM/384/117.DAT` | 11952 to 318192 |
| 62985 | `ROM/387/22.DAT` | 108240 |
| 62988–62989 (2 files) | `ROM/387/95.DAT` to `ROM/387/87.DAT` | 20336 to 41008 |
| 62991–63066 (76 files) | `ROM/74/41.DAT` to `ROM/74/41.DAT` | 48 to 48 |
| 63323–67610 (4288 files) | `ROM/229/98.DAT` to `ROM/239/63.DAT` | 48 to 1175568 |
| 69411–70329 (919 files) | `ROM/231/38.DAT` to `ROM/352/22.DAT` | 48 to 866096 |
| 70435–70945 (511 files) | `ROM/10/9.DAT` to `ROM/350/55.DAT` | 48 to 773952 |
| 70947–71365 (419 files) | `ROM/280/73.DAT` to `ROM/352/14.DAT` | 48 to 75968 |
| 71368–71438 (71 files) | `ROM/27/103.DAT` to `ROM/27/103.DAT` | 224 to 32400 |
| 71440–71449 (10 files) | `ROM/383/58.DAT` to `ROM/387/6.DAT` | 2272 to 27792 |
| 71458 | `ROM/27/103.DAT` | 224 |
| 71461–71682 (222 files) | `ROM/27/103.DAT` to `ROM/28/8.DAT` | 224 to 163664 |
| 71690–71694 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71696–71707 (12 files) | `ROM/383/63.DAT` to `ROM/28/8.DAT` | 53424 to 59168 |
| 71710–71714 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71716–71838 (123 files) | `ROM/28/8.DAT` to `ROM/28/53.DAT` | 224 to 54384 |
| 71840–71882 (43 files) | `ROM/28/53.DAT` to `ROM/383/25.DAT` | 224 to 31888 |
| 71885–71938 (54 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 224 to 19264 |
| 71941–71942 (2 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71945–71950 (6 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71952–71963 (12 files) | `ROM/383/68.DAT` to `ROM/28/53.DAT` | 16064 to 19264 |
| 71966–71970 (5 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 71972–72094 (123 files) | `ROM/28/53.DAT` to `ROM/28/85.DAT` | 224 to 49472 |
| 72096–72195 (100 files) | `ROM/335/107.DAT` to `ROM/28/85.DAT` | 224 to 70864 |
| 72200–72201 (2 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72204–72206 (3 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72208–72219 (12 files) | `ROM/383/73.DAT` to `ROM/28/85.DAT` | 24304 to 27648 |
| 72222–72226 (5 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 72228–72350 (123 files) | `ROM/28/85.DAT` to `ROM/28/117.DAT` | 256 to 38192 |
| 72352–72450 (99 files) | `ROM/28/117.DAT` to `ROM/383/15.DAT` | 256 to 36560 |
| 72452 | `ROM/28/117.DAT` | 18336 |
| 72455 | `ROM/28/117.DAT` | 18336 |
| 72457–72462 (6 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72464–72475 (12 files) | `ROM/383/78.DAT` to `ROM/28/117.DAT` | 15088 to 20704 |
| 72478–72481 (4 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72484–72665 (182 files) | `ROM/28/117.DAT` to `ROM/349/24.DAT` | 10640 to 74000 |
| 72669–72686 (18 files) | `ROM/354/95.DAT` to `ROM/357/46.DAT` | 14080 to 30240 |
| 72688–72901 (214 files) | `ROM/353/4.DAT` to `ROM/352/15.DAT` | 224 to 66640 |
| 72904–72974 (71 files) | `ROM/32/79.DAT` to `ROM/32/79.DAT` | 224 to 32304 |
| 72976–72985 (10 files) | `ROM/383/83.DAT` to `ROM/387/7.DAT` | 2272 to 28592 |
| 72994 | `ROM/32/79.DAT` | 224 |
| 72997–73218 (222 files) | `ROM/32/79.DAT` to `ROM/32/112.DAT` | 224 to 160800 |
| 73226–73230 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73232–73243 (12 files) | `ROM/383/88.DAT` to `ROM/32/112.DAT` | 53136 to 60704 |
| 73246–73250 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73252–73374 (123 files) | `ROM/32/112.DAT` to `ROM/33/29.DAT` | 224 to 53136 |
| 73376–73418 (43 files) | `ROM/33/29.DAT` to `ROM/383/30.DAT` | 224 to 29424 |
| 73421–73474 (54 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 224 to 19712 |
| 73477–73478 (2 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73481–73486 (6 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73488–73499 (12 files) | `ROM/383/93.DAT` to `ROM/33/29.DAT` | 15872 to 19712 |
| 73502–73506 (5 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 73508–73630 (123 files) | `ROM/33/29.DAT` to `ROM/33/61.DAT` | 224 to 49408 |
| 73632–73731 (100 files) | `ROM/336/1.DAT` to `ROM/33/61.DAT` | 224 to 59424 |
| 73736–73737 (2 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73740–73742 (3 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73744–73755 (12 files) | `ROM/383/98.DAT` to `ROM/33/61.DAT` | 23344 to 26960 |
| 73758–73762 (5 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 73764–73886 (123 files) | `ROM/33/61.DAT` to `ROM/33/93.DAT` | 256 to 36064 |
| 73888–73986 (99 files) | `ROM/33/93.DAT` to `ROM/383/16.DAT` | 256 to 33968 |
| 73988 | `ROM/33/93.DAT` | 17024 |
| 73991 | `ROM/33/93.DAT` | 17024 |
| 73993–73998 (6 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 74000–74011 (12 files) | `ROM/383/103.DAT` to `ROM/33/93.DAT` | 15280 to 19600 |
| 74014–74017 (4 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 74020–74201 (182 files) | `ROM/33/93.DAT` to `ROM/349/26.DAT` | 10640 to 74000 |
| 74205–74222 (18 files) | `ROM/354/96.DAT` to `ROM/357/51.DAT` | 14080 to 30240 |
| 74224–74437 (214 files) | `ROM/353/5.DAT` to `ROM/352/16.DAT` | 224 to 66640 |
| 74440–74510 (71 files) | `ROM/37/52.DAT` to `ROM/37/52.DAT` | 224 to 34416 |
| 74512–74521 (10 files) | `ROM/383/108.DAT` to `ROM/387/8.DAT` | 2272 to 28128 |
| 74530 | `ROM/37/52.DAT` | 224 |
| 74533–74754 (222 files) | `ROM/37/52.DAT` to `ROM/37/84.DAT` | 224 to 165520 |
| 74762–74766 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74768–74779 (12 files) | `ROM/383/113.DAT` to `ROM/37/84.DAT` | 55312 to 62800 |
| 74782–74786 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74788–74910 (123 files) | `ROM/37/84.DAT` to `ROM/38/0.DAT` | 224 to 55312 |
| 74912–74954 (43 files) | `ROM/38/0.DAT` to `ROM/383/35.DAT` | 224 to 33680 |
| 74957–75010 (54 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 224 to 20592 |
| 75013–75014 (2 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75017–75022 (6 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75024–75035 (12 files) | `ROM/383/118.DAT` to `ROM/38/0.DAT` | 16288 to 20592 |
| 75038–75042 (5 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 75044–75166 (123 files) | `ROM/38/0.DAT` to `ROM/38/31.DAT` | 224 to 49392 |
| 75168–75267 (100 files) | `ROM/336/23.DAT` to `ROM/38/31.DAT` | 224 to 71088 |
| 75272–75273 (2 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75276–75278 (3 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75280–75291 (12 files) | `ROM/383/123.DAT` to `ROM/38/31.DAT` | 24336 to 28416 |
| 75294–75298 (5 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 75300–75422 (123 files) | `ROM/38/31.DAT` to `ROM/38/62.DAT` | 256 to 38576 |
| 75424–75522 (99 files) | `ROM/38/62.DAT` to `ROM/383/17.DAT` | 256 to 38704 |
| 75524 | `ROM/38/62.DAT` | 17744 |
| 75527 | `ROM/38/62.DAT` | 17744 |
| 75529–75534 (6 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75536–75547 (12 files) | `ROM/384/0.DAT` to `ROM/38/62.DAT` | 15936 to 21152 |
| 75550–75553 (4 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75556–75737 (182 files) | `ROM/38/62.DAT` to `ROM/349/28.DAT` | 10640 to 74000 |
| 75741–75758 (18 files) | `ROM/354/97.DAT` to `ROM/357/56.DAT` | 14080 to 30240 |
| 75760–75973 (214 files) | `ROM/353/6.DAT` to `ROM/352/17.DAT` | 224 to 66640 |
| 75976–76046 (71 files) | `ROM/42/25.DAT` to `ROM/42/25.DAT` | 224 to 33888 |
| 76048–76057 (10 files) | `ROM/384/5.DAT` to `ROM/387/9.DAT` | 2048 to 28128 |
| 76066 | `ROM/42/25.DAT` | 224 |
| 76069–76290 (222 files) | `ROM/42/25.DAT` to `ROM/42/57.DAT` | 224 to 163200 |
| 76298–76302 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76304–76315 (12 files) | `ROM/384/10.DAT` to `ROM/42/57.DAT` | 53552 to 61712 |
| 76318–76322 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76324–76446 (123 files) | `ROM/42/57.DAT` to `ROM/42/101.DAT` | 224 to 53552 |
| 76448–76490 (43 files) | `ROM/42/101.DAT` to `ROM/383/40.DAT` | 224 to 30672 |
| 76493–76546 (54 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 224 to 19760 |
| 76549–76550 (2 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76553–76558 (6 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76560–76571 (12 files) | `ROM/384/15.DAT` to `ROM/42/101.DAT` | 14944 to 19056 |
| 76574–76578 (5 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 76580–76702 (123 files) | `ROM/42/101.DAT` to `ROM/43/4.DAT` | 224 to 50752 |
| 76704–76803 (100 files) | `ROM/336/45.DAT` to `ROM/43/4.DAT` | 224 to 61680 |
| 76808–76809 (2 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76812–76814 (3 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76816–76827 (12 files) | `ROM/384/20.DAT` to `ROM/43/4.DAT` | 23728 to 28016 |
| 76830–76834 (5 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 76836–76958 (123 files) | `ROM/43/4.DAT` to `ROM/43/35.DAT` | 256 to 35696 |
| 76960–77058 (99 files) | `ROM/43/35.DAT` to `ROM/383/18.DAT` | 256 to 35856 |
| 77060 | `ROM/43/35.DAT` | 17296 |
| 77063 | `ROM/43/35.DAT` | 17296 |
| 77065–77070 (6 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 77072–77083 (12 files) | `ROM/384/25.DAT` to `ROM/43/35.DAT` | 15360 to 20816 |
| 77086–77089 (4 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 77092–77273 (182 files) | `ROM/43/35.DAT` to `ROM/349/30.DAT` | 10640 to 74000 |
| 77277–77294 (18 files) | `ROM/354/98.DAT` to `ROM/357/61.DAT` | 14080 to 30240 |
| 77296–77509 (214 files) | `ROM/353/7.DAT` to `ROM/352/18.DAT` | 224 to 66640 |
| 77512–77582 (71 files) | `ROM/46/114.DAT` to `ROM/46/114.DAT` | 224 to 35872 |
| 77584–77593 (10 files) | `ROM/384/30.DAT` to `ROM/387/10.DAT` | 2496 to 29824 |
| 77602 | `ROM/46/114.DAT` | 224 |
| 77605–77826 (222 files) | `ROM/46/114.DAT` to `ROM/47/18.DAT` | 224 to 130176 |
| 77834–77838 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77840–77851 (12 files) | `ROM/384/35.DAT` to `ROM/47/18.DAT` | 33984 to 42864 |
| 77854–77858 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77860–77982 (123 files) | `ROM/47/18.DAT` to `ROM/47/62.DAT` | 224 to 33984 |
| 77984–78026 (43 files) | `ROM/47/62.DAT` to `ROM/383/45.DAT` | 224 to 24368 |
| 78029–78082 (54 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 224 to 12576 |
| 78085–78086 (2 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78089–78094 (6 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78096–78107 (12 files) | `ROM/384/40.DAT` to `ROM/47/62.DAT` | 9040 to 12208 |
| 78110–78114 (5 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 78116–78238 (123 files) | `ROM/47/62.DAT` to `ROM/47/93.DAT` | 224 to 33248 |
| 78240–78339 (100 files) | `ROM/336/70.DAT` to `ROM/47/93.DAT` | 224 to 50000 |
| 78344–78345 (2 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78348–78350 (3 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78352–78363 (12 files) | `ROM/384/45.DAT` to `ROM/47/93.DAT` | 14240 to 17696 |
| 78366–78370 (5 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 78372–78494 (123 files) | `ROM/47/93.DAT` to `ROM/47/124.DAT` | 256 to 32800 |
| 78496–78594 (99 files) | `ROM/47/124.DAT` to `ROM/383/19.DAT` | 256 to 33600 |
| 78596 | `ROM/47/124.DAT` | 11408 |
| 78599 | `ROM/47/124.DAT` | 11408 |
| 78601–78606 (6 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78608–78619 (12 files) | `ROM/384/50.DAT` to `ROM/47/124.DAT` | 9648 to 15328 |
| 78622–78625 (4 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78628–78809 (182 files) | `ROM/47/124.DAT` to `ROM/349/32.DAT` | 10640 to 74000 |
| 78813–78830 (18 files) | `ROM/354/99.DAT` to `ROM/357/68.DAT` | 14080 to 30240 |
| 78832–79045 (214 files) | `ROM/353/8.DAT` to `ROM/352/19.DAT` | 224 to 66640 |
| 79048–79118 (71 files) | `ROM/51/110.DAT` to `ROM/51/110.DAT` | 224 to 32736 |
| 79120–79129 (10 files) | `ROM/384/55.DAT` to `ROM/387/11.DAT` | 2320 to 28832 |
| 79138 | `ROM/51/110.DAT` | 224 |
| 79141–79362 (222 files) | `ROM/51/110.DAT` to `ROM/52/14.DAT` | 224 to 166976 |
| 79370–79374 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79376–79387 (12 files) | `ROM/384/60.DAT` to `ROM/52/14.DAT` | 53616 to 60256 |
| 79390–79394 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79396–79518 (123 files) | `ROM/52/14.DAT` to `ROM/52/58.DAT` | 224 to 53616 |
| 79520–79562 (43 files) | `ROM/52/58.DAT` to `ROM/383/50.DAT` | 224 to 31120 |
| 79565–79618 (54 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 224 to 19920 |
| 79621–79622 (2 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79625–79630 (6 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79632–79643 (12 files) | `ROM/384/65.DAT` to `ROM/52/58.DAT` | 15872 to 19920 |
| 79646–79650 (5 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 79652–79774 (123 files) | `ROM/52/58.DAT` to `ROM/52/89.DAT` | 224 to 51584 |
| 79776–79875 (100 files) | `ROM/336/94.DAT` to `ROM/52/89.DAT` | 224 to 60992 |
| 79880–79881 (2 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79884–79886 (3 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79888–79899 (12 files) | `ROM/384/70.DAT` to `ROM/52/89.DAT` | 23760 to 27568 |
| 79902–79906 (5 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 79908–80030 (123 files) | `ROM/52/89.DAT` to `ROM/52/120.DAT` | 256 to 36576 |
| 80032–80130 (99 files) | `ROM/52/120.DAT` to `ROM/383/20.DAT` | 256 to 37008 |
| 80132 | `ROM/52/120.DAT` | 17536 |
| 80135 | `ROM/52/120.DAT` | 17536 |
| 80137–80142 (6 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80144–80155 (12 files) | `ROM/384/75.DAT` to `ROM/52/120.DAT` | 15488 to 20848 |
| 80158–80161 (4 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80164–80345 (182 files) | `ROM/52/120.DAT` to `ROM/349/34.DAT` | 10640 to 74000 |
| 80349–80366 (18 files) | `ROM/354/100.DAT` to `ROM/357/73.DAT` | 14080 to 30240 |
| 80368–80581 (214 files) | `ROM/353/9.DAT` to `ROM/352/20.DAT` | 224 to 66640 |
| 80584–80654 (71 files) | `ROM/56/80.DAT` to `ROM/56/80.DAT` | 224 to 31360 |
| 80656–80665 (10 files) | `ROM/384/80.DAT` to `ROM/387/12.DAT` | 1808 to 28128 |
| 80674 | `ROM/56/80.DAT` | 224 |
| 80677–80898 (222 files) | `ROM/56/80.DAT` to `ROM/56/112.DAT` | 224 to 174032 |
| 80906–80910 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80912–80923 (12 files) | `ROM/384/85.DAT` to `ROM/56/112.DAT` | 57264 to 63728 |
| 80926–80930 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80932–81054 (123 files) | `ROM/56/112.DAT` to `ROM/57/28.DAT` | 224 to 57264 |
| 81056–81098 (43 files) | `ROM/57/28.DAT` to `ROM/383/55.DAT` | 224 to 32256 |
| 81101–81154 (54 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 224 to 19312 |
| 81157–81158 (2 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81161–81166 (6 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81168–81179 (12 files) | `ROM/384/90.DAT` to `ROM/57/28.DAT` | 16080 to 19312 |
| 81182–81186 (5 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 81188–81310 (123 files) | `ROM/57/28.DAT` to `ROM/57/59.DAT` | 224 to 52400 |
| 81312–81411 (100 files) | `ROM/336/116.DAT` to `ROM/57/59.DAT` | 224 to 74688 |
| 81416–81417 (2 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81420–81422 (3 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81424–81435 (12 files) | `ROM/384/95.DAT` to `ROM/57/59.DAT` | 26336 to 31056 |
| 81438–81442 (5 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 81444–81566 (123 files) | `ROM/57/59.DAT` to `ROM/57/90.DAT` | 256 to 37152 |
| 81568–81666 (99 files) | `ROM/57/90.DAT` to `ROM/383/21.DAT` | 256 to 36496 |
| 81668 | `ROM/57/90.DAT` | 17888 |
| 81671 | `ROM/57/90.DAT` | 17888 |
| 81673–81678 (6 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81680–81691 (12 files) | `ROM/384/100.DAT` to `ROM/57/90.DAT` | 16752 to 21040 |
| 81694–81697 (4 files) | `ROM/57/90.DAT` to `ROM/57/90.DAT` | 17888 to 17888 |
| 81700–81881 (182 files) | `ROM/57/90.DAT` to `ROM/349/36.DAT` | 10640 to 74000 |
| 81885–81902 (18 files) | `ROM/354/101.DAT` to `ROM/357/78.DAT` | 14080 to 30240 |
| 81904–82003 (100 files) | `ROM/353/10.DAT` to `ROM/314/31.DAT` | 10000 to 66640 |
| 82005–82036 (32 files) | `ROM/306/38.DAT` to `ROM/376/74.DAT` | 16400 to 44240 |
| 82039–82040 (2 files) | `ROM/385/86.DAT` to `ROM/385/87.DAT` | 22112 to 70304 |
| 82042–82158 (117 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 42256 |
| 82160–82259 (100 files) | `ROM/353/11.DAT` to `ROM/314/35.DAT` | 592 to 66640 |
| 82261–82292 (32 files) | `ROM/306/39.DAT` to `ROM/376/76.DAT` | 16400 to 44240 |
| 82295–82296 (2 files) | `ROM/385/88.DAT` to `ROM/385/89.DAT` | 22112 to 70304 |
| 82298–82414 (117 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 54624 |
| 82416–82515 (100 files) | `ROM/353/12.DAT` to `ROM/314/39.DAT` | 592 to 66640 |
| 82517–82548 (32 files) | `ROM/306/40.DAT` to `ROM/376/78.DAT` | 16400 to 44240 |
| 82551–82552 (2 files) | `ROM/385/90.DAT` to `ROM/385/91.DAT` | 22112 to 70304 |
| 82554–82670 (117 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 54624 |
| 82672–82771 (100 files) | `ROM/353/13.DAT` to `ROM/314/43.DAT` | 592 to 66640 |
| 82773–82804 (32 files) | `ROM/306/41.DAT` to `ROM/376/80.DAT` | 16400 to 44240 |
| 82807–82808 (2 files) | `ROM/385/92.DAT` to `ROM/385/93.DAT` | 22112 to 70304 |
| 82810–82926 (117 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 54624 |
| 82928–83027 (100 files) | `ROM/353/14.DAT` to `ROM/314/47.DAT` | 592 to 66640 |
| 83029–83060 (32 files) | `ROM/306/42.DAT` to `ROM/376/82.DAT` | 16400 to 44240 |
| 83063–83064 (2 files) | `ROM/385/94.DAT` to `ROM/385/95.DAT` | 22112 to 70304 |
| 83066–83182 (117 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 54624 |
| 83184–83283 (100 files) | `ROM/353/15.DAT` to `ROM/314/51.DAT` | 592 to 66640 |
| 83285–83316 (32 files) | `ROM/306/43.DAT` to `ROM/376/84.DAT` | 16400 to 44240 |
| 83319–83320 (2 files) | `ROM/385/96.DAT` to `ROM/385/97.DAT` | 22112 to 70304 |
| 83322–83438 (117 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 54624 |
| 83440–83539 (100 files) | `ROM/353/16.DAT` to `ROM/314/55.DAT` | 592 to 66640 |
| 83541–83572 (32 files) | `ROM/306/44.DAT` to `ROM/376/86.DAT` | 16400 to 44240 |
| 83575–83576 (2 files) | `ROM/385/98.DAT` to `ROM/385/99.DAT` | 22112 to 70304 |
| 83578–83694 (117 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 54624 |
| 83696–83793 (98 files) | `ROM/353/17.DAT` to `ROM/306/63.DAT` | 592 to 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83816–83831 (16 files) | `ROM/337/43.DAT` to `ROM/337/58.DAT` | 1291024 to 1966224 |
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
| 84591–84593 (3 files) | `ROM/309/11.DAT` to `ROM/306/64.DAT` | 48 to 1673088 |
| 84606–84609 (4 files) | `ROM/332/100.DAT` to `ROM/351/59.DAT` | 48 to 48 |
| 84616–84631 (16 files) | `ROM/337/43.DAT` to `ROM/337/58.DAT` | 1291024 to 1966224 |
| 84691–84720 (30 files) | `ROM9/6/117.DAT` to `ROM/306/55.DAT` | 48 to 1697520 |
| 84722–84736 (15 files) | `ROM/362/19.DAT` to `ROM5/9/107.DAT` | 48 to 2066112 |
| 86791–87373 (583 files) | `ROM/13/38.DAT` to `ROM/387/5.DAT` | 48 to 718864 |
| 87815 | `ROM9/0/1.DAT` | 543424 |
| 87825–88069 (245 files) | `ROM/293/99.DAT` to `ROM/295/80.DAT` | 48 to 510864 |
| 88547–88581 (35 files) | `ROM/295/85.DAT` to `ROM/295/112.DAT` | 5728 to 16064 |
| 89059–89093 (35 files) | `ROM/295/117.DAT` to `ROM/296/16.DAT` | 5488 to 14544 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 90083–90117 (35 files) | `ROM/296/53.DAT` to `ROM/296/80.DAT` | 5536 to 17920 |
| 90595–90629 (35 files) | `ROM/296/85.DAT` to `ROM/296/112.DAT` | 7008 to 33456 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 91619–91653 (35 files) | `ROM/297/21.DAT` to `ROM/297/48.DAT` | 6544 to 18592 |
| 92131–92165 (35 files) | `ROM/297/53.DAT` to `ROM/297/80.DAT` | 7696 to 15552 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 93155–93189 (35 files) | `ROM/297/117.DAT` to `ROM/298/16.DAT` | 6880 to 23776 |
| 93667–93701 (35 files) | `ROM/298/21.DAT` to `ROM/298/48.DAT` | 7584 to 23488 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 94691–94725 (35 files) | `ROM/298/85.DAT` to `ROM/298/112.DAT` | 4688 to 24368 |
| 95203–95237 (35 files) | `ROM/298/117.DAT` to `ROM/299/16.DAT` | 5616 to 24368 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 96227–96261 (35 files) | `ROM/299/56.DAT` to `ROM/299/90.DAT` | 6816 to 20352 |
| 96739–96773 (35 files) | `ROM/299/91.DAT` to `ROM/299/125.DAT` | 7168 to 38912 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 97763–97797 (35 files) | `ROM/300/30.DAT` to `ROM/300/57.DAT` | 8144 to 14176 |
| 98275–98309 (35 files) | `ROM/300/62.DAT` to `ROM/300/89.DAT` | 9024 to 18224 |
| 98787–100028 (1242 files) | `ROM/27/103.DAT` to `ROM/310/13.DAT` | 224 to 2131392 |
| 100035–100099 (65 files) | `ROM/341/100.DAT` to `ROM/380/3.DAT` | 13552 to 1460800 |
| 100497 | `ROM/349/120.DAT` | 48192 |
| 100507–100519 (13 files) | `ROM/321/64.DAT` to `ROM/378/110.DAT` | 5776 to 53440 |
| 100539–101093 (555 files) | `ROM/333/52.DAT` to `ROM/342/34.DAT` | 1048848 to 1049856 |
| 101139–101693 (555 files) | `ROM/333/93.DAT` to `ROM/342/67.DAT` | 1048848 to 1049856 |
| 101739–101904 (166 files) | `ROM/345/47.DAT` to `ROM/384/107.DAT` | 40208 to 2489872 |
| 102239–102487 (249 files) | `ROM/339/41.DAT` to `ROM/378/108.DAT` | 48 to 758400 |
| 102705–102737 (33 files) | `ROM/351/100.DAT` to `ROM/372/17.DAT` | 50240 to 548352 |
| 102739–102743 (5 files) | `ROM/375/105.DAT` to `ROM/384/109.DAT` | 206624 to 483536 |
| 102768 | `ROM/351/104.DAT` | 222080 |
| 102962–103024 (63 files) | `ROM/27/103.DAT` to `ROM/27/103.DAT` | 224 to 224 |
| 103026–103088 (63 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 103090–103152 (63 files) | `ROM/28/53.DAT` to `ROM/28/53.DAT` | 16448 to 16448 |
| 103154–103216 (63 files) | `ROM/28/85.DAT` to `ROM/28/85.DAT` | 24832 to 24832 |
| 103218–103280 (63 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 103282–103344 (63 files) | `ROM/32/79.DAT` to `ROM/32/79.DAT` | 224 to 224 |
| 103346–103408 (63 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 103410–103472 (63 files) | `ROM/33/29.DAT` to `ROM/33/29.DAT` | 16480 to 16480 |
| 103474–103536 (63 files) | `ROM/33/61.DAT` to `ROM/33/61.DAT` | 24528 to 24528 |
| 103538–103600 (63 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 103602–103664 (63 files) | `ROM/37/52.DAT` to `ROM/37/52.DAT` | 224 to 224 |
| 103666–103728 (63 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 103730–103792 (63 files) | `ROM/38/0.DAT` to `ROM/38/0.DAT` | 16864 to 16864 |
| 103794–103856 (63 files) | `ROM/38/31.DAT` to `ROM/38/31.DAT` | 25088 to 25088 |
| 103858–103920 (63 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 103922–103984 (63 files) | `ROM/42/25.DAT` to `ROM/42/25.DAT` | 224 to 224 |
| 103986–104048 (63 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 104050–104112 (63 files) | `ROM/42/101.DAT` to `ROM/42/101.DAT` | 16512 to 16512 |
| 104114–104176 (63 files) | `ROM/43/4.DAT` to `ROM/43/4.DAT` | 25056 to 25056 |
| 104178–104240 (63 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 104242–104304 (63 files) | `ROM/46/114.DAT` to `ROM/46/114.DAT` | 224 to 224 |
| 104306–104368 (63 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 104370–104432 (63 files) | `ROM/47/62.DAT` to `ROM/47/62.DAT` | 9040 to 9040 |
| 104434–104496 (63 files) | `ROM/47/93.DAT` to `ROM/47/93.DAT` | 14368 to 14368 |
| 104498–104560 (63 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 104562–104624 (63 files) | `ROM/51/110.DAT` to `ROM/51/110.DAT` | 224 to 224 |
| 104626–104688 (63 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 104690–104752 (63 files) | `ROM/52/58.DAT` to `ROM/52/58.DAT` | 16480 to 16480 |
| 104754–104816 (63 files) | `ROM/52/89.DAT` to `ROM/52/89.DAT` | 24528 to 24528 |
| 104818–104880 (63 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 104882–104944 (63 files) | `ROM/56/80.DAT` to `ROM/56/80.DAT` | 224 to 224 |
| 104946–105008 (63 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 105010–105072 (63 files) | `ROM/57/28.DAT` to `ROM/57/28.DAT` | 16128 to 16128 |
| 105074–105136 (63 files) | `ROM/57/59.DAT` to `ROM/57/59.DAT` | 26336 to 26336 |
| 105138–105248 (111 files) | `ROM/57/90.DAT` to `ROM/31/26.DAT` | 592 to 31328 |
| 105252–105253 (2 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 105255–105275 (21 files) | `ROM/108/124.DAT` to `ROM/387/73.DAT` | 592 to 25248 |
| 105278–105280 (3 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 105283–105284 (2 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 105286–105484 (199 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 105486–105499 (14 files) | `ROM/385/30.DAT` to `ROM/385/30.DAT` | 10800 to 10800 |
| 105501–105548 (48 files) | `ROM/370/94.DAT` to `ROM/36/2.DAT` | 592 to 31328 |
| 105552–105553 (2 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 105555–105575 (21 files) | `ROM/110/43.DAT` to `ROM/387/74.DAT` | 592 to 25248 |
| 105578–105580 (3 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 105583–105584 (2 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 105586–105784 (199 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 105786–105799 (14 files) | `ROM/385/31.DAT` to `ROM/385/31.DAT` | 10800 to 10800 |
| 105801–105848 (48 files) | `ROM/370/95.DAT` to `ROM/40/97.DAT` | 592 to 31328 |
| 105852–105853 (2 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 105855–105875 (21 files) | `ROM/111/90.DAT` to `ROM/387/75.DAT` | 592 to 25248 |
| 105878–105880 (3 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 105883–105884 (2 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 105886–106084 (199 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 106086–106099 (14 files) | `ROM/385/32.DAT` to `ROM/385/32.DAT` | 10800 to 10800 |
| 106101–106148 (48 files) | `ROM/370/96.DAT` to `ROM/45/70.DAT` | 592 to 31328 |
| 106152–106153 (2 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 106155–106175 (21 files) | `ROM/112/125.DAT` to `ROM/387/76.DAT` | 592 to 25248 |
| 106178–106180 (3 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 106183–106184 (2 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 106186–106384 (199 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 106386–106399 (14 files) | `ROM/385/33.DAT` to `ROM/385/33.DAT` | 10800 to 10800 |
| 106401–106448 (48 files) | `ROM/370/97.DAT` to `ROM/50/31.DAT` | 592 to 31328 |
| 106452–106453 (2 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 106455–106475 (21 files) | `ROM/114/38.DAT` to `ROM/387/77.DAT` | 592 to 25248 |
| 106478–106480 (3 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 106483–106484 (2 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 106486–106684 (199 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 106686–106699 (14 files) | `ROM/385/34.DAT` to `ROM/385/34.DAT` | 10800 to 10800 |
| 106701–106748 (48 files) | `ROM/370/98.DAT` to `ROM/55/27.DAT` | 592 to 31328 |
| 106752–106753 (2 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 106755–106775 (21 files) | `ROM/115/85.DAT` to `ROM/387/78.DAT` | 592 to 25248 |
| 106778–106780 (3 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 106783–106784 (2 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 106786–106984 (199 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 106986–106999 (14 files) | `ROM/385/35.DAT` to `ROM/385/35.DAT` | 10800 to 10800 |
| 107001–107048 (48 files) | `ROM/370/99.DAT` to `ROM/59/125.DAT` | 592 to 31328 |
| 107052–107053 (2 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 107055–107075 (21 files) | `ROM/116/126.DAT` to `ROM/387/79.DAT` | 592 to 25248 |
| 107078–107080 (3 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 107083–107084 (2 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 107086–107284 (199 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 107286–107299 (14 files) | `ROM/385/36.DAT` to `ROM/385/36.DAT` | 10800 to 10800 |
| 107301–107346 (46 files) | `ROM/370/100.DAT` to `ROM/382/120.DAT` | 10560 to 31328 |
| 107355–107375 (21 files) | `ROM/29/36.DAT` to `ROM/387/80.DAT` | 10560 to 38416 |
| 107386–107584 (199 files) | `ROM/29/24.DAT` to `ROM/29/24.DAT` | 12240 to 12240 |
| 107586–107599 (14 files) | `ROM/29/21.DAT` to `ROM/29/21.DAT` | 11792 to 11792 |
| 107601–107646 (46 files) | `ROM/370/101.DAT` to `ROM/382/121.DAT` | 10560 to 31328 |
| 107655–107675 (21 files) | `ROM/34/12.DAT` to `ROM/387/81.DAT` | 10560 to 38416 |
| 107686–107884 (199 files) | `ROM/34/0.DAT` to `ROM/34/0.DAT` | 11904 to 11904 |
| 107886–107899 (14 files) | `ROM/33/125.DAT` to `ROM/33/125.DAT` | 11792 to 11792 |
| 107901–107946 (46 files) | `ROM/370/102.DAT` to `ROM/382/122.DAT` | 10560 to 31328 |
| 107955–107975 (21 files) | `ROM/38/108.DAT` to `ROM/387/82.DAT` | 10560 to 38416 |
| 107986–108184 (199 files) | `ROM/38/96.DAT` to `ROM/38/96.DAT` | 12192 to 12192 |
| 108186–108199 (14 files) | `ROM/38/93.DAT` to `ROM/38/93.DAT` | 11792 to 11792 |
| 108201–108246 (46 files) | `ROM/370/103.DAT` to `ROM/382/123.DAT` | 10560 to 31328 |
| 108255–108275 (21 files) | `ROM/43/81.DAT` to `ROM/387/83.DAT` | 10560 to 38416 |
| 108286–108484 (199 files) | `ROM/43/69.DAT` to `ROM/43/69.DAT` | 12192 to 12192 |
| 108486–108499 (14 files) | `ROM/43/66.DAT` to `ROM/43/66.DAT` | 11792 to 11792 |
| 108501–108546 (46 files) | `ROM/370/104.DAT` to `ROM/382/124.DAT` | 10560 to 31328 |
| 108555–108575 (21 files) | `ROM/48/42.DAT` to `ROM/387/84.DAT` | 10560 to 38416 |
| 108586–108784 (199 files) | `ROM/48/30.DAT` to `ROM/48/30.DAT` | 11904 to 11904 |
| 108786–108799 (14 files) | `ROM/48/27.DAT` to `ROM/48/27.DAT` | 11792 to 11792 |
| 108801–108846 (46 files) | `ROM/370/105.DAT` to `ROM/382/125.DAT` | 10560 to 31328 |
| 108855–108875 (21 files) | `ROM/53/38.DAT` to `ROM/387/85.DAT` | 10560 to 38416 |
| 108886–109084 (199 files) | `ROM/53/26.DAT` to `ROM/53/26.DAT` | 12192 to 12192 |
| 109086–109099 (14 files) | `ROM/53/23.DAT` to `ROM/53/23.DAT` | 11792 to 11792 |
| 109101–109146 (46 files) | `ROM/370/106.DAT` to `ROM/382/126.DAT` | 10560 to 43552 |
| 109155–109175 (21 files) | `ROM/58/8.DAT` to `ROM/387/86.DAT` | 10560 to 38416 |
| 109186–109384 (199 files) | `ROM/57/124.DAT` to `ROM/57/124.DAT` | 12192 to 12192 |
| 109386–109399 (14 files) | `ROM/57/121.DAT` to `ROM/57/121.DAT` | 11792 to 11792 |
| 109401–109530 (130 files) | `ROM/373/61.DAT` to `ROM/387/72.DAT` | 48 to 58720 |

</details>
<!-- xidats:generated:end files -->
