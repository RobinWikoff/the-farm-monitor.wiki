# Model Specification

## Purpose
This page is the primary specification used to complete Rust dashboard parity.

It defines the active model behavior requirements and acceptance gates needed for migration and signoff.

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
- `docs/feature-requirements.md` (local anchor)
- `docs/rust-phase-c-ui-parity-checklist.md` (local anchor)
- `tests/test_core_logic.py`
- `tests/test_guardrail_config_sanity.py`
