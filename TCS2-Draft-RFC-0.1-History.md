# TCS/2 Draft RFC 0.1

Status: Draft candidate

Authority: MCP requirements database, `docs/decisions/Source-Lineage-Matrix.md`, and this RFC.

Normative keywords: MUST, MUST NOT, SHOULD, MAY

## 1. Purpose

TCS/2 defines token-efficient, deterministic document forms for agent-facing C# work and atomic C# patching. It optimizes total session cost: input tokens, output tokens, and repair tokens per compiling, test-passing change.

TCS/2 also treats idiomatic C# compilation units as valid source-mode documents. This is required for source generators, analyzers, and normal compiler pipelines that must consume standard C# source without compact TCS syntax.

## 2. Source Authority

This RFC reconciles the TCS, RCL, RSexp, and merged TCS/2 proposal lineage. The source disposition matrix is `docs/decisions/Source-Lineage-Matrix.md`. MCP requirements are authoritative for FR/TR/TEST state, including `FR-TCS-008`, `TR-TCS-CSRC-001`, and `TEST-TCS-012` for pure C# source mode.

## 3. Terms

- Compact TCS: the `tcs2 0.1` header-based compact syntax for agent-facing documents.
- C# source mode: a pure idiomatic C# compilation-unit document with no required TCS header.
- TCSP: the atomic patch language for TCS/2 snapshots.
- Context: canonical JSON side data needed to reconstruct, bind, measure, or patch a document.
- Anchor: snapshot-local lower-base36 identifier for a patch target.
- Mixed-mode document: a single document that interleaves compact TCS declarations and idiomatic C# declarations outside comments or strings.

## 4. Document Classes and Public Syntax

A conforming implementation MUST classify each input document before parsing:

1. A document whose first non-BOM bytes begin with `tcs2 ` is a compact TCS document.
2. A document whose first non-BOM bytes begin with `tcsp ` is a TCSP patch document.
3. Any other document is a C# source-mode document and MUST be parsed as an idiomatic C# compilation unit using the configured Roslyn language version.

Compact TCS remains the normal token-efficient agent-facing syntax. C# source mode is also a valid TCS/2 document class and MUST require no compact TCS header or wrapping. A document MUST NOT mix compact TCS declarations with idiomatic C# declarations. Compact TCS constructs appearing inside C# comments or strings have no TCS meaning.

A conforming implementation MUST NOT use default RCL prefix expressions, numeric slot references, or RSexp as the normal public wire representation. C# expressions and C# source-mode documents remain C# text unless explicitly converted into compact TCS by a tool.

## 5. Syntax Coverage

The compact grammar covers common C# declarations, members, statements, expressions, generics, constraints, attributes, nullable forms, tuples, arrays, async, LINQ, patterns, directives, unsafe constructs, and modifiers. Any valid C# construct not compactly represented MUST be representable either as pure C# source mode or through a typed C# escape with a declared kind and validated payload.

Source-generator-sensitive inputs SHOULD remain in C# source mode unless the tool can prove that compact conversion preserves the generator-visible compilation unit, additional text contract, analyzer options, and generated output behavior.

## 6. Canonicalization

Canonical compact TCS documents MUST use UTF-8 without BOM, LF line endings, two-space indentation, and no tab characters. Visibility and modifiers MUST be emitted in canonical order: visibility first, then `&`, `!`, `^`, `%`, `<`, `>`, `~` where applicable. Type and member visibility defaults follow C# semantics except fields default to private.

C# source-mode documents preserve idiomatic C# formatting as source text. They MAY be normalized only when an operation explicitly requests canonical C# formatting and the formatter proves semantic equivalence.

## 7. Context, Hashes, and Symbols

Context documents MUST be canonical JSON. Content IDs MUST be `sha256:<base64url-no-padding>` over canonical bytes. Context MAY elide using directives, aliases, trivia, or symbol metadata from the agent view only when reconstruction data is sufficient for structural equivalence or exact-byte reconstruction. Symbol identity MUST use durable RCL-derived keys backed by Roslyn binding data.

C# source mode participates in the same content ID, context, diagnostics, fixture, benchmark, and traceability systems as compact TCS. The source hash for C# source mode is computed over the exact source bytes unless a fixture declares a separate canonical-byte form.

## 8. Alias Profiles

Aliases and shorthands MUST be gated by tokenizer evidence. `portable` aliases require positive token savings under both `o200k_base` and `cl100k_base`. `model:<id>` aliases are opt-in and MUST NOT be treated as portable.

Aliases do not apply inside C# source-mode documents unless a tool explicitly performs a conversion from C# source mode to compact TCS.

## 9. Profiles

`cs` accepts pure idiomatic C# compilation units with no compact TCS header. It preserves source generator, analyzer, and compiler-visible semantics and is valid input to TCS/2 conformance fixtures and benchmarks.

`sig` emits API-relevant compact TCS declarations, attributes, generics, constraints, nullability, tuple names, and documentation required by the public contract while omitting bodies.

`ast` emits enough compact TCS structure to reconstruct a Roslyn-equivalent syntax tree for supported constructs.

`txt` preserves exact-byte reconstruction through trivia sidecars.

TCSP defines atomic patch operations over TCS/2 snapshots. TCSP MAY patch either compact TCS snapshots or C# source-mode snapshots when anchors and assertions are derived from the same base snapshot.

## 10. Internal Structural Model

A conforming implementation SHOULD parse compact TCS into validated RSexp-style internal nodes before constructing Roslyn syntax. The implementation MUST reject unknown kind names, invalid child arity, invalid attributes, and typed escapes with mismatched kind or payload.

C# source-mode documents parse directly through Roslyn compilation units first. Structural nodes MAY be derived from the Roslyn tree after parse, but the public input remains idiomatic C#.

## 11. TCSP

A TCSP patch MUST name a base document hash, MAY include assertions, and MUST apply operations atomically. Assertions are checked before mutation. A stale base, failed assertion, ambiguous anchor, conflicting operation, malformed operation, or validation failure MUST reject the entire patch. Anchors are lower-base36 and snapshot-local.

Patch operations over C# source-mode snapshots MUST preserve C# parseability and source-generator-visible semantics or reject the patch.

## 12. Exact Text Reconstruction

The `txt` profile MUST preserve enough sidecar data to reconstruct the exact original byte stream. Trivia sidecars use token ordinals and MUST record comments, whitespace, directives, XML documentation, encoding, and line endings required for byte identity.

C# source mode can satisfy exact reconstruction by retaining exact source bytes and declared encoding, or by using a `txt` sidecar when byte-preserving transformations occur.

## 13. Diagnostics

Diagnostics MUST have stable structured fields: code, severity, phase, location or anchor, message, expected, and actual. Diagnostic codes are part of the compatibility contract.

Mixed-mode documents MUST reject with a stable diagnostic. C# source-mode parser failures MUST be reported as C# source diagnostics, not compact TCS grammar failures.

## 14. Conformance and Measurement

Conformance fixtures MUST identify FR/TR/TEST IDs, RFC clauses, input source, canonical output or source-mode preservation expectation, expected diagnostics or trees, context hashes, tokenizer profile, and measured counts. Token evidence remains provisional until reproduced from checked-in benchmark metadata.

P3 conformance MUST include positive C# source-mode fixtures for source-generator-visible constructs and negative fixtures for mixed-mode documents.

## 15. Compatibility and Deferred Features

Unsupported profiles, unknown schema versions, unknown node kinds, unknown TCSP operations, unsupported alias profiles, and mixed-mode documents MUST reject with structured diagnostics. Deferred features include public RSexp wire format, semantic profiles beyond `cs`, VB, macro systems, binary transport, and deployment.

## 16. Security

Implementations MUST reject path traversal in manifests, executable fixture assumptions, untrusted context references, unknown structural kinds, stale patch bases, and malformed sidecars. Fixtures are data, not executable scripts.

C# source-mode fixtures MUST be treated as source data. They MUST NOT execute source generators, analyzers, or build scripts during fixture loading unless an implementation-specific validation harness explicitly opts into that execution boundary.
