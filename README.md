# Skills for Builders

[![skills.sh](https://skills.sh/b/itsbaohua/skills)](https://skills.sh/itsbaohua/skills/pre-archive)

Small, practical [Agent Skills](https://agentskills.io/) for people who build.

These skills help agents do the quiet work that separates a plausible result
from a finished one. They are portable, composable, easy to inspect, and
designed to work across models and agent harnesses.

## Install

```sh
npx skills@latest add itsbaohua/skills
```

The installer discovers the available skills and lets you choose where to
install them. To install `pre-archive` directly:

```sh
npx skills@latest add itsbaohua/skills --skill pre-archive
```

## Skills

| Skill | What it does |
| --- | --- |
| [`pre-archive`](skills/pre-archive/SKILL.md) | Audits completed work before a task or conversation is archived. |

### `pre-archive`

A task is not finished just because the last implementation step passed.
`pre-archive` checks the full closeout:

- resolves meaningful follow-up
- captures durable lessons
- cleans verified task-owned artifacts
- checks the real acceptance surface
- confirms that the conversation is genuinely ready to close

When the audit passes, the skill uses a guarded two-turn handshake:

```text
Assistant: Goodbye
User: bye
Harness: archives or closes the current conversation
```

The handshake cannot be triggered by a casual farewell. It requires an
explicit archive, pre-archive, or readiness request, followed by the skill's
exact `Goodbye` greenlight and the user's exact `bye` or `goodbye`
acknowledgement.

If the harness cannot archive safely, the skill gives the precise manual step
instead. It never substitutes deletion, discard, or an ambiguous close action.

## Principles

- **Harness agnostic.** No dependency on a specific agent, model, or tool name.
- **Evidence over appearances.** Completion is checked against the real
  acceptance surface.
- **Safe by default.** User work, history, and unrelated changes are preserved.
- **Small and inspectable.** Standard `SKILL.md` files, Markdown references, and
  no runtime dependencies.

## Evaluation

Behavioral cases in [`evals/pre-archive.md`](evals/pre-archive.md) cover the
greenlight handshake, hold behavior, capability fallback, and accidental-close
boundaries.

## Contributing

Ideas and improvements are welcome through issues and pull requests.

## License

MIT. See [`LICENSE`](LICENSE).
