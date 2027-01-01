# Weather and lighting (chunk type 0x2F)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 561 files under 599 file IDs, from 23 to 83936 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 624 to 15495456 bytes |
| **Chunks** | 11918 |
<!-- xidats:generated:end info -->

## What it is

This chunk controls character light, scenery light, fog, draw distance, and the sky gradient. The client loads it with a room or a [zone](ZoneData.md). A weather directory can hold several time-of-day keyframes: records between which the client blends as the game clock advances. Weather changes also cross-fade between the old and new directories.

## Layout

Integers are little-endian; `float` means IEEE 754 binary32.

Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct WeatherRecord { // 172 bytes
    uint32_t flags; // +0x00
    uint32_t pointLightCount; // +0x04
    uint32_t pointLightTable; // +0x08
    uint8_t characterMainLight[4]; // +0x0C
    uint8_t characterSubLight[4]; // +0x10
    uint8_t characterAmbient[4]; // +0x14
    uint8_t characterFog[4]; // +0x18
    float characterFogFar; // +0x1C
    float characterFogNear; // +0x20
    float characterLightPower; // +0x24
    int32_t characterPadding; // +0x28
    uint8_t backgroundMainLight[4]; // +0x2C
    uint8_t backgroundSubLight[4]; // +0x30
    uint8_t backgroundAmbient[4]; // +0x34
    uint8_t backgroundFog[4]; // +0x38
    float backgroundFogFar; // +0x3C
    float backgroundFogNear; // +0x40
    float backgroundLightPower; // +0x44
    int32_t backgroundPadding; // +0x48
    uint8_t worldBackground[4]; // +0x4C
    float focusFar; // +0x50
    float focusNear; // +0x54
    float clipRange; // +0x58
    uint8_t focusFarCount; // +0x5C
    uint8_t focusNearCount; // +0x5D
    uint8_t sphereSegments; // +0x5E
    uint8_t worldPadding; // +0x5F
    uint8_t effectAmbient[4]; // +0x60
    uint32_t soundResource; // +0x64
    float sphereRadius; // +0x68
    uint8_t sphereColors[32]; // +0x6C
    float sphereElevations[8]; // +0x8C
};
struct WeatherAlignment { // 4 bytes
    uint8_t padding[4]; // +0x00
};
#pragma pack(pop)
```

A full payload contains `WeatherRecord`, then four alignment bytes. A short payload contains only record bytes `0x00..0x7F`: the first five sky colors are present, the last three sky colors and all eight elevations are absent. The weather constructor zeroes those absent runtime fields before the serialized bytes are copied.

## Fields

The files contain 11,979 chunks in 581 physical DATs, including orphan paths. There are 11,966 full 176-byte payloads and 13 short 128-byte payloads. The record bytes total 2,059,816; the alignment bytes total 47,864. No stored float is NaN or infinity. Values below describe bytes present in the files.

### WeatherRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `flags` | `uint32_t` | Room-light mode and runtime weather flags; bits below. | Bit flags: each number is the sum of the masks of the bits that are on. See flags bits below; 0 = ordinary outdoor lighting, 1 = room directions. |
| 0x04 | `pointLightCount` | `uint32_t` | Stored point-light count; not interpreted by weather consumers. | 0 |
| 0x08 | `pointLightTable` | `uint32_t` | Stored point-light table slot; not interpreted by weather consumers. | 0 |
| 0x0C | `characterMainLight` | `uint8_t[4]` | Character main-light RGBA color. | R: 0 to 255<br>G: 0 to 255<br>B: 0 to 255<br>A: 128; 255 |
| 0x10 | `characterSubLight` | `uint8_t[4]` | Character secondary-light RGBA color; in room mode, first three bytes are signed XYZ direction components for the main light. | R: 0 to 255<br>G: 0 to 255<br>B: 0 to 255<br>A: 0; 128 |
| 0x14 | `characterAmbient` | `uint8_t[4]` | Character ambient RGBA color. | R: 0 to 237<br>G: 0 to 241<br>B: 0 to 255<br>A: 128; 255 |
| 0x18 | `characterFog` | `uint8_t[4]` | Character fog RGBA color. | R: 0 to 255<br>G: 0 to 255<br>B: 0 to 255<br>A: 128; 255 |
| 0x1C | `characterFogFar` | `float` | Character distance where fog reaches its far endpoint, in scene units. | 29.7 to 1000 |
| 0x20 | `characterFogNear` | `float` | Character distance where fog starts, in scene units. | 50 values: 0; 0.6; 1; 1.6; 2; 2.5; 4; 5; 5.4; 6.5; 7; 7.4; 7.5; 9.8; 10; 10.1; 14.8; 14.9; 19.7; 20; 24.7; 29.7; 30; 39.5; 40; 44.5; 49.5; 50; 54.5; 59.4; 69.3; 73; 89; 99; 118.8; 123.8; 138.6; 143.6; 148.5; 153.5; 173.3; 200; 222.8; 300; 371.2; 400; 500; 519.7; 519.8; 579.2 |
| 0x24 | `characterLightPower` | `float` | Character light intensity multiplier, dimensionless. | 0 to 2 |
| 0x28 | `characterPadding` | `int32_t` | Character padding. | Always 0. |
| 0x2C | `backgroundMainLight` | `uint8_t[4]` | Scenery main-light RGBA color. | R: 0 to 255<br>G: 0 to 255<br>B: 0 to 255<br>A: 128; 255 |
| 0x30 | `backgroundSubLight` | `uint8_t[4]` | Scenery secondary-light RGBA color; in room mode, first three bytes are signed XYZ direction components for the main light. | R: 0 to 255<br>G: 0 to 255<br>B: 0 to 255<br>A: 0; 128 |
| 0x34 | `backgroundAmbient` | `uint8_t[4]` | Scenery ambient RGBA color. | R: 0 to 255<br>G: 0 to 255<br>B: 0 to 255<br>A: 128; 255 |
| 0x38 | `backgroundFog` | `uint8_t[4]` | Scenery fog RGBA color. | R: 0 to 255<br>G: 0 to 255<br>B: 0 to 255<br>A: 128; 255 |
| 0x3C | `backgroundFogFar` | `float` | Scenery distance where fog reaches its far endpoint, in scene units. | 0 to 1000 |
| 0x40 | `backgroundFogNear` | `float` | Scenery distance where fog starts, in scene units. | 0 to 861.4 |
| 0x44 | `backgroundLightPower` | `float` | Scenery light intensity multiplier, dimensionless. | 0 to 2 |
| 0x48 | `backgroundPadding` | `int32_t` | Scenery padding. | Always 0. |
| 0x4C | `worldBackground` | `uint8_t[4]` | RGBA background clear color. | R: 0 to 255<br>G: 0 to 255<br>B: 0 to 255<br>A: 128; 255 |
| 0x50 | `focusFar` | `float` | Camera-space depth of the extra scene-copy pass, in scene units; enabled by nonzero focusFarCount. | 0 to 300 |
| 0x54 | `focusNear` | `float` | Near-focus distance parameter, in scene units. | 14 values: 0; 0.1; 0.2; 0.3; 0.4; 0.5; 0.8; 1.7; 2.4; 4; 5.5; 11.1; 14.8; 18.2 |
| 0x58 | `clipRange` | `float` | Base zone draw distance, in scene units; larger values retain farther scenery. | 64.4 to 1000 |
| 0x5C | `focusFarCount` | `uint8_t` | Nonzero enables an extra scene-copy pass at focusFar depth; interpolated as an unsigned byte. | Gate values and record counts follow this table. |
| 0x5D | `focusNearCount` | `uint8_t` | Near-focus transition state. It is blended, saved, and restored, but no drawing pass uses it. | Two values, listed below; no render effect. |
| 0x5E | `sphereSegments` | `uint8_t` | Number of segments around each sky ring; values at most 2 disable the dome. | 10 values: 0; 6; 8; 9; 10; 14; 16; 17; 20; 21 |
| 0x5F | `worldPadding` | `uint8_t` | Padding. | Always 0. |
| 0x60 | `effectAmbient` | `uint8_t[4]` | RGBA effect ambient color; retained during world interpolation. | R: 4 values: 0; 49; 50; 74<br>G: 5 values: 0; 53; 57; 66; 94<br>B: 5 values: 0; 68; 82; 94; 115<br>A: 0 |
| 0x64 | `soundResource` | `uint32_t` | Runtime sound-resource slot; retained during world interpolation. | 0 = no sound resource in this slot. |
| 0x68 | `sphereRadius` | `float` | Stored sphere radius, in scene units; interpolated with weather. | 13 values: 0; 381.2; 396; 495; 940.6; 955.4; 990; 1683; 1831.5; 2029; 2029.3; 2029.5; 5396 |
| 0x6C | `sphereColors` | `uint8_t[32]` | Eight RGBA sky colors, ordered along the elevation profile. | 0: 0 to 255<br>1: 0 to 255<br>2: 0 to 255<br>3: 0; 128<br>4: 0 to 255<br>5: 0 to 255<br>6: 0 to 255<br>7: 0; 128<br>8: 0 to 255<br>9: 0 to 255<br>10: 0 to 255<br>11: 0; 128<br>12: 0 to 255<br>13: 0 to 255<br>14: 0 to 255<br>15: 0; 128<br>16: 0 to 255<br>17: 0 to 255<br>18: 0 to 255<br>19: 0; 128<br>20: 0 to 255<br>21: 0 to 255<br>22: 0 to 255<br>23: 128<br>24: 0 to 255<br>25: 0 to 255<br>26: 0 to 255<br>27: 128<br>28: 0 to 255<br>29: 0 to 255<br>30: 0 to 255<br>31: 128 |
| 0x8C | `sphereElevations` | `float[8]` | Eight sky-ring elevations, in quarter turns; angle = value × π/2 radians = value × 90 degrees. | 0: 0 quarter turns<br>1: 0 to 0.465 quarter turns<br>2: 0 to 1 quarter turns<br>3: 0 to 1 quarter turns<br>4: 0 to 1 quarter turns<br>5: 0 to 1 quarter turns<br>6: 0 to 1 quarter turns<br>7: 1 quarter turns |

| Value | Meaning | Records |
|---|---|---|
| 0 | Extra scene-copy pass disabled. | 4066 |
| 1 | Extra scene-copy pass enabled. | 3088 |
| 2 | Extra scene-copy pass enabled. | 3884 |
| 3 | Extra scene-copy pass enabled. | 417 |
| 4 | Extra scene-copy pass enabled. | 143 |
| 5 | Extra scene-copy pass enabled. | 377 |
| 6 | Extra scene-copy pass enabled. | 4 |

The stored near-focus states have no defined drawing effect:

| focusNearCount | Meaning | Records |
|---|---|---|
| 0 | Near-focus transition state; no visible effect is selected by this value. | 11,977 |
| 1 | Near-focus transition state; no visible effect is selected by this value. | 2 |

### WeatherAlignment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `padding` | `uint8_t[4]` | Padding. | Always 0; only in 176-byte payloads. |

### flags

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x00000001 | Room mode: secondary-light RGB bytes encode signed fixed directions. | 6401 |
| 1 | 0x00000002 | World-environment state bit; no effect on the blend branch. | 0 |
| 2 | 0x00000004 | Runtime ownership of an allocated current-weather buffer. | 0 |
| 3..31 | 0xFFFFFFF8 | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, stored `flags = 1 = 0x00000001` selects room directions; neither runtime bit is set.

RGBA means red, green, blue, alpha byte order. Lighting RGB bytes represent 0 to 1 by division by 255; lighting expansion ignores stored alpha. Room directions use signed bytes in -128 to 127; the blend normalizes the vectors and writes components scaled by 127. The ordinary sky-dome draw derives its radius from 80% of the far/near clip gap, rather than `sphereRadius`.

### Time tags and directories

Weather keyframes use four ASCII digits `HHMM` as their resource name. The preceding and following searches wrap around midnight. The room’s first type-0x2F child supplies default weather; the `weat` group supplies named weather directories. A missing requested weather falls back to `suny`. Effect timelines and ambient sound are separate children, [type 0x07](Chunk_07.md) and [type 0x3D](Chunk_3D.md).

Resource names are four ASCII bytes, with no padding. Each numeric name is a time in hours and minutes.

| Value | Meaning | Records |
|---|---|---|
| `0000` | 00:00 on the game clock. | 3,351 |
| `0006` | 00:06 on the game clock. | 2 |
| `0010` | 00:10 on the game clock. | 1 |
| `0012` | 00:12 on the game clock. | 4 |
| `0018` | 00:18 on the game clock. | 2 |
| `0020` | 00:20 on the game clock. | 1 |
| `0200` | 02:00 on the game clock. | 20 |
| `0300` | 03:00 on the game clock. | 278 |
| `0330` | 03:30 on the game clock. | 15 |
| `0400` | 04:00 on the game clock. | 29 |
| `0415` | 04:15 on the game clock. | 2 |
| `0430` | 04:30 on the game clock. | 30 |
| `0500` | 05:00 on the game clock. | 1,019 |
| `0530` | 05:30 on the game clock. | 8 |
| `0600` | 06:00 on the game clock. | 1,203 |
| `0620` | 06:20 on the game clock. | 1 |
| `0630` | 06:30 on the game clock. | 4 |
| `0635` | 06:35 on the game clock. | 12 |
| `0700` | 07:00 on the game clock. | 36 |
| `0730` | 07:30 on the game clock. | 21 |
| `0800` | 08:00 on the game clock. | 45 |
| `0830` | 08:30 on the game clock. | 1 |
| `0900` | 09:00 on the game clock. | 113 |
| `1000` | 10:00 on the game clock. | 97 |
| `1130` | 11:30 on the game clock. | 1 |
| `1200` | 12:00 on the game clock. | 2,646 |
| `1300` | 13:00 on the game clock. | 1 |
| `1400` | 14:00 on the game clock. | 13 |
| `1430` | 14:30 on the game clock. | 4 |
| `1500` | 15:00 on the game clock. | 206 |
| `1530` | 15:30 on the game clock. | 2 |
| `1600` | 16:00 on the game clock. | 47 |
| `1630` | 16:30 on the game clock. | 28 |
| `1700` | 17:00 on the game clock. | 829 |
| `1730` | 17:30 on the game clock. | 18 |
| `1750` | 17:50 on the game clock. | 14 |
| `1800` | 18:00 on the game clock. | 1,225 |
| `1830` | 18:30 on the game clock. | 18 |
| `1900` | 19:00 on the game clock. | 35 |
| `1930` | 19:30 on the game clock. | 48 |
| `1950` | 19:50 on the game clock. | 6 |
| `2000` | 20:00 on the game clock. | 32 |
| `2030` | 20:30 on the game clock. | 2 |
| `2100` | 21:00 on the game clock. | 500 |
| `2200` | 22:00 on the game clock. | 8 |
| `s101` | Nonstandard time tag. The time arithmetic reads this as 671 hours and 1 minute, without treating s as a special prefix. | 1 |

### Weather numbers

A zone holds one group per kind of weather. The group name comes from the weather number that the server sends. Each odd number from 5 up is the strong form of the number before it.

| Number | Group name | Weather |
|---|---|---|
| 0 | `fine` | Clear |
| 1 | `suny` | Sunshine |
| 2 | `clod` | Clouds |
| 3 | `mist` | Fog |
| 4 | `dryw` | Hot spell |
| 5 | `heat` | Heat wave |
| 6 | `rain` | Rain |
| 7 | `squl` | Squall |
| 8 | `dust` | Dust storm |
| 9 | `sand` | Sandstorm |
| 10 | `wind` | Wind |
| 11 | `stom` | Gales |
| 12 | `snow` | Snow |
| 13 | `bliz` | Blizzards |
| 14 | `thdr` | Thunder |
| 15 | `bolt` | Thunderstorms |
| 16 | `aura` | Auroras |
| 17 | `ligt` | Stellar glare |
| 18 | `fogd` | Gloom |
| 19 | `dark` | Darkness |

## Reading it

1. Walk the shared resource stream and select type 0x2F.

2. Read only the bytes present; zero-fill the missing tail when constructing a runtime weather record.

3. Keep the four alignment bytes separate from the 172-byte record.

Save the sample as `reader.py` and run `python reader.py path/to/file.DAT`.

```python
import pathlib
import struct
import sys

def chunks(data):
    at = 0
    while at < len(data):
        if at + 16 > len(data):
            raise ValueError("short header")
        word = struct.unpack_from("<I", data, at + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        if size < 16 or at + size > len(data):
            raise ValueError("bad chunk size")
        yield data[at:at+4], word & 127, memoryview(data)[at+16:at+size]
        at += size

data = pathlib.Path(sys.argv[1]).read_bytes()
for name, kind, payload in chunks(data):
    if kind != 0x2F:
        continue
    if len(payload) not in (128, 176):
        raise ValueError("weather payload size")
    record = bytes(payload[:172]).ljust(172, b"\0")
    flags, count, table = struct.unpack_from("<3I", record)
    character = struct.unpack_from("<16B3fi", record, 12)
    background = struct.unpack_from("<16B3fi", record, 44)
    world = struct.unpack_from("<4B3f4B4BIf32B8f", record, 76)
    assert len(record) == 172
    print(name.decode("ascii"), flags, character, background, world)
```

## Not known yet

Neither 0 nor 1 changes the rendered scene. This byte participates only in near-focus transition state.
s101 has no named special case. The keyframe time arithmetic reads it as 671 hours and 1 minute.
Near-focus distance is copied to scene state, but no drawing pass consumes that state. It does not blur near objects.

The serialized effect-ambient and point-light fields do not supply an independent lighting path. Scene lighting comes from the character and background color blocks.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the weather resource for type 0x2F. |
| `0x10071EF0` | Copies the serialized chunk over the initialized resource. |
| `0x1018AA70` | Constructs the resource and its default weather record. |
| `0x1018AAB0` | Preparation hook: no effect. |
| `0x1018CD60` | Uses the room’s first weather record as its default environment. |
| `0x1018C6D0` | Copies the default environment and applies fog, clear color, and area parameters. |
| `0x1018BE20` | Copies all 172 weather bytes. |
| `0x1018BE60` | Selects a weather directory, falling back to suny. |
| `0x1018B4F0` | Finds the preceding time-of-day keyframe. |
| `0x1018B7B0` | Finds the following time-of-day keyframe. |
| `0x10072270` | Converts the four-byte resource name to game-clock hours and minutes. |
| `0x101886D0` | Returns the near-focus byte saved by focus transitions. |
| `0x1018BA00` | Builds current weather from the two time keyframes. |
| `0x1018C4A0` | Cross-fades old and new weather. |
| `0x1018AB50` | Blends weather, including signed light directions in room mode. |
| `0x1018AFA0` | Blends RGBA bytes and the three light/fog scalars. |
| `0x1018AE10` | Interpolates four unsigned RGBA channels. |
| `0x1018AED0` | Interpolates a binary32 field. |
| `0x1018AF30` | Interpolates an unsigned byte count. |
| `0x1018B040` | Blends world background, distances, counts, and sky samples. |
| `0x10189780` | Applies background fog to the view. |
| `0x10189850` | Expands lighting bytes into area parameters. |
| `0x10188DE0` | Uses fixed light directions or clock-driven orbiting lights. |
| `0x10188620` | Reads character light power. |
| `0x10188690` | Reads background light power. |
| `0x101886A0` | Reads far-focus distance. |
| `0x101886B0` | Reads near-focus distance. |
| `0x101886C0` | Reads the far-focus byte used to enable the scene-copy pass. |
| `0x10011A00` | Draws the extra scene-copy pass at the far-focus depth when enabled. |
| `0x1018CFB0` | Uses clip range to calculate zone draw distance. |
| `0x1003DB60` | Draws the active sky dome with eight color/profile samples. |
| `0x1003D640` | Builds sky rings from quarter-turn elevations and radial segment count. |
| `0x1003D9A0` | Alternate radial transition drawing path; no caller. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 23 | `ROM/0/23.DAT` | 73872 |
| 100–511 (412 files) | `ROM/0/28.DAT` to `ROM/2/49.DAT` | 151488 to 15495456 |
| 514–524 (11 files) | `ROM/0/40.DAT` to `ROM/2/60.DAT` | 379296 to 1408176 |
| 529–536 (8 files) | `ROM/0/40.DAT` to `ROM/2/70.DAT` | 1236448 to 1353344 |
| 538–582 (45 files) | `ROM/2/72.DAT` to `ROM/2/111.DAT` | 341184 to 1506608 |
| 584–591 (8 files) | `ROM/2/113.DAT` to `ROM/2/119.DAT` | 653904 to 1350496 |
| 593–599 (7 files) | `ROM/2/121.DAT` to `ROM/0/40.DAT` | 654352 to 1299696 |
| 604–617 (14 files) | `ROM/0/40.DAT` to `ROM2/15/123.DAT` | 369152 to 5832000 |
| 619 | `ROM2/16/2.DAT` | 7184656 |
| 640–646 (7 files) | `ROM3/0/47.DAT` to `ROM3/3/83.DAT` | 428384 to 10780304 |
| 651–654 (4 files) | `ROM3/7/49.DAT` to `ROM3/7/52.DAT` | 1662512 to 2263968 |
| 659–664 (6 files) | `ROM4/5/7.DAT` to `ROM4/0/43.DAT` | 1020896 to 5253200 |
| 669–671 (3 files) | `ROM4/0/48.DAT` to `ROM4/0/50.DAT` | 652592 to 653152 |
| 674–690 (17 files) | `ROM4/4/123.DAT` to `ROM9/3/85.DAT` | 1008960 to 6255408 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 700 | `ROM/0/40.DAT` | 1299696 |
| 30769 | `ROM/62/40.DAT` | 22816 |
| 83791–83793 (3 files) | `ROM/309/10.DAT` to `ROM/306/63.DAT` | 624 to 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83891–83920 (30 files) | `ROM9/0/3.DAT` to `ROM/306/54.DAT` | 1676656 to 13424032 |
| 83922–83936 (15 files) | `ROM/362/18.DAT` to `ROM5/0/30.DAT` | 1695792 to 13027936 |
<!-- xidats:generated:end files -->
