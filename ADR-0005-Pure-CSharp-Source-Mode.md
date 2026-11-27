# ADR-0005: Pure C# Source Mode

Status: Accepted

## Context

TCS/2 was initially framed as compact TCS for public agent-facing documents, with C# expressions and escapes embedded where needed. That is insufficient for source generators and analyzers because those tools consume normal C# compilation units and may depend on exact source shape, attributes, partial declarations, nullable directives, analyzer options, and generator-visible syntax.

## Decision

TCS/2 has a first-class `cs` source mode. Classification follows RFC 0.2's exact prefix rule after the permitted initial UTF-8 BOM: `tcs2 ` selects `tcs`, `tcsp ` selects `tcsp`, and other input selects `cs`. A malformed selected compact/patch header does not fall back to C# merely because it is invalid. C# source mode is parsed as a Roslyn compilation unit and requires no TCS header or compact wrapping.

A single document must not interleave compact TCS declarations and idiomatic C# declarations. Compact TCS tokens inside C# comments or strings have no TCS meaning.

## Consequences

- Source-generator and analyzer scenarios can use valid C# directly.
- Compact TCS remains available for token-efficient agent interaction.
- Fixtures, schemas, benchmarks, diagnostics, and validation must include `cs` document-kind/source-mode coverage.
- Token savings claims must not treat pure C# source mode as a compression result.
