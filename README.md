# rrbvec

`rrbvec` is a persistent RRB vector implementation for OCaml. It supports
native OCaml, `js_of_ocaml`, and Melange, and provides efficient indexed access,
updates, appends, and concatenation while preserving previous versions.

## Example

```ocaml
let vector = Rrbvec.of_list [ 1; 2; 3 ]
let updated = Rrbvec.set vector 1 10

let () =
  assert (Rrbvec.to_list vector = [ 1; 2; 3 ]);
  assert (Rrbvec.to_list updated = [ 1; 10; 3 ])
```

## Time complexity

Let `n` be the vector length and `m` the length of a second vector or input
collection. RRB trees use a branching factor of 32, so logarithmic operations
have a very shallow `log32` path.

| API | Time complexity | Notes |
| --- | --- | --- |
| `length`, `is_empty` | `O(1)` | Stored in the vector header. |
| `nth`, `nth_opt` | `O(log32 n)` worst case | `O(1)` when the value is in an edge buffer. |
| `set` | `O(log32 n)` worst case | Copies only the path to the changed value. |
| `push_front`, `push_back` | `O(log32 n)` worst case | `O(1)` while the corresponding edge buffer has room. |
| `pop_front`, `pop_back` | `O(log32 n)` worst case | `O(1)` when no tree refill is required. |
| `peek_front`, `peek_back` | `O(log32 n)` worst case | `O(1)` when the value is in an edge buffer. |
| `append`, `prepend`, `concat` | `O(log32 (n + m))` worst case | Shares unchanged tree structure. |
| `subvec` | `O(log32 n)` | Shares complete internal subtrees. |
| `of_list`, `of_array`, `to_list`, `to_array` | `O(n)` | Converts every value once. |
| `map`, `fold_left`, `fold_right`, `iter` | `O(n)` | Visits every value once. |
| `sort`, `sort_uniq` | `O(n log n)` | Uses OCaml list sorting internally. |

## Development

This repository uses the fixed Logseq OCaml toolchain below. Do not upgrade
these tools independently. Any toolchain change requires explicit coordinated
approval across the Logseq OCaml repositories, then refresh `toolchain.env`,
CI, any lockfiles, docs and caches together and rerun the build and test suite.

- OCaml compiler 5.5.2
- opam CLI 2.6.1
- Dune 3.24.2
- Melange 7.0.1-55
- js_of_ocaml 6.5.0
- js_of_ocaml-compiler 6.5.0

This repository does not use `js_of_ocaml-ppx`, `dune-build-info` or
`dune-configurator`. It has no checked-in opam lockfile or OCaml CI lane, so
`toolchain.env` and `scripts/check-toolchain.sh` are the local drift guard.

Install opam CLI 2.6.1, then create a fresh local switch and pin the build tools
before installing dependencies:

```sh
opam switch create . --no-install --yes --packages=ocaml-base-compiler.5.5.2,dune.3.24.2,melange.7.0.1-55,js_of_ocaml.6.5.0,js_of_ocaml-compiler.6.5.0
eval "$(opam env)"
opam install . --deps-only --with-test --yes
./scripts/check-toolchain.sh
```

The switch creation pins every build tool with `--no-install`, so local packages
cannot auto-install against floating tools. If dependency solving proposes
changing any pinned tool, stop instead of upgrading and adjust the coordinated
toolchain first. Node.js is required for the
js_of_ocaml and Melange test executables. Build the project and run the test
suite with Dune:

```sh
dune build -j2
dune runtest -j2
```

Run the native benchmark with:

```sh
dune exec bin/benchmark.exe
```
