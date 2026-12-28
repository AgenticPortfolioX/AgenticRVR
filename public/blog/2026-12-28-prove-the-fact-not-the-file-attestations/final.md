---
title: "Prove the Fact, Not the File: What a Certificate of Insurance Actually Attests"
date: "2026-12-28"
description: "The certificate of insurance in your vendor folder says on its own face that it confers no rights and does not amend the policy. What a document can attest, what a signature can, and how a claim with a number and a date in it gets proven without the file changing hands."
category: "Agentic Workflows"
author: "Agentic"
---
# Prove the Fact, Not the File: What a Certificate of Insurance Actually Attests

A mechanical contractor's office keeps a folder of certificates of insurance from subcontractors. Thirty of them, refreshed whenever somebody remembers, each one page long, each one printed on the same form. Before a job starts, somebody flips through the folder and looks for the number that should be in the general liability box.

The page they are looking at says, in its own header, that it proves nothing.

## The Form Says It Proves Nothing

ACORD 25 is the certificate of liability insurance that most of American business runs on. The current revision, 2025/12, carries this in capital letters across the top ([ACORD 25, NY DFS](https://www.dfs.ny.gov/system/files/documents/2025/12/acord-25-2025-12-liability.pdf)):

> THIS CERTIFICATE IS ISSUED AS A MATTER OF INFORMATION ONLY AND CONFERS NO RIGHTS UPON THE CERTIFICATE HOLDER. THIS CERTIFICATE DOES NOT AFFIRMATIVELY OR NEGATIVELY AMEND, EXTEND OR ALTER THE COVERAGE AFFORDED BY THE POLICIES BELOW. THIS CERTIFICATE OF INSURANCE DOES NOT CONSTITUTE A CONTRACT BETWEEN THE ISSUING INSURER(S), AUTHORIZED REPRESENTATIVE OR PRODUCER, AND THE CERTIFICATE HOLDER.

It keeps going. A footnote under the limits says they may already have been reduced by paid claims, and that the figures shown are inclusive of amounts the certificate holder requested rather than the policy's actual limits. A bold note says that if the holder is an additional insured, the policy has to carry the endorsement, because a statement on the certificate confers no rights in lieu of one. And the cancellation line promises notice "in accordance with the policy provisions" — the policy decides, not the page you were handed.

| What the page shows | What the page says about it |
|---|---|
| A limit printed in the general liability box | Limits may have been reduced by paid claims; figures may be inclusive of the amount requested |
| Additional insured: yes | The policy must carry the endorsement; the certificate does not confer it |
| A certificate holder named at the bottom | Issued as a matter of information only and confers no rights |
| A cancellation notice line | Notice arrives per the policy provisions, not per the certificate |

The form is not being coy. It is telling you what a document is: a statement of what someone believed at a moment, on a template anyone can open.

## Three Parties, Not Two

On 15 May 2025 the W3C published the second version of its data model for verifiable credentials as a full Recommendation, describing a three-party arrangement instead of the two parties a certificate assumes ([Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/)): an **issuer** who makes a claim and signs it, a **holder** who keeps it, and a **verifier** who checks it without having to call the issuer and ask.

That third role is the whole difference. The verifier does not verify the issuer's mood or the formatting of a PDF; it checks a signature against a key the issuer published. Change one character of the claim and the signature fails. Copy the template and type your own numbers and there is no signature to check, only a page that looks right.

| | A PDF certificate | A signed claim |
|---|---|---|
| Who stated it | Whoever had the template | The issuer, bound to a published key |
| What the verifier checks | Formatting, then maybe a phone call | A signature, against the issuer's key |
| What an edit does | Nothing detectable | Breaks the signature |
| Where the underlying record sits | In the file that was sent | With whoever holds it |

Nothing about this requires a blockchain. It requires an issuer willing to sign, and the standard now describes exactly how.

## The Question Is a Sentence With a Number in It

Nobody wants a policy. What the contractor wants is a sentence: *general liability coverage in force, at least one million dollars per occurrence, through 30 April 2027.* The certificate in the folder is an attempt to answer that sentence with a picture of a document.

Selective disclosure is the standard answer to the mismatch. RFC 9901, published in November 2025, defines a structure in which the issuer signs a token containing many claims, and the holder reveals only the ones being asked about ([RFC 9901, Selective Disclosure for JSON Web Tokens](https://www.rfc-editor.org/rfc/rfc9901.html)). The issuer's signature covers all of them; the verifier sees one.

| The question asked | The claim presented | What stays home |
|---|---|---|
| Is the policy in force today? | Carrier, line of coverage, limit, expiration date | Premium, payroll, claims history, other insureds |
| Is this license current? | License number, status, expiration | The rest of the personnel file |
| Did the required training happen? | Course, completion date, expiry | Who took it and what they scored |
| Is this signature real? | The issuer's key over the claims above | The policy itself |

That is the privacy argument for a local build, stated in one row: the less you hand over, the less there is to lose in a breach or a discovery request. A law firm cannot send a client file to a cloud assistant and be sure who read it, which is why *private AI that stays on-premises* is a real category rather than a slogan ([the ethical wall a local LLM does not know about](/AgenticRVR/blog/2026-11-30-private-is-not-permissioned-ethical-wall-local-llm)). The same instinct applies to a credential: prove the fact, keep the file.

## The Trigger, the Consensus, the Anchor

A signature answers "who said this." It does not answer "is it still true this morning." That takes something that goes and looks on a schedule.

In the Chainlink Runtime Environment, a workflow is a trigger plus a callback, written in Go or TypeScript and run by a decentralized oracle network rather than by one vendor's server ([Chainlink Runtime Environment](https://docs.chain.link/cre)). There are three trigger types: a time-based trigger that fires on a schedule, an HTTP trigger for an incoming request carrying cryptographic authorization, and a log trigger that fires when a contract event occurs on EVM chains or Solana ([CRE triggers](https://docs.chain.link/cre/capabilities/triggers)).

| Trigger | When it fires | The claim it re-checks |
|---|---|---|
| Time-based | On a schedule | Coverage still in force this morning |
| HTTP | When someone requests proof | A holder asking for a copy at a job site |
| Onchain log | When a contract event happens | A payment that releases only while a certificate is current |

Wire those together and the artifact written onchain is small: a digest of the claim, the issuer's identifier, a timestamp, an expiration. Not the policy. Not the payroll. A fixed-length fingerprint of the sentence the issuer signed, plus the moment the network agreed on it — the pattern this blog has argued since [hash, don't host](/AgenticRVR/blog/2026-10-12-hash-dont-host-verifiable-records-architecture).

## What This Does Not Fix

A signature proves who said it. It does not prove the statement is true, and an issuer who signs a false claim has handed you signed evidence of the lie rather than protection from it. That is the oracle problem, and no amount of cryptography at the attestation layer solves it ([Garbage In, Immutable Out](/AgenticRVR/blog/2026-11-19-garbage-in-immutable-out-oracle-problem)).

Revocation is the other half nobody builds. A credential is only worth the issuer's promise to publish a status list and the verifier's habit of checking it — an insurer who cancels a policy mid-term must say so, and the verifier must look.

And there is the adoption problem, stated plainly. ACORD's own form carries a copyright line running from 1988 to 2025. The document layer has been stable for nearly four decades and it is not being replaced by Tuesday. The broker down the road is not signing JSON this year.

## Where a Business Starts

Three steps, cheapest first, none of which require a budget line.

**Write the claim as a sentence.** One sentence, one number, one date. "General liability, at least one million per occurrence, in force through April 2027." If you cannot write it, you do not know what you have been asking for, and no technology fixes that.

**Ask the issuer for it in a form a machine can check.** Today the practical version is a stable URL returning a small claim and a signature, refreshed on a schedule. Your broker probably cannot produce it. Your carrier eventually will, and a state license lookup already is the issuer for one claim you care about.

**Record the digest and the time in something you own.** That is the anchor, and it is a database row until it needs to be more.

Until any of that exists, do the manual thing properly: call the broker rather than the subcontractor, confirm the additional insured endorsement with the carrier rather than the certificate, and put the expiration date in a calendar that somebody actually reads.

## The Direction of Travel

The European Union's Digital Identity Regulation entered into force in May 2024 and requires member states to make a digital identity wallet available to every citizen, resident and business by the end of 2026 — this week ([European Digital Identity](https://commission.europa.eu/topics/digital-economy-and-society/european-digital-identity_en)). NIST finalized the fourth revision of its digital identity guidelines on 31 July 2025, covering identity proofing, authentication and federation ([SP 800-63-4](https://csrc.nist.gov/pubs/sp/800/63/4/final)). The standards layer for signed claims is finished. What is missing is the local issuer.

That is the practical reason to write your claims down now. A business that knows its sentences — the coverage limit, the license status, the training date — is a business that can accept a signed claim the day its carrier offers one, and it is a business that is already verifying better while it waits. That is what a verifiable workflow is for: not a dashboard, a fact you can hand somebody. [Chainlink Runtime Environment consulting](/AgenticRVR/cre-backend-consulting) is where we build them, and sovereign technology starts with the smallest claim you can actually check. Future-proof your business.

## Frequently Asked Questions

### Does a certificate of insurance prove that coverage exists?

No. The ACORD 25 states on its face that it is issued as a matter of information only, confers no rights on the holder, and does not amend, extend or alter the coverage in the policies below. It also warns that limits shown may have been reduced by paid claims. Treat it as a note that someone believed something on a date, and confirm with the carrier.

### What does "confers no rights upon the certificate holder" mean?

It means the page does not give you a contractual claim against the policy. If you are named as an additional insured, that only exists if the policy carries the endorsement — the form says so in bold. Rights come from the policy and the endorsement, not the certificate.

### What is a verifiable credential in plain terms?

A claim that an identified issuer signed, so a third party can check who said it without calling the issuer. The W3C's second version of the data model became a Recommendation on 15 May 2025 and describes three roles: issuer, holder, verifier. Change the claim and the signature fails.

### What is selective disclosure and why does it matter?

A structure where the issuer signs a set of claims and the holder reveals only the ones asked for, standardized in RFC 9901 in November 2025. It matters because the question is usually a single sentence with a number in it, and answering it should not require handing over payroll, claims history or a personnel file.

### Can a business do this today without a blockchain?

Yes. A signed claim, a stable URL and a record of the digest and time cover most of it. The Chainlink Runtime Environment is how you get a schedule, agreement across independent nodes and a timestamp when the claim has to be re-checked without a person remembering to do it.
