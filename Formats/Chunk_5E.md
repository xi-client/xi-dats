# Radial actor blur (chunk type 0x5E)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 68 files under 68 file IDs, from 1316 to 102714 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 166288 to 3695280 bytes |
| **Chunks** | 68 |
<!-- xidats:generated:end info -->

## What it is

This chunk gives an actor a radial blur: several shifted copies spread around its rendered image. The client attaches it during actor draw setup and uses it when the actor-effect setting is enabled. It travels with the actor’s model resources in a [resource container](../Basics/ResourceContainer.md).

## Layout

All integers are little-endian; floats are IEEE 754 binary32. Float values below use up to six significant digits. Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md). Record offsets start at each record.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct BlurHeader {
    uint8_t flags;             // +0x00
    uint8_t passCount;         // +0x01
    uint8_t stored[10];        // +0x02
};
struct BlurPass {               // 8 bytes
    float radius;             // +0x00
    uint32_t color;           // +0x04; low to high bytes: R, G, B, A
};
struct BlurSuffix {
    uint32_t storedWord;       // +0x00; payload +0x4C
};
struct ExtendedSuffix {
    float storedFloat;        // +0x00; payload +0x50
    uint8_t padding[12];       // +0x04; payload +0x54
};
#pragma pack(pop)
```

The header occupies 12 bytes. Eight `BlurPass` slots follow at payload +0x0C, regardless of `passCount`. `BlurSuffix` follows at payload +0x4C. The 66 payloads of 96 bytes also contain `ExtendedSuffix` at +0x50; the other two end at +0x50. This accounts for every payload byte.

## Fields

The files contain 68 chunks in 68 physical DAT files. File-ID aliases of one path count once. All stored floats are finite; none is NaN or infinity.

### BlurHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `flags` | `uint8_t` | Actor lighting flags; bits below. | Bit flags: each number is the sum of the masks of the bits that are on. See flags bits below. |
| 0x01 | `passCount` | `uint8_t` | Number of draw passes, including the final unshifted copy. | `4`; `5`; `6`; `7`; `8` passes; the files fill eight slots. |
| 0x02 | `stored` | `uint8_t[10]` | Going by the values, a little-endian 16-bit amount followed by two packed RGB colors. Their units are not established. | Per-byte values immediately below. |

| Byte within `stored` | Values (records) |
|---|---|
| 0 | `100` (2); `144` (56); `157` (2); `194` (3); `200` (5) |
| 1 | `0` (7); `1` (61) |
| 2 | `82` (5); `128` (40); `192` (15); `237` (3); `253` (1); `255` (4) |
| 3 | `0` (4); `82` (5); `128` (40); `192` (15); `224` (3); `240` (1) |
| 4 | `0` (4); `82` (5); `128` (40); `173` (3); `192` (15); `217` (1) |
| 5 | `0` (68) |
| 6 | `40` (5); `128` (55); `253` (4); `255` (4) |
| 7 | `0` (4); `40` (5); `128` (55); `213` (4) |
| 8 | `0` (4); `40` (5); `128` (55); `145` (4) |
| 9 | `0` (68) |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x01` | Saved flag bit; actor lighting and radial-copy drawing never test it. | 68 |
| 1 | `0x02` | Keep render lights; clear disables their light types. | 60 |
| 3 | `0x08` | Saved flag bit; actor lighting and radial-copy drawing never test it. | 66 |
| 2, 4–7 | `0xF4` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, `11 = 0x01 + 0x02 + 0x08`: bit 1 keeps render lights; bits 0 and 3 have no runtime effect. This total occurs in 58 chunks.

### BlurPass

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `radius` | `float` | Screen displacement radius; multiply by 1/16 to get pixels. | `20`; `30`; `32`; `38`; `40`; `42`; `43`; `44`; `45`; `46`; `47`; `48`; `50`; `52`; `54`; `55`; `56`; `58`; `60`; `62`; `65`; `66`; `68`; `69`; `70`; `71`; `72`; `75`; `80`; `87`; `88`; `90`; `95`; `98`; `100`; `110`; `120`; `130`; `140` units of 1/16 pixel; stored values have step 1. |
| 0x04 | `color` | `uint32_t` | RGBA tint in increasing byte order; the client swaps R/B for its draw color. | 92340223 to 2025898176 packed words; R, G, B each range 0 to 255; alpha values below. |

Alpha values across all eight stored slots: `5`; `6`; `8`; `10`; `11`; `12`; `13`; `15`; `16`; `18`; `20`; `22`; `23`; `24`; `25`; `30`; `32`; `33`; `35`; `38`; `39`; `40`; `42`; `45`; `46`; `50`; `51`; `52`; `53`; `55`; `60`; `67`; `120`.

Passes before the last read their slot’s radius and color. Pass `i` uses `angle + (360 * i // passCount)` degrees around the actor image; `//` means integer division. For shifted passes, texture RGB is multiplied by twice the tint RGB; texture alpha is multiplied by four times tint alpha. Tint bytes represent channel values divided by 255. The final pass draws an unshifted copy using texture color and alpha; it does not read its stored radius or color. Slots after `passCount` are also retained without drawing.

### BlurSuffix

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `storedWord` | `uint32_t` | Going by the values, a packed RGB color. Common values are black, neutral gray, light gray, and white. | `0` (8); `2496780` (3); `8421504` (52); `12632256` (4); `16777215` (1) |

### ExtendedSuffix

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `storedFloat` | `float` | Stored in the file; actor lighting and radial-copy drawing never read it. Values are 1 or 5. | `1`; `5`; no runtime unit. |
| 0x04 | `padding` | `uint8_t[12]` | Padding. | Always 0. |

## Reading it

1. Find type 0x5E through the resource-header lengths.
2. Read the 12-byte header and all eight pass slots.
3. Read the stored word, and the extended suffix when the payload is 96 bytes.
4. Draw only `passCount` passes, with the final pass unshifted.

Save this sample as a Python file and pass a DAT path on the command line.

```python
import struct
import sys

def read_dat(path, output=print):
    data = open(path, "rb").read()
    pos = 0
    while pos < len(data):
        if pos + 16 > len(data):
            raise ValueError("Short resource header")
        word = struct.unpack_from("<I", data, pos + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        if size < 16 or pos + size > len(data):
            raise ValueError("Invalid chunk length")
        if word & 0x7F == 0x5e:
            b = data[pos + 16:pos + size]
            assert len(b) in (80, 96)
            flags, count = b[:2]
            passes = list(struct.iter_unpack("<fI", b[12:76]))
            stored_word = struct.unpack_from("<I", b, 76)[0]
            extended = struct.unpack_from("<f", b, 80)[0] if len(b) == 96 else None
            output(("flags", flags, "passes", count, "stored", b[2:12].hex()))
            output((passes, "suffix", stored_word, extended, b[84:].hex()))
        pos += size

if __name__ == "__main__":
    read_dat(sys.argv[1])
```

## Not known yet

Only bit 1 affects actor lighting. Bits 0 and 3 are retained but never tested by lighting or radial-copy drawing.
Stored in the file; actor lighting and radial-copy drawing never read these header or suffix fields. The extra float is 1 or 5.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource selected by the chunk type. |
| `0x10071EF0` | Copies the shared chunk header and payload into resource storage. |
| `0x10038920` | Preparation callback has no payload work. |
| `0x100D6E20` | Finds type 0x5E and attaches its handle for actor drawing. |
| `0x100CB5D0` | Uses flags bit 1 to keep or disable actor lights. |
| `0x10038E10` | Reads pass count, radius, and RGBA tint to draw the radial copies. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 1316–1323 (8 files) | `ROM/97/66.DAT` to `ROM/97/73.DAT` | 511456 to 924768 |
| 1325 | `ROM/159/51.DAT` | 1294336 |
| 1328 | `ROM/313/64.DAT` | 670272 |
| 1330 | `ROM/363/22.DAT` | 1059344 |
| 2072 | `ROM/125/73.DAT` | 1130880 |
| 2079–2080 (2 files) | `ROM/123/10.DAT` to `ROM/119/76.DAT` | 567312 to 874704 |
| 2091–2098 (8 files) | `ROM/97/86.DAT` to `ROM/119/63.DAT` | 511456 to 924768 |
| 2278 | `ROM/142/99.DAT` | 166288 |
| 2295 | `ROM/156/50.DAT` | 393040 |
| 2371–2373 (3 files) | `ROM3/10/30.DAT` to `ROM3/10/32.DAT` | 325632 to 3695280 |
| 2445 | `ROM/259/14.DAT` | 1294384 |
| 2460 | `ROM3/10/45.DAT` | 3115120 |
| 2506 | `ROM/152/61.DAT` | 343952 |
| 2566 | `ROM/156/32.DAT` | 2390096 |
| 2608 | `ROM/159/82.DAT` | 848016 |
| 2777 | `ROM3/8/29.DAT` | 179488 |
| 51817 | `ROM4/1/122.DAT` | 371536 |
| 52500 | `ROM/258/48.DAT` | 1187648 |
| 52521–52522 (2 files) | `ROM/207/10.DAT` to `ROM/213/28.DAT` | 1187584 to 1189152 |
| 52620 | `ROM/250/54.DAT` | 232784 |
| 52696 | `ROM/239/65.DAT` | 276464 |
| 52700–52701 (2 files) | `ROM/257/71.DAT` to `ROM/259/0.DAT` | 276464 to 276464 |
| 52714 | `ROM/302/65.DAT` | 209168 |
| 52749 | `ROM/335/77.DAT` | 452464 |
| 52752 | `ROM/343/3.DAT` | 528016 |
| 52761–52763 (3 files) | `ROM/343/12.DAT` to `ROM/343/14.DAT` | 374800 to 698144 |
| 52906 | `ROM/363/59.DAT` | 1247472 |
| 52916 | `ROM9/1/21.DAT` | 1836096 |
| 52922 | `ROM9/1/27.DAT` | 1123536 |
| 52926 | `ROM/335/63.DAT` | 1415552 |
| 52974–52975 (2 files) | `ROM9/1/79.DAT` to `ROM9/1/80.DAT` | 1162320 to 1380384 |
| 53233–53234 (2 files) | `ROM/343/16.DAT` to `ROM/343/17.DAT` | 1678560 to 3687392 |
| 99988–99992 (5 files) | `ROM/309/101.DAT` to `ROM/309/105.DAT` | 622224 to 2131392 |
| 100001 | `ROM/309/114.DAT` | 612128 |
| 100019 | `ROM/310/4.DAT` | 1794624 |
| 100055–100059 (5 files) | `ROM/346/51.DAT` to `ROM/346/55.DAT` | 247200 to 595904 |
| 102714 | `ROM/352/114.DAT` | 315152 |

</details>
<!-- xidats:generated:end files -->
