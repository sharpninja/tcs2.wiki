# TCS/2 — Token-Efficient Roslyn Agent Language

## Decision

Use **TCS as the agent-facing syntax**, **RCL as the session/edit protocol**, and an **RSexp-style model inside the tooling only**. Roslyn's `CSharpSyntaxTree` remains authoritative.

Why: the supplied measurements show TCS at 49–85% of equivalent C# tokens, RCL syntax at 130% before its context table, and RSexp at 222–300%. RCL patches cut edit output to about 24–26% of a whole-file rewrite; `sig` views cut read input to about 40%. These protocol wins exceed syntax-only savings.

Reject RCL prefix expressions and default `#n`/`$n` references on the wire: both can cost more tokens than familiar C#. Never expose RSexp to the agent except optional diagnostics.

## Objective

Minimize:

```text
cost = input_tokens + output_tokens + repair_tokens
```

Measure with the deployed model's tokenizer. Optimize for **tokens per compiling, test-passing change**, not characters or first-response size.

## Format

```text
document := header newline node*
header   := "!tcs/2" profile "ctx=" hash ["base=" hash]
profile  := "sig" | "ast" | "txt"
```

- `sig`: declarations and signatures only; default for files not being edited.
- `ast`: complete editable TCS.
- `txt`: `ast` plus a trivia sidecar when exact bytes matter.
- `ctx`: hash of project symbols, usings, and aliases sent once per session.
- `base`: snapshot hash used for stale-edit rejection.

## Canonical wire syntax

1. Use two-space indentation; omit braces, semicolons, and redundant commas.
2. Keep C# expressions verbatim. Familiar output lowers repair cost.
3. Default visibility to `public`; use TCS modifier/visibility sigils only when the target tokenizer proves a net saving.
4. Elide usings and qualification only when `ctx` resolves the name uniquely.
5. Prefer short, meaningful names. Do not replace them with numeric slots by default.
6. Gate every alias by:

```text
gain(s) = uses * token_cost(s)
        - token_cost(alias_definition)
        - uses * token_cost(alias)
```

Emit the alias only when `gain(s)` exceeds a safety margin. Provide a frozen `portable` table and optional `model:<id>` tables.

7. Preserve full C# coverage with `@{...}`. Where position is ambiguous, use `@expr{...}`, `@type{...}`, `@stmt{...}`, or `@decl{...}`.
8. Canonicalize formatting and pin each abbreviation/sigil's token split in CI.

## TCSP patch protocol

Patches are the default agent output. Roslyn `SyntaxAnnotation` supplies stable anchors.

```text
patch := "!tcsp/2 base=" hash newline op*
op    := "=" anchor node          # replace
       | "+" anchor node          # insert after
       | "+<" anchor node         # insert before
       | "-" anchor               # delete
       | "~" symbol name          # rename
       | ">" anchor parent index  # move
       | "!" anchor hash          # assert
```

Node payloads use TCS, not RCL prefix syntax. Reject a patch when `base` or an assertion is stale.

## Tooling model

```text
agent <-> TCS/TCSP <-> validated structural nodes <-> Roslyn syntax tree
```

The structural layer provides kind whitelisting, attribute validation, tree transforms, and patch application. Optional `--dump-sexp` output exists for debugging and tests; it is never a normal wire format.

## Required validation

Apply the cheapest sufficient ladder, stopping on failure:

1. Structural round trip: `AreEquivalent(source, parse(emit(source)))`.
2. Compilation and diagnostic equivalence.
3. Symbol/binding equivalence where semantics matter.
4. Targeted tests or behavior comparison for edited code.

Track input, output, and repair tokens separately. Report results by code shape—logic, DTOs, signatures, and patches—and by tokenizer. Treat the supplied sample ratios as hypotheses until corpus tests confirm them.

## Implementation order

1. Build the canonical TCS and `sig` emitters plus tokenizer benchmark CI.
2. Parse TCS through validated structural nodes into `SyntaxFactory`; enforce corpus round trips.
3. Add anchors, TCSP application, stale-base rejection, and validation levels 1–2.
4. Add hash-addressed session context and tokenizer-gated aliases.
5. Add validation levels 3–4 and the `txt` trivia sidecar.

## Final rule

No compact form is canonical merely because it is shorter in characters. Keep it only when target-tokenizer measurements show lower total session cost without increasing invalid or repaired outputs.
