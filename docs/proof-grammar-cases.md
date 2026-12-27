# Binding and rejection cases for proof syntax

These are hand-resolved fixtures for the [draft grammar](proof-grammar.md). They give expected results for implementation tests. They are not reports of an existing parser run. Each line or row is independent unless grouped. A negative case may be valid syntax with a false obligation. Its expected phase is part of the test.

## Compatibility and placement

In this table `proof` is an ordinary Boolean for conditions, a user function for a closure call, or a user record for construction. Each case has its own namespace. `x` is a visible value and `f` is the function under test. The markers are syntax, never bindings.

| Keep or accept | Change in the negative case | Expected behavior |
|---|---|---|
| `while proof { break }` | `while @proof { invariant true; } {}` | Resolve the ordinary condition. Reject a missing condition before the marker. |
| `requires proof` followed by a body | `requires @proof { requires true; }` | The first name is a formal. The second case lacks an executable predicate. |
| `proof { x => x }` | `@proof { x => x }` | A closure parameter shadows the outer x and is returned. A proof step cannot start with that binder. |
| `proof { x: 1 }` or `proof { x }` | `@proof { x: 1 }` | Resolve the field, with the outer x as the shorthand value. A field is no proof step. |
| Ordinary `old(x)`, `obj.old(x)`, `r#proof(x)` | `@proof { assert obj.old(x); }` with an executable method | Resolve the respective function, method on obj and escaped name. Disallow the executable call in logic. |
| Types `int`, `nat` and values `spec`, `lemma`, `ghost`, `invariant`, `decreases`, `exists`, `forall`, `modifies` | Use an unbound `ghost` in an executable expression | Look up every ordinary name. An absent one is a name error. |
| `pub fn f() @proof { requires true; } {}` | Add a second header, put it before executable clauses, or split the marker as `@ proof` | Reject the second section, misplaced clause or broken marker at the offending token. |
| `pub fn f() @proof // note` followed on the next line by `{ modifies(); } {}` | Insert a marker on an extern, intrinsic, closure, trait declaration or layer | A line comment preserves the attachment. Reject the unsupported owner and Blood's unsupported block comment syntax. |
| A newline before the header and before the body | Remove the second opening brace and start the next item | Reject a missing body and retain the next item for editor recovery. |
| `@proof { assert true; }` in a block | Use the same text as a call argument or assignment RHS | It is a statement with no value. |
| `@proof { assert true; }` | `@proof { assert ; }`, `@proof {}` or omit the semicolon | Report the missing predicate, missing step or separator. Never discard the obligation. |

Keep ordinary `ensures { r => r == x }` and pipe closures executable with a fresh r bound only in their own expression. Compare pre-change parse, resolution, lowered guards and output on ordinary functions and the complete source corpus. Repeat name and attachment cases across comments and newlines. A newline that already separates an ordinary call from a brace retains its ordinary meaning.

## Arithmetic and lexical scope

```blood
pub fn keep(x: u8) -> u8
    @proof {
        requires x > 0;
        ensures { r => r == old(x) };
        ensures { r => forall (x: u8) { exists (y: u8) { y == x && r > 0 } } };
        modifies();
    }
{
    @proof {
        ghost saved: math.nat = math.nat(x);
        snapshot before;
        assert old[before](x) == x;
        set saved = saved + 1;
        assert saved > math.nat(x);
    }
    x
}
```

| Binder | Occurrences and inferred types |
|---|---|
| `keep` | Exported ordinary function. The parameter, return type and both quantifier type names refer to builtin u8. |
| `x₀` | Formal at ordinal zero. The requirement, first `old`, both lifts, both sides of the snapshot equality and the executable tail resolve to it. Zero in the requirement is u8. |
| `r₁`, `r₂` | Distinct saved u8 results. The first equality uses r₁. The quantified body uses r₂ and compares it with a u8 zero. |
| `x₃`, `y₄` | Rigid u8 binders of the universal and existential respectively. Only the innermost equality refers to them. Neither escapes the braces. |
| `saved₅` | Logical natural. Its initializer sees x₀. The update targets saved₅, reads its preceding value and adds a natural one. The final assertion reads the updated version. |
| `before₆` | Snapshot label at the second step. It captures x₀. The subscript in `old[before]` names the label, not a numeric index. |

Use the following substitutions with the same environment. A typed variable `d: u8` is an additional formal where needed. `a` denotes a live indexed parameter with two elements, `i` its mutable machine index. For array reads supply separate proofs of the stated index bounds.

| Valid term or clause | Invalid variant | Expected result |
|---|---|---|
| `requires d != 0 && x / d > 0;` | `requires x / d > 0 && d != 0;` | The right guard in the negative cannot protect division by zero. |
| `requires d != 0; requires x / d > 0;` | Reverse the clauses | Later assumptions cannot justify an earlier division. |
| `ensures { r => r == x };` | `ensures { s => r == x };` | The sibling r is unavailable. An error binder is equally unavailable here. |
| `forall (x: u8) { x == x }` | `forall (x: u8, x: u8) { true }` | Both occurrences use the inner x. Reject the duplicate at its second declaration. |
| `exists (y: u8) { y == x }` | `exists (y) { y }` | Require an explicit type, then a Boolean body. |
| `forall (j: u8) { j != 0 || j == 0 }` | `forall (j: u8) { 0 <= j < 2 }` | Disjunction groups outside comparisons. Reject chaining at the second comparison. |
| `old(x)` at the first postcondition | `forall (x: u8) { old(x) == x }` | The new x has no entry root. Never fall back to x₀. |
| `old(a[i])` | `old(a[old(i)])` | Both a and i refer to entry. Reject the nested snapshot. A rigid quantified index instead keeps its quantified value. |
| `old[before](x)` after the snapshot | Use the label earlier or only define it in one branch | Require dominance and lexical visibility. |
| `math.int(x) - 2` | `math.int(x) - d` | Infer a mathematical two. Reject mixed domains. |
| `math.nat(x) - 1` under `x > 0` | Subtract 2 at x equal to 1 | Natural underflow is an unsatisfied definedness goal. |
| `math.narrow<u8>(math.int(x))` | Narrow `math.int(x) + 1` at 255 | Prove range before converting. No implicit wrap. |
| `math.int(x) / -2` | Divide by zero | At x equal to 3, quotient is −1 and remainder is 1. Reject the unguarded zero case. |
| `ghost copy = x;` | `ghost copy = copy;` with no outer copy | Infer u8 from the earlier value. Reject a forward reference. |
| `set saved = saved + 1;` | `set x = 0;` | Only a ghost variable may be updated. |
| `assert x == x;` | `assert false;` | The latter is a refutation in an inhabited context. Later assertions cannot hide it. |

For a type with no valid values, `forall (v: Empty) { false }` is true and `exists (v: Empty) { true }` is false. Here Empty denotes the empty type fixture and v is a new unused binder. A failure to establish emptiness cannot stand in for this evidence.

## Functions, lemmas and visibility

```blood
pub spec fn twice(n: math.nat) -> math.nat
    @proof { ensures { r => r == n + n }; }
{ n + n }

pub lemma fn bound(n: math.nat)
    @proof { ensures twice(n) >= n; }
{ assert n + n >= n; }

pub fn echo(x: u8) -> u8
    @proof {
        ghost(limit: math.nat);
        requires math.nat(x) <= limit;
        ensures { r => math.nat(r) <= limit };
    }
{
    @proof { apply bound(limit); }
    x
}

pub fn client(x: u8) -> u8 { echo(x) @proof(math.nat(x)) }
```

Each n is local to its definition. Both n occurrences in the sum use that definition's parameter. The spec result r is its own natural binder. The lemma calls the visible spec with its own n. Its assertion uses the same n twice on the left and once on the right. In echo, x is the runtime formal, limit is the sole ghost formal, and r is the saved result of type u8. The requirement lifts x. The guarantee lifts r. The application invokes the proved lemma with limit. The tail returns x. In client, both x references denote the client's own u8. The first becomes the runtime argument to echo, the second the natural value for limit. No limit reaches the executable call. All occurrences of `math.nat` denote the logical type or the lift, according to position.

| Accept | Negative change | Expected result |
|---|---|---|
| Spec body `n + n` | Replace with an effectful call, a recursive call without descent, or an executable method | Reject effect or mode, or block unproved recursion. |
| Lemma guarantee `twice(n) >= n` | Replace with `twice(n) > n` | Refute at zero. A false lemma cannot become an assumption. |
| `apply bound(limit);` | Use `apply twice(limit);` or invoke bound as a predicate | Reject the wrong declaration kind. |
| `ghost(limit: math.nat);` | Name the ghost x or reference limit in executable code | Reject a collision or a proof-to-runtime dependency. |
| `echo(x) @proof(math.nat(x))` | Omit the ghost argument, pass two, or pass zero at x equal to 1 | Reject arity or refute the caller obligation. |
| A logical declaration `pub spec fn copy<T>(v: T) -> T { v }` for representable T called as `copy<u8>(x)` | Pass an argument of the wrong type, or give a second proof item the same path | Reject a mismatched T or duplicate name. T binds both signature types and v denotes its parameter. |
| `lib.twice(n)` in another namespace with visible lib and n | Publish a guarantee mentioning a private helper or private field, or add an import statement | Reject access at the reference, or reject the unsupported syntax. Clients use the guarantee only. |
| Forward reference to a proved lemma | Mutually assume two lemmas without a common decreasing tuple | Reject circular reasoning. |
| `decreases(math.size(tree));` on a finite inductive tree with a call on a proper child | Recur on tree itself, or use size on an opaque cyclic graph | Require strict descent and a defined measure. |

For the generic case the callee's T is a fresh generic binder and x is the client's u8. For the structural case tree is the current formal. Its child must be the smaller value proved by the case split. A generic bound requiring an implementation is resolved by the ordinary evidence lookup. Reject a missing or ambiguous selection at the call.

## Loops

```blood
pub fn count(n: u8) -> u8
    @proof { ensures { r => r == n }; succeeds true; }
{
    loop (i: u8 = 0) @proof {
        invariant i <= n;
        decreases(math.nat(n) - math.nat(i));
        modifies();
    } {
        if i == n { break i }
        continue(i + 1)
    }
}
```

Every n denotes the sole parameter. The result r denotes the value delivered by break. The initializer sees the outer scope, zero is u8, and i is a new state binder. The invariant, second lift, guard, break and update all read the current i. The first lift reads n. The difference is a natural. If n is zero the initial head breaks. On the update path i is strictly smaller than n, so increment fits even at the largest n. The new difference is smaller by one. The frame allows local state updates. There is no false-test premise on break.

| Accept | Reject or leave open | Expected check |
|---|---|---|
| The state loop above | `continue(i)` | Fails strict decrease. |
| `decreases(math.nat(n), math.nat(i));` on an edge reducing i with n fixed | Swap a pair where the first component grows | Strict lexicographic order. Variables denote current state. |
| `loop @proof { invariant true; } { break }` | A measure with no components or two measures | Reject syntax or duplicate clause. |
| `while i < n @proof { invariant i <= n; } { i = i + 1 }` starting at zero | Require `i < n` initially for n equal to zero | Establish facts even for a zero-trip loop. Both uses of i refer to a mutable outer local. |
| Same loop with `invariant true;` | Assume `i == 0` at exit for positive n | Forget the initial value on an arbitrary iteration. |
| `for k in 0..n @proof { invariant true; } { use(k) }` | Mention k in the head invariant or after exhaustion | k exists only in a matched iteration. use is an ordinary function taking the range element. |
| `for item in mut xs @proof { invariant true; } { visit(mut item) }` | Apply a frame forbidding the element write that visit performs | xs is a mutable parameter. The pattern item is its per-iteration element. visit is a checked mutable call. |
| `for k in 0..n @proof { invariant true; } { break k } else { n }` | Refer to k in the else expression | Exhaustion exposes n, never the current element. |
| A nested loop annotation before its body | Place `@proof { invariant true; }` after the closing brace | A local step is required there. |
| `forall (j: math.nat) { j >= math.len(xs) || xs[j] == xs[j] }` | Replace the guard with `j > math.len(xs)` | The latter reads past the end at equality. Both indexes are the rigid j. |

## Typed exits and cleanup

```blood
pub struct Bad { pub code: u64 }
pub fn update(mode: u64, mut log: u64) -> u64 fails { Bad }
    @proof {
        succeeds mode != 0;
        modifies(log);
        ensures { r => r == mode && log == old(log) };
        fails { Bad as e when (mode == 0) => e.code == 9 && log == 7 modifies(log) };
    }
{
    errdefer { log = 7 }
    if mode == 0 { fail Bad { code: 9 } }
    mode
}
```

Bad is the declared error type. Its code field binds both the construction label and projection. The row variable e is fresh and local to its predicate. The guard and success condition read the entry mode. Other mode references use the unchanged parameter. Both frames name the mutable parameter log. The postconditions read final log, while `old(log)` reads its saved entry value. The error cleanup writes that same parameter only on failure. The successful tail mode supplies the saved r. Every machine literal is inferred as u64.

For a fixture with exactly one linked error, the equivalent error policy uses row 1, `when: old(mode) == 0`, `post: error.code == 9 && log == 7`, `writes: ["log"]` and `success: old(mode) != 0`. The policy's error corresponds to e. Re-resolve the row from its owner on every signature change. The source success postcondition and function frame still apply.

| Claim | Negative control | Expected result |
|---|---|---|
| The update contract | Require code 8 or read e in the entry guard | Refute the payload, or reject an out-of-scope name. |
| Conditional success above | `succeeds true;` | Refute at zero even though a nonzero input succeeds. |
| The row frame above | `modifies()` on the row, including when the cleanup restores log | Refute the unauthorized write. |
| No row restriction | `fails {};` on update | An omitted list is unrestricted. An empty list prohibits Bad. |
| `only_errors; fails { Bad as e => e.code == 9 };` on a function always raising that error | Add a success, divide by zero, diverge, or add `succeeds true;` | Reject success and traps, leave unproved termination open, diagnose conflicting claims. Even a proved error-only claim leaves the separate strict success witness absent. |
| `@overflow(wrap)` on a body that adds one to u8 | Executable `ensures { x => x + 1u8 > x }` at result 255 | The fresh result x triggers a checked addition trap. A logical clause owes the same definedness check. |

## Recovery, erasure and publication

* Delete a binder, separator, closing brace or executable body and append `pub fn next() -> u8 { 1 }`. Preserve next as a new owner in editor recovery. The damaged owner cannot publish.
* Expand a generated assertion referring to a captured x below a fresh binder also named x. Preserve its original identity and use site. Reject an expansion missing either identity.
* Try to consume a linear parameter, mutate executable state, reorder a drop, select an overload or authorize an invalid runtime index through a proof. Reject each. Compare a valid erased program to its executable projection, including the preceding tail and cleanup order.
* Change only a public guarantee on a warm build. Require a different proof interface and invalidated callers. Remove a node or change a binder on round-trip. Reject the damaged interface. Vary worker count, interrupt publication and remove the solver. No partial or unproved result may appear as accepted.
