# TCS/2 Production API and CLI Contract

This guide describes the alpha API and its intended behavior under PLAN-TCS2-019. The implementation limitations below affect validation, conversion, reconstruction, and cancellation.

Traceability: FR-TCS-009, FR-TCS-010, TR-TCS-API-001, TR-TCS-CLI-001, TR-TCS-LIMIT-001, TR-TCS-PACKAGE-001, TEST-TCS-014, TEST-TCS-015, TEST-TCS-016.

## .NET API surface

The local alpha library package is `SharpNinja.Tcs2.Core`, implemented by the `Tcs2.Core` assembly.

The current public API slices expose:

- `Tcs2Engine`
- `TcsDocumentKind`
- `TcsCompactProfile`
- `TcsDocument`
- `Tcs2DocumentClassification`
- `Tcs2ParseOptions`
- `Tcs2EmitOptions`
- `Tcs2Limits`
- `Tcs2ParseResult`
- `Tcs2EmitResult`
- `Tcs2ReconstructionRequest`
- `Tcs2ReconstructResult`
- `TcsDiagnostic`
- `TcsDiagnosticSeverity`
- `TcsSourceLocation`
- `TcsSyntaxKind`
- `TcsSyntaxNode`
- `TcsDocumentSyntax`
- `TcsTypeKind`
- `TcsTypeDeclarationSyntax`
- `TcsMemberKind`
- `TcsMemberDeclarationSyntax`

`Tcs2Engine` methods are async and cancellation-aware:

- `ClassifyAsync`
- `ParseAsync`
- `EmitAsync`
- `CanonicalizeAsync`
- `ToCSharpAsync`
- `GenerateTxtSidecarAsync` (existing cancellation-token overload and explicit-options overload)
- `ReconstructAsync`

The contract calls for structured `TcsDiagnostic` values for input errors. A malformed compact enum can instead reach an internal exception and CLI exit `70`. Expected API cancellation may use `OperationCanceledException` or a canceled awaitable. The CLI maps observed cancellation to `LIMIT-0005` and exit `4`. See [D05](../requirements/specification-catch-up/D05-api-package-decisions.md).

## Resource-limit contract

`Tcs2Limits.Default` defines a 64 MiB document/artifact limit, a 16 MiB typed C# escape payload limit, a maximum compact structural depth of 512, a maximum of 1,000 diagnostics, and a 30-second operation duration. Structural depth counts a top-level namespace or type declaration as depth 1 and increments for each nested namespace or type.

Every configured value must be positive, and the operation duration must be supported by `CancellationTokenSource.CancelAfter`. Invalid configurations fail closed with `LIMIT-0004`. Callers may explicitly lower or raise individual valid limits; the document limit independently bounds the total input even when the typed-escape limit is higher.

The classifier checks the document limit and inspects the prefix. The compact parser checks escape size, structural depth, and diagnostic count. Some parse paths decode the source before checking the escape limit. A limit on a single escape therefore does not bound the cost of decoding the whole document.

`Tcs2EmitOptions.Limits` configures emit, canonicalize, C# projection, and TXT sidecar generation. The existing positional `GenerateTxtSidecarAsync(document, cancellationToken)` overload uses the defaults. Some conversion paths observe cancellation only after work finishes.

`Tcs2ReconstructionRequest.Limits` applies limits to document, sidecar, and blob artifacts before allocation/read, caps reconstruction diagnostics, uses cancellation-aware file reads/writes, and observes the operation duration. A null request limit uses `Tcs2Limits.Default`.

The CLI exposes five limit options and uses bounded input reads. Duration checks are cooperative. A compact lexical scan can continue beyond `--timeout-ms` before cancellation is observed. Enforce a separate wall-clock deadline outside the process when handling untrusted input.

## Source classification contract

RFC 0.2 document kinds are:

- `cs`
- `tcs`
- `tcsp`

Compact profiles are:

- `sig`
- `ast`
- `txt`

`cs` and `tcsp` are not compact profiles.

Classification consumes the first non-UTF-8-BOM bytes:

- `tcs2 ` classifies as `TcsDocumentKind.Tcs`; this slice accepts only `tcs2 0.1 sig`, `tcs2 0.1 ast`, or `tcs2 0.1 txt` headers.
- `tcsp ` classifies as `TcsDocumentKind.Tcsp`; this slice accepts only `tcsp 0.1 patch` headers.
- A leading UTF-8 BOM is permitted before `tcs2 ` or `tcsp ` and does not change the document kind.
- Unsupported compact header versions, profiles, extra tokens, or malformed TCSP protocol profiles are rejected with `CLASSIFY-0001`.
- Every other input classifies as `TcsDocumentKind.Cs`.

Headerless compact-looking text is still ordinary C# source mode and receives Roslyn diagnostics if it is not valid C#.

A compact `tcs2` document whose body parses as ordinary C# declarations is rejected with `CLASSIFY-0002`. Compact declarations must stay compact or use a typed C# escape within its documented supported placement and fidelity boundaries rather than silently mixing source modes.

`Tcs2Engine.ToCSharpAsync` projects supported compact `tcs` documents to Roslyn-parseable C# source. It currently covers compact usings, namespace blocks, delegate signatures, type headers, enum members, fields, properties, methods, constructors, operators, events, indexers, nested types, and typed C# escapes when those constructs can be emitted as valid C#. Projection failures return diagnostics instead of partial source.

## Compact structural model contract

`ParseAsync` returns a `TcsDocument` with `Syntax` populated for compact TCS documents. The initial structural parser exposes immutable syntax nodes for document roots, namespace declarations, type declarations, and a bounded first member-declaration subset:

- `TcsDocumentSyntax` owns ordered child nodes.
- `TcsUsingDeclarationSyntax` records a top-level compact `use` payload without the C# `using` keyword or semicolon. Accepted payloads include namespace imports, `static` imports, aliases, and `global` forms validated through Roslyn using-directive parsing.
- `TcsNamespaceDeclarationSyntax` records a compact `ns <dotted.identifier>` declaration, the namespace-name source location, and ordered child nodes. Namespace blocks may contain compact `use`, nested `ns`, type declarations, and typed C# escapes.
- `TcsTypeDeclarationSyntax` records type kind, name, canonical leading attribute lists, visibility, canonical modifiers, generic type parameter names, optional primary-constructor parameter text, base type text, constraint clause text, source location, name location, and member children. For `TcsTypeKind.Delegate`, it also records `DelegateReturnTypeText` and `DelegateParameterText`; delegate declarations are single-line signatures and have no member block.
- `TcsMemberDeclarationSyntax` records member kind, name, optional type text, canonical leading attribute lists, visibility, canonical modifiers, member generic type parameter names, member constraint clause text, accessor keywords, optional raw parameter text, optional raw C# body text, body presence, source location, and name location.
- `TcsEnumMemberDeclarationSyntax` records enum member name, canonical leading attribute lists, optional raw value expression text, source location, and name location.
- The parser reports `GRAMMAR-0001` for many unsupported shapes. It can also accept misplaced escapes or text that projects extra declarations. Successful validation alone does not establish structural conformance.

This slice parses top-level compact using declarations such as `use System`, `use static System.Math`, and `use Text = System.String`, namespace blocks such as `ns Demo.Generated`, delegate signatures such as `public delegate TResult Mapper<in T, out TResult>(T value) where TResult : class`, and canonical type blocks such as `public static partial class Demo`, `[Generator] public partial class Demo`, `public record Point(int X, int Y)`, `public class Box<T>`, and `public class Repo<T> : IRepository<T> where T : class, new()` with two-space-indented braces. Namespace blocks use the same canonical block form and may contain compact using declarations, nested namespaces, delegate signatures, type declarations, and typed C# escapes. Nested type blocks and delegate signatures are valid type members and use two additional spaces per nesting level. Type headers support canonical leading declaration attribute lists before visibility/modifiers, simple generic parameter names, optional primary-constructor parameter text validated through a Roslyn record-primary-constructor probe, canonical leading generic parameter attribute lists, canonical `in`/`out` variance prefixes on type parameters, comma-separated base type text, and raw `where` constraint clause text. The currently supported member declarations are intentionally narrow and preserve complex type, parameter, operator, and body grammar as text for later typed parsing:

- `field`: `<visibility>? <modifier>* field <type-text> <name>`
- `prop`: `<visibility>? <modifier>* prop <type-text> <name> {<accessor>+}`. Property accessors are limited to `get`, `set`, and `init`; duplicates and combined `set init` are rejected.
- `fn`: `<visibility>? <modifier>* fn <return-type-text> <name>(<parameter-text>*) <where-clause>*` followed by `;`, a single-line balanced C# `{ ... }` body, or a balanced multi-line C# body whose opening `{` appears on the declaration line and whose closing `}` appears before the containing type close. Body delimiter scanning ignores braces inside ordinary string literals, verbatim string literals, raw string literals including interpolated raw-string delimiters, character literals, line comments, and block comments. `<name>` may include simple generic method parameters such as `Map<TIn, TOut>`.
- `ctor`: `<visibility>? <modifier>* ctor <type-name>(<parameter-text>*)` followed by `;`, a single-line balanced C# `{ ... }` body, or a balanced multi-line C# body whose opening `{` appears on the declaration line and whose closing `}` appears before the containing type close. Body delimiter scanning ignores braces inside ordinary string literals, verbatim string literals, raw string literals including interpolated raw-string delimiters, character literals, line comments, and block comments. The constructor name must exactly match the nearest containing compact type declaration name, excluding generic parameters. Constructor parameters reject extension-style `this` modifiers.
- `op`: `<visibility>? <modifier>* op <return-type-text> <operator-token>(<parameter-text>*)` followed by `;`, a single-line balanced C# `{ ... }` body, or a balanced multi-line C# body whose opening `{` appears on the declaration line and whose closing `}` appears before the containing type close. Body delimiter scanning ignores braces inside ordinary string literals, verbatim string literals, raw string literals including interpolated raw-string delimiters, character literals, line comments, and block comments. Operator declarations must be `public static`, validate deterministic C# parameter arity, and include the nearest containing compact type in the required C# source/target position: non-conversion operators need at least one matching parameter type, while `implicit` and `explicit` conversions need either the return type or source parameter type to match. The parser comparison is syntactic by unqualified type name after removing nullable annotations and generic arguments; arrays and pointers do not count as the containing type.

For any accepted single-line or multi-line body containing an interpolated string start (`$"`, `$@"`, `@$"`, or `$`-prefixed raw string), this slice also performs Roslyn syntax validation on a synthetic method body and rejects malformed interpolation holes before preserving the body text. This is interpolation-hole validation only; full Roslyn-equivalent body validation remains future work.

- `event`: `<visibility>? <modifier>* event <type-text> <name>` with an optional `{add remove}` accessor block. Event accessor blocks must contain exactly one `add` and one `remove` accessor.
- `index`: `<visibility>? <modifier>* index <type-text>(<parameter-text>*) {<accessor>+}`. Indexer accessors are limited to `get`, `set`, and `init`; duplicates and combined `set init` are rejected. Indexers require at least one parameter and reject `ref`, `out`, and `this` parameter modifiers. `in` and `params` indexer parameters are accepted when Roslyn accepts the parameter-list syntax.
- enum member: `[<attribute-list> ]<name>[ = <value-expression>]` inside `enum` type blocks only. Enum member payloads are Roslyn-validated through a synthetic enum declaration before preservation.

The non-enum member forms above may be prefixed with one or more canonical attribute lists before visibility and modifiers, for example `[Observable] public prop string Name {get set}`. C#-to-compact emission retains declaration-attribute order, moves canonical accessibility before non-accessibility modifiers, emits combined accessibility as `protected internal` or `private protected`, and sorts remaining type or member modifiers with the same context-specific order enforced by compact parsing. This reordering affects modifier tokens only; bodies and expression-body shape remain unchanged. The `ast` profile preserves record semicolon bodies with typed declaration or member escapes because compact type blocks always reconstruct brace-delimited bodies.

For `fn`, `<return-type-text>` may contain spaces, commas, generic arguments, nullable suffixes, and tuple element names. The parser identifies the method name immediately before the method parameter list, preserves the preceding return type text verbatim, records generic method parameter names with canonical leading attribute lists, and preserves raw method `where` clauses after the parameter list.

Declaration-leading, generic parameter, and enum member attribute lists are scanned with C# string/comment awareness, so delimiter characters inside attribute arguments, such as `]` in a string literal, are not treated as compact syntax delimiters. Generic parameter attributes reject explicit C# attribute target specifiers such as `return:` and `param:` because compact generic parameters preserve only targetless type-parameter attributes.

Callable parameter lists are scanned with the same C# string/comment awareness, so `)` inside a parameter attribute argument or default-value string does not terminate the compact parameter list. Supported callable parameter lists are validated with a Roslyn probe and reject invalid compact modifier combinations such as `ref out`.

Unsupported member shapes beyond `field`/`prop`/`fn`/`ctor`/`op`/`event`/`index` and enum members, non-method member constraints and full Roslyn-equivalent body reconstruction remain future parser slices.

Typed C# escapes are accepted as `cs <role> <RoslynKind> bytes <decimal_length>` followed by LF and exactly `<decimal_length>` UTF-8 payload bytes. The first parser slice validates `decl`, `member`, `stmt`, `expr`, `token`, and `trivia` payloads against Roslyn `SyntaxKind`, preserves them in `TcsCSharpEscapeSyntax`, and re-emits the same byte-bounded payload. Arbitrary non-UTF-8 payload preservation and deeper positional validation remain future `txt`/structural-validation work.

## Compact TCS emit and canonicalization contract

For supported parsed compact TCS documents, `EmitAsync` and `CanonicalizeAsync` re-emit from the validated syntax tree as UTF-8 without BOM with LF line endings. The first supported compact emitter slice preserves the parsed profile header, canonical `use` declarations, canonical type headers, compact member declarations, raw parameter text, raw accessor text, and raw C# body text, including supported multi-line callable bodies. Unsupported syntax-tree shapes fail closed with structured diagnostics rather than falling back to original bytes.


## C# source-mode no-op contract

Headerless idiomatic C# is parsed as a Roslyn compilation unit. If unmodified, `EmitAsync` and `CanonicalizeAsync` return the original byte stream exactly.

## CLI surface

The dotnet tool package is `SharpNinja.Tcs2.Tool` and exposes command `tcs2`.

Commands:

- `tcs2 classify [--json] [file|-]`
- `tcs2 validate [--json] [file|-]`
- `tcs2 emit [--json] [--profile sig|ast|txt] [file|-]`
- `tcs2 canonicalize [--json] [file|-]`
- `tcs2 to-cs [--json] [file|-]`
- `tcs2 txt-sidecar [--json] [file|-]`
- `tcs2 reconstruct [--json] --document <path> --sidecar <path> --blob <path> [--output <path>]`

Every command accepts `--max-input-bytes <positive-int>`, `--max-typed-escape-bytes <positive-int>`, `--max-structural-depth <positive-int>`, `--max-diagnostics <positive-int>`, and `--timeout-ms <positive-int>`. Omitted options use `Tcs2Limits.Default`.

Exit codes:

- `0`: success
- `2`: usage error
- `3`: ordinary source input/output failure. Reconstruction reports unreadable artifacts or unwritable output through its validation path (exit `4`).
- `4`: validation or conformance rejection
- `70`: unexpected internal failure

Diagnostics are written to stderr. JSON uses the versioned `schemaVersion` and `diagnostics` envelope in `spec/schemas/diagnostics.schema.json`. The contract calls for either `source` or `anchor`. Some source-less diagnostics carry a word such as `input` instead of the documented `0`.

TXT reconstruction reads explicit document, sidecar, and blob paths. A stray positional `-` can be ignored. Document and blob bytes must match. The engine checks the sidecar version, content hash, lengths, line-ending and BOM metadata, token ordinals, segment ranges and payload bytes, then returns the original document bytes. Invalid sidecars return `TXT-0004` and reconstruction I/O failures return `TXT-0003`. A bare-CR source can produce a sidecar the reader rejects. Output goes to stdout by default or directly to `--output`. Use a separate output path. Arbitrary-byte reconstruction from transformed compact documents remains a future slice.
