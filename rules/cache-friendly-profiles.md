# Cache-friendly profile rules

Each turn, a bot re-reads its profile and the conversation so far. When that prefix is stable, the platform can reuse a cached read, which costs less than building the same context from scratch. When the prefix keeps changing, the cache breaks and you pay again.

Treat the number someone quotes as directional, not a guarantee. The habit still pays for itself: stable instructions, smaller chats, less waste.

## Put standing rules in the profile

The fleet constitution, the bot's mission, and its "does / does not" boundary belong in the profile. They should be identical from turn to turn. Do not paste those rules back into the chat unless you are changing them.

## Edit the profile rarely

A profile is a controlled document. Batch changes. Do not tweak wording every session. An auditor may recommend profile changes; only the owner applies them.

## Keep volatile context out of the profile

The profile is for durable process. It is the wrong place for:

- Rolling logs and status dumps
- Temporary project notes
- Facts that change every week
- Secrets, identifiers, or personal records

Those belong in the conversation, a private store, or a document the bot reads when needed.

## Prefer topic-scoped chats

One long chat that jumps across unrelated topics grows a large, unstable prefix. Starting a fresh chat when the subject changes is an owner habit, not a bot setting, and it is one of the highest-leverage cache habits in a fleet this size.

Related work should still be batched in the same chat so the bot has the context it needs. The goal is cohesion, not a new thread for every sentence.

## Write routines to return the result

A routine that reports a file path, and then expects the owner to go open it, wastes a turn and usually triggers a follow-up. Return the brief, the scorecard, or the draft itself. Point to a file only as a supplement.

## What this is not

This is hygiene, not a reason to strip a bot of the context it needs to be right. A correct answer in one chat is better than a cheap guess in a fresh one. Use new threads when the topic actually changes, not as a ritual.
