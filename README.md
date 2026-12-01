# bidama-hon

hon (本): book — a project's documentation from one source per fact: Diátaxis-kinded pages, `@doc` and `@moduledoc` through `mokuroku`, and the Bluefile, rendered as values into the reference, the book, README.md, AGENTS.md and CLAUDE.md, llms.txt and llms-full.txt

hon (本): a blue bidama: book — a project's documentation from one source per fact

## Use

In a project's Bluefile:

```
source("bidama-hon", "github:pleme-io/bidama-hon", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("hon", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/hon/hon.b
```

`nix flake update blue` takes a new blue.

## Regenerate

The locks and the catalogue are generated, never edited:

```
blue lock . bidamas/*/
nix flake lock
nix run .#regen
```

Every other file but `bidamas/` and `heni/` is rendered by repo-forge from this repository's `(defrepo bidama-hon ...)` row in pleme-io/repo-forge `repos.lisp`; `repo-forge check --catalog repos.lisp --only bidama-hon` says where it drifted.

## History

Split from pleme-io/blue's `bidamas/hon` with its history.
