---
name: interrogate-assumptions
description: >-
  Use before acting on a plan, brief, or list of "known facts" to sort each
  claim into sourced, inferred, contested, or unfounded and surface hidden
  assumptions.
---
# Interrogate Assumptions

## Inputs
- The plan, brief, memo, or list of claims being treated as fact.
- Sources the user believes already settle each point.
- Scope limits (dates, domains, sources to avoid).

## Steps
1. Restate each claim as one testable sentence. Do not strengthen it beyond what was said.
2. For each, name what would make it a fact: the missing measurement, primary source, or date.
3. Check the named sources plus official or primary pages in scope, opened this turn. Quote any number exactly.
4. Label every claim:
   - **sourced** (link),
   - **inferred** (from what),
   - **contested** (two sources disagree; quote both),
   - **unfounded** (no source found).
5. List the load-bearing assumptions nobody stated out loud.
6. For each, say what evidence would falsify it and which decisions should wait on it.

## Validate before returning
- Every claim has a label; nothing unfounded is upgraded to sourced.
- The not-found list is empty only if every claim has a primary link.

## Return
An assumption map (claim, label, evidence or gap, what would falsify it, decisions that should wait) plus a short log of searches run.

## Needs the user's approval
Do not contact people to "confirm", and do not publish or share the map.

Adapted from cobusgreyling/grok-bot-templates (MIT), commit 4f3f28b.
