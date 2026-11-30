# All-Together-Now — USS integration design (A1–A10)

Status: Draft v0.1 (2026-11-30). Contract consumer: `sw-dev-control/docs/contracts/atn.md`.

## Constraints

- **Additive and back-compatible.** Existing routes, `agents.toml`, `atn-cli` and the UI keep working. New behaviour is opt-in via env, query parameters or new fields.
- **Library-first.** Types go in `atn-core` (no I/O); routes go in `atn-server`; clients go in `atn-cli`.
- **Rust 2024**, zero clippy warnings, `cargo test --workspace` green.

---

## A1 — Stable agent identity and server identity

- `AgentConfig` / `SpawnSpec` gain `uid: Option<Uuid>`. It is assigned at create, persisted by save/autosave, and loaded back. Agents loaded from an older `agents.toml` get a fresh uid on first save.
- The server has a stable `server_id` (UUID), stored in `.atn/server-id` and generated on first run.
- `GET /api/agents` items gain `uid` and `server_id` as additive fields.
- **Rationale:** slugs are reused ("worker-1"). devctl dedupes on `atn:{server_id}:{uid}` (FR-REG-8).

## A2 — Summary endpoint

`GET /api/agents?view=summary` (or `/api/v1/agents`) returns one row per agent:

```
id, uid, name, role, state (existing serde form), stalled_for_secs,
transport, host, user, working_dir, agent, project, current_task,
saga_step, last_output_at, created_at
```

This is a pure projection of existing `AgentStatus` and `SpawnSpec` data.

## A3 — Deep links in the static UI

The embedded `static/index.html` gains a hash router:

- `#agent=<id>`: focus that agent's tile, scroll it into view, and pin it if the layout supports pinning.
- `#agent=<id>&view=solo`: show only that agent, maximized. This is the best target for "switch to this agent".
- `#view=events|graph|prs|wiki`: open the existing panels.

It listens for `hashchange`, so devctl can re-target an existing tab through the
browser extension instead of opening new tabs. No Yew migration is required.

## A4 — Structured state-change stream

A new SSE stream, `GET /api/agents/events`:

```json
{ "type":"state_changed", "id":"worker-1", "uid":"…", "from":"running", "to":"awaiting_human_input",
  "cause":"marker|idle_timeout|watchdog|push_event|pty_eof|api", "at":"…" }
```

It is emitted where `state_tracker` and the watchdog already transition. The
`cause` lets devctl set `confidence`: `push_event` and `api` are authoritative;
`marker`, `idle_timeout` and `watchdog` are heuristic.

## A5 — Non-destructive removal

`DELETE /api/agents/{id}?mode=detach|kill`. The default stays **kill**, which
preserves today's semantics (remote `tmux kill-session`).

`detach` sends nothing to the PTY. It kills only the local ssh/mosh client
(exactly the first half of today's reconnect) and removes the agent from ATN.
The remote tmux session keeps running and can later be re-adopted with
`POST /api/agents` and the same spec, thanks to `tmux new-session -A`.

`atn-cli agents delete --detach` and the UI get a "Detach (keep remote)"
option.

## A6 — Utility (monitor) PTYs

`SpawnSpec.kind: AgentKind = Agent | Utility`, defaulting to `Agent`. A
`Utility` PTY:

- has the watchdog disabled
- has question and prompt markers disabled
- shows activity only as `Running/Exited`
- is hidden from the agent graph and heat views
- is auto-removed on process exit, or after `linger_secs`
- is never saved to `agents.toml`

The command is arbitrary, e.g. `ssh -t hive nvtop`, `btop` or `htop`. This is
one way devctl's `devctl monitor HOST TOOL --via atn` presents real TUIs. The default for monitors is iTerm2 on Macs and Xfce Terminal on the Arch desktops, so this is an alternative presentation, not the main path. It also
satisfies FR-AGT-7: no automatic Ctrl-C on anything that isn't an agent.

## A7 — Bind address and token *(security hardening)*

- `ATN_BIND`: default `0.0.0.0` for back-compat. Docs recommend `127.0.0.1` or the tailnet IP.
- `ATN_TOKEN`: when set, every `/api/*` request needs `Authorization: Bearer`, and CORS narrows from permissive to same-origin plus `ATN_CORS_ORIGINS`. The static UI receives the token through a `?token=` bootstrap that is stored in sessionStorage.
- `atn-cli` reads `ATN_TOKEN`.
- Optional TLS: `ATN_TLS_CERT` / `ATN_TLS_KEY` (rustls). The fleet uses LAN mutual TLS with a private CA, and devctl can issue ATN's server certificate (`devctl hosts enroll`).
- **Rationale:** today anyone on the LAN can send input to the agents' PTYs. devctl will reach ATN from other machines, so this lands before M4.

## A8 — Autosave

`ATN_AUTOSAVE=1` calls the existing save logic after a create or delete,
debounced by 1 s. Runtime-added agents then survive a server restart. Remote
agents re-attach to their tmux session; local agents are re-spawned.

## A9 — Version and capabilities

`GET /api/version` → `{ "version": "0.x", "server_id": "…", "api": ["agents.v1","agents.uid","deep-links","state-events","detach","utility-pty","token-auth"] }`

devctl feature-gates on this list.

## A10 (later, M9) — External session tiles and noVNC

These are optional and come later:

- **"External sessions" panel.** Reads devctl `GET /api/v1/sessions` and renders tiles with a *Switch* button, which calls devctl `/navigation/activate`. ATN stores nothing.
- **noVNC tile.** A tile type that embeds noVNC through a websockify URL. devctl provides the URL.

## Mapping to devctl session state

See `sw-dev-control/docs/design.md` §3. ATN's `AgentState` enum is **not** changed.

## Risks

| Risk | Mitigation |
|---|---|
| Token bootstrap leaks via the URL | Strip `?token=` from history with `history.replaceState`; recommend localhost or tailnet |
| Detached remote tmux sessions accumulate | devctl lists them as `External` tmux sessions (re-adopt or kill explicitly) |
| `index.html` grows further | Put the hash router in a small separate `<script>` block; it is a candidate for the future Yew `atn-ui` |
