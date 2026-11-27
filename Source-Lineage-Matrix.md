# Source Lineage Matrix

Selector authority: RFC section-number strings in this historical matrix were
recorded against earlier drafts and are not current RFC 0.2 locators. Source
dispositions and provenance remain unchanged. Use the current
[effective requirement/source ledger](../requirements/specification-catch-up/L02-effective-clause-coverage.candidate.json)
and accepted decision receipts for semantic mapping; do not interpret the old
section numbers as current section links.

Status values: retained, modified, rejected, deferred, informative, contradicted.

Machine-readable ledger: `Source-Lineage-Ledger.json`.

| Source rule or proposal theme | Primary source | Disposition | TCS/2 decision | Requirement links | RFC section |
|---|---|---|---|---|---|
| Agent-facing compact syntax for C# | TCS, merged spec | modified | Compact TCS remains the token-efficient public wire syntax for agent-facing documents. Pure idiomatic C# source mode is also valid when no compact header is present. | FR-TCS-002, FR-TCS-008, TR-TCS-SYNTAX-001, TR-TCS-CSRC-001 | 4, 5, 9 |
| Idiomatic C# source for source generators | user correction, C# compiler ecosystem | retained | TCS/2 accepts pure C# compilation units without a TCS header and does not mix compact TCS syntax into those documents. | FR-TCS-008, TR-TCS-CSRC-001, TEST-TCS-012 | 4, 9, 14 |
| RSexp S-expression wire representation | RSexp | modified | RSexp ideas are retained only as validated internal structural nodes and optional debug dumps. | TR-TCS-STRUCT-001 | 10 |
| RCL prefix expressions | RCL | rejected | Prefix syntax is not default public wire syntax for TCS/2. | FR-TCS-002, TR-TCS-SYNTAX-001 | 4 |
| Numeric slots and numeric references | RCL | rejected | Default `#n` or `$n` slot references are not canonical wire syntax. | FR-TCS-002, TR-TCS-SYNTAX-001 | 4 |
| Context-backed compaction | RCL, merged spec | modified | Context JSON may elide usings and trivia only when reconstruction data is canonical and hash-addressed. | FR-TCS-005, TR-TCS-CONTEXT-001 | 7 |
| Token-saving aliases | RCL | modified | Aliases require portable or model-specific tokenizer evidence. | FR-TCS-001, TR-TCS-ALIAS-001, TR-TCS-MEASURE-001 | 8, 14 |
| Durable symbol keys | RCL | retained | RCL-derived durable symbol keys identify Roslyn symbols across local syntax motion. | FR-TCS-005, TR-TCS-SYMBOL-001 | 7 |
| Canonical formatting | TCS, merged spec | retained | Compact TCS uses UTF-8 without BOM, LF, two-space indentation, no tabs, and canonical modifier ordering. C# source mode preserves idiomatic C# formatting unless explicit formatting is requested. | TR-TCS-CANON-001, TR-TCS-CSRC-001 | 6 |
| `sig` profile | TCS, merged spec | retained | `sig` preserves API-relevant declarations and documentation while omitting bodies. | FR-TCS-003, TR-TCS-PROFILE-001 | 9 |
| `ast` profile | TCS, RSexp, merged spec | retained | `ast` preserves structural C# form with normalized non-byte-exact trivia. | FR-TCS-003, TR-TCS-PROFILE-001 | 9 |
| `txt` profile | merged spec | retained | `txt` reconstructs exact bytes through token-ordinal trivia sidecars. | FR-TCS-005, TR-TCS-TXT-001 | 9, 12 |
| TCSP patch protocol | RCL, merged spec | retained | TCSP uses snapshot-local anchors, base hashes, assertions, atomic ops, and rollback. | FR-TCS-004, TR-TCS-PATCH-001 | 11 |
| Complete C# coverage | TCS, RSexp | modified | Compact grammar covers common constructs. Pure C# source mode and typed escapes cover the rest. | FR-TCS-008, TR-TCS-ESCAPE-001, TR-TCS-CSRC-001 | 5, 10 |
| Stable diagnostics | merged spec | retained | Diagnostics have stable structured fields and schema validation. | TR-TCS-DIAG-001 | 13 |
| Semantic profile | RCL | deferred | Semantic profiles beyond source-mode `cs` are deferred until structural and binding conformance is stable. | TR-TCS-COMPAT-001 | 15 |
| VB and additional .NET languages | RSexp | deferred | C# is the first-release language. Other languages require future RFCs. | FR-TCS-006, TR-TCS-COMPAT-001 | 15 |
| Deployment and product runtime | merged plan | deferred | Deployment is out of scope until implementation, CI/CD, and Dev/Staging/Production targets exist. | FR-TCS-006 | 16 |

## Objective Value Criteria

TCS/2 value is accepted only when a reproducible benchmark records lower total session cost for input, output, and repair tokens per compiling, test-passing change for a named tokenizer profile and corpus shape. Pure C# source mode is valid syntax for fidelity and source-generator support, not a compression claim.

## Objective Viability Criteria

TCS/2 viability requires deterministic round trips, complete C# coverage through pure source mode, compact constructs, or typed escapes, safe atomic patching, source-generator-compatible C# handling, and reproducible measurement from checked-in fixture and benchmark metadata.
