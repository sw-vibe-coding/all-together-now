# All-Together-Now × Universal Session Switcher (USS)

ATN's share of the cross-repository *Universal Session Switcher* effort.
The master documents live in the new repository `sw-dev-control`
(`docs/requirements.md`, `architecture.md`, `design.md`, `plan.md`,
`contracts/atn.md`).

**ATN's role:** *What are my managed agents doing right now, and can I see their
terminals?*

ATN keeps sole ownership of:

- the PTYs it spawns
- the agent state machine
- transcripts
- the terminal UI
- saga, wiki and PR coordination

`sw-dev-control` mirrors ATN agents into its global registry through ATN's
public REST/SSE, and asks ATN to *present* terminals: agent PTYs and ad-hoc
monitors such as `ssh -t hive nvtop`.

ATN does **not** become the global session registry. That was the T2 proposal,
and it was superseded by the new-repo decision. ATN takes no build-time or
runtime dependency on devctl.

| Doc | Content |
|---|---|
| [design.md](design.md) | Design of items A1–A10 |
| [plan.md](plan.md) | Agentrail-ready saga and steps |
