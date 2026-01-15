# Memory as Infrastructure

Memory is not chat history. Production agents need deliberate memory layers that are auditable, scoped, and failure-aware.

## Memory layers
- Short-term: scratchpad for current tasks; should be bounded and resettable
- Long-term: durable store for facts, decisions, and logs; supports retrieval with provenance
- Policy memory: rules and constraints that gate actions; versioned alongside code

## Why naive memory fails
- Blind concatenation of transcripts leads to prompt injection via history
- Unbounded growth increases latency, cost, and error surface
- Lack of provenance makes debugging and auditing impossible

## Designing memory systems
- Store structured events (tool calls, observations, approvals) with timestamps
- Separate user-provided context from system-generated state to control trust boundaries
- Add retention policies and redaction pipelines to manage privacy and compliance
- Evaluate memory quality: retrieval accuracy, freshness, and misuse resilience

## Ties to industry direction
OpenAI and Anthropic are both pushing long-term and enterprise memory, signaling that durable, auditable memory is a foundational primitive—not an add-on.
