# Changelog

## 0.2.0

- Consolidated permissions to the single bare `process` permission.
  Winc inserts debug adapters only when that blanket grant is approved,
  so the previous per-program entries next to it were redundant and the
  settings page flagged the debugger as uncovered until the generic
  grant was approved. Approving the one `process` permission now covers
  the server, commands, and debugger alike.

## 0.1.0

- Initial release: Araba language registration for `.ara`/`.aon` (including
  `araba.aon`) with a Winc-native limn grammar (`grammars/araba.syntax`,
  keyword-synced with `docs/language-reference/surface.mdx` in CI).
- `araba-lsp` language server declaration with `zig-out/bin` local-bin
  lookup; document formatting (`.ara` and `.aon`) via the server.
- Check/build/run/test commands gated on `araba.aon` packages, with an
  `araba` problem pattern for `error[AXXXX]` / `--> file:line:col` output.
- `araba` debug adapter type backed by `araba-dap`.
- Final-syntax snippets (`fn`, `pubfn`, `test`, `struct`, `if`).
