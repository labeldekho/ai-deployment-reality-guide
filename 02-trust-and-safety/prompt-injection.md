# Prompt Injection: Persistent, Unsolved, Risky

Prompt injection is when hostile instructions piggyback on user input, documents, or web pages to hijack model behavior. It remains unsolved because models faithfully follow context they cannot fully evaluate for intent.

## Why it matters
- LLMs treat injected instructions as first-class, often above system guidance
- Attacks bypass traditional input validation because payloads ride inside natural language or embedded text
- Human supervision is not a strategy; it removes automation and still misses stealthy attacks

## Common vectors
- Browser: malicious hidden text, CSS tricks, or structured data that flips goals
- Document upload: embedded instructions in PDFs, spreadsheets, or HTML exports
- Tool invocation: crafted content that forces the model to call dangerous tools with attacker parameters

## Mitigation principles
- Constrain tool actions with explicit policies and allowlists
- Separate untrusted content from control instructions in memory and prompts
- Add detection and evaluation harnesses that simulate adversarial inputs
- Log and audit every high-risk action with provenance for incident response
