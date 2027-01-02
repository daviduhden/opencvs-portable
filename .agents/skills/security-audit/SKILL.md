---
name: security-audit
description: Audit Portable OpenCVS parsers, paths, memory, processes, and repository integrity against concrete regression evidence.
---

# Security Audit

Start with [the initial findings](../../../docs/initial-audit.md), [the security model](../../../docs/security.md), and the actual changed callers. Prioritize protocol/RCS input, remote filenames, temporary creation, exclusive locks, symlink/reparse boundaries, integer growth and cleanup after partial failure.

Distinguish a static suspicion from an executed reproducer. Add synthetic malformed-input, binary/empty-file, process-argument, concurrency and failed-write regressions; execute them only on hosted runners with supported sanitizers. Review complete error paths and resource lifetimes rather than search only for unsafe function names. Do not globally disable diagnostics or leak checks to obtain a pass. No seccomp/pledge/unveil/token/Job Object claim is valid without an implemented and tested policy. Never use pledge exec/error or successful no-op security substitutes. Follow [private reporting guidance](../../../SECURITY.md).

For integrity findings, trace the ordering of validation, temporary writes,
flush, close, rename, and metadata publication across RCS, Entries, checkout,
and protocol consumers. Use isolated repositories for CI regressions. Track
remaining races and multi-file consistency limits in `docs/ci/DATA-INTEGRITY.md`.

When preserving an existing file after an exclusive create attempt, prefer
opening and validating through the resulting descriptor. Do not follow a
separate `lstat` check with a pathname operation on the same object. Use
`O_NOFOLLOW` plus `fstat` to preserve regular-file and symlink boundaries.
CodeQL TOCTOU reports must be traced to the exact check and use, including
whether stale source locations or identical callback implementations affect
the finding.

Check repository authorization before loading repository-controlled configuration.
The restricted server profile binds the session to an operator-selected exact
root and disables remote initialization. Verify the account and ancestor trust
assumptions separately from the syntax of a client-supplied path.

## GitHub security integration

Use [SECURITY.md](../../../SECURITY.md) and
[the GitHub security guide](../../../docs/github-security.md) for private
reporting, coordinated advisories, dependency review, and administrative
settings. Never paste vulnerability details, credentials, or private repository
data into public issues, comments, logs, or artifacts. Private Vulnerability
Reporting is enabled; do not publish advisories or request CVEs without explicit
owner authorization.

Keep workflows manual and owner-gated with full-SHA action pins, minimal
permissions, timeouts, concurrency limits, and `persist-credentials: false`.
CodeQL default setup covers C/C++ and GitHub Actions; do not add a competing
advanced `codeql.yml` workflow. `ci.yml` uploads zizmor SARIF under category
`zizmor` and keeps a separate zero-finding gate. The release audit uses
plain zizmor output and read-only permissions. Check that release jobs
use the dispatch SHA for every checkout and that the signed-tag check
enforces this exact commit before any dependent job runs. Keep action/CLI
pins synchronized. The dependency-review workflow is
manual because automatic pull-request triggers are prohibited; it disables
license checks until the project defines a license policy. Dependabot version
updates cover only GitHub Actions; C and imported BSD dependencies remain governed by
provenance manifests and license checks. Secret scanning and push protection
are enabled remotely; never add real credentials or weaken `.gitignore` secret
patterns. Verify newly introduced action pins against their full commit SHAs
before use. When zizmor reports weak-keygen findings for ephemeral test keys,
replace the key parameters with CNSA 2.0-compliant values such as RSA-3072 or
P-384 instead of disabling the audit or ignoring findings.

After a static audit, match the run's head SHA to the `zizmor` category in
Code Scanning and check the separate finding gate. Confirm that only the
audit job ran and no workflow artifacts were uploaded. A static audit
provides no native test or package evidence.

## Maintenance & Continuous Learning

Test temporary workspace cleanup with a relative temporary base and a dry-run
server session. Keep release of an owned repository lock separate from the
outcome of archive publication. On Win32, evaluate directory handle support
before making containment claims for paths with concurrently mutable parents.

Update this skill when changes invalidate guidance within its scope.

Exercise sticky metadata writes with the private POSIX limit-exec helper.
Size the cap to interrupt the Tag newline and check both the original bytes
and temporary cleanup. Captured diagnostics share that cap. Check numeric,
symbolic and date selections separately on all native jobs.

For init, distinguish an existing regular administrator file with its
archive from an orphan archive. Test the latter before introducing a
symlink fixture so an unconditional archive rejection cannot pass both
checks. Verify the archive bytes and the absence of a recreated file.

Exercise `security.counted_keyword_lines` in the sanitizer job. Verify the
last line with no newline, the literal incomplete keyword, and the number
of copies of the following line. The buffer and descriptor writers share
the line views from `cvs_splitlines`.

Use `core.full_lifecycle` to inspect the resulting Root and Repository
records and check for leftover temporary files. All three single-line
metadata writers use `cvs_publish_admin_line`. Keep its failure reporting
and the Tag short-write regression in sync. Directory validation assumes
no concurrent changes to the parent tree.
