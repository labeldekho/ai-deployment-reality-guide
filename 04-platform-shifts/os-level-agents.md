# OS-Level Agents

Agents are moving into the operating system, gaining access to files, sensors, and system controls.

## Why inevitable
- Users want workflows that cut across apps; OS-level hooks make that possible
- Hardware advances (e.g., Apple silicon M-series) provide on-device compute for low-latency AI
- Vendors are hiring automation talent (e.g., macOS experts) to build native agent capabilities

## Trust boundaries shift
- Local agents blur lines between "app data" and "system data"
- Offline capability reduces cloud oversight, demanding stronger local auditing
- OS permissions become the gatekeepers; misconfiguration can expose everything

## Operating principles
- Scope permissions per task and expire them quickly
- Keep sensitive keys and signing credentials outside general agent reach
- Monitor and log system-level actions with provenance to enable rollback
