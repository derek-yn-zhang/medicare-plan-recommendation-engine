# Data Pipeline

## Sources to Outputs

The pipeline ingests 19 CMS and third-party sources, runs 29 DuckDB transforms, and produces 34 parquet tables. In production these are synced to Postgres (Cloud SQL) with 52 indexes covering all key lookup patterns; locally the scoring engine reads them directly via DuckDB.

```mermaid
flowchart TB
    subgraph Sources["19 Data Sources"]
        direction TB
        CMS["**CMS (11)**<br/>Plan Benefit Package<br/>Formulary (SPUF)<br/>Star Ratings<br/>Enrollment<br/>Crosswalks<br/>Landscape<br/>Enforcement<br/>Display Measures<br/>Service Area<br/>PDP Service Area<br/>MA Penetration"]
        PROV["**Provider (3)**<br/>NPPES<br/>Ideon/Vericred<br/>NUCC Taxonomy"]
        GEO["**Geographic (2)**<br/>HUD Crosswalk<br/>SSA-FIPS Crosswalk"]
        DRUG["**Drug (2)**<br/>RxClass API<br/>openFDA NDC"]
        MGS["**Medigap (1)**<br/>CSG Quotes"]
    end

    subgraph Outputs["34 Parquet Tables"]
        direction TB
        O1["Plans<br/>plan_core, plan_benefits,<br/>medical_copays, plan_flexibility"]
        O2["Drugs<br/>formulary, pricing, tiers,<br/>cost_sharing, formulary_breadth"]
        O3["Quality & trust<br/>star_ratings, plan_stability,<br/>carrier_enrollment, display_measures"]
        O4["Provider networks<br/>npi_providers, npi_networks,<br/>plan_networks"]
        O5["Geography<br/>zip_plans, zip_pdp_plans,<br/>plan_service_area"]
        O6["Reference<br/>rxcui_conditions, ndc_products"]
        O7["Medigap<br/>quotes, rating_areas,<br/>rate_increases"]
    end

    CMS --> O1 & O2 & O3 & O5
    PROV --> O4
    GEO --> O5
    DRUG --> O6
    MGS --> O7
```

| Category | Source | What It Contains |
|---|---|---|
| CMS | Plan Benefit Package | Plan attributes, benefits, copays |
| CMS | Formulary (SPUF) | Drug tiers, pricing, restrictions (nested ZIP-of-ZIPs, pipe-delimited) |
| CMS | Star Ratings | Quality measures, 4 years |
| CMS | Enrollment | 45 monthly snapshots |
| CMS | Crosswalks | Plan lineage year-over-year |
| CMS | Landscape | PDP plan attributes |
| CMS | Enforcement | CAP / warning letters |
| CMS | Display Measures | HEDIS quality metrics |
| CMS | Service Area | MA plan-to-county mapping |
| CMS | PDP Service Area | PDP plan-to-region mapping |
| CMS | MA Penetration | County-level MA enrollment vs eligibles |
| Provider | NPPES | 7.1M providers (~10 GB) |
| Provider | Ideon/Vericred | 2.5M NPI-network pairs |
| Provider | NUCC Taxonomy | 883 specialty codes |
| Geographic | HUD Crosswalk | ZIP-to-county mapping |
| Geographic | SSA-FIPS Crosswalk | FIPS-to-SSA county code mapping |
| Drug | RxClass API | Drug-to-condition mappings |
| Drug | openFDA NDC | Drug product metadata |
| Medigap | CSG | Quotes + rate history |

## Geographic Resolution

Getting from a user's ZIP to available plans works differently for each plan type. CMS uses SSA county codes (not FIPS) for MA, region codes for PDP, and Medigap is resolved through rating areas.

```mermaid
flowchart TB
    ZIP["User ZIP"]

    subgraph MA["Medicare Advantage"]
        direction TB
        MA1["HUD crosswalk<br/>ZIP → FIPS county"]
        MA1 --> MA2["SSA-FIPS crosswalk<br/>FIPS → SSA county code"]
        MA2 --> MA3["CMS service area<br/>SSA → plan_service_area"]
        MA3 --> MA4["zip_plans<br/>pre-computed, 120M rows"]
    end

    subgraph PDP["Part D (PDP)"]
        direction TB
        PDP1["ZIP → PDP region code"]
        PDP1 --> PDP2["zip_pdp_plans<br/>pre-computed"]
    end

    subgraph MG["Medigap"]
        direction TB
        MG1["ZIP string match<br/>→ medigap_rating_areas"]
        MG1 --> MG2["location_keys → state"]
        MG2 --> MG3["medigap_quotes<br/>filtered by age, gender, tobacco"]
    end

    ZIP --> MA
    ZIP --> PDP
    ZIP --> MG
```

Multi-county ZIPs are handled by the HUD crosswalk's residential address ratio, so a ZIP that spans two counties gets plans from both.
