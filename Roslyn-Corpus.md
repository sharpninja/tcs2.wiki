# Tcs2.RoslynCorpus

`Tcs2.RoslynCorpus` is the deterministic acquisition and inventory CLI for the
Roslyn parity corpus. It uses Microsoft's `System.CommandLine` package and reads
immutable Git objects at the commit pinned by the checked parity manifest. It never
uses the repository working tree. Its discovery and extraction commands assign stable identities
and typed non-passing dispositions, but never claim TCS/2 equivalence.

## Acquire the pinned objects

A blob-filtered clone can make object-by-object inspection unexpectedly slow.
Hydrate the pinned snapshot in one request before capture:

```powershell
git -c maintenance.auto=false -C <roslyn-object-database> fetch --refetch --no-filter --depth=1 --no-tags --no-write-fetch-head origin 35d9211b841e7613c1d2f8f5af6d628ace696c4c
```

The object database must have an `origin` URL equivalent to the repository URL
in the contract. URL normalization accepts an optional `.git` suffix and the
standard GitHub SSH form.

Capture and verification set `GIT_NO_LAZY_FETCH=1` and
`GIT_NO_REPLACE_OBJECTS=1`. The object database must therefore be fully
hydrated before either command runs: missing objects fail locally without
network retrieval, and replacement-object configuration cannot change the
pinned commit or blob identities.

## Capture

```powershell
dotnet run --project tools/Tcs2.RoslynCorpus -- capture --repository <roslyn-object-database> --contract spec/fixtures/csharp-baselines/roslyn-5.9.0-parity-manifest.json --output spec/fixtures/csharp-baselines/roslyn-5.9.0-source-inventory.json
```

Capture fails if the output exists with different bytes. Use `--force` only
when intentionally replacing the checked inventory after reviewing the pinned
contract change.

## Verify

```powershell
dotnet run --project tools/Tcs2.RoslynCorpus -- verify --repository <roslyn-object-database> --contract spec/fixtures/csharp-baselines/roslyn-5.9.0-parity-manifest.json --inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-source-inventory.json
```

Verification regenerates the complete inventory and requires byte-for-byte
identity. The inventory records Git mode and object ID, byte length, SHA-256,
classification, and a non-passing disposition for every path beneath all 13
candidate roots. The source inventory remains a path-level Slice 187 artifact:
all 2,599 entries are non-passing and `equivalenceClaimed` is false.

## Discover test declarations

```powershell
dotnet run --project tools/Tcs2.RoslynCorpus -- discover --repository <roslyn-object-database> --contract spec/fixtures/csharp-baselines/roslyn-5.9.0-parity-manifest.json --source-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-source-inventory.json --output spec/fixtures/csharp-baselines/roslyn-5.9.0-case-inventory.json
```

Discovery parses immutable UTF-8 C# blobs with the package-pinned Roslyn
5.9.0 syntax API in Preview mode. It starts with an empty external symbol set,
then iteratively neutralizes every nested conditional directive without changing
source coordinates so declarations in every `#if`, `#elif`, and `#else` branch
are inventoried. Active syntax supplies marker and data identity while the matching
neutralized method supplies method, containing-type attribute, and base-list
guard spans. Roslyn attribute nodes and tokens detect assembly or module targets
even when skipped conditional text places them inside a namespace; a conditional
global target defers every discovered case in that file as preprocessor-controlled.
Any containing partial type also fails closed as an unclassified host guard until
cross-file type-part metadata is united. Any declaration or marker controlled by
conditional directives, non-UTF-8 files, active-configuration parse diagnostics,
dynamic theory data, explicit upstream skips, containing-type guards, unresolved
base-type execution semantics, assembly or module attributes, and unknown
auxiliary host attributes receive typed `deferred` dispositions.

Test markers and data sources use exact allowlists; suffix or substring guesses
cannot create cases or data-source records. Every attributed method is assigned
either a stable test-case identity or an explicit non-test ledger identity.
Inline and dynamic data-source identities remain child records rather than
materialized test-row cases. Every case, file, and non-test record has
`countsAsPass: false`, and case/non-case digests cover source coordinates.

The checked Slice 188 inventory accounts for all 2,599 source paths, 97,728 test
declarations, and 81 attributed non-test methods. It records 299 conditionally
controlled cases, 5,999 pending declarations, 91,729 deferred declarations,
13,341 static data-source attributes, 6,687 dynamic data-source attributes, and
zero passing cases. Its compact canonical JSON encoding is 55,723,126 bytes.

## Verify discovery

```powershell
dotnet run --project tools/Tcs2.RoslynCorpus -- verify-discovery --repository <roslyn-object-database> --contract spec/fixtures/csharp-baselines/roslyn-5.9.0-parity-manifest.json --source-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-source-inventory.json --case-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-case-inventory.json
```

Verification regenerates the entire case ledger from the pinned Git objects and
requires byte-for-byte equality. The reference harness independently hashes the
checked bytes, binds that hash to `manifest.discovery.hash`, and validates the JSON
schema, source-inventory linkage, per-file case counts, case IDs, ordering,
aggregate counts, digests, and the zero-pass invariant.

## Extract source candidates and metadata anchors

```powershell
dotnet run --project tools/Tcs2.RoslynCorpus -- extract --repository <roslyn-object-database> --contract spec/fixtures/csharp-baselines/roslyn-5.9.0-parity-manifest.json --source-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-source-inventory.json --case-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-case-inventory.json --output spec/fixtures/csharp-baselines/roslyn-5.9.0-extraction-inventory.json
```

Slice 189 reads only immutable Git blobs for the 5,999 pending declarations and
maps every one of the 97,728 discovered case IDs into a new extraction ledger.
It records exact string-expression spans and hashes, statically decoded value
hashes, conservative exact-rule roles, and syntactic parse-option, reference,
and expected-diagnostic anchors. Nested local functions and anonymous functions
are excluded from their containing test; string expressions inside interpolation
holes remain visible but unclassified unless they independently match an exact
role rule. It never stores decoded source programs. Deferred upstream cases are
carried unchanged and are not re-evaluated.

The checked ledger contains 16,311 candidates across 5,638 cases: 16,015
strict-UTF-8 static literals, five literals whose decoded values contain invalid
Unicode scalar sequences, 291 interpolated strings, 1,501 exact-rule C# inputs,
582 exact-rule expected-C# expressions, and 14,228 deliberately unclassified
expressions. Invalid-scalar literals remain visible but are not statically decoded
or materialized.
There are 634 still-pending extraction cases, 361 deferred cases without a
candidate, 5,004 deferred cases with at least one unclassified candidate, and
zero passing cases. Metadata anchors remain syntactic only.

## Verify extraction

```powershell
dotnet run --project tools/Tcs2.RoslynCorpus -- verify-extraction --repository <roslyn-object-database> --contract spec/fixtures/csharp-baselines/roslyn-5.9.0-parity-manifest.json --source-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-source-inventory.json --case-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-case-inventory.json --extraction-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-extraction-inventory.json
```

Verification regenerates the complete extraction from the pinned object database
and requires byte-for-byte equality. The reference harness independently checks
the schema, source and case linkages, one-to-one case mapping, identity formulas,
ordering, disposition equations, aggregate counts, digests, manifest pins, and
the no-materialized-source and zero-pass invariants.

## Materialize static source programs

```powershell
dotnet run --project tools/Tcs2.RoslynCorpus -- materialize-programs --repository <roslyn-object-database> --contract spec/fixtures/csharp-baselines/roslyn-5.9.0-parity-manifest.json --source-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-source-inventory.json --case-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-case-inventory.json --extraction-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-extraction-inventory.json --output spec/fixtures/csharp-baselines/roslyn-5.9.0-program-inventory.json
```

Slice 190 materializes only the 634 extraction cases whose candidates are fully
classified, strict-UTF-8 static literals. Exact source spans are re-read from the
immutable Git object database, expression and decoded-value hashes are rechecked,
and invalid high/low surrogate sequences fail closed. Invocation-classified
programs persist and digest their terminal method name, containing invocation
span, and invocation-expression hash. A code-fix pair is admitted only when its
input and expected programs share that exact invocation binding. The decoded C#
is grouped as 325 single-input cases, 308 code-fix input/expected pairs, and one
multi-input case. The checked artifact contains 944 programs: 636 C# inputs and
308 expected C# outputs.

Materialization is not parity execution. Parse options, compilation options,
references, expected diagnostics, analyzer inputs, and generator inputs remain
explicitly unresolved for every case. Oracles are typed where exact invocation
evidence permits, but remain unresolved. Consequently all 634 cases are
deferred, `countsAsPass` is false throughout, and the passing count is zero.

## Verify program materialization

```powershell
dotnet run --project tools/Tcs2.RoslynCorpus -- verify-programs --repository <roslyn-object-database> --contract spec/fixtures/csharp-baselines/roslyn-5.9.0-parity-manifest.json --source-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-source-inventory.json --case-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-case-inventory.json --extraction-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-extraction-inventory.json --program-inventory spec/fixtures/csharp-baselines/roslyn-5.9.0-program-inventory.json
```

Verification first regenerates and byte-checks the extraction inventory, then
regenerates all materialized programs from pinned Git blobs and requires exact
program-inventory bytes. The independent reference contract checks the schema,
cross-layer identity links, candidate-to-program mapping, strict UTF-8 lengths
and hashes, invocation containment and pair identity, group and oracle rules,
unresolved configuration states, aggregate accounting, full-coverage and payload
digests, manifest pins, and zero-pass invariant.

## Slice 191 runtime cohort: rejected, rollback pending

The accepted boundary is Slice 190 commit `a67ee2a`: 634 materialized cases,
944 programs, and zero executable parity credit. The subsequent three-case
semantic-execution checkpoint `1ad09c2` and dirty continuation were rejected.

A complete rollback was requested but did not finish. The semantic commands,
fixtures, and helpers may still be present; they must not be treated as accepted
or recommended execution paths. Service-specific directories were removed while
their solution references remain. See [Slice 191 Status](https://github.com/sharpninja/tcs2/blob/main/docs/decisions/Slice-191-Status.md).

A future attempt requires explicit instruction and final hostile acceptance.
The intended proof remains the three named floating-point, overload-selection,
and nullable-conversion cases through the public TCS/2 CLI and independent Roslyn
compilation/execution. It does not include a Windows service, privileged broker,
installer, or machine ACL provisioning.
