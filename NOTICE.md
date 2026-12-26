# Notices

Each file `<id>.sqlite.lzma` is one Bible translation as an SQLite database compressed with LZMA (XZ container).
`catalog.json` lists the files with their size, SHA-256 checksum, licence and copyright line;
`catalog.json.sig` is its signature.

All texts come from [eBible.org](https://ebible.org/), which marks them as redistributable. They are either in the
public domain or under a Creative Commons licence that permits redistribution.

| Translation | Language | Year | Licence | Source | File |
|---|---|---|---|---|---|
| American Standard Version | en | 1901 | Public Domain | [eng-asv](https://ebible.org/eng-asv/) | `asv.sqlite.lzma` |
| World English Bible | en | 2020 | Public Domain | [engwebp](https://ebible.org/engwebp/) | `web.sqlite.lzma` |
| Berean Standard Bible | en | 2023 | Public Domain | [engbsb](https://ebible.org/engbsb/) | `bsb.sqlite.lzma` |
| Versión Biblia Libre | es | 2025 | CC BY-SA 4.0 | [spavbl](https://ebible.org/spavbl/) | `vbl.sqlite.lzma` |
| Louis Segond 1910 | fr | 1910 | Public Domain | [fraLSG](https://ebible.org/fraLSG/) | `lsg1910.sqlite.lzma` |

## Public domain

American Standard Version, World English Bible, Berean Standard Bible and Louis Segond 1910 are in the public domain.
"World English Bible" is a trademark of eBible.org, and "Berean Standard Bible" is a registered trademark of its
owner; the text of the books included here is unchanged.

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

Marks that are not part of the wording were removed from one public-domain text: square brackets around "Selah" and
around John 7:53–8:11 in the American Standard Version.

The database under CC BY-SA is distributed under the same licence.

## Signature

`catalog.json.sig` is an Ed25519 signature of `catalog.json` (base64). `catalog.json` holds the SHA-256 checksum of
every file, so the signature covers the files as well.
