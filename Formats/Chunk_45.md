# Character appearance attributes (chunk type 0x45)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 18909 files under 33938 file IDs, from 1300 to 109399 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 256 to 4330432 bytes |
| **Chunks** | 19699 |
<!-- xidats:generated:end info -->

## What it is

This chunk supplies model settings for footsteps, weapon motions, attachments, and size. The client applies the settings when it binds a [skeleton](Chunk_29.md) or attaches an equipment model. A chunk named `moun` instead supplies eight race-specific rotation offsets and eight motion-name digits for a mount’s rider. An attachment point is a named-purpose position carried by a model bone.

## Layout

All integers are little-endian. Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md). Record offsets start at each record.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct Appearance {                  // 16 bytes
    int8_t legMode;                  // +0x00
    int8_t materialFoot;             // +0x01
    int8_t sizeFoot;                 // +0x02
    int8_t primaryWeaponMotion;      // +0x03
    int8_t primaryWeaponInOut;       // +0x04
    int8_t isShield;                 // +0x05
    int8_t constraintId;             // +0x06
    int8_t secondaryWeaponInOut;     // +0x07
    int8_t weaponAttackSchedule;     // +0x08
    int8_t waistType;                // +0x09
    uint8_t scale[4];                // +0x0A
    int8_t rangedWeaponKind;         // +0x0E
    int8_t alternateConstraintId;    // +0x0F
};
struct MountMapping {                // 16 bytes; chunk name "moun"
    uint8_t rotationOffset[8];       // +0x00
    uint8_t motionDigit[8];          // +0x08
};
#pragma pack(pop)
```

Every payload is exactly 16 bytes. The shared chunk name selects its interpretation: `moun` is `MountMapping` when binding a mount subactor; other names use `Appearance`. There is no count, pointer, or alignment tail in the payload.

## Fields

The files contain 19,699 chunks in 18,909 physical DAT files. File-ID aliases of one path count once. Of these, 39 are `moun`; 19,660 use other names. Negative signed bytes (-128 to -1) mark absent settings during ordinary model binding; -1 is the usual saved sentinel. Scale bytes use 255 as their absent marker. The model fills unset actor settings, while an equipment component replaces the settings assigned to its slot.

Shared chunk names:

| Name | Meaning | Records |
|---|---|---|
| `inf1` | Appearance attributes | 32 |
| `inf2` | Appearance attributes | 6 |
| `inf3` | Appearance attributes | 3 |
| `info` | Appearance attributes | 19,619 |
| `moun` | Mount rider mapping | 39 |

### Appearance

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `legMode` | `int8_t` | Limb/contact mode used by footstep and water effects; equipment can also supply the main weapon’s leg mode. | All stored values and record counts immediately below. |
| 0x01 | `materialFoot` | `int8_t` | Footstep-sound variant; positive values become a digit 1–9 or letter a–z in the sound key. | All stored values and record counts immediately below. |
| 0x02 | `sizeFoot` | `int8_t` | Footstep size digit: the sound key uses ASCII `sizeFoot + 49`. | All stored values and record counts immediately below. |
| 0x03 | `primaryWeaponMotion` | `int8_t` | Index added to the race’s weapon-motion resource base. | All stored values and record counts immediately below. |
| 0x04 | `primaryWeaponInOut` | `int8_t` | Main weapon draw/sheath selector; secondary equipment copies this into the actor’s secondary selector. | All stored values and record counts immediately below. |
| 0x05 | `isShield` | `int8_t` | Shield-motion selector; also changes the noncombat motion resource offset. | All stored values and record counts immediately below. |
| 0x06 | `constraintId` | `int8_t` | Model-point key; normal model binding routes values below 121 to the primary attachment and higher values to the secondary. | All stored values and record counts immediately below. |
| 0x07 | `secondaryWeaponInOut` | `int8_t` | Stored secondary weapon selector; equipment attachment takes this actor setting from primaryWeaponInOut instead. | All stored values and record counts immediately below. |
| 0x08 | `weaponAttackSchedule` | `int8_t` | Attack-schedule selector copied from weapon equipment into its actor slot. | All stored values and record counts immediately below. |
| 0x09 | `waistType` | `int8_t` | Body/waist motion selector; body equipment replaces it. | All stored values and record counts immediately below. |
| 0x0A | `scale` | `uint8_t[4]` | Size-class percentages; slots 0–2 supply model sizes, slot 3 also selects a linked actor’s size class. | Per-slot values immediately below; 255 means unset (scale 1). Other values multiply by 0.01. |
| 0x0E | `rangedWeaponKind` | `int8_t` | Ranged-weapon scheduler selector. For a mount subactor, the same byte also supplies a height offset in hundredths of model units. | All stored values and record counts immediately below. |
| 0x0F | `alternateConstraintId` | `int8_t` | Second attachment-point selector. For a mount subactor, the same byte also supplies an extra scale percentage. | All stored values and record counts immediately below. |

`legMode`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset | 17,225 |
| `0` | Default contact mode | 1,720 |
| `1` | Foot contacts; lower notice-height point | 59 |
| `2` | Foot and hand contacts; lower notice-height point | 249 |
| `3` | Suppress ordinary water-entry/exit effects | 407 |

`materialFoot`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset | 14,641 |
| `0` | No ordinary footsteps; scheduler sound-key variant `0` | 877 |
| `1` | Sound-key variant `1` | 2,161 |
| `2` | Sound-key variant `2` | 686 |
| `3` | Sound-key variant `3` | 5 |
| `4` | Sound-key variant `4` | 113 |
| `5` | Sound-key variant `5` | 70 |
| `6` | Sound-key variant `6` | 9 |
| `7` | Sound-key variant `7` | 70 |
| `8` | Sound-key variant `8` | 133 |
| `9` | Sound-key variant `9` | 423 |
| `10` | Sound-key variant `a` | 33 |
| `11` | Sound-key variant `b` | 6 |
| `12` | Sound-key variant `c` | 2 |
| `13` | Sound-key variant `d` | 2 |
| `14` | Sound-key variant `e` | 2 |
| `15` | Sound-key variant `f` | 2 |
| `16` | Sound-key variant `g` | 2 |
| `17` | Sound-key variant `h` | 2 |
| `18` | Sound-key variant `i` | 2 |
| `19` | Sound-key variant `j` | 2 |
| `20` | Sound-key variant `k` | 45 |
| `21` | Sound-key variant `l` | 32 |
| `22` | Sound-key variant `m` | 2 |
| `23` | Sound-key variant `n` | 3 |
| `24` | Sound-key variant `o` | 13 |
| `25` | Sound-key variant `p` | 5 |
| `26` | Sound-key variant `q` | 56 |
| `27` | Sound-key variant `r` | 18 |
| `28` | Sound-key variant `s` | 0 |
| `29` | Sound-key variant `t` | 0 |
| `30` | Sound-key variant `u` | 0 |
| `31` | Sound-key variant `v` | 0 |
| `32` | Sound-key variant `w` | 0 |
| `33` | Sound-key variant `x` | 0 |
| `34` | Sound-key variant `y` | 0 |
| `35` | Sound-key variant `z` | 243 |

`sizeFoot`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset | 14,641 |
| `0` | Sound-key size digit 1 | 1,799 |
| `1` | Sound-key size digit 2 | 2,291 |
| `2` | Sound-key size digit 3 | 929 |

`primaryWeaponMotion`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset during ordinary model binding | 10,647 |
| `0` | Weapon-motion resource offset 0 | 1,954 |
| `1` | Weapon-motion resource offset 1 | 2,092 |
| `2` | Weapon-motion resource offset 2 | 1,373 |
| `3` | Weapon-motion resource offset 3 | 606 |
| `4` | Weapon-motion resource offset 4 | 665 |
| `5` | Weapon-motion resource offset 5 | 815 |
| `6` | Weapon-motion resource offset 6 | 548 |
| `7` | Weapon-motion resource offset 7 | 412 |
| `8` | Weapon-motion resource offset 8 | 374 |
| `9` | Weapon-motion resource offset 9 | 166 |
| `10` | Weapon-motion resource offset 10 | 8 |

`primaryWeaponInOut`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset during ordinary model binding | 10,647 |
| `0` | Select main draw `in10`, sheath `ot10`, and battle transitions `in 0` / `out0`; secondary equipment uses `in20` / `ot20` | 7,214 |
| `1` | Select main draw `in11`, sheath `ot11`, and battle transitions `in 1` / `out1`; secondary equipment uses `in21` / `ot21` | 1,432 |
| `2` | Select main draw `in12`, sheath `ot12`, and battle transitions `in 2` / `out2`; secondary equipment uses `in22` / `ot22` | 320 |
| `3` | Select main draw `in13`, sheath `ot13`, and battle transitions `in 3` / `out3`; secondary equipment uses `in23` / `ot23` | 47 |

`isShield`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset | 9,569 |
| `0` | No shield selector | 9,502 |
| `1` | Shield selector | 589 |

`constraintId`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset during ordinary model binding | 10,117 |
| `100` | Model-point key 100 in the [skeleton point table](Chunk_29.md); primary attachment | 13 |
| `112` | Primary attachment point 112 | 498 |
| `113` | Primary attachment point 113 | 1,404 |
| `114` | Primary attachment point 114 | 842 |
| `115` | Primary attachment point 115 | 349 |
| `116` | Primary attachment point 116 | 585 |
| `117` | Primary attachment point 117 | 281 |
| `118` | Primary attachment point 118 | 1,343 |
| `119` | Primary attachment point 119 | 333 |
| `120` | Primary attachment point 120 | 434 |
| `121` | Secondary attachment point 121 | 1,313 |
| `122` | Secondary attachment point 122 | 812 |
| `123` | Secondary attachment point 123 | 574 |
| `124` | Secondary attachment point 124 | 273 |
| `125` | Secondary attachment point 125 | 489 |

`secondaryWeaponInOut`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset during ordinary model binding | 19,647 |
| `100` | Displayed by debug text; normal model binding does not copy this byte | 13 |

`weaponAttackSchedule`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset during ordinary model binding | 19,647 |
| `100` | No special branch for 100. It is copied with the attack-schedule selector; animation playback does not read the copied selector. | 13 |

`waistType`:

| Value | Meaning | Records |
|---|---|---|
| `-1` | Unset during ordinary model binding | 15,959 |
| `0` | No paired appearance-motion resource | 222 |
| `1` | First paired appearance-motion resource variant | 873 |
| `2` | Second paired appearance-motion resource variant | 2,593 |
| `100` | Select the second paired motion variant; indexed motion lookups use variant index 99 | 13 |

`scale[0]`: `10`; `20`; `30`; `35`; `37`; `40`; `45`; `50`; `53`; `55`; `58`; `60`; `65`; `70`; `75`; `77`; `80`; `82`; `85`; `87`; `88`; `89`; `90`; `92`; `94`; `95`; `97`; `100`; `101`; `105`; `106`; `108`; `115`; `120`; `125`; `130`; `140`; `150`; `160`; `170`; `180`; `200`; `250`; `254`; `255` percent; 255 is unset.

`scale[1]`: `11`; `30`; `40`; `45`; `50`; `53`; `55`; `60`; `65`; `70`; `75`; `80`; `84`; `85`; `87`; `89`; `90`; `92`; `93`; `94`; `95`; `96`; `97`; `100`; `101`; `105`; `110`; `111`; `113`; `115`; `120`; `125`; `130`; `140`; `150`; `160`; `170`; `175`; `180`; `185`; `200`; `215`; `250`; `254`; `255` percent; 255 is unset.

`scale[2]`: `13`; `40`; `45`; `50`; `53`; `60`; `65`; `70`; `75`; `80`; `85`; `89`; `90`; `92`; `94`; `95`; `97`; `100`; `101`; `105`; `110`; `112`; `115`; `116`; `118`; `120`; `125`; `130`; `135`; `140`; `145`; `150`; `155`; `160`; `165`; `175`; `180`; `185`; `200`; `220`; `225`; `235`; `250`; `254`; `255` percent; 255 is unset.

`scale[3]`: `0`; `1`; `15`; `40`; `50`; `53`; `55`; `60`; `65`; `70`; `75`; `80`; `85`; `89`; `90`; `95`; `97`; `100`; `101`; `105`; `106`; `110`; `115`; `120`; `121`; `125`; `130`; `135`; `140`; `150`; `151`; `160`; `165`; `170`; `180`; `192`; `200`; `220`; `225`; `250`; `254`; `255` percent; 255 is unset.

`rangedWeaponKind`:

| Value | Meaning | Records |
|---|---|---|
| `-126` | Unset during ordinary model binding; raw mount value 130 | 1 |
| `-116` | Unset during ordinary model binding; raw mount value 140 | 2 |
| `-106` | Unset during ordinary model binding; raw mount value 150 | 1 |
| `-96` | Unset during ordinary model binding; raw mount value 160 | 1 |
| `-56` | Unset during ordinary model binding; raw mount value 200 | 1 |
| `-1` | Unset during ordinary model binding | 18,650 |
| `0` | Select ranged schedules `lc00` / `ls00` before the mode remapping below | 10 |
| `1` | Select ranged schedules `lc01` / `ls01` before the mode remapping below | 121 |
| `2` | Select ranged schedules `lc02` / `ls02` before the mode remapping below | 112 |
| `3` | Select ranged schedules `lc03` / `ls03` before the mode remapping below | 295 |
| `4` | Select ranged schedules `lc04` / `ls04` before the mode remapping below | 51 |
| `5` | Select ranged schedules `lc05` / `ls05` before the mode remapping below | 44 |
| `6` | Select ranged schedules `lc06` / `ls06` before the mode remapping below | 348 |
| `8` | Select ranged schedules `lc08` / `ls08` before the mode remapping below | 8 |
| `11` | Select ranged schedules `lc11` / `ls11` before the mode remapping below | 15 |

`alternateConstraintId`:

| Value | Meaning | Records |
|---|---|---|
| `-106` | Unset during ordinary model binding; raw mount value 150 | 1 |
| `-1` | Unset during ordinary model binding | 19,617 |
| `50` | Primary attachment point 50 | 1 |
| `60` | Primary attachment point 60 | 1 |
| `65` | Primary attachment point 65 | 1 |
| `75` | Primary attachment point 75 | 1 |
| `80` | Primary attachment point 80 | 3 |
| `90` | Primary attachment point 90 | 3 |
| `100` | Model-point key 100 in the [skeleton point table](Chunk_29.md); primary attachment | 24 |
| `120` | Primary attachment point 120 | 4 |
| `125` | Secondary attachment point 125 | 4 |

### Accepted selector ranges

The client accepts nonnegative signed-byte selectors from 0 to 127. The tables list every stored value and the special branches. Remaining values follow these rules:

| Field | Remaining values | Meaning | Records |
|---|---|---|---|
| legMode | 4 to 127 | Foot contacts; ordinary notice-height point and water handling. | 0 |
| materialFoot | 36 to 127 | Sound-key byte is value + 87, rather than a letter. | 0 |
| sizeFoot | 3 to 127 | Sound-key byte is value + 49; no special size behavior. | 0 |
| primaryWeaponMotion | 11 to 127 | Index added to the selected race/hand motion-file base. | 0 |
| primaryWeaponInOut | 4 to 127 | Final name byte is value + ASCII 0; the same draw/sheath naming rule applies. | 0 |
| isShield | 2 to 127 | Noncombat motion-file offset is value + 1. | 0 |
| rangedWeaponKind | 7, 9, 10, 12 to 127 | Decimal kind in the ranged schedule name, with the mode remapping below. | 0 |

All negative signed-byte values are absent settings during ordinary model binding. For mount overrides, reinterpret the last two bytes as unsigned: 0 to 254 are hundredths of height or percent scale; 255 leaves the setting unchanged.

### Scheduler names

The draw/sheath selector becomes the final digit of `in1N`/`ot1N` for the main weapon and `in2N`/`ot2N` for the secondary weapon. Negative actor selectors use digit 0. Battle-in and battle-out names use `in N` and `outN`, where `N` is the main selector digit.

Ranged-kind selectors become two decimal digits in `lcNN` or `lsNN`. A scheduler mode of 1 maps kinds above 2 to `00`; mode 2 selects `11` for kind 11 and `10` otherwise. Other modes use the nonnegative kind directly.

A nonnegative weapon-motion index selects `raceMotionBase + index`; for example, 0 selects the first weapon-motion file and 1 the next. The offsets name files, not weapon categories. A nonnegative attachment key selects the skeleton model-point entry with that key; for example, keys 112 and 121 are distinct attachment points. The named purposes of individual points are not encoded here.

### Scale and mount overrides

Ordinary size lookup treats scale bytes as unsigned percentages and maps 255 to 1. For chair race 7, the primary and secondary scales use slots 0 and 1. Race 8 uses slots 2 and 3. These chair lookups interpret each byte as signed before multiplying by 0.01, so 255 gives -0.01. Other races give 1. During mount-subactor binding, non-255 bytes at +0x0E and +0x0F also copy as unsigned height-hundredths and scale-percent overrides.

### Equipment slots

Slot 2 takes `waistType`. Slot 5 takes foot material and size. Slot 6 takes main weapon motion, draw/sheath, attachment, attack schedule, and leg mode. Slot 7 takes secondary draw/sheath from the resource’s primary selector, plus attachment and attack schedule; it takes primary weapon motion for a secondary weapon, or the shield selector for a shield. Slot 8 takes ranged weapon kind. A `moun` record on a mount subactor instead copies both eight-byte mapping arrays. One pose path uses the copied primary constraint byte directly as a bone-matrix index; the normal constraint-pair path resolves it through the model-point table.

### MountMapping

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `rotationOffset` | `uint8_t[8]` | Per-race rider Y-rotation offset; multiply by approximately 0.0245917 radians. | Each entry’s full set is directly below; 255 means zero rotation. |
| 0x08 | `motionDigit` | `uint8_t[8]` | Per-race rider motion-name digit. | Each entry’s full set is directly below; 255 means digit 0. |

For both arrays, races 0 and 1 select entry 0; races 2–8 select entries 1–7. Races 9 and above produce zero. Rotation bytes 0 to 254 multiply by 0.0245917 radians per step (about 1.409 degrees); 255 gives zero instead. Motion bytes 0 to 254 supply the numeric motion-name digit; 255 gives 0 instead. The files use only the values below.

| Entry | Races | Rotation byte (records) | Motion digit (records) |
|---|---|---|---|
| 0 | 0, 1 | `0` (33); `3` (2); `15` (1); `48` (1); `127` (2) | `2` (6); `3` (5); `5` (2); `6` (26) |
| 1 | 2 | `0` (32); `15` (1); `64` (1); `127` (2); `236` (1); `255` (2) | `2` (6); `3` (6); `5` (2); `6` (25) |
| 2 | 3 | `0` (33); `5` (2); `6` (1); `32` (1); `127` (2) | `2` (4); `3` (8); `5` (2); `6` (25) |
| 3 | 4 | `0` (28); `2` (2); `5` (2); `64` (1); `113` (1); `127` (1); `236` (1); `240` (2); `250` (1) | `2` (5); `3` (8); `5` (2); `6` (24) |
| 4 | 5 | `0` (36); `127` (2); `236` (1) | `2` (2); `3` (12); `5` (2); `6` (23) |
| 5 | 6 | `0` (36); `127` (2); `236` (1) | `2` (2); `3` (12); `5` (2); `6` (23) |
| 6 | 7 | `0` (34); `64` (1); `127` (2); `236` (1); `252` (1) | `2` (6); `3` (9); `5` (2); `6` (22) |
| 7 | 8 | `0` (37); `127` (1); `236` (1) | `1` (1); `2` (7); `3` (9); `5` (2); `6` (19); `7` (1) |

## Reading it

1. Find type 0x45 through the resource-header lengths.
2. Read the four-byte shared chunk name and exactly 16 payload bytes.
3. Use `MountMapping` for `moun` on a mount subactor; otherwise read the signed attributes and unsigned scale bytes.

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
        if word & 0x7F == 0x45:
            b = data[pos + 16:pos + size]
            assert len(b) == 16
            name = data[pos:pos+4]
            if name == b"moun":
                output((name, "rotation offsets", list(b[:8]), "motion digits", list(b[8:])))
            else:
                values = struct.unpack("<10b4B2b", b)
                output((name, "attributes", values[:10], "scales", values[10:14],
                        "ranged kind", values[14], "alternate attachment", values[15]))
        pos += size

if __name__ == "__main__":
    read_dat(sys.argv[1])
```

## Not known yet

Weapon-motion selectors are race-relative resource offsets. No complete physical weapon-category naming map is established.
PS2 KzCib names waistType as waist_type and secondaryWeaponInOut as inout_wep1. These are body-motion and secondary draw/sheath selectors.
Value 100 has no dedicated behavior. It is retained in actor attack-schedule slots, but playback does not read those copied slots.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource selected by the chunk type. |
| `0x10071EF0` | Copies the shared chunk header and payload into resource storage. |
| `0x10021DD0` | Displays appearance fields and scales. |
| `0x100CF300` | Applies normal attributes or mount mapping while binding a model. |
| `0x100D0C40` | Copies equipment-slot attributes into actor settings. |
| `0x10022120` | Converts a copied scale byte from percent. |
| `0x10022270` | Copies eight mount rotation bytes. |
| `0x10022300` | Copies eight mount motion digits. |
| `0x100222B0` | Converts a race-selected mount rotation byte to radians. |
| `0x10022340` | Reads a race-selected mount motion digit. |
| `0x100D2F20` | Uses copied weapon-motion and shield selectors to choose motion resources. |
| `0x100D4CB0` | Uses copied limb mode, foot material, and size for footsteps and water contacts. |
| `0x1005E3C0` | Returns copied ranged weapon kind for scheduler names. |
| `0x100580B0` | Builds scheduler names from copied footstep, draw/sheath, and ranged-kind selectors. |
| `0x100D6760` | Uses copied leg mode to select the notice-height point. |
| `0x100D6850` | Tests copied leg mode and foot size for the normal-blend condition. |
| `0x100CF840` | Copies four scale bytes when binding a skeleton. |
| `0x10022190` | Reads the first signed chair race-scale byte. |
| `0x100221E0` | Reads the second signed chair race-scale byte. |
| `0x1005E380` | Returns copied footstep material. |
| `0x1005E390` | Returns copied footstep size. |
| `0x1005E3A0` | Returns copied main draw/sheath selector. |
| `0x1005E3B0` | Returns copied secondary draw/sheath selector. |
| `0x100D2FC0` | Uses main draw/sheath selector for the battle-in schedule name. |
| `0x100D2FE0` | Uses main draw/sheath selector for the battle-out schedule name. |
| `0x100CD630` | Uses waist type while adding queued motions. |
| `0x100D26D0` | Uses waist type for magic or technique motion resources. |
| `0x100D2B00` | Uses waist type for ranged-subactor motion resources. |
| `0x100D2CB0` | Uses waist type for chair motion resources. |
| `0x100D2060` | Uses waist type for pending event motion resources. |
| `0x100D1D70` | Uses waist type for emote resources. |
| `0x100D2550` | Uses waist type for paired motion resources. |
| `0x100D2310` | Uses waist type for event motion variants. |
| `0x100D28F0` | Uses waist type for current-state paired motions. |
| `0x100D2E60` | Uses waist and weapon-motion selectors to resolve motion IDs. |
| `0x100CBED0` | Uses leg mode during actor drawing and water effects. |
| `0x1002A140` | Uses copied primary/secondary attachment selectors during pose evaluation. |
| `0x1002A380` | Uses copied attachment selector for a special bone matrix. |
| `0x10022380` | Converts copied mount scale override from percent. |
| `0x100223B0` | Converts copied mount height override from hundredths of model units. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 1300 | `ROM/3/2.DAT` | 543424 |
| 1304 | `ROM/3/2.DAT` | 543424 |
| 1308–1332 (25 files) | `ROM/97/58.DAT` to `ROM/3/6.DAT` | 76720 to 1494672 |
| 1336–1337 (2 files) | `ROM/3/10.DAT` to `ROM/3/11.DAT` | 225136 to 251104 |
| 1342 | `ROM/3/16.DAT` | 254416 |
| 1345–1347 (3 files) | `ROM/3/19.DAT` to `ROM/3/21.DAT` | 225136 to 276880 |
| 1360–1379 (20 files) | `ROM/3/34.DAT` to `ROM/3/53.DAT` | 147936 to 352080 |
| 1381–1383 (3 files) | `ROM/3/55.DAT` to `ROM/3/57.DAT` | 214064 to 381552 |
| 1385–1414 (30 files) | `ROM/3/59.DAT` to `ROM/3/88.DAT` | 177008 to 314368 |
| 1418–1419 (2 files) | `ROM/3/92.DAT` to `ROM/3/93.DAT` | 206544 to 208960 |
| 1422 | `ROM/3/96.DAT` | 174208 |
| 1426–1432 (7 files) | `ROM/3/100.DAT` to `ROM/3/106.DAT` | 164912 to 308368 |
| 1434–1435 (2 files) | `ROM/3/108.DAT` to `ROM/3/109.DAT` | 180880 to 180880 |
| 1438–1444 (7 files) | `ROM/3/112.DAT` to `ROM/3/118.DAT` | 194704 to 220272 |
| 1446–1455 (10 files) | `ROM/3/120.DAT` to `ROM/4/1.DAT` | 203952 to 369488 |
| 1458 | `ROM/4/4.DAT` | 197152 |
| 1462–1474 (13 files) | `ROM/4/8.DAT` to `ROM/4/20.DAT` | 175072 to 366848 |
| 1478–1483 (6 files) | `ROM/4/24.DAT` to `ROM/4/29.DAT` | 164848 to 201408 |
| 1489–1490 (2 files) | `ROM/4/35.DAT` to `ROM/4/36.DAT` | 129136 to 210320 |
| 1493–1494 (2 files) | `ROM/4/39.DAT` to `ROM/4/40.DAT` | 209696 to 225136 |
| 1499–1529 (31 files) | `ROM/4/45.DAT` to `ROM/4/75.DAT` | 251344 to 541520 |
| 1531–1534 (4 files) | `ROM/4/77.DAT` to `ROM/4/80.DAT` | 268816 to 363408 |
| 1536–1537 (2 files) | `ROM/4/82.DAT` to `ROM/4/83.DAT` | 225136 to 287440 |
| 1539 | `ROM/4/85.DAT` | 225136 |
| 1541–1660 (120 files) | `ROM/4/87.DAT` to `ROM/128/78.DAT` | 5424 to 1158896 |
| 1664–1749 (86 files) | `ROM/5/33.DAT` to `ROM/5/82.DAT` | 76816 to 1256192 |
| 1751–1752 (2 files) | `ROM/5/84.DAT` to `ROM/136/16.DAT` | 132320 to 661344 |
| 1755 | `ROM/5/88.DAT` | 764480 |
| 1761 | `ROM/5/94.DAT` | 765440 |
| 1767–1768 (2 files) | `ROM/5/100.DAT` to `ROM/5/101.DAT` | 663680 to 764768 |
| 1776–1811 (36 files) | `ROM/5/109.DAT` to `ROM/6/16.DAT` | 419216 to 942224 |
| 1816–1817 (2 files) | `ROM/288/84.DAT` to `ROM/288/85.DAT` | 846976 to 1300432 |
| 1823–1824 (2 files) | `ROM/313/36.DAT` to `ROM/313/37.DAT` | 5712 to 290480 |
| 1826–1852 (27 files) | `ROM/258/57.DAT` to `ROM/6/53.DAT` | 5424 to 1623520 |
| 1864 | `ROM/6/54.DAT` | 325424 |
| 1869–1912 (44 files) | `ROM/9/90.DAT` to `ROM/6/94.DAT` | 320672 to 2064032 |
| 1914–1916 (3 files) | `ROM/6/96.DAT` to `ROM/6/98.DAT` | 468384 to 470848 |
| 1918 | `ROM/6/100.DAT` | 470848 |
| 1920–1922 (3 files) | `ROM/6/102.DAT` to `ROM/6/104.DAT` | 469360 to 469600 |
| 1924–1925 (2 files) | `ROM/6/106.DAT` to `ROM/6/107.DAT` | 471040 to 472096 |
| 1927–2059 (133 files) | `ROM/6/109.DAT` to `ROM/130/107.DAT` | 5424 to 769664 |
| 2061–2101 (41 files) | `ROM/130/108.DAT` to `ROM/7/82.DAT` | 72832 to 1850944 |
| 2103–2111 (9 files) | `ROM/7/84.DAT` to `ROM/7/92.DAT` | 246032 to 415008 |
| 2118–2127 (10 files) | `ROM/7/99.DAT` to `ROM/7/108.DAT` | 166336 to 339760 |
| 2130–2141 (12 files) | `ROM/7/111.DAT` to `ROM/7/122.DAT` | 179728 to 401184 |
| 2148–2149 (2 files) | `ROM/8/1.DAT` to `ROM/8/2.DAT` | 196752 to 221744 |
| 2154–2155 (2 files) | `ROM/8/7.DAT` to `ROM/8/8.DAT` | 218512 to 222016 |
| 2160–2169 (10 files) | `ROM/8/13.DAT` to `ROM/8/22.DAT` | 171792 to 186336 |
| 2173–2181 (9 files) | `ROM/8/26.DAT` to `ROM/8/34.DAT` | 202000 to 230928 |
| 2222 | `ROM/8/75.DAT` | 374144 |
| 2230 | `ROM/8/83.DAT` | 364672 |
| 2254–2257 (4 files) | `ROM/8/107.DAT` to `ROM/8/110.DAT` | 157776 to 171824 |
| 2261 | `ROM/92/101.DAT` | 86528 |
| 2263–2264 (2 files) | `ROM/156/120.DAT` to `ROM/156/121.DAT` | 408976 to 418640 |
| 2269 | `ROM/241/93.DAT` | 89152 |
| 2271–2276 (6 files) | `ROM/97/88.DAT` to `ROM/123/12.DAT` | 198640 to 426336 |
| 2278 | `ROM/142/99.DAT` | 166288 |
| 2280–2287 (8 files) | `ROM/142/101.DAT` to `ROM/151/30.DAT` | 11648 to 382496 |
| 2294–2298 (5 files) | `ROM/155/103.DAT` to `ROM/165/88.DAT` | 70064 to 633136 |
| 2300–2304 (5 files) | `ROM/9/5.DAT` to `ROM3/5/23.DAT` | 481248 to 612032 |
| 2309–2311 (3 files) | `ROM/9/12.DAT` to `ROM/9/14.DAT` | 469600 to 523024 |
| 2315 | `ROM/9/18.DAT` | 482256 |
| 2319 | `ROM/9/22.DAT` | 538976 |
| 2344–2392 (49 files) | `ROM3/7/93.DAT` to `ROM/9/51.DAT` | 46784 to 3695280 |
| 2396–2460 (65 files) | `ROM/9/56.DAT` to `ROM3/10/45.DAT` | 5424 to 3115120 |
| 2470–2479 (10 files) | `ROM3/10/55.DAT` to `ROM/150/14.DAT` | 5424 to 956912 |
| 2482–2508 (27 files) | `ROM/151/126.DAT` to `ROM2/22/54.DAT` | 343952 to 1180800 |
| 2511–2513 (3 files) | `ROM2/22/57.DAT` to `ROM2/22/59.DAT` | 443824 to 445168 |
| 2517 | `ROM2/22/63.DAT` | 443824 |
| 2521–2523 (3 files) | `ROM2/22/67.DAT` to `ROM2/22/69.DAT` | 443824 to 445456 |
| 2525–2526 (2 files) | `ROM2/22/71.DAT` to `ROM2/22/72.DAT` | 444576 to 444576 |
| 2530–2531 (2 files) | `ROM2/22/76.DAT` to `ROM2/22/77.DAT` | 446320 to 446528 |
| 2533 | `ROM2/22/79.DAT` | 446528 |
| 2539–2540 (2 files) | `ROM2/22/85.DAT` to `ROM/148/93.DAT` | 307840 to 494400 |
| 2542–2551 (10 files) | `ROM/148/95.DAT` to `ROM2/22/97.DAT` | 107744 to 500656 |
| 2554–2555 (2 files) | `ROM2/22/100.DAT` to `ROM2/22/101.DAT` | 629264 to 629264 |
| 2559–2563 (5 files) | `ROM2/22/105.DAT` to `ROM/159/26.DAT` | 465376 to 630512 |
| 2565–2615 (51 files) | `ROM2/22/111.DAT` to `ROM/162/48.DAT` | 72816 to 2457536 |
| 2618–2635 (18 files) | `ROM2/23/36.DAT` to `ROM2/23/53.DAT` | 553712 to 663424 |
| 2637–2638 (2 files) | `ROM2/23/55.DAT` to `ROM/159/32.DAT` | 663424 to 664720 |
| 2640–2681 (42 files) | `ROM3/10/61.DAT` to `ROM3/10/80.DAT` | 5424 to 1243056 |
| 2683 | `ROM/190/125.DAT` | 496752 |
| 2687–2692 (6 files) | `ROM/170/57.DAT` to `ROM/170/62.DAT` | 204224 to 273584 |
| 2699–2705 (7 files) | `ROM/4/127.DAT` to `ROM2/16/32.DAT` | 199168 to 245680 |
| 2707–2718 (12 files) | `ROM2/23/60.DAT` to `ROM2/23/71.DAT` | 230880 to 382496 |
| 2720–2726 (7 files) | `ROM/217/60.DAT` to `ROM2/16/13.DAT` | 231200 to 301136 |
| 2728 | `ROM2/16/15.DAT` | 361232 |
| 2730–2737 (8 files) | `ROM2/16/17.DAT` to `ROM2/16/24.DAT` | 194624 to 283808 |
| 2741–2757 (17 files) | `ROM/261/56.DAT` to `ROM3/5/112.DAT` | 17024 to 1921776 |
| 2759–2774 (16 files) | `ROM3/5/114.DAT` to `ROM3/8/28.DAT` | 194624 to 506720 |
| 2778–2783 (6 files) | `ROM3/10/98.DAT` to `ROM3/10/103.DAT` | 199168 to 210256 |
| 7072 | `ROM/27/82.DAT` | 1686976 |
| 7368–7623 (256 files) | `ROM/28/7.DAT` to `ROM/227/66.DAT` | 51520 to 99040 |
| 8110 | `ROM/238/109.DAT` | 43856 |
| 8112 | `ROM/218/126.DAT` | 43856 |
| 8115 | `ROM/263/53.DAT` | 39648 |
| 8136–8862 (727 files) | `ROM/28/116.DAT` to `ROM/241/113.DAT` | 256 to 42960 |
| 8864–9572 (709 files) | `ROM/378/112.DAT` to `ROM/386/99.DAT` | 256 to 45216 |
| 9574–9671 (98 files) | `ROM/387/88.DAT` to `ROM/31/80.DAT` | 256 to 14368 |
| 10248 | `ROM/32/58.DAT` | 1678320 |
| 10544–10799 (256 files) | `ROM/32/111.DAT` to `ROM/227/117.DAT` | 53120 to 122000 |
| 11286 | `ROM/238/114.DAT` | 42496 |
| 11301 | `ROM/263/3.DAT` | 38176 |
| 11312–12038 (727 files) | `ROM/33/92.DAT` to `ROM/241/118.DAT` | 256 to 42160 |
| 12040–12748 (709 files) | `ROM/378/113.DAT` to `ROM/386/101.DAT` | 256 to 45216 |
| 12750–12847 (98 files) | `ROM/387/89.DAT` to `ROM/36/56.DAT` | 256 to 14368 |
| 13424 | `ROM/37/31.DAT` | 2016880 |
| 13720–13975 (256 files) | `ROM/37/83.DAT` to `ROM/228/40.DAT` | 55312 to 123376 |
| 14462 | `ROM/238/119.DAT` | 44000 |
| 14464 | `ROM/219/68.DAT` | 44000 |
| 14467 | `ROM/263/70.DAT` | 39664 |
| 14488–15214 (727 files) | `ROM/38/61.DAT` to `ROM/241/123.DAT` | 256 to 43264 |
| 15216–15782 (567 files) | `ROM/378/114.DAT` to `ROM/41/23.DAT` | 256 to 45216 |
| 15784–15924 (141 files) | `ROM/41/23.DAT` to `ROM/386/103.DAT` | 256 to 44464 |
| 15926–16023 (98 files) | `ROM/387/90.DAT` to `ROM/41/23.DAT` | 256 to 14368 |
| 16600 | `ROM/42/4.DAT` | 1841056 |
| 16896–17151 (256 files) | `ROM/42/56.DAT` to `ROM/228/91.DAT` | 53216 to 97568 |
| 17638 | `ROM/238/124.DAT` | 42256 |
| 17653 | `ROM/264/1.DAT` | 39904 |
| 17664–18390 (727 files) | `ROM/43/34.DAT` to `ROM/242/0.DAT` | 256 to 42576 |
| 18392–19100 (709 files) | `ROM/378/115.DAT` to `ROM/386/105.DAT` | 256 to 45216 |
| 19102–19199 (98 files) | `ROM/387/91.DAT` to `ROM/45/124.DAT` | 256 to 14368 |
| 19776 | `ROM/46/93.DAT` | 1688832 |
| 20072–20327 (256 files) | `ROM/47/17.DAT` to `ROM/229/14.DAT` | 33984 to 82768 |
| 20814 | `ROM/239/1.DAT` | 29824 |
| 20816 | `ROM/219/76.DAT` | 29536 |
| 20819 | `ROM/263/72.DAT` | 26560 |
| 20829 | `ROM/264/3.DAT` | 23280 |
| 20840–21566 (727 files) | `ROM/47/123.DAT` to `ROM/242/5.DAT` | 256 to 36880 |
| 21568–22137 (570 files) | `ROM/378/116.DAT` to `ROM/121/61.DAT` | 256 to 45216 |
| 22140–22276 (137 files) | `ROM/50/85.DAT` to `ROM/386/107.DAT` | 256 to 40304 |
| 22278–22375 (98 files) | `ROM/387/92.DAT` to `ROM/50/85.DAT` | 256 to 14368 |
| 23176 | `ROM/51/89.DAT` | 1921856 |
| 23472–23727 (256 files) | `ROM/52/13.DAT` to `ROM/230/50.DAT` | 52944 to 103024 |
| 24214 | `ROM/239/6.DAT` | 42976 |
| 24229 | `ROM/264/5.DAT` | 38720 |
| 24240–24966 (727 files) | `ROM/52/119.DAT` to `ROM/242/10.DAT` | 256 to 42432 |
| 24968–25676 (709 files) | `ROM/378/117.DAT` to `ROM/386/109.DAT` | 256 to 45216 |
| 25678–25775 (98 files) | `ROM/387/93.DAT` to `ROM/55/81.DAT` | 256 to 14368 |
| 26352 | `ROM/56/59.DAT` | 2059024 |
| 26648–26903 (256 files) | `ROM/56/111.DAT` to `ROM/229/66.DAT` | 55552 to 98352 |
| 27390 | `ROM/239/11.DAT` | 47952 |
| 27392 | `ROM/219/83.DAT` | 47904 |
| 27395 | `ROM/263/74.DAT` | 41280 |
| 27416–28142 (727 files) | `ROM/57/89.DAT` to `ROM/242/15.DAT` | 256 to 43104 |
| 28144–28852 (709 files) | `ROM/378/118.DAT` to `ROM/386/111.DAT` | 256 to 45216 |
| 28854–28951 (98 files) | `ROM/387/94.DAT` to `ROM/60/51.DAT` | 256 to 14368 |
| 29912 | `ROM/61/58.DAT` | 70192 |
| 30304 | `ROM/61/85.DAT` | 91168 |
| 30696 | `ROM/61/110.DAT` | 69600 |
| 39275–39276 (2 files) | `ROM/90/56.DAT` to `ROM/211/25.DAT` | 244608 to 304320 |
| 39283–39290 (8 files) | `ROM/5/71.DAT` to `ROM/5/77.DAT` | 76816 to 219568 |
| 41199–41669 (471 files) | `ROM/31/26.DAT` to `ROM/31/26.DAT` | 592 to 40912 |
| 41671–41710 (40 files) | `ROM/378/119.DAT` to `ROM/142/14.DAT` | 10576 to 24288 |
| 42479–42949 (471 files) | `ROM/36/2.DAT` to `ROM/36/2.DAT` | 592 to 40912 |
| 42951–42990 (40 files) | `ROM/378/120.DAT` to `ROM/142/22.DAT` | 10576 to 24288 |
| 43759–44229 (471 files) | `ROM/40/97.DAT` to `ROM/40/97.DAT` | 416 to 40912 |
| 44231–44270 (40 files) | `ROM/378/121.DAT` to `ROM/142/30.DAT` | 10576 to 24288 |
| 45039–45509 (471 files) | `ROM/45/70.DAT` to `ROM/45/70.DAT` | 592 to 40912 |
| 45511–45550 (40 files) | `ROM/378/122.DAT` to `ROM/142/38.DAT` | 10576 to 24288 |
| 46319–46789 (471 files) | `ROM/50/31.DAT` to `ROM/50/31.DAT` | 592 to 40912 |
| 46791–46830 (40 files) | `ROM/378/123.DAT` to `ROM/142/46.DAT` | 10576 to 24288 |
| 47599–48069 (471 files) | `ROM/55/27.DAT` to `ROM/55/27.DAT` | 592 to 40912 |
| 48071–48110 (40 files) | `ROM/378/124.DAT` to `ROM/142/54.DAT` | 10576 to 24288 |
| 48879–49349 (471 files) | `ROM/59/125.DAT` to `ROM/59/125.DAT` | 592 to 40912 |
| 49351–49390 (40 files) | `ROM/378/125.DAT` to `ROM/142/62.DAT` | 10576 to 24288 |
| 51447–51465 (19 files) | `ROM/216/42.DAT` to `ROM/301/99.DAT` | 100880 to 573920 |
| 51467 | `ROM/304/111.DAT` | 254640 |
| 51469–51470 (2 files) | `ROM/304/113.DAT` to `ROM/306/117.DAT` | 220608 to 222112 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51796–51841 (46 files) | `ROM/184/39.DAT` to `ROM4/2/18.DAT` | 5424 to 665648 |
| 51843–51850 (8 files) | `ROM4/2/20.DAT` to `ROM4/2/27.DAT` | 108864 to 378976 |
| 51875–51897 (23 files) | `ROM/202/44.DAT` to `ROM4/7/126.DAT` | 5424 to 1154656 |
| 51915–51920 (6 files) | `ROM4/8/16.DAT` to `ROM4/8/21.DAT` | 5424 to 1119072 |
| 51931–51938 (8 files) | `ROM4/8/32.DAT` to `ROM4/8/39.DAT` | 5424 to 2013120 |
| 51958–51962 (5 files) | `ROM4/12/0.DAT` to `ROM4/12/4.DAT` | 5424 to 2106864 |
| 51969–51977 (9 files) | `ROM4/12/11.DAT` to `ROM4/12/19.DAT` | 5424 to 1407728 |
| 51988–52001 (14 files) | `ROM4/12/30.DAT` to `ROM4/12/43.DAT` | 5424 to 1153504 |
| 52008–52027 (20 files) | `ROM4/12/50.DAT` to `ROM/249/62.DAT` | 5424 to 1607680 |
| 52030–52084 (55 files) | `ROM/258/91.DAT` to `ROM4/12/103.DAT` | 5424 to 1628912 |
| 52088–52141 (54 files) | `ROM/250/62.DAT` to `ROM/239/70.DAT` | 5424 to 4095296 |
| 52158–52165 (8 files) | `ROM4/13/2.DAT` to `ROM4/13/9.DAT` | 5424 to 1733536 |
| 52200–52235 (36 files) | `ROM4/13/44.DAT` to `ROM/280/84.DAT` | 5424 to 1541600 |
| 52266–52271 (6 files) | `ROM4/13/79.DAT` to `ROM/162/110.DAT` | 5424 to 1446096 |
| 52276 | `ROM/162/115.DAT` | 586368 |
| 52281 | `ROM/162/120.DAT` | 634208 |
| 52286 | `ROM/162/125.DAT` | 559312 |
| 52292–52297 (6 files) | `ROM/168/22.DAT` to `ROM/169/45.DAT` | 132784 to 168752 |
| 52307–52345 (39 files) | `ROM/306/65.DAT` to `ROM5/6/23.DAT` | 5424 to 1300560 |
| 52349–52473 (125 files) | `ROM5/6/27.DAT` to `ROM/286/97.DAT` | 5424 to 4330432 |
| 52475–52476 (2 files) | `ROM5/7/25.DAT` to `ROM5/7/26.DAT` | 717520 to 944272 |
| 52479 | `ROM5/7/29.DAT` | 568704 |
| 52482–52518 (37 files) | `ROM5/7/32.DAT` to `ROM/222/87.DAT` | 5424 to 2167264 |
| 52520–52589 (70 files) | `ROM/212/44.DAT` to `ROM5/8/65.DAT` | 7200 to 1472336 |
| 52591–52594 (4 files) | `ROM5/8/67.DAT` to `ROM5/8/70.DAT` | 258784 to 356288 |
| 52596–52665 (70 files) | `ROM5/8/72.DAT` to `ROM/4/127.DAT` | 8320 to 4032416 |
| 52667–52668 (2 files) | `ROM/172/68.DAT` to `ROM8/0/63.DAT` | 164416 to 177376 |
| 52671–52710 (40 files) | `ROM/241/86.DAT` to `ROM/263/55.DAT` | 27840 to 2167264 |
| 52712–52715 (4 files) | `ROM/267/58.DAT` to `ROM/288/107.DAT` | 45776 to 209168 |
| 52720–52721 (2 files) | `ROM/286/103.DAT` to `ROM/372/19.DAT` | 89152 to 89152 |
| 52725–52736 (12 files) | `ROM/309/3.DAT` to `ROM/313/68.DAT` | 65168 to 637008 |
| 52739–52741 (3 files) | `ROM/320/79.DAT` to `ROM/322/125.DAT` | 30512 to 423488 |
| 52743–52774 (32 files) | `ROM/328/76.DAT` to `ROM/384/122.DAT` | 14608 to 1209472 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–52970 (176 files) | `ROM9/0/28.DAT` to `ROM9/1/75.DAT` | 5424 to 2220288 |
| 52972–52975 (4 files) | `ROM9/1/77.DAT` to `ROM9/1/80.DAT` | 651152 to 2082064 |
| 52988–53161 (174 files) | `ROM9/1/93.DAT` to `ROM/289/72.DAT` | 5424 to 1380176 |
| 53163 | `ROM/293/49.DAT` | 667552 |
| 53165–53184 (20 files) | `ROM/302/88.DAT` to `ROM/311/1.DAT` | 149536 to 2167264 |
| 53201–53209 (9 files) | `ROM/313/33.DAT` to `ROM/318/23.DAT` | 222176 to 1300560 |
| 53211–53263 (53 files) | `ROM/320/103.DAT` to `ROM/380/27.DAT` | 109808 to 3687392 |
| 55295–55296 (2 files) | `ROM/169/11.DAT` to `ROM/372/29.DAT` | 135600 to 135600 |
| 55305–55312 (8 files) | `ROM/169/14.DAT` to `ROM/169/14.DAT` | 13072 to 13728 |
| 55329–55330 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55339–55346 (8 files) | `ROM/169/23.DAT` to `ROM/169/23.DAT` | 13072 to 13728 |
| 55363–55364 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55373–55380 (8 files) | `ROM/169/32.DAT` to `ROM/169/32.DAT` | 13072 to 13728 |
| 55397–55398 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55407–55414 (8 files) | `ROM/170/43.DAT` to `ROM/170/43.DAT` | 13072 to 13728 |
| 55431–55432 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55441–55448 (8 files) | `ROM/170/51.DAT` to `ROM/170/51.DAT` | 13008 to 13664 |
| 63387–63450 (64 files) | `ROM/229/100.DAT` to `ROM/28/8.DAT` | 54384 to 132416 |
| 63579–63770 (192 files) | `ROM/229/106.DAT` to `ROM/307/122.DAT` | 256 to 75968 |
| 63835–63898 (64 files) | `ROM/229/110.DAT` to `ROM/32/112.DAT` | 53136 to 125344 |
| 64027–64218 (192 files) | `ROM/229/116.DAT` to `ROM/308/3.DAT` | 256 to 75968 |
| 64283–64346 (64 files) | `ROM/229/120.DAT` to `ROM/37/84.DAT` | 54544 to 133792 |
| 64475–64666 (192 files) | `ROM/229/126.DAT` to `ROM/308/12.DAT` | 256 to 75968 |
| 64731–64794 (64 files) | `ROM/230/2.DAT` to `ROM/42/57.DAT` | 53552 to 126656 |
| 64923–65114 (192 files) | `ROM/230/8.DAT` to `ROM/308/21.DAT` | 256 to 75968 |
| 65179–65242 (64 files) | `ROM/230/12.DAT` to `ROM/307/54.DAT` | 35952 to 87104 |
| 65371–65562 (192 files) | `ROM/230/18.DAT` to `ROM/308/30.DAT` | 256 to 75968 |
| 65627–65690 (64 files) | `ROM/230/83.DAT` to `ROM/52/14.DAT` | 53616 to 132448 |
| 65819–66010 (192 files) | `ROM/230/89.DAT` to `ROM/308/39.DAT` | 256 to 75968 |
| 66075–66138 (64 files) | `ROM/230/22.DAT` to `ROM/56/112.DAT` | 57264 to 138464 |
| 66267–67354 (1088 files) | `ROM/230/28.DAT` to `ROM/59/125.DAT` | 256 to 75968 |
| 71503–71682 (180 files) | `ROM/268/15.DAT` to `ROM/28/8.DAT` | 53104 to 163664 |
| 71690–71694 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71696–71707 (12 files) | `ROM/383/63.DAT` to `ROM/28/8.DAT` | 53424 to 59168 |
| 71710–71714 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71716–71758 (43 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 72026 | `ROM/282/8.DAT` | 41280 |
| 72175 | `ROM/374/56.DAT` | 43856 |
| 72271–72350 (80 files) | `ROM/268/21.DAT` to `ROM/28/117.DAT` | 256 to 38192 |
| 72352–72450 (99 files) | `ROM/28/117.DAT` to `ROM/383/15.DAT` | 256 to 36560 |
| 72452 | `ROM/28/117.DAT` | 18336 |
| 72455 | `ROM/28/117.DAT` | 18336 |
| 72457–72462 (6 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72464–72475 (12 files) | `ROM/383/78.DAT` to `ROM/28/117.DAT` | 15088 to 20704 |
| 72478–72481 (4 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 72484–72665 (182 files) | `ROM/28/117.DAT` to `ROM/349/24.DAT` | 10640 to 74000 |
| 72669–72686 (18 files) | `ROM/354/95.DAT` to `ROM/357/46.DAT` | 14080 to 30240 |
| 72688–72782 (95 files) | `ROM/353/4.DAT` to `ROM/369/81.DAT` | 10000 to 66640 |
| 73039–73218 (180 files) | `ROM/277/66.DAT` to `ROM/32/112.DAT` | 53120 to 160800 |
| 73226–73230 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73232–73243 (12 files) | `ROM/383/88.DAT` to `ROM/32/112.DAT` | 53136 to 60704 |
| 73246–73250 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73252–73294 (43 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73563 | `ROM/282/11.DAT` | 39248 |
| 73711 | `ROM/374/61.DAT` | 42496 |
| 73807–73886 (80 files) | `ROM/277/82.DAT` to `ROM/33/93.DAT` | 256 to 36064 |
| 73888–73986 (99 files) | `ROM/33/93.DAT` to `ROM/383/16.DAT` | 256 to 33968 |
| 73988 | `ROM/33/93.DAT` | 17024 |
| 73991 | `ROM/33/93.DAT` | 17024 |
| 73993–73998 (6 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 74000–74011 (12 files) | `ROM/383/103.DAT` to `ROM/33/93.DAT` | 15280 to 19600 |
| 74014–74017 (4 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 74020–74201 (182 files) | `ROM/33/93.DAT` to `ROM/349/26.DAT` | 10640 to 74000 |
| 74205–74222 (18 files) | `ROM/354/96.DAT` to `ROM/357/51.DAT` | 14080 to 30240 |
| 74224–74318 (95 files) | `ROM/353/5.DAT` to `ROM/369/91.DAT` | 10000 to 66640 |
| 74575–74754 (180 files) | `ROM/277/92.DAT` to `ROM/37/84.DAT` | 54544 to 165520 |
| 74762–74766 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74768–74779 (12 files) | `ROM/383/113.DAT` to `ROM/37/84.DAT` | 55312 to 62800 |
| 74782–74786 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74788–74830 (43 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 75098 | `ROM/282/14.DAT` | 41056 |
| 75247 | `ROM/374/66.DAT` | 44000 |
| 75343–75422 (80 files) | `ROM/277/108.DAT` to `ROM/38/62.DAT` | 256 to 38576 |
| 75424–75522 (99 files) | `ROM/38/62.DAT` to `ROM/383/17.DAT` | 256 to 38704 |
| 75524 | `ROM/38/62.DAT` | 17744 |
| 75527 | `ROM/38/62.DAT` | 17744 |
| 75529–75534 (6 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75536–75547 (12 files) | `ROM/384/0.DAT` to `ROM/38/62.DAT` | 15936 to 21152 |
| 75550–75553 (4 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 75556–75737 (182 files) | `ROM/38/62.DAT` to `ROM/349/28.DAT` | 10640 to 74000 |
| 75741–75758 (18 files) | `ROM/354/97.DAT` to `ROM/357/56.DAT` | 14080 to 30240 |
| 75760–75854 (95 files) | `ROM/353/6.DAT` to `ROM/369/101.DAT` | 10000 to 66640 |
| 76111–76290 (180 files) | `ROM/277/118.DAT` to `ROM/42/57.DAT` | 53216 to 163200 |
| 76298–76302 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76304–76315 (12 files) | `ROM/384/10.DAT` to `ROM/42/57.DAT` | 53552 to 61712 |
| 76318–76322 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76324–76366 (43 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76635 | `ROM/282/17.DAT` | 41424 |
| 76783 | `ROM/374/71.DAT` | 42256 |
| 76879–76958 (80 files) | `ROM/278/6.DAT` to `ROM/43/35.DAT` | 256 to 35696 |
| 76960–77058 (99 files) | `ROM/43/35.DAT` to `ROM/383/18.DAT` | 256 to 35856 |
| 77060 | `ROM/43/35.DAT` | 17296 |
| 77063 | `ROM/43/35.DAT` | 17296 |
| 77065–77070 (6 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 77072–77083 (12 files) | `ROM/384/25.DAT` to `ROM/43/35.DAT` | 15360 to 20816 |
| 77086–77089 (4 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 77092–77273 (182 files) | `ROM/43/35.DAT` to `ROM/349/30.DAT` | 10640 to 74000 |
| 77277–77294 (18 files) | `ROM/354/98.DAT` to `ROM/357/61.DAT` | 14080 to 30240 |
| 77296–77390 (95 files) | `ROM/353/7.DAT` to `ROM/369/111.DAT` | 10000 to 66640 |
| 77647–77826 (180 files) | `ROM/278/16.DAT` to `ROM/47/18.DAT` | 33984 to 130176 |
| 77834–77838 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77840–77851 (12 files) | `ROM/384/35.DAT` to `ROM/47/18.DAT` | 33984 to 42864 |
| 77854–77858 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77860–77902 (43 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 78170–78171 (2 files) | `ROM/282/22.DAT` to `ROM/282/23.DAT` | 23552 to 24672 |
| 78319 | `ROM/374/76.DAT` | 29824 |
| 78415–78494 (80 files) | `ROM/278/32.DAT` to `ROM/47/124.DAT` | 256 to 32800 |
| 78496–78594 (99 files) | `ROM/47/124.DAT` to `ROM/383/19.DAT` | 256 to 33600 |
| 78596 | `ROM/47/124.DAT` | 11408 |
| 78599 | `ROM/47/124.DAT` | 11408 |
| 78601–78606 (6 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78608–78619 (12 files) | `ROM/384/50.DAT` to `ROM/47/124.DAT` | 9648 to 15328 |
| 78622–78625 (4 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 78628–78809 (182 files) | `ROM/47/124.DAT` to `ROM/349/32.DAT` | 10640 to 74000 |
| 78813–78830 (18 files) | `ROM/354/99.DAT` to `ROM/357/68.DAT` | 14080 to 30240 |
| 78832–78926 (95 files) | `ROM/353/8.DAT` to `ROM/369/121.DAT` | 10000 to 66640 |
| 79183–79362 (180 files) | `ROM/278/42.DAT` to `ROM/52/14.DAT` | 53584 to 166976 |
| 79370–79374 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79376–79387 (12 files) | `ROM/384/60.DAT` to `ROM/52/14.DAT` | 53616 to 60256 |
| 79390–79394 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79396–79438 (43 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79707 | `ROM/282/26.DAT` | 40208 |
| 79855 | `ROM/374/81.DAT` | 42976 |
| 79951–80030 (80 files) | `ROM/278/58.DAT` to `ROM/52/120.DAT` | 256 to 36576 |
| 80032–80130 (99 files) | `ROM/52/120.DAT` to `ROM/383/20.DAT` | 256 to 37008 |
| 80132 | `ROM/52/120.DAT` | 17536 |
| 80135 | `ROM/52/120.DAT` | 17536 |
| 80137–80142 (6 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80144–80155 (12 files) | `ROM/384/75.DAT` to `ROM/52/120.DAT` | 15488 to 20848 |
| 80158–80161 (4 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 80164–80345 (182 files) | `ROM/52/120.DAT` to `ROM/349/34.DAT` | 10640 to 74000 |
| 80349–80366 (18 files) | `ROM/354/100.DAT` to `ROM/357/73.DAT` | 14080 to 30240 |
| 80368–80462 (95 files) | `ROM/353/9.DAT` to `ROM/370/3.DAT` | 10000 to 66640 |
| 80719–80898 (180 files) | `ROM/278/68.DAT` to `ROM/56/112.DAT` | 55616 to 174032 |
| 80906–80910 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80912–80923 (12 files) | `ROM/384/85.DAT` to `ROM/56/112.DAT` | 57264 to 63728 |
| 80926–80930 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80932–80974 (43 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 81242 | `ROM/282/29.DAT` | 43120 |
| 81391 | `ROM/374/86.DAT` | 47952 |
| 81487–81566 (80 files) | `ROM/278/84.DAT` to `ROM/57/90.DAT` | 256 to 37152 |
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
| 83696–83790 (95 files) | `ROM/353/17.DAT` to `ROM/59/125.DAT` | 592 to 66640 |
| 87815 | `ROM9/0/1.DAT` | 543424 |
| 98819–98850 (32 files) | `ROM/326/49.DAT` to `ROM/28/8.DAT` | 54384 to 101488 |
| 98915–98946 (32 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 256 to 28624 |
| 98979–99010 (32 files) | `ROM/326/50.DAT` to `ROM/32/112.DAT` | 53136 to 101792 |
| 99075–99106 (32 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 256 to 28368 |
| 99139–99170 (32 files) | `ROM/326/51.DAT` to `ROM/37/84.DAT` | 55312 to 103872 |
| 99235–99266 (32 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 256 to 29168 |
| 99299–99330 (32 files) | `ROM/326/52.DAT` to `ROM/42/57.DAT` | 53552 to 106608 |
| 99395–99426 (32 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 256 to 26384 |
| 99459–99490 (32 files) | `ROM/326/53.DAT` to `ROM/372/56.DAT` | 56752 to 97472 |
| 99555–99586 (32 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 256 to 26304 |
| 99619–99650 (32 files) | `ROM/326/55.DAT` to `ROM/52/14.DAT` | 53616 to 116112 |
| 99715–99746 (32 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 256 to 28560 |
| 99779–99810 (32 files) | `ROM/326/56.DAT` to `ROM/56/112.DAT` | 57264 to 113648 |
| 99875–100028 (154 files) | `ROM/57/90.DAT` to `ROM/310/13.DAT` | 256 to 2131392 |
| 100035–100071 (37 files) | `ROM/341/100.DAT` to `ROM/365/29.DAT` | 13552 to 1177296 |
| 100073–100077 (5 files) | `ROM/369/24.DAT` to `ROM/369/7.DAT` | 339344 to 520048 |
| 100079–100099 (21 files) | `ROM/369/59.DAT` to `ROM/380/3.DAT` | 47520 to 1460800 |
| 100507–100519 (13 files) | `ROM/321/64.DAT` to `ROM/378/110.DAT` | 5776 to 53440 |
| 101739–101806 (68 files) | `ROM/345/47.DAT` to `ROM/352/115.DAT` | 47168 to 1106304 |
| 101809–101904 (96 files) | `ROM/352/118.DAT` to `ROM/384/107.DAT` | 40208 to 2489872 |
| 102705–102737 (33 files) | `ROM/351/100.DAT` to `ROM/372/17.DAT` | 50240 to 548352 |
| 102739–102743 (5 files) | `ROM/375/105.DAT` to `ROM/384/109.DAT` | 206624 to 483536 |
| 102768 | `ROM/351/104.DAT` | 222080 |
| 103026–103088 (63 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 103218–103280 (63 files) | `ROM/28/117.DAT` to `ROM/28/117.DAT` | 18336 to 18336 |
| 103346–103408 (63 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 103538–103600 (63 files) | `ROM/33/93.DAT` to `ROM/33/93.DAT` | 17024 to 17024 |
| 103666–103728 (63 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 103858–103920 (63 files) | `ROM/38/62.DAT` to `ROM/38/62.DAT` | 17744 to 17744 |
| 103986–104048 (63 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 104178–104240 (63 files) | `ROM/43/35.DAT` to `ROM/43/35.DAT` | 17296 to 17296 |
| 104306–104368 (63 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 104498–104560 (63 files) | `ROM/47/124.DAT` to `ROM/47/124.DAT` | 11408 to 11408 |
| 104626–104688 (63 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 104818–104880 (63 files) | `ROM/52/120.DAT` to `ROM/52/120.DAT` | 17536 to 17536 |
| 104946–105008 (63 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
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

</details>
<!-- xidats:generated:end files -->
