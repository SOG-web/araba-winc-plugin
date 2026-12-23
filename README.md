# Araba for Winc

[Winc](https://winc.si) plugin for the [Araba](https://github.com/SOG-web/araba)
systems programming language: `.ara`/`.aon` registration with a Winc-native
grammar, the `araba-lsp` language server, check/build/run/test commands, an
`araba-dap` debugger declaration, problem matching, and snippets.

## Install

In Winc: **Settings → Plugins → Browse**, install **Araba** (`araba.lang`).
The plugin needs the `araba`, `araba-lsp`, and (for debugging) `araba-dap`
binaries — from a PATH install of Araba, or from the project's `zig-out/bin`
folder when building Araba itself. See
[`plugins/araba-lang/README.md`](plugins/araba-lang/README.md) for commands,
debugging setup, formatting notes, and known limits.

## Source of truth and sync

The canonical source of this plugin is `editors/winc/` in the
[SOG-web/araba](https://github.com/SOG-web/araba) repository. This repository
is its public mirror, created so the
[Winc Registry](https://github.com/DEEIX-AI/winc-registry) can pin and fetch
a commit. Registry releases pin a full commit SHA of this repository
(`plugins/araba-lang/`).

When the plugin changes in the main repository:

1. Copy `editors/winc/` over `plugins/araba-lang/` here.
2. Bump `version` in `plugin.json` and note it in `CHANGELOG.md` there first.
3. Validate: `winc plugin check plugins/araba-lang` (0 errors, 0 warnings).
4. Commit here, then open an update PR to winc-registry with the new
   version and commit in `plugins/araba.lang.toml`.
