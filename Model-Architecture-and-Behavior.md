# Model Architecture and Behavior

## Core Question 2: How does the model work?
Document model behavior using a **C4 narrative mapping**:
- **Context (C1):** external users/systems interacting with Farm Monitor
- **Container (C2):** services for ingestion, feature processing, inference, and reporting
- **Component (C3):** internal modules (data validation, feature engineering, model runtime, post-processing)
- **Code/Runtime (C4):** key classes/functions, model version loading, and execution flow

## C1: System Context
This section describes Farm Monitor at the context level: who uses it, which external systems provide data, and what boundary the system has in day-to-day farm decision support.

### System Purpose at Context Level

Farm Monitor exists to provide location-specific and microclimate-specific information for The Farm, where standard weather tools are not enough for practical decisions. The system helps residents quickly answer operational questions such as whether conditions are suitable for cats to be outdoors, based on temperature, wind, and near-term precipitation/snow conditions.

### Primary People and Roles

The primary actors are the human residents and stewards of The Farm, with Robin and Alex as key users for implementation and ongoing use. Users interact with Farm Monitor to view current and historical weather context, evaluate threshold-based conditions, and make informed choices about comfort, animal care, and daily land-management activities.

### External Systems and Data Providers

At C1, Farm Monitor depends on external weather providers and other future data sources. Current external systems include Visual Crossing Timeline API for current, forecast, and historical weather fields, and Open-Meteo Forecast API for wind-focused data. The context also includes optional local fallback payloads during outages and planned integrations such as local weather station feeds, indoor sensors via bridge, iNaturalist, Kitty Cam, and land satellite data.

### System Boundary and Responsibility

Farm Monitor is a decision-support system, not an autonomous decision maker. Its responsibility is to ingest and organize data, apply useful thresholds/inferences, and present interpretable outputs to humans. Final decisions remain with farm residents, consistent with the project's human-review boundary.

## Baseline Inference Flow
1. Input data is collected and schema-validated.
2. Features are computed and normalized.
3. Model inference runs with versioned artifacts.
4. Outputs are post-processed and emitted with metadata.

## Required References
- Diagram or narrative section for each C4 level
- Source links to relevant modules and commits
