# TCS/2 Draft RFC 0.2

Status: Corrective RFC with historical P5 approval recorded on 2026-07-10. Current definition amendments are governed by section 19 and their hash-bound hostile-review receipts; historical approval does not accept unimplemented or deferred work.

Authority: MCP requirements database, `docs/requirements/Requirements-Traceability-Policy.md`, `docs/decisions/Source-Lineage-Matrix.md`, and this RFC.

Normative keywords: MUST, MUST NOT, SHOULD, MAY

RFC version: 0.2. The compact wire header remains `tcs2 0.1` until a wire-version bump is explicitly approved.

## 1. Purpose

TCS/2 defines deterministic document forms for C# collaboration, compact agent-facing review, and atomic patching. It optimizes total session cost: input tokens, output tokens, and repair tokens per compiling, test-passing change.

This draft originated in PLAN-TCS2-015 audit remediation. The recorded 2026-07-10 human V2/P5 approval is historical acceptance of that bounded handoff, not a blanket approval of later specification amendments or deferred implementation. Token-efficiency, source-generator, exact-byte reconstruction and patch-safety claims require their own accepted executable evidence at the claimed scope; current requirements catch-up grants definition acceptance only.

## 2. Source Authority and Traceability

MCP is the source of truth for FR, TR, TEST, TODO, and traceability state. Markdown files are projections or handoff documents.

Every normative behavior in this RFC MUST trace to at least one FR, one TR, one TEST, and one evidence artifact before P5 exits. Evidence artifacts include executable fixtures, schemas, grammar productions, benchmark reports, walkthrough records, or validation reports.

## 3. Terms

- DocumentKind: one of `cs`, `tcs`, or `tcsp`.
- CompactProfile: one of `sig`, `ast`, or `txt`.
- TCSP protocol profile: `patch`; this is not a CompactProfile.
- C# source document: a `cs` DocumentKind parsed as an idiomatic C# compilation unit.
- Compact TCS document: a `tcs` DocumentKind with a `tcs2` header and one CompactProfile.
- TCSP patch document: a `tcsp` DocumentKind with a `tcsp` header and the `patch` protocol profile.
- Context: canonical JSON side data needed to reconstruct, bind, measure, or patch a document.
- Anchor: snapshot-local lowercase base36 identifier for a patch target.
- Mixed-mode document: a single document that interleaves compact TCS declarations and idiomatic C# declarations outside C# comments or strings.

`cs` and `tcsp` MUST NOT be treated as compact profiles. Any schema, manifest, guide, or diagnostic that uses `profile` to mean both document kind and compact profile is a compatibility defect to be repaired before P5.

## 4. Document Classification

A conforming implementation MUST classify input before parsing. Classification consumes an optional UTF-8 BOM, then examines the exact next bytes:

1. `tcs2 ` classifies the document as DocumentKind `tcs`.
2. `tcsp ` classifies the document as DocumentKind `tcsp`.
3. Every other input is DocumentKind `cs` and MUST be parsed as an idiomatic C# compilation unit using the selected Roslyn parse options.

Headerless compact TCS is not valid. Headerless input that resembles compact TCS is still `cs` and receives Roslyn diagnostics if it is not valid C#.

A document MUST NOT mix compact TCS declarations and idiomatic C# declarations. Compact-looking text inside C# comments, strings, raw strings, or verbatim strings has no TCS meaning.

Default C# parse options for reference validation are .NET 10 reference assemblies, C# 14 language version, nullable enabled unless a fixture overrides it, and deterministic analyzer configuration recorded in the fixture.

## 5. Public Syntax Policy

The public compact syntax is TCS. Implementations MUST NOT expose default RCL prefix expressions, numeric slots, or public RSexp wire representation as normal TCS/2 syntax.

C# expressions, statements, and declarations remain verbatim C# when embedded by compact TCS boundaries or typed escapes. A tool MAY convert C# source mode to compact TCS only when validation proves the conversion preserves the declared fidelity profile.

When C# declarations are converted to compact TCS, declaration attributes MUST retain source order and precede accessibility. Accessibility MUST be canonicalized before all non-accessibility modifiers; combined accessibility MUST be emitted as `protected internal` or `private protected`. Type and member modifiers MUST then be emitted in the same deterministic context-specific order enforced by compact parsing, regardless of their order in the source C#. Canonical modifier reordering MUST NOT change declaration bodies, expression bodies, identifiers, types, attributes, or other syntax. The `ast` profile MUST preserve whether a record declaration uses a semicolon body or a brace-delimited body; a semicolon-bodied record that cannot be represented by the compact type-block production MUST use a typed declaration or member escape.

Compact namespace declarations MUST use `ns <dotted-identifier>` followed by a two-space-indented block. Namespace blocks MAY contain compact `use` declarations, nested namespace declarations, compact type declarations, typed C# escapes, and comments. Namespace names MUST be one or more simple identifiers separated by literal dots; invalid dotted identifiers MUST be rejected with a stable grammar diagnostic.

Because the compact wire has no file-scoped namespace production, C#-to-`ast` conversion MUST serialize each syntactically valid top-level Roslyn `FileScopedNamespaceDeclarationSyntax` as exactly one root `cs decl FileScopedNamespaceDeclaration` typed escape. Root `using` declarations and root nullable escapes MUST remain outside that payload in source order. Root nullable trivia already emitted separately MUST be removed from the declaration payload, while ordinary comments, namespace-scoped usings, and namespace members remain inside it. Block-scoped namespaces remain compact. `sig` retains compact block namespace projection and does not claim namespace declaration-kind fidelity.

Compilation-unit non-member declarations MUST NOT be silently omitted. For both `ast` and `sig`, C#-to-compact conversion MUST serialize each compilation-unit `ExternAliasDirectiveSyntax` as exactly one root `cs decl ExternAliasDirective` typed escape and each compilation-unit assembly- or module-targeted `AttributeListSyntax` as exactly one root `cs decl AttributeList` typed escape. These escapes retain binding and assembly/module metadata even in `sig`. Canonical root order is extern aliases, compact `use` declarations, global attribute-list escapes, then declarations. Supported root nullable trivia remains a separate root trivia escape and MUST occur exactly once; ordinary comments and trivia owned by an escaped extern alias or global attribute list MUST remain in that singleton payload exactly once. A `decl` escape for either special kind is valid only at the compact document root, MUST reparse as exactly one diagnostic-free compilation-unit node of the declared kind, and MUST contain no other extern, using, attribute, member, directive, or disabled-text node. An `AttributeList` payload MUST have an explicit `assembly` or `module` target. Compilation-unit non-member escapes inside namespaces or types, multiple-node payloads, missing or other attribute targets, malformed or trailing syntax, and namespace-scoped extern aliases MUST fail closed with a stable diagnostic and no output bytes. This rule does not claim complete comment fidelity for comments owned by compact `use` nodes or the compilation-unit end-of-file token.

For that C#-to-`ast` file-scoped declaration escape only, an implementation MUST preserve diagnostic-free structured documentation comments written with `///` exterior trivia when they contain XML elements or text, entities, ordinary double-quoted `cref` or `name` attributes, double-quoted `langword` text attributes on unprefixed `<see/>` empty elements, and empty elements. It MUST preserve whether each supported empty-element `/>` token has zero or one preceding ASCII space and whether each supported attribute `=` token has zero or one ASCII space on either side. Within the same declaration escape, it MUST also preserve an ordinary one-line block comment only in the exact token-trivia shape `token SP /* text */ SP token`, with that comment as the sole non-whitespace trivia between the two tokens. The normalized payload MUST use LF for every emitted end-of-line trivia or structured-documentation newline token, regardless of the source line endings, and MUST reparse as exactly one error-free `FileScopedNamespaceDeclarationSyntax`. After separately emitted root nullable trivia is removed and every supported structured-documentation attribute or slash token state has been restored exactly, an implementation MUST create source and candidate proof views. With accepted block comments, it MUST first compare each comment exactly for text, owner-token kind, next-token kind, owner trailing trivia, and next-token leading trivia; when a source one-line single-statement block is retained, it MUST also compare the terminal-token and closing-brace kinds and trivia. It MUST remove only those proven-equal block-comment trivia nodes from the proof views. The implementation MUST then apply Roslyn `NormalizeWhitespace(eol: "\n")` symmetrically to both proof views, canonicalize their end-of-line trivia and structured-documentation newline tokens to LF, remove only Roslyn `WhitespaceTrivia` and `EndOfLineTrivia`, and require both ordinal `ToFullString()` equality and Roslyn `SyntaxFactory.AreEquivalent(..., topLevel: false)`. This dual proof permits canonical layout reflow only; comment text, directives, disabled text, XML text, literals, identifiers, and every other semantic token remain exact. This bounded exception addresses Roslyn equivalence results after canonical whitespace reflow and MUST NOT weaken any non-whitespace structural or textual comparison. Block documentation comments, multiline or differently spaced block comments, multiple block comments between the same token pair, unsupported structured-documentation attributes, malformed or diagnostic-bearing XML, XML comments, CDATA, processing instructions, prefixed names, skipped tokens, tabs, multiple spaces, line breaks in the preserved slash or equals trivia, and any remaining structural difference MUST make C#-to-`ast` emission fail closed with `EMIT-0001` and no output bytes. This rule does not change generic typed-escape normalization or `sig`.

Compact delegate declarations MUST use single-line signature syntax: optional canonical attributes, optional visibility, canonical modifiers, `delegate`, verbatim C# return type text, delegate name with optional generic type parameters, a C# parameter list, and optional `where` clauses. Compact delegates MUST NOT use empty type blocks because the return type and parameter list are API-visible and source-generator-visible contract data.

Implementations that expose a compact-to-C# projection MUST reject unsupported or non-Roslyn-parseable output instead of emitting partial C#. The projection MUST preserve API-visible data represented by the accepted compact syntax for namespaces, usings, delegates, type headers, and member signatures.

## 6. Profiles and Fidelity

DocumentKind `cs` preserves source bytes and Roslyn compilation-unit semantics. A no-op operation over a `cs` document MUST emit the original bytes exactly.

CompactProfile `sig` emits API-relevant declarations, attributes, generic parameters, constraints, nullability, tuple names, documentation required by the public contract, and other generator/API-visible metadata while omitting bodies.

CompactProfile `ast` emits enough structure to reconstruct a Roslyn-equivalent syntax tree for supported constructs. Unsupported constructs MUST use typed C# escapes or remain in `cs` source mode.

When C# source is converted to `ast` or `sig`, every Roslyn `NullableDirectiveTrivia` at a compilation-unit ordering boundary before a root `using` or top-level member, or before the end-of-file token, MUST be emitted in relative source order as a root `cs trivia NullableDirectiveTrivia` escape. Its payload MUST be the canonical single-line Roslyn directive text using UTF-8 and LF framing, including `enable`, `disable`, or `restore` and any `annotations` or `warnings` target. Compact-to-C# projection MUST restore the same ordered nullable-context transitions, and projected C# MUST canonically re-emit the same compact escapes.

During C#-to-`ast` conversion, an active and syntactically valid Roslyn `PragmaWarningDirectiveTrivia` whose action is `disable` or `restore` MAY be preserved only when it occurs within the block body of a `MethodDeclarationSyntax` and that method is its nearest owning member. When no enclosing declaration already requires a broader Ast declaration escape, the emitter MUST serialize the entire method as exactly one `cs member MethodDeclaration` typed escape; an otherwise representable containing namespace or type MUST remain compact. A required file-scoped namespace declaration escape subsumes descendant method escapes, retaining their supported directives and comments within the single namespace payload. Root nullable escapes remain separate and MUST NOT be duplicated. Projection and canonical re-emission MUST retain exactly one copy of each warning directive and ordinary comment in their original relative order. Warning pragmas outside method block bodies, warning pragmas owned by any other member kind, expression-bodied placements, other directive kinds, inactive directives and disabled text MUST fail closed without bytes until separately defined.

`sig` MUST preserve the supported compilation-unit nullable context, MAY omit non-nullable directives that occur only in omitted implementation bodies, and MUST fail closed on nullable directives outside the supported compilation-unit boundary until a signature-safe placement is defined.

CompactProfile `txt` preserves exact-byte reconstruction through a content-addressed original byte blob and sufficient sidecar metadata.

DocumentKind `tcsp` defines atomic patch operations over a base snapshot. It MAY patch `cs` or `tcs` snapshots only when anchors and assertions derive from the same immutable base.

## 7. Canonical Compact Text

Canonical compact TCS documents MUST use UTF-8 without BOM, LF line endings, two-space indentation, and no tab characters. Visibility MUST precede modifiers. Modifier order is:

`file`, `new`, `const`, `static`, `abstract`, `sealed`, `virtual`, `override`, `readonly`, `volatile`, `async`, `unsafe`, `extern`, `partial`, `ref`, `scoped`, `required`. This recovered order does not permit a modifier in an invalid declaration context; see FR-TCS-039/TEST-TCS-054.

Canonical re-emission MUST be idempotent. Re-emitting a canonical compact document MUST produce byte-identical canonical bytes.

Compact identifier terminals MUST contain decoded Unicode identifier text with at most one leading `@`; raw C# Unicode escape spellings such as `\u0054` and `\U00000054` are not compact identifier syntax. When C# declarations are emitted to compact TCS, declaration identifiers, generic type-parameter identifiers, constraint-clause binder identifiers, every segment of a compact block namespace, and every segment of a `sig` file-scoped namespace block projection MUST use Roslyn `Identifier.ValueText`; emission MUST preserve one leading `@` when the source identifier was verbatim, add one leading `@` when decoded text is a reserved C# keyword, and MUST NOT over-escape contextual identifiers such as `var`. Compact namespace validation MUST reject a bare reserved C# keyword in any dotted segment and MUST require exactly one leading `@` for that reserved segment. An `ast` file-scoped namespace remains a typed C# declaration payload, and identifiers inside all verbatim C# payload boundaries remain governed by C# syntax.

Attribute lists in compact type declarations, member declarations, generic parameters, and enum members MUST be scanned with C# string, character, raw string, verbatim string, and comment awareness. Compact delimiters inside C# attribute arguments MUST NOT terminate the attribute list. Declaration-leading attribute lists MUST precede visibility and modifiers and MUST preserve source order. Generic parameter attributes MUST be targetless; explicit C# attribute target specifiers such as `return:` and `param:` MUST be rejected for compact generic parameters.

Callable parameter lists MUST be scanned with C# string, character, raw string, verbatim string, and comment awareness. Compact delimiters inside parameter attributes or default-value expressions MUST NOT terminate the parameter list. Supported callable parameter lists MUST reject invalid compact modifier combinations and MUST be accepted only when a Roslyn-compatible probe parses the parameter list without syntax errors.

Primary constructor parameter lists on compact type declarations MUST use the same C#-aware delimiter scanning and MUST be accepted only when a Roslyn record primary-constructor probe parses the parameter list without syntax errors.

Compact operator declarations MUST be declared `public static` and MUST validate C# operator parameter arity. Unary operators `+`, `-`, `!`, `~`, `++`, `--`, `true`, and `false` accept one parameter; binary operators `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>`, `>>>`, `==`, `!=`, `<`, `>`, `<=`, and `>=` accept two parameters; conversion operators `implicit` and `explicit` accept one parameter. Operators `+` and `-` are valid in either unary or binary form. Non-conversion operators MUST declare at least one parameter whose syntactic type denotes the nearest containing compact type. Conversion operators MUST declare either a source parameter type or target return type that denotes the nearest containing compact type. This syntactic containing-type check compares the unqualified type name after removing nullable annotations and generic type arguments; array and pointer wrappers do not satisfy the containing-type rule. Full Roslyn binding equivalence remains a separate conformance obligation.

Compact constructor declarations MUST use a constructor name that exactly matches the nearest containing compact type declaration name, excluding generic arity and type parameters. Compact constructor declarations MUST reject extension-style `this` parameter modifiers. Static compact constructors MUST omit visibility, MUST declare an empty parameter list, and MUST omit constructor initializers. In the `sig` profile, every compact constructor and destructor MUST omit its body with a semicolon; compact-to-C# projection MUST synthesize a valid empty body without restoring omitted implementation behavior. In `sig`, for a constructor outside the partial-constructor pair contract, every representable explicit non-static constructor initializer (`base(...)` or `this(...)`) MUST be preserved canonically so the synthesized stub remains compilable and deterministic; this does not restore an omitted body. If such an initializer cannot be represented on one compact line without changing token content, C#-to-`sig` emission MUST fail closed without bytes. In every non-`sig` compact profile, a static constructor and a destructor MUST contain a body. A non-static constructor in a non-`sig` profile MAY omit its body only when it is a Roslyn-parseable `partial` defining declaration or `extern` declaration; every other non-static constructor MUST contain a body. In `sig`, C# emission MUST collapse a supported partial-constructor definition/implementation pair to one compact partial-constructor signature. The containing type MUST be an instance-constructible `partial` class, struct, record class, or record struct. Each paired constructor MUST use only a permitted C# instance-constructor accessibility, optional `unsafe`, and `partial`; `static`, `extern`, and every other member modifier are unsupported. Support is limited to exactly one partial definition and one block- or expression-bodied implementation in the same containing type with identical canonical name, modifiers, parameter modifiers, parameter types, and parameter names; the implementation MUST NOT carry declaration attributes, parameter attributes, defaults, or a constructor initializer. Projection MUST expand one compact partial constructor into its semicolon defining declaration plus exactly one matching empty partial implementation, stripping declaration attributes, parameter attributes, and defaults from the synthesized implementation. Unmatched, ambiguous, signature-divergent, initializer-bearing, or implementation-metadata-bearing C# partial-constructor sets MUST fail closed without bytes. Compact property and indexer accessor blocks MUST contain only `get`, `set`, or `init`, MUST NOT repeat an accessor, and MUST NOT declare both `set` and `init`. Compact event accessor blocks, when present, MUST contain exactly one `add` and one `remove` accessor. Compact indexer declarations MUST declare at least one parameter and MUST reject `ref`, `out`, and `this` parameter modifiers. Indexer `in` and `params` parameters are valid when the Roslyn-compatible parameter-list probe accepts them.

C# source documents preserve source bytes by default. Formatting C# source is a separate operation and MUST NOT be implicit.

## 8. Canonical JSON, Hashes, and Context

Canonical JSON MUST use RFC 8785 JSON Canonicalization Scheme (JCS). Hash identifiers MUST be computed over canonical bytes and encoded as `sha256:<base64url-no-padding>`.

Context records MUST include DocumentKind. Compact TCS context records MUST include CompactProfile. TCSP context records MUST include protocol profile `patch`.

Context-backed elision of usings, aliases, trivia, or symbol metadata is allowed only when reconstruction is structurally equivalent or byte-exact as required by the declared profile. Otherwise the implementation MUST reject with a stable diagnostic.

## 9. Symbol Identity

Symbol identity MUST use durable RCL-derived descriptors plus Roslyn binding data. The public symbol key is:

`tcs2:sym:sha256:<base64url-no-padding>`

The hash input is the JCS canonical descriptor. The full descriptor MUST be stored with the key for collision checks. Descriptor fields MUST cover assembly identity, metadata name, kind, arity, containing symbols, parameter types, parameter modifiers, return type, ref kind, nullability, dynamic flags, tuple names, native integers, array rank, pointer/ref-like state, and calling convention where applicable.

A symbol key MUST remain stable across local syntax motion when Roslyn binding identity is unchanged.

## 10. Typed C# Escapes

Typed C# escapes MUST declare the expected syntactic role and Roslyn kind. Valid escape roles are `decl`, `member`, `stmt`, `expr`, `token`, and `trivia`.

The normative compact escape header is `cs <role> <RoslynKind> bytes <decimal_length>`, followed by LF and exactly `<decimal_length>` UTF-8 payload bytes for parser-slice 023. Arbitrary non-UTF-8 byte preservation remains part of `txt` sidecar reconstruction, not this compact parser slice.

Escape payloads MUST be length-delimited or otherwise bounded by a deterministic grammar production. Fenced payloads are informative examples only and are not normative where delimiter ambiguity is possible.

Typed escapes are validation boundaries, not raw unscoped blobs. An escape with mismatched kind, invalid payload, or invalid syntactic position MUST reject.

## 11. TCSP Patch Semantics

TCSP patches MUST name one immutable base hash. All anchors, assertions, and operations bind to that base.

Anchors are assigned by zero-based depth-first pre-order traversal over addressable base nodes. Anchor `0` identifies the first addressable node. Later anchors are lowercase base36 without leading zeros.

Patch application is atomic:

1. Parse and validate the patch.
2. Load and verify the immutable base hash.
3. Build the base anchor map.
4. Evaluate assertions.
5. Preflight all operation conflicts.
6. Apply operations to an isolated candidate.
7. Validate the candidate against the target DocumentKind/profile.
8. Commit only if every prior step succeeds.

Malformed operations, stale bases, failed assertions, ambiguous anchors, conflicting operations, invalid context references, and candidate validation failures MUST reject without partial mutation.

TCSP payloads MUST be byte-length delimited or context references. Ambiguous markdown-style fences are not normative patch payload boundaries.

## 12. Exact Text Reconstruction

The `txt` profile MUST reconstruct the original byte stream exactly when sidecars are present. TXT sidecars MUST record:

- original content hash;
- byte length;
- media type;
- optional declared encoding;
- BOM state when known;
- line-ending summary;
- token/trivia byte or text mappings sufficient for reconstruction;
- sidecar schema version.

Arbitrary source bytes are in scope. Undecodable or non-UTF-8 inputs MUST still round-trip when the original byte blob and sidecar data are available. Validation MUST fail when sidecar coverage is insufficient.

For decodable UTF-8 input, TXT sidecar generation MUST derive all segment byte offsets and lengths in `O(n + s)` work, where `n` is the decoded UTF-16 input length and `s` is the emitted segment count. Implementations MUST NOT repeatedly encode source prefixes for successive segments. Conformance MUST use deterministic work instrumentation that counts every UTF-16 code unit passed to byte-counting operations while deriving segment offsets and lengths; elapsed-time-only assertions are insufficient.

## 13. Diagnostics Registry

Diagnostics MUST include code, severity, phase, message, expected, actual, and either source location or anchor.

First-release diagnostic codes and templates:

| Code | Severity | Phase | Message template |
|---|---|---|---|
| CLASSIFY-0001 | error | classify | Unsupported or unrecognized TCS/2 header version or profile. |
| CLASSIFY-0002 | error | classify | Compact TCS documents must not mix compact declarations with idiomatic C# declarations. |
| CSRC-0001 | Roslyn-mapped | parse | {Roslyn diagnostic message} |
| CSRC-0002 | error | parse or emit | C# source mode input must be valid UTF-8 for {operation}. |
| GRAMMAR-0001 | error | parse | Compact TCS parse failure. |
| TCS2-ESCAPE-0001 | error | validation | Typed C# {kind} escape payload must contain {expected}; got {actual}. |
| EMIT-0001 | error | emit | Compact TCS emit failure. |
| UNSUPPORTED-0001 | error | calling operation | Document kind {kind} is not implemented for {operation}. |
| COMPAT-0001 | error | validate | Artifact schema version is unsupported. |
| CANON-0001 | error | canonicalize | Canonical text violation. |
| CONTEXT-0001 | error | context | Invalid or stale context reference. |
| SYMBOL-0001 | error | context | Symbol descriptor or binding mismatch. |
| ALIAS-0001 | error | measure | Alias rejected by tokenizer profile policy. |
| PATCH-0001 | error | patch | TCSP base hash is stale. |
| PATCH-0002 | error | patch | TCSP operation is malformed or unknown. |
| PATCH-0003 | error | patch | TCSP assertion failed before mutation. |
| PATCH-0004 | error | patch | TCSP operation is ambiguous or conflicts with another operation. |
| TXT-0001 | error | reconstruct | TXT reconstruction requires explicit document, sidecar, and blob data. |
| TXT-0002 | error | txt-sidecar | TXT sidecar generation requires valid UTF-8 C# source bytes. |
| TXT-0003 | error | reconstruct | TXT reconstruction artifact is missing or unreadable. |
| TXT-0004 | error | reconstruct | TXT sidecar is malformed or inconsistent with its declared structure. |
| TXT-0005 | error | reconstruct | TXT source blob does not match the compact document or sidecar metadata. |
| LIMIT-0001 | error | calling operation | Input or reconstruction artifact exceeds the configured byte limit. |
| LIMIT-0002 | error | parse or emit | Typed C# escape payload exceeds the configured byte limit. |
| LIMIT-0003 | error | parse or reconstruct | Compact structure exceeds the configured structural-depth limit. |
| LIMIT-0004 | error | calling operation or usage | Resource-limit configuration is invalid or unsupported. |
| LIMIT-0005 | error | operation | Operation was canceled or exceeded the configured duration. |
| CLI-0001 | error | usage | Unknown command. |
| CLI-0002 | error | usage | Unknown option. |
| CLI-0003 | error | usage | Only one input path is allowed. |
| CLI-0004 | error | usage | Option requires a value. |
| CLI-0005 | error | usage | Unknown compact profile. |
| IO-0001 | error | io | I/O failure. |
| INTERNAL-0001 | error | internal | Unexpected internal failure. |
| FIXTURE-0001 | error | validate | Invalid fixture manifest or artifact reference. |
| MEASURE-0001 | error | measure | Missing or unreproducible token measurement. |
| SECURITY-0001 | error | security | Security policy rejection. |

Codes are case-sensitive and permanent within schema version 0.2. `TCS2-ESCAPE-0001` retains its historical prefix as an explicit compatibility exception; producers MUST NOT add or remove prefixes from any other code. Placeholder text in braces is substituted with operation-specific data, but the code, severity mapping, phase class, required fields, and template meaning are stable. Changing any of those semantics requires a new code or incompatible schema version.

Structured JSON diagnostics MUST use the `diagnostics.schema.json` versioned envelope. Each diagnostic MUST contain exactly one location mechanism: `source` with one-based line and column plus zero-based byte offset and byte length, or a stable `anchor`. Producers without a natural location MUST emit anchor `0`. Guides, schemas, executable fixtures, and troubleshooting documents MUST use the same code for the same condition. Consumers MUST reject unsupported schema versions and MUST NOT silently reinterpret unknown codes.

## 14. Token Measurement and Syntax Selection

Portable token-efficiency claims require pinned tokenizer package versions and vocabulary fingerprints for both `o200k_base` and `cl100k_base`.

The portable compact syntax decision compares exactly two candidates:

1. `keyword-v0`: repaired full-word compact syntax.
2. `sigil-v0`: original short declaration/sigil syntax.

A candidate qualifies only if it passes conformance, is never token-negative in any declared portable fixture under either tokenizer, and has aggregate savings versus idiomatic C# under both tokenizers. If both qualify, choose the candidate with the lower worst corpus/tokenizer ratio. If the ratio difference is within 0.1 percent, choose `keyword-v0`. If neither qualifies, compact syntax remains experimental and no portable efficiency claim is allowed.

Model-observed repair claims MUST record model snapshot, prompts, tools, configuration, raw transcript, compile result, test result, and input/output/repair token counts.

## 15. Source Generator Validation

C# source mode exists to support source generators, analyzers, and normal compiler pipelines. Source-generator validation fixtures MUST record parse options, references, analyzer config options, AdditionalTexts, generator identity, diagnostics, generated-source hashes, and output expectations.

A validation-only hermetic project replay MUST evaluate a checked SDK project through `MSBuildWorkspace` in a child process using the checked `global.json` policy and locked restore inputs. The canonical receipt MUST record exact parse and compilation options; ordered reference paths, assembly identities, hashes, and aliases; global, per-syntax-tree, and per-`AdditionalText` analyzer-config scopes; exact `AdditionalText` bytes and metadata; component observations; diagnostics; and generated-source hashes. The ordinary repository-validation path MUST invoke the same parent replay executor for every registered replay fixture; checking only a static receipt is nonconforming. The parent MUST execute only exact allowlisted assembly names, component type names, and binary SHA-256 hashes. It MUST prove its finite timeout with a separately allowlisted deterministic ready/block probe, terminate the complete timed-out child process tree, and remove temporary replay state. The probe MUST atomically publish its decimal process ID and UTC start-time ticks as `<pid>|<utc-start-ticks>\n` in `timeout.ready`; validation MUST observe that identity before timeout and prove the same process identity no longer exists afterward. Missing, extra, duplicate, path-traversing, symlink-escaping, SDK- or lock-mismatched, schema-invalid, component-mismatched, crashed, timed-out, nondeterministic, diagnostic-mismatched, duplicate-hint, or unexpectedly productive inputs MUST fail closed without partial worker output. Successful replay MUST produce two byte-identical canonical child receipts and exactly four diagnostic-free, byte-identical headerless-`cs` no-op observations named `classify-parse`, `default-emit`, `canonicalize`, and `to-csharp`. A hermetic probe is prerequisite evidence only and MUST NOT be described as execution of pinned public components; a pinned public project context with no `AdditionalTexts` remains a separate analysis-only lane until its recorded components are safely replayed.

A no-op `cs` round trip MUST preserve exact source bytes. A patch or conversion that changes generator-visible behavior MUST either match a declared expected output or reject.

Compact conversion is not source-generator safe unless an executable fixture proves generator-visible equivalence.

## 16. Conformance Artifacts

Executable fixture directories MUST identify artifact kind, operation, input/base/context/expected paths, exact hashes, expected diagnostics, RFC clauses, FR/TR/TEST IDs, tokenizer profile, measurement status, and status-qualified measured counts.

Fixture `measuredCounts` fields are not sufficient evidence for a token-efficiency claim unless their `measurementStatus` is `reproduced` and the counts are backed by a pinned benchmark artifact. Conformance fixtures that are not part of a token claim MUST set `measurementStatus` to `not-applicable` and MUST keep `sourceTokens`, `tcsTokens`, and `repairTokens` at zero. `pending-harness` is allowed only before P5 evidence closure and MUST NOT appear in a P5 candidate.

Portable syntax claims MUST be decided from benchmark artifacts that record per-tokenizer counts, vocabulary fingerprints, corpus inputs, candidate outputs, and the fail-open/fail-closed decision. `TOKEN-BENCH-20260710-001` is the current evidence artifact for the repaired keyword versus original sigil comparison.

TCSP fixtures MUST include concrete base snapshots, anchor maps, context, expected output, and rollback expectations.

TXT fixtures MUST include enough byte evidence to prove reconstruction, not only token ordinal examples.

## 17. Security

Implementations MUST reject path traversal, symlink escape, oversized artifacts, unknown structural kinds, untrusted context, stale patch state, unsupported schema versions, malformed sidecars, and unallowlisted executable validation.

Fixtures are data. Loading fixtures MUST NOT execute source generators, analyzers, build scripts, or arbitrary code. Execution is allowed only inside the validation-only reference harness with explicit allowlists, timeouts, and recorded diagnostics.

## 18. Compatibility and Known Limitations

RFC 0.2 supersedes RFC 0.1 for design decisions but does not claim implementation completion. Existing draft fixtures and manifests remain known-incomplete until the P3 fixture repair and validation harness slices convert them to executable evidence.

Deferred features include public RSexp wire representation, semantic profiles beyond first-release C# contracts, VB, macro systems, binary transport, product deployment, and production CI/CD.

## 19. Hostile-reviewed specification decisions

The 2026-09 requirements catch-up closes documented ambiguities through explicit, independently reviewed decisions. These definitions do not claim implementation or executed-test completion. Their exact accepted bytes and scope are identified by the review receipts under `docs/requirements/specification-catch-up/`.

- [D01: compact grammar, whitespace and owner/escape rules](../requirements/specification-catch-up/D01-compact-grammar-decisions.md), accepted by R04.
- [D02: diagnostic mapping/location and exact token-evidence arithmetic](../requirements/specification-catch-up/D02-diagnostics-token-evidence-decisions.md), accepted by R06.
- [D03: closed symbol descriptors, binding evidence and SIG metadata oracle](../requirements/specification-catch-up/D03-symbol-sig-decisions.md), accepted by R08. Its all-initializer SIG retention is a new requirement, not credit for the accepted alpha's narrower behavior.
- [D04: closed TCSP framing, snapshot/anchor/assertion/operation/context and publication semantics](../requirements/specification-catch-up/D04-tcsp-decisions.md), accepted by R13/R14. Its request/adapter contract resolves the earlier ambiguous TCSP grammar; alpha patch execution remains unimplemented.
- [D05: API cancellation, bounded unsigned-package comparison and integration evidence](../requirements/specification-catch-up/D05-api-package-decisions.md), accepted by R09.

Where these decisions explicitly supersede an ambiguous earlier statement, use the exact reviewed decision for new requirements. Preserve prior fixtures/receipts as historical evidence; do not silently reinterpret their version, identity or completion scope.
