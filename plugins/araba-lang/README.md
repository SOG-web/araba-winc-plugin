# Araba

Language support for Araba in Winc: `.ara` and `.aon` recognition (including
`araba.aon`) with a Winc-native grammar, the `araba-lsp` language server,
check/build/run/test commands driven by the `araba` compiler, a
debugger declaration for `araba-dap`, problem matching for compiler output,
and snippets for the final syntax.

## Requirements

Highlighting, file icons, and snippets work with no binaries installed.
The language server, commands, and debugger additionally need the `araba`
tools, which are not yet available as a public download (the Araba
repository is private); build them from a checkout if you have one:

- `araba-lsp` and `araba-dap` are looked up in the project's `zig-out/bin`
  folder first (`localBin`), then on `PATH`. If they are absent the server
  shows as not found and debugging fails to launch — nothing else breaks.
- Commands start `araba` from `PATH` only (commands have no `localBin`)
  and declare a per-command requirement on `araba`, so a missing compiler
  disables just that command.

Build them from the Araba repository:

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
3. Enable the plugin and approve its `process` permission (shown as any
   program). Winc only activates the debug adapter when that blanket grant
   is approved — approving only the individual `araba*` programs leaves the
   adapter flagged as uncovered on this page. The grant covers exactly the
   commands, server, and adapter declared in `plugin.json`.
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

## File icons

With a Winc build containing [DEEIX-AI/Winc#1941](https://github.com/DEEIX-AI/Winc/pull/1941)
(post-0.3.1030), the plugin contributes the charmed-icons bird set
(`icons/*.svg`, MIT, see the attribution in each file): plain bird for
`.ara`, bird+gear for `.aon`, gear badge for `araba.aon`, padlock for
`araba.lock`, tag for `version.aon`, hammer for `build.ara`. Older Winc
versions ignore `fileIcons` and show their generic glyph.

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

- File icons need a Winc build containing DEEIX-AI/Winc#1941
  (post-0.3.1030); older builds ignore `fileIcons` (validator warning
  only) and show the generic code glyph. The earlier upstream-glyph
  approach (issue #2693 / PR #2694) was closed unmerged in favour of this
  plugin contribution. Icons are the `base` variant from
  [SOG-web/zed-charmed-icons](https://github.com/SOG-web/zed-charmed-icons)
  (MIT; attribution in each SVG). The Run button uses `icons/araba.svg`.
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
## Publishing and the public mirror (read before editing)

**Canonical source is this folder (`editors/winc/` in the Araba repo).**
Agents must never edit the mirror directly.

Because the Araba repository is private and registry CI fetches a pinned
commit, the plugin is mirrored at
<https://github.com/SOG-web/araba-winc-plugin> under
`plugins/araba-lang/`. The Winc Registry registration is
[DEEIX-AI/winc-registry#54](https://github.com/DEEIX-AI/winc-registry/pull/54)
(`plugins/araba.lang.toml` pinning version `0.1.0` to a mirror commit;
merge pending maintainer review at time of writing).

To release a change:

1. Edit and validate here first (`winc plugin check editors/winc`, bump
   `version` in `plugin.json`, add a `CHANGELOG.md` entry).
2. Copy this folder over `plugins/araba-lang/` in the mirror repo and run
   `winc plugin check` there too.
3. Commit in the mirror, then open an update PR to winc-registry with the
   new version and full commit SHA in `plugins/araba.lang.toml`.

Keeping the pin accurate matters: the registry verifies downloaded files
against the pinned commit, so an unmirrored edit here ships nothing, and a
mirror edit that bypasses this folder forks the grammar/manifest history.
