# Part D Cost Simulation

## Why this exists

Two plans can have the same premium but wildly different drug costs. A plan that puts Eliquis on Tier 3 with a $0 copay vs one that puts it on Tier 4 with 25% coinsurance can mean thousands of dollars in difference. You can't score cost accurately without simulating what a user would actually pay on each plan.

## The four phases

Medicare Part D has a coverage structure where cost-sharing changes as total spending accumulates through the year:

```
Phase 1 — Deductible ($590)
    User pays 100% of drug costs until hitting $590

Phase 2 — Initial Coverage ($590 → $5,030)
    User pays their tier copay/coinsurance per fill

Phase 3 — Coverage Gap ($5,030 → $8,000)
    User pays 25% of drug costs

Phase 4 — Catastrophic ($8,000+)
    User pays $0 (IRA hard cap of $2,000 OOP kicks in)
```

The Inflation Reduction Act introduced a $2,000 annual out-of-pocket cap starting 2025. Once you hit it, you pay nothing for the rest of the year regardless of which phase you're in.

## How the simulation works

```
For each of the user's drugs:
    look up: which tier is this drug on for this plan?
    look up: what's the negotiated price for this drug on this plan?
    look up: what's the copay/coinsurance for this tier?
    calculate: how many fills per year (typically 12 for a 30-day supply)

Walk through each fill chronologically:
    track running total of drug costs (determines which phase you're in)
    track running user out-of-pocket (for the $2,000 IRA cap)

    for each fill:
        determine current phase based on running total
        calculate what the user pays for this fill based on phase rules
        check if IRA cap has been hit — if so, user pays $0
        update running totals

Result: estimated annual drug cost for this user on this plan
```

## What makes this tricky

- Different plans put the same drug on different tiers
- Some tiers use copays ($10 flat), others use coinsurance (25% of cost)
- Restriction flags (prior auth, step therapy, quantity limits) affect whether coverage applies at all
- Expensive drugs push you through phases faster, which changes the cost of cheaper drugs later in the year
- The phase thresholds change year to year, so the simulation is parameterized by plan year
