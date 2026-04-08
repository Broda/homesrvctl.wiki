# Terminal Dashboard

`homesrvctl tui` launches a terminal dashboard backed by the existing JSON command surface.

The Textual app uses `Home Server Controller` as the human-readable title at the top of the screen.

The current implementation is transitional. The project roadmap now treats Textual as the long-term implementation for `homesrvctl tui`, with the current curses-based dashboard kept only until the first Textual dashboard reaches parity.

`homesrvctl tui` now launches the Textual app path. After upgrading, reinstall the package or refresh the local dev venv so the Textual dependency is available.

## Launch

```bash
homesrvctl tui
```

Optional timed refresh:

```bash
homesrvctl tui --refresh-seconds 5
```

## Current Scope

The first dashboard is intentionally small. It shows:

- stack summary from `homesrvctl list --json`
- `cloudflared` runtime and config summary from `homesrvctl cloudflared status --json`
- validation summary from `homesrvctl validate --json`
- stack actions for the selected hostname on the stacks section

## Controls

- `r`: refresh immediately
- `tab`, arrow keys, or `w`/`s`: move between sections
- `a` / `d`: move between stacks when the stacks section is selected
- `i`: run `homesrvctl site init <hostname>` for the selected stack
- `g`: run `homesrvctl doctor <hostname>` for the selected stack
- `u`: run `homesrvctl up <hostname>` for the selected stack
- `t`: run `homesrvctl restart <hostname>` for the selected stack
- `x`: run `homesrvctl down <hostname>` for the selected stack
- `q`: quit

If `--refresh-seconds` is set above `0`, the dashboard also refreshes automatically on that interval.

## Current Layout

The dashboard now has:

- a summary area for stacks, `cloudflared`, and validation
- a focused detail pane for the currently selected section
- a stack action surface for the selected hostname
- a footer showing controls and refresh mode

## Design Notes

- It lives in the main repo and ships with the same package.
- It is built on top of existing `--json` command output rather than a separate backend service.
- Those JSON command paths are kept quiet so the dashboard can consume them directly without parsing around probe output.
- This keeps the regular CLI as the source of truth for operations and state.
- The roadmap now treats Textual as the replacement path for this UI rather than growing the current curses renderer indefinitely.

## Current Limitations

- It requires an interactive terminal.
- It is not a full-screen management UI yet; it is a compact status dashboard.
- Domain mutation and scaffold creation flows are not yet driven from the dashboard.
