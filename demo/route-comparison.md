# Route Comparison Demo

After scoring all plan types, the system compares paths: should this user be on Medicare Advantage, or Medigap + standalone Part D?

---

## Miami — Turning 65, Save When Healthy

**Input:** ZIP 33002, age 65, female, no drugs/doctors, save when healthy

> Suggested: **Medicare Advantage**
> MA score: 0.588 | Medigap+PDP score: 0.498

| Factor | Weight | MA | Medigap+PDP | Winner |
|--------|--------|-----|-------------|--------|
| Expected Cost | 25% | 1.00 | 0.00 | MA ($0/yr vs $2,471-$3,087/yr) |
| Downside | 15% | 0.00 | 1.00 | Medigap ($3,053 vs $500-$3,850) |
| Predictability | 10% | 0.00 | 0.81 | Medigap |
| Doctor Freedom | 15% | 0.50 | 1.00 | Medigap (any doctor vs network) |
| Drug Coverage | 10% | 0.50 | 0.50 | Tie |
| Extras | 10% | 1.00 | 0.00 | MA (dental, vision, hearing, OTC) |
| Market | 15% | 0.75 | 0.25 | MA (75% penetration in area) |

MA wins on cost, extras, and market strength. Medigap wins on downside protection, predictability, and doctor freedom. With the "save when healthy" cost style, the cost advantage is enough to tip the balance toward MA.

---

## Miami — Same Person, Predictable Costs

**Only change:** cost_style = predictable

> Suggested: **Medigap + PDP**
> MA score: 0.488 | Medigap+PDP score: 0.588

The factor scores are identical — what changed is the factor *weights*:
- Downside protection weight: 15% → 20%
- Predictability weight: 10% → 15%
- Expected cost weight: 25% → 20%
- Extras weight: 10% → 5%

**Same data, different priorities, different recommendation.** The system explains:

> *"A Medigap + Part D combination offers stronger downside protection: worst-case cost is $3,053/yr vs up to $3,850 with Medicare Advantage. With Medigap, you can see any Medicare-accepting doctor with no network restrictions or referrals. You're in your Medigap Open Enrollment period, so this is the best time to lock in coverage with guaranteed issue."*

---

## Houston — Veteran

**Input:** ZIP 77001, age 65, male, veteran, no drugs/doctors

> Suggested: **Medicare Advantage**
> MA score: 0.567 | Medigap+PDP score: 0.479

The key difference here is that **PDP is skipped entirely** because VA covers prescription drugs, so Part D scoring isn't relevant for this user.

Only 8 MA candidates (vs 26 for a standard turning-65 user in Houston) because veterans are routed to MA plans without Part D requirements.

Top MA pick: **Humana USAA Honor Giveback (PPO)** — a veteran-specific plan with $50/mo Part B giveback.

---

## Chicago — Dual-Eligible

**Input:** ZIP 60002, age 65, male, Medicaid + Medicare

> Suggested: **Medicare Advantage**
> Only 2 D-SNP candidates from 43 total plans

Both PDP and Medigap are **skipped** because dual-eligible beneficiaries are routed exclusively to D-SNP (Dual Special Needs Plans).

The hard filter reduced 43 plans down to 2 eligible candidates, so route comparison is effectively one-sided.

---

## Key Takeaway

1. **Route suggestion is dynamic** — same person, one answer changed, and the entire recommended path flips
2. **Segment-based gating is a hard constraint** — veterans and dual-eligible users see fundamentally different options
3. **The explanation adapts** — it mentions enrollment periods, quantifies tradeoffs, and flags the Medigap guaranteed issue window when relevant
4. **Factor weights respond to preferences** — not just the scores but which factors matter shifts with the user's input
