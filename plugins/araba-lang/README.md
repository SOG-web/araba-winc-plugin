# Araba

Language support for Araba in Winc: `.ara` and `.aon` recognition (including
`araba.aon`) with a Winc-native grammar, the `araba-lsp` language server,
check/build/run/test commands driven by the `araba` compiler, a
debugger declaration for `araba-dap`, problem matching for compiler output,
and snippets for the final syntax.

## Requirements

The plugin starts `araba`, `araba-lsp`, and (only when debugging)
`araba-dap`. They are looked up in the project's `zig-out/bin` folder first
(`localBin`), then on `PATH`. Build them from the Araba repository:

```sh
zig build                 # zig-out/bin/araba, araba-lsp, araba-dap
zig build lsp             # araba-lsp only
mkdir -p ~/.local/bin
cp zig-out/bin/araba zig-out/bin/araba-lsp zig-out/bin/araba-dap ~/.local/bin/
```

`araba-lsp` and `araba-dap` take no arguments; both speak their protocol
(LSP / DAP) over stdio. The server provides diagnostics, completion,
go-to-definition, references, rename, document symbols, semantic tokens
(owned/borrowed/moved), inlay hints, and document formatting — the same
surface the VS Code and Zed integrations use.

## Loading the plugin

From a checkout of the Araba repository:

1. Enable the modules under **Settings → Modules**: *Language Servers*,
   *Plugins*, and (for debugging) *Debugger*.
2. **Settings → Plugins → Add Plugin → Load Development Plugin**, and pick
   this `editors/winc/` folder.
3. Enable the plugin and approve the programs it requests.
4. Open an Araba project and accept the per-project language-server prompt
   (or turn on *Start Language Servers for All Projects*).

Validate a change to the manifest with:

```sh
winc plugin check editors/winc                  # authoritative validator
python3 tools/winc_plugin_check.py              # stdlib CI gate (no Winc needed)
winc plugin pack editors/winc                   # writes araba.lang-0.1.0.zip
```

## Commands

| Command | What it does |
| ------- | ------------ |
| Araba: Run File | Saves the current `.ara` file and runs `araba run <file>` in the terminal, from the file's folder. Toolbar button and `ctrl+alt+n` in Araba files; also in the file, tab and editor menus. |
| Araba: Check File | Saves the current `.ara`/`.aon` file and runs `araba check <file>` in the terminal. In the file, tab and editor menus. |
| Araba: Check Package | Saves all files and runs `araba check` in the background, in the project folder. Needs `araba.aon` in the project folder; folder menu and toolbar button. |
| Araba: Build Package | Saves all files and runs `araba build` in the background, in the project folder. Folder menu. |
| Araba: Build and Run Package | Saves all files and runs `araba build run` in the terminal, in the project folder. Folder menu. |
| Araba: Test Package | Saves all files and runs `araba build test` in the terminal, in the project folder. Folder menu and toolbar button. |

Compiler output is matched to locations: the `error[AXXXX]: ...` headline
plus the `--> file:line:column` location line becomes a problem you can jump
to (the plugin's `araba` problem pattern). In-editor diagnostics with full
messages come from `araba-lsp` regardless.

## Debugging

The plugin declares an `araba` debug adapter type backed by `araba-dap`.
Add a project debug configuration in `.winc/run.json` pointing at the built
executable (the adapter needs a binary, not a `.ara` file):

```json
{
  "debug": [
    {
      "name": "Araba: Debug app",
      "type": "araba",
      "request": "launch",
      "build": "araba build",
      "program": "out/bin/app",
      "stopOnEntry": true
    }
  ]
}
```

Adjust `program` to the artifact your package builds. Build with debug
info (`--emit-debug-info`, the default for `araba build`) for stepping and
locals; the `debugger` launch argument (`gdb`/`lldb-dap`) or the
`ARABA_DEBUGGER` environment variable selects the backend engine. Variable
editing is not offered by `araba-dap` (see `docs/build/debugging.mdx`).

## Snippets

`snippets/araba.json` expands `fn`, `pubfn`/`pfn`, `test`, `struct`, and
`if` in Araba files (also via **Insert Snippet…**, `Ctrl+J`).

## Formatting

Format Document and format-on-save run through the language server
(`textDocument/formatting` / range formatting), the same printer as
`araba fmt`, for both `.ara` and `.aon` documents. Turn on
**Settings → Formatting → Format** for format-on-save.

The plugin deliberately declares no external formatter even though
`araba fmt --stdin` exists (OLA-2821): a Winc formatter entry is one command
per language and cannot dispatch `.aon` literal data differently from
`.ara` source, while the server routes by file path. If you prefer the
external command for `.ara` files, set it yourself in the user config
(`format.commands`: `"araba": "araba fmt --stdin"`) and keep
`format.onSaveExclude` in mind for `.aon`.

## Known limits

- Binaries must be on `PATH` or in the project's `zig-out/bin`. There is no
  per-machine binary-path setting (the server command cannot reference one
  reliably); remote/WSL hosts need the tools installed there too.
- Package commands require `araba.aon` in the project folder; packages in
  subfolders are not detected. Single files work anywhere via Run File /
  Check File.
- The grammar (`grammars/araba.syntax`) is a port of the VS Code TextMate
  patterns and Zed highlight captures to Winc's limn DSL, gated against the
  keyword table in `docs/language-reference/surface.mdx`. Keyword sync is
  enforced in CI (`tools/winc_plugin_check.py`); full visual verification
  in the GUI is a manual pass (load the dev plugin, open a project, walk
  diagnostics/completion/hover/format/debug once).
- Publishing to the Winc Registry is prepared (id `araba.lang`, semver,
  LICENSE/README/CHANGELOG) but not yet submitted: registry CI must fetch
  the pinned source commit, which requires this repository to be public.
