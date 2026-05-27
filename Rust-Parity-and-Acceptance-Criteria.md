# Rust Parity and Acceptance Criteria

## Purpose
This page defines the canonical parity baseline for Rust dashboard migration and closeout.

It consolidates:
- feature requirements,
- parity constraints,
- docs and wiki architecture context,
- issue and PR traceability evidence.

## Source of Truth Order
1. `app.py` user-visible behavior
2. `docs/feature-requirements.md`
3. `docs/verification/rust-main-dashboard-parity-constraints.md`
4. parity issue chain (#94, #102 to #107) and related PRs (#99, #100, #101, #108+)

## Constraint Taxonomy

### P0 (must pass before #102 close)
- Control parity: monitoring mode, temperature type, kitty wind cutoff, runtime/profile context.
- Section flow parity: kitty, temperature, wind, precipitation, AQI, brightness, data sources.
- Semantic parity: trend deltas, seasonal status logic, kitty comfort logic, AQI interpretation.
- Chart intent parity: observed vs forecast semantics and legend intent for temperature/wind/precip/AQI/brightness.

### P1 (strongly expected)
- Section formatting and typography parity.
- Table and metric presentation parity.
- Data-source transparency depth and wording quality.
- Fallback messaging nuance (outage vs budget block vs cooldown).

### P2 (defer only with explicit approval)
- Visual polish and non-critical interaction details.

## Canonical Requirements Checklist

### Runtime and Controls
- [ ] Monitoring mode control equivalent exists.
- [ ] Feels Like vs Actual control equivalent exists.
- [ ] Kitty wind cutoff control equivalent exists.
- [ ] Runtime/profile context line equivalent exists.

### Temperature and Seasonal Logic
- [ ] Feels Like/Actual switch drives metrics and chart.
- [ ] 1-hour delta uses "since HH:00" semantics.
- [ ] Winter/summer status logic preserves success/info/warning branches.
- [ ] Historical-band intent preserved when available.

### Kitty Comfort Logic
- [ ] Uses temperature range, wind threshold, and rain/snow checks.
- [ ] Wind check uses max(speed, gust) where data exists.
- [ ] Overall + per-condition explanation is shown.

### Wind, Precip, AQI, Brightness
- [ ] Wind: banner + speed delta + direction + fastest + gust + chart intent.
- [ ] Precip: recently boolean uses observed hours + total + now probability/humidity + chart intent.
- [ ] AQI: current/high/low + interpretation + chart intent + pollutant missing-value semantics.
- [ ] Brightness: sunrise/sunset/daylight deltas + peak UV interpretation + UV/cloud dual-axis intent.

### Transparency and Reliability
- [ ] Data-source panel explains provider roles and blended-model caveats.
- [ ] Refresh cadence context is represented.
- [ ] Fallback messaging distinguishes outage vs block vs cooldown (or approved documented simplification).

## Traceability Map

### Active Parity Chain
| Scope | Issue | PR Evidence |
|---|---|---|
| Phase C umbrella | #94 | #99, #100, #101 |
| Follow-up parity umbrella | #102 | #108, successors |
| Shell/layout parity | #103 | #108 |
| Section formatting parity | #104 | TBD |
| Chart-like treatment parity | #105 | TBD |
| Artifact refresh | #106 | TBD |
| Final signoff and closure | #107 | TBD |

### Feature Lineage (selected)
| Feature | Issue(s) | PR(s) |
|---|---|---|
| Real vs Feels Like | #1 | legacy chain |
| Sunrise/Sunset/Brightness | #2 | #88 |
| Kitty comfort and wind cutoff | #3, #67 | #61, #87 |
| Precipitation behavior and visuals | #4, #41, #83 | #42, #84, #85 |
| Wind analytics and resilience | #25, #32 | #46 + related chain |
| AQI and pollutants | #7 | #65 |
| Guardrails and fallback hardening | #22, #30, #34, #44, #45, #50, #52, #55, #57, #58, #66, #70 | #31, #35, #49, #51, #53, #54, #56, #59, #60, #71, #72, #78 |

## Acceptance Gate Wording
Before closing #102:
1. Fill parity matrix in `docs/verification/rust-parity-pass-fail-matrix-template.md`.
2. Every P0 item must be PASS or PASS with approved deviation.
3. Any deviation must include rationale, approver, and follow-up issue link.
4. Verification artifacts must include desktop and mobile parity evidence.
5. Link final evidence in #107 closure summary.

## Current Status Snapshot
- Shell/layout parity: in progress via #103 / PR #108.
- Remaining high-priority work: controls parity, kitty/seasonal status parity, chart semantics parity, transparency/fallback messaging parity.