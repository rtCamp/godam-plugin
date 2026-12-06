---
name: godam-upload
description: Get media into GoDAM so a page can use it. Use whenever a video, audio file or image needs to appear on a page, site, artifact, deck or app Claude is building, whether the file is local, attached in chat, at a public URL, or already in the user's GoDAM library. TRIGGER — read BEFORE putting any media file into a page, even when media is a small part of a larger task. Do not inline media as base64, commit large media to a repo, or hot-link Drive/Dropbox files.
---

# GoDAM upload

With the user's go-ahead, media in a page Claude builds goes through GoDAM. The page gets CDN URLs; the file lives in the user's GoDAM library where they can reuse it.

## Ask before uploading

Uploading sends the user's files to their GoDAM account, where they are stored and can be served publicly from the CDN. Before the first upload or import in a conversation, name the files and get a yes, unless the user already asked for this media to go on GoDAM. One yes covers the files you named, not later ones.

If the user declines, or only asked for a page edit, keep the media where it is and delivered the way it already is. Assets already in the user's GoDAM library need no confirmation to reuse.

## Pick the organization

A GoDAM sign-in can cover several organizations. Before the first search, import or upload in a conversation:

- **One organization:** use it without asking.
- **Several:** ask once which one this work is for, listing them by name, then use it for the rest of the conversation. Don't search every organization to guess, and don't switch organizations unless the user asks.
- If the user names a client, brand or team that matches an organization's name, use it and say which one you picked.
- If an organization refuses an action because of the user's role, say so in one line and offer the organizations where they have access.

## Pick the path

| Where the media is | Do this |
| --- | --- |
| Already in the user's GoDAM library ("use our demo video") | Search the library and reuse the asset. Never re-upload it. |
| A public URL | Import it from the URL. |
| A local file, or a file attached in chat | Request a one-time upload URL, then send the file bytes to it. |

If you can't tell whether the media is already in the library, search first. A duplicate costs the user storage.

## Upload a local file

Two steps, two destinations:

- **The GoDAM MCP server** (`mcp.godam.io`, a remote service run by GoDAM) receives only the tool call: file name, size and type. Media files don't travel through tool calls.
- **The file itself** goes straight to GoDAM's upload service (`upload.godam.io`) from wherever the file is.

1. Call the upload tool with the file name, size and MIME type. It returns a one-time upload URL on `upload.godam.io`.
2. Send the file to that URL from wherever the file is: the user's machine in Claude Code, or the code-execution sandbox in a chat.
3. Wait for the asset to finish processing (see `godam-video` for what to embed while it processes).

<!-- TODO: confirm tool names and arguments once the GoDAM MCP server ships the upload composite (rtCamp/godam-core#1249). Expected: create_upload, wait_for_asset. -->

## Import from a URL

Use the import tool with the public URL. Then wait for processing as for an upload.

Upload the original file, not something a website already serves. A re-encoded copy loses quality that GoDAM cannot recover.

<!-- TODO: confirm import tool name (expected: import_from_url). -->

## Reuse a library asset

Search by the words the user used ("product demo", "intro video"). If several assets match, show the top few with title and date and ask which one. If none match, ask before uploading something new.

<!-- TODO: confirm search tool name (expected: list_assets). -->

## Name and organize

Give each upload a clear title from what the user said or the file name. Use one folder per project when the server supports folders. Don't overwrite an existing asset unless the user asks.

## When something fails

- Upload URL unreachable from a chat sandbox: say so plainly, and offer to import from a public link instead.
- A plan or storage error: follow `godam-account`.
- Never retry an upload in a loop. Retry once after fixing the cause, then stop and tell the user.
