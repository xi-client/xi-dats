# Afterimage edge motion (chunk type 0x54)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1487 files under 1526 file IDs, from 2089 to 97285 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 27040 to 929104 bytes |
| **Chunks** | 4857 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds the two moving edges of an afterimage trail, such as a weapon streak.
Each sample gives one position on each edge.
[Timeline command 0x2C](Chunk_07.md) starts the trail and supplies its colors and playback rate.
The client resolves both sample tables when preparing the loaded resource.

## Layout

All integers are little-endian; floats are IEEE 754 binary32.
Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct TrailHeader {
    uint8_t sampleCount;      // +0x00
    uint8_t fps;              // +0x01
    uint8_t elementA;         // +0x02
    uint8_t elementB;         // +0x03
    float scale[3];          // +0x04
    uint8_t startFrame;       // +0x10
    uint8_t endFrame;         // +0x11
    uint8_t frameCount;       // +0x12
    uint8_t stored13;         // +0x13
    uint32_t edgeAOffset;     // +0x14
    uint32_t edgeBOffset;     // +0x18
    uint8_t mapped;           // +0x1C
    uint8_t stored1D[2];      // +0x1D
    uint8_t version;          // +0x1F
};
struct EdgeSample {
    int16_t x;               // +0x00
    int16_t y;               // +0x02
    int16_t z;               // +0x04
    uint16_t stored;         // +0x06
};
#pragma pack(pop)
```

Both offsets count bytes from the payload start.
Edge A starts at 32; edge B starts at `32 + 8 * sampleCount`.
Each table contains `sampleCount` samples; payload length is `32 + 16 * sampleCount`.
There are no gaps or trailing bytes.

## Fields

The numbers cover 4,857 chunks in 1,487 physical DAT files.
Their payloads contain 828,416 bytes.

### TrailHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `sampleCount` | `uint8_t` | Samples per edge. | `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `28`, `30`, `31`, `32`, `33`, `35`, `36`, `39`, `40`, `42`, `43`, `44`, `47`, `49`, `50`, `51`, `56`, `58`, `61`, `79`, `81`, `85`, `91`; samples. |
| 0x01 | `fps` | `uint8_t` | Sample timing divisor; 15, 30, 60 and 120 give sample periods of 2, 1, 0.5 and 0.25 frames at 60 fps, before playback-rate scaling. | `15`, `30`, `60`, `120`; divisor values. |
| 0x02 | `elementA` | `uint8_t` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 25 distinct values in the files. |
| 0x03 | `elementB` | `uint8_t` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 25 distinct values in the files. |
| 0x04 | `scale[0]` | `float` | X position scale. | `0.0078125`; world units per integer step. |
| 0x08 | `scale[1]` | `float` | Y position scale. | `0.0078125`; world units per integer step. |
| 0x0C | `scale[2]` | `float` | Z position scale. | `0.0078125`; world units per integer step. |
| 0x10 | `startFrame` | `uint8_t` | Start offset added to sample-index times sample period. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `27`, `28`, `31`, `33`, `34`, `40`, `41`, `42`, `45`, `46`, `49`, `52`, `54`, `55`; animation frames. |
| 0x11 | `endFrame` | `uint8_t` | PS2 KzAfb names this end_frame, the saved ending animation frame. Current playback derives its end from sample timing. | `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `28`, `29`, `30`, `31`, `32`, `33`, `34`, `35`, `36`, `38`, `39`, `40`, `41`, `43`, `44`, `45`, `46`, `47`, `48`, `49`, `50`, `54`, `55`, `58`, `59`, `61`, `62`, `63`, `69`, `71`, `73`, `85`, `88`; frames. |
| 0x12 | `frameCount` | `uint8_t` | Timing factor used to scale trail playback rate: `2 * frameCount / max(duration, 1)`, times the command base factor. | `9`, `10`, `11`, `12`, `13`, `14`, `15`, `17`, `21`, `22`, `25`, `27`, `29`, `30`, `31`, `32`, `33`, `34`, `35`, `36`, `38`, `39`, `40`, `41`, `42`, `44`, `45`, `47`, `49`, `50`, `51`, `52`, `54`, `55`, `59`, `60`, `62`, `63`, `65`, `67`, `68`, `70`, `71`, `73`, `74`, `75`, `76`, `77`, `80`, `82`, `84`, `85`, `89`, `90`, `96`, `105`, `120`; timing-factor units. |
| 0x13 | `stored13` | `uint8_t` | Padding, named pad or pad1 in PS2 KzAfb. Every stored byte is 0xCD. | `205`. |
| 0x14 | `edgeAOffset` | `uint32_t` | Start of first edge table, payload-relative. | `32`; bytes. |
| 0x18 | `edgeBOffset` | `uint32_t` | Start of second edge table, payload-relative; `32 + 8 * sampleCount`. | `64`, `72`, `80`, `88`, `96`, `104`, `112`, `120`, `128`, `136`, `144`, `152`, `160`, `168`, `184`, `192`, `200`, `208`, `216`, `224`, `232`, `240`, `248`, `256`, `272`, `280`, `288`, `296`, `312`, `320`, `344`, `352`, `368`, `376`, `384`, `408`, `424`, `432`, `440`, `480`, `496`, `520`, `664`, `680`, `712`, `760`; bytes. |
| 0x1C | `mapped` | `uint8_t` | Runtime offset-rebase latch; set to 1 after resolving both offsets. | `0`. |
| 0x1D | `stored1D[0]` | `uint8_t` | Padding, named pad or pad1 in PS2 KzAfb. Every stored byte is 0xCD. | `205`. |
| 0x1E | `stored1D[1]` | `uint8_t` | Padding, named pad or pad1 in PS2 KzAfb. Every stored byte is 0xCD. | `205`. |
| 0x1F | `version` | `uint8_t` | Version 0 selects the expected format. | 0 in all 4,857 chunks. |

**`elementA` values**

| Value | Meaning | Records |
|---|---|---|
| `29` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 1 |
| `64` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 199 |
| `65` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 249 |
| `66` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 17 |
| `68` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 56 |
| `69` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 591 |
| `70` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 111 |
| `71` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 280 |
| `72` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 80 |
| `73` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 16 |
| `74` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 36 |
| `75` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 637 |
| `76` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 59 |
| `77` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 463 |
| `78` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 56 |
| `80` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 57 |
| `81` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 308 |
| `82` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 128 |
| `83` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 487 |
| `84` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 26 |
| `85` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 486 |
| `86` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 124 |
| `87` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 291 |
| `88` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 75 |
| `92` | PS2 KzAfb names this eidno1, the first trail edge’s element identifier. | 24 |

**`elementB` values**

| Value | Meaning | Records |
|---|---|---|
| `32` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 1 |
| `64` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 1,474 |
| `65` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 199 |
| `66` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 3 |
| `67` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 17 |
| `69` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 56 |
| `70` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 280 |
| `71` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 111 |
| `72` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 16 |
| `73` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 80 |
| `75` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 36 |
| `76` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 11 |
| `77` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 59 |
| `78` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 452 |
| `79` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 56 |
| `80` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 308 |
| `81` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 57 |
| `82` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 487 |
| `83` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 128 |
| `84` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 486 |
| `85` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 26 |
| `86` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 291 |
| `87` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 124 |
| `89` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 75 |
| `93` | PS2 KzAfb names this eidno2, the second trail edge’s element identifier. | 24 |

**mapped**

| Value | Meaning | Records |
|---|---|---|
| `0` | Stored offsets; add the payload address once | 4,857 |
| `1` | Already mapped; do not add the payload address again | 0 |

The client treats every nonzero mapped byte like 1. No nonzero value occurs in the files.

### EdgeSample

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `x` | `int16_t` | Signed position component; multiply by matching header scale. | -504 to 819 integer steps; 948 distinct values; step 1. |
| 0x02 | `y` | `int16_t` | Signed position component; multiply by matching header scale. | -1019 to 177 integer steps; 681 distinct values; step 1. |
| 0x04 | `z` | `int16_t` | Signed position component; multiply by matching header scale. | -588 to 615 integer steps; 694 distinct values; step 1. |
| 0x06 | `stored` | `uint16_t` | Going by the values, a saved fourth vector component. Every value is 128; position decoding supplies W = 1 instead. | `128`. |

Edge B has the same layout and uses integer position steps. Its component values are X: -384 to 881; 836 distinct values; step 1; Y: -874 to 83; 611 distinct values; step 1; Z: -376 to 404; 571 distinct values; step 1.
Both tables contain 42,062 samples each. The stored word is 128 in both tables.
All scale floats are finite; no NaN or infinity occurs.

## Reading it

1. Read the 32-byte header.
2. Read both `sampleCount`-entry tables using their payload-relative byte offsets.
3. Decode each XYZ component as signed 16-bit and multiply by its axis scale.
4. Keep the stored bytes, including `0xCD` bytes and each sample word `0x0080`.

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

for b in chunks(sys.argv[1], 0x54):
    n = b[0]
    scale = struct.unpack_from('<3f', b, 4)
    a, c = struct.unpack_from('<II', b, 20)
    assert a == 32 and c == a + 8*n and len(b) == c + 8*n
    for edge, start in enumerate((a, c)):
        for i in range(n):
            xyz = struct.unpack_from('<3h', b, start + 8*i)
            print(edge, i, tuple(v*s for v, s in zip(xyz, scale)))
```

## Not known yet

PS2 KzAfb names elementA and elementB eidno1 and eidno2: the two trail-edge element identifiers. Current playback uses the already sampled edge positions.
Going by the values, sample word 128 is a saved fourth vector component; decoding rebuilds W as 1. PS2 KzAfb names the 0xCD header bytes padding.
PS2 KzAfb names the byte end_frame. It records the ending animation frame; current playback uses startFrame, sampleCount, and sample period instead.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the afterimage resource. |
| `0x10071EF0` | Copies the payload. |
| `0x10071B10` | Prepares the motion block. |
| `0x1001CFA0` | Rebases both payload-relative sample offsets and sets mapped. |
| `0x10071B20` | Disposes the prepared motion block. |
| `0x1001CFE0` | Restores offsets and clears mapped. |
| `0x1001D000` | Decodes edge A signed XYZ and writes W = 1. |
| `0x1001D050` | Decodes edge B signed XYZ and writes W = 1. |
| `0x1001BC80` | Advances the trail using fps, startFrame, sampleCount, and both sample tables. |
| `0x100580B0` | Resolves this resource for afterimage command 0x2C. |
| `0x1005E970` | Returns frameCount for the trail playback-rate calculation. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 2089–2090 (2 files) | `ROM/7/80.DAT` to `ROM/7/81.DAT` | 764816 to 769680 |
| 2099 | `ROM/97/75.DAT` | 929104 |
| 2609 | `ROM/159/83.DAT` | 908256 |
| 4223–4224 (2 files) | `ROM/136/70.DAT` to `ROM/136/71.DAT` | 99712 to 104144 |
| 4316 | `ROM/15/65.DAT` | 133728 |
| 33228–33241 (14 files) | `ROM/76/30.DAT` to `ROM/207/56.DAT` | 120560 to 387984 |
| 33250 | `ROM/100/20.DAT` | 145232 |
| 33255 | `ROM/242/67.DAT` | 233552 |
| 33258–33284 (27 files) | `ROM/76/46.DAT` to `ROM/244/58.DAT` | 127232 to 367712 |
| 33286 | `ROM/269/93.DAT` | 521760 |
| 33288–33301 (14 files) | `ROM/76/61.DAT` to `ROM/268/59.DAT` | 117840 to 651632 |
| 33303–33313 (11 files) | `ROM/76/68.DAT` to `ROM/139/78.DAT` | 96224 to 268480 |
| 33315–33331 (17 files) | `ROM/242/70.DAT` to `ROM/272/33.DAT` | 112240 to 478304 |
| 33333–33346 (14 files) | `ROM/76/83.DAT` to `ROM/316/18.DAT` | 105440 to 457232 |
| 33348–33361 (14 files) | `ROM/76/90.DAT` to `ROM/268/60.DAT` | 133936 to 498112 |
| 33363–33366 (4 files) | `ROM/76/97.DAT` to `ROM/76/100.DAT` | 95552 to 147712 |
| 33368–33369 (2 files) | `ROM/76/102.DAT` to `ROM/76/103.DAT` | 113104 to 133744 |
| 33371 | `ROM/100/37.DAT` | 203200 |
| 33374–33375 (2 files) | `ROM/207/64.DAT` to `ROM/207/65.DAT` | 239504 to 403200 |
| 33378–33387 (10 files) | `ROM/100/38.DAT` to `ROM/139/83.DAT` | 79712 to 339104 |
| 33389–33391 (3 files) | `ROM/242/73.DAT` to `ROM/270/113.DAT` | 269360 to 441600 |
| 33393–33406 (14 files) | `ROM/100/47.DAT` to `ROM/268/61.DAT` | 108624 to 510848 |
| 33457–33458 (2 files) | `ROM/244/61.DAT` to `ROM/244/62.DAT` | 173616 to 313584 |
| 33463–33466 (4 files) | `ROM/257/78.DAT` to `ROM/270/8.DAT` | 279632 to 859504 |
| 33996–34009 (14 files) | `ROM/78/36.DAT` to `ROM/207/101.DAT` | 125376 to 397152 |
| 34018 | `ROM/101/49.DAT` | 150880 |
| 34023 | `ROM/242/91.DAT` | 239200 |
| 34026–34052 (27 files) | `ROM/78/52.DAT` to `ROM/244/73.DAT` | 128464 to 372592 |
| 34054 | `ROM/269/99.DAT` | 542432 |
| 34056–34069 (14 files) | `ROM/78/67.DAT` to `ROM/268/74.DAT` | 117824 to 654048 |
| 34071–34081 (11 files) | `ROM/78/74.DAT` to `ROM/139/120.DAT` | 97024 to 276720 |
| 34083–34099 (17 files) | `ROM/242/94.DAT` to `ROM/272/39.DAT` | 115664 to 498032 |
| 34101–34114 (14 files) | `ROM/78/89.DAT` to `ROM/316/24.DAT` | 109840 to 473808 |
| 34116–34129 (14 files) | `ROM/78/96.DAT` to `ROM/268/75.DAT` | 135664 to 495376 |
| 34131–34137 (7 files) | `ROM/78/103.DAT` to `ROM/78/109.DAT` | 94976 to 167216 |
| 34139 | `ROM/101/66.DAT` | 206352 |
| 34142–34143 (2 files) | `ROM/207/109.DAT` to `ROM/207/110.DAT` | 245312 to 407008 |
| 34146–34155 (10 files) | `ROM/101/67.DAT` to `ROM/139/125.DAT` | 83520 to 348720 |
| 34157–34159 (3 files) | `ROM/242/97.DAT` to `ROM/270/119.DAT` | 269824 to 445040 |
| 34161–34174 (14 files) | `ROM/101/76.DAT` to `ROM/268/76.DAT` | 111520 to 525360 |
| 34225–34226 (2 files) | `ROM/244/76.DAT` to `ROM/244/77.DAT` | 176400 to 316736 |
| 34231–34234 (4 files) | `ROM/257/90.DAT` to `ROM/270/14.DAT` | 284656 to 899168 |
| 34489 | `ROM/268/83.DAT` | 27040 |
| 34764–34777 (14 files) | `ROM/80/32.DAT` to `ROM/208/18.DAT` | 127520 to 403728 |
| 34786 | `ROM/102/78.DAT` | 147456 |
| 34791 | `ROM/242/115.DAT` | 235776 |
| 34794–34820 (27 files) | `ROM/80/48.DAT` to `ROM/244/88.DAT` | 130016 to 374672 |
| 34822 | `ROM/269/105.DAT` | 532048 |
| 34824–34837 (14 files) | `ROM/80/63.DAT` to `ROM/268/89.DAT` | 112448 to 669296 |
| 34839–34849 (11 files) | `ROM/80/70.DAT` to `ROM/140/34.DAT` | 97904 to 280528 |
| 34851–34867 (17 files) | `ROM/242/118.DAT` to `ROM/272/45.DAT` | 110288 to 495904 |
| 34869–34882 (14 files) | `ROM/80/85.DAT` to `ROM/316/30.DAT` | 115872 to 473696 |
| 34884–34897 (14 files) | `ROM/80/92.DAT` to `ROM/268/90.DAT` | 134544 to 498624 |
| 34899–34905 (7 files) | `ROM/80/99.DAT` to `ROM/80/105.DAT` | 93952 to 165200 |
| 34907 | `ROM/102/95.DAT` | 221536 |
| 34910–34911 (2 files) | `ROM/208/26.DAT` to `ROM/208/27.DAT` | 254064 to 403744 |
| 34914–34923 (10 files) | `ROM/102/96.DAT` to `ROM/140/39.DAT` | 80016 to 341808 |
| 34925–34927 (3 files) | `ROM/242/121.DAT` to `ROM/270/125.DAT` | 269248 to 444704 |
| 34929–34942 (14 files) | `ROM/102/105.DAT` to `ROM/268/91.DAT` | 117392 to 550512 |
| 34993–34994 (2 files) | `ROM/244/91.DAT` to `ROM/244/92.DAT` | 177744 to 331920 |
| 34999–35002 (4 files) | `ROM/257/102.DAT` to `ROM/270/20.DAT` | 288400 to 896976 |
| 35532–35545 (14 files) | `ROM/82/31.DAT` to `ROM/208/63.DAT` | 129632 to 406000 |
| 35554 | `ROM/103/107.DAT` | 157888 |
| 35559 | `ROM/243/11.DAT` | 246208 |
| 35562–35588 (27 files) | `ROM/82/47.DAT` to `ROM/244/103.DAT` | 132336 to 378256 |
| 35590 | `ROM/269/111.DAT` | 551712 |
| 35592–35605 (14 files) | `ROM/82/62.DAT` to `ROM/268/104.DAT` | 120240 to 663280 |
| 35607–35617 (11 files) | `ROM/82/69.DAT` to `ROM/140/100.DAT` | 98016 to 281232 |
| 35619–35635 (17 files) | `ROM/243/14.DAT` to `ROM/272/51.DAT` | 118080 to 488000 |
| 35637–35650 (14 files) | `ROM/82/84.DAT` to `ROM/316/36.DAT` | 117088 to 479088 |
| 35652–35665 (14 files) | `ROM/82/91.DAT` to `ROM/268/105.DAT` | 136784 to 510128 |
| 35667–35673 (7 files) | `ROM/82/98.DAT` to `ROM/82/104.DAT` | 95920 to 172240 |
| 35675 | `ROM/103/124.DAT` | 210400 |
| 35678–35679 (2 files) | `ROM/208/71.DAT` to `ROM/208/72.DAT` | 260016 to 412896 |
| 35682–35691 (10 files) | `ROM/103/125.DAT` to `ROM/140/105.DAT` | 84304 to 357328 |
| 35693–35695 (3 files) | `ROM/243/17.DAT` to `ROM/271/3.DAT` | 274800 to 449104 |
| 35697–35710 (14 files) | `ROM/104/6.DAT` to `ROM/268/106.DAT` | 113472 to 534608 |
| 35761–35762 (2 files) | `ROM/244/106.DAT` to `ROM/244/107.DAT` | 180096 to 322224 |
| 35767–35770 (4 files) | `ROM/257/114.DAT` to `ROM/270/26.DAT` | 289616 to 874944 |
| 36025 | `ROM/268/113.DAT` | 28976 |
| 36300–36313 (14 files) | `ROM/84/27.DAT` to `ROM/208/108.DAT` | 104144 to 346560 |
| 36322 | `ROM/105/8.DAT` | 144432 |
| 36327 | `ROM/243/35.DAT` | 232752 |
| 36330–36356 (27 files) | `ROM/84/43.DAT` to `ROM/244/118.DAT` | 110464 to 351296 |
| 36358 | `ROM/269/117.DAT` | 508416 |
| 36360–36373 (14 files) | `ROM/84/58.DAT` to `ROM/268/119.DAT` | 91200 to 643856 |
| 36375–36385 (11 files) | `ROM/84/65.DAT` to `ROM/141/14.DAT` | 91776 to 237824 |
| 36387–36403 (17 files) | `ROM/243/38.DAT` to `ROM/272/57.DAT` | 88560 to 459552 |
| 36405–36418 (14 files) | `ROM/84/80.DAT` to `ROM/316/42.DAT` | 84144 to 456720 |
| 36420–36433 (14 files) | `ROM/84/87.DAT` to `ROM/268/120.DAT` | 106176 to 427728 |
| 36435–36441 (7 files) | `ROM/84/94.DAT` to `ROM/84/100.DAT` | 75152 to 142752 |
| 36443 | `ROM/105/25.DAT` | 201664 |
| 36446–36447 (2 files) | `ROM/208/116.DAT` to `ROM/208/117.DAT` | 225904 to 360128 |
| 36450–36459 (10 files) | `ROM/105/26.DAT` to `ROM/141/19.DAT` | 66032 to 277376 |
| 36461–36463 (3 files) | `ROM/243/41.DAT` to `ROM/271/9.DAT` | 248608 to 434592 |
| 36465–36478 (14 files) | `ROM/105/35.DAT` to `ROM/268/121.DAT` | 85904 to 511936 |
| 36529–36530 (2 files) | `ROM/244/121.DAT` to `ROM/244/122.DAT` | 164496 to 312048 |
| 36535–36538 (4 files) | `ROM/257/126.DAT` to `ROM/270/32.DAT` | 251984 to 853184 |
| 37068–37081 (14 files) | `ROM/86/23.DAT` to `ROM/209/25.DAT` | 121216 to 391664 |
| 37090 | `ROM/106/37.DAT` | 158112 |
| 37095 | `ROM/243/59.DAT` | 246432 |
| 37098–37124 (27 files) | `ROM/86/39.DAT` to `ROM/245/5.DAT` | 128016 to 368368 |
| 37126 | `ROM/269/123.DAT` | 563568 |
| 37128–37141 (14 files) | `ROM/86/54.DAT` to `ROM/269/6.DAT` | 110256 to 657280 |
| 37143–37153 (11 files) | `ROM/86/61.DAT` to `ROM/141/56.DAT` | 97088 to 269600 |
| 37155–37171 (17 files) | `ROM/243/62.DAT` to `ROM/272/63.DAT` | 108096 to 530272 |
| 37173–37186 (14 files) | `ROM/86/76.DAT` to `ROM/316/48.DAT` | 115248 to 494800 |
| 37188–37201 (14 files) | `ROM/86/83.DAT` to `ROM/269/7.DAT` | 128704 to 490464 |
| 37203–37209 (7 files) | `ROM/86/90.DAT` to `ROM/86/96.DAT` | 91760 to 157328 |
| 37211 | `ROM/106/54.DAT` | 214864 |
| 37214–37215 (2 files) | `ROM/209/33.DAT` to `ROM/209/34.DAT` | 243168 to 391824 |
| 37218–37227 (10 files) | `ROM/106/55.DAT` to `ROM/141/61.DAT` | 88944 to 378112 |
| 37229–37231 (3 files) | `ROM/243/65.DAT` to `ROM/271/15.DAT` | 279072 to 452864 |
| 37233–37246 (14 files) | `ROM/106/64.DAT` to `ROM/269/8.DAT` | 104336 to 546176 |
| 37297–37298 (2 files) | `ROM/245/8.DAT` to `ROM/245/9.DAT` | 174592 to 325248 |
| 37303–37306 (4 files) | `ROM/258/10.DAT` to `ROM/270/38.DAT` | 280880 to 908656 |
| 37561 | `ROM/269/15.DAT` | 32752 |
| 37836–37849 (14 files) | `ROM/88/19.DAT` to `ROM/209/70.DAT` | 128128 to 414704 |
| 37858 | `ROM/107/66.DAT` | 176400 |
| 37863 | `ROM/243/83.DAT` | 264720 |
| 37866–37892 (27 files) | `ROM/88/35.DAT` to `ROM/245/20.DAT` | 136656 to 375280 |
| 37894 | `ROM/270/1.DAT` | 573568 |
| 37896–37909 (14 files) | `ROM/88/50.DAT` to `ROM/269/21.DAT` | 119872 to 656880 |
| 37911–37921 (11 files) | `ROM/88/57.DAT` to `ROM/141/98.DAT` | 99616 to 283408 |
| 37923–37939 (17 files) | `ROM/243/86.DAT` to `ROM/272/69.DAT` | 117712 to 514720 |
| 37941–37954 (14 files) | `ROM/88/72.DAT` to `ROM/316/54.DAT` | 105888 to 490000 |
| 37956–37969 (14 files) | `ROM/88/79.DAT` to `ROM/269/22.DAT` | 135392 to 488640 |
| 37971–37977 (7 files) | `ROM/88/86.DAT` to `ROM/88/92.DAT` | 91856 to 168816 |
| 37979 | `ROM/107/83.DAT` | 202192 |
| 37982–37983 (2 files) | `ROM/209/78.DAT` to `ROM/209/79.DAT` | 249088 to 408512 |
| 37986–37995 (10 files) | `ROM/107/84.DAT` to `ROM/141/103.DAT` | 85024 to 355824 |
| 37997–37999 (3 files) | `ROM/243/89.DAT` to `ROM/271/21.DAT` | 270528 to 448864 |
| 38001–38014 (14 files) | `ROM/107/93.DAT` to `ROM/269/23.DAT` | 107648 to 546720 |
| 38065–38066 (2 files) | `ROM/245/23.DAT` to `ROM/245/24.DAT` | 183360 to 312576 |
| 38071–38074 (4 files) | `ROM/258/22.DAT` to `ROM/270/44.DAT` | 295760 to 888960 |
| 38585 | `ROM/269/35.DAT` | 27136 |
| 49794 | `ROM3/9/76.DAT` | 239184 |
| 50287–50297 (11 files) | `ROM/122/94.DAT` to `ROM/122/104.DAT` | 126848 to 370640 |
| 50326–50328 (3 files) | `ROM/128/22.DAT` to `ROM/128/24.DAT` | 188192 to 712816 |
| 51130 | `ROM/188/36.DAT` | 129152 |
| 51153–51154 (2 files) | `ROM7/0/62.DAT` to `ROM7/0/63.DAT` | 130976 to 293632 |
| 57842 | `ROM/201/124.DAT` | 258896 |
| 57855 | `ROM/202/9.DAT` | 260640 |
| 58055 | `ROM/191/68.DAT` | 179968 |
| 58057–58065 (9 files) | `ROM/191/70.DAT` to `ROM/191/77.DAT` | 179008 to 262496 |
| 58067–58074 (8 files) | `ROM/191/79.DAT` to `ROM/191/81.DAT` | 229952 to 270160 |
| 58077 | `ROM/265/36.DAT` | 190064 |
| 58079–58086 (8 files) | `ROM/265/38.DAT` to `ROM/265/40.DAT` | 157520 to 197728 |
| 58439 | `ROM/192/16.DAT` | 184784 |
| 58441–58449 (9 files) | `ROM/192/18.DAT` to `ROM/192/25.DAT` | 178592 to 266176 |
| 58451–58458 (8 files) | `ROM/192/27.DAT` to `ROM/192/29.DAT` | 233920 to 274384 |
| 58461 | `ROM/265/45.DAT` | 193744 |
| 58463–58470 (8 files) | `ROM/265/47.DAT` to `ROM/265/49.DAT` | 161488 to 201952 |
| 58823 | `ROM/192/92.DAT` | 186928 |
| 58825–58833 (9 files) | `ROM/192/94.DAT` to `ROM/192/101.DAT` | 177472 to 268112 |
| 58835–58842 (8 files) | `ROM/192/103.DAT` to `ROM/192/105.DAT` | 230464 to 275952 |
| 58845 | `ROM/265/54.DAT` | 195680 |
| 58847–58854 (8 files) | `ROM/265/56.DAT` to `ROM/265/58.DAT` | 158032 to 203520 |
| 59207 | `ROM/193/40.DAT` | 189040 |
| 59209–59217 (9 files) | `ROM/193/42.DAT` to `ROM/193/49.DAT` | 179712 to 270032 |
| 59219–59226 (8 files) | `ROM/193/51.DAT` to `ROM/193/53.DAT` | 234496 to 280336 |
| 59229 | `ROM/265/63.DAT` | 197600 |
| 59231–59238 (8 files) | `ROM/265/65.DAT` to `ROM/265/67.DAT` | 162064 to 207904 |
| 59591 | `ROM/193/116.DAT` | 163552 |
| 59593–59601 (9 files) | `ROM/193/118.DAT` to `ROM/193/125.DAT` | 155200 to 246832 |
| 59603–59610 (8 files) | `ROM/193/127.DAT` to `ROM/194/1.DAT` | 216704 to 245984 |
| 59613 | `ROM/265/72.DAT` | 174400 |
| 59615–59622 (8 files) | `ROM/265/74.DAT` to `ROM/265/76.DAT` | 144272 to 173552 |
| 59975 | `ROM/194/64.DAT` | 180624 |
| 59977–59985 (9 files) | `ROM/194/66.DAT` to `ROM/194/74.DAT` | 160608 to 264928 |
| 59987–59994 (8 files) | `ROM/194/76.DAT` to `ROM/194/83.DAT` | 239888 to 267952 |
| 59997 | `ROM/265/81.DAT` | 192496 |
| 59999–60006 (8 files) | `ROM/265/83.DAT` to `ROM/265/90.DAT` | 167456 to 195520 |
| 60359 | `ROM/195/18.DAT` | 187536 |
| 60361–60369 (9 files) | `ROM/195/20.DAT` to `ROM/195/27.DAT` | 178720 to 271616 |
| 60371–60378 (8 files) | `ROM/195/29.DAT` to `ROM/195/31.DAT` | 234656 to 277552 |
| 60381 | `ROM/265/91.DAT` | 199184 |
| 60383–60390 (8 files) | `ROM/265/93.DAT` to `ROM/265/95.DAT` | 162224 to 205120 |
| 61451 | `ROM/199/75.DAT` | 207520 |
| 61453–61454 (2 files) | `ROM/200/124.DAT` to `ROM/204/17.DAT` | 185616 to 202576 |
| 61458 | `ROM/335/69.DAT` | 231536 |
| 61507–61508 (2 files) | `ROM/296/31.DAT` to `ROM/296/40.DAT` | 253520 to 325152 |
| 61511 | `ROM/326/81.DAT` | 248240 |
| 61549–61550 (2 files) | `ROM/204/26.DAT` to `ROM/204/27.DAT` | 199088 to 253248 |
| 61553 | `ROM/246/74.DAT` | 213088 |
| 61597 | `ROM/204/33.DAT` | 280368 |
| 61646 | `ROM/226/20.DAT` | 266432 |
| 61651–61652 (2 files) | `ROM/298/58.DAT` to `ROM/357/34.DAT` | 218032 to 252480 |
| 61692–61693 (2 files) | `ROM/204/38.DAT` to `ROM/204/39.DAT` | 216800 to 250192 |
| 61696 | `ROM/357/35.DAT` | 453232 |
| 61740 | `ROM/199/94.DAT` | 254992 |
| 62148 | `ROM/215/46.DAT` | 162592 |
| 88040 | `ROM/295/58.DAT` | 234464 |
| 88042–88050 (9 files) | `ROM/295/60.DAT` to `ROM/295/67.DAT` | 233504 to 331456 |
| 88052–88060 (9 files) | `ROM/295/69.DAT` to `ROM/295/76.DAT` | 300304 to 326112 |
| 88062–88069 (8 files) | `ROM/295/78.DAT` to `ROM/295/80.DAT` | 285216 to 325808 |
| 89576 | `ROM/296/26.DAT` | 239280 |
| 89578–89586 (9 files) | `ROM/296/28.DAT` to `ROM/296/35.DAT` | 233088 to 333728 |
| 89588–89596 (9 files) | `ROM/296/37.DAT` to `ROM/296/44.DAT` | 304256 to 330576 |
| 89598–89605 (8 files) | `ROM/296/46.DAT` to `ROM/296/48.DAT` | 289408 to 330288 |
| 91112 | `ROM/296/122.DAT` | 241424 |
| 91114–91122 (9 files) | `ROM/296/124.DAT` to `ROM/297/3.DAT` | 231968 to 336720 |
| 91124–91132 (9 files) | `ROM/297/5.DAT` to `ROM/297/12.DAT` | 300816 to 332928 |
| 91134–91141 (8 files) | `ROM/297/14.DAT` to `ROM/297/16.DAT` | 285904 to 331600 |
| 92648 | `ROM/297/90.DAT` | 243520 |
| 92650–92658 (9 files) | `ROM/297/92.DAT` to `ROM/297/99.DAT` | 234192 to 338304 |
| 92660–92668 (9 files) | `ROM/297/101.DAT` to `ROM/297/108.DAT` | 304832 to 335536 |
| 92670–92677 (8 files) | `ROM/297/110.DAT` to `ROM/297/112.DAT` | 292544 to 344656 |
| 94184 | `ROM/298/58.DAT` | 218032 |
| 94186–94194 (9 files) | `ROM/298/60.DAT` to `ROM/298/67.DAT` | 209680 to 315392 |
| 94196–94204 (9 files) | `ROM/298/69.DAT` to `ROM/298/76.DAT` | 287040 to 306864 |
| 94206–94213 (8 files) | `ROM/298/78.DAT` to `ROM/298/80.DAT` | 271920 to 301888 |
| 95720 | `ROM/299/26.DAT` | 235104 |
| 95722–95730 (9 files) | `ROM/299/28.DAT` to `ROM/299/36.DAT` | 215072 to 332672 |
| 95732–95740 (9 files) | `ROM/299/38.DAT` to `ROM/299/46.DAT` | 310224 to 326736 |
| 95742–95749 (8 files) | `ROM/299/48.DAT` to `ROM/299/55.DAT` | 295456 to 323600 |
| 97256 | `ROM/300/3.DAT` | 242016 |
| 97258–97266 (9 files) | `ROM/300/5.DAT` to `ROM/300/12.DAT` | 233200 to 340768 |
| 97268–97276 (9 files) | `ROM/300/14.DAT` to `ROM/300/21.DAT` | 304992 to 332784 |
| 97278–97285 (8 files) | `ROM/300/23.DAT` to `ROM/300/25.DAT` | 290912 to 333200 |

</details>
<!-- xidats:generated:end files -->
