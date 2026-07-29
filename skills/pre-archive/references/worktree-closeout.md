# Git Worktree Closeout

Read this reference only when a task used an attached Git worktree or worktree
cleanup is under consideration.

## Establish provenance

Record:

- canonical repository path and remote
- intended integration branch and current remote revision
- task worktree path, branch, owner, and intended disposition
- clean/dirty status of both canonical and task worktrees
- branch tracking and ahead/behind counts against the explicit integration base
- merge base and whether the task HEAD is contained in the intended remote
  branch

Fetch and prune remote refs first when project policy and permissions allow it.
Inspect `git worktree list --porcelain`; a directory's age, size, or recent
activity does not establish that it is canonical.

## Preserve unique work

Treat every uncommitted file as unique until reviewed. Keep canonical and task
dirty work separate when their ownership overlaps.

Integration requires existing task authority. Otherwise preserve the work in an
approved branch or bundle and return a hold reason.

With integration authorized, inspect both the complete base-to-task diff and
commits added to the integration branch since the merge base. Replay task
changes onto the current base and resolve conflicts according to current
behavior. Prefer a reviewed commit-based merge, rebase, or cherry-pick over
copying directories, and keep published history immutable.

A task worktree is preserved when every wanted commit is reachable from the
intended remote branch or is stored in an approved branch or bundle.

## Remove safely

Remove a worktree only when its task is complete or explicitly abandoned, its
working tree is clean, and all wanted work is preserved. Resolve the exact path,
then use:

```sh
git worktree remove <exact-path>
git worktree list --porcelain
```

Do not run `git worktree prune` as routine cleanup. It can remove administrative
records for other missing worktrees. When stale registrations themselves block
the task, first run `git worktree prune --dry-run`, prove every reported record
is task-owned and safe to remove, then prune and reinspect the full worktree
list.

Classify every retained worktree as active or intentionally durable.
