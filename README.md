# Skills for Builders

[![skills.sh](https://skills.sh/b/itsbaohua/skills)](https://skills.sh/itsbaohua/skills/pre-archive)
[![GitHub release](https://img.shields.io/github/v/release/itsbaohua/skills)](https://github.com/itsbaohua/skills/releases)
[![MIT license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Small, practical [Agent Skills](https://agentskills.io/) for people who build.

These skills help agents do the quiet work that separates a plausible result
from a finished one. They are portable, composable, easy to inspect, and
designed to work across models and agent harnesses.

## Why this matters

Long-running agent work degrades in predictable ways:

- context compression hides corrections, failures, and approval boundaries
- a passing proxy check gets mistaken for real acceptance
- decisions and lessons disappear with the conversation
- linked workers or tasks finish without being integrated
- temporary files, processes, branches, and worktrees outlive their task

`pre-archive` turns closure into a deliberate verification step. It recovers
the finish line, resolves meaningful follow-up, externalizes durable state when
needed, restores hygiene, and only then allows the conversation to close.

## Install

```sh
npx skills@latest add itsbaohua/skills
```

Install `pre-archive` directly for selected agents:

```sh
npx skills@latest add itsbaohua/skills \
  --skill pre-archive \
  --agent codex claude-code
```

The installer supports Codex, Claude Code, Cursor, and many other agents. It can
manage a canonical copy with symlinks or copy the files when needed.

Update an installed copy with:

```sh
npx skills@latest update pre-archive
```

## Try it without installing

```sh
npx skills@latest use itsbaohua/skills@pre-archive
```

Then invoke the skill in your agent with a phrase such as:

```text
/pre-archive
audit before close
is this safe to archive?
pre-archive with a short summary
```

Slash-command support depends on the harness; the natural-language phrases are
the portable interface.

## Skills

| Skill | What it does |
| --- | --- |
| [`pre-archive`](skills/pre-archive/SKILL.md) | Audits completed work before a task or conversation is archived. |

### `pre-archive`

The skill checks:

- the original finish line, corrections, approvals, and acceptance evidence
- context compression against durable sources of truth
- linked threads, tasks, goals, workers, or pull requests when exposed
- meaningful follow-up and reusable lessons
- handoff, decision, and evidence artifacts when continuity requires them
- task-owned files, processes, ports, branches, and worktrees
- the real acceptance surface rather than a convenient proxy

When the audit passes, it uses a guarded two-turn handshake:

```text
Assistant: Sayonara
User: bye
Harness: archives or closes the current conversation
```

A greenlight selects a fresh phrase from a small farewell pool and avoids
repeating the most recent visible selection. A casual farewell cannot trigger
automatic closure. The transcript must prove an explicit archive audit, a
valid greenlight, and the user's immediate exact `bye` or `goodbye`
acknowledgement.

If the user asks for a review first, the skill can return a concise
`Pre-archive: GREENLIGHT` summary and still end with an approved farewell.

If the harness cannot archive safely, the skill gives the precise manual step
instead. It never substitutes deletion, discard, or an ambiguous close action.

## Durable artifact hooks

`pre-archive` updates existing project-owned records first. When a long or
multi-session task needs continuity and no stronger source of truth exists, it
can use the included templates:

- [`HANDOFF.template.md`](skills/pre-archive/assets/templates/HANDOFF.template.md)
- [`DECISIONS.template.md`](skills/pre-archive/assets/templates/DECISIONS.template.md)
- [`EVIDENCE.template.md`](skills/pre-archive/assets/templates/EVIDENCE.template.md)

The skill creates only the artifact justified by the task. It does not scatter
all three files into every project.

## Compatibility

| Capability | Requirement |
| --- | --- |
| Core closure audit | A harness that can load standard `SKILL.md` files |
| Artifact creation | Filesystem access and permission to update the project |
| Linked-work inspection | A harness API exposing relevant tasks, threads, goals, workers, or pull requests |
| Automatic archive | Per-turn skill activation plus a documented history-preserving archive/close action |
| Safe fallback | Always available; the skill reports the exact manual/native step |

No script, model, vendor API, or harness-specific tool name is required by the
skill itself.

## Examples and evaluation

- [Terminal handshake protocol](skills/pre-archive/references/terminal-protocol.md)
- [Behavioral evaluation matrix](evals/pre-archive.md)
- [Worktree closeout guardrails](skills/pre-archive/references/worktree-closeout.md)
- [Hygiene safety guardrails](skills/pre-archive/references/hygiene-safety.md)

Validate the package and public discovery from the repository root:

```sh
uvx --from 'git+https://github.com/agentskills/agentskills.git#subdirectory=skills-ref' skills-ref validate skills/pre-archive
npx skills@latest add . --list
```

## Project structure

```text
skills/pre-archive/
├── SKILL.md
├── agents/openai.yaml
├── assets/templates/
└── references/
evals/
├── pre-archive.md
CHANGELOG.md
CONTRIBUTING.md
```

The core audit remains in `SKILL.md`. Conditional protocol and safety detail
live in references, output scaffolds live in templates, interface metadata
lives under `agents/`, and behavior is exercised through repository-level
evals.

## Contributing

Focused improvements are welcome. Read [`CONTRIBUTING.md`](CONTRIBUTING.md)
before opening a pull request.

## Versioning

Releases follow semantic versioning. See [`CHANGELOG.md`](CHANGELOG.md) for
behavioral changes and migration notes.

## License

MIT. See [`LICENSE`](LICENSE).
