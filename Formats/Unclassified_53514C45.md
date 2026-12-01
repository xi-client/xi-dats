# `Unclassified_53514C45`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `536` files, ids `31264..31823` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 536 / seen-unexplained 0` |
| **Readers** | `0x1029CBE0`<br>`0x1029CAE0`<br>`0x102960F0`<br>`0x10294700`<br>`0x102946A0`<br>`0x10293D00`<br>`0x10293BA0`<br>`0x10293E40` |
<!-- xidats:generated:end info -->

## Description

These files are motion-channel containers used by the animation system. Every file starts with the
ASCII magic `SQLE` (the reader also accepts `SQBE`), followed by header flags, a channel type, a
channel version and a fixed 80-byte ASCII note. The channel type selects the body: `0x50001` is a
frame channel that stores raw per-frame floats, and `0x50003` is a playback channel that stores
either raw floats or, per slot, a base value plus quantised per-frame deltas.

The loader at `0x102960F0` opens a requested path, reads the common header through `0x1029CBE0`
(magic) and `0x1029CAE0` (flags and type), and dispatches on the type. For a frame channel,
`0x10294700` reads the version, note, time, slot count, slot kinds and frame count, and
`0x102946A0` reads the raw float table. For a playback channel, `0x10293D00` reads the version, note,
time, counts, step and compression flag, `0x10293BA0` reads either the raw table or the compressed
per-slot records, and `0x10293E40` reads the trailing kind table. The files are in numeric ROM
folders 64 through 68. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. When game flow requests them is unknown.

## Layout

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `96` |

The header is fixed and the body is variable, so the layout below declares the fixed header only.
The generated census therefore covers the five header fields; the two variable bodies are
described after the structure and are not census records.

```cpp
struct SqleHeader {
    char     magic[4];        // "SQLE" little-endian, or "SQBE" big-endian
    uint32_t headerFlags;     // bit 0: bytes after offset 12 are decrypted on read
    uint32_t channelType;     // 0x50001 frame channel, 0x50003 playback channel
    uint32_t channelVersion;  // frame channel needs >= 4, playback channel >= 3
    char     text[80];        // NUL-terminated ASCII note, copied but not interpreted
    // Variable body follows. For channelType 0x50001:
    //   float time; uint32_t entryCount; uint32_t valueKinds[entryCount];
    //   uint32_t frameCount; float values[entryCount * frameCount];
    // For channelType 0x50003:
    //   float time; uint32_t entryCount; uint32_t frameCount; float step;
    //   uint32_t compressionFlag;
    //   then, when compressionFlag != 0, entryCount PlaybackEntry records:
    //     uint32_t payloadByteCount; uint32_t quantizationBits;
    //     float quantizationScale; float baseValue; uint8_t payload[payloadByteCount];
    //   otherwise float values[entryCount * frameCount];
    //   then uint32_t valueKinds[entryCount];
};
```

After the 96-byte header, the body depends on `channelType`. The two bodies are listed in the
comment inside `SqleHeader`; the arrays are sized by the count fields that precede them. All
multi-byte values are little-endian in an `SQLE` file. In an `SQBE` file every four-byte value
from `headerFlags` onward is byte-swapped as it is read.

## Fields

### `magic`

Unit: four bytes. `0x1029CBE0` reads them one at a time and compares the buffer with `SQBE` first,
then with `SQLE`. A match to `SQLE` leaves the stream little-endian; a match to `SQBE` sets the
byte-swap flag that makes every later four-byte read swap its bytes. Any other four bytes are
refused. The census measures this field as `"SQLE"` in all 536 files.

### `headerFlags`

Unit: dimensionless bit flags (`uint32_t`). `0x1029CAE0` reads the field and copies bit 0 into the
stream decryption flag; when that flag is set, every later read is decrypted in place. Bits 1 and
above are read but never tested. The census measures this field as `0` in all 536 files, so no file
in this set carries a transformed payload.

### `channelType`

Unit: format code (`uint32_t`). `0x1029CAE0` reads it into the caller's argument and `0x102960F0`
switches on it: `0x50001` selects the frame-channel reader and `0x50003` the playback-channel
reader; `0x50002`, `0x50006` and `0x50009` route to other channel readers, and any other value is
rejected. The census measures `0x50001` in 360 files and `0x50003` in 176 files.

### `channelVersion`

Unit: format version (`uint32_t`). The frame reader `0x10294700` rejects a value below 4 and the
playback reader `0x10293D00` rejects a value below 3. No other listed reader reads this field. The
census measures `3` in 176 files and `4` in 360 files.

### `text`

Unit: 80 bytes. The frame reader `0x10294700` and the playback reader `0x10293D00` each read all 80
bytes into a stack buffer and never interpret or use them. The census measures 394 distinct values;
element values span `0 .. 255`, and the three most common notes each occur 8 times.

### `time`

Unit: unknown; the file note labels this float `time=`, and neither reader converts or range-checks
it. `0x10294700` stores it at frame-channel offset `+0x20`, and `0x10293D00` stores it at
playback-channel offset `+0x20`; `0x10284F20` returns it as the channel time span, and `0x102960A0`
copies it into a motion's duration. This field is part of the variable body, so the generated census
does not classify it.

### `entryCount`

Unit: slots. This `uint32_t` is the number of value slots, each holding one four-byte float per
frame. `0x10294700` (frame) and `0x10293D00` (playback) read it into the channel's entry-size member
(`+0x1C`) and use it to allocate and size every later per-slot array; four consecutive slots whose
kind is 1 form one quaternion. This field is part of the variable body, so the generated census does
not classify it.

### `frameCount`

Unit: frames. This `uint32_t` is the number of samples held by each slot. In a frame channel
`0x10294700` reads it after the kind table into the channel's frame-count member (`+0x24`); in a
playback channel `0x10293D00` reads it into the same member. `0x102946A0` and `0x10293BA0` use it to
size the float table, and `0x10292DB0` uses it as the last valid frame index. This field is part of
the variable body, so the generated census does not classify it.

### `step`

Unit: unknown; the file note labels it `step=`. `0x10293D00` reads this playback-channel float into
the channel's quantization-step member (`+0x30`) without conversion or range checks. Sampling from a
file does not use it: each compressed entry carries its own `quantizationScale`. It is used when the
channel is recompressed and written. This field is part of the variable body, so the generated census
does not classify it.

### `compressionFlag`

Unit: flag code (`uint32_t`) in playback channels. `0x10293D00` reads it into the caller's
compression argument, and `0x10293BA0` branches on it: a nonzero value means each slot has its own
quantised `PlaybackEntry` and payload, while zero means all slots share one flat float table. This
field is part of the variable body, so the generated census does not classify it.

### `valueKinds`

Unit: categorical kind codes (`uint32_t`). In a frame channel `0x10294700` reads `entryCount` codes
into the channel's type table after `entryCount` and before `frameCount`; in a playback channel
`0x10293E40` reads `entryCount` codes into the type table after the payload. `0x1027D1D0` linearly
interpolates kinds 0 and 2 as scalars, treats kind 1 as four consecutive slots forming a quaternion,
and skips other kinds without writing them. `0x1027D270` supplies a disabled entry's default from
the same table: kind 1 becomes `(0, 0, 0, 1)`, kind 2 becomes `1`, and every other kind becomes `0`.
This field is part of the variable body, so the generated census does not classify it.

### `values`

Unit: channel-specific; no physical unit is established by these file readers. These are
`float[entryCount * frameCount]` raw samples, present in frame channels and in uncompressed playback
channels. `0x102946A0` reads them for a frame channel and `0x10293BA0` reads them when
`compressionFlag` is zero. The value of slot `s` at frame `f` is `values[f * entryCount + s]`, and a
quaternion occupies its four consecutive slots. This field is part of the variable body, so the
generated census does not classify it.

### `payloadByteCount`

Unit: bytes. This `uint32_t` is the first field of a compressed playback entry. `0x10293BA0` reads
it into the entry's size member, allocates exactly that many bytes, and reads exactly that many
bytes for every entry, whatever decoder the bit width selects. This field is part of the variable
body, so the generated census does not classify it.

### `quantizationBits`

Unit: bits per delta sample. `0x10293BA0` reads this `uint32_t` into the entry's bit-width member and
selects the decoder: 2, 4, 8 and 16 install the signed 2-, 4-, 8- and 16-bit decoders (`0x102934C0`,
`0x10293540`, `0x10293590`, `0x102935C0`); any other value installs the constant decoder
`0x102934B0`, which returns zero for every sample. This field is part of the variable body, so the
generated census does not classify it.

### `quantizationScale`

Unit: channel-value units per encoded magnitude step; the physical unit of the channel value is not
identified by the reader. `0x10293BA0` reads this float into the entry's step member, and the
installed decoder multiplies each sample's sign-plus-magnitude value by it. This field is part of the
variable body, so the generated census does not classify it.

### `baseValue`

Unit: the same channel-specific unit as the decoded values, not identified by the reader.
`0x10293BA0` reads this float into the entry's initial-value member and seeds the accumulated value
for that slot, so it is the slot value at frame 0. This field is part of the variable body, so the
generated census does not classify it.

### `payload`

Unit: packed bits stored in bytes. This is the delta payload of one compressed playback slot:
`frameCount - 1` sign-plus-magnitude samples, one per step from frame 1, densely packed by bit width.
2-bit: four samples per byte, sample `k` in bits `6 - 2 * (k mod 4)` of byte `k / 4`. 4-bit: two per
byte, even `k` in the high nibble and odd `k` in the low nibble. 8-bit: one byte per sample. 16-bit:
two bytes per sample, the first holding the sign and the high seven magnitude bits, the second the
low eight bits. `0x10293BA0` reads exactly `payloadByteCount` bytes for every entry, including
`quantizationBits == 0`, where it decodes no sample and the slot stays at `baseValue` on every frame.
This field is part of the variable body, so the generated census does not classify it.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`536` of `536` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `SqleHeader` | once at file offset 0 | 536 | 536 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `magic` | `char[4]` | +0x00 | constant | `"SQLE"` |
| `headerFlags` | `uint32_t` | +0x04 | always zero | `0` |
| `channelType` | `uint32_t` | +0x08 | small set (2 values) | `327681 (0x50001)` ×360, `327683 (0x50003)` ×176; bits set: 0, 1, 16, 18 (always set: 0, 16, 18) |
| `channelVersion` | `uint32_t` | +0x0C | small set (2 values) | `3` ×176, `4` ×360 |
| `text` | `char[80]` | +0x10 | widely variable | 394 distinct; element values 0 .. 255 (0xFF); most common `0A4D4F54494F4E3A204672616D654368616E6E656C20762E342C2074696D653D302E3731363636372C2073697A653D3235332C206672616D65733D34350A0000A8A50708A8A50708B8F5FF0000000000` ×8, `0A4D4F54494F4E3A204672616D654368616E6E656C20762E342C2074696D653D302E3931363636372C2073697A653D3235332C206672616D65733D35370A0000A8A50708A8A50708B8F5FF0000000000` ×8, `0A4D4F54494F4E3A204672616D654368616E6E656C20762E342C2074696D653D312E32313636372C2073697A653D3235332C206672616D65733D37350A000000A8A50708A8A50708B8F5FF0000000000` ×8 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `magic` | `SqleHeader` | offset 0: not matched (every plain register read would match) |
| `headerFlags` | `SqleHeader` | none |
| `channelType` | `SqleHeader` | `0x10293BA0` (+0x8 at 0x10293C6B, 0x10293C80) |
| `channelVersion` | `SqleHeader` | `0x10293BA0` (+0xC at 0x10293C16) |
| `text` | `SqleHeader` | none |

Readers decoded: `0x10293BA0`, `0x10293D00`, `0x10293E40`, `0x102946A0`, `0x10294700`, `0x102960F0`, `0x1029CAE0`, `0x1029CBE0`. No listed reader contains a block copy.
<!-- xidats:generated:end census -->

## Reading / Unpacking

1. Read four bytes and check the magic: `SQLE` (or `SQBE` for a byte-swapped file). Then read
   `headerFlags` and `channelType`; the decryption transform is still off for these 12 bytes. The
   client then enables it from bit 0 of `headerFlags`, so `channelVersion` (offset 12) and every
   later read is decrypted when that bit is set (no file here sets it). In an `SQBE` file, every
   four-byte value from `headerFlags` onward is byte-swapped as it is read.
2. Frame channel (`0x50001`): read `channelVersion` (reject below 4), the 80 `text` bytes, `time`,
   `entryCount`, `entryCount` 32-bit `valueKinds`, `frameCount` and finally
   `entryCount * frameCount` floats. The values are absolute: slot `s` at frame `f` is
   `values[f * entryCount + s]`.
3. Playback channel (`0x50003`): read `channelVersion` (reject below 3), the 80 `text` bytes,
   `time`, `entryCount`, `frameCount`, `step` and `compressionFlag`. If `compressionFlag` is 0, read
   `entryCount * frameCount` floats whose values are absolute. If it is nonzero, each slot has the 16-byte
   header described in `PlaybackEntry` and its payload: the client rebuilds the slot on demand the
   way `0x10292DB0` does - frame 0 is `baseValue`, and every step from frame 1 on adds the next delta
   sample, decoded as `+/-magnitude * quantizationScale`, to the previous frame's value. Read the
   `entryCount` 32-bit `valueKinds` last in either case.
4. When the client blends between frames it uses kind 0 and kind 2 slots as scalars and kind 1 groups
   of four slots as quaternions (`0x1027D1D0`). A disabled entry's default comes from `0x1027D270`:
   kind 1 becomes `(0, 0, 0, 1)`, kind 2 becomes `1`, and every other kind becomes `0`.

The layout is exact. For example, `ROM/64/32.DAT` is 137 bytes = 96-byte file header + 20 bytes of
playback fields (time, entryCount, frameCount, step, compressionFlag) + 16-byte entry header + 1
payload byte + 4-byte `valueKinds` (its only slot is constant); `ROM/64/33.DAT` is 147444 bytes =
96 + 20 + 4 * 16 * 2301 + 4 * 16 (uncompressed); `ROM/64/36.DAT` is 59908 bytes = 96 + 8 (time,
entryCount) + 4 * 299 (`valueKinds`) + 4 (`frameCount`) + 4 * 299 * 49 (a frame channel).

```csharp
static float[] ReadFrameChannel(string path) {
    using var r = new BinaryReader(File.OpenRead(path));
    if (r.ReadUInt32() != 0x454C5153u)                 // "SQLE"
        throw new InvalidDataException("not SQLE");
    if ((r.ReadUInt32() & 1) != 0)                     // headerFlags
        throw new NotSupportedException("payload transform not supported");
    if (r.ReadUInt32() != 0x50001)                     // channelType
        throw new InvalidDataException("not a frame channel");
    if (r.ReadUInt32() < 4)                            // channelVersion
        throw new InvalidDataException("obsolete version");
    r.ReadBytes(80);                                   // text
    float time = r.ReadSingle();
    uint count = r.ReadUInt32();
    var kinds = new uint[count];
    for (var i = 0; i < count; i++) kinds[i] = r.ReadUInt32();
    uint frames = r.ReadUInt32();
    var values = new float[count * frames];
    for (var i = 0; i < values.Length; i++) values[i] = r.ReadSingle();
    return values;                                     // values[f * count + s]
}

static float Delta(byte[] payload, uint bits, int k) { // sample k, frame k + 1 on
    switch (bits) {
        case 2:  { var f = (payload[k >> 2] >> (6 - 2 * (k & 3))) & 3;
                   var m = (float)(f & 1); return (f & 2) != 0 ? -m : m; }
        case 4:  { var b = payload[k >> 1];
                   var f = (k & 1) == 0 ? b >> 4 : b & 0xF;
                   var m = (float)(f & 7); return (f & 8) != 0 ? -m : m; }
        case 8:  { var b = payload[k];
                   var m = (float)(b & 0x7F); return (b & 0x80) != 0 ? -m : m; }
        case 16: { var hi = payload[2 * k];
                   var lo = payload[2 * k + 1];
                   var m = (float)(((hi & 0x7F) << 8) | lo);
                   return (hi & 0x80) != 0 ? -m : m; }
        default: return 0f;                            // constant slot
    }
}
// value(f) = baseValue + sum over k in [0, f) of Delta(payload, bits, k) * quantizationScale
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x1029CBE0`
- `0x1029CAE0`
- `0x102960F0`
- `0x10294700`
- `0x102946A0`
- `0x10293D00`
- `0x10293BA0`
- `0x10293E40`
<!-- xidats:generated:end readers -->

Reader roles:

- `0x1029CBE0` reads and validates the four-byte `SQBE` or `SQLE` magic and sets the byte-swap flag.
- `0x1029CAE0` reads the header flags and channel type and enables the bit-0 decryption for later bytes.
- `0x102960F0` opens the requested path, reads the common header and dispatches by channel type.
- `0x10294700` reads frame-channel version, note, time, slot count, slot-kind codes and frame count.
- `0x102946A0` reads the frame-channel float table into the channel's frame buffer.
- `0x10293D00` reads playback-channel version, note, time, counts, step and compression flag.
- `0x10293BA0` reads a playback channel's raw float table or compressed per-slot records.
- `0x10293E40` reads the trailing playback kind table and initializes playback slot state.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 31264 | `ROM/64/32.DAT` | 137 | unknown |
| 31265 | `ROM/64/33.DAT` | 147444 | unknown |
| 31266 | `ROM/64/34.DAT` | 137 | unknown |
| 31267 | `ROM/64/35.DAT` | 147444 | unknown |
| 31268 | `ROM/64/36.DAT` | 59908 | unknown |
| 31269 | `ROM/64/37.DAT` | 45556 | unknown |
| 31270 | `ROM/64/38.DAT` | 227348 | unknown |
| 31271 | `ROM/64/39.DAT` | 64692 | unknown |
| 31272 | `ROM/64/40.DAT` | 939399 | unknown |
| 31273 | `ROM/64/41.DAT` | 11231 | unknown |
| 31274 | `ROM/64/42.DAT` | 76508 | unknown |
| 31275 | `ROM/64/43.DAT` | 58172 | unknown |
| 31276 | `ROM/64/44.DAT` | 290428 | unknown |
| 31277 | `ROM/64/45.DAT` | 82620 | unknown |
| 31278 | `ROM/64/46.DAT` | 602553 | unknown |
| 31279 | `ROM/64/47.DAT` | 24300 | unknown |
| 31280 | `ROM/64/48.DAT` | 60508 | unknown |
| 31281 | `ROM/64/49.DAT` | 46012 | unknown |
| 31282 | `ROM/64/50.DAT` | 229628 | unknown |
| 31283 | `ROM/64/51.DAT` | 65340 | unknown |
| 31284 | `ROM/64/52.DAT` | 214553 | unknown |
| 31285 | `ROM/64/53.DAT` | 21720 | unknown |
| 31286 | `ROM/64/54.DAT` | 88708 | unknown |
| 31287 | `ROM/64/55.DAT` | 67444 | unknown |
| 31288 | `ROM/64/56.DAT` | 336788 | unknown |
| 31289 | `ROM/64/57.DAT` | 95796 | unknown |
| 31290 | `ROM/64/58.DAT` | 882074 | unknown |
| 31291 | `ROM/64/59.DAT` | 25640 | unknown |
| 31292 | `ROM/64/60.DAT` | 80508 | unknown |
| 31293 | `ROM/64/61.DAT` | 61212 | unknown |
| 31294 | `ROM/64/62.DAT` | 305628 | unknown |
| 31295 | `ROM/64/63.DAT` | 86940 | unknown |
| 31296 | `ROM/64/64.DAT` | 690353 | unknown |
| 31297 | `ROM/64/65.DAT` | 23280 | unknown |
| 31298 | `ROM/64/66.DAT` | 60508 | unknown |
| 31299 | `ROM/64/67.DAT` | 46012 | unknown |
| 31300 | `ROM/64/68.DAT` | 229628 | unknown |
| 31301 | `ROM/64/69.DAT` | 65340 | unknown |
| 31302 | `ROM/64/70.DAT` | 214553 | unknown |
| 31303 | `ROM/64/71.DAT` | 20760 | unknown |
| 31304 | `ROM/64/72.DAT` | 88308 | unknown |
| 31305 | `ROM/64/73.DAT` | 67140 | unknown |
| 31306 | `ROM/64/74.DAT` | 335268 | unknown |
| 31307 | `ROM/64/75.DAT` | 95364 | unknown |
| 31308 | `ROM/64/76.DAT` | 918824 | unknown |
| 31309 | `ROM/64/77.DAT` | 24638 | unknown |
| 31310 | `ROM/64/78.DAT` | 58708 | unknown |
| 31311 | `ROM/64/79.DAT` | 44644 | unknown |
| 31312 | `ROM/64/80.DAT` | 222788 | unknown |
| 31313 | `ROM/64/81.DAT` | 63396 | unknown |

486 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 4f4fcb677dbb7ad75d75b5a816fa03c1da11510cff0a1bfe87990574238936d2 -->
