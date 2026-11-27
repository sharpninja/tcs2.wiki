# ADR-0001: TCS Is Public Wire, RSexp Is Internal Structure

Status: Accepted

## Decision

TCS/2 uses TCS as the public agent-facing syntax. RSexp-style nodes are retained only as an internal validated structural model and optional debug or conformance output.

## Rationale

The source proposals conflict on wire shape. TCS is more readable for humans and agents, while RSexp gives useful structural validation. Separating public wire syntax from internal structural representation preserves both strengths without making agents speak S-expressions by default.

## Consequences

- Public docs and fixtures describe TCS and TCSP.
- Internal implementations may expose `--dump-sexp` for tests, but that output is not a normal interchange format.
- Unknown structural node kinds are rejected before Roslyn construction.

Requirement links: FR-TCS-002, FR-TCS-003, TR-TCS-SYNTAX-001, TR-TCS-STRUCT-001.
