# Fleet architecture

This is the operating model behind the fleet. It is written for someone who already understands that an AI assistant is a tool with a blast radius, not a colleague with judgment.

## Layers

The fleet has four layers. Work moves down; accountability moves up.

### 1. Owner

I set intent, approve irreversible actions, and decide when a routine may run. Bots do not get a vote on send, spend, or contact.

### 2. Control plane

Three bots keep the rest of the fleet coherent.

| Bot | Job | What it must not do |
|---|---|---|
| **Chief of Staff** | Intake, routing, constitution enforcement, status back to me | Do a specialist's work; message people; change other bots without approval |
| **Toolbox** | Registry for outside-tool use; quiet, non-waking notes | Wake me; initiate work; hold credentials |
| **DOGE** | Daytime efficiency and setup audits; scorecard to me | Send messages to anyone else; publish; apply changes |

Separating audit from enforcement is intentional. An auditor that can also push changes is not an auditor.

### 3. Domain leads

A lead owns a domain and coordinates the specialists under it. The lead is the default contact for that domain, and it is the bot that decides whether a specialist needs to be pulled in.

Examples in this showcase:

- **Health and Wellness Lead** coordinates fitness and meal-planning specialists. It is a research and coordination role, not a clinician.
- **Cybersecurity Researcher** owns reviews, threat models, and vulnerability triage for apps the fleet helps build.
- **Software Engineer** owns code and implementation work I have explicitly approved.
- **Brand and Web Studio** owns design and site work for small consumer brands, described here only in generic terms.
- **Travel** owns trip research and itinerary drafts.

Other leads exist in the live fleet. They follow the same pattern and are omitted here to keep this repo small and non-sensitive.

### 4. Specialists

Specialists have a narrower job than their lead. They do not answer for the whole domain, and they do not freelance outside it. Under the Health and Wellness Lead, for example, a fitness coach does not also plan travel, and a meal-planning bot does not also write threat models.

## Coordination patterns

### Routing

I talk to the Chief of Staff for cross-cutting work, or to a lead or specialist when I already know who owns it. The Chief of Staff does not intercept a conversation I started with a specialist unless I ask.

### Bot-to-bot

Bots may coordinate, but the budget is two messages per task. The point is a handoff, not a committee. If two messages are not enough, the bot stops and asks me.

Typical allowed handoffs:

- A lead asks a specialist for a scoped artifact, then reports back to me.
- A bot files a quiet, non-waking note with Toolbox after it uses an outside tool.
- DOGE sends a scorecard to me, not to the rest of the fleet.

Typical disallowed handoffs:

- Polling peers "just to check in."
- Automatic follow-through after I did not ask.
- A bot changing another bot's profile, tools, or routines.

### Group chats

A group chat has role ownership. Only the bot whose job covers the question researches and replies. Everyone else stays silent unless I mention them. This is the same rule as a well-run incident channel: one voice per function.

### Tool use

Free and already-connected tools come first. Anything paid needs a question and an answer from me before it is used. Credentials never live in a profile, a skill, or this repo.

Toolbox is the registry, not a proxy. After a bot uses an outside tool, it leaves a short note so I have a record. Those notes are non-waking on purpose. A registry that pings me all day trains me to ignore it.

## Data handling

Profiles and skills contain standing process, not personal records and not secrets. Volatile facts belong in the conversation, or in a private store I control, not in a prompt that might be copied into a public gist.

This public repo is stricter still. It has no identifiers, no household details, no financial figures, no health information, and no product internals. If a fact would identify a person, a system, or a payment method, it stays out.

## Failure handling

The fleet prefers a hard stop over a quiet retry:

1. Try the step.
2. If it fails, try once more only if the second attempt is actually different (a corrected input, not the same call).
3. If it fails again, stop and report. Do not pivot into a riskier path to "just get it done."

Overnight work is treated as a failed control, not a convenience. Jobs wait for waking hours unless I approved that specific job to run later.

## Why this shape

The pattern borrows from how good operations teams work: a control plane, named owners, least privilege, change control, and a separated audit function. The technology is new. The failure modes are not.
