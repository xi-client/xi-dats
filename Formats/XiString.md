# Indexed strings and message templates (XiString)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 53 files under 91 file IDs, from 28 to 56204 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 74 to 33414 bytes |
<!-- xidats:generated:end info -->

## What it is

These files hold names, menu text, connection messages, and message templates.
A template is text with places where numbers, names, or choices are inserted.
Startup loads the message and time-unit files into numbered slots; menu lookups fall back to those slots when their [DMsg](DMsg.md) reader is not ready.

## Layout

All integers are little-endian. Metadata means the offset and attributes stored beside each string.
Variable-length arrays below describe byte spans in the file.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct XiStringHeader {
    char signature[10];       // +0x00
    int16_t majorVersion;     // +0x0A
    int16_t minorVersion;     // +0x0C
    char characterCode[16];   // +0x0E
    uint8_t padding[2];       // +0x1E
    int32_t fileSize;         // +0x20
    int32_t entryCount;       // +0x24
    int32_t metadataBytes;    // +0x28
    int32_t dataBytes;        // +0x2C
    int32_t time;             // +0x30
    int32_t dateStamp;        // +0x34
};
struct XiStringEntry {
    uint32_t offset;          // +0x00
    uint16_t length;          // +0x04
    int16_t parameterCount;   // +0x06
    uint32_t storedTail;      // +0x08
};
struct LegacyEntry {          // majorVersion < 2; absent from installed files
    int16_t offset;           // +0x00
    uint16_t storedTail;      // +0x02
};
struct ControlPrefix {
    uint8_t marker[2];        // +0x00; FA 40
    uint8_t opcode;           // +0x02
};
struct EncodedValue {
    uint8_t tag;              // +0x00
    uint8_t payload[payloadBytes]; // +0x01; 1 byte for tag 1/2, 2 for tag 3
};
struct NestedTemplate {       // after opcode 0x81
    uint8_t indexByte;        // +0x00; low seven bits select the entry
    uint8_t storedByte;       // +0x01
    // +0x02: one EncodedValue per parameter of the nested entry.
};
struct SelectionTable {       // after opcode 0x82 and one EncodedValue
    uint8_t choiceCount[2];   // +0x00; packed integer
    uint8_t endOffset[2];     // +0x02; packed integer
    uint8_t choiceOffsets[2 * decodedChoiceCount]; // +0x04
};
struct ItemNameCommand {      // after opcode 0x8E; variable-size operands
    EncodedValue itemId;      // +0x00
    EncodedValue quantity;    // +itemIdBytes
    EncodedValue grammar;     // +(itemIdBytes + quantityBytes)
};
struct BranchSkip {           // after opcodes 0x84 through 0x8A
    int8_t distance;          // +0x00
};
#pragma pack(pop)
struct StringBytes {
    char text[length];        // +0x00; includes final NUL
};
```

The 56-byte header comes first, followed by `entryCount` twelve-byte metadata entries.
The string area starts at `56 + metadataBytes` and occupies the rest of the file.
A string is ordinary encoded text with optional control sequences, ending in NUL.

## Fields

The values cover all 91 file IDs, 53 distinct DAT paths, 16,226 entries, and 956 control sequences.
File-ID aliases count separately throughout this page.

### XiStringHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `signature` | `char[10]` | File identifier. | ASCII `XISTRING` and two zero bytes; one distinct value; 91 headers. |
| 0x0A | `majorVersion` | `int16_t` | Selects the twelve-byte entry layout for versions 2 or greater. | `2` = twelve-byte entries (91 files); values 3 to 32767 use the same layout (0 files). Values -32768 to 1 use four-byte legacy entries (0 files). |
| 0x0C | `minorVersion` | `int16_t` | Stored minor-version value; the client never reads it. Always 0 in these files. | `0` (91). |
| 0x0E | `characterCode` | `char[16]` | The PS2 tagStrFileHeaderType calls this CharacterCode: a 16-byte encoding-name slot. All installed files leave it empty; it does not select a different font decoder. | ASCII; 0 bytes; 1 distinct value. NUL-terminated and zero-padded to 16 bytes. `""` (91). |
| 0x1E | `padding` | `uint8_t[2]` | Padding. | Always 0. |
| 0x20 | `fileSize` | `int32_t` | Complete file length. | 50 values: 74, 75, 176, 213, 229, 275, 290, 312, 372, 380, 465, 568, 591, 624, 644, 700, 736, 818, 867, 870, 920, 1236, 1920, 2012, 3425, 3481, 3672, 4097, 5279, 5342, 5383, 5582, 6043, 6146, 6214, 6271, 6402, 6873, 8582, 9390, 10958, 11349, 11607, 11671, 13909, 14244, 14588, 14782, 31777, 33414 bytes; multiples of 1. |
| 0x24 | `entryCount` | `int32_t` | Number of entries. | 25 values: 1, 7, 8, 9, 10, 12, 13, 14, 16, 32, 34, 40, 81, 82, 115, 124, 143, 170, 184, 230, 231, 251, 256, 271, 653 entries; multiples of 1. |
| 0x28 | `metadataBytes` | `int32_t` | Metadata length; equals `entryCount * 12`. | 25 values: 12, 84, 96, 108, 120, 144, 156, 168, 192, 384, 408, 480, 972, 984, 1380, 1488, 1716, 2040, 2208, 2760, 2772, 3012, 3072, 3252, 7836 bytes; multiples of 12. |
| 0x2C | `dataBytes` | `int32_t` | String area length. | 51 values: 6, 7, 24, 63, 64, 73, 77, 90, 111, 124, 128, 180, 184, 200, 204, 325, 334, 403, 415, 456, 524, 594, 892, 984, 1012, 1653, 1709, 2214, 2632, 3057, 3143, 3274, 3287, 3486, 3735, 3745, 4602, 4607, 4778, 5766, 6574, 8521, 8694, 8843, 9343, 10601, 10936, 11520, 11714, 23885, 25522 bytes; multiples of 1. |
| 0x30 | `time` | `int32_t` | The PS2 tagStrFileHeaderType calls this Time. Every installed file stores 0, so these files do not establish a calendar encoding for this word. | `0` (91). |
| 0x34 | `dateStamp` | `int32_t` | Stored stamp compared by the slot-date query. | `302181700` (60); `302181740` (2); `302201600` (6); `303251630` (4); `303271600` (1); `304091210` (10); `304231515` (6); `307021408` (2). |

Every stored file has `fileSize == 56 + metadataBytes + dataBytes`.
The client’s text lookup computes the string base from `56 + 12 * entryCount`.

### XiStringEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset` | `uint32_t` | String start relative to the string area. | 0 to 25489 bytes; multiples of 1. |
| 0x04 | `length` | `uint16_t` | The PS2 tagStrInfoType calls this signed 16-bit field Size. Going by the values, it counts stored string bytes including the NUL. Text lookup uses the offset, not this length. | 1 to 583 bytes; multiples of 1. |
| 0x06 | `parameterCount` | `int16_t` | Number of integer arguments consumed by this message template. | 5 values: 0, 1, 2, 3, 4 arguments; multiples of 1. |
| 0x08 | `storedTail` | `uint32_t` | The PS2 tagStrInfoType splits this word into signed 16-bit MaxSize at +8 and Pad at +10. The installed MaxSize halves are all 0; the varying upper halves occupy Pad. Text lookup does not use either half. | 0 to 3868065792 raw integer units; multiples of 65536. |

Offsets advance in metadata order with no gaps or overlaps.
The first offset is zero; the final offset plus length equals `dataBytes`.
The formatter reads `parameterCount` integer arguments after the caller’s replacement-string arguments.

### LegacyEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `offset` | `int16_t` | String start relative to the end of the four-byte entry array. | Client path for major versions below 2; no installed instances. |
| 0x02 | `storedTail` | `uint16_t` | The PS2 tagStrInfoTypeVer1_1 calls this signed 16-bit field Size. Legacy text lookup skips it. The unversioned parameter-count reader can overlap another legacy row, so this byte range is not universally unread. | No installed instances. |

### String bytes

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `text` | `char[]` | Text, formatting controls, and final NUL. | Client Shift-JIS based bytes; 1 to 583 bytes; 4,818 distinct values. Exactly one NUL at the end; no padding. |

Ordinary text uses one-byte characters and Shift-JIS byte pairs. The client also uses extended `0x85` pairs for European letters.
Keep text bytes when a general Shift-JIS decoder cannot map those pairs.

### ControlPrefix

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `marker` | `uint8_t[2]` | Starts a formatting control. | `FA 40` in all 956 stored controls. |
| 0x02 | `opcode` | `uint8_t` | Operation; operands follow this byte. | The complete accepted set and all stored counts appear directly below. |

| Value | Meaning and operands | Records |
|---|---|---|
| `0x81` | Nested template. One index byte, one unused byte, then the nested entry’s integer arguments as EncodedValue records. | 38 |
| `0x82` | Choose alternative. One EncodedValue selector, then SelectionTable and all alternatives. | 14 |
| `0x83` | Compare. Two EncodedValue records; sets equal, less, and greater results. | 118 |
| `0x84` | Skip. One BranchSkip; always jump. | 118 |
| `0x85` | Skip if equal. One BranchSkip. | 12 |
| `0x86` | Skip if unequal. One BranchSkip. | 46 |
| `0x87` | Skip if greater. One BranchSkip. | 0 |
| `0x88` | Skip if less. One BranchSkip. | 0 |
| `0x89` | Skip if at least. One BranchSkip. | 60 |
| `0x8A` | Skip if at most. One BranchSkip. | 0 |
| `0x8B` | Decimal number. One EncodedValue; writes decimal digits. | 318 |
| `0x8C` | Replacement text. One EncodedValue; zero-based index into caller-provided strings. | 112 |
| `0x8D` | End alternative. No operands; jump to the active selection’s end. | 112 |
| `0x8E` | Item name. Three EncodedValue records: item ID, quantity, and grammatical case/article mode. | 8 |

Other opcode bytes have no effect and consume only the two marker bytes and opcode.
No stored control uses them.
The client accepts `FA` followed by any valid text-pair trail byte: `0x40` to `0x7E` or `0x80` to `0xFC`.
Every stored control uses `FA 40`.

### EncodedValue

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `tag` | `uint8_t` | 1: one-based parameter reference. 2: seven-bit literal. 3: fourteen-bit literal. | `1` = parameter reference (504); `2` = seven-bit literal (0); `3` = fourteen-bit literal (238). Other bytes decode no value and consume no bytes (0 operands). |
| 0x01 | `payload` | `uint8_t[1 or 2]` | Tag 1/2: low seven bits of one byte. Tag 3: low seven bits of two bytes, low group first. | Stored bytes: 7 values: 128, 129, 130, 131, 132, 138, 140 byte units; multiples of 1. Tag 1 parameter index: 4 values: 1, 2, 3, 4 argument indices; multiples of 1. Tag 3 literal: 5 values: 0, 1, 3, 10, 12 integer units; multiples of 1. The client accepts tag-2 literals from 0 to 127; none occur in the files. |

For a packed two-byte integer, `value = (first & 0x7F) + ((second & 0x7F) << 7)`.
The client accepts packed values from 0 to 16383; each payload byte’s high bit is ignored.
Parameter reference 1 selects the first integer argument, not the first replacement string.

### NestedTemplate

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `indexByte` | `uint8_t` | Low seven bits select an entry in string slot 0; bit 7 is ignored. | Stored bytes: 128, 129, 130, 131, 133, 134. Decoded entries and meanings follow. |
| 0x01 | `storedByte` | `uint8_t` | Skipped byte between the nested entry index and its parameter list. Always 0x81 in the 38 installed nested templates; its value does not select the nested text. | `129` (38). |

| Value | Meaning | Records |
|---|---|---|
| 0 | Going by the values, format a number of hours. | 2 |
| 1 | Going by the values, format a number of minutes. | 2 |
| 2 | Going by the values, format a number of seconds. | 2 |
| 3 | Going by the values, format a number of days. | 2 |
| 4 | Going by the values, select a possessive word: his, her, or their in English. | 0 |
| 5 | Going by the values, print a number with at least two digits, adding a leading zero below 10. | 24 |
| 6 | Going by the values, select a month abbreviation; English uses Jan. through Dec. for 1 through 12 and dummy for 0. | 6 |

The client accepts indices 0 to 127, each naming that slot’s entry; the loaded slot supplies their text.

All 38 stored nested calls pass one EncodedValue argument.
The client takes the required count from the selected slot-0 entry’s `parameterCount`.
Startup loads slot 0 from file 45 for Japanese or file 63 for English.

### SelectionTable

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `choiceCount` | `uint8_t[2]` | Number of alternatives, decoded as a packed integer. | 2 values: 3, 13 alternatives; multiples of 1. |
| 0x02 | `endOffset` | `uint8_t[2]` | Packed byte offset of the selection end. | 9 values: 32, 33, 37, 56, 123, 124, 126, 148, 152 bytes; multiples of 1. |
| 0x04 | `choiceOffsets` | `uint8_t[2 * choiceCount]` | Packed byte offset for each alternative. | 45 values: 12, 18, 21, 24, 29, 32, 35, 40, 47, 49, 50, 54, 55, 59, 61, 62, 67, 68, 69, 74, 75, 76, 81, 82, 88, 89, 95, 96, 97, 99, 102, 103, 104, 107, 109, 110, 111, 116, 117, 118, 119, 126, 129, 137, 140 bytes; multiples of 1. |

Selection offsets are relative to the start of opcode 0x82’s operands, immediately after its three-byte prefix.
Alternatives follow the offset table. Their 0x8D controls skip the unselected alternatives.
The selector is zero-based. A selector below zero or at least `choiceCount` skips the entire selection.

### ItemNameCommand

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `itemId` | `EncodedValue` | Item identifier used to load its name. | Parameter reference 1 in all 8 commands; actual item ID comes from the caller. |
| variable | `quantity` | `EncodedValue` | Item count used to choose singular or plural text. | Parameter reference 2 in all 8 commands; actual item count comes from the caller. |
| variable | `grammar` | `EncodedValue` | Article mode in English; grammatical case in German; ignored in Japanese and French. | All eight commands store a literal; its values follow. |

| Value | Meaning | Records |
|---|---|---|
| 0 | English singular: add `a` or `an`. German: nominative case. | 6 |
| 1 | English singular: omit article. German: genitive case. | 1 |
| 2 | English singular: omit article. German: dative case; accepted by the client. | 0 |
| 3 | English singular: omit article. German: accusative case. | 1 |

Item IDs refer to [item information](ItemInfo.md); for example, ID 4096 is Fire Crystal.
Replacement-string index 0 selects the first string supplied by the caller; index 1 selects the second.
Integer parameter references instead start at 1, as described above.

English uses singular text for quantity 1, otherwise plural text.
For an English singular, grammar 0 adds `a` or `an`; any nonzero grammar value omits that article.
German uses singular text for quantity 1, otherwise plural text.
Case chooses word endings for a noun’s role in a sentence.
French uses plural text for quantities above 1, otherwise singular text.
Japanese uses the item name without quantity-dependent changes.

### BranchSkip

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `distance` | `int8_t` | Jump distance after this byte; a false condition only consumes the byte. | 25 values: 2, 4, 5, 6, 7, 8, 9, 10, 11, 13, 16, 17, 19, 27, 29, 37, 38, 42, 45, 46, 47, 49, 54, 55, 56 bytes; multiples of 1. |

The client reads branch distances as signed bytes, from -128 to 127 bytes.
A taken branch resumes at `distanceBytePosition + 1 + distance`.
Control operands and ordinary text together cover every string byte before its NUL.

## Reading it

1. Read the 56-byte header and the twelve-byte entries used by major version 2.
2. Add each offset to `56 + metadataBytes` and extract `length` bytes.
3. Preserve the final NUL and the unused stored fields when editing.
4. For display, expand the controls using the entry’s integer parameters and the caller’s replacement strings.

This sample extracts every stored entry without changing formatting bytes.

```python
import struct
import sys

def read_strings(path):
    b = open(path, 'rb').read()
    assert b[:10] == b'XISTRING\0\0'
    assert struct.unpack_from('<h', b, 10)[0] == 2
    size, count, metadata, data = struct.unpack_from('<4i', b, 32)
    assert metadata == count * 12 and size == len(b) == 56 + metadata + data
    end = 0
    for i in range(count):
        offset, length, parameter_count, stored_tail = struct.unpack_from('<IHhI', b, 56 + i * 12)
        assert offset == end
        raw = b[56 + metadata + offset:56 + metadata + offset + length]
        assert raw[-1:] == b'\0' and raw.count(0) == 1
        end += length
        yield raw[:-1], (parameter_count, stored_tail)
    assert end == data

if __name__ == '__main__':
    for text, attributes in read_strings(sys.argv[1]):
        print(text, attributes)
```

## Not known yet

- Calendar encoding of `time` and `dateStamp`.
The PS2 tagStrInfoType splits this word into signed 16-bit MaxSize at +8 and Pad at +10. The installed MaxSize halves are all 0; the varying upper halves occupy Pad. Text lookup does not use either half.
The PS2 tagStrFileHeaderType names the field CharacterCode. It reserves space for an encoding name, but all installed files leave it blank. The text still reaches the ordinary game-text decoder.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x101551B0` | Loads Japanese startup slots, including files 45, 30, and 32. |
| `0x101551F0` | Loads English startup slots, including files 63, 48, and 50. |
| `0x101552D0` | Selects startup files by language and English override. |
| `0x101546B0` | Loads a whole XiString image into a numbered slot. |
| `0x10154710` | Assigns an image to a slot. |
| `0x10154730` | Compares the stored date stamp with a requested value. |
| `0x10154750` | Reads text through the four-byte legacy entry layout. |
| `0x10154780` | Uses major version, entry count, and twelve-byte offsets to find text. |
| `0x101547C0` | Reads an entry’s signed integer-parameter count. |
| `0x101545E0` | Uses a DMsg reader when ready, otherwise a loaded XiString slot. |
| `0x101545B0` | Returns text selected by table number and entry index. |
| `0x10154810` | Formats a message with integer arguments. |
| `0x10154840` | Formats a message with replacement strings and integer arguments. |
| `0x10155100` | Reads parameterCount and collects caller arguments. |
| `0x101549D0` | Expands literals, nested templates, alternatives, comparisons, and substitutions. |
| `0x101547F0` | Recognizes a formatting-control prefix. |
| `0x10154870` | Decodes the two-byte seven-bit-group integer. |
| `0x10154890` | Decodes parameter references and integer literals. |
| `0x101548F0` | Writes a substituted decimal integer. |
| `0x101549B0` | Tests whether the next two bytes form a text pair. |
| `0x10154970` | Checks the lead and trail ranges of a text pair. |
| `0x1025AB90` | Queues the German item name with its case and singular/plural choice. |
| `0x1025A430` | Selects German article text by case, number, and gender. |
| `0x10259770` | Selects a German noun ending from the case and number. |

## Files

| File ID | DAT path | Contents | Language |
|---|---|---|---|
| 28 | `ROM/159/60.DAT` | File-operation and download messages | Japanese |
| 29 | `ROM/97/18.DAT` | Error messages | Japanese |
| 30 | `ROM/97/8.DAT` | Lobby connection messages | Japanese |
| 31 | `ROM/97/19.DAT` | Game messages | Japanese |
| 32 | `ROM/97/20.DAT` | Message templates | Japanese |
| 33 | `ROM/97/21.DAT` | Interface labels | Japanese |
| 34 | `ROM/97/22.DAT` | Character-selection labels | Japanese |
| 35 | `ROM/97/23.DAT` | Menu titles | Japanese |
| 36 | `ROM/97/24.DAT` | Menu help | Japanese |
| 37 | `ROM/97/25.DAT` | Direction names | Japanese |
| 38 | `ROM/97/26.DAT` | Weather names | Japanese |
| 39 | `ROM/97/27.DAT` | Day names | Japanese |
| 40 | `ROM/97/28.DAT` | Moon-phase names | Japanese |
| 41 | `ROM/97/30.DAT` | Region names | Japanese |
| 42 | `ROM/97/31.DAT` | Character-name errors | Japanese |
| 43 | `ROM/97/32.DAT` | Dummy text | Japanese |
| 44 | `ROM/97/33.DAT` | Dummy text | Japanese |
| 45 | `ROM/118/102.DAT` | Time-unit templates | Japanese |
| 46 | `ROM/159/61.DAT` | File-operation and download messages | English |
| 47 | `ROM/97/35.DAT` | Error messages | English |
| 48 | `ROM/97/36.DAT` | Lobby connection messages | English |
| 49 | `ROM/97/37.DAT` | Game messages | English |
| 50 | `ROM/97/38.DAT` | Message templates | English |
| 51 | `ROM/97/39.DAT` | Interface labels | English |
| 52 | `ROM/97/40.DAT` | Character-selection labels | English |
| 53 | `ROM/97/41.DAT` | Menu titles | English |
| 54 | `ROM/97/42.DAT` | Menu help | English |
| 55 | `ROM/97/43.DAT` | Direction names | English |
| 56 | `ROM/97/44.DAT` | Weather names | English |
| 57 | `ROM/97/45.DAT` | Day names | English |
| 58 | `ROM/97/46.DAT` | Moon-phase names | English |
| 59 | `ROM/97/48.DAT` | Region names | English |
| 60 | `ROM/97/49.DAT` | Character-name errors | English |
| 61 | `ROM/97/50.DAT` | Dummy text | English |
| 62 | `ROM/97/51.DAT` | Dummy text | English |
| 63 | `ROM/118/103.DAT` | Time-unit templates | English |
| 64 | `ROM/97/52.DAT` | Character-selection labels | English |
| 65 | `ROM/97/53.DAT` | Zone names | English |
| 66 | `ROM/97/54.DAT` | Short zone names | English |
| 67 | `ROM/118/104.DAT` | Job abbreviations | English |
| 68 | `ROM/97/55.DAT` | Job names | English |
| 69 | `ROM/118/105.DAT` | Race names | English |
| 70 | `ROM/97/29.DAT` | Job names | Japanese |
| 71 | `ROM/97/56.DAT` | Zone names | Japanese |
| 72 | `ROM/97/57.DAT` | Zone names | English |
| 55475 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55476 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55477 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55478 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55479 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55480 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55481 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55482 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55483 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55484 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55485 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55486 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55487 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55488 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55489 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55490 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55491 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55492 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55493 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55494 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55495 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55496 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55499 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55500 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55501 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55502 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55503 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55527 | `ROM/165/55.DAT` | Lobby connection messages | Japanese |
| 55529 | `ROM/165/57.DAT` | Message templates | Japanese |
| 55541 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55542 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55543 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55544 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55647 | `ROM/165/71.DAT` | Lobby connection messages | English |
| 55649 | `ROM/165/73.DAT` | Message templates | English |
| 55655 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55656 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55662 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55663 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55664 | `ROM/97/56.DAT` | Zone names | Japanese |
| 55767 | `ROM/176/79.DAT` | Lobby connection messages | German |
| 55769 | `ROM/176/81.DAT` | Message templates | German |
| 55784 | `ROM/97/56.DAT` | Zone names | Japanese |
| 56187 | `ROM/178/18.DAT` | Lobby connection messages | French |
| 56189 | `ROM/178/20.DAT` | Message templates | French |
| 56204 | `ROM/97/56.DAT` | Zone names | Japanese |

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 28–72 (45 files) | `ROM/159/60.DAT` to `ROM/97/57.DAT` | 74 to 33414 |
| 55475–55496 (22 files) | `ROM/97/56.DAT` to `ROM/97/56.DAT` | 6271 to 6271 |
| 55499–55503 (5 files) | `ROM/97/56.DAT` to `ROM/97/56.DAT` | 6271 to 6271 |
| 55527 | `ROM/165/55.DAT` | 11349 |
| 55529 | `ROM/165/57.DAT` | 3672 |
| 55541–55544 (4 files) | `ROM/97/56.DAT` to `ROM/97/56.DAT` | 6271 to 6271 |
| 55647 | `ROM/165/71.DAT` | 11671 |
| 55649 | `ROM/165/73.DAT` | 4097 |
| 55655–55656 (2 files) | `ROM/97/56.DAT` to `ROM/97/56.DAT` | 6271 to 6271 |
| 55662–55664 (3 files) | `ROM/97/56.DAT` to `ROM/97/56.DAT` | 6271 to 6271 |
| 55767 | `ROM/176/79.DAT` | 14782 |
| 55769 | `ROM/176/81.DAT` | 6043 |
| 55784 | `ROM/97/56.DAT` | 6271 |
| 56187 | `ROM/178/18.DAT` | 14588 |
| 56189 | `ROM/178/20.DAT` | 6214 |
| 56204 | `ROM/97/56.DAT` | 6271 |
<!-- xidats:generated:end files -->
