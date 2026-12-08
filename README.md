# GoDAM plugin for Claude

Put videos, audio and images on any page Claude builds. Hand Claude your media and ask for a landing page, portfolio, course page or blog post. Claude uploads the files to [GoDAM](https://godam.io), waits for processing and embeds fast, ad-free adaptive playback from the GoDAM CDN.

No manual uploads, no copied links, no embed code.

> **Status:** early scaffold (v0.1.0). The upload flow depends on tools still being added to the GoDAM MCP server. See [Status](#status).

## What you can ask

- "Build a landing page for our new course, with this intro video at the top."
- "Make a portfolio site using the photos in this folder."
- "Add our podcast's latest episode to the blog post, with a player."
- "Use our product demo video on the pricing page."

## What's included

| Part | What it does |
| --- | --- |
| `mcp.json` | Connects Claude to the GoDAM MCP server at `https://mcp.godam.io/mcp`, with OAuth sign-in. |
| `skills/godam-video` | Builds video into a page: picks adaptive (HLS) or progressive delivery, embeds the player, handles processing time. |
| `skills/godam-media` | Images and audio: responsive images and audio/podcast players. |
| `skills/godam-upload` | Gets files into GoDAM: local files, public links, or assets already in your library. |
| `skills/godam-account` | Explains plan limits in plain words and gives the upgrade link. |
| `skills/godam-docs` | Answers GoDAM API, SDK and player questions from the GoDAM docs. |

## Getting started

1. Install the plugin.
2. On first use, Claude asks you to connect GoDAM. Sign in with your existing GoDAM account, pick your organization and approve access.
3. Ask Claude to build something with your media.

**New to GoDAM?** Creating an account from the connect screen, with a free 60-day trial and no card (20 GB storage, 20 GB bandwidth, 20 minutes of AI transcription), is in review in rtCamp/godam-core#2156. Until it ships, create your account on [godam.io](https://godam.io) first. Upgrades happen on godam.io; there is nothing to reconnect.

### Install in Claude Code (development)

```bash
claude --plugin-dir /path/to/godam-plugin
```

## Status

| Capability | Status |
| --- | --- |
| OAuth sign-in to `mcp.godam.io` | Live |
| Find and reuse library assets (`search_media`, `list_media`) | Live |
| Upload local files (`create_upload`) | In review: rtCamp/godam-central-mcp#36 |
| Single-use upload tokens, replace a file, import from a link, `get_embed`, subtitles, chapters, posters, responsive images | In review: rtCamp/godam-central-mcp#38, needs rtCamp/godam-core#2156 |
| Sign-up and trial inside the connect flow | In review: rtCamp/godam-core#2156 |

## Support

- Website: [godam.io](https://godam.io)
- Issues: [github.com/rtCamp/godam-plugin/issues](https://github.com/rtCamp/godam-plugin/issues)
- Privacy: [godam.io/privacy-policy](https://godam.io/privacy-policy/)

## License

[MIT](LICENSE)
