# CLAUDE.md — Agentic Angular Boilerplate

Project context for Claude Code. Read this first, then [`DESIGN.md`](DESIGN.md) **before writing
any UI**. For anything about sign-in, read [`docs/auth/README.md`](docs/auth/README.md).

> **This is `aj-boilerplate-fe`, the frontend half of a three-repository set** (ADR-0006), derived
> from [`aj-boilerplate-fs`](https://github.com/Emadkhanqai/aj-boilerplate-fs). The API and the Auth
> service live in [`aj-boilerplate-be`](https://github.com/Emadkhanqai/aj-boilerplate-be). Change
> the source in `fs` and re-derive; do not hand-edit shared files here.

> **HARD RULE — secrets.** Never put a secret, password, API key, token, connection string,
> certificate, or any credential in this file, in a prompt, in a commit message, in an ADR, in a
> spec, or in any other context file. Ever. `apps/web/public/env.js` and
> `apps/web/src/environments/*` hold **placeholders only**; the one runtime setting the SPA reads
> (`AUTH_MODE`) is written by `docker/40-env.sh` at container start. If you find a credential
> committed, treat it as an incident: rotate it, then remove it.

---

## What this is

A runnable starting point for a new web front end: an Angular 21 + Nx + PrimeNG workspace, an API
client whose TypeScript types are *generated* from the API's OpenAPI document, an offline MSW demo
mode, **the nginx gateway** that authenticates the browser's session cookie and injects the API's
JWT, a quality gate, and a committed `.claude/` harness.

It contains **no business domain**. Two things are shipped built:

- `libs/feature-items` — the **sample** vertical slice, designed to be **deleted** once you have
  copied its shape.
- The **"What's new" feature spotlight** — a real, domain-free module to **keep**; see
  [docs/whats-new.md](docs/whats-new.md).

It talks to an API it does not own, and with `AUTH_PROVIDER=embedded` to an **Auth service**
(`AjBoilerplate.Auth`). `libs/feature-admin` holds the Users & roles and Sign-in history pages (both
`canAdminister`-gated), and the top bar has a portal switcher fed by `GET /api/v1/me/portals`. The nginx
gateway passes the Auth service's own CSP through, alone, for `/auth/handoff`
(`docker/check-gateway-config.sh` checks it). Both live in `aj-boilerplate-be`; the combined tree, with a one-command
local stack that includes sign-in, is `aj-boilerplate-fs`.

## The gateway and the two switches

`docker/nginx/` holds three nginx profiles; `docker/16-nginx-profile.sh` copies one into place at
container start, and `docker/40-env.sh` writes `env.js`.

| Variable | Default | Meaning |
|---|---|---|
| `AUTH_MODE` | `gateway` | `gateway` or `dev`. `dev` is a role picker and an **ungated** `/api/` proxy: UI work and demos only. Any other value stops the container. |
| `AUTH_PROVIDER` | `embedded` | `embedded`: this container is the gateway (`auth_request` against `AUTH_UPSTREAM`, JWT injection). `usp`: static files only; the Al Jazeera USP platform's shared gateway does the rest. |
| `API_UPSTREAM` | `http://api:8080` | where `/api/` goes (`embedded`, `dev`) |
| `AUTH_UPSTREAM` | `http://auth:8080` | the Auth service (`embedded`) |

**Auth non-negotiables** (the contract's invariants that live on this side; the whole contract is
[docs/auth/gateway-contract.md](docs/auth/gateway-contract.md), and a change to one part is a change
to all four):

1. **The browser holds no token.** No token in `localStorage`/`sessionStorage`, no `Authorization`
   header from the SPA, no browser OIDC client.
2. **Only a `401` becomes a login redirect.** A 403 and a 503 never do.
3. **nginx overwrites** `Authorization`, `X-Usp-Session-Id`, `X-Usp-Session-Started-At` and blanks
   `Cookie` on `/api/`; hides `/auth/validate`, `/auth/events` and `/internal/` (404); and hides
   `X-Auth-Jwt` from browsers. Keep it so. `proxy_buffer_size 8k` on the validate subrequest is
   what stops a large JWT turning into a 500.
4. **Never log** `Authorization`, `X-Auth-Jwt`, cookies or query strings. The gateway's access log
   is JSON with the query-stripped path.

## Making it yours (do this first)

1. **Nx identity** — rename the `@aj-boilerplate` scope in `tsconfig.base.json` `paths`, in every
   library `package.json` / `project.json`, and in every import statement. Rename `web` and
   `web-e2e` if you want different names; they appear in `apps/*/project.json`, `nx.json` and CI.
2. **Design** — fill in [`DESIGN.md`](DESIGN.md), then update `apps/web/src/design/tokens.css` and
   `apps/web/src/styles/app-preset.ts`. Replace the brand block in
   `libs/shell/src/lib/sidebar/sidebar.ts` and the hero copy in
   `apps/web/src/app/pages/login-page/login-page.ts`.
3. **Permissions** — replace `ROLES`, the capability maps and `PERMISSION_CAPABILITIES` in
   `libs/auth/src/lib/roles.ts` with your model, and the nav entries in
   `libs/shell/src/lib/nav-config.ts`. They must match the roles your API and Keycloak issue.
4. **API** — `generate:api` reads `docs/api/openapi.json`. This repository has no backend to produce
   it, so keep that file current with the API you actually talk to, then regenerate
   `libs/data-access/api-types`.
5. **Sample feature** — build your first real feature by copying `libs/feature-items`, then delete
   it (its README lists every step).
6. **Auth provider** — outside Al Jazeera USP keep `AUTH_PROVIDER=embedded` and deploy the Auth
   service from `aj-boilerplate-be`; inside USP set `usp`. See
   [docs/auth/setup.md](docs/auth/setup.md).
7. **Docs** — replace `README.md` and continue the ADR series at `0014` (keep ours as `0001`–`0013`
   history or delete them).

## Stack

Angular 21 · Nx monorepo · PrimeNG 21 · TanStack Query · Vitest · Playwright · MSW.

## Layout

```
apps/
  web/          the application: bootstrap, routes, design CSS, MSW mocks, public pages (login, signing out, access denied)
  web-e2e/      Playwright journeys + the axe-core accessibility gate
libs/
  auth/                    gateway/dev providers, guards, role -> capability map. NO tokens.
  data-access/api-types/   GENERATED from OpenAPI. Never hand-edited.
  data-access/api-client/  the only place that talks HTTP
  shared/ui/               presentational components, no feature knowledge
  shared/util/             formatters and helpers, no UI, no HTTP
  shell/                   sidebar, top bar, layout, nav config
  feature-items/           SAMPLE FEATURE — read it, copy it, delete it
```

**Import direction is enforced, not advisory:** `app → feature → shared`. `shared/*` never imports
a feature; features never import each other. The rule lives in `@nx/enforce-module-boundaries`
(`eslint.config.mjs`) and lint fails if you break it. If two features need the same thing, it
moves to `shared/*` — it does not get imported sideways.

## Non-negotiables

1. **Standalone components, signals, `OnPush`, `inject()`.** No NgModules. No constructor
   injection. No `ChangeDetectionStrategy.Default`.
2. **Strict TypeScript. No `any`, ever** — not in tests, not "temporarily". Use `unknown` and
   narrow it.
3. **PrimeNG only.** No bare `<button>`, `<input>`, `<select>`, `<textarea>`, or hand-rolled
   `<table>` in a template. Dropdowns are searchable and A–Z sorted (`sortByLabel`) by default.
   *One documented exception:* `libs/shared/ui/src/lib/whats-new-modal` — a bespoke "What's new"
   spotlight with its own markup, literal colours, and keyframe animations. It is a one-off
   marketing surface that must not look like the rest of the app and has no PrimeNG equivalent;
   the exception is scoped to that component, is explained in its class comment, and does not
   extend to accessibility (it carries its own `role="dialog"`/`aria-*` wiring). Do not cite it
   as precedent for anything else.
4. **API types are generated.** `npm run generate:api` reads `docs/api/openapi.json` and writes
   `libs/data-access/api-types/src/lib/generated.ts`. Never hand-edit it, and never re-declare a
   backend DTO anywhere else. If you need a shape the API does not expose, change the API.
   (`types.ts` beside it is hand-written on purpose: the generated shapes are all optional and lose
   the `status` union, so the sample `Item` types and the `ApiResponse<T>` envelope live there until
   the OpenAPI document declares required properties and enums.)
5. **Versioned endpoints only** — `/api/v1/...`.
6. **The `ApiResponse<T>` envelope is unwrapped centrally** by `envelopeInterceptor`. Feature code
   never touches `.data`. A `success: false` body becomes a thrown `ApiError` whatever the HTTP
   status.
7. **Every data view handles loading, error, empty, and success.** All four. See
   `libs/feature-items/src/lib/item-list-page/item-list-page.html`.
8. **Role-aware UI is never a security boundary.** Capability checks (`auth.capabilities()`) hide
   things for clarity; the backend authorizes every request independently. Never implement a
   permission by hiding a button.
9. **No `innerHTML` with user content.** Angular escapes interpolation by default — keep it that
   way. `[innerHTML]`/`bypassSecurityTrust*` need an explicit review comment justifying them.
10. **Components ≤ 300 lines.** Past that, split: a container that fetches and a presentational
    child, or extract pure logic into a `*-support.ts` file that can be unit-tested directly.
11. **The browser holds no token.** Never store one in `localStorage`/`sessionStorage`, never attach an
    `Authorization` header from the SPA (nginx overwrites it anyway), never add a browser-side OIDC
    client. Sign-in is a full-page navigation to `/auth/login`; see `docs/auth/gateway-contract.md`.
    The SPA learns the user only from `GET /api/v1/me`.
12. **Only a 401 becomes a login redirect.** A 403 is a verdict and a 503/"access check unavailable"
    is an outage; neither starts a sign-in. `403` with `X-Usp-Access: revoked` opens the
    access-revoked dialog, whose only action is to sign out.
13. **No secrets in the repo.** `src/environments/*` and `public/env.js` hold placeholders only. The
    one runtime setting the SPA reads is `AUTH_MODE` (`gateway` | `dev`), written to `env.js` at
    container start by `docker/40-env.sh`. `AUTH_PROVIDER` is read by nginx, not the browser.

## Bundle budgets

Three budgets in `apps/web/project.json`. That file is schema-validated JSON and cannot carry
comments, so the reasoning lives here — change one, change this.

| Budget | Warn / error | Measured today | Catches |
|---|---|---|---|
| `initial` | 1.2mb / 1.6mb | **971.34 kB** | A feature imported eagerly that should have been lazy |
| `anyScript` | 900kb / 1.2mb | **744.35 kB** (largest chunk) | A single chunk ballooning — **including lazy ones**, which `initial` cannot see |
| `anyComponentStyle` | 10kb / 14kb | ~8 kB (the What's New modal) | A component carrying too much bespoke CSS — see ADR-0007 |

The `initial` and largest-chunk figures rose by about 85 kB and 77 kB when the two blocking
dialogs (access changed / access removed) moved into the root component: PrimeNG's `Dialog` is now
in the initial chunk instead of a lazy one. Budgets were left alone; the warning is still ~24% away.

Two things worth knowing before you touch these numbers:

- **The units are decimal.** `1kb` is 1000 bytes, not 1024. Verified, not assumed: an 880kb
  ceiling reports *"Budget 880.00 kB was not met by 6.85 kB with a total of 886.85 kB"*, which only
  reconciles at 1000. Getting this wrong overstates your headroom by about 2.4%.
- **Headroom is deliberate**, and each warning sits ~35% above what is measured today. ADR-0007
  records why: the `anyComponentStyle` budget was once set flush against the then-current size, and
  the very next legitimate addition tripped it by ten bytes. A ceiling set to hug today's size is a
  tripwire, not a budget. When one of these fires, the first question is what grew and why — not
  what number would make it stop.

## Optimistic concurrency

Any editable record carries a `rowVersion`. Read it with the record, send it back on update, and
when the server answers **409**, tell the user plainly that *someone else changed this* and offer
a reload. Never retry a rejected write silently — that is how one user's change erases another's.
`apiErrorMessage()` already produces the right copy; `item-form-page.ts` shows the whole pattern.

## State

- **Server state → TanStack Query.** Query keys include every parameter that changes the result
  (page, page size, search). Invalidate after mutations; do not hand-patch the cache unless you
  can explain why.
- **Local UI state → signals.** `signal`, `computed`, `effect` (sparingly — an `effect` that
  writes signals usually wants to be a `computed`).
- No global mutable stores.

## Commands

```sh
npm install

npx nx serve web                      # dev server; defaults to AUTH_MODE=dev (role picker), no proxy to an API
npm run dev:offline                   # same as `nx serve web --configuration=demo`: MSW-mocked API, no backend
npx nx build web                      # production build
npx nx run-many -t lint --all         # lint everything, incl. module boundaries
npx nx run-many -t test --all         # all unit tests
npx nx e2e web-e2e                    # Playwright journeys + axe (boots the demo build)
npm run generate:api                  # regenerate generated.ts from docs/api/openapi.json
```

## Definition of done

- `npx nx build web` succeeds with **no warnings**.
- `npx nx run-many -t lint --all` and `-t test --all` pass.
- Generated API types match the current OpenAPI document (regenerate, commit the diff).
- All four view states handled; keyboard-navigable; axe suite green.
- No `any`, no duplicated DTOs, no secrets.
- `npm run typecheck` passes. It does not read spec files or inline templates; the build covers templates.
- **Nothing is pushed without explicit approval.**

Locally, `/qa` runs the fast checks and only the slow tests the change affects. The full suite runs in CI on
the exact commit: `eng/verify.sh <sha>` pushes it to a temporary branch and waits for
`.github/workflows/verify.yml`. That is a push, so it needs approval too.

`VERSION` is the only place the version is written, and the footer shows it. This repository has no deploy
workflow: **whatever builds the image must call `eng/release-version-guard.sh`** and pass the `RELEASE_*`
build arguments ([how](docs/ci-gate-and-releases.md#2-the-version)).

## Adding a feature library

```sh
npx nx g @nx/angular:library --directory=libs/feature-<name> --standalone --prefix=app
```

Then: tag it `scope:feature-<name>` in `project.json`, add that tag to `eslint.config.mjs` (both
the `scope:app` allow-list and its own entry), add the path alias to `tsconfig.base.json`, add a
lazy route in `apps/web/src/app/app.routes.ts`, and add a nav entry in
`libs/shell/src/lib/nav-config.ts`. `libs/feature-items` is the worked example of all five.

## Repository rules

1. **No secrets in context.** See the rule at the top of this file.
2. **Never `git push` without explicit human approval**, on any branch, to any remote, every time.
   Committing is fine; pushing is a human decision.
3. **Two gates, in order.** Fast checks and affected tests pass locally before a push is proposed;
   the full suite passes in CI on that exact commit before it lands. No red check is pushed past, and
   a green is quoted only from a gate you have seen fail. SonarQube is optional (`SONAR_GATE=1`, or on
   request). See `.claude/standards/git-approval-policy.md` and `testing.md`.
4. **The build is clean.** `npx nx build web` with no warnings; a lint error is a failure.
5. **Respect the module-boundary rule.** If a change needs to break it, the design is wrong.
6. **PrimeNG only**; **generated types only** for API contracts.
7. **All four view states, keyboard-navigable, axe green.**
8. **One task per session, fresh context per task.**
9. **Human review is mandatory**, and never waived because an agent wrote the code. Keep pull
   requests to roughly 400 changed lines.
10. **Update the docs with the change.** A changed convention changes this file in the same PR; a
    decision lands with an ADR; a changed API contract changes the committed OpenAPI document and
    the generated types.
11. **Classify the task and state the model tier before the first tool call** (policy:
    [`.claude/model-routing.md`](.claude/model-routing.md)).
12. **"Done" means proven end to end.** Each acceptance criterion has its own evidence, taken on the
    deployed environment by following the criterion's own scenario. Anything less is reported in those
    words, and the report says what was not checked. See `.claude/standards/done-and-evidence.md`.
13. **Questions are checked before they are asked.** An independent agent first tries to answer them
    from the records and the code. A business question is asked in one place, and work that waits for
    its answer does not go to the shared environment. See `.claude/standards/asking-questions.md`.
14. **Business rulings live in the repository**, recorded in the same change that implements them. A
    change to live data is checked independently and confirmed by the named business owner before and
    after. See `.claude/standards/business-rules.md`.
15. **Releases are numbered, and production runs the build staging approved.** Never rebuilt. See
    `.claude/standards/releases.md`.

## Where to look next

| Topic | Path |
|---|---|
| Sign-in: overview, setup, troubleshooting, contract | [docs/auth/](docs/auth/README.md) |
| Deeper standards (one file per topic) | [`.claude/standards/`](.claude/standards/) |
| Push approval, local checks and the CI run | `.claude/standards/git-approval-policy.md` |
| The CI gate, versions and releases | [docs/ci-gate-and-releases.md](docs/ci-gate-and-releases.md) · `.claude/standards/releases.md` |
| Done and evidence · asking questions · business rules | `.claude/standards/done-and-evidence.md` · `asking-questions.md` · `business-rules.md` |
| Skills: acceptance-criteria gate, tracker agent | `.claude/skills/` |
| Angular and component rules | [`.claude/standards/angular.md`](.claude/standards/angular.md) |
| The API contract this app consumes | [docs/api/README.md](docs/api/README.md) |
| Every library and why each boundary exists | [docs/architecture.md](docs/architecture.md) |
| The "What's new" spotlight | [docs/whats-new.md](docs/whats-new.md) |
| Five-stage workflow and guardrails | [docs/workflow.md](docs/workflow.md) |
| Definition of Done · Day-1 checklist · Spec template | [docs/definition-of-done.md](docs/definition-of-done.md) · [docs/onboarding.md](docs/onboarding.md) · [docs/specs/TEMPLATE.md](docs/specs/TEMPLATE.md) |
| Architecture decisions · Session handoffs | [docs/adr/](docs/adr/) · [docs/handoff/](docs/handoff/) |
