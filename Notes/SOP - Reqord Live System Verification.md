---
categories:
  - "[[Projects]]"
type: guide
project: "[[Project - Reqord Brian Engagement]]"
client: Brian Walsh
created: 2026-04-22
updated: 2026-04-22
tags:
  - sop
  - reqord
  - verification
  - operations
---

# SOP - Reqord Live System Verification

## Purpose

Use this SOP whenever you need to determine whether the Reqord live system is actually healthy.

Do this **before** telling Brian the bot is live, broken, or fixed.

## Inputs

- local repo: `~/Documents/02_Projects/Automation/reqord-engagement/`
- local `.env` with:
  - `APIFY_API_TOKEN`
  - `GOOGLE_CREDENTIALS_JSON`
  - `GOOGLE_SHEETS_ID`
- current Modal CLI auth

## Verification checklist

### 1. Check Apify billing state

Confirm:

- account email
- current billing cycle
- current usage
- plan cap

Reason:

- earlier failures were at least partly caused by Apify hitting its cap
- after a cycle reset, the same explanation may no longer be true

## 2. Check actor reachability

Confirm the current code's actors still exist:

- `data-slayer/twitter-search`
- `apimaestro/linkedin-posts-search-scraper-no-cookies`

If either is gone, runtime recovery will require actor replacement.

## 3. Check the Google Sheet

Open the production spreadsheet and inspect:

- title
- tab list
- `Sheet1`
- `X Discovery`
- `Workflow`

Important:

- new engagement rows are inserted at the **top**
- do **not** judge freshness from the bottom rows

Capture:

- `Sheet1` max timestamp
- top 3 rows
- count of non-empty rows
- current X Discovery counts:
  - total
  - Brian Approved
  - Reqord Approved

## 4. Check whether `Content Queue` exists

If the tab does not exist:

- the content generator / publisher / tracker are not live in production

## 5. Check Modal visibility

Run:

- `modal app list`
- `modal secret list`

Confirm whether the current auth context actually exposes Reqord assets.

If the CLI only shows unrelated apps / secrets:

- do **not** redeploy blindly
- find the correct workspace or deployment owner first

## 6. Check OpenRouter and local runtime prerequisites

Confirm whether:

- `OPENROUTER_API_KEY` is available
- Resend is locally verifiable or not
- X publisher credentials exist or not

This helps separate:

- bot recovery
- email delivery verification
- posting-system verification

## 7. Write a short state summary

Use this structure:

- what is live
- what is stale
- what was verified today
- what is still unknown
- next recommended action

## Done criteria

You should be able to answer all five of these questions clearly:

1. Is Apify currently capped or reset?
2. When did `Sheet1` last receive a new row?
3. Are the current actor IDs still valid?
4. Can the current machine see the correct Modal deployment?
5. Is the content posting system live or only planned?

## Common pitfalls

- assuming the old handoff is current
- checking the bottom of `Sheet1` instead of the top
- treating "repo tests pass" as proof that production is healthy
- repeating "Apify is out of credits" without checking the current cycle
- forgetting that missing Modal visibility may be an auth-context issue, not a code issue
