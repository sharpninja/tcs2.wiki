# TCS/2 RFC Changelog

## Draft RFC 0.2 diagnostic contract corrections - 2026-09-04

- Required CLI JSON diagnostics to use the versioned diagnostics-schema envelope and exactly one `source` or `anchor` location mechanism.
- Synchronized the schema with the public `TcsDiagnostic` source shape, every production CLI/core code, current phases, and the normative registry's severity and message-template contract.
- Replaced obsolete prefixed fixture and troubleshooting codes with their registry codes while retaining `TCS2-ESCAPE-0001` as the explicit compatibility exception.

## Draft RFC 0.2 AST closure corrections - 2026-09-03

- Required C#-to-compact conversion to canonicalize accessibility before other declaration modifiers, canonicalize combined accessibility spelling, and use the compact parser's deterministic modifier order without changing expression-body or declaration structure.
- Required `ast` conversion to preserve semicolon-bodied records through typed declaration or member escapes because the compact type-block production reconstructs brace-delimited bodies.
- Expanded executable AST conformance from nine selected fixtures to all sixteen real convert fixtures, repaired invalid/non-compiling fixture sources, synchronized canonical expected bytes and hashes, and required full-body Roslyn structural equivalence plus canonical re-emission.

## Validation contract additions - 2026-08-22

- Added the contract-first pinned public McpServer analyzer/generator replay receipt and schema. Offline validation binds the exact current project-context and toolchain hashes plus the 10 analyzer, 2 dependency, 11 generator, 3 config, zero-AdditionalText allowlist; explicit reproduction must execute those components twice in a finite disposable child, retain exact diagnostics and unnormalized generated-source hashes, preserve authored source bytes/lengths/mtimes with an ordinal relative-path/byte-length/file-hash canonical JSON snapshot hash that excludes transient .git/bin/obj state and checks mtimes separately, restore current directory, write only after validation, and leave zero residue. The prerequisite receipt remains `PUBLIC-REPLAY-0001` until that execution evidence exists; the child is not an operating-system security sandbox, NU1903 remains open, and Unix behavior is unproven.

## Draft RFC 0.2 implementation corrections - 2026-08-17

- Required every compact block-namespace segment and every `sig` file-scoped namespace projection segment to emit decoded Roslyn identifier text, preserve one original `@`, add `@` when decoded text is a reserved keyword, retain contextual identifiers without over-escaping, and reject bare reserved-keyword segments or raw Unicode escape spellings during compact validation. `ast` file-scoped namespaces remain typed C# declaration payloads.
- Required TXT sidecar generation for decodable UTF-8 input to derive segment byte offsets and lengths in deterministic `O(decoded input length + segment count)` work, prohibited repeated source-prefix encoding, and required instrumentation-based conformance evidence while preserving exact sidecar bytes and reconstruction behavior.
- Required both `ast` and `sig` C# conversion to preserve every compilation-unit extern alias and assembly/module attribute list as one root `cs decl` typed escape in canonical extern/use/global-attribute/declaration order. Added root-only singleton validation, exact nullable/comment ownership, and fail-closed rejection for bad targets, multiple nodes, wrong placement, directives/disabled text, malformed payloads, and namespace-scoped extern aliases.
- Recaptured the exact pinned public McpServer Storage corpus after compilation-unit non-member support: 2 compact Ast documents, 125 typed escapes, 0 exact-C# fallbacks, 0 deferred documents, and 127 structurally equivalent/canonically re-emitted results. The companion measurement records 1,208,826 source bytes and 868,696 Ast bytes; token deltas are 17,163 under `o200k_base` and 17,273 under `cl100k_base`, without changing the measurement-only non-portable claim.

## Draft RFC 0.2 implementation corrections - 2026-08-16

- Required the pinned Storage Ast inventory and token report to evaluate all 127 physical compile documents, including exactly three SDK/MSBuild-generated outputs from an explicit freshly evaluated detached root. Removed generated deferral, required exact checked path/length/hash matching with colon/alternate-data-stream rejection, race-resistant non-following root-to-leaf opened-handle containment, same-handle regular-file proof, and reparse/path-escape rejection, and measured the evaluator's actual output: canonical Ast bytes for compact/typed-escape outcomes or exact source fallback bytes with zero delta for `exact-cs-fallback`. Retained explicit nonclaims for Roslyn source-generator execution, compilation, semantic/API equivalence, portable efficiency, and repair tokens.
- Added evaluated-hermetic replay evidence for non-empty analyzer config and `AdditionalTexts`: ordinary validation invokes a parent that runs two isolated child replays over checked SDK/lock inputs, exact parse/compilation/reference/config scopes, exact component identity/type/binary allowlists, a pinned 30,000 ms timeout with process-tree termination proof, stable fail-closed hostile-input handling, and four exact headerless-C# no-op operations. The byte-identical receipts prove the allowlisted hermetic probe, not execution of the pinned public McpServer components.
- Retargeted repository semantic validation to normative Draft RFC 0.2, retained Draft RFC 0.1 as a required historical artifact, and locked current C# source-mode and validation-only source-generator clauses into the executable validation contract.
- Required C#-to-Ast conversion to preserve a top-level Roslyn file-scoped namespace as one root `cs decl FileScopedNamespaceDeclaration` typed escape because the existing public compact namespace grammar is block-only; no wire production was added.
- Kept root usings and root nullable escapes outside the namespace payload in source order, retained comments and namespace contents inside it, kept block-scoped namespaces compact, and left Sig block projection unchanged.
- Defined a required file-scoped namespace declaration escape to subsume descendant Ast method escapes so supported directives and comments are retained once within the single broader payload.
- Added a bounded Ast-only file-scoped declaration normalizer for diagnostic-free `///` structured documentation that preserves supported empty-element slash trivia, `cref`/`name`/unprefixed `<see/>` `langword` equals trivia, and exact one-line `token SP /* text */ SP token` block-comment trivia while keeping other C# whitespace canonical. Canonical layout reflow now first proves supported documentation token states and accepted block-comment associations exactly, removes only proven block comments, applies Roslyn `NormalizeWhitespace(eol: "\n")` symmetrically to proof views, canonicalizes their line endings, removes only `WhitespaceTrivia` and `EndOfLineTrivia`, and requires both ordinal stripped-text equality and full Roslyn equivalence; comments, directives, disabled text, XML text, literals, identifiers, and other semantic tokens remain exact.
- Required exact typed-escape bytes, canonical LF even from CRLF source, projection, compilation/API checks, and canonical re-emission. Full Roslyn equivalence remains mandatory after root-nullable removal; for accepted block comments only, exact comment/token/trivia identity is proven before removing those comments and applying `SyntaxFactory.AreEquivalent(..., topLevel: false)` to every remaining structure. Unsupported documentation syntax or trivia fails closed with `EMIT-0001` and no bytes.

- Allowed Ast C# conversion to preserve active `#pragma warning disable` and `#pragma warning restore` directives only inside block-bodied methods by emitting the nearest owning method as one typed `cs member MethodDeclaration` payload.
- Required method-body warning directive and comment order, root nullable uniqueness, projection, compilation, structural equivalence, and canonical re-emission evidence; all other directive kinds, placements, owners, inactive directives, disabled text, and expression-bodied forms remain fail-closed.

- Defined compact identifier terminals as decoded Unicode identifier text with at most one leading `@`; raw C# Unicode escape spellings are not compact identifier syntax.
- Required C# declaration, generic type-parameter, and constraint-binder emission to use Roslyn `Identifier.ValueText`, preserve one original `@`, add `@` when decoded text is a reserved keyword, and leave nonverbatim contextual identifiers unescaped.
- Added executable Ast and Sig type-parameter identifier fixtures and synchronized grammar, GraphRAG retrieval guidance, coverage, benchmark inventory, and validation.
- Required C#-to-Ast and C#-to-Sig conversion to preserve ordered compilation-unit nullable-context transitions as canonical root `cs trivia NullableDirectiveTrivia` escapes.
- Required Ast conversion to fail closed rather than drop unsupported non-root/body directive trivia; Sig retains root nullable context while omitting implementation-only body pragmas and bodies.
- Recaptured the pinned public McpServer Storage inventory after bounded structured-documentation canonicalization: 1 compact, 123 typed escape, 0 exact fallback, and 3 deferred generated documents. All 124 evaluated results satisfy the declared raw-Roslyn-or-bounded-file-scoped dual proof and byte-identical canonical re-emission; all 79 file-scoped inputs in the exact pinned set are covered, without generalizing beyond that set or the specified documentation subset.

## Draft RFC 0.2 implementation corrections - 2026-08-15

- Clarified the existing `tcs2 0.1` lifecycle-member contract without a wire-version bump: all constructors and destructors omit bodies only in `sig`, whose C# projection synthesizes empty stubs.
- Required `sig`, outside the partial-constructor pair contract, to preserve every representable explicit non-static `base(...)` or `this(...)` constructor initializer for compilable deterministic stub projection, and to fail closed when such an initializer cannot be represented on one compact line without changing token content; initializer-bearing partial-constructor pairs retain their separate fail-closed rule.
- Required static constructors and destructors to have bodies in every non-`sig` profile; allowed non-static non-`sig` constructors to use semicolons only for Roslyn-parseable `partial` defining or `extern` declarations.
- Collapsed a conservatively matched C# partial-constructor definition/implementation pair to one `sig` signature and defined projection as one semicolon definition plus one matching empty implementation.
- Required unmatched, ambiguous, signature-divergent, initializer-bearing, or implementation-metadata-bearing C# partial-constructor sets to fail closed without bytes.
- Limited supported partial-constructor pairs to instance-constructible partial class, struct, record class, or record struct containers and to C# instance-constructor accessibility, optional `unsafe`, and `partial`; all other member modifiers fail closed.
- Preserved static-constructor rejection of visibility, non-empty parameters, and constructor initializers.
- Synchronized the normative RFC, EBNF, GraphRAG RFC input, query acceptance guide, and conformance fixture metadata.

## Draft RFC 0.2 - 2026-07-10

- Published corrective RFC 0.2 without claiming P5 approval.
- Separated `DocumentKind` (`cs`, `tcs`, `tcsp`) from `CompactProfile` (`sig`, `ast`, `txt`) and TCSP protocol profile `patch`.
- Locked document classification after optional UTF-8 BOM: `tcs2 `, `tcsp `, otherwise idiomatic C# source mode.
- Clarified that RFC 0.2 does not advance the compact wire header beyond `tcs2 0.1`.
- Defined RFC 8785 JCS canonical JSON, `sha256:<base64url-no-padding>` identifiers, durable symbol-key descriptors, and the first-release diagnostic registry.
- Replaced ambiguous TCSP fenced payload policy with byte-length-delimited payloads or context references.
- Defined snapshot-local lowercase base36 anchors as zero-based depth-first pre-order over addressable base nodes.
- Expanded TXT sidecar requirements to arbitrary source bytes with original byte hashes, byte lengths, media type, optional encoding, BOM state, and reconstruction coverage.
- Updated grammar and schemas to reflect the corrected taxonomy and contract targets.

## Draft RFC 0.1 - 2026-07-10

- Established document classification: `tcs2` compact documents, `tcsp` patches, and pure idiomatic C# source-mode documents when no compact header is present.
- Added first-class `cs` source mode for source generators, analyzers, and compiler-compatible C# inputs.
- Kept compact TCS as the token-efficient public syntax for agent-facing documents.
- Rejected default RCL prefix expressions and numeric slot references.
- Defined first-release profiles and document classes: `cs`, `sig`, `ast`, `txt`, and TCSP.
- Locked canonical compact text rules, context hashing, alias gating, patch atomicity, diagnostics, and txt sidecars.
- Created MCP-backed FR/TR/TEST records, traceability mappings, and Byrd planning TODOs.
- Added source provenance, lineage matrix, risk register, grammar, schemas, fixtures, guides, and validation script.


## 2026-07-10 P5 approval

- Recorded human V2 approval for P5.
- Closed TEST-TCS-011 AC-2 with artifacts/PLAN-TCS2-015-human-v2-approval-2026-07-10.md.
- Deferred PLAN-TCS2-017 public McpServer baseline migration proof and PLAN-TCS2-018 Roslyn test-corpus conversion proof to post-P5 validation/implementation work.
