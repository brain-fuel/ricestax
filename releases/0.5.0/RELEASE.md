# Rice’s Tax 0.5.0

Not yet published to npm. Built against canon 0.3.0 (tag v0.3.0, a843eaa).

## Changes

- `assess`, `audit` and `pay` report what changed since the newest release tag
  HEAD holds (canon.yaml `releases`, default `v*`), as canon 0.3.0's `check`
  does. `--all` reads the whole project. (DEC-since-release)
- Built with GHC 9.14.1 natively and wasm32-wasi-ghc 9.14.1 for the core and
  the page. GHC 9.10.3's runtime could hang a parallel run (GHC #26324).
  (DEC-ghc-9-14)
- The vendored grammars are canon 0.3.0's.

## Limitations

- The npm exports and the WebAssembly API still read the whole project; only
  the native CLI scopes to the diff.
- `pay` names its scope on standard error, not on the page.

## Verification

- Native: 42 of 43 corpus rules pass. `marks.parallel-to-code` needs the
  `.mut/` directory a mutation run writes, absent from a fresh checkout; it
  passes with one copied in.
- npm regression suite: 13 of 13 tests pass on the rebuilt 0.5.0 core.
- `ricestax canon tangle --check` (native and through npm) and
  `git diff --check` pass.
- On this repository, `audit --all` reports 418 Why and 242 What rows open;
  `audit` since v0.4.3 reports 3.
