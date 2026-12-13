# Code Standards — `dpx_logistics`

## Frappe Conventions
- Keep Python modules small and single-purpose.
- Register hooks in `hooks.py`. Export fixtures as JSON.
- Use `doc_events` for upstream DocTypes. Do not override classes owned by `nepal_compliance` (`Sales Invoice`, `Salary Structure`, `Employee Benefit Claim`, `Salary Slip`, `Payroll Entry`, `Leave Policy Assignment` in `apps/nepal_compliance/nepal_compliance/hooks.py`, plus `Item`).
- Custom DocTypes, reports, and print formats use the `dpx` prefix.
- Future DPX feature apps live in their own repos and depend on `dpx_logistics` only via `required_apps` in `hooks.py` (verified in `apps/frappe/frappe/installer.py#L287` and `apps/hrms/hrms/hooks.py#L7`); never edit another DPX app's files.
- No hardcoded company or branch names in application code.
- Enforce branch permissions server-side in every custom report and API, never only in the UI.

## Testing
- Every change touching branch data needs a test with two branch users (`user_alpha`, `user_beta`) and one `Head Office` user.
- Tests run in the container with:
  ```bash
  dpx bench run-tests --app dpx_logistics
  ```

## UI and Print
- Default Frappe Desk theme. No custom visual design.
- Prefer configuration first: list view settings, Custom Fields, Property Setters. Build a custom page only after those fail.
- Branch staff must be able to enter an invoice and an expense on a 390px-wide phone screen. Log any screen that fails.
- Print format: one bilingual English and Nepali `Sales Invoice` with company logo, `"Copy # of Original"`, and `"Credit / क्रेडिट"` labels.
- Money in NPR with ERPNext's default formatting. Users type rupees.

## Escape Ladder (Use the Lowest Level That Works)
1. **Configuration:** Custom Field, Property Setter, Role Profile, User Permission, standard setting.
2. **Scripts:** Server Script or Client Script.
3. **Hooks:** `doc_events` or fixtures in `dpx_logistics`.
4. **Override:** A method or class override only where no hook reaches. Never on a DocType owned by `nepal_compliance`.
5. **New DocType:** Only `DPX Settings` is pre-approved.

If a need seems to require level 4 or 5, stop and ask.

## Reuse Before Create
Before building anything, search ERPNext, HRMS, and `nepal_compliance` for an existing DocType, field, report, or hook. Use it if it fits. Extend it with configuration if it almost fits. Build new code only if neither works, and log why in `context/customization-log.md`.
