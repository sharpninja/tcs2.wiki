# Agent Operational Guide

## Purpose

This guide defines the repository workflow for agents changing TCS/2 specifications, implementation, tests, generated evidence, requirements, or documentation.

## Current baseline

Human P5 approval was recorded on 2026-07-10. The source alpha exposes a .NET library and CLI for the `cs` and `tcs` document kinds and implements parts of the `sig`, `ast`, and `txt` contracts. Slice 190 is the last accepted parity milestone. Consult the [current project overview](../../README.md) before making a build, release, or conformance claim.

The active backlog covers TCSP, durable context workflows, language services, editor integrations, an MCP service with live AST caching, the Roslyn test-suite port, and release engineering.

## Sources of truth

Use these sources in this order:

1. The signed workspace marker and live MCP database for session, TODO, and requirement state.
2. [TCS/2 Draft RFC 0.2](../rfc/TCS2-Draft-RFC-0.2.md) for normative language behavior.
3. Schemas, grammars, fixtures, and manifests under `spec/` for machine-checkable contracts.
4. Implementation under `src/` and `tools/` for the current alpha surface.
5. Generated documents under `docs/Project/` as projections of the requirement database.

RFC 0.1 and `docs/source-proposals/` are historical and provenance records. Do not treat them as the current normative contract and do not delete them as stale documentation.

## Start-of-turn workflow

1. Read the repository instructions and signed marker.
2. Bootstrap and verify the MCP session.
3. Query the active TODO, recent session history, and linked requirements.
4. Inspect the working tree and preserve unrelated or untracked operator files.
5. Establish the exact SDK, package, and test baseline before changing behavior.
6. Record newly discovered requirements before implementing them.

Do not infer current state from an old handoff when a live MCP or repository query is available.

## Slice workflow

Every implementation slice follows BDPv4:

1. Scope the slice to explicit FR, TR, TEST, and TODO identifiers.
2. Write tests for every acceptance criterion before changing production code. Derive inputs and expected results from the contract or a pinned independent source.
3. Run the tests against correct mocks and use negative controls to prove that incorrect responses are rejected. Retain a passing mock run with all required cases executed.
4. Implement the behavior and bind the same inputs and assertions to production through the tested seam.
5. Run the focused production tests and retain the results.
6. Run the full applicable gate at the slice boundary and keep the TRX files.
7. Submit the full diff and applicable test evidence for independent hostile validation under the current operator rules.
8. Resolve material findings and repeat the affected tests and review before advancing.
9. Update requirement criteria and TODO checkpoints only when the resulting acceptance evidence supports the change.
10. Commit only intended files with the required agent trailers.

Zero failures and zero skipped tests are required at a slice exit. A passing unrelated test is not causal evidence.

## Change rules

- Preserve deterministic output and stable diagnostic identifiers.
- Fail closed on malformed, ambiguous, stale, or resource-exhausting input.
- Treat generated fixtures, replay inputs, manifests, and comparison receipts as durable conformance evidence.
- Regenerate outputs through their authoritative generator. Do not hand-edit generated requirement projections.
- Deserialize YAML, mutate the complete object, and serialize it. Do not patch YAML as text.
- Keep the newest-stable Roslyn baseline aligned across SDK selection, central packages, lock files, replay evidence, and runtime identity checks.
- Keep normative RFC behavior separate from alpha implementation claims.
- Do not publish packages or claim production support solely because local pack and smoke tests pass.

## Validation

The historical repository validator runs the reference harness. It checks neither the full solution build nor both unit suites. Its invocation from a compatible checkout is:

```powershell
.\tools\validate-tcs2.ps1
```

The following commands identify the historical solution and test projects. Current operator policy runs phase-exit gates through Nuke. This checkout has no top-level Nuke build entry point. Record the missing gate evidence before making a completion claim.

```powershell
dotnet restore TCS2.slnx --locked-mode
dotnet build TCS2.slnx -c Debug --no-restore
dotnet build TCS2.slnx -c Release --no-restore
dotnet test tests\Tcs2.Core.Tests\Tcs2.Core.Tests.csproj -c Debug --no-restore
dotnet test tests\Tcs2.Tool.Tests\Tcs2.Tool.Tests.csproj -c Debug --no-restore
```

When package behavior changes, also pack the Core and Tool projects, install the tool into an isolated path, and smoke every public command.

## Documentation and closeout

When behavior, commands, limitations, or evidence change:

1. Refresh the README and the affected audience guide.
2. Update `docs/wiki.yaml` through object-model mutation if the wiki document set changes.
3. Generate current Markdown and wiki requirement projections from MCP.
4. Rebuild `docs/requirements/requirements-wiki-documents.zip`.
5. Validate links, YAML, generated manifests, and the full repository.
6. Reconcile the session log with edits, decisions, validation, commits, push results, and excluded scratch files.
