# Model Architecture and Behavior

Archive status: Academic Archive (reference-only for current Rust parity work).

## Core Question 2: How does the model work?
Document model behavior using a **C4 narrative mapping**:
- **Context (C1):** external users/systems interacting with Farm Monitor
- **Container (C2):** services for ingestion, feature processing, inference, and reporting
- **Component (C3):** internal modules (data validation, feature engineering, model runtime, post-processing)
- **Code/Runtime (C4):** key classes/functions, model version loading, and execution flow

## C1: System Context

![C1 - System Context](images/c4/c1-system-context.png)

[SVG version (zoom-friendly)](images/c4/c1-system-context.svg)

This section describes Farm Monitor at the context level: who uses it, which external systems provide data, and what boundary the system has in day-to-day farm decision support.

### System Purpose at Context Level

Farm Monitor exists to provide location-specific and microclimate-specific information for The Farm, where standard weather tools are not enough for practical decisions. The system helps residents quickly answer operational questions such as whether conditions are suitable for cats to be outdoors, based on temperature, wind, and near-term precipitation/snow conditions.

### Primary People and Roles

The primary actors are the human residents and stewards of The Farm, with Robin and Alex as key users for implementation and ongoing use. Users interact with Farm Monitor to view current and historical weather context, evaluate threshold-based conditions, and make informed choices about comfort, animal care, and daily land-management activities.

### External Systems and Data Providers

At C1, Farm Monitor depends on both current live weather providers and planned future data integrations. Current external systems include Visual Crossing Timeline API for current, forecast, and historical weather fields, and Open-Meteo Forecast API for wind-focused data. The context also includes local sample payloads and local file-state dependencies used for fallback reliability. Planned integrations include local weather station feeds, indoor sensors via bridge, iNaturalist, Kitty Cam bridge/API data, and land satellite data.

### System Boundary and Responsibility

Farm Monitor is a decision-support system, not an autonomous decision maker. Its responsibility is to ingest and organize data, apply useful thresholds/inferences, and present interpretable outputs to humans. Final decisions remain with farm residents, consistent with the project's human-review boundary.

## C2: Container View

![C2 - Container Diagram](images/c4/c2-container-diagram.png)

[SVG version (zoom-friendly)](images/c4/c2-container-diagram.svg)

This section describes the major runtime containers in The Farm Monitor and how data moves between user interaction, external providers, and persisted local state.

### Primary Runtime Container

The primary container is the Streamlit Weather Dashboard application (`app.py`). This container is responsible for runtime profile resolution, external data fetches, fallback behavior, analytics, and UI rendering in one deployable runtime process.

### Supporting State Container

A local state container (JSON and CSV files on disk) stores guardrail usage/cooldown state and historical weather cache artifacts used for reliability during API failures or budget/cooldown limits. This local persistence is architecturally significant because it enables practical fallback behavior between sessions.

### External Container Relationships

The dashboard container calls Visual Crossing for forecast/current weather plus historical band data and calls Open-Meteo for wind enrichment/override data. The container then merges these provider datasets into a normalized internal shape for downstream analytics and visualization.

### Operational Reliability at Container Level

Container behavior changes by runtime profile (`prod`, `dev-safe`, `dev-live`, `ci-non-live`, `ci-live-manual`) and guardrail state. When live calls are blocked or fail, the system falls back to cached/session/sample paths depending on data domain, preserving decision-support continuity.

## C3: Component View

![C3 - Component Diagram](images/c4/c3-component-diagram.png)

[SVG version (zoom-friendly)](images/c4/c3-component-diagram.svg)

This section describes the key internal components inside the Weather Dashboard container and the responsibilities each component owns.

### Runtime and Guardrail Components

The Runtime Config Resolver validates profile and environment constraints, while the Dev Guardrail Manager enforces API budgets/cooldowns and records blocked attempts. Together, these components determine whether live provider calls are permitted and what fallback messaging should be shown.

### Data Ingestion and Fallback Components

The Data Ingestion Layer retrieves forecast/current weather, historical bands, and wind enrichment data from configured providers. The Fallback Orchestrator manages cascading fallback behavior (live to cached/session/sample) and routes normalized datasets to downstream components even during partial outages.

### Analytics and Interpretation Components

The Domain Analytics component computes trend deltas, threshold evaluations, comfort-status logic, and interpretation labels (such as AQI category text). These outputs are prepared to support quick human judgment rather than opaque model-only output.

### Presentation Components

Chart Builder components produce temperature, wind, precipitation, and air-quality visual encodings. UI Composition then renders sidebar controls, metrics, banners, tables, and charts as a coherent operational dashboard state.

## C4: Code and Runtime View

![C4 - Code-Level Diagram](images/c4/c4-code-level-diagram.png)

[SVG version (zoom-friendly)](images/c4/c4-code-level-diagram.svg)

This section maps architecture behavior to concrete runtime functions and execution flow in code.

### Runtime Entry and Orchestration

`run_app` is the top-level orchestration entry point and controls profile validation, data acquisition, fallback sequencing, analytics execution, and final rendering. The runtime sequence is designed to continue delivering useful UI output even when one or more live data paths are unavailable.

### Key Code-Level Modules

Code-level behavior centers on `RuntimeConfig`, `Guardrails`, `WeatherIngestion`, `HistoricalCache`, `Analytics`, `StatusBanners`, and `Visualization`. `Guardrails` can raise `DevAPIBlockedError` when live requests are disallowed, while `guarded_requests_get` centralizes call gating and cooldown recording for provider requests.

### Code-Level Fallback Behavior

Forecast/current data follows a live-to-session-to-sample path. Historical band data follows a live-to-disk-cache-to-session path, then can surface as unavailable if all fallbacks fail. Wind data follows Open-Meteo live-to-session-wind-cache and then forecast-wind-only behavior as a reduced mode.

### Traceable Function Paths

Temperature/wind trends, kitty comfort, AQI interpretation, and chart generation are implemented in explicit functions that connect directly to user-visible sections. This allows architecture claims to be validated against code paths and test coverage.

## Baseline Inference Flow
1. Runtime profile and environment settings are resolved and validated to determine whether live API calls are allowed and how guardrails are enforced.
2. Guardrail state is loaded and checked (budget, cooldown, blocked counters), and provider calls are allowed or blocked per profile and current limits.
3. Live weather inputs are requested from Visual Crossing (forecast/current and historical band) plus Open-Meteo (wind), with centralized request gating and cooldown recording on provider throttling.
4. If live acquisition fails or is blocked, fallback cascades are applied by domain (forecast/current: live to session to sample; historical: live to disk cache to session; wind: live to session wind cache to forecast-only).
5. Retrieved datasets are normalized and merged into consistent structures for downstream calculations and visualization.
6. Domain analytics compute trend deltas, threshold checks, kitty comfort status, AQI interpretation, and related summary indicators.
7. Banner, metric, and chart builders transform computed values into user-visible dashboard outputs with status and reliability context.
8. Final UI composition renders sidebar controls, data-source context, warning/status messaging, and charted outputs so residents can make human-reviewed farm decisions.

## Q2 Traceability to C4 Working Docs
This section maps each Q2 narrative level to the working C4 documentation files in the repository so updates can stay synchronized.

### C1 Source

- [`docs/archive/2026-05-academic-archive-pass/c4/c1-system-context.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-academic-archive-pass/c4/c1-system-context.md)

### C2 Source

- [`docs/archive/2026-05-academic-archive-pass/c4/c2-container-diagram.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-academic-archive-pass/c4/c2-container-diagram.md)

### C3 Source

- [`docs/archive/2026-05-academic-archive-pass/c4/c3-component-diagram.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-academic-archive-pass/c4/c3-component-diagram.md)

### C4 Source

- [`docs/archive/2026-05-academic-archive-pass/c4/c4-code-level-diagram.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-academic-archive-pass/c4/c4-code-level-diagram.md)
- [`docs/archive/2026-05-academic-archive-pass/c4/c4-ui-feature-map.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-academic-archive-pass/c4/c4-ui-feature-map.md)

## Required References
- Diagram or narrative section for each C4 level
- Source links to relevant modules and commits
