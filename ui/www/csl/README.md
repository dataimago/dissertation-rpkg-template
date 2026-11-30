# Citation styles

The `.csl` files here are citation styles in the Citation Style Language (CSL). The `csl:` line in `_quarto.yml`, beside this folder, names the one your thesis uses. dissertation.ai set that line to the style you chose in the interview.

| File | Style |
|---|---|
| `apa.csl` | APA Style, 7th edition |
| `chicago-author-date.csl` | Chicago Manual of Style, 18th edition (author-date) |
| `modern-language-association.csl` | MLA Handbook, 9th edition (in-text citations) |
| `harvard-cite-them-right.csl` | Cite Them Right, 12th edition (author-date, Harvard) |
| `american-medical-association.csl` | AMA Manual of Style, 11th edition (numbered) |
| `nlm-citation-sequence.csl` | Vancouver: Citing Medicine, 2nd edition (National Library of Medicine; numbered in order of citation) |
| `american-statistical-association.csl` | American Statistical Association (author-date) |

## To use another style

1. Find the style in the [Zotero Style Repository](https://www.zotero.org/styles) (about ten thousand styles: journals', societies' and publishers') and download its `.csl` file.
2. Save the file in this folder.
3. In `_quarto.yml`, write its name on the `csl:` line, for example `csl: csl/nature.csl`.

The next build cites in that style. To change among the styles here, step 3 is enough.

## Where the files came from

They are unchanged copies from the Citation Style Language project's style repository, <https://github.com/citation-style-language/styles>, at the commit that `source.json` records, with the SHA-256 of each file. Each file names its authors and contributors in its `<info>` block.

They are not dataimago's and not yours. The Citation Style Language project licenses them under the Creative Commons Attribution-ShareAlike 3.0 Unported licence, as each file's `<rights>` line says; the text is in `LICENSES/CC-BY-SA-3.0.txt` at the root of this repository, and `REUSE.toml` lists the files by name. The licence covers the style files. It does not cover your thesis, which only uses them to format its citations. If you change one of these files and share the changed file, share it under the same licence and keep its `<info>` block. A style file you add yourself keeps the terms it came with.
