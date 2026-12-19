# `Misc_01`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `7` files, ids `7033..67640` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 7 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

These seven files share a first byte of `0x01`. That byte only places them in the catalog's small unclassified-prefix group; it does not establish one common file format. The files fall into three different four-byte prefixes: two files begin `01 02 FF 01` (ids 7033 and 7037), one begins `01 00 00 03` (id 33187), and four begin `01 00 00 00` (ids 57882, 67638, 67639 and 67640). The three 160-byte files 67638, 67639 and 67640 have identical bytes.

In the December 11 sample the two large files have 82,080 and 112,320 consecutive three-byte units respectively, containing 86 and 147 distinct triplets. File 57882 and the three 160-byte files start with a little-endian word of 32 bits equal to 1 followed by the file length minus eight (28 and 152 respectively).

**Identification.** Six of the seven files are identified; they share only the first byte.

- **Weather pattern tables (7033 `ROM/27/78`, 7037 `ROM/188/67`).** Event instruction `0x72` (`XiEvent::GetWeather`, `0x100B85A0`) reads DAT `7033`, or `7037` when the event's work value 2 is 100 or more, then copies the three bytes at `6480 × weatherPattern + 3 × (time mod 2160)` into zone work values 2 to 4. A pattern is therefore 6,480 bytes: 2,160 three-byte slots. Both files are whole numbers of patterns (246,240 / 6,480 = 38 and 336,960 / 6,480 = 52). [ResourceExtractor](https://github.com/Windower/ResourceExtractor) (no license; facts only) reads the same files as weather, pairs them with the zone-to-pattern files `ROM/27/77` (zones 0 to 99) and `ROM/188/66` (zones 100 and up), describes the 2,160 slots as 30 days × 12 months × 6 years, and treats `0xFF` as no weather. [XiEvents](https://github.com/atom0s/XiEvents) (AGPL-3.0) documents instruction `0x72` with the same choice of files.
- **Event files (57882 `ROM/186/96`, 67638 to 67640 `ROM/371/59` to `61`).** Through the event-file read routine (`0x100AEC70`) these are event files `1001`, `2027`, `2028` and `2029`, with the [ZoneEvents](ZoneEvents.md) layout. FFXIDat's `defs.csv` (AGPL-3.0) labels `ROM/186/96` as the second Aht Urhgan Whitegate event file (its companion, event file 1000, is [Misc_53](Misc_53.md)). Event files 2027 to 2029 are zone overlays 1027 to 1029; [LandSandBoat](https://github.com/LandSandBoat/server) (GPL-3.0) and retail-resources (no license; facts only) name them as the Reisenjima Henge areas of The Voracious Resurgence missions 6-2 and 6-3. Their first word `1` would be a block count of one; that has not been checked against the bytes.
- **33187 (`ROM/76/25`).** Not identified. It is the id just before [Misc_8A](Misc_8A.md)'s file 33188.

The field notes below describe only the shared first byte. The readers named above are not yet in this page's generated reader list.

## Layout

| Property | Value |
|---|---:|
| **header-size** | `1` |

```cpp
// The verified group prefix; no payload structure is established.
struct Misc01Prefix {
    uint8_t firstByte;
};
```

## Fields

### `firstByte`

Unit: one byte at file offset 0. The census reads this prefix once in each of the 7 files and classifies it as constant `1`. This byte is the shared prefix used to group these files; no further meaning is established. The reader list for this group is empty, so the client never reads this byte through an identified reader, and use through an unidentified path remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`7` of `7` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Misc01Prefix` | once at file offset 0 | 7 | 7 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `firstByte` | `uint8_t` | +0x00 | constant | `1` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No packing, encryption, compression, or payload structure is verified for this group. The routine below checks the first byte of the real file `ROM/27/78.DAT` and preserves all bytes unchanged; it does not decode a payload.

```csharp
static byte[] ReadMisc01File(string installRoot) {
    string path = Path.Combine(installRoot, "ROM", "27", "78.DAT");
    byte[] bytes = File.ReadAllBytes(path);
    if (bytes.Length == 0 || bytes[0] != 0x01)
        throw new InvalidDataException("not in the Misc_01 prefix group");
    return bytes;
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

See **Identification** in the Description: `0x100B85A0` reads files 7033 and 7037, and the event-data readers on [ZoneEvents](ZoneEvents.md) read files 57882 and 67638 to 67640. No reader of file 33187 has been identified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 7033 | `ROM/27/78.DAT` | 246240 | unknown |
| 7037 | `ROM/188/67.DAT` | 336960 | unknown |
| 33187 | `ROM/76/25.DAT` | 1123 | unknown |
| 57882 | `ROM/186/96.DAT` | 36 | unknown |
| 67638 | `ROM/371/59.DAT` | 160 | unknown |
| 67639 | `ROM/371/60.DAT` | 160 | unknown |
| 67640 | `ROM/371/61.DAT` | 160 | unknown |
<!-- xidats:generated:end files -->
