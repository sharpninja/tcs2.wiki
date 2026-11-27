# TCS/2 Reference Harness

This project is a validation-only, non-shipping harness for TCS/2 evidence. It exists so RFC, schema, grammar, fixture, benchmark, baseline, and traceability claims can be checked before any production support claim is made.

## Run

```powershell
dotnet run --project F:\GitHub\TCS2\tools\Tcs2.ReferenceHarness\Tcs2.ReferenceHarness.csproj -- --root F:\GitHub\TCS2
```

`tools/validate-tcs2.ps1` passes `--allow-draft-fixtures` to the harness. For a strict fixture-status check, invoke the harness directly without the switch.

To run the optional public McpServer baseline proof against an existing clone that contains the pinned public commit:

```powershell
dotnet run --project F:\GitHub\TCS2\tools\Tcs2.ReferenceHarness\Tcs2.ReferenceHarness.csproj -- --root F:\GitHub\TCS2 --allow-draft-fixtures --mcpserver-baseline-root F:\GitHub\McpServer --mcpserver-baseline-limit 25
```

The baseline proof reads from the pinned Git object recorded in `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-manifest.json`; it does not use dirty working-tree contents and does not vendor McpServer source into TCS2.

## Fixture inventory and historical coverage

The accepted Slice 190 harness performed checks over selected grammar, schema, context, fixture, benchmark, and corpus artifacts. Some checks inspect schema text or compare producer-derived expectations. Fixture inventory and a green harness summary alone cannot establish that every negative fixture reached the engine or every acceptance criterion passed. The rejected Slice 191 changes remain pending rollback. [Slice 191 status](../../docs/decisions/Slice-191-Status.md)

The fixture metadata and selected harness checks include:

- 106 entries in `spec/fixtures/fixture-manifest.json`.
- 289 named path fields and 289 hash fields across those entries. These counts describe metadata. They do not count executed conformance assertions.
- TCSP base and anchor-map artifacts.
- TXT sidecar references for byte-identical fixtures.
- TXT input/expected byte identity, `sourceBytes.hash`, `sourceBytes.byteLength`, BOM metadata, line-ending metadata, and sidecar segment bounds.
- Structured diagnostics artifacts for negative fixtures.
- Source-generator parse/reference metadata for source-generator fixtures.
- Headerless C# source-mode Roslyn parse and SourceText round-trip checks.
- Deterministic validation-only source-generator execution with generated-source hash checks.
- Public `sharpninja/mcpserver` baseline manifest contract checks, plus optional pinned-commit sample verification for hashes, byte counts, Roslyn parse, `DocumentKind cs`, and exact-byte source-mode emit.
- Fail-closed guards for empty `to-cs` projection, AST convert fixture, semantic binding stable-symbol selector selections, and compactProfile-only TXT fixture selection.

## Still Pending

The accepted harness validates discovery-to-program mapping, strict-scalar
extraction, materialized-program and invocation-binding identities and digests,
conservative dispositions, manifest pins, and the zero-pass invariant.

Slice 191's semantic checks and generated evidence are unaccepted. All 634
materialized cases still require accepted executable parity proof. Full
McpServer AST-to-TCS/2 migration, per-test semantic configuration, full Roslyn
conversion and execution, complete TCSP application semantics, and full tokenizer
measurements remain open. The interrupted working tree is not a validated build
or a source of new parity credit.

## P5 Rule

A green harness is not P5 approval until every required validation check passes with zero failures and zero skips, benchmark evidence is reproduced, source-generator support is executable, GraphRAG is indexed from canonical sources, and human V2 approval is recorded.
