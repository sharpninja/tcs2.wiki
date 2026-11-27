# Risk Register

| ID | Risk | Impact | Mitigation | Requirement links | Status |
|---|---|---|---|---|---|
| RISK-TCS-001 | Compact syntax loses required C# fidelity. | Invalid reconstruction or semantic drift. | Typed escapes, Roslyn structural equivalence, binding validation, txt sidecars. | FR-TCS-005, TR-TCS-ESCAPE-001, TEST-TCS-004, TEST-TCS-006 | Open |
| RISK-TCS-002 | Token savings are character savings, not tokenizer savings. | False value claims. | Portable and model-specific tokenizer gates with reproduced corpus counts. | FR-TCS-001, TR-TCS-MEASURE-001, TEST-TCS-009 | Open |
| RISK-TCS-003 | Patches apply to stale or ambiguous locations. | Corrupt edits. | Base hash, assertions, snapshot-local anchors, atomic rollback. | FR-TCS-004, TR-TCS-PATCH-001, TEST-TCS-007 | Open |
| RISK-TCS-004 | Context elision hides necessary usings or aliases. | Binding drift. | Canonical context JSON, using order/state capture, symbol keys, binding fixtures. | FR-TCS-005, TR-TCS-CONTEXT-001, TEST-TCS-008 | Open |
| RISK-TCS-005 | Model-facing docs drift from RFC clauses. | Agents invent behavior. | Guides reference RFC and fixture IDs; validation checks cross references. | FR-TCS-007, TEST-TCS-010, TEST-TCS-011 | Open |
| RISK-TCS-006 | MCP projections are edited by hand. | Requirements database and docs diverge. | AGENTS and requirements README declare MCP as source of truth. | FR-TCS-006, TEST-TCS-010 | Mitigated |
