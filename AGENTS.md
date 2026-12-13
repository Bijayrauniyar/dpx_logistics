# AGENTS.md — Entry Point for `dpx_logistics`

## Reading Order (Every Session)
1. `AGENTS.md`
2. `context/progress-tracker.md`
3. `docs/specs/001-phase1/spec.md` (and the active ticket file `docs/tickets/T-NNN.md`, if one exists)
4. `context/architecture.md`, `context/code-standards.md`, `context/runbook.md`, `context/customization-log.md`, as needed

## Hard Rules
- **NEVER** run `git` commands. Bijay commits and pushes.
- **NEVER** edit `erpnext`, `hrms`, `frappe`, or `nepal_compliance`. Extend only from `dpx_logistics`: hooks, `doc_events`, Custom Fields, Property Setters, Server Scripts, Client Scripts, fixtures, reports, print formats, tests.
- **NEVER** edit another DPX app's files. `dpx_logistics` is the core app (branches, roles, isolation, DPX reports); each future feature is its own Frappe app in its own repo (with its own spec, tickets, and tests), depending on `dpx_logistics` only via `required_apps` in `hooks.py`.
- **NEVER** edit `frappe_docker`, `dpx-deploy`, or `dpx-express-old` unless the ticket names them.
- **NEVER** print or commit secrets (`.env`, `secrets.env`, passwords).
- **NEVER** run a command that changes the database without showing it first and getting an explicit `"yes"`.
- **NEVER** use `override_doctype_class` on the DocTypes `nepal_compliance` owns (`Sales Invoice`, `Salary Structure`, `Salary Slip`, `Payroll Entry`, `Employee Benefit Claim`, `Leave Policy Assignment`). For `Item`, do not add Custom Fields or overrides unless the ticket names them, because `nepal_compliance` extends `Item`.
- **NEVER** create a new DocType except `DPX Settings` (Single). Anything else needs approval.
- **NEVER** create a `Role` per branch. Only four Role Profiles exist: `Branch Staff`, `Branch Manager`, `Head Office`, `Accountant`.
- **NEVER** add an app or dependency not listed in `docs/specs/001-phase1/spec.md`.
- **NEVER** refactor or "improve" anything the ticket did not mention.
- **NEVER** use the word "udhar". Use `"credit"`.

## Anti-Hallucination Rules
- Before using any Frappe or ERPNext API, DocType field, hook name, or method, verify it in the installed source inside the container (`grep` the `apps` folder). Do not rely on memory.
- Verify the installed version inside the container (`apps/<app>/<app>/__init__.py`, or `frappe/__init__.py` for Frappe) and cite it. Target versions are in `context/architecture.md`. If they differ, stop and ask.
- Cite the file path you verified against in your report.
- If you cannot verify something, write `UNVERIFIED` next to it and add an open question. Never present a guess as fact.
- Never claim a check passed unless you ran it and show the output.
- If a requirement is unclear or two documents disagree, stop and ask. Do not choose silently.

## Work Cycle
`to-do list -> ticket -> spec approved -> plan -> implement -> verify -> report`

Stop at the end of each phase and wait for Bijay.

## PRD Changes
- `docs/PRD.md` changes only when scope, goals, non-goals, or success criteria change, and Bijay approves it.
- Feature detail goes in that feature's spec (`docs/specs/NNN-name/spec.md`), not in `docs/PRD.md`.
- A new app does not need a new PRD. It needs a spec that points to `docs/PRD.md` and the core spec (`docs/specs/001-phase1/spec.md`).

## Ticket Lifecycle
- States: `Idea -> Spec Draft -> Spec Approved -> In Progress -> Verified -> Done`
- No code before `Spec Approved`.
- Only one ticket `In Progress` at a time.
- `Verified` = relevant tests pass in the container, and isolation tests pass if branch data changed.
- `Done` = Bijay accepts the demo. Then Bijay commits.
- Ticket IDs: `T-001`, `T-002`, and so on. Each ticket maps to one phase in `docs/specs/001-phase1/spec.md`.

## Report Format (End of Every Task or Phase)
(a) files changed  
(b) commands run and their results  
(c) decisions the spec did not cover  
(d) customization-log entries added  
(e) open questions  

Then **STOP**.
