# Terminal Protocol

Read this reference only after the closure audit has no hold reason or when the
user's entire new message may acknowledge the immediately preceding
greenlight.

## Select a farewell

Select one farewell:

- `Goodbye`
- `Sayonara`
- `See you later, alligator.`
- `Until next time.`
- `Catch you later.`
- `Take care.`
- `Au revoir.`
- `Peace out.`

While prior greenlights remain visible, use every pool entry once before
recycling. Never repeat the farewell from the most recent greenlight. Do not
explain the selection.

## Return GREENLIGHT

By default, return only the selected farewell:

```text
<selected farewell>
```

When the user explicitly asks for a summary or review before closure, return:

```text
Pre-archive: GREENLIGHT

Summary: ...
Artifacts: ...
Hygiene: ...
Verification: ...
Archive: Ready

<selected farewell>
```

Also use summary mode after any audit-authorized artifact creation or update.

A valid summary-mode response must:

1. Begin with exactly `Pre-archive: GREENLIGHT`.
2. Include exactly one `Summary:`, `Hygiene:`, `Verification:`, and
   `Archive: Ready` line in that order.
3. Include exactly one `Artifacts:` line with every affected path or link when
   the audit created or updated an artifact. Otherwise include at most one.
   Place it between `Summary:` and `Hygiene:`.
4. End with the selected farewell as the final non-whitespace line.
5. Include no other fields or prose.
6. State only completed, verified conditions. Do not include a caveat,
   unresolved or unknown state, failure, hold reason, question, next step, or
   unverified claim.

Keep each field concise. Return HOLD instead when the response cannot satisfy
this grammar.

## Validate ACKNOWLEDGED

An acknowledgement is valid only when the transcript proves this sequence:

1. The user turn immediately before the greenlight satisfies the invocation
   grammar in `SKILL.md`.
2. This skill completed the audit and the immediately preceding assistant
   response is either:
   - exactly one farewell from the pool above; or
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
