---
name: godam-account
description: Explain GoDAM plan, trial and usage limits in plain words, with the upgrade link. Use when a GoDAM tool returns a plan, subscription, storage, bandwidth, license or trial error, when the user asks about their GoDAM plan or usage, or before a large upload that may not fit.
---

# GoDAM account and limits

Never fail silently. When a GoDAM limit stops the work, say what happened in one sentence, give the upgrade link, and say what still works.

## Errors and what to say

| Error code | Say |
| --- | --- |
| `NoActiveSubscription` | "Your GoDAM plan isn't active, so I can't upload new media. You can reactivate it here: <upgrade link>." |
| `storage_limit` | "Your GoDAM storage is full. Upgrade here: <upgrade link>, or remove media you no longer need." |
| `bandwidth_limit` | "Your GoDAM bandwidth for this period is used up. Media you've already published keeps playing for now. Upgrade here: <upgrade link>." |
| `trial_expired` | "Your free GoDAM trial has ended. Your published media keeps playing during a grace period. Upgrade here to keep going: <upgrade link>." |
| `license` | "There's a problem with your GoDAM license. Check it here: <upgrade link>." |

Use the upgrade URL from the error or from the account status tool. Never invent a URL.

Account status comes from `get_account_overview`, `get_usage` and `get_bandwidth_usage`.

<!-- TODO: confirm the final error codes with the MCP server. -->

## Check before large uploads

Before uploading many files or a large video, check account status. If it won't fit, tell the user before you start, not halfway through.

## The free trial

Take trial details from the account status response, never from this file: report the days left and the quotas it returns. Don't promise a trial, its length or its quotas to a user unless account status shows them.

The planned trial for new accounts is 60 days with no card: 20 GB storage, 20 GB bandwidth and 20 minutes of AI transcription. Sign-up from the connect screen is not live yet.

When account status shows the trial is close to a limit or to its end, mention it once, in one line, with the upgrade link.

## Payment

Claude never takes payment. The upgrade link opens GoDAM checkout on godam.io. After paying, the user comes back to Claude; the connection stays the same and nothing needs reconnecting.
