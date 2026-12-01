# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `hon` | 本 | book — a project's documentation from one source per fact: Diátaxis-kinded pages, `@doc` and `@moduledoc` through `mokuroku`, and the Bluefile, rendered as values into the reference, the book, README.md, AGENTS.md and CLAUDE.md, llms.txt and llms-full.txt | 2026-10-27 | KEEP_WITH_NOTE | Swept 2026-10-27 with `rg --no-ignore -w -i hon` over the whole pleme-io root (control `shikumi` = 1743 files): 18 files, none a claim (vendored English dictionaries and Unicode name tables, a "Hon Hai" vendor string in amimori, base64 inside caixa fixtures, and this design's own pages); 本 hits only `日本語` test strings; 0 repo dirs named `hon`, 0 design docs, 0 `keywords.tlisp` rows. Gloss sweep: `mdbook-build` is an action repo for the tool `hon` replaces (DOCUMENTATION.md §7), not a name; `daicho` (台帳) and `caderneta` gloss a ledger and a notebook of records, a different sense. Near string: the repo `honeycomb-marker` starts with `hon` inside one word; `-w` never matches it. |
