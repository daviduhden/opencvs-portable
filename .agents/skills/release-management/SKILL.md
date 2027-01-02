---
name: release-management
description: Prepare and publish authorized Portable OpenCVS prereleases using gated native CI, verified artifacts, and checksums.
---

# Release Management

Read [the release procedure](../../../docs/releasing.md) and [compatibility evidence](../../../docs/compatibility.md). Require the exact reviewed tag/commit, an existing annotated OpenPGP-signed prerelease tag, complete passing native matrices, expected architecture/ABI artifacts, original notices and source containing the generated parser. Keep credentials and private signing keys out of CI.

Use the manual release workflow and [the maintained release helper](../../../scripts/publish-prerelease.pl); inspect prepared notes and SHA-256 checksums before the external publication step. Publish only when existing explicit user authorization or an owner dispatch covers that specific tag/assets; do not ask again if it already does. A packaging/audit request alone does not authorize publication. The initial workflow enforces prerelease status and stops on an existing release instead of replacing assets. Never invent signing certificates or label unverified Windows/ARM64/DEB/RPM output stable.

For MSYS2 updates, compare the full setup action SHA and the UCRT64
package list in the release workflow against CI. Validate the new
snapshot with the manual native CI workflow on the candidate branch.
The audit-only run skips MinGW and cannot validate the toolchain.

The parser and CHM jobs use Ubuntu 26.04 containers on `ubuntu-latest`.
Keep their package pins aligned in CI and Release. When upgrading byacc,
update the generated parser, generator record and provenance hash together.

The musl jobs use Alpine 3.24.4. Keep the image digest aligned across CI
and Release, and verify the resulting musl archives in CI.

Keep the zizmor action pin and explicit zizmor CLI version synchronized
between `ci.yml` and `release.yml`, matching the CLI release shipped by the
action tag. When upgrading `zizmor-action`, verify the full commit SHA against
the upstream release tag and validate the candidate branch with the manual
static audit workflow. Starting with 0.10.0 the action downloads a
SHA-256-pinned wheel with `curl` and `unzip` rather than Python and pip; the
runner must provide both tools. `ci.yml` uploads SARIF under category
`zizmor` with job-scoped `security-events: write` and a separate zero-finding
gate; do not remove that fail step because zizmor's SARIF format exits
successfully when findings are present. Keep plain zizmor output in
`release.yml` so findings fail the read-only audit directly.

Dispatch from the reviewed signed tag or the default branch pointing at its
exact commit. The metadata job passes `GITHUB_SHA` as the expected target
to `scripts/release-check.pl`. If they differ, stop and check the selected
ref. All jobs check out the immutable dispatch commit. Preserve the tag
object and target rechecks in both preparation and publication.

Do not publish security advisories, request CVE identifiers, or alter artifact
attestation, signing, or publication credentials without explicit owner
authorization. Keep advisory affected/fixed versions consistent with release
notes, tags, manifests, and `SHA256SUMS`; see
[the GitHub security guide](../../../docs/github-security.md).

## Maintenance & Continuous Learning

Update this skill when changes invalidate guidance within its scope.
