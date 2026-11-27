# RCL/1 — Roslyn Compact Language

I would define **RCL** as a canonical, token-oriented textual representation of a Roslyn program tree.

It should **not** replace C# semantics, lower everything to CIL, or serialize Roslyn objects as JSON. Its role is:

> **C# / VB source ⇄ Roslyn trees ⇄ RCL ⇄ agent patches**

Roslyn and the existing compiler remain authoritative. RCL is the compact language agents read and write.

---

## 1. Design objectives

RCL should optimize this objective rather than raw character count:

\[
\text{cost} =
\text{input tokens}
+\text{output tokens}
+\text{tokens spent repairing invalid changes}
\]

A one-character opcode is not necessarily cheaper than `return`; many code-oriented tokenizers already encode common programming keywords efficiently. Consequently, RCL should obtain most of its savings from:

- Removing trivia, formatting, redundant delimiters, and repeated qualification.
- Encoding tree structure positionally rather than with JSON property names.
- Using prefix expressions to eliminate precedence parentheses.
- Interning repeated external types and symbols.
- Referring to locals by ordinal after recording their names once.
- Sending signatures or selected bodies instead of entire source files.
- Having agents emit AST patches rather than regenerated files.

## 2. Representation model

RCL has four profiles.

| Profile | Purpose | Round-trip guarantee |
|---|---|---|
| `ast` | Default source representation | Same Roslyn node topology and token values, excluding trivia |
| `sem` | Maximum compression | Canonical source with equivalent binding and behavior, subject to guarded syntax-sensitive cases |
| `txt` | Archival | Exact source text through a trivia/text sidecar |
| `sig` | Project navigation | Declarations and signatures only |

There is also a patch format, **RCLP**, for agent output.

An RCL document begins with:

```text
!rcl/1 cs ast ctx=7m2
```

- `1`: format version.
- `cs`: source-language adapter.
- `ast`: profile.
- `ctx=7m2`: hash of the project symbol/type context.

The same core can support a `vb` adapter later, but C# should be the first implementation.

---

## 3. Lexical rules

RCL uses UTF-8 and a small ASCII structural vocabulary.

```text
[...]       sequence or block
(...)       parameter list
<T...>      generic arguments or parameters
>T          return/property type
_           absent, inferred, or static receiver
$n          parameter/local slot
^$n         captured slot from one enclosing callable
#n          bound symbol reference
^n          interned type reference
@           this
base        base receiver
```

Whitespace separates tokens but is otherwise insignificant. There are:

- No semicolons.
- No commas in parameter or argument lists.
- No required indentation.
- No comments in core `ast` or `sem` form.
- JSON-compatible quoted strings for identifiers or literals that cannot be represented as bare tokens.

Parameter and argument boundaries are determined by the type grammar and expression arities.

---

## 4. Declarations

Common declaration opcodes are uppercase:

| Opcode | Declaration |
|---|---|
| `N` | Namespace |
| `C` | Class |
| `S` | Struct |
| `I` | Interface |
| `R` | Record |
| `E` | Enum |
| `D` | Delegate |
| `F` | Field |
| `P` | Property |
| `V` | Event |
| `M` | Method |
| `K` | Constructor |
| `O` | Operator |
| `J` | Indexer |

Modifiers attach directly to the declaration opcode.

### Visibility

| Code | Meaning |
|---|---|
| no glyph | Contextual default |
| `+` | `public` |
| `-` | `private` |
| `#` | `protected` |
| `~` | `internal` |
| `#+` | `protected internal` |
| `#~` | `private protected` |
| `f` | `file` |

### Modifier flags

Flags appear in canonical sorted order.

| Flag | Meaning |
|---|---|
| `a` | `abstract` |
| `c` | `const` |
| `e` | `extern` |
| `n` | `new` |
| `o` | `override` |
| `p` | `partial` |
| `q` | `required` |
| `r` | `readonly` |
| `s` | `static` |
| `u` | `unsafe` |
| `v` | `virtual` |
| `x` | `async` |
| `z` | `sealed` |

Examples:

```text
C+z CustomerService[...]
F-r IRepository repository
M+sx Parse(string value)>Result[...]
```

These mean:

```csharp
public sealed class CustomerService { ... }
private readonly IRepository repository;
public static async Result Parse(string value) { ... }
```

Rare or future modifiers use an extension token such as `!scoped` rather than consuming permanent one-letter vocabulary.

---

## 5. Statements

Statements use fixed-arity prefix forms.

```ebnf
block =
    "[" { statement } "]" ;

statement =
      "L"  identifier expression
    | "LT" type identifier expression
    | "="  place expression
    | "R"  expression
    | "R0"
    | "I"  expression block
    | "IE" expression block block
    | "W"  expression block
    | "FE" type identifier expression block
    | "X"  expression
    | "TH" expression
    | "TH0"
    | "B"
    | "CO"
    | "xS" string ;
```

Examples:

```text
L result c #12 _ [$0]
LT int count 0
= $1 + $1 1
I > $1 10 [R true]
IE null? $0 [R 0] [R g #8 $0]
R0
TH new InvalidOperationException ["bad state"]
```

Meanings:

- `L`: inferred local declaration.
- `LT`: explicitly typed local declaration.
- `=`: assignment.
- `R`: return a value.
- `R0`: void return.
- `I`: if without else.
- `IE`: if/else.
- `W`: while.
- `FE`: foreach.
- `X`: expression statement.
- `TH` and `TH0`: throw and rethrow.
- `B` and `CO`: break and continue.

Parameters receive slots first, followed by locals in declaration order. A method with two parameters and one local therefore uses `$0`, `$1`, and `$2`.

Names remain present at their declarations so the agent retains domain information. Repeated references use slots.

---

## 6. Expressions

Expressions are prefix encoded. Each common operator has fixed arity, removing precedence rules and most parentheses.

```text
+ a b
- a b
* a b
/ a b
== a b
!= a b
&& a b
|| a b
?? a b
neg a
! a
?: condition whenTrue whenFalse
```

Other core forms:

```ebnf
expression =
      literal
    | "$" integer
    | "^$" integer
    | "@"
    | "base"
    | "g" symbol expression
    | "gs" symbol
    | "c" symbol expression argument-list
    | "new" type argument-list
    | "idx" expression argument-list
    | "fn" parameter-list (expression | block)
    | "aw" expression
    | "cast" type expression
    | "is" type expression
    | "as" type expression
    | "xE" string ;

argument-list =
    "[" { expression | argument-modifier expression } "]" ;
```

Examples:

```text
g #4 $0
gs #7
c #12 $0 [$1 $2]
c #13 _ [$0]
new Customer [$0 "active"]
aw c #12 $0 [$1]
fn(Item x) * g #20 $0 g #21 $0
?: null? $0 0 g #4 $0
```

`g #4 $0` means “read the member represented by symbol `#4` from `$0`.”

Calls always contain:

1. A bound method symbol.
2. A receiver expression, or `_` for a static call.
3. An argument sequence.

That avoids overload ambiguity and means extension methods can be normalized to their static definitions.

Named and by-reference arguments remain explicit:

```text
c #8 $0 [ref $1 limit=$2]
```

---

## 7. Complete example

### C#

```csharp
namespace Shop;

public sealed class CartService
{
    private readonly ICartStore store;

    public CartService(ICartStore store)
    {
        this.store = store;
    }

    public async Task<decimal> TotalAsync(
        Guid cartId,
        CancellationToken ct)
    {
        var cart = await store.GetAsync(cartId, ct);

        if (cart is null)
            return 0m;

        return cart.Items.Sum(x => x.Price * x.Quantity);
    }
}
```

### RCL

```text
!rcl/1 cs sem ctx=7m2

N Shop[
 C+z CartService[
  F-r ICartStore store

  K+(ICartStore store)[
   = g #0 @ $0
  ]

  M+x TotalAsync(guid cartId ct ct)>task<decimal>[
   L cart aw c #1 g #0 @ [$0 $1]
   I null? $2 [R 0m]
   R c #3 _ [
    g #2 $2
    fn(Item x) * g #4 $0 g #5 $0
   ]
  ]
 ]
]
```

The project context contains the longer symbol identities:

```text
#0  Shop.CartService.store
#1  Shop.ICartStore.GetAsync(System.Guid,System.Threading.CancellationToken)
#2  Shop.Cart.Items
#3  System.Linq.Enumerable.Sum<Shop.Item,decimal>
#4  Shop.Item.Price
#5  Shop.Item.Quantity
```

It also defines type aliases such as:

```text
guid = System.Guid
ct   = System.Threading.CancellationToken
task = System.Threading.Tasks.Task
```

For a standalone RCL document, these tables can be embedded:

```text
T[
 guid System.Guid
 ct System.Threading.CancellationToken
 task System.Threading.Tasks.Task
]

S[
 #0 F Shop.CartService.store:Shop.ICartStore
 #1 M Shop.ICartStore.GetAsync(guid,ct):task<Shop.Cart>
]
```

During an agent session, the context is sent once and reused by hash.

---

## 8. Token-cost-directed interning

RCL should not blindly replace every name with an ID. Short identifiers such as `x`, `id`, or `Count` may already be cheaper than `$17` or `#24`.

The encoder evaluates each candidate alias using the deployed tokenizer:

\[
\text{gain}(s) =
u \cdot C(s)
-
\left(C(\text{definition}) + u \cdot C(\text{alias})\right)
\]

Where:

- \(u\) is the number of uses.
- \(C(x)\) is the tokenizer-specific cost of `x`.

An alias is emitted only when the gain exceeds a safety margin. This should be applied to:

- Fully qualified types.
- External member signatures.
- Long repeated string literals.
- Long private member names.
- Generic constructions.

Public API names should generally remain visible in declarations even when their references are interned.

RCL should define two token profiles:

- `portable`: minimizes the worst observed cost over a supported tokenizer suite.
- `model:<id>`: optimized for one specific deployed tokenizer.

Canonical output is deterministic within a token profile.

---

## 9. Unsupported and future syntax

RCL must support every Roslyn tree immediately, even before a compact opcode is assigned.

Use typed escape nodes:

```text
xE "expression source"
xS "statement source"
xD "member declaration source"
xT "type source"
xU "compilation-unit source"
```

The payload contains normalized C# for that subtree. The decoder parses it in the appropriate syntactic category.

This gives RCL two useful properties:

1. New C# syntax does not require an immediate RCL format revision.
2. The common grammar remains small; rare constructs do not permanently increase every agent prompt.

As a construct becomes common enough, it receives a compact native opcode.

---

## 10. RCLP — the patch language

The largest reduction in agent **writing** comes from not returning complete files.

An RCL snapshot can assign compact session-local anchors to declarations and statements:

```text
:a M+x TotalAsync(guid cartId ct ct)>task<decimal>[
:b  L cart aw c #1 g #0 @ [$0 $1]
:c  I null? $2 [R 0m]
:d  R c #3 _ [g #2 $2 fn(Item x) * g #4 $0 g #5 $0]
]
```

An agent can then emit:

```text
!rclp/1 base=7m2

=c IE null? $2 [R 0m] [X c #9 _ [$2]]
~#12 TotalWithTaxAsync
```

Patch operations:

| Form | Operation |
|---|---|
| `=id node` | Replace anchored node |
| `+id node` | Insert after anchored node |
| `+<id node` | Insert before anchored node |
| `-id` | Delete anchored node |
| `~#symbol name` | Rename a symbol and its references |
| `>id parent position` | Move a node |
| `!id hash` | Assert expected old node |

The patch header includes a base snapshot hash. A stale patch is rejected rather than heuristically applied.

Anchor IDs should be:

- Session-local.
- Base-36 or another tokenizer-tested representation.
- Assigned only to editable declarations and statements by default.
- Carried through Roslyn transformations with `SyntaxAnnotation`.

This is preferable to text diffs because patches cannot accidentally remove braces, commas, comments, or adjacent code.

---

## 11. Roslyn conversion architecture

The encoder should consume a Roslyn `Document`, not merely source text:

```csharp
public interface IRclCodec
{
    ValueTask<RclDocument> EncodeAsync(
        Document document,
        RclOptions options,
        CancellationToken cancellationToken);

    ValueTask<SyntaxNode> DecodeAsync(
        RclDocument document,
        Project targetProject,
        CancellationToken cancellationToken);

    SyntaxNode ApplyPatch(
        SyntaxNode root,
        RclPatch patch);
}
```

A Roslyn `Document` exposes both its parsed syntax and corresponding semantic model. `SyntaxFactory` provides factories for nodes, tokens, and trivia, while `SyntaxGenerator` and `DocumentEditor` provide higher-level language-aware construction and editing facilities. These are the appropriate primitives for the RCL decoder and patch engine. ([Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/))

### Encoder pipeline

1. Read `SyntaxRoot`, parse options, project options, and `SemanticModel`.
2. Walk declarations and create canonical symbol keys.
3. Determine profitable type and symbol aliases.
4. Assign callable-local slots.
5. Encode common syntax nodes using compact opcodes.
6. Emit an escape node for unsupported syntax.
7. Add anchors when patch mode is enabled.
8. Store source maps and trivia separately when using `txt`.

### Decoder pipeline

1. Validate the RCL version and context hash.
2. Resolve type and symbol tables.
3. Parse prefix nodes into an RCL AST.
4. Construct Roslyn syntax nodes.
5. Restore required source-sensitive syntax and directives.
6. Format the resulting document.
7. Recompile and validate binding.

`IOperation` and Roslyn control-flow graphs should be optional analysis projections, not the primary serialization. They are useful for dataflow agents, but a lowered operation representation can lose source shape and expand high-level constructs. Roslyn can construct control-flow graphs from operation blocks when that view is requested. ([Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.flowanalysis.controlflowgraph))

---

## 12. Symbol identity

`#n` is a short session alias, not the durable identity.

A durable symbol key should contain:

```text
assembly identity
containing namespace
containing type metadata name
member kind
member metadata name
generic arity
parameter types
parameter ref-kinds
return/ref-return details where necessary
```

For example:

```text
M|Shop.Core|Shop.ICartStore|GetAsync|0|
  (System.Guid,System.Threading.CancellationToken)|
  System.Threading.Tasks.Task<Shop.Cart>
```

Hash this canonical key, detect collisions against the full key, and allocate short `#n` aliases based on use frequency.

Type identity must preserve distinctions that can affect source or binding:

- Nullable annotation.
- `dynamic` versus `object`.
- Tuple element names.
- Native integer types.
- Array rank.
- Pointer and function-pointer calling conventions.
- Ref and scoped modifiers.
- Generic type arguments.

---

## 13. Round-trip guarantees and hard cases

### `ast` profile

The target guarantee is:

```text
Decode(Encode(tree))
```

produces the same node kinds and token values after canonical whitespace normalization, excluding trivia explicitly moved to the sidecar.

This is the safest default for projects containing analyzers or source generators that inspect syntax.

### `sem` profile

The target guarantee is:

- Same declarations and public API.
- Same bound targets for calls and member accesses.
- Same constants and conversions.
- Same compiler diagnostics.
- Equivalent executable behavior under the same project configuration.

The encoder must preserve or escape syntax-observable regions, including:

- Expression-tree lambdas.
- `CallerArgumentExpression`.
- Caller line and file information.
- Preprocessor directives and disabled text.
- `#line` directives.
- Source generators or analyzers that inspect syntax.
- XML documentation consumed by the build.
- Constructs whose original spelling affects generated output.
- Dynamic invocation details.

Exact emitted binary equality is a separate, stronger requirement. PDB sequence points, source paths, generated names, module identifiers, and line mappings can differ even when runtime behavior does not.

### `txt` profile

Exact source bytes are stored in a sidecar indexed by syntax-node or token spans. Agents normally do not read this sidecar, but the tooling uses it to preserve:

- Comments.
- Blank lines.
- Disabled code.
- Directive trivia.
- Documentation formatting.
- Original literal spelling.
- File encoding and line endings.

---

## 14. Validation

Every codec change should pass four levels of testing:

1. **Structural validation**  
   Compare normalized original and decoded syntax trees.

2. **Compilation validation**  
   Compile both with identical references, parse options, nullable settings, and preprocessor symbols. Roslyn exposes syntax, declaration, and binding diagnostics through `Compilation.GetDiagnostics`, and `Emit` provides the final emit result and diagnostics. ([Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.compilation))

3. **Binding validation**  
   Compare durable symbol keys for every encoded invocation, member access, conversion, and type reference.

4. **Behavior validation**  
   Run the existing test suite and, where needed, compare normalized IL or metadata.

The principal quality metric should be:

```text
tokens consumed per compiling, test-passing change
```

—not tokens per character.

---

## 15. Recommended implementation boundary

A practical first release should include:

- C# only.
- `ast`, `sig`, and `patch` profiles.
- Native opcodes for normal declarations, control flow, calls, member access, lambdas, async, and LINQ-style expressions.
- Raw syntax escapes for complete C# coverage.
- Project-scoped symbol and type contexts.
- Statement/declaration anchors.
- Roslyn round-trip and compilation validators.

The `sem` profile should follow after the syntax-preserving codec is stable. Starting with aggressive semantic normalization would create correctness problems around generators, expression trees, caller information, and directives.

The resulting system is best summarized as:

> **A compact, canonical, prefix-encoded Roslyn syntax projection with bound symbol overlays and a first-class AST patch protocol.**

That architecture reduces input size without discarding source intent, and it reduces output size much more substantially by making agents emit localized structural changes instead of rewritten C# files.
