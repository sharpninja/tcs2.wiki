# Slice 191 Status

Status recorded 2026-09-06. Implementation remains paused.

## Accepted baseline

The last accepted slice is Slice 190 at commit
`a67ee2aafa995ebce37db9e1b147eedef4f0ad2d`. Its
[completion receipt](https://github.com/sharpninja/tcs2/blob/a67ee2aafa995ebce37db9e1b147eedef4f0ad2d/artifacts/PLAN-TCS2-023-slice-190-2026-09-05.md)
records 612 Core tests, 390 Tool tests, and 1,300 reference-harness checks with
zero failures or skips. These are historical results, not tests rerun during this
documentation closeout.

That slice accounts for 97,728 discovered Roslyn cases and materializes
634 cases into 944 source programs. It grants zero executable parity credit.

## Rejected work and interrupted rollback

Slice 191 checkpoint `1ad09c28bb219786be34ed11678fd795a2b3769d` and its
subsequent working-tree changes were rejected. The operator directed a complete
rollback to Slice 190. The agent did not complete that rollback before work stopped.

The saved completion plan was corrected to exclude the unauthorized service
architecture and pause future implementation. That plan correction did not
perform the Git rollback.

The service protocol, broker, worker, installer, broker tests, and their
deployment-output directories were removed. The solution still references:

- `src/Tcs2.Execution.Protocol/Tcs2.Execution.Protocol.csproj`
- `tests/Tcs2.ExecutionBroker.Tests/Tcs2.ExecutionBroker.Tests.csproj`
- `tools/Tcs2.ExecutionBroker/Tcs2.ExecutionBroker.csproj`
- `tools/Tcs2.ExecutionWorker/Tcs2.ExecutionWorker.csproj`
- `installer/Tcs2.Execution.Setup/Tcs2.Execution.Setup.wixproj`

Those files are absent. The solution therefore has unresolved project references;
no successful build of this interrupted state is claimed.

The semantic-parity implementation, schemas, fixtures, dependency/build changes,
and untracked directory-lock and semantic-probe helpers still remain. The
checkpoint has not been reverted. Three-case outputs and higher candidate test
totals must not be represented as accepted evidence.

## Future scope and authority

A future Slice 191 attempt is limited to these Roslyn cases:

- `DoNotRemoveFPCastToWidenedType2`
- `KeepCastNeededToPickCorrectOverload`
- `DisallowNarrowingNullableNumericAsCast`

The intended proof transforms pinned C# through the public TCS/2 CLI and back to
C#, then independently compiles and runs both sides with Roslyn. A Windows
service, privileged execution broker, installer, or machine ACL provisioning is
not part of that scope.

Product work, the full rollback, and slice advancement remain paused until the
operator gives further instructions. The documentation closeout records the
state, refreshes MCP exports, and synchronizes a documentation-only commit; it
does not complete Slice 191 or resolve the pending rollback.

## Validation boundary

Documentation validation covers changed source Markdown links, the Wiki manifest and its source
files, generated Wiki contents, export archive integrity, and Git whitespace.
Code, tests, fixtures, schemas, project files, and build settings are excluded
from the documentation commit. Requirement status remains authoritative in MCP;
an export or successful documentation check is not implementation approval.
