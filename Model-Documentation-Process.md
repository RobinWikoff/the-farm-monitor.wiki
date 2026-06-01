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

## UI Review Handoff Standard
For any change that affects user-visible UI, maintainers must provide an explicit UI review handoff package before requesting signoff.

Maintainer self-verification is mandatory before asking reviewer signoff.

Required handoff content:
- Review target URL(s) and route(s) (example: Rust dashboard route).
- Exact run command(s) to launch the UI in local/dev environment.
- Branch/PR/issue references tied to the UI change.
- A concise "what changed" list focused on user-visible differences.
- A "what to verify" checklist for reviewer pass/fail decisions.
- Any intentional deferred differences that are out of scope for the current issue.
- Maintainer Evidence Pack:
	- screenshot(s) from the live route after restart/refresh,
	- one DOM/content probe (for key selector/text presence),
	- one visual assertion note (for example: chart bars visibly rendered, not just labels present).
- Maintainer Final Gate Statement:
	- Explicit statement: "OK everything is good for UI review." 
	- This statement is allowed only after the maintainer confirms no unresolved P0/P1 parity gaps for the scoped issue.

## Consolidated Reference Index

This index merges reference/process docs into one wiki-maintained map.

| In-Repo Reference | Wiki Page/Section to Keep in Sync | What Must Be Reflected in Wiki |
|---|---|---|
| [`docs/feature-requirements.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/feature-requirements.md) | `Dashboard-Feature-Requirements-and-Logic` | Behavior rules, section requirements, semantic logic |
| [`docs/rust-phase-c-ui-parity-checklist.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/rust-phase-c-ui-parity-checklist.md) | `Rust-Parity-and-Acceptance-Criteria` | Parity checklist status, known deviations, validation gates |
| [`docs/Model_documentation_process.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/Model_documentation_process.md) | `Model-Documentation-Process` | Wiki workflow, traceability expectations, C4 maintenance steps |
| [`docs/ProcessPreferencesNotes.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/ProcessPreferencesNotes.md) | `Process-Preferences-and-Issue-SOP` | Transfer/process SOPs used by maintainers |
| [`docs/ops.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/ops.md) | `Operations-Reference` | Secret handling, restore process, branch protection policy |
| [`docs/archive/2026-05-academic-archive-pass/c4/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/archive/2026-05-academic-archive-pass/c4) | `Academic-Archive` -> `Model-Architecture-and-Behavior` | Architecture narrative alignment with archived C4 source files |

## Standard Update Workflow
1. Open or update an issue describing documentation impact.
2. Update affected wiki pages first (or in the same commit set as code changes).
3. Sync any changed source docs into the corresponding wiki section listed in the index above.
4. Add or refresh validation, risk, and traceability references.
5. Link issue, PR, and evidence in the change log/traceability page.
6. If UI changed, include the UI review handoff package in issue/PR comments and summarize it in active parity pages when relevant.
7. Do not request user UI review until Maintainer Evidence Pack is completed and linked.
8. Do not request user UI review until the Maintainer Final Gate Statement is included.

## Academic Archive Maintenance Workflow
- C4/UOR source materials are archived in:
	- [`docs/archive/2026-05-academic-archive-pass/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/archive/2026-05-academic-archive-pass)
- Legacy C4 helper scripts are archived in:
	- [`scripts/archive/2026-05-academic-archive-pass/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/scripts/archive/2026-05-academic-archive-pass)
- If an implementation/parity decision requires archived material, promote only the required files back into the active working set and document that promotion in this page.
- Keep `Academic-Archive` links and archived source links synchronized after any archive movement.

## Security & Recovery Notes (Maintainer Summary)
- Secrets are never committed (`.env`, `.streamlit/secrets.toml`, and other ignored runtime files).
- Recovery baseline is: re-clone repo, rebuild environment, restore secrets, reconnect deployment.
- Branch protection and Actions approval gates are part of documentation governance because they protect evidence integrity.

## Review Checklist
- Core model questions 1-5 remain answered and current.
- Active working set pages are aligned with the current implementation/parity scope.
- Academic archive links resolve and point to the current archived locations.
- Evidence links resolve and are recent.
- Risks and mitigations have named owners.
- Change log includes issue, PR, and commit references.
- Reference index entries above still point to the correct wiki sections.
- UI-impacting changes include a complete UI review handoff package with runnable review instructions.

## Maintenance Rule
When any process/reference doc under [`docs/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs) is updated, this wiki page must be reviewed and updated if the change affects behavior, governance, or maintenance workflow.

## Notes on Methods

### Archived Files (2026-05 workflow cleanup)

The following files were archived because they are historical/draft artifacts and not part of the active dashboard/runtime workflows.

- `docs/chat_history/chat01.json` -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat01.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat01.json)
- `docs/chat_history/chat02.json` -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat02.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat02.json)
- `docs/chat_history/chat03.json` -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat03.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat03.json)
- `docs/chat_history/chat04.json` -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat04.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat04.json)
- `docs/chat_history/chat05.json` -> [`docs/archive/2026-05-workflow-cleanup/chat_history/chat05.json`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/chat_history/chat05.json)
- `docs/scientific-paper-draft.md` -> [`docs/archive/2026-05-workflow-cleanup/scientific-paper-draft.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/scientific-paper-draft.md)
- `docs/c4/wiki-page-2-c4-descriptions-draft.md` -> [`docs/archive/2026-05-workflow-cleanup/c4/wiki-page-2-c4-descriptions-draft.md`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/docs/archive/2026-05-workflow-cleanup/c4/wiki-page-2-c4-descriptions-draft.md)

### Archived Files (2026-05 academic archive pass)

The following files/directories were archived under the Academic Archive policy because they are not part of the active Rust parity implementation working set.

- `docs/c4/` -> [`docs/archive/2026-05-academic-archive-pass/c4/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/archive/2026-05-academic-archive-pass/c4)
- `docs/uor/` -> [`docs/archive/2026-05-academic-archive-pass/uor/`](https://github.com/RobinWikoff/the-farm-monitor/tree/main/docs/archive/2026-05-academic-archive-pass/uor)
- `scripts/c4_docs_workflow.sh` -> [`scripts/archive/2026-05-academic-archive-pass/c4_docs_workflow.sh`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/scripts/archive/2026-05-academic-archive-pass/c4_docs_workflow.sh)
- `scripts/c4_wiki_sync.sh` -> [`scripts/archive/2026-05-academic-archive-pass/c4_wiki_sync.sh`](https://github.com/RobinWikoff/the-farm-monitor/blob/main/scripts/archive/2026-05-academic-archive-pass/c4_wiki_sync.sh)

### Method Used

- Retained active workflow files (runtime code, tests, CI workflows, parity docs, and current process docs).
- Archived historical/draft materials rather than deleting them.
- Recorded archive moves here so future contributors can trace where prior materials were moved.
