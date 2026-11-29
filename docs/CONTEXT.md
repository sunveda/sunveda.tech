# CONTEXT — sunveda.tech handoff

**Only this:** enough for another agent to take over this repo with no chat history and lose nothing operational.
**Not this:** a second copy of SPEC or architecture — see those for detail.

Canonical strategy: [`house/DOCS_STRATEGY.md`](https://github.com/sunveda/data/blob/main/house/DOCS_STRATEGY.md)

---

## Must not lose

| Fact | Value |
| --- | --- |
| Project role | Sarveshwar Singh's multilingual technology consulting/portfolio site (SunVeda Technologies) — statically hosted, with a small Cloudflare Worker + D1 analytics plane and a separate Worker + D1 + R2 feedback plane |
| Live URL | https://sunveda.tech |
| Owners | Sarveshwar Singh |
| AI agents in use | Claude Code and Codex — see `AGENTS.md`'s "AI agents used on this project" table; other coding agents may contribute under the same rules |
| Stack locks | Zero-build static core site (`index.html`/`i18n.js`, no framework/bundler) · GitHub Pages (`main`) is the deployment mechanism · Cloudflare fronts DNS/CDN with two independent Workers (analytics, feedback), two independent D1 databases, and a private APAC R2 bucket for feedback video — never mix feedback PII/video with analytics or public Pages files |
| Open PRs that matter | At the 2026-10-14 check: #67 Vercel documentation, #68 rendering, #69 Discord, and #70 technical copy remain drafts; [#71](https://github.com/sunveda/sunveda.tech/pull/71) tracks the separate Taxable announcement. Check the live PR list for current status. |
| Production branch | `main` |
| Blockers | Feedback video retention period undecided; no real phone-recorded MP4/MOV compatibility sample run yet; Vercel hosting migration needs manual dashboard steps no agent has account access for — see below (all tracked in `SPEC.md` acceptance criteria) |
| Smoke path | `python3 -m http.server 8000` → open `http://localhost:8000/`; `npm test` for the full suite (`npm run test:layout` for just layout QA, `npm run test:feedback` for the feedback backend) |
| Hard constraints | Sole-proprietor legal/compliance wording on the public site; feedback guest PII and videos must never reach analytics, public Pages files, or GitHub context; every merged PR must update the `.footer__version` link (see `AGENTS.md`) |
| Pointers | [SPEC](SPEC.md) · [architecture](architecture.md) · [docs strategy](https://github.com/sunveda/data/blob/main/house/DOCS_STRATEGY.md) |

---

## Daiboju sign-up preview (2026-11-29)

[Site PR #81](https://github.com/sunveda/sunveda.tech/pull/81) syncs the seven-language sign-up form and iOS installation guide from [Daiboju PR #9](https://github.com/sunveda/daiboju/pull/9). The site retains its own API origin and launch gate. Native-speaker translation review and push delivery on physical phones are pending.

## Vercel hosting migration — manual steps

No AI agent has Vercel or Cloudflare dashboard access, so this cutover cannot
be automated. `vercel.json` and `.gitignore` are already prepped in the repo
(no build/install command needed — this is a zero-build static site). What's
left, for whoever has account access:

1. In Vercel: **New Project → Import Git Repository** → `sunveda/sunveda.tech`. Framework preset **Other**. `vercel.json` already disables the install/build commands, so this should deploy as a static site with no extra config.
2. Add `sunveda.tech` (and `www.sunveda.tech` if used) as a domain on the new Vercel project. Vercel will show the DNS target to use (typically a CNAME to `cname.vercel-dns.com`).
3. In Cloudflare DNS (the `sunveda.tech` zone): update the record currently pointing at GitHub Pages to point at Vercel instead. **Keep it proxied (orange cloud)** — the `sunveda-analytics-api` Worker (`/api/analytics*`, `/analyse*`) and the feedback Worker (`/api/feedback/*`) run at the Cloudflare edge and are origin-agnostic, so they keep working unchanged as long as Cloudflare stays in front. Switching to Vercel's own nameservers, or setting the record DNS-only, would break both Workers.
4. Verify on the live domain: homepage + all 12 locales, `/a/`, `/app/`, `/app/aedoko/`, `/feedback/`, `/privacy.html`, `/terms.html`, `/rsvp/`, and both Worker API paths.
5. Only after Vercel is confirmed serving production traffic: disable GitHub Pages in repo **Settings → Pages** (source: None) and remove the now-vestigial root `CNAME` file in a follow-up PR. That PR is also when `docs/architecture.md` gets its next revision entry (A10; A9 is now Daiboju) — don't document the migration as done before this step, since GitHub Pages is still the live host until then.

---

## Quick catch-up

- **Current state:** The static site, analytics dashboard, AEDoko, and private event feedback are running on the architecture described in [architecture.md](architecture.md). The birthday RSVP route is a post-event thank-you page. [PR #64](https://github.com/sunveda/sunveda.tech/pull/64) hid the homepage “Tools of the trade” section and removed its navigation links while retaining its source and translations for a possible return. The PR layout check and the `main` GitHub Pages deployment passed.
- **Priorities:** Decide how long accepted feedback and videos should be retained; verify a phone-recorded MP4/MOV upload and playback; then reconcile the runbook and [SPEC](SPEC.md) with those findings. No decision or sample result has been recorded yet. Separately, a Vercel Pro plan is now available and the site is meant to migrate off GitHub Pages — repo-side prep (`vercel.json`) is done, but the actual project/domain/DNS cutover needs a human with dashboard access (see "Vercel hosting migration" above).
- **Restart:** Read this file, [SPEC](SPEC.md), and [AGENTS.md](../AGENTS.md); compare `main` with any open PRs and check the relevant deployment before claiming a change is live. Use the proposed ownership below only when implementation is authorized.

## Proposed agent split

These are recommendations, not active assignments. Use one agent for a small scoped change.

| Owner | Starting point and scope | Deliverable and check |
| --- | --- | --- |
| Coordinator | This context, `SPEC.md`, PR and deployment state; own integration and context updates | Prioritized scope, merged-versus-live record, and final verification |
| Feedback reviewer | `feedback/README.md`, form, Worker and existing tests; do not inspect guest records | Retention proposal and phone-video test plan with privacy boundaries |
| Site reviewer | `index.html`, `i18n.js`, `tests/layout.mjs`; own any approved public-site edits | Responsive and translation checks across supported languages |

The coordinator should settle any retention decision before implementation. Run the feedback tests for backend changes and layout checks for visible page changes; keep guest data out of PRs and context.

---

## Status log

Append one dated entry per session that changes state — this is how the next
agent, or your own next session, picks up the working context without
replaying the chat. Prefer appending a line over rewriting the file.

- **2026-09-19** — Claude Code — Created `docs/CONTEXT.md` and `docs/SPEC.md`, and moved the architecture section (Mermaid diagrams, deployment map, flows, security boundaries, A1–A8 evolution) out of root `README.md` into `docs/architecture.md`, applying the house docs strategy from [`sunveda/data`](https://github.com/sunveda/data). Root `README.md` and `AGENTS.md` updated to point here. No hosting/runtime/route/API/storage/security boundary changed — documentation reorganization only.
- **2026-09-23** — Claude Code — [PR #64](https://github.com/sunveda/sunveda.tech/pull/64) hid the homepage “Tools of the trade” section and removed its navigation links. Its source and translations remain available. Layout checks and GitHub Pages deployment for the merged commit `393d1f7` passed; no architecture boundary changed.
- **2026-09-30** — Claude Code — Prepped the repo for a Vercel migration (Pro plan now available): added `vercel.json` (disables install/build — static site needs neither) and gitignored `.vercel/`. Added the migration as an in-flight `SPEC.md` requirement with acceptance criteria, and a "Vercel hosting migration — manual steps" runbook above, since no agent has Vercel or Cloudflare account access to complete the actual project import / domain / DNS cutover. GitHub Pages remains the live host; `architecture.md` is intentionally not updated yet — that happens once the cutover is verified live (see runbook step 5, future A10; A9 is now Daiboju).
- **2026-10-14** — Codex — Added the Taxable app announcement and a Japanese-inspired soroban/T icon to the homepage and app catalogue in all 12 languages, tracked in [PR #71](https://github.com/sunveda/sunveda.tech/pull/71). It is explicitly in development, not ready for tax filing, and links to the public `sunveda/taxable` repository for updates. No Taxable runtime is deployed or embedded by this website change; there is no new calculator route or tax-data collection. The icon prompt is recorded in `docs/assets/taxable-icon.md`.
- **2026-10-14** — Codex — PR #71 merged; Pages deployment and main layout checks passed. A pre-deployment icon request left a four-hour Cloudflare negative cache entry at the bare PNG URL. [PR #72](https://github.com/sunveda/sunveda.tech/pull/72) versions all three image URLs with `?v=1`; that URL returns the correct deployed image. No architecture boundary changed.

- **2026-11-04** — Codex — Prepared 16-year experience wording and Health App / Familiar announcements in 12 locales, with original SVG logos and matching catalogue anchors/structured data. Copy describes planned scope only; neither app is launched or connected by this change. Owner approved publication on 2026-11-04; the prepared change is entering the PR/CI/Pages release workflow. GitHub Pages API confirms `main` at `/` remains the deployment source. Create the PR assigned to `sunveda`, update the footer to its actual PR number and content-commit hash, and verify CI and Pages before reporting the release live. No architecture boundary changed. Validation: analytics/worker and 9 feedback tests passed; final layout checks passed all 188 scenarios across four viewports; 12-locale key coverage, SVG parsing and browser image/count checks passed.
- **2026-11-12** — Claude Code — Added Daiboju (multilingual disaster alerts for Japan, source `sunveda/daiboju`) as a preview: static pages at `/app/daiboju/`, a homepage showcase card, an `/app/` catalogue card, site-directory link, sitemap and `llms.txt` entries, and translations in all 12 locales (`i18n.js?v=31`). The pages call a separate Google Cloud Run service (deployed from `sunveda/daiboju` with `scripts/deploy-cloudrun.sh`, see its `DEPLOY.md`) that is **not deployed yet**, so `app/daiboju/config.js` leaves the API empty and the pages show their fallbacks. Sign-up is also behind a launch gate (`DAIBOJU_SIGNUP_OPEN = false`). Architecture revision **A9** recorded. Open items: deploy to Cloud Run, put its URL in `config.js`, and update `privacy.html` before opening sign-up.
- **2026-11-12** — Claude Code — Deployed the Daiboju service to Google Cloud Run (project `daiboju`, `asia-northeast1`, event credits) from Cloud Shell; the P2P earthquake WebSocket connects. `app/daiboju/config.js` now points at `https://daiboju-668725030350.asia-northeast1.run.app`. Sign-up on sunveda.tech stays closed by the launch gate until `privacy.html` covers Daiboju; messages are simulated (`CHANNELS_DRY_RUN=1`).
- **2026-11-12** — Claude Code — Listed Daiboju as live (PR 76 shipped the preview): removed every Preview label in all 12 locales (`i18n.js?v=33`), the `/app/` catalogue, the homepage card and `llms.txt`; kept the keyless tour and the drill console. Opened the site's sign-up gate and added a Daiboju section to `privacy.html`. The service still runs with simulated channels and an in-memory store, so the sign-up page shows a test-mode notice; real sign-ups also need a Cloud Run redeploy with `SIGNUP_OPEN=1`.
- **2026-11-23** — Codex — Moved the wedding WhatsApp group card below the RSVP submit button and added the official WhatsApp glyph to the join link in the three guest languages. Regenerate this page from the private wedding repository when making further changes.
- **2026-11-23** — Codex — The wedding RSVP family contact section lists the invitation’s three phone numbers in print order, each with a direct dial link.
