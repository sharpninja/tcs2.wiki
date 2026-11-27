# Public McpServer Project Context

The canonical real-world C# baseline is the public `sharpninja/mcpserver` repository at commit `b71bc5beef588a12e094aa3b379de782c6413c79`. Content truth comes from pinned Git objects, never the live McpServer worktree, and no C# source is vendored into TCS/2.

## Bounded Slice 164 contract

`mcpserver-storage-debug-anycpu-net10.0` is a validation-only project-context proof for `src/McpServer.Storage/McpServer.Storage.csproj`. Its machine contract is `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-project-context.json`; the contract schema is `spec/schemas/csharp-project-context.schema.json`.

The baseline manifest discovers project contexts by normalized relative path, exact byte length, SHA-256 identifier, and count. The context fixes these inputs before project evaluation:

- pinned repository, commit, solution, and project;
- `Debug`, `AnyCPU`, and `net10.0` MSBuild globals;
- requested and resolved .NET SDK versions plus `global.json` policy;
- exact project, central build, package, solution, editor-config, and restore-lock bytes;
- normalized parse and compilation options;
- source documents, project references, metadata references, analyzers, analyzer dependencies, generators, analyzer configs, AdditionalTexts, and workspace diagnostics.

Paths use `/`, are relative to the pinned repository root, TCS/2 artifact root, package root, or .NET installation root, and are ordered ordinally. Absolute paths, parent traversal, backslashes, duplicates, missing entries, extra entries, hash mismatches, option mismatches, and workspace diagnostics fail validation.

## Restore and security truth

The checked project-context evidence describes `NU1903` against `System.Security.Cryptography.Xml` 10.0.9 and records five high-severity advisories. Historical analysis used a detached restore with NuGet audit disabled to produce three lock files. These are retained observations about that capture.

This override is not a production-readiness or dependency-security approval. The advisory limitation remains open and must be visible in every project-context result.

## Byrd gate behavior

The historical `prerequisite-failed` record represented an unevaluated context. The checked `evaluated-analysis-only` record carries the observation from the detached, pinned project. The harness checks fields, hashes and manifest links without executing a new capture. It does not apply the full project-context JSON Schema to every instance. Current changes follow the [green mock gate](Agent-Operational-Guide.md#slice-workflow).
The capture treats `evaluation.sdk.resolvedVersion` as an exact installed-SDK identity. It queries only .NET SDK instances, requires one normalized three-part version match, validates the locator-provided MSBuild installation and host, registers that exact instance, and derives the SDK resolver directory, version, and CLI directory from the locator result before project evaluation. The template never supplies an executable or MSBuild path. A malformed, unavailable, ambiguous, non-absolute, or incomplete SDK selection fails with `PROJECT-CONTEXT-0001` and no stdout.

Because `MSBuildWorkspace` launches an SDK-resolving build host, validation creates a uniquely named, non-reparse evaluation copy under a canonical per-user application-data root. On Unix, the evaluation root and copy are forced to mode `0700` and the create-new selector `global.json` to `0600`; the tool does not use the shared `/tmp` root. It writes UTF-8 without BOM containing only the exact resolved version, `rollForward: disable`, and `allowPrerelease: false`; rejects reparse points in the pinned source root, its ancestors, or copied descendants; excludes the detached source's `.git` and `global.json`; evaluates the copied project; normalizes all reported paths back to the pinned repository root; restores the original process working directory; revalidates containment and reparse-point safety; and removes the copy after both success and post-workspace failure. The pinned solution and evaluated project trees are recursively hash-, length-, and timestamp-checked by the executable acceptance test and are never modified. This is a validation-only, one-shot executable that mutates process-global MSBuild/SDK selection state and is not a reusable in-process library surface.

Focused negative validation must prove fail-closed behavior for missing or extra inputs, noncanonical paths, duplicate entries, option mismatches, hash mismatches, workspace failures, and unexpected analyzer, analyzer-dependency, generator, reference, config, or AdditionalText identities. Analyzer dependency assemblies are recorded separately because they affect analyzer and generator loading even when they expose no entry point themselves.

## Reproduce the observation

1. Materialize commit `b71bc5beef588a12e094aa3b379de782c6413c79` into a detached directory from Git objects.
2. Keep NuGet audit enabled and preserve any advisory output. If the pinned dependency graph cannot restore with audit enabled, record the blocker. The checked historical artifacts can still be inspected.
3. Build `tools/Tcs2.ProjectContextCapture/Tcs2.ProjectContextCapture.csproj`, then run its executable with the detached root and checked project-context JSON as its two arguments.
4. Require exit code 0, empty stderr, and stdout exactly equal to the checked project-context bytes. When the template is already `evaluated-analysis-only`, the capture compares every observed field before writing any stdout; a mismatch exits 4 with no partial JSON.
5. Run `tools/Tcs2.ReferenceHarness/Tcs2.ReferenceHarness.csproj` and the focused `PublicProjectContextContractTests`.

The capture reads project options and file-backed inputs through `MSBuildWorkspace`. Its explicit metadata-inspection path does not request a compilation or invoke the replay driver. The workspace and MSBuild evaluate project inputs, so absence of component execution throughout evaluation requires separate evidence. Generated MSBuild analyzer configs replace the detached source-root prefix with `{pinned-repository-root}` and normalize line endings to LF before hashing.

## Explicit non-claims

Slice 164 captured project context only. The repository later added a bounded 127-document Storage AST inventory and separate public generator replay receipt. A hermetic probe uses non-empty analyzer-config and `AdditionalTexts` inputs. The pinned public context records zero `AdditionalTexts`. None of these artifacts covers all 1,332 baseline files in project mode.

Requirements: FR-TCS-006, FR-TCS-008, TR-TCS-CSRC-001, TEST-TCS-012, TEST-TCS-013.
## Pinned public analyzer/generator replay contract

The checked public replay context lists 10 analyzer assemblies, 2 analyzer dependencies, 11 generator assemblies, 3 analyzer-config documents, zero `AdditionalTexts`, and 127 source documents. The checked receipt `spec/fixtures/csharp-baselines/mcpserver-b71bc5beef58-storage-debug-anycpu-net10-generator-replay.json` records `evaluated-hermetic-public` with two runs on Windows x64. Its schema defines the receipt format. Matching the stored fields alone cannot establish which component bytes a fresh process executes.

The offline receipt check compares stored fields with inputs from the local SDK, runtime and context. It does not fetch the public repository or repeat the external execution. A different runtime patch can invalidate the check. Explicit reproduction requires the pinned source and matching toolchain, locked restore inputs and allowlisted components, and produces a separate child receipt. `networkRestorePerformed: false` records the absence of a restore invocation during replay. It supplies no operating-system network isolation. `--public-generator-replay-request` is an internal worker seam.
The `trustedPlatformBindings` receipt object is intentionally limited to trusted-platform assembly (TPA) unification performed by the replay load context. Each recorded request is resolved only to a direct, non-reparse child of the canonical parent of `typeof(object).Assembly.Location`, and the offline harness reparses both assembly identities and recomputes the resolved file hash. Paths remain portable under the literal `{runtime}` root token. This is not a claim that the object inventories every load: Roslyn/compiler and workspace hosts are already exact current-process identity-and-byte bindings, the project-graph host is an exact checked identity-and-hash binding, and retained dependencies and analyzer/generator components are exact request allowlist identity-and-hash bindings. A repeated TPA request deduplicates only when its complete resolution evidence matches; conflicting resolutions fail closed.



A completed receipt requires two byte-identical child receipts under the finite timeout, source byte/length/mtime equality, original-current-directory restoration, create-new output after validation, no partial output, and zero selector/materialization residue on success and failure. Source-state evidence uses `canonical-json-lf-sha256:v0:ordinal-authored-relative-path-byteLength-contentHash`: recursively enumerate regular authored-input files while excluding any path segment exactly `.git`, `bin`, or `obj`; normalize relative paths with `/`; sort paths ordinally; serialize a compact JSON array plus one LF whose objects have ordered `path`, `byteLength`, and `contentHash` properties; encode UTF-8 without BOM; and SHA-256 that payload. The recorded file count, summed byte length, and hash must match independently materialized before/after snapshots. Exact per-file last-write UTC equality is checked separately for mutation detection and is not embedded in the cross-materialization hash. The process boundary limits lifetime and cleanup but is not an operating-system security sandbox. The open `System.Security.Cryptography.Xml 10.0.9` NU1903 limitation remains, and Windows x64 reproduction does not establish Unix behavior.

The checked public replay receipt records two historical runs. A new reproduction requires its own source, toolchain and execution evidence. A `prerequisite-failed` receipt records a failed prerequisite and supplies no execution credit.

Requirements: FR-TCS-006, FR-TCS-008, FR-TCS-009, TR-TCS-CSRC-001, TEST-TCS-012, TEST-TCS-013.
