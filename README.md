<p align="center">
  <img src="assets/icon.png" width="112" alt="TraceCheck icon">
</p>

<h1 align="center">TraceCheck</h1>

<p align="center">
  Draw a state machine with variables, check invariants over <b>all</b> reachable
  states,<br>and get a shortest counterexample trace when one exists.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Blood-0.0.30-4F46E5?style=for-the-badge" alt="Blood 0.0.30">
  <img src="https://img.shields.io/badge/tests-31%20passing-16A34A?style=for-the-badge" alt="31 tests passing">
  <img src="https://img.shields.io/badge/license-MIT-111827?style=for-the-badge" alt="MIT license">
</p>

<p align="center">
  <img src="assets/screenshot.png" width="900" alt="TraceCheck counterexample view: the Idle state highlighted with balance = -5, after withdraw_small then withdraw_bug">
</p>

<p align="center"><i>Counterexample view — diagram, highlighted step, and trace stepper rendered from <code>view.blood</code>'s SVG/text output.</i></p>

Pure Blood core — `src/model.blood` (types, validation, JSON),
`src/expr.blood` (parser/evaluator/effects), `src/explore.blood`
(BFS + traces) — with zero UI imports. `src/editor.blood` (pure canvas
operations on a `Model`) and `src/view.blood` (SVG diagram + trace-stepper
text) are the browser-shell layer; `main.blood` is a CLI entry that loads a
model JSON file, validates it, checks it, and prints the verdict + trace.

## Quickstart (1 minute)

Toolchain: **Blood 0.0.30** (pinned in `package.blood`; pre-alpha, Windows
support is experimental). Install from
<https://github.com/anomalyco/blood/releases> (Windows:
`blood-0.0.30-windows-x86_64.zip`), then:

```sh
blood test            # core suites (or: blood test --engine vm without Clang)
blood run . -- examples/atm.json     # FAIL, 3-step trace ending balance=-5
blood run . -- examples/lockout.json # PASS
```

Exit codes: `0` pass · `1` invariant/range failure (counterexample printed) ·
`2` model/JSON error · `3` inconclusive (cap reached — **never** a pass).

Fix the ATM bug by adding the guard to `withdraw_bug` in `examples/atm.json`:
`"guard": "balance >= 10"` — re-running then prints `PASS`.

## Model format (single JSON file)

```json
{"start":"idle",
 "states":[{"id":"idle","name":"Idle","x":0,"y":0}],
 "vars":[{"name":"balance","kind":"int","min":-100,"max":100,"init":10},
         {"name":"locked","kind":"bool","min":0,"max":1,"init":0}],
 "transitions":[{"id":"t1","from":"idle","to":"idle","name":"withdraw",
                 "guard":"balance >= 5","effects":["balance -= 5"]}],
 "invariants":["balance >= 0"],
 "cap":1000}
```

- `kind` is `"int"` or `"bool"`; ints are bounded by `min..max`, bools are
  `0..1` and evaluate as booleans. `init` outside the range is a model error.
- Transitions are single-step atomic and nondeterministic: every enabled
  transition is explored (BFS, in file order). Effects are `x = e`,
  `x += e`, `x -= e`. An effect landing outside the declared range is a
  failure with a trace. Guards may be `""` (always enabled).
- Expressions: literals, vars, `+ - *`, comparisons, `and`/`or`/`not`,
  parentheses. Precedence (loosest first): `or`, `and`, comparison,
  additive, multiplicative, unary `not`/`-`, atom.
- `cap` bounds explored configurations. Exceeding it reports
  `INCONCLUSIVE` — visibly, never as a pass.

## WebAssembly

Per the Blood FFI guide (`blood guide ffi`), the WASM build is:

```sh
blood build tracecheck.main --target wasm32-unknown-unknown --emit cdylib -o tracecheck.wasm
```

This needs `wasm-ld` (LLVM) on PATH. The pure `view.render_svg` output can be
embedded verbatim by a browser host; live canvas widgets in `ui.web` pull in
the FFI `ui` package (Clang/MSVC) and are isolated behind `editor.blood` /
`view.blood` so the core never depends on them.

## License

MIT — see `LICENSE`.
