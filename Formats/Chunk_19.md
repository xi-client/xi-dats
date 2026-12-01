# `Chunk_19`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `10755` files, ids `0..109133` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 10755 / seen-unexplained 0` |
| **Readers** | `0x10071270`<br>`0x10071E00`<br>`0x10072290`<br>`0x100722C0`<br>`0x1003D160`<br>`0x10054500`<br>`0x100547A0`<br>`0x10054480`<br>`0x10054490` |
<!-- xidats:generated:end info -->

## Description

Type `0x19` resources store scalar keyframe curves. The resource loader at `0x10071270` creates the resource and calls `0x10071E00`, which copies the entire chunk, header included, to resource offset `0x20`. Loading does not unpack or rewrite the keyframe payload.

One verified use is camera transition interpolation: `0x1003D160` searches for type `0x19` by its four-byte name and evaluates the resulting curve with `0x10054500` or `0x100547A0`. The caller chooses linear or eased interpolation; there is no verified interpolation-mode field in this chunk. The catalogue lists 10,755 file IDs containing this type. The catalogue marks none of these files as seen loaded; that does not show they are never loaded. When any particular file is requested is unverified.

## Layout

| Layout parameter | Bytes / field |
|---|---|
| **chunk-header-size** | `16` |
| **header-size** | `0` |
| **record-size** | `8` |

```cpp
#pragma pack(push, 1)
struct Chunk19Header {
    uint8_t name[4];              // +0x00
    uint32_t type_length_word;    // +0x04
    uint8_t header_extension[8];  // +0x08
};
struct Chunk19Keyframe {
    float time;                   // +0x00 in the payload
    float value;                  // +0x04 in the payload
};
#pragma pack(pop)
```

All numeric fields are little-endian; floats are IEEE 754 binary32. The enclosing chunk header occupies 16 bytes. Keyframes begin at the first payload byte (chunk offset `0x10`) and occupy 8 bytes each. There is no stored keyframe count: the evaluators advance through time/value pairs and use `1.0` as the terminal time threshold. The chunk extent supplies the parser's outer bound. Bytes after the terminal keyframe up to that extent are trailing alignment bytes, whose semantics are unverified.

## Fields

Values below are from the generated census of every one of the 10,755 catalogued files: 208,629 type-`0x19` chunk headers and 1,293,992 eight-byte payload records. The keyframe record count treats the whole payload as consecutive 8-byte pairs, so it includes any bytes after the terminal `1.0` pair.

### name

Four raw identifier bytes at chunk offset `0x00`, without a terminator. The resource search at `0x100722C0` compares this field as a 32-bit word against the requested tag; a zero requested tag accepts any name. The census sees 13,883 distinct four-byte values over all 208,629 chunks, and its individual byte values range from `32` (`0x20`) to `122` (`0x7A`). The most common are `6B303030` (2,228 chunks), `6B303031` (1,789), and `76696231` (1,671). What each name selects is unverified.

### type_length_word

A 32-bit word at offset `0x04`. `0x10071270` reads it to compute the chunk length `((word >> 7) & 0x7FFFF) * 16` and to select the resource class from `word & 0x7F`; `0x10071E00` reads the same length to copy the chunk to resource offset `0x20`. Bits `0..6` select type `0x19`, bits `7..25` give the total chunk length in 16-byte units, and bits `26..31` are ignored by both operations, so their meaning is unverified. The census sees 39 distinct words from `281` (`0x119`) to `4026532377` (`0xF0000219`). The most common are `537` (`0x219`, 73,838 chunks), `409` (`0x199`, 64,597), `665` (`0x299`, 41,034), `793` (`0x319`, 12,209), and `281` (`0x119`, 8,272).

### header_extension

Eight bytes at offset `0x08`. `0x10071E00` copies them with the rest of the chunk, but no listed reader reads them for a decision. All eight bytes are `0` in every one of the 208,629 chunks in the census. Their meaning is unverified.

### time

The first float of each keyframe, at payload offset `0x00` (chunk offset `0x10 + 8*i`). It is a dimensionless position on the curve. `0x10054500` and `0x100547A0` read it while looking for the segment whose right endpoint is at or past the requested position, then interpolate with it; `0x100547A0` uses the ratio `u=(x-t0)/(t1-t0)` to form a `2*u*u` weight below `0.5` and a `1-2*(1-u)*(1-u)` weight otherwise. The census reads 1,293,992 records over all 10,755 files and its values range from `0` to `1`. Its most common values are `0` (312,090 records), `1` (208,629), a second zero-valued group (10,517), `0.5` (4,384), and `0.166667` (3,308). The client uses the terminal threshold rather than deriving a count from the chunk length; a standalone parser should check the chunk boundary before every read.

### value

The second float of each keyframe, at payload offset `0x04` (chunk offset `0x14 + 8*i`). This is the scalar output at that time. `0x10054500` and `0x100547A0` read it as the endpoint value and return an interpolation between the two surrounding values; in the verified camera path that result is the transition interpolation output. Its unit depends on the caller. The census reads 1,293,992 records over all 10,755 files; its values range from `-180.198914` to `1000.997986`, with 40,410 distinct values. Its most common values are `0` (315,253 records), a second zero-valued group (94,510), `0.5` (34,857), `0.04` (34,220), and `0.06` (19,613), so the field is not restricted to `[0,1]`.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`10,755` of `10,755` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `Chunk19Header` | once per type-0x19 chunk header | 208,629 | 10,755 |
| `Chunk19Keyframe` | repeated after the 0-byte payload prefix (as many as fit) | 1,293,992 | 10,755 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `name` | `uint8_t[4]` | +0x00 | widely variable | 13,883 distinct; element values 32 (0x20) .. 122 (0x7A); most common `6B303030` ×2,228, `6B303031` ×1,789, `76696231` ×1,671 |
| `type_length_word` | `uint32_t` | +0x04 | widely variable | 281 (0x119) .. 4026532377 (0xF0000219), 39 distinct; most common `537 (0x219)` ×73,838, `409 (0x199)` ×64,597, `665 (0x299)` ×41,034, `793 (0x319)` ×12,209, `281 (0x119)` ×8,272 |
| `header_extension` | `uint8_t[8]` | +0x08 | always zero | all 8 bytes are 0 |
| `time` | `float` | +0x00 | widely variable | 0 .. 1, more than 65,536 distinct; most common `0` ×312,090, `1` ×208,629, `0` ×10,517, `0.5` ×4,384, `0.166667` ×3,308 |
| `value` | `float` | +0x04 | widely variable | -180.198914 .. 1000.997986, 40,410 distinct; most common `0` ×315,253, `0` ×94,510, `0.5` ×34,857, `0.04` ×34,220, `0.06` ×19,613 |

Relations: none found (no field equals another field, a size or a record index in every record, and none is fixed per folder).

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `name` | `Chunk19Header` | offset 0: not matched (every plain register read would match) |
| `type_length_word` | `Chunk19Header` | `0x10054500` (+0x4 at 0x1005457B, 0x1005458D, 0x10054590, 0x10054595); `0x100547A0` (+0x4 at 0x10054800, 0x10054803, 0x10054823, 0x10054826); `0x10071E00` (+0x4 at 0x10071E08) |
| `header_extension` | `Chunk19Header` | `0x100722C0` (+0x8 at 0x10072367) |
| `time` | `Chunk19Keyframe` | offset 0: not matched (every plain register read would match) |
| `value` | `Chunk19Keyframe` | `0x10054500` (+0x4 at 0x1005457B, 0x1005458D, 0x10054590, 0x10054595); `0x100547A0` (+0x4 at 0x10054800, 0x10054803, 0x10054823, 0x10054826); `0x10071E00` (+0x4 at 0x10071E08) |

Readers decoded: `0x1003D160`, `0x10054480`, `0x10054490`, `0x10054500`, `0x100547A0`, `0x10071270`, `0x10071E00`, `0x10072290`, `0x100722C0`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Walk the resource container by each chunk's encoded length, including chunks of other types. For type `0x19`, read time/value pairs beginning at byte 16 and stop after the first time greater than or equal to `1.0`. Bytes between that terminal pair and the chunk extent are not read by the evaluators; do not interpret them as additional keyframes. The generated census reads the whole payload as consecutive 8-byte pairs, so its keyframe counts include those trailing bytes. No compression or encryption is applied by the verified copy/evaluation path.

For a requested position `x`, `0x10054500` first clamps ordered inputs to `[0,1]`, locates adjacent points `(t0,v0)` and `(t1,v1)`, and returns `v1` if the two times are equal. Otherwise it returns `v0 + (x-t0)/(t1-t0) * (v1-v0)`. `0x100547A0` uses the same search without that input clamp or equal-time special case. With `u=(x-t0)/(t1-t0)`, its blend weight is `2*u*u` below `0.5` and `1-2*(1-u)*(1-u)` otherwise, returning `(1-weight)*v0 + weight*v1`. Valid data and caller inputs must provide a usable right endpoint.

This C# example reads a real container such as `ROM/0/0.DAT` and prints its curves. It checks the file bounds and that each curve has a terminal pair.

```csharp
using System;
using System.Buffers.Binary;
using System.IO;

class DumpCurves {
    static uint U32(byte[] d, int p) =>
        BinaryPrimitives.ReadUInt32LittleEndian(d.AsSpan(p, 4));
    static float F32(byte[] d, int p) =>
        BitConverter.Int32BitsToSingle(unchecked((int)U32(d, p)));
    static void Main(string[] args) {
        byte[] d = File.ReadAllBytes(args[0]);
        for (int at = 0; at < d.Length;) {
            if (d.Length - at < 16) throw new InvalidDataException();
            uint word = U32(d, at + 4);
            int size = (int)((word >> 7) & 0x7FFFF) * 16;
            if (size < 16 || size > d.Length - at)
                throw new InvalidDataException();
            int end = at + size;
            if ((word & 127) == 0x19) {
                Console.WriteLine($"curve {U32(d, at):X8} at {at}");
                bool terminal = false;
                for (int p = at + 16; end - p >= 8; p += 8) {
                    float t = F32(d, p), v = F32(d, p + 4);
                    Console.WriteLine($"  {t:R}: {v:R}");
                    if (t >= 1) { terminal = true; break; }
                }
                if (!terminal) throw new InvalidDataException();
            }
            at = end;
        }
    }
}
```

## Readers

<!-- xidats:generated:begin readers -->
- `0x10071270`
- `0x10071E00`
- `0x10072290`
- `0x100722C0`
- `0x1003D160`
- `0x10054500`
- `0x100547A0`
- `0x10054480`
- `0x10054490`
<!-- xidats:generated:end readers -->

- `0x10071270`: selects type `0x19` and invokes its chunk-copy callback.
- `0x10071E00`: copies the declared chunk extent, including the header, to resource offset `0x20`.
- `0x10072290` and `0x100722C0`: search loaded resources by type and four-byte identifier.
- `0x1003D160`: retrieves a type-`0x19` curve for camera interpolation and selects an evaluator.
- `0x10054500`: evaluates the time/value pairs with linear interpolation.
- `0x100547A0`: evaluates the same pairs with quadratic easing.
- `0x10054480` and `0x10054490`: empty callbacks; neither decodes the payload.


## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 | unknown |
| 27 | `ROM/0/27.DAT` | 4960 | unknown |
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 359 | `ROM/1/48.DAT` | 829456 | unknown |
| 360 | `ROM/1/49.DAT` | 739072 | unknown |
| 361 | `ROM/1/50.DAT` | 933280 | unknown |
| 362 | `ROM/1/51.DAT` | 1402336 | unknown |
| 363 | `ROM/1/52.DAT` | 730304 | unknown |
| 364 | `ROM/1/53.DAT` | 1390288 | unknown |
| 365 | `ROM/1/54.DAT` | 1384576 | unknown |
| 366 | `ROM/1/55.DAT` | 1375664 | unknown |
| 367 | `ROM/1/56.DAT` | 908432 | unknown |
| 368 | `ROM/1/57.DAT` | 1140640 | unknown |
| 369 | `ROM/1/58.DAT` | 1097312 | unknown |
| 371 | `ROM/1/60.DAT` | 883072 | unknown |
| 372 | `ROM/0/40.DAT` | 1299696 | unknown |
| 373 | `ROM/0/40.DAT` | 1299696 | unknown |
| 374 | `ROM/1/61.DAT` | 1561040 | unknown |
| 375 | `ROM/1/62.DAT` | 1417504 | unknown |
| 376 | `ROM/1/63.DAT` | 1347328 | unknown |
| 377 | `ROM/1/64.DAT` | 1398800 | unknown |
| 378 | `ROM/1/65.DAT` | 1319632 | unknown |
| 379 | `ROM/1/66.DAT` | 1298640 | unknown |
| 380 | `ROM/1/67.DAT` | 1313712 | unknown |
| 381 | `ROM/1/68.DAT` | 1450608 | unknown |
| 382 | `ROM/1/69.DAT` | 1451728 | unknown |
| 383 | `ROM/1/70.DAT` | 1506016 | unknown |
| 384 | `ROM/1/71.DAT` | 1386160 | unknown |
| 385 | `ROM/1/72.DAT` | 1239360 | unknown |
| 386 | `ROM/1/73.DAT` | 1290592 | unknown |
| 387 | `ROM/1/74.DAT` | 1256944 | unknown |
| 388 | `ROM/1/23.DAT` | 1002272 | unknown |
| 389 | `ROM/1/45.DAT` | 696896 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 392 | `ROM9/0/2.DAT` | 2091648 | unknown |
| 393 | `ROM/1/75.DAT` | 1073024 | unknown |
| 394 | `ROM/1/76.DAT` | 1400928 | unknown |
| 395 | `ROM/1/77.DAT` | 1242144 | unknown |
| 396 | `ROM/1/78.DAT` | 796880 | unknown |
| 397 | `ROM/1/79.DAT` | 803696 | unknown |
| 398 | `ROM/1/80.DAT` | 796608 | unknown |
| 399 | `ROM/1/81.DAT` | 1142944 | unknown |
| 400 | `ROM/1/82.DAT` | 1263024 | unknown |
| 401 | `ROM/1/83.DAT` | 1395712 | unknown |
| 402 | `ROM/1/84.DAT` | 1133792 | unknown |
| 403 | `ROM/1/85.DAT` | 649328 | unknown |
| 404 | `ROM/1/86.DAT` | 703296 | unknown |

10705 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._

<!-- xidats:checked 6006b6025caeb0430ce0e783c75bc51deaeb4f519e94ff95192ab000bb375d66 -->
