# xi-dats

How Final Fantasy XI (FFXI) stores its data: how the client finds each DAT file, how each format is laid out, and which client code reads it.

What you can find here:

  * [Basics](/Basics): how the DAT file system works (index tables, volumes, ID to path) and the resource container shared by most formats.
  * [Formats](/Formats): one page per file format or group of similar files. A finished page gives the layout, the fields, how to read the file, and any client functions known to read it. Many pages only list their files so far.
  * [Catalog](/Catalog): generated tables of every file that the client's index tables point to (ID, path, size, format, and any known way the client reaches it), plus a list of the files in the install's other data folders. "Seen loaded" is "no" for every file so far. That doesn't mean the client never loads them.
  * [Tables](/Tables): data decoded from DAT contents, such as the [storage slip lists](/Tables/StorageSlips.md), and the [FFXIDat names](/Tables/FFXIDatNames.md) still to be verified.
  * [Unused](/Unused.md): files on disk that no ID in the client's index tables points to.

Client addresses (`0x10…`) are virtual addresses in `FFXiMain.dll` at its usual base `0x10000000`, as in the current retail client (December 2026, image `34A63990…`). They move when Square Enix updates the client.

Tools draft the pages from the client install, and the descriptions are written separately. Pages try to say what hasn't been checked against the client, but a page without a note may still have mistakes. Some older pages haven't been fully checked and say so at the top.

# Contributing

Found a mistake, or know something a page is missing? Open an issue or a pull request. Read the [contribution guide](/CONTRIBUTING.md) first. It covers the sources you may use and the conditions every contributor must meet.

# Legal

xi-dats is an unofficial project that studies how FFXI's data files work. Square Enix did not make, approve or sponsor it.

The game, its files and its content belong to Square Enix and their other owners. Our copyright covers only what we wrote ourselves. It does not cover any Square Enix content, or the facts we learned by studying the client and its files.

Final Fantasy XI is copyright Square Enix Co., Ltd. FINAL FANTASY, VANA'DIEL, TETRA MASTER and PLAYONLINE are trademarks or registered trademarks of Square Enix Co., Ltd. Other trademarks belong to their owners.

## Sources

> This documentation was produced by studying the retail Windows client of Final Fantasy XI
> (disassembly and runtime observation of a purchased, publicly released build), the
> executable from the publicly released PlayStation 2 retail disc, and publicly available
> community projects (credited below). It does not use, and is not derived from, leaked
> source code, internal documents, or unreleased builds. Pages describe file formats
> (fields, sizes, meanings) and should not include client code. Some pages quote short
> text or data values from the client. Some also use names, tables or layouts from the
> community projects they list as sources.

# Credits

  * [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno: DAT parsers and the community's practical knowledge of these formats.
  * [Ashita](https://github.com/AshitaXI/Ashita-v4beta): the FTABLE/VTABLE lookup and zone data helpers.
  * [FFXIDat](https://github.com/XiyanFlowC/FFXIDat) by XiyanFlowC: community notes on the DAT layouts.
  * [XiEvents](https://github.com/atom0s/XiEvents) and [XiPackets](https://github.com/atom0s/XiPackets) by atom0s: the inspiration for this project. The way xi-dats is organized and licensed is based on these projects. XiEvents is also a source for the [event strings](/Formats/EventStrings.md) and [file system](/Basics/FileSystem.md) pages.

Pages list the community projects they are known to have used. [References](/References.md) lists other public projects that document or parse these files, with their licenses. If a credit is missing, please open an issue.

# License

Copyright (C) 2026 Hokuten85 and the xi-dats contributors.

xi-dats, including its documentation and code, is licensed under version 3 of the GNU Affero General Public License (AGPL-3.0). See [LICENSE.md](/LICENSE.md) for the full terms. It comes with no warranty.

Section 7(b) of that license allows this extra condition: copies and modified versions of this material must keep this credit:

> xi-dats by Hokuten85, https://github.com/xi-client/xi-dats

The license covers only the contributors' own work. It does not cover Square Enix content (see [Legal](#legal)).
