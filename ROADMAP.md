# TCS/2 Roadmap

The functional-requirement register was assembled on 2026-09-07. Its recorded counts and statuses were checked against live MCP on 2026-11-26. See the [project review](docs/audits/2026-11-26-project-review.md) and [stale-record catalog](docs/audits/2026-11-26-requirements.md) before using a recorded status to judge implementation.

Implementation remains paused. This update does not authorize Slice 191, its rollback, later slices, installation or publication.

## Current project boundary

- Last accepted implementation: Slice190, `a67ee2aafa995ebce37db9e1b147eedef4f0ad2d`.
- Its historical receipt records 612 Core tests, 390 Tool tests and 1,300 reference-harness checks; these were not rerun here.
- Accepted Roslyn inventory: 97,728 discovered identities; 634 cases materialized into 944 programs; zero executable parity credit.
- Rejected Slice191 checkpoint `1ad09c28bb219786be34ed11678fd795a2b3769d` and continuation remain excluded. Full rollback is incomplete and paused; no product/build/test changes were made by this requirements update.
- Completed alpha-library/CLI scope does not complete broader production/editor/host/parity obligations.

## Complete functional-requirement register

The live inventory contains **158 FRs: 2 completed, 9 in_progress, 147 pending**, **34 TRs**, and **173 TEST requirements**. It includes the unchanged FR-MCP-TRIAGE-002 placeholder. Of the FRs, 142 are new granular documentation-derived definitions, with 691 new ACs. Existing status and satisfaction evidence were preserved; they are historical records, not fresh implementation validation.

AC below is satisfied/total recorded criteria, **not project completion percentage**. All current FR IDs are listed exactly once. The [requirements catch-up index](docs/requirements/specification-catch-up/README.md) records definition reviews. The [November audit](docs/audits/2026-11-26-project-review.md) distinguishes live MCP status, local projections and implementation evidence. Local exports are not proof of publication.

Planned slice bands retain the approved plan's ordering and regression dependencies. They are not new slice assignments, closure promises, ETAs or permission to resume. Granular requirements must be reconciled with their affected slice before coding.

| FR | Title | MCP status | AC | Current state | Planned implementation / revalidation |
| --- | --- | --- | --- | --- | --- |
| FR-MCP-TRIAGE-002 | FR-MCP-TRIAGE-002 | pending | 0/0 | No AC; not a defined TCS/2 feature | Unscheduled placeholder; reconcile at192; no feature inferred. |
| FR-TCS-001 | Token-efficient C# collaboration language | in_progress | 0/2 | Legacy state retained; new criteria do not inherit old completion | 192,195,199–201,218 |
| FR-TCS-002 | Agent-facing deterministic syntax | in_progress | 0/1 | Legacy state retained; new criteria do not inherit old completion | 192–195,218 |
| FR-TCS-003 | Profile-specific fidelity | completed | 1/1 | Legacy state retained; new criteria do not inherit old completion | Preserve;192,196–201 |
| FR-TCS-004 | Safe atomic patching | in_progress | 0/1 | Legacy state retained; new criteria do not inherit old completion | 196–198;207,209–212 |
| FR-TCS-005 | Exact reconstruction and binding preservation | in_progress | 1/2 | Legacy state retained; new criteria do not inherit old completion | 192,199–201 |
| FR-TCS-006 | Conformance corpus and validation | in_progress | 0/2 | Legacy state retained; new criteria do not inherit old completion | 191,193–195,202,218–221 |
| FR-TCS-007 | Layered documentation for humans, agents, models, and tool authors | in_progress | 0/1 | Legacy state retained; new criteria do not inherit old completion | 192;each feature;212,217,221 |
| FR-TCS-008 | First-class idiomatic C# source mode | in_progress | 0/4 | Legacy state retained; new criteria do not inherit old completion | 191,193–195,202–208,218 |
| FR-TCS-009 | Production parser and emitter library | in_progress | 2/3 | Legacy state retained; new criteria do not inherit old completion | 192,196–201,219–220 |
| FR-TCS-010 | Automation-safe TCS/2 CLI | completed | 3/3 | Legacy state retained; new criteria do not inherit old completion | Preserve;192,219–221 |
| FR-TCS-011 | Agent codes through MCP over shared host state | pending | 0/4 | Legacy state retained; new criteria do not inherit old completion | 203–212 |
| FR-TCS-012 | LSP client sees agent mutations live | pending | 0/4 | Legacy state retained; new criteria do not inherit old completion | 203,206–207,209–217 |
| FR-TCS-013 | At-rest semantic graph for C# and compact TCS | pending | 0/7 | Legacy state retained; new criteria do not inherit old completion | 203–205,210–211 |
| FR-TCS-014 | Continuous coverage and impacted tests on code edits | pending | 0/8 | Legacy state retained; new criteria do not inherit old completion | 208–212,217 |
| FR-TCS-015 | Bidirectional executable parity with C# | in_progress | 0/5 | Legacy state retained; new criteria do not inherit old completion | 191,193–195,218 |
| FR-TCS-016 | Separate document kinds from compact and patch profiles | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity regression |
| FR-TCS-017 | Classify exact post-BOM prefixes before parsing | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity regression |
| FR-TCS-018 | Reject mixed document modes while respecting C# lexical payloads | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity regression |
| FR-TCS-019 | Parse source documents with explicit reference-validation options | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity regression |
| FR-TCS-020 | Keep the public compact language distinct from rejected wire syntaxes | pending | 0/2 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity regression |
| FR-TCS-021 | Gate source-to-compact conversion on the declared fidelity profile | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity regression |
| FR-TCS-022 | Preserve the complete source-side SIG declaration metadata contract | pending | 0/5 | Reviewed definition; implementation not assessed | 199–201;fidelity regression throughout |
| FR-TCS-023 | Preserve supported AST structure and fail closed on unsupported conversion | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity regression |
| FR-TCS-024 | Keep RFC and compact wire versions distinct | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;all wire-version gates |
| FR-TCS-025 | Use decoded Unicode compact identifiers and canonical keyword escaping | pending | 0/5 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-026 | Preserve ordered declaration and generic-parameter attributes | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-027 | Validate callable parameter lists with C#-aware boundaries | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-028 | Validate compact primary-constructor parameters | pending | 0/2 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-029 | Represent compact namespaces with validated dotted identifiers | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-030 | Preserve API-visible compact delegate signatures | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-031 | Validate compact operator visibility and arity | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-032 | Validate an operator's syntactic containing-type participation | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-033 | Validate compact constructor and destructor declarations | pending | 0/5 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-034 | Project signature constructors and destructors as deterministic stubs | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-035 | Collapse and reconstruct the bounded partial-constructor SIG pair | pending | 0/5 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-036 | Validate property, indexer and event accessor sets | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-037 | Validate indexer parameter restrictions | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-038 | Canonical compact byte and layout form | pending | 0/2 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-039 | Context-specific canonical accessibility and modifier order | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-040 | Canonicalization is deterministic and idempotent | pending | 0/2 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-041 | Compact declaration-tree structure and nesting | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-042 | Generic declarations, bases and constraints | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-043 | Preserve declared compact C# type forms | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-044 | Compact using directives preserve source context | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-045 | Compact callable signatures, bodies and interpolation boundaries | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-046 | Fields, enum values and member initializers | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-047 | Explicit interface member qualification | pending | 0/2 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-048 | C# lexical boundaries for embedded payloads | pending | 0/2 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 conformance |
| FR-TCS-049 | Byte-bounded typed C# escape framing | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-050 | Typed escape role and declared Roslyn kind validation | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-051 | Compilation-unit extern and global-attribute escapes | pending | 0/5 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-052 | AST file-scoped namespace and record-body preservation | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-053 | Bounded AST file-scoped documentation preservation | pending | 0/5 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-054 | Bounded AST file-scoped block-comment proof | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-055 | Dual full-tree and exact-token AST normalization proof | pending | 0/5 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-056 | Ordered root nullable-context transitions | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-057 | Nearest-method AST warning-pragma preservation | pending | 0/4 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-058 | Supported SIG public documentation trivia | pending | 0/3 | Reviewed definition; implementation not assessed | 192 reconciliation;193–195,218 fidelity |
| FR-TCS-059 | Reconstruct every original TXT source byte | pending | 0/2 | Reviewed definition; implementation not assessed | 192 residual reconciliation;199–201;219–221 |
| FR-TCS-060 | Record and validate TXT source metadata | pending | 0/2 | Reviewed definition; implementation not assessed | 192 residual reconciliation;199–201;219–221 |
| FR-TCS-061 | Validate complete TXT segment and token evidence | pending | 0/3 | Reviewed definition; implementation not assessed | 192 residual reconciliation;199–201;219–221 |
| FR-TCS-062 | Generate UTF-8 TXT sidecars with provable linear offset work | pending | 0/3 | Reviewed definition; implementation not assessed | 192 residual reconciliation;199–201;219–221 |
| FR-TCS-063 | Bind explicit TXT reconstruction artifacts and failure diagnostics | pending | 0/3 | Reviewed definition; implementation not assessed | 192 residual reconciliation;199–201;219–221 |
| FR-TCS-064 | Apply bounded TXT I/O and explicit output routing | pending | 0/2 | Reviewed definition; implementation not assessed | 192 residual reconciliation;199–201;219–221 |
| FR-TCS-065 | Preserve every permanent diagnostic registry entry | pending | 0/37 | Reviewed definition; implementation not assessed | 192 registry reconciliation;all affected slices |
| FR-TCS-066 | Produce and consume the versioned diagnostic envelope | pending | 0/3 | Reviewed definition; implementation not assessed | 192 registry reconciliation;all affected slices |
| FR-TCS-067 | Provide exactly one correctly based diagnostic location | pending | 0/3 | Reviewed definition; implementation not assessed | 192 registry reconciliation;all affected slices |
| FR-TCS-068 | Keep diagnostic meaning consistent across operation surfaces | pending | 0/2 | Reviewed definition; implementation not assessed | 192 registry reconciliation;all affected slices |
| FR-TCS-069 | Pin token-counting inputs and preserve experiment identity | pending | 0/2 | Reviewed definition; implementation not assessed | 195 first report;199–201 aliases;218 final report |
| FR-TCS-070 | Apply exact portable compact candidate selection gates | pending | 0/3 | Reviewed definition; implementation not assessed | 195 first report;199–201 aliases;218 final report |
| FR-TCS-071 | Qualify aliases by measured tokenizer profile rather than spelling length | pending | 0/3 | Reviewed definition; implementation not assessed | 195 first report;199–201 aliases;218 final report |
| FR-TCS-072 | Distinguish fixture measurement status from executable conformance | pending | 0/2 | Reviewed definition; implementation not assessed | 195 first report;199–201 aliases;218 final report |
| FR-TCS-073 | Retain complete model-repair experiment evidence and fair accounting | pending | 0/3 | Reviewed definition; implementation not assessed | 195 first report;199–201 aliases;218 final report |
| FR-TCS-074 | Expose the documented library and public contract types | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-075 | Provide asynchronous cancellation-aware engine operations and structured expected failures | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-076 | Define independently configurable resource-limit defaults and domains | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-077 | Reject oversized inputs before expensive decoding or structural work | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-078 | Bound diagnostics, operation duration and caller cancellation across every stage | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-079 | Preserve limit-option overload and reconstruction compatibility | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-080 | Expose the complete documented CLI command grammar | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-081 | Apply the common CLI option and result contract to every command | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-082 | Produce reproducible versioned alpha packages and integration evidence | pending | 0/2 | Reviewed definition; implementation not assessed | 192 API/CLI alignment;219–221 release |
| FR-TCS-083 | Validate TCS/2 Context schema obligations | pending | 0/19 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-084 | Validate TCS/2 C# AST Migration Inventory schema obligations | pending | 0/17 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-085 | Validate TCS/2 Hermetic C# Generator Replay Receipt schema obligations | pending | 0/35 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-086 | Validate TCS/2 C# Migrated Output Token Report schema obligations | pending | 0/27 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-087 | Validate TCS/2 pinned C# project context schema obligations | pending | 0/28 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-088 | Validate TCS/2 Pinned Public C# Analyzer and Generator Replay Receipt schema obligations | pending | 0/41 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-089 | Validate TCS/2 Fixture Manifest schema obligations | pending | 0/15 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-090 | Validate TCS/2 Roslyn case-discovery inventory schema obligations | pending | 0/17 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-091 | Validate TCS/2 Roslyn source-extraction inventory schema obligations | pending | 0/13 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-092 | Validate TCS/2 Roslyn parity corpus manifest schema obligations | pending | 0/21 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-093 | Validate TCS/2 Roslyn semantic program inventory schema obligations | pending | 0/16 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-094 | Validate TCS/2 Roslyn pinned source inventory schema obligations | pending | 0/14 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-095 | Validate TCS/2 Roslyn upgrade delta schema obligations | pending | 0/11 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-096 | Validate TCS/2 toolchain identity schema obligations | pending | 0/17 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-097 | Canonicalize JSON and verify content-addressed context identities | pending | 0/3 | Reviewed definition; implementation not assessed | 199–201;fidelity regression throughout |
| FR-TCS-098 | Bind explicit document kind, profile and reconstruction context | pending | 0/3 | Reviewed definition; implementation not assessed | 199–201;fidelity regression throughout |
| FR-TCS-099 | Resolve bounded trustworthy context artifacts without implicit execution | pending | 0/2 | Reviewed definition; implementation not assessed | 199–201;fidelity regression throughout |
| FR-TCS-100 | Serialize canonical versioned symbol envelopes and nominal identities | pending | 0/3 | Reviewed definition; implementation not assessed | 199–201;fidelity regression throughout |
| FR-TCS-101 | Preserve every supported recursive type and signature facet in symbol identity | pending | 0/4 | Reviewed definition; implementation not assessed | 199–201;fidelity regression throughout |
| FR-TCS-102 | Distinguish original and constructed symbol identities | pending | 0/3 | Reviewed definition; implementation not assessed | 199–201;fidelity regression throughout |
| FR-TCS-103 | Validate binding observations and cache freshness independently of symbol keys | pending | 0/3 | Reviewed definition; implementation not assessed | 199–201;fidelity regression throughout |
| FR-TCS-104 | Enforce TXT sidecar integer wire-domain bounds | pending | 0/1 | Reviewed definition; implementation not assessed | Before each consuming feature;219–221 schema freeze |
| FR-TCS-105 | Parse an unambiguous canonical TCSP byte stream | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-106 | Bind patches to complete immutable snapshot evidence | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-107 | Construct deterministic structural TCSP anchor maps | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-108 | Evaluate every TCSP assertion against the immutable base | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-109 | Replace and delete only valid TCSP structural slots | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-110 | Insert and move TCSP nodes through immutable list gaps | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-111 | Reject TCSP conflicts before candidate publication | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-112 | Perform bounded semantic symbol renames | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-113 | Validate immutable-base context updates and derived identities | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-114 | Publish TCSP results as one compare-and-swap transaction | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-115 | Bound TCSP work and reject unsupported compatibility contracts | pending | 0/2 | Reviewed definition; implementation not assessed | 196–198;207,209–212 integration |
| FR-TCS-116 | Capture exact pinned evaluated-project inputs | pending | 0/4 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-117 | Isolate project evaluation without mutating pinned sources | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-118 | Preserve restore security and project-capture claim boundaries | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-119 | Replay complete hermetic generator inputs through the real executor | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-120 | Prove hermetic replay timeout and process-tree cleanup | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-121 | Validate hermetic no-op observations and generator-visible behavior | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-122 | Reproduce pinned public components only in the explicit replay lane | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-123 | Verify public replay runtime binding evidence within its declared scope | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-124 | Publish reproducible public replay receipts without source mutation | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-125 | Evaluate every pinned Storage document through the AST fidelity pipeline | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-126 | Acquire generated source bytes through race-resistant verified handles | pending | 0/3 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-127 | Measure exact in-memory migrated outputs with a reproducible Storage report | pending | 0/4 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-128 | Validate complete conformance fixtures as data before authorized execution | pending | 0/4 | Reviewed definition; implementation not assessed | 192,202 public evidence;195/218 token proof |
| FR-TCS-129 | Pin and reproduce the full compiler dependency closure | pending | 0/2 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-130 | Enforce runtime compiler and component identity closure | pending | 0/2 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-131 | Generate exact platform-scoped toolchain identities and migration deltas | pending | 0/3 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-132 | Gate future Roslyn upgrades and cache identities on complete evidence | pending | 0/3 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-133 | Acquire and verify the complete pinned Roslyn source inventory | pending | 0/3 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-134 | Discover all attributed Roslyn declarations without executing test rows | pending | 0/4 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-135 | Extract source candidates with conservative syntax-only roles | pending | 0/3 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-136 | Materialize static Roslyn programs with exact invocation provenance | pending | 0/3 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-137 | Promote parity-manifest lifecycle only from complete independent evidence | pending | 0/3 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-138 | Port the entire upstream C# validation and harness universe with explicit denominators | pending | 0/3 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-139 | Produce full-denominator Roslyn token and repair reports | pending | 0/2 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-140 | Close the complete public baseline denominator reproducibly | pending | 0/2 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-141 | Prove workspace, language-service and debugger interaction parity with typed adapters | pending | 0/2 | Reviewed definition; implementation not assessed | 192–195 upstream/toolchain;202 public corpus;218 closure |
| FR-TCS-142 | Propagate deterministic public adapter outcomes with bounded isolated execution | pending | 0/3 | Reviewed definition; implementation not assessed | 192 harness reconciliation;all adapter uses |
| FR-TCS-143 | Make agent workflows query-first through the shared language engine | pending | 0/2 | Reviewed definition; implementation not assessed | 203–205,208–212 |
| FR-TCS-144 | Separate language graph identities and rest versus editor freshness | pending | 0/2 | Reviewed definition; implementation not assessed | 203–205,208–212 |
| FR-TCS-145 | Audit every changed rest commit and suppress rejected-edit side effects | pending | 0/2 | Reviewed definition; implementation not assessed | 203–205,208–212 |
| FR-TCS-146 | Synchronize editor edits and diagnostics without overwriting dirty buffers | pending | 0/2 | Reviewed definition; implementation not assessed | 206–207,209–217 |
| FR-TCS-147 | Report exact changed-span coverage with known and unknown states | pending | 0/4 | Reviewed definition; implementation not assessed | 208–212,217 |
| FR-TCS-148 | Return honest impacted-test outcomes for every edit result | pending | 0/3 | Reviewed definition; implementation not assessed | 208–212,217 |
| FR-TCS-149 | Monitor source and dependency changes with explicit cache freshness | pending | 0/3 | Reviewed definition; implementation not assessed | 210–212 |
| FR-TCS-150 | Cache immutable AST and semantic observations under complete identities | pending | 0/3 | Reviewed definition; implementation not assessed | 210–212 |
| FR-TCS-151 | Deliver explicit VS Code and VS2022 language-service capabilities | pending | 0/3 | Reviewed definition; implementation not assessed | 213–217 |
| FR-TCS-152 | Integrate debugging only for explicitly supported source-mapped lanes | pending | 0/3 | Reviewed definition; implementation not assessed | 213–217 |
| FR-TCS-153 | Use Microsoft command-line parsing and common repository conventions everywhere | pending | 0/3 | Reviewed definition; implementation not assessed | 192 all-CLI standardization |
| FR-TCS-154 | Freeze a complete binary and distribution contract before release | pending | 0/3 | Reviewed definition; implementation not assessed | 219–221 distribution freeze |
| FR-TCS-155 | Validate complete installation and update lifecycles per distribution lane | pending | 0/2 | Reviewed definition; implementation not assessed | 219–221 distribution/lifecycle |
| FR-TCS-156 | Make performance acceptance measurable across cold and warm workflows | pending | 0/2 | Reviewed definition; implementation not assessed | 212,217,221 performance |
| FR-TCS-157 | Expose complete normative traceability and artifact requirement identities | pending | 0/2 | Reviewed definition; implementation not assessed | 192 definition reconciliation;each feature;221 final evidence |

## Planned order of implementation

This is the sequence from the corrected saved completion plan, not a new
authorization to execute it. Each range contains separate hostile-gated slices;
Slice 195 also contains individually gated shards. Numbers are ordering labels,
not time estimates. No ETA is asserted.

The FR column is a roadmap coverage summary, including dependencies and
regression obligations. It does not create new authoritative MCP mappings.

| Order | Slice(s) | Deliverable and exit boundary | FR coverage | Existing owner / ownership gap |
| --- | --- | --- | --- | --- |
| 0 | Recovery prerequisite | Finish the full rejected Slice 191 rollback under explicit renewed instruction; preserve the accepted Slice 190 evidence. Documentation publication is not rollback completion. | Accepted baseline for every FR | Recovery boundary in the corrected plan; work remains paused. |
| 1 | 191 | Retry only the three named floating-point, overload-selection, and nullable-conversion cases through the public TCS/2 CLI, with independent Roslyn compilation/execution and hostile false-credit rejection. No Windows service, privileged broker, installer, or machine ACL provisioning. Stop after accepted closure; do not auto-advance. | FR-TCS-015; conformance/source-mode and CLI regression obligations for FR-TCS-006, FR-TCS-008, FR-TCS-010 | PLAN-TCS2-023; PLAN-TCS2-018 infrastructure |
| 2 | 192 | Reconcile legacy acceptance criteria and dependency/status contradictions; define and apply one Microsoft System.CommandLine methodology across every CLI; persist missing, collision-checked feature mappings before affected implementation. | FR-TCS-001 through FR-TCS-010 residuals/regressions; reviewed expanded mapping register | PLAN-TCS2-008 through PLAN-TCS2-014 residuals; PLAN-TCS2-024 |
| 3 | 193 | Account for the entire in-scope upstream test-code universe, support files, data rows, assertions, and required platform lanes with stable identities. Method-level counts alone are insufficient. | FR-TCS-006, FR-TCS-008, FR-TCS-015 | PLAN-TCS2-018, PLAN-TCS2-023 |
| 4 | 194 | Reproducible one-to-one TCS/2 ports of upstream test/harness code and inputs; typed runtime/diagnostic/emit/generator/workspace/debug adapters; separate OS-isolation gate before arbitrary imported code executes. | FR-TCS-006, FR-TCS-008, FR-TCS-015 | PLAN-TCS2-018, PLAN-TCS2-023 |
| 5 | 195 | Hostile-gated compiler shards: syntax, binding, symbols, emit, analyzers/generators, and scripting. Produce the first full-denominator Roslyn tokenizer report with pinned o200k_base/cl100k_base implementations and vocabulary hashes. | FR-TCS-001, FR-TCS-002, FR-TCS-006, FR-TCS-008, FR-TCS-015 | PLAN-TCS2-018, PLAN-TCS2-023 |
| 6 | 196-198 | Production TCSP parser/contracts, atomic application, then security/resource/recovery closure. Publish committed revisions; do not claim arbitrary multi-file rename is atomic. | FR-TCS-004; preserve FR-TCS-003 and extend FR-TCS-009 | PLAN-TCS2-011 |
| 7 | 199-201 | Durable context storage, tokenizer-gated aliases, using/extern-alias restoration, then independent compilation and binding-fidelity proof. | FR-TCS-001, FR-TCS-005, FR-TCS-006, FR-TCS-009 | PLAN-TCS2-012, PLAN-TCS2-013; exact-TXT residuals reconciled from PLAN-TCS2-014 |
| 8 | 202 | Complete the public McpServer baseline corpus using evaluated project/reference/analyzer/generator inputs, detached-root reproducibility, and semantic evidence. Reconfirm its recorded 1,332-file denominator. This is corpus validation, not MCP Server infrastructure development. | FR-TCS-006, FR-TCS-008; FR-TCS-005 fidelity dependency | PLAN-TCS2-017 |
| 9 | 203-208 | Shared protocol/state contracts, analysis strategies, workspace engine, LSP fundamentals, edits/refactorings, then audit and impacted testing. Exactly one Tcs2.LanguageHost and one LanguageEngine own simultaneous LSP/MCP state. | FR-TCS-011 through FR-TCS-014; FR-TCS-006 through FR-TCS-008 conformance/guidance | PLAN-TCS2-016, PLAN-TCS2-020 |
| 10 | 209-212 | TCS/2 MCP coding tools, live AST/dependency monitoring, content-addressed cache, and complete agent/performance workflows on the same host. Define numerical budgets and measure cold/warm performance; faster RAM is not proof by itself. | FR-TCS-011 through FR-TCS-014; FR-TCS-006 through FR-TCS-008 conformance/guidance | PLAN-TCS2-022 |
| 11 | 213-217 | Capability matrix; VS Code extension; Visual Studio 2022 VSIX; source maps/debugging; cross-editor lifecycle, accessibility, and performance acceptance. Include highlighting, suggestions, refactorings, breakpoints, stepping, and supported debug behavior. | FR-TCS-011 through FR-TCS-014 integration; editor/debugger-specific acceptance is now explicit in FR151–152 | PLAN-TCS2-021 |
| 12 | 218 | Execute remaining workspace, language-service, debugger, Edit-and-Continue, platform, and support shards. Prove every required code/input port, row, assertion, and platform; refresh the full source/TCS/patch/repair-token report. Only this gate can make complete Roslyn-suite parity available. | FR-TCS-001, FR-TCS-002, FR-TCS-006, FR-TCS-008, FR-TCS-015 | PLAN-TCS2-018, PLAN-TCS2-023 |
| 13 | 219-221 | Freeze product/API/schema/protocol/cache contracts and MSBuild integration; build reproducible packages and provenance; validate install/upgrade/repair/rollback/uninstall, editor packages, documentation, and artifact/source parity. Actual publication/deployment needs separate authority. | FR-TCS-007, FR-TCS-009, FR-TCS-010 and release acceptance across all product FRs | Dedicated release/distribution owner and missing mappings must be assigned during 192 catch-up; the saved plan does not name a release TODO. |


## Remaining execution and publication gates

- The definitions now explicitly cover all-CLI System.CommandLine/style (FR153), shared MCP watchers/cache (FR149–150), both editors/debugging (FR151–152), complete binary/distribution inventory (FR154), lifecycle acceptance (FR155), and measurable performance (FR156). These are requirements, not delivered features.
- Exact supported platform/version matrices, numerical performance budgets and release ownership remain required implementation/planning outputs. No new values or release TODO ownership are invented here.
- Legacy TODO dependency/title reconciliation and the triage placeholder remain visible; no TODO status or execution plan was advanced in this documentation-only pass.
- See the [projection guide](docs/requirements/README.md) for local exports. The [use-case catalog](docs/audits/2026-11-26-use-cases.md) identifies 11 Draft workflows in MCP and 42 additional definitions retained locally. A local definition or diagram is not a persisted workflow.

Every implementation slice requires independent hostile validation before the next slice. The approved model split remains GPT-5.6 Sol High for coding and GPT-6 Astra Extra High for hostile review, with zero unresolved blocker/high/medium findings and all required execution gates passing. Definition review does not satisfy those execution gates. Unknown, stale, unsupported, uncovered, skipped or infrastructure-failed evidence never becomes passed.

MCP is authoritative for definitions/status; hash-bound hostile receipts establish definition acceptance only. Refresh from live records after any accepted requirement/status change. No executable parity, full test coverage, release completion or rollback completion follows from this roadmap.

## Provenance

- Current FR/TR/TEST/mappings read directly from MCP for `F:\GitHub\TCS2` on 2026-09-07 UTC.
- Planned order retained from the corrected completion plan dated 2026-09-06, SHA256 `F5DF457B5B2E7BB84D118C5E882B636B3053A4AE6D32500D4CB4108CB8E246EB`; no ETA or updated TODO-graph readiness is asserted.
- Effective requirements, decisions, exact hashes, historical exclusions, persistence readbacks and remaining UC projection limitation are indexed under `docs/requirements/specification-catch-up`.
