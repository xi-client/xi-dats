# Scalar keyframe curves (chunk type 0x19)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 10533 files under 11055 file IDs, from 0 to 109133 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 480 to 15495456 bytes |
| **Chunks** | 231140 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds a scalar curve: a sequence of keyframes, each giving a value at a particular time.
The client uses these curves for camera transitions, moving actors along paths, zone morphing, and animated effects.
The curve loads with its [resource container](../Basics/ResourceContainer.md); the caller selects its four-byte resource name and interpolation rule.
Effect commands use its output for position, scale, texture scrolling, rotation, color, sound level, and timing.

## Layout

Offsets below start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).
Floats are little-endian IEEE 754 binary32.

```cpp
struct CurveKey {
    float time;   // +0x00
    float value;  // +0x04
};                // 0x08 bytes
// CurveKey keys[]; followed by zero padding to the chunk's 16-byte boundary.
```

There is no payload header or stored key count.
Read keys from payload offset zero through the first key whose `time` is `1`.
The chunk ends at `16 * ((typeLengthFlags >> 7) & 0x7FFFF)` bytes from its resource header.
For `N` keys, the payload contains `8*N` key bytes followed by `(-8*N) & 15` padding bytes.

## Fields

The numbers cover 231,140 chunks in 10,533 files addressed by file IDs, counting each path once despite its file-ID aliases.
They contain 1,309,512 keys and 913,728 padding bytes.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | time | float | Normalized position along the curve; `0` starts it and `1` ends it. | 0 to 1, dimensionless; 139,032 distinct values. No NaN or infinity. |
| +0x04 | value | float | Scalar output at this key; position uses model units, scale uses multipliers, and the other conversions are below. | -618.239 to 2771.81; 44,524 distinct values. No NaN or infinity. |
| After last key | padding | uint8_t[] | Zero alignment bytes after the first key whose time is 1, through the chunk boundary; preserve them. | Always 0; absent in 116,924 chunks and 8 bytes in 114,216 chunks. |

Every curve starts at time `0` and ends at time `1`.
Key times never decrease; 2,293 adjacent pairs have equal times.
Curves contain 2 to 69 keys, in integer steps of 1.

### value

The stored output is not restricted to `0..1`.
Color channels multiply the sampled output by `255` (`1 = 255`, full intensity); sound levels multiply it by `127` (`1 = 127`, full requested level). A scale output of 1 keeps the original size; 0 collapses that axis. Position output is a displacement in the model coordinate system.
Rotation callers treat two output units as one full turn, then wrap the result into radians around zero.
Some effect commands replace the first key's value with a runtime starting value for one sample, then restore it.
The payload contains no interpolation selector; camera flags and effect command status select linear or eased sampling.

Unassigned DAT paths contain another 1,178 chunks in 102 files. They follow the same key and padding layout.

## Reading it

1. Walk the container using each resource header's encoded chunk length.
2. For type `0x19`, read consecutive 8-byte time/value pairs after the 16-byte header.
3. Include the key at time `1`, then stop reading keys.
4. Consume the remaining zero padding through the chunk boundary.

For linear sampling, clamp the requested time `x` to `0..1`.
Start with the first two keys and advance while the right key's time is less than `x`.
For endpoints `(t0,v0)` and `(t1,v1)`, return `v1` when `t0 == t1`.
Otherwise return `v0 + u*(v1-v0)`, where `u = (x-t0)/(t1-t0)`.
Eased sampling uses the same segment search, with weight `2*u*u` below `u=0.5` and `1-2*(1-u)*(1-u)` otherwise.
It returns `(1-weight)*v0 + weight*v1`; it does not clamp `x` or handle equal endpoint times separately.

This complete example reads a container and prints every curve, excluding padding.

```python
import pathlib
import struct
import sys

def curves(data):
    at = 0
    while at < len(data):
        if at + 16 > len(data):
            raise ValueError("short resource header")
        word = struct.unpack_from("<I", data, at + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        end = at + size
        if size < 16 or end > len(data):
            raise ValueError("invalid chunk extent")
        if (word & 0x7F) == 0x19:
            keys = []
            p = at + 16
            while p + 8 <= end:
                time, value = struct.unpack_from("<ff", data, p)
                keys.append((time, value))
                p += 8
                if time >= 1:
                    break
            if len(keys) < 2 or keys[0][0] != 0 or keys[-1][0] != 1:
                raise ValueError("invalid curve endpoints")
            if any(a[0] > b[0] for a, b in zip(keys, keys[1:])):
                raise ValueError("decreasing key times")
            if end - p != ((-8 * len(keys)) & 15) or any(data[p:end]):
                raise ValueError("invalid curve padding")
            yield data[at:at + 4], keys
        at = end

if __name__ == "__main__":
    for name, keys in curves(pathlib.Path(sys.argv[1]).read_bytes()):
        print(repr(name), keys)
```

## Not known yet

- In-game activation labels for curve consumers, and the 318 effect references unresolved within their serialized group, parent groups and standing resources. Static consumer mappings are available separately; identical four-byte names are not global identities.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the type-0x19 resource. |
| `0x10071EF0` | Copies the complete chunk into its resource object. |
| `0x100723B0` | Finds a loaded resource by type and four-byte name. |
| `0x10054580` | Preparation callback; no effect. |
| `0x10054590` | Disposal callback; no effect. |
| `0x100545A0` | Resets a curve to two keys: `(0,0)` and `(1,1)`. |
| `0x10054600` | Samples with linear interpolation and clamps input to `0..1`. |
| `0x100548A0` | Samples with quadratic easing within each segment. |
| `0x100545D0` | Samples linearly with a temporary first-value override. |
| `0x100547F0` | Samples with easing and a temporary first-value override. |
| `0x100546A0` | Alternate eased sampler with a temporary first-value override. |
| `0x10054750` | Alternate quadratic eased sampler. |
| `0x10054960` | Walks keys until the terminal time. |
| `0x1003D160` | Samples a named curve for camera transition progress. |
| `0x1005EAB0` | Samples a curve to control actor path progress. |
| `0x1017BAB0` | Uses `max(0, 1-sample)` for a zone element's weather morph value. |
| `0x100496F0` | Samples curves for effect emission timing and initial values. |
| `0x1004A980` | Samples effect curves for transforms, texture scrolling, color, sound, and path progress. |
| `0x1004E4A0` | Samples an unscaled effect value. |
| `0x1004E530` | Samples an unscaled work-area curve. |
| `0x1004E4E0` | Samples with the work key's first-value override. |
| `0x1003DE80` | Samples a rotation with a first-value override and converts it to radians. |
| `0x1003DF10` | Samples a time-of-day rotation and converts it to radians. |
| `0x10047BB0` | Samples a direct rotation and converts it to radians. |
| `0x1004E570` | Multiplies a curve sample by 255 for byte-valued channels. |
| `0x1004E5C0` | Multiplies a curve sample by 127 for sound level. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 |
| 27 | `ROM/0/27.DAT` | 4960 |
| 101–369 (269 files) | `ROM3/0/0.DAT` to `ROM/1/58.DAT` | 730304 to 15495456 |
| 371–459 (89 files) | `ROM/1/60.DAT` to `ROM/2/3.DAT` | 349184 to 2091648 |
| 461–470 (10 files) | `ROM/2/5.DAT` to `ROM/0/40.DAT` | 319184 to 1514832 |
| 477–506 (30 files) | `ROM/0/40.DAT` to `ROM/2/44.DAT` | 701456 to 1427392 |
| 508–530 (23 files) | `ROM/2/46.DAT` to `ROM/0/40.DAT` | 379296 to 1408176 |
| 532 | `ROM/2/66.DAT` | 1347040 |
| 534 | `ROM/2/68.DAT` | 1347040 |
| 536 | `ROM/2/70.DAT` | 1353344 |
| 538–569 (32 files) | `ROM/2/72.DAT` to `ROM/2/100.DAT` | 795344 to 1506608 |
| 571–582 (12 files) | `ROM/2/102.DAT` to `ROM/2/111.DAT` | 341184 to 1394032 |
| 584–591 (8 files) | `ROM/2/113.DAT` to `ROM/2/119.DAT` | 653904 to 1350496 |
| 593–599 (7 files) | `ROM/2/121.DAT` to `ROM/0/40.DAT` | 654352 to 1299696 |
| 604–617 (14 files) | `ROM/0/40.DAT` to `ROM2/15/123.DAT` | 369152 to 5832000 |
| 619 | `ROM2/16/2.DAT` | 7184656 |
| 640–646 (7 files) | `ROM3/0/47.DAT` to `ROM3/3/83.DAT` | 428384 to 10780304 |
| 659–671 (13 files) | `ROM4/5/7.DAT` to `ROM4/0/50.DAT` | 652592 to 5253200 |
| 674–678 (5 files) | `ROM4/4/123.DAT` to `ROM4/4/127.DAT` | 1008960 to 1523136 |
| 680 | `ROM4/5/1.DAT` | 1355680 |
| 684–690 (7 files) | `ROM9/5/48.DAT` to `ROM9/3/85.DAT` | 1405936 to 6255408 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 700 | `ROM/0/40.DAT` | 1299696 |
| 1308–1316 (9 files) | `ROM/97/58.DAT` to `ROM/97/66.DAT` | 76720 to 513472 |
| 1319 | `ROM/97/69.DAT` | 668320 |
| 1326 | `ROM/238/46.DAT` | 1494672 |
| 1351 | `ROM/3/25.DAT` | 77120 |
| 1353–1355 (3 files) | `ROM/3/27.DAT` to `ROM/3/29.DAT` | 34624 to 95936 |
| 1357 | `ROM/142/100.DAT` | 134928 |
| 1428 | `ROM/3/102.DAT` | 256480 |
| 1500–1501 (2 files) | `ROM/4/46.DAT` to `ROM/4/47.DAT` | 317968 to 340736 |
| 1503 | `ROM/4/49.DAT` | 372608 |
| 1513–1516 (4 files) | `ROM/4/59.DAT` to `ROM/4/62.DAT` | 267984 to 462704 |
| 1521 | `ROM/4/67.DAT` | 472256 |
| 1525–1527 (3 files) | `ROM/4/71.DAT` to `ROM/4/73.DAT` | 281952 to 328608 |
| 1531 | `ROM/4/77.DAT` | 363408 |
| 1571 | `ROM/203/121.DAT` | 614320 |
| 1574–1575 (2 files) | `ROM/203/122.DAT` to `ROM/203/123.DAT` | 618032 to 626160 |
| 1578 | `ROM/224/22.DAT` | 190464 |
| 1580–1585 (6 files) | `ROM/172/71.DAT` to `ROM/4/118.DAT` | 190464 to 715616 |
| 1587 | `ROM/4/120.DAT` | 440432 |
| 1589–1591 (3 files) | `ROM/259/11.DAT` to `ROM/160/107.DAT` | 408736 to 571296 |
| 1596–1598 (3 files) | `ROM/4/125.DAT` to `ROM/151/84.DAT` | 50896 to 407200 |
| 1604–1607 (4 files) | `ROM/5/1.DAT` to `ROM/5/1.DAT` | 448544 to 448544 |
| 1614–1615 (2 files) | `ROM/97/80.DAT` to `ROM/97/80.DAT` | 72768 to 72768 |
| 1618 | `ROM/97/81.DAT` | 741888 |
| 1620–1625 (6 files) | `ROM/5/9.DAT` to `ROM/154/107.DAT` | 262224 to 375072 |
| 1627 | `ROM/142/93.DAT` | 59792 |
| 1632–1633 (2 files) | `ROM/5/15.DAT` to `ROM/5/16.DAT` | 481984 to 481984 |
| 1636–1639 (4 files) | `ROM/5/17.DAT` to `ROM/259/1.DAT` | 742304 to 778192 |
| 1641 | `ROM/249/50.DAT` | 502976 |
| 1643–1647 (5 files) | `ROM4/7/119.DAT` to `ROM/5/21.DAT` | 502976 to 1158896 |
| 1673 | `ROM/5/39.DAT` | 277936 |
| 1675 | `ROM/5/39.DAT` | 277936 |
| 1678–1683 (6 files) | `ROM/333/29.DAT` to `ROM/241/84.DAT` | 494448 to 815392 |
| 1688–1691 (4 files) | `ROM/5/46.DAT` to `ROM/148/68.DAT` | 762144 to 800016 |
| 1694–1695 (2 files) | `ROM/150/13.DAT` to `ROM/148/69.DAT` | 762144 to 762144 |
| 1698–1707 (10 files) | `ROM/97/81.DAT` to `ROM/149/115.DAT` | 400720 to 1256192 |
| 1714–1715 (2 files) | `ROM/5/58.DAT` to `ROM/5/59.DAT` | 219824 to 219824 |
| 1720–1721 (2 files) | `ROM/5/62.DAT` to `ROM/224/23.DAT` | 1145728 to 1145760 |
| 1724–1729 (6 files) | `ROM/5/64.DAT` to `ROM/5/67.DAT` | 222128 to 290512 |
| 1732–1743 (12 files) | `ROM/5/69.DAT` to `ROM/5/78.DAT` | 76816 to 583072 |
| 1770 | `ROM/136/29.DAT` | 216832 |
| 1784–1811 (28 files) | `ROM/5/117.DAT` to `ROM/6/16.DAT` | 419216 to 494832 |
| 1817 | `ROM/288/85.DAT` | 1300432 |
| 1908–1911 (4 files) | `ROM/258/58.DAT` to `ROM/146/70.DAT` | 2063968 to 2064032 |
| 1940 | `ROM/97/82.DAT` | 560496 |
| 1942–1943 (2 files) | `ROM/97/84.DAT` to `ROM/97/85.DAT` | 548656 to 548912 |
| 1975 | `ROM/7/22.DAT` | 447680 |
| 1996–1997 (2 files) | `ROM/165/115.DAT` to `ROM3/7/80.DAT` | 429872 to 431376 |
| 1999 | `ROM3/7/81.DAT` | 433040 |
| 2003 | `ROM/7/50.DAT` | 560496 |
| 2007–2011 (5 files) | `ROM/7/54.DAT` to `ROM/7/56.DAT` | 548912 to 554464 |
| 2020–2021 (2 files) | `ROM/7/62.DAT` to `ROM/146/71.DAT` | 67040 to 560752 |
| 2024–2034 (11 files) | `ROM/130/95.DAT` to `ROM/130/105.DAT` | 182016 to 358480 |
| 2039 | `ROM/241/85.DAT` | 624928 |
| 2059 | `ROM/130/107.DAT` | 284016 |
| 2064–2065 (2 files) | `ROM/128/82.DAT` to `ROM/128/83.DAT` | 299648 to 400992 |
| 2067 | `ROM/128/85.DAT` | 280480 |
| 2069 | `ROM/128/87.DAT` | 287312 |
| 2075 | `ROM/125/76.DAT` | 533776 |
| 2078–2079 (2 files) | `ROM/123/9.DAT` to `ROM/123/10.DAT` | 72832 to 874704 |
| 2083 | `ROM/172/74.DAT` | 1850944 |
| 2089–2091 (3 files) | `ROM/7/80.DAT` to `ROM/97/86.DAT` | 514432 to 769680 |
| 2094 | `ROM/119/59.DAT` | 675456 |
| 2099 | `ROM/97/75.DAT` | 929104 |
| 2120 | `ROM/7/101.DAT` | 293424 |
| 2260–2262 (3 files) | `ROM/8/113.DAT` to `ROM/92/102.DAT` | 86496 to 86528 |
| 2265–2269 (5 files) | `ROM/174/64.DAT` to `ROM/241/93.DAT` | 89120 to 89152 |
| 2278 | `ROM/142/99.DAT` | 166288 |
| 2284 | `ROM/146/111.DAT` | 332240 |
| 2294 | `ROM/155/103.DAT` | 436848 |
| 2296 | `ROM/156/110.DAT` | 70064 |
| 2304 | `ROM3/5/23.DAT` | 612032 |
| 2344–2345 (2 files) | `ROM3/7/93.DAT` to `ROM/262/101.DAT` | 47968 to 70448 |
| 2356–2363 (8 files) | `ROM/130/119.DAT` to `ROM/130/126.DAT` | 133264 to 216512 |
| 2372–2373 (2 files) | `ROM3/10/31.DAT` to `ROM3/10/32.DAT` | 1194176 to 3695280 |
| 2377–2380 (4 files) | `ROM3/9/83.DAT` to `ROM/258/109.DAT` | 46784 to 2060336 |
| 2402–2408 (7 files) | `ROM3/5/31.DAT` to `ROM3/5/37.DAT` | 41280 to 303952 |
| 2410–2417 (8 files) | `ROM3/5/38.DAT` to `ROM3/9/38.DAT` | 278400 to 696608 |
| 2419–2424 (6 files) | `ROM3/9/39.DAT` to `ROM3/9/43.DAT` | 521616 to 690608 |
| 2426–2435 (10 files) | `ROM3/9/44.DAT` to `ROM3/8/15.DAT` | 504288 to 705424 |
| 2437–2444 (8 files) | `ROM3/8/16.DAT` to `ROM3/9/51.DAT` | 504256 to 705312 |
| 2451–2452 (2 files) | `ROM3/10/36.DAT` to `ROM/258/59.DAT` | 1422000 to 1422272 |
| 2454 | `ROM3/10/39.DAT` | 1638336 |
| 2457–2458 (2 files) | `ROM/258/61.DAT` to `ROM/258/62.DAT` | 641264 to 641264 |
| 2461–2469 (9 files) | `ROM3/10/46.DAT` to `ROM/258/63.DAT` | 38544 to 38576 |
| 2479–2481 (3 files) | `ROM/150/14.DAT` to `ROM/150/16.DAT` | 514768 to 956912 |
| 2507 | `ROM/156/25.DAT` | 1180800 |
| 2540–2541 (2 files) | `ROM/148/93.DAT` to `ROM/148/94.DAT` | 252384 to 307840 |
| 2543 | `ROM/148/96.DAT` | 331104 |
| 2547–2549 (3 files) | `ROM/148/99.DAT` to `ROM/148/106.DAT` | 107744 to 440544 |
| 2566 | `ROM/156/32.DAT` | 2390096 |
| 2568 | `ROM/156/33.DAT` | 262656 |
| 2571 | `ROM/156/34.DAT` | 171040 |
| 2573–2575 (3 files) | `ROM/156/35.DAT` to `ROM/156/37.DAT` | 127568 to 175888 |
| 2583 | `ROM/156/38.DAT` | 127552 |
| 2585–2587 (3 files) | `ROM/156/39.DAT` to `ROM/156/51.DAT` | 143664 to 221808 |
| 2593–2595 (3 files) | `ROM/156/52.DAT` to `ROM/156/84.DAT` | 180400 to 198304 |
| 2600 | `ROM/156/85.DAT` | 180400 |
| 2602 | `ROM/156/86.DAT` | 180272 |
| 2613–2614 (2 files) | `ROM/161/2.DAT` to `ROM/161/3.DAT` | 72816 to 145200 |
| 2636 | `ROM/158/9.DAT` | 17472 |
| 2639 | `ROM/157/56.DAT` | 112368 |
| 2647–2648 (2 files) | `ROM/156/15.DAT` to `ROM/156/16.DAT` | 398208 to 405664 |
| 2651–2652 (2 files) | `ROM/165/117.DAT` to `ROM/165/118.DAT` | 675296 to 700784 |
| 2655–2658 (4 files) | `ROM3/5/97.DAT` to `ROM/156/42.DAT` | 663648 to 839840 |
| 2664 | `ROM/184/119.DAT` | 1120800 |
| 2667–2678 (12 files) | `ROM3/10/66.DAT` to `ROM3/10/77.DAT` | 986336 to 1025152 |
| 2682–2683 (2 files) | `ROM/222/24.DAT` to `ROM/190/125.DAT` | 17760 to 496752 |
| 2687–2692 (6 files) | `ROM/170/57.DAT` to `ROM/170/62.DAT` | 204224 to 273584 |
| 2800–3087 (288 files) | `ROM/10/8.DAT` to `ROM/263/47.DAT` | 7680 to 291568 |
| 3089–3280 (192 files) | `ROM/168/3.DAT` to `ROM/13/22.DAT` | 16288 to 456672 |
| 3282–3306 (25 files) | `ROM/196/88.DAT` to `ROM/13/31.DAT` | 28736 to 123664 |
| 3309–3312 (4 files) | `ROM/13/34.DAT` to `ROM/92/108.DAT` | 18704 to 41168 |
| 3400–3738 (339 files) | `ROM/97/97.DAT` to `ROM/318/51.DAT` | 2208 to 371424 |
| 3740–3819 (80 files) | `ROM/321/65.DAT` to `ROM/373/58.DAT` | 18704 to 446896 |
| 3901–3915 (15 files) | `ROM/13/39.DAT` to `ROM/13/53.DAT` | 17248 to 199360 |
| 3917–4405 (489 files) | `ROM/13/55.DAT` to `ROM/118/118.DAT` | 13008 to 404912 |
| 4412–4613 (202 files) | `ROM/15/89.DAT` to `ROM/198/2.DAT` | 2448 to 380736 |
| 4615–4698 (84 files) | `ROM/212/27.DAT` to `ROM/287/40.DAT` | 23712 to 346112 |
| 4700–4751 (52 files) | `ROM/287/24.DAT` to `ROM/369/65.DAT` | 19264 to 331680 |
| 4912–4957 (46 files) | `ROM/16/41.DAT` to `ROM/92/122.DAT` | 2400 to 71440 |
| 4959–5036 (78 files) | `ROM/119/89.DAT` to `ROM/16/98.DAT` | 736 to 275632 |
| 5038–5094 (57 files) | `ROM/16/100.DAT` to `ROM2/23/118.DAT` | 1968 to 275088 |
| 5098–5191 (94 files) | `ROM2/23/122.DAT` to `ROM/173/111.DAT` | 22928 to 1072048 |
| 7419 | `ROM/266/123.DAT` | 81536 |
| 7575–7577 (3 files) | `ROM/263/76.DAT` to `ROM/263/78.DAT` | 78128 to 94160 |
| 7581 | `ROM/266/114.DAT` | 95712 |
| 7596 | `ROM/214/14.DAT` | 78384 |
| 8372 | `ROM/240/76.DAT` | 42960 |
| 8700 | `ROM/31/25.DAT` | 16960 |
| 8708 | `ROM/93/34.DAT` | 18528 |
| 8866 | `ROM/376/38.DAT` | 25200 |
| 8870 | `ROM/360/12.DAT` | 21856 |
| 8875 | `ROM/352/99.DAT` | 45216 |
| 8886–8890 (5 files) | `ROM/272/122.DAT` to `ROM/268/52.DAT` | 21840 to 34912 |
| 8926 | `ROM/31/29.DAT` | 14064 |
| 9519–9526 (8 files) | `ROM/272/126.DAT` to `ROM/273/5.DAT` | 23888 to 38976 |
| 9561 | `ROM/360/13.DAT` | 30944 |
| 9567–9569 (3 files) | `ROM/376/39.DAT` to `ROM/376/41.DAT` | 23840 to 28240 |
| 10061–10063 (3 files) | `ROM/32/45.DAT` to `ROM/123/14.DAT` | 111536 to 127872 |
| 10073–10083 (11 files) | `ROM/259/82.DAT` to `ROM/338/97.DAT` | 87984 to 566512 |
| 10595 | `ROM/266/124.DAT` | 80064 |
| 10751–10753 (3 files) | `ROM/263/79.DAT` to `ROM/263/81.DAT` | 78096 to 95920 |
| 10757 | `ROM/266/115.DAT` | 97488 |
| 10772 | `ROM/214/73.DAT` | 77968 |
| 11548 | `ROM/240/77.DAT` | 42160 |
| 11876 | `ROM/36/1.DAT` | 16960 |
| 11884 | `ROM/93/70.DAT` | 18528 |
| 12042 | `ROM/376/42.DAT` | 25200 |
| 12046 | `ROM/360/14.DAT` | 21856 |
| 12051 | `ROM/352/100.DAT` | 45216 |
| 12062–12066 (5 files) | `ROM/273/70.DAT` to `ROM/268/53.DAT` | 21840 to 34912 |
| 12102 | `ROM/36/5.DAT` | 14064 |
| 12695–12702 (8 files) | `ROM/273/74.DAT` to `ROM/273/81.DAT` | 23888 to 37184 |
| 12737 | `ROM/360/15.DAT` | 30928 |
| 12743–12745 (3 files) | `ROM/376/43.DAT` to `ROM/376/45.DAT` | 23840 to 28112 |
| 13237–13239 (3 files) | `ROM/37/18.DAT` to `ROM/123/23.DAT` | 123424 to 133808 |
| 13249–13259 (11 files) | `ROM/259/85.DAT` to `ROM/338/100.DAT` | 87984 to 578592 |
| 13771 | `ROM/266/125.DAT` | 82560 |
| 13927–13929 (3 files) | `ROM/263/82.DAT` to `ROM/263/84.DAT` | 79392 to 96208 |
| 13933 | `ROM/266/116.DAT` | 97888 |
| 13948 | `ROM/214/90.DAT` | 79888 |
| 14724 | `ROM/240/78.DAT` | 43264 |
| 15218 | `ROM/376/46.DAT` | 25200 |
| 15222 | `ROM/360/16.DAT` | 22016 |
| 15227 | `ROM/352/101.DAT` | 45216 |
| 15238–15242 (5 files) | `ROM/273/82.DAT` to `ROM/268/54.DAT` | 22000 to 34912 |
| 15278 | `ROM/40/100.DAT` | 14064 |
| 15871–15878 (8 files) | `ROM/273/86.DAT` to `ROM/273/93.DAT` | 23888 to 39488 |
| 15913 | `ROM/360/17.DAT` | 30928 |
| 15919–15921 (3 files) | `ROM/376/47.DAT` to `ROM/376/49.DAT` | 23840 to 29072 |
| 16413–16415 (3 files) | `ROM/41/119.DAT` to `ROM/123/32.DAT` | 123968 to 138528 |
| 16425–16435 (11 files) | `ROM/259/88.DAT` to `ROM/338/103.DAT` | 87984 to 590016 |
| 16947 | `ROM/266/126.DAT` | 79552 |
| 17103–17105 (3 files) | `ROM/263/85.DAT` to `ROM/263/87.DAT` | 76768 to 95872 |
| 17109 | `ROM/266/117.DAT` | 97568 |
| 17124 | `ROM/214/101.DAT` | 79808 |
| 17900 | `ROM/240/79.DAT` | 42576 |
| 18394 | `ROM/376/50.DAT` | 25200 |
| 18398 | `ROM/360/18.DAT` | 22016 |
| 18403 | `ROM/352/102.DAT` | 45216 |
| 18414–18418 (5 files) | `ROM/273/94.DAT` to `ROM/268/55.DAT` | 22000 to 34912 |
| 18454 | `ROM/45/73.DAT` | 14064 |
| 19047–19054 (8 files) | `ROM/273/98.DAT` to `ROM/273/105.DAT` | 23888 to 36544 |
| 19089 | `ROM/360/19.DAT` | 30928 |
| 19095–19097 (3 files) | `ROM/376/51.DAT` to `ROM/376/53.DAT` | 23840 to 28368 |
| 19589–19591 (3 files) | `ROM/46/80.DAT` to `ROM/123/41.DAT` | 124896 to 135680 |
| 19601–19611 (11 files) | `ROM/259/91.DAT` to `ROM/338/106.DAT` | 87984 to 576704 |
| 20123 | `ROM/266/127.DAT` | 59904 |
| 20279–20281 (3 files) | `ROM/263/88.DAT` to `ROM/263/90.DAT` | 56400 to 80720 |
| 20285 | `ROM/266/118.DAT` | 82768 |
| 20300 | `ROM/214/109.DAT` | 58704 |
| 21076 | `ROM/240/80.DAT` | 36880 |
| 21570 | `ROM/376/54.DAT` | 25200 |
| 21574 | `ROM/360/20.DAT` | 21920 |
| 21579 | `ROM/352/103.DAT` | 45216 |
| 21590–21594 (5 files) | `ROM/273/106.DAT` to `ROM/268/56.DAT` | 21904 to 34912 |
| 21630 | `ROM/50/34.DAT` | 14064 |
| 22223–22230 (8 files) | `ROM/273/110.DAT` to `ROM/273/117.DAT` | 23888 to 36992 |
| 22265 | `ROM/360/21.DAT` | 30928 |
| 22271–22273 (3 files) | `ROM/376/55.DAT` to `ROM/376/57.DAT` | 23840 to 27984 |
| 22765–22767 (3 files) | `ROM/51/42.DAT` to `ROM/123/50.DAT` | 103024 to 115648 |
| 22777–22787 (11 files) | `ROM/259/94.DAT` to `ROM/338/109.DAT` | 87984 to 561120 |
| 22989–22991 (3 files) | `ROM/51/76.DAT` to `ROM/123/59.DAT` | 103024 to 115648 |
| 23001–23011 (11 files) | `ROM/259/97.DAT` to `ROM/338/112.DAT` | 87984 to 561120 |
| 23523 | `ROM/267/0.DAT` | 81296 |
| 23679–23681 (3 files) | `ROM/263/91.DAT` to `ROM/263/93.DAT` | 79264 to 97184 |
| 23685 | `ROM/266/119.DAT` | 98784 |
| 23700 | `ROM/214/120.DAT` | 80224 |
| 24476 | `ROM/240/81.DAT` | 42432 |
| 24970 | `ROM/376/58.DAT` | 25200 |
| 24974 | `ROM/360/22.DAT` | 21920 |
| 24979 | `ROM/352/104.DAT` | 45216 |
| 24990–24994 (5 files) | `ROM/273/118.DAT` to `ROM/268/57.DAT` | 21904 to 34912 |
| 25030 | `ROM/55/30.DAT` | 14064 |
| 25623–25630 (8 files) | `ROM/273/122.DAT` to `ROM/274/1.DAT` | 23888 to 37504 |
| 25665 | `ROM/360/23.DAT` | 30928 |
| 25671–25673 (3 files) | `ROM/376/59.DAT` to `ROM/376/61.DAT` | 23840 to 28112 |
| 26165–26167 (3 files) | `ROM/56/46.DAT` to `ROM/123/68.DAT` | 131104 to 141632 |
| 26177–26187 (11 files) | `ROM/259/100.DAT` to `ROM/338/115.DAT` | 87984 to 599376 |
| 26699 | `ROM/267/1.DAT` | 85024 |
| 26855–26857 (3 files) | `ROM/263/94.DAT` to `ROM/263/96.DAT` | 81408 to 97024 |
| 26861 | `ROM/266/120.DAT` | 98352 |
| 26876 | `ROM/215/0.DAT` | 76720 |
| 27652 | `ROM/240/82.DAT` | 43104 |
| 28146 | `ROM/376/62.DAT` | 25200 |
| 28150 | `ROM/360/24.DAT` | 21856 |
| 28155 | `ROM/352/105.DAT` | 45216 |
| 28166–28170 (5 files) | `ROM/274/2.DAT` to `ROM/268/58.DAT` | 21840 to 34912 |
| 28206 | `ROM/60/0.DAT` | 14064 |
| 28799–28806 (8 files) | `ROM/274/6.DAT` to `ROM/274/13.DAT` | 23888 to 37184 |
| 28841 | `ROM/360/25.DAT` | 30928 |
| 28847–28849 (3 files) | `ROM/376/63.DAT` to `ROM/376/65.DAT` | 23840 to 28240 |
| 29341–29343 (3 files) | `ROM/61/13.DAT` to `ROM/123/77.DAT` | 132064 to 134288 |
| 29353–29363 (11 files) | `ROM/259/103.DAT` to `ROM/338/118.DAT` | 87984 to 593664 |
| 30735 | `ROM/145/71.DAT` | 672 |
| 30806 | `ROM/139/58.DAT` | 4752 |
| 30827 | `ROM/139/65.DAT` | 21104 |
| 30836 | `ROM/62/84.DAT` | 21104 |
| 30844 | `ROM/62/92.DAT` | 29328 |
| 31001–31002 (2 files) | `ROM/180/89.DAT` to `ROM/180/90.DAT` | 58832 to 61120 |
| 31004–31025 (22 files) | `ROM/62/113.DAT` to `ROM4/4/107.DAT` | 93824 to 1294400 |
| 32334–32336 (3 files) | `ROM/10/9.DAT` to `ROM/12/2.DAT` | 16592 to 53088 |
| 32454–32455 (2 files) | `ROM/71/39.DAT` to `ROM/71/40.DAT` | 256528 to 256576 |
| 32759 | `ROM/72/114.DAT` | 225744 |
| 33013 | `ROM/74/107.DAT` | 166816 |
| 33015 | `ROM/74/109.DAT` | 125456 |
| 33030 | `ROM/74/124.DAT` | 156192 |
| 33042–33048 (7 files) | `ROM/75/8.DAT` to `ROM/75/14.DAT` | 43792 to 182768 |
| 33065 | `ROM/75/31.DAT` | 146688 |
| 33072–33073 (2 files) | `ROM/75/38.DAT` to `ROM/75/39.DAT` | 31792 to 46080 |
| 33086 | `ROM/75/52.DAT` | 34464 |
| 33091 | `ROM/75/57.DAT` | 72544 |
| 33096 | `ROM/75/62.DAT` | 74464 |
| 33101 | `ROM/75/67.DAT` | 105136 |
| 33106–33107 (2 files) | `ROM/75/72.DAT` to `ROM/75/73.DAT` | 44512 to 76672 |
| 33123–33124 (2 files) | `ROM/75/89.DAT` to `ROM/75/90.DAT` | 52880 to 91376 |
| 33126 | `ROM/75/92.DAT` | 31376 |
| 33130–33132 (3 files) | `ROM/75/96.DAT` to `ROM/75/98.DAT` | 38144 to 54496 |
| 33134–33142 (9 files) | `ROM/75/100.DAT` to `ROM/75/108.DAT` | 88624 to 106144 |
| 33149–33152 (4 files) | `ROM/75/115.DAT` to `ROM/75/118.DAT` | 121264 to 177968 |
| 33156 | `ROM/75/122.DAT` | 57408 |
| 33161 | `ROM/75/127.DAT` | 70544 |
| 33166 | `ROM/76/4.DAT` | 59648 |
| 33171 | `ROM/76/9.DAT` | 57488 |
| 33227–33408 (182 files) | `ROM/76/29.DAT` to `ROM/76/104.DAT` | 79712 to 698288 |
| 33410 | `ROM/76/106.DAT` | 210272 |
| 33412–33482 (71 files) | `ROM/76/108.DAT` to `ROM/76/29.DAT` | 30448 to 859504 |
| 33995–34176 (182 files) | `ROM/78/35.DAT` to `ROM/78/110.DAT` | 82160 to 713520 |
| 34178 | `ROM/78/112.DAT` | 213104 |
| 34180–34250 (71 files) | `ROM/78/114.DAT` to `ROM/78/35.DAT` | 30448 to 899168 |
| 34763–34944 (182 files) | `ROM/80/31.DAT` to `ROM/80/106.DAT` | 80016 to 730384 |
| 34946 | `ROM/80/108.DAT` | 212432 |
| 34948–35018 (71 files) | `ROM/80/110.DAT` to `ROM/80/31.DAT` | 30448 to 896976 |
| 35531–35712 (182 files) | `ROM/82/30.DAT` to `ROM/82/105.DAT` | 82160 to 705120 |
| 35714 | `ROM/82/107.DAT` | 213424 |
| 35716–35786 (71 files) | `ROM/82/109.DAT` to `ROM/82/30.DAT` | 30448 to 874944 |
| 36299–36480 (182 files) | `ROM/84/26.DAT` to `ROM/84/101.DAT` | 66032 to 679376 |
| 36482 | `ROM/84/103.DAT` | 213264 |
| 36484–36554 (71 files) | `ROM/84/105.DAT` to `ROM/84/26.DAT` | 30448 to 853184 |
| 37067–37248 (182 files) | `ROM/86/22.DAT` to `ROM/86/97.DAT` | 82160 to 747648 |
| 37250 | `ROM/86/99.DAT` | 218928 |
| 37252–37322 (71 files) | `ROM/86/101.DAT` to `ROM/86/22.DAT` | 30448 to 908656 |
| 37835–38016 (182 files) | `ROM/88/18.DAT` to `ROM/88/93.DAT` | 82160 to 722752 |
| 38018 | `ROM/88/95.DAT` | 223104 |
| 38020–38090 (71 files) | `ROM/88/97.DAT` to `ROM/88/18.DAT` | 30448 to 888960 |
| 38604 | `ROM/90/15.DAT` | 446816 |
| 38700 | `ROM/90/21.DAT` | 474144 |
| 38796 | `ROM/90/27.DAT` | 525392 |
| 38892 | `ROM/90/33.DAT` | 435312 |
| 38988 | `ROM/90/39.DAT` | 436816 |
| 39084 | `ROM/90/45.DAT` | 476656 |
| 39180 | `ROM/90/51.DAT` | 557760 |
| 39275–39276 (2 files) | `ROM/90/56.DAT` to `ROM/211/25.DAT` | 244608 to 304320 |
| 39283–39290 (8 files) | `ROM/5/71.DAT` to `ROM/5/77.DAT` | 76816 to 219568 |
| 39319 | `ROM/143/68.DAT` | 173712 |
| 39321–39322 (2 files) | `ROM/334/72.DAT` to `ROM/334/73.DAT` | 116864 to 116864 |
| 39351 | `ROM/143/69.DAT` | 182800 |
| 39353–39354 (2 files) | `ROM/334/74.DAT` to `ROM/334/75.DAT` | 112864 to 112864 |
| 39383 | `ROM/143/70.DAT` | 239424 |
| 39385–39386 (2 files) | `ROM/334/76.DAT` to `ROM/334/77.DAT` | 113360 to 113360 |
| 39415 | `ROM/143/71.DAT` | 194848 |
| 39417–39418 (2 files) | `ROM/334/78.DAT` to `ROM/334/79.DAT` | 107232 to 107232 |
| 39447 | `ROM/143/72.DAT` | 241824 |
| 39449–39450 (2 files) | `ROM/334/80.DAT` to `ROM/334/81.DAT` | 75488 to 75488 |
| 39479 | `ROM/143/73.DAT` | 211408 |
| 39481–39482 (2 files) | `ROM/334/82.DAT` to `ROM/334/83.DAT` | 112832 to 112832 |
| 39511 | `ROM/143/74.DAT` | 183232 |
| 39513–39514 (2 files) | `ROM/334/84.DAT` to `ROM/334/85.DAT` | 96352 to 96352 |
| 41221 | `ROM/31/29.DAT` | 14064 |
| 41258–41259 (2 files) | `ROM/273/6.DAT` to `ROM/273/7.DAT` | 39216 to 40912 |
| 42501 | `ROM/36/5.DAT` | 14064 |
| 42538–42539 (2 files) | `ROM/274/14.DAT` to `ROM/274/15.DAT` | 39216 to 40912 |
| 43781 | `ROM/40/100.DAT` | 14064 |
| 43818–43819 (2 files) | `ROM/274/19.DAT` to `ROM/274/20.DAT` | 39216 to 40912 |
| 45061 | `ROM/45/73.DAT` | 14064 |
| 45098–45099 (2 files) | `ROM/274/24.DAT` to `ROM/274/25.DAT` | 39216 to 40912 |
| 46341 | `ROM/50/34.DAT` | 14064 |
| 46378–46379 (2 files) | `ROM/274/29.DAT` to `ROM/274/30.DAT` | 39216 to 40912 |
| 47621 | `ROM/55/30.DAT` | 14064 |
| 47658–47659 (2 files) | `ROM/274/34.DAT` to `ROM/274/35.DAT` | 39216 to 40912 |
| 48901 | `ROM/60/0.DAT` | 14064 |
| 48938–48939 (2 files) | `ROM/274/39.DAT` to `ROM/274/40.DAT` | 39216 to 40912 |
| 49391–49576 (186 files) | `ROM/118/21.DAT` to `ROM/363/35.DAT` | 16576 to 526512 |
| 50160–50310 (151 files) | `ROM/159/42.DAT` to `ROM/123/6.DAT` | 16592 to 370640 |
| 50316–50349 (34 files) | `ROM/128/12.DAT` to `ROM/128/45.DAT` | 30192 to 712816 |
| 50354–50384 (31 files) | `ROM/128/50.DAT` to `ROM/130/92.DAT` | 30192 to 184688 |
| 50387–50422 (36 files) | `ROM/135/103.DAT` to `ROM/142/65.DAT` | 30192 to 158880 |
| 50428–50640 (213 files) | `ROM/136/56.DAT` to `ROM/149/103.DAT` | 480 to 336208 |
| 50645–50803 (159 files) | `ROM/151/31.DAT` to `ROM4/5/116.DAT` | 30400 to 563200 |
| 50806–50868 (63 files) | `ROM/258/64.DAT` to `ROM/160/47.DAT` | 44368 to 343456 |
| 50870–50885 (16 files) | `ROM/250/55.DAT` to `ROM4/7/41.DAT` | 67536 to 280688 |
| 50888–50894 (7 files) | `ROM4/7/44.DAT` to `ROM4/7/50.DAT` | 67520 to 159600 |
| 50899–50908 (10 files) | `ROM/165/47.DAT` to `ROM4/7/67.DAT` | 130208 to 186816 |
| 50911–50917 (7 files) | `ROM4/7/70.DAT` to `ROM4/7/76.DAT` | 120864 to 213120 |
| 50920–50971 (52 files) | `ROM/161/35.DAT` to `ROM/169/6.DAT` | 49424 to 367680 |
| 50974–50986 (13 files) | `ROM/169/47.DAT` to `ROM/169/62.DAT` | 73408 to 377152 |
| 50989–51003 (15 files) | `ROM/169/65.DAT` to `ROM/169/102.DAT` | 30752 to 291520 |
| 51006–51157 (152 files) | `ROM/170/15.DAT` to `ROM/262/125.DAT` | 47872 to 518944 |
| 51183–51242 (60 files) | `ROM/10/9.DAT` to `ROM3/7/35.DAT` | 656 to 496944 |
| 51244–51288 (45 files) | `ROM3/7/41.DAT` to `ROM3/10/2.DAT` | 1472 to 601136 |
| 51290–51415 (126 files) | `ROM3/10/4.DAT` to `ROM/168/88.DAT` | 832 to 1570240 |
| 51417–51423 (7 files) | `ROM/168/90.DAT` to `ROM/169/84.DAT` | 2464 to 306720 |
| 51425–51438 (14 files) | `ROM/169/86.DAT` to `ROM/171/14.DAT` | 8896 to 200032 |
| 51464 | `ROM/301/98.DAT` | 242928 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51503 | `ROM/184/108.DAT` | 153856 |
| 51506–51508 (3 files) | `ROM/184/110.DAT` to `ROM/184/112.DAT` | 157424 to 163456 |
| 51545–51550 (6 files) | `ROM/198/29.DAT` to `ROM/259/31.DAT` | 52656 to 107696 |
| 51554–51556 (3 files) | `ROM/222/81.DAT` to `ROM/222/83.DAT` | 97552 to 144592 |
| 51608 | `ROM/226/13.DAT` | 40352 |
| 51612–51616 (5 files) | `ROM/220/13.DAT` to `ROM/220/17.DAT` | 41520 to 41520 |
| 51621 | `ROM/250/90.DAT` | 34400 |
| 51633 | `ROM/226/14.DAT` | 55552 |
| 51637–51642 (6 files) | `ROM/221/48.DAT` to `ROM/226/15.DAT` | 28464 to 173248 |
| 51645–51653 (9 files) | `ROM/75/100.DAT` to `ROM/75/108.DAT` | 88624 to 106144 |
| 51660–51663 (4 files) | `ROM/75/115.DAT` to `ROM/75/118.DAT` | 121264 to 177968 |
| 51667 | `ROM/75/122.DAT` | 57408 |
| 51672 | `ROM/75/127.DAT` | 70544 |
| 51677 | `ROM/76/4.DAT` | 59648 |
| 51682 | `ROM/76/9.DAT` | 57488 |
| 51796–51804 (9 files) | `ROM/184/39.DAT` to `ROM4/1/109.DAT` | 86160 to 314080 |
| 51812 | `ROM4/1/117.DAT` | 456608 |
| 51820 | `ROM4/1/125.DAT` | 81536 |
| 51838 | `ROM4/2/15.DAT` | 214064 |
| 51851–51874 (24 files) | `ROM4/2/28.DAT` to `ROM4/2/51.DAT` | 37952 to 45280 |
| 51891–51893 (3 files) | `ROM4/2/68.DAT` to `ROM4/2/70.DAT` | 656672 to 732768 |
| 51895–51896 (2 files) | `ROM4/7/124.DAT` to `ROM4/7/125.DAT` | 1116720 to 1154656 |
| 51934–51937 (4 files) | `ROM4/8/35.DAT` to `ROM4/8/38.DAT` | 1171056 to 2013120 |
| 51959–51961 (3 files) | `ROM4/12/1.DAT` to `ROM4/12/3.DAT` | 1299536 to 2106864 |
| 51972–51973 (2 files) | `ROM4/12/14.DAT` to `ROM4/12/15.DAT` | 1401248 to 1407728 |
| 51975–51977 (3 files) | `ROM4/12/17.DAT` to `ROM4/12/19.DAT` | 692800 to 970032 |
| 51999–52001 (3 files) | `ROM4/12/41.DAT` to `ROM4/12/43.DAT` | 866176 to 1153504 |
| 52015–52016 (2 files) | `ROM/301/113.DAT` to `ROM/310/36.DAT` | 819968 to 825024 |
| 52020–52023 (4 files) | `ROM4/12/59.DAT` to `ROM4/12/62.DAT` | 319104 to 1479744 |
| 52027 | `ROM/249/62.DAT` | 1607680 |
| 52033 | `ROM/258/93.DAT` | 1287344 |
| 52069–52071 (3 files) | `ROM4/12/91.DAT` to `ROM4/12/92.DAT` | 1210736 to 1628912 |
| 52076 | `ROM4/12/96.DAT` | 1580368 |
| 52079 | `ROM4/12/99.DAT` | 1012176 |
| 52082–52083 (2 files) | `ROM4/12/102.DAT` to `ROM/272/87.DAT` | 1153504 to 1193264 |
| 52085–52089 (5 files) | `ROM4/12/104.DAT` to `ROM/259/2.DAT` | 65936 to 1410848 |
| 52091–52092 (2 files) | `ROM/250/63.DAT` to `ROM/259/3.DAT` | 2052704 to 2055872 |
| 52100–52104 (5 files) | `ROM/250/64.DAT` to `ROM/286/76.DAT` | 795632 to 2275664 |
| 52107 | `ROM/262/29.DAT` | 328304 |
| 52113 | `ROM4/12/115.DAT` | 275968 |
| 52115–52120 (6 files) | `ROM/258/100.DAT` to `ROM/258/105.DAT` | 387552 to 520128 |
| 52124–52125 (2 files) | `ROM/239/127.DAT` to `ROM/240/0.DAT` | 1518976 to 4095296 |
| 52129 | `ROM4/12/122.DAT` | 1454672 |
| 52158 | `ROM4/13/2.DAT` | 1069584 |
| 52162 | `ROM4/13/6.DAT` | 805936 |
| 52164–52165 (2 files) | `ROM4/13/8.DAT` to `ROM4/13/9.DAT` | 48128 to 48768 |
| 52191 | `ROM4/13/35.DAT` | 122896 |
| 52211–52226 (16 files) | `ROM/293/50.DAT` to `ROM/293/65.DAT` | 134880 to 210400 |
| 52230 | `ROM/286/80.DAT` | 752128 |
| 52234–52235 (2 files) | `ROM/280/83.DAT` to `ROM/280/84.DAT` | 1541600 to 1541600 |
| 52267–52269 (3 files) | `ROM/280/7.DAT` to `ROM/286/105.DAT` | 642704 to 1446096 |
| 52271 | `ROM/162/110.DAT` | 572416 |
| 52276 | `ROM/162/115.DAT` | 586368 |
| 52281 | `ROM/162/120.DAT` | 634208 |
| 52286 | `ROM/162/125.DAT` | 559312 |
| 52310–52312 (3 files) | `ROM/288/71.DAT` to `ROM5/5/88.DAT` | 813696 to 813696 |
| 52319–52324 (6 files) | `ROM/207/9.DAT` to `ROM/272/89.DAT` | 685296 to 1300560 |
| 52353 | `ROM/268/11.DAT` | 4330432 |
| 52356–52358 (3 files) | `ROM/268/0.DAT` to `ROM/268/2.DAT` | 878448 to 892432 |
| 52363 | `ROM/268/7.DAT` | 278384 |
| 52367 | `ROM5/6/45.DAT` | 537216 |
| 52388–52389 (2 files) | `ROM/277/7.DAT` to `ROM/277/8.DAT` | 900832 to 925376 |
| 52391 | `ROM/277/10.DAT` | 1651680 |
| 52393–52394 (2 files) | `ROM/277/12.DAT` to `ROM/277/13.DAT` | 327808 to 393088 |
| 52397 | `ROM/267/23.DAT` | 886048 |
| 52402 | `ROM/265/110.DAT` | 488832 |
| 52407 | `ROM5/6/85.DAT` | 615856 |
| 52431–52447 (17 files) | `ROM/262/110.DAT` to `ROM5/6/125.DAT` | 94864 to 1446048 |
| 52466–52467 (2 files) | `ROM5/7/16.DAT` to `ROM5/7/17.DAT` | 547968 to 1172048 |
| 52469–52470 (2 files) | `ROM/239/72.DAT` to `ROM/240/110.DAT` | 75824 to 3171424 |
| 52483–52485 (3 files) | `ROM5/7/33.DAT` to `ROM5/7/35.DAT` | 557312 to 1621808 |
| 52490–52491 (2 files) | `ROM/280/31.DAT` to `ROM/284/14.DAT` | 884192 to 1219856 |
| 52496 | `ROM/286/110.DAT` | 884752 |
| 52500–52501 (2 files) | `ROM/258/48.DAT` to `ROM/258/49.DAT` | 549760 to 1187648 |
| 52503 | `ROM/258/51.DAT` | 400720 |
| 52505–52509 (5 files) | `ROM/250/69.DAT` to `ROM/239/35.DAT` | 452928 to 893952 |
| 52511 | `ROM/223/117.DAT` | 420160 |
| 52517–52525 (9 files) | `ROM/222/119.DAT` to `ROM5/9/36.DAT` | 91344 to 2167264 |
| 52528 | `ROM/267/86.DAT` | 1153504 |
| 52531–52532 (2 files) | `ROM5/9/42.DAT` to `ROM5/9/43.DAT` | 1471856 to 1472336 |
| 52534 | `ROM/262/30.DAT` | 393584 |
| 52538–52540 (3 files) | `ROM/267/87.DAT` to `ROM/272/90.DAT` | 190464 to 742784 |
| 52590 | `ROM/222/16.DAT` | 197152 |
| 52595 | `ROM5/8/71.DAT` | 163504 |
| 52605–52617 (13 files) | `ROM5/8/81.DAT` to `ROM5/8/93.DAT` | 63728 to 189488 |
| 52620–52626 (7 files) | `ROM/250/54.DAT` to `ROM/218/92.DAT` | 60272 to 287984 |
| 52630–52632 (3 files) | `ROM5/8/106.DAT` to `ROM5/8/108.DAT` | 85232 to 396752 |
| 52634–52637 (4 files) | `ROM5/8/110.DAT` to `ROM5/8/113.DAT` | 8320 to 132288 |
| 52643 | `ROM/188/70.DAT` | 553952 |
| 52646–52653 (8 files) | `ROM6/0/12.DAT` to `ROM/224/95.DAT` | 76704 to 700144 |
| 52657 | `ROM7/0/10.DAT` | 655280 |
| 52661–52662 (2 files) | `ROM7/0/14.DAT` to `ROM/258/122.DAT` | 470848 to 4032416 |
| 52671 | `ROM/241/86.DAT` | 815648 |
| 52675–52676 (2 files) | `ROM/245/35.DAT` to `ROM/245/36.DAT` | 353600 to 683712 |
| 52678–52680 (3 files) | `ROM/249/67.DAT` to `ROM/249/69.DAT` | 502976 to 1850912 |
| 52682–52684 (3 files) | `ROM/249/71.DAT` to `ROM/250/72.DAT` | 742784 to 1634848 |
| 52686–52694 (9 files) | `ROM/250/74.DAT` to `ROM/258/124.DAT` | 128912 to 2167264 |
| 52697 | `ROM/240/111.DAT` | 205568 |
| 52699 | `ROM/247/22.DAT` | 27840 |
| 52705–52707 (3 files) | `ROM/261/110.DAT` to `ROM/261/113.DAT` | 53904 to 138752 |
| 52710 | `ROM/263/55.DAT` | 125760 |
| 52712 | `ROM/267/58.DAT` | 197088 |
| 52715–52721 (7 files) | `ROM/288/107.DAT` to `ROM/372/19.DAT` | 25760 to 111024 |
| 52732 | `ROM/309/6.DAT` | 448736 |
| 52741–52743 (3 files) | `ROM/322/125.DAT` to `ROM/328/76.DAT` | 30512 to 118048 |
| 52751 | `ROM/338/74.DAT` | 30496 |
| 52763 | `ROM/343/14.DAT` | 698144 |
| 52766–52769 (4 files) | `ROM/351/105.DAT` to `ROM/355/11.DAT` | 30768 to 254256 |
| 52772–52774 (3 files) | `ROM/359/26.DAT` to `ROM/384/122.DAT` | 59776 to 254288 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–52797 (3 files) | `ROM9/0/28.DAT` to `ROM9/0/30.DAT` | 844384 to 844384 |
| 52800–52802 (3 files) | `ROM9/0/33.DAT` to `ROM9/0/35.DAT` | 639568 to 640016 |
| 52805–52807 (3 files) | `ROM9/0/38.DAT` to `ROM9/0/40.DAT` | 1440608 to 1443760 |
| 52810–52812 (3 files) | `ROM9/0/43.DAT` to `ROM9/0/45.DAT` | 651696 to 651696 |
| 52815–52816 (2 files) | `ROM9/0/48.DAT` to `ROM9/0/49.DAT` | 1386864 to 1390304 |
| 52820–52821 (2 files) | `ROM9/0/53.DAT` to `ROM9/0/54.DAT` | 1396736 to 1408080 |
| 52826 | `ROM9/0/59.DAT` | 564400 |
| 52830–52833 (4 files) | `ROM9/0/63.DAT` to `ROM/364/117.DAT` | 610352 to 612656 |
| 52835–52836 (2 files) | `ROM9/0/68.DAT` to `ROM9/0/69.DAT` | 414048 to 414048 |
| 52865–52867 (3 files) | `ROM/326/110.DAT` to `ROM9/0/100.DAT` | 868128 to 868400 |
| 52870 | `ROM9/0/103.DAT` | 481648 |
| 52875–52877 (3 files) | `ROM/335/60.DAT` to `ROM/335/61.DAT` | 1387584 to 1388432 |
| 52880–52882 (3 files) | `ROM/375/88.DAT` to `ROM/375/90.DAT` | 1368288 to 1368288 |
| 52890–52892 (3 files) | `ROM/310/112.DAT` to `ROM/364/119.DAT` | 989968 to 990464 |
| 52915–52917 (3 files) | `ROM9/1/20.DAT` to `ROM9/1/22.DAT` | 1835984 to 1836096 |
| 52920–52923 (4 files) | `ROM9/1/25.DAT` to `ROM9/1/28.DAT` | 42240 to 1123536 |
| 52930–52931 (2 files) | `ROM9/1/35.DAT` to `ROM9/1/36.DAT` | 2184608 to 2184608 |
| 52959 | `ROM9/1/64.DAT` | 1158912 |
| 52961 | `ROM/310/114.DAT` | 393264 |
| 52965–52970 (6 files) | `ROM9/1/70.DAT` to `ROM9/1/75.DAT` | 1162208 to 1752912 |
| 52973–52975 (3 files) | `ROM9/1/78.DAT` to `ROM9/1/80.DAT` | 1162320 to 2082064 |
| 52988–52989 (2 files) | `ROM9/1/93.DAT` to `ROM9/1/94.DAT` | 1162208 to 1380176 |
| 52997 | `ROM9/1/102.DAT` | 176864 |
| 53018 | `ROM/311/35.DAT` | 376848 |
| 53020 | `ROM/311/36.DAT` | 600592 |
| 53040 | `ROM9/2/17.DAT` | 559840 |
| 53042 | `ROM9/2/19.DAT` | 639008 |
| 53072 | `ROM9/2/49.DAT` | 170432 |
| 53075–53078 (4 files) | `ROM9/2/52.DAT` to `ROM9/2/55.DAT` | 74992 to 191728 |
| 53084 | `ROM9/2/61.DAT` | 74992 |
| 53090 | `ROM9/2/67.DAT` | 116448 |
| 53092 | `ROM9/2/69.DAT` | 10784 |
| 53100 | `ROM9/2/77.DAT` | 59584 |
| 53109–53110 (2 files) | `ROM9/2/86.DAT` to `ROM9/2/87.DAT` | 69088 to 71360 |
| 53118–53122 (5 files) | `ROM9/2/95.DAT` to `ROM9/2/99.DAT` | 110784 to 191936 |
| 53125 | `ROM9/2/102.DAT` | 110720 |
| 53128 | `ROM9/2/105.DAT` | 136544 |
| 53145–53161 (17 files) | `ROM/289/56.DAT` to `ROM/289/72.DAT` | 150144 to 1255984 |
| 53165–53166 (2 files) | `ROM/302/88.DAT` to `ROM/302/89.DAT` | 404512 to 452720 |
| 53171–53176 (6 files) | `ROM/306/51.DAT` to `ROM/309/7.DAT` | 715376 to 815648 |
| 53178–53180 (3 files) | `ROM/310/41.DAT` to `ROM/310/116.DAT` | 778160 to 2167264 |
| 53201–53203 (3 files) | `ROM/313/33.DAT` to `ROM/313/70.DAT` | 719632 to 1300560 |
| 53206–53207 (2 files) | `ROM/318/22.DAT` to `ROM/314/104.DAT` | 222176 to 760656 |
| 53209–53211 (3 files) | `ROM/318/23.DAT` to `ROM/320/103.DAT` | 141472 to 1126016 |
| 53213 | `ROM/325/113.DAT` | 973584 |
| 53217–53218 (2 files) | `ROM/328/85.DAT` to `ROM/328/86.DAT` | 940896 to 1219856 |
| 53227–53230 (4 files) | `ROM/335/84.DAT` to `ROM/337/35.DAT` | 978672 to 1679344 |
| 53233–53238 (6 files) | `ROM/343/16.DAT` to `ROM/345/111.DAT` | 251728 to 3687392 |
| 53242–53248 (7 files) | `ROM/349/12.DAT` to `ROM/353/112.DAT` | 393600 to 973584 |
| 53251 | `ROM/353/121.DAT` | 222176 |
| 53259 | `ROM/364/121.DAT` | 190464 |
| 55295–55296 (2 files) | `ROM/169/11.DAT` to `ROM/372/29.DAT` | 135600 to 135600 |
| 55329–55330 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55363–55364 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55397–55398 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55431–55432 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 56585–56610 (26 files) | `ROM/16/41.DAT` to `ROM/372/36.DAT` | 8416 to 254864 |
| 56614 | `ROM/371/13.DAT` | 50272 |
| 56685–56702 (18 files) | `ROM/10/9.DAT` to `ROM/173/58.DAT` | 9456 to 300832 |
| 56704–56939 (236 files) | `ROM/173/90.DAT` to `ROM/214/58.DAT` | 960 to 1349488 |
| 56948 | `ROM/180/112.DAT` | 32800 |
| 57010 | `ROM/191/23.DAT` | 44736 |
| 57012 | `ROM/191/25.DAT` | 46832 |
| 57100 | `ROM/216/36.DAT` | 48144 |
| 57174 | `ROM/231/54.DAT` | 50496 |
| 58041–58087 (47 files) | `ROM/191/54.DAT` to `ROM/268/37.DAT` | 157520 to 286176 |
| 58425–58471 (47 files) | `ROM/192/2.DAT` to `ROM/268/38.DAT` | 161488 to 274384 |
| 58809–58855 (47 files) | `ROM/192/78.DAT` to `ROM/268/39.DAT` | 158032 to 289632 |
| 59193–59239 (47 files) | `ROM/193/26.DAT` to `ROM/268/40.DAT` | 162064 to 280512 |
| 59577–59623 (47 files) | `ROM/193/102.DAT` to `ROM/268/41.DAT` | 144272 to 267552 |
| 59961–60007 (47 files) | `ROM/194/50.DAT` to `ROM/268/42.DAT` | 160608 to 299648 |
| 60345–60391 (47 files) | `ROM/195/4.DAT` to `ROM/268/43.DAT` | 162224 to 292880 |
| 60730–60809 (80 files) | `ROM/272/91.DAT` to `ROM/200/120.DAT` | 32096 to 260544 |
| 60811–60841 (31 files) | `ROM/197/116.DAT` to `ROM/211/124.DAT` | 24688 to 477920 |
| 60843–60936 (94 files) | `ROM/213/32.DAT` to `ROM/231/76.DAT` | 23888 to 437616 |
| 60938–61144 (207 files) | `ROM/238/60.DAT` to `ROM/267/96.DAT` | 24608 to 829312 |
| 61146–61238 (93 files) | `ROM/268/45.DAT` to `ROM/286/123.DAT` | 26704 to 724768 |
| 61451–61466 (16 files) | `ROM/199/75.DAT` to `ROM/76/29.DAT` | 82160 to 348768 |
| 61499–61514 (16 files) | `ROM/199/78.DAT` to `ROM/78/35.DAT` | 54672 to 442144 |
| 61547–61562 (16 files) | `ROM/199/37.DAT` to `ROM/80/31.DAT` | 82160 to 253248 |
| 61595–61610 (16 files) | `ROM/202/39.DAT` to `ROM/82/30.DAT` | 82160 to 280368 |
| 61643–61658 (16 files) | `ROM/199/88.DAT` to `ROM/84/26.DAT` | 82160 to 409344 |
| 61691–61706 (16 files) | `ROM/199/109.DAT` to `ROM/86/22.DAT` | 82160 to 453232 |
| 61739–61754 (16 files) | `ROM/199/79.DAT` to `ROM/88/18.DAT` | 82160 to 415968 |
| 62812 | `ROM/226/31.DAT` | 197808 |
| 62846–62851 (6 files) | `ROM/267/80.DAT` to `ROM/250/67.DAT` | 70128 to 100448 |
| 62870–62873 (4 files) | `ROM/245/45.DAT` to `ROM/250/68.DAT` | 70128 to 100912 |
| 62877 | `ROM/278/121.DAT` | 81872 |
| 62879 | `ROM/282/4.DAT` | 86288 |
| 62888 | `ROM/259/56.DAT` | 60960 |
| 62901 | `ROM/259/69.DAT` | 65936 |
| 62903–62904 (2 files) | `ROM/264/7.DAT` to `ROM/267/29.DAT` | 114304 to 187248 |
| 62925–62939 (15 files) | `ROM/327/119.DAT` to `ROM/351/51.DAT` | 25264 to 208672 |
| 62964 | `ROM/355/30.DAT` | 318192 |
| 63434 | `ROM/267/16.DAT` | 82080 |
| 63659 | `ROM/263/98.DAT` | 17424 |
| 63667–63670 (4 files) | `ROM/266/74.DAT` to `ROM/267/30.DAT` | 20320 to 39680 |
| 63672 | `ROM/269/43.DAT` | 33264 |
| 63674–63712 (39 files) | `ROM/270/56.DAT` to `ROM/273/48.DAT` | 23760 to 38880 |
| 63720–63727 (8 files) | `ROM/279/16.DAT` to `ROM/280/53.DAT` | 21968 to 39872 |
| 63733–63734 (2 files) | `ROM/288/1.DAT` to `ROM/288/2.DAT` | 38944 to 75968 |
| 63882 | `ROM/267/17.DAT` | 84992 |
| 64107 | `ROM/263/99.DAT` | 17424 |
| 64115–64118 (4 files) | `ROM/266/75.DAT` to `ROM/267/32.DAT` | 20320 to 39680 |
| 64120 | `ROM/269/44.DAT` | 33296 |
| 64122–64160 (39 files) | `ROM/270/57.DAT` to `ROM/274/81.DAT` | 23760 to 38880 |
| 64168–64175 (8 files) | `ROM/279/25.DAT` to `ROM/280/55.DAT` | 21968 to 39872 |
| 64181–64182 (2 files) | `ROM/288/3.DAT` to `ROM/288/4.DAT` | 38944 to 75968 |
| 64330 | `ROM/267/18.DAT` | 85008 |
| 64555 | `ROM/263/100.DAT` | 17424 |
| 64563–64566 (4 files) | `ROM/266/76.DAT` to `ROM/267/34.DAT` | 20320 to 39680 |
| 64568 | `ROM/269/45.DAT` | 33296 |
| 64570–64608 (39 files) | `ROM/270/58.DAT` to `ROM/274/119.DAT` | 23760 to 38880 |
| 64616–64623 (8 files) | `ROM/279/34.DAT` to `ROM/280/57.DAT` | 21968 to 39872 |
| 64629–64630 (2 files) | `ROM/288/5.DAT` to `ROM/288/6.DAT` | 38944 to 75968 |
| 64778 | `ROM/267/19.DAT` | 84384 |
| 65003 | `ROM/263/101.DAT` | 17424 |
| 65011–65014 (4 files) | `ROM/266/77.DAT` to `ROM/267/36.DAT` | 20320 to 39680 |
| 65016 | `ROM/269/46.DAT` | 33296 |
| 65018–65056 (39 files) | `ROM/270/59.DAT` to `ROM/275/29.DAT` | 23760 to 38880 |
| 65064–65071 (8 files) | `ROM/279/43.DAT` to `ROM/280/59.DAT` | 21968 to 39872 |
| 65077–65078 (2 files) | `ROM/288/7.DAT` to `ROM/288/8.DAT` | 38944 to 75968 |
| 65226 | `ROM/267/20.DAT` | 68448 |
| 65451 | `ROM/263/102.DAT` | 17424 |
| 65459–65462 (4 files) | `ROM/266/78.DAT` to `ROM/267/38.DAT` | 20320 to 39680 |
| 65464 | `ROM/269/47.DAT` | 33296 |
| 65466–65504 (39 files) | `ROM/270/60.DAT` to `ROM/275/67.DAT` | 23760 to 38880 |
| 65512–65519 (8 files) | `ROM/279/52.DAT` to `ROM/280/61.DAT` | 21968 to 39872 |
| 65525–65526 (2 files) | `ROM/288/9.DAT` to `ROM/288/10.DAT` | 38944 to 75968 |
| 65674 | `ROM/267/21.DAT` | 86816 |
| 65899 | `ROM/263/103.DAT` | 17424 |
| 65907–65910 (4 files) | `ROM/266/79.DAT` to `ROM/267/40.DAT` | 20208 to 39680 |
| 65912 | `ROM/269/48.DAT` | 33296 |
| 65914–65952 (39 files) | `ROM/270/61.DAT` to `ROM/275/105.DAT` | 23760 to 38880 |
| 65960–65967 (8 files) | `ROM/279/61.DAT` to `ROM/280/63.DAT` | 21968 to 39872 |
| 65973–65974 (2 files) | `ROM/288/11.DAT` to `ROM/288/12.DAT` | 38944 to 75968 |
| 66122 | `ROM/267/22.DAT` | 86736 |
| 66347 | `ROM/263/104.DAT` | 17424 |
| 66355–66358 (4 files) | `ROM/266/80.DAT` to `ROM/267/42.DAT` | 20320 to 39680 |
| 66360 | `ROM/269/49.DAT` | 33296 |
| 66362–66400 (39 files) | `ROM/270/62.DAT` to `ROM/276/15.DAT` | 23760 to 38880 |
| 66408–66415 (8 files) | `ROM/279/70.DAT` to `ROM/280/65.DAT` | 21968 to 39872 |
| 66421–66422 (2 files) | `ROM/288/13.DAT` to `ROM/288/14.DAT` | 38944 to 75968 |
| 66475 | `ROM/263/105.DAT` | 17424 |
| 66483 | `ROM/266/81.DAT` | 39680 |
| 66485–66486 (2 files) | `ROM/266/104.DAT` to `ROM/267/44.DAT` | 24416 to 32384 |
| 66488 | `ROM/269/50.DAT` | 33296 |
| 66491–66492 (2 files) | `ROM/273/49.DAT` to `ROM/273/50.DAT` | 27696 to 31376 |
| 66494 | `ROM/273/51.DAT` | 23952 |
| 66498 | `ROM/273/52.DAT` | 23760 |
| 66500 | `ROM/273/53.DAT` | 28080 |
| 66503 | `ROM/273/54.DAT` | 27936 |
| 66505–66507 (3 files) | `ROM/273/55.DAT` to `ROM/273/57.DAT` | 28096 to 33280 |
| 66509–66510 (2 files) | `ROM/273/58.DAT` to `ROM/273/59.DAT` | 28352 to 31200 |
| 66512 | `ROM/273/60.DAT` | 25280 |
| 66515–66516 (2 files) | `ROM/273/61.DAT` to `ROM/273/62.DAT` | 29712 to 32416 |
| 66518–66519 (2 files) | `ROM/273/63.DAT` to `ROM/273/64.DAT` | 32480 to 34016 |
| 66521 | `ROM/273/65.DAT` | 31776 |
| 66525 | `ROM/273/66.DAT` | 26384 |
| 66527 | `ROM/273/67.DAT` | 30032 |
| 66536 | `ROM/279/76.DAT` | 26224 |
| 66538–66542 (5 files) | `ROM/279/116.DAT` to `ROM/280/66.DAT` | 21968 to 36656 |
| 66603 | `ROM/263/106.DAT` | 17424 |
| 66611 | `ROM/266/82.DAT` | 39680 |
| 66613–66614 (2 files) | `ROM/266/105.DAT` to `ROM/267/46.DAT` | 24416 to 32384 |
| 66616 | `ROM/269/51.DAT` | 33296 |
| 66619–66620 (2 files) | `ROM/276/16.DAT` to `ROM/276/17.DAT` | 27696 to 31376 |
| 66622 | `ROM/276/18.DAT` | 23952 |
| 66626 | `ROM/276/19.DAT` | 23760 |
| 66628 | `ROM/276/20.DAT` | 28080 |
| 66631 | `ROM/276/21.DAT` | 27936 |
| 66633–66635 (3 files) | `ROM/276/22.DAT` to `ROM/276/24.DAT` | 28096 to 33280 |
| 66637–66638 (2 files) | `ROM/276/25.DAT` to `ROM/276/26.DAT` | 28352 to 31200 |
| 66640 | `ROM/276/27.DAT` | 25280 |
| 66643–66644 (2 files) | `ROM/276/28.DAT` to `ROM/276/29.DAT` | 29712 to 32416 |
| 66646–66647 (2 files) | `ROM/276/30.DAT` to `ROM/276/31.DAT` | 32480 to 34016 |
| 66649 | `ROM/276/32.DAT` | 31776 |
| 66653 | `ROM/276/33.DAT` | 26384 |
| 66655 | `ROM/276/34.DAT` | 30032 |
| 66664 | `ROM/279/81.DAT` | 26224 |
| 66666–66670 (5 files) | `ROM/279/117.DAT` to `ROM/280/67.DAT` | 21968 to 36656 |
| 66731 | `ROM/263/107.DAT` | 17424 |
| 66739 | `ROM/266/83.DAT` | 39680 |
| 66741–66742 (2 files) | `ROM/266/106.DAT` to `ROM/267/48.DAT` | 24416 to 32384 |
| 66744 | `ROM/269/52.DAT` | 33296 |
| 66747–66748 (2 files) | `ROM/276/35.DAT` to `ROM/276/36.DAT` | 27696 to 31376 |
| 66750 | `ROM/276/37.DAT` | 23952 |
| 66754 | `ROM/276/38.DAT` | 23760 |
| 66756 | `ROM/276/39.DAT` | 28080 |
| 66759 | `ROM/276/40.DAT` | 27936 |
| 66761–66763 (3 files) | `ROM/276/41.DAT` to `ROM/276/43.DAT` | 28096 to 33280 |
| 66765–66766 (2 files) | `ROM/276/44.DAT` to `ROM/276/45.DAT` | 28352 to 31200 |
| 66768 | `ROM/276/46.DAT` | 25280 |
| 66771–66772 (2 files) | `ROM/276/47.DAT` to `ROM/276/48.DAT` | 29712 to 32416 |
| 66774–66775 (2 files) | `ROM/276/49.DAT` to `ROM/276/50.DAT` | 32480 to 34016 |
| 66777 | `ROM/276/51.DAT` | 31776 |
| 66781 | `ROM/276/52.DAT` | 26384 |
| 66783 | `ROM/276/53.DAT` | 30032 |
| 66792 | `ROM/279/86.DAT` | 26224 |
| 66794–66798 (5 files) | `ROM/279/118.DAT` to `ROM/280/68.DAT` | 21968 to 36656 |
| 66859 | `ROM/263/108.DAT` | 17424 |
| 66867 | `ROM/266/84.DAT` | 39680 |
| 66869–66870 (2 files) | `ROM/266/107.DAT` to `ROM/267/50.DAT` | 24416 to 32384 |
| 66872 | `ROM/269/53.DAT` | 33296 |
| 66875–66876 (2 files) | `ROM/276/54.DAT` to `ROM/276/55.DAT` | 27696 to 31376 |
| 66878 | `ROM/276/56.DAT` | 23952 |
| 66882 | `ROM/276/57.DAT` | 23760 |
| 66884 | `ROM/276/58.DAT` | 28080 |
| 66887 | `ROM/276/59.DAT` | 27936 |
| 66889–66891 (3 files) | `ROM/276/60.DAT` to `ROM/276/62.DAT` | 28096 to 33280 |
| 66893–66894 (2 files) | `ROM/276/63.DAT` to `ROM/276/64.DAT` | 28352 to 31200 |
| 66896 | `ROM/276/65.DAT` | 25280 |
| 66899–66900 (2 files) | `ROM/276/66.DAT` to `ROM/276/67.DAT` | 29712 to 32416 |
| 66902–66903 (2 files) | `ROM/276/68.DAT` to `ROM/276/69.DAT` | 32480 to 34016 |
| 66905 | `ROM/276/70.DAT` | 31776 |
| 66909 | `ROM/276/71.DAT` | 26384 |
| 66911 | `ROM/276/72.DAT` | 30032 |
| 66920 | `ROM/279/91.DAT` | 26224 |
| 66922–66926 (5 files) | `ROM/279/119.DAT` to `ROM/280/69.DAT` | 21968 to 36656 |
| 66987 | `ROM/263/109.DAT` | 17424 |
| 66995 | `ROM/266/85.DAT` | 39680 |
| 66997–66998 (2 files) | `ROM/266/108.DAT` to `ROM/267/52.DAT` | 24416 to 32384 |
| 67000 | `ROM/269/54.DAT` | 33296 |
| 67003–67004 (2 files) | `ROM/276/73.DAT` to `ROM/276/74.DAT` | 27696 to 31376 |
| 67006 | `ROM/276/75.DAT` | 23952 |
| 67010 | `ROM/276/76.DAT` | 23760 |
| 67012 | `ROM/276/77.DAT` | 28080 |
| 67015 | `ROM/276/78.DAT` | 27936 |
| 67017–67019 (3 files) | `ROM/276/79.DAT` to `ROM/276/81.DAT` | 28096 to 33280 |
| 67021–67022 (2 files) | `ROM/276/82.DAT` to `ROM/276/83.DAT` | 28352 to 31200 |
| 67024 | `ROM/276/84.DAT` | 25280 |
| 67027–67028 (2 files) | `ROM/276/85.DAT` to `ROM/276/86.DAT` | 29712 to 32416 |
| 67030–67031 (2 files) | `ROM/276/87.DAT` to `ROM/276/88.DAT` | 32480 to 34016 |
| 67033 | `ROM/276/89.DAT` | 31776 |
| 67037 | `ROM/276/90.DAT` | 26384 |
| 67039 | `ROM/276/91.DAT` | 30032 |
| 67048 | `ROM/279/96.DAT` | 26224 |
| 67050–67054 (5 files) | `ROM/279/120.DAT` to `ROM/280/70.DAT` | 21968 to 36656 |
| 67115 | `ROM/263/110.DAT` | 17424 |
| 67123 | `ROM/266/86.DAT` | 39680 |
| 67125–67126 (2 files) | `ROM/266/109.DAT` to `ROM/267/54.DAT` | 24416 to 32384 |
| 67128 | `ROM/269/55.DAT` | 33296 |
| 67131–67132 (2 files) | `ROM/276/92.DAT` to `ROM/276/93.DAT` | 27696 to 31376 |
| 67134 | `ROM/276/94.DAT` | 23952 |
| 67138 | `ROM/276/95.DAT` | 23760 |
| 67140 | `ROM/276/96.DAT` | 28080 |
| 67143 | `ROM/276/97.DAT` | 27936 |
| 67145–67147 (3 files) | `ROM/276/98.DAT` to `ROM/276/100.DAT` | 28096 to 33280 |
| 67149–67150 (2 files) | `ROM/276/101.DAT` to `ROM/276/102.DAT` | 28352 to 31200 |
| 67152 | `ROM/276/103.DAT` | 25280 |
| 67155–67156 (2 files) | `ROM/276/104.DAT` to `ROM/276/105.DAT` | 29712 to 32416 |
| 67158–67159 (2 files) | `ROM/276/106.DAT` to `ROM/276/107.DAT` | 32480 to 34016 |
| 67161 | `ROM/276/108.DAT` | 31776 |
| 67165 | `ROM/276/109.DAT` | 26384 |
| 67167 | `ROM/276/110.DAT` | 30032 |
| 67176 | `ROM/279/101.DAT` | 26224 |
| 67178–67182 (5 files) | `ROM/279/121.DAT` to `ROM/280/71.DAT` | 21968 to 36656 |
| 67243 | `ROM/263/111.DAT` | 17424 |
| 67251 | `ROM/266/87.DAT` | 39680 |
| 67253–67254 (2 files) | `ROM/266/110.DAT` to `ROM/267/56.DAT` | 24416 to 32272 |
| 67256 | `ROM/269/56.DAT` | 33296 |
| 67259–67260 (2 files) | `ROM/276/111.DAT` to `ROM/276/112.DAT` | 27696 to 31376 |
| 67262 | `ROM/276/113.DAT` | 23952 |
| 67266 | `ROM/276/114.DAT` | 23760 |
| 67268 | `ROM/276/115.DAT` | 28080 |
| 67271 | `ROM/276/116.DAT` | 27936 |
| 67273–67275 (3 files) | `ROM/276/117.DAT` to `ROM/276/119.DAT` | 28096 to 33280 |
| 67277–67278 (2 files) | `ROM/276/120.DAT` to `ROM/276/121.DAT` | 28352 to 31200 |
| 67280 | `ROM/276/122.DAT` | 25280 |
| 67283–67284 (2 files) | `ROM/276/123.DAT` to `ROM/276/124.DAT` | 29712 to 32416 |
| 67286–67287 (2 files) | `ROM/276/125.DAT` to `ROM/276/126.DAT` | 32480 to 34016 |
| 67289 | `ROM/276/127.DAT` | 31776 |
| 67293 | `ROM/277/0.DAT` | 26384 |
| 67295 | `ROM/277/1.DAT` | 30032 |
| 67304 | `ROM/279/106.DAT` | 26224 |
| 67306–67310 (5 files) | `ROM/279/122.DAT` to `ROM/280/72.DAT` | 21968 to 36656 |
| 67355–67378 (24 files) | `ROM/10/9.DAT` to `ROM/216/4.DAT` | 7504 to 803456 |
| 67380–67383 (4 files) | `ROM/217/19.DAT` to `ROM/217/29.DAT` | 42992 to 77984 |
| 67386–67387 (2 files) | `ROM/217/57.DAT` to `ROM/217/58.DAT` | 127920 to 212976 |
| 67389–67545 (157 files) | `ROM/217/61.DAT` to `ROM8/0/34.DAT` | 2544 to 1175568 |
| 67547–67559 (13 files) | `ROM8/0/36.DAT` to `ROM8/0/65.DAT` | 5952 to 519584 |
| 67561–67562 (2 files) | `ROM/225/123.DAT` to `ROM/225/124.DAT` | 46224 to 100672 |
| 67565–67567 (3 files) | `ROM/225/127.DAT` to `ROM/226/38.DAT` | 79360 to 115248 |
| 67569–67610 (42 files) | `ROM/230/30.DAT` to `ROM/239/63.DAT` | 6352 to 1118496 |
| 70435–70438 (4 files) | `ROM/10/9.DAT` to `ROM/239/84.DAT` | 16592 to 138224 |
| 70440 | `ROM/239/93.DAT` | 371104 |
| 70442–70450 (9 files) | `ROM/240/105.DAT` to `ROM/239/103.DAT` | 8624 to 450864 |
| 70452–70453 (2 files) | `ROM/239/105.DAT` to `ROM/239/106.DAT` | 223648 to 223904 |
| 70455–70468 (14 files) | `ROM/239/108.DAT` to `ROM/239/121.DAT` | 27408 to 396400 |
| 70470–70531 (62 files) | `ROM/239/123.DAT` to `ROM/261/42.DAT` | 11888 to 631120 |
| 70533–70563 (31 files) | `ROM/262/17.DAT` to `ROM/280/4.DAT` | 9680 to 773952 |
| 70565–70579 (15 files) | `ROM9/3/99.DAT` to `ROM/301/118.DAT` | 45072 to 444000 |
| 70581–70607 (27 files) | `ROM/302/12.DAT` to `ROM/307/96.DAT` | 6288 to 367680 |
| 70609–70624 (16 files) | `ROM/310/119.DAT` to `ROM/311/71.DAT` | 10592 to 361712 |
| 70626–70860 (235 files) | `ROM/312/7.DAT` to `ROM/343/32.DAT` | 6304 to 704304 |
| 70862–70864 (3 files) | `ROM/348/121.DAT` to `ROM/348/123.DAT` | 21984 to 220240 |
| 70866–70933 (68 files) | `ROM/348/125.DAT` to `ROM/350/42.DAT` | 9552 to 736432 |
| 70935–70945 (11 files) | `ROM/350/44.DAT` to `ROM/350/55.DAT` | 37776 to 325040 |
| 71567 | `ROM/326/122.DAT` | 112480 |
| 72591 | `ROM/313/121.DAT` | 26896 |
| 72643 | `ROM/351/125.DAT` | 42256 |
| 72661–72664 (4 files) | `ROM/381/7.DAT` to `ROM/381/14.DAT` | 54624 to 74000 |
| 72709 | `ROM/380/5.DAT` | 25440 |
| 72720–72721 (2 files) | `ROM/357/125.DAT` to `ROM/357/126.DAT` | 30368 to 37872 |
| 72734–72744 (11 files) | `ROM/360/34.DAT` to `ROM/360/44.DAT` | 20320 to 39872 |
| 73103 | `ROM/327/6.DAT` | 110000 |
| 74127 | `ROM/313/127.DAT` | 26896 |
| 74179 | `ROM/351/126.DAT` | 42256 |
| 74197–74200 (4 files) | `ROM/381/8.DAT` to `ROM/381/15.DAT` | 54624 to 74000 |
| 74245 | `ROM/380/7.DAT` | 25440 |
| 74256–74257 (2 files) | `ROM/357/127.DAT` to `ROM/358/0.DAT` | 30368 to 37872 |
| 74270–74280 (11 files) | `ROM/360/45.DAT` to `ROM/360/55.DAT` | 20320 to 39872 |
| 74639 | `ROM/327/18.DAT` | 115552 |
| 75663 | `ROM/314/5.DAT` | 26896 |
| 75715 | `ROM/351/127.DAT` | 42256 |
| 75733–75736 (4 files) | `ROM/381/9.DAT` to `ROM/381/16.DAT` | 54624 to 74000 |
| 75781 | `ROM/380/9.DAT` | 25440 |
| 75792–75793 (2 files) | `ROM/358/1.DAT` to `ROM/358/2.DAT` | 30368 to 37872 |
| 75806–75816 (11 files) | `ROM/360/56.DAT` to `ROM/360/66.DAT` | 20320 to 39872 |
| 76175 | `ROM/327/30.DAT` | 112256 |
| 77199 | `ROM/314/11.DAT` | 26896 |
| 77251 | `ROM/352/0.DAT` | 42256 |
| 77269–77272 (4 files) | `ROM/381/10.DAT` to `ROM/381/17.DAT` | 41616 to 74000 |
| 77317 | `ROM/380/11.DAT` | 25440 |
| 77328–77329 (2 files) | `ROM/358/3.DAT` to `ROM/358/4.DAT` | 30368 to 37872 |
| 77342–77352 (11 files) | `ROM/360/67.DAT` to `ROM/360/77.DAT` | 20320 to 39872 |
| 77711 | `ROM/327/42.DAT` | 94480 |
| 78735 | `ROM/314/17.DAT` | 26896 |
| 78787 | `ROM/352/1.DAT` | 42256 |
| 78805–78808 (4 files) | `ROM/381/11.DAT` to `ROM/381/18.DAT` | 54624 to 74000 |
| 78853 | `ROM/380/14.DAT` | 25440 |
| 78864–78865 (2 files) | `ROM/358/5.DAT` to `ROM/358/6.DAT` | 30368 to 37872 |
| 78878–78888 (11 files) | `ROM/360/78.DAT` to `ROM/360/88.DAT` | 20320 to 39872 |
| 79247 | `ROM/327/54.DAT` | 115776 |
| 80271 | `ROM/314/23.DAT` | 26896 |
| 80323 | `ROM/352/2.DAT` | 42256 |
| 80341–80344 (4 files) | `ROM/381/12.DAT` to `ROM/381/19.DAT` | 54624 to 74000 |
| 80389 | `ROM/380/16.DAT` | 25440 |
| 80400–80401 (2 files) | `ROM/358/7.DAT` to `ROM/358/8.DAT` | 30368 to 37872 |
| 80414–80424 (11 files) | `ROM/360/89.DAT` to `ROM/360/99.DAT` | 20208 to 39872 |
| 80783 | `ROM/327/66.DAT` | 117504 |
| 81807 | `ROM/314/29.DAT` | 26896 |
| 81859 | `ROM/352/3.DAT` | 42256 |
| 81877–81880 (4 files) | `ROM/381/13.DAT` to `ROM/381/20.DAT` | 54624 to 74000 |
| 81925 | `ROM/380/18.DAT` | 25440 |
| 81936–81937 (2 files) | `ROM/358/9.DAT` to `ROM/358/10.DAT` | 30368 to 37872 |
| 81950–81960 (11 files) | `ROM/360/100.DAT` to `ROM/360/110.DAT` | 20320 to 39872 |
| 82035 | `ROM/376/73.DAT` | 40864 |
| 82115 | `ROM/352/4.DAT` | 42256 |
| 82134 | `ROM/380/35.DAT` | 41616 |
| 82181 | `ROM/380/19.DAT` | 25440 |
| 82193 | `ROM/358/11.DAT` | 30608 |
| 82206–82207 (2 files) | `ROM/360/111.DAT` to `ROM/360/112.DAT` | 24400 to 39680 |
| 82209 | `ROM/360/113.DAT` | 30576 |
| 82213 | `ROM/360/114.DAT` | 26224 |
| 82215 | `ROM/360/115.DAT` | 21968 |
| 82291 | `ROM/376/75.DAT` | 40864 |
| 82371 | `ROM/352/5.DAT` | 42256 |
| 82390 | `ROM/380/36.DAT` | 54624 |
| 82437 | `ROM/380/20.DAT` | 25440 |
| 82449 | `ROM/358/12.DAT` | 30608 |
| 82462–82463 (2 files) | `ROM/360/116.DAT` to `ROM/360/117.DAT` | 24400 to 39680 |
| 82465 | `ROM/360/118.DAT` | 30576 |
| 82469 | `ROM/360/119.DAT` | 26224 |
| 82471 | `ROM/360/120.DAT` | 21968 |
| 82547 | `ROM/376/77.DAT` | 40864 |
| 82627 | `ROM/352/6.DAT` | 42256 |
| 82646 | `ROM/380/37.DAT` | 54624 |
| 82693 | `ROM/380/21.DAT` | 25440 |
| 82705 | `ROM/358/13.DAT` | 30608 |
| 82718–82719 (2 files) | `ROM/360/121.DAT` to `ROM/360/122.DAT` | 24400 to 39680 |
| 82721 | `ROM/360/123.DAT` | 30576 |
| 82725 | `ROM/360/124.DAT` | 26224 |
| 82727 | `ROM/360/125.DAT` | 21968 |
| 82803 | `ROM/376/79.DAT` | 40864 |
| 82883 | `ROM/352/7.DAT` | 42256 |
| 82902 | `ROM/380/38.DAT` | 54624 |
| 82949 | `ROM/380/22.DAT` | 25440 |
| 82961 | `ROM/358/14.DAT` | 30608 |
| 82974–82975 (2 files) | `ROM/360/126.DAT` to `ROM/360/127.DAT` | 24400 to 39680 |
| 82977 | `ROM/361/0.DAT` | 30576 |
| 82981 | `ROM/361/1.DAT` | 26224 |
| 82983 | `ROM/361/2.DAT` | 21968 |
| 83059 | `ROM/376/81.DAT` | 40864 |
| 83139 | `ROM/352/8.DAT` | 42256 |
| 83158 | `ROM/380/39.DAT` | 54624 |
| 83205 | `ROM/380/23.DAT` | 25440 |
| 83217 | `ROM/358/15.DAT` | 30608 |
| 83230–83231 (2 files) | `ROM/361/3.DAT` to `ROM/361/4.DAT` | 24400 to 39680 |
| 83233 | `ROM/361/5.DAT` | 30576 |
| 83237 | `ROM/361/6.DAT` | 26224 |
| 83239 | `ROM/361/7.DAT` | 21968 |
| 83315 | `ROM/376/83.DAT` | 40864 |
| 83395 | `ROM/352/9.DAT` | 42256 |
| 83414 | `ROM/380/40.DAT` | 54624 |
| 83461 | `ROM/380/24.DAT` | 25440 |
| 83473 | `ROM/358/16.DAT` | 30608 |
| 83486–83487 (2 files) | `ROM/361/8.DAT` to `ROM/361/9.DAT` | 24400 to 39680 |
| 83489 | `ROM/361/10.DAT` | 30576 |
| 83493 | `ROM/361/11.DAT` | 26224 |
| 83495 | `ROM/361/12.DAT` | 21968 |
| 83571 | `ROM/376/85.DAT` | 40864 |
| 83651 | `ROM/352/10.DAT` | 42256 |
| 83670 | `ROM/380/41.DAT` | 54624 |
| 83717 | `ROM/380/25.DAT` | 25440 |
| 83729 | `ROM/358/17.DAT` | 30608 |
| 83742–83743 (2 files) | `ROM/361/13.DAT` to `ROM/361/14.DAT` | 24400 to 39680 |
| 83745 | `ROM/361/15.DAT` | 30576 |
| 83749 | `ROM/361/16.DAT` | 26224 |
| 83751 | `ROM/361/17.DAT` | 21968 |
| 83791–83792 (2 files) | `ROM/309/10.DAT` to `ROM/306/62.DAT` | 95520 to 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
| 86792–86980 (189 files) | `ROM/278/89.DAT` to `ROM/302/122.DAT` | 20224 to 544768 |
| 86982–87011 (30 files) | `ROM/303/2.DAT` to `ROM/306/120.DAT` | 39584 to 471264 |
| 87013–87057 (45 files) | `ROM/309/12.DAT` to `ROM/318/55.DAT` | 56768 to 540672 |
| 87059–87373 (315 files) | `ROM/318/57.DAT` to `ROM/387/5.DAT` | 16576 to 718864 |
| 88035–88069 (35 files) | `ROM/295/53.DAT` to `ROM/295/80.DAT` | 233504 to 450704 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 99915 | `ROM/309/28.DAT` | 586448 |
| 99936–99937 (2 files) | `ROM/309/49.DAT` to `ROM/309/50.DAT` | 549552 to 602832 |
| 99943 | `ROM/309/56.DAT` | 495712 |
| 99981 | `ROM/309/94.DAT` | 1495248 |
| 99987 | `ROM/309/100.DAT` | 759408 |
| 99992 | `ROM/309/105.DAT` | 2131392 |
| 100001 | `ROM/309/114.DAT` | 612128 |
| 100007 | `ROM/309/120.DAT` | 1362576 |
| 100010–100012 (3 files) | `ROM/309/123.DAT` to `ROM/309/125.DAT` | 981104 to 1121520 |
| 100015 | `ROM/310/0.DAT` | 1310240 |
| 100017–100019 (3 files) | `ROM/310/2.DAT` to `ROM/310/4.DAT` | 758624 to 1795408 |
| 100061 | `ROM/369/23.DAT` | 29312 |
| 100066 | `ROM/364/98.DAT` | 1177296 |
| 100073 | `ROM/369/24.DAT` | 520048 |
| 100078 | `ROM/369/27.DAT` | 224288 |
| 100082–100083 (2 files) | `ROM/370/88.DAT` to `ROM/370/89.DAT` | 47520 to 1185232 |
| 100094 | `ROM/371/116.DAT` | 1177296 |
| 100099 | `ROM/380/3.DAT` | 1187536 |
| 101739–101821 (83 files) | `ROM/345/47.DAT` to `ROM/357/18.DAT` | 40208 to 1766560 |
| 101823 | `ROM/364/67.DAT` | 427088 |
| 101825 | `ROM/364/100.DAT` | 1648624 |
| 101827 | `ROM/369/28.DAT` | 594528 |
| 101830–101832 (3 files) | `ROM/369/61.DAT` to `ROM/370/36.DAT` | 500064 to 1211376 |
| 101835–101836 (2 files) | `ROM/370/39.DAT` to `ROM/370/123.DAT` | 1287360 to 2275664 |
| 101838–101844 (7 files) | `ROM/371/74.DAT` to `ROM/375/99.DAT` | 583072 to 2055840 |
| 101846 | `ROM/376/26.DAT` | 1120800 |
| 101848–101849 (2 files) | `ROM/370/91.DAT` to `ROM/370/92.DAT` | 1185232 to 1541680 |
| 101853–101867 (15 files) | `ROM/371/41.DAT` to `ROM/371/55.DAT` | 278400 to 696608 |
| 101869–101870 (2 files) | `ROM/371/57.DAT` to `ROM/371/117.DAT` | 427088 to 520128 |
| 101872 | `ROM/371/119.DAT` | 1648624 |
| 101877 | `ROM/372/59.DAT` | 771632 |
| 101879–101881 (3 files) | `ROM/372/98.DAT` to `ROM/97/83.DAT` | 553648 to 626320 |
| 101884–101892 (9 files) | `ROM/377/107.DAT` to `ROM/376/10.DAT` | 426704 to 1384000 |
| 101898 | `ROM/377/114.DAT` | 2489872 |
| 101901–101903 (3 files) | `ROM/380/42.DAT` to `ROM/384/106.DAT` | 46784 to 2060272 |
| 102449–102456 (8 files) | `ROM/10/9.DAT` to `ROM/350/74.DAT` | 16592 to 295472 |
| 102458–102487 (30 files) | `ROM/350/76.DAT` to `ROM/378/108.DAT` | 5232 to 758400 |
| 102718 | `ROM/353/64.DAT` | 400176 |
| 102736 | `ROM/371/58.DAT` | 548352 |
| 102743 | `ROM/384/109.DAT` | 206624 |
| 105210 | `ROM/372/101.DAT` | 25984 |
| 105223–105224 (2 files) | `ROM/376/87.DAT` to `ROM/376/88.DAT` | 27632 to 31328 |
| 105226 | `ROM/376/89.DAT` | 23904 |
| 105230 | `ROM/376/90.DAT` | 23712 |
| 105232 | `ROM/376/91.DAT` | 28032 |
| 105510 | `ROM/372/103.DAT` | 25984 |
| 105523–105524 (2 files) | `ROM/376/92.DAT` to `ROM/376/93.DAT` | 27632 to 31328 |
| 105526 | `ROM/376/94.DAT` | 23904 |
| 105530 | `ROM/376/95.DAT` | 23712 |
| 105532 | `ROM/376/96.DAT` | 28032 |
| 105810 | `ROM/372/105.DAT` | 25984 |
| 105823–105824 (2 files) | `ROM/376/97.DAT` to `ROM/376/98.DAT` | 27632 to 31328 |
| 105826 | `ROM/376/99.DAT` | 23904 |
| 105830 | `ROM/376/100.DAT` | 23712 |
| 105832 | `ROM/376/101.DAT` | 28032 |
| 106110 | `ROM/372/107.DAT` | 25984 |
| 106123–106124 (2 files) | `ROM/376/102.DAT` to `ROM/376/103.DAT` | 27632 to 31328 |
| 106126 | `ROM/376/104.DAT` | 23904 |
| 106130 | `ROM/376/105.DAT` | 23712 |
| 106132 | `ROM/376/106.DAT` | 28032 |
| 106410 | `ROM/372/109.DAT` | 25984 |
| 106423–106424 (2 files) | `ROM/376/107.DAT` to `ROM/376/108.DAT` | 27632 to 31328 |
| 106426 | `ROM/376/109.DAT` | 23904 |
| 106430 | `ROM/376/110.DAT` | 23712 |
| 106432 | `ROM/376/111.DAT` | 28032 |
| 106710 | `ROM/372/111.DAT` | 25984 |
| 106723–106724 (2 files) | `ROM/376/112.DAT` to `ROM/376/113.DAT` | 27632 to 31328 |
| 106726 | `ROM/376/114.DAT` | 23904 |
| 106730 | `ROM/376/115.DAT` | 23712 |
| 106732 | `ROM/376/116.DAT` | 28032 |
| 107010 | `ROM/372/113.DAT` | 25984 |
| 107023–107024 (2 files) | `ROM/376/117.DAT` to `ROM/376/118.DAT` | 27632 to 31328 |
| 107026 | `ROM/376/119.DAT` | 23904 |
| 107030 | `ROM/376/120.DAT` | 23712 |
| 107032 | `ROM/376/121.DAT` | 28032 |
| 107310 | `ROM/372/115.DAT` | 25984 |
| 107323–107333 (11 files) | `ROM/376/122.DAT` to `ROM/377/4.DAT` | 23712 to 31328 |
| 107610 | `ROM/372/117.DAT` | 25984 |
| 107623–107633 (11 files) | `ROM/377/5.DAT` to `ROM/377/15.DAT` | 23712 to 31328 |
| 107910 | `ROM/372/119.DAT` | 25984 |
| 107923–107933 (11 files) | `ROM/377/16.DAT` to `ROM/377/26.DAT` | 23712 to 31328 |
| 108210 | `ROM/372/121.DAT` | 25984 |
| 108223–108233 (11 files) | `ROM/377/27.DAT` to `ROM/377/37.DAT` | 23712 to 31328 |
| 108510 | `ROM/372/123.DAT` | 25984 |
| 108523–108533 (11 files) | `ROM/377/38.DAT` to `ROM/377/48.DAT` | 23712 to 31328 |
| 108810 | `ROM/372/125.DAT` | 25984 |
| 108823–108833 (11 files) | `ROM/377/49.DAT` to `ROM/377/59.DAT` | 23712 to 31328 |
| 109103 | `ROM/371/12.DAT` | 43552 |
| 109110 | `ROM/372/127.DAT` | 25984 |
| 109123–109133 (11 files) | `ROM/377/60.DAT` to `ROM/377/70.DAT` | 23712 to 31328 |

</details>
<!-- xidats:generated:end files -->
