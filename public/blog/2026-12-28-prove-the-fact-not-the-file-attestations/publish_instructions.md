# Publishing Instructions — Agentic

**Post:** Prove the Fact, Not the File: What a Certificate of Insurance Actually Attests
**Slug:** `2026-12-28-prove-the-fact-not-the-file-attestations`
**Date:** 2026-12-28
**Pillar:** 7 — Blockchain-Verified Business Processes
**Category (frontmatter):** Agentic Workflows
**Target URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-12-28-prove-the-fact-not-the-file-attestations

---

## 1. Files in this package

| File | Purpose |
|---|---|
| `blog_final/final.md` | Article source. Frontmatter is load-bearing (title, description, category, author). |
| `blog_images/feature_image.png` | 1280x720 hero image (`.webp` copy alongside at 37 KB; the PNG is the deployed file, matching Agentic precedent). |
| `sdira_compliance_schema/sdira_compliance_schema.json` | Four-node JSON-LD graph (Article + FAQPage + LocalBusiness + Service). |
| `publish_instructions/publish_instructions.md` | This document. |

## 2. Deploy target

Repo: `AgenticPortfolioX/AgenticRVR`
Path: `public/blog/2026-12-28-prove-the-fact-not-the-file-attestations/`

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
5. **Table render** — `document.querySelectorAll('table').length` should be 4: what the certificate
   page shows versus what it says, PDF versus signed claim, the selective-disclosure mapping, and
   the three trigger types.
6. **Internal links** — verified present in the deployed bundle before publish:
   - `/AgenticRVR/blog/2026-10-12-hash-dont-host-verifiable-records-architecture`
   - `/AgenticRVR/blog/2026-11-30-private-is-not-permissioned-ethical-wall-local-llm`
   - `/AgenticRVR/blog/2026-11-19-garbage-in-immutable-out-oracle-problem`
   - `/AgenticRVR/cre-backend-consulting` (CTA)
7. **External citations** — 7 outbound links, all primary sources, all HTTP 200 on 2026-12-28:
   - https://www.dfs.ny.gov/system/files/documents/2025/12/acord-25-2025-12-liability.pdf (ACORD 25, 2025/12)
   - https://www.w3.org/TR/vc-data-model-2.0/ (W3C Recommendation, 15 May 2025)
   - https://www.rfc-editor.org/rfc/rfc9901.html (RFC 9901, November 2025)
   - https://docs.chain.link/cre (CRE overview)
   - https://docs.chain.link/cre/capabilities/triggers (trigger types)
   - https://commission.europa.eu/topics/digital-economy-and-society/european-digital-identity_en (EU wallet, end of 2026)
   - https://csrc.nist.gov/pubs/sp/800/63/4/final (NIST SP 800-63-4, 31 July 2025)
8. **FAQ parity** — 5 H3s in the body, 5 `Question` nodes in the schema, names and answers verbatim
   identical. Confirmed locally 2026-12-28 with `faq_check_20261228.py` (PASS).

## 5. Notes for the site owner

- **Metrics:** prose-only word count 1,658 (raw 2,072; tables 338 words, frontmatter 76).
  Agentic ceiling 1,700. Tables: 4, all rows 4 or 5 fields, integrity checked with `awk -F'|'`.
- **Frontmatter:** 5 keys exactly; no byline line under the H1 (avoids the setext-H2 artifact).
- **Claims quoted from the form on 2026-12-28:** ACORD 25 (2025/12) header ("information only and
  confers no rights", "does not affirmatively or negatively amend, extend or alter the coverage",
  "does not constitute a contract"), the limits footnote ("may have been reduced by paid claims";
  "inclusive of amounts requested by the certificate holder"), the additional-insured note, and the
  cancellation line ("in accordance with the policy provisions"). Regulator-hosted copy: NY DFS.
  Texas TDI hosts the same revision if the NY link ever moves.
- **Date corrections applied during drafting:** RFC 9901 was published **November 2025**, not May
  2026 (rfc-editor header). The W3C VC Data Model 2.0 Recommendation date is 15 May 2025. NIST
  SP 800-63-4 final is 31 July 2025. EU: member states make wallets available "by the end of 2026"
  per the Commission page. Do not tighten any of these into absolutes without re-reading the source.
- **No invented statistics.** No "% of certificates are forged" figure is used — the circulating
  numbers come from vendors selling detection software with no published methodology. The opening
  folder of thirty certificates is an illustrative scene, not a client's count.
- **The "this week" line** in "The Direction of Travel" refers to the end-of-2026 EU wallet deadline
  and was true on the publication date. If the post is republished later, change it.
- **michigan.gov (LARA license lookup)** returned 403 to a scripted request and is therefore
  referenced in prose without a link. Do not add a link without checking it in a browser.

## 6. Suggested distribution

- LinkedIn: lead with the header. "The certificate of insurance in your vendor folder says, in
  capital letters across the top, that it confers no rights and does not amend any policy. You have
  been treating it as proof for thirty years." Link in the first comment.
- X: the three roles — issuer, holder, verifier — as a single numbered post; the trigger table in
  a reply.
- Follow-up candidates: what a signed claim looks like as a JSON object a contractor could ask a
  broker for (Pillar 7), and the license-verification version of the same argument for healthcare
  credentialing (Pillar 5).
