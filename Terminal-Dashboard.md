# Terminal Dashboard

`homesrvctl` with no arguments, and `homesrvctl tui`, both launch the current Textual terminal dashboard in an interactive terminal. In non-interactive shells, bare `homesrvctl` prints normal command help instead.

The dashboard is not a second backend. It still drives the shipped CLI and JSON command surface underneath.

## Launch

```bash
homesrvctl
```

```bash
homesrvctl tui
```

Optional timed refresh:

```bash
homesrvctl tui --refresh-seconds 5
```

## Current Scope

The current Textual TUI includes:

- top summary cards for stacks, `cloudflared`, validation, and bootstrap state
- a unified left control pane with `Tools` above `Stacks`
- a focused right detail pane
- a fixed action button strip in the detail pane
- cached last-action detail for stack and tool actions
- guided menus and confirmations for lower-frequency actions
- keyboard and mouse support on the main dashboard and prompt flows

## Supported Actions

Global creation flows can launch from anywhere in the dashboard:

- `b` or `Create` for new stack scaffolding

The global `Create` flow now handles apex-domain onboarding implicitly: if you enter a bare hostname such as `example.com`, the TUI auto-runs `domain add --restart-cloudflared` before scaffold creation. Subdomain creation remains scaffold-only.

Focused stacks can launch:

- `site init`
- `app init`
- `up`
- `down`
- `restart`
- `cleanup`
- `doctor`
- `domain add`
- `domain repair`
- `domain remove`

In the stack list, subdomain stacks render directly under an existing apex-domain stack with an indented dash label, for example `example.com` followed by `- app.example.com`.

Stack detail also includes the latest external HTTPS check. A public 404 is shown as a warning when the tunnel reaches the host but the app or Traefik router returns not found, which keeps it distinct from DNS, tunnel, or local Traefik failures.

After a focused stack action completes, the TUI refreshes the dashboard snapshot and reloads the selected stack detail/status probes automatically. For lifecycle actions such as `up`, `restart`, and `down`, it also runs a short follow-up refresh so external HTTPS status can catch up after the stack starts.

Command output shown in TUI detail panes is treated as plain text. This keeps ANSI-colored tracebacks or bracketed output from failed subprocesses from being interpreted as Textual markup.

When a JSON-backed TUI action fails before it can emit JSON, the dashboard surfaces the underlying CLI error text. For example, a failed guided stack creation should show the configuration, Cloudflare, or cloudflared setup problem instead of a generic `invalid JSON output` notice.

Focused tools can launch:

- `config show`
- `config init`
- `tunnel status`
- `cloudflared status`
- `cloudflared setup`
- `cloudflared config-test`
- `cloudflared logs`
- `cloudflared reload`
- `cloudflared restart`
- validation refresh
- bootstrap assessment refresh

## Bootstrap Tool

The dashboard now treats bootstrap assessment as a first-class host tool rather than a separate CLI-only concern.

That means:

- the normal dashboard refresh also loads `bootstrap assess`
- the summary strip now includes a `Bootstrap` card
- the `Bootstrap` tool row renders the current bootstrap state, host support, package/service checks, config/network checks, Cloudflare readiness, issues, and next steps
- the focused action is still assessment-only for now; it refreshes the latest `bootstrap assess` result rather than mutating the host

This keeps fresh-host readiness visible in the same place operators already inspect `Config`, `Tunnel`, `Cloudflared`, and `Validate`.

## Creation Boundary

The current TUI should be treated as fully functional for common local onboarding when it lets an operator:

- create a static site stack
- create an app stack from a shipped template
- onboard an apex domain
- inspect resulting routing and domain state
- run first `up`, `doctor`, `domain repair`, and similar verification actions

Some inputs still remain intentionally CLI-first:

- stack scaffold `--dry-run`
- explicit scaffold `--force` as an up-front prompt, though the TUI does surface overwrite confirmation after a conflicting scaffold run
- template-aware scaffold port overrides such as `app init --port api=8100`

Some broader workflows remain intentionally out of scope:

- bulk or multi-site creation
- remote creation against another host
- generalized form-style config editing

The TUI is still layered over the existing CLI instead of becoming a separate form-builder product.

## Cloudflared Setup Repair

When the focused `Cloudflared` tool detects that the configured ingress file is not writable, the tunnel credentials JSON is not readable from the current user, or the active systemd `--config` path does not match, the detail pane now surfaces that setup state directly.
It also reports whether the current user is in the expected operator groups and whether scoped `cloudflared` restart/reload control is available for non-root domain mutation flows.

The tool pane also exposes a `Fix Setup` action. That runs `homesrvctl cloudflared setup` underneath and keeps the generated repair commands visible in the dashboard.

The current privilege model is explicit:

- the TUI can assess and explain the problem
- the TUI can print exact shared-group migration commands and systemd override content
- the TUI does not prompt for a password or run `sudo` for you

## Detail Pane Readability

Recent polish also tightened the operator-facing detail copy:

- stack detail now shows `compose file: exists` or `does not exist`
- stack detail effective config shows scaffold type for new stacks, such as `site/static`, `app/node`, or `app-wrapper/static`
- effective config shows `has local config: yes/no`
- domain detail shows `repairable` as `N/A`, `yes`, or `no`
- domain detail shows `manual fix required: yes/no`
- Config, Cloudflared, and Bootstrap detail panes normalize booleans, unknown values, and existence states as `yes/no`, `N/A`, and `exists/does not exist`
- repeated checks and command results render in rounded Unicode table layouts; column widths are based on visible text, so color markup does not skew alignment
- DNS records and ingress routes render as stacked key/value record blocks so long hostnames, tunnel targets, and ancillary records do not wrap through table borders
- long repair guidance, next commands, and notes stay as lists so operator commands remain easy to copy and read

## Interaction Model

Keyboard:

- `w` / `s` or arrow keys move through the control pane
- `b` starts the global stack-creation flow
- `n` confirms `domain add` for the focused apex stack
- `p` runs `domain repair` for the focused apex stack
- `m` confirms `domain remove` for the focused apex stack
- `r` refreshes the dashboard
- `Enter` or `o` opens the guided menu for the focused item when applicable
- `q` quits

Mouse:

- summary cards can click-focus their related tool
- control rows are clickable
- modal option lists and confirm prompts are clickable
- detail-pane action buttons are clickable

Keyboard and mouse share the same selected row state. They are additive, not separate navigation modes.

## Current Layout

The current layout is:

- summary strip across the top
- left control pane for navigation
- right operational detail pane
- persistent command/status bar across the bottom

The summary cards are shallow shortcuts. The control pane remains the primary navigation surface.

## Environment Assumptions

- interactive terminal I/O is required
- bare `homesrvctl` falls back to command help when interactive terminal I/O is not available
- the TUI needs the same local runtime access as the CLI commands it launches
- if your local environment has not been refreshed since Textual support landed, reinstall or refresh the venv so the dependency is available
