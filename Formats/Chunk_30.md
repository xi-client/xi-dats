# Menu forms (chunk type 0x30)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 20 files under 20 file IDs, from 1 to 56166 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 94160 to 4315296 bytes |
| **Chunks** | 2609 |
<!-- xidats:generated:end info -->

## What it is

This chunk defines a menu window: its frame, selectable buttons, cursor offsets, and links to images and help text. The client registers the form when its interface resources load and looks it up by its 16-byte name. A button’s navigation links identify which selection follows each directional input. Image references point into [menu image sets](Chunk_31.md).

## Layout

All integers are little-endian. Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md). Record offsets start at each record.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct FormHeader {
    char name[16];             // +0x00
    uint8_t stored;            // +0x10
    uint8_t buttonCount;       // +0x11
    uint8_t padding[14];       // +0x12
};
struct Frame {                     // 32 bytes
    int16_t length;             // +0x00
    int16_t x;                  // +0x02
    int16_t y;                  // +0x04
    int16_t cursorX;            // +0x06
    int16_t cursorY;            // +0x08
    int16_t width;              // +0x0A
    int16_t height;             // +0x0C
    int16_t minX;               // +0x0E
    int16_t minY;               // +0x10
    uint8_t storedOpenAnim;     // +0x12
    uint8_t anchor;             // +0x13
    uint8_t resourceCount;      // +0x14
    uint8_t helpLength;         // +0x15
    uint8_t titleLength;        // +0x16
    uint8_t skipAnchorOnRestore;// +0x17
    uint8_t padding[8];         // +0x18
};
struct Button {                    // 32 bytes
    int16_t length;             // +0x00
    int16_t x;                  // +0x02
    int16_t y;                  // +0x04
    int16_t cursorX;            // +0x06
    int16_t cursorY;            // +0x08
    int16_t width;              // +0x0A
    int16_t height;             // +0x0C
    int16_t minX;               // +0x0E
    int16_t minY;               // +0x10
    int16_t number;             // +0x12
    uint8_t storedCheck;        // +0x14
    uint8_t storedPrevious;     // +0x15
    uint8_t storedNext;         // +0x16
    int8_t up;                  // +0x17
    int8_t down;                // +0x18
    int8_t right;               // +0x19
    int8_t left;                // +0x1A
    uint8_t resourceCount;      // +0x1B
    uint8_t storedCommandLength;// +0x1C
    uint8_t helpLength;         // +0x1D
    uint8_t titleLength;        // +0x1E
    uint8_t padding;            // +0x1F
};
struct ImageReference {            // 20 bytes on disk
    int16_t kind;               // +0x00
    int16_t number;             // +0x02
    char name[16];              // +0x04
};
#pragma pack(pop)
```

The payload starts with `FormHeader`, one frame record, then `buttonCount` button records. Each frame or button record includes its own variable body in `length`:

| Part within a record | Extent |
|---|---|
| Fixed header | 32 bytes. |
| Image references | `resourceCount * 20` bytes. |
| Help ID | `helpLength` ASCII bytes, then one zero byte. |
| Title ID | `titleLength` ASCII bytes, then one zero byte. |
| Padding | Zero bytes through the record’s declared `length`; the length is a multiple of 16. |

The next record starts at `recordStart + length`. Both string terminators exist even when the string length is zero. The final record ends exactly at the payload end; there is no separate chunk tail.

## Fields

The files contain 2,609 chunks in 20 physical DAT files. File-ID aliases of one path count once. They hold 13,412 buttons and 19,684 image references. All 1,168,384 payload bytes belong to the headers, referenced bodies, or their zero padding.

### FormHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `name` | `char[16]` | Form lookup name; spaces are significant. | ASCII; exactly 16 bytes, space padded; 510 distinct names. |
| 0x10 | `stored` | `uint8_t` | Stored control byte; the parser reads only the following button count. It is always 1. | `1` (2,609) |
| 0x11 | `buttonCount` | `uint8_t` | Number of following button records. | `0`; `1`; `2`; `3`; `4`; `5`; `6`; `7`; `8`; `9`; `10`; `11`; `12`; `13`; `14`; `15`; `16`; `17`; `18`; `19`; `20`; `21`; `22`; `23`; `24`; `25`; `36`; `87` buttons. |
| 0x12 | `padding` | `uint8_t[14]` | Padding. | Always 0. |

### Frame

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `length` | `int16_t` | Complete record length from its own first byte, including strings and padding. | `64`; `80`; `96`; `160`; `176` bytes; multiples of 16. |
| 0x02 | `x` | `int16_t` | Horizontal position in layout coordinates. | `0`; `16`; `32`; `100`; `128`; `130`; `136`; `142`; `160`; `176`; `200`; `226`; `244`; `256`; `270`; `288`; `290`; `292`; `303`; `314`; `321`; `368`; `381`; `384`; `440`; `448` layout pixels; integer step 1. |
| 0x04 | `y` | `int16_t` | Vertical position in layout coordinates. | `-32`; `0`; `16`; `20`; `32`; `36`; `40`; `48`; `52`; `60`; `64`; `68`; `80`; `84`; `88`; `94`; `96`; `100`; `106`; `108`; `116`; `120`; `124`; `128`; `132`; `134`; `135`; `140`; `144`; `148`; `150`; `160`; `164`; `176`; `192`; `206`; `208`; `220`; `222`; `224`; `232`; `240`; `242`; `252`; `254`; `256`; `260`; `272`; `298`; `314`; `318`; `320`; `330`; `338`; `346`; `358`; `362`; `378`; `394`; `398`; `400`; `410`; `433` layout pixels; integer step 1. |
| 0x06 | `cursorX` | `int16_t` | Cursor horizontal offset. | `-160`; `-16`; `0`; `14`; `16`; `22`; `26` layout pixels; integer step 1. |
| 0x08 | `cursorY` | `int16_t` | Cursor vertical offset. | `-2`; `0`; `2`; `4`; `14` layout pixels; integer step 1. |
| 0x0A | `width` | `int16_t` | Width of the frame or button. | `2`; `4`; `16`; `48`; `56`; `64`; `70`; `96`; `106`; `111`; `112`; `116`; `126`; `128`; `140`; `143`; `156`; `160`; `182`; `200`; `204`; `240`; `252`; `254`; `256`; `268`; `320`; `334`; `336`; `366`; `480`; `512`; `608`; `640`; `862`; `1024` layout pixels; integer step 1. |
| 0x0C | `height` | `int16_t` | Height of the frame or button. | 2 to 768 layout pixels; integer step 1. |
| 0x0E | `minX` | `int16_t` | Horizontal correction used by frame compensation or button mouse hit testing. | `-256`; `-160`; `-86`; `0`; `1`; `26`; `465`; `480` layout pixels; integer step 1. |
| 0x10 | `minY` | `int16_t` | Vertical correction used by frame compensation or button mouse hit testing. | `-224`; `-20`; `-8`; `0`; `5`; `8`; `28`; `32`; `34`; `155`; `242` layout pixels; integer step 1. |
| 0x12 | `storedOpenAnim` | `uint8_t` | PS2 FRSOURCEREC names this opening-animation selector openAnim. It is zero in every installed frame. | `0` (2,609) |
| 0x13 | `anchor` | `uint8_t` | Screen-edge anchoring mode. | 0–3 in the files; meanings and counts directly below. |
| 0x14 | `resourceCount` | `uint8_t` | Number of image references. | `1`; `2`; `6`; `7` references. |
| 0x15 | `helpLength` | `uint8_t` | ASCII help-ID length, excluding its terminator. | `0`; `1`; `2`; `3`; `4` bytes. |
| 0x16 | `titleLength` | `uint8_t` | ASCII title-ID length, excluding its terminator. | `0`; `1`; `2`; `3` bytes. |
| 0x17 | `skipAnchorOnRestore` | `uint8_t` | Nonzero skips screen-edge adjustment when restoring the form. | `0` (2,405); `1` (196); `85` (2); `94` (6) |
| 0x18 | `padding` | `uint8_t[8]` | Padding. | Always 0. |

| Value | Meaning | Records |
|---|---|---|
| `0` | Keep layout origin | 1,030 |
| `1` | Add screen-right minus 512 to X | 929 |
| `2` | Add screen-bottom minus 448 to Y | 566 |
| `3` | Apply both right and bottom adjustments | 84 |
| `4–255` | No edge adjustment | 0 |

`skipAnchorOnRestore`:

| Value | Meaning | Records |
|---|---|---|
| `0` | Apply anchor adjustment | 2,405 |
| `1` | Skip anchor adjustment | 196 |
| `85` | Skip anchor adjustment | 2 |
| `94` | Skip anchor adjustment | 6 |

Record padding: `0`; `1`; `2`; `3`; `4`; `5`; `6`; `7`; `15` bytes; always zero-filled.

### Button

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `length` | `int16_t` | Complete record length from its own first byte, including strings and padding. | `64`; `80`; `96`; `112` bytes; multiples of 16. |
| 0x02 | `x` | `int16_t` | Horizontal offset from the frame. | -242 to 778 layout pixels; integer step 1. |
| 0x04 | `y` | `int16_t` | Vertical offset from the frame. | -128 to 555 layout pixels; integer step 1. |
| 0x06 | `cursorX` | `int16_t` | Cursor horizontal offset. | `-168`; `0` layout pixels; integer step 1. |
| 0x08 | `cursorY` | `int16_t` | Cursor vertical offset. | `0` layout pixels; integer step 1. |
| 0x0A | `width` | `int16_t` | Width of the frame or button. | `10`; `12`; `15`; `16`; `18`; `23`; `24`; `28`; `32`; `33`; `34`; `40`; `42`; `44`; `45`; `46`; `48`; `51`; `54`; `56`; `57`; `58`; `59`; `60`; `63`; `64`; `68`; `70`; `72`; `73`; `77`; `79`; `80`; `82`; `84`; `86`; `88`; `94`; `96`; `99`; `100`; `102`; `104`; `105`; `106`; `108`; `110`; `112`; `118`; `120`; `128`; `132`; `142`; `143`; `144`; `166`; `172`; `184`; `192`; `256`; `320`; `336`; `356`; `366` layout pixels; integer step 1. |
| 0x0C | `height` | `int16_t` | Height of the frame or button. | `8`; `9`; `10`; `11`; `12`; `14`; `15`; `16`; `17`; `18`; `22`; `24`; `28`; `32`; `34`; `46`; `48`; `56`; `64`; `77`; `136`; `168` layout pixels; integer step 1. |
| 0x0E | `minX` | `int16_t` | Horizontal correction used by frame compensation or button mouse hit testing. | `-168`; `-16`; `-12`; `-10`; `-7`; `-2`; `-1`; `0`; `9`; `13`; `14`; `17`; `19`; `22`; `24`; `26`; `27`; `28`; `31`; `34`; `36` layout pixels; integer step 1. |
| 0x10 | `minY` | `int16_t` | Vertical correction used by frame compensation or button mouse hit testing. | `-4`; `-3`; `-2`; `-1`; `0`; `2`; `4`; `6` layout pixels; integer step 1. |
| 0x12 | `number` | `int16_t` | One-based selection number matched by navigation and command lookup. | 1 to 87 selection IDs; integer step 1. |
| 0x14 | `storedCheck` | `uint8_t` | PS2 BRSOURCEREC names this check byte chkDD. It is zero in every installed button. | `0` (13,412). |
| 0x15 | `storedPrevious` | `uint8_t` | PS2 BRSOURCEREC names this previous jump target jpBefore. It belongs to button navigation. | 0 to 255. |
| 0x16 | `storedNext` | `uint8_t` | PS2 BRSOURCEREC names this next jump target jpNext. It belongs to button navigation. | 0 to 255. |
| 0x17 | `up` | `int8_t` | Directional next-selection result; passed to the menu input handler. | -1 to 87 selection IDs; -1 suppresses the move, 0 requests selection 0. |
| 0x18 | `down` | `int8_t` | Directional next-selection result; passed to the menu input handler. | -1 to 87 selection IDs; -1 suppresses the move, 0 requests selection 0. |
| 0x19 | `right` | `int8_t` | Directional next-selection result; passed to the menu input handler. | -1 to 87 selection IDs; -1 suppresses the move, 0 requests selection 0. |
| 0x1A | `left` | `int8_t` | Directional next-selection result; passed to the menu input handler. | -1 to 87 selection IDs; -1 suppresses the move, 0 requests selection 0. |
| 0x1B | `resourceCount` | `uint8_t` | Number of image references. | `1`; `2`; `3` references. |
| 0x1C | `storedCommandLength` | `uint8_t` | PS2 BRSOURCEREC names this command-string length commandLen. Every installed value is zero. | `0` (13,412) |
| 0x1D | `helpLength` | `uint8_t` | ASCII help-ID length, excluding terminator. | `0`; `1`; `2`; `3`; `4` bytes. |
| 0x1E | `titleLength` | `uint8_t` | ASCII title-ID length, excluding terminator. | `0`; `1`; `2`; `3` bytes. |
| 0x1F | `padding` | `uint8_t` | Padding. | Always 0. |

Record padding: `0`; `1`; `2`; `3`; `4`; `5`; `6`; `7`; `8`; `10`; `12`; `15` bytes; always zero-filled.

### ImageReference

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `kind` | `int16_t` | Image selection condition; kind 6 also supplies the frame cursor. | All values and counts immediately below. |
| 0x02 | `number` | `int16_t` | Zero-based index into the named [image set](Chunk_31.md)’s shape table. | 0 to 858 shapes; integer step 1; 0 selects the first shape. |
| 0x04 | `name` | `char[16]` | Image-set lookup name; spaces are significant. | ASCII; 16 bytes, space padded; 36 distinct names, all listed below. |

| Value | Meaning | Records |
|---|---|---|
| `0` | Applies in every control state | 16,021 |
| `1` | Pressed-button appearance (state 1, held for two updates) | 105 |
| `2` | Reserved appearance for control state 7. Normal frame and button transitions never enter that state. | 15 |
| `3` | Selected-button appearance (state 3) | 75 |
| `4` | Saved default-button appearance (state 5); restored after pressing or deselection | 1,434 |
| `5` | Reserved appearance for control state 9. Normal frame and button transitions never enter that state. | 15 |
| `6` | Other control states; frame cursor source | 2,019 |
| `7–32767`, `-32768–-1` | No matching control state; skipped during shape selection | 0 |

| Name | Meaning | Records |
|---|---|---|
| `anc     anc s   ` | Image-set lookup name | 8 |
| `anc     anc2s   ` | Image-set lookup name | 112 |
| `anc     anc_auct` | Image-set lookup name | 6 |
| `anc     anc_equi` | Image-set lookup name | 76 |
| `anc     anc_item` | Image-set lookup name | 24 |
| `anc     anc_s   ` | Image-set lookup name | 1,601 |
| `anc     anc_shop` | Image-set lookup name | 6 |
| `anc     anc_trac` | Image-set lookup name | 6 |
| `anc     kaipage ` | Image-set lookup name | 116 |
| `menu    buff    ` | Image-set lookup name | 222 |
| `menu    cfilter ` | Image-set lookup name | 392 |
| `menu    comwin  ` | Image-set lookup name | 1,140 |
| `menu    evitem  ` | Image-set lookup name | 60 |
| `menu    fep     ` | Image-set lookup name | 130 |
| `menu    frames  ` | Image-set lookup name | 1,915 |
| `menu    framesde` | Image-set lookup name | 1 |
| `menu    framesfr` | Image-set lookup name | 1 |
| `menu    framesus` | Image-set lookup name | 2 |
| `menu    key1top ` | Image-set lookup name | 468 |
| `menu    key1topu` | Image-set lookup name | 174 |
| `menu    key2top ` | Image-set lookup name | 156 |
| `menu    keytops3` | Image-set lookup name | 4,282 |
| `menu    lobbyps2` | Image-set lookup name | 556 |
| `menu    lobbywin` | Image-set lookup name | 344 |
| `menu    numctrl ` | Image-set lookup name | 84 |
| `menu    prvdunge` | Image-set lookup name | 37 |
| `menu    quest   ` | Image-set lookup name | 186 |
| `menu    windowps` | Image-set lookup name | 7,501 |
| `menu    yubi    ` | Image-set lookup name | 36 |
| `screens mvcr1   ` | Image-set lookup name | 6 |
| `screens mvcr2   ` | Image-set lookup name | 6 |
| `screens mvcr3   ` | Image-set lookup name | 6 |
| `screens mvcr4   ` | Image-set lookup name | 6 |
| `screens mvcr5   ` | Image-set lookup name | 6 |
| `screens mvcr6   ` | Image-set lookup name | 6 |
| `screens sqsoft  ` | Image-set lookup name | 6 |

Names beginning `menu    frames`, `menu    comwin`, or `menu    key1top` are replaced with the client’s localized image-set name during loading. The exact name `menu    lobbyps2` becomes `menu    lobbywin`. These replacements affect the loaded copy.

### Help and title strings

These are ASCII decimal IDs rather than displayed text. Their tables use [DMsg rows](DMsg.md). An empty string or a negative ID supplies no text. Help IDs select menu-text table 14; title IDs select table 13. Each ID occupies exactly its declared byte length followed by a zero byte.

| String | Distinct strings | Length excluding terminator |
|---|---|---|
| frame help | 44 | `0`; `1`; `2`; `3`; `4` bytes |
| frame title | 105 | `0`; `1`; `2`; `3` bytes |
| button help | 693 | `0`; `1`; `2`; `3`; `4` bytes |
| button title | 68 | `0`; `1`; `2`; `3` bytes |

Frame help strings (records): Empty (15); `-1` (2,276); `109` (6); `1097` (2); `1098` (2); `1106` (4); `20` (12); `239` (6); `268` (6); `275` (6); `276` (6); `277` (6); `278` (6); `294` (6); `298` (58); `3` (30); `300` (6); `348` (6); `352` (6); `377` (6); `380` (6); `468` (6); `488` (6); `489` (6); `492` (6); `548` (6); `592` (6); `594` (6); `595` (6); `599` (6); `637` (6); `643` (6); `649` (6); `650` (6); `674` (6); `701` (6); `702` (6); `703` (6); `707` (8); `800` (6); `802` (4); `884` (4); `907` (4); `937` (4).

## Reading it

1. Find type 0x30 through the resource-header lengths.
2. Read the 32-byte form header.
3. Parse one frame and the declared buttons; each record’s length locates the next.
4. Read image references, both terminated ID strings, and zero padding for every record.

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
        if word & 0x7F == 0x30:
            b = data[pos + 16:pos + size]
            name, stored, count = struct.unpack_from("<16sBB", b)
            output(("form", name.decode("ascii"), "buttons", count))
            p = 32
            for i in range(count + 1):
                is_frame = i == 0
                fmt = "<9h6B8s" if is_frame else "<10h3B4b5B"
                row = struct.unpack_from(fmt, b, p)
                length = row[0]
                rc, hl, tl = ((row[11], row[12], row[13]) if is_frame
                              else (row[17], row[19], row[20]))
                q = p + 32
                refs = list(struct.iter_unpack("<hh16s", b[q:q+20*rc]))
                q += 20 * rc
                texts = []
                for n in (hl, tl):
                    texts.append(b[q:q+n].decode("ascii"))
                    assert b[q+n] == 0
                    q += n + 1
                assert q <= p+length <= len(b)
                assert not any(b[q:p+length])
                output(("frame" if is_frame else "button", row, refs, texts))
                p += length
            assert p == len(b)
        pos += size

if __name__ == "__main__":
    read_dat(sys.argv[1])
```

## Not known yet

Kinds 2 and 5 are reserved mappings for states 7 and 9. Normal button and frame state setters never enter those states, so these appearances have no active screen role.
PS2 BRSOURCEREC names these jpBefore and jpNext: previous and next navigation jump targets.
PS2 FRSOURCEREC names openAnim as the opening-animation selector. PS2 BRSOURCEREC names chkDD and commandLen as a check byte and command-string length. The control byte has no defined runtime operation.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the resource selected by the chunk type. |
| `0x10071EF0` | Copies the shared chunk header and payload into resource storage. |
| `0x10118520` | Registers the serialized form during resource preparation. |
| `0x10118540` | Uses the leading 16-byte form name to remove the registered form. |
| `0x1011C590` | Reads form name and button count; creates frame, buttons, and cursor. |
| `0x1011C730` | Copies bytes and advances the form-stream cursor. |
| `0x1011C930` | Reads frame header, image references, help ID, title ID, and length. |
| `0x1011CC30` | Reads the equivalent button data. |
| `0x1011CB70` | Copies image-reference fields and advances the cursor. |
| `0x1011CBA0` | Selects the frame’s cursor reference by kind. |
| `0x1011A950` | Reads frame width and height. |
| `0x1011A970` | Reads frame position and screen anchor. |
| `0x1011AAD0` | Selects frame shapes through image-reference kind, number, and name. |
| `0x1011ADF0` | Maps runtime control state to image-reference kind. |
| `0x1011AFD0` | Reads button number, position, and size. |
| `0x1011B180` | Selects button shapes through image references. |
| `0x1011A230` | Reads button minX/minY when testing mouse hits. |
| `0x1011B3B0` | Reads button cursor offsets. |
| `0x1011BCF0` | Reads frame minX for window compensation. |
| `0x1011BD10` | Reads frame minY for window compensation. |
| `0x1011BE70` | Reads skip-anchor setting, anchor, and frame geometry on restoration. |
| `0x1011C7A0` | Reads selection number and signed directional links. |
| `0x1011C820` | Checks the button number while returning its parsed command. |
| `0x1011CE90` | Uses frame cursor offsets and its kind-6 image reference. |
| `0x1011BFB0` | Returns the frame’s stored Y coordinate. |
| `0x10118D50` | Reads frame minX/minY while drawing animated menu layers. |
| `0x10121850` | Reads frame reference count and copied image names when an image set is removed. |
| `0x1011B3F0` | Resolves the copied cursor image name and shape index. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 1 | `ROM/0/1.DAT` | 3753968 |
| 2 | `ROM/0/2.DAT` | 339696 |
| 78 | `ROM/118/111.DAT` | 4060608 |
| 79 | `ROM/118/112.DAT` | 416016 |
| 92 | `ROM/216/123.DAT` | 94160 |
| 39532 | `ROM/91/15.DAT` | 3966336 |
| 39533 | `ROM/91/16.DAT` | 1342800 |
| 39534 | `ROM/108/93.DAT` | 131552 |
| 39535 | `ROM/108/94.DAT` | 131552 |
| 39536 | `ROM/108/95.DAT` | 131552 |
| 39537 | `ROM/108/96.DAT` | 131552 |
| 39538 | `ROM/108/97.DAT` | 131552 |
| 39539 | `ROM/108/98.DAT` | 131552 |
| 39540 | `ROM/108/99.DAT` | 262624 |
| 39541 | `ROM/119/50.DAT` | 1358496 |
| 39542 | `ROM/119/51.DAT` | 4315296 |
| 55745 | `ROM/176/74.DAT` | 1350432 |
| 55746 | `ROM/176/75.DAT` | 4045984 |
| 56165 | `ROM/178/13.DAT` | 1344736 |
| 56166 | `ROM/178/14.DAT` | 4017008 |
<!-- xidats:generated:end files -->
