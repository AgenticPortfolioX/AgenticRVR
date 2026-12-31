# Publishing Instructions — Agentic

**Post:** Ninety-Seven Percent Approved: Measuring the Human Review Step Nobody Audits
**Slug:** `2026-12-31-ninety-seven-percent-approved-human-review`
**Date:** 2026-12-31
**Pillar:** 10 — Future of Work & AI Agents
**Category (frontmatter):** Agentic Workflows
**Target URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-12-31-ninety-seven-percent-approved-human-review

---

## 1. Files in this package

| File | Purpose |
|---|---|
| `blog_final/final.md` | Article source. Frontmatter is load-bearing (title, description, category, author). |
| `blog_images/feature_image.png` | 1280x720 hero image (`.webp` copy alongside; the PNG is the deployed file, matching Agentic precedent). |
| `sdira_compliance_schema/sdira_compliance_schema.json` | Four-node JSON-LD graph (Article + FAQPage + LocalBusiness + Service). |
| `publish_instructions/publish_instructions.md` | This document. |

## 2. Deploy target

Repo: `AgenticPortfolioX/AgenticRVR`
Path: `public/blog/2026-12-31-ninety-seven-percent-approved-human-review/`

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
5. **Table render** — `document.querySelectorAll('table').length` should be 4: what was measured,
   what the 437 typed refusals did, clause versus test, and the four numbers to keep.
6. **Internal links** — verified present before publish:
   - `/AgenticRVR/blog/2026-11-23-agent-password-no-job-description`
   - `/AgenticRVR/blog/2026-11-16-model-provenance-proving-what-ai-said`
   - `/AgenticRVR/local-llm-device` (CTA)
7. **External citations** — 6 outbound links, all primary sources, all HTTP 200 on 2026-12-31:
   - https://www.anthropic.com/research/claude-code-auto-mode (Anthropic, 25 March 2026; "users accept 93% of them anyway")
   - https://arxiv.org/abs/2612.36092 (Chen, Zhu & Zheng, 22 December 2026)
   - https://leg.colorado.gov/bills/sb26-189 (signed 14 May 2026; applies to decisions on or after 1 Jan 2027)
   - https://doi.org/10.1016/j.bushor.2026.11.003 (Business Horizons, November 2026)
   - https://artificialintelligenceact.eu/article/14/ (Article 14, official text)
   - https://www.courtlistener.com/opinion/11311593/frankie-johnson-v-jefferson-s-dunn/ (sanctions order, 23 July 2025)
8. **FAQ parity** — 5 H3s in the body, 5 `Question` nodes in the schema, names and answers verbatim
   identical. Confirmed locally 2026-12-31 with `faq_check_20261231.py` (PASS).

## 5. Notes for the site owner

- **Metrics:** prose-only word count 1,685 (raw 2,098; tables 349 words, frontmatter 64).
  Agentic ceiling 1,700. Tables: 4, integrity checked with `awk -F'|'` (one 3-column table, three
  2-column tables).
- **Frontmatter:** 5 keys exactly; no byline line under the H1 (avoids the setext-H2 artifact).
- **Numbers and where they come from, so nothing gets tightened later:**
  - 93% — Anthropic's own engineering post, quoted verbatim ("in practice users accept 93% of them
    anyway").
  - 97% — the vendor figure quoted in arXiv:2612.36092, citing Phillippi 2026. Attributed to the
    preprint, not to a page we could open directly.
  - 96.5% of 12,693 inferred file-edit requests with no refusal marker; median wait 10.4 seconds —
    the preprint's own measurement, §5.1.
  - 13.6% human catch rate vs 89% classifier; 17% falling to ~5% after fifty prompts; 1,053 paid
    testers — the vendor tester study as quoted in the preprint and reported in trade coverage.
    The post states the caveats (vendor-run, testers aware, no command executed) on purpose; do
    not trim that paragraph.
  - 3.5% refusal rate; 29% of refusals typed; 437 texts; 64% / 88% / 69% / 5% / 86% — preprint.
  - Colorado: signed 14 May 2026; applies to consequential decisions made on or after 1 January
    2027; § 6-1-1701(15) quoted; § 6-1-1708(3)(a) carve-out for HIPAA covered entities except
    employment decisions.
  - EU: Article 14 applicability is 2 December 2027 (Annex III) and 2 August 2028 (Annex I) after
    the Digital Omnibus, Regulation (EU) 2026/1744. Several older summaries still print 2 August
    2026 — do not "correct" the post back to it.
  - *Johnson v. Dunn*, 792 F. Supp. 3d 1241 (N.D. Ala. 23 July 2025): public reprimand,
    disqualification, bar referral. Quotes are from the sanctions order (CourtListener).
- **The "which is tomorrow" line** in "The Definition Is Already Written" is true on the
  publication date (Colorado's applicability date is 1 January 2027). If the post is republished
  later, change it to the date.
- **The opening dental practice is a composite illustration**, not a client engagement. Do not
  attribute it to a named practice.
- **No claim is made about Michigan law on automated decision systems** — deliberately. The post
  says the business is not in Colorado and that vendors are the ones building to the definition.
  Do not add a Michigan-legislation claim without a source.
- **Article 22 of the GDPR** is described in one clause without a citation; the CJEU *SCHUFA*
  (C-634/21) material was researched but left out to keep the citation count at six. If a legal
  reviewer asks, that is the case behind the sentence.
- **If the post is edited later:** the FAQ answers in the schema are byte-identical to the body
  answers. Re-run the parity check after any FAQ edit.

## 6. Suggested distribution

- LinkedIn: lead with the number. "People approve 97% of the prompts an AI agent asks them. In a
  vendor test, human review caught 13.6% of the dangerous ones. Colorado wrote a definition of
  meaningful human review that takes effect January 1. Nobody is measuring the version most
  businesses run." Link in the first comment.
- X: the four numbers — 93/97% approved, 96.5% no refusal, 10.4 seconds, 13.6% caught — as a
  single numbered post; the seeded-error audit as a reply.
- Follow-up candidates: the HIPAA covered-entity carve-out examined properly (Pillar 5), and the
  reviewer job description as a one-page template (Pillar 10).
