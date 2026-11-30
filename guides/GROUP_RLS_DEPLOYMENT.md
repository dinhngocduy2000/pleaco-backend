# Group row security deployment

The API connects as `pleaco_app`. The `db-migrate` Compose service uses the
database initialization credential to create or update that role, run Alembic,
and grant only the application table privileges. The API starts only after
`db-migrate` succeeds. Set a distinct `APP_DB_PASSWORD` in deployment
configuration before running Compose. Keep `POSTGRES_USER` and
`POSTGRES_PASSWORD` available only to the database and migration services.

For a new deployment, run `docker compose up -d --build`. For an existing
development volume, rerun `docker compose up -d --build --force-recreate
db-migrate api` after setting `APP_DB_PASSWORD`. Migrations remain owned by the
initialization role; do not run Alembic through the API container.
Local Alembic CLI commands require an exported `DATABASE_URL` for the
initialization role.

At startup, the API rejects a superuser, a role with `BYPASSRLS`, or an owner
of a protected table. Confirm `current_user = pleaco_app`, that its
`rolsuper` and `rolbypassrls` values are false, and that the protected tables
have both `relrowsecurity` and `relforcerowsecurity` enabled. Exercise login,
group creation and switching, invitations, map and robot operations, and
robot event handling in staging before the first production launch. Track
policy errors and query latency after release.

The downgrade removes the policies, RLS settings, helper functions, and the
composite robot/map constraint. It does not remove data or the app role.
Deployment rollback therefore requires a prior application build and a
deliberate migration downgrade with the initialization credential.
