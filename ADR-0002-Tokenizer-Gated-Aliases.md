# ADR-0002: Tokenizer-Gated Aliases

Status: Accepted

## Decision

Aliases are not accepted because they look shorter. A shorthand is portable only when measured positive under both `o200k_base` and `cl100k_base`. A shorthand may be model-specific only under an explicit `model:<id>` profile.

## Rationale

Character count and token count diverge. A short spelling can increase repair rate or produce worse tokens for another model. The project value metric is total session cost, including repairs.

## Consequences

- `spec/benchmarks/benchmark-manifest.json` records tokenizer, corpus, and measured counts.
- Portable aliases must not be token-negative under either baseline tokenizer.
- Token claims stay provisional until reproduced.

Requirement links: FR-TCS-001, TR-TCS-ALIAS-001, TR-TCS-MEASURE-001, TEST-TCS-009.
