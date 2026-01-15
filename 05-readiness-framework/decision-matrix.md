# Decision Matrix

Choose automation level based on task type, risk tolerance, and required guardrails.

| Task Type | Automation Level | Risk Tolerance | Required Guardrails |
| --- | --- | --- | --- |
| Data entry / CRUD | Full automation | Low | Input validation, audit logs, rate limits |
| Research + summarization | Partial automation with review | Medium | Source provenance, hallucination checks, plagiarism detection |
| Financial actions (payments, pricing) | Human-in-loop | Low | Dual approval, rollback paths, strong authentication |
| Infra changes / deploys | Human-in-loop with canaries | Low | Change windows, automated rollback, blast radius limits |
| Customer support responses | Gradual rollout (shadow → suggest → execute) | Medium | Tone/style checks, PII redaction, feedback loop |
| Security-sensitive actions (access changes) | Manual with agent drafting | Very low | Policy enforcement, just-in-time access, full audit trail |
