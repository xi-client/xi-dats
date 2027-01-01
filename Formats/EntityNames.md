# Entity names

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 332 files under 332 file IDs, from 6720 to 86534 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 28 to 31776 bytes |
<!-- xidats:generated:end info -->

## What it is

These files supply names for a zone's monsters, NPCs, and named script actors.
The client loads the table during zone entry and uses it for NPC display names, event text, tracking lists, and compass labels.
Entity numbers connect these names to actors in [event scripts](ZoneEvents.md).
An entity number is the server's identifier for an actor; it is distinct from the actor's short target index.

## Layout

All integers are little-endian.
There is no file header.
Complete records begin at file offset zero and occupy 32 bytes each.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct EntityNameRecord {             // 0x20 bytes
    char name[24];                    // +0x00
    uint32_t nameTerminator;           // +0x18
    uint32_t entityNumber;             // +0x1C
};
struct EmptyNameTable {               // Entire file; 0x1C bytes
    char name[24];                    // +0x00
    uint32_t nameTerminator;           // +0x18
};
#pragma pack(pop)
```

A regular table is an array of `EntityNameRecord`, with no bytes after its last record.
An empty table contains `EmptyNameTable` alone: ASCII `none`, then 24 zero bytes.
Its 28 bytes do not form a complete record, so its loaded row count is zero.

## Fields

The values cover all 332 files: 133,252 complete records in 327 files, plus five empty tables.
Those bytes total 4,264,204: `133252 * 32 + 5 * 28`.

### EntityNameRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `name` | `char[24]` | Display name; stop at the first zero or after 24 bytes. | ASCII in the files; 0 to 24 text bytes, zero-padded to 24; 14,934 distinct names. Nonzero bytes range from `0x20` to `0x7A`. There are 138 full-length names. |
| `+0x18` | `nameTerminator` | `uint32_t` | Zero terminator for a full-length name; the loader also writes zero here. | Always 0 (133,252 records). |
| `+0x1C` | `entityNumber` | `uint32_t` | Full server ID. Exact lookup compares all bits; target-index lookup compares `entityNumber & 0x3FF`. | `0x0` to `0x1408376`; 132,799 distinct values; integer IDs, no byte alignment. Zero occurs 328 times. |

The first record of every regular table is `none`, with entity number 0 (327 records).
Zero is the placeholder ID for that name; lookup compares it by the same rules as other IDs.
For example, one `Moogle` row has full ID `0x0110A19D` and target index `0x19D` (413).
Keep the full ID when changing a name: other zones can reuse that short target index.
The first match in file order wins in both lookup forms.

### EmptyNameTable

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `name` | `char[24]` | Empty-table label. | ASCII `none`, followed by 20 zero bytes (5 files; 1 distinct value). |
| `+0x18` | `nameTerminator` | `uint32_t` | Zero terminator. | Always 0 (5 files). |

### File selection

| Zone selector | DAT file ID |
|---|---|
| Zone number below 256 | `6720 + zoneNumber` |
| Zone number at least 256 | `86235 + zoneNumber` |
| Subzone number 1000 to 1299 inclusive | `66911 + zoneSubNumber`, overriding the zone rule |

## Reading it

1. Divide the file size by 32, rounding down, to obtain the loaded record count.
2. Read that many records from offset zero.
3. Decode each name's first 24 bytes as ASCII, stopping at zero.
4. Retain the full entity number; use its low ten bits only for target-index lookup.
5. Preserve the 28-byte empty-table form when writing an empty table.

Save this as `names.py` and run `python names.py path/to/file.DAT`.

```python
from pathlib import Path
import struct
import sys

def read_names(data):
    rows = []
    for offset in range(0, len(data) - 31, 32):
        name, terminator, entity_id = struct.unpack_from("<24sII", data, offset)
        assert terminator == 0
        text = name.split(b"\0", 1)[0]
        assert name[len(text):] == bytes(24 - len(text))
        rows.append((text.decode("ascii"), entity_id))
    tail = data[len(rows) * 32:]
    assert tail in (b"", b"none" + bytes(24))
    return rows, tail

if __name__ == "__main__":
    rows, tail = read_names(Path(sys.argv[1]).read_bytes())
    for name, entity_id in rows:
        print(f"{entity_id:08X}\t{name}")
    print(f"{len(rows)} records; {len(tail)} trailing bytes", file=sys.stderr)
```

## Not known yet

Names use the client’s Shift-JIS based game text encoding. The target window passes the stored name to the same glyph decoder used for other game text. These installed names contain only ASCII.

## Client functions

Addresses belong to unpacked image SHA-256 `34a639904248b761aaaaba62ce480c7817ab81e53499a79f555018b1a4aee145`.

| Address | What it does with this data |
|---|---|
| `0x10095470` | Selects and loads the zone table, counts complete rows, and writes each name terminator. |
| `0x1008A9D0` | Returns the first name whose entity number has the requested low ten bits. |
| `0x1008AA20` | Returns the first name with the requested complete entity number. |
| `0x1009B640` | Looks up an NPC's name when processing its server update and copies it into the entity. |
| `0x100A1E40` | Falls back to this table when a server ID has no live entity name. |
| `0x100770E0` | Expands tracked and target actor names into event text. |
| `0x101FCBC0` | Uses name lookup when filling tracking-menu entries. |
| `0x10221AC0` | Uses name lookup for tracked and nearest-entity compass labels. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 6720–6975 (256 files) | `ROM3/2/110.DAT` to `ROM/27/64.DAT` | 28 to 31776 |
| 67911–67943 (33 files) | `ROM/214/62.DAT` to `ROM/376/31.DAT` | 448 to 27616 |
| 86491–86520 (30 files) | `ROM9/6/45.DAT` to `ROM/306/61.DAT` | 544 to 29792 |
| 86522–86534 (13 files) | `ROM/362/25.DAT` to `ROM/378/106.DAT` | 992 to 29088 |
<!-- xidats:generated:end files -->
