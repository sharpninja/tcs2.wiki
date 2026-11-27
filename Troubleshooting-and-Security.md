# Troubleshooting and Security

## Common Failures

The registry defines the intended codes, severities, phases, and message templates. The alpha can return different locations and exit codes. [RFC 0.2 section 13](../rfc/TCS2-Draft-RFC-0.2.md#13-diagnostics-registry)

- `CLASSIFY-0001`: the TCS/2 header version or profile is unsupported.
- `CLASSIFY-0002`: compact declarations are mixed with idiomatic C# declarations.
- `CSRC-0001` or `CSRC-0002`: C# source fails Roslyn parsing or UTF-8 decoding.
- `GRAMMAR-0001`: compact syntax or canonical text cannot be parsed.
- `TCS2-ESCAPE-0001`: a typed C# escape has the wrong payload shape or kind.
- `EMIT-0001`: source syntax cannot be represented without semantic loss.
- `TXT-0003`, `TXT-0004`, or `TXT-0005`: reconstruction artifacts are missing, malformed, or inconsistent.
- `LIMIT-0001` through `LIMIT-0005`: a configured resource or duration limit was exceeded or invalid.
- `CLI-0001` through `CLI-0005`: a command, option, value, input path, or profile is invalid.
- `IO-0001`: an input or output artifact cannot be read or written.
- TCSP patch diagnostics are specified for future implementation. The current `validate` command can accept a `tcsp` header without checking the patch body.

JSON stderr is a versioned object with `schemaVersion` and `diagnostics`; it is not a bare diagnostic array. Each entry contains either `source` or `anchor`, never both.

## Security Rules

- Treat fixtures as data only. Enforce an external deadline on workers reading untrusted documents because the alpha scanner can overrun its cooperative timeout.
- Reject path traversal and absolute paths in fixture manifests unless explicitly whitelisted by a future RFC.
- Reject unknown structural kinds before constructing Roslyn syntax.
- Reject stale patch bases and failed assertions before mutation.
- Validate all context and sidecar files against schemas.
- Do not trust token claims without recorded tokenizer profile, corpus, and counts.

## Recovery

When validation fails, update MCP TODO state with the failing requirement or fixture ID, fix the smallest requirement-backed defect, regenerate projections when requirements changed, and rerun validation.
