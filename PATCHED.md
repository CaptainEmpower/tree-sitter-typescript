# tree-sitter-typescript 0.23.2, patched for import types

This branch is
[tree-sitter-typescript](https://github.com/tree-sitter/tree-sitter-typescript)
at upstream `master` `75b3874` (MIT, `LICENSE`), with one change to
`common/define-grammar.js`, its regenerated parsers, and a corpus entry for the
shapes it fixes. `75b3874` is the v0.23.2 release (`f975a62`) plus five
commits that touch no grammar or parser: a line of `.github/workflows/ci.yml`,
a README link, `FUNDING.yml` (twice) and `LICENSE` in the crate's `include`.
The crate version stays 0.23.2, so a Cargo workspace can substitute this branch
for the crates.io crate with `[patch.crates-io]`, pinned by `rev`.

## Why

0.23.2, the newest release, refuses these valid TypeScript shapes, so a tool
that rejects a tree with an error node drops the whole file:

| Source | 0.23.2 | patched |
|---|---|---|
| `type M = import("m").T[];` | MISSING `;` | parses |
| `let a: import("m").T[] = [];` | MISSING `;` | parses |
| `g<typeof import("m")>()` (Vitest's `importOriginal<typeof import("./mod")>()`) | ERROR | parses |
| `g<import("m").T>()` | ERROR | parses |
| `keyof import("m").T` | ERROR | parses |
| `import("m").T<string>` | ERROR | ERROR (not addressed) |

## The change

1. The two import-type alternatives (`import("m").T`, `import("m")`) move from
   `type` into `primary_type`, so `array_type`, `keyof` and every other
   operator over a primary type can wrap them.
2. Three static precedences become GLR conflicts:
   `call_expression` / `_type_query_call_expression`, and the two
   `*_in_type_annotation` pairs. In `g<typeof import("m")>()` the parser
   cannot know at `import(` whether it is reading a comparison or type
   arguments; a static precedence chose the expression and killed the
   type-argument reading before `>(` could settle it.

## How it was checked

- Upstream's corpus (`test/corpus` at v0.23.2): 112 of 112, trees unchanged,
  plus `Import types in arrays, keyof and type arguments` in
  `test/corpus/types.txt`.
- A differential against v0.23.2's shipped parser over every `.ts` file of
  `typescript@5.6.3`, `vitest@2.1.8` and `@types/node@22.10.1`, installed with
  `pnpm add --ignore-scripts --config.node-linker=hoisted`, 390 files in all,
  with each parser compiled into its own `TREE_SITTER_LIBDIR` (the CLI caches
  one library per language name, so two `typescript` grammars sharing the cache
  would compare a parser with itself):
  - 374 give identical trees;
  - 16 `.d.ts` files are refused by both;
  - none newly parse, and none regress.

  One of the 16, `@types/node/stream/web.d.ts`, recovers differently. Its
  error is the generic import type `import("stream/web").ReadableStream<R>`,
  which the patch moves into `primary_type` but does not parse.

## Regenerating

With tree-sitter-cli 0.25.10 at ABI 14, which the 0.23.2 crate also ships:

```bash
mkdir -p ../ts-cli ../ts-js
pnpm add --dir ../ts-cli --allow-build=tree-sitter-cli tree-sitter-cli@0.25.10
pnpm add --dir ../ts-js --ignore-scripts --config.node-linker=hoisted tree-sitter-javascript@0.23.1
ln -sfn ../ts-js/node_modules node_modules
(cd typescript && ../../ts-cli/node_modules/tree-sitter-cli/tree-sitter generate --abi 14)
(cd tsx && ../../ts-cli/node_modules/tree-sitter-cli/tree-sitter generate --abi 14)
../ts-cli/node_modules/tree-sitter-cli/tree-sitter test
rm node_modules
```

The tools go outside the grammar, so its `package.json` is untouched, and
each in a directory of its own: a second `pnpm add` into one directory
re-links it and drops the binary the CLI's install script fetched.

Drop this branch once an upstream release parses the table above.
