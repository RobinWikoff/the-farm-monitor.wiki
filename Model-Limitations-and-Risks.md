# Model Limitations and Risks

## Core Question 4: Where can it fail and what are the risks?
Potential limitations/risk areas:
- Data quality drift or missing sensor inputs
- Distribution shift across seasons/regions
- Latency or availability constraints in upstream systems
- Over-reliance on model output without operator review

## Risk Controls
- Input validation and fallback handling
- Alerting on performance degradation
- Human-in-the-loop review for high-impact decisions
- Documented rollback path to prior model versions

## Open Risk Register
Track active risks in GitHub issues with severity, owner, mitigation, and review date.
