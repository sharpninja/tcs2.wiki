# Merged Plan: Token-Efficient .NET Agent Language

**Inputs compared:** TCS (Terse C#), RCL/1 (Roslyn Compact Language), RoslynSexp (RSexp)
**Method:** All measurements are real BPE token counts (gpt-tokenizer, `o200k_base`, cross-checked against `cl100k_base` with agreeing results) on identical program content, using RCL's own `CartService` worked example plus a DTO-heavy sample, a single-edit patch scenario, and a signature-only reading scenario.

---

## 1. Measured comparison

### 1.1 Same logic-heavy class, four encodings

| Encoding | Tokens (o200k) | vs. C# |
|---|---:|---:|
| C# (raw, formatted) | 101 | 100% |
| **TCS** | **86** | **85%** |
| RCL body (session mode, context amortized) | 131 | 130% |
| RCL context tables (one-time additional) | +90 | - |
| RSexp pretty-printed | 303 | 300% |
| RSexp minified | 224 | 222% |

### 1.2 Boilerplate-heavy DTOs (two records, 11 properties)

| Encoding | Tokens | vs. C# |
|---|---:|---:|
| C# | 154 | 100% |
| **TCS** | **76** | **49%** |

### 1.3 One edit: whole-file rewrite vs. patch

| Output form | Tokens | vs. rewrite |
|---|---:|---:|
| Whole C# file rewrite | 127 | 100% |
| RCLP anchor patch | 33 | 26% |
| **TCS-syntax anchor patch** | **30** | **24%** |

### 1.4 Reading code you will not edit (signatures only)

| Input form | Tokens | vs. full |
|---|---:|---:|
| Full C# class | 125 | 100% |
| **TCS `sig` view** | **50** | **40%** |

## 2. Verdict per proposal

**TCS is the most token-efficient surface syntax** - the only one of the three that beats raw C# on every sample. Honest correction to its own spec: the "45-60% reduction" claim holds only for declaration-heavy code (measured 51% on DTOs); on expression-heavy logic the real saving is ~15%, because C# keywords and expressions already tokenize as nearly one token each and TCS deliberately passes expressions through unchanged.

**RCL's syntax loses; RCL's architecture wins.** The prefix opcodes with `#n` symbol interning and `$n` slots made the body 30% *larger* than raw C#: `L cart aw c #1 g #0 @ [$0 $1]` costs 15 tokens while the C# it replaces costs about 13, and every `#n`/`$n` reference is 2 tokens where a short identifier is 1. RCL's own §8 predicted exactly this failure mode ("a one-character opcode is not necessarily cheaper than `return`") but the core grammar didn't follow its own advice. What survives contact with the tokenizer is everything around the syntax: the profile system (`sig`/`ast`/`txt`), the context-hash session model, the durable symbol identity scheme, the four-level validation ladder, and above all RCLP patches - the single largest measured lever (74-76% output reduction).

**RSexp loses as a wire format, wins as an internal model.** At 2.2-3x the tokens of the C# it encodes, it should never be what an agent reads or writes - its own spec concedes raw C# is cheaper for snippets. But its homoiconic structural layer is the right *in-memory* representation for tooling: kind whitelisting before `SyntaxFactory` reconstruction, pattern-matching transforms, and the folding concept that generalizes into the `sig` profile.

## 3. The merged plan: one tree, three roles

**Working name: TCS/2.** A single Roslyn `CSharpSyntaxTree` remains the source of truth, with each proposal contributing the layer it measured best at:

```
                    agent reads/writes
                          |
              TCS surface syntax  (wire format)         <- from TCS
                          |
        profiles - patches - context hash (protocol)    <- from RCL
                          |
        structural node model + validation (tooling)    <- from RSexp
                          |
                 Roslyn CSharpSyntaxTree
```

### 3.1 Wire format (what the model sees): TCS

Adopt the TCS 0.1 spec as-is, with three amendments driven by the measurements:

1. **Re-scope the savings claim:** 15-25% on logic, 45-55% on declarations/DTOs, plus usings elision. Micro-syntax is the third-biggest lever, not the first.
2. **Adopt RCL's tokenizer-cost interning rule (RCL §8) for the alias system:** an `alias` is emitted only when `uses x cost(name) > cost(definition) + uses x cost(alias)` under the deployed tokenizer, replacing TCS's blunt "3+ occurrences" rule (§11.4). Keep TCS's named aliases; **reject** RCL's `#n`/`$n` numeric interning as default, since it measured token-negative at file scale.
3. **Sigil fix from the split test:** `~` after two-space indent splits poorly (`" "`+`" ~"`). The emitter places async `~` immediately before the name with no interior space (already canonical) and the conformance suite pins tokenizer splits for every sigil so regressions are caught.

### 3.2 Session protocol (how conversations stay cheap): RCL

- **Profiles:** `sig` (signatures only, measured 40% of full - the default for any file the agent is not editing), `ast` (full TCS, the editing default), `txt` (trivia sidecar for byte-exact needs).
- **Context hash:** `!tcs/2 ctx=<hash>` header; project symbol/alias context sent once per session, referenced by hash thereafter.
- **Patch protocol (TCSP, formerly RCLP):** anchors (`:a`, `:b`, ...) assigned to declarations and statements via `SyntaxAnnotation`; operations `= + +< - ~ > !` exactly as RCL §10, with node payloads written in TCS statement syntax instead of RCL prefix syntax (measured 30 vs 33 tokens - and far closer to what models already write fluently, which matters for the repair-loop term in RCL's own cost function). Stale-base rejection via snapshot hash, unchanged.
- **Validation ladder (RCL §14):** structural, compilation, binding, behavior - with the quality metric *tokens per compiling, test-passing change*, not tokens per character.

### 3.3 Tooling layer (never on the wire): RSexp

The decoder parses TCS into an RSexp-style structural node model *in memory* before touching `SyntaxFactory`:

- **Kind whitelisting** and attribute validation prior to reconstruction (RSexp's safety contribution).
- **Homoiconic transforms** for host-side refactors and patch application.
- **Optional debug serialization:** the RSexp text form remains available behind a `--dump-sexp` flag for humans and tests, acknowledged as a 2-3x token cost and therefore never the agent-facing format.

### 3.4 Escape hatch (coverage): unified

TCS's `@{ }` and RCL's `xE/xS/xD/xT/xU` typed escapes merge: `@{ }` in declaration/statement position as in TCS 0.1, carrying an optional category tag (`@expr{ }`, `@type{ }`) borrowed from RCL for positions where the syntactic category is ambiguous. Coverage of the full C# surface is total from day one in both directions.

## 4. Overall most token-efficient plan

Ranked by measured impact, the levers to implement in order:

| # | Lever | Source | Measured saving |
|---|---|---|---:|
| 1 | Patches instead of file rewrites (TCSP) | RCL | ~75% of output tokens per edit |
| 2 | `sig` profile / folding for unedited code | RCL + RSexp | ~60% of input tokens per file |
| 3 | TCS surface syntax incl. usings elision | TCS | 15% (logic) to 51% (DTOs) |
| 4 | Tokenizer-gated alias interning | RCL §8 | positive by construction; blunt interning measured negative |
| 5 | Context-hash session reuse | RCL | one-time cost amortized to ~0 |

An end-to-end agent session that reads ten files, edits two, and iterates three times spends most of its tokens on *re-reading unedited context* and *re-emitting whole files*. Levers 1 and 2 attack those directly; lever 3 compresses what remains. That combination - **TCS syntax over RCL's session protocol with an RSexp-style validated core** - is the overall most token-efficient plan, and no single input proposal achieves it alone: TCS lacks patches and profiles, RCL's syntax is token-negative, and RSexp is wire-inefficient by 2-3x.

## 5. Implementation order (net9.0/net10.0)

1. **Emitter first:** `CSharpSyntaxVisitor` producing canonical TCS + `sig` views; benchmark harness (gpt-tokenizer or equivalent) wired into CI, pinning per-sigil splits and corpus-level ratios.
2. **Parser:** TCS to structural node model (RSexp core) to `SyntaxFactory`, with kind whitelist; round-trip gate `SyntaxFactory.AreEquivalent(T, P(E(T)))` over the Roslyn repo corpus.
3. **TCSP:** anchor assignment via `SyntaxAnnotation`, patch apply engine, stale-base rejection; validation ladder levels 1-2.
4. **Session context:** hash-addressed alias/symbol context, tokenizer-gated alias selection with `portable` and `model:<id>` profiles.
5. **Validation ladder levels 3-4** (binding keys, behavior/test-suite comparison) and the `txt` trivia sidecar.

## 6. Measurement caveats

- Counts use `o200k_base`/`cl100k_base` as proxies; the deployed model's tokenizer must be re-measured before freezing sigils (the CI harness in step 1 exists for exactly this).
- Samples are small; corpus-scale ratios (step 2) are the binding numbers. Directionally, small-sample and corpus results rarely invert when the deltas are this large (RCL +30%, RSexp +120-200%).
- The repair-loop term in RCL's cost function (tokens spent fixing invalid output) is unmeasured here and favors TCS further, since its expression layer is verbatim C# that models already emit reliably, while prefix and sexp encodings are prompt-taught only.
