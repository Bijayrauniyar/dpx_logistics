# PRD — DPX Express Multi-Branch ERP (`dpx_logistics`, Phase 1)

## PRD Change Rules
- `docs/PRD.md` changes only when scope, goals, non-goals, or success criteria change, and Bijay approves it.
- Feature detail goes in that feature's spec (`docs/specs/NNN-name/spec.md`), not in `docs/PRD.md`.
- A new app does not need a new PRD. It needs a spec that points to `docs/PRD.md` and the core spec (`docs/specs/001-phase1/spec.md`).

## Problem
DPX Express (Nepal) runs accounting and invoicing in Tigg, which does not support multi-branch operations well.

## Goal
Deliver one multi-branch ERP replacing Tigg for DPX Express, Phase 1, covering Head Office and multiple branches on a single Frappe/ERPNext/HRMS/`nepal_compliance` stack (`dpx_logistics`).

## Users
- **Head Office:** Cross-branch operational visibility and oversight.
- **Accountant:** Cross-branch accounting, petty cash replenishment, IRD/VAT compliance, and invoice cancellation (`Accounts Manager`).
- **Branch Manager:** Own-branch operations plus approvals for branch expense claims above the configured limit and branch HR approvals.
- **Branch Staff:** Own-branch invoicing, payments, petty cash claims within limit, light CRM, HR self/branch records, and branch reports (on desktop and 390px-wide phone screens).

Stakeholder: Bijay (developer and product owner; approves specs, demos, and commits).

## In Scope (Phase 1)
- Multi-branch onboarding and automated branch financial/warehouse provisioning
- Strict server-side and permission-based branch isolation
- Shared party ledgers and per-branch Cash, Bank, and Petty Cash accounts
- Sales Invoices, Returns/Credit Notes, Quotations, and bilingual English/Nepali Sales Invoice printing
- Petty cash and expense claims with configurable approval limit and Head Office replenishment
- HR and payroll via `hrms` and `nepal_compliance` (branch-isolated Employees, Attendance, Leave, Salary Slips)
- Light CRM using ERPNext built-in `Lead`, `Opportunity`, `Customer`, and `ToDo`/`Event`
- Standard accounting/VAT reports plus three branch-permission-enforced custom Script Reports
- Provisional Tigg CSV data migration and reconciliation
- Full Nepal statutory compliance via `nepal_compliance`

## Out of Scope (Phase 1)
- Courier, shipments, and COD operations
- Packing stock and product/stock item sales
- Custom inventory logic (standard Stock module with default settings only; non-stock service items)
- Branch dashboards
- WhatsApp or SMS reminders
- Biometric attendance
- Native mobile app
- Standalone `frappe/crm`
- Any edits to upstream `frappe`, `erpnext`, `hrms`, or `nepal_compliance`
- Production deployment (HTTPS, production secrets, automated offsite backups)

## Risks
- Upstream version drift across `frappe`, `erpnext`, `hrms`, and `nepal_compliance`
- MariaDB `11.8` is not yet listed as tested by Frappe
- Real Tigg export CSV formats are not yet available (provisional column schemas used until samples arrive)
- Branch isolation leaking through custom reports or unguarded APIs if server-side permission checks are missed
