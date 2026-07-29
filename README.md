# Bao's Agent Skills

Portable [Agent Skills](https://agentskills.io/) for closing the gap between
"the work looks done" and "the work is actually finished."

## Skills

### `pre-archive`

Runs a closure audit before a task, thread, chat, or conversation is archived.
It resolves meaningful follow-up, captures reusable lessons, cleans verified
task-owned artifacts, and checks the real acceptance surface.

When the audit passes, the skill uses a two-turn handshake:

```text
Assistant: Goodbye
User: bye
Harness: archives or closes the current conversation
```

The archive action fires only when the transcript shows an explicit archive,
pre-archive, or readiness request; the assistant's immediately preceding
message was the skill's exact `Goodbye` greenlight; and the user's whole
acknowledgement is exactly `bye` or `goodbye` after whitespace trimming. A
casual farewell cannot close a conversation without that sequence.

If the harness has no native archive or close action, the skill reports the
precise manual step instead. It accepts only an action documented to preserve
history; deletion, discard, and ambiguous closure capabilities are rejected.
Automatic acknowledgement also requires a harness that re-evaluates skill
triggers on each user turn.

## Install

Copy the skill directory into a skills directory supported by your agent. For a
project using the open Agent Skills convention:

```sh
mkdir -p .agents/skills
cp -R skills/pre-archive .agents/skills/pre-archive
```

The package uses only the standard `SKILL.md` format and Markdown reference
files. It has no scripts, dependencies, or harness-specific tool names.

## Evaluate

The behavioral cases in
[`evals/pre-archive.md`](evals/pre-archive.md) cover the greenlight handshake,
hold behavior, capability fallback, and accidental-close boundaries.

## License

MIT. See [`LICENSE`](LICENSE).
