# Technical Requirements (QBrain.AI)

## TR-MCP-TRIAGE-004

**TR-MCP-TRIAGE-004** — Placeholder requirement backfilled for TODO link TR-MCP-TRIAGE-004.
**Status:** pending
Scope: layer-1+

## TR-TCS-ALIAS-001

**Tokenizer-gated aliases** — Aliases and shorthands require reproduced positive token gain under portable o200k_base and cl100k_base profiles or explicit opt-in model:<id> profiles.
**Covered by:** FR: FR-TCS-001, FR-TCS-071; TEST: TEST-TCS-009, TEST-TCS-010, TEST-TCS-086
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Portable aliases are allowed only when pinned o200k_base and cl100k_base counts prove the alias is token-positive for every declared portable fixture.
- [ ] Model-specific aliases require an explicit model:<id> profile and never change portable canonical output.
- [ ] Alias rejection emits a stable diagnostic code from the normative registry.

## TR-TCS-API-001

**Public .NET API contract** — The production library must expose immutable document, artifact, context, sidecar, result, diagnostic, option, and engine contracts for TCS/2 document operations.
**Covered by:** FR: FR-TCS-009, FR-TCS-074, FR-TCS-075, FR-TCS-078, FR-TCS-079, FR-TCS-082, FR-TCS-142, FR-TCS-154; TEST: TEST-TCS-012, TEST-TCS-013, TEST-TCS-014, TEST-TCS-016, TEST-TCS-026, TEST-TCS-052, TEST-TCS-089, TEST-TCS-090, TEST-TCS-093, TEST-TCS-094, TEST-TCS-097, TEST-TCS-157, TEST-TCS-169
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The API exposes TcsDocumentKind, TcsCompactProfile, and async engine methods for Classify, Parse, Emit, Canonicalize, and Reconstruct.
- [ ] Expected input failures are represented as structured diagnostics without throwing.
- [ ] Public API compatibility is guarded by tests or snapshots before package creation.

## TR-TCS-CANON-001

**Canonical text format** — Canonical TCS documents use UTF-8 without BOM, LF, two-space indentation, no tabs, canonical visibility, and canonical modifier ordering.
**Covered by:** FR: FR-TCS-002, FR-TCS-009, FR-TCS-038, FR-TCS-039, FR-TCS-040; TEST: TEST-TCS-001, TEST-TCS-002, TEST-TCS-003, TEST-TCS-012, TEST-TCS-013, TEST-TCS-014, TEST-TCS-016, TEST-TCS-026, TEST-TCS-052, TEST-TCS-053, TEST-TCS-054, TEST-TCS-055
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Canonical compact structural bytes outside grammar-defined C# payloads are UTF-8 without BOM, use LF and two ASCII spaces per nesting level, and contain no structural tabs or trailing spaces. Payload extent and permitted normalization follow D01.1 and the selected profile. A structural separator cannot be relabeled as payload. (evidence: src/Tcs2.Core/Tcs2Engine.cs; docs/rfc/TCS2-Draft-RFC-0.2.md; tests/Tcs2.Core.Tests/Tcs2EngineClassificationTests.cs; tools/Tcs2.ReferenceHarness/TcsProjectionChecks.cs; repository validator 1234/0/0)
- [ ] Visibility and modifier ordering is deterministic for all supported declarations and members. (evidence: src/Tcs2.Core/Tcs2Engine.cs FormatCanonicalCSharpDeclarationModifiers/TryReadCanonicalModifiers; FX-TCS-CANON-001; EmitCSharpSourceToAstCanonicalizesDeclarationModifierOrderWithoutChangingExpressionBodies; artifacts/PLAN-TCS2-019-slice-184-2026-09-04.md)
- [ ] Re-emitting a canonical document produces byte-identical canonical output. (evidence: tools/Tcs2.ReferenceHarness/TcsProjectionChecks.cs; all 25 executable SIG/AST conversion fixtures; completed TXT deterministic sidecar/reconstruction evidence; ReferenceHarness 1234/0/0)

## TR-TCS-CLI-001

**CLI command and exit-code contract** — The TCS/2 CLI must define stable commands, options, stream behavior, diagnostic formats, and exit codes for automation-safe operation.
**Covered by:** FR: FR-TCS-010, FR-TCS-064, FR-TCS-068, FR-TCS-078, FR-TCS-080, FR-TCS-081, FR-TCS-142, FR-TCS-153; TEST: TEST-TCS-015, TEST-TCS-016, TEST-TCS-079, TEST-TCS-083, TEST-TCS-093, TEST-TCS-095, TEST-TCS-052, TEST-TCS-096, TEST-TCS-157, TEST-TCS-168
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Commands tcs2 classify, validate, emit, canonicalize, and reconstruct are documented and tested. (evidence: docs/guides/Production-API-and-CLI-Contract.md; src/Tcs2.Tool/Program.cs; tests/Tcs2.Tool.Tests/Tcs2CliSubprocessTests.cs; Tool Debug 329/329)
- [ ] Exit codes are stable: 0 success, 2 usage, 3 I/O, 4 validation or conformance rejection, 70 unexpected internal failure. (evidence: src/Tcs2.Tool/Program.cs; HelpListsStableAutomationCommandsAndExitCodes; subprocess failure-path tests; Tool Debug 329/329)
- [ ] Text diagnostics and schema-valid JSON diagnostics are written to stderr. (evidence: src/Tcs2.Tool/Program.cs WriteDiagnosticsAsync; spec/schemas/diagnostics.schema.json; JsonDiagnosticsMatchPublishedSchema; every existing CLI diagnostic assertion validates the envelope; Tool Debug 329/329)

## TR-TCS-COMPAT-001

**Versioning and compatibility** — The RFC defines version fields, compatibility rules, deferred features, and rejection behavior for unsupported profiles or schema versions.
**Covered by:** FR: FR-TCS-001, FR-TCS-007, FR-TCS-083, FR-TCS-087, FR-TCS-104; TEST: TEST-TCS-009, TEST-TCS-010, TEST-TCS-011, TEST-TCS-098, TEST-TCS-102, TEST-TCS-119
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] RFC 0.2 defines version fields, compatibility rules, and behavior for unsupported versions, profiles, document kinds, and schema revisions.
- [ ] Deferred features are named with rejection or non-normative status so implementers do not infer support.

## TR-TCS-CONTEXT-001

**Canonical context and hashing** — Context files are canonical JSON and content identifiers use sha256:<base64url-no-padding> over canonical bytes.
**Covered by:** FR: FR-TCS-005, FR-TCS-044, FR-TCS-083, FR-TCS-087, FR-TCS-097, FR-TCS-098, FR-TCS-099, FR-TCS-100, FR-TCS-103; TEST: TEST-TCS-004, TEST-TCS-006, TEST-TCS-008, TEST-TCS-059, TEST-TCS-098, TEST-TCS-102, TEST-TCS-112, TEST-TCS-086, TEST-TCS-113, TEST-TCS-114, TEST-TCS-115, TEST-TCS-118
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Context JSON canonicalization uses a specified deterministic algorithm and content identifiers use sha256:<base64url-no-padding> over canonical bytes.
- [ ] Context lifecycle records usings, aliases, sidecars, symbol descriptors, benchmark metadata, and profile metadata with stable schemas.
- [ ] Context-backed using elision reconstructs structurally equivalent C# or rejects with a stable diagnostic.

## TR-TCS-CSRC-001

**Pure C# document classifier and source mode** — TCS/2 document classification must treat files with a TCS header as compact TCS, files with a TCSP header as patches, and otherwise parse the input as an idiomatic C# compilation unit using Roslyn-compatible rules. Pure C# mode must not permit embedded compact TCS syntax outside C# comments or strings.
**Covered by:** FR: FR-TCS-008, FR-TCS-009, FR-TCS-016, FR-TCS-017, FR-TCS-018, FR-TCS-019, FR-TCS-084, FR-TCS-085, FR-TCS-086, FR-TCS-088, FR-TCS-089, FR-TCS-116, FR-TCS-117, FR-TCS-118, FR-TCS-119, FR-TCS-120, FR-TCS-121, FR-TCS-122, FR-TCS-123, FR-TCS-124, FR-TCS-125, FR-TCS-126, FR-TCS-127, FR-TCS-130, FR-TCS-140; TEST: TEST-TCS-012, TEST-TCS-013, TEST-TCS-026, TEST-TCS-014, TEST-TCS-016, TEST-TCS-052, TEST-TCS-030, TEST-TCS-031, TEST-TCS-032, TEST-TCS-033, TEST-TCS-099, TEST-TCS-100, TEST-TCS-101, TEST-TCS-103, TEST-TCS-104, TEST-TCS-131, TEST-TCS-132, TEST-TCS-133, TEST-TCS-134, TEST-TCS-135, TEST-TCS-136, TEST-TCS-137, TEST-TCS-138, TEST-TCS-139, TEST-TCS-037, TEST-TCS-140, TEST-TCS-141, TEST-TCS-142, TEST-TCS-145, TEST-TCS-155
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The grammar defines a pure C# source document alternative that has no required TCS header.
- [ ] The classifier rejects mixed compact TCS and idiomatic C# declaration syntax in one document.
- [ ] Pure C# source mode participates in hashing, diagnostics, fixture manifests, and benchmark manifests without requiring compact TCS conversion.
- [ ] Source-generator validation records parse options, references, analyzer config, AdditionalTexts, generator identity, diagnostics, generated-source hashes, and no-op C# round-trip identity evidence.
- [ ] Pinned public-baseline project context records SDK request and resolution, MSBuild globals, locked restore and audit state, target framework, source documents, project and metadata references, analyzers, generators, analyzer configs, AdditionalTexts, parse options, compilation options, and workspace diagnostics using machine-independent normalized identities.
- [ ] The primary public-baseline evaluation records and uses the currently selected TCS/2 toolchain identity while preserving the external source global.json request and immutable repository bytes; prior evaluated identities remain upgrade-delta evidence.
- [ ] Pinned public-baseline replay executes only the exact hashed analyzer, analyzer-dependency, and generator allowlist from the current-toolchain project context in a finite-timeout disposable child; it records canonical analyzer/generator identities, diagnostics, generated-source hint names and exact hashes, explicit zero-output and zero-AdditionalText results, source immutability, and zero residue.

## TR-TCS-DIAG-001

**Structured diagnostics** — Diagnostics have stable code, severity, phase, location or anchor, message, expected value, and actual value fields.
**Covered by:** FR: FR-TCS-002, FR-TCS-004, FR-TCS-007, FR-TCS-009, FR-TCS-010, FR-TCS-065, FR-TCS-066, FR-TCS-067, FR-TCS-068; TEST: TEST-TCS-001, TEST-TCS-002, TEST-TCS-003, TEST-TCS-007, TEST-TCS-010, TEST-TCS-011, TEST-TCS-012, TEST-TCS-013, TEST-TCS-014, TEST-TCS-016, TEST-TCS-026, TEST-TCS-052, TEST-TCS-015, TEST-TCS-080, TEST-TCS-081, TEST-TCS-082, TEST-TCS-083
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A normative diagnostics registry assigns unique stable codes, severity, phase, and message templates for all rejection classes. (evidence: docs/rfc/TCS2-Draft-RFC-0.2.md section 13; tools/Tcs2.ReferenceHarness/Program.cs RequiredDiagnosticCodes; artifacts/PLAN-TCS2-019-slice-185-2026-09-04.md)
- [ ] Diagnostic schema requires code, severity, phase, message, expected, actual, and either source location or anchor. (evidence: spec/schemas/diagnostics.schema.json; src/Tcs2.Core/TcsDiagnostic.cs; src/Tcs2.Tool/Program.cs; JsonDiagnosticsMatchPublishedSchema; ReferenceHarness 1260/0/0)
- [ ] Documentation, schemas, fixtures, and troubleshooting use the same diagnostic code for each condition. (evidence: docs/guides/Troubleshooting-and-Security.md; docs/guides/Production-API-and-CLI-Contract.md; spec/fixtures/fixture-manifest.json; exact fixture hashes; artifacts/PLAN-TCS2-019-slice-185-2026-09-04.md)

## TR-TCS-DOC-001

**Documentation projection and synchronization contract** — TCS/2 documentation must be generated or synchronized from authoritative MCP requirements, RFC, schemas, fixtures, diagnostics, benchmarks, and limitations so no public guide or projection contradicts the current contract.
**Covered by:** FR: FR-TCS-007, FR-TCS-068, FR-TCS-153, FR-TCS-157; TEST: TEST-TCS-010, TEST-TCS-011, TEST-TCS-083, TEST-TCS-168, TEST-TCS-173
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Requirements projections under docs/requirements and docs/Project/wiki match live MCP FR/TR/TEST records and mapping counts. (evidence: docs/requirements; docs/Project/wiki; artifacts/PLAN-TCS2-015-traceability-report-2026-07-10.md)
- [ ] Guides reference RFC clauses, fixture IDs, diagnostics, and known limitations instead of duplicating divergent normative rules. (evidence: docs/guides; docs/rfc/TCS2-Draft-RFC-0.2.md; artifacts/PLAN-TCS2-015-walkthroughs-2026-07-10.md)
- [ ] GraphRAG ingests only canonical current sources and cited queries retrieve core protocol decisions. (evidence: artifacts/PLAN-TCS2-015-graphrag-2026-07-10.md; docs/guides/GraphRAG-Query-Acceptance.md)

## TR-TCS-ESCAPE-001

**Typed C# escapes** — Typed escapes provide complete C# coverage for constructs not compactly represented by the current TCS grammar.
**Covered by:** FR: FR-TCS-002, FR-TCS-023, FR-TCS-048, FR-TCS-049, FR-TCS-050, FR-TCS-051, FR-TCS-052, FR-TCS-056, FR-TCS-057, FR-TCS-058; TEST: TEST-TCS-001, TEST-TCS-002, TEST-TCS-003, TEST-TCS-037, TEST-TCS-063, TEST-TCS-064, TEST-TCS-065, TEST-TCS-066, TEST-TCS-067, TEST-TCS-071, TEST-TCS-072, TEST-TCS-073
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Typed C# escapes identify the Roslyn kind, expected syntactic role, payload boundary, and validation rule.
- [ ] Escapes provide complete first-release C# coverage for unsupported compact syntax without enabling untyped raw blobs.

## TR-TCS-FIXTURE-001

**Executable fixture manifest contract** — TCS/2 fixtures must be executable directory cases with explicit artifact kind, operation, input/base/context/expected artifacts, exact hashes, diagnostics, requirement links, RFC clause links, tokenizer metadata, and measured counts.
**Covered by:** FR: FR-TCS-006, FR-TCS-072, FR-TCS-084, FR-TCS-085, FR-TCS-086, FR-TCS-088, FR-TCS-089, FR-TCS-090, FR-TCS-091, FR-TCS-092, FR-TCS-093, FR-TCS-094, FR-TCS-095, FR-TCS-096, FR-TCS-119, FR-TCS-121, FR-TCS-128, FR-TCS-140, FR-TCS-142, FR-TCS-157; TEST: TEST-TCS-001, TEST-TCS-002, TEST-TCS-007, TEST-TCS-009, TEST-TCS-010, TEST-TCS-013, TEST-TCS-026, TEST-TCS-087, TEST-TCS-099, TEST-TCS-100, TEST-TCS-101, TEST-TCS-103, TEST-TCS-104, TEST-TCS-105, TEST-TCS-106, TEST-TCS-107, TEST-TCS-108, TEST-TCS-109, TEST-TCS-110, TEST-TCS-111, TEST-TCS-134, TEST-TCS-136, TEST-TCS-143, TEST-TCS-155, TEST-TCS-157, TEST-TCS-173
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Fixture manifests distinguish document input, converter input, patch input, expected artifact, diagnostic artifact, benchmark artifact, and sidecar artifact without inference from profile alone.
- [ ] Every fixture hash is computed from exact bytes of the referenced artifact and validation fails on mismatch.
- [ ] TCSP fixtures include concrete base snapshots, anchor maps, context, expected output, and rollback expectations.

## TR-TCS-GRAMMAR-001

**Complete deterministic grammar contract** — TCS/2 must publish complete deterministic TCS and TCSP grammar productions, lexical terminals, delimiter rules, document classification rules, and rejection conditions for all first-release public document kinds.
**Covered by:** FR: FR-TCS-002, FR-TCS-006, FR-TCS-024, FR-TCS-025, FR-TCS-026, FR-TCS-027, FR-TCS-028, FR-TCS-029, FR-TCS-030, FR-TCS-031, FR-TCS-032, FR-TCS-033, FR-TCS-034, FR-TCS-035, FR-TCS-036, FR-TCS-037, FR-TCS-039, FR-TCS-041, FR-TCS-042, FR-TCS-043, FR-TCS-045, FR-TCS-046, FR-TCS-047, FR-TCS-048, FR-TCS-049; TEST: TEST-TCS-001, TEST-TCS-002, TEST-TCS-003, TEST-TCS-007, TEST-TCS-009, TEST-TCS-010, TEST-TCS-013, TEST-TCS-026, TEST-TCS-038, TEST-TCS-039, TEST-TCS-040, TEST-TCS-041, TEST-TCS-042, TEST-TCS-043, TEST-TCS-044, TEST-TCS-045, TEST-TCS-046, TEST-TCS-047, TEST-TCS-048, TEST-TCS-049, TEST-TCS-050, TEST-TCS-051, TEST-TCS-054, TEST-TCS-056, TEST-TCS-057, TEST-TCS-058, TEST-TCS-060, TEST-TCS-061, TEST-TCS-062, TEST-TCS-063, TEST-TCS-064
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] RFC 0.2 defines cs, tcs, and tcsp document classification before parsing, including UTF-8 BOM handling and header recognition.
- [ ] The EBNF defines all terminals, delimiters, expression boundaries, anchors, comments, and rejection conditions needed for a clean-room parser.
- [ ] Every grammar production and every rejection condition is referenced by at least one executable fixture.

## TR-TCS-LIMIT-001

**Bounded parsing and resource limits** — The production parser, emitter, reconstruction engine, and CLI must enforce fail-closed size, nesting, diagnostic-count, timeout, and cancellation limits for untrusted inputs.
**Covered by:** FR: FR-TCS-009, FR-TCS-010, FR-TCS-064, FR-TCS-076, FR-TCS-077, FR-TCS-078, FR-TCS-079, FR-TCS-081, FR-TCS-115, FR-TCS-120, FR-TCS-142, FR-TCS-156; TEST: TEST-TCS-012, TEST-TCS-013, TEST-TCS-014, TEST-TCS-016, TEST-TCS-026, TEST-TCS-052, TEST-TCS-015, TEST-TCS-079, TEST-TCS-091, TEST-TCS-092, TEST-TCS-093, TEST-TCS-094, TEST-TCS-083, TEST-TCS-096, TEST-TCS-130, TEST-TCS-135, TEST-TCS-157, TEST-TCS-171
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Default limits are enforced by the library and surfaced through deterministic diagnostics or cancellation. (evidence: tests/Tcs2.Core.Tests/Tcs2ResourceLimitTests.cs; tests/Tcs2.Core.Tests/Tcs2ResourceLimitClosureTests.cs; tests/Tcs2.Tool.Tests/Tcs2CliSubprocessTests.cs)
- [ ] Options may lower limits, and raising limits requires explicit caller configuration. (evidence: src/Tcs2.Core/Tcs2Limits.cs; src/Tcs2.Core/Tcs2ParseOptions.cs; src/Tcs2.Core/Tcs2EmitOptions.cs; src/Tcs2.Core/Tcs2ReconstructionRequest.cs; src/Tcs2.Tool/Program.cs)
- [ ] Malformed or adversarial inputs cannot force unbounded memory, stack, diagnostics, or runtime growth in validation tests. (evidence: artifacts/PLAN-TCS2-019-slice-179-2026-09-03.md; artifacts/PLAN-TCS2-019-slice-180-2026-09-03.md; tests/Tcs2.Core.Tests/Tcs2ResourceLimitTests.cs; tests/Tcs2.Core.Tests/Tcs2ResourceLimitClosureTests.cs; tests/Tcs2.Tool.Tests/Tcs2CliSubprocessTests.cs)

## TR-TCS-LSP-001

**Dual-transport host** — One TCS/2 host process MUST expose LSP and MCP over separate transports against one LanguageEngine. The engine MUST NOT be coupled to one editor host.
**Covered by:** FR: FR-TCS-011, FR-TCS-012, FR-TCS-143, FR-TCS-149, FR-TCS-150, FR-TCS-151, FR-TCS-154, FR-TCS-155, FR-TCS-156; TEST: TEST-TCS-017, TEST-TCS-018, TEST-TCS-021, TEST-TCS-022, TEST-TCS-158, TEST-TCS-159, TEST-TCS-160, TEST-TCS-162, TEST-TCS-163, TEST-TCS-161, TEST-TCS-164, TEST-TCS-165, TEST-TCS-166, TEST-TCS-169, TEST-TCS-170, TEST-TCS-171
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] LSP stdio (or documented LSP transport) and MCP stdio or loopback HTTP/SSE are both implemented against the same engine instance.
- [ ] Engine types compile and are tested without a VS Code assembly reference.
- [ ] Document selectors include headerless cs, compact tcs2 header, and tcsp.

## TR-TCS-LSP-002

**Rest commit then incremental analysis; TCSP fail-closed** — MCP publications commit rest state; changed document/context dependencies trigger incremental extraction. Prepublication no-op is distinct from identical-content publication. TCSP precommit rejection causes no publication/extraction; postcommit cancellation retains the accepted D04 receipt.
**Covered by:** FR: FR-TCS-011, FR-TCS-012, FR-TCS-145, FR-TCS-146, FR-TCS-151, FR-TCS-152; TEST: TEST-TCS-017, TEST-TCS-018, TEST-TCS-021, TEST-TCS-022, TEST-TCS-158, TEST-TCS-159, TEST-TCS-160, TEST-TCS-162, TEST-TCS-163, TEST-TCS-161, TEST-TCS-166, TEST-TCS-167
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] A changed MCP publication advances rest revision and extracts only affected documents/dependencies; identical complete publication advances revision/receipt/audit without extraction/tests, while verified prepublication no-op retains revision.
- [ ] Every TCSP precommit stale/malformed/assertion/ambiguity/conflict/context/candidate/cancellation rejection causes no rest publication, extraction, committed audit or test dispatch.
- [ ] Full solution re-extract is not the default on a single-document rest commit.

## TR-TCS-LSP-003

**In-process Tcs2.Analysis adapted from lurp** — Tcs2.Analysis MUST be in-process, adapted from lurp algorithms (not clean-room, not a git fork or lurp package). Strategy router sends analysis to MCP query tools and selected LSP symbol requests. Analysis never applies edits. Freshness is on every analysis-backed query.
**Covered by:** FR: FR-TCS-011, FR-TCS-013, FR-TCS-143, FR-TCS-144, FR-TCS-146, FR-TCS-149, FR-TCS-150, FR-TCS-151, FR-TCS-156; TEST: TEST-TCS-017, TEST-TCS-018, TEST-TCS-021, TEST-TCS-022, TEST-TCS-158, TEST-TCS-159, TEST-TCS-160, TEST-TCS-162, TEST-TCS-163, TEST-TCS-019, TEST-TCS-020, TEST-TCS-172, TEST-TCS-161, TEST-TCS-164, TEST-TCS-165, TEST-TCS-166, TEST-TCS-171
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] No ProjectReference or PackageReference to package id lurp.
- [ ] Adapted extract/capsule/impact types cite lurp source file plus algorithm in comments or NOTICE.
- [ ] IAnalysisResultRouter sends catalog queries to analysis handlers and does not send live publishDiagnostics through analysis.
- [ ] Every analysis-backed MCP result carries D06's complete requested/analyzed view, rest/environment and freshness metadata, even when empty/unavailable. LSP symbol routes use separately negotiated correlated tcs2AnalysisMetadata v1 notifications while preserving standard result shapes; no ambiguous single freshness flag replaces those identities.

## TR-TCS-LSP-004

**TCS extractor fact schema and identity** — Tcs2AstStrategy MUST emit the same fact schema as CSharpRoslynStrategy. Symbol ids MUST be language-qualified. TCSP and TXT MUST NOT be extracted as type catalogs.
**Covered by:** FR: FR-TCS-013, FR-TCS-144; TEST: TEST-TCS-018, TEST-TCS-019, TEST-TCS-020, TEST-TCS-021, TEST-TCS-158, TEST-TCS-159, TEST-TCS-160, TEST-TCS-172
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Compact TCS namespace/type/member facts use the same field names as C# facts.
- [ ] A TCS ns Acme id does not equal a C# namespace Acme id.
- [ ] Indexing a tcsp or txt document adds no type-catalog symbols.

## TR-TCS-LSP-005

**Git-diff audit log** — Every rest commit MUST be recorded as a git-format unified diff in an in-memory git (or git-compatible) audit store. didChange MUST NOT append an audit commit. Analysis snapshot prune MUST NOT prune audit.
**Covered by:** FR: FR-TCS-011, FR-TCS-145; TEST: TEST-TCS-017, TEST-TCS-018, TEST-TCS-021, TEST-TCS-022, TEST-TCS-158, TEST-TCS-159, TEST-TCS-160, TEST-TCS-162, TEST-TCS-163
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Every actual rest publication, including didSave and identical-content publication, has one independent audit record with base/result identity; changed content has standard unified diff, identical complete content an explicit empty diff. Verified prepublication no-op is not an audit commit.
- [ ] didChange without save adds no audit commit.
- [ ] Transient in-memory analysis and optional .tcs2/audit.git projection are not durable commit authority. The host's existing storage abstraction atomically persists the single-document result/object set and D04.10 receipt; record exact publication/revision association and retain independent audit history across process restart and analysis pruning. Reject before mutation if this guarantee is unavailable. A Git executable is optional for the projection. Use the approved scripting policy; this criterion prescribes no service, daemon, directory lock, installer, or new storage infrastructure.
- [ ] Analysis prune leaves audit commits intact.

## TR-TCS-LSP-006

**Coverage map and impacted test filter** — Coverage map MUST be seeded from analysis TestedBy and refreshed from runtime coverage. Impacted test filter is changed symbols intersect coverage. Skip count 0 is required to report pass. Stale coverage cannot report pass.
**Covered by:** FR: FR-TCS-014, FR-TCS-147, FR-TCS-148; TEST: TEST-TCS-023, TEST-TCS-024, TEST-TCS-025, TEST-TCS-162, TEST-TCS-163
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Static TestedBy seed is marked non-runtime provenance.
- [ ] Only successful validated collector output with exact matching source/environment/map identities may replace overlapping static provenance with runtime provenance; failed, stale or mismatched collection cannot replace a good map.
- [ ] Only a successful changed publication with continuous testing enabled, fresh matching selection and nonempty covering set dispatches impacted tests. For symbol S covered by A, run A and not unrelated B. Rejected/prepublication-no-op/identical-complete-publication/disabled/empty/stale branches follow D06 without dispatch.
- [ ] Stale map cannot yield testRunStatus=passed.

## TR-TCS-LSP-007

**MCP edit testFailures and testRunStatus** — MCP code-edit tools MUST always return testFailures (array) and testRunStatus. Agents MUST NOT infer pass from an empty failure list alone.
**Covered by:** FR: FR-TCS-011, FR-TCS-014, FR-TCS-148; TEST: TEST-TCS-017, TEST-TCS-018, TEST-TCS-021, TEST-TCS-022, TEST-TCS-158, TEST-TCS-159, TEST-TCS-160, TEST-TCS-162, TEST-TCS-163, TEST-TCS-023, TEST-TCS-024, TEST-TCS-025
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] On explicit tcs2.host-edit-result.v2 negotiation, every edit result contains testFailures, testRunStatus (passed, failed, uncovered, staleCoverage or notRun), coverageWarning, testRunReason, nullable structured testRunError {code,message}, and testRunErrors array of actual infrastructure errors {kind,code,message}. Apply D06.4 revision binding before failure precedence and preserve assertion failures separately.
- [ ] Actual failed impacted tests appear in testFailures with failed status only when their run/request revision and attested input evidence match the result view under D06 precedence. Retain R1 failures as R1 history; an R2 result must not attribute them to R2 and instead reports staleCoverage/revisionMismatch when matching evidence is missing.
- [ ] A changed result with fresh known coverage and zero selected covering tests returns testFailures=[] and testRunStatus=uncovered/noCoveringTests; an empty array in any other state is not evidence of pass.

## TR-TCS-LSP-008

**MCP edit coverageWarning** — Every MCP edit result includes D06 coverageWarning with exact changed-unit attribution, nullable unknown/no-change percent and recorded counts/message/severity. Known nonempty percentage is integer0..100; no fraction/string surrogate or stale invented percentage.
**Covered by:** FR: FR-TCS-011, FR-TCS-014, FR-TCS-147; TEST: TEST-TCS-017, TEST-TCS-018, TEST-TCS-021, TEST-TCS-022, TEST-TCS-158, TEST-TCS-159, TEST-TCS-160, TEST-TCS-162, TEST-TCS-163, TEST-TCS-023, TEST-TCS-024, TEST-TCS-025
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] coverageWarning has exactly percent(integer0..100 or null), coveredSpanCount(nonnegative integer or null when unknown), changedSpanCount(nonnegative integer), message and severity, with exact D06 rejected/no-change/known/unknown cases.
- [ ] Two independently derived changed units with one covered yield integer percent50 and severitywarning;0.5 or exact1/2 strings are not accepted wire alternatives.
- [ ] A known nonempty fully covered passing edit includes percent100/severityinfo; this attribution is not itself test-pass evidence. No-change instead uses null/0/0/info.
- [ ] Unknown/stale coverage does not invent a percentage: percent and coveredSpanCount null, positive known changedSpanCount retained, warning message Coverage unknown; no-change/rejected cases take D06's explicit earlier precedence.

## TR-TCS-MEASURE-001

**Reproducible token measurement** — Benchmarks record tokenizer profile, corpus input, canonical output, patch output, repair attempts, and token counts for reproducible token evidence.
**Covered by:** FR: FR-TCS-001, FR-TCS-006, FR-TCS-069, FR-TCS-070, FR-TCS-071, FR-TCS-072, FR-TCS-073, FR-TCS-127, FR-TCS-139, FR-TCS-157; TEST: TEST-TCS-009, TEST-TCS-010, TEST-TCS-001, TEST-TCS-002, TEST-TCS-007, TEST-TCS-013, TEST-TCS-026, TEST-TCS-084, TEST-TCS-085, TEST-TCS-086, TEST-TCS-087, TEST-TCS-088, TEST-TCS-101, TEST-TCS-142, TEST-TCS-154, TEST-TCS-173
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Benchmark manifests pin tokenizer package versions, vocabulary fingerprints, corpus inputs, canonical outputs, patch outputs, and measured counts.
- [ ] The portable syntax decision compares only the repaired keyword candidate and original sigil candidate under pinned o200k_base and cl100k_base.
- [ ] Input, output, and repair tokens are recorded for compiling, test-passing changes when model-observed repair evidence is claimed.

## TR-TCS-PACKAGE-001

**Reproducible package contract** — TCS/2 library and CLI artifacts must be reproducibly built, versioned, locally packable, and installable without publication during the implementation-readiness gate.
**Covered by:** FR: FR-TCS-009, FR-TCS-010, FR-TCS-074, FR-TCS-080, FR-TCS-082, FR-TCS-154, FR-TCS-155; TEST: TEST-TCS-012, TEST-TCS-013, TEST-TCS-014, TEST-TCS-016, TEST-TCS-026, TEST-TCS-052, TEST-TCS-015, TEST-TCS-089, TEST-TCS-095, TEST-TCS-097, TEST-TCS-169, TEST-TCS-170
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Central package management and lock files pin SDK, Roslyn, CLI, test, and packaging dependencies. (evidence: global.json; Directory.Packages.props; eight repository packages.lock.json artifacts; artifacts/PLAN-TCS2-019-slice-177-2026-08-22.md)
- [ ] Release build, local NuGet pack, local dotnet tool install, and smoke invocation pass without network-dependent publication. (evidence: artifacts/PLAN-TCS2-019-slice-177-2026-08-22.md; src/Tcs2.Tool/Tcs2.Tool.csproj)
- [ ] Package metadata identifies alpha status, repository provenance, and no production-support claim. (evidence: src/Tcs2.Tool/Tcs2.Tool.csproj; artifacts/PLAN-TCS2-019-slice-177-2026-08-22.md)

## TR-TCS-PARITY-001

**Independent bidirectional parity pipeline** — The parity harness shall build baseline and transformed programs in isolated directories and processes using an exact recorded Roslyn toolchain, references, analyzers, generators, parse options, compilation options, and runtime environment. The TCS/2 leg must use the public compiler, CLI, or SDK surface and must not satisfy parity through a test-only internal shortcut or by reusing baseline output.
**Covered by:** FR: FR-TCS-015, FR-TCS-090, FR-TCS-091, FR-TCS-092, FR-TCS-093, FR-TCS-094, FR-TCS-095, FR-TCS-096, FR-TCS-133, FR-TCS-134, FR-TCS-135, FR-TCS-136, FR-TCS-137, FR-TCS-138, FR-TCS-139, FR-TCS-141; TEST: TEST-TCS-027, TEST-TCS-028, TEST-TCS-029, TEST-TCS-105, TEST-TCS-106, TEST-TCS-107, TEST-TCS-108, TEST-TCS-109, TEST-TCS-110, TEST-TCS-111, TEST-TCS-148, TEST-TCS-149, TEST-TCS-150, TEST-TCS-151, TEST-TCS-152, TEST-TCS-153, TEST-TCS-084, TEST-TCS-085, TEST-TCS-087, TEST-TCS-088, TEST-TCS-154, TEST-TCS-156
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Forward cases compile an independent reference C# program and C# generated by the product from the TCS/2 AST as separate Roslyn compilations with separately hashed inputs and outputs.
- [ ] Reverse cases establish an upstream Microsoft baseline before converting Roslyn AST to TCS/2, then invoke the public TCS/2 toolchain to produce the comparison assembly.
- [ ] The harness records the exact Roslyn package version and official source commit, SDK and runtime versions, references, options, environment, input hashes, generated TCS/2 hash, generated C# hash, assembly hash, and oracle version.
- [ ] Baseline and transformed executions use deterministic environment controls, bounded timeouts, isolated working directories, and captured exit code, output streams, probe results, and exception observations.
- [ ] The harness detects circular oracles, shared build artifacts, missing manifest entries, changed source hashes, or an invocation that bypasses the public TCS/2 toolchain and fails closed.

## TR-TCS-PARITY-002

**Equivalence oracle taxonomy and normalization** — Each parity case shall declare a typed oracle appropriate to runtime, compile-only positive, negative diagnostic, emit and metadata, analyzer, source-generator, workspace, or debugging behavior. Normalization may remove only explicitly allowlisted nondeterminism and may never reduce a mismatch to a generic both-compiled or both-failed result.
**Covered by:** FR: FR-TCS-015, FR-TCS-133, FR-TCS-134, FR-TCS-135, FR-TCS-136, FR-TCS-137, FR-TCS-138, FR-TCS-141, FR-TCS-152; TEST: TEST-TCS-027, TEST-TCS-028, TEST-TCS-029, TEST-TCS-148, TEST-TCS-149, TEST-TCS-150, TEST-TCS-151, TEST-TCS-152, TEST-TCS-153, TEST-TCS-156, TEST-TCS-167
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Diagnostic parity compares diagnostic ID, severity, warning level, arguments, source span, path mapping, and relevant related locations after only documented normalization.
- [ ] Emit parity compares public symbol and API shape plus normalized PE metadata and method IL; ignored values such as MVIDs, timestamps, or document IDs are explicitly allowlisted and versioned.
- [ ] Runtime parity compares exit code, stdout, stderr, return or probe values, and exception type and message in separate child processes.
- [ ] Analyzer and generator parity compares generated source identity and content, diagnostics, analyzer results, and relevant tracked-step output under identical inputs and options.
- [ ] Cases without a valid oracle remain failing or pending with a reason and owner; skip, inconclusive, unsupported, or not-applicable outcomes are reported separately and never included in the passing denominator.

## TR-TCS-PATCH-001

**TCSP patch operations** — TCSP uses snapshot-local lower-base36 anchors, base hashes, preflight assertions, and atomic operations that reject stale, ambiguous, conflicting, or malformed patches.
**Covered by:** FR: FR-TCS-004, FR-TCS-006, FR-TCS-105, FR-TCS-106, FR-TCS-107, FR-TCS-108, FR-TCS-109, FR-TCS-110, FR-TCS-111, FR-TCS-112, FR-TCS-113, FR-TCS-114, FR-TCS-115; TEST: TEST-TCS-007, TEST-TCS-001, TEST-TCS-002, TEST-TCS-009, TEST-TCS-010, TEST-TCS-013, TEST-TCS-026, TEST-TCS-120, TEST-TCS-121, TEST-TCS-122, TEST-TCS-123, TEST-TCS-124, TEST-TCS-125, TEST-TCS-126, TEST-TCS-127, TEST-TCS-128, TEST-TCS-129, TEST-TCS-130
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] TCSP anchors are snapshot-local lowercase base36 identifiers assigned by a deterministic RFC-defined traversal.
- [ ] Every TCSP operation binds to an immutable base hash and rejects stale-base, malformed, ambiguous, conflicting, or failed assertion inputs before mutation.
- [ ] Patch application is atomic: failure leaves the target snapshot unchanged and emits a stable diagnostic.

## TR-TCS-PROFILE-001

**Profiles** — sig, ast, txt, and TCSP profiles define the first-release public interfaces and their fidelity guarantees.
**Covered by:** FR: FR-TCS-003, FR-TCS-009, FR-TCS-016, FR-TCS-021, FR-TCS-022, FR-TCS-023, FR-TCS-051, FR-TCS-052, FR-TCS-053, FR-TCS-054, FR-TCS-055, FR-TCS-056, FR-TCS-057, FR-TCS-058, FR-TCS-098, FR-TCS-125; TEST: TEST-TCS-004, TEST-TCS-005, TEST-TCS-006, TEST-TCS-012, TEST-TCS-013, TEST-TCS-014, TEST-TCS-016, TEST-TCS-026, TEST-TCS-052, TEST-TCS-030, TEST-TCS-035, TEST-TCS-036, TEST-TCS-037, TEST-TCS-066, TEST-TCS-067, TEST-TCS-068, TEST-TCS-069, TEST-TCS-070, TEST-TCS-071, TEST-TCS-072, TEST-TCS-073, TEST-TCS-086, TEST-TCS-113, TEST-TCS-140
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] RFC 0.2 distinguishes DocumentKind values cs, tcs, tcsp from CompactProfile values sig, ast, txt. (evidence: docs/rfc/TCS2-Draft-RFC-0.2.md; docs/guides/Production-API-and-CLI-Contract.md; tests/Tcs2.Core.Tests/Tcs2EngineClassificationTests.cs)
- [ ] Each compact profile defines input, output, context, fidelity, reconstruction, and rejection obligations. (evidence: docs/rfc/TCS2-Draft-RFC-0.2.md sections 6-8; docs/guides/Production-API-and-CLI-Contract.md; TEST-TCS-003/004/005/006 evidence; artifacts/PLAN-TCS2-019-slice-181-2026-09-03.md; artifacts/PLAN-TCS2-019-slice-183-2026-09-03.md; artifacts/PLAN-TCS2-019-slice-184-2026-09-04.md)
- [ ] TCSP is documented as a patch protocol/document kind, not as a compact source profile. (evidence: docs/rfc/TCS2-Draft-RFC-0.2.md; spec/grammar/tcsp.ebnf; docs/guides/Production-API-and-CLI-Contract.md)

## TR-TCS-QUALITY-001

**Run Meziantou Analyzer in every C# project - engineering contract** — Every TCS/2 repository C# project uses Meziantou.Analyzer in its actual supported build, including product, libraries, CLI, test, integration and maintenance projects.
**Covered by:** FR: FR-TCS-158; TEST: TEST-TCS-174
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Resolve one compatible pinned Meziantou.Analyzer package through central dependency management and configure build-only analyzer assets and the checked rule/severity policy. Prove evaluated analyzer items and build execution across all supported project lanes.
- [ ] Make the standard build gate detect missing or disabled analysis, including a newly discovered or out-of-solution project. Keep reviewed rule-specific exceptions auditable; prohibit hidden blanket exclusion and runtime/package leakage.

## TR-TCS-QUALITY-002

**Keep one implementation for each shared code behavior - engineering contract** — Apply Don't Repeat Yourself (DRY) to all maintained TCS/2 code. Consolidate duplicate knowledge and behavior in one owner, extracting shared libraries when multiple consumers need the same contract.
**Covered by:** FR: FR-TCS-159; TEST: TEST-TCS-175
**Status:** pending
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Record clone or duplication candidates by shared behavior, exact locations, owners and consumers. Use scoped common libraries/modules at the appropriate layer and compare call and dependency graphs before and after; require independent justification for every retained duplicate behavior.
- [ ] Use repeatable detection for configured source scopes and manual semantic review for nonliteral duplication and unsupported languages. Gate new duplicate behavior and prove behavioral preservation using unchanged contract tests and independent parity oracles.

## TR-TCS-ROS-001

**Pinned newest-stable Roslyn compatibility baseline** — TCS/2 production libraries, CLI, validation tools, and service-facing analysis stack must pin one newest-stable supported Roslyn baseline with exact SDK/package/compiler/workspace/MSBuild identities and evidence-backed migration deltas.
**Covered by:** FR: FR-TCS-006, FR-TCS-008, FR-TCS-009, FR-TCS-019, FR-TCS-116, FR-TCS-123, FR-TCS-129, FR-TCS-130, FR-TCS-131, FR-TCS-132, FR-TCS-150; TEST: TEST-TCS-001, TEST-TCS-002, TEST-TCS-007, TEST-TCS-009, TEST-TCS-010, TEST-TCS-013, TEST-TCS-026, TEST-TCS-012, TEST-TCS-014, TEST-TCS-016, TEST-TCS-052, TEST-TCS-033, TEST-TCS-131, TEST-TCS-138, TEST-TCS-144, TEST-TCS-145, TEST-TCS-146, TEST-TCS-147, TEST-TCS-165
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] The selected stable Roslyn packages and .NET SDK are resolved from authoritative Microsoft sources and pinned without floating latest ranges; source URLs, retrieval date, package versions and NuGet SHA-512 values are recorded. (evidence: docs/decisions/ADR-0006-newest-stable-roslyn.md; spec/fixtures/toolchain/tcs2-toolchain-identity.json; commit a3aeb1f7aea69f64c963ecabea38c0e4b415e5dd)
- [ ] The shared machine-readable toolchain identity records requested/resolved SDK, roll-forward and prerelease policy; compiler and workspace package IDs/versions/hashes; SDK and NuGet assembly names, assembly/file/product/informational versions, locations and SHA-256 hashes; Locator package identity; selected MSBuild instance; and Microsoft.Build file/product/informational identity and hash. (evidence: spec/schemas/toolchain-identity.schema.json; spec/fixtures/toolchain/tcs2-toolchain-identity.json; tests/Tcs2.Tool.Tests/RoslynBaselineContractTests.cs)
- [ ] Microsoft.CodeAnalysis.CSharp, CSharp.Workspaces, Workspaces.MSBuild, SDK compiler assemblies, MSBuildWorkspace runtime, tests, replay host, and reference harness use one compatible Roslyn baseline; lock files contain no unexplained older Roslyn runtime packages. (evidence: Directory.Packages.props; global.json; six Roslyn-bearing packages.lock.json files; artifacts/PLAN-TCS2-019-slice-177-2026-08-22.md)
- [ ] Each Roslyn migration compares syntax, structure, public API, binding, diagnostics, analyzers, generators, project context, and canonical TCS/2 output against the prior pinned baseline and fails closed on unexplained drift. (evidence: spec/fixtures/toolchain/roslyn-5.6.0-to-5.9.0-delta.json; tests/Tcs2.Tool.Tests/RoslynBaselineContractTests.cs; tools/Tcs2.ReferenceHarness/ToolchainEvidenceContract.cs)
- [ ] Replay, public-context, inventory, and token evidence are captured twice through supported tools; Roslyn-dependent receipts, hashes, package locks, documentation, and cache identities are regenerated deterministically. (evidence: spec/fixtures/cases/FX-TCS-CSRC-GENERATOR-INPUTS-003/expected.replay.json; spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-project-context.json; spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-ast-migration.json; spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-ast-token-report.json)
- [ ] Historical external baselines retain source request and repository bytes while the primary current evaluation uses the selected SDK; the prior 10.0.303/5.6 baseline remains machine-addressable migration evidence, not a loaded production runtime. (evidence: spec/fixtures/toolchain/tcs2-toolchain-identity-10.0.303-roslyn-5.6.0.json; spec/fixtures/toolchain/roslyn-5.6.0-to-5.9.0-delta.json; docs/decisions/ADR-0006-newest-stable-roslyn.md)

## TR-TCS-SECURITY-001

**Security and safety** — Implementations reject unsafe patch state, unknown structural kinds, untrusted context, path traversal in manifests, and executable fixture assumptions.
**Covered by:** FR: FR-TCS-004, FR-TCS-006, FR-TCS-007, FR-TCS-009, FR-TCS-010, FR-TCS-077, FR-TCS-099, FR-TCS-115, FR-TCS-117, FR-TCS-118, FR-TCS-120, FR-TCS-122, FR-TCS-123, FR-TCS-124, FR-TCS-126, FR-TCS-128, FR-TCS-149, FR-TCS-150; TEST: TEST-TCS-007, TEST-TCS-001, TEST-TCS-002, TEST-TCS-009, TEST-TCS-010, TEST-TCS-013, TEST-TCS-026, TEST-TCS-011, TEST-TCS-012, TEST-TCS-014, TEST-TCS-016, TEST-TCS-052, TEST-TCS-015, TEST-TCS-092, TEST-TCS-114, TEST-TCS-130, TEST-TCS-132, TEST-TCS-133, TEST-TCS-135, TEST-TCS-137, TEST-TCS-138, TEST-TCS-139, TEST-TCS-141, TEST-TCS-087, TEST-TCS-143, TEST-TCS-164, TEST-TCS-165
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Fixture manifests reject path traversal, symlink escape, untrusted executable assumptions, unknown structural kinds, and oversized or malformed artifacts.
- [ ] Source-generator validation runs only allowlisted generator inputs with timeout, isolation, and recorded diagnostics.
- [ ] Unknown context, stale patch state, and unsupported schema versions fail closed with stable diagnostics.

## TR-TCS-STRUCT-001

**Validated structural model** — TCS parses through RSexp-style internal structural nodes with kind whitelisting and attribute validation before Roslyn construction.
**Covered by:** FR: FR-TCS-003, FR-TCS-005, FR-TCS-009, FR-TCS-021, FR-TCS-022, FR-TCS-023, FR-TCS-041, FR-TCS-042, FR-TCS-043, FR-TCS-044, FR-TCS-045, FR-TCS-046, FR-TCS-047, FR-TCS-050, FR-TCS-052, FR-TCS-053, FR-TCS-054, FR-TCS-055, FR-TCS-125; TEST: TEST-TCS-004, TEST-TCS-005, TEST-TCS-006, TEST-TCS-008, TEST-TCS-012, TEST-TCS-013, TEST-TCS-014, TEST-TCS-016, TEST-TCS-026, TEST-TCS-052, TEST-TCS-035, TEST-TCS-036, TEST-TCS-037, TEST-TCS-056, TEST-TCS-057, TEST-TCS-058, TEST-TCS-059, TEST-TCS-060, TEST-TCS-061, TEST-TCS-062, TEST-TCS-065, TEST-TCS-067, TEST-TCS-068, TEST-TCS-069, TEST-TCS-070, TEST-TCS-140
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Internal structural nodes use a kind whitelist and field validation before any Roslyn construction or patch application. (evidence: src/Tcs2.Core/TcsSyntaxKind.cs; src/Tcs2.Core/Tcs2Engine.cs; tests/Tcs2.Core.Tests/Tcs2EngineClassificationTests.cs; artifacts/PLAN-TCS2-019-slice-182-2026-09-03.md)
- [ ] Debug or RSexp-style internal representations are not normative public wire formats. (evidence: docs/rfc/TCS2-Draft-RFC-0.2.md sections 5 and 17; spec/grammar/tcs2.ebnf; artifacts/PLAN-TCS2-019-slice-182-2026-09-03.md)
- [ ] Structural equivalence fixtures prove supported constructs round-trip without semantic loss. (evidence: tools/Tcs2.ReferenceHarness/TcsProjectionChecks.cs; tools/Tcs2.ReferenceHarness/AstStructuralEquivalence.cs; 16 executable AST conversion fixtures; Core 612/0/0; Tool 328/0/0; ReferenceHarness 1234/0/0; artifacts/PLAN-TCS2-019-slice-184-2026-09-04.md)

## TR-TCS-SYMBOL-001

**Durable symbol keys** — Symbol identity uses durable RCL-derived keys that survive local syntax motion when Roslyn binding identity is unchanged.
**Covered by:** FR: FR-TCS-005, FR-TCS-022, FR-TCS-100, FR-TCS-101, FR-TCS-102, FR-TCS-103; TEST: TEST-TCS-004, TEST-TCS-006, TEST-TCS-008, TEST-TCS-036, TEST-TCS-115, TEST-TCS-116, TEST-TCS-117, TEST-TCS-118
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Symbol descriptors include enough assembly, metadata name, arity, parameter, ref-kind, return, nullability, dynamic, tuple, native-int, array, pointer, and calling-convention data for durable identity.
- [ ] Public symbol keys are hashed from canonical descriptors and retain full descriptors for collision checks.
- [ ] Symbol identity remains stable across local syntax motion when Roslyn binding identity is unchanged.

## TR-TCS-SYNTAX-001

**TCS public syntax contract** — The public wire syntax is TCS for agent-facing documents, with C# expressions kept verbatim and no default RCL prefix syntax, numeric slots, or RSexp wire representation.
**Covered by:** FR: FR-TCS-002, FR-TCS-006, FR-TCS-009, FR-TCS-018, FR-TCS-020, FR-TCS-024, FR-TCS-025, FR-TCS-026, FR-TCS-027, FR-TCS-028, FR-TCS-029, FR-TCS-030, FR-TCS-031, FR-TCS-032, FR-TCS-033, FR-TCS-034, FR-TCS-035, FR-TCS-036, FR-TCS-037, FR-TCS-070; TEST: TEST-TCS-001, TEST-TCS-002, TEST-TCS-003, TEST-TCS-007, TEST-TCS-009, TEST-TCS-010, TEST-TCS-013, TEST-TCS-026, TEST-TCS-012, TEST-TCS-014, TEST-TCS-016, TEST-TCS-052, TEST-TCS-031, TEST-TCS-032, TEST-TCS-034, TEST-TCS-038, TEST-TCS-039, TEST-TCS-040, TEST-TCS-041, TEST-TCS-042, TEST-TCS-043, TEST-TCS-044, TEST-TCS-045, TEST-TCS-046, TEST-TCS-047, TEST-TCS-048, TEST-TCS-049, TEST-TCS-050, TEST-TCS-051, TEST-TCS-085
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] Agent-facing compact syntax keeps C# expressions verbatim and excludes default RCL prefix expressions, numeric slots, and public RSexp wire representation.
- [ ] Headerless input is classified and parsed as idiomatic C# source, not inferred compact TCS.
- [ ] Mixed compact TCS declarations and idiomatic C# declarations in one document are rejected deterministically.

## TR-TCS-TXT-001

**Exact txt reconstruction** — The txt profile preserves exact-byte reconstruction using token-ordinal trivia sidecars and encoding/line-ending metadata.
**Covered by:** FR: FR-TCS-003, FR-TCS-005, FR-TCS-009, FR-TCS-059, FR-TCS-060, FR-TCS-061, FR-TCS-062, FR-TCS-063, FR-TCS-064, FR-TCS-104; TEST: TEST-TCS-004, TEST-TCS-005, TEST-TCS-006, TEST-TCS-008, TEST-TCS-012, TEST-TCS-013, TEST-TCS-014, TEST-TCS-016, TEST-TCS-026, TEST-TCS-052, TEST-TCS-074, TEST-TCS-075, TEST-TCS-076, TEST-TCS-077, TEST-TCS-078, TEST-TCS-079, TEST-TCS-119
**Status:** in_progress
Scope: layer-1+
**Acceptance Criteria:**
- [ ] TXT sidecars identify the original byte blob by content hash, byte length, media type, optional encoding/BOM data, and trivia mapping. (evidence: src/Tcs2.Core/Tcs2Engine.cs GenerateTxtSidecar; spec/schemas/trivia-sidecar.schema.json; Tcs2EngineClassificationTests.GenerateTxtSidecarRecordsSourceMetadataAndReconstructsExactBytes; GenerateTxtSidecarClassifiesDirectivesAndUtf8Bom; focused Core TXT tests 43/0/0)
- [ ] Exact reconstruction succeeds for arbitrary source bytes, including undecodable or non-UTF-8 inputs, when sidecars are present. (evidence: FX-TCS-TXT-BINARY-003; Tcs2EngineClassificationTests.ReconstructExactTxtFixtureReturnsBytesAndWritesOutput; ReconstructValidatesArbitraryByteSegmentPayloads; ReferenceHarness TcsTxtReconstructionChecks; validator 1186/0/0)
- [ ] TXT validation fails when sidecar coverage is insufficient to reconstruct byte-identical output. (evidence: Tcs2EngineClassificationTests.ReconstructRejectsInvalidSidecarSegmentCoverage; ReconstructRejectsBlobHashMismatch; ReconstructRejectsDocumentHashMismatch; TcsTxtReconstructionChecks invalid overlap/missing-token cases; focused Core TXT tests 43/0/0)

