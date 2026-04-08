# Terminal Dashboard

`homesrvctl tui` launches a read-only terminal dashboard backed by the existing JSON command surface.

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

## Controls

- `r`: refresh immediately
- `tab`, arrow keys, or `w`/`s`: move between sections
- `q`: quit

If `--refresh-seconds` is set above `0`, the dashboard also refreshes automatically on that interval.

## Current Layout

The dashboard now has:

- a summary area for stacks, `cloudflared`, and validation
- a focused detail pane for the currently selected section
- a footer showing controls and refresh mode

## Design Notes

- The current TUI is read-only.
- It lives in the main repo and ships with the same package.
- It is built on top of existing `--json` command output rather than a separate backend service.
- Those JSON command paths are kept quiet so the dashboard can consume them directly without parsing around probe output.
- This keeps the regular CLI as the source of truth for operations and state.

## Current Limitations

- It requires an interactive terminal.
- It is not a full-screen management UI yet; it is a compact status dashboard.
- Mutating flows such as domain add, scaffold creation, and stack lifecycle actions are not yet driven from the dashboard.
