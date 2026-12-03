# Publishing Instructions — Agentic

**Post:** The Internal Sale: What Your Buyer Needs From Your Website
**Slug:** `2026-12-03-internal-sale-what-buyer-needs-from-your-website`
**Date:** 2026-12-03
**Pillar:** 1 — Professional Website Building
**Category (frontmatter):** Agentic Workflows
**Target URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-12-03-internal-sale-what-buyer-needs-from-your-website

---

## 1. Files in this package

| File | Purpose |
|---|---|
| `blog_final/final.md` | Article source. Frontmatter is load-bearing (title, description, category, author). |
| `blog_images/feature_image.png` | 1280x720 hero image. |
| `sdira_compliance_schema/sdira_compliance_schema.json` | Four-node JSON-LD graph (Article + FAQPage + LocalBusiness + Service). |
| `publish_instructions/publish_instructions.md` | This document. |

## 2. Deploy target

Repo: `AgenticPortfolioX/AgenticRVR`
Path: `public/blog/2026-12-03-internal-sale-what-buyer-needs-from-your-website/`

Four blobs plus a schema alias (5 total), per the standing Agentic convention:

1. `final.md`
2. `feature_image.png`
3. `schema.json` (renamed from `sdira_compliance_schema.json` — the site builder expects this name)
4. `sdira_compliance_schema.json` (alias copy, so the registry's recorded schema path resolves)
5. `publish_instructions.md`

## 3. Deploy procedure

Use the `github-blog-deployment` skill (GitHub App JWT, no-clone Git Data API). Do not hand-edit `sitemap.xml`, `feed.xml`, `llms.txt`, or `src/data/blog-posts.json` — the `Blog Auto-Sync` workflow regenerates the registry after the push.

## 4. Post-deploy verification

1. **Files present on GitHub** — Contents API GET on the target path returns all 5 files.
2. **Registry** — `src/data/blog-posts.json` decoded from the Contents API base64 payload (not `download_url`, it is CDN-cached) contains the slug, and its `schema` field is non-null.
3. **Live route** — navigate to the URL in a browser and read the rendered H1. `curl` returns 404 for both correct and incorrect SPA routes, so it cannot distinguish them.
4. **Schema on page** — `document.querySelectorAll('script[type="application/ld+json"]').length` should be 1, and the block should contain all four `@type` values plus 5 `Question` nodes.
5. **Table render** — `document.querySelectorAll('table').length` should be 1 (Agentic's renderer handles GFM tables; no raw pipe fallback).
6. **Internal links** — the three in-body links resolve:
   - `/AgenticRVR/blog/2026-08-17-landing-page-to-real-website`
   - `/AgenticRVR/blog/2026-10-08-one-page-cant-do-five-jobs-website-architecture`
   - `/AgenticRVR/digital-launchpad`
   Navigate each and confirm a real H1, not a GitHub Pages "Site not found" (which appears on `/blog/...` without the `/AgenticRVR` prefix).
7. **FAQ parity** — 5 H3s in the body, 5 `Question` nodes in the schema. Confirmed locally before deploy.

## 5. Notes for the site owner

- The post publishes Agentic's own price ($1,500 build / $100 per month managed hosting). That matches the live Digital Launchpad page as of 2026-12-03. If the price changes, update both.
- Statistics are attributed inline: BrightLocal (Consumer Search Behavior 2026, SMB Marketing Report 2025, Local Consumer Review Survey 2026) and Gartner buying-journey research.
- No byline line under the H1 by design — date and author live in frontmatter and schema, which avoids the setext-H2 rendering artifact.

## 6. Suggested distribution

- LinkedIn: angle the post around the champion, not the website. "Your buyer has to sell you internally. Your landing page gives her nothing to forward."
- X: the five-question table as a single numbered post, link in reply.
- No hashtag on the blog itself; LinkedIn crosspost follows its own 3–5 hashtag rule.
