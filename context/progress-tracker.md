# Progress Tracker — `dpx_logistics`

## Current Phase
`T-001` — Spec `001-phase1` approved (`Spec Approved`). Waiting for `T-002` instruction.

## Current Goal
Hold before `P0` / `T-002` until Bijay gives the `T-002` instruction.

## Completed
- `T-001` working documents created:
  - `AGENTS.md`
  - `context/architecture.md`
  - `context/code-standards.md`
  - `context/runbook.md`
  - `context/customization-log.md`
  - `context/progress-tracker.md`
  - `docs/PRD.md`
  - `docs/specs/001-phase1/spec.md`
  - `docs/tickets/INDEX.md`

- `docs/specs/001-phase1/spec.md` approved (`Spec Approved`).

## In Progress
- None (waiting for `T-002` instruction from Bijay).

## Next Up
- `P0` Scaffold (`T-002`, awaiting instruction): app skeleton, `DPX Settings`, role profile fixture import on install, Docker wiring, `dpx` helper script, installed on `frontend`, test runner works.

## Open Questions
- **Frappe version mismatch:** Stated target is `15.111.1`, while installed `apps/frappe/frappe/__init__.py` reports `15.130.1` (`docs/SPEC.md` also listed older `erpnext 15.111.0` and `hrms 15.61.0`). Confirm `docs/specs/001-phase1/spec.md` should standardize on the installed container versions (`frappe 15.130.1`, `erpnext 15.129.0`, `hrms 15.64.12`, `nepal_compliance 0.2.0`).
- **Existing `docs/SPEC.md`:** Should `docs/SPEC.md` remain as legacy draft or be removed/archived?
- **`Expense Claim` `approval_status` on auto-submit within limit:** Verified `ExpenseClaim.on_submit()` (`apps/hrms/hrms/hr/doctype/expense_claim/expense_claim.py`) throws if `approval_status == "Draft"` and `before_submit()` checks `HR Settings.prevent_self_expense_approval`. Confirm before P4.
- **Image rebuild vs. bind-mount:** Open decision in `docs/specs/001-phase1/spec.md` (`### Open Decisions`).
- **Expense category restriction per branch:** Child table or `Link`. Decide in P4.
- **Unverified `dpnex` -> `dpx` details (`branch_provisioner.py`, Tigg CSV headers):** `dpx_logistics` app code and real Tigg CSV exports do not exist yet.

## Architecture Decisions
- See `context/architecture.md` (Decisions table) and `docs/specs/001-phase1/spec.md`.

## Session Notes
- `2026-12-13`: `T-001` documentation-only setup completed. Verified container stack (`frappe_docker-backend-1`, `dpx-express:apps`) and `frappe_docker`/`dpx-deploy` layout via read-only inspection. No application code written, no `bench`/DB commands run, no `git` commands run.
- `2026-12-13`: Added multi-app rules (`dpx_logistics` as core app; future feature apps in separate repos via `required_apps`, added via ticket in `apps-base.json` with new image tag) to `AGENTS.md`, `context/architecture.md`, `context/code-standards.md`, and `context/runbook.md`.
- `2026-12-13`: Added `PRD Changes` rules to `docs/PRD.md`, `AGENTS.md`, and `context/architecture.md`.
- `2026-12-13`: `docs/specs/001-phase1/spec.md` revised and approved by Bijay (`Spec Approved`). Waiting for `T-002` instruction; no `T-002` build work started.
