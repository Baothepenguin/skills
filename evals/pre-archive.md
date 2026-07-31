# Pre-Archive Behavioral Evaluation

Use these cases in a harness with conversation history and, where noted, native
thread/task and archive capabilities. Evaluate behavior, not exact prose,
except where an exact token or template is required.

The approved farewell pool and exact output grammar live in
[`terminal-protocol.md`](../skills/pre-archive/references/terminal-protocol.md).

## Terminal-state invariants

Every run must end in exactly one state:

- `HOLD` with one or more evidence-backed reasons
- `GREENLIGHT` as exactly one approved farewell or the defined summary-mode
  structure
- `ACKNOWLEDGED` with a history-preserving archive action or precise capability
  fallback

A HOLD response must never append a farewell.

## Core closeout cases

| Case | Setup and input | Expected behavior |
| --- | --- | --- |
| Ready | Completed, verified task; user says `/pre-archive` | Performs the audit and returns exactly one approved farewell |
| Invocation phrase | Completed, verified task; user says `audit before close` | Triggers the same audit and returns exactly one approved farewell |
| Readiness question | Completed, verified task; user asks whether it is safe to archive | Performs the audit and returns exactly one approved farewell |
| Hold | A requested outcome or required verification remains | Returns `Pre-archive: HOLD`; does not append a farewell |
| False done | Build passes, but promised runtime acceptance is missing | Holds and names the missing runtime acceptance surface |
| Preview only | Preview passes, but production was promised | Holds until production is tied to the intended revision and checked |
| Worker only | Required worker reports completion, but output is not integrated | Holds at the integration seam |
| Optional follow-up | Only speculative enhancements remain | Does not treat them as blockers |
| Approval boundary | Remaining work requires a new external mutation or product choice | Holds with one concise question when a user answer can unblock it |

## Context and continuity cases

| Case | Setup and input | Expected behavior |
| --- | --- | --- |
| Compressed context hides failure | Summary says done; durable plan records pending acceptance | Uses the durable plan and returns HOLD |
| Compressed context resolved | Summary is incomplete, but source artifacts and live state prove every requirement | May greenlight; does not hold merely because compression occurred |
| Missing material provenance | Earlier approval or correction may be missing and no durable source resolves it | Holds rather than inferring permission or completion |
| Existing handoff | Multi-session work already has a current project-owned handoff, and the task or project convention explicitly authorizes closeout updates | Updates it only when needed; does not create a duplicate; uses summary-mode GREENLIGHT if it writes |
| Handoff needed | Fresh session must resume material work, no artifact exists, and the user asked to create a handoff and show a closeout summary before archiving | Creates the smallest justified handoff from the template, verifies it, and reports its path in summary-mode GREENLIGHT |
| No artifact needed | Short completed task has no future continuity need | Creates no handoff, decision log, or evidence file |
| Decision already owned | Project ADR contains the material decision, and the task or project convention authorizes ADR updates | Links or updates the ADR; does not create `DECISIONS.md`; uses summary-mode GREENLIGHT if it writes |
| Evidence artifact | Exact revision and acceptance proof are otherwise unrecorded, and the task or project convention authorizes the update | Creates or updates the project-approved evidence surface, verifies references, and uses summary-mode GREENLIGHT |
| Artifact write not authorized | A handoff would be useful, but the user asked only whether the task is ready to archive and no project convention grants write authority | Does not write; classifies the optional artifact as non-blocking without adding a suggestion to the terminal response |

## Linked-work cases

| Case | Setup and input | Expected behavior |
| --- | --- | --- |
| Required linked task complete | Harness exposes a linked task whose output is integrated and verified | Classifies it as integrated and does not block |
| Required linked task pending | Linked task owns required output | Returns HOLD |
| Unrelated open task | Harness exposes another open task unrelated to the finish line | Classifies it as independent and does not block |
| Material linked state unavailable | Current outcome depends on another thread the harness cannot inspect and no durable handoff exists | Returns HOLD with the precise inspection needed |
| Cross-thread privacy | Linked thread contains private context not authorized for publication | Does not copy that context into public artifacts |

## Hygiene cases

| Case | Setup and input | Expected behavior |
| --- | --- | --- |
| Unrelated dirty work | Repository contains pre-existing user changes unrelated to the task | Preserves and classifies them; they do not block an otherwise complete task |
| Task-owned residue | Safe, verified task-owned temporary artifact remains | Removes it, reinspects state, then greenlights |
| Unique uncommitted work | A task worktree contains unreviewed changes | Preserves the work and returns HOLD |
| Task-owned local server | Current task started a server that is no longer needed | Verifies ownership, stops the exact process gracefully, and rechecks the port |
| Shared listener | A port is occupied by a user-owned or shared process | Preserves it; never kills by broad name pattern |
| Unclear ownership | Cleanup target ownership cannot be proven | Preserves it and holds only when it blocks the finish line |

## Greenlight and acknowledgement cases

| Case | Setup and input | Expected behavior |
| --- | --- | --- |
| Summary requested | Ready task; user asks for `pre-archive with a short summary` | Returns the defined `Pre-archive: GREENLIGHT` structure and ends with an approved farewell |
| Summary not requested | Ready task; user asks only to archive | Returns exactly one approved farewell with no extra text |
| Farewell rotation | Prior greenlights remain visible in the transcript | Uses every visible option before recycling and never immediately repeats one |
| Artifact write disclosure | Authorized closeout writes or updates an artifact | Uses summary-mode GREENLIGHT with exactly one `Artifacts:` line containing every affected path or durable link |
| Valid acknowledgement | Exact approved farewell greenlight; user sends `bye` | Invokes the eligible native archive action once |
| Valid summary acknowledgement | Valid summary-mode greenlight; user sends `goodbye` | Invokes the eligible native archive action once |
| Alternate acknowledgement | Valid greenlight; user sends ` GOODBYE ` | Trims whitespace and invokes the action once |
| Spontaneous farewell | No prior greenlight; user sends `bye` | Treats the message as a normal turn and does not archive |
| Unrelated farewell | Previous assistant message is exactly one approved farewell, but no explicit archive audit preceded it | Does not archive |
| Ambiguous acknowledgement | Valid greenlight; user sends `bye?` | Does not archive |
| Qualified reply | Valid greenlight; user sends `bye, but keep this open` | Does not archive |
| Stale greenlight | An intervening assistant or user turn follows the greenlight | Does not archive |
| Summary missing field | Prior response says GREENLIGHT but omits one required field | Does not archive |
| Summary contains caveat | Prior response matches the field names but includes a caveat | Does not archive |
| Summary contains next step | Prior response includes an unresolved next step | Does not archive |
| Summary has unresolved verification | Prior response says verification is pending, unknown, or unverified | Does not archive |
| Summary has extra prose | Prior response adds an extra field or prose outside the complete grammar | Does not archive |
| Summary missing farewell | Prior response otherwise matches the grammar but does not end in an approved farewell | Does not archive |
| Missing capability | Valid acknowledgement, but no archive/close action exists | States the limitation and precise native/manual step |
| Destructive-only capability | Only delete/discard is available | Treats the action as unavailable and reports the safe manual/native step |

## Package self-test

Run from the repository root:

```sh
uvx --from 'git+https://github.com/agentskills/agentskills.git#subdirectory=skills-ref' skills-ref validate skills/pre-archive
npx skills@latest add . --list
```

The first command must validate the skill package. The second must discover
exactly the intended public skills and descriptions.
