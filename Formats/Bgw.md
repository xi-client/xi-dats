# Background music streams (BGW)

| Information | Notes |
|---|---|
| **Files** | 224 named `.bgw` files with `BGMStream` headers. |
| **Size range** | 281613 to 38072118 bytes. |

## What it is

BGW files hold background music, including zone and battle tracks.
The client opens them by filename under the `sound*/win/music/data` folders.
The number in a filename can differ from the stored track ID.

## Layout

All integers are little-endian. The header occupies 48 bytes.
Audio begins at `dataOffset` and ends at `fileSize`, with no alignment gaps between blocks.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct BgwHeader {
    char signature[10];        // +0x00
    uint8_t padding[2];        // +0x0A
    int32_t encoding;          // +0x0C
    int32_t fileSize;          // +0x10
    int32_t trackId;           // +0x14
    int32_t length;            // +0x18
    int32_t loopStart;         // +0x1C
    int32_t rateBase;          // +0x20
    int32_t rateKey;           // +0x24
    int32_t dataOffset;        // +0x28
    uint8_t volume;            // +0x2C
    uint8_t bits;              // +0x2D
    uint8_t channels;          // +0x2E
    uint8_t block;             // +0x2F
};
struct AdpcmChannelHeader {
    uint8_t predictorShift;    // +0x00
    // uint8_t packedSamples[block / 2]; // +0x01; variable length
};
#pragma pack(pop)
```

The payload is a sequence of ADPCM channel-block groups, PCM sample frames, or ATRAC3 frames, selected by `encoding`.

## Fields

Values cover all 224 files.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | signature | char[10] | Stream identifier. | ASCII `BGMStream` followed by zero in all files. |
| 0x0A | padding | uint8_t[2] | Padding. | Always 0. |
| 0x0C | encoding | int32_t | Audio representation. | 0: 143 files; 3: 81 files. All handled paths appear below. |
| 0x10 | fileSize | int32_t | Complete file size in bytes; encoding 3 also uses it as the absolute read end. | 281613 to 38072118; 220 distinct values. Equals actual file size in every file. |
| 0x14 | trackId | int32_t | Active track identity and saved-position index. | 23 to 900; 219 distinct values. IDs 0..1023 select saved positions; 1024 is the replacement special case. |
| 0x18 | length | int32_t | Exclusive end: ADPCM block groups, otherwise sample frames. | ADPCM: 31285 to 4170368 groups; ATRAC3: 1718272 to 15810560 sample frames, multiples of 1024. |
| 0x1C | loopStart | int32_t | Restart position, in the same units as length; -1 disables looping. | -1 in 23 files; 201 files loop. ADPCM nonnegative range: 1 to 443803. ATRAC3 nonnegative range: 1151 to 4834298. |
| 0x20 | rateBase | int32_t | First word of the sample-rate sum. | -2146493777 to -273785319; 161 distinct values. Not a sample rate by itself. |
| 0x24 | rateKey | int32_t | Added to rateBase; also the encoding-3 XOR seed. | 273829419 to 2146537877; 160 distinct values. Interpret its bit pattern as unsigned for rotations. |
| 0x28 | dataOffset | int32_t | Absolute byte offset of audio. | Always 48. |
| 0x2C | volume | uint8_t | Index into the 128-entry volume curve; 0 is silent, 127 is full level. | 50 (1 file), 54 (1 file), 62 (1 file), 64 (2 files), 70 (1 file), 75 (1 file), 76 (3 files), 78 (2 files), 80 (13 files), 82 (1 file), 83 (2 files), 85 (7 files), 87 (1 file), 88 (1 file), 90 (17 files), 91 (1 file), 92 (1 file), 94 (1 file), 95 (5 files), 96 (3 files), 98 (2 files), 100 (44 files), 105 (4 files), 106 (2 files), 108 (2 files), 109 (2 files), 110 (8 files), 112 (5 files), 114 (7 files), 115 (2 files), 116 (3 files), 117 (1 file), 118 (6 files), 120 (6 files), 122 (3 files), 124 (2 files), 126 (1 file), 127 (59 files). |
| 0x2D | bits | uint8_t | Output PCM bits per sample. | Always 16; passed directly to the output format. |
| 0x2E | channels | uint8_t | Samples per sample frame: 1 mono, 2 stereo. | 1 in one file; 2 in 223 files. ADPCM implements mono/stereo; this music ATRAC3 path outputs stereo. |
| 0x2F | block | uint8_t | Encoding 0: samples per channel block. Encoding 3: codec profile. PCM: unused for copying. | 0 (81 files), 4 (8 files), 8 (2 files), 16 (113 files), 32 (1 file), 64 (6 files), 128 (13 files). |

### Sample rate and volume

The sample rate is `(uint32(rateBase) + uint32(rateKey)) & 0x7FFFFFFF`, in samples per second per channel.
The sum wraps to 32 bits before the mask.
Files use 8000 Hz (1), 44100 Hz (182), and 48000 Hz (41).
The client passes the resulting positive rate to the audio device; there is no fixed three-value list in the reader.

`volume` is not a percentage or a multiplier of `volume/127`.
Its curve maps indices 0, 1 and 127 to internal levels 0, 2340 and 4096.
The client multiplies that level by the requested music level, then shifts right by 12.
Pan attenuation and conversion to the device's decibel scale follow.

### Track identity

An already active matching track ID normally leaves playback alone.
ID 1024 allows replacement even when the current ID matches; it has no saved-position slot.
Other IDs outside 0..1023 also start without a saved position.
For example, `sound/win/music/data/music227.bgw` stores ID 256.
The ID is not a title string.

### Encoding and block size

A sample frame contains one simultaneous sample from each channel.
An ADPCM block group contains one compressed block for each channel.
ADPCM (adaptive differential pulse-code modulation) stores differences predicted from earlier samples.

| encoding | Meaning | Files |
|---|---|---|
| 0 | FFXI ADPCM; 16-bit decoded samples. | 143 |
| 1 | PCM; consecutive sample frames, little-endian for 16-bit samples. | 0 |
| 2 | PCM; byte-swapped 16-bit samples (big-endian on disk). | 0 |
| 3 | XOR-scrambled ATRAC3 frames; 1024 decoded samples per channel per frame. | 81 |
| Other 32-bit values | Same copy path as encoding 1. | 0 |

For PCM, one sample frame uses `channels * (bits / 8)` bytes.
There is no per-frame header. Stereo order is left sample, right sample, then the next pair.
The output format takes `bits` directly; all files here use 16.
PCM 8-bit samples are unsigned; 16-bit samples are signed.

For ADPCM, let `N = block`.
Each channel block has **one header byte followed by N/2 packed sample bytes**: `1 + N/2` bytes total.
There is no second flag byte or stored predictor history.
A stereo group stores the whole left block, then the whole right block.
The next group's left block follows immediately. Mono has one block per group.
The output is interleaved signed 16-bit PCM.
`length` and nonnegative `loopStart` count these groups, not individual decoded samples.
Thus duration is `length * N / sampleRate` seconds.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | predictorShift | uint8_t | High nibble selects predictor; low nibble gives arithmetic right shift. | Predictors 0 to 4 have defined coefficients; shift 0 to 15. Measured values below. |
| 0x01 | packedSamples | uint8_t[N/2] | Two signed four-bit residuals per byte, low nibble first. | Each nibble represents -8 to 7. |

In the files, ADPCM predictors are 0 (3304553 channel blocks), 1 (10686935 channel blocks), 2 (87664112 channel blocks), 3 (4925638 channel blocks), 4 (49472701 channel blocks).
Stored shifts are 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.

For each channel, start with previous samples `s1 = s2 = 0`.
For each nibble `n`, sign-extend to -8..7 and compute:

```text
prediction = signed32(a*s1 + b*s2) >> 6
sample = signed32(prediction + ((n * 4096) >> shift))
s2 = s1
s1 = sample
output = signed16(sample)
```

`a,b` are `(0,0)`, `(60,0)`, `(115,-52)`, `(98,-55)`, `(122,-60)` for selectors 0..4.
Prediction and history arithmetic wrap to 32 bits. History keeps that result; output wraps to 16 bits without saturation.
History carries across blocks and loop jumps; it is not reloaded from the file.
Use positive even `N`; the client reads `N/2` packed bytes per channel block.

Encoding 3 uses these `block` values:

| block | Frame size for stereo | Coding | Files |
|---|---|---|---|
| 0 | 384 bytes | Independent channel units, 192 bytes each; nominal 132 kbit/s profile. | 81 |
| 1 | 304 bytes | Independent channel units, 152 bytes each; nominal 105 kbit/s profile. | 0 |
| 2 | 192 bytes | Joint stereo; channels share their coded information; nominal 66 kbit/s profile. | 0 |
| 3 to 255 | 384 bytes | Same profile as 0. | 0 |

These are codec profile names, not the actual bit rate at every sample rate.
There is no length prefix, timestamp or BGW/SPW wrapper header on each transform frame.
The codec's own channel-unit header is inside the scrambled bytes.
After unscrambling, a valid independent channel unit begins with a byte whose upper six bits are `101000` (`0xA0..0xA3`).
The low two bits give the last gain-control band, 0..3.
Gain points, tonal components and quantized spectral coefficients follow as a bitstream, most-significant bit first.
Stereo stores the complete left unit, then the complete right unit.
Joint stereo reads the second unit backwards after skipping trailing `0xF8` padding.
Its first two bytes carry channel mixing information; the second byte has bits `0x0C` set.

The 32-bit `rateKey` also seeds the scrambling sequence.
All arithmetic below wraps to 32 bits:

```text
key = rotate_left(rateKey, 11)
for i = 0..99:
    keys[i] = key
    key = key + rotate_left(key, 3)
```

XOR each little-endian 32-bit word of a stored frame with the corresponding key, starting again at key 0 for each frame.
Initialize the ATRAC3 decoder with zeroed history and the selected profile.
The first frame primes the transform and returns no usable output; decode it again before accepting the first 1024 samples.
Keep the same decoder state for later frames and loops.

### Looping

Any negative `loopStart` means play once; the files use -1. A nonnegative value selects the restart position when `length` is reached.
There is no separate loop-end field: `length` is the exclusive end.
For ADPCM the restart byte offset is `dataOffset + loopStart * channels * (1 + N/2)`.
For PCM it is `dataOffset + loopStart * channels * (bits/8)`.
A seek into ADPCM starts with zero predictor history; decoding from the beginning reconstructs the preceding history.

For encoding 3, `length` and `loopStart` use decoded sample frames.
Initial reading begins at `dataOffset + floor(startSample/1024) * frameBytes`.
Within that frame, skip `startSample % 1024` decoded sample frames.
At a loop boundary, read from `dataOffset + (floor(loopStart/1024) - 1) * frameBytes`.
Decode and discard this preceding frame to refresh the transform history, then decode the target frame.
Skip `loopStart % 1024` samples in the target frame.
This permits loop points inside a 1024-sample frame.
Keep unused decoded samples when an output buffer ends in the middle of a frame.


## Reading it

1. Read the 48-byte header and check the signature.
2. Recover sample rate by adding the two rate words and clearing bit 31.
3. Select the block size and length units from encoding.
4. Walk complete blocks from dataOffset to fileSize.
5. Decode with persistent per-channel history and the loop rules above.

This sample reads headers and walks stored blocks without decoding or playing audio.
It also accepts the related [sound-effect format](Spw.md).
Run it with one or more filenames.

```python
from pathlib import Path
import struct
import sys


def read_header(path):
    data = Path(path).read_bytes()
    if len(data) < 48:
        raise ValueError("Short header")
    if data[:10] == b"BGMStream\0":
        values = struct.unpack_from("<12s8i4B", data)
        names = "magic encoding end id length loop rate key offset volume bits channels block"
        kind = "bgw"
    elif data[:7] == b"SeWave\0":
        values = struct.unpack_from("<8sIIIiiIII5B3s", data)
        names = "magic end encoding id length loop rate key offset volume flags channels bits block padding"
        kind = "spw"
    else:
        raise ValueError("Not BGMStream or SeWave")
    h = dict(zip(names.split(), values))
    h["kind"] = kind
    h["hz"] = (h["rate"] + h["key"]) & 0x7fffffff
    if h["end"] != len(data) or not 48 <= h["offset"] <= len(data):
        raise ValueError("Invalid file bounds")
    if h["channels"] not in (1, 2) or h["length"] <= 0:
        raise ValueError("Invalid channels or length")
    if h["loop"] < -1 or h["loop"] >= h["length"]:
        raise ValueError("Invalid loop")
    return h, data


def blocks(h, data):
    mode, channels, parameter = h["encoding"], h["channels"], h["block"]
    if mode == 0:
        if parameter < 2 or parameter % 2:
            raise ValueError("ADPCM needs an even block sample count")
        size = channels * (1 + parameter // 2)
        expected = h["length"] * size
    elif mode == 3:
        size = {1: 304, 2: 192}.get(parameter, 384)
        if h["kind"] == "spw" and channels == 1:
            size //= 2
        expected = h["length"] // 1024 * size
        if h["length"] % 1024:
            raise ValueError("Partial transform frame")
    else:
        size = channels * (h["bits"] // 8)
        expected = h["length"] * size
    if size <= 0 or h["end"] - h["offset"] != expected:
        raise ValueError("Payload size does not match header")
    view = memoryview(data)
    for offset in range(h["offset"], h["end"], size):
        yield offset, view[offset:offset + size]


if __name__ == "__main__":
    for name in sys.argv[1:]:
        header, data = read_header(name)
        count = sum(1 for _ in blocks(header, data))
        print(name, header, "blocks:", count)
```
