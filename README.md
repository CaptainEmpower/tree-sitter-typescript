# tree-sitter-typescript

[![CI][ci]](https://github.com/tree-sitter/tree-sitter-typescript/actions/workflows/ci.yml)
[![discord][discord]](https://discord.gg/w7nTvsVJhm)
[![matrix][matrix]](https://matrix.to/#/#tree-sitter-chat:matrix.org)
[![crates][crates]](https://crates.io/crates/tree-sitter-typescript)
[![npm][npm]](https://www.npmjs.com/package/tree-sitter-typescript)
[![pypi][pypi]](https://pypi.org/project/tree-sitter-typescript)

TypeScript and TSX grammars for [tree-sitter][].

## About this fork

This fork is [tree-sitter/tree-sitter-typescript](https://github.com/tree-sitter/tree-sitter-typescript)
v0.23.2 plus grammar fixes for valid TypeScript that the upstream release fails to parse.
The badges above and the package registries all refer to upstream, not this fork.
See [PATCHED.md](PATCHED.md) for every change, how each was checked, and how to regenerate the parsers.

The fork adds support for:

- **TypeScript 6.0 import attributes on re-exports:** `export { a } from "./a.json" with { type: "json" }`.
  The forms that 6.0 deprecates, `module Foo {}` namespaces and `assert { … }`, still parse, because `tsc` still parses them.
- **TypeScript 5.9 deferred imports:** `import defer * as ns from "./mod.js"`. `defer` still works as an ordinary name.
- **Import types in any type position:** `import("m").T[]`, `keyof import("m").T`, `import("m").T<U>`,
  and as call type arguments, such as `vi.importOriginal<typeof import("./mod")>()`.
- **Contextual keywords used as names:** `abstract` as a property name, `unique` as a variable (`i < unique.length`),
  and reserved words as tuple labels (`[spoken: string, symbol: string]`).
- **Auto-accessors with other modifiers:** `static accessor x = 1`, `abstract accessor y: number`.
- **Invalid escapes in tagged templates:** ``String.raw`C:\src\unregistered` ``.
- **A bare `&` in JSX:** `<p>Tom & Jerry</p>` and `title="E&xit"`.

These changes were compared against the upstream parser on about 80,000 files: TypeScript's own conformance and compiler tests
from v1.8 to v6.0, plus the repositories CI parses (desktop, redux and vscode).
No file that the upstream parser accepts is rejected, and every file in those repositories parses.

Because TSX and TypeScript are actually two different dialects, this module defines two grammars. Require them as follows:

```js
require("tree-sitter-typescript").typescript; // TypeScript grammar
require("tree-sitter-typescript").tsx; // TSX grammar
```

For Javascript files with [flow] type annotations you can use the `tsx` parser.

[tree-sitter]: https://github.com/tree-sitter/tree-sitter
[flow]: https://flow.org/en/

References

- [TypeScript Language Spec](https://github.com/microsoft/TypeScript/blob/30cb20434a6b117e007a4959b2a7c16489f86069/doc/spec-ARCHIVED.md)

[ci]: https://img.shields.io/github/actions/workflow/status/tree-sitter/tree-sitter-typescript/ci.yml?logo=github&label=CI
[discord]: https://img.shields.io/discord/1063097320771698699?logo=discord&label=discord
[matrix]: https://img.shields.io/matrix/tree-sitter-chat%3Amatrix.org?logo=matrix&label=matrix
[npm]: https://img.shields.io/npm/v/tree-sitter-typescript?logo=npm
[crates]: https://img.shields.io/crates/v/tree-sitter-typescript?logo=rust
[pypi]: https://img.shields.io/pypi/v/tree-sitter-typescript?logo=pypi&logoColor=ffd242
