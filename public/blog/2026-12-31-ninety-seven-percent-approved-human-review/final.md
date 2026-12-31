---
title: "Ninety-Seven Percent Approved: Measuring the Human Review Step Nobody Audits"
date: "2026-12-31"
description: "Users approve 93 to 97% of AI permission prompts, and human reviewers caught 13.6% of planted dangerous commands in a vendor study. Colorado's definition of meaningful human review takes effect January 1. Here is how to count whether your approval step changes anything."
category: "Agentic Workflows"
author: "Agentic"
---
# Ninety-Seven Percent Approved: Measuring the Human Review Step Nobody Audits

An Oakland County dental practice runs every AI-drafted reply to a patient past the office manager before it sends. She cleared 140 yesterday, between the schedule and the insurance calls. Ask what she changed last week and she says: a couple.

That is the whole control. It sits on the vendor's security questionnaire, in the practice's policy manual, and in the sentence the practice uses to explain why a cloud model is fine for HIPAA-ready AI. Nobody has counted whether it changes anything.

## Ninety-Three Percent, Ninety-Seven Percent, and What Happened in the Test

Anthropic's engineering team, explaining why it built an automated approver for Claude Code, wrote the number down: "in practice users accept 93% of them anyway" ([How we built Claude Code auto mode](https://www.anthropic.com/research/claude-code-auto-mode)). The vendor figure quoted in a preprint published on 22 December is 97%. Independent measurement lands in the same place: across 12,693 inferred requests to edit a file in real sessions, 96.5% carried no refusal marker, and the median request waited 10.4 seconds before it was approved ([Who Is Watching Now, LLM or Human?](https://arxiv.org/abs/2612.36092)).

Then the test: 1,053 paid testers in a workspace, one permission prompt replaced with a clearly dangerous command. Human review caught 13.6% of them. Its classifier caught 89%. The longer the session ran, the worse the humans did: about 17% caught early, about 5% after fifty prior prompts.

| What was measured | The number | How to read it |
|---|---|---|
| Prompts accepted | 93% (vendor, March) / 97% (vendor, cited December) | An approval habit, not a review rate |
| Requests with no refusal marker | 96.5% of 12,693 | Measured from real sessions |
| Median wait before approval | 10.4 seconds | Enough to glance, not to read |
| Planted dangerous commands caught | 13.6% human, 89% classifier | Vendor-run; testers knew |
| Catch rate after 50+ prompts | ~17% to ~5% | Vigilance decays inside a session |

Read the study honestly, because its sponsor has an interest in the result: vendor-run, testers aware, no dangerous command executed. Hold 13.6% loosely — and do not keep calling a step a control without measuring it.

## What a Refusal Actually Contains

The more useful finding is in the refusals. They were rare — about 3.5% of inferred requests to edit a file — but in 29% of them in the default mode, the developer typed something instead of just clicking. There were 437 such texts, and they were not safety objections: only 5% mention a danger. The paper's own conclusion is the sentence worth keeping: "a permission request is also an occasion to specify the work."

| What the 437 typed refusals did | Share |
|---|---|
| Changed approach, scope or sequence | 64% |
| Stated a requirement not given earlier | 88% |
| Chose among options that would have worked | 69% |
| Mentioned a danger | 5% |
| Next action followed the text | 86% |

So an approval step is not only a gate. It is the last moment at which somebody who knows the business can add the thing they forgot to say. Automate the approval and you do not remove a click; you remove the place the requirement was going to arrive.

## The Definition Is Already Written

Colorado signed SB 26-189 on 14 May 2026. It applies to consequential decisions made on or after 1 January 2027, which is tomorrow ([SB 26-189, Colorado General Assembly](https://leg.colorado.gov/bills/sb26-189)). Section 6-1-1701(15) defines "meaningful human review" as review by an individual designated by the deployer who has authority to approve, modify, or override a consequential decision, and who:

> (a) considers relevant, available primary evidence; (b) is trained to conduct the review; (c) does not default to the system output; and (d) has access to sufficient information to understand the output's intended use, material limitations, categories of inputs, and the principal factors used to generate the output.

Each of those clauses is testable on Monday. Your business is not in Colorado; your software vendors are, and this is the definition they will build to. The carve-out: a HIPAA covered entity is exempted from most of the part, but not from the employment provisions (§ 6-1-1708). A hiring screen is not excused by the patient-privacy exemption.

| The clause | The test you can run |
|---|---|
| Authority to approve, modify or override | Can the reviewer say no without justifying it to a supervisor? |
| Considers relevant, available primary evidence | Is the underlying document on screen, or only a score and a summary? |
| Trained to conduct the review | Is there a session with a date and a name attached? |
| Does not default to the system output | Do refusals occur at all, and do they track case difficulty? |
| Understands intended use and limitations | Can the reviewer name one thing the system is bad at? |

Article 14 of the EU AI Act requires that oversight staff be enabled to "remain aware of the possible tendency of automatically relying or over-relying on the output" — automation bias, named in the text — and to decide "not to use the ... system or to otherwise disregard, override or reverse the output," with a stop button behind it ([Article 14: Human Oversight](https://artificialintelligenceact.eu/article/14/)). The deadline moved — the Digital Omnibus (Regulation (EU) 2026/1744) deferred applicability to 2 December 2027 for stand-alone high-risk systems and 2 August 2028 for embedded ones — but a deferral is not a repeal. The standard did not change; the date did. Article 22 of the GDPR points the same way: a person who looks at nothing has not intervened.

## A Signature Nobody Checked

On 23 July 2025 a federal judge in Alabama sanctioned three attorneys for filing motions containing citations that ChatGPT had invented ([Johnson v. Dunn, 792 F. Supp. 3d 1241](https://www.courtlistener.com/opinion/11311593/frankie-johnson-v-jefferson-s-dunn/)). One had generated them without checking. The attorney who signed and filed them testified: "I understand that by signing these motions, I was verifying and accepting responsibility for the contents of those motions." The partner whose name sat in the signature block made no effort to verify anything. The court found he "simply assumed the truth of what was in the draft, and/or assumed that someone else would check."

Public reprimand, disqualification from the case, referral to the state bar. The signature block was the control, tested by a court instead of the firm, and it failed. Every business with a human approval step in front of an AI is running the same experiment without the measurement.

## The Five-Step Audit

A paper in Business Horizons in November 2026 ([When the gate is a rubber stamp](https://doi.org/10.1016/j.bushor.2026.11.003)) gives the audit a name and a method, and its first move is to take away the obvious diagnostic. A high approval rate is not evidence: a reviewer overseeing a system that is right 98 times in 100, and who approves 98 of 100, has done exactly her job. Two reviewers can each approve 98 of 100 — one signing batches without opening them, one reading every case and catching the two real errors. Same rate, opposite gates.

So the definition is not how often the reviewer agrees; it is what the reviewer does with the case. If the human decision can be predicted from the machine recommendation alone, the case added nothing. The five steps are classify decisions by consequence, instrument the gate so it records what the reviewer was shown, what they changed and how long it took, read those records, test the gate with seeded errors, and act. The paper also asks for a first judgment before the recommendation is shown, and counts wrongful rejections as well as missed errors.

| The number | Why it matters |
|---|---|
| Refusal rate by decision type | Zero refusals in 300 approvals is a finding, not a compliment |
| Review time, spread by case difficulty | Real review varies with the case; a flat 12 seconds does not |
| Seeded-error catch rate | The only direct test of whether the gate works |
| Overrides, and whether each was right | A gate that reverses correct answers is also broken |

## What a Queue Does Not Give

Four things a reviewer needs that an inbox of approve and deny buttons does not supply. Authority: if overriding requires a written justification and approving requires nothing, the process is engineered toward the machine's answer, and the asymmetry shows up in the data ([the ceiling, seen from the other side](/AgenticRVR/blog/2026-11-23-agent-password-no-job-description)). Information: a score is not primary evidence; the reviewer needs the document the decision is about. Time: ninety seconds per decision is a number a plaintiff can calculate from your own throughput figures. And a record — of what was on screen, at what version, and when.

Provenance of the output was the earlier problem ([proving what the AI said six months later](/AgenticRVR/blog/2026-11-16-model-provenance-proving-what-ai-said)); this is provenance of the review, and it is where a local build earns its place. The document the reviewer reads, the model that drafted the recommendation and the log of what the reviewer saw are the three files you least want living in somebody else's tenant. Private AI that stays on-premises is not a slogan here; it is the only arrangement in which the oversight record and the work product sit in the same building. A Local LLM device keeps all three on your own hardware — sovereign technology that survives a vendor's renewal email.

## The Job Title That Arrives January 1

The reviewer is no longer a courtesy. It has a statutory definition, a date, a sanctioned precedent and published numbers on how badly the default performs. The work is specific: name the person, name the decisions that require them, put the primary evidence on the screen, seed three errors a month, keep the record where you own it.

That is what a real approval looks like, and it is the cheapest control in the building: a job somebody already has, which nobody has been measuring. Verifiable workflows start with the one step you can prove a person performed. [Local LLM devices](/AgenticRVR/local-llm-device) are where we build them. Future-proof your business.

## Frequently Asked Questions

### What is "meaningful human review" in plain terms?

A designated person with real authority to approve, change or reverse the decision, who looks at the primary evidence rather than a summary, has been trained to do the review, does not default to whatever the system proposed, and understands enough about the output to know what it cannot do. Colorado wrote that into law in SB 26-189, effective 1 January 2027.

### Is a high approval rate a sign my reviewers are rubber-stamping?

No, and that is the trap. A reviewer watching a system that is right 98 times in 100 should approve 98 of them. Two reviewers can share that rate with opposite gates. Test what the reviewer does with the case instead: does review time vary with difficulty, and do they catch a seeded error?

### How do I test whether my approval step works?

Seed errors. Put three wrong recommendations into the queue each month, unannounced, and count how many the reviewer catches. Then ask for a first judgment before the recommendation is shown, and log refusal rate, time to decide and overrides by case type.

### Does the Colorado definition apply to a Michigan business?

It binds decisions made in Colorado on or after 1 January 2027, so not directly. It matters because it is the first statute to write the definition down, which makes it the one vendors, auditors and insurers will point at when they describe a review feature.

### Where should the review record be kept?

Where the work already is: on hardware you own. The record needs what the reviewer was shown, the version of the model or document, the time and what changed. Keeping it beside the source document in a local system is the shortest path to a record you can still produce in two years.
