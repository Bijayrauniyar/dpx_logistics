# Architecture — `dpx_logistics` (Phase 1)

## Stack
- **Frappe:** `15.111.1` target stated (branch `version-15`; installed container `apps/frappe/frappe/__init__.py` reports `15.130.1`)
- **ERPNext:** `15.129.0` (verified in `apps/erpnext/erpnext/__init__.py`)
- **HRMS:** `15.64.12` (verified in `apps/hrms/hrms/__init__.py`)
- **`nepal_compliance`:** `0.2.0` (tag `v0.2.0`; verified in `apps/nepal_compliance/nepal_compliance/__init__.py`)
- **MariaDB:** `11.8` (`mariadb:11.8`; Frappe does not yet list it as tested)
- **Redis:** `8.6` (`redis:8.6-alpine`)
- **Host / Platform:** Docker Desktop on macOS; images built as `linux/amd64`.

## Repo Boundaries
- `dpx_logistics`: core custom app (branches, roles, isolation, DPX reports). Own Git repo, GitHub remote.
- `dpx-deploy`: deployment config (`apps-base.json`, `port-override.yaml`, scripts). Own Git repo, local.
- `frappe_docker`: official Frappe recipe. Read only.
- `dpx-express-old`: previous setup. Stopped. Do not touch.

## Multiple Apps
- `dpx_logistics` is the core app: branches, roles, isolation, DPX reports.
- Each future feature is its own Frappe app in its own repo, with its own spec, tickets, and tests.
- A new app does not need a new PRD. It needs a spec (`docs/specs/NNN-name/spec.md`) that points to `docs/PRD.md` and the core spec (`docs/specs/001-phase1/spec.md`).
- A new app is added only through a ticket: create the repo, add it to `apps-base.json`, rebuild with a new tag, install on `frontend`.
- Apps depend on `dpx_logistics` only through `required_apps` in `hooks.py` (verified in `apps/frappe/frappe/installer.py#L287` and `apps/hrms/hrms/hooks.py#L7`). Never edit another DPX app's files.
- Upstream apps (`erpnext`, `hrms`, `nepal_compliance`) are never edited.

## Site Model
- One `Company` (`DPX Express`), many `Branch` records, all on site `frontend`.

## Services
`backend`, `frontend`, `websocket`, `scheduler` (disabled by default), `queue-short`, `queue-long`, `db`, `redis-cache`, `redis-queue`, `configurator` (runs once, then exits; normal).

## Storage
- Business data in MariaDB.
- Uploaded files through Frappe `File`.

## Branch Isolation
- `User Permission` on `Branch` and `Cost Center` (and `Warehouse` / `Account` as specified in `docs/specs/001-phase1/spec.md`).
- `Head Office` and `Accountant` Role Profiles have no branch restriction.
- `Accounting Dimension` `"Branch"` on accounting DocTypes (`apps/erpnext/erpnext/hooks.py` and `apps/hrms/hrms/hooks.py` `accounting_dimension_doctypes`, including `Expense Claim`, `Sales Invoice`, `Purchase Invoice`, `Payment Entry`, `GL Entry`, and `Journal Entry Account`).

## Invariants
- `nepal_compliance` numbering, cancel restriction (`Accounts Manager`-only in `apps/nepal_compliance/nepal_compliance/overrides/custom_sales_invoice.py`), QR code (`apps/nepal_compliance/nepal_compliance/qr_code.py`), and CBMS sync (`apps/nepal_compliance/nepal_compliance/cbms_api.py`) stay untouched.
- Phase 1 sells services only. Items are non-stock (`is_stock_item = 0`). Invoices do not move stock.
- Money uses NPR `Currency` fields.

## Decisions
| Decision | Reason |
| --- | --- |
| Rename app/symbol references from `dpnex` to `dpx` (`dpx_logistics`, `DPX Settings`, `dpx_bilingual_sales_invoice`) | Align with `dpx_logistics` repository and Phase 1 spec cleanup (pending Phase 1 spec approval). |
| Keep all custom code isolated in `dpx_logistics`; zero edits to `erpnext`, `hrms`, `frappe`, or `nepal_compliance` | Preserve clean upstream upgrades and `nepal_compliance` compliance behavior. |
| Use `doc_events` instead of `override_doctype_class` on `nepal_compliance`-owned DocTypes | Keep `CustomSalesInvoice` and payroll/leave overrides intact. |
| Add only one new Single DocType (`DPX Settings`) and use standard ERPNext/HRMS DocTypes for transactions | Configuration over code; avoid unnecessary custom schema maintenance. |
| Use `Branch` Accounting Dimension + four Role Profiles + User Permissions instead of per-branch Roles | Scalable multi-branch isolation without role proliferation. |
| Use standard Stock module with default settings; service-only non-stock items | Phase 1 scope excludes physical inventory and courier/shipment flows. |
| Strictly use `"credit"` (never `"udhar"`) in all UI text, fields, reports, and prints | Consistent business terminology across DPX Express. |
