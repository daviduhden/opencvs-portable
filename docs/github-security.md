# GitHub security integration

This document records how Portable OpenCVS uses GitHub's native security
features, which controls are versioned in this repository, and which settings
require an authorized repository administrator. The repository is public and
maintained by a single owner. It contains a C99 product built with CMake,
Perl test and maintenance tools, and owner-gated manual GitHub Actions
workflows. There are no package-manager manifests or lockfiles, and imported
OpenBSD code is tracked through the provenance manifests rather than a package
manager.

Remote values below were verified on 2026-12-19 against repository
`daviduhden/opencvs-portable` at commit
`2baf590c658f6216115ea92c196fbb9b81a7ddf7`. Recheck repository settings after
administrative changes; this document is not a substitute for an audit.

## Feature status

| Feature | Verified remote state | Versioned local configuration |
| --- | --- | --- |
| Security policy | Root `SECURITY.md` recognized | [SECURITY.md](../SECURITY.md) |
| Private Vulnerability Reporting | Enabled | Reporting link in `SECURITY.md` and issue template configuration |
| GitHub Security Advisories | No draft or published advisories | Process in this document and `SECURITY.md` |
| Dependabot alerts | Enabled; no open alerts | Dependency graph and Dependabot settings |
| Dependabot security updates | Enabled | Repository setting |
| Dependabot version updates | Not configured before this change | [dependabot.yml](../.github/dependabot.yml) |
| Dependency graph | Enabled; detects GitHub Actions only | No artificial C manifests |
| Dependency Review | Action workflow not configured before this change | [dependency-review.yml](../.github/workflows/dependency-review.yml) |
| Code Scanning / CodeQL | Default setup configured for `actions` and `c-cpp`; weekly schedule; query suite `default` | No `codeql.yml` while default setup is active |
| Third-party SARIF | Not uploaded before this change | zizmor upload with category `zizmor` in `ci.yml`; `release.yml` keeps the plain zizmor gate for the tag checkout |
| Secret scanning | Enabled; no open alerts | Secret-handling guidance and `.gitignore` patterns |
| Push protection | Enabled | Repository setting; workflow practices |
| Code Scanning alerts | Four alerts recorded for the verified revision: two dismissed cache-poisoning actions findings, one fixed TOCTOU finding, and one dismissed system-data-exposure finding | No alerts dismissed or hidden by this change |
| Artifact attestations | Not configured | Left unchanged pending explicit owner authorization |
| SBOM | GitHub dependency graph exports SPDX for GitHub Actions | No fabricated SBOM added |
| Repository rulesets / branch protection | No branch protection or rulesets | Administrative recommendation below |

## Security policy and private vulnerability reporting

`SECURITY.md` is kept at the repository root so existing links and GitHub's
security policy discovery continue to work. It is the public entry point for
supported scope, external dependencies, private reporting, and coordinated
disclosure. It intentionally states no response-time guarantee, email address,
reward, or stable-version support promise.

GitHub Private Vulnerability Reporting is enabled. Contributors are directed
to <https://github.com/daviduhden/opencvs-portable/security/advisories/new>
from `SECURITY.md`, `CONTRIBUTING.md`, the issue-template chooser, and the bug
report form. Ordinary functional and portability bugs remain available through
public issues; `blank_issues_enabled` stays `true` in
`.github/ISSUE_TEMPLATE/config.yml`.

## Security advisories and coordinated disclosure

The maintainer handles sensitive reports privately using GitHub Security
Advisories:

1. Triage the private report and determine whether the issue affects this port,
   upstream OpenBSD OpenCVS, external tools, or multiple areas. Keep the report
   private while investigating.
2. Create a draft repository security advisory. Use its temporary private fork
   or a private branch when a fix requires collaboration or pre-disclosure
   review. Do not place exploit details, credentials, or private repository
   content in public issues, comments, commits, workflow logs, or artifacts.
3. Prepare a focused fix with a regression test. Validate it through the
   authorized manual native CI workflows before qualifying a prerelease; a
   local compile is not sufficient evidence.
4. Record affected and fixed revisions or versions accurately. When the fix is
   included in a prerelease, keep the advisory, tag, release notes, manifests,
   and `SHA256SUMS` consistent. There is currently no `CHANGELOG.md`; if one is
   introduced, record the advisory identifier and fixed version there too.
5. Request a CVE through the advisory interface only when appropriate and
   authorized by the owner. Requesting a CVE does not publish the advisory.
6. Publish the advisory only with explicit owner authorization, after the fix
   is available or the advisory clearly documents the mitigation and lack of a
   fix. Credit reporters who accept credit.

Published advisories appear at
<https://github.com/daviduhden/opencvs-portable/security/advisories>. Never
publish an advisory or request a CVE as a side effect of an audit, packaging
request, or CI change.

## Dependabot and dependency management

The three Dependabot features are distinct:

- **Dependabot alerts** report vulnerable dependencies found through the
  dependency graph. They are enabled.
- **Dependabot security updates** open pull requests for vulnerable
  dependencies. They are enabled as a repository setting; they are not enabled
  by the existence of `dependabot.yml`.
- **Dependabot version updates** follow `.github/dependabot.yml`. This file
  configures weekly checks for the only supported ecosystem in the repository:
  GitHub Actions at `/`. The open-pull-request limit is five. Minor and patch
  actions updates are grouped; major updates remain separate. No dependencies
  are ignored, so security updates are not hidden. The repository has no
  package manifest for the C product, and the inline `docker run` image in CI
  is not a Dockerfile dependency that Dependabot's Docker ecosystem can track.

Dependabot updates full commit-SHA action pins while preserving version comments
in the workflows, which remains compatible with the project's SHA-pinning
policy. The repository has no existing dependency-specific label and no
conventional commit prefix convention, so `dependabot.yml` does not override
Dependabot's default labels or commit-message pattern.

## Dependency graph, dependency review, and SBOM

GitHub's dependency graph detects the GitHub Actions used by the workflows.
It cannot infer the imported OpenBSD files in `src/` and `compat/imported/`
because they are not declared through a package ecosystem. Those files are
tracked by the provenance manifests and license-notice checks; adding a fake
manifest or submitting invented dependency data would be misleading. The
compiled program has no bundled third-party runtime library beyond the
documented OS interfaces and optional external OpenSSH.

The manual, owner-gated `Dependency review` workflow compares dependency changes
between a supplied base revision and head revision through the GitHub
dependency-review API. It is manual because project policy prohibits automatic
push, pull-request, and scheduled workflow triggers. The workflow fails on
known vulnerabilities at low severity or higher across runtime, development,
and unknown scopes. License checks are disabled because the project has not
defined a license policy for dependency changes; vulnerabilities are still
checked. The workflow is not a required status check and does not block direct
maintainer pushes.

GitHub can export an SPDX SBOM for the dependency graph:

```sh
gh api -H "Accept: application/vnd.github+json" \
  repos/daviduhden/opencvs-portable/dependency-graph/sbom > sbom.json
```

That export covers the detected GitHub Actions dependencies, not the imported
source provenance. Release packages already carry per-producer JSON manifests,
source revisions, archive SHA-256 digests, `SHA256SUMS`, verified CHM identity,
and source-package verification. No separate SBOM tool was added because it
would not accurately describe the vendored C sources without additional
maintainer-supplied metadata.

## Code Scanning, CodeQL, and static analysis

CodeQL default setup is configured remotely for `actions` and `c-cpp`, with the
default query suite, standard runner, remote threat model, and a weekly
schedule. C/C++ is supported by CodeQL; Perl scripts and tests are maintenance
infrastructure rather than product code, so no unsupported language matrix or
advanced CodeQL workflow is configured. Do not add `.github/workflows/codeql.yml`
while default setup is active; GitHub does not support default and advanced
setup for the same language simultaneously. If advanced setup is needed later,
switch off default setup first and pin every `github/codeql-action` use to a
full commit SHA.

For an owner-only static check, run
`gh workflow run ci.yml --ref main -f audit_only=true`. This checks project
guidance, licenses, script syntax, and workflow security without staging
upstream sources or building packages. Omit the input for full verification.

The audit job in `ci.yml` also runs zizmor with `advanced-security: true`.
zizmor uploads SARIF under the distinct Code Scanning category `zizmor`,
complementing CodeQL's Actions analysis without duplicating alerts. That job
has job-scoped `security-events: write`; all other jobs keep read-only
repository permissions. Because zizmor's SARIF format exits successfully when
findings exist, a separate Perl step rejects any nonempty SARIF result array
after upload, preserving the existing zero-finding gate while keeping alerts
visible in Code Scanning. `release.yml` audits the checked-out signed tag
commit while the dispatch ref remains a branch, so it keeps plain zizmor output
(which removes any pre-existing SARIF upload step) to fail on findings without
uploading SARIF for a mismatched ref/SHA. The action pin and explicit CLI
version stay synchronized between both workflows.

The non-CodeQL languages have native checks rather than a false equivalent
analyzer: `sh -n` checks the shell script, `perl -c` checks every maintained
Perl script and test, and the workflows themselves are audited by zizmor and
validated locally with `actionlint`. CMake and workflow syntax are reviewed and
checked statically; no third-party C analyzer is added while CodeQL, strict
compiler warnings, sanitizers, and the native regression suites cover the
product.

## Secret scanning and push protection

Secret scanning and push protection are enabled for the repository. Secret
scanning alerts were checked and none were open at the verified revision.
Non-provider (generic) patterns and validity checks were disabled at the
verified revision. Generic patterns are useful for private keys and connection
strings, and push protection supports generic patterns when enabled. Enabling
validity checks can contact the secret's issuing service; review that behavior
before enabling it. No custom secret-scanning patterns are currently needed
because the repository has no project-specific token format. See the
administrative commands below.

Local prevention includes `.gitignore` rules for environment files, private
keys, and certificate/key containers. Workflows never contain real credentials:
the owner-gated release path receives the ephemeral `GITHUB_TOKEN` only in the
steps that need it, `persist-credentials: false` is set on every checkout, and
the SSH loopback test generates disposable keys under `$RUNNER_TEMP` on the
runner. Private OpenPGP signing keys remain outside CI; release tags are
signed locally. If a secret is ever exposed, revoke and rotate it first, then
review the alert privately. Do not rewrite repository history or dismiss alerts
as part of routine maintenance.

## GitHub Actions hardening

All workflows are `workflow_dispatch`-only, owner-gated with both
`github.actor` and `github.triggering_actor` checks, and receive top-level
`contents: read` by default. The only write permissions are:

- `security-events: write` on the `audit` job for zizmor SARIF upload; and
- `contents: write` on the `release.yml` `publish` job, which is optional and
  separated from qualification and preparation.

Every external action is pinned to a full commit SHA with a version comment,
including the new `actions/dependency-review-action` pin. Every checkout sets
`persist-credentials: false`. Workflows have explicit timeouts and concurrency
groups; untrusted pull-request inputs are not used in shell scripts, and
workflow inputs that reach commands are passed through environment variables.
No workflow uses `pull_request_target` or `secrets:` inheritance. Container
images are pinned by digest and the parser package pins match between CI and
release. No repository cache is used.

The default workflow permission setting is already read-only and Actions cannot
approve pull requests. Fork pull-request contributor approval is set to
first-time contributors; because no workflow triggers on pull requests, fork
code does not execute automatically. If pull-request workflows are ever added,
revisit that approval setting and never expose repository secrets to fork code.

## Supply-chain and release provenance

The release process already uses an annotated OpenPGP-signed tag, manual
owner-gated qualification, native Linux and Windows test matrices, producer
manifests with source SHA/ABI/compiler and SHA-256 digests, independent
validation of downloaded archives, a source package built without Yacc,
SHA-256 checksums, and verified Windows CHM content. Those mechanisms remain
unchanged.

GitHub artifact attestations (`actions/attest-build-provenance`) and SLSA
provenance would add an OIDC-signed attestation for release archives, but they
would change the publication workflow's permissions and trusted publication
steps. They are intentionally not added without explicit owner authorization.
OpenID Connect is otherwise unused because the project uses no cloud provider
credentials. OpenSSF Scorecard is not added automatically because its scheduled
workflow conflicts with the manual-only trigger policy and the project
prioritizes concrete regression evidence over score metrics; it can be run as
an external check if the owner requests it. Byte-for-byte reproducible builds
are not claimed.

## Administrative settings requiring owner action

The following settings were inspected with read access but not modified. Run
these commands only after explicit owner authorization and review the current
settings first. Use `gh api` with the repository owner's privileges.

### Enable generic secret patterns and validity checks

Enable generic patterns and, after reviewing provider contact behavior,
validity checks:

```sh
gh api --method PATCH repos/daviduhden/opencvs-portable --input - <<'JSON'
{
  "security_and_analysis": {
    "secret_scanning_non_provider_patterns": {"status": "enabled"},
    "secret_scanning_validity_checks": {"status": "enabled"}
  }
}
JSON
```

In the web UI, this is **Settings → Security and quality → Advanced Security**:
enable **Generic patterns** under Secret Protection and then **Validity
checks**. Verify with:

```sh
gh api repos/daviduhden/opencvs-portable --jq '.security_and_analysis'
```

### Require full-SHA action pinning and optionally allowlist actions

All current workflows are already pinned. Enforce that policy for future
changes:

```sh
gh api --method PUT repos/daviduhden/opencvs-portable/actions/permissions \
  --input - <<'JSON'
{"enabled": true, "allowed_actions": "all", "sha_pinning_required": true}
JSON
```

Optionally restrict which external actions may run. GitHub-owned `actions/*`
and `github/codeql-action` are covered by `github_owned_allowed`; the current
workflows additionally use three third-party actions, which must be listed if
selected-action mode is enabled:

```sh
gh api --method PUT repos/daviduhden/opencvs-portable/actions/permissions \
  --input - <<'JSON'
{"enabled": true, "allowed_actions": "selected", "sha_pinning_required": true}
JSON
gh api --method PUT repos/daviduhden/opencvs-portable/actions/permissions/selected-actions \
  --input - <<'JSON'
{
  "github_owned_allowed": true,
  "verified_allowed": false,
  "patterns_allowed": [
    "msys2/setup-msys2@*",
    "vmactions/openbsd-vm@*",
    "zizmorcore/zizmor-action@*"
  ]
}
JSON
```

Update the allowlist when intentionally adding a new external action; do not
weaken pinning to accommodate a short tag.

### Protect `main` and release tags with minimal rulesets

There is no branch protection or tag protection today. For a single-owner
repository with manual workflows, protect against deletion and force pushes
without requiring pull requests or status checks that would impede direct
maintainer work. For example, create branch and tag rulesets with the REST API:

```sh
gh api --method POST repos/daviduhden/opencvs-portable/rulesets --input - <<'JSON'
{
  "name": "protect-main",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "include": ["refs/heads/main"],
      "exclude": []
    }
  },
  "rules": [
    {"type": "deletion"},
    {"type": "non_fast_forward"}
  ]
}
JSON
gh api --method POST repos/daviduhden/opencvs-portable/rulesets --input - <<'JSON'
{
  "name": "protect-release-tags",
  "target": "tag",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "include": ["refs/tags/v*"],
      "exclude": []
    }
  },
  "rules": [
    {"type": "deletion"},
    {"type": "non_fast_forward"}
  ]
}
JSON
```

In the web UI, use **Settings → Rules → Rulesets** with equivalent targets and
rules. Review the result before relying on it, ensure the owner can still create
and push signed prerelease tags and merge Dependabot pull requests, and avoid
requiring pull requests or status checks while all verification workflows are
manual. Do not add `required_signatures` until the owner confirms that all
legitimate contributors, merge methods, and Dependabot commits satisfy the
policy; do not add code-scanning merge protection until automatic pull-request
analysis exists.

### Other settings to review

- **Environment protection:** the unused `copilot` environment has no protection
  rules. No release job currently uses an environment. If a release environment
  is introduced later, restrict its deployment branches/tags to the owner's
  release flow and verify the owner can still publish authorized prereleases.
- **Fork approval:** keep the current owner-gated manual model. If automatic
  pull-request workflows are ever introduced, set fork approval to all external
  contributors and keep secrets unavailable to fork runs.
- **CodeQL:** default setup is already active; optional query-suite changes
  should be evaluated against false positives and only made in repository
  settings, not by adding a competing CodeQL workflow.

## Local validation

Static checks that do not compile or execute product code can be run locally:

```sh
actionlint
zizmor --offline .github/workflows
ruby -e 'require "yaml"; Dir[".github/**/*.yml"].each { |f| YAML.safe_load_file(f, aliases: true) }'
perl scripts/check-project-guidance.pl
perl scripts/check-license-notices.pl
perl scripts/validate-agent-knowledge.pl --scope worktree
for script in scripts/*.pl tests/*.pl tests/agent_knowledge_validator/*.pl; do perl -c "$script"; done
sh -n scripts/check-date-parser.sh
```

Remote security features and workflow execution are validated only after an
authorized push and manual dispatch. Do not describe a locally validated
configuration as remotely verified.
