# Scoring Engine

## Dimensions by Plan Type

Each plan type has its own scorer because the plan types are structurally different and need different dimensions.

| Dimension | MA | PDP | Medigap | What It Captures |
|---|:---:|:---:|:---:|---|
| **Cost** | x | x | x | Total annual out-of-pocket (premium + drugs + medical - givebacks) |
| **Coverage** | x | x | | Drug formulary match + doctor in-network % |
| **Extras** | x | | | Dental, vision, hearing, OTC, fitness, meals (dollar-value scored) |
| **Trust** | x | x | x | Star ratings, plan stability, carrier market share, AM Best/S&P |
| **Predictability** | x | | x | MOOP, deductible, copay structure, rate type + volatility |
| **Flexibility** | x | | | PPO vs HMO, network breadth, OON affordability |
| **Benefits** | | | x | Plan letter quality (standardized coverage level) |

## Scoring Flow (MA example, 6 dimensions)

Each candidate plan is scored independently across all dimensions, percentile-ranked within the user's ZIP, then combined via personalized weights.

```mermaid
flowchart TB
    subgraph Input
        direction LR
        UC["UserContext"] ~~~ PLAN["Candidate Plan"]
    end

    Input --> Fan

    subgraph Fan["Dimension Scoring"]
        direction TB
        COST["Cost<br/>premium + drugs<br/>+ medical - givebacks"]
        COV["Coverage<br/>formulary match<br/>+ in-network %"]
        EXT["Extras<br/>dental, vision,<br/>hearing, OTC"]
        TRUST["Trust<br/>stars, stability,<br/>carrier share"]
        PRED["Predictability<br/>MOOP, deductible,<br/>copay structure"]
        FLEX["Flexibility<br/>PPO/HMO,<br/>network breadth"]
    end

    Fan --> WP

    subgraph WP["Weight Personalization"]
        direction LR
        BASE["Base weights<br/>(equal start)"]
        BASE --> PREF["+ Explicit preferences<br/>dental, flexibility"]
        PREF --> INF["+ Inferred signals<br/>chronic conditions,<br/>utilization from drugs/doctors"]
        INF --> CS["+ Cost style<br/>save when healthy<br/>vs predictable"]
    end

    WP --> WS["Weighted sum → final score"]
```

- **Percentile normalization:** A $200/mo premium is expensive in rural Texas but average in Manhattan, so each dimension is percentile-ranked within the user's ZIP to reflect the local market.
- **Weight personalization:** Weights start equal and then adjust based on explicit preferences (dental, flexibility), inferred signals (chronic conditions, utilization from drugs/doctors), and cost style (save when healthy vs predictable).
