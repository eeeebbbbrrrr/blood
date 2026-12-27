# Reusing proof results

An ordinary proof run can reuse checked solver answers and completed reports in its local database. Strict runs always check fresh evidence. Replay, minimization and reproduction also bypass the answer and report caches.

| Option | Reads | Writes |
| --- | --- | --- |
| Default | Matching records | New settled rows and completed reports |
| `--cache off` | None | None |
| `--cache read` | Matching records | None |
| `--cache refresh` | None | Replace the corresponding cache with the newly established rows |
| Global `--frozen` | Matching records | None |

These options control proof results only. To keep the whole workspace frozen, use the global flag. A refresh of a frozen database is rejected. A global cache bypass such as `BLOOD_NO_VERDICT_CACHE=1` takes priority over a local mode. A list-only refresh affects reports only. Refresh never walks the workspace or removes unrelated data.

## Inspect a run

```sh
blood --json proof --cache refresh app.half
blood --json proof --cache read app.half
blood --json proof --cache off app.half
blood --json proof --strict app.half
```

Run these in [the interval example](../../examples/interval/README.md) with Z3 on the path. The report contains `metrics.cache_status`, `metrics.answer_hits` and the count of solver `batches`. A miss for the full report can still reuse individual answers after a line move. Diagnostics then use the current source.

| Status | Meaning |
| --- | --- |
| `report-hit` | The current inventory, solver identity and report agree. |
| `cold`, `different-key` | There is no report file or it lacks this selection. |
| `unreadable`, `invalid-envelope`, `duplicate-key`, `invalid-report` | The record was rejected. Recompute it. |
| `no-tool-identity` | A required solver identity could not be pinned. |
| `off`, `disabled`, `refresh`, `strict-fresh` | This invocation does not reuse stored answers. |

## Publication

Keys include semantic inputs, compiler, target and solver policy. The executable identity is checked again after solving. A writer takes a nonblocking exclusive lock on the companion file, merges against the current generation and replaces the destination atomically. A busy lock or write failure can lose a cache opportunity. Verification still uses the results computed in that process. Readers validate the envelope and the ordered question identities, and reject duplicated batch keys. Unknowns and timeouts cannot become settled answers. The driver checks the current query selection before returning a report.

The cache is local to the selected database. Treat its directory and solver as trusted compiler inputs. Keep a separate database for independent trust domains.
