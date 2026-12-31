<div align="center">

<img src="docs/assets/banner.png" alt="Al Jazeera Media &amp; Emerging Platforms engineering banner: the words &quot;Clone. Spec. Ship.&quot; set beside a Claude Code terminal window showing a spec-driven run, its test tallies, and a passing quality gate." width="100%">

# Agentic Angular Boilerplate

**An Angular 21 + Nx + PrimeNG front end, and the nginx gateway that signs it in.**

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![Nx](https://img.shields.io/badge/Nx-monorepo-143055?logo=nx&logoColor=white)](https://nx.dev/)
[![PrimeNG](https://img.shields.io/badge/UI-PrimeNG-41B883)](https://primeng.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Playwright](https://img.shields.io/badge/E2E-Playwright%20%2B%20axe-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev/)
[![Licence](https://img.shields.io/badge/licence-not%20set-lightgrey)](#licence)

</div>

---

## What this is

1. An **Angular 21 + Nx + PrimeNG** workspace with enforced library boundaries, accessible
   components and a quality gate, plus a sample feature proving the whole path end to end.
2. An **API client whose types are generated** from the API's OpenAPI document. Hand-written server
   types are a bug.
3. The **web container**: the SPA served by nginx, and (with `AUTH_PROVIDER=embedded`) the
   **gateway** that checks the browser's session cookie with the Auth service and injects the
   API's JWT. **The browser never holds a token.**
4. The administration screens an Auth-service installation needs: **Users & roles**, **Sign-in
   history** and a **portal switcher**, all behind the `canAdminister` capability (or the portal list
   the API returns), and one pagination standard on every paged list.

It contains **no business domain**. `libs/feature-items` is a sample to copy and delete. It
**consumes** an API it does not own.

> **This is the frontend half of a three-repository set.** The API and the Auth service are in
> [`aj-boilerplate-be`](https://github.com/Emadkhanqai/aj-boilerplate-be); both together, with a
> one-command local stack that includes sign-in, are
> [`aj-boilerplate-fs`](https://github.com/Emadkhanqai/aj-boilerplate-fs). These repositories are
> derived from `fs` ([ADR-0006](docs/adr/0006-three-repository-split.md)): change `fs`, not this one.

## Quickstart (about 2 minutes, no backend)

**Prerequisites:** **Node.js 22** and npm 10+ (`.nvmrc`; `engines` allows `>=22 <23`).

```bash
git clone https://github.com/Emadkhanqai/aj-boilerplate-fe.git
cd aj-boilerplate-fe
npm ci
npm run dev:offline            # http://localhost:4200, MSW mocks the whole API
```

Open <http://localhost:4200>. A **role picker** replaces sign-in: pick `admin`, `editor` or
`viewer`. One "What's new" announcement is mocked, so the spotlight appears on first load. That
mode is for UI work and demos; it contacts no identity provider, and a real API would reject it.

Prove the gate is green before you change anything:

```bash
npx nx run-many -t lint test --all
npx nx build web
```

## Running it for real

The real flow needs more than this repository: an **API**, and (for `embedded`) an **Auth service**
and a **Keycloak**, all in `aj-boilerplate-be` / your own infrastructure. The easy way to see it
work is the full-stack repository's `docker compose up --build`. This repository's `docker-compose.yml`
only builds and runs the web container, and starts it with `AUTH_MODE=dev`.

| Variable | Default | Meaning |
|---|---|---|
| `AUTH_MODE` | `gateway` (the image); `dev` (this repo's compose file) | `gateway`, or `dev` for the role picker and an ungated `/api/` proxy. Anything else stops the container. |
| `AUTH_PROVIDER` | `embedded` | `embedded`: this container is the gateway. `usp`: static files only; the Al Jazeera USP platform's shared gateway does the rest. |
| `API_UPSTREAM` | `http://api:8080` | where `/api/` goes |
| `AUTH_UPSTREAM` | `http://auth:8080` | the Auth service (`embedded` only) |

```bash
docker build -t my-web .
docker run --rm -p 4200:80 \
  -e AUTH_MODE=gateway -e AUTH_PROVIDER=embedded \
  -e API_UPSTREAM=http://<api-host>:8080 -e AUTH_UPSTREAM=http://<auth-host>:8080 my-web
```

(`docker/16-nginx-profile.sh` refuses to start on an unknown `AUTH_PROVIDER` or an empty upstream
the profile needs.) **This repository does not exercise that combination end to end**; the
full-stack repository does.

## How auth works, on one screen

```mermaid
flowchart LR
  B["Browser<br/>cookie only"] --> W["This repo: web container<br/>nginx gateway + Angular app"]
  W -->|"auth_request"| A["Auth service<br/>(aj-boilerplate-be)"]
  W -->|"/api/ + Authorization: Bearer jwt"| P["API<br/>(aj-boilerplate-be)"]
  B -.->|"sign-in redirect"| E["Entra ID"]
  A -->|"token exchange"| K["Keycloak"]
```

1. Unauthenticated, nginx redirects to `/login`; the app starts sign-in at `/auth/login`.
2. The Auth service signs the user in with Entra ID, exchanges the token at Keycloak, and sets one
   `HttpOnly` cookie.
3. nginx turns that cookie into `Authorization: Bearer <jwt>` for `/api/`. The SPA learns who the
   user is from `GET /api/v1/me`.
4. A role change in Keycloak reaches the browser once the Auth service next renews the JWT (shortly
   before it expires) or an admin forces a refresh. The app checks `/auth/roles-version` every
   15 seconds and shows a toast (more access) or a blocking reload dialog (less).

Details: [docs/auth/README.md](docs/auth/README.md), the
[contract](docs/auth/gateway-contract.md) and [troubleshooting](docs/auth/troubleshooting.md).

## Repository map

```
.
├── README.md · README.fe.md · CLAUDE.md · CLAUDE.fe.md   this file, the workspace README, and the AI context
├── apps/web/            bootstrap, routes, design tokens, MSW mocks, public pages (login, signing out, access denied)
├── apps/web-e2e/        Playwright journeys + the axe accessibility gate
├── libs/
│   ├── auth/            gateway/dev providers, guards, role -> capability map (no tokens)
│   ├── data-access/     api-client (HTTP) and api-types (GENERATED)
│   ├── shared/ui · shared/util · shell · feature-items (sample)
├── docker/              nginx profiles (embedded | usp | dev) and the start-up scripts
├── Dockerfile · docker-compose.yml
├── scripts/             generate-api.mjs: generates api-types from the committed OpenAPI document · promotion-gap.py
├── docs/                auth/ · adr/ · api/ (committed openapi.json) · architecture.md · workflow.md ...
├── eng/                 the CI gate and the version scripts (docs/ci-gate-and-releases.md)
├── VERSION              the version, and the only place it is written
├── DESIGN.md            the visual contract: fill it in before any UI work
├── .claude/             agents, commands, hooks, standards, templates
└── .github/workflows/   frontend-ci · verify · release-tooling · supply-chain
```

## Common tasks

- **Add a page behind a capability.** Add a lazy route in `apps/web/src/app/app.routes.ts` with
  `canActivate: [capabilityGuard('canCreate')]` and a nav entry with `requiredCapability` in
  `libs/shell/src/lib/nav-config.ts`. The guard is UX only; the API's policy is the real control.
  `libs/feature-items` is the worked example.
- **Change roles or permissions.** Edit `libs/auth/src/lib/roles.ts`, matching what your API and
  Keycloak issue ([docs/auth/setup.md](docs/auth/setup.md#4-roles-and-permissions-end-to-end)).
- **Regenerate the API types** after the API's contract changed: update `docs/api/openapi.json`,
  then `npm run generate:api`.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Container exits at start with "AUTH_PROVIDER must be ..." or "AUTH_MODE must be ..." | An unknown value. `AUTH_MODE` is `gateway` or `dev`; `AUTH_PROVIDER` is `embedded` or `usp`. |
| Container exits with "API_UPSTREAM is empty" | The `embedded` and `dev` profiles proxy `/api/`; set it. |
| nginx answers `500` on every gated request | `upstream sent too big header`: keep `proxy_buffer_size 8k` on the validate subrequest. |
| Redirect loop between `/login` and the app | The Auth service cannot read the session cookie, or its public origin differs from the address you use. [docs/auth/troubleshooting.md](docs/auth/troubleshooting.md) |
| API calls from `npx nx serve web` fail | `nx serve` has no proxy and defaults to `AUTH_MODE=dev`. Use `npm run dev:offline`, or the full-stack compose. |

## Making it yours

See [CLAUDE.md](CLAUDE.md#making-it-yours-do-this-first): rename the Nx scope, fill in `DESIGN.md`,
set your roles, point `docs/api/openapi.json` at your API, copy then delete `feature-items`, and pick
`AUTH_PROVIDER`.

## Related repositories

| Repository | Contents |
|---|---|
| [`aj-boilerplate-fs`](https://github.com/Emadkhanqai/aj-boilerplate-fs) | Source of truth: backend, frontend and infra, with the one-command local stack |
| [`aj-boilerplate-be`](https://github.com/Emadkhanqai/aj-boilerplate-be) | The API and the Auth service |
| [`aj-boilerplate-fe`](https://github.com/Emadkhanqai/aj-boilerplate-fe) | This repository |

## CI configuration

**Before you open a pull request, run `eng/verify.sh`.** It runs the build, test and audit workflows on
your exact commit and says whether they passed. It does not run `supply-chain.yml`, whose container image scan
runs on the pull request. It pushes a temporary branch, so it needs the same approval as a push. See
[docs/ci-gate-and-releases.md](docs/ci-gate-and-releases.md).

**This repository has no deploy workflow.** Whatever builds your image must call the version guard first and
pass the release values, or the footer says "Local build":

```bash
bash eng/release-version-guard.sh "$(cat VERSION)" "$(git rev-parse HEAD)"
docker build \
  --build-arg RELEASE_VERSION="$(cat VERSION)" \
  --build-arg RELEASE_BUILD=<your pipeline's run number> \
  --build-arg RELEASE_COMMIT="$(git rev-parse --short=7 HEAD)" \
  --tag <registry>/web:<commit> .
```

[`.github/workflows/frontend-ci.yml`](.github/workflows/frontend-ci.yml) needs the following
repository settings. They are **not** included, and the SonarQube job skips itself until you provide
them.

| Setting | Kind | Purpose |
|---|---|---|
| `SONAR_HOST_URL` | variable | Your SonarQube server URL. The quality-gate job skips itself while it is unset. |
| `SONAR_PROJECT_KEY` | variable | The project key on that server |
| `SONAR_TOKEN` | secret | SonarQube analysis token |
| `GITLEAKS_LICENSE` | secret | Optional. Only for organisation-owned **private** repositories. |

SonarQube is optional. It is set up for the free **Community Build**: default branch only, no pull-request decoration. See
[`.claude/standards/sonarqube.md`](.claude/standards/sonarqube.md).

## Contributing

Read [docs/workflow.md](docs/workflow.md), [docs/definition-of-done.md](docs/definition-of-done.md)
and [docs/architecture.md](docs/architecture.md). Spec first, failing test first, small diffs, a
green gate, and a human reviews every change, including the ones an agent wrote.

## Licence

All rights reserved; the licence choice is pending. See [`LICENSE`](LICENSE). `package.json`
declares `"license": "UNLICENSED"` to match; change both together when you pick a licence.
