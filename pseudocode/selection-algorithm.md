# Selection Algorithm

## Why not just take the top 3?

If you take the top 3 by score, you often end up with three near-identical HMO plans from the same carrier. That's not a real choice — the user needs meaningfully different options to compare.

## Greedy marginal-value selection

```
Step 1: Pick #1
    Highest overall score. Always.

Step 2: Pick #2 and #3 greedily
    For each remaining plan:
        - Skip if it's dominated (some already-selected plan beats it on every dimension)
        - Compute marginal value: does this plan improve the set's best score
          on at least one dimension?
        - Pick the one with the highest marginal improvement
        - Record which dimension justified its inclusion

Step 3: Fallback
    If greedy didn't fill all slots (rare), fill with next-highest scores.
```

## Example

Say the top 3 by raw score are all HMOs with great cost and trust scores but weak networks. The selection algorithm might instead pick:

```
#1  Humana Gold Plus (HMO)     — highest overall score (Top Pick)
#2  UHC Preferred MA (HMO)     — lower overall, but covers 2/3 of user's doctors (Doctor Match)
#3  CareOne Plus (HMO)         — different 2/3 doctors in-network (Strong Match)
```

Each recommendation offers a meaningfully different tradeoff.

## Labeling

After selection, each plan gets an archetype label based on why it was picked:

```
#1 always gets "Top Pick"
#2+ gets a label based on the dimension that justified inclusion:
    cost       → "Best Value"
    coverage   → "Doctor Match"
    extras     → "Best Benefits"
    trust      → "Top Rated"
    predict.   → "Peace of Mind"
    flexibility → "Most Flexible"
    fallback   → "Strong Match" or "Runner Up"
```

These labels show up in the UI and in the generated explanation text.
