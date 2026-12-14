# Publishing Instructions — Agentic

**Post:** The Undo Button: Correcting a Record You Cannot Edit
**Slug:** `2026-12-14-undo-button-correcting-record-you-cannot-edit`
**Date:** 2026-12-14
**Pillar:** 3 — CRE / Chainlink Verified Automation
**Category (frontmatter):** Agentic Workflows
**Target URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-12-14-undo-button-correcting-record-you-cannot-edit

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
Path: `public/blog/2026-12-14-undo-button-correcting-record-you-cannot-edit/`

Five blobs, per the standing Agentic convention:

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
3. **Live route** — navigate to the URL in a browser and read the rendered H1. `curl` returns 404 for both correct and incorrect SPA routes, so it cannot distinguish them. Fallback without a browser: grep the deployed `assets/index-*.js` bundle for the slug (pitfall #24).
4. **Schema on page** — `document.querySelectorAll('script[type="application/ld+json"]').length` should be 1, and the block should contain all four `@type` values plus 5 `Question` nodes.
5. **Table render** — `document.querySelectorAll('table').length` should be 2 (four-pattern correction table and the nine-row field list).
6. **Internal links** — the three in-body links resolve (each verified by navigating and reading the rendered H1, since the routes are client-side):
   - `/AgenticRVR/blog/2026-10-12-hash-dont-host-verifiable-records-architecture`
   - `/AgenticRVR/blog/2026-11-19-garbage-in-immutable-out-oracle-problem`
   - `/AgenticRVR/cre-backend-consulting`
7. **FAQ parity** — 5 H3s in the body, 5 `Question` nodes in the schema, names identical. Confirmed locally before deploy.

## 5. Notes for the site owner

- The EDPB material is EU guidance (Guidelines 02/2025 v2.0, adopted 7 July 2026) and the post says so explicitly — it is framed as design pressure on retention architecture, not as a duty binding a Michigan practice. Do not tighten that framing into a compliance claim without counsel review.
- CRE mechanics are sourced to docs.chain.link/cre (retrieved 2026-12-14): trigger-and-callback model, Cron/HTTP/EVM Log triggers, HTTP and Confidential HTTP capabilities, consensus across a DON, stateless per-execution callbacks, and `cre workflow simulate` for local drills.
- Panko figure is the "core 5" serious-error audit subset: 91% of 55 operational spreadsheets, cell error rates 1–5%, ~60% error detection in inspection experiments.
- No byline line under the H1 by design — date and author live in frontmatter and schema, which avoids the setext-H2 rendering artifact.

## 6. Suggested distribution

- LinkedIn: lead with the operator's objection, not the technology. "Every operator asks one question in the first design meeting: what if we get it wrong? The answer is not a delete button."
- X: the four-pattern table as a single numbered post, link in reply.
- Follow-up candidates: a companion piece on correction authority design (who signs) for Pillar 8, and a retention-schedule walkthrough for healthcare practices.
