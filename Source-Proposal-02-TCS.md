# TCS (Terse C#) Language Specification

**Version:** 0.1.0-draft
**Status:** Draft
**Target:** .NET 9.0 / .NET 10.0, Roslyn (Microsoft.CodeAnalysis.CSharp)

---

## 1. Overview

TCS is a token-minimal concrete syntax for the C# language, designed for consumption and production by AI agents. TCS is **not** a new language semantically. It is a bijective alternate rendering of the Roslyn C# syntax tree.

### 1.1 Normative invariant

> Every well-formed TCS document maps to exactly one Roslyn `CSharpSyntaxTree`, and every Roslyn `CSharpSyntaxTree` maps to exactly one canonical TCS document. The mapping is lossless with respect to syntax and attached `//` comment trivia. Whitespace trivia is normalized and not preserved.

Formally, where `P` = parse (TCS → tree) and `E` = emit (tree → TCS):

```
SyntaxFactory.AreEquivalent(T, P(E(T))) == true   for all trees T
E(P(S)) == S                                       for all canonical documents S
```

### 1.2 Design principles

1. **Optimize for BPE tokens, not characters.** All sigil choices MUST be validated against the target tokenizer. A sigil that splits into multiple tokens is a bug.
2. **Frequency-weighted defaults.** The statistically most common choice costs zero tokens; deviations pay.
3. **Canonical form.** One and only one rendering per syntax tree.
4. **Expressions are C#.** Expression-level syntax passes through unchanged. Models already produce C# expressions reliably; only declaration and statement scaffolding is compressed.
5. **Total coverage via escape hatch.** Any construct without a TCS shorthand is embedded as verbatim C# (§10). TCS therefore covers 100% of the C# surface from day one.

---

## 2. Lexical structure

### 2.1 Encoding and lines

- Source is UTF-8. Line terminator is LF (`\n`). The emitter MUST NOT produce CRLF.
- A **logical line** is one statement or one declaration head. There are no semicolons.
- A line ending in an unclosed bracket (`(`, `[`, `{`, or interpolation) continues onto the next physical line; the continuation carries no block semantics.

### 2.2 Indentation and blocks

- Blocks are expressed by indentation, off-side rule (as in Python/F#).
- Canonical indent is **two spaces** per level. Tabs are rejected by the parser.
- A block begins on the line following its head, indented one level deeper, and ends at the first line at a shallower level.
- The `pass` placeholder is not needed: an empty block is expressed by the head alone (emits `{ }`).

### 2.3 Comments

- `//` line comments are preserved as leading trivia on the following node (or trailing trivia if on the same line).
- `/* */` block comments in emitted TCS are converted to `//` lines. The parser accepts both.
- XML doc comments (`///`) are preserved verbatim.

### 2.4 Identifiers and keywords

- Identifiers are C# identifiers. `@`-escaped identifiers are supported.
- TCS keywords (`cls`, `stc`, `rec`, `ifc`, `enm`, `ns`, `new`, `use`, `alias`) are only reserved in head position; they remain usable as ordinary identifiers in expressions.

---

## 3. Compilation unit

```
[header]
[declarations]
```

### 3.1 Header

The header is optional and appears before any declaration:

```
alias X = Some.Long.TypeName<int>      // document-local type alias (§5.2)
use Some.Namespace                     // explicit using (rarely needed, §3.2)
```

### 3.2 Usings elision (normative)

`using` directives are **not written** in TCS. The emitter drops them; the TCS-to-C# emitter regenerates them via a binder pass:

1. Resolve every simple name against the compilation's `SemanticModel`.
2. Synthesize the minimal `using` set (or rely on the project's global usings).
3. On ambiguity between two candidate namespaces, fully qualify that one reference in the C# output.

`use` in the header exists only for documents processed without a semantic model (single-file, no project context). Round-trip verification treats `using` sets as equivalent when the bound symbols are identical.

### 3.3 Namespaces

File-scoped namespace is the default and is written bare:

```
ns My.Company.Product
```

Everything after it belongs to that namespace (mirrors C# file-scoped namespaces). Nested/block namespaces use indentation and are non-canonical (emitted only when the source tree contains them).

---

## 4. Declarations

### 4.1 Type declaration heads

| TCS   | C#          |
|-------|-------------|
| `cls` | `class`     |
| `stc` | `struct`    |
| `rec` | `record` (`rec stc` = `record struct`) |
| `ifc` | `interface` |
| `enm` | `enum`      |
| `dlg` | `delegate`  |

### 4.2 Modifier sigils

Sigils suffix the head keyword (types) or prefix the member signature (members). Order is fixed: `! ^ % ~`.

| Sigil | Meaning    | Applies to        |
|-------|-----------|-------------------|
| `!`   | `sealed`   | types, members (sealed override) |
| `^`   | `abstract` | types, members    |
| `%`   | `static`   | types, members    |
| `~`   | `async`    | methods, lambdas in statement position |
| `&`   | `partial`  | types, members    |
| `>`   | `override` | members           |
| `<`   | `virtual`  | members           |

Examples: `cls! Foo` = `public sealed class Foo`. `cls^% Util` = `public abstract static` is illegal in C#; the parser rejects sigil combinations Roslyn rejects.

### 4.3 Visibility prefixes

Visibility is a single-character prefix on the head/member. **Default is `public`** (frequency-weighted for library and service code).

| Prefix | Visibility            |
|--------|-----------------------|
| (none) | `public`              |
| `-`    | `private`             |
| `#`    | `protected`           |
| `+`    | `internal`            |
| `#+`   | `protected internal`  |
| `-#`   | `private protected`   |

### 4.4 Base types and constraints

```
cls Foo : Base, IThing
cls Repo<T> : IRepo<T> where T : class, new()
```

`where` clauses are unchanged C#. Primary constructors are written as in C#:

```
cls! OrderService(repo:IRepo)
```

### 4.5 Enums

```
enm Color
  Red
  Green = 5
  Blue
```

### 4.6 Attributes

Attributes are unchanged C#, one per line above the target:

```
[HttpGet("{id}")]
GetAsync(id:i):T<IActionResult>
```

---

## 5. Types

### 5.1 Built-in aliases (standard prelude)

These aliases are always in scope. They are single tokens in common tokenizers.

| TCS | C#        | TCS      | C#              |
|-----|-----------|----------|-----------------|
| `i` | `int`     | `s`      | `string`        |
| `l` | `long`    | `b`      | `bool`          |
| `d` | `double`  | `v`      | `void`          |
| `f` | `float`   | `o`      | `object`        |
| `m` | `decimal` | `c`      | `char`          |
| `u` | `uint`    | `by`     | `byte`          |
| `T` | `Task`    | `T<X>`   | `Task<X>`       |
| `VT<X>` | `ValueTask<X>` | `L<X>` | `List<X>`  |
| `D<K,V>` | `Dictionary<K,V>` | `A<X>` | `X[]` (array) |
| `E<X>` | `IEnumerable<X>` | `RO<X>` | `IReadOnlyList<X>` |
| `S<X>` | `Span<X>` | `ROS<X>` | `ReadOnlySpan<X>` |

Rules:

- Aliases apply only in **type position**. In expressions, `i` is an ordinary identifier.
- A user identifier in type position shadows nothing: aliases are recognized only when the name does not bind to a type in scope (binder pass). In no-semantic-model mode, aliases always win in type position; write the full name to opt out.
- `?` (nullable), `*` (pointer, unsafe), tuples `(i,s)`, and generics compose as in C#.

### 5.2 Document-local aliases

```
alias Cfg = IOptionsMonitor<ServiceConfig>
```

Emitted to C# as `using Cfg = ...;`. Aliases used three or more times SHOULD be introduced by the emitter automatically (canonical-form rule §11.4).

---

## 6. Members

### 6.1 Fields

An identifier starting with `_` declares a field. Fields default to `private` (frequency-weighted, opposite of the type-level default).

```
-_repo:IRepo'        // private readonly IRepo _repo;  (- is optional here)
_count:i = 0         // private int _count = 0;
%_shared:Cache       // private static Cache _shared;
```

The trailing `'` means `readonly`.

### 6.2 Properties

`name:Type` alone (no leading `_`) is a property. Accessor shorthands:

| Form        | C#                          |
|-------------|-----------------------------|
| `Name:s`    | `public string Name { get; set; }`   |
| `Name:s*`   | `public string Name { get; init; }`  |
| `Name:s'`   | `public string Name { get; }`        |
| `Name:s = expr` | initializer appended     |
| `Name:s => expr` | expression-bodied getter |

Non-trivial accessors fall back to an indented block:

```
Name:s
  get => _name
  set
    _name = value ?? throw new ArgumentNullException()
```

### 6.3 Methods

```
[visibility][sigils]Name[<T>](params):ReturnType [where ...]
```

- Return type `:v` MAY be omitted: a method with no return annotation is `void` (or the body's inferred `Task` when `~` async is present and no type is given: `~Run()` = `public async Task Run()`).
- Parameters are `name:Type`, comma-separated. Defaults: `name:Type = expr`. Modifiers `ref/out/in/params` prefix the name as in C#: `out result:i`.
- Expression body: `=>` on the head line. Block body: indented block.
- **Implicit return:** in a non-void block body, a trailing bare expression is the return value. `return` remains legal and required for early returns.

```
~GetAsync(id:i):T<Order?>
  var o = await _repo.FindAsync(id)
  o?.Validate() == true ? o : null
```

### 6.4 Constructors

`new(...)` declares a constructor. `new:base(...)` / `new:this(...)` chain initializers:

```
new(repo:IRepo)=> _repo = repo
new(repo:IRepo, log:ILogger):this(repo)
  _log = log
```

### 6.5 Events, indexers, operators, finalizers

- Event: `evt Changed:EventHandler`
- Indexer: `this[i idx]:s => _items[idx]` (full accessor block form also allowed)
- Operators and conversions: unchanged C# signatures inside a `@{ }` block (§10) in v0.1; shorthand deferred.

---

## 7. Statements

Statements are C# statements minus semicolons, with blocks by indentation. Keywords `if`, `else`, `for`, `foreach`, `while`, `do`, `switch`, `try`, `catch`, `finally`, `using`, `lock`, `yield`, `return`, `throw`, `break`, `continue`, `goto` are unchanged.

```
if o is null
  return NotFound()
foreach x in items
  Process(x)
```

Differences from C#:

- Condition/clause parentheses are omitted: `if cond`, `while cond`, `foreach x in xs`, `for init; cond; step`.
- `using var x = ...` is unchanged (declaration form). Block `using` uses indentation.
- `switch` statement uses indented `case` arms; `switch` **expression** is unchanged C# (it is an expression).

```
switch code
  case 200
    return Ok()
  case 404 or 410
    return Gone()
  default
    return Problem()
```

---

## 8. Expressions

**Expressions are verbatim C#.** This is normative and total: operators, precedence, lambdas, LINQ query and method syntax, interpolated strings, `new`, object/collection initializers, pattern matching in expression position, `await`, ranges, indices, `with`, `nameof`, `typeof`, etc. are all unchanged.

Two adjustments at the statement boundary only:

1. No trailing semicolon.
2. Object/collection initializers spanning lines use bracket continuation (§2.1), not indentation blocks.

Type aliases (§5) apply inside expressions **only** in unambiguous type positions: casts `(i)x`, `new L<s>()`, generic arguments, `is`/`as` right-hand sides, `default(T<i>)`.

---

## 9. Top-level statements

A file whose first non-header line is a statement rather than a declaration is a top-level-statements program, exactly as in C#.

---

## 10. Escape hatch: verbatim C#

Any declaration or statement position may contain a raw block:

```
@{
    public static implicit operator Money(decimal d) => new(d);
}
```

- Content between `@{` and the matching `}` (brace-balanced) is parsed by Roslyn's C# parser directly and spliced into the tree.
- The emitter uses `@{ }` for any node kind it has no shorthand for (unsafe blocks, `fixed`, operators in v0.1, preprocessor regions, etc.).
- This rule is what makes coverage total: TCS ⊇ C# by construction.

---

## 11. Canonical form (emitter rules)

A conforming emitter MUST produce exactly this form; the parser accepts minor deviations (extra blank lines, `use` headers) but tooling SHOULD normalize.

1. **Indent:** two spaces. **Line ends:** LF.
2. **Blank lines:** exactly one between member declarations; none inside method bodies except where a comment group is separated in source.
3. **Ordering:** source order is preserved (no re-sorting of members).
4. **Alias introduction:** a constructed generic type spelled identically 3+ times in one document is hoisted to a header `alias` with a deterministic name (first unused of `X1`, `X2`, ...) unless a user alias already covers it.
5. **Shortest form wins:** if a member can be expression-bodied in C#, it is rendered with `=>`; single-statement blocks that are a bare return render as trailing expressions.
6. **Sigil order:** visibility prefix, then `& ! ^ % < > ~` in that fixed order.
7. **No semicolons, no braces** outside `@{ }`, attribute syntax, and expression-level constructs.

---

## 12. Grammar (EBNF, abridged)

```ebnf
document      = [header] {declaration | statement} ;
header        = {alias-decl | use-decl} ;
alias-decl    = "alias" IDENT "=" type NL ;
use-decl      = "use" qualified-name NL ;

declaration   = ns-decl | type-decl | member-decl | verbatim ;
ns-decl       = "ns" qualified-name NL ;
type-decl     = [visibility] type-kw {sigil} IDENT [type-params]
                [primary-ctor] [":" base-list] {where-clause}
                (NL INDENT {declaration} DEDENT | NL) ;
type-kw       = "cls" | "stc" | "rec" ["stc"] | "ifc" | "enm" | "dlg" ;
visibility    = "-" | "#" | "+" | "#+" | "-#" ;
sigil         = "!" | "^" | "%" | "~" | "&" | ">" | "<" ;

member-decl   = field-decl | prop-decl | method-decl | ctor-decl
              | event-decl | indexer-decl | verbatim ;
field-decl    = [visibility] [sigil] "_"IDENT ":" type ["'"] ["=" expr] NL ;
prop-decl     = [visibility] {sigil} IDENT ":" type
                (["*" | "'"] ["=" expr] NL
                | "=>" expr NL
                | NL INDENT accessor {accessor} DEDENT) ;
method-decl   = [visibility] {sigil} IDENT [type-params]
                "(" [param-list] ")" [":" type] {where-clause}
                ("=>" expr NL | block | NL) ;
ctor-decl     = "new" "(" [param-list] ")" [":" ("base"|"this") arg-list]
                ("=>" expr NL | block) ;
param         = {param-mod} IDENT ":" type ["=" expr] ;
param-mod     = "ref" | "out" | "in" | "params" ;

block         = NL INDENT {statement} DEDENT ;
statement     = csharp-statement-noparen-nosemi | verbatim ;
verbatim      = "@{" balanced-csharp "}" NL ;

type          = csharp-type-with-aliases ;
expr          = csharp-expression ;
```

`csharp-*` productions delegate to the Roslyn C# grammar with the stated deltas (no statement parentheses, no semicolons, alias substitution in type position).

---

## 13. Worked example

C# (~95 BPE tokens):

```csharp
public sealed class OrderService
{
    private readonly IRepo _repo;

    public OrderService(IRepo repo) => _repo = repo;

    public async Task<Order?> GetAsync(int id)
    {
        var o = await _repo.FindAsync(id);
        return o?.Validate() == true ? o : null;
    }
}
```

Canonical TCS (~45 BPE tokens):

```
cls! OrderService
  -_repo:IRepo'

  new(repo:IRepo)=> _repo = repo

  ~GetAsync(id:i):T<Order?>
    var o = await _repo.FindAsync(id)
    o?.Validate() == true ? o : null
```

---

## 14. Round-trip architecture (informative)

- **Parser:** recursive descent emitting `SyntaxFactory` nodes directly, so diagnostics map to TCS positions. (v0 MAY transpile to C# text and call `CSharpSyntaxTree.ParseText`.)
- **Emitter:** `CSharpSyntaxVisitor<string>` over any `CSharpSyntaxTree`, plus a binder pass (§3.2, §11.4) when a `Compilation` is available.
- **Verification:** property-based round-trip tests over a large corpus (e.g. the Roslyn repository), asserting `SyntaxFactory.AreEquivalent(T, P(E(T)))`, plus tokenizer benchmarks gating any sigil or alias change.

## 15. Conformance

An implementation conforms if it (a) parses every document in the conformance suite to the reference tree, (b) emits canonical form per §11, and (c) passes round-trip equivalence on the corpus. Constructs it cannot shorthand MUST round-trip through `@{ }` rather than fail.
