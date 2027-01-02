---
name: build-and-test
description: Configure and assess Portable OpenCVS manual hosted builds, native test matrices, parser generation, and artifacts.
---

# Build And Test

Use [the build contract](../../../docs/building.md), [tests](../../../docs/testing.md), and [.github/workflows/ci.yml](../../../.github/workflows/ci.yml). Local product configuration, compilation, parser generation and execution are not authorized in the current project policy; do not run a local compiler or container as a workaround.

Dispatch `gh workflow run ci.yml --repo daviduhden/opencvs-portable --ref BRANCH` only for an authorized pushed revision. Native jobs build the versioned date.c. The parser job regenerates separately and checks parity with the recorded byacc package and grammar hash. Inspect exact job logs, CTest case results, sanitizer results and native DLL inspection. Use `gh run view RUN_ID --log-failed` and artifact downloads for evidence. Check core/security/interop coverage and explicit skips, compiler/OS/libc/architecture, and package provenance. Verify the extracted source builds with its own parser. Do not claim Windows from MinGW compilation alone or publish a package from a failed critical test job.

For a CI audit, retrieve paginated runs, job logs, and artifacts with `gh`.
Record compiler, target, configuration, and exact SHA in `docs/ci/`. Group
diagnostic cascades by root cause, then review equivalent call sites on every
target. Record jobs blocked before tests separately from executed failures.

When configuration succeeds but an executable fails to build, record the
last completed target. A compatibility archive or a generated parser artifact
does not establish that the full executable linked or that CTest started.

When many cases share a setup or cleanup failure, record the first failing
operation and separate it from independent assertions. Preserve the original
cases so the next run exposes downstream failures once setup works.

Record the effective test identity when checking GNU CVS interoperability.
Validate a known-good archive fixture before interpreting its negative cases.
Use a volatile function pointer in the reallocarray overflow test to check
the runtime errno and allocation contract independently of optimizer
assumptions from the system declaration.

Check real output files after commands that report success. For wire
interoperability, verify the test transport's argument contract separately
from protocol and repository failures.

Record whether failures vary with destination existence, open handles, or
cleanup order. Compare the smallest existing regression variants before
making another platform-specific change.

Set a concurrency case's subprocess deadline beyond the lock retry interval
when a contender can legitimately sleep before succeeding. Keep the override
local to that case and report how long the contender waited. For the hosted
Windows checkout benchmark, apply the subprocess timeout to its dedicated
invocation and retain every sample size and content assertion.

## Maintenance & Continuous Learning

After `validate-perl` rewrites files, rerun it for the final static result.
Use lexical Perl handles and bind them to localized names for `open3` direct
file redirection. Preserve binary mode and separate stdout and stderr capture.

Run the native Windows jobs after include sorting. Linux may select libc regex
and never compile the fallback, and the Windows dirent shim can read feature
flags before the rest of the forced compatibility header is processed.
Keep `utils.h` ahead of `regex2.h` in `regcomp.c`, `regexec.c` and
`regfree.c`. Preserve the checked-in parser and compare notices after a
formatter has reflowed comments.

Run Agent Knowledge Validation against the full change range. When code and
guidance land in separate commits, select the commit before both so the
validator can see the implementation and its corresponding instruction updates.

Check terminal diagnostics and JSON independently. Require escaped
controls in displayed paths and execution diagnostics on stderr. Decode
JSON before checking that each original file name survived. Include Unicode
separators and ordinary accented names in the same fixture.

For comment-only changes, compare executable text before selecting the hosted
revision. Perl fixture heredocs and workflow block scalars can contain
comment-looking lines that are data or shell input. Check those blocks in
full. An existing hosted run only validates the revision it checked out.

The repository-wide formatter can sort `portable_config.h` below system
headers even when its adjacent comment describes the dependency. Compare
the include block with the source before applying formatter output.

Exercise a command-specific .cvsrc option through normal command dispatch
under the sanitizer matrix. Test multiple relative operands after a
working-copy callback skips an invalid directory. The native filesystem
probe must use the product's long-path manifest when testing getcwd
round-trips and relative operations from a long directory.

Use the shared manual inventory for Unix installation and to build Windows
help in the manual workflows. Validate rendering, local references and
search data before sharing the CHM artifact with the Windows jobs. Verify
the exact CHM bytes after extraction from every Windows package.

Free Pascal chmcmd adds a stock plain-text `_#_README_#_` member outside the
HHP file list. Check its text separately from the rendered topic bytes and
retain the rejection of unexpected members.

For OpenBSD Debug and Release jobs, keep rsync enabled when updating
`vmactions/openbsd-vm` (v1.5.0). The `openbsd {0}` shell copies logs back
after a failed command so the runner can upload the evidence. Check the
original command status as well as the uploaded logs.
