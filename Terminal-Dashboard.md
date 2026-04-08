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
- global tool detail for `cloudflared` and validation
- stack actions for the focused hostname in the control pane

## Controls

- `r`: refresh immediately
- `tab`, arrow keys, or `w`/`s`: move through the left control pane
- `i`: run `homesrvctl site init <hostname>` for the focused stack
- `g`: run `homesrvctl doctor <hostname>` for the focused stack
- `u`: run `homesrvctl up <hostname>` for the focused stack
- `t`: run `homesrvctl restart <hostname>` for the focused stack
- `x`: run `homesrvctl down <hostname>` for the selected stack
- `q`: quit

If `--refresh-seconds` is set above `0`, the dashboard also refreshes automatically on that interval.

## Current Layout

The dashboard now has:

- a full-width summary strip across the top with warm status cards for:
  - stacks
  - `cloudflared`
  - validation
- a left control pane that groups:
  - `Tools`
  - `Stacks`
- a unified vertical cursor through the control pane
- a right detail pane that follows the focused tool or stack
- a persistent command/status bar showing focus, available actions, and the latest result
- the standard Textual footer for key hints

## Design Notes

- It lives in the main repo and ships with the same package.
- It is built on top of existing `--json` command output rather than a separate backend service.
- Those JSON command paths are kept quiet so the dashboard can consume them directly without parsing around probe output.
- This keeps the regular CLI as the source of truth for operations and state.
- The roadmap now treats Textual as the replacement path for this UI rather than growing the current curses renderer indefinitely.
- The summary strip is informational only; the left control pane is the actual operational navigation surface.

## Current Limitations

- It requires an interactive terminal.
- It is not a full-screen management UI yet; it is still an early dashboard rather than a full workflow shell.
- Domain mutation and scaffold creation flows are not yet driven from the dashboard.
