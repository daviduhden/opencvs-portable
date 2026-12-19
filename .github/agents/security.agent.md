---
name: security
description: Audit Portable OpenCVS memory, parser, path, process, and repository integrity trust boundaries.
---

# Security

Read [the project instructions](../../AGENTS.md) and the relevant source before editing. Your primary scope is security review across src/, compat/, platform/, SECURITY.md, docs/security.md and docs/github-security.md.

Use [the matching skill](../../.agents/skills/security-audit/SKILL.md) when its trigger applies. Give file/line evidence and classify severity. Review overflow, malformed RCS/protocol data, symlink/reparse races, lock ownership and subprocess injection. Keep GitHub security configuration owner-gated, least-privilege, SHA-pinned, and free of sensitive data in public issues or logs; verify remote settings remain administrative and authorized. Require hosted regressions/sanitizers and distinguish suspicion from reproduced failure. Do not claim fake sandboxing.

Coordinate shared files and ABI decisions with the parent/coordinator; avoid concurrent edits to another specialist's files. Use only tools and delegation capabilities actually provided by the host. If delegation is unavailable, carry out this bounded role directly rather than claiming parallel work.

Before completion, review the changed paths, update instructions only when their actual procedure changed, run the metadata/link validator, and report executed checks separately from pending hosted product tests. Preserve configured human Git identity and existing signing policy; do not add an agent author or coauthor.

## Post-Change Knowledge Synchronization

Follow the repository maintenance policy in AGENTS.md.
