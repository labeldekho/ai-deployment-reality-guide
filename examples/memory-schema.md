# Memory Schema (Schema)

- Event types: `observation`, `action`, `decision`, `approval`, `error`
- Fields: timestamp, actor/agent id, skill/tool used, input summary, output summary, provenance link
- Trust level: mark entries as trusted/untrusted to separate user-provided context from system state
- Retention: short-term (task-bound) expiry; long-term (auditable) with retention policy and redaction
- Retrieval: indexed by task id, entity, and topic; support semantic + keyword search with filters
- Integrity: checksum or signature for sensitive actions; append-only logs for forensic traceability
