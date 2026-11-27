# Functional Requirements (QBrain.AI)

## FR-MCP-TRIAGE-002 FR-MCP-TRIAGE-002

Placeholder requirement backfilled for TODO link FR-MCP-TRIAGE-002.
Scope: layer-1+

## FR-TCS-001 Token-efficient C# collaboration language

TCS/2 must give users and agents a token-efficient language for reading, editing, and validating C# code while preserving deterministic reconstruction paths.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Value is measured as input, output, and repair tokens per compiling, test-passing change.
- [ ] No compact form is accepted without reproduced tokenizer evidence.

## FR-TCS-002 Agent-facing deterministic syntax

TCS/2 must define an agent-facing syntax that avoids ambiguous prefix, slot, or RSexp wire forms and leaves C# expressions verbatim.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] An implementer can parse or reject every public syntax form from the RFC and grammar without inventing behavior.

## FR-TCS-003 Profile-specific fidelity

TCS/2 must define sig, ast, txt, and TCSP profiles with explicit fidelity, context, and reconstruction obligations.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Each profile has a deterministic input, output, context, and rejection contract. (evidence: docs/rfc/TCS2-Draft-RFC-0.2.md; docs/guides/Production-API-and-CLI-Contract.md; TR-TCS-PROFILE-001; TEST-TCS-003/004/005/006; artifacts/PLAN-TCS2-019-slice-181-2026-09-03.md; artifacts/PLAN-TCS2-019-slice-183-2026-09-03.md; artifacts/PLAN-TCS2-019-slice-184-2026-09-04.md)

## FR-TCS-004 Safe atomic patching

TCS/2 must support atomic TCSP patch operations with snapshot-local anchors, stale-base rejection, assertions, and rollback semantics.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Malformed, stale, ambiguous, conflicting, and failed-assertion patches reject without partial mutation.

## FR-TCS-005 Exact reconstruction and binding preservation

TCS/2 must preserve enough context, trivia, using state, aliases, and symbol identity for deterministic structural, binding, and exact-byte reconstruction where requested.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] txt profile reconstructs the original byte stream exactly when sidecars are present.
- [ ] Using elision reconstructs structurally equivalent code with original ordering and binding metadata.

## FR-TCS-006 Conformance corpus and validation

TCS/2 must publish durable fixtures, schemas, grammars, benchmarks, and validation guidance that clean-room implementers can use independently.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Every grammar production has positive coverage and every rejection rule has negative coverage.
- [ ] The public C# baseline includes a pinned, machine-readable project-context contract with normalized compiler, reference, analyzer, generator, analyzer-config, AdditionalText, restore, and SDK inputs.

## FR-TCS-007 Layered documentation for humans, agents, models, and tool authors

TCS/2 must provide layered guides that reference the RFC and fixtures rather than duplicating normative rules.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Independent user, agent, model, and implementer walkthroughs complete without undocumented assumptions.

## FR-TCS-008 First-class idiomatic C# source mode

TCS/2 must accept pure idiomatic C# compilation units as valid documents, without interleaving compact TCS syntax, so source generators, analyzers, and compilers can consume normal C# source directly.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A document is classified as compact TCS, TCSP patch, or pure C# source before parsing; one document cannot mix compact TCS declarations with idiomatic C# declarations.
- [ ] Pure C# source mode preserves source text and Roslyn compilation unit semantics required by source generators and analyzers.
- [ ] Conformance fixtures include source-generator-oriented idiomatic C# inputs that require no TCS header or TCS wrapping.
- [ ] Project-mode evidence obtains parse and compilation inputs from a pinned evaluated project and does not substitute hard-coded isolated-file defaults for analyzer- or generator-visible context.

## FR-TCS-009 Production parser and emitter library

TCS/2 must provide a production-quality .NET library that classifies, parses, emits, canonicalizes, and reconstructs cs, tcs, sig, ast, and txt documents through immutable public contracts.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The library exposes documented immutable API contracts for classification, parse, emit, canonicalize, reconstruct, context, sidecar, result, and diagnostics types.
- [ ] Headerless C# input remains ordinary C# and can round-trip unchanged when unmodified.
- [ ] sig, ast, and txt profile behavior is test-backed, fail-closed, and traceable to RFC 0.2 requirements and fixtures.

## FR-TCS-010 Automation-safe TCS/2 CLI

TCS/2 must provide an automation-safe CLI that uses the production library for classify, validate, emit, canonicalize, and reconstruct operations with stable diagnostics and exit codes.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] CLI commands accept file paths and standard streams where safe, emit diagnostics to stderr, and return documented exit codes. (evidence: src/Tcs2.Tool/Program.cs; docs/guides/Production-API-and-CLI-Contract.md; Tcs2CliSubprocessTests; Tool Debug 329/329)
- [ ] TXT reconstruction commands require explicit document, sidecar, and blob paths and reject ambiguous binary stream usage. (evidence: src/Tcs2.Tool/Program.cs; reconstruction subprocess tests; artifacts/PLAN-TCS2-019-slice-181-2026-09-03.md)
- [ ] The CLI binds only to the production library API and has subprocess integration tests. (evidence: src/Tcs2.Tool/Program.cs; src/Tcs2.Tool/Tcs2.Tool.csproj; tests/Tcs2.Tool.Tests/Tcs2CliSubprocessTests.cs; Tool Debug 329/329)

## FR-TCS-011 Agent codes through MCP over shared host state

TCS/2 MUST let an agent inspect and change workspace documents through MCP tools over a shared in-memory language engine. MCP query is the primary inspection path. Parsing document source as the default inspection method is forbidden when a query tool can answer.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] MCP query tools exist for outline, find-symbol, get-symbol, get-source-span, context capsule, impact, search or grep escape hatch, and status/freshness.
- [ ] An agent can apply a structured edit or TCSP patch through MCP without using raw file I/O as the primary API. An actual publication advances the rest revision even for identical complete content; a verified prepublication no-op retains it, per D06.
- [ ] After a successful MCP mutation, MCP query of the same symbols/spans returns the new rest state without requiring the agent to parse the document text.
- [ ] Grep/search is documented as an escape hatch, not the only symbol API.

## FR-TCS-012 LSP client sees agent mutations live

Attached LSP clients receive agent MCP mutations through version-bound synchronization; matching clients update without separate save/reload, while dirty conflicts preserve buffers and explicitly retain pending committed-rest state under D06.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A committed MCP mutation sends a version-bound workspace/applyEdit or documented equivalent to matching attached clients; conflicting dirty versions preserve their buffers and expose synchronization-pending/conflict state rather than being overwritten.
- [ ] Published LSP diagnostics match engine rest diagnostics for the same verified document/revision; mismatched dirty clients retain pending rest diagnostics separately until explicit version agreement.
- [ ] Human textDocument/didChange without save does not publish the dirty buffer as the analysis rest snapshot.
- [ ] MCP mutations still commit engine rest state when no LSP client is attached.

## FR-TCS-013 At-rest semantic graph for C# and compact TCS

Tcs2.Analysis MUST provide catalog, map, capsules, impact, search, provenance, and freshness for headerless C# source-mode and compact TCS documents at rest. Algorithms are adapted from lurp (read lurp source; MIT attribution; not a git fork; not clean-room; not a lurp NuGet).
Scope: layer-1+
**Acceptance Criteria:**
- [ ] CSharpRoslynStrategy extracts facts from headerless C# rest documents.
- [ ] Tcs2AstStrategy extracts the same fact shape from compact TCS once PLAN-TCS2-019 AST proves those node kinds.
- [ ] Capsules declare omitted tiers and provenance; unknown is a representable result.
- [ ] NOTICE or LICENSE third-party text attributes lurp MIT Copyright 2026 Tarik Džakić.
- [ ] Analysis never applies source edits.
- [ ] Changed rest publications from MCP mutation or didSave extract affected document/context dependencies. didChange, rejected edits, verified prepublication no-op and identical-complete-content publication dispatch no rest extraction, per D06.
- [ ] A query against a stale rest graph reports freshness stale and MUST NOT mix dirty engine text with rest edges silently.

## FR-TCS-014 Continuous coverage and impacted tests on code edits

Changed committed edits trigger the deduplicated covering-test set only when continuous testing is enabled, selection is fresh and nonempty under D06. Every MCP edit result includes honest testFailures/testRunStatus/coverageWarning and negotiated v2 reason/error/revision evidence; uncovered or stale evidence never silently passes.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Coverage map keys are at-rest document spans and/or analysis symbol ids; values are test ids plus provenance.
- [ ] Map is seeded from TestedBy (static) and refreshed from runtime coverage; runtime hits outrank static for the same key.
- [ ] Impacted tests run only for changed publications with enabled continuous testing, exact fresh-base/environment selection and nonempty impacted set; not on didChange, prepublication no-op, identical-complete-content publication or rejected edits.
- [ ] A changed result with fresh known coverage and zero selected covering tests yields testRunStatus=uncovered/noCoveringTests; partial coverage with selected tests retains its warning and follows actual run outcome.
- [ ] Stale/unavailable coverage and revision mismatch cannot report pass; exact D06 revision-first and failure precedence determines staleCoverage or an actually observed matching-revision failure.
- [ ] testFailures is always present on the MCP edit result; an empty array is not pass unless testRunStatus=passed.
- [ ] coverageWarning uses D06 exact changed units and integer floor(100*covered/changed) for known nonempty coverage; below100 warning/100info, unknown null, and rejected/no-change exact null/count/message cases. Neither100 nor empty failures substitutes for passed.
- [ ] testRunStatus=passed requires skip count 0.

## FR-TCS-015 Bidirectional executable parity with C#

TCS/2 shall prove behavioral and compilation parity with C# in both directions: canonical TCS/2 AST to generated C# compiled and executed by the pinned Roslyn toolchain, and pinned Microsoft C# validation tests to Roslyn AST to canonical TCS/2 source compiled through the public TCS/2 toolchain. Compilation success alone is not equivalence.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For every forward-parity case, the product generates C# from a canonical TCS/2 AST, Roslyn compiles the generated C# in an isolated compilation, and the result matches an independently compiled reference case under the case's declared oracle.
- [ ] For every reverse-parity case, a test from the pinned official Microsoft C# validation corpus is parsed into a Roslyn AST, serialized to canonical TCS/2, compiled through the public TCS/2 CLI or SDK, and compared with the independently executed upstream baseline.
- [ ] Every imported Microsoft case has a manifest entry with source identity, Roslyn commit, language and compilation options, references, execution mode, equivalence oracle, and disposition; missing, unknown, or unsupported cases cannot be counted as passing.
- [ ] Equivalence compares all observations applicable to the case, including compile and emit status, normalized diagnostics, semantic and symbol shape, generated sources, normalized metadata and IL, PDB sequence points, process exit code, standard output, standard error, return probes, and exception type and message.
- [ ] Every implementation slice is blocked until its hostile validation independently returns AGREE with zero unexpected failures, omissions, unauthorized skips, or oracle downgrades.

## FR-TCS-016 Separate document kinds from compact and patch profiles

The public model exposes DocumentKind values cs, tcs and tcsp; CompactProfile values sig, ast and txt; and the tcsp protocol profile patch. No API, schema, manifest, guide or diagnostic uses cs or tcsp as a CompactProfile.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The public model exposes DocumentKind values cs, tcs and tcsp; CompactProfile values sig, ast and txt; and the tcsp protocol profile patch. No API, schema, manifest, guide or diagnostic uses cs or tcsp as a CompactProfile.
- [ ] A tcs document has a tcs2 header and exactly one supported compact profile; a tcsp document has a tcsp header and protocol profile patch. Fixtures reject swapped kind/profile domains.
- [ ] Compatibility validation identifies a field that conflates document kind and compact profile as a defect, rather than silently accepting the combined domain as canonical 0.2 output.

## FR-TCS-017 Classify exact post-BOM prefixes before parsing

Classification consumes an optional UTF-8 BOM and matches the exact next-byte prefix "tcs2 " for tcs or "tcsp " for tcsp; every other input selects cs. The prefix contains its first ASCII space; a second space remains part of the compact header and must not cause fallback to cs.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Classification consumes an optional UTF-8 BOM and matches the exact next-byte prefix "tcs2 " for tcs or "tcsp " for tcsp; every other input selects cs. The prefix contains its first ASCII space; a second space remains part of the compact header and must not cause fallback to cs.
- [ ] Classification occurs before kind-specific parsing. Whitespace, comments, case variants, partial prefixes, tabs in place of the space, and compact-looking headerless text do not gain compact classification.
- [ ] Headerless compact-looking input remains cs and is parsed using Roslyn; invalid C# produces C# diagnostics rather than invoking a compact-parser fallback.

## FR-TCS-018 Reject mixed document modes while respecting C# lexical payloads

One document does not interleave compact TCS declarations and idiomatic C# declarations outside declared C# payload boundaries, comments or strings.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] One document does not interleave compact TCS declarations and idiomatic C# declarations outside declared C# payload boundaries, comments or strings.
- [ ] Compact-looking text in C# comments, ordinary strings, verbatim strings and raw strings has no compact declaration meaning and does not trigger a false mixed-mode failure.
- [ ] A compact document that mixes modes is rejected with CLASSIFY-0002; invalid headerless source continues through the cs/Roslyn diagnostic path rather than being reclassified.

## FR-TCS-019 Parse source documents with explicit reference-validation options

Input classified as cs is parsed as an idiomatic C# compilation unit using the selected Roslyn parse options.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Input classified as cs is parsed as an idiomatic C# compilation unit using the selected Roslyn parse options.
- [ ] In the isolated-file reference-validation lane, unless a fixture explicitly overrides them, reference validation actually uses .NET 10 reference assemblies, C# 14 and nullable enabled, and records those effective options with deterministic analyzer configuration. Recording an unused option set is not conforming.
- [ ] A fixture override is explicit in the captured options, so results from differing language, nullable or analyzer configuration cannot be presented as evidence from the default lane.
- [ ] Evaluated-project validation uses the captured project parse options, compilation options, ordered references and analyzer inputs required by FR-TCS-008 and RFC section 15. It must not silently substitute isolated-file defaults or present isolated-file validation as evaluated-project evidence.

## FR-TCS-020 Keep the public compact language distinct from rejected wire syntaxes

Normal public TCS/2 compact syntax is TCS and does not expose default RCL prefix expressions, numeric-slot syntax or public RSexp wire representation.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Normal public TCS/2 compact syntax is TCS and does not expose default RCL prefix expressions, numeric-slot syntax or public RSexp wire representation.
- [ ] C# expressions, statements and declarations embedded through supported compact boundaries or typed escapes retain their C# token content rather than being translated into a new expression language.

## FR-TCS-021 Gate source-to-compact conversion on the declared fidelity profile

A tool offers C# source-to-compact conversion only where validation proves the declared sig, ast or txt fidelity; availability of a syntactic transform alone is insufficient.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A tool offers C# source-to-compact conversion only where validation proves the declared sig, ast or txt fidelity; availability of a syntactic transform alone is insufficient.
- [ ] When compact-to-C# projection is exposed, unsupported or non-Roslyn-parseable output is rejected instead of publishing partial C#.
- [ ] Projection preserves represented API-visible namespace, using, delegate, type-header and member-signature data. Omitted implementation bodies under sig are not represented as recovered implementation behavior.

## FR-TCS-022 Preserve the complete source-side SIG declaration metadata contract

SIG equivalence uses the independent source-side declaration universe and exact retention/omission matrix in D03.6; emitting fewer declarations cannot shrink the oracle's universe.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] SIG equivalence uses the independent source-side declaration universe and exact retention/omission matrix in D03.6; emitting fewer declarations cannot shrink the oracle's universe.
- [ ] Every D03.6 signature/type/attribute/generic/constraint/default/root-context/documentation facet is retained; supported implementation bodies alone may be omitted using the declared stubs.
- [ ] All present field/property/event-field initializers and enum values are retained by the newly accepted D03 decision, not credited from the accepted implementation's omission of ordinary initializers.
- [ ] Multi-declarator fields/events and the bounded partial-constructor pair use only D03.6's explicit normalized records; file-scoped/identifier/modifier/stub/documentation differences are limited to accepted exceptions.
- [ ] SIG does not establish runtime or arbitrary generator equivalence; unsupported top-level statement programs or unrepresentable metadata reject or remain cs only under the explicit source-conversion contract.

## FR-TCS-023 Preserve supported AST structure and fail closed on unsupported conversion

ast output reconstructs a Roslyn-equivalent supported syntax tree using the accepted Slice 184 oracle: symmetric declaration-modifier normalization followed by SyntaxFactory.AreEquivalent(source, projected, topLevel: false), or only its established bounded file-scoped fallback. The fallback compares compilation-unit shells with topLevel:false and the sole file-scoped namespace through the established canonical-whitespace/documentation proof; it does not permit API-only equivalence or arbitrary normalization of bodies, literals or trivia.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] ast output reconstructs a Roslyn-equivalent supported syntax tree using the accepted Slice 184 oracle: symmetric declaration-modifier normalization followed by SyntaxFactory.AreEquivalent(source, projected, topLevel: false), or only its established bounded file-scoped fallback. The fallback compares compilation-unit shells with topLevel:false and the sole file-scoped namespace through the established canonical-whitespace/documentation proof; it does not permit API-only equivalence or arbitrary normalization of bodies, literals or trivia.
- [ ] Unsupported constructs are represented by a valid typed C# escape or retained in cs source mode. They are not silently dropped or represented by a weaker structural approximation.
- [ ] A chosen escape must satisfy its role/kind/position validation; inability to validate the escape prevents successful compact conversion.

## FR-TCS-024 Keep RFC and compact wire versions distinct

RFC/schema version 0.2 does not change compact wire syntax: supported headers remain tcs2 0.1 sig|ast|txt and tcsp 0.1 patch until an explicit P5 wire-version approval.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] RFC/schema version 0.2 does not change compact wire syntax: supported headers remain tcs2 0.1 sig|ast|txt and tcsp 0.1 patch until an explicit P5 wire-version approval.
- [ ] An unsupported or unrecognized header version/profile, malformed compact header, or extra header token following a recognized compact prefix is rejected using CLASSIFY-0001 rather than being accepted as compatible or falling back to cs.
- [ ] Header recognition remains case-sensitive and does not turn a syntactically unrecognized post-BOM prefix into compact input.

## FR-TCS-025 Use decoded Unicode compact identifiers and canonical keyword escaping

Compact identifier terminals contain decoded Unicode text with at most one leading @; raw C# Unicode escape spellings are rejected as compact identifier syntax.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Compact identifier terminals contain decoded Unicode text with at most one leading @; raw C# Unicode escape spellings are rejected as compact identifier syntax.
- [ ] C#-to-compact declaration identifiers, generic parameter identifiers, constraint binders and compact namespace segments use Roslyn Identifier.ValueText.
- [ ] Emission preserves one leading @ for a verbatim source identifier, adds one for a decoded reserved keyword and does not over-escape contextual identifiers such as var.
- [ ] A compact namespace segment that is a reserved keyword requires exactly one leading @. Identifiers inside all verbatim C# payload boundaries, including embedded expressions/bodies as well as typed escapes, remain governed by C# syntax.
- [ ] Identifier starts and continuations accept exactly the Unicode categories enumerated by tcs2.ebnf, including combining and formatting characters in continuation positions; do not substitute ASCII or letter/digit-only rules.

## FR-TCS-026 Preserve ordered declaration and generic-parameter attributes

Declaration-leading attributes precede visibility/modifiers and retain source order on compact types, members, generic parameters and enum members.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Declaration-leading attributes precede visibility/modifiers and retain source order on compact types, members, generic parameters and enum members.
- [ ] Attribute scanning respects C# ordinary/character/raw/verbatim strings and comments; delimiters inside arguments do not terminate the list.
- [ ] Compact generic-parameter attributes are targetless. Explicit targets including return: and param: are rejected there.

## FR-TCS-027 Validate callable parameter lists with C#-aware boundaries

Callable parameter-list scanning respects C# strings, chars, raw strings, verbatim strings and comments in attributes and default expressions.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Callable parameter-list scanning respects C# strings, chars, raw strings, verbatim strings and comments in attributes and default expressions.
- [ ] Embedded compact delimiters do not prematurely close the parameter list.
- [ ] Invalid compact modifier combinations are rejected; acceptance additionally requires a Roslyn-compatible parameter-list probe with no syntax errors.

## FR-TCS-028 Validate compact primary-constructor parameters

Compact type primary-constructor lists use the same C#-aware delimiter rules as callable parameter lists.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Compact type primary-constructor lists use the same C#-aware delimiter rules as callable parameter lists.
- [ ] A primary-constructor list is accepted only when a Roslyn record primary-constructor probe parses it without syntax errors.

## FR-TCS-029 Represent compact namespaces with validated dotted identifiers

A compact namespace uses ns followed by a nonempty dotted identifier and the canonical block form; nested namespace/type levels use two additional spaces per level.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A compact namespace uses ns followed by a nonempty dotted identifier and the canonical block form; nested namespace/type levels use two additional spaces per level.
- [ ] Namespace blocks allow compact usings, nested namespaces, compact types, delegates where admitted by the grammar, typed escapes in valid roles, and comments.
- [ ] Each dotted segment must satisfy compact identifier rules; invalid dotted identifiers reject with a stable grammar diagnostic.
- [ ] Block-scoped namespaces remain compact. AST file-scoped namespaces follow the separately defined declaration-escape contract, while SIG block projection does not claim namespace declaration-kind fidelity.

## FR-TCS-030 Preserve API-visible compact delegate signatures

Compact delegates use one signature line containing optional ordered canonical attributes, visibility/modifiers, delegate keyword, C# return type, name, optional generic parameters, parameter list and optional where clauses.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Compact delegates use one signature line containing optional ordered canonical attributes, visibility/modifiers, delegate keyword, C# return type, name, optional generic parameters, parameter list and optional where clauses.
- [ ] Delegates do not use empty type blocks that discard return type or parameter information.
- [ ] Projection retains the represented API/source-generator-visible return, parameter, generic and constraint data and rejects unsupported or nonparseable output.

## FR-TCS-031 Validate compact operator visibility and arity

Accepted compact operators are public static.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Accepted compact operators are public static.
- [ ] Unary +, -, !, ~, ++, --, true and false have one parameter; binary +, -, *, /, %, &, |, ^, <<, >>, >>>, ==, !=, <, >, <= and >= have two.
- [ ] Implicit and explicit conversions have one parameter; + and - accept either their unary or binary arity.
- [ ] A wrong visibility, missing static modifier, unsupported token or incorrect parameter count is rejected.

## FR-TCS-032 Validate an operator's syntactic containing-type participation

A non-conversion operator has at least one parameter whose syntactic type denotes the nearest containing compact type.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A non-conversion operator has at least one parameter whose syntactic type denotes the nearest containing compact type.
- [ ] A conversion has a source parameter type or target return type denoting that containing type.
- [ ] The name comparison uses the unqualified type name with nullable annotations and generic arguments removed; array and pointer wrappers never satisfy the containing-type rule.
- [ ] This syntactic check is not claimed as full Roslyn binding equivalence.

## FR-TCS-033 Validate compact constructor and destructor declarations

A constructor name exactly matches the nearest containing compact type name excluding generic parameters/arity; constructor parameters reject extension-style this.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A constructor name exactly matches the nearest containing compact type name excluding generic parameters/arity; constructor parameters reject extension-style this.
- [ ] A static constructor has no visibility, parameters or initializer.
- [ ] In non-SIG profiles, static constructors and destructors require bodies. A non-static constructor omits its body only for a Roslyn-parseable partial defining declaration or extern declaration.
- [ ] Destructors have no visibility/modifiers and an empty parameter list.
- [ ] A destructor name, like a constructor name, matches the nearest containing compact type name excluding generic parameters.

## FR-TCS-034 Project signature constructors and destructors as deterministic stubs

In SIG, every compact constructor/destructor omits its body using a semicolon; compact-to-C# projection synthesizes a valid empty body without claiming omitted implementation behavior.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] In SIG, every compact constructor/destructor omits its body using a semicolon; compact-to-C# projection synthesizes a valid empty body without claiming omitted implementation behavior.
- [ ] Outside the partial-pair contract, a representable explicit non-static base(...) or this(...) constructor initializer is preserved canonically.
- [ ] If that initializer cannot fit one compact line without changing token content, source-to-SIG emission fails closed without bytes.

## FR-TCS-035 Collapse and reconstruct the bounded partial-constructor SIG pair

SIG collapses exactly one supported initializer-free partial constructor definition and one block/expression-bodied implementation in the same instance-constructible partial class, struct, record class or record struct.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] SIG collapses exactly one supported initializer-free partial constructor definition and one block/expression-bodied implementation in the same instance-constructible partial class, struct, record class or record struct.
- [ ] Paired signatures have identical canonical names, modifiers, parameter modifiers/types/names and permit only C# instance-constructor accessibility, optional unsafe and partial.
- [ ] The implementation carries no declaration attributes, parameter attributes, defaults or constructor initializer.
- [ ] Projection expands one compact partial constructor to one semicolon definition and exactly one matching empty implementation, removing declaration/parameter attributes and defaults from that synthesized implementation.
- [ ] Unmatched, ambiguous, signature-divergent, initializer-bearing or implementation-metadata-bearing sets, forbidden modifiers and unsupported containing types reject without output bytes.

## FR-TCS-036 Validate property, indexer and event accessor sets

Property and indexer accessor blocks are nonempty, contain only get, set or init, do not repeat an accessor, and never contain both set and init.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Property and indexer accessor blocks are nonempty, contain only get, set or init, do not repeat an accessor, and never contain both set and init.
- [ ] An event accessor block, when present, contains exactly one add and exactly one remove.
- [ ] Invalid accessor membership, duplication or mutually exclusive combinations reject instead of being normalized into a different accepted API.

## FR-TCS-037 Validate indexer parameter restrictions

A compact indexer has at least one parameter.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A compact indexer has at least one parameter.
- [ ] Indexer ref, out and this parameter modifiers are rejected.
- [ ] Indexer in and params parameters are accepted only when the Roslyn-compatible parameter-list probe accepts them.

## FR-TCS-038 Canonical compact byte and layout form

Canonical compact structural bytes obey D01.1: UTF-8 without BOM, LF, grammar ASCII-space separators, two-space relative indentation and no structural tabs or trailing spaces; payload categories and boundaries are explicitly distinguished and retain the selected profile contract.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Canonical compact structural bytes obey D01.1: UTF-8 without BOM, LF, grammar ASCII-space separators, two-space relative indentation and no structural tabs or trailing spaces; payload categories and boundaries are explicitly distinguished and retain the selected profile contract.
- [ ] Canonicalization preserves the selected compact profile and grammar-defined token meaning rather than applying C# source formatting to cs documents.

## FR-TCS-039 Context-specific canonical accessibility and modifier order

Ordered attributes precede accessibility; combined accessibility is emitted as protected internal or private protected; accessibility precedes non-accessibility modifiers.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Ordered attributes precede accessibility; combined accessibility is emitted as protected internal or private protected; accessibility precedes non-accessibility modifiers.
- [ ] The recovered accepted non-accessibility order is file,new,const,static,abstract,sealed,virtual,override,readonly,volatile,async,unsafe,extern,partial,ref,scoped,required. Ordering does not authorize a modifier in an invalid declaration context. Invalid context means explicitly prohibited compact context/modifier pairs, not every C# semantic error.
- [ ] Only modifier tokens are reordered; body/expression-body shape and nonmodifier tokens remain unchanged. Equal or unknown comparison ranks in the AST proof keep stable source order rather than discarding tokens.

## FR-TCS-040 Canonicalization is deterministic and idempotent

For the same valid document, profile and explicit context, repeated canonicalization yields identical bytes; canonicalizing canonical output returns those same bytes.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For the same valid document, profile and explicit context, repeated canonicalization yields identical bytes; canonicalizing canonical output returns those same bytes.
- [ ] Idempotence is not sufficient fidelity evidence: a stable but lossy canonical result cannot pass the selected profile oracle.

## FR-TCS-041 Compact declaration-tree structure and nesting

Compact roots preserve ordered children and admit the declared using, namespace, delegate, type, escape and comment categories. Type kinds include class, struct, record, record class, record struct, interface and enum.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Compact roots preserve ordered children and admit the declared using, namespace, delegate, type, escape and comment categories. Type kinds include class, struct, record, record class, record struct, interface and enum.
- [ ] Namespace/type nesting follows relative two-space indentation, with children nested two additional spaces per containing level as defined by the canonical block convention; mismatched closes and inconsistent structural depth reject rather than reparent nodes.
- [ ] Every ordinary child obeys the explicit D01.2 owner matrix; independent accessor_decl is not a document/namespace/type member, and enum members are legal only in enums. Escapes obey D01.3 separately. Ordered owners are retained; syntax and semantic-compilation claims stay separate.

## FR-TCS-042 Generic declarations, bases and constraints

Type, delegate and method signatures preserve supported generic parameter names, ordered targetless attributes, variance where legal, base-type order and where-clause binders/content.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Type, delegate and method signatures preserve supported generic parameter names, ordered targetless attributes, variance where legal, base-type order and where-clause binders/content.
- [ ] Method grammar includes optional generic_params after member_name and before parameter_list per D01.4; preserve generic method names, ordered parameters and constraints without silently dropping the production.
- [ ] Supported constraints include type constraints, class, class?, struct, notnull, unmanaged, default and new(); invalid combinations or placements cannot earn parse/compilation/binding evidence from a different context.

## FR-TCS-043 Preserve declared compact C# type forms

Return types preserve ref and ref readonly; type forms preserve qualified names, generic arguments, nullable annotations, array ranks, pointer suffixes, tuple element names and declared function-pointer syntax.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Return types preserve ref and ref readonly; type forms preserve qualified names, generic arguments, nullable annotations, array ranks, pointer suffixes, tuple element names and declared function-pointer syntax.
- [ ] Every predefined type listed by the normative grammar is recognized in its legal syntactic context; void is not evidence that it is legal in every type position.
- [ ] The D01.4 complete Roslyn type-fragment/role/boundary contract governs nested generic qualification, alias-qualified types and calling-convention forms; narrow EBNF examples are not an exhaustive rejection list. Invalid, ambiguous or profile-unrepresentable fragments reject; only source conversion may use a declared fidelity-valid enclosing escape or cs retention.

## FR-TCS-044 Compact using directives preserve source context

A compact use directive stores its C# payload without the using keyword or terminal semicolon; namespace imports, static imports, aliases and global forms are Roslyn-validated and retain their declared scope and order.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A compact use directive stores its C# payload without the using keyword or terminal semicolon; namespace imports, static imports, aliases and global forms are Roslyn-validated and retain their declared scope and order.
- [ ] Malformed using payloads or a global form placed in an illegal enclosing context cannot produce successful conforming projected C#.
- [ ] Elided using data must reconstruct from the explicitly selected validated context with the structural or exact-byte fidelity required by the profile, not merely equivalent binding. Missing or mismatched context rejects.

## FR-TCS-045 Compact callable signatures, bodies and interpolation boundaries

Method declarations preserve return-type text, name, generic parameters, parameter text and where clauses, with the declared semicolon, block or expression-body form subject to profile fidelity.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Method declarations preserve return-type text, name, generic parameters, parameter text and where clauses, with the declared semicolon, block or expression-body form subject to profile fidelity.
- [ ] Balanced multiline bodies begin at the declaration's opening brace and end at the owning close; a nested brace or literal delimiter must not end the containing compact type.
- [ ] Malformed interpolated-string holes in accepted body text reject through Roslyn syntax validation rather than being accepted merely because outer braces balance.

## FR-TCS-046 Fields, enum values and member initializers

Fields preserve type/name and optional initializer tokens; const and volatile are field-only, and const requires an initializer.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Fields preserve type/name and optional initializer tokens; const and volatile are field-only, and const requires an initializer.
- [ ] Enum member names, ordered permitted attributes and optional C# value expressions are validated in a synthetic enum and preserved without changing value tokens.
- [ ] Supported property/event initializers preserve their expression tokens under the applicable profile. Property/indexer expression bodies are separate implementation-body productions, not event expression bodies. Source→SIG may omit implementation expression bodies only under its explicit contract; AST and TXT retain their required structural/byte fidelity. Unsupported shapes fail closed or use a valid source-conversion enclosing fallback.

## FR-TCS-047 Explicit interface member qualification

Explicit method/property/event member names retain their qualified interface prefix, including generic interface type arguments when Roslyn-parseable; explicit indexers retain qualified .this.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Explicit method/property/event member names retain their qualified interface prefix, including generic interface type arguments when Roslyn-parseable; explicit indexers retain qualified .this.
- [ ] Explicit interface implementations omit visibility and member modifiers. Invalid qualification or prohibited visibility/modifiers reject rather than being stripped to create a different public member.

## FR-TCS-048 C# lexical boundaries for embedded payloads

Embedded C# expressions remain C# text; compact scanners track bracket/brace/parenthesis balance and C# string/character/comment states rather than translating expressions into prefix/slot syntax.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Embedded C# expressions remain C# text; compact scanners track bracket/brace/parenthesis balance and C# string/character/comment states rather than translating expressions into prefix/slot syntax.
- [ ] Unterminated literals/comments, unbalanced delimiters and trailing unconsumed payload cannot yield a successful shortened capture.

## FR-TCS-049 Byte-bounded typed C# escape framing

A typed escape header declares cs, role, Roslyn kind and decimal UTF-8 byte length, followed by LF and exactly that many payload bytes; framing LF after the payload is not part of its declared length.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A typed escape header declares cs, role, Roslyn kind and decimal UTF-8 byte length, followed by LF and exactly that many payload bytes; framing LF after the payload is not part of its declared length.
- [ ] Truncated, overlong, nondecimal, negative, overflowing or resource-limit-exceeding lengths reject before unbounded allocation or acceptance of a partial payload.
- [ ] Compact parser escape payloads require valid UTF-8; arbitrary non-UTF-8 preservation belongs to TXT reconstruction and cannot be credited as successful compact typed parsing.
- [ ] Markdown fences do not delimit normative typed or patch payloads; delimiter-looking strings within the declared byte count remain payload.

## FR-TCS-050 Typed escape role and declared Roslyn kind validation

Only decl, member, stmt, expr, token and trivia are recognized escape roles. Recognition alone does not authorize placement in a compact production.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Only decl, member, stmt, expr, token and trivia are recognized escape roles. Recognition alone does not authorize placement in a compact production.
- [ ] Payload validation uses the declared syntactic role and exact Roslyn SyntaxKind, consumes the full payload and rejects syntax errors, kind mismatches or trailing extra syntax.
- [ ] An otherwise valid fragment in an invalid role-by-position combination rejects; no raw escape bypass may skip owner or profile validation.

## FR-TCS-051 Compilation-unit extern and global-attribute escapes

AST and SIG source conversion preserve each compilation-unit extern alias as exactly one root decl/ExternAliasDirective escape and each assembly/module attribute list as exactly one root decl/AttributeList escape.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] AST and SIG source conversion preserve each compilation-unit extern alias as exactly one root decl/ExternAliasDirective escape and each assembly/module attribute list as exactly one root decl/AttributeList escape.
- [ ] Canonical root order is extern escapes, compact usings, global-attribute escapes, then declarations; supported root nullable escapes retain their separately specified relative source boundaries.
- [ ] Each special payload reparses as exactly one diagnostic-free compilation-unit node of its declared kind and contains no extra extern, using, attribute, member, directive or disabled-text node.
- [ ] Global AttributeList payloads require an explicit assembly or module target; missing/other targets and nonroot special escapes reject.
- [ ] Ordinary comments/trivia owned by the escaped node remain inside its payload exactly once; the rule does not imply complete comment fidelity for compact usings or EOF-owned trivia.

## FR-TCS-052 AST file-scoped namespace and record-body preservation

A valid top-level file-scoped namespace is emitted as exactly one root decl/FileScopedNamespaceDeclaration escape in AST; block-scoped namespaces remain compact.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A valid top-level file-scoped namespace is emitted as exactly one root decl/FileScopedNamespaceDeclaration escape in AST; block-scoped namespaces remain compact.
- [ ] Root usings and root nullable escapes remain outside the file-scoped payload in their source order; separately emitted nullable trivia is removed from the payload, while namespace usings/members and ordinary owned comments remain inside.
- [ ] SIG must project file-scoped namespaces as compact block namespaces and must not claim namespace-declaration-kind fidelity from that conversion.
- [ ] AST retains record semicolon versus brace body shape, using a typed declaration/member escape when the compact type-block form cannot represent a semicolon body.

## FR-TCS-053 Bounded AST file-scoped documentation preservation

Within the file-scoped AST escape exception, supported documentation is diagnostic-free /// structured trivia containing XML elements/text/entities, empty elements, ordinary double-quoted cref/name attributes, and double-quoted langword attributes on unprefixed see empty elements.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Within the file-scoped AST escape exception, supported documentation is diagnostic-free /// structured trivia containing XML elements/text/entities, empty elements, ordinary double-quoted cref/name attributes, and double-quoted langword attributes on unprefixed see empty elements.
- [ ] Preserve zero-or-one ASCII space before empty-element slash-greater tokens and independently on each side of supported attribute equals tokens.
- [ ] All emitted end-of-line trivia and structured-documentation newline tokens use LF, regardless of source line endings; the normalized payload reparses as exactly one error-free file-scoped namespace.
- [ ] Block documentation, malformed/diagnostic-bearing XML, XML comments, CDATA, processing instructions, prefixed names and unsupported attributes reject this conversion with EMIT-0001 and no bytes.
- [ ] Tabs, multiple spaces or line breaks in the preserved slash/equals trivia, skipped tokens and any remaining unsupported structural difference reject with EMIT-0001 and no bytes.

## FR-TCS-054 Bounded AST file-scoped block-comment proof

An ordinary one-line block comment is supported by this exception only in token SP comment SP token shape and as the sole non-whitespace trivia between that token pair.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] An ordinary one-line block comment is supported by this exception only in token SP comment SP token shape and as the sole non-whitespace trivia between that token pair.
- [ ] Before removing a comment from proof views, compare its exact text, owner-token kind, next-token kind, owner trailing trivia and next-token leading trivia.
- [ ] For a retained source one-line single-statement block, also compare terminal-token and closing-brace kinds and trivia.
- [ ] Only comments proven equal are removed from both proof views; unsupported or unequal comments must not disappear during normalization.

## FR-TCS-055 Dual full-tree and exact-token AST normalization proof

For the bounded file-scoped fallback, source and candidate proof views are formed only after separately emitted root nullable trivia is removed and supported documentation attribute/slash token states are restored exactly.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For the bounded file-scoped fallback, source and candidate proof views are formed only after separately emitted root nullable trivia is removed and supported documentation attribute/slash token states are restored exactly.
- [ ] The proof pipeline order is: prove exact block-comment equality; remove only those proven comments from both proof views; apply NormalizeWhitespace with LF symmetrically; canonicalize end-of-line/documentation-newline tokens to LF; remove only WhitespaceTrivia and EndOfLineTrivia; then require both equality checks. Unproven comments are never removed.
- [ ] Both ordinal ToFullString equality and SyntaxFactory.AreEquivalent(topLevel:false) must pass; either failure rejects rather than one oracle substituting for the other.
- [ ] Comment text, directives, disabled text, XML text, literals, identifiers and every other semantic token remain exact; only the declared canonical layout reflow is permitted.
- [ ] This exception is limited to C#-to-AST file-scoped declaration escapes and does not weaken generic typed-escape normalization or SIG fidelity.

## FR-TCS-056 Ordered root nullable-context transitions

In AST/SIG source conversion every supported compilation-unit nullable directive before a root using, top-level member or EOF is emitted as a root trivia/NullableDirectiveTrivia escape in relative source order.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] In AST/SIG source conversion every supported compilation-unit nullable directive before a root using, top-level member or EOF is emitted as a root trivia/NullableDirectiveTrivia escape in relative source order.
- [ ] Payloads use canonical single-line Roslyn directive text with UTF-8/LF framing and preserve enable/disable/restore plus optional annotations/warnings targets.
- [ ] Projection restores the same transition order and canonical re-emission reproduces identical compact escapes.
- [ ] SIG rejects nullable directives outside supported compilation-unit boundaries; nonnullable implementation-body directives may be omitted only with those omitted bodies.

## FR-TCS-057 Nearest-method AST warning-pragma preservation

Only active syntax-valid pragma warning disable/restore inside a block-bodied method whose nearest owning member is that MethodDeclaration is supported by this source-mapping rule.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Only active syntax-valid pragma warning disable/restore inside a block-bodied method whose nearest owning member is that MethodDeclaration is supported by this source-mapping rule.
- [ ] When no enclosing declaration requires a broader AST escape, preserve the entire nearest method as exactly one member/MethodDeclaration escape while representable containing namespaces/types stay compact.
- [ ] A required file-scoped namespace escape subsumes descendant method escapes; root nullable escapes remain separate and unique.
- [ ] Projection and canonical re-emission retain exactly one copy of every supported warning directive and ordinary comment in original relative order; disabled text and unsupported directives reject.

## FR-TCS-058 Supported SIG public documentation trivia

SIG preserves supported single-line and multiline Roslyn documentation trivia as byte-bounded trivia escapes before its owning declaration or enum member, restoring that ownership in projection while omitting implementation bodies.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] SIG preserves supported single-line and multiline Roslyn documentation trivia as byte-bounded trivia escapes before its owning declaration or enum member, restoring that ownership in projection while omitting implementation bodies.
- [ ] The typed trivia payload must be fully consumed as exactly one non-whitespace/non-EOL documentation trivia node; trailing comments/code or additional nodes reject with TCS2-ESCAPE-0001.
- [ ] This bounded witness does not prove preservation of every XML/trivia form or arbitrary generator observation; unsupported required metadata needs a separately validated representation or conversion rejection.

## FR-TCS-059 Reconstruct every original TXT source byte

TXT reconstruction with sufficient explicitly bound document, sidecar and blob data returns the complete original byte sequence, including undecodable/non-UTF-8 bytes; token-text equality or UTF-8 re-encoding is not byte-exact evidence.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] TXT reconstruction with sufficient explicitly bound document, sidecar and blob data returns the complete original byte sequence, including undecodable/non-UTF-8 bytes; token-text equality or UTF-8 re-encoding is not byte-exact evidence.
- [ ] Missing or insufficient sidecar coverage rejects without successful partial reconstruction. Arbitrary-byte reconstruction is a normative future capability, not implied by the current alpha document-equals-blob implementation.

## FR-TCS-060 Record and validate TXT source metadata

TXT sidecars record schemaVersion 0.2, original SHA-256 hash, byte length, media type, line-ending summary, optional declared encoding and BOM state when known. RFC-required line-ending data remains required for conformance despite its optional JSON-schema property.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] TXT sidecars record schemaVersion 0.2, original SHA-256 hash, byte length, media type, line-ending summary, optional declared encoding and BOM state when known. RFC-required line-ending data remains required for conformance despite its optional JSON-schema property.
- [ ] Metadata matches actual original bytes; hash and byte length cannot refer to a different document/blob. A noncanonical or incorrect hash is not accepted merely because its spelling matches a regex.

## FR-TCS-061 Validate complete TXT segment and token evidence

Segment offsets/lengths are nonnegative integers within the declared source; their ranges do not overlap and provide full required byte coverage. Every referenced token ordinal resolves to the corresponding declared token entry; segment kind belongs to the closed schema enum.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Segment offsets/lengths are nonnegative integers within the declared source; their ranges do not overlap and provide full required byte coverage. Every referenced token ordinal resolves to the corresponding declared token entry; segment kind belongs to the closed schema enum.
- [ ] Where byte payloads are supplied, decoded segment/trivia bytes must agree with the exact named source slices. Contradictory text/byte evidence cannot override source identity or coverage checks.
- [ ] Schema-required object/array/types and closed-object restrictions are enforced independently of semantic coverage checks; optional segments do not waive sufficient reconstruction evidence.

## FR-TCS-062 Generate UTF-8 TXT sidecars with provable linear offset work

For decodable UTF-8 input, deriving all segment byte offsets and lengths uses O(n+s) work for decoded UTF-16 length n and segment count s; implementations do not repeatedly encode source prefixes.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For decodable UTF-8 input, deriving all segment byte offsets and lengths uses O(n+s) work for decoded UTF-16 length n and segment count s; implementations do not repeatedly encode source prefixes.
- [ ] Sidecar generation requiring parsed UTF-8 C# rejects invalid UTF-8 with TXT-0002; this generation boundary does not remove the separate arbitrary-byte reconstruction requirement.
- [ ] Range derivation is correct at UTF-16/UTF-8 boundaries and the emitted sidecar still passes exact reconstruction and metadata validation.

## FR-TCS-063 Bind explicit TXT reconstruction artifacts and failure diagnostics

Reconstruction requires explicit document, sidecar and blob bindings; missing inputs use TXT-0001. Ambiguous binary-stream reconstruction is not an accepted substitute.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Reconstruction requires explicit document, sidecar and blob bindings; missing inputs use TXT-0001. Ambiguous binary-stream reconstruction is not an accepted substitute.
- [ ] Unreadable reconstruction artifacts and unwritable requested output use TXT-0003; malformed sidecar JSON or UTF-8 and structural inconsistency use TXT-0004; source/blob identity mismatch uses TXT-0005.
- [ ] The alpha identity reconstruction path validates the named document against the blob, all metadata and full segment/token evidence before returning validated document bytes; it must not claim transformed compact reconstruction support.

## FR-TCS-064 Apply bounded TXT I/O and explicit output routing

Configured byte and diagnostic limits, cancellation and duration apply to sidecar generation and reconstruction; limits are checked before artifact reads/allocations as specified by the public limit contract.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Configured byte and diagnostic limits, cancellation and duration apply to sidecar generation and reconstruction; limits are checked before artifact reads/allocations as specified by the public limit contract.
- [ ] CLI reconstruction writes bytes to stdout only when --output is absent, otherwise to the explicit path; diagnostics stay on stderr and do not contaminate binary bytes.

## FR-TCS-065 Preserve every permanent diagnostic registry entry

Diagnostic CLASSIFY-0001 retains case-sensitive code, severity error, phase classify and template meaning "Unsupported or unrecognized TCS/2 header version or profile.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Diagnostic CLASSIFY-0001 retains case-sensitive code, severity error, phase classify and template meaning "Unsupported or unrecognized TCS/2 header version or profile.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CLASSIFY-0002 retains case-sensitive code, severity error, phase classify and template meaning "Compact TCS documents must not mix compact declarations with idiomatic C# declarations.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CSRC-0001 retains case-sensitive code, severity Roslyn-mapped, phase parse and template meaning "{Roslyn diagnostic message}". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes. Roslyn-mapped means the explicit D02.1 mapping: Error→error, Warning→warning, Info/Hidden→info; accepted implementation currently differs for non-errors and is not credited as conforming.
- [ ] Diagnostic CSRC-0002 retains case-sensitive code, severity error, phase parse or emit and template meaning "C# source mode input must be valid UTF-8 for {operation}.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic GRAMMAR-0001 retains case-sensitive code, severity error, phase parse and template meaning "Compact TCS parse failure.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic TCS2-ESCAPE-0001 retains case-sensitive code, severity error, phase validation and template meaning "Typed C# {kind} escape payload must contain {expected}; got {actual}.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic EMIT-0001 retains case-sensitive code, severity error, phase emit and template meaning "Compact TCS emit failure.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic UNSUPPORTED-0001 retains case-sensitive code, severity error, phase calling operation and template meaning "Document kind {kind} is not implemented for {operation}.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic COMPAT-0001 retains case-sensitive code, severity error, phase validate and template meaning "Artifact schema version is unsupported.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CANON-0001 retains case-sensitive code, severity error, phase canonicalize and template meaning "Canonical text violation.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CONTEXT-0001 retains case-sensitive code, severity error, phase context and template meaning "Invalid or stale context reference.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic SYMBOL-0001 retains case-sensitive code, severity error, phase context and template meaning "Symbol descriptor or binding mismatch.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic ALIAS-0001 retains case-sensitive code, severity error, phase measure and template meaning "Alias rejected by tokenizer profile policy.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic PATCH-0001 retains case-sensitive code, severity error, phase patch and template meaning "TCSP base hash is stale.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic PATCH-0002 retains case-sensitive code, severity error, phase patch and template meaning "TCSP operation is malformed or unknown.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic PATCH-0003 retains case-sensitive code, severity error, phase patch and template meaning "TCSP assertion failed before mutation.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic PATCH-0004 retains case-sensitive code, severity error, phase patch and template meaning "TCSP operation is ambiguous or conflicts with another operation.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic TXT-0001 retains case-sensitive code, severity error, phase reconstruct and template meaning "TXT reconstruction requires explicit document, sidecar, and blob data.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic TXT-0002 retains case-sensitive code, severity error, phase txt-sidecar and template meaning "TXT sidecar generation requires valid UTF-8 C# source bytes.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic TXT-0003 retains case-sensitive code, severity error, phase reconstruct and template meaning "TXT reconstruction artifact is missing or unreadable.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic TXT-0004 retains case-sensitive code, severity error, phase reconstruct and template meaning "TXT sidecar is malformed or inconsistent with its declared structure.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic TXT-0005 retains case-sensitive code, severity error, phase reconstruct and template meaning "TXT source blob does not match the compact document or sidecar metadata.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic LIMIT-0001 retains case-sensitive code, severity error, phase calling operation and template meaning "Input or reconstruction artifact exceeds the configured byte limit.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic LIMIT-0002 retains case-sensitive code, severity error, phase parse or emit and template meaning "Typed C# escape payload exceeds the configured byte limit.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic LIMIT-0003 retains case-sensitive code, severity error, phase parse or reconstruct and template meaning "Compact structure exceeds the configured structural-depth limit.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic LIMIT-0004 retains case-sensitive code, severity error, phase calling operation or usage and template meaning "Resource-limit configuration is invalid or unsupported.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic LIMIT-0005 retains case-sensitive code, severity error, phase operation and template meaning "Operation was canceled or exceeded the configured duration.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CLI-0001 retains case-sensitive code, severity error, phase usage and template meaning "Unknown command.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CLI-0002 retains case-sensitive code, severity error, phase usage and template meaning "Unknown option.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CLI-0003 retains case-sensitive code, severity error, phase usage and template meaning "Only one input path is allowed.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CLI-0004 retains case-sensitive code, severity error, phase usage and template meaning "Option requires a value.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic CLI-0005 retains case-sensitive code, severity error, phase usage and template meaning "Unknown compact profile.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic IO-0001 retains case-sensitive code, severity error, phase io and template meaning "I/O failure.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic INTERNAL-0001 retains case-sensitive code, severity error, phase internal and template meaning "Unexpected internal failure.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic FIXTURE-0001 retains case-sensitive code, severity error, phase validate and template meaning "Invalid fixture manifest or artifact reference.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic MEASURE-0001 retains case-sensitive code, severity error, phase measure and template meaning "Missing or unreproducible token measurement.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.
- [ ] Diagnostic SECURITY-0001 retains case-sensitive code, severity error, phase security and template meaning "Security policy rejection.". Substitute only declared placeholders with operation-specific data; do not add/remove prefixes.

## FR-TCS-066 Produce and consume the versioned diagnostic envelope

Structured JSON has exactly schemaVersion 0.2 and a diagnostics array at its closed root. Every diagnostic has code, severity, phase, message, expected and actual; closed diagnostic objects reject undeclared properties.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Structured JSON has exactly schemaVersion 0.2 and a diagnostics array at its closed root. Every diagnostic has code, severity, phase, message, expected and actual; closed diagnostic objects reject undeclared properties.
- [ ] Codes, severity and phase use the exact closed schema enums. Expected and actual are required but may contain any JSON value, including null. Producer code/severity/phase semantics also obey the registry, not just the enum membership.
- [ ] Consumers reject unsupported schema versions and do not silently reinterpret unknown codes. Any change to a permanent code's meaning, severity mapping, phase class or required fields requires a new code or incompatible schema version.

## FR-TCS-067 Provide exactly one correctly based diagnostic location

Each diagnostic contains exactly one of source or anchor. Source-less producers use anchor 0; both or neither are invalid.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Each diagnostic contains exactly one of source or anchor. Source-less producers use anchor 0; both or neither are invalid.
- [ ] Source is a closed object with integer line and column at least one and byte offset/length at least zero. Byte coordinates refer to original input bytes, not UTF-16 character counts. D02.4 defines physical (not #line-mapped) UTF-16 columns, initial-BOM byte adjustment, the pinned physical newline index, exact byte boundaries, in-range spans and consistent coordinate pairs; use anchor 0 when no valid source location exists.
- [ ] Anchors are canonical lowercase base36 with 0 as the only zero-leading form; empty, uppercase, signed and leading-zero anchors reject.

## FR-TCS-068 Keep diagnostic meaning consistent across operation surfaces

Guides, schemas, fixtures, troubleshooting and public API/CLI results use the same registry code for the same condition. Existing contradictory coverage-table examples do not redefine the normative registry.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Guides, schemas, fixtures, troubleshooting and public API/CLI results use the same registry code for the same condition. Existing contradictory coverage-table examples do not redefine the normative registry.
- [ ] CLI diagnostics are emitted on stderr using camel-case enum JSON values and the versioned envelope when JSON is requested; successful data/binary stdout is not contaminated. Exits are 0 success,2 usage,3 I/O,4 validation/conformance,70 unexpected internal failure.

## FR-TCS-069 Pin token-counting inputs and preserve experiment identity

A portable token measurement identifies exact tokenizer implementation/package versions and vocabulary fingerprints for both o200k_base and cl100k_base, plus source/candidate bytes, corpus/scenario membership and counts.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A portable token measurement identifies exact tokenizer implementation/package versions and vocabulary fingerprints for both o200k_base and cl100k_base, plus source/candidate bytes, corpus/scenario membership and counts.
- [ ] Historical pinned measurements remain historical evidence; changing the current Roslyn/toolchain or tokenizer does not silently rewrite old receipts. Pure cs no-op is not compression evidence.

## FR-TCS-070 Apply exact portable compact candidate selection gates

Compare exactly keyword-v0 and sigil-v0 using D02.2: conformance, each fixture/tokenizer nonnegative savings, strict aggregate savings under both tokenizers and complete pinned inputs are independent eligibility gates.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Compare exactly keyword-v0 and sigil-v0 using D02.2: conformance, each fixture/tokenizer nonnegative savings, strict aggregate savings under both tokenizers and complete pinned inputs are independent eligibility gates.
- [ ] Choose candidates by exact worst corpus/tokenizer ratio and the inclusive 0.001 absolute ratio tie rule in D02.2; neither qualifies means experimental and no portable claim.
- [ ] Zero denominators, all-zero corpora and integer overflow follow D02.2; corpus membership is fixed before results and ratio operands are retained. All source/candidate counts must be nonnegative integers before any eligibility or ratio calculation.

## FR-TCS-071 Qualify aliases by measured tokenizer profile rather than spelling length

An alias claimed portable has reproduced strictly positive measured benefit for every declared portable fixture under both o200k_base and cl100k_base; character-count reduction or aggregate benefit alone does not qualify.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] An alias claimed portable has reproduced strictly positive measured benefit for every declared portable fixture under both o200k_base and cl100k_base; character-count reduction or aggregate benefit alone does not qualify.
- [ ] Model-specific aliases require explicit model:<id> selection and cannot be labelled portable. Context alias records contain name, expansion, profile and integer tokenDelta under the closed schema; unsupported profile spelling rejects. Model-specific aliases never change portable canonical output.
- [ ] Unreproduced alias counts remain provisional; the stored tokenDelta alone is not independent proof of the selected profile policy.

## FR-TCS-072 Distinguish fixture measurement status from executable conformance

Non-token-claim fixtures use measurementStatus not-applicable and zero sourceTokens/tcsTokens/repairTokens. A token claim requires reproduced status backed by pinned benchmark evidence; pending-harness is forbidden in a P5 candidate.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Non-token-claim fixtures use measurementStatus not-applicable and zero sourceTokens/tcsTokens/repairTokens. A token claim requires reproduced status backed by pinned benchmark evidence; pending-harness is forbidden in a P5 candidate.
- [ ] A portable evidence artifact records both tokenizer counts/fingerprints, exact corpus inputs/candidate outputs and the fail-open/fail-closed decision. TCSP/TXT fixture evidence obligations remain separate from token counts.

## FR-TCS-073 Retain complete model-repair experiment evidence and fair accounting

Repair claims retain the predeclared task set, model snapshot, exact prompts/tools/configuration, actual retained raw request/response transcript content plus stable request/transcript identities, retries/stopping rules, compiler/test outcomes and generator-visible equivalence when applicable, under D02.3.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Repair claims retain the predeclared task set, model snapshot, exact prompts/tools/configuration, actual retained raw request/response transcript content plus stable request/transcript identities, retries/stopping rules, compiler/test outcomes and generator-visible equivalence when applicable, under D02.3.
- [ ] Input/output/repair counts follow D02.3: request-scoped input and output count once per actual request, retries count as new attempts, repairTokens is a labelled subset rather than additive third cost, and provider billing metrics remain separately named.
- [ ] Tokens per successful change includes all predeclared comparison-set attempt costs; success requires compiling and all required tests/oracles passed without skipped/unknown/infrastructure failure masquerading as pass. Zero successes is undefined, and baseline/treatment membership remains matched.

## FR-TCS-074 Expose the documented library and public contract types

The production package is SharpNinja.Tcs2.Core with Tcs2.Core assembly and the documented engine, document-kind/profile, document/classification/options/limits/result/reconstruction, diagnostic/location and syntax/type/member contracts.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The production package is SharpNinja.Tcs2.Core with Tcs2.Core assembly and the documented engine, document-kind/profile, document/classification/options/limits/result/reconstruction, diagnostic/location and syntax/type/member contracts.
- [ ] Public API source compatibility is judged from external consumer compilation and the documented API snapshot at accepted baseline a67ee2a, not successful compilation of internal callers alone; no unstated binary-compatibility guarantee is inferred.

## FR-TCS-075 Provide asynchronous cancellation-aware engine operations and structured expected failures

ClassifyAsync,ParseAsync,EmitAsync,CanonicalizeAsync,ToCSharpAsync,ReconstructAsync and the separately documented GenerateTxtSidecarAsync operation honor their asynchronous cancellation contracts. Expected API cancellation may signal a canceled awaitable/OperationCanceledException under D05.1, distinct from structured malformed-input results and CLI cancellation translation.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] ClassifyAsync,ParseAsync,EmitAsync,CanonicalizeAsync,ToCSharpAsync,ReconstructAsync and the separately documented GenerateTxtSidecarAsync operation honor their asynchronous cancellation contracts. Expected API cancellation may signal a canceled awaitable/OperationCanceledException under D05.1, distinct from structured malformed-input results and CLI cancellation translation.
- [ ] Expected malformed/unsupported input returns structured TcsDiagnostic values; unexpected runtime failures may throw and map to CLI internal failure exit70 without being reported as normal successful output.

## FR-TCS-076 Define independently configurable resource-limit defaults and domains

Defaults are document/artifact64MiB,typed escape16MiB,structural depth512,diagnostics1000,duration30s; structural depth counts a top-level namespace/type as1 and increments for nested namespace/type.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Defaults are document/artifact64MiB,typed escape16MiB,structural depth512,diagnostics1000,duration30s; structural depth counts a top-level namespace/type as1 and increments for nested namespace/type.
- [ ] Every configured limit is positive and duration is supported by CancellationTokenSource.CancelAfter. Callers may independently raise/lower valid limits; invalid configurations reject with LIMIT-0004.

## FR-TCS-077 Reject oversized inputs before expensive decoding or structural work

Classification and parsing reject oversized total documents before decoding with LIMIT-0001. Compact parsing, not classification-only, rejects oversized escape payloads before payload decoding/Roslyn validation with LIMIT-0002.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Classification and parsing reject oversized total documents before decoding with LIMIT-0001. Compact parsing, not classification-only, rejects oversized escape payloads before payload decoding/Roslyn validation with LIMIT-0002.
- [ ] Excess namespace/type structural depth rejects before recursive descent into the forbidden level with LIMIT-0003.

## FR-TCS-078 Bound diagnostics, operation duration and caller cancellation across every stage

Classifier/parser/emitter/canonicalizer/projector/sidecar/reconstruction operations cap diagnostic output and observe both caller cancellation and the configured duration. Apply operation-specific diagnostic-cap paths and expected API cancellation signaling per D05.1; classification is not implicitly parsing.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Classifier/parser/emitter/canonicalizer/projector/sidecar/reconstruction operations cap diagnostic output and observe both caller cancellation and the configured duration. Apply operation-specific diagnostic-cap paths and expected API cancellation signaling per D05.1; classification is not implicitly parsing.
- [ ] CLI uses one linked operation token through bounded file/stdin input, engine work, diagnostic output and result output; cancellation/duration maps to LIMIT-0005 and exit4.

## FR-TCS-079 Preserve limit-option overload and reconstruction compatibility

Tcs2EmitOptions.Limits applies to emit,canonicalize,C# projection and TXT sidecar generation, including oversized source and result documents. GenerateTxtSidecarAsync(document,cancellationToken) remains source-compatible alongside the options overload.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Tcs2EmitOptions.Limits applies to emit,canonicalize,C# projection and TXT sidecar generation, including oversized source and result documents. GenerateTxtSidecarAsync(document,cancellationToken) remains source-compatible alongside the options overload.
- [ ] Tcs2ReconstructionRequest.Limits bounds each document,sidecar and blob before allocation/read; null request limits select the defaults and I/O is cancellation-aware.

## FR-TCS-080 Expose the complete documented CLI command grammar

SharpNinja.Tcs2.Tool exposes command tcs2 with classify,validate,emit,canonicalize,to-cs,txt-sidecar and reconstruct. Single-source commands accept the documented optional file or '-' stdin form and --json; emit supports --profile sig|ast|txt.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] SharpNinja.Tcs2.Tool exposes command tcs2 with classify,validate,emit,canonicalize,to-cs,txt-sidecar and reconstruct. Single-source commands accept the documented optional file or '-' stdin form and --json; emit supports --profile sig|ast|txt.
- [ ] Reconstruct requires explicit --document,--sidecar,--blob and supports optional --output; it does not infer binary artifact bindings from ambiguous positional/stdin data.

## FR-TCS-081 Apply the common CLI option and result contract to every command

Every public command supports --max-input-bytes,--max-typed-escape-bytes,--max-structural-depth,--max-diagnostics and --timeout-ms with positive integer values; omission selects defaults.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Every public command supports --max-input-bytes,--max-typed-escape-bytes,--max-structural-depth,--max-diagnostics and --timeout-ms with positive integer values; omission selects defaults.
- [ ] CLI output/diagnostic routing, structured envelope and exit status follow FR-TCS-068 without contaminating data/binary output; options do not silently change document kind/profile or allow implicit C# formatting.

## FR-TCS-082 Produce reproducible versioned alpha packages and integration evidence

Local Core and Tool packages are reproducibly versioned alpha artifacts built with locked dependencies and recorded source revision/package/SDK/runtime/Roslyn/analyzer/input/profile/limit identities, not implied production publication. Reproducibility uses exact D05.2 canonical archive-entry equality with only specified container metadata exclusions and retained original artifact hashes, not an unspecified deterministic boundary.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Local Core and Tool packages are reproducibly versioned alpha artifacts built with locked dependencies and recorded source revision/package/SDK/runtime/Roslyn/analyzer/input/profile/limit identities, not implied production publication. Reproducibility uses exact D05.2 canonical archive-entry equality with only specified container metadata exclusions and retained original artifact hashes, not an unspecified deterministic boundary.
- [ ] Package changes require local packing, isolated tool installation and smoke validation of every public command; supported API and CLI integration paths document exact outputs/diagnostics and limitations. Per-run receipts retain actual canonical output bytes, structured diagnostics and all applicable context/sidecar/blob/replay hashes with explicit inapplicability reasons under D05.3.

## FR-TCS-083 Validate TCS/2 Context schema obligations

For TCS/2 Context, enforce the complete accepted schema rule set at / and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at / and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/documentKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/compactProfile and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/protocolProfile and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/sourceHash and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/canonicalization and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/entries and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/source and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/symbols and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/usings and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /properties/aliases and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /$defs/contextEntry and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /$defs/sourceDescriptor and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /$defs/symbol and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /$defs/symbolDescriptor and the 16 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /$defs/using and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Context, enforce the complete accepted schema rule set at /$defs/alias and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 53c92b3fe30f1b1f1a4e2978cfccd54d6f159594; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-084 Validate TCS/2 C# AST Migration Inventory schema obligations

For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/inventoryId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/status and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/baseline and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/projectContext and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/profile and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/policy and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/totals and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/documents and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /properties/limitations and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /$defs/path and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /$defs/hash and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /$defs/diagnostic and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /$defs/fallback and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# AST Migration Inventory, enforce the complete accepted schema rule set at /$defs/document and the 60 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 3fb40ebc0cf71d8d6c7ff7d38b88b9a8dd93bd72; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-085 Validate TCS/2 Hermetic C# Generator Replay Receipt schema obligations

For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at / and the 16 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at / and the 16 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/fixtureId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/status and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/runCount and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/timeoutMs and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/sdk and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/inputs and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/components and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/expected and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/observed and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/failure and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/relativePath and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/stringMap and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/nonEmptyStringMap and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/fileInput and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/sdkContract and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/inputs and the 10 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/componentContract and the 8 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/parseOptions and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/compilationOptions and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/assemblyIdentity and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/referenceObservation and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/scopedOptions and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/analyzerConfigObservation and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/componentObservation and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/generatedSource and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/diagnostic and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/expected and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/sourceRoundTrip and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/runReceipt and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/observedBase and the 24 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/evaluatedObserved and the 19 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Hermetic C# Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/failure and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 39990283d8f3cc98eeef7dd85435f3d600b8b765; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-086 Validate TCS/2 C# Migrated Output Token Report schema obligations

For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/reportId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/status and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/baseline and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/projectContext and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/migrationInventory and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/profile and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/tokenizerPolicy and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/totals and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/documents and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/claim and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /properties/limitations and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/hash and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/relativePath and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/baseline and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/projectContext and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/migrationInventory and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/tokenizerPolicy and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/o200kTokenizer and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/cl100kTokenizer and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/totals and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/tokenizerTotals and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/tokenCounts and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/measuredDocument and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 C# Migrated Output Token Report, enforce the complete accepted schema rule set at /$defs/claim and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d87558aa3f500fcbf75392f2436288b2d64e80ca; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-087 Validate TCS/2 pinned C# project context schema obligations

For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at / and the 21 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at / and the 21 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/contextId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/status and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/baseline and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/evaluation and the 27 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/inputs and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/normalization and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/observed and the 21 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/requirements and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /properties/limitations and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/relativePath and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/hash and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/hashedPath and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/normalizedHashedPath and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/analyzerConfigPath and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/additionalTextPath and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/parseOptions and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/compilationOptions and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/sourceDocument and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/projectReference and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/metadataReference and the 10 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/analyzer and the 8 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/analyzerDependency and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/generator and the 8 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/workspaceDiagnostic and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 pinned C# project context, enforce the complete accepted schema rule set at /$defs/limitation and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 0e8fc0a042c71d5f95e33b662b5de0a20583cfae; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-088 Validate TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt schema obligations

For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at / and the 28 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at / and the 28 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/replayId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/status and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/runCount and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/timeoutMs and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/platform and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/baseline and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/policy and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/expected and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/inputs and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/observed and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/failure and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/limitations and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /properties/requirements and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/relativePath and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/fileRef and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/platform and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/baseline and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/policy and the 11 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/expected and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/inputs and the 13 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/binaryDescriptor and the 10 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/lazyUnresolvedReferenceDescriptor and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/analyzerDescriptor and the 12 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/generatorDescriptor and the 12 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/configDescriptor and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/observed and the 22 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/trustedPlatformBindings and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/trustedPlatformBinding and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/executionEvidence and the 10 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/sourceState and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/diagnostic and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/location and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/analyzerResult and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/generatorResult and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/generatedSource and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/runReceipt and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt, enforce the complete accepted schema rule set at /$defs/failure and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 76c1b4f44e3dee00dc5cee7fcc0cb60807c9fe29; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-089 Validate TCS/2 Fixture Manifest schema obligations

For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /properties/version and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /properties/coverageStatus and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /properties/notes and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /properties/fixtures and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/relativePath and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/fixture and the 29 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/paths and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/expected and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/diagnosticExpectation and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/measuredCounts and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/sourceGenerator and the 12 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Fixture Manifest, enforce the complete accepted schema rule set at /$defs/generatorReplay and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 4c563d9490cfa7425ae416110b01d3cc8ed85a5e; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-090 Validate TCS/2 Roslyn case-discovery inventory schema obligations

For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/generator and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/source and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/discoveryPolicy and the 14 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/accounting and the 19 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/files and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/nonCaseAttributedMethods and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /properties/cases and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /$defs/gitObjectId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /$defs/repositoryPath and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /$defs/file and the 15 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /$defs/dataSource and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /$defs/nonCaseAttributedMethod and the 15 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn case-discovery inventory, enforce the complete accepted schema rule set at /$defs/case and the 22 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob d386b5a80d9407c736e0145d3780566ac6e667de; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-091 Validate TCS/2 Roslyn source-extraction inventory schema obligations

For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /properties/generator and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /properties/source and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /properties/extractionPolicy and the 13 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /properties/accounting and the 20 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /properties/cases and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /$defs/gitObjectId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /$defs/case and the 18 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /$defs/sourceCandidate and the 12 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn source-extraction inventory, enforce the complete accepted schema rule set at /$defs/metadataAnchor and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 00ce7ff76754ecfee66b3f723ba46d1456c89399; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-092 Validate TCS/2 Roslyn parity corpus manifest schema obligations

For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at / and the 17 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at / and the 17 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/lifecycle and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/approval and the 8 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/source and the 14 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/toolchain and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/selection and the 15 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/oracleContract and the 21 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/discovery and the 13 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/extraction and the 27 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/programMaterialization and the 22 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/accounting and the 11 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /properties/cases and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /$defs/gitObjectId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /$defs/upstreamFile and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /$defs/exclusionRule and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /$defs/oracleMode and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /$defs/normalization and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn parity corpus manifest, enforce the complete accepted schema rule set at /$defs/case and the 25 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 9602672add882658f22c6526ca3c5450c5a50209; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-093 Validate TCS/2 Roslyn semantic program inventory schema obligations

For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /properties/generator and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /properties/source and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /properties/materializationPolicy and the 8 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /properties/accounting and the 16 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /properties/cases and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /$defs/gitObjectId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /$defs/resolutionState and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /$defs/configuration and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /$defs/oracle and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /$defs/invocationBinding and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /$defs/program and the 16 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn semantic program inventory, enforce the complete accepted schema rule set at /$defs/case and the 18 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 5feb7759dad48c34123f8a03a59cf40fed7ab2a9; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-094 Validate TCS/2 Roslyn pinned source inventory schema obligations

For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /properties/generator and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /properties/source and the 5 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /properties/selection and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /properties/accounting and the 9 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /properties/roots and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /properties/files and the 2 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /$defs/gitObjectId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /$defs/repositoryPath and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /$defs/rootAccounting and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn pinned source inventory, enforce the complete accepted schema rule set at /$defs/fileInventory and the 12 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8146d8cddb1c678e06cc8a282aa46f783f1d3f27; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-095 Validate TCS/2 Roslyn upgrade delta schema obligations

For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at / and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /properties/migrationId and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /properties/previous and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /properties/current and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /properties/artifacts and the 11 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /$defs/identityPath and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /$defs/historicalBaseline and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 Roslyn upgrade delta, enforce the complete accepted schema rule set at /$defs/currentBaseline and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob 8f602b1babe2182039f0f11cfa90d3735b14f311; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-096 Validate TCS/2 toolchain identity schema obligations

For TCS/2 toolchain identity, enforce the complete accepted schema rule set at / and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at / and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /properties/schemaVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /properties/artifactKind and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /properties/platform and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /properties/selection and the 6 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /properties/sdk and the 10 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /properties/packages and the 14 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /properties/assemblies and the 25 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /properties/msbuild and the 15 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /$defs/threePartVersion and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /$defs/sha256 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /$defs/sha512 and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /$defs/portablePath and the 1 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /$defs/nullableString and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /$defs/fileFingerprint and the 4 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /$defs/packageRecord and the 3 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.
- [ ] For TCS/2 toolchain identity, enforce the complete accepted schema rule set at /$defs/assemblyFingerprint and the 7 schema nodes assigned to this clause in schemaClauses, under their recorded ancestor/reference/conditional semantics. All exact field types, required sets, closed/open-object rules, constants/enums, numeric/text/array bounds and applicators are normative for this artifact contract at Git blob a9c750ab82a89c7d93f5bde12b0d05e4fcb6b676; no default or descriptive annotation substitutes for an assertion.

## FR-TCS-097 Canonicalize JSON and verify content-addressed context identities

Canonical JSON uses RFC8785 JCS; hash identifiers use SHA-256 of their declared canonical-byte domain and canonical base64url without padding. Source/blob byte hashes refer to exact source bytes, not a parsed/reformatted approximation.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Canonical JSON uses RFC8785 JCS; hash identifiers use SHA-256 of their declared canonical-byte domain and canonical base64url without padding. Source/blob byte hashes refer to exact source bytes, not a parsed/reformatted approximation.
- [ ] A context sourceHash matches the explicit document, and content-addressed entries resolve to objects whose exact declared hashes match. Missing/stale/mismatched context cannot be silently replaced by process-default data.
- [ ] Context schema/version/required kinds and fields are structurally validated before trusting content, while schema validity alone does not prove hashes or profile fidelity.

## FR-TCS-098 Bind explicit document kind, profile and reconstruction context

Context records identify DocumentKind; tcs contexts require CompactProfile and tcsp contexts require protocolProfile patch. Declared kind/profile information must match the actual document/reference and cannot relabel incompatible content.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Context records identify DocumentKind; tcs contexts require CompactProfile and tcsp contexts require protocolProfile patch. Declared kind/profile information must match the actual document/reference and cannot relabel incompatible content.
- [ ] Elision of usings,aliases,trivia or symbol metadata is permitted only when the selected explicit validated context reconstructs the structural or exact-byte fidelity required by the profile.
- [ ] Using records preserve their ordinal order, text, global/static flags and alias identity; alias policy is the independently defined tokenizer-profile contract and never implicit character-count shorthand.

## FR-TCS-099 Resolve bounded trustworthy context artifacts without implicit execution

Context references are explicit, content-addressed and resolved within their allowed root; path traversal, symlink escape, untrusted content, oversized artifacts and incompatible entry/document identity reject before successful use.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Context references are explicit, content-addressed and resolved within their allowed root; path traversal, symlink escape, untrusted content, oversized artifacts and incompatible entry/document identity reject before successful use.
- [ ] Loading context/fixture data does not execute analyzers,generators,build scripts or source code; executable validation requires its separately authorized allowlisted harness.

## FR-TCS-100 Serialize canonical versioned symbol envelopes and nominal identities

Symbol descriptors implement the exact closed tcs2.symbol.v1 envelope, required fields, JCS-safe numeric/null/string rules, derived summary coherence and canonical hashing in D03.1; complete descriptor bytes are retained for collisions.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Symbol descriptors implement the exact closed tcs2.symbol.v1 envelope, required fields, JCS-safe numeric/null/string rules, derived summary coherence and canonical hashing in D03.1; complete descriptor bytes are retained for collisions.
- [ ] Assembly/module/namespace/nominal-type identities include exact D03.2 fields and ordering, resolved forwarding target, declaring assembly/version/culture/token and nested type arities without path-derived identity.
- [ ] Legacy descriptors are not silently promoted to the new format; any migration explicitly rebinds/regenerates versioned identities and preserves the legacy record as evidence.

## FR-TCS-101 Preserve every supported recursive type and signature facet in symbol identity

TypeRef is the exact closed D03.3 union with occurrence-level nullable,dynamic/native/pointer/array/tuple/function-pointer facets and no unknown fallbacks.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] TypeRef is the exact closed D03.3 union with occurrence-level nullable,dynamic/native/pointer/array/tuple/function-pointer facets and no unknown fallbacks.
- [ ] Generic parameter ownership is finite and explicit through ParameterOwner type/method/selfMethod; external caller binders cannot be mistaken for target binders.
- [ ] Arrays preserve SZ/rank/bounded dimension metadata and custom modifiers; tuples preserve actual nominal ValueTuple carrier and long-tuple nesting plus explicit names.
- [ ] Parameter/return slots and function pointers preserve exact ref/scoped/params/custom/ref-custom-modifier order and calling conventions under D03.3.

## FR-TCS-102 Distinguish original and constructed symbol identities

Every supported assembly,module,namespace,namedType,method,property,field,event,parameter and typeParameter variant obeys the exact closed D03.4 shape and canonical summary/owner rules.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Every supported assembly,module,namespace,namedType,method,property,field,event,parameter and typeParameter variant obeys the exact closed D03.4 shape and canonical summary/owner rules.
- [ ] Constructed member descriptors hash their original-definition signature plus exact containing/method arguments and substituted signature; distinct original overloads cannot merge after substitution.
- [ ] Ref fields retain refKind/refCustomModifiers; explicit implementations are a canonical sorted duplicate-free set, while ordered signature arrays retain order. Matched partial-symbol halves normalize only through the validated logical identity contract.

## FR-TCS-103 Validate binding observations and cache freshness independently of symbol keys

The exact tcs2.binding.v1 record retains full descriptor references,original-definition identity and captured environment hash; binding resolves uniquely and agrees with descriptor/signature facets.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The exact tcs2.binding.v1 record retains full descriptor references,original-definition identity and captured environment hash; binding resolves uniquely and agrees with descriptor/signature facets.
- [ ] Only D03.5 ordinary→ordinary/null and reducedExtension→ordinary/non-null receiver forms are valid; reduced extensions normalize to the unreduced declared identity with exact construction.
- [ ] Local syntax motion preserves a key when full descriptor/binding identity is unchanged; toolchain/reference/options changes invalidate binding-cache evidence without automatically changing unchanged canonical descriptor bytes.

## FR-TCS-104 Enforce TXT sidecar integer wire-domain bounds

TXT sourceBytes.byteLength, token ordinal, segment tokenOrdinal, offset and length have exact integer domain0..2147483647 whenever present, independent of tighter configured runtime limits and semantic source/coverage consistency.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] TXT sourceBytes.byteLength, token ordinal, segment tokenOrdinal, offset and length have exact integer domain0..2147483647 whenever present, independent of tighter configured runtime limits and semantic source/coverage consistency.

## FR-TCS-105 Parse an unambiguous canonical TCSP byte stream

A patch follows D04.1's exact UTF-8/LF/header/base/comment grammar, canonical decimal and digest spelling, six operation spellings and discriminated assertion values; no generic scalar_text or fenced payload interpretation is accepted.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A patch follows D04.1's exact UTF-8/LF/header/base/comment grammar, canonical decimal and digest spelling, six operation spellings and discriminated assertion values; no generic scalar_text or fenced payload interpretation is accepted.
- [ ] Read exactly N payload bytes followed by exactly one separate framing LF, before interpreting any subsequent operation. Enforce configured length bounds without integer overflow or allocation proportional to an unverified length.

## FR-TCS-106 Bind patches to complete immutable snapshot evidence

Verify the exact closed tcs2.snapshot.v1 manifest and its JCS SHA-256 domain, complete explicit kind/profile/byte length/source/context/syntax/semantic identity fields and retained referenced evidence; never substitute ambient defaults. Use the closed tcs2.syntax-environment.v1/tcs2.semantic-environment.v1 objects and tcs2.roslyn-options.v1 exact typed property/value serializer from D04.2; unsupported resolver/provider values reject rather than being omitted.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Verify the exact closed tcs2.snapshot.v1 manifest and its JCS SHA-256 domain, complete explicit kind/profile/byte length/source/context/syntax/semantic identity fields and retained referenced evidence; never substitute ambient defaults. Use the closed tcs2.syntax-environment.v1/tcs2.semantic-environment.v1 objects and tcs2.roslyn-options.v1 exact typed property/value serializer from D04.2; unsupported resolver/provider values reject rather than being omitted.
- [ ] Capture all effective parsing and binding inputs under the versioned adapter contract; changed bytes, BOM/newlines, context, options, references or toolchain invalidate the base. The initial TCS patch lane requires canonical valid source; unusable syntax/legacy hash domains are not silently upgraded.

## FR-TCS-107 Construct deterministic structural TCSP anchor maps

Root0 and lowercase canonical base36 preorder cover exactly the C# nonmissing SyntaxNode or finite TCS structural-node universe in D04.3. Tokens, structured trivia and opaque TCS payload internals are not independently anchored; structural identity is retained even for equal spans.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Root0 and lowercase canonical base36 preorder cover exactly the C# nonmissing SyntaxNode or finite TCS structural-node universe in D04.3. Tokens, structured trivia and opaque TCS payload internals are not independently anchored; structural identity is retained even for equal spans.
- [ ] Retain parent/slot/ordinal and exact original-byte ownership, mapping UTF-16 boundaries without rounding. Root owns whole bytes; TCS comment/header/indentation/terminating-LF ownership follows D04.3 and source slices, not regenerated text.

## FR-TCS-108 Evaluate every TCSP assertion against the immutable base

exists/kind/hash/text/symbol assertions are conjunctive base-relative comparisons under D04.4, independent of textual placement around operations. exists false alone may succeed on an absent well-formed anchor.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] exists/kind/hash/text/symbol assertions are conjunctive base-relative comparisons under D04.4, independent of textual placement around operations. exists false alone may succeed on an absent well-formed anchor.
- [ ] Text references are immutable-base hash-verified bytes; symbol assertions require full unique current D03 binding/descriptor evidence, not equal short keys, guessed binding or candidate state.

## FR-TCS-109 Replace and delete only valid TCSP structural slots

rep accepts one exact-slot node or a whole same-kind/profile root document and proves all undeclared outside-slot structure unchanged. del accepts only the explicit supported list slots, never root/mandatory singleton/punctuation-separated lists.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] rep accepts one exact-slot node or a whole same-kind/profile root document and proves all undeclared outside-slot structure unchanged. del accepts only the explicit supported list slots, never root/mandatory singleton/punctuation-separated lists.
- [ ] Payload bytes/profile/context are validated without implicit formatting, punctuation/newline synthesis or lossy conversion; verified same-byte replacement is a no-op.

## FR-TCS-110 Insert and move TCSP nodes through immutable list gaps

Resolve before/after and unambiguous first/last to exact base container/slot/gap tuples; equivalent gap spellings have one identity and all ins/mov placements at a gap share patch operation order. Ambiguous multi-list containers and unsupported slots reject.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Resolve before/after and unambiguous first/last to exact base container/slot/gap tuples; equivalent gap spellings have one identity and all ins/mov placements at a gap share patch operation order. Ambiguous multi-list containers and unsupported slots reject.
- [ ] mov consumes one supported source-list node exactly once and inserts its unchanged bytes at a compatible retained gap; no auto-indent/copy/new anchor or current-gap/self/descendant movement is allowed.

## FR-TCS-111 Reject TCSP conflicts before candidate publication

Detect all structural and byte-edit conflicts defined in D04.7, including overlapping/ancestor/shared-span consumption, destination dependencies, rename overlaps, duplicate renames and duplicate context-key updates. Never use last-write-wins.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Detect all structural and byte-edit conflicts defined in D04.7, including overlapping/ancestor/shared-span consumption, destination dependencies, rename overlaps, duplicate renames and duplicate context-key updates. Never use last-write-wins.
- [ ] An insertion at a deletion boundary is legal only through retained reference/container identities; conflict checks use base-relative structures and do not depend on incremental application order.

## FR-TCS-112 Perform bounded semantic symbol renames

ren requires a unique declared D03-supported symbol and valid decoded identifier, computes all bound declaration/reference edits in the captured compilation, and edits only the one target document. Unavailable/cross-document/generated/omitted/unmappable required edits reject. D04's closed independently renameable subset excludes local/namespace/implicit/constructor/operator/accessor and interface/virtual/override-related member targets; type renames include tied constructor/destructor tokens. Do not expand one rename to an interface/override family.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] ren requires a unique declared D03-supported symbol and valid decoded identifier, computes all bound declaration/reference edits in the captured compilation, and edits only the one target document. Unavailable/cross-document/generated/omitted/unmappable required edits reject. D04's closed independently renameable subset excludes local/namespace/implicit/constructor/operator/accessor and interface/virtual/override-related member targets; type renames include tied constructor/destructor tokens. Do not expand one rename to an interface/override family.
- [ ] Use exact C# identifier spans or independently verified reversible TCS maps including escape-length updates; rebind candidate without capture or changed unrelated binding. Inserted bytes are not retroactively renamed; verified same-name rename still performs scope checks. Correspondence uses captured syntax-tree array slot/unique logical path and structural edit maps, with the explicit allowed descriptor-owner/name substitution; independently compare the full base universe across every captured document and complete XML crefs, retaining notApplicable/knownNone/value/error/unavailable distinctions.

## FR-TCS-113 Validate immutable-base context updates and derived identities

ctx updates only an existing non-derived entry to an available hash-verified object of the same declared kind/profile. All ctx: references read the original base; no new/deleted key, compiler-environment mutation or direct derived-identity update is allowed. Only exact tcsp.text.v1 and tcsp.node.v1 entry shapes/raw-byte objects are referenceable/updateable; supported entries have no path, required node kind/profile metadata, and retained immutable object bytes through publication.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] ctx updates only an existing non-derived entry to an available hash-verified object of the same declared kind/profile. All ctx: references read the original base; no new/deleted key, compiler-environment mutation or direct derived-identity update is allowed. Only exact tcsp.text.v1 and tcsp.node.v1 entry shapes/raw-byte objects are referenceable/updateable; supported entries have no path, required node kind/profile metadata, and retained immutable object bytes through publication.
- [ ] Validate the entire document under candidate context and regenerate source/binding/descriptor/snapshot identities before one combined result; context-only changes cannot publish dangling references or imply semantic equivalence.

## FR-TCS-114 Publish TCSP results as one compare-and-swap transaction

Apply the complete ordered parse/base/map/assertion/resolution/conflict/candidate/validation/identity/publication pipeline and compare captured targetId, monotonic baseRevision and content hash immediately before host commit; publish one immutable document/context/snapshot result.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Apply the complete ordered parse/base/map/assertion/resolution/conflict/candidate/validation/identity/publication pipeline and compare captured targetId, monotonic baseRevision and content hash immediately before host commit; publish one immutable document/context/snapshot result.
- [ ] Library/host result publication has one commit point and identified committed revision; precommit errors/cancellation roll back while cancellation observed after commit cannot falsely report rollback. This is single-document scope and prescribes no service, daemon, directory-lock or installer. Separate pure library candidate construction from host commit; commit atomically persists complete result/object set and tcs2.commit.v1 receipt. Same operationId/request retry returns the original receipt, changed request conflicts, and unknown response status never authorizes reapplication.

## FR-TCS-115 Bound TCSP work and reject unsupported compatibility contracts

Apply public byte/depth/escape/time/cancellation budgets through parse/resolution/candidate validation, preserve real structured failure codes and D05 cancellation behavior, and forbid unapproved context-path/network fallback.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Apply public byte/depth/escape/time/cancellation budgets through parse/resolution/candidate validation, preserve real structured failure codes and D05 cancellation behavior, and forbid unapproved context-path/network fallback.
- [ ] Advertise/verify the exact TCSP decision and environment adapter identity; reject unsupported peers/legacy assertion, anchor and base-hash semantics rather than guessing. Keep alpha TCSP support explicitly pending.

## FR-TCS-116 Capture exact pinned evaluated-project inputs

Materialize the named public baseline from pinned Git objects, not current worktree content, and verify manifest project-context path/length/hash/count registration. Pin repository/commit/solution/project, Debug/AnyCPU/net10.0, requested/resolved SDK policy and exact project/build/package/solution/config/lock bytes.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Materialize the named public baseline from pinned Git objects, not current worktree content, and verify manifest project-context path/length/hash/count registration. Pin repository/commit/solution/project, Debug/AnyCPU/net10.0, requested/resolved SDK policy and exact project/build/package/solution/config/lock bytes.
- [ ] Actually evaluate with MSBuildWorkspace and compare normalized observations for parse/compilation options, source/project/metadata references, analyzer assemblies/dependencies, generator assemblies, analyzer configs, AdditionalTexts and workspace diagnostics. Preserve dependency-only assemblies separately from entry points; require complete ordinally sorted canonical relative/root-token paths with no missing/extra/duplicate inputs.
- [ ] Select only installed SDK instances using one normalized exact three-part version match, validate locator-provided MSBuild installation/host and derive resolver directory/version/CLI directory from that result. Never execute a template-supplied path. Malformed/unavailable/ambiguous/non-absolute/incomplete selection produces PROJECT-CONTEXT-0001 with no stdout.
- [ ] Inspect analyzer metadata without loading assemblies, requesting compilation or executing components. Only generated MSBuild analyzer configs use declared source-root-token replacement and LF normalization; every item records normalization policy and other input bytes remain exact.

## FR-TCS-117 Isolate project evaluation without mutating pinned sources

Create a unique non-reparse evaluation copy under canonical private per-user application data, not shared /tmp; Unix root/copy modes0700 and create-new selector0600. Selector UTF8-noBOM contains only exact SDK version, rollForward:disable and allowPrerelease:false.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Create a unique non-reparse evaluation copy under canonical private per-user application data, not shared /tmp; Unix root/copy modes0700 and create-new selector0600. Selector UTF8-noBOM contains only exact SDK version, rollForward:disable and allowPrerelease:false.
- [ ] Exclude detached .git/global.json, revalidate containment and reparse safety, normalize observations back to pinned-root paths, restore cwd and remove evaluation state on success and post-workspace failure. Recursively preserve source bytes/length/mtime.
- [ ] Keep capture a validation-only one-shot executable because MSBuild/SDK selection changes process-global state; do not present it as a reusable in-process library or product service.

## FR-TCS-118 Preserve restore security and project-capture claim boundaries

Retain the named audit-enabled NU1903 failure and permit NuGetAudit=false only for locked restore in detached analysis materialization with no persistent repo configuration change. Every project-context result exposes the unresolved advisory limitation; this is not production security approval.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Retain the named audit-enabled NU1903 failure and permit NuGetAudit=false only for locked restore in detached analysis materialization with no persistent repo configuration change. Every project-context result exposes the unresolved advisory limitation; this is not production security approval.
- [ ] Prerequisite-failed capture has empty observed collections; evaluated-analysis-only requires complete matched MSBuildWorkspace observations. Successful stdout equals checked bytes with exit0/empty stderr; mismatch exits4 with no partial JSON.
- [ ] Project capture alone does not convert or prove Ast/Sig/Txt/binding/generator equivalence, tokens, all1332-file coverage or production readiness. Separate hermetic probe execution never counts as pinned public component replay.

## FR-TCS-119 Replay complete hermetic generator inputs through the real executor

Each registered hermetic replay fixture evaluates its checked SDK project through MSBuildWorkspace in a child under checked global.json and locked restore inputs. Ordinary repository validation invokes the same parent executor, not only static receipt checks.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Each registered hermetic replay fixture evaluates its checked SDK project through MSBuildWorkspace in a child under checked global.json and locked restore inputs. Ordinary repository validation invokes the same parent executor, not only static receipt checks.
- [ ] Record exact parse/compilation options, ordered reference paths/assembly identities/hashes/aliases, all global/tree/AdditionalText config scopes, exact AdditionalText bytes/metadata, component identities, diagnostics, generated-source hashes and declared output expectations.
- [ ] Execute only exact allowlisted assembly names, component type names and binary SHA256; missing/extra/duplicate/path-traversing/symlink-escaping/SDK-lock/schema/component mismatch rejects without partial worker output.

## FR-TCS-120 Prove hermetic replay timeout and process-tree cleanup

Use a separately exact-allowlisted deterministic ready/block probe under a finite timeout. Atomically publish timeout.ready containing decimal PID and UTC start-time ticks as <pid>|<utc-start-ticks> followed by LF, and observe that same identity before timeout.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Use a separately exact-allowlisted deterministic ready/block probe under a finite timeout. Atomically publish timeout.ready containing decimal PID and UTC start-time ticks as <pid>|<utc-start-ticks> followed by LF, and observe that same identity before timeout.
- [ ] Terminate the complete timed-out child tree and prove the observed process identity no longer exists, then remove temporary replay state on all paths; no timed-out/crashed run returns partial successful worker output.
- [ ] Timeout-probe success is prerequisite containment/lifetime evidence only, not execution of public analyzers/generators or an operating-system security sandbox.

## FR-TCS-121 Validate hermetic no-op observations and generator-visible behavior

Success requires two byte-identical canonical child receipts and exactly four diagnostic-free exact-source-byte no-op observations named classify-parse, default-emit, canonicalize and to-csharp, with no omitted/duplicate/substituted name.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Success requires two byte-identical canonical child receipts and exactly four diagnostic-free exact-source-byte no-op observations named classify-parse, default-emit, canonicalize and to-csharp, with no omitted/duplicate/substituted name.
- [ ] Reject crashed/timed-out/nondeterministic/diagnostic-mismatched/duplicate-hint/unexpectedly productive output and all declared fixture mismatches without partial success.
- [ ] A conversion/patch that changes generator-visible behavior must match explicit expected output or reject. Compact source-generator safety requires separate executable equivalence evidence. Loading fixture data alone never executes generators/analyzers/build scripts.

## FR-TCS-122 Reproduce pinned public components only in the explicit replay lane

The checked project context is the sole complete allowlist for the named public replay:10 analyzer assemblies,2 analyzer dependencies,11 generator assemblies,3 analyzer configs,0AdditionalTexts and127sources, plus exact recorded retained dependencies and toolchain inputs. Verify bytes/types/order/membership, not counts alone.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The checked project context is the sole complete allowlist for the named public replay:10 analyzer assemblies,2 analyzer dependencies,11 generator assemblies,3 analyzer configs,0AdditionalTexts and127sources, plus exact recorded retained dependencies and toolchain inputs. Verify bytes/types/order/membership, not counts alone.
- [ ] Ordinary validation remains offline receipt validation; explicit reproduction alone materializes pinned objects and prepares declared detached locked restore, then replay uses exact SDK10.0.400 without restore. The public supported options differ from internal --public-generator-replay-request seam.
- [ ] Record every analyzer/generator type, separate pre/post compilation and component diagnostics, and unnormalized generated UTF8 bytes/hashes/hint names including zero-output cases. Prerequisite-failed receipts and hermetic-only execution cannot complete public replay requirements.

## FR-TCS-123 Verify public replay runtime binding evidence within its declared scope

trustedPlatformBindings records only TPA unification, resolving each request to a direct non-reparse child of canonical parent of typeof(object).Assembly.Location. Reparse requested/resolved assembly identities and recompute file hashes; portable paths use {runtime}.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] trustedPlatformBindings records only TPA unification, resolving each request to a direct non-reparse child of canonical parent of typeof(object).Assembly.Location. Reparse requested/resolved assembly identities and recompute file hashes; portable paths use {runtime}.
- [ ] Deduplicate repeated TPA requests only when complete resolution evidence matches; conflicting resolutions fail closed. Compiler/workspace, project-graph host, retained dependencies and components retain their separately exact current-process/request bindings.
- [ ] Do not represent TPA observations as all assembly loads, an OS sandbox, cross-platform validation or security approval of the known advisory-bearing dependency graph.

## FR-TCS-124 Publish reproducible public replay receipts without source mutation

Require two byte-identical actual child receipts within finite timeout, source byte/length/mtime equality, cwd restoration, create-new output only after full validation and no selector/materialization residue or partial output on any path.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Require two byte-identical actual child receipts within finite timeout, source byte/length/mtime equality, cwd restoration, create-new output only after full validation and no selector/materialization residue or partial output on any path.
- [ ] Compute source-state digest exactly as canonical-json-lf-sha256:v0:ordinal-authored-relative-path-byteLength-contentHash: regular authored files excluding exact .git/bin/obj path segments, slash relative paths ordinally sorted, compact JSON array with ordered path/byteLength/contentHash properties, one LF, UTF8noBOM, SHA256. Compare independent before/after materializations; file count and summed bytes agree, mtime compared separately.
- [ ] Retain process-boundary-not-OS-sandbox, Windows-x64-not-Unix and unresolved NU1903 limitations; no public replay completion credit from prerequisite-failed or partial observations.

## FR-TCS-125 Evaluate every pinned Storage document through the AST fidelity pipeline

Evaluate all127 pinned documents (124Git plus3physicalSDK/MSBuild-generated, not Roslyn-generated) after exact source path/length/hash checks: parse cs, emit ast, classify compact/typed-escape/exact-cs-fallback, parse/project compact, apply accepted full-body or bounded file-scoped dual-proof oracle, then require byte-identical canonical Ast re-emission. Producer --mcpserver-baseline-root reads ordinary pinned Git inputs, --mcpserver-project-context-source-root supplies only freshly evaluated generated inputs, and --mcpserver-ast-inventory-output selects inventory output.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Evaluate all127 pinned documents (124Git plus3physicalSDK/MSBuild-generated, not Roslyn-generated) after exact source path/length/hash checks: parse cs, emit ast, classify compact/typed-escape/exact-cs-fallback, parse/project compact, apply accepted full-body or bounded file-scoped dual-proof oracle, then require byte-identical canonical Ast re-emission. Producer --mcpserver-baseline-root reads ordinary pinned Git inputs, --mcpserver-project-context-source-root supplies only freshly evaluated generated inputs, and --mcpserver-ast-inventory-output selects inventory output.
- [ ] Every failed conversion/fidelity path retains exact source-C# length/hash and pinned Git provenance as fallback; reject INTERNAL-0001. Rows are unique canonical paths ordinally sorted, outcome/deferReason and totals reconcile with context; generated rows are never silently deferred.
- [ ] Two independently prepared detached evaluated roots reproduce byte-identical inventory. This inventory does not execute generators/analyzers, request compilation/semantic model, prove binding/API/Sig/Txt/source-generator/runtime parity, or itself provide token/production completion credit.

## FR-TCS-126 Acquire generated source bytes through race-resistant verified handles

Read generated documents only from an explicit freshly evaluated detached root with exact checked context path/length/hash; canonical slash-relative paths forbid colons/ADS/aliases/traversal. Validate all inputs before replacing any inventory/token output.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Read generated documents only from an explicit freshly evaluated detached root with exact checked context path/length/hash; canonical slash-relative paths forbid colons/ADS/aliases/traversal. Validate all inputs before replacing any inventory/token output.
- [ ] Retain root-to-leaf object handles: Windows excludes deletion, opens reparse points without following and validates tags/final descendant paths; Linux/macOS use descriptor-relative openat no-follow traversal. Prove regular leaf and hash/read bytes from the same handle.
- [ ] Every generated row completes compact/typed-escape/exact-cs-fallback with deferReason:null; physical evaluated outputs are not source-generator execution evidence. Clean up handles/state without weakening failure output preservation.

## FR-TCS-127 Measure exact in-memory migrated outputs with a reproducible Storage report

Reuse the evaluator's exact source and in-memory output bytes for all127rows, including3generated; never reconstruct token inputs from hashes. Fallback output equals source and has zero delta despite astByteLength/astHash/astTokens field names; deferredGenerated=0. The separate report producer uses --mcpserver-migrated-token-report-output with --mcpserver-baseline-root and, for generated inputs, --mcpserver-project-context-source-root; it does not treat an inventory path as a source root.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Reuse the evaluator's exact source and in-memory output bytes for all127rows, including3generated; never reconstruct token inputs from hashes. Fallback output equals source and has zero delta despite astByteLength/astHash/astTokens field names; deferredGenerated=0. The separate report producer uses --mcpserver-migrated-token-report-output with --mcpserver-baseline-root and, for generated inputs, --mcpserver-project-context-source-root; it does not treat an inventory path as a source root.
- [ ] Compute the canonical SHA-256 base64url identifier of the exact baseline identity UTF8noBOM payload baselineId=mcpserver-b71bc5beef58 LF sourceRepositoryUrl=https://github.com/sharpninja/mcpserver LF gitCommit=b71bc5beef588a12e094aa3b379de782c6413c79 LF. Pin Microsoft.ML.Tokenizers data2.0.0 with normalization/pretokenization true and the exact o200k_base/cl100k_base vocabulary fingerprints from source lines68-69.
- [ ] Unique ordinal-path rows record exact source/output byte lengths/hashes and both tokenizers' source/output/deltas; aggregates reconcile with rows/context/inventory and registered baseline/benchmark bytes before atomic replacement. Any source/output/identity/tokenizer/count/order/schema/registration mismatch preserves old output and leaves no temp; two detached captures are byte-identical.
- [ ] Keep status measured-storage-subset-no-portable-claim, decision measurement-only and portableEfficiencyClaimAllowed:false; exact historical totals apply only to the pinned report and do not prove alternate syntax/portable gain/repair or compiling-test-passing changes. For the named checked report independently require source bytes1208826/output bytes868696; o200k_base source218851/output201688/delta17163 and cl100k_base source200807/output183534/delta17273. These are historical measured-oracle constants, not guaranteed by the schema's nonnegative integer types.

## FR-TCS-128 Validate complete conformance fixtures as data before authorized execution

Every executable fixture identifies artifact kind/operation, actual input/base/context/expected paths and exact hashes, expected diagnostics, actual RFC/FR/TR/TEST references, tokenizer profile and measurement status/counts; resolve links and containment, not only schema syntax.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Every executable fixture identifies artifact kind/operation, actual input/base/context/expected paths and exact hashes, expected diagnostics, actual RFC/FR/TR/TEST references, tokenizer profile and measurement status/counts; resolve links and containment, not only schema syntax.
- [ ] Reproduced token counts require a pinned benchmark artifact; not-applicable requires all source/tcs/repair token counts zero; pending-harness cannot occur in a P5 candidate. Counts alone never prove a claim.
- [ ] TCSP fixtures include concrete immutable base, anchor map, context, expected output and exact rollback evidence; TXT fixtures contain sufficient byte evidence for actual reconstruction, not token ordinals alone.
- [ ] Loading fixtures is non-executing data processing. Executable validation requires explicit exact allowlists, bounded time and recorded diagnostics; reject untrusted context, unknown kinds/versions, malformed sidecars, oversized/path/symlink escapes and stale patch state.

## FR-TCS-129 Pin and reproduce the full compiler dependency closure

For the named5.9.0 baseline, global.json requests SDK10.0.400 with rollForward:disable/allowPrerelease:false; central transitive pinning covers the exact six Roslyn package IDs/versions including Analyzers5.9.0-1.26328.17, and applicable CentralTransitive lock entries. Two force-evaluated restores leave all required lock bytes equal; locks are tooling-generated.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For the named5.9.0 baseline, global.json requests SDK10.0.400 with rollForward:disable/allowPrerelease:false; central transitive pinning covers the exact six Roslyn package IDs/versions including Analyzers5.9.0-1.26328.17, and applicable CentralTransitive lock entries. Two force-evaluated restores leave all required lock bytes equal; locks are tooling-generated.
- [ ] NuGet and SDK Roslyn assembly identity5.9.0.0 compatibility does not imply equal distribution bytes/commits. Fingerprint both independently; preserve Microsoft.Build's own identities and keep Bcl.AsyncInterfaces10.0.2 at project-context scope.

## FR-TCS-130 Enforce runtime compiler and component identity closure

Bind all activated compiler/workspace/composition hosts, checked project-graph host, retained analyzer dependencies and analyzer/generator components to exact identity-and-byte/hash request/toolchain evidence. TPA unification alone uses the separately scoped trustedPlatformBindings contract.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Bind all activated compiler/workspace/composition hosts, checked project-graph host, retained analyzer dependencies and analyzer/generator components to exact identity-and-byte/hash request/toolchain evidence. TPA unification alone uses the separately scoped trustedPlatformBindings contract.
- [ ] Reject unavailable SDK, missing/unpinned/outside-allowlist/wrong-version Roslyn or promoted composition hosts, unexplained older lock runtime, nondeterministic capture/replay, unexplained syntax/structure/API/binding/diagnostic/component/canonical drift or checked-byte mismatch.

## FR-TCS-131 Generate exact platform-scoped toolchain identities and migration deltas

Preserve historical5.6.0/SDK10.0.303 evidence exactly, including authored10.0.301/latestPatch, unauthored prerelease switch/effective true, historical package commit and Locator1.7.8. Keep external corpus global.json immutable while recording its request separately from current selected SDK.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Preserve historical5.6.0/SDK10.0.303 evidence exactly, including authored10.0.301/latestPatch, unauthored prerelease switch/effective true, historical package commit and Locator1.7.8. Keep external corpus global.json immutable while recording its request separately from current selected SDK.
- [ ] Produce actual byte fingerprints for exact named current13packages/24distribution-name assembly pairs and historical4/10 sets, validate canonical root-token paths and OS/architecture/Release producer configuration, and require two byte-identical supported-harness identity runs.
- [ ] Delta covers the exact eighteen named historical migration artifact paths, not any eighteen unique objects. Recompute previous/current hashes and changed/unchanged/historical-only/current-only equations; unexplained change blocks. Bind both identity paths/hashes, previous commit63ffc7462748f4e6f090b02488078291e9a67c59 and null self-identifying current commit.

## FR-TCS-132 Gate future Roslyn upgrades and cache identities on complete evidence

The named validation lane requires both SDK10.0.303 and10.0.400 and proves exact requested SDK selection in a fresh child despite conflicting cwd global.json; missing prerequisites fail rather than skip. This is not a shipping dependency.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The named validation lane requires both SDK10.0.303 and10.0.400 and proves exact requested SDK selection in a fresh child despite conflicting cwd global.json; missing prerequisites fail rather than skip. This is not a shipping dependency.
- [ ] Future upgrades require authoritative version selection, full fingerprints, requirement-backed green mock and expected-negative discrimination before production binding, supported-tool deterministic regeneration, classified deltas, hostile review and current/prior zero-failure/zero-skip validation before advancement.
- [ ] Compiler/service/cache keys include Roslyn package, SDK, compiler, workspace, analyzer, generator, parse and compilation option identities; package-version equality alone cannot authorize reuse.

## FR-TCS-133 Acquire and verify the complete pinned Roslyn source inventory

Require origin equivalent to the contract repository URL under only optional.git/standardGitHubSSH normalization. Read immutable pinned Git objects with GIT_NO_LAZY_FETCH=1/GIT_NO_REPLACE_OBJECTS=1; missing objects fail locally without retrieval or replacement-object influence. Supported producer/verification bindings are: capture --repository <objects> --contract <manifest> --output <source-inventory>; verify --repository <objects> --contract <manifest> --inventory <source-inventory>.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Require origin equivalent to the contract repository URL under only optional.git/standardGitHubSSH normalization. Read immutable pinned Git objects with GIT_NO_LAZY_FETCH=1/GIT_NO_REPLACE_OBJECTS=1; missing objects fail locally without retrieval or replacement-object influence. Supported producer/verification bindings are: capture --repository <objects> --contract <manifest> --output <source-inventory>; verify --repository <objects> --contract <manifest> --inventory <source-inventory>.
- [ ] Inventory every path under all13 approved candidate roots with exact Git mode/object ID/byte length/SHA256/classification/nonpassing disposition, and independently regenerate complete canonical bytes. The named2599-path inventory is path accounting only and equivalenceClaimed:false.
- [ ] Existing unequal output is not replaced unless the explicit force path intentionally acknowledges a reviewed contract change; ordinary verify compares regenerated exact bytes and never launders stale checked artifacts.

## FR-TCS-134 Discover all attributed Roslyn declarations without executing test rows

Parse pinned strictUTF8 blobs with package-pinned5.9.0 Preview and empty external symbol set; iteratively neutralize nested conditional directives without shifting coordinates and union normally active declarations. Active syntax supplies marker/data identity; matching neutralized method supplies method/type/base guard spans. Supported producer/verification bindings are: discover --repository <objects> --contract <manifest> --source-inventory <source-inventory> --output <case-inventory>; verify-discovery uses those repository/contract/source inputs plus --case-inventory <case-inventory>.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Parse pinned strictUTF8 blobs with package-pinned5.9.0 Preview and empty external symbol set; iteratively neutralize nested conditional directives without shifting coordinates and union normally active declarations. Active syntax supplies marker/data identity; matching neutralized method supplies method/type/base guard spans. Supported producer/verification bindings are: discover --repository <objects> --contract <manifest> --source-inventory <source-inventory> --output <case-inventory>; verify-discovery uses those repository/contract/source inputs plus --case-inventory <case-inventory>.
- [ ] Partition every attributed method into one stable case or explicit noncase ledger using exact marker/data allowlists, not suffix guesses. IDs/digests bind commit/path/span/type/method/coordinates; inline/dynamic data remain child records, never materialized test rows.
- [ ] Explicitly defer conditional declarations/markers, every assembly/module attribute guard including unconditional valid global attributes, nonUTF8/activeparseerrors, dynamicdata/upstreamskips, containing-type/unknownauxiliary/base guards and partial types until complete metadata is resolved. Preserve each typed reason and zero-pass invariant.
- [ ] Regenerate full ledger byte-for-byte and independently validate manifest.discovery hash, source links, per-file/aggregate counts, IDs/order/digests and exact named historical counts; every file/case/noncase countsAsPass:false.

## FR-TCS-135 Extract source candidates with conservative syntax-only roles

Read only immutable blobs for pending declarations after source/declaration hash verification; map every discovered case into extraction, carrying deferred cases unchanged without reevaluation. Retain exact expression spans/coordinates/syntax/hash, strict-static decoded-value hashes, role evidence and syntactic option/reference/diagnostic anchors. Supported producer/verification bindings are: extract --repository <objects> --contract <manifest> --source-inventory <source-inventory> --case-inventory <case-inventory> --output <extraction-inventory>; verify-extraction uses the same inputs plus --extraction-inventory <extraction-inventory>.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Read only immutable blobs for pending declarations after source/declaration hash verification; map every discovered case into extraction, carrying deferred cases unchanged without reevaluation. Retain exact expression spans/coordinates/syntax/hash, strict-static decoded-value hashes, role evidence and syntactic option/reference/diagnostic anchors. Supported producer/verification bindings are: extract --repository <objects> --contract <manifest> --source-inventory <source-inventory> --case-inventory <case-inventory> --output <extraction-inventory>; verify-extraction uses the same inputs plus --extraction-inventory <extraction-inventory>.
- [ ] Apply only exact allowlisted role/metadata rules after transparent wrappers; exclude nested local/anonymous callable bodies from the owner but inspect interpolation holes independently. Unknown/dynamic strings remain unclassified; invalid decoded surrogate values remain visible but not statically decoded/materialized.
- [ ] Store no decoded source programs or semantic-role/equivalence claims. Regenerate entire extraction and independently reconcile source/case/manifest identities, one-to-one maps/formulas/order/disposition equations/aggregates/digests and all countsAsPass:false.

## FR-TCS-136 Materialize static Roslyn programs with exact invocation provenance

First regenerate/byte-verify extraction, then reread eligible fully classified strictUTF8 static literals from immutable Git spans; recheck expression and decoded-value hashes, source text/UTF8length and stable program identity. Invalid surrogate strings never become programs. Supported producer/verification bindings are: materialize-programs --repository <objects> --contract <manifest> --source-inventory <source-inventory> --case-inventory <case-inventory> --extraction-inventory <extraction-inventory> --output <program-inventory>; verify-programs uses those inputs plus --program-inventory <program-inventory>.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] First regenerate/byte-verify extraction, then reread eligible fully classified strictUTF8 static literals from immutable Git spans; recheck expression and decoded-value hashes, source text/UTF8length and stable program identity. Invalid surrogate strings never become programs. Supported producer/verification bindings are: materialize-programs --repository <objects> --contract <manifest> --source-inventory <source-inventory> --case-inventory <case-inventory> --extraction-inventory <extraction-inventory> --output <program-inventory>; verify-programs uses those inputs plus --program-inventory <program-inventory>.
- [ ] Persist terminal method name, containing invocation span and expression hash; code-fix input/expected pairs must share that exact binding. Reconcile single-input/codefix-pair/multi-input group cardinality and input/expected roles, not merely total program count.
- [ ] Bind every extraction case through coverage digest and all program/source/group/config/oracle/invocation/link/hash/length fields through payload digest. Explicitly retain unresolved parse/compilation/reference/expecteddiagnostic/analyzer/generator inputs and unresolved typed oracles, all634programcases deferred/no passing or equivalence credit.

## FR-TCS-137 Promote parity-manifest lifecycle only from complete independent evidence

Enforce accepted contract-only/captured/complete lifecycle through real source/license/toolchain/selection/case identity and oracle receipts. Reconcile aggregate dispositions with every linked case and stable discovery→final identity bridge; valid schema/self-consistent totals cannot establish actual parity.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Enforce accepted contract-only/captured/complete lifecycle through real source/license/toolchain/selection/case identity and oracle receipts. Reconcile aggregate dispositions with every linked case and stable discovery→final identity bridge; valid schema/self-consistent totals cannot establish actual parity.
- [ ] Reuse FR015/TR-PARITY001/002's bidirectional source→AST→TCS→toolchain→C# oracle contracts, eight required oracle modes and only explicitly authorized PE-MVID/PE-timestamp/PDB-document-ID normalization. Compile-only, both-failed, generated-baseline/shared-artifact, internal reverse-compiler or skip-as-pass shortcuts are not equivalent.
- [ ] Accepted authority remains Slice190/a67ee2a:634materializedcases/944programs/zero executable credit. Rejected191 checkpoint/dirty semanticExecution schema/runtime helpers grant no completion credit; contradictory status prose cannot override explicit rejection.

## FR-TCS-138 Port the entire upstream C# validation and harness universe with explicit denominators

The full Roslyn import/port commitment includes all pinned upstream test and harness code, support inputs, data rows, individual assertions and required platform lanes, with stable source→AST→TCS identities. Selected13-root path/declaration/program inventories alone cannot satisfy the full denominator.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The full Roslyn import/port commitment includes all pinned upstream test and harness code, support inputs, data rows, individual assertions and required platform lanes, with stable source→AST→TCS identities. Selected13-root path/declaration/program inventories alone cannot satisfy the full denominator.
- [ ] Preserve test semantics and harness setup/options/references/diagnostics/data/expected results through the bidirectional pipeline; dynamic or unsupported harness semantics remain accounted-for nonpassing until typed adapters and original/reconstructed observations prove equivalence.
- [ ] Do not execute arbitrary imported code until a separately accepted OS-isolation contract/gate is met; bounded subprocess cleanup or an allowlisted hermetic generator probe is not that gate. No import requirement authorizes execution during this documentation pass.

## FR-TCS-139 Produce full-denominator Roslyn token and repair reports

Produce first and final full-denominator Roslyn reports over the same complete upstream identities, covering source/TCS/patch/repair bytes and all included/excluded/deferred/unsupported/platform cases; exclusions remain visible and never improve a concealed denominator.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Produce first and final full-denominator Roslyn reports over the same complete upstream identities, covering source/TCS/patch/repair bytes and all included/excluded/deferred/unsupported/platform cases; exclusions remain visible and never improve a concealed denominator.
- [ ] Reuse exact retained-byte tokenizer/vocabulary/configuration identity (FR069-AC1), nonnegative integer/overflow-safe source-output ratio arithmetic (FR070-AC3), status-qualified reproduced evidence (FR072) and raw transcript/full-attempt/repair-subset/success-denominator rules (FR073). Source0/output0 has an undefined standalone ratio and is omitted from ratio maxima while remaining in completeness accounting; source0/output>0 is ineligible; zero successful tasks leaves cost-per-success undefined, never free success. Portable keyword/sigil minimax/tie selection and alias qualification apply only if that separate claim is actually made, not to ordinary corpus reports. Final compiling-test-passing repair claims require actual independent parity/test outcomes and retained complete attempt evidence.

## FR-TCS-140 Close the complete public baseline denominator reproducibly

The public-baseline completion gate accounts for all1332 named pinned source files and applicable evaluated contexts, not only the127-document Storage subset. Each item retains exact identity, profile/evaluation status and explicit unsupported/deferred/fallback outcome. Full completion additionally requires profile-appropriate independently observed syntax/AST fidelity, binding/API/diagnostic and applicable generator-visible semantic evidence under each evaluated input contract; accounted-for unsupported/deferred/fallback rows remain nonpassing for any unproven requested compact/semantic claim.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The public-baseline completion gate accounts for all1332 named pinned source files and applicable evaluated contexts, not only the127-document Storage subset. Each item retains exact identity, profile/evaluation status and explicit unsupported/deferred/fallback outcome. Full completion additionally requires profile-appropriate independently observed syntax/AST fidelity, binding/API/diagnostic and applicable generator-visible semantic evidence under each evaluated input contract; accounted-for unsupported/deferred/fallback rows remain nonpassing for any unproven requested compact/semantic claim.
- [ ] Reproduce the complete named baseline results from two detached roots with equivalent pinned inputs and exact canonical artifacts, preserving source/security/generator-execution claim boundaries. Apply the accepted profile oracle independently to original and transformed inputs, and require the demanded per-item proof before validated completion; fallback may be valid preservation evidence but not compact/semantic equivalence.

## FR-TCS-141 Prove workspace, language-service and debugger interaction parity with typed adapters

Define typed adapters and original/reconstructed interaction oracles for workspace/language-service/debugger/Edit-and-Continue upstream tests. Retain ordered requests/events, options, revisions, state transitions and expected outcomes; PDB equality or compile success alone is insufficient.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Define typed adapters and original/reconstructed interaction oracles for workspace/language-service/debugger/Edit-and-Continue upstream tests. Retain ordered requests/events, options, revisions, state transitions and expected outcomes; PDB equality or compile success alone is insufficient.
- [ ] Account for every such upstream case/platform in the full denominator; unavailable/unsupported/infrastructure-failed/canceled/skipped evidence is nonpassing until the named lane is actually supported and hostile-validated.

## FR-TCS-142 Propagate deterministic public adapter outcomes with bounded isolated execution

Repeated classification, validation and full integration execution under the same exact input/options/toolchain must produce deterministic declared results and canonical evidence; this requirement is broader than canonicalization idempotence alone.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Repeated classification, validation and full integration execution under the same exact input/options/toolchain must produce deterministic declared results and canonical evidence; this requirement is broader than canonicalization idempotence alone.
- [ ] Adapters preserve structured failure codes/details and propagate failure rather than swallowing/relabeling as success; deterministic malformed input is not retried indefinitely. Temporary package/replay/reconstruction paths remain isolated, bounded and cleaned without source/output corruption.
- [ ] Apply the exact declared fixture/API option values during actual execution, including finite timeout; recorded configuration without applied configuration is insufficient. The named hermetic checked fixture's30000ms is fixture-specific evidence, not a universal timeout requirement.

## FR-TCS-143 Make agent workflows query-first through the shared language engine

One in-process LanguageEngine owns shared rest analysis and exposes both LSP and MCP transport adapters. Exercise outline/find/get-symbol/span/capsule/impact/search/map/freshness and LSP documentSymbol/workspaceSymbol through that common state; analysis extraction is actually in-process, not merely package-reference-compatible.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] One in-process LanguageEngine owns shared rest analysis and exposes both LSP and MCP transport adapters. Exercise outline/find/get-symbol/span/capsule/impact/search/map/freshness and LSP documentSymbol/workspaceSymbol through that common state; analysis extraction is actually in-process, not merely package-reference-compatible.
- [ ] Agent common-coding workflows consult stored scoped queries where sufficient before reading/reparsing full source. Return explicit provenance, omitted tiers/unknown state and reasons for bounded source escape hatches; unavailable analysis is not empty success.

## FR-TCS-144 Separate language graph identities and rest versus editor freshness

Every analysis-backed query carries D06's exact requested/analyzed view IDs, rest/analysis revisions, environment and freshForRest/freshForRequestedView, with full client/connection/dirty-overlay content identity. Standard LSP documentSymbol/editor-view and workspaceSymbol/rest-view retain array/null shapes through separately negotiated correlated tcs2AnalysisMetadata v1 notifications, including empty/partial/unavailable responses; MCP uses its envelope. didChange causes no rest extraction.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Every analysis-backed query carries D06's exact requested/analyzed view IDs, rest/analysis revisions, environment and freshForRest/freshForRequestedView, with full client/connection/dirty-overlay content identity. Standard LSP documentSymbol/editor-view and workspaceSymbol/rest-view retain array/null shapes through separately negotiated correlated tcs2AnalysisMetadata v1 notifications, including empty/partial/unavailable responses; MCP uses its envelope. didChange causes no rest extraction.
- [ ] C# and TCS analysis facts use distinct language-qualified namespace/type/member/overload/nesting IDs with a documented typed fact schema. Link verified D03 public keys separately; do not alter their source-independent descriptor hash. Exclude TCSP documents, compact-TXT documents and TXT sidecar artifacts from type catalogs.

## FR-TCS-145 Audit every changed rest commit and suppress rejected-edit side effects

Every actual rest publication, including identical-complete-content publication, advances revision and retains its D04 receipt plus independent audit (explicit empty diff when identical). Verified prepublication no-op is distinct and may retain revision. Changed publications incrementally extract affected document/context dependencies; identical complete snapshots dispatch no extraction/tests; dirty didChange is not a commit.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Every actual rest publication, including identical-complete-content publication, advances revision and retains its D04 receipt plus independent audit (explicit empty diff when identical). Verified prepublication no-op is distinct and may retain revision. Changed publications incrementally extract affected document/context dependencies; identical complete snapshots dispatch no extraction/tests; dirty didChange is not a commit.
- [ ] All stale/malformed/assertion/ambiguity/conflict/context/candidate/precommit-cancellation TCSP rejections cause no committed edit, rest extraction, committed audit, publication or impacted-test dispatch. Analysis pruning never deletes independent audit history. Postcommit cancellation/response loss preserves the D04 committed receipt and cannot falsely report rollback.

## FR-TCS-146 Synchronize editor edits and diagnostics without overwriting dirty buffers

After a committed MCP change, publish LSP version-bound edits/diagnostics only for matching client text. Keep rest and unsaved views separate; differing dirty client versions yield explicit synchronization conflict and retained pending rest diagnostics without overwriting.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] After a committed MCP change, publish LSP version-bound edits/diagnostics only for matching client text. Keep rest and unsaved views separate; differing dirty client versions yield explicit synchronization conflict and retained pending rest diagnostics without overwriting.
- [ ] Resynchronization requires explicit version agreement; never label rest diagnostics as belonging to mismatched dirty text. A rejected client edit does not pretend the already committed rest transaction rolled back.

## FR-TCS-147 Report exact changed-span coverage with known and unknown states

Under negotiated tcs2.host-edit-result.v2, every edit result includes closed coverageWarning fields with integer0..100-or-null percent, counts/message/severity and separate map-revision/provenance evidence. Explicitly supersede fractional and mandatory-integer stale interpretations; unsupported clients cannot silently receive incompatible values.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Under negotiated tcs2.host-edit-result.v2, every edit result includes closed coverageWarning fields with integer0..100-or-null percent, counts/message/severity and separate map-revision/provenance evidence. Explicitly supersede fractional and mandatory-integer stale interpretations; unsupported clients cannot silently receive incompatible values.
- [ ] Derive stable changed units from exact accepted primitive edit ranges and D06 union rules; retain base/result ranges and byte hashes, combine overlaps/adjacent/shared-point edits, and label whole-file replacements when no finer map exists. Do not count display-context or overlapping coverage rows twice. Remove exact byte-identical primitive edits before merging; semantically changed context with identical document bytes forms an explicit whole-document semantic-context unit.
- [ ] Use D06's independently fixed eligible declaration-symbol universe and exact owned ranges/insertion rules, selecting all applicable owners and ancestors. Impacted tests are the deduplicated union of all mapped selected owners even within a partially uncovered unit. Unit attribution requires every selected owner covered; faithful ownership/map unavailable is unknown and known absent mappings are uncovered. Runtime overrides static seeds only for equal exact identities.
- [ ] Calculate known nonempty percent by overflow-safe floor(100*covered/changed); below100 warning/100info. No-change is null/0/0/info, unknown coverage null/null/knownCount/warning; messages reflect those exact states. Rejected-before-publication returns null/0/0/info/Edit not committed; prepublication no-op or identical-content publication returns null/0/0/info/No changed spans before consulting map availability.

## FR-TCS-148 Return honest impacted-test outcomes for every edit result

Retain testFailures array and existing passed/failed/uncovered/staleCoverage/notRun enum, adding D06 testRunReason and nullable structured testRunError. Report actual test failures separately from runner/collector infrastructure errors; an empty failures array never proves pass. Preserve all testRunErrors while choosing runnerFailure before collectorFailure before assertion failure; tie selection and abort reasons follow D06's exact ordering.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Retain testFailures array and existing passed/failed/uncovered/staleCoverage/notRun enum, adding D06 testRunReason and nullable structured testRunError. Report actual test failures separately from runner/collector infrastructure errors; an empty failures array never proves pass. Preserve all testRunErrors while choosing runnerFailure before collectorFailure before assertion failure; tie selection and abort reasons follow D06's exact ordering.
- [ ] Run the changed-symbol intersecting covering-test filter only for successful changed commits with enabled continuous testing, fresh base/environment selection and nonempty selected set. Rejected/no-op/disabled/uncovered/stale cases follow exact D06 outcomes without unrelated-test padding.
- [ ] Passed requires all selected nonempty tests actually executed and passed against the committed result with no skips/cancellation/timeout/runner/collector failure and current request-revision evidence. Failed collector output cannot replace a good map; newer rest revisions invalidate newer-view pass claims. Bind request result, selection base, run revision and actual immutable/per-consumption-attested runner inputs, never before/after hashes alone before status precedence. Historical R1 results cannot be attributed to R2; missing matching evidence yields staleCoverage/revisionMismatch without erasing R1 history.

## FR-TCS-149 Monitor source and dependency changes with explicit cache freshness

Live AST/dependency monitoring is part of the one shared engine, not a separate service authority. Observe create/change/rename/delete and dependency/options/toolchain changes, coalesce duplicate notifications by verified content identity, and incrementally invalidate affected facts without confusing dirty editor text with disk/rest commits.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Live AST/dependency monitoring is part of the one shared engine, not a separate service authority. Observe create/change/rename/delete and dependency/options/toolchain changes, coalesce duplicate notifications by verified content identity, and incrementally invalidate affected facts without confusing dirty editor text with disk/rest commits.
- [ ] Watcher overflow, disconnect, unreadable input, unresolved alias/path, root change or missed-event uncertainty marks affected state stale/unavailable and triggers bounded authorized reconciliation before fresh claims. Debounce/reconciliation/cancellation policies are explicit configuration values recorded in test evidence.
- [ ] Constrain monitoring to explicitly authorized canonical workspace/dependency roots with path/reparse/permission checks; never expand to arbitrary filesystem/network roots or execute observed files. Detach/shutdown disposes watchers and prevents late callbacks from mutating closed engine state.

## FR-TCS-150 Cache immutable AST and semantic observations under complete identities

Key parsed AST cache by exact source bytes/document kind/profile/parse identity; semantic/fact cache additionally includes context, compilation/reference, Roslyn/SDK/compiler/workspace/analyzer/generator identities. Never reuse on path/mtime/package-version equality alone; preserve independent D03 public key domain.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Key parsed AST cache by exact source bytes/document kind/profile/parse identity; semantic/fact cache additionally includes context, compilation/reference, Roslyn/SDK/compiler/workspace/analyzer/generator identities. Never reuse on path/mtime/package-version equality alone; preserve independent D03 public key domain.
- [ ] Concurrent LSP/MCP requests share verified immutable cache entries and single-flight computation per key without cross-workspace authorization leakage. Cancellation of one waiter does not cancel other legitimate consumers; failed/partial computations never publish successful entries.
- [ ] Document versioned cache serialization/invalidation/eviction and bounded size policy; corrupted/truncated/wrong-version/wrong-hash persistent entries reject and recompute from authorized source, while unavailable source yields explicit failure. Clear/shutdown/upgrades preserve audit records and release owned resources.

## FR-TCS-151 Deliver explicit VS Code and VS2022 language-service capabilities

Provide VS Code extension and VS2022 VSIX as clients of the shared engine, with explicit capability/version/platform matrix for syntax highlighting, diagnostics, code suggestions/completion and refactorings. Every supported cell has observable behavior and every unsupported cell is explicitly reported; installation alone is not feature support. Completion requires a frozen nonempty mandatory capability/lane/transition set covering the promised product feature, not an empty or all-unsupported matrix. Each of the two promised editor products must have mandatory highlighting/completion/refactoring lanes; a debugging-complete claim needs at least one actual end-to-end supported debugging lane, and each distribution type needs its named mandatory lifecycle transitions. Required but unsupported cells remain pending, never pass evidence.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Provide VS Code and VS2022 clients of the shared engine with a frozen nonempty version/platform/capability matrix covering highlighting, semantic tokens, diagnostics, completion, hover, signature help, definition, references, formatting, and checked refactoring/rename. Each supported cell has an observable result tied to the current document/view; unavailable capabilities decline explicitly. Both products retain mandatory highlighting, completion and refactoring, and debugging/release claims retain the mandatory end-to-end and lifecycle cells specified by their requirements. Installing, advertising or relabeling a required capability as unsupported is not pass evidence.
- [ ] Refactorings and editor-side edits use versioned source/AST/context identities and the same checked transformation/rename contracts as the shared engine. Preserve undo/redo, multi-document UI conflict visibility and dirty text; never claim arbitrary multi-file TCSP atomicity.
- [ ] Cross-editor lifecycle includes connect/disconnect/restart/reload, concurrent clients, settings/workspace changes and failure recovery. Feature UI must be keyboard-accessible, expose accessible labels/status and keep performance within the declared acceptance workload budgets.

## FR-TCS-152 Integrate debugging only for explicitly supported source-mapped lanes

Debugging support is conditional on explicit editor/platform/runtime/toolchain capability entries and verified original-TCS→generated-C#/IL/PDB source maps. Unsupported lanes fail clearly rather than advertising breakpoints/stepping that cannot be honored. Completion requires a frozen nonempty mandatory capability/lane/transition set covering the promised product feature, not an empty or all-unsupported matrix. Each of the two promised editor products must have mandatory highlighting/completion/refactoring lanes; a debugging-complete claim needs at least one actual end-to-end supported debugging lane, and each distribution type needs its named mandatory lifecycle transitions. Required but unsupported cells remain pending, never pass evidence.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Debugging support is conditional on explicit editor/platform/runtime/toolchain capability entries and verified original-TCS→generated-C#/IL/PDB source maps. Unsupported lanes fail clearly rather than advertising breakpoints/stepping that cannot be honored. Completion requires a frozen nonempty mandatory capability/lane/transition set covering the promised product feature, not an empty or all-unsupported matrix. Each of the two promised editor products must have mandatory highlighting/completion/refactoring lanes; a debugging-complete claim needs at least one actual end-to-end supported debugging lane, and each distribution type needs its named mandatory lifecycle transitions. Required but unsupported cells remain pending, never pass evidence.
- [ ] Support breakpoint binding/unbinding, hit locations, step-in/over/out, stack/source navigation and scope-aware variable evaluation at correct original TCS spans, preserving generated-code provenance. Treat conditional/exception/function breakpoints and EnC as separately explicit supported or unsupported capabilities.
- [ ] Debug attach/launch/cancel/stop/restart and source-change races preserve ownership and clean up only owned sessions/processes; no debugger execution occurs before authorized validation/isolation prerequisites.

## FR-TCS-153 Use Microsoft command-line parsing and common repository conventions everywhere

All repository CLI entry points use Microsoft's System.CommandLine framework through a common documented command/options/validation/async-cancellation/help/exit/diagnostic methodology; inventory every CLI, including maintenance/validation tools, not only public alpha commands.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] All repository CLI entry points use Microsoft's System.CommandLine framework through a common documented command/options/validation/async-cancellation/help/exit/diagnostic methodology; inventory every CLI, including maintenance/validation tools, not only public alpha commands.
- [ ] Adopt one repository-wide coding methodology/style and enforce it through shared configuration/analyzers/formatting/contribution guidance, covering product, tools and tests with documented narrowly reviewed exceptions.
- [ ] Preserve documented CLI compatibility or explicitly version and review any breaking command/option/output change; preserve public/library diagnostic semantics and bounded noninteractive execution.

## FR-TCS-154 Freeze a complete binary and distribution contract before release

Maintain one complete feature→binary/package→delivery-channel map aligned with Microsoft's documented compiler/library/.NET-tool/MSBuild/IDE distribution roles: Core/compiler/workspace APIs, CLI tools, MSBuild integration, one shared LSP/MCP host with optional thin launchers, VSCode extension and VS2022VSIX. Identify required runtime/content, package/assembly IDs, ownership and dependency edges; no undocumented service/installer is inferred. Completion requires a frozen nonempty mandatory capability/lane/transition set covering the promised product feature, not an empty or all-unsupported matrix. Each of the two promised editor products must have mandatory highlighting/completion/refactoring lanes; a debugging-complete claim needs at least one actual end-to-end supported debugging lane, and each distribution type needs its named mandatory lifecycle transitions. Required but unsupported cells remain pending, never pass evidence.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Maintain one complete feature→binary/package→delivery-channel map aligned with Microsoft's documented compiler/library/.NET-tool/MSBuild/IDE distribution roles: Core/compiler/workspace APIs, CLI tools, MSBuild integration, one shared LSP/MCP host with optional thin launchers, VSCode extension and VS2022VSIX. Identify required runtime/content, package/assembly IDs, ownership and dependency edges; no undocumented service/installer is inferred. Completion requires a frozen nonempty mandatory capability/lane/transition set covering the promised product feature, not an empty or all-unsupported matrix. Each of the two promised editor products must have mandatory highlighting/completion/refactoring lanes; a debugging-complete claim needs at least one actual end-to-end supported debugging lane, and each distribution type needs its named mandatory lifecycle transitions. Required but unsupported cells remain pending, never pass evidence.
- [ ] Before release qualification, freeze exact API/schema/protocol/cache formats, versioning/compatibility policy, supported OS/architecture/editor/runtime matrix and distribution ownership. Required matrix values cannot be placeholders; absent rows are unsupported, not assumed supported.
- [ ] Publish the required library, tool, MSBuild and editor packages with matching symbols/sources, SBOM, third-party licenses/notices, provenance, reproducible identity and checksums. Verify signatures where the lane requires them, exact artifact/source parity, and no dependency or feed substitution. Retain applicable third-party Roslyn licensing. This requirement is not permission to publish now.

## FR-TCS-155 Validate complete installation and update lifecycles per distribution lane

For every declared library/tool/MSBuild/host/editor distribution lane, define and verify supported install, upgrade, repair, rollback and uninstall behavior with exact version/configuration/cache compatibility and user-data preservation rules; unsupported operations are explicit, not silently claimed. Completion requires a frozen nonempty mandatory capability/lane/transition set covering the promised product feature, not an empty or all-unsupported matrix. Each of the two promised editor products must have mandatory highlighting/completion/refactoring lanes; a debugging-complete claim needs at least one actual end-to-end supported debugging lane, and each distribution type needs its named mandatory lifecycle transitions. Required but unsupported cells remain pending, never pass evidence.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] For each mandatory supported library/tool/MSBuild/host/editor distribution lane verify install, upgrade (including interruption and rollback), repair, downgrade rejection and uninstall; exercise its documented offline behavior and source/settings/cache ownership and compatibility. Freeze a nonempty feature/lane/transition set and verify every mandatory cell. Unsupported states give an explicit outcome and do not satisfy a mandatory cell. Both editors retain mandatory highlighting, completion and refactoring; a debugging-complete claim requires an executed end-to-end supported debugging lane.
- [ ] Uninstall removes only owned package/extension/host resources and does not erase project sources, unrelated tools or independent audit data. Concurrent editors and hosts honor lifecycle ownership and explicit restart requirements.

## FR-TCS-156 Make performance acceptance measurable across cold and warm workflows

Before a performance acceptance claim, freeze a versioned workload/budget artifact with concrete corpus identities and sizes, hardware/OS/runtime/toolchain, operation inputs, cold/warm cache definitions, warmup/sample counts, p50/p95/max latency, peak memory/CPU/queue limits and numerical pass thresholds for parse/query/edit/watcher/completion/debug workflows. Missing numbers/configuration fail the gate; no invented historical target is recovered from the roadmap.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Before a performance acceptance claim, freeze a versioned workload/budget artifact with concrete corpus identities and sizes, hardware/OS/runtime/toolchain, operation inputs, cold/warm cache definitions, warmup/sample counts, p50/p95/max latency, peak memory/CPU/queue limits and numerical pass thresholds for parse/query/edit/watcher/completion/debug workflows. Missing numbers/configuration fail the gate; no invented historical target is recovered from the roadmap.
- [ ] Cache/monitor improvements must preserve identical correctness/freshness/diagnostics and show measured reparse/recompute work reduction for unchanged/small-change workflows. Report absolute and comparative observations with noise/environment limits, never extrapolate unmeasured hardware speedups.

## FR-TCS-157 Expose complete normative traceability and artifact requirement identities

Expose each normative behavior's linked FR outcome, TR contract, TEST validation definition and applicable durable evidence identities. Requirements lacking downstream TEST/evidence and TESTs lacking linked FR/TR are explicitly incomplete, never silently dropped or counted as satisfied. Pending defined-but-unexecuted evidence stays pending; a definition-only catch-up may enumerate the incomplete evidence without passing the implementation/publication gate.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Expose each normative behavior's linked FR outcome, TR contract, TEST validation definition and applicable durable evidence identities. Requirements lacking downstream TEST/evidence and TESTs lacking linked FR/TR are explicitly incomplete, never silently dropped or counted as satisfied. Pending defined-but-unexecuted evidence stays pending; a definition-only catch-up may enumerate the incomplete evidence without passing the implementation/publication gate.
- [ ] Every fixture and benchmark artifact lists all applicable authoritative FR/TR/TEST IDs and resolves them to its actual normative behavior, not merely any existing ID. Reject missing, duplicate, unresolved, stale or wrong-scope links as traceability defects; synchronized counts or schema-valid artifact shape alone do not establish correct coverage.

## FR-TCS-158 Run Meziantou Analyzer in every C# project

Every TCS/2 repository C# project uses Meziantou.Analyzer in its actual supported build, including product, libraries, CLI, test, integration and maintenance projects.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] An independently checked inventory accounts for every repository C# project and supported compilation lane, including projects not in the solution and new projects. Every lane actually loads the pinned Meziantou.Analyzer assembly; a package declaration alone does not count.
- [ ] The analyzer runs during the normal build and CI gates, with one effective reviewed rule/severity policy. Missing, bypassed or blanket-disabled analysis fails the gate; any necessary rule-specific exception has a justification and review.
- [ ] Analyzer assets are build-time only; analysis does not introduce an analyzer runtime dependency into shipping packages.

## FR-TCS-159 Keep one implementation for each shared code behavior

Apply Don't Repeat Yourself (DRY) to all maintained TCS/2 code. Consolidate duplicate knowledge and behavior in one owner, extracting shared libraries when multiple consumers need the same contract.
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Inventory intentional and accidental duplication across maintained code, including production, tools, tests, build and scripts. Each verified duplicate behavior has one authoritative implementation, with consumers routed to it; cross-component sharing uses a shared library where appropriate.
- [ ] Consolidation preserves existing public API, CLI, protocol, wire, diagnostics and observable behavior unless a separately approved requirement changes them. No dependency cycle or host-specific dependency leaks into a lower layer.
- [ ] Document any unavoidable independent implementation, such as a true test oracle or required upstream provenance, with its reason and boundary. Similar text alone does not justify merging distinct behavior, and the implementation under test must not become its own oracle.

