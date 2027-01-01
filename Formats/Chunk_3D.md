# Sound effect references (chunk type 0x3D)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 25579 files under 37518 file IDs, from 0 to 109443 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 464 to 15495456 bytes |
| **Chunks** | 366625 |
<!-- xidats:generated:end info -->

## What it is

This chunk selects a sound effect by number.
The client loads it with effects and zone resources; a timeline or sound element requests playback later.
Its `SeSep` signature selects numbered sound playback rather than direct playback of the following bytes.
[Timeline commands](Chunk_07.md) supply position, attenuation, and playback controls.

## Layout

All integers are little-endian; floats are IEEE 754 binary32.
Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct SoundHeader {
    char signature[5];       // +0x00
    char spaces[2];          // +0x05
    uint8_t stored07;        // +0x07
    uint32_t soundId;        // +0x08
    uint32_t control;        // +0x0C
};
// Remaining payload bytes are a stored tail of payloadLength - 16 bytes.
#pragma pack(pop)
```

The 16-byte header comes first.
Its stored sound data ends at `control & 0x7FFFFFFF`; remaining bytes align the payload to 16 bytes.
Retain both the data tail and alignment bytes verbatim.

## Fields

The numbers cover 374,382 chunks in 25,921 physical DAT files.
Their payloads contain 64,765,248 bytes.

### SoundHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `signature` | `char[5]` | Numbered sound signature. | ASCII `SeSep`, exactly 5 bytes, in all 374,382 chunks. |
| 0x05 | `spaces` | `char[2]` | Signature suffix. | ASCII spaces `0x20 0x20` in all 374,382 chunks. |
| 0x07 | `stored07` | `uint8_t` | Saved signature byte; numbered playback never reads it. Preserve the listed value. | 6 distinct values in the files. |
| 0x08 | `soundId` | `uint32_t` | Sound effect number sent to the audio manager. | 1 to 564016 sound identifiers; 10,664 distinct values; step 1. |
| 0x0C | `control` | `uint32_t` | Low 31 bits give stored sound length in bytes, including this 16-byte header; bit 31 selects one-shot lifetime handling. | 44 to 2948 bytes, before alignment; 376 distinct values; step 4. |

**`stored07` values**

| Value | Meaning | Records |
|---|---|---|
| 0 | Saved signature byte; numbered playback never reads it. Preserve the listed value. | 371,515 |
| 10 | Saved signature byte; numbered playback never reads it. Preserve the listed value. | 113 |
| 20 | Saved signature byte; numbered playback never reads it. Preserve the listed value. | 1,893 |
| 25 | Saved signature byte; numbered playback never reads it. Preserve the listed value. | 34 |
| 30 | Saved signature byte; numbered playback never reads it. Preserve the listed value. | 203 |
| 40 | Saved signature byte; numbered playback never reads it. Preserve the listed value. | 624 |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 31 | `0x80000000` | One-shot lifetime handling | 5,437 |

Bit 31 is a flag: each number is the sum of its length bits and the masks of the flags that are on.
Set bit 31 makes the sound element report active even when its generator does not request one-shot lifetime handling.
Clear bit 31 leaves that activity result to the generator.
Bits 0..30 encode a byte count, rather than independent flags.
For example, stored control `0x8000003C = 0x80000000 + 0x0000003C` means 60 bytes and bit 31 set (1 chunks).
The stored sound length is a multiple of 4.
Payload length equals that count rounded up to 16 bytes.
The alignment tail has 0, 4, 8, or 12 bytes; 4721 chunks have nonzero alignment bytes.

Sound numbers 2239 and 2063 share a duplicate-play guard; stopping either clears it.

| Sound ID | Meaning | Records |
|---|---|---|
| 2063 | Share one playback latch; another play is suppressed while it is set | 71 |
| 2239 | Share one playback latch; another play is suppressed while it is set | 4 |

Other sound IDs use ordinary numbered playback. The ID selects an audio-manager sound effect, rather than a byte offset in this chunk.

### Remaining payload

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x10 | `storedData` | `uint8_t[]` | Stored legacy sound bytes. Numbered playback never reads them; it loads a separate sound file using soundId. | 28 to 2932 bytes; 376 distinct lengths; step 4. Ends at the low 31-bit length. |
| Stored sound length | `alignment` | `uint8_t[]` | Alignment to 16 bytes; preserve stored values. | 0, 4, 8, or 12 bytes. |

## Reading it

1. Read the 16-byte sound header.
2. Use soundId as the numbered sound identifier.
3. Mask with 0x7FFFFFFF for the stored sound length; separate the final alignment bytes.
4. Retain all tail bytes when editing.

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

for b in chunks(sys.argv[1], 0x3D):
    assert b[:5] == b'SeSep' and b[5:7] == b'  '
    sound_id, control = struct.unpack_from('<II', b, 8)
    length = control & 0x7FFFFFFF
    assert (length + 15) & ~15 == len(b)
    print(sound_id, bool(control & 0x80000000), b[16:length].hex(), b[length:].hex())
```

## Not known yet

Numbered playback never reads the bytes after this header. It queues only soundId, then loads a separate SeWave sound file.
Signature byte 7 and the sound-alignment bytes never reach the sound decoder. Numbered playback uses only soundId.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the sound resource for chunk type 0x3D. |
| `0x10071EF0` | Copies the complete descriptor. |
| `0x10036170` | Selects the zone sound by soundId. |
| `0x10038330` | Queues playback and applies the special-ID duplicate guard. |
| `0x10247760` | Recognizes SeSep and queues command 2 with soundId. |
| `0x10036B90` | Stops sound by handle or ID and clears the duplicate guard. |
| `0x1005E730` | Returns soundId. |
| `0x1005E740` | Returns control bit 31. |
| `0x10036770` | Reports sound-element activity using its generator and control bit 31. |
| `0x100580B0` | Reads the sound ID and one-shot flag for timeline commands. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 |
| 101–358 (258 files) | `ROM3/0/0.DAT` to `ROM/1/22.DAT` | 1051696 to 15495456 |
| 361–369 (9 files) | `ROM/1/50.DAT` to `ROM/1/58.DAT` | 730304 to 1402336 |
| 372–373 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 381–392 (12 files) | `ROM/1/68.DAT` to `ROM9/0/2.DAT` | 696896 to 2091648 |
| 399–402 (4 files) | `ROM/1/81.DAT` to `ROM/1/84.DAT` | 1133792 to 1395712 |
| 404 | `ROM/1/86.DAT` | 703296 |
| 409 | `ROM/1/91.DAT` | 785040 |
| 412–414 (3 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 424–425 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 429 | `ROM/1/106.DAT` | 1569184 |
| 434–448 (15 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1580624 |
| 452–453 (2 files) | `ROM/1/124.DAT` to `ROM/1/125.DAT` | 1586976 to 1600000 |
| 456–458 (3 files) | `ROM/2/0.DAT` to `ROM/2/2.DAT` | 923056 to 1071440 |
| 461–463 (3 files) | `ROM/2/5.DAT` to `ROM/0/40.DAT` | 1299696 to 1514832 |
| 465 | `ROM/2/7.DAT` | 1343168 |
| 470 | `ROM/0/40.DAT` | 1299696 |
| 477–478 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 480 | `ROM/2/19.DAT` | 1427392 |
| 489–493 (5 files) | `ROM/2/28.DAT` to `ROM/2/32.DAT` | 995200 to 1017824 |
| 495 | `ROM/2/34.DAT` | 711952 |
| 497 | `ROM/2/36.DAT` | 840448 |
| 500 | `ROM/0/40.DAT` | 1299696 |
| 514–515 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 524–527 (4 files) | `ROM/2/60.DAT` to `ROM/2/63.DAT` | 458016 to 1266144 |
| 529–530 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 540 | `ROM/2/74.DAT` | 1227264 |
| 542 | `ROM/0/40.DAT` | 1299696 |
| 550–553 (4 files) | `ROM/2/83.DAT` to `ROM/0/40.DAT` | 1299696 to 1486400 |
| 555 | `ROM/2/87.DAT` | 815040 |
| 563 | `ROM/2/95.DAT` | 1481696 |
| 565–567 (3 files) | `ROM/2/97.DAT` to `ROM/0/40.DAT` | 1261760 to 1338096 |
| 578–579 (2 files) | `ROM/0/40.DAT` to `ROM/0/40.DAT` | 1299696 to 1299696 |
| 586–590 (5 files) | `ROM/0/40.DAT` to `ROM/2/118.DAT` | 1182608 to 1299696 |
| 594 | `ROM/0/40.DAT` | 1299696 |
| 599 | `ROM/0/40.DAT` | 1299696 |
| 604–611 (8 files) | `ROM/0/40.DAT` to `ROM2/0/34.DAT` | 629184 to 1299696 |
| 613 | `ROM/0/40.DAT` | 1299696 |
| 616–617 (2 files) | `ROM2/15/122.DAT` to `ROM2/15/123.DAT` | 5357184 to 5832000 |
| 619 | `ROM2/16/2.DAT` | 7184656 |
| 640–646 (7 files) | `ROM3/0/47.DAT` to `ROM3/3/83.DAT` | 428384 to 10780304 |
| 659 | `ROM4/5/7.DAT` | 5253200 |
| 664 | `ROM4/0/43.DAT` | 1481312 |
| 667 | `ROM4/0/46.DAT` | 1085840 |
| 674–676 (3 files) | `ROM4/4/123.DAT` to `ROM4/4/125.DAT` | 1396832 to 1523136 |
| 678 | `ROM4/4/127.DAT` | 1008960 |
| 684 | `ROM9/5/48.DAT` | 6255408 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 700 | `ROM/0/40.DAT` | 1299696 |
| 1300 | `ROM/3/2.DAT` | 543424 |
| 1304 | `ROM/3/2.DAT` | 543424 |
| 1308–1332 (25 files) | `ROM/97/58.DAT` to `ROM/3/6.DAT` | 76720 to 1494672 |
| 1336–1337 (2 files) | `ROM/3/10.DAT` to `ROM/3/11.DAT` | 225136 to 251104 |
| 1342 | `ROM/3/16.DAT` | 254416 |
| 1345–1347 (3 files) | `ROM/3/19.DAT` to `ROM/3/21.DAT` | 225136 to 276880 |
| 1351 | `ROM/3/25.DAT` | 77120 |
| 1353–1355 (3 files) | `ROM/3/27.DAT` to `ROM/3/29.DAT` | 34624 to 95936 |
| 1357 | `ROM/142/100.DAT` | 134928 |
| 1364–1365 (2 files) | `ROM/3/38.DAT` to `ROM/3/39.DAT` | 231856 to 325024 |
| 1369 | `ROM/3/43.DAT` | 283936 |
| 1381 | `ROM/3/55.DAT` | 216000 |
| 1386–1389 (4 files) | `ROM/3/60.DAT` to `ROM/3/63.DAT` | 226496 to 238768 |
| 1409–1413 (5 files) | `ROM/3/83.DAT` to `ROM/3/87.DAT` | 212816 to 314368 |
| 1427–1429 (3 files) | `ROM/3/101.DAT` to `ROM/3/103.DAT` | 253280 to 308368 |
| 1446–1452 (7 files) | `ROM/3/120.DAT` to `ROM/3/126.DAT` | 225952 to 369488 |
| 1462–1465 (4 files) | `ROM/4/8.DAT` to `ROM/4/11.DAT` | 366448 to 366848 |
| 1489–1490 (2 files) | `ROM/4/35.DAT` to `ROM/4/36.DAT` | 129136 to 210320 |
| 1493–1494 (2 files) | `ROM/4/39.DAT` to `ROM/4/40.DAT` | 209696 to 225136 |
| 1499–1506 (8 files) | `ROM/4/45.DAT` to `ROM/4/52.DAT` | 251344 to 393856 |
| 1508–1529 (22 files) | `ROM/4/54.DAT` to `ROM/4/75.DAT` | 265488 to 541520 |
| 1531–1534 (4 files) | `ROM/4/77.DAT` to `ROM/4/80.DAT` | 268816 to 363408 |
| 1536–1537 (2 files) | `ROM/4/82.DAT` to `ROM/4/83.DAT` | 225136 to 287440 |
| 1539 | `ROM/4/85.DAT` | 225136 |
| 1541–1549 (9 files) | `ROM/4/87.DAT` to `ROM/4/95.DAT` | 132688 to 521088 |
| 1551 | `ROM/4/97.DAT` | 243136 |
| 1556–1597 (42 files) | `ROM/172/68.DAT` to `ROM/4/126.DAT` | 164416 to 1068960 |
| 1600–1602 (3 files) | `ROM/4/127.DAT` to `ROM/95/68.DAT` | 245680 to 263424 |
| 1604–1625 (22 files) | `ROM/5/1.DAT` to `ROM/154/107.DAT` | 72768 to 741888 |
| 1627–1660 (34 files) | `ROM/142/93.DAT` to `ROM/128/78.DAT` | 59792 to 1158896 |
| 1664–1770 (107 files) | `ROM/5/33.DAT` to `ROM/136/29.DAT` | 76816 to 1256192 |
| 1776–1811 (36 files) | `ROM/5/109.DAT` to `ROM/6/16.DAT` | 419216 to 942224 |
| 1816–1817 (2 files) | `ROM/288/84.DAT` to `ROM/288/85.DAT` | 846976 to 1300432 |
| 1826 | `ROM/258/57.DAT` | 1515504 |
| 1828–1852 (25 files) | `ROM/249/53.DAT` to `ROM/6/53.DAT` | 563232 to 1623520 |
| 1864 | `ROM/6/54.DAT` | 325424 |
| 1869–2020 (152 files) | `ROM/9/90.DAT` to `ROM/7/62.DAT` | 320672 to 2064032 |
| 2038–2056 (19 files) | `ROM/4/127.DAT` to `ROM/136/51.DAT` | 245680 to 769664 |
| 2060–2062 (3 files) | `ROM/136/52.DAT` to `ROM/128/80.DAT` | 92384 to 741936 |
| 2071–2100 (30 files) | `ROM/125/72.DAT` to `ROM/4/127.DAT` | 72832 to 1850944 |
| 2103–2110 (8 files) | `ROM/7/84.DAT` to `ROM/7/91.DAT` | 283136 to 415008 |
| 2118 | `ROM/7/99.DAT` | 339760 |
| 2120 | `ROM/7/101.DAT` | 293424 |
| 2124–2127 (4 files) | `ROM/7/105.DAT` to `ROM/7/108.DAT` | 273808 to 288784 |
| 2130–2132 (3 files) | `ROM/7/111.DAT` to `ROM/7/113.DAT` | 288096 to 297168 |
| 2135–2139 (5 files) | `ROM/7/116.DAT` to `ROM/7/120.DAT` | 253808 to 401184 |
| 2222 | `ROM/8/75.DAT` | 374144 |
| 2230 | `ROM/8/83.DAT` | 364672 |
| 2260–2262 (3 files) | `ROM/8/113.DAT` to `ROM/92/102.DAT` | 86496 to 86528 |
| 2265–2269 (5 files) | `ROM/174/64.DAT` to `ROM/241/93.DAT` | 89120 to 89152 |
| 2273–2274 (2 files) | `ROM/119/80.DAT` to `ROM/119/81.DAT` | 383152 to 426336 |
| 2278 | `ROM/142/99.DAT` | 166288 |
| 2282–2284 (3 files) | `ROM/146/109.DAT` to `ROM/146/111.DAT` | 305280 to 332240 |
| 2294–2295 (2 files) | `ROM/155/103.DAT` to `ROM/156/50.DAT` | 393040 to 436848 |
| 2297–2298 (2 files) | `ROM/162/127.DAT` to `ROM/165/88.DAT` | 287600 to 633136 |
| 2300–2311 (12 files) | `ROM/9/5.DAT` to `ROM/9/14.DAT` | 469600 to 1019008 |
| 2315 | `ROM/9/18.DAT` | 482256 |
| 2319 | `ROM/9/22.DAT` | 538976 |
| 2344–2369 (26 files) | `ROM3/7/93.DAT` to `ROM/9/44.DAT` | 47968 to 674752 |
| 2372–2392 (21 files) | `ROM3/10/31.DAT` to `ROM/9/51.DAT` | 46784 to 3695280 |
| 2396 | `ROM/9/56.DAT` | 323664 |
| 2401 | `ROM/9/61.DAT` | 322944 |
| 2406–2449 (44 files) | `ROM3/5/35.DAT` to `ROM3/10/34.DAT` | 278400 to 1634608 |
| 2451–2452 (2 files) | `ROM3/10/36.DAT` to `ROM/258/59.DAT` | 1422000 to 1422272 |
| 2454–2455 (2 files) | `ROM3/10/39.DAT` to `ROM/258/60.DAT` | 1618912 to 1638336 |
| 2457–2458 (2 files) | `ROM/258/61.DAT` to `ROM/258/62.DAT` | 641264 to 641264 |
| 2460 | `ROM3/10/45.DAT` | 3115120 |
| 2476–2505 (30 files) | `ROM/9/121.DAT` to `ROM2/22/51.DAT` | 343024 to 956912 |
| 2507–2508 (2 files) | `ROM/156/25.DAT` to `ROM2/22/54.DAT` | 445168 to 1180800 |
| 2511–2513 (3 files) | `ROM2/22/57.DAT` to `ROM2/22/59.DAT` | 443824 to 445168 |
| 2517 | `ROM2/22/63.DAT` | 443824 |
| 2521–2523 (3 files) | `ROM2/22/67.DAT` to `ROM2/22/69.DAT` | 443824 to 445456 |
| 2525–2526 (2 files) | `ROM2/22/71.DAT` to `ROM2/22/72.DAT` | 444576 to 444576 |
| 2530–2531 (2 files) | `ROM2/22/76.DAT` to `ROM2/22/77.DAT` | 446320 to 446528 |
| 2533 | `ROM2/22/79.DAT` | 446528 |
| 2539 | `ROM2/22/85.DAT` | 494400 |
| 2546 | `ROM2/22/92.DAT` | 500656 |
| 2549–2551 (3 files) | `ROM/148/106.DAT` to `ROM2/22/97.DAT` | 440544 to 468784 |
| 2554–2555 (2 files) | `ROM2/22/100.DAT` to `ROM2/22/101.DAT` | 629264 to 629264 |
| 2559–2563 (5 files) | `ROM2/22/105.DAT` to `ROM/159/26.DAT` | 465376 to 630512 |
| 2565–2567 (3 files) | `ROM2/22/111.DAT` to `ROM2/22/113.DAT` | 628688 to 2390096 |
| 2569–2570 (2 files) | `ROM2/22/115.DAT` to `ROM2/22/116.DAT` | 754944 to 754944 |
| 2572 | `ROM2/22/118.DAT` | 756544 |
| 2576–2582 (7 files) | `ROM/159/27.DAT` to `ROM2/23/0.DAT` | 630768 to 756752 |
| 2584 | `ROM2/23/2.DAT` | 633520 |
| 2588–2592 (5 files) | `ROM2/23/6.DAT` to `ROM2/23/10.DAT` | 628848 to 629520 |
| 2596–2599 (4 files) | `ROM2/23/14.DAT` to `ROM/157/123.DAT` | 522656 to 633904 |
| 2601 | `ROM2/23/19.DAT` | 544256 |
| 2603 | `ROM2/23/21.DAT` | 544256 |
| 2606–2614 (9 files) | `ROM2/23/24.DAT` to `ROM/161/3.DAT` | 72816 to 2457536 |
| 2618–2635 (18 files) | `ROM2/23/36.DAT` to `ROM2/23/53.DAT` | 553712 to 663424 |
| 2637–2639 (3 files) | `ROM2/23/55.DAT` to `ROM/157/56.DAT` | 112368 to 664720 |
| 2645–2678 (34 files) | `ROM/152/123.DAT` to `ROM3/10/77.DAT` | 241024 to 1243056 |
| 2683–2685 (3 files) | `ROM/190/125.DAT` to `ROM/187/11.DAT` | 198896 to 496752 |
| 2699 | `ROM/4/127.DAT` | 245680 |
| 2728 | `ROM2/16/15.DAT` | 361232 |
| 2735–2737 (3 files) | `ROM2/16/22.DAT` to `ROM2/16/24.DAT` | 249248 to 283808 |
| 2773 | `ROM3/8/27.DAT` | 506720 |
| 2800–3087 (288 files) | `ROM/10/8.DAT` to `ROM/263/47.DAT` | 7680 to 291568 |
| 3089–3165 (77 files) | `ROM/168/3.DAT` to `ROM/268/44.DAT` | 28288 to 456672 |
| 3167–3280 (114 files) | `ROM/269/70.DAT` to `ROM/13/22.DAT` | 16288 to 105472 |
| 3282–3306 (25 files) | `ROM/196/88.DAT` to `ROM/13/31.DAT` | 28736 to 123664 |
| 3309–3312 (4 files) | `ROM/13/34.DAT` to `ROM/92/108.DAT` | 18704 to 41168 |
| 3400–3738 (339 files) | `ROM/97/97.DAT` to `ROM/318/51.DAT` | 2208 to 371424 |
| 3740–3821 (82 files) | `ROM/321/65.DAT` to `ROM/383/14.DAT` | 688 to 446896 |
| 3901–3915 (15 files) | `ROM/13/39.DAT` to `ROM/13/53.DAT` | 17248 to 199360 |
| 3917–3940 (24 files) | `ROM/13/55.DAT` to `ROM/220/87.DAT` | 47232 to 215904 |
| 3944–3946 (3 files) | `ROM/13/72.DAT` to `ROM/13/74.DAT` | 46704 to 96544 |
| 3948–3950 (3 files) | `ROM/13/75.DAT` to `ROM/13/77.DAT` | 57904 to 105056 |
| 3952–3956 (5 files) | `ROM/13/78.DAT` to `ROM/13/82.DAT` | 46736 to 109488 |
| 3958–3961 (4 files) | `ROM/13/83.DAT` to `ROM/13/86.DAT` | 37904 to 191216 |
| 3963–3966 (4 files) | `ROM/13/87.DAT` to `ROM/13/90.DAT` | 46784 to 108336 |
| 3968–3969 (2 files) | `ROM/13/91.DAT` to `ROM/131/9.DAT` | 46864 to 70832 |
| 3972–3973 (2 files) | `ROM/13/92.DAT` to `ROM/13/93.DAT` | 105424 to 107872 |
| 3975–3976 (2 files) | `ROM/13/94.DAT` to `ROM/13/95.DAT` | 115840 to 148160 |
| 3978–3990 (13 files) | `ROM/13/96.DAT` to `ROM/13/108.DAT` | 27680 to 105424 |
| 3992–4025 (34 files) | `ROM/13/109.DAT` to `ROM/14/14.DAT` | 30128 to 161024 |
| 4036–4039 (4 files) | `ROM/14/15.DAT` to `ROM/14/18.DAT` | 53952 to 131136 |
| 4043–4047 (5 files) | `ROM/14/19.DAT` to `ROM/14/23.DAT` | 127904 to 243216 |
| 4050–4055 (6 files) | `ROM/14/24.DAT` to `ROM/14/29.DAT` | 38448 to 128096 |
| 4058–4062 (5 files) | `ROM/14/30.DAT` to `ROM/14/34.DAT` | 43888 to 93968 |
| 4064–4065 (2 files) | `ROM/14/35.DAT` to `ROM/14/36.DAT` | 70032 to 82480 |
| 4067–4077 (11 files) | `ROM/14/37.DAT` to `ROM/14/47.DAT` | 46064 to 150320 |
| 4081–4084 (4 files) | `ROM/14/48.DAT` to `ROM/142/105.DAT` | 118400 to 214880 |
| 4086–4089 (4 files) | `ROM/14/50.DAT` to `ROM/14/53.DAT` | 44176 to 85456 |
| 4092–4098 (7 files) | `ROM/14/55.DAT` to `ROM/14/61.DAT` | 19040 to 141536 |
| 4100–4107 (8 files) | `ROM/14/63.DAT` to `ROM/14/69.DAT` | 44240 to 168688 |
| 4109–4114 (6 files) | `ROM/14/70.DAT` to `ROM/14/75.DAT` | 69296 to 149024 |
| 4116–4123 (8 files) | `ROM/14/76.DAT` to `ROM/14/83.DAT` | 53824 to 93024 |
| 4128–4130 (3 files) | `ROM/14/84.DAT` to `ROM/14/86.DAT` | 44336 to 85360 |
| 4132–4136 (5 files) | `ROM/14/87.DAT` to `ROM/14/91.DAT` | 30112 to 101664 |
| 4139 | `ROM/14/92.DAT` | 82608 |
| 4141–4144 (4 files) | `ROM/14/93.DAT` to `ROM/14/96.DAT` | 49888 to 83744 |
| 4153–4161 (9 files) | `ROM/14/97.DAT` to `ROM/136/58.DAT` | 51552 to 142192 |
| 4164–4169 (6 files) | `ROM/14/100.DAT` to `ROM/14/105.DAT` | 38112 to 91936 |
| 4175–4183 (9 files) | `ROM/142/109.DAT` to `ROM/14/111.DAT` | 54832 to 186960 |
| 4185–4199 (15 files) | `ROM/14/112.DAT` to `ROM/14/122.DAT` | 27568 to 155680 |
| 4201 | `ROM/14/123.DAT` | 76976 |
| 4203–4204 (2 files) | `ROM/14/124.DAT` to `ROM/14/125.DAT` | 85696 to 115856 |
| 4206–4207 (2 files) | `ROM/14/126.DAT` to `ROM/14/127.DAT` | 102144 to 165696 |
| 4209–4214 (6 files) | `ROM/15/0.DAT` to `ROM/136/62.DAT` | 78272 to 137728 |
| 4216–4225 (10 files) | `ROM/136/63.DAT` to `ROM/15/2.DAT` | 43120 to 229264 |
| 4227–4231 (5 files) | `ROM/15/3.DAT` to `ROM/15/7.DAT` | 70624 to 146928 |
| 4234–4245 (12 files) | `ROM/15/8.DAT` to `ROM/142/117.DAT` | 52672 to 190224 |
| 4249–4259 (11 files) | `ROM/15/11.DAT` to `ROM/15/21.DAT` | 49696 to 154224 |
| 4261–4264 (4 files) | `ROM/15/22.DAT` to `ROM/15/25.DAT` | 84912 to 141936 |
| 4266–4267 (2 files) | `ROM/15/26.DAT` to `ROM/15/27.DAT` | 92592 to 108448 |
| 4272–4283 (12 files) | `ROM/15/28.DAT` to `ROM/15/39.DAT` | 38288 to 404912 |
| 4286–4298 (13 files) | `ROM/15/40.DAT` to `ROM/97/16.DAT` | 94464 to 171056 |
| 4301–4405 (105 files) | `ROM/172/84.DAT` to `ROM/118/118.DAT` | 18864 to 404912 |
| 4412–4613 (202 files) | `ROM/15/89.DAT` to `ROM/198/2.DAT` | 2448 to 380736 |
| 4615–4698 (84 files) | `ROM/212/27.DAT` to `ROM/287/40.DAT` | 23712 to 346112 |
| 4700–4751 (52 files) | `ROM/287/24.DAT` to `ROM/369/65.DAT` | 19264 to 331680 |
| 4912–4966 (55 files) | `ROM/16/41.DAT` to `ROM/128/97.DAT` | 544 to 149792 |
| 4968–5029 (62 files) | `ROM/131/10.DAT` to `ROM/16/91.DAT` | 6000 to 130784 |
| 5031–5035 (5 files) | `ROM/16/93.DAT` to `ROM/16/97.DAT` | 37232 to 275632 |
| 5038–5059 (22 files) | `ROM/16/100.DAT` to `ROM/98/24.DAT` | 1968 to 67504 |
| 5061 | `ROM/98/26.DAT` | 64432 |
| 5066–5069 (4 files) | `ROM2/23/90.DAT` to `ROM2/23/93.DAT` | 32528 to 103664 |
| 5072–5087 (16 files) | `ROM2/23/96.DAT` to `ROM2/23/111.DAT` | 2272 to 228288 |
| 5089–5090 (2 files) | `ROM2/23/113.DAT` to `ROM2/23/114.DAT` | 39888 to 47552 |
| 5092–5157 (66 files) | `ROM2/23/116.DAT` to `ROM/17/17.DAT` | 464 to 275088 |
| 7080–7108 (29 files) | `ROM/27/87.DAT` to `ROM/27/99.DAT` | 4512 to 49184 |
| 7111 | `ROM/27/102.DAT` | 31984 |
| 7368–7623 (256 files) | `ROM/28/7.DAT` to `ROM/227/66.DAT` | 51520 to 99040 |
| 8392–8862 (471 files) | `ROM/29/20.DAT` to `ROM/241/113.DAT` | 1616 to 25456 |
| 8864–9020 (157 files) | `ROM/378/112.DAT` to `ROM/31/26.DAT` | 592 to 45216 |
| 9048–9415 (368 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 592 |
| 9438–9572 (135 files) | `ROM/31/81.DAT` to `ROM/386/99.DAT` | 1680 to 44144 |
| 9574 | `ROM/387/88.DAT` | 14368 |
| 10057–10058 (2 files) | `ROM/32/41.DAT` to `ROM/32/42.DAT` | 272784 to 280784 |
| 10061–10064 (4 files) | `ROM/32/45.DAT` to `ROM/123/15.DAT` | 111536 to 197056 |
| 10069–10083 (15 files) | `ROM/220/103.DAT` to `ROM/338/97.DAT` | 68480 to 566512 |
| 10085 | `ROM/335/36.DAT` | 383344 |
| 10256–10285 (30 files) | `ROM/32/63.DAT` to `ROM/200/78.DAT` | 30176 to 61776 |
| 10287 | `ROM/239/33.DAT` | 42864 |
| 10544–10799 (256 files) | `ROM/32/111.DAT` to `ROM/227/117.DAT` | 53120 to 122000 |
| 11568–12038 (471 files) | `ROM/33/124.DAT` to `ROM/241/118.DAT` | 1600 to 25456 |
| 12040–12196 (157 files) | `ROM/378/113.DAT` to `ROM/36/2.DAT` | 592 to 45216 |
| 12224–12591 (368 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 592 |
| 12614–12748 (135 files) | `ROM/36/57.DAT` to `ROM/386/101.DAT` | 1680 to 38928 |
| 12750 | `ROM/387/89.DAT` | 14368 |
| 13233–13234 (2 files) | `ROM/37/14.DAT` to `ROM/37/15.DAT` | 300352 to 348208 |
| 13237–13240 (4 files) | `ROM/37/18.DAT` to `ROM/123/24.DAT` | 123424 to 265248 |
| 13245–13259 (15 files) | `ROM/220/106.DAT` to `ROM/338/100.DAT` | 66240 to 578592 |
| 13261 | `ROM/335/39.DAT` | 400000 |
| 13432–13461 (30 files) | `ROM/37/36.DAT` to `ROM/137/47.DAT` | 30464 to 49616 |
| 13463 | `ROM/239/34.DAT` | 31984 |
| 13720–13975 (256 files) | `ROM/37/83.DAT` to `ROM/228/40.DAT` | 55312 to 123376 |
| 14744–15214 (471 files) | `ROM/38/92.DAT` to `ROM/241/123.DAT` | 1616 to 25456 |
| 15216–15372 (157 files) | `ROM/378/114.DAT` to `ROM/40/97.DAT` | 592 to 45216 |
| 15400–15767 (368 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 592 |
| 15790–15924 (135 files) | `ROM/41/24.DAT` to `ROM/386/103.DAT` | 1680 to 44464 |
| 15926 | `ROM/387/90.DAT` | 14368 |
| 16409–16410 (2 files) | `ROM/41/115.DAT` to `ROM/41/116.DAT` | 314640 to 348192 |
| 16413–16416 (4 files) | `ROM/41/119.DAT` to `ROM/123/33.DAT` | 123968 to 327840 |
| 16421–16435 (15 files) | `ROM/220/78.DAT` to `ROM/338/103.DAT` | 76800 to 590016 |
| 16437 | `ROM/335/42.DAT` | 444432 |
| 16608–16636 (29 files) | `ROM/42/9.DAT` to `ROM/42/21.DAT` | 31616 to 58544 |
| 16639 | `ROM/42/24.DAT` | 41824 |
| 16896–17151 (256 files) | `ROM/42/56.DAT` to `ROM/228/91.DAT` | 53216 to 97568 |
| 17920–18390 (471 files) | `ROM/43/65.DAT` to `ROM/242/0.DAT` | 1616 to 25456 |
| 18392–18548 (157 files) | `ROM/378/115.DAT` to `ROM/45/70.DAT` | 592 to 45216 |
| 18576–18943 (368 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 592 |
| 18966–19100 (135 files) | `ROM/45/125.DAT` to `ROM/386/105.DAT` | 1680 to 40688 |
| 19102 | `ROM/387/91.DAT` | 14368 |
| 19585–19586 (2 files) | `ROM/46/76.DAT` to `ROM/46/77.DAT` | 310016 to 314080 |
| 19589–19592 (4 files) | `ROM/46/80.DAT` to `ROM/123/42.DAT` | 124896 to 320688 |
| 19597–19611 (15 files) | `ROM/220/42.DAT` to `ROM/338/106.DAT` | 77424 to 576704 |
| 19613 | `ROM/335/45.DAT` | 419872 |
| 19784–19812 (29 files) | `ROM/46/98.DAT` to `ROM/46/110.DAT` | 39616 to 49472 |
| 19815 | `ROM/46/113.DAT` | 41488 |
| 20072–20327 (256 files) | `ROM/47/17.DAT` to `ROM/229/14.DAT` | 33984 to 82768 |
| 21096–21566 (471 files) | `ROM/48/26.DAT` to `ROM/242/5.DAT` | 1600 to 25456 |
| 21568–21724 (157 files) | `ROM/378/116.DAT` to `ROM/50/31.DAT` | 592 to 45216 |
| 21752–22119 (368 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 592 |
| 22142–22276 (135 files) | `ROM/50/87.DAT` to `ROM/386/107.DAT` | 1680 to 40304 |
| 22278 | `ROM/387/92.DAT` | 14368 |
| 22761–22762 (2 files) | `ROM/51/38.DAT` to `ROM/51/39.DAT` | 302544 to 319392 |
| 22765–22768 (4 files) | `ROM/51/42.DAT` to `ROM/123/51.DAT` | 103024 to 289776 |
| 22773–22787 (15 files) | `ROM/220/109.DAT` to `ROM/338/109.DAT` | 67776 to 561120 |
| 22789 | `ROM/335/48.DAT` | 406944 |
| 22952–22981 (30 files) | `ROM/51/55.DAT` to `ROM/51/68.DAT` | 39360 to 42032 |
| 22983 | `ROM/51/70.DAT` | 39360 |
| 22985–22986 (2 files) | `ROM/51/72.DAT` to `ROM/51/73.DAT` | 302544 to 370288 |
| 22989–22992 (4 files) | `ROM/51/76.DAT` to `ROM/123/60.DAT` | 103024 to 289776 |
| 22997–23011 (15 files) | `ROM/220/112.DAT` to `ROM/338/112.DAT` | 67776 to 561120 |
| 23013 | `ROM/335/51.DAT` | 406944 |
| 23184–23212 (29 files) | `ROM/51/94.DAT` to `ROM/51/106.DAT` | 32208 to 50272 |
| 23215 | `ROM/51/109.DAT` | 33424 |
| 23472–23727 (256 files) | `ROM/52/13.DAT` to `ROM/230/50.DAT` | 52944 to 103024 |
| 24496–24966 (471 files) | `ROM/53/22.DAT` to `ROM/242/10.DAT` | 1616 to 25456 |
| 24968–25124 (157 files) | `ROM/378/117.DAT` to `ROM/55/27.DAT` | 592 to 45216 |
| 25152–25519 (368 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 592 |
| 25542–25676 (135 files) | `ROM/55/82.DAT` to `ROM/386/109.DAT` | 1680 to 42032 |
| 25678 | `ROM/387/93.DAT` | 14368 |
| 26161–26162 (2 files) | `ROM/56/42.DAT` to `ROM/56/43.DAT` | 328720 to 336000 |
| 26165–26168 (4 files) | `ROM/56/46.DAT` to `ROM/123/69.DAT` | 131104 to 353168 |
| 26173–26187 (15 files) | `ROM/220/115.DAT` to `ROM/338/115.DAT` | 87376 to 599376 |
| 26189 | `ROM/335/54.DAT` | 512864 |
| 26360–26388 (29 files) | `ROM/56/64.DAT` to `ROM/56/76.DAT` | 28992 to 31232 |
| 26391 | `ROM/56/79.DAT` | 29472 |
| 26648–26903 (256 files) | `ROM/56/111.DAT` to `ROM/229/66.DAT` | 55552 to 98352 |
| 27672–28142 (471 files) | `ROM/57/120.DAT` to `ROM/242/15.DAT` | 1616 to 25456 |
| 28144–28300 (157 files) | `ROM/378/118.DAT` to `ROM/59/125.DAT` | 592 to 45216 |
| 28328–28695 (368 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 592 |
| 28718–28852 (135 files) | `ROM/60/52.DAT` to `ROM/386/111.DAT` | 1680 to 41040 |
| 28854 | `ROM/387/94.DAT` | 14368 |
| 29337–29338 (2 files) | `ROM/61/9.DAT` to `ROM/61/10.DAT` | 336240 to 346304 |
| 29341–29344 (4 files) | `ROM/61/13.DAT` to `ROM/123/78.DAT` | 132064 to 236848 |
| 29349–29363 (15 files) | `ROM/220/118.DAT` to `ROM/338/118.DAT` | 87984 to 593664 |
| 29365 | `ROM/335/57.DAT` | 523824 |
| 30717 | `ROM/123/93.DAT` | 13376 |
| 30721 | `ROM/123/95.DAT` | 12208 |
| 30727 | `ROM/123/101.DAT` | 58032 |
| 30731–30734 (4 files) | `ROM/123/104.DAT` to `ROM/123/107.DAT` | 28960 to 94096 |
| 30739 | `ROM/149/100.DAT` | 70176 |
| 30743–30744 (2 files) | `ROM/62/14.DAT` to `ROM/62/15.DAT` | 11872 to 20192 |
| 30748 | `ROM/62/19.DAT` | 10496 |
| 30750 | `ROM/62/21.DAT` | 12224 |
| 30752 | `ROM/62/23.DAT` | 6912 |
| 30754 | `ROM/62/25.DAT` | 5424 |
| 30760 | `ROM/130/56.DAT` | 26512 |
| 30769 | `ROM/62/40.DAT` | 22816 |
| 30772 | `ROM2/14/101.DAT` | 18480 |
| 30775–30783 (9 files) | `ROM/139/38.DAT` to `ROM2/19/108.DAT` | 9200 to 39616 |
| 30788–30790 (3 files) | `ROM/139/50.DAT` to `ROM/139/52.DAT` | 13760 to 24432 |
| 30798 | `ROM/62/69.DAT` | 30320 |
| 30812–30813 (2 files) | `ROM/139/62.DAT` to `ROM3/4/23.DAT` | 2480 to 19152 |
| 30817–30818 (2 files) | `ROM3/4/27.DAT` to `ROM3/4/28.DAT` | 6128 to 23968 |
| 30821–30824 (4 files) | `ROM3/4/31.DAT` to `ROM3/4/34.DAT` | 33200 to 47472 |
| 30828 | `ROM/139/66.DAT` | 62768 |
| 30833 | `ROM/139/71.DAT` | 33632 |
| 30843 | `ROM/62/91.DAT` | 32896 |
| 30847–30851 (5 files) | `ROM/62/95.DAT` to `ROM/139/72.DAT` | 13376 to 31808 |
| 30856–30861 (6 files) | `ROM3/4/35.DAT` to `ROM3/4/40.DAT` | 38384 to 57776 |
| 30864–30865 (2 files) | `ROM3/4/43.DAT` to `ROM3/8/41.DAT` | 19456 to 40320 |
| 30870–30871 (2 files) | `ROM3/8/46.DAT` to `ROM3/8/47.DAT` | 11552 to 19168 |
| 30875–30876 (2 files) | `ROM3/8/51.DAT` to `ROM3/8/52.DAT` | 27776 to 34048 |
| 30878 | `ROM3/8/54.DAT` | 34608 |
| 30880–30883 (4 files) | `ROM3/8/56.DAT` to `ROM3/8/59.DAT` | 25904 to 65088 |
| 30890 | `ROM/62/104.DAT` | 1632 |
| 30892 | `ROM/62/106.DAT` | 7168 |
| 30895 | `ROM/156/43.DAT` | 76240 |
| 30899–30900 (2 files) | `ROM/62/109.DAT` to `ROM/159/23.DAT` | 31424 to 74112 |
| 30902 | `ROM/159/25.DAT` | 72144 |
| 30904–30905 (2 files) | `ROM/62/110.DAT` to `ROM/62/111.DAT` | 4160 to 23600 |
| 30907 | `ROM/94/118.DAT` | 7616 |
| 30912–30914 (3 files) | `ROM/94/123.DAT` to `ROM/94/125.DAT` | 11936 to 33568 |
| 30920 | `ROM/95/3.DAT` | 43488 |
| 30926 | `ROM2/19/113.DAT` | 17584 |
| 30930 | `ROM2/19/117.DAT` | 6688 |
| 30934–30935 (2 files) | `ROM2/19/121.DAT` to `ROM2/19/122.DAT` | 19776 to 36032 |
| 30937–30938 (2 files) | `ROM2/19/124.DAT` to `ROM2/19/125.DAT` | 2192 to 38160 |
| 30947 | `ROM/100/3.DAT` | 17216 |
| 30954 | `ROM/100/10.DAT` | 35680 |
| 30958–30963 (6 files) | `ROM/160/5.DAT` to `ROM/160/30.DAT` | 46832 to 86288 |
| 30966–30967 (2 files) | `ROM/160/33.DAT` to `ROM/160/34.DAT` | 28368 to 40816 |
| 30969–30982 (14 files) | `ROM/160/36.DAT` to `ROM/168/73.DAT` | 3728 to 74432 |
| 30986 | `ROM/168/77.DAT` | 73296 |
| 30988–30989 (2 files) | `ROM/168/79.DAT` to `ROM/168/80.DAT` | 32016 to 35232 |
| 30991–30996 (6 files) | `ROM/168/82.DAT` to `ROM/171/90.DAT` | 57120 to 72272 |
| 30999 | `ROM/174/23.DAT` | 66288 |
| 31001 | `ROM/180/89.DAT` | 58832 |
| 31004–31025 (22 files) | `ROM/62/113.DAT` to `ROM4/4/107.DAT` | 93824 to 1294400 |
| 31736–31743 (8 files) | `ROM/67/116.DAT` to `ROM/67/123.DAT` | 7232 to 15440 |
| 32134 | `ROM/68/106.DAT` | 138032 |
| 32161 | `ROM/69/5.DAT` | 121840 |
| 32167–32169 (3 files) | `ROM/69/11.DAT` to `ROM/69/13.DAT` | 215792 to 273712 |
| 32175 | `ROM/69/19.DAT` | 52336 |
| 32194 | `ROM/69/38.DAT` | 199216 |
| 32203 | `ROM/69/47.DAT` | 295024 |
| 32211 | `ROM/69/55.DAT` | 383024 |
| 32221 | `ROM/69/65.DAT` | 234800 |
| 32223 | `ROM/69/67.DAT` | 171392 |
| 32244 | `ROM/69/88.DAT` | 216880 |
| 32246–32248 (3 files) | `ROM/69/90.DAT` to `ROM/69/92.DAT` | 40352 to 351312 |
| 32277 | `ROM/69/121.DAT` | 311136 |
| 32286 | `ROM/70/2.DAT` | 121904 |
| 32292–32293 (2 files) | `ROM/70/8.DAT` to `ROM/70/9.DAT` | 198640 to 286704 |
| 32304–32308 (5 files) | `ROM/70/20.DAT` to `ROM/70/24.DAT` | 80464 to 392912 |
| 32319 | `ROM/70/35.DAT` | 104560 |
| 32322 | `ROM/70/38.DAT` | 152128 |
| 32324 | `ROM/70/40.DAT` | 110768 |
| 32328–32329 (2 files) | `ROM/70/44.DAT` to `ROM/122/25.DAT` | 8096 to 282416 |
| 32331 | `ROM/122/27.DAT` | 207472 |
| 32334–32336 (3 files) | `ROM/10/9.DAT` to `ROM/12/2.DAT` | 16592 to 53088 |
| 32344 | `ROM/70/57.DAT` | 252416 |
| 32347–32348 (2 files) | `ROM/70/60.DAT` to `ROM/70/61.DAT` | 296656 to 345296 |
| 32351 | `ROM/70/64.DAT` | 294032 |
| 32353–32354 (2 files) | `ROM/70/66.DAT` to `ROM/70/67.DAT` | 265184 to 303408 |
| 32358 | `ROM/97/7.DAT` | 446032 |
| 32362–32363 (2 files) | `ROM/70/75.DAT` to `ROM/70/76.DAT` | 203760 to 213920 |
| 32406–32409 (4 files) | `ROM/70/119.DAT` to `ROM/70/122.DAT` | 162800 to 458800 |
| 32440–32441 (2 files) | `ROM/71/25.DAT` to `ROM/71/26.DAT` | 581008 to 595104 |
| 32454–32455 (2 files) | `ROM/71/39.DAT` to `ROM/71/40.DAT` | 256528 to 256576 |
| 32513 | `ROM/71/98.DAT` | 69040 |
| 32519 | `ROM/222/26.DAT` | 234496 |
| 32553 | `ROM/262/37.DAT` | 315712 |
| 32568 | `ROM3/4/98.DAT` | 353360 |
| 32713 | `ROM/72/68.DAT` | 190032 |
| 32721 | `ROM/72/76.DAT` | 436592 |
| 32731 | `ROM/72/86.DAT` | 417376 |
| 32735–32736 (2 files) | `ROM/72/90.DAT` to `ROM/72/91.DAT` | 153104 to 368288 |
| 32741 | `ROM/72/96.DAT` | 446960 |
| 32752–32754 (3 files) | `ROM/72/107.DAT` to `ROM/72/109.DAT` | 236128 to 496512 |
| 32759 | `ROM/72/114.DAT` | 225744 |
| 32781 | `ROM/73/8.DAT` | 429376 |
| 32922 | `ROM/74/21.DAT` | 9056 |
| 33015 | `ROM/74/109.DAT` | 125456 |
| 33123 | `ROM/75/89.DAT` | 91376 |
| 33126 | `ROM/75/92.DAT` | 31376 |
| 33228–33286 (59 files) | `ROM/76/30.DAT` to `ROM/269/93.DAT` | 120560 to 698288 |
| 33288–33331 (44 files) | `ROM/76/61.DAT` to `ROM/272/33.DAT` | 96224 to 651632 |
| 33333–33361 (29 files) | `ROM/76/83.DAT` to `ROM/268/60.DAT` | 105440 to 498112 |
| 33363–33391 (29 files) | `ROM/76/97.DAT` to `ROM/270/113.DAT` | 79712 to 441600 |
| 33393–33406 (14 files) | `ROM/100/47.DAT` to `ROM/268/61.DAT` | 108624 to 510848 |
| 33408–33480 (73 files) | `ROM/76/104.DAT` to `ROM/147/60.DAT` | 30448 to 859504 |
| 33996–34054 (59 files) | `ROM/78/36.DAT` to `ROM/269/99.DAT` | 125376 to 713520 |
| 34056–34099 (44 files) | `ROM/78/67.DAT` to `ROM/272/39.DAT` | 97024 to 654048 |
| 34101–34129 (29 files) | `ROM/78/89.DAT` to `ROM/268/75.DAT` | 109840 to 495376 |
| 34131–34159 (29 files) | `ROM/78/103.DAT` to `ROM/270/119.DAT` | 83520 to 445040 |
| 34161–34174 (14 files) | `ROM/101/76.DAT` to `ROM/268/76.DAT` | 111520 to 525360 |
| 34176–34184 (9 files) | `ROM/78/110.DAT` to `ROM/78/118.DAT` | 47616 to 213104 |
| 34186–34240 (55 files) | `ROM/76/113.DAT` to `ROM/168/33.DAT` | 30448 to 899168 |
| 34764–34822 (59 files) | `ROM/80/32.DAT` to `ROM/269/105.DAT` | 127520 to 730384 |
| 34824–34867 (44 files) | `ROM/80/63.DAT` to `ROM/272/45.DAT` | 97904 to 669296 |
| 34869–34897 (29 files) | `ROM/80/85.DAT` to `ROM/268/90.DAT` | 115872 to 498624 |
| 34899–34927 (29 files) | `ROM/80/99.DAT` to `ROM/270/125.DAT` | 80016 to 451024 |
| 34929–34942 (14 files) | `ROM/102/105.DAT` to `ROM/268/91.DAT` | 117392 to 550512 |
| 34944–35017 (74 files) | `ROM/80/106.DAT` to `ROM/165/90.DAT` | 30448 to 896976 |
| 35532–35590 (59 files) | `ROM/82/31.DAT` to `ROM/269/111.DAT` | 129632 to 705120 |
| 35592–35635 (44 files) | `ROM/82/62.DAT` to `ROM/272/51.DAT` | 98016 to 663280 |
| 35637–35665 (29 files) | `ROM/82/84.DAT` to `ROM/268/105.DAT` | 117088 to 510128 |
| 35667–35695 (29 files) | `ROM/82/98.DAT` to `ROM/271/3.DAT` | 84304 to 449104 |
| 35697–35710 (14 files) | `ROM/104/6.DAT` to `ROM/268/106.DAT` | 113472 to 534608 |
| 35712–35720 (9 files) | `ROM/82/105.DAT` to `ROM/82/113.DAT` | 47936 to 213424 |
| 35722–35776 (55 files) | `ROM/76/113.DAT` to `ROM/168/39.DAT` | 30448 to 874944 |
| 36300–36358 (59 files) | `ROM/84/27.DAT` to `ROM/269/117.DAT` | 104144 to 679376 |
| 36360–36403 (44 files) | `ROM/84/58.DAT` to `ROM/272/57.DAT` | 88560 to 643856 |
| 36405–36433 (29 files) | `ROM/84/80.DAT` to `ROM/268/120.DAT` | 84144 to 456720 |
| 36435–36463 (29 files) | `ROM/84/94.DAT` to `ROM/271/9.DAT` | 66032 to 434592 |
| 36465–36478 (14 files) | `ROM/105/35.DAT` to `ROM/268/121.DAT` | 85904 to 511936 |
| 36480–36552 (73 files) | `ROM/84/101.DAT` to `ROM/147/75.DAT` | 30448 to 853184 |
| 37068–37126 (59 files) | `ROM/86/23.DAT` to `ROM/269/123.DAT` | 121216 to 747648 |
| 37128–37171 (44 files) | `ROM/86/54.DAT` to `ROM/272/63.DAT` | 97088 to 657280 |
| 37173–37201 (29 files) | `ROM/86/76.DAT` to `ROM/269/7.DAT` | 115248 to 494800 |
| 37203–37231 (29 files) | `ROM/86/90.DAT` to `ROM/271/15.DAT` | 88944 to 452864 |
| 37233–37246 (14 files) | `ROM/106/64.DAT` to `ROM/269/8.DAT` | 104336 to 546176 |
| 37248–37320 (73 files) | `ROM/86/97.DAT` to `ROM/147/90.DAT` | 30448 to 908656 |
| 37836–37894 (59 files) | `ROM/88/19.DAT` to `ROM/270/1.DAT` | 128128 to 722752 |
| 37896–37939 (44 files) | `ROM/88/50.DAT` to `ROM/272/69.DAT` | 99616 to 656880 |
| 37941–37969 (29 files) | `ROM/88/72.DAT` to `ROM/269/22.DAT` | 105888 to 490000 |
| 37971–37999 (29 files) | `ROM/88/86.DAT` to `ROM/271/21.DAT` | 85024 to 448864 |
| 38001–38014 (14 files) | `ROM/107/93.DAT` to `ROM/269/23.DAT` | 107648 to 546720 |
| 38016–38088 (73 files) | `ROM/88/93.DAT` to `ROM/147/105.DAT` | 30448 to 888960 |
| 38605 | `ROM/143/47.DAT` | 132288 |
| 38701 | `ROM/143/50.DAT` | 141280 |
| 38797 | `ROM/143/53.DAT` | 197856 |
| 38893 | `ROM/143/56.DAT` | 153280 |
| 38989 | `ROM/143/59.DAT` | 200432 |
| 39085 | `ROM/143/62.DAT` | 169312 |
| 39181 | `ROM/143/65.DAT` | 141424 |
| 39275–39276 (2 files) | `ROM/90/56.DAT` to `ROM/211/25.DAT` | 244608 to 304320 |
| 39283–39290 (8 files) | `ROM/5/71.DAT` to `ROM/5/77.DAT` | 76816 to 219568 |
| 39307–39318 (12 files) | `ROM/90/58.DAT` to `ROM/90/69.DAT` | 108992 to 108992 |
| 39320–39350 (31 files) | `ROM/267/61.DAT` to `ROM/90/81.DAT` | 104992 to 116864 |
| 39352–39382 (31 files) | `ROM/267/62.DAT` to `ROM/90/93.DAT` | 104992 to 112864 |
| 39384–39414 (31 files) | `ROM/267/63.DAT` to `ROM/90/105.DAT` | 99360 to 113360 |
| 39416–39446 (31 files) | `ROM/267/64.DAT` to `ROM/90/117.DAT` | 67616 to 107232 |
| 39448–39478 (31 files) | `ROM/267/65.DAT` to `ROM/91/1.DAT` | 67616 to 104960 |
| 39480–39510 (31 files) | `ROM/267/66.DAT` to `ROM/91/13.DAT` | 88480 to 112832 |
| 39512–39530 (19 files) | `ROM/267/67.DAT` to `ROM/91/2.DAT` | 88480 to 96352 |
| 41199–41315 (117 files) | `ROM/31/26.DAT` to `ROM/109/29.DAT` | 592 to 40912 |
| 41343–41669 (327 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 23168 |
| 42479–42595 (117 files) | `ROM/36/2.DAT` to `ROM/110/76.DAT` | 592 to 40912 |
| 42623–42949 (327 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 23168 |
| 43759–43807 (49 files) | `ROM/40/97.DAT` to `ROM/122/73.DAT` | 592 to 16224 |
| 43809–43875 (67 files) | `ROM/130/59.DAT` to `ROM/111/123.DAT` | 592 to 40912 |
| 43903–44229 (327 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 592 to 23168 |
| 45039–45155 (117 files) | `ROM/45/70.DAT` to `ROM/113/30.DAT` | 592 to 40912 |
| 45183–45509 (327 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 23168 |
| 46319–46435 (117 files) | `ROM/50/31.DAT` to `ROM/114/71.DAT` | 592 to 40912 |
| 46463–46789 (327 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 23168 |
| 47599–47715 (117 files) | `ROM/55/27.DAT` to `ROM/115/118.DAT` | 592 to 40912 |
| 47743–48069 (327 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 23168 |
| 48879–48995 (117 files) | `ROM/59/125.DAT` to `ROM/117/31.DAT` | 592 to 40912 |
| 49023–49349 (327 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 23168 |
| 49391–49530 (140 files) | `ROM/118/21.DAT` to `ROM/118/101.DAT` | 16592 to 341904 |
| 49532–49576 (45 files) | `ROM/159/64.DAT` to `ROM/363/35.DAT` | 16576 to 526512 |
| 49675 | `ROM2/0/100.DAT` | 155120 |
| 49678 | `ROM2/0/103.DAT` | 634032 |
| 49703–49704 (2 files) | `ROM2/20/23.DAT` to `ROM2/20/24.DAT` | 122912 to 293488 |
| 49775 | `ROM3/8/100.DAT` | 329024 |
| 49797–49798 (2 files) | `ROM3/9/79.DAT` to `ROM3/9/80.DAT` | 340592 to 344784 |
| 49800 | `ROM/244/57.DAT` | 158192 |
| 49868 | `ROM/151/106.DAT` | 234864 |
| 49874 | `ROM/151/112.DAT` | 174192 |
| 49949 | `ROM/161/15.DAT` | 274064 |
| 49968–49969 (2 files) | `ROM/163/86.DAT` to `ROM/163/87.DAT` | 275072 to 367312 |
| 49971–49972 (2 files) | `ROM/163/89.DAT` to `ROM/164/83.DAT` | 232496 to 274688 |
| 49985–49986 (2 files) | `ROM/165/102.DAT` to `ROM/165/103.DAT` | 248544 to 374624 |
| 49993–49995 (3 files) | `ROM/168/100.DAT` to `ROM/168/102.DAT` | 234448 to 267280 |
| 49997 | `ROM/168/104.DAT` | 369728 |
| 50005 | `ROM/168/112.DAT` | 287648 |
| 50015 | `ROM/169/56.DAT` | 325952 |
| 50020–50021 (2 files) | `ROM/169/96.DAT` to `ROM/170/63.DAT` | 181200 to 359424 |
| 50034 | `ROM/170/76.DAT` | 398800 |
| 50036 | `ROM/170/78.DAT` | 387024 |
| 50040–50042 (3 files) | `ROM/171/17.DAT` to `ROM/171/19.DAT` | 159552 to 312960 |
| 50045–50048 (4 files) | `ROM/171/22.DAT` to `ROM/171/25.DAT` | 247984 to 355584 |
| 50052–50053 (2 files) | `ROM/171/29.DAT` to `ROM/171/30.DAT` | 230448 to 247088 |
| 50056–50057 (2 files) | `ROM/171/33.DAT` to `ROM/171/34.DAT` | 223552 to 302368 |
| 50059–50061 (3 files) | `ROM/173/49.DAT` to `ROM/173/51.DAT` | 206832 to 333744 |
| 50068 | `ROM/173/63.DAT` | 305472 |
| 50075 | `ROM/173/85.DAT` | 195200 |
| 50081 | `ROM/174/28.DAT` | 380640 |
| 50097–50098 (2 files) | `ROM/175/70.DAT` to `ROM/175/71.DAT` | 208896 to 211984 |
| 50102–50105 (4 files) | `ROM/175/75.DAT` to `ROM/175/78.DAT` | 124160 to 251024 |
| 50108 | `ROM/180/65.DAT` | 295584 |
| 50110 | `ROM/180/67.DAT` | 398944 |
| 50113 | `ROM/180/70.DAT` | 155824 |
| 50115 | `ROM/180/72.DAT` | 374224 |
| 50118 | `ROM/180/75.DAT` | 244896 |
| 50121–50122 (2 files) | `ROM/180/82.DAT` to `ROM/180/83.DAT` | 222688 to 400624 |
| 50124 | `ROM/180/85.DAT` | 354432 |
| 50128–50133 (6 files) | `ROM/180/92.DAT` to `ROM/180/97.DAT` | 184880 to 325792 |
| 50135–50136 (2 files) | `ROM/180/99.DAT` to `ROM/180/100.DAT` | 314624 to 338096 |
| 50145–50146 (2 files) | `ROM/181/28.DAT` to `ROM/181/29.DAT` | 199344 to 205824 |
| 50148–50151 (4 files) | `ROM/181/31.DAT` to `ROM/181/34.DAT` | 147776 to 393280 |
| 50153 | `ROM/181/36.DAT` | 204304 |
| 50160–50297 (138 files) | `ROM/159/42.DAT` to `ROM/122/104.DAT` | 16592 to 370640 |
| 50299–50310 (12 files) | `ROM/122/106.DAT` to `ROM/123/6.DAT` | 30192 to 253264 |
| 50316–50349 (34 files) | `ROM/128/12.DAT` to `ROM/128/45.DAT` | 30192 to 712816 |
| 50354 | `ROM/128/50.DAT` | 105216 |
| 50356–50384 (29 files) | `ROM/130/64.DAT` to `ROM/130/92.DAT` | 30192 to 184688 |
| 50387–50422 (36 files) | `ROM/135/103.DAT` to `ROM/142/65.DAT` | 30192 to 158880 |
| 50428–50429 (2 files) | `ROM/136/56.DAT` to `ROM/142/71.DAT` | 70000 to 70016 |
| 50436–50606 (171 files) | `ROM/136/57.DAT` to `ROM/249/115.DAT` | 5808 to 336208 |
| 50608–50640 (33 files) | `ROM/249/117.DAT` to `ROM/149/103.DAT` | 36080 to 289936 |
| 50645–50868 (224 files) | `ROM/151/31.DAT` to `ROM/160/47.DAT` | 30400 to 563200 |
| 50870–51011 (142 files) | `ROM/250/55.DAT` to `ROM/170/20.DAT` | 30752 to 377152 |
| 51014–51157 (144 files) | `ROM/172/63.DAT` to `ROM/262/125.DAT` | 47872 to 518944 |
| 51183–51200 (18 files) | `ROM/10/9.DAT` to `ROM/123/5.DAT` | 16592 to 496944 |
| 51204 | `ROM/123/116.DAT` | 187088 |
| 51206–51224 (19 files) | `ROM/128/52.DAT` to `ROM/128/70.DAT` | 44096 to 190096 |
| 51226–51231 (6 files) | `ROM/128/72.DAT` to `ROM/128/77.DAT` | 48432 to 72672 |
| 51233–51237 (5 files) | `ROM/130/94.DAT` to `ROM3/7/30.DAT` | 26560 to 317936 |
| 51241–51242 (2 files) | `ROM3/7/34.DAT` to `ROM3/7/35.DAT` | 92000 to 383600 |
| 51251–51261 (11 files) | `ROM3/7/48.DAT` to `ROM3/9/13.DAT` | 33104 to 601136 |
| 51265 | `ROM3/9/17.DAT` | 83648 |
| 51267–51268 (2 files) | `ROM3/9/19.DAT` to `ROM3/9/20.DAT` | 16560 to 94368 |
| 51271 | `ROM3/9/23.DAT` | 29584 |
| 51273 | `ROM3/9/25.DAT` | 138816 |
| 51278 | `ROM3/9/108.DAT` | 90240 |
| 51283–51284 (2 files) | `ROM3/9/125.DAT` to `ROM3/9/126.DAT` | 284832 to 297296 |
| 51289 | `ROM3/10/3.DAT` | 1808 |
| 51295 | `ROM3/10/9.DAT` | 79200 |
| 51307 | `ROM/155/20.DAT` | 330560 |
| 51311 | `ROM/155/24.DAT` | 51120 |
| 51334–51335 (2 files) | `ROM/156/115.DAT` to `ROM/156/116.DAT` | 264656 to 419520 |
| 51351–51358 (8 files) | `ROM/159/73.DAT` to `ROM/159/80.DAT` | 25744 to 145344 |
| 51371–51379 (9 files) | `ROM/160/19.DAT` to `ROM/160/22.DAT` | 52880 to 100384 |
| 51384–51394 (11 files) | `ROM4/6/49.DAT` to `ROM/161/18.DAT` | 46608 to 250864 |
| 51405 | `ROM/164/73.DAT` | 77120 |
| 51407 | `ROM/164/75.DAT` | 132752 |
| 51409–51415 (7 files) | `ROM/165/44.DAT` to `ROM/168/88.DAT` | 3248 to 158224 |
| 51417 | `ROM/168/90.DAT` | 98400 |
| 51419–51422 (4 files) | `ROM/169/38.DAT` to `ROM/169/41.DAT` | 26032 to 306720 |
| 51427–51429 (3 files) | `ROM/169/88.DAT` to `ROM/169/90.DAT` | 67232 to 200032 |
| 51431–51433 (3 files) | `ROM/169/105.DAT` to `ROM/173/42.DAT` | 21520 to 95168 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51503 | `ROM/184/108.DAT` | 153856 |
| 51555 | `ROM/222/82.DAT` | 144592 |
| 51802–51804 (3 files) | `ROM4/1/107.DAT` to `ROM4/1/109.DAT` | 225776 to 314080 |
| 51812 | `ROM4/1/117.DAT` | 456608 |
| 51828–51830 (3 files) | `ROM4/2/5.DAT` to `ROM4/2/7.DAT` | 255424 to 365024 |
| 51832–51836 (5 files) | `ROM4/2/9.DAT` to `ROM4/2/13.DAT` | 214208 to 665648 |
| 51838 | `ROM4/2/15.DAT` | 214064 |
| 51840–51841 (2 files) | `ROM4/2/17.DAT` to `ROM4/2/18.DAT` | 268496 to 402128 |
| 51845–51876 (32 files) | `ROM4/2/22.DAT` to `ROM4/2/53.DAT` | 7216 to 378976 |
| 51880–51881 (2 files) | `ROM4/2/57.DAT` to `ROM4/2/58.DAT` | 295408 to 367088 |
| 51884 | `ROM4/2/61.DAT` | 253440 |
| 51889 | `ROM/209/114.DAT` | 6432 |
| 51891–51897 (7 files) | `ROM4/2/68.DAT` to `ROM4/7/126.DAT` | 245680 to 1154656 |
| 51915 | `ROM4/8/16.DAT` | 1117264 |
| 51920 | `ROM4/8/21.DAT` | 1119072 |
| 51934–51938 (5 files) | `ROM4/8/35.DAT` to `ROM4/8/39.DAT` | 1039456 to 2013120 |
| 51954–51957 (4 files) | `ROM4/11/124.DAT` to `ROM4/11/127.DAT` | 315616 to 334944 |
| 51959–51962 (4 files) | `ROM4/12/1.DAT` to `ROM4/12/4.DAT` | 833056 to 2106864 |
| 51972–51974 (3 files) | `ROM4/12/14.DAT` to `ROM4/12/16.DAT` | 922128 to 1407728 |
| 51977–51986 (10 files) | `ROM4/12/19.DAT` to `ROM4/12/28.DAT` | 23632 to 692800 |
| 51999–52001 (3 files) | `ROM4/12/41.DAT` to `ROM4/12/43.DAT` | 866176 to 1153504 |
| 52014–52016 (3 files) | `ROM4/12/56.DAT` to `ROM/310/36.DAT` | 819968 to 1369072 |
| 52018–52026 (9 files) | `ROM/258/87.DAT` to `ROM/258/90.DAT` | 311920 to 1479744 |
| 52028–52033 (6 files) | `ROM/249/63.DAT` to `ROM/258/93.DAT` | 27232 to 1287344 |
| 52039–52043 (5 files) | `ROM/249/64.DAT` to `ROM/222/42.DAT` | 284768 to 561568 |
| 52045–52064 (20 files) | `ROM4/12/70.DAT` to `ROM4/12/86.DAT` | 325152 to 333200 |
| 52069–52071 (3 files) | `ROM4/12/91.DAT` to `ROM4/12/92.DAT` | 1210736 to 1628912 |
| 52073–52074 (2 files) | `ROM/258/95.DAT` to `ROM4/12/94.DAT` | 1191552 to 1210448 |
| 52076 | `ROM4/12/96.DAT` | 1580368 |
| 52082–52083 (2 files) | `ROM4/12/102.DAT` to `ROM/272/87.DAT` | 1153504 to 1193264 |
| 52085–52089 (5 files) | `ROM4/12/104.DAT` to `ROM/259/2.DAT` | 65936 to 1410848 |
| 52091–52092 (2 files) | `ROM/250/63.DAT` to `ROM/259/3.DAT` | 2052704 to 2055872 |
| 52094–52104 (11 files) | `ROM/310/37.DAT` to `ROM/286/76.DAT` | 476464 to 2275664 |
| 52106–52108 (3 files) | `ROM4/12/109.DAT` to `ROM4/12/110.DAT` | 328304 to 553296 |
| 52113–52120 (8 files) | `ROM4/12/115.DAT` to `ROM/258/105.DAT` | 202048 to 520128 |
| 52124–52126 (3 files) | `ROM/239/127.DAT` to `ROM4/12/119.DAT` | 93488 to 4095296 |
| 52129–52130 (2 files) | `ROM4/12/122.DAT` to `ROM4/12/123.DAT` | 122416 to 1454672 |
| 52134–52136 (3 files) | `ROM/258/106.DAT` to `ROM/224/52.DAT` | 92736 to 728944 |
| 52140–52141 (2 files) | `ROM/239/69.DAT` to `ROM/239/70.DAT` | 922784 to 923120 |
| 52158 | `ROM4/13/2.DAT` | 1069584 |
| 52160 | `ROM4/13/4.DAT` | 1733536 |
| 52162 | `ROM4/13/6.DAT` | 805936 |
| 52164–52165 (2 files) | `ROM4/13/8.DAT` to `ROM4/13/9.DAT` | 48128 to 48768 |
| 52191 | `ROM4/13/35.DAT` | 122896 |
| 52211–52235 (25 files) | `ROM/293/50.DAT` to `ROM/280/84.DAT` | 134880 to 1541600 |
| 52267–52271 (5 files) | `ROM/280/7.DAT` to `ROM/162/110.DAT` | 149888 to 1446096 |
| 52276 | `ROM/162/115.DAT` | 586368 |
| 52281 | `ROM/162/120.DAT` | 634208 |
| 52286 | `ROM/162/125.DAT` | 559312 |
| 52292 | `ROM/168/22.DAT` | 132784 |
| 52307–52308 (2 files) | `ROM/306/65.DAT` to `ROM/267/84.DAT` | 444512 to 444720 |
| 52310–52314 (5 files) | `ROM/288/71.DAT` to `ROM/286/84.DAT` | 369008 to 813696 |
| 52316–52317 (2 files) | `ROM/207/8.DAT` to `ROM5/5/93.DAT` | 754832 to 754832 |
| 52319–52425 (107 files) | `ROM/207/9.DAT` to `ROM5/6/103.DAT` | 118016 to 4330432 |
| 52431–52451 (21 files) | `ROM/262/110.DAT` to `ROM5/7/1.DAT` | 94864 to 1446048 |
| 52454 | `ROM5/7/4.DAT` | 666992 |
| 52457 | `ROM5/7/7.DAT` | 979552 |
| 52460 | `ROM5/7/10.DAT` | 1196496 |
| 52463 | `ROM5/7/13.DAT` | 890064 |
| 52466 | `ROM5/7/16.DAT` | 1172048 |
| 52469–52470 (2 files) | `ROM/239/72.DAT` to `ROM/240/110.DAT` | 75824 to 3171424 |
| 52472–52473 (2 files) | `ROM/259/81.DAT` to `ROM/286/97.DAT` | 741936 to 1091024 |
| 52475–52476 (2 files) | `ROM5/7/25.DAT` to `ROM5/7/26.DAT` | 717520 to 944272 |
| 52479 | `ROM5/7/29.DAT` | 568704 |
| 52482–52486 (5 files) | `ROM5/7/32.DAT` to `ROM5/7/36.DAT` | 557312 to 1621808 |
| 52490–52491 (2 files) | `ROM/280/31.DAT` to `ROM/284/14.DAT` | 884192 to 1219856 |
| 52496–52545 (50 files) | `ROM/286/110.DAT` to `ROM5/8/21.DAT` | 91344 to 2167264 |
| 52547–52548 (2 files) | `ROM5/8/23.DAT` to `ROM5/8/24.DAT` | 237808 to 275872 |
| 52551–52553 (3 files) | `ROM/191/1.DAT` to `ROM/191/3.DAT` | 391888 to 504656 |
| 52556–52557 (2 files) | `ROM/286/99.DAT` to `ROM5/8/33.DAT` | 333936 to 345296 |
| 52559–52560 (2 files) | `ROM5/8/35.DAT` to `ROM5/8/36.DAT` | 274816 to 281456 |
| 52562–52563 (2 files) | `ROM5/8/38.DAT` to `ROM5/8/39.DAT` | 270624 to 281920 |
| 52572–52573 (2 files) | `ROM5/8/48.DAT` to `ROM5/8/49.DAT` | 252608 to 293280 |
| 52575–52576 (2 files) | `ROM5/8/51.DAT` to `ROM5/8/52.DAT` | 486672 to 489968 |
| 52579–52581 (3 files) | `ROM5/8/55.DAT` to `ROM5/8/57.DAT` | 285568 to 297648 |
| 52583 | `ROM5/8/59.DAT` | 306464 |
| 52586–52588 (3 files) | `ROM5/8/62.DAT` to `ROM5/8/64.DAT` | 7200 to 7200 |
| 52590–52599 (10 files) | `ROM/222/16.DAT` to `ROM5/8/75.DAT` | 163504 to 371152 |
| 52601–52602 (2 files) | `ROM5/8/77.DAT` to `ROM5/8/78.DAT` | 345872 to 375872 |
| 52609–52617 (9 files) | `ROM5/8/85.DAT` to `ROM5/8/93.DAT` | 63728 to 189488 |
| 52622–52626 (5 files) | `ROM5/8/98.DAT` to `ROM/218/92.DAT` | 107296 to 287984 |
| 52630–52631 (2 files) | `ROM5/8/106.DAT` to `ROM5/8/107.DAT` | 85232 to 152736 |
| 52634 | `ROM5/8/110.DAT` | 122192 |
| 52636–52637 (2 files) | `ROM/224/94.DAT` to `ROM5/8/113.DAT` | 8320 to 42576 |
| 52643–52644 (2 files) | `ROM/188/70.DAT` to `ROM/4/127.DAT` | 245680 to 553952 |
| 52646–52651 (6 files) | `ROM6/0/12.DAT` to `ROM6/0/17.DAT` | 283936 to 700144 |
| 52657 | `ROM7/0/10.DAT` | 655280 |
| 52659–52665 (7 files) | `ROM7/0/12.DAT` to `ROM/4/127.DAT` | 190960 to 4032416 |
| 52667–52668 (2 files) | `ROM/172/68.DAT` to `ROM8/0/63.DAT` | 164416 to 177376 |
| 52671–52694 (24 files) | `ROM/241/86.DAT` to `ROM/258/124.DAT` | 128912 to 2167264 |
| 52696 | `ROM/239/65.DAT` | 276464 |
| 52698–52702 (5 files) | `ROM/241/94.DAT` to `ROM/259/36.DAT` | 27840 to 315920 |
| 52706 | `ROM/261/112.DAT` | 107264 |
| 52710 | `ROM/263/55.DAT` | 125760 |
| 52714 | `ROM/302/65.DAT` | 209168 |
| 52716 | `ROM/306/52.DAT` | 111024 |
| 52720–52721 (2 files) | `ROM/286/103.DAT` to `ROM/372/19.DAT` | 89152 to 89152 |
| 52726 | `ROM/309/4.DAT` | 139744 |
| 52732–52734 (3 files) | `ROM/309/6.DAT` to `ROM/313/66.DAT` | 139744 to 448736 |
| 52742 | `ROM/326/27.DAT` | 118048 |
| 52746 | `ROM/328/79.DAT` | 452352 |
| 52749 | `ROM/335/77.DAT` | 452464 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–52797 (3 files) | `ROM9/0/28.DAT` to `ROM9/0/30.DAT` | 844384 to 844384 |
| 52800–52802 (3 files) | `ROM9/0/33.DAT` to `ROM9/0/35.DAT` | 639568 to 640016 |
| 52805–52807 (3 files) | `ROM9/0/38.DAT` to `ROM9/0/40.DAT` | 1440608 to 1443760 |
| 52810–52812 (3 files) | `ROM9/0/43.DAT` to `ROM9/0/45.DAT` | 651696 to 651696 |
| 52815–52816 (2 files) | `ROM9/0/48.DAT` to `ROM9/0/49.DAT` | 1386864 to 1390304 |
| 52820–52821 (2 files) | `ROM9/0/53.DAT` to `ROM9/0/54.DAT` | 1396736 to 1408080 |
| 52825–52826 (2 files) | `ROM9/0/58.DAT` to `ROM9/0/59.DAT` | 564400 to 667552 |
| 52830–52833 (4 files) | `ROM9/0/63.DAT` to `ROM/364/117.DAT` | 610352 to 612656 |
| 52835–52836 (2 files) | `ROM9/0/68.DAT` to `ROM9/0/69.DAT` | 414048 to 414048 |
| 52840–52842 (3 files) | `ROM/310/40.DAT` to `ROM9/0/75.DAT` | 506464 to 506464 |
| 52845–52847 (3 files) | `ROM/324/52.DAT` to `ROM/364/118.DAT` | 1400352 to 1400352 |
| 52850–52852 (3 files) | `ROM9/0/83.DAT` to `ROM9/0/85.DAT` | 582400 to 582480 |
| 52855–52857 (3 files) | `ROM9/0/88.DAT` to `ROM9/0/90.DAT` | 731824 to 733040 |
| 52860–52862 (3 files) | `ROM9/7/77.DAT` to `ROM9/7/79.DAT` | 2216096 to 2220288 |
| 52865–52867 (3 files) | `ROM/326/110.DAT` to `ROM9/0/100.DAT` | 868128 to 868400 |
| 52870 | `ROM9/0/103.DAT` | 481648 |
| 52875–52877 (3 files) | `ROM/335/60.DAT` to `ROM/335/61.DAT` | 1387584 to 1388432 |
| 52880–52882 (3 files) | `ROM/375/88.DAT` to `ROM/375/90.DAT` | 1368288 to 1368288 |
| 52885 | `ROM/375/93.DAT` | 1637808 |
| 52890–52892 (3 files) | `ROM/310/112.DAT` to `ROM/364/119.DAT` | 989968 to 990464 |
| 52895–52897 (3 files) | `ROM/310/113.DAT` to `ROM/364/120.DAT` | 534864 to 534864 |
| 52900–52902 (3 files) | `ROM9/1/5.DAT` to `ROM9/1/7.DAT` | 731952 to 731968 |
| 52905–52906 (2 files) | `ROM/328/81.DAT` to `ROM/363/59.DAT` | 1247360 to 1247472 |
| 52910–52911 (2 files) | `ROM9/1/15.DAT` to `ROM9/1/16.DAT` | 1011664 to 1011664 |
| 52915–52917 (3 files) | `ROM9/1/20.DAT` to `ROM9/1/22.DAT` | 1835984 to 1836096 |
| 52920–52923 (4 files) | `ROM9/1/25.DAT` to `ROM9/1/28.DAT` | 42240 to 1123536 |
| 52925–52928 (4 files) | `ROM/335/62.DAT` to `ROM/335/64.DAT` | 1415440 to 1431568 |
| 52930–52931 (2 files) | `ROM9/1/35.DAT` to `ROM9/1/36.DAT` | 2184608 to 2184608 |
| 52957–52959 (3 files) | `ROM9/1/62.DAT` to `ROM9/1/64.DAT` | 499040 to 2129648 |
| 52961 | `ROM/310/114.DAT` | 393264 |
| 52965–52970 (6 files) | `ROM9/1/70.DAT` to `ROM9/1/75.DAT` | 1162208 to 1752912 |
| 52972–52975 (4 files) | `ROM9/1/77.DAT` to `ROM9/1/80.DAT` | 651152 to 2082064 |
| 52988–52989 (2 files) | `ROM9/1/93.DAT` to `ROM9/1/94.DAT` | 1162208 to 1380176 |
| 52997 | `ROM9/1/102.DAT` | 176864 |
| 52999 | `ROM9/1/104.DAT` | 462272 |
| 53002 | `ROM9/1/107.DAT` | 198384 |
| 53006 | `ROM9/1/111.DAT` | 291264 |
| 53008 | `ROM9/1/113.DAT` | 537136 |
| 53014–53018 (5 files) | `ROM9/1/119.DAT` to `ROM/311/35.DAT` | 300320 to 484240 |
| 53020 | `ROM/311/36.DAT` | 600592 |
| 53022–53023 (2 files) | `ROM/311/38.DAT` to `ROM9/2/0.DAT` | 231040 to 306816 |
| 53038 | `ROM9/2/15.DAT` | 486464 |
| 53040 | `ROM9/2/17.DAT` | 559840 |
| 53070–53072 (3 files) | `ROM9/2/47.DAT` to `ROM9/2/49.DAT` | 45200 to 170432 |
| 53075–53077 (3 files) | `ROM9/2/52.DAT` to `ROM9/2/54.DAT` | 116656 to 191728 |
| 53083 | `ROM9/2/60.DAT` | 132624 |
| 53089–53090 (2 files) | `ROM9/2/66.DAT` to `ROM9/2/67.DAT` | 7216 to 116448 |
| 53092 | `ROM9/2/69.DAT` | 10784 |
| 53099–53101 (3 files) | `ROM9/2/76.DAT` to `ROM9/2/78.DAT` | 16000 to 104816 |
| 53109–53110 (2 files) | `ROM9/2/86.DAT` to `ROM9/2/87.DAT` | 69088 to 71360 |
| 53118–53120 (3 files) | `ROM9/2/95.DAT` to `ROM9/2/97.DAT` | 122240 to 191936 |
| 53128 | `ROM9/2/105.DAT` | 136544 |
| 53133–53134 (2 files) | `ROM9/2/110.DAT` to `ROM9/2/111.DAT` | 70016 to 70016 |
| 53145–53161 (17 files) | `ROM/289/56.DAT` to `ROM/289/72.DAT` | 150144 to 1255984 |
| 53163 | `ROM/293/49.DAT` | 667552 |
| 53165–53169 (5 files) | `ROM/302/88.DAT` to `ROM/304/109.DAT` | 259392 to 452720 |
| 53171–53184 (14 files) | `ROM/306/51.DAT` to `ROM/311/1.DAT` | 263408 to 2167264 |
| 53201–53214 (14 files) | `ROM/313/33.DAT` to `ROM/328/82.DAT` | 141472 to 1300560 |
| 53217–53219 (3 files) | `ROM/328/85.DAT` to `ROM/328/87.DAT` | 526560 to 1219856 |
| 53223–53231 (9 files) | `ROM/335/80.DAT` to `ROM/337/36.DAT` | 551760 to 1679344 |
| 53233–53238 (6 files) | `ROM/343/16.DAT` to `ROM/345/111.DAT` | 251728 to 3687392 |
| 53240–53262 (23 files) | `ROM/349/10.DAT` to `ROM/375/110.DAT` | 109808 to 1088544 |
| 55295–55296 (2 files) | `ROM/169/11.DAT` to `ROM/372/29.DAT` | 135600 to 135600 |
| 55329–55330 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55363–55364 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55397–55398 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55431–55432 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 56585–56610 (26 files) | `ROM/16/41.DAT` to `ROM/372/36.DAT` | 8416 to 254864 |
| 56614 | `ROM/371/13.DAT` | 50272 |
| 56685 | `ROM/10/9.DAT` | 16592 |
| 56691 | `ROM/171/35.DAT` | 187072 |
| 56694 | `ROM/173/44.DAT` | 75040 |
| 56696 | `ROM/173/46.DAT` | 96320 |
| 56704 | `ROM/173/90.DAT` | 50912 |
| 56711–56720 (10 files) | `ROM/181/51.DAT` to `ROM/181/100.DAT` | 47472 to 139344 |
| 56724–56741 (18 files) | `ROM/183/56.DAT` to `ROM/184/14.DAT` | 16400 to 104336 |
| 56744–56745 (2 files) | `ROM/184/25.DAT` to `ROM/184/31.DAT` | 6096 to 211632 |
| 56751 | `ROM/184/50.DAT` | 72912 |
| 56763–56764 (2 files) | `ROM/186/39.DAT` to `ROM/186/40.DAT` | 192784 to 237072 |
| 56793–56795 (3 files) | `ROM/187/51.DAT` to `ROM/187/78.DAT` | 50688 to 72336 |
| 56797–56800 (4 files) | `ROM/187/96.DAT` to `ROM/187/99.DAT` | 44112 to 76896 |
| 56802–56804 (3 files) | `ROM/187/106.DAT` to `ROM/187/108.DAT` | 74768 to 74768 |
| 56806 | `ROM/187/110.DAT` | 2176 |
| 56816 | `ROM/188/31.DAT` | 239904 |
| 56831–56835 (5 files) | `ROM5/9/18.DAT` to `ROM/195/119.DAT` | 5952 to 78592 |
| 56839 | `ROM/196/106.DAT` | 6416 |
| 56842 | `ROM/197/68.DAT` | 432416 |
| 56845 | `ROM/197/71.DAT` | 333248 |
| 56876–56881 (6 files) | `ROM/211/9.DAT` to `ROM/211/14.DAT` | 75312 to 1349488 |
| 56885–56886 (2 files) | `ROM/211/21.DAT` to `ROM/211/26.DAT` | 24064 to 66336 |
| 56894 | `ROM/211/112.DAT` | 57392 |
| 56896–56897 (2 files) | `ROM/211/114.DAT` to `ROM/211/115.DAT` | 101200 to 150000 |
| 56908 | `ROM/212/26.DAT` | 42096 |
| 56911–56913 (3 files) | `ROM/212/47.DAT` to `ROM/212/49.DAT` | 60256 to 60272 |
| 56919–56920 (2 files) | `ROM/213/30.DAT` to `ROM/213/31.DAT` | 59952 to 212256 |
| 56934–56935 (2 files) | `ROM/214/18.DAT` to `ROM/214/19.DAT` | 160368 to 366912 |
| 56937 | `ROM/214/56.DAT` | 270096 |
| 56946–56955 (10 files) | `ROM/180/110.DAT` to `ROM/180/119.DAT` | 31168 to 67552 |
| 56957–56965 (9 files) | `ROM/180/121.DAT` to `ROM/181/1.DAT` | 30816 to 81424 |
| 56972–56978 (7 files) | `ROM/181/8.DAT` to `ROM/181/14.DAT` | 58368 to 88256 |
| 56982 | `ROM/181/18.DAT` | 40240 |
| 56984 | `ROM/185/35.DAT` | 63408 |
| 56989–56990 (2 files) | `ROM/186/67.DAT` to `ROM/186/68.DAT` | 38800 to 63008 |
| 56992–56995 (4 files) | `ROM/186/70.DAT` to `ROM/191/8.DAT` | 16640 to 61536 |
| 56997–56998 (2 files) | `ROM/191/10.DAT` to `ROM/191/11.DAT` | 58976 to 62816 |
| 57001 | `ROM/191/14.DAT` | 68816 |
| 57003–57014 (12 files) | `ROM/191/16.DAT` to `ROM/191/27.DAT` | 37808 to 85552 |
| 57018–57027 (10 files) | `ROM/191/31.DAT` to `ROM/191/40.DAT` | 26224 to 81824 |
| 57029–57031 (3 files) | `ROM/204/4.DAT` to `ROM/204/6.DAT` | 28592 to 62432 |
| 57035 | `ROM/204/10.DAT` | 15696 |
| 57040–57046 (7 files) | `ROM/213/35.DAT` to `ROM/213/41.DAT` | 9424 to 73760 |
| 57048 | `ROM/213/43.DAT` | 36432 |
| 57055–57058 (4 files) | `ROM/213/50.DAT` to `ROM/213/53.DAT` | 47104 to 60400 |
| 57060–57064 (5 files) | `ROM/213/55.DAT` to `ROM/213/59.DAT` | 14048 to 66896 |
| 57076 | `ROM/213/93.DAT` | 34240 |
| 57078 | `ROM/213/95.DAT` | 51408 |
| 57089 | `ROM/216/19.DAT` | 49360 |
| 57092–57096 (5 files) | `ROM/216/22.DAT` to `ROM/216/26.DAT` | 51536 to 69232 |
| 57100–57105 (6 files) | `ROM/216/36.DAT` to `ROM/216/41.DAT` | 29360 to 75696 |
| 57107–57110 (4 files) | `ROM/219/114.DAT` to `ROM/219/117.DAT` | 15136 to 19280 |
| 57113 | `ROM/219/120.DAT` | 34800 |
| 57116 | `ROM/219/123.DAT` | 19344 |
| 57121–57127 (7 files) | `ROM/220/0.DAT` to `ROM/220/93.DAT` | 19424 to 73536 |
| 57129 | `ROM/220/95.DAT` | 59968 |
| 57132–57134 (3 files) | `ROM/220/98.DAT` to `ROM/220/100.DAT` | 55712 to 76880 |
| 57136–57139 (4 files) | `ROM/220/102.DAT` to `ROM/222/46.DAT` | 58624 to 74704 |
| 57142 | `ROM/222/49.DAT` | 65472 |
| 57144 | `ROM/222/51.DAT` | 52496 |
| 57146–57149 (4 files) | `ROM/222/53.DAT` to `ROM/222/56.DAT` | 30624 to 66128 |
| 57152–57154 (3 files) | `ROM/222/59.DAT` to `ROM/222/61.DAT` | 36784 to 71312 |
| 57156 | `ROM/222/63.DAT` | 44448 |
| 57158–57159 (2 files) | `ROM/222/65.DAT` to `ROM/222/66.DAT` | 48016 to 67696 |
| 57161–57172 (12 files) | `ROM/222/68.DAT` to `ROM/222/79.DAT` | 48832 to 76544 |
| 57177 | `ROM/231/57.DAT` | 37024 |
| 57179–57181 (3 files) | `ROM/231/59.DAT` to `ROM/231/61.DAT` | 18384 to 35248 |
| 57185–57187 (3 files) | `ROM/240/112.DAT` to `ROM/240/114.DAT` | 49216 to 68688 |
| 57189 | `ROM/240/116.DAT` | 61456 |
| 57195 | `ROM/240/122.DAT` | 49936 |
| 57197–57199 (3 files) | `ROM/240/124.DAT` to `ROM/240/126.DAT` | 56528 to 75008 |
| 57201 | `ROM/241/0.DAT` | 30128 |
| 57204 | `ROM/241/3.DAT` | 28432 |
| 57210 | `ROM/241/9.DAT` | 14000 |
| 57215–57217 (3 files) | `ROM/261/115.DAT` to `ROM/261/117.DAT` | 34304 to 45904 |
| 57219 | `ROM/261/119.DAT` | 24176 |
| 57375 | `ROM/181/86.DAT` | 212848 |
| 57391 | `ROM/181/120.DAT` | 411376 |
| 57395 | `ROM/182/41.DAT` | 345424 |
| 57398 | `ROM/182/44.DAT` | 352848 |
| 57400–57401 (2 files) | `ROM/182/46.DAT` to `ROM/182/47.DAT` | 244048 to 279696 |
| 57403 | `ROM/182/49.DAT` | 177232 |
| 57408 | `ROM/182/54.DAT` | 216752 |
| 57414–57415 (2 files) | `ROM/182/60.DAT` to `ROM/182/61.DAT` | 40288 to 225968 |
| 57417 | `ROM/182/63.DAT` | 206272 |
| 57420–57422 (3 files) | `ROM/184/26.DAT` to `ROM/184/28.DAT` | 138976 to 302048 |
| 57425–57426 (2 files) | `ROM/184/33.DAT` to `ROM/184/34.DAT` | 198288 to 278976 |
| 57433 | `ROM/184/54.DAT` | 254992 |
| 57444–57448 (5 files) | `ROM/184/65.DAT` to `ROM/184/69.DAT` | 208240 to 383120 |
| 57450–57451 (2 files) | `ROM/184/114.DAT` to `ROM/184/115.DAT` | 291920 to 295632 |
| 57454–57455 (2 files) | `ROM/184/127.DAT` to `ROM/185/0.DAT` | 192864 to 299424 |
| 57461 | `ROM/185/15.DAT` | 248320 |
| 57470 | `ROM/185/27.DAT` | 91536 |
| 57472 | `ROM/185/40.DAT` | 247680 |
| 57474–57476 (3 files) | `ROM/185/42.DAT` to `ROM/185/44.DAT` | 124912 to 229968 |
| 57481 | `ROM/185/49.DAT` | 448320 |
| 57483 | `ROM/185/51.DAT` | 160112 |
| 57488 | `ROM/185/56.DAT` | 175216 |
| 57496 | `ROM/185/64.DAT` | 408464 |
| 57506–57507 (2 files) | `ROM/186/53.DAT` to `ROM/186/54.DAT` | 115552 to 300880 |
| 57516 | `ROM/186/63.DAT` | 337296 |
| 57523–57524 (2 files) | `ROM/186/84.DAT` to `ROM/186/85.DAT` | 158384 to 187440 |
| 57527 | `ROM/186/88.DAT` | 289680 |
| 57537–57538 (2 files) | `ROM/187/6.DAT` to `ROM/187/7.DAT` | 236928 to 273424 |
| 57554–57557 (4 files) | `ROM/187/52.DAT` to `ROM/187/55.DAT` | 166112 to 252032 |
| 57559 | `ROM/187/79.DAT` | 174224 |
| 57562 | `ROM/187/101.DAT` | 276304 |
| 57564–57567 (4 files) | `ROM/187/103.DAT` to `ROM/188/13.DAT` | 159600 to 332288 |
| 57573–57575 (3 files) | `ROM/188/24.DAT` to `ROM/188/26.DAT` | 238736 to 313856 |
| 57594–57595 (2 files) | `ROM/188/82.DAT` to `ROM/188/83.DAT` | 217744 to 390112 |
| 57597–57598 (2 files) | `ROM/188/85.DAT` to `ROM/188/86.DAT` | 242944 to 360832 |
| 57602–57603 (2 files) | `ROM/188/90.DAT` to `ROM/188/91.DAT` | 397808 to 445072 |
| 57605 | `ROM/188/93.DAT` | 169328 |
| 57607 | `ROM/188/95.DAT` | 108400 |
| 57609–57610 (2 files) | `ROM/188/97.DAT` to `ROM/188/98.DAT` | 229632 to 280624 |
| 57615–57618 (4 files) | `ROM/188/103.DAT` to `ROM/188/106.DAT` | 220288 to 372976 |
| 57620 | `ROM/188/108.DAT` | 130832 |
| 57623 | `ROM/188/111.DAT` | 163344 |
| 57626 | `ROM/188/114.DAT` | 351600 |
| 57629–57630 (2 files) | `ROM/188/117.DAT` to `ROM/188/118.DAT` | 203616 to 261120 |
| 57635 | `ROM/188/123.DAT` | 335904 |
| 57637–57639 (3 files) | `ROM/188/125.DAT` to `ROM/188/127.DAT` | 233776 to 334560 |
| 57641 | `ROM/189/1.DAT` | 280896 |
| 57643–57648 (6 files) | `ROM/189/3.DAT` to `ROM/189/8.DAT` | 241392 to 424128 |
| 57652 | `ROM/189/12.DAT` | 391648 |
| 57654 | `ROM/191/43.DAT` | 284288 |
| 57658–57659 (2 files) | `ROM/191/47.DAT` to `ROM/191/48.DAT` | 208336 to 250832 |
| 57663 | `ROM/191/52.DAT` | 250368 |
| 57667–57668 (2 files) | `ROM/195/127.DAT` to `ROM/196/0.DAT` | 257296 to 276224 |
| 57670–57672 (3 files) | `ROM/196/2.DAT` to `ROM/196/34.DAT` | 82112 to 716976 |
| 57674 | `ROM/196/36.DAT` | 251600 |
| 57679–57680 (2 files) | `ROM/196/41.DAT` to `ROM/196/42.DAT` | 208864 to 296480 |
| 57682–57683 (2 files) | `ROM/196/44.DAT` to `ROM/196/45.DAT` | 199552 to 264144 |
| 57691–57693 (3 files) | `ROM/196/54.DAT` to `ROM/196/56.DAT` | 251456 to 401232 |
| 57699–57701 (3 files) | `ROM/197/4.DAT` to `ROM/197/6.DAT` | 262832 to 480320 |
| 57703–57704 (2 files) | `ROM/197/8.DAT` to `ROM/197/9.DAT` | 285616 to 347840 |
| 57706–57707 (2 files) | `ROM/197/11.DAT` to `ROM/197/12.DAT` | 211232 to 275184 |
| 57712–57714 (3 files) | `ROM/197/17.DAT` to `ROM/197/19.DAT` | 144560 to 293600 |
| 57716–57720 (5 files) | `ROM/197/21.DAT` to `ROM/197/25.DAT` | 163408 to 551968 |
| 57736 | `ROM/197/41.DAT` | 329120 |
| 57739–57743 (5 files) | `ROM/197/44.DAT` to `ROM/197/48.DAT` | 221072 to 292720 |
| 57749–57753 (5 files) | `ROM/197/54.DAT` to `ROM/197/58.DAT` | 240000 to 362304 |
| 57755 | `ROM/197/60.DAT` | 330528 |
| 57758–57765 (8 files) | `ROM/197/63.DAT` to `ROM/197/83.DAT` | 183440 to 486384 |
| 57776–57778 (3 files) | `ROM/199/99.DAT` to `ROM/199/101.DAT` | 215664 to 379456 |
| 57781–57785 (5 files) | `ROM/199/104.DAT` to `ROM/199/108.DAT` | 170688 to 408224 |
| 57788–57792 (5 files) | `ROM/201/4.DAT` to `ROM/201/8.DAT` | 117568 to 401488 |
| 57798 | `ROM/201/80.DAT` | 227568 |
| 57803–57804 (2 files) | `ROM/201/85.DAT` to `ROM/201/86.DAT` | 54176 to 66448 |
| 57808–57809 (2 files) | `ROM/201/90.DAT` to `ROM/201/91.DAT` | 38208 to 72848 |
| 57815–57820 (6 files) | `ROM/201/97.DAT` to `ROM/201/102.DAT` | 210608 to 308528 |
| 57829–57831 (3 files) | `ROM/201/111.DAT` to `ROM/201/113.DAT` | 163296 to 332592 |
| 57836 | `ROM/201/118.DAT` | 234224 |
| 57838–57841 (4 files) | `ROM/201/120.DAT` to `ROM/201/123.DAT` | 191376 to 401120 |
| 57844 | `ROM/201/126.DAT` | 190000 |
| 57848–57850 (3 files) | `ROM/202/2.DAT` to `ROM/202/4.DAT` | 268704 to 416512 |
| 57852–57854 (3 files) | `ROM/202/6.DAT` to `ROM/202/8.DAT` | 238288 to 309328 |
| 57856 | `ROM/202/10.DAT` | 131296 |
| 57867 | `ROM/202/21.DAT` | 90368 |
| 57871 | `ROM/202/25.DAT` | 113504 |
| 57874–57877 (4 files) | `ROM/202/31.DAT` to `ROM/202/34.DAT` | 227136 to 565872 |
| 57879 | `ROM/202/36.DAT` | 123824 |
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
| 60938–60998 (61 files) | `ROM/238/60.DAT` to `ROM/243/114.DAT` | 43632 to 407568 |
| 61002–61138 (137 files) | `ROM/246/73.DAT` to `ROM/267/71.DAT` | 24608 to 829312 |
| 61140–61144 (5 files) | `ROM/267/59.DAT` to `ROM/267/96.DAT` | 55344 to 224384 |
| 61146–61238 (93 files) | `ROM/268/45.DAT` to `ROM/286/123.DAT` | 26704 to 724768 |
| 61242–61247 (6 files) | `ROM/189/44.DAT` to `ROM/189/49.DAT` | 139824 to 372960 |
| 61249 | `ROM/189/51.DAT` | 240368 |
| 61252–61257 (6 files) | `ROM/189/54.DAT` to `ROM/189/59.DAT` | 141744 to 376128 |
| 61259–61260 (2 files) | `ROM/189/61.DAT` to `ROM/189/62.DAT` | 292480 to 301152 |
| 61262–61267 (6 files) | `ROM/189/64.DAT` to `ROM/189/69.DAT` | 145808 to 385664 |
| 61269–61270 (2 files) | `ROM/189/71.DAT` to `ROM/189/72.DAT` | 83168 to 267056 |
| 61272–61277 (6 files) | `ROM/189/74.DAT` to `ROM/189/79.DAT` | 139664 to 373152 |
| 61280 | `ROM/189/82.DAT` | 70000 |
| 61282–61287 (6 files) | `ROM/189/84.DAT` to `ROM/189/89.DAT` | 127568 to 345648 |
| 61292–61298 (7 files) | `ROM/189/94.DAT` to `ROM/189/100.DAT` | 168592 to 450208 |
| 61300 | `ROM/189/102.DAT` | 422224 |
| 61302–61307 (6 files) | `ROM/189/104.DAT` to `ROM/189/109.DAT` | 160480 to 551600 |
| 61451–61458 (8 files) | `ROM/199/75.DAT` to `ROM/335/69.DAT` | 141744 to 348768 |
| 61499–61511 (13 files) | `ROM/199/78.DAT` to `ROM/326/81.DAT` | 54672 to 442144 |
| 61547–61555 (9 files) | `ROM/199/37.DAT` to `ROM/357/33.DAT` | 167152 to 253248 |
| 61595–61597 (3 files) | `ROM/202/39.DAT` to `ROM/204/33.DAT` | 154736 to 280368 |
| 61643–61647 (5 files) | `ROM/199/88.DAT` to `ROM/247/23.DAT` | 132272 to 281216 |
| 61649–61652 (4 files) | `ROM/298/53.DAT` to `ROM/357/34.DAT` | 218032 to 409344 |
| 61691–61696 (6 files) | `ROM/199/109.DAT` to `ROM/357/35.DAT` | 216800 to 453232 |
| 61739–61745 (7 files) | `ROM/199/79.DAT` to `ROM/357/36.DAT` | 126144 to 415968 |
| 61788 | `ROM/202/50.DAT` | 267936 |
| 61790–61805 (16 files) | `ROM/202/52.DAT` to `ROM/202/67.DAT` | 174448 to 392736 |
| 61817–61823 (7 files) | `ROM/202/79.DAT` to `ROM/202/85.DAT` | 160480 to 347808 |
| 61825–61838 (14 files) | `ROM/202/87.DAT` to `ROM/202/100.DAT` | 140000 to 556912 |
| 61857 | `ROM/202/119.DAT` | 266560 |
| 61859–61873 (15 files) | `ROM/202/121.DAT` to `ROM/203/7.DAT` | 129616 to 487008 |
| 61875–61884 (10 files) | `ROM/203/9.DAT` to `ROM/203/18.DAT` | 206832 to 522240 |
| 61886–61889 (4 files) | `ROM/203/20.DAT` to `ROM/203/23.DAT` | 121440 to 339408 |
| 61894 | `ROM/203/28.DAT` | 139616 |
| 61900 | `ROM/203/34.DAT` | 202928 |
| 61903 | `ROM/203/37.DAT` | 95104 |
| 61912–61915 (4 files) | `ROM/203/46.DAT` to `ROM/203/49.DAT` | 194208 to 423856 |
| 61920 | `ROM/203/54.DAT` | 307648 |
| 61922–61923 (2 files) | `ROM/203/56.DAT` to `ROM/203/57.DAT` | 286256 to 334672 |
| 61926–61928 (3 files) | `ROM/203/60.DAT` to `ROM/203/62.DAT` | 134352 to 261952 |
| 61931 | `ROM/203/65.DAT` | 338624 |
| 61933–61935 (3 files) | `ROM/203/67.DAT` to `ROM/203/69.DAT` | 214928 to 334592 |
| 61937–61940 (4 files) | `ROM/203/71.DAT` to `ROM/203/74.DAT` | 227104 to 293792 |
| 61953 | `ROM/204/51.DAT` | 216144 |
| 61955–61961 (7 files) | `ROM/204/53.DAT` to `ROM/204/59.DAT` | 210416 to 427648 |
| 61963 | `ROM/204/78.DAT` | 196704 |
| 61965 | `ROM/204/80.DAT` | 178608 |
| 61967–61968 (2 files) | `ROM/204/82.DAT` to `ROM/204/83.DAT` | 247152 to 250288 |
| 61970–61971 (2 files) | `ROM/209/116.DAT` to `ROM/209/117.DAT` | 348688 to 460368 |
| 61977–61979 (3 files) | `ROM/209/123.DAT` to `ROM/211/125.DAT` | 169136 to 268832 |
| 61981–61988 (8 files) | `ROM/211/127.DAT` to `ROM/212/6.DAT` | 127232 to 336240 |
| 61990–61992 (3 files) | `ROM/212/8.DAT` to `ROM/212/10.DAT` | 71872 to 319632 |
| 61994–61995 (2 files) | `ROM/212/12.DAT` to `ROM/212/13.DAT` | 173968 to 393296 |
| 61997 | `ROM/212/15.DAT` | 305504 |
| 61999–62007 (9 files) | `ROM/212/50.DAT` to `ROM/212/58.DAT` | 225024 to 377376 |
| 62019–62025 (7 files) | `ROM/212/70.DAT` to `ROM/212/76.DAT` | 158544 to 304160 |
| 62027–62032 (6 files) | `ROM/212/78.DAT` to `ROM/212/83.DAT` | 157712 to 247072 |
| 62036 | `ROM/212/87.DAT` | 276464 |
| 62039 | `ROM/212/90.DAT` | 320352 |
| 62041–62045 (5 files) | `ROM/212/92.DAT` to `ROM/212/96.DAT` | 149344 to 344608 |
| 62047–62050 (4 files) | `ROM/212/98.DAT` to `ROM/212/101.DAT` | 175824 to 410416 |
| 62052 | `ROM/212/103.DAT` | 201856 |
| 62054–62055 (2 files) | `ROM/212/105.DAT` to `ROM/212/106.DAT` | 222320 to 260000 |
| 62070–62071 (2 files) | `ROM/212/120.DAT` to `ROM/212/121.DAT` | 289616 to 340288 |
| 62073–62074 (2 files) | `ROM/212/123.DAT` to `ROM/212/124.DAT` | 205840 to 239296 |
| 62076 | `ROM/212/126.DAT` | 392032 |
| 62080 | `ROM/213/2.DAT` | 163312 |
| 62083–62090 (8 files) | `ROM/213/5.DAT` to `ROM/213/12.DAT` | 175472 to 362240 |
| 62092 | `ROM/213/14.DAT` | 258912 |
| 62095–62096 (2 files) | `ROM/213/17.DAT` to `ROM/213/18.DAT` | 167904 to 218128 |
| 62098–62103 (6 files) | `ROM/213/20.DAT` to `ROM/213/102.DAT` | 198000 to 350224 |
| 62107–62119 (13 files) | `ROM/213/106.DAT` to `ROM/214/3.DAT` | 184864 to 372976 |
| 62121–62124 (4 files) | `ROM/215/19.DAT` to `ROM/215/22.DAT` | 170000 to 366208 |
| 62127 | `ROM/215/25.DAT` | 282784 |
| 62129 | `ROM/215/27.DAT` | 131824 |
| 62131 | `ROM/215/29.DAT` | 165792 |
| 62134–62135 (2 files) | `ROM/215/32.DAT` to `ROM/215/33.DAT` | 89088 to 138048 |
| 62137–62138 (2 files) | `ROM/215/35.DAT` to `ROM/215/36.DAT` | 112688 to 341856 |
| 62140–62141 (2 files) | `ROM/215/38.DAT` to `ROM/215/39.DAT` | 197056 to 237344 |
| 62143–62145 (3 files) | `ROM/215/41.DAT` to `ROM/215/43.DAT` | 207776 to 321360 |
| 62147 | `ROM/215/45.DAT` | 254272 |
| 62149–62152 (4 files) | `ROM/215/47.DAT` to `ROM/215/49.DAT` | 125504 to 312416 |
| 62154–62157 (4 files) | `ROM/215/51.DAT` to `ROM/215/54.DAT` | 250528 to 255472 |
| 62162 | `ROM/215/59.DAT` | 224640 |
| 62169 | `ROM/215/66.DAT` | 254256 |
| 62181–62185 (5 files) | `ROM/215/78.DAT` to `ROM/215/82.DAT` | 150528 to 405904 |
| 62187–62190 (4 files) | `ROM/215/84.DAT` to `ROM/215/87.DAT` | 214944 to 291568 |
| 62193–62200 (8 files) | `ROM/215/90.DAT` to `ROM/215/97.DAT` | 182544 to 280992 |
| 62202–62206 (5 files) | `ROM/215/99.DAT` to `ROM/216/93.DAT` | 192832 to 488016 |
| 62208–62214 (7 files) | `ROM/216/95.DAT` to `ROM/216/101.DAT` | 163376 to 300432 |
| 62216 | `ROM/216/103.DAT` | 314320 |
| 62218–62221 (4 files) | `ROM/216/105.DAT` to `ROM/216/108.DAT` | 195296 to 240032 |
| 62223 | `ROM/216/110.DAT` | 297264 |
| 62225 | `ROM/216/112.DAT` | 379456 |
| 62229–62235 (7 files) | `ROM/216/116.DAT` to `ROM/216/122.DAT` | 77008 to 260384 |
| 62243–62245 (3 files) | `ROM/217/41.DAT` to `ROM/217/43.DAT` | 237840 to 373104 |
| 62247–62260 (14 files) | `ROM/217/45.DAT` to `ROM/218/40.DAT` | 166272 to 366304 |
| 62268 | `ROM/218/48.DAT` | 335488 |
| 62270–62271 (2 files) | `ROM/218/50.DAT` to `ROM/218/51.DAT` | 223296 to 330320 |
| 62276–62280 (5 files) | `ROM/218/56.DAT` to `ROM/218/60.DAT` | 189840 to 278128 |
| 62297 | `ROM/218/77.DAT` | 340272 |
| 62299–62303 (5 files) | `ROM/218/79.DAT` to `ROM/218/83.DAT` | 39040 to 279184 |
| 62308–62315 (8 files) | `ROM6/0/19.DAT` to `ROM6/0/26.DAT` | 221184 to 414768 |
| 62320–62324 (5 files) | `ROM6/0/31.DAT` to `ROM6/0/35.DAT` | 146864 to 369056 |
| 62327–62340 (14 files) | `ROM6/0/38.DAT` to `ROM6/0/41.DAT` | 41664 to 334560 |
| 62342–62346 (5 files) | `ROM6/0/43.DAT` to `ROM6/0/47.DAT` | 283424 to 348704 |
| 62348 | `ROM6/0/49.DAT` | 86960 |
| 62350 | `ROM6/0/51.DAT` | 113920 |
| 62354–62355 (2 files) | `ROM6/0/55.DAT` to `ROM6/0/56.DAT` | 103968 to 265312 |
| 62361–62362 (2 files) | `ROM6/0/62.DAT` to `ROM6/0/63.DAT` | 40208 to 333024 |
| 62364 | `ROM6/0/65.DAT` | 430304 |
| 62366 | `ROM6/0/67.DAT` | 153840 |
| 62371–62372 (2 files) | `ROM7/0/15.DAT` to `ROM7/0/16.DAT` | 88192 to 330640 |
| 62374 | `ROM7/0/18.DAT` | 60128 |
| 62377–62378 (2 files) | `ROM7/0/21.DAT` to `ROM7/0/22.DAT` | 125712 to 240720 |
| 62380–62384 (5 files) | `ROM7/0/24.DAT` to `ROM7/0/28.DAT` | 58272 to 309632 |
| 62386 | `ROM7/0/30.DAT` | 257520 |
| 62389–62399 (11 files) | `ROM7/0/33.DAT` to `ROM/220/56.DAT` | 161968 to 309664 |
| 62402–62408 (7 files) | `ROM/221/11.DAT` to `ROM/221/17.DAT` | 106368 to 362976 |
| 62410–62412 (3 files) | `ROM/221/19.DAT` to `ROM/221/21.DAT` | 128432 to 241072 |
| 62422 | `ROM/221/31.DAT` | 188368 |
| 62425–62433 (9 files) | `ROM/221/34.DAT` to `ROM/221/42.DAT` | 63440 to 375744 |
| 62438–62439 (2 files) | `ROM/221/68.DAT` to `ROM/221/69.DAT` | 201072 to 246496 |
| 62443–62454 (12 files) | `ROM/221/73.DAT` to `ROM/221/98.DAT` | 172144 to 363952 |
| 62457–62474 (18 files) | `ROM/221/107.DAT` to `ROM/221/124.DAT` | 177248 to 399344 |
| 62481–62484 (4 files) | `ROM/222/8.DAT` to `ROM/222/11.DAT` | 170112 to 441696 |
| 62486–62517 (32 files) | `ROM/222/28.DAT` to `ROM8/0/21.DAT` | 2032 to 432192 |
| 62519 | `ROM8/0/23.DAT` | 345840 |
| 62521–62522 (2 files) | `ROM/222/90.DAT` to `ROM/222/91.DAT` | 355856 to 368032 |
| 62525–62526 (2 files) | `ROM/222/94.DAT` to `ROM/222/95.DAT` | 301072 to 349952 |
| 62531–62534 (4 files) | `ROM/222/100.DAT` to `ROM/222/103.DAT` | 227728 to 432112 |
| 62538–62541 (4 files) | `ROM/222/107.DAT` to `ROM/222/110.DAT` | 232544 to 309600 |
| 62544–62551 (8 files) | `ROM/222/113.DAT` to `ROM/223/19.DAT` | 213248 to 307312 |
| 62553–62554 (2 files) | `ROM/223/21.DAT` to `ROM/223/22.DAT` | 225408 to 294496 |
| 62560–62563 (4 files) | `ROM/223/28.DAT` to `ROM/223/31.DAT` | 198832 to 423536 |
| 62565–62581 (17 files) | `ROM/223/33.DAT` to `ROM/224/0.DAT` | 107408 to 465344 |
| 62583–62590 (8 files) | `ROM/224/2.DAT` to `ROM/224/9.DAT` | 88496 to 373936 |
| 62594–62599 (6 files) | `ROM/224/13.DAT` to `ROM/224/18.DAT` | 212720 to 286768 |
| 62601–62611 (11 files) | `ROM8/0/47.DAT` to `ROM8/0/57.DAT` | 116512 to 330832 |
| 62616 | `ROM/224/84.DAT` | 109456 |
| 62626–62627 (2 files) | `ROM/224/96.DAT` to `ROM/224/97.DAT` | 109808 to 246368 |
| 62629–62639 (11 files) | `ROM/224/99.DAT` to `ROM/224/109.DAT` | 95840 to 298288 |
| 62646–62655 (10 files) | `ROM/224/122.DAT` to `ROM/225/3.DAT` | 82928 to 338992 |
| 62658–62666 (9 files) | `ROM/225/114.DAT` to `ROM/226/25.DAT` | 52880 to 428640 |
| 62668–62669 (2 files) | `ROM/226/27.DAT` to `ROM/226/28.DAT` | 96768 to 176336 |
| 62672–62681 (10 files) | `ROM/226/41.DAT` to `ROM/226/50.DAT` | 142256 to 326608 |
| 62688–62689 (2 files) | `ROM/226/58.DAT` to `ROM/226/59.DAT` | 272544 to 310640 |
| 62691 | `ROM/226/61.DAT` | 337344 |
| 62695–62696 (2 files) | `ROM/226/65.DAT` to `ROM/226/66.DAT` | 337968 to 630000 |
| 62702–62711 (10 files) | `ROM/226/72.DAT` to `ROM/226/81.DAT` | 156512 to 317728 |
| 62722–62725 (4 files) | `ROM/226/92.DAT` to `ROM/226/95.DAT` | 125504 to 304800 |
| 62727 | `ROM/226/97.DAT` | 347088 |
| 62729–62730 (2 files) | `ROM/226/99.DAT` to `ROM/226/100.DAT` | 119616 to 238912 |
| 62732–62741 (10 files) | `ROM/226/102.DAT` to `ROM/226/111.DAT` | 266592 to 550720 |
| 62747–62752 (6 files) | `ROM/230/106.DAT` to `ROM/230/111.DAT` | 191104 to 343136 |
| 62757–62786 (30 files) | `ROM/230/116.DAT` to `ROM/231/17.DAT` | 50528 to 522512 |
| 62812 | `ROM/226/31.DAT` | 197808 |
| 62870–62872 (3 files) | `ROM/245/45.DAT` to `ROM/245/47.DAT` | 83648 to 100912 |
| 62927 | `ROM/327/121.DAT` | 50320 |
| 62932–62933 (2 files) | `ROM/332/54.DAT` to `ROM/332/55.DAT` | 62656 to 208672 |
| 63387–63450 (64 files) | `ROM/229/100.DAT` to `ROM/28/8.DAT` | 54384 to 132416 |
| 63643–63770 (128 files) | `ROM/247/26.DAT` to `ROM/307/122.DAT` | 10304 to 75968 |
| 63835–63898 (64 files) | `ROM/229/110.DAT` to `ROM/32/112.DAT` | 53136 to 125344 |
| 64091–64218 (128 files) | `ROM/247/28.DAT` to `ROM/308/3.DAT` | 10304 to 75968 |
| 64283–64346 (64 files) | `ROM/229/120.DAT` to `ROM/37/84.DAT` | 54544 to 133792 |
| 64539–64666 (128 files) | `ROM/247/30.DAT` to `ROM/308/12.DAT` | 10304 to 75968 |
| 64731–64794 (64 files) | `ROM/230/2.DAT` to `ROM/42/57.DAT` | 53552 to 126656 |
| 64987–65114 (128 files) | `ROM/247/32.DAT` to `ROM/308/21.DAT` | 10304 to 75968 |
| 65179–65242 (64 files) | `ROM/230/12.DAT` to `ROM/307/54.DAT` | 35952 to 87104 |
| 65435–65562 (128 files) | `ROM/247/34.DAT` to `ROM/308/30.DAT` | 10304 to 75968 |
| 65627–65690 (64 files) | `ROM/230/83.DAT` to `ROM/52/14.DAT` | 53616 to 132448 |
| 65883–66010 (128 files) | `ROM/247/36.DAT` to `ROM/308/39.DAT` | 10304 to 75968 |
| 66075–66138 (64 files) | `ROM/230/22.DAT` to `ROM/56/112.DAT` | 57264 to 138464 |
| 66331–67355 (1025 files) | `ROM/247/38.DAT` to `ROM/10/9.DAT` | 592 to 75968 |
| 67357 | `ROM/214/60.DAT` | 129264 |
| 67364 | `ROM/215/17.DAT` | 60624 |
| 67374 | `ROM/215/126.DAT` | 80816 |
| 67381 | `ROM/217/27.DAT` | 61088 |
| 67392–67393 (2 files) | `ROM/217/64.DAT` to `ROM/217/65.DAT` | 27600 to 59200 |
| 67398 | `ROM/218/90.DAT` | 180688 |
| 67400–67402 (3 files) | `ROM/218/101.DAT` to `ROM/218/103.DAT` | 78800 to 101136 |
| 67406–67408 (3 files) | `ROM/218/121.DAT` to `ROM/218/123.DAT` | 89296 to 177440 |
| 67412 | `ROM/219/48.DAT` | 79216 |
| 67418 | `ROM/219/55.DAT` | 159584 |
| 67425 | `ROM/219/102.DAT` | 54368 |
| 67427 | `ROM/219/104.DAT` | 147776 |
| 67431 | `ROM/219/108.DAT` | 144000 |
| 67436–67437 (2 files) | `ROM6/0/91.DAT` to `ROM6/0/92.DAT` | 313648 to 319760 |
| 67446–67447 (2 files) | `ROM6/0/101.DAT` to `ROM6/0/102.DAT` | 19888 to 175920 |
| 67454 | `ROM/221/99.DAT` | 191904 |
| 67459 | `ROM/221/104.DAT` | 155600 |
| 67468–67469 (2 files) | `ROM/222/21.DAT` to `ROM/222/22.DAT` | 58384 to 158976 |
| 67471–67472 (2 files) | `ROM/222/25.DAT` to `ROM/222/32.DAT` | 154928 to 243520 |
| 67476–67479 (4 files) | `ROM/222/37.DAT` to `ROM7/0/43.DAT` | 68448 to 441024 |
| 67484–67485 (2 files) | `ROM7/0/48.DAT` to `ROM7/0/49.DAT` | 35136 to 109920 |
| 67487–67490 (4 files) | `ROM7/0/51.DAT` to `ROM7/0/54.DAT` | 70784 to 503664 |
| 67492–67494 (3 files) | `ROM7/0/56.DAT` to `ROM7/0/58.DAT` | 68528 to 318016 |
| 67496–67497 (2 files) | `ROM7/0/59.DAT` to `ROM7/0/60.DAT` | 166576 to 180416 |
| 67500 | `ROM/223/74.DAT` | 335568 |
| 67502–67503 (2 files) | `ROM/223/109.DAT` to `ROM/224/21.DAT` | 282016 to 1175568 |
| 67505 | `ROM/224/32.DAT` | 22704 |
| 67507–67510 (4 files) | `ROM/224/34.DAT` to `ROM/224/37.DAT` | 68416 to 97584 |
| 67512 | `ROM/224/54.DAT` | 159712 |
| 67519–67520 (2 files) | `ROM/224/68.DAT` to `ROM/224/69.DAT` | 215984 to 520032 |
| 67522–67523 (2 files) | `ROM/224/71.DAT` to `ROM/224/72.DAT` | 37392 to 264112 |
| 67525 | `ROM/224/74.DAT` | 66112 |
| 67529 | `ROM/224/78.DAT` | 95888 |
| 67531–67532 (2 files) | `ROM/224/80.DAT` to `ROM/224/81.DAT` | 242112 to 245984 |
| 67535–67537 (3 files) | `ROM8/0/24.DAT` to `ROM8/0/26.DAT` | 28304 to 333408 |
| 67542–67545 (4 files) | `ROM8/0/31.DAT` to `ROM8/0/34.DAT` | 127424 to 260448 |
| 67547–67557 (11 files) | `ROM8/0/36.DAT` to `ROM8/0/46.DAT` | 5952 to 519584 |
| 67561 | `ROM/225/123.DAT` | 100672 |
| 67565–67567 (3 files) | `ROM/225/127.DAT` to `ROM/226/38.DAT` | 79360 to 115248 |
| 67571–67573 (3 files) | `ROM/230/92.DAT` to `ROM/230/94.DAT` | 84272 to 393456 |
| 67578 | `ROM/231/50.DAT` | 22784 |
| 67580–67583 (4 files) | `ROM/231/52.DAT` to `ROM/231/66.DAT` | 14096 to 178080 |
| 67587–67588 (2 files) | `ROM/234/116.DAT` to `ROM/234/117.DAT` | 80160 to 107136 |
| 67593–67594 (2 files) | `ROM/234/122.DAT` to `ROM/234/123.DAT` | 67776 to 67808 |
| 67596 | `ROM/234/125.DAT` | 188672 |
| 67600 | `ROM/235/1.DAT` | 130672 |
| 67605 | `ROM/238/43.DAT` | 1118496 |
| 67607 | `ROM/238/45.DAT` | 212944 |
| 67609–67610 (2 files) | `ROM/239/36.DAT` to `ROM/239/63.DAT` | 22304 to 364640 |
| 69411–69424 (14 files) | `ROM/231/38.DAT` to `ROM/238/78.DAT` | 95504 to 637136 |
| 69430 | `ROM/239/23.DAT` | 82688 |
| 69432–69446 (15 files) | `ROM/239/25.DAT` to `ROM/239/79.DAT` | 73200 to 420736 |
| 69448–69455 (8 files) | `ROM/239/81.DAT` to `ROM/240/89.DAT` | 94416 to 711616 |
| 69460–69463 (4 files) | `ROM/240/94.DAT` to `ROM/240/97.DAT` | 210800 to 316064 |
| 69470–69473 (4 files) | `ROM/241/74.DAT` to `ROM/241/77.DAT` | 87056 to 302912 |
| 69480–69481 (2 files) | `ROM/246/77.DAT` to `ROM/246/78.DAT` | 125536 to 269424 |
| 69484–69487 (4 files) | `ROM/246/81.DAT` to `ROM/246/84.DAT` | 133904 to 248928 |
| 69494–69506 (13 files) | `ROM/246/91.DAT` to `ROM/247/49.DAT` | 53744 to 469776 |
| 69515 | `ROM/249/46.DAT` | 119968 |
| 69517–69538 (22 files) | `ROM/250/8.DAT` to `ROM/254/71.DAT` | 148208 to 492160 |
| 69540–69542 (3 files) | `ROM/334/8.DAT` to `ROM/334/10.DAT` | 164192 to 378256 |
| 69544–69554 (11 files) | `ROM/334/12.DAT` to `ROM/334/22.DAT` | 208704 to 439296 |
| 69556–69581 (26 files) | `ROM/334/24.DAT` to `ROM/334/49.DAT` | 199264 to 543648 |
| 69583–69584 (2 files) | `ROM/334/51.DAT` to `ROM/311/41.DAT` | 23728 to 273392 |
| 69586–69594 (9 files) | `ROM/334/53.DAT` to `ROM/334/61.DAT` | 10560 to 369456 |
| 69596–69597 (2 files) | `ROM/300/95.DAT` to `ROM/300/96.DAT` | 169584 to 384656 |
| 69600–69601 (2 files) | `ROM/293/26.DAT` to `ROM/293/27.DAT` | 289312 to 362064 |
| 69605–69659 (55 files) | `ROM/293/31.DAT` to `ROM/302/58.DAT` | 103056 to 521200 |
| 69661–69664 (4 files) | `ROM/302/60.DAT` to `ROM/302/63.DAT` | 3472 to 284576 |
| 69666–69675 (10 files) | `ROM/302/107.DAT` to `ROM/302/116.DAT` | 59456 to 310096 |
| 69677–69678 (2 files) | `ROM/302/123.DAT` to `ROM/302/124.DAT` | 290224 to 302928 |
| 69682–69697 (16 files) | `ROM/306/89.DAT` to `ROM/306/104.DAT` | 184336 to 411024 |
| 69699–69704 (6 files) | `ROM/306/106.DAT` to `ROM/306/111.DAT` | 240096 to 383760 |
| 69709–69742 (34 files) | `ROM/307/0.DAT` to `ROM/310/33.DAT` | 83984 to 780832 |
| 69744–69749 (6 files) | `ROM/311/5.DAT` to `ROM/311/10.DAT` | 322304 to 473248 |
| 69751 | `ROM/311/12.DAT` | 319008 |
| 69753–69756 (4 files) | `ROM/311/14.DAT` to `ROM/311/17.DAT` | 11216 to 388832 |
| 69758 | `ROM/311/19.DAT` | 8192 |
| 69761 | `ROM/311/22.DAT` | 502592 |
| 69763–69768 (6 files) | `ROM/311/24.DAT` to `ROM/311/29.DAT` | 153664 to 644544 |
| 69772–69773 (2 files) | `ROM/311/45.DAT` to `ROM/311/46.DAT` | 168208 to 170304 |
| 69789–69808 (20 files) | `ROM/311/77.DAT` to `ROM/311/96.DAT` | 184832 to 624736 |
| 69815–69829 (15 files) | `ROM/313/39.DAT` to `ROM/314/112.DAT` | 278112 to 598784 |
| 69831 | `ROM/314/114.DAT` | 302128 |
| 69833–69842 (10 files) | `ROM/314/116.DAT` to `ROM/314/126.DAT` | 274240 to 559968 |
| 69844–69853 (10 files) | `ROM/315/0.DAT` to `ROM/315/9.DAT` | 220528 to 392128 |
| 69855–69888 (34 files) | `ROM/315/14.DAT` to `ROM/315/125.DAT` | 162096 to 585904 |
| 69890 | `ROM/315/127.DAT` | 204480 |
| 69892–69895 (4 files) | `ROM/316/1.DAT` to `ROM/316/4.DAT` | 176704 to 514608 |
| 69897–69900 (4 files) | `ROM/316/6.DAT` to `ROM/316/9.DAT` | 318928 to 536160 |
| 69904–69913 (10 files) | `ROM/316/13.DAT` to `ROM/316/78.DAT` | 9728 to 499552 |
| 69918–69932 (15 files) | `ROM/318/0.DAT` to `ROM/318/29.DAT` | 253392 to 600176 |
| 69934–69935 (2 files) | `ROM/318/62.DAT` to `ROM/318/63.DAT` | 410800 to 413984 |
| 69937–69946 (10 files) | `ROM/318/65.DAT` to `ROM/318/74.DAT` | 281424 to 582384 |
| 69948–69967 (20 files) | `ROM/318/76.DAT` to `ROM/318/95.DAT` | 111824 to 480160 |
| 69972 | `ROM/320/35.DAT` | 667952 |
| 69974 | `ROM/320/37.DAT` | 40976 |
| 69977–69979 (3 files) | `ROM/320/40.DAT` to `ROM/320/42.DAT` | 240496 to 444656 |
| 69981–69983 (3 files) | `ROM/320/44.DAT` to `ROM/320/46.DAT` | 300208 to 588640 |
| 69985 | `ROM/320/48.DAT` | 22352 |
| 69987–69989 (3 files) | `ROM/320/50.DAT` to `ROM/320/52.DAT` | 254320 to 476816 |
| 69992–70005 (14 files) | `ROM/320/55.DAT` to `ROM/321/0.DAT` | 231840 to 472320 |
| 70007–70011 (5 files) | `ROM/321/2.DAT` to `ROM/321/6.DAT` | 229680 to 433008 |
| 70013–70018 (6 files) | `ROM/321/8.DAT` to `ROM/321/13.DAT` | 179728 to 573536 |
| 70020–70028 (9 files) | `ROM/321/15.DAT` to `ROM/321/23.DAT` | 146656 to 490832 |
| 70030–70036 (7 files) | `ROM/321/25.DAT` to `ROM/321/31.DAT` | 307792 to 439296 |
| 70038–70039 (2 files) | `ROM/321/33.DAT` to `ROM/321/34.DAT` | 375408 to 480448 |
| 70043–70045 (3 files) | `ROM/321/38.DAT` to `ROM/321/40.DAT` | 246416 to 407840 |
| 70047 | `ROM/321/42.DAT` | 300976 |
| 70051 | `ROM/321/77.DAT` | 342208 |
| 70054–70062 (9 files) | `ROM/321/80.DAT` to `ROM/321/123.DAT` | 231008 to 466096 |
| 70064–70076 (13 files) | `ROM/321/125.DAT` to `ROM/322/16.DAT` | 244544 to 452128 |
| 70079 | `ROM/322/25.DAT` | 400560 |
| 70083–70084 (2 files) | `ROM/322/29.DAT` to `ROM/322/30.DAT` | 315280 to 571520 |
| 70088–70094 (7 files) | `ROM/322/34.DAT` to `ROM/322/40.DAT` | 36848 to 337600 |
| 70096–70098 (3 files) | `ROM/322/42.DAT` to `ROM/322/44.DAT` | 233200 to 536176 |
| 70100–70101 (2 files) | `ROM/322/46.DAT` to `ROM/322/47.DAT` | 351232 to 499824 |
| 70103–70104 (2 files) | `ROM/322/49.DAT` to `ROM/322/50.DAT` | 297424 to 454384 |
| 70107–70121 (15 files) | `ROM/322/53.DAT` to `ROM/322/67.DAT` | 188896 to 638976 |
| 70123–70125 (3 files) | `ROM/322/69.DAT` to `ROM/322/71.DAT` | 127136 to 351824 |
| 70131–70133 (3 files) | `ROM/322/77.DAT` to `ROM/322/79.DAT` | 262832 to 404160 |
| 70135–70150 (16 files) | `ROM/322/81.DAT` to `ROM/322/96.DAT` | 155312 to 464432 |
| 70153–70156 (4 files) | `ROM/322/99.DAT` to `ROM/322/102.DAT` | 184976 to 471936 |
| 70163–70166 (4 files) | `ROM/323/16.DAT` to `ROM/323/19.DAT` | 275312 to 385568 |
| 70169–70170 (2 files) | `ROM/323/22.DAT` to `ROM/323/23.DAT` | 239264 to 381584 |
| 70172–70179 (8 files) | `ROM/323/25.DAT` to `ROM/323/32.DAT` | 195360 to 475408 |
| 70183–70186 (4 files) | `ROM/323/37.DAT` to `ROM/323/40.DAT` | 74464 to 574128 |
| 70188–70193 (6 files) | `ROM/323/42.DAT` to `ROM/326/58.DAT` | 153024 to 585472 |
| 70198–70208 (11 files) | `ROM/332/57.DAT` to `ROM/332/67.DAT` | 220176 to 634416 |
| 70210–70216 (7 files) | `ROM/332/69.DAT` to `ROM/332/75.DAT` | 349056 to 528784 |
| 70218–70223 (6 files) | `ROM/332/77.DAT` to `ROM/332/82.DAT` | 109488 to 430464 |
| 70227–70234 (8 files) | `ROM/332/86.DAT` to `ROM/332/93.DAT` | 207632 to 554880 |
| 70236–70260 (25 files) | `ROM/332/95.DAT` to `ROM/338/41.DAT` | 248368 to 647872 |
| 70262–70270 (9 files) | `ROM/338/79.DAT` to `ROM/338/87.DAT` | 201312 to 386544 |
| 70272–70278 (7 files) | `ROM/338/89.DAT` to `ROM/338/95.DAT` | 118256 to 347680 |
| 70284–70295 (12 files) | `ROM/341/50.DAT` to `ROM/341/61.DAT` | 261664 to 729696 |
| 70299 | `ROM/342/16.DAT` | 206352 |
| 70304–70309 (6 files) | `ROM/343/21.DAT` to `ROM/343/26.DAT` | 246272 to 456496 |
| 70314–70315 (2 files) | `ROM/346/0.DAT` to `ROM/346/1.DAT` | 327968 to 551744 |
| 70319–70321 (3 files) | `ROM/346/5.DAT` to `ROM/346/7.DAT` | 7504 to 455168 |
| 70324 | `ROM/349/15.DAT` | 326000 |
| 70435–70438 (4 files) | `ROM/10/9.DAT` to `ROM/239/84.DAT` | 16592 to 138224 |
| 70446 | `ROM/239/99.DAT` | 108720 |
| 70449–70450 (2 files) | `ROM/239/102.DAT` to `ROM/239/103.DAT` | 41808 to 245424 |
| 70452–70453 (2 files) | `ROM/239/105.DAT` to `ROM/239/106.DAT` | 223648 to 223904 |
| 70455 | `ROM/239/108.DAT` | 216688 |
| 70457 | `ROM/239/110.DAT` | 75760 |
| 70459–70462 (4 files) | `ROM/239/112.DAT` to `ROM/239/115.DAT` | 30512 to 101248 |
| 70464–70465 (2 files) | `ROM/239/117.DAT` to `ROM/239/118.DAT` | 99264 to 396400 |
| 70472–70473 (2 files) | `ROM/239/125.DAT` to `ROM/240/1.DAT` | 202224 to 217440 |
| 70475–70477 (3 files) | `ROM/246/123.DAT` to `ROM/250/4.DAT` | 19552 to 96768 |
| 70479 | `ROM/250/6.DAT` | 101600 |
| 70482 | `ROM/250/19.DAT` | 162768 |
| 70485–70489 (5 files) | `ROM/250/22.DAT` to `ROM/250/26.DAT` | 24256 to 179552 |
| 70492–70493 (2 files) | `ROM/250/29.DAT` to `ROM/250/30.DAT` | 68016 to 115888 |
| 70497–70498 (2 files) | `ROM/250/34.DAT` to `ROM/250/35.DAT` | 76336 to 330272 |
| 70500 | `ROM/250/37.DAT` | 125120 |
| 70503 | `ROM/250/40.DAT` | 170192 |
| 70506–70515 (10 files) | `ROM/250/43.DAT` to `ROM/250/52.DAT` | 40320 to 286608 |
| 70517–70526 (10 files) | `ROM/258/31.DAT` to `ROM/258/39.DAT` | 20464 to 631120 |
| 70529 | `ROM/258/55.DAT` | 59408 |
| 70533–70534 (2 files) | `ROM/262/17.DAT` to `ROM/262/18.DAT` | 57888 to 79456 |
| 70536–70537 (2 files) | `ROM/262/20.DAT` to `ROM/262/73.DAT` | 19184 to 44480 |
| 70541–70545 (5 files) | `ROM/262/77.DAT` to `ROM/262/81.DAT` | 39552 to 447680 |
| 70548 | `ROM/262/102.DAT` | 67552 |
| 70551 | `ROM/262/107.DAT` | 74464 |
| 70558–70563 (6 files) | `ROM/265/21.DAT` to `ROM/280/4.DAT` | 62672 to 390688 |
| 70570–70577 (8 files) | `ROM9/3/104.DAT` to `ROM/291/53.DAT` | 133200 to 444000 |
| 70581–70583 (3 files) | `ROM/302/12.DAT` to `ROM/302/24.DAT` | 46304 to 205920 |
| 70585–70590 (6 files) | `ROM/302/82.DAT` to `ROM/302/119.DAT` | 28720 to 156272 |
| 70593–70594 (2 files) | `ROM/304/94.DAT` to `ROM/304/95.DAT` | 6288 to 132160 |
| 70598–70601 (4 files) | `ROM/306/47.DAT` to `ROM/307/89.DAT` | 48496 to 259328 |
| 70606 | `ROM/307/95.DAT` | 110160 |
| 70609–70615 (7 files) | `ROM/310/119.DAT` to `ROM/311/62.DAT` | 28928 to 103888 |
| 70619 | `ROM/311/66.DAT` | 66560 |
| 70623–70624 (2 files) | `ROM/311/70.DAT` to `ROM/311/71.DAT` | 38944 to 68656 |
| 70626–70630 (5 files) | `ROM/312/7.DAT` to `ROM/312/9.DAT` | 61984 to 168880 |
| 70633–70634 (2 files) | `ROM/311/107.DAT` to `ROM/312/10.DAT` | 111504 to 141536 |
| 70637–70638 (2 files) | `ROM/312/13.DAT` to `ROM/315/47.DAT` | 19328 to 91408 |
| 70640–70644 (5 files) | `ROM/316/61.DAT` to `ROM/316/72.DAT` | 32720 to 260720 |
| 70650–70651 (2 files) | `ROM/316/89.DAT` to `ROM/316/90.DAT` | 54720 to 70368 |
| 70653–70654 (2 files) | `ROM/316/91.DAT` to `ROM/316/93.DAT` | 133840 to 159680 |
| 70656–70657 (2 files) | `ROM/316/95.DAT` to `ROM/316/117.DAT` | 77120 to 110592 |
| 70659–70661 (3 files) | `ROM/316/121.DAT` to `ROM/316/123.DAT` | 33760 to 143856 |
| 70663–70664 (2 files) | `ROM/316/125.DAT` to `ROM/316/126.DAT` | 37232 to 108896 |
| 70666 | `ROM/317/0.DAT` | 152320 |
| 70668–70669 (2 files) | `ROM/317/2.DAT` to `ROM/317/120.DAT` | 35520 to 272720 |
| 70674–70678 (5 files) | `ROM/320/62.DAT` to `ROM/320/66.DAT` | 6544 to 66880 |
| 70681–70687 (7 files) | `ROM/320/69.DAT` to `ROM/320/75.DAT` | 18848 to 208432 |
| 70689–70697 (9 files) | `ROM/320/77.DAT` to `ROM/320/24.DAT` | 16592 to 136288 |
| 70699–70701 (3 files) | `ROM/320/27.DAT` to `ROM/320/29.DAT` | 22416 to 255968 |
| 70708 | `ROM/322/109.DAT` | 609712 |
| 70710–70734 (25 files) | `ROM/322/111.DAT` to `ROM/323/10.DAT` | 13824 to 306032 |
| 70736–70745 (10 files) | `ROM/323/12.DAT` to `ROM/323/60.DAT` | 12144 to 437648 |
| 70749–70750 (2 files) | `ROM/323/7.DAT` to `ROM/323/76.DAT` | 80944 to 148224 |
| 70756–70757 (2 files) | `ROM/323/70.DAT` to `ROM/323/71.DAT` | 35888 to 311360 |
| 70761–70763 (3 files) | `ROM/323/75.DAT` to `ROM/323/77.DAT` | 107392 to 173840 |
| 70767–70772 (6 files) | `ROM/323/83.DAT` to `ROM/323/88.DAT` | 75008 to 291344 |
| 70775–70778 (4 files) | `ROM/324/44.DAT` to `ROM/324/47.DAT` | 174176 to 490320 |
| 70780 | `ROM/324/49.DAT` | 25456 |
| 70782–70788 (7 files) | `ROM/324/51.DAT` to `ROM/326/63.DAT` | 8880 to 239600 |
| 70791–70826 (36 files) | `ROM/333/11.DAT` to `ROM/335/89.DAT` | 18256 to 290640 |
| 70828–70831 (4 files) | `ROM/335/91.DAT` to `ROM/335/94.DAT` | 61760 to 269040 |
| 70833–70835 (3 files) | `ROM/337/69.DAT` to `ROM/337/70.DAT` | 93200 to 136560 |
| 70838–70851 (14 files) | `ROM/337/73.DAT` to `ROM/338/64.DAT` | 40368 to 346288 |
| 70853–70857 (5 files) | `ROM/338/67.DAT` to `ROM/338/96.DAT` | 58080 to 430688 |
| 70859–70860 (2 files) | `ROM/343/31.DAT` to `ROM/343/32.DAT` | 53200 to 53584 |
| 70863–70864 (2 files) | `ROM/348/122.DAT` to `ROM/348/123.DAT` | 21984 to 220240 |
| 70866–70872 (7 files) | `ROM/348/125.DAT` to `ROM/349/8.DAT` | 42224 to 162640 |
| 70874–70885 (12 files) | `ROM/349/13.DAT` to `ROM/349/83.DAT` | 62448 to 648336 |
| 70887–70921 (35 files) | `ROM/349/85.DAT` to `ROM/350/30.DAT` | 10208 to 433968 |
| 70924–70933 (10 files) | `ROM/350/33.DAT` to `ROM/350/42.DAT` | 12448 to 396912 |
| 70935–70937 (3 files) | `ROM/350/44.DAT` to `ROM/350/47.DAT` | 55936 to 325040 |
| 70939–70944 (6 files) | `ROM/350/49.DAT` to `ROM/350/54.DAT` | 37776 to 150112 |
| 70957 | `ROM/287/55.DAT` | 31632 |
| 70959–70960 (2 files) | `ROM/287/57.DAT` to `ROM/287/58.DAT` | 22304 to 36448 |
| 70963 | `ROM/287/61.DAT` | 30896 |
| 70965–70967 (3 files) | `ROM/287/63.DAT` to `ROM/287/85.DAT` | 31008 to 72112 |
| 70969–70971 (3 files) | `ROM/287/87.DAT` to `ROM/287/89.DAT` | 64208 to 66496 |
| 70974–70976 (3 files) | `ROM/287/92.DAT` to `ROM/287/94.DAT` | 55760 to 75968 |
| 70980–70981 (2 files) | `ROM/287/98.DAT` to `ROM/287/99.DAT` | 45856 to 68720 |
| 70993 | `ROM/287/111.DAT` | 31056 |
| 70995 | `ROM/287/113.DAT` | 20112 |
| 70998–70999 (2 files) | `ROM/287/116.DAT` to `ROM/287/117.DAT` | 13680 to 17088 |
| 71001–71004 (4 files) | `ROM/287/119.DAT` to `ROM/287/122.DAT` | 13984 to 63264 |
| 71006–71009 (4 files) | `ROM/287/124.DAT` to `ROM/302/27.DAT` | 16240 to 48608 |
| 71013–71015 (3 files) | `ROM/302/31.DAT` to `ROM/302/33.DAT` | 9456 to 18384 |
| 71019 | `ROM/302/37.DAT` | 16448 |
| 71021 | `ROM/302/39.DAT` | 7776 |
| 71023 | `ROM/302/41.DAT` | 20032 |
| 71028 | `ROM/313/44.DAT` | 43248 |
| 71034 | `ROM/313/50.DAT` | 6448 |
| 71040 | `ROM/313/56.DAT` | 12352 |
| 71045–71049 (5 files) | `ROM/313/61.DAT` to `ROM/317/79.DAT` | 11888 to 34432 |
| 71051 | `ROM/317/81.DAT` | 18432 |
| 71054 | `ROM/317/84.DAT` | 26512 |
| 71056 | `ROM/317/86.DAT` | 14096 |
| 71058–71060 (3 files) | `ROM/317/88.DAT` to `ROM/317/90.DAT` | 15200 to 18336 |
| 71072–71075 (4 files) | `ROM/317/102.DAT` to `ROM/317/105.DAT` | 22752 to 38912 |
| 71079–71081 (3 files) | `ROM/317/109.DAT` to `ROM/317/111.DAT` | 19424 to 32080 |
| 71086–71087 (2 files) | `ROM/318/10.DAT` to `ROM/318/11.DAT` | 62192 to 69776 |
| 71089–71092 (4 files) | `ROM/318/13.DAT` to `ROM/318/16.DAT` | 43040 to 56448 |
| 71094–71096 (3 files) | `ROM/318/18.DAT` to `ROM/325/125.DAT` | 13216 to 55328 |
| 71099–71100 (2 files) | `ROM/326/0.DAT` to `ROM/326/1.DAT` | 15504 to 19184 |
| 71108 | `ROM/326/9.DAT` | 63536 |
| 71115–71117 (3 files) | `ROM/326/16.DAT` to `ROM/326/18.DAT` | 36576 to 40688 |
| 71120 | `ROM/326/21.DAT` | 25776 |
| 71122 | `ROM/326/23.DAT` | 10176 |
| 71133 | `ROM/337/81.DAT` | 12688 |
| 71135 | `ROM/337/83.DAT` | 22192 |
| 71137–71138 (2 files) | `ROM/342/5.DAT` to `ROM/342/6.DAT` | 9504 to 19712 |
| 71143 | `ROM/342/11.DAT` | 14640 |
| 71146–71147 (2 files) | `ROM/352/37.DAT` to `ROM/352/38.DAT` | 16480 to 25392 |
| 71149–71153 (5 files) | `ROM/352/40.DAT` to `ROM/352/44.DAT` | 9984 to 23440 |
| 71155 | `ROM/352/46.DAT` | 26832 |
| 71157–71165 (9 files) | `ROM/352/48.DAT` to `ROM/352/56.DAT` | 10768 to 33280 |
| 71180–71182 (3 files) | `ROM/364/8.DAT` to `ROM/364/10.DAT` | 8528 to 44880 |
| 71184 | `ROM/364/12.DAT` | 20144 |
| 71187–71188 (2 files) | `ROM/364/15.DAT` to `ROM/364/16.DAT` | 26672 to 32736 |
| 71190 | `ROM/364/18.DAT` | 20608 |
| 71192–71196 (5 files) | `ROM/364/20.DAT` to `ROM/364/24.DAT` | 15200 to 35376 |
| 71198–71206 (9 files) | `ROM/364/26.DAT` to `ROM/364/77.DAT` | 13248 to 38496 |
| 71208–71214 (7 files) | `ROM/364/79.DAT` to `ROM/364/85.DAT` | 6848 to 31040 |
| 71216–71227 (12 files) | `ROM/364/87.DAT` to `ROM/370/43.DAT` | 7056 to 44800 |
| 71229 | `ROM/370/45.DAT` | 40064 |
| 71231–71236 (6 files) | `ROM/370/47.DAT` to `ROM/370/52.DAT` | 22960 to 49456 |
| 71238–71246 (9 files) | `ROM/370/54.DAT` to `ROM/370/62.DAT` | 18656 to 43632 |
| 71503–71682 (180 files) | `ROM/268/15.DAT` to `ROM/28/8.DAT` | 53104 to 163664 |
| 71690–71694 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71696–71707 (12 files) | `ROM/383/63.DAT` to `ROM/28/8.DAT` | 53424 to 59168 |
| 71710–71714 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71716–71758 (43 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 72527–72665 (139 files) | `ROM/29/24.DAT` to `ROM/349/24.DAT` | 10640 to 74000 |
| 72669–72686 (18 files) | `ROM/354/95.DAT` to `ROM/357/46.DAT` | 14080 to 30240 |
| 72688–72782 (95 files) | `ROM/353/4.DAT` to `ROM/369/81.DAT` | 10000 to 66640 |
| 73039–73218 (180 files) | `ROM/277/66.DAT` to `ROM/32/112.DAT` | 53120 to 160800 |
| 73226–73230 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73232–73243 (12 files) | `ROM/383/88.DAT` to `ROM/32/112.DAT` | 53136 to 60704 |
| 73246–73250 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73252–73294 (43 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 74063–74201 (139 files) | `ROM/34/0.DAT` to `ROM/349/26.DAT` | 10640 to 74000 |
| 74205–74222 (18 files) | `ROM/354/96.DAT` to `ROM/357/51.DAT` | 14080 to 30240 |
| 74224–74318 (95 files) | `ROM/353/5.DAT` to `ROM/369/91.DAT` | 10000 to 66640 |
| 74575–74754 (180 files) | `ROM/277/92.DAT` to `ROM/37/84.DAT` | 54544 to 165520 |
| 74762–74766 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74768–74779 (12 files) | `ROM/383/113.DAT` to `ROM/37/84.DAT` | 55312 to 62800 |
| 74782–74786 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74788–74830 (43 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 75599–75737 (139 files) | `ROM/38/96.DAT` to `ROM/349/28.DAT` | 10640 to 74000 |
| 75741–75758 (18 files) | `ROM/354/97.DAT` to `ROM/357/56.DAT` | 14080 to 30240 |
| 75760–75854 (95 files) | `ROM/353/6.DAT` to `ROM/369/101.DAT` | 10000 to 66640 |
| 76111–76290 (180 files) | `ROM/277/118.DAT` to `ROM/42/57.DAT` | 53216 to 163200 |
| 76298–76302 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76304–76315 (12 files) | `ROM/384/10.DAT` to `ROM/42/57.DAT` | 53552 to 61712 |
| 76318–76322 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76324–76366 (43 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 77135–77273 (139 files) | `ROM/43/69.DAT` to `ROM/349/30.DAT` | 10640 to 74000 |
| 77277–77294 (18 files) | `ROM/354/98.DAT` to `ROM/357/61.DAT` | 14080 to 30240 |
| 77296–77390 (95 files) | `ROM/353/7.DAT` to `ROM/369/111.DAT` | 10000 to 66640 |
| 77647–77826 (180 files) | `ROM/278/16.DAT` to `ROM/47/18.DAT` | 33984 to 130176 |
| 77834–77838 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77840–77851 (12 files) | `ROM/384/35.DAT` to `ROM/47/18.DAT` | 33984 to 42864 |
| 77854–77858 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77860–77902 (43 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 78671–78809 (139 files) | `ROM/48/30.DAT` to `ROM/349/32.DAT` | 10640 to 74000 |
| 78813–78830 (18 files) | `ROM/354/99.DAT` to `ROM/357/68.DAT` | 14080 to 30240 |
| 78832–78926 (95 files) | `ROM/353/8.DAT` to `ROM/369/121.DAT` | 10000 to 66640 |
| 79183–79362 (180 files) | `ROM/278/42.DAT` to `ROM/52/14.DAT` | 53584 to 166976 |
| 79370–79374 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79376–79387 (12 files) | `ROM/384/60.DAT` to `ROM/52/14.DAT` | 53616 to 60256 |
| 79390–79394 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79396–79438 (43 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 80207–80345 (139 files) | `ROM/53/26.DAT` to `ROM/349/34.DAT` | 10640 to 74000 |
| 80349–80366 (18 files) | `ROM/354/100.DAT` to `ROM/357/73.DAT` | 14080 to 30240 |
| 80368–80462 (95 files) | `ROM/353/9.DAT` to `ROM/370/3.DAT` | 10000 to 66640 |
| 80719–80898 (180 files) | `ROM/278/68.DAT` to `ROM/56/112.DAT` | 55616 to 174032 |
| 80906–80910 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80912–80923 (12 files) | `ROM/384/85.DAT` to `ROM/56/112.DAT` | 57264 to 63728 |
| 80926–80930 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80932–80974 (43 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 81743–81881 (139 files) | `ROM/57/124.DAT` to `ROM/349/36.DAT` | 10640 to 74000 |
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
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
| 86792–86980 (189 files) | `ROM/278/89.DAT` to `ROM/302/122.DAT` | 20224 to 544768 |
| 86982–87373 (392 files) | `ROM/303/2.DAT` to `ROM/387/5.DAT` | 16576 to 718864 |
| 87815 | `ROM9/0/1.DAT` | 543424 |
| 87825–87827 (3 files) | `ROM/293/99.DAT` to `ROM/293/101.DAT` | 314416 to 332208 |
| 87829–87831 (3 files) | `ROM/293/103.DAT` to `ROM/293/105.DAT` | 266032 to 426048 |
| 87833–87837 (5 files) | `ROM/293/107.DAT` to `ROM/293/111.DAT` | 285520 to 358816 |
| 87839–87847 (9 files) | `ROM/293/113.DAT` to `ROM/293/121.DAT` | 155504 to 426368 |
| 87849–87851 (3 files) | `ROM/293/123.DAT` to `ROM/293/125.DAT` | 293312 to 446064 |
| 87854–87857 (4 files) | `ROM/294/0.DAT` to `ROM/294/3.DAT` | 171968 to 347760 |
| 87859–87861 (3 files) | `ROM/294/5.DAT` to `ROM/294/7.DAT` | 311424 to 427312 |
| 87864–87867 (4 files) | `ROM/294/10.DAT` to `ROM/294/13.DAT` | 83920 to 311696 |
| 87869–87871 (3 files) | `ROM/294/15.DAT` to `ROM/294/17.DAT` | 258432 to 383216 |
| 87874–87877 (4 files) | `ROM/294/20.DAT` to `ROM/294/23.DAT` | 105520 to 394992 |
| 87879–87887 (9 files) | `ROM/294/25.DAT` to `ROM/294/33.DAT` | 106784 to 490400 |
| 87889–87891 (3 files) | `ROM/294/35.DAT` to `ROM/294/37.DAT` | 368640 to 510864 |
| 87894 | `ROM/294/40.DAT` | 83296 |
| 88035–88069 (35 files) | `ROM/295/53.DAT` to `ROM/295/80.DAT` | 233504 to 450704 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 98819–98850 (32 files) | `ROM/326/49.DAT` to `ROM/28/8.DAT` | 54384 to 101488 |
| 98979–99010 (32 files) | `ROM/326/50.DAT` to `ROM/32/112.DAT` | 53136 to 101792 |
| 99139–99170 (32 files) | `ROM/326/51.DAT` to `ROM/37/84.DAT` | 55312 to 103872 |
| 99299–99330 (32 files) | `ROM/326/52.DAT` to `ROM/42/57.DAT` | 53552 to 106608 |
| 99459–99490 (32 files) | `ROM/326/53.DAT` to `ROM/372/56.DAT` | 56752 to 97472 |
| 99619–99650 (32 files) | `ROM/326/55.DAT` to `ROM/52/14.DAT` | 53616 to 116112 |
| 99779–99810 (32 files) | `ROM/326/56.DAT` to `ROM/56/112.DAT` | 57264 to 113648 |
| 99908–99923 (16 files) | `ROM/309/21.DAT` to `ROM/309/36.DAT` | 585376 to 1373376 |
| 99925–99926 (2 files) | `ROM/309/38.DAT` to `ROM/309/39.DAT` | 851568 to 1003344 |
| 99928–99941 (14 files) | `ROM/309/41.DAT` to `ROM/309/54.DAT` | 251696 to 1227728 |
| 99943–99945 (3 files) | `ROM/309/56.DAT` to `ROM/309/58.DAT` | 495712 to 768160 |
| 99947–99961 (15 files) | `ROM/309/60.DAT` to `ROM/309/74.DAT` | 696160 to 1155440 |
| 99963–99976 (14 files) | `ROM/309/76.DAT` to `ROM/309/89.DAT` | 255440 to 1001008 |
| 99978–99985 (8 files) | `ROM/309/91.DAT` to `ROM/309/98.DAT` | 665936 to 1495248 |
| 99987–99988 (2 files) | `ROM/309/100.DAT` to `ROM/309/101.DAT` | 759408 to 777808 |
| 99990–99999 (10 files) | `ROM/309/103.DAT` to `ROM/309/112.DAT` | 622224 to 2131392 |
| 100001–100025 (25 files) | `ROM/309/114.DAT` to `ROM/310/10.DAT` | 309696 to 1795408 |
| 100027–100028 (2 files) | `ROM/310/12.DAT` to `ROM/310/13.DAT` | 906400 to 1125232 |
| 100040 | `ROM/341/105.DAT` | 300704 |
| 100042–100045 (4 files) | `ROM/341/107.DAT` to `ROM/341/110.DAT` | 231952 to 313920 |
| 100049–100050 (2 files) | `ROM/341/114.DAT` to `ROM/341/115.DAT` | 270368 to 298576 |
| 100053 | `ROM/341/118.DAT` | 347376 |
| 100060 | `ROM/365/24.DAT` | 364784 |
| 100063–100067 (5 files) | `ROM/376/6.DAT` to `ROM/364/66.DAT` | 143168 to 1177296 |
| 100073–100077 (5 files) | `ROM/369/24.DAT` to `ROM/369/7.DAT` | 339344 to 520048 |
| 100079–100081 (3 files) | `ROM/369/59.DAT` to `ROM/369/70.DAT` | 274656 to 520288 |
| 100083–100094 (12 files) | `ROM/370/89.DAT` to `ROM/371/116.DAT` | 143168 to 1460800 |
| 100096–100099 (4 files) | `ROM/375/103.DAT` to `ROM/380/3.DAT` | 294976 to 1187536 |
| 101803–101806 (4 files) | `ROM/352/27.DAT` to `ROM/352/115.DAT` | 420176 to 1106304 |
| 101809–101904 (96 files) | `ROM/352/118.DAT` to `ROM/384/107.DAT` | 40208 to 2489872 |
| 102239–102243 (5 files) | `ROM/339/41.DAT` to `ROM/339/45.DAT` | 246112 to 598672 |
| 102249–102253 (5 files) | `ROM/339/51.DAT` to `ROM/339/55.DAT` | 247648 to 576640 |
| 102259–102263 (5 files) | `ROM/339/61.DAT` to `ROM/339/65.DAT` | 264400 to 619360 |
| 102269–102273 (5 files) | `ROM/339/71.DAT` to `ROM/339/75.DAT` | 259488 to 598832 |
| 102279–102283 (5 files) | `ROM/339/81.DAT` to `ROM/339/85.DAT` | 228032 to 499520 |
| 102289–102293 (5 files) | `ROM/339/91.DAT` to `ROM/339/95.DAT` | 293344 to 664768 |
| 102299–102303 (5 files) | `ROM/339/101.DAT` to `ROM/339/105.DAT` | 347968 to 671040 |
| 102449–102455 (7 files) | `ROM/10/9.DAT` to `ROM/350/77.DAT` | 16592 to 295472 |
| 102458–102467 (10 files) | `ROM/350/76.DAT` to `ROM/350/86.DAT` | 14000 to 517008 |
| 102469–102487 (19 files) | `ROM/355/66.DAT` to `ROM/378/108.DAT` | 5232 to 758400 |
| 102705–102721 (17 files) | `ROM/351/100.DAT` to `ROM/354/91.DAT` | 99424 to 420448 |
| 102723–102727 (5 files) | `ROM/355/26.DAT` to `ROM/358/125.DAT` | 50240 to 483232 |
| 102729–102737 (9 files) | `ROM/361/61.DAT` to `ROM/372/17.DAT` | 99424 to 548352 |
| 102739–102743 (5 files) | `ROM/375/105.DAT` to `ROM/384/109.DAT` | 206624 to 483536 |
| 102768 | `ROM/351/104.DAT` | 222080 |
| 103026–103088 (63 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 103346–103408 (63 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 103666–103728 (63 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 103986–104048 (63 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 104306–104368 (63 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 104626–104688 (63 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 104946–105008 (63 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 105201–105248 (48 files) | `ROM/370/93.DAT` to `ROM/31/26.DAT` | 592 to 31328 |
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
| 109401–109407 (7 files) | `ROM/373/61.DAT` to `ROM/373/67.DAT` | 11904 to 41824 |
| 109409–109411 (3 files) | `ROM/373/69.DAT` to `ROM/373/71.DAT` | 8992 to 34208 |
| 109414–109415 (2 files) | `ROM/373/74.DAT` to `ROM/373/75.DAT` | 1328 to 11712 |
| 109431–109443 (13 files) | `ROM/373/91.DAT` to `ROM/373/103.DAT` | 4976 to 58720 |

</details>
<!-- xidats:generated:end files -->
