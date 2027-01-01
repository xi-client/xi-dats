# Sound-effect waves (SPW)

| Information | Notes |
|---|---|
| **Files** | 9975 files with `SeWave` headers among 11862 `.spw` paths. |
| **Size range** | 957 to 4771852 bytes for SeWave files. |

## What it is

SPW files hold sound effects used during play.
The client loads them by numeric sound ID and caches their contents.
Names use `seNNNNNN.spw`, usually inside `sound*/win/se/seNNN` folders, where the folder is the ID divided by 1000.
BGW files use a related [streaming-music format](Bgw.md).

## Layout

All integers are little-endian. The header occupies 48 bytes.
Audio begins at dataOffset and continues to fileSize, without gaps between stored blocks.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct SpwHeader {
    char signature[7];        // +0x00
    uint8_t unused;            // +0x07
    uint32_t fileSize;         // +0x08
    uint32_t encoding;          // +0x0C
    uint32_t soundId;           // +0x10
    int32_t length;            // +0x14
    int32_t loopStart;         // +0x18
    uint32_t rateBase;         // +0x1C
    uint32_t rateKey;          // +0x20
    uint32_t dataOffset;       // +0x24
    uint8_t volume;            // +0x28
    uint8_t flags;             // +0x29
    uint8_t channels;          // +0x2A
    uint8_t bits;              // +0x2B
    uint8_t block;             // +0x2C
    uint8_t padding[3];        // +0x2D
};
struct AdpcmChannelHeader {
    uint8_t predictorShift;    // +0x00
    // uint8_t packedSamples[block / 2]; // +0x01; variable length
};
#pragma pack(pop)
```

The payload is selected by encoding, with the same ADPCM and ATRAC3 bitstreams as BGW.
Of the other 1887 `.spw` paths, one is empty, 1828 contain only zero bytes, and 58 have zero headers with nonzero contents later.
They contain no readable SeWave header.

## Fields

Header values cover all 9975 SeWave files.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | signature | char[7] | Sound-effect identifier. | ASCII `SeWave` followed by zero in every header. |
| 0x07 | unused | uint8_t | Stored, not used by the client. | 0 in 9960 files; 253 in 15. |
| 0x08 | fileSize | uint32_t | Complete allocation/read size; absolute read end for encoding 3. | 957 to 4771852; 2789 distinct values. Equals actual size in every SeWave file. |
| 0x0C | encoding | uint32_t | Audio representation. | 0 in 8668 files; 1 in 311; 3 in 996. Paths below include unused encoding 2. |
| 0x10 | soundId | uint32_t | Resource identity used to match active voices and reuse an effect. | 1 to 556012; 9430 distinct values. Separate from the filename ID used for loading and caching. |
| 0x14 | length | int32_t | Exclusive end: ADPCM block groups, otherwise sample frames. | ADPCM: 101 to 296952 groups. PCM: 1859 to 1192951 sample frames. ATRAC3: 44032 to 2236416 sample frames, multiples of 1024. |
| 0x18 | loopStart | int32_t | Restart position in the same units as length; -1 disables looping. | -1 in 9435 files; 540 loop. Nonnegative ranges: ADPCM 1 to 64770; PCM 1796 to 295085; ATRAC3 1314 to 792194. |
| 0x1C | rateBase | uint32_t | First word of the sample-rate sum. | 2147629536 to 4025818354; 9485 distinct values. |
| 0x20 | rateKey | uint32_t | Added to rateBase; also encoding-3 XOR seed. | 269196942 to 2147385760; 9485 distinct values. |
| 0x24 | dataOffset | uint32_t | Absolute byte offset of audio. | Always 48. |
| 0x28 | volume | uint8_t | Volume-curve index used when flag 0x80 is set. | 0 (9953 files), 1 (1 file), 3 (3 files), 14 (1 file), 25 (1 file), 44 (1 file), 52 (1 file), 67 (2 files), 89 (1 file), 146 (1 file), 152 (2 files), 156 (3 files), 201 (1 file), 255 (4 files). Defined curve indices are 0..127. |
| 0x29 | flags | uint8_t | Playback behavior and voice-group bits. | Bit flags: each number is the sum of its set masks. Bits below. |
| 0x2A | channels | uint8_t | 1 mono, 2 stereo. | 1 in 8368 files; 2 in 1607. Both paths are handled. |
| 0x2B | bits | uint8_t | Output PCM bits per sample. | Always 16; passed directly to output format. |
| 0x2C | block | uint8_t | ADPCM samples per channel block, ATRAC3 profile, or unused PCM parameter. | 0 (996 files), 1 (311 files), 4 (17 files), 8 (6 files), 16 (8645 files). |
| 0x2D | padding | uint8_t[3] | Padding. | Always 0. |

### Sample rate and volume

Sample rate is `(rateBase + rateKey) & 0x7FFFFFFF`, with addition wrapping to 32 bits.
Every SeWave file gives 48000 Hz. The reader passes the resulting rate to the audio device.

The volume curve has 128 entries: 0 means silence, 127 means full level.
Entries 0, 1 and 127 give internal levels 0, 2340 and 4096.
Normally the requested effect level controls audible volume; flag 0x80 selects the stored volume for voice selection.
Without flag 0x20, the initial audible level comes from the requested level. A new flag-0x20 voice fades from volume-curve entry 1 to that requested level over 150 updates.
The stored byte can therefore differ from the audible level.
Of the 962 files with flag 0x80, 959 store volume 0, two store 67, and one stores 201, outside the defined curve.
Other stored bytes above 127 also fall outside that curve; they do not define additional volume settings.

### flags

When neither 0x80 nor 0x20 is set, the flag mask identifies voices eligible for replacement by an overlapping mask.
Replacement also requires the old voice's selection weight to be at or below the new voice's weight.
The low five bits can name overlapping voice groups; they are not a single enumeration.
If 0x80 is set, selection uses the stored-volume curve and clears the voice mask.
Otherwise 0x20 uses selection weight 20000 and installs runtime flag 0x40.
Other paths use requested-volume weight, or weight 20000 when bit 0x08 is set.
The selection weight decides which voice can be replaced; it is separate from audible volume.

| Bit | Mask | Meaning | Files with bit set |
|---|---|---|---|
| 0 | 0x01 | Replacement group 1. | 21 |
| 1 | 0x02 | Replacement group 2. | 12 |
| 2 | 0x04 | Replacement group 4. | 29 |
| 3 | 0x08 | Replacement group 8; holds voice-selection weight at 20000 through volume changes. | 9 |
| 4 | 0x10 | Replacement group 16. | 22 |
| 5 | 0x20 | Reuse a playing voice marked 0x40 when soundId matches. Fade other voices marked 0x40 out over 150 updates; a new voice fades in and receives flag 0x40. | 224 |
| 6 | 0x40 | Replacement group 64; target of flag-0x20 reuse/fades; holds selection weight through volume changes. | 4 |
| 7 | 0x80 | Use stored-volume selection weight and clear runtime flags; overrides 0x20 selection/setup weight. | 962 |

For example, stored `flags = 19` is `0x01 + 0x02 + 0x10` (one file).
The 0x20 reuse check and its 150-update fade setup still apply when combined with 0x80.

### Encoding and block size

A sample frame contains one simultaneous sample from each channel.
An ADPCM block group contains one compressed block for each channel.
ADPCM (adaptive differential pulse-code modulation) stores differences predicted from earlier samples.

| encoding | Meaning | Files |
|---|---|---|
| 0 | FFXI ADPCM; 16-bit decoded samples. | 8668 |
| 1 | PCM; consecutive sample frames, little-endian for 16-bit samples. | 311 |
| 2 | PCM; byte-swapped samples when `(bits & 0xF8) == 0x10` (16-bit samples are big-endian on disk). | 0 |
| 3 | XOR-scrambled ATRAC3 frames; 1024 decoded samples per channel per frame. | 996 |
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

In the files, ADPCM predictors are 0 (6155471 channel blocks), 1 (12535282 channel blocks), 2 (92889108 channel blocks), 3 (13807359 channel blocks), 4 (33266862 channel blocks).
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
| 0 | 384 bytes | Independent channel units, 192 bytes each; nominal 132 kbit/s profile. | 996 |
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


### Mono ATRAC3

SPW stores half of the stereo frame size for mono: 192 bytes for profile 0, 152 for profile 1, 96 for profile 2.
All 863 mono ATRAC3 files use profile 0 and 192-byte frames.
Unscramble that stored half-frame starting with key 0, duplicate it into both halves of a stereo decoder input, then decode.
Keep only the first channel's output samples.
For loop offsets, use this stored half-frame size as frameBytes.
Stereo SPW uses the full frame size and preserves both output channels.

## Reading it

1. Read the 48-byte header and require the seven-byte signature.
2. Recover sample rate by adding the rate words and clearing bit 31.
3. Select the block size and length units from encoding and channel count.
4. Walk complete stored blocks, using half-sized ATRAC3 frames for mono.
5. Decode with persistent history and apply loopStart in the correct units.

The complete sample below reads headers and walks stored blocks without decoding or playing audio.
It accepts both SPW and BGW. Run it with one or more filenames.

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
    if h["loop"] >= h["length"]:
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
