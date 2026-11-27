# TCS/2 User Guide

## What you can use today

TCS/2 currently ships from source as an alpha .NET library and CLI. Its implemented operations cover `cs` and `tcs` document kinds; compact `tcs` declares the `sig`, `ast`, or `txt` profile. Document kinds and compact profiles are not interchangeable.

It does not yet provide TCSP patch execution, an editor language server, VS Code or Visual Studio extensions, debugging integration, an MCP service, or published production packages.

## Build the alpha

Use an intact accepted checkout (the last accepted product baseline is Slice 190, `a67ee2aafa995ebce37db9e1b147eedef4f0ad2d`). The current working checkout retains rejected Slice 191 changes and unresolved solution references; it is not asserted build-ready. These instructions do not authorize a rollback or checkout change. In the intact checkout, install the SDK pinned by `global.json`, then run:

```powershell
dotnet restore TCS2.slnx --locked-mode
dotnet build TCS2.slnx -c Debug --no-restore
```

## Common tasks

Classify a document:

```powershell
dotnet run --project src\Tcs2.Tool -- classify input.cs
```

Validate compact input:

```powershell
dotnet run --project src\Tcs2.Tool -- validate input.tcs
```

Emit a signature view:

```powershell
dotnet run --project src\Tcs2.Tool -- emit --profile sig input.cs
```

Emit a compact structural view:

```powershell
dotnet run --project src\Tcs2.Tool -- emit --profile ast input.cs
```

Project compact TCS/2 back to C#:

```powershell
dotnet run --project src\Tcs2.Tool -- to-cs input.tcs
```

For structured diagnostics, add `--json`. Commands that take a source document accept `-` for standard input. Reconstruction reads named files.

## Verifying and restoring original C# bytes

The alpha verifies and returns original bytes. Sidecar generation expects UTF-8 C# that Roslyn can parse. Supply the original source as the document and an identical byte copy as the blob. A compact `sig` or `ast` document cannot replace the original.

1. Capture the JSON output of `txt-sidecar input.cs` as UTF-8 in `input.sidecar.json` and make a byte-for-byte copy of `input.cs` named `input.blob`.
2. Keep all three artifacts together.
3. Call `reconstruct` with explicit paths.
4. Treat any mismatch, missing range, overlap, stale hash, or resource-limit diagnostic as a hard failure.

```powershell
dotnet run --project src\Tcs2.Tool -- reconstruct --document input.cs --sidecar input.sidecar.json --blob input.blob --output restored.cs
```

Choose a fresh output path. The output write can overwrite a named input. Bare-CR line endings can produce a sidecar the reader rejects. Arbitrary binary inputs and recovery from transformed compact files remain RFC goals.

## Resource limits

For untrusted or large inputs, set:

- `--max-input-bytes`
- `--max-typed-escape-bytes`
- `--max-structural-depth`
- `--max-diagnostics`
- `--timeout-ms`

The engine checks limits at specific points. Some scanner and conversion paths can exceed the requested duration before returning control. A host processing untrusted documents needs an external deadline and a disposable worker.

## Document kinds and compact profiles at a glance

| Kind or profile | Intended use | Important boundary |
| --- | --- | --- |
| DocumentKind `cs` | Ordinary C# source | Preserves the normal compiler-facing form |
| DocumentKind `tcs` | Compact structural C# | Unsupported syntax may require typed escapes |
| CompactProfile `sig` | API/generator-visible metadata, not only public declarations | Does not preserve implementation bodies |
| CompactProfile `ast` | Compact structural view | Fidelity is limited to the documented alpha contract |
| CompactProfile `txt` | Verify and return original source bytes | Requires a validated sidecar and byte-identical document and blob |
| DocumentKind `tcsp`, protocol profile `patch` | Snapshot-local patch design | Not implemented in the alpha |

## Validate an intact accepted checkout

The same rejected-Slice-191 checkout caveat above applies. These commands describe validation, not a validation result for the current dirty tree.

```powershell
.\tools\validate-tcs2.ps1
```

Inspect the reference-harness summary for failures, warnings, and skips. Run the Core and Tool tests separately. The validation script does not establish a successful full solution build or unit test run.

## Where to go next

- Read [TCS/2 Draft RFC 0.2](../rfc/TCS2-Draft-RFC-0.2.md) for normative syntax and semantics.
- Read [Model Contract](Model-Contract.md) before depending on an RFC feature.
- Read [Tool Author Guide](Tool-Author-Guide.md) for integration guidance.
- Read [Production API and CLI Contract](Production-API-and-CLI-Contract.md) for exact behavior.
- Read [Troubleshooting and Security](Troubleshooting-and-Security.md) for failure handling.

Human V2/P5 approval was recorded on 2026-07-10 for its historical bounded handoff. It does not approve later definition amendments, deferred work or the rejected Slice 191 continuation. Current definition amendments require their own hostile receipts; implementation and test acceptance remain separate in the live MCP requirements and TODO database.
