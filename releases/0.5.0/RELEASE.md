# Rice’s Tax 0.5.0

Not yet published to npm. Built against canon 0.3.0 (tag v0.3.0, a843eaa).

## Changes

- `assess`, `audit` and `pay` report what changed since the newest release tag
  HEAD holds (canon.yaml `releases`, default `v*`), as canon 0.3.0's `check`
  does. `--all` reads the whole project. (DEC-since-release)
- Built with GHC 9.14.1 natively and wasm32-wasi-ghc 9.14.1 for the core and
  the page. GHC 9.10.3's runtime could hang a parallel run (GHC #26324).
  (DEC-ghc-9-14)
- No released sydtest-mutation-plugin builds with GHC 9.14, so the
  sydtest-mutation family comes from brain-fuel/sydtest's port of the versions
  wavelet pins (commit d440aea). The snapshot is LTS 24.58 on 9.14.1 with its
  `file-io` dropped (`snapshot-ghc-9.14.yaml`).
- `marks.parallel-to-code` reads the project from `RICES_TAX_ROOT`, so the
  mutation driver, which runs the corpus from a copy, runs it.
- The vendored grammars are canon 0.3.0's.

## Limitations

- The npm exports and the WebAssembly API still read the whole project; only
  the native CLI scopes to the diff.
- `pay` names its scope on standard error, not on the page.
- At a commit that is itself the newest release tag, the default scope is
  empty, since the release compared with is HEAD. Use `--all` there; canon
  0.3.1 is to compare with the previous release instead.

## Verification

- Native: 43 of 43 corpus rules pass.
- npm regression suite: 13 of 13 tests pass on the rebuilt 0.5.0 core.
- `ricestax canon tangle --check` (native and through npm) and
  `git diff --check` pass.
- Mutation run on GHC 9.14.1 (seed 42, 8 jobs, driver 0.1.0.0 from the port):
  6025 mutants, of which 1911 killed, 1338 survived, 1407 uncovered, 1032
  skipped and 3 timed out; 334 controls passed. Recorded in
  `canonical_runs.yaml` and the vetting rows.

## Audit and release instruction

The audit did not pass. `node npm/bin/ricestax.mjs audit`, over the whole
project, reports (full output in `audit.log`):

| Layer | Open | Stale | Exempt | Decided | Work |
| --- | --- | --- | --- | --- | --- |
| Why | 420 | 0 | 420 | 0 | 0 |
| What | 242 | 0 | 242 | 0 | 0 |
| How | 1174 | 127 | 2620 | 37 | 1282 |

canon 0.3.0: 0 pending sign-off, 1910 more owed under exemptions; 1928 exempt
findings. The run contains 3 inconclusive (timed-out) mutations. No verdict is
uncommitted and no run is unrecorded.

**Owner exception.** On 2026-11-27 the owner authorised publishing 0.5.0 under
a recorded exception rather than paying the owed rows first ("Recorded
exception"), as 0.3.2 was. Scope: this release only. Rationale: the owed How
rows come from the first mutation run in two months, made possible only by the
GHC 9.14 port; they and the 3 inconclusive mutants carry over to 0.5.x, to be
paid through `ricestax pay`. This exception is not a passing audit and is not
standing permission for another release.
