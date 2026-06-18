# Claude Code Action Issues Event TOCTOU Validation

Controlled tester-owned repository for validating that `issues.assigned` and `issues.labeled` runs of `anthropics/claude-code-action` include issue comments created after the trigger event.

This repository uses a dummy Anthropic API key and a fake Claude executable. It does not contact Anthropic production.
