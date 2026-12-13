# DPX Express — Phase 1 Multi-Branch ERP Specification (`dpnex_logistics`)

**Status:** Draft for Approval  
**Target Site:** `frontend` (`frappe 15.111.1`, `erpnext 15.111.0`, `hrms 15.61.0`, `nepal_compliance 0.2.0`)  
**Custom App Repo:** `/Users/bijayrauniyar/professional/dpnex_logistics` (standalone Git repo mounted/copied as `apps/dpnex_logistics`, sibling of `nepal_compliance`)  
**Infrastructure Repo:** `/Users/bijayrauniyar/professional/dpx-express` (Docker Compose, Dockerfile, and Makefile wiring only; zero edits to `nepal_compliance` or `erpnext`)

## 1. Purpose & Guardrails

### 1.1 Goal
Replace the **Tigg** accounting and invoicing app for **DPX Express** (Nepal) with a single multi-branch ERP covering Head Office and multiple branches for branch onboarding, strict branch isolation, accounts, petty cash, invoicing, HR/payroll, light CRM, reporting, and Tigg CSV migration.

### 1.2 Hard Architecture & Repo Rules
1. **Zero Upstream Modifications:** Do not modify any file inside `erpnext`, `hrms`, `frappe`, or `nepal_compliance`.
2. **Isolation of Custom Code:** Place all custom fields, property setters, fixtures, hooks, overrides, print formats, reports, migration scripts, and tests inside `dpnex_logistics`.
3. **Hook Coexistence with `nepal_compliance`:** Keep `nepal_compliance`'s `override_doctype_class` registrations (including `CustomSalesInvoice` and payroll/leave overrides) intact by using `doc_events` rather than replacing those overrides.
4. **Configuration Over Code, Code Over New DocTypes:** Add only one Single settings DocType (`DPNex Settings`); handle all operational transactions with standard ERPNext and HRMS DocTypes.
5. **Database Command Gate:** Show every `bench` command and wait for explicit confirmation before running anything that modifies the database.
6. **Inventory Scope:** Inventory uses ERPNext's standard Stock module with default settings. Phase 1 sells services only, so items are non-stock service items and invoices don't move stock. No custom inventory code is built.
7. **Out of Scope for Phase 1:** Courier, shipment, COD, packing stock, product or stock item sales, custom inventory logic, branch dashboards, WhatsApp or SMS reminders, biometric attendance, native mobile app, standalone `frappe/crm`, and any edits to core `erpnext` or `nepal_compliance` files.

## 2. Proposed File Layout (`dpnex_logistics`)

```text
dpnex_logistics/.gitignore
dpnex_logistics/pyproject.toml
dpnex_logistics/setup.py
dpnex_logistics/docs/SPEC.md
dpnex_logistics/dpnex_logistics/__init__.py
dpnex_logistics/dpnex_logistics/hooks.py
dpnex_logistics/dpnex_logistics/install.py
dpnex_logistics/dpnex_logistics/modules.txt
dpnex_logistics/dpnex_logistics/patches.txt
dpnex_logistics/dpnex_logistics/fixtures/role_profile.json
dpnex_logistics/dpnex_logistics/custom_fields/custom_fields.py
dpnex_logistics/dpnex_logistics/branch_setup/__init__.py
dpnex_logistics/dpnex_logistics/branch_setup/branch_provisioner.py
dpnex_logistics/dpnex_logistics/overrides/__init__.py
dpnex_logistics/dpnex_logistics/overrides/sales_invoice_hooks.py
dpnex_logistics/dpnex_logistics/overrides/expense_claim_hooks.py
dpnex_logistics/dpnex_logistics/overrides/journal_entry_hooks.py
dpnex_logistics/dpnex_logistics/overrides/crm_hooks.py
dpnex_logistics/dpnex_logistics/dpnex_logistics/doctype/dpnex_settings/
dpnex_logistics/dpnex_logistics/dpnex_logistics/print_format/dpnex_bilingual_sales_invoice/
dpnex_logistics/dpnex_logistics/dpnex_logistics/report/branch_daily_cash_book/
dpnex_logistics/dpnex_logistics/dpnex_logistics/report/branch_expense_summary/
dpnex_logistics/dpnex_logistics/dpnex_logistics/report/branch_invoice_register/
dpnex_logistics/dpnex_logistics/migration/__init__.py
dpnex_logistics/dpnex_logistics/migration/tigg_import.py
dpnex_logistics/dpnex_logistics/migration/tigg_reconcile.py
dpnex_logistics/dpnex_logistics/tests/__init__.py
dpnex_logistics/dpnex_logistics/tests/test_utils.py
dpnex_logistics/dpnex_logistics/tests/test_step1_branch_creation.py
dpnex_logistics/dpnex_logistics/tests/test_step2_branch_isolation.py
dpnex_logistics/dpnex_logistics/tests/test_step3_accounts_invoicing.py
dpnex_logistics/dpnex_logistics/tests/test_step4_petty_cash_expenses.py
dpnex_logistics/dpnex_logistics/tests/test_step5_hr_payroll.py
dpnex_logistics/dpnex_logistics/tests/test_step6_crm.py
dpnex_logistics/dpnex_logistics/tests/test_step7_reports.py
dpnex_logistics/dpnex_logistics/tests/test_step8_tigg_migration.py
```

### Infrastructure Updates (Docker Wiring Only)
- Update `Dockerfile` to copy the sibling app into `/home/frappe/frappe-bench/apps/dpnex_logistics` and compile its assets.
- Update `compose.dev.yaml` to bind-mount the sibling app alongside `nepal_compliance`.
- Update `compose.yaml` and `Makefile` with `dpnex_logistics` migration and test targets.

## 3. Build Order & Detailed Step Specifications

### Prerequisite Step 0: App Scaffold & Docker Wiring
1. Initialize the standalone Git repository for `dpnex_logistics` and create the Frappe v15 package skeleton (`hooks`, `modules`, `install`, `pyproject`).
2. Wire the app directory into Dev Mode and Production Mode Docker configurations, then install it onto site `frontend` after user confirmation.

### Step 1: Branch Creation (One Repeatable Flow)
1. **Branch Custom Fields (exact list):** `company` (`Link` to `Company`, mandatory), `branch_code` (`Data`, unique, mandatory, e.g. `KTM`), `fixed_float` (`Currency` in NPR, default `0`), `cost_center` (`Link` to `Cost Center`), `warehouse` (`Link` to `Warehouse`), `cash_group_account` (`Link` to `Account`), `cash_account` (`Link` to `Account`), `bank_account` (`Link` to `Account`), `petty_cash_account` (`Link` to `Account`), and `petty_cash_mode_of_payment` (`Link` to `Mode of Payment`). All provisioned links are set read-only after creation.
2. **Automated Provisioning on Branch Insert (`after_insert`, idempotent):** Saving a new `Branch` takes under an hour with zero manual follow-up and provisions:
   - One `Cost Center` (`<Branch Name> - <Abbr>`) under the Company root Cost Center.
   - One `Warehouse` (`<Branch Name> - <Abbr>`) under the Company root Warehouse group.
   - Four `Account` records: a branch Cash group (`<Branch Name> Cash - <Abbr>`, `is_group = 1`, `account_type = "Cash"` under Company Cash In Hand), an operating Cash account (`Cash - <Branch Code> - <Abbr>`, `account_type = "Cash"` under the branch Cash group), a Petty Cash account (`Petty Cash - <Branch Code> - <Abbr>`, `account_type = "Cash"` under the branch Cash group), and a Bank account (`Bank - <Branch Code> - <Abbr>`, `account_type = "Bank"` under Company Bank Accounts).
   - One petty cash `Mode of Payment` (`Petty Cash - <Branch Code>`, `type = "Cash"`, mapped to the branch Petty Cash account for the Company).
   - Do not provision any `Role` on `Branch` creation.
3. **Branch User Employee Prerequisite:** Every branch user must have an active `Employee` record linked to their `User` (`user_id`) with `branch` set before submitting petty cash claims.

#### Branch Settings
Add these configuration fields to `Branch` (defaults applied to branch documents/transactions): `invoice_series_prefix` (`Data`), `default_price_list` (`Link` to `Price List`), `default_letter_head` (`Link` to `Letter Head`), `invoice_terms` (`Text Editor`), `quotation_validity_days` (`Int`, default `30`), `quotation_terms` (`Text Editor`), `default_warehouse` (`Link` to `Warehouse`), and `allowed_expense_categories` (`Table` of `Expense Claim Type`). Note that `nepal_compliance` sequential numbering must stay in effect, so `invoice_series_prefix` changes only the series label.

4. **Step 1 Verification:** Provision two branches (`Branch Alpha`, `Branch Beta`), confirm all provisioned Cost Center, Warehouse, four Account, and Mode of Payment records exist with no per-branch `Role` created, and verify two branch users with linked Employees are restricted to their own `Branch` and `Cost Center`.

### Step 2: Roles & Branch Isolation
1. **Accounting Dimension:** During app install, create an Accounting Dimension for `Branch` (`fieldname = "branch"`). Rely solely on this Accounting Dimension for `branch` on `Expense Claim` (and all accounting DocTypes such as `Sales Invoice`, `Purchase Invoice`, `Payment Entry`, `Journal Entry`, and `GL Entry`); do not add a duplicate custom `branch` field on `Expense Claim`.
2. **Role Profiles (four total, exported in fixtures):**
   - `Branch Staff`: Create, read, write, and submit own-branch sales invoices, payment entries, expense claims within limit, HR self/branch records, light CRM records, and allowed reports (no invoice cancellation).
   - `Branch Manager`: Includes `Branch Staff` capabilities plus approval authority for branch `Expense Claim`s exceeding the configured limit and branch HR approvals.
   - `Head Office`: Cross-branch read and operational visibility across all branches with no branch User Permission restrictions.
   - `Accountant`: Cross-branch accounting, replenishment Journal Entries, Payment Entries, IRD/VAT registers, and `Accounts Manager` privileges required by `nepal_compliance` for cancellation/compliance workflows.
3. **User Permissions Strategy (per branch user):**
   - `User Permission` on `Branch` = user's Branch (`apply_to_all_doctypes = 1`).
   - `User Permission` on `Cost Center` = branch Cost Center (`apply_to_all_doctypes = 1`).
   - `User Permission` on `Warehouse` = branch Warehouse (`apply_to_all_doctypes = 1`).
   - `User Permission` on `Account` = branch Cash group, Cash, Petty Cash, and Bank accounts. If Account User Permissions block shared accounts, remove them and rely on Branch and Cost Center permissions only.
   - Provide an onboarding helper function to assign these permissions consistently; leave `Head Office` and `Accountant` users unrestricted.
4. **Step 2 Verification:** Using two branch test users (`user_alpha`, `user_beta`) and one `Head Office` / `Accountant` user, assert complete cross-branch isolation across invoices, expenses, payments, journal entries, warehouses, and staff records, while cross-branch roles see all records.

### Step 3: Accounts & Invoicing
1. **Shared Party Ledgers:** Use shared Company `Debtors` (Receivable) and `Creditors` (Payable) accounts segmented by the `Branch` and `Cost Center` Accounting Dimensions, alongside per-branch Cash, Bank, and Petty Cash accounts.
2. **Sales Invoices, Returns & Credit Notes:** Enforce mandatory `branch` and `cost_center` (auto-defaulting `cost_center` and `set_warehouse` from the user's Branch) on `Sales Invoice`, `Payment Entry`, and `Journal Entry`, while preserving `nepal_compliance` sequential autonaming, `Accounts Manager`-only cancellation (`CustomSalesInvoice`), QR code generation, BS `nepali_date`, VAT/PAN validation, backdate locks, and CBMS sync.
3. **Customer Credit Balances:** Track customer credit balances via standard ERPNext Receivable/Credit Limit/unallocated advance screens and custom read-only summaries, strictly labeled **`credit`** in all UI text, fields, reports, and prints (never `"udhar"`).
4. **Bilingual Print Format:** Deliver one bilingual English and Nepali `Sales Invoice` print format featuring the Company logo (`logo_for_printing` or `company_logo`), Company PAN/VAT, bilingual labels for Tax Invoice / Credit Note, AD and BS dates, Branch, Customer PAN/VAT, itemized VAT 13% totals, total in words, QR code, "Copy # of Original", and `"Credit / क्रेडिट"` balance labels.

#### Quotations (Estimates)
Use ERPNext `Quotation` with the `Branch` Accounting Dimension, branch-specific prefix, default validity (`quotation_validity_days`) and terms (`quotation_terms`) from the `Branch`, and branch isolation tests. `Quotation` to `Sales Invoice` conversion must keep the `branch`.

5. **Step 3 Verification:** Test invoice and credit note (`is_return = 1`) creation, sequential numbering, cancel restriction, bilingual print rendering with logo and `"credit"` label, and two-user branch isolation.

### Step 4: Petty Cash & Expenses
1. **Expense Categories:** Seed `Expense Claim Type` records (`Transport`, `Stationery`, `Tea`, `Fuel`) mapped to Company expense accounts, allowing client-added categories via standard UI.
2. **Petty Cash Expense Claims:** Add a single `is_petty_cash_claim` (`Check`, default `1`) custom field on `Expense Claim` (using the `Branch` Accounting Dimension for `branch` and standard `mode_of_payment`, with no custom payment-account field). On `validate` / `before_save`, auto-populate `cost_center` from the branch Cost Center, and when `is_petty_cash_claim = 1`, force `is_paid = 1` and `mode_of_payment = Petty Cash - <Branch Code>` so HRMS credits the branch Petty Cash account directly.
3. **Configurable Approval Gate:** Store `petty_cash_approval_limit` (default `5000` NPR) on `DPNex Settings`. On `before_submit` of `Expense Claim`, claims up to the limit can be submitted without manager escalation, whereas claims strictly above the limit require `approval_status = "Approved"` by a user holding `Branch Manager`, `Head Office`, or `Accountant`.
4. **Head Office Replenishment:** Replenish branch petty cash using standard `Journal Entry` (Debit branch Petty Cash account tagged with branch and Cost Center; Credit Head Office Bank/Cash account) with `validate` checks ensuring matching branch and Cost Center tags.
5. **Step 4 Verification:** Replenish Branch Alpha petty cash via `Journal Entry`, test `NPR 1,200` claim submission as `user_alpha`, verify `NPR 6,000` claim blocks until `Branch Manager` approval, and confirm `user_beta` cannot access Branch Alpha claims or replenishment entries.

### Step 5: HR & Payroll (`hrms` + `nepal_compliance`)
1. **Branch HR Setup:** Make `Employee.branch` mandatory via Property Setter, default `payroll_cost_center` from the branch Cost Center, and use existing `hrms` and `nepal_compliance` functionality for attendance, leaves, Nepal holidays, salary structures, payslips, EPF, SSF, and Nepal income tax slabs without biometric integration.
2. **Step 5 Verification:** Create branch-assigned Employees, Attendance, Leave Applications, and Salary Slips in two branches, verifying `user_alpha` and `user_beta` only see their own branch's HR and payroll records.

### Step 6: CRM (Light Use — ERPNext Built-In CRM Only)
1. **Built-In CRM Extensions:** Ignore `frappe/crm` and use ERPNext's built-in `Lead`, `Opportunity`, `Customer`, and `ToDo`/`Event` follow-ups; add a custom `branch` (`Link` to `Branch`) field only on `Lead` and `Opportunity` (auto-defaulted from the user's Branch), paired with ERPNext's pipeline reports.
2. **Step 6 Verification:** Create Leads, follow-up ToDos, and Opportunities in two branches, verify branch isolation between `user_alpha` and `user_beta`, and confirm conversion to Customer preserves `nepal_compliance` PAN/VAT fields.

### Step 7: Reports (Standard + 3 Custom Script Reports)
1. **Standard Reports:** Retain ERPNext General Ledger, Trial Balance, Accounts Receivable/Payable, and `nepal_compliance` VAT/IRD/Audit reports.
2. **Three Custom Script Reports (all enforcing logged-in user `Branch` and `Cost Center` permissions in Python `execute()` and rejecting unauthorized branch filters):**
   - `Branch Daily Cash Book`: Queries `GL Entry` for branch Cash, Petty Cash, and Bank accounts with opening balance, AD/BS dates, voucher details, debit, credit, and running balance.
   - `Branch Expense Summary`: Queries `Expense Claim` and `Expense Claim Detail` grouped by branch, Cost Center, and expense category showing claimed, approved/paid, and pending amounts.
   - `Branch Invoice Register`: Queries submitted `Sales Invoice` records (invoices and credit notes) showing AD/BS dates, customer VAT/PAN, net, VAT, grand total, credit/outstanding, and CBMS status.
3. **Step 7 Verification:** Run all three custom reports as `user_alpha`, `user_beta`, and `Head Office` / `Accountant` (including adversarial filter attempts targeting the other branch) and verify zero cross-branch leakage.

### Step 8: Tigg Data Migration (Provisional CSV Schema)
> **Provisional Notice:** Because sample Tigg export CSVs are not yet available, the column schemas below are provisional and isolated in header-mapping dictionaries so real export headers can be mapped without rewriting import logic.

#### 8.1 Provisional CSV Column Schemas
1. `coa.csv`: `account_code`, `account_name`, `parent_account`, `root_type`, `account_type`, `is_group`, `branch_code`, `currency`
2. `customers.csv`: `customer_id`, `customer_name`, `customer_type`, `customer_group`, `pan_vat_number`, `email`, `phone`, `address_line`, `city`, `province`, `branch_code`, `credit_limit`
3. `suppliers.csv`: `supplier_id`, `supplier_name`, `supplier_type`, `supplier_group`, `pan_vat_number`, `email`, `phone`, `address_line`, `city`, `province`
4. `items.csv`: `item_code`, `item_name`, `item_group`, `uom`, `is_stock_item`, `is_nontaxable_item`, `hs_code`, `standard_selling_rate`, `standard_buying_rate`
5. `opening_balances.csv`: `cutover_date_ad`, `cutover_date_bs`, `branch_code`, `account_name`, `party_type`, `party_id`, `debit_npr`, `credit_npr`, `reference_no`, `remarks`

#### 8.2 Import & Reconciliation Scripts
- **Importer:** Supports `--dry-run` validation (9-digit PAN/VAT format, parent accounts, balanced debits/credits, valid branch codes), idempotent upserts for COA, Customers, Suppliers, and Items, and opening `Journal Entry` creation (`is_opening = "Yes"`) tagged to branch and Cost Center with zero net `Temporary Opening` balance.
- **Reconciler:** Compares CSV row counts, opening debit/credit sums, and per-branch/per-account balances (Cash, Bank, Petty Cash, Debtors, Creditors) against ERPNext `GL Entry` totals, outputting a JSON/table summary and exiting non-zero if any variance exceeds `0.01 NPR`.

#### 8.3 Step 8 Verification
- Run import and reconciliation on synthetic multi-branch CSV fixtures, assert `0.00` reconciliation variance, and confirm two-user branch isolation on imported opening data.

## 4. Verification & Acceptance Criteria

1. Upstream `erpnext` and `nepal_compliance` remain completely unmodified, and `dpnex_logistics` is installed on site `frontend`.
2. Creating a `Branch` automatically creates its Cost Center, Warehouse, four accounts (cash group, cash, bank, petty cash), and petty cash Mode of Payment without creating any Role.
3. All eight test suites pass, demonstrating strict branch isolation between two branch users (with linked Employee records) and full visibility for `Head Office` / `Accountant`.
4. Sales Invoices preserve `nepal_compliance` numbering, cancellation rules, QR code, and CBMS sync, display `"credit"` (never `"udhar"`), and render the bilingual print format with company logo.
5. Petty cash claims use `mode_of_payment = Petty Cash - <Branch Code>`, `cost_center`, and `is_paid = 1`, respect the `DPNex Settings` approval limit, and replenish via `Journal Entry`.
6. All three custom reports filter strictly by user branch permissions, and provisional Tigg CSV import/reconciliation passes with zero variance.
