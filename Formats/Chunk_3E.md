# Vector control points (chunk type 0x3E)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 341 files under 345 file IDs, from 0 to 102469 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 5232 to 15495456 bytes |
| **Chunks** | 769 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds positions for effects, particle tracks, and actor paths.
A spline is a smooth curve through control points.
The client loads these resources with their containing DAT and builds spline channels when first sampled.
[Timeline commands](Chunk_07.md) can drive actors along the path.

## Layout

All integers are little-endian; floats are IEEE 754 binary32.
Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct PathHeader {
    int32_t pointCount;       // +0x00
    uint32_t splineCache;     // +0x04
    uint32_t referenceCount;  // +0x08
    uint32_t storedTail;      // +0x0C
};
struct Point {
    float x;                 // +0x00
    float y;                 // +0x04
    float z;                 // +0x08
    float w;                 // +0x0C
};
#pragma pack(pop)
```

`PathHeader` is followed by `pointCount` points, each 16 bytes.
Every payload has length `16 + 16 * pointCount`; no bytes remain.

## Fields

The numbers cover 776 chunks in 346 physical DAT files.
Their payloads contain 183,216 bytes.

### PathHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `pointCount` | `int32_t` | Number of control-point rows. | `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `28`, `29`, `30`, `31`, `32`, `33`, `34`, `36`, `38`, `39`, `40`, `41`, `42`, `45`, `46`, `51`, `58`, `61`, `404`; points. |
| 0x04 | `splineCache` | `uint32_t` | Runtime cache pointer; cleared during preparation. | `0` = no interpolation cache stored in the file. |
| 0x08 | `referenceCount` | `uint32_t` | Live users of the interpolation cache. | `0` users stored in every file; reaching 0 at runtime releases the cache. |
| 0x0C | `storedTail` | `uint32_t` | Stored in the file; path lookup never reads this word. It is always 0. | `0`. |

### Point

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `x` | `float` | Position component. | -3750.62 to 3747.31 world units; 5,140 distinct values. |
| 0x04 | `y` | `float` | Position component. | -260 to 135.343 world units; 3,599 distinct values. |
| 0x08 | `z` | `float` | Position component. | -2282.48 to 2172.29 world units; 4,777 distinct values. |
| 0x0C | `w` | `float` | Homogeneous position component: 1 makes a four-component matrix transform treat the row as a point; XYZ spline construction omits it. | `1`. |

All point floats are finite; no NaN or infinity occurs.
A point index selects `index % pointCount`: for a path with 4 points, index 4 selects point 0 again.
W = 1 lets a matrix translation move the point; W = 0 would describe a direction, but no stored point uses it.

## Reading it

1. Read the 16-byte path header.
2. Read `pointCount` four-float rows from offset `0x10`.
3. Keep W when editing; use XYZ to build a three-channel path.

```python
import struct
import sys

def chunks(path, wanted):
    data = open(path, 'rb').read()
    pos = 0
    while pos < len(data):
        word = struct.unpack_from('<I', data, pos + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        assert size >= 16 and pos + size <= len(data)
        if word & 127 == wanted:
            yield data[pos + 16:pos + size]
        pos += size

for b in chunks(sys.argv[1], 0x3E):
    count = struct.unpack_from('<i', b)[0]
    assert len(b) == 16 + 16 * count
    for i in range(count):
        print(i, struct.unpack_from('<4f', b, 16 + 16*i))
```

## Not known yet

None.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates this resource for type 0x3E. |
| `0x10071EF0` | Copies header and variable point rows. |
| `0x10063D40` | Clears the interpolation cache. |
| `0x10063C40` | Returns the point selected by index modulo point count. |
| `0x10063C60` | Returns the first inline point for bounds and generator placement. |
| `0x10063C70` | Builds cached XYZ interpolation channels. |
| `0x10063D20` | Samples the three channels. |
| `0x10063C10` | Decrements the reference count and releases an unused cache. |
| `0x10063BF0` | Destroys the cache. |
| `0x1005EAB0` | Advances an actor along this path. |
| `0x1004E8D0` | Retains the spline for generator use. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 |
| 101–103 (3 files) | `ROM3/0/0.DAT` to `ROM3/0/2.DAT` | 6384496 to 11350576 |
| 107–108 (2 files) | `ROM3/0/6.DAT` to `ROM3/0/7.DAT` | 8681120 to 14650688 |
| 124 | `ROM3/0/23.DAT` | 12561088 |
| 140 | `ROM3/5/3.DAT` | 10347104 |
| 160 | `ROM4/0/13.DAT` | 6995904 |
| 165 | `ROM4/0/18.DAT` | 12999872 |
| 181–182 (2 files) | `ROM5/0/1.DAT` to `ROM5/0/2.DAT` | 13339968 to 13375728 |
| 184 | `ROM5/0/4.DAT` | 14566368 |
| 188 | `ROM5/0/8.DAT` | 13864288 |
| 190–191 (2 files) | `ROM5/0/10.DAT` to `ROM5/0/11.DAT` | 12689552 to 15495456 |
| 193 | `ROM5/0/13.DAT` | 9609008 |
| 195 | `ROM5/0/15.DAT` | 11208560 |
| 197–198 (2 files) | `ROM5/0/17.DAT` to `ROM5/0/18.DAT` | 13972448 to 14591856 |
| 201–210 (10 files) | `ROM/0/121.DAT` to `ROM/0/126.DAT` | 9335568 to 14924656 |
| 214–220 (7 files) | `ROM2/0/1.DAT` to `ROM/1/2.DAT` | 10507600 to 13899792 |
| 223–225 (3 files) | `ROM2/0/4.DAT` to `ROM2/0/6.DAT` | 12691136 to 14880896 |
| 265 | `ROM/0/74.DAT` | 8979760 |
| 296 | `ROM/1/16.DAT` | 10756320 |
| 301–303 (3 files) | `ROM2/0/17.DAT` to `ROM2/0/19.DAT` | 5420256 to 5928384 |
| 307 | `ROM2/0/21.DAT` | 5064592 |
| 309 | `ROM2/0/22.DAT` | 5220000 |
| 311–312 (2 files) | `ROM2/0/23.DAT` to `ROM2/12/121.DAT` | 3179616 to 6379744 |
| 320–321 (2 files) | `ROM/1/24.DAT` to `ROM/1/25.DAT` | 6623088 to 6629456 |
| 323–328 (6 files) | `ROM/1/26.DAT` to `ROM/1/30.DAT` | 4575664 to 6653872 |
| 338–341 (4 files) | `ROM/0/78.DAT` to `ROM/0/81.DAT` | 8287312 to 10535952 |
| 345–350 (6 files) | `ROM/1/41.DAT` to `ROM2/0/25.DAT` | 6128784 to 9914576 |
| 495 | `ROM/2/34.DAT` | 711952 |
| 1308 | `ROM/97/58.DAT` | 101888 |
| 1314 | `ROM/97/64.DAT` | 95760 |
| 1690 | `ROM/97/12.DAT` | 771200 |
| 1736 | `ROM/5/71.DAT` | 102848 |
| 1742 | `ROM/5/77.DAT` | 96176 |
| 2507 | `ROM/156/25.DAT` | 1180800 |
| 2848–2852 (5 files) | `ROM/10/56.DAT` to `ROM/10/60.DAT` | 61440 to 77696 |
| 2932–2936 (5 files) | `ROM/11/10.DAT` to `ROM/11/14.DAT` | 65296 to 81680 |
| 3073–3079 (7 files) | `ROM/97/89.DAT` to `ROM/97/95.DAT` | 48176 to 71984 |
| 3085–3086 (2 files) | `ROM/199/40.DAT` to `ROM/199/41.DAT` | 55968 to 85072 |
| 3096 | `ROM/268/31.DAT` | 96304 |
| 3120–3137 (18 files) | `ROM/172/81.DAT` to `ROM/12/27.DAT` | 43200 to 143920 |
| 3141–3143 (3 files) | `ROM/97/13.DAT` to `ROM/97/15.DAT` | 62064 to 78992 |
| 3178–3187 (10 files) | `ROM/12/53.DAT` to `ROM/12/62.DAT` | 31568 to 32784 |
| 3204–3233 (30 files) | `ROM/12/79.DAT` to `ROM/12/108.DAT` | 32672 to 105472 |
| 3239–3252 (14 files) | `ROM/12/114.DAT` to `ROM/12/127.DAT` | 24912 to 25232 |
| 3296 | `ROM/13/37.DAT` | 49616 |
| 3312 | `ROM/92/108.DAT` | 41168 |
| 3445 | `ROM/161/58.DAT` | 92816 |
| 3474 | `ROM/161/87.DAT` | 93088 |
| 3527 | `ROM/162/13.DAT` | 54464 |
| 3647 | `ROM/268/25.DAT` | 80592 |
| 4072 | `ROM/14/42.DAT` | 87360 |
| 4235–4236 (2 files) | `ROM/15/9.DAT` to `ROM/15/10.DAT` | 126048 to 150624 |
| 4282 | `ROM/15/38.DAT` | 102112 |
| 4357 | `ROM/146/122.DAT` | 54448 |
| 4577–4578 (2 files) | `ROM/184/78.DAT` to `ROM/184/79.DAT` | 62096 to 83632 |
| 4628–4631 (4 files) | `ROM/221/75.DAT` to `ROM/224/26.DAT` | 59680 to 116480 |
| 4644 | `ROM/255/46.DAT` | 97984 |
| 4678 | `ROM/265/33.DAT` | 258528 |
| 4690 | `ROM/287/21.DAT` | 77968 |
| 4693 | `ROM/287/72.DAT` | 77792 |
| 4748 | `ROM/332/44.DAT` | 105120 |
| 4961–4962 (2 files) | `ROM/119/91.DAT` to `ROM/119/92.DAT` | 102704 to 149792 |
| 4966 | `ROM/128/97.DAT` | 102896 |
| 5021 | `ROM/16/83.DAT` | 31744 |
| 5024 | `ROM/16/86.DAT` | 16032 |
| 5039 | `ROM/92/124.DAT` | 8368 |
| 5042 | `ROM/95/83.DAT` | 7200 |
| 5059 | `ROM/98/24.DAT` | 33104 |
| 5074 | `ROM2/23/98.DAT` | 39360 |
| 5080 | `ROM2/23/104.DAT` | 49632 |
| 31004–31022 (19 files) | `ROM/62/113.DAT` to `ROM3/0/45.DAT` | 93824 to 1294400 |
| 31024–31025 (2 files) | `ROM4/4/106.DAT` to `ROM4/4/107.DAT` | 970000 to 1004352 |
| 33235 | `ROM/76/37.DAT` | 125792 |
| 33245 | `ROM/76/41.DAT` | 141664 |
| 33291–33292 (2 files) | `ROM/76/64.DAT` to `ROM/76/65.DAT` | 145632 to 275728 |
| 33294 | `ROM/76/67.DAT` | 340160 |
| 33309 | `ROM/76/74.DAT` | 170432 |
| 33339 | `ROM/76/89.DAT` | 219664 |
| 33374 | `ROM/207/64.DAT` | 239504 |
| 33385 | `ROM/100/45.DAT` | 114000 |
| 33406 | `ROM/268/61.DAT` | 510848 |
| 33457 | `ROM/244/61.DAT` | 173616 |
| 34003 | `ROM/78/43.DAT` | 129088 |
| 34013 | `ROM/78/47.DAT` | 143856 |
| 34059–34060 (2 files) | `ROM/78/70.DAT` to `ROM/78/71.DAT` | 149856 to 279936 |
| 34062 | `ROM/78/73.DAT` | 346080 |
| 34077 | `ROM/78/80.DAT` | 175872 |
| 34107 | `ROM/78/95.DAT` | 223776 |
| 34142 | `ROM/207/109.DAT` | 245312 |
| 34153 | `ROM/101/74.DAT` | 117440 |
| 34174 | `ROM/268/76.DAT` | 525360 |
| 34225 | `ROM/244/76.DAT` | 176400 |
| 34771 | `ROM/80/39.DAT` | 130784 |
| 34781 | `ROM/80/43.DAT` | 143248 |
| 34827–34828 (2 files) | `ROM/80/66.DAT` to `ROM/80/67.DAT` | 151424 to 275680 |
| 34830 | `ROM/80/69.DAT` | 347984 |
| 34845 | `ROM/80/76.DAT` | 178656 |
| 34875 | `ROM/80/91.DAT` | 233584 |
| 34910 | `ROM/208/26.DAT` | 254064 |
| 34921 | `ROM/102/103.DAT` | 117104 |
| 34942 | `ROM/268/91.DAT` | 550512 |
| 34993 | `ROM/244/91.DAT` | 177744 |
| 35539 | `ROM/82/38.DAT` | 133744 |
| 35549 | `ROM/82/42.DAT` | 144816 |
| 35595–35596 (2 files) | `ROM/82/65.DAT` to `ROM/82/66.DAT` | 155808 to 288304 |
| 35598 | `ROM/82/68.DAT` | 358208 |
| 35613 | `ROM/82/75.DAT` | 177456 |
| 35643 | `ROM/82/90.DAT` | 226432 |
| 35678 | `ROM/208/71.DAT` | 260016 |
| 35689 | `ROM/104/4.DAT` | 121504 |
| 35710 | `ROM/268/106.DAT` | 534608 |
| 35761 | `ROM/244/106.DAT` | 180096 |
| 36307 | `ROM/84/34.DAT` | 116544 |
| 36317 | `ROM/84/38.DAT` | 136352 |
| 36363–36364 (2 files) | `ROM/84/61.DAT` to `ROM/84/62.DAT` | 121456 to 224912 |
| 36366 | `ROM/84/64.DAT` | 242976 |
| 36381 | `ROM/84/71.DAT` | 153808 |
| 36411 | `ROM/84/86.DAT` | 171200 |
| 36446 | `ROM/208/116.DAT` | 225904 |
| 36457 | `ROM/105/33.DAT` | 106992 |
| 36478 | `ROM/268/121.DAT` | 511936 |
| 36529 | `ROM/244/121.DAT` | 164496 |
| 37075 | `ROM/86/30.DAT` | 128784 |
| 37085 | `ROM/86/34.DAT` | 141376 |
| 37131–37132 (2 files) | `ROM/86/57.DAT` to `ROM/86/58.DAT` | 143424 to 265936 |
| 37134 | `ROM/86/60.DAT` | 313984 |
| 37149 | `ROM/86/67.DAT` | 173280 |
| 37179 | `ROM/86/82.DAT` | 208096 |
| 37214 | `ROM/209/33.DAT` | 243168 |
| 37225 | `ROM/106/62.DAT` | 125264 |
| 37246 | `ROM/269/8.DAT` | 546176 |
| 37297 | `ROM/245/8.DAT` | 174592 |
| 37843 | `ROM/88/26.DAT` | 137424 |
| 37853 | `ROM/88/30.DAT` | 143904 |
| 37899–37900 (2 files) | `ROM/88/53.DAT` to `ROM/88/54.DAT` | 153024 to 285152 |
| 37902 | `ROM/88/56.DAT` | 347424 |
| 37917 | `ROM/88/63.DAT` | 180208 |
| 37947 | `ROM/88/78.DAT` | 213216 |
| 37982 | `ROM/209/78.DAT` | 249088 |
| 37993 | `ROM/107/91.DAT` | 121264 |
| 38014 | `ROM/269/23.DAT` | 546720 |
| 38065 | `ROM/245/23.DAT` | 183360 |
| 39283 | `ROM/5/71.DAT` | 102848 |
| 39290 | `ROM/5/77.DAT` | 96176 |
| 49510–49511 (2 files) | `ROM/118/88.DAT` to `ROM/118/89.DAT` | 187408 to 308288 |
| 50246 | `ROM/119/71.DAT` | 308288 |
| 50251 | `ROM/119/53.DAT` | 187888 |
| 50289 | `ROM/122/96.DAT` | 126848 |
| 50293–50294 (2 files) | `ROM/122/100.DAT` to `ROM/122/101.DAT` | 127328 to 261104 |
| 50327 | `ROM/128/23.DAT` | 188192 |
| 50377 | `ROM/130/85.DAT` | 110576 |
| 50388 | `ROM/135/104.DAT` | 158880 |
| 50851 | `ROM/165/44.DAT` | 158224 |
| 51151 | `ROM7/0/5.DAT` | 210848 |
| 51234 | `ROM3/7/27.DAT` | 238480 |
| 51336 | `ROM/156/117.DAT` | 408144 |
| 51409 | `ROM/165/44.DAT` | 158224 |
| 56592 | `ROM/226/39.DAT` | 49200 |
| 56610 | `ROM/372/36.DAT` | 49200 |
| 60759 | `ROM5/9/61.DAT` | 162848 |
| 67487 | `ROM7/0/51.DAT` | 503664 |
| 67587–67589 (3 files) | `ROM/234/116.DAT` to `ROM/234/118.DAT` | 80160 to 475440 |
| 70523–70525 (3 files) | `ROM/258/36.DAT` to `ROM/258/38.DAT` | 20464 to 79152 |
| 70536 | `ROM/262/20.DAT` | 19184 |
| 70653 | `ROM/316/91.DAT` | 159680 |
| 70931 | `ROM/350/40.DAT` | 12448 |
| 70935 | `ROM/350/44.DAT` | 325040 |
| 83791 | `ROM/309/10.DAT` | 7957280 |
| 83891–83892 (2 files) | `ROM9/0/3.DAT` to `ROM9/0/4.DAT` | 10483984 to 12066608 |
| 83895–83896 (2 files) | `ROM9/0/7.DAT` to `ROM9/0/8.DAT` | 11094912 to 12394176 |
| 83901 | `ROM9/0/13.DAT` | 13424032 |
| 83911 | `ROM9/0/23.DAT` | 10753280 |
| 83915 | `ROM/309/10.DAT` | 7957280 |
| 83926 | `ROM/342/73.DAT` | 12242944 |
| 83935 | `ROM/1/5.DAT` | 6315264 |
| 86948 | `ROM9/8/4.DAT` | 153408 |
| 87028 | `ROM/310/24.DAT` | 111232 |
| 87096 | `ROM/320/106.DAT` | 208176 |
| 87169 | `ROM/322/23.DAT` | 189200 |
| 102469 | `ROM/355/66.DAT` | 5232 |

</details>
<!-- xidats:generated:end files -->
