# GoDAM plugin for Claude

Use [GoDAM](https://godam.io) directly in Claude. Manage your media library, transcode video to adaptive bitrate streaming, and embed GoDAM CDN URLs in the pages, apps and websites Claude builds.

Hand Claude your media and ask for a landing page, portfolio, course page or blog post. Claude uploads the files to GoDAM with your go-ahead, waits for processing and embeds ad-free playback, with no manual uploads, copied links or embed code.

## What you can ask

- "Build a landing page with this product video."
- "Use our product demo video from GoDAM on this page."
- "Add subtitles and chapters to my course video, then embed it."
- "Make a portfolio site using the photos in this folder."
- "Add our podcast's latest episode to the blog post, with a player."

## What's included

| Part | What it does |
| --- | --- |
| `.mcp.json` | Connects Claude to the GoDAM MCP server at `https://mcp.godam.io/mcp`, with OAuth sign-in. |
| `skills/godam-video` | Builds video into a page: the GoDAM player for content videos, a muted loop for backgrounds, a poster while it processes, plus subtitles, translations and chapters when asked. |
| `skills/godam-media` | Images and audio: responsive images and audio/podcast players. |
| `skills/godam-upload` | Gets files into GoDAM: assets already in your library, public links, or local files. Asks before uploading. |
| `skills/godam-account` | Explains trial days, plan limits and usage in plain words, with the upgrade link. |
| `skills/godam-docs` | Answers GoDAM API, SDK and player questions from the GoDAM docs. |

## What the GoDAM server's tools can do

The GoDAM MCP server gives Claude tools that act on your GoDAM account, with your own role and permissions. Besides reading your library, usage and settings, they can:

- **Send:** upload your files to GoDAM, import a file from a public link, and send organization invitations by email (`invite_member`, `reinvite_member`).
- **Publish:** make media or playlists public, so anyone with the link or the page can play them, and return embed code and CDN URLs for pages.
- **Change:** edit titles, descriptions, folders, thumbnails, chapters and playlists; replace a media file with a new version or switch versions; re-transcode media; generate and translate subtitles.
- **Delete:** move media to the trash (`trash_media`), and permanently delete media, media versions, folders and playlists (`delete_media`, `delete_media_version`, `delete_folder`, `delete_playlist`). Remove a playlist item or a delivery domain (`remove_domain`).
- **Change access:** invite or remove members, change a member's role, transfer organization ownership, and leave an organization (`invite_member`, `remove_member`, `set_member_role`, `transfer_ownership`, `leave_organization`). Add and verify delivery domains.
- **Pay:** nothing. The tools can read your plan, usage and invoices, but cannot buy, upgrade, cancel or pay. Upgrades happen on godam.io.

Permanent deletes, domain removal and every access change need an explicit confirmation step before the server carries them out. The skills also ask before uploading or importing your files, and before making media public.

## What the plugin sends, and where

The plugin has no code of its own: no scripts, hooks or local servers. It holds instructions for Claude (the skills) and the address of the GoDAM MCP server. Everything it causes to be sent goes to GoDAM:

| What | Where it goes | When |
| --- | --- | --- |
| Tool calls: searches, titles, folder names, settings | GoDAM MCP server, `https://mcp.godam.io/mcp`, after you sign in with OAuth | Every GoDAM action Claude takes |
| The media file you give Claude | GoDAM's upload service, `https://upload.godam.io`, sent by Claude with `curl` from your machine (Claude Code) or Claude's code-execution sandbox (chat; allow `upload.godam.io` under Settings → Capabilities first), using an upload token that works once, for one organization, for one hour | Only for media going on a page, after Claude names the files and you say yes (unless you already asked for them to go on GoDAM) |
| A public link to a file | GoDAM, which downloads the file itself | Only when you give Claude a link to import, with the same yes |

Pages Claude builds then load the media from GoDAM's CDN. The plugin reads nothing from your conversations, memory or other files beyond the media you hand it, and it stores nothing outside your GoDAM account. What GoDAM does with your media is covered by its [privacy policy](https://godam.io/privacy-policy/).

## Getting started

1. Install the plugin.
2. On first use, Claude asks you to connect GoDAM. Sign in, or create an account, and approve access. If you belong to more than one GoDAM organization, Claude asks which one to use.
3. Ask Claude to build something with your media.

**New to GoDAM?** Create an account from the connect screen with Google or email. You get a free 60-day trial with no card: 20 GB storage, 20 GB bandwidth and 20 minutes of AI transcription. Upgrades happen on godam.io; there is nothing to reconnect.

### Install in Claude Code (development)

```bash
claude --plugin-dir /path/to/godam-plugin
```

## Support

- Website: [godam.io](https://godam.io)
- Documentation: [godam.io/docs](https://godam.io/docs/)
- Email: [support@godam.io](mailto:support@godam.io)
- Issues: [github.com/rtCamp/godam-plugin/issues](https://github.com/rtCamp/godam-plugin/issues)
- Privacy: [godam.io/privacy-policy](https://godam.io/privacy-policy/)

## License

[MIT](LICENSE)
