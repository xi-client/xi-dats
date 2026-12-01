# `Unclassified_05000500`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `23` files, ids `100407..100429` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 23 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

This group contains 23 byte-identical files, each 512 bytes long, with the shared four-byte prefix `05 00 05 00`. Their game purpose, owning subsystem, loader, and load timing are unverified. The catalogue marks none of these files as seen loaded; that does not show they are never loaded.

## Layout

```cpp
struct Unclassified05000500 {
    uint8_t prefix[4];
    uint8_t remainingBytes[508];
};
```

## Fields

### prefix

The first four bytes of each file. The census records the constant value `05000500` in all 23 files. These bytes identify the group, but their game meaning is unverified; the unit is bytes. No listed reader reads this field; the listed reader set is empty, so actual client use remains unverified.

### remainingBytes

The 508 bytes at offsets 4 through 511. The census records the same 508-byte value in all 23 files; its exact value is shown in the census. The span is kept opaque because no subfields are established, and its meaning is unverified. No listed reader reads this field; the listed reader set is empty, so actual client use remains unverified.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`23` of `23` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Unclassified05000500` | repeated from file offset 0 (as many as fit) | 23 | 23 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `prefix` | `uint8_t[4]` | +0x00 | constant | `05000500` |
| `remainingBytes` | `uint8_t[508]` | +0x04 | constant | `0A00140019001E002D00320037003C0050005F00640064007D0091009600B400CD00D200F5001301180100004001630168019501BD01C201F401F401210226025D028F029402D00207030C034D0389038E03D40315041A046504AB04B004B00400054B055005A505FA055406AE060D076C07D0073408340800000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

No client decoding path is established for this group. A reader that preserves the known extent and prefix can keep the remaining bytes opaque:

```cpp
#include <algorithm>
#include <cstdint>
#include <istream>
#include <iterator>
#include <stdexcept>
#include <vector>

std::vector<uint8_t> readUnclassified05000500(std::istream& input) {
    std::vector<uint8_t> bytes((std::istreambuf_iterator<char>(input)), {});
    constexpr uint8_t expectedPrefix[] = {0x05, 0x00, 0x05, 0x00};
    if (bytes.size() != 512 || !std::equal(std::begin(expectedPrefix), std::end(expectedPrefix), bytes.begin())) {
        throw std::runtime_error("unexpected file extent or prefix");
    }
    return bytes;
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September client reader VA has been identified for this group, and no load time is established. Whether the client consumes these files remains unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 100407 | `ROM/324/60.DAT` | 512 | unknown |
| 100408 | `ROM/324/61.DAT` | 512 | unknown |
| 100409 | `ROM/324/62.DAT` | 512 | unknown |
| 100410 | `ROM/324/63.DAT` | 512 | unknown |
| 100411 | `ROM/324/64.DAT` | 512 | unknown |
| 100412 | `ROM/324/65.DAT` | 512 | unknown |
| 100413 | `ROM/324/66.DAT` | 512 | unknown |
| 100414 | `ROM/324/67.DAT` | 512 | unknown |
| 100415 | `ROM/324/68.DAT` | 512 | unknown |
| 100416 | `ROM/324/69.DAT` | 512 | unknown |
| 100417 | `ROM/324/70.DAT` | 512 | unknown |
| 100418 | `ROM/324/71.DAT` | 512 | unknown |
| 100419 | `ROM/324/72.DAT` | 512 | unknown |
| 100420 | `ROM/324/73.DAT` | 512 | unknown |
| 100421 | `ROM/324/74.DAT` | 512 | unknown |
| 100422 | `ROM/324/75.DAT` | 512 | unknown |
| 100423 | `ROM/324/76.DAT` | 512 | unknown |
| 100424 | `ROM/324/77.DAT` | 512 | unknown |
| 100425 | `ROM/324/78.DAT` | 512 | unknown |
| 100426 | `ROM/324/79.DAT` | 512 | unknown |
| 100427 | `ROM/324/80.DAT` | 512 | unknown |
| 100428 | `ROM/324/81.DAT` | 512 | unknown |
| 100429 | `ROM/324/82.DAT` | 512 | unknown |
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked cb35a2eb34b8be5697cbd627519eb7efe71ef9330b01bd23a70a82042275d534 -->
