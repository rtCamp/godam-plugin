---
name: godam-docs
description: Answer questions about GoDAM's APIs, SDK, MCP server, player and WordPress plugin from GoDAM's documentation. Use when writing code that calls GoDAM directly, or when the user asks how GoDAM works. For building media into a page, prefer godam-video, godam-media and godam-upload.
---

# GoDAM docs

Answer from GoDAM's published documentation, not memory. GoDAM's APIs change; quote the doc you used and link it.

## Where to look

| Topic | Source |
| --- | --- |
| GoDAM product, plans, setup | https://godam.io |
| JavaScript SDK | `@rtcamp/godam-sdk` on npm |
| WordPress plugin | https://github.com/rtCamp/godam |

<!-- TODO: publish an llms.txt on the GoDAM docs site and point this skill at it, split by product (Central/API, SDK, player, WordPress). -->

## Rules

- Prefer the MCP tools over raw API calls when a tool exists: they handle sign-in and the organization for you.
- Never ask the user to paste an API key into chat. For automated jobs (CI), point them to the `GODAM_API_KEY` environment variable.
- If the docs don't answer the question, say so and point to support instead of guessing.
