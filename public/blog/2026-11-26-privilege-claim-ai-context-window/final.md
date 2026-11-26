---
title: "Tools, Not Persons: What a Privilege Claim Needs When the Assistant Isn't a Person"
date: "2026-11-26"
description: "Two federal judges ruled on the same question on the same day and reached opposite answers. Here is what actually decides whether AI-generated material is privileged, the six artifacts that make a claim provable, and the retention clock nobody sets."
category: "Agentic Workflows"
author: "Agentic"
---
# Tools, Not Persons: What a Privilege Claim Needs When the Assistant Isn't a Person

A paralegal summarizes a settlement memo in a chatbot at 9:40 on a Tuesday night. Nothing gets filed. Nothing gets sent. Eighteen months later, opposing counsel asks for every document relating to how the case was analyzed — including the conversation with the assistant.

The reflex is to call it privileged. But privilege is not a label you attach afterward; it is a set of conditions you either met or did not. In February 2026, two federal judges looked at the same technology on the same day and reached opposite conclusions. Their reasoning is now the best available map of where the line sits.

## Two Courts, One Day, Opposite Answers

| Field | *Warner v. Gilbarco* | *United States v. Heppner* |
|---|---|---|
| Court | E.D. Mich. (Detroit), Feb. 10, 2026 | S.D.N.Y., ruling Feb. 10, written opinion Feb. 17, 2026 |
| Who used the AI | A self-represented plaintiff | A criminal defendant |
| What was sought | Documents about her AI use | The AI-generated documents themselves |
| Holding | Work product protected; motion to compel denied | No privilege, no work product |
| Why | AI programs are "tools, not persons" | Claude is not an attorney, and the vendor's terms destroyed confidentiality |

Same question, same technology, different outcomes. Neither court was confused.

## The Detroit Ruling Reads Like a Warning to Overlitigators

Magistrate Judge Anthony P. Patti, in *Warner v. Gilbarco, Inc.*, No. 2:24-cv-12333 (E.D. Mich. Feb. 10, 2026), refused to order production of a self-represented plaintiff's AI-related materials. Generative AI programs, he wrote, "are tools, not persons." If uploading a document to a modern drafting tool waived protection, that "would nullify work-product protection in nearly every modern drafting environment, a result no court has endorsed."

Work product also has a narrower waiver rule than privilege: it is lost by disclosure to an adversary, or in a way likely to reach one. A chatbot is neither.

That is a useful holding for anyone in this district — Wayne, Oakland, Genesee. It is also narrower than the headlines implied. *Warner* decided work product, for a self-represented litigant, and said nothing about whether the same material would be privileged.

## The Manhattan Ruling Is Narrower Still

Judge Jed S. Rakoff, in *United States v. Heppner*, No. 25 Cr. 503 (JSR) (S.D.N.Y. Feb. 17, 2026), ordered a defendant to produce documents he had generated with consumer Claude while researching his own case. The court found they failed at least two of the three elements of attorney-client privilege.

Two facts did the damage. Claude is not an attorney, so the exchange was never a communication with counsel. And Anthropic's privacy policy permitted it to collect inputs and outputs, train on them, and share them with third parties — including governmental authorities. No reasonable expectation of confidentiality, no privilege. Handing the documents to his lawyer afterward did not retroactively make them protected.

On work product, the court noted the defendant acted on his own, not at counsel's direction. That sentence is the whole ballgame.

## What the Split Actually Turns On

Nothing about model quality. Three dials:

**Direction.** Did counsel direct the use, or did someone freelance? *Heppner*'s material failed because the client acted alone.

**Terms.** Consumer tools reserve rights to review, retain, and train. Enterprise deployments with contractual confidentiality and zero-retention provisions present a materially different case — the *Heppner* court drew that line itself.

**Record.** Can you prove what happened? A claim with no workfile is an assertion with a docket number.

The doctrinal frame is older than the technology. In *United States v. Kovel*, 296 F.2d 918 (2d Cir. 1961), the Second Circuit held that a non-lawyer assisting a lawyer stays inside the privilege, because the assistant is the lawyer's agent and the communication is made in confidence for legal advice. An accountant in the room is an instrument. A vendor that trains on your client's file and can hand it to a regulator is a witness.

The American Bar Association reached the same practical conclusion in Formal Opinion 512 (July 29, 2024): before putting client information into a generative tool, a lawyer must evaluate the tool and secure informed consent — and boilerplate buried in an engagement letter is not adequate. A signed BAA does not close the gap either; [it is a contract, not a vault](/blog/2026-10-19-baa-is-not-a-vault-ai-privacy).

## Four Questions for the Vendor's Terms

| Question | The answer that keeps you on the *Warner* side |
|---|---|
| Does it train on our inputs? | Contractual "no," in writing, with an audit right |
| How long does it retain prompts and outputs? | Zero retention, or a stated window you chose |
| Who can read them? | Nobody outside a named support path; no human review by default |
| What happens at termination? | Documented deletion, subprocessor list, breach-notice deadline |

If you cannot answer all four from the contract, you are relying on a privacy policy written for consumers — which is exactly what sank *Heppner*.

## The Workfile, or the Claim Is Just an Assertion

The party claiming privilege carries the burden of showing the conditions were met. Six artifacts do that work:

| Artifact | What it has to say |
|---|---|
| Engagement letter AI clause | Which tools, for what purposes, and specific informed consent |
| Tool inventory | Product, version, vendor entity, deployment mode |
| Matter record | What went to which tool, when, by whom, at whose direction |
| Retention setting | The configured window, with a dated screenshot |
| Privilege log line | Tool named, purpose stated, director identified |
| Supervision note | Who reviewed the output and what they did with it |

Six items, one file. Firms that cannot produce them are not making a privilege argument; they are asking a judge to take their word for it — with [no way to prove later what the model was actually shown](/blog/2026-11-16-model-provenance-proving-what-ai-said).

## Half the Obligation Is Retention

Every alert skips this part. Protecting material means controlling both ends: what you can produce, and what you can destroy on schedule.

Healthcare practices have a floor. HIPAA requires documentation be kept six years from creation or from the date it was last in effect, whichever is later — 45 CFR 164.316(b)(2)(i). Michigan's rule is longer: a licensee must keep patient records at least seven years from the date of service, and fifteen years for the category added by 2023 PA 62. Destroy a record younger than seven years and the statute requires written notice to the patient, an opportunity to request a copy, and written authorization — MCL 333.16213(2), (4). The same section requires records be kept so their integrity and confidentiality are protected.

So the question is not whether to delete the chat log. It is: which category does a prompt fall into, and which clock governs it? A defensible answer is four sentences. Accepted outputs go on the matter and follow its retention period. Discarded drafts and chat histories clear on a schedule. Prompts carry no more client information than the task requires. Personal accounts are barred.

Then one more sentence, because it overrides all four: when litigation is reasonably anticipated, deletion stops.

## Delete Is a Claim You Have to Prove

In a cloud tenant, deleting a conversation removes it from your view. It does not necessarily remove it from backups, application logs, embeddings, or a training corpus. The copies and the clock are the vendor's, and your proof is their dashboard.

On a [Local LLM device](/blog/2026-09-17-local-llm-device-anatomy), the files sit on hardware you own. Delete means delete, a retention window is a setting you can show someone, and the deletion log is in your building. That is the difference between a policy and a control — for a law firm under attorney-client privilege or a practice that needs HIPAA-ready AI, it is the difference between describing confidentiality and demonstrating it.

The honest limit: private AI that stays on-premises does not stop a staff member from pasting a chart into a personal account, and it does not make anything privileged by default. It removes the third-party question and makes the rest testable. When a record has to survive an argument, recording the action and anchoring its hash — the same [verifiable workflows](/blog/2026-11-19-garbage-in-immutable-out-oracle-problem) pattern CRE (Chainlink Runtime Environment) applies to any business record — turns "the system did it" into evidence with a timestamp.

## The One-Hour Exercise

1. List every AI tool anyone in the firm has used for client work, including the free ones.
2. For each, answer the four vendor questions. Write "unknown" where you cannot.
3. Rewrite the engagement letter clause so consent is specific, not boilerplate.
4. Write the four-sentence retention rule and name one owner.
5. Delete one chat history, then try to prove you did.

Whatever you cannot finish this week is your actual exposure — and it is the part a better model will not fix.

## Frequently Asked Questions

### Does using an AI chatbot waive attorney-client privilege?
Not automatically, but it can. In *United States v. Heppner*, the court found no privilege because the assistant was not an attorney and the vendor's terms permitted training on and sharing of the inputs. Where counsel directs the use and the platform contractually preserves confidentiality, the analysis is materially different.

### What is the difference between Warner v. Gilbarco and United States v. Heppner?
*Warner* (E.D. Mich., Feb. 10, 2026) protected a self-represented plaintiff's AI-use materials as work product, holding that AI programs are "tools, not persons." *Heppner* (S.D.N.Y., Feb. 17, 2026) denied both privilege and work product because the client acted without counsel's direction on a consumer platform whose terms destroyed confidentiality.

### How long should a law firm keep AI prompts and outputs?
There is no single number. Accepted outputs belong on the matter and follow the matter's retention period; discarded drafts and chat histories should clear on a defined schedule; prompts should contain no more client information than the task requires. Legal holds suspend all of it, and every deletion should be logged.

### Does a local LLM protect privilege?
It removes the third-party vendor question, which is the fact that defeated the privilege claim in *Heppner*. On-premises inference means no vendor can train on, review, or retain the material. It does not cure poor handling by staff, and it does not make material privileged by itself.

### What does Michigan require for medical record retention?
At least seven years from the date of service under MCL 333.16213(2)(a), and fifteen years for records in the category added by 2023 PA 62. Destroying a record less than seven years old requires written notice to the patient and their written authorization.

## The Claim Is a Record

Two judges, one day, opposite answers — and neither disagreed about the technology. They disagreed about what the party could show: who directed the work, what the contract said, and what the file held.

Your next AI conversation is a business record. Decide now which kind.

None of this substitutes for advice from your own counsel and malpractice insurer — the point is to hold the artifacts they will ask for.
