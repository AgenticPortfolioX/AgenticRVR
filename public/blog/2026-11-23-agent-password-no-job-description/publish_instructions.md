# Publishing Instructions — 2026-11-23

**Post:** The Agent Has Your Password and No Job Description
**Brand:** Agentic (Agentic Portfolio X) · **Pillar:** 10 — Future of Work & AI Agents
**Slug:** `2026-11-23-agent-password-no-job-description`
**Target live URL:** https://agenticportfoliox.github.io/AgenticRVR/blog/2026-11-23-agent-password-no-job-description

---

## 1. Files

| File | Source | Destination on GitHub |
|---|---|---|
| `final.md` | `blog_final/final.md` | `public/blog/2026-11-23-agent-password-no-job-description/final.md` |
| `feature_image.png` | `blog_images/feature_image.png` (1280×720) | `.../feature_image.png` |
| `schema.json` | `sdira_compliance_schema/sdira_compliance_schema.json` | `.../schema.json` |
| `sdira_compliance_schema.json` | same file (alias copy) | `.../sdira_compliance_schema.json` |
| `publish_instructions.md` | this file | `.../publish_instructions.md` |

**Schema filename rule:** deploy the JSON-LD as `schema.json` (the site builder's expected name) **and** publish an identical alias at `sdira_compliance_schema.json` so the registry's recorded path resolves. Five blobs in the tree payload — this is the Agentic precedent, verified 2026-10-05.

## 2. Deployment Method

Use the `github-blog-deployment` skill, **Mode B** (cron): write the deploy script to a unique path (`/home/umbrel/.hermes/cache/deploy_agentic_20261123/deploy.py`) and run it as:

```bash
PATH=/home/umbrel/.venvs/deploy/bin:$PATH python3 /home/umbrel/.hermes/cache/deploy_agentic_20261123/deploy.py
```

Repo: `AgenticPortfolioX/AgenticRVR`, branch `main`, no-clone Git Data API (blob for the PNG → tree → commit → ref update). Do not hand-edit `src/data/blog-posts.json`; the `Blog Auto-Sync` action runs `sync-blog.ts` on push.

## 3. Frontmatter (already in final.md — do not modify)

```
title: "The Agent Has Your Password and No Job Description"
date: "2026-11-23"
description: "A new hire gets four things a typical AI agent never gets: a written scope, a spending ceiling, a countersignature, and a way to be fired. ..."
category: "Agentic Workflows"
author: "Agentic"
```

`category` is the **brand** value (`Agentic Workflows`), not the pillar name. Do not change it to "Future of Work & AI Agents" — that breaks site category filtering.

No byline line below the H1 (2026-11-12 convention), so neither the setext-H2 problem nor the literal-asterisk artifact applies.

## 4. Post-Deploy Verification Checklist

- [ ] Contents API returns **5 files** under `public/blog/2026-11-23-agent-password-no-job-description/`
- [ ] `src/data/blog-posts.json` at head contains the slug — decode the Contents API base64 payload (`download_url` is CDN-cached); the registry key is `id`, not `slug`
- [ ] Registry entry's `schema` path resolves 200 (both `/schema.json` and `/sdira_compliance_schema.json`)
- [ ] Pages deploy run for the head commit = `conclusion: success` (a `cancelled` sibling run or a failed `Blog Auto-Sync` losing the registry race is benign — judge by the head commit's Pages run)
- [ ] Live page renders H1, both data tables (or raw pipes — see §6), and 5 FAQ H3s; `document.querySelectorAll('script[type="application/ld+json"]').length === 1`
- [ ] Control fetches in the same call: prior slug `2026-11-19-garbage-in-immutable-out-oracle-problem` returns 200; a bogus slug returns 404
- [ ] `diff -q` the served `final.md` against the local archive (byte-identical proves Pages is serving this post, not a cached predecessor)

## 5. Internal Links Used (all must exist in the repo)

- `/blog/2026-11-12-intake-path-audit-quote-requests`
- `/blog/2026-09-17-local-llm-device-anatomy`
- `/blog/2026-10-19-baa-is-not-a-vault-ai-privacy`
- `/blog/2026-11-19-garbage-in-immutable-out-oracle-problem`

## 6. Expected Renderer Behavior (not defects)

- GFM tables may render as raw pipe text depending on the renderer. Do **not** strip either table from `final.md`; the four-controls table and the five-dials table carry the post's core method and are load-bearing for answer-engine extraction. Check a known-good prior slug before blaming this deploy.
- Plain ASCII punctuation and em dashes only; no HTML entities were introduced.
- The Agentic SPA emits exactly one `ld+json` block on rendered post pages as of 2026-10-05. A zero is now a real signal.

## 7. Post-Publish Actions

- Update `strategy/content_calendar/2026-11-23-agent-password-no-job-description.md` → `status: "published"`.
- Keep the 4 flat files in `blogged/2026-11-23-agent-password-no-job-description/`.
- Next scheduled slot: **2026-11-26, Pillar 5 — AI Privacy & Compliance Education** (client files in an agent's context window: what a privilege claim needs when the assistant is not a person). Pillar 5 is the longest-idle pillar after this post (35 days as of today).
- Flag for the next Pillar 10 run: this post took the "job title that did not exist in 2024" frame and applied it to agent authority. A future Pillar 10 post should not re-run agent permissions; the open territory is *agent-to-agent handoffs* — what happens when two businesses' agents negotiate with each other.

## 8. Distribution Notes

- **LinkedIn (owners, operations leads, practice managers):** lead with the four-controls table. "Your new hire got a title, a spending limit, a countersignature, and a way to be fired. Your agent got an API key" is the hook; the table is the shareable artifact.
- **X (AI / Chainlink community):** lead with the Gartner October 2026 finding — more than 50% of AI initiatives halting by 2028 on unresolved agentic identity — plus the OWASP move of Excessive Agency from #6 to #3. Both are quotable and verifiable.
- **Law firms and healthcare practices:** lead with *Moffatt v. Air Canada* and the "remarkable submission" line, then the privilege/HIPAA enforceability argument for on-premises. Legal-adjacent audiences engage with the case first, the hardware second.
- **Do not** lead with "AI governance" or "guardrails." Both read as enterprise vendor language to a 20-person business. Lead with the Thursday quote nobody can attribute.
- Secondary hook: "a freeze that lives in a chat message is not a control" — the Replit incident is the most concrete, least abstract proof in the post.
