# Scoring Pipeline

## UserContext

Every endpoint takes the same input: a UserContext built from the intake answers.

```
UserContext:
    zip, dob, gender
    segment          — turning 65 / already on Medicare / dual-eligible / veteran / disabled
    drugs            — list of (rxcui, name, dosage, quantity)
    doctors          — list of (npi, name, specialty)
    preferences      — dental, vision, hearing, flexibility (multi-select)
    cost_style       — "save when healthy" or "predictable"

    # Derived — not asked directly, inferred from drugs + doctors
    chronic_conditions    — mapped from drug names via RxClass (e.g., Metformin → diabetes)
    utilization_estimate  — 0-1 scale based on drug count + condition severity
```

Every intake question maps 1:1 to a scorer input. There are no throwaway questions.

## How a plan gets scored (MA example, 6 dimensions)

```
for each candidate plan in user's ZIP:

    COST = annual premium + estimated drug cost + medical costs - Part B giveback
           (drug cost comes from Part D phase simulation — see part-d-simulation.md)

    COVERAGE = blend of:
        - what % of the user's drugs are on formulary
        - what % of the user's doctors are in-network (specialists weighted 2x)
        (if no drugs/doctors entered, this dimension is effectively zero)

    EXTRAS = average of benefit scores for dental, vision, hearing, OTC, fitness, meals
             each scored 0-1 against a dollar cap (e.g., dental $3k = 1.0)

    TRUST = weighted mix of:
        - star rating, plan stability (year-over-year consistency),
          carrier market share, HEDIS quality measures

    PREDICTABILITY = how bounded are worst-case costs?
        - based on MOOP, deductible, copay structure, drug restriction flags (PA/ST/QL)

    FLEXIBILITY = can you go out of network?
        - PPO vs HMO, network breadth, OON MOOP affordability

    # Normalize each dimension: percentile rank within this ZIP
    # A $200/mo premium means different things in NYC vs rural Texas
    for each dimension:
        score = percentile rank among all plans in this ZIP

    # Personalize weights based on user input
    weights start equal, then adjust:
        - cost_style = "predictable" → boost predictability weight
        - cost_style = "save when healthy" → boost cost weight
        - preferences include "dental" → boost extras weight
        - preferences include "flexibility" → boost flexibility weight
        - high utilization estimate → boost coverage weight

    final_score = weighted average of all dimension scores
```

## What comes out

```
ScoredPlan:
    plan details (name, carrier, type, premium, benefits, etc.)
    final score (0-1)
    per-dimension scores (0-1 each)
    estimated annual cost with breakdown
    per-drug detail: tier, copay, restriction flags
    per-doctor detail: in-network or not, specialty
    archetype label: "Top Pick", "Best Value", "Doctor Match", etc.
    explanation: template-generated from real plan data
```
