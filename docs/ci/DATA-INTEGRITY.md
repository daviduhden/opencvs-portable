# Data integrity evidence and release boundary

Evidence cutoff: November 20, 2026. This inventory covers the two accessible
[GitHub Actions runs](https://github.com/daviduhden/opencvs-portable/actions):
[44752958590](https://github.com/daviduhden/opencvs-portable/actions/runs/44752958590)
at `aca3007c760ff359b922144486f7eed3d2de06c3`, and
[44754537542](https://github.com/daviduhden/opencvs-portable/actions/runs/44754537542)
at `1038f5afb14df469723b711e71a76e8a6618f13c`.
Use the linked GitHub Actions runs to retrieve the job logs and artifacts.

Both concluded **failure**. Parser and audit jobs succeeded in both; every native
compilation job failed. No local build, configuration, or test was performed for
this audit. Source changes after those SHAs remain unverified until a new hosted run.

The accessible runs establish no successful CVS write/read cycle. They therefore
do not establish safe commit, update, import, merge, binary handling, Unicode
names, archive rewrites, or repository locking. No stable release is justified.

High-priority future gates are exact-byte binary round trips; RCS archive reopen;
conflict preservation; no writes outside the sandbox; root-boundary/path checks;
exclusive locking; interrupted atomic replacement; Unicode and long paths;
Windows reserved names/ADS/reparse behavior; and explicit failed operations that
leave repositories unchanged. Test helpers must remove only generated private
sandboxes, never user repositories.

All source/feature changes described in these inventories are uncommitted and
unpublished audit work until the owner authorizes publication. No product build,
configuration, test, repository mutation or live CVS data experiment was run
locally. Future results must identify the tested SHA instead of attributing
historical failed-run logs to current working-tree code.

## Follow-up on fd0ed04

**DATA-301.** Sticky dates in Entries and Tag previously used independent numeric scans. A value that parses but normalizes to a different calendar date can select the wrong revision. Both readers now validate field bounds and verify the UTC round trip. The prepared regression checks that an invalid calendar date leaves Tag, Entries, and working bytes intact. CI verification is pending.

Evidence: [native matrix 44760299305](https://github.com/daviduhden/opencvs-portable/actions/runs/44760299305) and [OpenBSD 44760299315](https://github.com/daviduhden/opencvs-portable/actions/runs/44760299315), both at `fd0ed043ee5521637c2c9c738f583b8b4a17f2da`. Local changes require a new published revision for validation.

## Follow-up on b79f865

DATA-401. Repeated init hits EEXIST opening checkoutlist. Preserve existing repository files instead of truncating or regenerating them. DATA-402. An import source is not a working copy and must not gain Entries during cleanup. Review other read-only archive and directory walks for the same ownership issue.

Evidence at `b79f865ec6563a6f7943fda4fc607beed16cee76`: [native matrix 44918160599](https://github.com/daviduhden/opencvs-portable/actions/runs/44918160599), [OpenBSD 44918164184](https://github.com/daviduhden/opencvs-portable/actions/runs/44918164184). Local fixes await CI.

## Follow-up on 9d03e23

DATA-501. OpenBSD accepts committing an unresolved merge conflict. Its archive must remain unchanged until the working conflict is resolved. DATA-502. Windows archive rename failures require checking the replacement lifecycle and retaining the old archive on error. No successful Windows archive replacement is inferred.

Evidence at `9d03e23347299f4b652d26dbb828b7cced1ebea1`: [native matrix 44918836788](https://github.com/daviduhden/opencvs-portable/actions/runs/44918836788) (cancelled overall), [OpenBSD 44918836951](https://github.com/daviduhden/opencvs-portable/actions/runs/44918836951) (failed, jobs 136890189891 and 136890190132). Local changes await CI.

The local commit check now counts unresolved conflict markers as a blocking
conflict. The existing lifecycle case exercises rejection followed by a
resolved commit. Classification now releases earlier Entries and RCS state
before rebuilding it, and commit releases its module lookup result.

Follow-up static review found that Win32 treats zero file attributes as
“leave unchanged.” The read-only transition now uses NORMAL when no other
attributes remain. Rename reports restoration failures. If the move succeeds
and source metadata restoration fails, the new name already exists and its
attributes require review. This sequence is not a transactional metadata
replacement. CI verification remains pending.

## Follow-up on ba0ad43

DATA-601. The unresolved conflict rejection still fails in CI. Review classification paths that mark a file up to date before conflict state is considered. DATA-602. Failure to replace a Windows RCS archive is still visible. Verify final archive bytes and keep the old file intact on failed replacement.

Evidence at `ba0ad436b3c0cc0ec04e72f9c98982765cb7c486`: [native matrix 44920499963](https://github.com/daviduhden/opencvs-portable/actions/runs/44920499963) and [OpenBSD 44920500268](https://github.com/daviduhden/opencvs-portable/actions/runs/44920500268). The local changes await CI.

Local export now keeps a translation from the selected repository module to
its output directory, including renamed output. A nested export regression
checks file bytes and the absence of CVS administrative directories.

## Follow-up on 4646494

DATA-701. The failing Win32 replacement must keep the old archive. Continue checking bytes and read-only attributes in all handle variants. DATA-702. Server cleanup deleted its private tree before flushing the cached Entries list. Local cleanup discards that private cache before removal and preserves ordinary working-copy synchronization.

Evidence at `4646494cf36970b37689580587497610321318db`: [native matrix 44923879403](https://github.com/daviduhden/opencvs-portable/actions/runs/44923879403) and [OpenBSD 44923879331](https://github.com/daviduhden/opencvs-portable/actions/runs/44923879331). Local changes await validation.
# Publication and recovery contract

OpenCVS coordinates its writers with the repository directory lock. New RCS
files are staged beside their destination. For an Attic transition, the completed
destination is published before removing the old name. A failure after publication
can leave both names and produces a partial-publication diagnostic. External
writers that disregard the lock can race the destination check.

On POSIX, archive publication and Entries journal compaction synchronize the
parent directory. Windows flushes file data and uses the native rename contract.
Directory-entry durability after power loss is unverified on Windows. A reported
directory sync failure can arrive after publication and requires checking the
repository state before retrying.

## Sticky selection publication

Static finding at `753e0cd`. The update and administrative setup paths
reached a direct truncating write to CVS/Tag with unchecked output and close.
The writer now stages the selection beside Tag, checks formatting, writing,
flush, file synchronization and close before replacement, then synchronizes
the parent. Like Entries, a new Tag uses private temporary-file permissions
on POSIX. The replacement does not preserve previous inode permissions.
A failure after replacement can leave the new selection visible. There is
no transaction across Tag, Entries and working files.

The integration suite checks symbolic, numeric and date selections. The
private POSIX size-limit case checks a short write and cleanup. Windows
replacement and directory durability retain the limitations above.
Native execution remains pending.

## DATA-401 follow-up on repeated init

[Run 50583715121](https://github.com/daviduhden/opencvs-portable/actions/runs/50583715121)
at 82dd169 failed core.init_absent_root_and_repeat on Linux and Windows.
The descriptor change in f4fe601 checked checkoutlist,v before looking
for checkoutlist. Normal pairs therefore triggered the orphan diagnostic.
The sticky tag checks passed independently on Clang.

Inspect the administrator file with a no-follow open and fstat. Only
absence permits the orphan check and exclusive creation. A competing
creator can cause init to fail. Do not initialize a repository concurrently.
This does not make the file and archive a single atomic transaction.
