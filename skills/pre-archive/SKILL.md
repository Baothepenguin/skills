---
name: pre-archive
description: "Audit completed work before archiving: resolve meaningful follow-up, capture durable lessons, clean task-owned artifacts, verify closure, and perform a two-turn goodbye handshake. Use when the user explicitly asks to archive or close the current task, thread, chat, or conversation, asks whether it is safe to archive, or replies goodbye/bye immediately after this skill's Goodbye greenlight."
license: MIT
compatibility: "Works with Agent Skills-compatible harnesses. Automatic closure requires per-turn skill activation and a documented history-preserving archive/close action."
metadata:
  author: baothepenguin
  version: "1.0.0"
---

# Pre-Archive

Close with a handshake. An archive request starts a closure audit. A clean audit
ends with `Goodbye`; only the user's acknowledgement authorizes the harness
archive action.

## 1. Recover the finish line

Inspect the evidence that defines done:

- the conversation, especially corrections, failed attempts, approvals, and
  promised follow-up
- relevant plans, goals, worker handoffs, tool results, and the actual
  deliverable or live state
- in a repository, its project instructions, branch, status, diff, worktrees,
  and the boundary between pre-existing work and task-owned work
- for a release or external operation, the live result and exact revision when
  exposed

State only assumptions that change scope, risk, or verification.

Complete this step when the requested outcome, every correction, the acceptance
surface, approval limits, and task-owned artifacts are accounted for.

## 2. Close meaningful follow-up

Follow-up is meaningful when evidence shows any of these:

- the requested outcome is incomplete or lacks risk-appropriate verification
- a user correction is absent from the deliverable or source of truth
- a failure reveals a repeatable gap that a small guardrail can prevent
- a task-owned temporary artifact, process, branch, or worktree remains
- external state cannot be tied to the intended version
- a narrow, durable improvement is directly justified by the task

Resolve safe, reversible, in-scope items. Treat speculative enhancements,
unrelated cleanup, and optional nice-to-haves as non-blocking. When resolution
needs permission, an external mutation, or a material product choice, retain
each exact hold reason and ask at most one concise question that unlocks the
next decision.

Complete this step when every meaningful item is completed or explicitly
represented by a reason the task must remain open.

## 3. Preserve the lesson

For each material correction or failure, identify:

1. what went wrong
2. why the existing system allowed it
3. the smallest reusable guardrail
4. the closest owning surface

Apply the guardrail only when the evidence is direct, the lesson generalizes,
the change is narrow and reversible, ownership is clear, and a quick meaningful
verification exists.

Prefer the closest enforceable surface: behavior in code or a CLI, then a
validator or actionable error, then a runbook or skill, then the nearest
project-owned instruction file. Explicit invocation authorizes small,
reversible, task-local improvements; the harness's approval and permission
boundaries still govern external writes and one-way actions.

Complete this step when every material lesson is either applied and verified or
recorded as a suggestion with its ownership and approval boundary.

## 4. Restore hygiene

Inventory task-created scratch files, patches, screenshots, exports, logs,
caches, diagnostics, plans, background processes, branches, worktrees, worker
handoffs, deployment clones, and release evidence.

Remove or stop an item only after establishing that it is task-owned, no longer
needed, unshared, and contains no unique work or required evidence. Use exact
paths and recoverable cleanup where practical. Preserve unrelated dirty work,
source files, user data, credentials, active logs, durable records, active
plans, unrecorded release evidence, and anything with unclear ownership.

If Git worktrees exist, read
[`references/worktree-closeout.md`](references/worktree-closeout.md) before
integrating or removing one.

Reinspect the final state. Complete this step when every retained artifact is
classified as user-owned, active, or intentionally durable.

## 5. Verify closure

Check the original finish line at the real acceptance surface. Follow the
project's testing policy and use the narrowest critical check for the risk.

A task is ready only when the requested outcome and corrections are complete,
critical state is verified, no needed goal/process/worker remains active, all
unique task work is preserved, authorized task-owned hygiene is complete, and
no approval or product decision remains.

Complete this step with either a proven finish line or explicit hold reasons.

## 6. Run the goodbye handshake

Choose exactly one state:

### HOLD

When any hold reason remains, return:

```text
Pre-archive: HOLD

Still needed: ...
Completed: ...
Hygiene: ...
Verification: ...
Archive: Not ready because ...
Question: ...
```

Omit `Question` when no user answer can unblock the task. Reserve `Goodbye` for
a proven finish line.

### GREENLIGHT

When no hold reason remains, return this as the entire response:

```text
Goodbye
```

### ACKNOWLEDGED

An acknowledgement is valid only when the transcript proves this sequence:

1. The preceding user turn explicitly invoked this skill, requested a
   pre-archive audit, asked whether the current task/thread/chat/conversation
   was safe to archive, or asked to archive or close it.
2. This skill completed the audit and the immediately preceding assistant
   message is exactly `Goodbye`.
3. The user's entire new message, after trimming surrounding whitespace and
   comparing case-insensitively, is exactly `bye` or `goodbye`.

After a valid acknowledgement:

1. Invoke without further confirmation only a native action documented to
   preserve history and scoped to the current task, thread, chat, or
   conversation.
2. Treat a destructive, delete/discard, or ambiguous close action as
   unavailable. When no eligible action is available or the harness requires
   user interaction, state the limitation and precise native/manual step.

If transcript provenance is missing or the user's message contains anything
else, begin a normal turn and require a fresh successful audit before
archiving.

Complete the skill in exactly one terminal state: `HOLD`, the exact `Goodbye`
greenlight, or `ACKNOWLEDGED`. `ACKNOWLEDGED` ends with either the
history-preserving action invoked or its capability limitation and manual step
reported.
