# Route Comparison

## What this answers

After scoring all plan types independently, the system compares paths: should this user go with Medicare Advantage, or Medigap + standalone Part D?

This is a separate decision from "which specific plan?" It answers "which type of coverage?"

## Seven factors, scored for each path

```
Expected Cost (25%)
    Compare the cheapest MA option vs the cheapest Medigap + best PDP combined.
    MA often wins here since $0 premiums are common.

Downside Protection (15%)
    Worst-case annual exposure: premium + MOOP for MA, premium + letter OOP + PDP for Medigap.
    Medigap usually wins because standardized coverage means tighter worst-case bounds.

Predictability (10%)
    Gap between expected cost and worst case.
    Smaller gap = more predictable. Medigap tends to win here too.

Doctor Freedom (15%)
    MA is limited to network (in-network ratio from scoring).
    Medigap covers any Medicare-accepting doctor, so it always scores 1.0.

Drug Coverage (10%)
    Best formulary match from MA top 3 vs PDP top pick.

Extras (10%)
    MA plans bundle dental/vision/hearing/OTC.
    Medigap has none of that — it's pure insurance.

Market (15%)
    MA penetration in the user's county + number of competing plans.
    High penetration means more competition, which typically means better MA options.
```

## Weight adjustments

The factor weights shift based on user input:

```
cost_style = "predictable":
    +5% downside, +5% predictability
    -5% expected cost, -5% extras

benefit preferences include dental/vision/hearing:
    +5% extras, -5% doctor freedom
```

## How it plays out

Weighted sum per path, and the system suggests whichever scores higher.

The demo shows this in action: same user in Miami, change cost_style from "save when healthy" to "predictable," and the suggestion flips from MA to Medigap+PDP. Same underlying data, different priorities.
