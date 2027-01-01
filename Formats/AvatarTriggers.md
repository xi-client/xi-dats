# Avatar sound and vibration triggers

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 8 files under 8 file IDs, from 31728 to 31735 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 576 to 3264 bytes |
<!-- xidats:generated:end info -->

## What it is

These files time sounds and controller vibration against character-preview animation frames.
The preview loads file `31728 + raceIndex` with sound resources from file `31736 + raceIndex`.
A track is an ordered list of events; each event fires when the [motion](AvatarMotion.md) reaches its frame.
The sounds live in a separate [resource container](../Basics/ResourceContainer.md).

## Layout

All numbers are little-endian. Offsets start at each structure's beginning.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct TriggerHeader {           // 24 bytes, file offset 0
    char magic[8];                // +0x00
    uint32_t flags;               // +0x08
    int32_t trackIndex;           // +0x0C
    int32_t trackCount;           // +0x10
    int32_t trackCapacity;        // +0x14
};
struct TrackHeader {             // 12 bytes
    int32_t opcodeIndex;          // +0x00
    int32_t opcodeCount;          // +0x04
    int32_t opcodeCapacity;       // +0x08
};
struct TriggerEvent {            // 12 bytes
    int32_t id;                   // +0x00
    int32_t triggerFrame;         // +0x04
    int32_t payload;              // +0x08
};
#pragma pack(pop)
```

The header is followed by `trackCount` tracks.
Each track contains one `TrackHeader`, then `opcodeCount` events, then the next track.
There is no alignment gap or trailing data.
File size is `24 + 12 * trackCount + 12 * sum(opcodeCount)` bytes.
The client reads tracks when `trackCapacity > 0`, and events when `opcodeCapacity > 0`.

## Fields

Values cover all eight files: 48 tracks and 889 events.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | magic | char[8] | Format and version, ASCII without a terminator. | `OC:01.00` in 8 headers; 8 bytes, one distinct value. |
| 0x08 | flags | uint32_t | System state copied into the object in memory. | Bit flags: each number is the sum of the masks of the bits that are on. Bits below; `1 = 0x1`. |
| 0x0C | trackIndex | int32_t | Selected track index; `-1` means none selected. | `-1` in 8 headers means none selected. The selection function treats a request of -1 as the last track (index 5 here); 0 to `trackCount-1` select tracks directly. |
| 0x10 | trackCount | int32_t | Number of stored tracks. | 6 in every header; equals `trackCapacity`. |
| 0x14 | trackCapacity | int32_t | Number of track slots in memory to reserve. | 6 in every header, measured in tracks. |

| Bit | Mask | Meaning | Records with it set |
|---|---|---|---|
| 0 | 0x00000001 | Track-system initialization flag, also saved and printed. Event playback does not test it. | 8 |
| 1–31 | 0xFFFFFFFE | No separate behavior uses these bits. All are clear in the installed files. | 0 |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | opcodeIndex | int32_t | Current event index; `-1` means no current event. | `-1` in all 48 tracks; indices during playback are zero-based; a requested index outside 0 to `opcodeCount-1` clears the selection to -1. |
| 0x04 | opcodeCount | int32_t | Number of events following this header. | 10 values: 0, 2, 34, 44, 67, 97, 103, 116, 122, 258; equals `opcodeCapacity`. |
| 0x08 | opcodeCapacity | int32_t | Number of event slots in memory to reserve. | Same 10 values as `opcodeCount`; 0 means an empty track. |

Track 0 has 122, 103, 34, 67, 116, 258, 97, and 44 events in file-id order `31728` through `31735`.
Tracks 1 and 4 are empty; tracks 2, 3, and 5 each contain two events in every file.
Movement synchronizes tracks 2, 3, 4, and 5 for backward movement, running, standing, and walking, respectively. Ordinary event playback reads only tracks 0 and 1.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | id | int32_t | Event action. | Action table below. |
| 0x04 | triggerFrame | int32_t | First animation sample frame at which this event is due. | 1 to 2944 frames, integer steps; non-decreasing within every track. |
| 0x08 | payload | int32_t | Sound tag for id 0; replacement vibration value for ids 1 and 2. | 1 to 9092, integer steps, in the files; all belong to sound events. |

| Value | Meaning | Records |
|---|---|---|
| 0 | Play the sound named by payload. | 889 |
| 1 | Replace the left vibration request. | 0 |
| 2 | Replace the right vibration request. | 0 |
| All other int32 values | No effect. | 0 |

### payload

For a sound, format the number as at least four decimal digits, padding with leading zeros.
The first four ASCII bytes select a type-`0x3D` resource in the companion file.
Tag `4056` starts direct playback (1 event in the files); other tags create positioned sound elements (888 events).
Vibration events replace the stored left or right value; they do not add to it.
For either vibration action, payload values at or below 0 stop that side. Left values above 0 add that many request units per update. Right values 1 to 127 mark a pending request but add no units; values 128 to 2147483647 add one unit per update. These are integer input-request units, not percentages; no file contains vibration actions.

Playback fires events whose frame threshold has been reached, then advances to the next event.
Seeking selects the first event at or after the requested frame. A backward frame change rewinds the tracks. Resetting clears vibration and selects the first event of each track.

## Reading it

1. Check the eight-byte magic and read the four header words.
2. Read each track header, followed immediately by that track's events.
3. Keep track and event indices separate from their counts.
4. Check that the last event ends at the file size.

Pass a file path to this complete example.

```python
import struct
import sys
from pathlib import Path

data = Path(sys.argv[1]).read_bytes()
magic, flags, selected, count, capacity = struct.unpack_from("<8sIiii", data)
assert magic == b"OC:01.00"
assert 0 <= count <= capacity
at = 24
for track in range(count if capacity > 0 else 0):
    cursor, n, total = struct.unpack_from("<iii", data, at)
    at += 12
    assert 0 <= n <= total
    events = []
    for _ in range(n if total > 0 else 0):
        events.append(struct.unpack_from("<iii", data, at))
        at += 12
    print(track, cursor, events)
assert at == len(data)
```

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 31728 | `ROM/67/108.DAT` | 1632 |
| 31729 | `ROM/67/109.DAT` | 1404 |
| 31730 | `ROM/67/110.DAT` | 576 |
| 31731 | `ROM/67/111.DAT` | 972 |
| 31732 | `ROM/67/112.DAT` | 1560 |
| 31733 | `ROM/67/113.DAT` | 3264 |
| 31734 | `ROM/67/114.DAT` | 1332 |
| 31735 | `ROM/67/115.DAT` | 696 |
<!-- xidats:generated:end files -->
