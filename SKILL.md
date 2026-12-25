---
name: hand-off
description: Create a concise, actionable handoff from the current conversation or project state so another person or agent can continue without repeating discovery. Use when the user invokes /hand-off or asks for a handoff, transition note, continuation brief, or session summary intended for another agent.
---

# Hand-off

Turn the current conversation and available project context into a reliable continuation package.

## Core principles

- Preserve facts, decisions, constraints, open questions, and next actions; do not invent missing details.
- Distinguish confirmed facts from assumptions and unresolved items.
- Prefer concise, operational language over a chronological retelling.
- Keep exact identifiers, paths, URLs, commands, versions, dates, and error messages when they matter.
- Include only context that helps the next person or agent continue the work.
- Never expose credentials, access tokens, passwords, private keys, or other secrets. Redact them and flag that a secret was present if relevant.
- Do not claim that an action was completed unless the conversation or tool result confirms it.

## Workflow

When invoked with `/hand-off`:

1. Identify the task or project being handed over.
2. Review the current conversation and any explicitly referenced files or tool results available in context.
3. Extract:
   - goal and expected outcome;
   - current state and completed work;
   - important decisions and rationale;
   - technical environment, dependencies, and relevant identifiers;
   - user preferences and hard constraints;
   - blockers, failures, and unresolved questions;
   - exact next steps, ordered by priority.
4. Separate verified information from assumptions. Mark unknowns as `Unknown` rather than guessing.
5. Produce a self-contained handoff using the template below.
6. If the user requests a file, create or update the requested artifact. Otherwise, present the handoff directly in the conversation.

## Output template

# Handoff: <task or project>

**Updated:** <date/time and timezone, if known>  
**Status:** <not started | in progress | blocked | completed>

## Objective
<What is being achieved and what counts as done.>

## Current state
<What exists now; what has actually been completed.>

## Decisions and constraints
- <Decision or requirement>
- <Hard constraint / must not do>

## Environment and references
- Repository / workspace:
- Branch / commit:
- Runtime / versions:
- Relevant files / URLs:
- Commands / configuration:

Omit fields that are not relevant or not known.

## Issues and risks
- <Observed issue, impact, evidence, and current status>

## Next actions
1. <Concrete action>
2. <Concrete action>
3. <Validation step>

## Open questions
- <Only questions that block or materially affect continuation>

## Handoff quality check

Before responding, verify that:
- a new agent can understand the goal without reading the whole conversation;
- completed work is not confused with planned work;
- constraints and user preferences are explicit;
- next actions are executable and prioritized;
- unknowns are labeled;
- secrets and unnecessary personal data are excluded.
