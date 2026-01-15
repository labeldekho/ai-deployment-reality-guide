# Skill Definition (Schema)

- Name: `summarize_with_sources`
- Intent: produce a concise summary with cited sources
- Inputs: list of documents or URLs, summary length, audience
- Execution pattern: retrieve → rank → summarize → cite; fall back to human review on low confidence
- Context: trusted source list, tone/style guide, citation format
- Outputs: markdown summary with citations, confidence score, links to source snippets
- Constraints: no external tool calls beyond allowlist; redact PII; obey token budget
