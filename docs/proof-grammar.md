# Proof clauses and bindings in Blood

## Status

Draft. This is a language design for review. The examples marked with `@proof`, `spec fn` and `lemma fn` require compiler work. The [binding cases](proof-grammar-cases.md) give the expected outcomes for that work.

## Goal

Let a reviewer state which observable properties must survive an implementation change, and let the compiler check those properties without changing the execution of the program.

## Summary

Keep ordinary contracts executable. Attach logical obligations to a signature or loop with `@proof`. Use the same marker for local reasoning. Put reusable definitions in `spec fn` and proved facts in `lemma fn`. The distinction is grammatical, independent of user-defined names. Every claim has an owner, a scope and a precise point at which it must hold.

```blood
pub fn midpoint(lo: u32, hi: u32) -> u32
    requires lo < hi
    ensures { r => lo <= r && r < hi }
    @proof {
        ensures { r => math.int(r) == math.int(lo) + (math.int(hi) - math.int(lo)) / 2 };
        modifies();
        succeeds true;
    }
{
    lo + (hi - lo) / 2
}
```

The range is checked on a successful execution. The proof also asks for exact rounding and a successful return for each admitted input. Replacing the body with `(lo + hi) / 2` can violate these claims. A mathematical expression in the specification never changes the arithmetic used by the body.

## Background

[Signature parsing](../compiler/syntax/parse/signature.blood) accepts repeated executable clauses. [Contract checking](../compiler/check/contracts/requires.blood) emits ordered guards and checks saved result values. Ordinary calls, brace closures and records already occupy positions that resemble specifications. The [language guide](guide/language.md) describes dotted lookup and the prelude. There are no import statements. Proof declarations need visibility and type checking in that setting.

## Requirements

### Must have

1. Parse and bind every previously valid ordinary source identically. Compare executable contracts, effects and lowered instructions with proof sections absent.
2. Distinguish logical clauses at the grammar boundary. Resolve every reference exactly once. Reject invalid positions, unavailable places, capture, ill-typed clauses and effects in logic.
3. Check each clause at its own program point. Preserve definedness, precondition order, success, typed failure, cleanup and trap edges. Require evidence for every published fact.
4. Supply induction, measures, snapshots, frames, quantifiers, mathematical arithmetic, ghost data, definitions, lemmas and assertions with the bindings below.
5. Preserve the full proof inventory and origins through canonical encoding, specialization, edits and recovery. A missing proof node prevents verification.
6. Erase all logical operations without changing the runtime ABI, control flow, evaluation order, ownership or diagnostics for invalid executable code.

### Should have

1. Format clauses in source order and navigate from each use to its binder, including generated declarations.
2. Explain the failed operation and its assumptions at both the claim and the calling expression. Identify the exact solver limit if exhausted.

### Non-goals

This draft introduces no trusted source axioms, arbitrary user triggers, runtime evaluation of quantified formulas, automatic contract removal or new executable numeric types. An accepted grammar does not imply solver coverage.

## Design

### Overview

A marker consists of the punctuation `@` and the adjacent unescaped word `proof`. Other whitespace and comments follow ordinary token rules. Dispatch only in the positions below. Existing item attributes, hash pins, escaped identifiers, record literals and closure calls retain their grammar. Within logical syntax, test contextual words before stripping escapes. For example, `old(x)` selects a snapshot, while `r#old(x)` and `m.old(x)` select ordinary names subject to logical call rules.

### API surface

In the grammar, quoted tokens are literal. Brackets denote an option, braces repetition and parentheses grouping. Capitalized names without a production refer to existing Blood syntax or a category defined in the text. `List(X)` means one or more X separated by commas with no trailing comma. Logical units end in explicit semicolons, including the last one. Newlines do not replace them.

```ebnf
Function   = Attributes Visibility "fn" Name Generics Params [ "->" Type ]
             From Needs Fails { Exec } [ Header ] Body
Exec       = "requires" Condition | "ensures" ResultClosure
Header     = "@proof" "{" Clause { Clause } "}"
Clause     = ( "requires" P | "ensures" Result | "succeeds" P
             | "fails" Errors | "only_errors" | Frame | Measure
             | "ghost" "(" List(Typed) ")" ) ";"
Result     = "{" Name "=>" P "}"
Errors     = "{" [ List(ErrorRow) ] "}"
ErrorRow   = Type "as" Name [ "when" "(" P ")" ] "=>" P [ Frame ]
Frame      = "modifies" "(" [ List(Place) ] ")"
Measure    = "decreases" "(" List(P) ")"
Typed      = Name ":" LogicType
LogicType  = Type | "math.int" | "math.nat"

Loop       = ( "while" Condition | "loop" [ StateInitializers ] ) [ LoopProof ] Body
           | "for" Pattern [ ":" Type ] "in" [ "mut" | "move" ] Iterable
             [ LoopProof ] Body [ "else" Body ]
LoopProof  = "@proof" "{" LoopFact { LoopFact } "}"
LoopFact   = ( "invariant" P | Measure | Frame ) ";"
Local      = "@proof" "{" Step { Step } "}"
Step       = ( "ghost" Name [ ":" LogicType ] "=" P | "set" Name "=" P
             | "snapshot" Name | "assert" P | "apply" ProofCall ) ";"
GhostArgs  = "@proof" "(" List(P) ")"

Spec       = Visibility "spec" "fn" Name Generics ProofParams "->" LogicType
             [ Header ] "{" P "}"
Lemma      = Visibility "lemma" "fn" Name Generics ProofParams
             LemmaHeader "{" { Step } "}"
LemmaHeader = "@proof" "{" LemmaFact { LemmaFact } "}"
LemmaFact  = ( "requires" P | "ensures" P | Measure ) ";"
ProofParams = "(" [ List(Typed) ] ")"
ProofCall  = Path [ TypeArguments ] "(" [ List(P) ] ")"
Quantified = ( "forall" | "exists" ) "(" List(Typed) ")" "{" P "}"
Snapshot   = "old" [ "[" Name "]" ] "(" Place ")"
Lift       = ( "math.int" | "math.nat" ) "(" P ")"
Extent     = ( "math.len" | "math.size" ) "(" P ")"
Narrow     = "math.narrow" "<" MachineInteger ">" "(" P ")"
```

`Visibility`, `Generics`, `From`, `Needs` and `Fails` include the ordinary empty alternatives where legal. Keep the existing parsing of executable conditions, both closure spellings, inline generic bounds, state initializers, ranges and loop results. The function production shows the body-bearing case with an optional addition. Other ordinary items retain their grammar.

| Position | Accepted forms | Restrictions |
|---|---|---|
| Namespace | Spec, Lemma | Explicit body, ordinary visibility, no foreign binding, service, failure effect or runtime parameter mode |
| Named free function or concrete method with body | Header | Once after the complete signature and executable clauses. No closure, trait declaration, bodyless method, layer, intrinsic or extern attachment |
| Loop header | LoopProof | Once immediately before the body, after the complete condition, initializer list, range or iterable |
| Ordinary block, at a statement boundary | Local | Consume the whole block as a statement. Require an ordinary statement separator before the next statement. No expression value |
| Direct named executable call with parentheses | GhostArgs | Once immediately after the closing parenthesis on the same line. The following token after the marker must be `(`. No indirect or closure call |
| Logical expression | Quantified, Snapshot, Lift, Narrow, Extent, ProofCall | Only spec functions return a value in logic. Lemmas are invoked by `apply` |

Look ahead through the marker. In `while ready() @proof { invariant true; } {}` the section belongs to the loop. In `while ready() @proof(n) @proof { invariant true; } {}` the parentheses attach n to the call and the braces attach to the loop. In logical contexts only, unescaped intrinsic paths and quantifier heads take priority in their designated positions. Escape the first word to request user lookup. `apply` selects a lemma. A value-producing proof call selects a spec.

A logical statement may be last. Remove it before choosing the executable tail, even if the preceding expression has a semicolon. An otherwise empty body has unit value. An annotation between a condition and its body always binds to that header. A section after a loop is a local statement and cannot contain loop facts.

Allow repeated requirements, guarantees, assertions and invariants in written order. All other header clauses and loop facts are singletons. A ghost parameter group comes first. Its names cannot duplicate runtime formals. They are invisible to ordinary executable clauses and expressions. A spec header accepts requirements, guarantees and a measure. A lemma header accepts requirements, guarantees and a measure, has no result binder and uses `ensures P;` in place of `ensures Result;`. Require at least one lemma guarantee. No bodyless facts. An empty lemma body still needs proofs of all guarantees. A logical definition or lemma parameter is immutable. A local ghost binding can be updated explicitly with `set`. A runtime function with ghost parameters requires exactly one ghost actual per formal in declaration order at every verified call. An unverified external entry with no witness cannot use facts depending on it.

### Data structures

Keep one surface tree. Add ordered logical clauses, step and term variants indexed by the enclosing surface owner and carrying spans, expansion origins and the opening marker. Store the ghost argument list on the call. Keep proof binder IDs distinct from executable local levels. A bound reference records its owner, lexical binder ordinal, type and observation point. An error row carries the resolved type definition and arguments, then its linked tag for the selected specialization. A frame holds resolved place projections, including the entry index for a subscript.

A canonical proof interface contains the declaration identity, normalized types and bounds, ordered clauses, proof dependencies, visibility, applicable semantics and format versions. Include the body dependency for a transparent specification and the statement for a lemma. Bind proof evidence to the body actually checked. Resolve names before hashing and use structural binder ordinals for bound uses. Keep a separate source map for names, locations and expansion sites. Never use an arena address, a display name or a linked tag alone as a persistent identity. Round-trip by kind, binder, arity, type, position and origin. Reject missing, repeated, unknown or invalid nodes.

### Algorithms

#### Scope and resolution

Use ordinary path lookup, package access, the prelude and generic evidence in a separate logical environment. Resolve executable names and overloads without proof candidates or ghost arguments. In logic search lexical bindings from inner to outer, then visible items. Types and constants retain their normal meanings. Admit only immutable representable constants. Proof functions have no overloads or implicit receiver conversions in this version. Reject a proof item colliding with another item of the same qualified name. Calls use an explicit path, ordinary generic syntax and ordinary bound checks. Infer omitted type arguments from actuals and expected result when unique. Diagnose ambiguity at the call. No special imports. A public promise must be well formed at its visibility boundary, including every type, fact and projection it exposes. An exported spec is opaque to other namespaces beyond its proved contract. Its defining equation may be unfolded inside its defining namespace once justified. Exported lemmas expose only the proved statement.

| Point | Additional values visible | Excluded values |
|---|---|---|
| Signature requirements, success guard, error guard | Entry formals including ghosts, receiver and type parameters | Result, error, body locals |
| Each result closure | A fresh immutable binder for the saved successful value and final formals | Other result binders and errors |
| Each error predicate | Matching error binder, public fields and final formals | Other rows, success binder |
| Loop head | Outer live observations, loop state after simultaneous initialization or update | Body locals, current element, condition pattern on a failed test |
| Body step | Earlier live locals, valid shared captures, matched binders and preceding ghost bindings | Later declarations, moved values, unsupported reads |
| Quantified predicate | Fresh typed immutable binders over the whole predicate | Sibling predicates |
| Named snapshot use | Visible dominating snapshot label and places saved there | Later bindings, snapshots on only one predecessor |

Allocate all binders in a group together. Duplicate names in one group are errors. Inner quantified or result binders may shadow. Local ghost names and snapshot labels must be fresh in their block and remain available to later proof steps in that executable block and its children. Initializers resolve in the prior environment. Do not export a local from either branch at a join. Expansion introduces hygienic identities and records both definition and use. Reject substitution that would capture a name.

#### Expressions and arithmetic

`P` is the pure subset of ordinary Blood expressions. It includes literals, immutable observations of names, field access, indexing, grouping, unary `!` and negation, binary Boolean, comparison, bitwise and arithmetic operators, pure `if` with both arms, and the logical primaries above. A place is a visible root followed by zero or more field or single index projections. No range as a value, assignment, executable assertion, closure, implicit conversion, effectful call or unchecked memory access in logic. A predicate must have type `bool`. Quantifiers have typed, nonempty binder lists. Each ranges over all valid values of its type. A false guard can restrict a universal with `!guard || property`, or an existential with `guard && property`. Empty domains make universal claims true and existential claims false. Require definedness wherever the predicate can be evaluated.

Use `math.len(xs)` for the logical length of a finite indexed sequence, in mathematical naturals. Index by a natural or an unsigned machine index, preserving its value. In both cases prove a strict upper bound by the length. Use only built-in reads and operators. An overloaded getter, index or arithmetic operation dispatching to executable code is invalid in logic. Mathematical numbers support ordering, equality, addition, subtraction, multiplication, division and remainder. Unary minus requires a signed type. Bitwise operations and shifts require machine integers.

From weakest to strongest use `||`, `&&`, equality, ordering, bitwise OR, XOR, AND, shifts, addition and subtraction, multiplication, division and remainder, unary prefixes, then projections. Preserve ordinary left associativity. Forbid comparison chains. Quantified bodies end at their own closing brace. A generic call consumes angles only by the ordinary type argument rule. Parenthesize comparisons at an ambiguous boundary. No new infix operators. A guard protects only the evaluated arm, including right operands of short-circuit operators.

Executable body arithmetic retains its own widths, signs, overflow policy and traps. Executable `requires` and `ensures` use checked arithmetic even on a wrapping function. Machine arithmetic in logical clauses uses checked operations and requires a proof that no trap occurs. Logical integer literals take a unique expected numeric type, including from a typed operand. A negative literal is checked with its sign. Reject an unconstrained numeric literal, a negative natural and mixed arithmetic without explicit conversion. Lift to unbounded signed integers or nonnegative naturals explicitly, preserving the mathematical value. Natural conversion and subtraction require a nonnegative result. Narrowing requires a proved target range. Mathematical division truncates toward zero, remainder is the dividend minus quotient times divisor, and the divisor must be nonzero. Prove definedness before adding any partial expression as a fact.

#### Preconditions and exits

1. Evaluate executable preconditions in the original order. Prove helper calls and partial operations under facts established so far. A caller must establish each guard before using the advertised result. The body may assume only successfully completed guards. A caller must prove every logical requirement before using a logical guarantee. Check the callee for every admitted assignment of runtime and ghost parameters and for every allowed behavior. Unchecked indirect calls supply no summary. An existential witness of success never implies success of a particular call.
2. Check logical requirements in their written order after the executable entry guards. Logical facts cannot justify earlier executable operations. Check each ghost actual at the call's entry observation point after argument evaluation and before invocation. Ghost actuals introduce no runtime reads. A reference to a moved argument requires an explicit snapshot captured before the move. Reject a reference to an unavailable place.
3. A guarantee depending on logical assumptions is conditional. At a public boundary either validate the needed facts, prove them from checked entry facts, or record the dependency as an outstanding caller obligation. A contract never licenses erasing an unverified runtime check.
4. Preserve existing executable success checks at their lowered positions. Check logical guarantees at each actual successful return using the saved result and post-cleanup state. A returned user enum remains a success. A handled or defaulted failure continues into the handler or default branch. A propagated or rethrown error owes the row for the escaping type and specialization after cleanup. A trap has its own safety goal and skips cleanup where the lowering does. An unknown transfer leaves affected continuations unresolved.
5. Resolve `fails` rows by type and specialization, rejecting duplicates, ambiguity and absent types. Omission leaves declared failures unrestricted. An empty list of rows forbids them all. A listed failure must satisfy its optional entry guard, payload predicate and frame. Any unlisted failure violates the claim. A row binder is visible only to its predicate. `only_errors` requires at least one row, disallows a success clause of the form `succeeds` and requires every admitted execution to terminate in a permitted typed failure. A trap, interruption, divergence or successful return cannot satisfy it. A verified error-only API still has no successful witness. The separate `no-exit` outcome continues to fail strict mode.
6. `succeeds P` requires successful termination on **every** admitted input satisfying the entry predicate P. Failure, trap and divergence cannot count as success. An unresolved termination obligation blocks that result. Report separately whether **any** admitted input succeeds, whether the domain is inhabited and whether the success guard is feasible. A vacuous guarantee supplies no witness.
7. Additional exit policies supplied by `--exits` (see [typed exits](../compiler/smt/exits.md)) conjoin with source claims. Check each independently on the same unfiltered paths. No claim may exclude a path from another check. Map `when`, `post` and `writes` to the guard, predicate and per-row frame. Bind the reviewed policy digest and row map to the same linked signature as the source. Resolve a new row order afresh and invalidate evidence for the old map. Show both origins for conflicting obligations.

#### Snapshots, frames and induction

A bare `old(place)` reads the value at function entry, including in a loop. The root must be a formal visible under the same binding ID at entry. A named snapshot records available observations at that statement, before the following step. A label must dominate every use in the same activation. Reject a label escaping a loop iteration or branch. An index expression is evaluated at the selected point using the bindings resolved at the use. Rigid quantified variables retain their logical value. Mutable indices use their saved value. Prove index bounds against the saved length. Reject nested snapshots, shadowed roots with no saved observation, unsupported aliases, effects and reads of an unavailable place at the capture point. A saved observation remains a value even after a subsequent move.

A frame constrains actual writes through externally observable mutable places and their projections, including writes in callees and cleanup. A function frame applies to all outcomes. A row frame is an additional constraint on the entire history of that failure. A loop frame covers test, advance, body, update and cleanup. A listed root permits writes within its footprint. A subscript is fixed at frame entry. Evaluate frame terms for definedness there. Omission adds no restriction. `modifies()` forbids all such writes. Restoration cannot cancel a write. Check permissions at the write or against a validated callee summary. Normalize projections with ownership and alias information. Unsupported overlap or unknown effects leave an obligation open. Pure local changes outside an observable footprint are allowed.

Establish invariants after loop initialization, before the first test or iterator advance. To reason about an arbitrary visit, forget every potentially modified value, including aliased writes and ghost updates. Retain only unchanged facts, valid type constraints and the invariants whose establishment and preservation must be proved. An incomplete write set blocks the induction unless all possibly affected state can be forgotten. For a stateful loop evaluate initializers in the outer scope, then introduce all state binders simultaneously. Check each back edge after updates and cleanup, including fallthrough and `continue(next)`. Test or iterator effects transform the state before either outgoing edge. Give a body a successful pattern and current element only after matching. A normal exit uses the exhausted or false edge, with resulting state changes. A `break` has its own value, facts and cleanup. Never attach a false-test assumption to it. Handle the `else` path according to ordinary lowering. A return or failure goes directly to its appropriate obligations. Do not expose an element, iteration-only label or new loop state at the outer join.

A measure is a nonempty tuple of mathematical naturals. Compare lexicographically, requiring equality on the prefix and strict decrease at the first changed component. Prove definedness and membership on entry and before each back edge or recursive call. For a recursive component require identical arity and a measure on every member. An allowed structural measure uses the natural size of a finite inductive value, written `math.size(P)` as a logical primary. Define size as one constructor plus the sum of the sizes of recursive children. Exclude cyclic and opaque representations without a proved size law. Compare the callee's entry measure after substitution to the caller's saved entry measure. Resolve forward references as a group. An inductive hypothesis may be used only on a proved smaller call. No unproved assertion, recursive equation, lemma or dependency cycle can discharge its own premises. Ordinary partial correctness makes no termination promise. Recursive spec functions and lemmas require termination. For a success obligation, a missing termination proof on a relevant loop or recursive path blocks acceptance.

An `assert` in logic generates a proof obligation, with any subsequent use conditional on its proof. An `apply` requires a proved lemma and discharges its preconditions at that point. A spec call similarly owes its preconditions. Prove a definition pure, total on its admitted domain and well defined before using its result. Logic may inspect immutable snapshots but cannot move, borrow, drop, dispatch effects, select runtime overloads, make an invalid executable access legal or control a runtime branch.

### Integration points

| Stage | Boundary and required behavior |
|---|---|
| [Item](../compiler/syntax/parse/item.blood), [control](../compiler/syntax/parse/control.blood), [expression](../compiler/syntax/parse/expr.blood) | Recognize the marker before consuming a body or statement. Use the existing `@` punctuation. Keep proof data on the [surface](../compiler/syntax/surface.blood). |
| [Resolution](../compiler/resolve/items_more.blood) and [contract checks](../compiler/check/contracts/requires.blood) | Resolve logical identities separately. Check modes, types and effects before creating obligations. Preserve runtime guard order. |
| [Canonical functions](../compiler/codec/function.blood) and query publication | Encode all attachments. Publish one validated proof interface per specialization. A changed public promise invalidates dependent proofs even when executable signatures match. |
| [Linked obligations](../compiler/smt/README.md) | Track per-clause identity, precise source path and evidence dependencies. Preserve unsupported goals in the report. |

A parse failure after a recognized marker commits to a proof diagnostic. Mark the owner invalid. Point at the first unexpected token, with a secondary location at the opening marker or binder. Synchronize at a semicolon or closing brace at the entry depth, respecting nested parentheses, brackets, braces and tokenized literals. If a close or executable body is missing, stop at the next unambiguous sibling item without consuming it. Do not retry as an executable expression. A batch parse may reject the unit. Editor recovery must retain the next valid item. A recovery node never publishes evidence.

Ordinary checking validates syntax, names, types and modes without a solver. Advisory verification identifies unsupported operations, missing evidence, limits and countermodels separately. Strict verification rejects any remaining obligation or invalid evidence in scope. No setting silently drops an unknown construct. Preserve executable guards in all cases.

## Correctness

### Invariants

The executable projection is independent of ghost values. Each reference maps to one visible binder. Each partial operation has an earlier proof of its domain on the evaluated path. Every assumed fact has a checked dependency or an explicit entry premise. The number and identities of obligations survive canonical round trips. Termination and reachability are separate properties.

### Crash safety

Parsing and binding build immutable data in memory. Publish typed nodes, their manifest and evidence only after a complete validated write through existing storage. A crash before publication leaves the prior revision usable only under its original key. Reject a partial record, missing attachment or mismatched body on read. Rebuild from the selected snapshot.

### Concurrency

Use per-owner binder ordinals and stable declaration order. Readers pin one revision through verification. Publish only if its dependencies still match. Cancellation discards unpublished changes. An edit during verification cannot combine new claims with an earlier body. Compare single-worker and parallel canonical bytes and obligation sets.

### Edge cases

The [case matrix](proof-grammar-cases.md) spells out the required positive and negative controls, including shadowing, empty domains, zero iterations, partial expressions, restored writes, stale error tags and malformed annotations.

## Performance

### Expected characteristics

Recognize a marker with bounded lookahead. For n tokens, parse and retain O(n) logical syntax plus the ordinary parsing cost. Use a stack of bindings per interned name for expected constant-time lookup and O(n) total lexical storage. Existing overload resolution and type inference have independent costs. A dependency graph with v declarations and e edges admits O(v + e) component analysis. Formula expansion and solver work have no comparable linear bound. Charge nesting, expansion, instantiation and query limits separately. A limit produces a located unresolved obligation.

### Benchmarking plan

Compare the whole repository without proof additions to the same revision of the seed build. Record parse and check time, peak memory, canonical size, diagnostics, executable projections and emitted behavior. Then vary binder depth, clause count, quantifier nesting, recursion and fan-out independently. Compare cold and warm runs, a body edit, a public clause edit, interrupted publication, parallel readers and a host with no solver. Collect accepted, refuted and unresolved counts with each timing. Run the [case matrix](proof-grammar-cases.md) as front-end and semantic tests as each feature lands.

## Alternatives considered

* A bare `proof { ... }` already admits record and brace-call readings. A postfix bang can conflict with a following negation. The marked spelling is disjoint at the designated positions.
* New reserved words would break ordinary names. Contextual dispatch keeps existing uses, as illustrated by the [Dafny parser](https://github.com/dafny-lang/dafny/blob/master/Source/DafnyCore/Dafny.atg).
* Treating `old` only as a heap switch would leave mutable scalar formals surprising. Entry snapshots and explicit labels make the selected value observable in the text. Compare the [Dafny manual](https://dafny.org/dafny/DafnyRef/DafnyRef) and [WhyML reference](https://why3.org/doc/syntaxref.html).
* Permitting arbitrary executable calls from a specification would make erased reasoning depend on operations with effects. The [Verus mode distinction](https://verus-lang.github.io/verus/guide/modes.html) motivates explicit call boundaries. Here even partial mathematical operations require a definedness proof.

## Open questions

No syntax choice here requires solver support. Quantifier trigger selection, richer ghost resource types and a future interface for revealing opaque definitions remain separate design work. Until specified, unproved instantiations stay unresolved, ghost data is pure and clients may use only published guarantees.

## References

1. [Dafny on loop and recursive measures](https://dafny.org/latest/OnlineTutorial/Termination) and [inductive lemmas](https://dafny.org/dafny/OnlineTutorial/Lemmas.html).
2. [Verus on mathematical integers](https://verus-lang.github.io/verus/guide/integers.html), [specification functions](https://verus-lang.github.io/verus/guide/spec_functions.html) and [proof blocks](https://verus-lang.github.io/verus/guide/proof_functions.html).
3. [Verus on quantifiers](https://verus-lang.github.io/verus/guide/forall.html) and [loop obligations](https://verus-lang.github.io/verus/guide/while.html).
4. [Why3 verification condition generation](https://why3.org/doc/vcgen.html) and [WhyML syntax and semantics](https://why3.org/doc/syntaxref.html).
