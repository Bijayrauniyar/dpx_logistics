# Runbook — `dpx_logistics`

## Daily Commands
Wrapper script at `dpx-deploy/scripts/dpx` (created in ticket `T-002` if not present; verified absent at `dpx-deploy/scripts/` during `T-001`):
- `dpx up`: start the stack on port `8080`
- `dpx status`: service health. Expected: all services `Up`, `db` healthy, `configurator` `Exited (0)`
- `dpx logs [service]`: follow logs, default `backend`
- `dpx shell`: shell inside `backend`
- `dpx bench <args>`: run `bench` on site `frontend`
- `dpx down`: stop the stack, keep data. **NEVER** add `-v`.

## Rules
- **NEVER** run `docker system prune -a` or `docker volume prune`.
- Stop unrelated containers only with Bijay's approval.
- Do **NOT** use `frappe_docker`'s `pwd.yml` (verified in `frappe_docker/pwd.yml` line 3: it pulls `frappe/erpnext:v16.63.0`).
- Build the image only in a ticket that changes the app list. A new app is added only through a ticket: create its repo, add it to `dpx-deploy/apps-base.json`, rebuild with a new tag (`dpx-express:dev-1`, `dev-2`), and install on `frontend`. **NEVER** overwrite a tag.
- The app list reaches the build as a secret file (`--secret id=apps_json,src=...`). It is not a build argument (verified in `frappe_docker/images/layered/Containerfile` line 15: `RUN --mount=type=secret,id=apps_json,target=/opt/frappe/apps.json,uid=1000,gid=0`). Verify this before any rebuild.
- Use `--no-cache` when app contents must refresh. Cached layers can hide a broken app list.
- Test runs:
  ```bash
  dpx bench run-tests --app dpx_logistics
  ```

## Access
- Site URL: `http://localhost:8080`
- Site: `frontend`. Admin login and passwords are local test values, stored outside git. Change them before any shared use.

## Backup Before Any Migration
```bash
dpx bench backup --with-files
```
(Show the command and get explicit approval before running.)

## Production Scope
Production deployment is out of scope for Phase 1. Local passwords, no HTTPS, and no automated offsite backups mean nothing here is production-ready.
