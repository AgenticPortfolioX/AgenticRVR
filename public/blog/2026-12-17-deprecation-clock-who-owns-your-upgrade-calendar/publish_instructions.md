# Publishing Instructions — Agentic

**Post:** The Retirement Date You Didn't Pick: Who Owns Your AI's Upgrade Calendar
**Slug:** `2026-12-17-deprecation-clock-who-owns-your-upgrade-calendar`
**Date:** 2026-12-17
**Pillar:** 4 — Sovereign Technology & Data Ownership
**Category (frontmatter):** Agentic Workflows
**Target URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-12-17-deprecation-clock-who-owns-your-upgrade-calendar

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
Path: `public/blog/2026-12-17-deprecation-clock-who-owns-your-upgrade-calendar/`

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
   `download_url`, it is CDN-cached) contains the slug, and its `schema` field is non-null.
3. **Live route** — Agentic is a basename `/AgenticRVR` SPA: navigate to the URL in a browser and
   read the rendered H1. Raw `curl` to `/blog/<slug>/` returns 404 for both correct and incorrect
   routes (spa-github-pages 404.html rewrite), so it cannot distinguish them. Fallback without a
   browser: grep the deployed `assets/index-*.js` bundle for the slug (pitfall #24).
4. **Schema on page** — `document.querySelectorAll('script[type="application/ld+json"]').length`
   should be 1, and the block should contain all four `@type` values plus 5 `Question` nodes.
5. **Table render** — `document.querySelectorAll('table').length` should be 2 (8-row 2026 calendar
   table, 6-row rented-vs-local table).
6. **Internal links** — the three in-body links resolve (each verified by navigating and reading
   the rendered H1, since the routes are client-side):
   - `/AgenticRVR/blog/2026-11-16-model-provenance-proving-what-ai-said`
   - `/AgenticRVR/blog/2026-11-02-owning-stack-after-hardware-refresh`
   - `/AgenticRVR/local-llm-device`
7. **FAQ parity** — 5 H3s in the body, 5 `Question` nodes in the schema, names identical.
   Confirmed locally before deploy (`parity_agentic_20261217.py`).

## 5. Notes for the site owner

- Every deprecation date in the post was read from the vendor's own page on 2026-12-17
  (developers.openai.com/api/docs/deprecations, platform.claude.com/docs/en/about-claude/model-deprecations,
  ai.google.dev/gemini-api/docs/deprecations, learn.microsoft.com Foundry model retirement schedule).
  Dates are vendor-published records and can move; the post never claims they are permanent.
- The GPT-5 shutdown (Dec 11, 2026) and the self-serve fine-tuning API shutdown (Dec 15, 2026) are
  six and two days old at publication — the hook is timely. If the post is republished much later,
  the lead sentence "Six days ago" should be updated to an absolute date.
- Open-weight lag figures are the two primary measures and they differ by method: Epoch AI's
  Capabilities Index (about four months, eight points, since January 2026) and Stanford's 2026 AI
  Index (3.3% as of March 2026). Both are attributed. Do not tighten either into a single number.
- The Apache 2.0 / Qwen3 licence line is scoped to the open-weight Qwen3 releases; the Llama family
  uses a community licence. Do not generalise to "all open-weight models are Apache 2.0."
- No byline line under the H1 by design — date and author live in frontmatter and schema, which
  avoids the setext-H2 rendering artifact.

## 6. Suggested distribution

- LinkedIn: lead with the date. "On December 11, 2026, OpenAI shut down GPT-5. The notice went out
  in June. Nobody in your automation approved it." Link in the first comment.
- X: the 2026 retirement calendar as a single numbered post; the four vendor questions in a reply.
- Follow-up candidates: a procurement clause list for AI contracts (Pillar 8), and a re-validation
  protocol for a model swap at a HIPAA-covered practice (Pillar 5).
