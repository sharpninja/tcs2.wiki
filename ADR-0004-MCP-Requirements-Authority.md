# ADR-0004: MCP Requirements Are Authoritative

Status: Accepted

## Decision

FR/TR/TEST records, traceability mappings, and planning TODOs are created and updated through the mcpserver-codex-plugin. Markdown files are projections and handoff artifacts.

## Rationale

The workspace must support session continuity, auditability, and tool-backed requirement management. Treating Markdown as the origin would diverge from the MCP workflow contract.

## Consequences

- Agents update MCP first and regenerate documents after.
- `docs/Project/` remains the plugin export location.
- `docs/requirements/` mirrors the plugin export for the TCS2 documentation layout.

Requirement links: FR-TCS-006, FR-TCS-007, TEST-TCS-010.
