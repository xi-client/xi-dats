# Actor resource files

Race, appearance, and motion indexes select the DAT files that make an actor's model and animations.
These are lookup tables built into the client, rather than a separate DAT format.
The result is a file ID. [File tables](../Basics/FileSystem.md) turn that ID into a DAT path.
Model data uses [skinned meshes](../Formats/Chunk_2A.md); animations use [motion records](../Formats/Chunk_2B.md).

## Indexes

A race index selects an actor body. An appearance slot selects a model part.
A motion index selects an animation within the chosen kind of movement.
Appearance model numbers are separate from inventory item IDs.

| Race index | Body |
|---|---|
| 0 | Uses the same skeleton and equipment tables as 1 |
| 1 | Hume male |
| 2 | Hume female |
| 3 | Elvaan male |
| 4 | Elvaan female |
| 5 | Tarutaru male |
| 6 | Tarutaru female |
| 7 | Mithra |
| 8 | Galka |
| 9..28 | No equipment table; the skeleton table contains the race-1 file ID |
| 29..31 | Additional actor bodies; names Unknown |
| 32..36 | Chocobo bodies |

The motion tables below use race indexes 0..8.
The battle and emote readers replace race indexes of 9 or more with 1.
The technique reader skips those races.

## Skeleton files

The skeleton table has 37 entries. Race indexes 0, 1, and 9..28 all select file ID 7072.

| Race index | Skeleton file ID |
|---|---|
| 2 | 10248 |
| 3 | 13424 |
| 4 | 16600 |
| 5 | 19776 |
| 6 | 19776 |
| 7 | 23176 |
| 8 | 26352 |
| 29 | 30696 |
| 30 | 29912 |
| 31 | 30304 |
| 32 | 55295 |
| 33 | 55329 |
| 34 | 55363 |
| 35 | 55397 |
| 36 | 55431 |

## Equipment files

The high four bits of an appearance word select the slot. The low twelve bits give its model index.
During the nine-slot setup, the slot being loaded supplies the high four bits if they disagree.

| Slot | Model part |
|---|---|
| 0 | Going by the values, face and hair |
| 1 | Head equipment |
| 2 | Body equipment |
| 3 | Hand equipment |
| 4 | Leg equipment |
| 5 | Foot equipment |
| 6 | Main-hand equipment |
| 7 | Off-hand equipment |
| 8 | Ranged equipment |

Each race has nine slots. Each slot has six ordered runs.
A run stores a 32-bit base and a 32-bit count.
Counts assign consecutive model indexes to runs, starting at model 0.
A zero count gives an empty run. A slot whose first base is zero is skipped.
Within a selected run, subtract all earlier counts from the model index, then add that run's base.

The table below gives each nonempty run as `model:file / count`.
Here, `model` is a reference model index and `file` is its file ID.
For another model in that run, use `file ID = file + requested model - model`.
Counts still start immediately after the preceding run, even when the reference model skips an unassigned first entry.
A dash means count 0. A dagger marks a run whose first model has no assigned file; its reference is the next model.
Some later model indexes also have no assigned file. Resolve the result through the file tables before opening it.
Race 0 shares the entire race-1 record.

| Race | Slot | Run 0 | Run 1 | Run 2 | Run 3 | Run 4 | Run 5 |
|---|---|---|---|---|---|---|---|
| 1 | 0 | `0:7080 / 32` | — | — | — | — | — |
| 1 | 1 | `0:7112 / 256` | `256:63323 / 48` | `304:63371 / 16` | `320:71247 / 256` | `576:98787 / 32` | `609:102962 / 64` † |
| 1 | 2 | `0:7368 / 256` | `256:63387 / 48` | `304:63435 / 16` | `320:71503 / 256` | `576:98819 / 32` | `609:103026 / 64` † |
| 1 | 3 | `0:7624 / 256` | `256:63451 / 48` | `304:63499 / 16` | `320:71759 / 256` | `576:98851 / 32` | `609:103090 / 64` † |
| 1 | 4 | `0:7880 / 256` | `256:63515 / 48` | `304:63563 / 16` | `320:72015 / 256` | `576:98883 / 32` | `609:103154 / 64` † |
| 1 | 5 | `0:8136 / 256` | `256:63579 / 48` | `304:63627 / 16` | `320:72271 / 256` | `576:98915 / 32` | `609:103218 / 64` † |
| 1 | 6 | `0:8392 / 512` | `512:63643 / 128` | — | `640:72527 / 256` | `896:107301 / 300` | `1196:0 / 64` |
| 1 | 7 | `0:41199 / 512` | `512:66459 / 128` | — | `640:81999 / 256` | `896:105201 / 300` | `1196:0 / 64` |
| 1 | 8 | `0:9416 / 256` | — | — | — | — | — |
| 2 | 0 | `0:10256 / 32` | — | — | — | — | — |
| 2 | 1 | `0:10288 / 256` | `256:63771 / 48` | `304:63819 / 16` | `320:72783 / 256` | `576:98947 / 32` | `609:103282 / 64` † |
| 2 | 2 | `0:10544 / 256` | `256:63835 / 48` | `304:63883 / 16` | `320:73039 / 256` | `576:98979 / 32` | `609:103346 / 64` † |
| 2 | 3 | `0:10800 / 256` | `256:63899 / 48` | `304:63947 / 16` | `320:73295 / 256` | `576:99011 / 32` | `609:103410 / 64` † |
| 2 | 4 | `0:11056 / 256` | `256:63963 / 48` | `304:64011 / 16` | `320:73551 / 256` | `576:99043 / 32` | `609:103474 / 64` † |
| 2 | 5 | `0:11312 / 256` | `256:64027 / 48` | `304:64075 / 16` | `320:73807 / 256` | `576:99075 / 32` | `609:103538 / 64` † |
| 2 | 6 | `0:11568 / 512` | `512:64091 / 128` | — | `640:74063 / 256` | `896:107601 / 300` | `1196:0 / 64` |
| 2 | 7 | `0:42479 / 512` | `512:66587 / 128` | — | `640:82255 / 256` | `896:105501 / 300` | `1196:0 / 64` |
| 2 | 8 | `0:12592 / 256` | — | — | — | — | — |
| 3 | 0 | `0:13432 / 32` | — | — | — | — | — |
| 3 | 1 | `0:13464 / 256` | `256:64219 / 48` | `304:64267 / 16` | `320:74319 / 256` | `576:99107 / 32` | `609:103602 / 64` † |
| 3 | 2 | `0:13720 / 256` | `256:64283 / 48` | `304:64331 / 16` | `320:74575 / 256` | `576:99139 / 32` | `609:103666 / 64` † |
| 3 | 3 | `0:13976 / 256` | `256:64347 / 48` | `304:64395 / 16` | `320:74831 / 256` | `576:99171 / 32` | `609:103730 / 64` † |
| 3 | 4 | `0:14232 / 256` | `256:64411 / 48` | `304:64459 / 16` | `320:75087 / 256` | `576:99203 / 32` | `609:103794 / 64` † |
| 3 | 5 | `0:14488 / 256` | `256:64475 / 48` | `304:64523 / 16` | `320:75343 / 256` | `576:99235 / 32` | `609:103858 / 64` † |
| 3 | 6 | `0:14744 / 512` | `512:64539 / 128` | — | `640:75599 / 256` | `896:107901 / 300` | `1196:0 / 64` |
| 3 | 7 | `0:43759 / 512` | `512:66715 / 128` | — | `640:82511 / 256` | `896:105801 / 300` | `1196:0 / 64` |
| 3 | 8 | `0:15768 / 256` | — | — | — | — | — |
| 4 | 0 | `0:16608 / 32` | — | — | — | — | — |
| 4 | 1 | `0:16640 / 256` | `256:64667 / 48` | `304:64715 / 16` | `320:75855 / 256` | `576:99267 / 32` | `609:103922 / 64` † |
| 4 | 2 | `0:16896 / 256` | `256:64731 / 48` | `304:64779 / 16` | `320:76111 / 256` | `576:99299 / 32` | `609:103986 / 64` † |
| 4 | 3 | `0:17152 / 256` | `256:64795 / 48` | `304:64843 / 16` | `320:76367 / 256` | `576:99331 / 32` | `609:104050 / 64` † |
| 4 | 4 | `0:17408 / 256` | `256:64859 / 48` | `304:64907 / 16` | `320:76623 / 256` | `576:99363 / 32` | `609:104114 / 64` † |
| 4 | 5 | `0:17664 / 256` | `256:64923 / 48` | `304:64971 / 16` | `320:76879 / 256` | `576:99395 / 32` | `609:104178 / 64` † |
| 4 | 6 | `0:17920 / 512` | `512:64987 / 128` | — | `640:77135 / 256` | `896:108201 / 300` | `1196:0 / 64` |
| 4 | 7 | `0:45039 / 512` | `512:66843 / 128` | — | `640:82767 / 256` | `896:106101 / 300` | `1196:0 / 64` |
| 4 | 8 | `0:18944 / 256` | — | — | — | — | — |
| 5 | 0 | `0:19784 / 32` | — | — | — | — | — |
| 5 | 1 | `0:19816 / 256` | `256:65115 / 48` | `304:65163 / 16` | `320:77391 / 256` | `576:99427 / 32` | `609:104242 / 64` † |
| 5 | 2 | `0:20072 / 256` | `256:65179 / 48` | `304:65227 / 16` | `320:77647 / 256` | `576:99459 / 32` | `609:104306 / 64` † |
| 5 | 3 | `0:20328 / 256` | `256:65243 / 48` | `304:65291 / 16` | `320:77903 / 256` | `576:99491 / 32` | `609:104370 / 64` † |
| 5 | 4 | `0:20584 / 256` | `256:65307 / 48` | `304:65355 / 16` | `320:78159 / 256` | `576:99523 / 32` | `609:104434 / 64` † |
| 5 | 5 | `0:20840 / 256` | `256:65371 / 48` | `304:65419 / 16` | `320:78415 / 256` | `576:99555 / 32` | `609:104498 / 64` † |
| 5 | 6 | `0:21096 / 512` | `512:65435 / 128` | — | `640:78671 / 256` | `896:108501 / 300` | `1196:0 / 64` |
| 5 | 7 | `0:46319 / 512` | `512:66971 / 128` | — | `640:83023 / 256` | `896:106401 / 300` | `1196:0 / 64` |
| 5 | 8 | `0:22120 / 256` | — | — | — | — | — |
| 6 | 0 | `0:22952 / 32` | — | — | — | — | — |
| 6 | 1 | `0:19816 / 256` | `256:65115 / 48` | `304:65171 / 16` | `320:77391 / 256` | `576:99443 / 32` | `609:104242 / 64` † |
| 6 | 2 | `0:20072 / 256` | `256:65179 / 48` | `304:65235 / 16` | `320:77647 / 256` | `576:99475 / 32` | `609:104306 / 64` † |
| 6 | 3 | `0:20328 / 256` | `256:65243 / 48` | `304:65299 / 16` | `320:77903 / 256` | `576:99507 / 32` | `609:104370 / 64` † |
| 6 | 4 | `0:20584 / 256` | `256:65307 / 48` | `304:65363 / 16` | `320:78159 / 256` | `576:99539 / 32` | `609:104434 / 64` † |
| 6 | 5 | `0:20840 / 256` | `256:65371 / 48` | `304:65427 / 16` | `320:78415 / 256` | `576:99571 / 32` | `609:104498 / 64` † |
| 6 | 6 | `0:21096 / 512` | `512:65435 / 128` | — | `640:78671 / 256` | `896:108501 / 300` | `1196:0 / 64` |
| 6 | 7 | `0:46319 / 512` | `512:66971 / 128` | — | `640:83023 / 256` | `896:106401 / 300` | `1196:0 / 64` |
| 6 | 8 | `0:22120 / 256` | — | — | — | — | — |
| 7 | 0 | `0:23184 / 32` | — | — | — | — | — |
| 7 | 1 | `0:23216 / 256` | `256:65563 / 48` | `304:65611 / 16` | `320:78927 / 256` | `576:99587 / 32` | `609:104562 / 64` † |
| 7 | 2 | `0:23472 / 256` | `256:65627 / 48` | `304:65675 / 16` | `320:79183 / 256` | `576:99619 / 32` | `609:104626 / 64` † |
| 7 | 3 | `0:23728 / 256` | `256:65691 / 48` | `304:65739 / 16` | `320:79439 / 256` | `576:99651 / 32` | `609:104690 / 64` † |
| 7 | 4 | `0:23984 / 256` | `256:65755 / 48` | `304:65803 / 16` | `320:79695 / 256` | `576:99683 / 32` | `609:104754 / 64` † |
| 7 | 5 | `0:24240 / 256` | `256:65819 / 48` | `304:65867 / 16` | `320:79951 / 256` | `576:99715 / 32` | `609:104818 / 64` † |
| 7 | 6 | `0:24496 / 512` | `512:65883 / 128` | — | `640:80207 / 256` | `896:108801 / 300` | `1196:0 / 64` |
| 7 | 7 | `0:47599 / 512` | `512:67099 / 128` | — | `640:83279 / 256` | `896:106701 / 300` | `1196:0 / 64` |
| 7 | 8 | `0:25520 / 256` | — | — | — | — | — |
| 8 | 0 | `0:26360 / 32` | — | — | — | — | — |
| 8 | 1 | `0:26392 / 256` | `256:66011 / 48` | `304:66059 / 16` | `320:80463 / 256` | `576:99747 / 32` | `609:104882 / 64` † |
| 8 | 2 | `0:26648 / 256` | `256:66075 / 48` | `304:66123 / 16` | `320:80719 / 256` | `576:99779 / 32` | `609:104946 / 64` † |
| 8 | 3 | `0:26904 / 256` | `256:66139 / 48` | `304:66187 / 16` | `320:80975 / 256` | `576:99811 / 32` | `609:105010 / 64` † |
| 8 | 4 | `0:27160 / 256` | `256:66203 / 48` | `304:66251 / 16` | `320:81231 / 256` | `576:99843 / 32` | `609:105074 / 64` † |
| 8 | 5 | `0:27416 / 256` | `256:66267 / 48` | `304:66315 / 16` | `320:81487 / 256` | `576:99875 / 32` | `609:105138 / 64` † |
| 8 | 6 | `0:27672 / 512` | `512:66331 / 128` | — | `640:81743 / 256` | `896:109101 / 300` | `1196:0 / 64` |
| 8 | 7 | `0:48879 / 512` | `512:67227 / 128` | — | `640:83535 / 256` | `896:107001 / 300` | `1196:0 / 64` |
| 8 | 8 | `0:28696 / 256` | — | — | — | — | — |
| 29 | 0 | `0:30376 / 64` | — | — | — | — | — |
| 29 | 1 | `0:30568 / 64` | — | — | — | — | — |
| 29 | 2 | `0:30312 / 64` | — | — | — | — | — |
| 29 | 3 | `0:30504 / 64` | — | — | — | — | — |
| 29 | 4 | `0:30632 / 64` | — | — | — | — | — |
| 29 | 5 | `0:30440 / 64` | — | — | — | — | — |
| 30 | 0 | `0:29592 / 64` | — | — | — | — | — |
| 30 | 1 | `0:29784 / 64` | — | — | — | — | — |
| 30 | 2 | `0:29528 / 64` | — | — | — | — | — |
| 30 | 3 | `0:29720 / 64` | — | — | — | — | — |
| 30 | 4 | `0:29848 / 64` | — | — | — | — | — |
| 30 | 5 | `0:29656 / 64` | — | — | — | — | — |
| 31 | 0 | `0:29984 / 64` | — | — | — | — | — |
| 31 | 1 | `0:30176 / 64` | — | — | — | — | — |
| 31 | 2 | `0:29920 / 64` | — | — | — | — | — |
| 31 | 3 | `0:30112 / 64` | — | — | — | — | — |
| 31 | 4 | `0:30240 / 64` | — | — | — | — | — |
| 31 | 5 | `0:30048 / 64` | — | — | — | — | — |
| 32 | 1 | `0:55313 / 8` | — | — | — | — | — |
| 32 | 2 | `0:55297 / 8` | — | — | — | — | — |
| 32 | 3 | `0:55321 / 4` | — | — | — | — | — |
| 32 | 4 | `0:55325 / 4` | — | — | — | — | — |
| 32 | 5 | `0:55305 / 8` | — | — | — | — | — |
| 33 | 1 | `0:55347 / 8` | — | — | — | — | — |
| 33 | 2 | `0:55331 / 8` | — | — | — | — | — |
| 33 | 3 | `0:55355 / 4` | — | — | — | — | — |
| 33 | 4 | `0:55359 / 4` | — | — | — | — | — |
| 33 | 5 | `0:55339 / 8` | — | — | — | — | — |
| 34 | 1 | `0:55381 / 8` | — | — | — | — | — |
| 34 | 2 | `0:55365 / 8` | — | — | — | — | — |
| 34 | 3 | `0:55389 / 4` | — | — | — | — | — |
| 34 | 4 | `0:55393 / 4` | — | — | — | — | — |
| 34 | 5 | `0:55373 / 8` | — | — | — | — | — |
| 35 | 1 | `0:55415 / 8` | — | — | — | — | — |
| 35 | 2 | `0:55399 / 8` | — | — | — | — | — |
| 35 | 3 | `0:55423 / 4` | — | — | — | — | — |
| 35 | 4 | `0:55427 / 4` | — | — | — | — | — |
| 35 | 5 | `0:55407 / 8` | — | — | — | — | — |
| 36 | 1 | `0:55449 / 8` | — | — | — | — | — |
| 36 | 2 | `0:55433 / 8` | — | — | — | — | — |
| 36 | 3 | `0:55457 / 4` | — | — | — | — | — |
| 36 | 4 | `0:55461 / 4` | — | — | — | — | — |
| 36 | 5 | `0:55441 / 8` | — | — | — | — | — |

Slots not listed have six empty runs.
For example, race 1, slot 1, model 256 selects run 1 and file ID 63323.
That ID resolves to `ROM/229/98.DAT`.

## Motion files

Each row gives the base for the main animation and two bases for matching waist variants.
Going by the values, the paired animation moves clothing with the body.
For battle motion, selector 0 uses Battle, selector 1 uses Main hand, and selector 2 uses Off hand.
Add the corresponding weapon-motion index to the base.
A negative weapon-motion index requests no file.
For the paired battle file, waist type 0 or 1 selects the first base; waist type 2 selects the second.

For Emote, add the pending emote-motion index.
Waist types 1 and 2 select the first and second paired bases; type 0 has no paired file.
For Action, add the requested action-resource index.
Waist type 1 selects the first paired base; any other positive waist type selects the second.

For techniques, kind 1 selects Chain 1 and kind 2 selects Chain 2.
Other kinds use Technique low for animation indexes below 256.
For indexes of 256 or more, use Technique high and subtract 256 before adding the base.
Add the animation index directly for Chain 1 and Chain 2.
Waist type 1 selects the first paired base; any other positive waist type selects the second.
No paired file is loaded when the waist type is zero.
The Chain 2 bases use 32-bit values. The other motion bases below use 16-bit values.

### Battle

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 9672 | 9800 | 9928 |
| 1 | 9672 | 9800 | 9928 |
| 2 | 12848 | 12976 | 13104 |
| 3 | 16024 | 16152 | 16280 |
| 4 | 19200 | 19328 | 19456 |
| 5 | 22376 | 22504 | 22632 |
| 6 | 22376 | 22504 | 22632 |
| 7 | 25776 | 25904 | 26032 |
| 8 | 28952 | 29080 | 29208 |

### Main hand

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 40815 | 40943 | 41071 |
| 1 | 40815 | 40943 | 41071 |
| 2 | 42095 | 42223 | 42351 |
| 3 | 43375 | 43503 | 43631 |
| 4 | 44655 | 44783 | 44911 |
| 5 | 45935 | 46063 | 46191 |
| 6 | 45935 | 46063 | 46191 |
| 7 | 47215 | 47343 | 47471 |
| 8 | 48495 | 48623 | 48751 |

### Off hand

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 40431 | 40559 | 40687 |
| 1 | 40431 | 40559 | 40687 |
| 2 | 41711 | 41839 | 41967 |
| 3 | 42991 | 43119 | 43247 |
| 4 | 44271 | 44399 | 44527 |
| 5 | 45551 | 45679 | 45807 |
| 6 | 45551 | 45679 | 45807 |
| 7 | 46831 | 46959 | 47087 |
| 8 | 48111 | 48239 | 48367 |

### Emote

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 10056 | 10120 | 10184 |
| 1 | 10056 | 10120 | 10184 |
| 2 | 13232 | 13296 | 13360 |
| 3 | 16408 | 16472 | 16536 |
| 4 | 19584 | 19648 | 19712 |
| 5 | 22760 | 22824 | 22888 |
| 6 | 22984 | 23048 | 23112 |
| 7 | 26160 | 26224 | 26288 |
| 8 | 29336 | 29400 | 29464 |

### Technique low

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 33227 | 33483 | 33739 |
| 1 | 33227 | 33483 | 33739 |
| 2 | 33995 | 34251 | 34507 |
| 3 | 34763 | 35019 | 35275 |
| 4 | 35531 | 35787 | 36043 |
| 5 | 36299 | 36555 | 36811 |
| 6 | 36299 | 36555 | 36811 |
| 7 | 37067 | 37323 | 37579 |
| 8 | 37835 | 38091 | 38347 |

### Technique high

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 61451 | 61467 | 61483 |
| 1 | 61451 | 61467 | 61483 |
| 2 | 61499 | 61515 | 61531 |
| 3 | 61547 | 61563 | 61579 |
| 4 | 61595 | 61611 | 61627 |
| 5 | 61643 | 61659 | 61675 |
| 6 | 61643 | 61659 | 61675 |
| 7 | 61691 | 61707 | 61723 |
| 8 | 61739 | 61755 | 61771 |

### Chain 1

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 58041 | 58169 | 58297 |
| 1 | 58041 | 58169 | 58297 |
| 2 | 58425 | 58553 | 58681 |
| 3 | 58809 | 58937 | 59065 |
| 4 | 59193 | 59321 | 59449 |
| 5 | 59577 | 59705 | 59833 |
| 6 | 59577 | 59705 | 59833 |
| 7 | 59961 | 60089 | 60217 |
| 8 | 60345 | 60473 | 60601 |

### Chain 2

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 88035 | 88547 | 89059 |
| 1 | 88035 | 88547 | 89059 |
| 2 | 89571 | 90083 | 90595 |
| 3 | 91107 | 91619 | 92131 |
| 4 | 92643 | 93155 | 93667 |
| 5 | 94179 | 94691 | 95203 |
| 6 | 94179 | 94691 | 95203 |
| 7 | 95715 | 96227 | 96739 |
| 8 | 97251 | 97763 | 98275 |

### Action

| Race | Main base | Paired base, first | Paired base, second |
|---|---|---|---|
| 0 | 38603 | 38635 | 38667 |
| 1 | 38603 | 38635 | 38667 |
| 2 | 38699 | 38731 | 38763 |
| 3 | 38795 | 38827 | 38859 |
| 4 | 38891 | 38923 | 38955 |
| 5 | 38987 | 39019 | 39051 |
| 6 | 38987 | 39019 | 39051 |
| 7 | 39083 | 39115 | 39147 |
| 8 | 39179 | 39211 | 39243 |

For example, race 1 and technique kind 0, animation index 256, select the Technique high base 61451.
The subtraction leaves index 0, so the resulting file ID is 61451, at `ROM/199/75.DAT`.

## Fishing rods

The rod uses its owner's race index. Add the rod subactor's status minus 5 to this base.

| Race | File-ID base |
|---|---|
| 0 | 39307 |
| 1 | 39307 |
| 2 | 39339 |
| 3 | 39371 |
| 4 | 39403 |
| 5 | 39435 |
| 6 | 39435 |
| 7 | 39467 |
| 8 | 39499 |

## Reading the equipment table

1. Select the race and appearance slot.
2. Take the low twelve bits of the appearance word as the model index.
3. Add the run counts until they include that model index.
4. Use the run's reference model and file to calculate the file ID.
5. Resolve that ID with FTABLE and VTABLE.

This example uses the first two runs for race 1, slot 1.

```python
def equipment_file(model, runs):
    start = 0
    for reference_model, reference_file, count in runs:
        if start <= model < start + count:
            return reference_file + model - reference_model
        start += count
    return None

runs = [(0, 7112, 256), (256, 63323, 48)]
assert equipment_file(256, runs) == 63323
```

## Not known yet

- Exact identities of the additional bodies at race indexes 29..31 and the chocobo variants at 32..36.
- Complete names and valid index ranges for motions chosen by server updates or event scripts.
