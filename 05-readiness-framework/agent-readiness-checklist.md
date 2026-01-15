# Agent Readiness Checklist

Binary questions to decide if an agent should ship beyond POC.

- Do agents execute irreversible actions? If yes, are approvals and rollbacks in place?
- Is failure observable with alerts and structured logs, not just transcripts?
- Is rollback possible for every action the agent can perform?
- Is memory auditable with provenance and retention policies?
- Are tool permissions scoped per task with least privilege?
- Are adversarial evaluations part of the release process?
- Do you have owners for incident response and red-teaming?
- Are cost controls enforced (rate limits, budget alerts)?
