# xrm fork of wordcraft

This is `andjil/wordcraft`, a fork of [storytold/wordcraft](https://github.com/storytold/wordcraft) that is
**not** meant to be merged upstream. Branch `main` tracks upstream untouched; branch `xrm-host`
carries the fork's change on top of it and is what gets built.

## What the fork changes

Upstream has its own `?host=parent` bridge in `apps/wordcraft-web/src/host.rs` (ready, open, save, dirty, failed). The fork keeps it and adds a section at the end of that file, marked `xrm host extension`, as in GridCraft: the command channel (`wordcraft:command` → `wordcraft:result`, `host.save`, `host.state`), `protocol` in `ready`, and the save confirmations (document saves ride WordCraft's own save tickets, `AsyncSaves`, so a save counts only when the host confirms it). A few marked lines in the upstream part hand saves to that section, queue the parent's commands and let the bridge work from an opaque (sandboxed) origin; `web.rs` skips the start screen in host mode and calls the bridge's `sync` after each frame.

Nothing else: no asset, no crate below the web app, no behaviour outside `?host=parent`. Without
that flag the app is upstream's.

## Why

The xrm platform embeds the web build in a sandboxed same-origin iframe and stores documents
itself. The bridge lets the page open a file into the editor, receive every file the editor would
download, drive the editor through its own commands (`<app>:command` → `<app>:result`) and confirm
or refuse a stored save (`<app>:saved` / `<app>:save-failed`), which is what a host-driven
autosave needs. The protocol: `docs/craft-host-protocol.md` in the xrm repository (rxrmserver).

## Pulling upstream

From the rxrmserver repository: `scripts/craft/sync.sh fetch`, `rebase [tag]`, `check`, `build`,
`patches`, `push`. The fork touches upstream files only in the few places listed above, so a
rebase conflict can only be there; the fork's part of the bridge is in a separate section of `host.rs`. The bridge uses only the public API the app's own control
channel, CLI and MCP use (`app.run`, the `Services` hooks), the most stable surface the project has.

## Licence and marks

MIT OR Apache-2.0, as upstream. The ArtCraft and wordcraft marks are upstream's trademarks; a build
of this fork must not use them (the build step drops the brand icon).
