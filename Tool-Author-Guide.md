# TCS/2 Tool Author Guide

## Choose an integration surface

The repository currently provides two supported alpha integration paths:

- Reference the `SharpNinja.Tcs2.Core` .NET package built from this repository.
- Use the `SharpNinja.Tcs2.Tool` CLI for process isolation, pipelines, and non-.NET callers.

Neither package is publicly released as a production-supported artifact. Build or pack the pinned repository revision and preserve its SDK and lock-file identity.

## CLI workflow

The CLI exposes:

- `classify`
- `validate`
- `emit --profile sig|ast|txt`
- `canonicalize`
- `to-cs`
- `txt-sidecar`
- `reconstruct`

Use `--json` for structured diagnostics. Source-input commands accept `-` for standard input. Reconstruction consumes three named files. Pass the five resource limits explicitly when processing untrusted input.

```powershell
dotnet run --project src\Tcs2.Tool -- validate --json input.tcs
dotnet run --project src\Tcs2.Tool -- emit --profile sig input.cs
dotnet run --project src\Tcs2.Tool -- to-cs input.tcs
```

The full option, diagnostic, and exit-code contract is in [Production API and CLI Contract](Production-API-and-CLI-Contract.md).

## Determinism

A conforming tool integration should pin and record:

- Repository revision and package version
- .NET SDK and runtime
- Microsoft.CodeAnalysis and analyzer package versions
- Input bytes and profile
- Resource-limit options
- Canonical output bytes
- Structured diagnostics
- Any context, sidecar, blob, or replay evidence hashes

Do not compare only formatted console text when structured JSON is available.

## Profile guidance

- Use `cs` when ordinary C# is required by compilers, analyzers, generators, or humans.
- Use `tcs` for compact structural C# where the alpha parser supports the required syntax.
- Use `sig` for API-surface communication. It is not a method-body preservation format.
- Validate emitted `sig` and `ast` before consuming them. When an integration requires C# fidelity, compile and compare against the original. Checked operators and whitespace in base-constructor string literals have known conversion defects.
- Use `txt` to check original C# bytes against the sidecar and an identical blob. Generating a sidecar from arbitrary binary input or restoring transformed compact text is outside the implemented workflow.
- Do not emit or apply TCSP patches with the current alpha. TCSP implementation remains backlog work.

## Diagnostics and failure handling

Treat nonzero exit codes and error-severity diagnostics as operation failures. Preserve diagnostic codes, source spans, and structured detail for callers.

For untrusted input:

- Bound input bytes, typed escape bytes, structural depth, diagnostics, and duration. Apply a separate wall-clock deadline outside the worker process because some scanner paths overrun the engine timeout.
- Pass cancellation through library integrations.
- Reject missing, stale, inconsistent, or overlapping reconstruction data.
- Do not retry malformed deterministic input indefinitely.
- Keep temporary package, replay, and reconstruction paths isolated.

See [Troubleshooting and Security](Troubleshooting-and-Security.md) for threat and recovery guidance.

## Test obligations

A new tool or adapter should cover:

1. Headerless C# classification and validation.
2. Each profile it consumes or emits.
3. Canonicalization stability.
4. Structured diagnostic shape and exit-code mapping.
5. Typed escapes and boundary syntax.
6. Resource-limit and cancellation behavior.
7. Exact-byte `txt` reconstruction when used.
8. SDK and Roslyn identity drift.
9. Deterministic repeated execution.
10. Malformed, ambiguous, and stale inputs.

Run the repository reference harness as one validation step. Full acceptance also requires the build and both unit test suites:

```powershell
.\tools\validate-tcs2.ps1
```

## Upcoming integration surfaces

The shared language-service host, LSP, editor extensions, MCP service, live AST cache, structured refactorings, debugger integration, and Roslyn test-suite port are planned but not current alpha APIs. Build new integrations against their linked FR, TR, and TEST records rather than assuming an undocumented protocol.
