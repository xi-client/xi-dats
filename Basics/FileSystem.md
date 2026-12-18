# `FileSystem`

How the client turns a file ID into a DAT path on disk.

Migrated from the 2026-05 working notes; to be re-verified against the client (the index layout below is measured on the September 2026 install).

## Index tables

The install holds a pair of index tables per volume: `FTABLE*.DAT` and `VTABLE*.DAT`. The client merges them into two parallel arrays indexed by file ID:

| Table | Entry | Meaning |
|---|---|---|
| `ftable[id]` | `uint16`, little endian | `(folder << 7) \| file`: folder in the high bits, file number in the low 7 bits |
| `vtable[id]` | `uint8` | volume number; `0` means the ID has no file |

So:

```
volume = vtable[id]            ; 0 -> absent
folder = ftable[id] >> 7
file   = ftable[id] & 0x7F
path   = ROM{volume == 1 ? "" : volume}/{folder}/{file}.DAT
```

The client builds that path as `/ROM/{folder}/{file}.DAT` for volume 1 and `/ROM{volume}/{folder}/{file}.DAT` for the others, with the volume number taken from a table. ffximain's zone notes also record a third form, `\CDROM\%d\%d.DAT` (two numbers, presumably folder and file), which the file loader uses in its other modes; the notes do not name those modes, and this is probably a CD-ROM layout without volume folders.

The index tables hold nothing else: `VTABLE*.DAT` is one volume byte per file ID and `FTABLE*.DAT` one folder/file word per file ID. Game data is never "in the VTABLE". For example, the lists of items that Porter Moogle storage slips hold are script data inside the zone event files, which these tables only locate; see [ZoneEvents](../Formats/ZoneEvents.md#storage-slip-table).

The retail install has 109,701 table entries. Of these, 86,153 IDs are assigned (non-zero volume) and lead to 51,513 distinct paths: several IDs can share one file. Another 1,363 files exist on disk that no ID points to; [Unused](../Unused.md#not-addressable) lists them.

### Worked example

ID 100 is the first zone data file:

  * `vtable[100] = 1`, so the volume is plain `ROM` (volume 1 has no number in its name);
  * `ftable[100]` decodes to folder 0, file 28;
  * the path is `ROM/0/28.DAT`.

## Folders on disk

| Folder | Contents |
|---|---|
| `ROM`, `ROM2` .. `ROM9` | DAT volumes. Each has numbered subfolders (for example `ROM/26/45.DAT`) and its own index tables. Volume 1 is the folder without a number. |
| `ROM255` | Asset-only volume. It has no index tables and no ID leads to it. |
| `sound`, `sound2` .. `sound6`, `sound9` | Sound and music files, addressed by name and not by file ID. |
| `mov` | Movie files. |
| `SYS` | System files. |

The files in the folders outside the indexed volumes are listed in [Other assets](../Catalog/Assets.md); files directly in the install folder are not listed. Every indexed file is in the [catalogue](../Catalog), which has one page per volume.

## Per-zone files

Zone-dependent formats have a base ID per range of zone numbers. The zone's file ID is the base plus the zone number (within its range):

| Format | Zones 0..255 | Zones 256..511 |
|---|---|---|
| [ZoneData](../Formats/ZoneData.md) | 100 | 83891 |
| [EntityNames](../Formats/EntityNames.md) | 6720 | 86491 |
| [Dialog](../Formats/Dialog.md) (English) | 6420 | 85591 |
| [ZoneEvents](../Formats/ZoneEvents.md) | 5820 | 84991 |

For example, the events file of zone 5 is ID 5825.

These bases were checked against the September 2026 client (image 471011C8), except for one:

  * ZoneEvents: `0x100AEB80` adds 5820, or 84991 - 256, to the zone number.
  * EntityNames: `0x10095380` adds 6720, or 86491 - 256, to the zone number.
  * Dialog: the English resource table holds 6420 at `0x1038A6F4` and 85591 at `0x1038A700`. Other languages use other bases.
  * ZoneData: `0x10178DF0` adds 100 to map numbers below 600, and 83191 to map numbers from 600. How it gets the map number for zones 256 and above was not checked, so the base 83891 still comes from community notes.

## Container

Most DATs share one chunked layout: see [ResourceContainer](ResourceContainer.md). Other formats, such as the text tables, have their own headers; see [Formats](../Formats).

## Sources

xi-tinkerer's DAT path and ID-mapping code, Ashita's `dats.lua` FTABLE/VTABLE lookup, and atom0s's XiEvents per-zone path table gave the original shape of this page; the layout above was then measured on the retail install. The path forms the client builds, including the `\CDROM` form, come from ffximain's zone notes ([xi-client/ffximain](https://github.com/xi-client/ffximain) `docs/systems/world.md`).
