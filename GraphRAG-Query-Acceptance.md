# GraphRAG Query Acceptance Guide

This guide is a canonical retrieval aid for `PLAN-TCS2-015` GraphRAG acceptance. It repeats the natural-language acceptance queries verbatim and gives concise answers backed by existing canonical TCS/2 sources. The guide does not introduce new protocol rules.

## Query: How does the pinned public McpServer Storage Ast migration inventory prove structural fidelity?

Answer: The checked inventory for the pinned public Storage project records 127 documents, including 124 Git source files and three physical SDK/MSBuild-generated files. Two entries are compact AST, 125 use typed escapes, and zero entries use fallback or remain deferred. It records the structural comparison and canonical re-emission for this corpus. The file-reader contract calls for root-relative, no-follow access and a regular-file check. Windows x64 evidence does not verify Unix behavior. The inventory makes no claim of compiler, analyzer, generator, or runtime equivalence.

Primary sources: `docs/guides/Public-McpServer-Ast-Migration.md`, `spec/schemas/csharp-ast-migration-inventory.schema.json`, `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-ast-migration.json`, `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-project-context.json`, and `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-manifest.json`.

## Query: How is the pinned public McpServer Storage project context captured and normalized?

Answer: The historical capture used `MSBuildWorkspace` to evaluate `src/McpServer.Storage/McpServer.Storage.csproj` at public commit `b71bc5beef588a12e094aa3b379de782c6413c79` under SDK 10.0.400, Debug, AnyCPU, and net10.0. It records compiler options, files, references, analyzers, generators, analyzer configs, AdditionalTexts and workspace diagnostics. The capture does not explicitly request a compilation. Workspace evaluation is a separate execution boundary. The generated MSBuild editorconfig replaces the source root with `{pinned-repository-root}` and normalizes CRLF and CR to LF before hashing. The checked context records five NU1903 advisories.

Primary sources: `docs/guides/Public-McpServer-Migration.md`, `spec/schemas/csharp-project-context.schema.json`, `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-project-context.json`, and `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-manifest.json`.

## Query: What is the TCS/2 rule for idiomatic headerless C# source mode and source generators?

Answer: After an optional initial UTF-8 BOM, classification examines the exact next bytes. If they start with `tcs2 ` or `tcsp `, the selected mode must not fall back to C# even when its header is malformed. Otherwise, TCS/2 classifies it as `DocumentKind=cs` and parses it as idiomatic C# source with Roslyn-compatible compilation-unit rules. Source-generator-sensitive files stay in `cs` mode unless compact conversion proves generator-visible equivalence. Do not mix compact TCS declarations with idiomatic C# declarations in one document.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `docs/guides/User-Guide.md`, `docs/guides/Model-Contract.md`, `artifacts/PLAN-TCS2-015-source-generator-2026-07-10.md`, fixtures `FX-TCS-CSRC-SOURCEGEN-001`, `FX-TCS-CSRC-ANALYZER-002`, and `FX-TCS-NEG-MIXED-CSRC-001`.

## Query: What was the tokenizer decision for keyword-v0 versus sigil-v0?

Answer: The repaired keyword syntax and original sigil syntax were both measured under pinned `o200k_base` and `cl100k_base` evidence. Neither candidate qualifies as portable compact syntax because each is token-negative in at least one portable scenario. Compact syntax remains experimental, and no portable token-efficiency claim is allowed from those candidates.

Primary sources: `artifacts/PLAN-TCS2-015-tokenizer-benchmark-2026-07-10.md`, `spec/benchmarks/tokenizer-results-2026-07-10.json`, `spec/benchmarks/benchmark-manifest.json`, and `artifacts/P5-HANDOFF.md`.

## Historical query: Why was P5 not ready before approval?

Historical answer: The pre-approval handoff recorded partial fail-closed traceability, incomplete retrieval acceptance and missing human V2 approval. This is not the current approval state: the 2026-07-10 P5 approval entry in `docs/rfc/CHANGELOG.md` records human V2 approval and closure of TEST-TCS-011 AC-2. The deferred public-baseline and Roslyn-corpus obligations did not become complete through that approval. Current implementation authority remains separately governed by the accepted Slice190 boundary and the user's pause.

Primary sources: `artifacts/PLAN-TCS2-015-traceability-report-2026-07-10.json`, `artifacts/PLAN-TCS2-015-traceability-report-2026-07-10.md`, `artifacts/P5-HANDOFF.md`, and `artifacts/PLAN-TCS2-015-walkthroughs-2026-07-10.md`.

## Query: How does TCSP handle stale bases, assertions, conflicts, and rollback?

Answer: The current TCSP definition is governed by accepted D04 (`docs/requirements/specification-catch-up/D04-tcsp-decisions.md`) and G06, with no production execution credit. The cited July harness fixtures are historical protocol probes, not proof of the complete D04 snapshot/request contract. TCSP patches are atomic. A patch names a base hash and applies only when the base is current. Assertions are checked before mutation. Stale bases, failed assertions, ambiguity, conflicts, malformed input, or validation failures reject the whole patch and preserve rollback/no-mutation behavior.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `artifacts/PLAN-TCS2-015-tcsp-semantics-2026-07-10.md`, `spec/grammar/tcsp.ebnf`, and TCSP fixtures `FX-TCSP-OPS-SUCCESS-001`, `FX-TCS-PATCH-STALE-001`, `FX-TCSP-ASSERT-FAIL-001`, `FX-TCSP-CONFLICT-001`, and `FX-TCSP-ROLLBACK-001`.

## Query: docs/rfc/TCS2-Draft-RFC-0.2.md DocumentKind cs tcs tcsp CompactProfile sig ast txt

Answer: RFC 0.2 defines three public document kinds: `cs`, `tcs`, and `tcsp`. Compact TCS profiles are `sig`, `ast`, and `txt`. TCSP uses the protocol profile `patch`; `patch` is not a CompactProfile. A `cs` document is headerless idiomatic C# source. A compact TCS document starts with a `tcs2` header. A TCSP patch document starts with a `tcsp` header.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, `spec/grammar/tcsp.ebnf`, and `docs/guides/Model-Contract.md`.

## Query: What is the TCS/2 static-constructor body rule by compact profile?

Answer: A semicolon-only static constructor is valid only in the `sig` compact profile. Every non-`sig` compact profile requires a static-constructor body. When a `sig` document is projected to C#, the projector synthesizes a valid empty static-constructor body without restoring omitted implementation behavior.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixture `FX-TCS-SIG-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: What are the TCS/2 constructor and destructor body rules by compact profile?

Answer: In `sig`, every constructor and destructor uses a semicolon and C# projection synthesizes an empty body without restoring omitted implementation behavior. In `ast` and `txt`, static constructors and destructors require bodies. A non-static constructor in `ast` or `txt` may use a semicolon only when it is a Roslyn-parseable `partial` defining declaration or `extern` declaration; every other non-static constructor requires a body.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixtures `FX-TCS-SIG-001`, `FX-TCS-AST-LIFECYCLE-BODY-SHAPES-001`, `FX-TCS-NEG-AST-CONSTRUCTOR-BODY-001`, and `FX-TCS-NEG-TXT-DESTRUCTOR-BODY-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: How does TCS/2 sig represent partial constructors?

Answer: C#-to-`sig` collapses one conservatively matched partial-constructor definition/implementation pair in an instance-constructible `partial` class, struct, record class, or record struct to one compact `partial ctor ...;` signature. Paired constructors permit only C# instance-constructor accessibility, optional `unsafe`, and `partial`; `static`, `extern`, and every other member modifier fail closed. `sig`-to-C# expands that signature into the semicolon defining declaration plus exactly one matching empty partial implementation, stripping declaration attributes, parameter attributes, and defaults from the synthesized implementation. Unmatched, ambiguous, signature-divergent, initializer-bearing, or implementation-metadata-bearing C# partial-constructor sets fail closed without bytes.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixtures `FX-TCS-SIG-PARTIAL-CONSTRUCTOR-001`, `FX-TCS-NEG-SIG-PARTIAL-CONSTRUCTOR-UNMATCHED-001`, `FX-TCS-NEG-SIG-PARTIAL-CONSTRUCTOR-METADATA-001`, `FX-TCS-NEG-SIG-PARTIAL-CONSTRUCTOR-CONTAINING-TYPE-001`, and `FX-TCS-NEG-SIG-PARTIAL-CONSTRUCTOR-MODIFIER-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: How does TCS/2 sig handle explicit constructor initializers?

Answer: In `sig`, constructor bodies remain omitted. For a constructor outside the partial-constructor pair contract, every representable explicit non-static `base(...)` or `this(...)` initializer is preserved canonically so compact-to-C# stub projection remains compilable and deterministic; if such an initializer cannot be represented on one compact line without changing C# token content, C#-to-`sig` emission fails closed with no bytes. Static constructors still reject initializers, and an initializer-bearing partial-constructor pair still fails closed under its separate contract.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixtures `FX-TCS-SIG-CONSTRUCTOR-INITIALIZER-001` and `FX-TCS-NEG-SIG-CONSTRUCTOR-INITIALIZER-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: How does TCS/2 canonicalize compact identifiers, namespace segments, and generic binders?

Answer: A compact identifier terminal contains decoded Unicode identifier text and at most one leading `@`; raw C# Unicode escape spellings are not compact identifier syntax. C# declaration identifiers, generic type-parameter identifiers, constraint binders, every compact block-namespace segment, and every `sig` file-scoped namespace projection segment emit from Roslyn `Identifier.ValueText`. Emission preserves one original `@`, adds one when decoded text is a reserved C# keyword, and does not over-escape contextual identifiers such as `var`. Compact namespace validation rejects every bare reserved-keyword segment. An `ast` file-scoped namespace remains a typed C# declaration payload. Canonical projection and same-profile re-emission are byte-idempotent.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixtures `FX-TCS-AST-TYPE-PARAMETER-IDENTIFIER-001`, `FX-TCS-SIG-TYPE-PARAMETER-IDENTIFIER-001`, `FX-TCS-AST-NAMESPACE-IDENTIFIER-001`, `FX-TCS-SIG-NAMESPACE-IDENTIFIER-001`, and `FX-TCS-NEG-NAMESPACE-KEYWORD-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: How does TCS/2 preserve nullable directives during compact source conversion?

Answer: C#-to-`ast` and C#-to-`sig` preserve each Roslyn `NullableDirectiveTrivia` at a compilation-unit boundary as a root `cs trivia NullableDirectiveTrivia` byte-bounded escape in its original order relative to root usings and top-level members. The payload uses canonical single-line directive text and supports `enable`, `disable`, or `restore` with optional `annotations` or `warnings`. Projection restores the ordered nullable-context transitions and canonical re-emission is byte-idempotent. In `ast`, an active valid `#pragma warning disable` or `#pragma warning restore` inside a block-bodied method is preserved by emitting exactly that nearest owning method as one `cs member MethodDeclaration` payload; enclosing namespaces and types remain compact when otherwise representable, directive and comment order is retained, and root nullable trivia is not duplicated. Other directive kinds, placements, owners, inactive directives, disabled text, and expression-bodied forms fail closed. `sig` preserves root nullable context while omitting implementation-body pragmas and bodies, and fails closed on non-root nullable context until a signature-safe placement is defined.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixtures `FX-TCS-AST-ROOT-NULLABLE-001`, `FX-TCS-SIG-ROOT-NULLABLE-001`, `FX-TCS-AST-METHOD-PRAGMA-WARNING-001`, `FX-TCS-NEG-AST-MEMBER-DIRECTIVE-001`, and `FX-TCS-NEG-AST-PRAGMA-WARNING-PLACEMENT-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: How does TCS/2 Ast preserve file-scoped namespaces?

Answer: The public compact namespace grammar remains the existing two-space block form. When C#-to-`ast` conversion encounters a syntactically valid top-level Roslyn `FileScopedNamespaceDeclarationSyntax`, it emits exactly one root `cs decl FileScopedNamespaceDeclaration` byte-bounded typed escape rather than converting it to compact `ns`. Root usings and root nullable escapes remain outside the payload in source order; already-emitted root nullable trivia is removed from the payload, while ordinary comments, namespace-scoped usings, members, bodies, and supported descendant method warning pragmas remain inside exactly once. Projection restores the file-scoped Roslyn declaration kind and canonical re-emission is byte-idempotent. Block-scoped namespaces remain compact, while `sig` keeps its existing compact block projection and makes no namespace-kind fidelity claim. The checked public inventory now accepts all 79 file-scoped namespace inputs in its exact pinned non-generated set, including `VectorIndexService.cs` through the bounded structured-documentation rule. This is complete evidence for that pinned set only, not a claim that arbitrary structured documentation or every future file-scoped input is supported.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixture `FX-TCS-AST-FILE-SCOPED-NAMESPACE-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: How does TCS/2 Ast preserve structured C# documentation trivia?

Answer: Only the C#-to-`ast` file-scoped namespace declaration escape has this bounded normalization rule. Diagnostic-free `///` structured documentation may contain XML elements and text, entities, ordinary double-quoted `cref` or `name` attributes, double-quoted `langword` text attributes on unprefixed `<see/>` empty elements, and empty elements. Ast preserves whether a supported empty-element `/>` token has zero or one preceding ASCII space and whether a supported attribute `=` token has zero or one ASCII space on either side. It also preserves an ordinary one-line block comment only in exact `token SP /* text */ SP token` trivia shape with no second comment between that token pair; other C# whitespace remains canonical. The candidate payload must use LF for emitted end-of-line trivia and documentation newline tokens and reparse as exactly one error-free `FileScopedNamespaceDeclarationSyntax`. After separately emitted root nullable trivia is removed and every supported structured-documentation attribute or slash token state is restored exactly, Ast creates source and candidate proof views. With accepted block comments, Ast first compares exact comment text, owner/next token kinds and trivia, plus any retained one-line single-statement terminal/closing-brace kinds and trivia, then removes only those proven-equal comment trivia nodes. Ast symmetrically applies Roslyn `NormalizeWhitespace(eol: "\n")` to both proof views, canonicalizes emitted trivia and documentation-newline tokens to LF, removes only Roslyn `WhitespaceTrivia` and `EndOfLineTrivia`, and requires both ordinal `ToFullString()` equality and Roslyn `SyntaxFactory.AreEquivalent(..., topLevel: false)`. This permits canonical layout reflow only: comment text, directives, disabled text, XML text, literals, identifiers, and all other semantic tokens remain exact. The bounded exception does not weaken non-whitespace structural or textual comparison. Block documentation, multiline or differently spaced block comments, unsupported structured-documentation attributes, malformed XML, XML comments, CDATA, processing instructions, prefixed names, skipped tokens, unsupported slash or equals trivia, or any remaining difference fails closed with `EMIT-0001` and no bytes. Generic typed escapes and `sig` are unchanged.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixture `FX-TCS-AST-STRUCTURED-DOCUMENTATION-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: What does hermetic source-generator replay prove, and what does it not prove?

Answer: Fixture `FX-TCS-CSRC-GENERATOR-INPUTS-003` carries a bounded `evaluated-hermetic` receipt for the probe, using one `AdditionalText` and non-empty analyzer-config inputs. The replay compares two child receipts and includes component identities, diagnostics and generated-source hashes. Child processes inherit environment state, and some negative-control paths branch on mutation flags before exercising the real detection logic. Neither the fixture nor its timeout probe establishes general sandboxing or full Roslyn generator equivalence. The separate pinned public Storage replay uses zero `AdditionalTexts`.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/schemas/csharp-generator-replay.schema.json`, fixture `FX-TCS-CSRC-GENERATOR-INPUTS-003`, and `docs/guides/Public-McpServer-Migration.md`.

## Query: What do the pinned public McpServer Storage migrated-output token counts prove?

Answer: The checked Storage token report records 127 rows including three generated documents. It records 1,208,826 source bytes and 868,696 migrated bytes. For `o200k_base`, counts are 218,851 source tokens and 201,688 migrated tokens. For `cl100k_base`, counts are 200,807 and 183,534. Its `vocabularyFingerprint` fields repeat the data assembly hashes used by Microsoft.ML.Tokenizers 2.0.0. The measured scope is this Storage subset under these two tokenizers. Repair-token costs and portable efficiency remain unproved.

Primary sources: `spec/schemas/csharp-migrated-output-token-report.schema.json`, `docs/guides/Public-McpServer-Ast-Migration.md`, `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-ast-token-report.json`, and `spec/benchmarks/benchmark-manifest.json`.

## Query: How does TCS/2 bound TXT sidecar byte-offset generation work?

Answer: For decodable UTF-8 input, TXT sidecar generation derives all segment byte offsets and lengths in `O(n + s)` work, where `n` is the decoded UTF-16 input length and `s` is the emitted segment count. It must not repeatedly encode source prefixes for successive segments. Conformance uses deterministic instrumentation that counts every UTF-16 code unit passed to byte-counting operations while deriving offsets and lengths; elapsed-time-only assertions are insufficient. This changes neither TXT sidecar bytes nor exact reconstruction behavior.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `tests/Tcs2.Core.Tests/Tcs2TxtSidecarScalingTests.cs`, FR-TCS-005, FR-TCS-009, TR-TCS-TXT-001, TR-TCS-LIMIT-001, TEST-TCS-006, TEST-TCS-014, and TEST-TCS-016.

## Query: How does TCS/2 preserve compilation-unit extern aliases and global attributes?

Answer: In both `ast` and `sig`, C# conversion emits every compilation-unit `extern alias` as one root `cs decl ExternAliasDirective` byte-bounded escape and every assembly- or module-targeted global attribute list as one root `cs decl AttributeList` escape. Canonical order is extern aliases, compact `use` declarations, global attribute escapes, then declarations. Root nullable trivia remains separate and appears once; comments/trivia owned by each escaped singleton remain in that payload once. These two special declaration kinds validate only at compact document root, must contain exactly one diagnostic-free compilation-unit node, and may contain no other compilation-unit child, directive, or disabled text. Global attributes require an explicit `assembly` or `module` target. Wrong placement, multiple nodes, bad targets, malformed/trailing syntax, and namespace-scoped extern aliases fail closed without bytes. This preserves binding and assembly/module metadata in Sig as well as Ast. The rule does not claim complete comment fidelity for comments owned by compact uses or EOF.

Primary sources: `docs/rfc/TCS2-Draft-RFC-0.2.md`, `spec/grammar/tcs2.ebnf`, fixtures `FX-TCS-AST-COMPILATION-UNIT-NONMEMBER-001`, `FX-TCS-SIG-COMPILATION-UNIT-NONMEMBER-001`, `FX-TCS-NEG-CSRC-NAMESPACE-EXTERN-001`, and `spec/fixtures/coverage-matrix.md`.

## Query: What Roslyn and .NET SDK baseline does TCS/2 support?

Answer: TCS/2 selects .NET SDK 10.0.400 with `rollForward: disable` and `allowPrerelease: false`, and pins the Microsoft.CodeAnalysis package family to stable 5.9.0. The SDK compiler assemblies and NuGet compiler/workspace assemblies independently report Roslyn assembly identity 5.9.0.0; their exact package, source-commit, file-version, informational-version, location, and content-hash identities are generated and schema-validated rather than inferred from version labels. The checked current identity is produced only by the canonical Release ReferenceHarness path on the declared OS/architecture. The prior SDK 10.0.303 and Roslyn 5.6.0 identity remains a named historical baseline, and the generated eighteen-artifact upgrade delta rejects any unexplained hash or classification drift. The pinned public McpServer source commit and its authored SDK request remain immutable; TCS/2 recaptures that source under selected SDK 10.0.400 and records both requested and resolved identities.

Primary sources: `docs/decisions/ADR-0006-newest-stable-roslyn.md`, `spec/fixtures/toolchain/tcs2-toolchain-identity.json`, `spec/fixtures/toolchain/tcs2-toolchain-identity-10.0.303-roslyn-5.6.0.json`, `spec/fixtures/toolchain/roslyn-5.6.0-to-5.9.0-delta.json`, and `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-project-context.json`.

## P5 Use

These query answers are retrieval aids only, not new protocol rules or current implementation verdicts. The historical P5 gate required synchronized projections, zero failures/skips, resolved or approved deferrals and human V2 approval; the approval was subsequently recorded in the changelog and TEST-TCS-011. That history does not authorize resuming paused implementation or count deferred product work as done.

## Query: How does TCS/2 execute and attest the pinned public McpServer analyzers and generators?

Answer: Offline checks compare the stored `csharp-public-generator-replay` receipt with pinned inputs and the local runtime. They do not rerun the external project. The checked receipt records two Windows x64 runs, 10 analyzer assemblies, two analyzer dependencies, 11 generator assemblies, three analyzer configs, zero `AdditionalTexts` and 127 source documents. Reproduction requires the pinned source, SDK 10.0.400 contract, matching runtime bindings and restored inputs. `networkRestorePerformed: false` documents the replay command's restore behavior. Process isolation supplies no network sandbox. The checked receipt shows the historical result, while a `prerequisite-failed` record shows only the unmet prerequisite.

Primary sources: `docs/guides/Public-McpServer-Migration.md`, `spec/schemas/csharp-public-generator-replay.schema.json`, `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-generator-replay.json`, TR-TCS-CSRC-001, TEST-TCS-012, and TEST-TCS-013.
