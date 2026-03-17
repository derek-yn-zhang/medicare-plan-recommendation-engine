# Medicare Plan Recommendation Engine

CoverRight is a Medicare insurance brokerage. Agents help people choose and enroll in Medicare plans, and the company's growth was constrained by agent capacity. Leadership's initial direction was to address that by automating agent workflows: transcript tools, coaching systems, task automation. I was asked to lead the AI/ML strategy, and when I dug into the data and the product, I found the problem was upstream.

The website had three disconnected pieces: a lead generation form, a marketplace with 20+ filters sorted by premium and star rating, and an optional quiz buried in the UI that tried to recommend a plan type but whose data never fed back into the marketplace. The whole experience assumed users already understood Medicare well enough to evaluate plans on their own, but most were enrolling for the first time and had no frame of reference. Only 7.9% of quiz completions overlapped with actual enrollments. Users who couldn't make sense of it called an agent, who had to start the entire conversation from scratch.

Automating around that process would just make a broken process faster. I wrote a proposal making the case that the right fix was to build the intelligence layer the website was missing: a system that does what agents do (understand the user's situation, match them to plans, explain why) so that users arrive with real context and agents can confirm and enroll rather than starting from zero. I got buy-in and built it.

I designed and built the system end to end as a solo engineer. It scores Medicare plans across multiple dimensions based on each user's health profile, preferences, and circumstances, and explains why each plan was recommended. I owned the full stack from data pipeline through scoring engine, API, and explanation generation.

## Approach

### ML Experiment

I started by training RF + ElasticNet on 5,500 historical enrollments (52 features). Results looked promising on paper: 0.87 AUC, 74% Hit@3.

But the feature importances told a different story. Premium (0.12), deductible (0.15), and star rating (0.09) dominated, while condition-specific features scored below 0.01. The model wasn't failing to find personalization — it was correctly learning that historical enrollments weren't personalized, because people were choosing on price and ratings since that's all the marketplace showed them.

I dropped the ML approach. The experiment was a diagnostic, not a failure.

### Domain-Driven Scoring

Instead of learning weights from data that reflected uninformed choices, I built a scoring system with domain-informed weights across explicit dimensions. Structurally it's the same thing as ML (dimensions x weights = ranking), but with transparent rules that surface better options rather than replicating history. The dimensions drive the entire downstream experience: plan selection, route comparison, and the explanations users see.

This made sense for three reasons:
1. **Explainability.** In healthcare you need to be able to explain why a plan was recommended, and LLM-generated explanations carry regulatory risk.
2. **Better outcomes.** The goal is to show users plans they *should* consider, not plans similar to what uninformed users chose before.
3. **Future-ready.** The architecture supports swapping in learned weights once real outcome data exists.

## System Overview

[End-to-end flow diagram](diagrams/system-overview.md) · [API structure](diagrams/system-overview.md#api-structure) · [Segment gating](diagrams/system-overview.md#segment-based-gating)

**Data pipeline:** 19 CMS and third-party sources, 29 DuckDB transforms, 34 parquet tables (333M rows). [Sources and transforms](diagrams/data-pipeline.md) · [Geographic resolution](diagrams/data-pipeline.md#geographic-resolution)

**Scoring engine:** Three separate scorers, one per plan type, because the plan types are structurally different and what matters for each is different. [Dimensions and flow](diagrams/scoring-engine.md) · [Scoring pseudocode](pseudocode/scoring-pipeline.md)
- **Medicare Advantage (MA):** 6 dimensions — cost, coverage, extras, trust, predictability, flexibility
- **Part D (PDP):** 3 dimensions — cost, coverage, trust. [Drug cost simulation](pseudocode/part-d-simulation.md)
- **Medigap:** 4 dimensions — benefits, cost, trust, predictability

**Selection:** A greedy marginal-value algorithm that picks a diverse top-N set instead of just taking the N highest scores. [Algorithm](pseudocode/selection-algorithm.md)

**Routing:** After scoring all plan types, a 7-factor comparison determines whether the user should be on Medicare Advantage or Medigap + standalone Part D. [Factors and weights](pseudocode/route-comparison.md) · [Route comparison demo](demo/route-comparison.md)

**Explanations:** All explanations are template-based and generated from real plan data. No LLM generation, because a hallucinated copay or deductible in a healthcare recommendation is a regulatory problem.

See it in action: [How recommendations change as input grows](demo/ma-progressive-input.md) · [Route comparison across user profiles](demo/route-comparison.md)

## Key Decisions

| Decision | Alternative | Why |
|---|---|---|
| Domain-driven scoring over ML | Random Forest / ElasticNet | Historical data reflected uninformed choices, not good outcomes |
| DuckDB over Spark | Spark / Airflow | Data fits in memory; right-sized tooling |
| Template explanations over LLM | GPT-generated text | Regulatory risk of hallucinated plan details |
| Three separate scorers over one | Unified scoring model | Plan types are structurally different; what matters for each is different |
| Per-ZIP percentile normalization | Global normalization | A $200/mo premium means different things in NYC vs rural Texas |

## Development & Validation

[Development loop diagram](diagrams/system-overview.md#development-loop) · [Backtesting pseudocode](pseudocode/backtesting.md)

The whole system runs locally against parquet files with no cloud dependencies. I can make a code or config change and test it against historical enrollments in minutes.

The backtesting framework evaluates recommendations against 5,195 historical enrollments (3,045 MA + 871 PDP + 1,279 Medigap):
- **Eval:** Score every enrolled user, measure where their actual plan lands in the ranking, and analyze the value gap between what we recommend and what they chose
- **Property checks:** Validate scoring invariants on synthetic users — score bounds, dominance, monotonicity, diversity, stability under input perturbation
- **A/B comparison:** Score the same users under two configs, measure rank changes and dimension deltas
- **Sensitivity analysis:** Sweep 23 parameters, measure ranking impact via Kendall tau correlation
- **Routing eval:** Full pipeline evaluation across all three plan types with route comparison accuracy

Hit@K is intentionally not the optimization target. The system recommends plans people *should* consider, not plans that replicate uninformed historical choices. The value gap is the real measure of whether the recommendations are better.

## Results (MA)

- **47%** of users are recommended a plan that saves money vs. what they enrolled in, and those recommendations also score higher on trust, extras, and predictability
- **$377/yr** average savings for those users ($422K total across the evaluated base)
- For the 53% who would pay more: average extra cost is **$23/yr**, and 100% gain improvements on trust, extras, or predictability
- **97.1%** pass rate on property-based validation checks (score bounds, dominance, monotonicity, perturbation stability)
- All 23 tunable parameters show **low leverage** on sensitivity analysis. Rankings are driven by the underlying plan data, not sensitive to small weight changes
- **64ms** average server response time
- **333M rows** processed from 19 data sources

The enrolled plans that rank low aren't necessarily errors. They're plans people chose from a marketplace sorted by premium and star rating, and the system is surfacing options they never saw.

## Repo Contents

- [diagrams/](diagrams/) — Architecture and flow diagrams (Mermaid)
- [pseudocode/](pseudocode/) — Key algorithms: scoring, selection, routing, Part D simulation, backtesting
- [demo/](demo/) — Cleaned-up recommendation output across user profiles
