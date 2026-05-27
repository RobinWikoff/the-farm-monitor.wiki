# Model Specification

## Purpose
This page is the primary specification used to complete Rust dashboard parity.

It defines the active model behavior requirements and acceptance gates needed for migration and signoff.

## Operating Mode Standard
- Active Working Set: this page and linked active pages are the only normative implementation sources for parity execution.
- Academic Archive: archived pages are reference-only unless promoted.
- Promotion Rule: if archived material is needed for implementation, promote it first and record the promotion in [[Model-Documentation-Process]].

## Scope for Active Rust Parity Work
In scope:
- User-visible dashboard behavior and section ordering.
- Decision logic used in banners, metrics, and section summaries.
- Data-source transparency and fallback semantics required for parity.
- Validation gates required to close parity issues.

Out of scope for active parity execution:
- Academic C4 narrative extensions and research-track documentation (moved under Academic Archive).

## Canonical Source Order (Active)
1. `app.py` user-visible behavior.
2. `Dashboard-Feature-Requirements-and-Logic`.
3. `Rust-Parity-and-Acceptance-Criteria`.
4. parity issue and PR chain evidence.

## Priority-Tagged Execution Checklist

Use these tags as the default execution order for Rust parity work.

### [P0] Must-pass for parity closure
- Controls parity: monitoring mode, temperature type, kitty wind cutoff, runtime/profile context.
- Section flow parity: kitty summary, temperature, wind, precipitation, AQI, brightness, data sources.
- Semantic parity: trend deltas, seasonal status logic, kitty comfort logic, AQI interpretation.
- Chart intent parity: observed vs forecast semantics and legend intent across temperature/wind/precip/AQI/brightness.
- Required logic invariants listed below are all treated as P0 unless explicitly reclassified.

### [P1] Strongly expected before signoff
- Section formatting and typography parity.
- Table and metric presentation parity.
- Data-source transparency depth and wording quality.
- Fallback messaging nuance (outage vs budget block vs cooldown).

### [P2] Defer only with explicit approval
- Visual polish and non-critical interaction details.

Detailed parity matrix and traceability tables remain in [[Rust-Parity-and-Acceptance-Criteria]].

## Normative UI and Behavior Requirements
The Rust dashboard must preserve these section contracts in top-to-bottom order:
1. Sidebar settings: monitoring mode, temperature type, kitty wind cutoff.
2. Header/context: title, location/local time, kitty threshold context.
3. Temperature and seasonal status: metrics + status + chart semantics.
4. Wind: summary metrics + direction/fastest/gust + chart semantics.
5. Precipitation: recent logic + accumulation/probability/humidity + chart semantics.
6. Air quality: current/high/low AQI + interpretation + pollutant missing-value semantics.
7. Sunrise/sunset/brightness: timing/daylight/UV interpretation + UV/cloud semantics.
8. Data sources: provider roles, blended-model caveats, refresh-cadence context.

Cross-section rule:
- Every chart-driven section includes summary metrics/banners, primary chart intent, and explicit legend/caption semantics.

## Required Logic Invariants
- Feels Like vs Actual toggle drives both metrics and charted values.
- Seasonal status branches preserve success/info/warning outcomes.
- Kitty comfort preserves temperature/wind/precip per-condition checks and overall status.
- Wind comfort check uses max(speed, gust) when both are present.
- Precipitation "Recently?" is based on observed-hours logic (not current hour only).
- AQI includes interpretation text and robust missing-value handling for pollutant fields.
- Brightness preserves sunrise/sunset/daylight and peak UV interpretation semantics.

## Acceptance Gates
Before parity closure:
1. All P0 parity items are PASS or PASS-with-approved-deviation.
2. Any deviation includes rationale, approver, and linked follow-up issue.
3. Evidence includes desktop and mobile parity artifacts.
4. Validation and closure links are recorded in parity issue chain.

## Active Working Set (Use These First)
- [[Model-Specification]]
- [[Rust-Parity-and-Acceptance-Criteria]]
- [[Dashboard-Feature-Requirements-and-Logic]]
- [[Operations-Reference]]
- [[Model-Documentation-Process]]

## Related Detailed References
- [`docs/feature-requirements.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/feature-requirements.md) (local anchor)
- [`docs/rust-phase-c-ui-parity-checklist.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/rust-phase-c-ui-parity-checklist.md) (local anchor)
- [`tests/test_core_logic.py`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/tests/test_core_logic.py)
- [`tests/test_guardrail_config_sanity.py`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/tests/test_guardrail_config_sanity.py)
