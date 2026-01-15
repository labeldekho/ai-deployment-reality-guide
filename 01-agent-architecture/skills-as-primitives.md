# Skills as Primitives

Treat skills as reusable, composable building blocks. Each skill encapsulates intent, execution pattern, and required context. This mirrors the Anthropic-style skill abstraction without tying to a specific vendor.

## Why skills matter
- Reduce prompt sprawl: standardized patterns replace bespoke prompts
- Enable governance: skills carry permissions, inputs, outputs, and audit trails
- Improve reliability: reusable modules accumulate tests and guardrails

## Separating concerns
- Intent: the goal (e.g., "summarize risk events", "propose rollout plan")
- Execution pattern: how the goal is achieved (search, retrieve, plan-act loop, approval gates)
- Context: data, tools, and policies available to the skill

## Patterns for production
- Define skills as first-class objects with schemas and versioning
- Compose skills into agents, not the other way around
- Keep skills stateless where possible; externalize memory and side effects
- Attach evaluation hooks so skill performance is measurable across models
