---
title: "The Retirement Date You Didn't Pick: Who Owns Your AI's Upgrade Calendar"
date: "2026-12-17"
description: "OpenAI shut down GPT-5 and five sibling models on December 11, 2026. The date, the notice, and the replacement were decided somewhere else. That is the ownership question behind every rented model."
category: "Agentic Workflows"
author: "Agentic"
---
# The Retirement Date You Didn't Pick: Who Owns Your AI's Upgrade Calendar

Six days ago, on December 11, 2026, OpenAI shut down GPT-5 — along with GPT-5 mini, GPT-5 nano, GPT-5 Pro, o3, and o3 Pro. The notice went out on June 11. The recommended replacement is a different model with a different name. Nothing in your automation approved any of it.

GPT-5 was OpenAI's flagship model in August 2025. It was retired sixteen months later, on a calendar you had no vote on.

That calendar is the subject of this post — the least-discussed half of sovereign technology.

## Every Rented Model Has a Shutdown Date

OpenAI publishes its notice periods. Generally available models get at least six months. Specialized variants and image models get at least three. Preview models can be retired with "much shorter notice, such as 2 weeks."

Anthropic promises at least 60 days for publicly released models, and its lifecycle table attaches a retirement date to every one of them. Claude Sonnet 4.5 was deprecated September 30, 2026 and retired November 30, 2026 — 61 days. Claude Opus 4.5 was deprecated November 23, 2026 and retires January 22, 2027.

Google publishes "earliest possible" shutdown dates for Gemini models, and both Gemini 2.5 Pro and Gemini 2.5 Flash came off the board on December 1, 2026.

The pattern holds across all three: the model has a date, the vendor announces it, and the replacement was chosen before you were consulted.

## The 2026 Calendar, in One Table

| Shutdown date | What retired | Notice given |
|---|---|---|
| Aug 26, 2026 | Assistants API | Aug 26, 2025 (12 months) |
| Sep 24, 2026 | Sora 2 and the entire Videos API — no one-to-one replacement | Mar 24, 2026 |
| Oct 23, 2026 | gpt-4, gpt-4-turbo, gpt-3.5-turbo, gpt-4o-2024-05-13, o1, o1-pro, o3-mini, o4-mini, gpt-image-1 | Apr 22, 2026 |
| Nov 30, 2026 | claude-sonnet-4-5-20250929 | Sep 30, 2026 (61 days) |
| Dec 1, 2026 | gemini-2.5-pro and gemini-2.5-flash, now routed to gemini-3.8-flash and gemini-3.5-flash-lite | listed on the deprecations page |
| Dec 11, 2026 | GPT-5, GPT-5 mini, GPT-5 nano, GPT-5 Pro, o3, o3 Pro | Jun 11, 2026 |
| Dec 15, 2026 | OpenAI's self-serve fine-tuning API and dashboard | May 7, 2026 |
| Dec 15, 2026 | gemini-4-argon — requests now route to gemini-4-carbon at Carbon rates | model released Oct 13, 2026 |

Eight dates inside a single calendar year. Four of them inside the last thirty days.

## It Is Not Just the Model

The model is the visible retirement. Look at the rest of OpenAI's own list: the Evals API and dashboard, reusable prompt objects under `/v1/prompts`, Agent Builder, the self-serve fine-tuning API, and the `/v1/audio/translations` endpoint all went onto the past-deprecations page this year.

Anthropic changed the API contract without retiring a model at all. In API version 2026-10-21, the `temperature`, `top_p`, and `top_k` parameters were removed; calls that send them return a 400 error. Your code was written against them. Now the model rejects them.

The thing you built is not one API call. It is a chain of calls, prompts, evals, fine-tunes, and parameters — and every link in the chain has its own retirement entry.

## Auto-Routing Is the Quiet Version

Some retirements end in an error. Others end in a substitution.

Anthropic's documentation is explicit: once a model is retired, requests to it return a 404 `not_found_error`. Google did something quieter with gemini-4-argon. The model was released October 13, 2026, and effective December 15, 2026, API requests from existing projects route automatically to gemini-4-carbon at Gemini 4 Carbon rates. Gemini 2.5 Pro followed the same pattern on December 1, 2026, routing to gemini-3.8-flash at Flash rates.

Microsoft stretches the fuse but keeps the mechanism. Azure gpt-4o deployments at version 2024-05-13 automatically upgrade to gpt-5.1 (2025-11-13) at retirement on January 14, 2027 — for Global Standard and Data Zone Standard deployments, while provisioned deployments are not auto-upgraded.

Nothing threw an error. The model ID in your code is unchanged. The model behind it is not. Every test you ran against the old behavior is now a test of something nobody asked you to accept.

## The Lease on Your Fine-Tune Is Short

Of everything a practice builds on a rented platform, the fine-tune is the piece that feels most like an asset. It is also the piece with the shortest lease.

OpenAI's deprecations page states that fine-tuned versions of a retired model follow the same shutdown schedule as their base model. You get to keep using the fine-tune until its parent dies. And the self-serve fine-tuning API — the tool that made it — shut down on December 15, 2026, with job history gone and the remaining endpoints returning HTTP 410.

So the logic runs one way: whatever you tuned on a rented model inherits, unchanged, the retirement date of a model you do not own.

## What Cannot Be Reproduced Cannot Be Audited

Anthropic's page names the downside plainly: "Researchers lose access to models for ongoing and comparative studies."

That sentence matters more to a law firm or a clinic than to a research lab. If an AI system produced a summary, a triage note, or a decision in the spring of 2026, and the model that produced it was retired in November, nobody can rerun the analysis with the same inputs to show why it read the way it did. The record survives. The machine that made it does not.

A transcript proves what the model said. Verifiable workflows go further, but only if the output can be run again. This is the other half of provenance: [proving what the AI said six months later](/AgenticRVR/blog/2026-11-16-model-provenance-proving-what-ai-said) takes more than a stored transcript; it takes a model that still exists.

## The Calendar You Own

A local LLM device reverses the dependency. The weights are files. They sit on hardware in your building, published under a license that permits you to run them — Apache 2.0 for the open-weight Qwen3 releases, a community license for the Llama family. No vendor can retire them, because no vendor is serving them. That is private AI that stays on-premises in its most practical form: the model, the data, and the upgrade date all under your roof.

The upgrade becomes a decision rather than a notification. You can run the model you validated last year for as long as you like. You can run the candidate beside it and compare them on your own documents for as long as the comparison takes. You can re-validate the workflow before the change instead of inside a 60-day notice window.

| Event | Rented API | Local LLM device |
|---|---|---|
| Model version change | Vendor schedule | Your schedule |
| Model retirement | Shutdown date; requests fail or get rerouted | No shutdown date |
| Endpoint or feature change | Follows vendor roadmap | Whatever you installed |
| Re-validation window | The notice period (weeks to months; two weeks for previews) | As long as you need |
| Fine-tunes | Expire with the base model | Files on your disk |
| Cost of a forced migration | Unbudgeted engineering time | A planned upgrade |

None of this makes the vendor a villain. Retiring models is how a lab frees capacity for new ones, and both OpenAI and Anthropic publish their schedules clearly. The point is narrower: on a rented model someone else holds the calendar — and the calendar is the part of the stack that gets applied to you without a signature. The hardware side is the one cycle you already control; [we costed that refresh cycle in November](/AgenticRVR/blog/2026-11-02-owning-stack-after-hardware-refresh).

## The Honest Counterweight

Open-weight models are not the frontier. Epoch AI's Capabilities Index puts the best open-weight models about four months behind the best closed models since January 2026, an average gap of eight index points. Stanford's 2026 AI Index measures the gap at 3.3% as of March 2026. The gap is real, and it has widened slightly.

For most of the work a professional practice wants done — a HIPAA-ready AI summarizing an intake, a letter drafted from your own templates, questions answered across your own documents, a form flagged for a person to check — a few months behind the frontier is irrelevant. That was frontier-grade a year ago. It can sit on your disk permanently.

If a specific task genuinely requires the frontier, rent it for that task. Buy the model you can hold for everything else.

## Four Questions to Ask Your Vendor

1. What is the shutdown date of the exact model ID our code calls — not the alias, the snapshot?
2. When a model auto-routes to its replacement, what rate are we billed, and who accepts the behavior change?
3. What re-validation does our policy require, and does it fit inside the notice period we get?
4. What does continued access after shutdown cost?

OpenAI's page answers the fourth one: in some cases you can provision dedicated capacity for continued access after a shutdown date, by contacting sales. That is sovereignty with an invoice.

## Frequently Asked Questions

### Do AI vendors give notice before retiring a model?
Yes, but the window is theirs to set. OpenAI gives at least six months for generally available models, at least three months for specialized and image variants, and as little as two weeks for preview models. Anthropic promises at least 60 days for publicly released models. Google publishes earliest-possible shutdown dates.

### What happens when a model is retired?
Requests fail. Anthropic returns a 404 `not_found_error`. Google has routed some retired models' requests automatically to a replacement at the replacement's rates, and Azure automatically upgrades some deployments at retirement. Either way, the model answering after the date is not the one you tested.

### What happens to a fine-tuned model when its base model is retired?
OpenAI's deprecations page says fine-tuned versions follow the same shutdown schedule as their underlying base model, and the self-serve fine-tuning API and dashboard shut down December 15, 2026. A fine-tune on a retired model is a file pointing at a model that no longer answers.

### How far behind are open-weight models?
Epoch AI's Capabilities Index puts the best open-weight models about four months behind frontier closed models since January 2026, an average of eight index points. Stanford's 2026 AI Index reported the top closed model ahead of the top open model by 3.3% as of March 2026.

### Can a vendor retire a local LLM?
No. The weights are files on hardware you own, released under a license that permits local use — Apache 2.0 for the open-weight Qwen3 releases. There is no shutdown date, no 404, and no auto-routing. The upgrade date is the date you choose.

## The Date Is the Product

Every model has a lifespan, and every model is eventually replaced. That is not the question. The question is who sets the date, who gets notified, and who owns the work in between.

Rent the frontier when the task needs it. Own the model that runs your practice. Once the date is yours, it stops being a deadline and becomes a plan. [Start with a local LLM device](/AgenticRVR/local-llm-device) — sized to your workload, running on your hardware, with an upgrade calendar you hold. Future-proof your business.
