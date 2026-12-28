# Reusing proof results

An ordinary proof run can reuse checked solver answers and completed reports in its local database. Strict runs always check fresh evidence. Replay, minimization and reproduction also bypass the answer and report caches.

| Option | Reads | Writes |
| --- | --- | --- |
| Default | Matching records | New settled rows and completed reports |
| `--cache off` | None | None |
| `--cache read` | Matching records | None |
| `--cache refresh` | None | Replace the corresponding cache with the newly established rows |
| Global `--frozen` or `--read-only-store` | Matching records | None |

These options control proof results only. Use `--read-only-store` to prevent workspace store updates. Neither global flag allows a proof cache refresh. A global cache bypass such as `BLOOD_NO_VERDICT_CACHE=1` takes priority over a local mode. A list-only refresh affects reports only. Refresh never walks the workspace or removes unrelated data.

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
| `unreadable`, `invalid-envelope`, `duplicate-key`, `invalid-report`, `invalid-receipt` | The record was rejected. Recompute it. |
| `no-tool-identity` | A required solver identity could not be pinned. |
| `off`, `disabled`, `refresh`, `strict-fresh` | This invocation does not reuse stored answers. |

## Dependency checks

For eligible settled advisory reports with direct calls, the driver records each audited goal observation, its implementation and its imports, and a final report root. It validates that root through a read-only evaluation of the current query graph. The selection also binds verdicts, diagnostics and discharge decisions. Only timing and other run metrics are excluded. A missing or invalid required receipt prevents reuse. The `metrics.query_receipt` flag records whether that check succeeded on this run.

List-only reports and reports outside this subset use the live manifest, implementation and key checks. No receipt can grant a strict result. A run that cannot replay a receipt can still answer from validated individual observations or solve the goals again.

## Publication

Keys include semantic inputs, compiler, target and solver policy. The executable identity, workspace contents, exit policy and selected query revision are checked after solving and before publishing either answers or reports. A writer takes a nonblocking exclusive lock on the companion file, merges against the current generation and replaces the destination atomically. A busy lock or write failure can lose a cache opportunity. Verification still uses the results computed in that process. Readers validate the envelope and the ordered question identities, and reject duplicated batch keys. Unknowns and timeouts cannot become settled answers. The driver checks the current query selection before returning a report.

The cache is local to the selected database. Treat its directory and solver as trusted compiler inputs. Keep a separate database for independent trust domains.

Each of `k2-proof-answers` and `k2-proof-reports` holds at most 16 MiB of packed rows and a 40-byte envelope. The newest settled entries take precedence when merging older rows would exceed that size. A single oversized report leaves the previous generation intact. With the database idle, remove either or both of those files to reclaim space independently of normal compiler products. Leave the companion lock files in place. Deleting only reports can still permit reuse of individual answers.
