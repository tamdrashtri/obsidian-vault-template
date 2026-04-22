---
categories:
  - "[[Projects]]"
  - "[[Handoffs]]"
  - "[[Freelance]]"
tags:
  - handoff
  - automation
  - linkedin
  - x
  - content
  - expandi
  - outbound
  - presales
status: active
type: handoff
project: "[[Project - Reqord Brian Engagement]]"
client: Brian Walsh
created: 2026-04-22
updated: 2026-04-22
reviewed: 2026-04-22
llmRole: synthesis
sources:
  - "[[Project - Reqord Brian Engagement]]"
  - "[[Handoff - Reqord Brian Engagement]]"
  - "[[2026-04-22 Call with Brian - GTM Role Shift]]"
  - "[[Consultation Prep - Antonio Mainolfi]]"
  - "[[Operating Instructions - Antonio Mainolfi LinkedIn Setup]]"
  - "[[Sales Navigator Filter Set - Antonio Mainolfi]]"
supersedes: "[[Handoff - Reqord Brian Engagement]]"
---

# Handoff - Reqord Brian Engagement Complete

> [!info] Purpose
> This is the current master handoff for Brian Walsh / Reqord as of April 22, 2026. It replaces the earlier handoff as the canonical note to use first. Another AI should be able to pick this up cold and understand the client, the product, the systems, what is actually live, what is only planned, what broke, what was verified, what messages were drafted, and what to do next.

> [!important] 2026-04-22 update — read this first
> Scope of engagement changed on a live call. Read [[2026-04-22 Call with Brian - GTM Role Shift]] before anything else in this doc. Summary below.

Related:
- [[2026-04-22 Call with Brian - GTM Role Shift]]
- [[Project - Reqord Brian Engagement]]
- [[Handoff - Reqord Brian Engagement]]
- [[SOP - Reqord Live System Verification]]
- [[SOP - Reqord Expandi Pilot Setup]]

## 2026-04-22 Update — Role Shift and Confirmed Status

### Role change

Brian explicitly promoted Tim from implementer to **GTM lead / lieutenant** on the Apr 22 call.

- Tim owns GTM strategy and coordination
- Chloe reports into Tim for content; Addie reports into Tim for design
- Brian keeps his personal LinkedIn posting; gives Tim access to X accounts
- Weekly Tuesday 1:1 Tim ↔ Brian (1 hour booked — Brian's rule: book long, end early)
- Friday pre-meeting email from Tim: thinking + Tuesday agenda + questions Brian needs to answer
- Monthly group meeting with Chloe and Addie

### Brian's working requirements (load-bearing)

- Has ADHD. Cannot track unstructured threads. Needs locked times, agenda in the invite, questions pre-listed
- Prefers truthful founder voice over AI-polished posts. Actively frustrated by the ChatGPT-LinkedIn trend
- Tool-agnostic and cost-sensitive: "I really don't give a fuck what the tool is." Do not over-invest in paid tools before the cadence is proven
- Wants constructive criticism, not "looks great." Call out what is broken, name it, propose fixes
- Wants analytics that connect topic type → engagement (heatmap style), not raw counts

### Confirmed status changes to this handoff

- Engagement monitor: Brian confirmed live ~2-week outage (`Sheet1` stale since `2026-03-29`). Apify credits restored. Tim committed to re-deploy to production. Deployment visibility still the next blocker until verified
- Content posting via Buffer: **confirmed broken** on the call. Buffer queue is empty. Chloe has not operationalized the calendar. Status escalated — Brian emailed her directly, expects Tim to step in
- Strategic emphasis shift: LinkedIn is now the primary channel. X is de-prioritized (Brian: "all garbage"). Reddit kept as Brian's personal engagement surface
- Website is live and the lead form → Salesforce CRM path was tested end-to-end on the call. Outstanding visual fixes queued with Addie (see meeting log)
- Salesforce security review: bumped back to queue, ~4-6 more weeks expected. Cannot fully sell yet

### Open strategic items added on this call

- **Retainer conversation with Brian.** The engagement is on Upwork hourly ($15/hr per [[References/Brian Walsh]]). Scope has grown well past that — Tim is now running GTM across a multi-person team. Tim plans to propose a retainer structure. Timing: raise it once the Friday email + Tuesday meeting have landed the new cadence, so the retainer conversation is anchored in expanded scope, not a billing complaint
- LinkedIn outreach tool: Expandi per [[SOP - Reqord Expandi Pilot Setup]] vs. a cheaper alternative — needs resolution in Tuesday meeting given Brian's cost-sensitivity
- How to handle Chloe if she continues to under-deliver — role clarification or replace
- Zen mode account: Brian has it, verification code received in call, Tim still needs to complete the account install step and test

### Immediate Tim commitments

1. Friday — send Brian initial GTM strategy email + Tuesday agenda
2. Re-deploy engagement monitor, verify new rows land in `Sheet1`
3. Test Zen mode with Brian's account
4. Competitor website research (ref: `usegif.com`) before giving deeper website feedback
5. Get X account credentials from Brian
6. Tuesday — deliver comprehensive GTM plan

## Executive Summary

Brian Walsh is the founder of Reqord, a Salesforce-native presales / discovery intelligence platform. The engagement is not a generic social-media retainer. It is a founder-led demand-generation and category-building system across:

- inbound engagement monitoring
- founder thought leadership and posting
- prospect discovery and list building
- a proposed LinkedIn outbound layer for Brian's personal profile

The original handoff said the engagement bot was live and the content system was ready but blocked on Brian. That was directionally true at the time, but the current truth is more nuanced:

- the Google Sheet is live and reachable
- the X Discovery tab is live and has continued to receive Brian review input
- the engagement feed in `Sheet1` has not received any new rows since `March 29, 2026 2:02 PM ET`
- Apify was over cap when checked earlier in April, which likely caused or contributed to the stall
- on `April 22, 2026`, Apify had reset to a fresh billing cycle with `$0` usage, but the sheet was still stale
- the current Modal CLI session does **not** show any `reqord-*` app or secret, only unrelated `ugc-*` assets, so deployment visibility is currently broken from this machine
- the content / outbound expansion work exists in local planning and code, but the live sheet still only has `Sheet1`, `Workflow`, and `X Discovery`
- there is **no** live `Content Queue` tab in the current production sheet

The most important correction for the next AI is this:

- do **not** assume the engagement bot is currently healthy just because the old note says "LIVE"
- treat the monitor as **stalled until proven otherwise**
- treat Expandi as a new phase proposal, not something Brian already approved or started

## Current Truth

### Client and product

- **Client**: Brian Walsh
- **Company**: Reqord
- **Category**: Discovery Intelligence
- **Core pain**: SE teams lose discovery context, handoffs degrade, and unstructured data stays unstructured
- **Positioning**: Gong records it. Reqord structures it. Complementary, not direct replacement

### Communication rules

- Brian prefers casual, direct communication
- messages from Tim should be all lowercase, no emoji, no em dashes
- do not blame Brian in updates
- Brian prefers Google Sheets / docs as surfaces more than long message threads
- never pitch Reqord in Brian's personal replies

### What is actually live vs planned

| System | Status | Current truth |
|---|---|---|
| Engagement monitor | Stalled / unverified | `Sheet1` last write is `March 29, 2026 2:02 PM ET` |
| Google Sheet review surface | Live | Reachable and readable |
| X Discovery pipeline | Live enough to use | 123 records, 31 Brian-approved, 11 Reqord-approved as of Apr 22 |
| LinkedIn content strategy | Designed | Chloe's calendar exists, but posting system is not fully operationalized |
| X rewrite strategy | Designed | Rules and cadence defined, but depends on posting flow and Brian approvals |
| Content Queue / publisher / tracker | Planned, not live | No `Content Queue` tab in the production sheet |
| Expandi outbound layer | Proposed | Research complete, rollout not started |

## Verified Live Findings

These were re-verified on `April 22, 2026`.

### Google Sheet

- Spreadsheet title: `Reqord Engagement`
- Current tabs:
  - `Sheet1`
  - `Workflow`
  - `X Discovery`
- `Sheet1` non-empty rows: `159`
- New rows are inserted at the **top**, not the bottom
- Top rows still show `March 29, 2026`
- Parsed max date in `Sheet1`: `2026-03-29 14:02 ET`

This means the monitor has not visibly written fresh opportunities for more than three weeks, even after the new Apify billing cycle started.

### X Discovery current counts

- Total records: `123`
- `Brian Approved = Y`: `31`
- `Reqord Approved = Y`: `11`

This matters because it proves the sheet itself is still valid and usable, and Brian has likely done at least some review activity after the older handoff counts.

### Apify

Earlier in April, Apify usage was over the account cap. On `April 22, 2026`, the billing cycle had rolled over:

- Account username: `lovable_heron`
- Account email: `info@reqord.ai`
- Plan: `STARTER`
- New cycle start: `2026-04-22T00:00:00.000Z`
- New cycle end: `2026-05-21T23:59:59.999Z`
- Current usage: `$0`
- Plan cap: `$50`

Interpretation:

- the earlier "Apify is out of credits" explanation was true when checked during the previous billing cycle
- as of April 22, the cap has reset
- since the sheet is still stale, credits alone are **no longer** sufficient to explain the outage
- current best guess is: **deployment visibility / execution path is the next blocker**

### Modal visibility

From the current machine / auth context:

- `modal app list` only showed an unrelated `ugc-video-*` app
- `modal secret list` only showed an unrelated `ugc-pipeline-secrets`
- no `reqord-*` app or secret was visible

Interpretation:

- the current Modal auth context is probably not the workspace / account where Reqord was deployed
- do not assume the monitor is down because the code is bad
- first confirm the correct Modal workspace, ownership, and secrets before changing runtime code again

### OpenRouter / Resend / X creds

- OpenRouter auth works from this machine
- Resend API key is not available locally in a directly usable way for read-only verification
- X posting credentials are not locally available

Interpretation:

- scoring can likely work if the runtime has the right secret
- email delivery and X publisher verification are still blocked by missing live-secret visibility

## Systems Inventory

## 1. Engagement bot

### Intended architecture

```text
Reddit + Twitter/X influencers + LinkedIn public search
→ pre-filter
→ dedup
→ score and draft
→ Sheet1 write
→ email notification
```

### Current repo

Path:

`~/Documents/02_Projects/Automation/reqord-engagement/`

Important files:

- `monitor.py`
- `scout_influencers.py`
- `score_tal.py`
- `generate_posts.py`
- `post_publisher.py`
- `track_engagement.py`
- `HANDOFF.md`
- `DEPLOY.md`
- `HOW_IT_WORKS.md`

### Local repo quality pass completed

During this engagement context review, the repo was cleaned up and verified:

- unit tests pass
- syntax compilation passes
- `ruff` passes
- `pyright` passes
- docs were aligned to the current scheduling and flow
- `.gitignore` was fixed
- `tweepy` was added to dependencies because the publisher / tracker scripts require it

Important nuance:

- the repo is locally healthier than before
- but there are still many untracked local files
- do not confuse "repo tests pass" with "the live deployment is healthy"

## 2. X Discovery pipeline

This is the most stable part of the system right now.

Purpose:

- discover accounts worth watching
- let Brian explicitly approve who matters
- let the engagement bot consume only approved people instead of hardcoded seeds

What worked:

- sheet-driven approvals are the correct design
- no-code control for Brian is much better than hardcoded influencer lists
- the added `Reqord Approved` concept is useful because it separates personal engagement from brand-adjacent monitoring

What to preserve:

- keep the sheet as the source of truth
- do not reintroduce hardcoded influencer lists

## 3. Content posting system

This exists more as a strategy and partial local implementation than a fully deployed live system.

What exists:

- Chloe's content calendar
- LinkedIn / X sequencing rules
- local scripts for content generation and posting
- posting logic in repo

What does **not** exist in the live sheet:

- `Content Queue`

Implication:

- do not claim the outbound content pipeline is running live yet
- treat it as designed / partially implemented, not operationalized

## 4. Proposed LinkedIn outbound layer via Expandi

This was researched after checking the Antonio project because Antonio's setup offered the cleanest comparable pattern.

Correct framing for Brian:

- not "let's build a custom bot"
- not "let's blast LinkedIn"
- but: "let's add a safe founder-led outbound layer to Brian's personal profile"

Recommended Phase 1:

- `Sales Navigator + Expandi`
- one audience first
- one campaign first
- conservative warm-up
- manual reply handling

First audience recommendation:

- VP / Director / Head of Sales Engineering
- presales leaders
- SE managers
- B2B SaaS teams with meaningful discovery / handoff complexity
- ideally Salesforce-heavy or adjacent workflows

Why this helps Reqord:

- adds proactive pipeline on top of content and engagement monitoring
- pressure-tests the `Discovery Intelligence` story in live conversations
- gets Brian into direct conversations with the exact people who feel the pain Reqord solves
- preserves premium trust because the human still owns replies and closing

Critical rule:

- automate the repetitive top-of-funnel layer
- keep replies, qualification, and conversion manual

## Mistakes, surprises, and corrections

### 1. The old handoff overstated current health

The old note said the engagement bot was live. That was historically true, but operationally stale.

Correction:

- always verify the production sheet and external systems before repeating that claim

### 2. Apify was a real blocker, but not the whole story

Earlier in April the account was indeed over cap. That explained the stall at that moment.

But after the cycle reset on April 22:

- usage went back to `$0`
- the sheet was still stale

Correction:

- the problem is now bigger than credits alone
- next AI should investigate deployment visibility and runtime ownership, not just tell Brian to top up credits again

### 3. Looking at the bottom of the sheet is misleading

Because the bot inserts new rows at row 2:

- newest rows are at the top
- oldest rows are lower down

Correction:

- when verifying live health, always inspect top rows and parse the max date

### 4. Modal visibility is currently broken from this machine

The current CLI session does not show Reqord apps or secrets.

Correction:

- first confirm the right Modal account / workspace
- do not redeploy blindly from the wrong auth context

### 5. "software setup" is the wrong sales framing

This was the key Antonio lesson and applies here too.

Wrong framing:

- "i'm setting up a tool"

Right framing:

- "i'm building Brian's lead engine using proven infrastructure where repetition is safe and keeping the high-value human parts manual"

### 6. Content strategy and content operations are not the same

The strategy work exists. The fully live operating surface does not.

Correction:

- treat content posting as designed / pending setup
- do not oversell live automation until the `Content Queue`, credentials, and workflows actually exist in production

## Lessons and heuristics for the next AI

- verify live state first, narrative second
- separate "repo health" from "production health"
- sheet-driven controls are better than code-driven controls for Brian
- Brian's personal profile is the engine. The company page is secondary
- never pitch Reqord in Brian's personal first-touch voice
- if outbound is added, keep it founder-led and premium, not scaled like generic SDR spam
- one audience first, one campaign first, one message angle first
- when the system is unclear, write down exact IDs, tabs, accounts, and command outputs immediately

## Reproducible SOPs

Use these notes for repeatable work:

- [[SOP - Reqord Live System Verification]]
- [[SOP - Reqord Expandi Pilot Setup]]

## Messages and client-facing positioning

Two key client-facing messaging directions were prepared during this work:

### A. Short outage update

The short version drafted for Brian was:

- apify was out of credits
- monitoring stalled
- cheaper alternatives were being explored
- expectation set for `1-2 days`

Important update:

- that message matched the earlier live facts
- as of April 22, the new handoff should **not** stop at "Apify is out of credits"
- current internal truth is now: **Apify reset, but the monitor still appears stalled**

### B. Expandi proposal framing

Correct positioning:

- a safe LinkedIn outbound layer for Brian's personal profile
- not mass outreach
- not a custom bot promise
- not company-page automation

## Priority next steps

### 1. Find the correct Modal workspace / deployment owner

This is now the highest-priority operational blocker.

Goal:

- identify where the Reqord deployment actually lives
- confirm the right app name, secret names, and runtime access

### 2. Re-run a live monitor health check once deployment visibility is restored

Goal:

- confirm whether the cron is firing
- confirm whether new rows land in `Sheet1`
- confirm whether emails still send

### 3. Send Brian an updated internal-facing explanation only after the root cause is confirmed

Avoid confidently repeating the older credits-only explanation unless you re-check the billing state first.

### 4. Decide whether to move forward with Expandi Phase 1

If yes:

- define first ICP
- prepare Sales Navigator search
- define one safe campaign
- keep replies manual

### 5. Keep Airscale enrichment as a separate waiting thread

That work is useful, but it is not the main operational blocker right now.

## Todoist alignment

Todoist should reflect the new truth:

- context task must say the bot is stalled, not simply "live 3x/day"
- tasks should exist for:
  - Modal workspace / secret visibility
  - live monitor recovery check
  - Expandi pilot planning
  - Airscale still waiting on Brian

## Key references and IDs

### Sheets / docs

- Engagement sheet: `1f_Lf1GXky-gLF77p9d9n68LN3eYYLQPzgUQ_AoFK9js`
- Chloe content sheet: `1VfIUzGWtQ6OJavJCdGglSKbLJ6v6iWrDx1P-WdohO74`
- Weekly update doc: `1xpyMCx1aL3IhLHQ0RNHoXHoO5nmWDIIeyVnE60Z8yFA`

### Repo / local paths

- Code repo: `~/Documents/02_Projects/Automation/reqord-engagement/`
- Vault project note: [[Project - Reqord Brian Engagement]]
- Old handoff: [[Handoff - Reqord Brian Engagement]]

### External tooling notes

- Apify account email: `info@reqord.ai`
- Current visible Modal context from this machine does **not** show Reqord assets
- Expandi research used the official help center for warm-up, limits, campaign builder, weekly stats, and IP/proxy behavior

## Final guidance to the next AI

Read in this order:

1. [[2026-04-22 Call with Brian - GTM Role Shift]] — the scope of the engagement changed on this call; everything downstream depends on it
2. The `2026-04-22 Update` section at the top of this handoff
3. [[SOP - Reqord Live System Verification]]
4. verify current production truth again if the date has changed
5. only then decide whether the next move is recovery, reporting, or outbound expansion

Do not start by "improving the code" unless you have first confirmed the live runtime is actually using the code you are looking at.

Do not treat this engagement as a narrow automation build anymore. Tim is the GTM lead. Coordination, cadence, and strategic decisions are now in scope — not just scripts and sheets.
