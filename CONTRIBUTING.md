# Contributing

Thanks for helping! Read this page before you open an issue or pull request.

## Conditions

Only contribute if both of these are true:

  * You do not work for Square Enix in any role, and you never have.
  * You have never had, seen or used leaked or unreleased FFXI material from Square Enix.

When you open a pull request, you confirm both, and you agree that your changes may be shared under this project's [license](/LICENSE.md), including the credit condition in the [README](README.md#license).

## Allowed sources

Use only these kinds of sources:

  * The retail Windows client of Final Fantasy XI: disassembly and runtime observation of a purchased, publicly released build.
  * The executable from the publicly released PlayStation 2 retail disc (used for names).
  * Publicly available community projects, credited in the [README](README.md).

Never use leaked source code, internal documents or unreleased builds, even to check an answer.

## Page format

Each format has one page in [Formats](Formats). See [Formats/Dialog.md](Formats/Dialog.md) for a sample. A page has:

  * a generated information table, census, readers list and file list between `xidats:generated` markers. Tools rewrite these blocks; do not edit between the markers;
  * Description: what the format is and when the client loads it;
  * Layout: the full structure in a `cpp` block, every field named, PS2 names in comments where known;
  * Fields: one `###` heading per field, with the value ranges found across all of the format's files;
  * Reading / Unpacking: steps and a code sample.

Every reader function you cite must be a real function of the current retail client. State the client build the page is current for.

If you change a page that ends with an `xidats:checked` line, remove that line. It records an automated check of the old text.

Describe formats in your own words; do not paste client code. If a page uses someone else's names, tables or layout, name the project and its license on the page. Fields, sizes and meanings are facts and may be stated freely. Disassembly listings and decompiler output are not.

## Pages migrated from earlier notes

Pages marked "Migrated from the 2026-05 working notes; to be re-verified against the client" have not yet been checked. Treat them as leads, not facts.
