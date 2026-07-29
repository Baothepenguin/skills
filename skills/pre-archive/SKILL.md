---
name: pre-archive
description: "Audit completed work before archiving or closing it: recover the finish line, inspect linked work, resolve meaningful follow-up, externalize durable state, clean task-owned artifacts, verify the real acceptance surface, and run a guarded goodbye handshake. Use when the user invokes /pre-archive, says audit before close, asks whether the current task/thread/chat/conversation is ready or safe to archive, directly asks to archive or close it, requests a handoff, evidence review, or closeout summary as part of closing, or replies exactly bye/goodbye immediately after this skill's greenlight."
---

# Pre-Archive

Close with evidence, then a handshake. An archive request starts a closure
audit. A clean audit ends with `Goodbye`; only the user's immediate
acknowledgement authorizes a history-preserving archive action.

Keep the audit proportional to the task. Do not create artifacts, inspect
unrelated work, or run broad checks merely because they are available.

## Invocation grammar

A closure invocation exists only when the user explicitly does at least one of
these:

- invokes `/pre-archive` or asks for an audit before close
- asks whether the current task, thread, chat, or conversation is ready or safe
  to archive or close
- asks to archive or close the current task, thread, chat, or conversation
- requests a handoff, evidence review, or closeout summary as part of archiving
  or closing the current work

A casual farewell, a generic request for a summary, or an unrelated handoff
request is not a closure invocation.

## 1. Recover the finish line and context

Inspect the evidence that defines done:

- the conversation, especially corrections, failed attempts, approvals, and
  promised follow-up
- relevant plans, goals, worker handoffs, tool results, durable artifacts, and
  the actual deliverable or live state
- in a repository, its project instructions, branch, status, diff, worktrees,
  and the boundary between pre-existing work and task-owned work
- for a release or external operation, the live result and exact revision when
  exposed

Treat a compressed conversation summary as a navigation aid, not complete
proof. Cross-check it against the source of truth. If missing transcript context
could conceal a material correction, approval boundary, failed validation, or
unfinished promise and no durable source resolves the gap, retain a hold reason
instead of inferring completion.

State only assumptions that change scope, risk, or verification.

Complete this step when the requested outcome, every correction, the acceptance
surface, approval limits, and task-owned artifacts are accounted for.

## 2. Inspect linked work when exposed

When the current task names another thread, task, goal, worker, pull request, or
project—or the harness exposes linked work—inspect only the links that could
affect the finish line.

Read
[`references/multi-thread-closeout.md`](references/multi-thread-closeout.md)
before deciding whether linked work blocks closure.

Do not enumerate unrelated conversations or treat every open item as a blocker.
Linked work blocks closure only when the current task depends on its result,
promised to integrate it, or owns its cleanup.

Complete this step when each relevant link is completed, deliberately handed
off, or represented by an exact hold reason.

## 3. Close meaningful follow-up

Follow-up is meaningful when evidence shows any of these:

- the requested outcome is incomplete or lacks risk-appropriate verification
- a user correction is absent from the deliverable or source of truth
- a failure reveals a repeatable gap that a small guardrail can prevent
- a task-owned temporary artifact, process, branch, or worktree remains
- external state cannot be tied to the intended version
- a linked task or worker still owns required output
- a narrow, durable improvement is directly justified by the task

Resolve safe, reversible, in-scope items. Treat speculative enhancements,
unrelated cleanup, and optional nice-to-haves as non-blocking. When resolution
needs permission, an external mutation, or a material product choice, retain
each exact hold reason and ask at most one concise question that unlocks the
next decision.

Complete this step when every meaningful item is completed or explicitly
represented by a reason the task must remain open.

## 4. Externalize durable state when needed

Prefer files and project systems over chat history when future work depends on
the information. Read
[`references/artifact-integration.md`](references/artifact-integration.md)
when any of these apply:

- context was compressed or important history is no longer directly available
- the task spans sessions, threads, tools, agents, or owners
- another person or fresh agent must resume the work
- material decisions or acceptance evidence are not recorded elsewhere
- the project already requires a handoff, decision log, or evidence record

Pass the write-authorization gate in the reference before creating or updating
anything. A readiness question authorizes the audit, not an artifact mutation.
When authorization exists, update an existing project-owned artifact before
creating a new one.

Create only the artifact justified by the task; do not generate `HANDOFF.md`,
`DECISIONS.md`, and `EVIDENCE.md` as a default bundle. When creation is
justified and project conventions do not provide a format, use the matching
template under `assets/templates/`.

Record relevant artifact paths or durable links in the HOLD report or
greenlight summary. Any audit that creates or updates an artifact must use
summary-mode GREENLIGHT and include the affected path or link in `Artifacts:`
so the user can review the write before acknowledging closure. Preserve history
and avoid duplicating a stronger source of truth.

Complete this step when future work can recover the state without relying on
the closing conversation.

## 5. Preserve the lesson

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
recorded with its ownership and approval boundary.

## 6. Restore hygiene

Inventory task-created scratch files, patches, screenshots, exports, logs,
caches, diagnostics, plans, background processes, listeners, local servers,
branches, worktrees, worker handoffs, deployment clones, and release evidence.

Read [`references/hygiene-safety.md`](references/hygiene-safety.md) before
stopping a process, freeing a port, or removing a non-trivial artifact. If Git
worktrees exist, also read
[`references/worktree-closeout.md`](references/worktree-closeout.md).

Remove or stop an item only after establishing that it is task-owned, no longer
needed, unshared, and contains no unique work or required evidence. Use exact
targets and recoverable cleanup where practical. Preserve unrelated dirty work,
source files, user data, credentials, active logs, durable records, active
plans, unrecorded release evidence, and anything with unclear ownership.

Reinspect the final state. Complete this step when every retained artifact or
process is classified as user-owned, active, or intentionally durable.

## 7. Verify closure

Check the original finish line at the real acceptance surface. Follow the
project's testing policy and use the narrowest critical check for the risk.

Do not substitute a proxy for the promised outcome: compilation is not runtime
acceptance, a preview is not production, a commit is not deployment, a worker
report is not integration, and a summary is not source-of-truth evidence.

A task is ready only when the requested outcome and corrections are complete,
critical state is verified, no needed goal/process/worker remains active, all
unique task work is preserved, authorized task-owned hygiene is complete,
durable continuity exists where needed, and no approval or product decision
remains.

Complete this step with either a proven finish line or explicit hold reasons.

## 8. Choose one terminal state

### HOLD

When any hold reason remains, return:

```text
Pre-archive: HOLD

Still needed: ...
Completed: ...
Artifacts: ...
Hygiene: ...
Verification: ...
Archive: Not ready because ...
Question: ...
```

Omit `Artifacts` when no durable artifact is relevant. Omit `Question` when no
user answer can unblock the task. Reserve `Goodbye` for a proven finish line.

### GREENLIGHT

By default, when no hold reason remains, return this as the entire response:

```text
Goodbye
```

When the user explicitly asks for a summary or review before closure, return:

```text
Pre-archive: GREENLIGHT

Summary: ...
Artifacts: ...
Hygiene: ...
Verification: ...
Archive: Ready

Goodbye
```

Also use this mode after any audit-authorized artifact creation or update.

A valid summary-mode response must conform to this complete grammar:

1. Begin with exactly `Pre-archive: GREENLIGHT`.
2. Include exactly one `Summary:`, `Hygiene:`, `Verification:`, and
   `Archive: Ready` line in that order.
3. Include exactly one `Artifacts:` line with every affected path or link when
   the audit created or updated an artifact. Otherwise include at most one.
   Place it between `Summary:` and `Hygiene:`.
4. End with `Goodbye` as the final non-whitespace line.
5. Include no other fields or prose.
6. State only completed, verified conditions. Do not include a caveat,
   unresolved or unknown state, failure, hold reason, question, next step, or
   unverified claim.

Keep each field concise. If the response cannot satisfy this grammar, return
HOLD instead.

### ACKNOWLEDGED

An acknowledgement is valid only when the transcript proves this sequence:

1. The user turn immediately before the greenlight satisfies the Invocation
   grammar above.
2. This skill completed the audit and the immediately preceding assistant
   response is either:
   - exactly `Goodbye`; or
   - a response that completely conforms to the summary-mode grammar above.
3. The user's entire new message, after trimming surrounding whitespace and
   comparing case-insensitively, is exactly `bye` or `goodbye`.

After a valid acknowledgement:

1. Invoke without further confirmation only a native action documented to
   preserve history and scoped to the current task, thread, chat, or
   conversation.
2. Treat a destructive, delete/discard, or ambiguous close action as
   unavailable. When no eligible action is available or the harness requires
   user interaction, state the limitation and precise native/manual step.

If transcript provenance is missing, the prior greenlight is stale or
malformed, or the user's message contains anything else, begin a normal turn
and require a fresh successful audit before archiving.

Complete the skill in exactly one terminal state: `HOLD`, `GREENLIGHT`, or
`ACKNOWLEDGED`. `ACKNOWLEDGED` ends with either the history-preserving action
invoked or its capability limitation and manual step reported.

When evaluating or troubleshooting these terminal states, read
[`references/transcript-examples.md`](references/transcript-examples.md).
