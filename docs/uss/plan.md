# All-Together-Now — USS saga plan

These steps use agentrail format: slug, task_type and deliverables. They are
**not** loaded into `.agentrail/` yet, because the `dashboard-prs` saga is still
active at step 2. Start this saga after it completes, or interleave the steps
explicitly.

Each step: `cargo clippy --workspace -- -D warnings`, `cargo test --workspace`,
docs updated (`docs/usage.md`, `docs/atn-cli.md`, `docs/status.md`).

## Saga `uss-contracts` (master plan M1, then M4–M5)

| # | Slug | Item | task_type | Deliverables | Acceptance |
|---|---|---|---|---|---|
| 1 | `agent-uid-and-version` | A1, A9 | axum-sse-server | uid in config, spec and API; `.atn/server-id`; `GET /api/version` | Round-trip test: uid survives save and reload; old agents.toml loads |
| 2 | `ui-deep-links` | A3 | yew-component* | Hash router in static UI (`#agent=`, `view=solo`) | Playwright smoke: open `/#agent=alice&view=solo` and alice is focused |
| 3 | `bind-and-token` | A7 | axum-sse-server | `ATN_BIND`, `ATN_TOKEN`, optional `ATN_TLS_CERT`/`KEY`, CORS tightening, atn-cli support | 401 without the token; existing tests pass with no token set |
| 4 | `detach-mode` | A5 | rust-pty-integration | `?mode=detach`, CLI and UI option | Integration test with fake ssh: detach does not send `kill-session` |
| 5 | `utility-ptys` | A6 | rust-pty-integration | `kind = utility`, watchdog/markers off, auto-remove, hidden from graph | Test: a utility PTY never gets Ctrl-C from the watchdog |
| 6 | `state-events-and-summary` | A4, A2 | axum-sse-server | `/api/agents/events` with cause; summary view | SSE test sees `running → awaiting_human_input` with `cause=marker` |
| 7 | `autosave` | A8 | axum-sse-server | `ATN_AUTOSAVE` debounced save | Restart test re-creates runtime agents |

\* The static UI is HTML/JS, not Yew; the task type is the closest existing one.

**Order rationale.** Steps 1–2 unblock devctl M1, which lists and switches to
ATN agents. Step 3 must land before devctl reaches ATN across machines (M4).
Steps 4–7 serve M4–M5.

## Later (M9)

| Slug | Item |
|---|---|
| `external-session-tiles` | A10: panel reading devctl REST |
| `novnc-tile` | A10: embedded noVNC tile |

## Explicitly not in ATN

A global session registry, host or GPU inventory, browser-tab tracking, MCP for
the fleet, or replication. Those belong to `sw-dev-control`.
