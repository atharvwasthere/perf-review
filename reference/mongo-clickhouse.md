# Mongo & ClickHouse — what's true, and what's true *here*

Two halves. **Part 1** is where a model's priors are wrong or the vendor changed something —
if a fact isn't here, your existing knowledge of it is fine. **Part 2** is how these stores
are actually wired in this repo, which no amount of general knowledge will tell you.

Checked 2026-09-20 against **MongoDB Manual 8.3**, **Mongoose docs v9.10.1**, **Node driver
docs v7.x**, current ClickHouse docs, and installed source.

> **Version gap.** We run Mongoose **8.23.0** and driver **6.20.0** — both behind their docs.
> Production **MongoDB and ClickHouse server versions are unknown**, so treat 8.0+/8.3+
> fields as "may not be present". For version-sensitive behaviour, **installed source beats
> published docs**.

---

# Part 1 — Where your priors are wrong

## MongoDB

**`explain` has three verbosity modes, and only two of them execute anything.** The
estimated-vs-actual split that other stores expose as two commands — Postgres `EXPLAIN` /
`EXPLAIN ANALYZE`, ClickHouse `EXPLAIN ESTIMATE` / `EXPLAIN ANALYZE` (§ClickHouse below) — is
here a choice of verbosity, plus a few fields.

| Verbosity | Runs the query? | What you get |
|---|---|---|
| `queryPlanner` (default) | **No** | Winning plan and rejected plans. **No timing of any kind** |
| `executionStats` | Winning plan, to completion | `executionTimeMillis`, `totalKeysExamined`, `totalDocsExamined`, `nReturned` |
| `allPlansExecution` | Winning plan to completion; rejected plans **partially**, during plan selection | The above plus trial stats per candidate plan |

Verbatim for the default: *"MongoDB runs the query optimizer to choose the winning plan for
the operation under evaluation"* — and stops. So a `queryPlanner` explain is free to run
against production; `executionStats` is not, it really executes the read.

**The estimate exists, but it is a field, not a mode.** Two different things are called
estimates and they are not interchangeable:

- **`executionTimeMillisEstimate`** — per **stage**, inside `executionStats`. Approximate, and
  it does not reconcile with the total.
- **`costEstimate` / `cardinalityEstimate` / `numKeysEstimate` / `numDocsEstimate`** — inside
  `winningPlan`, from the cost-based optimizer. **New in 8.3.3**, so absent on anything older.
  These are true pre-execution estimates and are the closest thing Mongo has to
  `EXPLAIN ESTIMATE`.

**Two ways the stage times mislead, both worth knowing before you attribute anything:**

1. **The total is bigger than the stages, by design.** `executionTimeMillis` includes plan
   selection, not just execution. A documented case: 177 ms total against a 13 ms `IXSCAN`.
   The gap is the optimizer, not the scan.
2. **In an aggregation, per-stage `executionTimeMillisEstimate` values are cumulative running
   totals, not per-stage increments.** Summing them double-counts. This is
   [COMPASS-6496](https://jira.mongodb.org/browse/COMPASS-6496). If you are attributing time
   across pipeline stages, take **differences between consecutive stages**, never the sum.

**`executionTimeMillis` excludes the network — and you will forget this.**
Verbatim: *"Total time in milliseconds required for query plan selection and query
execution… but does not include the network time to transmit the data back to the client."*
It covers stages 1–7 and nothing after.

**It is also not representative of steady state.** *"During steady state operations (when the
query plan is cached), or when using `cursor.hint()` with `cursor.explain()`, MongoDB
bypasses the plan selection process, resulting in a faster actual time, leading to a lower
`executionTimeMillis` value."* Check `winningPlan.isCached` before comparing two explains.

**`totalDocsExamined` counts examinations, not unique documents.** *"If a document is
examined multiple times during query execution, `totalDocsExamined` counts each examination.
That is, it is not a count of the total number of unique documents examined."* Three passes
over 1,824 documents is 5,472.

**Neither counter is an I/O measure.** `totalKeysExamined` counts index entries;
`totalDocsExamined` counts examinations. Neither says anything about disk reads or cache
misses, and neither says anything about **bytes** — document size is the missing variable and
`explain` never reports it. On a pure `IXSCAN` path each key fetches at most one document, so
`keysExamined << docsExamined` cannot happen.

**Blocking sorts spill; they no longer fail.** The limit is **100 MB**
(`internalQueryMaxBlockingSortMemoryUsageBytes`), not the 32 MB most training data remembers.
Since 6.0 `allowDiskUseByDefault` is `true`, so an oversized sort **spills to disk instead of
erroring** — the red flag is silent. Look for `usedDisk: true` in the profiler. An
index-served sort doesn't count toward the limit at all.

**Read the plan down `inputStage`.** The top-level `stage` is almost always `LIMIT`, `SORT`,
`PROJECTION` or `FETCH`; the access method sits nested below. Under the slot-based engine
(5.1+) the tree is inside `winningPlan.queryPlan`.

**MongoDB 8.0 changed explain output.** `rejectedPlans` now contains **only the `find`
portion** — aggregation stages no longer appear, because the planner doesn't use them to pick
the winner. So an empty-looking `rejectedPlans` on an aggregation is not evidence the planner
had no alternatives. `queryHash` is duplicated into **`planCacheShapeHash`** and deprecated.

**MongoDB 8.3 added cost-based-ranker fields:** `costEstimate` (abstract units, **not** a time
prediction), `cardinalityEstimate`, `score`, `peakTrackedMemBytes`.

**`works` appears only under the classic engine.** Its absence means the slot-based engine ran
the query, not that no work happened.

**ESR is a guideline with a documented alternative, not a law.** The manual gives both: **ESR**
(sort before range) when avoiding an in-memory sort matters, and **ERS** (range before sort)
*"if your range predicate is very selective"*.

**`$ne`, `$nin`, `$regex` are range operators** for index-ordering purposes, not equality.

**`$in` has a 201-element cliff, and the docs say it's unstable.** Under 201 with a `.sort()`,
elements are expanded and merged via `SORT_MERGE`. At 201+ it's ordered like a range operator
and **subsequent index fields cannot be used for sorting**. The manual warns: *"The `$in`
behavior change at 201 array elements is not guaranteed to stay the same for all MongoDB
versions."* Relevant to any bulk-`$in` rewrite — don't design a chunk size near that boundary.

**`skip()` is a correctness problem, not only a performance one.** Everyone knows *"the server
must scan from the beginning of the input results set."* Fewer carry the Behavior note: *"If
using `skip()` with `sort()`, be sure to include at least one field in your sort that contains
unique values… Sorting on fields that contain duplicate values may return an inconsistent sort
order… especially when the collection is actively receiving writes."* Total discarded reads
across a full traversal ≈ **n² / (2 × pageSize)**.

**The profiler's slow-op threshold uses `workingMillis`** — time MongoDB spends *working* —
so **lock waits and flow control don't count toward it**. A query that was slow because it
waited will not appear. The manual also warns the profiler *"can degrade MongoDB
performance"*, recommending `$queryStats` or the Atlas tools first; level 2 profiles
everything and ignores `slowms`.

## Mongoose and the Node driver

**The "3× faster / 5× less memory" figure for `lean()` is not from Mongoose.** Mongoose's own
benchmark: ~180 bytes normal vs ~55 lean — *"about 3x smaller"* — on the schema
`{ name: String }`, the best possible case. And it's a **memory** figure only: *"only affects
how much memory your Node.js process uses, not how much data is sent over the network."*

**`lean()` skips more than hydration.** Change tracking, casting, validation, getters and
setters, virtuals, `save()` — **and** schema defaults and `toJSON` transforms. All failures
are silent: an old document missing a field renders blank instead of its default; money read
through a `Decimal128` getter comes back wrong.

**`mongoose-lean-virtuals` has a catch:** inside such a virtual `this` is a POJO, so document
methods like `.get()` don't work.

**Driver command monitoring: `duration` is not on `commandStarted`.** It's on
`commandSucceeded` and `commandFailed` only, so timing needs pairing by `requestId`.
Monitoring is **off by default** — `new MongoClient(uri, { monitorCommands: true })`. Every
read passes the driver, so **this layer cannot have a blind spot** — but it doesn't know the
call site, which is why attribution needs the ORM layer too.

**Cursors are not snapshots** unless you use `readConcern: "snapshot"`, so concurrent writes
can move documents between batches. An idle cursor times out at ~10 min and the implicit
session at ~30 min. *(These figures come from the in-repo SOP and were not re-verified against
the 8.3 manual — confirm before relying on the exact numbers.)*

**Peak heap is cumulative within a process.** Measuring N workloads in one process makes
workload N's "peak" the stack of all N. Fresh process per measured run.

**A `RangeError` at a sharp reproducible row count is an argument limit, not memory.**
`Math.max(...array)` passes one argument per element — here it survived **124,419** rows and
threw at **124,420**.

## ClickHouse

**`read_rows` counts far more than the table you're querying.** *"Total number of rows read
from all tables and table functions participated in query. It includes usual subqueries,
subqueries for IN and JOIN. For distributed queries `read_rows` includes the total number of
rows read at all replicas."* That's why it catches a re-materialised subquery — and why it
isn't comparable across a topology change.

**Whether `read_bytes` is compressed or uncompressed is *not documented*.** The docs say only
*"Total number of bytes read…"* and that *"The cache volumes do not affect this value."* They
also don't say which rows index filtering excludes. **Don't convert it into a disk-I/O or
network figure**, and don't assert either reading.

**`result_bytes` is RAM, not wire** — *"RAM volume in bytes used to store a query result."*

**`query_log` writes a row at start *and* finish.** Aggregating without filtering to
`type = 'QueryFinish'` double-counts.

**Only `EXPLAIN ANALYZE` executes the query.** The other seven variants (`AST`, `SYNTAX`,
`QUERY TREE`, `PLAN`, `PIPELINE`, `ESTIMATE`, `TABLE OVERRIDE`) analyse without running it —
which is what makes `EXPLAIN ESTIMATE` safe as a preflight. It returns `database, table,
parts, rows, marks`. `EXPLAIN PLAN … indexes` shows partition pruning and primary-key usage.

---

# Part 2 — Map the codebase in front of you

Part 1 travels. Part 2 cannot: it is whatever is true about the data layer you have been
pointed at, and no amount of general MongoDB knowledge will tell you. A model that skips this
will confidently recommend `.lean()` to a codebase that already leans, propose an index for a
stage worth 0.7% of runtime, or run `executionStats` against a production primary with no way
to stop it.

**Run this once per codebase**, before Phase 2 of the protocol. Each question has a check that
answers it, and a consequence if you guess instead. Write the answers into the fill-in map at
the bottom and keep it wherever that team keeps its engineering notes — it belongs in *their*
repo, not in this skill.

Adjust the file and symbol names to the codebase's own conventions. The names below are the
shapes to look for, not literals.

---

## 1. Is hydration already skipped?

**Why:** "add `.lean()`" is the most common wrong recommendation in this area. If the shared
read layer already leans, stage 11 of the read path is conditional and there is nothing to
win — and every prior write-up that attributed time to "hydration" was measuring decode plus
lean-virtuals instead.

```bash
# the shared data-access layer, whatever it is called
rg -n '\.lean\(' --glob '*service*.js' --glob '*repository*.js'
rg -n 'mongoose-lean-virtuals|leanVirtuals'          # is virtuals:true inert?
rg -n '\.find\(|\.aggregate\(' --glob '*/modules/**' -c | head -20   # who bypasses it
```

**Looking for:** which document-returning reads carry `.lean()` and which don't; whether
aggregation paths carry it at all (they usually need not — aggregation output is already
plain); whether `virtuals: true` does anything, which needs the plugin registered on the
*model*, not the query.

**Record:** hydration unconditional / conditional / absent — and for conditional, the exact
condition. Then stop calling unseparated client-side cost "hydration".

## 2. What does pagination actually do at the shared layer?

**Why:** offset pagination makes `skip()` cost quadratic across a traversal
(≈ n² / 2·pageSize discarded reads) and, per Part 1, makes the *order* unstable without a
unique tiebreaker. Keyset pagination has neither problem. The routing table's "raise page size
→ keyset → cursor" ladder depends on which rung you are already on.

```bash
rg -n '\.skip\(|\$skip' --glob '*service*.js'
rg -n 'keyset|seek|after_id|_id:\s*\{\s*\$gt' 
```

**Looking for:** offset vs keyset; whether a keyset helper exists at the shared layer or only
inside individual callers; whether the sort carries a unique tiebreaker.

**Record:** the shape, and whether raising page size is safe. Watch for per-page enrichment
that interpolates ids into a query string — fine at 100 ids, hundreds of KB at 10,000, and it
will fail at parse time, not gracefully.

## 3. How many implementations of the same helper exist?

**Why:** fixing one does not fix the others, and a same-named method is usually a copy, not a
dependency. This decides whether a correctness finding generalises — assume it does and you
will publish a fix that covers a quarter of the problem.

```bash
rg -n 'function buildSortOption|buildSortOption\s*[:=(]'   # or whatever the helper is
rg -n '<helperName>' -l | wc -l
```

**Looking for:** definition count vs call count. Compare the bodies, not just the names.

**Record:** N definitions, which one you examined, and an explicit note that the rest are
unexamined.

## 4. Which store is the source of truth, and how does the other one get filled?

**Why:** an analytics store fed asynchronously drifts continuously, so any output diff against
it needs a same-arm control to establish a floor. And if the transformer or the table
definitions live outside the repo you are reading, you cannot verify sorting keys or
partitioning from here, which caps what you may claim about them.

```bash
rg -n 'post\(.save.|post\(.updateOne.|post\(.findOneAndUpdate.'   # sync hooks
rg -n 'sqs|kinesis|kafka|publish\(' --glob '*/models/**' --glob '*/services/**'
```

**Looking for:** the full write path, and where each hop's code lives.

**Record:** direction (one-way or bidirectional), latency characteristics, and which parts are
verifiable from this repo. If the schema is defined elsewhere, say so instead of inferring it.

## 5. Where do work counters surface, if anywhere?

**Why:** this decides whether you can get counters without building an instrument. A client
that already logs per-query statistics is a free attribution source; one that logs nothing
means Phase 2 needs a harness before it can start.

```bash
rg -n 'statistics|rows_read|read_rows|bytes_read|x-clickhouse-summary'
rg -n 'monitorCommands|commandSucceeded|commandStarted'
```

**Looking for:** whether statistics are logged, aggregated, persisted, or tagged with a query
id you can join on. Note the exact field names — `rows_read` is not `rowsRead`, and a
write-up that paraphrases the casing is a write-up nobody re-ran.

**Record:** what you can read today, and the smallest change that would make counters usable
(often: raise one logger's level, or set a query id the caller currently leaves empty).

## 6. Does the paginated read run a parallel count?

**Why:** if it does, dropping the count removes **server work, not latency**, because it runs
concurrently with the page. And on a query shape that re-materialises a subquery, the count
re-runs the same inner work and doubles the volume.

```bash
rg -n -A3 'Promise\.all' --glob '*paginate*' --glob '*service*.js' | rg -i 'count'
```

**Looking for:** a `Promise.all([page, count])` shape, and who consumes `total` / `pages`.

**Record:** whether the count is droppable at all. If live list endpoints need `total`, it is
opt-in per caller, never a removal.

## 7. What stops a runaway query? — do this before you run anything

**Why:** Phase 2 and Phase 6 execute real reads against real data. `executionStats` is not a
dry run; per Part 1 it runs the query to completion. Before you point that at production you
need to know what happens if your pinned scope turns out to be an order of magnitude larger
than you thought.

```bash
rg -n 'maxTimeMS|maxTimeMS:'                      # per-operation timeout
rg -n 'readPreference|secondaryPreferred'         # which node serves the read
rg -n 'maxPoolSize|poolSize'                      # concurrency ceiling
rg -n 'readonly|read_only|SETTINGS PROFILE'       # a restricted role to run as
```

**Looking for, in order of how much it matters:**

- **A per-operation timeout.** No `maxTimeMS` anywhere means a slow read runs until it
  finishes or the client gives up — and the client giving up does not stop the server.
- **Read preference.** If the URI pins reads to the primary, your measurement competes with
  live traffic. A secondary-preferred option, where replication lag is acceptable for a
  read-only measurement, is the single cheapest safety improvement available.
- **A connection ceiling.** The pool size is the blast radius of a parallel sweep.
- **A read-only role.** Whether you can run as something that physically cannot write.

**Record this one as an explicit inventory, including the empty entries.** Then obey it: if
there is no server-side stop, say so in the protocol rather than citing safety layers that do
not exist, pin the scope with a closed upper bound, and prefer `queryPlanner` (which does not
execute) for anything exploratory.

If the inventory comes back mostly empty, that is a finding about the platform worth raising
with whoever owns it — separately from whatever you were asked to measure. Raise it there, not
in a public write-up.

---

## The map — fill this in

| # | Question | Answer for this codebase | Consequence |
|---|---|---|---|
| 1 | Hydration already skipped? | | `.lean()` is / is not available as a candidate |
| 2 | Pagination shape at shared layer | | which rung of the round-trip ladder you start on |
| 3 | Duplicate helper implementations | | whether a fix generalises |
| 4 | Source of truth + sync path | | whether an output diff needs a same-arm control |
| 5 | Work counters available | | whether Phase 2 needs an instrument built first |
| 6 | Parallel count on paginate | | server work vs latency |
| 7 | Runaway-query controls | | what you are allowed to run, and against which node |

Two rules about this map once it exists. **Re-derive it when the data layer changes** — every
line of it is a fact about code, and code moves. And **keep it in the team's own repo**: it
names internal files and describes where a production system has no brakes, which is exactly
the document you do not publish.
