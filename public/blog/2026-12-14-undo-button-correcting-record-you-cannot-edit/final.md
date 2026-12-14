---
title: "The Undo Button: Correcting a Record You Cannot Edit"
date: "2026-12-14"
description: "Every operator asks the same question in the first design meeting: what if we get it wrong? Here is how a verified workflow answers it — four correction patterns, who signs them, and the field list a correction record has to carry."
category: "Agentic Workflows"
author: "Agentic"
---
# The Undo Button: Correcting a Record You Cannot Edit

A billing coordinator approves a transfer of 1,200 appointment reminders to the wrong queue. The verified workflow does exactly what it was built to do: calls the scheduling API, reaches consensus across a decentralized oracle network, and writes the result to chain. The reminders go out. The record is now provably, permanently wrong.

Then comes the question that decides whether the project continues: how do we change it?

You don't. You add to it.

## Immutable Means You Cannot Edit the Past

Operators say "immutable" when they mean "permanent." Those are different properties, and the difference is where corrections live. Immutability means nobody can alter an entry that already exists — not you, not the administrator, not the vendor. It does not mean you cannot append a new entry that changes what the record says from here forward.

A verified workflow record is a sequence, not a table. The sequence is the asset: it proves what the automation did, when, under which authority, and that nobody reached back and quietly fixed it. The moment a record can be edited in place, you are back to trusting whoever holds the database credentials — the problem the record was supposed to solve.

## The Mistake Is a Matter of When

Raymond Panko's audit summaries at the University of Hawai'i are the reference on how often business records are wrong. In the five strongest field audits, covering 55 operational spreadsheets, professional teams found errors in 91% of them. Cell error rates ran 1% to 5%, and inspection experiments showed people catch roughly 60% of the errors they look for.

Your inputs are typed by people, pulled from APIs, read off scanned documents. Build as if yours will be wrong, because it will.

## Four Ways to Correct an Entry

| Pattern | What it does | When to use it |
|---|---|---|
| Supersede | Appends a new entry that references the original by ID and becomes the current version | A field was wrong and the effect was informational: a date, a name, a category |
| Reverse | Appends a matching opposite entry so the two net to zero | The original moved money, inventory, or a count and has to be undone, not relabeled |
| Void | Appends an entry flagging the original as issued in error, with a reason | The entry should never have existed, and nothing downstream consumed it |
| Retire (tombstone) | Appends a marker that the payload was destroyed, with date and authority | A retention schedule requires deleting the underlying data |

None of these deletes. Each makes the record more complete than it was before the mistake.

## The Original Stays Visible

A record with a visible correction is stronger evidence than a record that is suspiciously clean. In a deposition, "we found the error on the 14th; here is the requester, the approver, the reason code, and the entry that superseded it" is a control working. "We don't know how that got there" is what a clean record becomes when the fix happened off-system.

The correction entry is the audit trail of the correction. Editing the old row to fix a mistake erases the evidence that anyone caught it.

## Who Is Allowed to Correct It

The workflow's own service identity should write new facts and should not be able to correct old ones. Different permissions. In the builds we run, a correction needs a named human requester, a second approver, a reason code from a fixed list, and a reference to the authority for the change — a ticket, a memo, a signed request from the practice administrator.

Then the correction runs as its own workflow: an HTTP trigger, authorized by key, calling the same consensus path as everything else. The correction gets the same proof the original got. Write it in an administrator console instead, and the most consequential change in the record is the one change with no verified history.

One mechanic matters here. Workflows in the Chainlink Runtime Environment use a trigger-and-callback model, and each trigger fire is a fresh, independent, stateless execution — the callback has no memory of yesterday. The record is the memory. That statelessness helps a correction: no execution can revert state, so the only thing a corrective run can do is append.

## Pin the Version, Not Just the Data

Records outlive the code that produced them. When the workflow's logic changes next quarter — a new threshold, a new field, a changed API — old records still have to mean what they meant the day they were written. Every record we write carries the workflow version hash, the trigger type that fired it, and the timestamp.

A backfill or re-run produces new records referencing the originals; it never overwrites them. An idempotency key derived from the business event stops a retry after a timeout from creating a second plausible record for the same transaction.

## The Erasure Collision

Retention is where immutability hits a hard external limit. On 7 July 2026 the European Data Protection Board adopted version 2.0 of its Guidelines 02/2025 on personal data through blockchain technologies. The guidelines say the rights to erasure and to object must be complied with by design; they treat transaction metadata and content as personal data in principle, with that possibly extending to encrypted and hashed data; they recommend not registering clear text, encrypted, or hashed data on chain; and they encourage permissioned networks with a documented reason for using a blockchain at all.

That governs EU data subjects, not a Michigan practice's own records. It is still the clearest statement of a pressure every professional practice will feel, because healthcare and legal records carry multi-year retention schedules and a duty to destroy. An architecture that can only keep cannot satisfy a schedule that says delete.

The answer is architectural, and it is the split we described in [Hash, Don't Host](/AgenticRVR/blog/2026-10-12-hash-dont-host-verifiable-records-architecture): the chain holds an attestation — a check ran, a document existed, a party signed — and the document lives off-chain where a retention schedule can reach it. When the retention period ends, the payload is destroyed and a tombstone is appended: destroyed on this date, under this authority, for this reason. The tombstone carries an opaque case identifier, not a fingerprint of the personal content, because the guidelines' own position on hashed data makes a record-level hash a risk rather than a solution.

## Correcting Is Not Fixing a False Fact

[An oracle problem is a different failure](/AgenticRVR/blog/2026-11-19-garbage-in-immutable-out-oracle-problem). If the workflow read a number that was wrong at the source, correcting the transcription does not correct the fact, and the correction entry has to say which one it is. "The API returned 1,200, the record says 1,200, the business event was 120" is a transcription correction. "The API returned 1,200 and 1,200 was wrong" is a source correction: the original attestation stays, the correction attaches, and the real fix is in the integration.

## Rehearse It Before You Need It

A correction path that has never run is a hypothesis. Test it the way you test the workflow: `cre workflow simulate` runs a trigger against your logic without waiting for a live event, so the drill needs no production traffic. Simulate a bad record, run the supersede path, confirm the approver permission is actually enforced, and time it.

Then write the runbook with names in the roles, not titles. The day a subpoena, a regulator, or a patient request arrives is the wrong day to learn that one administrator can approve a correction and she is on vacation.

## The Field List

A correction record should carry all of these, or it is not a correction — it is an edit with a story.

| Field | Why the record needs it |
|---|---|
| `supersedes` | ID of the entry being corrected. Without it, the correction does not attach. |
| `correction_type` | supersede, reverse, void, or retire — from a fixed list |
| `reason_code` | A controlled value, not free text. Free text cannot be aggregated or audited. |
| `author` | Named human who requested it, with role |
| `approved_by` | A second named human, different from `author` |
| `authority_reference` | Ticket, memo, or signed request that justifies the change |
| `occurred_at` | When the business event happened, not just when it was corrected |
| `workflow_version` | Version hash of the workflow that produced the correction |
| `evidence_ref` | Pointer to the supporting document, stored off-chain |

## Frequently Asked Questions

### Can a blockchain record be edited or deleted?
No. Entries are append-only, and an existing entry cannot be altered or removed. You correct a record by appending a new entry that supersedes, reverses, or voids the original; the original stays visible with a link to its correction.

### What is a compensating entry?
A matching opposite entry that cancels the original's effect while both stay in the record. It is the accounting convention — reversals rather than erased ledger lines — and it is the right pattern when the original moved money, inventory, or a count that must be undone.

### What is a tombstone record?
A small appended entry marking an off-chain payload as destroyed, with the date, the authority, and the reason. The proof that the record existed survives; the personal data does not. It is how a verified workflow satisfies a retention schedule without breaking the chain.

### Can a hash of personal data still be personal data?
Yes. Under EDPB Guidelines 02/2025 version 2.0, adopted 7 July 2026, hashed data may still be personal data where the hash can be linked back to a person. Treat a record-level hash as personal data until you can show it cannot be re-identified.

### Who should be allowed to correct a verified record?
Not the workflow's own service identity. A correction should require a named human requester, a second approver, a reason code, and an authority reference, and it should run through the same verified path as the original so the correction carries its own proof.

## Design for the Second Write

The question is not whether the record will need a correction. Panko's audits say it will. The question is whether the correction will be an event with an author, an approver, and a proof, or an administrator quietly editing a row and hoping nobody asks.

Companies that ship verifiable workflows are not the ones that never make mistakes. They are the ones that designed the second write before they needed it. That is what makes a record worth keeping, and what makes sovereign technology worth owning.

If you want the correction path designed alongside the workflow rather than after the first incident, start at [CRE workflow consulting](/AgenticRVR/cre-backend-consulting): triggers, capabilities, versioning, and the correction pattern your retention schedule actually requires. Future-proof your business by planning the second entry now.
