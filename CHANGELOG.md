# Changelog for `rices-tax`

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Built with `-fno-float-in` for every package, dependencies included
  (`stack.yaml` `$everything`, `package.yaml`, and `package *` in the
  `wasm/` and `web/` `cabal.project` files). GHC 9.14.1's Float inwards
  pass can build ill-typed Core that computes wrong results at -O1; it
  miscompiled code in LawSpec. (DEC-ghc-9-14)

## [0.5.0] - 2026-11-27

### Changed

- `assess`, `pay`, and `audit` gather what changed since the last release:
  the newest tag HEAD holds that matches `releases` in `canon.yaml`, `v*` by
  default. A row is in scope when canon says the diff bears on its material or
  its file changed, and the report keeps the findings `canon check` keeps.
  `--all` gathers the whole project, as before. Each verb says on standard
  error which it gathered; with no release it fails and says so
  (`DEC-since-release`). The WebAssembly and npm exports still gather the
  whole project.
- The rule `marks.parallel-to-code` reads this project from `RICES_TAX_ROOT`,
  as the scratch rules do, so a mutation run, which executes the corpus from a
  copy, runs it.
- Built against canon 0.3.0 (`requiredCanon` is `0.3.0`, `package.yaml`
  allows `canon >= 0.3.0 && < 0.4`), whose `check` is scoped the same way and
  whose whole-project check is up to twenty times faster. This project's
  `canon.yaml` names canon 0.3.0; a project naming canon 0.2 is refused until
  `ricestax assess --upgrade-canon`.
- Built with GHC 9.14.1 (`DEC-ghc-9-14`). On 9.10.3 the runtime could lose the
  wakeup of a thread blocked on a black hole (GHC #26324) and hang a parallel
  run. No released sydtest-mutation-plugin builds with 9.14, so the
  sydtest-mutation family comes from brain-fuel/sydtest's port of the versions
  wavelet pins. The snapshot is LTS 24.58 on 9.14.1 with its `file-io` dropped
  (`snapshot-ghc-9.14.yaml`), so that no boot package, `ghc` included, is
  pruned.
- The Haskell grammars under `grammars/` are canon 0.3.0's.

## [0.4.3] - 2026-10-21

- Built against canon 0.2.3, a patch of canon 0.2
  (`DEC-canon-patch-compatibility`): `requiredCanon` is `0.2.3`, `package.yaml`
  allows `canon >= 0.2.3 && < 0.3`, and a project naming any `0.2.x` reads as it
  stands. canon 0.2.3 binds a Haddock comment before a Haskell record field,
  after the record's brace, above the field's comma, or after that comma as
  ormolu writes it, to that field, which canon 0.2.2 reported as an orphan no
  exemption covers (canon's `DEC-haskell-field-haddock`).
- The Haskell grammars under `grammars/` are canon 0.2.3's: its dialect binds
  record field Haddock. Every id and digest of this project is unchanged.

## [0.4.2] - 2026-10-11

- Built against canon 0.2.2, a patch of canon 0.2
  (`DEC-canon-patch-compatibility`): `requiredCanon` is `0.2.2`, `package.yaml`
  allows `canon >= 0.2.2 && < 0.3`, and a project naming any `0.2.x` reads as it
  stands. canon 0.2.2 binds a Haddock comment before a Haskell constructor to
  that constructor, which canon 0.2.1 reported as an orphan no exemption covers
  (canon's `DEC-haskell-constructor-haddock`), and reads Kotlin scripts, such as
  Gradle Kotlin DSL build scripts, from `kotlinFile` (canon's
  `DEC-kotlin-script`).
- The Haskell grammars under `grammars/` are canon 0.2.2's: its dialect binds
  constructor Haddock. Every id and digest of this project is unchanged.

## [0.4.1] - 2026-10-10

- Lockstep with canon 0.2.1, and with any patch of canon 0.2
  (`DEC-canon-patch-compatibility`): a canon patch never changes ids, digests,
  or vetting files, so the binary refuses only a canon of another minor,
  `package.yaml` allows `canon >= 0.2.1 && < 0.3`, and every verb reads a
  project whose `canon.yaml` names any `0.2.x`, or `0.2.x` itself, as it
  stands, as `canon check` does; one naming another minor is still refused
  until `assess --upgrade-canon`. `requiredCanon` is `0.2.1`, and a corpus rule
  checks that a patch is accepted and another minor refused.
- The Haskell grammars under `grammars/` are canon 0.2.1's, which read the
  valid Haskell canon 0.2.0 could not: a `case` inside a list comprehension, a
  `let` in a guard before a comma, a `do` block as a `case`'s scrutinee, a guard
  after a `do` block, a `let` with explicit braces, and ghc's explicit-brace
  style. Every id and digest of this project is unchanged.

## [0.4.0] - 2026-10-10

- Lockstep with canon 0.2.0 (`DEC-canon-lockstep`): built only against that
  canon, which `package.yaml` pins; a project names the canon its rows were
  written with under `canon` in `canon.yaml`, which `assess` adds, every verb
  refuses another, and `assess --upgrade-canon` re-ingests under the running
  one. Rows are gathered through canon's survey, their state and exemption are
  canon's findings, each card shows canon's finding, and `audit` and `assess`
  report canon's pending count and what is owed under exemptions. A corpus
  rule checks that `audit` and `canon check` agree on the pending set.
- The grammars under `grammars/` are canon 0.2.0's; the older ones no longer
  parsed this project's own Haskell under canon's rewritten parser.
- Exempt rows can be reviewed and decided from their group; one subject can be
  lifted out of a directory's exemption, the rest staying exempt; and writes to
  `canonical_exemptions.yaml` change only the entries that changed
  (`DEC-exemption-lift`).
- A decision reads only the vetting files, ledger, registry, and exemptions
  again, refusing a source changed since the page read it, and the page no
  longer fetches every row after each click; the payload is encoded once, off
  the request (`DEC-decide-on-disk`). Refusals reach the page as text.
- The page opens on a light index (`DEC-light-index`): rows not owed under an
  exemption without their material, and exempt rows as groups counted per
  subject; a card's material comes from `/cards` when it is drawn and a group's
  rows from `/group` when it is opened. On LawSpec's 8,756 rows the page draws
  in about 0.1 s from a 60 KB index, where it decoded 15 MB in about nine.
  `/obligations` and every other route answer as before; `/index`,
  `/index/reload`, `/index/exempt`, `/index/lift`, `/cards`, and `/group` are
  new, natively and in the npm server, and `index`, `cards`, and `group` are
  exports. Building the payload is no longer quadratic in the vetting rows.
- Doc cards show the whole page; a pending row no longer shows its ingester as
  its signer.
- The binary runs with parallel garbage collection off, as canon's does.
- Rice's Tax's own vetting is deferred until 1.0 (`DEC-vetting-deferred`):
  `canonical_exemptions.yaml` exempts every kind of open material at the root
  until 1.0.0, replacing the exemptions that expired at 0.2.0, and the open
  decisions `DEC-how-subkinds` and `DEC-grammar-sharing` are revisited in
  1.0.0, so `audit` and canon's check pass with the debt counted.
- This project's JavaScript is read through canon's canonically commented
  JavaScript dialect, vendored under `grammars/javascript/canonically_commented`
  (`DEC-javascript-dialect-profile`), so an ordinary comment inside a function
  is no longer reported as an orphaned doc comment.

## 0.3.2 — 22 September 2026

- Replace process adapters with HTTP servers native to Java, Python, Go, Haskell,
  Kotlin and TypeScript; keep JavaScript's native HTTP implementation.
- Test each HTTP application in its own language over real network connections.
- Move ANTLR's evaluator assertions to Java and preserve CALM's separate model tests.
- Update dependencies, generation pages, mutation catalogs and docs to match.

## 0.3.1 — 22 September 2026

- Replace the ANTLR greeting example with a documented integer-expression grammar,
  generated Java parser, evaluator, positive/negative tests and two grammar mutations.
- Replace the CALM greeting example with a checkout architecture and independent
  gateway-access/database-ownership assertions, challenged by two architecture mutations.
- Separate language-specific tutorials and explain exactly what each example proves.
- Keep the seven general-purpose greeting examples and validate all packaged projects.

## 0.3.0 — 22 September 2026

- Package Java, JavaScript, TypeScript, Python, Go, Haskell, Kotlin, CALM 1.2,
  ANTLR4 and Folio ingestion profiles with project initialization and grammar provenance.
- Ingest CALM nodes, relationships and flows with stable IDs and source spans;
  reject malformed identities and references. Attach Python declaration/module docstrings.
- Generate code from Folio with block-comment and comment-free JSON output.
- Scaffold executable CALM-derived service-boundary starters for all nine targets.
- Execute explicit mutation catalogs in isolated copies with separate compilation,
  test evidence, timeout handling, source hashes and retained reports.
- Document migration, new projects, language boundaries and a complete generated
  HTTP-service tutorial across the four Diátaxis quadrants.
- Keep imported grammar changes and extraction revisions in cache invalidation.

## 0.2.0 — 22 September 2026

### Added
- Separate Needs attention, Decisions, and History views for mutation review.
- Verified kill classification, bulk/individual archive, restore/undo, and reasoned retirement.
- Atomic versioned YAML history with retained mutation/decision/run snapshots, source digests, SHA-256 checks, and stale-write rejection. Original verdicts remain unchanged.
- Archived mutants return to attention when they survive again or their context changes.
- Failed/interrupted UI mutation attempts persist across server restarts; history changes cannot waive audit failures.

### Fixed
- Missing reports and missing/failed controls no longer imply successful verification.
- Include the Node review server in the npm package.
- Missing per-rule coverage no longer claims that no tests exercised a mutant; killed and survived outcomes are shown independently.

## Earlier unreleased work

### Added
- Syntax highlighting on every code window from canon's lexers: the wire carries a run-length mark beside every code line, the page paints spans in GitHub's light and dark colours, and the site's fenced blocks are painted the same way; `RicesTax.Marks` is shared by the page and the library
- A mutant's diff is a line diff: the lines both sides share are context and only the lines that went and came are marked, on the card, in the zoom, and in the copied text, so a mutant that removes one alternative of a long case shows one line; `RicesTax.Diff` is shared by the page and the library
- The mutation from the page: `canon.yaml`'s runtime names the `command`, the page shows "run mutation" and the stale-files banner offers it, both servers run it with its log on show and re-read the project when it ends, decisions go on meanwhile and carry over to every mutant that is the same, and `tools/mutate.sh` swaps the run in whole
- A Makefile as the front door: `make mutate`, `make assess`, `make pay`, `make audit`, `make check`, `make tangle`, `make site`, `make wasm`, and the rest, each rule canonically commented and checked by canon through its `make` dialect
- The umbrella: `ricestax canon <command>` runs any canon command, natively and from the npm package; `ricestax site` renders every root's pages to a static site with the pay page over a snapshot; the verbs are a table in `RicesTax.Api` from which the usage and the Node binary's table are generated; audit exits 2 when it could not run and says whether a runtime was present; `.github/workflows/audit.yml` audits the repository
- The sources are Folio pages: `docs/reference/` tangles to `src/`, `app/`, and `test/`, the design moves to `docs/explanation/design.md`, the procedures to `docs/how-to/`, and a tutorial takes a project to its first audit; a page is a row of the Why queue; a mutant reported at a line of a tangled file lands on the unit whose page holds that line; the page's URLs are relative so it can live under a site
- The What queue is raised: one row per unit that requires a canonical comment, keyed `name/<unit id>` under `canonical_vetting/name/`, pending with canon's four words, judged on the name and signature with the body as the second side of the digest, decided on its own card, counted by assess and failed by audit while open or stale; a project quiets it with an exemption for the kind `name`. canon's Haskell dialect now attaches a function's equations to its signature, so a function's How is its body and its What carries its signature
- The whole definition on a mutant card, in the zoom, and in "Copy mutation", and each rule's source, carry the doc comment and pragmas above the binding and any comment touching it below; the digest a verdict is judged against is unchanged. audit fails on any stale row of a kind canon does not judge itself
- WebAssembly for both halves under one build: the verbs' work moved into `RicesTax.Core`; `RicesTax.Api` is the export table and dispatcher; `ricestax gen` writes the wasm entry module, its cabal file, `npm/api.mjs`, and `npm/index.d.ts` from that table; `tools/wasm.sh` builds core and page with GHC's wasm backend through cabal, run as `stack build --exec tools/wasm.sh`; `npm/` carries the launcher on Node's own WASI, the pay server, and `ricestax` for Node. canon's git calls go through a replaceable runner the launcher supplies
- The three verbs: `ricestax assess` determines what is owed and records the run, `ricestax pay` is the page, and `ricestax audit` proves the tax is paid, failing on open, stale, uncommitted, unrecorded, or expired rows, with `--json` for CI. canon's files are the only format: the runtime moves into `canon.yaml`, the runs into `canonical_runs.yaml`, and `rices-tax.yaml` and `mutation_runs.yaml` are retired
- Exemptions: `canonical_exemptions.yaml` declares a subject not owed until a version, with reason and kinds; assess counts exempt rows apart, pay folds them into an Exempt section with an "Exempt this subject…" form and a Lift button, and audit honours them until they expire
- The wasm spike: canon's library compiles on the wasm32-wasi toolchain once grammatical-parsers is vendored under a plain build type, which is what the npm packaging of `DEC-npm-packaging` needs first
- assess refuses rows for a file that changed since the run, and a mutant's before-text comes from the report's recorded lines rather than the current file, so an edit after the run cannot change identities
- "Copy mutation" on every mutant card and row: the whole block as plain text, header, diff, rules with sources, probe reading, and the definition, with a moment's confirmation on the button
- Speed: the server gathers once and holds the payload, answers a decision with the changed row, serves definitions on demand and rule sources once, and gzips the wire; the adapter's ordinal, sibling-reading, and binding-reading lookups are indexed rather than scanned; the page applies a decision on the click, shows twenty cards at a time, and renders a collapsed row's body only when opened
- Rice's Tax mutates itself first: a sydtest corpus of ten rules over the identity hash, the adapter's chunking, coverage and gap words, and the model's dispositions, each citing a requirement; the `mutation` flag instruments the library with the sydtest-mutation plugin; `tools/mutate.sh` runs the driver natively and records the run; `rices-tax.yaml` names this project's own runtime
- The How queue: the sydtest-mutation adapter reads wavelet's report, augmented manifest, run facts, and probe observations, names each mutant as wavelet does, lands it on a canon unit, and classifies coverage gaps as work; `rices-tax ingest` writes the rows and `rices-tax import-records` migrates wavelet's decided headings; the page shows wavelet's mutant card whole, with the diff, the rules that looked and missed, the probe readings, gap rows, the zoom, and wavelet's four verdicts; `rices-tax.yaml` names a project's runtime; each row names the run it was decided against and `mutation_runs.yaml` records every run; a URL hash opens a queue
- `rices-tax review`, the native server over canon that serves the page, answers `GET /obligations`, and rewrites one vetting file on `POST /decide`, logging each decision it receives
- The Why queue as the first working page: cards with the comment tinted above its code, cited decisions and references by title, the signer from git blame, a sticky decide bar with note, revisit version, and the words good, bad, and deferred; a subject switcher per ledger file; rows for what was decided before the page loaded; the What and How tabs saying what they wait for. Its look follows wavelet's mutation review page
- `RicesTax.Wire`, the types both sides share, with aeson instances on the server and miso instances on the page
- The vetting ledger as canon's new directory layout, `canonical_vetting/`, decided as `DEC-subject-granularity` and `DEC-why-ledger-in-canon`
- The founding model: an obligation is what a machine raised and cannot decide, with a kind, an identity, a subject, the digests it was judged against, a verdict from the kind's own words, an optional argument, and a sign-off read from git; `RicesTax.Model` states it in types
- Three review queues, Why, What, and How, with Who, When, and Where derived and raising nothing; mutation review is a subset of How
- The decisions ledger recording every founding choice, and six open decisions with a revisit version
- The review pages are Haskell compiled to WebAssembly with miso on the GHC wasm backend, recorded as `DEC-ui-frontend`; the `web/` package builds a first page that renders the kinds and their words from `RicesTax.Model`
- The Haskell dialect vendored from canon at commit f639753 so canon checks this project's own source
