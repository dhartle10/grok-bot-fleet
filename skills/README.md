# Reusable skills

Skills are small, loadable procedures a bot follows for a recurring kind of work. They are written to be generic. No personal data, no environment-specific identifiers, and no credentials.

| Skill | Use it when |
|---|---|
| [interrogate-assumptions](interrogate-assumptions/SKILL.md) | A plan, brief, or list of "known facts" is about to be acted on. |
| [threat-modeling](threat-modeling/SKILL.md) | A system, feature, or API needs a STRIDE model and a risk-ranked mitigation list. |

Both skills are analysis-only. They do not contact people, publish findings, or scan systems the owner has not authorized.

Each file keeps its upstream attribution. Adaptations in this repo are sanitized for public use and stay under MIT, consistent with the upstream licenses.
