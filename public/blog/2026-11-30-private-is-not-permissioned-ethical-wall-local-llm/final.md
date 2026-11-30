---
title: "Private Is Not Permissioned: The Ethical Wall Your Local LLM Doesn't Know About"
date: "2026-11-30"
description: "A local LLM keeps client data in your building, but it has no idea who is screened from which matter. Here is how a retrieval index becomes a second copy of your files with the permissions stripped out, and the four tests to run before you index anything."
category: "Agentic Workflows"
author: "Agentic"
---
# Private Is Not Permissioned: The Ethical Wall Your Local LLM Doesn't Know About

A nine-attorney firm in Oakland County installs a Local LLM device in July. No client document leaves the building. The partners sign off, the consultant goes home, and for four months everyone agrees the confidentiality problem is solved.

Then an associate asks a routine question about standard indemnity caps in supply agreements. The answer cites four documents. One is a memo from a matter she was screened from in September.

Nobody hacked anything. The device worked exactly as designed. It answered a question she had every right to ask, using a document she had no right to see.

## The Device Answers a Question Nobody Asked It

Private AI that stays on-premises ends the third-party question. No vendor trains on your files, no subprocessor retains them, no cloud tenant holds a copy — the whole reason a device like [this one](/AgenticRVR/blog/2026-09-17-local-llm-device-anatomy) exists.

It does not decide who inside the firm may see what the device now sees. Only the first problem ships in the box.

## The Index Is a Second Copy of the Corpus, Minus the Permissions

Retrieval runs in four steps: read the document, split it into chunks, convert each chunk into a vector, store the vector beside the text.

Your document management system enforces matter access at the file. A chunk is a new record with a new identity, and it inherits nothing unless you put it there on purpose. It carries text, a vector, and a source path. Who may read the parent document — a user, a group, a matter number — is a field somebody adds at ingest.

Skip that field and you have built a search engine over every file on the server that answers every query for every user. Nothing errors.

## Post-Filtering Fails Twice

The first attempt retrieves the twenty closest chunks, then drops the ones the user cannot open. It sounds equivalent to filtering first. It is not.

Take forty supply contracts, thirty-five belonging to other matters. The search returns the twenty nearest chunks; eighteen are unreadable. Two survive, neither the right contract, because the right one was never in the top twenty. The model answers from thin context or declines, and everyone concludes the tool is unreliable.

The second failure is quieter. Restricted content was retrieved, and result counts and latency shift based on documents the user should not know exist.

The fix is to filter inside the index, before candidate selection, from the caller's verified identity — taken from the authenticated session, never from a parameter the model generated. In pgvector, an approximate index applies filters after the scan: a condition matching ten percent of rows against a default `hnsw.ef_search` of 40 leaves roughly four matches. A filter the model can widen is not a boundary.

## Three Ways to Enforce a Wall

| Design | How it works | What it costs |
|---|---|---|
| Per-user index | Each user gets their own filtered corpus | A document shared with 4,000 people is embedded 4,000 times |
| Access list on each chunk | Principals stored with the chunk, filtered during the search | A staleness window you must state and defend |
| Live check at query time | Source system asked, per candidate, at retrieval | Accurate, but slow and fragile under load |

Most production systems run the middle design and borrow the third as a second stage. Harvey described exactly that on 2026-11-13: a matter filter narrows the search before ranking, and because the index is eventually consistent, a final check runs against current policy before any content reaches the model. Scheduled agents run as the person who set them up.

## Michigan Already Defines What a Screen Is

Michigan hands you the test instead of vendor language. MRPC 1.6(d) requires a lawyer to exercise reasonable care to prevent employees, associates, and others whose services are utilized by the lawyer from disclosing client confidences. An AI system sits squarely inside "others whose services are utilized."

The comment to 1.6 adds that firm lawyers may share client information with each other unless the disclosure would breach a screen erected under 1.10(b), 1.11(a), or 1.12(c). Rule 1.10(b) defines the screen: the disqualified lawyer is screened from any participation in the matter, is apportioned no part of the fee, and prompt written notice goes to the tribunal.

Three parts, and the first is the control an index can quietly undo. The New York State Bar Association said so on 2026-10-23: where a screen is in place, the firm must take reasonable steps so the screened lawyer cannot reach the material through any AI tool or system, configuring retrieval and access permissions to conform to the screen.

A signed BAA does not close that gap either. [It is a contract, not a control](/AgenticRVR/blog/2026-10-19-baa-is-not-a-vault-ai-privacy).

## What HIPAA Asks For Instead

45 CFR 164.312(a)(1) requires technical policies that allow access only to persons or software programs granted access rights. 164.312(a)(2)(i) requires unique user identification. 164.312(b) requires audit controls that record and examine activity. 164.502(b) requires reasonable efforts to limit protected health information to the minimum necessary.

A local device satisfies none of these by existing. A shared chat window on a front-desk machine fails unique user identification before it reaches any of the others. The device becomes HIPAA-ready AI when the retrieval layer knows which user asked, the audit log records what came back, and the filter confines the answer to what that role needs.

## The Staleness Number You Have to Say Out Loud

Storing permissions in the index means the index holds a snapshot. A permission revoked at 9:15 stays effective until the next sync completes. That window is a number you will defend in an audit, so choose it deliberately.

Then fail closed on the way in. A document whose access list cannot be parsed should be indexed as readable by nobody and flagged, never as readable by everyone. An unfiltered query should be a crash, not a silent default — a silent default is how the associate gets the memo.

Derived data inherits the same wall. Summaries, extracted text, embeddings, and cached answers are all matter information, so if the original file is walled but its summary is searchable, the wall has a hole shaped like a paragraph. A chat history that quotes a walled document is itself a walled document, and when a file comes off a matter its links have to be retired.

## What On-Premises Actually Closes

EchoLeak, tracked as CVE-2025-32711, was a zero-click prompt injection in Microsoft 365 Copilot. One crafted email chained a classifier bypass, a link-redaction bypass, and auto-fetched images into exfiltration.

Injection is a read-path problem — the assistant was persuaded to fetch something it should not have. Exfiltration needed an outbound channel: a fetchable image, a proxy, a reachable endpoint. A device with no outbound egress removes that channel by default. That is a genuine advantage of sovereign technology, and it is not the one most vendors lead with.

The limit is symmetrical. On-premises closes exfiltration, not authorization. A walled memo that is retrieved, summarized, and pasted into a chat window has already leaked, even if nothing left the building.

## Four Tests Before You Index Anything

1. **Revocation test.** Revoke a user's access, then search a phrase that appears only in that matter. Nothing should return — no snippet, title, or cached answer.
2. **Share test.** Share a walled conversation with a colleague who lacks clearance. The share should fail or redact.
3. **Agent test.** Schedule an agent as a walled user and confirm it cannot read walled documents, including saved memory tied to the matter.
4. **Fail-closed test.** Feed the ingest pipeline a file with a malformed access list. It should be readable by nobody.

Run these before the device indexes a client file, and after every permission change. [Sizing the hardware](/AgenticRVR/blog/2026-10-22-demo-is-not-a-test-local-llm-sizing) is a separate acceptance test; a fast device that fails the revocation test is still an exposure. A snippet is a disclosure.

## Frequently Asked Questions

### Does a local LLM keep client documents confidential from staff?
No. On-premises inference keeps data away from third-party vendors, which is a different problem. Unless the index carries permissions and filters by the requesting user, the device returns whatever matches, to whoever asked.

### What is an ethical wall in a law firm AI system?
The same screen your conflicts process already requires, applied to the tool. Michigan MRPC 1.10(b) frames it as exclusion from participation, no share of the fee, and written notice to the tribunal. In an AI system the index knows the matter, the user, and the screen, and enforces it before content reaches the model.

### Should document permissions be filtered before or after vector search?
Before. Filtering after an approximate search destroys recall and pulls restricted content into memory, where a snippet can still surface.

### What does HIPAA require from an AI assistant that reads patient records?
Access control limited to users with granted rights (164.312(a)(1)), unique user identification (164.312(a)(2)(i)), audit controls (164.312(b)), and minimum necessary limits (164.502(b)). A shared chat window fails the second outright.

### How often should a firm re-sync permissions to the AI index?
As often as they change. Re-ingest on change where the document system emits events; otherwise set a reconciliation interval, document the staleness window, and name an owner.

## Private Was the Easy Half

When you evaluate a device, ask what no spec sheet answers: how does the retrieval layer know who is asking? If the reply is a shared login, or "the model is instructed to respect permissions," that is not access control. A prompt is a request. A server-side filter is a control.

Verifiable workflows go one step further: record the retrieval event and anchor its hash, and "the assistant returned nothing from that matter" becomes evidence with a timestamp instead of a promise. That is the Chainlink Runtime Environment pattern applied to an audit trail — the difference between describing a wall and proving one existed on a given Tuesday.

Hardware is commodity and models are good enough. The hard part is that a second copy of your files now exists, made without the permissions that kept the first copy safe. Build the wall into the retrieval layer and test it before the first document goes in.

If you want the deployment, the index model, and the four tests run against your own document set, start at [the Local LLM device page](/AgenticRVR/local-llm-device) and bring your matter list. None of this is legal advice; the point is to hold the artifacts your counsel and malpractice carrier will ask for.
