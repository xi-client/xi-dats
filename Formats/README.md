# Formats

Every kind of data found in the DAT files, by subject. Pages named `Chunk_XX` describe one chunk type inside a [resource container](../Basics/ResourceContainer.md).

## Models and motion

| Page | What it holds |
|---|---|
| [Skinned mesh (chunk type 0x2A)](Chunk_2A.md) | This chunk holds a model part: its triangles, texture names, material settings, and vertices bound to skeleton bones. |
| [Skeleton and model points (chunk type 0x29)](Chunk_29.md) | This chunk defines a model’s bones, their resting transforms, attachment points, and bounds. |
| [Skeletal motion (chunk type 0x2B)](Chunk_2B.md) | This chunk moves a [skeleton](Chunk_29.md) by giving selected bones rotations, translations, and scales. |
| [Character appearance attributes (chunk type 0x45)](Chunk_45.md) | This chunk supplies model settings for footsteps, weapon motions, attachments, and size. |
| [Radial actor blur (chunk type 0x5E)](Chunk_5E.md) | This chunk gives an actor a radial blur: several shifted copies spread around its rendered image. |

## Zones

| Page | What it holds |
|---|---|
| [Zone resource files](ZoneData.md) | A zone resource file supplies scenery models, their placements, terrain collision, textures, weather, and interaction regions. |
| [Zone layout and terrain collision (chunk type 0x1C)](Chunk_1C.md) | This chunk places [scenery models](Chunk_2E.md) and supplies the terrain collision used for movement and ground tests. |
| [Zone scenery models (chunk type 0x2E)](Chunk_2E.md) | This chunk holds a named scenery model: bounds, texture names, vertices, and triangle indices. |
| [Weather and lighting (chunk type 0x2F)](Chunk_2F.md) | This chunk controls character light, scenery light, fog, draw distance, and the sky gradient. |
| [Zone boxes and interaction regions (chunk type 0x36)](Chunk_36.md) | This chunk places solid boxes and invisible regions in a [zone](ZoneData.md). |

## Textures, images and menus

| Page | What it holds |
|---|---|
| [Textures (chunk type 0x20)](Chunk_20.md) | This chunk supplies named images for models, effects, menus, and fonts. |
| [Bitmap images (chunk type 0x1B)](Chunk_1B.md) | This chunk stores a named bitmap image with its palette. |
| [Height maps (chunk type 0x5D)](Chunk_5D.md) | This chunk stores a byte height grid used to make a normal-map texture for surface lighting. |
| [Image sets (chunk type 0x31)](Chunk_31.md) | An image set names an indexed collection of menu shapes, including font glyphs, frames, icons, and color swatches. |
| [Menu forms (chunk type 0x30)](Chunk_30.md) | This chunk defines a menu window: its frame, selectable buttons, cursor offsets, and links to images and help text. |
| [PNG images](PngImages.md) | These files contain ordinary PNG images, with no DAT-specific header. |

## Effects

| Page | What it holds |
|---|---|
| [Effect generators and particle operations (chunk type 0x05)](Chunk_05.md) | A generator creates and updates effect elements: particles, animated meshes, rings, lights, sounds and lens flares. |
| [Effect geometry (chunk type 0x1F)](Chunk_1F.md) | This chunk holds triangles for model effects, including distorted and specular effects. |
| [Textured effect animation (chunk type 0x21)](Chunk_21.md) | This chunk holds textured triangles for effects, including animated flat shapes, lightmap effects, and lens flares. |
| [Scalar keyframe curves (chunk type 0x19)](Chunk_19.md) | This chunk holds a scalar curve: a sequence of keyframes, each giving a value at a particular time. |
| [Morph-target mesh (chunk type 0x25)](Chunk_25.md) | This chunk holds a mesh that changes shape by blending several target shapes. |

## Timelines, cameras and sound

| Page | What it holds |
|---|---|
| [Effect timelines and commands (chunk type 0x07)](Chunk_07.md) | This chunk is a timed command list for effects, actor motion, cameras, sound, weather, and scene changes. |
| [Camera keys and paths (chunk type 0x06)](Chunk_06.md) | This chunk holds camera eye positions, look-at targets, lens values, and roll. |
| [Vector control points (chunk type 0x3E)](Chunk_3E.md) | This chunk holds positions for effects, particle tracks, and actor paths. |
| [Sound effect references (chunk type 0x3D)](Chunk_3D.md) | This chunk selects a sound effect by number. |
| [Background music (BGW)](Bgw.md) | These files hold the music for zones, battles and events. |
| [Sound effects (SPW)](Spw.md) | These files hold the sound effects that the game plays by number. |
| [Afterimage edge motion (chunk type 0x54)](Chunk_54.md) | This chunk holds the two moving edges of an afterimage trail, such as a weapon streak. |

## Spells, abilities and other data tables

| Page | What it holds |
|---|---|
| [Menu tables](MenuTable.md) | These four resource containers hold spell and ability settings, augment tables, and menu text. |
| [Spell records (chunk type 0x49)](Chunk_49.md) | Spell records drive the magic menu, MP checks, cast bars, recast timers, icons, and targeting. |
| [Ability parameters and names (chunk type 0x53)](Chunk_53.md) | The main table supplies ability icons, costs, recast groups, and targeting rules. |
| [Augment, Monstrosity, and skill tables (chunk type 0x04)](Chunk_04.md) | These three tables supply item augment help, the Monstrosity species menu, and skill scaling for spell targeting. |
| [Ambient sound paths (chunk type 0x4A)](Chunk_4A.md) | These paths place ambient sounds along lines in a zone, such as a river or shoreline. |
| [Quest text (chunk type 0x4D)](Chunk_4D.md) | These tables hold quest titles, descriptions, and notes. |
| [Mission text (chunk type 0x4F)](Chunk_4F.md) | These tables hold mission titles, descriptions, and notes. |
| [Event-item menu strings (chunk type 0x51)](Chunk_51.md) | The event-item menu resolves this table by its localized name during menu setup. |
| [Furniture properties (chunk type 0x59)](Chunk_59.md) | This table describes Mog House furnishings: their models, footprints, height, and placement rules. |
| [Plant model table (chunk type 0x5B)](Chunk_5B.md) | This table selects the model shown for a growing Mog House plant. |
| [Merit definitions and category limits](MeritTable.md) | The merit menu uses these two tables to list upgrades and limit their ranks. |

## Items and status effects

| Page | What it holds |
|---|---|
| [Item and item-menu records](ItemInfo.md) | These files hold item names, descriptions, equipment rules and icons shown by inventory and shop menus. |
| [Status descriptions and icons](StatusInfo.md) | Status records supply the help text and icons for beneficial and harmful effects. |

## Text

| Page | What it holds |
|---|---|
| [Dialog and message text](Dialog.md) | These files hold message templates: NPC dialogue, event choices, battle messages, names and system notices. |
| [Typed message tables (DMsg)](DMsg.md) | These tables hold menu labels, names, help, and quest or mission descriptions. |
| [Indexed strings and message templates (XiString)](XiString.md) | These files hold names, menu text, connection messages, and message templates. |
| [Fixed-size title strings](StringTable.md) | These tables pair title numbers with short text labels. |
| [Entity names](EntityNames.md) | These files supply names for a zone's monsters, NPCs, and named script actors. |
| [Chat phrase dictionaries](PhraseDictionary.md) | These dictionaries hold categories and phrases for chat completion and auto-translate text. |
| [Random character names](RandomNames.md) | These lists supply words for random names during character creation. |
| [Command help index and text](CommandHelp.md) | These paired files hold command identifiers and their help text. |
| [Help Desk browser text](HelpDesk.md) | This script builds the Help Desk’s question pages, choices, input fields, and links. |

## Events

| Page | What it holds |
|---|---|
| [Event scripts](ZoneEvents.md) | These files control conversations, cutscenes, actor movement, menus, and other zone events. |

## Avatars

| Page | What it holds |
|---|---|
| [Avatar preview models (DMB and DMP)](AvatarModel.md) | These paired files hold the body and head models used by the character preview. |
| [Avatar motion](AvatarMotion.md) | These files animate bodies, heads, and cameras in character previews. |
| [Avatar sound and vibration triggers](AvatarTriggers.md) | These files time sounds and controller vibration against character-preview animation frames. |

## Container structure and leftovers

| Page | What it holds |
|---|---|
| [Group end (chunk type 0x00)](Chunk_00.md) | This record closes a group of resources inside a [resource container](../Basics/ResourceContainer.md). |
| [Resource group (chunk type 0x01)](Chunk_01.md) | This record opens a named group inside a [resource container](../Basics/ResourceContainer.md). |
| [One-off and placeholder files](SmallFiles.md) | These files hold small menu tables, weather patterns, staff credits, text configuration, and placeholders. |
