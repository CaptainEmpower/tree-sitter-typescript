# tree-sitter-typescript 0.23.2, patched

This branch is
[tree-sitter-typescript](https://github.com/tree-sitter/tree-sitter-typescript)
at upstream `master` `75b3874` (MIT, `LICENSE`), with changes to
`common/define-grammar.js` and `common/scanner.h`, their regenerated parsers,
`defer` added to `queries/highlights.scm`, corpus entries for the shapes they
fix, and two fixture directories excluded from the example parse in
`.github/workflows/ci.yml`. `75b3874` is the v0.23.2 release (`f975a62`) plus
five commits that touch no grammar or parser: a line of
`.github/workflows/ci.yml`, a README link, `FUNDING.yml` (twice) and `LICENSE`
in the crate's `include`. The crate version stays 0.23.2, so a Cargo workspace
can substitute this branch for the crates.io crate with `[patch.crates-io]`,
pinned by `rev`.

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
| `type G = import("m").T<string>;` | ERROR | parses |
| `export { a } from "./a.json" with { type: "json" };` | ERROR | parses |
| `export * from "./a.json" with { type: "json" };` | ERROR | parses |
| `import defer * as ns from "./m.js";` (TypeScript 5.9) | ERROR | parses |
| `type O = { abstract: number };` | ERROR | parses |
| `class C { static accessor x = 1; }` | ERROR | parses |
| `type T = [spoken: string, symbol: string];` | ERROR | parses |
| `for (let i = 0; i < unique.length; i++) {}` | ERROR | parses |
| ``String.raw`C:\src\unregistered`;`` | ERROR | parses |
| `<p>Tom & Jerry</p>;` (TSX) | ERROR | parses |
| `<A title="E&xit" />;` (TSX) | ERROR | parses |

Shapes that TypeScript 6.0 deprecates but `tsc` still parses, such as
`module Foo {}` namespaces and `assert { … }` import attributes, still parse.

## The changes

Import types:

1. The two import-type alternatives (`import("m").T`, `import("m")`) move from
   `type` into `primary_type`, so `array_type`, `keyof` and every other
   operator over a primary type can wrap them.
2. Three static precedences become GLR conflicts:
   `call_expression` / `_type_query_call_expression`, and the two
   `*_in_type_annotation` pairs. In `g<typeof import("m")>()` the parser
   cannot know at `import(` whether it is reading a comparison or type
   arguments; a static precedence chose the expression and killed the
   type-argument reading before `>(` could settle it.
3. `generic_type` accepts an import type as its name, for `import("m").T<U>`.

Imports and exports:

4. `export … from "m"` takes an optional `import_attribute` (`with { … }` or
   the legacy `assert { … }`), as `import` already did.
5. `import defer * as ns from "m"`. `defer` stays an identifier everywhere
   else, including `import defer from "m"`, `import defer, { a } from "m"`
   and `import defer = require("m")`.

Names and modifiers:

6. `abstract` is accepted as a property or method name.
7. `accessor` is a reserved identifier, so it can be a property name, and
   auto-accessors combine with `static`, `abstract` and `override`.
8. Tuple labels may be reserved words (`[symbol: string, new?: number]`).
9. `unique symbol` is one token, so a lone `unique` is an identifier, even
   right after a `<` that could open type arguments.

Strings and JSX:

10. A template string accepts `\u` and `\x` without hex digits, which tagged
    templates allow (`String.raw`).
11. A `&` that does not start a character reference is text: in JSX children
    (the scanner's `jsx_text` scans past it) and in JSX attribute strings.

## How it was checked

- The corpus: 124 of 124. That is upstream's 112 with trees unchanged, plus 12
  entries for the shapes above, in `test/corpus/{declarations,expressions,types}.txt`.
- A differential of items 3 to 11 against the parser with only items 1 and 2
  (the fork's `master` at `5c62283`), with each parser compiled into its own
  `TREE_SITTER_LIBDIR` (the CLI caches one library per language name, so two
  `typescript` grammars sharing the cache would compare a parser with itself),
  over about 80,000 `.ts` and `.tsx` files:
  - TypeScript's `tests/cases/conformance` and `tests/cases/compiler` at
    v1.8.10, v2.9.2, v3.9.7, v4.9.5, v5.9.3 and v6.0.3. Many of these are
    deliberately invalid, so both parsers refuse thousands of them; what
    counts is the difference. 204 newly parse and none regress.
  - The repositories that CI parses (desktop, redux, vscode), with CI's
    exclusions: 24 refused before, none now, and none regress.
  - The full trees of the 549 files that contain `unique` and already parsed
    are identical.
- The import-type patch on its own was checked against v0.23.2's shipped
  parser over every `.ts` file of `typescript@5.6.3`, `vitest@2.1.8` and
  `@types/node@22.10.1` (390 files): 374 give identical trees, 16 `.d.ts`
  files are refused by both, none newly parse and none regress.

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
