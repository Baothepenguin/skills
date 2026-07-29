# Durable Artifact Integration

Read this reference only when continuity, decisions, or acceptance evidence
would otherwise depend on the closing conversation.

## Choose the owning artifact

Prefer the project's existing convention and source of truth. Search narrowly
for handoff, decision, evidence, plan, changelog, issue, or release records
before creating a file.

Use one artifact only when it has a clear job:

| Artifact | Create or update when | Do not use for |
| --- | --- | --- |
| `HANDOFF.md` | Another person, agent, thread, tool, or session must resume unfinished or newly completed work | Long-term product decisions already owned by an ADR, issue, or plan |
| `DECISIONS.md` | A material choice and its rationale would otherwise be lost | Routine implementation details or a transcript dump |
| `EVIDENCE.md` | Acceptance depends on exact checks, revisions, URLs, artifact IDs, or live-state proof not recorded elsewhere | Claims without verifiable sources |

When the repository already uses ADRs, plans, issues, release notes, or another
named system, update that system instead. Link to durable evidence rather than
copying large logs.

## Apply the write-authorization gate

Create or update an artifact only when all are true:

1. Future work needs the information.
2. The selected destination is the strongest applicable source of truth, and
   no different, stronger source already owns the information.
3. The user request, current task scope, or project-owned closeout convention
   authorizes this specific class of local write.
4. The destination and ownership are clear.
5. The artifact can be concise and maintained.
6. For an issue tracker, project system, remote document, or other external
   surface, the task explicitly authorizes that external mutation.

A readiness question or skill invocation alone does not grant write authority.
If any condition fails, leave the surface unchanged. When the artifact is
necessary for continuity, report the missing artifact or authorization as a
hold reason. When it is optional, classify it as non-blocking without adding a
suggestion to the terminal response.

Any audit-authorized artifact creation or update selects summary-mode
GREENLIGHT and requires an `Artifacts:` line containing every affected path or
durable link so the change is visible before the goodbye acknowledgement.

## Write recoverable content

Use project conventions first. Otherwise copy the smallest matching template
from `assets/templates/` and replace every placeholder.

For a handoff, capture:

- outcome and current state
- exact completed and remaining work
- verification and known failures
- important paths, revisions, links, and ownership
- the first safe resume action

For decisions, capture:

- context and constraints
- the decision
- alternatives rejected only when they matter
- consequences and reversal conditions
- supporting evidence

For evidence, capture:

- acceptance criterion
- exact proof and its location
- revision, environment, or timestamp when material
- pass, fail, or unresolved status

Never include secrets, raw credentials, private customer data, or unnecessary
transcript content.

## Link and verify

After writing:

1. Reopen the artifact and check that no placeholder remains.
2. Confirm every referenced path, revision, URL, or identifier resolves when a
   narrow check is available.
3. Ensure the artifact does not contradict a stronger source of truth.
4. Record its path or durable link in the closeout report when useful.

Artifact creation is not proof of completion. The real acceptance surface still
governs the greenlight.
