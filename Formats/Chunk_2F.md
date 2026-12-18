# `Chunk_2F`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `298` files, ids `23..83809` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 298 / seen-unexplained 0` |
| **Readers** | `0x100731B0`<br>`0x10073430`<br>`0x10071270`<br>`0x101893B0`<br>`0x10071E00`<br>`0x1018B6A0`<br>`0x1018B010`<br>`0x1018A760`<br>`0x10189490`<br>`0x101898E0`<br>`0x10189750`<br>`0x10189810`<br>`0x10189870`<br>`0x10189980`<br>`0x101880C0`<br>`0x10188190`<br>`0x10186F60`<br>`0x10186FD0`<br>`0x10186FE0`<br>`0x10186FF0`<br>`0x1003D9A0`<br>`0x1003D640` |
<!-- xidats:generated:end info -->

## Description

Type `0x2F` carries environment settings used by room and zone setup: character and background lighting and fog, plus world-background parameters. The DAT loader at `0x100731B0` reads a file and passes it to the chunk walker at `0x10073430`; the dispatcher at `0x10071270` sends type `0x2F` to `0x101893B0`. During room setup, `0x1018B6A0` requests a type-`0x2F` record and `0x1018B010` applies its background fog and color settings and propagates environment values to area nodes. The radial world-sphere path at `0x1003D9A0` also consumes the world color, division count, sphere colors and profile.

The install census contains 3,269 such chunks across 298 files. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. The exact file-selection rule and the game event that requests these files are unverified.

ffximain's environment notes describe where these records sit in a zone file and how the client picks one:

- **Zone default.** When a zone's room is set up (and a flag of the client's aspect object at `+9` is clear), the client takes the room's first type-`0x2F` child and copies its 172-byte record over the default environment, then sets the clear colour from it.
- **Weather.** The room also has a group tagged `weat` with one child per weather, named by a four-character key. The client's two key tables hold, in order, `fine suny clod mist dryw heat rain squl dust sand wind stom snow bliz thdr bolt aura ligt fogd dark`, and the same twenty keys with the last letter replaced by `1` (`fin1`, `sun1` and so on). When a weather is set, the client looks the key up under `weat` and falls back to `suny` when it is missing.
- **Inside a weather.** Each weather child holds type-`0x2F` keyframes, type-`0x07` effect timelines (started as the weather's effect generators; see [Chunk_07](Chunk_07.md)) and type-`0x3D` ambient-sound resources. The client blends the keyframe at or before the game clock with the one after it (see `resourceTag`), and cross-fades from the previous weather.
- **The `subl` key.** Placements in a zone layer carry four-character environment keys (see [Chunk_1C](Chunk_1C.md#copiedvaluedc)), and the client makes one environment object per key. The object for key `subl` is remembered by the environment root. When the root's record is a fixed-direction record (`flags` bit 0), the root copies its own lighting and fog into the `subl` object, so that object follows the zone's look. ffximain marks the purpose of `subl` as an inference: the copied values are probably read by the actor lighting path.

## Layout

| Layout parameter | Bytes / field |
|---|---:|
| **chunk-header-size** | `16` |
| **header-size** | `172` |

```cpp
#pragma pack(push, 1)
struct ResourceChunkHeader {
    char resourceTag[4];                    // +0x00
    uint32_t typeAndLength;                 // +0x04
    uint8_t headerExtension[8];             // +0x08
};

struct WeatherRecord {
    uint32_t flags;                         // +0x00
    uint32_t point_light_num;               // +0x04 (PS2 name)
    uint32_t point_light_tbl;               // +0x08 (PS2 name)
    uint8_t characterMainLightColor[4];     // +0x0C
    uint8_t characterSubLightColor[4];      // +0x10
    uint8_t characterAmbientColor[4];       // +0x14
    uint8_t characterFogColor[4];           // +0x18
    float characterFogFar;                  // +0x1C
    float characterFogNear;                 // +0x20
    float characterLightPower;              // +0x24
    int32_t characterTailWord;              // +0x28
    uint8_t backgroundMainLightColor[4];    // +0x2C
    uint8_t backgroundSubLightColor[4];     // +0x30
    uint8_t backgroundAmbientColor[4];      // +0x34
    uint8_t backgroundFogColor[4];           // +0x38
    float backgroundFogFar;                 // +0x3C
    float backgroundFogNear;                // +0x40
    float backgroundLightPower;             // +0x44
    int32_t backgroundTailWord;             // +0x48
    uint8_t worldBackColor[4];              // +0x4C
    float worldFocusFar;                    // +0x50
    float worldFocusNear;                   // +0x54
    float worldClipRange;                   // +0x58
    uint8_t worldFocusFarCount;             // +0x5C
    uint8_t worldFocusNearCount;            // +0x5D
    uint8_t worldSphereDivisionCount;       // +0x5E
    uint8_t worldPaddingByte;               // +0x5F
    uint8_t worldEffectAmbientColor[4];     // +0x60
    uint32_t worldSoundResourceValue;       // +0x64
    float worldSphereParameter;             // +0x68
    uint8_t worldSphereColors[32];           // +0x6C: eight RGBA samples
    float worldSphereProfile[8];             // +0x8C
};

struct Chunk2FTrailingBytes {
    uint8_t trailingBytes[4];               // payload +0xAC
};
#pragma pack(pop)
```

All multibyte values are little endian; floats are IEEE 754 binary32. The resource header is 16 bytes. The payload begins immediately afterward with the 172-byte weather record, followed by four trailing bytes. The chunk length word stores the complete chunk length in 16-byte units: `((typeAndLength >> 7) & 0x7FFFF) * 16`.

## Fields

Offsets below are relative to the start of the named structure. Census values cover all 3,269 type-`0x2F` records from all 298 listed files. Color arrays are stored as four bytes; the color-space interpretation is unverified because the record has no color-space tag.

### resourceTag

Four bytes at chunk offset `+0x00`, stored as a short tag. There are 23 distinct values; the most common are `0000` (1,220), `1200` (1,146) and `1800` (210). `0x10071E00` copies the complete chunk, including this tag, but the type-`0x2F` load path does not branch on or interpret the tag.

ffximain's environment notes say the tag is the keyframe's time of day as four ASCII digits `HHMM`: hours from the first two characters and minutes from the last two, so `0000` is midnight, `1200` noon and `1800` 6 p.m. When a weather is active, the client picks the keyframe whose time is at or before the game clock and closest to it, and the first one after it, and blends the two records; the search wraps around midnight.

### typeAndLength

Little-endian 32-bit chunk type and size word. All observed values are `268437039` (`0x1000062F`). The low seven bits hold the resource type; `((word >> 7) & 0x7FFFF) * 16` gives the complete chunk size, 192 bytes. `0x10073430` uses the encoded size to advance through the chunk chain, `0x10071270` dispatches on the type, and `0x10071E00` copies the complete chunk.

### headerExtension

Eight bytes at chunk offset `+0x08`; all eight are zero in every record. `0x10071E00` preserves them in its complete-chunk copy. No separate meaning for these bytes is verified.

### flags

Unsigned 32-bit weather-mode flags at payload offset `+0x00`; the only observed values are `0` (992 records) and `1` (2,277). `0x10189490` tests bit zero. When it is set, the first three bytes of both sub-light arrays are read as signed direction components during the weather blend; the flag also selects the corresponding area-parameter path in `0x10188190`.

### point_light_num

The PS2 type data names the word at payload offset `+0x04` `point_light_num` (PS2 name). It is `0` in all 3,269 records. The September client never reads it as a weather count; its meaning is unverified. `0x10071E00` copies the complete chunk, and `0x1018A760` copies the full 172-byte weather record.

### point_light_tbl

The PS2 type data names the word at payload offset `+0x08` `point_light_tbl` (PS2 name). It is `0` in all 3,269 records. The September client never reads it as a table reference; its purpose is unverified. `0x10071E00` copies the complete chunk, and `0x1018A760` copies the full 172-byte weather record.

### characterMainLightColor

Four color bytes at `+0x0C`. There are 140 distinct four-byte values; individual bytes range from `0` to `255`, most often `00000080` (1,910), `44443C80` (64) and `AAAAAA80` (53). `0x10188190` converts the first three channels to area color floats, while `0x10189490` and `0x101898E0` blend the environment color values.

### characterSubLightColor

Four secondary-light bytes at `+0x10`. There are 66 distinct values; individual bytes range from `0` to `254`, most often `007F0080` (1,966), `00000080` (437) and `077F0080` (200). `0x10188190` uses the first three bytes for area lighting; when `flags & 1` is set, `0x10189490` treats those three bytes as signed direction components instead of color channels. The blend helpers `0x10189750` and `0x101898E0` interpolate the stored bytes.

### characterAmbientColor

Four ambient-color bytes at `+0x14`. There are 260 distinct values; individual bytes range from `30` to `208`, most often `9BA38780` (156), `9F8B8A80` (124) and `B1A7A380` (120). `0x10188190` converts the first three channels to area floats, and `0x10189490`/`0x101898E0` blend them with the other environment values.

### characterFogColor

Four fog-color bytes at `+0x18`. There are 119 distinct values; individual bytes range from `0` to `255`, most often `00000080` (1,054), `8E8E8E80` (504) and `80808080` (176). `0x10188190` converts the first three channels to area floats; `0x10189490` and `0x101898E0` blend this environment color.

### characterFogFar

Binary32 fog-distance scalar at `+0x1C`; its physical unit is unverified. There are 69 values from `29.700001` to `900`; the most common are `143.600006` (566), `534.700012` (303), `237.600006` (300), `137` (280) and `203` (269). `0x10188190` passes the environment distance into area parameters, and `0x10189490`/`0x10189810` blend the float value.

### characterFogNear

Binary32 near-fog distance scalar at `+0x20`; its physical unit is unverified. Values are `0` (3,104), `4` (6), `5` (21), `5.4` (2), `6.5` (2), `9.8` (89), `14.8` (3), `19.700001` (12), `24.700001` (4), `50` (1), `153.5` (1) and `371.200012` (24). `0x10188190` uses environment distances in area setup; `0x10189490` and `0x10189810` blend the float.

### characterLightPower

Binary32 character-light scalar at `+0x24`. There are 32 values from `1` to `2`; `1.5` occurs 2,297 times, `1` 444 times, `1.36` 88 times, `1.61` 68 times and `1.44` 64 times. `0x10186F60` returns this value for character lighting, and `0x10189490` blends it through `0x101898E0` and `0x10189810`.

### characterTailWord

Signed 32-bit word at `+0x28`; it is `0` in every record. The client never interprets it as a field in `0x10189490`, `0x10188190`, `0x10189980` or `0x1003D9A0`; `0x1018A760` includes it in its 172-byte record copy. Its meaning is unverified.

### backgroundMainLightColor

Four background main-light bytes at `+0x2C`. There are 132 distinct values; individual bytes range from `0` to `255`, most often `00000080` (1,957), `44443C80` (64) and `2A2A2A80` (37). `0x10188190` converts the first three channels to area color floats, and `0x10189490`/`0x101898E0` blend the environment color.

### backgroundSubLightColor

Four background secondary-light bytes at `+0x30`. There are 61 distinct values; individual bytes range from `0` to `255`, most often `007F0080` (1,950), `00000080` (442) and `077F0080` (200). `0x10188190` uses the first three bytes for area lighting; with `flags & 1`, `0x10189490` interprets those three bytes as signed direction components. The blend helpers interpolate this byte run.

### backgroundAmbientColor

Four background ambient-color bytes at `+0x34`. There are 253 distinct values; individual bytes range from `9` to `208`, most often `919D7780` (156), `72785280` (112) and `68585780` (108). `0x10188190` converts the first three channels to area floats; `0x10189490` and `0x101898E0` blend the environment value.

### backgroundFogColor

Four background fog bytes at `+0x38`. There are 123 distinct values; individual bytes range from `0` to `255`, most often `00000080` (1,032), `A0A09C80` (360) and `8E8E8E80` (204). `0x101880C0` takes the first three channels into background/view setup, and `0x10188190` converts them to area color floats. The environment blend at `0x10189490` also interpolates this field.

### backgroundFogFar

Binary32 background fog-distance scalar at `+0x3C`; its physical unit is unverified. There are 69 values from `29.700001` to `851.5`; the most common are `143.600006` (570), `534.700012` (304), `198` (282), `137` (280) and `302` (222). `0x101880C0` supplies it to background/view setup, `0x10188190` uses it for area setup, and `0x10189490` passes the background subrecord at `+0x2C` to `0x101898E0`, which interpolates this float through `0x10189810`.

### backgroundFogNear

Binary32 background near-fog distance scalar at `+0x40`; its physical unit is unverified. Values are `0` (3,104), `4` (6), `5` (21), `5.4` (2), `9.8` (89), `14.8` (3), `19.700001` (12), `24.700001` (4), `128.600006` (2), `153.5` (1), `272.200012` (1) and `371.200012` (24). `0x101880C0` supplies it to background/view setup, `0x10188190` uses it for area setup, and `0x10189490` passes the background subrecord at `+0x2C` to `0x101898E0`, which interpolates this float through `0x10189810`.

### backgroundLightPower

Binary32 background-light scalar at `+0x44`. There are 29 values from `1` to `2`; `1.5` occurs 2,329 times, `1` 392 times, `1.36` 88 times, `1.44` 64 times and `1.62` 60 times. `0x10186FD0` returns this value for background lighting; `0x10189490` passes the background subrecord at `+0x2C` to `0x101898E0`, which interpolates this float through `0x10189810`.

### backgroundTailWord

Signed 32-bit word at `+0x48`; it is `0` in every record. The client never interprets it as a field in `0x10189490`, `0x10188190`, `0x10189980` or `0x1003D9A0`; `0x1018A760` includes it in its 172-byte record copy. Its meaning is unverified.

### worldBackColor

Four world-background color bytes at `+0x4C`. There are 98 distinct values; individual bytes range from `0` to `243`, most often `00000080` (1,864), `C0C0C080` (56) and `24247180` (35). `0x1003D9A0` passes the first three channels to world clear-color setup; `0x1018B010` also installs the active world color, and `0x10189980` blends it.

### worldFocusFar

Binary32 world-focus far scalar at `+0x50`; its physical unit is unverified. Values are `0` (310), `16.200001` (1), `34.200001` (1), `35.5` (20), `44.5` (1), `46` (1,397), `56.400002` (1,072), `84.5` (88), `95` (11), `99.5` (344), `108.400002` (3), `109.900002` (13), `142.600006` (2) and `193.100006` (6). `0x10186FE0` returns this value to world/view setup, and `0x10189980` interpolates it during a weather transition.

### worldFocusNear

Binary32 world-focus near scalar at `+0x54`; its physical unit is unverified. It is `0` in 3,263 records and `0.1` in 6. `0x10186FF0` returns it to world/view setup, and `0x10189980` interpolates it.

### worldClipRange

Binary32 value at `+0x58`; its physical unit is unverified. ffximain's environment notes call it the zone's draw distance. The client multiplies it by a draw-distance scale whose base is 0.5 when this value is above 500, and 1.0 otherwise (the base stays 1.0 even above 500 when a client option is set to exactly 1.0); the result is then scaled by another client option and limited by the zone's override and floor. There are 27 values from `94` to `1000`; the most common are `99` (1,294), `252.5` (885), `401` (351), `170` (210) and `302` (103). `0x10189980` interpolates it between world subrecords. The similarly offset accesses in `0x10188190` are to the destination area object, not this weather field.

### worldFocusFarCount

Unsigned byte at `+0x5C`; values are `0` (1,668), `1` (475), `2` (735), `3` (47) and `5` (344). `0x10189980` interpolates it between world subrecords. No separate effect for this value is established by the listed readers.

### worldFocusNearCount

Unsigned byte at `+0x5D`; it is `0` in every record. `0x10189980` reads and interpolates this count as part of the world environment transition. Any separate effect of the value is unverified; it stays zero in the census.

### worldSphereDivisionCount

Unsigned division count at `+0x5E`; values are `0` (597), `6` (29), `10` (2,190), `16` (450) and `20` (3). `0x10189980` interpolates this byte, and `0x1003D9A0` passes it with the sphere color and profile arrays to the radial sphere setup. All observed values are even. ffximain's environment notes say the sky dome is drawn only when this count is above 2; with 0 (597 records) no dome is drawn and the clear colour from `worldBackColor` stays. When a dome is drawn, the client then sets the clear colour again from the first sky colour, so `worldBackColor` does not reach the next clear.

### worldPaddingByte

Byte at `+0x5F`; it is `0` in every record. The client never reads it as a field in `0x10188190`, `0x10189980` or `0x1003D9A0`; `0x1018A760` copies it as part of the complete weather record. It is padding by position; any wider meaning is unverified.

### worldEffectAmbientColor

Four bytes at `+0x60`; all four are zero in every record. The client never reads this member as a field in `0x10188190`, `0x10189980` or `0x1003D9A0`; `0x1018A760` copies the whole record. Its purpose is unverified.

### worldSoundResourceValue

Unsigned 32-bit value at `+0x64`; it is `0` in every record. The client never reads it as a field in `0x10188190`, `0x10189980` or `0x1003D9A0`; `0x1018A760` copies the whole record. Its purpose is unverified.

### worldSphereParameter

Binary32 value at `+0x68`; values are `0` (497), `495` (15), `990` (29), `2029.5` (2,696) and `5396` (32). `0x10189980` interpolates it with the world environment fields; its exact unit and role beyond that are unverified. `0x1003D9A0` does not use this value when setting up the radial world sphere.

### worldSphereColors

Eight consecutive RGBA color entries (32 bytes) at `+0x6C`. There are 110 distinct arrays; individual bytes range from `0` to `255`. The most common arrays are eight zero colors ending in `80` (1,942 records), `242471801B1C5080151735800F0F1C800B0B158007070E8007070E8007070E80` (35) and `47426F80352956801E1D3880181C328014162C8012132E8012132E8012132E80` (35). `0x1003D9A0` converts the eight entries and passes them to world-sphere color setup; `0x10189980` blends the world record.

### worldSphereProfile

Eight binary32 profile values at `+0x8C`; there are 58 distinct arrays and elements range from `0` to `1`. The most common arrays are `000000000000003E6DE77B3EC976BE3EC976FE3E52B81E3F52B83E3F0000803F` (1,294), seven zero values followed by `1` (621), and `00000000C3F5283EF6289C3EF853E33E7D3F153FFED4383F7F6A5C3F0000803F` (262). `0x1003D9A0` supplies this array and a runtime interpolation parameter to `0x1003D640`, which interpolates adjacent profile entries; `0x10189980` also blends the profile values. ffximain's environment notes say each value is an elevation as a fraction of 90 degrees: the dome code multiplies it by π/2 to get an angle. Adjacent pairs of the eight values bound the dome's bands; each band is drawn in `width × 12.048` steps (truncated, at least one), and a pair whose second value is lower than the first by more than about 0.083 draws nothing.

### trailingBytes

Four bytes immediately after the 172-byte weather record, at chunk offset `+0xBC`; all four are zero in every record. `0x10071E00` copies them with the complete 192-byte chunk. The client never interprets them as a field in `0x101893B0`, `0x10189490`, `0x10188190`, `0x10189980` or `0x1003D9A0`; their meaning is unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`298` of `298` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ResourceChunkHeader` | once per type-0x2F chunk header | 3,269 | 298 |
| `WeatherRecord` | once per type-0x2F chunk payload | 3,269 | 298 |
| `Chunk2FTrailingBytes` | repeated after the 172-byte payload prefix (as many as fit) | 3,269 | 298 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `resourceTag` | `char[4]` | +0x00 | widely variable | 23 distinct; element values 48 (0x30) .. 115 (0x73); most common `"0000"` ×1,220, `"1200"` ×1,146, `"1800"` ×210 |
| `typeAndLength` | `uint32_t` | +0x04 | constant | `268437039 (0x1000062F)` |
| `headerExtension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `flags` | `uint32_t` | +0x00 | small set (2 values) | `0` ×992, `1` ×2,277 |
| `point_light_num` | `uint32_t` | +0x04 | always zero | `0` |
| `point_light_tbl` | `uint32_t` | +0x08 | always zero | `0` |
| `characterMainLightColor` | `uint8_t[4]` | +0x0C | widely variable | 140 distinct; element values 0 .. 255 (0xFF); most common `00000080` ×1,910, `44443C80` ×64, `AAAAAA80` ×53 |
| `characterSubLightColor` | `uint8_t[4]` | +0x10 | widely variable | 66 distinct; element values 0 .. 254 (0xFE); most common `007F0080` ×1,966, `00000080` ×437, `077F0080` ×200 |
| `characterAmbientColor` | `uint8_t[4]` | +0x14 | widely variable | 260 distinct; element values 30 (0x1E) .. 208 (0xD0); most common `9BA38780` ×156, `9F8B8A80` ×124, `B1A7A380` ×120 |
| `characterFogColor` | `uint8_t[4]` | +0x18 | widely variable | 119 distinct; element values 0 .. 255 (0xFF); most common `00000080` ×1,054, `8E8E8E80` ×504, `80808080` ×176 |
| `characterFogFar` | `float` | +0x1C | widely variable | 29.700001 .. 900, 69 distinct; most common `143.600006` ×566, `534.700012` ×303, `237.600006` ×300, `137` ×280, `203` ×269 |
| `characterFogNear` | `float` | +0x20 | small set (12 values) | `0` ×3,104, `4` ×6, `5` ×21, `5.4` ×2, `6.5` ×2, `9.8` ×89, `14.8` ×3, `19.700001` ×12, `24.700001` ×4, `50` ×1, `153.5` ×1, `371.200012` ×24 |
| `characterLightPower` | `float` | +0x24 | widely variable | 1 .. 2, 32 distinct; most common `1.5` ×2,297, `1` ×444, `1.36` ×88, `1.61` ×68, `1.44` ×64 |
| `characterTailWord` | `int32_t` | +0x28 | always zero | `0` |
| `backgroundMainLightColor` | `uint8_t[4]` | +0x2C | widely variable | 132 distinct; element values 0 .. 255 (0xFF); most common `00000080` ×1,957, `44443C80` ×64, `2A2A2A80` ×37 |
| `backgroundSubLightColor` | `uint8_t[4]` | +0x30 | widely variable | 61 distinct; element values 0 .. 255 (0xFF); most common `007F0080` ×1,950, `00000080` ×442, `077F0080` ×200 |
| `backgroundAmbientColor` | `uint8_t[4]` | +0x34 | widely variable | 253 distinct; element values 9 .. 208 (0xD0); most common `919D7780` ×156, `72785280` ×112, `68585780` ×108 |
| `backgroundFogColor` | `uint8_t[4]` | +0x38 | widely variable | 123 distinct; element values 0 .. 255 (0xFF); most common `00000080` ×1,032, `A0A09C80` ×360, `8E8E8E80` ×204 |
| `backgroundFogFar` | `float` | +0x3C | widely variable | 29.700001 .. 851.5, 69 distinct; most common `143.600006` ×570, `534.700012` ×304, `198` ×282, `137` ×280, `302` ×222 |
| `backgroundFogNear` | `float` | +0x40 | small set (12 values) | `0` ×3,104, `4` ×6, `5` ×21, `5.4` ×2, `9.8` ×89, `14.8` ×3, `19.700001` ×12, `24.700001` ×4, `128.600006` ×2, `153.5` ×1, `272.200012` ×1, `371.200012` ×24 |
| `backgroundLightPower` | `float` | +0x44 | widely variable | 1 .. 2, 29 distinct; most common `1.5` ×2,329, `1` ×392, `1.36` ×88, `1.44` ×64, `1.62` ×60 |
| `backgroundTailWord` | `int32_t` | +0x48 | always zero | `0` |
| `worldBackColor` | `uint8_t[4]` | +0x4C | widely variable | 98 distinct; element values 0 .. 243 (0xF3); most common `00000080` ×1,864, `C0C0C080` ×56, `24247180` ×35 |
| `worldFocusFar` | `float` | +0x50 | small set (14 values) | `0` ×310, `16.200001` ×1, `34.200001` ×1, `35.5` ×20, `44.5` ×1, `46` ×1,397, `56.400002` ×1,072, `84.5` ×88, `95` ×11, `99.5` ×344, `108.400002` ×3, `109.900002` ×13, `142.600006` ×2, `193.100006` ×6 |
| `worldFocusNear` | `float` | +0x54 | small set (2 values) | `0` ×3,263, `0.1` ×6 |
| `worldClipRange` | `float` | +0x58 | widely variable | 94 .. 1000, 27 distinct; most common `99` ×1,294, `252.5` ×885, `401` ×351, `170` ×210, `302` ×103 |
| `worldFocusFarCount` | `uint8_t` | +0x5C | small set (5 values) | `0` ×1,668, `1` ×475, `2` ×735, `3` ×47, `5` ×344 |
| `worldFocusNearCount` | `uint8_t` | +0x5D | always zero | `0` |
| `worldSphereDivisionCount` | `uint8_t` | +0x5E | small set (5 values) | `0` ×597, `6` ×29, `10 (0xA)` ×2,190, `16 (0x10)` ×450, `20 (0x14)` ×3; every value a multiple of 2; bits set: 1, 2, 3, 4 |
| `worldPaddingByte` | `uint8_t` | +0x5F | always zero | `0` |
| `worldEffectAmbientColor` | `uint8_t[4]` | +0x60 | always zero | all 4 bytes are 0 |
| `worldSoundResourceValue` | `uint32_t` | +0x64 | always zero | `0` |
| `worldSphereParameter` | `float` | +0x68 | small set (5 values) | `0` ×497, `495` ×15, `990` ×29, `2029.5` ×2,696, `5396` ×32 |
| `worldSphereColors` | `uint8_t[32]` | +0x6C | widely variable | 110 distinct; element values 0 .. 255 (0xFF); most common `0000008000000080000000800000008000000080000000800000008000000080` ×1,942, `242471801B1C5080151735800F0F1C800B0B158007070E8007070E8007070E80` ×35, `47426F80352956801E1D3880181C328014162C8012132E8012132E8012132E80` ×35 |
| `worldSphereProfile` | `float[8]` | +0x8C | widely variable | 58 distinct; element values 0 .. 1; most common `000000000000003E6DE77B3EC976BE3EC976FE3E52B81E3F52B83E3F0000803F` ×1,294, `000000000000000000000000000000000000000000000000000000000000803F` ×621, `00000000C3F5283EF6289C3EF853E33E7D3F153FFED4383F7F6A5C3F0000803F` ×262 |
| `trailingBytes` | `uint8_t[4]` | +0x00 | always zero | all 4 bytes are 0 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `resourceTag` | `ResourceChunkHeader` | offset 0: not matched (every plain register read would match) |
| `typeAndLength` | `ResourceChunkHeader` | `0x10071E00` (+0x4 at 0x10071E08); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10186FE0` (+0x4 at 0x10186FE3); `0x10189980` (+0x4 at 0x1018999B, 0x1018999E, 0x10189A13, 0x10189A16); `0x1018B010` (+0x4 at 0x1018B09A) |
| `headerExtension` | `ResourceChunkHeader` | `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF); `0x10186FF0` (+0x8 at 0x10186FF3); `0x10189980` (+0x8 at 0x101899AD, 0x101899B0, 0x10189A25, 0x10189A28); `0x1018B6A0` (+0x8 at 0x1018B71C) |
| `flags` | `WeatherRecord` | `0x100731B0` (+0x10 from the chunk start at 0x100731EE); `0x10188190` (+0x10 from the chunk start at 0x101883E2, 0x101886C8, 0x10188770, 0x1018885B); `0x10189490` (+0x10 from the chunk start at 0x101895D9, 0x10189613); `0x101898E0` (+0x10 from the chunk start at 0x10189931); `0x10189980` (+0x10 from the chunk start at 0x101899BF, 0x101899C2, 0x10189A49, 0x10189A4C) |
| `point_light_num` | `WeatherRecord` | `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08); `0x100731B0` (+0x14 from the chunk start at 0x100731D1); `0x10073430` (+0x4 at 0x10073449, 0x100734B0, 0x1007357F, 0x10073623); `0x10073430` (+0x14 from the chunk start at 0x10073508, 0x10073606); `0x10186FE0` (+0x4 at 0x10186FE3); `0x10188190` (+0x14 from the chunk start at 0x1018820C, 0x101884EA); `0x101898E0` (+0x14 from the chunk start at 0x10189946); `0x10189980` (+0x4 at 0x1018999B, 0x1018999E, 0x10189A13, 0x10189A16); `0x1018B010` (+0x4 at 0x1018B09A) |
| `point_light_tbl` | `WeatherRecord` | `0x1003D9A0` (+0x18 from the chunk start at 0x1003D9A9); `0x10073430` (+0x8 at 0x1007365C, 0x1007368C, 0x100736BF); `0x10186F60` (+0x18 from the chunk start at 0x10186F60); `0x10186FD0` (+0x18 from the chunk start at 0x10186FD0); `0x10186FF0` (+0x8 at 0x10186FF3); `0x101880C0` (+0x18 from the chunk start at 0x10188130, 0x1018813C, 0x1018816E); `0x10188190` (+0x18 from the chunk start at 0x1018825F, 0x1018857E); `0x101898E0` (+0x18 from the chunk start at 0x10189958); `0x10189980` (+0x8 at 0x101899AD, 0x101899B0, 0x10189A25, 0x10189A28); `0x1018B6A0` (+0x8 at 0x1018B71C) |
| `characterMainLightColor` | `WeatherRecord` | `0x10071270` (+0x1C from the chunk start at 0x1007186F); `0x10186FE0` (+0x1C from the chunk start at 0x10186FE0); `0x10186FF0` (+0x1C from the chunk start at 0x10186FF0); `0x10188190` (+0xC at 0x101881C7, 0x10188642, 0x10188729); `0x10188190` (+0x1C from the chunk start at 0x101885DD); `0x10189980` (+0xC at 0x10189A37, 0x10189A3A); `0x10189980` (+0x1C from the chunk start at 0x10189A82, 0x10189A85) |
| `characterSubLightColor` | `WeatherRecord` | `0x100731B0` (+0x10 at 0x100731EE); `0x10073430` (+0x20 from the chunk start at 0x1007358E); `0x10188190` (+0x10 at 0x101883E2, 0x101886C8, 0x10188770, 0x1018885B); `0x10188190` (+0x20 from the chunk start at 0x101885E7); `0x10189490` (+0x10 at 0x101895D9, 0x10189613); `0x101898E0` (+0x10 at 0x10189931); `0x10189980` (+0x10 at 0x101899BF, 0x101899C2, 0x10189A49, 0x10189A4C) |
| `characterAmbientColor` | `WeatherRecord` | `0x10071270` (+0x14 at 0x1007187A); `0x10071270` (+0x24 from the chunk start at 0x10071319, 0x1007132B, 0x10071361, 0x10071374); `0x100731B0` (+0x14 at 0x100731D1); `0x10073430` (+0x14 at 0x10073508, 0x10073606); `0x10073430` (+0x24 from the chunk start at 0x100734F9, 0x10073573, 0x100735E9); `0x10186F60` (+0x24 from the chunk start at 0x10186F63); `0x10188190` (+0x14 at 0x1018820C, 0x101884EA); `0x10188190` (+0x24 from the chunk start at 0x101887FC); `0x101898E0` (+0x14 at 0x10189946) |
| `characterFogColor` | `WeatherRecord` | `0x1003D9A0` (+0x18 at 0x1003D9A9); `0x10186F60` (+0x18 at 0x10186F60); `0x10186FD0` (+0x18 at 0x10186FD0); `0x101880C0` (+0x18 at 0x10188130, 0x1018813C, 0x1018816E); `0x10188190` (+0x18 at 0x1018825F, 0x1018857E); `0x10188190` (+0x28 from the chunk start at 0x10188805); `0x101898E0` (+0x18 at 0x10189958) |
| `characterFogFar` | `WeatherRecord` | `0x10071270` (+0x1C at 0x1007186F); `0x10186FE0` (+0x1C at 0x10186FE0); `0x10186FF0` (+0x1C at 0x10186FF0); `0x10188190` (+0x1C at 0x101885DD); `0x10188190` (+0x2C from the chunk start at 0x101882B0, 0x101885F7, 0x1018880E); `0x10189980` (+0x1C at 0x10189A82, 0x10189A85) |
| `characterFogNear` | `WeatherRecord` | `0x10073430` (+0x20 at 0x1007358E); `0x10188190` (+0x20 at 0x101885E7); `0x10188190` (+0x30 from the chunk start at 0x101883A6, 0x10188689, 0x10188817, 0x101888A5); `0x10189490` (+0x30 from the chunk start at 0x101894EA, 0x10189524) |
| `characterLightPower` | `WeatherRecord` | `0x10071270` (+0x24 at 0x10071319, 0x1007132B, 0x10071361, 0x10071374); `0x100731B0` (+0x34 from the chunk start at 0x100731E5); `0x10073430` (+0x24 at 0x100734F9, 0x10073573, 0x100735E9); `0x10186F60` (+0x24 at 0x10186F63); `0x10188190` (+0x24 at 0x101887FC); `0x10188190` (+0x34 from the chunk start at 0x10188301, 0x1018849F) |
| `characterTailWord` | `WeatherRecord` | `0x101880C0` (+0x38 from the chunk start at 0x10188114); `0x10188190` (+0x28 at 0x10188805); `0x10188190` (+0x38 from the chunk start at 0x10188352, 0x10188535) |
| `backgroundMainLightColor` | `WeatherRecord` | `0x101880C0` (+0x3C from the chunk start at 0x10188133); `0x10188190` (+0x2C at 0x101882B0, 0x101885F7, 0x1018880E); `0x10188190` (+0x3C from the chunk start at 0x101885C7) |
| `backgroundSubLightColor` | `WeatherRecord` | `0x101880C0` (+0x40 from the chunk start at 0x1018813F); `0x10188190` (+0x30 at 0x101883A6, 0x10188689, 0x10188817, 0x101888A5); `0x10188190` (+0x40 from the chunk start at 0x101885D1); `0x10189490` (+0x30 at 0x101894EA, 0x10189524); `0x10189980` (+0x40 from the chunk start at 0x10189B2A, 0x10189B2D) |
| `backgroundAmbientColor` | `WeatherRecord` | `0x100731B0` (+0x34 at 0x100731E5); `0x10186FD0` (+0x44 from the chunk start at 0x10186FD3); `0x10188190` (+0x34 at 0x10188301, 0x1018849F); `0x10189980` (+0x44 from the chunk start at 0x10189B3F, 0x10189B42) |
| `backgroundFogColor` | `WeatherRecord` | `0x101880C0` (+0x38 at 0x10188114); `0x10188190` (+0x38 at 0x10188352, 0x10188535); `0x10189980` (+0x48 from the chunk start at 0x10189B51, 0x10189B54) |
| `backgroundFogFar` | `WeatherRecord` | `0x101880C0` (+0x3C at 0x10188133); `0x10188190` (+0x3C at 0x101885C7); `0x10189980` (+0x4C from the chunk start at 0x10189B63, 0x10189B66) |
| `backgroundFogNear` | `WeatherRecord` | `0x101880C0` (+0x40 at 0x1018813F); `0x10188190` (+0x40 at 0x101885D1); `0x10189980` (+0x40 at 0x10189B2A, 0x10189B2D); `0x10189980` (+0x50 from the chunk start at 0x10189B78, 0x10189B7B) |
| `backgroundLightPower` | `WeatherRecord` | `0x10186FD0` (+0x44 at 0x10186FD3); `0x10189980` (+0x44 at 0x10189B3F, 0x10189B42); `0x10189980` (+0x54 from the chunk start at 0x10189B8A, 0x10189B8D) |
| `backgroundTailWord` | `WeatherRecord` | `0x10189980` (+0x48 at 0x10189B51, 0x10189B54); `0x10189980` (+0x58 from the chunk start at 0x10189B9C, 0x10189B9F) |
| `worldBackColor` | `WeatherRecord` | `0x10189980` (+0x4C at 0x10189B63, 0x10189B66); `0x10189980` (+0x5C from the chunk start at 0x10189BAE, 0x10189BB1) |
| `worldFocusFar` | `WeatherRecord` | `0x10189980` (+0x50 at 0x10189B78, 0x10189B7B) |
| `worldFocusNear` | `WeatherRecord` | `0x10188190` (+0x64 from the chunk start at 0x10188820); `0x10189980` (+0x54 at 0x10189B8A, 0x10189B8D) |
| `worldClipRange` | `WeatherRecord` | `0x10188190` (+0x68 from the chunk start at 0x10188829); `0x10189980` (+0x58 at 0x10189B9C, 0x10189B9F) |
| `worldFocusFarCount` | `WeatherRecord` | `0x10188190` (+0x6C from the chunk start at 0x10188832); `0x10189980` (+0x5C at 0x10189BAE, 0x10189BB1) |
| `worldFocusNearCount` | `WeatherRecord` | none |
| `worldSphereDivisionCount` | `WeatherRecord` | none |
| `worldPaddingByte` | `WeatherRecord` | none |
| `worldEffectAmbientColor` | `WeatherRecord` | `0x10188190` (+0x70 from the chunk start at 0x1018883B) |
| `worldSoundResourceValue` | `WeatherRecord` | `0x10188190` (+0x64 at 0x10188820) |
| `worldSphereParameter` | `WeatherRecord` | `0x10188190` (+0x68 at 0x10188829) |
| `worldSphereColors` | `WeatherRecord` | `0x10188190` (+0x6C at 0x10188832) |
| `worldSphereProfile` | `WeatherRecord` | none |
| `trailingBytes` | `Chunk2FTrailingBytes` | offset 0: not matched (every plain register read would match) |

Readers decoded: `0x1003D640`, `0x1003D9A0`, `0x10071270`, `0x10071E00`, `0x100731B0`, `0x10073430`, `0x10186F60`, `0x10186FD0`, `0x10186FE0`, `0x10186FF0`, `0x101880C0`, `0x10188190`, `0x101893B0`, `0x10189490`, `0x10189750`, `0x10189810`, `0x10189870`, `0x101898E0`, `0x10189980`, `0x1018A760`, `0x1018B010`, `0x1018B6A0`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26, `0x1018A760` at 0x1018A76F.
<!-- xidats:generated:end census -->

The census read-offset entries are leads to inspect, not standalone proof that a `WeatherRecord` field is read. A function may receive a nested subrecord or access its destination object at the same displacement; the field uses above were checked against each function's actual input base.

## Reading / Unpacking

There is no additional compression, encryption or per-record byte transform. Start at the beginning of the DAT and walk its resource chunks. For each 16-byte header, read the little-endian word at `+4`; its low seven bits are the type and bits `7..25` encode the complete chunk length in 16-byte units. Advance by that length, skipping other chunk types. Every observed type-`0x2F` chunk is 192 bytes: its 16-byte resource header, 172-byte weather record and four trailing bytes. Integers and IEEE 754 binary32 values are little endian.

```csharp
using System;
using System.Buffers.Binary;
using System.Collections.Generic;

static class Chunk2FReader
{
    readonly record struct WeatherRecord(
        uint Flags, byte[] CharacterMainLightColor, float CharacterFogFar,
        float CharacterFogNear, byte[] TrailingBytes);

    static uint U32(ReadOnlySpan<byte> bytes, int offset) =>
        BinaryPrimitives.ReadUInt32LittleEndian(bytes.Slice(offset, 4));

    static float F32(ReadOnlySpan<byte> bytes, int offset) =>
        BitConverter.Int32BitsToSingle(BinaryPrimitives.ReadInt32LittleEndian(bytes.Slice(offset, 4)));

    static List<WeatherRecord> ReadChunk2F(byte[] file)
    {
        ReadOnlySpan<byte> data = file;
        var records = new List<WeatherRecord>();
        int offset = 0;
        while (offset < data.Length)
        {
            if (data.Length - offset < 16) throw new FormatException("Short chunk header");
            uint word = U32(data, offset + 4);
            int chunkBytes = checked((int)(((word >> 7) & 0x7FFFFu) * 16u));
            if (chunkBytes < 16 || chunkBytes > data.Length - offset)
                throw new FormatException("Invalid chunk length");

            if ((word & 0x7Fu) == 0x2Fu)
            {
                if (chunkBytes != 192) throw new FormatException("Unexpected type-0x2F size");
                ReadOnlySpan<byte> weather = data.Slice(offset + 16, 172);
                records.Add(new WeatherRecord(
                    U32(weather, 0x00), weather.Slice(0x0C, 4).ToArray(),
                    F32(weather, 0x1C), F32(weather, 0x20),
                    data.Slice(offset + 188, 4).ToArray()));
            }
            offset += chunkBytes;
        }
        return records;
    }
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x100731B0`
- `0x10073430`
- `0x10071270`
- `0x101893B0`
- `0x10071E00`
- `0x1018B6A0`
- `0x1018B010`
- `0x1018A760`
- `0x10189490`
- `0x101898E0`
- `0x10189750`
- `0x10189810`
- `0x10189870`
- `0x10189980`
- `0x101880C0`
- `0x10188190`
- `0x10186F60`
- `0x10186FD0`
- `0x10186FE0`
- `0x10186FF0`
- `0x1003D9A0`
- `0x1003D640`
<!-- xidats:generated:end readers -->

The documented readers cover the following path:

- `0x100731B0` loads DAT content and starts resource processing through `0x10073430`.
- `0x10073430` walks resource chunks, reading each chunk's type and encoded length.
- `0x10071270` dispatches chunk types; type `0x2F` reaches `0x101893B0`.
- `0x101893B0` constructs the type-`0x2F` weather resource.
- `0x10071E00` copies a complete encoded chunk using its length in 16-byte units.
- `0x1018B6A0` selects the room's type-`0x2F` weather record and refreshes related room weather state.
- `0x1018B010` copies the selected 172-byte record to the active environment and applies its world color and background fog settings to area objects.
- `0x1018A760` copies 172 bytes from a weather record.
- `0x10189490` blends character and background environment records, handles directional sub-light data when the flag is set, and passes each world subrecord at `+0x4C` to `0x10189980`.
- `0x101898E0` interpolates the color, fog, and light-power fields of a subrecord; `0x10189490` calls it with the character and background subrecords at `+0x0C` and `+0x2C`.
- `0x10189750` interpolates four-byte values component by component.
- `0x10189810` interpolates binary32 values.
- `0x10189870` interpolates single-byte values.
- `0x10189980` interpolates world color, focus and clip values, counts, sphere parameters, sphere colors, and profile values relative to the world subrecord at `+0x4C`.
- `0x101880C0` applies background fog values, obtains world focus values, and delegates area setup to `0x10188190`.
- `0x10188190` converts weather colors, light directions, and fog distances into area parameters. Its accesses to existing area-object state do not identify additional weather fields.
- `0x10186F60` returns the active environment's character light-power value.
- `0x10186FD0` returns the active environment's background light-power value.
- `0x10186FE0` returns the world focus-far value to view setup.
- `0x10186FF0` returns the world focus-near value to view setup.
- `0x1003D9A0` reads world color, division count, sphere colors, and profile data to build the radial world sphere.
- `0x1003D640` interpolates adjacent world-sphere profile entries for that setup.

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/environment.md` (keyframe times, the zone default record, the `weat` group and weather keys, the `subl` object, draw distance and sky dome).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 23 | `ROM/0/23.DAT` | 73872 | unknown |
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 359 | `ROM/1/48.DAT` | 829456 | unknown |
| 360 | `ROM/1/49.DAT` | 739072 | unknown |
| 361 | `ROM/1/50.DAT` | 933280 | unknown |
| 362 | `ROM/1/51.DAT` | 1402336 | unknown |
| 363 | `ROM/1/52.DAT` | 730304 | unknown |
| 364 | `ROM/1/53.DAT` | 1390288 | unknown |
| 365 | `ROM/1/54.DAT` | 1384576 | unknown |
| 366 | `ROM/1/55.DAT` | 1375664 | unknown |
| 367 | `ROM/1/56.DAT` | 908432 | unknown |
| 368 | `ROM/1/57.DAT` | 1140640 | unknown |
| 369 | `ROM/1/58.DAT` | 1097312 | unknown |
| 370 | `ROM/1/59.DAT` | 994416 | unknown |
| 371 | `ROM/1/60.DAT` | 883072 | unknown |
| 372 | `ROM/0/40.DAT` | 1299696 | unknown |
| 373 | `ROM/0/40.DAT` | 1299696 | unknown |
| 374 | `ROM/1/61.DAT` | 1561040 | unknown |
| 375 | `ROM/1/62.DAT` | 1417504 | unknown |
| 376 | `ROM/1/63.DAT` | 1347328 | unknown |
| 377 | `ROM/1/64.DAT` | 1398800 | unknown |
| 378 | `ROM/1/65.DAT` | 1319632 | unknown |
| 379 | `ROM/1/66.DAT` | 1298640 | unknown |
| 380 | `ROM/1/67.DAT` | 1313712 | unknown |
| 381 | `ROM/1/68.DAT` | 1450608 | unknown |
| 382 | `ROM/1/69.DAT` | 1451728 | unknown |
| 383 | `ROM/1/70.DAT` | 1506016 | unknown |
| 384 | `ROM/1/71.DAT` | 1386160 | unknown |
| 385 | `ROM/1/72.DAT` | 1239360 | unknown |
| 386 | `ROM/1/73.DAT` | 1290592 | unknown |
| 387 | `ROM/1/74.DAT` | 1256944 | unknown |
| 388 | `ROM/1/23.DAT` | 1002272 | unknown |
| 389 | `ROM/1/45.DAT` | 696896 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 392 | `ROM9/0/2.DAT` | 2091648 | unknown |
| 393 | `ROM/1/75.DAT` | 1073024 | unknown |
| 394 | `ROM/1/76.DAT` | 1400928 | unknown |
| 395 | `ROM/1/77.DAT` | 1242144 | unknown |
| 396 | `ROM/1/78.DAT` | 796880 | unknown |
| 397 | `ROM/1/79.DAT` | 803696 | unknown |
| 398 | `ROM/1/80.DAT` | 796608 | unknown |
| 399 | `ROM/1/81.DAT` | 1142944 | unknown |
| 400 | `ROM/1/82.DAT` | 1263024 | unknown |
| 401 | `ROM/1/83.DAT` | 1395712 | unknown |
| 402 | `ROM/1/84.DAT` | 1133792 | unknown |
| 403 | `ROM/1/85.DAT` | 649328 | unknown |
| 404 | `ROM/1/86.DAT` | 703296 | unknown |

248 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
