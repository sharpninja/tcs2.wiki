# TCS/2

TCS/2 is a compact, deterministic representation for C# source and related text or binary payloads. The repository contains the normative language specification, schemas, fixtures, a .NET library, a command-line tool, and conformance tooling.

## Current status

The repository contains an alpha library and CLI at version `0.1.0-alpha.1`. MCP records PLAN-TCS2-019 as done. The current checkout still contains rejected Slice 191 work, and evidence contradicts several criteria marked satisfied. See the [November 26 project review](docs/audits/2026-11-26-project-review.md) for the build, test, requirement and use-case evidence.

The current toolchain baseline is:

- .NET SDK `10.0.400`
- Microsoft.CodeAnalysis packages `5.9.0`
- Microsoft.CodeAnalysis.Analyzers `5.9.0-1.26328.17`
- repository version `0.0.1-1`

The last accepted baseline is Slice 190, commit `a67ee2a`. Its recorded validation
is 612 Core tests, 390 Tool tests, and 1,300 reference-harness checks with zero
failures or skips. These are historical accepted results, not a fresh validation
of the current working tree.

The accepted Roslyn 5.9.0 corpus contains source, case-discovery,
source-extraction, and static-program ledgers. All 97,728 discovered cases remain
accounted for; 634 classified cases materialize into 944 source programs. All 634
materialized cases remain deferred for accepted executable parity credit.

Slice 191 was rejected and a full rollback was requested. The rollback is
incomplete: checkpoint `1ad09c2` and later working-tree changes remain, while
service-specific directories were removed. The solution still references five
missing service projects. Three-case semantic artifacts are unaccepted candidate
evidence. See [Slice 191 status](https://github.com/sharpninja/tcs2/blob/main/docs/decisions/Slice-191-Status.md) before building
or continuing work.

## Implemented alpha surface

- Deterministic classification of C#, compact TCS/2, signature, AST, and text-container documents
- Compact structural parsing and projection back to C# for supported inputs. Known round-trip failures include valid identifiers and changes to literal content.
- `sig` API-surface projection
- `ast` structural projection with documented fidelity boundaries
- `txt` sidecar generation for supported UTF-8 C# and reconstruction when the document and blob contain the same original bytes. Bare-CR input has a known sidecar defect.
- Canonicalization, structured diagnostics, and configurable resource limits. The scanner can exceed the requested operation timeout.
- Local .NET library and tool packages
- Retained Roslyn generator and analyzer replay evidence for specific pinned inputs and environments
- JSON schemas, generated fixtures, token measurements, and reference-harness validation

## Not yet production-complete

The RFC also defines or anticipates capabilities that are not part of the shipping alpha:

- TCSP patch execution
- Durable public context and sidecar workflows for binding-aware elision
- Language Server Protocol support
- VS Code and Visual Studio extensions
- Refactorings, code suggestions, and debugging integration
- The TCS/2 MCP service with live AST monitoring and cache invalidation
- Full Roslyn test-suite import and TCS/2 port
- Published packages, installers, deployment, and production approval

See [Model Contract](docs/guides/Model-Contract.md) for the boundary between the normative language and the implemented alpha.

## Prerequisites

Install the .NET SDK pinned by [global.json](global.json). The repository currently requires SDK `10.0.400`.

## Build from source

The commands below describe the supported build workflow. The interrupted
Slice 191 working tree is not a buildable accepted baseline; resolve the pending
rollback under explicit instruction before treating a solution build as valid.

```powershell
dotnet restore TCS2.slnx --locked-mode
dotnet build TCS2.slnx -c Debug --no-restore
```

## Quick start

Classify a file:

```powershell
dotnet run --project src\Tcs2.Tool -- classify sample.cs
```

Validate a compact document and request machine-readable output:

```powershell
dotnet run --project src\Tcs2.Tool -- validate --json sample.tcs
```

Emit a compact AST profile from C#:

```powershell
dotnet run --project src\Tcs2.Tool -- emit --profile ast sample.cs
```

Project compact TCS/2 back to C#:

```powershell
dotnet run --project src\Tcs2.Tool -- to-cs sample.tcs
```

For single-input commands, use `-` to read standard input. For `reconstruct`, supply the document, sidecar and blob as named paths.

## Install the CLI locally

Create and install the alpha tool package without publishing it:

```powershell
dotnet pack src\Tcs2.Tool\Tcs2.Tool.csproj -c Release -o artifacts\packages
dotnet tool install SharpNinja.Tcs2.Tool --tool-path .\.tools --add-source .\artifacts\packages --version 0.1.0-alpha.1 --ignore-failed-sources
.\.tools\tcs2 --help
```

## CLI commands

| Command | Purpose |
| --- | --- |
| `classify` | Classify an input document and report its profile |
| `validate` | Validate syntax and profile constraints |
| `emit` | Emit `sig`, `ast`, or `txt` output |
| `canonicalize` | Produce deterministic canonical TCS/2 |
| `to-cs` | Project compact TCS/2 to C# |
| `txt-sidecar` | Generate the sidecar needed for text reconstruction |
| `reconstruct` | Reconstruct bytes from a document, sidecar, and blob |

All ordinary commands accept `--json` and resource limits including `--max-input-bytes`, `--max-typed-escape-bytes`, `--max-structural-depth`, `--max-diagnostics`, and `--timeout-ms`. Exit codes are `0`, `2`, `3`, `4`, and `70`; the production API guide defines their meanings.

## Validation

Run the repository fixture and reference-harness checks:

```powershell
.\tools\validate-tcs2.ps1
```

The script does not build and execute both unit-test projects or validate every fixture against its schema. Run the test projects separately once the toolchain and solution prerequisites are satisfied:

```powershell
dotnet test tests\Tcs2.Core.Tests\Tcs2.Core.Tests.csproj -c Debug --no-restore
dotnet test tests\Tcs2.Tool.Tests\Tcs2.Tool.Tests.csproj -c Debug --no-restore
```

Generated fixtures and replay evidence are durable conformance artifacts. Do not treat them as disposable test output.

## Repository layout

- `src/Tcs2.Core`: parser, emitters, reconstruction, diagnostics, and public library surface
- `src/Tcs2.Tool`: .NET CLI
- `tests/Tcs2.Core.Tests`: core behavior and conformance tests
- `tests/Tcs2.Tool.Tests`: CLI, packaging, Roslyn, and replay tests
- `spec`: schemas, fixtures, manifests, and benchmark corpora
- `tools`: validation, replay, schema, context-capture, and reference-harness utilities
- `docs/rfc`: normative RFC and change history
- `docs/guides`: user, tool-author, operational, migration, and security guidance
- `docs/decisions`: architecture decisions, risks, and source-lineage evidence
- `docs/Project`: generated requirement projections and platform wiki exports
- `docs/requirements`: committed requirements export bundle

## Documentation

Start with:

- [Roadmap: requirements, status, and implementation order](https://github.com/sharpninja/tcs2/blob/main/ROADMAP.md)
- [TCS/2 Draft RFC 0.2](docs/rfc/TCS2-Draft-RFC-0.2.md)
- [User Guide](docs/guides/User-Guide.md)
- [Tool Author Guide](docs/guides/Tool-Author-Guide.md)
- [Production API and CLI Contract](docs/guides/Production-API-and-CLI-Contract.md)
- [Troubleshooting and Security](docs/guides/Troubleshooting-and-Security.md)
- [Agent Operational Guide](docs/guides/Agent-Operational-Guide.md)
- [Architecture Decisions](docs/decisions/)
- [Slice 191 Status and Pending Rollback](https://github.com/sharpninja/tcs2/blob/main/docs/decisions/Slice-191-Status.md)
- [Requirement Traceability Matrix](https://github.com/sharpninja/tcs2/blob/main/docs/Project/wiki/github/Requirements-Matrix.md)

RFC 0.1 and the source proposals are retained as historical and provenance records. RFC 0.2 is the current normative draft.
