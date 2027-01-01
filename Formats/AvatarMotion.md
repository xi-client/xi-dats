# Avatar motion

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 532 files under 536 file IDs, from 31264 to 31823 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 137 to 1808358 bytes |
<!-- xidats:generated:end info -->

## What it is

These files animate bodies, heads, and cameras in character previews.
The client loads them when an avatar requests body or head channels, then connects the samples to its model or camera.
They work with [avatar models](AvatarModel.md) and [frame triggers](AvatarTriggers.md).
A quaternion is four numbers that describe a rotation; some channels contain these alongside ordinary scalar values.

## Layout

Offsets start at the file, not a resource chunk.
All installed files use little-endian integers and IEEE 754 binary32 floats.
The file reader also accepts `SQBE`, which reverses each four-byte field; packed payload bytes keep their order.
The avatar's memory reader accepts `SQLE`.
The layouts below describe the frame and playback types found in the installed files.
Arrays below immediately follow the preceding field, without alignment padding.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct MotionHeader {             // 0x60 bytes
    char magic[4];                // +0x00
    uint32_t headerFlags;         // +0x04
    uint32_t channelType;         // +0x08
    uint32_t channelVersion;      // +0x0C
    char note[80];                // +0x10
};
struct FrameBody {                // starts at file +0x60
    float time;                   // +0x00
    uint32_t entryCount;          // +0x04
    uint32_t valueKinds[entryCount]; // +0x08
    uint32_t frameCount;          // +0x08 + 4*entryCount
    float values[frameCount][entryCount]; // +0x0C + 4*entryCount
};
struct PlaybackBody {             // starts at file +0x60
    float time;                   // +0x00
    uint32_t entryCount;          // +0x04
    uint32_t frameCount;          // +0x08
    float step;                   // +0x0C
    uint32_t compressionFlag;     // +0x10
    // +0x14: values[frameCount][entryCount] when compressionFlag == 0;
    // otherwise entryCount variable-length QuantizedEntry records.
    // Then uint32_t valueKinds[entryCount].
};
struct QuantizedEntry {
    uint32_t payloadByteCount;    // +0x00
    uint32_t quantizationBits;    // +0x04
    float quantizationScale;      // +0x08
    float baseValue;              // +0x0C
    uint8_t payload[payloadByteCount]; // +0x10
};
#pragma pack(pop)
```

The variable arrays express disk order; replace them with sequential reads in C or C++.
Type `0x50001` uses `FrameBody`; type `0x50003` uses `PlaybackBody`.
Frame files end after `values`; playback files end after `valueKinds`.

## Fields

Numbers below cover all 536 files, 184,754 kind entries, 52,972 compressed entries, and 14,165,424 raw floats.
Every stored float and all 57,306,780 reconstructed samples are finite: no NaN or infinity occurs.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | magic | char[4] | Byte order marker. | `SQLE`: 536 files; file reader also accepts `SQBE`. |
| +0x04 | headerFlags | uint32_t | Payload transformation flags. | Bit flags: each number is the sum of the masks of the bits that are on. All 532 are 0 (no masks); bits below. |
| +0x08 | channelType | uint32_t | Selects body layout. | Channel-type table below. The avatar memory reader accepts frame, playback, and key channels; the file reader also accepts Maya and stream-array channels. |
| +0x0C | channelVersion | uint32_t | Body version. | 4: 360 frame files; 3: 176 playback files. Memory reader accepts exactly these; file readers accept frame >=4, playback >=3. |
| +0x10 | note | char[80] | Exporter's descriptive label, discarded during loading. | 394 distinct 80-byte blocks, containing 362 distinct ASCII labels. ASCII prefix lengths: 58, 59, 61, 62, 66, 67, 68, 69, 70, 71, 72 bytes, followed by NUL. Remaining bytes are not zero padding. |

| Value | Meaning | Records |
|---|---|---|
| 0x50001 | Evenly spaced, uncompressed sample frames. | 356 |
| 0x50002 | Sparse keys with explicit sample times. | 0 |
| 0x50003 | Evenly spaced samples, optionally packed as deltas. | 176 |
| 0x50006 | Maya animation curve evaluated at the playback time. | 0 |
| 0x50009 | Streamed array of motion components. | 0 |

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | 0x00000001 | Enables payload transformation from file offset +0x0C onward. | 0 |
| 1–31 | 0xFFFFFFFE | No separate behavior uses these bits. All are clear in the installed files. | 0 |

### FrameBody

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | time | float | Playback duration, in seconds. | 29 stored values from 0.55 to 7.96667 seconds: 0.55, 0.583333, 0.616667, 0.683333, 0.683333, 0.716667, 0.783333, 0.816667, 0.816667, 0.85, 0.85, 0.850167, 0.916667, 0.95, 0.983333, 1.08333, 1.21667, 1.25, 1.25, 1.31667, 1.98333, 1.98333, 2.05, 2.18333, 2.31667, 2.65, 3.11667, 3.96667, 7.96667. |
| +0x04 | entryCount | uint32_t | Number of float slots per frame. | 44 stored values from 253 to 565 float slots per frame: 253, 256, 265, 277, 293, 299, 302, 305, 316, 329, 330, 335, 341, 343, 349, 353, 355, 356, 357, 363, 382, 384, 389, 392, 396, 402, 408, 413, 417, 421, 426, 429, 441, 443, 448, 469, 477, 480, 488, 508, 533, 537, 540, 565. |
| +0x08 | valueKinds | uint32_t[entryCount] | Interpolation type for each slot. | Kind table below; shared meaning in both layouts. |
| +0x08 + 4*entryCount | frameCount | uint32_t | Number of sampled frames. | 22 stored values from 35 to 241 sample frames: 35, 37, 39, 43, 45, 49, 51, 53, 57, 59, 61, 67, 75, 77, 81, 121, 125, 133, 141, 161, 189, 241. |
| +0x0C + 4*entryCount | values | float[frameCount][entryCount] | Absolute sample values in frame order. | -2.89177 to 16.0885 in the 360 frame files; units depend on the connected property. |

Distinct binary32 durations can share a displayed value after rounding.

### PlaybackBody

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | time | float | Playback duration, in seconds. | 11 stored values from 3.96667 to 100 seconds: 3.96667, 7.93334, 7.96667, 41.2, 43.8, 54.1, 57.5, 60.2333, 76.6667, 79.5333, 100. |
| +0x04 | entryCount | uint32_t | Number of float slots per frame. | 46 stored values from 1 to 565 float slots per frame: 1, 16, 251, 253, 256, 265, 277, 293, 299, 302, 305, 316, 329, 330, 341, 343, 353, 355, 356, 357, 363, 382, 384, 389, 392, 396, 402, 407, 408, 413, 417, 421, 426, 429, 441, 443, 448, 469, 477, 480, 488, 508, 533, 537, 540, 565. |
| +0x08 | frameCount | uint32_t | Number of sampled frames. | 10 stored values from 121 to 3001 sample frames: 121, 241, 1237, 1315, 1624, 1726, 1808, 2301, 2387, 3001. |
| +0x0C | step | float | Quantization setting retained when writing the channel. Decoding uses each entry's scale instead. | 3 values: 0 (2 files), 0.00001 (30), 0.0001 (144), in value units. |
| +0x10 | compressionFlag | uint32_t | Selects raw floats or per-slot delta records. | 0: raw, 2 files; 1: compressed, 174 files. The client treats any nonzero value as compressed. |
| +0x14, raw only | values | float[frameCount][entryCount] | Absolute samples, indexed as `values[frame][slot]`. | -81.5049 to 345.368 in the two raw playback files; units depend on the connected property. |
| After values or compressed entries | valueKinds | uint32_t[entryCount] | Interpolation type for each slot. | Kind table below. |

| Value | Meaning | Records |
|---|---|---|
| 0 | Scalar; linear interpolation. Default when disabled: 0. | 73,526 |
| 1 | Quaternion group, four consecutive slots ordered x, y, z, w; spherical interpolation. Default when disabled: (0, 0, 0, 1). | 111,228 |
| 2 | Scalar; linear interpolation. Default when disabled: 1. | 0 |
| 3 to 4294967295 | No effect during interpolation; default to 0 when disabled. | 0 |

### QuantizedEntry

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| +0x00 | payloadByteCount | uint32_t | Packed payload length in bytes, excluding this entry's 16-byte header. | 35 stored values from 1 to 6000: 1, 30, 60, 120, 240, 309, 432, 452, 480, 575, 618, 657, 750, 812, 863, 904, 1150, 1193, 1236, 1314, 1500, 1623, 1725, 1807, 2300, 2386, 2472, 2628, 3000, 3246, 3450, 3614, 4600, 4772, 6000. Equals `max(1, ceil((frameCount-1)*quantizationBits/8))`. |
| +0x04 | quantizationBits | uint32_t | Bits per sign-and-magnitude delta. | Width table below. |
| +0x08 | quantizationScale | float | Value units per integer magnitude step. | 0.0000010989 to 0.00426879; no fixed step. |
| +0x0C | baseValue | float | Slot's absolute value at frame 0. | -87.5463 to 161.073; same units as decoded value. |
| +0x10 | payload | uint8_t[payloadByteCount] | Packed deltas for frames 1 through frameCount-1. | Bytes 0 to 255. Width 0 still stores one byte. |

| Value | Meaning | Records |
|---|---|---|
| 0 | Constant slot; no deltas. | 36,376 |
| 2 | One sign bit, one magnitude bit. | 302 |
| 4 | One sign bit, three magnitude bits. | 517 |
| 8 | One sign bit, seven magnitude bits. | 2,500 |
| 16 | One sign bit, fifteen magnitude bits. | 13,277 |
| 32 | No effect on decoded samples: uses zero deltas. The width chooser uses 32 when the requested precision needs more than 15 magnitude bits. | 0 |
| Other uint32 values | No effect on decoded samples: uses zero deltas. | 0 |

The client uses a zero-delta decoder for every width other than 2, 4, 8, and 16.
Width 0 leaves every sample equal to `baseValue`; its payload byte is still present.

### Time and samples

For duration `time`, sample frame `f` at `f*time/(frameCount-1)` seconds.
The client divides elapsed seconds by duration, then multiplies by `frameCount-1` to select a frame.
Duration defines sample spacing; do not assume a fixed frame rate.
Avatar loading changes a duration exactly equal to binary32 `7.9666667` to binary32 `7.93334`.

For a compressed slot, frame 0 equals `baseValue`.
Each later frame adds `signedMagnitude * quantizationScale` to the previous value, rounding the result to binary32.
Decoded values range from -91.8548 to 552.181 in the files.
The highest bit is sign: 0 means positive, 1 means negative; all remaining bits give magnitude.
For 2-bit samples, consume each byte from bits 7–6 down through bits 1–0.
For 4-bit samples, consume the high nibble before the low nibble.
For 8-bit samples, consume one byte per sample.
For 16-bit samples, consume the high byte first, including in an `SQLE` file.

### Connected properties

For a model, read slots in skeleton tree order: each joint first, then its children, then its siblings.
Each joint's model definition selects its channels: translation x/y/z, rotation quaternion x/y/z/w, then scale x/y/z.
Translation uses model coordinates; quaternion components and scale factors are dimensionless.
A camera field-of-view channel supplies one angle in degrees; a camera transform channel supplies sixteen matrix elements.

## Reading it

1. Read `MotionHeader`; select byte order, version, and body layout.
2. Read duration and slot count. For frame channels, read kinds before frame count and raw floats.
3. For playback channels, read frame count, step, and compression flag; read raw floats or one compressed entry per slot.
4. Read playback kinds last. Keep compressed payload byte counts when advancing between entries.
5. Decode slot samples; combine quaternion groups when interpolating between frames.

This complete Python sample reads either installed layout and returns a list of frame rows.

```python
import struct
import sys

def read_motion(path):
    data = open(path, 'rb').read()
    pos = 4
    def take(fmt):
        nonlocal pos
        result = struct.unpack_from('<' + fmt, data, pos)
        pos += struct.calcsize('<' + fmt)
        return result
    assert data[:4] == b'SQLE'
    flags, kind, version = take('III')
    assert flags == 0
    pos += 80
    duration, count = take('fI')
    if kind == 0x50001:
        assert version == 4
        kinds = take('I' * count)
        frames, = take('I')
        flat = take('f' * (frames * count))
    else:
        assert kind == 0x50003 and version == 3
        frames, step, compressed = take('IfI')
        if compressed:
            rows = [[0.0] * count for _ in range(frames)]
            for slot in range(count):
                size, bits, scale, value = take('IIff')
                payload = data[pos:pos + size]
                pos += size
                rows[0][slot] = value
                for k in range(frames - 1):
                    if bits in (2, 4, 8):
                        per_byte = 8 // bits
                        shift = 8 - bits * (k % per_byte + 1)
                        code = (payload[k // per_byte] >> shift) & ((1 << bits) - 1)
                    elif bits == 16:
                        code = (payload[2*k] << 8) | payload[2*k+1]
                    else:
                        code = 0
                    sign = 1 << (bits - 1) if bits in (2, 4, 8, 16) else 1
                    delta = code & (sign - 1)
                    if code & sign:
                        delta = -delta
                    value = struct.unpack('<f', struct.pack('<f', value + delta * scale))[0]
                    rows[k+1][slot] = value
        else:
            flat = take('f' * (frames * count))
        kinds = take('I' * count)
    assert pos == len(data)
    if kind == 0x50001 or not compressed:
        rows = [flat[f*count:(f+1)*count] for f in range(frames)]
    return duration, kinds, rows

if __name__ == '__main__':
    duration, kinds, rows = read_motion(sys.argv[1])
    print(duration, len(kinds), len(rows))
```

## Not known yet

Motion slots have no stored bone names. Model channels follow the linked skeleton tree, using each joint’s translation, quaternion, and scale counts. Camera bindings supply a matrix or field-of-view angle.
These are leftover bytes after the descriptive label. The exporter writes the entire 80-byte stack buffer, including bytes after its first NUL. Loading discards the label.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x102524E0` | Requests body or head channel DAT data. |
| `0x10252640` | Builds the loaded channel and adjusts the special duration. |
| `0x10286770` | Selects the in-memory channel layout. |
| `0x102868F0` | Reads frame metadata, kinds, and values from memory. |
| `0x10286B20` | Reads playback metadata, packed entries or raw values, and kinds from memory. |
| `0x10297820` | Opens a channel file and dispatches its type. |
| `0x1029E310` | Reads SQLE or SQBE byte-order marker. |
| `0x1029E210` | Reads common flags and type. |
| `0x10295E30` | Reads frame-channel metadata and kinds. |
| `0x10295DD0` | Reads raw frame samples. |
| `0x10295430` | Reads playback-channel metadata. |
| `0x102952D0` | Reads compressed playback entries or raw samples. |
| `0x10295570` | Reads playback kinds. |
| `0x102944E0` | Accumulates deltas to reconstruct a requested frame. |
| `0x10294BE0` | Returns zero delta for constant entries. |
| `0x10294BF0` | Decodes signed 2-bit deltas. |
| `0x10294C70` | Decodes signed 4-bit deltas. |
| `0x10294CC0` | Decodes signed 8-bit deltas. |
| `0x10294CF0` | Decodes signed 16-bit deltas, high byte first. |
| `0x1027E900` | Interpolates scalars and quaternion groups. |
| `0x1027E9A0` | Supplies disabled-slot defaults. |
| `0x102977D0` | Copies channel time span into motion duration. |
| `0x10297720` | Divides elapsed motion time by duration. |
| `0x1027E840` | Maps normalized time to sample frames. |
| `0x1027F4C0` | Converts elapsed microseconds to playback seconds. |
| `0x10280000` | Applies channel values to camera field of view or transform. |
| `0x10292910` | Passes camera field of view to perspective setup. |
| `0x10285340` | Converts the field-of-view angle from degrees for projection. |
| `0x1027E180` | Walks skeleton nodes in motion-slot order. |
| `0x10292F10` | Reads enabled translation, rotation, and scale components for one joint. |
| `0x10294F70` | Chooses a delta width, including 32 when 16 bits cannot preserve the requested precision. |
| `0x10297150` | Samples a sparse channel using explicit key times. |
| `0x102A62E0` | Evaluates a Maya channel at normalized playback time. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 31264–31727 (464 files) | `ROM/64/32.DAT` to `ROM/67/107.DAT` | 137 to 1808358 |
| 31752–31823 (72 files) | `ROM/68/4.DAT` to `ROM/68/75.DAT` | 146020 to 547028 |
<!-- xidats:generated:end files -->
