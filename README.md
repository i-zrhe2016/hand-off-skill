# hand-off-skill

A small reusable skill for turning a conversation or project state into an actionable handoff.

## Trigger

Invoke with:

```text
/hand-off
```

You can also ask for a handoff, continuation brief, or session summary for another person or agent.

## What it produces

- Objective and completion criteria
- Verified current state
- Decisions, rationale, and hard constraints
- Relevant environment details and references
- Known issues, blockers, and risks
- Prioritized next actions
- Open questions

## Design principles

- Evidence over assumptions
- Actionable over chronological
- Preserve important technical identifiers
- Explicitly distinguish done, pending, and unknown
- Never include credentials or secrets

See [SKILL.md](SKILL.md) for the full instructions and [examples/HANDOFF.md](examples/HANDOFF.md) for an example output.
