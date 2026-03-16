# Backtesting & Validation

## Why this exists

Domain-driven scoring means the weights are chosen, not learned. That makes validation especially important, because you need to know whether the recommendations are stable, whether they degrade when you change a parameter, and whether you're actually surfacing better options or just different ones.

The backtesting framework answers these questions by replaying historical enrollments through the current scorer and measuring what happens.

## The ground truth problem

Historical enrollments are the only labeled data, but they're not "correct answers." They reflect choices people made from a marketplace sorted by premium and star rating. So Hit@K (did we recommend what the user actually enrolled in?) is useful as a diagnostic, but it's not the success metric.

The real question is: when the system recommends something different, is it actually better?

## Eval mode

```
Load historical enrollments (3,045 MA + 871 PDP + 1,279 Medigap)

For each enrollment:
    Build a UserContext from the user's demographics, drugs, doctors
    Score all candidate plans in their ZIP
    Find where their enrolled plan ranks

Compute:
    Hit@K — did the enrolled plan appear in top 1, 3, 5, 10?
    MRR — mean reciprocal rank (average of 1/rank)
    Rank distribution — bucketed counts (1, 2-5, 6-10, 11-20, 21+, not found)

Then the value gap analysis — the part that actually matters:
    For users where we recommend something different:
        How many save money? How much?
        For those who'd pay more, what do they gain?
        (e.g., $23/yr more but better trust, extras, or predictability)
```

## Property checks

These are invariant checks on synthetic users. They catch classes of bugs that eval can't, because they test the scorer's behavior under controlled conditions rather than just measuring outcomes on historical data.

```
Generate synthetic users with realistic demographics, drugs, doctors
    (sampled from actual enrollment distributions)

For each user, run 7 checks:

    Score bounds     — every dimension score is in [0, 1]
        broken bounds corrupt the weighted average

    Dominance        — no plan in top 3 is strictly dominated by another
        if plan A beats plan B on every dimension, B shouldn't be recommended

    Monotonicity     — adding a drug/doctor doesn't decrease coverage score
        more information should help, not hurt. users lose trust if entering
        a doctor makes their recommendations worse

    Normalization    — percentile scores distribute roughly uniformly
        if 80% of plans score 0.95+ on a dimension, it's not differentiating

    Diversity        — top 3 aren't all from the same carrier
        three Humana HMOs isn't a real choice

    Stability        — add or remove one drug/doctor, measure top-3 overlap
        small input changes shouldn't blow up the output

    Sensitivity      — changing cost_style actually shifts predictability weight
        if preferences don't move the needle, why are we asking

Pass rate target: >95%. Current: 97.1%.
Failures are specific and actionable (e.g., "dental preference didn't boost extras in top 3").
```

## A/B comparison

This is for testing config changes before committing them.

```
Load two configs (e.g., baseline.json vs tuned.json)
Score the same set of users under both configs

Measure:
    Hit@K delta — did we get closer or further from enrolled plans?
    Top-3 overlap — how much did the recommendations actually change?
    Movers — which users' enrolled plans changed rank? Up or down?
    Dimension deltas — which scores changed and by how much?
```

A typical tuning session looks like: change a weight, run compare, and check whether it helps the users you intended without regressing others.

## Sensitivity analysis

This answers the question: which parameters actually matter?

```
For each of 23 tunable parameters:
    Sweep through a range of values around the default
    Score a sample of users at each value
    Measure Kendall tau correlation between resulting rankings

Classify as HIGH / MEDIUM / LOW leverage based on how much the correlation drops.

Current result: all 23 parameters show LOW leverage.
Rankings are driven by the underlying data (plan attributes, drug costs, network matches),
not sensitive to small weight changes. This is a good sign — it means the system
is doing most of the work through the data, not through hand-tuned weights.
```

## The development loop

```
1. Run the service locally (FastAPI + DuckDB, parquet backend, no cloud)
2. Make a code or config change
3. Run backtesting eval — did Hit@K or value gap change?
4. Run property checks — did any invariants break?
5. If tuning weights: run compare against baseline, check movers
6. If it looks good: commit, sync parquets to Postgres, deploy
```

The whole loop runs locally in minutes, with no staging environment or deploy cycle to wait on.
