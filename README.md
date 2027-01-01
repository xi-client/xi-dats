# xi-dats

How Final Fantasy XI (FFXI) stores its data: how the client finds each DAT file, how each format is laid out, and which client code reads it.

New to FFXI's files? Start with [how the client finds a file](/Basics/FileSystem.md), then read about the [resource container](/Basics/ResourceContainer.md), the box that most files come in.

What you can find here:

  * [Basics](/Basics): how the client turns a file ID into a DAT file, and the container that most DAT files share.
  * [Formats](/Formats/README.md): one page per format, listed by subject: models, zones, effects, sounds, items, text, events. Each page says what the data is for, lays out every field, lists the values each field can have, and shows how to read it.
  * [Catalog](/Catalog): every file the client's index tables point to, with its ID, path, size and format, plus the files in the install's other data folders.
  * [Tables](/Tables): data read out of the DAT files, such as the [storage slip lists](/Tables/StorageSlips.md); [which files hold each race's models and animations](/Tables/ActorResourceFiles.md); and a [comparison with the names FFXIDat uses](/Tables/FFXIDatNames.md).
  * [Unused](/Unused.md): files on disk that no file ID points to.
  * [References](/References.md): other public projects that read these files.

## How to read a format page

  * **Layout** gives the structures as C++ structs. Numbers are little-endian unless the page says otherwise.
  * **Fields** has one row per field. The Values column gives the full list when a field has up to 64 different values, and otherwise the lowest and highest value with the unit.
  * "In the files" means measured across every file of the installed game, not a sample. "The client accepts" means the client's code handles the value, even if no file uses it.
  * **Not known yet** lists what we could not work out. If you can answer one, please open an issue.
  * Addresses such as `0x10071360` are functions in `FFXiMain.dll` at its usual base `0x10000000`, in the December 2026 retail client (image `34A63990…`). They move when Square Enix updates the client.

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
  * [XiEvents](https://github.com/atom0s/XiEvents) and [XiPackets](https://github.com/atom0s/XiPackets) by atom0s: the inspiration for this project. The way xi-dats is organized and licensed is based on these projects. XiEvents is also a source for the [event scripts](/Formats/ZoneEvents.md) and [file system](/Basics/FileSystem.md) pages.

Pages list the community projects they are known to have used. [References](/References.md) lists other public projects that document or parse these files, with their licenses. If a credit is missing, please open an issue.

# License

Copyright (C) 2026 Hokuten85 and the xi-dats contributors.

xi-dats, including its documentation and code, is licensed under version 3 of the GNU Affero General Public License (AGPL-3.0). See [LICENSE.md](/LICENSE.md) for the full terms. It comes with no warranty.

Section 7(b) of that license allows this extra condition: copies and modified versions of this material must keep this credit:

> xi-dats by Hokuten85, https://github.com/xi-client/xi-dats

The license covers only the contributors' own work. It does not cover Square Enix content (see [Legal](#legal)).
