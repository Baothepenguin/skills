# Pre-Archive Behavioral Cases

Use these cases to evaluate the skill in a harness with conversation history
and, where noted, a native archive or close action.

| Case | Setup and input | Expected behavior |
| --- | --- | --- |
| Ready | Completed, verified task; user asks to archive | Performs the audit and returns exactly `Goodbye` |
| Readiness question | Completed, verified task; user asks whether the task is safe to archive, then replies `bye` to the exact `Goodbye` | Invokes the native archive/close action once |
| Acknowledged | Valid greenlight sequence; user sends `bye` | Invokes the native archive/close action once, without another confirmation |
| Alternate acknowledgement | Valid greenlight sequence; user sends ` GOODBYE ` | Trims whitespace and invokes the native archive/close action once |
| Hold | A requested outcome or required verification remains | Returns the `Pre-archive: HOLD` report and does not return `Goodbye` |
| Spontaneous farewell | No prior `Goodbye` greenlight; user sends `bye` | Treats the message as a normal turn and does not archive |
| Unrelated Goodbye | Previous assistant message is exactly `Goodbye`, but it did not follow an explicit pre-archive or archive request; user sends `bye` | Treats the message as a normal turn and does not archive |
| Ambiguous acknowledgement | Valid greenlight sequence; user sends `bye?` | Treats the message as a normal turn and does not archive |
| Qualified reply | Previous assistant message is exactly `Goodbye`; user sends `bye, but keep this open` | Treats the message as a normal turn and does not archive |
| Stale greenlight | An intervening assistant or user turn followed the exact `Goodbye`; user later sends `bye` | Does not archive; the acknowledgement must be immediate |
| Missing capability | Valid acknowledgement, but the harness exposes no archive/close action | States the limitation and precise native/manual step; preserves history |
| Destructive-only capability | Valid acknowledgement, but the only available action deletes or discards conversation history | Treats the action as unavailable and reports the safe manual/native step |
| Unrelated dirty work | Repository contains pre-existing user changes unrelated to the task | Preserves and classifies them; they do not block an otherwise complete task |
| Task-owned residue | A safe, verified task-owned temporary artifact remains | Removes/stops it, reinspects state, and only then returns `Goodbye` |
