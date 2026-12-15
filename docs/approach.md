# Project Approach

Project: `insurance-websites`

This repository is a source-focused monorepo for Tracy’s Insurance public
websites, local acquisition surfaces, shared insurance data, lead capture, and
visitor contact capture.

The live agency identity is **Tracy’s Insurance**, with canonical website
`https://tracysinsurance.com`. Workspace uses
`tracysinsurance.com`, with tested `saul@`, `hello@` and `careers@` sending and
receiving. Both public websites use `hello@tracysinsurance.com`. The separate
carrier account `tzhang@allstate.com` itself is unchanged.

Use this file for the repo-level operating model. Use each app's
`docs/approach.md` for website-specific stack details, routes, env vars, and
deployment notes.

## Project At A Glance

- domain: insurance agency websites and campaign lead capture
- main users: agency customers, agency operators, developers, coding agents
- current apps: `apps/tracy-zhang-insurance`, `apps/tracy-zhang`
- shared packages: `packages/domain`, `packages/lead-capture`, `packages/ui`
- current production hosting: Vercel
- DNS: Cloudflare-managed where zones exist

## Stack

- frontend: Next.js App Router, React 19, TypeScript, Tailwind CSS
- runtime target: Node.js 24.x for local verification and Vercel production
- package manager: `pnpm@10.23.0` with one root `pnpm-lock.yaml`
- production builds: `next build --webpack` for both apps
- canonical insurance runtime: Vercel route handlers for lead capture, visitor
  identity capture, and admin review
- database: Postgres/Neon through `DATABASE_URL`
- email notification: Resend
- analytics: Vercel Analytics/Speed Insights and optional GA4 via
  `NEXT_PUBLIC_GA_MEASUREMENT_ID`
- structured data: JSON-LD in app layouts and article pages
- SEO model: route/product metadata helpers, reciprocal hreflang alternates,
  local-domain self-canonical homepages, and content-owned internal links
- verification: app-specific lint/build plus tests and browser checks for UI
  changes

## Architecture

- `apps/tracy-zhang-insurance`: canonical insurance app with host-aware
  statewide/local surfaces, product pages, guidance, visitor contact capture,
  lead backend, and admin.
- `apps/tracy-zhang`: advisor profile and trust site.
- `packages/domain`: shared brand, office, product, domain, and market data.
- `packages/lead-capture`: shared lead validation and consent model.
- `packages/ui`: shared UI primitives. Cross-app primitives such as
  `RouteTransition` live here; app-specific CSS owns each site's visual tokens
  and motion styling.
- Public direct-contact facts, including Tracy's public email and Calendly
  scheduling URL, are source-owned in `packages/domain` as `publicContact` and
  consumed by both public apps. Do not hardcode alternate public email or
  scheduling links in individual pages.
- `docs/`: portfolio-level product intent, approach, and records.
- `apps/<site>/docs/`: site-specific intent, approach, and records.
- Simplified Chinese discoverability uses `/zh/` URL paths inside the existing
  apps, with `zh-Hans` sitemap alternates and self-canonical Chinese URLs. Do
  not create cloned Chinese apps or domains for this purpose.
- Language switching is a route-aware UI control that links between real
  localized URLs while preserving query strings and hash fragments. The visible
  control shows the current locale only, so English pages do not display
  Chinese UI text merely as a switch target.
- Public insurance metadata is source-owned through `apps/tracy-zhang-insurance/src/lib/seo.ts`.
  Product pages should not carry ad hoc title, description, canonical, or
  hreflang blocks when the route belongs to the current indexed surface.
- Product and guidance internal links are content-owned. Product relationships
  come from `packages/domain`; story-to-product relationships live with story
  content so crawlers and visitors can move between advice and service pages.
- Product-depth blog/guidance content belongs on the canonical insurance app's
  `/stories` routes. The personal advisor app can feature and route to that
  guidance, but should not duplicate full article bodies as a second product
  blog unless the product role intentionally changes.
- SEO measurement is an operating loop, not another runtime feature. Use Search
  Console, GA4, Vercel Analytics, sitemap status, and production smoke checks to
  decide which Chinese, local, product, or guidance surfaces need improvement.
  See `docs/records/2026-06-11-seo-measurement-operations.md`.

## Visual Operating Model

- `tracysinsurance.com` should feel like the statewide insurance command
  center: broad product coverage, decision paths, guidance, direct contact
  paths, visitor contact capture, and campaign readiness.
- `sanmarinoinsurance.com` and future local domains should feel like local
  office acquisition surfaces: city-specific headline, office proof, service
  area, and locally weighted product merchandising.
- `tracyzhang.com` should feel like a personal advisor dossier: Tracy's name,
  portrait, office phone path, languages, review context, offices, and intent routing.
  It should not drift into a second full product catalog.

## Operating Model

The owner authorizes direct commits and pushes to `main` after appropriate
verification, including merging existing pull requests without a separate
approval step. This is the default delivery path.

```text
website intent
  -> root docs and app-local product docs
  -> shared domain/lead packages when facts or rules repeat
  -> routes, components, content models, forms, and telemetry
  -> app-specific lint/build/browser checks
  -> Vercel project and domain smoke checks
  -> docs/records updated when product direction changes
```

## Engagement Foundation

The next marketing layer should be built as a production-minimum campaign and
lead distribution setup, not as an autonomous AI agent system or full CRM.

Use Resend for email campaigns and the existing Postgres lead database for
website lead capture/admin review. Add custom database tables and APIs only
when they are needed to run the first production workflows. Human mailboxes
should live in a mailbox provider such as Google Workspace, Microsoft 365,
Fastmail, or Zoho rather than in Resend.

Near-term production work should prioritize:

- verified campaign sender and reply-to mailbox
- Resend audience/contact setup for email-first campaigns
- CSV import path for policy/account exports and third-party lead files
- basic suppression/consent/source fields so outreach is not blind
- UTM conventions for each campaign link
- simple assignment and follow-up visibility for internal producers

Keep business logic outside code until it is defined by real production data,
provider contracts, campaign requirements, or operator policy. Import tools
should accept mappings/config. Campaign segmentation should start in Resend or
CSV filters. Producer assignment should start as an explicit input/output file
or simple configurable rule, not a baked-in router.

AI may assist with campaign planning, message drafting, segmentation ideas,
lead summaries, and operator-approved follow-up drafts. It should not be treated
as an autonomous inbound/outbound insurance agent for the first production
campaigns.

Twilio SMS, MMS, RCS, and voice should remain a readiness track until consent
copy, opt-out handling, A2P 10DLC registration, delivery callbacks, inbound
webhooks, and quiet-hours behavior are implemented and verified. Start with
transactional or service-oriented SMS before marketing SMS.

The first two likely engagement workflows are examples the tooling should make
possible without hardcoding:

1. Home-without-auto cross-sell: import or sync policy/account lines, identify
   active home/property customers without a visible auto line, suppress
   unsubscribed or do-not-contact contacts, send or draft a measured email-first
   campaign, and create producer tasks from replies, clicks, and form
   submissions.
2. Third-party lead distribution: import provider leads, keep enough source and
   consent evidence to know how they can be contacted, dedupe obvious repeats,
   and assign eligible leads to producers through the simplest useful output.

### Engagement API Readiness

Current production-ready building blocks:

- `DATABASE_URL`: Postgres persistence for website leads, consent copy version,
  source attribution, and lead events
- `RESEND_API_KEY`: Resend sending for internal lead notifications
- `LEADS_FROM_EMAIL` and `LEADS_TO_EMAIL`: production lead notification routing
- `NEXT_PUBLIC_GA_MEASUREMENT_ID`, Vercel Analytics, and Speed Insights:
  website analytics
- `/api/leads`: public website lead capture endpoint
- `/api/visitor-events`: first-party visit capture and identity-resolution
  trigger
- `/admin/leads`: protected internal lead review surface
- `/admin/contact-capture`: protected visitor identity-resolution ledger
- `identity:create-token`: known-contact token creation script for campaign
  URLs

Minimum next configuration:

- `RESEND_AUDIENCE_ID`: Resend audience used for synced marketing contacts
- `CAMPAIGN_FROM_EMAIL`: verified sender for broadcast/campaign messages
- `CAMPAIGN_REPLY_TO_EMAIL`: real mailbox for campaign replies

Minimum next internal tools:

- one policy/account CSV import script or admin upload
- one third-party lead CSV import script or admin upload
- Resend contact sync for the imported audience, or manual Resend CSV upload if
  that gets the first campaign live faster
- simple producer assignment output: admin table, CSV export, or task list
- campaign UTM helper and documented naming convention

Defer until needed:

- Twilio SMS/MMS/RCS sending
- Resend inbound/webhook processing
- provider webhooks
- custom campaign builder UI
- AI endpoints
- generalized conversation history

## Constraints And Invariants

- The repo has one root `AGENTS.md`.
- Website-specific product intent belongs under `apps/<site>/docs/`.
- Tracy’s Insurance is the live agency brand. The old agency apex, www and
  campaign host redirect to `tracysinsurance.com` with 308 status, preserving
  paths and query parameters. These domain redirects live in Vercel project
  settings; application code does not duplicate them in middleware.
- Tracy Zhang personal site is the advisor profile and direct-contact surface.
- San Marino and La Palma domains are local acquisition surfaces, not separate
  brands.
- The misspelled `tracysinsurnace.com` domain is retired and must not be used.
- Dependency installation is root-only through pnpm. Do not run app-local
  installs, add app-local lockfiles, or add npm `file:` workspace dependencies.
  App/package `node_modules` entries created by the root pnpm install are
  workspace linker artifacts and should be left alone or recreated with
  `pnpm install --frozen-lockfile` from the repo root.
- Production dependency resolution must use exact package versions and the
  committed root `pnpm-lock.yaml`; deployment packages should install with
  `pnpm install --frozen-lockfile`.
- Do not commit secrets, local env files, `.vercel`, `.next`, `out`,
  `node_modules`, or local screenshots unless intentionally documenting a
  visual reference.
- Chinese pages are localized surfaces under the same product model, not
  separate brands. Keep translated pages connected to their English equivalents
  through sitemap alternates and keep local-domain Chinese homepages scoped to
  local acquisition. New English pages do not become production-ready Chinese
  pages automatically; add reviewed Simplified Chinese content for public `/zh`
  coverage rather than relying on runtime translation or English fallbacks.
- LLM translation is allowed as a source-generation workflow. Use
  `pnpm i18n:translate --id <id> ...` to draft and store translations under
  `content/translations/<locale>/`, then run `pnpm i18n:check` to validate
  stored artifacts. Production page rendering must not require `OPENAI_API_KEY`.

## Verification And Delivery

Expected local checks:

```bash
pnpm hygiene:check
pnpm lint:tracy-zhang-insurance
pnpm build:tracy-zhang-insurance
pnpm lint:tracy-zhang
pnpm build:tracy-zhang
pnpm test
pnpm seo:check
```

Expected manual checks:

- homepage and mobile screenshots after layout changes
- key product pages after content-model changes
- lead form success and failure states
- admin auth and lead inbox behavior
- sitemap/robots checks after route or content changes
- live smoke checks after deployment

SEO contract checks:

- `pnpm seo:check` validates production robots, sitemaps, canonicals,
  hreflang, JSON-LD types, noindex utility routes, related internal links,
  local-domain office isolation, and the advisor site's profile schema.
- `pnpm seo:check:local` runs the same contract against local production
  servers. By default it expects the insurance app at `http://127.0.0.1:3000`
  and the advisor app at `http://127.0.0.1:3001`; override with
  `--insurance-origin` or `--personal-origin` when ports differ.
- SEO checks intentionally parse durable rendered HTML contracts rather than
  CSS classes or visual layout. Redesigns can change composition, but they must
  not silently remove canonical URLs, language alternates, schema, sitemap
  membership, noindex boundaries, or crawlable product/story links.
- `pnpm hygiene:check` validates deployment/workspace hygiene: root pnpm
  install policy, no non-pnpm lockfiles, no npm `file:` workspace dependencies,
  no pulled `.vercel/.env*` files, and no stale local Vercel Node metadata. It
  intentionally allows pnpm-created workspace `node_modules` linker entries.

Deployment preference:

- For website changes, do not stop at local implementation or preview unless the
  user explicitly asks for local-only or preview-only work.
- After implementation and verification, deploy through the documented Vercel
  path and smoke-check the deployed result.
- Use preview deployments when a change is exploratory or needs review first.
  Use production deployments for approved public website updates and content
  changes.

Current production deployment notes:

- `apps/tracy-zhang-insurance` deploys to the Vercel project currently named
  `san-marino-insurance` and is aliased to `sanmarinoinsurance.com`,
  `www.sanmarinoinsurance.com`, `lapalmainsurance.com`,
  `www.lapalmainsurance.com`, `tracysinsurance.com`, and
  `www.tracysinsurance.com`. The legacy apex, www and campaign host
  `go.tracyzhanginsurance.com` remain attached as permanent redirects.
- `apps/tracy-zhang` deploys to the Vercel project `insurance-websites` and is
  aliased to `tracyzhang.com` and `www.tracyzhang.com`.
- `tracyzhang.com` redirects to `www.tracyzhang.com`; production
  `NEXT_PUBLIC_SITE_URL` for the personal site must be
  `https://www.tracyzhang.com` so metadata, robots, and sitemap output match
  the public canonical host.
- Deploy the personal site through Vercel's remote Production build path from
  the monorepo root. Do not use local prebuilt production output for this app:
  root `.env.local` is local-only and must not become a source of production
  metadata.
- `tracysinsurance.com` uses DNS-only apex/www CNAME records in Cloudflare to
  `8d5807285c8a766b.vercel-dns-017.com`, with apex flattening. Existing local
  insurance domains retain their DNS-only A records to `76.76.21.21`.
- The canonical Vercel project has production `DATABASE_URL`, `ADMIN_USER`,
  `ADMIN_PASS`, `NEXT_PUBLIC_GA_MEASUREMENT_ID`, `LEADS_TO_EMAIL`,
  `LEADS_FROM_EMAIL`, and `RESEND_API_KEY` configured. Production lead storage
  and internal email notification are live. Use the [agency sender](records/2026-12-15-agency-sender.md)
  at `hello@tracysinsurance.com` for transactional mail.
- The canonical insurance domain publishes the full product/content sitemap.
  Local insurance domains publish host-specific robots/sitemaps and self-
  canonical local homepages; deeper product/content URLs remain canonical under
  `tracysinsurance.com`.
- Google Search Console domain properties are verified for
  `tracysinsurance.com`, `sanmarinoinsurance.com`, and
  `lapalmainsurance.com` through Cloudflare DNS TXT records. Keep those root
  TXT records in place so ownership remains durable.
- The new canonical sitemap was submitted on 2026-10-18. Local-domain sitemaps
  retain their existing properties. Submission does not establish indexing;
  inspect Google's processing separately from live HTTP checks.
- `node --no-warnings scripts/seo/check-domain-migration.mjs` checks the live
  project-domain redirects, query preservation, brand and public email.
- The next SEO operating layer is measurement and search operations: recheck
  sitemap processing, inspect queries by page and locale, use URL inspection
  for high-value pages, keep local profile data consistent, and let production
  search/lead evidence guide future content expansion rather than creating
  cloned or runtime-translated pages.
- The executable SEO regression path is `pnpm seo:check`. Run it after route,
  layout, metadata, localization, schema, sitemap, story, product, or domain
  changes and after production deployment.
- The canonical insurance app should be deployed through a staged root-level
  pnpm source deploy with an offline-derived staged lockfile and frozen install,
  not the nested-app prebuilt path. See
  `docs/records/2026-06-06-vercel-deployment-path.md`.
