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

## What the plugin sends, and where

The plugin has no code of its own: no scripts, hooks or local servers. It holds instructions for Claude (the skills) and the address of the GoDAM MCP server. Everything it causes to be sent goes to GoDAM:

| What | Where it goes | When |
| --- | --- | --- |
| Tool calls: searches, titles, folder names, settings | GoDAM MCP server, `https://mcp.godam.io/mcp`, after you sign in with OAuth | Every GoDAM action Claude takes |
| The media file you give Claude | GoDAM's upload service, `https://upload.godam.io`, sent by Claude with `curl` from your machine (Claude Code) or Claude's code-execution sandbox (chat), using an upload token that works once, for one organization, for one hour | Only for media going on a page, after Claude names the files and you say yes (unless you already asked for them to go on GoDAM) |
| A public link to a file | GoDAM, which downloads the file itself | Only when you give Claude a link to import, with the same yes |

Pages Claude builds then load the media from GoDAM's CDN. The plugin reads nothing from your conversations, memory or other files beyond the media you hand it, and it stores nothing outside your GoDAM account. What GoDAM does with your media is covered by its [privacy policy](https://godam.io/privacy-policy/).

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
