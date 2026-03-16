# System Overview

## End-to-End Flow

A guided intake builds a UserContext, which feeds into scoring, selection, and route comparison to produce ranked recommendations with explanations.

```mermaid
flowchart LR
    subgraph Intake["Guided Intake"]
        direction TB
        Q1[ZIP code]
        Q1 --> Q2[DOB, gender]
        Q2 --> Q3[Segment<br/>turning 65 / already on Medicare /<br/>dual-eligible / veteran / disabled]
        Q3 --> Q4[Medications]
        Q4 --> Q5[Doctors]
        Q5 --> Q6[Benefit preferences<br/>dental, vision, hearing, flexibility]
        Q6 --> Q7[Cost style<br/>save when healthy vs predictable]
    end

    Intake --> UC[UserContext]

    UC --> Router

    subgraph Router["Route & Score"]
        direction TB
        R1[Hard filters<br/>segment → eligible plan types]
        R1 --> R2[Candidate filtering<br/>ZIP → available plans]
        R2 --> R3[Score per plan type]
        R3 --> R4[Select diverse top-N]
        R4 --> R5[Label & explain]
        R5 --> R6[Compare paths<br/>MA vs Medigap+PDP]
    end

    Router --> Out[Ranked plans w/ scores<br/>+ dimension breakdowns<br/>+ explanations<br/>+ route suggestion]
```

## API Structure

The unified endpoint fans out to all three plan-type scorers concurrently, then runs route comparison on the combined results.

```mermaid
flowchart TB
    subgraph API["FastAPI Backend"]
        direction TB
        REC["POST /recommendations<br/>unified orchestration"]
        MA["POST /ma/recommend"]
        PDP["POST /pdp/recommend"]
        MG["POST /medigap/recommend"]
        RT["Route comparison"]

        REC -->|"asyncio.gather()"| MA & PDP & MG
        MA & PDP & MG --> RT
    end

    subgraph Data["Dual Backend"]
        DDB["DuckDB<br/>local parquets<br/>dev + fast queries"]
        PG["Postgres<br/>Cloud SQL<br/>production"]
    end

    subgraph External["External APIs"]
        ID["Ideon/Vericred<br/>provider networks"]
        CSG["CSG<br/>Medigap quotes"]
    end

    API --> Data
    API --> External
```

## Segment-Based Gating

Not all plan types apply to every user. The user's segment determines which plan types are even eligible:

```mermaid
flowchart LR
    S["User Segment"] --> T65["Turning 65"]
    S --> AOM["Already on Medicare"]
    S --> DUAL["Dual-eligible<br/>Medicaid + Medicare"]
    S --> VET["Veteran / VA"]
    S --> U65["Under 65 disabled"]

    T65 --> ALL["MA + PDP + Medigap"]
    AOM --> ALL
    U65 --> ALL

    DUAL --> DSNP["MA only<br/>D-SNP plans filtered"]
    VET --> NOPD["MA + Medigap<br/>skip PDP (VA covers drugs)"]
```

## Development Loop

The system runs entirely locally against parquet files, and backtesting closes the loop between code changes and measurable outcomes.

```mermaid
flowchart TB
    subgraph Local["Local Environment"]
        direction LR
        API["FastAPI + DuckDB<br/>parquet backend"]
        API --> Change["Code or config change"]
        Change --> BT["Backtesting"]
    end

    subgraph BT_Modes["Backtesting Modes"]
        direction LR
        EVAL["Eval<br/>5,195 enrollments<br/>Hit@K, value gap"] ~~~ CHECKS["Property Checks<br/>synthetic users<br/>invariant validation"]
        CHECKS ~~~ COMPARE["A/B Compare<br/>two configs<br/>rank deltas"]
        COMPARE ~~~ SENS["Sensitivity<br/>23 params<br/>Kendall tau"]
    end

    Local --> BT_Modes
    BT_Modes --> Local
```
