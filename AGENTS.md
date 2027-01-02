# Portable OpenCVS agent instructions

Portable OpenCVS derives from OpenBSD `usr.bin/cvs` at the revision in
`UPSTREAM`. Original authors retain credit; this is an independent project.
The existing import commit and `provenance/manifest.json` are the baseline.

## Architecture and ownership

Portable OpenCVS follows OpenBSD OpenCVS. Use GNU CVS as an interoperability
peer for shared behavior. Before adding a command, option, protocol handler or
configuration key, check the pinned upstream source and its history for an
explicit exclusion or reversal. Preserve those decisions across platforms and
build configurations. Record unsupported features with uncertain intent
separately. See [compatibility boundaries](docs/compatibility.md).

- `src/`: CVS/RCS implementation. Preserve `$OpenBSD$` markers and notices.
- `compat/include/portable.h`: forced inclusion, feature-selected libc
  declarations, namespaced BSD getopt, and portable initialization.
- `compat/common.c`: per-stream fgetln lifetime, formatting, argv parsing.
- `compat/linux/process.c`: POSIX spawn/pipes/wait; no implicit shell.
- `platform/windows/process.c` and `compat/windows/`: native Win32 UTF-8/Wide
  adapters and explicit process handle inheritance. No POSIX runtime.
- `compat/imported/`: narrowly imported BSD helpers with separate provenance.
- `generated/date.c`: intentionally distributed, public-domain yacc output.
- `tests/`: native C helpers and Perl black-box tests, isolated temporary data.
- `scripts/`: non-destructive upstream staging, knowledge/import validators.

Consult the specialized agents under `.github/agents/` and matching skills
under `.agents/skills/` for upstream, Linux, Windows, architecture, security,
tests, CI/CD, and documentation. The execution environment has limited agent
slots: run roles as capacity permits, with disjoint file ownership. Root
integration owns shared interfaces and source changes; workers report before
changing another worker's files. Centralize commits and publishing.

## Session execution constraint

The user requires all compilation and product test execution in manual GitHub
Actions. Do not configure CMake locally: feature checks can compile probes.
Do not run native or cross compilers, parser generators, or product binaries
locally. Inspect and edit source, then use `gh workflow run ci.yml --ref main`,
`gh run view`, and `gh run download` for actual build/test evidence. Complex
test scripts must be Perl, not Python. Simple shell is acceptable.

## C, compatibility, and security

Use C99 and OpenBSD style; MSVC may use its supported C11 mode. Preserve
upstream algorithms unless an audited defect or platform contract requires a
change. Detect missing libc features; do not duplicate available APIs. Keep
Windows implementation details in its backend, not scattered source ifdefs.
Every new code file and every modified imported code file must contain the
complete notice from `LICENSES/ISC.txt`, including the exact 2026 David Uhden
Collado copyright and email. A short SPDX identifier alone is insufficient.
For imported files, scope this additional notice to Portable OpenCVS changes
and preserve every original notice. Do not relabel unmodified imported or
generated upstream code. Run `perl scripts/check-license-notices.pl` after edits.
Never stub security or process functions to return success. No fake fork,
pledge/unveil, sandbox, Unicode conversion, filesystem lock, or permission
semantics. The `exec` and `error` pledge promises are forbidden. Document
actual restrictions; reject unsupported data rather than corrupt it.

Treat RCS files and protocol input as hostile. Check lengths, integer
arithmetic, path components, link traversal, binary I/O and atomic replacement.
Spawn explicit argv without an implicit shell; append generated arguments as
separate elements. Never place user filenames into shell strings. Preserve
licenses and Caldera's advertising acknowledgment in documentation/packages.

For working-copy metadata, keep the old CVS/Tag until a checked close
and replacement succeed. Report directory sync failures separately because
the new selection may already be visible. Preserve dry runs and raw
import/export trees without administrative writes.

## Validation, maintenance, and delivery

The CI commands are CMake configure/build, CTest, dependency audit, and CPack;
see `docs/building.md` and `docs/testing.md`. Report actual runner, compiler,
job, SHA, failures and skipped cases. A successful compile is not a functional
or interoperability pass. Do not call a platform supported before its native
job and relevant tests pass. Never publish stable packages with critical
failures. All workflows are owner-gated `workflow_dispatch`, least privilege,
with actions pinned to full commit IDs. Audit them with zizmor. When
updating MSYS2 in CI, apply the same commit pin to the release workflow.
Check the base distribution in the action release notes as well as its
input schema. A new snapshot can change the UCRT64 toolchain even when
the package list stays the same. Verify the native MinGW tests, import
audit and ZIP contents before accepting a new snapshot.
Keep the OpenBSD 8.0 jobs on the verified `vmactions/openbsd-vm` v1.5.0
commit. Omit `dns-server` to inherit the runner DNS configuration.

Use `ubuntu-latest` for
Ubuntu amd64 hosts. The CI matrix runs on amd64. Use the same Alpine image digest in the musl CI and
release jobs. Keep the parser container on the distribution that
provides the byacc package recorded in `generated/GENERATOR.txt`. Update
the provenance hash alongside the generated C file and generator record.

Before completion, review affected agents/skills, update only changed
contracts, validate their links and metadata in CI, and report **Agent & Skills
Synchronization** with actual checks and PASS/FAIL. Avoid cosmetic instruction
edits and maintenance loops. Use the user-configured Git identity and available
GPG key; never add agent authorship or coauthor trailers. Make focused commits.

For updates, use `scripts/upstream-stage.pl` to obtain an isolated candidate;
review the three-way differences against baseline and local changes. Never
automatically overwrite source. Update both provenance manifests, licenses,
parser output, relevant documentation and test evidence after a reviewed sync.

Keep local and remote `commit -F` behavior aligned. The originating process
reads the message and sends its text with the standard message option.
Run the native transport fixture with a multiline file and verify the
resulting revision log. Keep each command's message ownership explicit.
The add command borrows the active argument. Import and commit own their
messages and release them on every normal return, including empty changes.
Between complete server commands, return to the session workspace and
restart argument parsing. Preserve session-owned option strings until
their last consumer has finished. Each command owns its argument vector
from allocation through the single session cleanup loop.
Check server operands before module lookup and file access. Keep absolute
internal repository paths separate from relative wire paths.

Bind file and metadata responses to the local operands before writing.
Keep the requested checkout destination, recursion policy and exact file
selection independent of the server's repository names. Never transfer
a working file into a CVS administrative directory.

Publish Root, Repository and Tag as complete records. Check the directory
type before staging, preserve existing Entries and report failures after
publication separately from staging errors. Keep the parent directories
under trusted control during an update.

## GitHub security integration

The public security policy is `SECURITY.md`; maintainer procedures for private
reporting, advisories, CVE requests, and GitHub settings are in
`docs/github-security.md`. Private Vulnerability Reporting is enabled. Use
GitHub Security Advisories for private fixes and publication only with explicit
owner authorization. Never put vulnerability details, exploit payloads,
credentials, or private repository data in public issues, pull requests,
comments, workflow logs, artifacts, or documentation before coordinated
disclosure.

Keep every workflow manual and owner-gated on `workflow_dispatch` with explicit
minimal permissions, full-SHA action pins with version comments,
`persist-credentials: false`, `timeout-minutes`, and concurrency groups. CodeQL
default setup is configured remotely for `actions` and `c-cpp`; do not add a
`codeql.yml` advanced workflow while default setup remains active. `ci.yml`
uploads zizmor SARIF under category `zizmor` and rejects findings in a separate
gate. Keep plain zizmor output in `release.yml` to fail on findings with
read-only audit permissions. For prerelease qualification, verify the
annotated tag against `GITHUB_SHA` before running any build job. Use the
dispatch commit for every checkout, including the publication job. The tag
object and its target must still be rechecked at handoff.
Keep the zizmor action pin and CLI
version synchronized between `ci.yml` and `release.yml`, using the zizmor
release shipped by the action tag. Verify each action commit SHA against its
release tag. Since zizmor-action 0.10.0 the action fetches a hash-verified
standalone wheel with `curl` and `unzip` instead of Python and pip, so validate
action upgrades with the manual static audit. Generate ephemeral loopback SSH
test keys with RSA-3072 or P-384 so the zizmor weak-keygen audit stays clean;
do not suppress audit findings. Grant `security-events: write`
only to the `ci.yml` audit job. Dependency review runs
only through its manual owner-gated workflow with explicit base/head refs;
license checks stay disabled until the project defines a license policy.
Dependabot version updates cover only GitHub Actions because no package-manager
manifest exists for C or imported BSD helpers. Do not fabricate manifests or
SBOM data, and do not add ignore rules that hide security updates. Secret
scanning, push protection, generic pattern scanning, validity checks, Actions
pin enforcement, rulesets, and branch/tag protection are remote repository
settings: document and request them, but do not change remote settings,
signing, or publication credentials without explicit owner authorization.

Use the optional `audit_only` input of `ci.yml` for static checks without
upstream staging, native builds, or packages. Keep full verification as the
default. All native jobs must depend on the parser or Windows help gates.

## Diagnostic and regression policy

### Continuous Agent & Skills Maintenance

Update this file and at least one relevant `.agents/skills/*/SKILL.md` with
substantive operational guidance in the same change range as project changes.
Record reusable platform assumptions, CI evidence, or constraints that the
change introduces or corrects. Use the manual Agent Knowledge Validation
workflow with the commit before the change range as its base.

The Perl validator follows the openutils Agent Knowledge Validation 1.0.0
contract and adds the Portable OpenCVS requirement to update both files.

For validator output changes, check both the human and machine formats.
Keep control characters in file names escaped in terminal output and
preserve the original paths in decoded JSON. Neither rendering mode changes
the status or exit code. Include Unicode separators as well as ASCII
controls when checking this distinction.

For every compiler warning, build failure, crash, portability defect, test
failure, sanitizer report, or data integrity problem, record the originating
run and SHA (or mark the finding as static). Trace the root cause through
declarations, implementations, callers, and similar patterns across OpenBSD,
Linux, and Windows. Review the relevant inventories under `docs/ci/` before
changing a subsystem. Add a focused regression for important fixes and keep
upstream notices and provenance intact. A historical run provides evidence
only for its own SHA. Use manual CI for behavioral validation. Publication
requires permission when the task prohibits commits or push.

For a follow-up audit, compare the new SHA with the prior failing revision.
Record successful intermediate targets and regressions separately. The Windows
checkout benchmark has its own subprocess timeout. Keep that budget separate
from the functional test limits. Trace
warnings in generated parser sources back to the grammar or generator before
changing build flags.

When suites first reach execution, trace shared setup and cleanup failures
before attributing each failed assertion to a separate product defect. Record
sanitizer findings independently, including findings from successful paths.

Treat cancelled runs as incomplete. Record the last completed stage per job
and retain diagnostics already emitted before cancellation.

Record successful stages before failures. Keep dependency inspection separate
from test outcomes when a native executable was successfully built.

For resource lifetime failures, audit ownership across cwd changes and
cleanup. Keep temporary server state distinct from persistent working-copy
metadata. Use native failure stages to distinguish platform semantics from
test fixture assumptions.

The server owns its temporary workspace through cleanup, including when a
client requests a dry run. Keep repository lock tracking through confirmed
withdrawal and distinguish a cleanup error from a publication failure.
Validate package digests at the handoff between producer and release jobs,
and keep read-only release preparation available through manual dispatch.
When using native BSD-style queue headers, verify each required macro or
restrict traversal to the basic operations available across the matrix.
On Win32, exercise a relative child operation after changing to the server
workspace as well as testing its creation and deletion.

For wire commits, distinguish working-copy timestamps from protocol file state.
Verify a new checkout reads the submitted bytes even when the remote commit
reports success and emits no output.

Build the versioned date parser in native CI. Generate a separate hosted copy
with the recorded byacc package and compare the bytes before qualifying builds.
Validate the provenance and build of the extracted source package independently.
Keep allocation-overflow tests observable in optimized builds and exercise
them with both the system allocator and the portability fallback.

Keep repository locks through archive publication or the close that publishes
an archive. A successful rename may precede a durability or cleanup failure.
Preserve any remaining archive and report the completed operation accurately.
When testing the restricted server profile, keep the authorized root under
operator control and verify the wire result as well as the repository state.

For native Windows deletion-sharing tests, use a data handle to deny delete
sharing. Attribute-only handles do not model the same sharing contract.
Allow a contender at least one full lock retry interval before the regression
driver times it out. Keep the timeout override specific to the concurrency case.

When `validate-perl` applies formatting, rerun it to verify a clean pass. Keep
the integration runner's direct file redirection when changing handle syntax.

Preserve dependency-sensitive include order during C formatting. Load the
feature configuration before any compatibility shim and the BSD regex utility
types before the internal regex structures.
Review formatter output for all three fallback regex translation units,
including `regfree.c`. Check parser parity and imported notices before
accepting a repository-wide formatting pass.

For formatting-only changes to imported files, retain the original notice
blocks byte-for-byte. Check the exact staged tree and update the portability
inventory without including a separately modified generated parser.

For comment-only reviews, compare C tokens and logical preprocessor lines
and check the exact contents of Perl and workflow literals, including
heredocs and YAML blocks. Keep fixture and protocol bytes intact. Report
static equivalence separately from hosted runtime evidence for the same SHA.

Run repository-wide C formatters on an isolated source copy when they cannot
exclude generated or vendored files. Before applying the output, compare
leading notices and retain the feature-header order in portable.h.

Keep command-specific .cvsrc storage alive until cleanup because command
options can borrow strings from it. A working-copy callback that changes
cwd must restore it before returning to the operand walker. Convert a Win32
extended prefix only on an OS-returned path and keep caller-supplied device
namespaces rejected. Verify a prerelease signer's key before dispatch.

Maintain manual content in the original sectioned sources. The Windows help
job uses the same inventory as Unix installation. A Windows ZIP must carry
the validated CHM from its source revision. Keep generated topics, projects
and CHM files in the build or artifact directories.

When a CHM verifier rejects an extra member, trace its origin in the
selected compiler. Validate the exact member name and expected content
before accepting compiler-specific output.

For repeated init, check the normal file/archive pair, an orphan archive
and a symbolic link separately in core.init_absent_root_and_repeat.
Keep the no-follow descriptor validation and exclusive creation paths
distinct. Run the core suite on both POSIX and Windows.

RCS lines borrow counted byte ranges. Check keyword expansion both at EOF
and before another line. Keep ownership of any inserted lines explicit so
the common line-list cleanup can release them after either output path.
