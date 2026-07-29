# Multi-Thread and Project Closeout

Read this reference only when linked work is named by the task or exposed by the
harness.

## Establish the dependency

For each relevant link, identify:

- what it owns
- whether the current finish line depends on it
- its live status when exposed
- the expected handoff or integration point
- who owns any remaining action

Use the harness's native thread, task, goal, pull-request, or worker status
surface when available. Prefer a current compact status snapshot over stale
conversation prose.

Do not search every thread or project. Unrelated open work does not block the
current closeout.

## Classify the link

Use exactly one disposition:

- **Integrated** — required output is present in the current source of truth and
  verified.
- **Handed off** — remaining work has a durable owner, state, and resume point,
  and the current task was not required to complete it.
- **Independent** — linked work is unrelated to the current finish line.
- **Blocking** — required output is unfinished, unverified, missing, or not
  integrated.
- **Unknown** — the harness cannot expose enough state to classify a material
  dependency.

`Blocking` and material `Unknown` dispositions require HOLD. A worker's
completion message alone does not prove integration.

## Handle unavailable cross-thread state

When the harness cannot inspect a linked task:

1. Use a durable handoff, issue, plan, commit, or artifact if one exists.
2. Verify the current task's side of the integration independently.
3. Hold only when the missing state is material to the promised outcome.
4. State the exact manual/native inspection needed instead of inventing status.

Do not copy private thread content into public artifacts unless the task
explicitly authorizes it.

## Close linked work safely

Archive, cancel, or mutate another thread only when the current task explicitly
authorizes that exact action and the harness exposes a history-preserving
capability. Otherwise report its disposition and leave ownership intact.
