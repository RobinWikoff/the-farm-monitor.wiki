# Rust Parity and Acceptance Criteria

## Purpose
This page defines the canonical parity baseline for Rust dashboard migration and closeout.

Primary model-spec source for active work: [[Model-Specification]].

It consolidates:
- feature requirements,
- parity constraints,
- docs and wiki architecture context,
- issue and PR traceability evidence.

## Source of Truth Order
1. Rust dashboard behavior (live at farm.robinwikoff.com) — `app.py` is historical reference only (decommissioned 2026-06-25)
2. `Dashboard-Feature-Requirements-and-Logic`
3. `Model-Specification`
4. this wiki page (detailed parity baseline, taxonomy, and traceability)
5. parity issue chain ([#94](https://github.com/RobinWikoff/the-farm-monitor/issues/94), [#102](https://github.com/RobinWikoff/the-farm-monitor/issues/102), [#103](https://github.com/RobinWikoff/the-farm-monitor/issues/103), [#104](https://github.com/RobinWikoff/the-farm-monitor/issues/104), [#105](https://github.com/RobinWikoff/the-farm-monitor/issues/105), [#120](https://github.com/RobinWikoff/the-farm-monitor/issues/120), [#122](https://github.com/RobinWikoff/the-farm-monitor/issues/122), [#106](https://github.com/RobinWikoff/the-farm-monitor/issues/106), [#107](https://github.com/RobinWikoff/the-farm-monitor/issues/107)) and related PRs ([#99](https://github.com/RobinWikoff/the-farm-monitor/pull/99), [#100](https://github.com/RobinWikoff/the-farm-monitor/pull/100), [#101](https://github.com/RobinWikoff/the-farm-monitor/pull/101), [#112](https://github.com/RobinWikoff/the-farm-monitor/pull/112), [#116](https://github.com/RobinWikoff/the-farm-monitor/pull/116), [#117](https://github.com/RobinWikoff/the-farm-monitor/pull/117), [#118](https://github.com/RobinWikoff/the-farm-monitor/pull/118), [#119](https://github.com/RobinWikoff/the-farm-monitor/pull/119), [#121](https://github.com/RobinWikoff/the-farm-monitor/pull/121); [#108](https://github.com/RobinWikoff/the-farm-monitor/pull/108) retained as superseded/stale traceability context)
6. [`docs/rust-phase-c-ui-parity-checklist.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/rust-phase-c-ui-parity-checklist.md) (engineering snapshot; merged here for review)

## Consolidation Note
This wiki page is the canonical parity reference for reviews and signoff.
If [`docs/rust-phase-c-ui-parity-checklist.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/rust-phase-c-ui-parity-checklist.md) diverges from this page, update the wiki page first and then reconcile the in-repo checklist.

## Current User Interface Layout and Requirements

This is the required top-to-bottom UI flow for parity reviews.

### 1) Header and Context
- Title heading: The Farm: How's the Weather?
- Location and local time line: Loveland, CO | HH:MM:SS
- Kitty Comfort Threshold summary banner.
- Kitty banner requirement: include overall comfort status plus per-condition status for Temp and Wind.
- Kitty banner requirement: Temp status compares current temperature against built-in comfort bounds; Wind status compares current wind against Kitty Wind Cutoff from Controls.
- Kitty banner wording requirement: use Streamlit-equivalent phrasing semantics for temp and wind status lines (Good Temperature/Brr too cold/Too hot and Not too windy/Too windy).

### 2) Temperature and Seasonal Status Section
- Required content order: summary metrics, seasonal status banner, chart, legend/caption.
- Required summary metrics order: Temp Now, Hourly Change, Today's High (selected temp type), Today's Low (selected temp type).
- Required behavior: Feels Like vs Actual selection must drive metrics and chart values.

### 3) Wind Section
- Required content order: wind summary banner/metrics, chart, legend/caption.
- Required metric fields: Wind Speed Now, Wind Direction, Today's Fastest Wind, Today's Strongest Gust.
- Required behavior: wind cutoff logic must use the Kitty Wind Cutoff value from the Controls section.
- Wind banner requirement: include fastest-forecast wind summary with `at HH:00` context and cutoff warning semantics.
- Strongest gust requirement: include time context (`at HH:00`) matching fastest-wind time treatment.

### 4) Precipitation Section (Rain/Snow)
- Required content order: summary metrics, chart, legend/caption.
- Required metric fields: Rain or Snow Recently?, Total Accumulation So Far Today, Forecasted Precipitation Now %, Relative Humidity Now %.
- Required behavior: Recently? must be based on observed-hours logic, not current hour only.

### 5) Air Quality Section
- Required content order: summary metrics, chart, legend/caption, pollutant breakdown table.
- Required metric fields: Current AQI, Highest AQI Today, Lowest AQI Today.
- Required behavior: include AQI interpretation and missing-value semantics for pollutant fields.

### 6) Sunrise / Sunset / Brightness Section
- Required content order: summary metrics, brightness chart, UV/cloud legend semantics.
- Required metric fields: Sunrise, Sunset, Daylight Today, Peak UV Index Today.
- Banner has: Sunrise, Sunset, Daylight Today, Peak UV Index Today.
- Sunrise/Sunset delta wording requirement: use `(+Xm from yesterday)` phrasing.
- Required UV behavior: Peak UV Index Today should include interpretation text and optional peak-hour context when available.

### 7) Data Sources Section
- Required content order: provider/source transparency content with explanatory details.
- Required behavior: include provider role context, blended-model caveats, and refresh-cadence context.

### 8) Controls Section (final section)
- Required controls: Monitoring Mode selector (Winter (Warming Focus) vs Summer (Cooling Focus)), Temperature Type selector (Feels Like vs Actual), Kitty Wind Cutoff (mph), and Apply action.
- Required behavior: all controls are functional and update dependent metrics/status/chart outputs.
- Required placement: Controls section appears after Data Sources as the final section in the vertical flow.

### Cross-Section Presentation Rule
- Every chart-driven section must include:
- a summary banner/metric strip,
- a primary chart,
- and explicit legend/caption semantics.

### Single-Column Layout Rule
- Section cards must remain stacked as a single vertical column on desktop and mobile.
- Side-by-side section cards are not allowed for parity signoff.

### Chart Mark Parity Rule
- Rust charts must replicate production mark intent (line and area semantics), not only placeholder bar blocks.
- Required minimum semantics:
- Actual segment visually distinct from forecast segment (solid vs dashed).
- Current-hour marker and key high/low or peak callouts where production provides them.
- Wind gust overlay retained as a distinct visual layer.
- Brightness section keeps UV line plus cloud area with independent dual-axis semantics.

## Constraint Taxonomy

### P0 (must pass before [#102](https://github.com/RobinWikoff/the-farm-monitor/issues/102) close)
- Control parity: monitoring mode, temperature type, kitty wind cutoff, runtime/profile context, and controls-section placement.
- Section flow parity: header/context, temperature, wind, precipitation, AQI, brightness, data sources, controls.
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
- [ ] Controls are rendered as a dedicated Controls section card.
- [ ] Controls section appears after Data Sources (final section).
- [ ] Settings controls are interactive and update dependent outputs without code edits.

### Temperature and Seasonal Logic
- [ ] Feels Like/Actual switch drives metrics and chart.
- [ ] Temperature summary order is: Now, Hourly Change, High(selected type), Low(selected type).
- [ ] High/Low labels explicitly include selected temperature type (Actual or Feels Like).
- [ ] 1-hour delta uses "since HH:00" semantics.
- [ ] Winter/summer status logic preserves success/info/warning branches.
- [ ] Historical-band intent preserved when available.

### Kitty Comfort Logic
- [ ] Uses temperature range, wind threshold, and rain/snow checks.
- [ ] Wind check uses max(speed, gust) where data exists.
- [ ] Overall + per-condition explanation is shown.
- [ ] Temp status explicitly compares current value vs built-in comfort threshold bounds.
- [ ] Wind status explicitly compares current value vs Kitty Wind Cutoff value from Controls.
- [ ] Temp/wind status wording follows Streamlit-equivalent phrase semantics.

### Wind, Precip, AQI, Brightness
- [ ] Wind: banner + speed delta + direction + fastest + gust + chart intent.
- [ ] Wind banner mirrors fastest-forecast wording semantics and cutoff warning behavior.
- [ ] Strongest gust includes time context (`at HH:00`).
- [ ] Precip: recently boolean uses observed hours + total + now probability/humidity + chart intent.
- [ ] AQI: current/high/low + interpretation + chart intent + pollutant missing-value semantics.
- [ ] Brightness: sunrise/sunset/daylight deltas + peak UV interpretation + UV/cloud dual-axis intent.
- [ ] Sunrise/Sunset deltas use `from yesterday` wording.
- [ ] Wind/AQI/Precip/Brightness use production-like line/area mark semantics with actual-vs-forecast distinction.

### Transparency and Reliability
- [ ] Data-source panel explains provider roles and blended-model caveats.
- [ ] Refresh cadence context is represented.
- [ ] Fallback messaging distinguishes outage vs block vs cooldown (or approved documented simplification).

## Traceability Map

### Active Parity Chain
| Scope | Issue | PR Evidence |
|---|---|---|
| Phase C umbrella | [#94](https://github.com/RobinWikoff/the-farm-monitor/issues/94) | [#99](https://github.com/RobinWikoff/the-farm-monitor/pull/99), [#100](https://github.com/RobinWikoff/the-farm-monitor/pull/100), [#101](https://github.com/RobinWikoff/the-farm-monitor/pull/101) |
| Follow-up parity umbrella | [#102](https://github.com/RobinWikoff/the-farm-monitor/issues/102) | [#112](https://github.com/RobinWikoff/the-farm-monitor/pull/112), [#116](https://github.com/RobinWikoff/the-farm-monitor/pull/116), [#117](https://github.com/RobinWikoff/the-farm-monitor/pull/117), [#108](https://github.com/RobinWikoff/the-farm-monitor/pull/108) superseded |
| Shell/layout parity (closed) | [#103](https://github.com/RobinWikoff/the-farm-monitor/issues/103) | [#112](https://github.com/RobinWikoff/the-farm-monitor/pull/112) (supersedes [#108](https://github.com/RobinWikoff/the-farm-monitor/pull/108)) |
| Section formatting parity (closed) | [#104](https://github.com/RobinWikoff/the-farm-monitor/issues/104) | [#116](https://github.com/RobinWikoff/the-farm-monitor/pull/116) |
| Chart-like treatment parity (closed) | [#105](https://github.com/RobinWikoff/the-farm-monitor/issues/105) | [#117](https://github.com/RobinWikoff/the-farm-monitor/pull/117) |
| Production chart-mark + settings parity hardening (closed) | [#120](https://github.com/RobinWikoff/the-farm-monitor/issues/120) | [#121](https://github.com/RobinWikoff/the-farm-monitor/pull/121) |
| Chart parity UX fidelity follow-up (active) | [#122](https://github.com/RobinWikoff/the-farm-monitor/issues/122) | TBD |
| Artifact refresh | [#106](https://github.com/RobinWikoff/the-farm-monitor/issues/106) | TBD |
| Final signoff and closure | [#107](https://github.com/RobinWikoff/the-farm-monitor/issues/107) | TBD |

### Feature Lineage (selected)
| Feature | Issue(s) | PR(s) |
|---|---|---|
| Real vs Feels Like | [#1](https://github.com/RobinWikoff/the-farm-monitor/issues/1) | legacy chain |
| Sunrise/Sunset/Brightness | [#2](https://github.com/RobinWikoff/the-farm-monitor/issues/2) | [#88](https://github.com/RobinWikoff/the-farm-monitor/pull/88) |
| Kitty comfort and wind cutoff | [#3](https://github.com/RobinWikoff/the-farm-monitor/issues/3), [#67](https://github.com/RobinWikoff/the-farm-monitor/issues/67) | [#61](https://github.com/RobinWikoff/the-farm-monitor/pull/61), [#87](https://github.com/RobinWikoff/the-farm-monitor/pull/87) |
| Precipitation behavior and visuals | [#4](https://github.com/RobinWikoff/the-farm-monitor/issues/4), [#41](https://github.com/RobinWikoff/the-farm-monitor/issues/41), [#83](https://github.com/RobinWikoff/the-farm-monitor/issues/83) | [#42](https://github.com/RobinWikoff/the-farm-monitor/pull/42), [#84](https://github.com/RobinWikoff/the-farm-monitor/pull/84), [#85](https://github.com/RobinWikoff/the-farm-monitor/pull/85) |
| Wind analytics and resilience | [#25](https://github.com/RobinWikoff/the-farm-monitor/issues/25), [#32](https://github.com/RobinWikoff/the-farm-monitor/issues/32) | [#46](https://github.com/RobinWikoff/the-farm-monitor/pull/46) + related chain |
| AQI and pollutants | [#7](https://github.com/RobinWikoff/the-farm-monitor/issues/7) | [#65](https://github.com/RobinWikoff/the-farm-monitor/pull/65) |
| Guardrails and fallback hardening | [#22](https://github.com/RobinWikoff/the-farm-monitor/issues/22), [#30](https://github.com/RobinWikoff/the-farm-monitor/issues/30), [#34](https://github.com/RobinWikoff/the-farm-monitor/issues/34), [#44](https://github.com/RobinWikoff/the-farm-monitor/issues/44), [#45](https://github.com/RobinWikoff/the-farm-monitor/issues/45), [#50](https://github.com/RobinWikoff/the-farm-monitor/issues/50), [#52](https://github.com/RobinWikoff/the-farm-monitor/issues/52), [#55](https://github.com/RobinWikoff/the-farm-monitor/issues/55), [#57](https://github.com/RobinWikoff/the-farm-monitor/issues/57), [#58](https://github.com/RobinWikoff/the-farm-monitor/issues/58), [#66](https://github.com/RobinWikoff/the-farm-monitor/issues/66), [#70](https://github.com/RobinWikoff/the-farm-monitor/issues/70) | [#31](https://github.com/RobinWikoff/the-farm-monitor/pull/31), [#35](https://github.com/RobinWikoff/the-farm-monitor/pull/35), [#49](https://github.com/RobinWikoff/the-farm-monitor/pull/49), [#51](https://github.com/RobinWikoff/the-farm-monitor/pull/51), [#53](https://github.com/RobinWikoff/the-farm-monitor/pull/53), [#54](https://github.com/RobinWikoff/the-farm-monitor/pull/54), [#56](https://github.com/RobinWikoff/the-farm-monitor/pull/56), [#59](https://github.com/RobinWikoff/the-farm-monitor/pull/59), [#60](https://github.com/RobinWikoff/the-farm-monitor/pull/60), [#71](https://github.com/RobinWikoff/the-farm-monitor/pull/71), [#72](https://github.com/RobinWikoff/the-farm-monitor/pull/72), [#78](https://github.com/RobinWikoff/the-farm-monitor/pull/78) |

### Chart and Layout Engineering Lineage (explicit)

This section captures the specific chart and layout engineering work that drove current parity expectations.

| Engineering topic | Evidence issue(s) | Evidence PR(s) | Why it matters for parity |
|---|---|---|---|
| Hourly x-axis correctness (no half-hour drift) | [#69](https://github.com/RobinWikoff/the-farm-monitor/issues/69) | [#85](https://github.com/RobinWikoff/the-farm-monitor/pull/85) | Enforces clean hourly ticks and label alignment, preventing misleading granularity in precipitation visuals. |
| Forecast segment continuity with actual data | [#69](https://github.com/RobinWikoff/the-farm-monitor/issues/69) | [#85](https://github.com/RobinWikoff/the-farm-monitor/pull/85) | Adds explicit forecast segment and bridge point so forecast bars/lines visually connect to actual at the current-hour transition. |
| Precipitation "recently" summary correctness | [#83](https://github.com/RobinWikoff/the-farm-monitor/issues/83) | [#84](https://github.com/RobinWikoff/the-farm-monitor/pull/84), [#85](https://github.com/RobinWikoff/the-farm-monitor/pull/85) | Ensures "Rain or Snow Recently?" reflects observed-hours behavior, not only current hour state. |
| UV/Brightness axis tuning and readability evolution | [#2](https://github.com/RobinWikoff/the-farm-monitor/issues/2), [#89](https://github.com/RobinWikoff/the-farm-monitor/issues/89) | [#88](https://github.com/RobinWikoff/the-farm-monitor/pull/88) | Establishes brightness-section axis treatment as a first-class parity area (including historical scaling discussions). |
| Rust section-level chart-semantics migration target | [#94](https://github.com/RobinWikoff/the-farm-monitor/issues/94), [#102](https://github.com/RobinWikoff/the-farm-monitor/issues/102), [#105](https://github.com/RobinWikoff/the-farm-monitor/issues/105) | [#101](https://github.com/RobinWikoff/the-farm-monitor/pull/101), [#112](https://github.com/RobinWikoff/the-farm-monitor/pull/112), [#116](https://github.com/RobinWikoff/the-farm-monitor/pull/116), [#117](https://github.com/RobinWikoff/the-farm-monitor/pull/117) | Keeps observed-vs-forecast semantics, legends, and section hierarchy tied to parity acceptance, not cosmetic similarity alone. |

#### Practical parity implication
- Any Rust parity review must verify axis settings, actual-to-forecast transition behavior, and section-level chart semantics as behavior requirements.
- A shell-only match is not sufficient when these chart-engineering invariants are missing.

### Banner Logic and Messaging Lineage (explicit)

Yes, banners are part of parity. They are treated as decision overlays that sit on top of chart/metric interpretation, not optional decorative text.

| Banner topic | Evidence issue(s) | Evidence PR(s) | Parity requirement impact |
|---|---|---|---|
| Seasonal status banner behavior (success/info/warning wording and threshold logic) | [#17](https://github.com/RobinWikoff/the-farm-monitor/issues/17) | [#24](https://github.com/RobinWikoff/the-farm-monitor/pull/24) | Rust parity must preserve branch outcomes and user-facing status intent for warming/cooling modes. |
| Kitty comfort banner logic | [#3](https://github.com/RobinWikoff/the-farm-monitor/issues/3) | [#61](https://github.com/RobinWikoff/the-farm-monitor/pull/61) | Rust parity must preserve overall pass/fail plus per-condition explanation (temp/wind/precip). |
| Wind cutoff messaging coupling to banner outcomes | [#67](https://github.com/RobinWikoff/the-farm-monitor/issues/67) | [#87](https://github.com/RobinWikoff/the-farm-monitor/pull/87) | Banner outcomes must reflect configured wind cutoff and remain consistent with wind metrics. |
| UV/Brightness summary banner metrics and interpretation | [#2](https://github.com/RobinWikoff/the-farm-monitor/issues/2), [#89](https://github.com/RobinWikoff/the-farm-monitor/issues/89) | [#88](https://github.com/RobinWikoff/the-farm-monitor/pull/88) | Rust parity must preserve banner metric set (Sunrise, Sunset, Daylight Today, Peak UV Index Today) and UV interpretation semantics. |
| Rust migration parity chain for banner semantics | [#94](https://github.com/RobinWikoff/the-farm-monitor/issues/94), [#102](https://github.com/RobinWikoff/the-farm-monitor/issues/102), [#104](https://github.com/RobinWikoff/the-farm-monitor/issues/104), [#105](https://github.com/RobinWikoff/the-farm-monitor/issues/105) | [#101](https://github.com/RobinWikoff/the-farm-monitor/pull/101), [#112](https://github.com/RobinWikoff/the-farm-monitor/pull/112), [#116](https://github.com/RobinWikoff/the-farm-monitor/pull/116), [#117](https://github.com/RobinWikoff/the-farm-monitor/pull/117) | Banner behavior is in scope for parity closeout, not deferred as styling-only work. |

#### Banner capture in this page
- Constraint taxonomy already includes banner semantics under P0 (seasonal status and kitty comfort logic).
- Canonical checklist includes seasonal logic and kitty comfort checks as merge-gating parity items.
- This lineage table adds explicit historical evidence so banner behavior is traceable the same way axis and forecast-bridge work is traceable.

## Acceptance Gate Wording
Before closing [#102](https://github.com/RobinWikoff/the-farm-monitor/issues/102):
1. Fill parity matrix in [`docs/verification/rust-parity-pass-fail-matrix-template.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/verification/rust-parity-pass-fail-matrix-template.md).
2. Every P0 item must be PASS or PASS with approved deviation.
3. Any deviation must include rationale, approver, and follow-up issue link.
4. Verification artifacts must include desktop and mobile parity evidence.
5. Link final evidence in [#107](https://github.com/RobinWikoff/the-farm-monitor/issues/107) closure summary.

## Current Status Snapshot
- Shell/layout parity: closed (issue [#103](https://github.com/RobinWikoff/the-farm-monitor/issues/103)); delivered through merged parity work ([#112](https://github.com/RobinWikoff/the-farm-monitor/pull/112)).
- Section formatting parity: closed (issue [#104](https://github.com/RobinWikoff/the-farm-monitor/issues/104)) via [#116](https://github.com/RobinWikoff/the-farm-monitor/pull/116).
- Chart-like treatment parity: closed (issue [#105](https://github.com/RobinWikoff/the-farm-monitor/issues/105)) via [#117](https://github.com/RobinWikoff/the-farm-monitor/pull/117).
- Remaining high-priority work: [#122](https://github.com/RobinWikoff/the-farm-monitor/issues/122), then [#106](https://github.com/RobinWikoff/the-farm-monitor/issues/106) and [#107](https://github.com/RobinWikoff/the-farm-monitor/issues/107) under umbrella [#102](https://github.com/RobinWikoff/the-farm-monitor/issues/102).

## Engineering Snapshot from Local Checklist

This section preserves the engineering checklist previously tracked in [`docs/rust-phase-c-ui-parity-checklist.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/rust-phase-c-ui-parity-checklist.md).

### Section parity snapshot (historical)
- [x] Temperature Trend section rendered with hourly values.
- [x] Current Conditions section rendered with live-like current metrics.
- [x] Wind Outlook section rendered with observed/forecast split and trend metrics.
- [x] Precipitation section rendered with accumulation, probability, humidity, and hourly rows.
- [x] Air Quality section rendered with current/high/low AQI, interpretation, and pollutant breakdown.
- [x] Sunrise / Sunset / Brightness section rendered with timing metrics and UV/cloud dual-axis semantics.
- [x] Data Sources section rendered with source metadata and generated timestamp.

### Behavior parity notes (historical)
- [x] Observed vs forecast semantics are present for wind and AQI rows.
- [x] Legend and axis intent is represented for brightness (UV left-axis semantics, cloud right-axis semantics).
- [x] Hour-level trend/summary metrics are present for wind and AQI.

### Intentional deviations (historical)
- Rust dashboard uses server-rendered HTML tables and bar indicators rather than embedded Altair charts.
- Provider data for this migration phase was normalized/mock-backed while live provider parity was staged separately.
- Visual parity in this phase was behavior-first; exact chart styling and interactions were tracked as follow-up polish.

### Validation gates referenced in the snapshot
- `cargo fmt --all`
- `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- `cargo test --workspace --all-features`