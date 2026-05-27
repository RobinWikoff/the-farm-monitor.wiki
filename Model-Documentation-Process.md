# Model Documentation Process

## Purpose
Keep model documentation current, reviewable, and auditable, with the wiki as the primary documentation surface.

## Active Working Set Policy
For active Rust parity delivery, treat these pages as implementation-critical:
- `Model-Specification`
- `Rust-Parity-and-Acceptance-Criteria`
- `Dashboard-Feature-Requirements-and-Logic`
- `Operations-Reference`
- `Process-Preferences-and-Issue-SOP`

All other model narrative pages currently grouped under `Academic-Archive` are reference-only unless explicitly promoted back into the active set.

## Canonical Documentation Policy
- The wiki is the canonical narrative location for model behavior, parity criteria, and governance process.
- In-repo docs can exist for engineering workflows, but wiki pages must contain an equivalent summary and reference index.
- If a source doc changes model behavior/process expectations, update the linked wiki section in the same change window.

## Reference Linking Standard
- When referencing GitHub issues, pull requests, commits, source files, or external evidence, use clickable hyperlinks (not plain text IDs).
- In tables like Active Parity Chain, Feature Lineage, and evidence maps, every resolvable issue/PR reference should be a direct link.
- For in-repo source file references, prefer direct links to the canonical repository path.

## Consolidated Reference Index

This index merges reference/process docs into one wiki-maintained map.

| In-Repo Reference | Wiki Page/Section to Keep in Sync | What Must Be Reflected in Wiki |
|---|---|---|
| [`docs/feature-requirements.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/feature-requirements.md) | `Dashboard-Feature-Requirements-and-Logic` | Behavior rules, section requirements, semantic logic |
| [`docs/rust-phase-c-ui-parity-checklist.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/rust-phase-c-ui-parity-checklist.md) | `Rust-Parity-and-Acceptance-Criteria` | Parity checklist status, known deviations, validation gates |
| [`docs/Model_documentation_process.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/Model_documentation_process.md) | `Model-Documentation-Process` | Wiki workflow, traceability expectations, C4 maintenance steps |
| [`docs/ProcessPreferencesNotes.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/ProcessPreferencesNotes.md) | `Process-Preferences-and-Issue-SOP` | Transfer/process SOPs used by maintainers |
| [`docs/ops.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/ops.md) | `Operations-Reference` | Secret handling, restore process, branch protection policy |
| [`docs/c4/*.md`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/c4) | `Academic-Archive` -> `Model-Architecture-and-Behavior` | Architecture narrative alignment with archived C4 source files |

## Standard Update Workflow
1. Open or update an issue describing documentation impact.
2. Update affected wiki pages first (or in the same commit set as code changes).
3. Sync any changed source docs into the corresponding wiki section listed in the index above.
4. Add or refresh validation, risk, and traceability references.
5. Link issue, PR, and evidence in the change log/traceability page.

## C4 Maintenance Workflow
- Run: `./scripts/c4_docs_workflow.sh --range HEAD~1..HEAD`
- If architecture-relevant files changed, update [`docs/c4/*`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/c4) and then sync `Model-Architecture-and-Behavior` under Academic Archive.
- Promote C4 content back into the active working set only when it is needed for an in-flight implementation/parity decision.

## Security & Recovery Notes (Maintainer Summary)
- Secrets are never committed (`.env`, `.streamlit/secrets.toml`, and other ignored runtime files).
- Recovery baseline is: re-clone repo, rebuild environment, restore secrets, reconnect deployment.
- Branch protection and Actions approval gates are part of documentation governance because they protect evidence integrity.

## Review Checklist
- Core model questions 1-5 remain answered and current.
- C4 mapping sections are aligned with current implementation.
- Evidence links resolve and are recent.
- Risks and mitigations have named owners.
- Change log includes issue, PR, and commit references.
- Reference index entries above still point to the correct wiki sections.

## Maintenance Rule
When any process/reference doc under [`docs/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs) is updated, this wiki page must be reviewed and updated if the change affects behavior, governance, or maintenance workflow.

## Notes on Methods

### Archived Files (2026-05 workflow cleanup)

The following files were archived because they are historical/draft artifacts and not part of the active dashboard/runtime workflows.

- [`docs/chat_history/chat01.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/chat_history/chat01.json) -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat01.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat01.json)
- [`docs/chat_history/chat02.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/chat_history/chat02.json) -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat02.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat02.json)
- [`docs/chat_history/chat03.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/chat_history/chat03.json) -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat03.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat03.json)
- [`docs/chat_history/chat04.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/chat_history/chat04.json) -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat04.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat04.json)
- [`docs/chat_history/chat05.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/chat_history/chat05.json) -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat05.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat05.json)
- [`docs/scientific-paper-draft.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/scientific-paper-draft.md) -> [`docs/archive/2026-05-workflow-cleanup/scientific-paper-draft.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/scientific-paper-draft.md)
- [`docs/c4/wiki-page-2-c4-descriptions-draft.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/c4/wiki-page-2-c4-descriptions-draft.md) -> [`docs/archive/2026-05-workflow-cleanup/c4/wiki-page-2-c4-descriptions-draft.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/c4/wiki-page-2-c4-descriptions-draft.md)

### Archived Files (2026-05 academic archive pass)

The following files/directories were archived under the Academic Archive policy because they are not part of the active Rust parity implementation working set.

- [`docs/c4/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/c4) -> [`docs/archive/2026-05-academic-archive-pass/c4/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/archive/2026-05-academic-archive-pass/c4)
- [`docs/uor/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/uor) -> [`docs/archive/2026-05-academic-archive-pass/uor/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/archive/2026-05-academic-archive-pass/uor)
- [`scripts/c4_docs_workflow.sh`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/scripts/c4_docs_workflow.sh) -> [`scripts/archive/2026-05-academic-archive-pass/c4_docs_workflow.sh`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/scripts/archive/2026-05-academic-archive-pass/c4_docs_workflow.sh)
- [`scripts/c4_wiki_sync.sh`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/scripts/c4_wiki_sync.sh) -> [`scripts/archive/2026-05-academic-archive-pass/c4_wiki_sync.sh`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/scripts/archive/2026-05-academic-archive-pass/c4_wiki_sync.sh)

### Method Used

- Retained active workflow files (runtime code, tests, CI workflows, parity docs, C4 source diagrams, and current process docs).
- Archived historical/draft materials rather than deleting them.
- Recorded archive moves here so future contributors can trace where prior materials were moved.
