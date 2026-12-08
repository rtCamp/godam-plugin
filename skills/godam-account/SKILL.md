---
name: godam-account
description: Explain GoDAM plan, trial and usage limits in plain words, with the upgrade link. Use when a GoDAM tool returns a plan, subscription, storage, bandwidth, license or trial error, when the user asks about their GoDAM plan or usage, or before a large upload that may not fit.
---

# GoDAM account and limits

Never fail silently. When a GoDAM limit stops the work, say what happened in one sentence, give the upgrade link, and say what still works.

## Errors and what to say

GoDAM's limit errors say what ran out and carry the upgrade link. Pass that on in plain words: what stopped, the link, and what still works.

| Limit | Say, roughly |
| --- | --- |
| Inactive subscription | "Your GoDAM plan isn't active, so I can't add new media. You can reactivate it here: <upgrade link>." |
| Storage full | "Your GoDAM storage is full. Upgrade here: <upgrade link>, or remove media you no longer need." |
| Transcription minutes used up | "You've used this plan's transcription minutes, so I've left subtitles off. Upgrade here: <upgrade link>." |
| Trial ended | "Your free GoDAM trial has ended. Upgrade here to keep going: <upgrade link>." |
| License inactive | "There's a problem with your GoDAM license. Check it here: <upgrade link>." |

Use the upgrade link from the error or from `get_account_overview`. Never invent a URL.

## Where account status comes from

- `get_account_overview`: any member can call it. It returns the subscription, storage and bandwidth use, `subscription.is_trial`, `subscription.trial_days_left` and `upgrade_url`.
- `get_bandwidth_usage`: bandwidth, storage and transcription use against the plan's limits.
- `get_usage`: the same plus license status, for Owners, Admins and Managers only.

## Check before large uploads

Before uploading many files or a large video, check account status. If it won't fit, tell the user before you start, not halfway through.

## The free trial

Take trial details from `get_account_overview`, never from this file: report the days left and the limits it returns. Don't promise a trial, its length or its limits unless account status shows them.

When account status shows the trial is close to a limit or to its end, mention it once, in one line, with the upgrade link.

## Payment

Claude never takes payment. The upgrade link opens GoDAM checkout on godam.io. After paying, the user comes back to Claude; the connection stays the same and nothing needs reconnecting.
