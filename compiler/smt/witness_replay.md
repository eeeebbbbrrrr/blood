# Reproducing a counterexample in the interpreter

A minimized scalar counterexample can become a regression case. The
compiler attempts a bounded run of the current checked function when
you explicitly use `--minimize`. Look for `reproduction.status` equal to
`reproduced` and a nonempty `checksum` in the JSON output. Keep the
complete report private. It includes concrete inputs and source locations.

From the workspace root, choose a failing goal from the JSON inventory.
Use the same targets, scope and compiler for both commands.

```sh
blood --json proof --solver "$Z3" --minimize "$MANIFEST/$ID" ROOT > case.json
blood --json proof --reproduce case.json ROOT
```

A refutation exits with code 1 on the first command. The second command
reads the original JSON bytes from a normalized workspace-relative path.
It accepts up to 64 KiB. It reconstructs the exact goal from today's
checked program, bypasses both proof caches and runs without a solver.
It checks the compiler identity, target, manifest, body, call route,
source operation, types, integer widths and values. Changing the source
or scope invalidates the old case. The checksum detects accidental
edits. Anyone can create a new file and compute a new checksum, so
the interpreter checks the program and outcome independently.

The reproduction command exits with 0 when it observes the expected
trap at the selected operation and call site. Exit 1 indicates a different
outcome, such as a return, an earlier precondition failure or an
interpreter budget limit. Invalid, stale or unsupported cases exit with
2. Reproducing a failure grants no proof credit. For example, checked
addition in a midpoint can overflow while a wrapping addition with
the same arguments can instead reach a failed postcondition.

## Execution limits

Only complete arguments with matching primitive source signatures
are eligible. The interpreter starts at function entry and runs the
body's preconditions. A logical model of a record, a partial input
or an arbitrary state inside an induction proof cannot start a run.
The current subset supports integer and Boolean operations, local
scalar storage and resolved direct scalar calls. The driver examines
every instruction of each selected body, including off-path branches,
before interpretation. It excludes external services, native calls,
indirect calls, host operations and guest allocations.

The driver limits expansion to 64 function instances, 8 nested calls
and 32,768 combined type, register, slot, block and instruction entries.
The VM has a 16,384-step limit and zero guest allocation, byte and copy
budgets. A resource limit or missing interpreter operation leaves the
case unconfirmed. The file cannot increase those limits, select a
command or supply executable code.
