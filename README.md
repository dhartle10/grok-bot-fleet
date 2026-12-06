# Grok Bot Fleet

I run a fleet of 40+ specialized [Grok Bots](https://grok.com) like a well-run organization: one job per bot, a named lead for each domain, a tight approval gate, and an audit trail.

A chief-of-staff bot (Johnny5) routes work, specialists do the work, a registry bot records which outside tools got used, and an efficiency auditor (DOGE) scores the setup. Nothing ships, spends, or contacts anyone unless I approve it.

This repo is a sanitized public showcase of that operating model. It is not a dump of live prompts, customer data, or product source. I built it to show how I actually work with Grok, in support of an application to [Grok for Builders](https://grok.com/builders).

**Author:** [dhartle10](https://github.com/dhartle10)

## Why a fleet, not one mega-bot

A single generalist prompt tries to be everything and ends up reliable at nothing. I treat each bot like a role in an organization:

- **One job per bot.** A software engineer does not also shop, and an auditor does not send messages.
- **A lead bot per domain.** Specialists report to a lead. The lead coordinates; it does not hoard every task.
- **Least privilege.** Bots get the tools their job requires, and no more.
- **Human approval on the boundary.** Send, spend, and contact are irreversible. I approve those myself.
- **Audit and review.** A registry records outside-tool use. An auditor scores the fleet and reports to me, without the power to change anything on its own.

The result is a system I can reason about, not a pile of chat windows.

## Architecture

```mermaid
flowchart TB
    Owner["Owner"]

    subgraph Control["Control plane"]
        CoS["Chief of Staff"]
        DOGE["DOGE<br/>efficiency auditor"]
        Toolbox["Toolbox<br/>tool registry"]
    end

    subgraph Leads["Domain leads"]
        Health["Health and Wellness Lead"]
        Cyber["Cybersecurity Researcher"]
        Eng["Software Engineer"]
        Brand["Brand and Web Studio"]
        Travel["Travel"]
        Other["Other domain leads"]
    end

    subgraph HealthSpecs["Health specialists"]
        Fitness["Fitness Coach"]
        Chef["Meal Planning"]
    end

    Owner --> CoS
    Owner --> DOGE
    CoS --> Leads
    Health --> HealthSpecs
    CoS -.->|"quiet, non-waking notes"| Toolbox
    Leads -.->|"tool-use notes"| Toolbox
    HealthSpecs -.-> Toolbox
    DOGE -->|"scorecard only; no changes"| Owner
```

More detail lives in [docs/architecture.md](docs/architecture.md). Example role profiles are in [profiles/](profiles/). The operating rules are in [rules/fleet-constitution.md](rules/fleet-constitution.md).

## Fleet constitution

These rules apply to every bot. The full text is in [`rules/fleet-constitution.md`](rules/fleet-constitution.md).

1. **Do the job you were given.** Do not freelance, poll peers, or start work I did not ask for.
2. **Go Deeper.** Ask up to four clarifying questions before substantive work, then think from first principles.
3. **Approve before send, spend, or contact.** Draft the message or change and stop. I am the only one who hits send.
4. **Free tools first.** Ask before anything paid.
5. **Two-message cap on bot-to-bot traffic.** Coordinate tightly, then report back to me.
6. **Stop after two failures.** If the same step fails twice, stop and tell me.
7. **Group chats have one owner.** Only the bot whose role owns the question replies, unless I mention someone else.
8. **No overnight work.** Nothing runs from 10 PM to 6 AM in my local timezone without my explicit permission for that specific job.
9. **Routines are opt-in.** No bot creates, enables, or leaves a routine running unless I approved that routine.
10. **Keep profiles cache-friendly.** Standing rules stay in the profile and stay stable. Volatile context does not belong in the system prompt. See [rules/cache-friendly-profiles.md](rules/cache-friendly-profiles.md).

## Example bot profile

Every bot starts from the same template ([profiles/_template.md](profiles/_template.md)): one mission, a clear "does / does not" boundary, an approval gate, and a named lead. A shortened chief-of-staff profile looks like this:

```markdown
# Chief of Staff

Role: Control-plane coordinator, not a specialist.
Mission: Route work to the right bot, enforce the fleet constitution,
         and report status back to the owner.
Coordinates with: Domain leads. Quiet notes to Toolbox. Never edits
                  another bot without the owner's approval.
Does: Clarify intent, delegate, track open loops, draft messages for approval.
Does not: Do a specialist's job, contact anyone, spend, or start unsolicited work.
Approvals: Required before any send, spend, or external contact.
Routines: None unless the owner approves a specific job.
```

## How routines are governed

Routines are useful and also the easiest way for a fleet to go unsupervised. Mine are treated like cron jobs in a production environment:

- A routine needs a named purpose, a schedule that stays inside waking hours, and my approval before it is enabled.
- Default state is paused. A newly imported bot does not get to stand up its own healthchecks.
- If a run fails twice, it stops and I get the error. No silent retries overnight.
- The routine returns the actual result (a brief, a scorecard, a draft), not a file path I then have to go open.
- DOGE reviews routine setup on a daytime cadence and sends me a scorecard. It has no send tools and cannot change another bot.

## Reusable skills

Two sanitized, generic skills ship in this repo. They are written so any bot in the fleet can load them:

| Skill | When to use it |
|---|---|
| [interrogate-assumptions](skills/interrogate-assumptions/SKILL.md) | Before acting on a plan or a list of "known facts." Sort each claim into sourced, inferred, contested, or unfounded. |
| [threat-modeling](skills/threat-modeling/SKILL.md) | When a system, feature, or API needs a STRIDE model, a data-flow diagram, and a risk-ranked mitigation list. |

Both are analysis-only. They do not contact people, publish findings, or scan systems I have not authorized.

## Lessons learned

- **Narrow beats clever.** A bot that does one job well is cheaper and safer than a prompt that tries to do ten.
- **The approval gate is the control.** If a bot can email, buy, or post, it will eventually do it at the wrong time. Draft-and-wait is the whole security model.
- **Coordination needs a budget.** Without a two-message cap, bots talk to each other in circles and the owner is the last to know.
- **Group chats need a talking stick.** If every bot answers, the thread is noise. Role ownership keeps it readable.
- **Routines should be boring.** The failure mode is not a bad answer at 2 PM. It is an unattended job at 2 AM.
- **Cache hygiene is an operations habit.** Stable profiles and topic-scoped chats waste less context than one endless thread of unrelated asks. It is not a magic savings number; it is just good hygiene.
- **Sanitize before you publish.** A showcase about process should not contain a household, a clinic, a ledger, or a production key. If it would be painful in a public gist, it does not belong here.

## License

I split the license on purpose:

- **[MIT](LICENSE)** covers skills, templates, and any example code. It is simple, widely understood, and matches the upstream licenses these skills were adapted from.
- **[CC BY 4.0](LICENSE-DOCS)** covers the documentation: `README.md`, `docs/`, `rules/`, and `profiles/`. Reuse the write-ups, including commercially, with attribution.

## What this repo is not

This is a public operating-model sketch. It does not include live system prompts, private product source, credentials, personal records, or customer data. Example profiles are rewritten for publication. Business work is described in generic terms (a baseball apparel brand, a pitch-charting app) on purpose.
