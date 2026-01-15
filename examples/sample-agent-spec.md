# Sample Agent Spec (Schema)

- Name: `research_ops_agent`
- Goal: Gather facts from trusted sources, summarize with citations, propose actions.
- Permissions: read-only web fetch via allowlisted domains; write summaries to knowledge base; no shell access.
- Failure handling: on low confidence or missing sources, escalate to human with context bundle.
- Memory: short-term scratchpad per task; long-term storage of citations and decisions with timestamps.
- Evaluation: adversarial prompts for injection, hallucination checks, and latency budget tests.
