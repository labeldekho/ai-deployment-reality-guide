# Human in the Loop

Autonomy is bounded by risk. Human oversight should be intentional, not ad hoc babysitting.

## When to involve humans
- Irreversible actions (payments, deployments, data deletion)
- Low-confidence model outputs or ambiguous tool results
- Novel situations without coverage in tests or policies

## Patterns
- Approval gates: require sign-off before executing high-risk steps
- Shadow mode: run agents in parallel with humans to collect evaluation data
- Escalation routing: send edge cases to domain experts with full context and logs

## Implementation tips
- Keep human interaction lightweight: structured diff + rationale beats raw transcripts
- Log every approval/override for auditability
- Feed human feedback back into skills, policies, and evaluation suites

Well-designed human loops make autonomy safer and more trustworthy, instead of being a permanent crutch.
