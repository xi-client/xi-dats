# `Unclassified_04000000`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `82` files, ids `31105..67637` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 82 / seen-unexplained 0` |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

The files grouped here share the four leading bytes `04 00 00 00`. This is the only common structure
verified for the group. Their purpose is unverified. No September reader is tied to these files. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. Which client component loads them and when
remain unverified.

## Layout

| **header-size** | `4` |

```cpp
struct ObservedPrefix {
    uint32_t firstWord; // The four bytes at offset 0, shown as a little-endian word.
};
```

The bytes from offset 4 through end of file have no verified field boundaries or structure; the
tail layout is unverified. The prefix model above records the common bytes only and does not
establish a complete client format.

## Fields

### `firstWord`

Unit: one 32-bit little-endian word at offset `0`. Its bytes are `04 00 00 00`, which identifies
this observed file group; whether the client treats it as a type, version, length, or another value
is unverified. The client never reads this field in the verified reader set; no September reader VA
is listed for this page, so the set checked is empty. Census: `4` in all `82` files.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`82` of `82` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ObservedPrefix` | once at file offset 0 | 82 | 82 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `firstWord` | `uint32_t` | +0x00 | constant | `4` |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: no reader functions are listed for this page yet.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Read the file as bytes and check the four-byte prefix. The remaining bytes can be retained as an
unparsed tail, but no record boundaries, byte transformation, compression, or other decoding of the
tail is verified. This code recognizes the observed group; it does not decode the unknown contents.

```csharp
static byte[] ReadUnparsedTail(string path)
{
    byte[] data = File.ReadAllBytes(path);
    byte[] prefix = { 0x04, 0x00, 0x00, 0x00 };
    if (data.Length < prefix.Length || !data.AsSpan(0, 4).SequenceEqual(prefix))
        throw new InvalidDataException("Unexpected file prefix.");
    return data[4..];
}
```

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

No September reader function has been verified for this group. The loader and the time at which
these files might be requested remain unverified.

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 31105 | `ROM/63/1.DAT` | 184040 | unknown |
| 31107 | `ROM/63/3.DAT` | 203392 | unknown |
| 31109 | `ROM/63/5.DAT` | 309216 | unknown |
| 31111 | `ROM/63/7.DAT` | 284984 | unknown |
| 31113 | `ROM/63/9.DAT` | 315104 | unknown |
| 31115 | `ROM/63/11.DAT` | 323240 | unknown |
| 31117 | `ROM/63/13.DAT` | 265304 | unknown |
| 31119 | `ROM/63/15.DAT` | 327736 | unknown |
| 31121 | `ROM/63/17.DAT` | 317520 | unknown |
| 31123 | `ROM/63/19.DAT` | 298232 | unknown |
| 31125 | `ROM/63/21.DAT` | 177368 | unknown |
| 31127 | `ROM/63/23.DAT` | 186224 | unknown |
| 31129 | `ROM/63/25.DAT` | 322792 | unknown |
| 31131 | `ROM/63/27.DAT` | 317408 | unknown |
| 31133 | `ROM/63/29.DAT` | 267632 | unknown |
| 31135 | `ROM/63/31.DAT` | 297584 | unknown |
| 31137 | `ROM/63/33.DAT` | 235984 | unknown |
| 31139 | `ROM/63/35.DAT` | 287992 | unknown |
| 31141 | `ROM/63/37.DAT` | 331160 | unknown |
| 31143 | `ROM/63/39.DAT` | 258240 | unknown |
| 31145 | `ROM/63/41.DAT` | 191112 | unknown |
| 31147 | `ROM/63/43.DAT` | 198568 | unknown |
| 31149 | `ROM/63/45.DAT` | 234280 | unknown |
| 31151 | `ROM/63/47.DAT` | 227056 | unknown |
| 31153 | `ROM/63/49.DAT` | 228128 | unknown |
| 31155 | `ROM/63/51.DAT` | 217280 | unknown |
| 31157 | `ROM/63/53.DAT` | 243816 | unknown |
| 31159 | `ROM/63/55.DAT` | 199768 | unknown |
| 31161 | `ROM/63/57.DAT` | 240760 | unknown |
| 31163 | `ROM/63/59.DAT` | 241120 | unknown |
| 31165 | `ROM/63/61.DAT` | 191904 | unknown |
| 31167 | `ROM/63/63.DAT` | 192168 | unknown |
| 31169 | `ROM/63/65.DAT` | 271608 | unknown |
| 31171 | `ROM/63/67.DAT` | 287928 | unknown |
| 31173 | `ROM/63/69.DAT` | 277000 | unknown |
| 31175 | `ROM/63/71.DAT` | 292040 | unknown |
| 31177 | `ROM/63/73.DAT` | 248752 | unknown |
| 31179 | `ROM/63/75.DAT` | 290536 | unknown |
| 31181 | `ROM/63/77.DAT` | 277376 | unknown |
| 31183 | `ROM/63/79.DAT` | 287752 | unknown |
| 31185 | `ROM/63/81.DAT` | 176376 | unknown |
| 31187 | `ROM/63/83.DAT` | 164208 | unknown |
| 31189 | `ROM/63/85.DAT` | 330104 | unknown |
| 31191 | `ROM/63/87.DAT` | 324488 | unknown |
| 31193 | `ROM/63/89.DAT` | 267328 | unknown |
| 31195 | `ROM/63/91.DAT` | 308208 | unknown |
| 31197 | `ROM/63/93.DAT` | 167232 | unknown |
| 31199 | `ROM/63/95.DAT` | 341784 | unknown |
| 31201 | `ROM/63/97.DAT` | 218024 | unknown |
| 31203 | `ROM/63/99.DAT` | 279632 | unknown |

32 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 99de1f31b3e1e5c839554809141f1b39b51672069fcf394585eb413ddf955247 -->
