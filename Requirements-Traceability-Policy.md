# Requirements Traceability Policy

MCP is the source of truth for TCS/2 FR, TR, TEST, TODO, and mapping records. Markdown files in this repository are projections or handoff documents; do not treat them as authoritative input for requirement state.

## Required Chain

This is the traceability chain for a normative behavior. The historical P5 gate applied to its then-approved scope:

1. FR requirement for the user-visible outcome.
2. TR requirement for the public contract or technical constraint.
3. TEST requirement for executable or human validation.
4. Fixture, schema, grammar clause, benchmark, walkthrough, or report that supplies evidence.
5. Source and named test references for any claim of implemented behavior, with a run that proves the criterion.

A requirement without a downstream TEST or evidence artifact is incomplete. A TEST without a linked FR/TR is incomplete. Fixture and benchmark artifacts must list all applicable FR/TR/TEST IDs.

## Status Rules

- `pending`: accepted requirement or test exists, but no implementation/evidence has started.
- `in_progress`: implementation, fixture, documentation, or validation work is underway.
- `completed`: all acceptance criteria are satisfied and evidence links are recorded.
- `deferred`: explicitly out of the current scope with a documented reason.

Never mark a gate, TODO, FR, TR, or TEST complete because a document merely describes intended behavior. Completion requires current evidence.

## Projection Rules

Regenerate requirement projections from MCP after requirement or mapping changes. Projection files must preserve MCP IDs, titles, status, priority, acceptance criteria, and mappings. If projections disagree with MCP, MCP wins and the projection must be regenerated.

## P5 Exit Rule

The [RFC changelog](../rfc/CHANGELOG.md) records human V2 approval on 2026-07-10 and explicitly defers the public baseline migration and Roslyn test-corpus proof. P5 was not approval of the 142 granular FRs added later, executable parity, or the current tree. For current evidence and discrepancies, see the [project review](../audits/2026-11-26-project-review.md). The generated coverage matrix reports presence as `Tracked`, not implementation status.
