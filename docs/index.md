# Systems, governance, and automation

There’s a question I come back to in my work as a Systems Administrator:

> Where did I make tomorrow quieter?

Sometimes that means fixing an access issue. Other times it means automating a task, documenting a dependency, or writing down why we made a decision. I want the systems I work on to be easier to understand and support the next time something goes wrong.

## Published evidence

The portfolio currently contains **13 governed artifacts**. They are grouped by artifact kind and ordered alphabetically within each group.

### Operating model and methodology

- [Living Professional Portfolio Architecture](methodology/living-professional-portfolio.md) — the review-gated system that turns private professional evidence into attributable, validated public artifacts.
- [Making Tomorrow Quieter](about/operating-model.md) — a professional operating model centered on ownership, lifecycle thinking, automation, auditability, and reducing recurring operational noise.
- [Operational Documentation System](artifacts/knowledge-management/operational-documentation-system.md) — a knowledge architecture for design intent, procedures, recovery, explanation, and decisions.

### Public projects

- [Microsoft 365 License Report](projects/m365-license-report.md) — PowerShell and Microsoft Graph reporting for license assignment, activity, cost signals, and governance review.
- [Prompt Library](projects/prompt-library.md) — a versioned registry for prompts, skills, macros, stable identity, routing metadata, and validation.
- [The People’s Grimoire](projects/the-peoples-grimoire.md) — open-source interoperability architecture built around connector contracts, policy, provenance, privacy, and human authority.

### Case studies

- [Mail-Flow Change After-Action Review](artifacts/service-management/mail-flow-change-after-action.md) — incident learning that turns an undocumented dependency into preventive control.
- [Service Account Registry and Review System](artifacts/governance/service-account-registry.md) — lifecycle governance for non-human identities, ownership, privilege, and retirement.

### Technical patterns

- [Microsoft 365 Tenant Health and Risk Digest](patterns/microsoft-365/tenant-health-digest.md) — a repeatable way to turn distributed service signals into a concise risk-and-action briefing.
- [Privileged Role Activation with Microsoft Entra PIM](artifacts/identity-governance/privileged-role-activation.md) — a pattern for time-bound, auditable administrative elevation.
- [Staged Windows Update Rollout](artifacts/endpoint-management/staged-windows-update-rollout.md) — a risk-based deployment model using rings, exceptions, telemetry, and rollback criteria.

### Reusable templates

- [Incident and Change Postmortem Template](patterns/templates/incident-change-postmortem.md) — a blameless learning record for impact, detection, recovery, contributing conditions, corrective action, and validation.
- [Software Evaluation and Intake Rubric](patterns/templates/software-evaluation-rubric.md) — a structured decision framework spanning value, identity, data, security, integration, support, cost, and lifecycle ownership.

Browse the generated [artifact index](artifact-index.md) for canonical kinds, domains, and review dates.

## Areas of practice

- **Systems administration:** Microsoft 365, identity, endpoint, collaboration, and service operations
- **Governance:** ownership, lifecycle controls, review cadence, auditability, and risk reduction
- **Automation:** practical PowerShell, Python, and workflow design
- **Documentation:** design documents, runbooks, procedures, knowledge articles, and postmortems
- **AI systems:** enterprise AI adoption and governance, reusable prompts and skills, connector contracts, and human oversight
- **Learning:** experiments that become durable technical capability rather than disposable notes

## Evidence, not theater

A lot of my work happens in systems that can’t be made public. What I can share is the problem, how I thought about it, the controls and trade-offs involved, and what someone else might learn from it. I review and attribute each artifact before publishing it; employer-specific implementation details stay private.

The [methodology](methodology/index.md) explains how the publication membrane works.
