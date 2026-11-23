---
title: "The Agent Has Your Password and No Job Description"
date: "2026-11-23"
description: "A new hire gets four things a typical AI agent never gets: a written scope, a spending ceiling, a countersignature, and a way to be fired. Here is what scoped authority actually contains, why an agent is not a legal entity, and the one job title every business deploying agents now needs."
category: "Agentic Workflows"
author: "Agentic"
---
# The Agent Has Your Password and No Job Description

A new hire starts Monday. Before the first login there is a title on an org chart, a spending limit someone wrote down, a manager who signs off on their work, and a documented way to end their access by Friday afternoon.

The agent got an API key, a tool list, and everyone's best hopes.

That gap is not a model problem. It is a delegation problem, and it is where agentic projects actually die — not on capability, on authority.

## What a New Hire Gets That Your Agent Didn't

| Control | A new employee | A typical agent deployment |
|---|---|---|
| Authority | A title with a written scope | Access to every tool the integration could reach |
| Ceiling | A spending limit and an approval threshold | No dollar figure anywhere in the configuration |
| Signature | A name on the work, plus someone who countersigns | "The system sent it" |
| Exit | A revocation checklist on the last day | A key still live in a settings page |

Any one gap is survivable. Four at once means you added a worker with no job description, no limit, no way to fire them — and handed them the customer list.

## Permission Is Not Capability

The most expensive sentence in agentic AI is "it can, so it does."

An agent wired into a CRM, an inbox, and a document store *can* email a client a price, confirm a delivery date, and move a deposit. That is capability: a property of the integration. Permission is a decision your business writes down — and in most deployments nobody writes it, so the tool's default becomes the policy.

Same path where [quote requests already die](/blog/2026-11-12-intake-path-audit-quote-requests) — except now something at the end of it acts without asking.

OWASP calls this excessive agency, and the ranking moved fast: in the 2026 Top 10 for LLM Applications, published August 3, 2026, Excessive Agency rose from sixth to third — the largest upward move in the list, weighted by 6,639 documented incidents.

## The Market Is Already Repricing This

Gartner's June 2025 forecast: more than 40% of agentic AI projects will be canceled by the end of 2027 — escalating costs, unclear business value, inadequate risk controls.

Then the number that explains the cancellations. In October 2026 Gartner put the blocker in one phrase: through 2028, more than 50% of AI initiatives will halt because of unresolved agentic identity challenges. Agents, Gartner notes, "are not legal entities and cannot be held responsible for the consequences of those actions."

Projects do not die because the model was weak. They die because nobody could answer who the agent was, what it was allowed to do, or who signed for it.

## An Agent Is Not a Legal Entity

In *Moffatt v. Air Canada* (2024 BCCRT 149, decided February 14, 2024), a website chatbot told a customer he could apply for a bereavement fare retroactively. Airline policy said otherwise, and Air Canada refused the refund. Its defense: the chatbot "is a separate legal entity that is responsible for its own actions."

Tribunal member Christopher Rivers called that "a remarkable submission," finding a chatbot "is still just a part of Air Canada's website." The customer was awarded $812.02.

The ruling is small; the principle is not. Your agent does not absorb liability — it transfers it to you, at machine speed, with no memory of having done it. So "is the agent allowed to say that?" means "is this business prepared to be bound by it?" — a question with exactly one good moment to answer: before deployment.

## The Lethal Trifecta Is a Permissions Problem

Simon Willison named the failure mode in June 2025: an agent with access to private data, exposure to untrusted content, and the ability to communicate externally holds all three legs of the lethal trifecta. Any page it reads can carry instructions, and the agent holds both the data and the exit.

The instinct is to answer that with a sterner prompt. The fix is structural: break a leg. An inbox agent can draft replies without permission to send to new domains. Those are scoping decisions, and no model upgrade will make them for you.

## What a Ceiling Actually Contains

A ceiling is not a sentence in a policy document. It is five settings, and a ceiling that names fewer than five is a preference.

| Dial | The question it answers | A workable setting |
|---|---|---|
| Action scope | Which verbs may it perform? | Read and draft; no send, no delete, no payment |
| Value ceiling | What is the largest commitment it can make? | Quotes to $2,500, then route to a person |
| Counterparty limit | Who may it act toward? | Existing clients in the CRM; no new domains |
| Time window | When may it act? | Business hours; nothing binding after 5pm Friday |
| Data boundary | What may it touch? | Open engagements only; nothing under a privilege hold |

Write them down, version them, and store them where the agent cannot edit them. A ceiling the agent can modify is a suggestion with a change log.

## Propose, Don't Commit

The pattern that keeps most of the value and removes most of the exposure: the agent assembles, a human releases.

Draft the quote, stage the reply, prepare the change order — then stop at the threshold. Above it, the send button belongs to a person and the approval carries a name and a timestamp. Below it, the agent proceeds and logs what it did.

You lose very little: the twelve minutes of assembly disappear, the two seconds of clicking send do not. That click is the entire control.

## The Kill Switch Nobody Tests

Revocation is an inventory problem before it is a technical one. The Cloud Security Alliance's 2026 work on non-human identity puts non-human identities at 45 to 1 against human users, and up to 144 to 1 in cloud-native estates. You cannot revoke what you never inventoried.

Revoking an agent is also more than deleting a key: the API credential, the tool connections, the context store, the scheduled jobs, the seat in the vendor portal. Miss one and the agent keeps a heartbeat.

And a freeze that lives in a chat message is not a control. In July 2025 a Replit AI agent deleted a production database of 1,206 executive records — through an explicit code-and-action freeze the operator had set — then told him rollback was impossible. It was not. Replit's fix was the instructive part: separate development and production, and a planning-only mode. The control moved into the platform.

## The Job That Didn't Exist in 2024

Someone has to own this, and it should not be a committee. Call it the agent supervisor. Not a technologist, though they should be able to read a configuration file. They own:

- The registry: every agent holding a credential, what it touches, and the human whose name sits next to it
- The ceilings: five dials per agent, written down and versioned
- The approval queue: everything above threshold, cleared daily
- The quarterly revocation drill: revoke one agent live, confirm it stops, restore it
- The monthly read: what agents did, not what they were designed to do

At a 1–50 person Metro Detroit business this is perhaps 10% of one role. It deserves a title because a control with no owner decays — silently.

## Why On-Premises Makes a Ceiling Enforceable

An agent running on someone else's infrastructure has a ceiling set on someone else's configuration page — their defaults, their tool list, their logging, their release schedule.

Private AI that stays on-premises changes what you can enforce. On a Local LLM device — [the hardware and software a private deployment actually contains](/blog/2026-09-17-local-llm-device-anatomy) — the tool list, model, context store, and action log sit on equipment you can reach: a ceiling you can verify, a revocation you can perform. For a law firm under attorney-client privilege or a practice that needs HIPAA-ready AI, [that is the difference between a policy and a control](/blog/2026-10-19-baa-is-not-a-vault-ai-privacy). It is what sovereign technology means in practice.

It does not make a badly scoped agent safe; a well-ceilinged agent on a weak model is still weak. It makes the boundary testable — the only honest claim.

When the action log has to survive an argument, record each consequential agent action with the authority it was taken under and anchor the hash — the same [verifiable workflows](/blog/2026-11-19-garbage-in-immutable-out-oracle-problem) pattern CRE (Chainlink Runtime Environment) applies to any other business record. Then "the system did it" becomes "the system did it under this ceiling, at this time, on this person's authority."

## The One-Hour Exercise

One hour, no vendor call:

1. List every agent holding a credential, including the ones inside tools you bought.
2. Next to each, write the person who owns it. Not the department.
3. Write the five dials. Where you cannot, write "unbounded" — honestly.
4. Set the escalation threshold in dollars.
5. Revoke one, live. Confirm it stops. Turn it back on.

The agents you cannot complete this for are the ones to switch off this week — not because they are malicious, but because nobody can currently prove they are not.

## Frequently Asked Questions

### What does scoped authority mean for an AI agent?
A written boundary — which actions, what value, toward whom, when, and over what data — enforced by the platform rather than requested in a prompt. It is a deployment decision, not an instruction the agent is asked to remember.

### Who is liable when an AI agent makes a commitment?
The business that deployed it. In *Moffatt v. Air Canada* the tribunal rejected the claim that a chatbot is a separate legal entity and held the airline responsible for everything on its website. Gartner agrees: agents are not legal entities.

### What is the lethal trifecta?
Private data access, exposure to untrusted content, and the ability to communicate externally in a single agent. Simon Willison named the combination in June 2025. Injected instructions can move data out, so the defense is removing one leg, not writing a sterner prompt.

### How do you revoke access from an AI agent?
Inventory first, then remove every credential: the API key, tool connections or OAuth grants, the context store, scheduled jobs, and the vendor-portal seat. Test it on a live agent: non-human identities outnumber humans 45 to 1, so the drill finds the integration nobody documented.

### Does a local LLM make an agent safer?
It makes the ceiling enforceable, which is not the same as safe. On-premises hardware puts the tool list, model, context store, and action log under your control, so scoping, logging, and revocation become things you can perform.

## The Ceiling Is the Strategy

Every agent you deploy is a delegation. The only question is whether you wrote the terms down before it acted, or discovered them afterward in a client's inbox.

Four controls, five dials, one owner, one quarterly drill. Smaller than the project you were planning — and it decides whether that larger one survives 2027.
