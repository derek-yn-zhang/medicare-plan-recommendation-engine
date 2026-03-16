# How Recommendations Change as Input Grows

Same user in Miami (33101), turning 65, female. Each step adds more information, and you can see how the scores, rankings, and explanations shift in response.

---

## A: Basics Only (minimum input)

**Input:** ZIP 33101, DOB 1960-01-01, turning 65, no drugs, no doctors, no preferences, save when healthy

> 18 candidates from 57 plans | 59ms server

| # | Plan | Type | Score | Cost | Coverage | Extras | Trust | Predict. | Flex. |
|---|------|------|-------|------|----------|--------|-------|----------|-------|
| 1 | **Humana Gold Plus H1036-054C** | HMO | **0.812** | 0.50 | 0.00 | 1.00 | 1.00 | 1.00 | 0.56 |
| 2 | Simply More | HMO | 0.719 | 0.50 | 0.00 | 0.88 | 0.82 | 0.82 | 0.06 |
| 3 | Simply More Platinum | HMO | 0.655 | 0.50 | 0.00 | 0.94 | 0.59 | 0.94 | 0.15 |

Coverage is 0.00 across the board because no drugs or doctors have been entered, so there's nothing to match against. Rankings here are driven entirely by trust, extras, and predictability.

---

## B: Add 3 Medications

**Added:** Metformin 500mg (generic, diabetes), Eliquis 5mg (brand, blood thinner), Jardiance 10mg (brand, diabetes)

> 18 candidates | 119ms server

| # | Plan | Type | Score | Cost | Coverage | Extras | Trust | Predict. | Flex. |
|---|------|------|-------|------|----------|--------|-------|----------|-------|
| 1 | **Humana Gold Plus H1036-054C** | HMO | **0.984** | 0.94 | 1.00 | 1.00 | 1.00 | 1.00 | 0.56 |
| 2 | Simply More | HMO | 0.910 | 0.94 | 1.00 | 0.88 | 0.82 | 0.82 | 0.06 |
| 3 | Simply More Platinum | HMO | 0.869 | 0.94 | 1.00 | 0.94 | 0.59 | 0.94 | 0.15 |

**What changed:**
- Coverage jumped from 0.00 to 1.00 — all 3 drugs are covered on every top plan
- Cost jumped from 0.50 to 0.94 — estimated total is $75/yr because these drugs are cheap on these plans
- Top score went from 0.812 to 0.984
- Same ranking, but now with drug-specific detail:

| Drug | Tier | Copay |
|------|------|-------|
| Metformin 500mg | Tier 3 | $0 |
| Eliquis 5mg | Tier 3 | $0 |
| Jardiance 10mg | Tier 3 | $0 |

> *"All 3 of your drugs are covered with no copay."*

---

## C: Add 3 Doctors

**Added:** Alejandro Roca (PCP), Carlos Singer (Specialist), Lila Chertman (Specialist)

> 18 candidates | 130ms server

| # | Plan | Label | Score | Cost | Coverage | Extras | Trust | Predict. | Flex. |
|---|------|-------|-------|------|----------|--------|-------|----------|-------|
| 1 | **Humana Gold Plus** | Top Pick | **0.848** | 0.94 | 0.50 | 1.00 | 1.00 | 1.00 | 0.56 |
| 2 | **UHC Preferred MA FL-0001** | Doctor Match | **0.717** | 0.76 | 0.67 | 0.53 | 0.88 | 0.71 | 0.00 |
| 4 | **CareOne Plus** | Strong Match | **0.673** | 0.82 | 0.67 | 0.71 | 0.47 | 0.76 | 0.29 |

**What changed:**
- Coverage dropped from 1.00 to 0.50 for #1 because only 1 of 3 doctors is in-network
- **A new plan entered the top 3:** UHC Preferred, labeled "Doctor Match," which covers 2 of the 3 doctors
- The selection algorithm picked UHC specifically *because* it adds network diversity that the top pick lacks
- CareOne Plus covers a different 2 of 3 doctors (Roca + Singer, not Roca + Chertman)

Doctor network detail for #1 (Humana Gold Plus):

| Doctor | Role | Status |
|--------|------|--------|
| Alejandro Roca | PCP | Out-of-network |
| Carlos Singer | Specialist | In-network |
| Lila Chertman | Specialist | Out-of-network |

> *"This plan covers Dr. Singer in-network (1 of 3)."*

---

## D vs E: Cost Style Shift

Same user (basics only, no drugs/doctors) — the only change is cost style.

### D: Save When Healthy (default)
| # | Plan | Score |
|---|------|-------|
| 1 | Humana Gold Plus | **0.812** |

### E: Predictable Costs
| # | Plan | Score |
|---|------|-------|
| 1 | Humana Gold Plus | **0.875** |

Same top pick, but the score increased from 0.812 to 0.875 because the predictability dimension (1.00 for this plan) now carries more weight. The explanation also adapts: *"What you'll pay is clear upfront: $500 MOOP and no deductible."*

---

## Key Takeaway

Each intake answer activates or reweights a specific part of the scoring:

| Input Added | Dimensions Affected | Visible Effect |
|---|---|---|
| Drugs | Cost, Coverage | Cost estimate appears, drug details shown |
| Doctors | Coverage | Network match shown, may reshuffle top 3 |
| Benefit preferences | Extras (weight boost) | Plans with matching benefits rise |
| Cost style | Predictability, Cost (weight shift) | Score changes, different tradeoffs highlighted |
| Segment | Candidate pool | Entirely different plan set (e.g., D-SNP only) |
