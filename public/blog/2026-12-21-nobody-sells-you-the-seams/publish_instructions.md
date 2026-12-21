# Publishing Instructions — Agentic

**Post:** Nobody Sells You the Seams: Where a Three-Layer Stack Actually Fails
**Slug:** `2026-12-21-nobody-sells-you-the-seams`
**Date:** 2026-12-21
**Pillar:** 8 — The Modern Business Stack
**Category (frontmatter):** Agentic Workflows
**Target URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-12-21-nobody-sells-you-the-seams

---

## 1. Files in this package

| File | Purpose |
|---|---|
| `blog_final/final.md` | Article source. Frontmatter is load-bearing (title, description, category, author). |
| `blog_images/feature_image.png` | 1280x720 hero image (`.webp` copy also in the folder; the PNG is the deployed file, matching Agentic precedent). |
| `sdira_compliance_schema/sdira_compliance_schema.json` | Four-node JSON-LD graph (Article + FAQPage + LocalBusiness + Service). |
| `publish_instructions/publish_instructions.md` | This document. |

## 2. Deploy target

Repo: `AgenticPortfolioX/AgenticRVR`
Path: `public/blog/2026-12-21-nobody-sells-you-the-seams/`

Five blobs, per the standing Agentic convention:

1. `final.md`
2. `feature_image.png`
3. `schema.json` (renamed from `sdira_compliance_schema.json` — the site builder expects this name)
4. `sdira_compliance_schema.json` (alias copy, so the registry's recorded schema path resolves)
5. `publish_instructions.md`

## 3. Deploy procedure

Use the `github-blog-deployment` skill (GitHub App JWT, no-clone Git Data API). Do not hand-edit
`src/data/blog-posts.json`, `sitemap.xml`, `feed.xml`, or `llms.txt` — the `Blog Auto-Sync` workflow
regenerates the registry after the push.

## 4. Post-deploy verification

1. **Files present on GitHub** — Contents API GET on the target path returns all 5 files.
2. **Registry** — `src/data/blog-posts.json` decoded from the Contents API base64 payload (not
   `download_url`, it is CDN-cached) contains the slug and its `schema` field is non-null.
3. **Live route** — Agentic is a basename `/AgenticRVR` SPA: navigate to the URL in a browser and
   read the rendered H1. Raw `curl` to `/blog/<slug>/` returns 404 for both correct and incorrect
   routes, so it cannot distinguish them. Fallback without a browser: grep the deployed
   `assets/index-*.js` bundle for the slug (pitfall #24).
4. **Schema on page** — `document.querySelectorAll('script[type="application/ld+json"]').length`
   should be 1, and the block should contain all four `@type` values plus 5 `Question` nodes.
5. **Table render** — `document.querySelectorAll('table').length` should be 3: a 3-row
   layer/test table, a 4-row seam table, and a 5-row handoff contract table.
6. **Internal links** — the five in-body links plus the CTA resolve. All targets verified in the
   deployed registry bundle before publish:
   - `/AgenticRVR/blog/2026-12-14-undo-button-correcting-record-you-cannot-edit`
   - `/AgenticRVR/blog/2026-11-19-garbage-in-immutable-out-oracle-problem`
   - `/AgenticRVR/blog/2026-12-17-deprecation-clock-who-owns-your-upgrade-calendar`
   - `/AgenticRVR/blog/2026-11-09-keep-consolidate-replace-stack-audit`
   - `/AgenticRVR/blog/2026-10-12-hash-dont-host-verifiable-records-architecture`
   - `/AgenticRVR/cre-backend-consulting` (CTA)
7. **External citations** — 4 outbound links, all HTTP 200 on 2026-12-21:
   - https://docs.stripe.com/webhooks
   - https://docs.stripe.com/api/idempotent_requests
   - https://docs.chain.link/cre/overview
   - https://docs.chain.link/cre/capabilities/confidential-http
8. **FAQ parity** — 5 H3s in the body, 5 `Question` nodes in the schema, names identical.
   Confirmed locally before deploy (answers are extracted verbatim from the body by the build
   script `build_seams_schema_20261221.py`).

## 5. Notes for the site owner

- **Metrics:** prose-only word count 1,586 (raw 1,946; markdown tables account for 303 words,
  frontmatter 55). Agentic ceiling is 1,700 prose. Tables: 3, all rows 4 columns, integrity
  checked with `awk -F'|'`.
- **Frontmatter:** 5 keys exactly; no byline line under the H1 (avoids the setext-H2 artifact).
- **Primary-source claims are quoted from the vendor docs on 2026-12-21:** Stripe retries event
  delivery "for up to three days with an exponential back off in live mode"; API v1 idempotency
  keys are removed once at least 24 hours old; CRE workflows declare a trigger (cron, HTTP request,
  onchain event) and nodes reach BFT consensus on results; Confidential HTTP makes a single API
  call, executes inside a secure enclave, and can AES-GCM encrypt the response. Do not tighten
  these into absolutes — "up to three days" is Stripe's own phrasing, and "single execution"
  applies to the confidential capability, not to every CRE HTTP call.
- **The five-field handoff table** is Agentic's own framework, not a standard. It is presented as
  a working contract, not a regulation.
- **No client case studies.** The Oakland County practice and the Wayne County estimator are
  illustrative roles, not named clients — Pillar 9 requires a verified outcome and none is on file.
- **No statistics were invented.** The post argues from mechanism and from Stripe's published
  behavior; no "X% of integrations fail" figure is used because no primary source was found.
- **Schema `about` node** is a long descriptive entity string, matching the structure of the
  2026-12-17 post. Keywords array carries the new topic terms plus the standing brand terms.

## 6. Suggested distribution

- LinkedIn: lead with the seam, not the tools. "Three invoices, three demos, three working parts.
  The failure lives in the handoff nobody's statement of work names." Link in the first comment.
- X: the four seams as a single numbered post; the five-field handoff contract in a reply.
- Follow-up candidates: a procurement clause list for AI and integration contracts (Pillar 8), and
  a reconciliation template an office manager can run daily (Pillar 6).
