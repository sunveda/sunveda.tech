# Architecture — sunveda.tech

Architecture **source of truth**: current diagram, deployment map, request/data
flows, security boundaries, and revision history. House-wide rules for this
file live at [`sunveda/data` → `house/DOCS_STRATEGY.md`](https://github.com/sunveda/data/blob/main/house/DOCS_STRATEGY.md).

**Current architecture revision: A9 · Hosted app with an external API (2026-11-12)**

A9 adds Daiboju's static pages at `/app/daiboju/`, which call a separately
deployed Google Cloud Run service. Daiboju is listed as live and sign-up is open, covered
by `privacy.html`; the service still simulates delivery (test mode). A8 (private event feedback) remains deployed and
verified; how long accepted feedback is retained is still open (tracked in
[`SPEC.md`](SPEC.md)).

> **MANDATORY — keep this file synchronized with architecture changes.**
> The diagrams, deployment map, and architecture history must be updated in
> the same pull request whenever a change affects hosting, runtime services,
> public routes, APIs, data storage, automation, external integrations, or
> security boundaries. See [`AGENTS.md`](../AGENTS.md) for the full rule.

## Current architecture

```mermaid
flowchart TB
  visitor[Website visitor]
  contributor[Community contributor]
  maintainer[Repository maintainer]

  subgraph edge[Cloudflare edge · sunveda.tech]
    cf[DNS, CDN and route matching]
    worker[Analytics Worker<br/>sunveda-analytics-api]
    feedbackWorker[Feedback Worker<br/>/api/feedback/*]
  end

  subgraph static[GitHub Pages · main branch]
    site[Static website<br/>HTML + CSS + JavaScript]
    dashboard[Analytics dashboard<br/>/a/]
    apphub[Application catalogue<br/>/app/]
    aedoko[AEDoko emergency finder<br/>/app/aedoko/]
    daiboju[Daiboju disaster-alert pages<br/>/app/daiboju/]
    pages[Legal and birthday RSVP pages]
    wedding[Wedding invitation and RSVP<br/>/tipu-wedding/]
    feedback[Guest form + private host dashboard<br/>/feedback/ · /feedback/admin/]
  end

  subgraph appsource[Application source]
    aedrepo[sunveda/aedoko<br/>React + static AED snapshot]
    aedbuild[Versioned static bundle]
    taxableRepo[sunveda/taxable<br/>Crypto tax calculator in development]
    daibojuRepo[sunveda/daiboju<br/>Pages + Cloud Run service source]
  end

  subgraph daibojuPlane[Daiboju alert plane · outside this repository]
    daibojuApi[Daiboju on Google Cloud Run · asia-northeast1<br/>API + in-process hazard listener · 1 always-on instance]
    daibojuStore[(Encrypted contacts<br/>in-memory in test mode · Upstash Redis for production)]
    secrets[(Secret Manager<br/>data key · drill/ingest secrets · Gemini key)]
    argon[Gemini 4 Argon API]
    gsi[GSI evacuation-site tiles]
    hazardFeed[Official hazard data<br/>JMA via P2P地震情報]
    delivery[Delivery providers<br/>Web Push · Resend email · LINE · Twilio SMS/WhatsApp]
  end

  subgraph community[GitHub community review plane]
    forms[Structured issue forms<br/>City source + feedback]
    issues[Public labeled issues]
    proposal[Issue-triggered Action<br/>Unverified draft proposal PR]
  end

  subgraph data[Analytics data plane]
    d1[(Cloudflare D1<br/>sunveda-analytics)]
    archive[(analytics-data branch<br/>Markdown audit archive)]
  end

  subgraph providers[Measurement providers]
    cfa[Cloudflare Analytics]
    ga[Google Analytics 4]
    goat[GoatCounter]
  end

  subgraph maps[Map provider]
    openfreemap[OpenFreeMap<br/>Vector style and tiles]
  end

  subgraph automation[GitHub Actions]
    collector[Daily analytics collector<br/>30-day gap reconciliation + retries]
    layoutqa[Playwright multilingual layout checks<br/>PR, main and weekly]
  end

  feedbackDB[(Private feedback D1 · APAC)]
  feedbackVideos[(Private video R2 · APAC)]
  turnstile[Cloudflare Turnstile]
  cf -->|/feedback/| feedback
  feedback -->|Answers and video chunks| feedbackWorker
  feedbackWorker --> feedbackDB
  feedbackWorker --> feedbackVideos
  feedbackWorker -->|Verify guest challenge| turnstile
  maintainer -->|Host session| feedback

  visitor --> cf
  cf -->|Static routes| site
  cf -->|/a/| dashboard
  cf -->|/app/| apphub
  cf -->|/app/aedoko/| aedoko
  cf -->|/app/daiboju/| daiboju
  cf -->|/privacy, /terms, /rsvp| pages
  cf -->|/tipu-wedding/| wedding
  wedding -->|Household RSVP or private edit| weddingScript[Wedding Apps Script]
  weddingScript --> weddingSheet[(Private wedding response spreadsheet)]
  cf -->|/analyse → 308 /a/| worker
  cf -->|/api/analytics*| worker
  dashboard -->|GET aggregate snapshots| worker
  worker --> d1

  aedrepo --> aedbuild
  aedbuild -->|Vendored release artifact| aedoko
  apphub -->|Open application| aedoko
  apphub -->|Open| daiboju
  daibojuRepo -->|Synced static pages| daiboju
  daiboju -->|Sign-up, guidance · CORS| daibojuApi
  daibojuApi --> daibojuStore
  daibojuApi -->|Official hazard data only| argon
  hazardFeed -->|WebSocket held by the service, polling while disconnected| daibojuApi
  secrets -.->|Mounted as env at deploy| daibojuApi
  daibojuApi -->|Decrypted contact + alert text, per message| delivery
  delivery -. Alert with link to /app/daiboju/go .-> visitor
  daiboju -. Nearest site computed on device .-> gsi
  site -->|Taxable details · /app/#taxable| apphub
  apphub -. Follow development · outbound link .-> taxableRepo
  aedoko -. Map opened on demand .-> openfreemap
  aedoko -. Add city or feedback .-> forms
  contributor --> forms
  forms --> issues
  issues -->|City submissions only| proposal
  proposal -->|Maintainer review before merge| aedrepo

  site -. sends browser events .-> ga
  site -. sends browser events .-> goat
  collector --> cfa
  collector --> ga
  collector --> goat
  collector -->|Normalized JSON + bearer token| worker
  collector -->|Daily Markdown report| archive
  maintainer --> layoutqa
  layoutqa -. validates 4 viewports .-> site
  layoutqa -. validates .-> dashboard
  layoutqa -. validates .-> apphub
  layoutqa -. validates .-> aedoko
  layoutqa -. validates .-> pages
```

## Deployment map

| Component                        | Technology                                                                                | Deployed to                                                                         | Source                                                                                                             |
| -------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Event feedback                   | Static ES modules + Worker, separate APAC D1, managed Turnstile and private APAC R2     | Pages `/feedback/`, `/feedback/admin/`; Worker `/api/feedback/*`                    | `feedback/`, [runbook](../feedback/README.md)                                                                      |
| Main website                     | Plain HTML, inline CSS, browser JavaScript                                                | GitHub Pages from `main`                                                            | `index.html`, `i18n.js`                                                                                            |
| Analytics dashboard              | Plain HTML, inline CSS, SVG and browser JavaScript                                        | GitHub Pages from `main`                                                            | `a/index.html`                                                                                                     |
| Application catalogue            | Plain HTML, inline CSS and shared client-side translations                                | GitHub Pages route `/app/`                                                          | `app/index.html`, `i18n.js`                                                                                        |
| Taxable announcement             | Static in-development card with a link to the public development repository               | Homepage `#showcase` and `/app/#taxable`; no calculator hosted by this repository     | `index.html`, `app/index.html`, `i18n.js`                                                                          |
| AEDoko application               | Static React bundle with a committed AED data snapshot                                    | GitHub Pages route `/app/aedoko/`                                                   | `app/aedoko/`, built from [`sunveda/aedoko`](https://github.com/sunveda/aedoko)                                    |
| Daiboju pages                    | Path-relative static HTML/CSS/JS, service worker, `config.js` pointing at the API          | GitHub Pages route `/app/daiboju/`                                                  | `app/daiboju/`, synced from `public/` in [`sunveda/daiboju`](https://github.com/sunveda/daiboju)                    |
| Daiboju service                  | Node 22 container (`server.mjs`): API, CORS for `sunveda.tech`, in-process hazard listener; Gemini 4 Argon; secrets in Secret Manager | Google Cloud Run `daiboju`, `asia-northeast1`, min = max = 1 instance, CPU always allocated (not deployed by this repository) | [`sunveda/daiboju`](https://github.com/sunveda/daiboju) — `DEPLOY.md`, `scripts/deploy-cloudrun.sh`          |
| Daiboju delivery                 | Web Push (VAPID), Resend email, LINE Messaging API, Twilio SMS and WhatsApp                | Third-party providers called from the Daiboju API                                   | `api/_lib/channels.js` in [`sunveda/daiboju`](https://github.com/sunveda/daiboju)                                 |
| AEDoko interactive map           | Lazy MapLibre GL bundle, browser-side GeoJSON clustering, and OpenFreeMap vector tiles    | Loaded only after a visitor opens the map at `/app/aedoko/`                         | `app/aedoko/assets/`, built from `app/map-panel.tsx` in [`sunveda/aedoko`](https://github.com/sunveda/aedoko)      |
| AEDoko community review          | GitHub Issue Forms plus issue-triggered GitHub Actions                                    | Issues and unverified draft PRs in `sunveda/aedoko`                                 | `.github/ISSUE_TEMPLATE/`, `.github/workflows/community-city-pr.yml`, `community/` in the AEDoko source repository |
| Analytics API and alias redirect | Cloudflare Worker, ES modules                                                             | Cloudflare Workers, route `sunveda.tech/api/analytics*` and `sunveda.tech/analyse*` | `analytics/worker/`                                                                                                |
| Analytics database               | Cloudflare D1                                                                             | APAC region                                                                         | Schema in `analytics/worker/schema.sql`                                                                            |
| Daily collector                  | Zero-dependency Node.js 24 scripts with transient retry and 30-day gap reconciliation     | GitHub Actions                                                                      | `analytics/collect.mjs`, `analytics/reconcile.mjs`, `.github/workflows/analytics.yml`                              |
| Multilingual layout QA           | Playwright with 220 route, language, and viewport combinations                            | GitHub Actions on pull requests, `main`, weekly, and manual dispatch                | `tests/layout.mjs`, `.github/workflows/layout-tests.yml`                                                           |
| Human-readable archive           | Markdown reports                                                                          | Orphan-style `analytics-data` Git branch                                            | `analytics/reports/YYYY-MM-DD.md` on that branch                                                                   |
| Wedding RSVP | Static English, Hindi and Marathi form with a dedicated Apps Script endpoint | GitHub Pages at `/tipu-wedding/` and an owner-managed Google Sheet | `tipu-wedding/`, generated from [sunveda/tipu-wedding](https://github.com/sunveda/tipu-wedding) |
| Legal and event pages            | Plain HTML                                                                                | GitHub Pages from `main`                                                            | `privacy.html`, `terms.html`, `rsvp/index.html`                                                                    |
| Domain and CDN                   | `CNAME` plus Cloudflare DNS/CDN                                                           | Cloudflare in front of GitHub Pages                                                 | `CNAME` and Cloudflare configuration                                                                               |

### Birthday event page context

After the party, `/rsvp/` is a parking page: a bilingual thank-you for everyone who celebrated on 12 September 2026, a note that RSVPs and cancellations are closed, and a 20-second counter that then redirects to the homepage (a `<noscript>` meta refresh covers the same thing without JavaScript). It keeps the invitation's warm identity because the link still sits in LINE and WhatsApp group history, so its Open Graph card has to make sense to someone opening it months later. It no longer links to the Apps Script RSVP web app, which is closed in [the birthday app repository](https://github.com/sunveda/sanya-2nd-birthday-celebrations); the event details, venue directions and timeline it used to carry are archived verbatim at [`docs/archive/rsvp-invitation-2026-09-12.html`](archive/rsvp-invitation-2026-09-12.html) and summarised in [`docs/archive/README.md`](archive/README.md), alongside that repository's [CONTEXT.md](https://github.com/sunveda/sanya-2nd-birthday-celebrations/blob/main/CONTEXT.md).

To update the wedding RSVP, regenerate `tipu-wedding/` with the website build command in the wedding repository. A merge to the website’s `main` branch publishes the guest page. Apps Script deployments are managed separately.

## Technology choices

- **Zero-build core website.** The portfolio and legal pages remain plain static files. Independently maintained applications such as AEDoko may be committed as versioned static bundles under `app/`.
- **Client-side internationalization.** `i18n.js` contains 12 locales: English,
  Japanese, Korean, Chinese, Spanish, German, French, Portuguese, Russian,
  Arabic, Hindi, and Italian.
- **Design system.** CSS custom properties provide themes, spacing, typography,
  radii, and colors. Instrument Serif and DM Sans are loaded from Google Fonts;
  Lucide supplies icons.
- **Installable metadata.** `site.webmanifest` and the icon assets provide PWA-style metadata without a service worker.
- **On-demand map payload.** AEDoko keeps MapLibre GL, its styles, the full AED snapshot, and external map tiles out of the initial emergency-finder request. A separate lazy bundle loads them only when a visitor opens the map.
- **Three independent analytics views.** Cloudflare measures HTTP/CDN traffic;
  GA4 and GoatCounter measure visitors differently. Their totals are never added
  together, and unavailable data remains missing rather than becoming zero.
- **Database-backed dashboard.** The browser reads normalized aggregate snapshots
  from D1 through a same-origin Worker API; it never receives provider credentials
  or visitor-level records.
- **Automated responsive QA.** Playwright serves the checkout locally and checks
  four viewport sizes across every shared-site and AEDoko language. It fails on
  heading-line collisions, clipped text, header collisions, broken mobile menus,
  or horizontal overflow without changing the zero-build deployment.

## Request and data flows

### Website delivery

1. Cloudflare receives traffic for `sunveda.tech`.
2. Worker routes intercept only the analytics API and `/analyse` alias.
3. GitHub Pages serves the core site, dashboard, legal pages, the `/app/` catalogue, and `/app/aedoko/` from `main`.
4. The application catalogue is a static discovery page that links to reviewed applications hosted beneath `/app/`.
5. AEDoko runs entirely in the browser from a versioned static bundle. Its location calculations and AED snapshot reads do not require a SunVeda server API.
6. The initial AEDoko route does not request the map bundle, AED snapshot, or map tiles. Those resources load only after the visitor selects **View all AEDs on map**.
7. A merge to `main` is the static-site deployment mechanism. Core pages have no build artifact; hosted applications commit their reviewed static release artifacts.

### Taxable development announcement

1. The homepage Taxable card links to its entry at `/app/#taxable` in the existing catalogue.
2. Both cards identify the crypto tax calculator as in development and not yet ready for tax filing. The catalogue distinguishes two live applications (AEDoko and Daiboju) from three in development (Taxable, Health App and Familiar).
3. **Follow development** opens the public `sunveda/taxable` repository in a new tab. The website does not embed or call the separately developed Taxable application or API.

### Daiboju disaster alerts

1. GitHub Pages serves the static Daiboju pages at `/app/daiboju/` (sign-up, `go.html` next steps, `demo.html` drill console marked `noindex`).
2. The pages call the separately deployed Daiboju Cloud Run service (`window.DAIBOJU_API` in `app/daiboju/config.js`: `https://daiboju-668725030350.asia-northeast1.run.app`, deployed 2026-11-12) with CORS limited to `https://sunveda.tech`. Sign-up has two gates: the page's `DAIBOJU_SIGNUP_OPEN` in `config.js` (open since `privacy.html` covers Daiboju, 2026-11-12) and the service's `SIGNUP_OPEN`, reported as `signupOpen` by `/api/config`. The form shows "Sign-up opens soon" if either is explicitly closed; drill opt-ins (`?drill=1`) are always allowed. While the service reports anything but `dryRun: false`, the form carries a test-mode notice that alerts are simulated and sign-ups may be cleared on restart.
3. Sign-up sends only a delivery address (push subscription, email, phone or a LINE linking code), language and prefecture to the API, which stores the contact encrypted (in memory while in test mode, so a restart clears it; Upstash Redis for production). An expired push subscription leaves a 30-day, contact-free renewal note so the service worker's renewal can restore it; an unsubscribe leaves none.
4. `tour.html` ("See how it works") and `go.html?demo=` run a simulated alert entirely in the browser from `demo-data.js`, which is generated from the service's real rules and templates; they make no API calls.
5. Official hazard data (JMA, relayed by P2P地震情報) reaches the Daiboju Cloud Run service, which holds the P2P地震情報 WebSocket itself and ingests each message in-process. The API sends a fixed first alert, then rule-decided next steps written by Gemini 4 Argon per prefecture and language, through each subscriber's chosen provider.
6. Alert messages link back to `/app/daiboju/go?...`. That page fetches non-personal guidance from the API, then computes the nearest designated evacuation site in the browser from GSI tiles and opens a Google Maps walking-directions link. Coordinates are never sent to SunVeda.

### AEDoko interactive map

1. The emergency finder renders without loading MapLibre GL, the map stylesheet, OpenFreeMap tiles, or the full Tokyo snapshot.
2. Selecting **View all AEDs on map** dynamically loads the map component and existing versioned AED snapshot.
3. The browser represents all 4,772 coordinate-valid records as GeoJSON and clusters nearby points on-device as the visitor pans and zooms.
4. Cluster selection zooms into its members. Individual AED markers show the name, address, placement details, status, and a link to Google Maps walking directions.
5. The map starts with the full Tokyo extent and does not request geolocation automatically. **Center on me** triggers the browser permission prompt and uses the position only in memory.

### Daily analytics collection

1. GitHub Actions runs at 23:00 UTC (08:00 JST) or by manual dispatch.
2. `analytics/reconcile.mjs` compares the latest 30 calendar days with the public D1-backed API and selects yesterday plus every missing or incomplete date.
3. `analytics/collect.mjs` reads Cloudflare, GA4, and GoatCounter independently for each selected date. GoatCounter retries transient API responses with exponential backoff.
4. A repair preserves any previously complete provider result if another provider is temporarily unavailable, rather than regressing a good snapshot.
5. Each selected date generates a Markdown report and normalized versioned JSON snapshot named from the snapshot date, not the workflow start date.
6. Markdown reports are committed only to `analytics-data` using an isolated Git worktree.
7. JSON snapshots are authenticated and upserted through the Worker into D1; a final completeness check makes unresolved provider gaps visible as a failed workflow run.
8. `/a/` fetches 7, 14, 30, or 90 snapshots from `GET /api/analytics` and links directly to each provider dashboard.

### Multilingual layout regression checks

1. GitHub Actions runs the Playwright suite for relevant pull requests and pushes to `main`, every Monday at 09:15 JST, or by manual dispatch.
2. The suite serves the checked-out static files on a loopback-only ephemeral port.
3. Chromium checks 360×800, 390×844, 768×1024, and 1366×768 viewports.
4. The homepage and `/app/` run in all 12 shared locales, AEDoko runs in all 16 available language choices, and the legal, RSVP, analytics and Daiboju routes run in English (Daiboju next steps also in Japanese). Daiboju routes with `daiboju-mock` get mocked API fixtures so the connected sign-up form and full guidance page are audited; the others audit the API-unreachable fallbacks.
5. The job fails when it finds text clipping, multi-line heading collisions, header collisions, mobile-menu overflow, or document-level horizontal overflow.

### AEDoko community contributions

1. AEDoko links contributors to structured GitHub forms for a city source proposal or general feedback.
2. Both forms create public, labeled issues in `sunveda/aedoko`; contributors are warned not to submit private or active-emergency information.
3. A new city issue triggers a narrowly scoped GitHub Action that copies the issue into a new branch and opens an unverified draft source-proposal PR.
4. The draft PR is assigned to `sunveda` for publisher, licensing, freshness, coverage, coordinate, and address review.
5. Merging a proposal records a source lead only. Dataset-specific import, normalization, validation, and a reviewed release remain separate steps before any AED location reaches the live snapshot.
6. Feedback submissions remain labeled issues and do not create proposal PRs.

## Security boundaries

The wedding page sends household details directly to its Apps Script over HTTPS. The static site serves the form and artwork. Guest records and edit-key hashes stay in the private wedding spreadsheet. Each private edit link carries its bearer key in the URL fragment. The backend uses file-scoped Google authorization.


- Provider credentials and the ingestion token are GitHub Actions secrets.
- Local collector credentials use macOS Keychain services prefixed with `sunveda.analytics.`.
- The Worker stores only `INGEST_TOKEN` as an encrypted Worker secret.
- D1 and the public API contain aggregate snapshots only.
- `POST /api/analytics/ingest` requires the ingestion bearer token; public requests are read-only.
- `/a/` is marked `noindex, nofollow`, is no longer listed in the homepage site directory, and displays no visitor-level data.
- AEDoko keeps geolocation in browser memory, calculates nearest results on-device, and does not send coordinates to SunVeda analytics or storage.
- Opening the AEDoko map makes ordinary style and tile requests to OpenFreeMap. The provider can receive standard request metadata and the requested viewport can indicate the approximate area being viewed; no AED record or exact device coordinate is uploaded by AEDoko.
- AEDoko requests device location only after the visitor selects **Center on me**. The exact position remains in browser memory and is not stored by SunVeda.
- Community form submissions are public GitHub issues. The forms explicitly prohibit private or active-emergency information.
- The AEDoko workflow receives write access only to repository contents, issues, and pull requests. It stores untrusted submissions as inert Markdown and never executes their content.
- Community submissions cannot modify the live AED snapshot automatically; a separate maintainer review and data-import change are required.
- Layout checks use only repository files on a loopback server, require read-only repository access, and receive no production credentials or visitor data.
- Daiboju is the first `/app/` route that sends personal data (an alert contact) to a backend. That backend is the separate Daiboju Cloud Run service in its own Google Cloud project, not a Cloudflare Worker, and it never shares storage with analytics or feedback. Contacts are AES-256-GCM encrypted at rest; Gemini 4 Argon receives official hazard data, an area and a language only; every message carries a one-tap delete link. Real (non-drill) sign-ups are covered by the Daiboju section of `privacy.html` (2026-11-12).
- Daiboju contacts are decrypted only at send time and passed to the one delivery provider the subscriber chose (push service, Resend, LINE or Twilio), which receives that contact and the alert text. The data key, drill and ingest secrets, Gemini key and provider keys live in Google Secret Manager and are mounted into the Cloud Run service; the pages and this repository hold none of them.
- On `/app/daiboju/go`, the exact position stays in browser memory, but the page downloads the public GSI evacuation-site tiles around it (zoom 10, roughly 40 km), so GSI can infer the visitor's approximate area. The page discloses this.
- The Daiboju pages hold no credentials. After a browser-push sign-up they keep only the API origin, language and prefecture in Cache Storage so the service worker can renew a replaced subscription; no record id or delete token is stored in the browser.
- The Taxable listing collects no tax or transaction data. Its development link sends ordinary browser request metadata to GitHub only after a visitor selects it.
- Guest contact details live only in a dedicated feedback D1 database; videos live in private R2 and stream through authenticated Worker endpoints. Feedback data must never flow into analytics, public Pages files, or GitHub context. See [feedback setup, data flows, API and retention runbook](../feedback/README.md).

## Architecture evolution

These are **architecture revisions**, not marketing/footer release numbers.

```mermaid
flowchart LR
  A1["A1 · 2026-07-03<br/>Static launch"]
  A2["A2 · 2026-07-03<br/>Client multilingual experience"]
  A3["A3 · 2026-08-09–11<br/>Automated multi-source analytics"]
  A4["A4 · 2026-08-30<br/>Worker + D1 dashboard"]
  A5["A5 · 2026-08-30<br/>Hosted AEDoko route"]
  A6["A6 · 2026-08-30<br/>Community contribution review"]
  A7["A7 · 2026-08-30<br/>On-demand AED map"]

  A1 -->|Reach a broader audience<br/>without adding a backend| A2
  A2 -->|Measure traffic and retain<br/>an auditable daily record| A3
  A3 -->|Avoid reading Git files at runtime;<br/>serve normalized trends efficiently| A4
  A4 -->|Publish a focused emergency tool<br/>under the owned domain| A5
  A5 -->|Collect new-city sources safely<br/>without auto-publishing emergency data| A6
  A6 -->|Explore every published location<br/>without taxing finder startup| A7

  classDef current fill:#01696f,color:#fff,stroke:#83e6c2,stroke-width:2px;
  A8["A8 · 2026-09-11<br/>Private event feedback"]
  A7 -->|Reusable events and private uploads| A8
  A9["A9 · 2026-11-12<br/>App route with external API"]
  A8 -->|Multilingual alerts need a live backend| A9
  class A9 current;
```

| Revision                                        | Change                                                                                                                                                                  | Why the architecture changed                                                                                                                                                        |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A1 · Static launch**                          | Plain HTML/CSS/JS on GitHub Pages with the `sunveda.tech` custom domain.                                                                                                | Minimize operational cost and complexity while keeping every deployment inspectable.                                                                                                |
| **A2 · Multilingual client**                    | Added browser-side translations, theme handling, responsive behavior, and PWA metadata without adding a server or build pipeline.                                       | Support international visitors while preserving zero-build hosting.                                                                                                                 |
| **A3 · Automated analytics**                    | Added GA4 and GoatCounter browser measurement plus a scheduled Node.js collector for Cloudflare, GA4, and GoatCounter. Daily reports were isolated on `analytics-data`. | Compare complementary measurements and preserve a human-readable audit trail without polluting the deployment branch.                                                               |
| **A4 · Edge analytics platform**                | Added `/a/`, a Cloudflare Worker API, D1 snapshots, protected ingestion, historical backfill, and an edge redirect from `/analyse` to `/a/`.                            | Make range-based dashboard queries fast and consistent, keep provider secrets server-side, and retain Markdown only as an archive rather than a runtime database.                   |
| **A5 · Hosted application route**               | Added AEDoko as a versioned static application at `/app/aedoko/`, built from the separate `sunveda/aedoko` repository and vendored into the main Pages deployment.      | Give the emergency finder a stable URL on the owned domain without widening Worker routes, adding a runtime backend, or changing the zero-build core website.                       |
| **A6 · Community contribution review pipeline** | Added structured city and feedback Issue Forms in `sunveda/aedoko`; city issues generate unverified draft source-proposal PRs through a restricted GitHub Action.       | Invite community source discovery while keeping unverified links and coordinates outside the emergency-use dataset until explicit maintainer review and separate import validation. |
| **A7 · On-demand AED map**                      | Added a lazy full-screen MapLibre map with browser-side clustering for all 4,772 published Tokyo AED records and OpenFreeMap vector tiles.                              | Let visitors explore the complete dataset visually while preserving the fast initial emergency-finder path and making geolocation an explicit action.                               |
| **A8 · Private event feedback**                 | Adds a reusable guest form, authenticated host dashboard, dedicated Worker/D1, managed Turnstile and private multipart R2 video storage.                                | Store private contact details and videos independently of public analytics without migrating the static site.                                                                       |
| **A9 · Hosted app with an external API**        | Added Daiboju's static pages at `/app/daiboju/`, calling a separately deployed Google Cloud Run service (API + hazard listener, Gemini 4 Argon, Secret Manager) via CORS; nearest-site search stays in the browser. | Disaster alerts need an always-on backend for sign-up and delivery. Keeping it in its own project avoids widening Cloudflare Worker routes or mixing alert contacts with analytics or feedback data. |

### Non-revision architecture maintenance

| Date           | Change                                                                                                     | Revision impact                                                                                                                                                  |
| -------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **2026-12-23** | Removed Vercel preview configuration and retired the proposed hosting migration. | A9 continues to use GitHub Pages behind Cloudflare for the public site. |
| **2026-11-23** | Published the trilingual wedding RSVP at `/tipu-wedding/`, backed by the wedding Apps Script and private Sheet. | Uses the existing static application and external API pattern. The birthday route keeps its archived thank-you page. |
| **2026-09-01** | Added the static `/app/` catalogue route and linked it from the main site.                                 | No revision increment: this extends the existing GitHub Pages application-hosting pattern without changing a platform, runtime, data flow, or security boundary. |
| **2026-09-01** | Added Playwright multilingual layout regression checks for pull requests, `main`, and weekly verification. | No revision increment: this is repository QA only and does not change the public runtime, hosting boundary, or visitor data flow.                                |
| **2026-09-11** | Added the translated `#site-directory` homepage section linking to every public visitor page.               | No revision increment: a human-readable navigation aid; no change to the XML sitemap, existing `noindex` settings, or a runtime/deployment boundary.             |
| **2026-09-11** | Production verification of A8: the feedback Worker, route, Turnstile, secrets, APAC D1 database, and private APAC R2 bucket were deployed and verified live. The API advertised video as enabled, the hourly cleanup trigger was active, and a generated MP4 completed a byte-identical R2 upload/download round trip before deletion; the bucket and database were returned to zero test data. Existing RSVP cancellation hosting and the separately merged timeline PR #50 were unaffected. | No revision increment: confirms A8 as deployed, does not change the boundary. |
| **2026-09-19** | Moved this architecture documentation from `README.md` into `docs/architecture.md` per the house docs strategy in [`sunveda/data`](https://github.com/sunveda/data/blob/main/house/DOCS_STRATEGY.md); added `docs/CONTEXT.md` and `docs/SPEC.md`. | No revision increment: documentation reorganization only — no hosting, runtime, route, API, storage, or security boundary changed. |
| **2026-10-14** | Added the Taxable crypto tax calculator announcement to the homepage and existing app catalogue, with a public development-repository link. | No revision increment: static content and user-initiated navigation only; no calculator runtime, new route, tax-data storage, or credential integration was added. |

Operational hardening on 2026-09-16 kept A8 unchanged: the existing analytics
pipeline now retries transient provider responses, reconciles incomplete dates
across a rolling 30-day window, preserves previously valid provider results,
and fails visibly when a collected snapshot remains incomplete. This changed
recovery behavior, not the system boundary or deployment platform.

### Architecture decisions that remain active

| Decision                                      | Status | Revisit when                                                                                                                                 |
| --------------------------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Keep the core public site zero-build          | Active | Static-file maintenance becomes less reliable than a small build pipeline. Hosted applications may provide reviewed static bundles.          |
| Host focused applications under `/app/`       | Active | Independent deployment or runtime requirements make vendored static bundles difficult to audit or update.                                    |
| Keep community AED submissions proposal-only  | Active | A source-independent validation and normalization pipeline can safely prove submitted records before publication.                            |
| Keep the AED map payload strictly on demand   | Active | Map exploration becomes the primary emergency flow or measured usage justifies the additional initial payload and third-party tile requests. |
| Host app backends outside this repository     | Active | An app's API needs to share the `sunveda.tech` origin (cookies, same-origin requests) or Cloudflare Workers become the preferred runtime. |
| Keep analytics providers separate             | Active | A validated cross-provider identity and metric model exists.                                                                                 |
| Use D1 as dashboard source of truth           | Active | Query volume, retention, or analysis requirements exceed the current snapshot model.                                                         |
| Retain `analytics-data` as an audit archive   | Active | A replacement provides equally reviewable and recoverable history.                                                                           |
| Serve `/analyse` as an edge redirect to `/a/` | Active | The canonical dashboard route changes.                                                                                                       |

## Pointers

- [`CONTEXT.md`](CONTEXT.md) — agent handoff
- [`SPEC.md`](SPEC.md) — living requirements, shipped/in-flight/planned status
- [`README.md`](README.md) — docs index
- [House docs strategy](https://github.com/sunveda/data/blob/main/house/DOCS_STRATEGY.md)
