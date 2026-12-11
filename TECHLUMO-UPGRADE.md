# Upgrading this Umami fork (Tech Lumo runbook)

How we upgrade umami.techlumo.com to a new upstream Umami release. First used for 2.19.0 to 3.5.1 (2026-12-11, PR #1).

## Setup

- Repo: TechLumo/TechLumo-umami, a fork of umami-software/umami. The remote `upstream` points at the original project.
- Hosting: the Netlify site techlumo-umami builds from `master`.
- Database: the Supabase project "Umami" (Free plan, Postgres 17). There is no point-in-time recovery, so **our own pg_dump is the only rollback**.
- Client sites load `<script defer src="https://umami.techlumo.com/script.js">`. If Umami goes down, client sites still load normally. We only lose pageviews until it's back.

## The one-way step

Every production build runs `scripts/check-db.js`, which runs `prisma migrate deploy` against `DIRECT_DATABASE_URL`. **Merging to master migrates the live database.** Everything below exists to test that step before it happens for real.

## Fork-specific settings to keep

- `netlify.toml`:
  - `[build.environment] PNPM_VERSION`: must match `engines.pnpm` in package.json. Netlify's default pnpm fails at install otherwise. **Update it whenever upstream changes that version.**
  - `[context.deploy-preview.environment]` and `[context.branch-deploy.environment]` set `SKIP_DB_MIGRATION = "1"`. Previews use the production `DATABASE_URL`, so without this a PR build would migrate the live database. Our Netlify plan can't scope env vars per context in the UI, which is why these live in netlify.toml.
- Netlify env vars: `DATABASE_URL` (Supabase pooler, 6543), `DIRECT_DATABASE_URL` (pooler, 5432), `APP_SECRET` (required since v3; the app won't start without it) and `NODE_VERSION`.

## Steps

1. **Read the release notes** for every version between ours and the target. Look for:
   - new required env vars (v3 added `APP_SECRET`)
   - Node and pnpm version changes
   - breaking changes
   - the list of new folders in `prisma/migrations`

   Check whether any new migration rewrites or indexes `website_event` or `session`; those are the big tables.

2. **Back up the live database** with the Postgres 17 client on Phil's PC (`C:\Program Files\PostgreSQL\17\bin`). Use the Supabase **Session pooler** string (port 5432). The direct `db.*.supabase.co` host is IPv6-only on the Free plan. If the URL ends in `?pgbouncer=...`, remove that part.
   ```powershell
   $bin = "C:\Program Files\PostgreSQL\17\bin"
   & "$bin\pg_dump.exe" -d "<session pooler URL>" -n public -Fc -f C:\Users\techl\Backups\umami\umami-pre-<version>-<date>.dump
   & "$bin\pg_restore.exe" -l <that file> | Select-String "TABLE DATA"   # expect every public table
   ```
   Never put dumps in the repo; they contain visitor data.

3. **Branch and merge upstream:**
   ```bash
   git fetch upstream --tags
   git checkout -b upgrade-umami-<version>
   git merge <tag>
   ```
   Expect conflicts in `netlify.toml`. Keep our additions.

4. **Restore the backup into the local Postgres and test the migrations on real data.** The local server runs as the Windows service postgresql-x64-17 (localhost only; user `postgres`, password `postgres`).
   ```powershell
   $env:PGPASSWORD = "postgres"
   & "$bin\createdb.exe" -h localhost -U postgres umami_test
   & "$bin\pg_restore.exe" -h localhost -U postgres -d umami_test --no-owner --no-acl <dump>
   ```
   An error saying "schema public already exists" is harmless. Compare row counts (`website_event`, `session`, `website`) with Supabase.

5. **Build and run locally against the copy.** Create a temporary `.env` (gitignored):
   ```
   DATABASE_URL=postgresql://postgres:postgres@localhost:5432/umami_test
   DIRECT_DATABASE_URL=postgresql://postgres:postgres@localhost:5432/umami_test
   APP_SECRET=local-test-only
   ```
   Install the pnpm version from `engines` (`npm i -g pnpm@<version>`), then run `pnpm install`, `pnpm build` and `pnpm start`. The build log should show each "Applying migration" line and "Database is up to date".
   - Log in at localhost:3000 with your normal Umami login and check your sites and their stats.
   - Recheck the row counts.
   - The build rewrites a few generated files with LF line endings. Discard them with `git checkout --`.

6. **Check Netlify** for any new required env vars and the Node version. Remember that a missing runtime env var still builds fine, then fails on every request.

7. **Open a PR and check the deploy preview.** It should build with no migrations. Confirm Supabase's `_prisma_migrations` count hasn't changed.

8. **Go live:** take a fresh backup (step 2), then merge the PR. Afterward:
   - The deploy is ready.
   - `_prisma_migrations` shows the new count with nothing failed.
   - New `website_event` rows are appearing.
   - You can log in and see your stats.

9. **Clean up:** drop `umami_test` (`dropdb`), delete the local `.env`, and keep both dumps.

## Rollback

Redeploy the previous production deploy in Netlify **and** restore the pre-merge dump. The old code won't run against the new schema.
```powershell
& "$bin\pg_restore.exe" -d "<session pooler URL>" --clean --if-exists --no-owner -n public <dump>
```
