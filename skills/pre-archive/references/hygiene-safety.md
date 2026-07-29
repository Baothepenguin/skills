# Hygiene Safety

Read this reference before stopping a process, freeing a port, or removing a
non-trivial task artifact.

## Prove ownership first

Classify each candidate by:

- exact path, process ID, port, branch, service, or worktree
- who or what created it
- whether it is still active or shared
- whether it contains unique work or required evidence
- whether removal is recoverable

Age, location, a familiar name, or an apparently idle state does not prove task
ownership.

## Processes, listeners, and services

Before stopping anything:

1. Identify the process bound to the exact port or resource.
2. Inspect its command, working directory, parent, and owner when exposed.
3. Confirm it was started for the current task and is no longer required.
4. Stop the narrowest target gracefully.
5. Recheck the process or port.

Do not kill by broad name pattern. Preserve shared development servers,
database processes, tunnels, agents, or user-launched applications unless the
task explicitly owns them.

## Files, caches, and diagnostics

Remove only exact task-owned targets. Preserve:

- source files and user data
- credentials and secret stores
- active logs and release evidence
- unreviewed patches or exports
- files with unclear ownership

Prefer recoverable deletion when practical. Do not use unresolved variables,
broad globs, home directories, repository roots, or parent project directories
as destructive targets.

## Branches and worktrees

Treat uncommitted files and unmerged commits as unique work until proven
otherwise. For attached Git worktrees, follow
[`worktree-closeout.md`](worktree-closeout.md).

Delete an exact local task branch only after every wanted commit is reachable
from the intended remote branch or preserved in an approved branch or bundle.
Remote branch deletion is an external mutation and requires explicit task
authority or the project's already-authorized publish workflow.

## Report the final state

Reinspect every changed surface and record:

- what was stopped or removed
- what was intentionally retained and why
- whether the cleanup was recoverable
- any remaining ownership or permission boundary
