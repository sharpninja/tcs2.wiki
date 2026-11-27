# TCS/2 Model Contract

## Contract layers

TCS/2 has two related but distinct contracts:

- The normative language contract is [TCS/2 Draft RFC 0.2](../rfc/TCS2-Draft-RFC-0.2.md), its grammars, schemas, and fixtures.
- The current product contract is the `0.1.0-alpha.1` .NET library and CLI for `cs` and `tcs` document kinds, with `sig`, `ast`, and `txt` compact profiles. These are different classification dimensions.

A feature appearing in the RFC does not imply that it is implemented in the alpha.

## Document kinds and compact profiles

- DocumentKind `cs`: ordinary headerless C# source; a `tcs2 ` prefix is not a C# header.
- DocumentKind `tcs`: compact source declaring exactly one CompactProfile.
- CompactProfile `sig`: declaration/API-oriented projection, not runtime equivalence.
- CompactProfile `ast`: structural projection. The current structural comparison shares logic with emission, so integrations that require fidelity need an independent comparison against the original C#.
- CompactProfile `txt`: the alpha verifies a sidecar and byte-identical document/blob pair, then returns the original source bytes.
- DocumentKind `tcsp` and protocol profile `patch` are separate; alpha patch execution remains unimplemented.

Classification and validation are deterministic for the same bytes, options, SDK, and Roslyn baseline.

## Intended invariants and known limits

The alpha is designed to preserve these properties:

- Canonicalization produces stable output for equivalent accepted input.
- Structured diagnostics have stable codes and bounded output.
- Typed escapes preserve syntax that compact structural forms cannot safely express.
- Projection should preserve the represented C# or return diagnostics. Known exceptions include checked operator declarations and repeated spaces in base-constructor string literals.
- `txt` reconstruction validates document, sidecar, blob, offsets, lengths, and byte coverage before producing output.
- The API accepts resource limits and cancellation tokens. Some scanner and conversion paths check the duration only after work completes.
- Roslyn-dependent evidence records the exact SDK, package, compiler, MSBuild, analyzer, and generator identities used by validation.

The detailed API, diagnostic, limit, and exit-code behavior is in [Production API and CLI Contract](Production-API-and-CLI-Contract.md).

## Normative but not implemented in the alpha

The following areas remain design or backlog contracts:

- TCSP patch execution, anchors, and atomic rejection
- Durable public context storage and binding-aware using elision
- Workspace-wide incremental analysis
- Language Server Protocol and Debug Adapter Protocol services
- VS Code and Visual Studio integration
- MCP tools for live AST queries, structured edits, impacted tests, and coverage
- Complete Roslyn test-suite import and TCS/2 port
- Public package feeds, installers, deployment, and support guarantees

Consumers must not depend on those capabilities until their implementation requirements and conformance gates are complete.

## Context and sidecars

Canonical context identifiers use the RFC-defined `sha256:<base64url>` form. Context-backed elision and reconstruction are normative design elements, but the alpha does not yet provide the complete durable public context service.

Sidecar generation accepts Roslyn-parseable UTF-8 C#. Reconstruction validates against the supplied original source and an identical blob. Bare-CR sidecars can fail reconstruction. Durable semantic context and arbitrary-byte reconstruction remain backlog work.

## Compatibility and evolution

RFC 0.2 is the current draft. RFC 0.1 and the source proposals remain available for historical comparison and source lineage.

Until production approval:

- Package and command behavior may change between alpha builds.
- No compatibility promise extends beyond documented, tested alpha behavior.
- Generated evidence must be regenerated when SDK or Roslyn dependencies change.
- An unexplained compiler, package, schema, fixture, or canonical-output delta is a validation failure.
