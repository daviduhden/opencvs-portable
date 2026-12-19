# Security policy

Portable OpenCVS is an independent, native C port of OpenBSD OpenCVS for Linux
and Windows. It is development software. No release is designated production-stable
merely because it compiles. The [initial audit](docs/initial-audit.md) records
inherited risks; [the security model](docs/security.md) describes trust
boundaries, remediation requirements, and residual limits. Maintainer
procedures for GitHub Security features are documented in
[the GitHub security guide](docs/github-security.md).

## Supported versions and scope

There is no stable release line and no guaranteed security-update window or
backport commitment at this time. Security fixes are prepared on the default
branch (`main`) and are included in subsequent prereleases when the native
Linux, Windows, interoperability, and security gates pass as described in
[the release procedure](docs/releasing.md). A published prerelease is a
development snapshot, not a promise of long-term support. If a security
advisory is published, it identifies the affected and fixed revisions or
versions; use the latest qualified revision on `main` or a prerelease that
contains the fix.

Reports should cover this repository's implementation and automation,
including `src/`, `compat/`, `platform/`, `scripts/`, build and package
definitions, and `.github/` workflows and security configuration. Vulnerabilities
in upstream OpenBSD OpenCVS should also be reported to the OpenBSD project when
applicable; this project's policy does not replace upstream handling. Imported
BSD helpers and the generated date parser are tracked in the provenance records
and retain their original notices.

External dependencies are not vendored. OpenSSH is an optional external runtime
requirement for SSH remote access. CMake, C compilers, Ninja, Perl, GNU CVS,
byacc, mandoc, 7-Zip, and Free Pascal CHM tools are build, test, or packaging
tools. Report vulnerabilities in those projects to their maintainers. The
compiled product does not require OpenSSL, LibreSSL, or zlib.

## Reporting a vulnerability

Use GitHub Private Vulnerability Reporting as the preferred private channel:

<https://github.com/daviduhden/opencvs-portable/security/advisories/new>

This feature is enabled for this repository. If the private reporting form is
unavailable, use the repository's **Security** tab to request a private contact
channel from the maintainer. Do not post exploit payloads, credentials, private
repository data, or vulnerability details in a public issue, pull request,
discussion, commit, workflow log, or artifact. Public issues are for ordinary
functional and portability defects only; see the
[issue template configuration](.github/ISSUE_TEMPLATE/config.yml).

Useful reports include:

- the exact revision, tag, commit SHA, or package name/version;
- operating system, architecture, compiler, ABI/libc, and build configuration;
- access method (local working copy, SSH client/server, or server stdin/stdout);
- a minimal synthetic repository, protocol transcript, or command sequence;
- expected and observed behavior, including affected files or operations;
- relevant sanitizer, debugger, or test diagnostics with secrets redacted; and
- an impact assessment or suggested fix if available.

Use disposable directories and synthetic data. Do not run destructive
experiments on a real CVS repository or another user's system. Redact
credentials, personal data, and private repository contents from logs and
attachments. If a credential was exposed, revoke and replace it through the
service that issued it immediately; removing it from Git history does not make
a leaked credential safe.

## Coordinated disclosure and advisories

Keep reports private while the issue is investigated and a fix is prepared.
Do not publish proof-of-concept details or disclose the report elsewhere before
coordinated disclosure. The maintainer evaluates scope, impacted trust
boundaries, and affected revisions using the criteria in
[the security model](docs/security.md).

When a fix is needed, the maintainer can use a draft GitHub security advisory
and, if required, its temporary private fork to prepare and review the change.
The fix should include focused regression tests and must pass the authorized
manual native CI matrix before qualification. Public advisories should describe
affected and fixed versions or revisions, impact, credit when accepted, and any
mitigation when a fix is not yet available. A CVE identifier can be requested
through GitHub Security Advisories when appropriate and authorized; requesting
a CVE does not publish the advisory. No advisory is published and no CVE is
requested without the maintainer's explicit authorization.

Published advisories are listed at:

<https://github.com/daviduhden/opencvs-portable/security/advisories>

When an advisory is published, keep its affected/fixed version information
consistent with the qualified tag, release notes, and checksums in the
[release procedure](docs/releasing.md). If a changelog is added later, record
the advisory identifier and fixed version there as well. Do not include
sensitive details in public issues, comments, pull request descriptions, CI
logs, or documentation before coordinated publication.

## Dependency and supply-chain policy

This repository has no package-manager manifest or lockfile for its C product.
Imported OpenBSD code is recorded in `provenance/manifest.json`,
`provenance/compat-manifest.json`, and `provenance/portability-changes.json`.
Build and test tools are installed by hosted workflows or provisioned in pinned
containers; they are not shipped with the executable. GitHub Actions
dependencies are tracked by the dependency graph and reviewed by the Dependabot
version-update configuration in [Dependabot configuration](.github/dependabot.yml).

GitHub Dependabot alerts and security updates are enabled for the repository.
Secret scanning and push protection are enabled. CodeQL default setup analyzes
C/C++ and GitHub Actions; the manual CI audit uploads zizmor SARIF to Code
Scanning, and the release audit runs the same zero-finding zizmor gate. All
workflows remain manual, owner-gated, least-privilege, and pinned to full
action commit SHAs; see
[the GitHub security guide](docs/github-security.md) for the current verified
state and administrative recommendations.

Report suspected vulnerabilities in dependencies through the private reporting
channel above rather than a public issue. Do not add artificial dependency
manifests, suppress security updates without a documented technical reason, or
disable existing security checks to obtain a passing run. Runtime safety must
not depend on fake sandbox functions or disabled diagnostics.
