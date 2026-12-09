# .github

> Initialized with <https://github.com/dracocephalum/dc-agentics>. The
> choices made, and the toolkit commit, are in
> [`.agentics.yaml`](.agentics.yaml); open items are in [`TODO.md`](TODO.md).

The profile and the rules of the Fortrania organization. Its front page is
[`profile/README.md`](profile/README.md), which the host shows for the
organization, and its rules are [`docs/organization.md`](docs/organization.md).

## What is kept here

The organization's own repository. What a visitor to the organization reads
first is kept here, and so is what every repository in it follows when it
is placed and named. Each repository's own rules stay with it.

Documents only: nothing here is built, tested or released.

| Path | Purpose |
|---|---|
| `profile/` | the organization's front page, `README.md` there; shown by the host, so every link in it is a whole address |
| `docs/` | the documents, a folder for each subject once there are several; each folder's `README.md` is its map |
| `docs/rules/` | this repository's own rules for agents; `AGENTS.md` there is their index |
| `agentics/` | the toolkit's rules and templates — managed by the toolkit and replaced whole by a sync; see `AGENTS.md` |
| `.claude/skills/` | Claude Code shims; the toolkit's are replaced by a sync, a shim of the same name included |

## Conventions and rules

`AGENTS.md` is the index. The rules under `agentics/rules/` are the toolkit's
standard for how work is done here: code, tests and dependencies where the
repository has them, pull requests, and review. They are for people as much
as for agents, and a sync replaces that folder whole, so an edit there is
lost. The rules this repository adds are under `docs/rules/`, with
their own index there.

## Licence

Apache License 2.0 — see [`LICENSE`](LICENSE). Copyright 2026 Chris Har.
