# How to run the experiment

Operational detail behind the phases. Verified against a production Node + Express + Mongoose + MongoDB
backend. Line numbers move — recheck rather than repointing.

---

## What the harness must do

The harness is **found or built per investigation**. Grep `tools/` first; if an instrument
exists, extend its entry point rather than starting over — a second instrument is a second
thing that can be silently blind. Whatever you use has to satisfy the following.

**Attribution** wraps `mongoose.Query.prototype.exec`, `Aggregate.prototype.exec` and cursor
`next()`, takes the workload's scope values as env vars, and instruments whatever they call.

Why the Mongoose layer and not the shared service: code here reaches Mongo two ways —
through `databaseService`, and through raw `Model.find(…)` / `Model.aggregate(…)`. Everything
funnels through `Query.exec` / `Aggregate.exec` / `Aggregate.cursor`; nothing funnels through
`databaseService`. An instrument at the service layer is blind to whatever bypasses it.

It must: attribute to the **caller's** frame (skip `database_service`, `base_service`,
`mongoService` frames); stub side effects **before any module is required** and assert the
stub took effect; and report its own overhead — expect **3–13%**, which dilutes percentage
shares without moving absolutes.

**Snapshot / compare** runs each arm in its own OS process, discards the first run, takes the
median of `REPEATS` (default 3), and names every output by `git rev-parse HEAD` **plus a
content digest of the files the process actually loaded** — a SHA cannot tell apart two arms
that differ only in uncommitted files.

**Parity and probes** are workload-agnostic in shape: a comparator that diffs values (not
bytes) positionally and as a multiset; a tie-rate probe that pages a service with a given sort
and counts duplicates over a fixed prefix; and a **mutation test** that plants one known
difference per mutant and confirms each is reported, plus an identity check.

---

## Instrument correctness — three things that silently zero a measurement

**Cursor iteration, mongoose 8.23.0.** Verified in installed source, not assumed:
1. `aggregationCursor.js` defines `Symbol.asyncIterator` **twice** — the first (~`:160`)
   throws, the second (~`:362`) overwrites it and is what runs.
2. That iterator returns **the cursor itself**, so `for await` calls `next()`.
3. `next()` resolves to `{value, done}` — **always truthy**. Testing `if (doc)` for
   exhaustion never fires and discards the whole measurement. This was a real bug here.

Do not wrap both `next()` and `Symbol.asyncIterator` — `Aggregate`'s iterator calls
`.cursor()` internally, so you would double-count.

**Union, not sum.** Reads that overlap — `Promise.all`, concurrent cursors — cannot have
their durations added. Total database time is the **union of intervals**; per-call-site time
stays a **sum**, which is correct for attribution. Negative unaccounted time means one number
was used for both, and it means the split is void.

**Validate by reconciling counts, then explain percentages.** Two instruments on one workload
agreed on absolute cursor time (11,804ms vs 12,080ms) with **row counts matching exactly**;
the 175-row gap was a cursor one of them could not see, and 5,472+175 reconciled to the
other's total. The percentage disagreement (93.8% vs ~86%) was the **denominator** —
instrumentation overhead diluting the share.

---

## Pairing and stopping

A **pair** is one baseline run and one candidate run, adjacent in time, order randomised.
Adjacency is the whole mechanism: production load, cache state and link throughput appear in
both terms and largely cancel.

- **Minimum 3 pairs.** More if the interval has not separated from the noise floor.
- **Every fourth pair is a same-arm control** — A against A. The noise floor is not a
  constant; it is a property of the workload, the machine and the link at that moment, so it
  is tracked *during* the run rather than quoted.
- **Fresh OS process per run**, first discarded (module load + JIT warmup).
- **Both worktrees materialised and warm** before the first pair — no checkout between runs.

Stopping: counters are near-deterministic and typically settle within two pairs. Wall clock
often does not settle at all over a VPN. **When counters are conclusive and timing is not,
that is a complete result** — report the counters and decline the ratio.

---

## Harness traps that cost real time here

| Trap | What happens | Guard |
|---|---|---|
| **Stub registered late** | ~30 modules capture their providers at module scope, so a stub after the first `require()` is a silent no-op and the run hits the real service | Register before anything is required; assert the container returns your object **and** the effect landed locally. Zero stub calls where non-zero expected = **void** |
| **Timing process startup** | Bootstrap alone is ~2s and >100MB | Baseline after bootstrap, report a delta |
| **Memory inside the baseline band** | The bootstrap heap band is **193–215 MB**; a result inside it is *unmeasurable*, not *unchanged* | Say "unchanged" only when there was a mechanism for change |
| **Sequential arms** | All-of-A then all-of-B leaves ~20 min between a workload's two measurements, putting cache drift on one arm | Interleave per repeat; a checkout is sub-second |
| **Hand-labelled folders** | *"the likeliest way to produce a confident wrong answer"* | Have the harness read `git rev-parse HEAD` and name outputs by SHA |
| **VPN drop mid-run** | A tool-level timeout killed one sweep | Detach; make the runner resumable by skipping units that already have an OK metric |
| **Shell word-splitting** | A repo scan returned all zeros because zsh does not split an unquoted variable into filenames | Pipe through `xargs`. A scan reporting zero is suspicious until you have seen it report non-zero |
| **Real customer data on disk** | Produced output contains real rows | Keep it outside the repo — a working tree is one `git add -A` away |
| **Fabricated user id** | Access checks throw FORBIDDEN, **which reads exactly like a regression** | Use a real member of the org |

---

## Correctness: the parity protocol

1. **Mutation test first.** Plant one known difference per mutant and confirm each is
   reported, plus an identity check (a thing compared with itself reports zero). *A mutant
   can fail to **apply** rather than fail to be detected — then the test proves nothing and
   looks green.*
2. **Compare semantics, not bytes**, wherever the format has non-deterministic encoding —
   timestamps, compression, key order, float formatting.
3. **Compare as a multiset** where the source order is not guaranteed. Multiset equality with
   positional inequality means rows moved; multiset inequality means rows were lost or gained.
4. **Same-arm control on a mutating store** gives the diff floor.
5. **Know what the comparator ignores.** Whatever dimension you do not compare is where a
   regression hides.
6. **Declare intended differences before the run.** Undeclared differences are findings.

**Triage before calling anything a regression** — this changed the verdict three times out of
five on the one real exercise:

1. Is the input identical? Same scope, same parameters.
2. Is the source line actually different between arms? `git show <sha>:<file>`.
3. Is it the comparator? Reproduce by hand.
4. Is the data moving underneath you? **Run the same arm twice and diff those.**
5. Only then call it a regression, naming write site and read site with `file:line`.

**Verdicts that get misread:** `NO DATA` is a **coverage gap, not a pass** — two empty
outputs agree perfectly. `FIXED (before fails)` is **half a result** — no old output to diff.
`VOID (drift)` is neither pass nor failure.

---

## Prior results — check before proposing

One line each. Full detail lives in the team's perf ledger and SOP, where kept. Ratio convention: **before ÷ after, >1 = faster.**

### Rejected — do not re-propose without the stated new evidence

| Candidate | Measured | Why rejected |
|---|---|---|
| Compound index on a 7.1M-doc collection | 85.2 MB, 21.7s build. Docs examined 1.23×→1.00×, scan+sort 0.22s→0.07s, **end-to-end: none**. Without the paired sort change it made the isolated query **slower**, 370→587ms | Scan+sort was **0.7% of runtime**. Every counter `explain` reports improved and the request did not move. Revisit only if a measurement shows that stage is a materially larger share. Write amplification was **never quantified** |
| Drop the `_id` sort tiebreaker so an index serves the sort | Not shipped | **False choice** — `{createdAt:1,_id:1}` serves the sort *with* the tiebreaker. Also 33.15% of the collection (2,365,994 docs) ties on `createdAt` |
| Publishing 7.21× for a join rewrite | Ledger: **"not reproduced"**; measured 1.68× @3,704 rows, 2.15× @16,668 | Measured at a scale the reproduction never reached, and ~half of it was a projection, not the rewrite. **Do not publish 7.21×** |
| Reading 0.90× as a regression | 4,911→5,442ms = 1.11× deviation against a 1.6× floor | Inside the noise floor. Not a finding in either direction |

### Measured and kept

| Change | Result | The caveat that travels with it |
|---|---|---|
| Move `$skip`/`$limit` ahead of the joins | **7.9× server-side**; join input 35,382 → ~330/page | `totalKeysExamined` and `totalDocsExamined` **identical on both arms at every page** — that identity is the proof. Needs a `$sort`, and a `$group` keyed on `_id` to collapse the `$unwind` |
| Push a display-level guard into the query | `nReturned` 216,372→2,307, `docsExamined` **unchanged**, `execMs` 292→433 (**+48%**) | The server got slower and the request much faster — 214,065 documents stopped crossing the wire. The end-to-end ratio is VPN-contaminated; the counters are the claim |
| Raise page size on a round-trip-bound loop | **484→56** round trips (8.6×) | Counts are *derivable* (`ceil(n/pageSize)`), which is why they are trustworthy. **No ratio quoted** — latency-dominated over VPN. Safe because the loop is keyset-paginated with a unique tiebreaker |
| Projection on four loops | 190→14 MB wire; heap 575→411 MB (−28%) on one, **unchanged** on another | Round trips did **not** move — on a cursor stream a projection changes bytes per batch, not batch count. The unchanged heap is reported as unchanged, not as a win |
| Projection nobody had a theory about | **23.2s → 8.9s** — a pass shipping 753-byte documents to read nine fields | ~**Half** the total win of that investigation. `explain` would never have found it; the cost was entirely transfer and decode |
| Replace repeated joins with bulk reads | ~473,415 lookups → 4 reads | `$lookup` **de-duplicates** and **its output order is unspecified**. Getting that wrong caused 33 wrong and 38 reordered cells in 3,000 |
| Kill an N+1 from a cache-miss guard | up to 9,464 queries → 1 | `map.has(undefined)` is always false, so one row missing an id made every remaining row query. The same path also threw a 500 in production |

### Measurement failures — the expensive ones

| Failure | Cost |
|---|---|
| Instrument wrapped the shared service, blind to raw-mongoose reads | Hid **72%** of one workload's runtime, reported "not a query problem" — the inverse of the truth — and **stood for two weeks** |
| Attribution sums reconciled while the instrument was still blind | The sum check is **necessary, not sufficient**. ORM-vs-driver count is the one that catches it |
| Profiled the line someone pointed at | "72% is one cursor" — it was **three**, over the same 1,824 documents. Fixing the pointed-at one addresses 21%, not 72% |
| Explained an anomaly confidently | Blamed BigInt overhead; the call count refuted it (50,190, not millions). It was a settling VPN link. *"The cause I gave you was a guess stated as fact"* |
| Five conclusions from reading code in one session | All falsified by measurement. Code reading generates hypotheses, not findings |

### Noise, measured

| Conditions | Floor |
|---|---|
| Cold, single runs, same commit and input | **1.6×** (17,316ms vs 27,978ms) |
| Warm, interleaved, larger scope | 1.03–1.09× |
| Warm, interleaved, smaller scope | 1.05–1.23× |
| Memory, same-arm | reproducible to 0.1 MB |
| Same change on two different days over VPN | **12.45× and ~75×** — the ratio tracked link speed |
| Same-arm **diff** floor on a mutating store | **63** cell differences, against 56 attributed to a real change |

### Correctness found while measuring

| Finding | Detail |
|---|---|
| Sort with no unique tiebreaker on a live list endpoint | **534 duplicates per 2,000 rows** at pageSize 100, 0 on the default-sort control. Worsens as the page shrinks; that endpoint caps `limit` at 50. Found *while verifying a page-size change was safe* |
| A tie-rate measurement outlived its explanation | 33.15% ties is measured; *"insertMany stamps one createdAt per batch"* is **inferred** — millisecond collisions would look identical |
| A comparator reading its own output back | Both arms agreed; **both files were unusable** in the consuming application. Arm-vs-arm agreement is not evidence a feature works |
| A clean value diff against a visual complaint | Styling regression invisible to a value comparator. Two people checked for merged cells first, because the description sounded like merging |

---

## Open gaps, ranked by value-per-hour

| # | Experiment | Why it matters | Cost |
|---|---|---|---|
| 1 | Split server / wire / decode on one pipeline | **Every "database time" figure bundles all three.** Nobody has split them, so the choice between "reduce bytes", "reduce round trips" and "reduce server work" is currently made by inference | hours |
| 2 | Grep the repeated-full-pass pattern across the codebase | Three instances known; flagged as *"at least as common"* as skip-pagination, never run | ~1h |
| 3 | Tie-rate the three unchecked `buildSortOption` copies | Live correctness on list endpoints. Only one of four was fixed | hours |
| 4 | `db.version()` / `SELECT version()` | Both server versions unknown — prerequisite for trusting any explain-based claim | minutes |
| 5 | Provision a writable experiment target | Unblocks **all** of Mode B. A decision, not an experiment | project |
