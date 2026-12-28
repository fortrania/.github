# .github

The profile and the rules of the Fortrania organization: what belongs in it,
how its repositories are grouped, and what they are called.

## Repository layout

| Path | Purpose |
|---|---|
| `profile/` | the organization's front page, `README.md` there; shown by the host, so every link in it is a whole address |
| `docs/` | the documents, a folder for each subject once there are several; each folder's `README.md` is its map |
| `agentics/` | the toolkit's `rules/` and `templates/`; replaced whole by a sync, never edited in place |
| `docs/rules/` | this repository's own rules, once it has any, with their index, `AGENTS.md` |
| `.claude/skills/` | Claude Code shims; the toolkit's are replaced whole by a sync |

## Agent guidelines

Read the linked file **before** acting on a matching request, rather than
working from memory. Each row states *when* it applies; that trigger is what
makes it selectable from a plain-language request.

<!-- agentics:guidelines -->

| When you are | Read |
|---|---|
| Shaping a boundary — where a type lives, what an assembly may reference, wrapping a generated or third-party API, adding a transport or a backend | [`agentics/rules/coding/architecture.md`](agentics/rules/coding/architecture.md) — language-neutral |
| Writing a comment or a document, or unsure whether something belongs in the code or in a document | [`agentics/rules/coding/where-facts-live.md`](agentics/rules/coding/where-facts-live.md) — one home per fact; language-neutral |
| Naming or changing a tool's commands, options, settings keys, or the files and folders it reads and writes | [`agentics/rules/coding/command-line.md`](agentics/rules/coding/command-line.md) — language-neutral |
| Making a change for speed, judging one that may cost speed, or writing a figure about speed into a document or a change description | [`agentics/rules/coding/measuring-speed.md`](agentics/rules/coding/measuring-speed.md) — language-neutral |
| Asking where something goes, how it should be named, or what the other layout looks like | [`agentics/rules/layout.md`](agentics/rules/layout.md) — both modes; then the file it names for the toolchain |
| Starting to build with a toolchain this repository does not list yet | [`agentics/rules/layout.md`](agentics/rules/layout.md), *Adopting a toolchain* |
| Checking a change for secrets, personal data, or local paths, or anything before a first push; or about to name another's product, project, organization or person, or to call one by a role | [`agentics/rules/security-reminders.md`](agentics/rules/security-reminders.md) |
| Adding, upgrading, or replacing a package (any ecosystem) | [`agentics/rules/dependencies.md`](agentics/rules/dependencies.md) |
| Building, committing or publishing what is made from another's code or data, a translation, a port or generated files, where their terms are not a permissive licence | [`agentics/rules/derived-work.md`](agentics/rules/derived-work.md) — settled by the user before anything derived is committed or packed |
| Keeping a copy of another author's programs or tests as they were published, to run them; or changing such work for a run, a seed, a line no compiler takes | [`agentics/rules/saved-copy.md`](agentics/rules/saved-copy.md) — on the user's word for that work; byte for byte, under its own terms; a change that is no correction is a patch kept elsewhere |
| Creating or finding a ticket, or asking which ticket a change is for | [`agentics/rules/change-tracking/change-tracking.md`](agentics/rules/change-tracking/change-tracking.md), then the tracker file it names |
| Starting work on a ticket, naming a branch, publishing the repository, committing, or opening / updating / merging a pull request | [`agentics/rules/source-control/source-control.md`](agentics/rules/source-control/source-control.md), then the host file it names |
| Giving the repository a version, adding or changing a pipeline, publishing a package, changing a version number, or referring to a package built here by a `-ci.` or `-dev` version | [`agentics/rules/delivery/delivery.md`](agentics/rules/delivery/delivery.md), then the toolchain's file and the host file it names — opt-in |
| Adding, naming or starting a check that is not part of the build, benchmarks, a test suite of a standard, a corpus of programs, the tests on another machine; or having a pipeline fetch, or anything publish, a suite of tests or programs that is another's | [`agentics/rules/delivery/checks-on-demand.md`](agentics/rules/delivery/checks-on-demand.md) — a suite that is another's stays on a developer's machine until the repository's owner says otherwise for it |
| Deciding whether repositories belong in an organization of their own, writing an organization's profile or rules, or moving a repository into one or beginning it again there | [`agentics/rules/organization/organization.md`](agentics/rules/organization/organization.md), then the host file it names |
| Reviewing a pull request, a diff, or a set of changes | [`agentics/rules/coding/code-review.md`](agentics/rules/coding/code-review.md) — then the checklist it names for the language of the change |
| Scrubbing, sweeping or auditing this repository for drift or inconsistency — or after any move, rename or restructure | [`agentics/rules/scrub.md`](agentics/rules/scrub.md) |
| Measuring what this repository's documents cost an agent to read, or compacting them | [`agentics/rules/optimize.md`](agentics/rules/optimize.md) — measures unless asked for more |
| Bringing this repository up to a newer version of the toolkit it was initialized with | the toolkit's own `repo/upgrade.md`, operation 2, run from a checkout of dc-agentics; `.agentics.yaml` records the commit this repository came from |
| Finding what exists — which component does what, where something lives | `README.md` here; in a monorepo each category's `README.md` maps its components, and each component's says how to run it |
| Understanding how the pieces fit, or why the code is shaped the way it is | `DESIGN.md` at the root, once it is written — the seams and the reasons; *Root documents* in [`agentics/rules/layout.md`](agentics/rules/layout.md) |
| Starting any source-control action, or asked what this repository's settings and defaults are | [`.agentics.yaml`](.agentics.yaml) — the mode the agent works in (`auto`, `local`, `manual`) and every choice made at initialization |
| Leaving something unfinished, blocked, or undecided — or asked what is still open | [`TODO.md`](TODO.md) — add it there; a remark in a conversation is lost |

The documents above are the substance, for every tool. In Claude Code some
are also invocable through a shim in `.claude/skills/` — `/new`, `/review`,
`/change-tracking`, `/scrub`, `/optimize`, `/upgrade`, `/source-control`,
`/checks` — or
just ask in plain language; each follows the same document. `/review` is the
rules pass and the built-in `/code-review` the bug-hunting pass, and the two
complement each other. `/scrub` is neither: it looks for drift and
inconsistency, and reports rather than fixing.

This block is generated, and a sync rewrites it: the toolkit's rows, then the
rows of every index the `rules.local` folders in `.agentics.yaml` hold
(`docs/rules/AGENTS.md`). A rule of this repository's own is a file under
`docs/rules/` and a row in that index, never a row typed here. Everything
outside the block is this repository's: a row that only points at one of its
own documents, with no rule behind it, goes in a second table right after
the block. A local rule that disagrees with a toolkit rule has no referee:
replace by excluding, amend by saying so in the document — *Precedence* in
[`agentics/rules/layout.md`](agentics/rules/layout.md).

### A question is answered before anything is changed

- **A message that asks** (what do you think, is there a way, would it,
  should we, why) **gets an answer and a recommendation, and no change**: no
  edit, commit, push or ticket. Reading, and a check that changes nothing,
  are fine where the answer needs them.
- **The change starts on a go-ahead**, or where the message itself
  instructs.
- **A message that asks and instructs: the answer comes first, as text,
  before the first change.** Where the answer could alter the work asked
  for, stop there and wait.
- **Unsure which it is: a question.** A round trip costs a minute; a wrong
  change costs the run and its undoing.

<!-- /agentics:guidelines -->

| When you are | Read |
|---|---|
| Naming a repository, a package or a namespace, adding a component or a library, or judging whether something belongs here | the organization's rules, [`docs/organization.md`](docs/organization.md) |

## Conventions

| Thing | Convention | Example |
|---|---|---|
| Directories | lowercase, hyphenated | `proxy-gateway` |
