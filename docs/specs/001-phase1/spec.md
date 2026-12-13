# DPX Express — Phase 1 Multi-Branch ERP Specification (`dpx_logistics`)

**Status:** Spec Approved (including `dpnex` to `dpx` rename)  
**Target Site:** `frontend` (Frappe `15.111.1` [branch `version-15`], ERPNext `15.129.0`, HRMS `15.64.12`, `nepal_compliance` `0.2.0`)  
**Custom App Repo:** `~/professional/dpx-express/dpx_logistics` (standalone Git repo mounted/copied as `apps/dpx_logistics`, sibling of `nepal_compliance`)  
**Deployment Config Repo:** `~/professional/dpx-express/dpx-deploy` (`apps-base.json`, `apps.json`, `port-override.yaml`, scripts; zero edits to `nepal_compliance` or `erpnext`)

---

## 1. Purpose

### 1.1 Goal
Replace the **Tigg** accounting and invoicing app for **DPX Express** (Nepal) with a single multi-branch ERP covering Head Office and multiple branches for branch onboarding, strict branch isolation, accounts, petty cash, invoicing, quotations, HR/payroll, light CRM, reporting, and Tigg CSV migration.

### 1.2 Hard Architecture & Repo Rules
1. **Zero Upstream Modifications:** Do not modify any file inside `erpnext`, `hrms`, `frappe`, or `nepal_compliance`.
2. **Isolation of Custom Code:** Place all custom fields, property setters, fixtures, hooks, overrides, print formats, reports, migration scripts, and tests inside `dpx_logistics`.
3. **Hook Coexistence with `nepal_compliance`:** Keep `nepal_compliance`'s `override_doctype_class` registrations intact (`Sales Invoice`, `Salary Structure`, `Employee Benefit Claim`, `Salary Slip`, `Payroll Entry`, `Leave Policy Assignment` in `apps/nepal_compliance/nepal_compliance/hooks.py`) by using `doc_events` rather than replacing those overrides. Do not override `Item`, because `nepal_compliance` extends it.
4. **Configuration Over Code, Code Over New DocTypes:** Add only one Single settings DocType (`DPX Settings`); handle all operational transactions with standard ERPNext and HRMS DocTypes.
5. **Database Command Gate:** Show every `bench` command and wait for explicit confirmation before running anything that modifies the database.
6. **Inventory Scope:** Inventory uses ERPNext's standard Stock module with default settings. Phase 1 sells services only, so items are non-stock service items (`is_stock_item = 0`) and invoices do not move stock. No custom inventory code is built.
7. **Terminology:** Strictly use **`credit`** in all UI text, fields, reports, and prints (never `"udhar"`).

---

## 2. Dependencies

The existing container stack only. No new apps or unapproved external dependencies:
- `frappe` `15.111.1` (branch `version-15`)
- `erpnext` `15.129.0`
- `hrms` `15.64.12`
- `nepal_compliance` `0.2.0` (tag `v0.2.0`)
- Infrastructure services: MariaDB `11.8`, Redis `8.6` (`redis-cache`, `redis-queue`), `backend`, `frontend`, `websocket`, `scheduler` (disabled by default), `queue-short`, `queue-long`, `configurator`.

### Proposed File Layout (`dpx_logistics`)
Standard Frappe app scaffold, to be verified in T-002 by scaffolding and inspecting the result, plus Phase 1 modules and working documents:
```text
dpx_logistics/.editorconfig
dpx_logistics/.eslintrc
dpx_logistics/.gitignore
dpx_logistics/.pre-commit-config.yaml
dpx_logistics/README.md
dpx_logistics/license.txt
dpx_logistics/pyproject.toml
dpx_logistics/AGENTS.md
dpx_logistics/context/
dpx_logistics/docs/PRD.md
dpx_logistics/docs/specs/001-phase1/spec.md
dpx_logistics/docs/tickets/INDEX.md
dpx_logistics/dpx_logistics/__init__.py
dpx_logistics/dpx_logistics/hooks.py
dpx_logistics/dpx_logistics/install.py                  # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/modules.txt
dpx_logistics/dpx_logistics/patches.txt
dpx_logistics/dpx_logistics/config/__init__.py
dpx_logistics/dpx_logistics/patches/__init__.py
dpx_logistics/dpx_logistics/public/.gitkeep
dpx_logistics/dpx_logistics/public/css/
dpx_logistics/dpx_logistics/public/js/
dpx_logistics/dpx_logistics/templates/__init__.py
dpx_logistics/dpx_logistics/templates/includes/
dpx_logistics/dpx_logistics/templates/pages/__init__.py
dpx_logistics/dpx_logistics/www/
dpx_logistics/dpx_logistics/fixtures/role_profile.json  # UNVERIFIED (custom fixture path)
dpx_logistics/dpx_logistics/custom_fields/custom_fields.py  # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/branch_setup/__init__.py    # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/branch_setup/branch_provisioner.py  # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/overrides/__init__.py       # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/overrides/sales_invoice_hooks.py    # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/overrides/expense_claim_hooks.py    # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/overrides/journal_entry_hooks.py    # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/overrides/crm_hooks.py              # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/dpx_logistics/__init__.py
dpx_logistics/dpx_logistics/dpx_logistics/doctype/dpx_settings/ # UNVERIFIED (unscaffolded)
dpx_logistics/dpx_logistics/dpx_logistics/print_format/dpx_bilingual_sales_invoice/  # UNVERIFIED (unscaffolded)
dpx_logistics/dpx_logistics/dpx_logistics/report/dpx_branch_daily_cash_book/         # UNVERIFIED (unscaffolded)
dpx_logistics/dpx_logistics/dpx_logistics/report/dpx_branch_expense_summary/         # UNVERIFIED (unscaffolded)
dpx_logistics/dpx_logistics/dpx_logistics/report/dpx_branch_invoice_register/        # UNVERIFIED (unscaffolded)
dpx_logistics/dpx_logistics/migration/__init__.py       # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/migration/tigg_import.py    # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/migration/tigg_reconcile.py # UNVERIFIED (custom module)
dpx_logistics/dpx_logistics/tests/__init__.py           # UNVERIFIED (custom test dir)
dpx_logistics/dpx_logistics/tests/test_utils.py         # UNVERIFIED (custom test module)
dpx_logistics/dpx_logistics/tests/test_step1_branch_creation.py
dpx_logistics/dpx_logistics/tests/test_step2_branch_isolation.py
dpx_logistics/dpx_logistics/tests/test_step3_accounts_invoicing.py
dpx_logistics/dpx_logistics/tests/test_step4_petty_cash_expenses.py
dpx_logistics/dpx_logistics/tests/test_step5_hr_payroll.py
dpx_logistics/dpx_logistics/tests/test_step6_crm.py
dpx_logistics/dpx_logistics/tests/test_step7_reports.py
dpx_logistics/dpx_logistics/tests/test_step8_tigg_migration.py
```

### Docker & Infrastructure
- See `AGENTS.md`, section 2A (currently organized under `Hard Rules` / `Multiple Apps` and `context/runbook.md`). Do not change the `Dockerfile` or `compose` files.

### Open Decisions
- **Image rebuild vs. bind-mount:** Decide whether `dpx_logistics` is mounted into the container during Phase 1 development or added via `apps-base.json` image rebuilds only.
- **Expense category restriction per branch:** Child table or `Link`. Decide in P4.

---

## 3. Data Model

### 3.1 `Branch` Custom Fields (Exact List)
Standard ERPNext `Branch` (`apps/erpnext/erpnext/setup/doctype/branch/branch.json`) only defines `branch` (`Data`, reqd). Add:
1. **Provisioning & Financial Links:**
   - `company` (`Link` to `Company`, mandatory)
   - `branch_code` (`Data`, unique, mandatory, e.g. `KTM`)
   - `fixed_float` (`Currency` in NPR, default `0`)
   - `cost_center` (`Link` to `Cost Center`)
   - `warehouse` (`Link` to `Warehouse`)
   - `cash_group_account` (`Link` to `Account`)
   - `cash_account` (`Link` to `Account`)
   - `bank_account` (`Link` to `Account`)
   - `petty_cash_account` (`Link` to `Account`)
   - `petty_cash_mode_of_payment` (`Link` to `Mode of Payment`)
   All provisioned links are set read-only after creation.
2. **Branch Settings (Defaults Applied to Branch Documents/Transactions):**
   - `invoice_series_prefix` (`Data`) — changes only the series label; `nepal_compliance` sequential numbering stays in effect.
   - `default_price_list` (`Link` to `Price List`)
   - `default_letter_head` (`Link` to `Letter Head`)
   - `invoice_terms` (`Text Editor`)
   - `quotation_validity_days` (`Int`, default `30`)
   - `quotation_terms` (`Text Editor`)
   - `default_warehouse` (`Link` to `Warehouse`)

### 3.2 Provisioned Records on `Branch` Insert (`after_insert`, Idempotent)
Saving a new `Branch` runs with zero manual steps and provisions:
- **One `Cost Center`:** `<Branch Name> - <Abbr>` under the Company root Cost Center.
- **One `Warehouse`:** `<Branch Name> - <Abbr>` under the Company root Warehouse group.
- **Four `Account` records:**
  - Branch Cash group: `<Branch Name> Cash - <Abbr>` (`is_group = 1`, `account_type = "Cash"` under Company Cash In Hand).
  - Operating Cash account: `Cash - <Branch Code> - <Abbr>` (`account_type = "Cash"` under the branch Cash group).
  - Petty Cash account: `Petty Cash - <Branch Code> - <Abbr>` (`account_type = "Cash"` under the branch Cash group).
  - Bank account: `Bank - <Branch Code> - <Abbr>` (`account_type = "Bank"` under Company Bank Accounts).
- **One petty cash `Mode of Payment`:** `Petty Cash - <Branch Code>`, `type = "Cash"`, mapped to the branch Petty Cash account for the Company.
- **No `Role` creation:** Do not provision any `Role` on `Branch` creation.

### 3.3 `Accounting Dimension`
- During app install, create an `Accounting Dimension` for `Branch` (`document_type = "Branch"`, `fieldname = "branch"`).
- Rely solely on this `Accounting Dimension` for `branch` on `Expense Claim` and supported accounting DocTypes (`Sales Invoice`, `Purchase Invoice`, `Payment Entry`, `GL Entry`, `Journal Entry Account` per `accounting_dimension_doctypes` in `apps/erpnext/erpnext/hooks.py` and `apps/hrms/hrms/hooks.py`). Do **not** add a duplicate custom `branch` field on `Expense Claim`.
- `Journal Entry` (header) and `Quotation` are not in `accounting_dimension_doctypes` (`apps/erpnext/erpnext/hooks.py`; only `Journal Entry Account` child rows carry the Accounting Dimension). Add a Custom Field `branch` (`Link` to `Branch`) on both `Journal Entry` (header) and `Quotation`, and list both in `context/customization-log.md` with the reason that Accounting Dimensions do not populate those headers.

### 3.4 `DPX Settings` (Single DocType — Only New DocType Allowed)
- `petty_cash_approval_limit` (`Currency` in NPR, default `5000`).

### 3.5 Additional Custom Fields & Property Setters
- `Journal Entry` (header) and `Quotation`: Custom `branch` (`Link` to `Branch`) field on both headers (logged in `context/customization-log.md` because `accounting_dimension_doctypes` does not include `Quotation` or `Journal Entry` header).
- `Expense Claim`: `is_petty_cash_claim` (`Check`, default `1`). Uses Accounting Dimension `branch` and standard `mode_of_payment` (no custom payment-account field).
- `Employee`: Make `branch` mandatory via Property Setter (`apps/erpnext/erpnext/setup/doctype/employee/employee.json`).
- `Lead` and `Opportunity`: Custom `branch` (`Link` to `Branch`) field only on `Lead` and `Opportunity` (auto-defaulted from the user's Branch).

---

## 4. Test Data

Standard multi-branch fixture/test setup:
- **Company:** `DPX Express`
- **Branches:** `Branch Alpha`, `Branch Beta` (auto-provisioned Cost Centers, Warehouses, 4 Accounts each, and petty cash Modes of Payment; zero Roles created)
- **Users (each branch user has an active `Employee` record linked to `User.name` via `Employee.user_id` with `Employee.branch` set):**
  - `user_alpha` — Role Profile `Branch Staff`, assigned to `Branch Alpha`
  - `user_beta` — Role Profile `Branch Staff`, assigned to `Branch Beta`
  - One `Head Office` user (Role Profile `Head Office`, unrestricted)
  - Additional role checks use `Branch Manager` and `Accountant` test users as needed (e.g., expense approval > limit, invoice cancellation)

---

## 5. Access Control

### 5.1 Four Role Profiles (Exported in `fixtures/role_profile.json`)
| Role Profile | Can Do | Cannot Do |
| --- | --- | --- |
| `Branch Staff` | Create, read, write, and submit own-branch `Sales Invoice`, `Payment Entry`, `Expense Claim` (within limit), HR self/branch records, light CRM records, and allowed reports | Access other branches' records or approve `Expense Claim` above limit |
| `Branch Manager` | All `Branch Staff` capabilities plus approve own-branch `Expense Claim` records above `DPX Settings.petty_cash_approval_limit` and own-branch HR approvals | Access other branches' records |
| `Head Office` | Cross-branch read and operational visibility across all branches with no branch `User Permission` restrictions | Cross-branch accounting configuration or compliance workflows reserved for `Accountant` |
| `Accountant` | Cross-branch accounting, replenishment `Journal Entry`, `Payment Entry`, IRD/VAT registers. Holds the `Accounts Manager` role required by `nepal_compliance` for invoice cancellation. Verify the role check in `apps/nepal_compliance/nepal_compliance/overrides/custom_sales_invoice.py` and cite it. | — |

### 5.2 `User Permission` Strategy (Per Branch User)
Provide an onboarding helper function to assign permissions consistently:
- `User Permission` on `Branch` = user's `Branch` (`apply_to_all_doctypes = 1`)
- `User Permission` on `Cost Center` = branch `Cost Center` (`apply_to_all_doctypes = 1`)
- `User Permission` on `Warehouse` = branch `Warehouse` (`apply_to_all_doctypes = 1`)
- `User Permission` on `Account` = branch Cash group, Cash, Petty Cash, and Bank accounts. If `Account` User Permissions block shared accounts (`Debtors`, `Creditors`, tax/income/expense accounts), remove them and rely on `Branch` and `Cost Center` permissions only.
- Leave `Head Office` and `Accountant` users unrestricted.

---

## 6. Screens & Configuration per Module

### 6.1 Accounts & Invoicing
- **Shared Party Ledgers:** Shared Company `Debtors` (Receivable) and `Creditors` (Payable) accounts segmented by `Branch` and `Cost Center` Accounting Dimensions, alongside per-branch Cash, Bank, and Petty Cash accounts.
- **Sales Invoices, Returns & Credit Notes:** Enforce mandatory `branch` and `cost_center` (auto-defaulting `cost_center` and `set_warehouse` from the user's `Branch`) on `Sales Invoice`, `Payment Entry`, and `Journal Entry` (`Journal Entry Account`), while preserving `nepal_compliance` sequential autonaming (`custom_autoname`), `Accounts Manager`-only cancellation (`CustomSalesInvoice`), QR code generation, BS `nepali_date`, VAT/PAN validation, backdate locks, and CBMS sync.
- **Customer Credit Balances:** Track customer credit balances via standard ERPNext Receivable / Credit Limit (`Customer.credit_limits`) / unallocated advance screens and custom read-only summaries, strictly labeled **`credit`** in all UI text, fields, reports, and prints (never `"udhar"`).
- **Bilingual Print Format (`dpx_bilingual_sales_invoice`):** One bilingual English and Nepali `Sales Invoice` print format featuring Company logo (`logo_for_printing` from `nepal_compliance` or `company_logo` on `Company`), Company PAN/VAT (`company_vat_number`), bilingual labels for Tax Invoice / Credit Note, AD and BS dates (`nepali_date`), Branch, Customer PAN/VAT (`vat_number`), itemized VAT 13% totals, total in words, QR code (`qr_code`), `"Copy # of Original"`, and `"Credit / क्रेडिट"` balance labels.
- **Mobile Entry:** Sales Invoice and Expense Claim entry must work on a `390px`-wide phone screen using standard Frappe Desk configuration.

### 6.2 Quotations (Estimates)
- Use ERPNext `Quotation` with the custom `branch` (`Link` to `Branch`) field (logged in `context/customization-log.md` because `Quotation` is not in `accounting_dimension_doctypes`), branch-specific prefix (`invoice_series_prefix` / quotation prefix), default validity (`quotation_validity_days` -> `valid_till`) and terms (`quotation_terms` -> `terms`) from `Branch`, and branch isolation tests.
- `Quotation` to `Sales Invoice` conversion must preserve `branch`.

### 6.3 Petty Cash & Expenses
- **Expense Categories:** Seed `Expense Claim Type` records (`Transport`, `Stationery`, `Tea`, `Fuel`) mapped to Company expense accounts, allowing client-added categories via standard UI.
- **Petty Cash Expense Claims:** Every branch user must have an active `Employee` linked to `User` (`user_id`) with `branch` set before submitting petty cash claims. On `validate` / `before_save` of `Expense Claim`, auto-populate `cost_center` from the branch `Cost Center`; when `is_petty_cash_claim = 1`, force `is_paid = 1` and `mode_of_payment = Petty Cash - <Branch Code>` so HRMS credits the branch Petty Cash account directly.
- **Configurable Approval Gate:** On `before_submit` of `Expense Claim`, claims up to `DPX Settings.petty_cash_approval_limit` (default `5000` NPR) can be submitted without manager escalation, whereas claims strictly above the limit require `approval_status = "Approved"` by a user holding `Branch Manager`, `Head Office`, or `Accountant`. `UNVERIFIED`: confirm interaction with `ExpenseClaim.on_submit()` and `HR Settings.prevent_self_expense_approval` in `apps/hrms` before P4.
- **Head Office Replenishment:** Replenish branch petty cash using standard `Journal Entry` (custom `branch` header field, logged in `context/customization-log.md` because `accounting_dimension_doctypes` only covers `Journal Entry Account`; Debit branch Petty Cash account tagged with `branch` and `cost_center`; Credit Head Office Bank/Cash account) with `validate` checks ensuring matching branch and Cost Center tags.

### 6.4 HR & Payroll (`hrms` + `nepal_compliance`)
- Make `Employee.branch` mandatory via Property Setter.
- Default `payroll_cost_center` (added on `Employee` by `apps/hrms/hrms/setup.py`) from the branch `Cost Center`.
- Use existing `hrms` and `nepal_compliance` functionality for attendance, leaves, Nepal holidays, salary structures, payslips, EPF, SSF, and Nepal income tax slabs without biometric integration.

### 6.5 CRM (Light Use — ERPNext Built-In CRM Only)
- Use ERPNext's built-in `Lead`, `Opportunity`, `Customer`, and `ToDo`/`Event` follow-ups (never `frappe/crm`).
- Add custom `branch` (`Link` to `Branch`) only on `Lead` and `Opportunity` (auto-defaulted from the user's `Branch`), paired with ERPNext pipeline reports.
- `Lead` / `Opportunity` conversion to `Customer` preserves `nepal_compliance` PAN/VAT fields (`UNVERIFIED` until the `nepal_compliance` field names on `Lead`, `Opportunity`, and `Customer` are checked).

### 6.6 Reports (Standard + 3 Custom Script Reports)
- **Standard Reports:** Retain ERPNext General Ledger, Trial Balance, Accounts Receivable/Payable, and `nepal_compliance` VAT/IRD/Audit reports.
- **Three Custom Script Reports** (all enforcing logged-in user `Branch` and `Cost Center` permissions server-side in Python `execute()` and rejecting unauthorized branch filters):
  1. `dpx_branch_daily_cash_book` (`DPX Branch Daily Cash Book`): Queries `GL Entry` for branch Cash, Petty Cash, and Bank accounts with opening balance, AD/BS dates, voucher details, debit, credit, and running balance.
  2. `dpx_branch_expense_summary` (`DPX Branch Expense Summary`): Queries `Expense Claim` and `Expense Claim Detail` grouped by branch, Cost Center, and expense category showing claimed, approved/paid, and pending amounts.
  3. `dpx_branch_invoice_register` (`DPX Branch Invoice Register`): Queries submitted `Sales Invoice` records (invoices and credit notes) showing AD/BS dates, customer VAT/PAN, net, VAT, grand total, credit/outstanding, and CBMS status.

### 6.7 Tigg Data Migration (Provisional CSV Schema)
> **Provisional Notice:** Because sample Tigg export CSVs are not yet available, the column schemas below are provisional and isolated in header-mapping dictionaries so real export headers can be mapped without rewriting import logic.

1. **Provisional CSV Column Schemas:**
   - `coa.csv`: `account_code`, `account_name`, `parent_account`, `root_type`, `account_type`, `is_group`, `branch_code`, `currency`
   - `customers.csv`: `customer_id`, `customer_name`, `customer_type`, `customer_group`, `pan_vat_number`, `email`, `phone`, `address_line`, `city`, `province`, `branch_code`, `credit_limit`
   - `suppliers.csv`: `supplier_id`, `supplier_name`, `supplier_type`, `supplier_group`, `pan_vat_number`, `email`, `phone`, `address_line`, `city`, `province`
   - `items.csv`: `item_code`, `item_name`, `item_group`, `uom`, `is_stock_item`, `is_nontaxable_item`, `hs_code`, `standard_selling_rate`, `standard_buying_rate`
   - `opening_balances.csv`: `cutover_date_ad`, `cutover_date_bs`, `branch_code`, `account_name`, `party_type`, `party_id`, `debit_npr`, `credit_npr`, `reference_no`, `remarks`
2. **Import & Reconciliation Scripts:**
   - **Importer (`tigg_import.py`):** Supports `--dry-run` validation (9-digit PAN/VAT format, parent accounts, balanced debits/credits, valid branch codes), idempotent upserts for COA, Customers, Suppliers, and Items, and opening `Journal Entry` creation (`is_opening = "Yes"`) tagged to branch and Cost Center with zero net `Temporary Opening` balance.
   - **Reconciler (`tigg_reconcile.py`):** Compares CSV row counts, opening debit/credit sums, and per-branch/per-account balances (Cash, Bank, Petty Cash, Debtors, Creditors) against ERPNext `GL Entry` totals, outputting a JSON/table summary and exiting non-zero if any variance exceeds `0.01 NPR`.

---

## 7. Tests

### 7.1 Automated Tests (`dpx bench run-tests --app dpx_logistics`)
- **I1 List isolation:** `user_alpha` never sees `Branch Beta`'s `Sales Invoice`, `Expense Claim`, `Payment Entry`, `Journal Entry`, `Employee`, or `Lead`. `Employee` and `Lead` isolation depends on `User Permission` on `Branch`; verified in P2.
- **I2 Get isolation:** `user_alpha` cannot open a `Branch Beta` record.
- **I3 Write isolation:** `user_alpha` cannot update or submit a `Branch Beta` record.
- **I4 Branch forced server-side:** A record created by `user_alpha` gets `Branch Alpha` even if the request names `Branch Beta`.
- **I5 Head Office and Accountant visibility:** `Head Office` and `Accountant` see all branches.
- **I6 Role limits:** `Branch Staff` cannot cancel a `Sales Invoice`, and cannot approve an `Expense Claim` above the limit.
- **I7 Petty cash:** A claim within the limit submits; a claim above it is blocked until approved.
- **I8 Replenishment Journal Entry:** Requires matching branch and cost center.
- **I9 Custom reports:** Return only permitted branch rows, even when another branch is passed in the filters.
- **I10 Provisioning:** Creating a `Branch` creates `Cost Center`, `Warehouse`, four `Account` records, petty cash `Mode of Payment`, and no `Role`.
- **I11 `nepal_compliance` preserved:** `nepal_compliance` still works after `dpx_logistics` hooks: invoice numbering, cancel restriction, QR code.
- **I12 Migration reconciliation:** Zero variance (`0.00`) on synthetic fixtures.

### 7.2 Manual Checks (Bijay, per Phase)
- **M1:** Log in as `user_alpha`: only `Branch Alpha` data appears.
- **M2:** Log in as `Head Office`: all branches appear.
- **M3:** Create a new branch from the form: all records appear, with no manual steps (in under 5 minutes, with no code).
- **M4:** Invoice and expense entry work on a `390px`-wide phone screen.
- **M5:** Print a `Sales Invoice`: bilingual, logo, copy label (`"Copy # of Original"`), `"Credit / क्रेडिट"` wording.
- **M6:** Run each custom report as `user_alpha` and as `Head Office`.

---

## 8. Phases

Stop and report at the end of each phase, and wait for Bijay before proceeding:
- **Before P0:** Bijay approves this spec, including the `dpnex` to `dpx` rename.
- **P0 Scaffold (T-002):** App skeleton, `DPX Settings`, the four Role Profiles created by a fixture (`fixtures/role_profile.json`) loaded on app install (install hook must call the role profile fixture import; verify by checking the `Role Profile` list after install), Docker wiring (`dpx-deploy`), installed on `frontend`, test runner works (zero tests is fine).
- **P1 Branch provisioning:** Automated `Branch` provisioning (`I10`, `M3`).
- **P2 Roles and isolation:** Role Profiles, User Permissions, isolation tests (`I1` to `I5`, `M1`, `M2`).
- **P3 Accounts and invoicing:** Mandatory branch/cost center, returns/credit notes, `nepal_compliance` coexistence (`I11`), bilingual print format (`M5`), mobile invoice check (`M4`).
- **P4 Petty cash and expenses:** Petty cash claims, approval gate, replenishment Journal Entry (`I6` to `I8`), mobile expense check (`M4`).
- **P5 Quotations:** Branch prefix, validity, terms, `Quotation` to `Sales Invoice` branch preservation.
- **P6 HR and payroll:** Mandatory `Employee.branch`, `payroll_cost_center` defaulting, Employee/HR branch isolation.
- **P7 CRM:** `branch` field on `Lead` and `Opportunity` only, isolation, PAN/VAT preservation on Customer conversion.
- **P8 Reports:** Three custom Script Reports (`I9`, `M6`).
- **P9 Tigg migration:** Provisional CSV import and reconciliation (`I12`) until real Tigg files arrive.
- **P10 Acceptance:** All automated tests I1 to I12, all manual checks (`M1`–`M6`), and final report.

---

## 9. Final Report Format (End of P10)

### 9.1 Success Criteria (`S1`–`S9`)
| ID | Criterion | Verification |
| --- | --- | --- |
| `S1` | Provisioning: one `Branch` save creates all branch records with no manual steps | `I10`, `M3` |
| `S2` | Isolation: `I1` to `I5` pass 100% | Automated suite |
| `S3` | Upstream clean: no changes in `erpnext`, `hrms`, `frappe`, or `nepal_compliance` | Container file diff against pinned upstream tags, run by Bijay |
| `S4` | Escape discipline: no `override_doctype_class` added; only `DPX Settings` as a new DocType | `hooks.py` & DocType check |
| `S5` | Compliance preserved: `I11` passes | Automated suite |
| `S6` | Input safety: `I4` passes; no permission bypass found | Automated suite & code review |
| `S7` | Speed: Bijay adds a new branch from the form in under 5 minutes, with no code | `M3` |
| `S8` | Customization log: at most 8 entries before a pause | `context/customization-log.md` |
| `S9` | Reports and prints respect permissions: `I9` and `M5` pass | Automated & manual check |

### 9.2 Decision Rule
- **GO:** `S1` to `S9` pass, or only `S8` misses by one.
- **ITERATE:** 2 or 3 misses.
- **STOP:** `S2` or `S3` fails, or more than 3 misses.

### 9.3 Required Final Report Sections
1. `S1` to `S9` table with result and evidence
2. All `context/customization-log.md` entries
3. All escape-ladder uses by level
4. Surprises and documentation gaps
5. Verdict (`GO`, `ITERATE`, or `STOP`)

---

## 10. Out of Scope (Phase 1)

- Courier, shipment, and COD workflows
- Packing stock and product/stock item sales
- Custom inventory logic
- Branch dashboards
- WhatsApp or SMS reminders
- Biometric attendance
- Native mobile app
- Standalone `frappe/crm`
- Any edits to core `frappe`, `erpnext`, `hrms`, or `nepal_compliance` files
- Production deployment (HTTPS, production secrets, offsite backups)
