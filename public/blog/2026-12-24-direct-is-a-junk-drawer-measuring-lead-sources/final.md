---
title: "Direct Is a Junk Drawer: Finding Out Where Your Leads Actually Came From"
date: "2026-12-24"
description: "Google's own definition of Direct traffic is a saved link or a typed URL, which is why the bucket swallows your truck lettering, your PDF proposals, and half your referrals. Here are the four counts you can actually resolve, and the six numbers worth putting on one page."
category: "Agentic Workflows"
author: "Agentic"
---
# Direct Is a Junk Drawer: Finding Out Where Your Leads Actually Came From

Every month the same email arrives. 1,140 sessions. 41 percent direct. Six form fills. The owner reads it, learns nothing, and closes it.

The report is not wrong. "Direct" is a category that means *we do not know*, and it has been quietly absorbing more of your traffic every year — the QR code on the truck, the link in your proposal PDF, the assistant someone asked for a recommendation on Tuesday night.

## What Direct Actually Means

Google's definition, from its own channel documentation: "Direct is the channel by which users arrive at your site/app via a saved link or by entering your URL" ([Default channel group, Analytics Help](https://support.google.com/analytics/answer/9756891)).

Read that as an inventory of everything that arrives without a referrer. A bookmark. A typed address. A link pasted into a text message. A QR code scanned in a parking lot. A PDF opened on a phone. The in-app browser inside Facebook or LinkedIn. None of it announces itself, so Analytics files the whole pile under Direct and the owner concludes the website does not work.

## Four Ways a Real Referrer Disappears

| Mechanism | What it looks like | The fix |
|---|---|---|
| An untagged link in the physical world | Proposal PDFs, email signatures, truck lettering, printed signage, a press mention | A tagged link per placement, so the source is stated rather than guessed |
| The referrer is stripped in transit | In-app browsers, mail clients, redirects across domains, http-to-https hops | Nothing inside Analytics fixes it. Put a tagged link where the click starts |
| Consent and blocking | A visitor declines analytics cookies, so the event carries no identifier | Consent mode and modeled data, subject to volume thresholds that most local businesses never reach |
| Machines and assistants | An answer engine sends a click with no campaign parameters to read | Now labeled by Google, and covered below |

The consent one is worth a second look, because the ceiling is high and nobody tells you. Google's behavioral modeling only switches on when a property sees at least 1,000 events per day with `analytics_storage='denied'` for seven days, and at least 1,000 daily users sending granted events on seven of the previous 28 days ([Behavioral modeling for consent mode](https://support.google.com/analytics/answer/11161109)). A six-truck contractor will not clear that bar. The missing sessions do not get modeled back. They just leave, and the month looks smaller than it was.

## The Counts You Can Resolve

| Surface | What it tells you | Where it lives and how long it lasts |
|---|---|---|
| Search queries | Impressions, clicks, and average position for the phrases people actually typed | Search Console; a rolling 16 months ([Queries report](https://support.google.com/analytics/answer/13682862)) |
| Map and profile | Profile views, calls, direction requests, website clicks | Business Profile performance, downloadable as a spreadsheet ([performance data](https://support.google.com/business/answer/9918094)) |
| The site | Sessions, source and medium, key events, form starts versus submissions | Your Analytics property, within its retention window |
| The conversation | Trade, county, timeline, what the buyer is comparing you against | One form field and the reply thread. The only one of the four that carries intent |

Three of those are counts of arrival. Only the fourth tells you why, which is why the qualifier question belongs in the form rather than in a later phone call.

## The Call Is the Lead You Cannot See

For most service businesses the phone is still the front door. The buyer sees the profile, taps the number, and never loads a page this month's report can count. Three ways to capture that, in order of effort.

Business Profile call data covers the calls placed from the profile itself, next to direction requests and website clicks, and it downloads as a spreadsheet ([performance data](https://support.google.com/business/answer/9918094)). It misses the buyer who found your name on a napkin.

A tracking number routes the calls that ring your phone through a number that logs them. Two cautions. Put the same number on the truck, the signage, and the profile — Google's representation guidelines ask that a business show up on its profile the way it shows up in the real world across signage and stationery, and a number that exists only on the website is a consistency problem you invented ([Guidelines for representing your business](https://support.google.com/business/answer/3038177)). And a tracking number proves a call happened, not that the call was a quote request.

The third method costs nothing and is the most reliable. Whoever answers asks how the caller heard about you, and the answer goes into the same sheet as the quote. "Saw the truck." "Neighbor's driveway." "No idea." That last one is the honest floor of your attribution, and it belongs in the report as its own row instead of being quietly redistributed.

## Name the Event After the Thing You Want

Google publishes a lead funnel as a set of recommended event names: `generate_lead` when someone submits a form or gives information offline, then `qualify_lead`, `disqualify_lead`, `working_lead`, and `close_convert_lead` as the office rules on it ([Recommended events](https://support.google.com/analytics/answer/9267735)). The Lead acquisition report is populated by those events and nothing else ([Lead acquisition report](https://support.google.com/analytics/answer/16376749)).

Most service websites send none of them. They send a page view, maybe a click on the phone number, and then the report sits empty while the owner decides analytics is a waste of a login.

The wiring is modest. Form submission fires `generate_lead` with the fields that define the lead. When the office rules on it, that ruling goes back into the property with a reason. When a site visit is booked, `working_lead`. The names matter because they are the ones Google's own reports already read; you are filling in a schema, not buying software.

## Define Qualified in One Sentence, Then Count It

Pick the sentence before you pick the dashboard. *A qualified quote request names a county we serve and a job inside ninety days.* Now the monthly number is qualified quotes, and the only two things that move it are the intake path and the proof on the page.

That definition changes what you build. Volume rewards the form that takes anything; a qualified count rewards the form that asks which county and which month, and the page that shows a license, a crew, and a job like the buyer's. It also makes a decision possible: a page that produces nine leads and zero qualified quotes is a page to rewrite, not a page to celebrate. [Where quote requests die](/AgenticRVR/blog/2026-11-12-intake-path-audit-quote-requests) is a cheaper audit than a redesign, and [what a buyer needs from the site before the call](/AgenticRVR/blog/2026-12-03-internal-sale-what-buyer-needs-from-your-website) is what the qualified count is really measuring.

## The Window Closes on Schedule

Every one of these systems deletes on a timer. A standard Analytics property retains user-level and event-level data for either two months or fourteen, and the setting also applies to key events ([Data retention](https://support.google.com/analytics/answer/7667196)). Search Console keeps a rolling 16 months. Business Profile hands you a downloadable report rather than an archive.

So the year-over-year comparison someone asks for in February is usually a comparison to a number nobody wrote down. The fix costs five minutes a month: export the three reports into one spreadsheet you own and keep it. That spreadsheet is how "traffic was up" becomes "quote requests from Oakland County doubled in March."

It is the same argument that makes a Local LLM attractive to a practice with client files: data on hardware you own does not expire on a timer somebody else set. Sovereign technology starts with numbers you can still read in year three.

## AI Assistants Became a Channel in May

On May 13, 2026, Google began labeling this traffic automatically: a matching referrer gets the medium `ai-assistant`, lands in an AI Assistant channel group, and carries the campaign value `(ai-assistant)` ([What's new in Google Analytics](https://support.google.com/analytics/answer/9164320)). The channel covers ChatGPT, Gemini, DeepSeek, Copilot, and Grok. It excludes Google's own AI Overviews and AI Mode, whose clicks count as Organic Search ([Default channel group](https://support.google.com/analytics/answer/9756891)) — a distinction worth knowing before you conclude that nobody arrives from an answer engine.

Two practical consequences. You cannot tag a click that starts inside a chatbot, so watch the channel rather than building a campaign for it. And if the channel shows sessions with no key events, the problem is the landing page those assistants chose, not the assistant.

## One Page, Six Numbers, Every Month

| Number | Where it comes from | The decision it drives |
|---|---|---|
| Impressions and clicks on county-level queries | Search Console | Whether to add a page or rewrite the one that is not ranking |
| Profile calls, direction requests, website clicks | Business Profile performance | Whether the profile is doing work the website should be doing |
| Qualified quote requests by source, with Direct as its own honest row | Analytics key event plus the office ruling | Whether the site is producing pipeline or just visits |
| Form starts versus submissions | Analytics events | Whether the form is where the buyer leaves |
| Share of sessions in Direct and Unassigned | Analytics | Whether the tagging is good enough to trust any other row |
| Quotes with no recorded source | Your own sheet | The scoreboard for the measurement itself |

If the last row is growing, the tagging is the job this quarter — not the traffic.

## Frequently Asked Questions

### What is direct traffic in Google Analytics?
Google defines it as traffic from a saved link or a URL typed into the address bar. In practice the bucket also collects anything that arrives without a referrer: QR codes, links in PDFs and email signatures, in-app browsers, and redirects that strip the source. It means the source could not be identified, not that the visit came from typing.

### How do I know if a lead came from an AI assistant?
Since May 13, 2026 Analytics assigns the medium `ai-assistant` and groups those sessions into an AI Assistant channel when the referrer matches ChatGPT, Gemini, DeepSeek, Copilot, or Grok. Clicks from Google's AI Overviews and AI Mode are counted as Organic Search instead, so check both places before you conclude the channel is empty.

### Why does my analytics data disappear after two months?
Because that is the default retention for user-level and event-level data in a standard Analytics property, and the setting is limited to two or fourteen months. Key event data follows the same timer. Search Console keeps 16 months and Business Profile performance is a downloadable report, so exporting monthly into a file you own is the only way to keep a longer history.

### Which events should I use to count a lead?
Use Google's recommended lead events rather than inventing names: `generate_lead` on submission, then `qualify_lead`, `disqualify_lead`, `working_lead`, and `close_convert_lead` as the office rules on it. Those exact names populate the Lead acquisition report; custom names leave it blank.

### Can I see traffic from Google's AI Overviews?
Not as AI traffic. Clicks from AI Overviews and AI Mode are reported inside Organic Search, according to Google's channel definitions. If you want to know what those visits are, read the query report for impressions and clicks on question-shaped searches and compare it with the Organic Search trend.

## The Report You Own

A rented dashboard answers a question you did not ask, on a calendar you did not pick, with a category called Direct that means *unknown*. The alternative is not a better tool. It is four counts you can defend, one sentence that defines a qualified quote, and a monthly export that outlives any retention setting.

That is what a professional web presence has to produce: not sessions, but a number the owner can act on. [A site that records its own leads](/AgenticRVR/digital-launchpad) — pages per service and county, a form that asks the qualifier, events named the way Google's reports already read them — turns the monthly email into a decision. Future-proof your business.
