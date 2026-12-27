# Maintaining the contract verifier

Status: normative

A proof describes one selection under one set of premises. Keep runtime checks in place.
When changing the verifier, decide which old observations could still be justified.
Record that decision, the revision and the invalidation tests in the change review.

## Decide what to invalidate

Follow the [pre-alpha compatibility rules](../AGENTS.md). Replace incompatible formats in
one change with their readers, writers, tests and documentation. Readers must refuse older
and newer incompatible formats, even when the checksum matches. For disposable caches a
refusal means a miss. For an explicit user input report the error and stop.

| Change | Required decision |
|---|---|
| Syntax, binding, types or evaluation order | Pin the language by compiler revision. Update the [grammar](proof-grammar.md) and [binding cases](proof-grammar-cases.md). Track changes through parsing, resolution, checking, lowering, exported interfaces and claims. Unimplemented forms must fail closed. |
| Rule, axiom, theory, machine model or target | In [ProofPolicy](../compiler/drive/profile/proof/keys.blood), advance the relevant verifier, theory or model revision for a changed interpretation. Record new trusted assumptions explicitly. Check target width, overflow mode, failure paths, caller premises and both universal and feasible-path questions. |
| Solver or protocol | Pin executable bytes, order and flags. Keep the script header and limits in `ProofResources` current. Advance its protocol revision for changed reply semantics. Requalify before reuse. |
| Published interface or query result | In [the query schema](../compiler/query/schema.blood), advance `PROOF_WIRE` for incompatible interface bytes or meaning and `PROOF_RESULT_WIRE` for incompatible observations or dependencies. The result domain includes both. Recompute dependent products from checked input. |
| Local answer, report or embedded query receipt | Check both [cache envelopes](../compiler/drive/profile/proof/cache.blood). Advance `PROOF_CACHE_TAG` or `PROOF_REPORT_TAG` when its records could be misread. Include embedded records in this decision. A changed semantic key alone can force a miss with unchanged bytes. |
| Reports, explanations or replay | Keep `schema_version` at 1. Coordinate incompatible changes through the diagnostics, explanation, replay or witness version and its consumers. Validate the report inventory and guarantee. A replay script is private diagnostic output. Reproduce a minimized case only against matching checked inputs. |
| Reviewed policy or run receipt | Update the version and checksum domain for an incompatible change to [policy facts](../compiler/drive/profile/proof/review.blood) or [run evidence](../compiler/drive/profile/proof/run_receipt.blood). Require fresh review or a fresh run respectively. Never import a run receipt into a cached report. |

A checksum detects changed bytes. It gives no authority to the producer. Protect approved
policies and tool pins separately from code under review. Never repair a rejected artifact
by editing its version or recalculating its checksum.

Retain an advisory observation only when the current reader validates its dependencies,
question and tools. A global model change invalidates every observation under the old model.
If an edit affects only one obligation, exercise a second independent obligation under the
current model and check its answer still hits. Keep query receipts distinct from public run
receipts. An advisory query receipt allows the driver to recheck dependencies and discharge.
A run receipt describes the current invocation.

## Qualify a change

1. Record the upstream repository and revision, local base, compiler seed, matching
   standard library, target and solver pins. Inspect upstream changes to language
   semantics, generated guards, ownership, lowering, optimizer rewrites, query keys
   and runtime behavior. Resolve each difference explicitly before updating the base.
2. Retain commit authorship, attribution for imported prototype work and source notices.
   Preserve the [MIT license](../LICENSE), [third-party notices](../THIRD-PARTY-NOTICES.md)
   and [Unicode license](../UNICODE-LICENSE.txt). Record origin, revision and license for
   newly imported material. Blood expects a separately installed solver.
3. Use the [solver matrix and protocol](../compiler/smt/README.md#choosing-a-solver).
   Qualify each executable build and host separately. Check the binary digest before
   executing it, then record the version, flags and limits. Compare the candidate and
   previous qualified build on the same QF_BV corpus with an independent expected result.
   Include signed and unsigned boundaries, satisfiable and unsatisfiable cases, models,
   reachability, unknown, deadline, cancellation, truncation, malformed markers, protocol
   errors and disagreement. Reject conflicting results. Leave untested combinations
   unqualified. Update the pinned job and matrix only after these checks.
4. In a compiler checkout, run the focused controls alongside the normal compiler checks
   in [the workflow](compiler-workflow.md). The process-count control uses a POSIX shell
   fixture. Run it on a POSIX host. It needs no installed solver.

```sh
blood test compiler/query/session/proof/shape_tests.blood compiler/query/session/proof/results_tests.blood
blood test compiler/drive/profile/proof/compatibility_tests.blood compiler/drive/profile/proof/receipts_tests.blood
blood test compiler/drive/profile/proof/cache_tests.blood compiler/drive/profile/proof/publication_tests.blood
```

Check both directions across the version boundary with separate stores. Keep archived
evidence read-only. The controls rewrap valid rows in incompatible envelopes and recompute
checksums on incompatible policies and receipts. The model test first establishes that the
withdrawn model would return the wrong cached answer. The updated model must invoke the
solver, then hit on repeat. A strict rerun must ask again and leave both stores untouched.

## Reverify without earlier evidence

Start from trusted sources with no inherited workspace store. Run the digest checks in
the [offline job](guide/proof.md#optional-pinned-job) first. Use its absolute paths for
`BLOOD`, `BLOOD_STD_STORE` and `Z3`. For the example work in a standalone copy of
[interval](../examples/interval/). Keep the fresh store outside the checkout.

```sh
export BLOOD_TOOLCHAIN=local BLOOD_OFFLINE=1 BLOOD_NO_VERDICT_CACHE=1 BLOOD_STD_STORE
work=$(mktemp -d)
"$BLOOD" --db "$work/db" load --stage-only .
"$BLOOD" --db "$work/db" --json proof --review strict --solver "$Z3" \
  --target aarch64-apple-darwin app.shrink app.half > "$work/proposed.json"
```

Review the new policy independently against the previous approved scope, promises,
assumptions and tools. Exporting a policy runs no solver. A new solver digest or changed
model requires review even when the source is unchanged. After approval place the exact
reviewed bytes in `approved.json` at the workspace root, protected from candidate edits.

```sh
"$BLOOD" --db "$work/db" --json proof --strict --compare approved.json --solver "$Z3" \
  --target aarch64-apple-darwin app.shrink app.half > "$work/report.json"
```

Require exit 0, status `verified`, the intended roots and target, a current receipt and
zero answer or report hits. Exit 1 requires review of a policy difference, counterexample
or unfinished obligation. Exit 2 indicates invalid invocation or infrastructure failure.
Repeat with every affected root, dependency, target, instance and exit policy. Archive the
exact inputs, pins, report and exit status. A read-only cache can still supply old answers.
A fresh store also isolates query products.

## Respond to a suspected false proof

1. Stop relying on the affected claims and pause publication or reuse of suspect evidence.
   Preserve a private reproducer and the original artifacts. Use the
   [private security reporting process](../.github/SECURITY.md#report-a-vulnerability)
   for a possible vulnerability. Keep source, models, local paths and raw solver traffic
   out of public reports.
2. Identify the earliest affected rule, producer, tool or protocol. Compare a failing
   control against runtime behavior and an independent expectation. Distinguish false
   acceptance from a false alarm, timeout or infrastructure error. Trace callers,
   dependent interfaces, downstream reports and decisions made using the claim. Treat
   uncertain scope as affected.
3. Withdraw affected tool pins and evidence from use. Stop writers before quarantining
   store copies, including `k2-proof-answers`, `k2-proof-reports` and query products.
   Invalidate shared cache keys and dependent artifacts. An old executable may still
   accept its own records. A downgrade requires an independently qualified toolchain,
   an empty store and the same fresh checks.
4. Fix the rule or leave it unresolved. Add a regression that fails on the affected
   revision and a valid neighboring control. Apply the version decisions above, repeat
   qualification and obtain clean evidence before restoring any claim.
5. Prepare a notice for affected maintainers and downstream consumers. Include an
   incident identifier, dates, affected and corrected revisions and tool digests,
   affected targets and guarantees, exposure criteria, immediate stop-use guidance,
   quarantine and reverification commands, remaining uncertainty and a contact for
   updates. Coordinate private disclosure and authorized publication. Track follow-up
   until consumers have replaced or withdrawn their affected results.
