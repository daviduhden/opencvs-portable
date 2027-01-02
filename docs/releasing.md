# Releases and binary artifacts

Initial releases are prereleases. Do not mark a version stable while native
Windows, interoperability, security or data-integrity gates fail or remain
unverified. A compiler pass alone is not a release qualification.

The manual native matrix packages successful target builds with CPack. Artifact
names identify source SHA, architecture, ABI/platform and compiler. Linux glibc
and musl archives are separate; neither is a universal Linux binary. Windows ZIPs
must include `opencvs.exe`, `opencvs.chm`, the original notices and version data,
and must pass native PE import inspection. No Authenticode certificate is created
or assumed.

Use `build-info.txt` to identify the configured Portable OpenCVS package
version and the source revision. The selected signed tag identifies the hosted
prerelease. The output of `opencvs -v` identifies the inherited OpenCVS engine.

The [release workflow](../.github/workflows/release.yml) gates the selected
prerelease tag on Linux x86-64 Release (glibc GCC, Clang, Clang with
sanitizers and musl) and Windows x86-64 Release (MSVC, clang-cl and MinGW).
GNU CVS interoperability is required in each Linux job. Debug, ARM64 and
experimental OpenBSD evidence comes from the separate manual workflows.
Release requires a reviewed existing annotated OpenPGP-signed tag.
CI does not receive a private signing key.
Only the publication job receives `contents: write`. Dispatch is manual and
owner-gated. Leave `publish` false to run the full signed-tag qualification
and download the manifests, notes and checksums from `release-qualification`.
An explicitly authorized dispatch with `publish` true can publish only after
the same qualification passes.

The tag check requires an OpenPGP signature on the annotated tag and relies
on GitHub's verification result for both the tag and its target commit.
Before dispatch, the owner reviews the tag and confirms the signing key belongs
to the intended signer. The automated check has no project signing-key
allowlist. [Tag check](../scripts/release-check.pl)

[The release helper](../scripts/publish-prerelease.pl) validates the prerelease name, selected commit, expected
artifact set and nonempty files, generates SHA-256 checksums and compatibility
notes, and can invoke `gh release create --prerelease --verify-tag`.
Each producer records the validated archive's digest, source SHA, ABI and
compiler. Qualification and publication compare these values with the received
archive and the selected target. Publication rechecks the annotated tag object
and its target immediately before creating the release and stops if a release
already exists.
The parser job compares the checked-in output with the pinned generator.
Native package jobs extract the actual archive, compare the contained
executable with the tested binary and run it. The source package job
validates notices and builds and runs the extracted source without Yacc.
The release workflow builds help from the resolved tag commit. Every Windows
package must contain that same verified CHM, and the release handoff checks
the help digest in each producer manifest against the archived file.

Before dispatch, inspect the exact revision and its evidence, create/push the
reviewed signed prerelease tag through normal authorized Git operations, and
select that tag in the workflow. The dispatch ref must be the same signed
tag or the default branch at that exact commit. If the branch has advanced,
select the reviewed tag as the dispatch ref and verify the workflow on that
tag. The metadata check compares the signed target with `GITHUB_SHA` before
qualification. All jobs use that immutable dispatch commit.
Publication is an external mutation: an agent
must have explicit release authorization for that specific version. A prior
request to audit or package is not authorization to publish.

Retain run URLs, compiler/libc/runner versions, checksums, per-platform test/skipped
results and known limitations. DEB/RPM and ARM64 output are not advertised until
those artifact formats and architectures have actually been produced and tested.

## Security advisories and supply chain

When a prerelease contains a fix for a published security advisory, review the
advisory's affected/fixed version text, release notes, tag, manifests, and
checksums together so they remain consistent. Do not publish a security
advisory or request a CVE identifier without explicit owner authorization; see
[the GitHub security guide](github-security.md) and
[SECURITY.md](../SECURITY.md). The signed tag, owner-gated qualification,
producer manifests, and SHA-256 checksums remain the release trust path.
Artifact attestations, SBOM submission, or changes to signing and publication
credentials require explicit authorization before changing the release path.
