# Help Desk browser text

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1 files under 1 file IDs, from 5813 to 5813 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 57205 to 57205 bytes |
<!-- xidats:generated:end info -->

## What it is

This script builds the Help Desk’s question pages, choices, input fields, and links.
The browser reads file 5813 when it opens its dataset.
The same script carries Japanese, English, German, and French text.

## Layout

A quoted token is one argument surrounded by double quotes, so spaces belong to the argument.
The format is text from start to end; byte offsets vary with each line’s length.

```cpp
// Variable-length notation; not a fixed-size C object.
struct HelpDeskLine {
    char content[lineBytes - 1]; // +0x00; indentation, keyword, arguments
    uint8_t lineEnd;             // +(lineBytes - 1); LF
};
```

Sections nest as follows:

| Section | Opens with | Contents | Closes with |
|---|---|---|---|
| Dataset | `DEF DATASET datasetId` | Nodes and links | `END DATASET` |
| Selection node | `DEF SELECTNODE nodeId` | Label, header, help, attributes, choices, conditions | `END NODE` |
| Question node | `DEF QUESTIONNODE nodeId` | Label, header, help, attributes, input fields | `END NODE` |
| Link | `DEF LINK linkId` | Mode and three identifiers | `END LINK` |

Whitespace separates tokens outside quotes; `#` begins a comment outside quotes.
The tokenizer keeps a high-bit byte and its following byte together, so multibyte characters do not split tokens.
The parser takes at most 32 tokens per line.
Within text, `\"` becomes a quote and `\n` becomes LF.
A backslash followed by three decimal digits becomes the low byte of `64*d0 + 8*d1 + d2`; digits 8 and 9 are accepted too.
Other backslash sequences keep the backslash unchanged.

## Fields

The values cover file 5813: 57,205 bytes and 487 LF-terminated lines.
The complete text defines one dataset, 48 selection nodes, six question nodes, and 43 links.

### HelpDeskLine

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `content` | `char[]` | Indentation, keyword, and argument tokens up to LF. | Client Shift-JIS based text; 10 to 2329 bytes; 304 distinct values. No padding. 6 values: 2, 3, 4, 5, 6, 8 tokens per line; multiples of 1. |
| variable | `lineEnd` | `uint8_t` | Line terminator. | 0x0A (LF) in all 487 lines. The client also accepts CR and CRLF. |

Lines contain no fixed binary header. The first line is `DEF DATASET 2003022101`.
The parser carries unfinished lines across its 2,048-byte input blocks.
Three stored lines exceed one block; line parsing continues across those block boundaries.

### Keywords

| Value | Meaning | Lines |
|---|---|---|
| `DEF` | Open a dataset, node, or link. | 98 |
| `LABEL` | Internal node label and fallback text. | 54 |
| `HEADER` | Localized node heading. | 54 |
| `HELP` | Node help string. | 54 |
| `EVAL` | Enable a named attribute. | 14 |
| `SLOT` | Add a choice or input field to a node. | 50 |
| `END` | Close the named section. | 98 |
| `DISP` | Set a slot display condition. | 22 |
| `UP` | Link a source node’s branch to a target node. | 43 |
| `IGNORE` | Disable a named attribute. | 0 |
| `GOTO` | Set a slot navigation condition. | 0 |
| `DOWN` | Link mode 0: keep the destination but omit this branch from nonzero-link traversal. | 0 |
| `HIDE` | Link mode 2: keep the destination without making an otherwise hidden slot visible. | 0 |
| `SLOTnn` | Add slot nn, putting its decimal number after SLOT. | 0 |
| `SUBSLOT` | Add an enabled or disabled child entry to a question input slot. | 0 |

`SUBSLOT` applies to question nodes. None of these additional spellings occur in the file.

### Section identifiers

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| variable | `datasetId` | decimal token | Identifier after `DEF DATASET`. | `2003022101` (1). |
| variable | `selectionNodeId` | decimal token | Identifier after `DEF SELECTNODE`. | `0` (1); `1` (1); `2` (1); `9` (1); `10` (1); `11` (1); `12` (1); `13` (1); `14` (1); `15` (1); `16` (1); `17` (1); `18` (1); `19` (1); `20` (1); `21` (1); `22` (1); `23` (1); `24` (1); `25` (1); `26` (1); `27` (1); `28` (1); `29` (1); `30` (1); `31` (1); `32` (1); `33` (1); `34` (1); `35` (1); `36` (1); `37` (1); `38` (1); `39` (1); `40` (1); `41` (1); `42` (1); `43` (1); `44` (1); `45` (1); `46` (1); `47` (1); `48` (1); `49` (1); `50` (1); `51` (1); `52` (1); `53` (1). |
| variable | `questionNodeId` | decimal token | Identifier after `DEF QUESTIONNODE`. | `3` (1); `4` (1); `5` (1); `6` (1); `7` (1); `8` (1). |
| variable | `linkId` | decimal token | Identifier after `DEF LINK`. | `1` (1); `2` (1); `3` (1); `4` (1); `5` (1); `6` (1); `7` (1); `8` (1); `9` (1); `10` (1); `11` (1); `12` (1); `13` (1); `14` (1); `15` (1); `16` (1); `17` (1); `18` (1); `19` (1); `20` (1); `21` (1); `22` (1); `23` (1); `24` (1); `25` (1); `26` (1); `27` (1); `28` (1); `29` (1); `30` (1); `31` (1); `32` (1); `33` (1); `34` (1); `35` (1); `36` (1); `37` (1); `38` (1); `39` (1); `40` (1); `41` (1); `42` (1); `43` (1). |

Node IDs identify browser pages; a slot is a choice or input field on one page.
Going by the values, node 0 is the root page and node 3 is the harassment-report question page.
Link IDs name link records, while sourceId and targetId refer to these node IDs.
Slot IDs are local: slot 1 means the first named choice on that particular node.
`END NODE` closes either node kind, `END LINK` closes a link, and `END DATASET` closes the outer section.

### Node text

Lengths below count bytes inside the stored quotes, before backslash escapes are decoded.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| variable | `label` | quoted token | Node label; used as fallback slot text when linked slot text is empty. | Client Shift-JIS based bytes; 0 to 34 bytes; 46 distinct values. No NUL or fixed padding in quoted tokens. `""` (9); `ROOT NODE` (1); `[GMコール]スタック` (1); `[GMコール]ハラスメント` (1); `[GMコール]マイルーム内スタック` (1); `[GMコール]一般` (1); `[GMコール]通行妨害` (1); `[QUESTION]未使用` (1); `[機器]キーボード不調[PS2]` (1); `[機器]キーボード不調[WIN]` (1); `[機器]コントローラ不可[WIN]` (1); `[機器]トップ` (1); `[機器]大文字：PS2` (1); `[機器]大文字：WIN` (1); `[機器]通信切れ` (1); `[機器]反応が遅い` (1); `[規約違反]規約は読んでいる` (1); `[規約違反]規約違反トップ` (1); `[規約違反]説明` (1); `[終端]ゲームに戻る` (1); `[終端]ブラックリスト` (1); `[終端]未使用` (1); `[進行障害]ログアウト不可` (1); `[進行障害]移動不可[PS2]` (1); `[進行障害]移動不可[WIN]` (1); `[進行障害]移動不可（マイルーム内）` (1); `[進行障害]障害トップ` (1); `[進行障害]通行妨害` (1); `[進行障害]任意` (1); `[操作]その他` (1); `[操作]アイテム整理[PS2]` (1); `[操作]アイテム整理[WIN]` (1); `[操作]カメラ回転不可[WIN]` (1); `[操作]クエスト` (1); `[操作]トレード` (1); `[操作]パーティ` (1); `[操作]会話フィルタ` (1); `[操作]会話固定：PS2` (1); `[操作]会話固定：WIN` (1); `[操作]回復：PS2` (1); `[操作]回復：WIN` (1); `[操作]攻撃不可[PS2]` (1); `[操作]攻撃不可[WIN]` (1); `[操作]操作がわからないトップ` (1); `[操作]歩く[PS2]` (1); `[操作]歩く[WIN]` (1). |
| variable | `header` | four quoted tokens | Heading in Japanese, English, German, and French order. | Client Shift-JIS based bytes; 0 to 682 bytes; 150 distinct values. No NUL or fixed padding in quoted tokens. |
| variable | `help` | quoted token | Help text for this node. | Client text; 0 bytes; 1 distinct value. No padding. `""` (54). |

`HEADER` chooses token `languageIndex + 1`, falling back to the first language token when absent.
`LABEL` and `HELP` each use their first text argument.
Text uses the client’s Shift-JIS based encoding, including extended `0x85` pairs for European letters.
Keep text as bytes when a general Shift-JIS decoder cannot map those pairs.

### Attributes

`EVAL "category.item"` enables an attribute; `IGNORE "category.item"` disables it.
Split at the first period. `EVAL "category.*"` enables the whole category.
Use `IGNORE "category.item"` to disable an individual item.
The client stores each name in at most fifteen six-bit characters; these names are uppercase ASCII.

| Value | Meaning | Records |
|---|---|---|
| `GAME.INFIELD` | Text off when zone flag bit 8 is set; otherwise text on. | 1 |
| `GAME.GMTIME` | Text 1 when the local minute modulo 10 is below 5; otherwise text 0. | 1 |
| `GENERIC.PLATFORM` | Text `win` for this client platform. | 1 |
| `GENERIC.VERSION` | Client version text. | 1 |
| `GMREPORT.GMCALL` | Mark the report as a GM call. | 5 |
| `GMREPORT.HARASSMENT` | Mark a harassment report. | 1 |
| `GMREPORT.STUCK` | Mark a stuck-character report. | 2 |
| `EXEC.RESCUE` | Request character rescue. | 1 |
| `GMREPORT.BLOCK` | Mark a blocking report. | 1 |
| `EXEC.LOGOUT` | Request logout. | 0 |
| `EXEC.POLEXIT` | Return to PlayOnline. | 0 |
| `GMREPORT.NOTICE` | Mark a notice report. | 0 |

Attribute tokens in the file use ASCII without padding: 11 to 19 bytes; 9 distinct values.

### Slots

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| variable | `slotId` | decimal token | Choice/input identifier local to its node. | `1` (17); `2` (9); `3` (4); `4` (4); `5` (3); `6` (2); `7` (2); `8` (1); `9` (1); `10` (1); `11` (1); `12` (1); `13` (1); `14` (1); `15` (1); `16` (1). |
| variable | Input-slot label. The parser uses its visibility suffix, not REQUIRE as a separate input rule. | quoted token | Stored type label and visibility suffix. | ASCII; 13 bytes; 1 distinct value; no padding. `Input:REQUIRE` (5). |
| variable | `entryValue` | quoted token | History attribute path receiving the edited input. | ASCII; 12 bytes; 1 distinct value; no padding. `GMCALL.INPUT` (5). |
| variable | `text` | four quoted tokens | Slot text in Japanese, English, German, and French order. | Client Shift-JIS based bytes; 4 to 121 bytes; 139 distinct values. No padding. |

Selection syntax is `SLOT slotId "ja" "en" "de" "fr"`.
Question syntax is `SLOT slotId "entryType" "entryValue" "ja" "en" "de" "fr"`.
Language selection falls back to the first text when the requested token is absent.
The five question input records store `Input:REQUIRE` and `GMCALL.INPUT` as their type and value strings.
A colon suffix other than `:HIDE` sets the slot’s shown flag.
`Input` is a stored label; `:REQUIRE` makes the slot visible.
The question menu opens a text editor for each selected input row.
Submitting edited text writes it to the history attribute named by `entryValue`, here `GMCALL.INPUT`.
`SLOTnn` puts the decimal slot number after the keyword instead of in a separate token.
Selection-node `SLOTnn` uses only its first text token.
Question-node `SLOTnn` selects localized text as `SLOT` does.
`SUBSLOT parentSlotId dataId state "text"` adds a subslot to the named question slot.
`dataId` is a positive decimal identifier. `Disable` disables it; other state tokens enable it.
The client uses one text token here, without language selection. No subslots occur in this file.

| Value | Meaning | Records |
|---|---|---|
| Disable | Disable this subslot. | 0 |
| Enable (and other state text) | Enable this subslot. | 0 |

### Conditions

`DISP slotId "field.subfield" "type:comparison" "value"` controls whether a slot is displayed.
`GOTO` uses the same arguments for a slot’s navigation condition.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| variable | `slotId` | decimal token | Slot receiving the condition. | `1` (4); `2` (3); `3` (1); `4` (1); `5` (3); `6` (1); `7` (2); `8` (1); `11` (1); `12` (1); `13` (1); `14` (1); `15` (1); `16` (1). |
| variable | `selector` | quoted token | Attribute compared by the condition. | ASCII; 12 to 16 bytes; 2 distinct values; no padding. `GENERIC.PLATFORM` (18); `GAME.INFIELD` (4). |
| variable | `typeComparison` | quoted token | Stored type and comparison operator. | ASCII; 4 bytes; 2 distinct values; no padding. `S:eq` (20); `S:ne` (2). |
| variable | `value` | quoted token | Value to compare. | ASCII; 2 to 4 bytes; 4 distinct values; no padding. `ps2` (8); `win` (9); `on` (4); `none` (1). |

Condition type, before the colon:

| Value | Meaning | Records |
|---|---|---|
| S | Compare attribute and value as byte strings. | 22 |
| I | Parse attribute and value as decimal integers, then compare. | 0 |
| F | No comparison result: always false. | 0 |

Comparison operator, after the colon:

| Value | Meaning | Records |
|---|---|---|
| eq | Equal. | 20 |
| ne | Unequal. | 2 |
| lt | Attribute is less than the value. | 0 |
| le | Attribute is at most the value. | 0 |
| gt | Attribute is greater than the value. | 0 |
| ge | Attribute is at least the value. | 0 |

The client parses types `S` (text), `I` (decimal integer), and `F` (float).
Only `S` and `I` evaluate comparisons; every `F` condition returns false.
It accepts comparisons `eq`, `ne`, `lt`, `le`, `gt`, and `ge`: equal, unequal, less, at most, greater, and at least.
Compare the selected attribute against the stored value: `lt` means the attribute is less than that value.
Text comparisons use byte-string order; integer comparisons parse decimal text.
Split the selector at its first period and the type/operator at its first colon.
The file uses only text equality and inequality.

Stored comparison values:

| Value | Meaning | Records |
|---|---|---|
| ps2 | Going by the values, the PlayStation 2 platform name. | 8 |
| win | Windows platform name returned by this client. | 9 |
| on | The enabled/in-field state returned by GAME.INFIELD. | 4 |
| none | Going by the values, a placeholder platform name; the equality condition hides this choice on Windows (`win`). | 1 |

### Links

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| variable | `mode` | keyword | Link direction/visibility mode. | `UP` (43 records); client also accepts `DOWN` and `HIDE`. |
| variable | `branchId` | decimal token | Slot number in the source node; the client accepts zero for the node’s own link. | `1` (11); `2` (9); `3` (4); `4` (4); `5` (3); `6` (1); `7` (2); `8` (1); `9` (1); `10` (1); `11` (1); `12` (1); `13` (1); `14` (1); `15` (1); `16` (1). |
| variable | `sourceId` | decimal token | Node owning the outgoing link. | `0` (4); `1` (2); `2` (2); `21` (2); `22` (5); `23` (2); `25` (1); `26` (1); `27` (16); `38` (6); `44` (2). |
| variable | `targetId` | decimal token | Destination node. | `1` (1); `2` (1); `3` (2); `4` (2); `5` (1); `6` (2); `7` (1); `9` (2); `21` (1); `22` (1); `23` (1); `24` (1); `25` (1); `26` (1); `27` (1); `28` (1); `29` (1); `30` (1); `31` (1); `32` (1); `33` (1); `34` (1); `35` (1); `36` (1); `37` (1); `38` (1); `39` (1); `40` (1); `41` (1); `42` (1); `44` (1); `45` (1); `46` (1); `47` (1); `48` (1); `49` (1); `50` (1); `52` (1); `53` (1). |

The stored form is `UP branchId sourceId targetId`.
The client also accepts `UP branchId@sourceId targetId`, with the same arguments for `DOWN` and `HIDE`.

| Value | Meaning | Records |
|---|---|---|
| UP | Mode 1: traversable link; makes its slot available even if the slot is hidden. | 43 |
| DOWN | Mode 0: stores a destination, excluded from nonzero-link traversal. | 0 |
| HIDE | Mode 2: traversable link, but does not override a hidden slot’s visibility. | 0 |

Link records are resolved against node and slot IDs after the dataset is read.
A branchId of 0 attaches to the node itself instead of a slot (0 links in the file).

## Reading it

1. Read bytes and divide them into lines, retaining lines across input blocks.
2. Tokenize each line before decoding backslash escapes.
3. Track the dataset, node, and link section stack.
4. Parse every argument using the grammar above, then resolve link endpoints.

This complete sample lists every line’s raw argument bytes and verifies section nesting.
It leaves escaped text as bytes so an editor can preserve the original spelling.

```python
import sys

def faq_tokens(line):
    """Byte tokenizer: whitespace, quotes, comments, escaped/high-bit pairs."""
    out=[]; i=0
    while i<len(line):
        while i<len(line) and line[i] in b' \t\r\n\v\f': i+=1
        if i==len(line) or line[i]==35: break
        quote=line[i]==34
        if quote: i+=1
        start=i
        while i<len(line):
            ch=line[i]
            if (ch>=128 or ch==92) and i+1<len(line): i+=2; continue
            if (quote and ch==34) or (not quote and (ch in b' \t\r\n\v\f' or ch in (34,35))): break
            i+=1
        out.append(line[start:i])
        if i<len(line) and line[i]==34 and quote: i+=1
    return out

def read_helpdesk(path):
    b = open(path, 'rb').read()
    stack = []
    for line in b.splitlines():
        args = faq_tokens(line)
        assert len(args) <= 32
        if not args:
            continue
        if args[0] == b'DEF':
            kind = args[1]
            stack.append(b'NODE' if kind in (b'SELECTNODE', b'QUESTIONNODE') else kind)
        elif args[0] == b'END':
            assert stack.pop() == args[1]
        yield args
    assert not stack

if __name__ == '__main__':
    for args in read_helpdesk(sys.argv[1]):
        print(args)
```

## Not known yet

Question-slot labels do not choose different input widgets. The :HIDE suffix hides the slot; other suffixes leave it visible.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10112E10` | Creates the FAQ parser and selects file 5813. |
| `0x10112E60` | Checks the FAQ resource size. |
| `0x10112EF0` | Reads the resource in blocks of at most 2,048 bytes. |
| `0x1010CBD0` | Selects the text parser or the #FDtBIN1 binary parser. |
| `0x1010CD90` | Carries partial text lines across blocks and handles line endings. |
| `0x1010CE80` | Tracks section nesting and dispatches tokenized lines. |
| `0x10109D30` | Splits byte strings into quoted or unquoted tokens. |
| `0x10109EE0` | Decodes backslash escapes. |
| `0x1010B390` | Creates the outer dataset from its identifier. |
| `0x1010B6E0` | Creates selection nodes, question nodes, and links. |
| `0x10111310` | Reads labels, headings, help, and attributes. |
| `0x10111690` | Reads the SLOTnn shorthand. |
| `0x10111710` | Creates and stores a slot with its text. |
| `0x10111AF0` | Reads selection slots and display/navigation conditions. |
| `0x10111E70` | Reads question slots and their input type/value. |
| `0x1010AA20` | Reads condition selectors, operators, and values. |
| `0x1010AFD0` | Evaluates text and integer conditions; float conditions return false. |
| `0x10218DE0` | Stores edited question text in the slot’s history attribute. |
| `0x10114DA0` | Registers the built-in attribute callbacks. |
| `0x10110430` | Reads link modes and endpoint identifiers. |
| `0x10111820` | Binds outgoing links to nodes and slots. |
| `0x10110CB0` | Stores a slot’s target and link mode. |
| `0x10110D00` | Returns slot text or a linked node label for display. |
| `0x10110D30` | Returns linked-label fallback text. |
| `0x101125C0` | Selects displayable slots using shown and link mode. |
| `0x10111890` | Returns a selected branch’s destination node ID. |
| `0x101118F0` | Reads node attribute enablement during history evaluation. |
| `0x1010B6D0` | Resolves links when the dataset section closes. |
| `0x1010B910` | Finds link endpoint nodes and binds their branches. |
| `0x1010B8D0` | Finds a node by its numeric identifier. |
| `0x1010B440` | Loads the text through the synchronous file reader. |
| `0x1010C7D0` | Reads complete text lines from synchronous file input. |
| `0x10110BB0` | Reads subslot identifiers, enabled state, and text. |
| `0x1010EC50` | Runs enabled attribute callbacks and evaluates navigation conditions. |
| `0x1010D7A0` | Follows the selected slot to another node. |
| `0x1010F6D0` | Evaluates a slot’s display condition. |
| `0x10115000` | Produces the GAME.INFIELD on/off value. |
| `0x10115030` | Produces the GAME.GMTIME minute-dependent value. |
| `0x10114F40` | Produces the GENERIC.VERSION summary. |
| `0x10219CE0` | Displays selection-node text and choices. |
| `0x1021A1D0` | Displays question-node headings and input rows. |
| `0x1021ABB0` | Displays the final page’s text. |
| `0x1021AF00` | Uses history attributes to choose the final report action. |
| `0x1021B950` | Processes choices and edits on the current page. |

## Files

| File ID | DAT path | Contents | Language |
|---|---|---|---|
| 5813 | `ROM/19/62.DAT` | Help Desk page graph and GM-report forms | Japanese, English, German, French |

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 5813 | `ROM/19/62.DAT` | 57205 |
<!-- xidats:generated:end files -->
