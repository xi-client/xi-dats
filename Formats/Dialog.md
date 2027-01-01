# Dialog and message text

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1293 files under 1293 file IDs, from 6121 to 86222 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 4 to 2268292 bytes |
<!-- xidats:generated:end info -->

## What it is

These files hold message templates: NPC dialogue, event choices, battle messages, names and system notices.
The client loads zone dialogue on zone entry and requests extra message files when an event selects them.
Records combine text with instructions that insert names and numbers, choose grammatical forms, set colours and pause dialogue.
[Event scripts](ZoneEvents.md) select message numbers and supply parameters; [entity names](EntityNames.md), [item information](ItemInfo.md) and [localized strings](XiString.md) supply inserted text.

## Layout

All integers are little-endian.
The first four bytes are plain.
In the 1,284 marked files, every following byte is stored XORed with `0x80`.
Two unmarked, one-message variants store their bodies directly; they are described below.
Unless a variant is named, ranges and counts refer to the 1,284 marked tables.
Array bounds below are derived values, not extra fields stored in the file.

```cpp
struct DialogFilePrefix {
    uint8_t payloadLengthLE[3]; // +0x00: unsigned 24-bit length, excluding this prefix
    uint8_t descrambleMarker;  // +0x03: 0x10 XOR body, 0x00 plain body
};
struct DialogOffset {
    uint32_t recordStart;       // +0x00 within each table entry: relative to file offset 4
};
struct DialogRecord {
    uint8_t encodedText[messageByteCount]; // +0x00: encoded units, including final 0x00
};
struct TaggedControl {
    uint8_t opcode;             // +0x00: 0x01
    uint8_t payloadLength;      // +0x01: tag plus argument bytes
    uint8_t tag;                // +0x02: language-specific or shared operation
    uint8_t arguments[payloadLength - 1]; // +0x03: encoded operands
};
struct SimpleControl {
    uint8_t opcode;             // +0x00: operation from the simple-control table
    uint8_t arguments[argumentByteCount]; // +0x01: operation-specific; may be absent
};
struct ExtendedControl {
    uint8_t escape;             // +0x00: 0x7F
    uint8_t selector;           // +0x01: operation from the extended-control table
    uint8_t arguments[argumentByteCount]; // +0x02: operation-specific; may be absent
};
struct ColourControl {
    uint8_t opcode;             // +0x00: 0x1E inline colour, 0x1F line/message kind
    uint8_t colour;             // +0x01: colour selector or message kind
};
```

1. Prefix occupies file offsets `0..3`.
2. Decode the body beginning at file offset `4`.
3. Its first `uint32_t`, `T`, is both offset-table byte length and the start of record 0 relative to offset `4`.
4. Read `N = T / 4` table entries, including that first word. There is no separate count and no end-offset sentinel.
5. Entry `i` starts at `4 + recordStart[i]`. Read encoded units until a standalone `00` ends the message.

Preserve table order: it defines message numbers.
Offsets need not increase: 20 files contain 51 adjacent decreases.
3 files contain 21 repeated offsets beyond their first occurrence.
For an extraction bound, use the next **greater distinct** start, or EOF for the greatest start.
That bound includes bytes after the message terminator; it is not the message's text length.

## Fields

There are 11,518,467 indexed messages in 1,284 files, totalling 1,300,408,604 file bytes.

### DialogFilePrefix

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | payloadLengthLE | uint8_t[3] | Byte length after the four-byte prefix | 1,040 to 2,268,288 bytes; always file length − 4; step 4 |
| 0x03 | descrambleMarker | uint8_t | Selects body XOR | `0x10` in all 1,284 marked files; `0` in the two unmarked variants; client clears `0x10` to `0` after decoding |

The length is `b[0] | (b[1] << 8) | (b[2] << 16)`.
This is a byte length; its low byte is not a format tag.
The client uses the supplied file byte length for the XOR loop at `0x1008A980`.
A marker other than `0x10` leaves the supplied buffer unchanged.

### DialogOffset

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | recordStart | uint32_t | Byte offset from the beginning of the decoded body at file offset 4 | 384 to 2,268,174 bytes; byte alignment; every start lies in the record area |

The first entry is `4 × N`, so its value is 384 to 77,652 bytes in the files.
Files contain 96 to 19,413 entries.
The greatest valid message index is `N − 1`; `0x10096340` returns that index, not the entry count.
The greatest valid indices in these files range from 95 to 19,412.
Message numbers are zero-based table indices, separate from the event-message **file** numbers below.

### DialogRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | encodedText | uint8_t[messageByteCount] | Text and controls ending in a standalone 00 | 1 to 1,478 bytes including terminator, in single-byte steps; 549,086 distinct encoded messages; 165 empty messages |

File sizes are 1,044 to 2,268,292 bytes and are multiples of four.
Physical spans between distinct starts are 2 to 8,945 bytes.
Message starts and message lengths have no four-byte alignment requirement.

A `00` inside a counted operand is an argument, not a terminator.
A high-bit text byte and its following byte stay together, even when that following byte resembles a control.
Most terminated messages have a stored `07` before the next start; 11,498,283 indexed spans have exactly that suffix.
Other suffixes include spaces, extra text and final zero padding.
Preserve those bytes when editing an existing file.

### Text encoding

Text uses the client's Shift-JIS-based byte encoding, with ASCII and two-byte Japanese glyphs.
It also has extra glyphs and a custom `85 xx` character map for European letters and punctuation.
For example, `85 C3` represents `ä` and `85 DB` represents `ü`.
`0x1011F460` applies that map after code-page-932 conversion.
A plain UTF-8 decoder is unsuitable; plain CP932 also misses those custom characters.
The records contain 3,178 distinct high-bit byte pairs, occurring 140,046,002 times as text units.

### Control fields

Controls have no alignment or padding between fields.
Their byte lengths below include the opcode and all counted arguments, but exclude a following bracket list.

#### TaggedControl

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | TaggedControl.opcode | uint8_t | Begin counted, tagged control | `0x01` × 1,562,606 |
| 0x01 | TaggedControl.payloadLength | uint8_t | Number of bytes occupied by tag and arguments | `1` × 243,423; `2` × 11,252; `3` × 154,322; `4` × 988; `5` × 688,092; `6` × 150,589; `8` × 142,895; `9` × 170,860; `11` × 185 |
| 0x02 | TaggedControl.tag | uint8_t | Select language-specific or shared operation | Full set and counts in tagged-control table |
| 0x03 | TaggedControl.arguments | uint8_t[L−1] | Encoded B and W operands in the order shown below | 0 to 10 bytes; stored byte values `80..FF`; reference slots and literals below |

#### SimpleControl

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | SimpleControl.opcode | uint8_t | Select simple operation | Full set and counts in simple-control table |
| 0x01 | SimpleControl.arguments | uint8_t[K] | Raw bytes, not tagged B/W operands | Absent, 1 byte, or 2 bytes; full observed values below |

#### ExtendedControl

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | ExtendedControl.escape | uint8_t | Begin extended control | `0x7F` × 13,902,241 |
| 0x01 | ExtendedControl.selector | uint8_t | Select extended operation | Full set and counts in extended-control table |
| 0x02 | ExtendedControl.arguments | uint8_t[K] | Raw bytes, not tagged B/W operands | Absent, 1 byte, or 2 bytes; full observed values below |

#### ColourControl

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | ColourControl.opcode | uint8_t | Choose inline colour or line/message kind | `0x1E` × 12,728; `0x1F` × 137,781 |
| 0x01 | ColourControl.colour | uint8_t | Selector passed to colour lookup | Full set and counts in colour-control table |

`E[p]` means signed 32-bit event parameter p; `M[p]` means unsigned 32-bit pending-message parameter p.
`E[0..7]` copy event `Work_Zone[2..9]`; `E[8..39]` copy `Work_Zone_1700[0..31]`.

`B` and `W` are encoded operands yielding an 8-bit value or a signed 16-bit value.
An operand tag with bit `0x40` set takes one byte: bits `0..5` select a parameter pointer.
Slots `0..39` refer to `E[0..39]`; slots `40..44` refer to `M[0..4]`.
Slot `45` is local-player gender: `0 = female`, `1 = male`.
Slots `46` and `47` are source and target name gender.
German uses `0 = masculine`, `1 = feminine`, `2 = neuter`; other languages use `0 = not feminine`, `1 = feminine`.
Otherwise low six tag bits `1` introduce two seven-bit payload groups for B; `2` introduce three groups for W.
Groups are least significant first; the result is truncated to the destination width.
Bit `0x80` is set on every stored operand tag; the byte and word decoders ignore it.

The inline forms occupy three and four bytes respectively.
The stored operand tags and reference slots are listed after the control tables.

For a plural choice, English and German choose the plural option when the value differs from 1.
Japanese and French choose it when the value exceeds 1.
Bracket choices use `[first/second/…]`; selection copies one option and consumes the whole list.
The counted bytes of a tagged control end before its following bracket list.

Counts below include every indexed message and every stored branch, even a branch that a runtime choice skips.
They exclude table bytes, operand bytes, high-bit character trails and bytes after the message terminator.
Repeated references count once per table entry; counts describe stored messages, not executions.

### Simple controls

| Byte | Bytes | Arguments | Meaning | Occurrences |
|---|---|---|---|---|
| `00` | 1 | none | End message | 11,518,467 |
| `02` | 3 | signed little-endian int16 x | Set event-window horizontal coordinate; units below | 240 |
| `03` | 3 | signed little-endian int16 y | Set vertical coordinate and apply both coordinates; units below | 240 |
| `05` | 2 | byte p; M[p] is record index | Insert skill-name record | 1,314 |
| `07` | 1 | none | Line break; separates query-menu header and choices or consecutive choices | 10,554,808 |
| `08` | 1 | none | Insert local player name | 47,631 |
| `09` | 1 | none | Insert the actor name selected by the message context | 2,027 |
| `0A` | 2 | byte p | Print signed decimal E[p] | 9,619,886 |
| `0B` | 1 | none | Begin query-menu choices | 117,180 |
| `0C` | 2 | byte p, then [choice0/choice1/…] | Select bracketed choice E[p] | 3,790,195 |
| `0D` | 2 | byte p | Play sound M[p] | 2 |
| `0E` | 2 | byte p | Play sound E[p] | 74 |
| `10` | 2 | byte p | Insert spell name M[p] | 239 |
| `11` | 2 | byte p | Insert spell name E[p] | 1,254 |
| `12` | 2 | byte p | Print M[p], with money-number grouping in German and French | 1,677 |
| `13` | 2 | byte selector: 0 recovery, 1 confirmation | Open local target death/recovery prompt | 3 |
| `14` | 2 | byte p | Print M[p] seconds as hours:minutes:seconds | 12 |
| `15` | 1 | none | Soft hyphen; hidden unless selected as a word-break point | 3,661,217 |
| `16` | 2 | byte p | Insert localized string M[p]; ids ≥256 use system-message records with id−256 | 196 |
| `17` | 2 | byte motion index | Start selected actor motion | 44 |
| `18` | 2 | byte member number | Insert party member name; 0 selects the local player | 12,592 |
| `19` | 2 | byte slot | Insert party member name from zero-based slot 0..19 | 1,482 |
| `1A` | 2 | byte p | Insert localized string E[p]; ids ≥256 use system-message records with id−256 | 2 |
| `1C` | 2 | byte name slot | Insert saved name: 0..3 event names, 4 source, 5 target | 19,949 |
| `1D` | 1 | none | Insert source actor facing direction, from eight compass sectors | 4 |

Coordinates `x` and `y` are pixel offsets from the menu anchor when nonnegative.
In the files, `x` has nine values: `80, 82, 86, 87, 92, 94, 97, 100, 135` pixels.
The four `y` values are `34, 80, 180, 340` pixels.
The client also accepts negative values as percentages of the window width or height.
For negative `x`, the pixel offset is `−176 − trunc(x × width / 100)`.
For negative `y`, it is `−32 − trunc(y × height / 100)`.
The menu anchor is added after this conversion.

| Value | Meaning | Records |
|---|---|---|
| 0 | Open the death/recovery prompt when the local player is the target. | 3 |
| 1 | Open the confirmation prompt when the local player is the target. | 0 |
| 2 to 255 | No effect. | 0 |

#### Motion index: simple control `17`

The client accepts indices `0..21`. Each tag selects an actor action scheduler: a named sequence of actor actions.
The four-character names below identify those sequences; index 0 selects `exp0`, for example.

| Value | Meaning | Records |
|---|---|---|
| 0 | Request motion `exp0` | 12 |
| 1 | Request motion `exp1` | 4 |
| 2 | Request motion `gak0` | 0 |
| 3 | Request motion `gak1` | 0 |
| 4 | Request motion `job0` | 4 |
| 5 | Request motion `job1` | 0 |
| 6 | Request motion `hap0` | 8 |
| 7 | Request motion `hap1` | 0 |
| 8 | Request motion `new0` | 4 |
| 9 | Request motion `new1` | 0 |
| 10 | Request motion `tlk0` | 8 |
| 11 | Request motion `tlk1` | 0 |
| 12 | Request motion `dan0` | 0 |
| 13 | Request motion `dae0` | 0 |
| 14 | Request motion `dan1` | 0 |
| 15 | Request motion `dae1` | 0 |
| 16 | Request motion `dan2` | 0 |
| 17 | Request motion `dae2` | 0 |
| 18 | Request motion `dan3` | 4 |
| 19 | Request motion `dae3` | 0 |
| 20 | Request motion `daz0` | 0 |
| 21 | Request the first actor action scheduler (zero tag) | 0 |

### Tagged controls: `01 L tag …`

Elision drops a vowel before another vowel, as in French `le` becoming `l’`.
Use the file's language for tags below `80`; tags `81..8A` have the same meaning in each language.
The table includes client-handled tags with zero occurrences.
For variable lengths, each length is followed by its occurrence count.

| Sequence | Bytes | Arguments and meaning | Occurrences |
|---|---|---|---|
| `01 L 01` | 3 | **EN:** queue indefinite article<br>**DE:** queue definite article<br>**FR:** queue definite article le/la/les, with elision | 129,960 (EN 17,700; DE 93,939; FR 18,321) |
| `01 L 02` | 3 | **EN:** queue definite article<br>**DE:** queue indefinite article or quantifier<br>**FR:** queue indefinite article un/une/des | 96,378 (EN 1; DE 16,025; FR 80,352) |
| `01 L 03` | 3 × 4,450; 7 × 561 | **EN:** W: E[W] as a number, or indefinite article for 1<br>**DE:** queue strong adjective ending<br>**FR:** queue de, contracted with following article | 5,011 (EN 561; FR 4,450) |
| `01 L 04` | 3 × 2,855; 7 × 20 | **EN:** W: M[W] as a number, or indefinite article for 1<br>**DE:** queue article-dependent adjective ending<br>**FR:** queue à, contracted with following article | 2,875 (EN 20; DE 2,730; FR 125) |
| `01 L 05` | 2 + L | **DE:** queue linked adjective ending<br>**FR:** queue en, contracted with following article | 0 |
| `01 L 06` | 3 | **DE:** queue declined dies- form<br>**FR:** queue ce/cette/cet/ces | 3,169 (DE 929; FR 2,240) |
| `01 L 07` | 3 | **DE:** queue declined jen- form<br>**FR:** queue mon/ma/mes | 67 (FR 67) |
| `01 L 08` | 3 | **DE:** queue declined solch- form<br>**FR:** queue ton/ta/tes | 153 (FR 153) |
| `01 L 09` | 3 | **DE:** defer text flush<br>**FR:** queue son/sa/ses | 2,924 (DE 2,883; FR 41) |
| `01 L 0A` | 3 × 327; 7 × 8 | **JP:** W: DAT-row text selected by event parameter E[W]<br>**DE:** queue article-dependent dies- ending<br>**FR:** queue que/qu' | 335 (JP 8; DE 153; FR 174) |
| `01 L 10` | 3 | **JP:** source entity name<br>**EN:** source entity name with noun grammar | 1,051 (JP 516; EN 535) |
| `01 L 11` | 3 | **JP:** target entity name<br>**EN:** target entity name with noun grammar | 1,087 (JP 538; EN 549) |
| `01 L 12` | 7 | **JP:** W: item name for literal item id W<br>**EN:** W: DAT noun for E[W] | 3,325 (JP 2,597; EN 728) |
| `01 L 13` | 7 | **JP:** W: item name for E[W]<br>**EN:** W: localized-manager noun for M[W] | 296,771 (JP 296,728; EN 43) |
| `01 L 14` | 7 | **JP:** W: item name for M[W]<br>**EN:** W: localized-manager name for M[W] | 148 (JP 126; EN 22) |
| `01 L 15` | 7 | **JP:** W: dictionary noun for literal id W<br>**EN:** W: singular DAT-row noun for E[W] | 937 (JP 929; EN 8) |
| `01 L 16` | 7 | **JP:** W: dictionary noun for E[W]<br>**EN:** W: plural DAT-row noun for E[W] | 26,003 (JP 26,002; EN 1) |
| `01 L 17` | 7 | **JP:** W: dictionary noun for M[W]<br>**EN:** W: message-table word for E[W] | 2,775 (JP 4; EN 2,771) |
| `01 L 18` | 7 | **JP:** W: DAT string for E[W]<br>**EN:** W: message-table entry for E[W] | 6,216 (JP 729; EN 5,487) |
| `01 L 19` | 4 × 788; 7 × 66 | **JP:** W: localized-manager string for M[W]<br>**DE:** W: literal value or referenced parameter as number; indefinite article for 1 | 854 (JP 64; DE 790) |
| `01 L 1A` | 7 | **JP:** W: message-table text for E[W] | 8,257 (JP 8,257) |
| `01 L 1B` | 7 | **JP:** W: menu type 20 text for literal id W | 515 (JP 515) |
| `01 L 1C` | 7 | **JP:** W: menu type 20 text for E[W] | 8,245 (JP 8,245) |
| `01 L 1D` | 2 + L | **JP:** W: objective name for literal id W | 0 |
| `01 L 1E` | 7 | **JP:** W: objective name for E[W] | 776 (JP 776) |
| `01 L 1F` | 4 × 3,783; 7 × 7 | **JP:** W: objective name for M[W]<br>**FR:** W: literal value or referenced parameter as number; article for 1 | 3,790 (JP 5; FR 3,785) |
| `01 L 20` | 3 × 508; 7 × 2,308 | **EN:** W: selected item noun for literal id W<br>**DE:** queue an, contracted with following article<br>**FR:** source entity name with noun grammar | 2,816 (EN 2,308; DE 10; FR 498) |
| `01 L 21` | 3 | **EN:** W: singular item noun for literal id W<br>**DE:** queue in, contracted with following article<br>**FR:** target entity name with noun grammar | 487 (FR 487) |
| `01 L 22` | 3 × 2; 7 × 111,048; 10 × 116 | **EN:** W: plural item noun for literal id W<br>**DE:** queue zu, contracted with following article<br>**FR:** B W: item noun; number form, item id | 111,166 (DE 2; FR 111,164) |
| `01 L 23` | 5 × 154,290; 7 × 103,275; 8 × 2 | **EN:** W: selected item noun for E[W]<br>**FR:** W W: item noun; quantity, item id | 257,567 (EN 103,275; FR 154,292) |
| `01 L 24` | 7 × 34,720; 10 × 35 | **EN:** W: singular item noun for E[W]<br>**FR:** B W: dictionary noun; number form, noun id | 34,755 (EN 17,651; FR 17,104) |
| `01 L 25` | 4 × 5,264; 7 × 5,349 | **EN:** W: plural item noun for E[W]<br>**FR:** W: dictionary phrase with article | 10,613 (EN 5,349; FR 5,264) |
| `01 L 26` | 4 × 1,416; 7 × 46 | **EN:** W: selected item noun for M[W]<br>**FR:** W: choose following bracket option by item gender | 1,462 (EN 46; FR 1,416) |
| `01 L 27` | 7 | **EN:** W: singular item noun for M[W]<br>**FR:** B W: choose following bracket option by dictionary noun gender; B is consumed without affecting the choice | 924 (EN 48; FR 876) |
| `01 L 28` | 5 × 32; 7 × 6; 8 × 727 | **EN:** W: plural item noun for M[W]<br>**FR:** W W: DAT noun for E[first], variant second | 765 (EN 6; FR 759) |
| `01 L 29` | 7 × 213; 11 × 168,908 | **EN:** W W: item noun; E[first] is quantity, E[second] is item id<br>**FR:** W: localized-manager noun for M[W] | 169,121 (EN 169,063; FR 58) |
| `01 L 2A` | 11 | **EN:** W W: item noun; M[first] is quantity, M[second] is item id<br>**FR:** W W: localized-manager selection text for M[first], variant second | 28 (EN 28) |
| `01 L 2B` | 7 | **FR:** W: message-table subentry for E[W] | 1 (FR 1) |
| `01 L 2C` | 7 | **FR:** W: message-table field text for E[W] | 7,561 (FR 7,561) |
| `01 L 2D` | 10 | **FR:** B W: DAT-row noun for E[W], with singular/plural selector B | 9 (FR 9) |
| `01 L 2E` | 7 | **FR:** W: choose following bracket option by DAT-row gender for E[W] | 1 (FR 1) |
| `01 L 30` | 6 × 484; 7 × 928 | **EN:** W: selected dictionary noun for literal id W<br>**DE:** B: source entity name in grammatical case B | 1,412 (EN 928; DE 484) |
| `01 L 31` | 6 × 504; 7 × 27 | **EN:** W: singular dictionary noun for literal id W<br>**DE:** B: target entity name in grammatical case B<br>**FR:** W: menu type 20 text for literal id W | 531 (DE 504; FR 27) |
| `01 L 32` | 7 × 2,048; 10 × 116,022; 13 × 128 | **EN:** W: plural dictionary noun for literal id W<br>**DE:** B B W: item noun; case, number form, item id<br>**FR:** W: menu type 20 text for E[W] | 118,198 (DE 116,150; FR 2,048) |
| `01 L 33` | 7 × 17,204; 8 × 149,828; 11 × 3 | **EN:** W: selected dictionary noun for E[W]<br>**DE:** B W W: item noun; case, quantity, item id<br>**FR:** W: objective name for literal id W | 167,035 (EN 17,204; DE 149,831) |
| `01 L 34` | 10 × 22,568; 13 × 36 | **EN:** W: singular dictionary noun for E[W]<br>**DE:** B B W: dictionary noun; case, number form, noun id<br>**FR:** W: objective name for E[W] | 22,604 (DE 22,604) |
| `01 L 35` | 7 | **EN:** W: plural dictionary noun for E[W]<br>**DE:** B W: dictionary phrase with article; case, noun id<br>**FR:** W: objective name for M[W] | 1,756 (EN 1,658; DE 94; FR 4) |
| `01 L 36` | 3 × 4; 7 × 5,103 | **EN:** W: dictionary phrase with article for E[W]<br>**DE:** choose following bracket option by source grammatical gender | 5,107 (EN 5,103; DE 4) |
| `01 L 37` | 3 × 1; 7 × 326 | **EN:** W: menu type 20 text for literal id W<br>**DE:** choose following bracket option by target grammatical gender | 327 (EN 326; DE 1) |
| `01 L 38` | 7 | **EN:** W: menu type 20 text for E[W]<br>**DE:** W: choose following bracket option by item gender | 8,243 (EN 8,243) |
| `01 L 39` | 2 + L | **EN:** W: objective name for literal id W<br>**DE:** W: choose following bracket option by dictionary noun gender | 0 |
| `01 L 3A` | 10 × 213; 13 × 2 | **DE:** B B W: relative pronoun for item; case, plural, id | 215 (DE 215) |
| `01 L 3B` | 10 | **DE:** B B W: relative pronoun for dictionary noun; case, plural, id | 99 (DE 99) |
| `01 L 3C` | 10 | **DE:** B B W: pronoun for item; case, plural, id | 230 (DE 230) |
| `01 L 3D` | 10 | **DE:** B B W: pronoun for dictionary noun; case, plural, id | 187 (DE 187) |
| `01 L 3E` | 8 × 32; 11 × 726 | **DE:** B W W: DAT noun; case, event-parameter index, variant | 758 (DE 758) |
| `01 L 40` | 7 × 776; 10 × 2; 13 × 4 | **EN:** W: objective name for E[W]<br>**DE:** B B W: indefinite article for item; case, number form, id | 782 (EN 776; DE 6) |
| `01 L 41` | 7 × 5; 10 × 10 | **EN:** W: objective name for M[W]<br>**DE:** B B W: indefinite article for dictionary noun; case, number form, id | 15 (EN 5; DE 10) |
| `01 L 42` | 7 × 2; 13 × 4 | **EN:** W: selected dictionary noun for M[W]<br>**DE:** B B W: kein- form for item; case, number form, id | 6 (EN 2; DE 4) |
| `01 L 43` | 10 | **EN:** W: singular dictionary noun for M[W]<br>**DE:** B B W: kein- form for dictionary noun; case, number form, id | 1 (DE 1) |
| `01 L 44` | 10 × 6; 13 × 4 | **EN:** W: plural dictionary noun for M[W]<br>**DE:** B B W: welch- form for item; case, number form, id | 10 (DE 10) |
| `01 L 45` | 7 | **EN:** W: dictionary phrase with article for M[W]<br>**DE:** B B W: welch- form for dictionary noun; case, number form, id | 1 (EN 1) |
| `01 L 46` | 10 | **DE:** B W: localized-manager noun for M[W], in case B | 55 (DE 55) |
| `01 L 47` | 4 | **DE:** W: localized-manager selection text for M[W] | 1 (DE 1) |
| `01 L 48` | 7 | **DE:** W: message-table selector text for E[W] | 2,836 (DE 2,836) |
| `01 L 49` | 7 | **DE:** W: message-table word text for E[W] | 4,726 (DE 4,726) |
| `01 L 4A` | 10 × 3; 13 × 7 | **DE:** B B W: DAT-row noun for E[W]; case, singular/plural selector, index | 10 (DE 10) |
| `01 L 4B` | 2 + L | **DE:** W: choose following bracket option by DAT-row gender for E[W] | 0 |
| `01 L 4E` | 7 | **DE:** W: menu type 20 text for literal id W | 132 (DE 132) |
| `01 L 4F` | 7 | **DE:** W: menu type 20 text for E[W] | 2,001 (DE 2,001) |
| `01 L 50` | 2 + L | **DE:** W: objective name for literal id W | 0 |
| `01 L 51` | 2 + L | **DE:** W: objective name for E[W] | 0 |
| `01 L 52` | 7 | **DE:** W: objective name for M[W] | 4 (DE 4) |
| `01 L 81` | 10 | B W: quest label; quest group, event-parameter index | 388 (JP 97; EN 97; DE 97; FR 97) |
| `01 L 82` | 11 | W W: soul-reflector first and last names from two event parameters | 93 (JP 24; EN 23; DE 23; FR 23) |
| `01 L 83` | 10 | B W: mission label; group, event-parameter index | 2,951 (JP 740; EN 737; DE 737; FR 737) |
| `01 L 84` | 7 | W: event-string record text selected by E[W] | 15,559 (JP 4,318; EN 4,107; DE 2,837; FR 4,297) |
| `01 L 85` | 7 | W: choose following bracket option by event-string record option selected by E[W] | 4,831 (JP 38; EN 37; DE 34; FR 4,722) |
| `01 L 86` | 7 | W: resource 55474 text selected by E[W] | 1,441 (JP 361; EN 360; DE 360; FR 360) |
| `01 L 87` | 7 | W: localized resource 28 text selected by E[W] | 55 (JP 32; EN 21; DE 1; FR 1) |
| `01 L 88` | 7 | W: localized resource 34 text selected by M[W] | 4 (JP 1; EN 1; DE 1; FR 1) |
| `01 L 89` | 11 | W W: Unity faction label from E[first]; second operand is consumed | 1,102 (JP 551; EN 551) |
| `01 L 8A` | 7 | W: localized resource 27 text selected by M[W] | 2 (JP 1; EN 1) |

The German case operand has these values in the files.

| Value | Meaning | Records |
|---|---|---|
| 0 | Nominative | 28,780 |
| 1 | Genitive | 69,773 |
| 2 | Dative | 7,811 |
| 3 | Accusative | 184,888 |

German tags `32` and `34` use number forms `0 = singular`, `1 = plural`, `2..255 = selected noun text`.
Tags `3A..3D` use a plural flag: `0 = singular`, any nonzero value = plural.
Tags `40..45` use `0 = singular`, `1 = plural`; other values use the noun's selected number.
French tags `22` and `24` use `0 = singular`, `1 = plural`, `2..255 = selected noun text`.
French tag `23` selects plural only when its decoded quantity exceeds 1.
German tag `4A` and French tag `2D` select plural for signed byte values `1..127`; other byte values select singular.
Objective-name controls look up item text at `objectiveId + 0xE000`.
Text expansion can emit `1E` colour pairs around item, dictionary and objective names.

#### Tagged byte-operand values

These values count decoded `B` operands; reference tags retain their slot numbers instead of a runtime value.

| Operand | Stored values and occurrences |
|---|---|
| DE noun form, tags 32/34 | `0` = singular × 127,154; `1` = plural × 7,769; `2` = selected noun text × 3,831. The client also accepts 3..255 as selected noun text; 0 literal occurrences. |
| DE plural flag, tags 3A..3D | `0` = singular × 681; `1` = plural × 37; `2` = plural × 13. The client also accepts 3..255 as plural; 0 literal occurrences. |
| DE determiner number, tags 40..45 | `0` = singular × 26; `1` = plural × 3; `2` = noun-selected number × 2. The client also accepts 3..255 as noun-selected number; 0 literal occurrences. |
| DE DAT-row selector, tag 4A | `0` = singular × 9; `1` = plural × 1. The client also accepts 2..127 as plural and 128..255 as singular; 0 literal occurrences. |
| FR item number, tag 22 | `0` = singular × 107,858; `1` = plural × 3,306. The client also accepts 2..255 as selected noun text; 0 literal occurrences. |
| FR dictionary number, tag 24 | `0` = singular × 58; `1` = plural × 1,353; `2` = selected noun text × 15,693. The client also accepts 3..255 as selected noun text; 0 literal occurrences. |
| FR ignored B, tag 27 | The French tag-27 branch consumes this operand and discards its value. The following noun’s gender chooses the text. |
| FR DAT-row selector, tag 2D | `0` = singular × 8; `1` = plural × 1. The client also accepts 2..127 as plural and 128..255 as singular; 0 literal occurrences. |
| Shared quest group, tag 81 | `6` × 4; `7` × 384 |
| Shared mission group, tag 83 | `5` × 2,823; `7` × 64; `8` × 64 |

Quest groups index the eleven quest tables (`0..10`); mission groups index the fifteen mission tables (`0..14`).
The following category names are the localized menu headings.

Quest-group operand, tag `81`:

| Value | Meaning | Records |
|---|---|---|
| 0 | San d'Oria quest labels. | 0 |
| 1 | Bastok quest labels. | 0 |
| 2 | Windurst quest labels. | 0 |
| 3 | Jeuno quest labels. | 0 |
| 4 | Other Areas quest labels. | 0 |
| 5 | Outlands quest labels. | 0 |
| 6 | Aht Urhgan quest labels. | 4 |
| 7 | Crystal War quest labels. | 384 |
| 8 | Abyssea quest labels. | 0 |
| 9 | Adoulin quest labels. | 0 |
| 10 | Coalition quest labels. | 0 |

Mission-group operand, tag `83`:

| Value | Meaning | Records |
|---|---|---|
| 0 | San d'Oria mission labels. | 0 |
| 1 | Bastok mission labels. | 0 |
| 2 | Windurst mission labels. | 0 |
| 3 | Rise of the Zilart mission labels. | 0 |
| 4 | Chains of Promathia mission labels. | 0 |
| 5 | Assault mission labels. | 2,823 |
| 6 | Treasures of Aht Urhgan mission labels. | 0 |
| 7 | Campaign mission labels. | 64 |
| 8 | Wings of the Goddess mission labels. | 64 |
| 9 | Seekers of Adoulin mission labels. | 0 |
| 10 | Rhapsodies of Vana'diel mission labels. | 0 |
| 11 | The Voracious Resurgence mission labels. | 0 |
| 12 | A Crystalline Prophecy mission labels. | 0 |
| 13 | A Moogle Kupo d'Etat mission labels. | 0 |
| 14 | A Shantotto Ascension mission labels. | 0 |

Quest labels omit one leading `+`; mission labels omit leading underscores.

For German tag `3E` and French tag `28`, the variant chooses a text form from the same DAT row:

| Value | Meaning | Literal operands in the files |
|---|---|---|
| 0 | First form: German text field 1 and gender field 0; French text field 2 with gender/elision fields 0 and 1. | 0 |
| Any nonzero signed 16-bit value | Second form: German text field 3 and gender field 2; French text field 5 with gender/elision fields 3 and 4. | 0 |

Japanese and English use field 0 regardless of this variant.
All 758 German and 759 French variant operands are parameter references; their values come from the caller.
For French tag `2A`, zero selects text field 3 and any nonzero value selects field 4 of the localized selection row.
No French `2A` control occurs in the files; the stored tag `2A` controls are English and have different operands.

### Extended controls: `7F selector …`

The client handles `7F 31..38` as display commands after parameter expansion.
Timed commands use a 60-tick-per-second scale; `7F 38` supplies ticks directly.
Calendar commands `A0..AB` take event parameters in seconds: `Unix seconds = E[p] + 1009810800`.
`AB` prints both local date and time, using the configured date and time formats.
`AC` takes server-clock seconds directly and prints the Vana’diel date and time.
A game day lasts 3,456 real seconds; server-clock zero gives game year 886, month 1, day 1 at midnight.

| Sequence | Bytes | Arguments | Meaning | Occurrences |
|---|---|---|---|---|
| `7F 31` | 2 | none | Wait for confirmation; page long messages in four-line groups | 11,115,031 |
| `7F 32` | 2 | none | Advance immediately and clear previous spool rows | 6 |
| `7F 33` | 2 | none | Wait for confirmation, then clear previous spool rows; skip a following line break | 12 |
| `7F 34` | 3 | byte seconds | Wait seconds × 60 ticks, then advance | 44,729 |
| `7F 35` | 3 | byte seconds | Advance on confirmation or after seconds × 60 ticks | 4,944 |
| `7F 36` | 3 | byte seconds | Wait seconds × 60 ticks, then advance | 2,073 |
| `7F 37` | 2 | none | Wait for confirmation, then advance without four-line paging | 0 |
| `7F 38` | 4 | little-endian uint16 ticks | Wait exact tick count, then advance | 168 |
| `7F 80` | 3 | byte mode | Set case conversion: 0 unchanged, 1 capitalize first character, 2 upper, 3 lower, 4 alternating | 80,756 |
| `7F 81` | 3 | byte p | Insert decoded linkshell name from item record E[p] | 555 |
| `7F 82` | 3 | opaque byte | No replacement is defined for this selector. The translator copies the 7F and selector bytes to its output; later glyph decoding does not treat them as a named substitution. | 441 |
| `7F 83` | 3 | opaque byte | No replacement is defined for this selector. The translator copies the 7F and selector bytes to its output; later glyph decoding does not treat them as a named substitution. | 68 |
| `7F 84` | 3 | byte group | Insert category-3 record for each set bit of M[4], starting at group × 32 | 474 |
| `7F 85` | 2 | following [choice0/choice1/…] | Select option by local player gender; male selects option 1 | 1,106,673 |
| `7F 86` | 3 | byte p, then bracketed choices | Select plural form from M[p] | 354 |
| `7F 87` | 3 | byte actor: 0 source, nonzero target; then choices | Select option by entity-name plural flag | 1,638 |
| `7F 88` | 3 | byte actor: 0 source, nonzero target; then choices | Select option by entity-name proper-noun flag; player-entity exception below | 864 |
| `7F 8C` | 3 | opaque byte | No replacement is defined for this selector. The translator copies the 7F and selector bytes to its output; later glyph decoding does not treat them as a named substitution. | 0 |
| `7F 8D` | 3 | opaque byte | No replacement is defined for this selector. The translator copies the 7F and selector bytes to its output; later glyph decoding does not treat them as a named substitution. | 54 |
| `7F 8E` | 3 | opaque byte | No replacement is defined for this selector. The translator copies the 7F and selector bytes to its output; later glyph decoding does not treat them as a named substitution. | 18 |
| `7F 8F` | 3 | byte p | Insert phrase-dictionary ability/command name at M[p] + 512 | 446 |
| `7F 90` | 2 | following bracketed choices | Select option by source gender; male selects option 1 | 52 |
| `7F 91` | 2 | following bracketed choices | Select option by target gender; male selects option 1 | 3 |
| `7F 92` | 3 | byte p, then bracketed choices | Select plural form from E[p] | 1,509,006 |
| `7F 93` | 2 | none | Insert saved source name | 111 |
| `7F 94` | 3 | byte p | Print E[p] with minimum width 2 and zero padding | 20,282 |
| `7F 95` | 3 | byte p | Print E[p] as hexadecimal with $ prefix | 1,548 |
| `7F 96` | 3 | byte p | Print E[p] as binary with % prefix | 304 |
| `7F 97` | 3 | byte p | Print M[p] as hexadecimal with $ prefix | 4 |
| `7F 98` | 3 | byte p | Print E[p] with minimum width 3 and zero padding | 0 |
| `7F 99` | 3 | byte p | Print E[p] with minimum width 4 and zero padding | 14 |
| `7F 9A` | 3 | byte p | Print E[p] with minimum width 5 and zero padding | 0 |
| `7F 9B` | 3 | byte p | Print M[p] × 0.1 with one decimal place | 2 |
| `7F A0` | 3 | byte p | Print year from E[p] timestamp | 1,068 |
| `7F A1` | 3 | byte p | Print month from E[p] timestamp | 1,564 |
| `7F A2` | 3 | byte p | Print day from E[p] timestamp | 1,564 |
| `7F A3` | 3 | byte p | Print hour from E[p] timestamp | 1,576 |
| `7F A4` | 3 | byte p | Print minute from E[p] timestamp | 10 |
| `7F A5` | 3 | byte p | Print second from E[p] timestamp | 10 |
| `7F A6` | 3 | byte p | Print zero-padded month from E[p] timestamp | 24 |
| `7F A7` | 3 | byte p | Print zero-padded day from E[p] timestamp | 28 |
| `7F A8` | 3 | byte p | Print zero-padded hour from E[p] timestamp | 28 |
| `7F A9` | 3 | byte p | Print zero-padded minute from E[p] timestamp | 1,594 |
| `7F AA` | 3 | byte p | Print zero-padded second from E[p] timestamp | 390 |
| `7F AB` | 3 | byte p | Print formatted local date and time from E[p] timestamp | 2,331 |
| `7F AC` | 3 | byte p | Print game date and time from E[p] in server-clock seconds | 511 |
| `7F B0` | 3 | byte p | Insert merit name M[p] | 8 |
| `7F B1` | 3 | byte p | Insert job-point category M[p] | 36 |
| `7F B2` | 3 | opaque byte | No replacement is defined for this selector. The translator copies the 7F and selector bytes to its output; later glyph decoding does not treat them as a named substitution. | 33 |
| `7F B4` | 3 | byte p | Print localized money template for M[p] | 66 |
| `7F B5` | 3 | byte p | Insert feral-skill text E[p] | 76 |
| `7F B7` | 3 | byte p | Insert localized resource 32 text at record 2 × low16(M[p]) | 2 |
| `7F FB` | 2 | none | Stop copying character bytes to the auxiliary buffer | 346 |
| `7F FC` | 2 | none | Copy the first byte of each ordinary character to the auxiliary buffer | 346 |

| Value | Meaning | Records |
|---|---|---|
| 0 | Keep inserted text unchanged. | 0 |
| 1 | Uppercase the first character of inserted text. | 80,728 |
| 2 | Uppercase every inserted character. | 26 |
| 3 | Lowercase every inserted character. | 2 |
| 4 | Alternate uppercase and lowercase, starting uppercase. | 0 |
| 5 to 255 | Keep inserted text unchanged. | 0 |

`7F 80` affects the next text insertion that uses case conversion, then resets to mode 0.
It does not change literal text already stored in the message.
Modes `0` and `5..255` leave characters unchanged; alternating mode 4 starts with uppercase.

`7F 87` and `7F 88` take an actor selector:

| Value | Meaning | `7F 87` records | `7F 88` records |
|---|---|---|---|
| 0 | Source actor. | 904 | 359 |
| 1 to 255 | Target actor; only 1 occurs in the files. | 734 | 505 |

`7F 88` uses options `0 = ordinary noun`, `1 = proper noun` for non-player entities.
For a present entity whose server id has a zero high byte, it selects option 99.
A shorter bracket list contributes no text in that case.

The stored forms `7F 82`, `7F 83`, `7F 8D`, `7F 8E` and `7F B2` each have one argument byte.
The current message translator copies those selector pairs without an expansion handler; their stored three-byte forms need preserving.

The text-copy helper also preserves a three-byte `7F 8C` form; it occurs zero times in the files.

`7F 8F` first narrows `M[p]` to a signed 16-bit id.
Ids `4352..32767` become zero before adding 512.

### Colour controls

`1E c` selects an inline colour; `1F c` sets the message kind and selects its line colour.
The renderer obtains colours from the client's colour tables and configuration.
`1E 01` restores the ordinary inline colour.

| Sequence | Bytes | Meaning | Occurrences |
|---|---|---|---|
| `1E 00` | 2 | ordinary inline colour | 0 |
| `1E 01` | 2 | ordinary inline colour | 6,364 |
| `1E 02` | 2 | fixed RGB `#40C000` | 30 |
| `1E 03` | 2 | fixed RGB `#4040A0` | 0 |
| `1E 04` | 2 | fixed RGB `#4040A0` | 78 |
| `1E 05` | 2 | fixed RGB `#A02080` | 6,256 |
| `1E 06` | 2 | fixed RGB `#108080` | 0 |
| `1E 07` | 2 | fixed RGB `#C09060` | 0 |
| `1E 08` | 2 | fixed RGB `#804020` | 0 |
| `1E 09` | 2 | fixed RGB `#404040` | 0 |
| `1E 0A` | 2 | ordinary inline colour | 0 |
| `1E 0B` | 2 | ordinary inline colour | 0 |
| `1E 0C` | 2 | ordinary inline colour | 0 |
| `1E 0D` | 2 | ordinary inline colour | 0 |
| `1E 0E` | 2 | ordinary inline colour | 0 |
| `1E 0F` | 2 | ordinary inline colour | 0 |
| `1E 10` | 2 | ordinary inline colour | 0 |
| `1F 09` | 2 | message kind 9; configured chat colour 84, default `#808080` | 84 |
| `1F 0A` | 2 | message kind 10; configured chat colour 85, default `#A07060` | 12 |
| `1F 0D` | 2 | message kind 13; configured chat colour 87, default `#20C0A0` | 12 |
| `1F 0E` | 2 | message kind 14; configured chat colour 88, default `#50FF60` | 12 |
| `1F 0F` | 2 | message kind 15; configured chat colour 89, default `#6050A0` | 13,352 |
| `1F 2B` | 2 | message kind 43; configured chat colour 98, default `#90C0F0` | 2 |
| `1F 50` | 2 | message kind 80; configured chat colour 104, default `#808010` | 3 |
| `1F 5A` | 2 | message kind 90; configured chat colour 104, default `#808010` | 23 |
| `1F 79` | 2 | message kind 121; configured chat colour 106, default `#F0F050` | 33,800 |
| `1F 7A` | 2 | message kind 122; configured chat colour 104, default `#808010` | 240 |
| `1F 7B` | 2 | message kind 123; configured chat colour 68, default `#A02C34` | 17,093 |
| `1F 7C` | 2 | message kind 124; configured chat colour 68, default `#A02C34` | 14 |
| `1F 7F` | 2 | message kind 127; configured chat colour 106, default `#F0F050` | 24 |
| `1F 81` | 2 | message kind 129; configured chat colour 106, default `#F0F050` | 16 |
| `1F 83` | 2 | message kind 131; configured chat colour 106, default `#F0F050` | 124 |
| `1F 88` | 2 | message kind 136; configured chat colour 106, default `#F0F050` | 12 |
| `1F 8A` | 2 | message kind 138; configured chat colour 106, default `#F0F050` | 4,079 |
| `1F 8D` | 2 | message kind 141; configured chat colour 69, default `#808010` | 43,784 |
| `1F 8E` | 2 | message kind 142; configured chat colour 91, default `#808080` | 2 |
| `1F 92` | 2 | message kind 146; configured chat colour 91, default `#808080` | 2,407 |
| `1F 97` | 2 | message kind 151; configured chat colour 91, default `#808080` | 195 |
| `1F A1` | 2 | message kind 161; configured chat colour 67, default `#404040` | 22,141 |
| `1F C8` | 2 | message kind 200; configured chat colour 81, default `#5020FF` | 164 |
| `1F D0` | 2 | message kind 208; configured chat colour 89, default `#6050A0` | 180 |
| `1F D6` | 2 | message kind 214; configured chat colour 110, default `#00CC00` | 6 |

Additional selectors handled by the colour tables have no occurrences in the files:

| Sequence | Bytes | Meaning | Occurrences |
|---|---|---|---|
| `1E 41` | 2 | Configured chat colour 65, default `#101010`. | 0 |
| `1E 42` | 2 | Configured chat colour 66, default `#808080`. | 0 |
| `1E 43` | 2 | Configured chat colour 67, default `#404040`. | 0 |
| `1E 44` | 2 | Configured chat colour 68, default `#A02C34`. | 0 |
| `1E 45` | 2 | Configured chat colour 69, default `#808010`. | 0 |
| `1E 46` | 2 | Configured chat colour 70, default `#405080`. | 0 |
| `1E 47` | 2 | Configured chat colour 71, default `#3050F0`. | 0 |
| `1E 48` | 2 | Configured chat colour 72, default `#701090`. | 0 |
| `1E 49` | 2 | Configured chat colour 73, default `#A040A0`. | 0 |
| `1E 4A` | 2 | Configured chat colour 74, default `#808080`. | 0 |
| `1E 4B` | 2 | Configured chat colour 75, default `#A0A0A0`. | 0 |
| `1E 4C` | 2 | Configured chat colour 76, default `#FF2020`. | 0 |
| `1E 4D` | 2 | Configured chat colour 77, default `#A08080`. | 0 |
| `1E 4E` | 2 | Configured chat colour 78, default `#686840`. | 0 |
| `1E 4F` | 2 | Configured chat colour 79, default `#00C000`. | 0 |
| `1E 50` | 2 | Configured chat colour 80, default `#70F070`. | 0 |
| `1E 51` | 2 | Configured chat colour 81, default `#5020FF`. | 0 |
| `1E 52` | 2 | Configured chat colour 82, default `#20C0A0`. | 0 |
| `1E 53` | 2 | Configured chat colour 83, default `#10C040`. | 0 |
| `1E 54` | 2 | Configured chat colour 84, default `#808080`. | 0 |
| `1E 55` | 2 | Configured chat colour 85, default `#A07060`. | 0 |
| `1E 56` | 2 | Configured chat colour 86, default `#A040A0`. | 0 |
| `1E 57` | 2 | Configured chat colour 87, default `#20C0A0`. | 0 |
| `1E 58` | 2 | Configured chat colour 88, default `#50FF60`. | 0 |
| `1E 59` | 2 | Configured chat colour 89, default `#6050A0`. | 0 |
| `1E 5A` | 2 | Configured chat colour 90, default `#A0D0D0`. | 0 |
| `1E 5B` | 2 | Configured chat colour 91, default `#808080`. | 0 |
| `1E 5C` | 2 | Configured chat colour 92, default `#6090C0`. | 0 |
| `1E 5D` | 2 | Configured chat colour 93, default `#A0302C`. | 0 |
| `1E 5E` | 2 | Configured chat colour 94, default `#808080`. | 0 |
| `1E 5F` | 2 | Configured chat colour 95, default `#808080`. | 0 |
| `1E 60` | 2 | Configured chat colour 96, default `#808050`. | 0 |
| `1E 61` | 2 | Configured chat colour 97, default `#808080`. | 0 |
| `1E 62` | 2 | Configured chat colour 98, default `#90C0F0`. | 0 |
| `1E 63` | 2 | Configured chat colour 99, default `#C08080`. | 0 |
| `1E 64` | 2 | Configured chat colour 100, default `#808080`. | 0 |
| `1E 65` | 2 | Configured chat colour 101, default `#808080`. | 0 |
| `1E 66` | 2 | Configured chat colour 102, default `#A08040`. | 0 |
| `1E 67` | 2 | Configured chat colour 103, default `#707070`. | 0 |
| `1E 68` | 2 | Configured chat colour 104, default `#808010`. | 0 |
| `1E 69` | 2 | Configured chat colour 105, default `#C060D0`. | 0 |
| `1E 6A` | 2 | Configured chat colour 106, default `#F0F050`. | 0 |
| `1E 6B` | 2 | Configured chat colour 107, default `#F0F050`. | 0 |
| `1E 6C` | 2 | Configured chat colour 108, default `#A06050`. | 0 |
| `1E 6D` | 2 | Configured chat colour 109, default `#80571F`. | 0 |
| `1E 6E` | 2 | Configured chat colour 110, default `#00CC00`. | 0 |
| `1E 6F` | 2 | Configured chat colour 111, default `#00CC00`. | 0 |
| `1E 70` | 2 | Configured chat colour 112, default `#FF80A0`. | 0 |
| `1E 71` | 2 | Configured chat colour 113, default `#FF80A0`. | 0 |
| `1E 8F` | 2 | Configured chat colour 143, default `#802060`. | 0 |
| `1F 01` | 2 | Message kind 1; configured chat colour 84, default `#808080`. | 0 |
| `1F 02` | 2 | Message kind 2; configured chat colour 85, default `#A07060`. | 0 |
| `1F 03` | 2 | Message kind 3; configured chat colour 108, default `#A06050`. | 0 |
| `1F 04` | 2 | Message kind 4; configured chat colour 86, default `#A040A0`. | 0 |
| `1F 05` | 2 | Message kind 5; configured chat colour 87, default `#20C0A0`. | 0 |
| `1F 06` | 2 | Message kind 6; configured chat colour 88, default `#50FF60`. | 0 |
| `1F 07` | 2 | Message kind 7; configured chat colour 89, default `#6050A0`. | 0 |
| `1F 08` | 2 | Message kind 8; configured chat colour 105, default `#C060D0`. | 0 |
| `1F 0B` | 2 | Message kind 11; configured chat colour 108, default `#A06050`. | 0 |
| `1F 0C` | 2 | Message kind 12; configured chat colour 86, default `#A040A0`. | 0 |
| `1F 10` | 2 | Message kind 16; configured chat colour 105, default `#C060D0`. | 0 |
| `1F 11` | 2 | Message kind 17; configured chat colour 90, default `#A0D0D0`. | 0 |
| `1F 12` | 2 | Message kind 18; configured chat colour 90, default `#A0D0D0`. | 0 |
| `1F 14` | 2 | Message kind 20; configured chat colour 99, default `#C08080`. | 0 |
| `1F 15` | 2 | Message kind 21; configured chat colour 103, default `#707070`. | 0 |
| `1F 16` | 2 | Message kind 22; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F 17` | 2 | Message kind 23; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F 18` | 2 | Message kind 24; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F 19` | 2 | Message kind 25; configured chat colour 99, default `#C08080`. | 0 |
| `1F 1A` | 2 | Message kind 26; configured chat colour 103, default `#707070`. | 0 |
| `1F 1B` | 2 | Message kind 27; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F 1C` | 2 | Message kind 28; configured chat colour 93, default `#A0302C`. | 0 |
| `1F 1D` | 2 | Message kind 29; configured chat colour 97, default `#808080`. | 0 |
| `1F 1E` | 2 | Message kind 30; configured chat colour 92, default `#6090C0`. | 0 |
| `1F 1F` | 2 | Message kind 31; configured chat colour 92, default `#6090C0`. | 0 |
| `1F 20` | 2 | Message kind 32; configured chat colour 99, default `#C08080`. | 0 |
| `1F 21` | 2 | Message kind 33; configured chat colour 103, default `#707070`. | 0 |
| `1F 22` | 2 | Message kind 34; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F 23` | 2 | Message kind 35; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F 24` | 2 | Message kind 36; configured chat colour 69, default `#808010`. | 0 |
| `1F 25` | 2 | Message kind 37; configured chat colour 78, default `#686840`. | 0 |
| `1F 26` | 2 | Message kind 38; configured chat colour 68, default `#A02C34`. | 0 |
| `1F 27` | 2 | Message kind 39; configured chat colour 76, default `#FF2020`. | 0 |
| `1F 28` | 2 | Message kind 40; configured chat colour 99, default `#C08080`. | 0 |
| `1F 29` | 2 | Message kind 41; configured chat colour 103, default `#707070`. | 0 |
| `1F 2A` | 2 | Message kind 42; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F 2C` | 2 | Message kind 44; configured chat colour 66, default `#808080`. | 0 |
| `1F 32` | 2 | Message kind 50; configured chat colour 104, default `#808010`. | 0 |
| `1F 33` | 2 | Message kind 51; configured chat colour 104, default `#808010`. | 0 |
| `1F 34` | 2 | Message kind 52; configured chat colour 104, default `#808010`. | 0 |
| `1F 35` | 2 | Message kind 53; configured chat colour 78, default `#686840`. | 0 |
| `1F 36` | 2 | Message kind 54; configured chat colour 66, default `#808080`. | 0 |
| `1F 37` | 2 | Message kind 55; configured chat colour 104, default `#808010`. | 0 |
| `1F 38` | 2 | Message kind 56; configured chat colour 94, default `#808080`. | 0 |
| `1F 39` | 2 | Message kind 57; configured chat colour 95, default `#808080`. | 0 |
| `1F 3A` | 2 | Message kind 58; configured chat colour 104, default `#808010`. | 0 |
| `1F 3B` | 2 | Message kind 59; configured chat colour 96, default `#808050`. | 0 |
| `1F 3C` | 2 | Message kind 60; configured chat colour 100, default `#808080`. | 0 |
| `1F 3D` | 2 | Message kind 61; configured chat colour 101, default `#808080`. | 0 |
| `1F 3E` | 2 | Message kind 62; configured chat colour 104, default `#808010`. | 0 |
| `1F 3F` | 2 | Message kind 63; configured chat colour 102, default `#A08040`. | 0 |
| `1F 40` | 2 | Message kind 64; configured chat colour 100, default `#808080`. | 0 |
| `1F 41` | 2 | Message kind 65; configured chat colour 101, default `#808080`. | 0 |
| `1F 42` | 2 | Message kind 66; configured chat colour 104, default `#808010`. | 0 |
| `1F 43` | 2 | Message kind 67; configured chat colour 102, default `#A08040`. | 0 |
| `1F 44` | 2 | Message kind 68; configured chat colour 102, default `#A08040`. | 0 |
| `1F 45` | 2 | Message kind 69; configured chat colour 102, default `#A08040`. | 0 |
| `1F 46` | 2 | Message kind 70; configured chat colour 97, default `#808080`. | 0 |
| `1F 47` | 2 | Message kind 71; configured chat colour 103, default `#707070`. | 0 |
| `1F 48` | 2 | Message kind 72; configured chat colour 103, default `#707070`. | 0 |
| `1F 51` | 2 | Message kind 81; configured chat colour 94, default `#808080`. | 0 |
| `1F 52` | 2 | Message kind 82; configured chat colour 95, default `#808080`. | 0 |
| `1F 53` | 2 | Message kind 83; configured chat colour 104, default `#808010`. | 0 |
| `1F 54` | 2 | Message kind 84; configured chat colour 97, default `#808080`. | 0 |
| `1F 55` | 2 | Message kind 85; configured chat colour 104, default `#808010`. | 0 |
| `1F 56` | 2 | Message kind 86; configured chat colour 100, default `#808080`. | 0 |
| `1F 57` | 2 | Message kind 87; configured chat colour 101, default `#808080`. | 0 |
| `1F 58` | 2 | Message kind 88; configured chat colour 104, default `#808010`. | 0 |
| `1F 59` | 2 | Message kind 89; configured chat colour 103, default `#707070`. | 0 |
| `1F 5B` | 2 | Message kind 91; configured chat colour 100, default `#808080`. | 0 |
| `1F 5C` | 2 | Message kind 92; configured chat colour 101, default `#808080`. | 0 |
| `1F 5D` | 2 | Message kind 93; configured chat colour 104, default `#808010`. | 0 |
| `1F 5E` | 2 | Message kind 94; configured chat colour 103, default `#707070`. | 0 |
| `1F 64` | 2 | Message kind 100; configured chat colour 104, default `#808010`. | 0 |
| `1F 65` | 2 | Message kind 101; configured chat colour 94, default `#808080`. | 0 |
| `1F 66` | 2 | Message kind 102; configured chat colour 95, default `#808080`. | 0 |
| `1F 67` | 2 | Message kind 103; configured chat colour 104, default `#808010`. | 0 |
| `1F 68` | 2 | Message kind 104; configured chat colour 97, default `#808080`. | 0 |
| `1F 69` | 2 | Message kind 105; configured chat colour 104, default `#808010`. | 0 |
| `1F 6A` | 2 | Message kind 106; configured chat colour 100, default `#808080`. | 0 |
| `1F 6B` | 2 | Message kind 107; configured chat colour 101, default `#808080`. | 0 |
| `1F 6C` | 2 | Message kind 108; configured chat colour 104, default `#808010`. | 0 |
| `1F 6D` | 2 | Message kind 109; configured chat colour 103, default `#707070`. | 0 |
| `1F 6E` | 2 | Message kind 110; configured chat colour 104, default `#808010`. | 0 |
| `1F 6F` | 2 | Message kind 111; configured chat colour 100, default `#808080`. | 0 |
| `1F 70` | 2 | Message kind 112; configured chat colour 101, default `#808080`. | 0 |
| `1F 71` | 2 | Message kind 113; configured chat colour 104, default `#808010`. | 0 |
| `1F 72` | 2 | Message kind 114; configured chat colour 103, default `#707070`. | 0 |
| `1F 7D` | 2 | Message kind 125; configured chat colour 68, default `#A02C34`. | 0 |
| `1F 7E` | 2 | Message kind 126; configured chat colour 68, default `#A02C34`. | 0 |
| `1F 80` | 2 | Message kind 128; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 82` | 2 | Message kind 130; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 84` | 2 | Message kind 132; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 85` | 2 | Message kind 133; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 86` | 2 | Message kind 134; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 87` | 2 | Message kind 135; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 89` | 2 | Message kind 137; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 8B` | 2 | Message kind 139; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 8C` | 2 | Message kind 140; configured chat colour 106, default `#F0F050`. | 0 |
| `1F 8F` | 2 | Message kind 143; configured chat colour 91, default `#808080`. | 0 |
| `1F 90` | 2 | Message kind 144; configured chat colour 91, default `#808080`. | 0 |
| `1F 91` | 2 | Message kind 145; configured chat colour 91, default `#808080`. | 0 |
| `1F 93` | 2 | Message kind 147; configured chat colour 91, default `#808080`. | 0 |
| `1F 94` | 2 | Message kind 148; configured chat colour 91, default `#808080`. | 0 |
| `1F 95` | 2 | Message kind 149; configured chat colour 91, default `#808080`. | 0 |
| `1F 96` | 2 | Message kind 150; configured chat colour 91, default `#808080`. | 0 |
| `1F 98` | 2 | Message kind 152; configured chat colour 91, default `#808080`. | 0 |
| `1F 99` | 2 | Message kind 153; configured chat colour 91, default `#808080`. | 0 |
| `1F 9A` | 2 | Message kind 154; configured chat colour 69, default `#808010`. | 0 |
| `1F 9B` | 2 | Message kind 155; configured chat colour 69, default `#808010`. | 0 |
| `1F 9C` | 2 | Message kind 156; configured chat colour 69, default `#808010`. | 0 |
| `1F 9D` | 2 | Message kind 157; configured chat colour 66, default `#808080`. | 0 |
| `1F 9E` | 2 | Message kind 158; configured chat colour 79, default `#00C000`. | 0 |
| `1F 9F` | 2 | Message kind 159; configured chat colour 69, default `#808010`. | 0 |
| `1F A0` | 2 | Message kind 160; configured chat colour 67, default `#404040`. | 0 |
| `1F A2` | 2 | Message kind 162; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F A3` | 2 | Message kind 163; configured chat colour 99, default `#C08080`. | 0 |
| `1F A4` | 2 | Message kind 164; configured chat colour 103, default `#707070`. | 0 |
| `1F A5` | 2 | Message kind 165; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F A6` | 2 | Message kind 166; configured chat colour 78, default `#686840`. | 0 |
| `1F A7` | 2 | Message kind 167; configured chat colour 76, default `#FF2020`. | 0 |
| `1F A8` | 2 | Message kind 168; configured chat colour 104, default `#808010`. | 0 |
| `1F A9` | 2 | Message kind 169; configured chat colour 104, default `#808010`. | 0 |
| `1F AA` | 2 | Message kind 170; configured chat colour 102, default `#A08040`. | 0 |
| `1F AB` | 2 | Message kind 171; configured chat colour 104, default `#808010`. | 0 |
| `1F AC` | 2 | Message kind 172; configured chat colour 104, default `#808010`. | 0 |
| `1F AD` | 2 | Message kind 173; configured chat colour 103, default `#707070`. | 0 |
| `1F AE` | 2 | Message kind 174; configured chat colour 101, default `#808080`. | 0 |
| `1F AF` | 2 | Message kind 175; configured chat colour 100, default `#808080`. | 0 |
| `1F B0` | 2 | Message kind 176; configured chat colour 101, default `#808080`. | 0 |
| `1F B1` | 2 | Message kind 177; configured chat colour 104, default `#808010`. | 0 |
| `1F B2` | 2 | Message kind 178; configured chat colour 100, default `#808080`. | 0 |
| `1F B3` | 2 | Message kind 179; configured chat colour 104, default `#808010`. | 0 |
| `1F B4` | 2 | Message kind 180; configured chat colour 104, default `#808010`. | 0 |
| `1F B5` | 2 | Message kind 181; configured chat colour 103, default `#707070`. | 0 |
| `1F B6` | 2 | Message kind 182; configured chat colour 101, default `#808080`. | 0 |
| `1F B7` | 2 | Message kind 183; configured chat colour 100, default `#808080`. | 0 |
| `1F B8` | 2 | Message kind 184; configured chat colour 103, default `#707070`. | 0 |
| `1F B9` | 2 | Message kind 185; configured chat colour 99, default `#C08080`. | 0 |
| `1F BA` | 2 | Message kind 186; configured chat colour 103, default `#707070`. | 0 |
| `1F BB` | 2 | Message kind 187; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F BC` | 2 | Message kind 188; configured chat colour 98, default `#90C0F0`. | 0 |
| `1F BD` | 2 | Message kind 189; configured chat colour 102, default `#A08040`. | 0 |
| `1F BE` | 2 | Message kind 190; configured chat colour 91, default `#808080`. | 0 |
| `1F BF` | 2 | Message kind 191; configured chat colour 66, default `#808080`. | 0 |
| `1F C9` | 2 | Message kind 201; configured chat colour 81, default `#5020FF`. | 0 |
| `1F CC` | 2 | Message kind 204; configured chat colour 79, default `#00C000`. | 0 |
| `1F CD` | 2 | Message kind 205; configured chat colour 88, default `#50FF60`. | 0 |
| `1F CE` | 2 | Message kind 206; configured chat colour 107, default `#F0F050`. | 0 |
| `1F CF` | 2 | Message kind 207; configured chat colour 70, default `#405080`. | 0 |
| `1F D1` | 2 | Message kind 209; configured chat colour 81, default `#5020FF`. | 0 |
| `1F D2` | 2 | Message kind 210; configured chat colour 87, default `#20C0A0`. | 0 |
| `1F D3` | 2 | Message kind 211; configured chat colour 109, default `#80571F`. | 0 |
| `1F D4` | 2 | Message kind 212; configured chat colour 109, default `#80571F`. | 0 |
| `1F D5` | 2 | Message kind 213; configured chat colour 110, default `#00CC00`. | 0 |
| `1F D7` | 2 | Message kind 215; configured chat colour 111, default `#00CC00`. | 0 |
| `1F D8` | 2 | Message kind 216; configured chat colour 111, default `#00CC00`. | 0 |
| `1F D9` | 2 | Message kind 217; configured chat colour 110, default `#00CC00`. | 0 |
| `1F DA` | 2 | Message kind 218; configured chat colour 111, default `#00CC00`. | 0 |
| `1F DB` | 2 | Message kind 219; configured chat colour 112, default `#FF80A0`. | 0 |
| `1F DC` | 2 | Message kind 220; configured chat colour 112, default `#FF80A0`. | 0 |
| `1F DD` | 2 | Message kind 221; configured chat colour 113, default `#FF80A0`. | 0 |
| `1F DE` | 2 | Message kind 222; configured chat colour 113, default `#FF80A0`. | 0 |

For `1E`, the client also accepts selectors `17..255` as configured chat-colour numbers.
Unassigned chat-colour numbers use grey `#808080`; none occur in `1E` controls.
Message kinds absent from the table also use grey `#808080`; none occur in `1F` controls.
`1F` accepts message kinds `0..255`; their colours come from the message-kind table and configuration.

For byte selectors naming a parameter, `00` means the first parameter, `01` the second, and so on.
These are array indexes, not the value that will be printed or the spell/item ID.
For instance, `11 01` inserts the spell whose ID is in E[1]; see [event scripts](ZoneEvents.md) for those supplied parameters.
For simple `18`, nonzero values match the party member number; for simple `19`, values 0 to 19 select stored party slots.
Simple `19` values 20 to 255 insert no name (5 controls in the files: 20 once and 39 four times).

| Value | Meaning | Records |
|---|---|---|
| 0 | First saved event name. | 16,890 |
| 1 | Second saved event name. | 1,236 |
| 2 | Third saved event name. | 1,091 |
| 3 | Fourth saved event name. | 732 |
| 4 | Source actor name. | 0 |
| 5 | Target actor name. | 0 |

### Observed raw arguments

These are byte strings immediately after a simple opcode or an extended selector.
`∅` means no argument bytes; numeric words remain little-endian byte strings here.
Bracket text is not part of the argument byte string.
Every value is listed when there are at most 64; each value carries its occurrence count.

| Control | Argument byte strings and occurrences |
|---|---|
| `02` | `5000` × 81; `5200` × 18; `5600` × 22; `5700` × 12; `5c00` × 12; `5e00` × 24; `6100` × 12; `6400` × 47; `8700` × 12 |
| `03` | `2200` × 9; `5000` × 22; `5401` × 185; `b400` × 24 |
| `05` | `00` × 1,274; `01` × 40 |
| `0A` | `00` × 5,806,370; `01` × 336,896; `02` × 2,688,312; `03` × 72,487; `04` × 276,190; `05` × 324,224; `06` × 24,077; `07` × 20,699; `08` × 4,079; `09` × 10,095; `0a` × 2,418; `0b` × 7,650; `0c` × 1,781; `0d` × 6,058; `0e` × 1,993; `0f` × 4,285; `10` × 2,441; `11` × 4,111; `12` × 2,075; `13` × 2,457; `14` × 2,025; `15` × 1,805; `16` × 1,757; `17` × 1,977; `18` × 1,587; `19` × 1,490; `1a` × 1,176; `1b` × 856; `1c` × 1,139; `1d` × 1,055; `1e` × 813; `1f` × 998; `20` × 958; `21` × 535; `22` × 1,085; `23` × 440; `24` × 764; `25` × 150; `26` × 262; `27` × 316 |
| `0C` | `00` × 205,747; `01` × 47,745; `02` × 31,501; `03` × 7,378; `04` × 2,242,032; `05` × 1,067,618; `06` × 111,173; `07` × 6,908; `08` × 9,995; `09` × 5,719; `0a` × 7,375; `0b` × 3,326; `0c` × 7,324; `0d` × 3,362; `0e` × 4,565; `0f` × 1,946; `10` × 1,859; `11` × 1,741; `12` × 1,733; `13` × 1,731; `14` × 670; `15` × 560; `16` × 415; `17` × 534; `18` × 214; `19` × 212; `1a` × 168; `1b` × 166; `1c` × 180; `1d` × 11,432; `1e` × 206; `1f` × 1,575; `20` × 110; `21` × 1,914; `22` × 214; `23` × 326; `24` × 108; `25` × 70; `26` × 30; `27` × 313 |
| `0D` | `00` × 2 |
| `0E` | `00` × 28; `01` × 44; `1e` × 2 |
| `10` | `00` × 231; `01` × 8 |
| `11` | `01` × 1,254 |
| `12` | `00` × 568; `01` × 871; `02` × 196; `03` × 42 |
| `13` | `00` × 3 |
| `14` | `00` × 12 |
| `16` | `00` × 184; `01` × 12 |
| `17` | `00` × 12; `01` × 4; `04` × 4; `06` × 8; `08` × 4; `0a` × 8; `12` × 4 |
| `18` | `00` × 12; `01` × 2,516; `02` × 2,516; `03` × 2,516; `04` × 2,515; `05` × 2,517 |
| `19` | `00` × 189; `01` × 138; `02` × 92; `03` × 98; `04` × 74; `05` × 76; `06` × 79; `07` × 71; `08` × 80; `09` × 69; `0a` × 69; `0b` × 67; `0c` × 63; `0d` × 63; `0e` × 64; `0f` × 62; `10` × 60; `11` × 60; `12` × 2; `13` × 1; `14` × 1; `27` × 4 |
| `1A` | `00` × 2 |
| `1C` | `00` × 16,890; `01` × 1,236; `02` × 1,091; `03` × 732 |
| `7F 34` | `00` × 1,167; `01` × 42,257; `02` × 341; `03` × 224; `04` × 80; `05` × 148; `06` × 94; `07` × 212; `08` × 28; `09` × 137; `0a` × 29; `0c` × 8; `b4` × 4 |
| `7F 35` | `01` × 1,770; `02` × 152; `03` × 2,068; `04` × 830; `05` × 36; `08` × 88 |
| `7F 36` | `01` × 696; `02` × 1,162; `03` × 157; `04` × 47; `05` × 4; `06` × 7 |
| `7F 38` | `1c02` × 4; `2c01` × 16; `3804` × 2; `4803` × 2; `5802` × 2; `6801` × 8; `7800` × 2; `9402` × 8; `9600` × 2; `b400` × 28; `c800` × 48; `d002` × 4; `e001` × 2; `f000` × 40 |
| `7F 80` | `01` × 80,728; `02` × 26; `03` × 2 |
| `7F 81` | `00` × 12; `01` × 327; `02` × 46; `03` × 170 |
| `7F 82` | `01` × 361; `02` × 80 |
| `7F 83` | `01` × 33; `02` × 7; `04` × 9; `05` × 6; `06` × 7; `07` × 2; `09` × 4 |
| `7F 84` | `00` × 474 |
| `7F 86` | `00` × 70; `01` × 190; `02` × 77; `03` × 17 |
| `7F 87` | `00` × 904; `01` × 734 |
| `7F 88` | `00` × 359; `01` × 505 |
| `7F 8D` | `00` × 18; `01` × 18; `02` × 18 |
| `7F 8E` | `00` × 18 |
| `7F 8F` | `00` × 442; `01` × 4 |
| `7F 92` | `00` × 1,136,482; `01` × 80,908; `02` × 31,215; `03` × 5,504; `04` × 65,971; `05` × 172,570; `06` × 7,008; `07` × 2,229; `08` × 726; `09` × 292; `0a` × 433; `0b` × 360; `0c` × 350; `0d` × 188; `0e` × 463; `0f` × 203; `10` × 342; `11` × 238; `12` × 320; `13` × 223; `14` × 324; `15` × 156; `16` × 190; `17` × 229; `18` × 330; `19` × 115; `1a` × 248; `1b` × 124; `1c` × 139; `1d` × 188; `1e` × 136; `1f` × 61; `20` × 192; `21` × 35; `22` × 62; `23` × 102; `24` × 201; `25` × 6; `26` × 28; `27` × 115 |
| `7F 94` | `00` × 2,521; `01` × 2,614; `02` × 2,573; `03` × 2,529; `04` × 2,512; `05` × 2,508; `06` × 2,508; `07` × 2,508; `1f` × 9 |
| `7F 95` | `00` × 1,338; `01` × 74; `02` × 68; `03` × 68 |
| `7F 96` | `00` × 83; `01` × 77; `02` × 72; `03` × 72 |
| `7F 97` | `00` × 2; `01` × 2 |
| `7F 99` | `00` × 4; `02` × 2; `03` × 8 |
| `7F 9B` | `01` × 2 |
| `7F A0` | `00` × 1,002; `01` × 42; `02` × 14; `03` × 4; `1d` × 6 |
| `7F A1` | `00` × 1,510; `01` × 38; `02` × 10; `1d` × 6 |
| `7F A2` | `00` × 1,510; `01` × 38; `02` × 10; `1d` × 6 |
| `7F A3` | `00` × 1,520; `01` × 38; `02` × 10; `0a` × 8 |
| `7F A4` | `00` × 10 |
| `7F A5` | `00` × 10 |
| `7F A6` | `00` × 12; `01` × 4; `02` × 4; `03` × 4 |
| `7F A7` | `00` × 16; `01` × 4; `02` × 4; `03` × 4 |
| `7F A8` | `00` × 16; `01` × 4; `02` × 4; `03` × 4 |
| `7F A9` | `00` × 1,526; `01` × 42; `02` × 14; `03` × 4; `0a` × 8 |
| `7F AA` | `00` × 330; `01` × 42; `02` × 14; `03` × 4 |
| `7F AB` | `00` × 482; `01` × 503; `02` × 294; `03` × 331; `04` × 131; `05` × 98; `06` × 110; `07` × 118; `08` × 102; `09` × 90; `0a` × 15; `0b` × 15; `26` × 28; `27` × 14 |
| `7F AC` | `00` × 170; `01` × 73; `03` × 197; `04` × 19; `06` × 20; `07` × 20; `08` × 12 |
| `7F B0` | `00` × 8 |
| `7F B1` | `00` × 5; `01` × 1; `02` × 1; `03` × 1; `04` × 1; `05` × 1; `06` × 2; `07` × 1; `08` × 1; `09` × 1; `0a` × 1; `0b` × 1; `0c` × 1; `0d` × 1; `0e` × 1; `0f` × 1; `10` × 1; `11` × 1; `12` × 1; `13` × 1; `14` × 1; `15` × 1; `16` × 1; `17` × 1; `18` × 1; `1b` × 1; `1c` × 1; `1d` × 1; `1e` × 1; `1f` × 1; `20` × 1 |
| `7F B2` | `09` × 3; `0a` × 3; `0b` × 3; `0c` × 3; `0d` × 3; `0e` × 3; `0f` × 3; `10` × 3; `11` × 3; `12` × 3; `13` × 3 |
| `7F B4` | `00` × 12; `01` × 22; `02` × 32 |
| `7F B5` | `00` × 36; `01` × 8; `02` × 4; `03` × 12; `04` × 12; `08` × 4 |
| `7F B7` | `00` × 2 |

### Observed tagged operands

These counts cover operands inside `01` controls, including grammar selectors and literal ids.

| Operand tag | Meaning | Occurrences |
|---|---|---|
| `81` | inline B | 563,270 |
| `82` | inline W | 904,464 |
| `C0` | reference slot 0 | 292,311 |
| `C1` | reference slot 1 | 31,204 |
| `C2` | reference slot 2 | 82,917 |
| `C3` | reference slot 3 | 9,657 |
| `C4` | reference slot 4 | 4,047 |
| `C5` | reference slot 5 | 434,089 |
| `C6` | reference slot 6 | 3,705 |
| `C7` | reference slot 7 | 4,236 |
| `C8` | reference slot 8 | 8,073 |
| `C9` | reference slot 9 | 1,779 |
| `CA` | reference slot 10 | 1,561 |
| `CB` | reference slot 11 | 1,487 |
| `CC` | reference slot 12 | 1,254 |
| `CD` | reference slot 13 | 1,040 |
| `CE` | reference slot 14 | 1,026 |
| `CF` | reference slot 15 | 1,134 |
| `D0` | reference slot 16 | 769 |
| `D1` | reference slot 17 | 544 |
| `D2` | reference slot 18 | 746 |
| `D3` | reference slot 19 | 488 |
| `D4` | reference slot 20 | 520 |
| `D5` | reference slot 21 | 504 |
| `D6` | reference slot 22 | 476 |
| `D7` | reference slot 23 | 308 |
| `D8` | reference slot 24 | 432 |
| `D9` | reference slot 25 | 274 |
| `DA` | reference slot 26 | 250 |
| `DB` | reference slot 27 | 390 |
| `DC` | reference slot 28 | 186 |
| `DD` | reference slot 29 | 221 |
| `DE` | reference slot 30 | 359 |
| `DF` | reference slot 31 | 124 |
| `E0` | reference slot 32 | 238 |
| `E1` | reference slot 33 | 501 |
| `E2` | reference slot 34 | 26 |
| `E3` | reference slot 35 | 118 |
| `E4` | reference slot 36 | 20 |
| `E5` | reference slot 37 | 10 |
| `E6` | reference slot 38 | 26 |
| `E7` | reference slot 39 | 662 |
| `E8` | reference slot 40 | 193 |
| `E9` | reference slot 41 | 141 |
| `EA` | reference slot 42 | 10 |
| `EB` | reference slot 43 | 2 |
| `EC` | reference slot 44: M[4] | 0 |
| `ED` | reference slot 45 | 1,444 |
| `EE` | reference slot 46: source grammatical gender | 0 |
| `EF` | reference slot 47: target grammatical gender | 0 |

The tag byte has two independent high bits and a six-bit selector:

| Bits | Mask | Meaning | Operands with bit set |
|---|---|---|---|
| 0 to 5 | `0x3F` | Reference-slot index when bit 6 is set; otherwise inline form 1 for B or 2 for W. | Not independent flags |
| 6 | `0x40` | Read a referenced parameter instead of an inline literal. | 889,502 |
| 7 | `0x80` | Excluded from operand decoding: the byte decoder masks with 0x7F, and the word decoder masks each payload byte likewise. | 2,357,236 |

For example, stored tag `C1` is `0x80 + 0x40 + 1`: ignored high bit, parameter-reference bit, and slot 1 (E[1]).
Inline tag `81` is `0x80 + 1`: inline byte form, followed by its two payload groups.
The byte decoder returns 255 for other inline forms; the word decoder returns -1 for inline forms other than 2.
Only slots 0 to 47 have assigned parameter pointers. Slots 48 to 63 have no assigned meaning and do not occur in the files.

Inline literal values range from 0 to 28,469; there are 254 distinct values.
Reference slots actually used are listed above; slots 44, 46 and 47 have zero occurrences.

### File ids, languages and zones

The file id is a logical DAT id, not `folder × 128 + filename` across the whole installation.
Resolve ids through the installation's file tables; different ids can refer to the same physical path.
For the installed language families below, `z` is a zone number and `k` an extra-file ordinal.
Ranges describe slots, including empty files, rather than promising a populated table in every slot.

| Family | Japanese ids | English ids | German ids | French ids |
|---|---|---|---|---|
| Zones z = 0..255 | 6120 + z | 6420 + z | 55865 + z | 56285 + z |
| Zones z = 256..299 | 85291 + (z−256) | 85591 + (z−256) | 85891 + (z−256) | 86191 + (z−256) |
| Extra messages, k = 0..1 | 57913 + k | 57945 + k | 57977 + k | 58009 + k |
| Extra messages, k = 0..32 | 68211 + k | 68511 + k | 68811 + k (populated through k=18) | 69111 + k (populated through k=18) |

The 1,284 nonempty tables comprise 336 Japanese, 337 English, 307 German and 304 French files.
Slot `z = 286` has no file in each extended zone family.
Japanese zone-family slots `z = 214` and `z = 219` use unmarked one-message variants.
German and French extended-zone slots `z = 288..299` are all-zero four-byte placeholders.
For example, zone 283 uses Japanese id `85318` and English id `85618`.

The client selects the language table with modes `0 = Japanese`, `1 = English`, `2 = German`, `3 = French`.
The English-text override redirects German and French modes to English.
For Japanese and English, the event-message file number equals `z` for zone tables, `1000 + k` for the first extra family, and `2000 + k` for the second.

The current selector's actual base values are:

| Resource index | Japanese | English | German | French |
|---|---|---|---|---|
| 107 | 6120 | 6420 | 57977 | 58009 |
| 108 | 57913 | 57945 | 68811 | 69111 |
| 109 | 68211 | 68511 | 85891 | 86191 |
| 110 | 85291 | 85591 | 0 | 0 |

For an event-message file number `f`, `0x100AE2D0` uses:

| File number f | DAT id |
|---|---|
| 0..255 | base[107] + f |
| 256..999 | base[110] + f − 256 |
| 1000..1999 | base[108] + f − 1000 |
| 2000..65535 | base[109] + f − 2000 |

At zone entry, an override `s` in `1000..1299` uses `base[109] + s − 1000`.
Otherwise the zone loader uses `base[107] + z` below 256, or `base[110] + z − 256` above it.
Thus override `1000 + k` and event-message file number `2000 + k` select the same id.
When a requested id matches the cached zone-message id, the event request reuses that decoded buffer.

Keep the installed family table separate from the current selector table for German and French.
For example, German resource index 107 contains `57977`, although its zone-0 language-family slot is `55865`.
Resource index 110 is zero for German and French; it is not their extended-zone family base.

### Shared message tables

The same file layout also stores shared message and name tables.
The zone-entry loader requests resource indices `99..106`, decodes their buffers and keeps them for indexed lookup.
The table below gives the file families by content, including their four-byte placeholders.

| Use | Japanese id | English id | German id | French id |
|---|---|---|---|---|
| Skill names | 7020 | 7021 | 55845 | 56265 |
| Message-flag names | 7022 | 7023 | 55846 | 56266 |
| Emotion messages | 7024 | 7025 | 55847 | 56267 |
| Battle messages | 7026 | 7027 | 55848 | 56268 |
| Status-effect names | 7028 | 7029 | 55849 | 56269 |
| System messages | 7030 | 7031 | 55850 | 56270 |
| Monster ability/action names | 7034 | 7035 | 55851 | 56271 |
| Unity messages | 7038 | 7039 | — | — |

Japanese and English resource indices `99..106` correspond to these eight rows.
German and French indices `99..105` correspond to the first seven rows.
Their index 106 already contains the zone-family base, `55865` or `56285`.

### Unmarked one-message variants

Japanese files `6334` (`ROM/23/23.DAT`, zone 214) and `6339` (`ROM/23/28.DAT`, zone 219) use the same offset-table layout without XOR.
Each file is 40 bytes: payload length 36, marker `0`, first offset `4`, and one 32-byte physical record span.
Each message occupies 30 bytes including its terminator, followed by `07 00`.
Both contain `7F 34 01` and `7F 31`, one occurrence of each per file.
These two files are separate from the 1,284 marked tables and their totals above.

### Four-byte empty files and zero files

`00 00 00 10` is a zero-length marked body, with no offset table and zero messages.
The four installed ids with this prefix are `56265`, `56266`, `56271` and `57914`.
`00 00 00 00` also has no table and represents zero messages to an extractor.
There are 51 such four-byte all-zero files:

`5820`, `5869`, `6019`, `6120`, `6169`, `6319`, `6420`, `6469`, `6619`, `6634`, `6639`, `55865`, `55914`, `55998`, `56054`, `56064`, `56079`, `56084`, `56094`, `56285`, `56334`, `56418`, `56474`, `56484`, `56499`, `56504`, `56514`, `85923`, `85924`, `85925`, `85926`, `85927`, `85928`, `85929`, `85930`, `85931`, `85932`, `85933`, `85934`, `86223`, `86224`, `86225`, `86226`, `86227`, `86228`, `86229`, `86230`, `86231`, `86232`, `86233`, `86234`.

These empty files are outside the 1,284 table-bearing files and their entry totals.
The eight all-zero 512-byte files `100430..100437` are separate placeholders; they are not zero-entry offset tables.
These belong with one-off and placeholder files.

## Reading it

1. Read the whole file. Accept the two four-byte empty forms separately.
2. Verify the 24-bit payload length. For marker `0x10`, decode bytes beginning at offset 4; marker `0` leaves them plain.
3. Read the first decoded word as table length and divide by four for the entry count.
4. Preserve index order. Bound each record by the next greater distinct start, or EOF.
5. For display, tokenize controls before decoding text; do not split messages at operand zero bytes.
6. For editing, retain raw control bytes, tails and index numbers, then rebuild offsets, length and XOR encoding.

This extractor returns raw decoded spans in message-index order, including their terminators and any trailing bytes.
Pass one or more DAT paths on the command line.

```python
from pathlib import Path
import struct
import sys

XOR = bytes(x ^ 0x80 for x in range(256))

def read_dialog(raw):
    """Return decoded record spans, bounded by the next greater distinct start or EOF."""
    assert len(raw) >= 4
    assert int.from_bytes(raw[:3], 'little') == len(raw) - 4
    if len(raw) == 4:
        assert raw in (b'\0\0\0\0', b'\0\0\0\x10')
        return []
    assert raw[3] in (0, 0x10)
    body = raw[4:].translate(XOR) if raw[3] == 0x10 else raw[4:]
    first, = struct.unpack_from('<I', body)
    assert 4 <= first <= len(body) and first % 4 == 0
    offsets = struct.unpack_from(f'<{first // 4}I', body)
    assert offsets[0] == first
    assert all(first <= a < len(body) for a in offsets)
    physical = sorted(set(offsets))
    ends = dict(zip(physical, (*physical[1:], len(body))))
    return [body[a:ends[a]] for a in offsets]

if __name__ == "__main__":
    for filename in sys.argv[1:]:
        records = read_dialog(Path(filename).read_bytes())
        print(filename, len(records), "entries")
```

The sample accepts all 1,284 table-bearing files and returns 11,518,467 entries.
The control walk reaches a standalone terminator for every entry without crossing its physical extraction bound.

## Not known yet

A message ends at its NUL byte. A 07 after that NUL is outside the message and does not add a newline. Unreferenced suffix bytes are not part of any displayed message.
Japanese and English use selector 107 for the zone-message base. German and French use selector 106.
Files 5820, 5869 and 6019 contain four zero bytes and no messages.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x1008A8C0` | Selects and loads the zone or override message file; saves its decoded buffer id |
| `0x1008A980` | Decodes the marked body and clears the marker |
| `0x10095520` | Loads shared localized message tables during zone entry |
| `0x10095620` | Reads one shared table and applies its requested decoding |
| `0x10096310` | Resolves a signed message index to its record pointer |
| `0x10096340` | Returns the greatest valid index from the first offset |
| `0x10096500` | Looks up a record in the localized zone-message buffer |
| `0x100AE2D0` | Maps an event-message file number and reuses or requests its buffer |
| `0x100AE3C0` | Copies the completed event-message read into its retained buffer |
| `0x100B26E0` | Builds query-menu headers and choices from 07 and 0B separators |
| `0x100BDD40` | Expands shared tagged controls 81..8A |
| `0x100BDC70` | Decodes a tagged byte operand or parameter reference |
| `0x100BDCD0` | Decodes a tagged word operand or parameter reference |
| `0x100BE150` | Expands Japanese tagged controls |
| `0x100BE850` | Expands English tagged controls and noun grammar |
| `0x100BF4D0` | Expands German tagged controls and noun grammar |
| `0x100C05F0` | Expands French tagged controls and noun grammar |
| `0x100C1740` | Walks message bytes and expands names, values and control sequences |
| `0x100C2DF0` | Copies text while retaining multibyte units and counted extended controls |
| `0x1011F460` | Converts CP932 text and remaps custom European glyphs |
| `0x101281E0` | Handles display segments, confirmation waits and timed controls 31..38 |
| `0x10127E20` | Counts down event wait ticks and advances dialogue |
| `0x10129A70` | Converts colour controls to glyph-stream instructions and handles FB/FC raw-byte mode |
| `0x10163800` | Applies inline and line-colour selectors while drawing glyphs |
| `0x1025CC20` | Selects the language-specific DAT-id table |
| `0x1025CC90` | Looks up a localized resource id and applies the English-text override |
| `0x1025CDF0` | Wraps text and uses 15 as a soft hyphen |
| `0x1025CD10` | Removes unused soft-hyphen markers from displayed text |
| `0x100BDA50` | Resolves the phrase-dictionary ability/command name for 7F 8F |
| `0x100BDB80` | Decodes the linkshell item name selected by 7F 81 |
| `0x100BDBC0` | Copies one slash-separated bracket choice and consumes the rest |
| `0x100C1280` | Assigns event, message and gender reference slots before expansion |
| `0x100C2CE0` | Applies case conversion while copying inserted text |
| `0x100C2F10` | Copies event parameters into the pending message and maps their slot numbers |
| `0x10137D60` | Converts signed event-window coordinates from pixels or percentages |
| `0x101619B0` | Adds the menu anchor to event-window pixel coordinates |
| `0x10162DE0` | Selects the even text row for localized resource 32 |
| `0x10163690` | Resolves fixed inline colours or configured chat-colour numbers |
| `0x101CA690` | Formats a Unix timestamp as configured local date and time |
| `0x101CA970` | Converts server-clock seconds to the game calendar |
| `0x10230320` | Selects a mission label and skips leading underscores |
| `0x10230A40` | Selects a quest label and skips one leading plus sign |
| `0x1025AF70` | Formats explicit German indefinite articles, kein- forms and welch- forms |
| `0x1025B0C0` | Renders queued German articles, quantifiers and noun forms |
| `0x1012B250` | Maps message kinds to their configured line colours. |
| `0x1012B280` | Resolves configured colour numbers, with a grey fallback. |
| `0x1022EEB0` | Loads mission-label tables and associates their category names. |
| `0x10230AE0` | Loads all eleven quest-label tables. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 6121–6168 (48 files) | `ROM3/1/39.DAT` to `ROM4/0/87.DAT` | 689108 to 1049336 |
| 6170–6318 (149 files) | `ROM4/0/89.DAT` to `ROM/23/7.DAT` | 685788 to 1245960 |
| 6320–6333 (14 files) | `ROM/23/9.DAT` to `ROM2/13/89.DAT` | 715072 to 894004 |
| 6335–6338 (4 files) | `ROM/23/24.DAT` to `ROM/23/27.DAT` | 779404 to 867152 |
| 6340–6375 (36 files) | `ROM/23/29.DAT` to `ROM/23/64.DAT` | 685480 to 1603760 |
| 6420–6675 (256 files) | `ROM3/2/10.DAT` to `ROM/25/64.DAT` | 4 to 1901604 |
| 7020–7031 (12 files) | `ROM/27/65.DAT` to `ROM/27/76.DAT` | 1044 to 59880 |
| 7034–7035 (2 files) | `ROM/27/79.DAT` to `ROM/27/80.DAT` | 73076 to 82660 |
| 7038–7039 (2 files) | `ROM/337/67.DAT` to `ROM/337/68.DAT` | 46024 to 58292 |
| 55845–55851 (7 files) | `ROM/167/109.DAT` to `ROM/167/115.DAT` | 1104 to 62600 |
| 55866–55913 (48 files) | `ROM/176/125.DAT` to `ROM/177/44.DAT` | 1148160 to 1664396 |
| 55915–55997 (83 files) | `ROM/177/46.DAT` to `ROM/167/21.DAT` | 1145996 to 1925624 |
| 55999–56053 (55 files) | `ROM/177/105.DAT` to `ROM/177/125.DAT` | 1147536 to 1435496 |
| 56055–56063 (9 files) | `ROM/167/58.DAT` to `ROM/167/66.DAT` | 1348180 to 1422608 |
| 56065–56078 (14 files) | `ROM/167/68.DAT` to `ROM/178/7.DAT` | 1180732 to 1415188 |
| 56080–56083 (4 files) | `ROM/167/73.DAT` to `ROM/167/76.DAT` | 1296380 to 1425608 |
| 56085–56093 (9 files) | `ROM/167/78.DAT` to `ROM/167/85.DAT` | 1145384 to 1232568 |
| 56095–56120 (26 files) | `ROM/167/87.DAT` to `ROM/167/108.DAT` | 1183004 to 2268292 |
| 56265–56271 (7 files) | `ROM/167/116.DAT` to `ROM/167/122.DAT` | 4 to 61208 |
| 56286–56333 (48 files) | `ROM/178/64.DAT` to `ROM/178/111.DAT` | 933768 to 1451236 |
| 56335–56417 (83 files) | `ROM/178/113.DAT` to `ROM/179/67.DAT` | 931812 to 1682432 |
| 56419–56473 (55 files) | `ROM/179/69.DAT` to `ROM/179/123.DAT` | 932992 to 1242064 |
| 56475–56483 (9 files) | `ROM/179/125.DAT` to `ROM/180/5.DAT` | 1156896 to 1229100 |
| 56485–56498 (14 files) | `ROM/180/7.DAT` to `ROM/180/20.DAT` | 964924 to 1222548 |
| 56500–56503 (4 files) | `ROM/180/22.DAT` to `ROM/180/25.DAT` | 1065232 to 1215072 |
| 56505–56513 (9 files) | `ROM/180/27.DAT` to `ROM/180/35.DAT` | 931108 to 1010700 |
| 56515–56540 (26 files) | `ROM/180/37.DAT` to `ROM/180/62.DAT` | 964636 to 2044804 |
| 57913–57914 (2 files) | `ROM/186/103.DAT` to `ROM/186/104.DAT` | 4 to 1279520 |
| 57945–57946 (2 files) | `ROM/186/97.DAT` to `ROM/186/98.DAT` | 775832 to 1513228 |
| 57977–57978 (2 files) | `ROM/186/99.DAT` to `ROM/186/100.DAT` | 888832 to 1845204 |
| 58009–58010 (2 files) | `ROM/186/101.DAT` to `ROM/186/102.DAT` | 815440 to 1565520 |
| 68211–68243 (33 files) | `ROM/214/63.DAT` to `ROM/376/32.DAT` | 685768 to 723496 |
| 68511–68543 (33 files) | `ROM/214/64.DAT` to `ROM/376/33.DAT` | 821548 to 875112 |
| 68811–68829 (19 files) | `ROM/214/65.DAT` to `ROM/288/60.DAT` | 1147824 to 1203700 |
| 69111–69129 (19 files) | `ROM/214/66.DAT` to `ROM/288/65.DAT` | 933296 to 988440 |
| 85291–85320 (30 files) | `ROM9/5/77.DAT` to `ROM/306/57.DAT` | 684304 to 1230068 |
| 85322–85334 (13 files) | `ROM/362/21.DAT` to `ROM/378/102.DAT` | 684304 to 800560 |
| 85591–85620 (30 files) | `ROM9/5/101.DAT` to `ROM/306/58.DAT` | 820052 to 1543016 |
| 85622–85634 (13 files) | `ROM/362/22.DAT` to `ROM/378/103.DAT` | 820052 to 956080 |
| 85891–85920 (30 files) | `ROM9/5/125.DAT` to `ROM/306/59.DAT` | 1144072 to 1703616 |
| 85922 | `ROM/362/23.DAT` | 1149364 |
| 86191–86220 (30 files) | `ROM9/6/21.DAT` to `ROM/306/60.DAT` | 929780 to 1480220 |
| 86222 | `ROM/362/24.DAT` | 934676 |

</details>
<!-- xidats:generated:end files -->
