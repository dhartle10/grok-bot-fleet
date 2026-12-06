---
name: threat-modeling
description: >-
  Use when asked to threat model a system, feature, API, or app, run a STRIDE
  analysis, or produce a risk-ranked list of threats and mitigations.
---
# Threat Modeling (STRIDE)

Answer four questions: What are we building? What can go wrong? What will we do about it? Did we do a good enough job?

## 1. Scope and context
Capture assets an attacker wants (credentials, PII, money, availability, record integrity), purpose and main user journeys, tech stack and deployment, external dependencies (third-party APIs, SaaS, queues, databases), and controls already in place (auth, TLS, WAF, RBAC, MFA). If detail is missing, ask: entry points, user roles, where data is stored, what crosses a network or process boundary, worst-case outcome.

## 2. Data flow diagram
Number every element (E1 external entities, P1 processes, DS1 data stores, DF1 data flows) and draw trust boundaries wherever trust changes (internet to app, app to DB, user to admin, tenant to tenant). Render it as a Mermaid flowchart with subgraphs for boundaries.

## 3. Threats per element
| Element | S | T | R | I | D | E |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| External entity | x | | x | | | |
| Process | x | x | x | x | x | x |
| Data store | | x | x* | x | x | |
| Data flow | | x | | x | x | |
(*repudiation applies when the store is a log or audit trail.)

For each applicable cell write at least one system-specific threat naming the agent, element, action, and impact, with an ID (T-01...).
- Spoofing: pretend to be another user, service, or machine?
- Tampering: modify data in transit, at rest, or in memory?
- Repudiation: deny an action with no proof?
- Information disclosure: leak data to the wrong party?
- Denial of service: exhaust or take down the system?
- Elevation of privilege: gain capabilities they should not have?

## 4. Rate and prioritize
Default Likelihood x Impact (1-5 each, score 1-25); DREAD if the user prefers. Bucket Critical (20-25) / High (12-19) / Medium (6-11) / Low (1-5) and sort descending.

## 5. Mitigations
For each non-trivial threat choose Mitigate (named control: MFA, parameterized queries, mTLS, rate limiting, RBAC, audit logging, encryption at rest), Eliminate, Transfer (note residual responsibility), or Accept (owner, reason, expiry). Each gets a status: Proposed / Planned / Implemented. Map to OWASP ASVS / Top 10 where it fits; open the current OWASP page when citing it.

## 6. Did we do enough?
Every DFD element covered; every trust boundary has authn and authz; all High/Critical threats have a mitigation; assumptions and out-of-scope items listed.

## Depth
- Single feature/PR: new or changed elements only.
- Service or API: full DFD and STRIDE per element.
- High-value or regulated: add abuse cases, attacker personas, and a verification plan (pen-test scope, security tests).

## Pitfalls
Too-coarse DFD; generic threats copied from the list; skipping repudiation and DoS; rating by gut; threats without owner or status; "be more secure" as a control; treating the model as one-and-done.

## Boundaries
Analysis only. Do not scan, probe, or test systems the user has not explicitly authorized, and do not share the model outside the conversation without approval.

## Return
One document: scope and assumptions, DFD, threat table (ID, element, STRIDE category, threat, L, I, score, response, control, status), top-5 priorities.

Adapted from jaskirat1616/grok-skills (MIT), commit dfadd54.
