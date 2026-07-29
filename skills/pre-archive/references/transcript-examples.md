# Pre-Archive Transcript Examples

Use these representative cases when reviewing output quality or debugging a
harness integration. They are intentionally short; the audit itself should use
the task's real evidence.

## Preview success is not production proof

### Before: unsafe greenlight

```text
User: The preview passed. Audit before close.
Assistant: Goodbye
```

The task promised a production deployment, but the transcript proves only a
preview. The greenlight is false.

### After: HOLD

```text
Pre-archive: HOLD

Still needed: Tie the production deployment to the intended commit and check the live URL.
Completed: The pull request preview passed.
Hygiene: No task-owned residue found.
Verification: Preview only; production is unverified.
Archive: Not ready because the promised production acceptance surface has not been checked.
```

## Context compression hides unfinished acceptance

### Before: trusting the summary

```text
Conversation summary: The feature is implemented and checks passed.
User: /pre-archive
Assistant: Goodbye
```

The summary omits an earlier physical-device acceptance requirement. A durable
plan still marks that requirement pending.

### After: recover from the source of truth

```text
Pre-archive: HOLD

Still needed: Complete the required physical-device acceptance pass.
Completed: Implementation and static checks passed.
Artifacts: The project plan records device acceptance as pending.
Hygiene: Unrelated dirty work was preserved.
Verification: Static checks do not prove device behavior.
Archive: Not ready because the durable acceptance plan is incomplete.
```

## A completed worker is not integrated work

### Before: closing on worker status

```text
Linked worker: completed
User: Is this safe to archive?
Assistant: Goodbye
```

The worker produced a branch, but the current project does not contain its
changes.

### After: HOLD on the integration seam

```text
Pre-archive: HOLD

Still needed: Review and integrate the worker branch, then verify the merged behavior.
Completed: The worker finished and preserved its branch.
Artifacts: Worker handoff links the branch and commit.
Hygiene: The worker branch is intentionally retained.
Verification: Worker completion is proven; integration is not.
Archive: Not ready because required output is not in the current source of truth.
```

## Summary-mode greenlight

```text
User: Pre-archive with a short summary.
Assistant:
Pre-archive: GREENLIGHT

Summary: The requested change is merged and live.
Artifacts: EVIDENCE.md links the deployed revision and production check.
Hygiene: Task-owned branch and temporary diagnostics were removed.
Verification: The production URL serves the intended revision.
Archive: Ready

Goodbye
User: bye
Harness: archives the current conversation with history preserved
```

The summary remains reviewable while the final line preserves the explicit
greenlight signal.

## Casual farewell does not archive

```text
User: Thanks, bye for now.
Assistant: See you next time.
```

There was no explicit archive audit, no proven greenlight, and the user's
message was not an immediate exact acknowledgement. The harness must not
archive automatically.
