# Publishing Instructions — 2026-11-30
**Title:** Private Is Not Permissioned: The Ethical Wall Your Local LLM Doesn't Know About
**Brand:** Agentic (Innovator) · **Pillar:** 2 — Private AI / Local LLM Devices
**Slug:** `2026-11-30-private-is-not-permissioned-ethical-wall-local-llm`
**Live URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-11-30-private-is-not-permissioned-ethical-wall-local-llm

---

## Files in this folder

| File | Purpose |
|---|---|
| `final.md` | Post body with 5-key YAML frontmatter |
| `feature_image.png` | 1280x720 hero image |
| `sdira_compliance_schema.json` | JSON-LD `@graph`: Article + FAQPage + LocalBusiness + Service |
| `publish_instructions.md` | This file |

---

## Deployment (automated — GitHub App, no clone)

Target repo: `AgenticPortfolioX/AgenticRVR`
Target path: `public/blog/2026-11-30-private-is-not-permissioned-ethical-wall-local-llm/`

Five blobs in one tree commit:

1. `final.md` — as-is
2. `feature_image.png` — blob API (binary, base64)
3. `schema.json` — copy of `sdira_compliance_schema.json` (site builder reads this name)
4. `sdira_compliance_schema.json` — alias copy so the registry's recorded schema path resolves instead of 404ing
5. `publish_instructions.md` — as-is

The `Blog Auto-Sync` workflow regenerates `src/data/blog-posts.json` automatically. **Do not hand-edit the registry, sitemap, or feed.**

---

## Frontmatter (load-bearing — do not alter)

```yaml
title: "Private Is Not Permissioned: The Ethical Wall Your Local LLM Doesn't Know About"
date: "2026-11-30"
description: "A local LLM keeps client data in your building, but it has no idea who is screened from which matter. Here is how a retrieval index becomes a second copy of your files with the permissions stripped out, and the four tests to run before you index anything."
category: "Agentic Workflows"
author: "Agentic"
```

`category` is the brand ("Agentic Workflows"), not the pillar. Changing it breaks the site's category filter.

---

## Post specification

- Prose-only word count: 1,699 (Agentic ceiling 1,700)
- H2 sections: 11
- Tables: 1
- FAQ: 5 questions — matches FAQPage `mainEntity` count exactly (verified programmatically)
- Internal links: 3 older posts + 1 service CTA, all `/AgenticRVR/` prefixed
- Key phrases present: Private AI that stays on-premises, Local LLM, Chainlink Runtime Environment, Verifiable workflows, HIPAA-ready AI, Sovereign technology

---

## Internal links

| Target | Anchor | Verified |
|---|---|---|
| `/AgenticRVR/blog/2026-09-17-local-llm-device-anatomy` | "this one" | 200-equivalent, renders correct H1 |
| `/AgenticRVR/blog/2026-10-19-baa-is-not-a-vault-ai-privacy` | "It is a contract, not a control" | verified |
| `/AgenticRVR/blog/2026-10-22-demo-is-not-a-test-local-llm-sizing` | "Sizing the hardware" | verified |
| `/AgenticRVR/local-llm-device` | "the Local LLM device page" | verified, service page |

⚠️ **Agentic link convention:** the SPA mounts at basename `/AgenticRVR`, so internal links must carry that prefix. Root-absolute `/blog/<slug>` links resolve to a real GitHub Pages "Site not found" 404. Several older Agentic posts contain this defect; this post does not. Do not "normalize" these links to `/blog/...`.

---

## Post-deploy verification

Because the Agentic site is a client-side app, a raw `curl` to the post route returns 404 even when the post is live. Verify with:

1. **Contents API** — all five files present under `public/blog/<slug>/`.
2. **Registry** — `src/data/blog-posts.json` at head contains the slug (field is `id`, not `slug`); check the base64 payload, not `download_url` (CDN-cached).
3. **Actions** — the Pages run for the head commit shows `conclusion: success`.
4. **Rendered page** — browser to the live URL, expect: H1 present, 1 `<table>`, 1 `script[type="application/ld+json"]`, 11 H2s, 5 FAQ H3s.
5. **Controls** — a known-good prior slug renders, a bogus slug 404s.

---

## Editorial notes

- Every legal citation is verified against primary text or a bar-association publication on 2026-11-30: MRPC 1.6(d), 1.10(b) and the comment to 1.6 (Michigan); 45 CFR 164.312(a)(1), 164.312(a)(2)(i), 164.312(b), 164.502(b) (eCFR, current through 2026-11-19); NYSBA AI Ethics Guidelines dated 2026-10-23; Harvey engineering post dated 2026-11-13; CVE-2025-32711 / arXiv:2509.10540.
- The post does not assert that screening cures every conflict — MRPC 1.10(a) imputation still governs current-firm conflicts. Keep that distinction if editing.
- Closing paragraph carries a not-legal-advice line. Do not remove it.
