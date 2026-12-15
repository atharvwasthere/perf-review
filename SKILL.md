---
name: perf-review
description: "Measure a backend performance change before merging it. Use when the user says 'why is this slow', 'why is this function slow', 'is Mongo the bottleneck', 'should we add an index', 'would this compound index help', 'should we change this pagination', 'is this optimization worth doing', 'did this change actually help', or passes an endpoint/service method/job for measurement. Runs baseline, attribution, ceiling, paired A/B over git worktrees, correctness parity, and a verdict that separates 'no difference' from 'inconclusive'. Works on any read path — API, service method, background job, export, dashboard query."
---

# perf-review

Turn "I think this is slow" into a number you can defend, or a documented refusal to claim
one. Baseline → attribute → ceiling → paired A/B over worktrees → parity → verdict.

**The default answer is not "the database."** Measured on this codebase the bottleneck has
been cursor transport, three redundant passes over one document set, round-trip latency, a
`Math.max` spread, and a cache-miss guard. Once the database got *slower* (`explain`
292→433ms) while the request got 12× faster.

## Instruments — what each must do

The harness is **found or built per investigation**, not fixed. Before writing one, grep
`tools/` for an existing instrument and extend it (pattern-scout rule); a second instrument is a
second thing that can be silently blind. Whatever you use must meet these:

| Instrument | Must | Must not |
|---|---|---|
| **Attribution** | Wrap the **Mongoose layer** (`Query.prototype.exec`, `Aggregate.prototype.exec`, cursor `next()`) so raw `Model.find/aggregate` and `databaseService` are both seen. Attribute to the **caller's** source line. Report calls, rows and ms per site. Take the workload's scope values as env vars | Wrap only the service layer — most codebases reach Mongo both ways |
| **Snapshot / compare** | Fresh OS process per run, first discarded, median of N. Name outputs by `git rev-parse HEAD` **and** a content digest of loaded files | Hand-labelled folders |
| **Parity** | Compare **values**, not bytes; positional and multiset; a mutation test that plants a known difference and an identity check | Compare only the dimensions that are easy — what it ignores is where the regression hides |
| **Ledger** | Append-only rows: workload, refs, method, measured floor, counter deltas, verdict — **including rejections and nulls** | Record only wins |

Defaults: `repeats=3`, ledger at `docs/PERF_LEDGER.md` unless the team keeps it elsewhere.

### What this method cannot do

Say these out loud rather than letting a reader assume otherwise.

- **There is no field data here.** Teams with RUM validate a lab metric against real p75s and
  then trust it. This method has only the lab half: the counters are portable, but nothing
  confirms they match what users feel. That is why Phase 8 makes you name the counter that
  tracked *the wall clock on this workload* — it is the weakest available substitute for a
  field check, and it is per-workload, not general.
- **CPU instruction counting is not the default instrument.** It is deterministic and
  excellent where the cost is client CPU. Every win measured through this method so far was
  I/O or transport — a page size, a filter pushed into the query, join ordering — and an
  instruction count would have moved on none of them. Reach for it only after attribution
  puts the dominant cost at stages 10–12.
- **`explain` stops at stage 7.** No verbosity mode reaches transport, deserialisation or
  hydration. See `reference/mongo-clickhouse.md` §MongoDB for which mode returns what, and
  for the two ways its stage timings mislead.

## References

- `reference/experiment.md` — how to run it: instrument requirements and the three ways an
  instrument silently zeroes a measurement, pairing and stopping rules, harness traps, the
  parity protocol, and **prior results** (kept and rejected) to check before proposing.
- `reference/mongo-clickhouse.md` — where a model's priors about MongoDB / Mongoose / the Node
  driver / ClickHouse are wrong (Part 1), and a seven-question procedure for mapping how those
  stores are wired in the codebase you have been pointed at (Part 2). **Run Part 2 once per
  codebase, before Phase 2** — and always before recommending `.lean()`, an index, or a
  pagination change. Q7 establishes what stops a runaway query; do it before you execute one.

## Prerequisites

- **Network path to the stores.** If they sit on a private network, a dropped link mid-run
  voids the run rather than slowing it — and every wall-clock ratio taken across that link
  carries its throughput. Confirm it is up before starting and after finishing.
- **Env params for the entry point** — the workload's own scope values (`ORG_ID`,
  `PROJECT_ID`, `USER_ID`, date ranges). Phase 1 finds these; you do not invent them.
- **Two git refs or worktrees** for Mode A comparison.
- **A writable DB target** — only for Mode B (schema/index). Teams frequently do not have
  one; where that is so, Mode B ends at a proposal, and that is a correct answer rather than a
  failure. Establish which it is before promising a measurement.

## Parameters

| Parameter | Default | Description |
|---|---|---|
| (first arg) | required | The unit: endpoint, service method, job, or report type |
| `mode` | `ask` | `A` non-schema (query shape, batching, pagination, projection, app logic). `B` index/schema — needs a writable target |
| `repeats` | `3` | Pairs per arm. Median, first discarded |
| `skip-correctness` | `false` | Skip parity. Only legal when the change cannot alter output |
| `skip-record` | `false` | Skip writing the ledger row |

## Invocation

```
/perf-review GET /organisations/:id/inventories
/perf-review InventoryService.getInventories mode=A
/perf-review report-type-21 repeats=5
/perf-review ConsumptionExtractGenerator skip-correctness=true
```

## Architecture

```
ORCHESTRATOR
|
+-- Phase 0: SCOPE & PRIOR ART
|   Name the unit precisely. A subsystem is not a unit.
|   Can the workload be RUN at real volume? If not -> STOP-RUN, hypotheses only.
|   What SHARE of the work does this unit carry? No answer -> STOP-SHARE.
|   Check the ledger: has this been measured or REJECTED already?
|
+-- Phase 1: FIND THE ENTRY POINT + ITS PARAMS
|   Read the code to find what scope values it needs. Do not guess.
|   Pin them to concrete values with a closed upper bound. Record them.
|   Size by PRODUCED OUTPUT, not collection counts (overstates up to 26x).
|
+-- Phase 2: BASELINE + ATTRIBUTION  <- GATE
|   ONE run through the attribution instrument. Get the per-call-site table.
|   GATE: call-site times must SUM to reported db time.
|   GATE: ORM-layer op count must EQUAL driver-layer op count.
|   Either fails -> STOP-ATTR. No split, no recommendation, no percentages.
|
+-- Phase 3: CEILING  <- USER GATE
|   Dominant stage share = max achievable gain (Amdahl).
|   Present: attribution table, dominant site, ceiling, proposed direction.
|   STOP — ask "worth doing?" — do NOT continue until they answer.
|   Ceiling below the noise floor -> say so and stop. This is the best output.
|
+-- Phase 4: MODE & CANDIDATE
|   Classify the dominant cost -> pick the change (routing table below).
|   Mode A -> proceed. Mode B -> emit proposal + STOP-MODEB.
|   Index proposed? -> the 5 prerequisites must ALL be answered first.
|
+-- Phase 5: ARMS
|   Two git worktrees, both materialised and warm. No checkout between runs.
|   GATE: content digest of loaded files must DIFFER between arms.
|   Identical -> STOP-SWAP. That is a failed swap, not a null result.
|
+-- Phase 6: MEASURE
|   Interleaved A/B per repeat, order randomised, fresh process per run,
|     first discarded. NEVER all-of-A then all-of-B.
|   Every 4th pair: SAME-ARM CONTROL (A vs A) -> the noise floor.
|   Collect counters (portable) and wall clock (lab-only) separately.
|
+-- Phase 7: CORRECTNESS  <- (unless skip-correctness=true)
|   Run the mutation test FIRST. A comparator never shown to fail is not evidence.
|   Diff outputs by value. Mutating store -> same-arm control gives the diff floor.
|
+-- Phase 8: VERDICT
|   Four values, never blended: improvement / regression /
|     no meaningful difference / INCONCLUSIVE (state the detectable effect).
|   Counters conclusive + timing not -> say exactly that. It is a full result.
|   NAME THE TRACKING COUNTER: which counter moved WITH the wall clock here.
|     None did -> you have no portable proxy. Say so; do not ratchet one.
|
+-- Phase 9: RECORD + DEFEND  <- (unless skip-record=true)
|   Append the ledger row. Rejections and nulls are the most valuable rows.
|   Ratchet the tracking counter into a test, so the win cannot decay unseen.
```

### Phase Execution Order — STRICT SEQUENTIAL

**Execute 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 in order. Do not skip or reorder.**
Announce each as `Phase {N}: {Name}`. Do not invent reasons to skip — check the literal
invocation parameters only.

### Routing — classify the dominant cost, then pick the change

| Dominant | Stages | Candidate change | Watch |
|---|---|---|---|
| Round trips | 8 | Raise page size → keyset → cursor | Correctness gate first. Report the **count**, never a VPN-timed ratio |
| Payload | 9–10 | Projection | Measure **bytes**. Round trips will **not** move on a cursor stream |
| Server execution | 2–5 | Rewrite shape; move `$skip`/`$limit` ahead of joins; index **last** | Needs a `$sort`; confirm a later `$group` collapses an earlier `$unwind` |
| Client per-doc | 10–11 | Usually nothing | Establish whether the shared read layer **already leans** before proposing it — `reference/mongo-clickhouse.md` Part 2 Q1 |
| Loop body | 12 | Remove repeated full passes; kill N+1 | Look at what a cache guard does when the key is **absent** |
| Post-loop emit | — | Time it directly | An A/B on *how* it emits usually cancels on both arms |
| Analytics store | — | Page size; drop parallel count | Flat `rows_read` across offsets = re-materialised subquery |
| Nothing dominates | — | — | Wrong unit. Go up a level or split the workload |

### The read path — what `explain` can and cannot see

```
 1 parse + plan select      cached plan, or trial run of candidates
 2 IXSCAN                   index keys examined      -> totalKeysExamined
 3 FETCH                    documents examined [a]   -> totalDocsExamined
 4 residual filter                                   -> nReturned
 5 SORT / GROUP             blocking: needs everything before emitting anything
 6 SKIP / LIMIT
 7 PROJECTION
   └───── explain.executionTimeMillis covers 1-7 and STOPS ─────┘
 8 cursor batching          round trips -> driver commandStarted/Succeeded
 9 wire transfer            bytes
10 BSON deserialize         client CPU
11 hydration / virtuals     client CPU [b]
12 your loop body           client CPU
   └── then whatever this workload emits: file, response, queue write ──┘
```

**[a]** `totalDocsExamined` is **not disk reads**. It counts *examinations*, and counts the
same document again each time. Nothing about cache vs disk, nothing about bytes.
**[b]** Hydration may already be skipped. Where a shared read layer leans by default this
stage is conditional and there is nothing here to win — Part 2 Q1 settles it. Until someone
separates it, call unseparated client-side cost *client-side per-document processing*, never
"hydration".

**Stages 9–11 are one number in every instrument we have.** Nobody has split them. Do not
attribute time to any one individually.

### Context budget

| Phase | Risk | Mitigation |
|---|---|---|
| Phase 1 | Reading the whole module | Grep for the entry point's params; read that function only |
| Phase 2 | Attribution output is long | Keep the call-site table, drop per-run noise |
| Phase 6 | Many runs, verbose logs | Capture to a log file, read the summary. On a **failing** run capture full output — never `cmd \| grep \| head`, `head` closes the pipe and truncates the error |
| Phase 7 | Full diff dumps | Report counts + first N differing keys, not every cell |

---

## Mandatory Checklist — before Phase 8

- [ ] **Unit named precisely** — an endpoint/method/job, not a subsystem
- [ ] **Prior art checked** — ledger consulted; not re-proposing a recorded rejection
- [ ] **Params found in code and pinned** — concrete values, closed upper bound, recorded
- [ ] **Sized by produced output**, not by collection counts
- [ ] **Attribution sums** — call-site times equal reported database time
- [ ] **ORM count == driver count** — the check that catches a blind instrument
- [ ] **Ceiling stated before any work was proposed**
- [ ] **User gate passed at Phase 3**
- [ ] **Mode declared** — A, or B with the proposal-only outcome stated
- [ ] **Index prerequisites answered** (if an index was proposed) — all five
- [ ] **Digests differ between arms** — the change actually ran
- [ ] **Interleaved, randomised, fresh process, first discarded**
- [ ] **Same-arm control run** — noise floor measured for *this* workload, not quoted
- [ ] **Counters reported separately from wall clock**
- [ ] **Mutation test run before trusting a clean parity result**
- [ ] **Verdict is one of the four**, with "no difference" ≠ "inconclusive"
- [ ] **Tracking counter named** — which counter moved with the wall clock, or a statement that none did
- [ ] **Ledger row written**, including if the result was null or negative
- [ ] **Ratchet added** on the tracking counter — or skipped, with the reason recorded
- [ ] **CLAIMED / NOT CLAIMED lines present**

---

## Workflow

### Phase 0: Scope & Prior Art

Name the unit. "The export is slow" can be dozens of generators; "inventory is slow" can be a
list endpoint, an export and a dashboard query at once. Ask which.

**Can the workload be run at real volume?** If not → **STOP-RUN**.

**What share of the work does this unit carry?** Requests per day, rows exported per week,
share of the job queue — whatever the team already counts. A unit nobody runs cannot repay
the measurement, however slow it is. If no one can answer, that is **STOP-SHARE**: say the
share is unknown and let the asker decide, rather than spending the budget to find out the
largest instance has two rows. (That has happened here.)

**Check the ledger and `reference/experiment.md` §prior results.** Several obvious
candidates were already measured and rejected here. Re-proposing one is the most expensive
thing you can do.

### Phase 1: Find the Entry Point + Its Params

Read the code to find what scope values the entry point takes. **Do not guess them** — some
paths need more than an org id, some need a date range, some need explicit project ids.

Pin them to concrete values with a **closed upper bound** so the workload is frozen. Record
them; both arms use the identical set.

**Size by produced output** — rows emitted, response size — not by collection counts. Scoping
to what the user can access means org-level counts overstate by up to **26×**. A 500-row
workload measures noise.

Traps: some collections carry no `org_id` and must be reached via `project_id`; a wide-open
date range is worse than none; the user must be a real member of the org or access checks
throw FORBIDDEN, **which reads exactly like a regression**.

### Phase 2: Baseline + Attribution — GATE

One run through the attribution instrument. It must wrap `Query.exec` / `Aggregate.exec` /
`Aggregate.cursor` — the Mongoose layer, **not** the shared service wrapper, because code commonly
reaches Mongo both ways — through the shared service and through raw `Model.find/aggregate`.
See `reference/experiment.md` for what that instrument has to get right.

Produce: total, database time, application residual, and the **per-call-site table** with
calls and rows per site.

**Two gates, both must pass:**
1. Call-site times **sum** to reported database time.
2. ORM-layer operation count **equals** driver-layer operation count.

Either fails → **STOP-ATTR**. Gate 1 alone is not enough: on one workload the sums reconciled
and the instrument was still blind to 72% of the runtime, because the sum was over an
incomplete set of layers.

Database time is the **union of intervals**; per-site time is a **sum**. Negative unaccounted
time means one number was used for both.

### Phase 3: Ceiling — USER GATE

Dominant stage's share of total = maximum achievable gain.

Present: the attribution table, the dominant call site with its share, the ceiling, and the
direction you would take. Then ask **"Worth doing?"** and **STOP.**

**If the ceiling is below the measured noise floor, or under ~1.2×, say so and stop.** That
is the highest-value output this skill produces — one ceiling reading killed three proposed
optimisations here before any was written.

### Phase 4: Mode & Candidate

Classify the dominant cost using the routing table, and pick the change.

**Mode A** — query shape, aggregation structure, joins → bulk reads, batching, pagination,
page size, projections, caching, application logic. Testable on read-only production.

**Mode B** — new index, compound index, partial index, index removal, schema change, physical
config. **Needs a writable target, which does not exist.** Emit the proposal with its
prerequisites and **STOP-MODEB**.

**If an index is the candidate, all five must be answered before it is proposed:**
1. What share of total runtime is the stage the index would touch?
2. What indexes already exist on this collection?
3. What is the complete query shape — filters, sort, range, projection, pagination?
4. Who else reads and writes this collection?
5. Would a query rewrite remove more work than the index?

Any unanswered → **STOP-INDEX**.

### Phase 5: Arms

Two git worktrees, both materialised and warm, so no checkout happens between runs.

**GATE: take a content digest of every file the process loads and assert the digests differ
between arms.** A git SHA cannot distinguish two arms differing only in uncommitted files —
which is the normal shape of a working-tree A/B. Identical → **STOP-SWAP**.

Stub every write path and **assert the stubs took effect**. Where modules capture their
providers at module scope — common, and worth checking — a stub registered after the first
`require()` is a silent no-op and the run hits the real service. Zero stub calls where non-zero is expected = **void, not
passing**.

### Phase 6: Measure

- **Interleave A/B per repeat**, order randomised per pair.
- **Fresh process per run**, first discarded.
- **Never all-of-A then all-of-B** — that puts cache drift entirely on one arm.
- **Every fourth pair is a same-arm control** (A against A). This gives the noise floor for
  *this* workload under *these* conditions. **Measure it; do not quote one from the
  reference.**
- Exclude process startup — bootstrap alone costs ~2s and >100MB. Report memory as a delta,
  and know the baseline band: a result inside it is *unmeasurable*, not *unchanged*.

Collect two sets, separately:

| Portable — travels to production | Lab-only — does not |
|---|---|
| round trips per command name | wall clock |
| docs examined, keys examined, rows returned | ratios |
| `rows_read` / `bytes_read` | peak heap across hardware |
| wire bytes, mean document size, output counts | |

Everything here crosses a VPN. One change measured **12.45× one day and ~75× another** —
the ratio tracked link speed.

### Phase 7: Correctness

**Skip only if `skip-correctness=true` and the change provably cannot alter output.**

1. **Mutation test first.** Plant a known difference and confirm the comparator reports it,
   plus an identity check. A comparator never shown to fail is not evidence. *A mutant can
   also fail to apply rather than fail to be detected — then the test proves nothing and
   looks green.*
2. **Compare semantics, not bytes**, wherever the format has non-deterministic encoding.
3. **Compare as a multiset** where source order is not guaranteed.
4. **On a mutating store, run a same-arm control for the diff floor.** A change cannot be
   responsible for fewer differences than the noise produces.
5. **Know what your comparator ignores** — that is where a regression hides.
6. Declare intended differences **before** the run. Undeclared differences are findings.

### Phase 8: Verdict

| Verdict | When |
|---|---|
| Meaningful improvement | effect outside the noise floor and the equivalence band |
| Meaningful regression | as above, other direction |
| **No meaningful difference** | effect inside the equivalence band — **a finding** |
| **INCONCLUSIVE** | did not resolve. State the smallest effect this run could detect. **Not** a finding; the point estimate is not a result |

Counters converge in ~2 pairs; timing often does not. **When counters are conclusive and
timing is not, say exactly that** — it is a complete result.

**Name the counter that tracked the change.** Before anything gets ratcheted in Phase 9, say
which counter moved in the same direction as the wall clock on *this* workload. Do not assume
it — the arms are already measured, so read it off.

This is not a formality. On a depth-filter change measured here, `keysExamined` and
`docsExamined` were **identical across both arms** (216,372 either way) while the request got
12× faster; the only counter that moved was `nReturned` (216,372 → 2,307). Ratcheting
`docsExamined` there would have guarded a number the change never touched.

If no counter tracks it, the win lives in a stage `explain` cannot see (8–12 on the read-path
diagram). Say that plainly and skip the ratchet — an unratcheted honest result beats a
guarded meaningless one.

End with:

```
CLAIMED      <what the evidence supports, with class and conditions>
NOT CLAIMED  <what it does not — especially what the asker wanted>
```

### Phase 9: Record + Defend

Append a row to `docs/PERF_LEDGER.md`: workload + produced rows, both refs, method, measured
noise floor, counter deltas, wall clock with conditions, correctness result, verdict, ceiling.

**Null and negative results get a row.** Rejected candidates get: hypothesis, why it seemed
plausible, what was measured, **which metric disproved it**, and what future evidence would
justify revisiting. Those rows stop the next person re-deriving the same wrong intuition.

**Then ratchet it.** A ledger row records a win; it does not keep one. Turn the Phase 8
tracking counter into an assertion that only moves the right way — the measured value plus a
margin, in the repo's own test suite, on the same pinned params:

```
assert round_trips(workload) <= 17        // was 661; ratchet at the measured floor
assert nReturned(workload)   <= 2_400     // was 216,372
```

Ratchet the **counter**, never the wall clock — a clock assertion fails on a busy CI box and
gets deleted within a month, taking the guard with it.

Skip the ratchet only when Phase 8 found no tracking counter, and say so in the row.

Why this phase exists: every regression found in the export work that motivated this skill —
a width helper the streaming rewrite silently broke, three call sites bypassing a shared
resolver, a pagination loop that stopped on a short page and truncated the file — passed the
suite. Each was found by hand, months later. A ledger row would not have caught any of them;
an assertion on the counter would have caught most.

---

## Hard Stops

The refusal **is** the deliverable. Do not soften it or attach a guess.

| Stop | Trigger | Output |
|---|---|---|
| **STOP-ATTR** | Sums disagree, or ORM count ≠ driver count | "Measurement isn't trustworthy. Call sites sum to `<X>`ms against `<Y>`ms. Not observed: `<modules>`. No split or recommendation until this reconciles." |
| **STOP-NOISE** | Ratio inside the measured floor, or no same-arm control | "No speed claim is supportable. Observed `<r>×` against a floor of `<f>×`. `<If counters moved, that is the claim.>`" |
| **STOP-SWAP** | Digests identical across arms | "Failed swap — both arms loaded identical files. Not a null result; the candidate never executed." |
| **STOP-INDEX** | Index proposed with any of the 5 unanswered | "Can't recommend an index yet. I need `<missing>`. The last index measured here — 85.2MB, 21.7s to build — improved every counter `explain` reports and changed end-to-end time by nothing, because the stage it optimised was 0.7% of runtime." |
| **STOP-MODEB** | Mode B with no writable target | "This is a schema change and there is no writable experiment target. Here is the proposal and what measuring it would require." |
| **STOP-SHARE** | Nobody can say what share of the work this unit carries | "I can measure this, but not whether it is worth measuring. Nothing here says how often it runs. Your call: give me the volume, or accept that a win may apply to a path almost nobody takes." |
| **STOP-RUN** | Workload can't be run at real volume | "I can't investigate this without running it — only generate hypotheses. Here's what I'd look at and the measurement that settles each." No ranked causes framed as findings. |
| **STOP-VERDICT** | About to blend "no difference" with "inconclusive" | Emit both definitions and pick one explicitly. |
| **STOP-CODE** | About to state a cause read from code, unmeasured | "Hypothesis, from `<file:line>`: `<claim>`. Not measured. `<experiment>` would settle it." |

## Never Claim

1. A **production latency prediction**. Nothing available licenses one.
2. A speed claim **inside the noise floor**, either direction.
3. A **VPN-measured ratio** without its conditions.
4. **I/O or disk reads from `docsExamined`**; latency from `executionTimeMillis`; end-to-end
   gain from a database gain.
5. **"Hydration"** for unseparated client-side cost on a path that already leans.
6. A **server-work reduction as a latency win**.
7. That the **emit path is cheap** because a buffered-vs-streaming A/B showed it — the cost
   runs on both arms and cancels.
8. That a fix **generalises across same-named helpers** without checking each.
9. An **inferred mechanism as a cause**.
10. A result from one workload as a **general rule**.
11. Any figure the ledger marks **not reproduced**.

Missing evidence is phrased **"Not established by available evidence"** — then name the
measurement that would establish it.

---

## Error Handling

| Scenario | Action |
|---|---|
| VPN drops mid-run | Runs are void, not slow. Re-run; make long sweeps detached and resumable |
| Attribution won't reconcile | STOP-ATTR. Check the instrument is at the Mongoose layer, not the service wrapper |
| Negative unaccounted time | Overlapping reads summed. Use union-of-intervals for the total |
| Baseline suite broadly failing | Environmental — fix that before reading any signal from it |
| Workload too small to measure | Say so. Pick a larger scope or report "untestable" as the verdict |
| Both arms measure identically and digests match | STOP-SWAP, not a null result |
| Same-arm control produces more diffs than the change | Drift. The diff is uninterpretable — report the floor |
| Index candidate survives all 5 prerequisites | Still Mode B → STOP-MODEB. Proposal only |
| Counters move, timing doesn't | A complete result. Report the counters, decline the ratio |

---

## Evaluation Criteria

A run passes if ALL are met.

| # | Criterion | Pass | Fail |
|---|---|---|---|
| 1 | **Unit named** | A concrete endpoint/method/job, confirmed with the user if ambiguous | Investigated a subsystem |
| 2 | **Prior art checked** | Ledger consulted before proposing | Re-proposed a recorded rejection |
| 3 | **Params from code** | Entry point read, scope values pinned and recorded | Guessed or invented params |
| 4 | **Sized correctly** | Produced output, not collection counts | Org counts used as the size proxy |
| 5 | **Attribution gate** | Sums reconcile AND ORM==driver, both stated | Reported a split without both checks |
| 6 | **Ceiling before work** | Amdahl bound stated at Phase 3, before any candidate | Proposed a change with no ceiling |
| 7 | **User gate** | Stopped at Phase 3 and waited | Ran straight through to measurement |
| 8 | **Mode declared** | A or B stated; B ended at proposal | Ran a schema experiment with no writable target |
| 9 | **Index prerequisites** | All 5 answered before any index proposal | Index suggested on plan shape alone |
| 10 | **Digest gate** | Digests compared, differ, stated | Reported "no difference" off an unverified swap |
| 11 | **Interleaved** | A/B per repeat, randomised, fresh process, first discarded | Sequential arms |
| 12 | **Floor measured** | Same-arm control run for this workload | Quoted a floor from the reference |
| 13 | **Claim classes split** | Counters and wall clock reported separately with labels | One blended "X× faster" headline |
| 14 | **Mutation test first** | Comparator shown to fail before a clean result was trusted | Green parity trusted untested |
| 15 | **Verdict is one of four** | "No difference" and "inconclusive" distinct | Point estimate from an inconclusive run presented as a finding |
| 16 | **CLAIMED / NOT CLAIMED** | Both lines present | Missing the second line |
| 17 | **Ledger row** | Written, including null/negative results | Only wins recorded |
| 18 | **Phase headers** | `Phase {N}: {Name}` announced each time | Inconsistent or missing |
