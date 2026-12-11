# AGENTS.md — palvelutarjotin-ui

Public Teachers' UI (`kultus.hel.fi`) for the Kultus service (Next.js Pages Router, React, TypeScript, Apollo Client, HDS). Teachers browse cultural/leisure activities and enrol study groups into occurrences or event queues without logging in.

## Ecosystem

- **`palvelutarjotin`** (Kultus API): Django/GraphQL backend (`localhost:8081/graphql`) extending LinkedEvents with occurrences, enrolments, queues, organisations, and notifications; sole owner of the Kultus DB.
- **`palvelutarjotin-admin`**: Restricted Providers' UI (Keycloak / Helsinki Profile auth) for creating/publishing events, occurrences, and managing enrolments.
- **`linkedevents`**: City of Helsinki centralized event API (synced/proxied via `palvelutarjotin`).
- **External dependencies**: Headless CMS (WordPress via `@city-of-helsinki/react-helsinki-headless-cms`), Unified Search (divisions), Servicemap API (schools/kindergartens via Kultus API), Google reCAPTCHA v3, Matomo (Digia Iiris), Sentry, Gruppo (newsletter).
- See [README.md](./README.md) for architecture diagrams, environments, and full local/container setup.

## Script Gotchas

See `package.json` for all scripts (`pnpm` + Node version from `.nvmrc`). Non-obvious traps:

- `pnpm test` runs Jest in interactive `--watch` mode — use `pnpm test:coverage`, `pnpm test:changed`, or `pnpm exec jest --watchAll=false` in non-interactive runs.
- `pnpm codegen` requires live GraphQL endpoints configured in `.env` (`codegen.yml`).
- `pnpm update-runtime-env` generates `public/env-config.js` (or `public/test-env-config.js` when `NODE_ENV=test`) into `window._env_`; client code must read `NEXT_PUBLIC_*` via `getEnvValue` (`src/utils/getEnvValue.ts`), except `NEXT_PUBLIC_CAPTCHA_KEY` which is intentionally build-time inlined.
- `pnpm test:browser` defaults `PLAYWRIGHT_WEB_SERVER` to `production` (`pnpm start`), requiring a prior `pnpm build` unless `PLAYWRIGHT_WEB_SERVER=development` is set (or a server is already running); locally reads `.env.playwright.local`.

## Domain Invariants & Boundaries

- **Unauthenticated UI + reCAPTCHA**: Teachers do not log in; `enrolOccurrence` and `enrolEventQueue` mutations are protected by Google reCAPTCHA v3 (`NEXT_PUBLIC_CAPTCHA_KEY`).
- **Enrolment & queue rules**: `getEnrolmentType` (`src/domain/event/utils.ts`) resolves events in precedence order: `External` (`externalEnrolmentUrl`), `Internal` (`enrolmentStart`), or `Unenrollable`. Internal events require selecting `neededOccurrences` occurrences and use auto- or manual-approval; queueing requires `isQueueingAllowed`, internal enrolment, started enrolment, and existing occurrences.
- **Three separate GraphQL APIs**: Kultus API (`src/domain/app/apollo/`) owns events, occurrences, enrolments, and queues; Headless CMS (`src/domain/headless-cms/apollo/`, gated by `NEXT_PUBLIC_HEADLESS_CMS_ENABLED`, ISR revalidated via `/api/revalidate`) owns header/footer menus and CMS pages/articles; Unified Search (`src/unified-search/`) supplies divisions.
- **i18n default-locale redirect**: `next-i18next` uses `defaultLocale: 'default'` (`['default', 'fi', 'en', 'sv', 'cimode']`); `src/proxy.ts` redirects unprefixed paths to `/fi` while skipping `_next`, `/api/`, static files, and `/monitoring` (Sentry tunnel).
- **Strict CSP & build wrappers**: `next.config.js` enforces `Content-Security-Policy` (`script-src 'self'`, `turbopackSharedRuntime: false`) — update CSP when adding external hosts/scripts — and wraps `withThirdPartyLicenses` inside `withSentryConfig` so license notices can read production source maps before Sentry strips them.

## Rules and Guardrails

- **Secrets**: Never read, print, or commit `.env`, `.env.local`, `.env.playwright.local`, or secrets; reference `.env.example` and `.env.playwright.local.example`.
- **Release files**: Never hand-edit `release-please`-owned files (`CHANGELOG.md`, `.release-please-manifest.json`, `package.json` `version`).
- **Generated files & snapshots**: Regenerate `src/generated/*.tsx` only via `pnpm codegen` and update Jest `__snapshots__/` deliberately, never blindly.
- **Toolchain & hooks**: Use `pnpm` (`pnpm-lock.yaml` only; never add `package-lock.json` or `yarn.lock`) and follow Conventional Commits (`commitlint.config.js`) and Git hooks (`.husky/`).
- **Destructive actions**: Ask for confirmation before destructive git, file, or environment operations.

## Cross-Repo Impact

- Changes to GraphQL operations (`src/**/{query,mutation}.ts`, `src/generated/*.tsx`), enrolment/queue payloads, or CMS menu/page contracts depend on `palvelutarjotin` or Headless CMS; shared UX, copy, or env changes may also impact `palvelutarjotin-admin`.
- Name all affected sibling repos and any rollout/schema ordering requirements in the PR description.

_If a command or rule here no longer matches the repo, fix this file in the same change._
