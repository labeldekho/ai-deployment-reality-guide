# Failure Modes

Anticipate and design for these common failures.

- Tool drift: APIs or UIs change, breaking agent assumptions
- Memory poison: outdated or injected context steers agents off-course
- Feedback gaps: no signal on bad outcomes until users complain
- Permission creep: agents accumulate privileges without review
- Runaway loops: agents stuck in plan/act cycles consuming budget
- Silent degradation: model or prompt changes reduce quality without detection

Mitigate with monitoring, regression tests, controlled rollouts, and explicit ownership.
