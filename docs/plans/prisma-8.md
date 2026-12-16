# Plan: upgrade to Prisma 8 in one pass

Status: draft, 25 November 2026. Supersedes step 2 of item 5 in `actions-todo-2026-11-02.md`. When the work starts, its decisions get ADRs (listed under [Decisions](#decisions-to-make-before-phase-1)).

## Why

Prisma 8 is out as a release candidate. It replaces the generated `PrismaClient` with a contract-based client (`@prisma/orm-postgres`) and replaces `prisma migrate` with its own migrations. We'll upgrade in one pass, following Prisma's [ORM 6 or 7 to 8 (PostgreSQL) guide](https://www.prisma.io/docs/guides/upgrade-prisma-orm/postgresql) and the `prisma-postgres-upgrade` skill (`.agents/skills/prisma-postgres-upgrade/`). We won't move one route at a time.

The upgrade also clears most of the open `npm audit` findings. Prisma 8's CLI no longer depends on `@prisma/config`, `@prisma/dev` or `mysql2`, so the vulnerable packages under them go too.

The work has two phases:

- **Phase 0**, on a `fix/` branch: audit fixes and the Node.js changes Prisma 8 needs. Each one is small, is worth having even if Phase 1 slips, and makes the Prisma diff smaller.
- **Phase 1**, on `plan/prisma-8`: the upgrade itself.

## Where things stand

`npm audit --omit=dev` on 25 November 2026 (`main` at `5cecdab`) reports 7 high and 2 moderate advisories. That's one more high than on 3 November: `effect`, which is new.

| Package (path) | Severity | Advisories | Cleared by |
| --- | --- | --- | --- |
| `@graphql-tools/utils` 11.2.2 (`graphql-yoga` 5.24.1) | High | GHSA-7mx3-vvmw-hjmv, GHSA-c4qx-w738-7hr3 | Phase 0: `graphql-yoga` 5.24.6 |
| `qs` 6.16.0 (`@annotorious/react` › … › `url`, and `@lhci/cli`) | Moderate | GHSA-6pq8-jhm2-2vcw | Phase 0: `npm update qs` |
| `mysql2` 3.15.3 (`prisma`) | High | GHSA-3f6p-5ww8-9rcr, GHSA-rgwj-5xj2-c3m3 | Phase 0 (`prisma` 7.10.1), then gone in Phase 1 |
| `deepmerge-ts` 7.1.5 (`prisma` › `@prisma/config`) | High | GHSA-ggr8-5vv4-36mx | Phase 0 (`prisma` 7.10.1), then gone in Phase 1 |
| `effect` 3.20.0 (`prisma` › `@prisma/config`) | High | GHSA-7589-6fvf-x4pw | **Phase 1 only.** `@prisma/config` 7.10.1 still pins `effect` 3.20.0 |
| `fast-uri` 3.1.8 (`prisma` › `@prisma/dev` › `ajv`) | Moderate | GHSA-w74x-v6f9-j3xg and three others | Phase 0: `npm update fast-uri`, then gone in Phase 1 |

ADR 0015 (line 20) and the comment above the audit step in `.github/workflows/ci.yml` still say the open high advisories are all inside Prisma, with no fix available. That stopped being true in early November.

## Phase 0: before the upgrade

Branch `fix/npm-audit-and-node-24`. Every step is a version bump, with no code changes expected.

1. **GraphQL.** Set `graphql-yoga` to exactly `5.24.6`. This route is public, so it's the most urgent fix here.
2. **Prisma 7.10.1.** Move `prisma`, `@prisma/client` and `@prisma/adapter-pg` together to `7.10.1`. This brings in `mysql2` 3.24.4 and `deepmerge-ts` 8.0.2. It's worth doing even though Phase 1 replaces Prisma: Phase 1 depends on decisions and a release candidate, and may take weeks.
3. **Transitive packages.** `npm update fast-uri qs`. Both fixes are inside the existing ranges.
4. **`effect`.** Leave it until Phase 1, which removes it. It sits in the Prisma CLI's config loader, which reads only `prisma.config.ts` and never sees user input. An `overrides` entry would replace a version that `@prisma/config` pins exactly, and could break the CLI. Say this in the CI comment (step 7).
5. **Node.js 24, which Prisma 8 needs** (22.18+, 24.11+ or 26+). This is item 2 of the actions list:
   - Set `@types/node` to `^24`.
   - Add `"engines": { "node": ">=24.11" }` and an `.nvmrc` containing `24`.
   - The owner checks that the Vercel project's Node.js version is 24.x.
   - CI already runs Node 24. Local Node is 24.21.
6. **Check:** `npm audit --omit=dev` should show only `effect`. Then run `npm run lint`, `npm run typecheck`, `npm test`, `npm run build` and `npm run test:system` (API-01 to API-03 cover GraphQL).
7. **Fix the record.** Rewrite the comment above the audit step in `ci.yml` so it names the one remaining advisory and why it's allowed, and add a line to ADR 0015 saying the 12 October reason no longer holds. Don't raise the audit level yet: that comes after Phase 1 (step 9).

## Decisions to make before Phase 1

Each of these needs an answer from the owner, and most need an ADR.

### 1. Which Prisma 8 versions

- **The guide's pins:** `prisma` `8.0.0-rc.27` and `@prisma/orm-postgres` `8.0.0-rc.20`. The skill was verified against these. At rc.20, `DateTime` fields read as strings without an offset, so every `.toISOString()` and `.toLocaleDateString()` on a date needs changing. There are about ten: `src/app/images/[id]/page.tsx`, `src/lib/graphql/schema.ts` and `scripts/users.ts`.
- **The latest pair:** `prisma` `8.0.0-rc.35` with `@prisma/orm-postgres` `8.0.0-rc.25`. These match (`prisma` rc.35 depends on `@prisma/orm-toolchain` rc.25). The guide says later releases read `DateTime` as a `Date` again. The skill's warning against `@latest` applies only to apps deployed on Prisma Compute, and this one deploys on Vercel and Neon.

**Recommended: the latest pair, pinned exactly.** The date-handling code then stays as it is. The cost is that this pair wasn't the one the skill was tested with, so the checks in Phase 1 carry more weight.

Either way, this means running a release candidate in production. The alternative is to finish Phase 0 now and wait for Prisma 8.0.0. Phase 0 already clears every advisory with a user-facing path, so waiting costs little in security. This decision supersedes [ADR 0003](../adr/0003-prisma-orm.md).

### 2. How Auth.js stores sessions (the main blocker)

`src/auth.ts` uses `PrismaAdapter(db)` from `@auth/prisma-adapter`, with database sessions ([ADR 0007](../adr/0007-authjs-v5-beta.md)). That adapter needs a Prisma ORM 6 or 7 `PrismaClient` (`peerDependencies: @prisma/client <= 6.x` ranges). Prisma 8 has no `PrismaClient`, and the guide removes `@prisma/client` in its last step. Neither the guide nor the Auth.js docs say what to do about this.

| Option | For | Against |
| --- | --- | --- |
| **A. Write our own Auth.js adapter over the Prisma 8 client** (`src/lib/auth-adapter.ts`) | Tables stay as they are. It's about ten small methods for GitHub sign-in with database sessions: `createUser`, `getUser`, `getUserByEmail`, `getUserByAccount`, `updateUser`, `linkAccount`, `createSession`, `getSessionAndUser`, `updateSession`, `deleteSession`. Unit tests can cover it, and the sign-in system tests check it end to end. | We maintain it. Auth.js changes to the adapter interface become our job. |
| B. Switch to `@auth/pg-adapter` | Maintained by Auth.js. | It expects tables named `users`, `accounts`, `sessions` and `verification_token`. Ours are `"User"`, `"Account"` and so on, so we'd have to rename tables in production during the same change. |
| C. Keep `@prisma/client` 7 just for Auth.js | No new code. | It needs the Prisma 7 CLI to generate the client, but the `prisma` package is now Prisma 8. Two ORMs and two connection pools against Neon. It's the transitional state the guide tells us to end. |

**Recommended: A.** It changes ADR 0007, so it needs an ADR that supersedes that part of it.

### 3. GraphQL resolvers without the fluent API

The resolvers in `src/lib/graphql/schema.ts` use Prisma's fluent API (`findUnique(...).regions()`), which Prisma batches, so nested lists cost one query per level (`docs/architecture.md`, "Resolvers"). Prisma 8 has no fluent API and no batching like this.

- **Recommended:** load the nested data with `.include(...)` in the top-level resolvers (`image`, `images`, `collections`), and have the nested resolvers read what's already loaded. The API is read-only and small, so loading slightly more than a query asks for is acceptable.
- **Alternative:** a per-request DataLoader. That's closer to how it works today, but it's a new dependency and more code.

`src/lib/graphql/graphql.test.ts` replaces Prisma with an in-memory stand-in that copies the fluent API, so that stand-in has to be rewritten for the new client. The skill says not to change tests to make them pass. Here the test isn't wrong, but its stand-in copies the old client. The `test-writer` subagent should rewrite the stand-in, keep every assertion, and say so in the PR. API-01 to API-03 stay unchanged and are the real check.

### 4. Where the upgrade skills live

`.agents/skills/prisma-postgres-upgrade/` and `skills-lock.json` aren't committed. Claude Code finds skills in `.claude/skills/`, not `.agents/`, so neither an interactive session nor `agent:implement` will find this skill unless told the path. `npx prisma skills sync` (Phase 1, step 2) writes `prisma-8` and two other skills for each agent in the config's `skills.agents` list. The sandbox mounts placeholders over `.claude/skills` (ADR 0015), so the agent can't write there.

**Recommended:** the owner commits `.agents/skills/` and `skills-lock.json` to `main` along with this plan, and links or copies the skill into `.claude/skills/`. In Phase 1, the owner runs `npx prisma skills sync` outside the sandbox, with `skills: { agents: ["claude"] }`. Record this in [ADR 0017](../adr/0017-skills-and-subagents.md), or in an ADR that amends it.

### 5. TypeScript settings

The guide sets `"module"` and `"moduleResolution"` to `"nodenext"`, but that advice is for CommonJS apps built with `tsc`. Next.js needs `"bundler"`, and `resolveJsonModule` is already on. **Keep `tsconfig.json` as it is.** If importing `contract.json` fails to type-check, try the `with { type: "json" }` attribute before touching module settings.

## Phase 1: the upgrade

Branch `plan/prisma-8`, after this plan (with the decisions settled) and Phase 0 are on `main`. Steps follow the guide's numbering. Rules for this PR:

- **No schema changes.** The baseline has to match the tables already in production, and a revert has to stay safe (see [Rollout](#rollout)).
- **Every Prisma call moves to Prisma 8 in this PR.** CI builds from a fresh install, and there's no `prisma generate` to recreate the old client.

### Step 0: baseline

Before changing anything, run `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`, `npm run test:system` and `npm run test:perf`, and record each result in the PR. A check that already fails is reported as such, not fixed in this PR. Record `SHOW timezone` on the local database. The owner records it on the preview and production databases (Neon's default is UTC). CI's `postgres:17` service uses UTC.

### Step 1: install Prisma 8

- `npm uninstall prisma`, then install the pair from decision 1 with `--save-exact` (`prisma` as a dev dependency). `dotenv` is already installed.
- Keep `@prisma/client`, `@prisma/adapter-pg` and `src/generated/prisma` until step 6.
- Remove `prisma generate` from `postinstall`.
- Change the scripts that call `prisma migrate`:

| Script | Today | After |
| --- | --- | --- |
| `db:migrate` | `prisma migrate dev` | `prisma contract emit && prisma migration plan && prisma db migrate`, or split into `db:plan` and `db:migrate` |
| `prod:migrate`, `preview:migrate` | `prisma migrate deploy` | `prisma db migrate` |
| new `prod:sign`, `preview:sign` | | `prisma db sign`, through `scripts/with-keepass-env.sh` like the others |
| `scripts/worktree.ts` line 84 | `prisma migrate deploy` | `prisma db migrate` |
| CI `system` job, "Migrate" | `npx --no-install prisma migrate deploy` | `npx --no-install prisma db migrate` |

- **Check that the Prisma 8 CLI still has `prisma dev`.** `scripts/worktree.ts`, the README and ADR 0020 rely on it. `@prisma/dev` is no longer one of the CLI's dependencies, but the skill still mentions `prisma dev`. If it's gone, stop: local databases need a new approach and an ADR before going further.

### Step 2: the contract

- Replace `prisma.config.ts` with the Prisma 8 form (`definePrismaConfig` from `prisma/config`, `defineConfig` and `prisma7Schema("prisma/schema.prisma")` from `@prisma/orm-postgres/config`, `output: "src/prisma"`, `skills: { agents: ["claude"] }`). Keep `import "./scripts/load-env"` instead of `dotenv/config`, so `.env.local` still wins (ADR 0020). Drop `shadowDatabaseUrl` if Prisma 8 doesn't use a shadow database. If so, remove `SHADOW_DATABASE_URL` from `.env.example` and the worktree script, and note it in ADR 0020.
- Leave `prisma/schema.prisma` unchanged.
- `npx prisma contract emit`, then commit `src/prisma/contract.json` and `src/prisma/contract.d.ts`. Add them to `.prettierignore` and ESLint's ignores, as generated files.
- The owner runs `npx prisma skills sync` (decision 4).

### Step 3: migrations

- `npx prisma db sign` on the local database, then `npx prisma migration plan`, which writes `migrations/app/<timestamp>_baseline/`. Then `npx prisma db migrate`, which should print `(no operations)`.
- Check the baseline against production's tables: `DateTime` columns stay `timestamp(3)`, not `timestamptz(3)`. `npx prisma db verify` must pass.
- Commit the whole `migrations/` folder. Delete `prisma/migrations/`, including `migration_lock.toml`.
- Leave the `_prisma_migrations` table in every database. It keeps a revert possible.

### Step 4: point TypeScript at the client

No change, per decision 5.

### Step 5: rewrite the queries

- **The client.** Rewrite `src/lib/db.ts` with `postgres({ contract, url })` from `@prisma/orm-postgres/runtime`. Keep the one-client-per-process global for hot reloads. `prisma/seed.ts`, `scripts/users.ts` and `scripts/mcp-playwright.ts` each build their own `PrismaClient`: have them import a shared factory instead.
- **Call sites** (about 50, from a search for `db.<model>.<method>`): `src/app/images/[id]/actions.ts` (17), `prisma/seed.ts` (10), `src/lib/graphql/schema.ts` (6, decision 3), `scripts/users.ts` (5), `scripts/mcp-playwright.ts` (4), `src/app/(site)/upload/actions.ts` (3), `src/app/(site)/page.tsx` (2), `src/lib/duplicates.ts`, `src/app/images/[id]/page.tsx`. Use the mapping table in `references/client-api-mapping.md`, and the synced `prisma-8` skill for the rest.
- **Patterns that change shape:**
  - `upsert` (upload actions, seed, `mcp-playwright.ts`): top-level upsert exists. Nested upserts don't.
  - Interactive transactions (`tx.collection.upsert` in the seed): use `db.transaction(async (tx) => …)` and `tx.orm`.
  - `$queryRaw` in `src/lib/duplicates.ts` (the `bit_count` similarity query): use `db.raw.sql` with `.returnsRow(...)`. Keep the SQL exactly as it is, so ADR 0010's behaviour doesn't change.
  - `include` and `_count`: counts land on the relation's key.
  - `@unique` lookups (`User.email`, `Image.sha256` and others): `.where({...}).first()`, not `whereUnique`.
  - Error handling: no `P2002` or `P2025` codes appear today. If a rewrite needs one, use `sqlState` `23505` or the runtime's no-rows code.
  - Increments: none found. If one turns up, use raw SQL or a transaction.
- **Auth.js:** the adapter from decision 2, with unit tests next to it.
- **Leftovers the compiler misses:** `grep -rn "_count\|toISOString\|generated/prisma\|@prisma/client" src scripts prisma e2e`.

### Step 6: remove Prisma 7

- `npm uninstall @prisma/client @prisma/adapter-pg @auth/prisma-adapter`. Keep `pg` and `@types/pg`: the clean-up Lambda in `infra/` uses `pg` directly and isn't part of this change.
- Delete `src/generated/prisma` and `node_modules/.prisma`, and remove `/src/generated/prisma` from `.gitignore` and `/src/generated/` from `.prettierignore`. Then do a fresh `npm ci`.
- **Next.js bundling:** if `next build` fails on `@prisma/orm-postgres`, add it to `serverExternalPackages` in `next.config.ts`, and read `node_modules/next/dist/docs/` first (AGENTS.md).

### Step 7: check again

- The same commands as step 0, plus `npx prisma db verify`. Compare each result with step 0 in the PR.
- Run the app locally and click through sign-in, upload (including the duplicate warning), drawing, editing and deleting regions and annotations, collections on the home page, and `/api/graphql`.
- Run `npm run test:system` in full: the PR touches the image page, uploads, sign-in and server actions.
- `npm audit --omit=dev` should now be clean.

### Step 8: docs

- New ADRs for decisions 1, 2, 3 and 4. Supersede ADR 0003, and mark ADR 0007 as amended.
- README: replace the `prisma generate` paragraph (line 92) and the `db:*` table. `npm install` no longer generates a client.
- `docs/architecture.md`: the folder list (`src/generated/prisma`, `prisma/`), the GraphQL resolver notes and the Auth.js adapter.
- ADR 0020 if `SHADOW_DATABASE_URL` goes. `CLAUDE.md`'s `db:migrate` line.
- Add risks to `docs/discovery/risks.md`: running a release-candidate ORM in production, and maintaining our own Auth.js adapter.

### Step 9: block CI on high advisories

If `npm audit --omit=dev` is clean after step 7, change the audit step to `--audit-level=high`, in a new ADR that supersedes that part of ADR 0015. This can be a small PR straight after Phase 1.

## Rollout

The owner does these. The agent can't reach the preview or production databases.

1. **Before merging:** run `npm run preview:sign` and `npm run prod:sign`. Signing writes a marker and changes no tables, so the Prisma 7 app keeps working on a signed database.
2. Deploy the branch to a Vercel preview against the preview database. Check sign-in, an upload and an annotation there, and watch the function logs for connection errors. Neon's pooled connection string (`-pooler`) matters more now, because the Prisma 8 runtime manages its own connections. Confirm production's `DATABASE_URL` uses the pooled host.
3. Run `npm run prod:migrate`, which should print `(no operations)`. Then merge with `/release`.
4. **To roll back:** revert the merge. Because this PR changes no tables and `_prisma_migrations` stays, the Prisma 7 app runs against the same database. This only holds until the first Prisma 8 schema change, so don't make one until the upgrade has run in production for a while.

## Out of scope

- Items 3 (the clean-up Lambda's Node runtime) and 4 (the Geist font) of the actions list.
- Dropping `_prisma_migrations`.
- Prisma Compute, and moving off Neon or Vercel.

## Done when

- Phase 0 is merged and `npm audit --omit=dev` shows only `effect`.
- Phase 1 is merged: nothing imports `@prisma/client` or `src/generated/prisma`. `prisma db verify` passes locally and in production. Every check in step 0 gives the same result as before. Sign-in, uploads and the GraphQL API work on the live site.
- `npm audit --omit=dev` is clean, and CI blocks on high advisories.
