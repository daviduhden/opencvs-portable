---
name: cvs-protocol
description: Develop and validate Portable OpenCVS command, RCS, working-copy, and client-server interoperability behavior.
---

# Cvs Protocol

Read [compatibility boundaries](../../../docs/compatibility.md), [test evidence rules](../../../docs/testing.md), and the actual request/response tables in `src/remote.c`, `src/client.c`, and `src/server.c`. Preserve byte counts, binary mode, Entries/Root/Repository data and RCS revisions. Never infer support from a method name or dispatch entry.

Exercise `tests/integration.pl` through hosted CTest using `--suite core`, `security`, or `interop`, an explicit GNU CVS peer, SSH-shaped transport shim and native filesystem helper. Keep repositories disposable; compare bytes and revision/tag behavior in both peer directions. The shim does not establish SSH authentication or encryption. Retain explicit errors for unsupported pserver/kserver/gserver/fork, compression and disabled watch/edit commands. Do not use GNU CVS implementation code to replace OpenCVS or drop a failing interoperability case.

## Maintenance & Continuous Learning

Use OpenBSD OpenCVS as the authority for command and wire behavior. GNU CVS
tests establish interoperability only for behavior OpenCVS supports. Preserve
the explicit pserver exclusion and upstream's removal of SSH port forwarding
from CVSROOT. Configure the transport port through SSH or `CVS_RSH`. For an
unimplemented request, check history before calling its absence deliberate.

When testing root selection through `.cvsrc`, keep global default option
arguments alive until command cleanup. The option parser borrows string
values for the root, editor and temporary directory.

Update this skill when changes invalidate guidance within its scope.

For an ordinary modified file upload, the Entry timestamp field is empty.
The following Modified request carries the state and bytes. A checkout
timestamp on the wire can match the peer's temporary file timestamp and hide
a real modification. Preserve conflict markers independently.

Treat a terminal protocol error and a later transport failure as distinct
observations. An acknowledged command may have published changes before an SSH
exit failure. Check the repository before retrying a write. Use the loopback SSH
job to verify real authentication and transport, and keep the process fixture
for repeatable framing and failure tests.

Check `core.remote_commit_message_file` when changing message handling.
Use the local file name only on the originating client. Verify the text,
including continuation lines, in the resulting archive.

Keep the message for each of add, import and commit private to that
command. Check repeated message options and an unchanged working copy,
including the path that returns without publishing a revision.

Use `core.server_command_sequence` to check multiple commands on one
connection, including two distinct sets of arguments. Count the terminal
replies. Check ownership of both vectors at session cleanup.
Preserve the active root and working directory selection while resetting
the process directory and the option parser before the next request.

Validate server file operands, checkout destinations and module arguments
before use. Keep the relative path check separate from validation of
internal repository paths. Exercise `core.remote_nested_operand` on the
native transport.

Record client targets before receiving replies. Use `core.remote_checkout_targets`
for default and renamed checkouts, and
`security.untrusted_server_responses_preserve_working_copy` for file selection.
Read-only commands and negotiation have no working-tree targets.
