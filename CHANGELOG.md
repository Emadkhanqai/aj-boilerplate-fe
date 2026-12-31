# Changelog

Notable changes to this boilerplate. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html) as adapted below.

**This file is written for the person upgrading, not for the person who made the change.**
A changelog entry that reads like a commit message has failed at its only job. Every entry
should answer: what changed, whether I have to do anything about it, and what happens if I
ignore it. If an entry needs a migration step, the step is in the entry — not in a linked
issue, not in a pull request comment.

For how to actually pull these changes into a project that cloned this boilerplate, see
[docs/upgrading.md](docs/upgrading.md).

---

## Versioning, for a boilerplate

Semantic Versioning is defined in terms of an API. A boilerplate has no API — it has a
shape that consumers have already copied. So the meanings are pinned explicitly:

| Bump | Means | Examples |
|---|---|---|
| **MAJOR** | A consumer who cloned an earlier version has to change their own code to take this. | A library moves or is renamed · a `libs/*` public export changes · the `ApiResponse<T>` envelope this client unwraps changes shape · a hook's contract or opt-out variable changes · a configuration key is renamed or removed · a `.claude/` standard reverses a rule people wrote code against. |
| **MINOR** | Something new that an existing consumer can take or leave. | A new hook · a new workflow · a new ADR · a new optional configuration key with a safe default · a new document. |
| **PATCH** | A fix or a clarification with no shape change. | A hook bug · a broken CI step · a wrong path in a document · a dependency bump with no behaviour change. |

Two consequences worth stating, because both surprise people:

- **A documentation change can be MAJOR.** If a standard in `.claude/standards/` reverses a
  rule, consumers who followed it are now non-compliant. That is a breaking change even
  though no code moved.
- **A dependency bump is usually PATCH here, even when the dependency's own bump is
  MAJOR.** What matters is the effect on a consumer's tree, and a consumer who cloned this
  boilerplate owns their own `package.json`.

## Releasing

1. Everything intended for the release is merged to `main` and the gate is green.
2. Move the `[Unreleased]` entries into a new version section with today's date. Rewrite
   them for the upgrader if they still read like commit subjects.
3. Choose the bump using the table above. The Conventional Commits types in the range are
   an input, not the answer: `feat` suggests minor and `!`/`BREAKING CHANGE` suggests
   major, but a `docs:` commit that reverses a standard is still major.
4. Tag it. **Annotated tags only** — a lightweight tag carries no author, date, or message,
   and the tag is the thing consumers pin to.

   ```bash
   git tag -a v1.2.0 -m "v1.2.0 — container image scanning, SBOM, Dependabot"
   git push origin v1.2.0
   ```

5. Create the GitHub release from the tag, with this file's section as the body.

Tag format is `vMAJOR.MINOR.PATCH`.

**This repository is derived, so steps 1–5 happen in `aj-boilerplate-fs` first.** It is
regenerated wholesale from that tree and tagged with the same version — **the three
repositories share a version number.** They are one artefact published in three shapes
([ADR-0006](docs/adr/0006-three-repository-split.md),
[ADR-0011](docs/adr/0011-scripted-one-way-derivation-for-the-three-repositories.md)), and a
consumer comparing `aj-boilerplate-fe` v1.2.0 against `aj-boilerplate-fs` v1.2.0 must be
comparing the same content. Pre-releases, if ever needed, are `v1.2.0-rc.1` and are never
derived here — this repository tracks releases only.

---

## [Unreleased]

Nothing yet.

---

## [1.1.1] — 2026-12-31

Derived from `aj-boilerplate-fs` v1.1.1 (`6ea3ab8`). **One failed GitHub API call no longer fails a verification run.** Nothing else changes, and you do not have
to change anything.

### Fixed

- **`eng/verify.sh` gave up on the first API call that failed.** It then cancelled the CI run and deleted the
  `verify/` branch, although nothing was wrong with the commit. A failed call is now tried again: five failures
  in a row, 30 seconds apart (about two minutes), end the run as failed, and an HTTP 401 or 404 ends it after
  the second. `VERIFY_API_TRIES` and `VERIFY_API_WAIT` change the two numbers. It still never passes without
  having read the runs.
- When the jobs of a failed run cannot be listed, it now says so instead of saying that GitHub rejected the
  workflow. When earlier attempts cannot be listed, it says that instead of warning about a flaky test.

### Upgrade steps

Take `eng/verify.sh`, `eng/test-verify.sh` and `docs/ci-gate-and-releases.md`.

---

## [1.1.0] — 2026-12-31

Derived from `aj-boilerplate-fs` v1.1.0 (`eb0f243`). **The full test suite now runs on your commit before you open a pull
request, and every build carries a version, shown in the footer.** The agent harness gains working
standards, a read-only verifier and a tracker agent. No application code you wrote has to change; read
*Breaking* and *Upgrade steps* before you take it.

### Known limits

- **This repository has no Deploy workflow, so nothing here calls the version guard for you.** Whatever builds
  your image must call `eng/release-version-guard.sh` and pass the `RELEASE_*` build arguments. The promotion
  of one image to every environment and the production release gate exist in `aj-boilerplate-fs` only, and
  have never run for real there.
- Specification files (`*.spec.ts`) are still not type-checked by any gate.

### Breaking

- **The SonarQube gate before a push is off by default.** Set `SONAR_GATE=1` in the environment Claude Code
  starts with to keep it. *If you ignore this:* pushes go through without an analysis, and the hook says so.
  By the table above, a changed hook default is a MAJOR change; it ships in a MINOR release because it
  touches no code of yours and one variable restores it.

### Added

- **`eng/verify.sh` and the `Verify` workflow.** The build, test and audit workflows run on one exact commit, on a
  temporary branch, before it is proposed. It does not run `supply-chain.yml`, whose container
  image scan runs on the pull request. No run at all is a failure. A pull request with exactly the verified
  content does not run its build and tests again.
- **`VERSION`**, the only place the version is written, and a guard that refuses another commit under a
  version that is already tagged.
- **Version and build** in the app's footer and in the image labels. An image built without the values says
  "Local build". The generated API types include `GET /api/v1/version`.
- **Standards** for evidence, questions, business rules, releases, documentation and multi-agent work.
- **A read-only verifier agent**, and skills for the acceptance-criteria gate, a tracker agent and its
  progress report. The tracker agent does nothing until you fill in its config.
- **`scripts/promotion-gap.py`**, which lists what is on one environment and not yet on the next, from a
  config file you write. That file and the tracker agent's are ignored by git, because they name your projects.
- **Tests for the hooks and scripts**, run in CI by the new `Release tooling` workflow.
- [ADR-0013](docs/adr/0013-full-suite-before-landing-and-promotion-by-digest.md) and
  [docs/ci-gate-and-releases.md](docs/ci-gate-and-releases.md). The next free ADR number is `0014`.

### Changed

- **Affected tests run on your machine; the full suite runs in CI.** Push approval, pull requests and human
  review stay. `eng/verify.sh` pushes a branch, so it needs the same approval as a push.
- The pull request checklist matches the [Definition of Done](docs/definition-of-done.md).
- Sample names, e-mail domains and policy names in tests and mocks are neutral.

### Security

- The harness refuses to read, remove or re-share a stored secret value.
- **`npm audit --audit-level=high` passes again.** Advisories published after 1.0.0 (2 critical, 10 high) had
  turned that CI job red without any change here. Four entries in `overrides` in `package.json` (`beasties`,
  `http-proxy-middleware`, `websocket-driver`, `tar`) and a refreshed lockfile clear them. **These versions are
  outside what some of the build tools declare**, because the declared ranges have no fixed version. All four
  are build and dev-server tooling; none of their code is in the built app. `"//overrides"` in the same file
  says who pulls each one in and when to drop it. *If you ignore this:* your own audit job is red. Moderate
  advisories remain in the same tooling and are below the threshold.

### Fixed

- **The frontend "Typecheck" step in CI checked nothing.** It ran an Nx target no project has and passed. It
  now runs `npm run typecheck`. *If you copied the workflow, copy this fix:* your type errors were hidden
  unless the production build met them.
- The SonarQube hook no longer treats a reply without an issue count as zero issues.

### Upgrade steps from 1.0.x

1. Set `VERSION` to **your** product's version. Do not copy this repository's tags.
2. Decide about `SONAR_GATE` (see *Breaking*).
3. Take `eng/`, `.github/workflows/` and `.claude/` together: the workflows and the harness call the scripts.
4. Where you build the image, call the version guard and pass the `RELEASE_*` build arguments, as in
   [README.md](README.md#ci-configuration).
5. If you use required status checks, add `Already verified?`.

---

## [1.0.0] — 2026-11-24

**A major release, because sign-in was replaced and the web container's configuration changed.**
Derived from `aj-boilerplate-fs` v1.0.0 (`1e96e51`). If you cloned 0.1.x of this repository and kept
its authentication, you cannot take this release by merging; read
[Upgrade steps from 0.1.x](#upgrade-steps-from-01x) first.

The short version: **the browser no longer holds a token.** Sign-in is a server-side flow run by an
Auth service (in [`aj-boilerplate-be`](https://github.com/Emadkhanqai/aj-boilerplate-be)), nginx in the
web container is the gateway, and the API only ever sees Keycloak JWTs. The reasoning is in
[ADR-0012](docs/adr/0012-gateway-session-auth.md) and the model is in [docs/auth/](docs/auth/README.md).

### Breaking changes

- **Browser-side OIDC is gone.** The SPA no longer signs in against an identity provider, holds a
  token, refreshes one, or attaches `Authorization`. `libs/auth` has two providers: `gateway` (sign-in
  is a navigation to `/auth/login`) and `dev` (the role picker). The OIDC provider, its callback page
  and every stored token are deleted. *If you ignore this:* code you wrote against the old provider,
  the token seams (`AUTH_TOKEN_PROVIDER`, `TOKEN_REFRESHER`) or the `/auth/callback` route no longer
  compiles or never runs.
- **Web container runtime configuration changed.** `AUTH_MODE` is `gateway` (default) or `dev`; it was
  `dev` (default) or `oidc`. **`AUTH_MODE=oidc` now stops the container at start-up.** `OIDC_CLIENT_ID`,
  `OIDC_AUTHORITY` and `OIDC_SCOPE` are removed. New: `AUTH_PROVIDER` (`embedded` | `usp`),
  `AUTH_UPSTREAM`, and `API_UPSTREAM` is an environment variable instead of a hard-coded `proxy_pass`.
  `nginx.conf` is replaced by three templates in `docker/nginx/`, chosen at start.
- **A container that was serving the app now answers `401`/`302` until a session exists.** With the
  default `AUTH_PROVIDER=embedded`, every request to `/` and `/api/` is gated by the Auth service. Run
  `AUTH_MODE=dev` for the old ungated role-picker behaviour, local use only.
- **Generated API types are produced by `scripts/generate-api.mjs`.** `npm run generate:api` reads the
  committed `docs/api/openapi.json` (beside the package, or two levels up in the full-stack
  repository) and writes `libs/data-access/api-types/src/lib/generated.ts`. The hand-written `types.ts`
  stays for the sample `Item` shapes, because the generated ones are all optional.
- **ADR numbers changed to the full-stack repository's.** 0.1.x of this repository numbered its own
  ADRs 0001–0007. `docs/adr/` now carries the numbers of `aj-boilerplate-fs`, which are canonical in
  all three repositories:

  | 0.1.x here | Now | Decision |
  |---|---|---|
  | 0001 | [0003](docs/adr/0003-primeng-as-sole-component-library.md) | PrimeNG as the only component library |
  | 0002 | [0004](docs/adr/0004-openapi-generated-frontend-types.md) | Frontend types generated from OpenAPI |
  | 0003 | [0005](docs/adr/0005-apiresponse-envelope-and-status-code-contract.md) | The `ApiResponse<T>` envelope |
  | 0004 | [0006](docs/adr/0006-three-repository-split.md) | The three-repository split |
  | 0005 | [0007](docs/adr/0007-bespoke-whats-new-modal.md) | The bespoke What's New modal |
  | 0006 | [0010](docs/adr/0010-partial-rtl-without-an-i18n-library.md) | Partial RTL without an i18n library |
  | 0007 | [0011](docs/adr/0011-scripted-one-way-derivation-for-the-three-repositories.md) | Scripted one-way derivation |

  *If you ignore this:* an `ADR-000N` reference you wrote in your own documents points at a different
  decision. Continue your own series at the next free number after `0012`.
- **`docs/` is the full-stack documentation, identical to `aj-boilerplate-fs`.** The frontend-only
  rewrites of `architecture.md`, `workflow.md`, `onboarding.md` and the other shared documents from
  0.1.x are gone; links into backend files point at `aj-boilerplate-fs` on GitHub. The `.claude/`
  harness is the same, minus the backend agents, standards, templates and commands.

### Added

- **`AUTH_PROVIDER=embedded|usp`.** `embedded` runs the gateway in this container against your own Auth
  service. `usp` is for projects inside the Al Jazeera USP platform: the shared gateway does the job and
  this container serves static files only.
- **Administration screens.** `libs/feature-admin` adds **Users & roles** and **Sign-in history** (both behind
  `canAdminister`), `AdminApiService`, a top-bar **portal switcher** fed by `GET /api/v1/me/portals`, MSW demo
  handlers for all of them, and one pagination standard (count left, pages middle, Rows right; 20 by default;
  10/20/50/100; remembered per table) applied to every paged list, including Items. The gateway passes the Auth
  service's own CSP through, alone, for `/auth/handoff` (`docker/check-gateway-config.sh` checks it). *If you ignore
  this:* nothing changes; the pages need the API's `/api/v1/admin/*` routes and answer an error panel without them.
- **`AUTH_MODE=gateway|dev`** and the nginx gateway: `auth_request`, JWT injection, 404 on
  `/auth/validate` and `/internal/`, security headers with a CSP nonce.
- **SPA behaviour**: gateway auto sign-in with a five-minute loop brake, a role-change watcher (polls
  every 15 s while the tab is visible), an access-revoked dialog, and an "access check unavailable"
  page. The role badge shows the user's highest seat (admin, then editor, then viewer).
- **Documentation**: [`docs/auth/`](docs/auth/README.md) (overview, setup, troubleshooting, contract),
  ADR-0012, and a rewritten `README.md`, `CLAUDE.md` and `.env.example` (the web container's runtime
  keys only).

### Removed

- The browser OIDC client, its stored tokens, the `/auth/callback` route and the `OIDC_*` variables.
- `nginx.conf` at the repository root.

### Not in this release

- **This repository does not exercise the sign-in flow end to end.** It has no API, Auth service or
  Keycloak; the full-stack repository does, with a local stack.
- **Nothing deploys the web container for you.** There is no `infra/` here.

### Upgrade steps from 0.1.x

1. **Decide your provider.** Outside USP: `AUTH_PROVIDER=embedded`, and the Auth service is deployed
   with your API. Inside the Al Jazeera USP platform: `AUTH_PROVIDER=usp`, and ask the USP platform team
   to onboard your host and client ([setup, section 3](docs/auth/setup.md#3-onboarding-into-usp-auth_providerusp)).
2. **Web container.** Replace `AUTH_MODE=oidc` with `gateway`; delete `OIDC_*`; set `AUTH_PROVIDER`,
   `API_UPSTREAM` and (for `embedded`) `AUTH_UPSTREAM`. Take `docker/` and the new `Dockerfile`
   wholesale, and remove `nginx.conf`.
3. **Frontend.** If you customised `libs/auth`, re-apply your changes onto the `gateway` provider; the
   token seams are gone. Run `npm run generate:api` and commit the result.
4. **Documents you wrote.** Update any ADR number you cited (table above).
5. Run the gate. Then sign in as a user with a role, as one without, and remove a role in Keycloak to
   watch the access-revoked dialog appear.

---

## [0.1.1] — 2026-09-01

A patch release, and both entries are the same story: a tree that was green in August went
red in September without anybody touching it. Advisories were published against OS packages
in the base image nobody chose directly, and one instruction in the upgrade guide went stale
because the boilerplate grew. Nothing changes shape, and there is nothing in your own code
to alter.

### Fixed

- `docs/upgrading.md` told you to start your own ADR series at `0008`, and called the shipped
  set "the seven ADRs". There are eleven, so `0008`–`0011` are taken and that advice collided
  with real files. It now says to count `docs/adr/` at the version you cloned, because this
  number moves with every release. **If you already numbered your own ADRs from `0008`, you
  have a clash to reconcile** — `docs/adr/README.md` is explicit that numbers are never
  reused or renumbered, so renumber *yours*, not the boilerplate's.

- **`npm audit` went red on eleven high advisories, all in build tooling.** The Nx toolchain
  moves to 23.1.3 (a patch, not a major), and `less` is pinned past 4.6.7 by an override —
  which also resolves the `image-size` chain underneath it. Nothing that ships in the browser
  bundle was affected; these are build-time dependencies, and the gate audits them on purpose,
  because a compromised build tool is a compromised artefact. `package-lock.json` was
  regenerated rather than patched, so expect a large lockfile diff and take it wholesale.
  Lint, unit tests, typecheck and the production build all pass on the new tree.

- **The frontend image failed the container scan.** The `nginx:alpine` base is rebuilt on
  nginx's schedule rather than Alpine's, so between those rebuilds it ships packages for
  which Alpine has already published a fix — here `libcrypto3` and `libssl3`
  (CVE-2026-14456) and `libexpat` (CVE-2026-66046), four HIGH findings, all fixable. The
  runtime stage now runs `apk upgrade --no-cache`, which closes the window without pinning
  a base tag that goes stale and without an allowlist entry — `.trivyignore.yaml` ships
  empty on purpose. **Take this one**: if you built from the v0.1.0 Dockerfile, the same
  gap is in your image.

---

## [0.1.0] — 2026-08-04

The initial extraction, published as three repositories. Everything below is the starting
state rather than a change from something; subsequent entries will read as changes.

### Added

**The Angular 21 + Nx workspace**

- Standalone components, signals, `OnPush`, strict TypeScript with no `any`, lazy routes,
  and library boundaries — `app → feature → shell/auth → data-access → shared/util` —
  declared as `scope:*` tags and enforced by `@nx/enforce-module-boundaries`, so breaking
  the direction fails lint rather than code review.
- PrimeNG as the only component library
  ([ADR-0003](docs/adr/0003-primeng-as-sole-component-library.md)), with one bounded
  exception recorded in
  [ADR-0007](docs/adr/0007-bespoke-whats-new-modal.md).
- API types generated from the OpenAPI document rather than hand-written
  ([ADR-0004](docs/adr/0004-openapi-generated-frontend-types.md)). Hand-written server
  types on the client are a bug, not a shortcut.
- One place that talks HTTP: `libs/data-access/api-client` owns the interceptors, unwraps
  the `ApiResponse<T>` envelope centrally, and raises `ApiError` for everything that fails
  ([ADR-0005](docs/adr/0005-apiresponse-envelope-and-status-code-contract.md)). Feature
  code never touches `.data`.
- The hard client-side flows implemented rather than described: 401 session expiry, 403
  access-denied routing, 404, and the 409 stale-`rowVersion` conflict, all exercised
  end to end by the sample `libs/feature-items` slice.
- An offline demo configuration that swaps in MSW handlers and a role picker, so the whole
  app runs with no API and no identity provider.

**The "What's new" feature spotlight**

- A popup that shows each user a newly shipped feature exactly once, the first time they
  land on a URL prefix it is bound to. Acknowledgement is held per user by the API, so it
  survives cleared browser storage and other devices. Shipping the next announcement is a
  record the API adds and no client code at all. See
  [docs/whats-new.md](docs/whats-new.md).

**Container hosting**

- A `Dockerfile` that builds the static bundle and serves it from nginx, `nginx.conf` with
  a same-origin `/api` proxy, and `docker/40-env.sh`, which writes `public/env.js` at
  container start so one built image can be promoted through every environment. No real
  hostnames in any of them — you supply those at deploy time.

**The agentic harness**

- `.claude/` ships committed, not gitignored: hooks, slash commands, standards, agents, and
  templates, so every developer and every CI run gets identical guardrails.

**Quality gate**

- ESLint including the module-boundary rules, Prettier, a production AOT build as the real
  typecheck, Vitest with coverage, Playwright journeys with an `@axe-core/playwright`
  accessibility gate on critical routes, SonarQube Community Build (zero new
  Blocker/Critical/Major, ≥80% coverage on new code), Gitleaks, CodeQL, and `npm audit`.

**Process documentation**

- A five-stage workflow, a Definition of Done, a spec template, a Day-1 onboarding
  checklist, and an architecture guide that matches the code.

**Repository governance and toolchain** *(this release)*

- `LICENSE` — an explicit all-rights-reserved notice recording that the licence choice is
  pending. It grants and removes nothing; it replaces a guess with a statement.
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CODEOWNERS`, a pull-request
  template that embeds the Definition of Done checklist, and issue forms.
- **Conventional Commits**, enforced by `.claude/hooks/commit-msg.sh` in both git-hook and
  agent-hook mode, with a `COMMIT_MSG_SKIP=1` opt-out.
- `.gitattributes` — normalises line endings so a Windows clone does not break every shell
  hook with `bad interpreter`, which takes the whole harness offline silently.
- `.env.example` — every environment variable the repository reads, what it is for, and
  whether it is required.
- A `docker-compose.yml` that runs the built SPA container locally against the same
  `nginx.conf` proxy a deployment would use.
- `.vscode/extensions.json` and `settings.json`, matching `.editorconfig` and `.prettierrc`
  rather than competing with them.
- SonarQube configuration as a file rather than inline CI arguments, so a local scan and a
  CI scan analyse the same code under the same rules.
- `.github/dependabot.yml` covering npm, GitHub Actions, and Docker base images, grouped
  and weekly so it does not produce pull-request spam.
- `.github/workflows/supply-chain.yml` — builds the container image, scans it with Trivy,
  fails on fixable HIGH/CRITICAL, and publishes CycloneDX and SPDX SBOMs. Runs weekly as
  well as on change, because an image goes stale without a commit. The allowlist
  (`.trivyignore.yaml`) requires a justification and an expiry date, and CI fails when an
  entry outlives its date.
- `docs/incidents/` with a template and guidance, and `docs/upgrading.md` for consumers
  pulling improvements back into a diverged clone.
- The derivation that produces this repository from `aj-boilerplate-fs`, recorded in
  [ADR-0011](docs/adr/0011-scripted-one-way-derivation-for-the-three-repositories.md).

### Known limitations

Stated here rather than discovered later:

- **No licence is set.** Until `LICENSE` is replaced with a real one, no reuse rights are
  granted and outside contributions cannot be accepted.
- **Placeholders must be filled before this repository is useful to anyone else**: the
  CODEOWNERS handles, the `<owner>/<repo>` URLs in `SECURITY.md` and the issue-template
  config, the Code of Conduct enforcement contact, and the SonarQube project keys.
- **No pull-request decoration from SonarQube.** Community Build analyses one branch;
  findings appear on the dashboard and through the local pre-push hook, never as PR
  comments.
- **Derivation is not automatic.** This repository is regenerated from
  `aj-boilerplate-fs`, but three files still need a human on every run — `README.md`,
  `CLAUDE.md`, and the matrix-shaped workflow configuration — and nothing checks the
  published repositories for drift after the fact. A change made directly here is
  overwritten by the next derivation without a merge conflict to warn you.

[Unreleased]: https://github.com/<your-org>/aj-boilerplate-fe/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/<your-org>/aj-boilerplate-fe/compare/v1.1.0...v1.1.1
[0.1.0]: https://github.com/<your-org>/aj-boilerplate-fe/releases/tag/v0.1.0

### Also in this first tag

Fixes made between writing the entries above and cutting the tag.

- **Dependency advisories cleared.** Angular moves to 21.2.19, which patches an
  HttpTransferCache cache-key ambiguity and two XSS advisories in packages that ship to the
  browser. Nx moves to 23.1.1, and `brace-expansion`, `postcss` and `undici` are pinned
  forward through `overrides`. `npm audit --audit-level=high` reports nothing.
- **Coverage was never produced.** The CI command passed `--coverageReporters`, valid on the
  Angular executor and invalid on `@nx/vite`, so it crashed exactly the two projects using
  the latter while the other six wrote reporters that do not include lcov. The reporter now
  lives in each project's own configuration, and `sonar.javascript.lcov.reportPaths` is a
  wildcard instead of a single path that never existed.
- **The page scrolled sideways on a phone.** The topbar is a flex row whose items cannot
  shrink below their content, so it grew past the viewport and took the document with it —
  43px of overflow at 320px, in both directions. It now wraps and the title truncates. The
  items table, wider than a phone by nature, gained the `.scroll` container `DESIGN.md`
  already required.
- Two `vitest.config.mts` files and one Playwright spec used `__dirname` in an ES module,
  which Vite tolerated before the upgrade and rejects now.
