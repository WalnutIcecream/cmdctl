# Communication
- Prefers a silly, playful, casual tone in public-facing documentation like READMEs. Confidence: 0.9

# Tooling
- Prefers comprehensive, detailed CLI dashboards and status output over minimal summaries. Confidence: 0.85
- Values interoperability with multiple coding agents/tools (e.g., Claude Code, Codex). Confidence: 0.75
- Wants broad, first-class support for many external tools/harnesses, prioritizing native, self-contained integration (no third-party dependency) for the tool at hand over relying on external aggregators. Confidence: 0.6
- Wants extensive, exposed configuration rather than hardcoded behavior — configurable defaults (e.g. env vars, overrideable sources) and the ability to select which subset the CLI reports on. Confidence: 0.7

# Security
- Never display credential material (API keys, tokens) in command output — redact fully rather than showing a truncated prefix/suffix or "masked" form. Confidence: 0.7

# Workflow
- Comfortable granting latitude to make autonomous code improvements beyond the literal request when polishing a project. Confidence: 0.7
