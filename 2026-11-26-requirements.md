# TCS/2 stale requirement and acceptance-criterion catalog

Audited 2026-11-26 against the effective product layer in MCP for `F:/GitHub/TCS2`. Use the [project review](2026-11-26-project-review.md) for checkout identity and test receipts, the [24-criterion supplement](2026-11-26-ac-supplement.md) for previously unassessed criteria, and the [use-case catalog](2026-11-26-use-cases.md) for workflow and diagram scope.

## What the recorded state means

All 158 FRs, 34 TRs, 173 TEST records and 157 mapping groups were compared with the October snapshot by ID and field. The workspace-ID path separator changed. All other compared fields matched, including AC text, flags, notes, priorities and mappings. The 739 FR ACs, 112 TR ACs and 787 TEST criteria belong to different levels and can describe the same behavior. A TEST record defines what must be verified. It is distinct from a named automated test or a passing TRX result.

MCP has two completed FRs, FR-TCS-003 and FR-TCS-010. Both have a satisfied AC contradicted by a retained runtime observation. Of 31 TODOs, 16 are open. No open TODO directly lists any of FR-TCS-016 through FR-TCS-157 in its functional-requirement links. PLAN-TCS2-019 is marked done while its prerequisite PLAN-TCS2-017 is open. BUG-TRIAGE-146 links the placeholders FR-MCP-TRIAGE-002 and TR-MCP-TRIAGE-004. Neither placeholder has an AC. The combining-mark defect has a substantive requirement in FR-TCS-025-AC5.

## Claims that need reconciliation

- **Profile fidelity.** FR-TCS-003-AC1, FR-TCS-005-AC1, FR-TCS-009-AC3, TR-TCS-STRUCT-001-AC3, TR-TCS-TXT-001-AC2, TEST-TCS-004 AC1/AC2, TEST-TCS-005 AC1/AC2 and TEST-TCS-006-AC1. Common examples include changed operator semantics and literal content, emitted text rejected by the compact parser, and TXT reconstruction restricted to matching original bytes. Arbitrary-byte fidelity remains a valid obligation.
- **Parser and resource safety.** TR-TCS-API-001-AC2, TR-TCS-STRUCT-001-AC1 and TR-TCS-LIMIT-001 AC1/AC3. Malformed input can produce an internal error. The scanner can overrun the operation deadline. TEST-TCS-016-AC2 is particularly easy to misread. October HOL-04 cites it as affected, while the October disposition ledger calls it weakly tested. The current test checks eventual cancellation and supplies no elapsed-time bound.
- **CLI and diagnostics.** FR-TCS-010-AC2, TR-TCS-CLI-001-AC2, TR-TCS-DIAG-001-AC3 and TEST-TCS-015-AC2. The CLI ignores a stray stdin operand in reconstruction, a reconstruction I/O error can take the validation exit, and in-place output does not prove atomic replacement. FR-TCS-065-AC37 and FR-TCS-066-AC2 also conflict with the SECURITY-0001 fixture phase. See the [diagnostic assessment](2026-11-26-ac-supplement.md).
- **Toolchain and corpus.** TR-TCS-ROS-001, TEST-TCS-026-AC4, FR-TCS-015-AC5, FR-TCS-092 AC1/AC5 and FR-TCS-137-AC3. The requirement's numbered pin remains the repository contract. Describing that pin as today's newest stable is stale. The stored source-inventory hash depends on different newline bytes from the committed blob. The manifest at HEAD claims accepted executable passes beyond Slice 190. No upstream Roslyn validation test has accepted bidirectional execution credit.
- **Retrieval.** TR-TCS-DOC-001/AC-3 is marked satisfied. The exact July P5 query returns a superseded pre-approval passage today. TEST-TCS-010/AC-3 lacks evidence that all required topics retrieve current decisions. Four of six natural-language probes returned zero citations, while the exact five historical queries all returned a citation. The TCSP answer omitted the newer D04 decision. Index status alone cannot verify answer currency.
- **Documentation validation.** TEST-TCS-010/AC-1 and TEST-TCS-013/AC-1 claim checking behavior that the repository validator and reference harness do not establish. The manifest produced 66 errors under its own schema. TR-TCS-DOC-001/AC-1 and TEST-TCS-010/AC-2 had a demonstrable projection mismatch at intake. Read the November export results before carrying that finding forward. A generated matrix cell reading “Tracked” states presence, not the live implementation status.
- **Process.** Pending FR-TCS-132-AC2 and TEST-TCS-133-AC2, and satisfied TEST-TCS-014-AC1 and TEST-TCS-026-AC1, encode a red-first gate or demand historical red evidence. The current operator process requires an independently discriminating, passing mock gate before production edits. A dated old red run can remain historical evidence.
- **TCSP and host durability.** FR-TCS-011-AC2, FR-TCS-114-AC2, FR-TCS-145 AC1/AC2, FR-TCS-150-AC3, TR-TCS-LSP-005-AC3 and TEST-TCS-129-AC2 disagree about what survives commit, restart and replay. FR-TCS-114-AC2 and FR-TCS-151-AC2 specify single-document scope while the saved plan calls for a multi-document journal. FR-TCS-105-AC1 forbids syntax still accepted by the written TCSP grammar. FR-TCS-106-AC1, 108-AC2, 112-AC1 and 113-AC2 depend on D03 binding that the implementation plan places later.
- **Coverage missing from planned features.** FR-TCS-151 lacks acceptance tests for several editor actions explicitly promised in PLAN-TCS2-021, including hover, signature help, definition, references and formatting. FR-TCS-148-AC1, TR-TCS-LSP-007-AC1 and TEST-TCS-017-AC3 enumerate different edit-result fields. FR-TCS-103-AC1 and FR-TCS-106-AC1 lack the explicit secret-exclusion negative control stated by D03/D04. FR-TCS-143 through 150 do not fully specify workspace trust, discovery and client disconnect behavior. FR-TCS-154/155 omit planned MSBuild, signature, checksum and offline/downgrade outcomes. FR-TCS-097 through 103 lack the planned context-store recovery and migration outcomes.
- **CLI standardization.** FR-TCS-153 requires common command parsing across the CLIs, while its TEST allows exceptions. The shipping tool still parses arguments manually. The corresponding open TODO PLAN-TCS2-024 has no direct FR/TR ownership links. Pending status is appropriate for undelivered behavior.
- **Whitespace, profiles and source references.** TR-TCS-CANON-001-AC1's blanket prohibition on tabs conflicts with D01's preservation of embedded payload content. FR-TCS-016-AC3 expects detection of kind/profile conflation. The fixture validator instead requires the legacy combined field. Treat D01 and D04's reviewed scopes as controlling for their clauses. Preserve historical candidate labels and reconcile copy drift through versioned locators.

**Further evidence.** The [seven-criterion and validation-gate follow-up](2026-11-26-open-evidence.md) supports FR-TCS-006-AC2's pinned-context publication and the structural reading of FR-TCS-010-AC3. It contradicts the satisfied TEST-TCS-013/AC-3 skip-detection claim. The validator's actual expression misses ordinary skip messages. The older labels below are deliberately retained for comparison.

## All 73 recorded satisfied criteria

For each currently checked AC, the label below is the **October evidence disposition**, not a November promotion. The comparison found 23 supported, 17 weak or code only, 26 contradicted and seven unknown at that time. Historical run evidence, static code evidence and runtime evidence from the SDK 10.0.401 diagnostic copy have different strength. The November retrieval, fixture, documentation and export findings above give the current qualifications. The parent record disambiguates reused identifiers such as AC-1.

- **FR-TCS-003** (Profile-specific fidelity)
  - `FR-TCS-003-AC1` | contradicted | Each profile has a deterministic input, output, context, and rejection contract.
- **FR-TCS-005** (Exact reconstruction and binding preservation)
  - `FR-TCS-005-AC1` | contradicted | txt profile reconstructs the original byte stream exactly when sidecars are present.
- **FR-TCS-009** (Production parser and emitter library)
  - `FR-TCS-009-AC2` | supported | Headerless C# input remains ordinary C# and can round-trip unchanged when unmodified.
  - `FR-TCS-009-AC3` | contradicted | sig, ast, and txt profile behavior is test-backed, fail-closed, and traceable to RFC 0.2 requirements and fixtures.
- **FR-TCS-010** (Automation-safe TCS/2 CLI)
  - `FR-TCS-010-AC1` | weak or code only | CLI commands accept file paths and standard streams where safe, emit diagnostics to stderr, and return documented exit codes.
  - `FR-TCS-010-AC2` | contradicted | TXT reconstruction commands require explicit document, sidecar, and blob paths and reject ambiguous binary stream usage.
  - `FR-TCS-010-AC3` | weak or code only | The CLI binds only to the production library API and has subprocess integration tests.
- **TR-TCS-API-001** (Public .NET API contract)
  - `TR-TCS-API-001-AC1` | supported | The API exposes TcsDocumentKind, TcsCompactProfile, and async engine methods for Classify, Parse, Emit, Canonicalize, and Reconstruct.
  - `TR-TCS-API-001-AC2` | contradicted | Expected input failures are represented as structured diagnostics without throwing.
  - `TR-TCS-API-001-AC3` | weak or code only | Public API compatibility is guarded by tests or snapshots before package creation.
- **TR-TCS-CANON-001** (Canonical text format)
  - `TR-TCS-CANON-001-AC1` | contradicted | Canonical output is UTF-8 without BOM, LF-only, two-space indented, and contains no tabs.
  - `TR-TCS-CANON-001-AC2` | supported | Visibility and modifier ordering is deterministic for all supported declarations and members.
  - `TR-TCS-CANON-001-AC3` | supported | Re-emitting a canonical document produces byte-identical canonical output.
- **TR-TCS-CLI-001** (CLI command and exit-code contract)
  - `TR-TCS-CLI-001-AC1` | supported | Commands tcs2 classify, validate, emit, canonicalize, and reconstruct are documented and tested.
  - `TR-TCS-CLI-001-AC2` | contradicted | Exit codes are stable: 0 success, 2 usage, 3 I/O, 4 validation or conformance rejection, 70 unexpected internal failure.
  - `TR-TCS-CLI-001-AC3` | weak or code only | Text diagnostics and schema-valid JSON diagnostics are written to stderr.
- **TR-TCS-DIAG-001** (Structured diagnostics)
  - `TR-TCS-DIAG-001-AC1` | supported | A normative diagnostics registry assigns unique stable codes, severity, phase, and message templates for all rejection classes.
  - `TR-TCS-DIAG-001-AC2` | weak or code only | Diagnostic schema requires code, severity, phase, message, expected, actual, and either source location or anchor.
  - `TR-TCS-DIAG-001-AC3` | contradicted | Documentation, schemas, fixtures, and troubleshooting use the same diagnostic code for each condition.
- **TR-TCS-DOC-001** (Documentation projection and synchronization contract)
  - `AC-1` | contradicted | Requirements projections under docs/requirements and docs/Project/wiki match live MCP FR/TR/TEST records and mapping counts.
  - `AC-2` | contradicted | Guides reference RFC clauses, fixture IDs, diagnostics, and known limitations instead of duplicating divergent normative rules.
  - `AC-3` | unknown | GraphRAG ingests only canonical current sources and cited queries retrieve core protocol decisions.
- **TR-TCS-LIMIT-001** (Bounded parsing and resource limits)
  - `TR-TCS-LIMIT-001-AC1` | contradicted | Default limits are enforced by the library and surfaced through deterministic diagnostics or cancellation.
  - `TR-TCS-LIMIT-001-AC2` | supported | Options may lower limits, and raising limits requires explicit caller configuration.
  - `TR-TCS-LIMIT-001-AC3` | contradicted | Malformed or adversarial inputs cannot force unbounded memory, stack, diagnostics, or runtime growth in validation tests.
- **TR-TCS-PACKAGE-001** (Reproducible package contract)
  - `TR-TCS-PACKAGE-001-AC1` | weak or code only | Central package management and lock files pin SDK, Roslyn, CLI, test, and packaging dependencies.
  - `TR-TCS-PACKAGE-001-AC2` | supported | Release build, local NuGet pack, local dotnet tool install, and smoke invocation pass without network-dependent publication.
  - `TR-TCS-PACKAGE-001-AC3` | supported | Package metadata identifies alpha status, repository provenance, and no production-support claim.
- **TR-TCS-PROFILE-001** (Profiles)
  - `TR-TCS-PROFILE-001-AC1` | supported | RFC 0.2 distinguishes DocumentKind values cs, tcs, tcsp from CompactProfile values sig, ast, txt.
  - `TR-TCS-PROFILE-001-AC2` | contradicted | Each compact profile defines input, output, context, fidelity, reconstruction, and rejection obligations.
  - `TR-TCS-PROFILE-001-AC3` | supported | TCSP is documented as a patch protocol/document kind, not as a compact source profile.
- **TR-TCS-ROS-001** (Pinned newest-stable Roslyn compatibility baseline)
  - `TR-TCS-ROS-001-AC1` | supported | The selected stable Roslyn packages and .NET SDK are resolved from authoritative Microsoft sources and pinned without floating latest ranges; source URLs, retrieval date, package versions and NuGet SHA-512 values are recorded.
  - `TR-TCS-ROS-001-AC2` | supported | The shared machine-readable toolchain identity records requested/resolved SDK, roll-forward and prerelease policy; compiler and workspace package IDs/versions/hashes; SDK and NuGet assembly names, assembly/file/product/informational versions, locations and SHA-256 hashes; Locator package identity; selected MSBuild instance; and Microsoft.Build file/product/informational identity and hash.
  - `TR-TCS-ROS-001-AC3` | supported | Microsoft.CodeAnalysis.CSharp, CSharp.Workspaces, Workspaces.MSBuild, SDK compiler assemblies, MSBuildWorkspace runtime, tests, replay host, and reference harness use one compatible Roslyn baseline; lock files contain no unexplained older Roslyn runtime packages.
  - `TR-TCS-ROS-001-AC4` | weak or code only | Each Roslyn migration compares syntax, structure, public API, binding, diagnostics, analyzers, generators, project context, and canonical TCS/2 output against the prior pinned baseline and fails closed on unexplained drift.
  - `TR-TCS-ROS-001-AC5` | contradicted | Replay, public-context, inventory, and token evidence are captured twice through supported tools; Roslyn-dependent receipts, hashes, package locks, documentation, and cache identities are regenerated deterministically.
  - `TR-TCS-ROS-001-AC6` | supported | Historical external baselines retain source request and repository bytes while the primary current evaluation uses the selected SDK; the prior 10.0.303/5.6 baseline remains machine-addressable migration evidence, not a loaded production runtime.
- **TR-TCS-STRUCT-001** (Validated structural model)
  - `TR-TCS-STRUCT-001-AC1` | contradicted | Internal structural nodes use a kind whitelist and field validation before any Roslyn construction or patch application.
  - `TR-TCS-STRUCT-001-AC2` | weak or code only | Debug or RSexp-style internal representations are not normative public wire formats.
  - `TR-TCS-STRUCT-001-AC3` | contradicted | Structural equivalence fixtures prove supported constructs round-trip without semantic loss.
- **TR-TCS-TXT-001** (Exact txt reconstruction)
  - `TR-TCS-TXT-001-AC1` | weak or code only | TXT sidecars identify the original byte blob by content hash, byte length, media type, optional encoding/BOM data, and trivia mapping.
  - `TR-TCS-TXT-001-AC2` | contradicted | Exact reconstruction succeeds for arbitrary source bytes, including undecodable or non-UTF-8 inputs, when sidecars are present.
  - `TR-TCS-TXT-001-AC3` | supported | TXT validation fails when sidecar coverage is insufficient to reconstruct byte-identical output.
- **TEST-TCS-003** (TEST-TCS-CANON deterministic re-emission)
  - `TEST-TCS-003-AC1` | weak or code only | Canonicalization tests prove stable UTF-8, LF, indentation, tab rejection, visibility ordering, and modifier ordering.
  - `TEST-TCS-003-AC2` | supported | Canonical re-emission is byte-identical after a second emit for every supported profile fixture.
- **TEST-TCS-004** (TEST-TCS-AST Roslyn structural equivalence)
  - `TEST-TCS-004-AC1` | contradicted | AST fixtures compare TCS/2 structural output against Roslyn parse trees for supported declarations, members, statements, expressions, and edge constructs.
  - `TEST-TCS-004-AC2` | contradicted | Validation fails on semantic loss such as dropped record primary constructors, enum members, delegates, accessor bodies, or operator semantics.
- **TEST-TCS-005** (TEST-TCS-SIG API complete body omission)
  - `TEST-TCS-005-AC1` | contradicted | SIG fixtures preserve API signatures, docs, attributes, generics, constraints, nullable annotations, tuple names, ref/scoped modifiers, and public API-relevant metadata.
  - `TEST-TCS-005-AC2` | contradicted | SIG omission of bodies is deterministic and never drops API-relevant declarations.
- **TEST-TCS-006** (TEST-TCS-TXT byte-identical reconstruction)
  - `TEST-TCS-006-AC1` | contradicted | TXT fixtures reconstruct byte-identical output for UTF-8 with and without BOM, LF/CRLF, comments, whitespace, unknown encodings, and arbitrary bytes.
  - `TEST-TCS-006-AC2` | weak or code only | TXT validation fails when sidecars are incomplete, hashes mismatch, or byte length does not match the declared source blob.
- **TEST-TCS-010** (TEST-TCS-DOC synchronized docs and contracts)
  - `AC-1` | contradicted | Documentation validation fails if RFC, grammar, schemas, diagnostics, guides, fixtures, benchmark manifests, or requirements projections disagree on terminology or wire shape.
  - `AC-2` | contradicted | Requirements projections under docs/requirements and docs/Project/wiki match live MCP counts, IDs, acceptance criteria, and mappings.
  - `AC-3` | unknown | GraphRAG cited queries retrieve current canonical answers for C# source mode, profiles, syntax selection, TCSP, token evidence, and limitations.
- **TEST-TCS-011** (TEST-TCS-HUMAN walkthrough acceptance)
  - `AC-1` | supported | User, agent, model, and clean-room implementer walkthroughs have recorded owner, environment, steps, evidence, and pass/fail result.
  - `AC-2` | supported | Human V2 approval is recorded only after walkthroughs and validation evidence pass without undocumented assumptions.
- **TEST-TCS-013** (Validation-only reference harness conformance)
  - `AC-1` | weak or code only | Harness validates every fixture directory against schemas, exact hashes, RFC clauses, FR/TR/TEST links, and expected outputs.
  - `AC-2` | unknown | Harness runs Roslyn parse/equivalence, TCSP atomicity, TXT byte reconstruction, tokenizer benchmark, and source-generator fixture checks.
  - `AC-3` | unknown | P3/P5 validation fails on any failed or skipped harness check and emits reproducible evidence artifacts.
- **TEST-TCS-014** (Parser and emitter contract tests)
  - `TEST-TCS-014-AC1` | unknown | Tests prove Red before implementation for classification, pure C# mode, compact TCS headers, malformed input, diagnostics, and canonical idempotence.
  - `TEST-TCS-014-AC2` | weak or code only | sig compares Roslyn-visible API surfaces, ast compares structural trees, and txt compares exact bytes and hashes.
  - `TEST-TCS-014-AC3` | unknown | Every supported behavior maps to FR/TR requirements and fixture evidence.
- **TEST-TCS-015** (CLI end-to-end behavior tests)
  - `TEST-TCS-015-AC1` | supported | Subprocess tests cover classify, validate, emit, canonicalize, and reconstruct commands.
  - `TEST-TCS-015-AC2` | contradicted | Tests cover stdin/stdout where supported, explicit TXT artifact paths, atomic output writes, malformed options, I/O errors, and JSON diagnostics.
  - `TEST-TCS-015-AC3` | supported | Local dotnet tool install and smoke invocation pass from outside the repository.
- **TEST-TCS-016** (Packaging, limits, compatibility, and failure-mode tests)
  - `TEST-TCS-016-AC1` | weak or code only | Locked restore, Release build, local pack, and lock-file validation pass.
  - `TEST-TCS-016-AC2` | weak or code only | Limit and cancellation tests cover document size, typed escape size, nesting, diagnostic count, and adversarial malformed inputs.
  - `TEST-TCS-016-AC3` | weak or code only | Compatibility tests prevent accidental public API or diagnostic contract drift during refactor.
- **TEST-TCS-026** (Newest-stable Roslyn migration conformance)
  - `TEST-TCS-026-AC1` | supported | Causal Red tests reject the prior SDK/package baseline and require the selected exact SDK object, central Roslyn versions, replay prerelease field, exact SDK instance selection, and machine-readable identity.
  - `TEST-TCS-026-AC2` | supported | Runtime probes independently fingerprint loaded, SDK, NuGet, Locator, selected MSBuild instance, and Microsoft.Build identities and reject missing, malformed, ambiguous, or already-registered mismatched SDK selection.
  - `TEST-TCS-026-AC3` | weak or code only | Authorized restore updates only evidence-driven TCS2 lock files; locked no-cache restore and a second restore are tree-stable, with package vulnerability/license deltas reviewed.
  - `TEST-TCS-026-AC4` | contradicted | Two independent generator replays, public-context captures, inventories, and token reports are byte-identical; every intentional delta from the 10.0.303/5.6 baseline is classified and hashed.
  - `TEST-TCS-026-AC5` | unknown | Release build, Core and Tool Debug/Release suites, repository validator, local pack, installed CLI/package smoke, headerless C#, ast, sig, txt, analyzer, and generator checks pass with zero failures, warnings, and skips.

## Unversioned numeric source references

The following records cite a numeric line, or list of line ranges, whose literal text in the working copy differs from the same positions at HEAD. The comparison covers parsable numeric selectors in live record notes, excluding selectors already pinned by revision or Git blob. A changed line is a candidate for correction. The intended rule may still exist elsewhere on the page. There are 234 changed selectors across 182 distinct FR/TEST records. Counts are per selector, so a record can appear in multiple entries.

- **docs/decisions/ADR-0006-newest-stable-roslyn.md** (6 selectors). FR-TCS-132, FR-TCS-137, FR-TCS-150, TEST-TCS-147, TEST-TCS-152, TEST-TCS-165.
- **docs/guides/GraphRAG-Query-Acceptance.md** (2 selectors). FR-TCS-142, TEST-TCS-157.
- **docs/guides/Model-Contract.md** (2 selectors). FR-TCS-142, TEST-TCS-157.
- **docs/guides/Production-API-and-CLI-Contract.md** (56 selectors). FR-TCS-024, FR-TCS-029, FR-TCS-036, FR-TCS-041, FR-TCS-042, FR-TCS-043, FR-TCS-044, FR-TCS-045, FR-TCS-046, FR-TCS-059, FR-TCS-060, FR-TCS-061, FR-TCS-062, FR-TCS-063, FR-TCS-064, FR-TCS-065, FR-TCS-066, FR-TCS-067, FR-TCS-068, FR-TCS-074, FR-TCS-075, FR-TCS-076, FR-TCS-077, FR-TCS-078, FR-TCS-079, FR-TCS-080, FR-TCS-081, TEST-TCS-038, TEST-TCS-043, TEST-TCS-050, TEST-TCS-056, TEST-TCS-057, TEST-TCS-058, TEST-TCS-059, TEST-TCS-060, TEST-TCS-061, TEST-TCS-074, TEST-TCS-075, TEST-TCS-076, TEST-TCS-077, TEST-TCS-078, TEST-TCS-079, TEST-TCS-080, TEST-TCS-081, TEST-TCS-082, TEST-TCS-083, TEST-TCS-089, TEST-TCS-090, TEST-TCS-091, TEST-TCS-092, TEST-TCS-093, TEST-TCS-094, TEST-TCS-095, TEST-TCS-096.
- **docs/guides/Public-McpServer-Ast-Migration.md** (4 selectors). FR-TCS-126, FR-TCS-127, TEST-TCS-141, TEST-TCS-142.
- **docs/guides/Public-McpServer-Migration.md** (12 selectors). FR-TCS-116, FR-TCS-117, FR-TCS-118, FR-TCS-122, FR-TCS-124, FR-TCS-140, TEST-TCS-131, TEST-TCS-132, TEST-TCS-133, TEST-TCS-137, TEST-TCS-139, TEST-TCS-155.
- **docs/guides/Tool-Author-Guide.md** (2 selectors). FR-TCS-142, TEST-TCS-157.
- **docs/requirements/Functional-Requirements.md** (2 selectors). FR-TCS-143, TEST-TCS-158.
- **docs/requirements/Technical-Requirements.md** (6 selectors). FR-TCS-144, FR-TCS-145, FR-TCS-147, TEST-TCS-159, TEST-TCS-160, TEST-TCS-162.
- **docs/rfc/TCS2-Draft-RFC-0.2.md** (16 selectors). FR-TCS-023, FR-TCS-024, FR-TCS-038, FR-TCS-039, FR-TCS-040, FR-TCS-053, FR-TCS-054, FR-TCS-055, TEST-TCS-037, TEST-TCS-038, TEST-TCS-053, TEST-TCS-054, TEST-TCS-055, TEST-TCS-068, TEST-TCS-069, TEST-TCS-070.
- **ROADMAP.md** (32 selectors). FR-TCS-137, FR-TCS-138, FR-TCS-139, FR-TCS-140, FR-TCS-141, FR-TCS-143, FR-TCS-146, FR-TCS-148, FR-TCS-149, FR-TCS-150, FR-TCS-151, FR-TCS-152, FR-TCS-153, FR-TCS-154, FR-TCS-155, FR-TCS-156, TEST-TCS-152, TEST-TCS-153, TEST-TCS-154, TEST-TCS-155, TEST-TCS-156, TEST-TCS-158, TEST-TCS-161, TEST-TCS-163, TEST-TCS-164, TEST-TCS-165, TEST-TCS-166, TEST-TCS-167, TEST-TCS-168, TEST-TCS-169, TEST-TCS-170, TEST-TCS-171.
- **spec/grammar/tcs2.ebnf** (68 selectors). FR-TCS-016, FR-TCS-017, FR-TCS-024, FR-TCS-025, FR-TCS-026, FR-TCS-027, FR-TCS-028, FR-TCS-029, FR-TCS-030, FR-TCS-031, FR-TCS-032, FR-TCS-033, FR-TCS-034, FR-TCS-035, FR-TCS-036, FR-TCS-037, FR-TCS-041, FR-TCS-042, FR-TCS-043, FR-TCS-044, FR-TCS-045, FR-TCS-046, FR-TCS-047, FR-TCS-048, FR-TCS-049, FR-TCS-051, FR-TCS-056, TEST-TCS-030, TEST-TCS-031, TEST-TCS-038, TEST-TCS-039, TEST-TCS-040, TEST-TCS-041, TEST-TCS-042, TEST-TCS-043, TEST-TCS-044, TEST-TCS-045, TEST-TCS-046, TEST-TCS-047, TEST-TCS-048, TEST-TCS-049, TEST-TCS-050, TEST-TCS-051, TEST-TCS-056, TEST-TCS-057, TEST-TCS-058, TEST-TCS-059, TEST-TCS-060, TEST-TCS-061, TEST-TCS-062, TEST-TCS-063, TEST-TCS-064, TEST-TCS-066, TEST-TCS-071.
- **spec/grammar/tcsp.ebnf** (26 selectors). FR-TCS-016, FR-TCS-024, FR-TCS-105, FR-TCS-106, FR-TCS-107, FR-TCS-108, FR-TCS-109, FR-TCS-110, FR-TCS-111, FR-TCS-112, FR-TCS-113, FR-TCS-114, FR-TCS-115, TEST-TCS-030, TEST-TCS-038, TEST-TCS-120, TEST-TCS-121, TEST-TCS-122, TEST-TCS-123, TEST-TCS-124, TEST-TCS-125, TEST-TCS-126, TEST-TCS-127, TEST-TCS-128, TEST-TCS-129, TEST-TCS-130.

## Cross-record tracking and evidence

October's G-03 pairs the following checked legacy obligations with unchecked granular verification or superseding scope. Compare predicates before reconciling statuses, especially for partially overlapping API, profile-domain and package-install claims.

- FR-TCS-010-AC2 with FR-TCS-063-AC1 and 080-AC2. FR-TCS-005-AC1 with 059-AC1. FR-TCS-009-AC2 with TEST-TCS-052.
- TR-TCS-CANON-001 AC2/AC3 with FR-TCS-039 AC1/AC2 and 040-AC1. TR-TCS-CLI-001 AC2/AC3 with FR-TCS-068-AC2.
- TR-TCS-API-001 AC1/AC2 with FR-TCS-075 AC1/AC2. TR-TCS-LIMIT-001-AC2 with FR-TCS-076-AC2. TR-TCS-TXT-001 AC1/AC3 with FR-TCS-060-AC1 and 059-AC2.
- TR-TCS-PROFILE-001-AC1 with FR-TCS-016-AC1. TR-TCS-DIAG-001 AC2/AC3 with FR-TCS-066-AC1, 067-AC1 and 068-AC1. TR-TCS-PACKAGE-001-AC2 with FR-TCS-082-AC2.

Find all 101 historically contradicted FR AC IDs in section 6 of the [October report](../receipts/hv/20261013T212653-holistic-opus.final-report.v2.md). A valid criterion with missing or contrary code evidence remains a product obligation. Stale completion flags, conflicting definitions, stale source references and gaps in test coverage call for different corrections. This catalog records them without adjudicating new requirements.
