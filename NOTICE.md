# Notices

Each file `<id>.sqlite.lzma` is one Bible translation as an SQLite database compressed with LZMA (XZ container).
`catalog.json` lists the files with their size, SHA-256 checksum, licence and copyright line.

All texts come from [eBible.org](https://ebible.org/), which marks them as redistributable. They are either in the
public domain or under a Creative Commons licence that permits redistribution.

| Translation | Language | Year | Licence | Source | File |
|---|---|---|---|---|---|
| American Standard Version | en | 1901 | Public Domain | [eng-asv](https://ebible.org/eng-asv/) | `asv.sqlite.lzma` |
| World English Bible | en | 2020 | Public Domain | [engwebp](https://ebible.org/engwebp/) | `web.sqlite.lzma` |
| Berean Standard Bible | en | 2023 | Public Domain | [engbsb](https://ebible.org/engbsb/) | `bsb.sqlite.lzma` |
| Biblica® Open Nueva Biblia Viva™ | es | 2008 | CC BY-SA 4.0 | [spaonbv](https://ebible.org/spaonbv/) | `nbv.sqlite.lzma` |
| Versión Biblia Libre | es | 2025 | CC BY-SA 4.0 | [spavbl](https://ebible.org/spavbl/) | `vbl.sqlite.lzma` |
| Louis Segond 1910 | fr | 1910 | Public Domain | [fraLSG](https://ebible.org/fraLSG/) | `lsg1910.sqlite.lzma` |
| 新标点和合本 | zh-Hans | 1919 | Public Domain | [cmn-cu89s](https://ebible.org/cmn-cu89s/) | `cuvs.sqlite.lzma` |
| 新標點和合本 | zh-Hant | 1919 | Public Domain | [cmn-cu89t](https://ebible.org/cmn-cu89t/) | `cuvt.sqlite.lzma` |
| Kinh Thánh (1925) | vi | 1925 | Public Domain | [vie1934](https://ebible.org/vie1934/) | `vie1925.sqlite.lzma` |

## Public domain

American Standard Version, World English Bible, Berean Standard Bible, Louis Segond 1910, the Chinese Union Version
(simplified and traditional script) and the Vietnamese Bible of 1925 are in the public domain. "World English Bible"
is a trademark of eBible.org; the text of the books included here is unchanged.

## Biblica® Open Nueva Biblia Viva™

Biblica® Open Nueva Biblia Viva™
Copyright © 2006, 2008 by Biblica, Inc.
“Biblica” es una marca registrada en la oficina de Patentes y Marcas de los Estados Unidos por Biblica, Inc. Usado con permiso.
“Biblica” is a trademark registered in the United States Patent and Trademark Office by Biblica, Inc. Used with permission.

This work is made available under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA):
https://creativecommons.org/licenses/by-sa/4.0

The original Work by its copyright holders is available for free at www.biblica.com and open.bible.

## Versión Biblia Libre

Versión Biblia Libre, copyright © 2025 Jonathan Gallagher. Translation by Jonathan Gallagher and Shelly Barrios de Avila.
Made available under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA):
https://creativecommons.org/licenses/by-sa/4.0

## What was changed

The wording and punctuation of the verses are not changed. For every translation:

- the text was converted from the USFX files of eBible.org into an SQLite database: one row per verse;
- only the 66 books of the Protestant canon are included;
- section headings are stored in a separate table; footnotes and cross-references of the editions are not included;
- where an edition prints several verses as one text (for example "6-8"), the text is stored under the first number
  and the last number is recorded next to it;
- a table that maps verse numbers to the King James numbering is added (`verse_map`).

Marks that are not part of the wording were removed from three public-domain texts: square brackets around "Selah" and
around John 7:53–8:11 in the American Standard Version, two stray asterisks in the traditional-script Chinese Union
Version, and bracketed notes with alternative verse numbers in the Vietnamese Bible.

The two databases under CC BY-SA are distributed under the same licence.
