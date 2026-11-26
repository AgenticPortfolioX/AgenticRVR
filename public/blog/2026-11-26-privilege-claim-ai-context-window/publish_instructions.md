# Publishing Instructions — 2026-11-26

**Post:** Tools, Not Persons: What a Privilege Claim Needs When the Assistant Isn't a Person
**Brand:** Agentic (Agentic Portfolio X) · **Pillar:** 5 — AI Privacy & Compliance Education
**Slug:** `2026-11-26-privilege-claim-ai-context-window`
**Target live URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-11-26-privilege-claim-ai-context-window

---

## 1. Files

| File | Source | Destination on GitHub |
|---|---|---|
| `final.md` | `blog_final/final.md` | `public/blog/2026-11-26-privilege-claim-ai-context-window/final.md` |
| `feature_image.png` | `blog_images/feature_image.png` (1280×720) | `.../feature_image.png` |
| `schema.json` | `sdira_compliance_schema/sdira_compliance_schema.json` | `.../schema.json` |
| `sdira_compliance_schema.json` | same file (alias copy) | `.../sdira_compliance_schema.json` |
| `publish_instructions.md` | this file | `.../publish_instructions.md` |

**Schema filename rule:** deploy the JSON-LD as `schema.json` (the site builder's expected name) **and** publish an identical alias at `sdira_compliance_schema.json` so the registry's recorded path resolves. Five blobs in the tree payload — the Agentic precedent.

## 2. Deployment Method

Use the `github-blog-deployment` skill, **Mode B** (cron): write the deploy script to a unique path (`/home/umbrel/.hermes/cache/deploy_agentic_20261126/deploy.py`) and run it as:

```bash
PATH=/home/umbrel/.venvs/deploy/bin:$PATH python3 /home/umbrel/.hermes/cache/deploy_agentic_20261126/deploy.py
```

Repo: `AgenticPortfolioX/AgenticRVR`, branch `main`, no-clone Git Data API (blob for the PNG → tree → commit → ref update). Do not hand-edit `src/data/blog-posts.json`; the `Blog Auto-Sync` action runs `sync-blog.ts` on push.

## 3. Frontmatter (already in final.md — do not modify)

```
title: "Tools, Not Persons: What a Privilege Claim Needs When the Assistant Isn't a Person"
date: "2026-11-26"
description: "Two federal judges ruled on the same question on the same day and reached opposite answers. Here is what actually decides whether AI-generated material is privileged, the six artifacts that make a claim provable, and the retention clock nobody sets."
category: "Agentic Workflows"
author: "Agentic"
```

`category` is the **brand** value (`Agentic Workflows`), not the pillar name. Do not change it to "AI Privacy & Compliance Education" — that breaks site category filtering.

No byline line below the H1 (2026-11-12 convention), so neither the setext-H2 problem nor the literal-asterisk artifact applies.

## 4. Post-Deploy Verification Checklist

- [ ] Contents API returns **5 files** under `public/blog/2026-11-26-privilege-claim-ai-context-window/`
- [ ] `src/data/blog-posts.json` at head contains the slug — decode the Contents API base64 payload (`download_url` is CDN-cached); the registry key is `id`, not `slug`
- [ ] Registry entry's `schema` path resolves 200 (both `/schema.json` and `/sdira_compliance_schema.json`)
- [ ] Pages deploy run for the head commit = `conclusion: success`
- [ ] Live page renders H1, the three tables, and 5 FAQ H3s; `document.querySelectorAll('script[type="application/ld+json"]').length === 1`
- [ ] Control fetches in the same call: prior slug `2026-11-23-agent-password-no-job-description` returns 200; a bogus slug returns 404
- [ ] `diff -q` the served `final.md` against the local archive (byte-identical proves Pages is serving this post)

## 5. Internal Links Used (all must exist in the repo)

- `/blog/2026-10-19-baa-is-not-a-vault-ai-privacy`
- `/blog/2026-11-16-model-provenance-proving-what-ai-said`
- `/blog/2026-09-17-local-llm-device-anatomy`
- `/blog/2026-11-19-garbage-in-immutable-out-oracle-problem`

All four map to archived slugs present in `blogged/`.

## 6. Expected Renderer Behavior (not defects)

- GFM tables may render as raw pipe text depending on the renderer. Do **not** strip the three tables; the case-comparison table, the vendor-terms table, and the workfile table are the post's extractable artifacts and load-bearing for answer-engine capture.
- Plain ASCII punctuation and em dashes only; no HTML entities introduced.
- The Agentic SPA emits exactly one `ld+json` block on rendered post pages. A zero is a real signal.

## 7. Legal / Editorial Accuracy Notes (do not "improve" these)

- *Warner v. Gilbarco* is a **work-product** holding, for a **self-represented** plaintiff. The post says so explicitly. Do not tighten it into a privilege holding.
- *Heppner* is **one district court**, fact-specific. The post does not claim a national rule. Preserve that framing.
- *Warner* and *Heppner* both ruled on **February 10, 2026**; the *Heppner* written opinion is **February 17, 2026**. Both dates appear in the table on purpose.
- Michigan retention: 7 years (MCL 333.16213(2)(a)), 15 years for the 2023 PA 62 category. HIPAA documentation: 6 years (45 CFR 164.316(b)(2)(i)). These are different clocks governing different things; do not merge the sentences.

## 8. Post-Publish Actions

- Update `strategy/content_calendar/2026-11-26-privilege-claim-ai-context-window.md` → `status: "published"`.
- Keep the 4 flat files in `blogged/2026-11-26-privilege-claim-ai-context-window/`.
- Next scheduled slot: **2026-11-30, Pillar 1 — Professional Website Building** (the three-year-old site audit). Pillar 2 is next-due after that at 35 days idle.
- Flag for the next Pillar 5 run (mid-December): the open territory is **client consent language** — what an AI clause in an engagement letter has to say to be "informed" under ABA 512, and what happens when a client refuses. This post establishes consent is required but does not draft the clause.

## 9. Distribution Notes

- **LinkedIn (firm owners, practice managers, compliance officers):** lead with the split — "Two federal judges answered the same question on February 10. One of them sits in Detroit." The case-comparison table is the shareable artifact.
- **X (AI / Chainlink community):** lead with "tools, not persons," quoting Magistrate Judge Patti, then the *Heppner* privacy-policy fact — a vendor's terms, not the model, killed the privilege claim.
- **Law firms:** the six-artifact workfile table is the piece they will save. Lead with it, not with doctrine.
- **Healthcare practices:** lead with the two clocks — six years for HIPAA documentation, seven for Michigan patient records, fifteen for the 2023 PA 62 category.
- **Do not** lead with "AI governance," "guardrails," or "responsible AI." Lead with the Tuesday-night paralegal and the eighteen-month gap.
- Secondary hook: "A claim with no workfile is an assertion with a docket number."
