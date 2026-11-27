# ADR-0003: First-Release Compact Profiles and Patch Protocol

Status: Accepted

## Decision

The first release defines three CompactProfiles for DocumentKind `tcs`: `sig`, `ast`, and `txt`. TCSP is DocumentKind `tcsp` with protocol profile `patch`, not a fourth CompactProfile. RFC 0.2 supersedes the original draft's loose “four profiles” terminology without removing its four functional areas.

## Rationale

The source proposals include future profiles that remain deferred. The three compact profiles and separate patch protocol cover API reading, structural editing, exact text reconstruction, and patching.

## Consequences

- `sig` omits bodies but preserves API-relevant declaration data.
- `ast` preserves structural syntax and normalized trivia.
- `txt` requires sidecars for exact-byte reconstruction.
- TCSP patches are atomic and assertion-gated.

Requirement links: FR-TCS-003, FR-TCS-004, FR-TCS-005, TR-TCS-PROFILE-001, TR-TCS-PATCH-001, TR-TCS-TXT-001.
