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

Each format has one page in [Formats](Formats/README.md). See [Skinned mesh](Formats/Chunk_2A.md) for a sample. A page has, in this order:

  * a title in plain words, and a short generated information table;
  * What it is: what the data is for, in a few plain sentences;
  * Layout: the full structure in a `cpp` block, with every field named;
  * Fields: a table per structure with the offset, field, type, meaning and values of every field. List all values when there are up to 64, with what each one means; otherwise give the range and the unit. Show bit flags as bits, with one worked example. Include values the client handles even when no file uses them, and say so. Measure values over every file, never a sample;
  * Reading it: steps and a code sample that runs;
  * Not known yet: open questions, one line each. Leave the section out when there are none;
  * the generated file list.

Tools rewrite the blocks between `xidats:generated` markers, so do not edit between them.

Write for someone who has never seen the file before: short sentences, everyday words, and no doubt-words scattered through the text. Put open questions under Not known yet.

Say what the client does with the data, but leave out function names and addresses: they move with every client update. When you open a pull request, say which client version you checked and how.

If you change a page that ends with an `xidats:checked` line, remove that line. It records an automated check of the old text.

Describe formats in your own words; do not paste client code. If a page uses someone else's names, tables or layout, name the project and its license on the page. Fields, sizes and meanings are facts and may be stated freely. Disassembly listings and decompiler output are not.
