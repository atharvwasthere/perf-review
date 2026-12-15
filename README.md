# perf-review

A Claude Code skill for measuring a backend performance change before you merge it.

Turn "I think this is slow" into a number you can defend, or a documented refusal to claim
one. Baseline → attribute → ceiling → paired A/B over git worktrees → parity → verdict.

It is built around a claim that held every time it was tested: **the default answer is not
"the database."** Across the investigations this came out of, the bottleneck was cursor
transport, three redundant passes over one document set, round-trip latency, a `Math.max`
spread, and a cache-miss guard. In one case the database got *slower* — `explain` 292→433ms —
while the request got 12× faster, because 214,065 documents stopped crossing the wire.

## What makes it different from "profile it and see"

- **Refusals are first-class.** Nine hard stops, each with the exact wording to emit. If the
  attribution doesn't reconcile, there is no split and no recommendation — the refusal is the
  deliverable.
- **"No difference" and "inconclusive" are different verdicts.** One is a finding. The other
  means the run couldn't resolve it, and the point estimate isn't a result.
- **A ceiling before any work is proposed.** Amdahl's bound on the dominant stage, stated at
  Phase 3, then it stops and asks whether it's worth doing. A ceiling below the noise floor is
  the highest-value output here.
- **The noise floor is measured, not quoted.** Every fourth pair is a same-arm control, because
  the floor is a property of the workload and the link at that moment.
- **Counters are reported separately from wall clock.** Counters travel to production; ratios
  don't. The same change measured 12.45× one day and ~75× another over the same link.
- **The win gets ratcheted, not just recorded.** A ledger row documents a win; an assertion on
  the tracking counter keeps it.

## Install

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/atharvwasthere/perf-review.git ~/.claude/skills/perf-review
```

Then invoke it:

```
/perf-review GET /organisations/:id/inventories
/perf-review InventoryService.getInventories mode=A
/perf-review report-type-21 repeats=5
```

## Contents

| File | What's in it |
|---|---|
| `SKILL.md` | The protocol: ten phases, the routing table, hard stops, the never-claim list, evaluation criteria |
| `reference/mongo-clickhouse.md` | **Part 1** — where a model's priors about MongoDB, Mongoose, the Node driver and ClickHouse are wrong or outdated. **Part 2** — a seven-question procedure for mapping the data layer of whatever codebase you've been pointed at |
| `reference/experiment.md` | How to actually run it: instrument requirements, the three things that silently zero a measurement, pairing and stopping rules, the parity protocol, and prior results — kept *and* rejected |

Part 1 of the reference is the part most likely to be useful on its own. A sample of what's in
there:

- `explain` has three verbosity modes and only two execute anything — the default is free to
  run against production, `executionStats` genuinely is not
- Per-stage `executionTimeMillisEstimate` values in an aggregation are **cumulative running
  totals**, so summing them double-counts ([COMPASS-6496](https://jira.mongodb.org/browse/COMPASS-6496))
- `totalDocsExamined` counts *examinations*, not unique documents, and is not an I/O measure
- Blocking sorts spill to disk at 100 MB rather than failing, so the red flag is silent
- `$in` changes index-ordering behaviour at 201 elements, and the manual says that boundary
  isn't guaranteed to stay put
- The widely-repeated "3× faster / 5× less memory" figure for `lean()` isn't from Mongoose, and
  the real benchmark is a memory figure on `{ name: String }`

## Scope and honesty about it

There is **no field data** behind this. The counters are portable but nothing here confirms
they match what users feel — there's no RUM half to validate the lab half against. That's why
Phase 8 makes you name the counter that tracked the wall clock *on this workload*, as the
weakest available substitute for a field check.

CPU instruction counting is deliberately not the default instrument. It's excellent where the
cost is client CPU, and every win measured through this method so far was I/O or transport,
where an instruction count would have moved on none of them.

Part 2 ships as a procedure rather than a map on purpose. The map it produces names internal
files and records where a system has no brakes — that belongs in your own repo, not in a public
one.

## License

MIT
