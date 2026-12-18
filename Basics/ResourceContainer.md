# `ResourceContainer`

<!-- xidats:generated:begin info -->
Most DATs are a chain of chunks that covers the file exactly. Each chunk starts with a 16-byte header:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | `name[4]` |
| 4 | 4 | `v` (u32 little endian) |
| 8 | 8 | chunk-specific |

- type = `v & 0x7F`
- length = `((v >> 7) & 0x7FFFF) * 16` bytes, including the 16-byte header

82518 files in the catalogue parse as such a chain.

Chunk types `0x00`, `0x01` occur in every one of these 82518 files (measured; meaning not yet confirmed).
<!-- xidats:generated:end info -->

## Description

The chunks of a file are not a flat list but a nested tree. The facts below come from ffximain's zone and texture notes for the September client.

- **Walk.** The parser (`0x10073430`) creates one resource node per 16-byte chunk header, choosing the node's class from the type in the low seven bits (`0x10071270`), and links each node as a child of the scope that is currently open. It keeps those open scopes on a stack of its own. Nodes of type `0x01` are roots: the file loader keeps them in a list and searches it when a file ID is requested again. The walk ends only when it reaches the closing chunk of the root scope; it has no other bound, either on the buffer length or on the nesting depth.
- **Decode order.** After the walk, the root's children are decoded in three passes. Pass 1 decodes types `0x58`, `0x3D`, `0x20`, `0x5D`, `0x1B` and `0x18`; pass 2 adds the zone mesh type `0x2E`; pass 3 decodes everything not yet decoded, which includes the zone layout type `0x1C`. Decoding is the node class's own registration slot, so textures (types `0x20`, `0x1B`, `0x5D`) are registered before the meshes and layouts that name them.
- **Parent and grandparent.** Code can look up a chunk's ancestors. For example, a texture is marked as a system effect texture when its parent resource's four-character tag is `effe` and its grandparent's is `syst`.

Which chunk type closes a scope is not stated in those notes. ffximain's type registry names type `0x00` `Terminate` (see [MenuTable](../Formats/MenuTable.md#section-header)), so type `0x00` is probably the closing chunk; this has not been checked against the parser.

## Chunk types

<!-- xidats:generated:begin chunks -->
| Chunk type | Files containing it | Page |
|---|---|---|
| `0x00` | 82518 | [Chunk_00](../Formats/Chunk_00.md) |
| `0x01` | 82518 | [Chunk_01](../Formats/Chunk_01.md) |
| `0x04` | 1 | [Chunk_04](../Formats/Chunk_04.md) |
| `0x05` | 12032 | [Chunk_05](../Formats/Chunk_05.md) |
| `0x06` | 1357 | [Chunk_06](../Formats/Chunk_06.md) |
| `0x07` | 36428 | [Chunk_07](../Formats/Chunk_07.md) |
| `0x19` | 10755 | [Chunk_19](../Formats/Chunk_19.md) |
| `0x1B` | 4 | [Chunk_1B](../Formats/Chunk_1B.md) |
| `0x1C` | 355 | [Chunk_1C](../Formats/Chunk_1C.md) |
| `0x1F` | 10047 | [Chunk_1F](../Formats/Chunk_1F.md) |
| `0x20` | 49131 | [Chunk_20](../Formats/Chunk_20.md) |
| `0x21` | 4425 | [Chunk_21](../Formats/Chunk_21.md) |
| `0x25` | 302 | [Chunk_25](../Formats/Chunk_25.md) |
| `0x29` | 3139 | [Chunk_29](../Formats/Chunk_29.md) |
| `0x2A` | 49779 | [Chunk_2A](../Formats/Chunk_2A.md) |
| `0x2B` | 25476 | [Chunk_2B](../Formats/Chunk_2B.md) |
| `0x2E` | 1032 | [Chunk_2E](../Formats/Chunk_2E.md) |
| `0x2F` | 298 | [Chunk_2F](../Formats/Chunk_2F.md) |
| `0x30` | 20 | [Chunk_30](../Formats/Chunk_30.md) |
| `0x31` | 2159 | [Chunk_31](../Formats/Chunk_31.md) |
| `0x36` | 22 | [Chunk_36](../Formats/Chunk_36.md) |
| `0x3D` | 37224 | [Chunk_3D](../Formats/Chunk_3D.md) |
| `0x3E` | 270 | [Chunk_3E](../Formats/Chunk_3E.md) |
| `0x45` | 33959 | [Chunk_45](../Formats/Chunk_45.md) |
| `0x49` | 2 | [Chunk_49](../Formats/Chunk_49.md) |
| `0x4A` | 4 | [Chunk_4A](../Formats/Chunk_4A.md) |
| `0x4D` | 2 | [Chunk_4D](../Formats/Chunk_4D.md) |
| `0x4F` | 2 | [Chunk_4F](../Formats/Chunk_4F.md) |
| `0x51` | 2 | [Chunk_51](../Formats/Chunk_51.md) |
| `0x53` | 2 | [Chunk_53](../Formats/Chunk_53.md) |
| `0x54` | 1526 | [Chunk_54](../Formats/Chunk_54.md) |
| `0x59` | 1 | [Chunk_59](../Formats/Chunk_59.md) |
| `0x5B` | 1 | [Chunk_5B](../Formats/Chunk_5B.md) |
| `0x5D` | 287 | [Chunk_5D](../Formats/Chunk_5D.md) |
| `0x5E` | 68 | [Chunk_5E](../Formats/Chunk_5E.md) |
<!-- xidats:generated:end chunks -->

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/world.md` (chunk walk, scope stack and decode passes) and `docs/systems/textures.md` (the `effe`/`syst` ancestor test).

---

_This data is current as of the September 2026 retail client (image 471011C8)._
