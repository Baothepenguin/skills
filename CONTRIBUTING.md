# Contributing

Thanks for helping improve Skills for Builders.

## What belongs here

Prefer contributions that make a skill more predictable, portable, safe, or
easier to evaluate. Keep changes focused and evidence-backed.

Good contributions include:

- a realistic failure case with a matching guardrail or eval
- clearer trigger language that improves discovery
- a narrower, safer workflow
- a reusable reference or template that removes repeated work
- compatibility fixes that preserve harness-agnostic behavior

Avoid:

- framework-sized orchestration
- vendor-specific tool names in core instructions
- speculative features without a concrete use case
- duplicate documentation
- scripts or dependencies when concise instructions are sufficient

## Structure

- Keep essential procedure in `SKILL.md`.
- Put conditional guidance in `references/`.
- Put files intended to be copied into user projects in `assets/`.
- Add or update behavioral cases under `evals/`.
- Keep each reference one link away from `SKILL.md`.

## Validate

Run from the repository root:

```sh
uvx --from 'git+https://github.com/agentskills/agentskills.git#subdirectory=skills-ref' skills-ref validate skills/pre-archive
npx skills@latest add . --list
git diff --check
```

For behavioral changes, add the smallest eval that would have caught the prior
failure. Verify that HOLD and GREENLIGHT remain mutually exclusive and that a
casual farewell cannot trigger archive.

## Pull requests

Explain:

- the concrete problem
- why the current skill allows it
- the smallest change that fixes it
- the validation performed

Do not include secrets, private transcripts, customer data, or generated
artifacts unrelated to the contribution.
