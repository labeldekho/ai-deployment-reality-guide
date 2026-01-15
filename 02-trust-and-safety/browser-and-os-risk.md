# Browser and OS Risk

AI browsers and OS-level agents expand the blast radius of prompt injection and tool misuse.

## Why AI browsers are dangerous
- Browsers ingest arbitrary, untrusted content; hidden instructions can hijack agent goals
- Sandboxing is immature for LLM-driven actions like file downloads, DOM manipulation, or credential use
- Users assume "just browsing" is safe, while agents may execute scripts or actions without clear consent

## OS-level agent risks
- macOS and other desktop automation surfaces expose file systems, keychains, and system settings
- OS-level agents can chain tools (shell, network, browser), multiplying impact of a single prompt injection
- Local compute reduces cloud visibility, making monitoring and forensics harder

## Operating safely
- Default-deny permissions for browser automation and OS actions; request scopes per task
- Use audit logs for every action and attach the triggering context for investigations
- Keep sensitive credentials and signing keys outside agent reach unless strictly necessary
