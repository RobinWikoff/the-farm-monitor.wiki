# Process Preferences and Issue SOP

## Purpose
Capture practical contributor process preferences, issue templates, and implementation SOPs.

## Terminal Context Protocol
Use these exact terms in setup/troubleshooting instructions:
- VS Code Terminal: terminal inside this repository workspace.
- Pi SSH via PC Terminal: terminal session where the PC is SSH'ed into the Raspberry Pi.

## Command Formatting Protocol
- All runnable commands must be provided in fenced code blocks for copy/paste.
- Default to one command per step unless explicitly batching commands.
- Multi-command steps must still be directly pasteable as-is.
- Avoid wrapped/incomplete fragments in prose for runnable commands.
- Never place runnable commands in plain prose.
- Always use a language-tagged fence (```bash).
- Keep each step as a single copy/paste block; do not split one command across multiple messages.
- If a command is long, keep it on one line or use explicit shell continuations that remain pasteable.
- Prefix each step with required terminal context line: "Run in VS Code Terminal:" or "Run in Pi SSH via PC Terminal:".

When a step includes rebooting the Pi, instructions must include explicit reconnect commands.
Required reconnect command format:
```bash
ssh robinwikoff@farm-monitor-pi.local
```
Fallback (if local hostname fails):
```bash
ssh robinwikoff@<pi-ip>
```

## Local Environment Transfer Notes

### Gitignored runtime content
| Path / Pattern | Purpose |
|---|---|
| `__pycache__/` | Python bytecode cache |
| `.pytest_cache/` | Pytest cache |
| `.env` and `.env.*` (except `.env.example`) | Local environment files |
| `.streamlit/secrets.toml` | Local secrets |
| `.streamlit/hist_cache/` | Cached weather history |
| `.streamlit/guardrails/` | Runtime API guardrail state |

### Transfer process between environments
1. On source machine:
```bash
tar -czf ignored-files-transfer.tar.gz \
  .env \
  .streamlit/secrets.toml \
  .streamlit/hist_cache/ \
  .streamlit/guardrails/
```
2. Transfer archive.
3. Verify contents:
```bash
tar -tzf ignored-files-transfer.tar.gz | grep -v '^\.venv/' | grep -v '__pycache__'
```
4. Extract needed files:
```bash
tar -xzf ignored-files-transfer.tar.gz \
  .env \
  .streamlit/secrets.toml \
  .streamlit/hist_cache/ \
  .streamlit/guardrails/
```
5. Delete archive:
```bash
rm ignored-files-transfer.tar.gz
```
6. Recreate venv if needed:
```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
```
7. Smoke check:
```bash
.venv/bin/pytest --tb=short -q
```

## Issue Templates

### Type 1: P1 Production Bug
Use for user-visible outage.

```markdown
Title: P1 <Short Description of Outage>

## Summary
[One paragraph: what is broken and urgency.]

## Impact
- [Visible symptom]
- [Failure mode]
- [Scope]

## What Happened
[Triggering condition]

## Root Cause
[Technical cause]

## Resolution Implemented
- [Change]
- [Defensive behavior]

## Verification
- Tests passed: [list]
- Result: [N] passed
- Notes: [if any]

## Severity / Priority
- Priority: P1
- Rationale: [why P1]

## Follow-up
- [Optional follow-up]
```

### Type 2: Bug (non-P1)
```markdown
Title: Bug: <Short Description>

## Describe the bug
[Description]

## To Reproduce
1. [Step]
2. [Step]
3. [Step]

## Expected behavior
[Expected]

## Screenshots
[Optional]

## Environment
- Branch: [branch]
- OS: [OS]
- Browser: [browser]

## Additional context
[Context]

## Acceptance Criteria
- [Condition]
- [Condition]
```

### Type 3: UI Improvement / Enhancement
```markdown
Title: UI Improvement: <Short Description>

## Describe the improvement
[Description]

## Current Behavior
- [Now]

## Expected Behavior
- [After]

## Acceptance Criteria
- [Outcome]
- [Scope]

## Additional context
- Branch: [branch]
- Applies to: [desktop/mobile/both]
```

### Type 4: Feature Request / New Section
```markdown
Title: Feature: <Short Description>

## Summary
[What and why]

## Details
- [Behavior]
- [UI element]
- [Source]
- [Variants]

## Open Questions
- [Question]

## Acceptance Criteria
- [Visible in dashboard]
- [Data correctness]
- [UI quality]
- [Desktop/mobile]
```

### Type 5: Architecture / Evaluation
```markdown
Title: <System Name> Compatibility Evaluation and Plan

## Goal
[Goal]

## Context
[Context and links]

## Phase 1 Deliverables (This Issue)
1. [Deliverable]
2. [Deliverable]
3. [Plan with criteria]
4. [Follow-up issues]

## Current Stack Snapshot
- Language/runtime: Python 3.x / Streamlit
- Tests: pytest

## Acceptance Criteria
- [Document/ADR produced]
- [Follow-up issues linked]
- [Decision recorded]
```

## SOP: Opening a New Issue
1. Choose issue type.
2. Copy template and fill all fields.
3. Follow title conventions (`P1`, `Bug:`, `UI Improvement:`, `Feature:`).
4. Apply labels per repo conventions.
5. Link related issues/PRs/docs for traceability.
6. Split large initiatives into child issues.
7. Use `Closes #N` or `Fixes #N` in commit/PR text when applicable.
8. Request issue drafts from Copilot in fenced markdown when using AI assistance.

## SOP: Implementing an Issue / Feature
1. Create a branch (`feature/...`, `fix/...`, `chore/...`).
2. Implement scoped changes.
3. Run tests locally:
```bash
.venv/bin/pytest tests/test_core_logic.py tests/test_guardrail_config_sanity.py tests/test_integration_live_api.py -q -m "not live_api"
```
4. Review UI:
```bash
.venv/bin/streamlit run app.py
```
5. Lint/format check:
```bash
.venv/bin/ruff check app.py && .venv/bin/ruff format --check app.py
```
6. Commit with descriptive message and issue reference.
7. Push and open PR against `main`.
8. For UI-impacting work, publish a UI Review Handoff package (required, format below).
9. Merge only after CI checks pass.

## SOP: UI Review Handoff Package (Required for UI Changes)
Post this package in PR or issue comments whenever a change affects user-visible UI.

Gate rule:
- Before requesting user review, maintainer must complete and include a self-check evidence block confirming the UI is actually visible and changed as intended.

Required fields:
1. `Review URL(s)`
- Exact route(s) to open for review.

2. `Run Command(s)`
- Copy/paste command(s) to start the relevant UI surface.

3. `Scope References`
- Issue and PR links for the change under review.

4. `What Changed`
- Short bullet list of user-visible UI changes (no internal refactor detail).

5. `Review Checklist`
- Concrete pass/fail checks reviewer can execute quickly.

6. `Deferred Differences`
- Any intentional out-of-scope differences still remaining.

7. `Maintainer Self-Check Evidence`
- Screenshot or captured page evidence from the live route.
- One command/output proving the expected UI content is served.
- One short note confirming visual elements are visible (not only present in markup).

8. `Maintainer Final Gate Statement`
- Required literal line before requesting user review: `OK everything is good for UI review.`
- May only be used after maintainer confirms no unresolved P0/P1 parity gaps for the scoped issue.

Template:
```markdown
## UI Review Handoff
### Review URL(s)
- <url>

### Run Command(s)
- <command>

### Scope References
- Issue: <link>
- PR: <link>

### What Changed
- <user-visible change>

### Review Checklist
- [ ] <check>

### Deferred Differences
- <intentional gap>

### Maintainer Self-Check Evidence
- <screenshot/link>
- <dom/content probe>
- <visual assertion>

### Maintainer Final Gate Statement
- OK everything is good for UI review.
```

## Notes
- For UOR-specific evaluation patterns, use the docs under [`docs/archive/2026-05-academic-archive-pass/uor/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/archive/2026-05-academic-archive-pass/uor) as engineering source material and summarize approved outcomes in wiki pages.
