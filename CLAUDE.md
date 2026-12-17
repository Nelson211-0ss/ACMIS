# ACMIS

A multi-tenant academic management system. One control-plane database holds the
universities; each gets its own `acmis_t_<slug>`. Fourteen Next.js apps over one
FastAPI service, in a pnpm/turbo monorepo.

**South Sudan is the priority deployment.** The demo tenant that ships in the
repo is Ugandan — Kampala Institute of Technology, UACE results, districts — and
that is seed data, not the target. The `Applicant` columns are deliberately
generic (`district_of_origin`, `nationality`, `country_code`); South Sudanese
reference data (SSCSE subjects, the ten states and three administrative areas,
+211 numbers that are nine digits beginning `9`) lives in
`apps/apply/src/lib/south-sudan.ts`. Do not reach for the demo tenant's
vocabulary when writing applicant-facing copy.

## Layout

| Path | What |
| --- | --- |
| `apps/*` | Fourteen Next.js apps, one per module. Each has its own port in `package.json`. |
| `packages/ui` | The design system. Imported by every app. |
| `packages/api-client` | The typed HTTP client and the API's types. |
| `packages/auth` | Session handling, `requireUser`, middleware. |
| `services/api` | The FastAPI service, its models, policies and CLI. |
| `legacy/ssu-portal` | A previous South Sudan deployment. Reference only — not built. |

## The rules that bite

These are conventions the codebase enforces by comment rather than by lint. The
reasoning is written at each site; this is the index.

**A failed request is not a zero.** Never write `.catch(() => null)` on a call
whose result becomes a figure. Use `attempt()` from `@acmis/api-client`: it keeps
*no rows*, *forbidden* and *service down* apart, and hands back a `problem` that
`StatTile`, `ChartFrame` and `DataTable` take as `unavailable`. It rethrows 401s
(the auth layer redirects) and anything that is not an `ApiError` or
`TransportError` (a real defect belongs in `error.tsx`). A dashboard that renders
`0` when the ledger is unreachable is the bug this exists to prevent.

**`unavailable` is checked before `empty`.** Both have zero rows. Whichever
branch runs first decides whether a dead service reads as "nothing to do today".

**Amber and gold text use `--warning-text` and `--gold-text`.** The
`-foreground` tokens are the ink for text *on* the solid fill, so they are dark
in both themes; used on a card in dark mode they measure about 1.05:1 and cannot
be read. The only correct `text-warning-foreground` in the system is the
impersonation banner in `AppShell`, which is the one solid `bg-warning`.

**Route skeletons carry the chrome.** Each app's shell is rendered by the *page*
(`<FinanceShell>` wraps the body), not by `layout.tsx`, so a `loading.tsx`
containing only the page body blanks the rail on every navigation. The skeletons
in `packages/ui/src/components/page-skeleton.tsx` draw the rail and header
themselves, at the same measurements. A skeleton must sit where the real content
lands — if it does not, the page still jumps and the skeleton bought nothing.

**`error.tsx` and `not-found.tsx` fetch nothing.** An error page that asks the
API for a crest fails exactly when the API is what failed. Everything on them
comes from `lib/config.ts` at compile time.

**Breadcrumbs use `RecordTrail`.** Not a hand-rolled `<nav>`. Chevrons, not
slashes, because call numbers contain slashes.

**Module accents stay in the chrome.** `--module` appears on the rail edge, the
module chip and the active nav marker. Fills and buttons stay Senate Blue in
every app, so a Save button never changes colour between modules.

**Figures use the numeral face.** Tables and `.tabular` get Overpass, which has
real tabular figures; the interface face does not, and `tabular-nums` alone does
nothing there.

**Semantic colour is never decorative.** `success` means a fee cleared or a
result approved; `warning` means an action is still owed; `destructive` means a
record leaves the system. A dashboard that paints half its tiles green teaches
staff to ignore the colour.

## Running it

```bash
docker compose -f infra/docker-compose.yml up -d postgres redis
pnpm install
cd services/api && ./scripts/with-venv.sh python -m acmis.cli control-migrate
./scripts/with-venv.sh python -m acmis.cli control-seed
./scripts/with-venv.sh python -m acmis.cli demo
./scripts/with-venv.sh uvicorn acmis.main:app --port 8000
cd ../.. && for a in apps/*/; do cp "$a/.env.example" "$a/.env.local"; done
pnpm dev
```

Two things that waste an hour if you do not know them:

- **Compose publishes Postgres on 5433, the API defaults to 5432.** Put
  `ACMIS_CONTROL_DATABASE_URL` and `ACMIS_TENANT_DATABASE_URL_TEMPLATE` in
  `services/api/.env` pointing at 5433. That file is gitignored.
- **The demo seeds applicant emails on `@applicants.demo.local`**, which
  `EmailStr` rejects as a reserved TLD. Registration through the API needs a
  real-looking domain.

Demo sign-in is a staff number and the password in
`services/api/acmis/modules/tenancy/demo.py` — `STF/009` is the bursar,
`STF/007` the academic registrar, `STF/019` the librarian.

## Checks

```bash
pnpm typecheck && pnpm lint && pnpm build
```

`turbo run build` is the honest gate: typecheck alone misses Tailwind class
names, which fail silently when a utility does not generate.

**There is no CI.** No `.github/workflows` exists, so nothing gates a pull
request. Run the checks yourself before saying a branch is ready.

## Known traps

- **`packages/auth/src/server.ts`**: `requireUser` calls `clearSession()` during
  a page render when a session has lapsed, and Next forbids mutating cookies
  outside a Server Action or Route Handler, so it throws. Production carries a
  patch for this that the repo does not.
- **`~/Projects/acmis-deploy/acmis-eziposts-deploy.patch`** no longer applies —
  it fails on `packages/auth/src/server.ts`, `turbo.json` and
  `infra/docker-compose.prod.yml`. A deploy from `HEAD` is not a mechanical step
  until somebody reconciles it.
- **`mypy` reports pre-existing `keyset_page` typing errors** in
  `services/api/acmis/routers/admissions.py`. Follow the existing pattern rather
  than fixing it piecemeal.
- **`apps/learning` links to `/engagement`, which has no page.** The nav item is
  a dead link that lands on the not-found boundary.
- **The public API returns narrower projections than the full records.**
  `/public/admission-schemes` returns `PublicAdmissionScheme`, which has no
  `status` field. Typing it as the full record once hid a filter that silently
  rejected every row.

## Writing style

Comments in this codebase explain *why*, not *what*, and they name the failure
the code prevents. Match that. A comment that restates the line above it is
noise; one that records the bug somebody already hit is the reason the next
person does not hit it again.
