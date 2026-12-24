# Publishing Instructions — Agentic

**Post:** Direct Is a Junk Drawer: Finding Out Where Your Leads Actually Came From
**Slug:** `2026-12-24-direct-is-a-junk-drawer-measuring-lead-sources`
**Date:** 2026-12-24
**Pillar:** 6 — Website & Conversion Strategy
**Category (frontmatter):** Agentic Workflows
**Target URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-12-24-direct-is-a-junk-drawer-measuring-lead-sources

---

## 1. Files in this package

| File | Purpose |
|---|---|
| `blog_final/final.md` | Article source. Frontmatter is load-bearing (title, description, category, author). |
| `blog_images/feature_image.png` | 1280x720 hero image (`.webp` copy alongside at 144 KB; the PNG is the deployed file, matching Agentic precedent). |
| `sdira_compliance_schema/sdira_compliance_schema.json` | Four-node JSON-LD graph (Article + FAQPage + LocalBusiness + Service). |
| `publish_instructions/publish_instructions.md` | This document. |

## 2. Deploy target

Repo: `AgenticPortfolioX/AgenticRVR`
Path: `public/blog/2026-12-24-direct-is-a-junk-drawer-measuring-lead-sources/`

Five blobs, per the standing Agentic convention:

1. `final.md`
2. `feature_image.png`
3. `schema.json` (renamed from `sdira_compliance_schema.json` — the site builder expects this name)
4. `sdira_compliance_schema.json` (alias copy, so the registry's recorded schema path resolves)
5. `publish_instructions.md`

## 3. Deploy procedure

Use the `github-blog-deployment` skill (GitHub App JWT, no-clone Git Data API). Do not hand-edit
`src/data/blog-posts.json`, `sitemap.xml`, `feed.xml`, or `llms.txt` — the `Blog Auto-Sync`
workflow regenerates the registry after the push.

## 4. Post-deploy verification

1. **Files present on GitHub** — Contents API GET on the target path returns all 5 files.
2. **Registry** — `src/data/blog-posts.json` decoded from the Contents API base64 payload (not
   `download_url`, it is CDN-cached) contains the slug and its `schema` field is non-null.
3. **Live route** — Agentic is a basename `/AgenticRVR` SPA: navigate to the URL in a browser and
   read the rendered H1. Raw `curl` to `/blog/<slug>/` returns 404 for both correct and incorrect
   routes. Fallback without a browser: grep the deployed `assets/index-*.js` bundle for the slug.
4. **Schema on page** — one `script[type="application/ld+json"]` block containing Article,
   FAQPage, LocalBusiness, Service and 5 `Question` nodes.
5. **Table render** — `document.querySelectorAll('table').length` should be 3: four mechanisms of
   referrer loss, four resolvable surfaces, six monthly numbers.
6. **Internal links** — verified present in the deployed bundle before publish:
   - `/AgenticRVR/blog/2026-11-12-intake-path-audit-quote-requests`
   - `/AgenticRVR/blog/2026-12-03-internal-sale-what-buyer-needs-from-your-website`
   - `/AgenticRVR/digital-launchpad` (CTA)
7. **External citations** — 9 outbound links, all Google official documentation, all HTTP 200 on
   2026-12-24:
   - https://support.google.com/analytics/answer/9756891 (default channel group)
   - https://support.google.com/analytics/answer/9164320 (AI Assistant channel, 13 May 2026)
   - https://support.google.com/analytics/answer/11161109 (behavioral modeling for consent mode)
   - https://support.google.com/analytics/answer/13682862 (Search Console 16 months)
   - https://support.google.com/analytics/answer/7667196 (data retention 2 / 14 months)
   - https://support.google.com/analytics/answer/9267735 (recommended events)
   - https://support.google.com/analytics/answer/16376749 (Lead acquisition report)
   - https://support.google.com/business/answer/9918094 (Business Profile performance)
   - https://support.google.com/business/answer/3038177 (representation guidelines)
8. **FAQ parity** — 5 H3s in the body, 5 `Question` nodes in the schema, names identical and
   answers verbatim. Confirmed locally 2026-12-24 before deploy.

## 5. Notes for the site owner

- **Metrics:** prose-only word count 1,615 (raw 2,099; tables 413 words, frontmatter 71).
  Agentic ceiling 1,700. Tables: 3, all rows 5 fields, integrity checked with `awk -F'|'`.
- **Frontmatter:** 5 keys exactly; no byline line under the H1 (avoids the setext-H2 artifact).
- **Claims are quoted from Google's own documentation on 2026-12-24:** "Direct is the channel by
  which users arrive at your site/app via a saved link or by entering your URL"; the AI Assistant
  channel and `ai-assistant` medium arrived 13 May 2026 and exclude AI Overviews / AI Mode, which
  count as Organic Search; behavioral modeling requires at least 1,000 events per day with
  `analytics_storage='denied'` for 7 days and 1,000 daily users sending granted events on 7 of the
  previous 28 days; Search Console keeps 16 months; a standard Analytics property retains
  user-level and event-level data 2 or 14 months. Do not tighten these into absolutes — the
  retention figure has 360-only exceptions (26/38/50 months) and Large/XL properties are capped
  at 2 months.
- **No client case studies, no invented statistics.** The opening "1,140 sessions / 41 percent
  direct / six form fills" is an illustrative composite, not a client's report. No "X% of direct
  traffic is misattributed" figure is used: the circulating percentages have no published
  methodology.
- **The "no idea" row** in the six-number table is the post's own argument, not a standard.
- **Schema `about` node** is a long descriptive entity string, matching the structure of the
  2026-12-17 and 2026-12-21 posts. Keywords carry the new measurement terms plus the standing
  brand terms.

## 6. Suggested distribution

- LinkedIn: lead with the definition. "Google's own definition of Direct traffic is 'a saved link
  or a typed URL.' That is where your truck lettering, your PDF proposals, and half your
  referrals go to die." Link in the first comment.
- X: the four mechanisms that erase a referrer as a single numbered post; the six-number monthly
  report in a reply.
- Follow-up candidates: a measurement setup checklist a business can hand to whoever built the
  site (Pillar 6), and a comparison of what the Business Profile performance report can and cannot
  see (Pillar 6 / 1).
