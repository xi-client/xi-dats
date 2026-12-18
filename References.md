# Community references

Public projects that document or parse Final Fantasy XI DAT files, collected so a reader can compare a page with what
the community already knows. Each entry gives the license stated in the project's own repository. A project marked
"none stated" can be cited for facts (ids, offsets, sizes) but its code and text must not be copied. Copyleft
projects (GPL, AGPL, LGPL) can be cited and summarised; copying their code or text would bring in their terms.

Pages name the projects they actually used in their own **Sources** section. This list only says where to look.
Surveyed on 2026-12-18.

## Formats and parsers

| Project | License | What it covers |
|---|---|---|
| [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno | AGPL-3.0 | Reads and writes the menu table (every section), DMsg, XISTRING, string tables, dialog, entity names, events, item info, status info, merit tables, auto-translate and zone data; file-id map and enums. |
| [xi-tinkerer-py](https://github.com/sruon/xi-tinkerer-py) by sruon | none stated | Python bindings for xi-tinkerer's parsers. |
| [POLUtils](https://github.com/Windower/POLUtils) (Windower) | Apache-2.0 | VTABLE/FTABLE lookup, DMsg, XISTRING, dialog tables, item data, status info, older spell and ability readers, menu text sections, images, BGW/SPW audio. |
| [ResourceExtractor](https://github.com/Windower/ResourceExtractor) (Windower) | none stated | Chunk walker; spell (`mgc_`) and ability (`comm`) fields; items, DMsg, dialog, auto-translate, weather tables, maps; DAT path list. |
| [Resources](https://github.com/Windower/Resources) (Windower) | BSD-3-Clause | Generated tables from ResourceExtractor; shows the field names tools use. |
| [retail-resources](https://github.com/ffxi-dev/retail-resources) (ffxi-dev) | none stated | Versioned dumps per retail client (items, spells, abilities, key items, quests, missions, events, zones) with the DAT paths each dump reads. |
| [FFXIDat](https://github.com/XiyanFlowC/FFXIDat) by XiyanFlowC | core and docs Unlicense; FFXIDatEG and FFXITrans MIT; FFXIDatAdv and FFXITransAdv AGPL-3.0 | Text DATs, item and status data, the generic `menu` block container and UI images; `defs.csv` labels DAT paths (adapted from XiEvents). |
| [ShiningFantasia](https://github.com/clanofartisans/ShiningFantasia) | GPL-3.0 | Chunk type list (0 to 95), chunk walker, `mgc_`/`comm` decoding, items, DMsg, XISTRING, images, merits, entity lists. |
| [Ashita v4](https://github.com/AshitaXI/Ashita-v4beta) (AshitaXI) | GPL-3.0; SDK headers LGPL-3.0 | In-memory spell, ability, item and status-icon structures and the resource manager's file lookup. |
| [xi-tools](https://github.com/vekien/xi-tools) by vekien | GPL-3.0 | Notes and tools per DAT, including the data menu (`ROM/118/114`) and mission/quest text (`ROM/118/115`). |
| [kuluu-ffxi](https://github.com/jondwillis/kuluu-ffxi) by jondwillis | GPL-3.0 | Rust client rebuild with a DAT crate: chunks, VTABLE/FTABLE, spell list, DMsg, items, key items, NPC names, zone meshes, skeletons, textures, weather, events. |
| [XiEvents](https://github.com/atom0s/XiEvents) by atom0s | AGPL-3.0 | Event DAT ids per zone, event DAT structure, event VM and its instructions. Its PS2 field names come from a PS2 *beta* disc; see CONTRIBUTING before using them. |
| [XiPackets](https://github.com/atom0s/XiPackets) by atom0s | AGPL-3.0 | Network packets; shows which ids (spells, abilities, key items, event numbers) the server sends. |
| [dat](https://github.com/zach2good/dat) by zach2good | AGPL-3.0 | Inspector for event, entity, dialog and map DATs. |
| [galkareeve/ffxi](https://github.com/galkareeve/ffxi) | none stated | Chunk header bit fields, zone meshes, images, bones and animation. |
| [FFXI_MapViewer](https://github.com/adamharmstrong/FFXI_MapViewer) | none stated | Copy of galkareeve's map viewer. |
| [pc-finalfantasy11-doc](https://github.com/vs-sr-dev/pc-finalfantasy11-doc) | none stated | Measurements of an install: how the VTABLE/FTABLE pairs share one id space; chunk statistics. |

## Zones, models and audio

| Project | License | What it covers |
|---|---|---|
| [FFXI-NavMesh-Builder](https://github.com/LandSandBoat/FFXI-NavMesh-Builder) (LandSandBoat) and [FFxi-Navmesh-Builder](https://github.com/Xenonsmurf/FFxi-Navmesh-Builder) (Xenonsmurf) | GPL-3.0 | Zone collision meshes. |
| [FFXI-DATS](https://github.com/Xenonsmurf/FFXI-DATS) by Xenonsmurf | GPL-3.0 | JSON dumps of dialog, entities, event data and zone object info. |
| [ffxi_modder](https://github.com/cowrevenge/ffxi_modder) by cowrevenge | GPL-3.0 | Reads and writes skinned-mesh DATs. |
| [ffxi_dat_blender](https://github.com/Moop-HorizonXI/ffxi_dat_blender) | none stated | Blender import and export of model meshes. |
| [xi-model-viewer](https://github.com/vekien/xi-model-viewer), [xi-zone-editor](https://github.com/vekien/xi-zone-editor) by vekien | GPL-3.0 | Model and zone viewers. |
| [FFXI-MusicPlayer](https://github.com/Colbydude/FFXI-MusicPlayer) by Colbydude | MIT (includes Apache-2.0 POLUtils code) | BGW music decoding. |
| [ffxiSoundConvert](https://github.com/Masin-M/ffxiSoundConvert) | none stated | SPW/BGW to OGG. |

## Items, text and tools built on the DATs

| Project | License | What it covers |
|---|---|---|
| [FFXI-Item-Viewer](https://github.com/Omnione/FFXI-Item-Viewer) by Omnione | MIT | Item DAT viewer and editor. |
| [FFXI_Item_Icon_Injection](https://github.com/twothreeforme/FFXI_Item_Icon_Injection) | none stated | Item icon replacement. |
| [ffxi-dat-extractor](https://github.com/sarthax/ffxi-dat-extractor) | Apache-2.0 | Dialog tables and text encoding (port of POLUtils code). |
| [FFXICustomDats](https://github.com/Hokuten85/FFXICustomDats) by Hokuten85 | none stated | Builds item and spell DATs from server data through xi-tinkerer. |
| [DatFFXITool-Ruby_OLD](https://github.com/JulianoW/DatFFXITool-Ruby_OLD) | GPL-3.0 | Items, strings, graphics and text encryption in Ruby. |
| [xidata](https://github.com/Flam9/xidata) | none stated | Batch export scripts and NPC, armor and zone DAT lists. |
| [XIDivert](https://github.com/sruon/XIDivert) by sruon | MIT | Adds DATs through VTABLE/FTABLE; explains the +1000 index shift of event and dialog files. |
| [XIPivot](https://github.com/HealsCodes/XIPivot) by HealsCodes | BSD-3-Clause | Runtime ROM overlay; how file ids map to paths. |
| [UpdateExtractor](https://github.com/LandSandBoat/UpdateExtractor) (LandSandBoat) | MIT | Uses POLUtils output to update server text ids, titles, statuses and key items. |
| [LandSandBoat](https://github.com/LandSandBoat/server) | GPL-3.0 | Server. Its SQL (`spell_list`, `abilities`, `npc_list`) mirrors the spell and ability tables and names NPC ids per zone and overlay. |
| [ffxi-resources](https://github.com/Maru0137/ffxi-resources) | MIT | Post-processing of Windower resources. |
| [awesome-ffxi-mods](https://github.com/ffxi-mods/awesome-ffxi-mods) | CC0-1.0 | Link list of DAT packs and tools. |

## Not found publicly

These are cited by other projects but no public repository was found: a Kotlin project called "xim" (cited by
kuluu-ffxi), CatsEyeXI's `cexidats`/`cexislots` (cited by xi-tools), and a Noesis plugin for FFXI.
